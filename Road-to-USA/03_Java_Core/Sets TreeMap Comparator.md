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
  - "[[03_Java_Core/Object equals hashCode toString|Object equals hashCode toString]]"
  - "[[03_Java_Core/BigDecimal Money Precision|BigDecimal Money Precision]]"
---

# HashSet, LinkedHashSet, TreeSet, TreeMap и Comparator

## TL;DR

`HashSet` реализован поверх `HashMap` и использует `hashCode + equals`. `TreeSet` и `TreeMap` используют ordering — natural `Comparable` или внешний `Comparator` — и дают O(log n), sorted traversal и range operations. Главная Senior-ловушка: для sorted collections `compare(a,b) == 0` определяет эквивалентность keys/elements, даже если `equals` возвращает false.

---

## Выбор Set

| Требование | Выбор |
|---|---|
| быстрый membership, order не нужен | `HashSet` |
| membership + insertion order | `LinkedHashSet` |
| sorted order, floor/ceiling/ranges | `TreeSet` |
| enum flags | `EnumSet` |
| concurrent membership | подходящая concurrent set/view |
| immutable result | `Set.copyOf` / `Set.of` |

`HashSet` хранит element как key backing `HashMap`, а value — internal sentinel. Поэтому качество `equals/hashCode` напрямую определяет поведение set.

---

## `TreeMap` и red-black tree

`TreeMap` — navigable sorted map, обычно реализован red-black tree. Основные операции `get/put/remove` — O(log n). Главное преимущество не «альтернатива HashMap», а ordering/range API:

```java
NavigableMap<Instant, Event> events = new TreeMap<>();

var from = Instant.parse("2026-07-05T10:00:00Z");
var to   = Instant.parse("2026-07-05T11:00:00Z");

NavigableMap<Instant, Event> window = events.subMap(from, true, to, false);
Map.Entry<Instant, Event> next = events.ceilingEntry(from);
```

`subMap`, `headMap`, `tailMap`, `descendingMap` обычно views, а не snapshots.

---

## Comparator contract

Comparator должен обеспечивать:

- anti-symmetry по знаку;
- transitivity;
- consistency для equivalence class;
- желательно consistency with equals.

Не писать comparator через subtraction:

```java
// Плохо: overflow
Comparator<Job> bad = (a, b) -> a.priority() - b.priority();

// Хорошо
Comparator<Job> good = Comparator.comparingInt(Job::priority);
```

Chain:

```java
Comparator<User> byRiskThenId = Comparator
        .comparingInt(User::riskScore)
        .reversed()
        .thenComparing(User::id);
```

Последний tie-breaker важен: если comparator возвращает `0` для разных domain objects, `TreeSet` сохранит только один, а `TreeMap.put` заменит value.

---

## Inconsistent with equals

```java
record Person(long id, String name) { }

Comparator<Person> byName = Comparator.comparing(Person::name);
Set<Person> people = new TreeSet<>(byName);

people.add(new Person(1, "Alex"));
people.add(new Person(2, "Alex"));

System.out.println(people.size()); // 1
```

Set считает элементы эквивалентными по comparator. Если uniqueness должна быть по `id`, comparator обязан включить `id` либо структура выбрана неверно.

Официальный API допускает comparator inconsistent with equals, но предупреждает о «strange» behavior относительно общего Set/Map contract. В production такой comparator должен быть явно документирован.

---

## BigDecimal как canonical follow-up

`BigDecimal.equals` учитывает value и scale, а `compareTo` — numerical value:

```java
BigDecimal a = new BigDecimal("1.0");
BigDecimal b = new BigDecimal("1.00");

System.out.println(a.equals(b));           // false
System.out.println(a.compareTo(b) == 0);  // true
```

Следствие:

```java
new HashSet<>(List.of(a, b)).size(); // 2
new TreeSet<>(List.of(a, b)).size(); // 1
```

Это один из лучших вопросов для проверки понимания equality vs ordering.

---

## Mutable fields в ordering

Если element уже находится в `TreeSet`, изменение поля, участвующего в comparator, ломает tree invariant. Element физически остаётся в прежней позиции, а lookup/remove могут не найти его.

Правило аналогично mutable key в HashMap:

- fields equality/ordering должны быть стабильны, пока object хранится в structure;
- предпочтительны immutable keys/elements;
- mutation выполняется через remove → change → add, если это вообще оправдано.

---

## Null semantics

Natural ordering обычно не принимает null. Custom comparator может:

```java
Comparator<String> comparator = Comparator.nullsLast(String.CASE_INSENSITIVE_ORDER);
NavigableSet<String> names = new TreeSet<>(comparator);
```

Но разрешение null в sorted domain structure редко улучшает design. Оно должно быть explicit business choice.

---

## `PriorityQueue` не является sorted list

`PriorityQueue` гарантирует, что head — минимальный/максимальный по comparator element. Iterator не обязан возвращать полностью sorted sequence.

Чтобы извлечь в priority order, нужно последовательно `poll()` или скопировать и отсортировать, учитывая mutation/cost.

Также queue допускает duplicate priorities; comparator tie не означает, что один element заменит другой, в отличие от `TreeSet`.

---

## EnumSet и EnumMap

Для enum keys/elements:

```java
enum Permission { READ, WRITE, DELETE }

Set<Permission> permissions = EnumSet.of(Permission.READ, Permission.WRITE);
Map<Permission, Handler> handlers = new EnumMap<>(Permission.class);
```

Преимущества:

- compact representation;
- predictable enum order;
- type safety;
- обычно меньше overhead, чем hash structures.

Риск persistence: хранение ordinal enum в DB/API ломается при reorder. Это уже boundary issue, а не недостаток EnumSet.

---

## Senior answer — 30–60 секунд

> `HashSet` использует hashCode/equals и подходит для membership без порядка. `LinkedHashSet` добавляет encounter order. `TreeSet` и `TreeMap` используют comparator или natural ordering, дают O(log n), sorted traversal и range operations. Ключевая ловушка: в sorted collections `compare == 0` определяет duplicate/equal key, поэтому comparator inconsistent with equals может потерять элемент или заменить mapping. Comparator должен быть transitive, не должен использовать subtraction из-за overflow и часто требует tie-breaker. Fields, участвующие в hash или ordering, должны быть стабильны.

---

## Production cases

### Потеря пользователей в TreeSet

Comparator сортировал только по display name. Пользователи с одинаковым name считались duplicate. Исправление — добавить stable ID tie-breaker либо хранить List и сортировать view.

### Mutable scheduled task

Task priority изменялся после insertion в `TreeSet`, после чего task не удалялся. Исправление — immutable scheduling key и reinsert workflow или `PriorityQueue` с controlled updates.

### Range query in memory

Код фильтровал весь `HashMap` по timestamp. Если dataset bounded и нужен frequent floor/ceiling/range, `TreeMap` может быть подходящей in-memory index. Но для large persistent data лучше query/index в DB, а не бесконечная map в heap.

---

## Практика

- [ ] Написать comparator с overflow и воспроизвести неверный order.
- [ ] Воспроизвести `TreeSet` loss при comparator without tie-breaker.
- [ ] Сравнить HashSet и TreeSet на BigDecimal scales.
- [ ] Использовать `floorEntry`, `ceilingEntry`, `subMap` в scheduling case.
- [ ] Показать, что range result — backed view.
- [ ] Выбрать между Set, sorted List и Map для пяти cases.

---

## Interview questions

1. Как `HashSet` связан с `HashMap`?
2. Когда выбирать `LinkedHashSet`?
3. Чем `TreeSet` отличается от sorted `ArrayList`?
4. Что определяет duplicate в `TreeSet`?
5. Что произойдёт при comparator inconsistent with equals?
6. Какие свойства обязан соблюдать comparator?
7. Почему subtraction comparator опасен?
8. Зачем tie-breaker в comparator?
9. Как mutable ordering field ломает tree structure?
10. Что дают `floor`, `ceiling`, `lower`, `higher`?
11. `subMap` — copy или view?
12. Почему `TreeMap` не drop-in replacement для HashMap?
13. Как null обрабатывается в sorted collections?
14. Почему `PriorityQueue` iterator не sorted?
15. Чем priority equivalence отличается от TreeSet equivalence?
16. Почему BigDecimal ведёт себя по-разному в HashSet и TreeSet?
17. Когда `EnumSet/EnumMap` лучший выбор?
18. Как выбрать между TreeMap и DB index?
19. Может ли comparator быть stateful? Почему это опасно?
20. Как тестировать comparator property-based tests?

---

## Официальные источники

- [HashSet — Java SE 25 API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/HashSet.html)
- [TreeSet — Java SE 25 API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/TreeSet.html)
- [TreeMap — Java SE 25 API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/TreeMap.html)
- [Comparator — Java SE 25 API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Comparator.html)
- [NavigableMap — Java SE 25 API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/NavigableMap.html)
- [EnumSet — Java SE 25 API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/EnumSet.html)

## Критерии закрытия темы

- [ ] Различаю equality и ordering.
- [ ] Воспроизвожу inconsistent comparator bug.
- [ ] Использую range API без подсказки.
- [ ] Не называю PriorityQueue sorted collection.
- [ ] Отвечаю минимум на 16 из 20 вопросов с score ≥ 4.
