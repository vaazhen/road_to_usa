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

  - "[[08_Integration_Kafka_Redis/Kafka Master Map|Kafka Master Map]]"

  - "[[08_Integration_Kafka_Redis/Kafka Delivery Semantics|Kafka Delivery Semantics]]"

  - "[[08_Integration_Kafka_Redis/Kafka Idempotency|Kafka Idempotency]]"

  - "[[08_Integration_Kafka_Redis/Kafka Partitions and Consumer Groups|Kafka Consumer Groups]]"

  - "Kafka Transactions"

  - "[[06_Spring_Enterprise/Spring Testing Strategy|Spring Testing Strategy]]"

  - "[[06_Spring_Enterprise/Testcontainers|Testcontainers]]"

  - "[[12_Observability_Production/Observability Master Map|Observability Master Map]]"

---

# Kafka Offsets

## TL;DR

Kafka offset — это позиция record внутри конкретной partition. Consumer group хранит committed offset как durable checkpoint: **следующий offset, с которого нужно продолжить чтение**, а не «последний обработанный record».

На Senior-уровне важно различать `position`, `committed offset`, `end offset`, `lag`, `auto.offset.reset`, rebalance и момент commit. Почти все production-баги с Kafka consumer-ами возникают не из-за Kafka, а из-за неправильного ответа на вопрос: **когда мы имеем право сказать Kafka, что side effect уже безопасно выполнен?**

Версия в этой заметке: Apache Kafka 3.x/4.x, Spring for Apache Kafka 3.x/4.x, Java 21+. В Kafka 4.x дополнительно важно помнить про новый consumer rebalance protocol, но базовая семантика offset-ов остаётся той же.

---

## Mental model

Представь длинную ленту чеков в кассовом аппарате. Каждый чек прибит к ленте и имеет номер: `0`, `1`, `2`, `3`... Это partition log и offsets.

Consumer — бухгалтер, который читает чеки и переносит их в свою учётную систему. У него есть три разных закладки:

- **position** — где сейчас лежит палец бухгалтера после последнего `poll()`: «следующий чек, который он потенциально прочитает»;

- **committed offset** — номер, записанный в сейфе: «если бухгалтер упадёт в обморок, новый бухгалтер начнёт отсюда»;

- **end offset** — край ленты: «до какого номера касса уже напечатала чеки».

Если бухгалтер прочитал чек `100`, перенёс его в учётную систему и записал в сейф `101`, это значит: «всё до `100` включительно уже обработано, продолжать с `101`». Если он записал `101` до переноса в учёт — при падении чек потеряется. Если перенёс в учёт, но не записал `101` — после падения новый бухгалтер повторит перенос.

Где метафора ломается так же, как реальная Kafka:

- сейф хранит только один номер на `(consumer group, topic, partition)`, а не статус каждого record;

- Kafka не знает, что такое «перенёс в учётную систему» — БД, HTTP, файл, другой Kafka topic живут отдельно;

- если старые чеки физически выкинули по retention, старая закладка может указывать в пустоту;

- если несколько бухгалтеров в одной группе, каждый partition в момент времени назначен одному бухгалтеру;

- если бухгалтер читает пачками и работает асинхронно, нельзя просто закоммитить конец пачки, пока середина ещё не обработана.

---

## Как это работает внутри

Offset существует только внутри partition. Offset `42` в topic `orders`, partition `0` и offset `42` в partition `1` — разные records. Глобального offset-а на весь topic нет.

> [!important]

> Правильная формула: identity record-а в Kafka consumer-е — это минимум `(topic, partition, offset)`. Для бизнес-идемпотентности лучше использовать business key / event id, но для технического inbox-а часто хватает `(topic, partition, offset)`.

---

### Базовые сущности

| Сущность                 | Что означает                                              | Где живёт                | Senior-нюанс                                                                   |
| ------------------------ | --------------------------------------------------------- | ------------------------ | ------------------------------------------------------------------------------ |
| Record offset            | Номер record внутри partition                             | Partition log            | Immutable после записи                                                         |
| Consumer position        | Offset следующего record для fetch                        | В памяти consumer-а      | Убегает вперёд после `poll()` даже до обработки                                |
| Committed offset         | Durable checkpoint группы                                 | `__consumer_offsets`     | Это следующий offset для чтения, не последний обработанный                     |
| End offset / LEO         | Следующий offset после последнего record в log            | Broker partition log     | Используется для оценки lag                                                    |
| High watermark           | До куда replicated и безопасно читать обычному consumer-у | Broker                   | Не равен LEO при replication lag                                               |
| Last Stable Offset / LSO | Граница для `read_committed` consumer-а                   | Broker transaction state | Может быть меньше high watermark при open transactions                         |
| Consumer lag             | Насколько consumer отстал                                 | Метрика/расчёт           | Обычно `end offset - committed offset`, но бизнес-задержка не всегда равна lag |
| Offset metadata          | Строка metadata при commit                                | `__consumer_offsets`     | Можно писать служебную информацию, но редко нужно                              |

---

### Карта механизма

```mermaid

flowchart TD

  A[Producer writes records] --> B[Partition log assigns offsets]

  B --> C[Consumer poll fetches records]

  C --> D[Consumer position moves forward]

  D --> E[Application processes records]

  E --> F{Processing success?}

  F -- yes --> G[Commit next offset]

  F -- no --> H[Do not commit / seek / retry / DLT]

  G --> I[__consumer_offsets stores checkpoint]

  I --> J[After restart or rebalance new owner resumes from committed offset]

  H --> K[Record can be redelivered]

```

---

### `position` vs `committed` vs `endOffset`

Это главный senior-level блок. Если эти три числа смешаны, дальше все выводы про delivery semantics будут кривыми.

| Понятие            | Пример | Что значит                                                               | Как получить                      |
| ------------------ | -----: | ------------------------------------------------------------------------ | --------------------------------- |
| `position`         |  `121` | Consumer уже сдвинул локальную позицию, следующий fetch начнётся с `121` | `consumer.position(tp)`           |
| `committed`        |  `101` | Группа durable-зафиксировала, что продолжать надо с `101`                | `consumer.committed(Set.of(tp))`  |
| `endOffset`        |  `150` | В partition уже записано до `149`, следующий offset будет `150`          | `consumer.endOffsets(Set.of(tp))` |
| `lag by committed` |   `49` | `150 - 101`, сколько записано сверх durable checkpoint                   | CLI/monitoring                    |
| `lag by position`  |   `29` | `150 - 121`, сколько осталось локально дочитать текущему consumer-у      | client metrics/custom             |

Пример: consumer сделал `poll()` и получил records `100..120`. Kafka client уже может иметь `position=121`. Но приложение ещё обрабатывает record `100`. Если сейчас процесс упадёт, новый consumer начнёт не с `121`, а с последнего committed offset. Поэтому `position` — не доказательство обработки.

> [!warning]

> Частая ошибка в алертах: смотреть только consumer lag и не смотреть processing latency. Lag `10` может быть хуже, чем lag `100000`, если эти 10 сообщений — тяжёлые платежи, которые висят 30 минут.

---

### Как работает commit

Offset commit — это запись checkpoint-а для конкретной consumer group и partition. В классическом варианте checkpoint хранится во внутреннем compacted topic `__consumer_offsets`.

```mermaid

sequenceDiagram

  participant App as Application

  participant C as KafkaConsumer

  participant B as Broker / Group Coordinator

  participant O as __consumer_offsets

  App->>C: poll()

  C-->>App: records 100..104

  App->>App: process 100..104

  App->>C: commit offset 105

  C->>B: OffsetCommitRequest group=orders, tp=0, offset=105

  B->>O: write compacted offset record

  B-->>C: commit success

```

Почему коммитится `105`, а не `104`:

| Обработан последний record | Коммитить надо | Почему                               |
| -------------------------: | -------------: | ------------------------------------ |
|                        `0` |            `1` | Следующий старт должен читать с `1`  |
|                       `42` |           `43` | Всё до `42` включительно уже сделано |
|                      `104` |          `105` | `105` — next offset                  |

---

### Auto commit

`enable.auto.commit=true` означает, что Kafka consumer будет периодически коммитить offsets с частотой `auto.commit.interval.ms`. В Apache Kafka consumer configs default interval — 5000 ms.

| Плюс                 | Минус                                                      | Когда допустимо                                                   |
| -------------------- | ---------------------------------------------------------- | ----------------------------------------------------------------- |
| Мало кода            | Commit не привязан к реальному завершению бизнес-обработки | Только для некритичных событий или очень простого sync processing |
| Быстрый старт        | Риск потери при commit до side effect                      | Telemetry, audit-lite, cache warmup                               |
| Меньше ручной логики | Риск дублей при crash после processing до commit           | Когда consumer idempotent                                         |

Проблемный сценарий:

```mermaid

sequenceDiagram

  participant C as Consumer

  participant DB as Database

  participant B as Broker

  C->>B: poll offsets 100..199

  B-->>C: records

  C->>B: auto commit offset 200

  C->>DB: process offset 100

  C-xC: crash before 101..199 processed

  Note over C,B: restart resumes from 200, records 101..199 lost for this group

```

> [!danger]

> Auto-commit особенно опасен, если processing асинхронный: listener быстро отдаёт управление, client продолжает polling, offset уезжает вперёд, а реальные side effects ещё не завершились.

---

### Manual commit

Manual commit отключает автоматический commit и переносит решение в приложение/framework.

Минимальный plain Kafka consumer:

```java

package demo.kafka;



import java.time.Duration;

import java.util.List;

import java.util.Map;

import org.apache.kafka.clients.consumer.ConsumerConfig;

import org.apache.kafka.clients.consumer.ConsumerRecord;

import org.apache.kafka.clients.consumer.KafkaConsumer;

import org.apache.kafka.common.serialization.StringDeserializer;



public final class ManualCommitConsumer {

    public static void main(String[] args) {

        Map<String, Object> props = Map.of(

                ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092",

                ConsumerConfig.GROUP_ID_CONFIG, "orders-projection",

                ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName(),

                ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName(),

                ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, "false",

                ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, "earliest"

        );



        try (KafkaConsumer<String, String> consumer = new KafkaConsumer<>(props)) {

            consumer.subscribe(List.of("orders"));

            while (true) {

                var records = consumer.poll(Duration.ofMillis(500));

                for (ConsumerRecord<String, String> record : records) {

                    process(record);

                }

                consumer.commitSync();

            }

        }

    }



    private static void process(ConsumerRecord<String, String> record) {

        System.out.printf("topic=%s partition=%d offset=%d key=%s value=%s%n",

                record.topic(), record.partition(), record.offset(), record.key(), record.value());

    }

}

```

Это даёт at-least-once для batch-а: если crash после части `process()`, но до `commitSync()`, вся пачка после последнего committed offset может прийти повторно.

---

### `commitSync` vs `commitAsync`

| Метод                        | Поведение                             | Плюсы                       | Риски                                            | Где использовать                                      |
| ---------------------------- | ------------------------------------- | --------------------------- | ------------------------------------------------ | ----------------------------------------------------- |
| `commitSync()`               | Блокирует до успеха или exception     | Понятный результат commit   | Latency, blocking poll loop                      | Shutdown, partition revoke, критичные checkpoint-и    |
| `commitAsync()`              | Отправляет commit и продолжает работу | Throughput выше             | Ошибки/ordering callback-ов сложнее              | Регулярные быстрые commit-ы при idempotent processing |
| `commitSync(map)`            | Коммитит явно заданные offsets        | Точные границы по partition | Нужно правильно считать next offset              | Per-partition control                                 |
| `commitAsync(map, callback)` | Async commit с callback               | Можно логировать failures   | Старый callback может прийти после нового commit | Advanced use only                                     |

Senior-правило: если используешь `commitAsync()` в poll loop, на shutdown и partition revoke делай финальный `commitSync()` для offsets, которые точно обработаны.

```java

package demo.kafka;



import java.util.Map;

import org.apache.kafka.clients.consumer.OffsetAndMetadata;

import org.apache.kafka.common.TopicPartition;



final class OffsetMath {

    private OffsetMath() {

    }



    static Map<TopicPartition, OffsetAndMetadata> nextOffset(String topic, int partition, long processedOffset) {

        TopicPartition tp = new TopicPartition(topic, partition);

        return Map.of(tp, new OffsetAndMetadata(processedOffset + 1));

    }

}

```

---

### Spring Kafka AckMode

В Spring Kafka обычно не вызывают `commitSync()` напрямую из listener-а. Commit делает listener container согласно `AckMode`.

| AckMode            | Когда commit                                            | Что важно                                          |
| ------------------ | ------------------------------------------------------- | -------------------------------------------------- |
| `RECORD`           | После обработки каждого record                          | Максимум точности, больше commit overhead          |
| `BATCH`            | После обработки всех records из `poll()`                | Хороший default для sync batch processing          |
| `TIME`             | После batch-а и истечения времени                       | Компромисс throughput/checkpoint freshness         |
| `COUNT`            | После batch-а и достижения count                        | Контроль commit frequency                          |
| `COUNT_TIME`       | Комбинация count/time                                   | Удобно для high-throughput                         |
| `MANUAL`           | После `ack.acknowledge()`, но commit по batch semantics | Listener управляет ack, container управляет commit |
| `MANUAL_IMMEDIATE` | Commit сразу при `ack.acknowledge()` на consumer thread | Точные границы, больше overhead                    |

Пример настройки ручного ack:

```java

package demo.kafka;



import java.util.HashMap;

import java.util.Map;

import org.apache.kafka.clients.consumer.ConsumerConfig;

import org.apache.kafka.common.serialization.StringDeserializer;

import org.springframework.context.annotation.Bean;

import org.springframework.context.annotation.Configuration;

import org.springframework.kafka.config.ConcurrentKafkaListenerContainerFactory;

import org.springframework.kafka.core.ConsumerFactory;

import org.springframework.kafka.core.DefaultKafkaConsumerFactory;

import org.springframework.kafka.listener.ContainerProperties;



@Configuration

class KafkaConsumerConfig {

    @Bean

    ConsumerFactory<String, String> consumerFactory() {

        Map<String, Object> props = new HashMap<>();

        props.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");

        props.put(ConsumerConfig.GROUP_ID_CONFIG, "orders-projection");

        props.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class);

        props.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class);

        props.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, false);

        props.put(ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, "earliest");

        return new DefaultKafkaConsumerFactory<>(props);

    }



    @Bean

    ConcurrentKafkaListenerContainerFactory<String, String> kafkaListenerContainerFactory(

            ConsumerFactory<String, String> consumerFactory

    ) {

        var factory = new ConcurrentKafkaListenerContainerFactory<String, String>();

        factory.setConsumerFactory(consumerFactory);

        factory.getContainerProperties().setAckMode(ContainerProperties.AckMode.MANUAL_IMMEDIATE);

        return factory;

    }

}

```

Listener:

```java

package demo.kafka;



import org.apache.kafka.clients.consumer.ConsumerRecord;

import org.springframework.kafka.annotation.KafkaListener;

import org.springframework.kafka.support.Acknowledgment;

import org.springframework.stereotype.Component;



@Component

class OrderListener {

    private final OrderProjectionService service;



    OrderListener(OrderProjectionService service) {

        this.service = service;

    }



    @KafkaListener(topics = "orders", groupId = "orders-projection")

    void handle(ConsumerRecord<String, String> record, Acknowledgment ack) {

        service.apply(record.topic(), record.partition(), record.offset(), record.key(), record.value());

        ack.acknowledge();

    }

}



interface OrderProjectionService {

    void apply(String topic, int partition, long offset, String key, String value);

}

```

> [!warning]

> `ack.acknowledge()` не означает «record навсегда не придёт повторно». Это означает «container получил разрешение коммитить соответствующий offset». Crash, rebalance, commit failure и ошибка после external side effect всё ещё могут дать duplicate delivery.

---

### `auto.offset.reset`

`auto.offset.reset` применяется не всегда. Он нужен только когда для group/partition нет валидного committed offset-а или committed offset больше недоступен из-за retention/truncation.

| Значение   | Что делает                                  | Senior-использование                                | Риск                                                     |
| ---------- | ------------------------------------------- | --------------------------------------------------- | -------------------------------------------------------- |
| `earliest` | Стартует с самого раннего доступного offset | Rebuild projection, replay, new analytical consumer | Новый group может внезапно перечитать огромную историю   |
| `latest`   | Стартует с конца log и ждёт новые records   | Online-service, которому не нужна история           | Можно пропустить исторические records при новом group.id |
| `none`     | Бросает exception, если offset не найден    | Строгий контроль, критичные pipelines               | Требует operational runbook                              |

> [!important]

> `auto.offset.reset` **не перекидывает существующий consumer group на earliest/latest при каждом старте**. Если committed offset есть и он валиден, consumer стартует с него.

---

### Rebalance и offsets

Rebalance меняет ownership partition-ов между consumer-ами. Самый опасный момент — обработанные, но не закоммиченные records перед revoke.

```mermaid

sequenceDiagram

  participant C1 as Consumer A

  participant G as Group Coordinator

  participant C2 as Consumer B

  C1->>G: owns partition orders-0

  C1->>C1: processed offsets 100..120, not committed yet

  C2->>G: joins group

  G-->>C1: revoke orders-0

  C1->>G: commit offset 121 on revoke

  G-->>C2: assign orders-0

  C2->>G: read committed offset 121

  C2->>C2: resumes from 121

```

В plain Kafka нужно использовать `ConsumerRebalanceListener`:

```java

package demo.kafka;



import java.util.Collection;

import java.util.HashMap;

import java.util.Map;

import org.apache.kafka.clients.consumer.ConsumerRebalanceListener;

import org.apache.kafka.clients.consumer.KafkaConsumer;

import org.apache.kafka.clients.consumer.OffsetAndMetadata;

import org.apache.kafka.common.TopicPartition;



final class CommitOnRevoke implements ConsumerRebalanceListener {

    private final KafkaConsumer<String, String> consumer;

    private final Map<TopicPartition, OffsetAndMetadata> processedOffsets = new HashMap<>();



    CommitOnRevoke(KafkaConsumer<String, String> consumer) {

        this.consumer = consumer;

    }



    void markProcessed(TopicPartition partition, long processedOffset) {

        processedOffsets.put(partition, new OffsetAndMetadata(processedOffset + 1));

    }



    @Override

    public void onPartitionsRevoked(Collection<TopicPartition> partitions) {

        Map<TopicPartition, OffsetAndMetadata> toCommit = new HashMap<>();

        for (TopicPartition partition : partitions) {

            OffsetAndMetadata offset = processedOffsets.get(partition);

            if (offset != null) {

                toCommit.put(partition, offset);

            }

        }

        if (!toCommit.isEmpty()) {

            consumer.commitSync(toCommit);

        }

    }



    @Override

    public void onPartitionsAssigned(Collection<TopicPartition> partitions) {

        // Usually no-op unless you need custom seek logic.

    }

}

```

В Spring Kafka часть этой логики берёт на себя container, но понимание revoke/assign остаётся обязательным.

---

### Offset reset руками

Для операций replay/backfill используют `kafka-consumer-groups`.

Сначала dry-run:

```bash

kafka-consumer-groups.sh \

  --bootstrap-server localhost:9092 \

  --group orders-projection \

  --topic orders \

  --reset-offsets \

  --to-earliest \

  --dry-run

```

Потом execute:

```bash

kafka-consumer-groups.sh \

  --bootstrap-server localhost:9092 \

  --group orders-projection \

  --topic orders \

  --reset-offsets \

  --to-earliest \

  --execute

```

Другие варианты:

```bash

# На конкретный offset

kafka-consumer-groups.sh --bootstrap-server localhost:9092 --group orders-projection --topic orders:0 --reset-offsets --to-offset 12345 --execute



# На timestamp

kafka-consumer-groups.sh --bootstrap-server localhost:9092 --group orders-projection --topic orders --reset-offsets --to-datetime 2026-07-01T00:00:00.000 --execute



# Сдвинуть назад на N

kafka-consumer-groups.sh --bootstrap-server localhost:9092 --group orders-projection --topic orders --reset-offsets --shift-by -1000 --execute

```

> [!danger]

> Reset offsets — это production operation с blast radius. Перед `--execute`: остановить consumer group или убедиться, что она inactive, сделать dry-run, сохранить текущие offsets, проверить retention и подготовить идемпотентность downstream.

---

### Offset и транзакции Kafka

Если consumer читает transactional topics, `isolation.level` влияет на видимую границу чтения.

| `isolation.level`  | Что читает                                                         | Offset-нюанс                                              |
| ------------------ | ------------------------------------------------------------------ | --------------------------------------------------------- |
| `read_uncommitted` | Все records, включая aborted transactional writes                  | Может увидеть aborted data                                |
| `read_committed`   | Только committed transactional records и non-transactional records | `poll()` читает только до LSO, `seekToEnd` возвращает LSO |

Kafka EOS сценарий: consumer читает input topic, producer пишет output topic, а offsets отправляются в ту же Kafka transaction. Это атомарно в границах Kafka, но не покрывает внешнюю БД.

```mermaid

sequenceDiagram

  participant C as Consumer

  participant P as Transactional Producer

  participant K as Kafka

  C->>K: poll input offsets 10..20

  P->>K: beginTransaction()

  P->>K: produce output records

  P->>K: sendOffsetsToTransaction(offset 21, group metadata)

  P->>K: commitTransaction()

  Note over K: output records and consumed offsets become visible atomically

```

---

## Senior answer (30-60 секунд на собесе)

Kafka offset — это номер record внутри конкретной partition. Consumer group хранит committed offset как checkpoint в Kafka, обычно во внутреннем topic `__consumer_offsets`, и это checkpoint следующего record для чтения.

В production offsets нужны для восстановления после restart/rebalance и для контроля lag, но они не доказывают, что бизнес-side-effect безопасно выполнен. Consumer имеет локальную `position`, durable `committed offset` и broker-side `end offset`; если их путать, можно получить потерю сообщений, дубли или ложные алерты.

Под капотом consumer делает `poll()`, локальная position сдвигается, приложение обрабатывает records, затем commit-ит next offset. Если commit сделать до обработки — at-most-once и риск потерь. Если после обработки — at-least-once и риск дублей, поэтому нужна идемпотентность.

Ломается на auto-commit, async processing, rebalance без финального commit, неверном `auto.offset.reset`, reset offsets без runbook, commit конца batch-а при незавершённой середине и внешних side effects без inbox/idempotency. Trade-off: частый commit снижает replay window, но увеличивает overhead; редкий commit быстрее, но даёт больше дублей после crash. Не надо использовать offset как business id, как глобальный ordering или как замену идемпотентности.

---

## Production case

Симптом: после rolling deploy сервиса `payment-projection` часть платежных статусов пропала из read model. Kafka lag был `0`, ошибок в consumer-е не было, DLT пустой. Пользователи видели, что платёж списан, но статус в UI оставался `PROCESSING`.

Конфигурация выглядела безопасной на первый взгляд:

```yaml

spring:

  kafka:

    consumer:

      group-id: payment-projection

      auto-offset-reset: latest

      enable-auto-commit: true

```

Listener делал асинхронную обработку:

```java

package demo.kafka;



import java.util.concurrent.CompletableFuture;

import org.springframework.kafka.annotation.KafkaListener;

import org.springframework.stereotype.Component;



@Component

class PaymentListener {

    private final PaymentProjectionService service;



    PaymentListener(PaymentProjectionService service) {

        this.service = service;

    }



    @KafkaListener(topics = "payment.status.changed")

    void handle(String payload) {

        CompletableFuture.runAsync(() -> service.apply(payload));

    }

}



interface PaymentProjectionService {

    void apply(String payload);

}

```

Гипотезы:

- producer не отправил часть событий;

- consumer group reset-нулась на `latest`;

- Kafka потеряла records;

- read model update падал без логов;

- lag `0` скрывает проблему commit-а.

Как проверяли:

1. Через `kafka-console-consumer` с новым group прочитали topic с `--from-beginning` — события были в Kafka.

2. Через `kafka-consumer-groups --describe` увидели, что committed offsets ушли за проблемные records.

3. Добавили лог `(topic, partition, offset)` перед запуском async task и после записи в БД.

4. Сопоставили timestamps: offset commit происходил раньше, чем async task завершался.

5. Во время deploy pod получал SIGTERM, listener уже вернул управление, auto-commit успевал зафиксировать offsets, а async tasks не успевали завершить запись в БД.

Root cause: `enable.auto.commit=true` + async fire-and-forget processing. Kafka считала records прочитанными, потому что consumer продолжал `poll()` и коммитил offsets. Бизнес-обработка жила в отдельном executor-е и могла не завершиться до shutdown.

Фикс:

- выключили auto-commit;

- убрали fire-and-forget из listener-а;

- сделали synchronous processing внутри listener transaction boundary;

- добавили manual ack только после successful DB commit;

- добавили idempotent inbox по `(topic, partition, offset)`;

- настроили graceful shutdown и `max.poll.records` под реальное время обработки.

```java

package demo.kafka;



import org.apache.kafka.clients.consumer.ConsumerRecord;

import org.springframework.kafka.annotation.KafkaListener;

import org.springframework.kafka.support.Acknowledgment;

import org.springframework.stereotype.Component;



@Component

class SafePaymentListener {

    private final PaymentProjectionService service;



    SafePaymentListener(PaymentProjectionService service) {

        this.service = service;

    }



    @KafkaListener(topics = "payment.status.changed", groupId = "payment-projection")

    void handle(ConsumerRecord<String, String> record, Acknowledgment ack) {

        service.apply(record.topic(), record.partition(), record.offset(), record.value());

        ack.acknowledge();

    }

}

```

```sql

CREATE TABLE kafka_inbox (

    topic text NOT NULL,

    partition_no int NOT NULL,

    offset_no bigint NOT NULL,

    processed_at timestamptz NOT NULL DEFAULT now(),

    PRIMARY KEY (topic, partition_no, offset_no)

);

```

Профилактика:

- метрика `processed_offset - committed_offset` на стороне приложения;

- алерт не только по lag, но и по processing age;

- интеграционный тест на crash after DB write before ack;

- запрет `enable.auto.commit=true` для critical consumers;

- runbook для offset reset: dry-run, snapshot current offsets, stop consumers, execute, verify.

---

## Что упускают на Middle, но обязаны знать на Senior

1. `poll()` сдвигает локальную position, но не доказывает обработку. Поэтому `position` нельзя использовать как business checkpoint.

2. Committed offset — это **next offset**, а не last processed. Ошибка на `+1` приводит либо к повторной обработке, либо к пропуску.

3. `auto.offset.reset` применяется только когда нет валидного committed offset-а. Он не «каждый раз стартует с earliest/latest».

4. Lag по committed offset может врать как бизнес-сигнал. Нужно различать offset lag, time lag, processing latency, oldest unprocessed event age.

5. Async listener ломает связь «обработка завершена → commit». Если task ушёл в другой thread, ack/commit должен ждать фактический completion.

6. `commitAsync()` может дать callback-и не в том порядке, в котором ты интуитивно ждёшь. Старый failed async commit нельзя тупо retry-ить после более нового successful commit.

7. При rebalance нужно понимать revoke/assign. Обработанные, но не закоммиченные offsets перед revoke станут дублями, если не сделать финальный commit или не иметь идемпотентность.

8. Kafka stores offsets per consumer group, topic, partition. Смена `group.id` — это не «перезапуск consumer-а», а новая логическая подписка с новыми offsets.

9. Retention applies to data and offset metadata. Если data retention удалил старые records, reset to earliest стартует с earliest **available**, а не с исторического offset `0`.

10. Kafka EOS позволяет атомарно записать output records и consumed offsets в Kafka transaction, но внешняя DB всё равно требует outbox/inbox или идемпотентность.

---

## Типичные ошибки и антипаттерны

### 1. Auto-commit в критичном consumer-е

Плохо:

```yaml

spring:

  kafka:

    consumer:

      enable-auto-commit: true

      auto-offset-reset: latest

```

Почему ломается: commit не привязан к успешному завершению side effect. При crash/rebalance можно потерять records для этой consumer group.

Лучше:

```yaml

spring:

  kafka:

    consumer:

      enable-auto-commit: false

      auto-offset-reset: none

    listener:

      ack-mode: manual_immediate

```

`none` подходит не всегда, но для критичных pipeline-ов лучше fail fast, чем молча стартовать не оттуда.

---

### 2. Ack до записи в БД

Плохо:

```java

package demo.kafka;



import org.springframework.kafka.support.Acknowledgment;



class BadListener {

    private final ProjectionService service;



    BadListener(ProjectionService service) {

        this.service = service;

    }



    void handle(String payload, Acknowledgment ack) {

        ack.acknowledge();

        service.apply(payload);

    }

}



interface ProjectionService {

    void apply(String payload);

}

```

Почему ломается: если `service.apply()` упадёт после ack/commit, Kafka будет считать record обработанным.

Правильно:

```java

package demo.kafka;



import org.springframework.kafka.support.Acknowledgment;



class GoodListener {

    private final ProjectionService service;



    GoodListener(ProjectionService service) {

        this.service = service;

    }



    void handle(String payload, Acknowledgment ack) {

        service.apply(payload);

        ack.acknowledge();

    }

}



interface ProjectionService {

    void apply(String payload);

}

```

---

### 3. Fire-and-forget async processing

Плохо:

```java

package demo.kafka;



import java.util.concurrent.ExecutorService;



class AsyncBadListener {

    private final ExecutorService executor;

    private final ProjectionService service;



    AsyncBadListener(ExecutorService executor, ProjectionService service) {

        this.executor = executor;

        this.service = service;

    }



    void handle(String payload) {

        executor.submit(() -> service.apply(payload));

    }

}

```

Почему ломается: listener завершился, framework может считать record обработанным, а реальный side effect ещё не произошёл.

Если нужна параллельность, делай её partition-aware, отслеживай completion и коммить только contiguous processed offsets. Это сложная логика, а не «добавить executor».

---

### 4. Неправильный offset при ручном commit

Плохо:

```java

package demo.kafka;



import java.util.Map;

import org.apache.kafka.clients.consumer.KafkaConsumer;

import org.apache.kafka.clients.consumer.OffsetAndMetadata;

import org.apache.kafka.common.TopicPartition;



class WrongOffsetCommit {

    void commit(KafkaConsumer<String, String> consumer, TopicPartition tp, long processedOffset) {

        consumer.commitSync(Map.of(tp, new OffsetAndMetadata(processedOffset)));

    }

}

```

Почему ломается: если обработан offset `100`, commit `100` означает «читать снова с `100`». Получишь повтор.

Правильно:

```java

package demo.kafka;



import java.util.Map;

import org.apache.kafka.clients.consumer.KafkaConsumer;

import org.apache.kafka.clients.consumer.OffsetAndMetadata;

import org.apache.kafka.common.TopicPartition;



class CorrectOffsetCommit {

    void commit(KafkaConsumer<String, String> consumer, TopicPartition tp, long processedOffset) {

        consumer.commitSync(Map.of(tp, new OffsetAndMetadata(processedOffset + 1)));

    }

}

```

---

### 5. `auto.offset.reset=latest` для rebuild consumer-а

Плохо:

```yaml

spring:

  kafka:

    consumer:

      group-id: user-search-index-v2

      auto-offset-reset: latest

```

Почему ломается: новый group без committed offsets начнёт с конца topic и не построит индекс по истории.

Правильно для rebuild:

```yaml

spring:

  kafka:

    consumer:

      group-id: user-search-index-v2

      auto-offset-reset: earliest

```

И обязательно: downstream должен быть идемпотентным, иначе replay создаст дубли.

---

### 6. Reset offsets на активной группе без runbook

Плохо:

```bash

kafka-consumer-groups.sh --bootstrap-server prod-kafka:9092 --group billing --topic payments --reset-offsets --to-earliest --execute

```

Почему ломается: активные consumers могут продолжать commit-ить offsets поверх твоего reset, а downstream может получить повтор всей истории.

Безопаснее:

```bash

kafka-consumer-groups.sh --bootstrap-server prod-kafka:9092 --describe --group billing

kafka-consumer-groups.sh --bootstrap-server prod-kafka:9092 --group billing --topic payments --reset-offsets --to-earliest --dry-run

# stop consumers, snapshot current offsets, then execute

kafka-consumer-groups.sh --bootstrap-server prod-kafka:9092 --group billing --topic payments --reset-offsets --to-earliest --execute

```

---

### 7. Использование offset как бизнес-версии сущности

Плохо: «у заказа версия равна Kafka offset». Offset упорядочен только внутри partition. Если события одной сущности могут попасть в разные partitions, offset не даёт корректного ordering для entity.

Правильно: ключ partitioning должен совпадать с ordering key. Для заказа — `orderId` как Kafka key, чтобы все события заказа попадали в одну partition.

---

## Практика руками

1. **Доказать difference между `position` и `committed`.**

   Напиши consumer с `enable.auto.commit=false`. После `poll()` выведи `position(tp)` и `committed(tp)`, но не делай commit. Проверяемый результат: `position` уехала вперёд, `committed` остался старым.

2. **Смоделировать at-least-once duplicate.**

   Обработай record, запиши его в PostgreSQL, но упади до `ack.acknowledge()`. Перезапусти consumer. Проверяемый результат: record придёт повторно. Потом добавь inbox table и добейся безопасного replay.

3. **Проверить `auto.offset.reset`.**

   Создай новый `group.id` с `latest`, отправь данные до старта consumer-а, запусти consumer. Он их не прочитает. Повтори с `earliest`. Проверяемый результат: difference очевиден.

4. **Поиграть с `kafka-consumer-groups --reset-offsets`.**

   На локальной Kafka создай topic, consumer group, прочитай 10 records, сделай dry-run reset `--shift-by -5`, затем execute. Проверяемый результат: consumer перечитает последние 5 records.

5. **Поймать rebalance duplicate.**

   Запусти два consumer-а в одной group, сделай slow processing и `max.poll.interval.ms` маленьким. Добейся rebalance до commit. Проверяемый результат: часть records переедет другому consumer-у и будет обработана повторно.

6. **Сравнить Spring Kafka AckMode.**

   Сделай `AckMode.RECORD`, `BATCH`, `MANUAL_IMMEDIATE`. Включи DEBUG logs для commit-ов. Проверяемый результат: увидишь разную частоту commit и разный replay window.

7. **Измерить lag правильно.**

   Получи `endOffsets`, `committed`, `position` через KafkaConsumer API и сравни с `kafka-consumer-groups --describe`. Проверяемый результат: поймёшь, почему CLI lag не всегда равен фактическому backlog в приложении.

---

## Interview questions

1. Что такое Kafka offset и почему offset уникален только внутри partition?

2. Почему committed offset — это следующий offset для чтения, а не последний обработанный record?

3. Чем отличается consumer `position()` от `committed()`?

4. Что произойдёт, если consumer обработал offset `100`, но закоммитил `100`, а не `101`?

5. Где Kafka хранит committed offsets consumer group?

6. Когда применяется `auto.offset.reset`?

7. Почему `auto.offset.reset=earliest` не заставляет существующую group каждый раз перечитывать topic с начала?

8. Чем опасен `enable.auto.commit=true`?

9. Почему auto-commit особенно опасен при async processing?

10. В чём difference между `commitSync` и `commitAsync`?

11. Почему retry failed `commitAsync` callback может быть опасен?

12. Что лучше делать при shutdown: async или sync commit?

13. Что происходит с offsets во время rebalance?

14. Почему при rebalance может появиться duplicate delivery?

15. Как работает `ConsumerRebalanceListener#onPartitionsRevoked`?

16. Что такое consumer lag и почему он не равен бизнес-задержке?

17. Чем отличаются lag by committed offset и lag by position?

18. Что такое end offset?

19. Что такое high watermark?

20. Что такое LSO и почему он важен для `read_committed` consumer-а?

21. Почему `read_committed` consumer может не читать до high watermark?

22. Как reset offsets на production consumer group без потерь?

23. Почему нельзя делать reset offsets на активной group без остановки consumer-ов?

24. Как безопасно перечитать topic с начала для rebuild projection?

25. Что будет, если committed offset указывает на record, удалённый retention-ом?

26. Что выбрать для нового critical consumer-а: `earliest`, `latest` или `none`?

27. Почему смена `group.id` может внезапно перечитать всю историю или пропустить её?

28. Можно ли использовать Kafka offset как business idempotency key?

29. Когда `(topic, partition, offset)` подходит для inbox table, а когда нужен event id?

30. Почему offset не даёт global ordering по topic?

31. Как гарантировать ordering событий одной сущности?

32. Какой replay window появляется при `AckMode.BATCH`?

33. Чем `MANUAL` отличается от `MANUAL_IMMEDIATE` в Spring Kafka?

34. Почему `ack.acknowledge()` не гарантирует физическое отсутствие повторной доставки?

35. Что произойдёт, если listener сделал ack, а потом выбросил exception?

36. Как работает DLT с точки зрения offsets?

37. Нужно ли commit-ить offset poison message после отправки в DLT?

38. Как backoff/retry policy влияет на consumer lag?

39. Почему слишком большой `max.poll.records` может увеличить duplicates after crash?

40. Как `max.poll.interval.ms` связан с rebalance и offset commit?

41. Что произойдёт, если обработка batch-а длится дольше `max.poll.interval.ms`?

42. Как static membership влияет на rebalances и offsets?

43. Что изменилось с consumer rebalance protocol в Kafka 4.0 на уровне disruption?

44. Как считать offsets в consumer-е с несколькими partitions в одной poll пачке?

45. Почему нельзя commit-ить общий max offset по всем partitions?

46. Как коммитить offsets при parallel processing внутри одной partition?

47. Почему out-of-order async processing внутри partition требует contiguous offset tracking?

48. Как протестировать crash after side effect before commit?

49. Почему Kafka EOS не решает запись в PostgreSQL из consumer-а?

50. Как бы ты спроектировал consumer для платежей: commit strategy, idempotency, retry, DLT, observability?

---

## Шпаргалка на 30 секунд

- Offset — позиция record внутри partition; глобального offset-а на topic нет.

- Committed offset = следующий offset для чтения; обработал `100` → коммить `101`.

- `position` живёт в consumer memory после `poll()`, `committed` живёт в `__consumer_offsets`, `endOffset` живёт на broker.

- Commit до обработки = риск потери; commit после обработки = риск дублей; production default — at-least-once + idempotency.

- `auto.offset.reset` работает только если нет валидного committed offset-а.

- Auto-commit + async processing — классический путь к silent data loss.

- Reset offsets делается через dry-run, stop group, execute, verify; не на живой группе вслепую.

---

## Что почитать дальше

1. [Apache Kafka Consumer Configs](https://kafka.apache.org/41/configuration/consumer-configs/) — официальные настройки `enable.auto.commit`, `auto.commit.interval.ms`, `auto.offset.reset`, `isolation.level`, `max.poll.interval.ms`.

2. [Apache Kafka `KafkaConsumer` Javadoc](https://kafka.apache.org/41/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html) — точные определения `position`, `committed`, `commitSync`, `commitAsync`, `seek`.

3. [Spring Kafka Reference — Committing Offsets](https://docs.spring.io/spring-kafka/reference/kafka/receiving-messages/message-listener-container.html#committing-offsets) — как Spring listener container управляет commit-ами и `AckMode`.

4. [Spring Kafka Reference — Manually Committing Offsets](https://docs.spring.io/spring-kafka/reference/kafka/receiving-messages/ooo-commits.html) — важный материал про manual ack, out-of-order async acknowledgements и риск duplicate deliveries.

5. [Confluent — Kafka Consumer Design](https://docs.confluent.io/kafka/design/consumer-design.html) — consumer groups, group coordinator, `__consumer_offsets`, rebalance protocols Kafka 4.0.

6. [Confluent — Consumer Offsets Guide](https://www.confluent.io/blog/guide-to-consumer-offsets/) — хороший разбор committed offset как next offset и практические сценарии.

7. [Habr — Как на самом деле работает auto-commit в Kafka](https://habr.com/ru/articles/558206/) — русскоязычный разбор auto-commit и связанных заблуждений.

8. [Habr — Управление оффсетами в Kafka](https://habr.com/ru/companies/otus/articles/811479/) — быстрый русскоязычный обзор стратегий offset management.

9. [Habr — Про auto.offset.reset в Spring Kafka](https://habr.com/ru/articles/851902/) — коротко и по делу про `earliest/latest/none` в Spring Kafka.

10. [Habr — Управление отставанием lag в Kafka Consumers](https://habr.com/ru/companies/otus/articles/905804/) — полезно для monitoring: offset lag vs current/latest/committed и почему lag сам по себе не вся правда.

11. [YouTube — Confluent: How do Kafka Consumer Groups and Consumer Offsets work](https://www.youtube.com/watch?v=9o5LAbPNc28) — визуальное объяснение groups/offsets/rebalancing.

12. [YouTube — Confluent: Kafka Topics, Partitions and Offsets Explained Simply](https://www.youtube.com/watch?v=T5EW2usTtDs) — базовая визуализация topic/partition/offset.

13. [YouTube — Reset Offsets on Kafka CLI Tutorial](https://www.youtube.com/watch?v=g1kI3WDjWvU) — практическая демонстрация reset offsets через CLI.

---

## Недостающие смежные темы

- [[08_Integration_Kafka_Redis/Kafka Partitions and Consumer Groups|Kafka Consumer Groups]] — offsets почти всегда спрашивают вместе с group coordinator, partition assignment и rebalance.

- [[08_Integration_Kafka_Redis/Kafka Delivery Semantics|Kafka Delivery Semantics]] — commit order напрямую определяет at-most-once / at-least-once / effectively-once.

- [[08_Integration_Kafka_Redis/Kafka Idempotency|Kafka Idempotency]] — без идемпотентности manual commit после обработки даёт дубли при crash.

- Kafka Transactions — offsets можно отправлять в Kafka transaction, но только в Kafka boundary.

- Kafka Rebalancing — отдельная заметка нужна для classic/cooperative/new consumer protocol, revoke/assign и static membership.

- DLQ and Poison Messages — poison message policy решает, когда offset можно двигать дальше после ошибки.

- Kafka Observability — lag, consumer metrics, Burrow/kafka-exporter, processing age и алерты.

- [[08_Integration_Kafka_Redis/Outbox Pattern|Transactional Outbox]] — рядом с consumer offsets для end-to-end consistency между БД и Kafka.
