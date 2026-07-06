---
type: skill
area: System Design
level: senior
status: weak
current_score: 1
target_score: 4
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - system-design
related:
---

  - "[[09_System_Design/Capacity Estimation|Capacity Estimation]]"

  - "[[09_System_Design/API Design|API Design]]"

  - "[[07_Databases/Database Master Map|Database Master Map]]"

  - "[[09_System_Design/SQL vs NoSQL Choice|SQL vs NoSQL Choice]]"

  - "[[09_System_Design/Caching Strategy|Caching Strategy]]"

  - "[[09_System_Design/Rate Limiter Design|Rate Limiter Design]]"

  - "[[08_Integration_Kafka_Redis/Circuit Breaker Retry Timeout Backoff|Circuit Breaker Retry Timeout Backoff]]"

  - "[[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]]"

  - "[[08_Integration_Kafka_Redis/Saga Pattern|Saga Pattern]]"

  - "[[08_Integration_Kafka_Redis/Kafka Master Map|Kafka Master Map]]"

  - "[[08_Integration_Kafka_Redis/Kafka Delivery Semantics|Kafka Delivery Semantics]]"

  - "[[08_Integration_Kafka_Redis/Redis Caching Patterns|Redis Caching Patterns]]"

  - "[[08_Integration_Kafka_Redis/gRPC Basics|gRPC Basics]]"

  - "[[08_Integration_Kafka_Redis/WebSocket|WebSocket]]"

  - "[[06_Spring_Enterprise/Spring Testing Strategy|Spring Testing Strategy]]"

  - "[[12_Observability_Production/Observability Master Map|Observability Master Map]]"

---

# System Design Master Map

## TL;DR

System Design на Senior Java Backend — это не «нарисовать микросервисы», а доказать, что система выдержит заданную нагрузку, сохранит ключевые инварианты, переживёт отказы и останется понятной для разработки и эксплуатации.

Хороший дизайн начинается с требований, capacity math и consistency model. Технологии выбираются после этого: API, storage, cache, messaging, resilience, observability, rollout и operational playbook.

Версия в этой заметке: 2026, Java 21+, Spring Boot 3.x/4.x, Kubernetes/cloud-native, PostgreSQL/Kafka/Redis как частый backend-стек, плюс современные требования к AI/RAG-интеграциям, cost control и platform engineering.

---

## Mental model

Представь system design как проектирование аэропорта.

Нельзя начать с фразы: «поставим 12 терминалов, Kafka, Redis и Kubernetes». Сначала нужно понять: сколько пассажиров в час, какие рейсы международные, сколько багажных лент, где паспортный контроль, что делать при задержке рейса, как эвакуировать людей, где узкие места, сколько стоит простой, какие зоны нельзя смешивать по безопасности.

В backend это то же самое:

- пассажиры — requests/events/jobs;

- паспортный контроль — auth, authorization, fraud, validation;

- багажная лента — async processing, queues, retry, DLQ;

- табло рейсов — observability, metrics, alerting;

- пожарный сценарий — failover, degradation, incident response;

- VIP-зона — high-priority traffic, rate limits, QoS;

- таможня — compliance, audit, data retention;

- план расширения аэропорта — schema evolution, partitioning, sharding, migration strategy.

Где метафора ломается так же, как реальная система:

> [!warning] Границы модели

> - Если ты увеличил число терминалов, но оставил одну багажную ленту, throughput не вырос. В системе это один shared database, один hot partition, один external API или один synchronized block.

> - Если ты пустил пассажиров через запасной вход без паспортного контроля, security boundary сломана. В системе это bypass gateway, internal endpoint без auth или admin API без audit.

> - Если ты посадил людей в самолёт до завершения проверки багажа, rollback уже невозможен. В системе это external side effect до commit транзакции.

> - Если один задержанный рейс блокирует весь аэропорт, нет bulkhead isolation. В системе это shared thread pool, shared DB pool или retry storm.

---

## Как это работает внутри

### Главная карта темы

```mermaid
mindmap
  root((System Design Master Map))
    Requirements
      Functional requirements
        Core use cases
        User flows
        Admin flows
        Edge cases
      Non-functional requirements
        Availability
        Latency
        Throughput
        Durability
        Scalability
      Constraints
        Budget
        Timeline
        Team expertise
        Existing systems
        Compliance
      SLIs / SLOs
        Availability SLO
        Latency SLO
        Error rate
        Throughput
      Invariants
        Data correctness
        Business rules
        Consistency boundaries
      Failure modes
        Service failure
        Database failure
        Network partition
        Dependency timeout
        Traffic spike

    Capacity estimation
      Users
        DAU
        MAU
        Concurrent users
      Traffic
        RPS
        QPS
        Peak factor
        Read/write ratio
      Storage
        Storage per day
        Retention
        Index overhead
        Backup growth
      Network
        Bandwidth
        Ingress
        Egress
        CDN traffic
      Cost model
        Compute cost
        Storage cost
        Network cost
        Observability cost

    API design
      REST
        Resources
        Status codes
        Error format
      gRPC
        Protobuf
        Service contracts
        Deadlines
      WebSocket
        Real-time updates
        Connection lifecycle
      Async events
        Event contracts
        Schema evolution
      Compatibility
        Versioning
        Backward compatibility
        Deprecation
      Idempotency
        Idempotency-Key
        Safe retries
        Duplicate handling

    Data design
      SQL
        PostgreSQL
        MySQL
        Transactions
        Constraints
      NoSQL
        Key-value
        Document
        Wide-column
        Search
        Time-series
        Vector
      Indexes
        B-tree
        Hash
        GIN
        Composite indexes
      Partitioning
        Range partitioning
        Hash partitioning
        Sharding
      Replication
        Leader-follower
        Multi-leader
        Quorum
      Consistency
        Strong consistency
        Eventual consistency
        Read-your-writes
      Retention
        TTL
        Archiving
        Cold storage

    Performance
      Caching
        Local cache
        Redis
        CDN
        Cache invalidation
      Query optimization
        Indexes
        Explain analyze
        Pagination
        Avoid N plus 1
      Traffic control
        Backpressure
        Batching
        Rate limiting
        Load shedding
      Hot spots
        Hot keys
        Hot partitions
        Celebrity problem
      Latency optimization
        Parallel calls
        Async processing
        Connection pooling

    Reliability
      Timeout
        Client timeout
        Server timeout
        DB timeout
      Retry
        Exponential backoff
        Jitter
        Retry budget
      Circuit breaker
        Closed
        Open
        Half-open
      Bulkhead
        Thread pool isolation
        Connection isolation
      Graceful degradation
        Fallback
        Partial response
        Read-only mode
      Disaster recovery
        Backup
        Restore
        RTO
        RPO
      Multi-AZ
      Multi-region

    Async architecture
      Kafka
        Topics
        Partitions
        Consumer groups
        Offsets
      RabbitMQ
        Exchanges
        Queues
        Routing
        Acknowledgements
      Outbox pattern
        Atomic DB write
        Event publishing
        Relay process
      Saga
        Choreography
        Orchestration
        Compensation
      DLQ
        Poison messages
        Retry policy
        Manual replay
      Ordering
        Per-key ordering
        Partition key
      Delivery semantics
        At-most-once
        At-least-once
        Exactly-once myths
        Idempotent consumers

    Operations
      Observability
        Logs
        Metrics
        Traces
        Correlation ID
      Alerting
        Symptom-based alerts
        SLO alerts
        Error budget
      Runbooks
        Incident steps
        Rollback steps
        Escalation
      Deployments
        Blue-green
        Canary
        Rolling update
        Feature flags
      Migrations
        Backward-compatible DB changes
        Expand-contract pattern
        Zero-downtime migration
      Capacity planning
        Load testing
        Stress testing
        Headroom
      Incident response
        Detection
        Mitigation
        Postmortem

    Security
      AuthN
        OAuth2
        OIDC
        Sessions
        mTLS
      AuthZ
        RBAC
        ABAC
        Scopes
        Claims
      Token security
        JWT
        Refresh tokens
        Token rotation
      Secrets
        Secret manager
        Rotation
        Least privilege
      Data protection
        PII
        Encryption at rest
        Encryption in transit
        Masking
      Audit
        Audit logs
        Tamper resistance
      Compliance
        GDPR
        SOC2
        PCI DSS

    Modern 2026
      Kubernetes
        Deployments
        Services
        Ingress
        HPA
        Operators
      Platform engineering
        Internal developer platform
        Golden paths
        Self-service infra
      FinOps
        Cost allocation
        Rightsizing
        Autoscaling
      AI / RAG
        Embeddings
        Vector search
        Retrieval quality
        Hallucination control
      Multi-region
        Active-passive
        Active-active
        Data residency
      Edge
        CDN compute
        Regional routing
```

Senior должен держать в голове не список паттернов, а flow принятия решений:

```mermaid

flowchart TD

  A[Clarify requirements] --> B[Define APIs and contracts]

  B --> C[Estimate capacity]

  C --> D[Choose data model and storage]

  D --> E[Define consistency and transactions]

  E --> F[Add cache and async processing]

  F --> G[Design resilience controls]

  G --> H[Design observability and operations]

  H --> I[Check security compliance cost]

  I --> J[Explain trade-offs and alternatives]

```

---

### 1. Что проверяет System Design интервью

| Блок           | Что хотят увидеть                                             | Что считается слабым ответом           |
| -------------- | ------------------------------------------------------------- | -------------------------------------- |
| Requirements   | Умеешь уточнять scope, users, нагрузку, SLO, ограничения      | Сразу рисуешь микросервисы             |
| Capacity math  | Прикидываешь RPS, storage, bandwidth, peak, growth            | Говоришь «возьмём Kafka, она highload» |
| API boundaries | Проектируешь контракты, versioning, idempotency, errors       | Перечисляешь endpoints без semantics   |
| Data design    | Выбираешь storage по access patterns и invariants             | «Postgres надёжный, Mongo гибкая»      |
| Consistency    | Понимаешь where strong consistency is required                | Везде eventual consistency без анализа |
| Reliability    | Учитываешь timeouts, retries, breakers, rate limits, fallback | «Kubernetes перезапустит»              |
| Operations     | Думаешь про metrics, logs, traces, runbooks, deploy, rollback | Нет плана эксплуатации                 |
| Trade-offs     | Объясняешь цену каждого решения                               | Продаёшь один идеальный вариант        |

> [!important] Senior signal

> Хороший ответ постоянно связывает техническое решение с бизнес-инвариантом: «нельзя продать один seat дважды», «нельзя списать деньги дважды», «можно показать старую рекомендацию 5 минут», «уведомление может прийти повторно, но не должно создать повторное действие».

---

### 2. Нормальный порядок ответа на System Design

| Шаг | Что делаешь                     | Пример фразы                                                          |
| --- | ------------------------------- | --------------------------------------------------------------------- |
| 1   | Уточняешь scope                 | «Проектируем MVP или production на multi-region?»                     |
| 2   | Фиксируешь core entities        | «User, booking, payment, inventory, notification»                     |
| 3   | Определяешь invariants          | «Один slot нельзя забронировать дважды»                               |
| 4   | Считаешь нагрузку               | «1000 RPS read, 100 RPS write, peak x5»                               |
| 5   | Рисуешь high-level architecture | «API gateway → services → DB/cache/queue»                             |
| 6   | Разбираешь data model           | «PostgreSQL как source of truth, Redis cache, Kafka events»           |
| 7   | Разбираешь critical flows       | «Create booking, payment callback, cancellation»                      |
| 8   | Покрываешь failures             | «Timeout, retry, idempotency, DLQ, reconciliation»                    |
| 9   | Добавляешь observability        | «SLI, metrics, traces, business counters»                             |
| 10  | Называешь trade-offs            | «Почему не Mongo, почему не sync chain, почему не global transaction» |

---

### 3. Requirements: без этого дизайн случайный

Functional requirements — что система делает. Non-functional requirements — при каких ограничениях она делает это в production.

| Категория    | Вопросы                                            | Почему важно                              |
| ------------ | -------------------------------------------------- | ----------------------------------------- |
| Users        | Кто использует систему, какие роли, какие tenant-ы | Security, isolation, rate limits          |
| Traffic      | RPS/QPS, peak, read/write ratio, burstiness        | Capacity, cache, queue, autoscaling       |
| Latency      | p50/p95/p99, sync vs async path                    | Architecture shape, timeout budget        |
| Availability | SLO, downtime budget, critical path                | Replication, failover, degradation        |
| Consistency  | Где нужна strong consistency, где eventual         | DB choice, transaction boundaries         |
| Data         | Размер entities, growth, retention, PII            | Storage, partitioning, compliance         |
| Geography    | One region, multi-AZ, multi-region                 | Latency, replication, conflict resolution |
| Security     | Auth, audit, fraud, compliance                     | OAuth2/OIDC, encryption, access control   |
| Operations   | Team size, on-call maturity, budget                | Simplicity vs advanced architecture       |

> [!note]

> На собеседовании нельзя тратить 15 минут на уточнения. Достаточно 5-7 сильных вопросов, потом явно зафиксировать assumptions и двигаться дальше.

---

### 4. Capacity estimation: простая математика вместо магии

Capacity нужна не для точности до байта, а чтобы не выбрать архитектуру, которая очевидно не выдержит порядок нагрузки.

| Показатель     | Формула                                          | На что влияет                         |
| -------------- | ------------------------------------------------ | ------------------------------------- |
| Average RPS    | `daily_requests / 86400`                         | Baseline capacity                     |
| Peak RPS       | `average_rps * peak_factor`                      | Autoscaling, DB pool, queues          |
| Write volume   | `write_rps * payload_size * seconds`             | Storage, WAL, replication bandwidth   |
| Cache memory   | `active_keys * avg_value_size / load_factor`     | Redis sizing, eviction policy         |
| Queue backlog  | `incoming_rate - processing_rate`                | Consumer count, lag, SLA              |
| DB connections | `instances * pool_size`                          | Risk of exhausting DB max connections |
| Cost           | `compute + storage + network + managed services` | Architecture affordability            |

Минимальный Java-калькулятор для быстрых оценок:

```java

package demo.systemdesign;



public final class CapacityMath {

    private CapacityMath() {

    }



    public static double averageRps(long requestsPerDay) {

        return requestsPerDay / 86_400.0;

    }



    public static double peakRps(long requestsPerDay, double peakFactor) {

        return averageRps(requestsPerDay) * peakFactor;

    }



    public static double storageGbPerDay(double writesPerSecond, long bytesPerWrite) {

        return writesPerSecond * bytesPerWrite * 86_400 / 1024 / 1024 / 1024;

    }



    public static void main(String[] args) {

        long dailyRequests = 100_000_000;

        double peak = peakRps(dailyRequests, 5.0);

        double storage = storageGbPerDay(2_000, 2048);

        System.out.printf("peak_rps=%.0f storage_gb_per_day=%.2f%n", peak, storage);

    }

}

```

> [!warning]

> Capacity math без assumptions бесполезна. Всегда проговаривай: payload size, compression, peak factor, retention, replication factor, traffic split, cache hit ratio.

Связанные заметки: [[09_System_Design/Capacity Estimation|Capacity Estimation]], [[09_System_Design/Rate Limiter Design|Rate Limiter Design]], [[09_System_Design/Caching Strategy|Caching Strategy]].

---

### 5. API boundary: контракт важнее транспорта

| Выбор          | Когда подходит                                            | Где ломается                                      |
| -------------- | --------------------------------------------------------- | ------------------------------------------------- |
| REST/HTTP JSON | Public API, CRUD, browser/mobile, простая интеграция      | Chatty APIs, strict typing, streaming             |
| gRPC           | Internal service-to-service, low latency, typed contracts | Browser/public API, debugging, proxies            |
| WebSocket      | Realtime updates, chat, collaborative UI                  | Backpressure, sticky sessions, scaling fanout     |
| Kafka events   | Async workflows, decoupling, event history                | Request/response, synchronous validation          |
| Webhooks       | External integrations                                     | Retries, signatures, idempotency, partner outages |
| Batch/file     | Large periodic exchange                                   | Latency, partial failure, reconciliation          |

API design на Senior-уровне — это не только URL-и:

- idempotency key для create/payment/retry-safe операций;

- pagination без offset-degradation на больших таблицах;

- explicit error model, например Problem Details;

- backward-compatible schema evolution;

- authz на resource level, а не только route level;

- timeout budget и cancellation;

- rate limit semantics: per user, per token, per tenant, per IP;

- audit trail для sensitive operations.

Пример idempotency guard на Java:

```java

package demo.systemdesign;



import java.util.Map;

import java.util.concurrent.ConcurrentHashMap;



public final class IdempotencyStore {

    private final Map<String, String> results = new ConcurrentHashMap<>();



    public String executeOnce(String key, java.util.function.Supplier<String> action) {

        return results.computeIfAbsent(key, ignored -> action.get());

    }



    public static void main(String[] args) {

        IdempotencyStore store = new IdempotencyStore();

        String first = store.executeOnce("payment-123", () -> "created");

        String second = store.executeOnce("payment-123", () -> "duplicated");

        System.out.println(first.equals(second));

    }

}

```

> [!danger]

> Это только учебный пример. В production idempotency должна жить в durable storage с TTL, request hash, status machine и concurrency control.

Связанные заметки: [[09_System_Design/API Design|API Design]], [[08_Integration_Kafka_Redis/gRPC Basics|gRPC Basics]], [[08_Integration_Kafka_Redis/WebSocket|WebSocket]], [[09_System_Design/Payment System Design|Payment System Design]].

---

### 6. Data design: source of truth, read models и ownership

Главный вопрос: где находится truth и какие инварианты эта storage обязана защищать.

| Сценарий                        | Базовый выбор                     | Почему                                  |
| ------------------------------- | --------------------------------- | --------------------------------------- |
| Деньги, заказы, бронирования    | PostgreSQL/MySQL/Oracle           | Transactions, constraints, locks, audit |
| Session/cache/ephemeral state   | Redis                             | TTL, low latency, simple key access     |
| Event stream                    | Kafka                             | Ordered append log, replay, fanout      |
| Search                          | Elasticsearch/OpenSearch          | Full-text, relevance, analyzers         |
| Documents with aggregate access | MongoDB                           | Document locality and flexible shape    |
| Time-series metrics             | Prometheus/TSDB/ClickHouse        | Compression, time-window queries        |
| Analytics                       | ClickHouse/BigQuery/Snowflake     | Columnar scans, OLAP workloads          |
| Vector similarity               | pgvector/Milvus/Pinecone/Weaviate | Embedding search, RAG retrieval         |

> [!important]

> Senior не выбирает «одну базу для всего». Senior разделяет write model, read model, search index, cache и analytics pipeline, но не вводит polyglot persistence без причины.

Типовой split:

```mermaid

flowchart LR

  API[API Service] --> DB[(PostgreSQL source of truth)]

  API --> Cache[(Redis cache)]

  DB --> Outbox[(Outbox table)]

  Outbox --> Kafka[(Kafka topics)]

  Kafka --> Search[(Search index)]

  Kafka --> Analytics[(OLAP warehouse)]

  Kafka --> Notifications[Notification service]

```

Связанные заметки: [[07_Databases/Database Master Map|Database Master Map]], [[09_System_Design/SQL vs NoSQL Choice|SQL vs NoSQL Choice]], [[07_Databases/PostgreSQL Indexes|PostgreSQL Indexes]], [[07_Databases/MongoDB Basics|MongoDB Basics]], [[08_Integration_Kafka_Redis/Redis Caching Patterns|Redis Caching Patterns]].

---

### 7. Consistency: где нельзя «потом поправим»

| Требование                   | Пример                                              | Подход                                                 |
| ---------------------------- | --------------------------------------------------- | ------------------------------------------------------ |
| Strong consistency           | Нельзя продать один билет дважды                    | DB transaction, unique constraint, locking/isolation   |
| Monotonic reads              | Пользователь после update должен видеть свой update | Sticky read, read-your-writes, primary read            |
| Eventual consistency         | Search index может обновиться через секунды         | Async event + retry + monitoring lag                   |
| Causal ordering              | Payment captured после authorization                | Partition key, state machine, version check            |
| Exactly-once external effect | Нельзя списать деньги дважды                        | Idempotency key + durable state + reconciliation       |
| Global consistency           | Multi-region balance transfer                       | Avoid if possible, use strong DB/consensus or redesign |

> [!warning]

> «Exactly once» почти всегда локальная гарантия конкретной системы. Kafka EOS не делает exactly-once между Kafka и внешним HTTP/payment provider. Для внешних side effects нужны idempotency, outbox/inbox, state machine и reconciliation.

Связанные заметки: [[07_Databases/Transaction Isolation|Transaction Isolation]], [[06_Spring_Enterprise/Spring Transactions|Spring Transactions]], [[08_Integration_Kafka_Redis/Kafka Delivery Semantics|Kafka Delivery Semantics]], [[08_Integration_Kafka_Redis/Kafka Idempotency|Kafka Idempotency]], [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]], [[08_Integration_Kafka_Redis/Saga Pattern|Saga Pattern]].

---

### 8. Caching: ускорение, которое добавляет инвалидацию

| Pattern        | Когда применять                              | Главный риск                               |
| -------------- | -------------------------------------------- | ------------------------------------------ |
| Cache-aside    | Частые reads, допустима небольшая stale data | Stampede, stale cache                      |
| Read-through   | Cache abstraction управляет load             | Скрытая latency и сложный debug            |
| Write-through  | Нужно обновлять cache синхронно с write      | Write latency, partial failure             |
| Write-behind   | High write throughput                        | Потеря данных при crash, ordering          |
| CDN            | Static/public content, images, assets        | Invalidation, personalized content leakage |
| Local cache    | Ultra-low latency, small hot data            | Inconsistent replicas, memory pressure     |
| Negative cache | Дорогие misses                               | Stale absence, abuse scenarios             |

Кэш нужно проектировать через вопросы:

- что является source of truth;

- какой TTL допустим;

- как инвалидировать;

- что делать при cache outage;

- как защититься от stampede;

- какие keys могут стать hot;

- можно ли отдавать stale response;

- как измерять hit ratio и latency.

Связанные заметки: [[09_System_Design/Caching Strategy|Caching Strategy]], [[08_Integration_Kafka_Redis/Redis Caching Patterns|Redis Caching Patterns]], [[09_System_Design/Rate Limiter Design|Rate Limiter Design]].

---

### 9. Async architecture: decoupling не отменяет consistency

Async нужен, когда sync chain делает систему хрупкой, медленной или слишком связанной.

| Use case             | Что использовать          | Senior-нюанс                                    |
| -------------------- | ------------------------- | ----------------------------------------------- |
| Domain events        | Kafka                     | Event contract, schema evolution, replay        |
| Task queue           | RabbitMQ/SQS/Kafka        | Retry, DLQ, visibility timeout/offset semantics |
| Reliable DB-to-event | Outbox                    | Avoid dual writes                               |
| Long workflow        | Saga/orchestrator         | Compensation, state machine, timeout            |
| Notifications        | Queue + provider adapters | Dedup, rate limits, provider fallback           |
| Analytics stream     | Kafka/CDC                 | Backfill, ordering, late events                 |

Async flow с outbox:

```mermaid

sequenceDiagram

  participant API as API Service

  participant DB as PostgreSQL

  participant Relay as Outbox Relay

  participant Kafka as Kafka

  participant C as Consumer

  API->>DB: transaction: update aggregate + insert outbox

  DB-->>API: commit

  Relay->>DB: read unpublished outbox rows

  Relay->>Kafka: publish event

  Kafka-->>Relay: ack

  Relay->>DB: mark published

  Kafka->>C: deliver event

  C->>C: idempotent handling

```

Связанные заметки: [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]], [[08_Integration_Kafka_Redis/Saga Pattern|Saga Pattern]], [[08_Integration_Kafka_Redis/Kafka Master Map|Kafka Master Map]], [[08_Integration_Kafka_Redis/RabbitMQ Basics|RabbitMQ Basics]].

---

### 10. Reliability controls: timeout сначала, retry потом

| Control              | Что делает                               | Где ошибаются                                                |
| -------------------- | ---------------------------------------- | ------------------------------------------------------------ |
| Timeout              | Ограничивает ожидание                    | Ставят только connect timeout, забывают read/request timeout |
| Retry                | Повторяет transient failures             | Ретраят non-idempotent операции                              |
| Backoff + jitter     | Размазывает retry load                   | Делают fixed retry и получают retry storm                    |
| Circuit breaker      | Быстро режет calls к больному dependency | Открывают breaker без fallback/degradation                   |
| Bulkhead             | Изолирует ресурсы                        | Все dependency сидят в одном thread/connection pool          |
| Rate limiter         | Ограничивает входящую/исходящую нагрузку | Лимитируют по IP вместо user/tenant/API key                  |
| Load shedding        | Отбрасывает низкоприоритетный трафик     | Ждут, пока система умрёт полностью                           |
| Graceful degradation | Сохраняет core functionality             | Нет заранее определённых degraded modes                      |

> [!danger]

> Retry без timeout и idempotency — генератор инцидентов. Он увеличивает load ровно в момент, когда dependency уже плохо.

Связанные заметки: [[08_Integration_Kafka_Redis/Circuit Breaker Retry Timeout Backoff|Circuit Breaker Retry Timeout Backoff]], [[09_System_Design/Rate Limiter Design|Rate Limiter Design]], [[09_System_Design/Capacity Estimation|Capacity Estimation]].

---

### 11. Observability: если нельзя увидеть — нельзя эксплуатировать

| Слой     | Что смотреть               | Пример метрик                                   |
| -------- | -------------------------- | ----------------------------------------------- |
| API      | Latency, RPS, errors       | p95/p99, 4xx/5xx, timeout rate                  |
| JVM      | CPU, heap, GC, threads     | GC pause, allocation rate, thread pool queue    |
| DB       | Query latency, locks, pool | slow queries, deadlocks, pool usage             |
| Cache    | Hit ratio, evictions       | Redis latency, memory, keyspace hits            |
| Kafka    | Lag, rebalance, errors     | consumer lag, commit latency, DLQ count         |
| Business | Core outcomes              | paid orders, failed payments, booking conflicts |
| Deploy   | Version health             | error budget burn by version                    |

Senior ответ должен включать:

- SLIs and SLOs;

- dashboards by user journey;

- alerts on symptoms, not only causes;

- distributed tracing for critical paths;

- structured logs with correlation id;

- business reconciliation checks;

- runbooks for top failure modes.

Связанные заметки: [[12_Observability_Production/Observability Master Map|Observability Master Map]], [[06_Spring_Enterprise/Spring Testing Strategy|Spring Testing Strategy]], [[07_Databases/EXPLAIN ANALYZE|EXPLAIN ANALYZE]].

---

### 12. Security and compliance: не добавляется в конце

| Риск                 | Что проектировать сразу                                 |
| -------------------- | ------------------------------------------------------- |
| Broken authorization | Resource-level authorization, ownership checks          |
| Token misuse         | OAuth2/OIDC, audience/issuer validation, token lifetime |
| PII leakage          | Data classification, masking, encryption, log policy    |
| Secret leakage       | Secret manager, rotation, no secrets in config/git/logs |
| Replay attacks       | Nonce, timestamp, signatures, idempotency semantics     |
| Audit gaps           | Immutable audit log for sensitive actions               |
| Supply chain         | Dependency scanning, SBOM, image signing                |
| Multi-tenant bleed   | Tenant isolation in DB, cache keys, metrics and logs    |

> [!important]

> В System Design security — это не «поставим JWT». Нужно показать trust boundaries: client, gateway, service-to-service, DB, queues, admin plane, observability, third-party providers.

Связанные заметки: [[06_Spring_Enterprise/Spring Security JWT OAuth2 OIDC|Spring Security JWT OAuth2 OIDC]], [[09_System_Design/API Design|API Design]], [[09_System_Design/Payment System Design|Payment System Design]].

---

### 13. Deployment and operations: дизайн должен жить после интервью

| Тема               | Что важно                                               |
| ------------------ | ------------------------------------------------------- |
| Rolling deployment | Backward-compatible APIs and DB migrations              |
| Blue-green/canary  | Safe rollout and fast rollback                          |
| Feature flags      | Disable risky behavior without redeploy                 |
| DB migrations      | Expand → migrate → contract                             |
| Kubernetes probes  | Startup/readiness/liveness are different signals        |
| Autoscaling        | Scale by useful metrics, not only CPU                   |
| Disaster recovery  | RPO/RTO, backup restore drills                          |
| Incident response  | Runbooks, owners, escalation, postmortems               |
| Cost control       | Avoid architecture that only works with infinite budget |

Связанные заметки: [[07_Databases/Flyway Liquibase|Flyway Liquibase]], [[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]], [[09_System_Design/Capacity Estimation|Capacity Estimation]], [[06_Spring_Enterprise/Spring Bean Lifecycle|Spring Bean Lifecycle]].

---

### 14. AI/RAG в System Design 2026

AI-фичи всё чаще появляются даже в обычных backend-собеседованиях: не как ML-математика, а как integration/system design.

| Компонент       | Что это                                | Senior-нюанс                                           |
| --------------- | -------------------------------------- | ------------------------------------------------------ |
| Embeddings      | Векторное представление текста/объекта | Versioning model, reindex cost, drift                  |
| Vector search   | Поиск похожих объектов                 | Recall/latency/cost trade-off                          |
| RAG             | Retrieval + LLM generation             | Grounding, prompt injection, citations, freshness      |
| AI gateway      | Обёртка над LLM providers              | Rate limits, fallback, spend limits, audit             |
| Async inference | Долгие AI jobs                         | Queue, dedup, cancellation, retries                    |
| Evaluation      | Проверка качества                      | Golden set, offline/online eval, hallucination metrics |
| Safety          | Guardrails                             | PII redaction, policy checks, data boundaries          |

> [!warning]

> AI integration ломается не из-за отсутствия модели, а из-за latency, cost explosion, missing observability, prompt injection, stale embeddings и отсутствия eval pipeline.

Связанные заметки для добавления в vault: `RAG System Design`, `Vector Search Basics`, `LLM Gateway Design`, `AI Observability and Evaluation`.

---

## Senior answer (30-60 секунд на собесе)

System Design — это процесс проектирования системы под конкретные требования: функциональность, нагрузку, latency, availability, consistency, security, cost и operations.

В production это нужно, чтобы заранее определить critical flows, data ownership, failure modes, scalability bottlenecks и эксплуатационные контуры: monitoring, rollout, rollback, incident response.

Я начинаю с requirements и assumptions, делаю capacity estimation, выделяю core entities и invariants, выбираю API и storage по access patterns, затем проектирую consistency, caching, async processing, resilience и observability. После этого проговариваю trade-offs и альтернативы.

Ломается дизайн, когда технологии выбирают раньше требований, когда не считают capacity, игнорируют transaction boundaries, dual writes, retries, hot keys, DB bottlenecks и operational complexity.

Trade-off всегда между simplicity, correctness, latency, availability, cost and team maturity. Не надо строить микросервисы, Kafka, multi-region и CQRS, если монолит с PostgreSQL и хорошими boundaries решает задачу дешевле и надёжнее.

---

## Production case

Симптом: сервис flash-sale падал в первые минуты распродажи. Kubernetes автоматически поднимал новые pods, но пользователи видели 500/timeout, база уходила в 100% CPU, Redis hit ratio падал, а Kafka lag рос. Команда сначала добавляла replicas, но лучше не становилось.

Гипотезы:

- мало application pods;

- недостаточный Redis cluster;

- медленный PostgreSQL;

- GC pauses;

- внешний payment provider;

- неправильный rate limiting.

Как проверяли:

- сняли p95/p99 latency по endpoint-ам;

- посмотрели DB pool usage и wait time;

- включили `EXPLAIN ANALYZE` для hot queries;

- посмотрели Redis keys и eviction;

- проверили Kafka consumer lag по partition;

- построили trace critical path `reserve item → create order → payment init → publish event`;

- сравнили incoming RPS с реально завершёнными orders/sec.

Root cause оказался не один:

1. Главный endpoint делал read-through cache, но cache key включал случайный tracking parameter. Hit ratio был почти нулевой.

2. При cache miss сервис делал тяжёлый SQL с сортировкой по неиндексированному полю.

3. Retry на payment provider был без jitter и увеличивал нагрузку при timeout.

4. Reserve inventory и publish event были реализованы как dual write: запись в DB commit-илась, а Kafka publish иногда падал.

5. Rate limit был только на gateway по IP, а реальные hot users приходили через NAT/mobile networks.

Фикс:

- нормализовали cache key и добавили TTL + request coalescing против stampede;

- добавили partial index под hot query и keyset pagination;

- ввели rate limit по userId/tenantId/API key, не только по IP;

- поставили timeout budget и retry with exponential backoff + jitter;

- заменили dual write на transactional outbox;

- ввели graceful degradation: каталог можно читать stale 30 секунд, но checkout остаётся strongly consistent;

- добавили business metrics: `reservation_conflict_rate`, `orders_created`, `payment_init_failed`, `outbox_lag_seconds`.

Как предотвратили повтор:

- сделали capacity worksheet для каждого high-traffic endpoint;

- добавили load test в release gate;

- ввели архитектурный checklist: cache key, DB query plan, idempotency, retry policy, outbox, metrics;

- настроили canary release и автоматический rollback по error budget burn;

- провели game day: Redis down, payment timeout, Kafka lag, DB lock contention.

Вывод: проблема была не в «мало Kubernetes replicas», а в отсутствии end-to-end design по performance, consistency and failure handling.

---

## Что упускают на Middle, но обязаны знать на Senior

### 1. Capacity estimation до выбора технологий

Middle часто говорит: «поставим Kafka/Redis/шардирование». Senior сначала считает порядок нагрузки и проверяет, где реально bottleneck: CPU, DB locks, pool, network, hot key, serialization, external API.

---

### 2. Инварианты важнее микросервисов

Если нельзя продать один товар дважды, это должно быть защищено constraint/transaction/lock/idempotency, а не «мы надеемся, что два запроса не придут одновременно».

---

### 3. Dual write — production bug waiting to happen

DB update + Kafka publish + HTTP call нельзя считать атомарной операцией. Нужны outbox, idempotent consumers, reconciliation или изменение flow.

---

### 4. Retry меняет нагрузочную модель

3 retries при 10 000 RPS могут превратить проблему downstream в 40 000 RPS. Senior всегда спрашивает: retry на какие ошибки, с каким timeout, backoff, jitter, budget and idempotency?

---

### 5. Read model может быть eventual, write model часто нет

Можно сделать search eventual. Нельзя сделать eventual проверку уникального seat/payment capture без компенсации и понятной state machine.

---

### 6. Observability — часть дизайна, не DevOps-задача после релиза

Если нет метрик по lag, conflicts, idempotency hits, DLQ, p99, pool wait, reconciliation failures, то система непригодна для on-call.

---

### 7. Микросервисы — не автоматическое масштабирование

Микросервисы добавляют network failures, data consistency, deployments, observability, security boundaries, contract testing. Иногда modular monolith быстрее и надёжнее.

---

### 8. Multi-region — это не «добавить регион»

Multi-region заставляет выбрать между latency, consistency, conflict resolution, data residency, cost and operational complexity.

---

### 9. AI/RAG добавляет latency/cost/safety failure modes

Senior backend должен уметь проектировать AI integration как распределённую систему: queue, cache, spend limits, eval, prompt injection protection, audit, data boundaries.

---

## Типичные ошибки и антипаттерны

### 1. Начинать с микросервисов

Плохо:

```text

User Service, Order Service, Payment Service, Inventory Service, Notification Service,

Gateway, Kafka, Redis, Kubernetes, Elasticsearch.

```

Почему плохо: это inventory технологий, а не дизайн. Не видно ни инвариантов, ни capacity, ни failure handling.

Лучше:

```text

Critical invariant: one inventory item cannot be reserved twice.

Initial design: modular monolith or 2-3 services, PostgreSQL as source of truth,

transactional reserve operation, Redis only for read-heavy catalog, outbox for events.

Split services only when team boundaries/load/deployment cadence justify it.

```

---

### 2. Не проектировать idempotency

Плохо:

```java

package demo.systemdesign;



public class PaymentController {

    private final PaymentGateway gateway;



    public PaymentController(PaymentGateway gateway) {

        this.gateway = gateway;

    }



    public String pay(String orderId, long amount) {

        return gateway.charge(orderId, amount);

    }

}



interface PaymentGateway {

    String charge(String orderId, long amount);

}

```

Почему плохо: клиент может повторить request после timeout, gateway может выполнить charge дважды, а система не отличит retry от новой операции.

Лучше: idempotency key, durable state, request hash, terminal statuses, reconciliation.

---

### 3. Считать cache source of truth

Плохо:

```text

Inventory count лежит в Redis. Если Redis потерял ключ, восстановим потом.

```

Почему плохо: если count влияет на деньги/заказы, потеря cache превращается в потерю бизнес-инварианта.

Лучше: source of truth в transactional storage, Redis — ускоритель или reservation buffer с reconciliation.

---

### 4. Retry без jitter

Плохо:

```java

package demo.systemdesign;



public class BadRetry {

    public String call(RemoteClient client) throws InterruptedException {

        for (int attempt = 0; attempt < 3; attempt++) {

            try {

                return client.call();

            } catch (RuntimeException ignored) {

                Thread.sleep(1000);

            }

        }

        return client.call();

    }

}



interface RemoteClient {

    String call();

}

```

Почему плохо: все clients повторяют одновременно и создают retry storm.

Лучше: timeout budget, exponential backoff, jitter, circuit breaker, idempotency and retry budget.

---

### 5. Offset pagination на больших таблицах

Плохо:

```sql

SELECT * FROM orders ORDER BY created_at DESC LIMIT 50 OFFSET 1000000;

```

Почему плохо: DB всё равно должна пройти большой prefix, latency растёт с глубиной страницы.

Лучше:

```sql

SELECT *

FROM orders

WHERE created_at < :last_seen_created_at

ORDER BY created_at DESC

LIMIT 50;

```

Связанные заметки: [[07_Databases/PostgreSQL Indexes|PostgreSQL Indexes]], [[07_Databases/EXPLAIN ANALYZE|EXPLAIN ANALYZE]], [[09_System_Design/API Design|API Design]].

---

### 6. Синхронная цепочка из 8 сервисов

Плохо:

```text

API → A → B → C → D → E → F → G → H

```

Почему плохо: availability цепочки примерно перемножается, latency складывается, failure domain растёт.

Лучше: критичный sync path оставить коротким, остальное вынести в async events/jobs with idempotency and observability.

---

### 7. Нет плана миграции данных

Плохо:

```text

Добавим NOT NULL колонку и сразу начнём писать новую схему.

```

Почему плохо: rolling deploy может сломать старую версию приложения.

Лучше: expand → dual write/backfill → switch reads → contract.

Связанные заметки: [[07_Databases/Flyway Liquibase|Flyway Liquibase]], [[06_Spring_Enterprise/Spring Testing Strategy|Spring Testing Strategy]].

---

## Практика руками

1. **Сделай capacity sheet для URL shortener.**

   Посчитай RPS, storage, cache size, DB writes/day, bandwidth. Проверяемый результат: markdown-таблица с assumptions и итоговым design decision.

2. **Спроектируй booking flow.**

   Нарисуй sequence diagram: search availability, reserve slot, payment, confirm, cancel. Проверяемый результат: где strong consistency, где eventual, где idempotency.

3. **Разбери retry storm.**

   Возьми 1000 RPS и 3 retries. Посчитай worst-case downstream load при 10%, 30%, 100% failures. Проверяемый результат: таблица и retry policy с jitter.

4. **Сделай API contract для create payment.**

   Опиши endpoint, idempotency key, request hash, status transitions, error codes. Проверяемый результат: OpenAPI-like markdown и state machine.

5. **Построй outbox prototype.**

   PostgreSQL table `orders`, `outbox_events`, Java/Spring transaction, polling relay. Проверяемый результат: при crash между DB commit и publish event не теряется.

6. **Сделай cache failure drill.**

   Спроектируй поведение системы при Redis down: что деградирует, что продолжает работать, какие метрики/алерты. Проверяемый результат: runbook.

7. **Сделай observability checklist.**

   Для `Payment System Design` выпиши SLIs, dashboards, alerts, traces, logs, reconciliation jobs. Проверяемый результат: таблица monitoring coverage.

8. **Сравни modular monolith vs microservices.**

   Для интернет-магазина на 5 разработчиков и 100 RPS сделай ADR. Проверяемый результат: почему преждевременные микросервисы не нужны.

---

## Interview questions

1. Как ты начинаешь System Design интервью, если тема звучит как «спроектируй Booking.com»?

2. Какие вопросы по требованиям ты задашь в первые 5 минут?

3. Как быстро оценить RPS, storage growth и cache memory?

4. Что такое critical path и почему его надо держать коротким?

5. Как выбрать между PostgreSQL, MongoDB, Redis, Kafka и Elasticsearch?

6. Где в системе должен находиться source of truth?

7. Чем availability отличается от reliability?

8. Почему retry без timeout опасен?

9. Почему retry без idempotency опасен?

10. Что такое timeout budget?

11. Когда нужен circuit breaker, а когда достаточно timeout?

12. Чем rate limiting отличается от load shedding?

13. Как защититься от cache stampede?

14. Что делать, если Redis полностью упал?

15. Почему offset pagination плохо работает на больших данных?

16. Когда keyset pagination невозможна или неудобна?

17. Что такое hot key и как его обнаружить?

18. Что такое hot partition в Kafka/DB/sharded storage?

19. Как выбрать partition key?

20. Почему DB connection pool может стать bottleneck при autoscaling pods?

21. Как посчитать максимальное число DB connections при Kubernetes autoscaling?

22. Что такое dual write problem?

23. Почему outbox pattern не даёт magical exactly-once end-to-end?

24. Чем outbox отличается от saga?

25. Что такое compensation в saga и почему это не rollback?

26. Как проектировать payment callback от external provider?

27. Зачем нужен reconciliation job?

28. Чем audit log отличается от application log?

29. Что логировать нельзя?

30. Какие metrics ты добавишь для notification system?

31. Как проектировать DLQ, чтобы она не стала кладбищем сообщений?

32. Когда использовать Kafka, а когда RabbitMQ/SQS?

33. Как проектировать event schema evolution?

34. Что такое backward compatibility для API?

35. Как делать zero-downtime DB migration?

36. Что такое expand → migrate → contract?

37. Как проектировать graceful degradation?

38. Что будет, если downstream стал отвечать медленно, но не падает?

39. Какие SLI/SLO ты задашь для checkout?

40. Почему p99 важнее average latency?

41. Как искать bottleneck: application, DB, cache, network or external API?

42. Как проектировать multi-tenant isolation?

43. Какие trust boundaries есть в обычной backend-системе?

44. Как проектировать API authorization на resource level?

45. Когда multi-region active-active оправдан?

46. Почему multi-region strong consistency дорогая?

47. Как спроектировать RAG feature в existing backend?

48. Какие failure modes есть у LLM provider integration?

49. Как объяснить trade-off между simple monolith и microservices на Senior собесе?

50. Как понять, что дизайн переусложнён?

---

## Дополнительные follow-up вопросы

1. Какие assumptions ты обязательно проговоришь перед high-level diagram?

2. Как меняется дизайн при 10x read traffic?

3. Как меняется дизайн при 10x write traffic?

4. Что делать, если один tenant создаёт 80% нагрузки?

5. Как отличить scaling problem от query design problem?

6. Как понять, что нужен cache, а не index?

7. Как понять, что нужен async queue, а не увеличение timeout?

8. Почему «добавить Kafka» может ухудшить систему?

9. Как проектировать request correlation id через sync и async boundaries?

10. Как проектировать API errors, чтобы клиенты могли безопасно retry?

11. Что должно быть в idempotency table?

12. Какой TTL ставить для idempotency key?

13. Что делать, если idempotency key повторили с другим request body?

14. Как не допустить double booking?

15. Как не допустить double payment capture?

16. Как проектировать read-your-writes UX?

17. Когда stale data допустима?

18. Как ограничить blast radius падающего dependency?

19. Как выбрать между local cache и distributed cache?

20. Что делать с cache invalidation при rolling deploy?

21. Как проектировать bulkhead для thread pools?

22. Как проектировать graceful shutdown consumers?

23. Как понять, что consumer отстаёт из-за processing, а не из-за Kafka?

24. Как проектировать backfill without downtime?

25. Как не сломать старых consumers новым event field?

26. Как проектировать schema ownership?

27. Как хранить PII в event streams?

28. Как проектировать GDPR/right-to-erasure при Kafka retention?

29. Когда использовать CDC?

30. Какие риски у CDC?

31. Как проектировать search index rebuild?

32. Как проектировать rate limit для public API?

33. Почему IP-based rate limit часто плох?

34. Как проектировать admin API?

35. Что такое control plane и data plane?

36. Какие metrics нужны для autoscaling?

37. Почему CPU-based autoscaling может быть недостаточным?

38. Как проектировать SLO для async systems?

39. Как alerting отличается для sync API и async pipeline?

40. Что такое error budget burn rate?

41. Как проектировать canary analysis?

42. Как rollback связан с DB migrations?

43. Как проектировать multi-AZ failover?

44. Как тестировать disaster recovery?

45. Как проектировать cost guardrails?

46. Какие costs у AI/RAG feature растут неожиданно?

47. Как защищаться от prompt injection в RAG?

48. Как мониторить quality AI feature?

49. Как выбрать между managed service и self-hosted?

50. Когда лучше сказать интервьюеру: «я бы не стал усложнять дизайн»?

---

## Шпаргалка на 30 секунд

- Сначала requirements, invariants, SLO, capacity; потом технологии.

- Source of truth должен защищать ключевые бизнес-инварианты.

- Cache ускоряет reads, но добавляет stale data, stampede и invalidation.

- Async снижает coupling, но добавляет ordering, retries, DLQ, idempotency, observability.

- Retry без timeout, backoff, jitter and idempotency — инцидент.

- Kafka/Redis/Kubernetes не заменяют data model, transactions и operational design.

- Senior всегда называет trade-offs, failure modes и план эксплуатации.

- В 2026 добавляй cost, platform constraints, security, AI/RAG failure modes.

---

## Что почитать дальше

1. [Google SRE Book — Part III Practices](https://sre.google/sre-book/part-III-practices/) — capacity planning, reliability practices, incident thinking и production mindset сверх обычного system design.

2. [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) — хороший чеклист по operational excellence, security, reliability, performance, cost и sustainability.

3. [AWS Well-Architected — Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html) — конкретнее про отказоустойчивость, recovery, distributed failures и DR.

4. [AWS Well-Architected — Performance Efficiency Pillar](https://docs.aws.amazon.com/wellarchitected/latest/performance-efficiency-pillar/welcome.html) — как думать про resource choices, scaling, monitoring performance.

5. [Azure Architecture Center — Cloud Design Patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/) — каталог паттернов: retry, circuit breaker, cache-aside, competing consumers, CQRS, health endpoint.

6. [Martin Fowler — Microservices](https://martinfowler.com/articles/microservices.html) — базовая статья про microservice style, boundaries, independent deployability and trade-offs.

7. [Microservices.io — Patterns](https://microservices.io/patterns/) — outbox, saga, API gateway, database per service, reliability patterns.

8. [Designing Data-Intensive Applications, Martin Kleppmann](https://dataintensive.net/) — книга must-read по storage, replication, consistency, distributed systems.

9. [Habr — Проектирование отказоустойчивости IT-систем](https://habr.com/ru/articles/764904/) — русскоязычный обзор resilience-мышления и отказоустойчивости.

10. [Habr — Монолог про отказоустойчивость микросервисных систем](https://habr.com/ru/companies/alfa/articles/753792/) — практичный русскоязычный материал по failure thinking в микросервисах.

11. [Habr — Ultimate System Design Checklist](https://habr.com/ru/articles/966822/) — удобный чеклист тем для повторения перед собеседованием.

12. [JUG.ru / YouTube — Vladimir Maslov, System Design: How to Build a Distributed System](https://www.youtube.com/watch?v=popkBBjbAv8) — хорошее русскоязычное овервью формата system design interview.

13. [Yandex for Backend / YouTube — Road to Highload](https://www.youtube.com/playlist?list=PLKSS_nuTY36iTuvIAeXjvHRoaH_Wabxhn) — русскоязычный highload-плейлист про архитектурное мышление.

14. [HighLoad Channel / YouTube](https://www.youtube.com/@HighLoadChannel) — доклады по реальным highload architecture cases; смотреть выборочно по теме.

---

## Недостающие смежные темы

- [[12_Observability_Production/Observability Master Map|Observability Master Map]] — без отдельной заметки карта system design неполная: SLO, metrics, logs, traces, alerting, runbooks.

- [[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]] — readiness/liveness/startup probes часто ломают production rollout.

- Deployment Strategies — blue-green, canary, rolling update, feature flags, rollback.

- Disaster Recovery RPO RTO — backup/restore, failover, DR drills, multi-region.

- Multi Region Architecture — latency, consistency, conflict resolution, data residency.

- Service Mesh Basics — mTLS, traffic policy, retries/timeouts at infrastructure layer.

- Platform Engineering for Backend — golden paths, internal developer platform, paved roads.

- FinOps for Backend Engineers — cost-aware design, cloud bills, unit economics.

- RAG System Design — retrieval, vector DB, LLM gateway, evaluation, safety.

- Vector Search Basics — embeddings, ANN indexes, recall/latency trade-offs.

- AI Observability and Evaluation — quality metrics, hallucinations, prompt/version tracking.

- [[10_Architecture/Architecture Master Map|Architecture Decision Records]] — как фиксировать design decisions and trade-offs.
