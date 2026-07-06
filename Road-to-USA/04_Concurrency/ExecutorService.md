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

# ExecutorService — тренажёр Senior-уровня

> Формат: **без готовых решений к вопросам**.

> Цель: понимать `ExecutorService` не как “удобный способ запустить Runnable”, а как production-boundary для управления concurrency: threads, queues, lifecycle, rejection, cancellation, shutdown, saturation, metrics, starvation и backpressure.

---

## TL;DR

`ExecutorService` отделяет submission задач от их выполнения и даёт lifecycle: `submit`, `Future`, `shutdown`, `shutdownNow`, `awaitTermination`, `invokeAll`, `invokeAny`. На Senior-уровне главное — не фабрики `Executors`, а понимание `ThreadPoolExecutor`: core/max threads, queue, keepAlive, rejection policy, shutdown protocol, bounded vs unbounded queue, pool starvation и observability.

---

## Mental model

Представь кухню ресторана.

- Посетители = входящие requests/tasks.

- Повара = worker threads.

- Полка заказов = work queue.

- Менеджер кухни = executor.

- Правило “берём/отклоняем заказ” = rejection policy.

- Закрытие ресторана = shutdown protocol.

Если поваров мало, очередь растёт. Если очередь бесконечная, ресторан “не отказывает”, но кухня умирает от памяти и latency. Если поваров слишком много, они мешают друг другу, забивают плиту, расходуют ресурсы и давят downstream. Если при закрытии ресторана не остановить поваров корректно — останутся фоновые потоки, приложение не завершится или потеряет задачи.

Где метафора ломается: в Java “заказ” может сам отправить новый заказ в ту же кухню и ждать его результата. Тогда все повара могут встать в ожидании задач, которые некому выполнять. Это thread pool starvation.

---

## Как это работает внутри

### 1. `Executor` vs `ExecutorService`

`Executor` — минимальный контракт:

```java

void execute(Runnable command);

```

`ExecutorService` добавляет:

- lifecycle management;

- `submit(...)`;

- `Future`;

- `invokeAll`;

- `invokeAny`;

- `shutdown`;

- `shutdownNow`;

- `awaitTermination`;

- `isShutdown`;

- `isTerminated`;

- `close`.

Senior-нюанс: если тебе нужно управлять остановкой, ждать завершения и получать результат — нужен `ExecutorService`, а не просто `Executor`.

---

### 2. `execute` vs `submit`

`execute(Runnable)`:

- не возвращает `Future`;

- exception из task обычно уходит в `UncaughtExceptionHandler` worker thread-а;

- caller не может получить result/cancel через Future.

`submit(...)`:

- возвращает `Future`;

- exception сохраняется внутри Future и всплывает при `future.get()` как `ExecutionException`;

- если Future никто не читает, exception можно “потерять”.

Senior-нюанс: `submit` удобно скрывает exception. Это опасно для background jobs: задача упала, но в логах пусто, если нет observation.

---

### 3. `Runnable` vs `Callable`

`Runnable`:

```java

void run()

```

- не возвращает значение;

- не декларирует checked exception.

`Callable<T>`:

```java

T call() throws Exception

```

- возвращает значение;

- может бросать checked exception;

- используется с `Future<T>`.

---

### 4. `Future`

`Future<T>` — handle результата задачи:

- `get()` ждёт результат;

- `get(timeout, unit)` ждёт ограниченно;

- `cancel(mayInterruptIfRunning)` пытается отменить;

- `isDone`;

- `isCancelled`.

Senior-нюанс: `cancel(true)` обычно работает через interruption. Если задача игнорирует interrupt, она может продолжить выполняться.

---

### 5. Lifecycle: shutdown protocol

Правильное завершение:

1. `shutdown()` — не принимать новые задачи, но завершить уже отправленные.

2. `awaitTermination(...)` — подождать.

3. Если не завершилось — `shutdownNow()`.

4. Preserve interrupt status, если текущий поток был interrupted.

Антипаттерн: создать executor и никогда не закрыть.

---

### 6. `ThreadPoolExecutor`

Главная production-реализация.

Ключевые параметры:

```java

new ThreadPoolExecutor(

    corePoolSize,

    maximumPoolSize,

    keepAliveTime,

    unit,

    workQueue,

    threadFactory,

    rejectedExecutionHandler

);

```

Что это значит:

- `corePoolSize` — базовое количество threads;

- `maximumPoolSize` — максимум threads;

- `keepAliveTime` — сколько idle extra threads живут;

- `workQueue` — куда складывать задачи;

- `ThreadFactory` — как создавать/naming/daemon/handler threads;

- `RejectedExecutionHandler` — что делать при saturation/shutdown.

Senior-мысль: очередь важнее, чем кажется. Она определяет, будет ли pool расти, отказывать или копить latency.

---

### 7. Как ThreadPoolExecutor принимает задачу

Упрощённая логика:

1. Если workers меньше `corePoolSize` — создать новый worker.

2. Иначе попробовать положить задачу в queue.

3. Если queue не приняла и workers меньше `maximumPoolSize` — создать extra worker.

4. Если нельзя ни queue, ни worker — reject.

Ключевой Senior-нюанс: если queue unbounded, `maximumPoolSize` почти не играет роли после достижения core size — задачи будут копиться в очереди, а не создавать новые threads до max.

---

### 8. Work queues

Частые очереди:

- `LinkedBlockingQueue` — может быть unbounded, если не задан capacity;

- `ArrayBlockingQueue` — bounded;

- `SynchronousQueue` — без хранения, handoff producer → worker;

- `PriorityBlockingQueue` — priority, но требует аккуратного comparator и может быть unbounded;

- `DelayQueue` — delayed tasks.

Production-правило: unbounded queue = скрытый memory/latency risk.

---

### 9. `Executors` factories — удобны, но опасны

Популярные фабрики:

- `newFixedThreadPool(n)`;

- `newCachedThreadPool()`;

- `newSingleThreadExecutor()`;

- `newScheduledThreadPool(n)`;

- `newWorkStealingPool()`;

- `newVirtualThreadPerTaskExecutor()`.

Senior-нюанс:

- `newFixedThreadPool` обычно использует unbounded queue;

- `newCachedThreadPool` может создавать очень много threads;

- `newSingleThreadExecutor` может стать bottleneck;

- `newScheduledThreadPool` требует обработки exception в periodic tasks;

- фабрики скрывают важные параметры.

В production часто лучше явно создать `ThreadPoolExecutor` с bounded queue, named threads и rejection policy.

---

### 10. Rejection policies

Когда executor насыщен или shutdown, задача может быть rejected.

Стандартные policies:

- `AbortPolicy` — бросает `RejectedExecutionException`;

- `CallerRunsPolicy` — task выполняется в caller thread;

- `DiscardPolicy` — тихо выбрасывает task;

- `DiscardOldestPolicy` — выбрасывает старую задачу из queue и пробует снова.

Senior-нюанс: rejection — это не ошибка “пула”, а backpressure signal. Его нужно проектировать явно.

---

### 11. `CallerRunsPolicy`

`CallerRunsPolicy` может быть полезен как простой backpressure: caller сам выполняет задачу и замедляется.

Но риски:

- request thread может начать выполнять тяжёлую задачу;

- latency caller-а растёт;

- если caller держит lock/transaction/context — можно получить новые проблемы;

- нельзя ставить без понимания call path.

---

### 12. ThreadFactory

Нужен, чтобы:

- дать понятные имена threads;

- настроить daemon/non-daemon;

- задать `UncaughtExceptionHandler`;

- задать priority, если очень нужно;

- легче читать thread dump.

Пример идеи имени:

```text

payment-worker-1

payment-worker-2

```

Не:

```text

pool-13-thread-42

```

Senior-правило: неназванные production threads — боль в incident.

---

### 13. Pool sizing

Нет магической формулы для всех.

Грубая логика:

- CPU-bound: около количества cores, иногда cores ± небольшая поправка;

- IO-bound: больше threads, но ограничено downstream/pools/timeouts;

- blocking tasks: думать про virtual threads или отдельный bounded executor;

- mixed workload: не класть всё в один pool.

Senior-нюанс: размер пула должен зависеть не только от CPU, но и от queue, DB pool, HTTP pool, rate limits, SLA, latency, workload mix.

---

### 14. Thread pool starvation

Пример:

- fixed pool 10 threads;

- каждая task отправляет nested task в тот же pool;

- parent task ждёт `future.get()`;

- все 10 workers ждут;

- nested tasks стоят в queue;

- progress = 0.

Это не обязательно monitor deadlock. JVM deadlock detector может ничего не найти.

---

### 15. Blocking inside pool

Плохие блокировки внутри worker tasks:

- `Future.get()` на задачу из того же executor;

- `CompletableFuture.join()` в common pool;

- long DB/HTTP call в CPU pool;

- synchronized lock under long operation;

- bounded queue `.put()` внутри worker, завязанная на task из того же pool.

Senior-правило: executor должен иметь clear ownership: какие задачи он выполняет и какие blocking operations разрешены.

---

### 16. ScheduledExecutorService

Используется для:

- delayed tasks;

- periodic tasks;

- timeouts;

- housekeeping jobs.

Важные методы:

- `schedule`;

- `scheduleAtFixedRate`;

- `scheduleWithFixedDelay`.

Разница:

- `scheduleAtFixedRate` стремится запускать по расписанию относительно начального времени;

- `scheduleWithFixedDelay` ждёт delay после завершения предыдущего запуска.

Senior-ловушка: exception в periodic task может остановить дальнейшие выполнения этой periodic task, если не обработать его внутри.

---

### 17. `invokeAll` / `invokeAny`

`invokeAll`:

- запускает collection tasks;

- ждёт все;

- возвращает `List<Future<T>>`;

- timeout-вариант отменяет unfinished tasks.

`invokeAny`:

- возвращает результат одной успешно завершённой task;

- остальные unfinished tasks отменяются;

- полезно для race/replicas, но требует cancellation-aware tasks.

---

### 18. Memory consistency

Есть важное happens-before:

- действия до submission task happen-before действия внутри task;

- действия task happen-before получение результата через `Future.get()`.

Senior-нюанс: это не значит, что любые shared mutable fields между задачами стали безопасными. Это только relation submission → execution → result retrieval.

---

### 19. Observability executor-а

Для production нужны метрики:

- pool size;

- active count;

- core/max size;

- queue size;

- queue remaining capacity;

- completed task count;

- submitted task count;

- rejection count;

- task duration;

- queue waiting time;

- saturation;

- shutdown state;

- thread names in dumps.

Без этого executor — чёрный ящик.

---

### 20. ExecutorService vs Virtual Threads

Java 21+ добавляет:

```java

Executors.newVirtualThreadPerTaskExecutor()

```

Virtual threads полезны для blocking-style IO, но не отменяют:

- DB pool limits;

- HTTP pool limits;

- rate limits;

- memory;

- backpressure;

- cancellation/timeouts;

- structured lifecycle.

Senior-ответ: virtual threads уменьшают цену platform threads, но executor ownership и resource limits остаются.

---

## Senior answer (30-60 секунд на собесе)

Собери ответ сам по этой структуре:

1. Что такое `ExecutorService`.

2. Чем он отличается от `Executor`.

3. Чем `execute` отличается от `submit`.

4. Что такое `Future`.

5. Как правильно завершать executor.

6. Назови ключевые параметры `ThreadPoolExecutor`.

7. Объясни роль queue и почему unbounded queue опасна.

8. Назови rejection policies и backpressure смысл.

9. Объясни thread pool starvation.

10. Скажи, когда использовать custom `ThreadPoolExecutor`, scheduled executor, virtual-thread executor.

---

## Production case

Сценарий для самостоятельного разбора:

> В сервисе импорта использовали `Executors.newFixedThreadPool(20)`. На каждый входной файл создавались тысячи задач. Очередь была unbounded, rejection никогда не происходил. Когда downstream начал тормозить, очередь выросла до сотен тысяч tasks, heap начал расти, GC усилился, latency всех импортов выросла, pod несколько раз падал по OOM. Команда сначала увеличила pool до 100, но стало хуже: downstream начал rate-limit-ить ещё сильнее.

Разбери сам:

1. Почему `newFixedThreadPool` скрыл проблему?

2. Почему unbounded queue опасна?

3. Почему увеличение threads ухудшило ситуацию?

4. Какие метрики показали бы saturation раньше?

5. Какой bounded executor спроектировать?

6. Какой rejection policy выбрать?

7. Где должен появиться backpressure?

8. Как ограничить downstream concurrency?

9. Какие timeouts/circuit breaker нужны?

10. Какой graceful shutdown нужен?

11. Какой load test воспроизведёт проблему?

12. Какие code review rules добавить?

Ожидаемый Senior-вывод: root cause — отсутствие bounded concurrency/backpressure, а не “мало потоков”.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **ExecutorService — это lifecycle и resource boundary**

   Не просто “запустить async”. Нужно владеть shutdown, queue, rejection, metrics.

2. **`submit` может скрыть exception**

   Исключение лежит в `Future` и всплывёт только при `get`, если не наблюдать task.

3. **Queue определяет поведение pool-а**

   Unbounded queue может сделать `maximumPoolSize` почти бесполезным и копить memory/latency.

4. **Rejection — это backpressure, а не просто ошибка**

   Его надо проектировать: reject, caller-runs, shed load, return 429/503, retry later.

5. **Thread pool starvation не всегда виден как deadlock**

   Все workers могут ждать tasks из той же queue.

6. **ThreadFactory — часть observability**

   Без нормальных thread names thread dump сложнее анализировать.

7. **Scheduled periodic tasks могут тихо остановиться после exception**

   Periodic job обязан ловить/log-ировать ошибки внутри run.

8. **Virtual threads не отменяют resource limits**

   Они меняют стоимость threads, но не отменяют DB/downstream/backpressure.

---

## Типичные ошибки и антипаттерны

### 1. `newFixedThreadPool` для unbounded workload

```java

import java.util.concurrent.ExecutorService;

import java.util.concurrent.Executors;



class Example {

    private final ExecutorService pool = Executors.newFixedThreadPool(20);



    void submitAll(java.util.List<Runnable> tasks) {

        tasks.forEach(pool::submit);

    }

}

```

Почему опасно:

- очередь фактически unbounded;

- memory растёт;

- latency копится;

- rejection не срабатывает как early signal.

---

### 2. Executor не закрывается

```java

void runJob() {

    ExecutorService pool = Executors.newFixedThreadPool(4);

    pool.submit(() -> doWork());

}

```

Почему плохо:

- threads остаются жить;

- app может не завершиться;

- resource leak;

- в tests может давать hanging JVM.

---

### 3. `submit` и потерянный exception

```java

pool.submit(() -> {

    throw new RuntimeException("boom");

});

```

Почему опасно:

- если Future не прочитать, exception может остаться незамеченным;

- job считается отправленной, но бизнес-операция умерла.

---

### 4. Nested submit в тот же pool + get

```java

Future<String> parent = pool.submit(() -> {

    Future<String> child = pool.submit(() -> "child");

    return child.get();

});

```

Почему опасно:

- parent занимает worker;

- child ждёт worker;

- при заполненном pool возможна starvation.

---

### 5. `shutdownNow` как обычный graceful shutdown

```java

pool.shutdownNow();

```

Почему плохо:

- waiting tasks не стартуют;

- running tasks только interrupt-ятся best-effort;

- если tasks не interrupt-aware, они могут не завершиться;

- можно потерять работу.

---

### 6. Blocking IO в CPU pool

```java

ExecutorService cpuPool = Executors.newFixedThreadPool(Runtime.getRuntime().availableProcessors());



cpuPool.submit(() -> blockingHttpCall());

```

Почему плохо:

- CPU pool забивается ожиданием IO;

- CPU-bound задачи голодают;

- нужен отдельный IO executor или virtual threads.

---

### 7. `DiscardPolicy` без метрик

```java

new ThreadPoolExecutor.AbortPolicy(); // хотя бы явно падает

// vs DiscardPolicy — тихо выбрасывает

```

Почему `DiscardPolicy` опасна:

- задачи теряются без сигнала;

- business data loss;

- без метрик incident почти невидим.

---

### 8. Periodic task без try/catch

```java

scheduler.scheduleAtFixedRate(() -> {

    doJob(); // exception может остановить future executions

}, 0, 1, TimeUnit.MINUTES);

```

Почему плохо:

- один unchecked exception может прекратить периодические запуски;

- job “пропал” без явной business alert.

---

### 9. Неназванные threads

```text

pool-7-thread-13

```

Почему плохо:

- thread dump нечитаем;

- непонятно, какой subsystem держит поток;

- сложнее incident response.

---

## Практика руками

### Задача 1 — execute vs submit exception

Сделай две задачи, обе бросают `RuntimeException`:

1. через `execute`;

2. через `submit`.

Результат:

- где видно exception;

- что происходит с `Future.get`;

- почему background job может тихо умереть.

---

### Задача 2 — shutdown protocol

Сделай executor с несколькими задачами, часть из которых спит.

Реализуй:

- `shutdown`;

- `awaitTermination`;

- `shutdownNow`;

- preserve interrupt status.

Результат:

- какие задачи завершились;

- какие были interrupted;

- что вернул `shutdownNow`.

---

### Задача 3 — unbounded queue OOM/latency simulation

Создай `newFixedThreadPool(2)` и отправь много задач, каждая спит 10 секунд.

Результат:

- queue size через cast к `ThreadPoolExecutor`;

- memory/latency;

- почему rejection не случился.

---

### Задача 4 — bounded ThreadPoolExecutor

Сделай executor:

- core = 4;

- max = 8;

- queue capacity = 100;

- custom ThreadFactory;

- rejection counter;

- `AbortPolicy` или custom policy.

Результат:

- что происходит при перегрузе;

- как выглядит thread dump;

- какие метрики выводить.

---

### Задача 5 — CallerRunsPolicy backpressure

Сравни:

- `AbortPolicy`;

- `CallerRunsPolicy`.

Результат:

- как меняется latency caller-а;

- когда caller-runs полезен;

- когда опасен.

---

### Задача 6 — thread pool starvation

Fixed pool на 2 threads.

Запусти 2 parent tasks, каждая submit-ит child task в тот же pool и ждёт `get`.

Результат:

- воспроизвести зависание;

- thread dump;

- queue size;

- объяснить, почему JVM deadlock detector может ничего не найти.

---

### Задача 7 — named ThreadFactory

Сделай ThreadFactory:

- `payment-worker-%d`;

- non-daemon;

- `UncaughtExceptionHandler`;

- счетчик созданных threads.

Результат:

- thread names;

- stack traces;

- как это помогает incident response.

---

### Задача 8 — ScheduledExecutorService

Сделай две periodic задачи:

1. `scheduleAtFixedRate`;

2. `scheduleWithFixedDelay`.

Внутри иногда бросай exception.

Результат:

- что происходит после exception;

- разница fixed rate vs fixed delay;

- как правильно оборачивать job.

---

### Задача 9 — invokeAll / invokeAny

Сделай 5 `Callable`.

- часть успешные;

- часть падают;

- часть спят.

Проверь:

- `invokeAll`;

- `invokeAll` с timeout;

- `invokeAny`.

Результат:

- какие futures cancelled;

- где exceptions;

- когда это полезно.

---

### Задача 10 — executor metrics

Создай wrapper/monitoring print для `ThreadPoolExecutor`:

- `getPoolSize`;

- `getActiveCount`;

- `getQueue().size`;

- `getCompletedTaskCount`;

- `getTaskCount`;

- rejection count.

Результат:

- вывод под нагрузкой;

- saturation detection rule;

- какие alerts поставить.

---

### Задача 11 — virtual-thread executor

Сравни 10_000 blocking sleep tasks:

1. fixed thread pool;

2. cached thread pool;

3. virtual thread per task executor.

Результат:

- latency;

- thread count;

- resource limit discussion;

- почему DB pool всё равно ограничивает throughput.

---

### Задача 12 — graceful app shutdown

Сделай service class, который владеет executor-ом.

Реализуй:

- start;

- submit;

- stop gracefully;

- stop timeout;

- reject after shutdown;

- metrics final dump.

Результат:

- production-like lifecycle;

- тесты shutdown behavior.

---

## Interview questions

1. Что такое `ExecutorService`?

2. Чем `ExecutorService` отличается от `Executor`?

3. Чем `execute` отличается от `submit`?

4. Что такое `Future`?

5. Что делает `Future.get()`?

6. Что делает `Future.cancel(true)`?

7. Почему task должна уважать interruption?

8. Что делает `shutdown()`?

9. Что делает `shutdownNow()`?

10. Что делает `awaitTermination()`?

11. Почему executor нужно закрывать?

12. Что такое `ThreadPoolExecutor`?

13. Что такое `corePoolSize`?

14. Что такое `maximumPoolSize`?

15. Что такое `keepAliveTime`?

16. Как work queue влияет на рост pool-а?

17. Почему unbounded queue опасна?

18. Почему `newFixedThreadPool` может быть production-ловушкой?

19. Почему `newCachedThreadPool` может быть опасен?

20. Когда `newSingleThreadExecutor` уместен?

21. Что такое `RejectedExecutionHandler`?

22. Какие есть rejection policies?

23. Чем `AbortPolicy` отличается от `CallerRunsPolicy`?

24. Почему `DiscardPolicy` опасна?

25. Что такое backpressure в контексте executor-а?

26. Что такое ThreadFactory?

27. Почему thread naming важен?

28. Что такое thread pool starvation?

29. Как nested `submit().get()` может заблокировать pool?

30. Почему CPU-bound и IO-bound tasks лучше разделять?

31. Как выбрать размер pool-а?

32. Какие metrics нужны для executor-а?

33. Чем `invokeAll` отличается от `invokeAny`?

34. Что делает timeout version `invokeAll`?

35. Что делает `ScheduledExecutorService`?

36. Чем `scheduleAtFixedRate` отличается от `scheduleWithFixedDelay`?

37. Что будет, если periodic task бросит exception?

38. Как Java 21 virtual threads влияют на executor design?

39. Когда virtual-thread executor лучше fixed thread pool?

40. Когда virtual threads не помогут?

41. Как graceful shutdown связан с Kubernetes SIGTERM?

42. Как executor saturation проявляется в latency?

43. Как диагностировать executor через thread dump?

44. Как диагностировать executor через metrics?

45. Почему увеличение pool size может ухудшить production incident?

---

## Follow-up вопросы с подвохом

1. Если `submit` не напечатал exception в лог, значит ли это, что task не упала?

2. Если `maximumPoolSize = 100`, значит ли это, что pool реально вырастет до 100?

3. Почему при unbounded queue `maximumPoolSize` часто бесполезен?

4. Если очередь неограниченная, это лучше, потому что нет rejection?

5. Почему rejection — полезный сигнал?

6. Может ли `CallerRunsPolicy` ухудшить latency основного request?

7. Почему `shutdownNow` не гарантирует остановку task?

8. Почему `Thread.interrupt` не убивает поток?

9. Если executor daemon threads, можно ли не делать shutdown?

10. Почему `newCachedThreadPool` может создать слишком много threads?

11. Почему `newSingleThreadExecutor` может скрыть bottleneck?

12. Почему scheduled job может перестать запускаться без явного scheduler shutdown?

13. Почему `Future.get()` внутри worker task опасен?

14. Почему virtual threads не отменяют queue/backpressure?

15. Почему один общий executor на всё приложение — плохая идея?

16. Почему отдельный executor на каждый request — плохая идея?

17. Почему thread priority почти никогда не решение?

18. Почему pool metrics без queue waiting time неполные?

19. Почему task duration и queue waiting time нужно различать?

20. Как понять, что executor стал bottleneck, а не downstream?

---

## Шпаргалка на 30 секунд

- `ExecutorService` = task submission + lifecycle + `Future`.

- `execute` не возвращает `Future`; `submit` сохраняет exception в `Future`.

- Всегда закрывай executor: `shutdown` → `awaitTermination` → `shutdownNow` fallback.

- `ThreadPoolExecutor`: core, max, keepAlive, queue, threadFactory, rejection.

- Unbounded queue = hidden memory/latency risk.

- `newFixedThreadPool` часто опасен из-за unbounded queue.

- Rejection = backpressure signal.

- Thread names и metrics обязательны для production.

- Starvation: worker ждёт task из того же pool.

- Scheduled periodic task должна ловить exceptions.

- Virtual threads дешевле platform threads, но не отменяют DB/downstream limits.

---

## Что почитать дальше

1. [Oracle Java 25 — `ExecutorService`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ExecutorService.html)

   Lifecycle, `submit`, `invokeAll`, `invokeAny`, `shutdown`, `shutdownNow`, `awaitTermination`, memory consistency effects.

2. [Oracle Java 25 — `ThreadPoolExecutor`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html)

   Core/max pool size, queues, rejected tasks, hooks, tuning and monitoring.

3. [Oracle Java 25 — `Executors`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/Executors.html)

   Factory methods. Читать критически: фабрики удобны, но скрывают важные параметры.

4. [Oracle Java 25 — `ScheduledExecutorService`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ScheduledExecutorService.html)

   Delayed and periodic task execution: fixed-rate vs fixed-delay.

5. [Oracle Java 25 — `Future`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/Future.html)

   Result/cancellation model, `get`, `cancel`, completion state.

6. `Java Concurrency in Practice`, Brian Goetz — главы про task execution, cancellation, shutdown, thread pools.

   Читать для design мышления, не только для API.

---

## Недостающие смежные темы

- [[04_Concurrency/CompletableFuture|CompletableFuture]] — async graph поверх executor-ов и common pool pitfalls.

- ThreadPoolExecutor Internals — queues, workers, ctl, runWorker.

- RejectedExecutionHandler — backpressure strategies.

- ScheduledExecutorService — periodic tasks, drift, exception handling.

- Future and Cancellation — cancellation, interruption, timeouts.

- [[05_JVM_Performance_Debug/Thread Dump Analysis|Thread Dump Analysis]] — reading executor starvation.

- [[04_Concurrency/Deadlock, Livelock, Starvation|Deadlock Livelock Starvation]] — nested submit, pool starvation.

- [[04_Concurrency/Virtual Threads|Virtual Threads]] — Java 21+ alternative for blocking IO workloads.

- Bulkhead and Backpressure — executor as resource boundary.

- Kubernetes Graceful Shutdown — SIGTERM, shutdown hooks, task draining.

---

## Критерии закрытия темы

- [ ] Могу объяснить `ExecutorService` за 60 секунд.

- [ ] Могу отличить `execute` и `submit`.

- [ ] Могу объяснить, как exception теряется через `submit`.

- [ ] Могу объяснить `Future.get/cancel`.

- [ ] Могу написать корректный shutdown protocol.

- [ ] Могу объяснить `ThreadPoolExecutor` parameters.

- [ ] Могу объяснить, почему unbounded queue опасна.

- [ ] Могу объяснить rejection/backpressure.

- [ ] Могу сделать custom bounded executor.

- [ ] Могу воспроизвести thread pool starvation.

- [ ] Могу объяснить scheduled fixed-rate vs fixed-delay.

- [ ] Могу назвать executor metrics.

- [ ] Могу объяснить virtual-thread executor trade-offs.

- [ ] Могу выполнить hands-on задачи 1, 2, 4, 6, 8, 10.

- [ ] Могу ответить на 35+ вопросов выше без подглядывания.

---

## Самооценка

| Критерий | 0 | 1 | 2 | 3 | 4 | 5 |

|---|---:|---:|---:|---:|---:|---:|

| Core API | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Lifecycle/shutdown | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| ThreadPoolExecutor model | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Queues/rejection/backpressure | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Starvation/debugging | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Production observability | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Готов к Senior follow-up | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

---

## Связанные темы

- [[04_Concurrency/Concurrency Master Map|Concurrency Master Map]]

- [[04_Concurrency/CompletableFuture|CompletableFuture]]

- ThreadPoolExecutor Internals

- RejectedExecutionHandler

- ScheduledExecutorService

- Future and Cancellation

- [[05_JVM_Performance_Debug/Thread Dump Analysis|Thread Dump Analysis]]

- [[04_Concurrency/Deadlock, Livelock, Starvation|Deadlock Livelock Starvation]]

- [[04_Concurrency/Virtual Threads|Virtual Threads]]

- Bulkhead and Backpressure

- Kubernetes Graceful Shutdown
