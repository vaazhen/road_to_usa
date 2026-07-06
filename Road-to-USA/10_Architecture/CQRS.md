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

  - "[[10_Architecture/Architecture Master Map|Architecture Master Map]]"

  - "[[09_System_Design/System Design Master Map|System Design Master Map]]"

  - "[[10_Architecture/Bounded Context|Bounded Context]]"

  - "[[10_Architecture/Clean Architecture|Clean Architecture]]"

  - "[[09_System_Design/API Design|API Design]]"

  - "[[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]]"

  - "[[08_Integration_Kafka_Redis/Saga Pattern|Saga Pattern]]"

  - "[[08_Integration_Kafka_Redis/Kafka Delivery Semantics|Kafka Delivery Semantics]]"

  - "[[08_Integration_Kafka_Redis/Kafka Idempotency|Kafka Idempotency]]"

  - "[[06_Spring_Enterprise/Spring Transactions|Spring Transactions]]"

  - "[[08_Integration_Kafka_Redis/Redis Caching Patterns|Redis Caching Patterns]]"

  - "[[07_Databases/Database Master Map|Database Master Map]]"

---

# CQRS

## TL;DR

CQRS (Command Query Responsibility Segregation) — это разделение модели изменения состояния и модели чтения данных. Команды (commands) меняют систему и проверяют инварианты, запросы (queries) читают оптимизированное представление и не меняют состояние.

На Senior-уровне важно не путать CQRS с Event Sourcing: CQRS можно сделать на одной PostgreSQL базе с разными tables/views, а можно построить отдельные read models через Kafka/Outbox/проекции. Главная цена паттерна — eventual consistency, дублирование моделей и эксплуатационная сложность.

Версия в этой заметке: Java 21+, Spring Boot 3.x/4.x, PostgreSQL/Kafka/Redis/Elasticsearch, modular monolith или microservices, production backend с реальными SLA.

---

## Mental model

Представь банк с двумя разными зонами.

Первая зона — операционное окно. Там принимают заявления: открыть счёт, перевести деньги, заблокировать карту. Сотрудник проверяет документы, лимиты, правила AML, баланс, статус счёта. Это write side: команды, доменная модель, транзакции, инварианты.

Вторая зона — информационный терминал. Там клиент смотрит историю операций, баланс, выписку, графики расходов. Терминал не должен решать, можно ли переводить деньги. Он должен быстро показать удобную картину. Это read side: read model, projections, materialized views, search indexes, caches.

Если операционное окно будет каждый раз строить красивую выписку для мобильного приложения, оно станет медленным. Если терминал начнёт сам менять баланс, банк развалится.

> [!warning] Где метафора ломается как реальная система

> - Информационный терминал может отставать от операционного окна. Это eventual consistency: платёж уже принят, но read model обновится через 200 мс или через несколько секунд.

> - Иногда клиенту после команды нужно показать результат сразу. Тогда write side возвращает `id/status/version`, а UI либо делает read-your-writes через write model, либо ждёт обновления projection.

> - Если два операционных окна меняют один счёт, нужен контроль конкурентности: optimistic locking, unique constraints, idempotency, transaction isolation.

> - Если терминал показывает неверную выписку, проблема может быть не в домене, а в projection lag, dead-letter, schema evolution или сломанной replay-логике.

---

## Как это работает внутри

Базовая идея CQRS: один путь отвечает за изменение состояния, другой — за чтение.

```mermaid

flowchart LR

  Client[Client] --> CMD[Command API]

  CMD --> CH[Command Handler]

  CH --> WM[Write Model]

  WM --> DB[(Write DB)]

  CH --> EV[Domain Event]

  EV --> OUT[(Outbox)]

  OUT --> BUS[Kafka or Event Bus]

  BUS --> PR[Projection Handler]

  PR --> RM[(Read Model)]

  Client --> Q[Query API]

  Q --> QS[Query Service]

  QS --> RM

```

Команда выражает намерение что-то изменить: `CreateOrder`, `CancelBooking`, `CapturePayment`, `ChangeEmail`. Команда не должна быть просто DTO для CRUD-операции. Хорошая команда называется языком бизнеса и содержит данные, необходимые для принятия решения.

Запрос выражает потребность прочитать данные: `GetOrderDetails`, `SearchOrders`, `ListAvailableRooms`, `GetCustomerTimeline`. Запрос не меняет состояние, не публикует доменные события и не открывает бизнес-транзакции на запись.

| Термин          | Смысл                                  | Senior-нюанс                                       |
| --------------- | -------------------------------------- | -------------------------------------------------- |
| Command         | Намерение изменить состояние           | Может быть отклонена доменными правилами           |
| Command handler | Use case, который обрабатывает команду | Держит transaction boundary и вызывает write model |
| Write model     | Модель для инвариантов и изменений     | Не обязана быть удобной для UI                     |
| Domain event    | Факт, что уже случилось                | Нельзя обрабатывать как команду                    |
| Projection      | Обновление read model из событий       | Должно быть идемпотентным и replayable             |
| Read model      | Оптимизированная модель чтения         | Может быть денормализованной, eventual consistent  |
| Query handler   | Обработчик чтения                      | Не должен менять observable state                  |

> [!tip] Ключевая мысль

> CQRS — это не обязательно две базы, Kafka и Event Sourcing. Минимальный CQRS может быть двумя классами в одном модуле: `CommandService` для записи и `QueryService` для чтения.

### CQS vs CQRS

CQS (Command Query Separation) — принцип на уровне методов: метод либо меняет состояние, либо возвращает данные. CQRS — архитектурное развитие этой идеи: разные модели и часто разные pipelines для записи и чтения.

| Подход                   | Уровень        | Пример                                              | Где применим                                |
| ------------------------ | -------------- | --------------------------------------------------- | ------------------------------------------- |
| CQS                      | Метод/класс    | `void cancelOrder()` и `OrderView getOrder()`       | Почти везде                                 |
| CQRS lite                | Service/module | `OrderCommandService` и `OrderQueryService`         | Сложные use cases + простое чтение          |
| CQRS with projections    | Subsystem      | Write DB + read tables                              | High-read APIs, dashboards                  |
| CQRS with event sourcing | Architecture   | Event Store + projections                           | Audit-heavy domains, event replay           |
| Distributed CQRS         | Microservices  | Service owns writes, other services own read models | Cross-service queries без distributed joins |

### Минимальная структура в Java/Spring

```text

src/main/java/com/acme/orders

  command

    PlaceOrderCommand.java

    PlaceOrderHandler.java

  domain

    Order.java

    OrderRepository.java

    OrderPlacedEvent.java

  query

    OrderDetailsView.java

    OrderQueryService.java

  projection

    OrderProjectionHandler.java

  infrastructure

    JpaOrderRepository.java

    JdbcOrderQueryService.java

    OutboxEventPublisher.java

```

Command side отвечает за invariant correctness.

```java

package demo.cqrs;



import java.util.UUID;



public record PlaceOrderCommand(UUID customerId, String sku, int quantity) {

    public PlaceOrderCommand {

        if (customerId == null) throw new IllegalArgumentException("customerId is required");

        if (sku == null || sku.isBlank()) throw new IllegalArgumentException("sku is required");

        if (quantity <= 0) throw new IllegalArgumentException("quantity must be positive");

    }

}

```

```java

package demo.cqrs;



import java.util.UUID;



public final class Order {

    private final UUID id;

    private final UUID customerId;

    private String status;



    private Order(UUID id, UUID customerId) {

        this.id = id;

        this.customerId = customerId;

        this.status = "PLACED";

    }



    public static Order place(UUID customerId) {

        return new Order(UUID.randomUUID(), customerId);

    }



    public void cancel() {

        if ("SHIPPED".equals(status)) {

            throw new IllegalStateException("shipped order cannot be cancelled");

        }

        this.status = "CANCELLED";

    }



    public UUID id() {

        return id;

    }



    public UUID customerId() {

        return customerId;

    }



    public String status() {

        return status;

    }

}

```

Command handler держит транзакцию, вызывает домен и сохраняет событие через Outbox.

```java

package demo.cqrs;



import java.util.UUID;

import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class PlaceOrderHandler {

    private final OrderRepository orders;

    private final OutboxRepository outbox;



    public PlaceOrderHandler(OrderRepository orders, OutboxRepository outbox) {

        this.orders = orders;

        this.outbox = outbox;

    }



    @Transactional

    public UUID handle(PlaceOrderCommand command) {

        Order order = Order.place(command.customerId());

        orders.save(order);

        outbox.save(new OrderPlacedEvent(order.id(), order.customerId()));

        return order.id();

    }

}



interface OrderRepository {

    void save(Order order);

}



interface OutboxRepository {

    void save(OrderPlacedEvent event);

}



record OrderPlacedEvent(UUID orderId, UUID customerId) {}

```

Query side читает удобное представление, не доменную модель.

```java

package demo.cqrs;



import java.time.Instant;

import java.util.UUID;



public record OrderDetailsView(

        UUID orderId,

        String customerName,

        String status,

        int itemsCount,

        Instant updatedAt

) {}

```

```java

package demo.cqrs;



import java.util.Optional;

import java.util.UUID;

import org.springframework.jdbc.core.simple.JdbcClient;

import org.springframework.stereotype.Service;



@Service

public class OrderQueryService {

    private final JdbcClient jdbc;



    public OrderQueryService(JdbcClient jdbc) {

        this.jdbc = jdbc;

    }



    public Optional<OrderDetailsView> findDetails(UUID orderId) {

        return jdbc.sql("""

                select order_id, customer_name, status, items_count, updated_at

                from order_details_read_model

                where order_id = :orderId

                """)

                .param("orderId", orderId)

                .query(OrderDetailsView.class)

                .optional();

    }

}

```

> [!info] Почему query side часто через JDBC, а command side через JPA

> Write side может использовать JPA/Hibernate, потому что там важны aggregate boundaries, dirty checking и optimistic locking. Read side часто проще и быстрее через SQL/JdbcClient/jOOQ, потому что там важны shape ответа, join-ы, pagination, indexes и отсутствие N+1.

### Варианты реализации

CQRS бывает разной глубины. Senior обязан выбрать минимальный вариант, который решает проблему, а не сразу тащить Event Sourcing.

| Вариант                     | Как устроен                                       | Плюсы                              | Минусы                               | Когда брать                                   |
| --------------------------- | ------------------------------------------------- | ---------------------------------- | ------------------------------------ | --------------------------------------------- |
| Separate services in one DB | Разные command/query services, одна схема         | Просто, быстро внедрить            | Нет независимого scaling read/write  | Сложная логика записи, но умеренная нагрузка  |
| Read tables in same DB      | Write tables + denormalized read tables           | Быстрые API, простой deploy        | Надо обновлять projections           | Dashboards, search pages, heavy joins         |
| Separate read DB            | PostgreSQL write + Elasticsearch/Redis/Mongo read | Независимое масштабирование чтения | Lag, replay, ops complexity          | Search, feeds, analytics-like reads           |
| Event-driven CQRS           | Events через Outbox/Kafka, projections async      | Loose coupling, replay             | Идемпотентность, ordering, DLQ       | Microservices, high-read, cross-service views |
| Event Sourcing + CQRS       | Истина — event log, state строится из событий     | Audit, temporal queries, replay    | Высокая сложность модели и evolution | Banking-like audit, сложные state transitions |

### CQRS без Event Sourcing

Самый частый production-вариант: обычные таблицы остаются source of truth, а read model строится отдельно.

```mermaid

flowchart TB

  API[Command API] --> TX[DB transaction]

  TX --> WT[(orders write tables)]

  TX --> OB[(outbox table)]

  OB --> PUB[Outbox publisher]

  PUB --> K[Kafka topic]

  K --> PROJ[Projection consumer]

  PROJ --> RT[(order_details_read_model)]

  QAPI[Query API] --> RT

```

Такой вариант хорошо сочетается с [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]], [[08_Integration_Kafka_Redis/Kafka Delivery Semantics|Kafka Delivery Semantics]], [[08_Integration_Kafka_Redis/Kafka Idempotency|Kafka Idempotency]], [[06_Spring_Enterprise/Spring Transactions|Spring Transactions]] и [[07_Databases/Database Master Map|Database Master Map]].

### CQRS с Event Sourcing

При Event Sourcing write side не хранит только текущую строку заказа. Он пишет события: `OrderPlaced`, `PaymentAuthorized`, `OrderShipped`, `OrderCancelled`. Текущее состояние aggregate восстанавливается из event stream.

```mermaid

flowchart LR

  CMD[Command] --> AGG[Aggregate rebuild from events]

  AGG --> DEC[Validate invariant and decide]

  DEC --> ES[(Append events)]

  ES --> PR1[Projection orders_view]

  ES --> PR2[Projection customer_timeline]

  ES --> PR3[Projection search_index]

```

> [!warning] CQRS != Event Sourcing

> CQRS разделяет запись и чтение. Event Sourcing меняет способ хранения состояния. Их часто используют вместе, но это разные решения с разной ценой.

### Eventual consistency

Если read model обновляется асинхронно, после успешной команды пользователь может некоторое время видеть старые данные.

| Проблема                   | Как проявляется                                 | Что делать                                                    |
| -------------------------- | ----------------------------------------------- | ------------------------------------------------------------- |
| Read-your-writes           | Пользователь создал заказ, но список ещё пустой | Возвращать id/status, poll by id, wait for projection version |
| Projection lag             | Read model отстаёт от write model               | Метрика lag, DLQ, replay, backpressure                        |
| Duplicate events           | Projection применяет событие дважды             | Idempotency key, event id table, upsert                       |
| Out-of-order events        | Старое событие перетирает новое                 | Aggregate version, monotonic sequence, compare-and-set        |
| Partial projection failure | Один read model обновился, другой нет           | Per-projection offsets, DLQ, replay tooling                   |

### Где держать инварианты

Инварианты всегда проверяются на write side. Read side может иметь любые удобные поля, но не должен принимать бизнес-решения.

| Инвариант                          | Где проверять                               | Почему не на read side                       |
| ---------------------------------- | ------------------------------------------- | -------------------------------------------- |
| Нельзя списать больше баланса      | Command handler / aggregate / DB constraint | Read balance может отставать                 |
| Нельзя забронировать занятый слот  | Write transaction + lock/unique constraint  | Search index может быть stale                |
| Нельзя отменить доставленный заказ | Domain model                                | UI/read model не источник истины             |
| Команда должна быть идемпотентной  | Command side + idempotency table            | Повтор может прийти до обновления projection |
| Нельзя нарушить лимит клиента      | Write side + consistent source              | Projection lag даст race condition           |

---

## Senior answer (30-60 секунд на собесе)

CQRS — это разделение модели записи и модели чтения. Команды меняют состояние и проверяют инварианты, запросы читают оптимизированные read models и не имеют side effects.

В production это полезно, когда запись и чтение имеют разные требования: сложные бизнес-инварианты на write side, тяжёлые join-ы/search/dashboards на read side, разные нагрузки, разные storage engines или cross-service read views.

Внутри обычно есть command handler с транзакционной границей, write model как source of truth, события через Outbox/Kafka и projection handlers, которые строят read model. CQRS ломается на eventual consistency, duplicate/out-of-order events, projection lag, replay, schema evolution и неправильном переносе бизнес-правил в read side.

Trade-offs: быстрее и чище read API, лучше scalability и isolation моделей, но больше кода, больше операционной сложности и сложнее user experience после записи. Не использовать для простого CRUD, маленьких сервисов без read/write asymmetry, команд без сложных инвариантов и команд, где команда обязана синхронно вернуть полную консистентную view без допущений.

---

## Production case

Симптом: endpoint `GET /accounts/{id}/statement` начал регулярно давать p95 4–7 секунд и периодические timeouts. При этом write path платежей работал нормально. В Grafana было видно: CPU базы растёт на отчётных запросах, connection pool забивается read-запросами, а транзакционные операции начинают ждать connections.

Исходная модель была CRUD-like: один и тот же JPA aggregate `Account` использовался и для записи платежей, и для чтения выписки. Выписка строилась через несколько join-ов, сортировку, фильтры, расчёт running balance и подтягивание customer/merchant metadata.

Гипотезы:

- не хватает индексов;

- Hibernate генерирует плохой SQL;

- N+1 по merchant/customer;

- autovacuum/statistics;

- connection pool слишком маленький;

- нужно вынести чтение на replica.

Проверяли:

- `EXPLAIN ANALYZE` для главного SQL;

- `pg_stat_statements` по top queries;

- Hibernate SQL logs на staging;

- p95/p99 endpoint latency;

- pool metrics HikariCP;

- CPU/IO wait PostgreSQL;

- количество строк, которые сортируются и фильтруются после join-ов.

Root cause: endpoint чтения строил UI-friendly view из write-optimized схемы. Индексы помогли частично, но запрос всё равно был тяжёлым: слишком много join-ов, runtime aggregation, pagination по большой истории, N+1 в одном optional path. Главная ошибка — одна модель пыталась быть одновременно transactional write model и read-optimized report model.

Фикс: сделали CQRS-lite без Event Sourcing.

1. Write side оставили source of truth: `accounts`, `transactions`, `holds`, `ledger_entries`.

2. В той же транзакции с записью платежа начали писать событие в `outbox`.

3. Projection worker строил таблицу `account_statement_read_model`.

4. Query endpoint перешёл на один прямой SQL по read table.

5. Добавили `projection_version`, `event_id`, idempotent upsert.

6. UI после команды показывал `PENDING` до достижения нужной projection version.

Схема фикса:

```mermaid

flowchart LR

  POST[POST payment command] --> TX[Write transaction]

  TX --> LEDGER[(ledger_entries)]

  TX --> OUTBOX[(outbox)]

  OUTBOX --> PUB[Outbox publisher]

  PUB --> TOPIC[account-events]

  TOPIC --> PROJ[Statement projection]

  PROJ --> READ[(account_statement_read_model)]

  GET[GET statement query] --> READ

```

Результат:

| Метрика                             |              До |      После |
| ----------------------------------- | --------------: | ---------: |
| `GET statement` p95                 |           4-7 s | 120-250 ms |
| DB CPU на read peak                 |          85-95% |     35-45% |
| Hikari pool saturation              |           Часто |      Редко |
| Количество join-ов в query endpoint |             6-9 |        0-1 |
| Projection lag p95                  | Не было метрики |   < 500 ms |

Что предотвратили на будущее:

- добавили SLO на projection lag;

- добавили DLQ и replay command для projection;

- запретили строить UI-heavy endpoints напрямую из write aggregate без review;

- ввели правило: бизнес-инварианты только на write side;

- добавили contract tests для read model schema;

- добавили нагрузочный тест отдельно на command path и query path.

---

## Что упускают на Middle, но обязаны знать на Senior

### 1. CQRS — не равно Event Sourcing

Middle часто говорит: «CQRS — это когда есть events и Event Store». Senior отвечает: CQRS — разделение command и query models. Event Sourcing — отдельный паттерн хранения состояния через event log. Их можно комбинировать, но не обязательно.

### 2. Read model может быть stale, и это часть контракта

Если projection async, API и UI должны знать, что read model eventual consistent. Нужны статусы, версии, polling, projection lag metrics, UX для pending state и retry/replay на стороне projection.

### 3. Инварианты нельзя проверять по read model

Read model удобна для чтения, но не является источником истины. Проверка лимитов, доступности, баланса, uniqueness и state transitions должна жить на write side и по возможности закрепляться DB constraints/locks/versioning.

### 4. Projection handler должен быть идемпотентным

Kafka, Outbox, consumer retries, rebalance и ручной replay могут дать повторную доставку. Projection должна выдерживать duplicate event, out-of-order event и частично применённый update.

### 5. CQRS увеличивает число схем и migrations

Теперь есть write schema, read schema, event schema, projection code, replay tooling. Schema evolution становится отдельной инженерной задачей, особенно если есть Kafka topics и старые события.

### 6. CQRS может ухудшить систему

Если проблема была в плохом SQL, отсутствующих индексах или N+1, CQRS может просто добавить complexity поверх плохой модели. Senior сначала доказывает read/write asymmetry через метрики.

### 7. Команда не обязана возвращать read model

Хороший command endpoint обычно возвращает `id`, `accepted/created/status`, `version`, location/header. Полную view лучше получать через query API, иначе ты снова связываешь write path с read model.

---

## Типичные ошибки и антипаттерны

### 1. Назвать CRUD-сервисы CQRS

Плохо:

```java

package demo.cqrs.bad;



import org.springframework.stereotype.Service;



@Service

public class UserCommandService {

    public UserDto updateUser(UserDto dto) {

        return dto;

    }

}



record UserDto(String id, String name) {}

```

Почему плохо: команда принимает и возвращает тот же DTO, который используется для UI. Бизнес-намерения нет, инварианты не выражены, read/write модели не разделены. Это переименование CRUD, а не CQRS.

Лучше:

```java

package demo.cqrs.good;



public record ChangeCustomerEmailCommand(String customerId, String newEmail, String idempotencyKey) {

    public ChangeCustomerEmailCommand {

        if (customerId == null || customerId.isBlank()) throw new IllegalArgumentException("customerId is required");

        if (newEmail == null || !newEmail.contains("@")) throw new IllegalArgumentException("valid email is required");

        if (idempotencyKey == null || idempotencyKey.isBlank()) throw new IllegalArgumentException("idempotencyKey is required");

    }

}

```

### 2. Проверять бизнес-правила на read side

Плохо:

```java

package demo.cqrs.bad;



import org.springframework.stereotype.Service;



@Service

public class BookingCommandService {

    private final AvailabilityReadModel availability;



    public BookingCommandService(AvailabilityReadModel availability) {

        this.availability = availability;

    }



    public void book(String roomId, String day) {

        if (!availability.isFree(roomId, day)) {

            throw new IllegalStateException("room is busy");

        }

        // insert booking

    }

}



interface AvailabilityReadModel {

    boolean isFree(String roomId, String day);

}

```

Почему плохо: availability projection может отставать. Два запроса могут одновременно увидеть свободный слот и оба записаться.

Лучше: проверять на write side через transaction + constraint/lock.

```java

package demo.cqrs.good;



import org.springframework.jdbc.core.simple.JdbcClient;

import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class BookingCommandService {

    private final JdbcClient jdbc;



    public BookingCommandService(JdbcClient jdbc) {

        this.jdbc = jdbc;

    }



    @Transactional

    public void book(String roomId, String day) {

        jdbc.sql("""

                insert into bookings(room_id, booking_day)

                values (:roomId, :day)

                """)

                .param("roomId", roomId)

                .param("day", day)

                .update();

    }

}

```

DB constraint:

```sql

alter table bookings

add constraint uq_room_day unique (room_id, booking_day);

```

### 3. Не делать projection идемпотентной

Плохо:

```java

package demo.cqrs.bad;



import org.springframework.jdbc.core.simple.JdbcClient;



public class BadProjectionHandler {

    private final JdbcClient jdbc;



    public BadProjectionHandler(JdbcClient jdbc) {

        this.jdbc = jdbc;

    }



    public void on(OrderPlaced event) {

        jdbc.sql("update customer_stats set orders_count = orders_count + 1 where customer_id = :id")

                .param("id", event.customerId())

                .update();

    }

}



record OrderPlaced(String eventId, String customerId) {}

```

Почему плохо: при duplicate delivery счётчик увеличится два раза.

Лучше: хранить применённые event ids или использовать deterministic upsert.

```java

package demo.cqrs.good;



import org.springframework.jdbc.core.simple.JdbcClient;

import org.springframework.transaction.annotation.Transactional;



public class IdempotentProjectionHandler {

    private final JdbcClient jdbc;



    public IdempotentProjectionHandler(JdbcClient jdbc) {

        this.jdbc = jdbc;

    }



    @Transactional

    public void on(OrderPlaced event) {

        int inserted = jdbc.sql("""

                insert into projection_events(event_id)

                values (:eventId)

                on conflict do nothing

                """)

                .param("eventId", event.eventId())

                .update();



        if (inserted == 0) return;



        jdbc.sql("""

                update customer_stats

                set orders_count = orders_count + 1

                where customer_id = :customerId

                """)

                .param("customerId", event.customerId())

                .update();

    }

}



record OrderPlaced(String eventId, String customerId) {}

```

### 4. Синхронно строить read model внутри command path

Плохо:

```java

package demo.cqrs.bad;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

class CheckoutService {

    @Transactional

    public CheckoutResult checkout(CheckoutCommand command) {

        // write order

        // write payment

        // call search index

        // call recommendation service

        // build dashboard read model

        return new CheckoutResult("OK");

    }

}



record CheckoutCommand(String customerId) {}

record CheckoutResult(String status) {}

```

Почему плохо: write path начинает зависеть от search/recommendation/dashboard. Любая read-side проблема ломает command-side SLA.

Лучше: command transaction сохраняет source of truth + outbox, projection обновляется отдельно.

### 5. CQRS без наблюдаемости projection lag

Плохо: есть Kafka consumer, который строит read model, но нет метрик lag, last applied event, DLQ rate, replay duration, projection version. В итоге пользователи видят старые данные, а команда не знает, где отставание.

Минимальный набор метрик:

| Метрика                         | Что показывает                             | Alert                      |
| ------------------------------- | ------------------------------------------ | -------------------------- |
| `projection_lag_seconds`        | Возраст последнего необработанного события | p95 выше UX-допуска        |
| `projection_dlq_total`          | Сколько событий ушло в DLQ                 | Любой рост                 |
| `projection_replay_duration`    | Время пересборки read model                | Рост после schema change   |
| `projection_last_event_version` | Последняя применённая версия aggregate     | Отставание от write side   |
| `query_read_model_staleness`    | Возраст данных в read response             | Нарушение product contract |

---

## Практика руками

1. **Раздели CRUD service на command/query.**

   Возьми простой `OrderService`, раздели на `PlaceOrderHandler`, `CancelOrderHandler`, `OrderQueryService`. Проверяемый результат: command side не возвращает UI DTO, query side не вызывает `save()`.

2. **Сделай read model в PostgreSQL.**

   Создай `orders`, `order_items`, `customers` и отдельную таблицу `order_details_read_model`. Обновляй read model после события. Проверяемый результат: `GET order details` читает одну таблицу без join-ов.

3. **Добавь Outbox между command и projection.**

   В одной транзакции сохраняй заказ и запись в `outbox`. Отдельный worker переносит событие в projection. Проверяемый результат: при падении worker событие не теряется.

4. **Докажи duplicate-safe projection.**

   Прогони один и тот же event дважды. Проверяемый результат: read model не меняется второй раз или остаётся в корректном состоянии.

5. **Измерь projection lag.**

   Добавь timestamp события и timestamp применения projection. Выведи p50/p95/p99 lag. Проверяемый результат: есть метрика, по которой можно ставить alert.

6. **Сделай replay read model.**

   Очисти read model и пересобери её из событий/outbox/event_log. Проверяемый результат: read model после replay совпадает с ожидаемым snapshot.

7. **Проверь read-your-writes UX.**

   После `POST /orders` сразу вызови `GET /orders/{id}`. Сделай вариант, где GET может вернуть `202 Projection not ready` или `status=PENDING`. Проверяемый результат: контракт явно учитывает eventual consistency.

---

## Interview questions

1. Что такое CQRS и чем он отличается от обычного CRUD?

2. Чем CQS отличается от CQRS?

3. CQRS обязательно требует Event Sourcing? Почему нет?

4. Что такое command model и read model?

5. Где должны проверяться бизнес-инварианты в CQRS?

6. Что возвращать из command endpoint: полную read model или id/status?

7. Какие проблемы появляются из-за eventual consistency?

8. Как обеспечить read-your-writes в CQRS?

9. Почему projection handler должен быть идемпотентным?

10. Как CQRS связан с Outbox Pattern?

11. Как CQRS связан с Saga Pattern?

12. Какие storage можно использовать для read model?

13. Когда read model лучше держать в той же PostgreSQL, а когда выносить в Elasticsearch/Redis/Mongo?

14. Как обрабатывать duplicate events в projection?

15. Как обрабатывать out-of-order events?

16. Как делать schema evolution для событий?

17. Как пересобрать read model с нуля?

18. Как тестировать command side отдельно от query side?

19. Какие метрики нужны для CQRS в production?

20. Когда CQRS ухудшает систему?

---

## Дополнительные вопросы по теме

1. Что является source of truth при CQRS без Event Sourcing?

2. Что является source of truth при CQRS с Event Sourcing?

3. Почему команда — это intent, а событие — fact?

4. Может ли command handler публиковать событие до commit?

5. Почему direct publish в Kafka внутри DB transaction опасен?

6. Как Outbox решает проблему dual write?

7. Почему read side не должен напрямую читать private tables другого bounded context?

8. Как CQRS помогает убрать distributed joins?

9. Как проектировать read model для пагинации?

10. Почему cursor pagination часто лучше offset pagination на read side?

11. Как обрабатывать удаление данных в read model?

12. Как GDPR/right-to-be-forgotten влияет на Event Sourcing и CQRS?

13. Как проектировать event payload: full snapshot или delta?

14. Когда projection лучше делать batch job, а не event-driven consumer?

15. Как учитывать multi-tenant isolation в read models?

16. Как версионировать projection schema?

17. Как проверять, что projection не потеряла события?

18. Что делать, если projection handler падает на poison event?

19. Чем DLQ отличается от retry topic?

20. Как replay влияет на внешние side effects?

21. Почему projection replay не должен отправлять email/push/HTTP calls?

22. Как отделить projection events от integration events?

23. Может ли один event обновлять несколько read models?

24. Как выбрать granularity доменных событий?

25. Почему слишком мелкие события усложняют projections?

26. Почему слишком крупные события усложняют evolution?

27. Как CQRS влияет на transaction boundaries?

28. Как CQRS влияет на authorization?

29. Где проверять access control для query side?

30. Где проверять access control для command side?

31. Как избежать утечки PII в read models?

32. Как очищать устаревшие read models?

33. Как синхронизировать cache invalidation с projections?

34. Что лучше для read model: Redis или PostgreSQL table?

35. Когда Elasticsearch как read model оправдан?

36. Как делать blue-green deployment projection code?

37. Как делать zero-downtime migration read model?

38. Как проверить backward compatibility events?

39. Как CQRS связан с materialized views?

40. Чем database view отличается от CQRS read model?

41. Как CQRS влияет на OpenAPI contract?

42. Как объяснить eventual consistency продукту?

43. Как выбрать SLA projection lag?

44. Как тестировать race conditions на command side?

45. Как обрабатывать command retries?

46. Как связать idempotency key команды и event id?

47. Что будет, если command succeeded, а response клиенту потерялся?

48. Как CQRS работает в modular monolith?

49. Как CQRS работает в microservices?

50. Как понять, что CQRS пора удалить или упростить?

---

## Шпаргалка на 30 секунд

- CQRS = разные модели для записи и чтения; не обязательно Event Sourcing.

- Command side проверяет инварианты и пишет source of truth.

- Query side читает read model, может быть денормализованной и stale.

- Если projection async — нужен контракт eventual consistency, lag metrics, DLQ, replay.

- Projection должна быть идемпотентной: duplicate/retry/rebalance/replay неизбежны.

- Не бери CQRS для простого CRUD: цена — больше кода, схем, деплоя, мониторинга и UX-сложности.

---

## Что почитать дальше

1. [Martin Fowler — CQRS](https://martinfowler.com/bliki/CQRS.html) — короткий первоисточник по сути CQRS и предупреждение, что для большинства систем паттерн добавляет рискованную сложность.

2. [Martin Fowler — Command Query Separation](https://martinfowler.com/bliki/CommandQuerySeparation.html) — база для понимания разницы между command и query на уровне методов.

3. [Microsoft Azure Architecture Center — CQRS pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs) — практичный cloud/system design взгляд: отдельные модели, scalability, security, complexity.

4. [Microservices.io — CQRS](https://microservices.io/patterns/data/cqrs.html) — CQRS в контексте microservices и distributed data patterns.

5. [Axon Framework Reference Guide](https://docs.axoniq.io/axon-framework-reference/) — если нужно посмотреть Java ecosystem вокруг commands/events/queries и CQRS+Event Sourcing.

6. [Spring Modulith — Application Events](https://docs.spring.io/spring-modulith/reference/events.html) — полезно для CQRS-lite в modular monolith и понимания границ Spring events/outbox-like подходов.

7. [Хабр — Введение в CQRS + Event Sourcing: основы](https://habr.com/ru/articles/146429/) — русскоязычное введение, полезно для терминов, но не воспринимать как единственный production-рецепт.

8. [Хабр — Event sourcing + CQRS с помощью Spring](https://habr.com/ru/articles/689468/) — русскоязычный пример связки Spring/CQRS/Event Sourcing; читать критически, сверяя с production trade-offs.

9. [YouTube — Mark Richards: CQRS and Microservices](https://www.youtube.com/watch?v=pUGvXUBfvEE) — хороший формат для собесного объяснения trade-offs и места CQRS в architecture patterns.

10. [YouTube — CQRS and Event Sourcing with Spring Boot and Axon](https://www.youtube.com/watch?v=SL2VSYecDvQ) — практический Java/Spring/Axon разбор, полезен после понимания базовой модели.

---

## Недостающие смежные темы

- [[10_Architecture/Event Sourcing|Event Sourcing]] — отдельная тема, потому что CQRS часто путают с event store и replay of aggregate state.

- Projection Design — нужна отдельная заметка про идемпотентность, ordering, replay, DLQ, schema evolution и lag.

- Materialized Views — рядом с CQRS-lite на PostgreSQL, особенно для read-heavy API.

- Read Your Writes — UX/API-контракт при eventual consistency заслуживает отдельного разбора.

- Event Schema Evolution — без версионирования событий CQRS/ES ломается через несколько релизов.

- [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]] — обязательная соседняя тема для безопасной публикации событий после write transaction.

- [[08_Integration_Kafka_Redis/Saga Pattern|Saga Pattern]] — рядом, когда команды запускают долгие бизнес-процессы между сервисами.

- [[08_Integration_Kafka_Redis/Kafka Idempotency|Kafka Idempotency]] — projection handlers и consumers должны выдерживать повторную доставку.

- Database Transactions — write side всё равно держится на изоляции, constraints, locks и optimistic concurrency.

- [[09_System_Design/API Design|API Design]] — command API и query API имеют разные contracts, status codes и semantics.
