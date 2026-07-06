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

  - "[[13_IntelliJ_Tooling_Debug/Breakpoints Advanced|Breakpoints Advanced]]"

  - "[[13_IntelliJ_Tooling_Debug/IntelliJ Debugging Master Map|IntelliJ IDEA Debugger Master Map]]"

  - "Spring MVC Request Lifecycle"

  - "[[06_Spring_Enterprise/Spring AOP|Spring AOP Proxies]]"

  - "[[06_Spring_Enterprise/Spring Transactions|Spring Transactions]]"

  - "[[04_Concurrency/CompletableFuture|CompletableFuture]]"

  - "Reactor Debugging"

  - "JPA Hibernate Debugging"

  - "[[05_JVM_Performance_Debug/Thread Dump Analysis|JVM Thread Dump]]"

  - "[[13_IntelliJ_Tooling_Debug/Remote Debug Java|Remote JVM Debug]]"

  - "[[12_Observability_Production/Production Debugging Master Map|Production Debugging Master Map]]"

---

# Debugger Watches and Frames

## TL;DR

`Frames` в IntelliJ IDEA показывают активную цепочку вызовов suspended thread: текущий метод, его caller, caller caller-а и далее. Каждый frame имеет собственный scope — аргументы, локальные переменные, `this`, source location и контекст, в котором IDEA вычисляет expressions.

`Watches` — сохранённые expressions, которые пересчитываются в выбранном frame при каждой остановке. Хороший watch отвечает на диагностический вопрос:

```java

order.getStatus()

discount.percent()

entityManager.contains(order)

Thread.currentThread().getName()

```

Плохой watch выполняет тяжёлый или изменяющий состояние код:

```java

repository.findAll()

entityManager.flush()

remoteClient.getOrder(orderId)

order.applyDiscount(...)

```

Senior workflow:

1. выбрать правильный thread;

2. прочитать весь stack;

3. найти application boundary;

4. сравнить caller и callee frames;

5. добавить 3–7 watches по бизнес-инварианту;

6. найти первый frame, где состояние стало неправильным;

7. исключить side effects от getters, lazy loading, renderers и Evaluate Expression;

8. закрепить root cause regression test-ом.

Production-правило: debugger не read-only. Watches, custom renderers, `toString()`, Spring bean expressions и Evaluate Expression могут выполнять SQL, HTTP, брать locks, менять cache и влиять на timing.

---

## Mental model

Представь stack frames как стопку прозрачных плёнок.

На каждой плёнке записано:

- какой метод вызван;

- какие аргументы он получил;

- какие locals существуют;

- в какой строке он остановлен;

- кто вызвал этот метод.

Верхняя плёнка — текущий method call. Ниже — caller.

Переключаясь между frames, ты не перемещаешь execution назад. Ты только меняешь точку наблюдения и scope expression evaluation.

Watches — измерительные приборы:

```text

orderId

order.status

discount.percent

transactionActive

```

Если выбрать frame, где `order` не существует, watch вернёт:

```text

Cannot find local variable 'order'

```

Где модель ломается:

- frame хранит reference, а не immutable snapshot heap;

- один object может быть виден в нескольких frames;

- другой thread может продолжать менять shared object;

- async continuation может находиться в другом thread;

- proxies и synthetic methods добавляют framework frames;

- debugger evaluation реально выполняет bytecode.

> [!warning] Senior-формулировка

> Frames отвечают на вопрос «как execution пришёл сюда и что видел каждый caller». Watches отвечают на вопрос «какие invariants я проверяю на этой границе».

---

## Карта темы

```mermaid
mindmap
  root((Debugger Watches and Frames))
    Frames
      Current frame
        Current method
        Execution line
        Evaluation scope
      Caller frames
        Immediate caller
        Full call chain
        Entry boundary
      Thread selection
        HTTP thread
        Kafka listener
        Scheduler
        Executor worker
        Virtual thread
      Local scope
        Local variables
        Method parameters
        Captured variables
      Arguments
        Input values
        Business identifiers
        Request context
      this
        Current object
        Proxy vs target
        Object identity
      Source location
        Class
        Method
        Line number
        Module
      Application vs framework
        Domain code
        Application service
        Spring proxy
        Transaction interceptor
        Retry interceptor
        DispatcherServlet
      Frame comparison
        Caller state
        Callee state
        First broken boundary

    Watches
      Identity
        orderId
        paymentId
        tenantId
        correlationId
      Input
        Request body
        Headers
        Method arguments
        Message payload
      Business invariant
        Valid state transition
        Positive amount
        Allowed discount
        Expected status
      Derived value
        Total amount
        Collection size
        Calculated discount
        Aggregated result
      Transaction state
        Transaction active
        Read-only
        Transaction name
        Resource binding
      Entity state
        Managed or detached
        Version
        Dirty fields
        Lazy association loaded
      Thread context
        Thread name
        Virtual thread
        MDC
        Security context
      Error context
        Exception type
        Root cause
        Retry attempt
      Watch strategy
        Three to seven watches
        One diagnostic question each
        Remove after investigation

    Variables
      Locals
        Current method values
      Arguments
        Original inputs
      Fields
        Object state
        Inherited fields
      Static fields
        Global state
        Singleton state
      Return values
        Method result
        Last evaluated result
      Inline values
        Values near source code
      Marked objects
        Debug labels
        Identity tracking
      Object graph
        Nested objects
        Collections
        Proxies
      Comparison
        Before operation
        After operation
        Caller vs callee

    Evaluation
      Quick Evaluate
        Ctrl Alt F8
        One-time inspection
      Evaluate Expression
        Complex expression
        Temporary code block
        Selected frame scope
      Add Watch
        Persistent expression
        Recalculated on stop
      Set Value
        Controlled experiment
        Change local state
        Not a real fix
      Inspect
        Dedicated object view
        Nested exploration
      Explore elements
        Large collections
        Search
        Filtering
      Mark Object
        Track one instance
        Compare identity
      Show return values
        Result after Step Over
        Result after Step Out

    User journey
      Reproduce scenario
        HTTP Client
        Integration test
        Kafka fixture
      Entry frame
        Controller
        Listener
        Scheduler
      Verify input
        Business ID
        Tenant
        Principal
        Correlation ID
      Move through boundaries
        Controller
        Service
        Transaction
        Domain
        Repository
        External API
      Compare state
        Before call
        After call
        Before mutation
        After mutation
      Find root cause
        First invalid value
        Unexpected caller
        Wrong object
        Context loss
      Finish
        Regression test
        Remove watches
        Remove temporary breakpoints

    Spring and Java
      Spring context
        Bean state
        Active profile
        Resolved properties
      Transaction view
        Transaction origin
        Propagation
        Persistence context
      Spring AOP
        JDK proxy
        CGLIB proxy
        Advice order
        Self invocation
      JPA Hibernate
        Entity state
        Lazy loading
        Flush
        Optimistic version
      CompletableFuture
        Executor thread
        Continuation
        CompletionException
      Reactor
        Operator callback
        Scheduler switch
        Reactor Context
      Virtual threads
        Virtual thread state
        Carrier awareness
        Pinning risk

    Advanced
      Async stack traces
        Scheduling frame
        Worker frame
        Continuation origin
      Type renderers
        Domain-friendly view
        Pure expression
        Bounded output
      Referring objects
        Reference chain
        GC roots
        Retention analysis
      Memory view
        Object instances
        Allocation context
      Hidden library frames
        Simplified stack
        Restore full stack when needed
      Thread dumps
        Deadlock
        Blocked threads
        Lock owners
      Remote JVM
        Attach
        JDWP
        Kubernetes port-forward

    Risks
      Getter side effects
        Cache mutation
        Hidden calculation
        Remote call
      Lazy SQL
        Collection initialization
        Persistence context change
        Hidden N plus 1
      Mutating expression
        Database write
        HTTP call
        Event publish
      Heavy toString
        Deep object graph
        Recursion
        PII exposure
      Context loss
        Executor boundary
        Reactor scheduler
        ThreadLocal
        MDC
      Shared mutable state
        Other threads continue
        Stale observation
      Debugger overhead
        Many watches
        Async capture
        Complex renderers
        Method calls
      False confidence
        Frame is not heap snapshot
        Reset Frame is not rollback
        Debugger can hide race conditions
```

---

## Как Frames работают

Каждый Java method call создаёт stack frame.

Упрощённо frame содержит:

```text

method identity

bytecode position

local variable slots

arguments

operand stack

class and method metadata

```

IDEA показывает высокоуровневую цепочку:

```text

DiscountPolicy.calculate:27

CheckoutService.checkout:68

CheckoutService$$SpringCGLIB$$0.checkout

TransactionInterceptor.invoke

CheckoutController.checkout:34

DispatcherServlet.doDispatch

...

```

```mermaid

flowchart BT

  A[DispatcherServlet] --> B[Spring proxy]

  B --> C[CheckoutController]

  C --> D[CheckoutService]

  D --> E[DiscountPolicy]

  E --> F[Current line]

```

---

## Frame не является heap snapshot

```java

Order order = repository.getRequired(orderId);

discountPolicy.calculate(order);

```

Caller и callee могут хранить одну ссылку:

```text

CheckoutService frame:

order → Object@7f3a



DiscountPolicy frame:

order → Object@7f3a

```

Если callee изменит `order`, caller frame тоже покажет новое значение.

Ключевой вывод:

```text

Frame сохраняет local reference,

но referenced object не становится исторической копией.

```

---

## Пользовательский путь в IntelliJ IDEA

### Шаг 1. Остановиться на meaningful boundary

```java

Discount discount = discountPolicy.calculate(order, coupon);

```

Путь:

```text

Клик в gutter

или caret → Ctrl+F8

```

Запуск:

```text

Shift+F9

```

После остановки:

```text

View → Tool Windows → Debug

```

---

### Шаг 2. Выбрать правильный thread

В Spring Boot могут одновременно работать:

```text

http-nio-8080-exec-1

kafka-listener-0-C-1

scheduling-1

ForkJoinPool.commonPool-worker-3

HikariPool-1 housekeeper

```

Проверить:

- thread name;

- request/message ID;

- tenant;

- endpoint;

- virtual/platform thread;

- это не health check.

Watches:

```java

Thread.currentThread().getName()

Thread.currentThread().isVirtual()

```

---

### Шаг 3. Прочитать stack сверху вниз

Пример:

```text

DiscountPolicy.calculate

CheckoutService.checkout

CheckoutService$$SpringCGLIB$$0.checkout

CglibAopProxy.intercept

TransactionInterceptor.invoke

CheckoutController.checkout

DispatcherServlet.doDispatch

```

Читать слоями:

```text

domain

→ application service

→ proxy/advice

→ controller

→ framework

```

Искать:

- неожиданный caller;

- повторный вызов;

- retry interceptor;

- отсутствие proxy;

- scheduler/listener вместо HTTP;

- recursion;

- reflection;

- async boundary.

---

### Шаг 4. Выбрать caller frame

Клик по:

```text

CheckoutService.checkout:68

```

Изменится:

- Variables;

- scope;

- `this`;

- available locals;

- Evaluate Expression context;

- Watches results.

Вопрос:

> Что caller видел перед вызовом policy?

---

### Шаг 5. Добавить watches

Путь:

```text

Variables/Watches → Plus → Add Watch

```

Или:

```text

выделить expression → Ctrl+Alt+F8 → Add to Watches

```

Для checkout:

```java

order.getId()

order.getStatus()

order.getSubtotal().amount()

order.getAppliedDiscount().percent()

"SUMMER10".equals(coupon)

order.getCustomer().isVip()

```

Хороший набор:

```text

identity

input

branch predicate

current state

derived result

thread/transaction context

```

---

### Шаг 6. Сравнить caller и callee

Caller:

```text

vip = false

coupon = SUMMER10

discount = 0

```

Callee:

```text

vip = true

coupon = SUMMER10

```

Гипотезы:

- object изменён;

- другой instance;

- getter имеет side effect;

- lazy loading;

- concurrency;

- renderer вызвал method.

---

## Frames подробно

### Current frame

Current frame определяет:

- locals;

- arguments;

- `this`;

- current class;

- source line;

- expression scope.

---

### Caller frame

Caller отвечает на вопросы:

```text

Почему вызвал метод?

Что передал?

Какое состояние было на границе?

Какой branch привёл сюда?

Был ли повторный вызов?

```

---

### Framework frames

Не удаляй framework frames как «мусор» до анализа.

#### Spring transactions

Наличие:

```text

TransactionInterceptor.invoke

```

подтверждает proxy-based transaction advice.

Отсутствие может указывать на:

- self-invocation;

- bean не Spring-managed;

- private/final method;

- вызов из constructor;

- wrong proxy path.

#### Retry

```text

RetryOperationsInterceptor

RetryTemplate

```

объясняют повторный вызов.

#### Security

Filter/security frames помогают увидеть, где сформирован principal и кто перехватил exception.

---

### Preview tab

При выборе frame IDEA открывает source в preview tab.

Чтобы закрепить:

```text

double-click frame

```

---

### Copy Stack

```text

Right-click Frames → Copy Stack

```

Использовать в:

- issue;

- debugging notes;

- postmortem;

- сравнении двух execution paths.

---

### Thread statuses

| Status          | Что искать               |
| --------------- | ------------------------ |
| RUNNING         | CPU loop, active work    |
| WAIT            | queue, future, condition |
| MONITOR/BLOCKED | lock owner               |
| SLEEPING        | retry backoff            |
| UNKNOWN         | JVM/debug limitation     |

Для deadlock/hang дополнительно нужен thread dump.

---

## Watches подробно

### Watch вычисляется в selected frame

```java

order.getId()

```

может работать в service и policy, но не в `DispatcherServlet`.

Ошибка scope — это не обязательно ошибка expression.

---

### Категории watches

#### Identity

```java

order.getId()

tenantId

correlationId

```

#### Invariant

```java

order.getTotal().isPositive()

order.getAppliedDiscount().percent() <= 100

order.getStatus().canTransitionTo(PAID)

```

#### Derived value

```java

order.getItems().stream()

        .mapToLong(i -> i.total().amount())

        .sum()

```

#### Thread

```java

Thread.currentThread().getName()

Thread.currentThread().isVirtual()

```

#### Transaction

```java

org.springframework.transaction.support.TransactionSynchronizationManager

        .isActualTransactionActive()

```

```java

org.springframework.transaction.support.TransactionSynchronizationManager

        .isCurrentTransactionReadOnly()

```

#### JPA

```java

entityManager.contains(order)

order.getVersion()

```

#### Exception

```java

exception.getClass().getName()

exception.getCause()

```

---

### Минимальный watch set

Для одного расследования:

```text

1 identity

1–2 inputs

1 current state

1 expected invariant

1 derived result

1 context

```

Не держи 40 expressions без причины.

---

## Variables vs Watches

| Variables            | Watches                   |
| -------------------- | ------------------------- |
| Автоматический scope | Выбранные expressions     |
| Locals и fields      | Derived values/invariants |
| Raw state            | Meaningful state          |
| Большой object graph | Фокус на гипотезе         |
| Не требуют настройки | Требуют понимания бага    |

Workflow:

```text

Variables → найти object

→ Inspect

→ сформулировать invariant

→ Add Watch

```

---

## Quick Evaluate и Evaluate Expression

### Quick Evaluate

```text

выделить expression → Ctrl+Alt+F8

```

или:

```text

Alt + click

```

---

### Evaluate Expression

Можно вводить expression/block:

```java

var invalid = order.getItems().stream()

        .filter(i -> i.getQuantity() <= 0)

        .toList();



invalid

```

Но это реальное выполнение кода.

---

### Безопаснее

```java

primitive comparison

record accessor

immutable value object accessor

collection size для уже загруженной коллекции

enum state

identity comparison

pure calculation

```

### Опасно

```java

repository.findById(...)

entityManager.flush()

remoteClient.call(...)

publisher.publish(...)

order.apply(...)

cache.computeIfAbsent(...)

```

> [!danger] Getter не гарантирует purity

> `getSomething()` может выполнить SQL, HTTP, lazy initialization или mutation.

---

## Getter side effects

```java

public Money getTotal() {

    if (cachedTotal == null) {

        cachedTotal = calculateTotal();

    }

    return cachedTotal;

}

```

Watch:

```java

order.getTotal()

```

меняет `cachedTotal`.

Ещё хуже:

```java

public Customer getCustomer() {

    return customerClient.load(customerId);

}

```

Watch делает HTTP.

---

## JPA lazy loading

Опасный watch:

```java

order.getItems().size()

```

Он может выполнить SQL и изменить:

- persistence context;

- initialized state;

- timing;

- N+1 behavior;

- connection usage.

Проверка без загрузки:

```java

jakarta.persistence.Persistence

        .getPersistenceUtil()

        .isLoaded(order, "items")

```

Также:

```java

entityManager.contains(order)

order.getVersion()

org.hibernate.Hibernate.isInitialized(order.getItems())

```

---

## Spring transaction watches

```java

TransactionSynchronizationManager.isActualTransactionActive()

```

```java

TransactionSynchronizationManager.isCurrentTransactionReadOnly()

```

```java

TransactionSynchronizationManager.getCurrentTransactionName()

```

`getResourceMap()` может раскрыть тяжёлый object graph и connection resources — использовать осторожно.

---

## Spring context expressions

Spring Debugger позволяет вычислять properties и обращаться к beans.

Полезно:

```text

feature flag value

resolved property

pure configuration bean

```

Опасно:

```java

orderRepository.findById(...)

paymentClient.authorize(...)

cache.clear()

```

Debugger expression вызывает реальный bean method.

---

## Inspect и Explore Elements

### Inspect

```text

Right-click variable/watch → Inspect

```

Полезно для:

- aggregate;

- exception;

- DTO;

- map;

- proxy;

- nested config.

### Explore Elements

Для collection IDEA может открыть paginated view с search/filter.

Не materialize огромную collection expression без понимания cost.

---

## Object identity и Mark Object

```text

Right-click object → Mark Object

```

IDEA создаёт label:

```text

order_DebugLabel

```

Watches:

```java

order == order_DebugLabel

System.identityHashCode(order)

```

Полезно при:

- shared mutable state;

- merge/detach;

- mapper replacement;

- cache;

- instance filters.

Marked object может удерживаться debugger-ом и влиять на GC.

---

## Referring Objects

```text

Right-click object → Show Referring Objects

```

Помогает найти chains до GC roots:

```text

static map

ThreadLocal

listener registry

cache

classloader

```

Для полного leak analysis лучше heap dump/profiler.

---

## Set Value

```text

Variables → select variable → F2

```

Use case:

```text

discount 20 → 10

```

Цель — проверить downstream hypothesis.

Риски:

- нарушить invariant;

- создать невозможное состояние;

- remote/prod mutation;

- связанные fields не обновятся;

- не доказать root cause.

---

## Method Return Values

Путь:

```text

Debug tool window

→ More

→ Debugger Settings

→ Show Method Return Values

```

После `F8` можно увидеть:

```text

discountPolicy.calculate returned Discount(20%)

```

Полезно для быстрого binary search по boundaries.

---

## Custom Type Renderers

Путь:

```text

Ctrl+Alt+S

→ Build, Execution, Deployment

→ Debugger

→ Data Views

→ Java Type Renderers

```

Вместо:

```text

Order@7f3a

```

показать:

```text

Order{id=ORD-918,status=PENDING,total=120}

```

Renderer должен быть:

```text

pure

bounded

cheap

без SQL/HTTP

без secrets

без глубоких collections

```

---

## Automatic toString

Плохой `toString()`:

```java

return "Order{customer=" + customer + ",items=" + items + "}";

```

Для JPA это может вызвать:

- lazy SQL;

- recursion;

- StackOverflowError;

- huge output;

- PII leak.

Отключай auto-toString или создавай safe renderer.

---

## Async Frames

Обычный worker stack:

```text

DiscountTask.run

ThreadPoolExecutor.runWorker

Thread.run

```

не показывает scheduling origin.

IDEA async stack traces связывают:

```mermaid

flowchart LR

  A[HTTP thread] --> B[executor.submit]

  B -. captured async link .-> C[worker thread]

  C --> D[callback]

  D --> E[current breakpoint]

```

Включить:

```text

Ctrl+Alt+S

→ Build, Execution, Deployment

→ Debugger

→ Async Stack Traces

```

---

### Async stack не равен runtime context

| Механизм            | Назначение               |
| ------------------- | ------------------------ |
| IDEA async frames   | Debug navigation         |
| OpenTelemetry trace | Distributed telemetry    |
| MDC                 | Logging context          |
| Reactor Context     | Reactive context         |
| Spring transaction  | Thread-bound transaction |
| SecurityContext     | Authentication context   |

---

### Async overhead

Overhead растёт при:

- длинных `CompletableFuture` chains;

- many continuations;

- высокой concurrency;

- capture locals;

- custom hidden capture points.

IDEA может throttling-ить capture и показывать:

```text

Could not capture

```

---

## CompletableFuture

```java

CompletableFuture

        .supplyAsync(() -> loadOrder(orderId), executor)

        .thenApply(order -> policy.calculate(order))

        .thenAccept(this::publish);

```

Проверять:

```java

Thread.currentThread().getName()

order.getId()

```

И:

- scheduling origin;

- callback input;

- executor;

- `CompletionException.getCause()`;

- duplicate completion;

- cancellation;

- mutable captured state.

---

## Reactor

Обычный thread stack не равен logical pipeline.

Использовать вместе:

- IDEA frames;

- Reactor checkpoints;

- StepVerifier;

- OpenTelemetry;

- structured logs;

- Reactor Context.

Не выполнять blocking expression на event-loop thread.

---

## Virtual Threads

Watch:

```java

Thread.currentThread().isVirtual()

```

Проверять:

- virtual thread;

- blocking point;

- pinning;

- thread locals;

- suspend policy.

Suspend All при тысячах virtual threads особенно disruptive.

---

## Spring AOP Frames

Пример:

```text

CheckoutService.checkout

CheckoutService$$SpringCGLIB$$0.checkout

TransactionInterceptor.invoke

RetryOperationsInterceptor.invoke

```

Порядок frames показывает порядок advice:

```text

retry outside transaction

или

transaction outside retry

```

Это влияет на transaction-per-retry, locks и side effects.

---

## User journey example

Симптом:

> Checkout total равен `140`, ожидается `120`.

### Controller frame

Watches:

```java

request.customerId()

request.coupon()

request.items().size()

```

Input корректен.

### Service frame

```java

order.getSubtotal().amount()

order.getAppliedDiscount().amount()

order.getTotal().amount()

```

Subtotal корректен, discount неверный.

### Policy frame

```java

customer.isVip()

"SUMMER10".equals(coupon)

rules.stream().filter(r -> r.matches(order)).count()

```

Совпадают две rules.

Root cause:

```java

rules.stream()

        .filter(r -> r.matches(order))

        .map(r -> r.discount(order))

        .reduce(Discount.none(), Discount::combine);

```

Требовалась первая highest-priority rule.

Regression test фиксирует сценарий.

---

## Frame-driven debugging algorithm

```mermaid

flowchart TD

  A[Breakpoint hit] --> B[Verify thread and ID]

  B --> C[Read full stack]

  C --> D[Select application frame]

  D --> E[Add invariant watches]

  E --> F{Invariant correct?}

  F -->|Yes| G[Move forward]

  F -->|No| H[Move to caller]

  H --> I[Compare args and identity]

  I --> J[Find first broken boundary]

  J --> K[Confirm with focused test]

  K --> L[Regression test]

```

---

## Production case

### Симптом

Без debugger endpoint выполнял 600 SQL queries. С debugger — 12.

### Причина

Watches:

```java

order.getItems().size()

customer.getAddresses().size()

```

Renderer/`toString()` раскрывал lazy relations.

При остановке debugger:

1. вычислял watches;

2. вызывал getters;

3. загружал Hibernate collections;

4. менял persistence context;

5. скрывал N+1.

### Правильная диагностика

Удалили lazy watches и использовали:

```java

Persistence.getPersistenceUtil().isLoaded(order, "items")

```

Дополнительно:

- отключили auto-toString;

- включили SQL statistics;

- написали integration test с query counter;

- проверили без breakpoint.

Вывод:

> Наблюдение через debugger может менять исследуемую систему.

---

## Что упускают на Middle, но обязаны знать на Senior

1. Выбор frame меняет scope Watches и Evaluate Expression.

2. Frame хранит references, не heap snapshots.

3. Framework frames доказывают transaction/retry/security advice.

4. Watches должны выражать invariants.

5. Getter, renderer и `toString()` могут делать SQL/HTTP.

6. Debugger может инициализировать lazy JPA relations.

7. Mark Object полезен для identity, но влияет на lifetime.

8. IDEA async stack, OTel trace, MDC и Reactor Context — разные вещи.

9. Set Value и Evaluate Expression изменяют live JVM.

10. Full stack надо смотреть до скрытия library frames.

11. Другие threads могут менять shared state при Suspend Thread.

12. Debug session должна закончиться regression test-ом.

---

## Типичные ошибки

### 1. Смотреть только верхний frame

Пропускаются caller, retry и proxy.

### 2. Десятки watches

Overhead и noise.

### 3. Lazy collection в watch

```java

order.getItems().size()

```

может выполнить SQL.

### 4. Remote call в Evaluate

```java

inventoryClient.getAvailability(id)

```

реально вызывает сеть.

### 5. Считать frame snapshot-ом

Heap object мог измениться.

### 6. `toString()` с entity graph

Lazy SQL, recursion, PII.

### 7. Equals вместо identity

Для identity:

```java

a == b

System.identityHashCode(a)

```

### 8. Set Value без связанных fields

Создаёт невозможное domain state.

### 9. Debugger вместо thread dump

Для hang/deadlock thread dump часто лучше.

### 10. Не написать regression test

Root cause забудется, bug вернётся.

---

## Практика руками

1. Создай chain из четырёх methods и переключай frames.

2. Добавь watch на callee local и выбери caller frame.

3. Mark Object и сравни identity.

4. Измени object в callee и посмотри caller frame.

5. Добавь 5 watches по order invariant.

6. Создай getter с side effect.

7. Проверь lazy JPA relation до/после `.size()`.

8. Отключи auto-toString.

9. Создай safe custom renderer.

10. Используй Inspect и Explore Elements.

11. Включи Method Return Values.

12. Используй Set Value как controlled experiment.

13. Найди `TransactionInterceptor` в stack.

14. Создай self-invocation и сравни frames.

15. Включи async stack traces для CompletableFuture.

16. Запусти virtual thread и проверь `isVirtual()`.

17. Используй Referring Objects для static cache.

18. Сравни Frames с thread dump.

19. Напиши regression test после расследования.

20. Удали временные watches/renderers.

---

## Interview questions

1. Что такое stack frame?

2. Что меняется при выборе frame?

3. Чем Variables отличаются от Watches?

4. Почему watch может менять приложение?

5. Как проверить object identity?

6. Почему lazy JPA relation опасна в debugger?

7. Что дают Spring framework frames?

8. Чем async frames отличаются от distributed trace?

9. Когда нужен custom renderer?

10. Как строить watches по invariant?

---

## 50 follow-up questions

1. Что JVM хранит во frame?

2. Frame — heap snapshot?

3. Почему object в caller frame меняется?

4. Где вычисляется Evaluate Expression?

5. Почему watch не видит local variable?

6. Как выбрать caller frame?

7. Как закрепить source tab?

8. Как скопировать stack?

9. Зачем смотреть framework frames?

10. Как увидеть transaction advice?

11. Как stack показывает retry?

12. Frames vs Threads?

13. Что означают statuses?

14. Когда нужен thread dump?

15. Что такое inline values?

16. Что такое automatic evaluation?

17. Почему methods не вызываются автоматически бездумно?

18. Что такое watch?

19. Сколько watches держать?

20. Как добавить watch?

21. Quick Evaluate vs Watch?

22. Что делает Inspect?

23. Для чего Explore Elements?

24. Как смотреть JSON?

25. Что такое Mark Object?

26. Может ли label влиять на GC?

27. Как сравнить identity?

28. `==` vs `equals`?

29. Что делает Set Value?

30. Почему Set Value опасен?

31. Что такое return values?

32. Что такое renderer?

33. Почему renderer тяжёлый?

34. Почему `toString()` вызывает SQL?

35. Как проверить lazy association без loading?

36. Как проверить managed entity?

37. Какие transaction watches полезны?

38. Можно ли вызвать Spring bean?

39. Почему это опасно?

40. Как работают async frames?

41. Что такое capture point?

42. Что такое insertion point?

43. Почему async capture overhead?

44. Как работать с remote async JVM?

45. Почему Reactor flow не равен stack?

46. Как virtual threads видны в debugger?

47. Как debugger скрывает race?

48. Как debugger скрывает N+1?

49. Когда profiler лучше Frames?

50. Как правильно завершить debugging session?

---

## Шпаргалка на 30 секунд

- Frame = один active method call и его scope.

- Выбор frame меняет Variables, Watches и Evaluate context.

- Frame хранит references, не historical object copies.

- Читай stack: domain → service → proxy → controller.

- Watches проверяют invariants, а не заменяют object browser.

- Обычно достаточно 3–7 watches.

- Getter/watch/renderer может выполнить SQL или side effect.

- JPA: используй `isLoaded`, не раскрывай lazy collection бездумно.

- Identity: `==`, `identityHashCode`, Mark Object.

- Spring frames показывают transaction/retry/security advice.

- IDEA async frames ≠ OTel trace ≠ MDC ≠ Reactor Context.

- Set Value — эксперимент, не фикс.

- Renderer должен быть pure и cheap.

- Для hang/deadlock сначала thread dump.

- После root cause — regression test и cleanup.

---

## Что почитать дальше

1. [IntelliJ IDEA — Examine suspended program](https://www.jetbrains.com/help/idea/examining-suspended-program.html) — Frames, Variables, Watches, Evaluate Expression, Inspect и object labels.

2. [IntelliJ IDEA — Customize views](https://www.jetbrains.com/help/idea/customizing-views.html) — automatic evaluation, thread view, `toString()` и Java type renderers.

3. [IntelliJ IDEA — Debug asynchronous code](https://www.jetbrains.com/help/idea/debug-asynchronous-code.html) — async frames, capture/insertion points, remote agent и overhead.

4. [IntelliJ IDEA — Spring debugger](https://www.jetbrains.com/help/idea/spring-debugger.html) — Spring context, properties, beans и transaction runtime information.

5. [IntelliJ IDEA — Breakpoints](https://www.jetbrains.com/help/idea/using-breakpoints.html) — conditions, labels, filters и non-suspending diagnostics.

6. [IntelliJ IDEA — Step through the program](https://www.jetbrains.com/help/idea/stepping-through-the-program.html) — stepping, reset frame и return values.

7. [IntelliJ IDEA — Thread dumps](https://www.jetbrains.com/help/idea/thread-dumps.html) — blocked threads, locks и deadlocks.

8. [IntelliJ IDEA — Remote debug](https://www.jetbrains.com/help/idea/tutorial-remote-debug.html) — attach к remote JVM.

---

## Недостающие смежные темы

- [[13_IntelliJ_Tooling_Debug/Breakpoints Advanced|Breakpoints Advanced]] — conditions, filters, logpoints и user journey.

- [[13_IntelliJ_Tooling_Debug/IntelliJ Debugging Master Map|IntelliJ IDEA Debugger Master Map]] — центральная карта debugger.

- Spring MVC Request Lifecycle — controller/filter/dispatcher frames.

- [[06_Spring_Enterprise/Spring AOP|Spring AOP Proxies]] — CGLIB/JDK proxy и advice order.

- [[06_Spring_Enterprise/Spring Transactions|Spring Transactions]] — transaction context и propagation.

- [[04_Concurrency/CompletableFuture|CompletableFuture]] — async continuations и executors.

- Reactor Debugging — scheduler, Context и checkpoints.

- JPA Hibernate Debugging — managed state, lazy loading и N+1.

- [[05_JVM_Performance_Debug/Thread Dump Analysis|JVM Thread Dump]] — hang/deadlock analysis.

- [[13_IntelliJ_Tooling_Debug/Remote Debug Java|Remote JVM Debug]] — JDWP и security.

- [[12_Observability_Production/Production Debugging Master Map|Production Debugging Master Map]] — выбор между debugger, logs, traces, dumps и profiler.
