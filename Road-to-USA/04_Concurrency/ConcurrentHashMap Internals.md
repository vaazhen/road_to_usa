---
type: skill
area: Concurrency
level: senior
status: repeat
current_score: 2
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

# ConcurrentHashMap Internals — тренажёр Senior-уровня

> Формат: **без готовых решений к вопросам**.

> Цель: понимать `ConcurrentHashMap` не как “потокобезопасный HashMap”, а как конкурентную hash table с lock-free reads, CAS на пустой bin, bin-level locking для updates, tree bins, cooperative resize, weakly consistent iteration и atomic compute/merge операциями с важными ограничениями.

---

## TL;DR

`ConcurrentHashMap` — concurrent hash table: `get` обычно не блокируется, updates синхронизируются локально на уровне bin-а, а не всей таблицы. На Senior-уровне важно знать: нет `null` keys/values, `size()` не подходит для program control при concurrent updates, iterators weakly consistent, `computeIfAbsent/compute/merge` атомарны для ключа, но mapping functions должны быть короткими и не должны модифицировать эту же map.

---

## Mental model

Представь огромный склад с тысячами ячеек (`bins`). Чтобы забрать товар по ключу, читатель почти всегда просто идёт к нужной ячейке и смотрит содержимое без закрытия всего склада. Чтобы положить или заменить товар, работник блокирует только конкретную ячейку или делает CAS, если ячейка пустая.

Когда склад переполняется, его расширяют не один человек и не “остановив весь мир”: несколько работников могут помогать переносить ячейки в новый склад. На старых ячейках ставятся указатели-перенаправления (`ForwardingNode`), чтобы читатели/писатели понимали: “эта секция уже переехала, иди в новую таблицу”.

Где метафора ломается: склад не даёт моментальный consistent snapshot всего состояния. Ты можешь пройтись по складу и увидеть состояние “примерно во время обхода”, а не точный атомарный снимок. Поэтому `ConcurrentHashMap` хорош для concurrent access, но не заменяет transaction/snapshot/lock вокруг сложного инварианта.

---

## Как это работает внутри

### 1. Что гарантирует ConcurrentHashMap

`ConcurrentHashMap` поддерживает:

- thread-safe access;

- высокую concurrency для reads;

- высокую expected concurrency для updates;

- atomic per-key operations;

- weakly consistent iterators;

- отсутствие `ConcurrentModificationException`;

- отсутствие `null` keys/values.

Ключевая мысль: потокобезопасность map не означает атомарность твоего бизнес-инварианта из нескольких операций.

---

### 2. После Java 8: уже не Segments как в старой архитектуре

Старые объяснения часто говорят: “ConcurrentHashMap состоит из segments, каждый segment lock-ается отдельно”.

Для Java 8+ это устаревшее упрощение. В современных версиях:

- таблица — массив bins;

- first node в bin-е часто используется как lock object для updates;

- first insert в empty bin делается через CAS;

- collisions сначала идут в linked list;

- при большом количестве collisions bin может treeify;

- при resize используются forwarding nodes;

- counters устроены в стиле striped/LongAdder-like mechanics.

Senior-ответ должен явно сказать: “Segments — историческая модель до Java 8; современный CHM работает иначе”.

---

### 3. Внутренние сущности

На source-level встречаются:

- `Node` — обычный key-value node: hash, key, value, next;

- `TreeNode` — node внутри balanced tree;

- `TreeBin` — контейнер/root для tree nodes;

- `ForwardingNode` — marker во время resize, указывает на новую table;

- `ReservationNode` — placeholder во время `computeIfAbsent` и похожих операций;

- `CounterCell` — часть счётчика размера при contention;

- `sizeCtl` — управляющее поле для initialization/resizing threshold/state.

Не надо зубрить каждое поле, но надо понимать роли.

---

### 4. `get` обычно lock-free

Упрощённо:

1. Считается spread hash.

2. По `(n - 1) & hash` выбирается bin.

3. Если bin пустой — `null`.

4. Если первый node подходит — вернуть value.

5. Если special node (`TreeBin`, `ForwardingNode`) — специальный путь.

6. Иначе пройти linked list.

Почему `get` обычно не блокируется:

- чтение table/bin/node идёт через volatile/atomic mechanics;

- value виден через happens-before relation после update;

- readers не должны ждать writers всей таблицы.

Senior-нюанс: lock-free read не значит “читатель видит глобально консистентную карту”.

---

### 5. `put` в empty bin через CAS

Если нужный bin пустой, вставка может пройти через CAS:

```text

if bin is empty:

    CAS table[index] from null to new Node

```

Это быстрый путь, потому что не нужно брать lock.

Если bin не пустой:

- синхронизация на first node/bin;

- проверка collisions;

- update existing node или append new node;

- возможно treeify или resize.

---

### 6. Collisions: list → tree

Если в одном bin-е много nodes из-за collisions, структура может перейти из linked list в tree bin.

В OpenJDK source-level константы:

- `TREEIFY_THRESHOLD = 8`;

- `UNTREEIFY_THRESHOLD = 6`;

- `MIN_TREEIFY_CAPACITY = 64`.

Смысл:

- если table маленькая, чаще выгоднее resize, а не treeify;

- tree нужен, когда collisions устойчиво много;

- если после resize/удалений элементов стало меньше, можно вернуться к plain bin.

Senior-нюанс: treeification — защита от плохих hash distributions, но плохой `hashCode` всё равно может убить latency.

---

### 7. Resize

Resize — дорогая операция, но она сделана cooperative:

- таблица расширяется power-of-two;

- элементы из old table переносятся в new table;

- несколько threads могут помогать transfer;

- old bin после переноса получает `ForwardingNode`;

- операции, встретившие `ForwardingNode`, переходят к new table.

Senior-нюанс: resize может давать latency spikes. Если примерный размер известен, задавай `initialCapacity`.

---

### 8. `size()` и `mappingCount()`

`size()` возвращает `int` и при concurrent updates может быть transient estimate.

`mappingCount()` возвращает `long` и обычно предпочтительнее для больших concurrent maps, но тоже не делает атомарный snapshot бизнес-состояния.

Senior-правило: использовать `size()/isEmpty()/containsValue()` для monitoring/estimation, но не для program control при concurrent updates.

---

### 9. Weakly consistent iterators

Итераторы:

- не бросают `ConcurrentModificationException`;

- могут видеть часть изменений;

- могут не видеть часть изменений;

- не дают атомарный snapshot всей карты;

- designed to be used by one thread at a time.

Senior-нюанс: если тебе нужен consistent snapshot — копируй данные, используй external lock, immutable snapshot, database transaction или другую структуру.

---

### 10. Почему null запрещён

`ConcurrentHashMap` не разрешает `null` key/value.

Практический смысл:

- `get(key) == null` надёжно означает “mapping отсутствует”;

- `null` используется в bulk/search/reduce логике как “нет результата”;

- убирается ambiguity между “нет ключа” и “ключ есть, значение null”.

---

### 11. Atomic per-key operations

Важно знать:

- `putIfAbsent`;

- `remove(key, value)`;

- `replace(key, oldValue, newValue)`;

- `computeIfAbsent`;

- `computeIfPresent`;

- `compute`;

- `merge`.

Они нужны, чтобы избежать check-then-act race:

```java

// Плохо:

if (!map.containsKey(key)) {

    map.put(key, value);

}



// Лучше:

map.putIfAbsent(key, value);

```

Senior-нюанс: atomic per-key operation не делает атомарным инвариант из нескольких ключей.

---

### 12. `computeIfAbsent`

Типичный usage:

```java

map.computeIfAbsent(key, k -> expensiveButShortCreation());

```

Важные ограничения:

- mapping function вызывается атомарно для ключа;

- function должна быть short and simple;

- function не должна модифицировать эту же map;

- если function бросила exception, mapping не устанавливается;

- recursive update может привести к `IllegalStateException`.

Senior-ловушка: делать внутри `computeIfAbsent` HTTP call, DB call, долгий lock, recursive map update или вызывать код, который снова трогает ту же map.

---

### 13. `ConcurrentHashMap<String, LongAdder>` для counters

Официальный популярный pattern:

```java

import java.util.concurrent.ConcurrentHashMap;

import java.util.concurrent.atomic.LongAdder;



class Histogram {

    private final ConcurrentHashMap<String, LongAdder> freqs = new ConcurrentHashMap<>();



    void increment(String key) {

        freqs.computeIfAbsent(key, k -> new LongAdder()).increment();

    }

}

```

Почему `LongAdder`:

- лучше под contention для частых increments;

- снижает горячую точку на одном atomic counter;

- хорош для metrics/frequency maps.

Senior-нюанс: `LongAdder.sum()` не обязательно linearizable snapshot относительно concurrent increments, но часто достаточно для метрик.

---

### 14. `Collections.synchronizedMap` vs `ConcurrentHashMap`

`synchronizedMap`:

- синхронизирует методы на одном mutex;

- iteration требует manual external synchronization;

- global lock снижает concurrency.

`ConcurrentHashMap`:

- lock-free reads в обычных случаях;

- локальные locks на bins;

- weakly consistent iterators;

- atomic per-key operations.

Senior-нюанс: synchronizedMap может быть проще, если тебе нужен coarse-grained lock вокруг всей map и инварианта, но обычно хуже для high-concurrency access.

---

### 15. `ConcurrentHashMap` не является cache

CHM часто используют как cache, но сам по себе он не даёт:

- TTL;

- eviction;

- max size;

- weight-based eviction;

- async refresh;

- loader deduplication с failure policy;

- metrics;

- backpressure;

- stale value policy.

Если нужна production cache — часто лучше Caffeine/Redis/managed cache, а CHM оставить для simple registry/map.

---

### 16. Bulk operations

`ConcurrentHashMap` имеет собственные bulk operations:

- `forEach`;

- `search`;

- `reduce`;

с `parallelismThreshold`.

Важные правила:

- не полагаться на ordering;

- functions должны быть side-effect-free, кроме `forEach`;

- parallelism идёт через common pool;

- speedup не гарантирован;

- для small map parallel может быть медленнее.

---

## Senior answer (30-60 секунд на собесе)

Собери ответ сам по этой структуре:

1. Что такое `ConcurrentHashMap`.

2. Чем он отличается от `HashMap` + `synchronized`.

3. Скажи, что Java 8+ CHM не segment-based в старом смысле.

4. Объясни read path: `get` обычно lock-free.

5. Объясни update path: CAS for empty bin, bin-level locking for collisions/updates.

6. Назови tree bins, resize с forwarding nodes и weakly consistent iterators.

7. Назови atomic per-key operations: `putIfAbsent`, `compute`, `merge`.

8. Назови ограничения: no nulls, no global atomic snapshot, `size()` не для control flow under updates, mapping functions short/simple/no recursive map updates.

9. Назови production-case: frequency map with `LongAdder`, registry, deduplication, simple local map — но не полноценный cache.

---

## Production case

Сценарий для самостоятельного разбора:

> В сервисе был локальный cache на `ConcurrentHashMap<String, UserProfile>`. Значения создавались через `computeIfAbsent(key, k -> loadProfileFromRemote(k))`. Под нагрузкой remote profile service начал тормозить. В итоге latency вырос не только у этого endpoint-а: потоки начали зависать внутри `computeIfAbsent`, часть update operations на соседних ключах того же bin-а блокировалась, а retries ещё усилили нагрузку на remote service.

Разбери сам:

1. Почему `computeIfAbsent` с remote call — опасный дизайн?

2. Что значит “mapping function should be short and simple”?

3. Какие операции могут блокироваться во время computation?

4. Почему плохой hash distribution усиливает проблему?

5. Как проверить thread dump?

6. Как измерить latency mapping function?

7. Как вынести remote load за пределы bin lock?

8. Когда использовать `CompletableFuture` как value?

9. Почему CHM всё ещё не полноценный cache?

10. Какой production cache выбрать и почему?

11. Какие метрики добавить?

12. Какой code review rule зафиксировать?

Ожидаемый Senior-вывод: проблема не в том, что `ConcurrentHashMap` “плохой”, а в том, что внутрь per-key atomic operation положили долгую/непредсказуемую работу.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **ConcurrentHashMap Java 8+ не объясняется старыми Segments**

   Старое “16 segments” — красный флаг, если кандидат не уточняет версию.

2. **Thread-safe map ≠ atomic business invariant**

   `map.put(a)` и `map.remove(b)` не становятся одной атомарной операцией.

3. **`get` обычно lock-free, но updates могут блокироваться локально**

   Senior объясняет read/update paths отдельно.

4. **Weakly consistent iterator — не snapshot**

   Он безопасен от `ConcurrentModificationException`, но не даёт consistent view.

5. **`compute/merge` mapping functions должны быть короткими**

   Нельзя класть туда remote calls, долгие locks, recursive updates этой же map.

6. **`size()` под concurrent updates — только estimation/monitoring**

   Для program control это race.

7. **Плохой `hashCode` всё ещё опасен**

   Tree bins помогают, но не превращают плохой key design в хороший.

8. **CHM не cache**

   Отсутствуют TTL, eviction, refresh, size bound, failure policy.

---

## Типичные ошибки и антипаттерны

### 1. Check-then-act race

```java

import java.util.concurrent.ConcurrentHashMap;



class Example {

    private final ConcurrentHashMap<String, String> map = new ConcurrentHashMap<>();



    void putOnce(String key, String value) {

        if (!map.containsKey(key)) {

            map.put(key, value);

        }

    }

}

```

Почему плохо:

- между `containsKey` и `put` другой поток может изменить map;

- нужна atomic operation: `putIfAbsent` или `computeIfAbsent`.

---

### 2. Long-running work внутри `computeIfAbsent`

```java

import java.util.concurrent.ConcurrentHashMap;



class Example {

    private final ConcurrentHashMap<String, String> cache = new ConcurrentHashMap<>();



    String get(String key) {

        return cache.computeIfAbsent(key, this::loadFromRemote);

    }



    String loadFromRemote(String key) {

        // HTTP/DB call

        return "value";

    }

}

```

Почему плохо:

- mapping function выполняется внутри atomic computation;

- другие updates могут блокироваться;

- remote latency превращается в map contention;

- failure/retry policy скрыта.

---

### 3. Recursive update в mapping function

```java

import java.util.concurrent.ConcurrentHashMap;



class Example {

    private final ConcurrentHashMap<String, String> map = new ConcurrentHashMap<>();



    String broken(String key) {

        return map.computeIfAbsent(key, k -> {

            map.put(k + ":other", "x");

            return "value";

        });

    }

}

```

Почему опасно:

- mapping function не должна модифицировать эту же map;

- возможны blocking/recursive update problems;

- implementation может бросить `IllegalStateException`.

---

### 4. Использование `size()` для control flow

```java

if (map.size() == 0) {

    initialize();

}

```

Почему плохо:

- concurrent updates делают результат transient;

- между check и action состояние уже изменилось;

- для initialization нужен другой synchronization protocol.

---

### 5. Ожидание snapshot от iterator

```java

for (var entry : map.entrySet()) {

    export(entry);

}

```

Почему может быть не то:

- iterator weakly consistent;

- часть новых entries может попасть, часть нет;

- часть удалённых может ещё быть видна;

- для backup/export нужен snapshot.

---

### 6. Mutable key

```java

final class Key {

    String id;



    Key(String id) {

        this.id = id;

    }



    public int hashCode() {

        return id.hashCode();

    }



    public boolean equals(Object obj) {

        return obj instanceof Key other && id.equals(other.id);

    }

}

```

Почему плохо:

- если изменить `id` после put, lookup ломается;

- CHM не спасает от неправильного key design;

- key должен быть immutable по fields, участвующим в equals/hashCode.

---

### 7. CHM как unbounded cache

```java

private final ConcurrentHashMap<String, byte[]> cache = new ConcurrentHashMap<>();

```

Почему опасно:

- нет max size;

- нет eviction;

- нет TTL;

- memory leak by design;

- GC pressure/OOM.

---

### 8. Parallel bulk operation с side effects

```java

map.forEach(1L, (key, value) -> {

    externalList.add(value);

});

```

Почему опасно:

- parallel bulk operations могут идти через common pool;

- нет ordering;

- side effect должен быть thread-safe;

- externalList может быть обычным `ArrayList`.

---

## Практика руками

### Задача 1 — check-then-act race

Сделай два потока, которые одновременно делают:

```java

if (!map.containsKey(key)) {

    expensiveCreate();

    map.put(key, value);

}

```

Потом перепиши через `putIfAbsent` / `computeIfAbsent`.

Результат:

- сколько раз вызвался `expensiveCreate`;

- почему check-then-act сломан;

- какой вариант защищаешь на code review.

---

### Задача 2 — `computeIfAbsent` и LongAdder frequency map

Сделай histogram:

```java

ConcurrentHashMap<String, LongAdder>

```

8–16 потоков инкрементят случайные ключи.

Результат:

- сравни с `ConcurrentHashMap<String, AtomicLong>`;

- где `LongAdder` выигрывает;

- почему `sum()` для метрик обычно нормален.

---

### Задача 3 — weakly consistent iterator

Один поток итерирует `entrySet`, другой активно добавляет/удаляет элементы.

Результат:

- докажи, что `ConcurrentModificationException` нет;

- покажи, что snapshot не гарантирован;

- объясни, где это нормально, а где нет.

---

### Задача 4 — mutable key bug

Сделай mutable key, положи в CHM, измени поле, участвующее в `hashCode`, затем попробуй `get`.

Результат:

- expected/actual;

- почему CHM не спасает;

- правило для key objects.

---

### Задача 5 — bad hashCode collision

Сделай key class:

```java

public int hashCode() { return 1; }

```

Загрузи много ключей в CHM.

Результат:

- сравни latency get/put с нормальным hash;

- попробуй Comparable key;

- объясни tree bins и почему bad hashCode всё равно плохо.

---

### Задача 6 — initial capacity resize spike

Создай CHM без initial capacity и добавь много элементов.

Повтори с правильным initial capacity.

Результат:

- время вставки;

- JFR/async-profiler/JMH-lite, если можешь;

- почему resize дорогой;

- как выбрать initial capacity.

---

### Задача 7 — recursive compute

Проверь поведение:

```java

map.computeIfAbsent("a", k -> map.computeIfAbsent("a", kk -> "x"));

```

Результат:

- какая exception/поведение;

- почему recursive update запрещён;

- что будет при другом ключе;

- почему лучше не модифицировать map внутри mapping function вообще.

---

### Задача 8 — CHM is not cache

Сделай unbounded CHM cache, который кладёт `byte[1024 * 1024]` по новым ключам.

Результат:

- growth memory;

- GC pressure;

- OOM risk;

- перепиши на Caffeine или хотя бы добавь max size policy conceptually.

---

### Задача 9 — bulk operations

Попробуй:

- `forEach(Long.MAX_VALUE, ...)`;

- `forEach(1L, ...)`;

- `reduceValues`;

- `search`.

Результат:

- какие threads используются;

- когда parallel медленнее;

- почему functions не должны зависеть от ordering.

---

### Задача 10 — thread dump при long compute

Сделай `computeIfAbsent`, внутри `Thread.sleep(10_000)`.

Параллельно запусти много updates на colliding keys.

Сними:

```bash

jcmd <pid> Thread.print

```

Результат:

- где threads waiting/blocked;

- как видно contention;

- почему mapping function должна быть short/simple.

---

## Interview questions

1. Что такое `ConcurrentHashMap`?

2. Чем он отличается от `HashMap`?

3. Чем он отличается от `Hashtable`?

4. Чем он отличается от `Collections.synchronizedMap`?

5. Правда ли, что современный CHM состоит из Segments?

6. Как обычно работает `get`?

7. Почему `get` обычно не блокируется?

8. Как работает `put` в empty bin?

9. Что происходит при collision?

10. Когда bin превращается в tree?

11. Что такое `TreeBin`?

12. Что такое `ForwardingNode`?

13. Что происходит при resize?

14. Почему resize может быть cooperative?

15. Что такое `sizeCtl` на концептуальном уровне?

16. Почему CHM не разрешает null keys/values?

17. Что означает `get(key) == null`?

18. Что такое weakly consistent iterator?

19. Почему iterator не бросает `ConcurrentModificationException`?

20. Почему iterator не snapshot?

21. Почему `size()` опасен при concurrent updates?

22. Когда использовать `mappingCount()`?

23. Что делает `putIfAbsent`?

24. Чем `computeIfAbsent` отличается от check-then-act?

25. Почему mapping function в `computeIfAbsent` должна быть короткой?

26. Почему mapping function не должна менять эту же map?

27. Что будет при recursive update?

28. Чем `compute` отличается от `merge`?

29. Когда использовать `LongAdder` как value?

30. Почему `AtomicLong` может быть хуже под contention?

31. Почему CHM не полноценный cache?

32. Как сделать snapshot CHM?

33. Почему плохой `hashCode` всё ещё опасен?

34. Как mutable key ломает CHM?

35. Можно ли использовать CHM для multi-key invariant?

36. Как ограничить memory growth у CHM?

37. Как диагностировать contention в CHM?

38. Какие метрики нужны для local registry/cache на CHM?

39. Как bulk operations используют `parallelismThreshold`?

40. Почему parallel bulk operation может быть медленнее sequential?

---

## Follow-up вопросы с подвохом

1. Если CHM thread-safe, можно ли делать `if (!containsKey) put`?

2. Если `get` lock-free, значит ли это, что оно видит latest global state?

3. Если iterator безопасен, значит ли это, что он показывает snapshot?

4. Почему `size() == 0` не должен управлять логикой при concurrent updates?

5. Почему `null` values запрещены и как это помогает concurrent semantics?

6. Что будет, если `computeIfAbsent` вернул `null`?

7. Что произойдёт, если mapping function бросит exception?

8. Может ли `computeIfAbsent` вызвать mapping function дважды?

9. Почему “exactly once per invocation if absent” не означает “once globally forever”?

10. Почему long mapping function может заблокировать unrelated updates?

11. Когда colliding keys усиливают проблему?

12. Почему tree bins не оправдывают плохой `hashCode`?

13. Почему `concurrencyLevel` в constructor сейчас скорее sizing hint, а не число segments?

14. Почему CHM может расти, но не shrink-аться обратно как cache?

15. Почему `LongAdder` не подходит, если нужен строгий linearizable counter read?

16. Почему `reduce` function должна быть associative/commutative?

17. Почему bulk operations с threshold `1` могут ударить по common pool?

18. Почему CHM не заменяет distributed lock/cache?

19. Почему compute внутри Spring transaction может быть плохой идеей?

20. Как бы ты переписал CHM cache с remote loader production-safe образом?

---

## Шпаргалка на 30 секунд

- Java 8+ CHM — не старая segment-based модель.

- `get` обычно lock-free; update — CAS for empty bin или bin-level lock.

- No null keys/values: `null` значит no mapping.

- Iterators weakly consistent: safe, но не snapshot.

- `size()`/`isEmpty()` under updates — estimation/monitoring, не control flow.

- Collisions: list → tree при threshold; resize раньше, если table мала.

- Resize cooperative, через `ForwardingNode`.

- `compute/merge` atomic per key, но function short/simple/no map modification.

- `LongAdder` pattern хорош для frequency maps.

- CHM не cache: нет TTL/eviction/max size/failure policy.

---

## Что почитать дальше

1. [Oracle Java 25 — `ConcurrentHashMap`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html)

   Главный API reference: thread-safety, weak consistency, no nulls, compute/merge contracts, bulk operations.

2. [OpenJDK source — `ConcurrentHashMap.java`](https://github.com/openjdk/jdk/blob/master/src/java.base/share/classes/java/util/concurrent/ConcurrentHashMap.java)

   Читать комментарии в начале класса и константы: `Node`, `TreeBin`, `ForwardingNode`, `ReservationNode`, `TREEIFY_THRESHOLD`, resize mechanics.

3. [Oracle Java 25 — `ConcurrentMap`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ConcurrentMap.html)

   Для понимания atomic map operations: `putIfAbsent`, `replace`, `remove(key,value)`, default compute/merge contracts.

4. [Oracle Java 25 — `LongAdder`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/atomic/LongAdder.html)

   Читать для frequency-map pattern и понимания trade-off против `AtomicLong`.

5. `Java Concurrency in Practice`, Brian Goetz — раздел про concurrent collections.

   Старее современной реализации, но отлично объясняет weak consistency и design motivations.

6. [[03_Java_Core/HashMap Deep Dive|HashMap Deep Dive]]

   Перед CHM нужно понимать обычный hash table: buckets, collisions, resize, tree bins.

---

## Недостающие смежные темы

- [[03_Java_Core/HashMap Deep Dive|HashMap Deep Dive]] — база buckets/collisions/resize/treeify.

- [[03_Java_Core/Object equals hashCode toString|Object equals hashCode toString]] — key correctness, mutable key bugs.

- LongAdder vs AtomicLong — counters under contention.

- Concurrent Collections — CHM vs CopyOnWriteArrayList vs ConcurrentLinkedQueue.

- [[04_Concurrency/ExecutorService|ExecutorService Deep Dive]] — bulk operations/common pool и background tasks.

- Cache Design Caffeine Redis — почему CHM не production cache.

- [[04_Concurrency/happens-before|JMM happens-before]] — visibility guarantees and per-key relation.

- [[05_JVM_Performance_Debug/Thread Dump Analysis|Thread Dump Analysis]] — как увидеть contention/blocked threads.

- JFR Lock Profiling — profiling contention and latency spikes.

- Bulkhead and Backpressure — защита remote loader/fan-out.

---

## Критерии закрытия темы

- [ ] Могу объяснить CHM за 60 секунд.

- [ ] Могу объяснить, почему “Segments” — устаревший ответ для Java 8+.

- [ ] Могу объяснить lock-free read path.

- [ ] Могу объяснить update path: CAS vs bin lock.

- [ ] Могу объяснить collisions и tree bins.

- [ ] Могу объяснить cooperative resize и `ForwardingNode`.

- [ ] Могу объяснить weakly consistent iterators.

- [ ] Могу объяснить, почему no nulls.

- [ ] Могу объяснить `size()` limitation.

- [ ] Могу объяснить `computeIfAbsent` restrictions.

- [ ] Могу объяснить `LongAdder` frequency map pattern.

- [ ] Могу объяснить, почему CHM не cache.

- [ ] Могу выполнить hands-on задачи 1, 2, 3, 5, 7, 10.

- [ ] Могу ответить на 30+ вопросов выше без подглядывания.

---

## Самооценка

| Критерий | 0 | 1 | 2 | 3 | 4 | 5 |

|---|---:|---:|---:|---:|---:|---:|

| Internal model | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Read/update paths | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Resize/tree bins | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Atomic operations | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Weak consistency | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Production usage | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Готов к Senior follow-up | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

---

## Связанные темы

- [[04_Concurrency/Concurrency Master Map|Concurrency Master Map]]

- [[03_Java_Core/HashMap Deep Dive|HashMap Deep Dive]]

- [[03_Java_Core/Object equals hashCode toString|Object equals hashCode toString]]

- LongAdder vs AtomicLong

- Concurrent Collections

- Cache Design Caffeine Redis

- [[04_Concurrency/happens-before|JMM happens-before]]

- [[05_JVM_Performance_Debug/Thread Dump Analysis|Thread Dump Analysis]]

- JFR Lock Profiling

- Bulkhead and Backpressure
