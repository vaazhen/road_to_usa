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

---

# Kafka Idempotency

## TL;DR

Kafka idempotency — это защита от повторного эффекта при retry, rebalance, crash, timeout и replay. Есть **producer idempotency**, которая убирает дубли при повторной отправке в Kafka log, и есть **consumer/business idempotency**, которая защищает БД, HTTP side effects, платежи, уведомления и доменные инварианты.

Senior-ответ: `enable.idempotence=true` полезен, но не решает end-to-end exactly-once. Для реальной системы нужна идемпотентная бизнес-операция: стабильный idempotency key, unique constraint/inbox, атомарная запись результата и понятная стратегия retry/replay.

Версия в этой заметке: Apache Kafka 3.x/4.x, Spring for Apache Kafka 3.x/4.x, Spring Boot 3.x/4.x, Java 21+. В современных Kafka idempotent producer обычно включён по умолчанию при совместимых настройках, но Senior всё равно обязан явно понимать `acks`, `retries`, `max.in.flight.requests.per.connection`, `transactional.id` и consumer-side dedup.

---

## Mental model

Представь не очередь, а **склад с двумя независимыми журналами**.

Первый журнал — Kafka partition log. Producer привозит коробку на склад. Если водитель не получил подтверждение, он может привезти ту же коробку ещё раз. Producer idempotency — это заводской штрихкод на коробке: склад видит `producerId + sequenceNumber` и понимает, что такая коробка для этой партиции уже была принята. Поэтому в журнал Kafka не попадает второй физический экземпляр той же отправки.

Второй журнал — твоя бизнес-система: таблица заказов, баланс пользователя, платежный шлюз, CRM, email provider. Kafka не видит, что consumer уже списал деньги или отправил SMS. Поэтому consumer idempotency — это отдельная печать в бухгалтерии: «операция `payment-captured:123` уже применена». Если consumer упал после записи в БД, но до commit offset, Kafka отдаст сообщение снова. Без этой печати бизнес-эффект повторится.

Где метафора ломается так же, как реальная система:

- склад Kafka умеет дедуплицировать retry producer-а, но не знает про внешнюю БД;

- если водитель перезапустился без стабильного `transactional.id`, у него может быть новый producer identity;

- если бизнес-ключ генерируется в consumer-е случайно, это не печать, а новая наклейка при каждой попытке;

- если бухгалтерия хранит печати только в Redis с коротким TTL, replay старого события может пройти как новое;

- если операция не имеет естественного business key, идемпотентность нужно проектировать в протоколе, а не «добавить потом».

> [!danger]

> Главная мысль: Kafka idempotent producer защищает **запись в Kafka**, а idempotent consumer защищает **бизнес-эффект**. Это разные уровни, и их нельзя подменять друг другом.

---

## Как это работает внутри

Kafka idempotency состоит из трёх разных уровней:

| Уровень                | Что дедуплицирует                                              | Где хранится состояние                                            | Что не покрывает                                                           |
| ---------------------- | -------------------------------------------------------------- | ----------------------------------------------------------------- | -------------------------------------------------------------------------- |
| Idempotent producer    | Повторные produce requests от одного producer session          | Broker state по `producerId` и sequence number                    | Consumer side effects, рестарт без transactional identity, внешние системы |
| Transactional producer | Атомарную запись в несколько partitions и offsets внутри Kafka | Transaction coordinator, transaction log, producer epoch          | Внешнюю БД/HTTP без отдельной стратегии                                    |
| Idempotent consumer    | Повторное применение бизнес-операции                           | DB unique constraint, inbox table, idempotency table, state store | Ошибочный business key, TTL/replay, неатомарные side effects               |

---

### Producer idempotency

Producer idempotency включается настройкой `enable.idempotence=true`. При этом Kafka producer и broker используют:

- `producerId` (`PID`) — идентификатор producer session;

- `epoch` — поколение producer-а, важно для fencing в транзакционных сценариях;

- `sequenceNumber` — монотонный номер записи для каждой topic-partition;

- проверку на broker-е: следующий sequence number должен быть ожидаемым.

```mermaid

sequenceDiagram

  participant App as Producer App

  participant P as Kafka Producer

  participant B as Broker Leader

  participant Log as Partition Log

  App->>P: send(record A)

  P->>B: ProduceRequest PID=7 seq=10

  B->>Log: append seq=10

  B--xP: ack lost / timeout

  P->>B: retry ProduceRequest PID=7 seq=10

  B->>B: seq=10 already appended

  B-->>P: duplicate accepted/ignored safely

  P-->>App: send success

```

Если producer отправил batch, broker помнит последний sequence number для пары `PID + topic-partition`. Повтор с тем же sequence воспринимается как duplicate. Sequence выше ожидаемого означает потерю порядка или пропущенную запись и обычно приводит к fatal error для producer-а.

Минимальный producer config для надёжной producer-side идемпотентности:

```properties

spring.kafka.producer.acks=all

spring.kafka.producer.properties.enable.idempotence=true

spring.kafka.producer.properties.retries=2147483647

spring.kafka.producer.properties.max.in.flight.requests.per.connection=5

spring.kafka.producer.properties.delivery.timeout.ms=120000

```

| Настройка                                    | Зачем нужна                                     | Senior-нюанс                                                                       |
| -------------------------------------------- | ----------------------------------------------- | ---------------------------------------------------------------------------------- |
| `enable.idempotence=true`                    | Дедуп producer retry                            | Не делает consumer идемпотентным                                                   |
| `acks=all`                                   | Ждать подтверждение от in-sync replicas         | Работает вместе с `min.insync.replicas` на broker/topic                            |
| `retries > 0`                                | Разрешить producer повторять transient failures | Без retry idempotency почти нечего дедуплицировать                                 |
| `max.in.flight.requests.per.connection <= 5` | Ограничить параллельные unacked requests        | При idempotence порядок сохраняется для допустимых значений                        |
| `delivery.timeout.ms`                        | Верхний предел времени доставки                 | Слишком большой timeout маскирует проблемы, слишком маленький даёт ложные failures |

> [!important]

> Idempotent producer гарантирует отсутствие дублей **в рамках producer session и конкретной topic-partition**. Он не гарантирует, что один и тот же бизнес-event не будет сгенерирован приложением дважды.

---

### Почему producer idempotency не равна business idempotency

Пример: REST API получил запрос `POST /payments/123/capture`. Сервис отправил event в Kafka, но клиент получил timeout и повторил HTTP-запрос. С точки зрения Kafka это две разные отправки, возможно с разными sequence numbers. Idempotent producer честно запишет обе, потому что это не retry одного produce request, а две бизнес-команды.

```mermaid

flowchart TD

  A[Client sends capture payment] --> B[Service creates event payment-captured]

  B --> C[Kafka producer send seq=10]

  C --> D[Kafka log append]

  A2[Client retries same HTTP request] --> B2[Service creates new event payment-captured]

  B2 --> C2[Kafka producer send seq=11]

  C2 --> D2[Kafka log append again]

```

Решение — idempotency key на уровне бизнес-операции:

- `paymentId + operationType`, например `pay_123:capture`;

- client-generated idempotency key для command API;

- domain event id, созданный до первой попытки и переиспользуемый при retry;

- unique constraint в БД;

- outbox table с уникальным event id.

---

### Consumer idempotency

Consumer idempotency нужна, потому что Kafka consumer обычно работает в at-least-once режиме:

1. consumer прочитал сообщение;

2. применил side effect в БД;

3. упал до commit offset;

4. после restart Kafka отдаёт сообщение снова;

5. side effect повторяется, если нет dedup.

```mermaid

sequenceDiagram

  participant K as Kafka

  participant C as Consumer

  participant DB as Database

  K-->>C: record eventId=e-42 offset=100

  C->>DB: INSERT business effect

  DB-->>C: commit ok

  C--xK: crash before offset commit

  K-->>C: redeliver offset=100

  C->>DB: try INSERT again

  DB-->>C: unique violation / already processed

  C->>K: commit offset safely

```

Базовый паттерн — **processed messages table** или **inbox table**:

```sql

CREATE TABLE processed_kafka_messages (

    consumer_name text NOT NULL,

    message_id text NOT NULL,

    processed_at timestamptz NOT NULL DEFAULT now(),

    topic text NOT NULL,

    partition_id int NOT NULL,

    offset_id bigint NOT NULL,

    PRIMARY KEY (consumer_name, message_id)

);

```

Минимальный Spring/JDBC пример:

```java

package demo.kafka;



import java.math.BigDecimal;

import org.springframework.dao.DuplicateKeyException;

import org.springframework.jdbc.core.JdbcTemplate;

import org.springframework.kafka.annotation.KafkaListener;

import org.springframework.kafka.support.Acknowledgment;

import org.springframework.stereotype.Component;

import org.springframework.transaction.annotation.Transactional;



@Component

public class PaymentEventConsumer {

    private final JdbcTemplate jdbcTemplate;



    public PaymentEventConsumer(JdbcTemplate jdbcTemplate) {

        this.jdbcTemplate = jdbcTemplate;

    }



    @KafkaListener(topics = "payments", groupId = "billing-service")

    @Transactional

    public void onMessage(PaymentCaptured event, Acknowledgment ack) {

        boolean firstTime = markProcessed("billing-service", event.eventId());

        if (!firstTime) {

            ack.acknowledge();

            return;

        }



        jdbcTemplate.update(

            "UPDATE accounts SET captured_amount = captured_amount + ? WHERE account_id = ?",

            event.amount(), event.accountId()

        );



        ack.acknowledge();

    }



    private boolean markProcessed(String consumerName, String eventId) {

        try {

            jdbcTemplate.update(

                "INSERT INTO processed_kafka_messages(consumer_name, message_id, topic, partition_id, offset_id) VALUES (?, ?, ?, ?, ?)",

                consumerName, eventId, "payments", 0, -1

            );

            return true;

        } catch (DuplicateKeyException duplicate) {

            return false;

        }

    }

}



record PaymentCaptured(String eventId, String accountId, BigDecimal amount) {

}

```

> [!warning]

> В production `ack.acknowledge()` должен соответствовать выбранному ack mode и transaction strategy. Если DB transaction commit и offset commit не согласованы, можно получить либо дубли, либо потерю обработки.

---

### Business key vs technical key

| Ключ                   | Пример                             | Плюсы                                  | Минусы                                                        | Когда использовать           |
| ---------------------- | ---------------------------------- | -------------------------------------- | ------------------------------------------------------------- | ---------------------------- |
| Business operation key | `paymentId:capture`                | Стабилен при retry/replay              | Нужно хорошо понимать домен                                   | Деньги, заказы, статусы      |
| Event id               | `eventId=uuid-created-by-producer` | Удобен для outbox/inbox                | Если producer создаст новый id при retry, dedup не сработает  | Event-driven systems         |
| Command id             | `idempotency-key` из HTTP header   | Хорош для API retry                    | Нужно хранить результат и конфликт параметров                 | Command API                  |
| Topic-partition-offset | `orders-3-81277`                   | Уникален для физической записи         | Не дедуплицирует один бизнес-event в разных offsets/topics    | Audit, технический replay    |
| Payload hash           | `sha256(payload)`                  | Можно добавить без изменения протокола | Ломается на эквивалентных payload, schema changes, timestamps | Только как временный костыль |

Senior-позиция: **лучший idempotency key почти всегда доменный**. Технические ключи полезны, но они редко выражают бизнес-инвариант.

---

### Inbox pattern

Inbox pattern сохраняет входящее событие и факт обработки в одной БД-транзакции с бизнес-изменением.

```mermaid

flowchart TD

  A[Kafka record] --> B[Consumer starts DB transaction]

  B --> C[INSERT inbox event_id unique]

  C -->|duplicate| D[Skip business effect]

  C -->|inserted| E[Apply business changes]

  E --> F[Commit DB transaction]

  F --> G[Commit Kafka offset]

```

Пример PostgreSQL через `ON CONFLICT DO NOTHING`:

```java

package demo.kafka;



import org.springframework.jdbc.core.JdbcTemplate;

import org.springframework.stereotype.Repository;



@Repository

public class InboxRepository {

    private final JdbcTemplate jdbcTemplate;



    public InboxRepository(JdbcTemplate jdbcTemplate) {

        this.jdbcTemplate = jdbcTemplate;

    }



    public boolean tryStartProcessing(String consumerName, String messageId) {

        Integer inserted = jdbcTemplate.queryForObject(

            """

            INSERT INTO inbox_message(consumer_name, message_id, status)

            VALUES (?, ?, 'PROCESSING')

            ON CONFLICT (consumer_name, message_id) DO NOTHING

            RETURNING 1

            """,

            Integer.class,

            consumerName,

            messageId

        );

        return inserted != null;

    }

}

```

Более переносимый вариант без `RETURNING`:

```java

package demo.kafka;



import org.springframework.jdbc.core.JdbcTemplate;

import org.springframework.stereotype.Repository;



@Repository

public class PortableInboxRepository {

    private final JdbcTemplate jdbcTemplate;



    public PortableInboxRepository(JdbcTemplate jdbcTemplate) {

        this.jdbcTemplate = jdbcTemplate;

    }



    public boolean tryMarkProcessed(String consumerName, String messageId) {

        int rows = jdbcTemplate.update(

            """

            INSERT INTO inbox_message(consumer_name, message_id, status)

            VALUES (?, ?, 'PROCESSED')

            ON CONFLICT (consumer_name, message_id) DO NOTHING

            """,

            consumerName,

            messageId

        );

        return rows == 1;

    }

}

```

Таблица inbox:

```sql

CREATE TABLE inbox_message (

    consumer_name text NOT NULL,

    message_id text NOT NULL,

    status text NOT NULL,

    created_at timestamptz NOT NULL DEFAULT now(),

    processed_at timestamptz,

    payload jsonb,

    PRIMARY KEY (consumer_name, message_id)

);

```

---

### Outbox + idempotent consumer

Transactional Outbox решает producer-side проблему между БД и Kafka: сначала бизнес-изменение и event пишутся в одну БД-транзакцию, потом relay публикует event в Kafka. Consumer всё равно должен быть идемпотентным.

```mermaid

flowchart LR

  A[Command] --> B[DB transaction]

  B --> C[Update aggregate]

  B --> D[Insert outbox event with event_id]

  D --> E[Outbox relay]

  E --> F[Kafka topic]

  F --> G[Idempotent consumer inbox]

  G --> H[Business effect]

```

| Паттерн                    | Что защищает                                | Что не защищает                                     |
| -------------------------- | ------------------------------------------- | --------------------------------------------------- |
| Idempotent Producer        | Дубли при producer retry в Kafka            | Дубли business command и consumer side effects      |
| Transactional Outbox       | Потерю event между DB commit и Kafka send   | Повторную доставку event consumer-у                 |
| Inbox / Processed Messages | Повторную обработку event consumer-ом       | Ошибочный event id или неидемпотентный внешний HTTP |
| Kafka Transactions         | Atomic consume-process-produce внутри Kafka | DB/HTTP side effects без отдельной coordination     |

---

### Kafka transactions и idempotency

Kafka transactions расширяют producer idempotency. Они позволяют:

- атомарно писать в несколько topic-partitions;

- атомарно коммитить consumer offsets вместе с output records;

- fencing-ом убивать старый producer instance с тем же `transactional.id`;

- downstream consumer-ам читать только committed records через `isolation.level=read_committed`.

Но Kafka transactions не делают внешнюю БД частью Kafka transaction.

```mermaid

sequenceDiagram

  participant C as Consumer

  participant P as Transactional Producer

  participant K as Kafka

  C->>K: poll input records

  P->>K: beginTransaction

  P->>K: send output records

  P->>K: sendOffsetsToTransaction

  P->>K: commitTransaction

  K-->>C: offsets and output visible atomically

```

Spring Kafka EOS в read-process-write сценарии:

```properties

spring.kafka.producer.transaction-id-prefix=orders-tx-

spring.kafka.consumer.properties.isolation.level=read_committed

spring.kafka.listener.ack-mode=record

```

```java

package demo.kafka;



import org.springframework.kafka.annotation.KafkaListener;

import org.springframework.kafka.core.KafkaTemplate;

import org.springframework.stereotype.Component;



@Component

public class OrderProjectionProcessor {

    private final KafkaTemplate<String, OrderProjection> kafkaTemplate;



    public OrderProjectionProcessor(KafkaTemplate<String, OrderProjection> kafkaTemplate) {

        this.kafkaTemplate = kafkaTemplate;

    }



    @KafkaListener(topics = "orders.raw", groupId = "order-projection")

    public void process(OrderCreated event) {

        OrderProjection projection = new OrderProjection(event.orderId(), event.customerId());

        kafkaTemplate.send("orders.projected", event.orderId(), projection);

    }

}



record OrderCreated(String eventId, String orderId, String customerId) {

}



record OrderProjection(String orderId, String customerId) {

}

```

> [!important]

> В Spring Kafka transactions дают EOS для Kafka-to-Kafka pipeline. Если внутри listener-а есть запись в PostgreSQL, Redis, HTTP или S3, нужна отдельная идемпотентность и стратегия согласования.

---

## Senior answer (30-60 секунд на собесе)

Kafka idempotency — это набор механизмов, которые предотвращают повторный эффект при retry и redelivery. На producer side `enable.idempotence=true` использует producer id и sequence numbers per partition, чтобы broker мог отбросить повторный produce request; для этого нужны совместимые `acks=all`, `retries > 0` и ограниченный `max.in.flight`.

В production этого недостаточно, потому что consumer может обработать сообщение, упасть до offset commit и получить его снова. Поэтому business idempotency обычно строится через event id / operation id, unique constraint, inbox table, outbox и атомарную DB transaction с бизнес-изменением.

Ломается это на случайных idempotency keys, dedup только в памяти/Redis без durable store, commit offset до commit БД, неверный `transactional.id`, belief в “Kafka exactly-once решит всё” и side effects во внешние системы без идемпотентного API. Trade-off: идемпотентность добавляет storage, индексы, retention и сложность replay, но без неё at-least-once messaging превращается в дубли заказов, платежей и уведомлений. Не стоит усложнять EOS-транзакциями telemetry и некритичные события, где достаточно at-least-once или at-most-once.

---

## Production case

Симптом: после network incident billing-service начал иногда дважды начислять бонусы за один заказ. В Kafka lag был небольшой, producer errors почти отсутствовали, `enable.idempotence=true` был включён. Команда сначала решила, что Kafka «присылает дубли несмотря на exactly-once».

Реальная цепочка:

1. `order-service` публиковал `OrderPaid` event в Kafka.

2. `billing-service` читал event.

3. Consumer начислял бонусы в PostgreSQL.

4. После DB commit pod иногда падал до Kafka offset commit.

5. После restart consumer получал тот же offset снова.

6. Начисление выполнялось повторно.

Код до фикса:

```java

package demo.billing;



import org.springframework.kafka.annotation.KafkaListener;

import org.springframework.stereotype.Component;

import org.springframework.transaction.annotation.Transactional;



@Component

public class BonusConsumer {

    private final BonusService bonusService;



    public BonusConsumer(BonusService bonusService) {

        this.bonusService = bonusService;

    }



    @KafkaListener(topics = "orders.paid", groupId = "billing")

    @Transactional

    public void onOrderPaid(OrderPaid event) {

        bonusService.addBonus(event.customerId(), event.amount());

    }

}



record OrderPaid(String eventId, String orderId, String customerId, int amount) {

}

```

Почему это сломалось: `@Transactional` защищал только PostgreSQL transaction, но Kafka offset commit был отдельным действием. После commit БД и до commit offset есть окно повторной доставки.

Проверяли так:

- включили consumer logs по partition/offset/eventId;

- нашли одинаковые `eventId` с разными timestamp обработки;

- проверили `__consumer_offsets` и deployment restart events;

- посмотрели, что в таблице бонусов нет unique constraint на `eventId`;

- воспроизвели падение через `kill -9` после DB commit в тестовом окружении.

Фикс:

1. Добавили `event_id` в таблицу начислений.

2. Добавили unique constraint на `(consumer_name, event_id)` в inbox.

3. В одной DB transaction сначала вставляем inbox marker, потом применяем бизнес-изменение.

4. Duplicate key трактуем как успешную уже выполненную обработку.

5. Offset commit делаем после успешного завершения обработки.

```sql

CREATE TABLE billing_inbox (

    consumer_name text NOT NULL,

    event_id text NOT NULL,

    order_id text NOT NULL,

    processed_at timestamptz NOT NULL DEFAULT now(),

    PRIMARY KEY (consumer_name, event_id)

);



CREATE TABLE customer_bonus (

    customer_id text PRIMARY KEY,

    points int NOT NULL DEFAULT 0

);

```

```java

package demo.billing;



import org.springframework.dao.DuplicateKeyException;

import org.springframework.jdbc.core.JdbcTemplate;

import org.springframework.kafka.annotation.KafkaListener;

import org.springframework.stereotype.Component;

import org.springframework.transaction.annotation.Transactional;



@Component

public class IdempotentBonusConsumer {

    private static final String CONSUMER = "billing-bonus-consumer";

    private final JdbcTemplate jdbcTemplate;



    public IdempotentBonusConsumer(JdbcTemplate jdbcTemplate) {

        this.jdbcTemplate = jdbcTemplate;

    }



    @KafkaListener(topics = "orders.paid", groupId = "billing")

    @Transactional

    public void onOrderPaid(OrderPaid event) {

        if (!tryInsertInbox(event)) {

            return;

        }



        jdbcTemplate.update(

            """

            INSERT INTO customer_bonus(customer_id, points)

            VALUES (?, ?)

            ON CONFLICT (customer_id)

            DO UPDATE SET points = customer_bonus.points + EXCLUDED.points

            """,

            event.customerId(), event.amount()

        );

    }



    private boolean tryInsertInbox(OrderPaid event) {

        try {

            jdbcTemplate.update(

                "INSERT INTO billing_inbox(consumer_name, event_id, order_id) VALUES (?, ?, ?)",

                CONSUMER, event.eventId(), event.orderId()

            );

            return true;

        } catch (DuplicateKeyException duplicate) {

            return false;

        }

    }

}



record OrderPaid(String eventId, String orderId, String customerId, int amount) {

}

```

Как предотвратили повтор:

- добавили integration test с Testcontainers: «DB commit ok, offset not committed, message redelivered»;

- добавили метрику `billing.duplicate_events_total`;

- добавили алерт на всплеск duplicate inbox conflicts;

- договорились, что каждый consumer с side effect обязан иметь idempotency strategy;

- в контракт события добавили обязательное поле `eventId` и `occurredAt`;

- outbox relay стал публиковать стабильный event id из БД, а не генерировать UUID на каждой попытке send.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **Idempotent producer не решает consumer duplicates.**

   Он защищает Kafka log от duplicate produce retry, но не защищает БД от повторного consumer side effect.

2. **Exactly-once в Kafka имеет границы.**

   Kafka EOS хорошо работает для consume-process-produce внутри Kafka. Как только появляется PostgreSQL, HTTP, S3, email или платежный шлюз, нужна идемпотентность на этой границе.

3. **Business idempotency key должен быть стабильным.**

   `UUID.randomUUID()` в consumer-е, timestamp, offset или payload hash часто не выражают бизнес-операцию. Для платежа ключом обычно должен быть `paymentId + operation`, а не Kafka offset.

4. **Dedup должен быть атомарен с бизнес-изменением.**

   Если сначала сделал бизнес-изменение, потом записал `processed_message`, crash между ними даст дубль. Если сначала записал marker, потом упал до бизнес-изменения и считаешь duplicate как success, можно потерять обработку. Нужна одна DB transaction или status machine.

5. **`transactional.id` — это identity и fencing, а не просто строка.**

   Один `transactional.id` на несколько живых instances приведёт к fencing. Случайный `transactional.id` на restart ломает смысл восстановления transaction state.

6. **Consumer group rebalance усиливает требования к идемпотентности.**

   Revoke partition может произойти после обработки, но до commit. Новый owner partition получит сообщение снова.

7. **Retention dedup-хранилища должен соответствовать replay policy.**

   Если inbox хранится 7 дней, а бизнес позволяет replay за 90 дней, то старые события могут повторно примениться.

---

## Типичные ошибки и антипаттерны

### 1. Верить, что `enable.idempotence=true` даёт end-to-end exactly-once

Плохо:

```properties

spring.kafka.producer.properties.enable.idempotence=true

```

И после этого consumer без dedup:

```java

@KafkaListener(topics = "payments", groupId = "accounting")

void onPayment(PaymentCaptured event) {

    paymentGateway.capture(event.paymentId());

}

```

Почему плохо: producer idempotency не знает, был ли уже вызван `paymentGateway.capture`. При redelivery consumer вызовет gateway снова.

Лучше: gateway call должен принимать idempotency key, а локальная система должна хранить попытку/результат.

```java

@KafkaListener(topics = "payments", groupId = "accounting")

void onPayment(PaymentCaptured event) {

    paymentGateway.capture(event.paymentId(), event.eventId());

}

```

---

### 2. Генерировать idempotency key в consumer-е

Плохо:

```java

String idempotencyKey = java.util.UUID.randomUUID().toString();

externalClient.call(event.payload(), idempotencyKey);

```

Почему плохо: при каждой повторной обработке будет новый key. Внешняя система увидит новую операцию.

Лучше:

```java

String idempotencyKey = event.eventId();

externalClient.call(event.payload(), idempotencyKey);

```

---

### 3. Dedup только в памяти

Плохо:

```java

private final java.util.Set<String> processed = java.util.concurrent.ConcurrentHashMap.newKeySet();



@KafkaListener(topics = "orders")

void handle(OrderEvent event) {

    if (!processed.add(event.eventId())) {

        return;

    }

    applyBusinessEffect(event);

}

```

Почему плохо: после restart память пустая. При horizontal scaling каждый pod имеет свой set. После rebalance другой instance не знает старые ids.

Лучше: durable storage с unique constraint.

---

### 4. Redis dedup без понимания TTL

Плохо:

```java

Boolean first = redisTemplate.opsForValue()

    .setIfAbsent("event:" + event.eventId(), "1", java.time.Duration.ofHours(1));

```

Почему плохо: replay через день пройдет как новое событие. Redis eviction тоже может удалить ключ. Redis подходит для performance optimization, но не всегда как source of truth для критичных денег/заказов.

---

### 5. Offset commit до бизнес-обработки

Плохо:

```java

@KafkaListener(topics = "orders")

void handle(OrderEvent event, Acknowledgment ack) {

    ack.acknowledge();

    orderService.process(event);

}

```

Почему плохо: если service упадёт после ack, сообщение потеряно для этой consumer group.

---

### 6. Marker и бизнес-изменение в разных транзакциях

Плохо:

```java

void handle(OrderEvent event) {

    inbox.markProcessed(event.eventId());

    orderService.apply(event);

}

```

Почему плохо: если `markProcessed` commit-нулся, а `apply` упал, повтор будет пропущен как duplicate. Нужна одна transaction или статус `PROCESSING/PROCESSED` с recovery.

---

### 7. Один `transactional.id` на все replicas

Плохо:

```properties

spring.kafka.producer.transaction-id-prefix=orders-tx

```

Если несколько instances получают одинаковые transactional ids без уникального suffix/пула, они могут fencing-овать друг друга.

Лучше: transaction id prefix должен приводить к уникальным producer transactional ids на instance/thread/cache producer, а lifecycle должен быть понятен.

---

### 8. Использовать topic-partition-offset как бизнес-id

```java

String dedupKey = record.topic() + ":" + record.partition() + ":" + record.offset();

```

Это дедуплицирует конкретную физическую запись Kafka. Но если тот же бизнес-event попал в другой topic или был переиздан при migration/replay, key будет другим. Для audit это нормально, для платежей — часто нет.

---

## Практика руками

1. **Доказать producer retry dedup.**

   Подними Kafka через Testcontainers. Producer с `enable.idempotence=true`, `acks=all`, `retries>0`. Искусственно вызови retry через короткий timeout/temporary broker pause. Проверяемый результат: в topic нет дублей от retry одного produce request.

2. **Сломать consumer без inbox.**

   Напиши consumer, который пишет в PostgreSQL и падает после DB commit до offset commit. Перезапусти consumer. Проверяемый результат: бизнес-строка применена дважды.

3. **Починить через unique constraint.**

   Добавь `inbox_message(consumer_name, event_id)` с primary key. Обработку и inbox insert заверни в одну DB transaction. Проверяемый результат: повторная доставка не меняет бизнес-результат.

4. **Проверить Redis TTL риск.**

   Сделай dedup через Redis с TTL 5 секунд, обработай event, дождись TTL, переиграй тот же event. Проверяемый результат: событие применилось снова.

5. **Сравнить technical и business key.**

   Запиши один и тот же `eventId` в два разных topic/partition как часть replay migration. Dedup по offset пропустит оба, dedup по eventId — второй остановит.

6. **Проверить transaction id fencing.**

   Запусти два producer-а с одинаковым `transactional.id`. Проверяемый результат: один producer будет fenced при попытке продолжать transaction.

7. **Метрики duplicate rate.**

   Добавь Micrometer counter на duplicate inbox conflict. Прогони redelivery test. Проверяемый результат: dashboard показывает controlled duplicates, а не скрывает их.

---

## Interview questions

1. Что означает идемпотентность в Kafka и почему это не то же самое, что exactly-once?

2. Как работает idempotent producer внутри Kafka?

3. Какие настройки producer-а связаны с `enable.idempotence=true`?

4. Почему `acks=all` важен для надёжной producer delivery?

5. Что произойдёт при retry producer-а без idempotence?

6. Почему `max.in.flight.requests.per.connection` влияет на ordering?

7. Что такое producer id, epoch и sequence number?

8. Почему idempotent producer обычно ограничен producer session?

9. Что добавляет `transactional.id` поверх обычной producer idempotency?

10. Что такое fencing zombie producer?

11. Как Kafka transactions связаны с idempotent producer?

12. Что делает `sendOffsetsToTransaction()`?

13. Почему consumer read-process-write внутри Kafka может быть EOS, а запись в PostgreSQL — нет?

14. Чем `read_committed` отличается от `read_uncommitted`?

15. Что consumer увидит при aborted Kafka transaction?

16. Почему consumer code может выполниться больше одного раза даже при Kafka EOS?

17. Где возникает окно дубля между DB commit и offset commit?

18. Почему commit offset до обработки даёт at-most-once?

19. Почему commit offset после обработки даёт at-least-once?

20. Что такое idempotent consumer pattern?

21. Как спроектировать таблицу `processed_messages`?

22. Почему unique constraint лучше, чем предварительный `SELECT`?

23. Какие race conditions есть при `SELECT then INSERT`?

24. Что хранить в idempotency key для платежа?

25. Почему `topic-partition-offset` не всегда хороший idempotency key?

26. Когда payload hash может быть опасным dedup key?

27. Что делать, если producer не присылает eventId?

28. Как idempotency связана с Transactional Outbox?

29. Почему outbox не отменяет inbox у consumer-а?

30. Какую retention policy выбрать для inbox table?

31. Что будет при replay событий старше retention dedup table?

32. Как мониторить duplicate events?

33. Какие метрики producer idempotency полезны?

34. Как consumer rebalance может привести к дублю?

35. Как `max.poll.interval.ms` связан с повторной обработкой?

36. Почему external HTTP side effect требует отдельный idempotency key?

37. Как проектировать идемпотентность для email/SMS уведомлений?

38. Как сделать идемпотентным начисление бонусов?

39. Как сделать идемпотентным изменение статуса заказа?

40. Почему операция `set status = PAID` идемпотентнее, чем `balance += amount`?

41. Когда можно использовать Redis для dedup?

42. Почему Redis-only dedup рискован для финансовых операций?

43. Как тестировать идемпотентность через Testcontainers?

44. Как воспроизвести crash после DB commit до offset commit?

45. Как DLT/retry topics влияют на idempotency?

46. Почему random `transactional.id` на каждый restart — плохая идея?

47. Почему одинаковый `transactional.id` у нескольких replicas — плохая идея?

48. Как объяснить product manager-у, почему “ровно один раз” дорого и условно?

49. Как выбрать между Kafka transactions и outbox/inbox?

50. На каком уровне ты бы защищал money movement: Kafka EOS, DB unique constraint, external idempotency key или всё вместе?

---

## Шпаргалка на 30 секунд

- `enable.idempotence=true` защищает producer retry от дублей в Kafka log.

- Producer idempotency работает через `producerId + sequenceNumber` per topic-partition.

- Для неё нужны совместимые `acks=all`, `retries > 0`, `max.in.flight <= 5`.

- Consumer всё равно может получить сообщение повторно после crash/rebalance до offset commit.

- Business idempotency = стабильный domain key + durable unique constraint/inbox + атомарность с business effect.

- Kafka EOS покрывает Kafka-to-Kafka pipeline, но не магически покрывает PostgreSQL/HTTP/payment gateway.

- Offset — технический id записи, не всегда business id операции.

- Redis/in-memory dedup — не source of truth для критичных операций.

---

## Что почитать дальше

| Источник | Почему читать |
|---|---|
| [Apache Kafka Producer Configs — `enable.idempotence`, `acks`, `retries`, `max.in.flight`](https://kafka.apache.org/documentation/#producerconfigs_enable.idempotence) | Официальная точка по настройкам producer idempotency |
| [Apache Kafka KIP-98 — Exactly Once Delivery and Transactional Messaging](https://cwiki.apache.org/confluence/display/KAFKA/KIP-98+-+Exactly+Once+Delivery+and+Transactional+Messaging) | Лучшее объяснение PID, sequence numbers, transactional id, coordinator и fencing |
| [Confluent Docs — Message Delivery Guarantees](https://docs.confluent.io/kafka/design/delivery-semantics.html) | Хорошо разделяет at-most-once, at-least-once, exactly-once и consumer offsets |
| [Spring Kafka — Exactly Once Semantics](https://docs.spring.io/spring-kafka/reference/kafka/exactly-once.html) | Что именно Spring Kafka делает с transactions, listener container и offsets |
| [Microservices.io — Idempotent Consumer Pattern](https://microservices.io/patterns/communication-style/idempotent-consumer.html) | Классический паттерн processed messages/inbox для consumer-side dedup |
| [Habr — Как Kafka стала былью](https://habr.com/ru/companies/tbank/articles/481784/) | Русскоязычный production-friendly материал про producer guarantees и exactly once |
| [Habr — Семантика exactly-once в Apache Kafka](https://habr.com/ru/companies/badoo/articles/333046/) | Старый, но полезный перевод/разбор идеи EOS, идемпотентности и атомарности |
| [YouTube — Kafka Exactly Once Semantics with Matthias J. Sax](https://www.youtube.com/watch?v=twgbAL_EaQw) | Глубокое объяснение EOS от Kafka Streams committer-level эксперта |
| [YouTube — Idempotent Producer in Apache Kafka](https://www.youtube.com/watch?v=_9et90BCRnc) | Практичный визуальный разбор producer idempotency |
| [YouTube — Transactions in Action: the Story of Exactly Once in Apache Kafka](https://www.youtube.com/watch?v=OiOdjmW3We8) | Хороший talk про эволюцию Kafka transactions и идемпотентности |

---

## Недостающие смежные темы

- [[08_Integration_Kafka_Redis/Kafka Delivery Semantics|Kafka Delivery Semantics]] — базовая карта at-most-once / at-least-once / EOS.

- Kafka Transactions — нужен отдельный глубокий разбор transaction coordinator, fencing и `sendOffsetsToTransaction`.

- [[08_Integration_Kafka_Redis/Outbox Pattern|Transactional Outbox]] — основной production-паттерн для atomic DB update + event publish.

- Inbox Pattern — отдельная заметка нужна, если много consumer-side side effects.

- Spring Kafka Error Handling — retry topics, DLT, backoff и redelivery напрямую влияют на идемпотентность.

- [[08_Integration_Kafka_Redis/Kafka Partitions and Consumer Groups|Kafka Consumer Groups]] — rebalance и offset ownership объясняют, почему дубли нормальны.

- Database Constraints — unique constraints и isolation levels являются основой durable dedup.

- Observability for Kafka — duplicate rate, rebalance rate, retry rate, lag и DLQ metrics нужно видеть в production.
