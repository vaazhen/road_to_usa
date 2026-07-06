---
type: skill
area: JVM
level: senior
status: weak
current_score: 1
target_score: 4
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - jvm
related:
---

---

# Thread Dump Analysis — тренажёр Senior-уровня

> Формат: **без готовых решений к вопросам**.

> Цель: уметь расследовать hangs, p99 latency, deadlock, lock contention, thread pool starvation, DB/HTTP pool exhaustion, blocking IO, stuck shutdown и virtual thread incidents через series of thread dumps, `jcmd`, `jstack`, JFR и production runbook.

---

## TL;DR

Thread dump — snapshot потоков JVM: thread name/id/state, stack trace, locks/monitors, ownable synchronizers, иногда deadlock info. Он отвечает на вопрос: **что делали threads в конкретный момент**. Один dump полезен, серия dump-ов с интервалом 5–10 секунд намного сильнее: она показывает, кто реально stuck, кто progressing, кто ждёт lock/pool/socket/DB, а кто просто idle. Senior должен не только читать `RUNNABLE/BLOCKED/WAITING/TIMED_WAITING`, но и связывать stack traces с resource ownership: executor queues, DB pools, HTTP clients, `synchronized`, `ReentrantLock`, `LockSupport.park`, virtual threads, shutdown hooks и container constraints.

---

## Mental model

Представь офис, где все сотрудники замерли на фото.

На одном фото видно:

- кто разговаривает по телефону;

- кто стоит у двери;

- кто ждёт документы;

- кто держит ключ от архива;

- кто сидит без дела;

- кто пытается войти в комнату, где уже кто-то заперся.

Thread dump — такое фото для JVM.

Но одно фото не показывает движение. Сотрудник мог просто мигнуть, а мог реально зависнуть. Поэтому Senior почти всегда просит **несколько thread dumps подряд**:

```text

dump #1 -> 5s -> dump #2 -> 5s -> dump #3

```

Если stack не меняется — stuck/blocking.

Если меняется — thread работает.

Если все request threads ждут DB connection — это не deadlock JVM, а resource starvation.

Если все worker threads ждут tasks — это может быть normal idle.

Где метафора ломается: `RUNNABLE` не значит “на CPU прямо сейчас”. Это JVM-level state, thread может ждать OS resource или native call.

---

## Когда нужен thread dump

Используй thread dump, когда есть:

- application hang;

- high p99/p999 latency;

- requests не завершаются;

- graceful shutdown stuck;

- suspected deadlock;

- lock contention;

- executor starvation;

- blocked request threads;

- DB connection pool exhaustion;

- HTTP client/socket wait;

- stuck scheduler;

- high CPU with unknown Java stacks;

- too many threads;

- virtual threads stuck/waiting;

- startup/warmup hang.

Не лучший первый инструмент, если:

- memory leak/retention → heap dump;

- allocation rate → JFR allocation profile;

- GC pause → GC logs/JFR;

- native memory OOM → NMT;

- low-level CPU flame graph → async-profiler/perf;

- distributed latency across services → tracing.

Senior-нюанс: thread dump often explains **where threads are waiting**, not necessarily **why resource is slow**.

---

## Как снять thread dump

### 1. `jcmd Thread.print`

Основная команда:

```bash

jcmd <pid> Thread.print

```

С locks:

```bash

jcmd <pid> Thread.print -l

```

С extended info:

```bash

jcmd <pid> Thread.print -e -l

```

Что даёт:

- all threads;

- stack traces;

- Java monitor info;

- `java.util.concurrent` locks with `-l`.

Senior-нюанс: impact medium and depends on number of threads. На JVM с огромным числом virtual threads лучше использовать `Thread.dump_to_file`.

---

### 2. `jcmd Thread.dump_to_file`

Для modern JVM и virtual threads:

```bash

jcmd <pid> Thread.dump_to_file /tmp/threads-%p.txt

```

JSON:

```bash

jcmd <pid> Thread.dump_to_file -format=json /tmp/threads-%p.json

```

Overwrite:

```bash

jcmd <pid> Thread.dump_to_file -overwrite -format=json /tmp/threads-%p.json

```

Зачем JSON:

- large dumps;

- virtual thread analysis;

- tooling;

- grouping;

- machine processing;

- better than terminal spam.

Senior-нюанс: для thousands/millions virtual threads flat console dump becomes unusable.

---

### 3. `jstack`

Classic:

```bash

jstack <pid>

jstack -l <pid>

```

Но:

- command is experimental/unsupported in Oracle docs;

- may not be available in future;

- `jcmd` is usually preferred modern approach.

Use:

- quick local/dev diagnostics;

- legacy runbooks;

- if available and accepted by ops policy.

Senior-нюанс: знать `jstack` полезно, но в production runbook лучше иметь `jcmd`.

---

### 4. `kill -3`

On Unix-like systems:

```bash

kill -3 <pid>

```

This sends `SIGQUIT` to JVM and usually prints thread dump to process standard error/log.

Use cases:

- no JDK tools in container;

- emergency;

- old runbooks.

Risks:

- output goes to logs, may be huge;

- hard to collect multiple dumps;

- virtual thread dumps may be too large;

- not as structured as `jcmd`.

Senior-нюанс: works only if you know where stderr logs go.

---

### 5. Series of dumps

Recommended:

```bash

jcmd <pid> Thread.print -l > td-1.txt

sleep 5

jcmd <pid> Thread.print -l > td-2.txt

sleep 5

jcmd <pid> Thread.print -l > td-3.txt

```

For virtual threads:

```bash

jcmd <pid> Thread.dump_to_file -format=json /tmp/vt-1.json

sleep 5

jcmd <pid> Thread.dump_to_file -format=json /tmp/vt-2.json

sleep 5

jcmd <pid> Thread.dump_to_file -format=json /tmp/vt-3.json

```

What to compare:

- same stack repeated;

- same lock owner/waiters;

- thread state distribution;

- request threads vs worker threads;

- new threads appearing;

- pool threads all waiting;

- pool threads all busy;

- blocked count trend.

Senior-нюанс: thread dump is more powerful as a time series.

---

## Thread dump anatomy

### 1. Typical platform thread entry

Example shape:

```text

"pool-1-thread-7" #42 prio=5 os_prio=0 cpu=1234.56ms elapsed=99.99s tid=0x... nid=0x... waiting on condition

   java.lang.Thread.State: WAITING (parking)

    at jdk.internal.misc.Unsafe.park(Native Method)

    - parking to wait for <0x...> (a java.util.concurrent.locks.AbstractQueuedSynchronizer$ConditionObject)

    at java.util.concurrent.locks.LockSupport.park(LockSupport.java:...)

    at java.util.concurrent.locks.AbstractQueuedSynchronizer$ConditionNode.block(...)

    ...

```

Read:

- thread name;

- Java id;

- native id (`nid`);

- state;

- top stack frame;

- lock/monitor info;

- ownable synchronizers;

- business stack frames.

Senior-нюанс: thread name quality matters. `pool-17-thread-3` is worse than `payment-import-worker-3`.

---

### 2. Thread states

Main Java states:

- `NEW`;

- `RUNNABLE`;

- `BLOCKED`;

- `WAITING`;

- `TIMED_WAITING`;

- `TERMINATED`.

Important:

- states are JVM states, not OS thread states;

- `RUNNABLE` may wait for OS resource/CPU;

- `BLOCKED` specifically means waiting for monitor lock;

- `WAITING`/`TIMED_WAITING` often indicate parking, wait, join, sleep, condition wait.

Senior-нюанс: do not diagnose by state alone. Always read stack.

---

### 3. RUNNABLE

Means thread is executing in JVM or runnable from JVM perspective.

Common stacks:

```text

at java.net.SocketInputStream.socketRead0(Native Method)

at sun.nio.ch.SocketDispatcher.read0(Native Method)

at java.io.FileInputStream.readBytes(Native Method)

at com.example.CpuHotLoop.work(...)

```

Interpretation:

- CPU work if Java frames show loops/computation;

- blocking native IO if socket/file native read;

- waiting for CPU if many runnable threads;

- native call if top frames native.

Senior-нюанс: RUNNABLE on `socketRead0` usually means blocked in native socket read, not burning CPU.

---

### 4. BLOCKED

`BLOCKED` = waiting to enter monitor lock.

Example:

```text

java.lang.Thread.State: BLOCKED (on object monitor)

    at com.example.Cache.get(Cache.java:42)

    - waiting to lock <0x0000000701234567> (a com.example.Cache)

```

Look for:

- owner thread that locked same monitor;

- how long/where owner is stuck;

- many waiters on same object;

- synchronized method/block;

- external call under lock;

- nested locks.

Senior-нюанс: BLOCKED is about `synchronized` monitor, not `ReentrantLock`.

---

### 5. WAITING

Common causes:

- `Object.wait()`;

- `Thread.join()`;

- `LockSupport.park()`;

- condition await;

- executor worker waiting for task;

- future get;

- CompletableFuture join/get;

- ForkJoinPool idle/park.

Examples:

```text

WAITING (parking)

at jdk.internal.misc.Unsafe.park

at java.util.concurrent.locks.LockSupport.park

```

Senior-нюанс: WAITING can be normal idle. You need context: is this request thread, worker thread, scheduler, shutdown hook?

---

### 6. TIMED_WAITING

Common causes:

- `Thread.sleep`;

- `Object.wait(timeout)`;

- `Thread.join(timeout)`;

- `LockSupport.parkNanos`;

- scheduled executor waiting;

- timeout-based poll;

- socket/connect/read with timeout may show native frames.

Interpretation:

- can be normal;

- can be retry/backoff;

- can indicate polling anti-pattern;

- can show stuck sleep in critical path.

Senior-нюанс: many TIMED_WAITING scheduler threads may be normal; request thread sleeping is usually suspicious.

---

### 7. Locks in dump

Monitor lines:

```text

- locked <0x...> (a com.example.LockObject)

- waiting to lock <0x...> (a com.example.LockObject)

- waiting on <0x...> (a java.lang.Object)

```

`java.util.concurrent` locks with `-l`:

```text

Locked ownable synchronizers:

    - <0x...> (a java.util.concurrent.locks.ReentrantLock$NonfairSync)

```

Senior-нюанс: for `ReentrantLock`, use `jcmd Thread.print -l`, otherwise ownership may be harder to see.

---

### 8. Monitor vs ownable synchronizer

Monitor:

- `synchronized`;

- `Object.wait/notify`;

- JVM object monitor;

- appears as `locked`, `waiting to lock`, `waiting on`.

Ownable synchronizer:

- `ReentrantLock`;

- `ReentrantReadWriteLock`;

- `Semaphore` internals less direct;

- AQS-based locks;

- visible in long dump with `-l`.

Senior-нюанс: `BLOCKED` is monitor contention. AQS wait often appears as `WAITING (parking)`.

---

### 9. Deadlock

JVM can detect Java-level deadlocks involving monitors and ownable synchronizers.

Thread dump may show:

```text

Found one Java-level deadlock:

=============================

"Thread-1":

  waiting to lock monitor ...

  which is held by "Thread-2"

"Thread-2":

  waiting to lock monitor ...

  which is held by "Thread-1"

```

Senior-нюанс: JVM deadlock detection catches specific lock cycles. Resource deadlocks involving DB connections, queues, latches, external services may not be reported as “deadlock”.

---

### 10. Deadlock vs starvation vs slow dependency

Do not call everything deadlock.

Deadlock:

```text

A waits for lock held by B, B waits for lock held by A.

```

Starvation:

```text

Tasks cannot get worker/connection/lock for too long.

```

Slow dependency:

```text

All request threads wait on DB/socket/read timeout.

```

Pool exhaustion:

```text

All threads waiting for DB connection; DB pool max reached.

```

Executor starvation:

```text

Worker tasks wait for other tasks scheduled to same saturated executor.

```

Senior-нюанс: incident wording matters. “Deadlock” implies cycle; many production hangs are starvation/exhaustion.

---

## Common production patterns

### 1. Normal idle executor

Stack:

```text

WAITING (parking)

at jdk.internal.misc.Unsafe.park

at java.util.concurrent.locks.LockSupport.park

at java.util.concurrent.locks.AbstractQueuedSynchronizer$ConditionNode.block

at java.util.concurrent.ThreadPoolExecutor.getTask

at java.util.concurrent.ThreadPoolExecutor.runWorker

```

Interpretation:

- worker waiting for task;

- normal if app is idle;

- suspicious if requests are waiting elsewhere and executor should be busy.

Senior-нюанс: idle workers are not a problem by themselves.

---

### 2. Thread pool saturation

Symptoms:

- all pool workers busy;

- queue growing;

- request threads waiting on `Future.get`;

- no idle worker stack `getTask`;

- same business operation on all workers.

Possible stacks:

```text

pool-worker-* RUNNABLE/BLOCKED/TIMED_WAITING in slow operation

http-nio-* WAITING at FutureTask.get

```

Root causes:

- pool too small;

- task too slow;

- blocking inside CPU pool;

- downstream slowness;

- unbounded queue;

- nested task submission to same pool.

---

### 3. Thread pool starvation deadlock

Pattern:

```java

ExecutorService pool = Executors.newFixedThreadPool(10);



pool.submit(() -> {

    Future<?> nested = pool.submit(() -> work());

    nested.get();

});

```

If all 10 workers submit nested tasks and wait, nested tasks never run.

Dump:

- all workers `WAITING` on `FutureTask.get`;

- queued tasks exist but no free workers;

- no JVM deadlock reported.

Senior-нюанс: this is executor starvation, not monitor deadlock.

---

### 4. DB connection pool exhaustion

Typical stack:

```text

WAITING / TIMED_WAITING / parking

at com.zaxxer.hikari.pool.HikariPool.getConnection

at com.zaxxer.hikari.HikariDataSource.getConnection

at org.hibernate...

at com.example.Repository...

```

Interpretation:

- threads waiting for DB connection;

- DB pool max reached;

- root cause may be slow queries, connection leak, too many concurrent requests, transaction too long.

Need correlate:

- Hikari metrics: active/idle/pending;

- DB slow queries;

- transaction duration;

- connection leak detection logs;

- thread dump series.

Senior-нюанс: increasing web thread pool makes this worse if DB pool is bottleneck.

---

### 5. HTTP client / socket read wait

Stack:

```text

RUNNABLE

at sun.nio.ch.SocketDispatcher.read0(Native Method)

at sun.nio.ch.SocketDispatcher.read

at sun.nio.ch.NioSocketImpl.tryRead

at java.net.http...

at com.example.DownstreamClient.call

```

or Apache/OkHttp/Netty equivalents.

Interpretation:

- waiting on downstream response;

- may be RUNNABLE due native IO;

- need timeout/circuit breaker/retry budget;

- correlate with tracing.

Senior-нюанс: RUNNABLE does not imply CPU burn. Top native socket frame matters.

---

### 6. Lock contention

Many threads:

```text

BLOCKED (on object monitor)

- waiting to lock <0x...> (a com.example.Cache)

```

Owner:

```text

"thread-owner" RUNNABLE/TIMED_WAITING

- locked <0x...> (a com.example.Cache)

at com.example.Cache.refresh(Cache.java:88)

at com.example.RemoteClient.call(...)

```

Root cause:

- external call under lock;

- too large critical section;

- slow synchronized cache refresh;

- lock ordering issue;

- high contention singleton.

Senior-нюанс: find owner of hot lock, not just waiters.

---

### 7. ReentrantLock contention

Waiters:

```text

WAITING (parking)

at jdk.internal.misc.Unsafe.park

at java.util.concurrent.locks.LockSupport.park

at java.util.concurrent.locks.AbstractQueuedSynchronizer.acquire

at java.util.concurrent.locks.ReentrantLock.lock

```

Owner may show in `Locked ownable synchronizers` with `-l`.

Senior-нюанс: use `Thread.print -l`. Without `-l`, lock ownership is less visible.

---

### 8. ForkJoinPool starvation

Stacks:

```text

ForkJoinPool.commonPool-worker-*

at java.util.concurrent.ForkJoinTask.join

at java.util.stream.AbstractTask.compute

```

Possible causes:

- blocking tasks in commonPool;

- parallelStream blocking on IO;

- CompletableFuture without custom executor;

- nested joins;

- limited parallelism;

- managedBlock not used.

Senior-нюанс: commonPool is shared process-wide; blocking it can affect unrelated code.

---

### 9. CompletableFuture stuck

Stacks:

```text

WAITING

at java.util.concurrent.CompletableFuture.get

at java.util.concurrent.CompletableFuture.join

```

Need inspect:

- what thread is waiting?

- which executor runs dependent stages?

- are workers available?

- did stage fail silently?

- are timeouts missing?

- commonPool saturation?

Senior-нюанс: dump shows wait site, not future graph. Combine with JFR/logs/tracing.

---

### 10. Scheduler stuck

Stacks:

```text

ScheduledThreadPoolExecutor$DelayedWorkQueue.take

```

Normal:

- scheduler thread waiting for next task.

Suspicious:

- scheduler single thread blocked in job;

- missed schedules;

- job holds lock;

- long-running task in scheduler thread;

- fixed delay/fixed rate misunderstood.

Senior-нюанс: scheduled executor should often dispatch work, not execute heavy blocking work inline.

---

### 11. Shutdown stuck

Stacks:

- non-daemon thread still running;

- shutdown hook blocked;

- executor not shutdown;

- scheduler not stopped;

- HTTP client/event loop still alive;

- DB pool closing waits;

- Kafka consumer poll loop ignores interrupt.

Look for:

```text

"DestroyJavaVM"

"Shutdown Hook"

"pool-..."

"OkHttp TaskRunner"

"Netty..."

"Kafka..."

```

Senior-нюанс: daemon threads are not graceful shutdown strategy. Fix lifecycle ownership.

---

### 12. High CPU

Thread dump can help, but better with CPU mapping.

Steps:

```bash

top -H -p <pid>

ps -L -p <pid> -o pid,tid,pcpu,comm

```

Convert native thread id to hex:

```bash

printf "%x\n" <tid>

```

Find matching `nid=0x...` in thread dump.

Then inspect stack.

Senior-нюанс: for CPU root cause, use thread dump + OS thread CPU + JFR/async-profiler.

---

### 13. Safepoint / GC pause confusion

During GC/safepoint, thread dumps may show threads stopped or not useful if taken at awkward time.

Use:

- GC logs;

- JFR safepoint events;

- `jcmd VM.uptime`;

- multiple dumps;

- metrics.

Senior-нюанс: if all threads look parked but latency spike matches GC, thread dump may not be primary evidence.

---

## Virtual threads

### 1. Virtual thread dump problem

Virtual threads can be huge in number.

Flat dump problems:

- enormous output;

- hard to group;

- many similar stacks;

- OS tools see carrier platform threads, not each virtual thread.

Use:

```bash

jcmd <pid> Thread.dump_to_file -format=json /tmp/threads.json

```

Then group by stack/state/resource.

Senior-нюанс: for virtual threads, analyze groups/patterns, not individual threads one by one.

---

### 2. Virtual threads waiting on DB pool

Pattern:

- thousands virtual threads WAITING/TIMED_WAITING;

- stack in Hikari/getConnection or semaphore acquire;

- carriers not necessarily saturated;

- latency high due resource bottleneck.

Conclusion:

```text

Virtual threads made waiting cheaper, not DB infinite.

```

Fix:

- semaphore/bulkhead;

- pool sizing;

- timeout;

- admission control;

- backpressure;

- query optimization.

---

### 3. Virtual thread pinning / contention

Modern Java reduced some synchronized pinning cases, but still inspect:

- native/foreign calls;

- external blocking under lock;

- long critical sections;

- carrier saturation;

- lock contention;

- JFR virtual thread events.

Use:

- JFR;

- `Thread.vthread_scheduler`;

- `Thread.vthread_pollers`;

- JSON thread dump.

Senior-нюанс: pinning and contention are different. Even without pinning, many vthreads waiting for one lock is still bad.

---

## Thread dump workflow

### Step 1 — capture context

Record:

- exact time;

- app version;

- host/pod;

- pid;

- incident symptom;

- request rate;

- latency p99;

- CPU/RSS;

- GC state;

- DB/downstream metrics;

- thread count.

---

### Step 2 — collect series

At least 3 dumps:

```text

T0, T+5s, T+10s

```

If incident rare:

- always-on JFR;

- dump on alert;

- script automation.

---

### Step 3 — classify threads

Group by:

- thread name prefix;

- state;

- top stack;

- business stack;

- pool;

- resource waited;

- lock object;

- endpoint/job.

Example groups:

```text

http-nio-* waiting on Hikari getConnection: 180

pool-import-* running CSV parser: 8

scheduler-* waiting in DelayedWorkQueue: 2

ForkJoinPool.commonPool-* blocked on CompletableFuture join: 12

```

---

### Step 4 — find abnormal majority

Questions:

- Which group dominates?

- Are request threads blocked?

- Are worker threads idle or busy?

- Is there one lock with many waiters?

- Is there one owner thread?

- Are all threads waiting for DB/HTTP?

- Is commonPool blocked?

- Are virtual threads grouped around same resource?

---

### Step 5 — compare across dumps

Look for:

- same stack unchanged;

- owner thread unchanged;

- progressing line numbers;

- queue/pool states changed;

- thread counts growing;

- lock waiters changing;

- CPU thread stable.

---

### Step 6 — correlate

Thread dump alone is not enough.

Correlate with:

- metrics;

- logs;

- tracing;

- DB pool metrics;

- HTTP client metrics;

- GC logs;

- JFR;

- heap dump if retention suspected;

- OS CPU per thread.

---

### Step 7 — write incident conclusion

Good conclusion format:

```text

Symptom:

Evidence:

Thread group:

Root waited resource:

Owner / bottleneck:

Why not deadlock:

Fix:

Prevention:

```

Bad:

```text

Threads are WAITING, Java is stuck.

```

---

## Production case

Сценарий для самостоятельного разбора:

> API latency выросла до 20 секунд, но CPU 20%, GC logs чистые. Thread dump series показывает: 190 `http-nio-*` threads в `WAITING (parking)` внутри `com.zaxxer.hikari.pool.HikariPool.getConnection`. 20 worker threads держат connections и ждут downstream HTTP response без timeout. DB pool max = 20, web thread pool = 200. JVM deadlock не найден.

Разбери сам:

1. Почему это не JVM deadlock?

2. Почему CPU низкий?

3. Почему web threads WAITING?

4. Кто держит DB connections?

5. Почему downstream timeout важен?

6. Почему увеличение web thread pool ухудшит ситуацию?

7. Почему увеличение DB pool может быть временным, но не root fix?

8. Какие metrics подтвердят диагноз?

9. Какой thread dump pattern ты ожидаешь через 5 секунд?

10. Какой fix: transaction scope, timeout, circuit breaker, bulkhead?

11. Какие alerts добавить?

12. Как оформить postmortem?

Ожидаемый Senior-вывод: это resource exhaustion: DB connections удерживаются во время downstream call, поэтому web threads ждут pool, а не JVM lock cycle.

---

## Senior answer (30-60 секунд на собесе)

Собери ответ сам по этой структуре:

1. Thread dump — snapshot Java threads, states, stacks and locks.

2. Снимать лучше series of 3 dumps with intervals, not one.

3. Использовать `jcmd Thread.print -e -l` or `Thread.dump_to_file -format=json`; `jstack -l` legacy/unsupported but useful.

4. States alone не диагноз: RUNNABLE can be socket read, WAITING can be normal idle, BLOCKED means monitor lock.

5. Group threads by name/state/top stack/business stack/resource.

6. Look for lock owner/waiters, executor starvation, DB/HTTP pool wait, commonPool blocking, shutdown hooks.

7. For CPU map native TID from `top -H` to `nid`.

8. For virtual threads use JSON dump and grouping.

9. Correlate with metrics, logs, tracing, JFR, GC logs.

10. Output: evidence, bottleneck, why/not deadlock, fix and prevention.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **One dump is weak evidence**

   Series shows stuck vs progressing.

2. **State is not diagnosis**

   Stack frame and resource ownership matter.

3. **RUNNABLE may mean blocking native IO**

   Socket read can appear RUNNABLE.

4. **BLOCKED means monitor lock**

   ReentrantLock waits often show WAITING/parking.

5. **Deadlock is a cycle**

   Many production hangs are starvation/exhaustion.

6. **Executor starvation is not always JVM-detected deadlock**

   Workers waiting for tasks queued behind them.

7. **Thread names are observability**

   Bad names slow incident response.

8. **Virtual threads require grouping/tooling**

   JSON dumps/JFR become more important.

---

## Типичные ошибки и антипаттерны

### 1. Диагноз только по state

```text

Все WAITING => приложение зависло

```

Почему плохо:

- executor workers may be idle;

- scheduler waits normally;

- need stack/resource/context.

---

### 2. Называть starvation deadlock-ом

```text

Все ждут DB connection => deadlock

```

Почему плохо:

- no lock cycle;

- resource pool exhausted;

- fix differs.

---

### 3. Игнорировать owner thread

```text

100 threads BLOCKED on same lock

```

Need:

- who owns lock?

- what is owner doing?

- why owner is slow?

- is owner stuck on HTTP/DB/file?

---

### 4. Один dump без интервала

Почему плохо:

- no progress signal;

- transient state can mislead;

- no trend.

---

### 5. Не использовать `-l`

```bash

jcmd <pid> Thread.print

```

Может не показать `java.util.concurrent` locks.

Better:

```bash

jcmd <pid> Thread.print -e -l

```

---

### 6. Не сопоставлять high CPU thread

Почему плохо:

- thread dump has many RUNNABLE;

- need OS TID/nid mapping;

- otherwise guessing.

---

### 7. Игнорировать connection pool metrics

Почему плохо:

- thread dump shows waiting;

- metrics show active/idle/pending;

- together they prove resource bottleneck.

---

### 8. Dump virtual threads to console

Почему плохо:

- massive output;

- hard to parse;

- use JSON file and grouping.

---

### 9. Увеличивать thread pool вслепую

Почему плохо:

- can amplify bottleneck;

- more memory stacks;

- more contention;

- more waiting requests;

- fix resource/backpressure.

---

### 10. Не иметь runbook в container

Почему плохо:

- no JDK tools;

- no permissions;

- no writable path;

- incident window lost.

---

## Практика руками

### Задача 1 — снять series dumps

Запусти demo app и сними:

```bash

jcmd <pid> Thread.print -e -l > td1.txt

sleep 5

jcmd <pid> Thread.print -e -l > td2.txt

sleep 5

jcmd <pid> Thread.print -e -l > td3.txt

```

Результат:

- сравнить stacks;

- найти same unchanged threads;

- оформить мини-вывод.

---

### Задача 2 — deadlock lab

Создай два locks и два threads:

```text

T1: lock A -> sleep -> lock B

T2: lock B -> sleep -> lock A

```

Результат:

- получить `Found one Java-level deadlock`;

- найти owner/waiter cycle;

- объяснить fix через lock ordering.

---

### Задача 3 — BLOCKED monitor lab

Создай один synchronized method with long sleep.

Запусти много threads.

Результат:

- waiters in BLOCKED;

- one owner locked monitor;

- объяснить why external call under synchronized bad.

---

### Задача 4 — ReentrantLock contention

Создай `ReentrantLock`, один thread держит lock долго.

Сними:

```bash

jcmd <pid> Thread.print -l

```

Результат:

- waiters WAITING/parking;

- ownable synchronizer owner;

- отличие от monitor BLOCKED.

---

### Задача 5 — executor starvation

Fixed pool 2.

Каждая task submits nested task to same pool and calls `get`.

Результат:

- workers WAITING on FutureTask.get;

- queued nested tasks never run;

- JVM deadlock may not be reported;

- explain starvation.

---

### Задача 6 — DB pool simulation

Смоделируй Hikari через `Semaphore(2)`.

10 request threads acquire connection, then sleep on downstream.

Результат:

- pending waiters;

- holders;

- explain pool exhaustion.

---

### Задача 7 — socket read wait

Сделай client call to server that accepts but delays response.

Результат:

- stack in socket read;

- maybe RUNNABLE native frame;

- explain not CPU.

---

### Задача 8 — high CPU mapping

Запусти CPU loop.

Use:

```bash

top -H -p <pid>

printf "%x\n" <tid>

jcmd <pid> Thread.print > td.txt

```

Результат:

- map TID to `nid`;

- find hot Java stack.

---

### Задача 9 — ForkJoin/commonPool blocking

Запусти `parallelStream` или `CompletableFuture.supplyAsync` with blocking sleeps.

Результат:

- commonPool worker stacks;

- explain why custom executor or virtual threads may be needed.

---

### Задача 10 — virtual thread dump

Запусти thousands virtual threads waiting on semaphore.

Сними:

```bash

jcmd <pid> Thread.dump_to_file -format=json /tmp/vthreads.json

```

Результат:

- group by stack/state;

- identify resource wait;

- explain not OS thread explosion.

---

### Задача 11 — shutdown stuck

Создай non-daemon thread/executor not shutdown.

Останови app gracefully.

Результат:

- dump during shutdown;

- find non-daemon worker;

- explain lifecycle fix.

---

### Задача 12 — incident report

По любому lab case оформи:

- symptom;

- capture method;

- top thread groups;

- repeated stacks across dumps;

- root resource/lock;

- why/why not deadlock;

- fix;

- prevention.

---

## Interview questions

1. Что такое thread dump?

2. Когда нужен thread dump?

3. Когда thread dump не лучший инструмент?

4. Как снять thread dump через `jcmd`?

5. Что делает `Thread.print`?

6. Что даёт `Thread.print -l`?

7. Что даёт `Thread.print -e`?

8. Что делает `Thread.dump_to_file`?

9. Когда нужен JSON dump?

10. Как использовать `jstack`?

11. Почему `jstack` считается unsupported/experimental?

12. Что делает `kill -3`?

13. Почему лучше серия dumps?

14. Какие thread states есть?

15. Что значит RUNNABLE?

16. Почему RUNNABLE не всегда CPU?

17. Что значит BLOCKED?

18. Что значит WAITING?

19. Что значит TIMED_WAITING?

20. Что значит WAITING parking?

21. Чем monitor отличается от ownable synchronizer?

22. Как выглядит synchronized lock в dump?

23. Как выглядит ReentrantLock wait?

24. Как найти lock owner?

25. Что такое Java-level deadlock?

26. Что JVM может обнаружить как deadlock?

27. Почему resource deadlock может не обнаружиться?

28. Чем deadlock отличается от starvation?

29. Что такое executor starvation?

30. Как выглядит thread pool saturation?

31. Как выглядит idle thread pool?

32. Как выглядит DB connection pool exhaustion?

33. Как выглядит HTTP socket wait?

34. Как выглядит commonPool blocking?

35. Как выглядит CompletableFuture wait?

36. Как выглядит scheduler idle?

37. Как выглядит shutdown stuck?

38. Как анализировать high CPU через thread dump?

39. Как сопоставить OS TID и Java `nid`?

40. Какие metrics нужны вместе с dump?

41. Как thread dump связан с JFR?

42. Как thread dump связан с GC logs?

43. Как thread dump связан с tracing?

44. Как анализировать virtual threads?

45. Почему flat dump плох для millions virtual threads?

46. Что такое `Thread.vthread_scheduler`?

47. Что такое `Thread.vthread_pollers`?

48. Как thread names помогают debugging?

49. Какие naming conventions для executors?

50. Как написать incident conclusion по thread dump?

51. Почему increasing pool size может ухудшить incident?

52. Как отличить lock contention от slow dependency?

53. Как отличить stuck thread от long-running CPU task?

54. Как отличить normal WAITING от problematic WAITING?

55. Как automated thread dump analyzers могут ошибиться?

---

## Follow-up вопросы с подвохом

1. Если thread RUNNABLE, значит ли он ест CPU?

2. Если thread WAITING, значит ли это bug?

3. Если все worker threads WAITING in getTask, это плохо?

4. Если 200 request threads WAITING on DB pool, это deadlock?

5. Если JVM написала “No deadlocks found”, значит ли приложение не зависло?

6. Если thread BLOCKED, это ReentrantLock?

7. Если ReentrantLock contention, будет ли state BLOCKED?

8. Если один dump показывает stuck stack, достаточно ли этого?

9. Почему owner thread важнее waiters?

10. Почему `Future.get` внутри worker опасен?

11. Почему commonPool blocking может сломать unrelated code?

12. Почему socket read может быть RUNNABLE?

13. Почему thread dump не показывает queue size напрямую?

14. Почему thread names без смысла замедляют incident?

15. Почему kill -3 может быть опасен для логов?

16. Почему virtual threads лучше dumping to file/json?

17. Почему more threads не равно more throughput?

18. Почему low CPU + high latency часто значит waiting?

19. Почему thread dump не заменяет JFR?

20. Почему thread dump не доказывает root cause without metrics?

---

## Шпаргалка на 30 секунд

- Thread dump = snapshot threads, states, stacks, locks.

- Снимать series: 3 dumps с интервалом 5–10 секунд.

- Use `jcmd Thread.print -e -l`; for virtual threads use `Thread.dump_to_file -format=json`.

- `jstack -l` useful but unsupported/experimental in Oracle docs.

- State alone is not diagnosis; read stack and resource.

- RUNNABLE may be CPU or native socket/file wait.

- BLOCKED = monitor lock; ReentrantLock often WAITING/parking.

- Deadlock = cycle; pool exhaustion/starvation ≠ JVM deadlock.

- Group by thread name/state/top stack/business frame.

- Correlate with DB/HTTP pool metrics, logs, tracing, JFR, GC logs.

- Final output must name bottleneck, evidence, why/not deadlock, fix and prevention.

---

## Что почитать дальше

1. [Oracle Java 25 — `jcmd`](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jcmd.html)

   `Thread.print`, `Thread.dump_to_file`, `Thread.vthread_scheduler`, `Thread.vthread_pollers` and impact notes.

2. [Oracle Java 25 — `jstack`](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jstack.html)

   Classic stack trace tool; Oracle docs mark it experimental/unsupported.

3. [Oracle Java 25 — `Thread.State`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.State.html)

   Official definitions for `NEW`, `RUNNABLE`, `BLOCKED`, `WAITING`, `TIMED_WAITING`, `TERMINATED`.

4. [Oracle Java 25 — `Thread`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.html)

   Thread API, platform/virtual threads, interrupt/join basics.

5. [[04_Concurrency/Deadlock, Livelock, Starvation|Deadlock Livelock Starvation]]

   Для liveness-классификации.

6. [[04_Concurrency/ExecutorService|ExecutorService]]

   Для pool starvation, shutdown, queues.

7. [[04_Concurrency/Virtual Threads|Virtual Threads]]

   Для modern vthread dump/diagnostics.

8. [[05_JVM_Performance_Debug/JFR Basics|JFR Basics]]

   Для timeline, lock contention, socket IO and CPU correlation.

---

## Недостающие смежные темы

- [[04_Concurrency/Deadlock, Livelock, Starvation|Deadlock Livelock Starvation]]

- [[04_Concurrency/ExecutorService|ExecutorService]]

- [[04_Concurrency/Thread, Runnable, Callable, Future|Thread Runnable Callable Future]]

- [[04_Concurrency/Virtual Threads|Virtual Threads]]

- [[04_Concurrency/Locks and Atomics|Locks and Atomics]]

- ReentrantLock and Conditions

- [[04_Concurrency/CompletableFuture|CompletableFuture]]

- ForkJoinPool

- HikariCP Diagnostics

- HTTP Client Pooling

- [[05_JVM_Performance_Debug/JFR Basics|JFR Basics]]

- GC Logs Analysis

- [[12_Observability_Production/Observability Master Map|Kubernetes JVM Observability]]

- Production Incident Report

- Thread Naming

- Graceful Shutdown

---

## Критерии закрытия темы

- [ ] Могу объяснить thread dump за 60 секунд.

- [ ] Могу снять dump через `jcmd Thread.print -e -l`.

- [ ] Могу снять JSON dump через `Thread.dump_to_file`.

- [ ] Могу объяснить `jstack` и его limitations.

- [ ] Могу объяснить все Java thread states.

- [ ] Могу отличить RUNNABLE CPU от socket read.

- [ ] Могу найти monitor owner/waiters.

- [ ] Могу объяснить ReentrantLock/ownable synchronizers.

- [ ] Могу распознать deadlock.

- [ ] Могу отличить deadlock от starvation/pool exhaustion.

- [ ] Могу распознать executor starvation.

- [ ] Могу распознать DB/HTTP pool wait.

- [ ] Могу анализировать virtual thread dumps.

- [ ] Могу сопоставить high CPU OS TID с `nid`.

- [ ] Могу выполнить hands-on задачи 2, 4, 5, 6, 8, 10, 12.

- [ ] Могу ответить на 40+ вопросов выше без подглядывания.

---

## Самооценка

| Критерий | 0 | 1 | 2 | 3 | 4 | 5 |

|---|---:|---:|---:|---:|---:|---:|

| Dump acquisition | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| State/stack reading | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Locks/deadlocks | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Pool/resource starvation | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Virtual threads | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Incident conclusion | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Готов к Senior follow-up | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

---

## Связанные темы

- [[04_Concurrency/Deadlock, Livelock, Starvation|Deadlock Livelock Starvation]]

- [[04_Concurrency/ExecutorService|ExecutorService]]

- [[04_Concurrency/Thread, Runnable, Callable, Future|Thread Runnable Callable Future]]

- [[04_Concurrency/Virtual Threads|Virtual Threads]]

- [[04_Concurrency/Locks and Atomics|Locks and Atomics]]

- ReentrantLock and Conditions

- [[04_Concurrency/CompletableFuture|CompletableFuture]]

- ForkJoinPool

- HikariCP Diagnostics

- HTTP Client Pooling

- [[05_JVM_Performance_Debug/JFR Basics|JFR Basics]]

- GC Logs Analysis

- [[12_Observability_Production/Observability Master Map|Kubernetes JVM Observability]]

- Production Incident Report

- Thread Naming

- Graceful Shutdown
