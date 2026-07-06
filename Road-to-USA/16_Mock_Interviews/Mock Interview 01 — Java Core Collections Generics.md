---
type: mock
status: active
level: middle-plus-senior
updated: 2026-07-05
duration: 60-75 minutes
---

# Mock Interview 01 — Java Core / HashMap / Collections / Generics

## Цель

Проверить не знание синтаксиса, а инженерное понимание Java Core: contracts, internals, выбор структуры, failure modes, диагностику и trade-offs. Вопросов уровня «перечисли примитивные типы» в этом mock нет.

## Регламент

- 5 минут — короткий baseline.
- 30 минут — глубокий Core Java блок.
- 15 минут — coding/debugging case.
- 10–20 минут — pressure follow-ups.
- Ответ строится по схеме: **тезис → механизм → production case → failure mode → альтернатива**.
- Interviewer не подсказывает термин, а уточняет последствия и проверку.

---

## Блок A — Object contracts и HashMap

### Основной вопрос 1

Объясни контракт `equals/hashCode` и пройди путь `HashMap.put` для нового key, collision и replacement существующего key.

Ожидаемые точки:

- identity fast path, hash и `equals`;
- bucket/index;
- collision chain/tree bin;
- size/threshold/resize;
- равные keys → одинаковый hash;
- OpenJDK internals не выдаются за API guarantee.

Follow-ups:

1. Почему одинаковый hash не означает equality?
2. Что изменится при constant `hashCode`?
3. Почему capacity — степень двойки?
4. Зачем spread high bits?
5. Какие treeification thresholds знаешь и какая нужна оговорка?

### Основной вопрос 2

Объект изменился после добавления как key, `map.get(key)` возвращает null, но `size == 1`. Объясни причину и предложи безопасную модель key.

Follow-ups:

1. Что будет, если hash стабилен, а equals меняется?
2. Как это проявится с JPA entity и Lombok `@Data`?
3. Как диагностировать в heap dump/test?
4. Можно ли «починить» существующую map без перестроения?

### Основной вопрос 3

Сравни `putIfAbsent`, `computeIfAbsent`, `compute` и `merge` на cache/counter use cases.

Follow-ups:

1. Что происходит при return `null`?
2. Что происходит при exception callback?
3. Делает ли `HashMap.computeIfAbsent` загрузку atomic?
4. Почему I/O внутри mapping function может быть плохим design?

---

## Блок B — выбор collection

### Основной вопрос 4

Для каждого case выбери collection и защити решение:

1. ordered API result с duplicates;
2. membership по 1 млн IDs;
3. queue задач в одном thread;
4. sorted time windows с `floor/ceiling`;
5. enum permissions;
6. read-mostly listeners с редкими writes;
7. immutable snapshot между threads.

Follow-ups:

- null policy;
- memory overhead;
- ordering contract;
- mutation/concurrency;
- alternative и момент, когда выбор нужно пересмотреть.

### Основной вопрос 5

Почему `ArrayList` обычно быстрее `LinkedList`, даже если есть вставки в середину?

Ожидаемые точки:

- traversal до позиции;
- cache locality;
- node allocations/object headers;
- pointer chasing;
- bulk array copy;
- real workload и benchmark.

Follow-ups:

1. Когда linked insertion действительно O(1)?
2. Почему для stack/queue лучше `ArrayDeque`?
3. Что означает amortized append?
4. Какие риски `subList`?

### Основной вопрос 6

Объясни разницу view, unmodifiable wrapper и immutable copy на примерах `subList`, `keySet`, `Collections.unmodifiableList`, `List.copyOf`, `Arrays.asList`.

---

## Блок C — sorted collections и Comparator

### Основной вопрос 7

`TreeSet<Person>` с comparator only by name потерял второго пользователя с другим ID. Почему?

Follow-ups:

1. Что значит comparator consistent with equals?
2. Какие свойства comparator должны соблюдаться?
3. Почему subtraction comparator опасен?
4. Как добавить tie-breaker?
5. Что произойдёт при mutation ordering field?

### Основной вопрос 8

Почему `new BigDecimal("1.0")` и `new BigDecimal("1.00")` ведут себя по-разному в `HashSet` и `TreeSet`?

Follow-ups:

- equality policy для Money;
- hash contract при custom equals;
- canonical scale;
- DB/JSON boundary.

---

## Блок D — Generics

### Основной вопрос 9

Объясни type erasure, invariance и PECS на сигнатуре API копирования элементов между collections.

Follow-ups:

1. До чего стирается `T` и `T extends Number`?
2. Что можно читать/писать в `? extends` и `? super`?
3. Почему generic arrays запрещены?
4. Что такое heap pollution?
5. Зачем bridge methods?
6. Как framework сохраняет parameterized type через type token?

---

## Блок E — Streams / Optional / Exceptions

### Основной вопрос 10

В коде используется `parallelStream().forEach(result::add)`, иногда элементы теряются. Объясни и перепиши.

Follow-ups:

1. Почему synchronized list не обязательно правильный fix?
2. Когда parallel stream вообще оправдан?
3. Как common pool влияет на другие tasks?
4. Что делает source хорошо или плохо splittable?
5. Почему blocking I/O в parallel stream опасен?

### Основной вопрос 11

Сравни `Stream.toList`, `Collectors.toList`, `toCollection`, объясни duplicate semantics `toMap` и anatomy custom collector.

### Основной вопрос 12

Почему `optional.orElse(loadFallback())` может создать production incident? Где Optional полезен, а где field/parameter создаёт плохую модель?

### Основной вопрос 13

Объясни exception translation, cause, suppressed exception, interrupt handling и logging boundary.

---

## Coding drill — 15 минут

Дан код:

```java
record CustomerKey(String email, List<String> tags) {}

final class CustomerCache {
    private final Map<CustomerKey, Optional<Customer>> cache = new HashMap<>();

    Customer get(CustomerKey key) {
        return cache.computeIfAbsent(key, this::load)
                .orElseThrow();
    }

    private Optional<Customer> load(CustomerKey key) {
        return Optional.ofNullable(loadFromDb(key));
    }
}
```

Найди минимум восемь design/production risks и предложи новую модель.

Ожидаемые направления:

- mutable List внутри record key;
- email normalization policy;
- non-thread-safe map;
- unbounded cache/memory leak;
- caching empty result и negative-cache TTL;
- `computeIfAbsent` callback/I/O;
- exceptions/retry classification;
- cache stampede;
- no expiration/eviction/metrics;
- Optional storage vs explicit cache entry;
- DB result consistency;
- observability and PII.

Кандидат не обязан написать полноценный cache framework. Нужно обозначить invariants и выбрать подходящий production component/design.

---

## Pressure round

Interviewer выбирает 8 вопросов из:

- [[21_Question_Bank/Java Core - hard follow-ups|Java Core — hard follow-ups]].

Рекомендуемый набор: 1, 6, 12, 19, 27, 37, 45, 61.

---

## Оценка

| Область | 0–2 | 3 | 4 | 5 |
|---|---|---|---|---|
| Object/HashMap | термины без механизма | понимает contract | проходит internals и bug | связывает с JPA/cache/security |
| Collections | выбирает по привычке | знает Big-O | учитывает locality/views/order | защищает workload и migration point |
| Comparator | путает equals/order | знает sorted tree | видит inconsistent comparator | тестирует properties и domain semantics |
| Generics | пересказывает PECS | решает базовую сигнатуру | type erasure/heap pollution | проектирует clean generic API |
| Streams | знает methods | видит side effects | collector/parallel contracts | оценивает memory/pool/backpressure |
| Failure design | ловит всё | basic wrapping | cause/interrupt/logging | retryability/idempotency/observability |

**Проходной Senior-level результат:** ни одна P0-область ниже 3, средний score ≥ 4, coding drill выявляет минимум 7 рисков.

---

## Связанные заметки

- [[03_Java_Core/HashMap Deep Dive|HashMap Deep Dive]]
- [[03_Java_Core/Collections Framework Deep Dive|Collections Framework Deep Dive]]
- [[03_Java_Core/ArrayList LinkedList ArrayDeque|ArrayList / LinkedList / ArrayDeque]]
- [[03_Java_Core/Sets TreeMap Comparator|Sets / TreeMap / Comparator]]
- [[03_Java_Core/Generics Deep Dive|Generics Deep Dive]]
- [[03_Java_Core/Stream API Collectors Parallelism|Stream API / Collectors / parallelism]]
- [[03_Java_Core/Optional Null Semantics|Optional / null semantics]]
- [[03_Java_Core/Exceptions Deep Dive|Exceptions Deep Dive]]
- [[03_Java_Core/Immutability Defensive Copy String|Immutability / String]]
- [[03_Java_Core/BigDecimal Money Precision|BigDecimal / Money]]
