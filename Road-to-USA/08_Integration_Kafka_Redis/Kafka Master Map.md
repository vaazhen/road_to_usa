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

  - "[[08_Integration_Kafka_Redis/Kafka Delivery Semantics|Kafka Delivery Semantics]]"

  - "[[08_Integration_Kafka_Redis/Kafka Idempotency|Kafka Idempotency]]"

  - "Kafka Transactions"

  - "[[08_Integration_Kafka_Redis/Outbox Pattern|Transactional Outbox]]"

  - "Event Driven Architecture"

  - "Schema Evolution"

  - "Spring Kafka"

  - "[[06_Spring_Enterprise/Testcontainers|Testcontainers]]"

  - "[[12_Observability_Production/Observability Master Map|Observability Master Map]]"

  - "[[08_Integration_Kafka_Redis/Circuit Breaker Retry Timeout Backoff|Circuit Breaker Retry Timeout Backoff]]"

---

# Kafka Master Map

## TL;DR

Kafka Master Map — это карта Senior-уровня по Kafka: не «как отправить сообщение», а как проектировать event-driven систему с понятными гарантиями доставки, ordering, partitioning, schema evolution, backpressure, idempotency, consumer lag, retry/DLQ и observability.

Kafka — это distributed commit log, а не просто очередь. Главная Senior-мысль: Kafka хорошо хранит и раздаёт упорядоченные события внутри partition, но business consistency, deduplication, retries, schema compatibility и failure handling проектируются в приложении.

Версия в этой заметке: Apache Kafka 3.x/4.x, Spring for Apache Kafka 3.x/4.x, Java 21+. Для новых кластеров ориентир — KRaft-based Kafka без ZooKeeper, но на собеседованиях всё ещё часто спрашивают legacy ZooKeeper как исторический контекст.

---

## Mental model

Представь Kafka как сеть железнодорожных путей с грузовыми вагонами и диспетчерским журналом.

`Topic` — направление перевозки: например, `orders.events`. `Partition` — отдельный путь внутри направления. На каждом пути вагоны стоят строго по порядку, и у каждого вагона есть номер — `offset`. Producer кладёт груз на конкретный путь. Consumer group — бригада разгрузчиков: один путь в один момент времени разгружает только один разгрузчик из бригады. Если разгрузчик упал, диспетчер передаст путь другому разгрузчику, и тот начнёт с последней подписанной позиции.

Replication — копии путевого журнала в других депо. Leader принимает новые вагоны, followers копируют. ISR — депо, которые не отстали настолько, чтобы им можно было доверять при failover. `acks=all` — водитель уезжает только когда груз подтверждён не только leader-ом, но и достаточным числом актуальных копий.

Где метафора ломается так же, как реальная Kafka:

> [!warning] Границы модели

> - Порядок гарантирован только внутри одного пути/partition, а не по всему направлению/topic.

> - Если выбрать путь по случайному ключу, события одного заказа могут оказаться на разных путях и потерять порядок.

> - Подпись разгрузчика об offset не означает, что товар правильно попал на склад БД.

> - Если разгрузчик обработал груз, но не подписал offset, после падения он получит тот же груз снова.

> - Если склад назначения не проверяет idempotency key, Kafka не спасёт от двойного списания денег.

---

## Как это работает внутри

### Главная карта темы

```mermaid

mindmap

  root((Kafka Master Map))

    Core model

      Record

      Topic

      Partition

      Offset

      Broker

      Leader replica

      ISR

    Producer side

      Partitioning

      Batching

      Compression

      Acks

      Retries

      Idempotence

      Transactions

    Consumer side

      Consumer group

      Rebalance

      Offset commit

      Poll loop

      Backpressure

      Retry DLQ

    Guarantees

      Ordering

      At least once

      At most once

      Effectively once

      Kafka EOS

      Idempotency

    Data contracts

      Avro Protobuf JSON Schema

      Schema Registry

      Compatibility

      Event versioning

      Tombstones

    Operations

      Lag

      Retention

      Compaction

      Replication

      Reassign partitions

      KRaft

      Monitoring

    Java backend

      Spring Kafka

      Listener container

      Error handler

      Transactions

      Testcontainers

      Observability

```

Эта карта нужна, чтобы на собесе не отвечать фрагментами. Senior мыслит цепочкой: **event contract → partition key → producer guarantees → consumer group model → offset strategy → side effects → retry/DLQ → observability → operations**.

---

### 1. Базовые сущности Kafka

| Сущность             | Что это                                     | Что важно на Senior                                                     |
| -------------------- | ------------------------------------------- | ----------------------------------------------------------------------- |
| `Record`             | Сообщение с key, value, headers, timestamp  | Key влияет на partitioning и ordering                                   |
| `Topic`              | Логическая категория событий                | Topic — не очередь, а набор partition logs                              |
| `Partition`          | Упорядоченный append-only log               | Порядок гарантирован только внутри partition                            |
| `Offset`             | Позиция record внутри partition             | Offset — не global id и не business id                                  |
| `Broker`             | Kafka server, который хранит partitions     | Broker failure не должен ломать availability при нормальной replication |
| `Leader replica`     | Реплика partition, принимающая reads/writes | Producer пишет leader-у, followers реплицируют                          |
| `Follower replica`   | Копия partition на другом broker            | Может стать leader при failover                                         |
| `ISR`                | In-sync replicas                            | `acks=all` завязан на ISR и `min.insync.replicas`                       |
| `Consumer group`     | Набор consumers с одним `group.id`          | Partition в группе назначается максимум одному consumer-у               |
| `Group coordinator`  | Broker, управляющий group membership        | Rebalance, heartbeats, offsets                                          |
| `__consumer_offsets` | Internal compacted topic для offsets        | Commit offset — запись в Kafka, не магический checkpoint                |

---

### 2. Topic и partition: где живут throughput и ordering

Kafka масштабируется через partitions. Чем больше partitions, тем больше потенциальный parallelism для producer и consumer, но больше metadata, файлов, open handles, rebalance cost и operational overhead.

| Решение                       | Даёт                                             | Цена                                                         |
| ----------------------------- | ------------------------------------------------ | ------------------------------------------------------------ |
| Больше partitions             | Больше consumer parallelism и write distribution | Больше overhead, дольше recovery/rebalance, сложнее ordering |
| Key-based partitioning        | Порядок по business key                          | Hot partitions при skewed keys                               |
| Random/null key               | Равномернее throughput                           | Нет ordering по сущности                                     |
| Отдельный topic на event type | Ясный contract и ownership                       | Больше topics и ACL/config management                        |
| Один mega-topic               | Простая инфраструктура сначала                   | Плохая изоляция retention, schema, ownership, consumers      |

> [!important] Senior rule

> Partition key выбирается не «чтобы равномерно», а чтобы сохранить нужный ordering и не создать hot partition. Для order-events почти всегда key = `orderId`, для user-events — `userId`, для tenant-heavy систем часто нужен composite key или отдельная стратегия против skew.

```mermaid

flowchart LR

  A[Producer record] --> B{Has key?}

  B -- yes --> C[Hash key]

  C --> D[Choose stable partition]

  B -- no --> E[Sticky/round-robin-like batching]

  E --> F[Spread load]

  D --> G[Append to partition log]

  F --> G

```

---

### 3. Producer write path

```mermaid

sequenceDiagram

  participant App as Java App

  participant Producer as KafkaProducer

  participant Acc as RecordAccumulator

  participant Leader as Partition Leader

  participant Follower as ISR Followers

  participant Log as Partition Log

  App->>Producer: send(record)

  Producer->>Producer: serialize + choose partition

  Producer->>Acc: batch by topic-partition

  Acc->>Leader: ProduceRequest

  Leader->>Log: append

  Leader->>Follower: replicate

  Follower-->>Leader: ack

  Leader-->>Acc: produce response

  Acc-->>App: callback/future complete

```

Producer performance — это баланс batching, compression, durability и tail latency.

| Настройка                               | Что регулирует                | Production-нюанс                                                   |
| --------------------------------------- | ----------------------------- | ------------------------------------------------------------------ |
| `acks`                                  | Сколько подтверждений ждать   | Для durability обычно `all` + `min.insync.replicas >= 2`           |
| `retries`                               | Повторы transient failures    | Без idempotence retry может создать duplicates                     |
| `enable.idempotence`                    | Dedup producer retries        | Не заменяет consumer idempotency                                   |
| `linger.ms`                             | Ожидание для накопления batch | Улучшает throughput, добавляет latency                             |
| `batch.size`                            | Размер batch per partition    | Мало batch-а = много requests; слишком много = memory/tail latency |
| `compression.type`                      | Сжатие payload                | `lz4`/`zstd` часто дают хороший throughput/storage trade-off       |
| `delivery.timeout.ms`                   | Общий лимит доставки record   | Ограничивает бесконечные retry                                     |
| `max.in.flight.requests.per.connection` | Параллельные requests         | Влияет на ordering при retry и idempotence                         |

Минимальный producer на Java:

```java

package demo.kafka;



import java.util.Properties;

import org.apache.kafka.clients.producer.KafkaProducer;

import org.apache.kafka.clients.producer.ProducerConfig;

import org.apache.kafka.clients.producer.ProducerRecord;

import org.apache.kafka.common.serialization.StringSerializer;



public class ReliableProducerExample {

    public static void main(String[] args) {

        Properties props = new Properties();

        props.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");

        props.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());

        props.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());

        props.put(ProducerConfig.ACKS_CONFIG, "all");

        props.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, "true");

        props.put(ProducerConfig.COMPRESSION_TYPE_CONFIG, "zstd");

        props.put(ProducerConfig.LINGER_MS_CONFIG, "5");



        try (KafkaProducer<String, String> producer = new KafkaProducer<>(props)) {

            ProducerRecord<String, String> record = new ProducerRecord<>(

                    "orders.events",

                    "order-42",

                    "{\"type\":\"OrderCreated\",\"orderId\":\"order-42\"}"

            );

            producer.send(record).whenComplete((metadata, error) -> {

                if (error != null) {

                    error.printStackTrace();

                    return;

                }

                System.out.println(metadata.topic() + "-" + metadata.partition() + "@" + metadata.offset());

            });

            producer.flush();

        }

    }

}

```

---

### 4. Consumer read path

Consumer работает не как push, а как poll loop. Приложение регулярно вызывает `poll()`, получает records, обрабатывает их и коммитит offsets.

```mermaid

sequenceDiagram

  participant C as Consumer

  participant Coord as Group Coordinator

  participant Leader as Partition Leader

  participant App as Business Handler

  C->>Coord: join group / heartbeat

  Coord-->>C: partition assignment

  C->>Leader: fetch records from offset

  Leader-->>C: records batch

  C->>App: process records

  App-->>C: success/failure

  C->>Coord: commit offset

```

| Компонент               | Что делает                      | Где ломается                                               |
| ----------------------- | ------------------------------- | ---------------------------------------------------------- |
| `poll()`                | Получает batch records          | Если долго не вызывать, consumer считается зависшим        |
| `max.poll.records`      | Ограничивает batch size         | Слишком много = долгий processing и rebalance risk         |
| `max.poll.interval.ms`  | Max time между poll             | Долгая бизнес-обработка может выбросить consumer из группы |
| `session.timeout.ms`    | Detection failure по heartbeat  | Слишком мало = false rebalances                            |
| `heartbeat.interval.ms` | Частота heartbeat               | Должен быть меньше session timeout                         |
| `enable.auto.commit`    | Автокоммит offsets              | Часто опасен для business processing                       |
| `auto.offset.reset`     | Что делать без committed offset | `earliest`/`latest` меняют semantics старта                |

> [!danger] Частая production-ошибка

> Consumer делает долгий HTTP/DB processing внутри listener-а, не успевает poll/heartbeat, начинается rebalance storm. Потом те же records приходят снова, создавая duplicates и ещё большую нагрузку.

---

### 5. Consumer groups и rebalance

Consumer group даёт горизонтальное масштабирование чтения: partitions распределяются между consumers внутри одной группы. Разные consumer groups читают один topic независимо.

| Ситуация                      | Что произойдёт                                                                 |
| ----------------------------- | ------------------------------------------------------------------------------ |
| Consumers меньше partitions   | Один consumer может читать несколько partitions                                |
| Consumers равно partitions    | Обычно один consumer на одну partition                                         |
| Consumers больше partitions   | Лишние consumers будут idle                                                    |
| Новый consumer вошёл в группу | Rebalance и перераспределение partitions                                       |
| Consumer умер                 | Его partitions назначаются другим members                                      |
| Увеличили partitions          | Возможен rebalance; ordering по старому key может измениться для новых records |

```mermaid

flowchart TD

  A[Topic: 6 partitions] --> B[Consumer group A]

  B --> C[consumer-1: p0 p1]

  B --> D[consumer-2: p2 p3]

  B --> E[consumer-3: p4 p5]

  A --> F[Consumer group B]

  F --> G[consumer-x: p0 p1 p2 p3 p4 p5]

```

Senior должен знать не только «partition assigned to one consumer», но и цену rebalance:

- stop-the-world rebalances могут остановить обработку;

- cooperative rebalancing снижает объём отзываемых partitions;

- static membership уменьшает rebalances при rolling restart;

- долгий processing без poll приводит к исключению consumer-а из группы;

- retry внутри listener-а может удерживать partition и раздувать lag.

---

### 6. Offset commit: граница между delivery и processing

Offset commit отвечает только на вопрос: **с какой позиции consumer group продолжит чтение**. Он не подтверждает бизнес-успех сам по себе.

| Стратегия                       | Семантика                             | Риск                                           |
| ------------------------------- | ------------------------------------- | ---------------------------------------------- |
| Commit before processing        | At-most-once                          | Потеря сообщений при crash после commit        |
| Commit after processing         | At-least-once                         | Дубликаты при crash после processing до commit |
| Store offset with DB state      | Effectively-once для конкретной БД    | Нужно вручную управлять offset storage         |
| Kafka transaction offset commit | Kafka EOS для consume-process-produce | Не покрывает внешнюю БД/HTTP                   |
| Manual ack per record/batch     | Контроль над commit boundary          | Нужна строгая дисциплина error handling        |

```mermaid

flowchart TD

  A[Record fetched] --> B[Business processing]

  B --> C{Success?}

  C -- yes --> D[Commit offset]

  C -- no retryable --> E[Retry / backoff]

  C -- no poison pill --> F[DLQ + commit or stop]

  D --> G[Next record]

```

> [!important] Senior formulation

> At-least-once — это нормальный default для backend-а, если downstream side effects идемпотентны. Опасен не duplicate record, а duplicate business effect.

---

### 7. Delivery semantics и idempotency

Kafka semantics нельзя обсуждать одной фразой. Есть несколько уровней.

| Уровень                | Что гарантирует                            | Что не гарантирует                                               |
| ---------------------- | ------------------------------------------ | ---------------------------------------------------------------- |
| Producer idempotence   | Нет дублей от retry producer-а в Kafka log | Нет защиты внешней БД/HTTP                                       |
| `acks=all`             | Durability при ISR/quorum условиях         | Не спасает от wrong key, schema break, duplicate business effect |
| Consumer offset commit | Где продолжить чтение                      | Не подтверждает atomic write в БД                                |
| Kafka transactions     | Atomic write to Kafka topics + offsets     | Не делает внешнюю БД частью Kafka transaction                    |
| Idempotent consumer    | Business effect применён один раз          | Требует корректный key и storage                                 |
| Outbox/inbox           | Связка DB state и event/state processing   | Добавляет latency, storage, cleanup                              |

Связанные заметки:

- [[08_Integration_Kafka_Redis/Kafka Delivery Semantics|Kafka Delivery Semantics]] — at-most/at-least/effectively-once/Kafka EOS.

- [[08_Integration_Kafka_Redis/Kafka Idempotency|Kafka Idempotency]] — producer vs consumer idempotency.

- [[08_Integration_Kafka_Redis/Outbox Pattern|Transactional Outbox]] — как связать БД и публикацию events.

- [[06_Spring_Enterprise/Spring Transactions|Spring Transactions]] — почему DB transaction и Kafka transaction не одно и то же.

---

### 8. Retention, compaction, replay

Kafka хранит события не «до прочтения», а по retention policy. Consumer может отставать, topic может хранить историю, а replay — нормальный инструмент восстановления.

| Механизм          | Для чего                                            | Senior-нюанс                                                      |
| ----------------- | --------------------------------------------------- | ----------------------------------------------------------------- |
| `retention.ms`    | Удалять старые segments по времени                  | Lagging consumer может потерять данные, если lag больше retention |
| `retention.bytes` | Ограничить storage                                  | Может удалить историю быстрее ожидаемого                          |
| Log segments      | Файлы partition log                                 | Retention работает по segments, не по одному record               |
| Log compaction    | Хранить последний value по key                      | Полезно для state snapshots, не для всех events                   |
| Tombstone         | `key` + `null value` для удаления в compacted topic | Нужен для удаления key state                                      |
| Replay            | Повторная обработка истории                         | Требует idempotency, versioned schemas, capacity planning         |

> [!tip] Практическое правило

> Event topic с бизнес-историей и compacted topic с актуальным состоянием — разные контракты. Не смешивай их без сильной причины.

---

### 9. Schema evolution и event contracts

Kafka без схем быстро превращается в «JSON over hope». Senior обязан обсуждать event contract как API.

| Формат      | Плюсы                                    | Минусы                                                  |
| ----------- | ---------------------------------------- | ------------------------------------------------------- |
| JSON        | Просто читать, легко дебажить            | Нет строгого контракта без JSON Schema, большой payload |
| Avro        | Хорошая schema evolution, compact binary | Требует Schema Registry и tooling                       |
| Protobuf    | Строгий контракт, cross-language         | Нужно аккуратно управлять field numbers и defaults      |
| JSON Schema | Лучше plain JSON                         | Всё ещё больше overhead и нюансов совместимости         |

Compatibility modes:

| Mode     | Что разрешает                       | Где применять                         |
| -------- | ----------------------------------- | ------------------------------------- |
| Backward | Новый consumer читает старые данные | Частый default для evolving consumers |
| Forward  | Старый consumer читает новые данные | Полезно при mixed deployments         |
| Full     | И backward, и forward               | Строже, безопаснее для shared topics  |
| None     | Нет проверки                        | Почти всегда production-риск          |

> [!danger] Антипаттерн

> Добавить обязательное поле без default в event, который уже лежит в Kafka. Replay старой истории или lagging consumer может сломаться через месяцы.

---

### 10. Retry, DLQ и poison pill

Retry в Kafka — это не просто `while(true)`. Нужно разделять transient failures и poison messages.

| Ошибка                     | Пример                            | Правильная реакция                          |
| -------------------------- | --------------------------------- | ------------------------------------------- |
| Transient                  | DB timeout, HTTP 503              | Retry с backoff/jitter, bounded attempts    |
| Throttling                 | 429 от downstream                 | Backoff, rate limit, circuit breaker        |
| Poison pill                | Невалидная schema/business state  | DLQ или stop pipeline, не бесконечный retry |
| Ordering-sensitive failure | Ошибка для key, где порядок важен | Не перескакивать без осознанной стратегии   |
| Non-idempotent side effect | Платёж/письмо/внешний POST        | Idempotency key перед retry                 |

Spring Kafka error handling обычно строится вокруг `DefaultErrorHandler`, backoff и recoverer в DLT topic.

```java

package demo.kafka;



import org.apache.kafka.clients.consumer.ConsumerRecord;

import org.springframework.context.annotation.Bean;

import org.springframework.context.annotation.Configuration;

import org.springframework.kafka.core.KafkaOperations;

import org.springframework.kafka.listener.DefaultErrorHandler;

import org.springframework.kafka.listener.DeadLetterPublishingRecoverer;

import org.springframework.util.backoff.FixedBackOff;



@Configuration

class KafkaErrorHandlingConfig {

    @Bean

    DefaultErrorHandler errorHandler(KafkaOperations<Object, Object> template) {

        DeadLetterPublishingRecoverer recoverer = new DeadLetterPublishingRecoverer(template);

        DefaultErrorHandler handler = new DefaultErrorHandler(recoverer, new FixedBackOff(1_000L, 3L));

        handler.addNotRetryableExceptions(IllegalArgumentException.class);

        return handler;

    }

}

```

---

### 11. Spring Kafka: что знать Java backend-инженеру

Spring Kafka прячет много boilerplate, но не отменяет Kafka semantics.

| Spring Kafka компонент                    | Роль                          | Senior-нюанс                                                    |
| ----------------------------------------- | ----------------------------- | --------------------------------------------------------------- |
| `KafkaTemplate`                           | Producer abstraction          | Callback/error handling обязателен для critical events          |
| `@KafkaListener`                          | Listener method               | Это не магия; внутри listener container и poll loop             |
| `ConcurrentKafkaListenerContainerFactory` | Настройка listener containers | `concurrency` не должна превышать partitions без причины        |
| `DefaultErrorHandler`                     | Retry/recover logic           | Должен различать retryable/non-retryable errors                 |
| `DeadLetterPublishingRecoverer`           | Публикация в DLT              | DLT — не мусорка, а operational contract                        |
| `KafkaTransactionManager`                 | Kafka transactions            | Не равен DB transaction manager                                 |
| `ChainedKafkaTransactionManager`          | Историческая связка managers  | В новых проектах чаще избегать distributed transaction illusion |
| `EmbeddedKafka`                           | Test utility                  | Для production-like tests часто лучше Testcontainers            |

Минимальный listener с ручной идемпотентностью:

```java

package demo.kafka;



import org.apache.kafka.clients.consumer.ConsumerRecord;

import org.springframework.kafka.annotation.KafkaListener;

import org.springframework.stereotype.Component;

import org.springframework.transaction.annotation.Transactional;



@Component

class OrderEventListener {

    private final ProcessedEventRepository processedEvents;

    private final OrderProjectionService projectionService;



    OrderEventListener(ProcessedEventRepository processedEvents, OrderProjectionService projectionService) {

        this.processedEvents = processedEvents;

        this.projectionService = projectionService;

    }



    @Transactional

    @KafkaListener(topics = "orders.events", groupId = "orders-projection")

    public void onMessage(ConsumerRecord<String, String> record) {

        String idempotencyKey = record.topic() + ":" + record.partition() + ":" + record.offset();

        if (!processedEvents.tryMarkProcessed(idempotencyKey)) {

            return;

        }

        projectionService.apply(record.key(), record.value());

    }

}



interface ProcessedEventRepository {

    boolean tryMarkProcessed(String idempotencyKey);

}



interface OrderProjectionService {

    void apply(String key, String payload);

}

```

> [!warning]

> `topic:partition:offset` подходит для dedup конкретной consumer processing history, но не всегда подходит как business idempotency key. Для платежей/заказов лучше иметь доменный event id или operation id.

---

### 12. Observability: что смотреть первым

Kafka-инциденты обычно видны не по одному графику, а по связке producer, broker, consumer и downstream metrics.

| Метрика                         | Где                            | Что показывает                               |
| ------------------------------- | ------------------------------ | -------------------------------------------- |
| Consumer lag                    | Consumer group/topic/partition | Насколько consumer отстаёт от log end        |
| Records consumed rate           | Consumer                       | Есть ли реальная обработка                   |
| Processing latency              | App                            | Сколько занимает business handler            |
| Rebalance count/time            | Consumer                       | Не происходит ли rebalance storm             |
| Error/DLT rate                  | App/Kafka                      | Доля poison/transient failures               |
| Producer request latency        | Producer                       | Проблемы broker/network/acks                 |
| Record send rate/error rate     | Producer                       | Публикуются ли events стабильно              |
| Under-replicated partitions     | Broker                         | Репликация не успевает или broker проблемный |
| Offline partitions              | Broker                         | Availability incident                        |
| ISR shrink/expand               | Broker                         | Нестабильная репликация                      |
| Disk usage / retention pressure | Broker                         | Риск потери истории или отказа записи        |

```mermaid

flowchart LR

  A[Producer metrics] --> D[Kafka incident picture]

  B[Broker metrics] --> D

  C[Consumer metrics] --> D

  E[App logs/traces] --> D

  F[Downstream DB/HTTP metrics] --> D

```

> [!tip] Senior shortcut

> Если lag растёт, сначала выясни: consumer не читает, consumer читает но медленно, consumer читает и падает, broker не отдаёт, downstream тормозит или rebalance постоянно отбирает partitions.

---

### 13. Когда Kafka подходит, а когда нет

| Сценарий                                     | Kafka подходит? | Почему                                            |
| -------------------------------------------- | --------------- | ------------------------------------------------- |
| Event-driven integration between services    | Да              | Хорошая decoupling/replay/history модель          |
| Audit/event log                              | Да              | Retention и immutable log                         |
| CDC pipeline                                 | Да              | Debezium/Kafka Connect ecosystem                  |
| Stream processing                            | Да              | Kafka Streams/Flink/Spark integration             |
| Simple request-response API                  | Обычно нет      | HTTP/gRPC проще и дешевле                         |
| Low-latency synchronous command              | Обычно нет      | Kafka добавляет async semantics                   |
| Task queue с per-message ack и work stealing | Спорно          | Kafka partition model отличается от classic queue |
| Strict global ordering                       | Обычно нет      | Kafka order только внутри partition               |
| Small project без replay/integration need    | Часто overkill  | Operational cost выше пользы                      |

---

## Senior answer (30-60 секунд на собесе)

Kafka — это распределённый append-only log для event streaming. Данные пишутся в topics, topics делятся на partitions, внутри partition есть строгий порядок по offset, а consumer groups дают масштабирование чтения за счёт распределения partitions между consumers.

В production Kafka нужна для decoupling сервисов, replay, CDC, event-driven интеграций и stream processing. Под капотом producer выбирает partition, broker пишет record в leader replica, followers реплицируют, consumer poll-ит records, обрабатывает и коммитит offsets.

Главные места, где Kafka ломается: неправильный partition key, переоценка exactly-once, неидемпотентные consumers, бесконечные retries, rebalance storms, schema breaking changes, hot partitions, consumer lag без диагностики и отсутствие DLT/observability. Trade-off: Kafka даёт throughput, durability и replay, но добавляет eventual consistency, operational complexity и необходимость проектировать contracts/ordering/idempotency. Не стоит использовать Kafka как замену синхронному API, как обычную task queue без понимания partition model или как способ спрятать плохие транзакционные границы.

---

## Production case

Симптом: после релиза checkout-service появились двойные начисления бонусов. Kafka lag периодически рос до 1.5 млн records, consumers часто ребалансились, в DLT почти ничего не попадало. В бизнес-логах было видно, что один и тот же `OrderPaid` event иногда применялся дважды.

Гипотезы:

- producer отправляет дубликаты из-за retry;

- consumer commits offsets слишком поздно;

- listener падает после записи в БД;

- rebalance вызывает повторную обработку;

- partition key не сохраняет ordering по order;

- downstream loyalty API не идемпотентен.

Как проверяли:

| Проверка                        | Что нашли                                                           |
| ------------------------------- | ------------------------------------------------------------------- |
| Kafka headers/key/value         | У event был стабильный `eventId`, но consumer его игнорировал       |
| Consumer group lag by partition | 2 partitions были сильно горячее остальных                          |
| Rebalance metrics/logs          | Rolling deploy вызывал серию rebalances                             |
| DB audit table                  | Один `eventId` применялся несколько раз                             |
| Listener processing time        | p99 был выше `max.poll.interval.ms` во время деградации loyalty API |
| Offset commits                  | Crash/rebalance случался после DB write, но до commit offset        |

Root cause был составной:

1. Consumer был at-least-once, но business handler не был идемпотентным.

2. Долгий вызов loyalty API внутри listener-а приводил к превышению `max.poll.interval.ms` и rebalances.

3. Partition key был `tenantId`, из-за чего крупный tenant создавал hot partition.

4. Retry был inline внутри listener-а, поэтому одна poison/transient проблема блокировала partition.

Фикс:

- добавили таблицу `processed_events(event_id unique, processed_at)` и атомарную проверку внутри DB transaction;

- поменяли business idempotency key на `eventId`, а не `topic-partition-offset`;

- вынесли внешний loyalty call за отдельный outbox/worker с idempotency key;

- настроили retry topics/DLT для retryable и non-retryable errors;

- изменили partition key для новых событий на `orderId`, чтобы сохранить ordering по order и снизить hot partition;

- включили static membership/cooperative rebalancing для уменьшения rebalances при rolling deploy;

- добавили dashboards: lag by partition, processing p95/p99, rebalance count, DLT rate, duplicate skip count.

Кодовая суть idempotent consumer:

```java

package demo.kafka;



import org.springframework.dao.DuplicateKeyException;

import org.springframework.jdbc.core.JdbcTemplate;

import org.springframework.stereotype.Repository;

import org.springframework.transaction.annotation.Transactional;



@Repository

class JdbcProcessedEventRepository {

    private final JdbcTemplate jdbc;



    JdbcProcessedEventRepository(JdbcTemplate jdbc) {

        this.jdbc = jdbc;

    }



    @Transactional

    public boolean tryInsert(String eventId) {

        try {

            jdbc.update("insert into processed_events(event_id) values (?)", eventId);

            return true;

        } catch (DuplicateKeyException duplicate) {

            return false;

        }

    }

}

```

Как предотвратили повтор:

- ADR: все Kafka consumers с external side effects обязаны иметь idempotency strategy;

- event contract теперь требует `eventId`, `eventType`, `occurredAt`, `schemaVersion`, `producer`;

- DLT — обязательная часть consumer design, не «потом добавим»;

- нагрузочные тесты включают slow downstream и forced rebalance;

- dashboards создаются вместе с topic/consumer group, а не после инцидента.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **Kafka — не очередь в классическом смысле.**

   Middle говорит «сообщение забрали из очереди». Senior говорит: record остаётся в log до retention/compaction, consumer group хранит offset, разные groups читают независимо.

2. **Ordering — только внутри partition.**

   Если события одного aggregate попали в разные partitions, Kafka не восстановит business order. Partition key — часть доменной модели.

3. **Exactly-once имеет границы.**

   Kafka transactions полезны для Kafka-to-Kafka pipelines, но не делают внешний HTTP/DB side effect exactly-once без idempotency/outbox.

4. **Consumer lag — симптом, не диагноз.**

   Lag может расти из-за downstream latency, poison pill, rebalance storm, hot partition, плохого batch size, throttling broker-а или GC pause.

5. **Retry может ухудшить outage.**

   Inline retry внутри listener-а держит partition, увеличивает lag и может размножать нагрузку на уже больной downstream. Нужны backoff, DLT, rate limit, circuit breaker.

6. **Schema evolution — это production contract.**

   Сломать backward compatibility — значит сломать replay, lagging consumers и blue/green deployments.

7. **Операционная сторона не вторична.**

   Retention, compaction, partition count, replication factor, min ISR, ACL, quotas, reassignments и monitoring — часть backend design, а не «дело DevOps».

---

## Типичные ошибки и антипаттерны

### 1. Случайный key ломает ordering

Плохо:

```java

package demo.kafka;



import java.util.UUID;

import org.springframework.kafka.core.KafkaTemplate;

import org.springframework.stereotype.Service;



@Service

class BadOrderEventPublisher {

    private final KafkaTemplate<String, String> kafkaTemplate;



    BadOrderEventPublisher(KafkaTemplate<String, String> kafkaTemplate) {

        this.kafkaTemplate = kafkaTemplate;

    }



    void publish(String payload) {

        kafkaTemplate.send("orders.events", UUID.randomUUID().toString(), payload);

    }

}

```

Почему ломается: события одного заказа могут попасть в разные partitions. `OrderCreated`, `OrderPaid`, `OrderCancelled` могут быть прочитаны в неправильном порядке.

Лучше:

```java

package demo.kafka;



import org.springframework.kafka.core.KafkaTemplate;

import org.springframework.stereotype.Service;



@Service

class OrderEventPublisher {

    private final KafkaTemplate<String, String> kafkaTemplate;



    OrderEventPublisher(KafkaTemplate<String, String> kafkaTemplate) {

        this.kafkaTemplate = kafkaTemplate;

    }



    void publish(String orderId, String payload) {

        kafkaTemplate.send("orders.events", orderId, payload);

    }

}

```

---

### 2. Auto commit при бизнес-обработке

Плохо:

```properties

enable.auto.commit=true

auto.commit.interval.ms=5000

```

Почему ломается: offset может быть закоммичен до успешной записи в БД или внешнего side effect. При crash сообщение считается обработанным, хотя бизнес-операция не завершилась.

Лучше: commit/ack после успешной обработки, плюс idempotency.

---

### 3. Бесконечный retry poison pill

Плохо:

```java

package demo.kafka;



import org.springframework.kafka.annotation.KafkaListener;

import org.springframework.stereotype.Component;



@Component

class BadListener {

    @KafkaListener(topics = "orders.events", groupId = "billing")

    void listen(String payload) {

        while (true) {

            process(payload);

        }

    }



    private void process(String payload) {

        throw new IllegalArgumentException("bad payload");

    }

}

```

Почему ломается: один плохой record блокирует partition навсегда, lag растёт, downstream может получить retry storm.

Лучше: bounded retry + DLT + alarm.

---

### 4. DLT без владельца и runbook

DLT-topic есть, но никто не знает:

- кто его читает;

- как классифицировать ошибки;

- можно ли replay;

- как исправить payload;

- какие alerts нужны;

- сколько хранить DLT;

- как избежать повторного падения при replay.

> [!danger]

> DLT без runbook — это не resilience, а отложенный инцидент.

---

### 5. Один topic для всех событий

Плохо: `events.all` с десятками event types и разными владельцами.

Почему ломается:

- разный retention нужен разным данным;

- consumers вынуждены фильтровать чужие события;

- schema evolution становится общей проблемой;

- ACL/ownership размыты;

- hot event type влияет на всех;

- replay тяжёлый и грязный.

Лучше: topic по bounded context/contract, например `orders.events`, `payments.events`, `inventory.events`, а не topic на каждый Java-class и не один mega-topic на всё.

---

### 6. Consumer concurrency больше partitions

```properties

spring.kafka.listener.concurrency=20

```

Если topic имеет 6 partitions, максимум 6 listener threads будут реально читать в одной group. Остальные простаивают и добавляют шум. Масштабирование consumer-а начинается с partitioning и processing model, а не с произвольной concurrency.

---

### 7. Верить среднему lag

Средний lag может быть нормальным, пока одна partition отстаёт на миллионы records. Смотреть надо lag by topic-partition и processing latency by partition/key/tenant.

---

## Практика руками

1. **Собери Kafka sandbox через Testcontainers.**

   Создай topic с 3 partitions, отправь 30 records с key=`userId`, выведи partition/offset. Проверяемый результат: события с одинаковым key стабильно попадают в одну partition.

2. **Проверь consumer group parallelism.**

   Запусти 1, 2, 3, 4 consumers на topic с 3 partitions. Проверяемый результат: четвёртый consumer будет idle, а partitions перераспределятся при join/leave.

3. **Сломай и почини offset strategy.**

   Сделай consumer, который пишет в БД и падает до commit offset. Проверяемый результат: сообщение придёт снова. Добавь unique `event_id` — duplicate business effect исчезнет.

4. **Сделай retry + DLT.**

   Для `IllegalArgumentException` отправляй record в DLT без retry, для `TimeoutException` делай 3 retry с backoff. Проверяемый результат: poison pill не блокирует partition бесконечно.

5. **Измерь hot partition.**

   Отправь 90% records с одним key и 10% с разными key. Проверяемый результат: одна partition получит большую часть нагрузки, consumer lag будет неравномерным.

6. **Проверь schema compatibility.**

   На Avro/Protobuf/JSON Schema добавь новое optional поле, потом mandatory без default. Проверяемый результат: увидишь, где compatibility ломается.

7. **Проведи mini incident drill.**

   Останови один consumer, замедли downstream, увеличь payload size, искусственно вызови rebalance. Проверяемый результат: dashboard должен объяснить, почему растёт lag.

---

## Interview questions

1. Что такое Kafka topic, partition и offset? Почему offset не является global id?

2. Какие гарантии ordering даёт Kafka? Что нужно сделать, чтобы события одного заказа пришли по порядку?

3. Чем consumer group отличается от нескольких независимых consumers с разными `group.id`?

4. Что произойдёт, если consumers в group больше, чем partitions?

5. Как работают `acks=all`, replication factor, ISR и `min.insync.replicas`?

6. Почему at-least-once часто является нормальным production default?

7. Что значит exactly-once в Kafka и почему это не равно exactly-once для внешней БД?

8. Как ты будешь диагностировать растущий consumer lag?

9. Когда нужен compacted topic, а когда обычный event topic?

10. Как проектировать retry и DLT, чтобы не получить бесконечный poison-pill loop?

---

## Доп. вопросы по теме: 50 follow-up questions

1. Почему Kafka называется distributed log, а не просто message queue?

2. Что физически хранится в partition log?

3. Почему порядок в Kafka не глобальный?

4. Что произойдёт с ordering, если увеличить число partitions?

5. Как producer выбирает partition при наличии key?

6. Что будет, если key отсутствует?

7. Чем hot partition опасна для consumer lag?

8. Как найти hot key в production?

9. Почему partition count трудно уменьшить?

10. Какие риски у слишком большого числа partitions?

11. Что такое leader replica?

12. Что такое follower replica?

13. Что такое ISR?

14. Как `acks=1` может потерять acknowledged message?

15. Как `acks=all` связан с `min.insync.replicas`?

16. Что произойдёт, если ISR меньше `min.insync.replicas`?

17. Чем producer retry опасен без idempotence?

18. Как работает idempotent producer на концептуальном уровне?

19. Что не покрывает `enable.idempotence=true`?

20. Что такое `transactional.id` и зачем он нужен?

21. Почему Kafka transactions не решают проблему записи в PostgreSQL?

22. Что такое consumer offset commit?

23. Где Kafka хранит committed offsets?

24. Почему auto commit может привести к потере business effect?

25. Почему commit after processing даёт duplicates?

26. Что такое at-most-once?

27. Что такое at-least-once?

28. Что такое effectively-once?

29. Как реализовать idempotent consumer через SQL unique constraint?

30. Когда `topic-partition-offset` плохой idempotency key?

31. Что такое consumer group coordinator?

32. Что вызывает rebalance?

33. Чем cooperative rebalancing лучше eager rebalancing?

34. Зачем static membership?

35. Как `max.poll.interval.ms` связан с long processing?

36. Чем `session.timeout.ms` отличается от `max.poll.interval.ms`?

37. Почему retry внутри listener-а может увеличить lag?

38. Как отличить poison pill от transient failure?

39. Что должно быть в DLT event headers?

40. Как безопасно replay-ить DLT?

41. Чем retention отличается от compaction?

42. Что такое tombstone в compacted topic?

43. Почему compacted topic не гарантирует хранение всей истории?

44. Что такое schema compatibility?

45. Почему mandatory поле без default ломает replay?

46. Когда лучше Avro, а когда Protobuf?

47. Как Kafka Connect отличается от Kafka Streams?

48. Какие Kafka metrics ты вынесешь в SLO dashboard?

49. Почему consumer lag сам по себе не говорит о root cause?

50. Когда Kafka будет архитектурным overkill?

---

## Шпаргалка на 30 секунд

- Kafka = distributed append-only log; topic делится на partitions, ordering только внутри partition.

- Partition key — часть доменного дизайна: он управляет ordering, distribution и hot partitions.

- Consumer group масштабирует чтение: одна partition назначается максимум одному consumer-у внутри группы.

- Offset commit — только checkpoint чтения, не гарантия бизнес-успеха.

- Default backend strategy: at-least-once + idempotent consumer + DLT + observability.

- Kafka EOS покрывает Kafka-to-Kafka границы, но внешняя БД/HTTP требуют outbox/inbox/idempotency.

- Lag диагностируется по partition, processing latency, rebalances, downstream, broker health и error rate.

---

## Что почитать дальше

### Official / English

1. [Apache Kafka Documentation — Introduction and Core Concepts](https://kafka.apache.org/documentation/) — базовая модель topics, partitions, producers, consumers, replication и operations.

2. [Apache Kafka Documentation — Message Delivery Semantics](https://kafka.apache.org/documentation/#semantics) — официальное описание at-least-once, at-most-once, exactly-once и transactions.

3. [Spring for Apache Kafka Reference](https://docs.spring.io/spring-kafka/reference/) — listener containers, error handling, transactions, testing и Spring-specific patterns.

4. [Confluent — Kafka Consumer Design](https://docs.confluent.io/kafka/design/consumer-design.html) — consumer groups, rebalancing и consumer protocol.

5. [Confluent — Message Delivery Guarantees](https://docs.confluent.io/kafka/design/delivery-semantics.html) — хороший разбор delivery semantics и границ guarantees.

6. [Jay Kreps — Exactly-once Support in Apache Kafka](https://medium.com/@jaykreps/exactly-once-support-in-apache-kafka-55e1fdd0a35f) — исторически важный текст про EOS и offset/state consistency.

### Русские ресурсы / Хабр

1. [Хабр — Kafka. Лучшие практики применения. Настройки Producer & Consumer](https://habr.com/ru/articles/853652/) — полезный русскоязычный материал по producer/consumer настройкам и operational нюансам.

2. [Хабр — Глубокое погружение в архитектуру Kafka](https://habr.com/ru/articles/972788/) — хорошо подходит для повторения architecture-level карты: consumer groups, offsets, coordinators.

3. [Хабр — Kafka для начинающих: Основы](https://habr.com/ru/articles/957824/) — нормальный entry-level refresh перед глубокими темами.

4. [Хабр — Kafka для начинающих: Гарантии доставки на практике](https://habr.com/ru/articles/961048/) — полезно после этой заметки, чтобы закрепить delivery/idempotency/outbox на практике.

5. [Хабр — Почему Kafka недостаточно: гарантированная доставка сообщений в распределённых системах](https://habr.com/ru/articles/1012512/) — хороший мост к outbox/inbox и ограничениям Kafka guarantees вне Kafka.

### YouTube / доклады

1. [Confluent — Apache Kafka Transactions: Message Delivery and Exactly-Once Semantics](https://www.youtube.com/watch?v=Ki2D2o9aVl8) — короткий официальный разбор Kafka transactions/EOS.

2. [JUG.ru — Виктор Гамов: разбор семантики exactly once Apache Kafka](https://www.youtube.com/watch?v=PgkRhlUwYyE) — русскоязычный доклад, хорошо ломает мифы про exactly-once.

3. [Confluent — Kafka Tutorials playlist](https://www.youtube.com/playlist?list=PLaJqps0DAycpjPhJJ4_yrxoT-TiddHeHd) — практические видео по producer/consumer, Connect, Streams.

4. [Tim Berglund — Lessons learned from Kafka in production](https://www.youtube.com/watch?v=1vLMuWsfMcA) — production-oriented взгляд, полезен для Senior мышления.

---

## Недостающие смежные темы

- [[08_Integration_Kafka_Redis/Kafka Partitions and Consumer Groups|Kafka Consumer Groups]] — отдельная заметка нужна для rebalance protocols, offset commit, static membership, cooperative assignor и lag diagnostics.

- Kafka Transactions — отдельно разобрать producer transactions, transaction coordinator, fencing, EOS boundaries и Spring Kafka transactions.

- Kafka Streams — DSL, state stores, repartitioning, joins, windowing, changelog topics и exactly-once processing.

- Kafka Connect Debezium CDC — CDC, snapshotting, outbox event router, connector offsets и schema evolution.

- Schema Registry and Compatibility — Avro/Protobuf/JSON Schema, compatibility modes, versioning и rollout strategies.

- DLQ Retry Patterns — retry topics, DLT ownership, replay runbook, poison-pill handling и backoff strategy.

- Kafka Operations — KRaft, broker configs, partition reassignment, quotas, ACL, storage, replication, tiered storage.

- Event Driven Architecture — event notification vs event-carried state transfer, choreography, sagas, consistency boundaries.
