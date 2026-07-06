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

  - "[[09_System_Design/API Design|API Design]]"

  - "[[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]]"

  - "[[08_Integration_Kafka_Redis/Saga Pattern|Saga Pattern]]"

  - "[[08_Integration_Kafka_Redis/Kafka Master Map|Kafka Master Map]]"

  - "[[07_Databases/Database Master Map|Database Master Map]]"

  - "[[09_System_Design/SQL vs NoSQL Choice|SQL vs NoSQL Choice]]"

  - "Spring Modulith"

  - "Microservices Decomposition"

---

# Bounded Context

## TL;DR

Bounded Context — это явная граница, внутри которой одна доменная модель и один ubiquitous language имеют точный смысл. Один и тот же термин может означать разные вещи в разных контекстах: `Customer` в Billing, Support и CRM — не обязан быть одной Java-сущностью и одной таблицей.

На Senior-уровне важно не просто сказать «разделяем систему на микросервисы», а показать: где проходит языковая и ownership-граница, какие данные принадлежат контексту, как контексты интегрируются и как мы предотвращаем протекание моделей друг в друга.

Версия в этой заметке: Java 21+, Spring Boot 3.x/4.x, modular monolith / microservices, PostgreSQL/Kafka/REST/gRPC, DDD strategic design в production-системах.

---

## Mental model

Представь международный аэропорт.

В аэропорту есть разные службы: регистрация, пограничный контроль, багаж, безопасность, посадка, авиакомпания, таможня. Все говорят про «пассажира», но смысл разный:

- для регистрации пассажир — это билет, место, багаж, статус check-in;

- для пограничников — паспорт, виза, право въезда;

- для безопасности — риск, запрещённые предметы, досмотр;

- для авиакомпании — loyalty status, тариф, upgrades;

- для багажной службы — бирка, вес, маршрут чемодана.

Если заставить все службы использовать одну огромную карточку `Passenger`, получится бюрократический монстр: каждая служба будет видеть лишние поля, зависеть от чужих правил и ломаться при изменениях соседей.

Bounded Context — это кабинет службы с собственными терминами, правилами, данными и ответственностью. Между кабинетами ходят не внутренние папки, а официальные документы: boarding pass, baggage tag, passport check result, event или API contract.

> [!warning] Где метафора ломается как реальная система

> - Если служба безопасности напрямую редактирует базу регистрации, граница уничтожена. В коде это прямой доступ одного контекста к repository/entity другого.

> - Если все службы используют один «универсальный документ пассажира», любое изменение поля становится cross-team incident. В коде это `CommonCustomerDto`/`SharedDomainModel`.

> - Если нет официального перевода между документами, люди начинают интерпретировать данные по-разному. В системе это отсутствие anti-corruption layer и contract tests.

> - Если каждый кабинет стал отдельным зданием с охраной, но людей мало, аэропорт стал медленным. В системе это premature microservices вместо modular monolith.

---

## Как это работает внутри

Bounded Context находится в strategic DDD, а не в tactical DDD. Он отвечает не на вопрос «как написать Entity», а на вопрос «где заканчивается одна модель и начинается другая».

> [!info] Ключевая формула

> Bounded Context = language boundary + model boundary + ownership boundary + integration boundary. Если есть только пакет в коде, но нет отдельного языка, правил и ownership — это не полноценный bounded context.

### Карта темы

```mermaid
mindmap
  root((Bounded Context))
    Core idea
      Boundary around a domain model
      Language is valid inside boundary
      Model is not universal
      Same concept can differ by context
      Context protects business invariants

    Discovery
      Event storming
        Domain events
        Commands
        Actors
        Policies
        External systems
      Domain language analysis
        Ambiguous terms
        Conflicting rules
        Different lifecycles
      Business capabilities
        What business does
        Stable capability boundaries
      Data ownership analysis
        Who owns data
        Who can change data
        Who consumes data
      Team topology
        Ownership
        Communication paths
        Cognitive load

    Boundary signals
      Different language
      Different rules
      Different lifecycle
      Different users
      Different scaling needs
      Different compliance needs
      Different release cadence
      Different data ownership

    Context map
      Upstream context
        Provides model
        Publishes API
        Publishes events
      Downstream context
        Consumes model
        Translates data
        Protects local rules
      Relationship patterns
        Partnership
        Shared Kernel
        Customer Supplier
        Conformist
        Anti-Corruption Layer
        Open Host Service
        Published Language
        Separate Ways

    Integration
      Synchronous API
        REST
        gRPC
        Request response
      Asynchronous events
        Domain events
        Integration events
        Outbox
      Data integration
        Avoid shared DB
        Avoid direct table reads
        Use read models carefully
      Translation
        DTO mapping
        ACL
        Canonical model caution
      Consistency
        Local ACID
        Eventual consistency
        Saga
        Compensation

    Java implementation
      Modular monolith first
        Package by context
        Explicit module API
        No internal leakage
      Spring Modulith
        Module boundaries
        Application events
        Module tests
      Microservices later
        Split only when boundary is proven
        Independent deployment
        Independent database
      Persistence
        Repository per context
        Private schema
        No shared entity
      Testing
        ArchUnit
        Contract tests
        Integration tests
        Testcontainers

    Design rules
      Do not share entities
      Do not expose persistence model
      Do not join across contexts
      Do not create global DTOs
      Do not centralize all logic
      Prefer explicit translation
      Keep invariants local
      Split by domain not by technical layer

    Failure modes
      Big ball of mud
      God service
      Distributed monolith
      Shared database
      Shared entity model
      Leaky abstractions
      Chatty services
      Unclear ownership
      Event schema breaking changes
      Over-splitting too early
```

### 1. Сначала ищут язык, а не сервисы

Нормальная декомпозиция начинается с языка бизнеса. Если разные люди используют один термин по-разному, это сильный сигнал на разные bounded contexts.

Пример в e-commerce:

| Термин  | Контекст    | Значение                                                           |
| ------- | ----------- | ------------------------------------------------------------------ |
| `Order` | Checkout    | Черновик покупки, который можно менять до оплаты                   |
| `Order` | Payment     | Финансовое обязательство, связанное с authorization/capture/refund |
| `Order` | Fulfillment | Задание на сборку, упаковку и доставку                             |
| `Order` | Support     | Объект обращения клиента и истории коммуникации                    |

Ошибка — сделать один `OrderEntity` на все случаи. На собесе Senior должен сказать: «скорее всего это разные модели, которые синхронизируются событиями или API, а не одна общая сущность».

---

### 2. Потом определяют ownership данных

Контекст должен владеть своими данными. Владение означает не «таблица физически лежит в отдельной БД», а «только этот контекст имеет право менять модель и данные по своим правилам».

| Вопрос                     | Хороший ответ                   | Плохой сигнал               |
| -------------------------- | ------------------------------- | --------------------------- |
| Кто меняет данные?         | Один owning context             | Любой сервис пишет напрямую |
| Кто определяет инварианты? | Команда/модель контекста        | Общие DTO и shared entity   |
| Как другие читают данные?  | API, event, read model, replica | SQL join в чужие таблицы    |
| Как другие меняют данные?  | Command/API в owning context    | Direct repository call      |
| Как меняется schema?       | Через owning team и migrations  | Общая БД без владельца      |

> [!danger] Senior-красный флаг

> Если два сервиса пишут в одну таблицу, это почти всегда не bounded contexts, а distributed monolith с сетевыми задержками.

---

### 3. Выбирают тип отношений между контекстами

Bounded Context не живёт в вакууме. Его нужно поставить на context map: кто upstream, кто downstream, кто задаёт contract, кто вынужден подстраиваться.

| Pattern               | Смысл                                         | Когда нормально                        | Риск                                     |
| --------------------- | --------------------------------------------- | -------------------------------------- | ---------------------------------------- |
| Partnership           | Команды совместно эволюционируют контракт     | Равные команды, общий бизнес-результат | Нужна высокая дисциплина синхронизации   |
| Shared Kernel         | Маленькая общая часть модели                  | Очень стабильный shared core           | Разрастается в shared domain model       |
| Customer/Supplier     | Upstream поставляет возможности downstream    | Есть договорённость по roadmap/SLA     | Supplier игнорирует потребителя          |
| Conformist            | Downstream принимает модель upstream как есть | Upstream внешний/сильный               | Downstream загрязняется чужими терминами |
| Anti-Corruption Layer | Downstream переводит чужую модель в свою      | Legacy/external systems                | ACL становится большой и сложной         |
| Open Host Service     | Upstream публикует стабильный API             | Много consumers                        | Нужно версионирование и governance       |
| Published Language    | Общий формат обмена                           | Events/API schemas                     | Схема может стать скрытой общей моделью  |
| Separate Ways         | Контексты не интегрируются                    | Нет реальной бизнес-связи              | Дублирование может быть осознанной ценой |

---

### 4. Интеграция идёт через translation, а не через shared domain

Если Billing получает событие из Checkout, он не обязан хранить checkout-овский `Order`. Он переводит событие в свой язык: `PaymentIntent`, `Invoice`, `Charge`, `Refund`.

```mermaid

flowchart LR

  Checkout[Checkout Context] -->|OrderPlaced event| ACL[Billing Anti-Corruption Layer]

  ACL --> Billing[Billing Context]

  Billing -->|PaymentAuthorized event| Checkout

```

Java-идея ACL на уровне кода:

```java

package billing.integration.checkout;



import billing.domain.InvoiceDraft;

import java.math.BigDecimal;

import java.util.UUID;



public final class CheckoutOrderTranslator {

    public InvoiceDraft toInvoiceDraft(CheckoutOrderPlaced event) {

        return new InvoiceDraft(

                UUID.fromString(event.orderId()),

                new BigDecimal(event.totalAmount()),

                event.currency()

        );

    }

}



record CheckoutOrderPlaced(String orderId, String totalAmount, String currency) {

}

```

Важный момент: `CheckoutOrderPlaced` — это integration model, не domain entity Billing. Его можно держать в adapter/integration package, но не тащить внутрь domain model.

---

### 5. Реализация не обязана быть микросервисом

Bounded Context — логическая архитектурная граница. Микросервис — deployment boundary. Они часто совпадают, но не обязаны.

| Вариант          | Когда выбирать                                        | Плюсы                                   | Минусы                          |
| ---------------- | ----------------------------------------------------- | --------------------------------------- | ------------------------------- |
| Modular monolith | Команда небольшая, domain ещё меняется                | Простые транзакции, быстрый refactoring | Нужны жёсткие module boundaries |
| Microservices    | Разные команды, разные scaling/security/release needs | Независимый deploy/ownership            | Distributed systems complexity  |
| Hybrid           | Есть зрелые контексты и общий core                    | Баланс скорости и автономности          | Нужен governance                |

> [!tip] Практическое правило

> Сначала выдели bounded contexts в модульном монолите, закрепи границы тестами, только потом выноси самые стабильные/нагруженные/автономные контексты в отдельные сервисы.

---

### 6. В Java границы нужно проверять автоматически

Package naming само по себе не защищает. Нужны tests и архитектурные правила.

Пример структуры:

```text

com.company.shop

  checkout

    domain

    application

    adapters

  billing

    domain

    application

    adapters

  fulfillment

    domain

    application

    adapters

```

ArchUnit-test, который запрещает прямую зависимость Billing domain от Checkout domain:

```java

package com.company.shop.arch;



import com.tngtech.archunit.core.importer.ClassFileImporter;

import com.tngtech.archunit.lang.ArchRule;

import org.junit.jupiter.api.Test;



import static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.noClasses;



class BoundedContextRulesTest {



    @Test

    void billingDomainMustNotDependOnCheckoutDomain() {

        var classes = new ClassFileImporter().importPackages("com.company.shop");



        ArchRule rule = noClasses()

                .that().resideInAPackage("..billing.domain..")

                .should().dependOnClassesThat()

                .resideInAPackage("..checkout.domain..");



        rule.check(classes);

    }

}

```

> [!example] Что разрешить

> `billing.adapters.checkout` может знать про integration DTO Checkout, потому что это adapter/ACL. Но `billing.domain` не должен знать про `checkout.domain.Order`.

---

## Senior answer (30-60 секунд на собесе)

Bounded Context — это явная граница в DDD, внутри которой определённая доменная модель и ubiquitous language имеют однозначный смысл. Он нужен в production, чтобы разные части большой системы могли развиваться независимо, не смешивая термины, инварианты, данные и ownership.

Под капотом это обычно выражается через отдельные модули или сервисы, собственные domain models, owned data, API/events contracts и translation layer между контекстами. Самая частая поломка — сделать общую `Customer`/`Order` entity и шарить её между командами, из-за чего изменение одного контекста ломает остальные.

Trade-off: bounded contexts снижают когнитивную и организационную связанность, но добавляют integration cost, duplication и необходимость contract governance. Не стоит нарезать bounded contexts механически по CRUD-таблицам или сразу превращать каждый контекст в микросервис, если команда и domain ещё не готовы.

---

## Production case

Симптом: команда развивала marketplace-платформу. В начале был один `OrderService` и одна таблица `orders`. Потом появились отдельные команды Checkout, Payment, Fulfillment и Support. Формально сделали микросервисы, но все продолжали читать и писать `orders` напрямую.

Через полгода начались проблемы:

- Payment добавил статус `AUTHORIZED`, который Fulfillment воспринял как «можно отгружать»;

- Support вручную менял `delivery_status`, ломая state machine Fulfillment;

- Checkout удалил nullable-поле, которое использовал fraud-check batch;

- миграции стали невозможны без синхронизации 5 команд;

- инциденты расследовали по 4 часа, потому что не было понятно, кто изменил заказ.

Гипотезы:

1. Нужны дополнительные DB constraints.

2. Нужен единый enum статусов.

3. Нужна новая orchestration-service.

4. Проблема не техническая, а в смешении моделей и ownership.

Как проверяли:

- построили карту всех writers/readers таблицы `orders`;

- выписали термины `Order`, `Status`, `Paid`, `Shipped`, `Cancelled` по командам;

- провели event storming с продуктом, support, logistics и finance;

- посмотрели production incidents по изменениям order state;

- построили context map и ownership table.

Root cause: `Order` был не одной моделью, а четырьмя разными моделями под одним названием. Команды развернули distributed monolith: сервисы разные, модель и БД общие.

Фикс:

1. Разделили языки:

   - Checkout: `Cart`, `CheckoutSession`, `PlacedOrder`;

   - Payment: `PaymentIntent`, `Authorization`, `Capture`, `Refund`;

   - Fulfillment: `ShipmentOrder`, `PickList`, `DeliveryTask`;

   - Support: `Case`, `CustomerTimeline`, `Compensation`.

2. Запретили прямые записи в чужие таблицы.

3. Ввели events: `OrderPlaced`, `PaymentAuthorized`, `PaymentCaptured`, `ShipmentRequested`, `ShipmentDelivered`.

4. Добавили ACL/translators между integration events и внутренними models.

5. Для миграции использовали strangler-подход: новые флоу шли через новые контексты, старые endpoints постепенно закрывались.

6. Добавили contract tests на события и API.

7. Добавили ArchUnit rules для модульного монолита там, где сервис ещё не был вынесен.

Результат: меньше cross-team блокировок, проще миграции, меньше инцидентов из-за статусов. Цена: появились duplicate read models, eventual consistency и необходимость мониторить event flow.

---

## Что упускают на Middle, но обязаны знать на Senior

1. Bounded Context не равен микросервису. Это semantic/model boundary. Он может жить внутри modular monolith, отдельного сервиса или даже внутри legacy-системы как постепенно выделяемая область.

2. Subdomain и bounded context — разные вещи. Subdomain — область бизнеса/problem space. Bounded context — граница модели/solution space. Один subdomain может иметь несколько contexts, и один context может покрывать часть subdomain.

3. Дублирование моделей между контекстами нормально. Плохо не дублирование, а неуправляемое shared mutable model. `Customer` в Billing и `CustomerProfile` в CRM могут хранить часть одинаковых данных, но с разными правилами.

4. Интеграция требует explicit translation. Если downstream принимает upstream-модель без перевода, это либо Conformist pattern, либо случайное загрязнение модели. Senior должен назвать pattern и trade-off.

5. Границы должны иметь tests/governance. Без ArchUnit, contract tests, schema compatibility и ownership rules bounded context быстро превращается в папку с красивым названием.

6. Сильная консистентность через границы — дорого. Если инвариант требует ACID внутри одного transaction boundary, возможно, это один context/aggregate. Если контексты реально разные, нужны Saga/Outbox/idempotency/eventual consistency.

7. Context map важнее списка сервисов. Senior показывает отношения: upstream/downstream, published language, ACL, shared kernel, customer-supplier. Просто нарезать `user-service`, `order-service`, `payment-service` — недостаточно.

---

## Типичные ошибки и антипаттерны

### 1. Shared domain entity между контекстами

Плохо:

```java

package shared.domain;



import java.math.BigDecimal;

import java.time.Instant;



public class Order {

    public Long id;

    public String checkoutStatus;

    public String paymentStatus;

    public String shipmentStatus;

    public String supportStatus;

    public BigDecimal total;

    public Instant createdAt;

}

```

Почему ломается: это не domain model, а общая свалка состояний. Любая команда может добавить поле, изменить enum или начать использовать чужой статус.

Лучше: отдельные модели по контекстам и translation на границе.

```java

package payment.domain;



import java.math.BigDecimal;

import java.util.UUID;



public record PaymentIntent(UUID orderId, BigDecimal amount, String currency) {

    public PaymentIntent {

        if (amount.signum() <= 0) {

            throw new IllegalArgumentException("amount must be positive");

        }

    }

}

```

---

### 2. Общий DTO как скрытая общая модель

Плохо:

```java

package common.dto;



public record CustomerDto(

        String id,

        String email,

        String phone,

        String kycStatus,

        String loyaltyLevel,

        String riskScore

) {

}

```

Почему ломается: DTO начинает обслуживать все контексты сразу. Поля становятся nullable, смысл размывается, consumers зависят от чужих деталей.

Лучше: API-specific DTO или event-specific schema.

```java

package billing.integration.crm;



public record CustomerBillingSnapshot(

        String customerId,

        String billingEmail,

        String taxRegion

) {

}

```

---

### 3. Direct repository call в чужой контекст

Плохо:

```java

package fulfillment.application;



import checkout.domain.OrderRepository;



public class ShipmentService {

    private final OrderRepository orderRepository;



    public ShipmentService(OrderRepository orderRepository) {

        this.orderRepository = orderRepository;

    }



    public void ship(long orderId) {

        var order = orderRepository.findById(orderId).orElseThrow();

        order.markAsShipped();

    }

}

```

Почему ломается: Fulfillment теперь знает checkout domain и может нарушать его инварианты.

Лучше: Fulfillment принимает команду/событие в своём языке.

```java

package fulfillment.application;



import fulfillment.domain.ShipmentOrder;

import fulfillment.domain.ShipmentRepository;



public class ShipmentService {

    private final ShipmentRepository shipmentRepository;



    public ShipmentService(ShipmentRepository shipmentRepository) {

        this.shipmentRepository = shipmentRepository;

    }



    public void requestShipment(ShipmentRequested command) {

        shipmentRepository.save(ShipmentOrder.from(command));

    }

}



record ShipmentRequested(String orderId, String addressId) {

}

```

---

### 4. Нарезка по техническим слоям вместо домена

Плохо:

```text

user-service

order-service

payment-service

notification-service

report-service

```

Сам список не всегда плохой. Плохо, если эти сервисы соответствуют таблицам или CRUD-экранам, а не бизнес-capabilities.

Правильнее сначала спросить:

- какие решения принимает этот контекст;

- какие инварианты он защищает;

- какой язык у команды;

- кто владеет данными;

- какие события публикует;

- кто consumers;

- что можно менять независимо.

---

### 5. Попытка сделать shared kernel слишком большим

Плохо:

```text

shared-kernel

  Customer

  Order

  Money

  Address

  Product

  DiscountPolicy

  OrderStatus

  PaymentStatus

```

Почему ломается: shared kernel должен быть маленьким и стабильным. Если туда попадает бизнес-логика, все контексты снова связаны.

Нормальный shared kernel:

```text

shared-kernel

  Money

  CurrencyCode

  CountryCode

  BusinessId

```

Даже это нужно делать осторожно. Иногда лучше продублировать `Money`, чем построить зависимость всех команд от одной shared-библиотеки.

---

## Практика руками

1. Возьми систему `e-commerce` и выпиши 20 терминов: `Order`, `Customer`, `Payment`, `Refund`, `Shipment`, `Invoice`, `Product`, `Discount`. Для каждого термина укажи минимум 2 разных значения в разных контекстах. Проверяемый результат: таблица language conflicts.

2. Построй context map для marketplace: Checkout, Billing, Fulfillment, Catalog, Support, Fraud. Укажи upstream/downstream и pattern отношений. Проверяемый результат: Mermaid diagram + таблица relationship patterns.

3. Напиши ArchUnit test, который запрещает `..billing.domain..` зависеть от `..checkout.domain..`. Проверяемый результат: тест падает на нарушении и проходит после переноса зависимости в adapter.

4. Реализуй ACL translator из `OrderPlacedEvent` в `PaymentIntent`. Проверяемый результат: unit test на translation rules, включая currency/amount validation.

5. Возьми существующий монолит и найди 3 таблицы, в которые пишут несколько модулей. Проверяемый результат: ownership table `table -> writers -> proposed owning context -> migration step`.

6. Спроектируй миграцию shared table к owned context через expand/migrate/contract. Проверяемый результат: план из 5-7 шагов без downtime.

7. Напиши contract test для event schema между Checkout и Billing. Проверяемый результат: breaking change в событии ломает тест до деплоя.

---

## Interview questions

1. Что такое Bounded Context и какую проблему он решает?

2. Чем Bounded Context отличается от микросервиса?

3. Чем subdomain отличается от bounded context?

4. Что такое ubiquitous language и почему он ограничен контекстом?

5. Почему один термин `Order` может быть несколькими моделями?

6. Что такое context map?

7. Какие relationship patterns между контекстами ты знаешь?

8. Что такое Anti-Corruption Layer?

9. Когда Conformist pattern нормален, а когда опасен?

10. Почему Shared Kernel должен быть маленьким?

11. Почему shared domain model между сервисами — плохая идея?

12. Как понять, что граница контекста выбрана неправильно?

13. Что делать, если двум контекстам нужны одни и те же данные?

14. Когда дублирование данных между контекстами нормально?

15. Как bounded contexts связаны с ownership команд?

16. Как bounded context влияет на database design?

17. Может ли один bounded context быть реализован несколькими сервисами?

18. Может ли один сервис содержать несколько bounded contexts?

19. Что хуже: большой модульный монолит или 20 premature microservices?

20. Как бы ты выделял bounded contexts из legacy monolith?

21. Как защитить границы в Java-коде?

22. Как ArchUnit помогает bounded contexts?

23. Как Spring Modulith помогает модульным границам?

24. Какие events стоит публиковать между контекстами?

25. Чем domain event отличается от integration event?

26. Почему нельзя публиковать внутреннюю entity как event payload?

27. Где должен жить mapper/translator между контекстами?

28. Как проверить compatibility event schema?

29. Что делать с transaction boundary между контекстами?

30. Когда Saga лучше distributed transaction?

31. Как Outbox связан с bounded contexts?

32. Почему shared database между микросервисами разрушает bounded contexts?

33. Как проектировать read models для чужих данных?

34. Чем API composition отличается от shared reads?

35. Как избежать chatty calls между контекстами?

36. Как понять, что ACL стал слишком большим?

37. Где граница между Catalog и Pricing?

38. Где граница между Checkout и Payment?

39. Где граница между Billing и Accounting?

40. Где граница между User Profile и Identity?

41. Как OAuth/OIDC identity context связан с customer context?

42. Что будет, если Support напрямую меняет Payment status?

43. Как версионировать published language?

44. Как context map помогает на system design интервью?

45. Почему bounded contexts не стоит резать по CRUD screens?

46. Как event storming помогает найти boundaries?

47. Как Wardley mapping или Team Topologies помогают рядом с DDD?

48. Какие метрики показывают нарушение границ?

49. Как объяснить бизнесу цену неправильной границы?

50. Когда лучше сознательно не выделять bounded context отдельно?

---

## Дополнительные follow-up questions

> [!question] 50 вопросов, которыми обычно добивают Senior-кандидата

1. Если `Customer` нужен в Billing, Support и Marketing, где должна лежать основная запись?

2. Можно ли дать Billing read-only доступ к таблице CRM? Какие риски?

3. Если downstream хранит snapshot upstream-данных, кто отвечает за stale data?

4. Какой SLA нужен для event propagation между контекстами?

5. Что делать, если событие пришло раньше данных, на которые оно ссылается?

6. Как ACL должен обрабатывать неизвестную версию события?

7. Когда стоит использовать canonical data model?

8. Почему canonical data model часто превращается в enterprise-wide coupling?

9. Где должна жить валидация инварианта, который затрагивает два контекста?

10. Что делать, если бизнес требует сильную консистентность между Payment и Fulfillment?

11. Можно ли считать Kafka topic границей bounded context?

12. Может ли topic быть shared kernel?

13. Как определить owner для Kafka event schema?

14. Как менять event contract без breaking changes?

15. Почему `userId` в одном контексте может не быть тем же самым, что `customerId` в другом?

16. Где хранить mapping external id -> internal id?

17. Что делать, если legacy ERP диктует модель всем остальным?

18. Какой pattern это описывает: ERP upstream, все остальные подстраиваются?

19. Как избежать загрязнения domain model терминами ERP?

20. Когда ACL лучше заменить отдельным integration context?

21. Что такое Separate Ways и почему это не всегда плохо?

22. Как понять, что дублирование функциональности дешевле интеграции?

23. Какие признаки distributed monolith ты ищешь в архитектуре?

24. Почему synchronous REST между всеми контекстами может быть плохим?

25. Когда sync API лучше event-driven integration?

26. Как bounded context влияет на incident ownership?

27. Как сделать on-call понятнее через ownership contexts?

28. Как документация должна отражать context boundaries?

29. Что должно быть в ADR про выделение нового контекста?

30. Как оценить стоимость изменения границы через год?

31. Что делать, если два bounded contexts должны использовать один transactional outbox?

32. Может ли shared library содержать domain services?

33. Почему `common` package опасен?

34. Что можно держать в `common` безопасно?

35. Как тестировать отсутствие циклических зависимостей между contexts?

36. Как Spring package scanning может случайно разрушить boundaries?

37. Почему `@ComponentScan("com.company")` сам по себе не проблема, но требует discipline?

38. Как modules помогают ограничить bean visibility?

39. Как поступить, если Hibernate relation нужна на entity из другого context?

40. Почему cross-context JPA association почти всегда плохой сигнал?

41. Как заменить cross-context join в reporting use case?

42. Когда отдельный analytics/read model оправдан?

43. Как bounded contexts связаны с CQRS?

44. Может ли command side и query side быть разными contexts?

45. Почему плохая граница часто проявляется в naming conflicts?

46. Как проводить event storming без ухода в хаос?

47. Как выбрать между бизнес-capability и workflow-step boundary?

48. Как доказать, что новый bounded context окупится?

49. Как migration plan должен учитывать compatibility старых клиентов?

50. Как бы ты объяснил bounded context junior-разработчику за 2 минуты?

---

## Шпаргалка на 30 секунд

- Bounded Context = граница, где модель и язык имеют точный смысл.

- Это не обязательно микросервис; сначала можно modular monolith.

- `Order`/`Customer` в разных контекстах могут быть разными моделями.

- Не шарь domain entities; интегрируйся через API/events + translation layer.

- Context map показывает upstream/downstream и relationship patterns.

- Shared database/shared DTO/common domain model — главные убийцы границ.

- Senior обязан говорить про ownership, data boundaries, contracts, ACL, consistency и migration path.

---

## Что почитать дальше

1. [Martin Fowler — BoundedContext](https://martinfowler.com/bliki/BoundedContext.html) — короткое и точное объяснение bounded context как центрального strategic DDD pattern.

2. [Martin Fowler — DomainDrivenDesign](https://martinfowler.com/bliki/DomainDrivenDesign.html) — общий контекст DDD, включая strategic design и связь с aggregates/entities.

3. [Microsoft Azure Architecture — Use domain analysis to model microservices](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/domain-analysis) — практичный enterprise-взгляд на subdomains, bounded contexts и microservices boundaries.

4. [Context Mapper — Bounded Context](https://contextmapper.org/docs/bounded-context/) — формальная запись contexts и context maps, полезно для документации архитектуры.

5. [Context Mapper — Context Map](https://contextmapper.org/docs/context-map/) — relationship patterns между bounded contexts.

6. [Хабр — Декомпозиция систем по ограниченным контекстам DDD](https://habr.com/ru/articles/705846/) — хороший русскоязычный материал про выделение контекстов и поддоменов.

7. [Хабр — Связывая контексты](https://habr.com/ru/articles/892250/) — свежий русскоязычный разбор нарушений границ и интеграции контекстов.

8. [YouTube — Bounded Contexts, Eric Evans, DDD Europe 2020](https://www.youtube.com/watch?v=am-HXycfalo) — первоисточник уровня senior/architect, лучше смотреть после базового понимания.

9. [YouTube — The Art of Discovering Bounded Contexts, Nick Tune](https://www.youtube.com/watch?v=ez9GWESKG4I) — полезно для практики поиска boundaries, а не только определения термина.

10. [arXiv — Domain-Driven Design in Software Development: Systematic Literature Review](https://arxiv.org/abs/2310.01905) — академический обзор DDD, где выделены Bounded Context, Ubiquitous Language и Domain Events как ключевые элементы.

---

## Недостающие смежные темы

- Microservices Decomposition — как переходить от domain boundaries к deployment boundaries без distributed monolith.

- Spring Modulith — практический способ удерживать bounded contexts внутри Spring modular monolith.

- Domain Events — как публиковать бизнес-факты без протекания внутренней модели.

- Anti-Corruption Layer — отдельная заметка нужна, потому что ACL часто становится главным production-компонентом интеграции.

- Context Map Patterns — Partnership, Shared Kernel, Customer/Supplier, Conformist, ACL, Open Host Service лучше разобрать отдельно.

- Event Storming — основной workshop-инструмент для поиска терминов, событий, policies и boundaries.

- [[10_Architecture/Architecture Master Map|Architecture Decision Records]] — границы контекстов надо фиксировать как архитектурные решения, иначе они расползаются.

- Team Topologies — bounded contexts плохо живут без соответствующего team ownership.

- Data Ownership in Microservices — отдельная тема про shared DB, replicas, read models, reporting и ownership.

- Contract Testing — нужно для API/event boundaries между контекстами.
