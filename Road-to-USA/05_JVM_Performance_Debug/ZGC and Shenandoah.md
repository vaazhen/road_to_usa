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

# ZGC and Shenandoah — тренажёр Senior-уровня

> Формат: **без готовых решений к вопросам**.

> Цель: понимать low-pause collectors не как “поставил ZGC — пауз нет”, а как trade-off: concurrent marking/relocation, barriers, heap headroom, allocation stalls, CPU overhead, memory overhead, serviceability, GC logs, JFR, vendor/JDK support и workload-specific migration from G1.

---

## TL;DR

ZGC и Shenandoah — low-latency garbage collectors, которые стремятся выполнять дорогую работу concurrent with application threads, включая marking и relocation/compaction. Их смысл — резко уменьшить GC pause time, особенно на больших heaps и latency-sensitive services. Цена — больше concurrent GC work, barriers in application code, memory headroom requirements, CPU overhead and more complex diagnostics. В Java 24+ ZGC является generational-only mode: `-XX:+UseZGC` выбирает Generational ZGC. Shenandoah production-ready как low-pause collector, а generational Shenandoah в JDK 24 был экспериментальным mode и требует проверки конкретного JDK/vendor/build.

---

## Mental model

G1 — это аккуратная уборочная бригада, которая старается заходить в комнаты короткими stop-the-world визитами и выбирать самые выгодные regions.

ZGC/Shenandoah — это бригада, которая убирает и переставляет мебель, пока офис продолжает работать. Сотрудники почти не останавливаются, но за это платят:

- им постоянно приходится проходить через “турникеты” — barriers;

- нужно больше свободного места, чтобы переставлять мебель;

- уборщики конкурируют за CPU с сотрудниками;

- если мусор появляется быстрее, чем уборщики успевают, офис всё равно упирается в allocation stalls/full/degenerated collections.

Главная Senior-мысль: low-pause GC снижает паузы, но не исправляет memory leak, high allocation rate, too small heap, bad cache, DB bottleneck или CPU saturation.

---

## Когда вообще смотреть в сторону ZGC/Shenandoah

Смотреть, если:

- p99/p999 страдает именно от GC pauses;

- heap большой, live set большой;

- G1 pauses не укладываются в SLA даже после нормального tuning;

- latency важнее peak throughput;

- есть CPU/memory headroom;

- приложение long-running и чувствительно к tail latency;

- есть production observability: GC logs, JFR, allocation profile, heap budget.

Не начинать с них, если:

- проблема в DB/downstream/locks/thread starvation;

- memory leak/retention;

- allocation rate неконтролируемый;

- CPU уже насыщен;

- heap слишком мал для live set + allocation bursts;

- нет нагрузки для проверки;

- хочется “модный GC” без SLA.

---

## ZGC

### 1. Что такое ZGC

ZGC — scalable low-latency collector.

Ключевые свойства:

- паузы обычно sub-millisecond / около миллисекунды;

- дорогостоящая работа выполняется concurrent;

- pause time не пропорционален размеру heap;

- подходит для heaps от сотен MB до многих TB;

- minimal manual tuning;

- main tuning knob — maximum heap size;

- Java 24+ ZGC работает в generational mode, non-generational mode removed.

Включение:

```bash

-XX:+UseZGC

```

Senior-нюанс: для Java 24/25 не надо добавлять `-XX:+ZGenerational`; option obsolete/removed path. `-XX:+UseZGC` уже generational.

---

### 2. Generational ZGC

Generational ZGC делит heap на logical generations:

- young generation — recently allocated objects;

- old generation — long-lived objects.

Зачем:

- большинство объектов умирает молодыми;

- young collection cheaper and more profitable;

- меньше required heap overhead;

- меньше allocation stalls risk;

- меньше GC CPU overhead относительно non-generational ZGC.

Senior-нюанс: generational mode не означает “как G1”. У ZGC всё ещё concurrent relocation and barriers, другой serviceability/log profile, другие trade-offs.

---

### 3. Colored pointers

ZGC использует colored pointers: reference содержит не только address, но и metadata bits о состоянии объекта/reference.

Используется для:

- знать, live ли объект;

- знать, relocated ли объект;

- lazy reference update;

- barrier decisions;

- concurrent relocation correctness.

Senior-нюанс: это implementation-specific HotSpot/ZGC detail. На собесе достаточно объяснить, что ZGC кодирует metadata в pointers и использует barriers для поддержания consistent view while GC moves objects concurrently.

---

### 4. Load barriers

Load barrier — фрагмент кода, вставляемый JVM/JIT при чтении object reference.

Зачем:

- проверить metadata colored pointer;

- обновить stale pointer после relocation;

- обеспечить application consistent view while objects move concurrently.

Цена:

- overhead на application reference loads;

- зависит от workload/reference density;

- must be highly optimized.

Senior-нюанс: low-pause collector переносит часть стоимости GC в mutator/application path.

---

### 5. Store barriers in Generational ZGC

Generational ZGC использует store barriers для:

- remembered sets;

- tracking inter-generational pointers;

- SATB-style marking support;

- efficient young generation collection.

Senior-нюанс: generational collectors требуют знать old-to-young references. У ZGC это реализовано с учётом colored pointers and barriers.

---

### 6. ZGC heap headroom

Главный tuning:

```bash

-Xmx<size>

```

ZGC needs enough heap headroom for:

- live set;

- allocations while concurrent GC runs;

- relocation;

- spikes in allocation rate;

- avoiding allocation stalls.

Rule:

```text

heap = live set + allocation during GC cycle + safety headroom

```

Если headroom мало:

- ZGC не успевает reclaim;

- allocation stalls;

- possible degraded latency;

- maybe OOM depending situation.

Senior-нюанс: low-pause GC часто требует больше heap headroom, а не меньше.

---

### 7. `SoftMaxHeapSize`

ZGC-specific useful flag:

```bash

-XX:SoftMaxHeapSize=4g

-Xmx5g

```

Meaning:

- soft target for heap growth heuristics;

- ZGC tries not to grow beyond soft max;

- may grow above it up to `Xmx` to avoid application stalls.

Use cases:

- memory footprint preference;

- elastic memory;

- burst tolerance.

Senior-нюанс: `SoftMaxHeapSize` is not a hard limit. Hard limit is `Xmx`.

---

### 8. Returning memory to OS

ZGC can uncommit unused memory:

```bash

-XX:+ZUncommit

-XX:ZUncommitDelay=300

```

Default behavior can return unused memory to OS.

But:

- commit/uncommit can hurt latency;

- if `-Xms == -Xmx`, uncommit effectively cannot shrink below Xms;

- for ultra-low latency, fixed heap + pretouch may be better.

Latency-focused setup:

```bash

-Xms<size>

-Xmx<size>

-XX:+AlwaysPreTouch

```

Senior-нюанс: memory elasticity and lowest latency are often in tension.

---

### 9. Large pages with ZGC

Large pages can help ZGC performance.

Example idea:

```bash

-XX:+UseLargePages

```

For transparent huge pages:

```bash

-XX:+UseLargePages -XX:+UseTransparentHugePages

```

But latency-sensitive apps must test THP carefully; some THP configurations cause latency spikes.

Senior-нюанс: huge pages are OS tuning too, not just JVM flag. Requires platform validation.

---

## Shenandoah

### 1. Что такое Shenandoah

Shenandoah — low-pause-time garbage collector that performs more GC work concurrently with the Java application.

Ключевые свойства:

- region-based heap;

- concurrent marking;

- concurrent evacuation/compaction;

- concurrent reference update;

- pause times not directly proportional to heap size;

- designed for latency-sensitive apps.

Включение:

```bash

-XX:+UseShenandoahGC

```

Senior-нюанс: Shenandoah availability/support depends on JDK vendor/build. Always verify with `java -XX:+UseShenandoahGC -Xlog:gc -version`.

---

### 2. Shenandoah cycle

Typical cycle:

1. Pause Init Mark.

2. Concurrent Marking.

3. Pause Final Mark.

4. Concurrent Cleanup.

5. Concurrent Evacuation.

6. Pause Init Update Refs.

7. Concurrent Update References.

8. Pause Final Update Refs.

9. Concurrent Cleanup.

Main difference vs many collectors:

- evacuation/compaction is concurrent;

- update references is concurrent;

- pauses are mostly for setup/finalization/root work.

Senior-нюанс: pauses still exist. Low-pause does not mean no-pause.

---

### 3. Shenandoah regions

Shenandoah is regionalized.

Heap is collection of regions. Regions can be selected for collection set and evacuated.

Benefits:

- fine-grained collection;

- concurrent compaction;

- less pause proportionality to heap size.

Senior-нюанс: region-based does not automatically mean G1-like behavior. Shenandoah relocates concurrently, while G1 evacuation pauses are STW.

---

### 4. Load Reference Barrier

Shenandoah uses Load Reference Barrier / LRB to support concurrent evacuation and updating object references.

Role:

- intercept reads of object references;

- ensure application sees correct object location;

- allow concurrent compaction;

- preserve correctness while objects move.

Senior-нюанс: barrier overhead is the tax paid for concurrent relocation.

---

### 5. Degenerated collection

Shenandoah can fall back to degenerated collection when concurrent cycle cannot finish normally.

Typical causes:

- allocation pressure too high;

- insufficient heap headroom;

- evacuation cannot keep up;

- heuristics started too late;

- application allocation spike.

Degenerated GC is worse for latency than normal concurrent cycle.

Senior-нюанс: frequent degenerated collections mean operational envelope is violated. Investigate heap headroom/allocation rate/live set.

---

### 6. Full GC in Shenandoah

Full GC is last-resort fallback.

Reasons:

- degenerated GC cannot recover enough;

- severe fragmentation/capacity issue;

- allocation pressure/live set too high;

- explicit GC depending config;

- failure mode.

Senior-нюанс: Full GC under low-pause collector is a serious signal. Treat as incident evidence.

---

### 7. Shenandoah heuristics

Shenandoah has heuristics controlling when/how cycles start.

Common modes in docs/wikis include:

- adaptive;

- static;

- compact;

- aggressive;

- passive/testing.

Production default is typically adaptive.

Senior-нюанс: do not start with aggressive/passive. Use them for diagnostics/labs, not default production tuning.

---

### 8. Generational Shenandoah

Generational Shenandoah separates heap into young and old generations.

Goals:

- reduce memory footprint;

- reduce CPU/power;

- reduce risk of degenerated/full collections during allocation spikes;

- keep low pauses;

- improve sustainable throughput.

JDK 24 introduced it as experimental:

```bash

-XX:+UseShenandoahGC

-XX:+UnlockExperimentalVMOptions

-XX:ShenandoahGCMode=generational

```

Senior-нюанс: in Java 24/25-era discussion, always state vendor/JDK/version. Generational Shenandoah status is not the same maturity story as Generational ZGC.

---

## ZGC vs Shenandoah vs G1

### 1. G1

Good default when:

- moderate latency SLA;

- good throughput;

- mature serviceability;

- balanced backend workloads;

- pause target in tens/hundreds ms acceptable.

Problems:

- STW evacuation pauses tied to live data/collection set;

- humongous object issues;

- Full GC fallback;

- p99 may suffer on large live sets.

---

### 2. ZGC

Good when:

- strict p99/p999;

- large heap;

- pause time must not scale with heap size;

- enough CPU/memory headroom;

- JVM distribution supports it well;

- service can tolerate throughput/memory overhead.

Watch:

- allocation stalls;

- heap headroom;

- concurrent GC CPU;

- barrier overhead;

- huge pages/commit-uncommit effects;

- generational mode behavior differences.

---

### 3. Shenandoah

Good when:

- low-pause with concurrent compaction;

- compressed oops support matters;

- vendor/JDK supports it;

- heap sizes below compressed-oops threshold especially relevant;

- want alternative to ZGC in OpenJDK ecosystem.

Watch:

- vendor availability;

- degenerated/full collections;

- allocation pressure;

- heuristics;

- barrier overhead;

- generational mode maturity.

---

### 4. Very compact comparison

```text

G1:

  balanced default, STW evacuation, good throughput, moderate pauses



ZGC:

  scalable low latency, concurrent relocation, colored pointers/load/store barriers, generational default Java 24+



Shenandoah:

  low-pause concurrent compaction, regional, LRB, vendor/build availability matters, generational mode experimental in JDK 24

```

Senior-нюанс: “ZGC vs Shenandoah” нельзя решать теоретически. Надо измерять на конкретном workload + JDK + CPU + container + SLA.

---

## Flags baseline

### ZGC baseline

```bash

java \

  -XX:+UseZGC \

  -Xms4g \

  -Xmx4g \

  -XX:+AlwaysPreTouch \

  -Xlog:gc*:file=/logs/zgc.log:time,uptime,level,tags:filecount=5,filesize=100m \

  -XX:StartFlightRecording=name=always-on,settings=default,disk=true,maxage=30m,maxsize=256m,filename=/recordings/app.jfr \

  -jar app.jar

```

Optional:

```bash

-XX:SoftMaxHeapSize=3g

```

when memory elasticity matters.

Senior-нюанс: fixed `Xms=Xmx + AlwaysPreTouch` can improve latency stability but hurts startup and elasticity.

---

### Shenandoah baseline

```bash

java \

  -XX:+UseShenandoahGC \

  -Xms4g \

  -Xmx4g \

  -Xlog:gc*:file=/logs/shenandoah.log:time,uptime,level,tags:filecount=5,filesize=100m \

  -XX:StartFlightRecording=name=always-on,settings=default,disk=true,maxage=30m,maxsize=256m,filename=/recordings/app.jfr \

  -jar app.jar

```

Generational experimental mode, only when deliberately testing:

```bash

-XX:+UseShenandoahGC \

-XX:+UnlockExperimentalVMOptions \

-XX:ShenandoahGCMode=generational

```

Senior-нюанс: verify actual collector in logs:

```bash

-Xlog:gc

```

---

## Diagnostics

### 1. GC logs

Use:

```bash

-Xlog:gc*,gc+heap=info,gc+phases=debug:file=gc.log:time,uptime,level,tags

```

For ZGC/Shenandoah look for:

- pause durations;

- concurrent phase durations;

- allocation stalls;

- relocation/evacuation;

- old/young cycles if generational;

- degenerated/full collections;

- heap before/after;

- CPU real/user/sys;

- uncommit/commit events;

- reference processing;

- explicit GC.

---

### 2. JFR

Useful views/events:

- GC pauses;

- allocation rate;

- allocation in/out TLAB;

- GC configuration;

- heap summary;

- thread CPU;

- lock contention;

- socket/file IO;

- ZGC-specific events;

- Shenandoah events if supported by build/JDK.

Senior-нюанс: GC logs explain collector behavior; JFR correlates collector behavior with allocation, CPU, locks, IO and application timeline.

---

### 3. Allocation stalls

Allocation stall = application thread waits because GC cannot provide memory fast enough.

Usually means:

- heap too small/headroom too low;

- allocation rate too high;

- live set too large;

- GC threads/CPU insufficient;

- concurrent cycle started too late;

- memory fragmentation/capacity issue.

Senior-нюанс: low pause collector can still stall allocation. Tail latency can move from “GC pause” to “allocation stall”.

---

### 4. CPU overhead

Concurrent collectors compete with application for CPU.

If CPU saturated:

- concurrent GC may lag;

- allocation stalls increase;

- throughput drops;

- latency still suffers.

Metrics:

- CPU user/system;

- GC thread CPU;

- JFR method/GC timeline;

- container throttling;

- cgroup CPU quota;

- GC cycle durations.

Senior-нюанс: ZGC/Shenandoah need CPU headroom. They are not free.

---

### 5. Heap headroom

Headroom is not optional.

If live set = 3 GB and allocation spikes are 1 GB/sec, a 4 GB heap may be too small even if after-GC heap seems “only 3 GB”.

Need:

- live set;

- allocation rate;

- GC cycle duration;

- worst-case burst;

- safety margin.

Senior-нюанс: low latency often prefers more memory to avoid stalls.

---

## Production migration workflow

### Step 1 — prove GC is the bottleneck

Before switching collector:

- GC logs show long G1 pauses?

- JFR shows latency correlates with GC?

- tracing excludes downstream?

- thread dumps exclude pool starvation/locks?

- heap dump excludes leak?

- CPU headroom available?

---

### Step 2 — baseline G1

Measure:

- p50/p95/p99/p999;

- throughput;

- CPU;

- RSS;

- heap after GC;

- allocation rate;

- Full GC count;

- humongous objects;

- GC overhead;

- direct/metaspace/code cache;

- container OOM risk.

---

### Step 3 — test ZGC/Shenandoah

Same workload, same hardware, same warmup.

Change only collector/memory flags.

Measure:

- p99/p999 latency;

- throughput regression;

- CPU increase;

- memory/RSS increase;

- allocation stalls;

- GC cycle behavior;

- startup/warmup;

- container stability.

---

### Step 4 — decide

Switch if:

- tail latency improves materially;

- throughput hit acceptable;

- CPU/memory budget acceptable;

- no allocation stalls/degenerated/full collections;

- ops runbook ready;

- rollback ready.

Do not switch if:

- latency root cause is elsewhere;

- CPU already saturated;

- heap headroom insufficient;

- collector support uncertain;

- evidence inconclusive.

---

## Production case

Сценарий для самостоятельного разбора:

> Сервис на G1 имеет heap 12 GB и p99.9 spikes до 1.5s во время mixed GC. Команда переключила на ZGC с тем же `-Xmx12g`, p99.9 стал лучше, но появились allocation stalls при nightly batch. CPU usage вырос с 55% до 85%, а container CPU throttling начался в peak. JFR показал allocation spike от JSON report generation, а heap headroom during concurrent GC оказался недостаточным.

Разбери сам:

1. Почему ZGC уменьшил GC pauses?

2. Почему появились allocation stalls?

3. Почему same `Xmx` может быть недостаточно?

4. Почему CPU headroom стал критичен?

5. Что покажет GC log?

6. Что покажет JFR allocation profile?

7. Как исправить report generation?

8. Увеличивать heap или уменьшать allocation burst?

9. Почему container CPU throttling опасен для concurrent GC?

10. Какой rollback/experiment plan?

11. Что сравнить с Shenandoah/G1?

12. Какие alerts добавить?

Ожидаемый Senior-вывод: low-pause collector перенёс проблему из long STW pauses в concurrent GC/headroom/CPU domain. Это прогресс только если новый trade-off подходит SLA.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **Low pause is not no cost**

   Barriers, CPU, memory headroom and concurrent work are the price.

2. **ZGC/Shenandoah не чинят leaks**

   Reachable garbage remains live.

3. **Heap headroom is the main tuning lever**

   Especially for concurrent collectors.

4. **Allocation stalls are latency events**

   Even if GC pauses are tiny, app can stall on allocation.

5. **G1 vs ZGC/Shenandoah is workload-specific**

   G1 may win throughput/efficiency where pauses acceptable.

6. **Vendor/JDK matters for Shenandoah**

   Always verify actual support and production readiness.

7. **Java version matters for ZGC generational mode**

   Java 24+ removed non-generational ZGC mode.

8. **GC switch requires full incident hypothesis**

   Not a default reflex.

---

## Типичные ошибки и антипаттерны

### 1. “Поставим ZGC, и всё станет быстрее”

Почему плохо:

- ZGC targets latency, not guaranteed throughput improvement;

- CPU overhead may rise;

- memory headroom needed;

- bottleneck may be DB/locks.

---

### 2. Same tiny heap after switching

```bash

G1: 4g

ZGC: 4g

```

Почему может быть плохо:

- concurrent collector needs headroom;

- allocation during GC cycle must fit;

- allocation stalls possible.

---

### 3. No GC logs/JFR before migration

Почему плохо:

- no baseline;

- no proof GC was bottleneck;

- no before/after;

- cannot defend trade-off.

---

### 4. Ignoring CPU throttling

Почему плохо:

- concurrent GC needs CPU;

- cgroup throttling makes cycle longer;

- allocation stalls increase;

- p99 may worsen.

---

### 5. Treating Shenandoah availability as universal

Почему плохо:

- vendor/build differences;

- Oracle builds historically did not ship Shenandoah;

- need runtime verification.

---

### 6. Using experimental generational Shenandoah accidentally

```bash

-XX:+UnlockExperimentalVMOptions

-XX:ShenandoahGCMode=generational

```

Почему риск:

- experimental mode;

- heuristics may need tuning;

- operational support unclear.

---

### 7. Enabling huge pages without OS validation

Почему плохо:

- setup complexity;

- THP latency spikes;

- container interactions;

- bad comparison between collectors.

---

### 8. Ignoring throughput hit

Почему плохо:

- p99 improved but capacity falls;

- need more nodes;

- cost increases;

- CPU saturates.

---

### 9. Using low-pause collector for batch without reason

Почему плохо:

- Parallel/G1 may give better throughput/cost;

- pauses irrelevant for batch;

- CPU overhead not justified.

---

### 10. Calling Full GC “normal” under ZGC/Shenandoah

Почему плохо:

- serious fallback signal;

- root cause capacity/leak/allocation/explicit GC;

- must investigate.

---

## Практика руками

### Задача 1 — verify collector

Запусти:

```bash

java -XX:+UseZGC -Xlog:gc -version

java -XX:+UseShenandoahGC -Xlog:gc -version

```

Результат:

- увидеть actual collector;

- понять vendor/build support;

- записать Java version.

---

### Задача 2 — G1 vs ZGC vs Shenandoah latency

Один workload:

- high allocation;

- moderate live set;

- latency measurement.

Сравни:

```bash

-XX:+UseG1GC

-XX:+UseZGC

-XX:+UseShenandoahGC

```

Результат:

- p99/p999;

- throughput;

- CPU;

- RSS;

- GC logs.

---

### Задача 3 — heap headroom experiment

Для ZGC/Shenandoah запусти same workload с:

```bash

-Xmx2g

-Xmx4g

-Xmx8g

```

Результат:

- allocation stalls;

- GC frequency;

- RSS;

- latency;

- explain headroom.

---

### Задача 4 — allocation spike

Сделай endpoint/job, который генерирует large JSON/byte[] burst.

Результат:

- JFR allocation profile;

- GC logs;

- compare G1 vs ZGC/Shenandoah;

- propose streaming/chunking.

---

### Задача 5 — CPU throttling

В container ограничь CPU.

Запусти low-pause GC workload.

Результат:

- GC cycle longer;

- allocation stalls risk;

- p99 impact;

- explain CPU headroom.

---

### Задача 6 — ZGC SoftMaxHeapSize

Запусти:

```bash

-Xmx5g -XX:SoftMaxHeapSize=3g -XX:+UseZGC

```

Результат:

- observe heap behavior;

- explain soft vs hard limit;

- test burst behavior.

---

### Задача 7 — ZGC uncommit

Сравни:

```bash

-XX:+UseZGC

-XX:+UseZGC -XX:-ZUncommit

-Xms=Xmx

```

Результат:

- RSS behavior;

- latency stability;

- startup/memory trade-off.

---

### Задача 8 — Shenandoah degenerated/full lab

На маленьком heap и high allocation pressure спровоцируй bad mode.

Результат:

- найти degenerated/full in logs;

- explain why cycle failed;

- propose headroom/allocation fix.

---

### Задача 9 — GC log parsing

Для ZGC/Shenandoah выпиши:

- pause times;

- concurrent phase durations;

- allocation stalls;

- full/degenerated;

- heap before/after;

- CPU real/user/sys.

Результат:

- short GC report.

---

### Задача 10 — JFR correlation

Сними JFR для latency spike.

Результат:

- allocation events;

- GC events;

- CPU;

- socket/locks;

- доказать, что spike is/is not GC.

---

### Задача 11 — huge pages experiment

На dev/stage проверь large pages / THP.

Результат:

- latency;

- throughput;

- startup;

- OS config notes;

- decide whether worth ops complexity.

---

### Задача 12 — migration ADR

Напиши ADR:

- why migrate from G1;

- chosen collector;

- expected benefit;

- flags;

- memory budget;

- measurements;

- risks;

- rollback;

- alerts.

Результат:

- production-grade decision doc.

---

## Interview questions

1. Что такое ZGC?

2. Что такое Shenandoah?

3. Чем low-pause collector отличается от throughput collector?

4. Почему ZGC/Shenandoah pause time меньше зависит от heap size?

5. Что значит concurrent marking?

6. Что значит concurrent relocation/evacuation?

7. Что такое load barrier?

8. Что такое store barrier?

9. Что такое colored pointer?

10. Что такое Load Reference Barrier в Shenandoah?

11. Почему barriers имеют overhead?

12. Почему low-pause GC требует heap headroom?

13. Что такое allocation stall?

14. Почему allocation stall может испортить p99?

15. Что такое degenerated collection in Shenandoah?

16. Что такое Full GC fallback?

17. Почему Full GC в low-pause collector плохой сигнал?

18. Как включить ZGC?

19. Как включить Shenandoah?

20. Как проверить, что collector реально используется?

21. Что изменилось с ZGC в Java 24?

22. Что такое Generational ZGC?

23. Зачем ZGC стал generational?

24. Что такое `SoftMaxHeapSize`?

25. Что делает `ZUncommit`?

26. Когда `Xms=Xmx` useful with ZGC?

27. Когда `AlwaysPreTouch` useful?

28. Какие риски у THP/huge pages?

29. Что такое Generational Shenandoah?

30. Почему generational Shenandoah надо обсуждать с JDK version?

31. Как Shenandoah cycle выглядит по phases?

32. Чем Shenandoah evacuation отличается от G1?

33. Чем ZGC отличается от G1?

34. Чем Shenandoah отличается от G1?

35. Чем ZGC отличается от Shenandoah?

36. Когда G1 лучше?

37. Когда ZGC лучше?

38. Когда Shenandoah лучше?

39. Почему Parallel GC может быть лучше для batch?

40. Какие метрики собрать before/after GC switch?

41. Как читать ZGC logs?

42. Как читать Shenandoah logs?

43. Что смотреть в JFR?

44. Как понять, что проблема не GC?

45. Почему CPU headroom важен?

46. Почему container throttling опасен?

47. Почему same heap size may fail after GC switch?

48. Почему low-pause GC не лечит memory leak?

49. Как построить migration ADR?

50. Какой rollback plan нужен?

---

## Follow-up вопросы с подвохом

1. Если ZGC pauses <1ms, значит ли p99 всегда <1ms?

2. Если GC pauses исчезли, может ли latency остаться высокой?

3. Если heap after GC низкий, может ли allocation stall случиться?

4. Если CPU 90%, стоит ли переходить на ZGC?

5. Если G1 pauses 50ms, нужен ли ZGC?

6. Если сервис batch, нужен ли Shenandoah?

7. Если `-XX:+UseZGC` в Java 25, это non-generational или generational?

8. Если добавить `-XX:+ZGenerational` в Java 25, это нужно?

9. Если Shenandoah не стартует, что проверить?

10. Если Shenandoah low-pause, значит ли vendor support одинаковый?

11. Если low-pause collector uses barriers, где платится overhead?

12. Если Full GC случился под ZGC/Shenandoah, можно ли игнорировать?

13. Если ZGC requires more headroom, почему memory usage вырос?

14. Если throughput упал, migration failed?

15. Если p99 улучшился, but node cost doubled, что делать?

16. Если THP improves throughput, can it still hurt latency?

17. Если JFR shows allocation spike, это GC issue или app issue?

18. Если old live set huge, поможет ли generational mode?

19. Если objects do not follow generational hypothesis, что может случиться?

20. Как доказать, что switch from G1 justified?

---

## Шпаргалка на 30 секунд

- ZGC/Shenandoah are low-pause collectors.

- They do expensive GC work concurrently with application.

- They reduce STW pause dependence on heap size.

- Price: barriers, CPU overhead, memory/headroom, more complex diagnostics.

- ZGC uses colored pointers and load/store barriers.

- Java 24+ ZGC is generational-only via `-XX:+UseZGC`.

- Shenandoah uses regional heap and Load Reference Barrier; concurrent evacuation/update refs.

- Shenandoah availability depends on JDK vendor/build.

- Allocation stalls/degenerated/full collections are serious signs.

- Low-pause GC does not fix leaks, allocation bursts, DB waits or CPU saturation.

- Migration requires before/after data: p99/p999, throughput, CPU, RSS, allocation rate, GC logs, JFR.

- Choose G1/ZGC/Shenandoah by SLA and workload, not fashion.

---

## Что почитать дальше

1. [Oracle Java 25 — Z Garbage Collector](https://docs.oracle.com/en/java/javase/25/gctuning/z-garbage-collector.html)

   ZGC tuning: heap size, `SoftMaxHeapSize`, uncommit, large pages, Java 24 generational note.

2. [JEP 377 — ZGC Production](https://openjdk.org/jeps/377)

   ZGC became product feature in JDK 15; history, platform support, key features.

3. [JEP 439 — Generational ZGC](https://openjdk.org/jeps/439)

   Generational design: young/old generations, colored pointers, load/store barriers, remembered sets.

4. [JEP 474 — ZGC Generational Mode by Default](https://openjdk.org/jeps/474)

   Java 23: generational mode became default for ZGC.

5. [JEP 490 — Remove Non-Generational ZGC](https://openjdk.org/jeps/490)

   Java 24: non-generational ZGC removed; `UseZGC` uses generational mode.

6. [JEP 379 — Shenandoah Production](https://openjdk.org/jeps/379)

   Shenandoah as production low-pause collector.

7. [OpenJDK Shenandoah Wiki](https://wiki.openjdk.org/display/shenandoah/Main)

   Shenandoah phases, implementation overview, diagnostics, support notes.

8. [JEP 404 — Generational Shenandoah Experimental](https://openjdk.org/jeps/404)

   Experimental generational Shenandoah design and goals.

9. [[05_JVM_Performance_Debug/G1 GC|G1 GC]]

   Baseline collector to compare against.

10. GC Logs Analysis

   Practical log reading for production incidents.

11. [[05_JVM_Performance_Debug/JFR Basics|JFR Basics]]

   Timeline and allocation correlation.

---

## Недостающие смежные темы

- [[05_JVM_Performance_Debug/G1 GC|G1 GC]]

- GC Logs Analysis

- [[05_JVM_Performance_Debug/JFR Basics|JFR Basics]]

- JFR Allocation Profiling

- [[05_JVM_Performance_Debug/Garbage Collection Overview|Garbage Collection Overview]]

- [[05_JVM_Performance_Debug/JVM Tuning Flags|JVM Tuning Flags]]

- Kubernetes JVM Memory

- Allocation Stalls

- ZGC Deep Dive

- Shenandoah Deep Dive

- Low Latency JVM

- Heap Headroom

- Huge Pages

- Object Allocation and Escape Analysis

- Memory Leak Diagnostics

- Production GC Migration ADR

---

## Критерии закрытия темы

- [ ] Могу объяснить ZGC за 60 секунд.

- [ ] Могу объяснить Shenandoah за 60 секунд.

- [ ] Могу объяснить low-pause vs throughput trade-off.

- [ ] Могу объяснить barriers.

- [ ] Могу объяснить colored pointers на Senior-уровне.

- [ ] Могу объяснить Shenandoah LRB.

- [ ] Могу объяснить heap headroom.

- [ ] Могу объяснить allocation stalls.

- [ ] Могу объяснить degenerated/full collections.

- [ ] Могу сравнить G1/ZGC/Shenandoah.

- [ ] Могу собрать baseline flags for ZGC/Shenandoah.

- [ ] Могу прочитать базовые GC logs.

- [ ] Могу использовать JFR для before/after.

- [ ] Могу выполнить hands-on задачи 1, 2, 3, 8, 9, 10, 12.

- [ ] Могу ответить на 40+ вопросов выше без подглядывания.

---

## Самооценка

| Критерий | 0 | 1 | 2 | 3 | 4 | 5 |

|---|---:|---:|---:|---:|---:|---:|

| ZGC model | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Shenandoah model | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Barriers/headroom | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| GC logs/JFR diagnostics | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Migration decision | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Production trade-offs | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Готов к Senior follow-up | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

---

## Связанные темы

- [[05_JVM_Performance_Debug/G1 GC|G1 GC]]

- GC Logs Analysis

- [[05_JVM_Performance_Debug/JFR Basics|JFR Basics]]

- JFR Allocation Profiling

- [[05_JVM_Performance_Debug/Garbage Collection Overview|Garbage Collection Overview]]

- [[05_JVM_Performance_Debug/JVM Tuning Flags|JVM Tuning Flags]]

- Kubernetes JVM Memory

- Allocation Stalls

- ZGC Deep Dive

- Shenandoah Deep Dive

- Low Latency JVM

- Heap Headroom

- Huge Pages

- Object Allocation and Escape Analysis

- Memory Leak Diagnostics

- Production GC Migration ADR
