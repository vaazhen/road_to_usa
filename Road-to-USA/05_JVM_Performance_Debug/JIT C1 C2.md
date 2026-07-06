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

# JIT / C1 / C2 — тренажёр Senior-уровня

> Формат: **без готовых решений к вопросам**.

> Цель: понимать JIT не как “JVM сама ускоряет код”, а как tiered runtime optimization pipeline: interpreter → profiling → C1 → C2, OSR, inlining, speculative optimizations, escape analysis, deoptimization, code cache, warmup, benchmark traps, JFR/PrintCompilation/JITWatch diagnostics и production-инциденты вокруг latency/warmup/code cache.

---

## TL;DR

JIT = Just-In-Time compilation: HotSpot сначала исполняет bytecode интерпретатором, собирает profiling data, затем компилирует hot methods/loops в native code. Tiered compilation использует несколько уровней: interpreter, C1 compiler для быстрого/профилирующего кода и C2 compiler для более тяжёлых peak-performance оптимизаций. Senior должен понимать, что JVM performance зависит от warmup, profiling quality, inlining, branch/type profiles, escape analysis, deoptimization, code cache, compilation threads и того, как ты измеряешь код.

---

## Mental model

Представь ресторан.

Interpreter — повар-стажёр, который медленно, но сразу готовит любое блюдо по инструкции.

C1 — быстрый повар, который умеет быстро оптимизировать популярные блюда, но не делает идеальную гастрономию.

C2 — шеф, который тратит больше времени на подготовку, зато для действительно популярных блюд делает очень качественный optimized process.

Сначала ресторан не знает, какие блюда будут популярны. Поэтому всё стартует через interpreter. Потом JVM видит hot spots: метод или loop вызывается часто. C1 быстро компилирует и может собирать профиль. C2 позже использует профиль, чтобы сделать более агрессивные оптимизации: inlining, dead code elimination, escape analysis, loop optimizations, speculative devirtualization.

Где метафора ломается: если популярность блюда изменилась или предположение оказалось неверным, JVM может выбросить optimized version и вернуться назад — deoptimization. Это не баг, а нормальная часть speculative runtime optimization.

---

## Как это работает внутри

### 1. Bytecode, interpreter и native code

Java source:

```text

.java -> javac -> .class bytecode -> JVM

```

JVM может исполнять bytecode:

- через interpreter;

- через compiled native code после JIT;

- в mixed mode: interpreter для cold code, compiled native code для hot code.

Default mode в HotSpot:

```bash

-Xmixed

```

Это значит: bytecode исполняется interpreter-ом, кроме hot methods, которые компилируются в native code.

---

### 2. `-Xint`, `-Xcomp`, `-Xmixed`

Режимы:

```bash

-Xint

```

- interpreted-only mode;

- JIT disabled;

- очень медленно;

- полезно для диагностики JIT-related bug hypothesis.

```bash

-Xcomp

```

- testing mode to exercise JIT compilers;

- не использовать в production;

- может ухудшить startup/warmup.

```bash

-Xmixed

```

- default;

- interpreter + JIT for hot methods.

Senior-нюанс: если performance bug исчезает на `-Xint`, это ещё не доказывает JIT bug. Может измениться timing, concurrency, GC, race visibility.

---

### 3. HotSpot

HotSpot — JVM implementation, которая ищет hot spots: часто исполняемые methods/loops, собирает runtime profile и компилирует их.

Hot spots:

- часто вызываемые methods;

- hot loops;

- frequently executed call paths;

- allocation-heavy methods;

- monomorphic call sites.

Senior-идея: HotSpot optimizes actual runtime behavior, not abstract source code.

---

### 4. C1 vs C2

**C1**:

- client compiler heritage;

- быстрее компилирует;

- меньше optimization cost;

- хорош для startup/warmup;

- может генерировать profiled code;

- useful early tier.

**C2**:

- server compiler;

- более дорогая компиляция;

- агрессивные peak-performance оптимизации;

- inlining, loop optimizations, escape analysis, vectorization/intrinsics, speculative optimizations;

- нужен для long-running hot code.

Senior-формулировка: C1 оптимизирует time-to-compiled-code, C2 — peak throughput/latency of hot paths.

---

### 5. Tiered Compilation

Tiered compilation соединяет interpreter, C1 и C2.

Идея:

- быстро стартовать;

- собирать profiling data;

- постепенно повышать уровень оптимизации;

- не тратить C2 на cold code;

- получить peak performance for hot code.

Флаг:

```bash

-XX:+TieredCompilation

```

В современных HotSpot он включён по умолчанию.

Отключить:

```bash

-XX:-TieredCompilation

```

Senior-нюанс: отключение tiered compilation может ухудшить startup/warmup и изменить profile/optimization behavior. Не делать без измерений.

---

### 6. Compilation levels

Упрощённо tiered levels:

```text

0 — interpreter

1 — C1 simple

2 — C1 limited profiling

3 — C1 full profiling

4 — C2 optimized

```

В реальности поведение зависит от JVM version/flags/platform.

Полезный флаг для экспериментов:

```bash

-XX:TieredStopAtLevel=1

```

или:

```bash

-XX:TieredStopAtLevel=4

```

Senior-нюанс: `TieredStopAtLevel=1` часто используют для faster startup experiments, но peak performance может быть хуже.

---

### 7. Profiling data

Interpreter/C1 собирают profile:

- invocation counters;

- backedge counters for loops;

- branch probabilities;

- type profiles at virtual calls;

- null-check behavior;

- exception paths;

- receiver types;

- method hotness.

C2 использует profile для speculative optimizations.

Пример:

```java

interface Payment {

    void pay();

}



void process(Payment payment) {

    payment.pay();

}

```

Если runtime почти всегда `StripePayment`, C2 может speculate/devirtualize/inlining.

---

### 8. Speculative optimization

C2 может оптимизировать на основе предположений:

- call site monomorphic;

- branch almost always true;

- class hierarchy stable;

- null rarely appears;

- array bounds check removable;

- object does not escape;

- lock can be eliminated.

Если предположение ломается, JVM может deoptimize.

Senior-нюанс: JIT performance зависит от стабильности runtime профиля. Если call site мегаморфный, optimization хуже.

---

### 9. Deoptimization

Deoptimization = переход из compiled optimized code обратно в interpreter/less optimized code, когда assumption invalidated.

Причины:

- class loading invalidated class hierarchy assumption;

- unexpected receiver type;

- uncommon trap;

- uncommon branch became common;

- dependency invalidated;

- speculative null/type/branch assumption failed.

Симптомы:

- latency spike;

- recompilation;

- JFR events;

- PrintCompilation shows made not entrant / zombie;

- warmup instability.

Senior-нюанс: deopt — normal mechanism, но frequent deopt на hot path может быть performance bug/design issue.

---

### 10. OSR — On-Stack Replacement

OSR позволяет JIT-компилировать hot loop, пока метод уже выполняется.

Пример:

```java

void longLoop() {

    for (int i = 0; i < 1_000_000_000; i++) {

        work(i);

    }

}

```

Если метод вошёл через interpreter, но loop стал hot, JVM может заменить executing frame на compiled OSR version.

В `PrintCompilation` часто видишь `%` для OSR compilation.

Senior-нюанс: метод может иметь обычную compiled version и OSR version отдельно.

---

### 11. Inlining

Inlining = вставить тело вызываемого метода в caller.

Пример:

```java

int add(int a, int b) {

    return a + b;

}



int compute(int x) {

    return add(x, 1);

}

```

После inlining:

```java

int compute(int x) {

    return x + 1;

}

```

Плюсы:

- убирает call overhead;

- открывает further optimizations;

- constant folding;

- dead code elimination;

- escape analysis;

- lock elimination.

Минусы:

- code size growth;

- code cache pressure;

- worse instruction cache locality;

- compile time.

Senior-нюанс: inlining — gateway optimization. Многие другие оптимизации становятся возможны только после него.

---

### 12. Virtual call optimization

JIT может оптимизировать virtual calls:

- monomorphic call site: один receiver type;

- bimorphic: два receiver types;

- megamorphic: много types, сложнее оптимизировать.

Пример megamorphic risk:

```java

for (Handler h : handlers) {

    h.handle(request);

}

```

Если handlers разных implementation types много, C2 может не inline/devirtualize хорошо.

Senior-нюанс: interface/OO сам по себе не “медленный”. Медленным может быть unstable/megamorphic runtime profile на hot path.

---

### 13. Escape Analysis

Escape Analysis определяет, выходит ли object за пределы метода/thread.

Если object не escape-ится, JVM может:

- scalar replace object;

- allocate on stack-like optimized representation;

- eliminate allocation;

- eliminate locks.

Пример:

```java

record Point(int x, int y) {}



int sum(int a, int b) {

    Point p = new Point(a, b);

    return p.x() + p.y();

}

```

JIT может убрать actual allocation.

Senior-нюанс: Java source показывает `new`, но runtime allocation может исчезнуть. Поэтому microbenchmark должен избегать ложных выводов.

---

### 14. Lock Elimination / Lock Coarsening

Если объект не escape-ится, lock может быть eliminated:

```java

StringBuffer sb = new StringBuffer();

sb.append("a");

sb.append("b");

return sb.toString();

```

JIT может убрать синхронизацию, если докажет thread-local usage.

Lock coarsening может объединить несколько locks.

Senior-нюанс: “synchronized always slow” — устаревший/грубый ответ. Контекст, escape, contention and JIT matter.

---

### 15. Loop optimizations

C2 может делать:

- loop unrolling;

- range check elimination;

- invariant code motion;

- vectorization/SuperWord;

- counted loop optimizations;

- safepoint polling placement.

Пример range check elimination:

```java

for (int i = 0; i < arr.length; i++) {

    sum += arr[i];

}

```

Если loop canonical, bounds checks могут быть reduced/eliminated.

Senior-нюанс: нестандартный loop shape может мешать оптимизации.

---

### 16. Intrinsics

Intrinsic = JVM заменяет вызов метода специальной optimized implementation/instruction sequence.

Примеры:

- `System.arraycopy`;

- `Math` methods;

- `String` operations;

- crypto intrinsics AES/SHA;

- `Object.getClass`;

- `Unsafe`/VarHandle operations;

- vectorized operations in some cases.

Senior-нюанс: intrinsic availability зависит от CPU/JDK/flags/platform.

---

### 17. Code Cache

JIT-generated native code хранится в Code Cache.

Связанные flags:

```bash

-XX:ReservedCodeCacheSize=256m

-XX:+SegmentedCodeCache

```

Проблемы:

- code cache full;

- compilation disabled;

- performance drops;

- too much generated code/proxies/lambdas/frameworks;

- huge inlining/code bloat.

Diagnostics:

```bash

jcmd <pid> Compiler.codecache

jcmd <pid> Compiler.codelist

jcmd <pid> Compiler.CodeHeap_Analytics

-Xlog:codecache=debug

```

Senior-нюанс: code cache — отдельная memory area, не Java heap.

---

### 18. Segmented Code Cache

Segmented code cache разделяет code cache на segments:

- non-method code;

- profiled method code;

- non-profiled method code.

Плюсы:

- меньше fragmentation;

- better locality;

- better footprint control.

В современных JDK enabled by default when tiered compilation enabled and reserved code cache large enough.

Senior-нюанс: при tiered compilation C1 profiled code и C2 non-profiled optimized code имеют разные code heap needs.

---

### 19. Compiler threads

JIT compilation выполняют compiler threads.

Flag:

```bash

-XX:CICompilerCount=2

```

По умолчанию JVM выбирает автоматически по CPU/memory.

Dynamic compiler threads:

```bash

-XX:+UseDynamicNumberOfCompilerThreads

```

Проблемы:

- too few compiler threads → slow warmup/compilation backlog;

- too many compiler threads → CPU contention with app;

- container CPU limits can distort ergonomics.

Diagnostics:

```bash

jcmd <pid> Compiler.queue

jcmd <pid> Compiler.memory

```

Senior-нюанс: в container с малым CPU limit JIT compilation can compete with request processing.

---

### 20. Background compilation

By default compilation is background:

```bash

-XX:+BackgroundCompilation

```

Disable:

```bash

-XX:-BackgroundCompilation

```

Equivalent-ish:

```bash

-Xbatch

```

`-Xbatch` forces foreground compilation, useful for deterministic experiments, but not production default.

Senior-нюанс: background compilation means method may run interpreted/C1 while C2 compilation happens asynchronously.

---

### 21. `PrintCompilation`

Flag:

```bash

-XX:+PrintCompilation

```

Показывает, какие методы компилируются.

Пример patterns:

```text

  123   45       3       com.example.Service::handle (120 bytes)

  130   46       4       com.example.Service::handle (120 bytes)

  131   45       3       com.example.Service::handle (120 bytes)   made not entrant

```

Важно:

- level 3 часто C1 with profiling;

- level 4 C2;

- `%` может означать OSR;

- `made not entrant` значит compiled code больше не используется для new calls;

- `made zombie` значит code can be reclaimed later.

Senior-нюанс: PrintCompilation шумный, но очень полезен для warmup/deopt/code cache labs.

---

### 22. `PrintInlining`

Flags:

```bash

-XX:+UnlockDiagnosticVMOptions -XX:+PrintInlining

```

Показывает решения inlining:

```text

@ 12 java.lang.String::length (11 bytes) inline

@ 20 com.example.Big::work (325 bytes) too large

@ 35 java.util.List::get no static binding

```

Senior-нюанс: PrintInlining explains why optimization chain did or did not happen.

---

### 23. `LogCompilation` and JITWatch

Flags:

```bash

-XX:+UnlockDiagnosticVMOptions -XX:+LogCompilation -XX:LogFile=hotspot.log

```

JITWatch:

- читает hotspot.log;

- показывает compilation timeline;

- inlining decisions;

- bytecode/native assembly if available;

- hot methods;

- optimization explanations.

Senior-нюанс: JITWatch — лучший practical tool для обучения JIT, но в production чаще используешь JFR/jcmd/metrics.

---

### 24. JFR and JIT

JFR показывает события:

- compilation;

- compiler phases;

- code cache;

- deoptimization;

- execution samples;

- method profiling;

- allocation;

- safepoints.

Use cases:

- warmup analysis;

- deoptimization spike;

- code cache pressure;

- CPU hot methods;

- latency during compilation;

- startup bottlenecks.

Senior-нюанс: JFR даёт timeline, а PrintCompilation/JITWatch дают compiler-specific detail.

---

### 25. Warmup

Warmup = период, когда приложение:

- class loading;

- bytecode interpretation;

- profiling;

- C1 compilation;

- C2 compilation;

- caches init;

- JIT assumptions stabilize;

- code cache fills;

- branch/type profiles become representative.

Production impact:

- first requests slower;

- autoscaling cold pods;

- rolling deployments;

- benchmark invalidity;

- serverless/lambda cold start.

Senior-нюанс: measuring Java performance without warmup is often meaningless.

---

### 26. Startup vs Peak Performance

Trade-off:

- C1/tiered helps startup and warmup;

- C2 gives peak;

- AOT/CDS/AppCDS/Graal Native Image can improve startup but trade off dynamic optimization;

- low-latency cold starts may choose different strategies.

Senior-ответ: “best performance” depends on time horizon: first request, 30 seconds, steady-state 2 hours.

---

### 27. Benchmarking traps

Bad microbenchmark:

```java

long start = System.nanoTime();

for (int i = 0; i < 1_000_000; i++) {

    service.compute(i);

}

long end = System.nanoTime();

```

Problems:

- no warmup;

- dead code elimination;

- constant folding;

- loop unrolling artifacts;

- OSR effects;

- GC noise;

- branch prediction;

- profile pollution;

- not representative input;

- measurement includes compilation.

Use JMH.

Senior-нюанс: JVM can optimize away your benchmark if result is unused or predictable.

---

### 28. JMH basics

JMH handles:

- warmup iterations;

- measurement iterations;

- forks;

- Blackhole;

- state scopes;

- avoiding dead code elimination;

- separating compilation warmup from measurement.

Example concepts:

```java

@Benchmark

public int test(MyState state) {

    return state.service.compute(state.value);

}

```

Senior-нюанс: even JMH can be misused. Inputs, state scope, profilers and real workload still matter.

---

### 29. Deopt and uncommon traps in production

Symptoms:

- sudden latency spikes after new class loaded;

- first request to rare branch slow;

- C2 compiled code invalidated;

- frequent recompile/deopt loop;

- profile unstable due polymorphism/feature flags.

Diagnostics:

- JFR deoptimization/compiler events;

- PrintCompilation made not entrant;

- LogCompilation;

- method profile changes;

- async-profiler/JFR CPU.

Senior-нюанс: rare branches inside hot code can be optimized as uncommon. When they become common, deopt/recompile can happen.

---

### 30. Polymorphism and profile pollution

Hot call site can be:

- monomorphic;

- bimorphic;

- megamorphic.

Megamorphic call site usually reduces inlining/devirtualization.

Sources:

- huge plugin lists;

- generic framework paths;

- mixed implementations;

- proxies;

- lambdas from many call sites;

- dynamic dispatch in inner loops.

Senior-нюанс: abstractions are not free or expensive in isolation. Runtime shape matters.

---

### 31. Reflection / MethodHandle / invokedynamic

JIT handles dynamic mechanisms differently:

- reflection historically harder but inflation/generated accessors/method handles improve paths;

- MethodHandle can be optimized after warmup;

- invokedynamic powers lambdas/string concat/dynamic languages;

- call site stability matters.

Senior-нюанс: first call may be expensive; warmed-up steady-state can be very different.

---

### 32. Lambdas and invokedynamic

Java lambdas use invokedynamic/metafactory mechanisms.

Performance usually fine after warmup, but:

- capturing lambdas allocate unless optimized;

- too many unique lambda shapes can increase code/class/metaspace/code cache pressure;

- hot loops with allocations must be measured.

Senior-нюанс: lambda syntax itself is not the issue; allocation/capture/call-site shape is.

---

### 33. Streams and JIT

Streams can optimize decently, but can also create:

- allocation overhead;

- lambda call-site overhead;

- megamorphic profiles;

- boxing;

- poor vectorization;

- harder loop optimization.

Hot path rule:

- measure;

- compare with loop only when necessary;

- avoid boxing;

- prefer primitive streams where appropriate;

- check allocation profile.

Senior-нюанс: “streams always slow” is not Senior; “streams in hot path require measurement” is.

---

### 34. AOT / Native Image / CDS boundary

JIT:

- profiles runtime behavior;

- optimizes hot paths dynamically;

- can deopt/reoptimize.

AOT/Native Image:

- faster startup/lower footprint potential;

- less runtime profiling opportunity;

- closed-world assumptions;

- different reflection/resource constraints.

CDS/AppCDS/AOT cache:

- reduce startup/class loading/linking costs;

- not equal to C2 steady-state replacement.

Senior-нюанс: startup optimization and peak throughput optimization are different axes.

---

### 35. Production diagnostics checklist

When performance problem may be JIT-related:

1. Is it startup/warmup only or steady-state?

2. Does it correlate with deployment/cold pods?

3. Are compiler threads active/backlogged?

4. Is code cache full/near full?

5. Is JFR showing deoptimization/compiler spikes?

6. Are hot methods compiled to C2?

7. Is profile unstable/polymorphic?

8. Did class loading invalidate assumptions?

9. Did benchmark include warmup?

10. Is CPU really hot method, or IO/lock/GC?

---

## Senior answer (30-60 секунд на собесе)

Собери ответ сам по этой структуре:

1. JIT компилирует hot bytecode в native code during runtime.

2. HotSpot сначала интерпретирует, собирает profiling data, потом компилирует.

3. Tiered compilation использует уровни: interpreter, C1, C2.

4. C1 быстро компилирует и помогает warmup/profile; C2 медленнее компилирует, но даёт peak optimizations.

5. Назови оптимизации: inlining, escape analysis, lock elimination, range-check elimination, loop opts, intrinsics.

6. Объясни speculative optimization and deoptimization.

7. Объясни OSR для hot loops.

8. Назови code cache и compiler threads.

9. Назови diagnostics: JFR, PrintCompilation, PrintInlining, LogCompilation/JITWatch, jcmd Compiler.*.

10. Предупреди про benchmark traps and JMH.

---

## Production case

Сценарий для самостоятельного разбора:

> После перехода на autoscaling сервис начал давать p99 spikes первые 2–3 минуты после старта каждого pod. GC logs чистые, CPU не saturates, downstream нормальный. JFR показывает class loading, C1/C2 compilation, code cache growth и много execution samples в interpreter/C1 на hot endpoint. Команда раньше грела pod вручную, но после изменения deployment readiness probe трафик стал приходить сразу после healthcheck.

Разбери сам:

1. Почему это warmup problem, а не GC problem?

2. Чем interpreter/C1/C2 отличаются по влиянию на первые запросы?

3. Почему readiness не должна означать performance-ready?

4. Какие JFR events смотреть?

5. Что покажет PrintCompilation?

6. Как сделать warmup endpoint/script?

7. Как не испортить profile warmup нерепрезентативными запросами?

8. Когда помогает CDS/AppCDS?

9. Когда может помочь TieredStopAtLevel=1, а когда навредит?

10. Какие метрики для warmup нужны?

11. Как протестировать rolling deployment?

12. Как оформить runbook?

Ожидаемый Senior-вывод: JIT делает peak performance после warmup; Kubernetes readiness без warmup может отдавать трафик в cold JVM.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **JIT не “просто компилирует всё”**

   Он компилирует hot code, исходя из runtime profile.

2. **C1 и C2 решают разные задачи**

   C1 — быстрый compile/warmup/profile; C2 — дорогая peak optimization.

3. **Warmup — production issue**

   Особенно в autoscaling, serverless, rolling deploys и benchmarks.

4. **Deoptimization — нормальный механизм**

   Но frequent deopt на hot path может быть performance smell.

5. **Inlining открывает другие оптимизации**

   Если не inline-нулось, escape/range/constant optimizations могут не сработать.

6. **Escape analysis может удалить allocation**

   Source-level `new` не всегда значит runtime allocation.

7. **Code cache может стать bottleneck**

   Если code cache full, JIT compilation может остановиться/деградировать.

8. **Microbenchmark без JMH почти всегда подозрителен**

   Dead code elimination, constant folding, warmup, OSR, GC and profile pollution.

---

## Типичные ошибки и антипаттерны

### 1. Benchmark без warmup

```java

long start = System.nanoTime();

doWork();

long end = System.nanoTime();

```

Почему плохо:

- измеряешь class loading/interpreter/C1/C2 compilation;

- не steady-state;

- result unstable.

---

### 2. Не использовать результат

```java

for (int i = 0; i < n; i++) {

    compute(i);

}

```

Почему плохо:

- JIT может удалить dead work;

- benchmark показывает “0 ns/op” или ложные numbers;

- использовать JMH Blackhole/return result.

---

### 3. Делать вывод “stream slow” по одному тесту

Почему плохо:

- no warmup;

- boxing;

- allocation profile unknown;

- input не representative;

- JIT может оптимизировать loop и stream differently.

---

### 4. Отключать TieredCompilation без причины

```bash

-XX:-TieredCompilation

```

Почему риск:

- меняет startup/warmup/peak behavior;

- может ухудшить performance;

- only experiment with measurement.

---

### 5. Использовать `-Xcomp` в production

```bash

-Xcomp

```

Почему плохо:

- testing mode for JIT compilers;

- not for production;

- startup/warmup worse;

- different profile behavior.

---

### 6. Игнорировать code cache

```text

CodeCache full

```

Почему опасно:

- compilation may stop;

- hot methods stay less optimized;

- performance drops;

- need jcmd/codecache logs.

---

### 7. Греть JVM нерепрезентативными запросами

Почему плохо:

- profile pollution;

- C2 optimizes wrong branches/types;

- later real traffic causes deopt/recompile;

- warmup should resemble production hot paths.

---

### 8. Считать interface dispatch всегда медленным

Почему плохо:

- monomorphic call site can inline/devirtualize;

- megamorphic hot site is different;

- profile matters.

---

### 9. Игнорировать container CPU limits

Почему плохо:

- compiler threads compete with app;

- warmup slower;

- autoscaling cold pod pain;

- ergonomics may differ.

---

### 10. Считать `new` всегда allocation

Почему плохо:

- escape analysis/scalar replacement;

- allocation may be optimized away;

- JFR/JMH required.

---

## Практика руками

### Задача 1 — `-Xint` vs `-Xmixed`

Напиши CPU-heavy loop и запусти:

```bash

java -Xint App

java -Xmixed App

```

Результат:

- compare time;

- объяснить interpreter vs JIT;

- почему `-Xint` не production mode.

---

### Задача 2 — PrintCompilation

Запусти hot loop с:

```bash

-XX:+PrintCompilation

```

Результат:

- найти свои методы;

- определить level 3/4;

- найти OSR `%`;

- найти made not entrant.

---

### Задача 3 — PrintInlining

Запусти с:

```bash

-XX:+UnlockDiagnosticVMOptions -XX:+PrintInlining

```

Результат:

- найти inline decisions;

- найти “too large”;

- найти virtual call issue;

- объяснить, почему метод не inline-нулся.

---

### Задача 4 — LogCompilation + JITWatch

Запусти:

```bash

-XX:+UnlockDiagnosticVMOptions -XX:+LogCompilation -XX:LogFile=hotspot.log

```

Открой в JITWatch.

Результат:

- compilation timeline;

- inlining decisions;

- hot methods;

- bytecode/native view if available.

---

### Задача 5 — OSR lab

Напиши long-running loop.

Результат:

- увидеть OSR compilation;

- сравнить short method calls vs long loop;

- объяснить `%` in PrintCompilation.

---

### Задача 6 — deoptimization lab

Сделай interface call site, сначала один implementation, потом после warmup добавь другой.

Результат:

- profile changes;

- possible deopt/recompile;

- PrintCompilation/JFR evidence;

- объяснить speculation.

---

### Задача 7 — escape analysis lab

Сделай tiny object inside hot method.

Сравни:

```bash

-XX:+DoEscapeAnalysis

-XX:-DoEscapeAnalysis

```

Результат:

- allocation/JFR difference;

- speed difference;

- объяснить scalar replacement.

---

### Задача 8 — code cache lab

Посмотри:

```bash

jcmd <pid> Compiler.codecache

jcmd <pid> Compiler.codelist

jcmd <pid> Compiler.CodeHeap_Analytics

```

Результат:

- used/free code cache;

- profiled/non-profiled code;

- explain code cache memory.

---

### Задача 9 — compiler queue

Под нагрузкой выполни:

```bash

jcmd <pid> Compiler.queue

jcmd <pid> Compiler.memory

```

Результат:

- methods queued;

- compilation footprint;

- связать с warmup.

---

### Задача 10 — JFR compiler events

Сними JFR при warmup.

Результат:

- увидеть compilation events;

- execution samples before/after warmup;

- code cache growth;

- deoptimization if present.

---

### Задача 11 — JMH benchmark

Напиши JMH benchmark для маленького compute.

Результат:

- warmup iterations;

- measurement iterations;

- forks;

- Blackhole/return value;

- compare with naive benchmark.

---

### Задача 12 — startup vs peak report

Для одного сервиса/демо замерь:

- first request;

- after 30 sec;

- after 5 min;

- with/without warmup;

- with `TieredStopAtLevel=1`.

Результат:

- startup/peak trade-off report.

---

## Interview questions

1. Что такое JIT?

2. Чем JIT отличается от interpreter?

3. Что такое HotSpot?

4. Что такое hot method?

5. Что такое hot loop?

6. Что такое mixed mode?

7. Что делает `-Xint`?

8. Что делает `-Xmixed`?

9. Что делает `-Xcomp`?

10. Почему `-Xcomp` не production flag?

11. Что такое C1?

12. Что такое C2?

13. Чем C1 отличается от C2?

14. Что такое tiered compilation?

15. Почему tiered compilation включена по умолчанию?

16. Что такое compilation level 0/1/2/3/4?

17. Что такое profiling data?

18. Какие profiles собирает JVM?

19. Что такое speculative optimization?

20. Что такое deoptimization?

21. Почему deoptimization нормальна?

22. Что такое uncommon trap?

23. Что такое OSR?

24. Как увидеть OSR в PrintCompilation?

25. Что такое inlining?

26. Почему inlining важен?

27. Почему метод может не inline-нуться?

28. Что такое monomorphic call site?

29. Что такое megamorphic call site?

30. Как polymorphism влияет на JIT?

31. Что такое escape analysis?

32. Что такое scalar replacement?

33. Что такое lock elimination?

34. Что такое range check elimination?

35. Что такое loop unrolling?

36. Что такое intrinsic?

37. Что такое code cache?

38. Что значит code cache full?

39. Что такое segmented code cache?

40. Что такое compiler thread?

41. Что делает `CICompilerCount`?

42. Что делает BackgroundCompilation?

43. Что делает `-Xbatch`?

44. Что показывает PrintCompilation?

45. Что показывает PrintInlining?

46. Что даёт LogCompilation?

47. Что такое JITWatch?

48. Как JFR помогает анализировать JIT?

49. Что такое warmup?

50. Почему benchmark без warmup плох?

51. Почему нужен JMH?

52. Что такое dead code elimination в benchmark?

53. Что такое constant folding в benchmark?

54. Почему first request latency хуже steady-state?

55. Как JIT связан с Kubernetes autoscaling?

56. Как CDS/AppCDS связаны со startup?

57. Чем JIT отличается от AOT?

58. Когда Native Image может быть лучше?

59. Когда JIT peak performance может быть лучше?

60. Как диагностировать JIT-related production issue?

---

## Follow-up вопросы с подвохом

1. Если метод вызвали один раз, будет ли он JIT-compiled?

2. Если код скомпилирован C2, может ли JVM вернуться к interpreter?

3. Если `new` есть в source, значит ли это heap allocation в runtime?

4. Если interface call в source, значит ли это медленный virtual dispatch?

5. Если benchmark показывает 0 ns, значит ли это сверхбыстрый код?

6. Если `-Xint` исправил баг, значит ли это JIT bug?

7. Если `-Xcomp` быстрее на benchmark, можно ли ставить в prod?

8. Если метод не inline-нулся из-за size, можно ли просто поднять inline limit?

9. Почему большой inlining может ухудшить performance?

10. Почему warming endpoint может навредить профилю?

11. Почему cold start metrics отличаются от steady-state?

12. Почему deopt может случиться после class loading?

13. Почему rare branch может стать expensive после warmup?

14. Почему many implementation classes могут ухудшить hot path?

15. Почему lambda не всегда allocation?

16. Почему stream не всегда медленнее loop?

17. Почему C2 compile может вызвать latency spike indirectly?

18. Почему code cache — не heap?

19. Почему increasing heap не решает code cache full?

20. Как объяснить JIT бизнесу без слов “C2”?

---

## Шпаргалка на 30 секунд

- JIT compiles hot bytecode into native code at runtime.

- Default HotSpot mode is mixed: interpreter for cold code, JIT for hot code.

- C1 = fast compiler/startup/profile; C2 = expensive optimizing compiler/peak performance.

- Tiered compilation uses levels 0–4: interpreter → C1 → C2.

- JIT optimizes based on runtime profile: types, branches, counters.

- Optimizations: inlining, escape analysis, scalar replacement, lock elimination, loop opts, intrinsics.

- Speculation can be invalidated → deoptimization.

- OSR compiles hot loops already running.

- Code cache stores compiled native code; code cache full hurts performance.

- Diagnostics: JFR, PrintCompilation, PrintInlining, LogCompilation, JITWatch, jcmd Compiler.*.

- Benchmark with JMH; naive microbenchmarks lie.

- Warmup matters for autoscaling, cold starts and first-request latency.

---

## Что почитать дальше

1. [Oracle Java 25 — The `java` Command / Advanced JIT Compiler Options](https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html)

   Official flags: `-Xint`, `-Xmixed`, `-Xcomp`, `TieredCompilation`, `CICompilerCount`, `PrintCompilation`, `PrintInlining`, `LogCompilation`, Code Cache options.

2. [Oracle Java 25 — The `jcmd` Command](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jcmd.html)

   `Compiler.codecache`, `Compiler.codelist`, `Compiler.queue`, `Compiler.memory`, `Compiler.CodeHeap_Analytics`.

3. [OpenJDK Wiki — LogCompilation overview](https://wiki.openjdk.org/display/HotSpot/LogCompilation+overview)

   Формат compilation logs и связь с JITWatch.

4. [JITWatch](https://github.com/AdoptOpenJDK/jitwatch)

   Практический инструмент для анализа HotSpot JIT compilation logs.

5. [JMH](https://openjdk.org/projects/code-tools/jmh/)

   OpenJDK Java Microbenchmark Harness для корректных microbenchmarks.

6. [Oracle Java 25 — JFR / jcmd / jfr CLI](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jcmd.html)

   JFR как production-friendly timeline для compiler, code cache, deopt, allocation и CPU.

7. [[05_JVM_Performance_Debug/JFR Basics|JFR Basics]]

   Для timeline и production profiling.

8. Object Allocation and Escape Analysis

   Следующая deep тема после JIT basics.

---

## Недостающие смежные темы

- [[05_JVM_Performance_Debug/JFR Basics|JFR Basics]]

- JFR Allocation Profiling

- Object Allocation and Escape Analysis

- JMH Benchmarking

- Code Cache

- Deoptimization

- Inlining

- HotSpot Intrinsics

- CDS AppCDS

- AOT and Native Image

- Class Loading

- GC Logs Analysis

- Safepoints

- Async Profiler

- Kubernetes JVM Warmup

- JITWatch

---

## Критерии закрытия темы

- [ ] Могу объяснить JIT за 60 секунд.

- [ ] Могу объяснить interpreter vs JIT.

- [ ] Могу объяснить C1 vs C2.

- [ ] Могу объяснить tiered compilation.

- [ ] Могу объяснить profiling data.

- [ ] Могу объяснить speculative optimization/deoptimization.

- [ ] Могу объяснить OSR.

- [ ] Могу объяснить inlining.

- [ ] Могу объяснить escape analysis/scalar replacement.

- [ ] Могу объяснить code cache.

- [ ] Могу использовать PrintCompilation/PrintInlining.

- [ ] Могу использовать JFR/jcmd для JIT diagnostics.

- [ ] Могу объяснить warmup and benchmark traps.

- [ ] Могу выполнить hands-on задачи 2, 3, 4, 7, 8, 10, 11.

- [ ] Могу ответить на 45+ вопросов выше без подглядывания.

---

## Самооценка

| Критерий | 0 | 1 | 2 | 3 | 4 | 5 |

|---|---:|---:|---:|---:|---:|---:|

| JIT mental model | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| C1/C2/tiered | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Optimizations/deopt | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Diagnostics tools | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Benchmarking/JMH | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Production warmup | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Готов к Senior follow-up | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

---

## Связанные темы

- JVM Memory Areas

- [[05_JVM_Performance_Debug/JFR Basics|JFR Basics]]

- JFR Allocation Profiling

- Object Allocation and Escape Analysis

- JMH Benchmarking

- Code Cache

- Deoptimization

- Inlining

- HotSpot Intrinsics

- CDS AppCDS

- AOT and Native Image

- Class Loading

- GC Logs Analysis

- Safepoints

- Async Profiler

- Kubernetes JVM Warmup

- JITWatch
