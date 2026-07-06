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
  - "[[03_Java_Core/Stream API Collectors Parallelism|Stream API Collectors Parallelism]]"
  - "[[03_Java_Core/Exceptions Deep Dive|Exceptions Deep Dive]]"
---

# Optional и null semantics

## TL;DR

`Optional<T>` — value-based container для явного представления отсутствующего результата, прежде всего как return type. Это не универсальная замена `null`, не field wrapper «на всякий случай» и не способ скрыть плохую модель. Senior должен проектировать absence semantics: missing, unknown, not loaded, forbidden, not applicable и failed — это разные состояния.

---

## Правильный use case

```java
Optional<User> findByEmail(String email);
```

Return type говорит: поиск может корректно не найти результат. Caller обязан выбрать поведение.

Плохие default uses:

```java
void update(Optional<String> name);       // ambiguous API
class Entity { Optional<String> middle; } // persistence/serialization friction
Optional<List<Order>> findOrders();       // часто двойная пустота без пользы
```

`Optional` API note прямо ориентирует его прежде всего на method return type.

---

## Absence taxonomy

| Состояние | Возможное представление |
|---|---|
| result legitimately absent | `Optional<T>` |
| collection has no elements | empty collection |
| request field omitted vs explicit null | dedicated command/patch type |
| not loaded yet | state machine / lazy wrapper |
| access forbidden | authorization result/exception |
| operation failed | exception/result type |
| not applicable | domain subtype/sealed hierarchy |
| unknown due to upstream | explicit status, not silent empty |

Если все состояния превратить в `Optional.empty`, теряется диагностика.

---

## `orElse` vs `orElseGet`

```java
User user = optional.orElse(loadFallback());
```

`loadFallback()` вычисляется eagerly, даже если value присутствует.

```java
User user = optional.orElseGet(this::loadFallback);
```

Supplier вызывается только при empty.

Это влияет не только на performance, но и на side effects: eager fallback может сделать лишний DB call, создать запись или записать metric.

---

## `orElseThrow`

```java
User user = repository.findById(id)
        .orElseThrow(() -> new UserNotFoundException(id));
```

Хорошо, если boundary действительно преобразует absence в domain exception. Не делать `optional.get()` после ручного `isPresent`, если можно выразить flow методом API.

Но chaining не должен превращаться в unreadable monad-like puzzle; обычный if может быть яснее при нескольких branches и diagnostics.

---

## `map`, `flatMap`, `filter`

```java
Optional<String> city = userOptional
        .map(User::address)
        .map(Address::city);
```

`map` автоматически превращает null result mapper в empty — это может скрыть violation, если mapper по contract не должен возвращать null.

`flatMap` нужен, если mapper уже возвращает Optional:

```java
Optional<Account> account = userOptional.flatMap(User::primaryAccount);
```

`filter` сохраняет value только при predicate true.

---

## Optional + Stream

```java
List<User> users = ids.stream()
        .map(repository::findById)
        .flatMap(Optional::stream)
        .toList();
```

Это сознательно **отбрасывает missing IDs**. Если missing — data integrity error, такой pipeline опасно молча скрывает проблему. Нужно выбрать policy: fail, collect missing IDs, metric, partial result.

---

## Почему field Optional часто плох

- JPA mapping не рассчитан на Optional field как обычную domain state model.
- Jackson/other serializers требуют настройки и могут давать неожиданный JSON.
- Optional не `Serializable` contract для arbitrary use.
- field всё равно может быть `null Optional`, если invariant не защищён.
- увеличивается nesting и шум.
- часто настоящий domain state богаче presence/absence.

Внутреннее nullable field + Optional getter иногда допустимо, но нужно оценивать framework и API conventions.

---

## Почему Optional parameter часто плох

Caller вынужден создавать wrapper, а semantics остаётся неясной:

```java
updateUser(Optional.empty());
```

Что значит empty: не менять, очистить, неизвестно? Для PATCH нужен explicit type:

```java
sealed interface FieldUpdate<T> {
    record Unchanged<T>() implements FieldUpdate<T> {}
    record Set<T>(T value) implements FieldUpdate<T> {}
    record Clear<T>() implements FieldUpdate<T> {}
}
```

Или отдельные methods/command DTO в зависимости от сложности.

---

## Optional collections

Обычно:

```java
List<Order> findOrders(UserId id); // empty list = no orders
```

`Optional<List<Order>>` оправдан только если нужно различить «сущность/контекст не существует» и «существует, но список пуст». Даже тогда часто лучше explicit result type.

---

## Performance и identity

Optional — value-based class. Не синхронизироваться на instance, не использовать identity-sensitive assumptions (`==`, identity hash, locking). Не помещать Optional повсеместно в hot object graphs без измерения, хотя JIT иногда способен устранить allocation.

Primitive optionals (`OptionalInt`, `OptionalLong`, `OptionalDouble`) избегают boxing, но их API менее composable; выбирать по profile и API clarity.

---

## Senior answer — 30–60 секунд

> Optional я использую прежде всего как return type для легитимно отсутствующего результата. Он заставляет caller выбрать policy, но не заменяет rich domain states и exceptions. Я избегаю Optional fields и parameters, особенно в JPA/Jackson boundaries, и обычно возвращаю empty collection вместо Optional collection. Знаю, что `orElse` eager, `orElseGet` lazy, `map` может превратить null в empty, а `flatMap(Optional::stream)` молча отбрасывает missing values. Absence, failure, forbidden и not-loaded нельзя смешивать в empty.

---

## Production cases

### Лишние DB calls через `orElse`

Fallback repository method вызывался всегда. Под нагрузкой удвоились queries. Исправление — `orElseGet`, затем пересмотр необходимости fallback.

### Потерянные IDs

Pipeline `flatMap(Optional::stream)` silently dropped missing records. Downstream получил неполный payout batch. Исправление — collect missing IDs и fail batch/alert по business policy.

### PATCH ambiguity

`Optional<String>` parameter использовался и для «не менять», и для «очистить». В результате API не мог выразить обе операции. Исправление — tri-state command.

---

## Практика

- [ ] Воспроизвести eager `orElse` side effect.
- [ ] Спроектировать repository API с absence.
- [ ] Переписать ambiguous Optional parameter на command type.
- [ ] Обработать list of Optional без silent loss.
- [ ] Выбрать между empty collection, Optional и result type для 10 cases.

---

## Interview questions

1. Для чего Optional предназначен по API note?
2. Почему Optional field часто плох в entity/DTO?
3. Почему Optional parameter создаёт ambiguity?
4. Чем `orElse` отличается от `orElseGet`?
5. Что произойдёт, если mapper в `Optional.map` вернёт null?
6. Когда нужен `flatMap`?
7. Какие риски у `Optional::stream`?
8. Почему `Optional<List<T>>` часто лишний?
9. Когда он всё же может быть оправдан?
10. Почему failure нельзя представлять как empty?
11. Как выразить PATCH tri-state?
12. Можно ли Optional itself быть null?
13. Почему нельзя синхронизироваться на Optional?
14. Когда primitive Optional полезен?
15. Что лучше: Optional return или domain exception?
16. Как Optional взаимодействует с JPA/Jackson?
17. Как избежать `get()`?
18. Когда обычный if яснее chain?
19. Как логировать missing result без side effects in pipeline?
20. Какие состояния кроме absent часто ошибочно сворачивают в empty?

---

## Официальные источники

- [Optional — Java SE 25 API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Optional.html)
- [OptionalInt — Java SE 25 API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/OptionalInt.html)

## Критерии закрытия темы

- [ ] Различаю absence/failure/not-loaded/forbidden.
- [ ] Объясняю eager/lazy fallback.
- [ ] Не использую Optional как универсальный field wrapper.
- [ ] Проектирую tri-state update.
- [ ] Отвечаю минимум на 16 из 20 вопросов с score ≥ 4.
