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

  - "[[07_Databases/Database Master Map|Database Master Map]]"

  - "[[07_Databases/PostgreSQL Indexes|PostgreSQL Indexes]]"

  - "[[07_Databases/EXPLAIN ANALYZE|EXPLAIN ANALYZE]]"

  - "[[07_Databases/Transaction Isolation|Transaction Isolation]]"

  - "[[07_Databases/MVCC|MVCC]]"

  - "[[07_Databases/MongoDB Basics|MongoDB Basics]]"

  - "[[08_Integration_Kafka_Redis/Redis Caching Patterns|Redis Caching Patterns]]"

  - "[[09_System_Design/Caching Strategy|Caching Strategy]]"

  - "[[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]]"

  - "[[08_Integration_Kafka_Redis/Saga Pattern|Saga Pattern]]"

  - "[[06_Spring_Enterprise/Testcontainers|Testcontainers]]"

  - "[[09_System_Design/Capacity Estimation|Capacity Estimation]]"

---

# SQL vs NoSQL Choice

## TL;DR

SQL vs NoSQL — это не выбор «старое против нового», а выбор модели данных, гарантий консистентности, способа масштабирования, query patterns, операционной сложности и цены ошибки.

Для большинства business-critical Java backend систем стартовая позиция — relational database, обычно PostgreSQL/MySQL/Oracle. NoSQL выбирают не «потому что много данных», а когда конкретная access pattern, latency/SLA, schema evolution, global distribution или data model плохо ложатся в relational модель.

Senior-ответ: сначала фиксируем invariants и запросы, потом выбираем storage. Не наоборот.

---

## Mental model

Представь два склада.

SQL — это склад с адресной системой, накладными, бухгалтерией и проверкой каждой операции. Каждый товар лежит в зоне, у него есть карточка, связи с поставщиком, партиями, заказами и документами. Можно делать сложные выборки: «все заказы клиентов из региона X, где была частичная оплата, возврат и просрочка доставки». Это медленнее в проектировании, но хорошо защищает от хаоса.

NoSQL — это набор специализированных складов.

Key-value склад выдаёт коробку по точному номеру почти мгновенно. Document склад хранит целую папку клиента в одном месте. Wide-column склад раскладывает события по огромной распределённой ленте. Graph склад быстро отвечает на вопрос «кто с кем связан». Search engine склад ищет по тексту и релевантности. Vector store ищет «похожие смыслы», а не точные значения.

Где метафора ломается так же, как реальные системы:

- если на обычном складе слишком много специальных маршрутов, его начинают партиционировать, шардировать и кэшировать — SQL тоже масштабируется, но не бесплатно;

- если в NoSQL-складе каждый отдел сам придумывает формат коробки, через год никто не знает настоящую схему — schema-less почти всегда превращается в schema-in-code;

- если заказ надо атомарно провести через оплату, баланс, бонусы и аудит, склад без общей транзакционной бухгалтерии вынуждает строить compensation, outbox и idempotency;

- если нужен только быстрый lookup по ключу, SQL с пятью join-ами будет выглядеть как бухгалтерия ради выдачи одной коробки;

- если нужен ad-hoc reporting, NoSQL может превратиться в дорогой ETL в нормальную аналитическую модель.

> [!danger]

> Самая частая ошибка — выбирать базу по бренду, а не по access patterns. «MongoDB гибче» и «PostgreSQL надёжнее» — это не архитектурное решение. Решение начинается с конкретных запросов, объёмов, latency, consistency и failure modes.

---

## Как это работает внутри

Выбор между SQL и NoSQL надо делать не по таблице «плюсы/минусы», а через архитектурную матрицу.

Порядок принятия решения:

1. Опиши domain invariants.

2. Выпиши read/write access patterns.

3. Оцени consistency requirements.

4. Оцени growth: объём, QPS, cardinality, hot keys, retention.

5. Определи query complexity: joins, filters, aggregations, sorting, full-text, graph traversal.

6. Определи operational constraints: backup, restore, migrations, observability, on-call skillset.

7. Определи integration cost для Java/Spring: transactions, pooling, migrations, testing, ORM/driver behavior.

8. Проверь, можно ли закрыть проблему одной primary DB + cache/search/analytics read model, а не вводить polyglot persistence сразу.

```mermaid
mindmap
  root((SQL vs NoSQL Choice))
    Core question
      What data model fits the domain
      What queries must be fast
      What invariants must never break
      What consistency is required
      What scale is expected
      What operations team can support

    SQL fit
      Strong invariants
        Foreign keys
        Unique constraints
        Check constraints
      Complex queries
        Joins
        Aggregations
        Ad-hoc filtering
      ACID transactions
        Multi-row updates
        Multi-table consistency
      Stable schema
      Reporting
      Mature tooling
      Examples
        PostgreSQL
        MySQL
        Oracle

    NoSQL fit
      Massive horizontal scale
      Simple access patterns
      Flexible schema
      High write throughput
      Low-latency key lookups
      Specialized workloads
        Key-value
        Document
        Wide-column
        Graph
        Search
        Time-series
        Vector

    Consistency trade-offs
      Strong consistency
      Eventual consistency
      Read-your-writes
      Monotonic reads
      Conflict resolution
      Idempotency
      Distributed transactions
      Compensating actions

    Data modeling
      SQL
        Normalize first
        Index for queries
        Use constraints
        Optimize with denormalization if needed
      NoSQL
        Model by access pattern
        Denormalize intentionally
        Duplicate data safely
        Choose partition key carefully
        Avoid unbounded collections

    Performance
      SQL
        Indexes
        Query plans
        Connection pool
        Lock contention
        Replication lag
      NoSQL
        Partition distribution
        Hot keys
        Read/write units
        Secondary index limits
        Rebalancing cost

    Java backend
      SQL stack
        JDBC
        JPA Hibernate
        Spring Data JPA
        Flyway Liquibase
        HikariCP
      NoSQL stack
        Spring Data MongoDB
        Spring Data Redis
        Elasticsearch client
        Cassandra driver
        Reactive drivers
      Testing
        Testcontainers
        Contract tests
        Migration tests

    Production risks
      Wrong database for workload
      Hot partitions
      Schema drift
      Dual writes
      Lost updates
      Inconsistent denormalized views
      Backup restore gaps
      Vendor lock-in
      Operational complexity
      Observability blind spots

    Rule of thumb
      Start with PostgreSQL when unsure
      Add NoSQL for specific workload
      Avoid polyglot persistence too early
      Prefer boring technology
      Optimize after access patterns are clear
```

### Главная развилка

| Вопрос                                                                         | Если ответ «да»                              | Обычно ближе                           |
| ------------------------------------------------------------------------------ | -------------------------------------------- | -------------------------------------- |
| Нужны строгие связи, constraints, joins и транзакции между сущностями?         | Деньги, заказы, биллинг, ERP, inventory      | SQL                                    |
| Основной запрос — получить/записать объект по ключу с predictable latency?     | Sessions, tokens, feature flags, carts       | Key-value / Document                   |
| Данные читаются почти всегда как один агрегат?                                 | User profile, catalog item, CMS document     | Document                               |
| Нужна горизонтальная запись с огромным throughput по заранее известным ключам? | Events, metrics, IoT, activity feed          | Wide-column / time-series              |
| Нужен поиск по тексту, relevance, autocomplete, fuzzy matching?                | Catalog search, logs, knowledge base         | Search engine                          |
| Нужны связи many-hop: friends-of-friends, fraud rings, recommendations graph?  | Social graph, IAM graph, fraud               | Graph DB                               |
| Нужен semantic similarity search для AI/RAG?                                   | Embeddings, recommendations, semantic search | Vector store или DB с vector extension |
| Нужны ad-hoc reports от бизнеса завтра утром?                                  | BI, finance, support analytics               | SQL / OLAP                             |

### SQL: что реально даёт relational model

SQL database — это не просто таблицы. Ценность в том, что база становится enforcement boundary:

- primary key и foreign key защищают ссылки;

- unique constraints защищают бизнес-инварианты;

- check constraints фиксируют допустимые значения;

- transactions дают атомарность группы изменений;

- isolation levels управляют конкурентным доступом;

- indexes и optimizer дают сложные выборки;

- migrations позволяют эволюционировать схему контролируемо;

- SQL остаётся общим языком для backend, DBA, BI и support.

> [!note]

> На Senior-собесе хороший default: «Если нет сильного основания выбрать другое хранилище, я выбираю PostgreSQL/MySQL/Oracle как source of truth, а NoSQL добавляю под конкретную read/write модель».

Пример, где SQL естественен:

```sql

CREATE TABLE orders (

    id BIGSERIAL PRIMARY KEY,

    customer_id BIGINT NOT NULL REFERENCES customers(id),

    status TEXT NOT NULL CHECK (status IN ('NEW', 'PAID', 'CANCELLED')),

    total_cents BIGINT NOT NULL CHECK (total_cents >= 0),

    created_at TIMESTAMPTZ NOT NULL DEFAULT now()

);



CREATE UNIQUE INDEX ux_orders_idempotency_key

ON orders(customer_id, idempotency_key)

WHERE idempotency_key IS NOT NULL;

```

Здесь база защищает invariant. Если вынести всё в application code, каждая новая code path может случайно обойти правило.

### NoSQL: что реально значит «не только SQL»

NoSQL — не один тип баз. Это несколько разных моделей с разными trade-offs.

| Тип         | Типичный продукт                       | Сильная сторона                              | Цена                                            |
| ----------- | -------------------------------------- | -------------------------------------------- | ----------------------------------------------- |
| Key-value   | Redis, DynamoDB KV pattern             | Очень быстрый lookup по ключу                | Мало query flexibility                          |
| Document    | MongoDB, Couchbase                     | Агрегат целиком, гибкая структура документа  | Schema drift, сложные cross-document invariants |
| Wide-column | Cassandra, ScyllaDB, HBase             | Масштабная запись и чтение по partition key  | Query-first modeling, сложные ad-hoc queries    |
| Search      | Elasticsearch/OpenSearch               | Full-text, relevance, inverted indexes       | Не source of truth для строгих транзакций       |
| Graph       | Neo4j, JanusGraph                      | Traversals и связи                           | Сложнее ops, не универсальная OLTP-БД           |
| Time-series | TimescaleDB, InfluxDB, Prometheus TSDB | Retention, downsampling, time-window queries | Не универсальная transactional model            |
| Vector      | pgvector, Milvus, Pinecone, Weaviate   | Similarity search по embeddings              | Approximate search, recall/latency trade-off    |

NoSQL часто выигрывает, когда ты заранее знаешь query shape и готов хранить данные в форме ответа. SQL выигрывает, когда query shape меняется и бизнес хочет задавать новые вопросы.

### Почему «schema-less» — ловушка

Document database не означает «схемы нет». Схема всё равно существует:

- в Java classes/records;

- в validation layer;

- в indexes;

- в aggregation pipelines;

- в mobile clients;

- в data migration scripts;

- в BI/ETL downstream.

Разница в том, кто enforcing authority. В SQL многое проверяет database. В document/key-value мире больше ответственности переезжает в application code и contract tests.

```java

package demo;



import java.time.Instant;

import java.util.Map;



public record CustomerDocument(

    String id,

    String email,

    String status,

    Map<String, Object> preferences,

    Instant updatedAt

) {

    public CustomerDocument {

        if (id == null || id.isBlank()) {

            throw new IllegalArgumentException("id is required");

        }

        if (email == null || !email.contains("@")) {

            throw new IllegalArgumentException("valid email is required");

        }

    }

}

```

Этот код не заменяет DB constraints полностью. Он показывает: если база не enforce-ит форму данных, Java-сервис обязан делать это сам.

### Access pattern first

Для NoSQL решение обычно начинается с query table, а не ERD.

| Use case        | Query                                     | Candidate key/model                          | Риск                                  |
| --------------- | ----------------------------------------- | -------------------------------------------- | ------------------------------------- |
| User session    | `getSession(sessionId)`                   | KV: `session:{id}`                           | TTL и eviction policy                 |
| Product page    | `getProduct(productId)`                   | Document by `_id`                            | Document growth, partial updates      |
| User timeline   | `getEvents(userId, from, to)`             | Wide-column: partition=`userId`, sort=`time` | Hot users, partition size             |
| Search catalog  | `search(text, filters)`                   | Inverted index                               | Reindex, eventual consistency         |
| Fraud network   | `findRelatedAccounts(accountId, depth=3)` | Graph traversal                              | Cost of deep traversals               |
| Semantic search | `nearest(embedding, k)`                   | Vector index                                 | Approximate results, stale embeddings |

### Consistency: что проверять до выбора

| Требование                        | SQL default                  | NoSQL default                          | Senior-нюанс                                                |
| --------------------------------- | ---------------------------- | -------------------------------------- | ----------------------------------------------------------- |
| Atomic update одной записи        | Да                           | Обычно да                              | У document DB atomicity часто на уровне документа           |
| Transaction across many rows/docs | Обычно зрелая                | Зависит от продукта                    | Multi-document transaction может быть дороже и ограниченнее |
| Foreign keys                      | Да                           | Обычно нет                             | Referential integrity переезжает в приложение               |
| Unique constraints                | Да                           | Есть не везде/не всегда глобально      | В distributed systems global uniqueness дорогая             |
| Read-your-writes                  | Обычно да в одной primary DB | Зависит от replication/read preference | Multi-region может ломать ожидания                          |
| Strong consistency across regions | Сложно, но возможно          | Часто дорого или недоступно            | CAP/PACELC trade-off не исчезает                            |

> [!warning]

> Если бизнес-инвариант звучит как «этого никогда не должно случиться», сначала проверь, может ли storage enforce-ить это сам. Если не может, цена ошибки переходит в application logic, retries, compensation и reconciler jobs.

### Scaling: что реально означает «масштабируется»

Масштабирование надо разделять:

| Тип scaling     | SQL                                        | NoSQL                                             | Вопрос на Senior                         |
| --------------- | ------------------------------------------ | ------------------------------------------------- | ---------------------------------------- |
| Read scaling    | Read replicas, caching, materialized views | Replicas, denormalized views                      | Насколько stale reads допустимы?         |
| Write scaling   | Partitioning, sharding, batching           | Built-in partitioning/sharding во многих системах | Есть ли hot partition?                   |
| Storage scaling | Partitioning, archiving, compression       | Distributed storage                               | Как делать backup/restore?               |
| Query scaling   | Indexes, optimizer, OLAP offload           | Query-specific modeling                           | Можно ли менять access patterns?         |
| Geo scaling     | Multi-region replication сложнее           | Некоторые NoSQL проще geo-distribute              | Какая consistency нужна между регионами? |

«NoSQL лучше масштабируется» — неполная фраза. Правильно: конкретная NoSQL-система может лучше масштабировать конкретный тип access pattern, если ключи распределены равномерно и consistency requirements позволяют.

### Java/Spring последствия

Выбор DB меняет кодовую базу.

| Решение                  | Java/Spring impact                       | Что проверить                                   |
| ------------------------ | ---------------------------------------- | ----------------------------------------------- |
| PostgreSQL + JPA         | ORM, transactions, migrations, N+1 risks | Query plans, isolation, locks, schema evolution |
| PostgreSQL + JDBC/jOOQ   | Больше явного SQL, меньше ORM magic      | SQL ownership, mapping boilerplate              |
| MongoDB + Spring Data    | Aggregates as documents, repository API  | Indexes, document size, schema validation       |
| DynamoDB SDK             | Query-first model, explicit keys         | Hot keys, capacity, conditional writes          |
| Redis cache              | TTL, serialization, invalidation         | Cache stampede, eviction, stale data            |
| Elasticsearch/OpenSearch | Async indexing, search model             | Eventual consistency, reindex strategy          |
| Cassandra/Scylla         | Query-driven tables                      | Partition key, tombstones, consistency level    |
| Neo4j                    | Graph query model                        | Traversal cost, data ownership                  |

Не надо делать фейковую универсальную abstraction:

```java

package demo;



import java.util.Optional;



public interface CustomerReadModel {

    Optional<CustomerView> findById(String customerId);

}



public record CustomerView(String id, String email, String segment) {

}

```

Такой port нормален, если бизнесу нужна именно операция `findById`. Но плохая идея — делать «универсальный репозиторий», который обещает одинаково работать поверх PostgreSQL, MongoDB и Elasticsearch. У этих систем разные guarantees, consistency, transactions, indexing и failure modes.

### Polyglot persistence

Polyglot persistence — это когда у системы несколько storage models под разные задачи. Например:

- PostgreSQL как source of truth;

- Redis как cache/session store;

- Elasticsearch/OpenSearch как search index;

- Kafka + outbox как delivery boundary;

- S3/object storage для больших blobs;

- ClickHouse/BigQuery для analytics.

```mermaid

flowchart LR

  API[Java Service] --> PG[(PostgreSQL source of truth)]

  API --> R[(Redis cache)]

  PG --> O[Outbox table]

  O --> K[Kafka]

  K --> S[(Search index)]

  K --> A[(Analytics store)]

  API --> B[(Object storage)]

```

Это нормальная architecture, но только если у каждого хранилища есть owner, sync mechanism и failure policy.

### Decision record template

Для Senior/Lead полезно оформлять выбор как ADR.

| Раздел ADR     | Что писать                                                             |
| -------------- | ---------------------------------------------------------------------- |
| Context        | Какие данные, объёмы, access patterns, SLO, constraints                |
| Decision       | Что выбираем и для какой роли: source of truth/cache/search/read model |
| Alternatives   | Какие варианты сравнивали и почему отвергли                            |
| Consequences   | Что станет проще, что станет сложнее                                   |
| Failure modes  | Как база ведёт себя при network partition, node loss, lag, overload    |
| Migration plan | Как выйти из решения, если growth assumptions не сработают             |
| Observability  | Какие метрики, логи, traces и dashboards нужны                         |

---

## Senior answer (30-60 секунд на собесе)

SQL и NoSQL я выбираю не по названию технологии, а по модели данных, access patterns и гарантиям. Если есть сложные связи, транзакционные инварианты, ad-hoc queries, отчётность и нужна зрелая операционная модель, default — SQL, обычно PostgreSQL/MySQL/Oracle.

NoSQL выбираю под конкретный shape: key-value для lookup/TTL, document для агрегатов, wide-column для огромного write throughput по known partition key, search engine для full-text/relevance, graph для multi-hop relationships, vector store для semantic search.

Главные риски SQL — вертикальный bottleneck, lock contention, сложный sharding, N+1/ORM bugs. Главные риски NoSQL — schema drift, слабее constraints, query lock-in, hot partitions, eventual consistency, сложнее transactions и dual-write проблемы.

В production я часто делаю primary SQL source of truth + специализированные read models через outbox/Kafka. Не использую NoSQL просто «для масштабируемости», если access patterns и consistency не доказали необходимость.

---

## Production case

Симптом: команда перенесла checkout cart из PostgreSQL в MongoDB, потому что «корзина — документ, так гибче». Первые месяцы всё работало быстрее: один document read вместо нескольких joins. Потом появились промокоды, reserved inventory, partial payments, loyalty points, shared carts и бизнес-правило «один активный checkout на пользователя».

Проблемы:

- часть invariant-ов проверялась только в application code;

- появились race conditions при параллельном checkout с двух устройств;

- reporting стал сложнее, потому что finance хотели SQL-like выборки;

- document начал расти и содержать несколько версий вложенных структур;

- миграции документов стали выполняться ленивыми background jobs;

- search/support tooling всё равно выгружал данные в PostgreSQL.

Гипотезы:

1. Не хватает индексов в MongoDB.

2. Проблема в неправильных write concern/read concern.

3. Нужно включить multi-document transactions.

4. Неправильно выбрана aggregate boundary.

5. Cart и order имеют разные consistency requirements.

Как проверяли:

- выписали все write paths checkout-а;

- нашли бизнес-инварианты, которые должны быть atomic;

- построили sequence diagram race condition;

- прогнали concurrent tests на 50 parallel checkouts;

- сравнили MongoDB explain plans и PostgreSQL `EXPLAIN ANALYZE`;

- посмотрели, какие данные реально нужны support/finance;

- посчитали operational cost lazy migrations.

Root cause: MongoDB была нормальна для mutable cart draft, но не для final checkout/order source of truth. Команда смешала два разных агрегата: гибкую пользовательскую корзину и строгий финансовый заказ.

Фикс:

- cart draft оставили в document store с TTL/versioning;

- order/payment/inventory перенесли обратно в PostgreSQL;

- checkout стал transaction boundary в SQL;

- события публиковались через [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]];

- search/support read model строился асинхронно;

- concurrent checkout защитили unique constraint + idempotency key.

```sql

CREATE UNIQUE INDEX ux_active_checkout_per_user

ON checkout_session(user_id)

WHERE status IN ('CREATED', 'CONFIRMING');

```

```java

package demo;



import java.util.UUID;

import org.springframework.transaction.annotation.Transactional;



public class CheckoutService {

    private final CheckoutRepository checkoutRepository;

    private final OutboxRepository outboxRepository;



    public CheckoutService(CheckoutRepository checkoutRepository, OutboxRepository outboxRepository) {

        this.checkoutRepository = checkoutRepository;

        this.outboxRepository = outboxRepository;

    }



    @Transactional

    public UUID confirm(ConfirmCheckoutCommand command) {

        UUID orderId = checkoutRepository.createOrder(command);

        outboxRepository.append("OrderConfirmed", orderId.toString());

        return orderId;

    }

}



interface CheckoutRepository {

    UUID createOrder(ConfirmCheckoutCommand command);

}



interface OutboxRepository {

    void append(String eventType, String aggregateId);

}



record ConfirmCheckoutCommand(UUID userId, UUID cartId, String idempotencyKey) {

}

```

Как предотвратили повтор:

- ввели ADR-template для выбора storage;

- запретили формулировку «NoSQL потому что гибко» без access pattern table;

- добавили checklist по invariants/consistency;

- для каждого storage указали роль: source of truth, cache, search index, read model;

- ввели load/concurrency tests перед сменой primary storage.

> [!success]

> Хороший итог не «SQL победил MongoDB». Хороший итог: разные части домена получили разные storage roles. Cart draft — document. Order/payment — SQL. Search — отдельный read model.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **NoSQL — это не одна технология.**

   Document, key-value, wide-column, graph, search и vector storage решают разные задачи. Сравнивать «SQL vs NoSQL» без указания конкретной NoSQL-модели — слишком поверхностно.

2. **Schema-less не значит schema-free.**

   Схема переезжает в Java-код, validators, indexes, pipelines, clients и ETL. Если нет DB-enforced schema, нужна дисциплина migration/versioning.

3. **Consistency важнее latency в бизнес-инвариантах.**

   Для money/inventory/booking лучше медленнее, но корректно. Для feed/search/recommendations можно принять eventual consistency.

4. **Access patterns в NoSQL надо знать заранее.**

   В SQL можно добавить новый report query. В DynamoDB/Cassandra часто нужно заранее проектировать partition key/sort key/table per query.

5. **Source of truth и read model — разные роли.**

   Elasticsearch может быть отличным search index, но плохим source of truth для платежей. Redis может быть быстрым cache, но плохим permanent ledger.

6. **Operational maturity может перевесить чистую модель данных.**

   База должна жить в on-call: backup, restore, upgrades, rebalancing, monitoring, incident playbooks, local expertise.

7. **Polyglot persistence создаёт sync problems.**

   Если есть PostgreSQL + Kafka + Elasticsearch + Redis, нужны outbox, idempotency, reconciliation и понимание stale reads.

8. **Реляционная БД тоже умеет semi-structured data.**

   PostgreSQL `jsonb`, GIN indexes, full-text search, partitions, extensions и read replicas часто закрывают 80% причин «давайте возьмём NoSQL».

9. **NoSQL-транзакции не всегда равны relational transaction model.**

   Даже если продукт поддерживает multi-document transactions, это может быть дороже, иметь ограничения и ломать основную причину выбора NoSQL.

10. **Vendor lock-in бывает не только в managed cloud.**

   Lock-in появляется в query model, indexes, consistency semantics, SDK, data format, operational tooling и migration complexity.

---

## Типичные ошибки и антипаттерны

### 1. «Берём MongoDB, потому что схема будет меняться»

Плохо:

```json

{

  "id": "u1",

  "email": "a@example.com",

  "loyalty": "gold",

  "address": { "city": "Berlin" }

}

```

Через год:

```json

{

  "id": 10001,

  "contacts": [{ "type": "email", "value": "a@example.com" }],

  "tier": 3,

  "addresses": [{ "kind": "billing", "city": "Berlin" }]

}

```

Почему ломается: схема изменилась, но старые документы остались. Каждый reader теперь обязан понимать несколько versions.

Лучше: явно versioned schema + migration strategy.

```json

{

  "schemaVersion": 2,

  "id": "u1",

  "contacts": [{ "type": "email", "value": "a@example.com" }],

  "tier": "GOLD"

}

```

### 2. Elasticsearch как source of truth

Плохо:

```java

package demo;



public class ProductService {

    private final SearchProductRepository repository;



    public ProductService(SearchProductRepository repository) {

        this.repository = repository;

    }



    public void changePrice(String productId, long priceCents) {

        repository.updatePrice(productId, priceCents);

    }

}



interface SearchProductRepository {

    void updatePrice(String productId, long priceCents);

}

```

Почему ломается: search index оптимизирован под поиск, relevance и read model. Он не должен быть единственным местом, где хранится финансово значимая цена.

Лучше: SQL/source of truth + search projection.

### 3. Redis как постоянная база без анализа persistence

Плохо:

```java

package demo;



public class TokenStore {

    private final RedisClient redis;



    public TokenStore(RedisClient redis) {

        this.redis = redis;

    }



    public void saveRefreshToken(String userId, String token) {

        redis.set("refresh:" + userId, token);

    }

}



interface RedisClient {

    void set(String key, String value);

}

```

Почему ломается: Redis может быть durable при правильных настройках, но часто используется как cache. Нужно явно понимать persistence mode, replication, failover, eviction и backup.

Лучше: refresh tokens/critical credentials хранить в durable store или осознанно настроить Redis как durable service с понятным RPO/RTO.

### 4. Универсальный Repository abstraction поверх разных баз

Плохо:

```java

package demo;



import java.util.List;



public interface UniversalRepository<T> {

    T save(T entity);

    T findById(String id);

    List<T> findByField(String field, Object value);

    void delete(String id);

}

```

Почему ломается: `findByField` в PostgreSQL, MongoDB, DynamoDB и Elasticsearch имеет разные latency, consistency, indexing requirements и failure modes. Abstraction скрывает самое важное.

Лучше: domain-specific ports с явной семантикой.

```java

package demo;



import java.util.List;



public interface ProductSearchIndex {

    List<ProductHit> search(ProductSearchQuery query);

}



public interface ProductCatalogStore {

    ProductSnapshot getProduct(String productId);

    void updatePrice(String productId, long priceCents);

}



record ProductHit(String productId, String title) {

}



record ProductSearchQuery(String text, int limit) {

}



record ProductSnapshot(String productId, String title, long priceCents) {

}

```

### 5. «Давайте денормализуем всё»

Плохо: один и тот же customer email лежит в 12 коллекциях/таблицах, обновляется best-effort, а support видит разные email в разных экранах.

Почему ломается: denormalization ускоряет reads, но создаёт consistency debt. Нужны ownership, eventing, idempotency, reconciliation.

Лучше: денормализовать только read models, где stale data допустима, и явно указать freshness SLA.

### 6. Выбор DynamoDB/Cassandra без анализа partition key

Плохо:

```text

partitionKey = country

sortKey = createdAt

```

Если 80% traffic из одной страны, получится hot partition.

Лучше: ключи проектируются под distribution и query. Иногда нужен synthetic sharding key:

```text

partitionKey = country#bucket

sortKey = createdAt

```

### 7. «Сначала возьмём NoSQL, потом добавим отчёты»

Почему ломается: отчёты часто требуют joins, filters, grouping, sorting, historical corrections. NoSQL source может потребовать отдельный ETL в warehouse или relational read model.

Лучше: заранее спросить, кто будет читать данные кроме основного API: finance, support, fraud, BI, ML, compliance.

---

## Практика руками

1. **Сделай ADR выбора базы.**

   Возьми домен `orders/payments/products`. Заполни ADR: context, access patterns, consistency, alternatives, decision, risks. Проверяемый результат: markdown-файл ADR на 1-2 страницы.

2. **Сравни PostgreSQL JSONB и MongoDB для user profile.**

   Создай одинаковые данные: 100k profiles с preferences. Проверь запросы по email, по nested preference, full document read. Проверяемый результат: `EXPLAIN ANALYZE` для PostgreSQL и `explain()` для MongoDB.

3. **Смоделируй hot partition.**

   В Redis/DynamoDB-like local simulation сгенерируй ключи `country` и `userId`. Посчитай distribution. Проверяемый результат: histogram, где видно, почему низкая cardinality partition key опасна.

4. **Проверь invariant в SQL и application-only.**

   Реализуй unique active checkout через PostgreSQL partial unique index. Потом попробуй сделать только через Java check-before-insert под concurrency. Проверяемый результат: concurrent test показывает race без DB constraint.

5. **Собери source of truth + search read model.**

   PostgreSQL хранит products. Outbox table публикует change event. Отдельный consumer обновляет fake search index. Проверяемый результат: тест показывает eventual consistency и повторную обработку idempotent event.

6. **Сравни JPA Repository и explicit SQL/jOOQ-style query.**

   Сделай сложный report query. Реализуй через JPA и через JdbcTemplate. Проверяемый результат: сравнение readability, query plan, N+1 risk.

7. **Проведи restore drill.**

   Для выбранной базы сделай backup и восстанови в новый container. Проверяемый результат: documented RTO/RPO на локальной машине.

---

## Interview questions

1. Когда ты выберешь SQL, а когда NoSQL?

2. Почему «NoSQL лучше масштабируется» — неполный ответ?

3. Что означает schema-less на практике для Java backend?

4. Какие типы NoSQL ты знаешь и чем они отличаются?

5. Почему Elasticsearch обычно не должен быть source of truth?

6. Что такое access pattern driven modeling?

7. Как выбрать partition key для DynamoDB/Cassandra-like системы?

8. Когда document database подходит лучше relational model?

9. Когда PostgreSQL JSONB лучше отдельной MongoDB?

10. Какие consistency guarantees нужны для payments/booking/inventory?

11. Как polyglot persistence влияет на retries и idempotency?

12. Как ты будешь мигрировать из MongoDB в PostgreSQL или наоборот?

13. Что будет с reporting, если source of truth — NoSQL?

14. Какие operational questions ты задашь перед выбором новой базы?

15. Почему database choice — это ещё и on-call decision?

---

## 50 follow-up questions

1. Чем relational model отличается от document model на уровне invariants?

2. Почему foreign key — это не просто удобство, а enforcement boundary?

3. Когда отсутствие foreign keys допустимо?

4. Как проверить, что NoSQL schema не деградирует со временем?

5. Что такое schema versioning для документов?

6. Как мигрировать старые документы без downtime?

7. Когда lazy migration документов опасна?

8. Почему query-first modeling важен для DynamoDB/Cassandra?

9. Как low-cardinality partition key создаёт hot partition?

10. Что такое adaptive capacity и почему она не отменяет плохой key design?

11. Чем read replica отличается от sharding?

12. Почему SQL sharding сложнее, чем read scaling?

13. Когда partitioning в PostgreSQL достаточно вместо NoSQL?

14. Когда `jsonb` в PostgreSQL — хороший компромисс?

15. Когда `jsonb` превращается в антипаттерн?

16. Почему GIN index не делает PostgreSQL полноценной document DB?

17. Когда MongoDB aggregation pipeline становится smell?

18. Как multi-document transaction влияет на выбор MongoDB?

19. Почему Cassandra плохо подходит для ad-hoc queries?

20. Как Cassandra tombstones могут убить latency?

21. Чем Elasticsearch refresh отличается от durable commit?

22. Почему search index должен иметь rebuild strategy?

23. Как проектировать reindex без остановки API?

24. Почему Redis cache miss storm опасен?

25. Когда Redis можно использовать как durable store?

26. Что такое RPO/RTO и как они влияют на выбор DB?

27. Как backup/restore отличается для single-node SQL и distributed NoSQL?

28. Какие метрики нужны для PostgreSQL?

29. Какие метрики нужны для MongoDB?

30. Какие метрики нужны для Cassandra/DynamoDB-like систем?

31. Почему DB choice влияет на тестовую стратегию?

32. Как Testcontainers помогает проверить реальные DB semantics?

33. Почему H2 не заменяет PostgreSQL в integration tests?

34. Как ORM влияет на выбор SQL базы?

35. Когда jOOQ/JdbcTemplate лучше JPA?

36. Как выбирать между PostgreSQL и Oracle в enterprise?

37. Как выбирать между MongoDB и DynamoDB?

38. Как выбирать между Elasticsearch и PostgreSQL full-text search?

39. Когда graph DB лучше SQL recursive query?

40. Когда graph DB избыточна?

41. Как AI/RAG изменил storage choices в 2026?

42. Когда pgvector достаточно вместо отдельного vector store?

43. Когда отдельный vector DB оправдан?

44. Почему distributed transactions часто избегают?

45. Как Outbox Pattern помогает polyglot persistence?

46. Как Saga Pattern связан с выбором storage?

47. Почему dual write — критический риск?

48. Как делать reconciliation между source of truth и read model?

49. Как объяснить выбор БД бизнесу без технического жаргона?

50. Как понять, что пора менять storage, а не просто добавить индекс?

---

## Шпаргалка на 30 секунд

- Default для business-critical source of truth — SQL, пока не доказано обратное.

- NoSQL выбирается под конкретную модель: key-value, document, wide-column, search, graph, time-series, vector.

- Главный критерий: invariants + access patterns + consistency + operations, а не «много данных».

- Schema-less = schema-in-code; миграции и версии всё равно нужны.

- SQL даёт constraints/joins/transactions/ad-hoc queries; NoSQL часто даёт predictable latency/scale под known query shape.

- Polyglot persistence нормален, если есть source of truth, outbox/idempotency, rebuild и observability.

---

## Что почитать дальше

### Official / English

1. [PostgreSQL Documentation — JSON Types](https://www.postgresql.org/docs/current/datatype-json.html) — важно, чтобы понимать, когда PostgreSQL `jsonb` закрывает semi-structured use case без отдельной document DB.

2. [PostgreSQL Documentation — MVCC](https://www.postgresql.org/docs/current/mvcc.html) — база для понимания SQL concurrency и transaction semantics.

3. [MongoDB Manual — Data Modeling](https://www.mongodb.com/docs/manual/data-modeling/) — официальный материал про embedding, references и document schema design.

4. [MongoDB Manual — Transactions](https://www.mongodb.com/docs/manual/core/transactions/) — чтобы не мифологизировать MongoDB: транзакции есть, но data modeling всё равно первичен.

5. [AWS DynamoDB Developer Guide — Data Modeling Foundations](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/data-modeling-foundations.html) — отличный источник про access-pattern-first мышление и single-table design.

6. [AWS DynamoDB Best Practices](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/best-practices.html) — hot keys, throughput, partitioning, cost and performance.

7. [O’Reilly — Designing Data-Intensive Applications, 2nd Edition](https://www.oreilly.com/library/view/designing-data-intensive-applications/9781098119058/) — фундаментально про data models, replication, partitioning, transactions и distributed trade-offs.

8. [Redis Docs — Data types and caching patterns](https://redis.io/docs/latest/develop/) — полезно для понимания роли Redis как cache/KV, а не «просто NoSQL».

### Русские материалы / Хабр

1. [Хабр — SQL против NoSQL: мифы и реальность](https://habr.com/ru/companies/otus/articles/949468/) — полезно как разбор популярных мифов, но проверяй тезисы по official docs.

2. [Хабр — Базы данных. Как выбрать подходящее решение?](https://habr.com/ru/articles/922748/) — обзор классов БД и критериев выбора.

3. [Хабр — Особенности проектирования модели данных для NoSQL](https://habr.com/ru/articles/504166/) — хороший заход на то, что NoSQL требует другого моделирования, а не «таблицы, только без схемы».

4. [Хабр — Модели данных в NoSQL](https://habr.com/ru/companies/otus/articles/760226/) — обзор типов NoSQL, годится как вводная, не как единственный источник.

### YouTube / доклады

1. Ищи на YouTube: `HighLoad++ PostgreSQL architecture choice database` — русскоязычные доклады лучше брать с HighLoad Channel/JUG.ru/Ontico, там часто есть production context.

2. Ищи: `Martin Kleppmann data systems transactions replication partitioning` — сильные англоязычные лекции по фундаменту распределённых data systems.

3. Ищи: `AWS DynamoDB single table design re:Invent` — практичные доклады по query-first modeling и hot partitions.

4. Ищи: `MongoDB data modeling schema design official` — лучше смотреть official MongoDB channel, чтобы не ловить устаревшие советы.

---

## Недостающие смежные темы

- PostgreSQL JSONB — отдельная тема нужна, потому что это частый компромисс между SQL и document model.

- DynamoDB Single Table Design — обязательная тема для AWS/system design, сильно отличается от relational modeling.

- Elasticsearch OpenSearch Basics — search engine часто путают с database/source of truth.

- Cassandra ScyllaDB Basics — wide-column modeling, partition keys, tombstones и consistency levels требуют отдельной заметки.

- Vector Search and RAG Storage — актуально для 2026: pgvector vs dedicated vector DB vs hybrid search.

- Data Warehouse OLAP Basics — SQL OLTP и analytics storage решают разные задачи.

- Schema Evolution and Data Migrations — нужна для SQL и NoSQL, особенно при long-lived APIs и mobile clients.

- Data Consistency Patterns — read-your-writes, eventual consistency, monotonic reads, reconciliation.
