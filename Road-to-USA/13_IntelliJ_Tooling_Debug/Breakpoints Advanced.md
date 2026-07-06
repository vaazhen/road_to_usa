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

  - "[[13_IntelliJ_Tooling_Debug/IntelliJ Debugging Master Map|IntelliJ IDEA Debugger Master Map]]"

  - "[[12_Observability_Production/Production Debugging Master Map|Production Debugging Master Map]]"

  - "Spring MVC Request Lifecycle"

  - "[[06_Spring_Enterprise/Spring Transactions|Spring Transactions]]"

  - "[[12_Observability_Production/Correlation ID Trace ID|Correlation ID Trace ID]]"

  - "[[12_Observability_Production/Production Debugging Master Map|Concurrency Debugging]]"

  - "[[04_Concurrency/CompletableFuture|CompletableFuture]]"

  - "Reactor Debugging"

  - "Kafka Debugging"

  - "[[05_JVM_Performance_Debug/Thread Dump Analysis|JVM Thread Dump]]"

  - "[[13_IntelliJ_Tooling_Debug/Remote Debug Java|Remote JVM Debug]]"

  - "[[12_Observability_Production/Structured Logging|Structured Logging]]"

---

# Breakpoints Advanced

## TL;DR

Breakpoint в IntelliJ IDEA — не просто красная точка, которая останавливает JVM на строке. Это управляемый diagnostic trigger: он может срабатывать только для конкретного заказа, tenant, thread, object instance, caller, exception или определённого количества проходов; может не останавливать приложение, а писать значения и stack trace; может включаться только после другого breakpoint.

На Senior-уровне breakpoint выбирается от пользовательского сценария. Если пользователь сообщает: «заказ `ORD-918` иногда получает неправильную скидку», не надо ставить десять обычных breakpoint-ов и шагать через весь Spring. Нужно провести один контролируемый путь:

1. зафиксировать входной запрос;

2. остановиться только на `ORD-918`;

3. проверить нормализованный input;

4. пройти controller → application service → transaction → domain rule;

5. проверить результат repository/downstream call;

6. проследить async continuation или Kafka message;

7. подтвердить место, где состояние впервые стало неправильным.

Production-правило: debugger меняет timing и может скрывать race condition, timeout и lock contention. Method breakpoints, field watchpoints, сложные conditions, `toString()`, watches и method calls в Evaluate Expression могут давать заметный overhead или side effects. Remote debug в production допускается только как исключение, через защищённый канал, с ограниченным временем и пониманием suspend policy.

---

## Mental model

Представь расследование маршрута посылки.

Обычный line breakpoint — охранник, который останавливает каждую машину на конкретном шлагбауме.

Conditional breakpoint — охранник, который останавливает только машину с номером `ORD-918`.

Exception breakpoint — сигнализация, которая срабатывает в момент возникновения аварии, пока водитель, груз и окружающая обстановка ещё на месте.

Field watchpoint — камера, которая показывает, кто изменил конкретную коробку.

Logpoint — камера без шлагбаума: записывает номер машины и маршрут, но не останавливает движение.

Dependent breakpoint — второй пост, который включается только после того, как нужная машина прошла первый пост.

Thread suspend — остановить одну машину.

Suspend all — перекрыть всю трассу.

Где метафора ломается:

- остановка потока меняет конкуренцию и timeout behavior;

- evaluation может вызывать методы и менять состояние;

- Reset Frame не откатывает database writes, HTTP calls, Kafka publish и другие side effects;

- breakpoint в proxy/generated code может не соответствовать ожидаемому source line;

- debugger не заменяет trace, metrics, logs и deterministic test.

> [!warning] Senior-формулировка

> Breakpoint — это гипотеза, привязанная к конкретной точке изменения состояния. Хорошая debugging session не «ходит по коду», а ищет первую границу, после которой данные перестают соответствовать invariant.

---

## Карта возможностей

```mermaid
mindmap
  root((IntelliJ IDEA Breakpoints))
    Types
      Line breakpoint
        Stop on executable line
        Best default choice
      Method breakpoint
        Method entry
        Method exit
        Implementations
        Higher overhead
      Field watchpoint
        Field access
        Field modification
        Find unknown writer
      Exception breakpoint
        Caught exceptions
        Uncaught exceptions
        Stop at throw site

    Conditions
      Boolean expression
      Business ID
        orderId
        paymentId
        messageId
      Tenant or user
      Thread name
      Object state
      Exception message
      Pass count
      Hit only when invariant fails

    Filters
      Instance filter
        One object instance
      Class filter
        Include classes
        Exclude classes
      Caller filter
        Immediate caller
      Catch class filter
        Specific exception handler

    Suspend policy
      All threads
        Consistent process snapshot
        High operational impact
      Current thread
        Request-specific debugging
        Other threads continue
      Non-suspending
        Logpoint
        Timing-sensitive bugs

    Actions
      Log breakpoint hit
      Log message
      Log stack trace
      Evaluate and log
      Remove once hit
      Enable dependent breakpoint
      Disable dependent breakpoint

    User journey
      Reproduce scenario
        HTTP Client
        Integration test
        curl request
        Kafka fixture
      Entry boundary
        Controller
        Listener
        Scheduler
        Command handler
      Verify input
        Request body
        Headers
        Principal
        Tenant
        Correlation ID
      Application flow
        Controller
        Application service
        Transaction
        Domain rule
        Repository
        External API
        Event publisher
      Find first broken invariant
        Value before operation
        Value after operation
        Unexpected branch
        Unexpected mutation
      Confirm root cause
        Call stack
        Object identity
        Thread
        Transaction
        Exception origin
      Finish
        Regression test
        Remove temporary breakpoints

    Workflow
      Frames
        Read call stack
        Select caller frame
        Inspect proxy frames
      Variables
        Local variables
        Object fields
        Transaction state
      Watches
        Business invariant
        Derived values
        Collection state
      Evaluate Expression
        Inspect expression
        Avoid side effects
      Set Value
        Controlled experiment
      Smart Step Into
        Select exact method
        Enter lambda
      Step Over
      Step Out
      Run to Cursor
      Force Run to Cursor
      Reset Frame
        Does not rollback side effects

    Spring and Java
      Spring MVC
        Filter chain
        DispatcherServlet
        Controller
      Spring AOP
        Proxy
        TransactionInterceptor
        Retry interceptor
      Transactions
        Active transaction
        Persistence context
        Dirty entities
        Propagation
      JPA Hibernate
        Lazy loading
        Entity version
        Flush
      CompletableFuture
        Executor thread
        CompletionException
        Context loss
      Reactor
        Assembly
        Subscription
        Scheduler switch
        Reactor Context
      Virtual threads
        Virtual thread state
        Carrier thread
        Pinning awareness

    Advanced
      Async stack traces
        Submit location
        Continuation
        Executor boundary
      Stream trace
        Filtered elements
        Mapping results
        Selected value
      Spring transaction view
        Transaction origin
        Entities
        Read-only state
      Breakpoint groups
        One group per investigation
      Mute breakpoints
      Debugger overhead monitor
      Remote JVM debug
        JDWP
        SSH tunnel
        kubectl port-forward
      Attach to process

    Risks
      Timing changes
      Hidden race condition
      Held database locks
      Request timeout
      Probe failure
      Heavy conditions
      Getter side effects
      Lazy SQL from watches
      Duplicate side effects after Reset Frame
      Exposed JDWP port
```

---

## Главный пользовательский путь в IntelliJ IDEA

Разберём реальный сценарий.

Пользователь сообщает:

> Для заказа `ORD-918` API возвращает скидку `20%`, хотя должна быть `10%`. Ошибка воспроизводится запросом `POST /api/orders/ORD-918/checkout`.

Цель debugging session:

> Найти первую точку, в которой корректное значение `10%` превращается в `20%`.

Не цель:

> Посмотреть весь код checkout-сервиса.

---

## Шаг 0. Подготовить воспроизводимый сценарий

До breakpoint-ов зафиксируй:

- endpoint;

- HTTP method;

- body;

- headers;

- user/tenant;

- database fixture;

- feature flags;

- active Spring profile;

- expected result;

- actual result;

- correlation/trace ID;

- точную версию приложения.

Пример HTTP Client файла IntelliJ IDEA:

```http

### Reproduce wrong checkout discount

POST http://localhost:8080/api/orders/ORD-918/checkout

Content-Type: application/json

X-Tenant-ID: tenant-eu

X-Correlation-ID: debug-ord-918



{

  "customerId": "CUS-42",

  "coupon": "SUMMER10",

  "items": [

    {

      "productId": "SKU-7",

      "quantity": 2

    }

  ]

}

```

Проверяемый baseline:

```json

{

  "orderId": "ORD-918",

  "discountPercent": 20

}

```

Ожидается:

```json

{

  "orderId": "ORD-918",

  "discountPercent": 10

}

```

> [!tip] Правило

> Сначала сделай сценарий повторяемым одним действием: HTTP Client request, integration test, unit test, curl script или message fixture. Только потом запускай debugger.

---

## Шаг 1. Запустить приложение в Debug

Пользовательский путь в IDEA:

```text

Run → Edit Configurations

→ выбрать Spring Boot/Application configuration

→ проверить Active profiles / Environment variables / VM options

→ Apply

→ Debug

```

Основные действия Windows/Linux:

| Действие                         | Shortcut                   |
| -------------------------------- | -------------------------- |
| Выбрать debug configuration      | `Alt+Shift+F9`             |
| Debug текущего context           | `Shift+F9`                 |
| Остановить process               | `Ctrl+F2`                  |
| Открыть Run/Debug Configurations | `Alt+Shift+F10`, затем `0` |
| Показать execution point         | `Alt+F10`                  |

Перед стартом проверь:

```text

SPRING_PROFILES_ACTIVE=local

DATABASE_URL

FEATURE_DISCOUNT_V2

KAFKA bootstrap servers

external service stubs

```

Если локальный сценарий должен быть deterministic, используй:

- Testcontainers;

- WireMock/MockWebServer;

- local Kafka;

- fixed Clock;

- seeded database;

- disabled retries или короткие timeout-ы;

- один instance приложения.

---

## Шаг 2. Поставить boundary breakpoint на входе

Первый breakpoint ставится не «где подозреваю баг», а на стабильной границе пользовательского запроса.

```java

@RestController

@RequestMapping("/api/orders")

class CheckoutController {



    private final CheckoutService checkoutService;



    @PostMapping("/{orderId}/checkout")

    CheckoutResponse checkout(

            @PathVariable String orderId,

            @RequestHeader("X-Tenant-ID") String tenantId,

            @RequestBody CheckoutRequest request

    ) {

        return checkoutService.checkout(orderId, tenantId, request);

    }

}

```

Пользовательский путь:

```text

Клик в gutter напротив return

или поставить caret на строку → Ctrl+F8

```

Но обычный breakpoint будет останавливать все checkout requests. Добавь condition.

```text

Right-click breakpoint

→ Condition

→ orderId.equals("ORD-918")

```

Более безопасное условие:

```java

"ORD-918".equals(orderId)

```

Если нужен tenant:

```java

"ORD-918".equals(orderId) && "tenant-eu".equals(tenantId)

```

> [!warning] Condition выполняется каждый раз

> Condition на горячем endpoint может давать overhead. Не вызывай database, HTTP или тяжёлую serialization внутри condition.

---

## Шаг 3. Проверить входной контекст

Когда breakpoint сработал, не нажимай сразу `F7`.

Сначала проверь Debug tool window:

```text

Debug tool window

├── Threads / Frames

├── Variables

├── Watches

└── Console

```

Минимальный checklist текущего frame:

- breakpoint попал в нужный request;

- thread name ожидаемый;

- `orderId = ORD-918`;

- `tenantId = tenant-eu`;

- coupon не потерян;

- body десериализовался правильно;

- active user/security principal правильный;

- trace/correlation ID присутствует;

- нет неожиданного proxy/advice frame.

В Variables:

```text

request

  customerId = CUS-42

  coupon = SUMMER10

  items.size = 1

```

Быстрые действия:

| Действие            | Пользовательский путь                        |
| ------------------- | -------------------------------------------- |
| Посмотреть value    | Навести курсор                               |
| Quick Evaluate      | Выделить expression → `Ctrl+Alt+F8`          |
| Inspect object      | Right-click variable → Inspect               |
| Pin field           | Клик по icon типа поля                       |
| Copy value          | Right-click → Copy Value                     |
| Compare long value  | Copy expected → Compare Value with Clipboard |
| Jump to declaration | Right-click → Jump to Source `F4`            |
| Jump to type        | `Shift+F4`                                   |

---

## Шаг 4. Создать Watches под invariant

Не раскрывай вручную огромный object graph на каждом breakpoint. Добавь выражения, которые отвечают на гипотезу.

Пользовательский путь:

```text

Debug tool window → Variables

→ плюс Add Watch

```

Watches:

```java

orderId

tenantId

request.coupon()

request.items().size()

request.items().stream()

        .mapToInt(CheckoutItemRequest::quantity)

        .sum()

```

Для domain object позже:

```java

order.getStatus()

order.getAppliedDiscount().percent()

order.getItems().stream()

        .mapToLong(OrderItem::totalInCents)

        .sum()

order.calculateSubtotal()

```

> [!danger] Watches могут выполнять код

> Getter, `toString()`, stream, lazy JPA relation или custom method могут вызвать SQL, изменить cache, взять lock или бросить exception. Добавляй только понятные и дешёвые expressions.

---

## Шаг 5. Smart Step Into вместо слепого F7

Строка:

```java

return checkoutService.checkout(orderId, tenantId, request);

```

Обычный `Step Into` может завести в proxy, generated accessor или framework code.

Используй:

```text

Shift+F7 → выбрать CheckoutService.checkout

```

Основные stepping actions:

| Действие            |       Shortcut | Когда использовать                  |
| ------------------- | -------------: | ----------------------------------- |
| Step Over           |           `F8` | Выполнить строку без захода         |
| Step Into           |           `F7` | Войти в единственный важный вызов   |
| Smart Step Into     |     `Shift+F7` | Выбрать вызов на сложной строке     |
| Step Out            |     `Shift+F8` | Вернуться к caller                  |
| Run to Cursor       |       `Alt+F9` | Быстро дойти до выбранной строки    |
| Force Run to Cursor |  `Ctrl+Alt+F9` | Игнорировать breakpoint-ы по пути   |
| Force Step Into     | `Alt+Shift+F7` | Войти в skipped/library method      |
| Resume              |           `F9` | Продолжить до следующего breakpoint |

Senior default:

- не шагать по getter-ам;

- не идти line-by-line через framework;

- ставить следующий breakpoint на boundary;

- использовать `Run to Cursor`;

- использовать call stack, а не только execution line.

---

## Шаг 6. Пройти application service

```java

@Service

class CheckoutService {



    private final OrderRepository orderRepository;

    private final DiscountPolicy discountPolicy;

    private final InventoryClient inventoryClient;



    @Transactional

    public CheckoutResponse checkout(

            String orderId,

            String tenantId,

            CheckoutRequest request

    ) {

        Order order = orderRepository.getRequired(orderId, tenantId);



        Discount discount = discountPolicy.calculate(order, request.coupon());



        order.applyDiscount(discount);



        inventoryClient.reserve(order);



        return CheckoutResponse.from(order);

    }

}

```

Поставь не один, а три meaningful breakpoint-а:

1. после загрузки `order`;

2. после `discountPolicy.calculate`;

3. после `order.applyDiscount`.

Условия на каждом:

```java

"ORD-918".equals(orderId)

```

Это binary search по состоянию:

```mermaid

flowchart LR

  A[HTTP input correct] --> B[Order loaded]

  B --> C[Discount calculated]

  C --> D[Discount applied]

  D --> E[Response mapped]



  B -->|correct 10| C

  C -->|wrong 20| F[Bug inside discountPolicy]

```

Если `discount` уже `20` сразу после `calculate`, не надо исследовать mapping и controller. Граница локализована.

---

## Шаг 7. Посмотреть Spring transaction в IDEA

На строке внутри `@Transactional` метода IntelliJ IDEA может показать transaction context в Variables.

Пользовательский путь:

```text

Остановиться внутри @Transactional

→ Debug tool window

→ Variables

→ transaction node

```

Проверь:

- active transaction;

- read-only status;

- propagation;

- isolation;

- transaction origin;

- persistence context/entities;

- текущий entity state.

Особенно важно для bugs:

- entity неожиданно dirty;

- flush происходит раньше ожидаемого;

- lazy collection загружена;

- transaction отсутствует из-за self-invocation;

- `REQUIRES_NEW` создал отдельную physical transaction;

- async code вышел из transaction context.

> [!note] IntelliJ Spring Debugger

> Runtime information о Spring beans и transaction details зависит от edition/plugins и текущей поддержки Spring debugger.

---

## Шаг 8. Зайти в domain rule

```java

@Component

class DiscountPolicy {



    Discount calculate(Order order, String coupon) {

        if (order.customer().isVip()) {

            return Discount.percent(20);

        }



        if ("SUMMER10".equals(coupon)) {

            return Discount.percent(10);

        }



        return Discount.none();

    }

}

```

Перед тем как шагать, сформулируй expected branches:

```text

order.customer().isVip() == false

coupon == SUMMER10

result == 10

```

Watches:

```java

order.customer().isVip()

coupon

"SUMMER10".equals(coupon)

```

Если `isVip()` неожиданно `true`, следующий вопрос:

> Кто и когда сформировал customer status?

Не исправляй значение сразу. Сначала найди origin.

---

## Conditional breakpoint

Обычный condition:

```java

order.id().equals("ORD-918")

```

Составной:

```java

order.id().equals("ORD-918")

        && order.customer().isVip()

        && "SUMMER10".equals(coupon)

```

Condition по thread:

```java

Thread.currentThread().getName().contains("http-nio")

```

Condition по exception:

```java

this.getMessage() != null

        && this.getMessage().contains("ORD-918")

```

Condition по collection:

```java

order.getItems().stream()

        .anyMatch(item -> item.getQuantity() < 0)

```

Плохой condition:

```java

orderRepository.findById(orderId).isPresent()

```

Почему плохо:

- выполняет SQL;

- меняет timing;

- может изменить persistence context;

- может взять connection;

- может скрыть root cause.

---

## Logging breakpoint / Logpoint

Когда остановка ломает timing или endpoint слишком горячий, используй non-suspending breakpoint.

Пользовательский путь:

```text

Выделить expression

→ Shift + click по gutter

```

Или:

```text

Right-click breakpoint

→ снять Suspend

→ Evaluate and log

```

Пример expression:

```java

"order=" + orderId

        + ", vip=" + order.customer().isVip()

        + ", coupon=" + coupon

        + ", discount=" + discount.percent()

```

Можно включить:

- Breakpoint hit message;

- stack trace;

- Evaluate and log.

Когда logpoint лучше обычного breakpoint:

- race/timing-sensitive bug;

- цикл с тысячами итераций;

- нужно увидеть sequence values;

- нельзя блокировать все threads;

- remote environment;

- нужно узнать caller paths.

Ограничения:

- всё равно есть debugger overhead;

- expression может иметь side effects;

- это не production logging strategy;

- disconnect удалит diagnostic channel;

- output может быть большим.

---

## Pass Count

Сценарий: значение ломается примерно на каждой 100-й обработке.

Пользовательский путь:

```text

Ctrl+Shift+F8

→ выбрать breakpoint

→ More

→ Pass count = 100

```

Семантика:

```text

breakpoint сработает каждый 100-й hit

```

Если одновременно Condition и Pass Count:

1. сначала проверяется condition;

2. затем считается pass count среди совпавших hits.

Пример:

```java

"tenant-eu".equals(tenantId)

```

Pass count:

```text

50

```

Сработает на каждом 50-м запросе `tenant-eu`, а не на каждом 50-м запросе вообще.

---

## Dependent breakpoints

Нужно остановиться в `DiscountPolicy.calculate`, но только после входа через конкретный checkout endpoint, а не из batch job.

Создай:

- Breakpoint A: controller для `ORD-918`, non-suspending;

- Breakpoint B: `DiscountPolicy.calculate`, disabled until A hits.

Пользовательский путь:

```text

Ctrl+Shift+F8

→ выбрать B

→ Disable until hitting the following breakpoint

→ выбрать A

→ при необходимости Disable again

```

```mermaid

flowchart LR

  A[Controller breakpoint] -->|enables| B[DiscountPolicy breakpoint]

  C[Batch job] -. does not trigger A .-> B

```

Это чище, чем condition, проверяющий огромный call stack.

---

## Caller filter

Один метод вызывается из десяти use cases:

```java

discountPolicy.calculate(...)

```

Нужно остановиться только если immediate caller:

```text

CheckoutService.checkout

```

Пользовательский путь:

```text

Ctrl+Shift+F8

→ Filters

→ Caller filters

→ com.example.checkout.CheckoutService.checkout(...)

```

Важно: caller filter смотрит immediate caller, не весь stack.

Quick intention:

```text

Caret на breakpoint → Alt+Enter

→ Stop only if called from

```

---

## Instance filter

Сценарий: в памяти есть много `Order`, но ломается один tracked object.

Сначала остановись там, где нужный `Order` доступен.

В Variables выбери object и используй:

```text

Right-click / breakpoint intention

→ Stop only in the current object

```

IDEA применит instance ID filter.

Полезно для:

- mutable aggregate;

- cache entry;

- state machine;

- connection/session object;

- object reused across calls;

- конкурентного изменения одного instance.

Ограничение: работает только в non-static context.

---

## Class filter

Полезно, когда breakpoint стоит в interface/default/base implementation и есть много subclasses/proxies.

Примеры:

```text

com.example.checkout.*

-com.example.checkout.test.*

-java.*

```

Quick intentions:

```text

Alt+Enter

→ Stop only in the class

→ Do not stop in the class

```

---

## Field watchpoint

Сценарий: `order.discount` каким-то образом становится `20`, но неизвестно где.

```java

class Order {



    private Discount discount;



    void applyDiscount(Discount discount) {

        this.discount = discount;

    }

}

```

Пользовательский путь:

```text

Caret на declaration поля discount

→ Ctrl+F8

```

В свойствах выбери:

- Field access;

- Field modification.

Лучше начать только с modification.

Что watchpoint даёт:

- точный write site;

- call stack;

- новое/старое состояние вокруг write;

- thread, который изменил поле.

Риски:

- высокий overhead;

- очень частое поле сделает debugging медленным;

- reflection modifications могут не отслеживаться;

- JPA enhancement/proxy может усложнить поведение;

- не работает как database watchpoint.

> [!warning] Senior default

> Field watchpoint — хирургический инструмент. Не ставь его на hot counter, collection field или framework object без condition/filter.

---

## Method breakpoint

Method breakpoint может остановиться:

- на entry;

- на exit;

- в implementations/descendants.

Пользовательский путь:

```text

Caret на method declaration

→ Ctrl+F8

```

Используй, когда:

- нет удобной executable line;

- нужно entry/exit;

- код library/decompiled;

- много implementations;

- нужно поймать native/no-line-info scenario.

Не используй по умолчанию:

- method breakpoints обычно тяжелее line breakpoints;

- могут резко замедлить JVM;

- polymorphic method может срабатывать слишком часто.

IntelliJ IDEA по умолчанию использует emulated method breakpoints, когда возможно: ставит line breakpoints на first/last statements для лучшей производительности.

---

## Exception breakpoint

Самый быстрый способ поймать exception до того, как framework:

- завернёт её;

- преобразует в HTTP response;

- залогирует без context;

- сделает retry;

- подавит;

- заменит generic exception.

Пользовательский путь:

```text

Run → View Breakpoints

или Ctrl+Shift+F8

→ Java Exceptions

→ Alt+Insert

→ ввести exception class

```

Примеры:

```text

java.lang.NullPointerException

org.springframework.dao.OptimisticLockingFailureException

org.hibernate.LazyInitializationException

java.net.SocketTimeoutException

```

Настройки:

- Caught;

- Uncaught;

- class filters;

- catch class filters;

- condition.

Для noise-heavy exception:

```text

Caught = false

Uncaught = true

```

Или condition:

```java

this.getMessage() != null

        && this.getMessage().contains("ORD-918")

```

Преимущество exception breakpoint над stack trace:

> Ты видишь state в момент throw, когда local variables ещё существуют.

---

## Catch class filter

Exception бросается часто, но интересен только когда его ловит конкретный adapter.

Например:

```text

catch class:

com.example.checkout.InventoryClient

```

Это позволяет игнорировать тот же `SocketTimeoutException` в unrelated health checks и background jobs.

---

## Suspend policy: All vs Thread

### Suspend All

Когда breakpoint сработал, останавливаются все threads.

Плюсы:

- consistent-ish process snapshot;

- другие threads не успевают изменить shared state;

- проще concurrency inspection.

Минусы:

- server полностью заморожен;

- health checks timeout;

- connection pools заняты;

- Kubernetes может restart Pod;

- external clients получают timeout;

- remote production risk.

### Suspend Thread

Останавливается только hit thread.

Плюсы:

- приложение частично продолжает работать;

- меньше disruption;

- удобно для request-specific debugging.

Минусы:

- shared state продолжает меняться;

- другой thread может пройти нужную точку;

- трудно анализировать race;

- breakpoint в transaction может держать connection/lock.

Senior choice:

| Сценарий                       | Suspend                                     |
| ------------------------------ | ------------------------------------------- |
| Локальный deterministic test   | All                                         |
| Один HTTP request среди других | Thread                                      |
| Race condition                 | Зависит от гипотезы; часто All для snapshot |
| Remote shared environment      | Thread или non-suspending                   |
| Field write в shared object    | All может быть полезнее                     |
| Hot endpoint                   | Logpoint                                    |

---

## Temporary breakpoint

Breakpoint нужен один раз.

Пользовательский путь:

```text

Breakpoint properties

→ Remove once hit

```

Или временный breakpoint через соответствующее действие IDE.

Полезно:

- дойти до одной iteration;

- не забыть удалить diagnostic breakpoint;

- разовый transition state machine;

- конкретный test run.

---

## Breakpoint groups

Для сложного пользовательского пути создай group:

```text

checkout-ORD-918

```

Включи туда:

- controller;

- service;

- discount policy;

- repository;

- inventory client;

- response mapper;

- Kafka publisher.

Пользовательский путь:

```text

Ctrl+Shift+F8

→ select breakpoint

→ Move to group

```

Преимущества:

- быстро включить/выключить сценарий;

- не смешивать с другими investigations;

- видеть debugging plan;

- удалить всю временную группу после фикса.

---

## Mute breakpoints

Нужно временно выполнить setup без остановок:

```text

Debug toolbar → Mute Breakpoints

```

Сценарий:

1. старт приложения вызывает много initialization breakpoint-ов;

2. mute;

3. выполнить startup/seed;

4. unmute;

5. отправить пользовательский запрос.

Не удаляй настроенные conditional/filter breakpoints ради этого.

---

## Frames: читать call stack как маршрут

Когда остановился breakpoint, Frames отвечают на вопрос:

> Как именно пользовательский запрос дошёл до этой строки?

Пример:

```text

DiscountPolicy.calculate

CheckoutService.checkout

CheckoutService$$SpringCGLIB.checkout

TransactionInterceptor.invoke

DispatcherServlet.doDispatch

...

```

Что искать:

- правильный caller;

- Spring proxy;

- transaction interceptor;

- security/filter chain;

- unexpected retry;

- recursive call;

- scheduler вместо HTTP thread;

- Kafka listener вместо controller;

- async boundary.

Выбирая другой frame, ты меняешь scope для Variables и Evaluate Expression.

> [!tip] Не игнорируй «шум» полностью

> Framework frames иногда объясняют проблему: proxy отсутствует, transaction advice не применился, retry interceptor вызвал метод повторно, security filter изменил principal.

---

## Evaluate Expression

Пользовательский путь:

```text

Выделить expression → Ctrl+Alt+F8

```

Или:

```text

Debug tool window → Evaluate Expression

```

Безопасные expressions:

```java

discount.percent()

order.getStatus()

order.getItems().size()

Objects.equals(order.getTenantId(), tenantId)

```

Опасные expressions:

```java

repository.save(order)

entityManager.flush()

inventoryClient.reserve(order)

publisher.publish(event)

cache.clear()

order.applyDiscount(...)

```

Evaluate может:

- выполнить method;

- сделать SQL;

- изменить object;

- отправить HTTP;

- записать событие;

- взять lock;

- повлиять на bug.

> [!danger] Debugger не read-only

> Expression evaluation — реальное выполнение кода в suspended JVM.

---

## Set Value

Пользовательский путь:

```text

Variables → выбрать variable → F2

```

Полезно для controlled experiment:

```text

discountPercent: 20 → 10

```

Вопрос:

> Если принудительно поставить `10`, весь дальнейший пользовательский путь работает?

Это проверяет downstream hypothesis.

Но изменение value:

- не доказывает root cause;

- может нарушить invariants;

- не откатывает side effects;

- не должно использоваться как «фикс»;

- опасно в shared/remote environment.

---

## Reset Frame

Пользовательский путь:

```text

Threads/Frames

→ hover frame

→ Reset Frame

```

Полезно:

- случайно шагнул слишком далеко;

- хочешь повторно войти в pure function;

- хочешь проверить другую branch через Set Value.

Reset Frame не является time travel.

Не откатываются:

- object field changes;

- static variables;

- database writes;

- network calls;

- emitted logs;

- Kafka events;

- file writes;

- lock interactions;

- console output.

Безопаснее использовать на pure/local computations до side effects.

---

## Method Return Values

Включи:

```text

Debug tool window

→ More

→ Debugger Settings

→ Show Method Return Values

```

Полезно, когда:

```java

Discount discount = discountPolicy.calculate(...);

```

Ты сделал Step Over и хочешь увидеть return value, не ставя breakpoint внутри.

Минус: feature добавляет overhead и может замедлять stepping.

---

## Smart Step Into на stream/lambda

```java

Discount discount = rules.stream()

        .filter(rule -> rule.matches(order, coupon))

        .map(rule -> rule.calculate(order))

        .findFirst()

        .orElse(Discount.none());

```

Обычный F7 неудобен.

Используй:

```text

Shift+F7

→ выбрать matches или calculate

```

Для Java Streams IntelliJ IDEA также предлагает Trace Current Stream Chain, который показывает преобразование элементов по pipeline.

Пользовательский путь обычно доступен из Debug tool window или editor context, когда execution suspended на stream chain.

Используй для:

- какой element отфильтровался;

- какая rule победила;

- где mapping дал неправильное значение;

- почему `findFirst` выбрал не то.

---

## Async пользовательский путь

Сценарий:

```java

return CompletableFuture

        .supplyAsync(() -> loadOrder(orderId), executor)

        .thenApply(order -> discountPolicy.calculate(order, coupon))

        .thenCompose(discount -> reserveInventory(orderId, discount));

```

Обычный synchronous stack после перехода в executor теряет caller frames.

IntelliJ Async Stack Traces может связывать:

```text

submit location

→ executor

→ continuation

→ current breakpoint

```

Пользовательский путь:

```text

Settings

→ Build, Execution, Deployment

→ Debugger

→ Async Stack Traces

```

Что проверить:

- async stacks enabled;

- capture points;

- overhead;

- remote JVM agent, если remote debug;

- context propagation для trace/MDC отдельно.

Важно:

- async stack trace — debugging metadata IDEA;

- trace context — runtime observability context;

- MDC — logging context;

- Spring transaction context — thread-bound context.

Это четыре разные вещи.

---

## `CompletableFuture` debugging strategy

Не ставь breakpoint во все callbacks.

Поставь boundary breakpoints:

```java

supplyAsync(() -> loadOrder(orderId))

```

```java

thenApply(order -> discountPolicy.calculate(order, coupon))

```

```java

exceptionally(error -> ...)

```

Условия:

```java

"ORD-918".equals(orderId)

```

Проверь:

- executor thread;

- input callback;

- previous stage result;

- wrapped `CompletionException`;

- cancellation;

- context/MDC;

- transaction отсутствует или присутствует;

- callback вызван один раз.

Exception breakpoint:

```text

java.util.concurrent.CompletionException

```

Но root cause часто находится в `getCause()`.

---

## Reactor debugging

Для Reactor/WebFlux обычный thread stack не равен logical flow.

Breakpoint points:

- before chain assembly;

- inside `defer`;

- inside `map/flatMap`;

- `doOnNext`;

- `doOnError`;

- subscriber boundary.

Проверяй:

```java

reactor.util.context.Context

```

Не рассчитывай только на MDC ThreadLocal.

Типичные проблемы:

- breakpoint стоит на assembly, но bug происходит при subscription;

- chain subscribed дважды;

- blocking call внутри event loop;

- context lost после scheduler switch;

- exception transformed by `onErrorResume`;

- debugger suspension вызывает false timeout.

Для Reactor обычно combine:

- IDEA debugger;

- Reactor operator debug/checkpoint;

- OpenTelemetry trace;

- structured logs;

- StepVerifier test.

---

## Kafka пользовательский путь

Пользовательский сценарий может продолжиться после HTTP response:

```mermaid

flowchart LR

  A[HTTP checkout] --> B[DB transaction]

  B --> C[Outbox row]

  C --> D[Publisher]

  D --> E[Kafka]

  E --> F[Consumer]

  F --> G[Shipment update]

```

Breakpoint group:

```text

checkout-ORD-918

├── CheckoutController

├── CheckoutService

├── OutboxRepository

├── OutboxPublisher

├── KafkaTemplate send callback

└── ShipmentListener

```

Условия:

```java

event.orderId().equals("ORD-918")

```

Проверяй headers:

```text

traceparent

correlation_id

message_id

event_type

schema_version

```

Важно: HTTP thread и Kafka consumer — разные execution paths. Dependent breakpoint между процессами не работает. Используй:

- одинаковый business ID;

- conditional breakpoints;

- trace/correlation ID;

- отдельные remote sessions;

- integration test.

---

## Repository/JPA debugging

Breakpoint на repository interface редко полезен. Ставь на:

- application service before call;

- custom repository implementation;

- entity state after load;

- Hibernate exception;

- transaction boundary;

- SQL log/trace.

Проверь:

```java

entityManager.contains(order)

Persistence.getPersistenceUtil().isLoaded(order, "items")

order.getVersion()

```

Осторожно:

```java

order.getItems().size()

```

может инициировать lazy load и изменить дальнейшее поведение.

Полезные exception breakpoints:

```text

jakarta.persistence.OptimisticLockException

org.springframework.orm.ObjectOptimisticLockingFailureException

org.hibernate.LazyInitializationException

org.springframework.dao.DataIntegrityViolationException

```

---

## Debugging Spring proxies

Симптом: breakpoint в `@Transactional`/`@Cacheable`/`@Async` методе работает, но behavior advice отсутствует.

Call stack должен показать proxy/interceptor frames.

Проверь:

- вызов через proxy или `this.method()`;

- class/method visibility;

- final class/method;

- bean реально Spring-managed;

- active profile;

- proxy type JDK/CGLIB;

- annotation на interface/implementation;

- method вызывается из constructor;

- self-invocation.

IntelliJ Spring runtime info:

```text

Gutter near Spring bean

→ Show runtime info

```

Можно увидеть:

- bean loaded;

- куда injected;

- какие dependencies;

- runtime bean state.

---

## Remote JVM Debug

Run configuration:

```text

Run

→ Edit Configurations

→ Add New Configuration

→ Remote JVM Debug

```

JVM option:

```bash

-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005

```

Подключение:

```text

Alt+Shift+F9

→ выбрать Remote JVM Debug

```

`Disconnect`:

- debugger отключается;

- JVM продолжает работать.

`Terminate`:

- debug session и process завершаются.

### Безопасность

Нельзя открывать JDWP port публично.

Production-safe minimum:

- bind localhost/private interface;

- `kubectl port-forward` или SSH tunnel;

- network policy/firewall;

- короткое maintenance window;

- suspend thread/non-suspending breakpoint;

- approval/audit;

- удалить debug port после session;

- не evaluate mutating expressions;

- понимать impact на SLO.

Kubernetes example:

```bash

kubectl port-forward pod/orders-api-abc123 5005:5005

```

Но Pod должен быть запущен с JDWP agent заранее или через controlled debug deployment.

> [!danger] JDWP — полный контроль JVM

> Тот, кто подключился к debugger, фактически может читать и изменять память приложения и выполнять expressions. Это критический security surface.

---

## Attach to local process

Пользовательский путь:

```text

Run

→ Attach to Process

```

Если process запущен с debug agent, доступны полноценные debugger actions.

Read-only attach к JVM без debug agent может дать ограниченный просмотр stack/variables в поддерживаемых сценариях.

Используй для:

- hung local process;

- batch processing;

- приложение запущено не IDEA;

- Gradle/Maven fork;

- local container/JVM.

---

## Debugger overhead

Источники overhead:

- method breakpoints;

- field watchpoints;

- Any Exception breakpoint;

- сложные conditions;

- method calls в watches;

- automatic `toString()`;

- alternative collection views;

- Show Method Return Values;

- async stack capture;

- Suspend All;

- remote latency.

Признаки:

- breakpoint hit медленный;

- приложение ведёт себя иначе;

- timeout-ы только под debugger;

- CPU вырос;

- stepping подвисает;

- async frames marked not captured.

Что делать:

```text

Debug tool window

→ More

→ Monitor Debugger Overhead

```

Оптимизация:

- заменить method breakpoint line breakpoint-ом;

- condition по простому ID;

- отключить Any Exception;

- убрать тяжёлые watches;

- отключить `toString()` auto-view;

- Suspend Thread;

- logpoint;

- временно отключить async stack traces;

- использовать deterministic test.

---

## Полный пользовательский путь: от UI до root cause

```mermaid

flowchart TD

  A[Reproduce request in IDEA HTTP Client] --> B[Debug Spring Boot configuration]

  B --> C[Conditional breakpoint in Controller]

  C --> D[Verify request tenant principal correlation]

  D --> E[Smart Step Into application service]

  E --> F[Inspect transaction and loaded aggregate]

  F --> G[Breakpoint after rule calculation]

  G --> H{Value already wrong?}

  H -->|No| I[Move boundary forward]

  H -->|Yes| J[Move boundary backward / enter rule]

  J --> K[Watches for branch predicates]

  K --> L[Find first false invariant]

  L --> M[Create focused automated test]

  M --> N[Fix]

  N --> O[Re-run test and user path]

  O --> P[Remove breakpoint group]

```

### Практический walkthrough

#### 1. Запуск

```text

Alt+Shift+F9 → OrdersApplication

```

#### 2. Breakpoint

```text

CheckoutController.checkout

Condition:

"ORD-918".equals(orderId)

Suspend:

Thread

```

#### 3. Request

```text

IDEA HTTP Client → Run request

```

#### 4. Validate

```text

orderId = ORD-918

tenantId = tenant-eu

coupon = SUMMER10

principal.role = CUSTOMER

```

#### 5. Watches

```java

request.coupon()

request.items().size()

```

#### 6. Smart Step Into

```text

Shift+F7 → CheckoutService.checkout

```

#### 7. Transaction

```text

Variables → transaction

```

#### 8. Before calculation

```java

order.customer().isVip() == false

```

#### 9. After calculation

```java

discount.percent() == 20

```

#### 10. Enter policy

```text

Shift+F7 → discountPolicy.calculate

```

#### 11. Predicate discovery

```java

order.customer().isVip() == true

```

Но до вызова было `false`. Значит getter или underlying data изменились? Inspect object identity/state.

#### 12. Field watchpoint

```text

Customer.vip field → Ctrl+F8

Field modification only

Condition:

orderId == ORD-918

```

#### 13. Root cause

Watchpoint показывает:

```text

CustomerMapper.enrichFromLoyaltyResponse

```

API возвращает `"tier": null`, mapper incorrectly defaults null tier to VIP.

#### 14. Automated regression test

```java

@Test

void shouldNotTreatMissingLoyaltyTierAsVip() {

    LoyaltyResponse response = new LoyaltyResponse(null);



    Customer customer = mapper.enrich(baseCustomer(), response);



    assertThat(customer.isVip()).isFalse();

}

```

#### 15. Cleanup

```text

Ctrl+Shift+F8

→ group checkout-ORD-918

→ remove/disable temporary breakpoints

```

---

## Debugging через тест, а не через поднятое приложение

Лучший путь для domain bug:

```text

Открыть test

→ gutter у test method

→ Debug

```

Преимущества:

- deterministic;

- один thread;

- фиксированные данные;

- быстро повторяется;

- безопасно менять values;

- не держит server resources;

- сразу превращается в regression test.

Пользовательский flow:

```text

Navigate to failing test

→ поставить breakpoint

→ Debug test

→ Evaluate hypothesis

→ изменить fixture

→ rerun

```

Для Spring integration:

```java

@SpringBootTest

@Testcontainers

class CheckoutFlowTest {

}

```

Для MVC:

```java

@WebMvcTest

```

Для repository:

```java

@DataJpaTest

```

Для Reactor:

```java

StepVerifier

```

---

## Breakpoint strategy по типу бага

| Баг                                    | Первый инструмент                                     |
| -------------------------------------- | ----------------------------------------------------- |
| Wrong business value                   | Conditional line breakpoints + watches                |
| Неизвестно, кто изменил field          | Field watchpoint                                      |
| Exception swallowed/wrapped            | Exception breakpoint                                  |
| Один method вызывается из многих paths | Caller filter/dependent breakpoint                    |
| Только один object ломается            | Instance filter                                       |
| Каждая N-я iteration                   | Pass count                                            |
| Timing-sensitive                       | Logpoint + Suspend Thread                             |
| Async flow lost                        | Async stack traces + trace ID                         |
| Spring transaction issue               | Breakpoint inside method + transaction view           |
| Race condition                         | Thread-specific breakpoints + thread view/thread dump |
| Remote container                       | Remote JVM debug через tunnel                         |
| Hot production endpoint                | Observability first; debugger last                    |
| Stream pipeline                        | Smart Step Into / Trace Current Stream Chain          |

---

## Concurrency debugging

Breakpoint может как помочь, так и уничтожить race condition.

### Thread-specific condition

```java

Thread.currentThread().getName().equals("pool-2-thread-7")

```

### Suspend Thread

Позволяет другим threads продолжить работу, но shared state меняется.

### Suspend All

Даёт snapshot, но меняет scheduling.

### Field watchpoint

Показывает writers, но сильно замедляет execution.

### Thread view

Проверяй:

- RUNNABLE;

- WAITING;

- BLOCKED;

- lock owner;

- current frames;

- virtual threads/carriers;

- deadlock indication.

Для hang часто лучше сначала:

```text

Debug toolbar → Get Thread Dump

```

или external:

```bash

jcmd <pid> Thread.print

```

а debugger использовать после локализации.

---

## Virtual Threads

При Java 21+ user request может выполняться в virtual thread.

Проверяй:

```java

Thread.currentThread().isVirtual()

```

Особенности:

- thread count большой;

- breakpoint Suspend All особенно disruptive;

- pinning может быть скрыт изменённым timing;

- thread locals/MDC требуют осознанной propagation;

- blocking нормально для virtual threads, но synchronized/native pinning требует анализа;

- thread dump/debugger view надо читать с пониманием virtual/carrier distinction.

Для latency/pinning обычно сочетай:

- JFR;

- thread dumps;

- debugger;

- structured logs;

- trace spans.

---

## Production case

Симптом: примерно 1 из 200 checkout requests получает двойную скидку. Логи показывают правильный coupon, database constraints не нарушены, bug не воспроизводится при обычном пошаговом debug.

Первый неправильный подход:

- обычный breakpoint с Suspend All в `applyDiscount`;

- вручную много раз отправляли запрос;

- bug исчезал.

Гипотеза: timing-sensitive duplicate callback.

Новая стратегия:

1. Non-suspending breakpoint в `DiscountPolicy.calculate`.

2. Condition по `orderId`.

3. Evaluate and log:

   ```java

   Thread.currentThread().getName()

       + " order=" + order.id()

       + " current=" + order.discount()

       + " next=" + discount

   ```

4. Stack trace logging.

5. Exception breakpoint на `CompletionException`.

6. Breakpoint в `thenApply` с Suspend Thread.

7. Trace ID в logs.

Обнаружили два caller paths:

```text

CheckoutService.calculateDiscount

RetryingLoyaltyClient fallback callback

```

Из-за timeout основной future завершался через fallback, а поздний remote callback всё равно повторно применял discount к shared mutable aggregate.

Root cause:

- shared mutable `Order` использовался в двух async branches;

- cancellation не предотвращала late callback;

- operation не была idempotent;

- debugger Suspend All менял timing и скрывал race.

Фикс:

- async branches возвращают immutable calculation result;

- mutation aggregate происходит один раз в orchestrator;

- compare-and-set/state guard;

- late result игнорируется;

- regression test с controlled futures/latches;

- metric на duplicate completion;

- trace spans на primary/fallback branch.

Вывод:

> Breakpoint strategy должна учитывать Heisenbug. Иногда правильный breakpoint — non-suspending logpoint, а не остановка execution.

---

## Что упускают на Middle, но обязаны знать на Senior

1. Debugging начинается с reproducible user journey, а не с случайного breakpoint.

2. Нужно искать первую нарушенную invariant boundary, а не шагать через весь код.

3. Suspend policy меняет систему. `All` и `Thread` — архитектурно разные эксперименты.

4. Conditions, watches, `toString()` и Evaluate Expression выполняют код и могут иметь side effects.

5. Method breakpoints и field watchpoints значительно тяжелее line breakpoints.

6. Reset Frame не откатывает side effects и не является reverse debugger.

7. Exception breakpoint ценнее stack trace, потому что сохраняет local context в момент throw.

8. Async stack traces IDEA, runtime trace context, MDC и transaction context — разные механизмы.

9. Debugger часто скрывает race, timeout, lock contention и retry storm.

10. Remote JDWP — security-sensitive full-control channel, а не обычный monitoring port.

11. Хорошая session заканчивается regression test, а не только найденной строкой.

12. Breakpoint group — часть debugging plan; после расследования временные breakpoint-ы надо удалить.

---

## Типичные ошибки и антипаттерны

### 1. Breakpoint на каждой строке

Почему плохо:

- теряется цель;

- framework noise;

- огромный cognitive load;

- меняется timing.

Лучше: boundary breakpoint-ы до/после изменения состояния.

---

### 2. `Any Exception` на Spring Boot startup

Почему плохо:

- framework бросает и ловит много ожидаемых exceptions;

- IDE постоянно останавливается;

- приложение стартует очень медленно.

Лучше: specific exception + uncaught/caught filters + class/catch filters.

---

### 3. Тяжёлый condition

Плохо:

```java

repository.findAll().stream()

        .anyMatch(order -> order.id().equals("ORD-918"))

```

Лучше:

```java

"ORD-918".equals(orderId)

```

---

### 4. Вызывать mutating method в Evaluate

Плохо:

```java

order.applyDiscount(Discount.percent(10))

```

Это меняет расследуемую систему.

Лучше: Set Value только для осознанного experiment или rerun с test fixture.

---

### 5. Смотреть только текущий frame

Root cause может быть в caller, proxy, mapper или retry interceptor.

Всегда просматривай call stack.

---

### 6. Debug shared environment с Suspend All

Последствия:

- request timeout;

- lock/connection удерживается;

- health probe failure;

- autoscaling/incident noise;

- влияние на других пользователей.

Лучше: local reproduction, test, logpoint, Suspend Thread или observability.

---

### 7. Игнорировать object identity

Два похожих объекта могут быть разными instances, а один object может быть shared.

Используй instance filters, identity и debugger labels.

---

### 8. Reset Frame после side effect

Повторное выполнение может:

- повторно списать деньги;

- вставить duplicate row;

- отправить Kafka event;

- вызвать external API.

Reset Frame используй только при понятной purity.

---

### 9. Не удалить временный JDWP

Debug port остаётся attack surface.

После session:

- remove VM option;

- remove Service/port;

- close tunnel;

- verify network;

- redeploy normal configuration.

---

### 10. Найти bug, но не написать test

Без regression test debugging knowledge потеряно, а bug вернётся.

---

## Практика руками

1. Создай Spring Boot endpoint и conditional breakpoint по `orderId`. Проверяемый результат: другие IDs проходят без остановки.

2. Сделай logging breakpoint с `Suspend=false`, который печатает order ID и stack trace. Проверяемый результат: requests продолжают выполняться.

3. Поставь Pass Count `10` в loop. Проверяемый результат: остановка на каждой десятой итерации.

4. Настрой dependent breakpoint: service breakpoint включается после controller breakpoint.

5. Создай два caller-а одного метода и caller filter только для одного path.

6. Поставь field watchpoint на mutable field и найди write site.

7. Создай exception, который ловится и оборачивается. Используй exception breakpoint на original exception.

8. Сравни Suspend All и Suspend Thread на двух concurrent requests.

9. Измени local variable через Set Value и проверь альтернативную branch.

10. Используй Reset Frame на pure method, затем на method с side effect и зафиксируй различие.

11. Отладь `CompletableFuture` chain с async stack traces.

12. Создай Remote JVM Debug configuration и подключись к local process на port 5005.

13. Подключись к Java app в Docker через port mapping/tunnel.

14. Открой transaction details внутри `@Transactional` method.

15. Отладь Java Stream через Smart Step Into/stream tracing.

16. Создай breakpoint group для одного user journey и быстро mute/unmute группу.

17. Измерь overhead обычного line breakpoint, method breakpoint и field watchpoint.

18. Создай integration test из найденного production-like scenario.

---

## Interview questions

1. Какие типы breakpoint-ов есть в IntelliJ IDEA?

2. Чем conditional breakpoint отличается от instance/caller filter?

3. Когда использовать logpoint вместо suspending breakpoint?

4. Чем Suspend All отличается от Suspend Thread?

5. Почему method breakpoint может быть дорогим?

6. Что делает field watchpoint и какие у него ограничения?

7. Почему exception breakpoint полезнее готового stack trace?

8. Что такое dependent breakpoint?

9. Почему Evaluate Expression может изменить поведение программы?

10. Как отлаживать пользовательский путь controller → service → transaction → Kafka?

---

## 50 follow-up questions

1. Где IDEA хранит breakpoint-ы проекта?

2. Чем disabled breakpoint отличается от muted?

3. Что означает verified breakpoint?

4. Почему breakpoint может быть invalid?

5. Как поставить breakpoint на lambda внутри одной строки?

6. Как сделать logging breakpoint через gutter?

7. Что произойдёт, если condition бросит exception?

8. В каком scope выполняется condition?

9. Можно ли использовать несколько statements в condition?

10. Почему нельзя вызывать repository в condition?

11. Как работает Pass Count вместе с Condition?

12. Что такое caller filter?

13. Проверяет ли caller filter весь call stack?

14. Что такое instance ID?

15. Как использовать instance filter?

16. Что такое catch class filter?

17. Чем caught exception отличается от uncaught?

18. Почему `Any Exception` часто создаёт noise?

19. Чем field access отличается от field modification?

20. Почему reflection write может не сработать с watchpoint?

21. Что такое emulated method breakpoint?

22. Когда отключать emulated mode?

23. Почему Suspend All опасен в server application?

24. Может ли Suspend Thread держать DB lock?

25. Что такое temporary breakpoint?

26. Как сделать breakpoint dependent?

27. Когда breakpoint group полезна?

28. Как быстро mute все breakpoints?

29. Чем Step Into отличается от Smart Step Into?

30. Когда использовать Force Step Into?

31. Что делает Run to Cursor?

32. Чем Force Run to Cursor отличается?

33. Что делает Reset Frame?

34. Какие side effects Reset Frame не откатывает?

35. Как изменить variable во время debug?

36. Чем Watch отличается от Evaluate Expression?

37. Почему getter в Watch может выполнить SQL?

38. Что такое Show Method Return Values?

39. Как отлаживать Java Streams?

40. Как IDEA восстанавливает async stack?

41. Какой overhead у async stack traces?

42. Что нужно для async stacks на remote JVM?

43. Как отлаживать `CompletableFuture` exception?

44. Как отлаживать Reactor context?

45. Как увидеть Spring transaction details?

46. Почему self-invocation видно через call stack?

47. Как безопасно подключиться JDWP к Pod?

48. Почему JDWP нельзя публиковать наружу?

49. Когда debugger хуже logs/traces/JFR?

50. Как превратить debugging session в regression test?

---

## Шпаргалка на 30 секунд

- Сначала воспроизводимый user journey, потом breakpoint.

- Первый breakpoint — на boundary: controller/listener/job.

- Condition по business ID, tenant или correlation ID.

- Ищи первую точку, где invariant стал false.

- `Shift+F7` — Smart Step Into.

- `Ctrl+Shift+F8` — управление breakpoint-ами.

- Logpoint: `Suspend=false` + Evaluate and log.

- Unknown writer → field watchpoint.

- Swallowed exception → exception breakpoint.

- Один caller → caller/dependent breakpoint.

- Один object → instance filter.

- `All` замораживает JVM; `Thread` — только hit thread.

- Watches/Evaluate могут выполнять код.

- Reset Frame не откатывает side effects.

- Async stack, trace context, MDC и transaction context — не одно и то же.

- Финал debugging session — regression test и удаление временных breakpoint-ов.

---

## Что почитать дальше

1. [IntelliJ IDEA — Breakpoints](https://www.jetbrains.com/help/idea/using-breakpoints.html) — официальная документация по line/method/field/exception breakpoint-ам, conditions, filters, pass count и suspend policy.

2. [IntelliJ IDEA — Examine suspended program](https://www.jetbrains.com/help/idea/examining-suspended-program.html) — Frames, Variables, Watches, Set Value, Inspect и Evaluate Expression.

3. [IntelliJ IDEA — Step through the program](https://www.jetbrains.com/help/idea/stepping-through-the-program.html) — Step Over/Into/Out, Smart Step Into, Run to Cursor и Reset Frame.

4. [IntelliJ IDEA — Debug asynchronous code](https://www.jetbrains.com/help/idea/debug-asynchronous-code.html) — async stack traces, capture points и remote agent.

5. [IntelliJ IDEA — Spring debugger](https://www.jetbrains.com/help/idea/spring-debugger.html) — runtime bean information, JPA transaction details и entity state.

6. [IntelliJ IDEA — Tutorial: Remote debug](https://www.jetbrains.com/help/idea/tutorial-remote-debug.html) — Remote JVM Debug configuration и JDWP.

7. [IntelliJ IDEA — Attach to process](https://www.jetbrains.com/help/idea/attach-to-process.html) — attach к local/remote JVM и debug information.

8. [IntelliJ IDEA — Tutorial: Detect concurrency issues](https://www.jetbrains.com/help/idea/detect-concurrency-issues.html) — thread-specific debugging и concurrent state.

9. [IntelliJ IDEA — Thread dumps](https://www.jetbrains.com/help/idea/thread-dumps.html) — thread dump из debugger/profiler.

10. [Oracle JPDA / JDWP](https://docs.oracle.com/en/java/javase/21/docs/specs/jpda/conninv.html) — transport и JVM debug agent.

---

## Недостающие смежные темы

- [[13_IntelliJ_Tooling_Debug/IntelliJ Debugging Master Map|IntelliJ IDEA Debugger Master Map]] — центральная карта debugger, profiler, memory, threads и remote tools.

- [[13_IntelliJ_Tooling_Debug/Remote Debug Java|Remote JVM Debug]] — JDWP security, Docker/Kubernetes port-forward и operational workflow.

- [[12_Observability_Production/Production Debugging Master Map|Concurrency Debugging]] — threads, locks, race conditions, deadlocks и virtual threads.

- [[05_JVM_Performance_Debug/Thread Dump Analysis|JVM Thread Dump]] — hang/deadlock analysis без остановки через breakpoint.

- [[04_Concurrency/CompletableFuture|CompletableFuture]] — async stages, exception propagation и executor behavior.

- Reactor Debugging — logical stack, Context, scheduler boundaries и StepVerifier.

- [[06_Spring_Enterprise/Spring Transactions|Spring Transactions]] — proxy, propagation, persistence context и transaction debugging.

- Spring MVC Request Lifecycle — filters, DispatcherServlet, interceptors, controller и exception handlers.

- Kafka Debugging — producer/consumer path, headers, offsets, retries и DLQ.

- [[12_Observability_Production/Correlation ID Trace ID|Correlation ID Trace ID]] — поиск одного user journey между threads/services.

- [[12_Observability_Production/Structured Logging|Structured Logging]] — logpoints не заменяют нормальную production telemetry.

- [[12_Observability_Production/Production Debugging Master Map|Production Debugging Master Map]] — выбор между debugger, logs, metrics, traces, profiler и dumps.
