---
type: skill
area: Integration
level: senior
status: weak
current_score: 1
target_score: 3
priority: P1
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

  - "[[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]]"

  - "[[08_Integration_Kafka_Redis/Circuit Breaker Retry Timeout Backoff|Circuit Breaker Retry Timeout Backoff]]"

  - "[[06_Spring_Enterprise/Spring Testing Strategy|Spring Testing Strategy]]"

  - "[[06_Spring_Enterprise/Testcontainers|Testcontainers]]"

  - "[[12_Observability_Production/Observability Master Map|Observability Master Map]]"

---

# RabbitMQ Basics

## TL;DR

RabbitMQ — это message broker для асинхронной доставки сообщений через `exchange → binding → queue → consumer`. Producer обычно не пишет в queue напрямую: он публикует сообщение в exchange, а RabbitMQ маршрутизирует его в одну или несколько queues по routing key и bindings.

На Senior-уровне главное не «знать типы exchange», а понимать reliability path: **publisher confirms защищают publish**, **manual acknowledgements защищают consume**, **prefetch управляет backpressure**, **DLQ/parking lot защищают от poison messages**, а **идемпотентность consumer-а всё равно обязательна**.

Версия в этой заметке: RabbitMQ 4.x, AMQP 0-9-1, Spring AMQP 3.x/4.x, Java 21+. Базовые концепты стабильны, но для production в 2026 лучше ориентироваться на quorum queues для replicated durable workloads, а не на старые mirrored classic queues.

---

## Mental model

Представь сортировочный центр доставки.

Producer — это человек, который приносит посылку на стойку. Он не бегает по складу и не кладёт посылку в конкретный ящик. Он отдаёт её диспетчеру — это `exchange`. На посылке есть наклейка с направлением — это `routing key`. У диспетчера есть правила: какие направления в какие ячейки склада класть. Эти правила — `bindings`. Ячейки склада — это `queues`. Курьеры, которые забирают посылки из ячеек, — это `consumers`.

Если диспетчер принял посылку, но склад сгорел до записи в журнал — publisher считает, что отправил, но сообщение потеряно. Для этого нужны `publisher confirms`: склад официально подтверждает, что взял ответственность за посылку.

Если курьер взял посылку и сразу сказал «доставил», но потом разбился по дороге — склад удалил посылку зря. Для этого нужны manual acknowledgements: курьер говорит `ack` только после реальной доставки/записи в БД/выполнения side effect.

Где метафора ломается так же, как RabbitMQ:

- диспетчер (`exchange`) не хранит посылки, если нет подходящей очереди и нет alternate exchange / mandatory handling;

- склад хранит не «бизнес-состояние», а bytes message и metadata;

- один курьер может держать в руках слишком много посылок — это высокий `prefetch`;

- плохая посылка может бесконечно возвращаться в ту же ячейку — это poison message с `requeue=true`;

- если нужно хранить историю всех посылок и переигрывать её годами, это уже ближе к Kafka/event log, а не к обычной queue.

---

## Как это работает внутри

RabbitMQ чаще всего используют через AMQP 0-9-1. В этой модели есть несколько базовых сущностей.

| Сущность     | Роль                                             | Что важно на Senior                                         |
| ------------ | ------------------------------------------------ | ----------------------------------------------------------- |
| Producer     | Публикует message                                | Публикует в exchange, а не обязан знать queue               |
| Exchange     | Принимает message и маршрутизирует               | Сам обычно не хранит сообщения                              |
| Queue        | Хранит messages до доставки consumer-ам          | Reliability зависит от durability, persistence и типа queue |
| Binding      | Правило связи exchange и queue                   | Ошибка в binding = message не туда или никуда               |
| Routing key  | Строка маршрутизации                             | Семантика зависит от типа exchange                          |
| Consumer     | Получает delivery из queue                       | Должен ack/nack после обработки                             |
| Channel      | Лёгкий AMQP-контекст внутри TCP connection       | Не thread-safe; обычно один channel на thread/consumer      |
| Connection   | TCP-соединение с broker                          | Дорого создавать на каждый publish                          |
| Virtual host | Namespace для exchanges/queues/users/permissions | Удобен для изоляции окружений/tenant-ов                     |

> [!important]

> RabbitMQ — не просто «очередь». Его ключевая модель: producer → exchange → binding → queue → consumer. Если на собесе сразу говоришь «producer кладёт в очередь», интервьюер почти всегда спросит про exchange.

---

### Базовый routing flow

```mermaid

flowchart LR

  P[Producer] -->|basic.publish exchange + routing key| E[Exchange]

  E -->|binding rule #1| Q1[Queue A]

  E -->|binding rule #2| Q2[Queue B]

  Q1 --> C1[Consumer 1]

  Q2 --> C2[Consumer 2]

```

Producer отправляет message в exchange с routing key. Exchange смотрит на bindings и решает, в какие queues положить message. Если message попал в queue, consumer получает delivery. После успешной обработки consumer отправляет acknowledgement.

---

### Exchange types

| Exchange type    | Как маршрутизирует               | Типичный кейс                            | Частая ошибка                              |
| ---------------- | -------------------------------- | ---------------------------------------- | ------------------------------------------ |
| Default exchange | Routing key равен имени queue    | Простые demo/point-to-point              | Думать, что это production routing model   |
| Direct           | Точное совпадение routing key    | Команды по типу `order.created`          | Размножение ключей без схемы именования    |
| Topic            | Pattern matching через `*` и `#` | Events по доменам `order.*`, `payment.#` | Слишком широкие bindings ловят лишнее      |
| Fanout           | Рассылает во все bound queues    | Broadcast/cache invalidation             | Не подходит для selective routing          |
| Headers          | По headers вместо routing key    | Редкие enterprise integration кейсы      | Дороже и менее прозрачно, чем topic/direct |

`direct` и `topic` покрывают большинство backend-сценариев. `fanout` полезен для broadcast. `headers` стоит использовать только если routing действительно должен жить в headers, а не в routing key.

---

### Durability, persistence и почему durable queue недостаточно

В RabbitMQ reliability состоит из нескольких слоёв. Один флаг не делает доставку надёжной.

| Что настроили      | Что защищает                                 | Что НЕ защищает                             |
| ------------------ | -------------------------------------------- | ------------------------------------------- |
| Durable exchange   | Exchange переживёт restart broker-а          | Message loss сам по себе                    |
| Durable queue      | Queue переживёт restart broker-а             | Non-persistent messages                     |
| Persistent message | Message может быть записан на диск           | Потерю до broker responsibility без confirm |
| Publisher confirm  | Broker подтвердил ответственность за message | Ошибку обработки consumer-а                 |
| Manual ack         | Consumer подтверждает после обработки        | Дубли при retry/reconnect                   |
| Quorum queue       | Репликация через Raft majority               | Идемпотентность business side effect        |

> [!warning]

> `durable=true` на queue без persistent messages и publisher confirms — частая ложная безопасность. Queue переживёт restart, но это не значит, что все messages гарантированно переживут сбои.

---

### Publisher confirms и unroutable messages

Producer должен ответить на два разных вопроса:

1. Broker взял ответственность за message?

2. Message вообще куда-то был routed?

Publisher confirm отвечает на первый вопрос. `mandatory=true` + returns/alternate exchange помогают поймать второй.

```mermaid

sequenceDiagram

  participant Producer

  participant Exchange

  participant Queue

  participant Broker

  Producer->>Exchange: publish(message, routingKey, mandatory=true)

  Exchange->>Queue: route if binding matches

  Queue-->>Broker: enqueue accepted

  Broker-->>Producer: publisher confirm ack

```

Если binding не найден, confirm может всё равно подтвердить факт обработки publish broker-ом, но business message не окажется в целевой queue. Поэтому для critical commands нужны `mandatory=true` и `ReturnsCallback` или alternate exchange.

---

### Consumer acknowledgements

Consumer получает delivery и должен решить, что сказать broker-у.

| Действие                   | Что значит                                 | Когда использовать                          |
| -------------------------- | ------------------------------------------ | ------------------------------------------- |
| `basicAck`                 | Message успешно обработан                  | После commit в БД / успешного side effect   |
| `basicNack(requeue=false)` | Обработка провалилась, не возвращать сразу | Для DLX / parking lot                       |
| `basicNack(requeue=true)`  | Вернуть message в queue                    | Только для кратковременных ошибок с лимитом |
| `basicReject`              | Отклонить одну delivery                    | Упрощённый случай без bulk nack             |
| Auto ack                   | Ack сразу при delivery                     | Только для loss-tolerant telemetry/demo     |

Manual ack даёт at-least-once delivery. Это значит: message не потеряется при падении consumer-а до ack, но может быть обработан повторно. Поэтому consumer должен быть идемпотентным.

---

### Prefetch как backpressure

`prefetch` ограничивает количество unacked messages, которые broker может держать у consumer-а.

```mermaid

flowchart TD

  Q[Queue] -->|delivery 1..N| C[Consumer]

  C -->|unacked count < prefetch| Q

  C -->|ack/nack frees slot| Q

```

| Prefetch      | Что будет                                    | Риск                                                            |
| ------------- | -------------------------------------------- | --------------------------------------------------------------- |
| Очень низкий  | Меньше latency spikes, честнее распределение | Недоиспользование consumer-а                                    |
| Умеренный     | Баланс throughput и fairness                 | Нужно подбирать по времени обработки                            |
| Очень высокий | Больше throughput на быстрых задачах         | Consumer держит много unacked, растёт memory и redelivery burst |

Senior-правило: prefetch должен соответствовать времени обработки, concurrency, размеру message и SLO. Для тяжёлых задач часто лучше `prefetch=1..10`, для быстрых idempotent tasks — выше.

---

### Dead Letter Exchange и poison messages

Poison message — сообщение, которое стабильно ломает consumer: плохой JSON, неизвестная версия схемы, нарушенный invariant, несуществующий foreign key.

Если делать `nack(requeue=true)` без лимита, message будет бесконечно возвращаться и сжигать CPU.

```mermaid

flowchart LR

  Q[main queue] --> C[consumer]

  C -->|success ack| Done[done]

  C -->|fail after retries nack requeue=false| DLX[dead letter exchange]

  DLX --> DLQ[dead letter queue]

  DLQ --> Ops[inspect / replay / parking lot]

```

| Механизм           | Для чего                                     | Senior-нюанс                                        |
| ------------------ | -------------------------------------------- | --------------------------------------------------- |
| DLX                | Перенаправить rejected/expired/dead messages | DLQ должна мониториться, а не быть кладбищем        |
| TTL                | Отложенный retry через задержку в queue      | Может давать head-of-line blocking в обычных queues |
| Retry interceptor  | Повторить обработку в consumer process       | Не лечит broker restart и poison без DLQ            |
| Parking lot        | Финальная queue для ручного разбора          | Нужна причина ошибки и correlation id               |
| Retry count header | Ограничение числа попыток                    | Нельзя бесконечно requeue-ить                       |

---

### Classic queues, quorum queues, streams

| Тип           | Что это                     | Когда использовать                           | Что помнить                               |
| ------------- | --------------------------- | -------------------------------------------- | ----------------------------------------- |
| Classic queue | Обычная queue               | Простые workloads, transient задачи, dev     | Replication story хуже, чем у quorum      |
| Quorum queue  | Replicated queue на Raft    | Durable replicated critical messages         | Требует publisher confirms и manual ack   |
| Stream        | Log-like storage в RabbitMQ | Высокий throughput, replay, stream consumers | Это уже другая модель, ближе к append log |

Quorum queue — нормальный выбор для критичных durable queues, но она не делает exactly-once. Она повышает durability на уровне broker storage, но consumer side effects всё равно должны быть идемпотентны.

---

### RabbitMQ vs Kafka на уровне выбора инструмента

| Вопрос          | RabbitMQ                                      | Kafka                                         |
| --------------- | --------------------------------------------- | --------------------------------------------- |
| Основная модель | Queue/router через exchange                   | Append-only partitioned log                   |
| Routing         | Богатый routing через exchanges/bindings      | Topic/partition/key                           |
| Replay          | Ограничен queue/stream-моделью                | Нативная сильная сторона                      |
| Consumer state  | Message удаляется после ack                   | Offset хранится отдельно                      |
| Ordering        | Внутри queue при аккуратной concurrency       | Внутри partition                              |
| Backpressure    | Prefetch/unacked                              | Poll/consumer lag/partitions                  |
| Typical use     | Commands, work queues, RPC-ish async, routing | Event log, analytics, replay, event streaming |

> [!tip]

> На интервью хороший ответ: RabbitMQ выбираю, когда важны routing, work queues, per-message acknowledgement и простой async command processing. Kafka выбираю, когда важны immutable log, replay, fan-out аналитика, много independent consumers и long retention.

---

### Spring AMQP базовая конфигурация

Минимальная конфигурация exchange, queue и binding:

```java

package demo.rabbit;



import org.springframework.amqp.core.Binding;

import org.springframework.amqp.core.BindingBuilder;

import org.springframework.amqp.core.Queue;

import org.springframework.amqp.core.TopicExchange;

import org.springframework.context.annotation.Bean;

import org.springframework.context.annotation.Configuration;



@Configuration

class RabbitTopologyConfig {

    static final String EXCHANGE = "orders.exchange";

    static final String QUEUE = "orders.created.queue";

    static final String ROUTING_KEY = "order.created";



    @Bean

    TopicExchange ordersExchange() {

        return new TopicExchange(EXCHANGE, true, false);

    }



    @Bean

    Queue ordersCreatedQueue() {

        return new Queue(QUEUE, true);

    }



    @Bean

    Binding ordersCreatedBinding(Queue ordersCreatedQueue, TopicExchange ordersExchange) {

        return BindingBuilder

                .bind(ordersCreatedQueue)

                .to(ordersExchange)

                .with(ROUTING_KEY);

    }

}

```

Publisher:

```java

package demo.rabbit;



import java.util.UUID;

import org.springframework.amqp.rabbit.core.RabbitTemplate;

import org.springframework.stereotype.Service;



@Service

class OrderEventPublisher {

    private final RabbitTemplate rabbitTemplate;



    OrderEventPublisher(RabbitTemplate rabbitTemplate) {

        this.rabbitTemplate = rabbitTemplate;

    }



    void publishOrderCreated(UUID orderId) {

        OrderCreatedEvent event = new OrderCreatedEvent(orderId.toString());

        rabbitTemplate.convertAndSend(

                RabbitTopologyConfig.EXCHANGE,

                RabbitTopologyConfig.ROUTING_KEY,

                event

        );

    }

}



record OrderCreatedEvent(String orderId) {

}

```

Consumer:

```java

package demo.rabbit;



import org.springframework.amqp.rabbit.annotation.RabbitListener;

import org.springframework.stereotype.Component;



@Component

class OrderCreatedListener {

    private final OrderProjectionService projectionService;



    OrderCreatedListener(OrderProjectionService projectionService) {

        this.projectionService = projectionService;

    }



    @RabbitListener(queues = RabbitTopologyConfig.QUEUE)

    void onMessage(OrderCreatedEvent event) {

        projectionService.apply(event.orderId());

    }

}



interface OrderProjectionService {

    void apply(String orderId);

}

```

---

### Publisher confirms в Spring Boot

`application.yml`:

```yaml

spring:

  rabbitmq:

    publisher-confirm-type: correlated

    publisher-returns: true

    template:

      mandatory: true

```

Callback configuration:

```java

package demo.rabbit;



import jakarta.annotation.PostConstruct;

import org.springframework.amqp.rabbit.core.RabbitTemplate;

import org.springframework.stereotype.Component;



@Component

class RabbitPublisherCallbacks {

    private final RabbitTemplate rabbitTemplate;



    RabbitPublisherCallbacks(RabbitTemplate rabbitTemplate) {

        this.rabbitTemplate = rabbitTemplate;

    }



    @PostConstruct

    void configure() {

        rabbitTemplate.setConfirmCallback((correlation, ack, cause) -> {

            if (!ack) {

                String id = correlation == null ? "unknown" : correlation.getId();

                System.err.println("Rabbit publish was not confirmed, correlationId=" + id + ", cause=" + cause);

            }

        });



        rabbitTemplate.setReturnsCallback(returned -> System.err.println(

                "Rabbit message was returned: exchange=" + returned.getExchange()

                        + ", routingKey=" + returned.getRoutingKey()

                        + ", replyText=" + returned.getReplyText()

        ));

    }

}

```

> [!warning]

> Confirm callback — не место для тяжёлой бизнес-логики. Обычно там обновляют статус outbox-записи, метрику, логируют failure и инициируют retry через отдельный механизм.

---

### Manual ack в Spring AMQP

`application.yml`:

```yaml

spring:

  rabbitmq:

    listener:

      simple:

        acknowledge-mode: manual

        prefetch: 10

        default-requeue-rejected: false

```

Consumer с ручным ack:

```java

package demo.rabbit;



import com.rabbitmq.client.Channel;

import java.io.IOException;

import org.springframework.amqp.core.Message;

import org.springframework.amqp.rabbit.annotation.RabbitListener;

import org.springframework.stereotype.Component;



@Component

class ManualAckOrderListener {

    private final OrderProjectionService projectionService;



    ManualAckOrderListener(OrderProjectionService projectionService) {

        this.projectionService = projectionService;

    }



    @RabbitListener(queues = RabbitTopologyConfig.QUEUE)

    void onMessage(OrderCreatedEvent event, Message message, Channel channel) throws IOException {

        long tag = message.getMessageProperties().getDeliveryTag();

        try {

            projectionService.apply(event.orderId());

            channel.basicAck(tag, false);

        } catch (RecoverableDownstreamException e) {

            channel.basicNack(tag, false, true);

        } catch (Exception e) {

            channel.basicNack(tag, false, false);

        }

    }

}



class RecoverableDownstreamException extends RuntimeException {

    RecoverableDownstreamException(String message) {

        super(message);

    }

}

```

Такой код показывает механику, но в production чаще используют container error handler, retry advice и DLQ policy, чтобы не размазывать retry-логику по listener-ам.

---

## Senior answer (30-60 секунд на собесе)

RabbitMQ — это broker сообщений с AMQP-моделью: producer публикует message в exchange, exchange по routing key и bindings кладёт message в одну или несколько queues, а consumers забирают messages из queues и подтверждают обработку через acknowledgements.

В production он нужен для async command processing, work queues, routing, retry/DLQ и decoupling сервисов. Внутри reliability строится из нескольких независимых частей: durable topology, persistent messages, publisher confirms на publish side, manual ack на consume side, prefetch для backpressure и DLQ для poison messages.

Ломается обычно не routing, а гарантии: auto-ack до обработки, отсутствие publisher confirms, бесконечный requeue, слишком высокий prefetch, неидемпотентные consumers, отсутствие DLQ и неверный выбор queue type. Trade-off RabbitMQ — богатый routing и простая queue-семантика против слабого replay/log model по сравнению с Kafka. Не стоит использовать RabbitMQ как долговременный event store, аналитический log, замену БД или как способ получить distributed exactly-once.

---

## Production case

Симптом: в billing-сервисе периодически пропадали события `invoice.created`. Producer логировал «sent», но downstream-сервис не видел часть invoices. Потерь было мало — примерно 10–30 сообщений на миллион, поэтому баг долго списывали на consumer failures.

Архитектура была такая:

```mermaid

flowchart LR

  Billing[Billing service] -->|publish invoice.created| EX[topic exchange]

  EX -->|invoice.created| Q[notification queue]

  Q --> Consumer[Notification service]

```

Что увидели в логах:

- producer писал `published invoice.created` сразу после `rabbitTemplate.convertAndSend()`;

- consumer не получал часть invoice ids;

- DLQ была пустая;

- broker рестартов почти не было;

- иногда после deploy появлялись `NO_ROUTE`-похожие симптомы, но они не мониторились.

Гипотезы:

1. Consumer ack-ает до обработки.

2. Message попадает в DLQ, но DLQ не мониторится.

3. Неверный routing key после deploy.

4. Broker теряет persistent messages.

5. Producer считает publish успешным до того, как broker реально взял ответственность.

Как проверяли:

- включили publisher returns и confirms в staging;

- добавили correlation id = invoice id;

- включили RabbitMQ firehose/trace на короткий период для проблемного exchange;

- проверили bindings в management UI и через `rabbitmqadmin`;

- сравнили routing keys старой и новой версии producer-а;

- добавили synthetic publish test на каждый routing key при deploy.

Root cause: в новой версии producer начал отправлять routing key `invoice.created.v2`, а binding был только на `invoice.created`. `RabbitTemplate.convertAndSend()` успешно отправлял publish на exchange, но message был unroutable. Publisher confirms не были включены, `mandatory=true` не стоял, alternate exchange не был настроен. Producer логировал «sent» до фактической гарантии routing.

Фикс:

```yaml

spring:

  rabbitmq:

    publisher-confirm-type: correlated

    publisher-returns: true

    template:

      mandatory: true

```

Добавили return callback и алерт:

```java

package demo.rabbit;



import jakarta.annotation.PostConstruct;

import org.springframework.amqp.rabbit.core.RabbitTemplate;

import org.springframework.stereotype.Component;



@Component

class UnroutableMessageMonitor {

    private final RabbitTemplate rabbitTemplate;



    UnroutableMessageMonitor(RabbitTemplate rabbitTemplate) {

        this.rabbitTemplate = rabbitTemplate;

    }



    @PostConstruct

    void init() {

        rabbitTemplate.setReturnsCallback(returned -> {

            String routingKey = returned.getRoutingKey();

            String exchange = returned.getExchange();

            throw new IllegalStateException(

                    "Unroutable RabbitMQ message: exchange=" + exchange + ", routingKey=" + routingKey

            );

        });

    }

}

```

На практике callback не должен просто `throw` в production-пути; лучше метрика + structured log + retry/outbox. Здесь код минимальный для демонстрации.

Что сделали для предотвращения повторов:

- ввели contract test на topology: exchange, queue, binding, routing key;

- добавили smoke test: publish test event и дождаться его в test queue;

- запретили логировать `sent` до confirm ack;

- добавили метрики `rabbitmq.publisher.returned`, `rabbitmq.publisher.nack`, `dlq.depth`;

- критичные publishes перевели на transactional outbox + publisher confirms;

- договорились: новый routing key = migration plan, а не «просто поменяли строку».

---

## Что упускают на Middle, но обязаны знать на Senior

### 1. Publisher confirms и consumer acknowledgements решают разные стороны проблемы

`basicAck` от consumer-а не доказывает, что producer безопасно опубликовал message. Publisher confirm не доказывает, что consumer успешно выполнил side effect. Это две разные границы ответственности.

---

### 2. Durable queue не равна надёжной доставке

Для reliability нужен набор: durable exchange/queue, persistent message, publisher confirm, manual ack, DLQ и идемпотентный consumer. Убери любой слой — и появится конкретный failure mode.

---

### 3. `autoAck=true` почти всегда неверен для business events

Auto ack означает: broker считает delivery успешной сразу после отправки consumer-у. Если процесс упал до записи в БД, message уже удалён. Это at-most-once на consume side.

---

### 4. Prefetch — это не «ускоритель», а регулятор давления

Слишком высокий prefetch может увеличить throughput, но создаёт unacked burst, memory pressure, unfair distribution и долгий redelivery после смерти consumer-а. На Senior-собесе ожидают связь prefetch с latency, processing time, message size и concurrency.

---

### 5. DLQ без процесса разбора — это не reliability, а мусорный бак

DLQ должна иметь owner-а, dashboard, alert, replay policy, retention и понятные headers с причиной ошибки. Иначе production просто тихо накапливает потерянные business operations.

---

### 6. Ordering легко ломается concurrency и redelivery

В одной queue порядок delivery может выглядеть последовательным, но multiple consumers, prefetch > 1, retries и redelivery меняют фактический порядок обработки. Если нужен strict per-key ordering, надо проектировать отдельную стратегию.

---

### 7. RabbitMQ не даёт distributed exactly-once

Даже с confirms, manual ack и quorum queue остаются дубли: consumer может записать в БД и упасть до ack. Поэтому нужна идемпотентность по business key/event id или inbox table.

---

## Типичные ошибки и антипаттерны

### 1. Auto ack для бизнес-сообщений

Плохо:

```java

package demo.rabbit;



import org.springframework.amqp.rabbit.annotation.RabbitListener;

import org.springframework.stereotype.Component;



@Component

class BadAutoAckListener {

    private final PaymentService paymentService;



    BadAutoAckListener(PaymentService paymentService) {

        this.paymentService = paymentService;

    }



    @RabbitListener(queues = "payments.queue")

    void onMessage(PaymentMessage message) {

        paymentService.charge(message.paymentId());

    }

}



record PaymentMessage(String paymentId) {

}



interface PaymentService {

    void charge(String paymentId);

}

```

Почему плохо: если container настроен на auto ack или message подтверждается до side effect, падение процесса приводит к потере. Для платежей, заказов, писем и интеграций почти всегда нужен manual/container-managed ack после успешной обработки.

---

### 2. Бесконечный requeue poison message

Плохо:

```java

package demo.rabbit;



import com.rabbitmq.client.Channel;

import java.io.IOException;

import org.springframework.amqp.core.Message;

import org.springframework.amqp.rabbit.annotation.RabbitListener;

import org.springframework.stereotype.Component;



@Component

class BadRequeueListener {

    @RabbitListener(queues = "orders.queue")

    void onMessage(OrderCreatedEvent event, Message raw, Channel channel) throws IOException {

        long tag = raw.getMessageProperties().getDeliveryTag();

        try {

            process(event);

            channel.basicAck(tag, false);

        } catch (Exception e) {

            channel.basicNack(tag, false, true);

        }

    }



    private void process(OrderCreatedEvent event) {

        throw new IllegalArgumentException("bad schema");

    }

}

```

Почему плохо: плохое сообщение будет возвращаться в queue бесконечно. Нужны retry limit, DLQ/parking lot, классификация ошибок и метрики.

---

### 3. Publish без confirms и returns

Плохо:

```java

package demo.rabbit;



import org.springframework.amqp.rabbit.core.RabbitTemplate;

import org.springframework.stereotype.Service;



@Service

class BlindPublisher {

    private final RabbitTemplate rabbitTemplate;



    BlindPublisher(RabbitTemplate rabbitTemplate) {

        this.rabbitTemplate = rabbitTemplate;

    }



    void send(Object event) {

        rabbitTemplate.convertAndSend("orders.exchange", "wrong.routing.key", event);

        System.out.println("sent");

    }

}

```

Почему плохо: `convertAndSend` не означает, что message routed и durable stored. Для critical publish нужны confirms, returns/mandatory или alternate exchange, correlation id и observability.

---

### 4. Один channel на много threads

Плохо:

```java

package demo.rabbit;



import com.rabbitmq.client.Channel;

import java.nio.charset.StandardCharsets;

import java.util.concurrent.ExecutorService;

import java.util.concurrent.Executors;



class SharedChannelPublisher {

    private final Channel channel;

    private final ExecutorService pool = Executors.newFixedThreadPool(8);



    SharedChannelPublisher(Channel channel) {

        this.channel = channel;

    }



    void publishMany() {

        for (int i = 0; i < 100; i++) {

            int n = i;

            pool.submit(() -> publish(n));

        }

    }



    private void publish(int n) {

        try {

            channel.basicPublish("ex", "rk", null, ("msg-" + n).getBytes(StandardCharsets.UTF_8));

        } catch (Exception e) {

            throw new RuntimeException(e);

        }

    }

}

```

Почему плохо: RabbitMQ Java client `Channel` не стоит использовать конкурентно из нескольких threads. Используй Spring `RabbitTemplate`, channel cache или отдельные channels по thread/operation model.

---

### 5. Большие messages вместо ссылки на payload

Плохо: класть в RabbitMQ 50 MB PDF/image/blob.

Почему плохо: broker memory/disk/network страдают, queue operations замедляются, redelivery становится дорогим. Часто правильнее положить payload в object storage/DB, а в message передать ссылку, checksum, metadata и idempotency key.

---

### 6. RPC поверх RabbitMQ везде

Плохо: заменять все synchronous calls на request/reply через RabbitMQ.

Почему плохо: появляется сложность correlation, timeout, retry, duplicate replies, lifecycle reply queues, tracing. RabbitMQ request/reply уместен точечно, но не должен становиться универсальным RPC-транспортом без причин.

---

### 7. Очередь без owner-а и SLO

Плохо: создать queue и не определить owner, DLQ policy, retention, alerting, replay process.

Почему плохо: очереди становятся скрытым storage. Через месяц никто не знает, можно ли чистить DLQ, почему растёт depth и какие сообщения бизнес-критичны.

---

## Практика руками

1. **Поднять RabbitMQ в Docker и собрать topology.**

   Запусти `rabbitmq:management`, создай `topic exchange`, queue и binding через Spring AMQP. Проверяемый результат: message с routing key `order.created` попадает в queue, `order.deleted` — нет.

2. **Поймать unroutable message.**

   Включи `publisher-confirm-type=correlated`, `publisher-returns=true`, `mandatory=true`. Отправь message с неправильным routing key. Проверяемый результат: срабатывает returns callback.

3. **Сравнить auto ack и manual ack.**

   Сделай listener, который падает до обработки. При auto ack message исчезает, при manual ack без ack возвращается/redeliver-ится. Проверяемый результат: видно отличие в queue depth и redelivered flag.

4. **Настроить DLQ для poison message.**

   Создай main queue с DLX и DLQ. Consumer должен `nack(requeue=false)` на invalid schema. Проверяемый результат: плохой message уходит в DLQ, основной consumer не крутит его бесконечно.

5. **Поиграть с prefetch.**

   Сделай consumer, который спит 1 секунду на message. Сравни `prefetch=1`, `prefetch=10`, concurrency=1/4. Проверяемый результат: разные throughput, unacked count и распределение по consumers.

6. **Сделать идемпотентный consumer.**

   Добавь таблицу `processed_messages(message_id primary key)`. Обработай один и тот же message дважды. Проверяемый результат: side effect выполняется один раз.

7. **Написать Testcontainers integration test.**

   Используй RabbitMQ Testcontainer, подними Spring context, отправь event и проверь, что listener записал результат в in-memory repository/DB. Проверяемый результат: тест проходит без локального RabbitMQ.

---

## Interview questions

1. Что такое RabbitMQ и чем exchange отличается от queue?

2. Какие есть основные типы exchanges и когда использовать direct/topic/fanout?

3. Что произойдёт, если message опубликован в exchange, но нет подходящего binding?

4. Чем durable queue отличается от persistent message?

5. Что такое publisher confirms и чем они отличаются от consumer acknowledgements?

6. Почему manual ack даёт at-least-once, а не exactly-once?

7. Как работает prefetch и почему высокий prefetch может навредить?

8. Что такое DLX/DLQ и как защититься от poison messages?

9. Чем quorum queue отличается от classic queue?

10. Когда ты выберешь RabbitMQ, а когда Kafka?

---

## 50 follow-up questions

1. Producer публикует message в queue или exchange?

2. Что такое default exchange и почему routing key там равен имени queue?

3. Чем direct exchange отличается от topic exchange?

4. Что означают `*` и `#` в topic binding?

5. Что делает fanout exchange с routing key?

6. Когда headers exchange оправдан?

7. Что будет с unroutable message без `mandatory=true` и alternate exchange?

8. Что такое alternate exchange?

9. Что такое binding и почему ошибка в binding может выглядеть как потеря сообщений?

10. Чем virtual host полезен в production?

11. Что означает durable exchange?

12. Что означает durable queue?

13. Что означает persistent message?

14. Почему durable queue без persistent messages не гарантирует сохранность сообщений?

15. Почему persistent message без publisher confirm тоже недостаточен?

16. Как работают publisher confirms на высоком уровне?

17. Что делать, если publisher получил nack?

18. Почему нельзя логировать `sent` до confirm для critical message?

19. Чем publisher return отличается от publisher confirm?

20. Что такое correlation id в publisher confirms?

21. Что такое consumer acknowledgement?

22. Чем `basicAck`, `basicNack` и `basicReject` отличаются?

23. Что означает `requeue=true`?

24. Почему бесконечный requeue опасен?

25. Что такое redelivered flag и почему на него нельзя полностью полагаться как на retry counter?

26. Почему consumer должен быть идемпотентным?

27. Как реализовать idempotency key для RabbitMQ consumer-а?

28. Что произойдёт, если consumer записал в БД и упал до ack?

29. Что произойдёт, если consumer ack-нул до записи в БД и упал?

30. Что такое prefetch?

31. Как prefetch связан с unacked messages?

32. Почему prefetch=1 может быть правильным для тяжёлых задач?

33. Почему prefetch=1000 может убить latency и fairness?

34. Как concurrency listener container влияет на порядок обработки?

35. Можно ли гарантировать ordering при нескольких consumers?

36. Что такое DLX?

37. Что такое DLQ?

38. Что обязательно мониторить у DLQ?

39. Как построить delayed retry через TTL и DLX?

40. В чём минусы delayed retry через TTL queues?

41. Что такое quorum queue?

42. Почему quorum queue не решает exactly-once?

43. Почему publisher confirms особенно важны с quorum queues?

44. Что такое RabbitMQ stream и чем он отличается от queue?

45. Почему RabbitMQ не стоит использовать как event store?

46. Чем Spring `RabbitTemplate` полезнее ручного Java client в обычном Boot-сервисе?

47. Как настроить manual ack в Spring AMQP?

48. Где лучше держать retry policy: в listener-коде или container/error handler?

49. Какие метрики RabbitMQ ты добавишь в production dashboard?

50. Как бы ты провёл incident investigation при росте queue depth и consumer lag?

---

## Шпаргалка на 30 секунд

- RabbitMQ path: producer → exchange → binding/routing key → queue → consumer.

- Exchange маршрутизирует, queue хранит, consumer подтверждает обработку.

- Reliable publish = durable topology + persistent message + publisher confirms + returns/mandatory для unroutable.

- Reliable consume = manual ack после side effect + idempotent consumer + DLQ.

- Prefetch ограничивает unacked messages и является backpressure-механизмом.

- `requeue=true` без лимита создаёт poison-message loop.

- RabbitMQ хорош для routing/work queues/async commands; Kafka лучше для replayable event log.

---

## Что почитать дальше

1. [RabbitMQ Docs — AMQP 0-9-1 Model Explained](https://www.rabbitmq.com/tutorials/amqp-concepts) — базовая модель exchanges, queues, bindings и routing keys без Spring-магии.

2. [RabbitMQ Docs — Consumer Acknowledgements and Publisher Confirms](https://www.rabbitmq.com/docs/confirms) — главная страница по reliability: ack на consume side и confirms на publish side.

3. [RabbitMQ Docs — Reliability Guide](https://www.rabbitmq.com/docs/reliability) — как RabbitMQ смотрит на delivery guarantees, failures, acknowledgements и confirms.

4. [RabbitMQ Docs — Quorum Queues](https://www.rabbitmq.com/docs/quorum-queues) — что нужно знать про replicated durable queues и почему confirms/manual ack обязательны.

5. [RabbitMQ Docs — Java Client API Guide](https://www.rabbitmq.com/client-libraries/java-api-guide) — connection/channel model, publishing, consuming, client-level детали.

6. [Spring AMQP Reference](https://docs.spring.io/spring-amqp/reference/index.html) — главный источник по `RabbitTemplate`, `@RabbitListener`, listener containers, retries, confirms.

7. [Spring AMQP — AmqpTemplate / RabbitTemplate](https://docs.spring.io/spring-amqp/reference/amqp/template.html) — конкретно про template, publisher confirms и returns в Spring.

8. [Habr — RabbitMQ + Java Spring](https://habr.com/ru/articles/873450/) — простой русский вход в RabbitMQ + Spring для быстрого разгона перед hands-on.

9. [Habr — Обменники в RabbitMQ, которые не продают валюту](https://habr.com/ru/companies/otus/articles/926344/) — русскоязычный разбор exchange types с практическим фокусом.

10. [YouTube — RabbitMQ базовый курс за час](https://www.youtube.com/watch?v=4ESirwpvjzw) — быстро посмотреть UI, exchanges/queues и базовую механику глазами.

11. [YouTube — Spring Boot RabbitMQ Crash Course](https://www.youtube.com/watch?v=0--Ll3WHMTQ) — англоязычный практический walkthrough producer/consumer на Spring Boot.

---

## Недостающие смежные темы

- RabbitMQ Reliability — отдельная заметка нужна для confirms, returns, DLQ, quorum queues, retry и failure matrix глубже, чем basics.

- RabbitMQ Operations — monitoring, memory alarms, disk alarms, flow control, queue depth, cluster upgrades, backup definitions.

- RabbitMQ vs Kafka — важная тема для system design: broker queue vs distributed log, routing vs replay, consumer model.

- Message Idempotency — общая тема для RabbitMQ/Kafka/SQS: inbox table, business key, deduplication window, side effects.

- Spring AMQP Deep Dive — listener containers, error handlers, retry interceptors, transactions, connection/channel cache.

- Distributed Tracing for Messaging — propagation `traceparent`, correlation id, async spans, debugging delayed/redelivered messages.

- Backpressure in Messaging — prefetch, concurrency, bounded executors, queue depth, shedding, consumer autoscaling.
