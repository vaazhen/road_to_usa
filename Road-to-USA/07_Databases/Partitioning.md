---
type: skill
area: Databases
level: senior
status: weak
current_score: 1
target_score: 3
priority: P1
review: 2026-07-03
tags:
  - senior
  - java-backend
  - databases
related:
---

# Partitioning

## TL;DR

Partitioning — это разбиение одной большой логической таблицы на несколько физических частей по ключу: чаще всего по времени, tenant, region или hash bucket. Для Java backend это нужно не «чтобы запросы магически стали быстрее», а чтобы planner мог отрезать лишние куски данных, а операции обслуживания стали дешёвыми: drop/archive старых данных, vacuum/analyze по частям, локальные индексы, controlled backfill.

Главная Senior-мысль: partitioning помогает только тогда, когда partition key совпадает с реальными access patterns и retention policy. Если запросы не фильтруют по partition key, partitioning может сделать хуже: больше partitions, больше planning overhead, больше индексов, сложнее migrations и риск блокировок.

Версия в этой заметке: фокус на PostgreSQL 16-18 declarative partitioning, с явным сравнением Oracle 19c/23ai/26ai и MySQL 8.4+. Для SQL Server/ClickHouse/BigQuery принципы похожи, но детали DDL, constraints, pruning и indexes отличаются.

---

## Mental model

Представь не одну огромную бухгалтерскую папку за 10 лет, а шкаф с подписанными ящиками: `orders_2026_01`, `orders_2026_02`, `orders_2026_03`. На дверце шкафа написано `orders` — это parent table. Приложение продолжает спрашивать «дай заказы», но заведующий архивом сначала смотрит на дату в запросе и открывает только нужные ящики.

Если запрос звучит: «дай заказы за март 2026», архивист открывает один ящик. Это partition pruning. Если запрос звучит: «дай заказ по email без даты», архивист вынужден открыть все ящики. Это уже не ускорение, а fan-out по partitions.

Где метафора ломается так же, как реальная БД:

> [!warning] Где partitioning не спасает

> - Если запрос не содержит partition key, БД часто проверяет много partitions.

> - Если partition key выбран плохо, hot partition получает почти всю нагрузку.

> - Если partitions слишком много, planning, metadata и maintenance становятся проблемой.

> - Если unique constraint не включает partition key, многие СУБД не могут гарантировать global uniqueness обычным локальным индексом.

> - Если приложение делает update partition key, строка может физически переехать в другую partition, что дороже обычного update.

Запомни: partitioning — это не «разрезать таблицу для скорости». Это договор между schema design, query patterns, retention policy и operations.

---

## Как это работает внутри

### Карта темы

```mermaid
mindmap
  root((Partitioning))
    Why
      Partition pruning
      Retention by DROP partition
      Smaller indexes
      Vacuum maintenance
      Bulk load archive
    Strategies
      Range
      List
      Hash
      Composite
      Interval Oracle
    Query planner
      Partition key predicates
      Pruning
      Statistics
      Index choice
      Planning overhead
    Constraints indexes
      Local indexes
      Unique constraints
      Primary key limitations
      Foreign keys
      Default partition
    Java backend
      Query shape
      JPA Hibernate
      Spring transactions
      Flyway Liquibase
      Testcontainers
    Operations
      Attach detach
      Backfill
      Locking
      Monitoring
      Retention jobs
```

> [!note] Один тезис

> Partitioning — это physical design optimization. Код приложения должен знать access pattern, но не должен напрямую знать имена partitions.

---

### Что такое partitioned table

В PostgreSQL partitioned table — это виртуальная parent table без собственного хранения. Данные лежат в partitions, каждая partition — обычная таблица с границами значений. Insert в parent маршрутизируется в конкретную partition по partition key.

```mermaid

flowchart TD

  A[Application SQL: SELECT * FROM orders WHERE created_at >= ...] --> B[Parent table: orders]

  B --> C{Planner checks partition bounds}

  C -->|matches date| D[orders_2026_01]

  C -->|matches date| E[orders_2026_02]

  C -->|excluded| F[orders_2025_12]

  D --> G[Local index scan / seq scan]

  E --> G

```

| Понятие           | Что означает                                        | Senior-нюанс                                             |
| ----------------- | --------------------------------------------------- | -------------------------------------------------------- |
| Parent table      | Логическая таблица, к которой обращается приложение | В PostgreSQL сама parent table не хранит rows            |
| Partition         | Физическая таблица/segment с частью строк           | Имеет свои индексы, stats и maintenance                  |
| Partition key     | Колонка или expression, по которому режем данные    | Должен совпадать с query filters и lifecycle данных      |
| Partition pruning | Исключение ненужных partitions из плана             | Работает только если planner видит predicate по key      |
| Partition bounds  | Диапазон/list/hash-границы partition                | Ошибка в bounds = insert failure или попадание в default |
| Default partition | Partition для значений вне явных bounds             | Удобно, но может стать скрытой помойкой                  |

---

### Partitioning vs sharding vs indexing

Эти термины часто смешивают, но на собесе Senior обязан развести их сразу.

| Механизм     | Что режет                        | Где живут части                | Что решает                      | Что не решает                               |
| ------------ | -------------------------------- | ------------------------------ | ------------------------------- | ------------------------------------------- |
| Index        | Путь доступа к строкам           | В той же БД                    | Быстрый lookup/range scan       | Retention, bulk drop, очень большие indexes |
| Partitioning | Таблицу внутри одной БД          | Обычно тот же database/cluster | Pruning, maintenance, retention | Горизонтальное масштабирование по узлам     |
| Sharding     | Данные между узлами/БД           | Разные nodes/clusters          | Scale-out, storage/throughput   | Простые joins, global transactions          |
| Archiving    | Старые данные в другое хранилище | Другая таблица/БД/S3           | Стоимость хранения, размер OLTP | Быстрые online-запросы по архиву            |

> [!tip] Как сказать на интервью

> Partitioning уменьшает объём данных, который трогает один запрос или maintenance operation внутри одной логической таблицы. Sharding распределяет данные по разным узлам. Index ускоряет поиск внутри выбранного набора данных.

---

### Основные стратегии partitioning

| Стратегия | Пример key                              | Когда подходит                                | Главный риск                                       |
| --------- | --------------------------------------- | --------------------------------------------- | -------------------------------------------------- |
| Range     | `created_at`, `id`, `amount`            | Time-series, audit, orders, events, retention | Hot current partition, запросы без диапазона       |
| List      | `country`, `region`, `tenant_tier`      | Небольшой конечный набор категорий            | Новое значение требует новой partition или default |
| Hash      | `customer_id`, `tenant_id`              | Равномерное распределение нагрузки            | Плохо для time retention и range queries           |
| Composite | `RANGE(created_at)` + `HASH(tenant_id)` | Большие multi-tenant/time-series таблицы      | Сложнее DDL, monitoring, migrations                |
| Interval  | `created_at` в Oracle                   | Автоматическое создание range partitions      | Контроль naming/maintenance и runaway partitions   |

Range partitioning по времени — самый частый backend-case:

```sql

CREATE TABLE orders (

  id bigint NOT NULL,

  customer_id bigint NOT NULL,

  created_at timestamptz NOT NULL,

  status text NOT NULL,

  total_cents bigint NOT NULL,

  PRIMARY KEY (id, created_at)

) PARTITION BY RANGE (created_at);



CREATE TABLE orders_2026_01

  PARTITION OF orders

  FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');



CREATE TABLE orders_2026_02

  PARTITION OF orders

  FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');

```

Почему `PRIMARY KEY (id, created_at)`, а не просто `(id)`? В PostgreSQL unique/primary constraint на partitioned table должен включать все partition key columns, чтобы uniqueness можно было проверить локально по partitions.

---

### Как planner делает partition pruning

Partition pruning — это момент, когда planner/executor исключает partitions, которые точно не могут содержать нужные строки.

```sql

EXPLAIN (ANALYZE, BUFFERS)

SELECT *

FROM orders

WHERE created_at >= TIMESTAMPTZ '2026-02-01'

  AND created_at <  TIMESTAMPTZ '2026-03-01'

  AND customer_id = 42;

```

Хороший признак: в плане видна только нужная partition, например `orders_2026_02`, а не `Append` по десяткам partitions.

Плохой запрос:

```sql

EXPLAIN (ANALYZE, BUFFERS)

SELECT *

FROM orders

WHERE customer_id = 42;

```

Если таблица partitioned by `created_at`, но запроса по `created_at` нет, planner может пойти во все partitions и искать `customer_id = 42` отдельно в каждой.

| Query shape                                           | Partition key виден planner-у | Ожидаемое поведение                                      |
| ----------------------------------------------------- | ----------------------------: | -------------------------------------------------------- |
| `WHERE created_at >= ? AND created_at < ?`            |                            Да | Pruning по range partitions                              |
| `WHERE date(created_at) = ?`                          |                     Не всегда | Может сломать pruning/index usage из-за function wrapper |
| `WHERE customer_id = ?` при partition by `created_at` |                           Нет | Fan-out по partitions                                    |
| `WHERE created_at BETWEEN ? AND ?`                    |        Да, но проверь границы | Pruning, если типы и timezone корректны                  |
| `WHERE created_at >= now() - interval '7 days'`       |    Зависит от planner/runtime | Обычно можно, но проверять через EXPLAIN                 |
| `WHERE created_at::date = ?`                          |                          Риск | Лучше range predicate без cast колонки                   |

> [!danger] Главный production-баг

> ORM или developer заворачивает partition key в функцию: `date(created_at) = :day`. Запрос выглядит красиво, но БД хуже использует partition pruning и index. Правильнее: `created_at >= :dayStart AND created_at < :dayEnd`.

---

### Indexes на partitioned tables

Partitioning не отменяет индексы. Чаще наоборот: тебе нужны локальные индексы на каждой partition.

```sql

CREATE INDEX orders_2026_02_customer_idx

ON orders_2026_02 (customer_id, created_at DESC);

```

В PostgreSQL можно создать index на parent table, и PostgreSQL создаст matching indexes на partitions. Но это не «один глобальный индекс» в Oracle-смысле, а набор partition indexes.

```sql

CREATE INDEX orders_customer_created_idx

ON orders (customer_id, created_at DESC);

```

| Тип индекса                   | Где типично встречается   | Что важно                                                                |
| ----------------------------- | ------------------------- | ------------------------------------------------------------------------ |
| Local partition index         | PostgreSQL, Oracle, MySQL | Индекс физически отдельный на partition                                  |
| Global index                  | Oracle                    | Может ускорять global lookup, но усложняет partition maintenance         |
| Parent-level index definition | PostgreSQL                | Создаёт/управляет индексами partitions, но не делает единый global index |
| Partial index                 | PostgreSQL                | Может быть полезнее partitioning для некоторых predicates                |
| BRIN index                    | PostgreSQL                | Часто хорош для append-only time-series данных                           |

> [!note] Senior-нюанс

> Если запрос ищет `WHERE id = ?` без даты, а table partitioned by date, каждый локальный index по `id` всё равно проверяется во многих partitions. Это может быть хуже одного большого global index в непартиционированной таблице.

---

### Local vs global uniqueness

Уникальность в partitioned tables — болезненная тема.

| Требование           | Простая реализация                                            | Проблема                                        |
| -------------------- | ------------------------------------------------------------- | ----------------------------------------------- |
| Unique per partition | `UNIQUE (tenant_id, created_at, external_id)`                 | Работает, если включает partition key           |
| Global unique `id`   | Sequence/UUID + app-level гарантия                            | БД может не иметь global unique index           |
| Global unique email  | Отдельная lookup table                                        | Нужна транзакционная дисциплина                 |
| Idempotency key      | Таблица `idempotency_keys` без partition или с правильным key | Нельзя полагаться на partitioned orders без key |

Пример отдельной таблицы для global uniqueness:

```sql

CREATE TABLE customer_email_registry (

  email text PRIMARY KEY,

  customer_id bigint NOT NULL,

  created_at timestamptz NOT NULL DEFAULT now()

);

```

В Java/Spring это часто оборачивают в одну транзакцию: сначала insert в registry, потом insert в partitioned business table. Если registry insert падает по unique violation — бизнес-операция не создаёт дубль.

---

### Retention: почему DROP partition часто важнее ускорения SELECT

Одно из лучших применений partitioning — удаление старых данных.

Плохо:

```sql

DELETE FROM audit_log

WHERE created_at < now() - interval '180 days';

```

На большой таблице это может дать долгую транзакцию, много dead tuples, vacuum pressure, replication lag и locks.

Лучше:

```sql

DROP TABLE audit_log_2025_01;

```

Или сначала detach/archive:

```sql

ALTER TABLE audit_log DETACH PARTITION audit_log_2025_01;

-- export/archive if needed

DROP TABLE audit_log_2025_01;

```

| Операция             | Без partitioning                      | С partitioning                |
| -------------------- | ------------------------------------- | ----------------------------- |
| Удалить старый месяц | Большой `DELETE`, dead tuples, vacuum | `DROP`/`DETACH` partition     |
| Перестроить index    | На всю таблицу                        | На одну partition             |
| Analyze stats        | Общая большая таблица                 | Per-partition stats           |
| Backfill archive     | Долгий scan/update                    | Attach/detach/swap partitions |
| Vacuum pressure      | Высокий на всей таблице               | Локализован по partitions     |

---

### Partition maintenance flow

Типичный flow для monthly partitions:

```mermaid

flowchart TD

  A[Create future partitions] --> B[Create local indexes]

  B --> C[Analyze new partitions]

  C --> D[Application writes current data]

  D --> E[Monitor default partition and insert failures]

  E --> F[Detach old partition]

  F --> G[Archive or verify backup]

  G --> H[Drop old partition]

```

Пример pre-create partitions:

```sql

CREATE TABLE audit_log_2026_07

  PARTITION OF audit_log

  FOR VALUES FROM ('2026-07-01') TO ('2026-08-01');



CREATE TABLE audit_log_2026_08

  PARTITION OF audit_log

  FOR VALUES FROM ('2026-08-01') TO ('2026-09-01');

```

> [!tip] Практический стандарт

> Для time-range partitioning держи partitions заранее: текущая + несколько будущих. Отсутствие будущей partition должно ловиться мониторингом до полуночи/начала месяца, а не ошибкой insert в production.

---

### Default partition: удобно, но опасно

Default partition принимает строки, которые не попали ни в одну явную partition.

```sql

CREATE TABLE audit_log_default

  PARTITION OF audit_log DEFAULT;

```

Плюсы: insert не падает при неожиданном значении key. Минусы: default partition может незаметно разрастись, а потом операции attach/create новой partition будут вынуждены проверять default на пересечение.

| Сценарий              | Default partition помогает |    Default partition опасна |
| --------------------- | -------------------------: | --------------------------: |
| Ошибка в данных       |       Да, insert не падает | Да, мусор копится незаметно |
| Нет будущей partition |           Да, сервис живёт |    Да, потом сложный repair |
| NULL в partition key  |                         Да |  Да, если NULL не ожидается |
| Strict data quality   |                        Нет |         Да, лучше fail fast |
| High-volume stream    |                     Иногда |     Очень опасна без alerts |

Правило: default partition должна быть пустой или почти пустой. Если она растёт — это incident или data quality bug.

---

### Partitioning в PostgreSQL, Oracle, MySQL

| Возможность              | PostgreSQL                           | Oracle                                      | MySQL                                         |
| ------------------------ | ------------------------------------ | ------------------------------------------- | --------------------------------------------- |
| Range partitioning       | Да                                   | Да                                          | Да                                            |
| List partitioning        | Да                                   | Да                                          | Да                                            |
| Hash partitioning        | Да                                   | Да                                          | Да                                            |
| Composite partitioning   | Да                                   | Да, очень развито                           | Ограниченно/зависит от варианта               |
| Interval partitioning    | Нет в таком виде                     | Да                                          | Нет                                           |
| Global indexes           | Нет классических global indexes      | Да                                          | Нет в Oracle-смысле                           |
| Attach/detach partition  | Да                                   | Да                                          | Есть partition maintenance DDL                |
| Primary key ограничения  | Unique должен включать partition key | Больше вариантов из-за global/local indexes | Unique keys должны включать partition columns |
| Авто-создание partitions | Через tooling/extensions/jobs        | Interval partitions                         | Обычно вручную/tooling                        |

> [!warning] Не переносить blindly

> Partitioning design из Oracle нельзя просто скопировать в PostgreSQL: global indexes, interval partitions, online maintenance и optimizer-поведение отличаются. То же касается MySQL InnoDB и PostgreSQL.

---

### Java/Spring integration

Partitioning должен быть прозрачен для приложения: репозитории ходят в parent table. Но query shape в Java обязан помогать planner-у.

Плохо:

```java

package demo;



import java.time.LocalDate;

import java.util.List;

import org.springframework.jdbc.core.JdbcTemplate;



public class BadOrderRepository {

    private final JdbcTemplate jdbc;



    public BadOrderRepository(JdbcTemplate jdbc) {

        this.jdbc = jdbc;

    }



    public List<Long> findOrderIds(LocalDate day) {

        return jdbc.queryForList(

            "select id from orders where date(created_at) = ?",

            Long.class,

            day

        );

    }

}

```

Лучше:

```java

package demo;



import java.sql.Timestamp;

import java.time.Instant;

import java.time.LocalDate;

import java.time.ZoneOffset;

import java.util.List;

import org.springframework.jdbc.core.JdbcTemplate;



public class OrderRepository {

    private final JdbcTemplate jdbc;



    public OrderRepository(JdbcTemplate jdbc) {

        this.jdbc = jdbc;

    }



    public List<Long> findOrderIds(LocalDate day) {

        Instant from = day.atStartOfDay().toInstant(ZoneOffset.UTC);

        Instant to = day.plusDays(1).atStartOfDay().toInstant(ZoneOffset.UTC);



        return jdbc.queryForList(

            "select id from orders where created_at >= ? and created_at < ?",

            Long.class,

            Timestamp.from(from),

            Timestamp.from(to)

        );

    }

}

```

Почему это важно: planner видит диапазон по `created_at` и может отрезать partitions.

---

### JPA/Hibernate и partitioning

JPA обычно не знает, что таблица partitioned. Это хорошо: entity остаётся обычной.

```java

package demo;



import jakarta.persistence.Column;

import jakarta.persistence.Entity;

import jakarta.persistence.Id;

import jakarta.persistence.IdClass;

import jakarta.persistence.Table;

import java.time.Instant;



@Entity

@Table(name = "orders")

@IdClass(OrderId.class)

public class OrderEntity {

    @Id

    private Long id;



    @Id

    @Column(name = "created_at", nullable = false)

    private Instant createdAt;



    @Column(name = "customer_id", nullable = false)

    private Long customerId;



    protected OrderEntity() {

    }

}

```

| JPA-нюанс                | Почему важно                                                               |
| ------------------------ | -------------------------------------------------------------------------- |
| Composite primary key    | Может понадобиться из-за требования включить partition key                 |
| Queries must include key | Repository methods должны фильтровать по partition key, если нужен pruning |
| Batch inserts            | Попадание в разные partitions может влиять на batch locality               |
| Schema generation        | Hibernate DDL не должен быть главным инструментом для partitioned schema   |
| Migrations               | Partition DDL лучше держать во Flyway/Liquibase/scripts                    |
| Native queries           | Часто нужны для maintenance и EXPLAIN                                      |

> [!danger] Антипаттерн

> Включить `hibernate.hbm2ddl.auto=update` и ожидать, что Hibernate корректно будет управлять partitioned schema. Для production partitioning DDL должен быть явным и проверенным migration процессом.

---

### Flyway/Liquibase и partition DDL

Создание partitions — это schema operation. Его надо версионировать или автоматизировать controlled job-ом.

Пример Flyway migration:

```sql

-- V20260701__create_audit_log_partitions.sql

CREATE TABLE IF NOT EXISTS audit_log_2026_07

  PARTITION OF audit_log

  FOR VALUES FROM ('2026-07-01') TO ('2026-08-01');



CREATE TABLE IF NOT EXISTS audit_log_2026_08

  PARTITION OF audit_log

  FOR VALUES FROM ('2026-08-01') TO ('2026-09-01');

```

Для регулярных time partitions часто лучше отдельный maintenance job, но он должен быть observable и idempotent.

```java

package demo;



import java.time.YearMonth;

import org.springframework.jdbc.core.JdbcTemplate;

import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class PartitionMaintenanceService {

    private final JdbcTemplate jdbc;



    public PartitionMaintenanceService(JdbcTemplate jdbc) {

        this.jdbc = jdbc;

    }



    @Transactional

    public void createMonthlyPartition(YearMonth month) {

        String table = "audit_log_" + month.toString().replace("-", "_");

        String from = month.atDay(1).toString();

        String to = month.plusMonths(1).atDay(1).toString();



        jdbc.execute("""

            CREATE TABLE IF NOT EXISTS %s

            PARTITION OF audit_log

            FOR VALUES FROM ('%s') TO ('%s')

            """.formatted(table, from, to));

    }

}

```

> [!warning] Безопасность

> Такой код допустим только если table name строится из строго контролируемого значения, а не из пользовательского input. DDL нельзя параметризовать обычными bind variables так же, как значения в DML.

---

### Миграция большой таблицы на partitioning без простоя

На большой existing table нельзя просто сделать `ALTER TABLE ... PARTITION BY`. Часто нужен expand/backfill/swap.

```mermaid

flowchart TD

  A[Existing table orders_old] --> B[Create new partitioned table orders_new]

  B --> C[Create partitions and indexes]

  C --> D[Dual-write or triggers for delta]

  D --> E[Backfill historical data in chunks]

  E --> F[Validate counts and checksums]

  F --> G[Short lock window]

  G --> H[Rename swap or view switch]

  H --> I[Monitor query plans]

  I --> J[Drop/archive old table later]

```

| Шаг                   | Что проверять                       | Риск                |
| --------------------- | ----------------------------------- | ------------------- |
| Create new table      | Constraints, indexes, permissions   | Schema drift        |
| Backfill chunks       | Lag, locks, replication, batch size | Long transactions   |
| Dual-write/delta sync | Idempotency, order, error handling  | Divergence          |
| Validation            | Counts, checksums, business samples | Silent data loss    |
| Swap                  | Lock window, rollback plan          | Production downtime |
| Post-swap             | Plans, latency, error rate          | Planner regression  |

---

### Observability для partitioning

На Senior-уровне мало создать partitions. Нужно видеть, что они работают.

PostgreSQL диагностика partitions:

```sql

SELECT

  nmsp_parent.nspname AS parent_schema,

  parent.relname AS parent,

  child.relname AS partition

FROM pg_inherits

JOIN pg_class parent ON pg_inherits.inhparent = parent.oid

JOIN pg_class child ON pg_inherits.inhrelid = child.oid

JOIN pg_namespace nmsp_parent ON nmsp_parent.oid = parent.relnamespace

WHERE parent.relname = 'orders'

ORDER BY child.relname;

```

Размеры partitions:

```sql

SELECT

  relname AS partition,

  pg_size_pretty(pg_total_relation_size(oid)) AS total_size

FROM pg_class

WHERE relname LIKE 'orders_2026_%'

ORDER BY relname;

```

Поиск default partition growth:

```sql

SELECT count(*)

FROM audit_log_default;

```

| Метрика                 | Почему важна                                  |
| ----------------------- | --------------------------------------------- |
| Number of partitions    | Слишком много partitions увеличивают overhead |
| Rows/size per partition | Видно skew и hot partitions                   |
| Default partition rows  | Early warning для routing/key bugs            |
| Query plans             | Проверка partition pruning                    |
| Planning time           | Может расти при большом числе partitions      |
| Insert errors           | Отсутствие partition или bad key              |
| Retention job duration  | Рост duration = будущий incident              |
| Replication lag         | DDL/backfill/drop могут влиять на replicas    |

---

## Senior answer (30-60 секунд на собесе)

Partitioning — это разбиение большой логической таблицы на физические partitions по ключу, например по времени, tenant или hash. В production это используют не только для ускорения SELECT, а для управляемости больших таблиц: partition pruning, локальные индексы, быстрый retention через drop/detach partition, меньше vacuum/index maintenance на весь объём.

Внутри parent table маршрутизирует строки в partitions, а planner по bounds исключает ненужные partitions, если запрос содержит predicate по partition key. Ломается это, когда key не совпадает с query patterns, когда ORM прячет key внутри функции, когда partitions слишком много, когда unique constraints не включают key, когда default partition растёт незаметно или когда maintenance DDL берёт locks в peak time.

Trade-off: меньше данных трогаем в правильных запросах и проще lifecycle данных, но получаем сложнее schema management, migrations, monitoring, constraints и query design. Не нужно использовать partitioning на маленьких таблицах, на таблицах без понятного retention/access pattern, как замену индексам или как замену sharding.

---

## Production case

Симптом: таблица `audit_log` выросла до 1.8 млрд строк. API `GET /users/{id}/audit?from=&to=` иногда отвечал 8-12 секунд, nightly delete старше 180 дней шёл часами, на primary рос autovacuum pressure, а на replicas появлялся replication lag. CPU был не главным bottleneck; основная боль была в I/O, index bloat и maintenance.

Гипотезы:

- не хватает индекса по `(user_id, created_at)`;

- плохая статистика;

- запросы используют function wrapper на `created_at`;

- nightly delete создаёт слишком много dead tuples;

- retention надо делать не delete-ом, а drop partition;

- таблица подходит под monthly range partitioning.

Как проверяли:

```sql

EXPLAIN (ANALYZE, BUFFERS)

SELECT id, action, created_at

FROM audit_log

WHERE user_id = 42

  AND created_at >= TIMESTAMPTZ '2026-02-01'

  AND created_at <  TIMESTAMPTZ '2026-03-01'

ORDER BY created_at DESC

LIMIT 100;

```

Дополнительно проверили:

- `pg_stat_statements` по top latency и shared blocks read;

- размер таблицы и индексов через `pg_total_relation_size`;

- длительность autovacuum;

- query patterns из application logs;

- количество запросов без `created_at`;

- impact nightly delete на replication lag.

Root cause: таблица была append-heavy и time-retention-based, но физически хранилась как одна огромная таблица. Индекс `(user_id, created_at)` был слишком большим, плохо помещался в memory, а nightly `DELETE WHERE created_at < ...` создавал миллионы dead tuples. Часть запросов ещё и использовала `date(created_at) = ?`, что ухудшало использование индекса.

Фикс:

1. Создали новую partitioned table по `RANGE(created_at)` с monthly partitions.

2. Добавили локальный индекс `(user_id, created_at DESC)` на parent/partitions.

3. Переписали Java repository с `date(created_at)` на range predicate.

4. Backfill сделали chunks по дням, с ограничением batch size и monitoring replication lag.

5. Для delta использовали controlled dual-write на короткий период.

6. Swap сделали в maintenance window с rollback plan.

7. Retention заменили на `DETACH/DROP PARTITION`.

8. Добавили job создания partitions на 3 месяца вперёд и alert на default partition rows > 0.

Результат: p95 запроса за последние 30 дней снизился с секунд до сотен миллисекунд, nightly retention стал занимать минуты/секунды вместо часов, autovacuum pressure ушёл с основной таблицы на отдельные partitions.

Как предотвратили повтор:

- добавили performance regression test с `EXPLAIN` snapshot для ключевых запросов;

- запретили function wrapper вокруг partition key в repository review checklist;

- добавили dashboard: partition count, current partition size, default partition rows, retention duration, planning time;

- добавили runbook для ручного создания future partition;

- в data design review для новых больших таблиц появился вопрос: «какой lifecycle данных и есть ли natural partition key?».

---

## Что упускают на Middle, но обязаны знать на Senior

1. **Partitioning не равен ускорению.**

   Он ускоряет только запросы, где planner может исключить partitions. Если фильтр не содержит partition key, partitioning часто ухудшает latency из-за fan-out.

2. **Retention часто важнее SELECT performance.**

   Senior думает не только про `SELECT`, но и про `DELETE`, `VACUUM`, `ANALYZE`, index rebuild, backup, archive и replication lag.

3. **Unique constraints завязаны на partition key.**

   В PostgreSQL и MySQL нельзя просто ожидать global unique index на partitioned table. Надо проектировать ключи, registry tables или другой механизм uniqueness.

4. **Default partition — это operational debt.**

   Она спасает insert, но скрывает bugs. Если default partition не мониторится, она становится мусорным баком, который потом блокирует attach/maintenance.

5. **Partition count имеет цену.**

   Слишком мелкие partitions могут увеличить planning time, metadata overhead, DDL duration, autovacuum bookkeeping и сложность мониторинга.

6. **DDL на partitions может брать locks.**

   Attach/detach/drop/create index — это не бесплатные операции. Их надо тестировать на копии объёма и планировать с lock timeout.

7. **ORM может испортить query shape.**

   Hibernate/Criteria/Specification легко генерируют SQL, где partition key завернут в cast/function или отсутствует. Senior проверяет реальный SQL и `EXPLAIN ANALYZE`.

---

## Типичные ошибки и антипаттерны

### 1. Partitioning без query pattern

Плохо:

```sql

CREATE TABLE orders (

  id bigint NOT NULL,

  customer_id bigint NOT NULL,

  created_at timestamptz NOT NULL,

  status text NOT NULL

) PARTITION BY RANGE (created_at);

```

А основные запросы такие:

```sql

SELECT * FROM orders WHERE id = $1;

SELECT * FROM orders WHERE customer_id = $1 ORDER BY created_at DESC LIMIT 20;

```

Почему плохо: первый запрос без `created_at` может проверять все partitions. Второй частично лучше из-за `ORDER BY created_at`, но pruning всё равно не происходит без range predicate.

---

### 2. Function wrapper вокруг partition key

Плохо:

```sql

SELECT *

FROM audit_log

WHERE date(created_at) = DATE '2026-07-01';

```

Лучше:

```sql

SELECT *

FROM audit_log

WHERE created_at >= TIMESTAMPTZ '2026-07-01 00:00:00+00'

  AND created_at <  TIMESTAMPTZ '2026-07-02 00:00:00+00';

```

Почему: range predicate лучше для partition pruning и index usage.

---

### 3. Слишком мелкие partitions

Плохо: daily partitions на таблице с 5 лет retention и несколькими tenants, без реальной нужды.

| Granularity | Когда нормально                                  | Когда плохо                        |
| ----------- | ------------------------------------------------ | ---------------------------------- |
| Hourly      | Огромный ingest, короткий retention, time-series | Обычный OLTP                       |
| Daily       | Большой event/audit stream                       | Мало данных в день                 |
| Monthly     | Частый default для audit/orders/history          | Если hot partition слишком большая |
| Yearly      | Низкий объём, простой retention                  | Если запросы чаще по дням/месяцам  |

---

### 4. Нет future partitions

Плохо: 1 августа в 00:00 insert падает, потому что есть partition только до июля.

```sql

ERROR: no partition of relation "audit_log" found for row

```

Что делать:

- pre-create partitions заранее;

- alert за N дней до отсутствующей partition;

- runbook для ручного create;

- default partition использовать только осознанно и мониторить.

---

### 5. Global uniqueness ожидают от local indexes

Плохо:

```sql

CREATE TABLE payments (

  id bigint NOT NULL,

  created_at timestamptz NOT NULL,

  external_id text NOT NULL

) PARTITION BY RANGE (created_at);



-- В PostgreSQL такой unique без partition key для parent невозможен/невалиден как global guarantee

CREATE UNIQUE INDEX payments_external_id_uq ON payments (external_id);

```

Лучше:

```sql

CREATE TABLE payment_external_id_registry (

  external_id text PRIMARY KEY,

  payment_id bigint NOT NULL,

  created_at timestamptz NOT NULL

);

```

---

### 6. Retention через DELETE вместо DROP partition

Плохо:

```sql

DELETE FROM audit_log

WHERE created_at < now() - interval '180 days';

```

Лучше:

```sql

ALTER TABLE audit_log DETACH PARTITION audit_log_2025_01;

DROP TABLE audit_log_2025_01;

```

Почему: `DELETE` создаёт dead tuples и требует vacuum; `DROP` убирает целую physical relation.

---

### 7. Backfill одной огромной транзакцией

Плохо:

```sql

INSERT INTO audit_log_new

SELECT * FROM audit_log_old;

```

Лучше: backfill по chunks, с контролем lag и retry.

```sql

INSERT INTO audit_log_new

SELECT *

FROM audit_log_old

WHERE created_at >= TIMESTAMPTZ '2026-01-01'

  AND created_at <  TIMESTAMPTZ '2026-01-02';

```

---

## Практика руками

1. **Сравнить план с pruning и без pruning.**

   Создай partitioned table `orders` по месяцам, залей хотя бы 1-3 млн строк через `generate_series`. Выполни `EXPLAIN (ANALYZE, BUFFERS)` для запроса с `created_at` и без него. Проверяемый результат: в первом плане меньше partitions.

2. **Поймать ошибку function wrapper.**

   Выполни `WHERE date(created_at) = ?`, затем перепиши на `created_at >= ? AND created_at < ?`. Проверяемый результат: разные планы и buffers.

3. **Сделать retention через detach/drop.**

   Создай 6 monthly partitions, удали старую через `DELETE`, потом на новой копии через `DROP PARTITION`. Проверяемый результат: сравни duration, dead tuples, vacuum need.

4. **Проверить unique constraint limitation.**

   Попробуй создать unique index на `external_id` без partition key в PostgreSQL. Проверяемый результат: поймёшь, почему нужен composite key или registry table.

5. **Написать maintenance job.**

   Сделай Spring service, который создаёт partitions на 3 месяца вперёд. Проверяемый результат: idempotent job, повторный запуск не падает, SQL injection невозможен.

6. **Testcontainers scenario.**

   Подними PostgreSQL через [[06_Spring_Enterprise/Testcontainers|Testcontainers]], прогоняй Flyway migration с partitioned table, затем integration test проверяет insert в нужную partition и план запроса через `EXPLAIN`.

7. **Симулировать default partition incident.**

   Создай default partition, вставь строки с NULL/bad key, потом попробуй добавить новую partition с пересечением. Проверяемый результат: увидишь, почему default надо мониторить.

---

## Interview questions

1. Что такое table partitioning и чем оно отличается от index и sharding?

2. Какие основные стратегии partitioning ты знаешь: range, list, hash, composite? Где каждую использовать?

3. Что такое partition pruning? Как проверить, что оно реально произошло?

4. Почему partitioning может сделать запрос медленнее?

5. Почему запрос `WHERE date(created_at) = ?` опасен для partitioned table?

6. Как устроить retention для audit/event таблицы на 2 млрд строк?

7. Какие проблемы возникают с primary key и unique constraint на partitioned tables?

8. Как мигрировать existing huge table на partitioned table без долгого downtime?

9. Почему default partition может стать production-инцидентом?

10. Что будет, если update меняет partition key?

### 50 доп. вопросов по теме

1. Как выбрать partition key для таблицы `orders`?

2. Почему `created_at` часто хороший partition key, но не всегда?

3. Когда partition by tenant лучше partition by time?

4. Когда hash partitioning лучше range partitioning?

5. Почему hash partitioning плохо подходит для time retention?

6. Как понять, что partitions слишком много?

7. Как planning time связан с количеством partitions?

8. Чем partition pruning отличается от index scan?

9. Что такое partition-wise join?

10. Почему partition-wise join редко получается автоматически в обычном OLTP?

11. Какие queries должны быть в design review перед partitioning?

12. Как проверить, что Hibernate генерирует pruning-friendly SQL?

13. Почему `BETWEEN` с датами может быть опасен?

14. Почему лучше half-open interval `>= from AND < to`?

15. Как timezone влияет на time partitioning?

16. Что делать с late-arriving events?

17. Нужна ли default partition для event stream?

18. Как мониторить default partition?

19. Что делать, если default partition уже выросла до 100 млн строк?

20. Как безопасно добавить новую partition при заполненной default partition?

21. Почему local index не равен global index?

22. Почему global index в Oracle меняет maintenance trade-offs?

23. Как обеспечить global uniqueness в PostgreSQL partitioned table?

24. Что делать с foreign keys на partitioned tables?

25. Как partitioning влияет на batch inserts?

26. Как partitioning влияет на autovacuum?

27. Как partitioning влияет на replication lag?

28. Что опасного в `DROP PARTITION` на primary с replicas?

29. Как тестировать partition DDL в CI?

30. Почему Flyway migration с partitions может быть неудобной?

31. Когда maintenance job лучше миграции?

32. Как сделать partition maintenance idempotent?

33. Какой lock может взять `ATTACH PARTITION`?

34. Зачем `lock_timeout` в partition maintenance scripts?

35. Как сделать backfill без огромной транзакции?

36. Как валидировать backfill?

37. Что такое checksum validation на уровне бизнес-данных?

38. Как переключить приложение на новую partitioned table?

39. Когда использовать view для migration bridge?

40. Почему dual-write опасен?

41. Как partitioning связан с outbox pattern?

42. Нужно ли partitioning для outbox table?

43. Как чистить processed outbox events?

44. Чем partitioning в PostgreSQL отличается от MySQL?

45. Чем partitioning в PostgreSQL отличается от Oracle?

46. Почему Oracle interval partitioning удобен, но требует контроля?

47. Что такое partition exchange в Oracle и зачем он нужен?

48. Когда вместо partitioning лучше BRIN index?

49. Когда вместо partitioning лучше отдельная archive table?

50. Когда вместо partitioning уже нужен sharding?

---

## Шпаргалка на 30 секунд

- Partitioning = одна логическая таблица, много физических partitions по key.

- Помогает, если запросы и retention реально используют partition key.

- Главный win: pruning + cheap retention через drop/detach partition.

- Главный риск: запросы без key → fan-out по partitions.

- Unique/PK часто должны включать partition key; global uniqueness проектируется отдельно.

- Следи за future partitions, default partition, planning time, locks и retention jobs.

---

## Что почитать дальше

1. [PostgreSQL Documentation — Table Partitioning](https://www.postgresql.org/docs/current/ddl-partitioning.html) — официальный базис по declarative partitioning, partitioned table, bounds, pruning и limitations.

2. [PostgreSQL Documentation — EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html) — чтобы проверять pruning, planning time, buffers и реальный план, а не верить дизайну на словах.

3. [Oracle Database VLDB and Partitioning Guide](https://docs.oracle.com/en/database/oracle/oracle-database/26/vldbg/) — сильный источник по enterprise partitioning: range/list/hash/composite, local/global indexes, partition maintenance.

4. [MySQL 8.4 Reference Manual — Partitioning](https://dev.mysql.com/doc/refman/8.4/en/partitioning.html) — ограничения MySQL/InnoDB, partition types, unique key limitations и maintenance commands.

5. [Habr — Партицирование таблиц в PostgreSQL: чек-лист для начинающих](https://habr.com/ru/companies/skyeng/articles/583222/) — хороший русскоязычный практический checklist по PostgreSQL partitioning.

6. [Habr — Партиционирование PostgreSQL: опыт команды RWB](https://habr.com/ru/companies/rwb/articles/1000514/) — свежий production-опыт, особенно про ловушки default partition и operational нюансы.

7. [Habr — pg_partman: автоматизация партиционирования PostgreSQL](https://habr.com/ru/companies/otus/articles/866192/) — полезно, если нужен автоматический lifecycle partitions по времени/числу.

8. [YouTube — PostgreSQL Partitioning in Production: A Practical Guide](https://www.youtube.com/watch?v=edQZauVU-ws) — practical talk про production partitioning и миграционные проблемы.

9. [YouTube — PostgreSQL Partitioning: Slicing and Dicing for Performance and Easier Maintenance, POSETTE 2024](https://www.youtube.com/watch?v=dKJyMj_P-XA) — современный обзор partitioning benefits/trade-offs в Postgres.

10. [Prefect Blog — Database Partitioning in Production Postgres Without Downtime](https://www.prefect.io/blog/database-partitioning-prod-postgres-without-downtime) — хорошая история миграции большой таблицы без простоя, useful для system design.

---

## Недостающие смежные темы

- Indexes Deep Dive — partitioning без понимания B-tree/BRIN/local indexes часто проектируют неправильно.

- PostgreSQL Autovacuum — partitioning часто внедряют из-за vacuum pressure, это отдельная senior-тема.

- Data Archiving Strategy — retention не всегда должен быть только `DROP PARTITION`; нужен lifecycle горячих/холодных данных.

- Sharding — важно отделять partitioning внутри БД от scale-out между nodes.

- [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]] — outbox/event tables часто требуют partitioning из-за append-only и retention.

- JPA Hibernate Query Performance — ORM легко ломает partition pruning неправильным SQL.

- Zero Downtime Database Migration — миграция на partitioned table почти всегда отдельный rollout-проект.

- PostgreSQL BRIN Index — иногда BRIN решает time-series проблему проще, чем partitioning.
