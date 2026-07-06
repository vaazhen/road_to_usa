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

  - "[[13_IntelliJ_Tooling_Debug/Debugger Watches and Frames|Debugger Watches and Frames]]"

  - "[[13_IntelliJ_Tooling_Debug/Evaluate Expression|Evaluate Expression]]"

  - "[[13_IntelliJ_Tooling_Debug/HTTP Client IntelliJ|HTTP Client IntelliJ]]"

  - "[[13_IntelliJ_Tooling_Debug/Database Tools IntelliJ|Database Tools IntelliJ]]"

  - "[[12_Observability_Production/Production Debugging Master Map|Production Debugging Master Map]]"

  - "[[05_JVM_Performance_Debug/Thread Dump Analysis|JVM Thread Dump]]"

  - "[[13_IntelliJ_Tooling_Debug/Remote Debug Java|Remote JVM Debug]]"

  - "[[12_Observability_Production/Production Debugging Master Map|Concurrency Debugging]]"

  - "JPA Hibernate Debugging"

  - "[[06_Spring_Enterprise/Spring Transactions|Spring Transactions]]"

  - "[[04_Concurrency/CompletableFuture|CompletableFuture]]"

  - "Reactor Debugging"

  - "JVM Memory Master Map"

  - "JFR Async Profiler"

  - "[[12_Observability_Production/Structured Logging|Structured Logging]]"

  - "[[12_Observability_Production/Correlation ID Trace ID|Correlation ID Trace ID]]"

---

# IntelliJ Debugging Master Map

## TL;DR

IntelliJ IDEA Debugger — это не только line breakpoints и `F8`. Это набор инструментов для управляемого runtime-расследования:

- breakpoints и filters;

- threads, frames, variables и watches;

- Evaluate Expression и Set Value;

- stepping и Smart Step Into;

- exception, method и field watchpoints;

- async stack traces;

- Spring bean/transaction runtime information;

- HotSwap;

- remote attach через JDWP;

- thread dumps;

- Memory tab, instances и referring objects;

- heap snapshots;

- CPU/allocation profiling через JFR и Async Profiler;

- debugger overhead monitoring.

Правильный Senior workflow начинается не с кнопки, а с симптома:

```text

Неверное значение

→ conditional breakpoint + frames + watches



Неизвестно, кто изменил field

→ field watchpoint



Exception swallowed/wrapped

→ exception breakpoint



Race или timing-sensitive bug

→ logpoint + thread analysis + deterministic test



Hang/deadlock

→ thread dump, затем debugger



Высокий CPU

→ profiler/JFR, не line-by-line stepping



Memory leak

→ heap snapshot/Memory tab/referring objects



Remote production symptom

→ observability first, remote debugger last

```

Главный алгоритм:

```text

Reproduce

→ define invariant

→ choose least invasive tool

→ isolate first broken boundary

→ confirm root cause

→ write regression test

→ remove temporary diagnostics

```

Production-правило: debugger меняет исследуемую систему. Suspension влияет на scheduling, timeout, locks, probes и transactions. Watches, renderers и Evaluate Expression могут выполнять код. JDWP даёт почти полный контроль над JVM. Поэтому production debugging начинается с logs, metrics, traces, dumps и profiler; interactive remote debugger применяется только как исключение через защищённый канал.

---

## Mental model

Представь debugging как медицинскую диагностику.

`Logs`, `metrics`, `traces` — история болезни и мониторинг.

`Thread dump` — моментальный снимок активности всех органов.

`Profiler/JFR` — длительное наблюдение за нагрузкой, CPU, allocations и locks.

`Heap dump` — снимок памяти.

`Breakpoint` — временно остановить конкретный процесс.

`Watch` — измерить выбранный показатель.

`Evaluate Expression` — провести эксперимент внутри живой системы.

`Set Value` — вручную изменить параметр эксперимента.

`Field watchpoint` — установить датчик на конкретное поле.

`Exception breakpoint` — поймать ошибку в момент возникновения.

`Remote debugger` — провести вмешательство на удалённом организме.

Плохой диагност сразу начинает операцию.

Хороший сначала отвечает:

1. Какой симптом?

2. Можно ли воспроизвести?

3. Какой сигнал локализует область?

4. Какой инструмент даст ответ с минимальным воздействием?

5. Как доказать root cause?

6. Как не допустить повторения?

> [!warning] Senior-формулировка

> Debugger — это механизм проверки гипотез в live execution context. Он не заменяет observability, profiler, dumps и tests.

---

## Decision tree: какой инструмент выбрать

```mermaid

flowchart TD

  A[Есть симптом] --> B{Система зависла?}

  B -->|Да| C[Thread dump]

  B -->|Нет| D{Высокий CPU или latency?}



  D -->|Да| E[Profiler or JFR]

  D -->|Нет| F{Memory growth or OOM?}



  F -->|Да| G[Heap snapshot or Memory tab]

  F -->|Нет| H{Неверное значение?}



  H -->|Да| I[Conditional breakpoint and watches]

  H -->|Нет| J{Неизвестный writer?}



  J -->|Да| K[Field watchpoint]

  J -->|Нет| L{Exception hidden or wrapped?}



  L -->|Да| M[Exception breakpoint]

  L -->|Нет| N{Timing sensitive?}



  N -->|Да| O[Logpoint and deterministic concurrency test]

  N -->|Нет| P[Frames and stepping]



  C --> Q[Confirm root cause]

  E --> Q

  G --> Q

  I --> Q

  K --> Q

  M --> Q

  O --> Q

  P --> Q



  Q --> R[Regression test]

```

---

## Debugging lifecycle

### 1. Observe

Собрать:

- exact symptom;

- expected vs actual;

- time;

- environment;

- version/commit;

- business ID;

- correlation/trace ID;

- affected users;

- recent changes;

- logs/metrics/traces;

- reproducibility.

### 2. Reproduce

Предпочтительный порядок:

```text

Unit test

→ integration test

→ local HTTP/Kafka scenario

→ staging

→ remote environment

```

Чем ближе к test, тем:

- быстрее iteration;

- меньше blast radius;

- стабильнее data;

- безопаснее mutation;

- проще assertions.

### 3. Define invariant

Пример:

```text

coupon SUMMER10

→ discount must equal 10%

```

Не:

```text

Что-то не так в CheckoutService.

```

### 4. Choose boundary

```text

Controller

→ application service

→ transaction

→ domain rule

→ repository

→ external dependency

→ event publisher

```

### 5. Locate first violation

Сравнить state до/после каждой meaningful boundary.

### 6. Confirm

- повторить;

- убрать debugger-induced effect;

- воспроизвести тестом;

- проверить alternative hypothesis;

- убедиться, что найден root cause, а не downstream symptom.

### 7. Fix and protect

- regression test;

- observability;

- invariant validation;

- alert/metric при необходимости;

- cleanup breakpoints/watches/debug ports.

---

## Запуск debug session

### Debug current configuration

Windows/Linux:

```text

Shift+F9

```

Выбрать configuration:

```text

Alt+Shift+F9

```

Run/Debug Configurations:

```text

Run

→ Edit Configurations

```

Проверить:

- main class/test;

- JDK;

- module/classpath;

- active profiles;

- VM options;

- environment variables;

- working directory;

- program arguments;

- before launch tasks;

- remote ports;

- build delegation.

---

### Debug unit test

Лучший default для business logic:

```text

Gutter near test

→ Debug

```

Преимущества:

- deterministic fixture;

- минимальный stack noise;

- быстрый rerun;

- regression test уже рядом;

- безопасный Set Value/Evaluate;

- нет production dependencies.

---

### Debug Spring Boot

Проверить configuration:

```text

Main class

Active profiles

Environment

VM options

Spring Boot options

Update classes/resources

```

Startup может отличаться от CLI/Docker из-за:

- working directory;

- profile;

- environment;

- classpath;

- build tool delegation;

- devtools;

- local services;

- timezone/locale.

---

## Debug Tool Window

```mermaid

flowchart LR

  A[Debug Tool Window] --> B[Threads and Frames]

  A --> C[Variables]

  A --> D[Watches]

  A --> E[Console]

  A --> F[Memory]

  A --> G[Overhead]

  A --> H[Toolbar actions]

```

Используется для:

- resume/pause;

- stepping;

- frame selection;

- variable inspection;

- watches;

- expression evaluation;

- thread dump;

- memory view;

- overhead monitoring;

- session management.

---

## Breakpoints

### Line breakpoint

Default tool.

```text

Click gutter

Ctrl+F8

```

Использовать на executable line.

Хорошая точка:

```java

Discount discount = policy.calculate(order, coupon);

```

Плохая:

- random getter;

- framework hot path;

- every request;

- line до того, как нужный state доступен.

---

### Conditional breakpoint

```java

"ORD-918".equals(orderId)

```

```java

tenantId.equals("tenant-eu") && attempt > 2

```

Использовать:

- конкретный business ID;

- tenant;

- thread;

- invalid state;

- rare iteration.

Condition выполняется на каждом hit. Он должен быть:

```text

pure

cheap

bounded

```

Не вызывать:

```java

repository.findById(...)

client.call(...)

collection.stream over millions

```

---

### Logpoint

Breakpoint без suspension:

```text

Suspend = false

Evaluate and log = expression

```

Пример:

```java

"order=" + orderId

    + ", state=" + state

    + ", thread=" + Thread.currentThread().getName()

```

Полезен для:

- timing-sensitive bug;

- sequence values;

- rare production-like path;

- hot loop с ограниченным condition;

- caller stack logging.

Риск: expression всё равно выполняется в target JVM.

---

### Exception breakpoint

Путь:

```text

Ctrl+Shift+F8

→ Java Exception Breakpoints

→ Add

```

Использовать для:

```text

NullPointerException

OptimisticLockException

SocketTimeoutException

CompletionException

DataIntegrityViolationException

```

Настройки:

- caught;

- uncaught;

- condition;

- class filter;

- catch class filter.

Преимущество: остановка в момент throw, пока locals ещё доступны.

---

### Field watchpoint

Поставить на declaration field:

```text

Ctrl+F8

```

Режимы:

- field access;

- field modification.

Use case:

> Кто изменил `order.status`?

Риски:

- высокий overhead;

- hot field;

- reflection/JPA enhancement;

- множество instances.

Сочетать с instance filter и condition.

---

### Method breakpoint

Останавливается на method entry/exit.

Использовать, когда:

- нет line info;

- library/decompiled code;

- нужен exit;

- interface/implementations.

Не использовать default-ом: обычно тяжелее line breakpoint.

---

### Filters

#### Instance filter

Только конкретный object instance.

#### Class filter

Включить/исключить классы.

#### Caller filter

Только immediate caller.

#### Catch class filter

Exception breakpoint только при обработке определённым catcher.

---

### Dependent breakpoints

Breakpoint B активируется после A.

Пример:

```text

A: нужный HTTP controller для ORD-918

B: shared pricing method

```

Это позволяет игнорировать вызовы B из batch job.

---

### Pass count

Остановиться на каждом N-м совпавшем hit.

Use case:

- 100-я iteration;

- каждый 20-й retry;

- редкий sequence bug.

---

### Temporary breakpoint

Remove once hit.

Использовать для одноразового перехода.

---

### Breakpoint groups

Создать группу:

```text

checkout-ORD-918

```

Включить:

```text

controller

service

policy

repository

publisher

listener

```

После расследования удалить целиком.

---

## Suspend Policy

### Suspend All

Останавливает все threads.

Плюсы:

- более стабильный snapshot;

- shared state не продолжает меняться;

- полезно для lock/state analysis.

Минусы:

- приложение заморожено;

- health checks timeout;

- locks и connections удерживаются;

- future/queue expression может зависнуть;

- timing bug меняется.

### Suspend Thread

Останавливает только hit thread.

Плюсы:

- меньше disruption;

- другие requests продолжаются;

- future может завершиться другим thread.

Минусы:

- shared state меняется;

- race продолжается;

- current thread может держать DB lock.

### Non-suspending

Logpoint.

Лучший вариант для timing-sensitive наблюдения, но overhead остаётся.

---

## Frames

Frames показывают call chain selected thread:

```text

DiscountPolicy.calculate

CheckoutService.checkout

Spring proxy

TransactionInterceptor

CheckoutController.checkout

DispatcherServlet

```

Каждый frame имеет scope:

- arguments;

- locals;

- `this`;

- source position;

- expression context.

Выбор другого frame меняет:

- Variables;

- Watches;

- Evaluate Expression;

- editor location.

---

### Читать stack правильно

Слои:

```text

domain

application

Spring AOP

web/messaging

runtime/framework

```

Искать:

- wrong caller;

- duplicate invocation;

- retry;

- missing proxy;

- scheduler/listener;

- recursion;

- reflection;

- async boundary;

- transaction/security advice.

---

### Framework frames как доказательство

`TransactionInterceptor`:

- transaction advice применён.

`RetryOperationsInterceptor`:

- вызов может повторяться.

`CglibAopProxy`/JDK proxy:

- method вызван через proxy.

Отсутствие ожидаемых frames может объяснить self-invocation или неправильную bean configuration.

---

## Variables

Variables показывают:

- arguments;

- locals;

- object fields;

- static fields;

- inherited fields;

- synthetic fields;

- return values;

- inline values.

Не раскрывать object graph бездумно:

- JPA lazy SQL;

- custom renderer;

- `toString()`;

- huge collection;

- recursive graph;

- secrets.

---

## Watches

Watches — expressions, пересчитываемые при остановке.

Хороший набор:

```java

order.getId()

order.getStatus()

discount.percent()

TransactionSynchronizationManager.isActualTransactionActive()

Thread.currentThread().getName()

```

Default:

```text

3–7 watches на одну гипотезу

```

Не держать десятки старых expressions.

---

### Watch categories

```text

identity

input

business invariant

derived value

thread context

transaction context

entity state

error context

```

---

## Evaluate Expression

Shortcut:

```text

Alt+F8

```

Expression выполняется в selected frame.

Безопаснее:

```java

status == OrderStatus.PAID

order.getVersion()

System.identityHashCode(order)

```

Опасно:

```java

repository.save(order)

entityManager.flush()

client.call()

kafkaTemplate.send(...)

future.join()

mono.block()

```

Debugger выполняет реальный код в live JVM.

---

## Set Value

Путь:

```text

Variables

→ select value

→ F2

```

Использовать как controlled experiment:

> Если discount поставить 10, downstream response станет правильным?

Не использовать как fix.

Риски:

- impossible domain state;

- related fields не обновлены;

- persistence context dirty;

- remote environment mutation.

---

## Mark Object

```text

Right-click object

→ Mark Object

```

Создаётся debug label.

Use cases:

- identity;

- object replacement;

- entity merge;

- instance filter;

- track shared object.

Marked object может удерживаться debugger-ом и влиять на GC.

---

## Inspect и Referring Objects

### Inspect

Отдельное изучение object graph.

### Show Referring Objects

Показывает objects, которые удерживают reference.

Use cases:

- memory leak;

- ThreadLocal;

- static map;

- listener registry;

- cache;

- classloader retention.

Для серьёзного memory analysis — heap snapshot.

---

## Stepping

### Resume

```text

F9

```

Продолжить до следующего breakpoint.

### Step Over

```text

F8

```

Выполнить строку без входа в method.

### Step Into

```text

F7

```

Войти в вызов.

### Smart Step Into

```text

Shift+F7

```

Выбрать конкретный method/lambda на сложной строке.

### Step Out

```text

Shift+F8

```

Вернуться в caller после завершения method.

### Run to Cursor

```text

Alt+F9

```

Быстро выполнить до выбранной строки.

### Force Run to Cursor

Игнорировать breakpoints по пути.

Использовать осторожно.

### Force Step Into

Зайти в method, который debugger обычно пропускает.

---

### Stepping strategy

Плохо:

```text

F7 через Spring, Jackson, Hibernate и JDK.

```

Лучше:

```text

breakpoint на следующей application boundary

→ F9 или Run to Cursor

```

Debugging — не чтение каждой инструкции.

---

## Reset Frame

Возвращает execution к началу выбранного frame.

Но не откатывает:

- heap mutations;

- static state;

- DB writes;

- sequence values;

- network calls;

- emitted events;

- files;

- logs;

- locks/interactions.

Использовать только для pure/local methods или когда side effects полностью понятны.

---

## Method Return Values

IDEA может показывать return values после Step Over/Out.

Полезно:

```text

policy.calculate returned Discount(20%)

```

Позволяет не входить внутрь method.

---

## Inline Debugging

IDEA показывает values рядом с source.

Плюсы:

- быстрый context;

- changed values;

- branch visibility.

Риски:

- auto expressions;

- renderer overhead;

- stale interpretation;

- methods обычно избегаются, но data view settings важны.

---

## Custom Data Renderers

Вместо:

```text

Order@7f3a

```

показать:

```text

Order{id=ORD-918,status=PENDING,version=4}

```

Renderer должен быть:

```text

pure

cheap

bounded

без SQL

без HTTP

без secrets

```

Плохой renderer может скрыть N+1, изменить cache или замедлить debugger.

---

## Async Stack Traces

Обычный worker stack:

```text

Callback.run

ThreadPoolExecutor.runWorker

Thread.run

```

не показывает, где task scheduled.

IDEA связывает scheduling и execution frames:

```mermaid

flowchart LR

  A[HTTP thread] --> B[executor submit]

  B -. async link .-> C[worker thread]

  C --> D[callback]

  D --> E[current breakpoint]

```

Настройки:

```text

Settings

→ Build, Execution, Deployment

→ Debugger

→ Async Stack Traces

```

Риски:

- instrumentation overhead;

- long CompletableFuture chains;

- many continuations;

- capture throttling.

---

### Async context distinctions

| Механизм            | Что хранит             |
| ------------------- | ---------------------- |
| IDEA async frames   | Debug navigation       |
| OpenTelemetry trace | Distributed execution  |
| MDC                 | Logging context        |
| Reactor Context     | Reactive data context  |
| SecurityContext     | Authentication         |
| Spring transaction  | Thread-bound resources |

Они не взаимозаменяемы.

---

## CompletableFuture

Breakpoint points:

```text

supplyAsync

thenApply

thenCompose

exceptionally

whenComplete

```

Проверять:

- executor;

- thread;

- input;

- wrapped cause;

- cancellation;

- duplicate completion;

- captured mutable state.

Не вызывать `join()` при Suspend All: producer может быть остановлен.

---

## Reactor

Thread stack не равен logical pipeline.

Использовать:

- breakpoints inside operators;

- StepVerifier;

- checkpoints;

- structured logs;

- traces;

- Reactor Context;

- scheduler inspection.

Не вызывать:

```java

mono.block()

```

в debugger на event loop.

Это может создать deadlock или повторную subscription.

> [!note] 2026 plugin scope

> Reactive Streams support в IntelliJ IDEA может требовать отдельного plugin, а не быть bundled по умолчанию.

---

## Virtual Threads

Проверить:

```java

Thread.currentThread().isVirtual()

```

Особенности:

- много threads;

- Suspend All дорог;

- thread-local context;

- pinning;

- carrier distinction;

- debugger меняет scheduling.

Для pinning/latency:

```text

JFR

thread dump

jdk.VirtualThreadPinned events

debugger after localization

```

---

## Spring Debugger

Возможности зависят от edition/plugin и включают:

- conditional/logging breakpoints;

- runtime bean info;

- injected into/depends on;

- Spring properties в evaluator;

- bean access в expressions;

- transaction/database runtime view.

Use cases:

- какой bean реально loaded;

- какой implementation injected;

- transaction active;

- proxy/advice;

- current profile/property;

- bean dependencies.

Риск: вызов Spring bean из Evaluate — реальный method call.

---

## Spring Transactions

Debug checklist:

```text

TransactionInterceptor present?

Actual transaction active?

Read-only?

Current transaction name?

Same thread?

Proxy path?

Exception swallowed?

Propagation?

```

Watches:

```java

TransactionSynchronizationManager.isActualTransactionActive()

```

```java

TransactionSynchronizationManager.isCurrentTransactionReadOnly()

```

```java

TransactionSynchronizationManager.getCurrentTransactionName()

```

Не вызывать `entityManager.flush()` для простого наблюдения.

---

## JPA/Hibernate

Полезные проверки:

```java

entityManager.contains(entity)

```

```java

entity.getVersion()

```

```java

Persistence.getPersistenceUtil().isLoaded(entity, "items")

```

Опасно:

```java

entity.getItems().size()

```

может инициировать SQL и скрыть N+1.

Проверять:

- managed/detached;

- same instance;

- lazy state;

- dirty state;

- version;

- flush;

- proxy class;

- transaction.

---

## Exception Debugging

### Создать breakpoint из console

При stack trace IDEA может предложить создать exception breakpoint.

### Original vs wrapper

Для:

```text

CompletionException

ExecutionException

DataAccessException

```

проверять `getCause()`.

### Caught exceptions

Ожидаемые exceptions framework могут создавать noise. Использовать:

- specific class;

- uncaught only;

- condition;

- class/catch filters.

---

## Thread Dumps

Когда debugger не лучший первый инструмент:

- hang;

- deadlock;

- thread starvation;

- connection pool wait;

- stuck shutdown;

- blocked servlet threads.

В IDEA:

```text

Debug tool window

→ More

→ Get Thread Dump

```

Анализировать:

- thread states;

- repeated stacks;

- BLOCKED/WAITING;

- lock owners;

- deadlock section;

- executor queues;

- virtual threads;

- common blocking resource.

Thread dump почти не требует пошаговой остановки и показывает весь процесс.

---

## Concurrency debugging

### Race condition

Debugger может скрыть race.

Использовать:

- non-suspending logpoints;

- barriers/latches в test;

- repeated test;

- thread-specific condition;

- field watchpoint;

- JFR;

- structured events;

- deterministic scheduler where possible.

### Deadlock

Сначала thread dump.

Потом:

- lock order;

- owner;

- frames;

- synchronized blocks;

- external waits.

### Thread starvation

Смотреть:

- pool size;

- queue;

- blocking callbacks;

- DB/network;

- thread dump over time;

- profiler/JFR.

---

## Memory Tab

Memory tab позволяет:

- загрузить classes;

- увидеть instance count;

- diff между остановками;

- открыть instances;

- фильтровать instances condition-ом;

- calculate retained size;

- track new instances;

- увидеть allocation stack для tracked instances.

Use cases:

- objects растут;

- unexpected instances;

- retained listener/session;

- high allocation class;

- cache leak.

Ограничения:

- debugger overhead;

- on-demand data;

- не полная замена heap dump;

- object inspection может влиять на GC.

---

### Referring Objects

Найти, кто удерживает object:

```text

Right-click variable

→ Show Referring Objects

```

Типичные roots:

```text

static field

ThreadLocal

executor task

listener registry

cache

classloader

native reference

```

---

## Heap Snapshot

Использовать при:

- OOM;

- sustained heap growth;

- leak;

- retained graph;

- production dump.

Анализировать:

- instance count;

- shallow size;

- retained size;

- dominator-like ownership;

- paths to GC roots;

- duplicate strings;

- large collections;

- classloaders.

Heap dump может быть большим и содержать secrets/PII.

---

## CPU and Allocation Profiling

Debugger отвечает:

> Почему конкретный path дал неправильный state?

Profiler отвечает:

> Где процесс тратит CPU/время и создаёт allocations?

IntelliJ Profiler интегрирует:

- Java Flight Recorder;

- Async Profiler.

В typical configuration JetBrains может запускать оба механизма совместно для более полной картины.

Views:

- flame graph;

- call tree;

- method list;

- timeline;

- threads;

- line profiler hints;

- allocations.

---

### Когда profiler вместо debugger

| Симптом                       | Инструмент           |
| ----------------------------- | -------------------- |
| CPU 100%                      | CPU profiler         |
| Latency without obvious error | JFR/profiler         |
| Allocation rate high          | Allocation profiling |
| GC pressure                   | JFR + heap           |
| Lock contention               | JFR/thread dump      |
| Wrong value                   | Debugger             |
| Unknown field writer          | Watchpoint           |
| Memory leak                   | Heap snapshot        |

---

## Java Flight Recorder

JFR подходит для:

- CPU samples;

- allocations;

- GC;

- locks;

- thread parks;

- socket/file I/O;

- exceptions;

- class loading;

- virtual thread pinning;

- production-safe recording с умеренной конфигурацией.

Преимущество: event-based timeline.

Debugger даёт точный state, JFR — поведение во времени.

---

## Async Profiler

Сильные стороны:

- low-overhead sampling;

- CPU;

- wall-clock;

- allocations;

- native frames;

- lock events в поддерживаемых modes;

- flame graph.

Использовать для hotspot, а не business state.

---

## Profiler workflow

```text

Reproduce load

→ start recording/profile

→ select time window

→ inspect hottest threads

→ flame graph

→ expand application frames

→ line hints

→ confirm with benchmark/test

```

Не оптимизировать по одному short run без warm-up и realistic load.

---

## Debugger Overhead

IDEA имеет Overhead view для оценки debugger feature cost.

Источники overhead:

- method breakpoints;

- field watchpoints;

- Any Exception breakpoint;

- complex conditions;

- Watches method calls;

- auto `toString()`;

- type renderers;

- async stack capture;

- Method Return Values;

- Memory tracking.

Если bug исчезает под debugger:

1. проверить overhead;

2. отключить expensive features;

3. заменить breakpoint logpoint-ом;

4. использовать JFR/logging;

5. написать deterministic test.

---

## HotSwap

HotSwap позволяет reload modified classes в running debug session.

Путь:

```text

Compile and Reload Modified Files

```

или popup:

```text

Apply HotSwap

```

Полезно:

- изменить method body;

- добавить diagnostic branch;

- быстро проверить fix.

Ограничения зависят от JVM:

- structural changes могут не поддерживаться;

- fields/method signatures/class hierarchy могут требовать restart;

- Spring bean state не пересоздаётся автоматически;

- existing objects сохраняются;

- static initialization может не повториться;

- migrations/config changes не применяются.

Не считать HotSwap полноценным clean restart.

---

## Remote Debug

JVM option:

```bash

-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005

```

IDEA:

```text

Run

→ Edit Configurations

→ Remote JVM Debug

```

Kubernetes:

```bash

kubectl port-forward pod/orders-api-abc 5005:5005

```

Security:

- не публиковать port;

- bind private/localhost;

- SSH/VPN/port-forward;

- short-lived debug deployment;

- authorization/audit;

- remove JDWP after use.

> [!danger] JDWP — privileged control channel

> Подключившийся может читать память, менять state и выполнять expressions.

---

## Attach to Process

```text

Run

→ Attach to Process

```

Use cases:

- process started outside IDEA;

- local service;

- container/remote host;

- long-running job;

- arbitrary JVM.

Если приложение можно нормально стартовать из IDEA, local debug configuration проще и функциональнее.

---

## Source/Bytecode Mismatch

Признаки:

- breakpoint смещён;

- variables unavailable;

- line не соответствует execution;

- method signatures отличаются;

- expression странно resolves;

- breakpoint unverified.

Проверить:

```text

artifact version

Git commit

source attachment

module classpath

deployed image digest

compiler debug info

duplicate classes

```

---

## Decompiled Code

IDEA позволяет ставить breakpoint в decompiled classes при наличии подходящего bytecode/source mapping.

Use cases:

- library behavior;

- generated code;

- third-party bug.

Ограничения:

- line mapping;

- optimized bytecode;

- missing locals;

- synthetic constructs;

- source mismatch.

---

## Debugging application boundaries

### HTTP

```text

Filter

DispatcherServlet

Controller

Service

Repository

External client

```

### Kafka

```text

Listener

Deserializer

Handler

Transaction

Outbox

Producer callback

DLQ

```

### Scheduled job

```text

Scheduler

Job lock

Batch chunk

Repository

External dependency

```

### CLI/batch

```text

Argument parsing

Command handler

Transaction

Output

Exit code

```

Ставить first breakpoint на entry boundary, затем по business ID.

---

## Full user journey

Симптом:

> `POST /orders/ORD-918/checkout` возвращает скидку 20% вместо 10%.

### 1. Reproduce

`HTTP Client IntelliJ`:

```http

POST http://localhost:8080/api/orders/ORD-918/checkout

Content-Type: application/json

X-Correlation-ID: debug-ord-918



{

  "coupon": "SUMMER10",

  "customerId": "CUS-42"

}

```

### 2. Controller breakpoint

Condition:

```java

"ORD-918".equals(orderId)

```

### 3. Verify input

```java

request.coupon()

request.customerId()

```

### 4. Service boundary

Breakpoint before/after policy.

### 5. Watches

```java

order.getSubtotal()

order.getCustomer().isVip()

discount.percent()

```

### 6. Compare

Before policy: state correct.

After policy: 20%.

### 7. Smart Step Into

Select exact rule method.

### 8. Frames

Find both `VipRule` and `CouponRule` path.

### 9. Root cause

Rules combined instead of first-priority selection.

### 10. Regression test

```java

@Test

void appliesOnlyHighestPriorityDiscount() {

    // arrange

    // act

    // assert

}

```

### 11. Cleanup

- remove group;

- remove watches;

- disable JDWP;

- keep HTTP reproduction and test.

---

## Production-safe hierarchy

```mermaid

flowchart TD

  A[Production issue] --> B[Logs metrics traces]

  B --> C[Thread dump or JFR]

  C --> D[Heap dump if memory]

  D --> E[Reproduce locally]

  E --> F[Staging debugger]

  F --> G{Still impossible?}

  G -->|Yes| H[Controlled remote debugger]

  G -->|No| I[Fix and test]

  H --> I

```

Priority:

```text

Observability

→ dumps/profiler

→ local test

→ staging debug

→ remote production debug as last resort

```

---

## Anti-patterns

### Breakpoint everywhere

Creates noise and timing distortion.

### Step through framework line by line

Use application boundaries and frames.

### Any Exception permanently enabled

Framework exception noise.

### Evaluate repository/client in production

Real SQL/HTTP side effect.

### Lazy JPA getters in Watches

Debugger changes load state.

### Suspend All on shared service

Timeouts, locks, probe failures.

### Remote JDWP exposed

Critical security vulnerability.

### Reset Frame after payment/publish

Repeats side effects.

### Profiler used to prove business logic

Profiler shows cost, not semantic correctness.

### Debugger used for memory leak only

Heap snapshot/referring objects are better.

### Found line, no test

Root cause not protected.

---

## Senior answer (30–60 секунд на собесе)

IntelliJ debugging я начинаю с воспроизводимого сценария и business invariant, а не с случайных breakpoint-ов. Для неверного значения использую conditional line breakpoint по business ID, читаю frames, добавляю несколько Watches и ищу первую boundary, где state становится неправильным. Для неизвестного writer — field watchpoint, для swallowed exception — exception breakpoint, для timing-sensitive issue — non-suspending logpoint.

Hang и deadlock начинаю с thread dump, CPU/latency — с JFR или Async Profiler, memory leak — с heap snapshot/Memory tab. Evaluate Expression и renderers считаю исполняемым кодом: они могут вызвать SQL, HTTP или mutation. Remote JDWP использую только через tunnel и как last resort. Финал расследования — regression test и удаление временных diagnostics.

---

## Production case

### Симптом

В production раз в несколько часов checkout зависал на 30 секунд. Команда подключила remote debugger и поставила Suspend All breakpoint в service.

После этого:

- readiness probes failed;

- Pod restarted;

- DB transaction держала row lock;

- upstream retries создали duplicate load;

- исходный symptom стал хуже;

- root cause не был найден.

### Правильное расследование

1. Metrics показали рост latency и exhausted connection pool.

2. Thread dump показал десятки threads в:

   ```text

   CompletableFuture.join

   ```

3. JFR показал long socket waits и thread parks.

4. Trace показал inventory fallback.

5. Local test с controlled futures воспроизвёл deadlock:

   - request thread ждал future;

   - completion callback scheduled в том же bounded executor;

   - pool был занят waiting request tasks.

6. Debugger использован локально:

   - async stack traces;

   - thread-specific breakpoints;

   - executor queue inspection.

### Root cause

Thread pool starvation deadlock.

### Fix

- separate executor;

- non-blocking composition;

- timeout;

- bulkhead;

- metrics queue/active count;

- concurrency regression test.

### Вывод

Remote line breakpoint был самым инвазивным и наименее полезным первым инструментом. Thread dump и JFR локализовали класс проблемы быстрее.

---

## Что упускают на Middle, но обязаны знать на Senior

1. Debugger выбирают по типу симптома, а не по привычке.

2. Frames — это execution path, Watches — invariants.

3. Suspension меняет concurrency и timeout behavior.

4. Evaluate Expression и renderers выполняют реальный код.

5. Thread dump лучше debugger для hang/deadlock.

6. Profiler лучше stepping для CPU/allocation.

7. Heap snapshot лучше object browsing для leak.

8. Async stack IDEA не заменяет trace context.

9. Framework frames показывают proxy/advice order.

10. Field/method breakpoints могут быть очень дорогими.

11. HotSwap не эквивалентен clean restart.

12. Remote JDWP — security-critical interface.

13. Frame хранит references, не historical heap snapshot.

14. Lazy JPA inspection может скрыть N+1.

15. Root cause должен быть подтверждён deterministic test-ом.

---

## Практика руками

1. Создай failing unit test и debug его.

2. Поставь conditional breakpoint по business ID.

3. Создай logpoint без suspension.

4. Используй exception breakpoint.

5. Используй field watchpoint для unknown mutation.

6. Настрой caller filter.

7. Настрой dependent breakpoint.

8. Используй Pass Count.

9. Сравни Suspend All и Thread.

10. Прочитай full Spring stack.

11. Найди `TransactionInterceptor`.

12. Добавь Watches по invariant.

13. Выполни pure Evaluate Expression.

14. Намеренно вызови local side-effect expression и зафиксируй риск.

15. Mark Object и сравни identity.

16. Используй Show Referring Objects.

17. Включи Method Return Values.

18. Применяй Smart Step Into для lambda.

19. Используй Run to Cursor.

20. Проверь Reset Frame на pure method.

21. Попробуй HotSwap method body.

22. Включи async stack traces.

23. Debug CompletableFuture chain.

24. Debug Reactor callback без `block()`.

25. Запусти virtual thread.

26. Сними thread dump.

27. Создай deadlock и найди lock owners.

28. Открой Memory tab и Load Classes.

29. Track new instances.

30. Рассчитай retained size.

31. Сними heap snapshot.

32. Запусти CPU profile.

33. Запусти allocation profile.

34. Прочитай flame graph.

35. Включи debugger Overhead.

36. Подключись к local process.

37. Настрой remote JDWP через port-forward.

38. Проверь source mismatch.

39. Создай breakpoint group на user journey.

40. Заверши investigation regression test-ом.

---

## Interview questions

1. Как выбрать между debugger, thread dump и profiler?

2. Какие типы breakpoint-ов есть?

3. Чем Suspend All отличается от Suspend Thread?

4. Почему Evaluate Expression опасен?

5. Как искать first broken invariant?

6. Когда использовать field watchpoint?

7. Как debug-ить CompletableFuture?

8. Как анализировать Spring proxy/transaction frames?

9. Как debug-ить memory leak?

10. Как безопасно выполнять remote debugging?

---

## 50 follow-up questions

1. Что такое suspended program?

2. Как запустить debug configuration?

3. Что хранит stack frame?

4. Frame является heap snapshot?

5. Чем Variables отличаются от Watches?

6. Когда использовать conditional breakpoint?

7. Что такое logpoint?

8. Что такое pass count?

9. Что такое dependent breakpoint?

10. Как работает caller filter?

11. Что такое instance filter?

12. Когда нужен method breakpoint?

13. Почему field watchpoint дорогой?

14. Как работает exception breakpoint?

15. Caught vs uncaught exception?

16. Suspend All vs Thread?

17. Почему breakpoint меняет timing?

18. Что делает Step Over?

19. Step Into vs Smart Step Into?

20. Что делает Step Out?

21. Что делает Run to Cursor?

22. Что делает Reset Frame?

23. Какие side effects Reset Frame не откатывает?

24. Что делает Set Value?

25. Почему Evaluate Expression не read-only?

26. Как Mark Object помогает identity analysis?

27. Что показывают referring objects?

28. Что такое custom renderer?

29. Почему `toString()` опасен?

30. Как debugger скрывает JPA N+1?

31. Что такое async stack traces?

32. Чем async frames отличаются от trace ID?

33. Как debug-ить CompletionException?

34. Почему `future.join()` опасен при Suspend All?

35. Почему `mono.block()` опасен?

36. Как virtual threads меняют debugging?

37. Когда снимать thread dump?

38. Как найти deadlock?

39. Что показывает Memory tab?

40. Что такое retained size?

41. Когда нужен heap snapshot?

42. JFR vs Async Profiler?

43. Когда использовать CPU profiler?

44. Что показывает allocation profiler?

45. Что такое HotSwap?

46. Какие изменения HotSwap не применяет?

47. Как работает remote JDWP?

48. Почему JDWP опасен?

49. Как измерить debugger overhead?

50. Чем должно завершаться расследование?

---

## Шпаргалка на 30 секунд

- Сначала symptom и invariant, потом tool.

- Wrong value → conditional breakpoint + frames + watches.

- Unknown writer → field watchpoint.

- Hidden exception → exception breakpoint.

- Timing bug → logpoint.

- Hang/deadlock → thread dump.

- CPU/latency → JFR/Async Profiler.

- Memory leak → heap snapshot/Memory tab.

- `Ctrl+F8` breakpoint.

- `Shift+F9` debug.

- `F7/F8/Shift+F8/F9` step/resume.

- `Shift+F7` Smart Step Into.

- `Alt+F8` Evaluate Expression.

- Evaluate и renderers выполняют code.

- Suspend All может вызвать timeout/deadlock.

- Frames показывают path, Watches — invariant.

- HotSwap не clean restart.

- JDWP только через защищённый tunnel.

- Production: observability first, debugger last.

- Финал — regression test и cleanup.

---

## Что почитать дальше

1. [IntelliJ IDEA — Debug code](https://www.jetbrains.com/help/idea/debugging-code.html) — общий debugging lifecycle и возможности Java debugger.

2. [IntelliJ IDEA — Debug tool window](https://www.jetbrains.com/help/idea/debug-tool-window.html) — threads, frames, variables и управление session.

3. [IntelliJ IDEA — Breakpoints](https://www.jetbrains.com/help/idea/using-breakpoints.html) — line, method, field, exception breakpoints, conditions и filters.

4. [IntelliJ IDEA — Examine suspended program](https://www.jetbrains.com/help/idea/examining-suspended-program.html) — Variables, Watches, Evaluate Expression, object labels и references.

5. [IntelliJ IDEA — Step through program](https://www.jetbrains.com/help/idea/stepping-through-the-program.html) — stepping actions и Reset Frame.

6. [IntelliJ IDEA — Debug asynchronous code](https://www.jetbrains.com/help/idea/debug-asynchronous-code.html) — async stack traces, capture points и overhead.

7. [IntelliJ IDEA — Spring debugger](https://www.jetbrains.com/help/idea/spring-debugger.html) — runtime beans, transactions и Spring-aware evaluation.

8. [IntelliJ IDEA — Thread dumps](https://www.jetbrains.com/help/idea/thread-dumps.html) — dump capture и navigation.

9. [IntelliJ IDEA — Analyze objects in JVM heap](https://www.jetbrains.com/help/idea/analyze-objects-in-the-jvm-heap.html) — Memory tab, instances, diff, retained size и allocation tracking.

10. [IntelliJ IDEA — Memory snapshots](https://www.jetbrains.com/help/idea/create-a-memory-snapshot.html) — создание и открытие heap snapshots.

11. [IntelliJ IDEA — Profiler introduction](https://www.jetbrains.com/help/idea/profiler-intro.html) — выбор profiling workflow.

12. [IntelliJ IDEA — CPU and allocation profiling](https://www.jetbrains.com/help/idea/cpu-and-allocation-profiling-basic-concepts.html) — JFR и Async Profiler.

13. [IntelliJ IDEA — Read profiling report](https://www.jetbrains.com/help/idea/read-the-profiling-report.html) — flame graph, call tree, threads и line hints.

14. [IntelliJ IDEA — Monitor debugger overhead](https://www.jetbrains.com/help/idea/monitor-debugger-overhead.html) — стоимость breakpoint-ов и debugger features.

15. [IntelliJ IDEA — Alter execution flow](https://www.jetbrains.com/help/idea/altering-the-program-s-execution-flow.html) — HotSwap и runtime flow changes.

16. [IntelliJ IDEA — Attach to process](https://www.jetbrains.com/help/idea/attach-to-process.html) — local/remote attach.

17. [IntelliJ IDEA — Remote debug tutorial](https://www.jetbrains.com/help/idea/tutorial-remote-debug.html) — JDWP configuration.

18. [IntelliJ IDEA — Analyze external stack traces](https://www.jetbrains.com/help/idea/analyzing-external-stacktraces.html) — external exception/thread dump navigation.

---

## Недостающие смежные темы

- [[13_IntelliJ_Tooling_Debug/Breakpoints Advanced|Breakpoints Advanced]] — conditions, filters, field/method/exception breakpoint-ы.

- [[13_IntelliJ_Tooling_Debug/Debugger Watches and Frames|Debugger Watches and Frames]] — call stack, scope и invariants.

- [[13_IntelliJ_Tooling_Debug/Evaluate Expression|Evaluate Expression]] — expression execution и side effects.

- [[13_IntelliJ_Tooling_Debug/HTTP Client IntelliJ|HTTP Client IntelliJ]] — воспроизводимые HTTP user journeys.

- [[13_IntelliJ_Tooling_Debug/Database Tools IntelliJ|Database Tools IntelliJ]] — SQL verification и DB state.

- [[05_JVM_Performance_Debug/Thread Dump Analysis|JVM Thread Dump]] — deadlocks, blocked threads и starvation.

- [[13_IntelliJ_Tooling_Debug/Remote Debug Java|Remote JVM Debug]] — JDWP, Kubernetes и security.

- [[12_Observability_Production/Production Debugging Master Map|Concurrency Debugging]] — races, locks, pools и virtual threads.

- JPA Hibernate Debugging — persistence context, lazy loading и N+1.

- [[06_Spring_Enterprise/Spring Transactions|Spring Transactions]] — proxy, propagation, rollback и resources.

- [[04_Concurrency/CompletableFuture|CompletableFuture]] — async stages и exception propagation.

- Reactor Debugging — scheduler, Context и checkpoints.

- JVM Memory Master Map — heap, GC, OOM и leaks.

- JFR Async Profiler — CPU, allocation, locks и event timeline.

- [[12_Observability_Production/Structured Logging|Structured Logging]] — production diagnostics без suspension.

- [[12_Observability_Production/Correlation ID Trace ID|Correlation ID Trace ID]] — поиск одного execution path.

- [[12_Observability_Production/Production Debugging Master Map|Production Debugging Master Map]] — incident-oriented выбор инструментов.
