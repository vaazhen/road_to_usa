---
type: skill
area: Concurrency
level: senior
status: weak
current_score: 1
target_score: 4
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - concurrency
related:
---

# Virtual Threads — тренажёр Senior-уровня

> Формат: **без готовых решений к вопросам**.

> Цель: понимать virtual threads не как “потоки стали бесконечные”, а как смену economics blocking concurrency: thread-per-request снова становится масштабируемым, но DB pools, downstream limits, locks, pinning, ThreadLocal, backpressure, cancellation и observability остаются.

---

## TL;DR

Virtual threads — lightweight `java.lang.Thread`, финализированные в Java 21. Они не привязаны 1:1 к OS thread на всю жизнь: JVM может mount/unmount virtual thread на carrier platform thread. Это позволяет писать простой blocking/thread-per-task код и держать очень много concurrent waiting tasks. Но virtual threads не ускоряют CPU-bound код, не отменяют DB/HTTP pool limits, не заменяют backpressure, не лечат deadlock-и и не должны pooling-иться.

---

## Mental model

Представь обычные platform threads как дорогие отдельные грузовики. Если у тебя 10 000 запросов, каждый грузовик стоит и ждёт у шлагбаума, пока downstream ответит. Грузовики занимают место, водителей и деньги.

Virtual threads — это дешёвые заявки на перевозку, которые занимают реальный грузовик только когда реально едут. Когда заявка ждёт на шлагбауме I/O, грузовик освобождается и берёт другую заявку. Для кода заявка всё ещё выглядит как нормальный `Thread`: есть stack, exceptions, debugger, `try/catch`, `Thread.currentThread()`.

Где метафора ломается: грузовиков всё равно ограниченное количество, складов/шлагбаумов/downstream-ов тоже. Если открыть миллион заявок к базе с pool size 20, ты не получишь миллион запросов к базе; ты получишь очередь ожидания, pressure, timeouts и возможно incident.

---

## Как это работает внутри

### 1. Virtual thread — это настоящий `Thread`

Virtual thread — это instance `java.lang.Thread`, но не platform thread.

Он поддерживает:

- `Thread.currentThread()`;

- stack traces;

- `interrupt`;

- `join`;

- `ThreadLocal`;

- debugging/profiling tools;

- обычный blocking-style код.

Пример:

```java

Thread.startVirtualThread(() -> {

    System.out.println(Thread.currentThread());

});

```

Senior-нюанс: это не coroutine API и не callback API. Для application-кода virtual thread выглядит как обычный thread.

---

### 2. Platform thread vs virtual thread

Platform thread:

- wrapper вокруг OS thread;

- дорогой;

- обычно pool-ится;

- long-lived;

- ограничен OS/JVM resources.

Virtual thread:

- managed by JDK runtime;

- lightweight;

- cheap to create;

- intended per task/request;

- не надо pooling;

- может unmount при blocking operations.

Сильная формулировка: platform threads pool-ят, потому что они дорогие; virtual threads не pool-ят, потому что они дешёвые.

---

### 3. Thread-per-request снова становится нормальным

До virtual threads high-throughput server часто выбирал:

- большой thread pool;

- async callbacks;

- `CompletableFuture`;

- reactive pipeline;

- event loop.

Причина: platform threads дорогие, blocking I/O держит OS thread.

Virtual threads позволяют снова писать:

```java

User user = userClient.load(id);

Tariff tariff = tariffClient.load(id);

return new UserView(user, tariff);

```

а не разрывать код на callback stages только ради экономии OS threads.

Senior-нюанс: reactive/event-loop не исчезает. Оно всё ещё может быть нужно для streaming, backpressure, ecosystem, extreme performance или existing architecture.

---

### 4. Mount / unmount / carrier

JVM scheduler назначает virtual thread на platform thread-carrier.

- Когда virtual thread исполняет Java-код на CPU, он mounted на carrier.

- Когда virtual thread блокируется на поддерживаемом JDK blocking I/O, он обычно unmount-ится.

- Carrier освобождается и может выполнять другой virtual thread.

- Когда I/O готово, virtual thread снова scheduled и mounted.

Senior-нюанс: application code не должен знать identity carrier-а. `Thread.currentThread()` возвращает virtual thread, не carrier.

---

### 5. Scheduler

Virtual threads scheduled by JDK scheduler, а carrier platform threads scheduled by OS.

В JDK virtual thread scheduler основан на work-stealing `ForkJoinPool`, отдельном от `ForkJoinPool.commonPool`.

Практический смысл:

- virtual threads не используют common pool как `CompletableFuture.supplyAsync`;

- blocking virtual thread не должен занимать carrier надолго, если operation unmount-friendly;

- CPU-bound virtual threads всё равно конкурируют за cores.

---

### 6. Virtual threads are not faster threads

Virtual thread не делает CPU execution быстрее.

Если task:

```java

sortHugeArray();

```

то 100 000 virtual threads не помогут. CPU cores ограничены.

Virtual threads помогают, когда:

- concurrent tasks много;

- tasks большую часть времени ждут;

- blocking I/O занимает latency;

- code можно писать sequential style.

Не помогают, когда:

- workload CPU-bound;

- bottleneck DB pool/downstream;

- lock contention;

- memory pressure;

- rate limit;

- bad algorithm.

---

### 7. Do not pool virtual threads

Антипаттерн:

```java

// Нельзя делать "pool virtual threads на 100 штук"

```

Virtual threads дешёвые. Для каждого task создавай новый virtual thread.

Если нужно ограничить concurrency — ограничивай **ресурс**, а не virtual threads:

- `Semaphore`;

- rate limiter;

- DB connection pool;

- HTTP client pool;

- bulkhead;

- queue capacity;

- structured concurrency scope;

- application-level admission control.

---

### 8. `Executors.newVirtualThreadPerTaskExecutor`

Основной API:

```java

import java.util.concurrent.Executors;



class Example {

    void run() throws Exception {

        try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {

            var future = executor.submit(() -> {

                Thread.sleep(1000);

                return "ok";

            });



            System.out.println(future.get());

        }

    }

}

```

Senior-нюанс: executor `close()` ждёт завершения submitted tasks. Это удобно для scoped usage, но в сервисе нужен lifecycle ownership.

---

### 9. Thread.Builder

Можно создавать virtual threads через builder:

```java

Thread.Builder builder = Thread.ofVirtual().name("request-vt-", 0);



Thread thread = builder.start(() -> {

    // task

});

```

Полезно для:

- naming;

- custom thread creation;

- labs/tools;

- когда executor не нужен.

Production backend чаще использует framework/executor/structured concurrency.

---

### 10. Pinning

Pinning — ситуация, когда virtual thread не может unmount from carrier while blocked.

Исторически важные причины:

- blocking внутри `synchronized` block/method;

- native/foreign calls;

- некоторые filesystem/OS operations;

- problematic libraries.

Java 24 через JEP 491 улучшила synchronized case: virtual threads no longer pin carrier при blocking inside synchronized. Но pinning как broader topic не исчезло полностью.

Senior-нюанс: pinning и lock contention — разные проблемы. Даже если pinning исправлен, если 10 000 virtual threads ждут один lock, throughput всё равно плохой.

---

### 11. `synchronized` после Java 24

До Java 24 кандидату часто говорили: “избегай synchronized с virtual threads, будет pinning”.

После Java 24 правильнее:

- synchronized больше не должен pin-ить carrier в этом сценарии;

- `synchronized` всё ещё может создавать contention;

- long critical sections всё ещё плохи;

- external call under lock всё ещё плохо;

- virtual threads не отменяют deadlock.

Senior-ответ должен учитывать версию Java.

---

### 12. ThreadLocal

Virtual threads поддерживают `ThreadLocal`.

Это помогает совместимости старого кода, но создаёт риски:

- virtual threads очень много;

- thread-local value на каждый virtual thread может дать memory pressure;

- старый pattern “resource per pooled thread” ломается;

- MDC/security/tenant context нужно чистить/передавать;

- expensive resources нельзя хранить в ThreadLocal per virtual thread.

Пример опасного мышления:

```java

static final ThreadLocal<Connection> CONNECTION = new ThreadLocal<>();

```

В pool platform threads это было “одна connection на worker”. В virtual-thread-per-task это может стать “connection per request/task”, что плохо.

---

### 13. Scoped Values

Scoped Values — modern alternative для immutable request-scoped context, особенно в мире virtual threads/structured concurrency.

Senior-level:

- не надо говорить “ThreadLocal умер”;

- надо понимать, что ThreadLocal-heavy code требует ревизии;

- scoped values дают controlled lexical/dynamic scope для context;

- это отдельная тема и зависит от Java version/status.

---

### 14. Interruption and cancellation

Virtual threads поддерживают interruption.

Но:

- interrupt всё ещё cooperative;

- blocking JDK operations должны реагировать лучше;

- external clients/drivers имеют собственные semantics;

- cancellation request не обязательно остановит remote operation мгновенно.

Senior-нюанс: virtual threads упрощают cancellation reasoning по сравнению с callback chains, но не отменяют timeouts/circuit breakers.

---

### 15. DB pool bottleneck

Классический incident:

```java

try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {

    for (int i = 0; i < 10_000; i++) {

        executor.submit(() -> repository.load(...));

    }

}

```

Если DB pool = 20, то только 20 queries одновременно, остальные ждут.

Проблемы:

- много waiting virtual threads;

- latency растёт;

- timeout storm;

- DB saturation;

- retries усиливают incident.

Senior-решение:

- pool size + semaphore/bulkhead;

- timeout;

- bounded queue/admission control;

- batching;

- backpressure;

- measure waiting time for DB connection.

---

### 16. HTTP downstream bottleneck

Virtual threads делают легко написать:

```java

var response = httpClient.send(request, BodyHandlers.ofString());

```

Это нормально для blocking style, но нужно:

- connection pool;

- per-route limits;

- request timeout;

- retry budget;

- circuit breaker;

- rate limiter;

- cancellation;

- bulkhead.

Virtual threads не дают downstream бесконечную способность.

---

### 17. Virtual threads vs CompletableFuture

`CompletableFuture` лучше, когда:

- API future-based;

- нужно сложное async composition;

- racing/combine/chains already natural;

- не хочется блокировать even virtual threads;

- existing code built around CompletionStage.

Virtual threads лучше, когда:

- код blocking-style;

- логика request-scoped;

- нужно сохранить readable stack/try-catch;

- нужна простая concurrent decomposition;

- callback chain ухудшает поддержку.

Senior-формулировка: virtual threads — не замена всем async API, а возможность не использовать async style только ради масштабируемости I/O.

---

### 18. Virtual threads vs Reactive

Reactive/event-loop хорошо для:

- streaming;

- backpressure-first pipelines;

- non-blocking ecosystem;

- high-performance network frameworks;

- existing reactive architecture.

Virtual threads хорошо для:

- synchronous-looking request logic;

- blocking clients;

- easier debugging;

- migration from thread-per-request;

- simpler onboarding.

Senior-нюанс: “Reactive больше не нужен” — слишком слабый ответ. Правильный ответ — выбирать модель по workload, ecosystem и team maturity.

---

### 19. Observability

Virtual threads должны быть observable:

- debugger;

- stack traces;

- JFR;

- new thread dump via `jcmd Thread.dump_to_file`;

- grouping/JSON dump;

- structured concurrency can improve relationships.

Но обычный flat thread dump на миллионы virtual threads бесполезен.

Команда:

```bash

jcmd <pid> Thread.dump_to_file -format=json threads.json

```

Senior-нюанс: OS tools не увидят virtual threads как OS threads. На уровне OS ты увидишь carrier/platform threads, а не миллион virtual threads.

---

### 20. Virtual threads and locks

Virtual threads не отменяют:

- deadlock;

- livelock;

- starvation;

- lock contention;

- priority inversion-like effects;

- bad lock ordering;

- external calls under lock.

Если 100 000 virtual threads ждут один lock, ты просто получил дешёвое ожидание, но не throughput.

---

### 21. Virtual threads and memory

Virtual threads дешевле platform threads, но не бесплатны.

Ресурсы:

- stack chunks;

- Thread object;

- ThreadLocal data;

- captured lambdas;

- request context;

- queued tasks;

- heap objects на каждый request.

Senior-нюанс: миллион virtual threads с тяжёлым context может съесть memory.

---

### 22. Virtual threads and CPU-bound tasks

Плохо:

```java

for (int i = 0; i < 1_000_000; i++) {

    Thread.startVirtualThread(() -> cpuHeavyTask());

}

```

Почему плохо:

- CPU cores ограничены;

- scheduler overhead;

- memory pressure;

- no throughput improvement;

- лучше bounded CPU executor / parallel stream / fork-join / batching.

---

### 23. Migration strategy

Для миграции platform thread pool → virtual threads:

1. Найти blocking I/O workloads.

2. Проверить framework support.

3. Убрать pool-as-limiter pattern.

4. Добавить semaphores/bulkheads для limited resources.

5. Проверить ThreadLocal usage.

6. Проверить synchronized/native pinning для вашей Java version.

7. Добавить timeouts/cancellation.

8. Добавить metrics: DB wait, downstream latency, virtual thread count, heap.

9. Load test.

10. Rollback plan.

---

## Senior answer (30-60 секунд на собесе)

Собери ответ сам по этой структуре:

1. Что такое virtual thread.

2. Чем отличается от platform thread.

3. Объясни mount/unmount/carrier.

4. Скажи, что virtual threads финализированы в Java 21.

5. Объясни, почему их не pool-ят.

6. Назови, где помогают: high concurrency blocking I/O / thread-per-request.

7. Назови, где не помогают: CPU-bound, DB/downstream limits, lock contention, bad algorithms.

8. Объясни resource limiting: semaphore/bulkhead вместо fixed virtual thread pool.

9. Объясни риски: ThreadLocal, pinning/version, memory, cancellation, observability.

10. Свяжи с production: migration checklist, metrics, load testing.

---

## Production case

Сценарий для самостоятельного разбора:

> Команда мигрировала endpoint с `fixedThreadPool(200)` на `newVirtualThreadPerTaskExecutor()`. Endpoint делает 4 HTTP вызова и 2 DB запроса. На stage throughput вырос. В production p99 стал хуже, DB pool начал показывать pending wait, downstream начал отвечать 429, heap вырос, а MDC иногда терялся в логах.

Разбери сам:

1. Почему stage мог показать improvement?

2. Почему production стал хуже?

3. Как virtual threads увеличили concurrency pressure?

4. Почему DB pool стал bottleneck?

5. Почему downstream получил 429?

6. Как ограничить concurrency без pooling virtual threads?

7. Как поставить bulkhead на каждый downstream?

8. Что проверить по HTTP client connection pool?

9. Что проверить по ThreadLocal/MDC?

10. Что проверить по memory per request?

11. Какие JFR/thread dump данные снять?

12. Как сделать rollback plan?

13. Какие metrics добавить перед повторным rollout?

Ожидаемый Senior-вывод: virtual threads сняли лимит platform threads, но вскрыли реальные лимиты системы.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **Virtual thread — это Thread, но не OS thread per lifetime**

   Он mounted/unmounted на carrier platform thread.

2. **Virtual threads не pool-ят**

   Если нужно ограничить доступ к ресурсу — используй semaphore/bulkhead/rate limit, а не “pool of virtual threads”.

3. **Virtual threads не ускоряют CPU-bound work**

   Они повышают concurrency для waiting/blocking tasks, не скорость вычислений.

4. **DB pool остаётся DB pool**

   10 000 virtual threads не делают 10 000 DB connections.

5. **ThreadLocal надо ревизовать**

   Код, рассчитанный на “один ThreadLocal resource на pooled worker”, может сломаться по memory/resource usage.

6. **Pinning зависит от версии и операции**

   Java 24 улучшила synchronized pinning case, но native/foreign/problematic blocking всё ещё требует внимания.

7. **Observability меняется**

   OS tools видят carriers, JDK tools видят virtual threads. Нужны JFR/new thread dumps.

8. **Virtual threads не заменяют structured concurrency**

   Structured concurrency даёт lifecycle/cancellation/error propagation для группы связанных tasks.

---

## Типичные ошибки и антипаттерны

### 1. Pool virtual threads

```java

// Плохая идея как общий принцип:

// "Сделаем пул из 100 virtual threads"

```

Почему плохо:

- virtual threads дешёвые;

- pooling не нужен для экономии;

- для ограничения ресурса нужен limiter на ресурс;

- fixed pool ломает идею thread-per-task.

---

### 2. Безлимитный fan-out к DB

```java

try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {

    ids.forEach(id -> executor.submit(() -> repository.load(id)));

}

```

Почему плохо:

- DB pool ограничен;

- tasks ждут connection;

- pending grows;

- timeouts/retries;

- нужен batching/semaphore/backpressure.

---

### 3. CPU-bound work в миллионе virtual threads

```java

IntStream.range(0, 1_000_000).forEach(i ->

    Thread.startVirtualThread(() -> calculatePrime(i))

);

```

Почему плохо:

- CPU cores ограничены;

- overhead огромный;

- throughput не растёт;

- нужен bounded CPU executor.

---

### 4. ThreadLocal resource per virtual thread

```java

static final ThreadLocal<ExpensiveClient> CLIENT = ThreadLocal.withInitial(ExpensiveClient::new);

```

Почему плохо:

- virtual threads много;

- создашь слишком много expensive resources;

- old pooled-thread pattern не переносится напрямую.

---

### 5. External call under lock

```java

synchronized (lock) {

    httpClient.send(request, BodyHandlers.ofString());

}

```

Почему плохо:

- lock contention;

- possible pinning depending on version/operation;

- external latency держит critical section;

- virtual threads не лечат плохой lock design.

---

### 6. Нет timeouts

```java

httpClient.send(request, BodyHandlers.ofString());

```

Почему плохо:

- virtual thread может дешево ждать, но business request висит;

- resource retained;

- caller latency unbounded;

- нужна timeout/cancellation/fallback policy.

---

### 7. Миграция без observability

```text

"Просто заменили executor и деплойнули"

```

Почему плохо:

- не видно DB wait;

- не видно downstream saturation;

- не видно virtual thread count;

- не видно pinning/blocked events;

- rollback слепой.

---

### 8. Думать, что virtual threads отменяют reactive

Почему плохо:

- streaming/backpressure может быть лучше в reactive;

- ecosystem может быть reactive;

- event loop frameworks still valid;

- выбор зависит от workload/team/system constraints.

---

### 9. Блокировать carrier через проблемный native call

```java

nativeLibrary.callBlockingOperation();

```

Почему риск:

- virtual thread может pin carrier;

- OS-level blocking может не unmount;

- нужно тестировать и профилировать.

---

### 10. Игнорировать cancellation

```java

Thread.startVirtualThread(() -> {

    while (true) {

        work();

    }

});

```

Почему плохо:

- shutdown не работает;

- interrupt ignored;

- virtual thread cheap, but runaway tasks still bad.

---

## Практика руками

### Задача 1 — platform vs virtual sleep

Запусти 10_000 задач, каждая делает `Thread.sleep(1000)`:

1. fixed thread pool 200;

2. cached thread pool;

3. virtual thread per task executor.

Результат:

- время;

- количество platform threads;

- heap;

- thread dump;

- вывод: где virtual threads помогают.

---

### Задача 2 — CPU-bound comparison

Запусти много CPU-heavy задач:

1. fixed CPU pool = cores;

2. virtual thread per task.

Результат:

- throughput;

- CPU usage;

- latency;

- объяснить, почему virtual threads не быстрее.

---

### Задача 3 — DB pool simulation

Смоделируй DB pool через `Semaphore(20)`.

Запусти 10_000 virtual threads, каждая:

- acquire semaphore;

- sleep 100 ms;

- release.

Результат:

- total time;

- wait time for semaphore;

- вывод: resource limit survives virtual threads.

---

### Задача 4 — не pool virtual threads

Сравни:

1. virtual thread per task;

2. fixed pool из platform threads;

3. artificial fixed pool limiter.

Результат:

- объясни, почему ограничивать надо ресурс;

- перепиши через semaphore.

---

### Задача 5 — ThreadLocal memory

Создай много virtual threads, каждый кладёт в ThreadLocal большой object.

Результат:

- memory growth;

- cleanup через remove;

- вывод про ThreadLocal-heavy code.

---

### Задача 6 — MDC/context propagation

Сделай ThreadLocal/MDC-like context.

Запусти request virtual thread, внутри создай child virtual threads.

Результат:

- что унаследовалось/нет;

- как передавать context явно;

- почему scoped values лучше как идея.

---

### Задача 7 — synchronized contention

Создай 10_000 virtual threads, все заходят в один короткий synchronized block.

Потом сделай long synchronized block с sleep.

Результат:

- latency;

- thread dump/JFR;

- объяснить contention vs pinning.

---

### Задача 8 — cancellation/interruption

Создай virtual thread, который:

- sleep;

- blocking queue take;

- loop с проверкой interrupt.

Вызови interrupt/cancel future.

Результат:

- какие операции реагируют;

- как правильно завершать task;

- почему cooperative cancellation остаётся.

---

### Задача 9 — HTTP fan-out lab

Смоделируй 1000 HTTP calls через sleep.

Варианты:

1. unlimited virtual threads;

2. semaphore per downstream;

3. timeout + fallback.

Результат:

- latency p95/p99;

- rejection/fallback count;

- какой вариант production-safe.

---

### Задача 10 — jcmd virtual thread dump

Запусти приложение с тысячами virtual threads.

Сними:

```bash

jcmd <pid> Thread.dump_to_file -format=json threads.json

```

Результат:

- найти группы virtual threads;

- увидеть blocked/waiting operations;

- сравнить с обычным `jstack`.

---

### Задача 11 — migration mini-ADR

Напиши ADR:

- почему мигрируем на virtual threads;

- какие endpoints;

- какие ресурсы ограничиваем;

- какие ThreadLocal проверяем;

- какие метрики добавляем;

- rollback plan.

Результат:

- готовый production migration note.

---

### Задача 12 — CompletableFuture vs virtual threads

Реализуй fan-out к 3 downstream:

1. через `CompletableFuture`;

2. через virtual threads + `Future.get`;

3. через structured concurrency conceptually.

Результат:

- читаемость;

- error handling;

- cancellation;

- observability;

- какой вариант выберешь.

---

## Interview questions

1. Что такое virtual thread?

2. В какой Java virtual threads стали final?

3. Чем virtual thread отличается от platform thread?

4. Virtual thread — это `Thread` или отдельный тип?

5. Что такое carrier thread?

6. Что такое mount/unmount?

7. Кто планирует virtual threads?

8. Используют ли virtual threads `ForkJoinPool.commonPool`?

9. Почему virtual threads дешёвые?

10. Почему virtual threads не надо pool-ить?

11. Чем ограничивать concurrency, если не pool-ом?

12. Когда virtual threads помогают?

13. Когда virtual threads не помогают?

14. Почему virtual threads не ускоряют CPU-bound code?

15. Почему DB pool остаётся bottleneck?

16. Как virtual threads связаны с Little's Law?

17. Что такое thread-per-request style?

18. Как virtual threads отличаются от reactive style?

19. Когда reactive всё ещё лучше?

20. Когда CompletableFuture всё ещё нужен?

21. Как создать virtual thread через API?

22. Что делает `newVirtualThreadPerTaskExecutor`?

23. Почему `close()` executor-а важен?

24. Что такое pinning?

25. Какие причины pinning были важны до Java 24?

26. Что изменил JEP 491?

27. Почему pinning ≠ lock contention?

28. Поддерживают ли virtual threads ThreadLocal?

29. Почему ThreadLocal может стать проблемой?

30. Что такое Scoped Values и зачем они рядом с Loom?

31. Как cancellation работает с virtual threads?

32. Как interrupt работает с virtual threads?

33. Как диагностировать virtual threads?

34. Почему OS tools не покажут миллион virtual threads?

35. Как снять virtual thread dump?

36. Что смотреть в JFR?

37. Почему virtual threads не отменяют deadlock?

38. Почему virtual threads не отменяют backpressure?

39. Как мигрировать ExecutorService на virtual threads?

40. Какие метрики нужны перед миграцией?

41. Как virtual threads влияют на Spring/Tomcat?

42. Что проверить в JDBC driver?

43. Что проверить в HTTP client?

44. Что проверить в logging/MDC?

45. Какой самый частый production incident при migration?

46. Почему virtual threads хороши для blocking IO?

47. Почему virtual threads плохи для бесконечных CPU loops?

48. Что значит “virtual threads are not faster threads”?

49. Почему pooling virtual threads — smell?

50. Как объяснить virtual threads бизнесу через throughput/latency?

---

## Follow-up вопросы с подвохом

1. Если virtual threads дешёвые, можно ли создавать их бесконечно?

2. Если virtual threads много, значит ли это, что CPU parallelism тоже больше?

3. Если virtual thread ждёт DB connection, carrier свободен?

4. Если все virtual threads ждут один lock, поможет ли Loom?

5. Если synchronized больше не pin-ит в Java 24, можно ли держать lock вокруг HTTP call?

6. Если `ThreadLocal` работает, значит ли это, что старый код всегда безопасен?

7. Почему “resource per thread” ломается с virtual threads?

8. Почему fixed pool из virtual threads — неправильная идея?

9. Почему semaphore лучше fixed virtual pool для DB limit?

10. Если `Future.cancel(true)` вызван у virtual thread task, остановится ли remote call?

11. Почему virtual threads лучше дебажить, чем callback chains?

12. Почему reactive может быть лучше для streaming/backpressure?

13. Почему virtual threads не заменяют connection pooling?

14. Почему OS thread count не равен virtual thread count?

15. Почему million virtual threads может всё равно дать OOM?

16. Почему `Thread.sleep` в virtual thread обычно не блокирует carrier?

17. Почему native blocking call может быть опасен?

18. Почему pinning event без latency impact может быть не проблемой?

19. Почему migration может ухудшить p99 при росте throughput?

20. Как доказать, что virtual threads реально помогли?

---

## Шпаргалка на 30 секунд

- Virtual thread = lightweight `java.lang.Thread`, final в Java 21.

- Platform thread привязан к OS thread; virtual thread mounted/unmounted на carrier.

- Помогают для high-concurrency blocking I/O/thread-per-request.

- Не ускоряют CPU-bound code.

- Не pool-ить virtual threads; ограничивать resources через semaphore/bulkhead/rate limiter.

- DB/HTTP pools, rate limits, locks, memory и backpressure остаются.

- ThreadLocal поддерживается, но старый “resource per pooled thread” pattern опасен.

- Pinning и contention — разные проблемы; Java 24 улучшила synchronized pinning case.

- Observability: JFR, debugger, virtual thread dumps через `jcmd Thread.dump_to_file`.

- Virtual threads упрощают код, но не заменяют архитектурную дисциплину.

---

## Что почитать дальше

1. [JEP 444 — Virtual Threads](https://openjdk.org/jeps/444)

   Главный документ: goals/non-goals, thread-per-request, scheduler, do not pool, observability.

2. [Oracle Java 25 — `Thread`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.html)

   Актуальный API `Thread`: platform/virtual threads, builders, start/join/interrupt.

3. [JEP 491 — Synchronize Virtual Threads without Pinning](https://openjdk.org/jeps/491)

   Важно для Java 24+: что изменилось вокруг `synchronized` и pinning.

4. [Oracle Java 25 — `Executors`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/Executors.html)

   `newVirtualThreadPerTaskExecutor` и factory methods.

5. [JEP 453 / Structured Concurrency](https://openjdk.org/jeps/453)

   Смежная идея: lifecycle/cancellation/error propagation для связанных tasks.

6. [JEP 446 / Scoped Values](https://openjdk.org/jeps/446)

   Контекстные значения как альтернатива ThreadLocal-heavy подходу.

7. [[04_Concurrency/ExecutorService|ExecutorService]]

   Перед migration надо понимать executor lifecycle, shutdown, rejection и metrics.

8. [[04_Concurrency/CompletableFuture|CompletableFuture]]

   Для сравнения async graph vs virtual-thread blocking style.

---

## Недостающие смежные темы

- Structured Concurrency

- Scoped Values

- [[04_Concurrency/ExecutorService|ExecutorService]]

- [[04_Concurrency/Thread, Runnable, Callable, Future|Thread Runnable Callable Future]]

- [[04_Concurrency/CompletableFuture|CompletableFuture]]

- ThreadLocal

- MDC and Context Propagation

- Pinning

- JFR Virtual Threads

- Bulkhead and Backpressure

- DB Connection Pooling

- HTTP Client Pooling

- Kubernetes Graceful Shutdown

- Reactive vs Virtual Threads

---

## Критерии закрытия темы

- [ ] Могу объяснить virtual threads за 60 секунд.

- [ ] Могу объяснить platform vs virtual thread.

- [ ] Могу объяснить carrier/mount/unmount.

- [ ] Могу объяснить, почему virtual threads не pool-ят.

- [ ] Могу объяснить, где virtual threads помогают.

- [ ] Могу объяснить, где virtual threads не помогают.

- [ ] Могу объяснить DB/downstream bottleneck.

- [ ] Могу объяснить pinning и Java 24 improvement.

- [ ] Могу объяснить ThreadLocal risks.

- [ ] Могу объяснить cancellation/interruption.

- [ ] Могу снять virtual thread dump.

- [ ] Могу составить migration checklist.

- [ ] Могу выполнить hands-on задачи 1, 2, 3, 5, 8, 10, 11.

- [ ] Могу ответить на 40+ вопросов выше без подглядывания.

---

## Самооценка

| Критерий | 0 | 1 | 2 | 3 | 4 | 5 |

|---|---:|---:|---:|---:|---:|---:|

| Core model | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Scheduler/carrier/pinning | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Resource limits/backpressure | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Migration strategy | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Observability/debugging | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Production risk analysis | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Готов к Senior follow-up | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

---

## Связанные темы

- [[04_Concurrency/Concurrency Master Map|Concurrency Master Map]]

- [[04_Concurrency/Thread, Runnable, Callable, Future|Thread Runnable Callable Future]]

- [[04_Concurrency/ExecutorService|ExecutorService]]

- [[04_Concurrency/CompletableFuture|CompletableFuture]]

- Structured Concurrency

- Scoped Values

- ThreadLocal

- MDC and Context Propagation

- Pinning

- JFR Virtual Threads

- Bulkhead and Backpressure

- DB Connection Pooling

- HTTP Client Pooling

- Reactive vs Virtual Threads
