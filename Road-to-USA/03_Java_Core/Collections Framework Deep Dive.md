---
type: skill
area: Java Core
level: senior
status: active
priority: P0
updated: 2026-07-05
last_verified: 2026-07-05
versions: Java 21–25
related:
  - "[[03_Java_Core/HashMap Deep Dive|HashMap Deep Dive]]"
  - "[[03_Java_Core/ArrayList LinkedList ArrayDeque|ArrayList LinkedList ArrayDeque]]"
  - "[[03_Java_Core/Sets TreeMap Comparator|Sets TreeMap Comparator]]"
  - "[[03_Java_Core/Generics Deep Dive|Generics Deep Dive]]"
---

# Collections Framework Deep Dive

## TL;DR

Senior не выбирает collection по школьной таблице Big-O. Он сначала определяет invariants и workload: нужна ли uniqueness, ordering, indexing, range query, queue semantics, null policy, mutation, concurrency, snapshot, memory locality и expected size. После этого выбирает interface и реализацию.

Главный принцип:

> Выбирай минимальный контракт, который выражает задачу, а не любимый concrete class.

`List`, `Set`, `Queue/Deque`, `Map` отвечают на разные вопросы. `Collections` и factory methods добавляют algorithms, wrappers и immutable/unmodifiable representations. Views, iteration order, equality semantics и concurrent modification часто важнее голой асимптотики.

---

## Карта выбора

```mermaid
graph TD
    A[Какая семантика данных?] --> B[Sequence]
    A --> C[Unique membership]
    A --> D[Key -> value]
    A --> E[Queue / stack]

    B --> B1[ArrayList default]
    B --> B2[ArrayDeque for ends]
    B --> B3[LinkedList rare/special]
    C --> C1[HashSet default]
    C --> C2[LinkedHashSet ordered]
    C --> C3[TreeSet sorted/range]
    C --> C4[EnumSet enum keys]
    D --> D1[HashMap default]
    D --> D2[LinkedHashMap ordered]
    D --> D3[TreeMap sorted/range]
    D --> D4[EnumMap enum keys]
    E --> E1[ArrayDeque default]
    E --> E2[PriorityQueue priority]
    E --> E3[BlockingQueue concurrency]
```

---

## Сначала interface, затем implementation

| Потребность | Минимальный контракт |
|---|---|
| последовательность с duplicates | `List` |
| uniqueness | `Set` |
| key-value lookup | `Map` |
| FIFO/LIFO operations | `Queue` / `Deque` |
| sorted lookup/ranges | `NavigableSet` / `NavigableMap` |
| fixed read-only result | immutable `List/Set/Map` |
| concurrent producer-consumer | `BlockingQueue` или другая concurrent abstraction |

Метод, которому нужен только iteration, не должен требовать `ArrayList`. Метод, которому нужен lookup по key, не должен принимать `List<Pair<K,V>>`.

```java
// Слишком конкретно
void export(ArrayList<Order> orders) { }

// Контракт отражает потребность только в чтении/iteration
void export(Collection<? extends Order> orders) { }
```

Но «принимать максимально общий тип» тоже не абсолют: если порядок и random access являются частью алгоритма, `List` корректнее `Collection`.

---

## Матрица реализаций

| Тип | Сильная сторона | Частая production-ловушка |
|---|---|---|
| `ArrayList` | random access, locality, дешёвый append | insertion/removal shifts, retained capacity |
| `LinkedList` | Deque + stable node links | memory overhead, cache misses, index traversal |
| `ArrayDeque` | быстрый stack/queue на концах | не thread-safe, null запрещён |
| `HashSet` | membership | equality/hash bugs, no order |
| `LinkedHashSet` | uniqueness + encounter order | больше memory |
| `TreeSet` | sorted/range | comparator equality semantics |
| `HashMap` | general lookup | mutable keys, resize, no order |
| `LinkedHashMap` | order/access order | не concurrent cache |
| `TreeMap` | sorted keys/ranges | O(log n), comparator contract |
| `EnumSet/EnumMap` | enum domain, compact/fast | только один enum type |
| `PriorityQueue` | доступ к min/max по comparator | iterator не sorted traversal |
| `CopyOnWriteArrayList` | много reads, очень мало writes | write copies whole array |

---

## Complexity без самообмана

Таблица Big-O — только старт. Реальный cost определяется:

- allocation и object headers;
- cache locality и pointer chasing;
- branch prediction;
- resize/copy;
- complexity пользовательских `equals/hashCode/comparator`;
- iteration pattern;
- boxing;
- concurrency contention;
- размером данных и GC pressure.

Например, `LinkedList` имеет O(1) insertion **только если node position уже известна через iterator**. `add(index, value)` сначала делает O(n) traversal. В типичном backend `ArrayList` часто быстрее даже при некоторых shifts из-за contiguous memory и меньшего количества allocations.

---

## Equality коллекций

- `List.equals` учитывает порядок и equality каждого элемента.
- `Set.equals` не учитывает order, сравнивает membership.
- `Map.equals` сравнивает mappings.
- Sorted collections используют ordering для внутренней эквивалентности элементов/keys.

Это создаёт важный разрыв:

```java
new BigDecimal("1.0").equals(new BigDecimal("1.00")) // false
new BigDecimal("1.0").compareTo(new BigDecimal("1.00")) // 0
```

В `HashSet` значения могут сосуществовать, а `TreeSet` с natural ordering может считать второе duplicate. Это не «баг дерева», а следствие разных equality mechanisms.

---

## Encounter order и Sequenced Collections

Encounter order — порядок, в котором элементы обходятся API.

- `ArrayList`, `LinkedList`, `LinkedHashSet`, `LinkedHashMap`, sorted collections имеют определённый order.
- `HashSet` и `HashMap` не гарантируют order.
- Начиная с Java 21, sequenced interfaces унифицируют first/last/reversed semantics для collections с определённым encounter order.

Не путать:

- insertion order;
- access order;
- sorted order;
- arbitrary implementation order.

Тест, который случайно ожидает iteration order `HashMap`, является flaky design даже если годами «работает».

---

## Views, copies, unmodifiable и immutable

### Backed view

`subList`, `keySet`, `entrySet`, `values`, `reversed` часто являются views. Они связаны с backing collection.

```java
List<Integer> base = new ArrayList<>(List.of(1, 2, 3, 4));
List<Integer> view = base.subList(1, 3);
view.clear();
System.out.println(base); // [1, 4]
```

### Unmodifiable wrapper

```java
List<Order> readOnly = Collections.unmodifiableList(mutable);
```

Wrapper запрещает mutation через себя, но backing list всё ещё может изменяться.

### Immutable snapshot/copy

```java
List<Order> snapshot = List.copyOf(mutable);
```

Это отдельное read-only representation на уровне collection structure. Однако элементы внутри могут оставаться mutable — shallow immutability.

### `Arrays.asList`

Fixed-size list backed by array:

- `set` разрешён;
- `add/remove` бросают `UnsupportedOperationException`;
- изменение array отражается в list и наоборот.

На интервью важно назвать конкретную semantics, а не просто «immutable list» — это неверно.

---

## Iterator, structural modification и fail-fast

Fail-fast iterators используют best-effort detection structural modification. В обычной коллекции безопасное удаление во время iteration:

```java
Iterator<Order> it = orders.iterator();
while (it.hasNext()) {
    if (it.next().isExpired()) {
        it.remove();
    }
}
```

Или `removeIf`.

Небезопасно:

```java
for (Order order : orders) {
    if (order.isExpired()) {
        orders.remove(order);
    }
}
```

Но `ConcurrentModificationException` не является concurrency control. Она может возникнуть в одном thread при неправильной mutation и может не возникнуть при data race.

---

## Bulk operations и скрытая сложность

- `containsAll`, `removeAll`, `retainAll` зависят от типа обеих collections.
- `list.contains` внутри цикла может создать O(n²).
- Преобразование второго набора в `HashSet` иногда меняет алгоритм на близкий к O(n).
- `Collections.sort`/`List.sort` зависит от comparator cost и данных.
- `distinct` в stream хранит seen-state и может расходовать много памяти.
- `groupingBy` materializes map и lists, что важно для больших наборов.

Пример:

```java
List<Long> blockedIds = loadBlockedIds();
Set<Long> blocked = new HashSet<>(blockedIds);

List<User> allowed = users.stream()
        .filter(user -> !blocked.contains(user.id()))
        .toList();
```

Это не автоматическая оптимизация: при маленьком `blockedIds` создание set может быть лишним. Senior объясняет workload и измерение.

---

## Null policy

Java Collections Framework не имеет единой null policy:

- `ArrayList`, `HashMap`, `HashSet` допускают null;
- `ArrayDeque` не допускает null, потому что `null` используется как sentinel для `poll/peek`;
- `TreeMap/TreeSet` зависят от comparator/natural ordering;
- `List.of`, `Set.of`, `Map.of`, `copyOf` запрещают null;
- concurrent collections часто запрещают null, чтобы устранить ambiguity.

Публичный API должен явно выбирать policy, а не наследовать случайное поведение implementation.

---

## Defensive API design

### Не отдавать mutable internals

```java
public final class OrderBatch {
    private final List<Order> orders;

    public OrderBatch(List<Order> orders) {
        this.orders = List.copyOf(orders);
    }

    public List<Order> orders() {
        return orders;
    }
}
```

`List.copyOf` защищает structure от внешнего изменения. Если `Order` mutable, для deep immutability нужны immutable elements или deep copy.

### Не возвращать live JPA collection как API

Lazy collection может:

- инициировать запрос вне ожидаемого места;
- вызвать `LazyInitializationException`;
- утечь в serialization;
- быть изменена клиентом;
- создать N+1.

Boundary должен возвращать DTO/snapshot, а не persistence internals.

---

## Concurrency boundary

Обычные collections не становятся thread-safe после `volatile` reference. Нужно различать:

- immutable snapshot + safe publication;
- thread confinement;
- synchronized wrapper;
- explicit lock;
- concurrent collection;
- copy-on-write;
- message passing.

`Collections.synchronizedList` синхронизирует individual methods, но iteration требует синхронизации на wrapper:

```java
List<Order> list = Collections.synchronizedList(new ArrayList<>());

synchronized (list) {
    for (Order order : list) {
        process(order);
    }
}
```

Compound operation `if (!list.contains(x)) list.add(x)` всё равно не атомарна без общей critical section.

---

## Senior answer — 30–60 секунд

> Я выбираю collection от semantics и workload. `ArrayList` — default sequence, `ArrayDeque` — default queue/stack, `HashSet/HashMap` — default membership/lookup, linked variants — когда нужен encounter order, tree variants — когда нужны sorting и ranges, enum variants — для enum keys. Затем проверяю mutation, null policy, equality/comparator contract, expected size, concurrency и нужен ли snapshot или backed view. Big-O недостаточно: у linked structures высокий allocation и плохая locality, а hash-based collections зависят от keys и resize. Unmodifiable wrapper не равен immutable copy, fail-fast не равен thread-safety.

---

## Production cases

### O(n²) через `List.contains`

Сервис сравнивал 100k records с 50k blocked IDs через nested `List.contains`. CPU вырос после роста данных. Решение: сначала измерить, затем построить `HashSet` для membership и добавить guard на объём.

### Утечка mutable collection

Domain object возвращал internal `ArrayList`. Клиент очистил её и нарушил invariant aggregate. Решение: defensive copy на входе и unmodifiable/immutable exposure.

### Flaky JSON order

Ответ строился из `HashMap`, тесты и downstream ожидали стабильный порядок. Решение: либо ordering не является contract и тест исправляется, либо явно выбирается ordered representation.

---

## Практика

- [ ] Для 12 use cases выбрать collection и защитить trade-offs.
- [ ] Воспроизвести связь `subList` и backing list.
- [ ] Сравнить `unmodifiableList` и `List.copyOf` после изменения source.
- [ ] Показать `Arrays.asList` fixed-size semantics.
- [ ] Найти O(n²) через `contains` в sample code и переписать.
- [ ] Проверить null policy пяти реализаций.
- [ ] Спроектировать API, который не отдаёт mutable internals.

---

## Interview questions

1. Как ты выбираешь collection для нового use case?
2. Почему `ArrayList` обычно default для `List`?
3. Почему Big-O не объясняет реальную разницу `ArrayList` и `LinkedList`?
4. Когда `ArrayDeque` лучше обоих?
5. Чем insertion order, sorted order и encounter order отличаются?
6. Почему нельзя зависеть от порядка `HashMap`?
7. Чем backed view отличается от copy?
8. Чем unmodifiable wrapper отличается от immutable snapshot?
9. Какие особенности у `Arrays.asList`?
10. Почему `List.of` не принимает null?
11. Как equality отличается у List, Set и sorted Set?
12. Что произойдёт при comparator inconsistent with equals?
13. Почему `PriorityQueue` iterator не выдаёт элементы по priority order?
14. Что означает fail-fast best-effort?
15. Как корректно удалять элементы во время iteration?
16. Почему synchronized wrapper не делает compound operation atomic?
17. В каком workload подходит `CopyOnWriteArrayList`?
18. Когда `EnumSet/EnumMap` лучше hash implementations?
19. Как `contains` внутри цикла превращается в performance incident?
20. Как защитить domain object от внешней mutation collection?

---

## Официальные источники

- [Collections Framework — Java SE 25](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/doc-files/coll-index.html)
- [Collections Framework overview](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/doc-files/coll-overview.html)
- [Collection API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Collection.html)
- [List API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/List.html)
- [SequencedCollection API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/SequencedCollection.html)
- [Collections API design FAQ](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/doc-files/coll-designfaq.html)

## Критерии закрытия темы

- [ ] Выбираю collection по 10 production cases без таблицы-подсказки.
- [ ] Объясняю views/copies/wrappers на коде.
- [ ] Не называю fail-fast thread-safety.
- [ ] Вижу скрытое O(n²).
- [ ] Защищаю API от mutable internals.
- [ ] Отвечаю минимум на 16 из 20 вопросов с score ≥ 4.
