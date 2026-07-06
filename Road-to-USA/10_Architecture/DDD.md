---
type: skill
area: Architecture
level: senior
status: weak
current_score: 2
target_score: 4
priority: P0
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

  - "[[10_Architecture/CQRS|CQRS]]"

  - "[[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]]"

  - "[[08_Integration_Kafka_Redis/Saga Pattern|Saga Pattern]]"

  - "[[06_Spring_Enterprise/Spring Transactions|Spring Transactions]]"

  - "[[09_System_Design/API Design|API Design]]"

  - "[[07_Databases/Database Master Map|Database Master Map]]"

---

# DDD

## TL;DR

DDD (Domain-Driven Design) — это способ проектировать систему вокруг бизнес-домена, а не вокруг таблиц, CRUD-контроллеров и технических слоёв. Его цель — сделать сложные бизнес-правила явными: через язык домена, границы контекстов, aggregates, value objects, domain events и application use cases.

На Senior-уровне DDD — не «папки domain/application/infrastructure». Это умение находить бизнес-инварианты, резать систему по [[10_Architecture/Bounded Context|Bounded Context]], выбирать границы транзакций и не превращать микросервисы в distributed CRUD.

Версия в этой заметке: Java 21+, Spring Boot 3.x/4.x, PostgreSQL/Kafka, modular monolith или microservices. DDD-концепты стабильны; в 2026 году важнее связка с event-driven architecture, AI-assisted modeling, platform engineering и модульными монолитами.

---

## Mental model

Представь аэропорт.

Для пассажира «рейс» — это билет, посадка, багаж и gate. Для диспетчера «рейс» — это слот, полоса, crew, топливо и погодные ограничения. Для бухгалтерии «рейс» — это revenue, taxes, refunds и settlement. Слово одно, смысл разный.

DDD говорит: не пытайся сделать один универсальный класс `Flight`, который понимают все. Раздели аэропорт на зоны, где слова имеют точный смысл. Это bounded contexts: `Booking`, `Flight Operations`, `Baggage`, `Billing`. Внутри каждой зоны есть свой ubiquitous language и свои модели.

> [!warning] Где метафора ломается как реальная система

> - Пассажирский `Flight` и операционный `Flight` могут иметь один id, но разные поля и разные правила.

> - Между зонами нужны контракты: events, APIs, anti-corruption layer, translation mapping.

> - Если одна зона напрямую лезет в базу другой зоны, аэропорт становится хаосом: меняется терминология, ломаются инварианты, команды спорят о чужой модели.

> - Не каждую зону надо делать отдельным микросервисом. Иногда правильнее один deployment и несколько строгих модулей.

---

## Как это работает внутри

DDD состоит из двух уровней: strategic design и tactical design.

Strategic design отвечает на вопрос: где границы системы, как разделить домен, как команды и модели связаны друг с другом. Tactical design отвечает на вопрос: как внутри конкретного bounded context выразить бизнес-правила в коде.

```mermaid
mindmap
  root((DDD))
    Core idea
      Model complex business domain
      Align code with business language
      Protect invariants
      Make boundaries explicit
      Reduce accidental complexity

    Strategic DDD
      Domain
      Subdomain
        Core Domain
        Supporting Domain
        Generic Domain
      Bounded Context
        Language boundary
        Model boundary
        Data ownership
      Ubiquitous Language
      Context Map
      Context relationships
        Partnership
        Shared Kernel
        Customer Supplier
        Conformist
        Anti-Corruption Layer
        Open Host Service
        Published Language
        Separate Ways

    Tactical DDD
      Entity
      Value Object
      Aggregate
      Aggregate Root
      Domain Service
      Repository
      Domain Event
      Specification
      Factory

    Architecture
      Application Service
      Domain Layer
      Infrastructure Layer
      Ports and Adapters
      CQRS
      Outbox
      Saga
      Persistence Mapping

    Java Spring
      Package by bounded context
      Domain model without Spring dependency
      Application service with transaction
      Repository per aggregate
      JPA mapping carefully
      ArchUnit
      Spring Modulith
      Testcontainers

    Production concerns
      Invariants
      Transaction boundaries
      Consistency boundaries
      Concurrency control
      Idempotency
      Eventual consistency
      Observability
      Team ownership

    Anti-patterns
      Anemic domain model
      God aggregate
      Shared entity
      Shared database
      Leaky DTO
      Distributed monolith
      DDD for CRUD-only app
```

> [!tip] Ключевая мысль

> DDD начинается не с классов. Сначала выясняешь язык бизнеса и границы, потом ищешь инварианты, потом выбираешь aggregates, потом уже пишешь Java.

### Strategic design

| Концепт             | Что означает                                     | Senior-нюанс                                                     |
| ------------------- | ------------------------------------------------ | ---------------------------------------------------------------- |
| Domain              | Область бизнеса, которую решает система          | Не равен всей компании; например payments, logistics, risk       |
| Subdomain           | Часть domain с отдельной бизнес-целью            | Core/supporting/generic влияют на инвестиции команды             |
| Core Domain         | Самая важная конкурентная часть                  | Здесь оправдана сложная модель и лучшие инженеры                 |
| Supporting Domain   | Нужно бизнесу, но не уникально                   | Можно проще: CRUD, buy/build, shared platform                    |
| Generic Domain      | Типовая вещь рынка                               | Лучше купить/использовать готовое: auth, billing provider, email |
| Bounded Context     | Граница, где модель и язык имеют точный смысл    | Не обязательно микросервис; это semantic boundary                |
| Ubiquitous Language | Единый язык команды и экспертов внутри контекста | Должен отражаться в коде, тестах, API, событиях                  |
| Context Map         | Карта отношений между contexts                   | Показывает coupling, ownership и integration style               |

### Tactical design

| Концепт        | Когда использовать                              | Что важно на Senior                                    |
| -------------- | ----------------------------------------------- | ------------------------------------------------------ |
| Entity         | Есть identity и lifecycle                       | `id` важнее полного equality по полям                  |
| Value Object   | Нет identity, важны значения                    | Immutable, валидирует инварианты в constructor/factory |
| Aggregate      | Группа объектов с общей consistency boundary    | Одна транзакция обычно меняет один aggregate           |
| Aggregate Root | Единственная точка входа в aggregate            | Внешний код не должен менять inner entities напрямую   |
| Domain Service | Операция домена, которая не ложится в entity/VO | Не превращать в procedural God Service                 |
| Repository     | Коллекция aggregate roots                       | Не DAO для любой таблицы                               |
| Domain Event   | Факт, который уже произошёл в домене            | Past tense, immutable, не команда                      |
| Specification  | Переиспользуемое бизнес-правило                 | Не путать с JPA Criteria ради SQL                      |

### Поток от бизнеса к коду

```mermaid

flowchart TD

  A[Domain experts conversation] --> B[Ubiquitous Language]

  B --> C[Event Storming]

  C --> D[Commands and Events]

  D --> E[Bounded Contexts]

  E --> F[Aggregates and Invariants]

  F --> G[Application Use Cases]

  G --> H[Ports and Adapters]

  H --> I[Java Code and Tests]

```

DDD-проектирование обычно идёт так:

1. Сначала собираются реальные бизнес-сценарии: не «нужно CRUD API», а «клиент бронирует номер», «отель подтверждает бронь», «платёж авторизуется», «бронь истекает через 15 минут».

2. Из сценариев выделяются команды (`ReserveRoom`, `ConfirmPayment`, `CancelBooking`) и события (`RoomReserved`, `PaymentAuthorized`, `BookingExpired`).

3. Команда ищет слова с разным смыслом. Например, `Customer` в billing и support — разные модели.

4. Находятся bounded contexts: `Booking`, `Payment`, `Inventory`, `Notification`.

5. Для каждого контекста фиксируется ubiquitous language: термины, правила, статусы, допустимые переходы.

6. Внутри контекста ищутся aggregates — объекты, которые защищают инварианты.

7. Каждый aggregate получает transaction boundary. Если правило требует атомарности между двумя aggregates, это сигнал пересмотреть границы или использовать eventual consistency.

8. Application services становятся use case orchestration layer: открыть транзакцию, загрузить aggregate, вызвать доменный метод, сохранить, записать outbox event.

9. Infrastructure реализует persistence, messaging, REST/gRPC, security, observability.

10. Тесты проверяют бизнес-правила на уровне domain model и integration guarantees на уровне application layer.

### Слои в Java backend

```mermaid

flowchart TB

  API[REST gRPC Messaging Adapter] --> APP[Application Service Use Case]

  APP --> DOM[Domain Model]

  APP --> PORT[Ports]

  PORT --> INFRA[Infrastructure Adapters]

  INFRA --> DB[(Database)]

  INFRA --> BUS[(Kafka RabbitMQ)]

  DOM --> EVT[Domain Events]

  APP --> OUT[Outbox]

```

Типичная структура модуля:

```text

orders

  domain

    Order.java

    OrderId.java

    Money.java

    OrderStatus.java

    OrderPlaced.java

    OrderRepository.java

  application

    PlaceOrderCommand.java

    PlaceOrderUseCase.java

  infrastructure

    JpaOrderRepository.java

    OrderJpaEntity.java

    OrderMapper.java

    OutboxEventPublisher.java

  api

    OrderController.java

    PlaceOrderRequest.java

```

> [!note] Не путай DDD с Clean Architecture

> [[10_Architecture/Clean Architecture|Clean Architecture]] говорит про направление зависимостей. DDD говорит про модель бизнеса, язык, bounded contexts и инварианты. Они хорошо сочетаются, но не заменяют друг друга.

### Entity vs Value Object

Entity имеет identity. Если у заказа поменялся статус, это всё тот же заказ. Value Object определяется значением. Если `Money(100, "EUR")` и другой `Money(100, "EUR")` равны по значению, это один и тот же смысл.

```java

package demo.ddd;



import java.math.BigDecimal;

import java.util.Currency;

import java.util.Objects;



public record Money(BigDecimal amount, Currency currency) {

    public Money {

        Objects.requireNonNull(amount, "amount");

        Objects.requireNonNull(currency, "currency");

        if (amount.scale() > currency.getDefaultFractionDigits()) {

            throw new IllegalArgumentException("too many fraction digits");

        }

        if (amount.signum() < 0) {

            throw new IllegalArgumentException("money cannot be negative");

        }

    }



    public Money add(Money other) {

        if (!currency.equals(other.currency)) {

            throw new IllegalArgumentException("currency mismatch");

        }

        return new Money(amount.add(other.amount), currency);

    }

}

```

Это value object: immutable, валидирует себя, не требует базы, не содержит Spring-аннотаций.

### Aggregate

Aggregate — это не «объект с вложенными списками». Это consistency boundary. Он отвечает за правила, которые должны быть истинны сразу после transaction commit.

```java

package demo.ddd;



import java.util.ArrayList;

import java.util.List;

import java.util.UUID;



public final class Order {

    private final OrderId id;

    private final List<OrderLine> lines = new ArrayList<>();

    private OrderStatus status = OrderStatus.DRAFT;

    private final List<DomainEvent> events = new ArrayList<>();



    private Order(OrderId id) {

        this.id = id;

    }



    public static Order create() {

        return new Order(new OrderId(UUID.randomUUID()));

    }



    public void addLine(String sku, int quantity, Money price) {

        ensureDraft();

        if (quantity <= 0) throw new IllegalArgumentException("quantity must be positive");

        lines.add(new OrderLine(sku, quantity, price));

    }



    public void place() {

        ensureDraft();

        if (lines.isEmpty()) throw new IllegalStateException("empty order cannot be placed");

        status = OrderStatus.PLACED;

        events.add(new OrderPlaced(id));

    }



    public List<DomainEvent> pullEvents() {

        List<DomainEvent> copy = List.copyOf(events);

        events.clear();

        return copy;

    }



    private void ensureDraft() {

        if (status != OrderStatus.DRAFT) {

            throw new IllegalStateException("order is not draft");

        }

    }



    public OrderId id() {

        return id;

    }

}



record OrderId(UUID value) {}

record OrderLine(String sku, int quantity, Money price) {}

enum OrderStatus { DRAFT, PLACED, CANCELLED }

interface DomainEvent {}

record OrderPlaced(OrderId orderId) implements DomainEvent {}

```

Ключевой момент: внешний код не меняет `lines` и `status` напрямую. Он вызывает доменные методы, которые защищают правила.

### Application service

Application service не должен содержать бизнес-правила. Он координирует use case: транзакция, загрузка aggregate, вызов домена, сохранение, outbox.

```java

package demo.ddd;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class PlaceOrderUseCase {

    private final OrderRepository orders;

    private final OutboxRepository outbox;



    public PlaceOrderUseCase(OrderRepository orders, OutboxRepository outbox) {

        this.orders = orders;

        this.outbox = outbox;

    }



    @Transactional

    public OrderId handle(PlaceOrderCommand command) {

        Order order = Order.create();

        for (PlaceOrderCommand.Line line : command.lines()) {

            order.addLine(line.sku(), line.quantity(), line.price());

        }

        order.place();

        orders.save(order);

        order.pullEvents().forEach(outbox::save);

        return order.id();

    }

}



interface OrderRepository {

    void save(Order order);

}



interface OutboxRepository {

    void save(DomainEvent event);

}



record PlaceOrderCommand(java.util.List<Line> lines) {

    record Line(String sku, int quantity, Money price) {}

}

```

> [!warning] Senior-граница

> `@Transactional` обычно ставится на application service, не на entity и не на controller. Domain model не должна знать про Spring, JPA, Kafka, HTTP и transaction manager.

### Domain events vs integration events

| Тип события       | Где живёт                    | Для чего                             | Senior-нюанс                                            |
| ----------------- | ---------------------------- | ------------------------------------ | ------------------------------------------------------- |
| Domain Event      | Внутри bounded context       | Сообщить, что в домене случился факт | Может быть обработан синхронно внутри той же транзакции |
| Integration Event | На границе контекста/сервиса | Сообщить другим системам             | Должен быть стабильным контрактом и версионироваться    |
| Outbox Record     | В базе приложения            | Надёжно вынести event после commit   | Мост между DB transaction и broker                      |
| Kafka Message     | В брокере                    | Доставка другим consumers            | Требует idempotency на стороне consumer                 |

Не каждое domain event надо публиковать наружу. Внешний контракт часто должен быть отдельным integration event, чтобы не раскрывать внутреннюю модель.

### Bounded Context и микросервисы

| Решение                                 | Когда подходит                                       | Риск                                             |
| --------------------------------------- | ---------------------------------------------------- | ------------------------------------------------ |
| Один bounded context в modular monolith | Команда одна, нагрузка умеренная, домен ещё меняется | Нужны строгие module boundaries                  |
| Один bounded context как service        | Контекст зрелый, отдельная команда, свой lifecycle   | Distributed systems overhead                     |
| Несколько contexts в одном service      | Малый проект или shared deployment выгоднее          | Возможен semantic coupling                       |
| Один context размазан по сервисам       | Почти никогда                                        | Инварианты уходят в distributed transaction/saga |

Правило для собеседования: микросервис не должен быть меньше aggregate и не должен быть больше bounded context. Это не закон физики, но хорошая эвристика для обсуждения границ.

---

## Senior answer (30-60 секунд на собесе)

DDD — это подход к проектированию сложного backend-а вокруг бизнес-домена: ubiquitous language, bounded contexts, aggregates, value objects, domain services, repositories и domain events.

В production он нужен, когда бизнес-логика сложнее CRUD: есть инварианты, жизненные циклы, статусы, конкуренция, разные смыслы одних терминов и несколько команд. Внутри мы сначала разделяем domain на bounded contexts, фиксируем язык и context map, затем внутри каждого context моделируем aggregates как transaction/consistency boundaries.

Ломается DDD, когда его превращают в папки `domain/application/infrastructure` без реальной модели, делают anemic domain model, проектируют aggregates по таблицам, создают giant aggregate или публикуют внутренние domain events как внешний API. Trade-off: DDD повышает понятность сложного домена, но требует экспертов, дисциплины, хороших тестов и стоит дороже простого CRUD. Не использовал бы DDD для маленьких admin CRUD, простых каталогов, прототипов без сложных правил и generic domains, где выгоднее купить готовое решение.

---

## Production case

Симптом: в booking-системе иногда появлялись две активные брони на один и тот же номер и пересекающиеся даты. Это происходило редко, только под нагрузкой во время промо-акций. В логах оба запроса проходили проверки доступности и оба успешно коммитились.

Исходная модель была CRUD-анемичной:

```java

package demo.ddd.bad;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

class BookingService {

    private final BookingRepository bookings;



    BookingService(BookingRepository bookings) {

        this.bookings = bookings;

    }



    @Transactional

    void createBooking(CreateBookingRequest request) {

        if (bookings.existsActiveOverlap(request.roomId(), request.from(), request.to())) {

            throw new IllegalStateException("room is not available");

        }

        bookings.insert(request.roomId(), request.from(), request.to(), "ACTIVE");

    }

}

```

Гипотезы были такие: баг в SQL overlap condition, неправильный isolation level, read replica lag, race condition, отсутствие уникального ограничения, retry после timeout создает дубль.

Проверяли:

- воспроизвели race через параллельный integration test с Testcontainers PostgreSQL;

- включили SQL logs и timestamps;

- посмотрели isolation level и locks;

- проверили, что `existsActiveOverlap` читает snapshot, а затем оба transaction делают insert;

- построили список бизнес-инвариантов с domain expert: «в одном room inventory slot может быть максимум одна active booking».

Root cause: команда моделировала бронирование как CRUD-запись, а не как доменный инвариант. Aggregate был выбран неправильно: `Booking` сам по себе не мог защитить правило «номер недоступен в интервале». Инвариант жил между несколькими rows.

Фикс состоял из трёх частей.

Сначала поменяли модель: появился aggregate `RoomInventory`, который отвечает за доступность номера в календаре.

```java

package demo.ddd.booking;



import java.time.LocalDate;

import java.util.ArrayList;

import java.util.List;

import java.util.UUID;



public final class RoomInventory {

    private final UUID roomId;

    private final List<ReservedPeriod> reserved = new ArrayList<>();



    public RoomInventory(UUID roomId, List<ReservedPeriod> reserved) {

        this.roomId = roomId;

        this.reserved.addAll(reserved);

    }



    public BookingId reserve(LocalDate from, LocalDate to) {

        if (!from.isBefore(to)) {

            throw new IllegalArgumentException("invalid period");

        }

        boolean overlaps = reserved.stream().anyMatch(p -> p.overlaps(from, to));

        if (overlaps) {

            throw new IllegalStateException("room is not available");

        }

        BookingId bookingId = new BookingId(UUID.randomUUID());

        reserved.add(new ReservedPeriod(from, to));

        return bookingId;

    }



    public UUID roomId() {

        return roomId;

    }

}



record BookingId(UUID value) {}

record ReservedPeriod(LocalDate from, LocalDate to) {

    boolean overlaps(LocalDate otherFrom, LocalDate otherTo) {

        return from.isBefore(otherTo) && otherFrom.isBefore(to);

    }

}

```

Потом добавили database-level защиту: в PostgreSQL сделали exclusion constraint по `room_id` и date range, потому что доменная модель без DB constraint не выдержит гонку между JVM instances.

```sql

CREATE EXTENSION IF NOT EXISTS btree_gist;



ALTER TABLE room_reservation

ADD CONSTRAINT no_overlapping_active_reservations

EXCLUDE USING gist (

  room_id WITH =,

  daterange(date_from, date_to, '[)') WITH &&

)

WHERE (status = 'ACTIVE');

```

Затем application service стал работать с aggregate и переводить violation constraint в доменную ошибку.

```java

package demo.ddd.booking;



import java.time.LocalDate;

import java.util.UUID;

import org.springframework.dao.DataIntegrityViolationException;

import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

class ReserveRoomUseCase {

    private final RoomInventoryRepository inventories;



    ReserveRoomUseCase(RoomInventoryRepository inventories) {

        this.inventories = inventories;

    }



    @Transactional

    BookingId handle(UUID roomId, LocalDate from, LocalDate to) {

        RoomInventory inventory = inventories.getForUpdate(roomId);

        BookingId bookingId = inventory.reserve(from, to);

        try {

            inventories.save(inventory);

            return bookingId;

        } catch (DataIntegrityViolationException e) {

            throw new RoomNotAvailableException(roomId, from, to, e);

        }

    }

}



interface RoomInventoryRepository {

    RoomInventory getForUpdate(UUID roomId);

    void save(RoomInventory inventory);

}



class RoomNotAvailableException extends RuntimeException {

    RoomNotAvailableException(UUID roomId, LocalDate from, LocalDate to, Throwable cause) {

        super("room is not available: " + roomId + " " + from + ".." + to, cause);

    }

}

```

Как предотвратили повтор:

- добавили concurrency integration tests на 50 параллельных попыток бронирования одного слота;

- задокументировали invariant в ADR и в тестах;

- ввели правило: каждый use case должен явно указывать aggregate и transaction boundary;

- запретили прямые writes в таблицы reservation вне repository;

- добавили метрику conflict rate и alert на всплеск constraint violations;

- для integration events применили [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]], чтобы `BookingReserved` не публиковался без commit.

---

## Что упускают на Middle, но обязаны знать на Senior

1. Bounded context — это semantic boundary, а не папка и не обязательно микросервис. Senior объясняет, где язык меняет смысл, кто владеет моделью и как contexts интегрируются.

2. Aggregate — это consistency boundary, а не object graph. Его размер определяется инвариантами и конкуренцией, а не отношениями в базе.

3. Domain event и integration event — разные вещи. Внутреннее событие может меняться вместе с моделью, внешний event — контракт для других систем.

4. DDD не отменяет database constraints. Если инвариант критичен под concurrency, он должен быть защищён и в домене, и на уровне БД/lock/unique/exclusion constraint.

5. Application service не должен быть God Service. Он оркестрирует use case, но бизнес-решение должно жить в aggregate/value object/domain service.

6. Repository — это коллекция aggregate roots, а не generic DAO. `UserRepository.findByEmailAndStatusAndRoleAnd...` быстро превращает домен в SQL-first модель.

7. DDD стратегически связан с team topology. Если две команды меняют один bounded context, это организационный smell.

8. Микросервис без bounded context — distributed monolith. Он может иметь отдельный deployment, но общую модель, общую базу и общий release pain.

9. Event Storming полезен не как красивая доска, а как способ найти commands/events/policies/hotspots и спорные термины.

10. DDD надо применять выборочно. Core domain — глубоко моделировать. Generic domain — купить, упростить или закрыть обычным CRUD.

---

## Типичные ошибки и антипаттерны

### 1. Anemic Domain Model

Плохо:

```java

package demo.ddd.bad;



public class Account {

    public String id;

    public long balanceCents;

    public String status;

}

```

```java

package demo.ddd.bad;



class AccountService {

    void withdraw(Account account, long amountCents) {

        if (!"ACTIVE".equals(account.status)) throw new IllegalStateException();

        if (account.balanceCents < amountCents) throw new IllegalStateException();

        account.balanceCents -= amountCents;

    }

}

```

Почему плохо: данные и поведение разделены. Любой код может поменять `balanceCents` напрямую и обойти правила.

Лучше:

```java

package demo.ddd.good;



public final class Account {

    private final AccountId id;

    private long balanceCents;

    private AccountStatus status;



    public Account(AccountId id, long balanceCents, AccountStatus status) {

        if (balanceCents < 0) throw new IllegalArgumentException("negative balance");

        this.id = id;

        this.balanceCents = balanceCents;

        this.status = status;

    }



    public void withdraw(long amountCents) {

        if (status != AccountStatus.ACTIVE) throw new IllegalStateException("account is not active");

        if (amountCents <= 0) throw new IllegalArgumentException("amount must be positive");

        if (balanceCents < amountCents) throw new IllegalStateException("insufficient funds");

        balanceCents -= amountCents;

    }

}



record AccountId(String value) {}

enum AccountStatus { ACTIVE, BLOCKED }

```

### 2. JPA entity как domain model без контроля инвариантов

Плохо:

```java

package demo.ddd.bad;



import jakarta.persistence.Entity;

import jakarta.persistence.Id;



@Entity

public class OrderEntity {

    @Id

    public String id;

    public String status;

    public int totalCents;

}

```

Почему плохо: public setters/fields, proxy/lazy-loading, persistence concerns и domain concerns смешаны. Так легко получить invalid object state.

Нормальный вариант: либо аккуратная rich JPA entity с protected constructor и доменными методами, либо отдельная domain model и mapping в persistence entity.

```java

package demo.ddd.good;



import jakarta.persistence.Entity;

import jakarta.persistence.Id;



@Entity

class OrderJpaEntity {

    @Id

    private String id;

    private String status;

    private int totalCents;



    protected OrderJpaEntity() {

    }



    OrderJpaEntity(String id, String status, int totalCents) {

        this.id = id;

        this.status = status;

        this.totalCents = totalCents;

    }

}

```

### 3. Giant aggregate

Плохо:

```java

package demo.ddd.bad;



import java.util.List;



class Customer {

    private List<Order> orders;

    private List<Invoice> invoices;

    private List<Ticket> supportTickets;

    private List<Address> addresses;

    private List<PaymentMethod> paymentMethods;

}

```

Почему плохо: одна транзакция блокирует слишком много данных, Hibernate может грузить огромный graph, optimistic locking конфликтует на несвязанных изменениях. Aggregate надо строить по инвариантам, не по «у клиента всё есть».

Лучше: `CustomerProfile`, `Order`, `Invoice`, `SupportTicket`, `PaymentMethod` — отдельные aggregates, связанные identity/reference.

### 4. Domain service как мусорка для всего

Плохо:

```java

package demo.ddd.bad;



class OrderDomainService {

    void create() {}

    void validate() {}

    void save() {}

    void sendEmail() {}

    void publishKafka() {}

    void calculateDiscount() {}

}

```

Почему плохо: domain service начинает делать application orchestration, infrastructure и business rules одновременно.

Правило: domain service нужен только для доменной операции, которая не принадлежит естественно одному aggregate/value object. Persistence, HTTP, Kafka, email — не domain service.

### 5. Event как команда

Плохо:

```java

package demo.ddd.bad;



record ChargePaymentEvent(String orderId, int amountCents) {}

```

Почему плохо: `ChargePayment` — это намерение, то есть command. Event должен быть фактом в прошедшем времени.

Лучше:

```java

package demo.ddd.good;



record ChargePaymentCommand(String orderId, int amountCents) {}

record PaymentCharged(String orderId, int amountCents, String paymentId) {}

record PaymentFailed(String orderId, String reason) {}

```

### 6. Shared database между bounded contexts

Плохо: `booking-service` пишет в таблицы `payment`, `payment-service` читает таблицы `booking`, analytics напрямую меняет operational tables.

Почему плохо: contexts теряют ownership. Любое изменение схемы становится distributed release. Команды начинают зависеть от чужих private details.

Лучше: API/events/read models/replication для чтения, явные contracts, [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]], anti-corruption layer.

### 7. CRUD naming вместо ubiquitous language

Плохо:

```text

POST /orders/updateStatus

POST /bookings/save

POST /payments/process

```

Лучше:

```text

POST /orders/{id}/cancel

POST /bookings/{id}/confirm

POST /payments/{id}/capture

```

Имя use case должно отражать бизнес-намерение, а не техническую операцию.

---

## Практика руками

1. Возьми простой CRUD `OrderService` и выдели из него domain model. Проверяемый результат: бизнес-правила `place/cancel/pay` находятся в `Order`, а application service только загружает aggregate, вызывает метод и сохраняет.

2. Проведи мини Event Storming для booking/payment flow. Проверяемый результат: список commands, events, policies, external systems и hotspots в markdown-таблице.

3. Нарисуй context map для интернет-магазина. Проверяемый результат: `Catalog`, `Ordering`, `Payment`, `Inventory`, `Shipping`, `Notification` + тип связи между contexts.

4. Напиши value object `Email`, `Money`, `DateRange` с валидацией и unit tests. Проверяемый результат: invalid state невозможно создать.

5. Напиши aggregate `Booking` или `RoomInventory` и concurrency integration test на race condition. Проверяемый результат: 50 параллельных попыток не создают нарушенный инвариант.

6. Реализуй domain events + outbox table. Проверяемый результат: event сохраняется в той же transaction, что и aggregate, и не публикуется при rollback.

7. Напиши ArchUnit test: `domain` не зависит от `springframework`, `jakarta.persistence`, `kafka`, `web`. Проверяемый результат: сборка падает при нарушении dependency rule.

```java

package demo.ddd;



import com.tngtech.archunit.core.importer.ClassFileImporter;

import org.junit.jupiter.api.Test;



import static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.noClasses;



class ArchitectureTest {

    @Test

    void domainMustNotDependOnInfrastructure() {

        var classes = new ClassFileImporter().importPackages("demo");

        noClasses()

            .that().resideInAPackage("..domain..")

            .should().dependOnClassesThat().resideInAnyPackage(

                "org.springframework..",

                "jakarta.persistence..",

                "org.apache.kafka.."

            )

            .check(classes);

    }

}

```

---

## Interview questions

1. Что такое DDD и когда он реально нужен?

2. Чем domain, subdomain и bounded context отличаются друг от друга?

3. Что такое ubiquitous language и как понять, что он сломан?

4. Entity vs Value Object — в чём разница на примерах?

5. Что такое aggregate и aggregate root?

6. Почему aggregate — это consistency boundary?

7. Где должна стоять transaction boundary в DDD-приложении на Spring?

8. Чем domain service отличается от application service?

9. Repository в DDD — это DAO или что-то другое?

10. Domain event и integration event — чем отличаются?

11. Почему DDD не равно microservices?

12. Как DDD связан с [[10_Architecture/Clean Architecture|Clean Architecture]]?

13. Как DDD связан с [[10_Architecture/CQRS|CQRS]]?

14. Какие признаки anemic domain model?

15. Когда лучше не использовать DDD?

---

## 50 follow-up questions

1. Как определить, что два термина с одинаковым названием принадлежат разным bounded contexts?

2. Почему `Customer` в CRM и `Customer` в Billing обычно не один и тот же объект?

3. Как отличить core domain от supporting domain на практике?

4. Какие вопросы ты задашь domain expert на первом modeling session?

5. Что делать, если domain experts используют противоречивые термины?

6. Как фиксировать ubiquitous language, чтобы он не остался только на доске?

7. Когда context map полезнее UML class diagram?

8. Что такое upstream/downstream relationship между contexts?

9. Чем anti-corruption layer отличается от обычного mapper?

10. Когда shared kernel допустим, а когда это ловушка?

11. Почему aggregate не должен ссылаться на другой aggregate object напрямую?

12. Когда aggregate может хранить только id другого aggregate?

13. Как выбрать границу aggregate при высокой конкуренции writes?

14. Почему большой aggregate ухудшает throughput?

15. Почему маленький aggregate может сломать инвариант?

16. Как защитить invariant, если он пересекает несколько aggregates?

17. Когда использовать saga вместо одной transaction?

18. Когда использовать database constraint вместе с domain rule?

19. Как optimistic locking связан с aggregate version?

20. Что делать, если два use case постоянно конфликтуют по optimistic lock?

21. Может ли value object содержать поведение?

22. Почему value object лучше primitive obsession?

23. Как хранить value object в JPA?

24. Когда domain service оправдан?

25. Какие признаки, что domain service стал God Service?

26. Нужно ли domain model делать immutable?

27. Как совместить JPA lazy loading и rich domain model?

28. Можно ли использовать records для value objects?

29. Можно ли aggregate root сделать JPA entity?

30. Какие минусы отдельной domain model и persistence model?

31. Где валидировать input DTO, а где бизнес-инварианты?

32. Чем validation аннотации `@NotNull` отличаются от domain invariant?

33. Почему application service не должен возвращать JPA entity наружу?

34. Как publishing domain event внутри transaction может сломать систему?

35. Почему after-commit event handling важен?

36. Как [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]] решает проблему domain event publication?

37. Почему integration event должен быть стабильнее domain event?

38. Как версионировать integration events?

39. Когда CQRS полезен без Event Sourcing?

40. Почему Event Sourcing не обязателен для DDD?

41. Как DDD помогает в decomposing monolith?

42. Почему microservice per table — плохая идея с точки зрения DDD?

43. Какие smells показывают, что bounded context выбран неправильно?

44. Как DDD связан с team ownership?

45. Как тестировать aggregate без Spring?

46. Что проверять integration test-ами в DDD?

47. Как использовать ArchUnit для защиты boundaries?

48. Какие DDD-решения нужно оформлять как ADR?

49. Как объяснить бизнесу, зачем тратить время на modeling?

50. Как понять, что DDD overkill для текущей задачи?

---

## Шпаргалка на 30 секунд

- DDD нужен для сложной бизнес-логики, а не для обычного CRUD.

- Strategic: domain, subdomain, bounded context, ubiquitous language, context map.

- Tactical: entity, value object, aggregate, repository, domain service, domain event.

- Aggregate = consistency boundary; одна transaction обычно меняет один aggregate.

- Domain model не должна зависеть от Spring/JPA/Kafka/HTTP.

- Domain event — внутренний факт; integration event — внешний контракт.

- DDD не равно microservices; bounded context можно реализовать в modular monolith.

- Главные smells: anemic model, giant aggregate, shared DB, CRUD language, God service.

---

## Что почитать дальше

1. [Martin Fowler — Domain-Driven Design](https://martinfowler.com/bliki/DomainDrivenDesign.html) — короткое объяснение DDD, Evans classification, aggregates и strategic design.

2. [Martin Fowler — Bounded Context](https://martinfowler.com/bliki/BoundedContext.html) — лучший короткий текст про смысл bounded contexts и разные модели одного термина.

3. [Microsoft Azure Architecture Center — Domain analysis for microservices](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/domain-analysis) — практичный путь от domain analysis к boundaries и microservices.

4. [Microsoft Azure Architecture Center — Tactical DDD](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/tactical-domain-driven-design) — entity, aggregate, domain events и microservice boundary эвристики.

5. [Context Mapper](https://contextmapper.org/) — инструмент и DSL для context maps, bounded contexts и strategic DDD modeling.

6. Eric Evans — `Domain-Driven Design: Tackling Complexity in the Heart of Software` — первоисточник; читать главы про ubiquitous language, model-driven design, aggregates и bounded contexts.

7. Vaughn Vernon — `Implementing Domain-Driven Design` — практическая книга про strategic/tactical DDD, aggregates, events и architecture.

8. Vaughn Vernon — `Domain-Driven Design Distilled` — короткая версия для быстрого входа перед собеседованием.

9. Хабр: искать `site:habr.com DDD bounded context aggregate` — полезно для русскоязычных разборов, но проверяй по Evans/Fowler/Microsoft.

10. YouTube: искать доклады `Eric Evans DDD`, `Vaughn Vernon DDD`, `EventStorming Alberto Brandolini`, `JUG.ru DDD` — лучше смотреть доклады с примерами моделирования, а не пересказ терминов.

---

## Недостающие смежные темы

- [[10_Architecture/Bounded Context|Bounded Context]] — отдельная глубокая тема про semantic boundaries, context map и integration relationships.

- [[10_Architecture/Clean Architecture|Clean Architecture]] — нужна, чтобы правильно направить зависимости и изолировать domain model от infrastructure.

- [[10_Architecture/CQRS|CQRS]] — часто появляется рядом с DDD, когда read model и write model имеют разные требования.

- [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]] — нужен для надёжной публикации integration events после commit.

- [[08_Integration_Kafka_Redis/Saga Pattern|Saga Pattern]] — нужен, когда бизнес-процесс проходит через несколько bounded contexts.

- [[10_Architecture/Event Sourcing|Event Sourcing]] — отдельная тема; не обязательна для DDD, но часто спрашивается рядом.

- [[06_Spring_Enterprise/Spring Transactions|Spring Transactions]] — нужен для понимания transaction boundary application service/aggregate.

- [[07_Databases/Transaction Isolation|Transaction Isolation]] — нужен, чтобы защищать инварианты под concurrency.

- [[09_System_Design/API Design|API Design]] — внешний контракт bounded context не должен раскрывать внутреннюю domain model.

- Spring Modulith — полезная отдельная тема для реализации DDD boundaries внутри modular monolith.
