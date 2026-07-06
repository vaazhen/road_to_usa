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

  - "[[08_Integration_Kafka_Redis/Kafka Master Map|Kafka Master Map]]"

  - "[[08_Integration_Kafka_Redis/Kafka Offsets|Kafka Offsets]]"

  - "[[08_Integration_Kafka_Redis/Kafka Delivery Semantics|Kafka Delivery Semantics]]"

  - "[[08_Integration_Kafka_Redis/Kafka Idempotency|Kafka Idempotency]]"

  - "Kafka Transactions"

  - "[[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]]"

  - "[[06_Spring_Enterprise/Spring Testing Strategy|Spring Testing Strategy]]"

  - "[[06_Spring_Enterprise/Testcontainers|Testcontainers]]"

  - "[[12_Observability_Production/Observability Master Map|Observability Master Map]]"

---

# Kafka Partitions and Consumer Groups

## TL;DR

Kafka partition — это упорядоченный append-only shard внутри topic. Kafka гарантирует порядок только внутри одной partition, поэтому выбор key и количество partitions напрямую определяют ordering, parallelism, hot spots и максимум активных consumers в одной consumer group.

Consumer group — это механизм горизонтального чтения: Kafka назначает partitions между consumers так, что в рамках одной group одна partition в один момент времени читается только одним consumer. Если consumers больше, чем partitions, лишние consumers не ускоряют чтение этого topic.

Версия в этой заметке: Apache Kafka 3.x/4.x, Spring for Apache Kafka 3.x/4.x, Java 21+. Для Kafka 4.x отдельно учитывай новый consumer group protocol / next generation rebalance protocol, но базовая модель topic → partition → consumer group assignment остаётся той же.

---

## Mental model

Представь склад с несколькими конвейерными лентами.

Topic — это весь склад заказов. Partition — отдельная лента на складе. Producer кладёт заказ на конкретную ленту. Если у заказа есть key, например `customerId`, один и тот же customer стабильно попадает на одну и ту же ленту. Поэтому все события одного customer идут в одном порядке.

Consumer group — это смена рабочих. Kafka распределяет ленты между рабочими: одна лента не может одновременно обслуживаться двумя рабочими одной смены, иначе они нарушат порядок и начнут спорить, кто какой заказ уже взял. Один рабочий может вести несколько лент. Если рабочих больше, чем лент, часть рабочих будет стоять без работы.

Где метафора ломается так же, как реальная Kafka:

- порядок есть только на одной ленте, глобального порядка по всему складу нет;

- добавление рабочих не ускорит склад, если лент меньше, чем рабочих;

- если одна лента получает 90% заказов, один рабочий перегружен, даже если остальные простаивают — это hot partition;

- перераспределение лент между рабочими временно тормозит работу — это rebalance;

- если ленту позже разделить на большее число лент, старый mapping key → partition может измениться, а строгий порядок по старым ключам уже нельзя считать прежним;

- другая смена рабочих с другим `group.id` читает те же ленты независимо и не мешает первой смене.

> [!important]

> Senior-интуиция: partitions — это одновременно единица ordering, parallelism, storage distribution, replication leadership и consumer assignment. Нельзя обсуждать lag, scaling или ordering без вопроса: **сколько partitions, какой key, какая group и как partitions назначены?**

---

## Как это работает внутри

Kafka topic физически разбит на partitions. Каждая partition — отдельный ordered log с offsets `0, 1, 2...`. Producer отправляет record в topic, Kafka выбирает partition, broker append-ит record в конец partition log, consumer читает records из assigned partitions и коммитит offsets от имени consumer group.

```mermaid

flowchart TD

  A[Producer sends record] --> B{Key exists?}

  B -- yes --> C[Partitioner hashes key]

  B -- no --> D[Partitioner spreads records]

  C --> E[Chosen partition]

  D --> E

  E --> F[Leader broker appends to partition log]

  F --> G[Record gets offset]

  G --> H[Consumer group member reads assigned partition]

  H --> I[Process record]

  I --> J[Commit offset for group]

```

---

### Базовые сущности

| Сущность           | Что это                                       | Senior-нюанс                                                   |
| ------------------ | --------------------------------------------- | -------------------------------------------------------------- |
| Topic              | Логическое имя stream-а событий               | Сам topic не упорядочен глобально, порядок только по partition |
| Partition          | Ordered append-only shard topic-а             | Единица parallelism и ordering                                 |
| Offset             | Позиция record внутри partition               | Offset уникален только в рамках partition                      |
| Record key         | Данные для выбора partition                   | Определяет locality и ordering per key                         |
| Consumer           | Клиент, который читает records                | Consumer в group получает набор partitions                     |
| Consumer group     | Набор consumers с одним `group.id`            | Каждая partition назначается одному member-у group             |
| Group coordinator  | Broker, управляющий group membership          | Хранит состояние group, запускает rebalance                    |
| Partition assignor | Стратегия распределения partitions            | Range/RoundRobin/Sticky/CooperativeSticky дают разный эффект   |
| Rebalance          | Переназначение partitions между consumers     | Может остановить/замедлить processing и увеличить latency      |
| Lag                | Разница между end offsets и committed offsets | Не всегда равен бизнес-задержке                                |

---

### Partition как единица порядка

Kafka гарантирует order только внутри одной partition. Если все события одного aggregate key попадают в одну partition, consumer увидит их в порядке записи в эту partition.

```mermaid

sequenceDiagram

  participant P as Producer

  participant K as Kafka topic orders

  participant C as Consumer group billing

  P->>K: order-1 CREATED key=order-1 -> partition 2 offset 10

  P->>K: order-1 PAID key=order-1 -> partition 2 offset 11

  P->>K: order-2 CREATED key=order-2 -> partition 5 offset 7

  K-->>C: partition 2: CREATED then PAID

  K-->>C: partition 5 independently

```

Если producer пишет related events с разными keys, Kafka не обязана сохранять их относительный порядок. Пример: `OrderCreated` с key=`orderId`, а `PaymentCaptured` с key=`paymentId`. Эти records могут попасть в разные partitions, обрабатываться разными consumers и приехать в downstream в другом порядке.

> [!warning]

> В Kafka нет «глобального порядка topic-а». Если на собесе говорят «Kafka гарантирует порядок сообщений», правильная поправка: **гарантирует порядок records внутри одной partition для чтения одним consumer-ом, при корректном producer config и без нарушения keying model**.

---

### Как producer выбирает partition

Упрощённо:

1. Если record явно содержит partition, producer пишет туда.

2. Если partition не задана, но есть key, partitioner хэширует key и выбирает partition.

3. Если key нет, producer распределяет records без key по partitions так, чтобы получить хорошую batching/throughput модель.

| Сценарий           | Как выбирается partition                       | Что получаешь                | Риск                                         |
| ------------------ | ---------------------------------------------- | ---------------------------- | -------------------------------------------- |
| Explicit partition | `ProducerRecord(topic, partition, key, value)` | Полный контроль              | Жёсткая привязка к topology, легко ошибиться |
| Key-based          | Hash от key                                    | Ordering per key, locality   | Hot key создаёт hot partition                |
| No key             | Producer partitioner распределяет records      | Лучше throughput и batching  | Нет ordering per entity                      |
| Custom partitioner | Свой `Partitioner`                             | Контроль под доменную модель | Нужно тестировать баланс и compatibility     |

Минимальный producer с key-based partitioning:

```java

package demo.kafka;



import java.util.Properties;

import org.apache.kafka.clients.producer.KafkaProducer;

import org.apache.kafka.clients.producer.ProducerConfig;

import org.apache.kafka.clients.producer.ProducerRecord;

import org.apache.kafka.common.serialization.StringSerializer;



public final class KeyedOrderProducer {

    public static void main(String[] args) {

        Properties props = new Properties();

        props.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");

        props.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());

        props.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());

        props.put(ProducerConfig.ACKS_CONFIG, "all");

        props.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, "true");



        try (KafkaProducer<String, String> producer = new KafkaProducer<>(props)) {

            String orderId = "order-42";

            producer.send(new ProducerRecord<>("orders", orderId, "CREATED"));

            producer.send(new ProducerRecord<>("orders", orderId, "PAID"));

            producer.flush();

        }

    }

}

```

---

### Consumer group как единица масштабирования

Одна consumer group читает topic совместно. Kafka назначает partitions членам group. Для одного topic-а максимальный параллелизм обычного consumer group чтения равен количеству partitions.

| Partitions | Consumers в одной group | Что будет                                                  |
| ---------: | ----------------------: | ---------------------------------------------------------- |
|         12 |                       1 | Один consumer читает все 12 partitions                     |
|         12 |                       3 | Обычно каждый читает примерно 4 partitions                 |
|         12 |                      12 | Максимальный parallelism: примерно 1 partition на consumer |
|         12 |                      20 | 8 consumers останутся без partitions по этому topic        |
|         12 | 2 groups по 3 consumers | Каждая group независимо прочитает все records              |

```mermaid

flowchart LR

  subgraph Topic[orders topic]

    P0[partition 0]

    P1[partition 1]

    P2[partition 2]

    P3[partition 3]

  end

  subgraph GroupA[group billing]

    C1[consumer A1]

    C2[consumer A2]

  end

  subgraph GroupB[group analytics]

    C3[consumer B1]

    C4[consumer B2]

  end

  P0 --> C1

  P1 --> C1

  P2 --> C2

  P3 --> C2

  P0 -.independent copy.-> C3

  P1 -.independent copy.-> C3

  P2 -.independent copy.-> C4

  P3 -.independent copy.-> C4

```

> [!tip]

> Если lag растёт, добавление pods помогает только при трёх условиях: есть свободные partitions, processing упирается в CPU/consumer throughput, а не в downstream, и rebalance/assignment не создаёт больше паузы, чем пользы.

---

### Partition assignment

Partition assignor решает, какой consumer получит какие partitions. Это не мелочь: assignment влияет на fairness, локальность, количество перемещаемых partitions при rebalance и stop-the-world эффект.

| Assignor                    | Идея                                     | Плюсы                            | Минусы                                     | Когда помнить                              |
| --------------------------- | ---------------------------------------- | -------------------------------- | ------------------------------------------ | ------------------------------------------ |
| `RangeAssignor`             | Делит partitions по диапазонам per topic | Хорош для co-partitioned topics  | Может давать перекос при нескольких topics | Исторический/default-compatible сценарий   |
| `RoundRobinAssignor`        | Раскладывает partitions по кругу         | Часто ровнее по количеству       | Может ломать locality между topics         | Простое равномерное распределение          |
| `StickyAssignor`            | Сохраняет прежние assignments            | Меньше миграций partitions       | Rebalance всё ещё eager                    | Стабильность при изменениях group          |
| `CooperativeStickyAssignor` | Incremental cooperative rebalance        | Меньше stop-the-world            | Требует совместимой rolling-настройки      | Kubernetes, частые rolling deploys         |
| Custom assignor             | Своя стратегия                           | Можно учитывать rack/domain/cost | Сложность и риск bugs                      | Редко, только при доказанной необходимости |

В Kafka consumer configs для `partition.assignment.strategy` официально указывается список assignor-ов. В актуальных версиях default содержит `[RangeAssignor, CooperativeStickyAssignor]`: фактически используется `RangeAssignor`, но это позволяет rolling upgrade к cooperative strategy удалением `RangeAssignor` из списка.

---

### Rebalance: что реально происходит

Rebalance запускается, когда group membership или metadata меняются:

- consumer joined group;

- consumer left group;

- consumer heartbeat/session истёк;

- consumer слишком долго не вызывал `poll()` и нарушил `max.poll.interval.ms`;

- изменилось количество partitions;

- изменились subscribed topics;

- broker/coordinator события изменили состояние group.

```mermaid

sequenceDiagram

  participant C1 as Consumer 1

  participant C2 as Consumer 2

  participant GC as Group Coordinator

  participant T as Topic partitions

  C1->>GC: JoinGroup group=orders

  GC-->>C1: assignment p0,p1,p2,p3

  C2->>GC: JoinGroup group=orders

  GC->>C1: revoke some partitions

  GC->>C2: assign partitions

  C1->>T: continue with remaining partitions

  C2->>T: start reading assigned partitions

```

В eager rebalance consumers обычно сначала отзывают все partitions, group пересобирается, потом partitions назначаются заново. В cooperative rebalance consumers могут отдавать только partitions, которые реально нужно переместить, уменьшая паузу обработки.

> [!danger]

> Rebalance storm — это production-инцидент, а не «Kafka шумит». Симптомы: скачущий lag, repeated `Revoking partitions`, низкий throughput, растущая latency, пустые CPU-графики у части consumers, повторная обработка records после revoke.

---

### Static membership

Static membership (`group.instance.id`) помогает контейнерным приложениям переживать быстрые рестарты без полного group churn. Consumer получает стабильную identity внутри group, и coordinator может не считать его новым member-ом при коротком restart.

| Подход             | Что происходит при restart pod-а                      | Риск                                |
| ------------------ | ----------------------------------------------------- | ----------------------------------- |
| Dynamic membership | Consumer исчез и появился как новый member            | Лишние rebalances                   |
| Static membership  | Consumer сохраняет identity через `group.instance.id` | Нужно гарантировать уникальность id |

В Kubernetes `group.instance.id` нельзя делать одинаковым для всех replicas. Обычно используют hostname/pod name через env var.

---

### Heartbeat, poll и max.poll.interval

Kafka consumer group держится на двух разных сигналах:

| Настройка                               | Что контролирует                     | Типичный сбой                                  |
| --------------------------------------- | ------------------------------------ | ---------------------------------------------- |
| `session.timeout.ms`                    | Сколько coordinator ждёт heartbeats  | Consumer считается мёртвым                     |
| `heartbeat.interval.ms`                 | Частота heartbeat в classic protocol | Слишком редко — риск false failure             |
| `max.poll.interval.ms`                  | Максимальный интервал между `poll()` | Processing слишком долгий, consumer kicked out |
| `max.poll.records`                      | Размер batch из `poll()`             | Слишком большой batch не успевает обработаться |
| `fetch.min.bytes` / `fetch.max.wait.ms` | Fetch batching/latency trade-off     | Latency или inefficient fetch                  |

Если consumer обрабатывает batch 10 минут, а `max.poll.interval.ms=5m`, он может быть исключён из group, partitions уйдут другому consumer-у, а текущий потом попытается commit-ить offsets уже не владея partitions.

---

### Spring Kafka: concurrency и partitions

В Spring Kafka `concurrency` создаёт несколько Kafka consumer threads/containers внутри одного application instance. Но магии больше partitions не появляется.

```java

package demo.kafka;



import org.springframework.context.annotation.Bean;

import org.springframework.context.annotation.Configuration;

import org.springframework.kafka.config.ConcurrentKafkaListenerContainerFactory;

import org.springframework.kafka.core.ConsumerFactory;

import org.springframework.kafka.listener.ContainerProperties;



@Configuration

class KafkaConsumerConfig {

    @Bean

    ConcurrentKafkaListenerContainerFactory<String, String> kafkaListenerContainerFactory(

            ConsumerFactory<String, String> consumerFactory

    ) {

        var factory = new ConcurrentKafkaListenerContainerFactory<String, String>();

        factory.setConsumerFactory(consumerFactory);

        factory.setConcurrency(6);

        factory.getContainerProperties().setAckMode(ContainerProperties.AckMode.MANUAL);

        return factory;

    }

}

```

| Topic partitions | Pods | `concurrency` per pod | Total consumers | Реальный максимум active consumers |
| ---------------: | ---: | --------------------: | --------------: | ---------------------------------: |
|               12 |    2 |                     3 |               6 |                                  6 |
|               12 |    4 |                     6 |              24 |                                 12 |
|                3 |   10 |                     2 |              20 |                                  3 |

> [!warning]

> `concurrency=20` при topic с 6 partitions не ускорит consumer. Оно создаст лишние consumer threads, часть которых не получит partitions.

---

### Key design: главный архитектурный выбор

Partition key — это не техническая мелочь, а часть domain design.

| Требование                                                 | Хороший key                          | Почему                                   |
| ---------------------------------------------------------- | ------------------------------------ | ---------------------------------------- |
| Строгий порядок событий заказа                             | `orderId`                            | Все события заказа идут в одну partition |
| События пользователя должны обрабатываться последовательно | `userId`                             | User-level serialization                 |
| Максимальный throughput без order per entity               | `null` или random key                | Равномернее batching/distribution        |
| Anti-hotspot для крупных tenants                           | `tenantId + bucket`                  | Размазывает тяжёлый tenant               |
| Join двух topics в stream processing                       | Один и тот же key и partitions count | Co-partitioning                          |

Плохой key создаёт одну из двух проблем:

- слишком широкий key, например `country`, даёт hot partitions;

- слишком случайный key ломает ordering по aggregate.

---

### Hot partitions

Hot partition — это partition, куда попадает непропорционально много traffic или тяжёлых records. Внешне это выглядит как «consumer group не догоняет», хотя большая часть partitions читается нормально.

```mermaid

flowchart TD

  A[Producer traffic] --> B{Partition key distribution}

  B --> C[p0 5%]

  B --> D[p1 5%]

  B --> E[p2 80% hot]

  B --> F[p3 10%]

  E --> G[One consumer overloaded]

  C --> H[Other consumers idle]

  D --> H

  F --> H

```

Диагностика:

- lag по partition, а не только group aggregate;

- records/sec per partition;

- bytes/sec per partition;

- processing latency per partition;

- key cardinality и top keys;

- consumer assignment: нет ли одного consumer-а с hot partition и ещё несколькими тяжёлыми partitions.

---

### Увеличение количества partitions

Добавить partitions можно, уменьшить их количество штатно нельзя без пересоздания topic. Увеличение partitions меняет mapping key → partition для части keys, если используется стандартный hash по количеству partitions.

| Операция                        | Можно?                           | Senior-нюанс                                                        |
| ------------------------------- | -------------------------------- | ------------------------------------------------------------------- |
| Increase partitions             | Да                               | Может сломать ordering assumptions для новых records по key mapping |
| Decrease partitions             | Нет штатно                       | Обычно нужен новый topic и migration                                |
| Change replication factor       | Да через reassignment            | Это не меняет consumer parallelism                                  |
| Move partitions between brokers | Да                               | Может нагрузить network/disk                                        |
| Split hot key                   | Только через domain/key redesign | Просто добавить partitions часто не помогает                        |

Команда:

```bash

kafka-topics --bootstrap-server localhost:9092 --alter --topic orders --partitions 24

```

> [!danger]

> Нельзя автоматически лечить hot partition командой `--partitions +N`. Если hot key один, новые partitions будут пустыми, а hot key продолжит попадать в одну partition.

---

### assign vs subscribe

Kafka consumer может читать двумя способами:

| Метод                | Участвует в consumer group rebalance | Когда использовать                                                   |
| -------------------- | ------------------------------------ | -------------------------------------------------------------------- |
| `subscribe(topics)`  | Да                                   | Обычный production consumer group                                    |
| `assign(partitions)` | Нет                                  | Тесты, replay, diagnostic tools, ручное чтение конкретных partitions |

Plain Java пример ручного assignment:

```java

package demo.kafka;



import java.time.Duration;

import java.util.List;

import java.util.Properties;

import org.apache.kafka.clients.consumer.ConsumerConfig;

import org.apache.kafka.clients.consumer.KafkaConsumer;

import org.apache.kafka.common.TopicPartition;

import org.apache.kafka.common.serialization.StringDeserializer;



public final class AssignedPartitionReader {

    public static void main(String[] args) {

        Properties props = new Properties();

        props.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");

        props.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());

        props.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());

        props.put(ConsumerConfig.GROUP_ID_CONFIG, "debug-reader");

        props.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, "false");



        try (KafkaConsumer<String, String> consumer = new KafkaConsumer<>(props)) {

            TopicPartition partition = new TopicPartition("orders", 0);

            consumer.assign(List.of(partition));

            consumer.seekToBeginning(List.of(partition));

            consumer.poll(Duration.ofSeconds(1)).forEach(record ->

                    System.out.printf("%s-%d@%d key=%s value=%s%n",

                            record.topic(), record.partition(), record.offset(), record.key(), record.value())

            );

        }

    }

}

```

---

### Диагностика через CLI

Посмотреть partitions topic-а:

```bash

kafka-topics --bootstrap-server localhost:9092 --describe --topic orders

```

Посмотреть consumer group:

```bash

kafka-consumer-groups --bootstrap-server localhost:9092 --describe --group billing-service

```

Типичный вывод важен не сам по себе, а по вопросам:

| Поле             | Что проверить                              |
| ---------------- | ------------------------------------------ |
| `TOPIC`          | Та ли topic/group пара                     |
| `PARTITION`      | Есть ли lag только на отдельных partitions |
| `CURRENT-OFFSET` | Где committed checkpoint                   |
| `LOG-END-OFFSET` | До куда broker уже записал                 |
| `LAG`            | Отставание по partition                    |
| `CONSUMER-ID`    | Нет ли пустых/лишних consumers             |
| `HOST`           | Не перекошено ли всё на один pod/node      |
| `CLIENT-ID`      | Можно ли связать с метриками приложения    |

---

## Senior answer (30-60 секунд на собесе)

Kafka partition — это ordered log shard внутри topic. Порядок гарантируется только в рамках одной partition, поэтому producer key определяет, какие events будут обрабатываться последовательно, а количество partitions ограничивает максимальный parallelism consumer group.

Consumer group — это набор consumers с одним `group.id`, между которыми Kafka распределяет partitions. Внутри одной group конкретная partition назначается только одному consumer-у, поэтому если consumers больше partitions, лишние consumers простаивают.

Под капотом group coordinator управляет membership, heartbeats, assignment strategy и rebalances. Consumer читает assigned partitions, обрабатывает records и коммитит offsets как checkpoint group progress.

Ломается это на hot partitions, неправильном key, слишком большом batch processing относительно `max.poll.interval.ms`, rebalance storms, overscaling pods сверх partitions, auto commit до side effects и неверном ожидании глобального order. Trade-off partitions: больше partitions дают parallelism, но увеличивают metadata, open files, rebalancing cost, recovery time и операционную сложность. Не надо бездумно увеличивать partitions, если проблема в hot key, downstream bottleneck или плохой обработке внутри consumer-а.

---

## Production case

Симптом: после маркетинговой акции lag consumer group `loyalty-score-service` вырос с нуля до 18 миллионов records. Команда подняла replicas с 6 до 30, но lag почти не снижался. CPU у большинства pods был низкий, один pod постоянно держал CPU 100%, database writes были неровными.

Гипотезы:

1. Kafka cluster не отдаёт данные достаточно быстро.

2. Слишком маленький `max.poll.records`.

3. Медленная база данных.

4. Неправильное количество partitions.

5. Hot partition из-за плохого partition key.

Как проверяли:

```bash

kafka-topics --bootstrap-server prod-kafka:9092 --describe --topic loyalty-events

kafka-consumer-groups --bootstrap-server prod-kafka:9092 --describe --group loyalty-score-service

```

Нашли:

- topic `loyalty-events` имел 12 partitions;

- replicas стало 30, но active consumers было максимум 12;

- 11 partitions имели lag около нуля;

- partition `7` имела почти весь lag;

- top keys показали, что key был `tenantId`, а один крупный tenant генерировал 80% traffic;

- все events tenant-а попадали в одну partition.

Root cause: partition key был слишком крупнозернистым. Использовали `tenantId`, чтобы сохранить порядок внутри tenant-а, но доменной необходимости в полном tenant-level ordering не было. Нужен был order по `customerId` внутри tenant-а, а не один глобальный поток на tenant.

Плохая схема:

```java

String key = event.tenantId();

kafkaTemplate.send("loyalty-events", key, event);

```

Фикс:

1. Создали новый topic `loyalty-events-v2` с 48 partitions.

2. Изменили key на `tenantId + ':' + customerId`.

3. Для особо тяжёлых системных событий добавили отдельный event type/topic, чтобы не мешать customer events.

4. Добавили dual-write на короткое окно через outbox publisher.

5. Перевели consumer group на v2.

6. Для старого topic сделали controlled drain.

Новая схема:

```java

package demo.kafka;



record LoyaltyEvent(String tenantId, String customerId, String type) {

}



final class LoyaltyPartitionKey {

    static String keyFor(LoyaltyEvent event) {

        return event.tenantId() + ":" + event.customerId();

    }

}

```

Что предотвратило повтор:

- добавили метрики lag per partition, not only total lag;

- добавили dashboard по top keys и key cardinality;

- ввели ADR: для каждого Kafka topic-а обязательно описывать partition key и ordering contract;

- добавили load test с skewed key distribution;

- ограничили autoscaling: HPA смотрит не только total lag, но и partitions count / active consumers / lag distribution;

- добавили runbook: «lag растёт — сначала проверить partition skew и downstream bottleneck, потом увеличивать replicas».

---

## Что упускают на Middle, но обязаны знать на Senior

### 1. Количество consumers не может превысить полезный parallelism partitions

Middle-ответ: «Если lag растёт, добавим consumers».

Senior-ответ: «Сначала проверим partitions count, assignment, lag per partition, hot keys и downstream bottleneck. Если topic имеет 6 partitions, 30 consumers в одной group не дадут 30-way parallelism».

---

### 2. Partition key — это domain contract, а не случайный technical field

Key определяет ordering, locality и hot spots. Ошибка в key часто требует нового topic-а и migration, потому что сменить keying contract без последствий для downstream нельзя.

---

### 3. Rebalance — это latency event

Rebalance может остановить обработку, вызвать повторную обработку, сбросить локальные caches, прервать batch, потерять in-memory state и создать волну retries. Senior знает eager vs cooperative rebalancing, static membership и влияние Kubernetes rolling deploys.

---

### 4. Lag нужно читать per partition и вместе с processing latency

Aggregate lag скрывает hot partition. Lag 1 млн на одной partition хуже, чем 1 млн равномерно по 100 partitions, потому что первый случай ограничен одним consumer thread.

---

### 5. Увеличение partitions — почти irreversible architectural action

Partitions можно увеличить, но нельзя просто уменьшить. Увеличение может изменить key-to-partition mapping, увеличить metadata overhead, rebalancing cost, file handles, replication work и recovery time.

---

### 6. `max.poll.interval.ms` — это не timeout Kafka fetch, а guard against stuck processing

Если обработка batch-а занимает дольше `max.poll.interval.ms`, consumer может быть исключён из group. Это частая причина rebalance storms в сервисах с тяжёлой бизнес-логикой.

---

### 7. Spring Kafka `concurrency` масштабирует consumer threads, а не Kafka partitions

`concurrency` полезен, пока total consumers ≤ partitions. После этого он создаёт idle consumers. Senior всегда считает total consumers = pods × concurrency.

---

## Типичные ошибки и антипаттерны

### 1. Overscaling consumers сверх partitions

Плохо:

```yaml

spring:

  kafka:

    listener:

      concurrency: 20

```

При 4 pods и topic с 12 partitions это создаёт 80 consumer instances на 12 partitions. Полезно работать будут максимум 12.

Правильный расчёт:

```text

useful_consumers <= partitions_for_topic

pods * concurrency <= partitions_for_topic

```

---

### 2. Key с низкой cardinality

Плохо:

```java

String key = event.country();

kafkaTemplate.send("payments", key, event);

```

Почему ломается: если 80% traffic из одной страны, одна partition получает 80% нагрузки. Это hot partition.

Лучше:

```java

String key = event.country() + ":" + event.accountId();

kafkaTemplate.send("payments", key, event);

```

Но только если порядок нужен по account, а не по country.

---

### 3. Случайный key при требовании order per aggregate

Плохо:

```java

String key = java.util.UUID.randomUUID().toString();

kafkaTemplate.send("orders", key, event);

```

Почему ломается: `OrderCreated`, `OrderPaid`, `OrderCancelled` одного заказа могут попасть в разные partitions и обработаться в разном порядке.

Лучше:

```java

String key = event.orderId();

kafkaTemplate.send("orders", key, event);

```

---

### 4. Долгая обработка batch-а без настройки poll loop

Плохо:

```java

@org.springframework.kafka.annotation.KafkaListener(topics = "reports", groupId = "report-worker")

public void handle(String payload) throws InterruptedException {

    Thread.sleep(600_000);

    // heavy report generation

}

```

Почему ломается: consumer долго не возвращается к `poll()`, нарушает `max.poll.interval.ms`, coordinator запускает rebalance.

Варианты фикса:

- уменьшить `max.poll.records`;

- вынести тяжёлую работу в отдельный controlled executor и использовать pause/resume;

- увеличить `max.poll.interval.ms` осознанно;

- разделить heavy/light topics;

- сделать job orchestration вместо Kafka listener как worker lock.

---

### 5. Auto commit до завершения side effect

Плохо:

```properties

enable.auto.commit=true

auto.commit.interval.ms=5000

```

Если consumer прочитал batch, auto-commit прошёл, а запись в DB упала, после restart records могут быть пропущены для этой group.

Лучше для бизнес-событий:

```properties

enable.auto.commit=false

```

И commit после успешного side effect / transaction boundary.

---

### 6. Один topic для тяжёлых и лёгких событий с одним key contract

Плохо: topic `customer-events` содержит `PROFILE_VIEWED`, `EMAIL_OPENED`, `MONTHLY_REPORT_REBUILD`, `GDPR_EXPORT_REQUEST`. Последние два типа тяжёлые и блокируют partitions, где рядом лежат лёгкие события.

Лучше: разделить поток по processing profile или routing topic-ам, если SLO и consumer strategy разные.

---

### 7. Тесты используют production-like group.id

Плохо:

```properties

spring.kafka.consumer.group-id=payment-service

```

в integration tests против shared Kafka.

Почему ломается: тестовый consumer вступает в real group, вызывает rebalance, забирает partitions или коммитит offsets.

Лучше:

```java

String groupId = "payment-service-test-" + java.util.UUID.randomUUID();

```

---

## Практика руками

### 1. Доказать лимит parallelism partitions

Создай topic с 3 partitions и запусти 10 consumers с одним `group.id`. Проверяемый результат: в `kafka-consumer-groups --describe` только 3 consumers получат partitions, остальные будут idle.

---

### 2. Поймать hot partition

Сгенерируй 100 000 records, где 80% имеют key=`tenant-big`, остальные равномерные. Проверь lag per partition и distribution по `kafka-consumer-groups --describe`. Проверяемый результат: одна partition отстаёт существенно сильнее.

---

### 3. Проверить ordering per key

Отправь `CREATED`, `PAID`, `SHIPPED` для одного `orderId` с одинаковым key. Потом отправь те же events со случайным key. Проверяемый результат: в первом случае order сохраняется в одной partition, во втором может нарушиться при parallel consumers.

---

### 4. Смоделировать rebalance storm

Поставь `max.poll.interval.ms=10000`, `max.poll.records=500`, а обработку каждого record сделай медленной. Проверяемый результат: consumer будет вылетать из group, в логах появятся revoke/assign циклы.

---

### 5. Сравнить Range и RoundRobin assignment

Создай consumer group, читающую два topics с разным количеством partitions. Запусти с `RangeAssignor`, потом с `RoundRobinAssignor`. Проверяемый результат: увидишь разную равномерность assignment-а.

---

### 6. Проверить Spring Kafka concurrency

Topic: 4 partitions. Запусти 1 pod с `concurrency=10`. Проверяемый результат: active listener threads с partitions будет максимум 4.

---

### 7. Сделать безопасный тестовый consumer через `assign`

Напиши диагностический reader, который использует `assign()` и `seekToBeginning()`, а не `subscribe()`. Проверяемый результат: он не вступает в consumer group и не вызывает rebalance.

---

## Interview questions

1. Что такое Kafka partition и почему Kafka не гарантирует глобальный order по topic?

2. Почему максимальное число активных consumers в одной group ограничено количеством partitions?

3. Что произойдёт, если consumers в group больше, чем partitions topic-а?

4. Как producer выбирает partition для record с key и без key?

5. Чем consumer group отличается от отдельного consumer-а с manual `assign()`?

6. Что такое rebalance и какие события его запускают?

7. Чем eager rebalance отличается от cooperative rebalance?

8. Почему hot partition нельзя всегда вылечить увеличением количества consumers?

9. Что будет, если увеличить количество partitions у topic-а с key-based ordering?

10. Как `max.poll.interval.ms` связан с долгой обработкой records?

---

### Дополнительные follow-up questions — 50

1. Почему offset `42` в partition `0` и offset `42` в partition `1` — разные records?

2. Что именно хранится в `__consumer_offsets`?

3. Почему committed offset — это usually next offset, а не last processed offset?

4. Как отличить lag из-за медленной Kafka от lag из-за медленной business processing?

5. Почему aggregate lag может скрывать production-инцидент?

6. Какие метрики нужны, чтобы увидеть hot partition?

7. Почему key=`tenantId` может быть плохим решением для multi-tenant SaaS?

8. Когда key=`tenantId` наоборот оправдан?

9. Как выбрать key для order lifecycle events?

10. Как выбрать key для user activity stream?

11. Почему random key ломает ordering per aggregate?

12. Почему null key может быть хорош для telemetry?

13. Что будет с ordering, если producer retries включены, а idempotence выключена?

14. Как partitions связаны с broker leadership?

15. Почему replication factor не увеличивает consumer parallelism?

16. Почему добавление partitions может изменить key distribution?

17. Можно ли уменьшить partitions у topic-а?

18. Как безопасно мигрировать topic на другое количество partitions?

19. Что такое co-partitioning и зачем оно Kafka Streams?

20. Почему два topics для join должны иметь совместимый key и partition count?

21. Чем `subscribe()` отличается от `assign()`?

22. Почему `assign()` полезен в автотестах и debug tools?

23. Как `group.id` влияет на независимость чтения?

24. Что произойдёт, если два разных сервиса случайно используют один `group.id`?

25. Почему в тестах нельзя использовать production `group.id`?

26. Что такое group coordinator?

27. Что такое consumer generation?

28. Почему commit может упасть после rebalance?

29. Что такое partition revoke callback и что в нём нужно делать?

30. Что такое partition assign callback и что в нём полезно инициализировать?

31. Чем `RangeAssignor` может быть плох при нескольких topics?

32. Когда `RoundRobinAssignor` даёт более ровное распределение?

33. Что пытается сохранить `StickyAssignor`?

34. Почему `CooperativeStickyAssignor` лучше для rolling deploys?

35. Что такое static membership?

36. Как выбрать `group.instance.id` в Kubernetes?

37. Что случится при дублировании `group.instance.id`?

38. Как связаны `session.timeout.ms` и `heartbeat.interval.ms`?

39. Почему `heartbeat.interval.ms` обычно должен быть меньше `session.timeout.ms`?

40. Чем `session.timeout.ms` отличается от `max.poll.interval.ms`?

41. Почему слишком большой `max.poll.records` может вызвать rebalance?

42. Как использовать `pause()`/`resume()` для backpressure?

43. Почему нельзя просто обрабатывать все records из batch-а в параллельном executor-е и commit-ить конец batch-а?

44. Как сохранить ordering внутри partition при parallel processing?

45. Что такое partition affinity в consumer processing?

46. Как consumer group ведёт себя при добавлении partitions к subscribed topic?

47. Почему увеличение partitions может увеличить latency producer-а или metadata overhead?

48. Какие признаки у rebalance storm в логах и метриках?

49. Как HPA по Kafka lag может сделать хуже?

50. Какие вопросы нужно задать перед созданием нового Kafka topic-а?

---

## Шпаргалка на 30 секунд

- Partition = ordered log shard. Order только внутри partition.

- Key определяет partition, а значит ordering, locality и риск hot partition.

- Consumer group распределяет partitions: одна partition → один consumer внутри group.

- Useful consumers ≤ partitions. Pods × concurrency сверх partitions не ускоряют чтение.

- Rebalance перераспределяет partitions и может быть latency incident.

- Lag смотри per partition, вместе с processing latency, assignment и downstream health.

- Увеличение partitions почти irreversible и может изменить key-to-partition mapping.

- Для Kubernetes помни cooperative rebalancing и static membership.

---

## Что почитать дальше

### Официальные и англоязычные

1. [Apache Kafka Documentation — Consumer Configs](https://kafka.apache.org/41/configuration/consumer-configs/) — точные настройки `group.id`, `partition.assignment.strategy`, `max.poll.interval.ms`, heartbeat/session и defaults.

2. [Apache Kafka Documentation — Introduction / Design](https://kafka.apache.org/documentation/) — базовая модель topics, partitions, logs, consumers и delivery semantics от первоисточника.

3. [Confluent — Kafka Consumer Design](https://docs.confluent.io/kafka/design/consumer-design.html) — понятное объяснение consumer groups, offsets и rebalancing на production-языке.

4. [Confluent — Kafka Rebalancing Explained](https://www.confluent.io/learn/kafka-rebalancing/) — хороший разбор triggers/effects/mitigation для rebalances.

5. [Spring Kafka Reference — Message Listener Containers](https://docs.spring.io/spring-kafka/reference/kafka/receiving-messages/message-listener-container.html) — concurrency, listener containers, ack modes и Spring-specific нюансы.

6. [Spring Kafka Reference — @KafkaListener](https://docs.spring.io/spring-kafka/reference/kafka/receiving-messages/listener-annotation.html) — как listener methods реально подключаются к consumer containers.

7. [KIP-429 — Incremental Cooperative Rebalancing](https://cwiki.apache.org/confluence/display/KAFKA/KIP-429%3A+Kafka+Consumer+Incremental+Rebalance+Protocol) — глубина по cooperative rebalance.

8. [KIP-848 — The Next Generation of the Consumer Rebalance Protocol](https://cwiki.apache.org/confluence/display/KAFKA/KIP-848%3A+The+Next+Generation+of+the+Consumer+Rebalance+Protocol) — полезно для Kafka 4.x и Staff-level обсуждения.

### Русские ресурсы

1. [Хабр / Slurm — «Кафка, часть 2: Поднимаем consumer'ы»](https://habr.com/ru/companies/slurm/articles/718728/) — простой разбор partitions vs consumers с картинками и сценариями.

2. [Хабр / Datanomica — «Stop the world в Kafka или спасти рядового consumer»](https://habr.com/ru/companies/datanomica/articles/743112/) — практичный текст про rebalance как production-проблему.

3. [Хабр / Ozon Tech — «Kafka: ребалансировка изнутри»](https://habr.com/ru/companies/ozontech/articles/910568/) — глубже про ребалансировку и термины group/partition/consumer.

4. [Хабр / Kuper — «Kafka за 20 минут. Ментальная модель и как с ней работать»](https://habr.com/ru/companies/kuper/articles/738634/) — хорошая ментальная модель Kafka log/topic/consumer.

5. [Хабр / OTUS — «Управление отставанием lag в Kafka Consumers»](https://habr.com/ru/companies/otus/articles/905804/) — полезно про lag, pause/resume и backpressure.

6. YouTube-поиск: `JUG.ru Kafka consumer groups rebalance`, `HighLoad Kafka consumer groups`, `Ozon Tech Kafka ребалансировка` — ищи доклады с production-разбором, а не короткие tutorial-видео.

---

## Недостающие смежные темы

- [[08_Integration_Kafka_Redis/Kafka Offsets|Kafka Offsets]] — нужна отдельная заметка про committed offsets, position, reset, commit timing и replay.

- [[08_Integration_Kafka_Redis/Kafka Delivery Semantics|Kafka Delivery Semantics]] — partitions/groups без delivery semantics не отвечают на вопрос про duplicates/loss.

- [[08_Integration_Kafka_Redis/Kafka Idempotency|Kafka Idempotency]] — consumer group не избавляет от дублей; нужна business idempotency.

- Kafka Rebalancing Deep Dive — отдельная тема для eager/cooperative/static membership/KIP-848.

- Kafka Producer Partitioning — отдельная тема про partitioner, key hashing, sticky partitioning и batching.

- Kafka Lag and Backpressure — отдельная production-тема про lag per partition, pause/resume, HPA и downstream bottlenecks.

- Kafka Topic Design — naming, partition count, retention, compaction, schema, ownership и SLO topic-а.

- Kafka Streams Co-partitioning — рядом спрашивают, если речь идёт про joins, state stores и repartition topics.
