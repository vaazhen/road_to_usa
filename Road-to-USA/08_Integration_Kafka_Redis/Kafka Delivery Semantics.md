---
type: skill
area: Integration
level: senior
status: weak
current_score: 2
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

# Kafka Delivery Semantics

## TL;DR

Kafka delivery semantics — это не магическая настройка `exactly-once=true`, а договор между producer, broker, consumer, offset commit и внешними side effects.

На практике Senior должен различать **delivery to Kafka**, **processing effect** и **end-to-end business effect**: Kafka может убрать дубли при producer retry и дать транзакционный consume-process-produce внутри Kafka, но запись в БД, HTTP-вызов или списание денег всё равно требуют идемпотентности, outbox/inbox или общей транзакционной стратегии.

Версия в этой заметке: Apache Kafka current line 3.x/4.x, Spring for Apache Kafka 3.x/4.x, Java 21+. В Kafka 3.0+ idempotent producer включён по умолчанию при совместимых настройках, но это не отменяет проектирование consumer idempotency.

---

## Mental model

Представь склад с конвейером, журналом приёмки и бухгалтерией.

Producer — это грузовик, который привозит коробки на склад. Broker — склад, который записывает коробку в журнал. Consumer — кладовщик, который берёт коробку и делает внешнее действие: кладёт товар на полку, списывает деньги, создаёт заказ в БД.

`acks=all` означает: грузовик уезжает только когда старший склада подтвердил, что коробка записана не только у него, но и у достаточного числа копий журнала. `retry` означает: если грузовик не услышал ответ, он привезёт коробку ещё раз. Idempotent producer — это штрихкод на коробке: склад понимает, что повторная коробка с тем же номером уже была записана, и не кладёт дубль в журнал.

Offset commit — это подпись кладовщика: «я обработал коробки до этого номера». Если он подпишет до обработки — можно потерять работу. Если обработает, но не подпишет — после падения сделает работу ещё раз.

Где метафора ломается так же, как реальная Kafka:

- склад может гарантировать порядок и отсутствие дублей в **своём журнале**, но не знает, списал ли банк деньги два раза;

- подпись offset и запись в внешнюю БД — две разные бухгалтерии, их нельзя атомарно связать обычным Kafka commit;

- если грузовик сменил номер `transactional.id`, склад уже не может отличить старого «зомби»-водителя от нового;

- если кладовщик делает HTTP-звонок поставщику, Kafka не может откатить этот звонок;

- `exactly-once semantics` — это не «сообщение физически прочитали один раз», а «итоговый эффект обработки не задублировался в заданных границах».

---

## Как это работает внутри

Kafka delivery semantics складывается из пяти независимых механизмов:

1. producer acknowledgment;

2. producer retry;

3. idempotent producer;

4. consumer offset commit;

5. transactions.

Если Senior не разделяет эти слои, он обычно переоценивает `exactly-once` и недооценивает дубликаты на consumer side.

---

### Карта гарантий

| Семантика               | Что обещает                                   | Как обычно достигается                                                | Что может пойти не так                    | Где использовать                                       |
| ----------------------- | --------------------------------------------- | --------------------------------------------------------------------- | ----------------------------------------- | ------------------------------------------------------ |
| At-most-once            | Сообщение обработается 0 или 1 раз            | Commit offset до обработки или producer без retry                     | Потеря сообщений                          | Метрики, telemetry, некритичные события                |
| At-least-once           | Сообщение обработается 1 или больше раз       | Обработка до commit offset, retries включены                          | Дубликаты                                 | Большинство backend-систем при наличии идемпотентности |
| Effectively-once        | Business effect произойдёт один раз           | At-least-once + idempotent consumer / inbox / unique key              | Ошибки в idempotency key, TTL, ordering   | Заказы, платежные статусы, начисления                  |
| Kafka EOS               | Consume-process-produce внутри Kafka атомарен | Idempotent producer + transactions + committed offsets in transaction | Не покрывает внешнюю БД/HTTP side effects | Stream processing, Kafka-to-Kafka pipelines            |
| End-to-end exactly-once | Вся бизнес-цепочка без дублей и потерь        | Обычно недостижимо без сильных ограничений                            | Distributed transaction illusion          | Лучше проектировать как at-least-once + idempotency    |

> [!important]

> Для собеса формулировка должна быть точной: **Kafka exactly-once semantics не означает, что consumer code физически выполнится один раз**. Это означает, что в поддерживаемом Kafka сценарии итоговые записи и offset commit могут быть зафиксированы атомарно, а producer retries не создают дублей в log.

---

### Producer write path

```mermaid

sequenceDiagram

  participant App as Producer App

  participant P as Kafka Producer

  participant L as Partition Leader

  participant F as Followers ISR

  participant Log as Partition Log

  App->>P: send(record)

  P->>P: assign partition + batch

  P->>L: ProduceRequest

  L->>Log: append record

  L->>F: replicate to ISR

  F-->>L: replication ack

  L-->>P: ack/error/timeout

  P-->>App: callback/future complete

```

Producer delivery зависит от нескольких настроек:

| Настройка                               | Для чего                                            | Senior-нюанс                                                   |
| --------------------------------------- | --------------------------------------------------- | -------------------------------------------------------------- |
| `acks=0`                                | Не ждать broker ack                                 | Максимум throughput, минимум гарантий                          |
| `acks=1`                                | Ждать только leader                                 | Leader crash до replication может потерять acknowledged record |
| `acks=all` / `-1`                       | Ждать all in-sync replicas по `min.insync.replicas` | Базовая настройка для durability                               |
| `retries`                               | Повторить transient failure                         | Без idempotence retry может создать дубликат                   |
| `enable.idempotence=true`               | Убрать дубли producer retry                         | Требует совместимые `acks`, `retries`, `max.in.flight`         |
| `max.in.flight.requests.per.connection` | Сколько batch-ей одновременно в полёте              | Без idempotence может нарушить порядок при retry               |
| `delivery.timeout.ms`                   | Общий лимит доставки record                         | Ограничивает вечные retry и latency tail                       |
| `linger.ms`                             | Подождать накопления batch                          | Улучшает throughput, добавляет latency                         |
| `transactional.id`                      | Durable identity транзакционного producer           | Должен быть уникален на instance для fencing                   |

Минимальная production-конфигурация producer-а для надёжной записи:

```java

package demo.kafka;



import java.util.HashMap;

import java.util.Map;

import org.apache.kafka.clients.producer.ProducerConfig;

import org.apache.kafka.common.serialization.StringSerializer;



public final class KafkaProducerProps {

    private KafkaProducerProps() {

    }



    public static Map<String, Object> reliableProducer(String bootstrapServers) {

        Map<String, Object> props = new HashMap<>();

        props.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);

        props.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class);

        props.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, StringSerializer.class);

        props.put(ProducerConfig.ACKS_CONFIG, "all");

        props.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, true);

        props.put(ProducerConfig.RETRIES_CONFIG, Integer.MAX_VALUE);

        props.put(ProducerConfig.MAX_IN_FLIGHT_REQUESTS_PER_CONNECTION, 5);

        props.put(ProducerConfig.DELIVERY_TIMEOUT_MS_CONFIG, 120_000);

        props.put(ProducerConfig.LINGER_MS_CONFIG, 5);

        return props;

    }

}

```

> [!warning]

> Idempotent producer защищает от дублей, возникших из-за retry **одного producer instance / producer identity** при записи в Kafka. Он не делает consumer idempotent и не защищает внешнюю БД от повторной обработки.

---

### Consumer offset path

Consumer читает record из log и сам решает, когда считать его обработанным. Kafka не знает, что значит «обработано» для твоего приложения.

```mermaid

sequenceDiagram

  participant C as Consumer

  participant B as Broker

  participant DB as Database / external side effect

  C->>B: poll()

  B-->>C: records offset 100..120

  C->>DB: process offset 100

  DB-->>C: success

  C->>B: commit offset 101

```

Offset commit хранит **следующий offset**, который consumer group должна читать. Если обработан offset `100`, коммитится `101`.

| Порядок действий                                   | Гарантия         | Failure window                                |
| -------------------------------------------------- | ---------------- | --------------------------------------------- |
| Commit offset → process                            | At-most-once     | Crash после commit до process = потеря        |
| Process → commit offset                            | At-least-once    | Crash после process до commit = повтор        |
| Process idempotently → commit offset               | Effectively-once | Повтор безопасен, если idempotency правильная |
| Process + output to Kafka + offsets in transaction | Kafka EOS        | Только для Kafka read-process-write boundary  |

Spring Kafka listener с ручным ack после успешной обработки:

```java

package demo.kafka;



import org.apache.kafka.clients.consumer.ConsumerRecord;

import org.springframework.kafka.annotation.KafkaListener;

import org.springframework.kafka.support.Acknowledgment;

import org.springframework.stereotype.Component;



@Component

class OrderCreatedListener {

    private final OrderProjectionService service;



    OrderCreatedListener(OrderProjectionService service) {

        this.service = service;

    }



    @KafkaListener(topics = "order.created", groupId = "order-projection")

    void onMessage(ConsumerRecord<String, String> record, Acknowledgment ack) {

        service.apply(record.key(), record.value(), record.topic(), record.partition(), record.offset());

        ack.acknowledge();

    }

}

```

Идемпотентная обработка через inbox-таблицу:

```sql

CREATE TABLE processed_kafka_message (

    topic text NOT NULL,

    partition_no int NOT NULL,

    offset_no bigint NOT NULL,

    processed_at timestamptz NOT NULL DEFAULT now(),

    PRIMARY KEY (topic, partition_no, offset_no)

);

```

```java

package demo.kafka;



import org.springframework.dao.DuplicateKeyException;

import org.springframework.jdbc.core.JdbcTemplate;

import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

class OrderProjectionService {

    private final JdbcTemplate jdbc;



    OrderProjectionService(JdbcTemplate jdbc) {

        this.jdbc = jdbc;

    }



    @Transactional

    public void apply(String orderId, String payload, String topic, int partition, long offset) {

        try {

            jdbc.update("""

                INSERT INTO processed_kafka_message(topic, partition_no, offset_no)

                VALUES (?, ?, ?)

                """, topic, partition, offset);

        } catch (DuplicateKeyException duplicate) {

            return;

        }



        jdbc.update("""

            INSERT INTO order_projection(order_id, payload)

            VALUES (?, ?)

            ON CONFLICT (order_id) DO UPDATE SET payload = EXCLUDED.payload

            """, orderId, payload);

    }

}

```

> [!tip]

> На Senior-собесе хороший ответ почти всегда содержит фразу: **"offset commit должен быть после успешного side effect, а side effect должен быть идемпотентным"**.

---

### Producer idempotence

Idempotent producer решает конкретную проблему: producer отправил batch, broker записал его, но ack потерялся. Producer делает retry. Без idempotence в log может появиться дубль. С idempotence broker использует producer id, epoch и sequence numbers, чтобы отбросить повтор.

```mermaid

sequenceDiagram

  participant P as Producer

  participant B as Broker

  participant Log as Log

  P->>B: batch seq=10

  B->>Log: append seq=10

  B--xP: ack lost

  P->>B: retry batch seq=10

  B->>B: detect duplicate sequence

  B-->>P: ack without duplicate append

```

Что idempotence покрывает:

| Сценарий                                                    | Покрывает? | Почему                                 |
| ----------------------------------------------------------- | ---------- | -------------------------------------- |
| Retry producer-а после lost ack                             | Да         | Broker видит duplicate sequence        |
| Retry producer-а после network timeout                      | Да         | Если producer identity сохранилась     |
| Два разных приложения отправили одно и то же business event | Нет        | Kafka не знает business id             |
| Consumer упал после записи в БД до offset commit            | Нет        | Это consumer-side duplicate processing |
| HTTP side effect внутри consumer-а                          | Нет        | Kafka не контролирует внешний HTTP     |
| Reprocessing topic с earliest offset                        | Нет        | Это сознательное повторное чтение log  |

---

### Transactions и Kafka EOS

Kafka transactions нужны, когда одна обработка должна атомарно:

- прочитать records из input topic;

- записать derived records в output topics;

- зафиксировать consumer offsets;

- сделать так, чтобы downstream consumers с `isolation.level=read_committed` не увидели aborted records.

```mermaid

sequenceDiagram

  participant C as Consumer

  participant P as Transactional Producer

  participant TC as Transaction Coordinator

  participant In as Input Topic

  participant Out as Output Topic

  C->>In: poll records

  P->>TC: beginTransaction()

  P->>Out: send output records

  P->>TC: sendOffsetsToTransaction(offsets)

  P->>TC: commitTransaction()

  TC-->>Out: records become visible to read_committed consumers

  TC-->>In: offsets committed atomically

```

В Spring Kafka это обычно выглядит через `KafkaTransactionManager`, transactional producer factory и listener container transaction.

```java

package demo.kafka;



import org.springframework.kafka.annotation.KafkaListener;

import org.springframework.kafka.core.KafkaTemplate;

import org.springframework.stereotype.Component;



@Component

class FraudPipeline {

    private final KafkaTemplate<String, String> kafkaTemplate;



    FraudPipeline(KafkaTemplate<String, String> kafkaTemplate) {

        this.kafkaTemplate = kafkaTemplate;

    }



    @KafkaListener(topics = "payment.created", groupId = "fraud-pipeline")

    void onPayment(String payload) {

        String decision = payload.contains("risk") ? "REVIEW" : "APPROVE";

        kafkaTemplate.send("payment.fraud-decision", decision, payload);

    }

}

```

Минимальная идея конфигурации:

```yaml

spring:

  kafka:

    producer:

      transaction-id-prefix: fraud-pipeline-${HOSTNAME:local}-

      properties:

        enable.idempotence: true

        acks: all

    consumer:

      properties:

        isolation.level: read_committed

    listener:

      ack-mode: record

```

> [!important]

> В Spring Kafka EOS означает, что sequence `read → process → write` в Kafka завершается exactly once, но чтение и выполнение пользовательского process-кода всё равно могут быть at-least-once. Поэтому process-код не должен делать неидемпотентные внешние side effects.

---

### `read_committed` vs `read_uncommitted`

Transactional producer может записать records, а потом abort-нуть transaction. Consumer с `read_uncommitted` может увидеть такие записи. Consumer с `read_committed` видит только committed transactional records и обычные non-transactional records.

| `isolation.level`  | Что читает                                               | Где нужен                                                                   |
| ------------------ | -------------------------------------------------------- | --------------------------------------------------------------------------- |
| `read_uncommitted` | Всё, включая aborted transactional records               | Debug, non-transactional pipelines, когда точно нет transactional producers |
| `read_committed`   | Только committed transactional records + обычные records | Downstream после transactional pipelines                                    |

Trade-off `read_committed`: consumer может ждать завершения открытых транзакций перед high watermark/last stable offset, поэтому latency может вырасти при долгих или зависших transactions.

---

### Где exactly-once заканчивается

Самая частая production-ошибка: команда включает Kafka transactions и считает, что теперь запись в PostgreSQL тоже exactly once. Нет.

| Boundary                      | Kafka EOS покрывает?                    | Что делать                                                          |
| ----------------------------- | --------------------------------------- | ------------------------------------------------------------------- |
| Kafka topic A → Kafka topic B | Да, при transaction + committed offsets | Kafka transaction                                                   |
| Kafka → PostgreSQL            | Нет полностью                           | Idempotent consumer / inbox / unique constraints                    |
| PostgreSQL → Kafka            | Нет обычным send после commit           | Transactional outbox + CDC или after-commit publish с компенсациями |
| Kafka → HTTP API              | Нет                                     | Idempotency-Key, dedup store, retry policy                          |
| Kafka → email/SMS             | Нет                                     | Idempotency, message ledger, business de-duplication                |
| Kafka → payment provider      | Нет                                     | Provider idempotency key + local operation ledger                   |

---

### Transactional Outbox как практический ответ

Если сервис меняет БД и должен отправить event в Kafka, самый надёжный production-паттерн — не отправлять в Kafka прямо внутри бизнес-транзакции, а записать event в outbox-таблицу в той же DB transaction.

```mermaid

sequenceDiagram

  participant App as Service

  participant DB as Database

  participant Relay as Outbox Relay / CDC

  participant K as Kafka

  App->>DB: begin transaction

  App->>DB: update business tables

  App->>DB: insert outbox event

  App->>DB: commit

  Relay->>DB: read outbox / WAL

  Relay->>K: publish event

  K-->>Relay: ack

  Relay->>DB: mark sent or rely on CDC offset

```

Минимальный outbox insert:

```sql

CREATE TABLE outbox_event (

    event_id uuid PRIMARY KEY,

    aggregate_type text NOT NULL,

    aggregate_id text NOT NULL,

    event_type text NOT NULL,

    payload jsonb NOT NULL,

    created_at timestamptz NOT NULL DEFAULT now(),

    published_at timestamptz

);

```

```java

package demo.kafka;



import java.util.UUID;

import org.springframework.jdbc.core.JdbcTemplate;

import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

class OrderService {

    private final JdbcTemplate jdbc;



    OrderService(JdbcTemplate jdbc) {

        this.jdbc = jdbc;

    }



    @Transactional

    public void createOrder(String orderId, String payload) {

        jdbc.update("INSERT INTO orders(order_id, payload) VALUES (?, ?)", orderId, payload);

        jdbc.update("""

            INSERT INTO outbox_event(event_id, aggregate_type, aggregate_id, event_type, payload)

            VALUES (?, 'Order', ?, 'OrderCreated', ?::jsonb)

            """, UUID.randomUUID(), orderId, payload);

    }

}

```

> [!note]

> Outbox не убирает дубликаты автоматически. Он делает atomic DB state + event intent. Relay всё равно может отправить event повторно после crash, поэтому downstream consumers должны быть идемпотентными по `event_id`.

---

## Senior answer (30-60 секунд на собесе)

Kafka delivery semantics — это набор гарантий вокруг producer retries, broker acknowledgments, consumer offset commits и transactions. At-most-once допускает потерю, at-least-once допускает дубликаты, а exactly-once в Kafka корректно понимать как exactly-once semantics в ограниченных границах, чаще всего consume-process-produce внутри Kafka.

В production почти всегда проектируют at-least-once + idempotent processing, потому что consumer может упасть после side effect и до offset commit. Producer idempotence защищает от дублей при retry записи в Kafka, но не защищает внешнюю БД. Kafka transactions позволяют атомарно записать output records и offsets, а `read_committed` скрывает aborted records.

Ломается всё на неверном порядке commit/process, auto-commit, неидемпотентных consumers, HTTP side effects, одинаковом `transactional.id` на нескольких instances, долгих transactions и иллюзии end-to-end exactly-once. Trade-off: чем сильнее гарантия, тем выше latency, coordination cost и сложность. Не надо включать Kafka transactions «на всякий случай» для простого fire-and-forget eventing, где достаточно idempotent consumer и нормального retry/DLQ.

---

## Production case

Симптом: после rolling restart сервиса `billing-worker` у части клиентов списание бонусов происходило два раза. Kafka lag был нормальный, producer ошибок не показывал, consumer group стабильно ребалансировалась. Команда была уверена, что «Kafka же at-least-once, но у нас manual ack после обработки, значит всё ок».

Фрагмент исходной логики:

```java

package demo.kafka;



import org.springframework.kafka.annotation.KafkaListener;

import org.springframework.kafka.support.Acknowledgment;

import org.springframework.stereotype.Component;



@Component

class BonusListener {

    private final BonusClient bonusClient;



    BonusListener(BonusClient bonusClient) {

        this.bonusClient = bonusClient;

    }



    @KafkaListener(topics = "order.paid", groupId = "bonus-worker")

    void onOrderPaid(OrderPaid event, Acknowledgment ack) {

        bonusClient.charge(event.customerId(), event.orderId(), event.amount());

        ack.acknowledge();

    }

}



record OrderPaid(String orderId, String customerId, int amount) {

}



interface BonusClient {

    void charge(String customerId, String orderId, int amount);

}

```

Симптомы:

- duplicate charges появлялись только во время deploy/restart;

- в Kafka не было дублей по `orderId`;

- в consumer logs один и тот же `topic-partition-offset` иногда обрабатывался двумя разными pod-ами;

- offset commit для части сообщений отсутствовал перед crash/rebalance.

Гипотезы:

1. producer реально отправляет дубли;

2. consumer получает старые offsets после rebalance;

3. `ack.acknowledge()` не успевает закоммититься;

4. внешний `bonusClient.charge()` неидемпотентен;

5. retry на HTTP-клиенте повторяет списание.

Как проверяли:

- выгрузили события из topic по `orderId` и доказали, что producer duplicate нет;

- добавили в лог `topic`, `partition`, `offset`, `consumer group generation`, `pod name`;

- проверили consumer offset через `kafka-consumer-groups --describe`;

- нашли окно: `bonusClient.charge()` успешно списал бонусы, pod получил SIGTERM до offset commit;

- после rebalance другой pod заново прочитал тот же offset и повторил списание;

- HTTP API бонусов не требовал idempotency key.

Root cause: система была at-least-once, но side effect был неидемпотентный. Kafka работала корректно: если processing случился, а offset не зафиксирован, сообщение должно быть доставлено повторно.

Фикс:

- ввели operation ledger в БД с уникальным ключом `order_id + operation_type`;

- отправляли `Idempotency-Key` во внешний bonus API;

- commit offset оставили только после успешного идемпотентного подтверждения;

- добавили graceful shutdown: stop listener containers, дождаться in-flight обработки, потом завершать pod;

- добавили метрики duplicate-detected и processing-after-rebalance.

Пример безопаснее:

```java

package demo.kafka;



import org.springframework.dao.DuplicateKeyException;

import org.springframework.jdbc.core.JdbcTemplate;

import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

class BonusService {

    private final JdbcTemplate jdbc;

    private final BonusClient bonusClient;



    BonusService(JdbcTemplate jdbc, BonusClient bonusClient) {

        this.jdbc = jdbc;

        this.bonusClient = bonusClient;

    }



    @Transactional

    public void chargeOnce(OrderPaid event) {

        try {

            jdbc.update("""

                INSERT INTO bonus_operation(operation_id, order_id, customer_id, amount)

                VALUES (?, ?, ?, ?)

                """, "bonus-charge-" + event.orderId(), event.orderId(), event.customerId(), event.amount());

        } catch (DuplicateKeyException duplicate) {

            return;

        }



        bonusClient.charge("bonus-charge-" + event.orderId(), event.customerId(), event.amount());

    }

}



interface BonusClient {

    void charge(String idempotencyKey, String customerId, int amount);

}

```

Как предотвратили повтор:

- договорились: любой Kafka consumer с внешним side effect обязан иметь idempotency key;

- запретили auto-commit для критичных consumers;

- добавили integration test с crash simulation: process succeeds, ack/commit не происходит, record читается повторно;

- добавили dashboard по duplicate-detected и consumer rebalance count;

- в runbook внесли правило: дубликаты после deploy — это не «Kafka сломалась», а проверка consumer idempotency.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **Delivery и processing effect — разные вещи.**

   Middle говорит «Kafka exactly once». Senior уточняет: producer-to-broker, broker log, consumer offset и external side effect имеют разные границы гарантий.

2. **At-least-once — нормальный production default.**

   Его не надо бояться. Его надо дополнять idempotent consumer, unique constraints, operation ledger, inbox/outbox и корректным retry.

3. **Offset commit — это часть бизнес-протокола.**

   Commit до обработки даёт потерю. Commit после обработки даёт дубликат при crash. Поэтому вопрос не «как избежать дублей», а «как сделать повтор безопасным».

4. **Idempotent producer не решает consumer duplicates.**

   Он защищает только запись producer-а в Kafka при retry. Он не знает, что два разных records описывают один business event, и не знает про БД.

5. **Kafka transactions не покрывают внешние системы.**

   Transactions сильны для Kafka-to-Kafka pipelines. Для DB/Kafka нужна outbox/inbox/idempotency, а не вера в distributed transaction.

6. **`transactional.id` — production identity, а не случайная строка.**

   Он должен быть стабильным и уникальным для running instance. Одинаковый ID у двух pod-ов приведёт к fencing, нестабильный ID может раздувать transaction state.

7. **`read_committed` влияет на latency и видимость.**

   Consumer не видит aborted records, но может ждать завершения транзакций. Долгие transactions увеличивают задержку downstream.

8. **Ordering и delivery semantics связаны через partition key.**

   Exactly/effectively-once не спасает, если события одного aggregate попали в разные partitions и обработались вне порядка.

---

## Типичные ошибки и антипаттерны

### 1. Auto-commit в критичном consumer-е

Плохо:

```yaml

spring:

  kafka:

    consumer:

      enable-auto-commit: true

```

Почему ломается: offset может быть зафиксирован независимо от успешного business processing. При crash можно потерять сообщение с точки зрения бизнес-эффекта.

Лучше для критичных сценариев: manual ack после успешной идемпотентной обработки.

```yaml

spring:

  kafka:

    consumer:

      enable-auto-commit: false

    listener:

      ack-mode: manual

```

---

### 2. Commit offset до side effect

Плохо:

```java

package demo.kafka;



import org.springframework.kafka.support.Acknowledgment;



class BadConsumer {

    private final PaymentService paymentService;



    BadConsumer(PaymentService paymentService) {

        this.paymentService = paymentService;

    }



    void handle(PaymentEvent event, Acknowledgment ack) {

        ack.acknowledge();

        paymentService.apply(event);

    }

}



interface PaymentService {

    void apply(PaymentEvent event);

}



record PaymentEvent(String paymentId) {

}

```

Почему ломается: если приложение упало после `acknowledge()`, но до `paymentService.apply()`, Kafka считает record обработанным. Это at-most-once и потеря бизнес-события.

---

### 3. Side effect без idempotency key

Плохо:

```java

package demo.kafka;



class ShippingListener {

    private final ShippingApi api;



    ShippingListener(ShippingApi api) {

        this.api = api;

    }



    void onOrderPaid(OrderPaid event) {

        api.createShipment(event.orderId());

    }

}



interface ShippingApi {

    void createShipment(String orderId);

}

```

Почему ломается: при повторной доставке будет создана вторая доставка, если внешняя система не дедуплицирует по `orderId` или explicit idempotency key.

Лучше:

```java

package demo.kafka;



class ShippingListenerSafe {

    private final ShippingApi api;



    ShippingListenerSafe(ShippingApi api) {

        this.api = api;

    }



    void onOrderPaid(OrderPaid event) {

        api.createShipment("shipment-" + event.orderId(), event.orderId());

    }

}



interface ShippingApi {

    void createShipment(String idempotencyKey, String orderId);

}

```

---

### 4. Один `transactional.id` на все pod-ы

Плохо:

```yaml

spring:

  kafka:

    producer:

      transaction-id-prefix: payment-pipeline-

```

Если prefix приводит к одинаковым `transactional.id` у разных running instances, producer fencing будет убивать «старого» producer-а. В Spring Kafka prefix должен быть уникальным для каждого application instance.

Лучше:

```yaml

spring:

  kafka:

    producer:

      transaction-id-prefix: payment-pipeline-${HOSTNAME:local}-

```

---

### 5. Kafka transaction вокруг HTTP side effect

Плохо мыслить так:

```java

package demo.kafka;



class WrongExactlyOnceIdea {

    void process(PaymentEvent event) {

        // begin Kafka transaction

        // call payment HTTP API

        // send Kafka output

        // commit Kafka transaction

    }

}

```

Почему ломается: Kafka transaction не откатывает HTTP API. Если HTTP списание прошло, а Kafka transaction aborted, будет расхождение. Если Kafka transaction committed, но HTTP timeout был ambiguous, будет ещё хуже.

Правильнее: operation ledger + idempotency key + explicit reconciliation.

---

### 6. DLQ без сохранения причины и identity

Плохо:

```java

kafkaTemplate.send("orders.dlq", rawPayload);

```

Почему ломается: теряются headers, original topic/partition/offset, exception class, correlation id, schema version. Потом невозможно понять, можно ли безопасно replay-нуть сообщение.

Лучше DLQ record должен содержать original metadata и стабильный event id.

---

### 7. Retry без классификации ошибок

Плохо:

```java

while (true) {

    try {

        service.process(record);

        break;

    } catch (Exception ignored) {

        Thread.sleep(1000);

    }

}

```

Почему ломается: poison pill блокирует partition навсегда, lag растёт, consumer не двигается. Retry должен различать transient ошибки, business validation errors и poison messages.

---

## Практика руками

1. **Доказать at-least-once на crash window.**

   Подними Kafka через Testcontainers. Consumer обрабатывает record, пишет в БД, но перед ack кидает `RuntimeException`. Проверяемый результат: после restart тот же `topic-partition-offset` читается повторно, а unique constraint предотвращает дубль.

2. **Проверить producer idempotence.**

   Настрой producer с `enable.idempotence=true`, `acks=all`, retries. Смоделируй retriable errors через broker restart во время отправки batch. Проверяемый результат: в topic нет дублей по producer sequence, но business duplicates от двух разных send-ов всё равно возможны.

3. **Собрать transactional Kafka-to-Kafka pipeline.**

   Input topic → listener → output topic. Включи `transaction-id-prefix` и `isolation.level=read_committed`. Брось exception после `send`. Проверяемый результат: downstream consumer не видит aborted output.

4. **Сравнить `read_uncommitted` и `read_committed`.**

   Transactional producer отправляет record и abort-ит transaction. Два consumer-а с разными isolation levels читают topic. Проверяемый результат: `read_uncommitted` видит aborted record, `read_committed` — нет.

5. **Реализовать inbox/idempotent consumer.**

   Создай таблицу `processed_kafka_message(topic, partition, offset)`. Обработай один record дважды. Проверяемый результат: первая обработка меняет projection, вторая выходит по duplicate key.

6. **Проверить DLQ replay.**

   Добавь handler, который отправляет poison message в DLQ с headers: original topic, partition, offset, exception, schema version. Потом напиши replay tool. Проверяемый результат: replay сохраняет event id и не создаёт дубль.

7. **Измерить цену transactions.**

   Прогони throughput benchmark: обычный producer, idempotent producer, transactional producer. Проверяемый результат: появится разница в latency p95/p99 и throughput.

---

## Interview questions

1. Чем отличаются at-most-once, at-least-once и exactly-once semantics?

2. Почему Kafka consumer может обработать одно и то же сообщение дважды, даже если producer не создавал дублей?

3. Что делает `acks=all`, и почему это не равно exactly-once?

4. Как работает idempotent producer и какие проблемы он не решает?

5. Что такое offset commit, почему commit-ится следующий offset и какое failure window возникает между processing и commit?

6. Как Kafka transactions помогают в read-process-write pipeline?

7. Что делает `isolation.level=read_committed`?

8. Почему Kafka transactions не дают exactly-once при записи в PostgreSQL?

9. Что такое `transactional.id`, producer fencing и zombie producer?

10. Как бы ты проектировал consumer, который вызывает внешний payment API?

11. Чем idempotent consumer отличается от deduplication по Kafka offset?

12. Когда достаточно at-least-once + idempotency, а когда нужны Kafka transactions?

13. Почему long-running Kafka transactions опасны для downstream latency?

14. Как связаны ordering guarantees и partition key?

15. Как протестировать delivery semantics через Testcontainers?

---

## Follow-up questions по теме

1. Что именно Kafka гарантирует при `acks=all`?

2. Что произойдёт, если `acks=1`, leader подтвердил запись, но упал до replication?

3. Почему producer retry без idempotence может создать дубль?

4. Какие настройки обязательны или совместимы для idempotent producer?

5. Почему `max.in.flight.requests.per.connection` влияет на ordering?

6. Почему idempotent producer не решает duplicate business events?

7. Что такое producer id и sequence number?

8. Что такое producer epoch?

9. Зачем нужен producer fencing?

10. Чем `transactional.id` отличается от producer client id?

11. Почему `transactional.id` должен быть стабильным?

12. Почему `transactional.id` должен быть уникальным на running instance?

13. Что будет, если два pod-а используют один transactional id?

14. Что будет, если при каждом restart генерировать новый transactional id?

15. Что означает commit offset `101`, если обработан offset `100`?

16. Почему commit offset до обработки даёт at-most-once?

17. Почему commit offset после обработки даёт at-least-once?

18. Почему auto-commit опасен для критичных business events?

19. Когда auto-commit допустим?

20. Чем sync commit отличается от async commit?

21. Как async commit может привести к offset regression?

22. Почему retry consumer-а может заблокировать partition?

23. Что такое poison pill message?

24. Когда использовать DLQ, а когда retry topic?

25. Какие metadata нужно класть в DLQ?

26. Почему DLQ без replay strategy — мусорная корзина, а не resilience?

27. Что такое idempotency key?

28. Почему Kafka offset не всегда хороший idempotency key?

29. Когда `topic-partition-offset` достаточно для deduplication?

30. Когда нужен business event id вместо offset?

31. Как реализовать inbox pattern?

32. Как реализовать outbox pattern?

33. Почему outbox relay может отправить event повторно?

34. Почему downstream после outbox всё равно должен быть идемпотентным?

35. Что такое `read_committed`?

36. Почему `read_committed` может увеличить consumer latency?

37. Что увидит consumer с `read_uncommitted` после aborted transaction?

38. Что входит в Kafka transaction в consume-process-produce сценарии?

39. Почему Kafka transaction не откатывает HTTP call?

40. Почему Kafka transaction не откатывает PostgreSQL transaction?

41. Можно ли сделать DB transaction + Kafka transaction атомарными без 2PC?

42. Почему 2PC редко используют в микросервисной Kafka-архитектуре?

43. Чем exactly-once отличается от effectively-once?

44. Почему «exactly-once delivery» часто плохая формулировка?

45. Как проверить, что consumer действительно идемпотентен?

46. Какие метрики нужны для delivery semantics в production?

47. Как rebalance влияет на in-flight processing?

48. Что делать при crash между side effect и offset commit?

49. Как ordering по aggregate связан с partition key?

50. Как объяснить бизнесу, почему «ровно один раз» стоит дорого и всё равно требует idempotency?

---

## Шпаргалка на 30 секунд

- `acks=all` + replication = durability, но не exactly-once.

- `retries` без idempotence могут дать producer duplicates.

- Idempotent producer защищает Kafka log от retry duplicates, но не consumer side effects.

- Commit offset до processing = at-most-once; processing до commit = at-least-once.

- Production default: at-least-once + idempotent consumer + unique business key.

- Kafka transactions дают EOS для Kafka read-process-write, но не для DB/HTTP/email/payment.

- `read_committed` скрывает aborted transactional records, но может добавить latency.

- Outbox решает atomic DB state + event intent, но downstream всё равно должен dedup-ить.

---

## Что почитать дальше

### Official / English

1. [Apache Kafka Documentation — Introduction and guarantees](https://kafka.apache.org/documentation/) — базовая точка входа в модель Kafka, producer/consumer и guarantees.

2. [Apache Kafka Producer Configs](https://kafka.apache.org/41/configuration/producer-configs/) — точные настройки `acks`, `enable.idempotence`, `retries`, `max.in.flight.requests.per.connection`, `transactional.id`.

3. [Spring Kafka — Exactly Once Semantics](https://docs.spring.io/spring-kafka/reference/kafka/exactly-once.html) — как Spring Kafka формулирует EOS для `read → process → write`.

4. [Spring Kafka — Transactions](https://docs.spring.io/spring-kafka/reference/kafka/transactions.html) — `KafkaTransactionManager`, `transactionIdPrefix`, transactional producers/listeners.

5. [Confluent — Message Delivery Guarantees for Apache Kafka](https://docs.confluent.io/kafka/design/delivery-semantics.html) — хорошая прикладная карта at-most/at-least/exactly-once.

6. [Confluent Blog — Exactly-Once Semantics Are Possible](https://www.confluent.io/blog/exactly-once-semantics-are-possible-heres-how-apache-kafka-does-it/) — классическое объяснение мотивации idempotence и transactions.

7. [Strimzi — Exactly-once semantics with Kafka transactions](https://strimzi.io/blog/2023/05/03/kafka-transactions/) — полезно для понимания transaction coordinator, state и operational trade-offs.

8. [Jay Kreps — Exactly-once Support in Apache Kafka](https://medium.com/@jaykreps/exactly-once-support-in-kafka-55e1fdd0a35f) — полезно для правильной философии: offsets, derived state и effectively-once.

### Русские ресурсы / видео

1. [Habr / Badoo — Семантика exactly-once в Apache Kafka](https://habr.com/ru/companies/badoo/articles/333046/) — старый, но сильный разбор появления transactions/idempotence в Kafka 0.11; читать с поправкой на современные версии.

2. [Habr — Kafka для начинающих: гарантии доставки на практике](https://habr.com/ru/articles/961048/) — свежий практический вводный материал про at-least-once, idempotency и Two Generals Problem.

3. [Habr / OTUS — Apache Kafka в гарантиях или как надёжно доставить сообщения](https://habr.com/ru/companies/otus/articles/930372/) — прикладной обзор delivery guarantees; полезно для первичной систематизации.

4. [JUG.ru / Виктор Гамов — Один раз в год сады цветут: exactly once Apache Kafka](https://www.youtube.com/watch?v=PgkRhlUwYyE) — хороший доклад для понимания, где заканчивается маркетинг и начинается инженерия.

5. [YouTube — Андрей Серебрянский: Exactly once в Kafka: как всё сломать и починить](https://www.youtube.com/watch?v=8Ef2V9UacfU) — практический взгляд на pitfalls, полезно перед Senior-интервью.

6. [Confluent YouTube — Apache Kafka Transactions: Message Delivery and Exactly Once](https://www.youtube.com/watch?v=Ki2D2o9aVl8) — короткий англоязычный разбор transactions/EOS.

---

## Недостающие смежные темы

- [[08_Integration_Kafka_Redis/Kafka Partitions and Consumer Groups|Kafka Consumer Groups]] — delivery semantics невозможно понять без rebalance, partition ownership и offset management.

- Kafka Transactions — отдельная глубокая тема про transaction coordinator, producer fencing, transaction log и operational limits.

- [[08_Integration_Kafka_Redis/Outbox Pattern|Transactional Outbox]] — главный production-паттерн для DB → Kafka без distributed transaction.

- Idempotency — ключевой навык для at-least-once систем: keys, dedup store, TTL, conflict semantics.

- Kafka Rebalancing — влияет на повторную обработку, in-flight records и graceful shutdown.

- Kafka DLQ and Retry Topics — рядом с delivery semantics: poison pills, retry backoff, replay и observability.

- Kafka Ordering — дубликаты и порядок часто проявляются вместе, особенно вокруг aggregate key.

- Kafka Observability — нужны лаги, commit latency, rebalance count, duplicate-detected metrics, DLQ rate.
