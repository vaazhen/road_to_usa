---
type: skill
area: Tooling
level: senior
status: weak
current_score: 2
target_score: 5
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - tooling
related:
---

  - "[[13_IntelliJ_Tooling_Debug/Debugger Watches and Frames|Debugger Watches and Frames]]"

  - "[[13_IntelliJ_Tooling_Debug/Breakpoints Advanced|Breakpoints Advanced]]"

  - "[[13_IntelliJ_Tooling_Debug/IntelliJ Debugging Master Map|IntelliJ IDEA Debugger Master Map]]"

  - "[[06_Spring_Enterprise/Spring AOP|Spring AOP Proxies]]"

  - "[[06_Spring_Enterprise/Spring Transactions|Spring Transactions]]"

  - "JPA Hibernate Debugging"

  - "[[04_Concurrency/CompletableFuture|CompletableFuture]]"

  - "Reactor Debugging"

  - "[[13_IntelliJ_Tooling_Debug/Remote Debug Java|Remote JVM Debug]]"

  - "[[12_Observability_Production/Production Debugging Master Map|Production Debugging Master Map]]"

  - "[[12_Observability_Production/Structured Logging|Structured Logging]]"

---

# Evaluate Expression

## TL;DR

`Evaluate Expression` в IntelliJ IDEA позволяет выполнить Java expression или небольшой code fragment прямо внутри suspended JVM. Вычисление происходит в контексте выбранного stack frame, поэтому доступны его arguments, locals, `this`, imported types и объекты heap.

Примеры безопасного диагностического использования:

```java

order.getStatus()

```

```java

order.getItems().stream()

        .mapToLong(item -> item.total().amount())

        .sum()

```

```java

org.springframework.transaction.support.TransactionSynchronizationManager

        .isActualTransactionActive()

```

Но Evaluate Expression не является read-only inspector. Следующее выражение реально выполнит код:

```java

repository.save(order)

```

```java

entityManager.flush()

```

```java

paymentClient.charge(request)

```

```java

order.applyDiscount(Discount.percent(50))

```

На Senior-уровне Evaluate Expression применяется как controlled experiment:

1. выбрать правильный thread и frame;

2. сформулировать конкретный вопрос;

3. начать с pure expression;

4. проверить cost и side effects вызываемых методов;

5. не выполнять DML, HTTP, publish, flush или mutation в shared/production environment;

6. зафиксировать вывод тестом, а не изменением running state.

Ключевая формула:

```text

Evaluate Expression = выполнение дополнительного кода

в контексте выбранного suspended frame.

```

---

## Mental model

Представь, что программа остановлена посреди выполнения метода:

```java

CheckoutResponse checkout(String orderId, CheckoutRequest request) {

    Order order = repository.getRequired(orderId);

    Discount discount = policy.calculate(order, request.coupon());



    return CheckoutResponse.from(order, discount);

}

```

Debugger остановился перед `return`.

Frame содержит:

```text

orderId

request

order

discount

this

```

Evaluate Expression открывает временную интерактивную лабораторию внутри этого frame.

Можно спросить:

```java

discount.percent()

```

или:

```java

order.getSubtotal().subtract(discount.amount())

```

Но если выполнить:

```java

order.applyDiscount(discount)

```

это уже не наблюдение. Ты изменил реальный объект в suspended JVM.

Если выполнить:

```java

repository.save(order)

```

может произойти реальная запись в базу.

Если выполнить:

```java

paymentClient.charge(...)

```

может уйти реальный HTTP-запрос.

Где метафора ломается:

- JVM не создаёт копию состояния для expression;

- method invocation использует реальный heap и реальные dependencies;

- rollback debugger-а не существует;

- Reset Frame не отменяет database/network side effects;

- expression может загрузить class, инициировать static initializer или lazy association;

- при Suspend Thread другие threads продолжают работу;

- selected frame определяет scope и classloader context.

> [!warning] Senior-формулировка

> Evaluate Expression — это REPL внутри live JVM с ограниченным scope текущего frame и полноценными side effects.

---

## Как это работает внутри

Когда debugger suspended, IDEA через JDWP/JDI запрашивает выполнение expression в target JVM.

Упрощённый путь:

```mermaid

flowchart LR

  A[IDEA expression editor] --> B[Parse and resolve]

  B --> C[Selected stack frame]

  C --> D[Compile or interpret expression]

  D --> E[Invoke in target JVM]

  E --> F[Real heap and methods]

  F --> G[Result or exception]

  G --> H[Debugger value renderer]

```

IDEA должна:

1. определить selected thread;

2. определить selected frame;

3. разрешить locals и arguments;

4. найти нужные classes/methods;

5. выполнить expression;

6. получить результат;

7. отобразить результат через debugger renderer.

Это объясняет типичные ошибки:

```text

Cannot find local variable

Class not loaded

Method not found

Evaluation failed

Object has been collected

Cannot evaluate while thread is running

```

---

## Пользовательский путь в IntelliJ IDEA

### Шаг 1. Остановить выполнение

Evaluate Expression доступен, когда программа suspended:

- breakpoint hit;

- exception breakpoint;

- manual pause;

- step operation;

- debugger остановлен в test.

Путь:

```text

Run → Debug

→ дождаться breakpoint

```

---

### Шаг 2. Выбрать правильный thread

В Debug tool window:

```text

Threads and Frames

→ выбрать thread

```

Проверить:

```java

Thread.currentThread().getName()

```

Java 21+:

```java

Thread.currentThread().isVirtual()

```

Если выбран другой thread, expression может видеть другой context или вообще не иметь нужных locals.

---

### Шаг 3. Выбрать правильный frame

```text

Frames

→ выбрать application frame

```

Например:

```text

DiscountPolicy.calculate

CheckoutService.checkout

CheckoutController.checkout

```

Выбор frame определяет scope.

В `DiscountPolicy.calculate` доступны:

```text

order

coupon

rules

this

```

В `CheckoutController.checkout` могут быть доступны:

```text

orderId

request

principal

this

```

---

### Шаг 4. Открыть Evaluate Expression

Windows/Linux:

```text

Alt+F8

```

macOS:

```text

Option+F8

```

Либо:

```text

Debug tool window

→ Evaluate Expression

```

Либо:

```text

Right-click editor

→ Evaluate Expression

```

> [!note] Keymap

> Shortcut зависит от active keymap. В некоторых раскладках или продуктах JetBrains может отличаться.

---

### Шаг 5. Выполнить expression

```java

order.getStatus()

```

Нажать:

```text

Evaluate

```

IDEA покажет:

```text

PENDING

```

Результат можно:

- раскрыть;

- Inspect;

- Add to Watches;

- Mark Object;

- Explore elements;

- Copy Value.

---

## Quick Evaluate

Если expression уже есть в editor:

```java

order.getAppliedDiscount().percent()

```

Выделить его и вызвать Evaluate.

Путь:

```text

Select expression

→ Alt+F8

```

Или использовать value tooltip/quick evaluation из editor.

Quick Evaluate подходит для одного вопроса.

Evaluate dialog подходит для:

- изменения expression;

- истории;

- многострочного fragment;

- повторной оценки;

- просмотра сложного result.

---

## Expression scope

### Locals

```java

String orderId = request.orderId();

```

Expression:

```java

orderId

```

работает только в frame, где local существует и доступна debug information.

---

### Arguments

```java

Discount calculate(Order order, String coupon)

```

Доступны:

```java

order

coupon

```

---

### `this`

```java

this.discountRepository

```

```java

this.getClass().getName()

```

В static method `this` отсутствует.

---

### Fields

Если current frame имеет `this`:

```java

discountRepository

```

или явно:

```java

this.discountRepository

```

---

### Static members

```java

OrderStatus.PAID

```

```java

java.time.Instant.now()

```

Второй expression зависит от времени и не является pure относительно debugging experiment.

---

### Imports и fully qualified names

IDEA часто разрешает types как editor, но если type не импортирован или resolution не работает:

```java

org.springframework.transaction.support.TransactionSynchronizationManager

        .isActualTransactionActive()

```

Fully qualified name надёжнее для debugger expressions.

---

## Single expression vs code fragment

### Single expression

```java

order.getItems().size()

```

```java

discount.percent() > 20

```

```java

Objects.equals(order.getTenantId(), tenantId)

```

---

### Code fragment

В зависимости от Java debugger context можно использовать block с временными variables:

```java

var invalidItems = order.getItems().stream()

        .filter(item -> item.getQuantity() <= 0)

        .toList();



invalidItems

```

Или:

```java

long subtotal = order.getItems().stream()

        .mapToLong(item -> item.total().amount())

        .sum();



long expected = subtotal - discount.amount();



expected

```

Code fragment удобен для сложной диагностики, но каждый statement может иметь side effect.

---

## История expressions

Evaluate dialog сохраняет ранее вычисленные expressions.

Полезно:

- повторить проверку после Step Over;

- сравнить значения в разных frames;

- быстро вернуть длинный stream expression;

- использовать один diagnostic query в нескольких остановках.

Но stale expression может:

- ссылаться на несуществующий local;

- выполняться в другом frame;

- иметь неожиданный side effect;

- быть слишком дорогим для нового context.

---

## Безопасные диагностические patterns

### Primitive и enum

```java

attempt

```

```java

status == OrderStatus.PENDING

```

---

### Identity

```java

order == trackedOrder_DebugLabel

```

```java

System.identityHashCode(order)

```

---

### Pure value object

```java

money.amount()

```

```java

discount.percent()

```

---

### Boolean invariant

```java

order.getTotal().amount() >= 0

```

```java

order.getAppliedDiscount().percent() <= 100

```

---

### Collection, если уже materialized

```java

items.size()

```

```java

items.stream()

        .filter(Item::isInvalid)

        .count()

```

Но нужно знать размер и implementation.

---

### Exception inspection

```java

exception.getClass().getName()

```

```java

exception.getCause()

```

```java

exception.getSuppressed()

```

---

### Thread context

```java

Thread.currentThread().getName()

```

```java

Thread.currentThread().isVirtual()

```

---

### Spring transaction

```java

org.springframework.transaction.support.TransactionSynchronizationManager

        .isActualTransactionActive()

```

```java

org.springframework.transaction.support.TransactionSynchronizationManager

        .isCurrentTransactionReadOnly()

```

```java

org.springframework.transaction.support.TransactionSynchronizationManager

        .getCurrentTransactionName()

```

---

## Side effects

### Object mutation

```java

order.setStatus(OrderStatus.PAID)

```

изменит real heap object.

---

### Collection mutation

```java

order.getItems().clear()

```

может:

- изменить aggregate;

- инициировать Hibernate orphan removal;

- пометить entity dirty;

- повлиять на flush;

- сломать дальнейшее выполнение.

---

### Database call

```java

orderRepository.save(order)

```

может:

- вызвать SQL;

- зарегистрировать entity;

- flush-нуть transaction;

- изменить version;

- получить generated ID;

- запустить callbacks.

---

### HTTP/RPC call

```java

inventoryClient.reserve(order)

```

может выполнить реальный внешний side effect.

---

### Publish

```java

kafkaTemplate.send("orders", event)

```

может реально отправить message.

---

### File system

```java

Files.delete(path)

```

реально удалит file.

---

### Cache

```java

cache.computeIfAbsent(key, loader)

```

может загрузить данные и изменить cache.

---

### Locks

```java

lock.lock()

```

может заблокировать suspended thread или создать deadlock.

> [!danger] Expression может зависнуть

> Если expression ждёт lock, future, I/O или network, debugger evaluation может не завершиться нормально.

---

## Pure vs impure expression

| Expression                | Обычно               | Риск                              |
| ------------------------- | -------------------- | --------------------------------- |
| `x + y`                   | Pure                 | Минимальный                       |
| `status == PAID`          | Pure                 | Минимальный                       |
| `record.value()`          | Обычно pure          | Проверить implementation          |
| `list.size()`             | Обычно read-only     | Proxy/lazy collection             |
| `object.toString()`       | Не гарантировано     | SQL, recursion, PII               |
| `repository.findById(id)` | Impure operationally | SQL/session                       |
| `client.get(id)`          | Impure               | HTTP                              |
| `map.computeIfAbsent()`   | Mutating             | Cache/state                       |
| `entityManager.flush()`   | Mutating             | DML                               |
| `future.join()`           | Blocking             | Hang/deadlock                     |
| `stream.toList()`         | Derived              | CPU/memory/side effects in mapper |

---

## Getter trap

Название `get...` не гарантирует отсутствия side effects.

```java

public Money getTotal() {

    if (cachedTotal == null) {

        cachedTotal = calculateTotal();

    }

    return cachedTotal;

}

```

Expression:

```java

order.getTotal()

```

изменит cache field.

Ещё хуже:

```java

public Customer getCustomer() {

    return customerClient.load(customerId);

}

```

Expression сделает network call.

Senior rule:

```text

Перед вызовом неизвестного метода в Evaluate

посмотреть implementation.

```

---

## `toString()` trap

Evaluate:

```java

order.toString()

```

может:

- раскрыть lazy JPA relations;

- вызвать recursive `toString()`;

- сериализовать огромный graph;

- показать PII/secrets;

- изменить cache;

- занять секунды;

- вызвать StackOverflowError.

Плохой `toString()`:

```java

@Override

public String toString() {

    return "Order{" +

            "customer=" + customer +

            ", items=" + items +

            '}';

}

```

Для entity лучше ограниченный representation:

```java

@Override

public String toString() {

    return "Order{id=" + id + ", status=" + status + '}';

}

```

---

## JPA/Hibernate

### Lazy loading

Expression:

```java

order.getItems().size()

```

может выполнить SQL.

Это меняет:

- initialized state;

- persistence context;

- connection usage;

- N+1 behavior;

- subsequent program path;

- transaction timing.

Проверить без initialization:

```java

jakarta.persistence.Persistence

        .getPersistenceUtil()

        .isLoaded(order, "items")

```

Или:

```java

org.hibernate.Hibernate.isInitialized(order.getItems())

```

---

### Managed state

```java

entityManager.contains(order)

```

---

### Version

```java

order.getVersion()

```

---

### Flush risk

Никогда без явной цели:

```java

entityManager.flush()

```

Это может:

- выполнить INSERT/UPDATE/DELETE;

- обнаружить constraint violation;

- увеличить entity version;

- запустить callbacks;

- взять locks.

---

### Proxy class

```java

order.getClass().getName()

```

```java

org.hibernate.Hibernate.getClass(order).getName()

```

Второй вызов может иметь vendor behavior; использовать осознанно.

---

## Spring Debugger

Современный Spring Debugger может разрешать Spring properties и beans в debugger evaluator.

Примеры diagnostic use:

```text

spring.application.name

```

```text

feature flag property

```

```java

featureFlags.isEnabled("discount-v2")

```

Но direct bean method invocation — реальное выполнение.

Опасно:

```java

paymentService.capture(paymentId)

```

```java

orderRepository.deleteById(orderId)

```

```java

cacheManager.getCache("orders").clear()

```

Production правило:

- properties — обычно безопаснее;

- pure configuration methods — допустимы;

- service/repository/client methods — не вызывать;

- mutating bean methods — запрещены без controlled local experiment.

---

## Exception debugging

Breakpoint на throw site.

Evaluate:

```java

exception.getClass()

```

```java

exception.getMessage()

```

```java

exception.getCause()

```

```java

java.util.Arrays.stream(exception.getSuppressed())

        .map(Throwable::toString)

        .toList()

```

Для wrapper:

```java

exception instanceof java.util.concurrent.CompletionException

        ? exception.getCause()

        : exception

```

Не вызывай custom methods exception-а, если не знаешь implementation.

---

## Collections

### Поиск проблемного элемента

```java

orders.stream()

        .filter(order -> order.getTotal().amount() < 0)

        .findFirst()

        .orElse(null)

```

---

### Группировка

```java

orders.stream()

        .collect(java.util.stream.Collectors.groupingBy(Order::getStatus))

```

Риск:

- CPU;

- память;

- large result tree;

- method calls внутри mapper;

- lazy data;

- custom equals/hashCode.

---

### Ограничивать объём

Вместо:

```java

orders.stream().toList()

```

лучше:

```java

orders.stream().limit(20).toList()

```

---

### Не использовать parallel stream

```java

orders.parallelStream()

```

в Evaluate может создать дополнительную concurrency и усложнить suspended state.

---

## Streams

Полезный diagnostic:

```java

rules.stream()

        .filter(rule -> rule.matches(order))

        .map(rule -> rule.getClass().getSimpleName())

        .toList()

```

Но `matches` может быть impure.

Перед evaluation проверить:

```java

boolean matches(Order order)

```

на SQL/network/cache/mutation.

---

## Time-dependent expressions

```java

Instant.now()

```

```java

Duration.between(order.getCreatedAt(), Instant.now())

```

Время debugger suspension уже изменило reality.

Если bug связан с timeout/expiry, использовать application `Clock`, если он доступен:

```java

clock.instant()

```

Но вызов clock всё равно даёт current time, а не time на момент остановки.

---

## Blocking expressions

Опасно:

```java

future.join()

```

```java

latch.await()

```

```java

queue.take()

```

```java

lock.lock()

```

```java

client.call()

```

Почему:

- required thread может быть suspended;

- Suspend All заморозил producer;

- expression ждёт событие, которое не произойдёт;

- deadlock debugger-а с target process.

> [!warning] Не ждите future при Suspend All

> Thread, который должен завершить future, может быть остановлен debugger-ом.

---

## Suspend All vs Suspend Thread

### Suspend All

Все threads остановлены.

Плюс:

- state стабильнее.

Минус:

- expression, которому нужен другой thread, может зависнуть;

- network server timeout;

- locks;

- probes;

- external dependencies продолжают жить, JVM — нет.

### Suspend Thread

Остановлен current thread.

Плюс:

- другие threads могут завершать work.

Минус:

- shared state меняется во время inspection;

- expression может увидеть racing state;

- selected thread держит lock/transaction.

---

## Class loading и static initialization

Expression:

```java

SomeDiagnosticHelper.calculate(order)

```

может потребовать загрузить class.

Если class ещё не loaded:

- IDEA может не суметь evaluate;

- может возникнуть `ClassNotLoadedException`;

- loading может выполнить static initializer.

Пример опасного static initializer:

```java

static {

    client = connectToRemoteSystem();

}

```

Даже простой вызов helper-а может создать side effect.

---

## Lambdas и captured variables

В lambda frame доступны captured values, но compiler может представить их synthetic fields/arguments.

Expression:

```java

orderId

```

может не разрешиться в framework/synthetic frame.

Выбрать application frame, где variable существует.

Для stream callback current frame может содержать:

```text

item

this

captured order

```

---

## Optimized/absent locals

Чтобы IDEA показывала locals, class должна содержать debug information.

Проблемы:

```text

local variable is unavailable

```

Причины:

- compiled without local variable debug info;

- variable вышла из live range;

- optimized/generated bytecode;

- wrong frame;

- library code;

- Kotlin/coroutine transformations;

- remote class mismatch.

---

## Source mismatch

Remote JVM может исполнять bytecode другой версии, чем local source.

Признаки:

- breakpoint shifted;

- wrong line;

- variable names mismatch;

- method signature differs;

- expression compiles against wrong code;

- result unexpected.

Проверять:

- artifact version;

- Git commit;

- class checksum;

- source attachment;

- module classpath;

- remote debug configuration.

---

## Remote Debug

Evaluate Expression в remote JVM имеет те же полномочия, что debugger connection.

То есть можно:

- читать secrets из memory;

- вызывать methods;

- менять variables;

- выполнять side effects.

JDWP фактически даёт высокий уровень контроля над JVM.

Production minimum:

```text

private interface

SSH tunnel or kubectl port-forward

short maintenance window

read-only diagnostic intent

no mutating expressions

audit

disconnect and remove debug port

```

> [!danger] Не публиковать JDWP в интернет

> Аутентификация и защита debug transport должны рассматриваться как критическая security boundary.

---

## Set Value vs Evaluate Expression

| Инструмент          | Назначение                             |
| ------------------- | -------------------------------------- |
| Evaluate Expression | Вычислить/вызвать expression           |
| Set Value           | Изменить выбранную variable/field      |
| Watch               | Повторно вычислять expression          |
| Logpoint            | Вычислять expression на breakpoint hit |
| Mark Object         | Отслеживать identity                   |
| Inspect             | Исследовать result/object              |

Evaluate тоже может менять state:

```java

order.setStatus(PAID)

```

Но Set Value делает намерение явнее для direct field/local experiment.

---

## Add to Watches

После полезного expression:

```text

Result

→ Add to Watches

```

Использовать, если нужно:

- сравнить после Step Over;

- следить на нескольких breakpoint-ах;

- отслеживать invariant.

Не добавлять expensive/mutating expression как watch: он будет автоматически выполняться при каждой остановке.

---

## Evaluate and Log

Breakpoint может вычислять expression и писать result без остановки.

Путь:

```text

Breakpoint properties

→ Evaluate and log

→ снять Suspend при необходимости

```

Пример:

```java

"order=" + orderId

        + ", status=" + order.getStatus()

        + ", thread=" + Thread.currentThread().getName()

```

Это logpoint.

Плюсы:

- меньше timing distortion;

- sequence values;

- hot loop investigation.

Риски:

- expression выполняется на каждом hit;

- overhead;

- side effects;

- huge output;

- remote debugger dependency.

---

## Expression result rendering

Результат IDEA показывает через data renderer.

Для object доступны:

- fields;

- inherited fields;

- arrays;

- collections;

- `toString()` representation;

- custom type renderer;

- JSON/XML view;

- Inspect;

- referring objects.

Renderer сам может вызывать methods.

Поэтому даже expression:

```java

order

```

может косвенно привести к `toString()` invocation, если такие settings включены.

---

## Custom Type Renderer

Можно создать безопасное presentation:

```text

Order{id, status, version}

```

вместо deep graph.

Путь:

```text

Settings

→ Build, Execution, Deployment

→ Debugger

→ Data Views

→ Java Type Renderers

```

Renderer expression должен быть:

```text

pure

cheap

bounded

без SQL

без network

без secrets

```

---

## Практический user journey

Симптом:

> Для `ORD-918` API вернул скидку 20%, ожидается 10%.

### 1. Entry breakpoint

```java

CheckoutService.checkout(...)

```

Condition:

```java

"ORD-918".equals(orderId)

```

### 2. Выбрать service frame

Проверить:

```java

orderId

request.coupon()

```

### 3. Evaluate input invariant

```java

"SUMMER10".equals(request.coupon())

```

Результат:

```text

true

```

### 4. Evaluate current customer state

```java

order.getCustomer().isVip()

```

Результат:

```text

true

```

Но подозрение: getter/proxy.

Проверить direct field/object state через Variables и implementation.

### 5. Evaluate matched rules

```java

rules.stream()

        .filter(rule -> rule.matches(order, request.coupon()))

        .map(rule -> rule.getClass().getSimpleName())

        .toList()

```

Результат:

```text

[VipDiscountRule, CouponDiscountRule]

```

### 6. Проверить priority

```java

rules.stream()

        .map(rule -> rule.getClass().getSimpleName() + ":" + rule.priority())

        .toList()

```

### 7. Root cause

Pipeline combine-ит все matched rules вместо выбора highest priority.

### 8. Не изменять runtime

Не выполнять:

```java

rules.remove(vipRule)

```

или:

```java

order.getCustomer().setVip(false)

```

### 9. Написать regression test

```java

@Test

void shouldApplyOnlyHighestPriorityDiscount() {

    // fixture and assertion

}

```

---

## Controlled mutation experiment

Иногда локально полезно проверить branch:

```java

order.setStatus(OrderStatus.PAID)

```

Допустимо только когда:

- local disposable environment;

- no external side effects;

- object isolated;

- результат не будет committed/published;

- цель — подтвердить hypothesis;

- после experiment scenario перезапускается.

Лучше использовать Set Value или тест fixture, потому что намерение видно яснее.

---

## Expression-driven binary search

Метод:

```java

Result process(Input input) {

    Normalized n = normalize(input);

    Validated v = validate(n);

    return calculate(v);

}

```

Breakpoint после каждой boundary.

Expressions:

```java

input.isValid()

```

```java

n.isCanonical()

```

```java

v.errors().isEmpty()

```

```java

result.amount()

```

Найти первый `false`.

```mermaid

flowchart LR

  A[Input] --> B[Normalized]

  B --> C[Validated]

  C --> D[Result]

  A -->|correct| B

  B -->|correct| C

  C -->|wrong| E[Deep dive validate or calculate]

```

---

## Spring transaction investigation

Симптом:

> Repository save не rollback-ится.

Evaluate в service frame:

```java

TransactionSynchronizationManager.isActualTransactionActive()

```

```java

TransactionSynchronizationManager.getCurrentTransactionName()

```

```java

TransactionSynchronizationManager.isCurrentTransactionReadOnly()

```

Далее смотреть Frames:

```text

TransactionInterceptor present?

Proxy frame present?

Thread changed?

Exception caught?

```

Не выполнять:

```java

entityManager.flush()

```

только чтобы «проверить transaction».

---

## CompletableFuture

Breakpoint внутри callback.

Evaluate:

```java

Thread.currentThread().getName()

```

```java

result

```

```java

error == null ? null : error.getCause()

```

Опасно:

```java

future.join()

```

если completion требует suspended threads.

Async stack traces помогают найти scheduling origin, но expression scope остаётся scope selected physical/current frame.

---

## Reactor

В reactive callback:

```java

order

```

```java

signal

```

могут быть доступны, но ThreadLocal context может отсутствовать.

Не использовать:

```java

mono.block()

```

в Evaluate на event-loop thread.

Это может вызвать:

- deadlock;

- blocking violation;

- повторную subscription;

- side effects;

- duplicate external call.

Использовать StepVerifier/checkpoints/test вместо block.

---

## Virtual Threads

Evaluate:

```java

Thread.currentThread().isVirtual()

```

```java

Thread.currentThread().getState()

```

Не делать blocking wait expression без понимания carrier/lock state.

Debugger suspension меняет scheduling, поэтому pinning и timing bugs лучше подтверждать JFR/thread dump.

---

## Security и sensitive data

Evaluate позволяет прочитать:

```java

System.getenv()

```

```java

dataSource.getPassword()

```

```java

securityContext

```

Не копировать secrets в:

- clipboard;

- issue;

- screenshot;

- console history;

- chat;

- logpoint output.

В remote/prod debugging нужно считать result sensitive.

---

## Performance

Expression overhead зависит от:

- complexity;

- collection size;

- SQL/network;

- class loading;

- renderer;

- serialization;

- stream allocation;

- locks;

- remote connection latency.

Плохой пример:

```java

repository.findAll().stream()

        .collect(groupingBy(...))

```

на production database.

Хороший:

```java

order.getStatus()

```

---

## Ошибки Evaluate Expression

### `Cannot find local variable`

Причины:

- wrong frame;

- variable out of scope;

- no debug info;

- optimized/generated code.

Решение:

- выбрать caller/callee frame;

- использовать field через `this`;

- проверить source/bytecode version.

---

### `Class not loaded`

Class ещё не загружен target JVM/classloader.

Решения:

- использовать уже loaded type;

- перейти в frame подходящего classloader;

- не загружать diagnostic helper без необходимости;

- проверить module classpath.

---

### `Method threw exception`

Expression вызвал method, который бросил exception.

Это реальный exception evaluation call, но не обязательно часть original program flow.

Проверить:

- result;

- cause;

- side effects до throw;

- state target object.

---

### `Evaluation timed out` / hangs

Причины:

- I/O;

- lock;

- future wait;

- Suspend All;

- infinite loop;

- large computation.

Решение:

- отменить evaluation;

- resume/stop session при необходимости;

- не повторять expression;

- использовать simpler pure query.

---

### `Source does not match bytecode`

Remote/local mismatch.

Проверить deployment version и module classpath.

---

### `Object has been collected`

Debugger reference больше не удерживает object или object label invalid.

Повторно получить object из active frame, если возможно.

---

## Production case

### Симптом

Инженер подключился remote debugger к staging для проверки состояния payment.

Он выполнил:

```java

paymentService.capture(paymentId)

```

Expression вернул successful result.

Через несколько минут обнаружили повторное списание.

### Что произошло

`capture` не был query method. Он:

1. прочитал payment;

2. вызвал provider API;

3. обновил database;

4. опубликовал event;

5. вернул result.

Debugger не использовал sandbox.

### Дополнительный ущерб

После Reset Frame инженер повторно прошёл исходный service code, и side effect попытался выполниться ещё раз.

### Root cause process failure

- remote JDWP разрешён без runbook;

- service method вызван как «проверка»;

- naming `capture` явно mutating, но риск проигнорирован;

- staging использовал provider test account с реальными финансовыми callbacks;

- отсутствовал idempotency key guard на provider operation.

### Corrective actions

- remote debug policy;

- read-only expressions only;

- JDWP только через tunnel;

- controlled environment;

- provider idempotency;

- audit;

- explicit diagnostic read model;

- integration test/stub instead of remote method invocation.

### Senior conclusion

Evaluate Expression имеет полномочия текущего приложения и пользователя JVM. Это execution surface, а не UI-инспектор.

---

## Что упускают на Middle, но обязаны знать на Senior

1. Expression выполняется в selected frame и selected thread context.

2. Debugger использует real heap и real dependencies.

3. Getter и `toString()` не гарантируют purity.

4. JPA lazy collection может загрузиться из-за Evaluate.

5. Spring bean invocation — реальный service/repository/client call.

6. Suspend All может сделать blocking expression deadlock-ом.

7. Class loading и static initialization тоже являются side effects.

8. Reset Frame не откатывает expression side effects.

9. Remote Evaluate имеет production-level security impact.

10. Add to Watches превращает разовый expression в автоматический recurring evaluation.

11. Stream/lambda может быть дорогой и вызывать impure predicates.

12. `mono.block()`/`future.join()` в debugger может зависнуть или повторить работу.

13. Result renderer может вызвать `toString()` отдельно от самого expression.

14. Source/bytecode mismatch делает evaluation ненадёжной.

15. Лучший итог experiment — automated test, а не изменённое live state.

---

## Типичные ошибки и антипаттерны

### 1. Repository query «просто посмотреть»

```java

repository.findById(id)

```

Это SQL и изменение persistence/session behavior.

---

### 2. Flush для проверки

```java

entityManager.flush()

```

Это реальный DML.

---

### 3. `future.join()`

Может зависнуть из-за suspended producer thread.

---

### 4. `mono.block()`

Может deadlock-нуть event loop или создать повторную subscription.

---

### 5. Deep serialization

```java

objectMapper.writeValueAsString(entity)

```

Lazy SQL, recursion, huge output, PII.

---

### 6. Add mutating expression to Watches

Он выполнится на каждой остановке.

---

### 7. Изменить entity в production

```java

order.setStatus(PAID)

```

Heap/persistence context реально изменится.

---

### 8. Считать Reset Frame rollback-ом

Database, network, event и expression side effects не отменяются.

---

### 9. Не проверить selected frame

Expression видит не те locals или другой `this`.

---

### 10. Выполнить helper с static initializer

Незаметная class initialization может открыть network/resource.

---

## Практика руками

1. Остановись в method и вычисли local variable через `Alt+F8`.

2. Выбери caller frame и повтори expression.

3. Вычисли pure derived total.

4. Добавь expression в Watches и сделай Step Over.

5. Создай getter с cache side effect и отследи mutation.

6. Создай method, который increment-ит counter, и вызови его из Evaluate.

7. Создай lazy JPA relation и сравни `isLoaded` до/после `.size()`.

8. Вызови pure Spring configuration bean method.

9. В локальном disposable test вызови mutating bean method и зафиксируй side effects.

10. Попробуй `future.join()` при Suspend All и объясни риск, не используя это в shared environment.

11. Используй collection expression с `limit(10)`.

12. Mark Object из result и сравни identity.

13. Открой result через Inspect.

14. Создай custom renderer без method calls.

15. Проверь class not loaded scenario.

16. Запусти remote local JVM и evaluate read-only expression.

17. Сравни source и deployed artifact version.

18. Создай logpoint с Evaluate and log.

19. Напиши regression test по найденной hypothesis.

20. Удали temporary watches и expressions history при необходимости.

---

## Interview questions

1. Что делает Evaluate Expression?

2. В каком context выполняется expression?

3. Может ли Evaluate изменить программу?

4. Почему getter опасен?

5. Как Evaluate взаимодействует с JPA lazy loading?

6. Почему `future.join()` может зависнуть?

7. Чем Evaluate отличается от Watch?

8. Как безопасно использовать Spring bean evaluator?

9. Почему remote Evaluate является security risk?

10. Какие expressions допустимы в production debugging?

---

## 50 follow-up questions

1. Когда Evaluate Expression доступен?

2. Какой shortcut используется?

3. Что определяет scope expression?

4. Как выбрать другой frame?

5. Можно ли использовать local variables?

6. Доступен ли `this` в static method?

7. Как использовать fully qualified type?

8. Можно ли создавать temporary variables?

9. Выполняются ли method calls реально?

10. Может ли expression сделать SQL?

11. Может ли expression отправить HTTP?

12. Может ли expression publish Kafka event?

13. Что произойдёт при mutation object?

14. Почему getter не обязательно pure?

15. Почему `toString()` опасен?

16. Как проверить lazy association без loading?

17. Что делает `entityManager.contains`?

18. Почему нельзя вызывать `flush`?

19. Как проверить active transaction?

20. Можно ли обратиться к Spring bean?

21. Что такое Spring property evaluator?

22. Чем Quick Evaluate отличается от dialog?

23. Как добавить result в Watches?

24. Почему mutating watch особенно опасен?

25. Что делает Mark Object?

26. Как Inspect отличается от Evaluate?

27. Что такое result renderer?

28. Может ли renderer вызывать methods?

29. Что такое custom type renderer?

30. Как ограничить collection evaluation?

31. Почему parallel stream плох в debugger?

32. Почему `future.join()` может deadlock?

33. Почему `mono.block()` опасен?

34. Чем Suspend All отличается для evaluation?

35. Что происходит при Suspend Thread?

36. Может ли class loading иметь side effect?

37. Что такое `ClassNotLoadedException`?

38. Почему local variable unavailable?

39. Что вызывает source mismatch?

40. Можно ли Evaluate в remote JVM?

41. Какие полномочия даёт JDWP?

42. Почему нельзя публиковать JDWP?

43. Откатывает ли Reset Frame expression?

44. Чем Set Value отличается?

45. Что такое Evaluate and Log?

46. Как expression влияет на timing?

47. Как expression может скрыть N+1?

48. Как expression может скрыть race?

49. Когда лучше написать test вместо Evaluate?

50. Как очистить investigation после завершения?

---

## Шпаргалка на 30 секунд

- `Alt+F8` — Evaluate Expression.

- Expression выполняется в selected frame.

- Доступны locals, arguments, `this` и heap objects.

- Это реальное выполнение, не read-only inspection.

- Getter, `toString()`, stream predicate могут иметь side effects.

- Repository/client/publisher/flush не вызывать.

- JPA: сначала `isLoaded`, потом решать, раскрывать ли relation.

- `future.join()` и `mono.block()` могут зависнуть.

- Suspend All останавливает threads, нужные expression.

- Add to Watches делает evaluation повторной.

- Renderer может отдельно вызвать methods.

- Remote Evaluate = высокий уровень контроля JVM.

- Reset Frame не откатывает SQL/HTTP/events.

- Используй pure, bounded, cheap expressions.

- Закрепляй вывод regression test-ом.

---

## Что почитать дальше

1. [IntelliJ IDEA — Examine suspended program](https://www.jetbrains.com/help/idea/examining-suspended-program.html) — Evaluate Expression, frames, variables, watches, Inspect и object labels.

2. [JetBrains Guide — Evaluate Expression](https://www.jetbrains.com/guide/java/tips/evaluate-expression/) — краткий Java workflow и shortcut.

3. [IntelliJ IDEA — Customize views](https://www.jetbrains.com/help/idea/customizing-views.html) — `toString()`, Java type renderers и debugger data presentation.

4. [IntelliJ IDEA — Spring debugger](https://www.jetbrains.com/help/idea/spring-debugger.html) — Spring properties, beans, transaction context и logging expressions.

5. [IntelliJ IDEA — Alter execution flow](https://www.jetbrains.com/help/idea/altering-the-program-s-execution-flow.html) — breakpoint expressions и изменение runtime behavior.

6. [IntelliJ IDEA — Breakpoints](https://www.jetbrains.com/help/idea/using-breakpoints.html) — conditions, Evaluate and log и suspend policy.

7. [IntelliJ IDEA — Step through program](https://www.jetbrains.com/help/idea/stepping-through-the-program.html) — stepping и Reset Frame limitations.

8. [IntelliJ IDEA — Remote debug](https://www.jetbrains.com/help/idea/tutorial-remote-debug.html) — attach к remote JVM.

---

## Недостающие смежные темы

- [[13_IntelliJ_Tooling_Debug/Debugger Watches and Frames|Debugger Watches and Frames]] — selected frame, scope, Variables и Watches.

- [[13_IntelliJ_Tooling_Debug/Breakpoints Advanced|Breakpoints Advanced]] — conditions, logpoints, filters и Suspend policy.

- [[13_IntelliJ_Tooling_Debug/IntelliJ Debugging Master Map|IntelliJ IDEA Debugger Master Map]] — полная карта debugger.

- [[06_Spring_Enterprise/Spring AOP|Spring AOP Proxies]] — proxy frames и advice behavior.

- [[06_Spring_Enterprise/Spring Transactions|Spring Transactions]] — thread-bound transaction state.

- JPA Hibernate Debugging — persistence context, lazy loading и flush.

- [[04_Concurrency/CompletableFuture|CompletableFuture]] — async callbacks, workers и blocking risks.

- Reactor Debugging — scheduler, Context и запрет block на event loop.

- [[13_IntelliJ_Tooling_Debug/Remote Debug Java|Remote JVM Debug]] — JDWP, tunnels и security.

- [[12_Observability_Production/Production Debugging Master Map|Production Debugging Master Map]] — выбор между debugger, logs, traces, JFR и tests.
