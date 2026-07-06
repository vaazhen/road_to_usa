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

# G1 GC — тренажёр Senior-уровня

> Формат: **без готовых решений к вопросам**.

> Цель: понимать G1 не как “дефолтный GC”, а как region-based, mostly-concurrent, pause-target-oriented collector: regions, evacuation, remembered sets, young/mixed cycles, concurrent marking, SATB, humongous objects, evacuation failure, Full GC fallback, tuning flags, GC logs и production-debugging latency/OOM incidents.

---

## TL;DR

G1 GC — Garbage-First collector, дефолтный GC в современных HotSpot/JDK. Он делит heap на равные regions, собирает не весь heap сразу, а collection set regions, стараясь укладываться в pause-time target. G1 работает generationally: young-only collections, concurrent marking, mixed collections для old regions. Главный Senior-фокус: читать GC logs, понимать evacuation/copy cost, remembered sets, humongous allocation, Full GC причины, `MaxGCPauseMillis` как goal, а не гарантию, и не пытаться “лечить GC” без object allocation/lifetime профиля.

---

## Mental model

Представь город, разделённый на кварталы.

Старые GC часто думали большими районами: young generation, old generation как крупные contiguous пространства. G1 режет город на одинаковые кварталы-regions. Каждый квартал может быть eden, survivor, old, humongous или свободным.

Когда нужно убрать мусор, G1 не обязательно чистит весь город. Он выбирает набор кварталов, где уборка наиболее выгодна: много мусора, мало живых объектов, меньше связей. Это и есть “garbage-first”: сначала регионы, где больше всего reclaim benefit.

Но уборка квартала делается через эвакуацию: живые объекты копируются в другие регионы, ссылки переписываются, старый регион освобождается. Если живых объектов много, копировать дорого. Если много cross-region references, remembered sets дороги. Если объекты огромные, они живут особым режимом и могут ломать картину пауз/фрагментации.

Где метафора ломается: G1 не real-time collector. Он пытается уложиться в pause target с высокой вероятностью, но не гарантирует каждую паузу.

---

## Как это работает внутри

### 1. Где G1 находится среди GC

G1 — default collector в современных JDK. Он был сделан default для server configurations в Java 9.

Идея G1:

- сбалансировать latency и throughput;

- дать более предсказуемые паузы, чем throughput-oriented collectors;

- работать с большими heaps;

- выполнять часть работы concurrent with application;

- compact heap через evacuation;

- избегать long full-heap pauses в нормальном режиме.

Senior-нюанс: G1 — balanced default, но не “лучший для всех”. Для ultra-low latency смотри ZGC/Shenandoah; для максимального throughput иногда Parallel GC может быть релевантен.

---

### 2. G1 не real-time

`-XX:MaxGCPauseMillis=200` — это target/goal, а не SLA guarantee.

G1 строит prediction model на основе прошлых пауз и выбирает объём работы в pause так, чтобы с высокой вероятностью уложиться.

Но target может быть нарушен из-за:

- слишком много live data;

- большой young generation;

- humongous objects;

- evacuation failure;

- reference processing;

- remembered set processing;

- overloaded CPU;

- THP/OS stalls;

- log I/O;

- слишком маленький heap;

- allocation rate выше, чем GC успевает обработать.

---

### 3. Region-based heap

Heap разбивается на равные regions.

Region может быть:

- eden;

- survivor;

- old;

- humongous;

- free.

Особенность:

- young и old generations logical/virtual, не обязательно contiguous;

- eden/survivor/old regions могут лежать non-contiguously;

- allocation обычно идёт в eden;

- humongous objects directly allocated into old/humongous regions.

Senior-нюанс: G1 думает regions, а не contiguous young/old spaces как в старых mental models.

---

### 4. Region size

Region size выбирается ergonomically, но можно задать:

```bash

-XX:G1HeapRegionSize=16m

```

Практические эффекты:

- меньше region size → больше regions, точнее granularity, больше remembered set overhead;

- больше region size → меньше regions/RSet overhead, но крупнее granularity;

- humongous threshold = object size >= 1/2 region;

- увеличение region size может уменьшить количество humongous objects.

Senior-нюанс: не трогай region size первым делом. Сначала GC logs/JFR/allocation profile.

---

### 5. Young GC / Evacuation Pause

Normal young collection:

- stop-the-world;

- eden + survivor regions становятся collection set;

- live objects evacuated into survivor/old;

- references updated;

- freed regions reused.

GC log часто выглядит так:

```text

Pause Young (Normal) (G1 Evacuation Pause)

```

Что влияет на pause:

- сколько live objects надо скопировать;

- root scanning;

- remembered sets;

- reference processing;

- object copy;

- CPU availability;

- number of GC threads.

Senior-нюанс: pause time young GC roughly correlates with live data to evacuate, not simply allocated garbage.

---

### 6. Collection Set

Collection set / CSet — regions, которые G1 выбрал для collection в данной pause.

В CSet могут быть:

- young regions;

- old candidate regions;

- humongous regions с ограничениями.

G1 выбирает regions по expected efficiency:

- сколько reclaim space;

- сколько live data to copy;

- connectivity/cross-region refs;

- predicted pause cost;

- pause target.

“Garbage-first” = regions with best reclaim efficiency are preferred.

---

### 7. Evacuation

Evacuation = live objects from CSet copied into destination regions.

Плюсы:

- compaction;

- освобождение целых regions;

- уменьшение fragmentation for normal objects.

Минусы:

- copying live objects costs pause time;

- need update references;

- need remembered sets;

- evacuation failure possible.

Senior-нюанс: если heap заполнен live data, G1 не может магически “быстро собрать мусор”. Мусора мало — reclaim мало, copying live data дорого.

---

### 8. Remembered Sets

G1 должен знать references from outside CSet into CSet.

Для этого у regions есть remembered sets / RSets.

Зачем:

- не сканировать весь heap при каждой young/mixed collection;

- найти external references в selected regions;

- корректно update references после evacuation.

Цена:

- memory overhead;

- CPU overhead;

- concurrent refinement;

- pause phases `Merge Heap Roots`, `Scan Heap Roots`.

Senior-нюанс: high RSet/heap roots time часто означает много cross-region references, large object graph, card refinement pressure, bad object topology.

---

### 9. Write barriers / cards

Когда application writes reference field, JVM barrier помечает card/записывает информацию, чтобы G1 мог обновить remembered sets.

Это даёт overhead в mutator threads.

Senior-level:

- G1 не бесплатен для application throughput;

- concurrent remembered set refinement может потреблять CPU;

- tuning иногда двигает часть работы между concurrent phase и pause.

---

### 10. G1 cycle overview

High-level phases:

1. **Young-Only phase**

   Normal young GCs; objects promote gradually to old.

2. **Concurrent Start**

   Young GC that also starts concurrent marking when IHOP threshold reached.

3. **Concurrent Marking**

   G1 marks live objects in old regions concurrently with application.

4. **Remark**

   Stop-the-world pause to finalize marking, process references, class unloading.

5. **Cleanup**

   Stop-the-world pause to decide if space-reclamation/mixed phase follows and reclaim empty regions.

6. **Space-Reclamation phase / Mixed GCs**

   Young collections that also include selected old regions.

7. Cycle repeats.

Senior-нюанс: old generation reclamation in G1 обычно не “один old GC”, а серия mixed young collections.

---

### 11. Concurrent marking and SATB

G1 marking uses SATB — Snapshot-At-The-Beginning.

Идея:

- на Concurrent Start берётся virtual snapshot of heap;

- objects live at snapshot start считаются live during marking;

- objects that become dead during marking may still be treated as live until next cycle;

- this can retain some garbage longer;

- reduces remark latency compared with alternatives.

Senior-нюанс: “concurrent” не значит zero overhead. Marking threads конкурируют с application за CPU.

---

### 12. IHOP

IHOP = Initiating Heap Occupancy Percent.

Это threshold old generation occupancy, при котором G1 запускает concurrent marking.

По умолчанию G1 использует Adaptive IHOP:

- смотрит, сколько длится marking;

- смотрит allocation rate into old;

- пытается начать marking sufficiently early;

- чтобы mixed collections начали reclaim до того, как heap заполнится.

Если marking не успевает — возможны evacuation failure / Full GC.

Flags:

```bash

-XX:InitiatingHeapOccupancyPercent=30

-XX:-G1UseAdaptiveIHOP

```

Senior-нюанс: manual IHOP tuning — не первый шаг. Сначала понять, почему adaptive prediction не успевает: allocation spikes, humongous, small heap, old promotion, CPU starvation.

---

### 13. Mixed collections

Mixed GC = young collection + selected old regions.

Цель:

- reclaim old regions identified by marking as efficient candidates;

- spread old gen cleanup across several pauses;

- stay near pause target.

Related flags:

```bash

-XX:G1MixedGCCountTarget

-XX:G1MixedGCLiveThresholdPercent

-XX:G1HeapWastePercent

```

Senior-нюанс: если mixed collections too long, G1 может собирать слишком дорогие old regions или young part itself слишком большой.

---

### 14. Full GC in G1

Full GC in G1 — плохой fallback, обычно stop-the-world full heap compaction.

Лог:

```text

Pause Full (G1 Compaction Pause)

```

Причины:

- marking не успел завершиться;

- allocation rate too high;

- humongous fragmentation;

- evacuation failure;

- `System.gc()` / external tools;

- too small heap;

- native/JNI pinning scenarios.

Senior-нюанс: Full GC в G1 — сигнал, что нормальный concurrent/evacuation cycle не успел/не смог справиться.

---

### 15. Evacuation Failure

Evacuation failure = G1 не смог переместить объекты во время evacuation.

Причины:

- нет enough free/to-space;

- pinned objects;

- too much live data;

- heap too small;

- marking started too late.

Лог:

```text

Pause Young (Normal) (G1 Evacuation Pause) (Evacuation Failure: Allocation/Pinned)

```

Worst case: если не удалось освободить достаточно места — Full GC.

Senior-нюанс: evacuation failure почти всегда надо расследовать как capacity/timing/live-data problem, а не просто увеличивать pause target.

---

### 16. Humongous Objects

Humongous object = object size >= half a G1 region.

Поведение:

- allocated directly into old/humongous regions;

- занимает contiguous sequence of regions;

- leftover space in last region wasted until object reclaimed;

- usually not moved;

- reclaimed during Remark/Full GC or special eager reclaim cases;

- allocation can trigger concurrent marking early.

Типичные источники:

- large byte arrays;

- huge JSON/String buffers;

- large `byte[]` responses;

- big images/files in memory;

- batch lists;

- compression buffers;

- serialization buffers;

- `StringBuilder` exploding.

Senior-нюанс: humongous allocation incident часто лечится application-level streaming/chunking, а не GC flag.

---

### 17. Young generation sizing

G1 dynamically sizes young generation to meet pause target.

Do not force fixed young gen with:

```bash

-Xmn

-XX:NewRatio

```

Это может отключить/сломать pause-time control.

Better initial tuning:

```bash

-Xmx<size>

-XX:MaxGCPauseMillis=<goal>

```

Senior-нюанс: “поставим Xmn как в Parallel GC” — часто wrong migration habit.

---

### 18. `MaxGCPauseMillis`

Flag:

```bash

-XX:MaxGCPauseMillis=200

```

Смысл:

- soft pause time goal;

- влияет на sizing young generation/CSet;

- lower value may reduce pause length but increase GC frequency/overhead;

- too aggressive value can hurt throughput.

Senior-нюанс: если поставить 20ms без достаточного heap/CPU и high allocation rate, ты не получил low latency; ты получил постоянный GC pressure.

---

### 19. Heap sizing

Basic options:

```bash

-Xms4g

-Xmx4g

```

Почему often set equal in production:

- меньше heap resizing;

- более стабильные pauses;

- меньше OS memory allocation during runtime;

- проще capacity planning.

`AlwaysPreTouch`:

```bash

-XX:+AlwaysPreTouch

```

Плюс:

- переносит cost backing memory to startup;

- может сделать pauses more consistent.

Минус:

- slow startup;

- touches whole heap upfront.

---

### 20. G1 tuning defaults mindset

General recommendation:

- start with defaults;

- set `-Xmx`;

- optionally `-Xms = -Xmx`;

- set realistic `MaxGCPauseMillis`;

- enable GC logs;

- analyze before tuning.

Не начинай с:

- ручной young gen;

- десятков legacy CMS flags;

- tuning flags из StackOverflow;

- blindly increasing heap;

- blindly decreasing pause target.

---

### 21. GC logging

Baseline for modern JDK:

```bash

-Xlog:gc*,gc+heap=info,gc+phases=debug:file=gc.log:time,uptime,level,tags

```

Более лёгкий вариант:

```bash

-Xlog:gc*:file=gc.log:time,uptime,level,tags

```

Что смотреть:

- pause type;

- cause;

- before/after heap;

- duration;

- young/survivor/old/humongous regions;

- concurrent cycle start/end;

- remark/cleanup;

- evacuation failure;

- Full GC;

- allocation rate;

- promotion rate;

- to-space exhaustion;

- phase breakdown.

---

### 22. Common GC log patterns

Examples:

```text

Pause Young (Normal) (G1 Evacuation Pause)

```

Обычный young GC.

```text

Pause Young (Concurrent Start) (G1 Evacuation Pause)

```

Young GC, который запускает concurrent marking.

```text

Pause Remark

```

Finalize marking, reference processing, class unloading.

```text

Pause Cleanup

```

Cleanup after marking, choose next phase.

```text

Pause Young (Mixed) (G1 Evacuation Pause)

```

Young + selected old regions.

```text

Pause Full (G1 Compaction Pause)

```

Bad fallback; investigate.

---

### 23. JFR for G1

JFR полезен для:

- GC pauses;

- allocation in new TLAB/outside TLAB;

- object allocation samples;

- heap summary;

- promotion;

- old object sample;

- reference processing;

- CPU during GC;

- safepoint pauses;

- thread allocation profiles.

Commands:

```bash

jcmd <pid> JFR.start name=gc settings=profile filename=recording.jfr

jcmd <pid> JFR.stop name=gc

```

Senior-нюанс: GC log показывает что случилось с GC; JFR помогает понять, кто создаёт объекты.

---

### 24. Application-level causes

GC tuning вторичен, если приложение:

- создаёт слишком много temporary objects;

- держит гигантские caches без bounds;

- строит huge JSON in memory;

- копирует byte arrays;

- делает batch processing без chunking;

- держит millions of long-lived objects;

- создаёт high-cardinality maps;

- хранит request context/leaks;

- использует unbounded queues;

- держит references accidental через listeners/static fields.

Senior-правило: сначала allocation/lifetime profile, потом flags.

---

### 25. G1 vs ZGC/Shenandoah/Parallel

G1:

- balanced default;

- good throughput + moderate predictable pauses;

- region-based, mostly concurrent;

- pauses still tied to live data evacuation.

ZGC/Shenandoah:

- lower latency goals;

- more concurrent relocation/marking;

- different overhead/trade-offs;

- useful for very low pause requirements.

Parallel GC:

- throughput-oriented;

- bigger stop-the-world pauses;

- may win for batch jobs where pause latency irrelevant.

Senior-нюанс: выбор GC = workload decision, not fashion.

---

## Senior answer (30-60 секунд на собесе)

Собери ответ сам по этой структуре:

1. Что такое G1 и почему называется Garbage-First.

2. Скажи, что это default balanced collector, not real-time.

3. Объясни region-based heap.

4. Объясни young/mixed/full phases.

5. Объясни evacuation и collection set.

6. Объясни remembered sets and cross-region references.

7. Объясни concurrent marking + SATB.

8. Объясни humongous objects.

9. Назови tuning-first principles: defaults, Xmx, pause target, GC logs, JFR, app allocation profile.

10. Назови production-problems: Full GC, evacuation failure, humongous fragmentation, too aggressive pause target, high allocation rate, unbounded caches.

---

## Production case

Сценарий для самостоятельного разбора:

> После релиза p99 latency вырос с 180ms до 2.5s. В GC logs появились `Pause Full (G1 Compaction Pause)` и много строк `Humongous regions: 120->118`. Релиз добавил endpoint, который собирает большой JSON report в один `String`/`byte[]`, а потом отправляет клиенту. Heap 4 GB, region size 4 MB, значит objects >= 2 MB стали humongous. На нагрузке humongous allocations вызвали fragmentation и premature marking/full GC.

Разбери сам:

1. Почему это проявилось как p99 latency, а не average latency?

2. Почему large JSON/byte[] стали humongous?

3. Как region size связан с humongous threshold?

4. Почему humongous objects difficult for G1?

5. Что покажет GC log?

6. Что покажет JFR allocation profile?

7. Почему увеличение `MaxGCPauseMillis` не root fix?

8. Почему увеличение heap может временно помочь?

9. Как исправить application-level: streaming/chunking/pagination/compression buffer reuse?

10. Когда менять `G1HeapRegionSize`?

11. Какие regression tests добавить?

12. Какие alerts добавить?

Ожидаемый Senior-вывод: GC incident часто начинается в allocation pattern, а не в collector bug.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **G1 — не real-time**

   `MaxGCPauseMillis` — goal, а не жёсткий SLA.

2. **G1 думает regions, а не contiguous generations**

   Young/old — logical sets of regions.

3. **Evacuation cost зависит от live data**

   Много мусора дешево; много живых объектов дорого.

4. **Remembered sets — hidden tax of region model**

   Cross-region references стоят памяти/CPU/pause time.

5. **Humongous objects — отдельная production-тема**

   Большие arrays/strings/buffers могут создавать fragmentation и Full GC.

6. **Full GC в G1 — fallback**

   Его надо расследовать, а не считать нормальным.

7. **Young gen не надо фиксировать старым тюнингом**

   G1 сам регулирует young size для pause-time control.

8. **GC logs без allocation profile неполны**

   Нужно знать не только “GC долго”, но и “кто создаёт/держит объекты”.

---

## Типичные ошибки и антипаттерны

### 1. Считать `MaxGCPauseMillis` гарантией

```bash

-XX:MaxGCPauseMillis=50

```

Почему плохо:

- это target;

- слишком агрессивный target увеличивает GC frequency;

- throughput может упасть;

- p99 всё равно может нарушаться.

---

### 2. Миграция старых CMS flags

```bash

-XX:NewRatio=...

-Xmn...

-XX:CMSInitiatingOccupancyFraction=...

```

Почему плохо:

- часть flags не работает/игнорируется;

- часть ломает G1 ergonomics;

- fixed young gen disables pause-time control;

- надо начинать с defaults.

---

### 3. Лечить humongous только heap size

```bash

-Xmx4g -> -Xmx8g

```

Почему частично:

- может дать больше breathing room;

- не убирает large allocation pattern;

- fragmentation может вернуться;

- application-level streaming/chunking часто лучше.

---

### 4. Безлимитный cache

```java

Map<String, byte[]> cache = new ConcurrentHashMap<>();

```

Почему плохо:

- long-lived objects растут;

- old gen pressure;

- mixed collections дороже;

- eventually Full GC/OOM.

---

### 5. Huge batch in memory

```java

List<Row> rows = repository.loadAll();

String json = objectMapper.writeValueAsString(rows);

```

Почему плохо:

- много temporary objects;

- large arrays/strings;

- humongous risk;

- high allocation rate;

- лучше pagination/streaming/chunking.

---

### 6. Отключить GC logs в production

Почему плохо:

- incident без данных;

- невозможно понять pause types;

- невозможно доказать Full GC/evacuation failure;

- modern GC logging overhead обычно приемлем при разумной конфигурации.

---

### 7. Считать, что GC виноват всегда

Почему плохо:

- GC реагирует на allocation/lifetime;

- root cause может быть leak/cache/batch/retry storm;

- flags только маскируют симптомы.

---

### 8. Игнорировать OS/container

Почему плохо:

- CPU throttling удлиняет pauses;

- THP может создавать stalls;

- memory limit/container OOM;

- GC threads конкурируют с app threads;

- logs на медленный диск могут влиять.

---

## Практика руками

### Задача 1 — включить GC logs

Запусти любое Java-приложение с:

```bash

-Xms512m -Xmx512m -XX:+UseG1GC \

-Xlog:gc*,gc+heap=info,gc+phases=debug:file=gc.log:time,uptime,level,tags

```

Результат:

- найти young pauses;

- найти heap before/after;

- найти eden/survivor/old/humongous regions;

- найти phase breakdown.

---

### Задача 2 — allocation rate lab

Напиши loop, который создаёт много short-lived objects.

Результат:

- частые young GCs;

- понять eden evacuation;

- поменять allocation rate;

- посмотреть pause frequency.

---

### Задача 3 — live data cost

Создай много объектов и удерживай references в list/cache.

Результат:

- survivor/old рост;

- promotion;

- mixed collections;

- pause growth;

- объяснить live data vs garbage.

---

### Задача 4 — humongous object lab

Узнай region size из GC log.

Создай `byte[]` больше половины region.

Результат:

- увидеть humongous regions;

- поменять размер array;

- поменять `G1HeapRegionSize`;

- объяснить threshold.

---

### Задача 5 — Full GC trigger

Сделай constrained heap и high allocation/live retention.

Результат:

- получить evacuation failure или Full GC;

- найти `Pause Full`;

- объяснить причину;

- не использовать это в production.

---

### Задача 6 — MaxGCPauseMillis experiment

Запусти workload с:

```bash

-XX:MaxGCPauseMillis=20

-XX:MaxGCPauseMillis=200

-XX:MaxGCPauseMillis=500

```

Результат:

- pause frequency;

- throughput;

- p95/p99;

- объяснить goal vs trade-off.

---

### Задача 7 — Xms/Xmx effect

Сравни:

1. `-Xms256m -Xmx2g`;

2. `-Xms2g -Xmx2g`;

3. `-Xms2g -Xmx2g -XX:+AlwaysPreTouch`.

Результат:

- startup time;

- heap resizing;

- pause stability;

- OS memory behavior.

---

### Задача 8 — JFR allocation profile

Запусти JFR:

```bash

jcmd <pid> JFR.start name=gc settings=profile filename=gc.jfr

jcmd <pid> JFR.stop name=gc

```

Результат:

- top allocation sites;

- allocation outside TLAB;

- object allocation samples;

- связать allocation sites с GC pauses.

---

### Задача 9 — cache leak simulation

Сделай unbounded map cache, куда кладутся large objects.

Результат:

- old gen grows;

- mixed collections grow;

- Full GC/OOM risk;

- добавить Caffeine/max size/TTL conceptually.

---

### Задача 10 — read GC log incident

Возьми GC log и выпиши:

- max pause;

- count young/mixed/full;

- humongous regions trend;

- old occupancy trend;

- evacuation failures;

- reference processing time;

- CPU real/user/sys mismatch.

Результат:

- короткий GC incident report.

---

### Задача 11 — streaming vs buffering

Сравни:

1. собрать 100 MB JSON/string/byte[] в памяти;

2. писать chunks в stream.

Результат:

- allocation profile;

- humongous regions;

- latency;

- memory pressure;

- application-level fix.

---

### Задача 12 — compare G1 vs ZGC conceptually

На одном workload сравни:

- G1;

- ZGC.

Результат:

- pauses;

- throughput;

- memory overhead;

- сделать вывод, какой workload кому подходит.

---

## Interview questions

1. Что такое G1 GC?

2. Почему он называется Garbage-First?

3. Почему G1 стал default?

4. G1 real-time collector?

5. Что означает `MaxGCPauseMillis`?

6. Что такое region?

7. Какие типы regions есть в G1?

8. Почему young/old в G1 non-contiguous?

9. Что такое eden/survivor/old regions?

10. Что такое humongous region?

11. Как определяется humongous object?

12. Почему humongous objects опасны?

13. Что такое collection set?

14. Как G1 выбирает collection set?

15. Что такое evacuation?

16. Почему evacuation compacting?

17. Что такое remembered set?

18. Зачем G1 remembered sets?

19. Почему remembered sets стоят CPU/memory?

20. Что такое card table/card?

21. Что такое young-only phase?

22. Что такое Concurrent Start?

23. Что такое concurrent marking?

24. Что такое SATB?

25. Почему SATB может удерживать garbage до следующего цикла?

26. Что такое Remark pause?

27. Что такое Cleanup pause?

28. Что такое mixed collection?

29. Чем mixed collection отличается от young collection?

30. Что такое IHOP?

31. Что такое Adaptive IHOP?

32. Почему marking может не успеть?

33. Что такое evacuation failure?

34. Что такое Full GC в G1?

35. Почему Full GC в G1 плохой сигнал?

36. Что значит `Pause Full (G1 Compaction Pause)`?

37. Что значит `Pause Young (Mixed)`?

38. Что значит `Pause Young (Concurrent Start)`?

39. Почему нельзя фиксировать young gen через `Xmn` без причины?

40. Когда менять `G1HeapRegionSize`?

41. Как включить GC logs в JDK 17+?

42. Что смотреть в GC logs?

43. Что смотреть в JFR?

44. Как найти allocation hot spots?

45. Почему high allocation rate вызывает частые young GC?

46. Почему long-lived objects делают mixed GC дороже?

47. Почему unbounded cache — GC problem?

48. Как container CPU throttling влияет на GC pauses?

49. Когда выбрать ZGC вместо G1?

50. Когда Parallel GC может быть лучше G1?

---

## Follow-up вопросы с подвохом

1. Если `MaxGCPauseMillis=100`, может ли pause быть 500ms?

2. Если G1 default, значит ли это, что tuning не нужен никогда?

3. Если GC pauses длинные, всегда ли виноват GC?

4. Если young GC frequent, надо ли сразу увеличить heap?

5. Если old gen растёт, это всегда memory leak?

6. Если object умер во время SATB marking, может ли он быть reclaimed сразу?

7. Если object humongous, будет ли он двигаться как обычный object?

8. Почему увеличение region size может уменьшить humongous count?

9. Почему увеличение region size может ухудшить granularity?

10. Почему Full GC может случиться до полного heap exhaustion?

11. Почему available memory не гарантирует allocation humongous object?

12. Почему `System.gc()` может испортить latency?

13. Почему fixed young generation может отключить pause-time control?

14. Почему low pause target может снизить throughput?

15. Почему `Xms=Xmx` может сделать pauses стабильнее?

16. Почему `AlwaysPreTouch` увеличивает startup time?

17. Почему GC log real time может быть больше user+sys?

18. Почему GC logs на медленный диск могут влиять на pauses?

19. Почему JFR нужен вместе с GC logs?

20. Как понять, что root cause — application allocation pattern?

---

## Шпаргалка на 30 секунд

- G1 = region-based, generational, incremental, parallel, mostly concurrent, evacuating GC.

- Default collector; balanced latency/throughput, not real-time.

- Heap split into equal regions: eden/survivor/old/humongous/free.

- G1 selects collection set by reclaim efficiency — garbage-first.

- Young GC evacuates eden/survivor; Mixed GC also evacuates selected old regions.

- Remembered sets track cross-region references into collection set.

- Concurrent marking uses SATB.

- IHOP controls when marking starts; adaptive by default.

- Humongous object >= half region; allocated directly into old/humongous contiguous regions.

- Full GC in G1 is fallback and should be investigated.

- Start tuning with defaults, `Xmx`, realistic `MaxGCPauseMillis`, GC logs, JFR.

- Application allocation/lifetime often beats VM flag tuning.

---

## Что почитать дальше

1. [Oracle Java 25 — Garbage-First (G1) Garbage Collector](https://docs.oracle.com/en/java/javase/25/gctuning/garbage-first-g1-garbage-collector1.html)

   Основная документация: regions, collection cycle, remembered sets, collection set, SATB, humongous objects.

2. [Oracle Java 25 — Garbage-First Garbage Collector Tuning](https://docs.oracle.com/en/java/javase/25/gctuning/garbage-first-garbage-collector-tuning.html)

   Практический tuning guide: defaults, GC logs, Full GC, humongous fragmentation, latency/throughput tuning.

3. [JEP 248 — Make G1 the Default Garbage Collector](https://openjdk.org/jeps/248)

   Почему G1 сделали default в JDK 9 и какой был motivation/trade-off.

4. [Oracle Java — Java Flight Recorder Runtime Guide](https://docs.oracle.com/en/java/javase/25/jfapi/flight-recorder-runtime-guide.html)

   Для JFR-based анализа allocations, pauses, object pressure.

5. [OpenJDK Wiki / HotSpot GC](https://wiki.openjdk.org/display/HotSpot/GC)

   Дополнительные материалы по HotSpot GC internals.

6. JVM Memory Areas

   Heap/metaspace/thread stacks/direct memory как база перед GC.

7. GC Logs Analysis

   Отдельный граф для чтения real GC logs.

8. JFR Allocation Profiling

   Связать pause symptoms с allocation root causes.

---

## Недостающие смежные темы

- JVM Memory Areas

- GC Logs Analysis

- JFR Allocation Profiling

- [[05_JVM_Performance_Debug/ZGC and Shenandoah|ZGC]]

- [[05_JVM_Performance_Debug/ZGC and Shenandoah|Shenandoah GC]]

- Parallel GC

- Memory Leak Diagnostics

- [[05_JVM_Performance_Debug/Heap Dump Analysis|Heap Dump Analysis]]

- Metaspace

- Direct Memory

- Caffeine Cache Design

- Object Allocation and Escape Analysis

- Kubernetes JVM Memory

- Safepoints

---

## Критерии закрытия темы

- [ ] Могу объяснить G1 за 60 секунд.

- [ ] Могу объяснить region-based heap.

- [ ] Могу объяснить young/mixed/full GC.

- [ ] Могу объяснить evacuation.

- [ ] Могу объяснить remembered sets.

- [ ] Могу объяснить SATB.

- [ ] Могу объяснить IHOP.

- [ ] Могу объяснить humongous objects.

- [ ] Могу объяснить evacuation failure.

- [ ] Могу объяснить, почему Full GC в G1 — bad signal.

- [ ] Могу включить и прочитать GC logs.

- [ ] Могу использовать JFR для allocation profile.

- [ ] Могу отличить GC tuning problem от allocation/lifetime problem.

- [ ] Могу выполнить hands-on задачи 1, 4, 6, 8, 10, 11.

- [ ] Могу ответить на 40+ вопросов выше без подглядывания.

---

## Самооценка

| Критерий | 0 | 1 | 2 | 3 | 4 | 5 |

|---|---:|---:|---:|---:|---:|---:|

| G1 mental model | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Regions/evacuation/RSet | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Cycle phases | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Humongous/Full GC | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Logs/JFR diagnostics | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Production tuning | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Готов к Senior follow-up | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

---

## Связанные темы

- JVM Memory Areas

- GC Logs Analysis

- JFR Allocation Profiling

- [[05_JVM_Performance_Debug/ZGC and Shenandoah|ZGC]]

- [[05_JVM_Performance_Debug/ZGC and Shenandoah|Shenandoah GC]]

- Parallel GC

- Memory Leak Diagnostics

- [[05_JVM_Performance_Debug/Heap Dump Analysis|Heap Dump Analysis]]

- Metaspace

- Direct Memory

- Caffeine Cache Design

- Object Allocation and Escape Analysis

- Kubernetes JVM Memory

- Safepoints
