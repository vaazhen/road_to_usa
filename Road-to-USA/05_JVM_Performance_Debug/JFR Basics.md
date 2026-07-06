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

# JFR Basics — тренажёр Senior-уровня

> Формат: **без готовых решений к вопросам**.

> Цель: понимать JFR не как “ещё один profiler”, а как встроенный low-overhead event recorder JVM: recordings, events, settings, templates, JMC, `jcmd`, `jfr` CLI, continuous recording, allocation/GC/thread/lock/IO profiling, custom events и production runbook.

---

## TL;DR

JFR — JDK Flight Recorder: встроенный в JVM механизм записи событий о JVM и приложении. Он пишет `.jfr` файл с events: GC, allocations, CPU samples, thread states, lock contention, exceptions, file/socket IO, class loading, compiler, safepoints, custom application events. Главная Senior-идея: JFR даёт timeline и correlation между симптомами, а не просто “top method”. Его можно держать постоянно с `default` settings или включать на короткое время с `profile`, потом смотреть через JDK Mission Control, `jfr summary/view/print` или tooling.

---

## Mental model

Представь самолётный чёрный ящик.

GC logs — это журнал работы двигателя: когда был GC, сколько длился, что изменилось в heap.

Heap dump — это фотография грузового отсека: что лежит в памяти прямо сейчас и кто что удерживает.

JFR — это чёрный ящик полёта: timeline событий, датчики, температура, высота, работа двигателя, действия пилотов, задержки, аллокации, блокировки, IO, exceptions и CPU samples.

JFR помогает ответить:

```text

Что происходило во времени вокруг incident-а?

```

а не только:

```text

Что лежит в heap сейчас?

```

Где метафора ломается: JFR не заменяет полноценный distributed tracing, logs, metrics, heap dump и CPU profiler. Он даёт JVM-local recording, который нужно коррелировать с application metrics, traces и logs.

---

## Как это работает внутри

### 1. Что такое JFR

JFR = event recording subsystem внутри JVM.

Он записывает события:

- JVM runtime;

- GC;

- allocations;

- threads;

- locks;

- safepoints;

- class loading;

- compiler/JIT;

- exceptions;

- file/socket IO;

- OS/JVM information;

- custom application events.

Запись хранится в `.jfr` binary format.

Senior-нюанс: JFR — это не внешний sampling profiler, который “подглядывает” снаружи. Он встроен в JVM и поэтому может видеть внутренние VM events, недоступные обычным profilers.

---

### 2. Event

JFR думает событиями.

Event имеет:

- timestamp;

- duration, если событие длительное;

- thread;

- stack trace, если включено;

- fields/payload;

- category;

- labels/metadata.

Примеры событий:

```text

jdk.GarbageCollection

jdk.GCPhasePause

jdk.ObjectAllocationInNewTLAB

jdk.ObjectAllocationOutsideTLAB

jdk.ExecutionSample

jdk.JavaMonitorEnter

jdk.ThreadPark

jdk.SocketRead

jdk.FileWrite

jdk.ExceptionThrown

```

Senior-нюанс: не все events включены всегда. Settings определяют enabled/threshold/period/stackTrace.

---

### 3. Recording

Recording — поток событий с настройками.

У recording есть:

- name;

- state;

- settings;

- duration;

- maxage;

- maxsize;

- disk/on-memory mode;

- destination file;

- dump/stop behavior.

Recording можно:

- start;

- check;

- dump;

- stop;

- configure.

---

### 4. Templates: default vs profile

В JDK есть templates:

- `default.jfc`;

- `profile.jfc`.

`default`:

- low overhead;

- минимальное влияние;

- годится для continuous recordings.

`profile`:

- больше событий/stack traces/detail;

- больше overhead;

- лучше для короткого расследования.

Senior-правило: always-on ring buffer → `default`; короткое deep investigation → `profile`.

---

### 5. Как запустить JFR при старте JVM

Пример continuous/default:

```bash

java \

  -XX:StartFlightRecording=name=always-on,settings=default,disk=true,maxage=30m,maxsize=256m,dumponexit=true,filename=/recordings/app.jfr \

  -jar app.jar

```

Пример short profile:

```bash

java \

  -XX:StartFlightRecording=name=profile,settings=profile,duration=60s,filename=/recordings/profile.jfr \

  -jar app.jar

```

Senior-нюанс: путь должен быть доступен контейнеру, а retention/size должны быть ограничены.

---

### 6. Как включить JFR на живом процессе через jcmd

Найти pid:

```bash

jcmd -l

```

Старт:

```bash

jcmd <pid> JFR.start name=profile settings=profile duration=2m filename=/tmp/profile-%p-%t.jfr

```

Проверить:

```bash

jcmd <pid> JFR.check

jcmd <pid> JFR.check name=profile verbose=true

```

Dump без остановки:

```bash

jcmd <pid> JFR.dump name=profile filename=/tmp/profile-dump-%p-%t.jfr

```

Остановить:

```bash

jcmd <pid> JFR.stop name=profile filename=/tmp/profile-final-%p-%t.jfr

```

Senior-нюанс: `JFR.dump` не останавливает recording; `JFR.stop` останавливает.

---

### 7. `jfr` CLI

`jfr` работает с `.jfr` files offline.

Команды:

```bash

jfr summary recording.jfr

jfr view hot-methods recording.jfr

jfr view allocation-by-class recording.jfr

jfr print --events jdk.GarbageCollection recording.jfr

jfr print --categories GC recording.jfr

jfr metadata recording.jfr

```

Зачем:

- быстро посмотреть файл без GUI;

- автоматизировать CI/incident scripts;

- вытащить конкретные events;

- сравнить summary до/после.

Senior-нюанс: JMC удобнее для интерактивного анализа, `jfr` CLI удобен для быстрых checks и automation.

---

### 8. JDK Mission Control

JMC — GUI для анализа `.jfr`.

Полезные разделы:

- Automated Analysis;

- Method Profiling;

- Memory / Allocations;

- Garbage Collections;

- Threads;

- Lock Instances;

- File I/O;

- Socket I/O;

- Exceptions;

- Class Loading;

- Environment;

- JVM Internals.

Senior-нюанс: Automated Analysis — хорошая стартовая точка, но не финальное заключение. Нужно проверять timeline и correlations.

---

### 9. Continuous recording / ring buffer

Always-on JFR обычно настраивают как rolling buffer:

```bash

maxage=30m

maxsize=256m

disk=true

```

Смысл:

- запись постоянно идёт;

- хранится последний временной интервал;

- при incident можно dump-нуть последние минуты;

- не надо воспроизводить проблему.

Senior-нюанс: continuous recording must have bounded disk/memory and clear dump/runbook.

---

### 10. Overhead

JFR designed for low overhead, но overhead зависит от settings:

- включённые events;

- stack traces;

- allocation events;

- method profiling frequency;

- thresholds;

- duration;

- event rate;

- disk I/O;

- custom events payload cost.

`default` обычно безопаснее для long-running production.

`profile` — на короткое окно.

Senior-нюанс: “JFR low overhead” не значит “можно включить всё навсегда”. Особенно опасны high-volume events with stack traces.

---

### 11. Allocation profiling

JFR events:

- `ObjectAllocationInNewTLAB`;

- `ObjectAllocationOutsideTLAB`;

- `ObjectAllocationSample`.

Что смотреть:

- allocation by class;

- allocation by stack trace;

- allocation pressure per thread;

- outside TLAB allocations;

- humongous/large arrays;

- allocation spikes around latency.

Senior-нюанс: JFR allocation profiling отвечает “кто создаёт объекты”, а heap dump отвечает “почему они всё ещё живы”.

---

### 12. GC analysis through JFR

JFR показывает:

- GC pauses;

- GC phases;

- heap summary before/after;

- GC configuration;

- allocation rate;

- promotion pressure;

- reference processing;

- safepoints;

- thread allocation.

Сравнение:

- GC logs точнее/подробнее для low-level GC text analysis;

- JFR лучше для timeline correlation with CPU/locks/IO/allocation.

Senior-ответ: использовать оба при сложном incident-е.

---

### 13. CPU / method profiling

JFR method profiling основан на sampling events.

Смотреть:

- hot methods;

- hot packages;

- stack traces;

- execution samples;

- native samples if configured/platform;

- wall-clock context through events.

Ограничения:

- sampling может пропустить rare methods;

- inlining affects stacks;

- safepoint bias historically matters less with async/profile tools, but still understand sampling limitations;

- CPU hot ≠ latency root cause always.

Senior-нюанс: JFR CPU profile хорош для production triage, но для deep CPU tuning иногда нужен async-profiler/perf.

---

### 14. Thread analysis

JFR может показать:

- thread start/end;

- thread sleep;

- park;

- monitor wait;

- thread states;

- virtual threads events in newer JDKs;

- thread dumps/context.

Useful for:

- blocked threads;

- executor starvation;

- too many threads;

- parking/locking patterns;

- virtual threads waiting on resources.

Senior-нюанс: JFR timeline помогает отличить “CPU busy” от “threads mostly parked/waiting”.

---

### 15. Lock contention

Key events:

- `JavaMonitorEnter`;

- `ThreadPark`;

- `JavaMonitorWait`.

Смотреть:

- blocked time;

- monitor class;

- stack trace where blocked;

- owner thread if available/contextual;

- frequency vs duration.

Senior-нюанс: lock contention в JFR часто полезнее single thread dump, потому что показывает over time and duration.

---

### 16. Exceptions

Events:

- `ExceptionThrown`;

- `ErrorThrown`.

Полезно для:

- exception storms;

- hidden retries;

- control-flow exceptions;

- failed parsing;

- ORM/framework exceptions;

- high cost stack trace creation.

Senior-ловушка: включение every exception with stack traces может быть high-volume. Используй осознанно.

---

### 17. File and Socket I/O

Events:

- `FileRead`;

- `FileWrite`;

- `SocketRead`;

- `SocketWrite`.

Смотреть:

- duration;

- bytes;

- host/address/port where available;

- stack traces;

- slow reads/writes;

- unexpected blocking I/O.

Senior-нюанс: JFR может помочь найти “почему request latency высокий”: не CPU, а socket read 2 секунды.

---

### 18. Safepoints

JFR показывает safepoint events.

Useful for:

- GC pauses;

- VM operations;

- biased/lock revocation old cases;

- thread dump/safepoint delays;

- code cache/compiler events.

Senior-нюанс: pause observed by app may not be just GC; safepoint synchronization and VM operations matter.

---

### 19. Class loading / compilation

Events:

- class loading/unloading;

- compiler/JIT compilation;

- code cache;

- deoptimization.

Useful for:

- startup analysis;

- warmup;

- classloader leaks suspicion;

- high class loading latency;

- JIT warmup impact;

- code cache pressure.

---

### 20. Custom JFR events

Можно создавать application-specific events:

```java

import jdk.jfr.Category;

import jdk.jfr.Event;

import jdk.jfr.Label;

import jdk.jfr.Name;



@Name("app.PaymentAttempt")

@Label("Payment Attempt")

@Category({"Application", "Payments"})

class PaymentAttemptEvent extends Event {

    @Label("Provider")

    String provider;



    @Label("Amount")

    long amountCents;



    @Label("Success")

    boolean success;

}

```

Использование:

```java

PaymentAttemptEvent event = new PaymentAttemptEvent();

event.provider = "stripe";

event.amountCents = 1000;

event.begin();

try {

    // payment call

    event.success = true;

} finally {

    event.end();

    event.commit();

}

```

Senior-нюанс: custom events дают low-overhead observability без спама логами, но payload не должен содержать secrets/PII без политики.

---

### 21. `shouldCommit`

Если сбор данных дорогой:

```java

MyEvent event = new MyEvent();



if (event.shouldCommit()) {

    event.expensiveField = expensiveCalculation();

    event.commit();

}

```

Senior-нюанс: `shouldCommit()` нужен, чтобы не платить за expensive payload, когда event disabled/filtered.

---

### 22. Thresholds

Events can have thresholds.

Example idea:

```text

record only SocketRead events longer than 20 ms

record only monitor enter longer than 10 ms

```

Плюсы:

- снижает volume;

- концентрируется на problematic events;

- подходит для production.

Минусы:

- можно пропустить high-frequency small-cost issue;

- thresholds надо подбирать под SLA.

---

### 23. Path to GC roots in JFR

`jcmd JFR.dump/start` имеет `path-to-gc-roots`.

Это полезно для memory leak investigation, но дорого:

- can cause pause;

- включать только при подозрении memory leak;

- лучше не делать always-on без причины.

Senior-нюанс: для обычного performance profile path-to-gc-roots не нужен.

---

### 24. JFR vs logs

Logs:

- текстовые;

- application-defined;

- хороши для business events/errors;

- могут быть шумными;

- difficult for high-frequency low-level JVM events.

JFR:

- structured binary events;

- timeline;

- low overhead;

- JVM-level visibility;

- не заменяет business audit logs.

Senior-ответ: logs для семантики, JFR для runtime timeline and profiling.

---

### 25. JFR vs metrics

Metrics:

- aggregated time series;

- alerting;

- low cardinality;

- great for “что пошло не так и когда”.

JFR:

- detailed event trace;

- stacks;

- per-event timing;

- better for root cause after alert.

Senior-ответ: metrics trigger, JFR explains.

---

### 26. JFR vs tracing

Distributed tracing:

- request path across services;

- spans;

- dependencies;

- propagation.

JFR:

- local JVM internals;

- object allocations;

- locks;

- GC;

- CPU samples;

- socket/file IO.

Senior-ответ: tracing tells which service/span is slow; JFR tells what the JVM was doing inside that service.

---

### 27. JFR vs heap dump

Heap dump:

- snapshot objects/references;

- retained size;

- path to roots;

- leak/retention.

JFR:

- events over time;

- allocation sites;

- GC timeline;

- thread/lock/IO/CPU.

Senior-ответ: heap dump = why alive; JFR = what happened over time/who allocated.

---

### 28. Production runbook

Basic production JFR runbook:

1. Confirm symptom and time window.

2. Check if always-on recording exists.

3. Dump last 10–30 minutes.

4. If not, start short `profile` recording for 1–5 minutes.

5. Keep file size bounded.

6. Copy `.jfr` securely.

7. Open in JMC.

8. Check automated analysis.

9. Correlate timeline: latency/GC/CPU/IO/locks/exceptions.

10. Save conclusions with evidence and timestamps.

11. Remove/expire files according to policy.

---

### 29. Kubernetes considerations

In containers:

- jcmd must run in same container/namespace or via tools image with permissions;

- file path must be writable;

- ephemeral filesystem may lose recordings;

- disk limits matter;

- mounted volume for recordings;

- PID may be 1;

- sidecar/debug container may not have JDK tools;

- security policy may block attach.

Senior-нюанс: build image with JDK tools or have operational debug path.

---

### 30. What to look for first in JMC

For unknown performance issue:

1. Automated Analysis score.

2. Time range around incident.

3. JVM information and flags.

4. CPU usage / method profiling.

5. GC pauses and allocation rate.

6. Thread states.

7. Lock contention.

8. File/socket IO.

9. Exceptions.

10. Safepoints.

11. Memory pressure.

12. Correlate with app logs/metrics.

---

### 31. Incident patterns

Common patterns JFR reveals:

- p99 spike caused by long GC pause;

- high allocation rate in JSON serialization;

- lock contention on shared cache;

- socket read waits from slow downstream;

- exception storm from retry loop;

- thread pool starvation/parking;

- file IO blocking request path;

- class loading/warmup at request time;

- CPU hot method in mapper/compression/encryption;

- virtual threads waiting on DB semaphore/pool.

---

### 32. Custom event governance

If adding custom JFR events:

- define stable event names;

- avoid PII/secrets;

- keep payload small;

- use categories/labels/units;

- use thresholds where needed;

- use `shouldCommit` for expensive fields;

- document event meaning;

- don't replace metrics/logs completely.

---

## Senior answer (30-60 секунд на собесе)

Собери ответ сам по этой структуре:

1. JFR — встроенный JVM event recorder.

2. Он пишет `.jfr` recordings с events: GC, allocations, CPU samples, threads, locks, IO, exceptions, custom events.

3. Его можно запускать на старте через `-XX:StartFlightRecording` или на live process через `jcmd JFR.start`.

4. `default.jfc` — low overhead/continuous; `profile.jfc` — больше данных/короткие расследования.

5. Анализировать можно через JDK Mission Control или `jfr summary/view/print`.

6. Отличить от heap dump/GC logs: JFR timeline/correlation, heap dump retention snapshot, GC logs detailed GC text.

7. Назвать risks: event volume, stack traces, sensitive data, disk retention, Kubernetes attach/path.

8. Назвать production workflow: always-on ring buffer + dump on incident + short profile recording when needed.

---

## Production case

Сценарий для самостоятельного разбора:

> В сервисе p99 latency вырос с 200ms до 3s. Метрики показывали, что CPU не упирается, GC pauses короткие, downstream по трассировке иногда медленный. Логи не давали ответа. Команда сняла JFR на 3 минуты `settings=profile`. В JMC видно, что большинство медленных request threads проводят время в `SocketRead`, а рядом есть exception storm от retry loop. Каждый failed downstream call создавал stack trace, логировал warn и немедленно retry без jitter.

Разбери сам:

1. Почему GC logs не объяснили incident?

2. Почему heap dump здесь не первый инструмент?

3. Какие JFR views открыть?

4. Как отличить CPU-bound от IO-wait?

5. Какие SocketRead events важны?

6. Как exceptions связаны с latency?

7. Какие stack traces искать?

8. Как JFR коррелировать с tracing?

9. Как исправить retry policy?

10. Какие custom events добавить?

11. Какие metrics/alerts добавить?

12. Какой runbook написать для следующего incident?

Ожидаемый Senior-вывод: JFR полезен именно как timeline/correlation tool, когда симптомы пересекают CPU, IO, exceptions, threads и GC.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **JFR — это event recorder, не просто CPU profiler**

   CPU samples — только одна часть. Главная сила — correlation of events.

2. **`default` и `profile` нужны для разных режимов**

   Always-on default, short investigation profile.

3. **JFR не заменяет heap dump**

   JFR покажет allocation sites и timeline, но retained graph/path to roots лучше искать в heap dump.

4. **JFR не заменяет distributed tracing**

   Он показывает JVM-local internals, а tracing показывает межсервисный путь request-а.

5. **Stack traces и high-volume events стоят денег**

   Нужно понимать thresholds, periods, throttling, event volume.

6. **`JFR.dump` не останавливает recording**

   Это удобно для continuous recordings.

7. **Path to GC roots в JFR дорогой**

   Включать только при memory leak подозрении.

8. **Custom events — production-grade альтернатива log spam**

   Но нужна governance: no secrets, small payload, stable names.

---

## Типичные ошибки и антипаттерны

### 1. Включить profile forever

```bash

-XX:StartFlightRecording=settings=profile,maxage=7d

```

Почему плохо:

- больше overhead;

- больше disk usage;

- слишком много событий;

- лучше default continuous + short profile.

---

### 2. Включить все события со stack traces

Почему плохо:

- event volume;

- overhead;

- huge files;

- noise;

- stack collection cost.

---

### 3. Считать JFR heap dump-ом

```text

"Сняли JFR, значит найдём retained size/path to roots"

```

Почему не так:

- JFR — timeline/events;

- retained graph анализ — heap dump/MAT;

- JFR может помочь понять allocation, но не заменить dominator tree.

---

### 4. Не ограничить maxage/maxsize

```bash

disk=true

```

без:

```bash

maxage=30m,maxsize=256m

```

Почему плохо:

- disk full;

- контейнер может умереть;

- incident из-за observability.

---

### 5. Не иметь writable path в container

```bash

filename=/tmp/profile.jfr

```

Почему риск:

- `/tmp` может быть small;

- файл потеряется при рестарте;

- security policy;

- нужен volume/runbook.

---

### 6. Игнорировать sensitive data в custom events

```java

event.jwt = token;

event.email = email;

event.payload = requestBody;

```

Почему плохо:

- JFR file becomes sensitive artifact;

- compliance/security incident;

- payload должен быть безопасным/минимальным.

---

### 7. Верить Automated Analysis без проверки

Почему плохо:

- heuristics;

- false positives;

- context matters;

- нужен timeline + stack traces + metrics correlation.

---

### 8. Путать allocation hotspot и leak

```text

JFR показал много allocations в ObjectMapper => memory leak

```

Почему неверно:

- high allocation может быть short-lived;

- leak = retained objects;

- нужен heap dump/old gen trend/path to roots.

---

### 9. Снимать слишком короткую запись

```bash

duration=5s

```

Почему плохо:

- можно пропустить incident;

- p99 редкий;

- нужен time window from metrics/traces.

---

### 10. Не синхронизировать время с логами/метриками

Почему плохо:

- сложно коррелировать;

- timezone/container clock/log timestamp mismatch;

- JFR timestamp надо сопоставлять с incident window.

---

## Практика руками

### Задача 1 — старт JFR при запуске JVM

Запусти приложение с:

```bash

-XX:StartFlightRecording=name=baseline,settings=default,duration=60s,filename=/tmp/baseline.jfr

```

Результат:

- файл создан;

- открыть в JMC;

- найти JVM info, threads, GC, CPU samples.

---

### Задача 2 — live recording через jcmd

На работающем процессе:

```bash

jcmd <pid> JFR.start name=profile settings=profile duration=2m filename=/tmp/profile-%p-%t.jfr

jcmd <pid> JFR.check

```

Результат:

- recording started;

- check output;

- файл после duration.

---

### Задача 3 — dump без stop

Запусти continuous recording.

Потом:

```bash

jcmd <pid> JFR.dump name=continuous filename=/tmp/dump-%p-%t.jfr

jcmd <pid> JFR.check name=continuous

```

Результат:

- dump created;

- recording still running;

- объяснить difference dump vs stop.

---

### Задача 4 — jfr CLI

Выполни:

```bash

jfr summary profile.jfr

jfr view hot-methods profile.jfr

jfr view allocation-by-class profile.jfr

jfr print --categories GC profile.jfr

```

Результат:

- понять CLI workflow;

- выписать top methods/classes;

- сравнить с JMC.

---

### Задача 5 — allocation profiling

Напиши endpoint/loop, который активно создаёт JSON/DTO/strings.

Сними JFR profile.

Результат:

- allocation by class;

- allocation stack trace;

- distinguish TLAB/outside TLAB;

- связать с GC frequency.

---

### Задача 6 — lock contention

Сделай 50 threads, которые конкурируют за один monitor/lock.

Сними JFR.

Результат:

- найти JavaMonitorEnter/ThreadPark;

- stack trace contention;

- duration;

- предложить fix.

---

### Задача 7 — socket/file IO

Смоделируй slow socket или file writes.

Сними JFR.

Результат:

- найти SocketRead/FileWrite;

- duration/bytes;

- stack trace;

- понять latency source.

---

### Задача 8 — exception storm

Сделай loop, который часто бросает/catches exception.

Сними JFR с exception events.

Результат:

- увидеть ExceptionThrown;

- stack traces;

- оценить volume;

- объяснить cost.

---

### Задача 9 — custom event

Создай custom JFR event `app.Operation`.

Поля:

- operationName;

- success;

- duration;

- size;

- errorType.

Результат:

- event виден в JMC;

- categories/labels работают;

- no PII;

- use `shouldCommit`.

---

### Задача 10 — continuous recording runbook

Составь JVM flag для always-on recording:

- default settings;

- maxage 30m;

- maxsize 256m;

- dumponexit;

- path in mounted volume.

Результат:

- готовый production snippet;

- risks and cleanup policy.

---

### Задача 11 — incident correlation

Возьми запись с GC + lock + IO.

Построй timeline:

- когда latency spike;

- что делал GC;

- что делали threads;

- были ли exceptions;

- были ли slow sockets;

- какой root cause.

Результат:

- short incident report.

---

### Задача 12 — JFR vs heap dump

Создай memory leak через static cache и high allocation loop.

Сними:

- JFR;

- heap dump.

Результат:

- JFR показывает allocation source;

- heap dump показывает retained owner;

- объяснить difference.

---

## Interview questions

1. Что такое JFR?

2. Чем JFR отличается от обычного profiler-а?

3. Что такое JFR event?

4. Какие поля есть у event?

5. Что такое recording?

6. Что такое `.jfr` файл?

7. Какие built-in events ты знаешь?

8. Что такое `default.jfc`?

9. Что такое `profile.jfc`?

10. Когда использовать default?

11. Когда использовать profile?

12. Как стартовать JFR при запуске JVM?

13. Как стартовать JFR на live process?

14. Что делает `jcmd JFR.start`?

15. Что делает `jcmd JFR.check`?

16. Что делает `jcmd JFR.dump`?

17. Что делает `jcmd JFR.stop`?

18. Чем dump отличается от stop?

19. Что делает `jfr summary`?

20. Что делает `jfr view`?

21. Что делает `jfr print`?

22. Что такое JDK Mission Control?

23. Какие JMC views открыть при latency issue?

24. Как JFR помогает с GC analysis?

25. Как JFR помогает с allocation profiling?

26. Как JFR помогает с lock contention?

27. Как JFR помогает с thread starvation?

28. Как JFR помогает с slow IO?

29. Как JFR помогает с exception storm?

30. Как JFR связан с virtual threads?

31. Чем JFR отличается от heap dump?

32. Чем JFR отличается от GC logs?

33. Чем JFR отличается от metrics?

34. Чем JFR отличается от tracing?

35. Что такое custom JFR event?

36. Зачем `Event.shouldCommit()`?

37. Что такое threshold setting?

38. Что такое period setting?

39. Что такое stackTrace setting?

40. Что такое throttle setting?

41. Почему stack traces повышают overhead?

42. Почему high-volume events опасны?

43. Почему path-to-gc-roots expensive?

44. Как сделать always-on recording безопасным?

45. Какие maxage/maxsize выбрать?

46. Какие Kubernetes проблемы при JFR?

47. Какие security risks у `.jfr` файла?

48. Как анализировать `.jfr` без GUI?

49. Когда JFR недостаточно?

50. Какой production runbook для p99 latency?

51. Как correlating JFR with logs/traces works?

52. Почему allocation hotspot не равен memory leak?

53. Почему CPU profile не всегда latency root cause?

54. Как понять, что bottleneck — IO, а не CPU?

55. Как доказать fix через before/after JFR?

---

## Follow-up вопросы с подвохом

1. Если JFR low overhead, можно ли включить все events навсегда?

2. Если в JFR high allocation by class, это точно leak?

3. Если GC pauses short, может ли p99 быть высоким из-за JVM?

4. Если CPU low, может ли JFR всё равно объяснить latency?

5. Если `JFR.dump` выполнен, recording остановилась?

6. Если `JFR.stop` без filename, данные сохранятся?

7. Если recording `duration=0s`, что это значит?

8. Если `disk=false`, можно ли dump-нуть recording later?

9. Почему path-to-gc-roots нельзя включать всегда?

10. Почему custom event с request body плохая идея?

11. Почему JMC Automated Analysis не финальный диагноз?

12. Почему `profile.jfc` лучше не держать always-on?

13. Почему `default.jfc` может быть недостаточно для rare lock issue?

14. Почему `jfr print --json` может быть огромным?

15. Почему JFR не заменяет metrics alerts?

16. Почему JFR не заменяет distributed tracing?

17. Почему heap dump нужен после JFR memory suspicion?

18. Почему async-profiler может быть лучше для deep CPU profiling?

19. Как JFR помогает найти retry storm?

20. Как понять, что JFR file captured wrong time window?

---

## Шпаргалка на 30 секунд

- JFR = встроенный JVM event recorder.

- Recording = поток событий, `.jfr` = binary файл записи.

- Events: GC, allocation, CPU samples, threads, locks, IO, exceptions, class loading, compiler, custom app events.

- `default.jfc` — low overhead/continuous; `profile.jfc` — short investigation.

- Live commands: `jcmd <pid> JFR.start/check/dump/stop`.

- Offline commands: `jfr summary/view/print/metadata`.

- GUI: JDK Mission Control.

- JFR timeline/correlation; heap dump retention snapshot; GC logs detailed GC text.

- Always-on recording должен иметь `maxage/maxsize`.

- Stack traces/high-volume events/path-to-gc-roots cost overhead.

- Custom events полезны, но no secrets/PII.

- Metrics alert, JFR explains.

---

## Что почитать дальше

1. [Oracle Java 25 — `jdk.jfr` package](https://docs.oracle.com/en/java/javase/25/docs/api/jdk.jfr/jdk/jfr/package-summary.html)

   API для events и управления Flight Recorder; events имеют timestamp, duration и payload; есть `shouldCommit`, settings, dynamic events.

2. [Oracle Java 25 — `jcmd` command / JFR commands](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jcmd.html)

   `JFR.start`, `JFR.check`, `JFR.dump`, `JFR.stop`, `JFR.configure`, settings `default.jfc`/`profile.jfc`, `maxage`, `maxsize`, `path-to-gc-roots`.

3. [Oracle Java 25 — `jfr` command](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jfr.html)

   Offline tools: `summary`, `view`, `print`, `metadata`, `configure`, `scrub`, `assemble`.

4. [JEP 328 — Flight Recorder](https://openjdk.org/jeps/328)

   Исторический JEP open-sourcing JFR in OpenJDK: goal — low-overhead data collection framework for troubleshooting Java applications and HotSpot JVM.

5. [OpenJDK — JDK Mission Control](https://openjdk.org/projects/jmc/)

   GUI/tooling для анализа JFR recordings.

6. [[05_JVM_Performance_Debug/Garbage Collection Overview|Garbage Collection Overview]]

   Для понимания GC events и allocation pressure.

7. [[05_JVM_Performance_Debug/Heap Dump Analysis|Heap Dump Analysis]]

   Для retained graph/path to roots after JFR points to memory issue.

8. GC Logs Analysis

   Для глубокого анализа GC pauses beyond JFR overview.

---

## Недостающие смежные темы

- [[05_JVM_Performance_Debug/Garbage Collection Overview|Garbage Collection Overview]]

- GC Logs Analysis

- [[05_JVM_Performance_Debug/Heap Dump Analysis|Heap Dump Analysis]]

- JFR Allocation Profiling

- JFR Custom Events

- JDK Mission Control

- [[05_JVM_Performance_Debug/Thread Dump Analysis|Thread Dump Analysis]]

- Lock Contention Profiling

- Safepoints

- [[04_Concurrency/Virtual Threads|Virtual Threads]]

- [[04_Concurrency/ExecutorService|ExecutorService]]

- [[04_Concurrency/CompletableFuture|CompletableFuture]]

- [[12_Observability_Production/Observability Master Map|Kubernetes JVM Observability]]

- Async Profiler

- Distributed Tracing vs JFR

- Production Profiling Runbook

---

## Критерии закрытия темы

- [ ] Могу объяснить JFR за 60 секунд.

- [ ] Могу объяснить event/recording/settings.

- [ ] Могу отличить default.jfc от profile.jfc.

- [ ] Могу стартовать JFR через JVM flag.

- [ ] Могу стартовать/check/dump/stop JFR через jcmd.

- [ ] Могу использовать `jfr summary/view/print`.

- [ ] Могу открыть запись в JMC и пройти основные tabs.

- [ ] Могу объяснить JFR vs heap dump vs GC logs.

- [ ] Могу найти allocation hot spots.

- [ ] Могу найти lock contention/slow IO/exception storm.

- [ ] Могу написать custom event.

- [ ] Могу составить production always-on runbook.

- [ ] Могу выполнить hands-on задачи 2, 3, 4, 5, 6, 9, 11.

- [ ] Могу ответить на 40+ вопросов выше без подглядывания.

---

## Самооценка

| Критерий | 0 | 1 | 2 | 3 | 4 | 5 |

|---|---:|---:|---:|---:|---:|---:|

| JFR mental model | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| jcmd / jfr CLI | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| JMC workflow | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Allocation/GC/threads/locks/IO | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Custom events | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Production runbook | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Готов к Senior follow-up | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

---

## Связанные темы

- [[05_JVM_Performance_Debug/Garbage Collection Overview|Garbage Collection Overview]]

- GC Logs Analysis

- [[05_JVM_Performance_Debug/Heap Dump Analysis|Heap Dump Analysis]]

- JFR Allocation Profiling

- JFR Custom Events

- JDK Mission Control

- [[05_JVM_Performance_Debug/Thread Dump Analysis|Thread Dump Analysis]]

- Lock Contention Profiling

- Safepoints

- [[04_Concurrency/Virtual Threads|Virtual Threads]]

- [[04_Concurrency/ExecutorService|ExecutorService]]

- [[04_Concurrency/CompletableFuture|CompletableFuture]]

- [[12_Observability_Production/Observability Master Map|Kubernetes JVM Observability]]

- Async Profiler

- Distributed Tracing vs JFR

- Production Profiling Runbook
