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

  - "[[09_System_Design/API Design|API Design]]"

  - "[[06_Spring_Enterprise/Spring Testing Strategy|Spring Testing Strategy]]"

  - "Spring Modulith"

  - "[[07_Databases/Database Master Map|Database Master Map]]"

  - "[[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]]"

  - "[[08_Integration_Kafka_Redis/Saga Pattern|Saga Pattern]]"

  - "ArchUnit"

---

# Clean Architecture

## TL;DR

Clean Architecture — это способ держать бизнес-правила независимыми от Spring, базы данных, HTTP, Kafka, UI и любых внешних деталей. Главный принцип: зависимости исходного кода направлены внутрь, к домену и use cases, а инфраструктура подключается снаружи через интерфейсы.

На Senior-уровне важно не рисовать круги, а уметь провести границы: где доменная модель, где application use case, где port, где adapter, как это тестировать и как не превратить проект в overengineered папочный культ.

Версия в этой заметке: Java 21+, Spring Boot 3.x/4.x, modular monolith / microservices, PostgreSQL/Kafka/REST/gRPC, production backend с долгоживущей бизнес-логикой.

---

## Mental model

Представь ресторан с открытой кухней.

В центре — шеф и рецепты. Это domain и use cases: что считается заказом, когда его можно отменить, как считается цена, когда блюдо готово, какие правила нельзя нарушить.

Снаружи — официанты, касса, доставка, поставщики, сайт, терминал оплаты, складская система. Это adapters: REST controller, Kafka listener, JPA repository, payment client, email sender.

Шеф не должен знать, через что пришёл заказ: через официанта, мобильное приложение или агрегатор доставки. Шефу нужен понятный заказ в языке кухни. Поэтому снаружи всё переводится в понятные команды: `PlaceOrderCommand`, `CancelOrderCommand`, `ReserveTableCommand`.

Кухня тоже не должна знать, какая именно касса списывает деньги или какая БД хранит заказ. Ей нужен port: `PaymentPort`, `OrderRepository`, `NotificationPort`. Реальная касса, PostgreSQL и Kafka — это заменяемые adapters.

> [!warning] Где метафора ломается как реальная система

> - Если шеф начинает сам нажимать кнопки кассы, domain зависит от infrastructure. В коде это `domain` импортирует `JpaRepository`, `RestTemplate`, `KafkaTemplate`, `@Entity`.

> - Если официант решает, можно ли отменять заказ, бизнес-правило утекло в controller. В коде это правила в REST layer вместо use case/domain.

> - Если каждый рецепт завернули в 8 бумажек, ресторан стал медленным. В коде это overengineering: interface на каждый класс, пустые мапперы, DTO ради DTO, анемичный domain.

> - Если кухня не знает реального меню ресторана, Clean Architecture не поможет. Архитектура защищает модель, но не заменяет понимание домена.

---

## Как это работает внутри

Clean Architecture держится на одном жёстком правиле: source code dependencies идут внутрь. Внутренние слои не знают имён классов внешних слоёв.

```mermaid

flowchart TB

  UI[REST Kafka CLI Scheduler] --> AD[Interface Adapters]

  AD --> APP[Application Use Cases]

  APP --> DOM[Domain Model]

  INF[DB HTTP Kafka Files] --> AD

  APP --> PORTS[Ports]

  AD --> PORTS

```

В Java backend это обычно раскладывается не по техническим слоям `controller/service/repository`, а по направлению зависимостей.

| Слой           | Что содержит                                                     | Что может знать                  | Что не должен знать                       |
| -------------- | ---------------------------------------------------------------- | -------------------------------- | ----------------------------------------- |
| Domain         | Entities, Value Objects, Domain Services, domain errors          | Только бизнес-язык и чистую Java | Spring, JPA, HTTP, Kafka, SQL, JSON       |
| Application    | Use cases, commands, ports, transaction boundaries               | Domain и абстрактные ports       | Конкретную БД, REST client, KafkaTemplate |
| Adapters       | Controllers, presenters, persistence adapters, message listeners | Application API и ports          | Чужие внутренние модели                   |
| Infrastructure | Spring config, DB, clients, messaging, security wiring           | Всё, что нужно для wiring        | Не должна содержать бизнес-решения        |

> [!tip] Ключевая мысль

> Clean Architecture — это не «больше папок». Это контроль направления зависимостей и ownership бизнес-правил.

Минимальная структура для Spring Boot приложения может выглядеть так:

```text

src/main/java/com/acme/orders

  domain

    Order.java

    OrderId.java

    Money.java

    OrderStatus.java

  application

    PlaceOrderUseCase.java

    PlaceOrderCommand.java

    OrderRepositoryPort.java

    PaymentPort.java

  adapters

    web

      OrderController.java

      OrderWebMapper.java

    persistence

      JpaOrderEntity.java

      SpringDataOrderRepository.java

      PostgresOrderRepositoryAdapter.java

    messaging

      OrderEventsPublisherAdapter.java

  config

    OrderModuleConfig.java

```

Зависимости должны читаться так:

```mermaid

flowchart LR

  Controller --> UseCase

  KafkaListener --> UseCase

  UseCase --> Domain

  UseCase --> RepositoryPort

  UseCase --> PaymentPort

  RepositoryAdapter --> RepositoryPort

  PaymentAdapter --> PaymentPort

  RepositoryAdapter --> JpaRepository

```

### Domain layer

Domain — это бизнес-модель без Spring-аннотаций и внешних API. Она отвечает на вопрос: какие правила истинны независимо от транспорта и базы.

```java

package com.acme.orders.domain;



import java.math.BigDecimal;

import java.util.Objects;



public final class Money {

    private final BigDecimal amount;

    private final String currency;



    public Money(BigDecimal amount, String currency) {

        if (amount == null || amount.signum() < 0) {

            throw new IllegalArgumentException("amount must be non-negative");

        }

        if (currency == null || currency.isBlank()) {

            throw new IllegalArgumentException("currency is required");

        }

        this.amount = amount;

        this.currency = currency;

    }



    public BigDecimal amount() {

        return amount;

    }



    public String currency() {

        return currency;

    }



    @Override

    public boolean equals(Object o) {

        if (this == o) return true;

        if (!(o instanceof Money money)) return false;

        return amount.compareTo(money.amount) == 0 && currency.equals(money.currency);

    }



    @Override

    public int hashCode() {

        return Objects.hash(amount.stripTrailingZeros(), currency);

    }

}

```

Domain entity не обязана быть JPA entity. Если аннотации JPA начинают диктовать модель, Hibernate стал соавтором домена.

```java

package com.acme.orders.domain;



import java.util.ArrayList;

import java.util.List;



public final class Order {

    private final OrderId id;

    private final List<OrderLine> lines = new ArrayList<>();

    private OrderStatus status = OrderStatus.DRAFT;



    public Order(OrderId id) {

        this.id = id;

    }



    public void addLine(String sku, int quantity, Money price) {

        if (status != OrderStatus.DRAFT) {

            throw new IllegalStateException("only draft order can be changed");

        }

        if (quantity <= 0) {

            throw new IllegalArgumentException("quantity must be positive");

        }

        lines.add(new OrderLine(sku, quantity, price));

    }



    public void submit() {

        if (lines.isEmpty()) {

            throw new IllegalStateException("empty order cannot be submitted");

        }

        status = OrderStatus.SUBMITTED;

    }



    public OrderId id() {

        return id;

    }



    public OrderStatus status() {

        return status;

    }

}

```

### Application layer

Application layer оркестрирует use case: загрузить aggregate, вызвать domain behavior, сохранить, отправить событие, вызвать port. Он не должен превращаться в «transaction script dump», где живут все бизнес-правила.

```java

package com.acme.orders.application;



import com.acme.orders.domain.Order;

import com.acme.orders.domain.OrderId;



public final class PlaceOrderUseCase {

    private final OrderRepositoryPort orders;

    private final PaymentPort payments;



    public PlaceOrderUseCase(OrderRepositoryPort orders, PaymentPort payments) {

        this.orders = orders;

        this.payments = payments;

    }



    public OrderId place(PlaceOrderCommand command) {

        Order order = new Order(orders.nextId());

        command.lines().forEach(line -> order.addLine(line.sku(), line.quantity(), line.price()));

        order.submit();

        payments.authorize(command.customerId(), command.total());

        orders.save(order);

        return order.id();

    }

}

```

Ports — это интерфейсы, которые выражают потребности use case, а не возможности инфраструктуры.

```java

package com.acme.orders.application;



import com.acme.orders.domain.Order;

import com.acme.orders.domain.OrderId;



public interface OrderRepositoryPort {

    OrderId nextId();

    void save(Order order);

}

```

```java

package com.acme.orders.application;



import com.acme.orders.domain.Money;



public interface PaymentPort {

    void authorize(String customerId, Money amount);

}

```

> [!danger] Senior-нюанс

> Port не должен копировать Spring Data API. `OrderRepositoryPort extends JpaRepository` — это не port, а протечка infrastructure внутрь application.

### Adapter layer

Inbound adapter принимает внешний запрос и переводит его в command/use case call.

```java

package com.acme.orders.adapters.web;



import com.acme.orders.application.PlaceOrderCommand;

import com.acme.orders.application.PlaceOrderUseCase;

import com.acme.orders.domain.OrderId;

import org.springframework.http.HttpStatus;

import org.springframework.web.bind.annotation.PostMapping;

import org.springframework.web.bind.annotation.RequestBody;

import org.springframework.web.bind.annotation.ResponseStatus;

import org.springframework.web.bind.annotation.RestController;



@RestController

final class OrderController {

    private final PlaceOrderUseCase placeOrder;



    OrderController(PlaceOrderUseCase placeOrder) {

        this.placeOrder = placeOrder;

    }



    @PostMapping("/orders")

    @ResponseStatus(HttpStatus.CREATED)

    OrderResponse create(@RequestBody CreateOrderRequest request) {

        PlaceOrderCommand command = OrderWebMapper.toCommand(request);

        OrderId id = placeOrder.place(command);

        return new OrderResponse(id.value());

    }

}

```

Outbound adapter реализует port через конкретную технологию.

```java

package com.acme.orders.adapters.persistence;



import com.acme.orders.application.OrderRepositoryPort;

import com.acme.orders.domain.Order;

import com.acme.orders.domain.OrderId;

import java.util.UUID;

import org.springframework.stereotype.Repository;



@Repository

final class PostgresOrderRepositoryAdapter implements OrderRepositoryPort {

    private final SpringDataOrderRepository repository;



    PostgresOrderRepositoryAdapter(SpringDataOrderRepository repository) {

        this.repository = repository;

    }



    @Override

    public OrderId nextId() {

        return new OrderId(UUID.randomUUID().toString());

    }



    @Override

    public void save(Order order) {

        repository.save(OrderJpaMapper.toEntity(order));

    }

}

```

### Где ставить Spring annotations

| Аннотация         | Где нормальна                                   | Где опасна                             |
| ----------------- | ----------------------------------------------- | -------------------------------------- |
| `@RestController` | Inbound web adapter                             | Domain/application                     |
| `@Entity`         | Persistence adapter model                       | Domain model, если JPA диктует правила |
| `@Repository`     | Outbound persistence adapter                    | Port interface в application           |
| `@Service`        | Infrastructure wiring или use case bean wrapper | Domain entity/service                  |
| `@Transactional`  | Use case boundary или adapter boundary          | Domain method                          |
| `@Component`      | Adapter/configuration layer                     | Value Object/entity                    |

> [!note] Практичный Spring-вариант

> В реальном Spring Boot проекте use case можно сделать bean через `@Bean` в config, чтобы application layer оставался без Spring. Можно и поставить `@Service` на use case, если команда осознанно принимает зависимость на Spring в application layer. Но domain лучше держать чистым почти всегда.

### Clean Architecture vs похожие подходы

| Подход                 | Главный фокус                                     | Как связан с Clean Architecture                                              |
| ---------------------- | ------------------------------------------------- | ---------------------------------------------------------------------------- |
| Layered Architecture   | UI → Service → Repository                         | Часто тянет зависимости наружу, если service знает repository implementation |
| Hexagonal Architecture | Ports & Adapters                                  | Очень близко; Clean Architecture можно реализовать через ports/adapters      |
| Onion Architecture     | Domain в центре, infrastructure снаружи           | Близкая идея с зависимостями внутрь                                          |
| DDD Tactical           | Entities, Value Objects, Aggregates, Repositories | Хорошо ложится внутрь domain/application                                     |
| Spring Modulith        | Модульные границы внутри Spring Boot monolith     | Помогает проверять boundaries на уровне модулей                              |

### Как проверять архитектуру автоматически

Архитектурные правила должны быть executable. Иначе через полгода кто-нибудь импортирует `JpaRepository` в domain «на минутку».

```java

package com.acme.orders.arch;



import com.tngtech.archunit.core.domain.JavaClasses;

import com.tngtech.archunit.core.importer.ClassFileImporter;

import org.junit.jupiter.api.Test;



import static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.noClasses;



class CleanArchitectureTest {

    private final JavaClasses classes = new ClassFileImporter()

            .importPackages("com.acme.orders");



    @Test

    void domainMustNotDependOnSpringOrPersistence() {

        noClasses()

                .that().resideInAPackage("..domain..")

                .should().dependOnClassesThat().resideInAnyPackage(

                        "org.springframework..",

                        "jakarta.persistence..",

                        "org.hibernate.."

                )

                .check(classes);

    }



    @Test

    void applicationMustNotDependOnAdapters() {

        noClasses()

                .that().resideInAPackage("..application..")

                .should().dependOnClassesThat().resideInAPackage("..adapters..")

                .check(classes);

    }

}

```

Spring Modulith можно использовать рядом: он проверяет модульную структуру и помогает держать функциональные boundaries, но не заменяет правило зависимостей внутри модуля.

---

## Senior answer (30-60 секунд на собесе)

Clean Architecture — это архитектурный стиль, где бизнес-правила находятся в центре, а HTTP, БД, брокеры, framework и UI считаются внешними деталями. Главное правило — зависимости исходного кода направлены внутрь: domain не импортирует Spring, JPA, Kafka или REST-клиенты.

В production это нужно, чтобы менять delivery mechanism, persistence и внешние интеграции без переписывания core logic, быстрее тестировать use cases и снижать coupling между командами и слоями. Обычно это реализуют через use cases, ports and adapters: controller или listener вызывает use case, use case работает с domain и абстрактными ports, adapters реализуют ports через Postgres, Kafka, HTTP и другие технологии.

Ломается подход, когда бизнес-правила утекают в controllers/repositories, ports копируют инфраструктурные API, domain становится анемичным, а команда плодит интерфейсы и мапперы без реальной изменяемости. Trade-off: лучше тестируемость и управляемые зависимости ценой большего количества кода и дисциплины. Не стоит применять тяжёлую Clean Architecture для CRUD-прототипа, одноразового сервиса, маленького админского API или команды, которая пока не умеет поддерживать boundaries.

---

## Production case

Симптом: команда делала e-commerce monolith на Spring Boot. Сначала всё было быстро: `OrderService` напрямую использовал `JpaRepository`, `RestTemplate` для payment provider, `KafkaTemplate` для событий и `@Transactional` на огромном методе. Через год появились проблемы:

- невозможно было протестировать заказ без PostgreSQL, WireMock и Kafka;

- смена payment provider затронула 40+ классов;

- бизнес-правило отмены заказа было продублировано в REST controller, scheduled job и Kafka listener;

- batch-import создавал заказы в обход проверки inventory;

- в domain-классы попали JPA annotations, lazy collections и persistence-specific behavior.

Плохой исходный код выглядел так:

```java

package com.acme.orders;



import org.springframework.kafka.core.KafkaTemplate;

import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;

import org.springframework.web.client.RestClient;



@Service

class OrderService {

    private final OrderJpaRepository orders;

    private final RestClient paymentClient;

    private final KafkaTemplate<String, Object> kafka;



    OrderService(OrderJpaRepository orders, RestClient paymentClient, KafkaTemplate<String, Object> kafka) {

        this.orders = orders;

        this.paymentClient = paymentClient;

        this.kafka = kafka;

    }



    @Transactional

    public Long place(CreateOrderRequest request) {

        OrderEntity entity = new OrderEntity();

        entity.setStatus("NEW");

        entity.setCustomerId(request.customerId());

        orders.save(entity);

        paymentClient.post().uri("/payments/authorize").body(request).retrieve().toBodilessEntity();

        kafka.send("orders", entity.getId().toString(), entity);

        return entity.getId();

    }

}

```

Гипотезы сначала были технические: «медленные тесты из-за Testcontainers», «слишком много моков», «Kafka нестабильная», «JPA lazy loading». После dependency graph и review use cases стало понятно, что root cause — архитектурный: application logic зависела от delivery/infrastructure деталей, а бизнес-инварианты не имели одного владельца.

Как проверяли:

- построили package dependency graph через IDE и ArchUnit;

- выписали use cases: place order, cancel order, reserve stock, authorize payment;

- нашли дубли бизнес-правил по grep на `status`, `cancel`, `refund`, `payment`;

- отделили правила, которые не зависят от Spring/JPA/Kafka;

- написали первый pure unit test на `CancelOrderUseCase` без Spring context.

Root cause: техническая слоистость `controller → service → repository` была принята за архитектуру. Фактически `service` стал god object и инфраструктурным orchestration dump.

Фикс делали постепенно, без big bang rewrite:

1. Ввели use case классы по критичным потокам.

2. Создали ports для payment, repository, event publishing.

3. Перенесли правила статусов в domain entity.

4. Оставили JPA entity в persistence adapter, domain отделили от Hibernate.

5. Добавили ArchUnit rules, запрещающие domain/application зависеть от adapters.

6. Для событий перешли на [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]], чтобы не отправлять Kafka event напрямую внутри бизнес-метода.

После рефакторинга основной use case стал таким:

```java

package com.acme.orders.application;



import com.acme.orders.domain.Order;

import com.acme.orders.domain.OrderId;



public final class PlaceOrderUseCase {

    private final OrderRepositoryPort orders;

    private final PaymentPort payments;

    private final OrderEventPort events;



    public PlaceOrderUseCase(OrderRepositoryPort orders, PaymentPort payments, OrderEventPort events) {

        this.orders = orders;

        this.payments = payments;

        this.events = events;

    }



    public OrderId place(PlaceOrderCommand command) {

        Order order = Order.draft(orders.nextId(), command.customerId());

        command.lines().forEach(order::addLine);

        order.submit();

        payments.authorize(command.customerId(), order.total());

        orders.save(order);

        events.orderSubmitted(order.id());

        return order.id();

    }

}

```

Как предотвратили повтор:

- добавили ArchUnit test в CI;

- ввели template для нового use case: command → use case → ports → adapters;

- запретили использовать JPA entities в REST contracts;

- добавили module-level tests через Spring Modulith для ключевых boundaries;

- сделали ADR: где допускается Spring dependency, где нет;

- на code review стали задавать вопрос: «это бизнес-правило или adapter detail?».

---

## Что упускают на Middle, но обязаны знать на Senior

1. Clean Architecture — это dependency rule, а не структура папок. Можно иметь папки `domain/application/adapters`, но всё равно нарушить архитектуру, если domain импортирует `JpaRepository`, а use case знает `KafkaTemplate`.

2. Interface не всегда port. Если интерфейс просто повторяет методы implementation или Spring Data API, он не создаёт архитектурной границы. Port должен выражать потребность use case на языке приложения.

3. Domain не обязан быть полностью «чистым» любой ценой, но зависимость на framework должна быть осознанным trade-off. В маленьком CRUD-сервисе иногда лучше прагматичный Spring service, чем 12 классов ради одного endpoint.

4. Transaction boundary — часть application policy. Если `@Transactional` висит на repository adapter, use case может случайно стать набором независимых транзакций. Если граница на use case — легче сохранять инварианты.

5. Маппинг — не бесплатный. Разделение domain model, JPA entity и API DTO полезно, когда модели реально отличаются. Если они идентичны и не будут меняться, можно начать проще, но защитить направление зависимостей.

6. Clean Architecture плохо работает без тестов на границы. Люди нарушат правила не из злого умысла, а потому что `import` быстрее, чем правильный adapter.

7. Use cases не должны становиться thin wrappers над repositories. Если вся логика живёт в SQL или controller, application layer ничего не защищает.

8. Clean Architecture не решает distributed systems. Она помогает держать кодовые границы, но не отменяет idempotency, outbox, saga, consistency, retries, observability.

---

## Типичные ошибки и антипаттерны

### Domain зависит от JPA

Плохо:

```java

package com.acme.orders.domain;



import jakarta.persistence.Entity;

import jakarta.persistence.Id;



@Entity

public class Order {

    @Id

    private Long id;

    private String status;

}

```

Почему ломается: persistence начинает диктовать доменную модель. Появляются no-args constructors, mutable setters, lazy relations, `equals/hashCode` вокруг database identity. Это может быть допустимым компромиссом, но это уже не чистый domain.

Лучше для сложного домена:

```java

package com.acme.orders.domain;



public final class Order {

    private final OrderId id;

    private OrderStatus status;



    public Order(OrderId id) {

        this.id = id;

        this.status = OrderStatus.DRAFT;

    }



    public void submit() {

        if (status != OrderStatus.DRAFT) {

            throw new IllegalStateException("only draft order can be submitted");

        }

        status = OrderStatus.SUBMITTED;

    }

}

```

### Port копирует infrastructure API

Плохо:

```java

package com.acme.orders.application;



import com.acme.orders.adapters.persistence.OrderEntity;

import java.util.Optional;



public interface OrderRepositoryPort {

    Optional<OrderEntity> findById(Long id);

    OrderEntity save(OrderEntity entity);

}

```

Почему ломается: application layer теперь знает persistence entity. Port стал дыркой в стене, а не границей.

Лучше:

```java

package com.acme.orders.application;



import com.acme.orders.domain.Order;

import com.acme.orders.domain.OrderId;

import java.util.Optional;



public interface OrderRepositoryPort {

    Optional<Order> findById(OrderId id);

    void save(Order order);

}

```

### Бизнес-правило в controller

Плохо:

```java

package com.acme.orders.adapters.web;



import org.springframework.web.bind.annotation.PostMapping;

import org.springframework.web.bind.annotation.RestController;



@RestController

class CancelOrderController {

    private final OrderRepositoryPort orders;



    CancelOrderController(OrderRepositoryPort orders) {

        this.orders = orders;

    }



    @PostMapping("/orders/cancel")

    void cancel(CancelRequest request) {

        Order order = orders.findById(request.orderId()).orElseThrow();

        if (order.status().equals("SHIPPED")) {

            throw new IllegalStateException("cannot cancel shipped order");

        }

        order.cancel();

        orders.save(order);

    }

}

```

Почему ломается: Kafka listener, batch job или admin API могут обойти это правило. Controller должен переводить HTTP в use case call, а не владеть инвариантами.

Лучше:

```java

package com.acme.orders.application;



public final class CancelOrderUseCase {

    private final OrderRepositoryPort orders;



    public CancelOrderUseCase(OrderRepositoryPort orders) {

        this.orders = orders;

    }



    public void cancel(CancelOrderCommand command) {

        Order order = orders.findById(command.orderId()).orElseThrow();

        order.cancel(command.reason());

        orders.save(order);

    }

}

```

### Интерфейс на каждый service без причины

Плохо:

```java

package com.acme.orders.application;



public interface PlaceOrderService {

    void place(PlaceOrderCommand command);

}

```

```java

package com.acme.orders.application;



public class PlaceOrderServiceImpl implements PlaceOrderService {

    @Override

    public void place(PlaceOrderCommand command) {

        // only implementation forever

    }

}

```

Почему ломается: это не Clean Architecture, а ceremony. Interface нужен на границе, где есть direction inversion или вероятность замены adapter. Use case сам может быть concrete class.

Лучше:

```java

package com.acme.orders.application;



public final class PlaceOrderUseCase {

    public void place(PlaceOrderCommand command) {

        // application orchestration

    }

}

```

### Shared DTO как «общая модель всего»

Плохо:

```java

package com.acme.common;



public record CustomerDto(

        String id,

        String email,

        String billingStatus,

        String supportTier,

        String loyaltyLevel,

        String internalRiskScore

) {

}

```

Почему ломается: разные bounded contexts начинают зависеть от одной общей структуры. Любое поле становится shared contract, а private internal state протекает наружу.

Лучше: отдельные contracts на границе каждого use case/context.

```java

package com.acme.orders.application;



public record OrderCustomerSnapshot(String customerId, String email, String billingStatus) {

}

```

### `@Transactional` спрятан слишком низко

Плохо:

```java

package com.acme.orders.adapters.persistence;



import org.springframework.transaction.annotation.Transactional;



class PostgresOrderRepositoryAdapter implements OrderRepositoryPort {

    @Transactional

    public void save(Order order) {

        // save only one part of use case

    }

}

```

Почему ломается: use case может выполнить несколько repository calls, payment/outbox operations и получить несколько независимых transaction boundaries вместо одной application transaction.

Чаще лучше:

```java

package com.acme.orders.config;



import com.acme.orders.application.PlaceOrderUseCase;

import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

class TransactionalPlaceOrderHandler {

    private final PlaceOrderUseCase delegate;



    TransactionalPlaceOrderHandler(PlaceOrderUseCase delegate) {

        this.delegate = delegate;

    }



    @Transactional

    public void place(PlaceOrderCommand command) {

        delegate.place(command);

    }

}

```

---

## Практика руками

1. Возьми небольшой Spring CRUD-сервис и нарисуй actual dependency graph: какие пакеты импортируют Spring, JPA, Kafka, REST client. Проверяемый результат: список нарушений dependency rule.

2. Вынеси один use case из `OrderService` в отдельный class без Spring imports. Проверяемый результат: use case тестируется обычным JUnit test без `@SpringBootTest`.

3. Напиши ArchUnit rule: `..domain..` не зависит от `org.springframework..`, `jakarta.persistence..`, `org.hibernate..`; `..application..` не зависит от `..adapters..`. Проверяемый результат: тест падает на специально добавленном нарушении.

4. Реализуй один outbound port двумя adapters: in-memory и PostgreSQL. Проверяемый результат: один и тот же use case test проходит с fake adapter, integration test проходит с Testcontainers.

5. Раздели API DTO, command и domain object. Проверяемый результат: изменение HTTP contract не требует изменения domain entity.

6. Перенеси бизнес-правило из controller в domain/use case. Проверяемый результат: REST endpoint, Kafka listener и batch job используют одно правило через один use case.

7. Сделай ADR на тему: «Где в проекте разрешены Spring annotations». Проверяемый результат: короткий документ + ArchUnit enforcement хотя бы для domain/application.

---

## Interview questions

1. Что такое Clean Architecture и чем она отличается от обычной layered architecture?

2. Объясни dependency rule на примере Spring Boot сервиса.

3. Что такое port и adapter? Почему port должен находиться ближе к application layer?

4. Можно ли использовать `@Service` в use case? Это нарушение или компромисс?

5. Почему JPA entity в domain может быть проблемой?

6. Где должна находиться transaction boundary в Clean Architecture?

7. Как тестировать use case без Spring context?

8. Чем Clean Architecture отличается от Hexagonal Architecture и Onion Architecture?

9. Как не скатиться в overengineering при внедрении Clean Architecture?

10. Как автоматически проверять, что границы архитектуры не нарушаются?

### 50 follow-up questions

1. Что конкретно должно лежать в domain layer?

2. Чем entity отличается от JPA entity?

3. Что такое value object и почему он полезен в clean domain?

4. Чем domain service отличается от application service?

5. Почему use case не должен зависеть от controller request DTO?

6. Почему REST response DTO не должен быть domain entity?

7. Когда можно не отделять domain model от persistence model?

8. Что хуже: anemic domain или overengineered rich domain?

9. Как понять, что business logic утекла в repository?

10. Как понять, что business logic утекла в controller?

11. Где хранить validation: DTO, command, use case или domain?

12. Чем input validation отличается от business invariant?

13. Должен ли port бросать checked exceptions?

14. Должен ли port возвращать `Optional`?

15. Должен ли application layer знать про pagination?

16. Как не протащить SQL-specific details в application layer?

17. Можно ли использовать `Page<T>` из Spring Data в use case?

18. Почему `JpaRepository` не должен быть application port?

19. Как проектировать port для внешнего HTTP-сервиса?

20. Как проектировать port для Kafka publishing?

21. Как совместить Clean Architecture и [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]]?

22. Где генерировать domain events?

23. Кто публикует domain events: domain, use case или adapter?

24. Где делать idempotency check?

25. Где держать retry policy: use case или adapter?

26. Как Clean Architecture влияет на [[06_Spring_Enterprise/Spring Transactions|Spring Transactions]]?

27. Что делать, если один use case вызывает другой use case?

28. Почему orchestration use case может быть нормальным, а use case chain — опасным?

29. Как совместить Clean Architecture и [[08_Integration_Kafka_Redis/Saga Pattern|Saga Pattern]]?

30. Как Clean Architecture помогает при миграции монолита на микросервисы?

31. Как она может мешать в маленьком сервисе?

32. Какие признаки, что Clean Architecture стала cargo cult?

33. Почему interface на каждый class — плохая идея?

34. Где граница между adapter и infrastructure?

35. Нужно ли выделять отдельный `infrastructure` package?

36. Что делать с Spring Security principal в use case?

37. Как передавать текущего пользователя в application layer?

38. Где проверять authorization: controller, use case или policy service?

39. Как тестировать architecture boundaries?

40. Какой минимум ArchUnit rules стоит добавить?

41. Чем Spring Modulith помогает, а чем не помогает?

42. Как организовать package-private visibility между слоями?

43. Что делать с MapStruct в Clean Architecture?

44. Где должны лежать mappers?

45. Как избежать маппинга ради маппинга?

46. Как решать проблему N+1, если domain не знает JPA?

47. Как делать projections/read models в Clean Architecture?

48. Как совместить CQRS и Clean Architecture?

49. Как объяснить бизнесу цену архитектурного разделения?

50. Как принять решение: clean, hexagonal, layered или transaction script?

---

## Шпаргалка на 30 секунд

- Clean Architecture = dependency rule: зависимости идут внутрь, к domain/use cases.

- Domain не знает Spring, JPA, Kafka, HTTP, JSON и database schema.

- Use case оркестрирует business flow и говорит с внешним миром через ports.

- Adapters переводят HTTP/Kafka/DB/payment provider в язык application layer.

- Interface нужен на границе, а не на каждый class.

- Проверяй границы ArchUnit/Spring Modulith, иначе architecture decay неизбежен.

---

## Что почитать дальше

1. [The Clean Architecture — Robert C. Martin](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) — первоисточник про dependency rule и внутренние/внешние круги.

2. [Hexagonal Architecture — Alistair Cockburn](https://alistair.cockburn.us/hexagonal-architecture) — первоисточник ports & adapters; полезно, чтобы не путать Clean Architecture с папками.

3. [Martin Fowler — Badri on Hexagonal Rails](https://martinfowler.com/articles/badri-hexagonal/) — короткое объяснение разницы между классической layered архитектурой и зависимостями `UI → domain ← data source`.

4. [ArchUnit User Guide](https://www.archunit.org/userguide/html/000_Index.html) — как превратить архитектурные правила в executable tests.

5. [Spring Modulith Reference](https://docs.spring.io/spring-modulith/reference/index.html) — как держать функциональные модули в Spring Boot монолите и проверять boundaries.

6. [Baeldung — Clean Architecture with Spring Boot](https://www.baeldung.com/spring-boot-clean-architecture) — практичный Java/Spring пример, полезен как старт, но не копируй структуру без адаптации.

7. [Хабр — Чистая прагматичная архитектура](https://habr.com/ru/companies/jugru/articles/419179/) — хороший русскоязычный материал про практичность и риск оверинжиниринга.

8. [Хабр — Разбираем архитектуру. Часть 1. Чистая архитектура](https://habr.com/ru/articles/905148/) — русское объяснение Clean Architecture и dependency rule.

9. [Хабр — Оверинжиниринг в луковичной и гексагональной архитектуре](https://habr.com/ru/companies/spring_aio/articles/917172/) — полезный антидот против cargo cult.

10. [YouTube — Clean Architecture with Spring by Tom Hombergs @ Spring I/O 2019](https://www.youtube.com/watch?v=cPH5AiqLQTo) — один из лучших докладов про Clean Architecture именно в Spring-практике.

11. [YouTube — The Principles of Clean Architecture by Uncle Bob Martin](https://www.youtube.com/watch?v=o_TH-Y78tt4) — первичная мотивация и философия от автора подхода.

12. [YouTube — Clean Architecture with Spring Boot and Java | Geekific](https://www.youtube.com/watch?v=pv-qFt69Bng) — компактный англоязычный практический разбор на Java/Spring.

---

## Недостающие смежные темы

- [[10_Architecture/Hexagonal Architecture|Hexagonal Architecture]] — нужна отдельная заметка, потому что Clean Architecture часто реализуют именно через ports/adapters.

- ArchUnit — executable architecture tests обязательны для Senior-level codebase governance.

- Spring Modulith — практический способ держать modular monolith в Spring Boot без преждевременных микросервисов.

- DDD Tactical Patterns — entities, value objects, aggregates и domain services внутри clean domain.

- [[10_Architecture/CQRS|CQRS]] — часто используется рядом, когда write model и read model начинают жить по разным правилам.

- [[10_Architecture/Architecture Master Map|Architecture Decision Records]] — без ADR команда забывает, почему выбрала такие границы.

- [[06_Spring_Enterprise/Spring Transactions|Spring Transactions]] — transaction boundary сильно влияет на use case design.

- [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]] — нужен, чтобы не ломать consistency при публикации событий из application layer.

- Testing Pyramid for Architecture — чистая архитектура без тестовой стратегии быстро превращается в лишнюю ceremony.
