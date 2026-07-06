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

  - "[[09_System_Design/System Design Master Map|System Design Master Map]]"

  - "[[09_System_Design/API Design|API Design]]"

  - "[[07_Databases/Database Master Map|Database Master Map]]"

  - "[[09_System_Design/SQL vs NoSQL Choice|SQL vs NoSQL Choice]]"

  - "[[09_System_Design/Caching Strategy|Caching Strategy]]"

  - "[[08_Integration_Kafka_Redis/Circuit Breaker Retry Timeout Backoff|Circuit Breaker Retry Timeout Backoff]]"

  - "[[08_Integration_Kafka_Redis/Kafka Master Map|Kafka Master Map]]"

  - "[[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]]"

  - "[[08_Integration_Kafka_Redis/Saga Pattern|Saga Pattern]]"

  - "[[06_Spring_Enterprise/Spring Boot Autoconfiguration|Spring Boot Autoconfiguration]]"

  - "[[06_Spring_Enterprise/Spring Bean Lifecycle|Spring Bean Lifecycle]]"

  - "[[06_Spring_Enterprise/Spring Testing Strategy|Spring Testing Strategy]]"

  - "[[09_System_Design/Capacity Estimation|Capacity Estimation]]"

  - "[[12_Observability_Production/Observability Master Map|Observability Master Map]]"

---

# Architecture Master Map

## TL;DR

Software Architecture на Senior Java Backend — это не «выбрать микросервисы», а зафиксировать ключевые границы системы, quality attributes, trade-offs и правила эволюции, чтобы команда могла менять систему без хаоса.

Хорошая архитектура отвечает на 4 вопроса: какие инварианты нельзя нарушить, где границы ответственности, какие решения уже приняты и как мы проверяем, что система не деградирует со временем.

Версия в этой заметке: 2026, Java 21+, Spring Boot 3.x/4.x, Kubernetes/cloud-native, PostgreSQL/Kafka/Redis, event-driven systems, platform engineering, FinOps и AI/RAG как всё более частые архитектурные контуры.

---

## Mental model

Представь архитектуру как городскую планировку, а не как чертёж одного здания.

Один дом можно построить быстро: поставить стены, провести воду, подключить электричество. Но город так не проектируют. Нужны районы, дороги, аварийные маршруты, правила застройки, пожарные нормы, школы, больницы, зоны промышленности, ограничения шума, план расширения и бюджет обслуживания.

В backend это означает:

- районы — bounded contexts и сервисные границы;

- дороги — APIs, events, queues, network paths;

- пожарные нормы — security, resilience, compliance;

- пробки — bottlenecks, hot partitions, shared pools;

- коммунальные сети — databases, caches, brokers, object storage;

- план развития — migrations, modularity, ADR, architectural fitness functions;

- аварийные маршруты — fallback, degradation, disaster recovery;

- кадастр — C4/arc42/docs, ownership, contracts.

> [!warning] Где метафора ломается как реальная система

> - Если построить новый район без дорог, район формально есть, но город встал. В системе это новый сервис без observability, ownership, contracts и operational readiness.

> - Если каждый район сам прокладывает трубы, город становится неуправляемым. В системе это хаотичные технологии, разные форматы ошибок, разные retry policies и разные security-модели.

> - Если расширять центр бесконечно, будет congestion. В системе это монолит без модульных границ или один shared database для всех команд.

> - Если сразу строить 50 автономных районов без населения, бюджет сгорит. В системе это premature microservices.

---

## Как это работает внутри

### Главная карта темы

```mermaid
mindmap
  root((Architecture Master Map))
    Business drivers
      Business goals
      Stakeholders
      Constraints
        Budget
        Timeline
        Team skills
        Legacy systems
        Compliance
      Invariants
        Critical business rules
        Data correctness
        Financial consistency
      Risk appetite
        Conservative
        Balanced
        Experimental
      Domain complexity
      Time to market

    Quality attributes
      Availability
        Uptime target
        Fault tolerance
        Graceful degradation
      Performance
        Latency
        Throughput
        Resource usage
      Scalability
        Vertical scaling
        Horizontal scaling
        Data scaling
      Modifiability
        Low coupling
        High cohesion
        Clear boundaries
      Security
        AuthN
        AuthZ
        Secrets
        Data protection
      Operability
        Observability
        Deployability
        Incident response
      Cost
        Compute cost
        Storage cost
        Network cost
        Operational cost

    Boundaries
      Bounded contexts
        Core domain
        Supporting domain
        Generic domain
      Modules
        Package boundaries
        Public interfaces
        Internal implementation
      Services
        Service ownership
        Independent deployment
        Data ownership
      APIs
        REST
        gRPC
        Events
      Data ownership
        Single writer
        Source of truth
        Read models
      Integration boundaries
        Sync calls
        Async messaging
        Anti-corruption layer

    Architecture styles
      Modular monolith
        Strong internal boundaries
        Single deployment
        Easier transactions
      Microservices
        Independent deployment
        Team autonomy
        Distributed complexity
      Event-driven
        Loose coupling
        Async workflows
        Eventual consistency
      Layered architecture
        Controller
        Service
        Repository
      Hexagonal architecture
        Ports
        Adapters
        Domain isolation
      CQRS
        Command model
        Query model
        Read optimization
      Serverless
        Functions
        Managed infrastructure
        Cold starts

    Architecture decisions
      ADR
        Context
        Decision
        Consequences
      Trade-offs
        Simplicity vs flexibility
        Consistency vs availability
        Cost vs reliability
        Speed vs correctness
      Fitness functions
        Automated checks
        Architecture tests
        Performance tests
      Architecture reviews
        Design review
        Threat modeling
        Operational readiness
      Tech radar
        Adopt
        Trial
        Assess
        Hold

    Documentation
      C4 model
        System context
        Container diagram
        Component diagram
        Code diagram
      arc42
        Requirements
        Constraints
        Building blocks
        Runtime view
        Deployment view
      Sequence diagrams
      Context diagrams
      Deployment diagrams
      Runbooks
      ADR records
      API documentation

    Java backend
      Spring modules
        Web
        Data
        Security
        Messaging
      Package boundaries
        By layer
        By feature
        By bounded context
      Transaction boundaries
        Aggregate transaction
        Service transaction
        Outbox transaction
      Testing strategy
        Unit tests
        Integration tests
        Contract tests
        Architecture tests
      Observability
        Logs
        Metrics
        Traces
        Correlation ID
      Build structure
        Maven modules
        Gradle modules
        Shared libraries

    Operations
      Kubernetes
        Deployments
        Services
        Ingress
        HPA
        ConfigMaps
        Secrets
      Deployments
        Rolling update
        Blue-green
        Canary
        Feature flags
      SLO
        Availability SLO
        Latency SLO
        Error budget
      Incident response
        Detection
        Mitigation
        Rollback
        Postmortem
      Capacity
        Headroom
        Load testing
        Autoscaling
      FinOps
        Cost allocation
        Rightsizing
        Reserved capacity

    Modern 2026
      Platform engineering
        Internal developer platform
        Golden paths
        Self-service infrastructure
      AI / RAG
        Embeddings
        Retrieval
        Vector search
        Evaluation
        Guardrails
      Data governance
        Ownership
        Lineage
        Retention
        Privacy
      Supply chain security
        SBOM
        Dependency scanning
        Image scanning
        SLSA
        Signed artifacts
      Multi-region
        Active-passive
        Active-active
        Data residency
```

---

### Architecture vs System Design

| Вопрос             | Architecture                                               | System Design                                                  |
| ------------------ | ---------------------------------------------------------- | -------------------------------------------------------------- |
| Главный фокус      | Долгосрочная структура и эволюция системы                  | Решение конкретной задачи под требования и нагрузку            |
| Типичный результат | Границы, принципы, ADR, C4, quality attributes, governance | High-level design, data model, API, capacity, failure handling |
| Горизонт           | Месяцы и годы                                              | Конкретный продуктовый сценарий или интервью-задача            |
| Что ломается       | Changeability, ownership, coupling, operability            | Throughput, latency, consistency, availability                 |
| Senior-сигнал      | Умеешь объяснить trade-offs и последствия решений          | Умеешь построить рабочую production-систему под constraints    |
| Anti-signal        | «Архитектура — это диаграммы»                              | «System design — это Kafka + Redis + микросервисы»             |

> [!important] Короткая формула

> System Design отвечает: «как построить эту систему». Architecture отвечает: «как сделать так, чтобы эта система жила, менялась и не развалилась через 2 года».

---

### Core workflow архитектора

```mermaid

flowchart TD

  A[Business drivers] --> B[Quality attributes]

  B --> C[Architectural drivers]

  C --> D[Options]

  D --> E[Trade-off analysis]

  E --> F[Decision ADR]

  F --> G[Implementation constraints]

  G --> H[Fitness functions]

  H --> I[Observability and operations]

  I --> J[Feedback from production]

  J --> C

```

Senior не начинает с паттерна. Он идёт по цепочке:

1. Понять business goal и risk appetite.

2. Выделить architectural drivers: latency, availability, compliance, team topology, cost, time-to-market.

3. Найти инварианты: что нельзя нарушить даже при отказах.

4. Выбрать boundaries: где модуль, где сервис, где database ownership.

5. Сравнить варианты и явно назвать trade-offs.

6. Зафиксировать решение в ADR.

7. Проверить решение fitness functions и production metrics.

8. Пересмотреть решение, когда факты изменились.

---

### Quality attributes: настоящие требования к архитектуре

| Attribute     | Что означает                              | Как проверять                         | Типичный trade-off                          |
| ------------- | ----------------------------------------- | ------------------------------------- | ------------------------------------------- |
| Availability  | Система выполняет функцию в нужный момент | SLO, error budget, incident stats     | Больше redundancy → выше cost               |
| Performance   | Время ответа и throughput                 | p95/p99, load tests, profiling        | Faster path → сложнее consistency           |
| Scalability   | Система выдерживает рост нагрузки         | Capacity tests, autoscaling metrics   | Horizontal scale → distributed complexity   |
| Modifiability | Изменения можно вносить безопасно         | Lead time, coupling, code ownership   | Абстракции → больше upfront complexity      |
| Security      | Данные и операции защищены                | threat modeling, audits, pentests     | Больше controls → выше friction             |
| Operability   | Систему можно поддерживать on-call        | logs, metrics, traces, runbooks       | Больше instrumentation → overhead           |
| Testability   | Поведение можно проверить                 | test pyramid, contract tests          | Лучше тестируемость → дисциплина boundaries |
| Cost          | Система экономически жизнеспособна        | unit economics, FinOps, capacity      | Дешевле сейчас → риск future bottleneck     |
| Compliance    | Система соблюдает регуляторные требования | audit trail, retention, access review | Compliance → constraints на data flows      |

> [!tip] Senior-подход

> Не говори «система должна быть масштабируемой». Говори: «write path должен выдерживать 2k RPS на p95 < 200 ms при peak x5, read path может отдавать данные с eventual consistency до 30 секунд».

---

### Architectural drivers

Architectural drivers — это требования, которые реально двигают форму архитектуры.

| Driver                 | Как влияет на архитектуру                                     | Пример решения                                     |
| ---------------------- | ------------------------------------------------------------- | -------------------------------------------------- |
| Strong consistency     | Нужен единый source of truth и жёсткие transaction boundaries | PostgreSQL, row locks, idempotency keys            |
| High read traffic      | Нужен cache/CDN/read replicas/materialized views              | Redis, CDN, CQRS read model                        |
| High write traffic     | Нужны partitioning, batching, queue, backpressure             | Kafka, sharding, async ingestion                   |
| Low latency            | Нужен короткий sync path и минимальная fan-out цепочка        | colocated data, cache, gRPC                        |
| Compliance             | Нужны audit, retention, PII isolation, access control         | audit log, encryption, data classification         |
| Team autonomy          | Нужны ownership boundaries и независимый delivery             | bounded contexts, platform contracts               |
| Fast product iteration | Нужна простая changeability                                   | modular monolith, feature flags                    |
| Multi-region           | Нужна explicit consistency model                              | active-passive, active-active, conflict resolution |
| AI/RAG features        | Нужны data governance, vector search, evaluation pipeline     | vector DB, prompt/version tracking, human feedback |

---

### Architectural styles: когда какой выбирать

| Style                  | Когда подходит                                              | Где ломается                                                  | Senior-нюанс                                               |
| ---------------------- | ----------------------------------------------------------- | ------------------------------------------------------------- | ---------------------------------------------------------- |
| Modular monolith       | Одна команда/продукт, быстрые изменения, сильные транзакции | Модули легко превращаются в shared mud                        | Нужны enforceable module boundaries                        |
| Layered architecture   | CRUD/business apps, простая структура                       | Domain logic протекает в controllers/repositories             | Не путать layer separation с business boundaries           |
| Hexagonal architecture | Нужно изолировать domain от frameworks и IO                 | Overengineering для простых сервисов                          | Ports должны отражать business capability, а не technology |
| Microservices          | Несколько команд, разные lifecycle, независимый scaling     | Network, data consistency, observability, deployment overhead | Microservice без ownership и SLO — distributed monolith    |
| Event-driven           | Async workflows, integration, decoupling, audit trail       | Debugging, ordering, duplicates, eventual consistency         | Events должны быть contracts, не internal DTO dump         |
| CQRS                   | Разные read/write модели, сложные запросы                   | Eventual consistency и sync ожидания пользователей            | CQRS не означает Event Sourcing автоматически              |
| Serverless             | Bursty workloads, low ops, event triggers                   | Cold starts, vendor lock-in, observability gaps               | Хорош для edges/jobs, осторожно для core domain            |
| Microkernel/plugin     | Продукт с расширениями и integrations                       | Versioning plugin API, security sandboxing                    | API stability важнее внутренней красоты                    |

---

### Boundaries: самое важное место архитектуры

Границы — это не папки и не названия сервисов. Граница отвечает на вопросы:

- кто владеет данными;

- кто меняет schema;

- кто отвечает за SLO;

- какие операции доступны снаружи;

- какие события публикуются;

- как версионируется контракт;

- что можно менять без согласования;

- где transaction boundary;

- где security boundary.

```mermaid

flowchart LR

  A[Business Capability] --> B[Bounded Context]

  B --> C[Module or Service]

  C --> D[API Contract]

  C --> E[Data Ownership]

  C --> F[Operational Ownership]

  D --> G[Consumers]

  E --> H[Schema and Migration Rules]

  F --> I[SLO and On-call]

```

---

### Modular monolith vs microservices

| Критерий             | Modular monolith                                    | Microservices                                         |
| -------------------- | --------------------------------------------------- | ----------------------------------------------------- |
| Deployment           | Один deployable unit                                | Много independently deployable units                  |
| Transaction boundary | Проще держать ACID внутри DB                        | Distributed consistency, Saga/Outbox                  |
| Team autonomy        | Ограниченная, но проще governance                   | Выше, если есть mature platform                       |
| Runtime complexity   | Ниже                                                | Выше: network, discovery, retries, observability      |
| Change safety        | Нужны package/module constraints                    | Нужны contracts, compatibility, deployment discipline |
| Performance          | Локальные вызовы дешевле                            | Network overhead и tail latency                       |
| Data ownership       | Часто общий DB, но можно разделять schemas          | Database per service желательно, но дорого            |
| Best fit             | Early/mid product, одна команда, strong consistency | Много команд, разные scaling profiles, mature ops     |

> [!warning] Типичный Senior follow-up

> «Когда микросервисы хуже монолита?» — когда нет независимых команд, нет автоматизированного deployment, нет observability, нет contract testing, нет культуры ownership, а основной bottleneck — общая БД и shared domain model.

---

### Documentation: C4, arc42, ADR

| Инструмент   | Для чего                          | Когда использовать                  | Anti-pattern                        |
| ------------ | --------------------------------- | ----------------------------------- | ----------------------------------- |
| C4 Context   | Кто взаимодействует с системой    | Начало обсуждения и onboarding      | Рисовать сразу component-level      |
| C4 Container | Основные deployable/runtime блоки | System design и architecture review | Путать container с Docker container |
| C4 Component | Внутренние блоки container-а      | Сложный сервис/модуль               | Документировать каждый класс        |
| C4 Code      | Детали кода                       | Редко, только критичные места       | UML ради UML                        |
| arc42        | Полная architecture documentation | Долгоживущие системы                | Заполнить один раз и забыть         |
| ADR          | Одно важное решение и последствия | Любой irreversible/costly decision  | Писать ADR на каждую мелочь         |
| Runbook      | Как эксплуатировать и чинить      | Production ownership                | Только после инцидента              |

C4 хорошо объясняет форму системы разным аудиториям. arc42 хорошо структурирует архитектурную документацию. ADR нужен, чтобы через год было понятно, почему решение было принято, какие альтернативы отклонены и какой контекст тогда существовал.

---

### Минимальный ADR без лишней бюрократии

> [!note] ADR template

> **Title:** короткое название решения.

> **Status:** proposed / accepted / superseded / deprecated.

> **Context:** какие факты и constraints привели к решению.

> **Decision:** что именно выбираем.

> **Consequences:** что выигрываем, что теряем, какие риски принимаем.

> **Alternatives:** какие варианты отклонили и почему.

> **Review trigger:** когда нужно пересмотреть решение.

Хороший ADR не продаёт решение. Он фиксирует контекст и последствия.

---

### Architecture fitness functions

Architecture fitness function — это автоматическая проверка, что архитектурное правило не деградировало.

Примеры:

| Правило                                        | Как проверить                     | Инструмент                   |
| ---------------------------------------------- | --------------------------------- | ---------------------------- |
| Controller не обращается к repository напрямую | Package dependency test           | ArchUnit                     |
| Domain не зависит от Spring                    | Import/package rule               | ArchUnit                     |
| Public API обратно совместим                   | Contract test                     | Spring Cloud Contract / Pact |
| p95 latency не выше SLO                        | Load test in CI/staging           | k6/Gatling                   |
| Нет прямого доступа к чужой schema             | DB permissions / migration review | PostgreSQL grants            |
| Все outbound calls имеют timeout               | Static scan / integration test    | ArchUnit/custom tests        |
| Все events имеют schema/version                | Schema registry check             | Kafka tooling                |

Java-пример с ArchUnit:

```java

package demo.architecture;



import com.tngtech.archunit.core.domain.JavaClasses;

import com.tngtech.archunit.core.importer.ClassFileImporter;

import org.junit.jupiter.api.Test;



import static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.noClasses;



class ArchitectureRulesTest {



    @Test

    void domainMustNotDependOnSpring() {

        JavaClasses classes = new ClassFileImporter().importPackages("com.company.billing");



        noClasses()

            .that().resideInAPackage("..domain..")

            .should().dependOnClassesThat().resideInAnyPackage("org.springframework..")

            .check(classes);

    }



    @Test

    void controllersMustNotAccessRepositories() {

        JavaClasses classes = new ClassFileImporter().importPackages("com.company.billing");



        noClasses()

            .that().resideInAPackage("..web..")

            .should().dependOnClassesThat().resideInAPackage("..repository..")

            .check(classes);

    }

}

```

---

### Architecture в Java/Spring

В Java backend архитектура часто ломается не на диаграммах, а в package dependencies.

Плохой сигнал:

```java

package com.company.billing.web;



import com.company.billing.repository.InvoiceRepository;

import org.springframework.web.bind.annotation.PostMapping;

import org.springframework.web.bind.annotation.RestController;



@RestController

class InvoiceController {

    private final InvoiceRepository repository;



    InvoiceController(InvoiceRepository repository) {

        this.repository = repository;

    }



    @PostMapping("/invoices/close")

    void close() {

        repository.closeAllOverdueInvoices();

    }

}

```

Проблема: web layer знает persistence detail и обходит application boundary. Потом сюда добавят transaction, audit, domain rules, events — и всё окажется в controller/repository.

Лучше:

```java

package com.company.billing.web;



import com.company.billing.application.CloseOverdueInvoicesUseCase;

import org.springframework.web.bind.annotation.PostMapping;

import org.springframework.web.bind.annotation.RestController;



@RestController

class InvoiceController {

    private final CloseOverdueInvoicesUseCase useCase;



    InvoiceController(CloseOverdueInvoicesUseCase useCase) {

        this.useCase = useCase;

    }



    @PostMapping("/invoices/close")

    void close() {

        useCase.closeOverdueInvoices();

    }

}

```

```java

package com.company.billing.application;



import com.company.billing.domain.InvoicePolicy;

import com.company.billing.domain.InvoiceRepositoryPort;

import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

class CloseOverdueInvoicesUseCase {

    private final InvoiceRepositoryPort invoices;

    private final InvoicePolicy policy;



    CloseOverdueInvoicesUseCase(InvoiceRepositoryPort invoices, InvoicePolicy policy) {

        this.invoices = invoices;

        this.policy = policy;

    }



    @Transactional

    void closeOverdueInvoices() {

        invoices.findOverdue().stream()

            .filter(policy::canBeClosed)

            .forEach(invoice -> {

                invoice.close();

                invoices.save(invoice);

            });

    }

}

```

> [!important] Senior-нюанс

> Hexagonal architecture не означает «завести интерфейс на каждый repository». Интерфейс нужен, когда он выражает порт бизнеса или реально изолирует volatile dependency. Если интерфейс просто зеркалит Spring Data repository, это ceremony.

---

### Architecture review checklist

| Блок          | Вопросы                                                                  |
| ------------- | ------------------------------------------------------------------------ |
| Requirements  | Какие business goals, SLO, ограничения и non-goals?                      |
| Invariants    | Что нельзя нарушить при retry, timeout, partial failure?                 |
| Boundaries    | Где ownership, data boundary, transaction boundary, security boundary?   |
| Data          | Где source of truth, кто владеет schema, как делаются migrations?        |
| APIs          | Какие contracts, versioning, compatibility и error model?                |
| Async         | Где events, ordering, duplicates, idempotency, DLQ, replay?              |
| Consistency   | Где strong consistency, где eventual, где compensation?                  |
| Resilience    | Timeouts, retries, circuit breaker, bulkhead, rate limits, backpressure? |
| Observability | SLIs, dashboards, alerts, traces, business metrics, audit logs?          |
| Operations    | Deployment, rollback, runbook, capacity, incident response?              |
| Security      | AuthN/AuthZ, secrets, PII, encryption, audit, supply chain?              |
| Cost          | Unit economics, storage growth, traffic cost, team cost?                 |
| Evolution     | ADR, deprecation, migration path, fitness functions?                     |

---

## Senior answer (30-60 секунд на собесе)

Software Architecture — это набор структурных решений о границах, взаимодействиях, данных, quality attributes и правилах эволюции системы. Это не диаграмма и не выбор фреймворка.

В production архитектура нужна, чтобы система выдерживала изменения: новые команды, новые требования, рост нагрузки, инциденты, compliance, миграции и смену технологий. Внутри это работает через явные boundaries, ADR, C4/arc42 documentation, contracts, operational ownership и fitness functions, которые не дают архитектуре расползаться.

Ломается архитектура обычно не резко, а постепенно: shared database, cyclic dependencies, DTO leakage, distributed monolith, отсутствие ownership, sync chains, hidden coupling, inconsistent error handling и отсутствие observability. Trade-off в том, что архитектурная дисциплина требует времени и ограничений, но снижает стоимость изменений. Не надо применять тяжёлую архитектуру там, где достаточно простого modular monolith и понятных package boundaries.

---

## Production case

Симптом: checkout-команда в e-commerce проекте стала выпускать изменения всё медленнее. Любая правка в оплате ломала доставку, скидки или уведомления. Инциденты были разными, но root cause повторялся: сервисы формально были микросервисами, но фактически жили как distributed monolith.

Наблюдения:

- `order-service`, `payment-service`, `delivery-service` и `notification-service` ходили напрямую в одну shared PostgreSQL schema;

- события Kafka содержали внутренние JPA-like DTO, которые менялись без versioning;

- retry policy была разной в каждом сервисе;

- заказ создавался через sync chain: order → payment → delivery → notification;

- при падении delivery payment уже мог быть captured;

- on-call не понимал, кто владеет инвариантом «оплаченный заказ должен иметь финальный статус»;

- dashboards были технические, но не было business metrics: stuck orders, duplicate captures, missing notifications.

Гипотезы сначала были локальные: плохой код, нехватка тестов, Kafka lag, медленная БД. Проверка показала, что проблема архитектурная:

- построили C4 Container diagram и sequence diagram critical flow;

- собрали dependency graph по сервисам и database tables;

- подняли incident history за 3 месяца;

- нашли 11 прямых cross-service table usages;

- нашли 4 разных способа retry payment callback;

- нашли 3 разных формата `OrderStatus`;

- проверили production traces: p99 checkout зависел от самого медленного downstream.

Root cause: границы сервисов были нарезаны по техническим сущностям, а не по business capabilities. Данные не имели владельца. События не были контрактами. Не было ADR и fitness functions. Микросервисная форма была, но архитектурной автономии не было.

Фикс делали не «переписать всё», а через evolution plan:

1. Зафиксировали ownership: `order-service` владеет order lifecycle, `payment-service` владеет payment attempts и provider callbacks.

2. Запретили новые cross-service SQL-зависимости через grants и review rule.

3. Ввели public events: `OrderCreated`, `PaymentAuthorized`, `PaymentCaptured`, `OrderFinalized`.

4. Добавили idempotency keys для payment operations.

5. Перевели critical side effects на [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]].

6. Заменили часть sync chain на event-driven flow.

7. Добавили reconciliation job для зависших заказов.

8. Добавили dashboards: stuck orders, payment duplicate attempts, event publishing lag, DLQ size.

9. Завели ADR: почему не distributed transaction, почему outbox, почему ownership через schemas.

10. Добавили ArchUnit и contract tests как fitness functions.

Результат: checkout стал менее «быстрым на happy path» на бумаге, но production стал стабильнее. p99 перестал зависеть от notification downstream, количество stuck orders снизилось, rollback релизов стал безопаснее, новые изменения перестали требовать синхронного релиза четырёх сервисов.

> [!success] Главный урок

> Архитектура лечится не диаграммой, а изменением ownership, contracts, data boundaries, deployment rules и production feedback loops.

---

## Что упускают на Middle, но обязаны знать на Senior

### 1. Архитектура — это trade-offs, а не best practices

Middle часто ищет «правильный паттерн». Senior спрашивает: какое требование двигает решение, какая цена, что будет через год, как откатиться, что измеряем.

Пример: microservices дают независимый delivery, но добавляют distributed transactions, observability cost, versioning, network failures и platform requirements.

---

### 2. Boundaries важнее технологий

Можно использовать Spring Boot, Kafka и Kubernetes и всё равно получить distributed big ball of mud.

Senior проверяет:

- кто владеет данными;

- кто владеет API;

- кто отвечает за SLO;

- кто принимает breaking change;

- кто чинит инцидент ночью;

- где запрещён direct access.

---

### 3. Quality attributes конфликтуют друг с другом

Availability может конфликтовать с consistency. Security может конфликтовать с usability. Performance может конфликтовать с modifiability. Cost может конфликтовать с redundancy.

Senior не говорит «сделаем всё». Senior говорит: «здесь выбираем strong consistency, потому что double charge недопустим; здесь выбираем eventual consistency, потому что notification можно доставить позже».

---

### 4. Documentation должна быть executable или operationally useful

Диаграмма, которую никто не обновляет, быстро превращается в мусор. Хорошая архитектурная документация связывается с:

- ADR;

- code ownership;

- runbooks;

- contract tests;

- dashboards;

- package rules;

- migration rules.

---

### 5. Архитектура без observability — гипотеза, а не факт

Если нет SLI/SLO, traces, business counters и alerting, нельзя доказать, что архитектура работает. Senior связывает design decisions с production signals.

---

### 6. AI/RAG — это не «добавить LLM endpoint»

Современная архитектура должна учитывать:

- data lineage;

- prompt/version tracking;

- evaluation pipeline;

- vector index refresh;

- privacy/PII;

- hallucination risk;

- human-in-the-loop;

- cost per request;

- fallback when provider is down.

---

### 7. Architecture governance должна быть lightweight

Если governance — это комитет на 2 недели, команды будут обходить процесс. Если governance — это ADR + fitness functions + platform paved road + review для high-risk decisions, она помогает, а не тормозит.

---

## Типичные ошибки и антипаттерны

### 1. Distributed monolith

Признаки:

- сервисы деплоятся отдельно, но релизятся синхронно;

- у всех общий database schema;

- breaking change требует созвона 5 команд;

- события являются internal DTO;

- нет независимого ownership;

- один downstream ломает весь user flow.

Как исправлять:

- начать с ownership map;

- разделить schema ownership;

- ввести contracts/events versioning;

- убрать sync chain из critical path;

- добавить outbox/idempotency;

- ввести contract tests.

---

### 2. Premature microservices

Выглядит «современно», но вредит:

| Симптом                               | Почему плохо                                      |
| ------------------------------------- | ------------------------------------------------- |
| Одна команда поддерживает 20 сервисов | Cognitive load выше пользы от независимости       |
| Нет platform team                     | Каждая команда изобретает deploy/logging/security |
| Нет contract testing                  | Любой deploy может сломать consumer               |
| Нет distributed tracing               | Инциденты расследуются по grep в логах            |
| Общая БД                              | Сервисные границы декоративные                    |

Лучше начать с modular monolith и enforce boundaries.

---

### 3. Архитектура по слоям вместо business capabilities

Плохо:

```mermaid

flowchart TD

  A[User Service] --> B[Order Service]

  B --> C[Payment Service]

  C --> D[Delivery Service]

  D --> E[Notification Service]

```

Это может быть нормальным sequence flow, но если каждый сервис — просто технический слой для одного use case, получится sync chain с плохой reliability.

Лучше думать capabilities:

```mermaid

flowchart TD

  A[Checkout Context] --> B[Payment Context]

  A --> C[Fulfillment Context]

  A --> D[Customer Communication Context]

  B --> E[Payment Provider]

  C --> F[Warehouse]

  D --> G[Email Push SMS]

```

---

### 4. Shared database как интеграционный слой

Плохо:

```java

package demo.delivery;



import java.sql.Connection;

import java.sql.PreparedStatement;

import java.sql.SQLException;



class DeliveryRepository {

    void markOrderReadyForDelivery(Connection connection, long orderId) throws SQLException {

        try (PreparedStatement statement = connection.prepareStatement(

                "update orders set status = 'READY_FOR_DELIVERY' where id = ?")) {

            statement.setLong(1, orderId);

            statement.executeUpdate();

        }

    }

}

```

Проблема: delivery context напрямую меняет таблицу order context. Это ломает ownership, migrations, audit, invariants и возможность независимо менять order model.

Лучше: публичная команда/API/event контракты между contexts.

---

### 5. ADR отсутствуют или пишутся постфактум

Плохой ADR: «Выбрали Kafka, потому что она масштабируемая».

Хороший ADR фиксирует:

- какой был context;

- какие alternatives;

- почему rejected;

- какие consequences;

- какой review trigger.

---

### 6. Все решения reversible только в презентации

Если migration path не описан, решение фактически irreversible.

Senior должен задавать вопросы:

- как откатить;

- как сделать dual-write/dual-read временно;

- как мигрировать данные;

- как проверить consistency;

- как выключить старый путь;

- сколько времени будет жить compatibility layer.

---

### 7. Observability добавляют в конце

Плохо: сначала проектируем architecture, потом «добавим Grafana».

Правильно: для каждого critical flow сразу определить:

- SLI;

- business metric;

- trace boundaries;

- log correlation id;

- alert condition;

- runbook;

- owner.

---

## Практика руками

1. **Сделай C4 для существующей системы.**

   Возьми любой сервис из своего проекта. Нарисуй Context и Container diagrams. Проверяемый результат: понятно, кто users, какие external systems, где deployable units и storage.

2. **Напиши 3 ADR.**

   Один про storage choice, один про sync vs async communication, один про deployment/runtime. Проверяемый результат: у каждого ADR есть context, decision, consequences, alternatives и review trigger.

3. **Добавь ArchUnit fitness function.**

   Проверь, что `domain` не зависит от Spring, а `web` не зависит от `repository`. Проверяемый результат: тест падает при нарушении package boundary.

4. **Проведи architecture smell review.**

   Найди shared database access, cyclic dependencies, sync chains, missing timeouts, DTO leakage, отсутствие ownership. Проверяемый результат: список risks с severity и mitigation.

5. **Сделай quality attribute scenario.**

   Например: «при падении payment provider checkout не должен терять заказ». Проверяемый результат: stimulus, environment, response, response measure.

6. **Собери ownership map.**

   Для каждого сервиса/модуля укажи owner, data owner, SLO owner, on-call, API contracts, dashboards. Проверяемый результат: видно, где ownership отсутствует.

7. **Сравни modular monolith и microservices для одного продукта.**

   Опиши decision matrix: team size, deployment frequency, consistency, scaling, operational maturity. Проверяемый результат: обоснованный выбор, а не вкусовщина.

8. **Сделай architecture review checklist для своего проекта.**

   Используй блок выше и адаптируй под стек. Проверяемый результат: чеклист можно применить на pull request или design review.

---

## Interview questions

1. Что такое software architecture и чем она отличается от low-level design?

2. Чем architecture отличается от system design на интервью?

3. Какие quality attributes ты обычно уточняешь перед выбором архитектуры?

4. Что такое architectural driver? Приведи пример.

5. Когда modular monolith лучше microservices?

6. Какие признаки distributed monolith?

7. Что такое bounded context и почему он не равен микросервису?

8. Как ты определяешь service boundary?

9. Что такое data ownership и почему shared database опасна?

10. Что такое ADR и когда его стоит писать?

11. Чем C4 полезнее хаотичной box-and-arrow диаграммы?

12. Когда достаточно Context и Container диаграмм без Component/Code?

13. Что такое architecture fitness function?

14. Как enforce-ить архитектуру в Java-проекте?

15. Как связаны architecture и observability?

16. Как ты проектируешь архитектуру под SLO?

17. Как понять, что архитектура стала слишком сложной?

18. Какие architectural smells ты ищешь на ревью?

19. Почему «event-driven» не всегда уменьшает coupling?

20. Как оценить trade-off между consistency и availability?

21. Как проектировать миграцию из монолита в сервисы?

22. Что такое strangler fig pattern?

23. Как делать architecture governance без бюрократии?

24. Как объяснить бизнесу, почему архитектурный долг надо чинить?

25. Какие решения нельзя принимать без production feedback?

---

## 50 follow-up questions

1. Как понять, что сервисная граница выбрана неправильно?

2. Когда один database per service — вредная догма?

3. Как разделять ownership, если legacy DB уже общая?

4. Какой первый шаг при распиле монолита?

5. Почему package boundary без тестов быстро деградирует?

6. Чем domain boundary отличается от technical layer boundary?

7. Как определить, что module можно вынести в сервис?

8. Когда sync API лучше events?

9. Когда events лучше sync API?

10. Почему event payload не должен быть JPA entity dump?

11. Как версионировать events?

12. Когда нужен schema registry?

13. Почему CQRS не равен Event Sourcing?

14. Когда CQRS оправдан?

15. Когда Event Sourcing создаст больше проблем, чем пользы?

16. Какой architecture decision стоит фиксировать в ADR?

17. Когда ADR нужно supersede, а не редактировать?

18. Как сделать ADR полезным для on-call?

19. Какую диаграмму показать product manager?

20. Какую диаграмму показать backend developer?

21. Какую диаграмму показать SRE?

22. Как не превратить arc42 в мёртвую документацию?

23. Как architecture review отличается от code review?

24. Какие метрики показывают, что архитектура мешает delivery?

25. Как измерить modifiability?

26. Что такое connascence и почему это полезно архитектору?

27. Как циклические зависимости проявляются в runtime?

28. Почему distributed transaction часто не лучший ответ?

29. Когда Saga Pattern лучше 2PC?

30. Когда Outbox Pattern обязателен?

31. Как проектировать retry policy как architectural concern?

32. Как timeout budget влияет на service decomposition?

33. Почему один shared thread pool может быть архитектурным риском?

34. Как bulkhead связан с service boundary?

35. Как архитектура меняется при multi-region?

36. Когда active-active слишком дорого?

37. Как выбрать между PostgreSQL, MongoDB и DynamoDB архитектурно?

38. Когда Redis cache ухудшает correctness?

39. Как проектировать cache invalidation как часть архитектуры?

40. Какие architecture decisions влияют на security posture?

41. Почему auth в gateway недостаточно?

42. Где должна жить authorization logic?

43. Как учитывать PII/data retention в архитектуре?

44. Как AI/RAG меняет data architecture?

45. Как проектировать fallback для LLM provider outage?

46. Как оценить cost architecture decision?

47. Что такое platform paved road?

48. Когда platform team помогает, а когда становится bottleneck?

49. Как architectural fitness functions связаны с CI/CD?

50. Как понять, что пора пересматривать архитектурное решение?

---

## Шпаргалка на 30 секунд

- Architecture = boundaries + quality attributes + trade-offs + decisions + evolution rules.

- Начинай с business drivers, invariants, SLO, constraints, team topology и risk appetite.

- Главный риск Senior-level: distributed monolith, shared database, hidden coupling, no ownership, no observability.

- C4 показывает структуру, ADR фиксирует решения, arc42 структурирует документацию, fitness functions не дают архитектуре расползаться.

- Modular monolith часто лучше ранних микросервисов, если нет зрелой platform/observability/ownership culture.

- Архитектурное решение должно иметь consequences, alternatives, rollback/migration path и review trigger.

---

## Что почитать дальше

### Официальные и англоязычные источники

1. [C4 Model — official site](https://c4model.com/) — базовая модель визуализации architecture: Context, Container, Component, Code.

2. [arc42 Template Overview](https://arc42.org/overview) — практичный шаблон архитектурной документации, хорошо ложится на долгоживущие системы.

3. [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) — шесть pillars для cloud workloads: operational excellence, security, reliability, performance efficiency, cost optimization, sustainability.

4. [Azure Well-Architected Framework](https://learn.microsoft.com/en-us/azure/well-architected/) — quality-driven framework для архитектурных решений и review.

5. [SEI ATAM Collection](https://www.sei.cmu.edu/library/architecture-tradeoff-analysis-method-collection/) — как оценивать architecture через quality attributes и trade-offs.

6. [Google SRE Book — Service Level Objectives](https://sre.google/sre-book/service-level-objectives/) — как связать architecture с SLI/SLO и reliability decisions.

7. [Martin Fowler — Microservices](https://martinfowler.com/articles/microservices.html) — классическое объяснение микросервисного архитектурного стиля.

8. [Martin Fowler — Microservice Trade-Offs](https://martinfowler.com/articles/microservice-trade-offs.html) — почему микросервисы не бесплатны и когда они вредят.

9. [Martin Fowler — Architecture Decision Record](https://martinfowler.com/bliki/ArchitectureDecisionRecord.html) — короткое объяснение ADR и правил ведения.

10. [Thoughtworks — Architectural Fitness Function](https://www.thoughtworks.com/radar/techniques/architectural-fitness-function) — как автоматизировать архитектурную governance.

11. [Building Evolutionary Architectures, 2nd Edition](https://www.thoughtworks.com/insights/books/building-evolutionaryarchitectures-second-edition) — про эволюционную архитектуру, fitness functions и granularity.

### Русскоязычные ресурсы

1. [Хабр — Нотация моделирования архитектуры C4](https://habr.com/ru/articles/778726/) — хороший русский вход в C4 с примерами.

2. [Хабр — Как описать архитектуру продукта по нотации C4](https://habr.com/ru/articles/565658/) — практический разбор описания архитектуры через C4.

3. [Хабр — Модель C4 в Structurizr](https://habr.com/ru/articles/886194/) — полезно, если хочешь держать diagrams-as-code.

4. [Хабр — ADR: фиксируем архитектурные решения](https://habr.com/ru/articles/942236/) — свежий русскоязычный материал по Architecture Decision Records.

5. YouTube: `The C4 Model Simon Brown` — первоисточник от автора C4.

6. YouTube: `Building Evolutionary Architectures Neal Ford` — сильный доклад про архитектуру, которая выдерживает изменения.

7. YouTube: `Software Architecture The Hard Parts Neal Ford Mark Richards` — про trade-offs, boundaries и сложные решения.

8. YouTube RU: `C4 model архитектура ПО`, `ADR архитектурные решения`, `evolutionary architecture Neal Ford перевод/конспект` — искать лучше по этим точным запросам, потому что названия русских роликов часто меняются.

---

## Недостающие смежные темы

- Modular Monolith — отдельная заметка нужна, потому что это лучший default для многих Java/Spring систем до микросервисов.

- DDD Bounded Contexts — без bounded contexts сложно выбирать сервисные границы.

- [[10_Architecture/Architecture Master Map|Architecture Decision Records]] — ADR стоит вынести отдельно с шаблонами и примерами хороших/плохих решений.

- C4 and arc42 — документация архитектуры заслуживает отдельной практической заметки.

- Architecture Fitness Functions — ArchUnit, contract tests, SLO checks и governance через CI.

- Microservices Trade-offs — отдельная тема про стоимость микросервисов, а не только плюсы.

- Evolutionary Architecture — как проектировать систему, которая меняется через fitness functions и incremental migrations.

- Platform Engineering — в 2026 Senior/Lead часто должен понимать paved roads, golden paths и developer platform.

- AI RAG Architecture — современные backend-системы всё чаще включают LLM/RAG-контур, где важны evals, data governance и cost control.

- FinOps for Backend Engineers — cost стал архитектурным constraint, особенно в cloud/Kafka/Kubernetes/AI workloads.
