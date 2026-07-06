---
type: skill
area: Integration
level: senior
status: weak
current_score: 1
target_score: 4
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - integration
related:
---

  - "[[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]]"

  - "[[08_Integration_Kafka_Redis/Kafka Delivery Semantics|Kafka Delivery Semantics]]"

  - "[[08_Integration_Kafka_Redis/Kafka Idempotency|Kafka Idempotency]]"

  - "[[08_Integration_Kafka_Redis/Kafka Offsets|Kafka Offsets]]"

  - "[[08_Integration_Kafka_Redis/Kafka Partitions and Consumer Groups|Kafka Partitions and Consumer Groups]]"

  - "[[08_Integration_Kafka_Redis/RabbitMQ Basics|RabbitMQ Basics]]"

  - "[[08_Integration_Kafka_Redis/Circuit Breaker Retry Timeout Backoff|Circuit Breaker Retry Timeout Backoff]]"

  - "[[06_Spring_Enterprise/Spring Transactions|Spring Transactions]]"

  - "[[06_Spring_Enterprise/Transaction Propagation|Transaction Propagation]]"

  - "[[07_Databases/Transaction Isolation|Transaction Isolation]]"

  - "[[07_Databases/Database Master Map|Database Master Map]]"

  - "[[08_Integration_Kafka_Redis/Redis Caching Patterns|Redis Caching Patterns]]"

---

# Saga Pattern

## TL;DR

Saga Pattern — это способ провести бизнес-операцию через несколько сервисов без глобальной ACID-транзакции: каждый сервис делает свою **локальную транзакцию** и запускает следующий шаг, а при сбое система выполняет **компенсирующие действия**.

Senior-суть: saga не «откатывает распределённую транзакцию», а переводит систему из одного согласованного состояния в другое через eventual consistency. Поэтому главные темы — durable state, idempotency, compensation design, retries, observability и понятные бизнес-инварианты.

Версия в этой заметке: Java 21+, Spring Boot 3.x/4.x, PostgreSQL, Kafka/RabbitMQ, Temporal/Camunda/Eventuate как возможные оркестраторы. Паттерн не привязан к конкретному брокеру или framework.

---

## Mental model

Представь не банковскую транзакцию, а оформление путешествия через трёх подрядчиков: авиакомпания, отель, аренда авто.

Один оператор не может открыть одну общую транзакцию на все компании и нажать `ROLLBACK`, если что-то пошло не так. Он может только сделать последовательность реальных действий: забронировать билет, забронировать отель, забронировать машину. Если машина не забронировалась, он не «откатывает» билет в техническом смысле. Он отправляет отдельное действие: отменить билет. Потом отдельное действие: отменить отель.

Где метафора ломается так же, как реальная saga:

- отмена может тоже упасть: сайт отеля недоступен, значит компенсацию нужно retry-ить;

- отмена может стоить штрафа: compensation не всегда возвращает мир в исходное состояние;

- билет мог быть уже выписан: после pivot step назад дороги нет, нужно идти вперёд или вручную разруливать;

- оператор может потерять блокнот: без durable saga state после restart никто не знает, что уже сделано;

- один и тот же запрос может прийти дважды: каждый шаг обязан быть idempotent;

- клиент видит промежуточное состояние: `ORDER_PENDING`, а не мгновенное `ORDER_CONFIRMED`.

> [!danger]

> Saga — не замена ACID там, где все данные живут в одной БД. Если операция укладывается в одну локальную транзакцию, обычная transaction проще, надёжнее и дешевле.

---

## Как это работает внутри

Saga нужна, когда одна бизнес-команда затрагивает несколько независимых transactional boundaries: разные сервисы, разные базы, внешние провайдеры, брокер, payment gateway, warehouse system.

Классический пример:

1. `OrderService` создаёт заказ.

2. `InventoryService` резервирует товар.

3. `PaymentService` списывает деньги.

4. `DeliveryService` создаёт доставку.

5. Если доставка не создана, нужно вернуть деньги, снять резерв товара и отменить заказ.

Главное отличие от обычной транзакции: между шагами нет единого lock, единого transaction log и единого rollback. Есть только локальные commits и дальнейшие корректирующие действия.

```mermaid

sequenceDiagram

  participant C as Client

  participant O as Order Service

  participant I as Inventory Service

  participant P as Payment Service

  participant D as Delivery Service

  C->>O: Create order

  O->>O: local tx: ORDER_PENDING

  O->>I: Reserve inventory

  I->>I: local tx: RESERVED

  I-->>O: InventoryReserved

  O->>P: Charge payment

  P->>P: local tx: CHARGED

  P-->>O: PaymentCharged

  O->>D: Create shipment

  D-->>O: ShipmentFailed

  O->>P: compensate: refund payment

  O->>I: compensate: release inventory

  O->>O: local tx: ORDER_CANCELLED

```

> [!info]

> На собесе не говори «saga делает rollback». Говори: «saga делает forward steps и compensating steps, каждый из которых является отдельной локальной транзакцией».

---

### Основные компоненты

| Компонент                   | Роль                                        | Что важно на Senior                                         |
| --------------------------- | ------------------------------------------- | ----------------------------------------------------------- |
| Local transaction           | Атомарное изменение внутри одного сервиса   | Должна фиксировать business state и событие/команду надёжно |
| Saga state                  | Durable состояние процесса                  | Без него restart pod-а ломает recovery                      |
| Step                        | Один бизнес-шаг                             | Должен иметь retry policy и timeout                         |
| Compensation                | Обратное бизнес-действие                    | Не всегда является техническим inverse operation            |
| Correlation ID              | Связь всех сообщений одной saga             | Нужен для трассировки, дедупликации и поддержки             |
| Idempotency key             | Защита от дублей                            | Нужен на каждом шаге и компенсации                          |
| Outbox                      | Атомарная публикация событий после local tx | Закрывает dual-write между DB и broker                      |
| Orchestrator                | Центральный coordinator                     | Явно хранит состояние и решает следующий шаг                |
| Choreography                | Event-driven реакция сервисов               | Меньше центра, больше неявных связей                        |
| Dead letter / manual repair | Канал для неразруленных кейсов              | В реальном production без этого saga неполная               |

---

### Две модели: choreography и orchestration

Saga может быть построена двумя основными способами.

**Choreography** — нет центрального координатора. Каждый сервис слушает события и публикует следующие.

```mermaid

flowchart LR

  A[OrderCreated] --> B[Inventory reserves]

  B --> C[InventoryReserved]

  C --> D[Payment charges]

  D --> E[PaymentCharged]

  E --> F[Delivery creates shipment]

  F --> G[ShipmentCreated]

```

**Orchestration** — есть saga orchestrator/process manager/workflow engine, который хранит состояние и отправляет команды сервисам.

```mermaid

flowchart TD

  C[Client command] --> O[Saga Orchestrator]

  O -->|ReserveInventory command| I[Inventory Service]

  I -->|InventoryReserved reply| O

  O -->|ChargePayment command| P[Payment Service]

  P -->|PaymentCharged reply| O

  O -->|CreateShipment command| D[Delivery Service]

  D -->|ShipmentFailed reply| O

  O -->|RefundPayment command| P

  O -->|ReleaseInventory command| I

  O -->|CancelOrder command| OS[Order Service]

```

| Критерий             | Choreography                          | Orchestration                                                      |
| -------------------- | ------------------------------------- | ------------------------------------------------------------------ |
| Control flow         | Размазан по сервисам                  | Собран в одном coordinator                                         |
| Coupling             | Через события                         | Через команды/ответы и orchestrator                                |
| Debugging            | Сложнее восстановить путь             | Проще видеть состояние saga                                        |
| Простые сценарии     | Хорошо                                | Может быть избыточно                                               |
| Сложные сценарии     | Быстро превращается в event spaghetti | Обычно лучше контролируется                                        |
| Ownership            | Каждый сервис сам решает реакцию      | Явный владелец процесса                                            |
| Failure handling     | Распределённое                        | Централизованное                                                   |
| Типичные инструменты | Kafka/RabbitMQ + Outbox               | Temporal, Camunda, Eventuate, Step Functions, custom state machine |

> [!tip]

> Senior-правило: если saga содержит 2-3 простых шага и понятные события, choreography может быть нормальной. Если шагов больше, есть branching, timeout, compensation, manual repair и SLA — лучше orchestration.

---

### State machine, а не «цепочка вызовов»

Нормальная saga — это state machine.

```mermaid

stateDiagram-v2

  [*] --> STARTED

  STARTED --> INVENTORY_RESERVED: reserve ok

  STARTED --> FAILED: reserve failed

  INVENTORY_RESERVED --> PAYMENT_CHARGED: charge ok

  INVENTORY_RESERVED --> COMPENSATING: charge failed

  PAYMENT_CHARGED --> SHIPMENT_CREATED: shipment ok

  PAYMENT_CHARGED --> COMPENSATING: shipment failed

  COMPENSATING --> PAYMENT_REFUNDED: refund ok

  PAYMENT_REFUNDED --> INVENTORY_RELEASED: release ok

  INVENTORY_RELEASED --> CANCELLED: cancel order ok

  SHIPMENT_CREATED --> COMPLETED

  FAILED --> [*]

  CANCELLED --> [*]

  COMPLETED --> [*]

```

В state machine должны быть:

- `saga_id`;

- `business_key`, например `order_id`;

- текущий state;

- version для optimistic locking;

- список выполненных шагов;

- список зарегистрированных компенсаций;

- retry counters;

- next retry timestamp;

- last error;

- correlation/trace ids;

- terminal states: `COMPLETED`, `CANCELLED`, `FAILED_MANUAL_REVIEW`.

---

### Compensation не равна rollback

Rollback в БД удаляет незафиксированное изменение так, будто его не было. Compensation — это новое бизнес-действие после commit.

| Было сделано          | Компенсация                     | Почему не rollback                                         |
| --------------------- | ------------------------------- | ---------------------------------------------------------- |
| Зарезервирован товар  | Снять резерв                    | Резерв уже видели другие процессы                          |
| Списаны деньги        | Сделать refund                  | Refund может занять время и отразиться отдельной операцией |
| Создана доставка      | Отменить доставку               | Курьерская система может взять штраф                       |
| Начислен бонус        | Списать бонус                   | Бонус мог быть уже потрачен                                |
| Отправлено письмо     | Отправить корректирующее письмо | Email нельзя «откатить»                                    |
| Создан внешний ticket | Закрыть ticket                  | Внешняя система живёт своей жизнью                         |

> [!warning]

> Самая частая ошибка — проектировать compensation как `DELETE row`. В production это почти всегда неверно: нужны audit trail, business status и отдельная компенсирующая операция.

---

### Pivot transaction

В saga полезно выделять три типа шагов.

| Тип шага    | Что означает                       | Пример                                                            |
| ----------- | ---------------------------------- | ----------------------------------------------------------------- |
| Compensable | Можно компенсировать               | Reserve inventory, create pending order                           |
| Pivot       | Точка невозврата                   | Capture payment, issue irreversible ticket, submit legal document |
| Retriable   | После pivot нужно довести до конца | Send confirmation, create shipment, update read model             |

После pivot step система обычно не должна идти назад обычной компенсацией. Она должна завершать процесс forward recovery или переводить кейс в manual review.

Пример: если деньги уже списаны и refund технически возможен, это ещё compensable. Если платёж ушёл в irreversible settlement window, это pivot. После этого `cancel order` уже не простой rollback, а отдельный business dispute/refund workflow.

---

### Минимальный Java-скелет orchestration saga

Это не production-framework, а компактная модель для понимания. В реальной системе состояние compensation stack должно быть durable, а не только в памяти.

```java

package demo.saga;



import java.util.ArrayDeque;

import java.util.Deque;

import java.util.UUID;



public final class OrderSagaOrchestrator {

    private final InventoryClient inventoryClient;

    private final PaymentClient paymentClient;

    private final DeliveryClient deliveryClient;

    private final OrderClient orderClient;



    public OrderSagaOrchestrator(InventoryClient inventoryClient,

                                 PaymentClient paymentClient,

                                 DeliveryClient deliveryClient,

                                 OrderClient orderClient) {

        this.inventoryClient = inventoryClient;

        this.paymentClient = paymentClient;

        this.deliveryClient = deliveryClient;

        this.orderClient = orderClient;

    }



    public void createOrder(CreateOrderCommand command) {

        UUID sagaId = UUID.randomUUID();

        Deque<Runnable> compensations = new ArrayDeque<>();



        try {

            orderClient.createPending(command.orderId(), sagaId);

            compensations.push(() -> orderClient.cancel(command.orderId(), sagaId));



            inventoryClient.reserve(command.orderId(), command.sku(), sagaId);

            compensations.push(() -> inventoryClient.release(command.orderId(), command.sku(), sagaId));



            paymentClient.charge(command.orderId(), command.amount(), sagaId);

            compensations.push(() -> paymentClient.refund(command.orderId(), command.amount(), sagaId));



            deliveryClient.createShipment(command.orderId(), sagaId);

            orderClient.confirm(command.orderId(), sagaId);

        } catch (RuntimeException failedStep) {

            compensate(compensations, failedStep);

            throw failedStep;

        }

    }



    private void compensate(Deque<Runnable> compensations, RuntimeException originalFailure) {

        while (!compensations.isEmpty()) {

            try {

                compensations.pop().run();

            } catch (RuntimeException compensationFailure) {

                originalFailure.addSuppressed(compensationFailure);

            }

        }

    }

}



record CreateOrderCommand(UUID orderId, String sku, long amount) {

}



interface OrderClient {

    void createPending(UUID orderId, UUID sagaId);

    void confirm(UUID orderId, UUID sagaId);

    void cancel(UUID orderId, UUID sagaId);

}



interface InventoryClient {

    void reserve(UUID orderId, String sku, UUID sagaId);

    void release(UUID orderId, String sku, UUID sagaId);

}



interface PaymentClient {

    void charge(UUID orderId, long amount, UUID sagaId);

    void refund(UUID orderId, long amount, UUID sagaId);

}



interface DeliveryClient {

    void createShipment(UUID orderId, UUID sagaId);

}

```

Что в этом коде специально упрощено:

- saga state хранится в памяти, значит теряется при restart;

- compensation failures только добавляются в suppressed exceptions, а в production их нужно retry-ить и мониторить;

- нет idempotency table;

- нет durable outbox;

- нет timeout/retry policy;

- нет optimistic lock на состояние saga;

- нет manual repair state.

Senior должен сразу увидеть эти ограничения.

---

### Production-grade skeleton

В production у каждого шага должен быть stable key и durable state transition.

| Что хранить                 | Зачем                                            |
| --------------------------- | ------------------------------------------------ |
| `saga_id`                   | Корреляция всех шагов                            |
| `saga_type`                 | Разные процессы: order, refund, onboarding       |
| `business_key`              | Например `order_id`; защита от duplicate command |
| `state`                     | Текущее состояние state machine                  |
| `version`                   | Optimistic locking при concurrent events         |
| `last_processed_message_id` | Дедупликация входящих reply/event                |
| `next_action_at`            | Retry/backoff scheduling                         |
| `attempts`                  | Контроль retry budget                            |
| `compensation_required`     | Понимание, нужно ли идти назад                   |
| `error_code`                | Диагностика и manual repair                      |
| `created_at/updated_at`     | SLA и мониторинг stuck sagas                     |

Пример перехода состояния:

```java

package demo.saga;



import java.util.UUID;



public final class SagaStateMachine {

    public SagaTransition onPaymentFailed(SagaInstance saga, UUID messageId) {

        if (saga.hasProcessed(messageId)) {

            return SagaTransition.noop(saga);

        }

        if (saga.state() != SagaState.INVENTORY_RESERVED) {

            throw new IllegalStateException("Unexpected state: " + saga.state());

        }

        return SagaTransition.to(saga.id(), SagaState.COMPENSATING_INVENTORY);

    }

}



record SagaInstance(UUID id, SagaState state, long version) {

    boolean hasProcessed(UUID messageId) {

        return false;

    }

}



record SagaTransition(UUID sagaId, SagaState nextState) {

    static SagaTransition noop(SagaInstance saga) {

        return new SagaTransition(saga.id(), saga.state());

    }



    static SagaTransition to(UUID sagaId, SagaState nextState) {

        return new SagaTransition(sagaId, nextState);

    }

}



enum SagaState {

    STARTED,

    INVENTORY_RESERVED,

    PAYMENT_CHARGED,

    SHIPMENT_CREATED,

    COMPENSATING_PAYMENT,

    COMPENSATING_INVENTORY,

    CANCELLED,

    COMPLETED,

    FAILED_MANUAL_REVIEW

}

```

> [!important]

> У saga должны быть тесты не только happy path, но и все точки падения: fail before commit, fail after commit, duplicate reply, missing event, compensation timeout, orchestrator restart, broker redelivery.

---

## Senior answer (30-60 секунд на собесе)

Saga Pattern — это паттерн управления distributed transaction через последовательность локальных транзакций и компенсаций. Он нужен, когда одна бизнес-операция затрагивает несколько сервисов или хранилищ, а 2PC нежелателен или невозможен.

Внутри saga обычно реализуется как state machine: каждый шаг делает локальный commit и публикует событие или reply, а при сбое запускаются compensating transactions в обратном порядке. Есть две модели: choreography через события и orchestration через coordinator/workflow engine.

Ломается saga на неидемпотентных шагах, недолговечном состоянии orchestrator-а, потерянных событиях, compensation failures, event spaghetti, плохой observability и неясных бизнес-инвариантах. Trade-off: мы избегаем distributed locks и 2PC, но получаем eventual consistency, больше состояний, сложнее тестирование и необходимость manual recovery. Не стоит использовать saga, если всё можно сделать одной локальной транзакцией или если бизнес требует строгой немедленной консистентности без промежуточных состояний.

---

## Production case

Симптом: ecommerce checkout иногда оставлял заказы в состоянии `PAYMENT_CHARGED`, но доставка не создавалась. Клиенты видели списание, товар оставался зарезервированным, заказ висел в `PENDING`. Поддержка вручную делала refunds.

Архитектура была такая:

- `OrderService` создавал order;

- `InventoryService` резервировал товар;

- `PaymentService` списывал деньги;

- `DeliveryService` создавал shipment;

- orchestration был написан как обычный Spring bean с цепочкой HTTP-вызовов;

- saga state частично лежал в памяти, частично в order status;

- компенсации вызывались синхронно в `catch`.

Первичные гипотезы:

1. `DeliveryService` нестабилен.

2. Не хватает HTTP timeout.

3. Kafka потеряла событие.

4. Payment gateway возвращает ложный success.

5. Order status обновляется не в том порядке.

Как проверяли:

- собрали trace по `order_id` и `saga_id`;

- посмотрели логи вокруг рестартов pod-а orchestrator-а;

- сравнили `payments`, `inventory_reservations`, `shipments`, `orders`;

- подняли метрики stuck orders по state age;

- проверили consumer lag и DLQ;

- воспроизвели падение pod-а после successful payment, но до compensation registration.

Root cause: orchestrator держал часть состояния saga в памяти. Когда pod рестартовал после списания денег, система теряла знание о необходимости создать shipment или сделать refund. Дополнительно `refund` не был idempotent: повторная compensation могла создать два refund-запроса у payment provider.

Фикс:

1. Ввели durable `saga_instances` table со state, version, retry counters и last error.

2. Каждый шаг стал idempotent по `(saga_id, step_name)` или business idempotency key.

3. Команды наружу стали публиковаться через [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]], чтобы не было dual-write между DB и Kafka.

4. Compensation превратили в отдельные durable steps, а не best-effort код в `catch`.

5. Добавили DLQ и `FAILED_MANUAL_REVIEW` для кейсов, где автоматическая компенсация исчерпала retry budget.

6. Добавили метрики: количество sagas по state, возраст старейшей saga, compensation failures, retry attempts, DLQ rate.

7. В integration tests через [[06_Spring_Enterprise/Testcontainers|Testcontainers]] стали убивать orchestrator после каждого шага и проверять recovery.

После фикса:

- restart orchestrator-а не терял процесс;

- повторные сообщения не меняли состояние дважды;

- refund стал идемпотентным;

- stuck sagas стали видны до обращения клиента;

- manual support получил точный state и error reason.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **Saga — это не технический rollback.**

   Компенсация — отдельное бизнес-действие после commit. Она может быть частичной, платной, долгой, неидеальной или невозможной.

2. **Durable saga state важнее красивой схемы.**

   Если coordinator умер, система должна знать: какой шаг завершён, какая компенсация зарегистрирована, что retry-ить и когда переводить в manual review.

3. **Idempotency нужна в каждом шаге, а не только в consumer-е.**

   Повториться может команда, event, HTTP request, reply, compensation, timeout result, callback от payment gateway.

4. **Choreography плохо масштабируется по когнитивной сложности.**

   При 2-3 шагах нормально. При branching, timeouts, human approval, compensation и SLA быстро получается event spaghetti.

5. **Outbox и saga решают разные части проблемы.**

   Saga управляет бизнес-процессом. Outbox обеспечивает atomic local state change + event publishing. Saga без Outbox часто ломается на dual-write.

6. **Retry может ухудшить инцидент.**

   Если retry-ить non-idempotent payment charge, можно списать деньги дважды. Если retry-ить без budget/jitter, можно добить деградирующий downstream.

7. **Состояние `PENDING` — часть UX и доменной модели.**

   Eventual consistency должна быть видна в API, UI, SLA и поддержке. Нельзя притворяться, что операция завершилась мгновенно.

---

## Типичные ошибки и антипаттерны

### 1. Синхронная HTTP-цепочка вместо saga

Плохо:

```java

package demo.saga.bad;



public final class BadCheckoutService {

    private final InventoryClient inventory;

    private final PaymentClient payment;

    private final DeliveryClient delivery;



    public BadCheckoutService(InventoryClient inventory, PaymentClient payment, DeliveryClient delivery) {

        this.inventory = inventory;

        this.payment = payment;

        this.delivery = delivery;

    }



    public void checkout(String orderId) {

        inventory.reserve(orderId);

        payment.charge(orderId);

        delivery.ship(orderId);

    }

}



interface InventoryClient {

    void reserve(String orderId);

}



interface PaymentClient {

    void charge(String orderId);

}



interface DeliveryClient {

    void ship(String orderId);

}

```

Почему ломается: нет durable state, нет компенсаций, нет retry policy, нет recovery после restart, нет понятного intermediate state.

---

### 2. Компенсация без идемпотентности

Плохо:

```java

package demo.saga.bad;



public final class BadPaymentCompensation {

    private final PaymentGateway gateway;



    public BadPaymentCompensation(PaymentGateway gateway) {

        this.gateway = gateway;

    }



    public void refund(String orderId, long amount) {

        gateway.refund(orderId, amount);

    }

}



interface PaymentGateway {

    void refund(String orderId, long amount);

}

```

Почему ломается: если compensation command придёт дважды, provider может создать два refund-а. Правильный контракт должен использовать stable idempotency key: `refund:{sagaId}:{step}`.

Лучше:

```java

package demo.saga.good;



import java.util.UUID;



public final class PaymentCompensation {

    private final PaymentGateway gateway;



    public PaymentCompensation(PaymentGateway gateway) {

        this.gateway = gateway;

    }



    public void refund(UUID sagaId, String orderId, long amount) {

        String idempotencyKey = "refund:" + sagaId + ":payment";

        gateway.refund(orderId, amount, idempotencyKey);

    }

}



interface PaymentGateway {

    void refund(String orderId, long amount, String idempotencyKey);

}

```

---

### 3. Saga state только в памяти

Плохо:

```java

package demo.saga.bad;



import java.util.Map;

import java.util.UUID;

import java.util.concurrent.ConcurrentHashMap;



public final class InMemorySagaStore {

    private final Map<UUID, String> states = new ConcurrentHashMap<>();



    public void save(UUID sagaId, String state) {

        states.put(sagaId, state);

    }



    public String get(UUID sagaId) {

        return states.get(sagaId);

    }

}

```

Почему ломается: restart pod-а, redeploy, OOM kill, node eviction — и процесс потерян. Для production нужен durable store или workflow engine с durable history.

---

### 4. Публикация event после local transaction без Outbox

Плохо:

```java

package demo.saga.bad;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class BadOrderStep {

    private final OrderRepository orders;

    private final EventPublisher publisher;



    public BadOrderStep(OrderRepository orders, EventPublisher publisher) {

        this.orders = orders;

        this.publisher = publisher;

    }



    @Transactional

    public void createOrder(String orderId) {

        orders.save(orderId);

        publisher.publish(new OrderCreated(orderId));

    }

}



interface OrderRepository {

    void save(String orderId);

}



interface EventPublisher {

    void publish(OrderCreated event);

}



record OrderCreated(String orderId) {

}

```

Почему ломается: DB commit и broker publish не атомарны. Если одно случилось, а второе нет — saga теряет шаг. Локальный шаг saga должен писать business state и outbox event в одной transaction.

---

### 5. Компенсация через физическое удаление

Плохо:

```java

package demo.saga.bad;



public final class BadOrderCompensation {

    private final OrderRepository orders;



    public BadOrderCompensation(OrderRepository orders) {

        this.orders = orders;

    }



    public void cancel(String orderId) {

        orders.delete(orderId);

    }

}



interface OrderRepository {

    void delete(String orderId);

}

```

Почему ломается: теряется audit trail, downstream уже мог увидеть `OrderCreated`, поддержка не понимает историю, повторные события становятся неразрешимыми. Лучше менять статус: `CANCELLED`, `COMPENSATED`, `FAILED_MANUAL_REVIEW`.

---

### 6. Бесконечный retry без бюджета

Плохо:

```java

package demo.saga.bad;



public final class InfiniteRetry {

    public void execute(Runnable step) {

        while (true) {

            try {

                step.run();

                return;

            } catch (RuntimeException ignored) {

                // retry forever

            }

        }

    }

}

```

Почему ломается: такой retry может забить downstream, broker, connection pool и thread pool. Нужны timeout, exponential backoff, jitter, retry budget, DLQ/manual review.

---

### 7. Непонятный ownership процесса

Антипаттерн: `OrderService`, `PaymentService`, `InventoryService` и `DeliveryService` все считают себя владельцами checkout saga.

Итог:

- непонятно, кто переводит заказ в final state;

- разные сервисы начинают компенсировать одно и то же;

- support не знает, где смотреть правду;

- изменения процесса требуют правок во всех сервисах.

Senior-решение: явно назначить process owner. Это может быть отдельный orchestrator или доменный сервис, но ownership должен быть один.

---

## Практика руками

1. **Собери простую orchestrated saga in-memory.**

   Сделай Java-класс `OrderSagaOrchestrator` с шагами `reserveInventory`, `chargePayment`, `createShipment` и компенсациями. Проверяемый результат: при падении `createShipment` вызываются `refundPayment` и `releaseInventory` в обратном порядке.

2. **Добавь durable saga state.**

   Создай таблицу `saga_instances` в PostgreSQL и сохраняй state после каждого шага. Проверяемый результат: после restart приложения saga продолжает выполнение с последнего сохранённого state.

3. **Проверь idempotency.**

   Добавь таблицу `processed_saga_messages(saga_id, step_name, message_id)`. Дважды отправь один и тот же reply. Проверяемый результат: состояние saga меняется один раз.

4. **Свяжи saga с Outbox.**

   В локальной транзакции шага записывай domain state и outbox command/event. Проверяемый результат: если transaction rollback, outbox row не появляется.

5. **Смоделируй compensation failure.**

   Сделай `refundPayment` нестабильным: первые 2 попытки падают, третья успешна. Проверяемый результат: saga остаётся в compensation state, retry-ится с backoff и не теряет процесс.

6. **Сделай dashboard stuck sagas.**

   Метрики: count by state, max age by state, compensation failures, retries exhausted. Проверяемый результат: видно, какие sagas старше SLA.

---

## Interview questions

1. Что такое Saga Pattern и какую проблему он решает?

2. Чем saga отличается от distributed transaction / 2PC?

3. Что такое compensating transaction и почему это не rollback?

4. Чем choreography отличается от orchestration?

5. Почему saga без idempotency опасна?

6. Как Outbox Pattern связан с saga?

7. Что произойдёт, если orchestrator упадёт после списания денег, но до создания доставки?

8. Как бы ты спроектировал manual recovery для stuck saga?

9. Где граница применимости saga? Когда лучше оставить монолит или одну БД?

---

## 50 follow-up questions

1. Почему saga не гарантирует immediate consistency?

2. Что такое local transaction в контексте saga?

3. Почему нельзя держать DB transaction открытой на весь distributed workflow?

4. Что такое compensation failure?

5. Что делать, если compensation тоже не может выполниться?

6. Чем retry отличается от compensation?

7. Что такое forward recovery?

8. Что такое backward recovery?

9. Что такое pivot transaction?

10. Как определить pivot step в payment flow?

11. Почему refund не всегда равен rollback payment?

12. Какие шаги saga должны быть idempotent?

13. Какой idempotency key выбрать для команды `ChargePayment`?

14. Какой idempotency key выбрать для команды `RefundPayment`?

15. Как дедуплицировать reply от внешнего payment provider?

16. Почему choreography может превратиться в event spaghetti?

17. Когда choreography лучше orchestration?

18. Когда orchestration лучше choreography?

19. Чем saga orchestrator отличается от god service?

20. Где хранить состояние saga?

21. Какие поля нужны в таблице `saga_instances`?

22. Зачем saga state нужен `version`?

23. Как optimistic locking помогает orchestrator-у?

24. Что делать, если два event-а одновременно двигают одну saga?

25. Как связать saga с tracing?

26. Какие метрики нужны для saga в production?

27. Что такое stuck saga?

28. Как определить SLA для промежуточного состояния?

29. Как проектировать API, если заказ может быть `PENDING`?

30. Почему `200 OK` на create order не обязательно значит `COMPLETED`?

31. Как работает saga с Kafka at-least-once delivery?

32. Почему Kafka exactly-once не решает внешнюю БД и payment gateway?

33. Как Outbox закрывает dual-write в шаге saga?

34. Почему consumer всё равно должен быть idempotent при использовании Outbox?

35. Что делать, если event опубликован, но mark-as-published не прошёл?

36. Как saga взаимодействует с DLQ?

37. Когда событие из DLQ можно replay-ить автоматически?

38. Когда нужен manual review вместо бесконечного retry?

39. Как тестировать saga на restart orchestrator-а?

40. Как тестировать падение между local commit и publish command?

41. Как тестировать duplicate events?

42. Как тестировать compensation ordering?

43. Как обрабатывать timeout неизвестного результата?

44. Почему timeout не означает failure операции?

45. Что делать, если payment charge timeout, но деньги реально списались?

46. Почему компенсации должны быть наблюдаемыми как отдельные бизнес-события?

47. Какие данные нельзя удалять при compensation?

48. Как saga связана с CQRS?

49. Как saga связана с Event Sourcing?

50. Как объяснить бизнесу, что saga вводит промежуточные состояния и eventual consistency?

---

## Шпаргалка на 30 секунд

- Saga = sequence of local transactions + compensating transactions.

- Это не rollback: compensation — новое бизнес-действие после commit.

- Две модели: choreography через события и orchestration через coordinator/state machine.

- Production saga требует durable state, idempotency, correlation id, outbox, retry/backoff, DLQ/manual review.

- Choreography проще стартует, orchestration проще отлаживать в сложных процессах.

- Не используй saga, если всё можно сделать одной локальной транзакцией в одной БД.

---

## Что почитать дальше

1. [Microservices.io — Pattern: Saga](https://microservices.io/patterns/data/saga.html) — базовое определение от Chris Richardson: local transactions, events, compensations, choreography/orchestration.

2. [Microsoft Azure Architecture Center — Saga design pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/saga) — хорошо разложены compensable/pivot/retriable transactions и cloud-level trade-offs.

3. [AWS Prescriptive Guidance — Saga patterns](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/saga.html) — практичный взгляд на continuation/compensation и варианты choreography/orchestration.

4. [Temporal — Saga Pattern Made Easy](https://temporal.io/blog/saga-pattern-made-easy) — полезно понять, почему durable workflow engine закрывает часть боли с retries, timeouts и compensation.

5. [Temporal — Compensating Actions](https://temporal.io/blog/compensating-actions-part-of-a-complete-breakfast-with-sagas) — хороший материал про порядок регистрации компенсаций и edge cases.

6. [Habr / OTUS — Паттерн Saga в микросервисной архитектуре](https://habr.com/ru/companies/otus/articles/751134/) — русскоязычное введение, удобно для первого прохода.

7. [Habr — Микросервисы и данные: как Saga-паттерн спасает от хаоса транзакций](https://habr.com/ru/articles/906166/) — русский обзор плюсов/минусов и стоимости сложности.

8. [YouTube — Chris Richardson: Using sagas to maintain data consistency in a microservice architecture](https://www.youtube.com/watch?v=YPbGW3Fnmbc) — классический доклад автора Microservices Patterns.

9. [YouTube / JUG.ru — Паттерн «Сага» для распределённых транзакций](https://www.youtube.com/watch?v=9vfuqDVWZ04) — русскоязычный доклад, полезен для собеседований и терминологии.

10. [Confluent — The Transactional Outbox Pattern](https://developer.confluent.io/courses/microservices/the-transactional-outbox-pattern/) — нужен рядом с saga, потому что почти каждый шаг saga упирается в dual-write.

---

## Недостающие смежные темы

- [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]] — нужен, чтобы локальный шаг saga атомарно менял БД и публиковал событие.

- [[08_Integration_Kafka_Redis/Kafka Idempotency|Kafka Idempotency]] — без идемпотентности saga ломается на duplicate commands/events/replies.

- [[08_Integration_Kafka_Redis/Kafka Delivery Semantics|Kafka Delivery Semantics]] — нужно понимать at-least-once, exactly-once boundaries и почему бизнес-дубли всё равно возможны.

- [[08_Integration_Kafka_Redis/Circuit Breaker Retry Timeout Backoff|Circuit Breaker Retry Timeout Backoff]] — retry и timeout policy для шагов saga напрямую влияет на consistency и нагрузку.

- [[06_Spring_Enterprise/Spring Transactions|Spring Transactions]] — каждый шаг saga должен быть корректной local transaction.

- [[07_Databases/Transaction Isolation|Transaction Isolation]] — важно для invariant checks внутри локального шага.

- [[10_Architecture/CQRS|CQRS]] — часто используется рядом с saga, когда write model eventually обновляет read model.

- [[10_Architecture/Event Sourcing|Event Sourcing]] — альтернативный способ хранить историю процесса и восстанавливать state machine.

- Workflow Engines Temporal Camunda — отдельная заметка нужна для durable orchestration, timers, retries и long-running workflows.

- [[12_Observability_Production/OpenTelemetry|Distributed Tracing]] — без trace/correlation id отлаживать saga почти невозможно.
