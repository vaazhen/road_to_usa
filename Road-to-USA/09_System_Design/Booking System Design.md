---
type: skill
area: System Design
level: senior
status: weak
current_score: 1
target_score: 4
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - system-design
related:
---

---

# Booking System Design

## TL;DR

Booking system — это не CRUD для `booking`, а система управления дефицитным ресурсом: место, номер, слот, билет, столик, врач, автомобиль. Главная проблема — не показать availability, а атомарно превратить намерение пользователя в подтверждённую бронь без oversell, дублей, потерянных оплат и рассинхрона между БД, платежами и событиями.

Senior-ответ строится вокруг invariant-а: один и тот же ресурс в один и тот же интервал нельзя продать больше разрешённой capacity. Всё остальное — cache, search, Kafka, payment, Saga, retries — вторично и должно не ломать этот invariant.

> [!success] Главная мысль

> Source of truth для бронирования почти всегда должен быть в транзакционной БД или в специализированном strongly consistent компоненте. Redis/cache/search могут помогать читать availability, но не должны быть единственным местом финального решения.

---

## Mental model

Представь гардероб в театре с ограниченным числом крючков.

На табло у входа написано: «свободно 12 мест». Это availability cache. Табло может чуть запаздывать, потому что люди одновременно заходят, уходят, спрашивают, передумывают.

Когда человек отдаёт пальто, гардеробщик не просто смотрит на табло. Он берёт конкретный жетон, кладёт пальто на конкретный крючок и записывает номер в журнал. Это transactional booking write.

Если два человека одновременно хотят один последний крючок, табло может обоим показать «свободно 1». Но журнал и жетон должны позволить обслужить только одного. Второму нужно честно сказать: «место уже занято, выберите другое».

Где метафора ломается как реальная система:

- табло может быть stale, но журнал не должен врать;

- жетон может быть временно зарезервирован, но не оплачен — нужен hold с TTL;

- человек может дважды нажать «забронировать» — нужен idempotency key;

- касса может принять оплату, а журнал не обновиться — нужна Saga/Outbox/reconciliation;

- если гардеробщиков много, они должны брать lock на один и тот же журнал/крючок, иначе будет double booking;

- если мы продаём не конкретный крючок, а capacity на категорию, invariant другой: `confirmed + held <= capacity`.

---

## Как это работает внутри

Booking system обычно делится на два разных контура:

| Контур              | Что делает                          | Требования                                                        | Типичные технологии                                                  |
| ------------------- | ----------------------------------- | ----------------------------------------------------------------- | -------------------------------------------------------------------- |
| Discovery/Search    | Быстро показывает варианты          | Low latency, high read throughput, eventual consistency допустима | Elasticsearch/OpenSearch, Redis, read model, CDN                     |
| Reservation/Booking | Создаёт hold/booking/payment state  | Strong consistency, idempotency, auditability                     | PostgreSQL/Oracle/MySQL, transactions, row locks, unique constraints |
| Payment             | Авторизация/списание/возврат        | Idempotency, reconciliation, external failure handling            | Payment provider, Saga, webhook handling                             |
| Notification        | Email/SMS/push                      | At-least-once, retry, dedup                                       | Kafka/RabbitMQ, outbox, workers                                      |
| Operations          | Отмена, возврат, изменение, no-show | Audit, policy rules, compensation                                 | Backoffice, workflows, scheduled jobs                                |

Ключевое проектное решение: что именно мы бронируем.

| Модель            | Пример                         | Invariant                                                              | Как обычно защищают                                                |
| ----------------- | ------------------------------ | ---------------------------------------------------------------------- | ------------------------------------------------------------------ |
| Specific resource | Место 12A, переговорка Room-1  | Один ресурс не пересекается по времени с другим confirmed/held booking | Unique/exclusion constraint, row lock, serializable retry          |
| Capacity bucket   | 20 стандартных номеров на дату | `held + confirmed <= capacity`                                         | Atomic decrement, row lock на inventory bucket, optimistic version |
| Time slot         | Врач 10:00-10:30               | Один provider не имеет пересекающихся confirmed slots                  | Range/exclusion constraint или slot table                          |
| Event tickets     | 5000 билетов категории A       | Не продать больше quota                                                | Atomic inventory counter, partitioning by event/category           |
| Rental interval   | Авто с 10 по 15 июля           | Interval overlap запрещён                                              | Range types/exclusion constraint в PostgreSQL или explicit locking |

> [!warning] Senior nuance

> Availability endpoint не обязан быть идеально точным. Booking command обязан быть точным. На интервью это нужно сказать явно, иначе дизайн часто превращается в бесконечную борьбу за идеально свежий cache.

Общая flow-схема:

```mermaid

flowchart TD

  U[User searches availability] --> RQ[Search API]

  RQ --> RM[Read model or cache]

  RM --> U

  U --> C[Create hold command]

  C --> I[Idempotency check]

  I --> TX[DB transaction]

  TX --> V[Validate inventory invariant]

  V --> H[Create hold with expires_at]

  H --> O[Write outbox event]

  O --> P[Payment authorization]

  P --> OK[Confirm booking]

  P --> FAIL[Release hold]

  OK --> E[Publish BookingConfirmed]

  FAIL --> E2[Publish BookingFailed]

```

### 1. Search показывает candidates, не гарантирует финальную бронь

Search API отвечает на вопрос: «что, вероятно, доступно». Он может использовать precomputed availability, Redis counters, search index, materialized view. Это read-optimized слой.

Проблема: между search и booking проходит время. За это время другой пользователь может забрать последний ресурс. Поэтому search response должен быть UX-подсказкой, а не юридическим обещанием.

### 2. Hold отделяет намерение от финального подтверждения

В большинстве booking-систем полезно иметь промежуточное состояние `HELD`:

| Состояние   | Смысл                                        | Кто переводит дальше                  |
| ----------- | -------------------------------------------- | ------------------------------------- |
| `HELD`      | Ресурс временно удержан за пользователем     | Payment success, TTL job, user cancel |
| `CONFIRMED` | Бронь подтверждена и входит в sold inventory | Payment authorization/capture success |
| `EXPIRED`   | Hold истёк                                   | Scheduler/DB job                      |
| `CANCELLED` | Пользователь/оператор отменил                | API/backoffice                        |
| `FAILED`    | Бронь не создана из-за ошибки/недоступности  | Booking service                       |

Hold решает две задачи: даёт пользователю время оплатить и снижает oversell. Но hold сам становится частью inventory: если `held` не учитывать, можно продать больше capacity.

### 3. Финальное решение делается внутри transaction boundary

Пример для capacity bucket:

```sql

BEGIN;



SELECT available, version

FROM room_inventory

WHERE hotel_id = :hotelId

  AND room_type = :roomType

  AND stay_date >= :checkIn

  AND stay_date < :checkOut

FOR UPDATE;



-- Проверяем, что на каждую дату available > 0



UPDATE room_inventory

SET available = available - 1,

    version = version + 1

WHERE hotel_id = :hotelId

  AND room_type = :roomType

  AND stay_date >= :checkIn

  AND stay_date < :checkOut;



INSERT INTO booking_hold(id, user_id, hotel_id, room_type, check_in, check_out, status, expires_at)

VALUES (:holdId, :userId, :hotelId, :roomType, :checkIn, :checkOut, 'HELD', now() + interval '10 minutes');



COMMIT;

```

Это pessimistic approach: мы блокируем inventory rows на даты. Он проще для объяснения и надёжнее для hot inventory, но может создавать lock contention.

Optimistic вариант:

```sql

UPDATE room_inventory

SET available = available - 1,

    version = version + 1

WHERE hotel_id = :hotelId

  AND room_type = :roomType

  AND stay_date = :date

  AND available > 0

  AND version = :expectedVersion;

```

Если `updated rows = 0`, значит кто-то опередил нас. Нужно перечитать availability и вернуть conflict/retryable response.

### 4. Idempotency защищает от двойного клика и retry

Booking command должен принимать `Idempotency-Key`.

| Сценарий                             | Без idempotency                  | С idempotency                          |
| ------------------------------------ | -------------------------------- | -------------------------------------- |
| Пользователь дважды нажал Book       | Две брони или две попытки оплаты | Возвращается результат первой операции |
| Client timeout после успешной записи | Клиент повторяет и создаёт дубль | Повтор получает existing response      |
| Gateway retry                        | Повторный side effect            | Same key, same result                  |
| Разные payload с одним ключом        | Непредсказуемое поведение        | 409 Conflict или сохранённая ошибка    |

Минимальная таблица:

```sql

CREATE TABLE idempotency_key (

    key text PRIMARY KEY,

    request_hash text NOT NULL,

    status text NOT NULL,

    response_body jsonb,

    locked_until timestamptz,

    created_at timestamptz NOT NULL DEFAULT now()

);

```

> [!danger] Антипаттерн

> Хранить только `completed`/`not found` недостаточно. Нужен статус `IN_PROGRESS`, иначе два параллельных запроса с одним ключом могут оба увидеть «записи нет» и начать создавать бронь.

### 5. Payment не должен быть внутри долгой DB-транзакции

Не держи DB lock, пока ждёшь payment provider. Payment может отвечать секунды, timeout-иться, вернуть pending, прислать webhook позже. Долгая транзакция создаст lock contention и риск массовой деградации.

Обычно flow такой:

1. DB transaction: создать hold и outbox event.

2. Вне DB transaction: вызвать payment authorization с provider idempotency key.

3. DB transaction: перевести hold в `CONFIRMED` или `FAILED`.

4. Outbox: опубликовать событие.

5. Reconciliation: сверить provider state и local state.

### 6. Events публикуются через Outbox

Нельзя делать так:

```java

bookingRepository.save(booking);

kafkaTemplate.send("booking-confirmed", event);

```

Если процесс упадёт между БД и Kafka, состояние уже изменено, а событие потеряно. Если наоборот, событие ушло, а транзакция откатилась — downstream увидит несуществующую бронь.

Правильно: booking и outbox row пишутся в одной DB transaction. Отдельный relay публикует event и помечает outbox row как sent. См. [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]].

### 7. Availability read model обновляется асинхронно

Read model может отставать. Это нормально, если booking command всегда перепроверяет source of truth.

```mermaid

sequenceDiagram

  participant User

  participant Search as Search API

  participant ReadModel as Availability Read Model

  participant Booking as Booking API

  participant DB as Booking DB

  participant Kafka

  User->>Search: GET /availability

  Search->>ReadModel: read candidates

  ReadModel-->>Search: maybe available

  Search-->>User: options

  User->>Booking: POST /bookings/holds

  Booking->>DB: transaction + lock/check invariant

  DB-->>Booking: hold created or conflict

  Booking->>DB: write outbox event

  Booking-->>User: 201 hold or 409 no availability

  DB-->>Kafka: outbox relay publishes event

  Kafka-->>ReadModel: update availability projection

```

### 8. Time intervals и timezone — часть domain model

Для booking даты и время — не техническая мелочь.

| Проблема              | Что ломает                         | Правильный подход                               |
| --------------------- | ---------------------------------- | ----------------------------------------------- |
| Timezone пользователя | Показывает неправильную дату/слот  | Хранить instants + business timezone ресурса    |
| DST переходы          | Слот может стать 23/25 часов       | Моделировать local date/time в timezone объекта |
| Inclusive end         | Пересечения на границе интервала   | Использовать `[start, end)`                     |
| Отельные ночи         | `check_out` не входит в проживание | Inventory dates: `check_in <= date < check_out` |
| Calendar changes      | Правила меняются                   | Audit и явные policies на момент booking        |

---

## Senior answer (30-60 секунд на собесе)

Booking system — это система продажи ограниченного ресурса, где главный invariant: нельзя подтвердить больше бронирований, чем доступная capacity на конкретный ресурс и интервал.

В production я разделяю read path и write path. Search/availability может быть eventually consistent и идти через cache/read model, но create booking всегда идёт через source-of-truth БД с transaction, constraints/locks/optimistic versioning и обязательной перепроверкой availability.

Обычно я ввожу hold с TTL, idempotency key для команд, payment authorization вне долгой DB-транзакции, outbox для событий и reconciliation для внешних провайдеров. Ломается это на race conditions, двойных retries, stale cache, timezone/DST, long DB locks, payment/webhook рассинхроне и неидемпотентных consumers.

Trade-off: строгая консистентность на write path дороже и даёт contention, но она защищает деньги и inventory. Не нужно пытаться сделать весь search strongly consistent; это дорого и часто не нужно. Но нельзя принимать финальное решение о продаже из Redis или Elasticsearch без проверки в source of truth.

---

## Production case

Симптом: во время распродажи билетов система начала продавать 1007 билетов на секцию с capacity 1000. Ошибка появлялась только под нагрузкой, в ручных тестах всё было нормально.

Текущий flow:

1. `GET /availability` читал Redis counter.

2. `POST /bookings` проверял `redis.get("section:A") > 0`.

3. Сервис создавал booking в PostgreSQL.

4. Потом decrement-ил Redis.

5. Payment запускался синхронно.

Гипотезы:

| Гипотеза         | Как проверяли                             | Результат                                |
| ---------------- | ----------------------------------------- | ---------------------------------------- |
| Redis lag        | Сравнили Redis counter и PostgreSQL count | Redis часто был устаревшим               |
| Дубли от клиента | Проверили request ids и gateway retries   | Были повторы без idempotency             |
| DB isolation bug | Воспроизвели parallel insert тестом       | DB не имела constraint/inventory lock    |
| Payment race     | Сравнили payment webhook и booking status | Webhook приходил повторно и менял статус |

Root cause: source of truth отсутствовал. Redis использовался как финальная проверка capacity, а запись в PostgreSQL не защищала invariant. При параллельных запросах несколько инстансов одновременно видели `available > 0` и создавали booking.

Фикс:

1. Добавили таблицу `ticket_inventory(event_id, section_id, available, version)`.

2. Booking command стал выполнять atomic update: `available = available - seats` только при `available >= seats`.

3. Добавили idempotency table на `POST /bookings`.

4. Payment вынесли после hold creation.

5. События `HoldCreated`, `BookingConfirmed`, `HoldExpired` стали публиковаться через outbox.

6. Redis стал read model, а не source of truth.

Критичный SQL:

```sql

UPDATE ticket_inventory

SET available = available - :requestedSeats,

    version = version + 1

WHERE event_id = :eventId

  AND section_id = :sectionId

  AND available >= :requestedSeats;

```

Если `updated rows = 1`, hold создан. Если `0`, мест нет.

Минимальный Java-фрагмент:

```java

package demo.booking;



import org.springframework.jdbc.core.JdbcTemplate;

import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;

import java.time.Instant;

import java.util.UUID;



@Service

public class BookingService {

    private final JdbcTemplate jdbc;



    public BookingService(JdbcTemplate jdbc) {

        this.jdbc = jdbc;

    }



    @Transactional

    public UUID createHold(UUID eventId, UUID sectionId, UUID userId, int seats) {

        int updated = jdbc.update("""

            UPDATE ticket_inventory

            SET available = available - ?, version = version + 1

            WHERE event_id = ? AND section_id = ? AND available >= ?

            """, seats, eventId, sectionId, seats);



        if (updated != 1) {

            throw new NoAvailabilityException("not enough seats");

        }



        UUID holdId = UUID.randomUUID();

        jdbc.update("""

            INSERT INTO booking_hold(id, event_id, section_id, user_id, seats, status, expires_at)

            VALUES (?, ?, ?, ?, ?, 'HELD', ?)

            """, holdId, eventId, sectionId, userId, seats, Instant.now().plusSeconds(600));



        jdbc.update("""

            INSERT INTO outbox_event(id, aggregate_id, event_type, payload, created_at)

            VALUES (?, ?, 'HoldCreated', jsonb_build_object('holdId', ?::text), now())

            """, UUID.randomUUID(), holdId, holdId.toString());



        return holdId;

    }

}

```

```java

package demo.booking;



public class NoAvailabilityException extends RuntimeException {

    public NoAvailabilityException(String message) {

        super(message);

    }

}

```

Как предотвратили повтор:

- добавили load test на 10 000 параллельных попыток купить последние 1000 мест;

- добавили invariant check: `confirmed + held + available = capacity`;

- завели alert на отрицательный `available` и расхождение DB/Redis;

- добавили idempotency conformance tests;

- запретили в code review финальное booking decision из Redis/search;

- добавили reconciliation job между booking DB, payment provider и event stream.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **Availability read и booking write — разные consistency модели.**

   Middle пытается сделать Redis availability идеально точным. Senior говорит: read model может врать, command должен перепроверять invariant в source of truth.

2. **Hold — это не UI-фича, а часть inventory accounting.**

   Если hold не учитывается в capacity, система oversell-ит. Если hold не имеет TTL/reaper, capacity утечёт навсегда.

3. **Idempotency key должен покрывать command boundary, а не только HTTP retry.**

   Нужно хранить request hash, state `IN_PROGRESS/COMPLETED/FAILED`, response или operation id. Повтор с тем же ключом и другим payload должен быть rejected.

4. **Payment нельзя смешивать с DB lock.**

   Держать row lock во время внешнего HTTP call — прямой путь к lock contention и cascading failure. Нужны короткие транзакции, Saga, webhook handling и reconciliation.

5. **Database constraint лучше application check.**

   Проверка `if available > 0` в Java не защищает от гонки. Нужны atomic update, row lock, unique/exclusion constraint или serializable retry.

6. **Overbooking иногда business feature, а не bug.**

   Авиабилеты/отели могут осознанно продавать больше capacity с risk model. Это должно быть явно в invariant-е: `sold <= physical_capacity + allowed_overbooking`.

7. **Timezone/DST могут сломать correctness.**

   Для «ночей в отеле» и «слотов врача» нельзя бездумно хранить только UTC instants. Нужна business timezone и понятная модель интервалов `[start, end)`.

8. **Exactly-once в брокере не решает external side effects.**

   Kafka EOS может помочь внутри Kafka, но не делает идемпотентными платежи, email, DB writes downstream и webhooks.

---

## Типичные ошибки и антипаттерны

### 1. Финальная проверка availability из cache

Плохо:

```java

package demo.booking;



import org.springframework.data.redis.core.StringRedisTemplate;

import org.springframework.stereotype.Service;



@Service

class BadBookingService {

    private final StringRedisTemplate redis;



    BadBookingService(StringRedisTemplate redis) {

        this.redis = redis;

    }



    public void book(String resourceId) {

        String value = redis.opsForValue().get("availability:" + resourceId);

        if (Integer.parseInt(value) <= 0) {

            throw new IllegalStateException("sold out");

        }

        // insert booking later

    }

}

```

Почему ломается: cache stale, не атомарен с DB insert, не защищает от параллельных writers.

Правильно: cache только для read path, final decision — в transaction.

---

### 2. Check-then-insert без constraint

Плохо:

```sql

SELECT count(*)

FROM booking

WHERE resource_id = :resourceId

  AND status = 'CONFIRMED'

  AND starts_at < :end

  AND ends_at > :start;



-- если count = 0

INSERT INTO booking(...);

```

Почему ломается: две транзакции одновременно видят `count = 0` и обе вставляют booking.

В PostgreSQL для interval booking можно использовать exclusion constraint:

```sql

CREATE EXTENSION IF NOT EXISTS btree_gist;



ALTER TABLE booking

ADD CONSTRAINT no_overlapping_confirmed_bookings

EXCLUDE USING gist (

    resource_id WITH =,

    tstzrange(starts_at, ends_at, '[)') WITH &&

)

WHERE (status IN ('HELD', 'CONFIRMED'));

```

---

### 3. Держать lock во время payment call

Плохо:

```java

package demo.booking;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

class BadPaymentFlow {

    private final PaymentClient paymentClient;



    BadPaymentFlow(PaymentClient paymentClient) {

        this.paymentClient = paymentClient;

    }



    @Transactional

    public void bookAndPay() {

        // lock inventory row

        // create booking

        paymentClient.charge();

        // confirm booking

    }

}



interface PaymentClient {

    void charge();

}

```

Почему ломается: external call внутри DB transaction увеличивает lock duration. При latency spike payment provider-а блокируется весь hot inventory.

Правильно: короткая transaction для hold, payment вне lock, потом confirm/cancel.

---

### 4. Нет idempotency на create booking

Плохо:

```http

POST /bookings

Content-Type: application/json



{"resourceId":"A","start":"2026-07-03T10:00:00Z","end":"2026-07-03T11:00:00Z"}

```

Почему ломается: client timeout, retry, двойной клик или gateway retry могут создать дубль.

Лучше:

```http

POST /bookings/holds

Idempotency-Key: 70d2a835-8b2c-4da2-bd4d-03d6a4ce2df1

Content-Type: application/json



{"resourceId":"A","start":"2026-07-03T10:00:00Z","end":"2026-07-03T11:00:00Z"}

```

---

### 5. Expired holds не возвращают inventory

Плохо:

```sql

UPDATE booking_hold

SET status = 'EXPIRED'

WHERE status = 'HELD'

  AND expires_at < now();

```

Почему ломается: статус hold поменяли, но inventory не увеличили. Capacity утекла.

Нужно делать expire + release inventory в одной транзакции, батчами и с защитой от параллельных reaper-ов:

```sql

WITH expired AS (

    SELECT id, event_id, section_id, seats

    FROM booking_hold

    WHERE status = 'HELD'

      AND expires_at < now()

    ORDER BY expires_at

    FOR UPDATE SKIP LOCKED

    LIMIT 100

)

UPDATE booking_hold h

SET status = 'EXPIRED'

FROM expired e

WHERE h.id = e.id;

```

После этого в той же transaction нужно вернуть inventory по выбранным rows или использовать ledger model, где availability считается из событий.

---

### 6. Неверная граница интервала

Плохо:

```sql

WHERE starts_at <= :end

  AND ends_at >= :start

```

Почему ломается: бронь 10:00-11:00 конфликтует с бронью 11:00-12:00, хотя они соприкасаются, но не пересекаются.

Лучше для half-open intervals:

```sql

WHERE starts_at < :end

  AND ends_at > :start

```

---

### 7. Webhook payment provider-а неидемпотентен

Плохо:

```java

package demo.booking;



class BadWebhookHandler {

    void handlePaymentSucceeded(String providerEventId, String bookingId) {

        // blindly confirm and send email

    }

}

```

Почему ломается: providers ретраят webhooks. Один и тот же event может прийти несколько раз или out-of-order.

Правильно: хранить processed provider event ids, проверять state transition и делать notification через outbox.

---

## Практика руками

1. **Воспроизвести oversell race.**

   Сделай таблицу `inventory(available)` и наивный Java-код `SELECT available` → `INSERT booking` → `UPDATE available`. Запусти 100 threads на 10 мест. Проверяемый результат: брони больше capacity или отрицательный counter.

2. **Починить через atomic update.**

   Замени flow на `UPDATE inventory SET available = available - 1 WHERE available > 0`. Проверяемый результат: успешных бронирований ровно 10, остальные получают conflict.

3. **Починить interval booking через PostgreSQL exclusion constraint.**

   Создай `booking(resource_id, starts_at, ends_at, status)` и constraint на `tstzrange`. Попробуй вставить пересекающиеся интервалы. Проверяемый результат: DB сама отклоняет конфликт.

4. **Сделать idempotency table.**

   Реализуй `POST /bookings/holds` с `Idempotency-Key`, `request_hash`, `IN_PROGRESS`, `COMPLETED`. Проверяемый результат: два параллельных запроса с одним ключом создают один hold.

5. **Сделать hold expiration worker.**

   Реализуй reaper через `FOR UPDATE SKIP LOCKED LIMIT 100`. Запусти два worker-а одновременно. Проверяемый результат: один hold не обрабатывается дважды.

6. **Проверить stale cache safety.**

   Сделай Redis/read model, который намеренно отстаёт на 30 секунд. Booking command всё равно должен не oversell-ить. Проверяемый результат: search иногда показывает availability, но booking возвращает 409.

7. **Собрать reconciliation report.**

   Создай fake payment provider state и local booking state. Найди bookings: `PAID at provider, not CONFIRMED locally`, `CONFIRMED locally, payment missing`, `duplicate webhook`. Проверяемый результат: список inconsistencies и repair actions.

---

## Interview questions

1. Как бы ты спроектировал booking system для отелей/билетов/слотов врача?

2. Чем отличается availability search от create booking command?

3. Где должен находиться source of truth для inventory?

4. Почему Redis counter нельзя использовать как единственный механизм защиты от oversell?

5. Что такое hold/reservation TTL и зачем он нужен?

6. Какие состояния booking ты бы ввёл и какие transitions разрешил?

7. Как предотвратить double booking одного ресурса на пересекающиеся интервалы?

8. Как предотвратить oversell capacity bucket-а?

9. Когда использовать pessimistic locking, а когда optimistic locking?

10. Чем `SELECT FOR UPDATE` отличается от atomic conditional `UPDATE`?

11. Как PostgreSQL exclusion constraint помогает для interval booking?

12. Какой уровень isolation нужен для booking command?

13. Почему `READ COMMITTED` может быть достаточен при правильном atomic update?

14. Когда нужен `SERIALIZABLE` и как обрабатывать serialization failure?

15. Что такое lost update и как он проявится в booking system?

16. Что такое write skew и почему он опасен для capacity invariant?

17. Как idempotency key должен работать для `POST /bookings`?

18. Что хранить в idempotency table?

19. Что делать, если один idempotency key пришёл с другим payload?

20. Что вернуть на повторный запрос, если первый ещё `IN_PROGRESS`?

21. Почему payment call нельзя делать внутри долгой DB transaction?

22. Как связать hold и payment authorization?

23. Чем authorization отличается от capture в booking flow?

24. Как обрабатывать payment webhook, если он пришёл дважды?

25. Как обрабатывать webhook, если он пришёл раньше ответа на synchronous payment call?

26. Где нужна Saga в booking system?

27. Почему Saga — не distributed rollback?

28. Где применить Outbox Pattern?

29. Почему Kafka exactly-once не решает проблему записи в внешнюю БД?

30. Как сделать consumer событий бронирования идемпотентным?

31. Как проектировать read model availability?

32. Какой TTL ставить на cache availability?

33. Что делать, если search показывает место, а booking уже не может его подтвердить?

34. Как объяснить пользователю conflict без плохого UX?

35. Какой API contract сделать для hold/confirm/cancel?

36. Что делать с expired holds?

37. Как сделать expiration worker безопасным при нескольких replicas?

38. Как использовать `FOR UPDATE SKIP LOCKED` для expiration jobs?

39. Какие metrics нужны для booking system?

40. Какие alerts показывают риск oversell?

41. Как тестировать booking concurrency?

42. Какой load test ты бы написал для последнего доступного места?

43. Как моделировать timezone для hotel nights?

44. Почему интервалы лучше хранить как `[start, end)`?

45. Как учитывать DST для слотов в локальном времени?

46. Как shard/partition booking data?

47. Как проектировать booking для multi-region?

48. Можно ли принимать booking writes в двух регионах одновременно?

49. Когда overbooking допустим как business feature?

50. Какие invariants ты бы написал в документации и тестах перед реализацией?

---

## Шпаргалка на 30 секунд

- Booking = защита invariant-а ограниченного ресурса, а не CRUD.

- Search/read model может быть stale; create booking обязан перепроверять source of truth.

- Hold с TTL учитывается в inventory: `held + confirmed <= capacity`.

- Защита от oversell: atomic update, row locks, unique/exclusion constraints, optimistic version или serializable retry.

- `POST /bookings` обязан иметь idempotency key, request hash и state `IN_PROGRESS/COMPLETED`.

- Payment не держим внутри DB lock; используем Saga, Outbox, webhook idempotency и reconciliation.

- Redis/search/Kafka помогают, но не заменяют transaction boundary для финального решения.

---

## Что почитать дальше

1. [Stripe Docs — Idempotent requests](https://docs.stripe.com/api/idempotent_requests) — хороший production-grade контракт idempotency для безопасных retry при создании/обновлении объектов.

2. [PostgreSQL Docs — Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html) — row-level locks, `FOR UPDATE`, lock modes и то, почему locks живут до конца transaction.

3. [PostgreSQL Docs — Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html) — как PostgreSQL реализует isolation и почему serialization failures нужно retry-ить на уровне whole transaction.

4. [Microservices.io — Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html) — canonical pattern для атомарной записи состояния и события без distributed transaction.

5. [Microservices.io — Saga](https://microservices.io/patterns/data/saga.html) — базовая модель локальных транзакций и compensation вместо distributed rollback.

6. [ByteByteGo — Hotel Reservation System](https://bytebytego.com/courses/system-design-interview/hotel-reservation-system) — системный разбор hotel booking как интервью-задачи; полезно для HLD framing.

7. [Habr — Idempotency keys: 5 граблей](https://habr.com/ru/articles/1039860/) — русскоязычный материал про реальные ошибки idempotency key в API.

8. [Habr — Паттерн Transactional Outbox: от теории до продакшена](https://habr.com/ru/companies/otus/articles/967974/) — хороший русский вход в outbox: outbox table + relay process.

9. [Habr — Уровни изоляции транзакций в PostgreSQL, MySQL, SQL Server и Oracle](https://habr.com/ru/articles/857486/) — русскоязычное сравнение isolation levels и отличий СУБД.

10. [YouTube — Design a Hotel Booking System Like a Senior Engineer](https://www.youtube.com/watch?v=bA0r0CBuj2Y) — полезно посмотреть именно как проговаривают trade-offs на system design interview.

---

## Недостающие смежные темы

- Idempotency Keys — отдельная тема нужна, потому что booking, payments и retries без неё регулярно создают дубли.

- [[09_System_Design/Payment System Design|Payment System Design]] — authorization/capture/refund/webhooks/reconciliation требуют отдельного разбора.

- Distributed Locking — рядом спрашивают Redis locks, DB advisory locks, fencing tokens и почему lock сам по себе не даёт correctness.

- Temporal and Workflow Engines — для сложных Saga/long-running booking workflows полезно знать workflow orchestration.

- Search and Availability Read Models — отдельная тема про materialized views, cache invalidation и projection lag.

- Multi-region Consistency — booking writes в нескольких регионах требуют отдельного разговора про leader region, quorum, conflict resolution и latency.

- Time and Timezones in Backend — для booking это не периферия, а часть correctness.

---

## Дополнительные follow-up вопросы по теме

1. Почему нельзя просто поставить `synchronized` в Java-сервисе?

2. Что изменится, если приложение запущено в 20 replicas?

3. Чем DB row lock лучше distributed lock для inventory row?

4. Когда Redis lock может быть допустим?

5. Что такое fencing token и зачем он нужен при distributed lock?

6. Какой invariant ты будешь мониторить в runtime?

7. Как спроектировать `booking_ledger` вместо mutable inventory counter?

8. Чем ledger model лучше/хуже counter model?

9. Как откатить hold, если payment provider вернул timeout?

10. Что делать, если provider списал деньги, а локальная confirm transaction упала?

11. Как repair job должен выбирать источник истины?

12. Какие статусы payment нужны рядом с booking status?

13. Почему нельзя сразу отправлять email после `booking.status = CONFIRMED` без outbox?

14. Как обеспечить order событий для одной booking?

15. Как downstream поймёт, что `BookingCancelled` пришёл после `BookingConfirmed`, а не наоборот?

16. Какой partition key выбрать для Kafka events?

17. Как избежать hot partition для суперпопулярного event?

18. Какой индекс нужен для поиска активных holds по `expires_at`?

19. Какой индекс нужен для проверки interval overlap?

20. Как partition-ить bookings по времени?

21. Как делать GDPR/delete для booking history, если нужен audit?

22. Как хранить PII отдельно от booking facts?

23. Что делать с clock skew между app instances?

24. Почему expiration лучше делать по DB time, а не по local JVM time?

25. Как протестировать DST переход для слота 02:30?

26. Какой HTTP status вернуть при no availability?

27. Когда вернуть `409 Conflict`, а когда `422 Unprocessable Entity`?

28. Что должен содержать Problem Details response?

29. Как сделать retry policy для create hold?

30. Какие ошибки можно retry-ить, а какие нельзя?

31. Как ограничить abuse: бот удерживает все места holds?

32. Какой rate limit нужен на hold creation?

33. Какой deposit/payment policy снижает fake holds?

34. Как показывать countdown hold TTL пользователю?

35. Что делать, если TTL истёк в UI, но payment всё-таки succeeded?

36. Как обрабатывать manual backoffice override?

37. Как audit-ить оператора, который отменил бронь?

38. Как сделать soft delete, чтобы не потерять финансовый след?

39. Как провести migration старых confirmed bookings в новую inventory model?

40. Как backfill-ить read model availability без остановки системы?

41. Как сравнить read model с source of truth?

42. Какой SLO выбрать для booking command?

43. Какие метрики latency разделить: search, hold, payment, confirm?

44. Какие traces нужны для одного booking journey?

45. Какой dashboard показать on-call инженеру во время oversell incident?

46. Как временно выключить продажи одной секции/отеля?

47. Как сделать graceful degradation, если search index упал?

48. Можно ли продолжать принимать booking, если Kafka недоступна?

49. Что произойдёт, если outbox relay отстал на 30 минут?

50. Как доказать на тестах, что `confirmed + held <= capacity` никогда не нарушается?
