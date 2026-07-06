---
type: skill
area: Integration
level: senior
status: repeat
current_score: 3
target_score: 4
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - integration
related:
---

  - "[[08_Integration_Kafka_Redis/Kafka Delivery Semantics|Kafka Delivery Semantics]]"

  - "[[08_Integration_Kafka_Redis/Kafka Idempotency|Kafka Idempotency]]"

  - "[[08_Integration_Kafka_Redis/Kafka Offsets|Kafka Offsets]]"

  - "[[08_Integration_Kafka_Redis/Kafka Partitions and Consumer Groups|Kafka Partitions and Consumer Groups]]"

  - "[[06_Spring_Enterprise/Spring Transactions|Spring Transactions]]"

  - "[[06_Spring_Enterprise/Transaction Propagation|Transaction Propagation]]"

  - "[[07_Databases/Transaction Isolation|Transaction Isolation]]"

  - "[[06_Spring_Enterprise/Testcontainers|Testcontainers]]"

  - "[[07_Databases/Flyway Liquibase|Flyway Liquibase]]"

  - "[[08_Integration_Kafka_Redis/Circuit Breaker Retry Timeout Backoff|Circuit Breaker Retry Timeout Backoff]]"

---

# Outbox Pattern

## TL;DR

Outbox Pattern решает **dual-write problem**: нельзя атомарно и надёжно одновременно изменить свою БД и отправить событие в Kafka/RabbitMQ/HTTP без распределённой транзакции. Сервис пишет бизнес-данные и outbox-событие **в одной локальной DB transaction**, а отдельный publisher позже доставляет событие во внешний broker.

Senior-суть: Outbox даёт **atomic state change + eventual event publishing**, но не даёт end-to-end exactly-once. Дубли всё равно возможны, поэтому нужны idempotent consumers, стабильные event id, мониторинг stuck events, retention и понятная стратегия replay.

Версия в этой заметке: Spring Boot 3.x/4.x, Spring Framework 6.x/7.x, Java 21+, PostgreSQL/MySQL/Oracle, Kafka 3.x/4.x, Debezium 2.x/3.x. Основные идеи не зависят от брокера, но примеры ниже ориентированы на Java + Spring + PostgreSQL + Kafka.

---

## Mental model

Представь ресторан с кассой и кухней.

Когда официант принимает заказ, он должен сделать две вещи: записать заказ в кассовую систему и передать чек на кухню. Плохой вариант — сначала записать заказ в кассу, потом побежать на кухню. Если по дороге погас свет, касса заказ знает, а кухня — нет. Клиент ждёт, заказ потерян. Второй плохой вариант — сначала отдать чек на кухню, потом записать заказ в кассу. Если касса упала, кухня готовит блюдо, которого формально не существует.

Outbox — это правило: официант **в одной операции** кладёт заказ в кассу и копию кухонного чека в ящик рядом с кассой. Это одна локальная транзакция. Потом отдельный сотрудник регулярно разбирает ящик и относит чеки на кухню. Если он споткнулся, чек остаётся в ящике и будет отправлен снова.

Где метафора ломается так же, как реальная система:

- ящик гарантирует, что чек не потеряется, но не гарантирует, что кухня не получит чек дважды;

- если сотрудник отнёс чек, но не отметил его как отправленный, он может отнести его повторно;

- если чек не содержит стабильного номера заказа, кухня не сможет понять, дубль это или новый заказ;

- если ящик никто не мониторит, он заполнится, а ресторан будет думать, что всё нормально;

- если официант пишет чек после завершения кассовой операции, атомарность снова потеряна.

> [!danger]

> Outbox не делает систему «exactly once». Он убирает потерю события между БД и брокером. Дубли — нормальная часть контракта, их нужно закрывать идемпотентностью на downstream-стороне.

---

## Как это работает внутри

Outbox Pattern появляется, когда одна бизнес-операция должна изменить локальное состояние и опубликовать событие наружу.

Проблемный код выглядит так:

```java

package demo.order;



import org.springframework.kafka.core.KafkaTemplate;

import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class BadOrderService {

    private final OrderRepository orderRepository;

    private final KafkaTemplate<String, OrderCreatedEvent> kafkaTemplate;



    public BadOrderService(OrderRepository orderRepository,

                           KafkaTemplate<String, OrderCreatedEvent> kafkaTemplate) {

        this.orderRepository = orderRepository;

        this.kafkaTemplate = kafkaTemplate;

    }



    @Transactional

    public void createOrder(CreateOrderCommand command) {

        Order order = Order.create(command.customerId(), command.amount());

        orderRepository.save(order);

        kafkaTemplate.send("order-events", order.id().toString(), new OrderCreatedEvent(order.id()));

    }

}

```

Почему это плохо:

| Сценарий                                     | Что произошло                         | Итог                                     |
| -------------------------------------------- | ------------------------------------- | ---------------------------------------- |
| DB commit прошёл, Kafka send упал            | Заказ есть, события нет               | Downstream-сервисы не узнают о заказе    |
| Kafka send прошёл, DB commit откатился       | Событие есть, заказа нет              | Consumers видят несуществующее состояние |
| Kafka send timeout, но broker записал record | Приложение не знает результат         | Возможна повторная отправка              |
| Сервис упал между DB и Kafka                 | Один side effect применён, второй нет | Потеря консистентности                   |
| Retry всего метода без idempotency key       | Команда выполнится повторно           | Дубли в БД, брокере или downstream       |

Outbox меняет sequence:

1. Внутри одной DB transaction создаётся/изменяется business entity.

2. В той же transaction вставляется строка в `outbox_events`.

3. Transaction commit фиксирует оба изменения атомарно.

4. Отдельный publisher читает outbox.

5. Publisher отправляет событие в broker.

6. Publisher помечает событие как published или удаляет его.

7. Downstream consumer обрабатывает событие идемпотентно.

```mermaid

sequenceDiagram

  participant API as REST API

  participant S as OrderService

  participant DB as Database

  participant P as Outbox Publisher

  participant K as Kafka

  participant C as Consumer

  API->>S: POST /orders

  S->>DB: BEGIN

  S->>DB: INSERT orders

  S->>DB: INSERT outbox_events

  S->>DB: COMMIT

  P->>DB: SELECT unpublished outbox events

  P->>K: publish OrderCreated

  K-->>P: ack

  P->>DB: mark published / delete

  K-->>C: deliver event

  C->>C: idempotent business handling

```

> [!important]

> Главная граница Outbox: атомарность есть только между business table и outbox table в одной БД. Всё, что после commit — доставка с at-least-once семантикой.

---

### Какие проблемы Outbox решает и не решает

| Проблема                                          | Outbox решает? | Комментарий                                                             |
| ------------------------------------------------- | -------------: | ----------------------------------------------------------------------- |
| Потеря события после успешного DB commit          |             Да | Событие уже лежит в outbox table                                        |
| Событие опубликовано при rollback бизнес-операции |             Да | Outbox row откатывается вместе с business row                           |
| Broker временно недоступен                        |             Да | Событие останется в outbox до повторной отправки                        |
| Дубли при повторной публикации                    |            Нет | Нужны event id и idempotent consumer                                    |
| Глобальный ordering между всеми агрегатами        |            Нет | Можно гарантировать порядок только в пределах выбранного ключа/агрегата |
| Exactly-once между DB и Kafka                     |            Нет | Без распределённой транзакции это at-least-once publishing              |
| Backpressure от медленного broker-а               |       Частично | Outbox буферизует, но backlog нужно мониторить                          |
| Schema evolution событий                          |            Нет | Нужна отдельная стратегия версионирования payload                       |

---

### Базовая схема таблицы

Минимальная PostgreSQL-схема:

```sql

CREATE TABLE outbox_events (

    id uuid PRIMARY KEY,

    aggregate_type text NOT NULL,

    aggregate_id text NOT NULL,

    event_type text NOT NULL,

    event_version int NOT NULL,

    payload jsonb NOT NULL,

    headers jsonb NOT NULL DEFAULT '{}'::jsonb,

    status text NOT NULL DEFAULT 'NEW',

    attempts int NOT NULL DEFAULT 0,

    next_attempt_at timestamptz NOT NULL DEFAULT now(),

    created_at timestamptz NOT NULL DEFAULT now(),

    published_at timestamptz,

    last_error text

);



CREATE INDEX idx_outbox_events_ready

ON outbox_events (status, next_attempt_at, created_at)

WHERE status IN ('NEW', 'FAILED');



CREATE INDEX idx_outbox_events_aggregate

ON outbox_events (aggregate_type, aggregate_id, created_at);

```

| Поле              | Зачем нужно                      | Senior-нюанс                                                                     |
| ----------------- | -------------------------------- | -------------------------------------------------------------------------------- |
| `id`              | Стабильный event id              | Используется downstream для dedup                                                |
| `aggregate_type`  | Тип агрегата                     | Нужен для routing/topic naming                                                   |
| `aggregate_id`    | Ключ агрегата                    | Обычно Kafka key для order per aggregate                                         |
| `event_type`      | Тип события                      | Не полагайся только на class name                                                |
| `event_version`   | Версия контракта                 | Нужна для evolution payload                                                      |
| `payload`         | Event body                       | Лучше хранить уже сериализованный контракт, а не entity snapshot случайной формы |
| `headers`         | Trace id, tenant, correlation id | Не клади secrets/PII без политики                                                |
| `status`          | NEW/PUBLISHING/PUBLISHED/FAILED  | Нужен для polling publisher                                                      |
| `attempts`        | Счётчик попыток                  | Основа backoff/dead-letter                                                       |
| `next_attempt_at` | Когда можно повторить            | Защита от tight retry loop                                                       |
| `created_at`      | Возраст события                  | Ключевая метрика backlog/lag                                                     |

> [!tip]

> Для Debezium CDC-варианта часто не нужен `status`: connector читает WAL/redo log и сам публикует committed inserts. Для polling-варианта `status`, `attempts`, `next_attempt_at` почти всегда нужны.

---

### Вариант 1: Polling publisher

Polling publisher — application job, который периодически читает outbox table и отправляет события в broker.

```mermaid

flowchart TD

  A[Business transaction] --> B[orders row]

  A --> C[outbox_events row]

  C --> D[Polling publisher]

  D --> E[Kafka publish]

  E --> F[mark PUBLISHED]

  E --> G[on failure increment attempts + next_attempt_at]

```

Плюсы и минусы:

| Критерий                      | Polling publisher                                                |
| ----------------------------- | ---------------------------------------------------------------- |
| Сложность внедрения           | Низкая, можно сделать прямо в Spring service                     |
| Дополнительная инфраструктура | Не нужна, кроме БД и broker                                      |
| Latency                       | Обычно десятки/сотни ms или секунды, зависит от polling interval |
| Нагрузка на БД                | Есть постоянные SELECT/UPDATE                                    |
| Масштабирование               | Требует `FOR UPDATE SKIP LOCKED` или lease-механизма             |
| Failure handling              | Полностью в твоём коде                                           |
| Подходит для                  | Старта, небольших/средних нагрузок, простых систем               |

PostgreSQL-запрос для параллельных workers:

```sql

WITH locked AS (

    SELECT id

    FROM outbox_events

    WHERE status IN ('NEW', 'FAILED')

      AND next_attempt_at <= now()

    ORDER BY created_at

    LIMIT 100

    FOR UPDATE SKIP LOCKED

)

UPDATE outbox_events e

SET status = 'PUBLISHING',

    attempts = attempts + 1

FROM locked

WHERE e.id = locked.id

RETURNING e.id, e.aggregate_type, e.aggregate_id, e.event_type, e.event_version, e.payload, e.headers;

```

Минимальный publisher:

```java

package demo.outbox;



import java.time.Duration;

import java.util.List;

import java.util.UUID;

import org.springframework.jdbc.core.JdbcTemplate;

import org.springframework.kafka.core.KafkaTemplate;

import org.springframework.scheduling.annotation.Scheduled;

import org.springframework.stereotype.Component;

import org.springframework.transaction.annotation.Transactional;



@Component

public class OutboxPublisher {

    private final JdbcTemplate jdbcTemplate;

    private final KafkaTemplate<String, String> kafkaTemplate;



    public OutboxPublisher(JdbcTemplate jdbcTemplate, KafkaTemplate<String, String> kafkaTemplate) {

        this.jdbcTemplate = jdbcTemplate;

        this.kafkaTemplate = kafkaTemplate;

    }



    @Scheduled(fixedDelayString = "${outbox.poll-delay-ms:500}")

    @Transactional

    public void publishBatch() {

        List<OutboxRecord> records = lockNextBatch(100);

        for (OutboxRecord record : records) {

            try {

                kafkaTemplate.send(record.topic(), record.aggregateId(), record.payload()).get();

                markPublished(record.id());

            } catch (Exception ex) {

                markFailed(record.id(), ex.getMessage());

            }

        }

    }



    private List<OutboxRecord> lockNextBatch(int limit) {

        return jdbcTemplate.query("""

            WITH locked AS (

                SELECT id

                FROM outbox_events

                WHERE status IN ('NEW', 'FAILED')

                  AND next_attempt_at <= now()

                ORDER BY created_at

                LIMIT ?

                FOR UPDATE SKIP LOCKED

            )

            UPDATE outbox_events e

            SET status = 'PUBLISHING', attempts = attempts + 1

            FROM locked

            WHERE e.id = locked.id

            RETURNING e.id, e.aggregate_id, e.event_type, e.payload::text

            """, (rs, rowNum) -> new OutboxRecord(

                UUID.fromString(rs.getString("id")),

                rs.getString("event_type"),

                rs.getString("aggregate_id"),

                rs.getString("payload")

            ), limit);

    }



    private void markPublished(UUID id) {

        jdbcTemplate.update("""

            UPDATE outbox_events

            SET status = 'PUBLISHED', published_at = now(), last_error = NULL

            WHERE id = ?

            """, id);

    }



    private void markFailed(UUID id, String error) {

        jdbcTemplate.update("""

            UPDATE outbox_events

            SET status = 'FAILED',

                last_error = left(?, 1000),

                next_attempt_at = now() + interval '10 seconds'

            WHERE id = ?

            """, error, id);

    }

}



record OutboxRecord(UUID id, String topic, String aggregateId, String payload) {

}

```

> [!warning]

> Этот пример намеренно простой. В production лучше не держать DB transaction открытой во время медленного `kafkaTemplate.send(...).get()`. Часто делают lease/claim короткой транзакцией, publish вне транзакции, затем mark published отдельной транзакцией. Это повышает throughput, но требует recovery для stuck `PUBLISHING`.

---

### Polling publisher: правильнее через claim/lease

Более production-friendly flow:

1. Короткая transaction: забрать batch и поставить `locked_by`, `locked_until`.

2. Отправить события в Kafka без удержания DB locks.

3. Короткая transaction: отметить published/failed.

4. Отдельный recovery job возвращает expired locks в `FAILED`/`NEW`.

```sql

ALTER TABLE outbox_events ADD COLUMN locked_by text;

ALTER TABLE outbox_events ADD COLUMN locked_until timestamptz;



WITH candidate AS (

    SELECT id

    FROM outbox_events

    WHERE status IN ('NEW', 'FAILED')

      AND next_attempt_at <= now()

      AND (locked_until IS NULL OR locked_until < now())

    ORDER BY created_at

    LIMIT 100

    FOR UPDATE SKIP LOCKED

)

UPDATE outbox_events e

SET status = 'PUBLISHING',

    locked_by = 'publisher-1',

    locked_until = now() + interval '2 minutes',

    attempts = attempts + 1

FROM candidate

WHERE e.id = candidate.id

RETURNING e.*;

```

| Подход                        | Плюс                | Минус                           |
| ----------------------------- | ------------------- | ------------------------------- |
| Publish внутри DB transaction | Проще reasoning     | Долго держит locks/connections  |
| Claim → publish → mark        | Лучше throughput    | Нужен recovery stuck rows       |
| Delete after publish          | Таблица маленькая   | Сложнее audit/replay            |
| Mark PUBLISHED + retention    | Audit и диагностика | Нужны cleanup jobs/partitioning |

---

### Вариант 2: CDC Outbox через Debezium

CDC-вариант использует transaction log базы: PostgreSQL WAL, MySQL binlog, Oracle redo/archive logs. Приложение только пишет outbox row в своей transaction. Debezium читает committed changes и публикует их в Kafka.

```mermaid

sequenceDiagram

  participant App as Spring App

  participant DB as PostgreSQL

  participant WAL as WAL

  participant D as Debezium Connector

  participant SMT as Outbox Event Router SMT

  participant K as Kafka

  App->>DB: INSERT order + INSERT outbox_event in one tx

  DB->>WAL: committed change records

  D->>WAL: stream committed changes

  D->>SMT: transform outbox row

  SMT->>K: publish to topic by aggregate/event route

```

Плюсы и минусы:

| Критерий         | CDC Outbox                                                   |
| ---------------- | ------------------------------------------------------------ |
| Application code | Проще, нет polling job                                       |
| Latency          | Обычно низкая, near-real-time                                |
| Нагрузка на БД   | Нет polling SELECT, но есть logical decoding/binlog overhead |
| Ordering         | Лучше соответствует commit order из DB log                   |
| Инфраструктура   | Нужны Kafka Connect/Debezium и operational skill             |
| Failure handling | Connector offsets, snapshots, DLQ, transforms                |
| Подходит для     | Highload, много сервисов, зрелая platform team               |

Debezium Outbox Event Router обычно ожидает outbox table с полями вроде aggregate id/type, event type, payload. Он превращает raw CDC event в доменное событие и маршрутизирует его в нужный topic.

> [!important]

> CDC Outbox снижает application complexity, но переносит сложность в platform/ops: connectors, replication slots, schema changes, snapshots, lag, DLQ, Kafka Connect restart, compatibility Debezium versions.

---

### Вариант 3: Kafka transactions вместо Outbox

Kafka transactions полезны для сценария **consume from Kafka → process → produce to Kafka → commit offsets**. Spring Kafka EOS закрывает read-process-write внутри Kafka boundary. Но если в середине есть внешняя БД, DB transaction и Kafka transaction всё равно не становятся одной атомарной распределённой транзакцией.

| Сценарий                                           | Kafka transactions достаточно? | Почему                                                          |
| -------------------------------------------------- | -----------------------------: | --------------------------------------------------------------- |
| Kafka in → Kafka out, offsets commit в transaction |                             Да | Всё внутри Kafka transaction coordinator                        |
| REST command → DB update + Kafka event             |                            Нет | DB и Kafka — разные transaction managers                        |
| Kafka in → DB update only                          |                            Нет | Нужно consumer idempotency/offset strategy                      |
| Kafka in → DB update + Kafka out                   |                       Частично | Нужно проектировать границы, часто Outbox/Inbox проще объяснить |
| DB update → event publishing                       |                   Outbox лучше | Состояние БД — source of truth                                  |

Связка с [[08_Integration_Kafka_Redis/Kafka Delivery Semantics|Kafka Delivery Semantics]]: Kafka EOS не отменяет dual-write problem между relational DB и Kafka. Она решает другой класс задач — атомарность Kafka output records и offsets внутри Kafka transaction.

---

### TransactionalEventListener и afterCommit

В Spring можно публиковать application event и обработать его после commit через `@TransactionalEventListener(phase = AFTER_COMMIT)`. Это полезно, но не является полноценной заменой Outbox, если обработчик отправляет сообщение во внешний broker.

Плохо как гарантия доставки:

```java

package demo.order;



import org.springframework.context.ApplicationEventPublisher;

import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class OrderService {

    private final OrderRepository orderRepository;

    private final ApplicationEventPublisher events;



    public OrderService(OrderRepository orderRepository, ApplicationEventPublisher events) {

        this.orderRepository = orderRepository;

        this.events = events;

    }



    @Transactional

    public void createOrder(CreateOrderCommand command) {

        Order order = Order.create(command.customerId(), command.amount());

        orderRepository.save(order);

        events.publishEvent(new OrderCreatedEvent(order.id()));

    }

}

```

```java

package demo.order;



import org.springframework.kafka.core.KafkaTemplate;

import org.springframework.stereotype.Component;

import org.springframework.transaction.event.TransactionPhase;

import org.springframework.transaction.event.TransactionalEventListener;



@Component

public class OrderCreatedKafkaListener {

    private final KafkaTemplate<String, OrderCreatedEvent> kafkaTemplate;



    public OrderCreatedKafkaListener(KafkaTemplate<String, OrderCreatedEvent> kafkaTemplate) {

        this.kafkaTemplate = kafkaTemplate;

    }



    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)

    public void send(OrderCreatedEvent event) {

        kafkaTemplate.send("order-events", event.orderId().toString(), event);

    }

}

```

Почему это не Outbox:

| Что происходит                     | Риск                              |
| ---------------------------------- | --------------------------------- |
| DB commit уже прошёл               | Event в БД не сохранён отдельно   |
| JVM упала после commit до listener | Событие потеряно                  |
| Kafka send упал в listener         | Нет durable retry state           |
| Listener выполнился, ack потерян   | Возможен дубль без event id/dedup |
| Нет таблицы backlog                | Нечего мониторить и replay-ить    |

Правильно: `@TransactionalEventListener` можно использовать для локальных in-memory hooks, но reliable integration event нужно сохранять в outbox row внутри transaction.

---

### Как писать outbox row в Spring

Простой вариант через application service:

```java

package demo.order;



import java.time.Instant;

import java.util.UUID;

import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class OrderService {

    private final OrderRepository orderRepository;

    private final OutboxRepository outboxRepository;

    private final JsonSerializer jsonSerializer;



    public OrderService(OrderRepository orderRepository,

                        OutboxRepository outboxRepository,

                        JsonSerializer jsonSerializer) {

        this.orderRepository = orderRepository;

        this.outboxRepository = outboxRepository;

        this.jsonSerializer = jsonSerializer;

    }



    @Transactional

    public UUID createOrder(CreateOrderCommand command) {

        Order order = Order.create(command.customerId(), command.amount());

        orderRepository.save(order);



        OrderCreatedPayload payload = new OrderCreatedPayload(

            order.id(),

            order.customerId(),

            order.amount(),

            Instant.now()

        );



        outboxRepository.insert(new OutboxEvent(

            UUID.randomUUID(),

            "Order",

            order.id().toString(),

            "OrderCreated",

            1,

            jsonSerializer.toJson(payload)

        ));



        return order.id();

    }

}

```

Вариант через domain events внутри aggregate:

```java

package demo.order;



import java.util.ArrayList;

import java.util.List;

import java.util.UUID;



public class Order {

    private final UUID id;

    private final UUID customerId;

    private final List<DomainEvent> domainEvents = new ArrayList<>();



    private Order(UUID id, UUID customerId) {

        this.id = id;

        this.customerId = customerId;

    }



    public static Order create(UUID customerId) {

        Order order = new Order(UUID.randomUUID(), customerId);

        order.domainEvents.add(new OrderCreatedDomainEvent(order.id, customerId));

        return order;

    }



    public List<DomainEvent> pullDomainEvents() {

        List<DomainEvent> copy = List.copyOf(domainEvents);

        domainEvents.clear();

        return copy;

    }

}

```

> [!tip]

> Senior-нюанс: domain event ≠ integration event. Domain event может быть богатым внутренним объектом модели, а integration event — стабильный внешний контракт. В outbox лучше класть integration event contract, а не случайный internal domain object.

---

### Ordering

Outbox не даёт магический ordering всех событий. Нужно явно решить, какой ordering важен.

| Требование                              | Как обеспечить                                                     | Trade-off                                        |
| --------------------------------------- | ------------------------------------------------------------------ | ------------------------------------------------ |
| Порядок событий одного aggregate        | Kafka key = `aggregate_id`, publisher сортирует по `created_at/id` | Все события aggregate идут в одну partition      |
| Глобальный порядок всех событий сервиса | Один publisher/одна partition/DB sequence                          | Падает throughput и availability                 |
| Порядок между разными aggregate         | Обычно не гарантировать                                            | Решать через saga/process manager                |
| Порядок при CDC                         | Полагаться на commit order log + key routing                       | Нужно понимать connector semantics               |
| Replay order                            | Использовать `created_at`, sequence/version                        | Старые события могут конфликтовать с новым state |

Добавить per-aggregate sequence:

```sql

ALTER TABLE outbox_events ADD COLUMN aggregate_version bigint NOT NULL DEFAULT 0;

CREATE INDEX idx_outbox_aggregate_order ON outbox_events (aggregate_type, aggregate_id, aggregate_version);

```

Если consumer критично зависит от порядка, он должен проверять expected version или быть tolerant к out-of-order delivery.

---

### Idempotency и dedup

Outbox publisher почти всегда даёт at-least-once. Поэтому downstream должен быть идемпотентным.

```sql

CREATE TABLE inbox_events (

    consumer_name text NOT NULL,

    event_id uuid NOT NULL,

    processed_at timestamptz NOT NULL DEFAULT now(),

    PRIMARY KEY (consumer_name, event_id)

);

```

```java

package demo.billing;



import java.util.UUID;

import org.springframework.dao.DuplicateKeyException;

import org.springframework.jdbc.core.JdbcTemplate;

import org.springframework.kafka.annotation.KafkaListener;

import org.springframework.kafka.support.Acknowledgment;

import org.springframework.stereotype.Component;

import org.springframework.transaction.annotation.Transactional;



@Component

public class BillingConsumer {

    private final JdbcTemplate jdbcTemplate;



    public BillingConsumer(JdbcTemplate jdbcTemplate) {

        this.jdbcTemplate = jdbcTemplate;

    }



    @KafkaListener(topics = "order-events", groupId = "billing")

    @Transactional

    public void onOrderCreated(OrderCreatedEvent event, Acknowledgment ack) {

        if (!markFirstProcessing(event.eventId())) {

            ack.acknowledge();

            return;

        }



        jdbcTemplate.update(

            "INSERT INTO invoices(id, order_id, amount) VALUES (?, ?, ?)",

            UUID.randomUUID(), event.orderId(), event.amount()

        );



        ack.acknowledge();

    }



    private boolean markFirstProcessing(UUID eventId) {

        try {

            jdbcTemplate.update(

                "INSERT INTO inbox_events(consumer_name, event_id) VALUES (?, ?)",

                "billing", eventId

            );

            return true;

        } catch (DuplicateKeyException duplicate) {

            return false;

        }

    }

}

```

Связка с [[08_Integration_Kafka_Redis/Kafka Idempotency|Kafka Idempotency]]: dedup должен быть атомарным с business effect. Если сначала сделать business effect, а потом вставить dedup marker — crash между ними снова даст дубль.

---

### Cleanup и retention

Outbox table нельзя оставлять бесконечно расти.

| Стратегия                 | Когда подходит                         | Риск                                          |
| ------------------------- | -------------------------------------- | --------------------------------------------- |
| Delete after publish      | Нужен минимум storage                  | Теряется audit/replay                         |
| Keep published N дней     | Нужна диагностика и replay window      | Нужен cleanup job                             |
| Partition by `created_at` | Большой поток событий                  | Нужна дисциплина migrations/retention         |
| Archive to cold storage   | Compliance/audit                       | Сложнее restore/replay                        |
| CDC-only insert table     | Debezium читает inserts, cleanup позже | Нельзя удалить раньше, чем connector прочитал |

Пример cleanup:

```sql

DELETE FROM outbox_events

WHERE status = 'PUBLISHED'

  AND published_at < now() - interval '7 days';

```

Для highload лучше partitioning:

```sql

CREATE TABLE outbox_events_2026_07 PARTITION OF outbox_events

FOR VALUES FROM ('2026-07-01') TO ('2026-08-01');

```

Связка с [[07_Databases/Partitioning|Partitioning]]: outbox — хороший кандидат на range partitioning по `created_at`, если поток большой и retention регулярный.

---

### Observability

Минимальные метрики:

| Метрика                           | Что показывает                    | Alert example                      |
| --------------------------------- | --------------------------------- | ---------------------------------- |
| `outbox_backlog_total`            | Сколько событий ждёт публикации   | `> 10000 for 10m`                  |
| `outbox_oldest_event_age_seconds` | Возраст самого старого NEW/FAILED | `> 300s` для critical stream       |
| `outbox_publish_success_total`    | Успешные публикации               | Резкое падение до нуля             |
| `outbox_publish_failure_total`    | Ошибки отправки                   | Рост error rate                    |
| `outbox_attempts_histogram`       | Сколько retry на событие          | Много событий с attempts > 10      |
| `outbox_publish_latency_seconds`  | Created → published               | Нарушение SLO доставки             |
| `outbox_stuck_publishing_total`   | Зависшие locks/leases             | `locked_until < now()` много строк |

SQL-диагностика:

```sql

SELECT status, count(*)

FROM outbox_events

GROUP BY status

ORDER BY status;

```

```sql

SELECT extract(epoch FROM now() - min(created_at)) AS oldest_age_seconds

FROM outbox_events

WHERE status IN ('NEW', 'FAILED', 'PUBLISHING');

```

```sql

SELECT event_type, count(*) AS failed_count, max(attempts) AS max_attempts

FROM outbox_events

WHERE status = 'FAILED'

GROUP BY event_type

ORDER BY failed_count DESC;

```

> [!danger]

> Без метрики `oldest_event_age` Outbox может тихо деградировать: API работает, DB commits проходят, но downstream не получает события часами.

---

## Senior answer (30-60 секунд на собесе)

Outbox Pattern — это способ надёжно публиковать integration events без distributed transaction между БД и broker. Внутри бизнес-транзакции сервис сохраняет и доменные изменения, и outbox row; после commit отдельный publisher или CDC connector доставляет outbox row в Kafka.

В production это нужно, чтобы закрыть dual-write problem: DB commit успешен, а Kafka send упал; или Kafka send прошёл, а DB rollback. Outbox переносит отправку в eventually consistent процесс, где событие не теряется и может быть повторено.

Ломается на ожидании exactly-once, отсутствии idempotent consumers, неправильном ordering key, бесконечно растущей outbox table, stuck `PUBLISHING` rows, отсутствии мониторинга backlog и попытке использовать `@TransactionalEventListener(AFTER_COMMIT)` как durable delivery. Trade-off: мы получаем надёжность и audit, но платим latency, storage, operational complexity и необходимостью проектировать replay/dedup. Не стоит применять Outbox для синхронных запросов, чисто локальных доменных событий, low-value notifications без требования доставки и систем, где source of truth уже Kafka/event log.

---

## Production case

Симптом: после релиза order-service часть заказов была создана в БД, но inventory-service не резервировал товар. В API всё выглядело успешно: `POST /orders` возвращал `201`. Через 20–30 минут саппорт видел заказы в статусе `CREATED`, но без downstream-резерва. В Kafka topic `order-events` этих `orderId` не было.

Исходный flow:

```java

@Transactional

public UUID createOrder(CreateOrderCommand command) {

    Order order = Order.create(command.customerId(), command.items());

    orderRepository.save(order);

    kafkaTemplate.send("order-events", order.id().toString(), new OrderCreated(order.id()));

    return order.id();

}

```

Гипотезы:

- Kafka producer timeout;

- broker leader election;

- serialization error;

- transaction rollback;

- consumer lag в inventory-service;

- lost offsets у consumer group.

Как проверяли:

1. По `orderId` нашли строки в `orders` и confirmed DB commit.

2. Через Kafka UI/CLI проверили topic по key — события не было.

3. В логах order-service нашли `TimeoutException` от producer.

4. Проверили код: send вызывался внутри `@Transactional`, результат future не ожидался, exception не всегда влиял на DB transaction.

5. Сопоставили время инцидента с broker maintenance.

6. Проверили, что retry API клиента мог создать повторный заказ, потому что idempotency key на command API не было.

Root cause: classic dual-write. Сервис фиксировал заказ в БД и пытался отправить event в Kafka в рамках одного метода, но DB и Kafka не были одной transaction boundary. При timeout/падении producer-а заказ оставался созданным, а событие терялось.

Фикс:

- добавили `outbox_events` table;

- запись `OrderCreated` стала частью той же DB transaction, что и `orders`;

- publisher с lease-механизмом стал доставлять события в Kafka;

- Kafka key = `orderId`, event id = stable UUID из outbox;

- inventory-service добавил inbox/dedup table по `eventId`;

- добавили alert на `oldest_outbox_event_age_seconds > 120`;

- добавили retention published events 7 дней;

- добавили API idempotency key для `POST /orders`.

Новый flow:

```java

@Transactional

public UUID createOrder(CreateOrderCommand command) {

    Order order = Order.create(command.customerId(), command.items());

    orderRepository.save(order);



    outboxRepository.insert(OutboxEvent.integrationEvent(

        UUID.randomUUID(),

        "Order",

        order.id().toString(),

        "OrderCreated",

        1,

        json.write(new OrderCreatedPayload(order.id(), order.customerId(), order.items()))

    ));



    return order.id();

}

```

Как предотвратили повтор:

- запретили прямой `KafkaTemplate.send()` из transactional command handlers на code review;

- добавили ArchUnit rule: application service в package `..command..` не должен зависеть от `KafkaTemplate`;

- добавили интеграционный тест: Kafka выключена, заказ создаётся, outbox row остаётся `NEW`, после включения Kafka publisher доставляет событие;

- добавили dashboard: backlog, oldest age, failures, attempts, publish latency;

- добавили runbook: как переотправить failed outbox events и как остановить publisher без остановки API.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **Outbox решает dual-write, но не exactly-once.**

   Middle часто говорит: «Outbox гарантирует доставку один раз». Senior говорит: «Он гарантирует durable intent to publish после DB commit, а доставка обычно at-least-once. Consumers должны быть идемпотентными».

2. **`AFTER_COMMIT` callback не равен durable outbox.**

   `TransactionSynchronization.afterCommit()` и `@TransactionalEventListener(AFTER_COMMIT)` выполняются после commit, но если JVM упала между commit и callback/send, события нет в durable storage.

3. **Polling и CDC имеют разные failure modes.**

   Polling требует locks/leases/backoff/recovery. CDC требует Kafka Connect/Debezium ops: replication slots, connector offsets, snapshots, schema changes, lag, DLQ.

4. **Нужен ordering contract.**

   Если downstream ожидает порядок, event key должен быть стабильным (`aggregate_id`), publisher должен не ломать порядок в рамках агрегата, а consumer должен уметь пережить дубль или out-of-order.

5. **Outbox — это production table, а не временный буфер.**

   Нужны индексы, partitioning/retention, мониторинг возраста backlog, cleanup, recovery stuck rows, миграции payload schema и capacity planning.

6. **Event payload — внешний контракт.**

   Нельзя сериализовать JPA entity как попало. Нужны versioned integration events, backward compatibility, schema registry/JSON schema/Avro/Protobuf по стеку.

7. **Source of truth и replay должны быть определены заранее.**

   Если удаляешь published events сразу, теряешь простой replay. Если хранишь долго, платишь storage и privacy/compliance рисками.

---

## Типичные ошибки и антипаттерны

### 1. Прямой publish внутри `@Transactional`

```java

@Transactional

public void pay(UUID orderId) {

    paymentRepository.save(Payment.captured(orderId));

    kafkaTemplate.send("payment-events", orderId.toString(), new PaymentCaptured(orderId));

}

```

Почему плохо: DB transaction и Kafka send не атомарны. Даже если Kafka producer transactional, это не делает JDBC transaction частью Kafka transaction.

Правильно: сохранить outbox row в той же DB transaction.

---

### 2. Outbox row создаётся после commit

```java

@Transactional

public UUID createOrder(CreateOrderCommand command) {

    Order order = orderRepository.save(Order.create(command.customerId()));

    return order.id();

}



public void createAndPublish(CreateOrderCommand command) {

    UUID orderId = createOrder(command);

    outboxRepository.insert(OrderCreatedOutboxEvent.of(orderId));

}

```

Почему плохо: outbox insert не часть business transaction. Если сервис упал между `createOrder()` и `outboxRepository.insert()`, событие потеряно.

---

### 3. `@TransactionalEventListener` вместо durable outbox

```java

@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)

public void publish(OrderCreated event) {

    kafkaTemplate.send("order-events", event.orderId().toString(), event);

}

```

Почему плохо: callback не durable. Нет outbox backlog, retry state, replay и мониторинга.

---

### 4. Нет idempotency у consumer-а

```java

@KafkaListener(topics = "order-events")

public void handle(OrderCreated event) {

    invoiceRepository.save(new Invoice(event.orderId(), event.amount()));

}

```

Почему плохо: outbox publisher может отправить событие повторно. Consumer создаст два invoice.

Правильно: unique constraint по `eventId` или natural business key.

```sql

ALTER TABLE invoices ADD CONSTRAINT uq_invoice_order UNIQUE (order_id);

```

---

### 5. Нет recovery для `PUBLISHING`

```sql

UPDATE outbox_events

SET status = 'PUBLISHING'

WHERE id = ?;

```

Почему плохо: сервис может упасть после claim, но до publish/mark. Строка навсегда останется `PUBLISHING`, если нет `locked_until` и recovery job.

---

### 6. Outbox без retention

```sql

SELECT count(*) FROM outbox_events;

-- 480 million rows

```

Почему плохо: индексы раздуваются, polling деградирует, VACUUM/autovacuum не успевает, backup/restore растёт.

Правильно: published retention, partitioning, archive policy.

---

### 7. Использование random key для Kafka

```java

kafkaTemplate.send("order-events", UUID.randomUUID().toString(), payload);

```

Почему плохо: события одного order улетают в разные partitions, ordering по aggregate ломается.

Правильно:

```java

kafkaTemplate.send("order-events", payload.orderId().toString(), payload);

```

---

### 8. Сериализация JPA entity в payload

```java

outboxRepository.insert(json.write(orderEntity));

```

Почему плохо: lazy fields, внутренние поля, циклы, случайные изменения entity ломают внешний контракт.

Правильно: отдельный DTO integration event.

```java

var payload = new OrderCreatedPayload(order.id(), order.customerId(), order.totalAmount());

outboxRepository.insert(json.write(payload));

```

---

### 9. Отсутствие backoff

```java

while (true) {

    publishFailedEvents();

}

```

Почему плохо: при падении broker-а publisher устроит tight retry loop, нагрузит DB/CPU/logs и ухудшит recovery.

Правильно: `attempts`, `next_attempt_at`, exponential backoff + jitter.

---

### 10. Слишком большой batch в одной transaction

```sql

LIMIT 10000 FOR UPDATE SKIP LOCKED

```

Почему плохо: долгие locks, большой memory footprint, долгие transactions, хуже vacuum, хуже latency для свежих событий.

Правильно: ограниченный batch, короткий claim, параллельные workers, метрики.

---

## Практика руками

1. **Сделать минимальный polling outbox.**

   Spring Boot + PostgreSQL + Kafka/Testcontainers. Endpoint `POST /orders` пишет `orders` и `outbox_events` в одной transaction. Scheduled publisher отправляет `OrderCreated` в Kafka. Проверка: Kafka выключена на момент запроса, заказ создан, outbox row `NEW`; после включения Kafka событие доставлено.

2. **Доказать dual-write bug.**

   Сделай плохой вариант с `orderRepository.save()` + `kafkaTemplate.send()`. Симулируй Kafka timeout после DB commit. Проверяемый результат: заказ есть, события нет.

3. **Добавить idempotent consumer.**

   Consumer создаёт invoice по `OrderCreated`. Отправь одно событие дважды с тем же `eventId`. Проверяемый результат: один invoice, вторая обработка проходит как duplicate no-op.

4. **Проверить `FOR UPDATE SKIP LOCKED`.**

   Запусти два publisher worker-а параллельно. Проверяемый результат: одно outbox-событие не публикуется двумя workers одновременно.

5. **Сделать recovery stuck `PUBLISHING`.**

   Убей publisher после claim, но до publish. Проверяемый результат: через `locked_until` recovery возвращает событие в retry queue.

6. **Померить backlog SLO.**

   Добавь Micrometer metrics: backlog size, oldest age, failure count. Создай 10 000 событий, замедли broker/publisher. Проверяемый результат: график показывает рост и спад backlog.

7. **Собрать CDC Outbox demo.**

   PostgreSQL + Debezium + Kafka Connect + Kafka. Приложение пишет outbox row, Debezium публикует event. Проверяемый результат: приложение не содержит publisher job, событие появляется в Kafka после DB commit.

---

## Interview questions

1. Что такое dual-write problem и почему обычный `@Transactional` его не решает?

2. Как Outbox Pattern обеспечивает атомарность между business update и intent to publish?

3. Почему Outbox обычно даёт at-least-once delivery, а не exactly-once?

4. Чем polling outbox отличается от CDC outbox через Debezium?

5. Почему `@TransactionalEventListener(AFTER_COMMIT)` не является заменой durable outbox?

6. Как проектировать `outbox_events` table для highload сервиса?

7. Как обеспечить ordering событий одного aggregate?

8. Что произойдёт, если publisher отправил событие в Kafka, но упал до `markPublished()`?

9. Какие метрики и alerts нужны для Outbox в production?

10. Когда Outbox не нужен или даже вреден?

---

## 50 follow-up questions

1. Что именно должно быть source of truth: business table, outbox table или Kafka topic?

2. Где генерировать `eventId`: в aggregate, application service или publisher?

3. Почему `eventId` должен быть стабильным между retry?

4. Можно ли использовать Kafka offset как idempotency key в consumer-е?

5. Почему `topic + partition + offset` не подходит для dedup после replay из другого topic?

6. Какой Kafka key выбрать для `OrderCreated`?

7. Что делать, если один aggregate генерирует очень много событий и становится hot partition?

8. Какой порядок важнее: commit order в DB или order by aggregate version?

9. Как consumer должен вести себя при out-of-order event versions?

10. Почему `created_at` недостаточно для строгого ordering?

11. Как backoff должен зависеть от типа ошибки: serialization vs broker unavailable?

12. Когда failed event нужно отправлять в DLQ, а когда оставлять в outbox?

13. Как вручную переотправить одно событие безопасно?

14. Как сделать replay published events за последние 24 часа?

15. Что будет с replay, если published events удаляются сразу?

16. Как не раскрыть PII/secrets в outbox payload?

17. Как версионировать integration event payload?

18. Как consumer должен читать события разных версий?

19. Что делать при несовместимом изменении schema?

20. Как тестировать migration outbox table без потери событий?

21. Почему publisher не должен читать всю таблицу без partial index?

22. Какой index нужен для `WHERE status IN (...) AND next_attempt_at <= now()`?

23. Почему большие long-running transactions вредны для outbox polling?

24. Чем `FOR UPDATE SKIP LOCKED` лучше простого `SELECT LIMIT`?

25. Какие риски у `SKIP LOCKED` при starvation старых rows?

26. Как recovery job должен находить stuck `PUBLISHING` rows?

27. Что будет, если два publisher instances забрали один event?

28. Почему optimistic `UPDATE ... WHERE status='NEW'` может быть альтернативой lock?

29. Как масштабировать publisher горизонтально?

30. Как ограничить publish rate, чтобы не убить downstream?

31. Как Outbox связан с Saga?

32. Чем Outbox отличается от Event Sourcing?

33. Почему Outbox часто используют вместе с Inbox?

34. Как Outbox влияет на API latency?

35. Когда можно отправлять событие синхронно и не использовать Outbox?

36. Почему Outbox не заменяет API idempotency key?

37. Что делать, если клиент повторил command и создал два outbox events?

38. Как совместить Outbox с Spring transactions и propagation?

39. Почему `REQUIRES_NEW` для outbox insert может сломать атомарность?

40. Можно ли писать outbox в отдельную БД?

41. Почему outbox в отдельной БД снова создаёт distributed consistency problem?

42. Как проверить, что outbox row откатывается вместе с business row?

43. Как тестировать Outbox через Testcontainers?

44. Какие проверки добавить в readiness/liveness для publisher?

45. Почему backlog size сам по себе хуже, чем oldest event age?

46. Как CDC connector может создать дубли?

47. Что происходит с Debezium при snapshot outbox table?

48. Как replication slot lag влияет на PostgreSQL disk usage?

49. Что выбрать: polling или Debezium для команды без platform experience?

50. Как объяснить бизнесу, почему Outbox добавляет latency, но снижает риск потери заказов?

---

## Шпаргалка на 30 секунд

- Outbox = business row + event row в одной локальной DB transaction.

- Решает dual-write DB↔broker, но не даёт end-to-end exactly-once.

- Publisher/CDC доставляет события после commit; delivery обычно at-least-once.

- Consumers обязаны быть идемпотентными: `eventId`, inbox/unique constraints, atomic dedup + effect.

- Kafka key обычно = `aggregate_id`, иначе порядок по aggregate ломается.

- Production must-have: backlog age, failed count, attempts, retention, recovery stuck rows, replay/runbook.

---

## Что почитать дальше

| Источник | Зачем читать |

|---|---|

| [Microservices.io — Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html) | Каноническое описание паттерна, forces/resulting context и связь с relay |

| [Microservices.io — Transaction Log Tailing](https://microservices.io/patterns/data/transaction-log-tailing.html) | Объясняет CDC/log tailing как способ publish relay для outbox |

| [Debezium Docs — Outbox Event Router](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html) | Практический CDC-вариант outbox через Kafka Connect SMT |

| [Debezium Blog — Reliable Microservices Data Exchange With the Outbox Pattern](https://debezium.io/blog/2019/02/19/reliable-microservices-data-exchange-with-the-outbox-pattern/) | Хороший production-oriented разбор Debezium Outbox |

| [Spring Blog — A Use Case for Transactions: Outbox Pattern Strategies](https://spring.io/blog/2023/10/24/a-use-case-for-transactions-adapting-to-transactional-outbox-pattern) | Разбор Spring/Kafka transactions и где они могут заменить/не заменить outbox |

| [Spring Framework Javadoc — TransactionSynchronization](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/transaction/support/TransactionSynchronization.html) | Чтобы понимать `afterCommit` и почему это callback, а не durable queue |

| [Spring Kafka — Exactly Once Semantics](https://docs.spring.io/spring-kafka/reference/kafka/exactly-once.html) | Чётко отделяет Kafka EOS от внешней DB consistency |

| [Habr — Паттерн Transactional Outbox на примере PostgreSQL, Debezium и Kafka](https://habr.com/ru/articles/991934/) | Русскоязычный практический пример с PostgreSQL/Debezium/Kafka |

| [Confluent Developer — The Transactional Outbox Pattern](https://developer.confluent.io/courses/microservices/the-transactional-outbox-pattern/) | Короткий англоязычный видео/курс-формат про проблему DB + Kafka |

| YouTube search: `Gunnar Morling Debezium Outbox Pattern` | Доклады от одного из ключевых людей Debezium, хорошо для CDC-варианта |

| YouTube search: `Transactional Outbox Pattern Spring Boot Kafka` | Практические live-coding демо; проверяй дату и стек, но полезно для hands-on |

---

## Недостающие смежные темы

- Inbox Pattern — нужен для consumer-side dedup и end-to-end at-least-once safety.

- [[08_Integration_Kafka_Redis/Saga Pattern|Saga Pattern]] — Outbox часто используется как транспортный слой для choreography/orchestration saga.

- [[10_Architecture/Event Sourcing|Event Sourcing]] — важно отличать outbox как integration mechanism от event log как source of truth.

- CDC Debezium Basics — отдельная заметка нужна для WAL/binlog, connector offsets, snapshots, replication slots и Kafka Connect ops.

- Schema Evolution for Events — Avro/Protobuf/JSON Schema, backward compatibility, contract testing.

- Kafka Transactions — отдельно разобрать, где Kafka EOS помогает, а где не закрывает DB dual-write.

- Idempotency — общий паттерн для HTTP commands, Kafka consumers, payment APIs и retries.
