---
type: skill
area: Java Core
level: senior
status: active
priority: P1
updated: 2026-07-05
last_verified: 2026-07-05
versions: Java 21–25
related:
  - "[[03_Java_Core/Sets TreeMap Comparator|Sets TreeMap Comparator]]"
  - "[[03_Java_Core/Collections Framework Deep Dive|Collections Framework Deep Dive]]"
  - "[[03_Java_Core/Records Sealed Pattern Matching|Records Sealed Pattern Matching]]"
---

# Enum, EnumSet и EnumMap

## TL;DR

`enum` на Senior-собеседовании — это не «список констант». Обычно проверяют API stability, persistence, serialization, state machines, strategy pattern и выбор специализированных collections.

Нужно уметь объяснить:

- почему `ordinal()` почти нельзя использовать в бизнес-логике;
- когда `name()` стабилен, а когда нужен внешний code;
- почему `EnumSet` эффективнее `HashSet<Enum>`;
- когда `EnumMap` лучше `HashMap<Enum, V>`;
- как evolution enum ломает database/API/client contracts;
- где enum подходит для strategy/state, а где лучше sealed hierarchy или table-driven config.

---

## Mental model

```text
enum constant = singleton instance конкретного enum type
identity stable внутри JVM
name = Java declaration name
ordinal = позиция в declaration, implementation-oriented
EnumSet = bit vector для одного enum type
EnumMap = array-like storage indexed by enum ordinal internally
```

В application code почти всегда опирайся на semantic code, а не на declaration position.

---

## `ordinal()` — ловушка

Плохой persistence:

```java
// DANGEROUS: если порядок enum изменится, meaning в БД сломается
int dbValue = status.ordinal();
```

Если добавить enum constant в середину, старые значения начинают означать другое состояние.

Лучше:

```java
enum OrderStatus {
    NEW("new"),
    PAID("paid"),
    SHIPPED("shipped"),
    CANCELLED("cancelled");

    private final String code;

    OrderStatus(String code) {
        this.code = code;
    }

    public String code() {
        return code;
    }
}
```

`ordinal()` нужен в специализированных структурах уровня JDK и редких низкоуровневых оптимизациях. Для API/DB/domain contracts — почти никогда.

---

## `name()` vs external code

`name()` привязан к Java identifier. Переименование enum constant становится breaking change для JSON, database, Kafka events и внешних клиентов.

Если enum является частью публичного контракта, лучше иметь отдельный stable code:

```java
enum PaymentMethod {
    BANK_CARD("card"),
    SBP("sbp"),
    CASH("cash");

    private final String wireCode;

    PaymentMethod(String wireCode) {
        this.wireCode = wireCode;
    }
}
```

---

## EnumSet

`EnumSet` — специализированный `Set` для enum. Он хранит элементы компактно, обычно как bit vector, и требует один enum type.

```java
enum Permission { READ, WRITE, DELETE }

EnumSet<Permission> editor = EnumSet.of(Permission.READ, Permission.WRITE);

if (editor.contains(Permission.DELETE)) {
    // ...
}
```

Когда выбирать:

- feature flags внутри одного enum type;
- permissions/roles small fixed universe;
- state masks;
- быстрые set operations: union/intersection/complement.

Ловушки:

- нельзя смешивать разные enum types;
- null elements не допускаются;
- public API всё равно лучше принимать `Set<Permission>`, если не хочешь раскрывать implementation.

---

## EnumMap

`EnumMap<K extends Enum<K>, V>` — специализированная map под enum keys.

```java
EnumMap<OrderStatus, Integer> counters = new EnumMap<>(OrderStatus.class);
counters.put(OrderStatus.NEW, 10);
```

Когда выбирать:

- counters по статусам;
- strategy lookup по enum;
- transition table;
- matrix-like domain logic с маленьким фиксированным key space.

По сравнению с `HashMap<Enum, V>`:

- нет hash buckets;
- memory layout компактнее;
- predictable key universe;
- keys идут в natural enum order.

Но это не делает плохую модель хорошей: если статусы приходят из БД и меняются без релиза, enum может быть неправильным выбором.

---

## Strategy через enum

```java
enum DiscountPolicy {
    NONE {
        int apply(int price) { return price; }
    },
    TEN_PERCENT {
        int apply(int price) { return price * 90 / 100; }
    };

    abstract int apply(int price);
}
```

Работает для маленького stable set правил. Минусы:

- business logic оказывается в enum;
- сложно dependency injection;
- изменение требует релиза;
- плохо для правил, которые должны настраиваться из админки.

Альтернативы: `EnumMap<PolicyType, DiscountStrategy>`, Spring beans keyed by enum/code, sealed hierarchy, database-configured rules.

---

## Enum evolution и compatibility

Изменение enum может сломать:

- JSON deserialization;
- database rows;
- Kafka consumers;
- switch expressions;
- client SDKs;
- analytics dashboards.

Checklist перед изменением:

1. Это internal enum или external contract?
2. Сохраняется ли значение в БД?
3. Есть ли unknown/fallback policy?
4. Нужно ли поддерживать старый code?
5. Что делают старые consumers при новом value?
6. Есть ли migration/backfill?

---

## Switch expression и exhaustive handling

Enum хорошо сочетается со switch expression:

```java
String label = switch (status) {
    case NEW -> "created";
    case PAID -> "paid";
    case SHIPPED -> "done";
    case CANCELLED -> "cancelled";
};
```

Плюс: компилятор помогает найти непокрытые cases.

Минус: если поставить `default`, можно скрыть появление нового состояния. В domain-critical switch часто лучше не использовать `default`, чтобы compiler заставил обработать новый enum constant.

---

## Senior answer — 30–60 секунд

> Enum — это фиксированный набор singleton constants одного типа. В бизнес-контрактах я не использую `ordinal`, потому что порядок declaration не является стабильным API. Для persistence/wire format лучше отдельный stable code. Для sets/maps по enum выбираю `EnumSet` и `EnumMap`, потому что они специализированы под один enum type и обычно компактнее/быстрее hash-based коллекций. При evolution enum нужно думать о БД, JSON, Kafka, switch exhaustive handling и fallback для неизвестных значений.

---

## Production case

### Симптом

После добавления нового статуса заказа старые мобильные клиенты начали падать на deserialization, а часть analytics стала показывать неверные статусы.

### Диагностика

1. Проверить, сериализуется ли `name()` наружу.
2. Проверить, есть ли unknown/fallback status у клиентов.
3. Найти switch/default handling в backend и consumers.
4. Проверить database representation: ordinal/string/code.
5. Проверить event schema compatibility.

### Исправление

- ввести stable external code;
- добавить fallback/UNKNOWN там, где contract допускает future values;
- не использовать ordinal для persistence;
- добавить consumer-driven contract tests;
- разнести internal enum и public wire enum, если lifecycle разный.

---

## Типичные плохие ответы

- «Enum — это просто набор строк» — теряется type-safety и singleton semantics.
- «Можно хранить ordinal, так компактнее» — breaking data contract.
- «`name()` всегда норм для JSON» — переименование станет breaking change.
- «EnumSet — это просто HashSet» — не понимается specialized representation.
- «Default в switch всегда хорошо» — может скрыть новый business state.
- «Enum подходит для любых справочников» — не подходит для runtime-configured справочников.

---

## Практика руками

- [ ] Сломать ordinal persistence добавлением constant в середину.
- [ ] Переписать HashSet enum flags на EnumSet.
- [ ] Переписать HashMap enum counters на EnumMap.
- [ ] Сделать stable `code` + reverse lookup with validation.
- [ ] Написать switch expression без default и проверить compiler после добавления constant.
- [ ] Спроектировать migration для публичного enum в JSON/Kafka.

---

## Interview questions

1. Почему `ordinal()` нельзя использовать для persistence/API?
2. Когда `name()` достаточно, а когда нужен отдельный external code?
3. Как реализован `EnumSet` концептуально и почему он эффективен?
4. Почему `EnumMap` лучше `HashMap<Enum, V>` для fixed enum key space?
5. Что произойдёт при добавлении enum constant в середину declaration?
6. Как сделать backward-compatible enum evolution в public API?
7. Когда enum strategy pattern уместен, а когда вреден?
8. Почему `default` в switch по enum может скрыть production bug?
9. Как моделировать unknown value от внешней системы?
10. Чем enum отличается от sealed hierarchy для domain states?
11. Почему enum плох для справочника, который меняется без релиза?
12. Как тестировать transition table на EnumMap?

---

## Hard follow-ups

1. Kafka producer отправил новый enum value, старый consumer его не знает. Что должно произойти?
2. В БД статусы сохранены ordinal-ом. Нужно добавить статус между `PAID` и `SHIPPED`. Как мигрировать?
3. Public enum constant надо переименовать. Как сделать без breaking change?
4. Enum strategy требует Spring dependency. Какие варианты дизайна?
5. `EnumSet.allOf` начал давать доступ к новой permission. Где была ошибка authorization model?
6. `switch default -> ignore` проглотил новый financial status. Какой coding standard выбрать?
7. Нужно хранить localized label. Почему enum не должен быть единственным источником перевода?
8. Когда вместо enum лучше database table + validation cache?

---

## Официальные источники

- [Enum — Java SE 25 API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Enum.html)
- [EnumSet — Java SE 25 API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/EnumSet.html)
- [EnumMap — Java SE 25 API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/EnumMap.html)

## Критерии закрытия темы

- [ ] Объясняю, почему `ordinal` не является business contract.
- [ ] Умею выбрать `EnumSet`/`EnumMap` вместо hash-based collection.
- [ ] Проектирую stable external code и reverse lookup.
- [ ] Вижу compatibility risks для API/DB/events.
- [ ] Отвечаю минимум на 10 из 12 вопросов с score ≥ 4.
