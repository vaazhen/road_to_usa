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

  - "[[10_Architecture/DDD|DDD]]"

  - "[[10_Architecture/Bounded Context|Bounded Context]]"

  - "[[10_Architecture/Clean Architecture|Clean Architecture]]"

  - "[[10_Architecture/CQRS|CQRS]]"

  - "[[10_Architecture/Event Sourcing|Event Sourcing]]"

  - "[[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]]"

  - "[[06_Spring_Enterprise/Spring Testing Strategy|Spring Testing Strategy]]"

  - "[[06_Spring_Enterprise/Spring Transactions|Spring Transactions]]"

  - "[[09_System_Design/API Design|API Design]]"

  - "[[06_Spring_Enterprise/Spring Boot Autoconfiguration|Spring Boot Autoconfiguration]]"

---

# Hexagonal Architecture

## TL;DR

Hexagonal Architecture, она же Ports and Adapters, — это способ поставить бизнес-логику в центр приложения и заставить внешний мир общаться с ней только через порты: REST, Kafka, БД, внешние API, scheduler и CLI становятся заменяемыми adapters.

На Senior-уровне важно не нарисовать шестиугольник, а удержать направление зависимостей: domain/application core не знает про Spring MVC, JPA, Kafka, Redis и HTTP DTO. Infrastructure зависит от core, а не наоборот.

Версия в этой заметке: Java 21+, Spring Boot 3.x/4.x, modular monolith или microservice. Концепт стабильный; в 2026 году особенно полезен вместе с [[06_Spring_Enterprise/Spring Testing Strategy|Spring Testing Strategy]], [[10_Architecture/DDD|DDD]], [[10_Architecture/Bounded Context|Bounded Context]], [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]] и Spring Modulith.

---

## Mental model

Представь игровую консоль.

Внутри есть игра — правила, состояние, сценарии, победа, поражение. Снаружи можно подключить разные устройства: геймпад, клавиатуру, монитор, наушники, сетевой адаптер, диск с сохранениями. Игра не должна знать конкретную модель геймпада или марку монитора. Она знает только команды: `moveLeft`, `jump`, `saveGame`, `publishScore`.

В Hexagonal Architecture core — это игра. Ports — это разъёмы и протокол команд. Adapters — конкретные устройства.

> [!warning] Где метафора ломается как реальная система

> - Если игра начинает напрямую проверять драйвер геймпада, core протекает в infrastructure.

> - Если сохранение игры зависит от конкретного формата SSD, тесты становятся тяжёлыми и медленными.

> - Если адаптер диктует правила игры, REST/JPA/Kafka начинает формировать domain model.

> - Если разъём слишком общий, например `Object execute(Object input)`, это уже не порт, а дырка в архитектуре.

> - Если для каждого действия сделать отдельный микроскопический порт, система утонет в интерфейсах.

> [!tip] Суть одной фразой

> Core говорит: «вот что мне нужно от мира». Adapters отвечают: «вот как это сделать через PostgreSQL, Kafka, REST, S3, Redis или другой инструмент».

---

## Как это работает внутри

Hexagonal Architecture делит приложение не на `controller → service → repository`, а на внутреннюю часть и внешнюю часть.

Внутренняя часть:

- domain model;

- use cases / application services;

- ports;

- business rules;

- invariants;

- domain errors;

- transaction intent, но не обязательно transaction API.

Внешняя часть:

- REST controllers;

- Kafka listeners;

- JPA repositories;

- JDBC adapters;

- HTTP clients;

- Redis clients;

- schedulers;

- CLI commands;

- Spring configuration;

- observability glue.

```mermaid

flowchart LR

  User[HTTP Client] --> REST[Inbound REST Adapter]

  Kafka[Kafka Topic] --> Listener[Inbound Kafka Adapter]

  Scheduler[Scheduler] --> Job[Inbound Scheduler Adapter]

  REST --> InPort[Input Port]

  Listener --> InPort

  Job --> InPort

  InPort --> UseCase[Application Use Case]

  UseCase --> Domain[Domain Model]

  UseCase --> OutPort[Output Port]

  OutPort --> JpaAdapter[Outbound JPA Adapter]

  OutPort --> HttpAdapter[Outbound HTTP Adapter]

  OutPort --> KafkaAdapter[Outbound Kafka Adapter]

  JpaAdapter --> DB[(Database)]

  HttpAdapter --> API[External API]

  KafkaAdapter --> Topic[Kafka]

```

### Главные элементы

| Элемент          | Где живёт              | Что делает                                   | Senior-нюанс                      |
| ---------------- | ---------------------- | -------------------------------------------- | --------------------------------- |
| Domain model     | `domain`               | Содержит бизнес-состояние и правила          | Не зависит от Spring/JPA/HTTP     |
| Use case         | `application`          | Оркестрирует один бизнес-сценарий            | Не должен становиться God Service |
| Input port       | `application.port.in`  | Описывает, что приложение умеет делать       | Это API core для driving adapters |
| Output port      | `application.port.out` | Описывает, что core требует от внешнего мира | Это не обязательно `Repository`   |
| Inbound adapter  | `adapter.in.*`         | Преобразует внешний запрос в use case call   | REST/Kafka/CLI не диктуют domain  |
| Outbound adapter | `adapter.out.*`        | Реализует output port через БД/API/broker    | Infrastructure зависит от core    |
| Configuration    | `config`               | Склеивает реализации и framework wiring      | Spring остается снаружи core      |

### Direction of dependencies

Зависимости идут внутрь.

```mermaid

flowchart TD

  subgraph Outside[Outside world]

    REST[REST Controller]

    KAFKA[Kafka Listener]

    JPA[JPA Adapter]

    HTTP[HTTP Client Adapter]

    CONFIG[Spring Configuration]

  end

  subgraph Core[Application Core]

    IN[Input Ports]

    UC[Use Cases]

    DOMAIN[Domain Model]

    OUT[Output Ports]

  end

  REST --> IN

  KAFKA --> IN

  UC --> DOMAIN

  UC --> OUT

  JPA --> OUT

  HTTP --> OUT

  CONFIG --> REST

  CONFIG --> JPA

```

> [!success] Проверка за 10 секунд

> Если из `domain` или `application` импортируется `org.springframework.web`, `jakarta.persistence`, `KafkaTemplate`, `EntityManager`, `RestClient`, `WebClient`, `RedisTemplate` — граница нарушена.

### Primary и secondary adapters

У Cockburn есть важное разделение: primary/driving adapters и secondary/driven adapters.

| Тип                | Кто инициирует вызов            | Примеры                                                        | Какой порт использует |
| ------------------ | ------------------------------- | -------------------------------------------------------------- | --------------------- |
| Primary / driving  | Внешний мир вызывает приложение | REST controller, Kafka listener, scheduler, CLI, tests         | Input port            |
| Secondary / driven | Приложение вызывает внешний мир | DB adapter, HTTP client adapter, message publisher, S3 adapter | Output port           |

Primary adapter переводит внешний протокол в команду use case.

Secondary adapter переводит запрос core в конкретную технологию.

### Пример структуры пакетов

```text

com.company.payment

  domain

    Payment.java

    PaymentStatus.java

    Money.java

    PaymentRejectedException.java

  application

    port

      in

        AuthorizePaymentUseCase.java

        CapturePaymentUseCase.java

      out

        LoadPaymentPort.java

        SavePaymentPort.java

        PaymentGatewayPort.java

        PublishPaymentEventPort.java

    service

      AuthorizePaymentService.java

      CapturePaymentService.java

  adapter

    in

      web

        PaymentController.java

        PaymentRequest.java

        PaymentResponse.java

      kafka

        PaymentCommandListener.java

    out

      persistence

        PaymentJpaEntity.java

        PaymentJpaRepository.java

        PaymentPersistenceAdapter.java

      gateway

        StripePaymentGatewayAdapter.java

      messaging

        KafkaPaymentEventPublisher.java

  config

    PaymentConfig.java

```

> [!warning] Не превращай структуру в религию

> Пакеты вторичны. Главное — direction of dependencies и границы. Можно сделать идеальные папки и всё равно получить грязную архитектуру, если domain зависит от JPA entity, а use case возвращает HTTP response DTO.

### Минимальный Java-пример

Domain model:

```java

package com.company.payment.domain;



import java.math.BigDecimal;

import java.util.Objects;



public final class Money {

    private final BigDecimal amount;

    private final String currency;



    public Money(BigDecimal amount, String currency) {

        if (amount == null || amount.signum() <= 0) {

            throw new IllegalArgumentException("amount must be positive");

        }

        if (currency == null || currency.length() != 3) {

            throw new IllegalArgumentException("currency must be ISO-4217 code");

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

        if (!(o instanceof Money money)) return false;

        return amount.compareTo(money.amount) == 0 && currency.equals(money.currency);

    }



    @Override

    public int hashCode() {

        return Objects.hash(amount.stripTrailingZeros(), currency);

    }

}

```

Input port:

```java

package com.company.payment.application.port.in;



import com.company.payment.domain.Money;



public interface AuthorizePaymentUseCase {

    AuthorizationResult authorize(AuthorizePaymentCommand command);



    record AuthorizePaymentCommand(String orderId, Money money) {

        public AuthorizePaymentCommand {

            if (orderId == null || orderId.isBlank()) {

                throw new IllegalArgumentException("orderId is required");

            }

        }

    }



    record AuthorizationResult(String paymentId, String status) {

    }

}

```

Output ports:

```java

package com.company.payment.application.port.out;



import com.company.payment.domain.Payment;

import java.util.Optional;



public interface LoadPaymentPort {

    Optional<Payment> loadByOrderId(String orderId);

}

```

```java

package com.company.payment.application.port.out;



import com.company.payment.domain.Payment;



public interface SavePaymentPort {

    void save(Payment payment);

}

```

```java

package com.company.payment.application.port.out;



import com.company.payment.domain.Money;



public interface PaymentGatewayPort {

    String authorize(String orderId, Money money);

}

```

Use case implementation:

```java

package com.company.payment.application.service;



import com.company.payment.application.port.in.AuthorizePaymentUseCase;

import com.company.payment.application.port.out.LoadPaymentPort;

import com.company.payment.application.port.out.PaymentGatewayPort;

import com.company.payment.application.port.out.SavePaymentPort;

import com.company.payment.domain.Payment;

import org.springframework.transaction.annotation.Transactional;



public class AuthorizePaymentService implements AuthorizePaymentUseCase {

    private final LoadPaymentPort loadPaymentPort;

    private final SavePaymentPort savePaymentPort;

    private final PaymentGatewayPort paymentGatewayPort;



    public AuthorizePaymentService(

            LoadPaymentPort loadPaymentPort,

            SavePaymentPort savePaymentPort,

            PaymentGatewayPort paymentGatewayPort

    ) {

        this.loadPaymentPort = loadPaymentPort;

        this.savePaymentPort = savePaymentPort;

        this.paymentGatewayPort = paymentGatewayPort;

    }



    @Override

    @Transactional

    public AuthorizationResult authorize(AuthorizePaymentCommand command) {

        loadPaymentPort.loadByOrderId(command.orderId())

                .ifPresent(existing -> {

                    throw new IllegalStateException("payment already exists");

                });



        String gatewayId = paymentGatewayPort.authorize(command.orderId(), command.money());

        Payment payment = Payment.authorized(command.orderId(), gatewayId, command.money());

        savePaymentPort.save(payment);



        return new AuthorizationResult(payment.id(), payment.status().name());

    }

}

```

Spring configuration stays outside:

```java

package com.company.payment.config;



import com.company.payment.application.port.out.LoadPaymentPort;

import com.company.payment.application.port.out.PaymentGatewayPort;

import com.company.payment.application.port.out.SavePaymentPort;

import com.company.payment.application.service.AuthorizePaymentService;

import org.springframework.context.annotation.Bean;

import org.springframework.context.annotation.Configuration;



@Configuration(proxyBeanMethods = false)

class PaymentUseCaseConfig {

    @Bean

    AuthorizePaymentService authorizePaymentService(

            LoadPaymentPort loadPaymentPort,

            SavePaymentPort savePaymentPort,

            PaymentGatewayPort paymentGatewayPort

    ) {

        return new AuthorizePaymentService(loadPaymentPort, savePaymentPort, paymentGatewayPort);

    }

}

```

Inbound REST adapter:

```java

package com.company.payment.adapter.in.web;



import com.company.payment.application.port.in.AuthorizePaymentUseCase;

import com.company.payment.domain.Money;

import java.math.BigDecimal;

import org.springframework.http.HttpStatus;

import org.springframework.web.bind.annotation.PostMapping;

import org.springframework.web.bind.annotation.RequestBody;

import org.springframework.web.bind.annotation.ResponseStatus;

import org.springframework.web.bind.annotation.RestController;



@RestController

class PaymentController {

    private final AuthorizePaymentUseCase authorizePaymentUseCase;



    PaymentController(AuthorizePaymentUseCase authorizePaymentUseCase) {

        this.authorizePaymentUseCase = authorizePaymentUseCase;

    }



    @PostMapping("/payments/authorizations")

    @ResponseStatus(HttpStatus.CREATED)

    AuthorizePaymentUseCase.AuthorizationResult authorize(@RequestBody AuthorizePaymentRequest request) {

        return authorizePaymentUseCase.authorize(new AuthorizePaymentUseCase.AuthorizePaymentCommand(

                request.orderId(),

                new Money(request.amount(), request.currency())

        ));

    }



    record AuthorizePaymentRequest(String orderId, BigDecimal amount, String currency) {

    }

}

```

Outbound persistence adapter:

```java

package com.company.payment.adapter.out.persistence;



import com.company.payment.application.port.out.LoadPaymentPort;

import com.company.payment.application.port.out.SavePaymentPort;

import com.company.payment.domain.Payment;

import java.util.Optional;

import org.springframework.stereotype.Component;



@Component

class PaymentPersistenceAdapter implements LoadPaymentPort, SavePaymentPort {

    private final PaymentJpaRepository repository;



    PaymentPersistenceAdapter(PaymentJpaRepository repository) {

        this.repository = repository;

    }



    @Override

    public Optional<Payment> loadByOrderId(String orderId) {

        return repository.findByOrderId(orderId).map(PaymentMapper::toDomain);

    }



    @Override

    public void save(Payment payment) {

        repository.save(PaymentMapper.toEntity(payment));

    }

}

```

### Hexagonal vs Layered vs Clean Architecture

| Подход                 | Главная идея                               | Зависимости                       | Когда хорошо работает                          | Главный риск                                       |
| ---------------------- | ------------------------------------------ | --------------------------------- | ---------------------------------------------- | -------------------------------------------------- |
| Layered Architecture   | Разделить по техническим слоям             | Controller → Service → Repository | Простые CRUD/enterprise apps                   | Business rules размазываются по service/repository |
| Hexagonal Architecture | Core общается с миром через ports/adapters | Adapters → Ports/Core ← Adapters  | Доменная логика + несколько внешних интеграций | Overengineering и интерфейсы ради интерфейсов      |
| Clean Architecture     | Dependency Rule и concentric circles       | Outer layers depend inward        | Большой сложный домен, долгий жизненный цикл   | Слишком абстрактная структура без business clarity |
| Onion Architecture     | Domain в центре, infrastructure снаружи    | Infrastructure depends on domain  | DDD-heavy systems                              | Путаница между onion/clean/hexagonal labels        |

> [!info] Интервьюерский нюанс

> На собесе не надо спорить, чем Clean отличается от Hexagonal «по картинке». Лучше объяснить dependency rule, ports/adapters, testability, transaction boundaries и где ты не стал бы это применять.

### Где держать transaction boundary

В Java/Spring чаще всего transaction boundary находится на application service / use case.

```mermaid

sequenceDiagram

  participant Web as REST Adapter

  participant UC as Use Case

  participant Domain as Domain Model

  participant Port as Output Port

  participant DB as Persistence Adapter

  Web->>UC: authorize(command)

  UC->>UC: open transaction

  UC->>Domain: validate business invariant

  UC->>Port: save(payment)

  Port->>DB: map domain to entity and persist

  UC->>UC: commit transaction

  UC-->>Web: result

```

| Вариант                               | Плюсы                               | Минусы                                         | Senior-вывод                            |
| ------------------------------------- | ----------------------------------- | ---------------------------------------------- | --------------------------------------- |
| `@Transactional` на controller        | Быстро и просто                     | HTTP concerns смешаны с transaction boundary   | Обычно плохо                            |
| `@Transactional` на use case          | Чёткая бизнес-операция = транзакция | Spring annotation попадает в application layer | Практичный компромисс в Spring          |
| Programmatic transaction outside core | Core чище от Spring                 | Больше boilerplate                             | Хорошо для строгого framework-free core |
| Transaction внутри adapter            | Infrastructure скрывает границу     | Use case теряет контроль consistency           | Рискованно                              |

> [!warning] Важная граница

> Hexagonal Architecture не отменяет [[06_Spring_Enterprise/Spring Transactions|Spring Transactions]]. Она помогает положить transaction boundary туда, где есть бизнес-смысл, а не туда, где случайно находится repository.

### Где маппить DTO/entity/domain

| Mapping                      | Где делать                           | Почему                                          |
| ---------------------------- | ------------------------------------ | ----------------------------------------------- |
| HTTP DTO → Command           | Inbound adapter                      | HTTP schema не должна попадать в use case       |
| Command → Domain             | Use case или domain factory          | Это уже business input                          |
| Domain → JPA Entity          | Outbound persistence adapter         | JPA не должна протекать в domain                |
| Domain → API response        | Inbound adapter или presenter mapper | Response contract — внешний протокол            |
| Domain event → Kafka message | Outbound messaging adapter           | Event envelope/schema registry — infrastructure |

> [!danger] Красный флаг

> `@Entity` внутри `domain` — не всегда смертельно, но это компромисс. Если ты на собесе называешь это «чистой гексагональной архитектурой», хороший интервьюер начнёт копать.

### Testing pyramid в hexagonal architecture

```mermaid

flowchart TD

  A[Domain tests: no Spring, no DB] --> B[Use case tests: fake ports]

  B --> C[Adapter slice tests: MVC/JPA/Kafka]

  C --> D[Integration tests: Spring + Testcontainers]

  D --> E[Contract/E2E smoke]

```

| Уровень          | Что проверяет                   | Инструменты                              | Что mock/fake                 | Что не mock                  |
| ---------------- | ------------------------------- | ---------------------------------------- | ----------------------------- | ---------------------------- |
| Domain           | Invariants, state transitions   | JUnit, AssertJ                           | Ничего или clock/id generator | Domain rules                 |
| Use case         | Orchestration через ports       | JUnit, fakes, Mockito                    | Output ports                  | Use case logic               |
| Inbound adapter  | HTTP/Kafka mapping, validation  | `@WebMvcTest`, Spring Kafka test         | Use case                      | Serialization/validation     |
| Outbound adapter | SQL/JPA/HTTP client mapping     | `@DataJpaTest`, Testcontainers, WireMock | External remote system        | DB dialect, mappings         |
| Full integration | Wiring + transaction + adapters | `@SpringBootTest`, Testcontainers        | Paid remote APIs              | Migration, DB, serialization |

---

## Senior answer (30-60 секунд на собесе)

Hexagonal Architecture, или Ports and Adapters, — это архитектурный стиль, где бизнес-ядро приложения изолировано от внешних технологий, а взаимодействие идёт через входные и выходные порты.

В production это нужно, чтобы не тащить Spring MVC, JPA, Kafka, Redis и внешние API в domain/application logic, упростить тестирование use cases, заменить адаптеры без переписывания бизнес-правил и явно держать границы интеграций.

Внутри core содержит domain model, use cases и ports. Inbound adapters вроде REST/Kafka вызывают input ports, outbound adapters вроде JPA/HTTP/Kafka реализуют output ports. Зависимости направлены внутрь: adapters зависят от core, core не зависит от adapters.

Ломается это на интерфейсах ради интерфейсов, протекании JPA/HTTP DTO в domain, анемичной модели, слишком мелких ports, циклических зависимостях между модулями и неверных transaction boundaries. Trade-off — лучше testability и evolvability, но больше кода, mapping-а и дисциплины. Не использовал бы для простого CRUD, маленького disposable service или команды, которая не готова поддерживать архитектурные правила тестами.

---

## Production case

Симптом: команда развивала billing-service. Сначала это был обычный Spring Boot CRUD: controller → service → repository. Через год появились Stripe, внутренний ledger, Kafka events, refund flow, audit, batch reconciliation и несколько региональных payment providers. Любое изменение provider-а ломало unit-тесты домена, потому что бизнес-логика напрямую использовала `StripeClient`, `JpaRepository`, `KafkaTemplate` и HTTP DTO.

Проблемы проявлялись так:

- refund нельзя было протестировать без Spring context;

- в service лежали `@Transactional`, `KafkaTemplate`, `EntityManager`, JSON mapping, retry и бизнес-правила;

- замена Stripe на Adyen потребовала менять domain flow;

- тесты стали медленными: почти всё запускалось через `@SpringBootTest`;

- при падении Kafka после commit-а в БД появлялись «потерянные» события;

- JPA lazy loading случайно происходил в REST response mapping.

Кусок старого кода:

```java

package com.company.billing;



import org.springframework.kafka.core.KafkaTemplate;

import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

class BillingService {

    private final PaymentRepository repository;

    private final StripeClient stripeClient;

    private final KafkaTemplate<String, Object> kafkaTemplate;



    BillingService(PaymentRepository repository, StripeClient stripeClient, KafkaTemplate<String, Object> kafkaTemplate) {

        this.repository = repository;

        this.stripeClient = stripeClient;

        this.kafkaTemplate = kafkaTemplate;

    }



    @Transactional

    void refund(String paymentId) {

        PaymentEntity entity = repository.findById(paymentId).orElseThrow();

        stripeClient.refund(entity.getProviderPaymentId());

        entity.setStatus("REFUNDED");

        kafkaTemplate.send("payment-events", paymentId, new PaymentRefundedMessage(paymentId));

    }

}

```

Гипотезы:

- проблема только в плохом покрытии тестами;

- надо добавить mock-и;

- надо вынести Stripe в отдельный service;

- надо добавить retry;

- надо переписать на microservices.

Проверка:

- построили dependency graph через IntelliJ и ArchUnit;

- посчитали, сколько domain/use-case тестов можно запустить без Spring;

- нашли все импорты `KafkaTemplate`, `JpaRepository`, `StripeClient`, `EntityManager`, `@RestController` внутри service/domain пакетов;

- посмотрели инциденты за 3 месяца: большинство были на границах БД ↔ broker ↔ provider;

- измерили CI time: integration tests заняли большую часть времени.

Root cause: отсутствовала архитектурная граница. Технические детали стали частью application logic, поэтому каждый внешний adapter менял core. Это был не просто «грязный код», а coupling к внешнему миру.

Фикс:

1. Выделили use case `RefundPaymentUseCase`.

2. Вынесли `PaymentGatewayPort`, `SavePaymentPort`, `LoadPaymentPort`, `PublishPaymentEventPort`.

3. Stripe стал outbound adapter.

4. JPA стал persistence adapter с mapping entity ↔ domain.

5. Kafka publishing заменили на outbox port, а публикацию вынесли в отдельный relay.

6. Добавили domain/use-case tests без Spring.

7. Добавили ArchUnit rules, запрещающие infrastructure imports из core.

Новый use case:

```java

package com.company.billing.application.service;



import com.company.billing.application.port.in.RefundPaymentUseCase;

import com.company.billing.application.port.out.LoadPaymentPort;

import com.company.billing.application.port.out.PaymentGatewayPort;

import com.company.billing.application.port.out.SavePaymentPort;

import com.company.billing.application.port.out.StoreOutboxEventPort;

import com.company.billing.domain.Payment;

import org.springframework.transaction.annotation.Transactional;



public class RefundPaymentService implements RefundPaymentUseCase {

    private final LoadPaymentPort loadPaymentPort;

    private final SavePaymentPort savePaymentPort;

    private final PaymentGatewayPort paymentGatewayPort;

    private final StoreOutboxEventPort storeOutboxEventPort;



    public RefundPaymentService(

            LoadPaymentPort loadPaymentPort,

            SavePaymentPort savePaymentPort,

            PaymentGatewayPort paymentGatewayPort,

            StoreOutboxEventPort storeOutboxEventPort

    ) {

        this.loadPaymentPort = loadPaymentPort;

        this.savePaymentPort = savePaymentPort;

        this.paymentGatewayPort = paymentGatewayPort;

        this.storeOutboxEventPort = storeOutboxEventPort;

    }



    @Override

    @Transactional

    public void refund(String paymentId) {

        Payment payment = loadPaymentPort.load(paymentId).orElseThrow();

        payment.markRefundRequested();

        paymentGatewayPort.refund(payment.providerPaymentId());

        payment.markRefunded();

        savePaymentPort.save(payment);

        storeOutboxEventPort.store(payment.pullDomainEvents());

    }

}

```

Как предотвратили повтор:

- `domain` не зависит ни от Spring, ни от JPA, ни от Kafka;

- application layer зависит только от domain и port interfaces;

- infrastructure adapters реализуют ports;

- каждый новый provider добавляется как adapter, а не как изменение core;

- ArchUnit падает при нарушении dependencies;

- use case tests запускаются без Spring context;

- integration tests покрывают только adapters и wiring.

ArchUnit rule:

```java

package com.company.arch;



import com.tngtech.archunit.core.importer.ClassFileImporter;

import org.junit.jupiter.api.Test;



import static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.noClasses;



class HexagonalArchitectureTest {

    @Test

    void domain_must_not_depend_on_frameworks_or_adapters() {

        var classes = new ClassFileImporter().importPackages("com.company.billing");



        noClasses()

                .that().resideInAPackage("..domain..")

                .should().dependOnClassesThat().resideInAnyPackage(

                        "org.springframework..",

                        "jakarta.persistence..",

                        "org.hibernate..",

                        "org.apache.kafka..",

                        "..adapter.."

                )

                .check(classes);

    }

}

```

---

## Что упускают на Middle, но обязаны знать на Senior

1. **Port — это не всегда технический интерфейс к БД.**

   Middle часто создаёт `UserRepositoryPort` на каждый repository. Senior проектирует port от потребности use case: `ReserveInventoryPort`, `ChargeCustomerPort`, `FindAvailableRoomsPort`. Port выражает intention core, а не структуру infrastructure.

2. **Input ports и output ports имеют разную природу.**

   Input port — что приложение предлагает внешнему миру. Output port — что приложению нужно от внешнего мира. Если их смешать, архитектура превращается в generic service layer.

3. **Hexagonal Architecture не обязана быть framework-free на 100%.**

   В Spring-проектах часто допустимо оставить `@Transactional` на application service. Senior умеет объяснить компромисс: это Spring leak, но он локальный и управляемый. Если нужна строгая чистота — transaction wrapper выносится наружу.

4. **JPA entities и domain entities — не одно и то же.**

   Можно использовать одну модель как компромисс, но это надо честно назвать компромиссом. В сложном домене persistence model часто отличается от domain model.

5. **Ports не должны быть слишком мелкими или слишком общими.**

   `SaveUserPort`, `UpdateUserPort`, `DeleteUserPort` часто просто повторяют CRUD. `ExternalSystemPort.execute()` слишком общий и убивает типизацию. Хороший порт связан с use case и business capability.

6. **Mapping — это цена архитектурной границы.**

   Если убрать mapping, внешние модели протекут внутрь. Если mapping раздувается, возможно границы выбраны неверно или DTO слишком похожи на БД.

7. **Architecture fitness functions обязательны.**

   Без ArchUnit, Spring Modulith tests или package boundary checks команда через 3 месяца начнёт импортировать adapter из application «пока быстро надо».

8. **Hexagonal Architecture не решает distributed consistency.**

   Она помогает разместить [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]], [[08_Integration_Kafka_Redis/Saga Pattern|Saga Pattern]], retry и idempotency по границам, но не делает внешние API и брокеры атомарными с БД.

9. **Adapters — это место для технической политики.**

   Retry, timeout, circuit breaker, serialization, schema registry, SQL dialect, provider-specific errors — всё это должно жить в adapters, а не в domain.

10. **Гексагональная архитектура может ухудшить код.**

   Для простого CRUD она даст лишние интерфейсы, мапперы и тесты без отдачи. Senior должен уметь сказать «здесь не нужно».

---

## Типичные ошибки и антипаттерны

### 1. Порт как копия repository

Плохо:

```java

package com.company.order.application.port.out;



import com.company.order.domain.Order;

import java.util.List;



public interface OrderRepositoryPort {

    Order save(Order order);

    Order findById(String id);

    List<Order> findAll();

    void deleteById(String id);

}

```

Почему плохо: port повторяет CRUD API persistence layer. Use case начинает мыслить таблицей, а не бизнес-операцией.

Лучше:

```java

package com.company.order.application.port.out;



import com.company.order.domain.Order;

import java.util.Optional;



public interface LoadOrderPort {

    Optional<Order> loadForCheckout(String orderId);

}

```

```java

package com.company.order.application.port.out;



import com.company.order.domain.Order;



public interface SaveOrderPort {

    void save(Order order);

}

```

### 2. Domain зависит от JPA

Плохо:

```java

package com.company.order.domain;



import jakarta.persistence.Entity;

import jakarta.persistence.Id;



@Entity

public class Order {

    @Id

    private String id;

    private String status;

}

```

Почему плохо: domain теперь зависит от persistence mapping, lazy loading, proxy requirements, no-arg constructors, mutable fields и ORM lifecycle.

Лучше для строгой границы:

```java

package com.company.order.domain;



public class Order {

    private final String id;

    private OrderStatus status;



    public Order(String id, OrderStatus status) {

        if (id == null || id.isBlank()) {

            throw new IllegalArgumentException("id is required");

        }

        this.id = id;

        this.status = status;

    }



    public void confirm() {

        if (status != OrderStatus.PAID) {

            throw new IllegalStateException("only paid order can be confirmed");

        }

        status = OrderStatus.CONFIRMED;

    }

}

```

JPA entity остаётся в adapter:

```java

package com.company.order.adapter.out.persistence;



import jakarta.persistence.Entity;

import jakarta.persistence.Id;

import jakarta.persistence.Table;



@Entity

@Table(name = "orders")

class OrderJpaEntity {

    @Id

    String id;

    String status;

}

```

### 3. Use case возвращает HTTP response

Плохо:

```java

package com.company.order.application.service;



import org.springframework.http.ResponseEntity;



public class ConfirmOrderService {

    public ResponseEntity<String> confirm(String orderId) {

        return ResponseEntity.ok("confirmed");

    }

}

```

Почему плохо: application core знает про HTTP. Kafka/CLI/batch adapter больше не может нормально переиспользовать use case.

Лучше:

```java

package com.company.order.application.port.in;



public interface ConfirmOrderUseCase {

    ConfirmOrderResult confirm(String orderId);



    record ConfirmOrderResult(String orderId, String status) {

    }

}

```

### 4. Adapter тащит business rules наружу

Плохо:

```java

package com.company.order.adapter.in.web;



import org.springframework.web.bind.annotation.PostMapping;

import org.springframework.web.bind.annotation.RestController;



@RestController

class OrderController {

    @PostMapping("/orders/confirm")

    String confirm(String status, boolean paid) {

        if (!paid || !"CREATED".equals(status)) {

            throw new IllegalStateException("cannot confirm");

        }

        return "ok";

    }

}

```

Почему плохо: бизнес-правило находится в REST adapter. Kafka command или batch job его обойдут.

Лучше: adapter валидирует транспортный формат, а бизнес-правило живёт в domain/use case.

### 5. Один огромный application service

Плохо:

```java

package com.company.order.application.service;



public class OrderApplicationService {

    public void create() {}

    public void pay() {}

    public void cancel() {}

    public void ship() {}

    public void refund() {}

    public void expire() {}

    public void reconcile() {}

}

```

Почему плохо: технически это похоже на hexagonal, но фактически это procedural god service. Use case boundaries не видны.

Лучше: группировать по cohesive бизнес-сценариям или явно выделять use cases.

### 6. Mock everything вместо fake ports

Плохо:

```java

package com.company.order.application.service;



import org.junit.jupiter.api.Test;

import org.mockito.Mockito;



class ConfirmOrderServiceTest {

    @Test

    void confirmsOrder() {

        var load = Mockito.mock(LoadOrderPort.class);

        var save = Mockito.mock(SaveOrderPort.class);

        // test verifies internal calls, not behavior

    }

}

```

Почему плохо: тест фиксирует внутреннюю реализацию, а не observable behavior. При рефакторинге тесты ломаются без изменения бизнес-поведения.

Лучше для use case часто сделать fake adapter:

```java

package com.company.order.application.service;



import com.company.order.application.port.out.LoadOrderPort;

import com.company.order.application.port.out.SaveOrderPort;

import com.company.order.domain.Order;

import java.util.HashMap;

import java.util.Map;

import java.util.Optional;



class InMemoryOrderStore implements LoadOrderPort, SaveOrderPort {

    private final Map<String, Order> orders = new HashMap<>();



    @Override

    public Optional<Order> loadForCheckout(String orderId) {

        return Optional.ofNullable(orders.get(orderId));

    }



    @Override

    public void save(Order order) {

        orders.put(order.id(), order);

    }

}

```

### 7. Adapter exception протекает в domain

Плохо:

```java

package com.company.payment.application.service;



import feign.FeignException;



public class PaymentService {

    void pay() {

        try {

            // call output port

        } catch (FeignException e) {

            throw e;

        }

    }

}

```

Почему плохо: application layer знает про Feign. Замена HTTP client ломает core.

Лучше: adapter маппит technical exception в application/domain error.

```java

package com.company.payment.application.port.out;



public class PaymentProviderUnavailableException extends RuntimeException {

    public PaymentProviderUnavailableException(String message, Throwable cause) {

        super(message, cause);

    }

}

```

---

## Практика руками

1. **Перепиши CRUD service в ports/adapters.**

   Возьми простой `OrderService` с `JpaRepository` и `RestController`. Выдели `CreateOrderUseCase`, `LoadOrderPort`, `SaveOrderPort`, REST adapter и persistence adapter. Проверяемый результат: application service не импортирует `JpaRepository` и HTTP classes.

2. **Сделай use case test без Spring.**

   Напиши тест на `ConfirmOrderService` с fake `LoadOrderPort`/`SaveOrderPort`. Проверяемый результат: тест запускается без `@SpringBootTest`, без DB, без mock Spring context.

3. **Добавь outbound HTTP adapter.**

   Создай `FraudCheckPort` и adapter через `RestClient` или `WebClient`. Проверяемый результат: use case знает только `FraudCheckPort`, а timeout/retry/error mapping находится в adapter.

4. **Проверь архитектуру через ArchUnit.**

   Добавь правило: `domain` не зависит от `adapter`, `application` не зависит от `adapter.out.persistence`, `adapter` может зависеть от `application`. Проверяемый результат: тест падает при неправильном import.

5. **Раздели JPA entity и domain entity.**

   Сделай отдельные классы `Order` и `OrderJpaEntity`, mapper внутри persistence adapter. Проверяемый результат: domain можно тестировать без Hibernate annotations.

6. **Сделай inbound adapter для Kafka к тому же use case.**

   Один и тот же `ConfirmOrderUseCase` должен вызываться из REST controller и Kafka listener. Проверяемый результат: бизнес-логика не дублируется в adapters.

7. **Проверь transaction boundary.**

   Поставь `@Transactional` на use case и включи TRACE logs для Spring transactions. Проверяемый результат: transaction открывается на application service, а не внутри repository adapter.

8. **Встрой Outbox как output port.**

   Добавь `StoreOutboxEventPort` и persistence adapter, который сохраняет event в outbox table в той же transaction. Проверяемый результат: use case не использует `KafkaTemplate` напрямую.

---

## Interview questions

1. Что такое Hexagonal Architecture и почему её ещё называют Ports and Adapters?

2. Чем input port отличается от output port?

3. Что такое inbound adapter и outbound adapter? Приведи примеры из Spring Boot приложения.

4. Почему domain/application layer не должен зависеть от JPA entity, REST DTO и Kafka message schema?

5. Где в hexagonal architecture должен находиться `@Transactional`?

6. Как протестировать use case без Spring context и БД?

7. Чем Hexagonal Architecture отличается от обычной layered architecture?

8. Чем Hexagonal Architecture отличается от [[10_Architecture/Clean Architecture|Clean Architecture]]?

9. Когда не стоит применять Hexagonal Architecture?

10. Почему порт не должен быть просто копией repository?

11. Можно ли использовать Spring annotations в application layer и всё ещё считать архитектуру hexagonal?

12. Что делать, если один use case должен работать и из REST, и из Kafka?

13. Как организовать mapping между HTTP DTO, command, domain object и JPA entity?

14. Где должны жить retry, timeout, circuit breaker и provider-specific error mapping?

15. Как обеспечить, что через 6 месяцев команда не нарушит dependency direction?

---

## Follow-up questions — 50 штук

1. Почему Cockburn говорил именно про «ports and adapters», а не про «layers»?

2. Почему количество сторон у hexagon не имеет архитектурного смысла?

3. Что является port-ом: Java interface, protocol, use case contract или всё сразу?

4. Может ли port быть не Java interface, а, например, abstract class или record-based contract?

5. Когда input port лучше делать отдельным интерфейсом, а когда достаточно public use case class?

6. Нужно ли делать port на каждый repository method?

7. Как отличить business port от технической абстракции?

8. Почему `PaymentGatewayPort.authorize()` лучше, чем `HttpClientPort.post()`?

9. Что плохого в `GenericPersistencePort<T>`?

10. Как ports/adapters помогают заменить PostgreSQL на MongoDB?

11. Почему замена БД почти никогда не бывает бесплатной даже при hexagonal architecture?

12. Что произойдёт, если REST DTO попадёт в application service?

13. Что произойдёт, если JPA entity попадёт в domain?

14. Что хуже: Spring annotation в application layer или Hibernate annotation в domain?

15. Какой компромисс ты бы допустил в небольшом Spring Boot сервисе?

16. Как сделать domain model immutable, если persistence adapter использует JPA?

17. Как не утонуть в mapper-ах?

18. Где держать validation: controller, command, use case, domain или adapter?

19. Чем transport validation отличается от business validation?

20. Как должен выглядеть error mapping из domain exception в HTTP 400/409/422?

21. Где должен жить `ProblemDetail` в Spring application?

22. Почему Kafka message schema не должна быть domain event class напрямую?

23. Как связать hexagonal architecture и [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]]?

24. Где должен находиться outbox relay: внутри core или adapter?

25. Как протестировать outbound adapter к PostgreSQL?

26. Как протестировать outbound adapter к внешнему HTTP API?

27. Как протестировать inbound Kafka adapter?

28. Почему `@SpringBootTest` для каждого use case — плохой сигнал?

29. Чем fake adapter лучше mock-а в use case tests?

30. Когда mock всё-таки нормален?

31. Как ArchUnit помогает удерживать hexagonal boundaries?

32. Как Spring Modulith может заменить часть ручных architecture tests?

33. Как разрезать packages в modular monolith?

34. Что делать, если два bounded contexts хотят использовать один output port?

35. Может ли один adapter реализовывать несколько ports?

36. Может ли один port иметь несколько adapters?

37. Как выбрать adapter runtime: real, fake, stub, in-memory?

38. Как подключить feature flag к выбору adapter-а?

39. Где должна жить idempotency: adapter, use case или domain?

40. Где должен жить rate limiting?

41. Где должен жить caching?

42. Почему cache-aside часто является outbound adapter concern?

43. Как hexagonal architecture помогает при migration с REST на gRPC?

44. Как она помогает при migration с direct Kafka publish на outbox?

45. Как она мешает performance hot path?

46. Что делать, если mapping стал занимать больше кода, чем бизнес-логика?

47. Как понять, что архитектура стала overengineered?

48. Как объяснить hexagonal architecture junior-разработчику без картинок?

49. Как защищать архитектуру на code review без бюрократии?

50. Какой минимальный набор правил ты бы ввёл в новой команде?

---

## Шпаргалка на 30 секунд

- Hexagonal = core в центре, внешний мир через ports/adapters.

- Input port вызывается inbound adapter-ом: REST, Kafka, scheduler, CLI.

- Output port реализуется outbound adapter-ом: DB, HTTP API, broker, Redis, S3.

- Зависимости направлены внутрь: adapters → application/domain, но не наоборот.

- Domain не должен знать про Spring MVC, JPA, Kafka, HTTP DTO и provider SDK.

- `@Transactional` на use case — практичный Spring-компромисс, но границу надо понимать.

- Главные риски: overengineering, CRUD ports, протекание entities/DTO, God Service, отсутствие ArchUnit/Spring Modulith checks.

- Проверка: use case можно тестировать без Spring, DB и network.

---

## Что почитать дальше

1. [Alistair Cockburn — Hexagonal Architecture](https://alistair.cockburn.us/hexagonal-architecture) — оригинальный текст Ports & Adapters; нужен, чтобы не учить паттерн по пересказам.

2. [Alistair Cockburn — What is a port?](https://alistaircockburn.com/Articles) — полезно для уточнения, что port не сводится к «любой Java interface».

3. [Martin Fowler — Badri on Hexagonal Rails](https://martinfowler.com/articles/badri-hexagonal/) — хороший разбор отличия layered dependencies от hexagonal dependencies.

4. [Spring Modulith Reference](https://docs.spring.io/spring-modulith/reference/index.html) — как проверять модульные границы в Spring Boot приложении, близко к практическому применению hexagonal в modular monolith.

5. [ArchUnit User Guide](https://www.archunit.org/userguide/html/000_Index.html) — как автоматизировать проверку dependency rules и не надеяться только на code review.

6. [Baeldung — Hexagonal Architecture, DDD, and Spring](https://www.baeldung.com/hexagonal-architecture-ddd-spring) — практический Spring-пример, нормален как старт, но не заменяет первоисточник.

7. [HappyCoders — Hexagonal Architecture in Java](https://www.happycoders.eu/software-craftsmanship/hexagonal-architecture-java/) — сильный пошаговый Java-разбор с акцентом на тестируемость и enforcement.

8. [Foojay — Ports and Adapters in Java: Keeping Your Core Clean](https://foojay.io/today/ports-and-adapters-in-java-keeping-your-core-clean/) — свежий Java-материал 2026 года про ports как intention core.

### Русские ресурсы

1. [Хабр — Гексагональная Архитектура и Spring Boot](https://habr.com/ru/articles/795127/) — короткий русский опыт применения в Spring Boot микросервисе.

2. [Хабр / OTUS — Гексагональная архитектура со Spring Boot](https://habr.com/ru/companies/otus/articles/777260/) — практический пример с бизнес-логикой и adapters.

3. [YouTube — Alistair Cockburn: Hexagonal Architecture](https://www.youtube.com/watch?v=k0ykTxw7s0Y) — первоисточник в видеоформате от автора подхода.

4. [YouTube — The Hexagonal / Ports & Adapters Architecture, Alistair Cockburn](https://www.youtube.com/watch?v=ChUlRa0xsWo) — длинный доклад, полезен для понимания исходной мотивации.

5. [YouTube — Hexagonal Architecture, Java/Spring Boot, Ports & Adapters](https://www.youtube.com/watch?v=M-4PnUn_SPA) — практическое направление для поиска Java/Spring implementation examples.

---

## Недостающие смежные темы

- Spring Modulith — нужен для проверки модульных границ и событий внутри modular monolith.

- ArchUnit Architecture Tests — отдельная заметка нужна, потому что без enforcement hexagonal boundaries быстро деградируют.

- Ports and Adapters Testing — отдельный фокус на fakes, adapter tests, contract tests и test pyramid.

- DTO Mapping Strategy — как не утонуть в MapStruct/manual mapping и где маппить ошибки.

- Application Service vs Domain Service — частый Senior follow-up рядом с DDD и Hexagonal.

- Repository Pattern — надо отдельно отличать DDD repository от Spring Data repository и output port.

- Spring Modulith Events — полезно рядом с Outbox, domain events и модульными монолитами.
