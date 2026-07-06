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

# Heap Dump Analysis — тренажёр Senior-уровня

> Формат: **без готовых решений к вопросам**.

> Цель: уметь расследовать Java heap retention/leak incidents: правильно снять heap dump, понимать shallow vs retained heap, dominator tree, GC roots, path to GC roots, classloader leaks, ThreadLocal leaks, cache/queue retention, collection overhead, duplicate strings и не путать heap dump с allocation profiling.

---

## TL;DR

Heap dump — snapshot Java heap objects и references на момент снятия. Он нужен, когда подозреваешь retained memory / memory leak / unexpected live set. Главные инструменты анализа: histogram, dominator tree, retained size, path to GC roots, incoming/outgoing references, collection analysis, classloader analysis, thread locals. Senior должен начинать не с “самый большой класс”, а с гипотезы: что растёт, кто удерживает, через какой root, почему объект reachable, и какой business lifecycle нарушен.

---

## Mental model

Heap dump — это фотография склада JVM в конкретный момент.

На фото видно:

- какие коробки есть;

- какие коробки ссылаются на другие;

- какие коробки удерживают большие поддеревья;

- от каких “входов” склада они reachable;

- какие коллекции раздулись;

- какие строки/массивы/DTO/кэши занимают память.

Но фото не показывает движение. Оно не говорит, кто создавал объекты каждую секунду. Для этого нужен JFR/allocation profiler. Heap dump отвечает на вопрос:

```text

Почему это всё ещё живо?

```

а не:

```text

Кто это чаще всего создаёт?

```

Где метафора ломается: один heap dump может быть случайным моментом. Для leak лучше сравнивать dumps во времени: baseline → after load → after GC → after idle. Один snapshot даёт clues, но не всегда доказывает leak.

---

## Как это работает внутри

### 1. Что такое heap dump

Heap dump обычно содержит:

- objects;

- classes;

- arrays;

- fields;

- references;

- primitive values;

- thread stack roots, если доступны;

- classloader metadata references;

- GC roots;

- HPROF metadata.

Не содержит полноценно:

- allocation history;

- CPU profile;

- exact future lifecycle;

- native memory/direct memory outside heap;

- all OS-level memory;

- complete business context.

Senior-нюанс: heap dump показывает heap retention, не весь memory footprint процесса.

---

### 2. Когда снимать heap dump

Снимать, когда есть признаки:

- `OutOfMemoryError: Java heap space`;

- old gen grows после Full GC;

- heap after GC steadily increases;

- pod memory grows and heap suspected;

- unbounded cache/queue;

- classloader leak;

- ThreadLocal leak;

- huge retained graph;

- suspected duplicate strings/large arrays;

- memory grows with number of requests/users/tenants.

Не лучший инструмент, если проблема:

- high allocation rate без retention;

- CPU high;

- GC frequent but heap after GC низкий;

- direct memory OOM;

- metaspace OOM;

- native memory leak;

- lock/thread starvation.

Для allocation rate — JFR/profiler.

Для non-heap — Native Memory Tracking, OS tools, direct buffer metrics, metaspace stats.

---

### 3. Как снять heap dump через jcmd

Команда:

```bash

jcmd <pid> GC.heap_dump /tmp/heap-%p.hprof

```

Опции:

```bash

jcmd <pid> GC.heap_dump -all /tmp/heap-all.hprof

jcmd <pid> GC.heap_dump -gz=1 /tmp/heap.hprof.gz

jcmd <pid> GC.heap_dump -overwrite /tmp/heap.hprof

```

Важно:

- без `-all` обычно делается Full GC перед dump и пишутся reachable live objects;

- с `-all` dump включает all objects, including unreachable;

- операция high impact: зависит от heap size/content;

- файл может быть огромным;

- может быть STW/latency incident;

- нужен disk space.

Senior-нюанс: в production заранее нужен runbook: где писать файл, сколько места, как забрать, как не положить pod.

---

### 4. Как снять через jmap

Команда:

```bash

jmap -dump:live,format=b,file=/tmp/heap.hprof <pid>

```

или:

```bash

jmap -dump:format=b,file=/tmp/heap-all.hprof <pid>

```

`live` означает only live objects.

Senior-нюанс: в современных JDK обычно предпочитают `jcmd`. `jmap` полезен, но Oracle docs помечают его как unsupported/diagnostic tool, который может быть недоступен в future releases.

---

### 5. Автоматический dump на OOME

Флаги:

```bash

-XX:+HeapDumpOnOutOfMemoryError

-XX:HeapDumpPath=/dumps

```

Плюсы:

- ловит момент OOM;

- удобно для postmortem;

- не надо руками подключаться.

Минусы:

- файл huge;

- sensitive data;

- disk full risk;

- pod может умереть до выгрузки файла;

- OOME момент может быть уже after damage.

Senior-нюанс: в Kubernetes надо заранее монтировать volume и иметь upload/retention policy.

---

### 6. Live vs all dump

Live dump:

- после Full GC;

- только reachable live objects;

- лучше для leak/retention analysis;

- меньше noise.

All dump:

- включает unreachable objects;

- полезен для некоторых low-level investigations;

- может давать много temporary garbage;

- легче перепутать allocation burst с retention.

Senior-правило: для memory leak обычно нужен live dump или dump after forced GC, если impact acceptable.

---

### 7. Sensitive data

Heap dump может содержать:

- passwords/tokens;

- session IDs;

- personal data;

- payment data;

- request/response bodies;

- JWT;

- secrets from env/config;

- cached database rows.

Правила:

- не отправлять в публичные чаты;

- хранить encrypted/restricted;

- удалять после анализа;

- mask/redact если нужно;

- соблюдать compliance.

Senior-нюанс: heap dump — production data artifact. Обращаться как с секретами.

---

### 8. Инструменты

Частые tools:

- Eclipse MAT;

- VisualVM;

- JProfiler;

- YourKit;

- IntelliJ profiler;

- jhat legacy — не использовать как основной;

- command-line histograms via `jcmd GC.class_histogram` / `jmap -histo`.

Для больших dumps MAT часто предпочтителен из-за индексов, dominator tree и reports.

---

### 9. Histogram

Histogram показывает count/bytes по class:

```text

num     #instances         #bytes  class name

1       1200000            96000000 java.lang.String

2       500000             80000000 byte[]

```

Что хорошо:

- быстрый overview;

- видно large arrays/strings/DTO/maps;

- удобно сравнивать snapshots.

Что плохо:

- shallow only;

- не показывает кто удерживает;

- много `byte[]` не значит byte arrays root cause;

- class count без path to roots не доказывает leak.

Senior-нюанс: histogram — входная дверь, не заключение.

---

### 10. Shallow heap

Shallow heap = размер самого объекта.

Пример:

- `ArrayList` object shallow маленький;

- backing `Object[]` может быть большой;

- элементы внутри list не входят в shallow size list-а;

- `HashMap` object shallow маленький;

- table array/nodes/keys/values удерживаются ссылками.

Senior-ловушка: “ArrayList занимает 24 bytes” не значит, что список дешёвый. Его retained graph может быть гигантским.

---

### 11. Retained heap

Retained heap объекта X = сколько памяти освободится, если X станет unreachable и GC сможет удалить всё, что доступно только через X.

Это главный показатель для leak analysis.

Пример:

```text

static Map -> 10M UserSession -> 2GB retained

```

Map shallow маленькая, retained huge.

Senior-нюанс: retained size отвечает на вопрос “сколько памяти удерживает этот объект/подграф”.

---

### 12. Dominator tree

Dominator tree помогает найти objects, которые удерживают большие chunks memory.

Object X dominates Y, если every path from GC roots to Y проходит через X.

Практический workflow:

1. открыть dominator tree;

2. отсортировать по retained heap;

3. раскрыть top dominators;

4. определить owner/lifecycle;

5. проверить path to GC roots;

6. связать с кодом.

Senior-нюанс: edges in dominator tree не обязательно прямые object references. Это дерево доминирования, а не исходный graph references.

---

### 13. Path to GC Roots

Path to GC Roots показывает, почему object alive.

Типичные paths:

```text

System Class -> static field -> cache -> values -> object

Thread -> ThreadLocalMap -> value -> object

Thread -> stack local -> request -> payload

ClassLoader -> classes -> static fields -> object

Executor -> queue -> Runnable -> captured request

```

Senior-нюанс: root path — это ключ к fix. Не “много UserDto”, а “UserDto удерживается через static cache without eviction”.

---

### 14. Exclude weak/soft references

При анализе paths часто исключают:

- weak references;

- soft references;

- phantom references.

Почему:

- хочется найти strong retention path;

- weak/soft referents могут быть reclaimable;

- tool paths through reference objects могут вводить в заблуждение.

Но:

- SoftReference cache тоже может быть production problem;

- reference processing может влиять на GC;

- исключать надо осознанно.

---

### 15. Incoming / outgoing references

Для подозрительного объекта смотри:

- outgoing references: что он удерживает;

- incoming references: кто удерживает его;

- shortest path to roots;

- all paths to roots;

- retained set.

Пример:

```text

ConcurrentHashMap -> Node[] -> Node -> key/value

```

Map root cause может быть key growth, not value size.

---

### 16. Collections analysis

Частые suspects:

- `HashMap`;

- `ConcurrentHashMap`;

- `ArrayList`;

- `LinkedBlockingQueue`;

- `ConcurrentLinkedQueue`;

- `CopyOnWriteArrayList`;

- `ThreadLocalMap`;

- `WeakHashMap` with values referencing keys;

- Caffeine/Guava caches misconfigured;

- Hibernate persistence context;

- Netty buffers wrappers on heap.

Что смотреть:

- size;

- capacity;

- table array size;

- load factor/waste;

- retained values;

- keys;

- growth pattern;

- owner/root path.

Senior-нюанс: collection object itself часто tiny; retained values/key graph важнее.

---

### 17. ThreadLocal leaks

Path:

```text

Thread

  -> threadLocals

  -> ThreadLocalMap.Entry

  -> value

```

Причины:

- worker thread long-lived;

- value не removed;

- key `ThreadLocal` weakly referenced, value strongly referenced;

- framework/request context не cleaned;

- executor pool reuses thread.

Fix:

```java

try {

    THREAD_LOCAL.set(value);

    work();

} finally {

    THREAD_LOCAL.remove();

}

```

Senior-нюанс: если key already GC-ed, MAT может показать stale entry with null key but value still retained.

---

### 18. Static field leaks

Path:

```text

System Class

  -> static field

  -> map/list/cache

  -> objects

```

Источники:

- singleton cache;

- registry;

- metrics store;

- static list of listeners;

- global object mapper modules;

- test data in static fields;

- application context references.

Senior-нюанс: static roots живут as long as classloader lives. В app server это может быть до undeploy, в boot app — до process exit.

---

### 19. ClassLoader leaks

Path:

```text

System/parent root

  -> static registry/thread/threadlocal/MBean

  -> object from webapp classloader

  -> class

  -> classloader

```

Симптом:

- old classloaders retained after redeploy;

- Metaspace grows;

- duplicate app versions;

- old static fields still reachable.

Heap dump analysis:

- group by classloader;

- look at retained heap;

- inspect paths from old classloader to roots;

- find threads, ThreadLocals, static registries, JDBC drivers, MBeans.

---

### 20. Executor/queue retention

Path:

```text

ThreadPoolExecutor

  -> workQueue

  -> Runnable/FutureTask

  -> captured lambda/request/payload

```

Причины:

- unbounded queue;

- slow workers;

- rejected tasks absent;

- futures retained in list;

- CompletableFuture graph retained;

- scheduled tasks never cancelled.

Senior-нюанс: queue retention часто выглядит как memory leak, но root cause — backpressure/throughput mismatch.

---

### 21. CompletableFuture retention

Paths:

```text

CompletableFuture

  -> dependent stages

  -> lambdas

  -> captured objects

```

Причины:

- futures stored forever;

- dependent stages never complete;

- callbacks capture large request/context;

- timeouts missing;

- cache values are futures that never resolve.

Fix:

- timeout/cancellation;

- avoid capturing large context;

- remove completed futures;

- use bounded caches.

---

### 22. String / byte[] / char[] / Object[] analysis

Top heap classes often:

- `byte[]`;

- `char[]`;

- `Object[]`;

- `String`;

- `HashMap$Node`;

- DTO classes.

Do not stop at class name.

Ask:

- who owns these arrays?

- are they payloads, buffers, map tables, strings, JSON, compressed data?

- path to roots?

- retained by cache/queue/threadlocal?

- duplicate strings?

Senior-нюанс: `byte[]` is symptom class; owner path is diagnosis.

---

### 23. Duplicate strings

Symptoms:

- many equal `String` values;

- high retained heap from labels/IDs/keys;

- high-cardinality maps;

- parsing CSV/JSON repeated keys/values.

Tools:

- MAT duplicate strings report;

- OQL group by value;

- JFR allocation sites.

Fixes:

- do not blindly use `String.intern`;

- consider dedup at domain/cache boundary;

- G1 string dedup may help in some workloads;

- fix source if repeated data unnecessary.

---

### 24. Hibernate/JPA memory retention

Common path:

```text

Session / PersistenceContext

  -> EntityEntry

  -> entities

  -> collections

```

Causes:

- huge transaction;

- batch processing without clearing persistence context;

- session kept too long;

- first-level cache grows;

- Open Session in View misuse.

Fix:

- process in chunks;

- `flush`/`clear`;

- read-only queries;

- stateless session if appropriate;

- pagination/streaming carefully.

---

### 25. Spring/ApplicationContext retention

Spring context intentionally retains beans.

But leaks happen when:

- prototype/request scoped objects retained by singleton;

- event listeners not removed;

- caches in singleton unbounded;

- scheduled tasks retain old objects;

- application context retained after reload/tests;

- static fields hold beans/context.

Heap dump clue:

```text

ApplicationContext -> singletonObjects -> bean -> cache

```

Senior-нюанс: retained via Spring root is not automatically leak; it is leak if lifecycle/size violates expectation.

---

### 26. Netty/direct memory note

Heap dump may show small heap wrappers while actual memory is direct/off-heap.

Examples:

- `DirectByteBuffer`;

- Netty `ByteBuf` wrappers;

- native memory;

- direct buffers.

If OOM is `Direct buffer memory`, heap dump alone can mislead.

Use:

- NMT;

- direct buffer metrics;

- Netty leak detector;

- JFR/native memory tooling;

- `jcmd VM.native_memory` if enabled.

---

### 27. Comparing heap dumps

Best leak workflow:

1. baseline after warmup + GC;

2. after load;

3. after idle + GC;

4. compare retained growth by class/dominator;

5. inspect growing owners;

6. confirm root path;

7. map to code lifecycle.

One dump can identify obvious leaks. Multiple dumps prove trend.

Senior-нюанс: leak = growth over lifecycle, not just “large object exists”.

---

### 28. OOME dump analysis

At OOME:

- heap is in damaged/extreme state;

- dump may be huge;

- some cleanup may have failed;

- root cause might be earlier;

- useful, but compare with pre-OOM dumps if possible.

Workflow:

1. open Leak Suspects/Dominator;

2. find top retained owners;

3. check roots;

4. check queues/caches/thread locals;

5. correlate with logs before OOM;

6. correlate with GC logs old occupancy trend.

---

### 29. Histograms over time

Command:

```bash

jcmd <pid> GC.class_histogram

jcmd <pid> GC.class_histogram -all

```

Use cases:

- quick production glance;

- compare counts over time;

- avoid huge dump initially;

- identify obvious growth classes.

Limitations:

- high impact;

- not ownership;

- not retained size;

- not leak proof.

---

### 30. OQL

OQL lets you query heap objects.

Examples conceptually:

```sql

SELECT * FROM java.lang.String s WHERE s.value.length > 10000

```

or find large arrays/collections.

Use cases:

- find specific values;

- inspect objects by field;

- group/filter.

Senior-нюанс: OQL is scalpel after you have hypothesis, not first tool for every dump.

---

### 31. MAT Leak Suspects report

Leak Suspects can quickly identify large retained components.

But:

- it is heuristic;

- may miss domain leak;

- may flag legitimate caches;

- may not understand lifecycle;

- must verify with dominator/path to roots.

Senior-нюанс: never paste Leak Suspects as final conclusion without root path and business ownership.

---

### 32. Retained size vs business root cause

Bad conclusion:

```text

byte[] uses 1.2GB, leak is byte[]

```

Better conclusion:

```text

1.2GB byte[] retained by static ReportCache.cache,

keyed by userId+timestamp, no max size/TTL.

Path: System Class -> ReportCache.INSTANCE -> ConcurrentHashMap -> values -> Report -> byte[].

Fix: bounded cache/stream reports/remove timestamp key.

```

Senior output must name:

- owner;

- lifecycle violation;

- root path;

- retained size;

- fix;

- prevention.

---

## Senior answer (30-60 секунд на собесе)

Собери ответ сам по этой структуре:

1. Heap dump — snapshot heap objects/references.

2. Использую, когда подозреваю retention/leak/live set growth.

3. Снимаю через `jcmd GC.heap_dump` или `jmap`, учитывая high impact/sensitive data/disk.

4. Смотрю histogram для overview, но диагноз ставлю через dominator tree/retained heap/path to GC roots.

5. Shallow heap = размер объекта; retained heap = сколько освободится, если object graph станет unreachable.

6. Ищу owners: static caches, ThreadLocal, queues, futures, classloaders, application context, collections.

7. Подтверждаю root cause через root path + business lifecycle.

8. Для allocation rate использую JFR, потому что heap dump показывает “почему живо”, а не “кто часто создаёт”.

---

## Production case

Сценарий для самостоятельного разбора:

> В production pod начал падать с `OutOfMemoryError: Java heap space`. Heap dump показал, что 3.2GB retained через `ThreadPoolExecutor.workQueue`. В queue лежали `FutureTask`, каждая задача держала `ImportRequest`, внутри которого был `byte[]` исходного файла. Executor был `newFixedThreadPool(8)` с unbounded `LinkedBlockingQueue`, а ingestion endpoint принимал файлы быстрее, чем worker-ы успевали их обрабатывать.

Разбери сам:

1. Почему top class может быть `byte[]`, но root cause не `byte[]`?

2. Что покажет dominator tree?

3. Какой path to GC roots будет у `byte[]`?

4. Почему queue retention — это backpressure bug?

5. Почему `newFixedThreadPool` опасен?

6. Почему увеличение heap только отложит OOM?

7. Какой fix: bounded queue/rejection/backpressure?

8. Как изменить ingestion API?

9. Какие metrics нужны?

10. Какой regression/load test написать?

11. Какой code review rule добавить?

12. Какие sensitive-data риски у heap dump?

Ожидаемый Senior-вывод: memory leak здесь — не “объекты забыли удалить”, а unbounded queue удерживает payloads без backpressure.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **Heap dump отвечает “почему живо”, не “кто создаёт часто”**

   Allocation hotspot ищется JFR/profiler-ом.

2. **Histogram не диагноз**

   Top class по shallow bytes редко является root cause.

3. **Retained heap важнее shallow heap**

   Маленький `ConcurrentHashMap` может удерживать гигабайты values.

4. **Path to GC Roots — ключ к fix**

   Нужно найти owner/lifecycle boundary, а не просто тип объекта.

5. **Один dump не всегда доказывает leak**

   Trend по нескольким dumps сильнее: baseline → load → idle+GC.

6. **Heap dump может быть опасным production artifact**

   High impact, huge file, secrets, disk pressure.

7. **Heap dump не видит всё**

   Direct/native/metaspace проблемы требуют других инструментов.

8. **MAT reports — эвристики**

   Leak Suspects помогает, но Senior проверяет dominator/root path.

---

## Типичные ошибки и антипаттерны

### 1. Диагноз по histogram

```text

Top class: byte[] => leak is byte[]

```

Почему плохо:

- `byte[]` может быть payload, string value, buffer, map table;

- надо найти owner через incoming refs/path to roots;

- root cause — кто удерживает массивы.

---

### 2. Смотреть shallow heap вместо retained

```text

ArrayList shallow small => не проблема

```

Почему плохо:

- list object маленький;

- backing array + elements huge;

- retained heap показывает реальную удерживаемую память.

---

### 3. Игнорировать root path

```text

Много UserSession, надо уменьшить UserSession

```

Почему плохо:

- может быть нормальное количество active sessions;

- может быть static map without expiration;

- может быть threadlocal leak;

- path to roots решает.

---

### 4. Снимать dump без disk budget

```bash

jcmd <pid> GC.heap_dump /tmp/heap.hprof

```

Почему плохо:

- heap 16GB → dump huge;

- `/tmp` может быть маленьким;

- disk full может добить pod/node;

- нужен runbook.

---

### 5. Отправить heap dump в чат/почту

Почему плохо:

- secrets;

- PII;

- tokens;

- payloads;

- compliance incident.

---

### 6. Искать heap leak при direct memory OOM

```text

OutOfMemoryError: Direct buffer memory

```

Почему heap dump неполон:

- direct memory off-heap;

- heap dump покажет wrappers, не всю native memory;

- нужны NMT/direct buffer metrics/Netty tools.

---

### 7. Верить Leak Suspects без проверки

Почему плохо:

- heuristic может ошибаться;

- legitimate cache may look like leak;

- domain lifecycle решает.

---

### 8. Не сравнивать dumps

Почему плохо:

- large cache может быть нормальным after warmup;

- leak — growth over time;

- compare after idle/GC.

---

### 9. Считать unreachable objects leak-ом в all dump

Почему плохо:

- `-all` включает unreachable objects;

- temporary garbage may look scary;

- для leak обычно смотри live dump.

---

### 10. Игнорировать classloader grouping

Почему плохо:

- redeploy leak может сидеть в old classloader;

- histogram по classes не покажет lifecycle;

- group by classloader нужен для metaspace/redeploy incidents.

---

## Практика руками

### Задача 1 — снять heap dump через jcmd

Запусти тестовое приложение и выполни:

```bash

jcmd <pid> GC.heap_dump /tmp/heap-%p.hprof

```

Результат:

- dump создан;

- оценить размер файла;

- записать impact/паузу;

- открыть в MAT.

---

### Задача 2 — jmap live dump

Сними:

```bash

jmap -dump:live,format=b,file=/tmp/live.hprof <pid>

```

Результат:

- сравнить с `jcmd`;

- объяснить live vs all;

- зафиксировать, что `jmap` diagnostic/unsupported in docs.

---

### Задача 3 — histogram first pass

Используй:

```bash

jcmd <pid> GC.class_histogram

```

Результат:

- top 20 classes;

- count/bytes;

- почему это overview, не diagnosis.

---

### Задача 4 — static cache leak

Создай:

```java

static Map<String, byte[]> cache = new ConcurrentHashMap<>();

```

Заполни большими arrays.

Результат:

- MAT dominator tree;

- path to GC roots;

- retained heap map/cache;

- предложить bounded cache fix.

---

### Задача 5 — ThreadLocal leak

Executor с одним worker thread.

Task ставит `ThreadLocal<byte[]>` и не делает remove.

Результат:

- heap dump;

- path: Thread -> ThreadLocalMap -> value;

- исправить через `remove` в finally.

---

### Задача 6 — queue retention

Fixed pool + unbounded queue, tasks capture `byte[]`.

Результат:

- dominator: queue/future tasks;

- path to roots;

- объяснить backpressure bug.

---

### Задача 7 — CompletableFuture retention

Создай list of incomplete `CompletableFuture`, callbacks capture large object.

Результат:

- path through completion stages;

- fix timeout/remove/avoid capture;

- объяснить async graph retention.

---

### Задача 8 — classloader leak lab

URLClassLoader загружает plugin class. Instance сохраняется в static list parent class.

Результат:

- group by classloader;

- retained old loader;

- убрать static reference;

- проверить unload.

---

### Задача 9 — Hibernate-like persistence context

Смоделируй session context map/list, куда складываются entities batch job.

Результат:

- retained by context;

- fix flush/clear/chunking conceptually;

- path to roots.

---

### Задача 10 — duplicate strings

Создай много одинаковых strings.

Результат:

- MAT duplicate strings;

- compare retained;

- обсудить String dedup/intern/domain dedup trade-offs.

---

### Задача 11 — compare dumps over time

Сними:

1. after warmup;

2. after load;

3. after idle + GC.

Результат:

- сравнить histograms;

- найти growing retained owners;

- сделать leak hypothesis.

---

### Задача 12 — incident report

По одному synthetic leak оформи:

- symptom;

- dump acquisition method;

- top retained dominator;

- path to roots;

- business lifecycle violation;

- root cause;

- fix;

- prevention/alerts.

Результат:

- Senior-style memory incident note.

---

## Interview questions

1. Что такое heap dump?

2. Когда нужен heap dump?

3. Когда heap dump не лучший инструмент?

4. Что содержит heap dump?

5. Чего heap dump не показывает?

6. Как снять heap dump через jcmd?

7. Как снять heap dump через jmap?

8. Чем live dump отличается от all dump?

9. Почему heap dump high impact?

10. Какие sensitive-data риски у heap dump?

11. Что такое histogram?

12. Почему histogram не диагноз?

13. Что такое shallow heap?

14. Что такое retained heap?

15. Почему retained heap важнее для leak analysis?

16. Что такое retained set?

17. Что такое dominator tree?

18. Что значит object dominates another object?

19. Почему edges in dominator tree не прямые references?

20. Что такое path to GC roots?

21. Почему path to roots важен?

22. Какие бывают GC roots?

23. Как static field удерживает memory?

24. Как ThreadLocal удерживает memory?

25. Как executor queue удерживает memory?

26. Как CompletableFuture удерживает memory?

27. Как classloader leak виден в heap dump?

28. Как найти старый webapp classloader?

29. Почему `byte[]` часто top consumer?

30. Почему `String` часто top consumer?

31. Как анализировать `HashMap`/`ConcurrentHashMap`?

32. Как анализировать `ArrayList`?

33. Как анализировать `LinkedBlockingQueue`?

34. Что такое duplicate strings?

35. Когда String.intern плохая идея?

36. Как heap dump помогает с Hibernate memory issue?

37. Как heap dump помогает с Spring singleton cache?

38. Почему SoftReference cache может быть problem?

39. Почему all dump может ввести в заблуждение?

40. Как сравнивать два heap dumps?

41. Что такое OQL?

42. Когда использовать OQL?

43. Что такое Leak Suspects report?

44. Почему Leak Suspects report не финальный вывод?

45. Как сформулировать root cause по heap dump?

46. Что значит unwanted retention?

47. Почему GC не освобождает reachable objects?

48. Почему heap dump не решает direct memory leak?

49. Как связать GC logs и heap dump?

50. Как связать JFR и heap dump?

51. Что делать, если heap dump слишком большой?

52. Как снимать dump в Kubernetes?

53. Какие alerts помогут до OOM?

54. Какой runbook нужен для heap dump?

55. Как доказать, что fix убрал leak?

---

## Follow-up вопросы с подвохом

1. Если класс top-1 в histogram, это точно leak?

2. Если object shallow small, может ли он удерживать гигабайты?

3. Если object retained huge, это всегда bug?

4. Если object reachable, может ли это быть leak?

5. Если dump снят с `-all`, можно ли судить о live set?

6. Если dump снят после OOME, достаточно ли этого для root cause?

7. Почему один dump может не доказать leak?

8. Почему path through WeakReference иногда надо исключать?

9. Почему ThreadLocal key может быть null, а value still retained?

10. Почему unbounded queue — это memory leak by design?

11. Почему future list после completion может удерживать results?

12. Почему lambda capture может удерживать request?

13. Почему Spring ApplicationContext в root path не всегда bug?

14. Почему Caffeine cache в root path не всегда bug?

15. Почему `byte[]` может быть symptom, not cause?

16. Почему heap dump не показывает allocation rate?

17. Почему JFR allocation hotspot не всегда leak?

18. Почему direct buffer OOM может иметь маленький heap dump?

19. Почему heap dump может положить production?

20. Как бы ты объяснил heap dump findings разработчику фичи?

---

## Шпаргалка на 30 секунд

- Heap dump = snapshot heap objects/references.

- Используется для retention/leak/live set analysis.

- Histogram = overview, not diagnosis.

- Shallow heap = size of object itself.

- Retained heap = memory freed if object becomes unreachable.

- Dominator tree finds biggest retained chunks.

- Path to GC Roots answers “who keeps this alive”.

- Common roots: static fields, threads, ThreadLocals, queues, classloaders.

- Top `byte[]`/`String` means find owner, not blame array/string.

- Live dump лучше для leak; all dump может включать unreachable garbage.

- Heap dump is high-impact and sensitive.

- Allocation rate ищи JFR/profiler, not heap dump.

---

## Что почитать дальше

1. [Oracle Java 25 — `jcmd` / `GC.heap_dump`](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jcmd.html)

   Официальная команда: `GC.heap_dump` создаёт HPROF dump, impact high, есть `-all`, `-gz`, `-overwrite`, `-parallel`.

2. [Oracle Java 25 — `jmap`](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jmap.html)

   Диагностическая команда: `-histo[:live]`, `-dump:live,format=b,file=...`, class loader statistics.

3. [Eclipse MAT — Shallow vs. Retained Heap](https://help.eclipse.org/latest/topic/org.eclipse.mat.ui.help/concepts/shallowretainedheap.html)

   База: shallow size vs retained heap / retained set.

4. [Eclipse MAT — Dominator Tree](https://help.eclipse.org/latest/topic/org.eclipse.mat.ui.help/concepts/dominatortree.html)

   Как dominator tree помогает находить biggest retained memory chunks.

5. [Eclipse MAT — Garbage Collection Roots](https://help.eclipse.org/latest/topic/org.eclipse.mat.ui.help/concepts/gcroots.html)

   Типы GC roots: system class, JNI, thread, monitor, Java local, finalizable и др.

6. [Eclipse MAT — Path to GC Roots](https://help.eclipse.org/latest/topic/org.eclipse.mat.ui.help/reference/inspections/path_to_gc_roots.html)

   Практический запрос: найти, кто удерживает конкретный объект alive.

7. [[05_JVM_Performance_Debug/Garbage Collection Overview|Garbage Collection Overview]]

   Перед heap dump analysis нужна база reachability/roots/live set.

8. JFR Allocation Profiling

   Для вопроса “кто создаёт объекты”, а не “почему они живы”.

---

## Недостающие смежные темы

- [[05_JVM_Performance_Debug/Garbage Collection Overview|Garbage Collection Overview]]

- JFR Allocation Profiling

- GC Logs Analysis

- Memory Leak Diagnostics

- JVM Memory Areas

- [[05_JVM_Performance_Debug/G1 GC|G1 GC]]

- Direct Memory

- Metaspace

- ClassLoader Leaks

- ThreadLocal

- [[04_Concurrency/ExecutorService|ExecutorService]]

- [[04_Concurrency/CompletableFuture|CompletableFuture]]

- Caffeine Cache Design

- Hibernate Persistence Context

- Kubernetes JVM Memory

- Native Memory Tracking

---

## Критерии закрытия темы

- [ ] Могу объяснить heap dump за 60 секунд.

- [ ] Могу объяснить, когда heap dump нужен, а когда нет.

- [ ] Могу снять dump через `jcmd GC.heap_dump`.

- [ ] Могу объяснить live vs all dump.

- [ ] Могу объяснить shallow vs retained heap.

- [ ] Могу пользоваться dominator tree.

- [ ] Могу найти path to GC roots.

- [ ] Могу объяснить ThreadLocal/static/cache/queue leaks.

- [ ] Могу отличить retained leak от allocation hotspot.

- [ ] Могу сравнить dumps over time.

- [ ] Могу оформить heap dump incident report.

- [ ] Могу выполнить hands-on задачи 4, 5, 6, 8, 11, 12.

- [ ] Могу ответить на 40+ вопросов выше без подглядывания.

---

## Самооценка

| Критерий | 0 | 1 | 2 | 3 | 4 | 5 |

|---|---:|---:|---:|---:|---:|---:|

| Dump acquisition | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Histogram/shallow/retained | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Dominator/root path | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Common leak patterns | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Tool workflow | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Production incident report | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Готов к Senior follow-up | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

---

## Связанные темы

- [[05_JVM_Performance_Debug/Garbage Collection Overview|Garbage Collection Overview]]

- JFR Allocation Profiling

- GC Logs Analysis

- Memory Leak Diagnostics

- JVM Memory Areas

- [[05_JVM_Performance_Debug/G1 GC|G1 GC]]

- Direct Memory

- Metaspace

- ClassLoader Leaks

- ThreadLocal

- [[04_Concurrency/ExecutorService|ExecutorService]]

- [[04_Concurrency/CompletableFuture|CompletableFuture]]

- Caffeine Cache Design

- Hibernate Persistence Context

- Kubernetes JVM Memory

- Native Memory Tracking
