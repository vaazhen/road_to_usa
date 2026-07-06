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
  - "[[03_Java_Core/Immutability Defensive Copy String|Immutability Defensive Copy String]]"
  - "[[03_Java_Core/BigDecimal Money Precision|BigDecimal Money Precision]]"
  - "[[06_Spring_Enterprise/Spring Testing Strategy|Spring Testing Strategy]]"
---

# Date Time API, Time Zones и Clock

## TL;DR

`java.time` спрашивают не как список классов, а как проверку зрелости: умеешь ли ты не сломать billing, SLA, expiry, audit log, scheduler и distributed system из-за времени.

Senior-ответ должен различать:

- **machine time**: `Instant`;
- **human calendar date/time**: `LocalDate`, `LocalDateTime`;
- **offset**: `OffsetDateTime`;
- **time zone rules**: `ZonedDateTime` + `ZoneId`;
- **duration elapsed time**: `Duration`;
- **calendar amount**: `Period`;
- **testable current time**: `Clock`.

Главный принцип: не храни «локальное время без зоны» там, где нужен абсолютный момент.

---

## Mental model

```text
Instant = точка на временной шкале UTC-like
LocalDateTime = дата+время без зоны, неоднозначна
ZoneId = региональные правила: Europe/Amsterdam, America/New_York
ZoneOffset = конкретное смещение: +01:00, +02:00
ZonedDateTime = LocalDateTime + ZoneId + разрешение DST ambiguity
OffsetDateTime = LocalDateTime + fixed offset, но без future zone rules
Clock = источник now(), который можно заменить в тестах
```

Если кандидат говорит «просто используй `LocalDateTime`», почти всегда это красный флаг. `LocalDateTime` не отвечает на вопрос «какой это момент времени в мире?».

---

## Когда какой тип выбирать

| Задача | Тип | Почему |
|---|---|---|
| audit timestamp, event time, createdAt | `Instant` | абсолютный момент, удобно сравнивать и хранить |
| дата рождения, дата документа, календарный день | `LocalDate` | нет времени суток и зоны |
| пользователь выбрал «2026-07-05 09:00 в Амстердаме» | `ZonedDateTime` или `LocalDateTime + ZoneId` | нужна zone rules |
| API contract требует ISO offset | `OffsetDateTime` | фиксирует смещение на момент события |
| срок «через 30 минут» | `Duration` | elapsed time |
| срок «через 1 месяц» | `Period` | календарная арифметика |
| тестируемый сервис с `now()` | `Clock` | deterministic tests |

---

## `Instant` vs `LocalDateTime`

`Instant` — это абсолютный момент. Он подходит для хранения событий, ordering и TTL.

```java
Instant expiresAt = clock.instant().plus(Duration.ofMinutes(15));
```

`LocalDateTime` — это человеческое представление без зоны. Одно и то же значение может означать разные absolute instants в разных регионах.

```java
LocalDateTime local = LocalDateTime.of(2026, 10, 25, 2, 30);
```

В ночь перехода на зимнее время такой local time может быть неоднозначным. В ночь перехода на летнее время некоторые local times могут вообще не существовать.

**Правило:** `LocalDateTime` безопасен для UI/input, но на persistence/domain boundary должен быть явно привязан к `ZoneId` или преобразован в `Instant`.

---

## `ZoneId` vs `ZoneOffset`

`ZoneOffset` — только конкретное смещение, например `+02:00`.

`ZoneId` — набор исторических и будущих правил, например `Europe/Amsterdam`.

Для scheduling «каждый день в 09:00 по локальному времени пользователя» нужен `ZoneId`, а не `+02:00`, потому что offset меняется из-за DST и законодательных изменений.

```java
ZoneId zone = ZoneId.of("Europe/Amsterdam");
ZonedDateTime nextRun = LocalDate.now(zone)
        .plusDays(1)
        .atTime(9, 0)
        .atZone(zone);
```

---

## `Duration` vs `Period`

```java
Instant now = clock.instant();
Instant after24h = now.plus(Duration.ofHours(24));

LocalDate today = LocalDate.now(clock);
LocalDate nextMonth = today.plus(Period.ofMonths(1));
```

`Duration` — измеряет elapsed time в секундах/наносекундах.

`Period` — календарная величина: дни, месяцы, годы. Месяц не равен фиксированному количеству секунд.

Ошибка на собеседовании: «месяц = 30 дней». В биллинге, подписках и payroll это может быть production bug.

---

## Clock: как убрать flaky tests

Плохой код:

```java
class TokenService {
    boolean expired(Token token) {
        return Instant.now().isAfter(token.expiresAt());
    }
}
```

Проблемы:

- тест зависит от реального времени;
- сложно воспроизвести boundary cases;
- нельзя симулировать clock skew.

Лучше:

```java
class TokenService {
    private final Clock clock;

    TokenService(Clock clock) {
        this.clock = clock;
    }

    boolean expired(Token token) {
        return clock.instant().isAfter(token.expiresAt());
    }
}
```

Тест:

```java
Clock fixed = Clock.fixed(
        Instant.parse("2026-07-05T10:00:00Z"),
        ZoneOffset.UTC
);
```

---

## Persistence и API contracts

### Храни абсолютный момент

Для audit/event обычно храни `Instant` или database timestamp with time zone semantics. Название SQL-типа зависит от СУБД, поэтому важно знать, как конкретный driver и dialect мапят значение.

### Не теряй zone пользователя

Если бизнес-смысл привязан к локальному времени пользователя, храни не только instant, но и `ZoneId`/business timezone.

Пример: «напомнить завтра в 09:00» нельзя выразить только `Instant`, если reminder должен сохранять локальную привычку пользователя после DST.

### Wire format

Для API:

- event timestamp: ISO instant, например `2026-07-05T10:15:30Z`;
- user scheduled time: `localDateTime + zoneId`;
- date-only: `YYYY-MM-DD`;
- duration: ISO-8601 duration или явные units в contract.

---

## Time bugs, которые реально спрашивают

### DST gap

Пользователь выбирает время, которого не существует в его зоне. Нужно решать policy: сдвинуть вперёд, отклонить, показать validation error.

### DST overlap

Один local time соответствует двум instants. Нужно выбрать earlier/later offset или спросить пользователя.

### Clock skew

В distributed systems clocks на разных машинах могут расходиться. Нельзя строить critical ordering только на wall-clock timestamp без понимания guarantees.

### Expiry boundary

`isAfter` vs `!isBefore` меняет включительность границы.

```java
boolean expired = !clock.instant().isBefore(expiresAt);
```

Такое условие означает: expired at exact `expiresAt`.

---

## Senior answer — 30–60 секунд

> Для absolute event time я выбираю `Instant`, потому что это точка на временной шкале. `LocalDateTime` не хранит zone и не определяет уникальный момент, поэтому опасен для audit, expiry и integration. Если пользователь планирует событие в локальном времени, нужен `ZoneId`, потому что offset меняется из-за DST. `Duration` использую для elapsed time, `Period` — для календарной арифметики. Любой код с `now()` делаю через `Clock`, чтобы тесты были deterministic и можно было проверять boundary cases.

---

## Production case

### Симптом

Подписки продлеваются на час раньше или позже после перехода на летнее/зимнее время.

### Диагностика

1. Найти, где используется `LocalDateTime.now()`.
2. Проверить, хранится ли `ZoneId` пользователя.
3. Проверить, что означает бизнес-правило: «через 24 часа» или «завтра в то же локальное время».
4. Воспроизвести кейс на DST boundary через fixed `Clock`.
5. Проверить API/database serialization.

### Исправление

- для TTL использовать `Instant + Duration`;
- для календарных подписок использовать `LocalDate/ZonedDateTime + Period`;
- хранить `ZoneId`, если бизнес-логика локальная;
- добавить тесты на DST gap/overlap и boundary equality.

---

## Типичные плохие ответы

- «Везде используй `LocalDateTime`» — потеря absolute instant.
- «Offset и timezone — одно и то же» — игнорируются zone rules.
- «Месяц — это 30 дней» — ломает billing.
- «В тестах можно просто sleep» — flaky tests.
- «UTC решает всё» — UTC хорош для event time, но не заменяет business timezone.
- «Timestamp order всегда отражает causal order» — неверно для distributed systems.

---

## Практика руками

- [ ] Написать `TokenService` с injected `Clock`.
- [ ] Сделать тест expiry на exact boundary.
- [ ] Смоделировать DST gap/overlap для зоны с переходом времени.
- [ ] Развести `Duration.ofDays(1)` и `Period.ofDays(1)` на `ZonedDateTime` около DST.
- [ ] Спроектировать JSON contract для scheduled notification.
- [ ] Проверить, как ORM/database сохраняет `Instant`, `OffsetDateTime`, `LocalDateTime`.

---

## Interview questions

1. Почему `LocalDateTime` не подходит для audit timestamp?
2. Чем `Instant`, `OffsetDateTime` и `ZonedDateTime` отличаются по смыслу?
3. Чем `ZoneId` отличается от `ZoneOffset`?
4. Что происходит при DST gap и DST overlap?
5. Когда использовать `Duration`, а когда `Period`?
6. Как написать тест для времени без `Thread.sleep`?
7. Почему `Instant.now()` внутри domain service ухудшает тестируемость?
8. Как хранить «каждый день в 09:00 по локальному времени пользователя»?
9. Почему UTC не решает задачу календарного расписания полностью?
10. Как определить, истёк ли token на точной boundary?
11. Какие проблемы возникают при сериализации времени между Java, JS и SQL?
12. Как clock skew влияет на distributed ordering?

---

## Hard follow-ups

1. Сервис принимает `2026-03-29T02:30 Europe/Amsterdam`. Такого local time нет. Что делает API?
2. Cron job «каждый день в 02:30» должен сработать сколько раз в день DST overlap?
3. Пользователь купил подписку «на месяц» 31 января. Какая дата следующего списания?
4. В БД лежит `timestamp without time zone`. Что именно потеряно?
5. Два сервиса пишут события с локальными clocks. Как строить надежный ordering?
6. Почему `Duration.ofDays(1)` и «завтра в то же локальное время» могут не совпасть?
7. Как мигрировать API, который раньше принимал `LocalDateTime`, не ломая клиентов?
8. Когда `OffsetDateTime` лучше `Instant` в публичном API?

---

## Официальные источники

- [java.time package — Java SE 25 API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/package-summary.html)
- [Instant — Java SE 25 API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/Instant.html)
- [ZonedDateTime — Java SE 25 API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/ZonedDateTime.html)
- [Clock — Java SE 25 API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/Clock.html)

## Критерии закрытия темы

- [ ] Могу без заметки выбрать тип времени под 5 production cases.
- [ ] Развожу `Instant`, `LocalDateTime`, `OffsetDateTime`, `ZonedDateTime`.
- [ ] Пишу код с `Clock`, а не hardcoded `now()`.
- [ ] Объясняю DST gap/overlap и policy.
- [ ] Отвечаю минимум на 10 из 12 вопросов с score ≥ 4.
