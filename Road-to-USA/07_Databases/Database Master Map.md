---
type: skill
area: Databases
level: senior
status: repeat
current_score: 3
target_score: 4
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - databases
related:
---

related:

  - "[[07_Databases/PostgreSQL Indexes|PostgreSQL Indexes]]"

  - "[[07_Databases/EXPLAIN ANALYZE|EXPLAIN ANALYZE]]"

  - "[[07_Databases/MVCC|MVCC]]"

  - "[[07_Databases/Transaction Isolation|Transaction Isolation]]"

  - "[[07_Databases/Locks and Deadlocks in DB|Locks and Deadlocks in DB]]"

  - "[[07_Databases/Partitioning|Partitioning]]"

  - "[[07_Databases/Replication|Replication]]"

  - "[[07_Databases/Flyway Liquibase|Flyway Liquibase]]"

  - "[[07_Databases/MongoDB Basics|MongoDB Basics]]"

  - "[[07_Databases/Elasticsearch OpenSearch|Elasticsearch OpenSearch]]"

  - "[[06_Spring_Enterprise/Spring Transactions|Spring Transactions]]"

  - "[[06_Spring_Enterprise/Transaction Propagation|Transaction Propagation]]"

  - "[[06_Spring_Enterprise/Hibernate N+1 Problem|Hibernate N+1 Problem]]"

  - "[[06_Spring_Enterprise/Testcontainers|Testcontainers]]"

  - "[[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]]"

  - "[[08_Integration_Kafka_Redis/Redis Caching Patterns|Redis Caching Patterns]]"

---

# Database Master Map

## TL;DR

Database Master Map — это не заметка «про SQL вообще», а карта решений: как выбрать модель данных, транзакционные границы, индексы, isolation level, стратегию миграций, репликацию, кеширование и диагностику так, чтобы система была корректной под нагрузкой.

На Senior Java Backend уровне база данных — это не «таблицы и запросы», а часть distributed system: она держит consistency boundary, становится bottleneck под highload, влияет на latency p95/p99, определяет failure modes и часто решает, будет ли архитектура простой или развалится на костыли.

Версия в этой заметке: основной фокус — PostgreSQL 16–18 как базовая production-СУБД для Java backend; MySQL/InnoDB, MongoDB, Redis, Elasticsearch/OpenSearch и DynamoDB упоминаются для сравнения trade-offs.

---

## Mental model

Представь базу данных как портовый терминал.

Таблицы — это склады. Индексы — отдельные каталоги и дорожки к нужным контейнерам. Транзакции — опломбированные операции: пока операция не закрыта, наружный мир не обязан видеть промежуточное состояние. MVCC — это система копий документов: разные инспекторы могут смотреть разные версии накладных, не мешая грузчикам двигать контейнеры. Optimizer — диспетчер, который выбирает маршрут: идти напрямую по каталогу, сканировать весь склад, объединять грузы через hash join или nested loop. Replication — второй порт, куда документы и грузы доезжают с задержкой. Cache — временный склад у ворот: быстро, но можно получить устаревшее.

Где метафора ломается так же, как реальная БД:

> [!warning] Где обычно ошибаются

> - Каталог ускоряет поиск, но замедляет каждую погрузку — индекс ускоряет read path, но увеличивает write amplification.

> - Если инспектор держит старую копию документов слишком долго, склад не может выкинуть мусор — long transaction мешает vacuum/MVCC cleanup.

> - Второй порт почти всегда чуть отстаёт — read replica может вернуть stale data.

> - Диспетчер выбирает маршрут по статистике, а не по твоему намерению — устаревшая statistics ломает query plan.

> - Нельзя решить проблему склада тем, что открыть ещё один вход у ворот — connection pool больше не лечит плохой запрос, lock contention или I/O saturation.

---

## Как это работает внутри

### Главная карта раздела

```mermaid
mindmap
  root((Database Master Map))
    Data modeling
      Relational model
      Normalization
      Denormalization
      Document model
      Time-series and search
    Query performance
      Indexes
      EXPLAIN ANALYZE
      Statistics
      Joins
      Pagination
    Transactions
      ACID
      MVCC
      Isolation
      Locks
      Deadlocks
    Java integration
      JDBC pool
      JPA Hibernate
      N plus 1
      Transaction boundaries
      Testcontainers
    Operations
      Migrations
      Replication
      Backup restore
      Vacuum maintenance
      Observability
    Architecture
      Caching
      Outbox
      CQRS
      Sharding
      Polyglot persistence
```

Эта карта нужна, чтобы на собесе и в production не перескакивать сразу к «добавим индекс». Senior идёт по цепочке: data model → query shape → transaction semantics → concurrency → operational constraints → application integration.

---

### 1. База начинается не с SQL, а с access patterns

Data model должен отвечать на вопрос: какие запросы система обязана выполнять быстро и корректно.

| Вопрос                                  | Почему важен                                                        | Типичный Senior-вывод                                    |
| --------------------------------------- | ------------------------------------------------------------------- | -------------------------------------------------------- |
| Какие операции чаще: read или write?    | Индексы, кеш, репликация и partitioning зависят от профиля нагрузки | Read-heavy и write-heavy схемы оптимизируются по-разному |
| Какие запросы критичны по p95/p99?      | Средняя latency почти бесполезна                                    | Оптимизируем critical path, а не всё подряд              |
| Нужны ли strong consistency guarantees? | Влияет на choice: single DB tx, outbox, saga, eventual consistency  | Не всё можно безопасно вынести в async                   |
| Какие данные растут быстрее всего?      | Таблицы событий, аудита, логов и history ломают storage первыми     | Нужны retention, partitioning, archiving                 |
| Какие join-ы будут в hot path?          | ORM легко скрывает дорогой query shape                              | Иногда денормализация дешевле, чем сложный join на p99   |

> [!tip] Senior shortcut

> Хороший database design начинается с списка queries и invariants, а не с ER-диаграммы.

---

### 2. OLTP vs OLAP vs search vs cache

Одна база не обязана хорошо решать все типы задач.

| Тип нагрузки          | Для чего                                         | Примеры                          | Главный риск                                                   |
| --------------------- | ------------------------------------------------ | -------------------------------- | -------------------------------------------------------------- |
| OLTP                  | Короткие транзакции, user-facing writes/reads    | PostgreSQL, MySQL/InnoDB, Oracle | Lock contention, slow queries, bad indexes                     |
| OLAP                  | Длинные аналитические запросы по большим объёмам | ClickHouse, BigQuery, Snowflake  | Смешать с OLTP и убить latency продукта                        |
| Search                | Full-text, relevance, inverted index             | Elasticsearch, OpenSearch        | Использовать как source of truth                               |
| Cache                 | Быстрый read path и transient state              | Redis, Memcached                 | Stale data, eviction, cache stampede                           |
| Document DB           | Документы/агрегаты с гибкой схемой               | MongoDB                          | Потерять consistency и получить сложные cross-document updates |
| Key-value/cloud NoSQL | Predictable key access at scale                  | DynamoDB                         | Неправильный partition key и hot partitions                    |

> [!danger] Антипаттерн

> «Возьмём NoSQL, потому что будет highload» — слабый аргумент. Senior сначала спрашивает: какие access patterns, consistency, cardinality, partition key, transaction boundaries и operational skills у команды.

---

### 3. Реляционная БД: почему она всё ещё default для backend

Реляционная база сильна там, где есть:

- транзакционные инварианты;

- связи между сущностями;

- ad-hoc queries;

- constraints на уровне данных;

- зрелая диагностика;

- понятная миграционная модель;

- сильная экосистема Java/Spring/JPA/JDBC.

```mermaid

flowchart LR

    A[Business invariant] --> B[Relational schema]

    B --> C[Constraints]

    C --> D[Transaction boundary]

    D --> E[Index strategy]

    E --> F[Query plan]

    F --> G[Production latency]

```

Связанные заметки:

- [[07_Databases/PostgreSQL Indexes|PostgreSQL Indexes]] — как индекс реально помогает или мешает.

- [[07_Databases/EXPLAIN ANALYZE|EXPLAIN ANALYZE]] — как читать query plan, а не гадать.

- [[07_Databases/Transaction Isolation|Transaction Isolation]] — какие anomalies возможны.

- [[07_Databases/MVCC|MVCC]] — почему read не всегда блокирует write, но мусор всё равно надо убирать.

- [[07_Databases/Locks and Deadlocks in DB|Locks and Deadlocks in DB]] — что происходит под contention.

- [[07_Databases/Flyway Liquibase|Flyway Liquibase]] — как менять schema без боли.

---

### 4. Indexes: ускоряют read, но не бесплатно

Индекс — это отдельная структура данных, которую база поддерживает при изменении таблицы. Он ускоряет поиск, сортировку, uniqueness и некоторые join-ы, но увеличивает стоимость INSERT/UPDATE/DELETE, занимает storage и может ухудшить cache locality.

| Индекс     | Где полезен                                    | Где ломается                                       |
| ---------- | ---------------------------------------------- | -------------------------------------------------- |
| B-tree     | Equality, range, ordering, prefix match        | Низкая селективность, неправильный порядок колонок |
| Composite  | Запросы по нескольким колонкам                 | Не работает «магически» по любой колонке внутри    |
| Partial    | Частый фильтр по subset данных                 | Query predicate должен совпасть с условием индекса |
| Functional | Поиск по выражению                             | Функция в query должна совпасть с expression index |
| GIN        | Arrays, jsonb, full-text                       | Дорогие writes, размер, maintenance                |
| BRIN       | Очень большие таблицы с физической корреляцией | Плох для random распределения                      |
| Covering   | Index-only scan                                | В PostgreSQL зависит от visibility map и vacuum    |

> [!important] Главный Senior-вопрос

> Индекс должен соответствовать не таблице, а конкретному query pattern: `WHERE`, `JOIN`, `ORDER BY`, cardinality, selectivity, limit, pagination и frequency.

---

### 5. EXPLAIN ANALYZE: говорить с optimizer на его языке

Optimizer выбирает plan по статистике: row estimates, distribution, correlation, cost parameters, available indexes, join strategies. `EXPLAIN` показывает план, `EXPLAIN ANALYZE` выполняет запрос и показывает фактические timings/rows. В PostgreSQL `ANALYZE` реально запускает statement, поэтому DML надо проверять аккуратно.

```mermaid

flowchart TD

    A[SQL query] --> B[Parser]

    B --> C[Rewriter]

    C --> D[Planner / Optimizer]

    D --> E[Plan based on statistics]

    E --> F[Executor]

    F --> G[Actual rows/time/buffers]

    G --> H[Compare estimate vs actual]

```

Что смотреть первым:

| Поле           | Что показывает                    | Как интерпретировать                                      |
| -------------- | --------------------------------- | --------------------------------------------------------- |
| Estimated rows | Сколько строк planner ожидал      | Большой разрыв с actual rows = плохая статистика/предикат |
| Actual rows    | Сколько реально прошло через node | Показывает настоящий объём работы                         |
| Loops          | Сколько раз выполнялся node       | Nested loop может умножить проблему                       |
| Buffers        | Работа с cache/disk pages         | Помогает отличить CPU problem от I/O problem              |
| Sort method    | Как сортировались данные          | Disk sort часто указывает на memory/work_mem issue        |
| Join type      | Nested loop/hash/merge            | Не «хорошо/плохо», зависит от объёмов и индексов          |

---

### 6. Transactions: граница корректности, а не просто `@Transactional`

Транзакция нужна, чтобы группа изменений либо стала видимой вместе, либо не стала видимой вообще. Но `@Transactional` в Java — это только metadata для Spring proxy. Реальная работа происходит в БД, connection, transaction manager и isolation level.

| Слой                    | Что делает                               | Где ловушка                                          |
| ----------------------- | ---------------------------------------- | ---------------------------------------------------- |
| Application service     | Определяет business transaction boundary | Слишком большая транзакция держит locks и connection |
| Spring proxy            | Открывает/закрывает tx через interceptor | Self-invocation ломает ожидания                      |
| Connection pool         | Выдаёт connection на время tx            | Pool exhaustion при длинных tx и `REQUIRES_NEW`      |
| DB engine               | Делает commit/rollback, locks, MVCC      | Isolation зависит от конкретной СУБД                 |
| ORM persistence context | Кеширует entities внутри session         | Можно читать не из БД, а из first-level cache        |

Связанные заметки:

- [[06_Spring_Enterprise/Spring Transactions|Spring Transactions]]

- [[06_Spring_Enterprise/Transaction Propagation|Transaction Propagation]]

- [[07_Databases/Transaction Isolation|Transaction Isolation]]

- [[07_Databases/MVCC|MVCC]]

- [[06_Spring_Enterprise/Hibernate N+1 Problem|Hibernate N+1 Problem]]

---

### 7. Isolation levels: знать anomalies, а не только названия

Isolation level отвечает на вопрос: какие concurrent anomalies база допускает между транзакциями.

| Isolation        | Что обычно защищает                   | Что может остаться                                 | Senior-нюанс                                                        |
| ---------------- | ------------------------------------- | -------------------------------------------------- | ------------------------------------------------------------------- |
| READ UNCOMMITTED | Почти ничего                          | Dirty reads и другие anomalies                     | В PostgreSQL фактически ведёт себя как READ COMMITTED               |
| READ COMMITTED   | Не читать uncommitted data            | Non-repeatable read, phantom, write skew           | Default в PostgreSQL                                                |
| REPEATABLE READ  | Stable snapshot внутри tx             | В разных БД поведение отличается                   | В PostgreSQL snapshot isolation, в MySQL/InnoDB есть next-key locks |
| SERIALIZABLE     | Максимально близко к serial execution | Serialization failures вместо тихой некорректности | Нужны retries на application level                                  |

> [!warning] Не учи isolation по одной таблице из учебника

> PostgreSQL, MySQL/InnoDB, Oracle и SQL Server реализуют детали по-разному. На Senior-собесе могут спросить конкретно про PostgreSQL vs InnoDB.

---

### 8. MVCC: почему read и write не всегда блокируют друг друга

MVCC (multi-version concurrency control) хранит несколько версий строк, чтобы транзакции могли видеть согласованный snapshot. Это повышает concurrency, но создаёт maintenance cost: старые версии надо убирать, статистику надо обновлять, long transactions могут мешать cleanup.

```mermaid

sequenceDiagram

    participant T1 as Tx1 long read

    participant T2 as Tx2 update

    participant DB as MVCC storage

    T1->>DB: start snapshot

    T2->>DB: update row creates new version

    T2->>DB: commit

    T1->>DB: still sees old version

    DB-->>T1: old visible tuple

    DB->>DB: cleanup delayed until old snapshot ends

```

Что Senior обязан связать:

- long-running transaction → старые row versions не удаляются;

- UPDATE может быть дороже INSERT из-за новых versions и index maintenance;

- VACUUM/autovacuum — часть performance, а не DBA-магия;

- index-only scan в PostgreSQL зависит от visibility information;

- replica lag и snapshot semantics могут ломать read-your-writes.

---

### 9. Locks and deadlocks: не только `SELECT FOR UPDATE`

Locks появляются не только когда ты явно написал locking query. Они возникают при updates, FK checks, unique constraints, DDL, index creation, migrations, `ALTER TABLE`, long transactions и некоторых isolation levels.

| Симптом                     | Возможная причина                          | Что проверять                                 |
| --------------------------- | ------------------------------------------ | --------------------------------------------- |
| Запрос висит без CPU        | Ждёт lock                                  | `pg_stat_activity`, `pg_locks`, blocking pid  |
| Deadlock detected           | Разный порядок обновления ресурсов         | Логи deadlock, порядок SQL statements         |
| Pool exhausted              | Транзакции долго держат connections        | Hikari metrics, active/idle/pending           |
| P99 вырос после миграции    | DDL lock или тяжелый index build           | Migration logs, DB locks, deployment timeline |
| Только write path медленный | Index bloat, lock contention, WAL pressure | wait events, buffers, checkpoints             |

> [!danger] Production reality

> Deadlock — это не всегда «катастрофа». Часто это нормальный сигнал конкурентной записи. Вопрос Senior: есть ли retry policy, idempotency и правильный порядок lock acquisition.

---

### 10. Java integration: JDBC, pool, ORM, transaction boundary

Java backend чаще всего ломает БД не потому, что разработчик не знает SQL, а потому что application layer создаёт плохой access pattern: N+1, слишком широкая transaction boundary, неограниченная pagination, eager fetching, неправильный pool, batch без backpressure.

| Слой Java               | Главный риск                           | Что проверять                                               |
| ----------------------- | -------------------------------------- | ----------------------------------------------------------- |
| JDBC/HikariCP           | Pool больше DB capacity                | active connections, wait time, max lifetime, leak detection |
| Spring `@Transactional` | Proxy/self-invocation/propagation      | tx logs, call boundary, rollback-only                       |
| Hibernate/JPA           | N+1, dirty checking, first-level cache | SQL logs, entity graph, fetch strategy                      |
| Batch writes            | Слишком много round-trips              | JDBC batch size, flush/clear, chunking                      |
| Web/API layer           | Unbounded queries                      | limit, cursor pagination, filters, timeouts                 |

Мини-пример плохого N+1 pattern:

```java

package demo.db;



import java.util.List;



class OrderService {

    private final OrderRepository orderRepository;

    private final LineRepository lineRepository;



    OrderService(OrderRepository orderRepository, LineRepository lineRepository) {

        this.orderRepository = orderRepository;

        this.lineRepository = lineRepository;

    }



    List<OrderView> latestOrders() {

        return orderRepository.findLatest100().stream()

            .map(order -> new OrderView(order.id(), lineRepository.findByOrderId(order.id()).size()))

            .toList();

    }

}



interface OrderRepository {

    List<Order> findLatest100();

}



interface LineRepository {

    List<OrderLine> findByOrderId(long orderId);

}



record Order(long id) {

}



record OrderLine(long id) {

}



record OrderView(long orderId, int linesCount) {

}

```

Правильная Senior-реакция: не «добавить кеш», а сначала сделать один query shape под нужный view: join/fetch join/projection/window function/materialized view — зависит от нагрузки.

---

### 11. Migrations: schema change — это production operation

Миграции ломают production чаще, чем кажется: DDL locks, долгие backfills, несовместимость старой и новой версии приложения, откаты, реплики, индексы, nullable/non-nullable переходы.

Безопасный паттерн expand/contract:

```mermaid

flowchart LR

    A[Expand schema: add nullable column/table/index] --> B[Deploy app writing old and new]

    B --> C[Backfill data in chunks]

    C --> D[Switch reads to new schema]

    D --> E[Validate parity]

    E --> F[Contract: drop old column/path later]

```

| Изменение                                      | Риск                                        | Более безопасный подход                       |
| ---------------------------------------------- | ------------------------------------------- | --------------------------------------------- |
| Add non-null column with default on huge table | Table rewrite/lock в некоторых СУБД/версиях | Add nullable → backfill chunks → set not null |
| Create index on hot table                      | Long lock/I/O                               | Concurrent/online index where supported       |
| Rename column                                  | Старое приложение падает                    | Add new column and compatibility window       |
| Drop column                                    | Rollback невозможен без data restore        | Удалять после нескольких deploy cycles        |
| Backfill миллионы строк                        | WAL, replication lag, locks                 | Chunking, throttling, progress metrics        |

---

### 12. Replication, read replicas, backup/restore

Replication не равна backup. Replica может повторить corrupt write, accidental delete или bad migration. Backup без регулярного restore test — это надежда, а не стратегия.

| Механизм              | Для чего                         | Что не решает                               |
| --------------------- | -------------------------------- | ------------------------------------------- |
| Streaming replication | HA/read scaling                  | Ошибочное удаление данных                   |
| Logical replication   | Selective replication, CDC       | Полная замена backup                        |
| Read replica          | Разгрузить read path             | Read-your-writes без специальных мер        |
| PITR                  | Восстановление на момент времени | Мгновенное восстановление без RTO/RPO плана |
| Backup                | Disaster recovery                | Проверку без restore drill                  |

> [!important] Senior вопрос

> У тебя не «есть бэкапы». У тебя есть RPO, RTO и последний успешный restore drill.

---

### 13. Caching: ускоритель, но не source of truth

Cache нужен, когда read path дорогой или latency критична. Но cache добавляет consistency problem.

| Паттерн       | Как работает                         | Риск                               |
| ------------- | ------------------------------------ | ---------------------------------- |
| Cache-aside   | App читает cache, при miss идёт в DB | Stampede, stale data               |
| Read-through  | Cache сам грузит данные              | Сложнее контролировать failures    |
| Write-through | Запись идёт через cache в DB         | Higher write latency               |
| Write-behind  | Cache пишет в DB async               | Data loss при crash                |
| TTL cache     | Данные живут ограниченное время      | Stale window и synchronized expiry |

Связанные заметки:

- [[08_Integration_Kafka_Redis/Redis Caching Patterns|Redis Caching Patterns]]

- [[08_Integration_Kafka_Redis/Circuit Breaker Retry Timeout Backoff|Circuit Breaker Retry Timeout Backoff]]

- [[12_Observability_Production/Observability Master Map|Observability Master Map]]

---

### 14. Polyglot persistence: когда несколько хранилищ оправданы

Несколько БД оправданы, если у данных разные access patterns и разные consistency requirements. Но каждое новое хранилище добавляет operational cost: backup, monitoring, schema evolution, client libraries, security, incident playbooks, expertise.

| Need                          | Возможное хранилище           | Главное ограничение                           |
| ----------------------------- | ----------------------------- | --------------------------------------------- |
| Transactional source of truth | PostgreSQL/MySQL/Oracle       | Scale writes сложнее, нужен schema discipline |
| Full-text search              | Elasticsearch/OpenSearch      | Eventual consistency, не source of truth      |
| Cache/session/rate limit      | Redis                         | Memory, eviction, persistence trade-offs      |
| High-volume analytics         | ClickHouse/BigQuery/Snowflake | Не OLTP transaction boundary                  |
| Document aggregate            | MongoDB                       | Cross-document consistency дороже             |
| Key-value at cloud scale      | DynamoDB                      | Partition key design определяет всё           |

---

### 15. Debug path: как Senior разбирает database incident

```mermaid

flowchart TD

    A[Symptom: p99/5xx/timeouts] --> B{DB or app?}

    B --> C[Check app pool metrics]

    B --> D[Check DB CPU/I/O/wait events]

    C --> E[Active/idle/pending connections]

    D --> F[Top queries / pg_stat_statements]

    F --> G[EXPLAIN ANALYZE on suspect query]

    G --> H{Bad plan?}

    H --> I[Stats/index/query rewrite]

    H --> J[Locks/deadlocks/long tx]

    J --> K[Kill/rollback offender or reduce contention]

    I --> L[Deploy safe fix + monitor]

    K --> L

```

Senior не начинает с «добавим индекс». Он сначала локализует bottleneck:

1. App threads ждут DB connection или DB query?

2. Pool exhausted из-за slow queries или слишком маленького pool?

3. DB занята CPU, I/O, locks, WAL, checkpoints, vacuum?

4. Один запрос создаёт план-катастрофу или вся нагрузка выросла?

5. Проблема появилась после deploy, migration, traffic spike, data growth или stats drift?

6. Есть ли rollback/fallback без потери данных?

---

## Senior answer (30-60 секунд на собесе)

Database Master Map для Senior Java Backend — это способ мыслить о базе как о consistency и performance boundary системы, а не как о месте, куда ORM сохраняет entities.

В production это нужно, чтобы выбрать правильную модель данных, держать транзакционные инварианты, читать query plans, проектировать индексы под реальные access patterns, понимать MVCC/locks/isolation, безопасно проводить migrations и диагностировать p95/p99 latency.

Под капотом любая серьёзная БД — это storage engine, buffer/cache, transaction manager, lock manager, optimizer, executor, WAL/redo log, replication и maintenance-процессы вроде vacuum/analyze. Java-приложение добавляет свои слои: connection pool, Spring transaction proxy, ORM persistence context и serialization boundary.

Ломается всё это на плохой модели данных, N+1, unbounded queries, неправильных индексах, long transactions, lock contention, миграциях без compatibility window, read replicas со stale reads и попытке лечить DB проблему увеличением connection pool.

Trade-off: реляционная БД даёт сильную корректность и гибкие запросы, но требует дисциплины в schema, migrations, indexes и transaction boundaries. Не надо использовать одну OLTP-БД как analytics warehouse, search engine, distributed queue и cache одновременно, если workload уже перерос её естественную область.

---

## Production case

Симптом: после релиза checkout-service p95 вырос с 180 мс до 2.8 секунд, p99 иногда уходил за 10 секунд. Ошибок в приложении почти не было, но HikariCP начал показывать рост `pending threads`. CPU приложения был нормальный, CPU PostgreSQL вырос, появились sporadic timeouts.

Гипотезы:

- connection pool слишком маленький;

- PostgreSQL не хватает CPU;

- новая версия приложения делает больше запросов;

- lock contention на таблице orders;

- плохой query plan после изменения фильтра;

- N+1 из-за новой DTO projection.

Как проверяли:

1. Сравнили Hikari metrics: active connections почти всегда на max, pending threads растут.

2. Посмотрели top queries через `pg_stat_statements`: один query стал занимать большую часть total time.

3. Открыли SQL logs приложения: новый endpoint делал 101 запрос на один request вместо 2–3.

4. Для самого тяжёлого query сняли `EXPLAIN ANALYZE` на staging с production-like данными.

5. Проверили locks: lock contention был следствием долгих запросов, а не первопричиной.

6. Проверили deploy diff: новая DTO доставала `order.getLines().size()` для каждой строки списка.

Root cause: ORM N+1 плюс отсутствие индекса под новый фильтр `customer_id + created_at`. Один API request сначала выбирал последние заказы клиента, потом отдельным запросом считал lines для каждого order. При росте traffic это забило DB connection pool и усилило lock wait на write path.

Плохой Java pattern:

```java

package demo.db.incident;



import java.util.List;



class CheckoutQueryService {

    private final OrderRepository orderRepository;



    CheckoutQueryService(OrderRepository orderRepository) {

        this.orderRepository = orderRepository;

    }



    List<OrderDto> history(long customerId) {

        return orderRepository.findLatestByCustomer(customerId).stream()

            .map(order -> new OrderDto(order.id(), order.lines().size(), order.status()))

            .toList();

    }

}



interface OrderRepository {

    List<Order> findLatestByCustomer(long customerId);

}



record Order(long id, String status, List<OrderLine> lines) {

}



record OrderLine(long id) {

}



record OrderDto(long orderId, int lineCount, String status) {

}

```

Фикс:

- заменили entity loading на projection query с агрегированным `line_count`;

- добавили composite index под фильтр и сортировку;

- ограничили page size;

- добавили integration test с query counter;

- добавили performance smoke на endpoint;

- добавили dashboard: top queries, pool pending, DB wait events, p95/p99 per endpoint.

Prevention:

- запретили отдавать JPA entities в read-heavy API;

- для новых endpoint-ов обязали описывать access pattern и expected cardinality;

- добавили checklist: pagination, indexes, query count, EXPLAIN for hot queries;

- ввели staging dataset, близкий по cardinality к production;

- code review rule: любые `.stream().map(entity -> entity.getChildren())` в transaction-sensitive коде требуют отдельного внимания.

---

## Что упускают на Middle, но обязаны знать на Senior

### 1. Query shape важнее «наличия индекса»

Middle: «надо добавить индекс на колонку». Senior: «какой exact query, какие predicates, какой порядок колонок, cardinality, selectivity, sort, limit, join, actual vs estimated rows, write overhead?»

---

### 2. ORM не отменяет базу

JPA/Hibernate скрывает SQL, но не отменяет network round-trips, transaction isolation, locks, indexes, query plans и persistence context. На Senior-уровне нужно уметь идти от Java method до конкретного SQL и плана выполнения.

---

### 3. Isolation надо объяснять через anomalies

Недостаточно назвать READ COMMITTED и REPEATABLE READ. Нужно объяснить dirty read, non-repeatable read, phantom, lost update, write skew, serialization failure и как конкретная БД это реализует.

---

### 4. Connection pool — это backpressure, а не ускоритель

Увеличение pool может ускорить систему только если БД недогружена и запросы короткие. Если БД уже saturating по CPU/I/O/locks, большой pool усилит очередь внутри БД и ухудшит p99.

---

### 5. Миграции — часть runtime compatibility

Senior думает не только «DDL применился», а «старое и новое приложение могут работать одновременно?», «можно ли откатиться?», «какой lock возьмёт миграция?», «как идёт backfill?», «что будет с репликацией?».

---

### 6. Replication не решает consistency автоматически

Read replica помогает read scaling, но может ломать read-your-writes. Нужно понимать replica lag, routing reads, sticky session, primary reads после write и business tolerance к stale data.

---

### 7. Backup без restore drill — почти мусор

Если команда ни разу не восстанавливала backup в controlled drill, она не знает реальный RTO. Senior спрашивает не «есть ли backup», а «когда был последний restore test и сколько занял?».

---

## Типичные ошибки и антипаттерны

### 1. Лечить slow DB увеличением connection pool

Плохо:

```java

package demo.db.pool;



import com.zaxxer.hikari.HikariConfig;



class BadPoolConfig {

    HikariConfig config() {

        HikariConfig config = new HikariConfig();

        config.setMaximumPoolSize(200);

        return config;

    }

}

```

Почему ломается: если PostgreSQL уже ждёт disk/locks/CPU, 200 concurrent queries создадут ещё больше contention. Pool должен ограничивать давление на БД, а не превращать её в очередь без контроля.

Лучше: измерить active/pending, top queries, wait events, p95/p99, потом чинить query/index/transaction boundary. Pool size считать от capacity БД и характера запросов.

---

### 2. Offset pagination на большой таблице

Плохо: endpoint принимает `page=50000&size=50`, а БД вынуждена отсортировать и пропустить миллионы строк.

Лучше: keyset/cursor pagination по стабильному ordering key.

```java

package demo.db.pagination;



import java.time.Instant;

import java.util.List;



class OrderPageService {

    private final OrderReadRepository repository;



    OrderPageService(OrderReadRepository repository) {

        this.repository = repository;

    }



    List<OrderRow> nextPage(long customerId, Instant lastCreatedAt, long lastId, int limit) {

        return repository.findNext(customerId, lastCreatedAt, lastId, Math.min(limit, 100));

    }

}



interface OrderReadRepository {

    List<OrderRow> findNext(long customerId, Instant lastCreatedAt, long lastId, int limit);

}



record OrderRow(long id, Instant createdAt, String status) {

}

```

---

### 3. Длинная транзакция вокруг remote call

Плохо:

```java

package demo.db.transaction;



import org.springframework.transaction.annotation.Transactional;



class PaymentService {

    private final PaymentGateway gateway;

    private final PaymentRepository repository;



    PaymentService(PaymentGateway gateway, PaymentRepository repository) {

        this.gateway = gateway;

        this.repository = repository;

    }



    @Transactional

    void pay(long orderId) {

        repository.markProcessing(orderId);

        gateway.charge(orderId);

        repository.markPaid(orderId);

    }

}



interface PaymentGateway {

    void charge(long orderId);

}



interface PaymentRepository {

    void markProcessing(long orderId);

    void markPaid(long orderId);

}

```

Почему ломается: транзакция держит connection и locks во время сетевого вызова. При latency spike в payment gateway приложение начинает душить DB pool.

Лучше: разделить DB transaction и remote call, использовать outbox/state machine/idempotency.

---

### 4. Индекс на каждую колонку

Плохо: «чтобы запросы были быстрые, поставим индексы на все поля фильтрации».

Почему ломается:

- write amplification;

- больше WAL/redo;

- дольше migrations/backfills;

- planner может выбрать не тот индекс;

- memory/cache pressure;

- индексы могут простаивать.

Senior-подход: индекс под конкретные hot queries, проверка через `EXPLAIN ANALYZE`, мониторинг unused/duplicate indexes.

---

### 5. Использовать Elasticsearch как source of truth

Плохо: писать order status только в search index, потому что «там быстрый поиск».

Почему ломается: search engine обычно eventual-consistent, index refresh asynchronous, mapping changes сложные, reindex может занять часы, транзакционных guarantees как в OLTP-БД нет.

Правильный подход: source of truth в OLTP-БД, search index обновляется через CDC/outbox/event pipeline, есть rebuild strategy.

---

### 6. Миграция без совместимости версий приложения

Плохо: deploy удаляет колонку, которую старая версия приложения ещё читает. Rolling deployment получает 500 на части pods.

Лучше: expand/contract и compatibility window: сначала добавить новое, потом dual-write/read switch, потом удалить старое после подтверждения.

---

### 7. Blind retry на database errors

Плохо:

```java

package demo.db.retry;



class BadRetryService {

    String runWithRetry(DbOperation operation) {

        for (int attempt = 0; attempt < 10; attempt++) {

            try {

                return operation.run();

            } catch (RuntimeException ignored) {

                // retry everything

            }

        }

        throw new IllegalStateException("failed");

    }

}



interface DbOperation {

    String run();

}

```

Почему ломается: retry не должен одинаково обрабатывать serialization failure, duplicate key, constraint violation, lock timeout, connection reset и syntax error. Ещё нужен idempotency, backoff, jitter и ограничение количества попыток.

---

## Практика руками

1. **Собери mini performance lab на PostgreSQL + Testcontainers.**

   Создай таблицу `orders` на 1–5 млн строк, endpoint/benchmark через Java, два запроса: один с подходящим composite index, второй без. Проверяемый результат: p95 и `EXPLAIN ANALYZE` до/после.

2. **Поймай N+1 в Spring Data JPA.**

   Сделай `Order -> OrderLine`, endpoint истории заказов, включи SQL logs и посчитай количество запросов. Исправь через projection/fetch join/entity graph. Проверяемый результат: было 101 query, стало 1–2.

3. **Смоделируй deadlock.**

   Два потока обновляют две строки в разном порядке. Проверь error, логи, retry policy. Исправь одинаковым порядком lock acquisition. Проверяемый результат: deadlock исчезает или корректно retried.

4. **Проверь isolation anomaly.**

   В двух transactions воспроизведи non-repeatable read или write skew на выбранной СУБД. Потом поменяй isolation и объясни, что изменилось. Проверяемый результат: конкретная anomaly показана логами.

5. **Проверь read replica lag scenario концептуально.**

   В тестовом стенде или mock layer сделай write на primary и immediate read с replica-like задержкой. Проверяемый результат: API показывает stale read, потом добавлен primary-read-after-write или sticky strategy.

6. **Сделай migration expand/contract.**

   Через Flyway/Liquibase добавь новую колонку, dual-write, backfill chunks, switch read, drop old позже. Проверяемый результат: старое и новое приложение совместимы в промежуточной фазе.

7. **Настрой database observability dashboard.**

   Минимум: connection pool active/idle/pending, query latency, top SQL, locks, slow queries, deadlocks, replication lag, migration duration. Проверяемый результат: один dashboard и список alert thresholds.

---

## Interview questions

1. Что должен знать Senior Java Backend про базы данных сверх CRUD и индексов?

2. Как ты подходишь к выбору между PostgreSQL, MongoDB, Redis, Elasticsearch и DynamoDB?

3. Почему наличие индекса не гарантирует быстрый запрос?

4. Как читать `EXPLAIN ANALYZE` и что смотреть первым?

5. Чем logical transaction в Spring отличается от physical transaction в БД?

6. Почему `@Transactional` не всегда открывает транзакцию?

7. Что такое MVCC и какую цену он имеет?

8. Чем READ COMMITTED отличается от REPEATABLE READ в PostgreSQL?

9. Чем поведение MySQL/InnoDB REPEATABLE READ отличается от PostgreSQL REPEATABLE READ?

10. Что такое lost update и как его предотвращать?

11. Что такое write skew и почему обычные locks могут его не поймать?

12. Как работает optimistic locking в Hibernate?

13. Когда нужен pessimistic locking?

14. Почему deadlock может быть нормальным production event?

15. Как правильно делать retry database transaction?

16. Что такое connection pool exhaustion и как понять причину?

17. Почему увеличение Hikari maximumPoolSize может ухудшить ситуацию?

18. Что такое N+1 и почему он часто появляется в DTO mapping?

19. Как доказать, что latency endpoint вызвана БД, а не JVM?

20. Как безопасно добавить NOT NULL колонку на большую таблицу?

21. Что такое expand/contract migration?

22. Почему rollback schema migration сложнее, чем rollback application code?

23. Чем replication отличается от backup?

24. Что такое RPO и RTO для базы?

25. Как проверить, что backup реально рабочий?

26. Чем read replica опасна для read-your-writes сценариев?

27. Что такое replica lag и как он проявляется в API?

28. Когда cursor pagination лучше offset pagination?

29. Что такое covering index и почему index-only scan в PostgreSQL не всегда работает?

30. Как понять, что индекс лишний?

31. Чем partial index полезен в production?

32. Когда BRIN индекс лучше B-tree?

33. Когда GIN индекс нужен для JSONB, а когда лучше нормализовать схему?

34. Почему JSONB в PostgreSQL не делает PostgreSQL «MongoDB без минусов»?

35. Когда денормализация оправдана?

36. Когда materialized view оправдана?

37. Как бы ты спроектировал audit/history table для большого write volume?

38. Как делать backfill без убийства production?

39. Почему long transaction опасна даже если она только читает?

40. Как autovacuum связан с performance?

41. Что такое table/index bloat?

42. Как понять, что проблема в locks?

43. Как понять, что проблема в плохой statistics?

44. Что делать, если один query внезапно выбрал плохой plan?

45. Почему cache-aside может привести к stampede?

46. Почему нельзя считать Redis source of truth по умолчанию?

47. Как связаны outbox pattern и database transaction?

48. Как тестировать DB-dependent code без mock базы?

49. Какие database tests должны быть на Testcontainers?

50. Как бы ты за 10 минут объяснил junior-у, почему база данных — это часть архитектуры, а не инфраструктурная деталь?

### 50 follow-up вопросов

1. Какой exact query pattern ты сначала попросишь перед созданием индекса?

2. Что означает selectivity и почему boolean column часто плохой индекс?

3. Как порядок колонок в composite index влияет на план?

4. Почему индекс `(a, b)` не всегда заменяет индекс `(b, a)`?

5. Как `ORDER BY` и `LIMIT` влияют на выбор индекса?

6. Почему function call в `WHERE` может сломать использование обычного индекса?

7. Когда expression index лучше переписывания запроса?

8. Что такое index bloat и откуда он берётся?

9. Как отличить sequential scan как проблему от sequential scan как правильного плана?

10. Почему low cardinality index иногда всё равно полезен?

11. Что ты проверишь, если estimated rows отличаются от actual rows в 1000 раз?

12. Почему `EXPLAIN ANALYZE` на write query опасен?

13. Что даёт `BUFFERS` в плане PostgreSQL?

14. Как nested loop превращается в катастрофу?

15. Когда hash join лучше nested loop?

16. Что такое prepared statements plan caching и где он может мешать?

17. Как ORM batching влияет на DB round-trips?

18. Почему dirty checking Hibernate может стать performance issue?

19. Что такое first-level cache Hibernate и как он может скрыть баг в тесте?

20. Почему `@Transactional(readOnly = true)` не является magic performance switch?

21. Как transaction timeout отличается от query timeout?

22. Почему remote call внутри transaction опасен даже если он быстрый «обычно»?

23. Что произойдёт с DB connection во время долгой transaction?

24. Как `REQUIRES_NEW` может исчерпать pool?

25. Что такое rollback-only и почему возникает `UnexpectedRollbackException`?

26. Как сделать idempotent retry после serialization failure?

27. Почему retry без backoff ухудшает contention?

28. Как advisory locks отличаются от row locks?

29. Когда `SELECT FOR UPDATE SKIP LOCKED` полезен?

30. Какие риски у job queue на PostgreSQL?

31. Чем CDC отличается от polling outbox table?

32. Почему transaction log/WAL важен для performance?

33. Как checkpoint может повлиять на latency?

34. Почему слишком много индексов увеличивает WAL?

35. Что такое hot partition в DynamoDB или sharded DB?

36. Почему shard key невозможно легко поменять постфактум?

37. Когда partitioning не ускоряет запросы?

38. Почему partition pruning может не сработать?

39. Как retention policy связана с partitioning?

40. Чем logical replication полезна для migration?

41. Что может сломаться при schema migration на read replicas?

42. Как rolling deploy влияет на schema compatibility?

43. Почему full table scan на маленькой таблице нормален?

44. Почему cache invalidation сложнее, чем cache population?

45. Как бороться с cache stampede?

46. Что такое negative caching и где он опасен?

47. Когда Elasticsearch/OpenSearch нужно обновлять через outbox?

48. Почему MongoDB transaction не делает document model равным relational model?

49. Как ты оценишь DB readiness перед крупным релизом?

50. Какие три dashboard-а ты откроешь первым при DB incident?

---

## Шпаргалка на 30 секунд

- База = consistency boundary + query engine + storage engine + operational system.

- Начинай с access patterns и invariants, а не с «таблиц» или «индексов».

- Индекс ускоряет конкретный query shape, но платится writes/storage/WAL/maintenance.

- `EXPLAIN ANALYZE`: сравни estimated vs actual rows, loops, buffers, join type, sort, timing.

- Transactions: Spring proxy ≠ DB transaction; isolation/locks/MVCC живут в СУБД.

- Long tx, N+1, bad pagination, migrations без compatibility и большой pool — частые production killers.

- Replication не backup; backup без restore drill не доказан.

- Cache/search/NoSQL не должны становиться source of truth без явной consistency story.

---

## Что почитать дальше

### Официальные и англоязычные источники

1. [PostgreSQL Documentation — Chapter 11. Indexes](https://www.postgresql.org/docs/current/indexes.html) — базовая официальная точка по индексам PostgreSQL: типы, ограничения, index-only scans, expression/partial indexes.

2. [PostgreSQL Documentation — Chapter 13. Concurrency Control](https://www.postgresql.org/docs/current/mvcc.html) — MVCC, isolation, locking и то, что нужно знать каждому backend-разработчику с PostgreSQL.

3. [PostgreSQL Documentation — Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html) — официальный минимум по чтению планов запросов.

4. [PostgreSQL Documentation — Routine Vacuuming](https://www.postgresql.org/docs/current/routine-vacuuming.html) — почему vacuum/autovacuum влияет на performance и wraparound safety.

5. [MySQL 8.4 Reference Manual — InnoDB Locking and Transaction Model](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-transaction-model.html) — для сравнения PostgreSQL и InnoDB по locks/isolation.

6. [Use The Index, Luke — Markus Winand](https://use-the-index-luke.com/) — лучший developer-friendly материал по SQL indexing и query tuning.

7. [CMU 15-445/645 Database Systems](https://15445.courses.cs.cmu.edu/) — системное понимание DBMS internals: storage, indexes, transactions, recovery, execution.

8. [MongoDB Docs — Transactions](https://www.mongodb.com/docs/manual/core/transactions/) — чтобы не фантазировать про NoSQL guarantees, а смотреть реальные read/write concern и transaction semantics.

9. [AWS DynamoDB Read Consistency](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html) — хорошая точка для понимания eventual vs strong consistency в managed NoSQL.

10. [Redis Docs — Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/) и [Redis Docs — Eviction](https://redis.io/docs/latest/develop/reference/eviction/) — почему Redis cache/state требует отдельной durability и eviction модели.

### Русские ресурсы

1. [Habr / Postgres Professional — MVCC-1. Изоляция](https://habr.com/ru/companies/postgrespro/articles/442804/) — сильный русскоязычный разбор MVCC и isolation в PostgreSQL.

2. [Habr / Postgres Professional — серия «Индексы в PostgreSQL»](https://habr.com/ru/companies/postgrespro/articles/326096/) — глубокая серия по индексам PostgreSQL на русском; читать постепенно.

3. [YouTube — Школа backend. PostgreSQL. Анализ запросов](https://www.youtube.com/watch?v=4g2CJv0jRk0) — практический вход в анализ запросов и планы.

4. [YouTube — Школа backend. PostgreSQL. Индексы, часть 1](https://www.youtube.com/watch?v=sNCKlklvGO0) — нормальная база по индексам без учебниковой воды.

5. [YouTube — Андрей Сальников, «Индексы в PostgreSQL. Как понять, что создавать»](https://www.youtube.com/watch?v=ju9F8OvnL4E) — хороший доклад именно про мышление вокруг выбора индексов.

6. [YouTube — PostgreSQL, MVCC, транзакции, блокировки, уровни изоляции](https://www.youtube.com/watch?v=tvH3EsphPVM) — полезно для закрепления concurrency части голосом.

---

## Недостающие смежные темы

- PostgreSQL Internals — storage layout, heap/index pages, WAL, checkpoints, buffer cache; нужно для сильного production/debug уровня.

- SQL Query Optimization Patterns — отдельная заметка под rewrites: joins, subqueries, window functions, CTE materialization, pagination.

- Database Observability — метрики, wait events, pg_stat_statements, slow query logs, dashboards, alerts.

- Database Migration Strategy — expand/contract, backfill, online indexes, rollback compatibility; [[07_Databases/Flyway Liquibase|Flyway Liquibase]] покрывает инструменты, но нужна стратегия.

- Backup Restore Disaster Recovery — RPO/RTO, PITR, restore drills, backup corruption; это отдельная production-тема.

- Connection Pooling HikariCP — pool sizing, leak detection, maxLifetime, backpressure; критично для Java backend.

- Optimistic and Pessimistic Locking — JPA `@Version`, `SELECT FOR UPDATE`, retries, lost update; рядом с transactions.

- Outbox CDC Debezium — bridge между database transaction и event-driven architecture.

- Database Sharding — shard key, resharding, hot partitions, cross-shard transactions; часто спрашивают на system design.

- Data Retention Archiving — partition lifecycle, legal retention, cold storage, delete/backfill без убийства production.
