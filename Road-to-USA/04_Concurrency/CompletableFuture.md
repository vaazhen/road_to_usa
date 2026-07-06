---
type: skill
area: Concurrency
level: senior
status: weak
current_score: 2
target_score: 4
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - concurrency
related:
---

---

# CompletableFuture — тренажёр Senior-уровня

> Формат: **без готовых решений к вопросам**.

> Цель: понимать `CompletableFuture` не как “async/await по-джавовски”, а как graph of dependent stages: где выполняются callbacks, как текут exceptions, почему `commonPool` опасен, как ставить timeouts, как не блокировать executor и как не устроить fan-out incident в production.

---

## TL;DR

`CompletableFuture<T>` — это `Future`, который можно завершить вручную, и одновременно `CompletionStage`, к которому можно цеплять зависимые async/sync стадии. Главная Senior-тема: не методы API сами по себе, а execution model — кто выполняет stage, где executor, как распространяются ошибки, что делает `thenApply` vs `thenCompose`, когда использовать `allOf`, как ограничивать concurrency и почему `join()` внутри chain может забить пул.

---

## Mental model

Представь production-процесс как граф задач.

- Один узел получает пользователя.

- Второй параллельно получает тариф.

- Третий получает feature flags.

- Четвёртый объединяет результаты.

- Пятый делает fallback, если один downstream упал.

- Шестой ставит timeout, чтобы request не висел бесконечно.

`CompletableFuture` — это не “поток”. Это узел/граф завершений. Поток появляется только тогда, когда task реально где-то выполняется: в `ForkJoinPool.commonPool`, custom `Executor`, caller thread или thread, который завершил предыдущую stage.

Где метафора ломается: граф выглядит красиво, но внутри легко спрятать blocking calls, `join`, shared mutable state, общий executor для CPU и IO, потерянные exceptions и fan-out без лимитов. Тогда “асинхронность” становится фабрикой latency incidents.

---

## Как это работает внутри

### 1. `CompletableFuture` = `Future` + `CompletionStage`

`CompletableFuture<T>` реализует:

- `Future<T>` — можно получить результат, проверить завершение, отменить;

- `CompletionStage<T>` — можно строить цепочки dependent actions.

Пример:

```java

import java.util.concurrent.CompletableFuture;



class Example {

    CompletableFuture<String> loadName() {

        return CompletableFuture.supplyAsync(() -> "Max");

    }

}

```

Senior-нюанс: `CompletableFuture` сам по себе не создаёт “магический async”. `supplyAsync/runAsync` отправляют работу в executor. Если executor не указан, будет default async execution facility.

---

### 2. Default executor и `ForkJoinPool.commonPool`

Async-методы без явного `Executor` обычно используют `ForkJoinPool.commonPool()`.

```java

CompletableFuture.supplyAsync(() -> loadFromApi());

```

Проблема: common pool — общий ресурс JVM. Если туда положить blocking IO, долгие network calls или heavy CPU tasks без контроля, можно повлиять на чужой код, который тоже использует common pool.

Senior-правило: для production backend чаще явно указывать executor под тип работы:

- CPU-bound executor;

- IO-bound executor;

- bounded executor;

- virtual-thread executor;

- отдельный executor для конкретного integration/downstream.

---

### 3. Non-async vs async variants

Есть методы:

```java

thenApply(...)

thenApplyAsync(...)

thenApplyAsync(..., executor)

```

Разница:

- `thenApply` может выполниться в thread, который завершил предыдущую stage;

- `thenApplyAsync` без executor — default async executor;

- `thenApplyAsync` с executor — явно заданный executor.

Senior-ловушка: “Async” в названии не всегда значит “новый поток”. Это значит, что action будет поставлен на asynchronous execution facility.

---

### 4. Transformation: `thenApply`

`thenApply` — синхронное преобразование значения:

```java

CompletableFuture<Integer> length =

    CompletableFuture.completedFuture("java")

        .thenApply(String::length);

```

Используй, когда функция возвращает обычное значение `R`.

---

### 5. Flattening: `thenCompose`

Если функция возвращает другой `CompletionStage`, нужен `thenCompose`, а не `thenApply`.

```java

CompletableFuture<User> userFuture = loadUser(userId);



CompletableFuture<Account> accountFuture =

    userFuture.thenCompose(user -> loadAccount(user.id()));

```

Если использовать `thenApply`, получишь nested future:

```java

CompletableFuture<CompletableFuture<Account>>

```

Senior-нюанс: `thenCompose` = async flatMap.

---

### 6. Combining: `thenCombine`

Если две независимые задачи нужно объединить:

```java

CompletableFuture<User> user = loadUser(id);

CompletableFuture<Tariff> tariff = loadTariff(id);



CompletableFuture<UserView> view =

    user.thenCombine(tariff, UserView::new);

```

Senior-нюанс: независимые задачи можно запускать параллельно, зависимые — через `thenCompose`.

---

### 7. `allOf`

`CompletableFuture.allOf(...)` завершается, когда завершились все переданные futures.

Но `allOf` возвращает:

```java

CompletableFuture<Void>

```

То есть результаты нужно собрать отдельно из исходных futures.

Senior-нюанс: если один future завершился exceptionally, `allOf` тоже завершится exceptionally. Нужно явно продумать fallback/partial success.

---

### 8. `anyOf` / race

`anyOf(...)` завершается, когда завершился любой future.

Подходит для:

- race between replicas;

- fastest response wins;

- timeout-like patterns;

- speculative calls.

Риски:

- остальные задачи сами по себе не обязательно остановятся;

- нужен cancellation/cleanup;

- результат `Object`, нужна аккуратная типизация.

---

### 9. Exceptions: `exceptionally`, `handle`, `whenComplete`

Три разных смысла:

- `exceptionally` — recovery только при exception;

- `handle` — transform/recover и при success, и при failure;

- `whenComplete` — side effect/наблюдение, обычно не recovery.

Пример форм:

```java

future.exceptionally(ex -> fallback);

future.handle((value, ex) -> ex == null ? value : fallback);

future.whenComplete((value, ex) -> log(value, ex));

```

Senior-нюанс: `whenComplete` не должен случайно скрывать recovery-логику. Recovery лучше делать явно.

---

### 10. `get()` vs `join()`

- `get()` бросает checked `ExecutionException` / `InterruptedException`.

- `join()` бросает unchecked `CompletionException`.

- `get(timeout, unit)` ждёт ограниченное время.

- `join()` без timeout может зависнуть надолго.

Senior-нюанс: `join()` внутри worker-пула может превратить async-chain в блокирующий код и вызвать starvation/deadlock-like behavior.

---

### 11. Timeouts

В современных Java есть:

```java

orTimeout(timeout, unit)

completeOnTimeout(defaultValue, timeout, unit)

```

Смысл:

- `orTimeout` завершает future exceptionally по timeout;

- `completeOnTimeout` завершает default value, если не успело.

Senior-нюанс: timeout на future не гарантирует, что underlying network call/DB query реально остановился. Нужны timeouts на HTTP client/DB driver и cancellation strategy.

---

### 12. Cancellation

`CompletableFuture.cancel(...)` завершает future через cancellation/exceptional completion.

Но `CompletableFuture` обычно не контролирует computation напрямую. Поэтому cancellation future ≠ гарантированная остановка выполняющейся задачи.

Senior-вопрос: “Что произойдёт с HTTP call, если ты cancel-нул CompletableFuture wrapper?”

---

### 13. Context propagation

В async chains теряется thread-bound context:

- `ThreadLocal`;

- MDC;

- security context;

- tracing context;

- transaction context.

Если stage выполняется в другом executor/thread, context может не переехать.

Senior-нюанс: в production нужно явно думать про propagation, особенно для logging/tracing/security.

---

### 14. Transactions and `@Transactional`

Нельзя наивно ожидать, что Spring transaction context автоматически живёт внутри async stage.

Пример риска:

```java

@Transactional

public CompletableFuture<Void> process() {

    return CompletableFuture.runAsync(() -> repository.save(...));

}

```

Проблемы:

- другая thread;

- другой transaction boundary;

- connection/session не те;

- exception может прийти после выхода из метода;

- rollback ожидания неверные.

---

### 15. Fan-out без лимита

Плохо:

```java

var futures = ids.stream()

    .map(id -> CompletableFuture.supplyAsync(() -> callDownstream(id)))

    .toList();

```

Если `ids = 50_000`, ты можешь создать 50_000 задач и ударить downstream.

Senior-решение не “не использовать CompletableFuture”, а ограничить concurrency:

- bounded executor;

- semaphore;

- rate limiter;

- batching;

- bulkhead;

- backpressure;

- structured concurrency / virtual threads с лимитами.

---

### 16. CompletableFuture vs Virtual Threads

Virtual threads делают blocking-style код дешевле по потокам. Они не отменяют `CompletableFuture`, но меняют выбор:

- если задача — простой request-scoped fan-out с blocking clients, virtual threads + structured concurrency могут быть проще;

- если API уже callback/future-based, `CompletableFuture` естественен;

- если нужен complex async graph, composition, retries, racing — `CompletableFuture` всё ещё полезен;

- если цепочка стала нечитаемой — возможно, лучше вернуться к structured/blocking style.

---

## Senior answer (30-60 секунд на собесе)

Собери ответ сам по этой структуре:

1. Что такое `CompletableFuture`.

2. Чем он отличается от обычного `Future`.

3. Что такое `CompletionStage`.

4. Объясни execution model: non-async vs async methods, default executor, explicit executor.

5. Объясни `thenApply`, `thenCompose`, `thenCombine`, `allOf`.

6. Объясни exception handling: `exceptionally`, `handle`, `whenComplete`.

7. Назови production-риски: common pool, blocking join, executor starvation, fan-out без лимита, context loss, timeouts/cancellation mismatch.

8. Скажи, когда не использовать: простая последовательная логика, transaction-bound code, когда virtual threads/structured concurrency дают проще и безопаснее.

---

## Production case

Сценарий для самостоятельного разбора:

> В endpoint-е нужно было собрать страницу пользователя: профиль, тариф, рекомендации, флаги и баланс. Команда сделала 5 `CompletableFuture.supplyAsync(...)` без явного executor и объединила через `allOf`. На нагрузке p95 вырос, часть запросов зависала, а unrelated background jobs тоже замедлились. В thread dump видно много задач в `ForkJoinPool.commonPool`.

Разбери сам:

1. Почему использование common pool могло ударить по unrelated tasks?

2. Какие из 5 задач CPU-bound, а какие IO-bound?

3. Почему blocking HTTP/DB calls в common pool — риск?

4. Почему `allOf().join()` может усилить проблему?

5. Какие метрики нужны по executor?

6. Какой executor выбрать для каждого типа работы?

7. Как ограничить fan-out/concurrency?

8. Как поставить timeouts на future и на HTTP client?

9. Как обеспечить partial fallback?

10. Как сохранить trace/MDC context?

11. Как протестировать деградацию downstream?

12. Какой postmortem action добавить в code review checklist?

Ожидаемый Senior-вывод: проблема не в `CompletableFuture`, а в неуправляемой async-модели без executor ownership, timeouts, лимитов и observability.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **CompletableFuture — это не thread**

   Это объект завершения/граф стадий. Потоки приходят из executor-а.

2. **Async без executor = скрытый dependency на common pool**

   В production это часто плохой default для IO/downstream calls.

3. **Non-async callback может выполниться в thread, который completed previous stage**

   Это влияет на latency, locks, MDC, transaction assumptions и неожиданные side effects.

4. **`thenApply` vs `thenCompose` — это map vs flatMap**

   Непонимание ведёт к `CompletableFuture<CompletableFuture<T>>` и кривому join.

5. **Timeout future не всегда отменяет underlying operation**

   Нужно ставить timeout на клиент/драйвер и понимать cancellation semantics.

6. **`allOf` не даёт typed results**

   Нужно правильно собрать результаты и обработать exceptional completion/partial success.

7. **Context propagation не бесплатная**

   ThreadLocal/MDC/security/trace context может потеряться при переходе между executor-ами.

8. **CompletableFuture и Spring transactions плохо сочетаются наивно**

   Transaction boundary thread-bound; async stage может жить уже вне транзакции.

---

## Типичные ошибки и антипаттерны

### 1. `supplyAsync` без executor для blocking IO

```java

import java.util.concurrent.CompletableFuture;



class Example {

    CompletableFuture<String> load() {

        return CompletableFuture.supplyAsync(() -> blockingHttpCall());

    }



    String blockingHttpCall() {

        return "response";

    }

}

```

Почему опасно:

- уйдёт в common pool;

- blocking IO забивает workers;

- страдают другие пользователи common pool;

- нет ownership/metrics/limits.

---

### 2. `join()` внутри async chain

```java

CompletableFuture<User> user = loadUser();

CompletableFuture<Account> account = loadAccount();



CompletableFuture<View> view =

    user.thenApply(u -> new View(u, account.join()));

```

Почему плохо:

- callback блокируется, ожидая другой future;

- можно получить starvation;

- лучше использовать `thenCombine`, если задачи независимы.

---

### 3. `thenApply` вместо `thenCompose`

```java

CompletableFuture<CompletableFuture<Account>> nested =

    loadUser().thenApply(user -> loadAccount(user.id()));

```

Почему плохо:

- получился nested future;

- downstream код начинает делать лишние `join`;

- error propagation становится менее очевидной.

---

### 4. Потерянный exception

```java

CompletableFuture.runAsync(() -> {

    throw new RuntimeException("boom");

});

```

Почему опасно:

- если future никто не observed через `join/get/whenComplete`, exception может остаться незамеченным;

- логов может не быть;

- задача “тихо” завершилась exceptionally.

---

### 5. `exceptionally` как скрытие ошибки

```java

future.exceptionally(ex -> null);

```

Почему плохо:

- ошибка превращается в `null`;

- downstream получает невалидное значение;

- observability теряется;

- лучше явно логировать и возвращать доменный fallback/result.

---

### 6. `allOf` без сбора результатов и обработки ошибок

```java

CompletableFuture<Void> all = CompletableFuture.allOf(f1, f2, f3);

all.join();

```

Почему недостаточно:

- `allOf` возвращает `Void`;

- результат нужно брать из исходных futures;

- exceptional completion одной stage влияет на all;

- partial success нужно проектировать явно.

---

### 7. Async внутри `@Transactional`

```java

@Transactional

public CompletableFuture<Void> process() {

    return CompletableFuture.runAsync(() -> repository.save(...));

}

```

Почему риск:

- transaction context не обязан перейти в другую thread;

- exception может произойти после выхода из метода;

- rollback ожидания неверные;

- connection/session boundary ломается.

---

### 8. Fan-out без ограничений

```java

var futures = ids.stream()

    .map(id -> CompletableFuture.supplyAsync(() -> call(id), executor))

    .toList();

```

Почему опасно:

- количество задач равно количеству ids;

- можно пробить downstream/rate limit;

- executor queue может вырасти;

- memory pressure;

- latency amplification.

---

## Практика руками

### Задача 1 — thenApply vs thenCompose

Сделай:

- `CompletableFuture<User> loadUser()`;

- `CompletableFuture<Account> loadAccount(long userId)`.

Собери цепочку через `thenApply`, потом через `thenCompose`.

Результат:

- покажи тип результата в обоих случаях;

- где появляется nested future;

- объясни аналогию map/flatMap.

---

### Задача 2 — thenCombine вместо join

Сделай две независимые задачи:

- profile;

- tariff.

Сначала объедини через `join()` внутри `thenApply`.

Потом перепиши через `thenCombine`.

Результат:

- сравни читаемость;

- объясни риск блокировки;

- покажи, какой код защищаешь на code review.

---

### Задача 3 — common pool incident lab

Запусти 1000 `supplyAsync` задач без executor, каждая делает `Thread.sleep(1000)`.

Параллельно запусти ещё несколько CPU tasks через common pool.

Результат:

- посмотри thread names;

- зафиксируй влияние на чужие tasks;

- перепиши с custom executor;

- объясни, почему common pool плох как default для blocking IO.

---

### Задача 4 — exception propagation

Собери цепочку:

- stage 1 success;

- stage 2 throws exception;

- stage 3 `thenApply`;

- `exceptionally`;

- `handle`;

- `whenComplete`.

Результат:

- какие stages выполняются;

- что получает `exceptionally`;

- чем отличается `handle`;

- что логировать.

---

### Задача 5 — timeout mismatch

Сделай future, который спит 5 секунд.

Добавь:

- `orTimeout(1, SECONDS)`;

- `completeOnTimeout("fallback", 1, SECONDS)`.

Результат:

- что видит caller;

- продолжает ли underlying task выполняться;

- что нужно для реального stop/cancel.

---

### Задача 6 — allOf typed collector

Сделай список `CompletableFuture<UserDto>`.

Используй `allOf`, потом собери `List<UserDto>`.

Результат:

- реализация;

- обработка exception одного future;

- partial success вариант;

- почему `allOf` сам не возвращает `List<T>`.

---

### Задача 7 — bounded fan-out

Смоделируй 10_000 ids и downstream call.

Сделай варианты:

1. unlimited futures;

2. fixed thread pool;

3. semaphore limit;

4. batching.

Результат:

- latency;

- queue size;

- downstream pressure;

- какой вариант production-safe.

---

### Задача 8 — MDC/context propagation

Сделай `ThreadLocal<String>` или MDC-like context.

Запусти async chain с другим executor.

Результат:

- где context потерялся;

- как вручную перенести;

- какие risks в tracing/logging/security.

---

### Задача 9 — cancel experiment

Сделай long-running task.

Вызови:

```java

future.cancel(true);

```

Результат:

- что стало с future state;

- остановилась ли задача физически;

- как task должна проверять interruption/cancellation.

---

### Задача 10 — CompletableFuture vs virtual threads

Один и тот же fan-out кейс реализуй:

1. через `CompletableFuture`;

2. через virtual threads + blocking style;

3. через sequential baseline.

Результат:

- читаемость;

- error handling;

- timeouts;

- cancellation;

- где какой подход лучше.

---

## Interview questions

1. Что такое `CompletableFuture`?

2. Чем `CompletableFuture` отличается от `Future`?

3. Что такое `CompletionStage`?

4. Что делает `supplyAsync`?

5. Что делает `runAsync`?

6. Какой executor используется, если его не указать?

7. Почему common pool опасен для blocking IO?

8. Чем `thenApply` отличается от `thenApplyAsync`?

9. Кто выполняет non-async callback?

10. Чем `thenApply` отличается от `thenCompose`?

11. Чем `thenCombine` отличается от `thenCompose`?

12. Когда нужен `allOf`?

13. Почему `allOf` возвращает `CompletableFuture<Void>`?

14. Когда нужен `anyOf`?

15. Какие риски у `anyOf`?

16. Чем `exceptionally` отличается от `handle`?

17. Чем `handle` отличается от `whenComplete`?

18. Что произойдёт с exception в async stage, если future никто не прочитал?

19. Чем `get()` отличается от `join()`?

20. Почему `join()` может быть опасен внутри executor task?

21. Что делает `orTimeout`?

22. Что делает `completeOnTimeout`?

23. Останавливает ли timeout underlying operation?

24. Что делает `cancel()` у `CompletableFuture`?

25. Гарантирует ли `cancel(true)` interrupt задачи?

26. Как ограничить concurrency при fan-out?

27. Как связаны CompletableFuture и backpressure?

28. Как сохранить MDC/trace context?

29. Почему async внутри `@Transactional` опасен?

30. Как выбрать executor для CPU-bound задач?

31. Как выбрать executor для IO-bound задач?

32. Когда virtual threads лучше CompletableFuture?

33. Когда CompletableFuture лучше virtual threads?

34. Как собрать typed list из `allOf`?

35. Как реализовать fallback для одной failed stage?

36. Как реализовать partial success?

37. Как диагностировать executor starvation?

38. Какие метрики executor нужны?

39. Как правильно логировать async exceptions?

40. Когда CompletableFuture ухудшает читаемость?

---

## Follow-up вопросы с подвохом

1. Если метод называется `thenApplyAsync`, значит ли это, что будет создан новый поток?

2. Если `supplyAsync` вернул future, значит ли это, что задача уже завершилась?

3. Если `orTimeout` сработал, остановился ли HTTP call?

4. Если `cancel(true)` вызван, будет ли thread interrupted?

5. Почему `CompletableFuture` может завершиться exceptionally, но в логах ничего нет?

6. Почему `thenCompose` называют flatMap?

7. Почему `thenApply` иногда выполняется в caller thread?

8. Почему `allOf` при одной ошибке может усложнить partial result?

9. Почему `anyOf` может оставить “проигравшие” задачи работать?

10. Почему common pool может стать shared bottleneck всей JVM?

11. Почему fixed thread pool не всегда решает проблему?

12. Почему virtual threads не отменяют bulkheads?

13. Почему `CompletableFuture` не даёт structured concurrency из коробки?

14. Почему async chain может потерять transaction/security context?

15. Почему `whenComplete` не стоит использовать как recovery по умолчанию?

16. Почему `exceptionally(ex -> null)` почти всегда плохая идея?

17. Почему CPU-bound и IO-bound задачи лучше разводить по executor-ам?

18. Почему chain из 20 стадий хуже расследовать в incident?

19. Почему `CompletableFuture` часто плохо сочетается с imperative transaction code?

20. Как бы ты сделал timeout + fallback + cancellation + metrics правильно?

---

## Шпаргалка на 30 секунд

- `CompletableFuture` = manually completable `Future` + `CompletionStage` graph.

- Потоки берутся из executor-а; без executor async обычно идёт в `ForkJoinPool.commonPool`.

- `thenApply` = transform value; `thenCompose` = flatten async future; `thenCombine` = combine independent futures.

- `allOf` ждёт все, но возвращает `Void`; результаты собираются из исходных futures.

- `exceptionally` = recovery on failure; `handle` = success/failure transform; `whenComplete` = side effect/observe.

- `get()` wraps in checked `ExecutionException`; `join()` throws unchecked `CompletionException`.

- Timeout future не гарантирует остановку underlying IO.

- Главные production-риски: common pool, blocking `join`, fan-out без лимитов, lost exceptions, context loss.

---

## Что почитать дальше

1. [Oracle Java 25 — `CompletableFuture`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CompletableFuture.html)

   Главный API reference: policies, default executor, cancellation, `join/get`, timeouts, `allOf/anyOf`.

2. [Oracle Java 25 — `CompletionStage`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CompletionStage.html)

   Для понимания graph of dependent stages и правил completion.

3. [Oracle Java 25 — `ForkJoinPool`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ForkJoinPool.html)

   Читать про common pool, work-stealing и почему нельзя бездумно грузить его blocking задачами.

4. [Oracle Java 25 — `Executor`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/Executor.html)

   База для понимания, что async task всегда где-то выполняется.

5. `Java Concurrency in Practice`, Brian Goetz — главы про tasks, cancellation, executors.

   Книга до `CompletableFuture`, но база про pools/cancellation/resource ownership обязательна.

6. [[04_Concurrency/Virtual Threads|Virtual Threads]]

   Смежная тема: когда проще заменить сложный future graph на structured blocking style.

---

## Недостающие смежные темы

- [[04_Concurrency/ExecutorService|ExecutorService Deep Dive]] — executor ownership, queues, rejection, shutdown.

- ForkJoinPool Common Pool — work-stealing, common pool risks, blocking compensation.

- CompletableFuture Exception Handling — отдельный граф для `handle/exceptionally/whenComplete`.

- Timeouts Retries Cancellation — future timeout vs real IO timeout.

- Bulkhead and Backpressure — ограничение fan-out и защита downstream.

- MDC and Context Propagation — logging/tracing/security context across async boundaries.

- [[04_Concurrency/Virtual Threads|Virtual Threads]] — альтернатива сложным async chains.

- Structured Concurrency — request-scoped concurrent tasks и lifecycle.

- Spring Async and Transactions — `@Async`, `@Transactional`, executor configuration.

- Reactive vs CompletableFuture vs Virtual Threads — выбор модели concurrency.

---

## Критерии закрытия темы

- [ ] Могу объяснить `CompletableFuture` за 60 секунд.

- [ ] Могу объяснить разницу `Future` / `CompletableFuture` / `CompletionStage`.

- [ ] Могу объяснить default executor и common pool risk.

- [ ] Могу отличить `thenApply`, `thenCompose`, `thenCombine`.

- [ ] Могу правильно собрать typed results из `allOf`.

- [ ] Могу объяснить `exceptionally`, `handle`, `whenComplete`.

- [ ] Могу объяснить `get` vs `join`.

- [ ] Могу объяснить timeout vs cancellation vs underlying operation.

- [ ] Могу спроектировать bounded fan-out.

- [ ] Могу объяснить lost context/MDC problem.

- [ ] Могу объяснить async + transaction risk.

- [ ] Могу диагностировать executor starvation.

- [ ] Могу ответить на 30+ вопросов выше без подглядывания.

- [ ] Могу выполнить hands-on задачи 1, 2, 4, 6, 7 и 8.

---

## Самооценка

| Критерий | 0 | 1 | 2 | 3 | 4 | 5 |

|---|---:|---:|---:|---:|---:|---:|

| Core API | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Execution model | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Composition | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Exception handling | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Executor ownership | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Production debugging | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Готов к Senior follow-up | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

---

## Связанные темы

- [[04_Concurrency/Concurrency Master Map|Concurrency Master Map]]

- [[04_Concurrency/ExecutorService|ExecutorService Deep Dive]]

- ForkJoinPool Common Pool

- CompletableFuture Exception Handling

- Timeouts Retries Cancellation

- Bulkhead and Backpressure

- MDC and Context Propagation

- [[04_Concurrency/Virtual Threads|Virtual Threads]]

- Structured Concurrency

- Spring Async and Transactions

- Reactive vs CompletableFuture vs Virtual Threads
