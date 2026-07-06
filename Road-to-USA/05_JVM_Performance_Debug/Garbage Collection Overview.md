---
type: skill
area: JVM
level: senior
status: weak
current_score: 2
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

# Garbage Collection Overview — тренажёр Senior-уровня

> Формат: **без готовых решений к вопросам**.

> Цель: понять GC как систему управления памятью и latency/throughput trade-off, а не как набор флагов. Этот граф — обзорная карта перед G1, ZGC, heap dump, GC logs, JFR и memory leak diagnostics.

---

## TL;DR

Garbage Collection автоматически управляет dynamic memory: выдаёт память под объекты, определяет, какие объекты ещё reachable, и освобождает unreachable memory для повторного использования. В HotSpot есть разные collectors под разные цели: Serial для малых/простых случаев, Parallel для throughput, G1 как balanced default, ZGC/Shenandoah для low-latency. Senior должен понимать roots, reachability, heap generations/regions, stop-the-world, concurrent/parallel phases, allocation rate, live set, promotion, fragmentation, GC logs, JFR и почему “увеличить heap” не всегда fix.

---

## Mental model

Представь JVM heap как склад.

Приложение постоянно приносит коробки — новые объекты. Некоторые коробки нужны: на них есть цепочка бирок от входов склада — local variables, static fields, thread stacks, JNI, class metadata, locks, registers. Это reachable objects.

Остальные коробки никем не достижимы. Их можно выбросить.

GC — это складская служба, которая:

1. раздаёт свободные полки;

2. периодически выясняет, какие коробки ещё нужны;

3. освобождает мусор;

4. иногда перемещает живые коробки, чтобы убрать фрагментацию;

5. пытается сделать это с приемлемыми паузами и накладными расходами.

Где метафора ломается: GC не знает бизнес-смысла. Если ты положил объект в `static Map`, GC считает его живым, даже если бизнесу он давно не нужен. Для GC это не leak — объект reachable. Для приложения — memory leak by retention.

---

## Как это работает внутри

### 1. Что такое Garbage Collection

GC автоматически управляет dynamic memory allocation.

Он делает три большие вещи:

- выдаёт память application threads;

- определяет, какая память всё ещё используется;

- освобождает unused memory для повторного использования.

HotSpot collectors используют разные техники:

- generational collection;

- parallel work;

- concurrent work;

- compaction;

- regions;

- barriers;

- remembered sets;

- relocation;

- heuristics/ergonomics.

Senior-мысль: GC — это runtime subsystem с overhead. Он снимает manual free/delete, но не делает memory бесплатной.

---

### 2. Reachability

Объект жив, если он reachable из GC roots.

Упрощённо:

```text

GC Roots -> object A -> object B -> object C

```

Если цепочка есть — объект live.

Если цепочки нет — объект garbage.

Важно:

- GC работает с достижимостью, не с “нужностью”;

- если объект reachable через cache/listener/static field/thread local — он live;

- memory leak в Java часто = unwanted retention.

---

### 3. GC roots

Типичные roots:

- local variables в stack frames live threads;

- active thread stacks;

- static fields;

- JNI references;

- class metadata / class loaders;

- monitor locks;

- system class loader roots;

- references from VM internals.

Production-нюанс: thread, static field, classloader и ThreadLocal часто держат неожиданные object graphs.

---

### 4. Allocation path

Обычные объекты в HotSpot часто аллоцируются очень быстро:

- thread получает TLAB — Thread Local Allocation Buffer;

- внутри TLAB allocation — почти pointer bump;

- если TLAB заполнен — slow path;

- huge objects/special cases идут другим путём;

- escape analysis может удалить allocation или scalar replace.

Senior-нюанс: Java allocation itself often cheap. Дорогой становится lifetime/retention/copying/GC pressure.

---

### 5. Young generation hypothesis

Большинство объектов умирает молодыми.

Примеры:

- DTO;

- temporary strings;

- request objects;

- iterators;

- lambda captures;

- collections inside method;

- JSON parsing intermediate objects.

Поэтому collectors часто отделяют young memory от old memory.

Идея:

- young GC частый и быстрый;

- old GC реже и дороже;

- объекты, пережившие несколько young GC, могут promote-иться в old.

Senior-нюанс: если приложение создаёт много long-lived objects, generational assumption хуже работает.

---

### 6. Eden / Survivor / Old

Классическая generational модель:

- Eden — куда попадают новые объекты;

- Survivor spaces — куда копируются объекты, пережившие young GC;

- Old/Tenured — долгоживущие объекты.

В G1 это не обязательно contiguous spaces, а logical sets of regions. Но mental model young→old остаётся полезным.

---

### 7. Minor / Major / Full GC

Термины могут отличаться по collector/log format, но обычно:

- **Young / Minor GC** — сборка young generation;

- **Old / Major GC** — работа с old generation;

- **Full GC** — stop-the-world сборка/compaction большой части или всего heap.

Senior-нюанс: не спорить по терминам без конкретного collector/log. В incident важнее pause type, cause, before/after heap, duration и phases.

---

### 8. Stop-the-world

Stop-the-world pause = application threads остановлены, GC выполняет критическую работу.

STW нужен для:

- root scanning;

- moving objects safely;

- finalizing concurrent marking;

- reference processing;

- compaction phases;

- safepoint coordination.

Некоторые collectors минимизируют STW, выполняя больше работы concurrent with application.

Trade-off:

- меньше паузы;

- больше CPU/memory/barrier overhead;

- сложнее implementation;

- иногда ниже throughput.

---

### 9. Parallel vs Concurrent

**Parallel GC work**: несколько GC threads работают одновременно, но application может быть остановлено.

**Concurrent GC work**: GC работает одновременно с application threads.

Пример:

```text

Parallel STW: приложение стоит, много GC threads чистят быстро.

Concurrent: приложение работает, GC threads параллельно маркируют/переносят.

```

Senior-нюанс: “parallel” не значит “без пауз”, а “concurrent” не значит “без overhead”.

---

### 10. Mark / Sweep / Compact / Copy

Основные операции:

- **Mark** — найти reachable/live objects.

- **Sweep** — освободить unreachable memory.

- **Compact** — сдвинуть live objects, чтобы убрать фрагментацию.

- **Copy/Evacuate** — копировать live objects из одной области в другую.

Collectors комбинируют эти операции по-разному.

Senior-нюанс: compact/copy уменьшает fragmentation, но копирование live data стоит времени и bandwidth.

---

### 11. Fragmentation

Fragmentation = свободная память есть, но она разбита так, что крупный объект не помещается.

Проблемы:

- allocation stalls;

- compaction needed;

- humongous object allocation failures;

- Full GC fallback;

- higher latency.

Compacting collectors уменьшают fragmentation, но платят copying/relocation cost.

---

### 12. Promotion

Promotion = объект из young переносится в old.

Promotion pressure растёт, если:

- объекты живут дольше;

- survivor spaces малы;

- allocation rate высокий;

- young GC не успевает;

- cache/queues задерживают objects;

- batch/request lifecycle удерживает большие graphs.

Production-симптом:

- old occupancy растёт;

- mixed/old collections учащаются;

- Full GC риск.

---

### 13. Allocation rate vs live set

Два ключевых числа:

- **allocation rate** — сколько memory/sec создаётся;

- **live set** — сколько memory реально остаётся live после GC.

Если allocation rate высокий, будут частые young GC.

Если live set большой, GC должен сканировать/копировать больше живого, паузы дороже.

Senior-нюанс: частые young GC с хорошим reclaim могут быть нормальны. Опаснее рост live set, promotion и old occupancy.

---

### 14. Throughput vs latency

Throughput:

```text

сколько полезной работы приложение делает за время

```

Latency:

```text

сколько ждёт конкретный request / насколько длинные pauses

```

GC trade-off:

- throughput collector может давать большие паузы, но меньше overhead;

- low-latency collector может давать короткие паузы, но больше CPU/memory overhead;

- G1 — balanced default.

Senior-ответ: выбор GC зависит от SLA. Batch job и low-latency API требуют разных trade-offs.

---

### 15. Serial GC

Serial collector:

- один GC thread;

- simple;

- low overhead;

- stop-the-world;

- подходит для small heaps/small apps/single CPU cases.

Флаг:

```bash

-XX:+UseSerialGC

```

Production-нюанс: для маленьких CLI/tools Serial может быть нормальнее сложного concurrent collector-а.

---

### 16. Parallel GC

Parallel collector:

- throughput collector;

- generational;

- multiple GC threads;

- stop-the-world phases;

- хорош для batch/throughput workloads;

- pauses могут быть длиннее, чем у low-latency collectors.

Флаг:

```bash

-XX:+UseParallelGC

```

Senior-нюанс: если p99 latency не важен, Parallel может быть быстрее по total throughput.

---

### 17. G1 GC

G1:

- default balanced collector;

- region-based;

- generational;

- mostly concurrent;

- stop-the-world evacuation pauses;

- pause-time target;

- mixed collections;

- humongous object handling.

Флаг:

```bash

-XX:+UseG1GC

```

Senior-нюанс: `MaxGCPauseMillis` — target, не гарантия. G1 часто хороший default для backend API.

---

### 18. ZGC

ZGC:

- low-latency collector;

- паузы не зависят напрямую от heap size/live set так, как у traditional collectors;

- concurrent marking/relocation;

- хорош для strict response time;

- обычно имеет throughput/memory overhead trade-off.

Флаг:

```bash

-XX:+UseZGC

```

Senior-нюанс: ZGC не fix для memory leak. Он уменьшит pauses, но не сделает unreachable reachable или наоборот.

---

### 19. Shenandoah

Shenandoah:

- low-pause collector;

- concurrent compaction;

- похожая категория с ZGC по цели low latency;

- доступность/поддержка зависит от JDK distribution/config.

Флаг обычно:

```bash

-XX:+UseShenandoahGC

```

Senior-нюанс: всегда проверяй конкретный JDK vendor/build.

---

### 20. Epsilon GC

Epsilon:

- no-op GC;

- выделяет memory, но не освобождает;

- полезен для тестов, benchmarking allocation ceiling, short-lived processes;

- не для обычного production backend.

Флаг:

```bash

-XX:+UseEpsilonGC

```

Senior-нюанс: Epsilon хорош, чтобы доказать, сколько памяти workload реально требует без GC interference.

---

### 21. CMS legacy

CMS был concurrent low-pause old collector.

Важно:

- deprecated in JDK 9;

- removed in JDK 14;

- в modern Java не доступен;

- legacy docs/flags могут встречаться в старых статьях.

Senior-нюанс: если видишь `UseConcMarkSweepGC` в современном сервисе — это migration smell.

---

### 22. GC barriers

Barriers — куски кода, которые JVM вставляет вокруг read/write операций, чтобы collector мог поддерживать свои invariants.

Примеры:

- write barrier для generational remembered sets;

- read/load barriers для low-latency collectors;

- card marking;

- SATB barriers.

Senior-нюанс: concurrent collectors платят часть стоимости в mutator/application threads через barriers.

---

### 23. Safepoints

Safepoint = точка, где JVM может безопасно остановить threads для GC или VM operation.

GC pauses связаны с safepoints.

Важно:

- “GC pause” может включать time to reach safepoint;

- long native calls / tight loops historically could delay safepoints;

- JFR/logs помогают видеть safepoint behavior.

Senior-нюанс: иногда “GC долго” на деле включает safepoint synchronization delay.

---

### 24. Reference types

Java имеет:

- strong references;

- soft references;

- weak references;

- phantom references.

Use cases:

- weak keys/maps;

- cleanup/finalization replacement patterns;

- cache-like structures;

- tracking reachability.

Senior-нюанс:

- SoftReference cache — плохой production cache by default;

- финализация deprecated/опасна;

- PhantomReference/Cleaner — advanced resource cleanup;

- reference processing может влиять на GC pause.

---

### 25. Finalization / Cleaner

Finalization historically allowed cleanup before object reclaim, but it is problematic:

- unpredictable timing;

- performance overhead;

- resurrection risk;

- security problems;

- deprecated for removal.

Modern alternatives:

- `try-with-resources`;

- explicit close;

- `Cleaner` as fallback, not primary lifecycle;

- resource ownership.

Senior-нюанс: GC manages memory, not business resources. DB connection/file/socket must be closed explicitly.

---

### 26. Heap vs non-heap

GC в первую очередь управляет Java heap objects.

Но memory problems могут быть не только heap:

- Metaspace;

- thread stacks;

- direct buffers;

- native memory;

- code cache;

- mmap;

- malloc from JNI/native libs;

- container overhead.

Senior-нюанс: `OutOfMemoryError` бывает разный. `Java heap space` ≠ `Metaspace` ≠ `Direct buffer memory` ≠ container OOMKill.

---

### 27. Memory leak in Java

Java leak чаще означает unwanted retention:

```text

объект больше не нужен бизнесу, но всё ещё reachable

```

Источники:

- static maps/lists;

- unbounded caches;

- ThreadLocal;

- listeners/subscriptions;

- executor queues;

- classloader leaks;

- MDC/context;

- collections in singleton services;

- futures/callbacks retaining request;

- metrics labels high cardinality.

GC не освободит reachable object.

---

### 28. GC logs

Modern flag:

```bash

-Xlog:gc*:file=gc.log:time,uptime,level,tags

```

Более детально:

```bash

-Xlog:gc*,gc+heap=info,gc+phases=debug:file=gc.log:time,uptime,level,tags

```

Что смотреть:

- collector;

- pause type;

- cause;

- heap before/after;

- duration;

- young/old/humongous;

- Full GC;

- allocation failure;

- evacuation failure;

- promotion;

- concurrent cycle;

- reference processing;

- CPU real/user/sys.

Senior-нюанс: без GC logs ты слепой в production GC incident-е.

---

### 29. JFR

JFR помогает связать GC symptoms с application cause:

- allocation sites;

- object allocation in new TLAB/outside TLAB;

- GC pauses;

- heap summary;

- old object sample;

- thread allocation;

- safepoints;

- lock contention;

- native memory events.

Команды:

```bash

jcmd <pid> JFR.start name=profile settings=profile filename=recording.jfr

jcmd <pid> JFR.stop name=profile

```

Senior-нюанс: GC log говорит “что GC делал”; JFR часто показывает “кто создавал объекты”.

---

### 30. Heap dump

Heap dump нужен, когда подозреваешь retention/leak.

Команды:

```bash

jcmd <pid> GC.heap_dump /tmp/heap.hprof

```

или:

```bash

jmap -dump:format=b,file=/tmp/heap.hprof <pid>

```

Что анализировать:

- dominator tree;

- retained size;

- GC roots;

- path to GC roots;

- duplicate strings;

- large collections;

- classloader leaks;

- ThreadLocal values;

- queue sizes;

- caches.

Senior-нюанс: heap dump может быть huge и STW/опасен в production. Планируй заранее.

---

### 31. Tuning principles

Базовый порядок:

1. Уточнить SLA: throughput или latency?

2. Включить GC logs/JFR.

3. Проверить heap sizing.

4. Измерить allocation rate/live set.

5. Найти application allocation hot spots.

6. Проверить caches/queues/leaks.

7. Выбрать collector под workload.

8. Тюнить минимально.

9. Load test.

10. Проверить в container/prod-like CPU/memory.

Не начинать с копирования flags из чужого сервиса.

---

### 32. Heap sizing

Common production baseline:

```bash

-Xms<size>

-Xmx<size>

```

Часто `Xms = Xmx` для стабильности.

Но:

- маленький heap → частый GC / OOM risk;

- слишком большой heap → больше live set scan/copy, memory waste, longer worst-case for some collectors;

- low-latency collectors могут требовать headroom.

Senior-нюанс: heap должен соответствовать live set + allocation bursts + GC overhead + container limits.

---

### 33. Container awareness

В Kubernetes/Docker важно:

- JVM видит container memory/CPU limits;

- `-Xmx` не должен съедать весь container memory;

- direct memory/metaspace/thread stacks/native тоже нужны;

- CPU throttling может удлинить GC pauses;

- OOMKill не равен Java OOME.

Senior-нюанс: “heap 2 GB в pod 2 GB” — почти всегда плохо.

---

### 34. Choosing a collector

Грубая карта:

- Small CLI/tool: Serial.

- Batch throughput: Parallel.

- General backend: G1.

- Strict p99/p999 latency with large heap: ZGC/Shenandoah.

- Allocation ceiling experiment: Epsilon.

Но всегда:

- измеряй;

- смотри SLA;

- учитывай heap/live set;

- учитывай CPU/memory overhead;

- проверяй vendor/JDK version.

---

### 35. GC incident mindset

Когда p99 вырос и в логах GC:

1. Это GC pause или downstream/lock/CPU?

2. Какая pause type?

3. Young/mixed/full?

4. Heap before/after?

5. Reclaim efficient?

6. Old occupancy растёт?

7. Allocation rate вырос?

8. Humongous?

9. Reference processing?

10. CPU throttling?

11. Leak/retention?

12. Что изменилось в релизе?

Senior-нюанс: GC incident — это расследование, а не подбор флага наугад.

---

## Senior answer (30-60 секунд на собесе)

Собери ответ сам по этой структуре:

1. GC автоматически управляет dynamic heap memory.

2. Он определяет live objects через reachability от GC roots.

3. Unreachable objects reclaim-ятся; reachable-but-business-dead объекты GC не освободит.

4. Большинство collectors используют generations из-за young generation hypothesis.

5. Основные операции: mark, sweep, compact, copy/evacuate.

6. Есть trade-off throughput vs latency; STW vs concurrent work.

7. Назови collectors: Serial, Parallel, G1, ZGC/Shenandoah, Epsilon, CMS legacy.

8. Объясни, как диагностировать: GC logs, JFR, heap dump, allocation/live set.

9. Скажи, что tuning начинается с данных и workload/SLA, а не с чужих flags.

---

## Production case

Сценарий для самостоятельного разбора:

> После релиза p99 latency API вырос в 5 раз. Команда увидела в логах частые GC и сразу увеличила `-Xmx` с 2 GB до 6 GB. Паузы стали реже, но через несколько часов pod всё равно падал. JFR показал рост allocation rate из-за нового endpoint-а, а heap dump показал unbounded `ConcurrentHashMap` cache, где ключом был userId + timestamp. GC освобождал temporary garbage, но cache был reachable через singleton service.

Разбери сам:

1. Почему увеличение heap помогло только временно?

2. Почему GC не освобождал cache?

3. Почему это Java memory leak, хотя объекты reachable?

4. Что покажет heap dump dominator tree?

5. Что покажет path to GC roots?

6. Что покажет JFR allocation profile?

7. Какие GC log признаки будут видны?

8. Как исправить application-level?

9. Когда выбрать Caffeine/TTL/max size?

10. Какие alerts нужны?

11. Какой regression test написать?

12. Какие code review rules добавить?

Ожидаемый Senior-вывод: GC не чинит retention bug. Он только управляет памятью, которую приложение перестало удерживать.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **GC освобождает unreachable, не “ненужные” объекты**

   Если объект reachable из static cache — он live.

2. **Allocation cheap, retention expensive**

   Быстро создавать short-lived DTO нормально; удерживать massive live graph дорого.

3. **Throughput и latency конфликтуют**

   Collector с короткими паузами может иметь больше overhead.

4. **STW и concurrent — разные оси**

   Concurrent collector всё равно может иметь STW phases.

5. **GC logs ≠ allocation profile**

   Логи показывают pauses; JFR/heap dump показывают источники.

6. **Full GC — симптом, не диагноз**

   Причины могут быть leak, fragmentation, humongous, heap too small, CPU throttling.

7. **Java memory problem может быть не heap**

   Direct memory, metaspace, native memory, thread stacks, code cache.

8. **Collector выбирается под workload**

   G1 default не значит optimal for every SLA.

---

## Типичные ошибки и антипаттерны

### 1. Лечить всё увеличением heap

```bash

-Xmx2g -> -Xmx8g

```

Почему опасно:

- может отложить OOM;

- может увеличить worst-case live set cost;

- не чинит leak/retention;

- может нарушить container memory budget.

---

### 2. Считать, что GC “плохо работает”

```text

"GC часто запускается, значит GC плохой"

```

Почему недостаточно:

- может быть высокий allocation rate;

- может быть маленький heap;

- может быть нормальная young collection;

- нужно смотреть reclaim, pause, live set.

---

### 3. SoftReference cache

```java

Map<Key, SoftReference<Value>> cache = new HashMap<>();

```

Почему часто плохо:

- непредсказуемый eviction;

- зависит от memory pressure;

- latency spikes;

- нет нормального max size/TTL/metrics;

- использовать production cache.

---

### 4. Unbounded queues

```java

BlockingQueue<Task> queue = new LinkedBlockingQueue<>();

```

Почему GC-problem:

- queue удерживает tasks;

- tasks удерживают request context;

- live set растёт;

- GC не может освободить.

---

### 5. Большой JSON/string в памяти

```java

String json = objectMapper.writeValueAsString(bigData);

```

Почему плохо:

- temporary allocations;

- huge char/byte arrays;

- humongous objects in G1;

- latency/OOM risk;

- лучше streaming/chunking.

---

### 6. Heap dump без плана

```bash

jmap -dump ...

```

Почему опасно:

- может остановить процесс;

- huge file;

- sensitive data;

- disk full;

- нужно заранее иметь runbook.

---

### 7. Игнорировать container memory

```bash

-Xmx=container_limit

```

Почему плохо:

- metaspace/direct/thread/native memory тоже нужны;

- OOMKill без Java heap dump;

- GC не поможет.

---

### 8. Тюнить collector без SLA

```text

"Поставим ZGC, потому что новый"

```

Почему плохо:

- может снизить throughput;

- может увеличить memory overhead;

- workload может не требовать low latency;

- нужно измерение.

---

### 9. Использовать старые CMS flags

```bash

-XX:+UseConcMarkSweepGC

```

Почему плохо:

- CMS удалён в современных JDK;

- старые статьи вводят в заблуждение;

- migration requires new collector model.

---

### 10. Игнорировать allocation hot spots

Почему плохо:

- можно бесконечно менять flags;

- root cause — код создаёт/держит объекты;

- JFR должен быть частью процесса.

---

## Практика руками

### Задача 1 — GC logs baseline

Запусти маленькое приложение с G1:

```bash

-Xms512m -Xmx512m -Xlog:gc*:file=gc.log:time,uptime,level,tags

```

Результат:

- найти collector;

- найти young pauses;

- найти heap before/after;

- объяснить reclaim.

---

### Задача 2 — allocation rate

Напиши loop, создающий много short-lived объектов.

Результат:

- частые young GC;

- JFR allocation sites;

- объяснить, почему это может быть нормально.

---

### Задача 3 — live set growth

Создай `List<byte[]>`, куда добавляешь массивы и не удаляешь.

Результат:

- old/live set grows;

- GC reclaim drops;

- eventually OOM;

- объяснить retention.

---

### Задача 4 — reachability graph

Создай объект graph:

```text

static root -> cache -> user -> orders -> items

```

Потом убери static reference.

Результат:

- объяснить reachability;

- heap dump before/after;

- path to GC roots.

---

### Задача 5 — strong vs weak reference

Сделай объект, удерживаемый:

- strong reference;

- WeakReference.

Результат:

- поведение после GC;

- почему weak не универсальный cache.

---

### Задача 6 — Future/queue retention

Создай executor queue с задачами, каждая держит большой request object.

Результат:

- heap dump;

- queue retained size;

- объяснить hidden retention.

---

### Задача 7 — compare collectors

Один workload запусти с:

```bash

-XX:+UseSerialGC

-XX:+UseParallelGC

-XX:+UseG1GC

-XX:+UseZGC

```

Результат:

- pauses;

- throughput;

- CPU;

- memory;

- вывод по trade-offs.

---

### Задача 8 — heap dump analysis

Сгенерируй heap dump.

Открой в MAT/VisualVM/JProfiler.

Результат:

- dominator tree;

- retained size;

- top consumers;

- path to GC roots;

- подозрительные collections.

---

### Задача 9 — JFR allocation profile

Запусти JFR profile.

Результат:

- top allocating methods/classes;

- allocation in new TLAB/outside TLAB;

- связать с GC frequency.

---

### Задача 10 — direct memory OOM

Выделяй `ByteBuffer.allocateDirect`.

Результат:

- увидеть, что heap может быть не заполнен;

- получить direct memory pressure;

- объяснить heap vs off-heap.

---

### Задача 11 — container sizing exercise

Для pod memory limit 2 GB составь memory budget:

- heap;

- metaspace;

- direct;

- thread stacks;

- code cache;

- native overhead.

Результат:

- предложить `-Xmx`;

- объяснить headroom.

---

### Задача 12 — GC incident report

Возьми любой synthetic GC issue и оформи:

- symptom;

- impact;

- collector;

- GC log findings;

- JFR/heap dump findings;

- root cause;

- fix;

- prevention.

Результат:

- postmortem в Obsidian.

---

## Interview questions

1. Что такое garbage collection?

2. Что делает GC кроме освобождения памяти?

3. Что такое reachability?

4. Что такое GC roots?

5. Назови типичные GC roots.

6. Что такое strong reference?

7. Что такое weak reference?

8. Что такое soft reference?

9. Почему SoftReference cache часто плох?

10. Что такое phantom reference?

11. Что такое finalization и почему она плоха?

12. Что такое Cleaner?

13. Что такое young generation hypothesis?

14. Что такое Eden?

15. Что такое Survivor?

16. Что такое Old generation?

17. Что такое promotion?

18. Что такое allocation rate?

19. Что такое live set?

20. Почему live set важнее общего allocated garbage?

21. Что такое minor/young GC?

22. Что такое major/old GC?

23. Что такое Full GC?

24. Что такое STW pause?

25. Что такое parallel GC work?

26. Что такое concurrent GC work?

27. Чем parallel отличается от concurrent?

28. Что такое mark?

29. Что такое sweep?

30. Что такое compact?

31. Что такое copy/evacuation?

32. Что такое fragmentation?

33. Что такое TLAB?

34. Почему allocation in Java often cheap?

35. Что такое GC barrier?

36. Что такое safepoint?

37. Чем throughput отличается от latency?

38. Когда выбрать Parallel GC?

39. Когда выбрать G1?

40. Когда выбрать ZGC?

41. Что такое Epsilon GC?

42. Что случилось с CMS?

43. Почему G1 default не всегда optimal?

44. Как включить GC logs?

45. Что смотреть в GC logs?

46. Что показывает JFR?

47. Когда нужен heap dump?

48. Что такое retained size?

49. Что такое dominator tree?

50. Что такое path to GC roots?

51. Чем heap OOM отличается от Metaspace OOM?

52. Чем heap OOM отличается от Direct buffer memory OOM?

53. Как container limit связан с heap?

54. Почему увеличение heap не лечит leak?

55. Как расследовать p99 latency из-за GC?

---

## Follow-up вопросы с подвохом

1. Если объект больше не нужен бизнесу, GC точно его освободит?

2. Если объект unreachable, он сразу удалится?

3. Если GC часто запускается, это всегда плохо?

4. Если heap after GC растёт, это всегда leak?

5. Если old gen растёт, это всегда leak?

6. Если Full GC случился один раз, это всегда incident?

7. Если ZGC low-latency, значит ли это, что он быстрее G1?

8. Если Parallel GC throughput collector, значит ли это, что он плох для всех API?

9. Если `System.gc()` вызван, JVM обязана собрать всё сразу?

10. Если heap dump сняли, можно ли его безопасно отправлять в чат?

11. Если pod killed by Kubernetes, будет ли Java heap dump?

12. Если Java heap свободен, может ли процесс получить OOMKill?

13. Если JFR показывает allocation hotspot, значит ли это leak?

14. Если object allocation cheap, почему GC может быть дорогим?

15. Почему queue может быть memory leak?

16. Почему ThreadLocal может держать request после завершения?

17. Почему static cache переживает все requests?

18. Почему classloader leak проявляется как Metaspace growth?

19. Почему low pause collector может требовать больше CPU?

20. Почему GC tuning без load test почти бесполезен?

---

## Шпаргалка на 30 секунд

- GC manages dynamic heap memory automatically.

- Live object = reachable from GC roots.

- Java memory leak = unwanted retention, not unreachable garbage.

- Young generation hypothesis: most objects die young.

- Key metrics: allocation rate, live set, promotion, pause time, GC overhead.

- STW pauses stop application; concurrent phases run with application but cost CPU/barriers.

- Serial = simple/small; Parallel = throughput; G1 = balanced default; ZGC/Shenandoah = low latency; Epsilon = no-op test collector.

- Full GC/OOM are symptoms; root cause often cache/queue/batch/allocation pattern.

- Diagnostics: GC logs for collector behavior, JFR for allocation sites, heap dump for retention.

- Tune from SLA + data, not flags from StackOverflow.

---

## Что почитать дальше

1. [Oracle Java 25 — Introduction to Garbage Collection Tuning](https://docs.oracle.com/en/java/javase/25/gctuning/introduction-garbage-collection-tuning.html)

   Базовая официальная карта: что делает GC, почему выбор collector-а важен, какие overhead/trade-offs есть.

2. [Oracle Java 25 — Available Collectors](https://docs.oracle.com/en/java/javase/25/gctuning/available-collectors.html)

   Краткое сравнение Serial, Parallel, G1, ZGC и guidance по выбору collector-а.

3. [Oracle Java 25 — G1 GC](https://docs.oracle.com/en/java/javase/25/gctuning/garbage-first-g1-garbage-collector1.html)

   G1 internals: regions, evacuation, remembered sets, young/mixed phases, humongous objects.

4. [JEP 248 — Make G1 the Default Garbage Collector](https://openjdk.org/jeps/248)

   Почему G1 сделали default в JDK 9.

5. [[05_JVM_Performance_Debug/G1 GC|G1 GC]]

   Детальный граф по G1 internals.

6. [[05_JVM_Performance_Debug/ZGC and Shenandoah|ZGC]]

   Детальный граф по low-latency GC.

7. GC Logs Analysis

   Практика чтения real logs.

8. [[05_JVM_Performance_Debug/Heap Dump Analysis|Heap Dump Analysis]]

   Практика поиска retained objects/path to roots.

9. JFR Allocation Profiling

   Как найти, кто создаёт объекты.

---

## Недостающие смежные темы

- [[05_JVM_Performance_Debug/G1 GC|G1 GC]]

- [[05_JVM_Performance_Debug/ZGC and Shenandoah|ZGC]]

- [[05_JVM_Performance_Debug/ZGC and Shenandoah|Shenandoah GC]]

- Parallel GC

- Serial GC

- Epsilon GC

- GC Logs Analysis

- JFR Allocation Profiling

- [[05_JVM_Performance_Debug/Heap Dump Analysis|Heap Dump Analysis]]

- Memory Leak Diagnostics

- JVM Memory Areas

- Metaspace

- Direct Memory

- Safepoints

- Object Allocation and Escape Analysis

- Kubernetes JVM Memory

- Caffeine Cache Design

---

## Критерии закрытия темы

- [ ] Могу объяснить GC за 60 секунд.

- [ ] Могу объяснить reachability и GC roots.

- [ ] Могу отличить unreachable garbage от unwanted retention.

- [ ] Могу объяснить young generation hypothesis.

- [ ] Могу объяснить allocation rate и live set.

- [ ] Могу объяснить STW, parallel и concurrent.

- [ ] Могу объяснить mark/sweep/compact/copy.

- [ ] Могу сравнить Serial/Parallel/G1/ZGC/Epsilon.

- [ ] Могу включить GC logs.

- [ ] Могу объяснить, когда нужен JFR.

- [ ] Могу объяснить, когда нужен heap dump.

- [ ] Могу отличить heap/metaspace/direct/container memory problems.

- [ ] Могу выполнить hands-on задачи 1, 3, 7, 8, 9, 11, 12.

- [ ] Могу ответить на 40+ вопросов выше без подглядывания.

---

## Самооценка

| Критерий | 0 | 1 | 2 | 3 | 4 | 5 |

|---|---:|---:|---:|---:|---:|---:|

| GC mental model | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Reachability/roots | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Generations/allocation | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Collector trade-offs | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Logs/JFR/heap dump | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Production diagnosis | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Готов к Senior follow-up | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

---

## Связанные темы

- JVM Memory Areas

- [[05_JVM_Performance_Debug/G1 GC|G1 GC]]

- [[05_JVM_Performance_Debug/ZGC and Shenandoah|ZGC]]

- [[05_JVM_Performance_Debug/ZGC and Shenandoah|Shenandoah GC]]

- Parallel GC

- Serial GC

- Epsilon GC

- GC Logs Analysis

- JFR Allocation Profiling

- [[05_JVM_Performance_Debug/Heap Dump Analysis|Heap Dump Analysis]]

- Memory Leak Diagnostics

- Metaspace

- Direct Memory

- Safepoints

- Object Allocation and Escape Analysis

- Kubernetes JVM Memory

- Caffeine Cache Design
