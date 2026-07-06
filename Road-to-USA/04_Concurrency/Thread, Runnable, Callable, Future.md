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

# Thread / Runnable / Callable / Future — тренажёр Senior-уровня

> Формат: **без готовых решений к вопросам**.

> Цель: не путать “поток”, “задачу”, “результат задачи” и “механизм запуска”. Senior должен уверенно объяснять `start()` vs `run()`, lifecycle thread-а, platform vs virtual threads, daemon threads, interruption, `Runnable` vs `Callable`, `Future.get`, cancellation, exception handling и happens-before через start/join/Future.get.

---

## TL;DR

`Thread` — это execution context: отдельный поток выполнения. `Runnable` — задача без результата и checked exception. `Callable<V>` — задача с результатом и checked exception. `Future<V>` — handle на асинхронное вычисление: можно ждать результат, проверять статус и пытаться отменить. В modern backend обычно не создают raw `Thread` руками на каждый request, а используют `ExecutorService`, virtual threads или higher-level concurrency API.

---

## Mental model

Представь производственный цех.

- `Thread` — рабочий.

- `Runnable` — инструкция “сделай действие, результата не возвращай”.

- `Callable<T>` — инструкция “сделай действие и верни результат T, либо сообщи ошибку”.

- `Future<T>` — талон на результат: по нему можно подойти позже и получить результат, узнать, завершилась ли задача, или попытаться отменить заказ.

- `ExecutorService` — диспетчер, который решает, какой рабочий возьмёт какую инструкцию.

Где метафора ломается: `Future.cancel(true)` не “убивает рабочего”. Это попытка отмены, обычно через interrupt. Если задача не умеет реагировать на interruption, она может продолжить работать.

---

## Как это работает внутри

### 1. Thread

`Thread` — объект, представляющий поток выполнения в JVM.

Пример:

```java

class Example {

    public static void main(String[] args) {

        Thread thread = new Thread(() -> {

            System.out.println(Thread.currentThread().getName());

        }, "worker-1");



        thread.start();

    }

}

```

Важно:

- `start()` создаёт/планирует новый поток выполнения и вызывает `run()` в новом thread-е;

- `run()` обычный method call, если вызвать его напрямую;

- thread можно start-нуть только один раз;

- после завершения thread нельзя restart-нуть.

---

### 2. `start()` vs `run()`

Главная ловушка:

```java

Thread thread = new Thread(() -> System.out.println(Thread.currentThread().getName()));



thread.run();   // выполнится в текущем потоке

thread.start(); // выполнится в новом потоке

```

Senior-формулировка: `start()` устанавливает lifecycle thread-а и создаёт happens-before edge от действий до `start()` к действиям started thread-а. `run()` — обычный вызов метода без нового thread-а.

---

### 3. Thread lifecycle

Основные состояния:

- `NEW` — создан, но `start()` ещё не вызван;

- `RUNNABLE` — готов выполняться или выполняется;

- `BLOCKED` — ждёт monitor lock;

- `WAITING` — ждёт без timeout;

- `TIMED_WAITING` — ждёт с timeout;

- `TERMINATED` — завершён.

Senior-нюанс: `RUNNABLE` в Java thread dump не означает “прямо сейчас на CPU”. Это может быть runnable с точки зрения JVM/OS.

---

### 4. Platform threads

Platform thread обычно мапится 1:1 на OS/kernel thread.

Плюсы:

- привычная модель;

- подходит для CPU-bound и любых задач;

- зрелая диагностика.

Минусы:

- дорогой stack/OS resource;

- нельзя создавать бесконечно много;

- thread-per-request плохо масштабируется на блокирующем IO без лимитов.

---

### 5. Virtual threads

Virtual thread — lightweight thread, планируемый Java runtime, а не напрямую OS.

Подходит для:

- blocking-style IO;

- request-per-task style;

- большого количества коротких/ожидающих задач;

- упрощения кода по сравнению с callback/reactive chains.

Не подходит как silver bullet для:

- long-running CPU intensive tasks;

- обхода DB pool limits;

- обхода rate limits;

- отсутствия backpressure;

- плохих locks/deadlocks.

Senior-формулировка: virtual threads уменьшают стоимость thread-а, но не отменяют resource ownership.

---

### 6. Daemon vs non-daemon threads

Non-daemon threads удерживают JVM от завершения.

Daemon threads не удерживают JVM: если остались только daemon threads, shutdown sequence может начаться.

Риск:

```java

Thread t = new Thread(task);

t.setDaemon(true);

t.start();

```

Если задача важная, daemon thread может быть оборван при завершении JVM. Daemon — не способ graceful shutdown.

---

### 7. Thread name

Thread name — production-observability must-have.

Плохо:

```text

Thread-42

pool-7-thread-13

```

Лучше:

```text

payment-worker-1

import-csv-worker-3

profile-refresh-vt-102

```

Senior-нюанс: если thread dump нечитаем, ты сам усложнил incident response.

---

### 8. UncaughtExceptionHandler

Если `Runnable` в raw `Thread` бросит unchecked exception и никто не поймает, thread завершится abruptly, а обработку берёт `UncaughtExceptionHandler`.

```java

Thread thread = new Thread(() -> {

    throw new RuntimeException("boom");

}, "worker");



thread.setUncaughtExceptionHandler((t, e) -> {

    System.err.println("Thread failed: " + t.getName() + ", " + e);

});



thread.start();

```

Senior-нюанс: в `ExecutorService.submit(...)` exception не обязательно попадёт в uncaught handler, потому что он сохраняется внутри `Future`.

---

### 9. Runnable

`Runnable` — functional interface:

```java

@FunctionalInterface

public interface Runnable {

    void run();

}

```

Смысл:

- операция без результата;

- не декларирует checked exception;

- подходит для side-effect task;

- используется в `Thread`, `Executor.execute`, `CompletableFuture.runAsync`.

Пример:

```java

Runnable task = () -> sendMetric();

```

Senior-нюанс: если нужен результат или checked exception — `Callable`, а не костыль через shared mutable field.

---

### 10. Callable

`Callable<V>` — task с результатом:

```java

@FunctionalInterface

public interface Callable<V> {

    V call() throws Exception;

}

```

Отличия от `Runnable`:

- возвращает `V`;

- может бросить checked exception;

- обычно запускается через `ExecutorService.submit`;

- результат получается через `Future<V>`.

Пример:

```java

Callable<Integer> task = () -> loadUsers().size();

```

---

### 11. Future

`Future<V>` — handle на результат async computation.

Основные методы:

- `get()`;

- `get(timeout, unit)`;

- `cancel(boolean mayInterruptIfRunning)`;

- `isDone()`;

- `isCancelled()`;

- `state()` / `resultNow()` / `exceptionNow()` в новых Java.

Пример:

```java

ExecutorService executor = Executors.newSingleThreadExecutor();



Future<String> future = executor.submit(() -> "result");



String result = future.get();

```

Senior-нюанс: `Future` не является callback/composition API. Для цепочек лучше `CompletableFuture` или structured concurrency.

---

### 12. `Future.get`

`get()`:

- блокирует текущий thread до завершения;

- возвращает результат;

- если задача упала, бросает `ExecutionException`;

- если waiting thread interrupted — `InterruptedException`.

```java

try {

    String value = future.get();

} catch (InterruptedException e) {

    Thread.currentThread().interrupt();

} catch (ExecutionException e) {

    Throwable realCause = e.getCause();

}

```

Senior-нюанс: всегда unwrap cause, и не глотай interrupt.

---

### 13. `Future.get(timeout)`

```java

future.get(500, TimeUnit.MILLISECONDS);

```

Может бросить:

- `TimeoutException`;

- `InterruptedException`;

- `ExecutionException`;

- `CancellationException`.

Senior-нюанс: timeout на `get` не обязательно отменяет задачу. Он только ограничивает ожидание caller-а. Если нужно остановить task — нужна cancellation policy.

---

### 14. Cancellation

```java

future.cancel(true);

```

Смысл:

- если задача ещё не стартовала — она может не выполниться;

- если уже выполняется — implementation может interrupt-нуть thread;

- если задача игнорирует interrupt — она может продолжить работать;

- return value не всегда значит “задача точно остановилась прямо сейчас”.

Senior-формулировка: cancellation is cooperative.

---

### 15. Interruption

Interrupt — это сигнал, не убийство thread-а.

Задача должна:

- проверять `Thread.currentThread().isInterrupted()`;

- корректно реагировать на `InterruptedException`;

- восстанавливать interrupt flag, если не может обработать;

- освобождать ресурсы.

Правильно:

```java

try {

    queue.take();

} catch (InterruptedException e) {

    Thread.currentThread().interrupt();

    return;

}

```

Плохо:

```java

catch (InterruptedException ignored) {

}

```

---

### 16. `Thread.interrupted()` vs `isInterrupted()`

- `Thread.currentThread().isInterrupted()` проверяет flag и не очищает его.

- `Thread.interrupted()` проверяет flag текущего thread-а и очищает его.

Senior-ловушка: случайный вызов `Thread.interrupted()` может “съесть” interrupt signal.

---

### 17. `join`

`thread.join()` ждёт завершения thread-а.

```java

thread.start();

thread.join();

```

Happens-before:

- действия started thread-а happen-before успешный return из `join()` в другом thread-е.

Senior-нюанс: `join` — это не просто “подождать”. Это ещё и visibility edge.

---

### 18. `sleep`

`Thread.sleep(...)`:

- переводит текущий thread в TIMED_WAITING;

- не освобождает monitor lock;

- не создаёт happens-before;

- может бросить `InterruptedException`.

Антипаттерн: использовать sleep как synchronization.

---

### 19. `yield`

`Thread.yield()` — hint scheduler-у.

Не гарантирует:

- что другой thread выполнится;

- fairness;

- visibility;

- ordering.

В production-коде почти никогда не должен быть способом coordination.

---

### 20. ThreadLocal

`ThreadLocal<T>` хранит значение, привязанное к конкретному thread-у.

Используется для:

- request context;

- MDC;

- security context;

- transaction context;

- temporary per-thread state.

Риски:

- leak в thread pools;

- context не переносится между threads автоматически;

- virtual threads меняют economics, но не отменяют дисциплину;

- `InheritableThreadLocal` может неожиданно протащить context.

Senior-нюанс: ThreadLocal в thread pool нужно чистить.

---

### 21. `FutureTask`

`FutureTask<V>` реализует `RunnableFuture<V>`: одновременно `Runnable` и `Future`.

```java

Callable<String> callable = () -> "ok";

FutureTask<String> task = new FutureTask<>(callable);



new Thread(task).start();



String result = task.get();

```

Практический смысл: мост между task-as-runnable и result-as-future.

---

### 22. Raw Thread vs ExecutorService

Raw `new Thread(...)` обычно плох для backend production, если:

- задач много;

- нужен pooling;

- нужно ограничить concurrency;

- нужен graceful shutdown;

- нужны metrics;

- нужен naming/thread factory;

- нужна rejection/backpressure policy.

Raw Thread допустим:

- маленький demo/lab;

- один управляемый background thread;

- custom runtime component;

- очень специальный случай с ясным lifecycle.

---

### 23. Future vs CompletableFuture

`Future`:

- result handle;

- blocking get;

- cancel/check status;

- нет встроенной композиции/callback цепочек.

`CompletableFuture`:

- Future + CompletionStage;

- можно complete вручную;

- async graph;

- composition: `thenApply`, `thenCompose`, `thenCombine`;

- exception handling stages.

Senior-правило: `Future` — базовый handle; `CompletableFuture` — композиция async stages.

---

### 24. Memory consistency effects

Важные happens-before edges:

- действия до `Thread.start()` happen-before действия в started thread;

- действия thread-а happen-before успешный `join()`;

- действия task happen-before действия после соответствующего `Future.get()` в другом thread-е;

- действия до submission в `ExecutorService` happen-before действия внутри task, которые happen-before result retrieval через `Future.get()`.

Senior-нюанс: это visibility guarantees, но не бизнес-атомарность.

---

## Senior answer (30-60 секунд на собесе)

Собери ответ сам по этой структуре:

1. `Thread` — поток выполнения, `Runnable/Callable` — описание задачи, `Future` — handle результата.

2. `start()` запускает новый поток; `run()` — обычный вызов метода.

3. `Runnable` не возвращает результат и не бросает checked exception; `Callable` возвращает результат и может бросить exception.

4. `Future.get()` блокирует и заворачивает ошибку task в `ExecutionException`.

5. `cancel(true)` — cooperative cancellation через interrupt, не убийство.

6. Interrupt нужно обрабатывать корректно и восстанавливать flag.

7. В production обычно использовать `ExecutorService`/virtual threads, а не руками создавать threads.

8. Назови риски: lost exceptions, thread leaks, daemon misuse, sleep-as-sync, unbounded raw threads, ThreadLocal leaks.

---

## Production case

Сценарий для самостоятельного разбора:

> В сервисе импорта на каждый файл создавали `new Thread(() -> process(file)).start()`. При пике загрузки одновременно стартовали тысячи platform threads. Некоторые падали с exception, но система не замечала ошибку. При shutdown приложения часть потоков продолжала писать во временные файлы. Иногда Kubernetes убивал pod по timeout, и данные оставались в полусостоянии.

Разбери сам:

1. Почему raw `new Thread` на каждую задачу — плохой backend design?

2. Где потерялись exceptions?

3. Почему не было backpressure?

4. Почему graceful shutdown не работал?

5. Какие thread names были бы в dump?

6. Почему daemon thread не является правильным fix?

7. Как переписать на `ExecutorService`?

8. Где использовать `Callable` и `Future`?

9. Как обработать `ExecutionException`?

10. Как сделать cancellation-aware task?

11. Что изменится с virtual threads?

12. Какие метрики добавить?

Ожидаемый Senior-вывод: проблема не в том, что `Thread` плохой API, а в отсутствии lifecycle ownership, result observation, cancellation и concurrency limits.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **Thread ≠ task**

   `Thread` — executor context. `Runnable/Callable` — work unit. Смешивание ведёт к плохому дизайну.

2. **`run()` не запускает новый поток**

   Это обычный method call. Новый поток — только через `start()`.

3. **Cancellation cooperative**

   `Future.cancel(true)` не гарантирует немедленную остановку task. Task должна реагировать на interrupt.

4. **`InterruptedException` нельзя глотать**

   Либо обработай, либо восстанови flag через `Thread.currentThread().interrupt()`.

5. **`submit` скрывает exceptions в Future**

   Если не вызвать `get`, можно не узнать, что задача упала.

6. **Daemon thread — не shutdown strategy**

   Daemon может быть оборван без clean-up.

7. **ThreadLocal в pools даёт leaks**

   Worker thread переиспользуется, context может протечь между requests.

8. **Virtual threads — всё ещё threads**

   У них есть `Thread` API, interruption, join, stack traces, но они дешевле для blocking IO.

---

## Типичные ошибки и антипаттерны

### 1. Вызвать `run()` вместо `start()`

```java

Thread t = new Thread(() -> doWork());

t.run();

```

Почему плохо:

- нет нового thread-а;

- работа выполняется синхронно в текущем потоке;

- тест может проходить, а concurrency вообще не проверена.

---

### 2. Стартовать thread два раза

```java

Thread t = new Thread(() -> doWork());

t.start();

t.start(); // IllegalThreadStateException

```

Почему:

- thread lifecycle одноразовый;

- после termination thread нельзя restart-нуть;

- task нужно отправлять заново в executor/new thread.

---

### 3. Глотать interruption

```java

try {

    Thread.sleep(1000);

} catch (InterruptedException ignored) {

}

```

Почему плохо:

- cancellation signal потерян;

- shutdown тормозит;

- higher-level code думает, что task ещё можно останавливать, но flag очищен.

---

### 4. `sleep` как coordination

```java

worker.start();

Thread.sleep(1000);

assert result != null;

```

Почему плохо:

- timing не synchronization;

- тест flaky;

- нет happens-before;

- использовать `join`, latch, future, barrier.

---

### 5. `Future.get()` без timeout в request thread

```java

String value = future.get();

```

Почему опасно:

- request thread может зависнуть;

- нет latency bound;

- downstream hang превращается в thread starvation;

- нужен timeout/cancellation/fallback.

---

### 6. Не unwrap `ExecutionException`

```java

try {

    future.get();

} catch (ExecutionException e) {

    throw new RuntimeException("Task failed");

}

```

Почему плохо:

- потерян real cause;

- stack trace incident-а становится хуже;

- нужно логировать/пробрасывать `e.getCause()`.

---

### 7. Raw thread без name

```java

new Thread(task).start();

```

Почему плохо:

- thread dump нечитаем;

- непонятно, какой subsystem завис;

- использовать naming/thread factory.

---

### 8. ThreadLocal без cleanup

```java

static final ThreadLocal<String> TENANT = new ThreadLocal<>();



void handle(String tenant) {

    TENANT.set(tenant);

    doWork();

}

```

Почему плохо:

- в thread pool значение может протечь в следующий request;

- нужен `try/finally { remove(); }`;

- лучше scoped context/explicit context, если возможно.

---

### 9. Daemon для важной задачи

```java

Thread t = new Thread(() -> writeAuditEvents());

t.setDaemon(true);

t.start();

```

Почему плохо:

- JVM может завершиться, не дождавшись записи;

- audit/data loss;

- нужен lifecycle и graceful shutdown.

---

### 10. Создание тысячи platform threads

```java

for (Task task : tasks) {

    new Thread(task::run).start();

}

```

Почему плохо:

- memory stack/resource overhead;

- context switching;

- нет backpressure;

- нет queue/rejection/lifecycle/metrics;

- использовать executor/virtual threads с лимитами ресурсов.

---

## Практика руками

### Задача 1 — `start()` vs `run()`

Создай thread с выводом `Thread.currentThread().getName()`.

Вызови:

- `run()`;

- `start()`.

Результат:

- сравни thread names;

- объясни, где реально новый поток;

- связать с happens-before `start`.

---

### Задача 2 — thread lifecycle

Создай thread, который:

- ждёт на lock;

- sleep;

- завершает работу.

Снимай `getState()` и thread dump.

Результат:

- увидеть `NEW`, `RUNNABLE`, `BLOCKED`, `TIMED_WAITING`, `TERMINATED`;

- объяснить, почему `RUNNABLE` не всегда CPU-running.

---

### Задача 3 — Runnable vs Callable

Сделай одну задачу как `Runnable`, вторую как `Callable<Integer>`.

Запусти через `ExecutorService`.

Результат:

- где есть result;

- где checked exception;

- что возвращает `submit`.

---

### Задача 4 — Future exception

`Callable` бросает checked/unchecked exception.

Получить через `Future.get`.

Результат:

- поймать `ExecutionException`;

- достать `getCause`;

- объяснить, почему exception не появился сразу при `submit`.

---

### Задача 5 — cancellation-aware task

Сделай долгую задачу в loop.

Варианты:

1. игнорирует interrupt;

2. проверяет `isInterrupted`;

3. использует blocking call и обрабатывает `InterruptedException`.

Результат:

- вызвать `future.cancel(true)`;

- сравнить поведение;

- сформулировать cancellation policy.

---

### Задача 6 — `Thread.interrupted()` ловушка

Поставь interrupt flag текущему thread-у.

Вызови:

- `isInterrupted()`;

- `Thread.interrupted()`;

- снова `isInterrupted()`.

Результат:

- показать, что `Thread.interrupted()` очищает flag;

- объяснить production-риск.

---

### Задача 7 — join visibility

Thread пишет в обычное поле `result`.

Main thread:

- стартует worker;

- делает `join`;

- читает result.

Результат:

- построить HB-граф;

- заменить `join` на `sleep`;

- объяснить, почему sleep не гарантия.

---

### Задача 8 — daemon thread experiment

Создай daemon thread, который пишет 10 сообщений с sleep.

Main быстро завершить.

Результат:

- какие сообщения успели записаться;

- почему daemon нельзя использовать для важной работы;

- как сделать graceful shutdown.

---

### Задача 9 — ThreadLocal leak

Executor с одним worker thread.

Task 1 ставит ThreadLocal tenant и не очищает.

Task 2 читает ThreadLocal.

Результат:

- показать leak;

- исправить через `remove` в finally;

- связать с request context.

---

### Задача 10 — raw threads vs executor

Запусти 10_000 коротких blocking tasks через:

1. raw platform threads;

2. fixed thread pool;

3. virtual thread per task executor.

Результат:

- latency;

- thread count;

- resource usage;

- почему backend обычно не использует raw thread per task.

---

### Задача 11 — Future.get timeout

Сделай task, которая sleep 5 seconds.

Caller делает:

```java

future.get(500, TimeUnit.MILLISECONDS)

```

Результат:

- поймать `TimeoutException`;

- проверить, продолжает ли task работать;

- вызвать cancel;

- объяснить timeout vs cancellation.

---

### Задача 12 — FutureTask bridge

Создай `Callable<String>`, оберни в `FutureTask<String>`, запусти через raw `Thread`.

Результат:

- показать, что FutureTask = Runnable + Future;

- получить result через get;

- объяснить связь с ExecutorService internals.

---

## Interview questions

1. Что такое `Thread`?

2. Что такое `Runnable`?

3. Что такое `Callable`?

4. Что такое `Future`?

5. Чем `Thread` отличается от `Runnable`?

6. Чем `Runnable` отличается от `Callable`?

7. Чем `Callable` отличается от `Supplier`?

8. Чем `Future` отличается от `CompletableFuture`?

9. Что делает `Thread.start()`?

10. Что делает `Thread.run()`?

11. Почему нельзя вызвать `start()` два раза?

12. Что такое thread lifecycle states?

13. Что значит `RUNNABLE` в Java?

14. Что значит `BLOCKED`?

15. Что значит `WAITING`?

16. Что значит `TIMED_WAITING`?

17. Что значит `TERMINATED`?

18. Что такое platform thread?

19. Что такое virtual thread?

20. Когда virtual thread полезен?

21. Когда virtual thread не поможет?

22. Что такое daemon thread?

23. Почему daemon thread не годится для важной задачи?

24. Что такое thread name и почему он важен?

25. Что такое UncaughtExceptionHandler?

26. Почему exception в raw Thread и exception в submitted task ведут себя по-разному?

27. Как получить результат из `Callable`?

28. Что делает `Future.get()`?

29. Какие exceptions бросает `Future.get()`?

30. Что такое `ExecutionException`?

31. Почему нужно unwrap cause?

32. Что делает `Future.cancel(true)`?

33. Гарантирует ли cancel остановку задачи?

34. Что такое interruption?

35. Почему interruption cooperative?

36. Как правильно обрабатывать `InterruptedException`?

37. Чем `isInterrupted()` отличается от `Thread.interrupted()`?

38. Что делает `join()`?

39. Какие happens-before гарантии у `start` и `join`?

40. Почему `sleep` не synchronization?

41. Почему `yield` почти никогда не нужен?

42. Что такое ThreadLocal?

43. Почему ThreadLocal опасен в thread pools?

44. Что такое FutureTask?

45. Когда raw Thread оправдан?

46. Почему обычно лучше ExecutorService?

47. Как virtual threads меняют использование raw Thread?

48. Как правильно завершать background thread?

49. Как диагностировать зависший thread?

50. Как бы ты спроектировал cancellation-aware background worker?

---

## Follow-up вопросы с подвохом

1. Если вызвать `run()` у Thread, будет ли новый поток?

2. Если `Callable` бросил exception, где ты его увидишь?

3. Если `Future.get(timeout)` бросил TimeoutException, остановилась ли задача?

4. Если `cancel(true)` вернул true, значит ли это, что задача уже остановлена?

5. Если задача не проверяет interrupt, можно ли её корректно отменить?

6. Почему `InterruptedException` очищает interrupt flag?

7. Почему после catch часто нужно `Thread.currentThread().interrupt()`?

8. Если поток daemon, значит ли это, что он “лёгкий”?

9. Может ли daemon thread потерять данные при shutdown?

10. Почему `Thread.sleep` не освобождает synchronized lock?

11. Почему `sleep` не гарантирует visibility?

12. Почему thread priority не стоит использовать как production scheduling tool?

13. Почему raw `new Thread` в Spring-сервисе часто red flag?

14. Почему ThreadLocal может протечь между users?

15. Почему InheritableThreadLocal может быть опасен?

16. Если virtual thread daemon, как это влияет на shutdown?

17. Почему virtual thread не подходит для long CPU-bound task?

18. Почему Future не подходит для chaining async stages?

19. Почему Future.get внутри executor worker может привести к starvation?

20. Как отличить task cancellation от task failure?

---

## Шпаргалка на 30 секунд

- `Thread` = поток выполнения; `Runnable/Callable` = задача; `Future` = handle результата.

- `start()` запускает новый thread; `run()` — обычный method call.

- `Runnable`: no result, no checked exception.

- `Callable<V>`: result + checked exception.

- `Future.get()` блокирует и заворачивает ошибку в `ExecutionException`.

- `Future.get(timeout)` ограничивает ожидание, но не останавливает task.

- `cancel(true)` — cooperative cancellation через interrupt.

- Interrupt нельзя глотать; если не обработал — restore flag.

- `join()` ждёт thread termination и даёт happens-before visibility.

- `sleep/yield` не synchronization.

- Raw Thread в backend редко нужен; обычно ExecutorService/virtual threads.

- ThreadLocal в pools требует cleanup.

---

## Что почитать дальше

1. [Oracle Java 25 — `Thread`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.html)

   Thread lifecycle, platform/virtual threads, start/run/join/interrupt, daemon, builder API.

2. [Oracle Java 25 — `Runnable`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Runnable.html)

   Functional interface для операции без результата.

3. [Oracle Java 25 — `Callable`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/Callable.html)

   Task с результатом и checked exception.

4. [Oracle Java 25 — `Future`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/Future.html)

   Result/cancellation handle, `get`, timeout, cancel, memory consistency effects.

5. [Oracle Java 25 — `ExecutorService`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ExecutorService.html)

   Как `Runnable/Callable` запускаются через executor и как `Future` связан с lifecycle.

6. [[04_Concurrency/ExecutorService|ExecutorService]]

   Следующая тема после понимания Thread/Runnable/Callable/Future.

7. [[04_Concurrency/CompletableFuture|CompletableFuture]]

   Когда нужен не просто result handle, а graph of async stages.

8. [[04_Concurrency/happens-before|Happens-before]]

   Для start/join/Future.get memory visibility.

---

## Недостающие смежные темы

- [[04_Concurrency/ExecutorService|ExecutorService]]

- [[04_Concurrency/CompletableFuture|CompletableFuture]]

- Future and Cancellation

- Interruption

- ThreadLocal

- [[05_JVM_Performance_Debug/Thread Dump Analysis|Thread Dump Analysis]]

- [[04_Concurrency/Virtual Threads|Virtual Threads]]

- [[04_Concurrency/happens-before|Happens-before]]

- [[04_Concurrency/Deadlock, Livelock, Starvation|Deadlock Livelock Starvation]]

- ScheduledExecutorService

- Structured Concurrency

- MDC and Context Propagation

---

## Критерии закрытия темы

- [ ] Могу объяснить Thread/Runnable/Callable/Future за 60 секунд.

- [ ] Могу объяснить `start()` vs `run()`.

- [ ] Могу назвать lifecycle states.

- [ ] Могу объяснить platform vs virtual threads.

- [ ] Могу объяснить daemon vs non-daemon.

- [ ] Могу объяснить Runnable vs Callable.

- [ ] Могу объяснить Future.get и ExecutionException.

- [ ] Могу объяснить Future timeout vs cancellation.

- [ ] Могу объяснить cooperative interruption.

- [ ] Могу правильно обработать InterruptedException.

- [ ] Могу объяснить join happens-before.

- [ ] Могу объяснить ThreadLocal leak в pool.

- [ ] Могу выполнить hands-on задачи 1, 4, 5, 6, 7, 9, 11.

- [ ] Могу ответить на 35+ вопросов выше без подглядывания.

---

## Самооценка

| Критерий | 0 | 1 | 2 | 3 | 4 | 5 |

|---|---:|---:|---:|---:|---:|---:|

| Thread model | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Runnable/Callable | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Future/result handling | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Interruption/cancellation | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| ThreadLocal/lifecycle risks | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Production debugging | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Готов к Senior follow-up | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

---

## Связанные темы

- [[04_Concurrency/Concurrency Master Map|Concurrency Master Map]]

- [[04_Concurrency/ExecutorService|ExecutorService]]

- [[04_Concurrency/CompletableFuture|CompletableFuture]]

- Future and Cancellation

- Interruption

- ThreadLocal

- [[05_JVM_Performance_Debug/Thread Dump Analysis|Thread Dump Analysis]]

- [[04_Concurrency/Virtual Threads|Virtual Threads]]

- [[04_Concurrency/happens-before|Happens-before]]

- [[04_Concurrency/Deadlock, Livelock, Starvation|Deadlock Livelock Starvation]]

- ScheduledExecutorService

- Structured Concurrency

- MDC and Context Propagation
