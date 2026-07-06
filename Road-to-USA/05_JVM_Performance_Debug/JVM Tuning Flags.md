---
type: skill
area: JVM
level: senior
status: weak
current_score: 1
target_score: 3
priority: P1
review: 2026-07-03
tags:
  - senior
  - java-backend
  - jvm
related:
---

---

# JVM Tuning Flags — тренажёр Senior-уровня

> Формат: **без готовых решений к вопросам**.

> Цель: понимать JVM flags не как “магический набор для ускорения”, а как controlled production configuration: memory budget, GC policy, JIT/code cache, diagnostics, containers, observability, startup/warmup, crash/OOM handling и rollback. Senior должен уметь объяснить, **зачем каждый флаг**, какой симптом он решает, как измерить эффект и когда флаг нельзя трогать.

---

## TL;DR

JVM tuning starts from SLA and measurements, not from copying flags. Baseline для backend обычно включает: heap sizing (`-Xms`, `-Xmx` или `MaxRAMPercentage`), collector choice if needed (`UseG1GC`/`UseZGC`), GC logs (`-Xlog:gc*`), OOM dumps (`HeapDumpOnOutOfMemoryError`), JFR always-on или runbook, container headroom, direct/metaspace/code cache awareness. Dangerous area: фиксировать young gen для G1, тащить legacy CMS flags, ставить `-Xmx` почти равным container limit, включать heavy diagnostics forever, менять JIT/GC internals без load test.

---

## Mental model

JVM flags — это панель управления самолётом, а не набор “чит-кодов”.

Есть флаги:

- **baseline** — задают ожидаемые границы процесса;

- **diagnostic** — помогают увидеть, что происходит;

- **tuning** — меняют поведение GC/JIT/runtime;

- **experimental/diagnostic unlocked** — для лаборатории и точечных случаев;

- **legacy/obsolete/removed** — опасны при миграции;

- **incident flags** — включаются временно для расследования.

Senior не говорит:

```text

Поставь вот эти 40 флагов, будет быстрее.

```

Senior говорит:

```text

Сначала формулируем SLA и bottleneck, включаем observability, строим memory budget, меняем один параметр за раз, проверяем load test и имеем rollback.

```

Где метафора ломается: некоторые флаги взаимодействуют. Например, `-Xmx`, `MaxRAMPercentage`, compressed oops, GC region size, container limit, direct memory и thread stacks влияют на один общий process memory budget.

---

## Основной принцип

Любой tuning flag должен иметь карточку:

```text

Flag:

Зачем:

Какой симптом:

Как измерить до:

Как измерить после:

Побочный эффект:

Rollback:

Владелец:

```

Если ты не можешь заполнить эту карточку — флаг не готов для production.

---

## Категории JVM options

### 1. Standard options

Обычно поддерживаются всеми JVM implementations:

```bash

-classpath / -cp

--module-path

--add-opens

--add-exports

-Dkey=value

-jar

-version

```

Используются для:

- classpath/modules;

- system properties;

- запуск приложения;

- JPMS access.

Senior-нюанс: `--add-opens` и `--add-exports` часто являются workaround для reflection/JPMS, а не performance tuning.

---

### 2. Extra options `-X`

`-X` options специфичны для HotSpot, не гарантированы всеми JVM implementations:

```bash

-Xms

-Xmx

-Xss

-Xlog

-Xint

-Xmixed

-Xcomp

```

Senior-нюанс: `-X` уже не “portable standard”, но многие опции практически привычны в HotSpot production.

---

### 3. Advanced options `-XX`

`-XX` flags управляют runtime/GC/JIT/serviceability behavior.

Формы:

```bash

-XX:+UseG1GC

-XX:-TieredCompilation

-XX:MaxGCPauseMillis=200

-XX:MaxRAMPercentage=70

```

Boolean flags:

```bash

-XX:+OptionName

-XX:-OptionName

```

Flags with values:

```bash

-XX:OptionName=value

```

Senior-нюанс: advanced flags не для casual use. Они могут быть unsupported, deprecated, obsolete или removed в новых JDK.

---

## Baseline backend flags

### 1. Minimal production baseline

Пример skeleton, не копировать слепо:

```bash

java \

  -XX:+UseG1GC \

  -Xms2g \

  -Xmx2g \

  -XX:MaxGCPauseMillis=200 \

  -Xlog:gc*,gc+heap=info:file=/logs/gc.log:time,uptime,level,tags:filecount=5,filesize=100m \

  -XX:+HeapDumpOnOutOfMemoryError \

  -XX:HeapDumpPath=/dumps \

  -XX:ErrorFile=/dumps/hs_err_pid%p.log \

  -XX:StartFlightRecording=name=always-on,settings=default,disk=true,maxage=30m,maxsize=256m,dumponexit=true,filename=/recordings/app.jfr \

  -jar app.jar

```

Что обязательно проверить:

- container memory limit;

- disk space for logs/dumps/JFR;

- sensitive data policy;

- GC choice;

- direct memory;

- metaspace;

- thread stack;

- code cache;

- readiness/warmup;

- rollback.

---

### 2. Container-friendly baseline

В containers часто лучше думать через memory budget.

Вариант fixed heap:

```bash

-Xms1500m

-Xmx1500m

```

Вариант percentage-based:

```bash

-XX:InitialRAMPercentage=50

-XX:MaxRAMPercentage=65

```

Rule of thumb:

```text

container limit

- heap

- metaspace

- direct memory

- code cache

- thread stacks

- native/JIT/GC overhead

= headroom

```

Senior-нюанс: `-Xmx` не должен съедать весь container memory limit.

---

## Memory flags

### 1. `-Xms` and `-Xmx`

```bash

-Xms2g

-Xmx2g

```

`-Xms` — initial heap size.

`-Xmx` — maximum heap size.

Почему часто ставят equal:

- меньше heap resizing;

- стабильнее latency;

- проще capacity planning;

- меньше runtime surprises.

Минусы:

- больше committed memory с начала;

- slower startup with pretouch;

- меньше elasticity.

Senior-нюанс: fixed heap хорош для stable backend service, но не универсален для маленьких/serverless/elastic workloads.

---

### 2. `MaxRAMPercentage`

```bash

-XX:MaxRAMPercentage=70

```

Задаёт percentage of available memory, используемый для heap sizing heuristics.

Useful:

- container deployments;

- разные memory limits для разных environments;

- шаблонизация.

Risk:

- heap может стать слишком большим для non-heap/native headroom;

- compressed oops threshold can be affected;

- small containers need special validation.

Related:

```bash

-XX:InitialRAMPercentage=50

-XX:MinRAMPercentage=50

```

Senior-нюанс: percentage удобен, но всё равно нужен explicit memory budget.

---

### 3. `-Xss`

```bash

-Xss512k

-Xss1m

```

Thread stack size.

Влияет на:

- максимальную глубину call stack;

- native memory per platform thread;

- ability to create many threads.

Too small:

```text

StackOverflowError

```

Too large:

```text

unable to create native thread / native memory pressure

```

Senior-нюанс: в platform-thread-heavy приложениях `-Xss` materially affects memory budget.

---

### 4. Metaspace flags

```bash

-XX:MetaspaceSize=256m

-XX:MaxMetaspaceSize=512m

-XX:CompressedClassSpaceSize=256m

```

`MetaspaceSize` — threshold influencing class metadata GC trigger, not strict initial committed metaspace.

`MaxMetaspaceSize` — upper cap.

Use cases:

- catching classloader leaks earlier;

- bounding process memory;

- debugging generated class explosion.

Risk:

- too small cap causes premature `OutOfMemoryError: Metaspace`;

- fixing via higher cap may hide classloader leak.

Senior-нюанс: Metaspace OOM обычно расследуется через classloader stats/heap dump/NMT, не просто `MaxMetaspaceSize++`.

---

### 5. Direct memory flags

```bash

-XX:MaxDirectMemorySize=512m

```

Controls total size of NIO direct-buffer allocations.

Use cases:

- Netty;

- NIO;

- off-heap buffers;

- high-throughput IO.

Risk:

- too small → `OutOfMemoryError: Direct buffer memory`;

- too large → container OOMKill if no headroom;

- heap dump won’t show full native memory.

Senior-нюанс: direct memory must be in container memory budget.

---

### 6. Code cache flags

```bash

-XX:ReservedCodeCacheSize=256m

-XX:+SegmentedCodeCache

```

Code cache stores JIT-compiled native code.

Symptoms:

```text

CodeCache is full. Compiler has been disabled.

```

Diagnostics:

```bash

jcmd <pid> Compiler.codecache

jcmd <pid> Compiler.CodeHeap_Analytics

```

Senior-нюанс: code cache full can hurt performance while heap/GC look normal.

---

### 7. `AlwaysPreTouch`

```bash

-XX:+AlwaysPreTouch

```

Forces JVM to touch heap pages at startup.

Pros:

- moves memory commitment cost to startup;

- more predictable runtime latency;

- detects memory availability early.

Cons:

- slower startup;

- bad for serverless/cold-start sensitive apps;

- large heap startup cost.

Senior-нюанс: good for stable services; questionable for fast-scaling/cold-start workloads.

---

## GC flags

### 1. Collector choice

Common:

```bash

-XX:+UseG1GC

-XX:+UseZGC

-XX:+UseParallelGC

-XX:+UseSerialGC

```

Rough map:

- G1 — balanced default backend choice;

- ZGC — low-latency, large heaps, strict p99/p999;

- Parallel — throughput/batch;

- Serial — small apps/tools.

Senior-нюанс: collector choice follows workload/SLA, not trend.

---

### 2. G1 pause target

```bash

-XX:MaxGCPauseMillis=200

```

This is target, not guarantee.

Lower value:

- shorter target pauses;

- smaller young gen;

- more frequent GC;

- more overhead.

Higher value:

- less frequent GC;

- more throughput;

- potentially longer pauses.

Senior-нюанс: setting `MaxGCPauseMillis=20` without capacity/workload evidence usually creates GC pressure, not miracle latency.

---

### 3. Do not fix G1 young gen blindly

Avoid for G1 unless specific diagnosis:

```bash

-Xmn

-XX:NewRatio=...

```

Почему:

- G1 uses young gen sizing to meet pause target;

- fixed young gen can disable pause-time control;

- legacy tuning from Parallel/CMS can hurt G1.

Senior-нюанс: при migration to G1 usually remove old GC flags and start with heap size + pause target.

---

### 4. Region size

```bash

-XX:G1HeapRegionSize=16m

```

Use only with diagnosis:

- humongous object threshold;

- region metadata overhead;

- heap size/region count;

- GC log evidence.

Trade-off:

- larger region size may reduce humongous count;

- worse granularity;

- potentially more wasted space.

Senior-нюанс: do not touch region size before reading GC logs/JFR allocation profile.

---

### 5. IHOP

```bash

-XX:InitiatingHeapOccupancyPercent=30

-XX:-G1UseAdaptiveIHOP

```

Controls when G1 starts concurrent marking.

Use cases:

- marking starts too late;

- Full GC/evacuation failure due old occupancy;

- adaptive IHOP not coping with workload spikes.

Risk:

- too early marking → more concurrent overhead;

- too late → Full GC risk;

- manual value stale when workload changes.

Senior-нюанс: use after log evidence, not as default cargo-cult.

---

### 6. String deduplication

```bash

-XX:+UseStringDeduplication

```

G1 feature that can reduce duplicate string memory.

Good when:

- many duplicate strings;

- heap dump/MAT duplicate strings confirms;

- memory saving > CPU overhead.

Risk:

- extra CPU;

- queues/ref processing;

- not a substitute for domain dedup/better parsing/cache design.

Senior-нюанс: validate with heap dump/JFR, not guess.

---

### 7. Explicit GC behavior

```bash

-XX:+DisableExplicitGC

```

Disables `System.gc()` requests.

Alternative for some collectors:

```bash

-XX:+ExplicitGCInvokesConcurrent

```

Use cases:

- libraries accidentally call `System.gc()`;

- latency spikes from explicit Full GC.

Risk:

- some apps rely on explicit GC for direct/mapped cleanup patterns;

- hiding the symptom may not fix root cause.

Senior-нюанс: first prove explicit GC cause in GC logs.

---

### 8. GC logging

Modern unified logging:

```bash

-Xlog:gc*:file=/logs/gc.log:time,uptime,level,tags:filecount=5,filesize=100m

```

More detail:

```bash

-Xlog:gc*,gc+heap=info,gc+phases=debug:file=/logs/gc.log:time,uptime,level,tags:filecount=5,filesize=100m

```

Useful tags:

```text

gc

gc+heap

gc+phases

gc+ergo

gc+age

gc+humongous

safepoint

```

Senior-нюанс: GC logs are baseline observability, not optional in serious JVM services.

---

## JIT / compiler flags

### 1. Tiered compilation

```bash

-XX:+TieredCompilation

```

Enabled by default in modern HotSpot.

Do not disable casually:

```bash

-XX:-TieredCompilation

```

Effects:

- changes warmup;

- changes C1/C2 pipeline;

- affects code cache segmentation;

- can hurt peak/startup.

Senior-нюанс: tune only with JFR/PrintCompilation/JMH/load test evidence.

---

### 2. `TieredStopAtLevel`

```bash

-XX:TieredStopAtLevel=1

```

Use cases:

- reduce startup compilation cost;

- short-lived processes;

- experiments.

Trade-off:

- worse peak performance;

- C2 optimizations missing;

- throughput may suffer.

Senior-нюанс: useful for startup/cold-start experiments, not general backend performance fix.

---

### 3. Compilation diagnostics

```bash

-XX:+PrintCompilation

-XX:+UnlockDiagnosticVMOptions -XX:+PrintInlining

-XX:+UnlockDiagnosticVMOptions -XX:+LogCompilation -XX:LogFile=hotspot.log

```

Use for:

- warmup analysis;

- inlining decisions;

- deoptimization suspicion;

- JITWatch.

Risk:

- noisy logs;

- overhead/volume;

- diagnostic only.

---

### 4. Compiler threads

```bash

-XX:CICompilerCount=2

```

Potential use:

- container CPU limits;

- warmup compile backlog;

- CPU contention with app.

Diagnostics:

```bash

jcmd <pid> Compiler.queue

jcmd <pid> Compiler.memory

```

Senior-нюанс: changing compiler threads can improve or worsen warmup depending on CPU budget.

---

### 5. `-Xint`, `-Xcomp`, `-Xmixed`

```bash

-Xmixed

-Xint

-Xcomp

```

- `-Xmixed` default;

- `-Xint` disables JIT, diagnostic only;

- `-Xcomp` testing mode for compilers, not production.

Senior-нюанс: `-Xint` changing behavior can indicate timing/JIT/race differences, not automatically a JVM bug.

---

## Diagnostics / observability flags

### 1. Heap dump on OOME

```bash

-XX:+HeapDumpOnOutOfMemoryError

-XX:HeapDumpPath=/dumps

```

Use:

- postmortem heap leak analysis.

Risks:

- huge files;

- sensitive data;

- disk full;

- slow dump;

- path must exist and be writable.

Senior-нюанс: in Kubernetes use mounted volume and retention policy.

---

### 2. Error file

```bash

-XX:ErrorFile=/dumps/hs_err_pid%p.log

```

Creates fatal error log for JVM crashes.

Useful for:

- SIGSEGV;

- JVM fatal error;

- native crash;

- compiler/VM bug suspicion;

- JNI issues.

Senior-нюанс: `hs_err` is one of the first files to inspect after JVM crash.

---

### 3. JFR at startup

```bash

-XX:StartFlightRecording=name=always-on,settings=default,disk=true,maxage=30m,maxsize=256m,dumponexit=true,filename=/recordings/app.jfr

```

Use:

- always-on ring buffer;

- incident postmortem;

- allocation/GC/thread/lock/IO/cpu correlation.

Risk:

- disk/retention;

- sensitive data in custom events;

- profile settings overhead if misused.

Senior-нюанс: `default` for continuous, `profile` for short investigation.

---

### 4. Native Memory Tracking

```bash

-XX:NativeMemoryTracking=summary

```

or:

```bash

-XX:NativeMemoryTracking=detail

```

Access:

```bash

jcmd <pid> VM.native_memory summary

jcmd <pid> VM.native_memory baseline

jcmd <pid> VM.native_memory summary.diff

```

Use:

- native memory leaks;

- container OOMKill with stable heap;

- metaspace/code/thread/direct categories.

Risk:

- overhead;

- only tracks JVM/HotSpot memory, not all third-party native allocations.

Senior-нюанс: NMT must be enabled at startup.

---

### 5. Print flags

```bash

-XX:+PrintFlagsFinal

```

Useful:

- verify actual JVM ergonomics;

- confirm defaults;

- see overridden flags;

- debug container sizing.

Example:

```bash

java -XX:+PrintFlagsFinal -version | grep -E "MaxHeapSize|MaxRAMPercentage|UseG1GC"

```

Senior-нюанс: always verify effective flags, not just deployment YAML.

---

### 6. Unified logging beyond GC

Examples:

```bash

-Xlog:safepoint:file=/logs/safepoint.log:time,uptime,level,tags

-Xlog:class+load=info:file=/logs/classes.log:time,uptime,level,tags

-Xlog:codecache=debug:file=/logs/codecache.log:time,uptime,level,tags

```

Use temporarily for:

- safepoint pauses;

- class loading conflicts;

- code cache pressure;

- GC phases.

Risk:

- log volume;

- overhead;

- disk pressure.

Senior-нюанс: use targeted logging, not `-Xlog:all=trace` in production.

---

## Startup / warmup flags

### 1. CDS / AppCDS / AOT cache

Depending on JDK version/features:

```bash

-Xshare:on

-Xshare:auto

-XX:SharedArchiveFile=app.jsa

```

Use cases:

- startup improvement;

- class loading/linking reduction;

- memory sharing.

Risk:

- build/runtime classpath mismatch;

- operational complexity;

- not replacement for C2 peak warmup.

Senior-нюанс: CDS helps startup/class metadata loading, not magically all hot code optimization.

---

### 2. `TieredStopAtLevel=1` for cold start experiments

```bash

-XX:TieredStopAtLevel=1

```

Use:

- reduce C2 compilation cost for short-lived apps;

- lower startup jitter.

Risk:

- worse steady-state performance;

- can hurt backend throughput.

Senior-нюанс: evaluate first-request and steady-state separately.

---

## Flags to avoid / legacy traps

### 1. CMS flags

Avoid in modern JDK:

```bash

-XX:+UseConcMarkSweepGC

-XX:CMSInitiatingOccupancyFraction=...

```

CMS was removed in modern JDKs.

Senior-нюанс: old CMS tuning copied into Java 17/21/25 configs is a migration smell.

---

### 2. PermGen flags

Old:

```bash

-XX:PermSize=...

-XX:MaxPermSize=...

```

Modern Java uses Metaspace.

Use:

```bash

-XX:MaxMetaspaceSize=...

```

Senior-нюанс: answering “increase PermGen” for Java 21+ is outdated.

---

### 3. Fixed young gen with G1

Avoid as default:

```bash

-Xmn

-XX:NewRatio=...

```

Reason:

- interferes with G1 adaptive young sizing;

- disables/weakens pause target control.

---

### 4. Huge diagnostic flags always-on

Avoid:

```bash

-Xlog:all=trace

-XX:+PrintCompilation

-XX:+PrintInlining

settings=profile forever

NativeMemoryTracking=detail forever

```

Unless:

- specific measured need;

- bounded output;

- overhead accepted;

- owner/runbook exists.

---

### 5. Random `UnlockExperimentalVMOptions`

```bash

-XX:+UnlockExperimentalVMOptions

```

Senior-нюанс: unlocking experimental options is not tuning by itself. It widens the blast radius.

---

## Production flag sets

### 1. Stable API service — G1 baseline

Example to adapt:

```bash

JAVA_TOOL_OPTIONS="

  -XX:+UseG1GC

  -Xms2g

  -Xmx2g

  -XX:MaxGCPauseMillis=200

  -Xlog:gc*:file=/logs/gc.log:time,uptime,level,tags:filecount=5,filesize=100m

  -XX:+HeapDumpOnOutOfMemoryError

  -XX:HeapDumpPath=/dumps

  -XX:ErrorFile=/dumps/hs_err_pid%p.log

  -XX:StartFlightRecording=name=always-on,settings=default,disk=true,maxage=30m,maxsize=256m,dumponexit=true,filename=/recordings/app.jfr

"

```

Validate:

- memory limit;

- pod volume;

- GC pause SLA;

- p99;

- throughput;

- heap after GC;

- old occupancy;

- direct/metaspace.

---

### 2. Container percentage baseline

```bash

JAVA_TOOL_OPTIONS="

  -XX:+UseG1GC

  -XX:InitialRAMPercentage=50

  -XX:MaxRAMPercentage=65

  -XX:MaxGCPauseMillis=200

  -Xlog:gc*:file=/logs/gc.log:time,uptime,level,tags:filecount=5,filesize=100m

  -XX:+HeapDumpOnOutOfMemoryError

  -XX:HeapDumpPath=/dumps

"

```

Validate:

- actual MaxHeapSize via `PrintFlagsFinal`;

- non-heap headroom;

- compressed oops;

- direct buffers;

- thread count.

---

### 3. Low-latency service experiment — ZGC

```bash

JAVA_TOOL_OPTIONS="

  -XX:+UseZGC

  -Xms4g

  -Xmx4g

  -Xlog:gc*:file=/logs/gc.log:time,uptime,level,tags:filecount=5,filesize=100m

  -XX:StartFlightRecording=name=always-on,settings=default,disk=true,maxage=30m,maxsize=256m,filename=/recordings/app.jfr

"

```

Validate:

- p99/p999;

- CPU overhead;

- memory headroom;

- allocation rate;

- throughput regression;

- JDK/version support.

---

### 4. Batch throughput experiment — Parallel GC

```bash

JAVA_TOOL_OPTIONS="

  -XX:+UseParallelGC

  -Xms8g

  -Xmx8g

  -Xlog:gc*:file=/logs/gc.log:time,uptime,level,tags:filecount=5,filesize=100m

"

```

Validate:

- total job time;

- GC overhead;

- pause tolerance;

- CPU utilization.

---

## Tuning workflow

### 1. Before tuning

Answer:

1. What is the SLA?

2. Is problem latency, throughput, memory, startup, CPU, OOM?

3. Is it JVM or downstream/DB/lock/network?

4. Do we have GC logs?

5. Do we have JFR?

6. Do we know heap after GC?

7. Do we know allocation rate?

8. Do we know native memory?

9. Is container memory budget valid?

10. Can we reproduce in load test?

---

### 2. Change one thing at a time

Bad:

```text

Changed heap, GC, pause target, code cache, direct memory and thread stacks in one release.

```

Good:

```text

Baseline -> change one flag -> load test -> compare -> rollback/keep.

```

Senior-нюанс: JVM tuning is experimental control, not superstition.

---

### 3. Before/after metrics

Collect:

- p50/p95/p99/p999 latency;

- throughput;

- CPU user/system;

- RSS/container memory;

- heap used after GC;

- allocation rate;

- GC pause count/duration;

- Full GC count;

- direct memory;

- metaspace;

- code cache;

- thread count;

- error rate;

- downstream latency.

---

### 4. Rollback plan

Every tuning change needs:

- previous flag set;

- deployment toggle;

- metrics threshold for rollback;

- owner;

- observation window;

- incident note.

---

## Senior answer (30-60 секунд на собесе)

Собери ответ сам по этой структуре:

1. JVM tuning starts from SLA and measurements, not random flags.

2. Baseline: heap sizing, collector choice, GC logs, OOM dump, JFR, container headroom.

3. Memory flags: `Xms/Xmx`, `MaxRAMPercentage`, `Xss`, direct memory, metaspace, code cache.

4. GC flags: collector, `MaxGCPauseMillis`, avoid fixed young gen with G1, GC logging.

5. JIT flags: tiered compilation, code cache, diagnostics only when needed.

6. Diagnostics: JFR, NMT, heap dumps, `jcmd`, PrintFlagsFinal.

7. Avoid legacy flags: CMS, PermGen, cargo-cult G1 internals.

8. Change one flag at a time and validate with load test/metrics.

---

## Production case

Сценарий для самостоятельного разбора:

> Команда скопировала “production JVM flags” из старого Java 8 сервиса в Java 21 контейнер. Там были CMS flags, `-Xmn`, `NewRatio`, `MaxPermSize`, `UseConcMarkSweepGC`, `Xmx` почти равный pod memory limit и `PrintGCDetails`. После деплоя часть флагов игнорировалась/ломала старт, G1 не мог нормально управлять young gen, pod иногда OOMKilled, а GC logs были не в unified format. Latency ухудшилась.

Разбери сам:

1. Какие флаги legacy/removed/obsolete?

2. Почему CMS flags не подходят modern JDK?

3. Почему `MaxPermSize` устарел?

4. Почему `-Xmn` вреден для G1 pause control?

5. Почему `Xmx ≈ container limit` опасен?

6. Как переписать baseline для Java 21/25?

7. Какие GC logs включить?

8. Как проверить effective flags?

9. Какие metrics собрать before/after?

10. Какой rollback plan?

11. Какой PR review checklist добавить?

12. Как документировать каждый flag?

Ожидаемый Senior-вывод: JVM flags должны соответствовать JDK version, collector, container budget and workload, а не наследоваться как священный текст.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **Flags are contracts with production behavior**

   Каждый флаг имеет owner, rationale, metric and rollback.

2. **Heap is not process memory**

   `Xmx` должен оставлять headroom для metaspace/direct/code/stacks/native.

3. **G1 tuning начинается с малого**

   Heap size + pause target + logs. Не фиксировать young gen без доказательства.

4. **Diagnostics тоже имеют overhead**

   JFR profile, PrintInlining, NMT detail, heavy Xlog can hurt.

5. **JDK version matters**

   CMS/PermGen/old GC logging flags не переносятся в Java 17/21/25 как есть.

6. **Effective flags надо проверять**

   Deployment config может не совпадать с real JVM ergonomics.

7. **`MaxGCPauseMillis` is not SLA**

   Это goal, а не guarantee.

8. **One flag at a time**

   Иначе ты не знаешь, что реально помогло или навредило.

---

## Типичные ошибки и антипаттерны

### 1. Cargo-cult flag wall

```bash

-XX:+UseG1GC -XX:+UseStringDeduplication -XX:+AlwaysPreTouch \

-XX:G1HeapRegionSize=16m -XX:InitiatingHeapOccupancyPercent=30 \

-XX:+UnlockExperimentalVMOptions ...

```

Почему плохо:

- no rationale;

- unknown interactions;

- hard rollback;

- impossible before/after attribution.

---

### 2. Heap equals container

```bash

limits.memory=2Gi

-Xmx2g

```

Почему плохо:

- metaspace;

- direct memory;

- code cache;

- thread stacks;

- GC/JIT/native overhead;

- OOMKill risk.

---

### 3. Fixed young gen with G1

```bash

-Xmn1g

```

Почему плохо:

- G1 loses main pause-time control mechanism;

- copied from old Parallel/CMS tuning;

- can increase pause spikes.

---

### 4. Heavy diagnostics forever

```bash

-XX:+PrintCompilation

-XX:+PrintInlining

-Xlog:all=trace

```

Почему плохо:

- log volume;

- CPU overhead;

- disk pressure;

- not baseline.

---

### 5. No GC logs

Почему плохо:

- no evidence for GC incidents;

- impossible to diagnose Full GC/humongous/evacuation;

- production blind spot.

---

### 6. No heap dump path

```bash

-XX:+HeapDumpOnOutOfMemoryError

```

without valid volume/path.

Почему плохо:

- dump goes to wrong place;

- disk full;

- file lost after pod restart;

- no postmortem.

---

### 7. `DisableExplicitGC` without proof

```bash

-XX:+DisableExplicitGC

```

Почему риск:

- may hide library behavior;

- direct/mapped cleanup patterns;

- prove `System.gc()` first with logs.

---

### 8. Tuning for average latency

Почему плохо:

- GC and JIT issues often p99/p999;

- average hides spikes;

- tune to SLA percentile.

---

### 9. Copy Java 8 flags into Java 25

Почему плохо:

- removed/obsolete flags;

- default collector changed;

- container ergonomics changed;

- logging changed;

- CMS/PermGen gone.

---

### 10. No rollback plan

Почему плохо:

- tuning can worsen incidents;

- rollback must be immediate and documented;

- flags should be config-driven.

---

## Практика руками

### Задача 1 — effective flags

Запусти:

```bash

java -XX:+PrintFlagsFinal -version | grep -E "UseG1GC|MaxHeapSize|InitialHeapSize|MaxRAMPercentage|UseCompressedOops|ReservedCodeCacheSize"

```

Результат:

- увидеть defaults;

- понять ergonomics;

- сравнить with/without `-Xmx`.

---

### Задача 2 — container heap sizing

В container memory limit 1GB сравни:

```bash

-Xmx800m

-XX:MaxRAMPercentage=70

```

Результат:

- actual heap;

- RSS/headroom;

- non-heap budget;

- risk assessment.

---

### Задача 3 — GC logging

Включи:

```bash

-Xlog:gc*:file=gc.log:time,uptime,level,tags:filecount=3,filesize=20m

```

Результат:

- проверить rotation;

- найти collector;

- найти pause events;

- убедиться, что logs usable.

---

### Задача 4 — G1 `MaxGCPauseMillis` experiment

Запусти workload с:

```bash

-XX:MaxGCPauseMillis=50

-XX:MaxGCPauseMillis=200

-XX:MaxGCPauseMillis=500

```

Результат:

- pause frequency;

- throughput;

- p99;

- GC overhead;

- вывод target vs guarantee.

---

### Задача 5 — fixed young gen bad experiment

С G1 сравни:

```bash

без -Xmn

-Xmn512m

```

Результат:

- pause behavior;

- young size;

- GC frequency;

- объяснить why not baseline.

---

### Задача 6 — direct memory cap

Сделай `ByteBuffer.allocateDirect`.

Запусти:

```bash

-XX:MaxDirectMemorySize=64m

```

Результат:

- получить/объяснить direct OOM;

- добавить в memory budget.

---

### Задача 7 — NMT summary

Запусти:

```bash

-XX:NativeMemoryTracking=summary

```

Потом:

```bash

jcmd <pid> VM.native_memory summary

jcmd <pid> VM.native_memory baseline

jcmd <pid> VM.native_memory summary.diff

```

Результат:

- увидеть categories;

- понять overhead/use case.

---

### Задача 8 — JFR always-on

Запусти:

```bash

-XX:StartFlightRecording=name=always-on,settings=default,disk=true,maxage=10m,maxsize=128m,dumponexit=true,filename=/tmp/app.jfr

```

Результат:

- проверить recording;

- dump/stop через jcmd;

- открыть в JMC.

---

### Задача 9 — code cache

Проверь:

```bash

jcmd <pid> Compiler.codecache

jcmd <pid> Compiler.CodeHeap_Analytics

```

Результат:

- used/free;

- segments;

- связать с `ReservedCodeCacheSize`.

---

### Задача 10 — OOM dump runbook

Настрой:

```bash

-XX:+HeapDumpOnOutOfMemoryError

-XX:HeapDumpPath=/dumps

```

Сымитируй OOM в dev.

Результат:

- dump file exists;

- size known;

- sensitive data warning;

- cleanup policy.

---

### Задача 11 — startup/warmup flags

Сравни:

```bash

default

-XX:TieredStopAtLevel=1

-XX:+AlwaysPreTouch

```

Результат:

- first request;

- warmup time;

- steady-state throughput;

- startup trade-off.

---

### Задача 12 — flag review checklist

Возьми любой production flag set.

Для каждого флага заполни:

```text

rationale

expected effect

metric

risk

rollback

source

```

Результат:

- удалить cargo-cult flags;

- оставить documented baseline.

---

## Interview questions

1. С чего начинается JVM tuning?

2. Почему нельзя копировать flags из интернета?

3. Чем отличаются standard, `-X`, `-XX` options?

4. Как включить/выключить boolean `-XX` option?

5. Что такое `-Xms`?

6. Что такое `-Xmx`?

7. Почему `Xms=Xmx` часто ставят в production?

8. Когда `Xms=Xmx` плохая идея?

9. Что такое `MaxRAMPercentage`?

10. Как `MaxRAMPercentage` связан с containers?

11. Почему `Xmx` не должен равняться container limit?

12. Что входит в non-heap memory?

13. Что такое `-Xss`?

14. Как `Xss` влияет на thread count?

15. Что такое `MaxMetaspaceSize`?

16. Когда ставить cap на metaspace?

17. Что такое `MaxDirectMemorySize`?

18. Почему direct memory надо бюджетировать?

19. Что такое Code Cache?

20. Что делает `ReservedCodeCacheSize`?

21. Что такое `AlwaysPreTouch`?

22. Когда `AlwaysPreTouch` полезен?

23. Когда `AlwaysPreTouch` вреден?

24. Как выбрать GC?

25. Когда G1?

26. Когда ZGC?

27. Когда Parallel GC?

28. Что делает `MaxGCPauseMillis`?

29. Почему `MaxGCPauseMillis` не гарантия?

30. Почему `-Xmn` опасен с G1?

31. Когда трогать `G1HeapRegionSize`?

32. Что такое IHOP?

33. Когда трогать IHOP?

34. Что делает `UseStringDeduplication`?

35. Когда включать string dedup?

36. Что делает `DisableExplicitGC`?

37. Почему его нельзя ставить без доказательства?

38. Как включить GC logs в Java 17/21/25?

39. Что такое unified logging?

40. Как ограничить размер GC logs?

41. Что такое tiered compilation?

42. Почему не отключать tiered compilation без причины?

43. Что делает `TieredStopAtLevel`?

44. Что делает `PrintCompilation`?

45. Что делает `PrintInlining`?

46. Что такое `LogCompilation`?

47. Что такое NMT?

48. Почему NMT надо включать на старте?

49. Что делает `HeapDumpOnOutOfMemoryError`?

50. Какие risks у heap dump?

51. Что делает `ErrorFile`?

52. Как включить JFR на старте?

53. Чем `default` JFR отличается от `profile`?

54. Как проверить effective flags?

55. Какие flags legacy после Java 8?

56. Почему CMS flags плохи в Java 21/25?

57. Почему PermGen flags устарели?

58. Какой before/after набор метрик нужен?

59. Почему менять один флаг за раз?

60. Как документировать JVM flag set?

---

## Follow-up вопросы с подвохом

1. Если `MaxGCPauseMillis=100`, может ли GC pause быть 500ms?

2. Если `Xmx` увеличили, всегда ли memory issue решён?

3. Если heap after GC стабилен, может ли pod OOMKilled?

4. Если `MaxDirectMemorySize` не задан, значит ли direct memory не используется?

5. Если включён G1, нужно ли явно писать `UseG1GC`?

6. Если G1 default, значит ли это, что `UseG1GC` вреден?

7. Если low latency нужен, всегда ли ZGC лучше?

8. Если batch job, всегда ли G1 лучше Parallel?

9. Если `PrintCompilation` полезен, можно ли держать его always-on?

10. Если NMT полезен, можно ли включить detail forever?

11. Если JFR low overhead, можно ли settings=profile always-on?

12. Если heap dump on OOM включён, точно ли файл сохранится в Kubernetes?

13. Если `DisableExplicitGC` убрал паузы, root cause решён?

14. Если `-Xmn` помогло в Java 8 Parallel GC, поможет ли в G1?

15. Если `MaxRAMPercentage=80`, значит ли process будет использовать 80% container?

16. Если compressed oops выключились, почему memory footprint вырос?

17. Если code cache full, поможет ли `Xmx`?

18. Если `TieredStopAtLevel=1` ускорил startup, что будет со steady-state?

19. Если флаг obsolete ignored, это безопасно?

20. Как понять, что флаг реально применился?

---

## Шпаргалка на 30 секунд

- JVM tuning starts from SLA + measurements.

- Baseline: heap, GC logs, OOM dump, JFR, container headroom.

- `-Xmx` is heap only, not process memory.

- Containers need budget for heap + metaspace + direct + code cache + stacks + native overhead.

- `MaxGCPauseMillis` is a goal, not guarantee.

- Do not fix G1 young gen with `-Xmn` without diagnosis.

- `default` JFR for continuous, `profile` JFR for short investigations.

- NMT must be enabled at startup and has overhead.

- Avoid CMS/PermGen/legacy flags on modern JDK.

- Change one flag at a time and verify with load test.

- Every flag needs rationale, metric, risk and rollback.

---

## Что почитать дальше

1. [Oracle Java 25 — The `java` Command](https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html)

   Главный reference по JVM options: standard, `-X`, `-XX`, runtime, JIT, serviceability, GC, unified logging, Java command-line argument files.

2. [Oracle Java 25 — G1 Garbage Collector Tuning](https://docs.oracle.com/en/java/javase/25/gctuning/garbage-first-garbage-collector-tuning.html)

   Практический tuning guide: начинать с heap/pause target, избегать fixed young gen for G1, анализировать Full GC, humongous, latency/throughput.

3. [Oracle Java 25 — Native Memory Tracking](https://docs.oracle.com/en/java/javase/25/vm/native-memory-tracking.html)

   NMT summary/detail, overhead, baseline/diff workflow.

4. [Oracle Java 25 — `jcmd`](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jcmd.html)

   Runtime diagnostics: `VM.native_memory`, `GC.heap_dump`, `Compiler.codecache`, `JFR.*`, `VM.flags`.

5. [[05_JVM_Performance_Debug/JVM Memory Model|JVM Memory Model]]

   Memory budget: heap, metaspace, direct, code cache, stacks, native.

6. [[05_JVM_Performance_Debug/G1 GC|G1 GC]]

   Deep dive для G1-specific flags.

7. [[05_JVM_Performance_Debug/JFR Basics|JFR Basics]]

   Continuous recording и profiling workflow.

8. [[05_JVM_Performance_Debug/JIT C1 C2|JIT C1 C2]]

   Code cache, tiered compilation, PrintCompilation/JIT diagnostics.

---

## Недостающие смежные темы

- [[05_JVM_Performance_Debug/JVM Memory Model|JVM Memory Model]]

- [[05_JVM_Performance_Debug/Garbage Collection Overview|Garbage Collection Overview]]

- [[05_JVM_Performance_Debug/G1 GC|G1 GC]]

- [[05_JVM_Performance_Debug/ZGC and Shenandoah|ZGC]]

- GC Logs Analysis

- [[05_JVM_Performance_Debug/JFR Basics|JFR Basics]]

- [[05_JVM_Performance_Debug/Heap Dump Analysis|Heap Dump Analysis]]

- Native Memory Tracking

- Kubernetes JVM Memory

- [[05_JVM_Performance_Debug/JIT C1 C2|JIT C1 C2]]

- Code Cache

- Metaspace

- Direct Memory

- JVM Startup and Warmup

- JMH Benchmarking

- Production JVM Runbook

---

## Критерии закрытия темы

- [ ] Могу объяснить JVM tuning workflow за 60 секунд.

- [ ] Могу отличить standard, `-X`, `-XX` options.

- [ ] Могу собрать backend baseline flags.

- [ ] Могу составить container memory budget.

- [ ] Могу объяснить `Xms/Xmx/MaxRAMPercentage`.

- [ ] Могу объяснить direct/metaspace/code cache flags.

- [ ] Могу выбрать GC collector by SLA.

- [ ] Могу объяснить `MaxGCPauseMillis`.

- [ ] Могу объяснить, почему `-Xmn` опасен с G1.

- [ ] Могу включить GC logs correctly.

- [ ] Могу включить JFR always-on.

- [ ] Могу включить NMT and use jcmd.

- [ ] Могу распознать legacy CMS/PermGen flags.

- [ ] Могу выполнить hands-on задачи 1, 3, 4, 7, 8, 10, 12.

- [ ] Могу ответить на 45+ вопросов выше без подглядывания.

---

## Самооценка

| Критерий | 0 | 1 | 2 | 3 | 4 | 5 |

|---|---:|---:|---:|---:|---:|---:|

| Flag categories/model | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Memory/container budget | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| GC tuning basics | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| JIT/code cache flags | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Diagnostics/JFR/NMT/logs | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Production workflow/rollback | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Готов к Senior follow-up | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

---

## Связанные темы

- [[05_JVM_Performance_Debug/JVM Memory Model|JVM Memory Model]]

- [[05_JVM_Performance_Debug/Garbage Collection Overview|Garbage Collection Overview]]

- [[05_JVM_Performance_Debug/G1 GC|G1 GC]]

- [[05_JVM_Performance_Debug/ZGC and Shenandoah|ZGC]]

- GC Logs Analysis

- [[05_JVM_Performance_Debug/JFR Basics|JFR Basics]]

- [[05_JVM_Performance_Debug/Heap Dump Analysis|Heap Dump Analysis]]

- Native Memory Tracking

- Kubernetes JVM Memory

- [[05_JVM_Performance_Debug/JIT C1 C2|JIT C1 C2]]

- Code Cache

- Metaspace

- Direct Memory

- JVM Startup and Warmup

- JMH Benchmarking

- Production JVM Runbook
