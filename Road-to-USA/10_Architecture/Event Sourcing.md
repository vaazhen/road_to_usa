---
type: skill
area: Architecture
level: senior
status: weak
current_score: 2
target_score: 3
priority: P1
review: 2026-07-03
tags:
  - senior
  - java-backend
  - architecture
related:
---

  - "[[10_Architecture/DDD|DDD]]"

  - "[[10_Architecture/CQRS|CQRS]]"

  - "[[08_Integration_Kafka_Redis/Kafka Delivery Semantics|Kafka Delivery Semantics]]"

  - "[[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]]"

  - "[[08_Integration_Kafka_Redis/Saga Pattern|Saga Pattern]]"

  - "[[07_Databases/Transaction Isolation|Transaction Isolation]]"

  - "[[07_Databases/PostgreSQL Indexes|PostgreSQL Indexes]]"

---

# Event Sourcing

## TL;DR

Event Sourcing — это подход, где источником правды является не текущая строка `orders.status = PAID`, а append-only история доменных событий: `OrderCreated`, `PaymentAuthorized`, `OrderPaid`.

Текущее состояние строится replay-ем событий, а read-модели, отчёты и интеграции являются производными projection-ами. На Senior-уровне важно не путать Event Sourcing с Kafka, audit log или CQRS: это паттерн хранения состояния агрегата через события, а не просто «шлём события в брокер».

Версия контекста: Java 21/25, Spring Boot 3.x/4.x, PostgreSQL/EventStoreDB/Axon/Kafka как возможная инфраструктура. Kafka может быть delivery log, но обычно не является полноценным event store для агрегатов без дополнительных решений по concurrency, replay, retention и schema evolution.

---

## Mental model

Представь банковский счёт как стопку подписанных бухгалтерских проводок, а не как одну редактируемую цифру на листе.

Если на счёте сейчас `10 000 ₽`, это не первичная правда. Первичная правда — журнал операций:

1. `AccountOpened`.

2. `MoneyDeposited +15 000`.

3. `MoneyWithdrawn -3 000`.

4. `FeeCharged -2 000`.

Баланс — это результат проигрывания журнала. Если бухгалтер ошибся в отчёте, ты не переписываешь прошлую проводку. Ты добавляешь корректирующую операцию. Так сохраняется история, аудит и возможность пересчитать состояние заново.

Где метафора ломается так же, как реальная система:

- если проводки сформулированы как технические действия `RowUpdated`, через год никто не поймёт бизнес-смысл;

- если журнал можно редактировать задним числом, доверять replay уже нельзя;

- если бухгалтер меняет формат проводок каждые две недели без миграции, старые записи невозможно прочитать;

- если отчёт по балансу строится каждый раз с нуля по миллионам проводок, система станет медленной — нужны snapshots и projections;

- если два кассира одновременно добавили операции от одной версии счёта, нужен optimistic concurrency по stream version.

>[!tip] Главное

>Event Sourcing хранит **факты прошлого**, а не команды и не текущее состояние. Команда может быть отклонена, событие уже произошло.

---

## Как это работает внутри

Event Sourcing строится вокруг нескольких объектов:

| Компонент    | Роль                                        | Что важно на Senior                                |
| ------------ | ------------------------------------------- | -------------------------------------------------- |
| Command      | Намерение изменить систему                  | Может быть отклонена валидацией или инвариантом    |
| Aggregate    | Защищает business invariants                | Принимает command, выпускает events                |
| Domain Event | Факт, который уже случился                  | Должен называться в прошедшем времени              |
| Event Store  | Append-only хранилище событий               | Нужны ordering, version, optimistic concurrency    |
| Stream       | Последовательность событий одного aggregate | Например `order-123`                               |
| Snapshot     | Срез состояния после N событий              | Ускоряет восстановление aggregate                  |
| Projection   | Производная read model                      | Может отставать, пересобираться, падать и догонять |
| Subscription | Механизм доставки events в handlers         | Нужны checkpoints и идемпотентность                |
| Upcaster     | Преобразователь старых event versions       | Нужен для schema evolution                         |

Базовый write-flow:

```mermaid

flowchart TD

  C[Command] --> H[Command Handler]

  H --> L[Load aggregate events]

  L --> R[Replay aggregate state]

  R --> V[Check invariants]

  V --> E[Create new domain events]

  E --> A[Append with expected version]

  A --> P[Publish to projections/integrations]

```

Смысл: команда не пишет `UPDATE orders SET status = 'PAID'`. Команда загружает историю агрегата, восстанавливает состояние, проверяет инварианты и добавляет новые события в stream.

Пример: `PayOrderCommand`:

1. Загружаем stream `order-{id}`.

2. Replay событий строит состояние `OrderAggregate`.

3. Проверяем: заказ создан, не отменён, сумма совпадает, оплата ещё не была применена.

4. Генерируем `OrderPaid`.

5. Пишем событие в event store с `expectedVersion`.

6. Projection handler обновляет таблицу `orders_read_model`.

7. Integration handler отправляет событие дальше через [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]] или брокер.

>[!warning] Command ≠ Event

>`PayOrder` — команда, её можно отклонить. `OrderPaid` — факт, он уже произошёл и должен быть неизменяемым.

### Минимальный Java пример

```java

package demo;



import java.math.BigDecimal;

import java.util.ArrayList;

import java.util.List;

import java.util.UUID;



sealed interface OrderEvent permits OrderCreated, OrderPaid, OrderCancelled {}

record OrderCreated(UUID orderId, BigDecimal amount) implements OrderEvent {}

record OrderPaid(UUID orderId, BigDecimal amount) implements OrderEvent {}

record OrderCancelled(UUID orderId, String reason) implements OrderEvent {}



final class OrderAggregate {

    private UUID id;

    private BigDecimal amount;

    private boolean created;

    private boolean paid;

    private boolean cancelled;

    private final List<OrderEvent> changes = new ArrayList<>();



    static OrderAggregate fromHistory(List<OrderEvent> history) {

        OrderAggregate order = new OrderAggregate();

        history.forEach(order::apply);

        return order;

    }



    void create(UUID orderId, BigDecimal amount) {

        if (created) throw new IllegalStateException("Order already created");

        recordThat(new OrderCreated(orderId, amount));

    }



    void pay(BigDecimal paidAmount) {

        if (!created) throw new IllegalStateException("Order is not created");

        if (cancelled) throw new IllegalStateException("Order is cancelled");

        if (paid) throw new IllegalStateException("Order already paid");

        if (amount.compareTo(paidAmount) != 0) throw new IllegalArgumentException("Wrong amount");

        recordThat(new OrderPaid(id, paidAmount));

    }



    List<OrderEvent> pullChanges() {

        return List.copyOf(changes);

    }



    private void recordThat(OrderEvent event) {

        apply(event);

        changes.add(event);

    }



    private void apply(OrderEvent event) {

        switch (event) {

            case OrderCreated e -> {

                id = e.orderId();

                amount = e.amount();

                created = true;

            }

            case OrderPaid ignored -> paid = true;

            case OrderCancelled ignored -> cancelled = true;

        }

    }

}

```

Здесь есть важная граница: `apply()` не должен ходить в БД, Kafka, HTTP или генерировать случайные значения. Replay обязан быть deterministic.

### Event store как append-only таблица

Для PostgreSQL минимальная модель выглядит так:

```sql

CREATE TABLE event_store (

    id UUID PRIMARY KEY,

    stream_id TEXT NOT NULL,

    stream_version BIGINT NOT NULL,

    event_type TEXT NOT NULL,

    event_version INT NOT NULL,

    payload JSONB NOT NULL,

    metadata JSONB NOT NULL,

    occurred_at TIMESTAMPTZ NOT NULL DEFAULT now(),

    UNIQUE (stream_id, stream_version)

);



CREATE INDEX event_store_stream_idx

ON event_store (stream_id, stream_version);

```

Ключевой constraint — `UNIQUE (stream_id, stream_version)`. Он защищает aggregate от lost update: два writer-а не смогут одновременно записать «следующее событие версии 7».

>[!note] Важная связка с [[07_Databases/Transaction Isolation|Transaction Isolation]]

>Optimistic concurrency в Event Sourcing обычно держится не на `SERIALIZABLE`, а на expected stream version + unique constraint. Isolation level всё равно важен, но не заменяет версионирование stream-а.

### Append с optimistic concurrency

```java

package demo;



import java.util.List;



interface EventStore {

    List<OrderEvent> load(String streamId);

    void append(String streamId, long expectedVersion, List<OrderEvent> events);

}



final class OrderService {

    private final EventStore eventStore;



    OrderService(EventStore eventStore) {

        this.eventStore = eventStore;

    }



    void pay(String orderStreamId, java.math.BigDecimal amount) {

        List<OrderEvent> history = eventStore.load(orderStreamId);

        OrderAggregate order = OrderAggregate.fromHistory(history);

        order.pay(amount);

        eventStore.append(orderStreamId, history.size(), order.pullChanges());

    }

}

```

Если между `load()` и `append()` другой writer уже записал событие, `expectedVersion` устареет. Правильная реакция: перезагрузить историю, replay, заново проверить команду, и только потом повторить append. Нельзя просто retry-нуть insert без replay — инварианты могли измениться.

### Projection flow

```mermaid

sequenceDiagram

  participant ES as Event Store

  participant S as Subscription

  participant P as Projection Handler

  participant RM as Read Model DB

  ES->>S: event stream

  S->>P: OrderPaid event + position

  P->>RM: idempotent upsert

  P->>S: checkpoint position

```

Projection — это не источник правды. Это удобная материализованная модель для чтения: списки заказов, dashboards, search documents, customer timeline.

| Параметр        | Event Store          | Projection                 |
| --------------- | -------------------- | -------------------------- |
| Назначение      | Источник правды      | Быстрое чтение             |
| Запись          | Append-only          | Upsert/delete/rebuild      |
| Модель          | Domain events        | Query-specific view        |
| Потеря данных   | Критична             | Можно пересобрать          |
| Консистентность | Strong within stream | Часто eventual consistency |

### Schema evolution

События живут дольше кода. Это главный operational pain.

| Подход                | Как работает                                           | Когда применять                                 |
| --------------------- | ------------------------------------------------------ | ----------------------------------------------- |
| Versioned event types | `event_version` в metadata                             | Базовый минимум                                 |
| Upcasting             | Старый payload преобразуется в новый объект при чтении | Когда событий много и переписывать store нельзя |
| New event type        | Вместо изменения старого события создаётся новое       | Когда изменился бизнес-смысл                    |
| Tolerant reader       | Код игнорирует лишние поля и поддерживает defaults     | Для совместимости JSON/Avro/Protobuf            |
| Offline migration     | Переписывание старых событий                           | Только при строгом контроле и backup            |

>[!danger] Нельзя

>Нельзя «просто переименовать поле в event payload» и задеплоить новый consumer. Старые события обязаны читаться годами.

### Snapshots

Replay всех событий с начала жизни aggregate может стать дорогим. Snapshot хранит состояние после определённой версии stream-а.

```mermaid

flowchart LR

  E1[Events 1..1000] --> S[Snapshot at version 1000]

  S --> E2[Events 1001..1017]

  E2 --> A[Aggregate current state]

```

Snapshot — это cache, не источник правды. Если snapshot повреждён, его можно удалить и восстановить state replay-ем событий. Но если событий слишком много и replay занимает секунды, snapshot становится production requirement.

---

## Senior answer (30-60 секунд на собесе)

Event Sourcing — это паттерн хранения состояния, при котором source of truth — append-only stream доменных событий, а текущее состояние агрегата получается replay-ем этих событий.

В production он нужен там, где критичны аудит, восстановление истории, temporal queries, сложные доменные переходы, расследование инцидентов и возможность пересобирать read-модели. Внутри command handler загружает stream, восстанавливает aggregate, проверяет invariants, генерирует новые events и append-ит их с expected version для optimistic concurrency.

Ломается Event Sourcing на плохом event design, schema evolution, тяжёлом replay, неидемпотентных projections, неверном использовании Kafka как event store, отсутствии snapshots, GDPR/PII и непонимании eventual consistency. Trade-off: получаем полную историю и мощную модель изменений, но платим сложностью операций, версионирования, тестирования и поддержки read models. Не стоит использовать Event Sourcing для CRUD-справочников, простых админок, систем без ценности истории и команд, где нет опыта поддерживать event schemas годами.

---

## Production case

Симптом: после релиза billing-service read model `customer_balance_view` начала показывать отрицательный баланс у части клиентов, хотя event store содержал корректные платежные события. Ошибка была не в списании денег, а в projection.

Сначала гипотезы были такие:

1. Дублирующиеся события из Kafka.

2. Потерянный offset consumer group.

3. Баг в расчёте комиссии.

4. Неправильный порядок событий.

5. Ошибка при schema evolution `PaymentCapturedV1 → PaymentCapturedV2`.

Проверяли так:

- взяли одного клиента с отрицательным балансом;

- выгрузили event stream по `customer-{id}` из event store;

- replay-нули aggregate локально тестом;

- отдельно replay-нули projection handler на чистую таблицу;

- сравнили checkpoint projection-а и Kafka offsets;

- проверили idempotency key в projection table;

- посмотрели, какие event versions реально приходили в handler.

Root cause: projection handler был неидемпотентным. После rebalance consumer повторно обработал несколько уже применённых событий, а handler делал `balance = balance - amount` без проверки `event_id`. Event store был корректным, но read model испортилась повторной доставкой.

Плохой handler:

```java

package demo;



import java.math.BigDecimal;



final class BadBalanceProjection {

    private final BalanceDao dao;



    BadBalanceProjection(BalanceDao dao) {

        this.dao = dao;

    }



    void on(PaymentCaptured event) {

        dao.decreaseBalance(event.customerId(), event.amount());

    }

}



record PaymentCaptured(String eventId, String customerId, BigDecimal amount) {}

interface BalanceDao {

    void decreaseBalance(String customerId, BigDecimal amount);

}

```

Фикс: сделали projection idempotent. Каждое событие применяется один раз через таблицу processed events в одной транзакции с обновлением read model.

```java

package demo;



import java.math.BigDecimal;



final class BalanceProjection {

    private final BalanceDao dao;



    BalanceProjection(BalanceDao dao) {

        this.dao = dao;

    }



    void on(PaymentCaptured event) {

        if (dao.markProcessed(event.eventId())) {

            dao.decreaseBalance(event.customerId(), event.amount());

        }

    }

}



record PaymentCaptured(String eventId, String customerId, BigDecimal amount) {}

interface BalanceDao {

    boolean markProcessed(String eventId);

    void decreaseBalance(String customerId, BigDecimal amount);

}

```

SQL-идея:

```sql

CREATE TABLE projection_processed_event (

    event_id TEXT PRIMARY KEY,

    processed_at TIMESTAMPTZ NOT NULL DEFAULT now()

);

```

`markProcessed()` делает `INSERT ... ON CONFLICT DO NOTHING` и возвращает `true`, только если событие ещё не применялось.

Как предотвратили повтор:

- все projection handlers сделали idempotent;

- добавили rebuild test: read model удаляется и пересобирается из event store;

- добавили метрику projection lag и checkpoint age;

- добавили contract tests на старые event versions;

- запретили destructive schema changes без upcaster-а;

- добавили runbook: как пересобрать projection по одному tenant/customer;

- разделили event store и integration topic: event store — source of truth, Kafka — delivery mechanism.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **Event Sourcing — не Kafka.**

   Kafka хранит ordered log по partitions, но event store для агрегатов требует expected version, stream-level concurrency, infinite/controlled retention, replay by aggregate id, schema evolution и audit guarantees.

2. **Событие — это бизнес-факт, а не технический diff.**

   `OrderStatusUpdated` хуже, чем `OrderPaid`/`OrderCancelled`. Senior проектирует события так, чтобы они объясняли доменную историю через годы.

3. **Replay должен быть deterministic.**

   В `apply()` нельзя ходить во внешние сервисы, брать `now()`, генерировать UUID или читать конфиг. Иначе текущее состояние зависит не только от событий.

4. **Optimistic concurrency — обязательная часть write model.**

   Без `expectedVersion` два command handler-а могут принять решения на одной старой версии aggregate и сломать invariant.

5. **Projection всегда должна быть идемпотентной.**

   Rebalance, retry, crash после update до checkpoint — обычные production сценарии. Handler обязан выдерживать повторную доставку.

6. **Schema evolution сложнее, чем кажется.**

   Старые events нельзя «забыть». Нужны event version, tolerant readers, upcasters, compatibility tests и политика изменения событий.

7. **Event Sourcing не обязан быть глобальной архитектурой.**

   Его часто применяют точечно: payments, ledger, booking, audit-heavy workflows. Весь CRUD-сервис переводить на ES обычно вредно.

---

## Типичные ошибки и антипаттерны

### 1. Хранить события как CRUD-diff

Плохо:

```json

{

  "eventType": "OrderUpdated",

  "payload": {

    "field": "status",

    "oldValue": "NEW",

    "newValue": "PAID"

  }

}

```

Почему ломается: технически это похоже на audit log, но не объясняет бизнес-причину. Через год непонятно: оплата прошла, оператор руками поменял статус, миграция поправила данные или rollback отменил ошибку.

Лучше:

```json

{

  "eventType": "OrderPaid",

  "payload": {

    "orderId": "o-123",

    "paymentId": "p-777",

    "amount": "1490.00",

    "currency": "RUB"

  }

}

```

---

### 2. Делать side effects внутри replay

Плохо:

```java

package demo;



final class BadOrderAggregate {

    private final EmailClient emailClient;



    BadOrderAggregate(EmailClient emailClient) {

        this.emailClient = emailClient;

    }



    void apply(OrderPaid event) {

        emailClient.sendReceipt(event.orderId());

    }

}



record OrderPaid(String orderId) {}

interface EmailClient {

    void sendReceipt(String orderId);

}

```

Почему ломается: replay истории отправит письма повторно. Snapshot rebuild, projection rebuild, тесты и recovery станут опасными.

Правильно: side effects только в отдельном handler-е, который идемпотентен и работает от события.

---

### 3. Append без expected version

Плохо:

```java

package demo;



import java.util.List;



interface BadEventStore {

    void append(String streamId, List<Object> events);

}

```

Почему ломается: два parallel command handler-а могут оба увидеть `paid=false`, оба записать `OrderPaid`, и invariant «один заказ оплачивается один раз» нарушится.

Правильно:

```java

package demo;



import java.util.List;



interface SafeEventStore {

    void append(String streamId, long expectedVersion, List<Object> events);

}

```

---

### 4. Использовать Kafka topic как единственное хранилище aggregate history

Проблемы:

- retention может удалить старые события;

- compacted topic может потерять intermediate events;

- ordering только внутри partition;

- нет stream-level `expectedVersion`;

- replay одного aggregate неудобен без отдельного индекса;

- schema evolution и snapshots нужно строить самому.

Kafka отлично подходит для распространения событий и integration flow. Для event store нужно явно доказать, как решаются stream concurrency, retention, replay и recovery.

---

### 5. Не проектировать PII/GDPR заранее

Плохо:

```json

{

  "eventType": "CustomerRegistered",

  "payload": {

    "email": "real-user@example.com",

    "phone": "+79999999999",

    "passport": "1234 567890"

  }

}

```

Почему ломается: event store append-only. Удаление/маскирование персональных данных становится дорогой операцией с юридическими последствиями.

Варианты:

| Подход              | Как работает                                                 | Цена                                 |
| ------------------- | ------------------------------------------------------------ | ------------------------------------ |
| Store references    | В событии только `customerId`, PII в отдельном mutable store | Нужно join-ить данные                |
| Crypto shredding    | PII зашифрована ключом, ключ можно удалить                   | Сложнее key management               |
| Redaction events    | Добавляется событие `CustomerPersonalDataRedacted`           | Старый payload физически остаётся    |
| Separate PII stream | Чувствительные данные изолированы                            | Сложнее consistency и access control |

---

## Практика руками

1. **Сделать aggregate replay.**

   Напиши `OrderAggregate`, который восстанавливается из `OrderCreated`, `OrderPaid`, `OrderCancelled`. Проверяемый результат: unit test создаёт историю событий и проверяет итоговое состояние.

2. **Добавить optimistic concurrency.**

   Сделай PostgreSQL таблицу `event_store` с `UNIQUE(stream_id, stream_version)`. Двумя потоками попробуй записать событие с одной версией. Проверяемый результат: один append проходит, второй падает на constraint.

3. **Сделать idempotent projection.**

   Напиши handler, который обновляет `orders_read_model` и записывает `event_id` в `projection_processed_event`. Проверяемый результат: повторная обработка одного события не меняет read model второй раз.

4. **Сделать rebuild projection.**

   Удали read model, replay-ни все события из event store и восстанови таблицу. Проверяемый результат: read model совпадает с состоянием до удаления.

5. **Проверить schema evolution.**

   Создай `OrderPaidV1` без `currency`, потом `OrderPaidV2` с `currency`. Напиши upcaster, который добавляет default `RUB` для старых событий. Проверяемый результат: старые и новые события читаются одним кодом.

6. **Измерить replay cost.**

   Сгенерируй 100k событий для одного aggregate и измерь время восстановления. Потом добавь snapshot каждые 1000 events. Проверяемый результат: replay после snapshot быстрее.

---

## Interview questions

1. Что такое Event Sourcing и чем он отличается от обычного CRUD-хранения состояния?

2. Чем command отличается от event?

3. Почему event store должен быть append-only?

4. Зачем нужен expected version при append событий?

5. Почему projection handler обязан быть идемпотентным?

6. Чем Event Sourcing отличается от audit log?

7. Почему CQRS часто используют рядом с Event Sourcing, но это не одно и то же?

8. Можно ли использовать Kafka как event store? Какие условия нужно выполнить?

9. Как решать schema evolution событий?

10. Что такое snapshot и почему он не является source of truth?

11. Как восстановить read model после corruption?

12. Как обеспечить ordering событий?

13. Что делать с PII/GDPR в append-only event store?

14. Когда Event Sourcing не стоит использовать?

15. Как тестировать aggregate в Event Sourcing?

---

## 50 follow-up questions

1. Почему `UserUpdated` — плохое событие для доменной модели?

2. Что должно лежать в event metadata?

3. Где хранить correlation id и causation id?

4. Чем aggregate stream отличается от global event log?

5. Как выбрать stream id?

6. Нужно ли хранить command в event store?

7. Можно ли удалить событие физически?

8. Как сделать replay безопасным для side effects?

9. Почему `apply()` должен быть pure/deterministic?

10. Как обрабатывать событие, которое больше не поддерживается кодом?

11. Что такое upcasting?

12. Когда лучше создать новый event type вместо новой версии старого?

13. Как тестировать backward compatibility events?

14. Как реализовать optimistic concurrency в PostgreSQL?

15. Почему `SERIALIZABLE` не заменяет expected version?

16. Что делать при `WrongExpectedVersion`?

17. Можно ли retry-нуть command без повторного replay?

18. Как защититься от double command submission?

19. Где хранить idempotency key команды?

20. Чем command idempotency отличается от projection idempotency?

21. Как projection догоняет event store после downtime?

22. Что такое checkpoint projection-а?

23. Где хранить checkpoint: в Kafka offset или в БД projection-а?

24. Что будет, если projection обновила read model, но не сохранила checkpoint?

25. Что будет, если projection сохранила checkpoint, но не обновила read model?

26. Почему update read model и checkpoint лучше делать в одной транзакции?

27. Как пересобрать одну projection без остановки системы?

28. Как пересобрать projection для одного tenant?

29. Как измерять projection lag?

30. Какие метрики нужны для event store?

31. Как проектировать snapshots?

32. Как понять, что snapshot уже нужен?

33. Можно ли менять snapshot schema?

34. Почему snapshot не должен быть единственной копией state?

35. Как хранить деньги в event payload?

36. Как обеспечить global ordering событий?

37. Всегда ли нужен global ordering?

38. Как Event Sourcing связан с [[08_Integration_Kafka_Redis/Saga Pattern|Saga Pattern]]?

39. Как Event Sourcing связан с [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]]?

40. Как публиковать events наружу без dual-write bug?

41. Чем domain event отличается от integration event?

42. Нужно ли публиковать все domain events наружу?

43. Как скрыть внутреннюю доменную модель от внешних consumers?

44. Можно ли использовать compacted Kafka topic для event sourcing?

45. Почему retention policy критична?

46. Что делать, если event payload содержит ошибочные данные?

47. Как исправить ошибку в прошлом без редактирования event store?

48. Что такое compensating event?

49. Какие команды/домены лучше всего подходят для Event Sourcing?

50. Какие признаки говорят, что команда тащит Event Sourcing туда, где хватит CRUD?

---

## Шпаргалка на 30 секунд

- Event Sourcing = source of truth это append-only events, state = replay(events).

- Command можно отклонить, event уже произошёл.

- Aggregate защищает invariants и append-ит events с `expectedVersion`.

- Projection — производная read model; она должна быть idempotent и rebuildable.

- Главные боли: schema evolution, replay cost, snapshots, PII/GDPR, eventual consistency.

- Kafka ≠ event store по умолчанию; нужен stream concurrency, retention, replay, ordering.

- Не использовать для простого CRUD без ценности истории.

---

## Что почитать дальше

1. [Martin Fowler — Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html) — первичная классическая формулировка паттерна: event log как источник состояния и replay.

2. [Martin Fowler — What do you mean by “Event-Driven”?](https://martinfowler.com/articles/201701-event-driven.html) — помогает не путать event notification, event-carried state transfer, event sourcing и CQRS.

3. [Azure Architecture Center — Event Sourcing pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing) — хороший production-oriented разбор benefits, issues, consistency и snapshots.

4. [EventStoreDB / Kurrent docs](https://docs.kurrent.io/) — практический взгляд на event streams, subscriptions, projections и operations.

5. [Axon Framework docs — Event Store](https://docs.axoniq.io/axon-framework-reference/events/infrastructure/) — Java/Spring ecosystem: aggregates, event store, event bus, CQRS.

6. [Microservices.io — Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html) — обязателен рядом с Event Sourcing, чтобы не получить dual-write между DB и broker.

### Русские материалы

1. [Habr — Event sourcing + CQRS с помощью Spring](https://habr.com/ru/articles/689468/) — практичный пример инфраструктуры ES/CQRS на Spring.

2. [Habr — Знакомимся с Event Sourcing. Часть 2](https://habr.com/ru/companies/otus/articles/520538/) — базовые связи CQRS и Event Sourcing на русском.

3. [Habr — Как мы попробовали DDD, CQRS и Event Sourcing](https://habr.com/ru/articles/313110/) — полезно именно как предупреждение о сложности и trade-offs.

4. [Habr — Saga и Event Sourcing с Axon](https://habr.com/ru/articles/744460/) — пример стека Axon/Saga/CQRS для Java.

5. YouTube search: `Event Sourcing Martin Fowler YOW 2016` — хороший доклад для понимания исходной идеи.

6. YouTube search: `Greg Young Event Sourcing GOTO 2014` — доклад от автора CQRS-подхода, полезен для senior-level нюансов.

7. YouTube search: `Axon Framework CQRS Event Sourcing Spring Boot` — практические Java-примеры, но смотреть критично: tutorial-код часто упрощает production-проблемы.

---

## Недостающие смежные темы

- [[10_Architecture/CQRS|CQRS]] — почти всегда рядом: command model и read model живут раздельно.

- [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]] — нужен для публикации integration events без dual-write bug.

- [[08_Integration_Kafka_Redis/Saga Pattern|Saga Pattern]] — нужен для long-running workflows и compensations поверх событий.

- [[08_Integration_Kafka_Redis/Kafka Delivery Semantics|Kafka Delivery Semantics]] — нужен, чтобы не путать event store и delivery broker.

- [[08_Integration_Kafka_Redis/Kafka Idempotency|Kafka Idempotency]] — нужен для consumers/projections, которые получают события повторно.

- [[07_Databases/Transaction Isolation|Transaction Isolation]] — нужен для expected version, optimistic concurrency и race conditions.

- [[07_Databases/PostgreSQL Indexes|PostgreSQL Indexes]] — нужен для event store queries по stream id, version и global position.

- [[10_Architecture/DDD|DDD]] — без aggregate boundaries Event Sourcing быстро превращается в технический audit log.

- [[10_Architecture/Bounded Context|Bounded Context]] — события внутри context и integration events между contexts должны быть разными контрактами.
