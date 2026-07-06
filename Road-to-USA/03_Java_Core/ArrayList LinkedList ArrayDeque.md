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
  - "[[03_Java_Core/Collections Framework Deep Dive|Collections Framework Deep Dive]]"
  - "[[03_Java_Core/Immutability Defensive Copy String|Immutability Defensive Copy String]]"
---

# ArrayList, LinkedList и ArrayDeque

## TL;DR

`ArrayList` — default для последовательностей: contiguous backing array, O(1) random access, amortized O(1) append и хорошая cache locality. `LinkedList` — doubly-linked nodes, поэтому random access O(n), высокий allocation overhead и pointer chasing; её «O(1) вставка» применима только при уже найденной позиции. Для queue/stack почти всегда лучше `ArrayDeque`.

Senior-ответ должен опираться на workload, а не на формулу «частые вставки — LinkedList».

---

## Внутреннее представление

### `ArrayList`

```text
ArrayList
  size = 4
  elementData -> [A][B][C][D][null][null]...
                  0  1  2  3
```

- элементы хранятся в object array;
- `size` отделён от capacity;
- append может вызвать growth и array copy;
- remove из середины сдвигает tail через bulk copy;
- capacity может остаться большой после удаления элементов.

### `LinkedList`

```text
null <- [prev|A|next] <-> [prev|B|next] <-> [prev|C|next] -> null
```

Каждый element требует отдельной node с references. Поиск index идёт от начала или конца, whichever closer.

### `ArrayDeque`

Circular array с head/tail indexes. Добавление и удаление на концах обычно amortized O(1), без node на каждый элемент.

---

## Операции и реальные оговорки

| Операция | ArrayList | LinkedList | ArrayDeque |
|---|---:|---:|---:|
| `get(index)` | O(1) | O(n) | не List contract |
| append | amortized O(1) | O(1) | amortized O(1) |
| add/remove first | O(n) shift | O(1) | amortized O(1) |
| add/remove last | amortized O(1) | O(1) | amortized O(1) |
| insert by index | O(n) shift | O(n) traversal + O(1) relink | не применимо |
| memory per element | reference in array | node + several references | reference in array |
| locality | хорошая | плохая | хорошая |

`LinkedList.add(index, value)` не O(1): сначала нужно найти node. O(1) relink доступен при `ListIterator`, уже установленном на нужной позиции.

---

## Почему `ArrayList` часто быстрее даже при shifts

1. Array memory compact и лучше использует CPU cache.
2. Copy contiguous references оптимизируется JVM/native primitives.
3. Linked nodes создают больше allocations и GC work.
4. Pointer chasing плохо prefetch-ится.
5. Дополнительные object headers и references увеличивают footprint.
6. Реальные datasets часто читаются/итерируются чаще, чем модифицируются в середине.

Поэтому выбор нельзя делать только по asymptotic notation.

---

## Growth, capacity и latency

API не обещает конкретный коэффициент роста `ArrayList`; это implementation detail. Гарантируется amortized constant-time append.

Когда ожидаемый размер известен:

```java
List<Order> orders = new ArrayList<>(expectedCount);
```

Плюсы:

- меньше reallocations;
- меньше copies;
- более стабильная latency.

Минус чрезмерного capacity — memory waste. После массового удаления `trimToSize()` существует, но вызывать его автоматически после каждого shrink нельзя: это может создать allocation churn и последующие regrowth.

---

## `subList` — view, не новая list

```java
List<Integer> base = new ArrayList<>(List.of(1, 2, 3, 4, 5));
List<Integer> page = base.subList(1, 4);
page.set(0, 20);
System.out.println(base); // [1, 20, 3, 4, 5]
```

Structural modification backing list вне view может сделать дальнейшее поведение view undefined по контракту и часто приводит к `ConcurrentModificationException`.

Memory retention pattern: маленький long-lived view может удерживать backing structure дольше ожидаемого. Для независимого результата:

```java
List<Integer> copy = new ArrayList<>(base.subList(1, 4));
```

---

## `remove(int)` vs `remove(Object)`

Классическая, но не совсем junior ловушка в generic коде:

```java
List<Integer> ids = new ArrayList<>(List.of(10, 20, 30));
ids.remove(1);                  // удаляет element at index 1 -> 20
ids.remove(Integer.valueOf(30)); // удаляет value 30
```

На Senior уровне важно не просто знать overload, а видеть API ambiguity и выбирать более явный код (`removeIf`, iterator, domain wrapper).

---

## Queue/stack: почему `ArrayDeque`

Не использовать legacy `Stack` для нового кода. `ArrayDeque` реализует `Deque`:

```java
Deque<Task> stack = new ArrayDeque<>();
stack.push(task);
Task next = stack.pop();

Deque<Task> queue = new ArrayDeque<>();
queue.addLast(task);
Task first = queue.removeFirst();
```

Pairs методов:

| Throws if empty/full | Special value |
|---|---|
| `add/remove/element` | `offer/poll/peek` |

`ArrayDeque` запрещает null, поэтому `poll() == null` однозначно означает empty.

`LinkedList` имеет одновременно `List` и `Deque` APIs, что иногда создаёт менее ясную semantics. Если нужна только очередь — объявлять `Deque`, обычно создавать `ArrayDeque`.

---

## Mutation во время iteration

```java
orders.removeIf(Order::isExpired);
```

или iterator. Нельзя модифицировать list напрямую внутри enhanced for.

Для batch removal `removeIf` может быть понятнее и эффективнее многократного `remove`, который каждый раз сдвигает tail.

---

## Concurrency

Ни одна из трёх коллекций не thread-safe.

Варианты:

- immutable snapshot;
- confinement;
- synchronized wrapper/lock;
- `CopyOnWriteArrayList` для read-mostly small lists;
- concurrent deque/queue для соответствующей задачи;
- `BlockingQueue` для producer-consumer с backpressure semantics.

`CopyOnWriteArrayList` дорого копирует весь array на write и не подходит для frequent mutation.

---

## Senior answer — 30–60 секунд

> `ArrayList` — мой default для List: O(1) random access, amortized O(1) append, компактная память и хорошая locality. Вставка/удаление в середине требует shift, но на реальных workloads это часто дешевле linked structure. `LinkedList` даёт O(1) relink только когда позиция уже найдена; index access всё равно O(n), плюс node allocation и cache misses. Для queue или stack я выбираю `ArrayDeque`, а не `LinkedList` и не legacy `Stack`. Затем проверяю expected size, mutation pattern, views, memory retention и concurrency.

---

## Production cases

### Retained giant backing list

Код сохранил `subList` из большого результата как cache entry. Даже маленькая logical page удерживала крупный backing data graph. Решение — materialize copy на boundary.

### Queue на `ArrayList.remove(0)`

Каждое извлечение сдвигало remaining elements, создавало O(n²) processing. Решение — `ArrayDeque`.

### «Оптимизация» на LinkedList

Команда заменила `ArrayList` из-за вставок по index, но алгоритм всё равно искал index и стал медленнее из-за traversal и allocation. Решение — пересмотреть алгоритм/iterator либо использовать buffer/batching.

---

## Практика

- [ ] Benchmark append, indexed read, iteration, middle insertion для трёх structures.
- [ ] Повторить benchmark с small и large objects.
- [ ] Показать growth и retained capacity через JOL/heap dump.
- [ ] Воспроизвести `subList` view behavior.
- [ ] Переписать queue с `remove(0)` на `ArrayDeque`.
- [ ] Решить case, где `ListIterator` делает linked insertion действительно O(1) после positioning.

---

## Interview questions

1. Почему `ArrayList` является default List в большинстве backend cases?
2. Что означает amortized O(1) append?
3. API гарантирует конкретный growth factor?
4. Когда initial capacity полезен и когда вреден?
5. Почему `LinkedList` insertion часто не O(1) в реальном коде?
6. Как CPU cache locality влияет на выбор?
7. Почему `ArrayDeque` лучше для queue/stack?
8. Чем `poll` отличается от `remove`?
9. Почему `ArrayDeque` запрещает null?
10. Что такое `subList`: copy или view?
11. Какие риски structural modification backing list?
12. Как избежать retention при хранении маленького subList?
13. Чем `remove(int)` и `remove(Object)` опасны для `List<Integer>`?
14. Почему repeated `remove(0)` создаёт плохой алгоритм?
15. Когда `CopyOnWriteArrayList` оправдан?
16. Почему `trimToSize` нельзя вызывать бездумно?
17. Что означает marker interface `RandomAccess`?
18. Как выбрать collection для batch append + sequential read?
19. Как выбрать collection для work queue между threads?
20. Как доказать выбор benchmark-ом, не написав некорректный microbenchmark?

---

## Официальные источники

- [ArrayList — Java SE 25 API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayList.html)
- [LinkedList — Java SE 25 API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/LinkedList.html)
- [ArrayDeque — Java SE 25 API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayDeque.html)
- [Deque — Java SE 25 API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Deque.html)

## Критерии закрытия темы

- [ ] Не говорю «частые вставки = LinkedList» без workload.
- [ ] Объясняю locality и allocation.
- [ ] Использую `ArrayDeque` как default queue/stack.
- [ ] Знаю view semantics `subList`.
- [ ] Отвечаю минимум на 16 из 20 вопросов с score ≥ 4.
