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
  - "[[03_Java_Core/Functional Interfaces Predicate Consumer Supplier Function|Functional Interfaces]]"
  - "[[03_Java_Core/Generics Deep Dive|Generics Deep Dive]]"
  - "[[03_Java_Core/Collections Framework Deep Dive|Collections Framework Deep Dive]]"
  - "[[04_Concurrency/Concurrency Master Map|Concurrency Master Map]]"
---

# Stream API, Collectors и parallelism

## TL;DR

Stream — одноразовое lazy pipeline-представление вычисления, а не collection. Source → intermediate operations → terminal operation. Senior должен понимать stateless/stateful operations, encounter order, non-interference, side effects, reduction contracts, collector anatomy, `toList` semantics, short-circuiting, primitive streams, spliterator и причины, по которым `parallelStream()` часто ухудшает production.

---

## Mental model

```text
source
  -> intermediate op (lazy)
  -> intermediate op (lazy/stateful?)
  -> terminal op
       -> traversal actually starts
       -> elements flow through fused pipeline
```

Пример:

```java
List<Long> ids = orders.stream()
        .filter(Order::paid)
        .map(Order::id)
        .toList();
```

До terminal operation вычисление обычно не выполняется.

---

## Stream не хранит данные

Collection отвечает за storage. Stream описывает computation над source. Он:

- consumption-once;
- может быть finite/infinite;
- может иметь IO resource;
- может быть sequential/parallel;
- наследует или теряет encounter order;
- не должен переиспользоваться после terminal operation.

```java
Stream<String> stream = Stream.of("a", "b");
stream.count();
stream.count(); // IllegalStateException
```

---

## Intermediate operations

### Stateless

`map`, `filter`, `peek` обычно обрабатывают element независимо.

### Stateful

`distinct`, `sorted`, некоторые `limit/skip` scenarios требуют state/buffering или coordination. Они могут:

- materialize значительный state;
- ломать streaming latency;
- ухудшать parallel scalability;
- требовать encounter order.

`sorted` на бесконечном stream никогда не завершит production результата.

---

## Lazy и short-circuiting

```java
boolean hasFraud = transactions.stream()
        .filter(Transaction::highRisk)
        .anyMatch(FraudRules::matches);
```

`anyMatch` может остановить traversal после первого match. Порядок operations влияет на cost:

```java
// Дешёвый filter до дорогого map
stream.filter(this::cheapPredicate)
      .map(this::expensiveTransformation)
      .findFirst();
```

Но optimizer не переставляет arbitrary operations за разработчика: semantics и side effects ограничивают reorder.

---

## Non-interference и side effects

Source не должен structurally изменяться во время pipeline, если source не поддерживает concurrent semantics. Lambdas должны по возможности быть stateless и non-interfering.

Плохо:

```java
List<Long> result = new ArrayList<>();
orders.parallelStream().forEach(order -> result.add(order.id()));
```

Data race, lost updates или corruption.

Правильно:

```java
List<Long> result = orders.parallelStream()
        .map(Order::id)
        .toList();
```

Но правильная thread-safety ещё не доказывает, что parallel выгоден.

### `peek`

`peek` предназначен в основном для debugging/observation. Бизнес-логику в `peek` помещать нельзя:

- lazy pipeline может вообще не пройти все elements;
- short-circuiting меняет число вызовов;
- optimization может изменить execution details;
- side effect усложняет тестирование и retry.

---

## `map` vs `flatMap` vs `mapMulti`

- `map`: один input → один output.
- `flatMap`: один input → stream outputs, затем flatten.
- `mapMulti`: imperative emission без создания stream на каждый input; полезен для 0..N outputs и некоторых performance-sensitive pipelines.

```java
List<LineItem> items = orders.stream()
        .flatMap(order -> order.items().stream())
        .toList();
```

`flatMap(Optional::stream)` удобно flatten-ит optional results.

---

## Reduction contracts

### `reduce`

Для associative accumulation:

```java
long total = numbers.stream().reduce(0L, Long::sum);
```

В parallel pipeline accumulator/combiner должны соответствовать identity и associativity. Floating-point addition не строго associative, поэтому parallel regrouping может менять low-order bits.

Плохой reduce для mutable container:

```java
// Не использовать mutable ArrayList как identity таким способом
List<String> bad = stream.reduce(
        new ArrayList<>(),
        (list, item) -> { list.add(item); return list; },
        (left, right) -> { left.addAll(right); return left; }
);
```

Для mutable reduction существует `collect`.

---

## Anatomy of Collector

Collector состоит из:

1. supplier — создать mutable result container;
2. accumulator — добавить element;
3. combiner — объединить partial results;
4. finisher — преобразовать accumulator type в result;
5. characteristics — свойства (`CONCURRENT`, `UNORDERED`, `IDENTITY_FINISH`).

```java
Map<Status, Long> counts = orders.stream()
        .collect(Collectors.groupingBy(
                Order::status,
                Collectors.counting()
        ));
```

Senior follow-up: `groupingByConcurrent` не автоматически быстрее; benefit зависит от parallel stream, ordering, contention, downstream collector и data distribution.

---

## `toList`, `Collectors.toList`, `toCollection`

```java
List<Order> a = stream.toList();
List<Order> b = stream.collect(Collectors.toList());
List<Order> c = stream.collect(Collectors.toCollection(ArrayList::new));
```

- `Stream.toList()` возвращает unmodifiable list по API contract.
- `Collectors.toList()` не гарантирует конкретный type, mutability, serializability или thread-safety.
- `toCollection(ArrayList::new)` выбирают, когда нужен конкретный mutable type.

Не полагаться на текущую concrete implementation `Collectors.toList()`.

---

## Duplicate keys в `toMap`

```java
Map<String, User> byEmail = users.stream()
        .collect(Collectors.toMap(User::email, Function.identity()));
```

Duplicate key бросит `IllegalStateException`. Нужно явно определить policy:

```java
Map<String, User> latest = users.stream()
        .collect(Collectors.toMap(
                User::email,
                Function.identity(),
                (left, right) -> right,
                LinkedHashMap::new
        ));
```

Merge function — business decision, не boilerplate. «Оставить первый» может скрыть data quality bug.

---

## Ordering

- `findFirst` уважает encounter order, может ограничить parallel optimization.
- `findAny` разрешает любой element и лучше выражает отсутствие ordering requirement.
- `forEach` в parallel не гарантирует encounter order.
- `forEachOrdered` гарантирует order ценой coordination.
- `unordered()` может снять ограничение, если semantics позволяет.

Нельзя использовать order как случайный side effect `HashSet` source.

---

## Primitive streams и boxing

```java
long sum = orders.stream()
        .mapToLong(Order::amountCents)
        .sum();
```

`IntStream/LongStream/DoubleStream` уменьшают boxing overhead и дают numeric operations. Но преждевременная оптимизация без профиля не нужна; сначала ясная semantics.

---

## Parallel stream: checklist до включения

Параллелизм потенциально полезен, когда:

- данных достаточно много;
- работа CPU-bound и independent;
- source хорошо split-ится;
- operations associative/non-interfering;
- нет blocking I/O;
- ordering не мешает;
- shared common pool приемлем;
- benchmark показывает выигрыш в реалистичной среде.

Опасно:

- web request latency в shared common pool;
- blocking HTTP/DB calls;
- small collections;
- stateful operations;
- skewed partitions;
- nested parallelism;
- side effects;
- container с ограниченным CPU quota;
- workload, который конкурирует с CompletableFuture/common pool.

`parallelStream()` — не замена structured concurrency, virtual threads, reactive backpressure или explicit executor design.

---

## Spliterator

Spliterator отвечает за traversal и splitting. Characteristics (`ORDERED`, `DISTINCT`, `SORTED`, `SIZED`, `SUBSIZED`, `IMMUTABLE`, `CONCURRENT`, `NONNULL`) помогают stream runtime выбирать стратегии.

Плохо split-ящийся source не масштабируется. `ArrayList` обычно split-ится лучше linked structure. Сам Spliterator не предназначен для concurrent use несколькими threads без coordination.

---

## Resource-backed streams

`Files.lines`, `Files.walk` и другие streams, связанные с I/O, нужно закрывать:

```java
try (Stream<String> lines = Files.lines(path, StandardCharsets.UTF_8)) {
    long errors = lines.filter(line -> line.contains("ERROR")).count();
}
```

Возвращать такой lazy stream наружу без ownership contract опасно: file descriptor leak и unclear lifecycle.

---

## Senior answer — 30–60 секунд

> Stream — одноразовый lazy pipeline над source. Intermediate operations описывают transformation, terminal запускает traversal. Я слежу за encounter order, stateless/non-interfering lambdas, stateful operations и memory materialization. Для mutable aggregation использую collectors и понимаю supplier/accumulator/combiner/finisher. `toMap` требует explicit duplicate policy, `toList` имеет разные mutability guarantees. Parallel stream включаю только для большого CPU-bound, хорошо split-ящегося workload после benchmark; shared common pool, blocking I/O и side effects делают его рискованным.

---

## Production cases

### Parallel DB calls

`parallelStream` запустил JDBC calls в common pool. Под нагрузкой pool блокировался, запросы конкурировали с другими common-pool tasks. Решение — explicit concurrency model, bounded resources и timeout/cancellation.

### OOM через groupingBy

Сервис сгруппировал неограниченный event stream в Map<List>. Pipeline выглядел компактно, но materialized весь dataset. Решение — aggregation in DB/stream processor, windowing, bounded batching или downstream reduction без хранения всех elements.

### Duplicate key hidden

Merge function `(a,b) -> a` скрывала duplicated business identifier. Решение — fail fast, metric/data quality alert или документированная conflict policy.

---

## Практика

- [ ] Нарисовать execution lazy pipeline.
- [ ] Воспроизвести side-effect race в parallel stream.
- [ ] Написать custom collector и проверить associativity.
- [ ] Показать duplicate behavior `toMap`.
- [ ] Сравнить `toList`, `Collectors.toList`, `toCollection`.
- [ ] Закрыть `Files.lines` через try-with-resources.
- [ ] Benchmark sequential vs parallel на CPU-bound и blocking workload.
- [ ] Исследовать characteristics spliterator разных collections.

---

## Interview questions

1. Чем Stream отличается от Collection?
2. Когда реально начинается execution pipeline?
3. Чем stateless и stateful operations отличаются?
4. Какие terminal operations short-circuit?
5. Почему side effects опасны даже в sequential stream?
6. Почему `peek` не место для business logic?
7. Когда `flatMap` нужен вместо `map`?
8. Для чего `mapMulti`?
9. Какие требования у reduce identity/accumulator/combiner?
10. Почему mutable reduction лучше делать collect?
11. Из чего состоит Collector?
12. Что означает `IDENTITY_FINISH`?
13. Когда collector может быть `CONCURRENT`?
14. Чем `toList()` отличается от `Collectors.toList()`?
15. Что делает `toMap` при duplicate key?
16. Чем `findFirst` отличается от `findAny` в parallel pipeline?
17. Когда `forEachOrdered` нужен и сколько стоит?
18. Почему parallel stream с blocking I/O плох?
19. Как common pool влияет на application isolation?
20. Какие Spliterator characteristics важны для parallelism?
21. Почему sorted/distinct могут materialize state?
22. Как stream может открыть file descriptor?
23. Почему floating-point reduce может различаться sequential/parallel?
24. Когда primitive streams полезны?
25. Как доказать, что functional pipeline хуже обычного loop?

---

## Официальные источники

- [Stream — Java SE 25 API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Stream.html)
- [Collectors — Java SE 25 API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Collectors.html)
- [Collector — Java SE 25 API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Collector.html)
- [Spliterator — Java SE 25 API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Spliterator.html)
- [java.util.stream package](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/package-summary.html)

## Критерии закрытия темы

- [ ] Рисую lazy pipeline и stateful barriers.
- [ ] Объясняю collector contract.
- [ ] Не использую parallelStream как магическую оптимизацию.
- [ ] Вижу memory/IO lifecycle risks.
- [ ] Отвечаю минимум на 20 из 25 вопросов с score ≥ 4.
