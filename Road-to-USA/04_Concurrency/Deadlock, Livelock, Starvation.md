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

---

# Deadlock / Livelock / Starvation — тренажёр Senior-уровня

> Формат: **без готовых решений к вопросам**.

> Цель: научиться не просто отличать deadlock/livelock/starvation по определениям, а уметь воспроизвести, диагностировать через thread dump/JFR/metrics, найти root cause и предложить prevention strategy для production.

---

## TL;DR

`Deadlock` — потоки навсегда ждут ресурсы друг друга. `Livelock` — потоки не заблокированы, активно работают, но не продвигаются. `Starvation` — поток или задача долго не получает CPU/lock/thread/connection/resource, потому что другие постоянно обходят его по приоритету, unfair lock-у, очереди или неправильной архитектуре executor-а.

Senior должен видеть не только “взаимную блокировку”, а весь класс liveness problems: где система не падает, CPU может быть низким или высоким, но business progress отсутствует.

---

## Mental model

Представь перекрёсток с узкими полосами.

`Deadlock`: две машины въехали лоб в лоб на однополосный мост. Первая не может ехать, пока вторая не сдаст назад. Вторая не может ехать, пока первая не сдаст назад. Обе стоят.

`Livelock`: две вежливые машины одновременно уступают друг другу: обе отъехали вправо, потом обе влево, потом снова вправо. Движение есть, но никто не проезжает.

`Starvation`: одна машина на второстепенной дороге ждёт выезда, но поток на главной бесконечный. Правила вроде бы работают, аварии нет, но конкретная машина никогда не получает шанс.

Где метафора ломается: в Java “машинами” могут быть не только thread-и и monitor locks. Это могут быть DB connections, HTTP connection pool, executor workers, rate-limit permits, queue capacity, ForkJoin tasks, cache locks, distributed locks, transactions и даже CPU time.

---

## Как это работает внутри

### 1. Liveness vs safety

Concurrency-проблемы делятся грубо на:

- **safety** — программа делает неправильное действие: race condition, lost update, stale read;

- **liveness** — программа перестаёт продвигаться: deadlock, livelock, starvation.

Deadlock/livelock/starvation — это liveness failures. Данные могут быть “корректными”, но система не выполняет работу.

---

### 2. Deadlock

Deadlock возникает, когда набор потоков циклически ждёт ресурсы, удерживаемые друг другом.

Классический пример:

```java

public class DeadlockDemo {

    private final Object lockA = new Object();

    private final Object lockB = new Object();



    public void first() {

        synchronized (lockA) {

            sleep();

            synchronized (lockB) {

                System.out.println("first");

            }

        }

    }



    public void second() {

        synchronized (lockB) {

            sleep();

            synchronized (lockA) {

                System.out.println("second");

            }

        }

    }



    private static void sleep() {

        try {

            Thread.sleep(100);

        } catch (InterruptedException e) {

            Thread.currentThread().interrupt();

        }

    }



    public static void main(String[] args) {

        DeadlockDemo demo = new DeadlockDemo();



        new Thread(demo::first, "t-first").start();

        new Thread(demo::second, "t-second").start();

    }

}

```

Суть: разный порядок захвата locks.

---

### 3. Coffman conditions

Deadlock возможен, если одновременно выполняются 4 условия:

1. **Mutual exclusion** — ресурсом может владеть только один поток.

2. **Hold and wait** — поток удерживает один ресурс и ждёт другой.

3. **No preemption** — ресурс нельзя принудительно отобрать.

4. **Circular wait** — есть цикл ожиданий.

Prevention strategy обычно ломает одно из условий:

- lock ordering ломает circular wait;

- tryLock timeout ломает no preemption/wait forever;

- acquire all upfront уменьшает hold-and-wait;

- lock-free/message-passing убирает mutual exclusion в части дизайна.

---

### 4. Lock ordering

Самая практичная профилактика deadlock-а: единый порядок захвата locks.

Плохо:

```java

// thread 1

lock(user);

lock(account);



// thread 2

lock(account);

lock(user);

```

Лучше:

```java

// всегда lock по stable ordering, например id

lock(lowerId);

lock(higherId);

```

Senior-нюанс: порядок должен быть стабильным, глобально согласованным и задокументированным. Если в одном месте порядок нарушили — deadlock может вернуться.

---

### 5. `tryLock` и timeout

`ReentrantLock` позволяет не ждать вечно:

```java

import java.util.concurrent.TimeUnit;

import java.util.concurrent.locks.ReentrantLock;



class TransferService {

    private final ReentrantLock lockA = new ReentrantLock();

    private final ReentrantLock lockB = new ReentrantLock();



    boolean tryWork() throws InterruptedException {

        if (!lockA.tryLock(100, TimeUnit.MILLISECONDS)) {

            return false;

        }



        try {

            if (!lockB.tryLock(100, TimeUnit.MILLISECONDS)) {

                return false;

            }



            try {

                return true;

            } finally {

                lockB.unlock();

            }

        } finally {

            lockA.unlock();

        }

    }

}

```

Senior-нюанс: `tryLock` снижает риск вечного ожидания, но добавляет новую обязанность — правильно проектировать retry/backoff/failure path. Иначе можно получить livelock.

---

### 6. Livelock

Livelock — потоки активны, CPU может быть высоким, logs идут, retries происходят, но useful progress нет.

Пример:

- два worker-а пытаются быть “вежливыми”;

- оба видят conflict;

- оба откатываются;

- оба немедленно retry;

- conflict повторяется бесконечно.

Типичные источники:

- агрессивный retry без jitter/backoff;

- optimistic locking retry loop;

- distributed lock retry loop;

- compare-and-set loop under extreme contention;

- “уступающие” state machines;

- collision в scheduler-е.

Senior-нюанс: livelock часто выглядит как “сервис живой, CPU есть, ошибок мало, но бизнес-операции не завершаются”.

---

### 7. Starvation

Starvation — один поток/задача долго не получает ресурс.

Источники:

- unfair lock;

- thread priority misuse;

- single-thread executor с long-running tasks;

- fixed thread pool, где все workers забиты blocking tasks;

- ForkJoinPool/commonPool с blocking operations;

- connection pool exhaustion;

- queue без fairness;

- infinite high-priority stream of tasks;

- lock convoy;

- synchronized hot section.

Senior-нюанс: starvation может быть без deadlock. Система двигается, но часть задач постоянно проигрывает.

---

### 8. ThreadPool starvation

Классический backend-case:

```java

ExecutorService pool = Executors.newFixedThreadPool(10);

```

Каждая задача в pool отправляет подзадачу в тот же pool и ждёт `Future.get()`.

Если все 10 worker-ов ждут подзадачи, а подзадачам нужны свободные worker-ы, система зависает.

Симптом:

- deadlock detector может ничего не найти;

- thread dump покажет workers в `WAITING` на `FutureTask.get`;

- queue растёт;

- active threads = max;

- completed tasks не растут.

Это не monitor deadlock, но liveness failure.

---

### 9. DB / HTTP pool starvation

Starvation может быть не в Java locks:

- все request threads ждут DB connection;

- DB connections заняты slow queries;

- HTTP client pool исчерпан;

- downstream не отвечает;

- retry усиливает нагрузку;

- circuit breaker не настроен.

Thread dump покажет WAITING/TIMED_WAITING, но root cause может быть connection pool или downstream latency.

Senior-уровень: смотреть не только thread dump, но и метрики pools, latency, queues, saturation.

---

### 10. Deadlock detection через ThreadMXBean

JVM умеет искать monitor/ownable synchronizer deadlocks:

```java

import java.lang.management.ManagementFactory;

import java.lang.management.ThreadMXBean;



class DeadlockDetector {

    static long[] find() {

        ThreadMXBean bean = ManagementFactory.getThreadMXBean();

        return bean.findDeadlockedThreads();

    }

}

```

Важно:

- `findMonitorDeadlockedThreads()` — monitor deadlocks;

- `findDeadlockedThreads()` — monitor + ownable synchronizers, если поддерживается;

- не все liveness problems будут найдены;

- starvation/livelock detector так просто не поймает.

---

### 11. Thread dump диагностика

Команды:

```bash

jcmd <pid> Thread.print

```

или:

```bash

jstack <pid>

```

Что искать:

- `BLOCKED` threads;

- “waiting to lock”;

- “locked”;

- “Found one Java-level deadlock”;

- cycles между thread-ами;

- много threads waiting на один lock;

- workers waiting на `Future.get/join`;

- pool saturation;

- stack traces около locks/DB/HTTP/queue.

Senior-нюанс: один thread dump полезен, но серия thread dumps с интервалом 5–10 секунд лучше показывает отсутствие progress.

---

### 12. JFR / metrics / logs

Для liveness-проблем нужны:

- thread states over time;

- lock contention events;

- executor metrics;

- queue size;

- active/max threads;

- DB pool active/idle/pending;

- HTTP pool metrics;

- request latency p95/p99;

- retry rate;

- timeout rate;

- business throughput.

Deadlock — можно поймать thread dump-ом.

Starvation/livelock — часто требуют временной картины и метрик.

---

### 13. Fairness

`ReentrantLock` может быть fair:

```java

new ReentrantLock(true);

```

Fair lock снижает starvation risk, но может уменьшить throughput.

Senior-нюанс: fairness — trade-off. Не включай “чтобы было честно” без измерений. Иногда unfair lock быстрее и приемлем, иногда fairness нужна для SLA/predictability.

---

### 14. Prevention strategies

Основные стратегии:

- immutable objects;

- lock ordering;

- минимизация lock scope;

- не вызывать external code под lock;

- не делать blocking IO под lock;

- `tryLock` + timeout + backoff;

- bounded queues/executors;

- bulkhead;

- circuit breaker;

- rate limiting;

- structured concurrency;

- message passing/actors/queues;

- lock-free/concurrent collections;

- мониторинг saturation.

---

## Senior answer (30-60 секунд на собесе)

Собери ответ сам по этой структуре:

1. Дай определения deadlock/livelock/starvation.

2. Объясни, что это liveness-проблемы, а не обязательно data-race.

3. Для deadlock назови Coffman conditions.

4. Для livelock объясни “активность без progress”.

5. Для starvation объясни “ресурс систематически не достаётся”.

6. Назови диагностику: thread dump, ThreadMXBean, JFR, executor/pool metrics.

7. Назови prevention: lock ordering, short critical sections, tryLock timeout, no external calls under lock, bounded executors, backoff/jitter, fair locks по необходимости.

8. Назови production-ловушки: thread pool starvation, DB/HTTP pool starvation, commonPool blocking, retry storm.

---

## Production case

Сценарий для самостоятельного разбора:

> После релиза endpoint перевода денег начал иногда зависать. В коде перевод между счетами делал `synchronized` на двух account objects. При переводе A→B lock-и брались в порядке A потом B, а при переводе B→A — B потом A. На нагрузке часть request threads зависала навсегда. Через 10 минут thread pool был заполнен, новые запросы начали получать timeout.

Разбери сам:

1. Какие симптомы увидит пользователь?

2. Что покажет thread dump?

3. Как найти cycle?

4. Какие Coffman conditions выполнены?

5. Как lock ordering решит проблему?

6. По какому stable key сортировать accounts?

7. Почему `System.identityHashCode` может быть спорным?

8. Какой regression test написать?

9. Какие метрики добавить?

10. Почему thread pool saturation — вторичный эффект?

11. Какой temporary mitigation?

12. Какой permanent fix?

Ожидаемый Senior-вывод: root cause — inconsistent lock ordering, а не “мало потоков в Tomcat”.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **Deadlock — не единственная причина зависания**

   Thread pool starvation, DB pool exhaustion, queue backpressure и retry storm могут выглядеть как deadlock.

2. **Livelock часто имеет высокий CPU/логирование**

   Потоки активны, но прогресса нет. Это не видно как `BLOCKED`.

3. **Starvation может быть архитектурной**

   Один тип задач вытесняет другой: executor design, priority, unfair locks, common pool, connection pool.

4. **Thread dump нужно читать как граф ожиданий**

   Не просто “поток BLOCKED”, а кто держит lock, кто ждёт, есть ли цикл.

5. **`tryLock` не лечит всё автоматически**

   Без backoff/jitter можно заменить deadlock на livelock.

6. **Нельзя вызывать неизвестный/external code под lock**

   Callback, HTTP, DB, logging appender, listener — всё это может подвесить lock на непредсказуемое время.

7. **Увеличение thread pool часто маскирует root cause**

   Если проблема в locks/DB/downstream, больше потоков может усилить saturation.

---

## Типичные ошибки и антипаттерны

### 1. Разный порядок lock-ов

```java

class Transfer {

    void transfer(Account from, Account to, long amount) {

        synchronized (from) {

            synchronized (to) {

                from.withdraw(amount);

                to.deposit(amount);

            }

        }

    }

}



class Account {

    void withdraw(long amount) {}

    void deposit(long amount) {}

}

```

Почему плохо:

- `transfer(a, b)` и `transfer(b, a)` берут locks в разном порядке;

- возможен circular wait;

- нужен stable ordering.

---

### 2. External call под lock

```java

class Service {

    private final Object lock = new Object();



    void process() {

        synchronized (lock) {

            callRemoteService();

        }

    }



    void callRemoteService() {

        // HTTP/DB/network

    }

}

```

Почему плохо:

- lock удерживается на время непредсказуемого IO;

- remote latency становится lock contention;

- timeout/retry усиливает проблему.

---

### 3. `tryLock` без backoff

```java

while (true) {

    if (lockA.tryLock()) {

        try {

            if (lockB.tryLock()) {

                try {

                    return;

                } finally {

                    lockB.unlock();

                }

            }

        } finally {

            lockA.unlock();

        }

    }

}

```

Почему плохо:

- активный retry без паузы;

- высокий CPU;

- оба потока могут постоянно мешать друг другу;

- livelock/spin storm.

---

### 4. Thread pool starvation через nested submit

```java

import java.util.concurrent.*;



class Example {

    private final ExecutorService pool = Executors.newFixedThreadPool(2);



    void run() {

        pool.submit(() -> {

            Future<String> nested = pool.submit(() -> "nested");

            try {

                nested.get();

            } catch (Exception e) {

                throw new RuntimeException(e);

            }

        });



        pool.submit(() -> {

            Future<String> nested = pool.submit(() -> "nested");

            try {

                nested.get();

            } catch (Exception e) {

                throw new RuntimeException(e);

            }

        });

    }

}

```

Почему плохо:

- все workers заняты parent tasks;

- nested tasks ждут свободных workers;

- parent tasks ждут nested tasks;

- это starvation/deadlock-like liveness failure.

---

### 5. Infinite retry без jitter/backoff

```java

while (!tryUpdate()) {

    // immediate retry

}

```

Почему плохо:

- contention не рассасывается;

- CPU растёт;

- система активна, но progress низкий;

- нужен bounded retry, backoff, jitter, circuit breaker.

---

### 6. Fairness включили без измерений

```java

new java.util.concurrent.locks.ReentrantLock(true);

```

Почему спорно:

- fair lock снижает риск starvation;

- но может ухудшить throughput;

- нужен benchmark/метрики/SLA-обоснование.

---

### 7. Считать `BLOCKED` всегда deadlock-ом

Почему плохо:

- `BLOCKED` может быть обычным contention;

- deadlock — это цикл ожиданий;

- thread может ждать долго, но потом получить lock;

- нужна серия dumps и анализ владельцев locks.

---

### 8. Лечить pool starvation увеличением pool size

```text

Было 50 потоков, стало 500.

```

Почему часто плохо:

- растёт memory footprint;

- больше concurrent calls к DB/downstream;

- хуже context switching;

- root cause остаётся.

---

## Практика руками

### Задача 1 — воспроизвести monitor deadlock

Сделай два lock object и два потока, берущих их в разном порядке.

Результат:

- программа зависает;

- thread dump;

- найти “Found one Java-level deadlock”;

- объяснить cycle.

---

### Задача 2 — починить deadlock через lock ordering

Перепиши transfer между accounts:

- stable ordering по account id;

- одинаковый порядок для A→B и B→A;

- отдельный tie-breaker, если id совпал/невалиден.

Результат:

- код;

- стресс-тест;

- объяснение, какую Coffman condition сломали.

---

### Задача 3 — `ReentrantLock.tryLock` timeout

Сделай версию transfer через `tryLock(timeout)`.

Результат:

- как обрабатывается failure;

- как сделать retry;

- где нужен backoff;

- почему это не должно быть бесконечным tight loop.

---

### Задача 4 — livelock demo

Смоделируй двух workers, которые при conflict оба уступают и сразу повторяют.

Результат:

- CPU/логи есть;

- progress отсутствует;

- добавь random jitter/backoff;

- объясни, почему progress появился.

---

### Задача 5 — thread pool starvation

Сделай fixed pool на 2 потока. Запусти 2 parent tasks, каждая submit-ит nested task в тот же pool и ждёт `get`.

Результат:

- зависание;

- thread dump;

- queue size;

- объяснение, почему это не monitor deadlock;

- варианты фикса.

---

### Задача 6 — commonPool starvation

Через `CompletableFuture.supplyAsync` запусти blocking tasks без executor.

Результат:

- thread names;

- влияние на другие commonPool tasks;

- переписать на custom executor;

- объяснить production-риск.

---

### Задача 7 — starvation на unfair lock

Сделай много потоков, часто захватывающих unfair `ReentrantLock`, и один поток, который редко получает lock.

Результат:

- замерь waiting time;

- сравни с fair lock;

- объясни throughput vs fairness trade-off.

---

### Задача 8 — external call under lock

Сделай synchronized block, внутри `Thread.sleep` как имитация slow remote call.

Запусти 50 потоков.

Результат:

- thread dump;

- blocked count;

- latency;

- вынеси external call за пределы lock;

- сравни.

---

### Задача 9 — ThreadMXBean detector

Добавь код:

```java

ThreadMXBean bean = ManagementFactory.getThreadMXBean();

long[] ids = bean.findDeadlockedThreads();

```

Результат:

- поймать deadlock программно;

- вывести thread names;

- объяснить ограничения detector-а.

---

### Задача 10 — incident report

Возьми любой из labs и оформи incident:

- symptom;

- impact;

- detection;

- root cause;

- contributing factors;

- fix;

- prevention;

- follow-up actions.

Результат:

- короткий postmortem в Obsidian.

---

## Interview questions

1. Что такое deadlock?

2. Что такое livelock?

3. Что такое starvation?

4. Чем deadlock отличается от livelock?

5. Чем starvation отличается от deadlock?

6. Что такое liveness failure?

7. Назови Coffman conditions.

8. Как lock ordering предотвращает deadlock?

9. Почему nested locks опасны?

10. Почему external call под lock опасен?

11. Что покажет thread dump при deadlock?

12. Что значит `BLOCKED` в thread dump?

13. Почему `BLOCKED` не всегда deadlock?

14. Что такое monitor lock?

15. Что такое ownable synchronizer?

16. Чем `synchronized` отличается от `ReentrantLock` для диагностики?

17. Что делает `ThreadMXBean.findDeadlockedThreads`?

18. Какие deadlock-и JVM может найти автоматически?

19. Почему thread pool starvation может выглядеть как deadlock?

20. Как fixed thread pool может сам себя заблокировать?

21. Почему `Future.get()` внутри того же executor-а опасен?

22. Как `CompletableFuture.join()` может вызвать starvation?

23. Как commonPool связан со starvation?

24. Как DB connection pool starvation выглядит в thread dump?

25. Какие metrics нужны для диагностики starvation?

26. Как livelock связан с retry без backoff?

27. Зачем jitter в retry?

28. Что такое fair lock?

29. Как fair lock влияет на throughput?

30. Когда fair lock оправдан?

31. Почему увеличение thread pool не всегда помогает?

32. Как минимизировать lock scope?

33. Почему immutable design снижает риск deadlock?

34. Как message passing снижает риск deadlock?

35. Как `tryLock` может помочь?

36. Как `tryLock` может породить livelock?

37. Как сделать stress test на deadlock?

38. Почему один thread dump часто недостаточен?

39. Что смотреть в JFR при lock contention?

40. Как бы ты расследовал production hang?

---

## Follow-up вопросы с подвохом

1. Если два потока `BLOCKED`, значит ли это deadlock?

2. Если CPU высокий, может ли это быть deadlock?

3. Если CPU высокий и throughput нулевой, что вероятнее: deadlock или livelock?

4. Если JVM не нашла deadlock, значит ли это, что liveness-проблемы нет?

5. Может ли deadlock быть не на Java monitor locks?

6. Может ли starvation быть из-за DB pool, а не Java lock?

7. Почему retry может ухудшить incident?

8. Почему `tryLock` без sleep/backoff может быть хуже `lock`?

9. Почему `Thread.sleep` не освобождает lock?

10. Почему logging внутри lock может стать проблемой?

11. Почему synchronized на public object опасен?

12. Почему synchronized на interned String опасен?

13. Почему lock ordering по `hashCode` может быть спорным?

14. Почему `System.identityHashCode` не всегда красивое решение для ordering?

15. Может ли `ConcurrentHashMap.computeIfAbsent` участвовать в liveness problem?

16. Почему virtual threads не отменяют deadlocks?

17. Почему virtual threads могут скрыть starvation thread pool-а, но не DB pool-а?

18. Почему fair lock не всегда стоит включать?

19. Как отличить slow downstream от starvation?

20. Какой минимальный набор данных нужен для postmortem hang incident?

---

## Шпаргалка на 30 секунд

- Deadlock = cyclic waiting; livelock = active no progress; starvation = resource systematically not granted.

- Coffman: mutual exclusion, hold-and-wait, no preemption, circular wait.

- Prevention: lock ordering, short critical sections, no external calls under lock, tryLock timeout, backoff/jitter.

- Thread dump: искать `BLOCKED`, “waiting to lock”, “locked”, cycles, workers waiting on `Future.get/join`.

- JVM deadlock detector не ловит все liveness failures.

- Thread pool starvation и DB pool starvation часто выглядят как “сервис завис”.

- `tryLock` без backoff может заменить deadlock на livelock.

- Fair locks снижают starvation risk, но могут снизить throughput.

- Больше потоков часто маскирует root cause и усиливает downstream saturation.

---

## Что почитать дальше

1. [Oracle Java — `Thread.State`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.State.html)

   Для чтения thread dump: `BLOCKED`, `WAITING`, `TIMED_WAITING`, `RUNNABLE`.

2. [Oracle Java — `ThreadMXBean`](https://docs.oracle.com/en/java/javase/25/docs/api/java.management/java/lang/management/ThreadMXBean.html)

   `findDeadlockedThreads`, monitor/synchronizer diagnostics, CPU/time counters.

3. [Oracle Java — `ReentrantLock`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/ReentrantLock.html)

   `tryLock`, fairness, lock queue inspection methods.

4. [Oracle Troubleshooting Guide — Thread Dumps / Deadlocks](https://docs.oracle.com/javase/8/docs/technotes/guides/troubleshoot/tooldescr034.html)

   Практика анализа deadlocks через thread dumps.

5. `Java Concurrency in Practice`, Brian Goetz — главы про liveness hazards, deadlock, starvation, lock ordering.

   Классика для понимания не API, а причин liveness failures.

6. [[05_JVM_Performance_Debug/Thread Dump Analysis|Thread Dump Analysis]]

   Смежный граф: как читать dumps, серии dumps, owners/waiters, pool starvation.

---

## Недостающие смежные темы

- [[05_JVM_Performance_Debug/Thread Dump Analysis|Thread Dump Analysis]] — must-have для расследования deadlock/starvation.

- ReentrantLock and Conditions — `tryLock`, fairness, conditions, diagnostics.

- [[04_Concurrency/ExecutorService|ExecutorService Deep Dive]] — thread pool starvation, queue saturation, rejection.

- [[04_Concurrency/CompletableFuture|CompletableFuture]] — starvation через commonPool/join.

- [[04_Concurrency/happens-before|JMM happens-before]] — visibility vs liveness.

- [[04_Concurrency/Locks and Atomics|Locks and Atomics]] — lock-based vs CAS-based progress.

- Retry Backoff Jitter — prevention livelock/retry storm.

- Bulkhead and Backpressure — защита pools/downstreams.

- JFR Lock Profiling — lock contention events and latency.

- [[04_Concurrency/Virtual Threads|Virtual Threads]] — deadlocks remain, pool starvation changes shape.

---

## Критерии закрытия темы

- [ ] Могу объяснить deadlock/livelock/starvation за 60 секунд.

- [ ] Могу назвать Coffman conditions.

- [ ] Могу воспроизвести deadlock руками.

- [ ] Могу снять thread dump и найти cycle.

- [ ] Могу отличить `BLOCKED` от deadlock.

- [ ] Могу объяснить lock ordering.

- [ ] Могу объяснить `tryLock` timeout и risk livelock.

- [ ] Могу воспроизвести thread pool starvation.

- [ ] Могу объяснить DB/HTTP pool starvation.

- [ ] Могу объяснить retry storm/livelock.

- [ ] Могу назвать prevention checklist.

- [ ] Могу оформить incident report.

- [ ] Могу ответить на 30+ вопросов выше без подглядывания.

- [ ] Могу выполнить hands-on задачи 1, 2, 4, 5, 8, 9.

---

## Самооценка

| Критерий | 0 | 1 | 2 | 3 | 4 | 5 |

|---|---:|---:|---:|---:|---:|---:|

| Deadlock model | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Livelock model | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Starvation model | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Thread dump diagnostics | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Prevention strategies | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Production incident handling | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Готов к Senior follow-up | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

---

## Связанные темы

- [[04_Concurrency/Concurrency Master Map|Concurrency Master Map]]

- [[05_JVM_Performance_Debug/Thread Dump Analysis|Thread Dump Analysis]]

- ReentrantLock and Conditions

- [[04_Concurrency/ExecutorService|ExecutorService Deep Dive]]

- [[04_Concurrency/CompletableFuture|CompletableFuture]]

- [[04_Concurrency/happens-before|JMM happens-before]]

- [[04_Concurrency/Locks and Atomics|Locks and Atomics]]

- Retry Backoff Jitter

- Bulkhead and Backpressure

- JFR Lock Profiling

- [[04_Concurrency/Virtual Threads|Virtual Threads]]
