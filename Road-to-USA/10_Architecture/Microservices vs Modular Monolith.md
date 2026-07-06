---
type: skill
area: Architecture
level: senior
status: repeat
current_score: 3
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

  - "[[10_Architecture/Hexagonal Architecture|Hexagonal Architecture]]"

  - "[[10_Architecture/Clean Architecture|Clean Architecture]]"

  - "[[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]]"

  - "[[08_Integration_Kafka_Redis/Saga Pattern|Saga Pattern]]"

  - "Spring Modulith"

  - "[[06_Spring_Enterprise/Spring Testing Strategy|Spring Testing Strategy]]"

  - "[[09_System_Design/API Design|API Design]]"

  - "[[08_Integration_Kafka_Redis/Kafka Master Map|Kafka Master Map]]"

---

# Microservices vs Modular Monolith

## TL;DR

Microservices — это не «архитектура для взрослых», а способ купить независимый deploy, независимое масштабирование и fault isolation ценой distributed systems complexity: network, contracts, observability, data consistency, DevOps и on-call.

Modular Monolith — это один deployable unit с жёсткими внутренними module boundaries. Для большинства Java/Spring продуктов это лучший старт: сначала доказать доменные границы внутри одного процесса, потом выносить только те модули, где есть реальная причина.

Версия в этой заметке: Java 21+, Spring Boot 3.x/4.x, Kubernetes, PostgreSQL/Kafka/Redis, 2026 год. Главная мысль: выбирают не «монолит или микросервисы», а границы ownership, deployability, data ownership и operational maturity.

---

## Mental model

Представь ресторанный бизнес.

Modular Monolith — это большой ресторан с отдельными цехами: кухня, бар, доставка, бухгалтерия, склад. Все работают в одном здании, используют один общий вход, одну электрику, одну кассу и один управляющий процесс. Но у каждого цеха есть свой начальник, зона ответственности, правила доступа и понятный интерфейс: кухня не лезет руками в бухгалтерские документы, доставка не меняет рецепты.

Microservices — это сеть отдельных заведений: кухня в одном здании, бар в другом, склад на отдельной площадке, доставка как отдельная компания. Каждый может открываться, закрываться, масштабироваться и менять процессы независимо. Но теперь появились курьеры между зданиями, договоры, задержки, потерянные накладные, разные графики работы и необходимость централизованно видеть, где застрял заказ.

> [!warning] Где метафора ломается как реальная система

> - Если все цеха в одном здании ходят в одну общую кладовку без правил, это не modular monolith, а distributed mud inside one process.

> - Если сеть заведений держит одну общую кассу и одну общую базу склада, это не microservices, а distributed monolith.

> - Если для каждого блюда открыли отдельное заведение, операционные расходы съедят бизнес.

> - Если один ресторан физически не выдерживает поток доставки, отдельная delivery-служба может быть оправдана.

> - Если бухгалтерия обязана иметь отдельный audit/security boundary, её могут вынести даже без нагрузки.

> [!tip] Суть одной фразой

> Modular Monolith оптимизирует простоту и скорость изменения внутри одного runtime; Microservices оптимизируют независимость команд, deploy и масштабирования ценой распределённой сложности.

---

## Как это работает внутри

### Что реально сравниваем

Сравнение «монолит против микросервисов» обычно кривое, потому что под словом monolith часто смешивают три разные вещи.

| Тип              | Что это                                                    | Главная проблема                        | Когда допустимо                            |
| ---------------- | ---------------------------------------------------------- | --------------------------------------- | ------------------------------------------ |
| Big Ball of Mud  | Один deploy, слабые границы, слой зависит от слоя хаотично | Любое изменение ломает всё              | Только как legacy-факт                     |
| Layered Monolith | Один deploy, слои controller/service/repository            | Доменные границы растворяются в слоях   | Маленькие CRUD-приложения                  |
| Modular Monolith | Один deploy, модули по business capability                 | Нужно дисциплинированно держать границы | Хороший default для Java backend           |
| Microservices    | Много deployable units, независимые runtime/data/contracts | Distributed systems complexity          | Когда нужна независимость сильнее простоты |

> [!success] Senior-позиция

> Modular Monolith — не «недоделанные микросервисы». Это осознанная архитектура, где модульность проверяется внутри одного процесса, а вынос в сервис остаётся технически возможным, но не обязательным.

### Базовая карта выбора

```mermaid

flowchart TD

  A[Новая система или новый bounded context] --> B{Есть ясные доменные границы?}

  B -- Нет --> C[Начать с Modular Monolith]

  B -- Да --> D{Есть независимые команды и deploy ownership?}

  D -- Нет --> C

  D -- Да --> E{Нужны разные scaling / SLA / security / data ownership?}

  E -- Нет --> C

  E -- Да --> F{Есть зрелость: CI/CD, observability, on-call, contract testing?}

  F -- Нет --> G[Modular Monolith + подготовка границ]

  F -- Да --> H[Microservices для конкретных bounded contexts]

```

### Modular Monolith внутри

Modular Monolith должен быть организован вертикально, вокруг business capabilities, а не горизонтально вокруг технических слоёв.

Плохо:

```text

com.company.app

  controller

  service

  repository

  entity

  dto

```

Лучше:

```text

com.company.app

  order

    api

    application

    domain

    infrastructure

  payment

    api

    application

    domain

    infrastructure

  delivery

    api

    application

    domain

    infrastructure

```

Ключевые правила:

| Правило                     | Что запрещает                                                              | Зачем                                    |
| --------------------------- | -------------------------------------------------------------------------- | ---------------------------------------- |
| Module API                  | Другие модули зависят только от public API модуля                          | Не даёт лезть во внутренности            |
| No shared domain model      | Нельзя переиспользовать entity как общий язык всех модулей                 | Уменьшает coupling                       |
| No direct repository access | Модуль не вызывает repository другого модуля                               | Сохраняет ownership данных               |
| Events between modules      | Модули общаются через application events, когда связь не обязана быть sync | Готовит к eventual consistency           |
| Arch tests                  | Границы проверяются тестами                                                | Модульность не зависит от памяти команды |

Минимальная проверка границ через ArchUnit:

```java

package com.company.arch;



import com.tngtech.archunit.core.importer.ClassFileImporter;

import com.tngtech.archunit.library.Architectures;

import org.junit.jupiter.api.Test;



class ModularMonolithArchitectureTest {



    @Test

    void modules_should_not_depend_on_each_other_internals() {

        var classes = new ClassFileImporter().importPackages("com.company.app");



        Architectures.layeredArchitecture()

            .consideringOnlyDependenciesInLayers()

            .layer("Order").definedBy("com.company.app.order..")

            .layer("Payment").definedBy("com.company.app.payment..")

            .layer("Delivery").definedBy("com.company.app.delivery..")

            .whereLayer("Order").mayNotBeAccessedByAnyLayer()

            .whereLayer("Payment").mayNotBeAccessedByAnyLayer()

            .whereLayer("Delivery").mayNotBeAccessedByAnyLayer()

            .check(classes);

    }

}

```

> [!warning] Этот тест слишком грубый

> В реальном проекте лучше проверять не полную изоляцию пакетов, а правило: `payment.internal..` не доступен снаружи, но `payment.api..` доступен. Для Spring-проектов удобнее использовать Spring Modulith или точные ArchUnit rules.

### Microservices внутри

Microservices — это не просто «разбили код на REST-сервисы». У каждого сервиса должны быть собственные границы:

| Граница                | Что означает                                       | Если её нет                                         |
| ---------------------- | -------------------------------------------------- | --------------------------------------------------- |
| Deployment boundary    | Сервис можно релизить отдельно                     | Получится distributed deployment train              |
| Data ownership         | Сервис владеет своей схемой/таблицами/хранилищем   | Shared DB превращает систему в distributed monolith |
| Runtime isolation      | Падение одного сервиса не валит весь процесс       | Нет fault isolation                                 |
| Contract boundary      | Взаимодействие через стабильный API/event contract | Любое изменение требует синхронных релизов          |
| Team ownership         | У сервиса есть владелец и on-call                  | Никто не отвечает за production                     |
| Observability boundary | Есть metrics/logs/traces/SLO по сервису            | Невозможно дебажить цепочки                         |

Типичная runtime-схема:

```mermaid

flowchart LR

  UI[Client / BFF] --> ORD[Order Service]

  ORD --> PAY[Payment Service]

  ORD --> INV[Inventory Service]

  PAY --> PSP[Payment Provider]

  ORD --> K[Kafka]

  PAY --> K

  INV --> K

  ORD --> ODB[(Order DB)]

  PAY --> PDB[(Payment DB)]

  INV --> IDB[(Inventory DB)]

```

### Главная разница — не в количестве репозиториев

| Критерий            | Modular Monolith                                     | Microservices                                     |
| ------------------- | ---------------------------------------------------- | ------------------------------------------------- |
| Deploy              | Один артефакт                                        | Много артефактов                                  |
| Runtime             | Один JVM/process                                     | Несколько JVM/processes                           |
| Вызовы              | In-process method calls/events                       | Network calls/messages                            |
| Транзакции          | Локальные ACID проще                                 | Distributed transaction почти всегда избегают     |
| База данных         | Может быть общая, но ownership должен быть модульным | Обычно database per service/schema per service    |
| Scaling             | Масштабируется весь app                              | Масштабируется отдельный service                  |
| Fault isolation     | Слабее, один process                                 | Сильнее, но появляются partial failures           |
| Observability       | Проще stack trace/logging                            | Нужны traces, correlation IDs, RED/USE metrics    |
| Тестирование        | Больше integration внутри process                    | Contract tests, consumer-driven tests, E2E budget |
| Скорость старта     | Обычно выше                                          | Ниже из-за infra и coordination cost              |
| Стоимость изменений | Низкая при хорошей модульности                       | Низкая только при зрелых contracts и teams        |

### Вопрос, который решает 80% выбора

> [!question] Что должно меняться независимо?

> Если независимо должен меняться код, но не deploy/runtime/data — хватит modular monolith. Если независимо должны меняться deploy cadence, scaling, SLA, ownership, security boundary или data lifecycle — появляется аргумент за microservice.

### Data ownership

В Modular Monolith допустима одна physical database, но не одна conceptual database.

```text

app_db

  order.orders

  order.order_items

  payment.payments

  payment.payment_attempts

  delivery.shipments

```

Даже если это одна PostgreSQL instance, модули должны владеть своими таблицами. Другой модуль не должен делать join напрямую в чужую область, если это ломает ownership.

В Microservices data ownership жёстче:

```text

order-service -> order_db

payment-service -> payment_db

inventory-service -> inventory_db

```

Переход от локального join к service/event integration — одна из главных цен миграции.

| Было в монолите        | Станет в микросервисах      | Цена                             |
| ---------------------- | --------------------------- | -------------------------------- |
| `JOIN orders payments` | API call или read model     | Latency + consistency complexity |
| One transaction        | Saga / Outbox / idempotency | Eventual consistency             |
| One debug stack trace  | Distributed tracing         | Observability maturity           |
| One deployment         | Coordinated compatibility   | Contract/versioning discipline   |
| One schema migration   | Multi-service rollout       | Expand-contract migrations       |

### Transactions и consistency

В Modular Monolith можно провести локальную транзакцию через несколько модулей, но это может скрыть неправильную границу. Если `Order` и `Payment` всегда меняются в одной транзакции, возможно, это один bounded context или слишком сильная coupling.

В Microservices нельзя рассчитывать на обычный `@Transactional` между сервисами. Нужны:

- [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]];

- [[08_Integration_Kafka_Redis/Saga Pattern|Saga Pattern]];

- idempotency keys;

- retries with backoff;

- duplicate detection;

- dead-letter handling;

- compensating actions;

- reconciliation jobs.

```mermaid

sequenceDiagram

  participant O as Order Module/Service

  participant DB as Local DB

  participant OUT as Outbox

  participant K as Kafka

  participant P as Payment Service

  O->>DB: create order in local transaction

  O->>OUT: insert OrderCreated event in same transaction

  OUT->>K: publish event asynchronously

  K->>P: consume OrderCreated

  P->>DB: create payment attempt

  P-->>K: publish PaymentAuthorized or PaymentFailed

```

### Team topology

Microservices обычно оправдываются не только технически, а организационно.

| Команда                                  | Лучше Modular Monolith        | Лучше Microservices |
| ---------------------------------------- | ----------------------------- | ------------------- |
| 3-8 backend engineers                    | Да                            | Редко               |
| 2-3 команды без сильного DevOps          | Да                            | Осторожно           |
| Много команд с разными release cycles    | Возможно                      | Да                  |
| Разные compliance/security зоны          | Возможно                      | Да                  |
| Неясный домен/MVP                        | Да                            | Нет                 |
| Высокая нагрузка в одном bounded context | Возможно split одного context | Да для hot path     |

> [!danger] Microservices без команды эксплуатации — долг в квадрате

> Если нет CI/CD, service ownership, dashboards, tracing, alerting, runbooks и культуры backward compatibility, микросервисы добавят больше проблем, чем решат.

### Когда выносить модуль в сервис

Вынос оправдан, если есть минимум один сильный драйвер:

| Драйвер                | Пример                                     | Почему microservice может быть лучше  |
| ---------------------- | ------------------------------------------ | ------------------------------------- |
| Independent scaling    | Search/notification/ML требует x20 CPU     | Не нужно масштабировать весь monolith |
| Fault isolation        | Payment provider зависает и валит checkout | Отдельные bulkheads/circuit breakers  |
| Independent deployment | Pricing меняется 20 раз в день             | Не гонять весь release train          |
| Data ownership         | Fraud team владеет своими моделями/данными | Свой lifecycle и доступ               |
| Compliance             | PCI/GDPR/PII зона                          | Изоляция доступа и audit boundary     |
| Technology fit         | ML/search/streaming stack отличается       | Не тащить всё в основной JVM          |
| Team autonomy          | Команда полностью owns service             | Снижается coordination cost           |

### Когда оставлять modular monolith

Оставлять один deploy лучше, если:

- домен ещё меняется каждый спринт;

- команда маленькая;

- нет зрелого platform engineering;

- большинство операций требует сильной consistency;

- нагрузка масштабируется равномерно;

- релизный цикл общий;

- сервисы будут ходить друг к другу синхронной цепочкой;

- данные всё равно останутся в общей базе;

- нет готовности платить за observability/on-call/contract tests.

### Migration path

Безопасный путь обычно такой:

```mermaid

flowchart LR

  A[Big Ball of Mud] --> B[Layered cleanup]

  B --> C[Bounded Contexts]

  C --> D[Modular Monolith]

  D --> E[Module API + Arch tests]

  E --> F[Events + Outbox]

  F --> G[Extract hot/compliance module]

  G --> H[Microservices where justified]

```

Миграция должна быть тонкой, а не «переписали всё на микросервисы».

Практический порядок:

1. Выделить candidate bounded contexts.

2. Запретить direct access к internal пакетам.

3. Разделить ownership таблиц.

4. Убрать cross-module joins из hot paths.

5. Ввести module API/events.

6. Добавить contract tests.

7. Добавить outbox для событий, которые переживут вынос.

8. Вынести один модуль с самым сильным business/operational драйвером.

9. Измерить, стало ли лучше.

---

## Senior answer (30-60 секунд на собесе)

Microservices — это архитектурный стиль, где система состоит из independently deployable services с собственным ownership, runtime, контрактами и часто собственными данными. Modular Monolith — это один deployable unit, но с жёсткими внутренними модулями по business capability.

В production я бы не выбирал микросервисы «по моде». Я смотрю на drivers: независимое масштабирование, независимый deploy, fault isolation, разные SLA/security/compliance boundaries и зрелость команды. Если домен не стабилен или команда маленькая, modular monolith обычно лучше: меньше network complexity, проще транзакции, проще debug и дешевле эксплуатация.

Внутри разница в том, что modular monolith использует in-process calls и локальные транзакции, а microservices превращают границы в network/data/contract boundaries, поэтому появляются partial failures, eventual consistency, outbox/saga/idempotency, distributed tracing и contract testing.

Ломается это в двух направлениях: монолит становится big ball of mud без module boundaries, а микросервисы становятся distributed monolith, если имеют shared DB, синхронные цепочки и coordinated deployments. Trade-off: modular monolith даёт скорость и простоту, но хуже independent scaling/deploy; microservices дают автономию и изоляцию, но требуют зрелой платформы и discipline. Не использовать microservices, если нет реального operational/business driver и готовности платить за distributed systems complexity.

---

## Production case

Симптом: e-commerce команда из 12 backend-инженеров решила «сразу делать правильно» и разбила checkout на `cart-service`, `order-service`, `payment-service`, `inventory-service`, `promo-service`, `notification-service`. Через три месяца скорость разработки упала, а p95 checkout вырос с 350 ms до 2.8 s.

Пользовательский симптом:

- checkout иногда зависал на 5-8 секунд;

- заказы попадали в статус `PAYMENT_AUTHORIZED`, но inventory не резервировался;

- rollback был ручным через support tooling;

- релиз одного сервиса требовал синхронной готовности трёх других команд;

- локально поднять весь flow стало сложно.

Гипотезы:

1. Payment provider тормозит.

2. Kafka lag.

3. PostgreSQL locks.

4. Неправильные timeouts/retries.

5. Слишком много synchronous network hops.

6. Ошибка в границах сервисов.

Как проверяли:

- включили distributed tracing на checkout path;

- построили dependency graph по OpenTelemetry traces;

- посмотрели частоту coordinated deployments;

- проверили, какие сервисы ходят в одну и ту же БД;

- выгрузили p95/p99 latency по каждому hop;

- посмотрели incident reports за 2 месяца;

- сравнили business ownership: оказалось, что все сервисы поддерживает одна команда.

Root cause: это были не microservices, а distributed monolith.

Признаки:

| Признак            | Что нашли                                                     | Почему плохо                               |
| ------------------ | ------------------------------------------------------------- | ------------------------------------------ |
| Shared DB          | `order-service` и `payment-service` читали таблицы друг друга | Нет data ownership                         |
| Sync chain         | Checkout делал 5 последовательных HTTP-вызовов                | Latency суммируется, failure amplification |
| Coordinated deploy | Новый статус заказа требовал релиза 4 сервисов                | Нет independent deployment                 |
| No contract tests  | Поломки ловили на staging                                     | Нет совместимости контрактов               |
| One team           | Все сервисы owned одной командой                              | Нет team autonomy benefit                  |

Фикс сделали не через «ещё больше микросервисов», а через консолидацию core checkout в modular monolith:

- `cart`, `order`, `payment`, `promo` стали модулями одного Spring Boot приложения;

- `notification` и `analytics` оставили async через Kafka;

- `payment provider adapter` изолировали через [[08_Integration_Kafka_Redis/Circuit Breaker Retry Timeout Backoff|Circuit Breaker Retry Timeout Backoff]];

- таблицы разделили по schema ownership внутри одной PostgreSQL;

- cross-module access запретили через ArchUnit;

- для событий добавили [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]], чтобы future extraction был проще;

- contract tests оставили на внешние API.

Результат:

- p95 checkout снизился до 480-650 ms;

- локальная разработка стала проще;

- incidents по partial failure уменьшились;

- команда перестала делать coordinated deploy для внутренних изменений;

- через 6 месяцев отдельно вынесли только notification pipeline, потому что он имел независимую нагрузку и другой SLA.

Как предотвратили повтор:

- ввели Architecture Decision Record для каждого нового сервиса;

- добавили checklist: data ownership, independent deploy, operational ownership, SLO, contract tests;

- запретили shared DB для новых сервисов;

- добавили module boundary tests;

- договорились: сначала module, потом service, если появилась доказанная причина.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **Микросервис — это ownership boundary, а не контроллер в отдельном репозитории.**

   Если сервис не имеет независимого deploy, data ownership, SLO и on-call, он не даёт главной пользы микросервисов.

2. **Shared DB убивает microservice boundary.**

   Даже если у каждого сервиса свой runtime, прямые join/read/write в чужие таблицы создают скрытую coupling сильнее REST-контракта.

3. **Local ACID исчезает на границе сервиса.**

   То, что в монолите было одной `@Transactional` операцией, в микросервисах требует saga/outbox/idempotency/reconciliation. Это не implementation detail, а architectural cost.

4. **Latency и failure modes становятся мультипликативными.**

   Если checkout делает 7 sync calls, общая availability примерно перемножается, а tail latency растёт. Senior считает chain, p95/p99 и timeout budget.

5. **Модульный монолит требует enforcement.**

   Просто папки `order/payment/catalog` ничего не гарантируют. Нужны ArchUnit/Spring Modulith tests, package visibility, module APIs, ownership таблиц и code review rules.

6. **Границы сервиса должны следовать bounded context, а не entity.**

   `UserService`, `AddressService`, `OrderItemService` почти всегда дают chatty services и distributed joins. Границы ищут по business capability и инвариантам.

7. **Microservices требуют platform maturity.**

   Без CI/CD, tracing, centralized logs, metrics, alerting, contract testing, runbooks и backward compatibility микросервисы превращают dev-speed в incident-speed.

8. **Extraction дешевле, если modular monolith уже подготовлен.**

   Если модуль имеет API, ownership таблиц и async events, его можно вынести. Если модуль напрямую связан с чужими internals, вынос становится rewrite.

---

## Типичные ошибки и антипаттерны

### 1. Distributed monolith через shared database

Плохо:

```java

package com.company.payment;



import org.springframework.jdbc.core.JdbcTemplate;

import org.springframework.stereotype.Repository;



@Repository

class PaymentRepository {

    private final JdbcTemplate jdbc;



    PaymentRepository(JdbcTemplate jdbc) {

        this.jdbc = jdbc;

    }



    boolean orderExists(long orderId) {

        return Boolean.TRUE.equals(jdbc.queryForObject(

            "select exists(select 1 from order_service.orders where id = ?)",

            Boolean.class,

            orderId

        ));

    }

}

```

Почему ломается: `payment-service` знает внутреннюю схему `order-service`. Любая миграция `orders` требует coordinated deploy. Нельзя независимо эволюционировать данные.

Лучше:

- `payment-service` получает `OrderCreated`/`OrderConfirmed` event;

- или вызывает стабильный Order API;

- или хранит локальную read model, если нужен быстрый lookup.

---

### 2. Синхронная цепочка в критичном пути

Плохо:

```java

package com.company.checkout;



import org.springframework.stereotype.Service;



@Service

class CheckoutService {

    private final InventoryClient inventory;

    private final PaymentClient payment;

    private final PromoClient promo;

    private final NotificationClient notification;



    CheckoutService(InventoryClient inventory, PaymentClient payment, PromoClient promo, NotificationClient notification) {

        this.inventory = inventory;

        this.payment = payment;

        this.promo = promo;

        this.notification = notification;

    }



    CheckoutResult checkout(CheckoutCommand command) {

        promo.validate(command.promoCode());

        inventory.reserve(command.sku(), command.quantity());

        payment.authorize(command.orderId(), command.amount());

        notification.sendOrderCreated(command.orderId());

        return new CheckoutResult(command.orderId());

    }

}



record CheckoutCommand(long orderId, String sku, int quantity, String promoCode, long amount) {}

record CheckoutResult(long orderId) {}

interface InventoryClient { void reserve(String sku, int quantity); }

interface PaymentClient { void authorize(long orderId, long amount); }

interface PromoClient { void validate(String promoCode); }

interface NotificationClient { void sendOrderCreated(long orderId); }

```

Почему ломается: каждый downstream добавляет latency и failure point. Notification вообще не должна блокировать checkout.

Лучше:

- оставить hard invariants sync;

- необязательные действия отправлять async;

- ввести timeout budget;

- использовать [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]] для событий.

---

### 3. Папки по слоям вместо модулей

Плохо:

```text

controller/OrderController.java

controller/PaymentController.java

service/OrderService.java

service/PaymentService.java

repository/OrderRepository.java

repository/PaymentRepository.java

entity/Order.java

entity/Payment.java

```

Почему ломается: технические слои становятся сильнее доменных границ. Через год `OrderService` легко вызывает `PaymentRepository`, потому что всё рядом.

Лучше:

```text

order/api/OrderApi.java

order/application/OrderService.java

order/domain/Order.java

order/infrastructure/OrderRepository.java

payment/api/PaymentApi.java

payment/application/PaymentService.java

payment/domain/Payment.java

payment/infrastructure/PaymentRepository.java

```

---

### 4. Общая library с доменной моделью

Плохо:

```text

common-domain.jar

  User.java

  Order.java

  Payment.java

  Address.java

```

Почему ломается: все сервисы начинают обновляться из-за изменений общей модели. Это compile-time coupling, замаскированный под reuse.

Лучше:

- общие только технические primitives с осторожностью;

- API contracts отдельно;

- domain model внутри bounded context;

- mapping между external DTO и internal domain.

---

### 5. Вынос сервиса без observability

Плохо:

```yaml

services:

  payment-service:

    image: company/payment:latest

    environment:

      LOG_LEVEL: INFO

```

Почему ломается: когда payment начинает тормозить, не видно trace id, p95/p99, error budget, downstream latency, retry storm, saturation pool-ов.

Минимум для сервиса:

| Область    | Что нужно                              |
| ---------- | -------------------------------------- |
| Logs       | structured logs + correlation/trace id |
| Metrics    | RED: rate, errors, duration            |
| Traces     | inbound/outbound spans                 |
| Alerts     | SLO/error budget based                 |
| Dashboards | dependency latency + saturation        |
| Runbooks   | known failure modes and actions        |

---

### 6. Microservice per entity

Плохо:

```text

user-service

address-service

phone-service

email-service

order-item-service

```

Почему ломается: business use case превращается в distributed join. На Senior-собесе это красный флаг.

Лучше искать границы так:

- какие инварианты должны выполняться вместе;

- кто owns данные;

- где меняется language;

- какой business capability;

- какой SLA и deploy cadence;

- где есть hot path.

---

### 7. Modular monolith без tests на границы

Плохо:

```java

package com.company.order;



import com.company.payment.internal.PaymentJpaRepository;



class OrderService {

    private final PaymentJpaRepository paymentRepository;



    OrderService(PaymentJpaRepository paymentRepository) {

        this.paymentRepository = paymentRepository;

    }

}

```

Почему ломается: модульность держится только на дисциплине. Через несколько месяцев internal API станет public by accident.

Лучше: запретить зависимости на `..internal..` из других модулей через ArchUnit/Spring Modulith.

---

## Практика руками

1. **Сделай mini modular monolith.**

   Создай Spring Boot app с модулями `order`, `payment`, `notification`. Разреши `order` вызывать только `payment.api`, а не `payment.internal`. Проверяемый результат: ArchUnit test падает при импорте `payment.internal`.

2. **Измерь стоимость sync chain.**

   Подними 3 локальных Spring services или WireMock endpoints с задержками 50/100/200 ms. Сделай checkout chain и посчитай p95. Потом убери notification в async event. Проверяемый результат: latency критичного пути уменьшается.

3. **Сделай shared DB smell detector.**

   В PostgreSQL создай schemas `orders` и `payments`. Напиши SQL-запросы, которые ищут cross-schema foreign keys/views/functions. Проверяемый результат: список нарушений ownership.

4. **Проведи extraction rehearsal.**

   Возьми один модуль в monolith и замени direct call на interface + adapter. Сначала adapter in-process, потом HTTP fake через WireMock. Проверяемый результат: application layer не меняется.

5. **Добавь module events.**

   Внутри modular monolith опубликуй `OrderCreated` и обработай его в `notification`. Затем сохрани событие в outbox table. Проверяемый результат: notification можно отключить без падения order transaction.

6. **Сделай ADR.**

   Напиши Architecture Decision Record: почему модуль остаётся в monolith или выносится в service. Проверяемый результат: решение содержит drivers, trade-offs, rejected alternatives, risks и rollback plan.

7. **Проверь readiness к микросервисам.**

   Для одного candidate service составь checklist: CI/CD, owner, SLO, dashboard, contract tests, DB ownership, rollout strategy. Проверяемый результат: честный go/no-go.

---

## Interview questions

1. Чем modular monolith отличается от обычного layered monolith?

2. Когда микросервисы реально дают пользу, а когда только добавляют distributed systems complexity?

3. Почему shared database между сервисами обычно считается anti-pattern?

4. Как бы ты мигрировал большой монолит в микросервисы без big bang rewrite?

5. Какие признаки показывают, что система стала distributed monolith?

6. Как выбирать границы сервисов: по сущностям, bounded context, командам или нагрузке?

7. Что сложнее всего теряется при переходе от modular monolith к microservices?

8. Как тестировать modular monolith, чтобы границы не деградировали?

9. Что делать с транзакцией, которая раньше проходила через `Order`, `Payment` и `Inventory` в одном процессе?

10. Как объяснить бизнесу, почему новый сервис не всегда ускоряет разработку?

---

## 50 follow-up questions

1. Как отличить modular monolith от big ball of mud?

2. Почему один deployable unit не означает плохую архитектуру?

3. Что значит independently deployable service на практике?

4. Почему сервис без собственного data ownership не является полноценным microservice boundary?

5. Когда shared database допустима временно?

6. Какой план выхода из shared DB ты бы предложил?

7. Что такое distributed monolith?

8. Какие метрики покажут, что микросервисы ухудшили систему?

9. Как посчитать availability синхронной цепочки сервисов?

10. Почему p99 важнее average latency в microservices?

11. Как timeout budget влияет на дизайн service-to-service calls?

12. Когда REST лучше заменить event-driven integration?

13. Когда event-driven integration хуже sync API?

14. Какой use case нельзя делать eventually consistent?

15. Чем [[08_Integration_Kafka_Redis/Saga Pattern|Saga Pattern]] отличается от distributed transaction?

16. Почему 2PC редко используют в современных microservices?

17. Где нужен [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]]?

18. Как делать idempotency в межсервисных командах?

19. Как проектировать event schema versioning?

20. Что делать, если consumer старой версии не понимает новое событие?

21. Как consumer-driven contract testing снижает риск independent deploy?

22. Почему E2E tests не должны быть единственной защитой microservices?

23. Какой minimum observability нужен перед выносом сервиса?

24. Какие dashboards должны быть у нового сервиса?

25. Какие alerts нужны для сервиса с SLO?

26. Как correlation ID отличается от trace ID?

27. Почему service mesh не решает плохие границы?

28. Когда Kubernetes усложняет, а не упрощает архитектуру?

29. Как Conway's Law влияет на выбор service boundaries?

30. Что делать, если teams не совпадают с bounded contexts?

31. Как определить, что bounded context готов к extraction?

32. Как подготовить модуль к будущему выносу?

33. Почему package-private недостаточно для module boundary в Java?

34. Как Spring Modulith помогает modular monolith?

35. Чем ArchUnit отличается от Spring Modulith verification?

36. Как не превратить module API в God interface?

37. Что опасного в общей `common` library?

38. Какие классы можно безопасно шарить между сервисами?

39. Почему нельзя шарить JPA entities между модулями/сервисами?

40. Как строить migrations при split базы?

41. Как перенести часть данных из monolith DB в service DB?

42. Что такое strangler fig pattern?

43. Когда extraction стоит начинать с read path?

44. Когда extraction стоит начинать с async side-effect?

45. Как сделать rollback плана выноса сервиса?

46. Что хуже: слишком крупный сервис или слишком мелкий?

47. Как найти service granularity по incident history?

48. Какие признаки говорят, что microservice нужно вернуть в monolith?

49. Как AI-assisted development меняет требования к modularity?

50. Как бы ты объяснил выбор modular monolith на Staff/Principal design review?

---

## Шпаргалка на 30 секунд

- Modular Monolith = один deploy, но жёсткие module boundaries по business capabilities.

- Microservices = independent deploy/runtime/data/ownership/contracts, а не «много Spring Boot apps».

- Default для новой Java/Spring системы: modular monolith, пока нет сильных drivers для split.

- Drivers для microservices: independent scaling, deploy cadence, fault isolation, compliance/security, team autonomy, data ownership.

- Главный anti-pattern: distributed monolith — shared DB, sync chains, coordinated deployments.

- При split локальная `@Transactional` логика превращается в outbox/saga/idempotency/reconciliation.

- Модульность нужно проверять: ArchUnit, Spring Modulith, package rules, module APIs.

---

## Что почитать дальше

1. [Martin Fowler — Monolith First](https://martinfowler.com/bliki/MonolithFirst.html) — сильный аргумент против premature microservices; полезно для Senior-позиции на design review.

2. [Martin Fowler & James Lewis — Microservices](https://martinfowler.com/articles/microservices.html) — первичная статья про стиль microservices: independent processes, business capabilities, decentralized data.

3. [Spring Modulith Reference](https://docs.spring.io/spring-modulith/reference/index.html) — практический toolkit для modular monolith на Spring Boot: module verification, events, docs, observability.

4. [AWS Prescriptive Guidance — Decomposing monoliths into microservices](https://docs.aws.amazon.com/prescriptive-guidance/latest/modernization-decomposing-monoliths/welcome.html) — пошаговый взгляд на migration patterns и риски decomposition.

5. [Microsoft Azure Architecture Center — Design patterns for microservices](https://learn.microsoft.com/en-us/azure/architecture/microservices/design/patterns) — набор patterns для microservices problems: data consistency, communication, resiliency.

6. [Habr / Dodo Engineering — Модульный монолит. Начало](https://habr.com/ru/companies/dododev/articles/650721/) — хороший русскоязычный материал про modular monolith как альтернативу premature microservices.

7. [Habr / Flant — Модули, монолиты и микросервисы](https://habr.com/ru/companies/flant/articles/572414/) — полезный русский разбор терминов и границ.

8. [YouTube — Sam Newman: Monolith to Microservices](https://www.youtube.com/watch?v=PZlVTrJDnhw) — смотреть ради migration thinking: как резать монолит без big bang.

9. [YouTube — Principles of Microservices by Sam Newman](https://www.youtube.com/watch?v=PFQnNFe27kU) — хороший доклад про базовые принципы и trade-offs microservices.

10. [YouTube — Spring Tips: Spring Modulith](https://www.youtube.com/watch?v=MYEx0kO2-8A) — практический вход в Spring Modulith и modular monolith на Spring.

---

## Недостающие смежные темы

- Spring Modulith — отдельная заметка нужна, потому что это главный Spring-инструмент для проверки и документирования modular monolith.

- Service Mesh — рядом с microservices: retries, mTLS, traffic policy, observability, но не замена архитектурным границам.

- Contract Testing — нужен для independent deploy без E2E-ада.

- Strangler Fig Pattern — отдельная migration strategy для постепенного выноса legacy monolith.

- Team Topologies and Conway Law — сервисные границы часто ломаются не технически, а организационно.

- [[12_Observability_Production/OpenTelemetry|Distributed Tracing]] — обязательная тема для microservices production debugging.

- Data Ownership in Microservices — отдельная заметка про database-per-service, read models, migrations и shared DB escape plan.

- Microservice Granularity — как не нарезать систему на entity services и не получить chatty architecture.
