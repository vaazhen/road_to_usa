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

---

# PostgreSQL Indexes

## TL;DR

PostgreSQL index — это отдельная структура доступа к строкам таблицы, которая ускоряет поиск, сортировку, join, uniqueness и некоторые проверки ограничений ценой дополнительной записи, места на диске, vacuum/maintenance и риска неверного выбора planner-ом.

На Senior-уровне важно не «знать виды индексов», а уметь связать query shape, selectivity, statistics, MVCC visibility, write amplification и production diagnostics. Индекс ускоряет только тот запрос, чей predicate/order/join реально совпадает с устройством индекса и для которого planner считает index path дешевле seq scan.

Версия в этой заметке: PostgreSQL 16-18. Базовая механика B-tree/GIN/GiST/BRIN стабильна, но детали planner-а, statistics, deduplication, skip scan, parallel plans и monitoring зависят от версии и настроек.

---

## Mental model

Представь склад с миллионами коробок. Таблица — это сами коробки на стеллажах. Индекс — это отдельная картотека: «email → номер полки», «created_at → диапазон коробок», «jsonb ключ → список коробок». Когда запрос точный, кладовщик не ходит по всему складу, а открывает картотеку и быстро находит нужные полки.

Но картотека не бесплатная. Каждый новый товар нужно записать и в склад, и во все релевантные картотеки. Если картотек слишком много, приёмка товара тормозит. Если картотека сделана не под тот вопрос, кладовщик всё равно пойдёт по складу. Если в картотеке написано «эта коробка на полке 42», но коробка уже удалена старой транзакцией, нужно сходить к самой коробке и проверить видимость через MVCC.

Где метафора ломается так же, как реальный PostgreSQL:

> [!warning] Где индекс не спасает

> - Если запрос возвращает большую долю таблицы, sequential scan может быть дешевле index scan.

> - Если условие написано не по форме индекса, planner может не использовать индекс.

> - Если статистика устарела, planner может выбрать плохой план.

> - Если нужен `Index Only Scan`, но visibility map не показывает страницы как all-visible, PostgreSQL всё равно пойдёт в heap.

> - Если на write-heavy таблицу навесить много индексов, `INSERT/UPDATE/DELETE` станут дороже, а autovacuum получит больше работы.

Запомни: индекс — это не «ускоритель таблицы». Это контракт между запросами, данными, статистикой и стоимостью обслуживания.

---

## Как это работает внутри

### Карта темы

```mermaid
mindmap
  root((PostgreSQL Indexes))
    Access methods
      B-tree
      Hash
      GiST
      SP-GiST
      GIN
      BRIN
      Bloom extension
    Query planner
      Selectivity
      Statistics
      Cost model
      Correlation
      Bitmap scans
      Index only scan
    Index design
      Multicolumn
      Partial
      Expression
      Covering INCLUDE
      Unique
      Concurrent build
    Java backend
      Query shape
      JPA Hibernate
      Pagination
      Transactions
      Testcontainers
    Operations
      Bloat
      Autovacuum
      Reindex
      Unused indexes
      pg_stat_user_indexes
      pg_stat_statements
    Failure modes
      Wrong column order
      Low selectivity
      Stale stats
      Function on column
      Overindexing
```

> [!note] Один тезис

> PostgreSQL не «использует индекс, потому что он есть». Он оценивает альтернативные планы и выбирает тот, у которого ниже estimated cost.

---

### Что физически хранит индекс

Обычный row в PostgreSQL лежит в heap table. Индекс хранит не саму строку, а index key и ссылку на tuple в heap — `TID` (`block number + offset`). Поэтому классический index scan почти всегда состоит из двух шагов: пройти индекс и сходить в heap за строкой.

```mermaid

flowchart TD

  A[SQL predicate: WHERE email = ?] --> B[Planner chooses index path]

  B --> C[B-tree index lookup by email]

  C --> D[Index entry contains TID]

  D --> E[Heap fetch by TID]

  E --> F[MVCC visibility check]

  F --> G[Return visible row]

```

Для `Index Only Scan` PostgreSQL может вернуть данные из индекса без чтения heap, но только если:

- все нужные колонки есть в индексе: key columns или `INCLUDE` columns;

- visibility map показывает, что heap page all-visible для текущей транзакции;

- запросу не нужны данные, которых нет в индексе.

> [!tip] Senior shortcut

> `Index Only Scan` не означает «heap никогда не читается». Смотри `Heap Fetches` в `EXPLAIN (ANALYZE, BUFFERS)`.

---

### Основные access methods

PostgreSQL поддерживает несколько типов индексов: B-tree, Hash, GiST, SP-GiST, GIN, BRIN и extension `bloom`. По умолчанию `CREATE INDEX` создаёт B-tree.

| Тип     | Для чего                                        | Типичные операторы                   | Senior-нюанс                                                               |
| ------- | ----------------------------------------------- | ------------------------------------ | -------------------------------------------------------------------------- |
| B-tree  | Equality, range, sort, min/max, unique          | `=`, `<`, `>`, `BETWEEN`, `ORDER BY` | Основной индекс для OLTP, но порядок колонок критичен                      |
| Hash    | Equality-only lookup                            | `=`                                  | Редко нужен: B-tree тоже хорошо умеет equality и более универсален         |
| GIN     | Много значений внутри одной строки              | jsonb, arrays, full-text search      | Быстрый read, дорогой write, pending list требует внимания                 |
| GiST    | Геометрия, ranges, similarity, nearest-neighbor | overlaps, contains, distance         | Generalized tree: зависит от operator class                                |
| SP-GiST | Разреженные/иерархические структуры             | prefix, points, text radix-like      | Полезен для данных, которые хорошо разбиваются на непересекающиеся области |
| BRIN    | Огромные таблицы с физической корреляцией       | range predicates                     | Очень компактный, но работает как coarse filter                            |
| Bloom   | Много equality-фильтров по разным колонкам      | `=`                                  | Extension, может дать false positives, не замена нормальному B-tree        |

---

### B-tree: дефолтный рабочий конь

B-tree — основной индекс для backend-разработчика. Он хранит отсортированные keys и позволяет быстро искать точные значения, диапазоны и идти по индексу в порядке сортировки. Глубина дерева обычно небольшая даже на больших таблицах, потому что страницы индекса содержат много ссылок.

```sql

CREATE INDEX idx_users_email ON users (email);

CREATE INDEX idx_orders_created_at ON orders (created_at);

CREATE INDEX idx_orders_user_created ON orders (user_id, created_at DESC);

```

Типичные запросы, где B-tree подходит:

```sql

SELECT * FROM users WHERE email = 'a@company.com';

SELECT * FROM orders WHERE created_at >= now() - interval '7 days';

SELECT * FROM orders WHERE user_id = 42 ORDER BY created_at DESC LIMIT 20;

```

Ключевая Senior-идея: multicolumn B-tree индекс — это не «индекс по каждой колонке отдельно». Это отсортированная структура по tuple ключу.

| Индекс                  | Хороший запрос                               | Плохой/сомнительный запрос                                       | Почему                                                 |
| ----------------------- | -------------------------------------------- | ---------------------------------------------------------------- | ------------------------------------------------------ |
| `(user_id, created_at)` | `WHERE user_id = ? ORDER BY created_at DESC` | `WHERE created_at > ?`                                           | Первый столбец не ограничен                            |
| `(status, created_at)`  | `WHERE status = 'NEW' AND created_at > ?`    | `WHERE created_at > ? AND status IN (...)` на низкой selectivity | Может вернуть слишком много rows                       |
| `(tenant_id, id)`       | `WHERE tenant_id = ? AND id = ?`             | `WHERE id = ?`                                                   | Если `id` глобально уникален, нужен отдельный index/PK |
| `(created_at, id)`      | keyset pagination по времени                 | `WHERE user_id = ?`                                              | Индекс не соответствует predicate                      |

> [!warning] Правило левого префикса — полезная эвристика, но не абсолют

> PostgreSQL может использовать skip scan и bitmap strategies в некоторых случаях, но проектировать индекс надо так, будто leading columns должны совпадать с самыми важными equality/range predicates.

---

### Multicolumn indexes: порядок колонок

Для B-tree обычно работает практический порядок:

1. Equality predicates с высокой селективностью и стабильным использованием.

2. Range predicate.

3. Columns для `ORDER BY`.

4. `INCLUDE` columns для покрытия чтения, если нужен index-only path.

Пример для ленты заказов пользователя:

```sql

CREATE INDEX idx_orders_user_created_id

ON orders (user_id, created_at DESC, id DESC)

INCLUDE (total_amount, status);

```

Запрос:

```sql

SELECT id, created_at, total_amount, status

FROM orders

WHERE user_id = ?

  AND (created_at, id) < (?, ?)

ORDER BY created_at DESC, id DESC

LIMIT 50;

```

Почему это хороший индекс:

- `user_id` режет данные по пользователю;

- `(created_at DESC, id DESC)` совпадает с сортировкой и keyset pagination;

- `id` делает порядок стабильным при одинаковом `created_at`;

- `INCLUDE` покрывает select list без увеличения key sort order.

---

### INCLUDE и covering indexes

`INCLUDE` добавляет non-key columns в leaf pages индекса. Они не участвуют в сортировке и поиске, но могут позволить `Index Only Scan`.

```sql

CREATE INDEX idx_orders_status_created_include

ON orders (status, created_at DESC)

INCLUDE (id, total_amount, customer_id);

```

| Key column                                      | INCLUDE column                 |
| ----------------------------------------------- | ------------------------------ |
| Участвует в search/order                        | Только хранится в leaf pages   |
| Влияет на размер и структуру поиска             | Увеличивает размер индекса     |
| Может участвовать в unique constraint semantics | Не участвует в uniqueness      |
| Нужен для predicates/order                      | Нужен для covering select list |

> [!danger] INCLUDE — не бесплатный cache

> Если включить большие/часто обновляемые колонки, индекс раздуется, update станет дороже, а шанс HOT update уменьшится.

---

### Partial indexes

Partial index строится только на части таблицы. Это один из самых production-полезных инструментов PostgreSQL.

```sql

CREATE INDEX idx_orders_active_created

ON orders (created_at DESC)

WHERE status IN ('NEW', 'PROCESSING');

```

Он полезен, когда большая часть таблицы не интересна частым запросам.

```sql

SELECT *

FROM orders

WHERE status IN ('NEW', 'PROCESSING')

ORDER BY created_at DESC

LIMIT 100;

```

| Кейс                                | Partial index помогает? | Почему                                                               |
| ----------------------------------- | ----------------------- | -------------------------------------------------------------------- |
| Активные заказы из огромной истории | Да                      | Индекс маленький и горячий                                           |
| Soft delete: `deleted_at IS NULL`   | Да                      | Часто нужен только live subset                                       |
| Multi-tenant с одним крупным tenant | Иногда                  | Predicate должен соответствовать реальным запросам                   |
| Нестабильное условие с параметром   | Осторожно               | Planner должен доказать, что query predicate implies index predicate |

> [!warning] Частая ловушка

> Partial index используется только если planner понимает, что условие запроса гарантированно попадает в predicate индекса. Небрежная форма SQL или generic prepared plan может помешать.

---

### Expression indexes

Expression index хранит результат выражения.

```sql

CREATE INDEX idx_users_lower_email ON users (lower(email));

```

Запрос должен совпадать по выражению:

```sql

SELECT * FROM users WHERE lower(email) = lower(?);

```

Для case-insensitive email часто лучше рассмотреть `citext` или нормализацию email на записи. Expression index хорош, но он добавляет стоимость вычисления на write path и может быть менее очевиден для команды.

| Подход                                     | Плюс                              | Минус                                       |
| ------------------------------------------ | --------------------------------- | ------------------------------------------- |
| `lower(email)` expression index            | Быстро внедрить, не меняет модель | Нужно всегда писать тот же expression       |
| Нормализованная колонка `email_normalized` | Ясная модель, проще constraints   | Нужно гарантировать консистентность         |
| `citext`                                   | Удобно для case-insensitive text  | Extension и свои нюансы collation/semantics |

---

### Unique indexes и constraints

В PostgreSQL unique constraint обычно реализуется через unique index. Но с точки зрения модели данных лучше объявлять именно constraint, если это бизнес-инвариант.

```sql

ALTER TABLE users ADD CONSTRAINT uq_users_email UNIQUE (email);

```

Partial unique index полезен для условной уникальности:

```sql

CREATE UNIQUE INDEX uq_users_active_email

ON users (email)

WHERE deleted_at IS NULL;

```

Так можно разрешить несколько soft-deleted пользователей с тем же email, но запретить два активных.

> [!tip] Senior distinction

> Unique constraint — это часть логической схемы. Unique index — физический механизм. Иногда нужен именно partial unique index, потому что constraint с условием напрямую не выражается обычным `UNIQUE`.

---

### GIN: JSONB, arrays, full-text search

GIN (`Generalized Inverted Index`) хранит mapping от элемента к списку строк, где этот элемент встречается. Он подходит для значений, внутри которых много ключей/токенов: `jsonb`, arrays, `tsvector`.

```sql

CREATE INDEX idx_events_payload_gin ON events USING gin (payload jsonb_path_ops);

CREATE INDEX idx_articles_fts ON articles USING gin (search_vector);

```

Примеры запросов:

```sql

SELECT * FROM events WHERE payload @> '{"type":"payment_failed"}';

SELECT * FROM articles WHERE search_vector @@ plainto_tsquery('russian', 'индексы postgres');

```

| GIN operator class | Кейс                                      | Нюанс                             |
| ------------------ | ----------------------------------------- | --------------------------------- |
| `jsonb_ops`        | Больше операторов по JSONB                | Индекс обычно больше              |
| `jsonb_path_ops`   | Часто быстрее/меньше для containment `@>` | Поддерживает меньше операторов    |
| `gin_trgm_ops`     | Поиск по `LIKE/ILIKE`, similarity         | Нужен extension `pg_trgm`         |
| default array GIN  | Поиск элементов массивов                  | Следи за cardinality и write cost |

> [!danger] GIN на write-heavy таблице

> GIN может быть дорогим на запись. Для high-write потоков следи за `fastupdate`, pending list, autovacuum и latency spikes.

---

### GiST и SP-GiST

GiST — generalized search tree. Он не один конкретный алгоритм, а framework для разных operator classes: ranges, geometry, full-text alternatives, nearest-neighbor.

```sql

CREATE INDEX idx_bookings_period_gist ON bookings USING gist (period);

```

Пример range overlap:

```sql

SELECT *

FROM bookings

WHERE period && tstzrange(now(), now() + interval '2 hours');

```

SP-GiST полезен для данных, которые естественно разбиваются на непересекающиеся области: точки, prefix-like text, IP-like структуры. В обычном Java backend его спрашивают реже, но Senior должен знать, что это не «ещё один B-tree», а отдельный access method под специальные data distributions.

---

### BRIN: маленький индекс для огромных таблиц

BRIN (`Block Range Index`) хранит summary по диапазонам heap pages: например min/max `created_at` для группы страниц. Он не знает каждую строку, зато очень маленький.

```sql

CREATE INDEX idx_events_created_brin

ON events USING brin (created_at)

WITH (pages_per_range = 64);

```

BRIN хорош для append-only/time-series таблиц, где физический порядок строк коррелирует с индексируемой колонкой.

| Ситуация                               | BRIN подходит? | Почему                             |
| -------------------------------------- | -------------- | ---------------------------------- |
| `events` append-only по `created_at`   | Да             | Значения физически идут по времени |
| Random UUID lookup                     | Нет            | Нет корреляции и точности          |
| Таблица на миллиарды строк с retention | Да             | Индекс компактный и дешёвый        |
| Частые updates, перемешивающие порядок | Плохо          | Summary становится менее полезным  |

---

### Как planner выбирает индекс

Planner оценивает стоимость планов на основе statistics, cardinality/selectivity, correlation, random/sequential page cost, available memory, parallelism и предполагаемого числа heap fetches.

```mermaid

flowchart TD

  A[SQL query] --> B[Parse and rewrite]

  B --> C[Planner reads stats]

  C --> D{Estimate selectivity}

  D --> E[Seq Scan cost]

  D --> F[Index Scan cost]

  D --> G[Bitmap Heap Scan cost]

  D --> H[Index Only Scan cost]

  E --> I{Cheapest estimated plan}

  F --> I

  G --> I

  H --> I

  I --> J[Executor runs plan]

```

| План                                     | Когда типично появляется                            | Что смотреть                     |
| ---------------------------------------- | --------------------------------------------------- | -------------------------------- |
| `Seq Scan`                               | Маленькая таблица или большая доля rows             | Не всегда плохо                  |
| `Index Scan`                             | Малый subset, нужен ordered access                  | Heap fetches могут быть дорогими |
| `Index Only Scan`                        | Все данные есть в индексе и visibility map помогает | `Heap Fetches`                   |
| `Bitmap Index Scan` + `Bitmap Heap Scan` | Средний subset, комбинация индексов                 | `Recheck Cond`, heap blocks      |
| `Parallel Seq Scan`                      | Большая таблица, много строк                        | Может быть лучше индекса         |

> [!question] Почему индекс есть, но не используется?

> Самые частые причины: низкая селективность, устаревшая статистика, неподходящий порядок колонок, функция над колонкой, не тот operator class, generic prepared plan, type cast, collation mismatch, запрос возвращает слишком много строк, `ORDER BY` не совпадает с индексом.

---

### Bitmap scans

PostgreSQL может сначала собрать bitmap TID-ов из одного или нескольких индексов, а потом пачками читать heap pages.

```sql

CREATE INDEX idx_orders_status ON orders (status);

CREATE INDEX idx_orders_created_at ON orders (created_at);



EXPLAIN (ANALYZE, BUFFERS)

SELECT *

FROM orders

WHERE status = 'PAID'

  AND created_at >= now() - interval '30 days';

```

Planner может выбрать `BitmapAnd` двух индексов. Это не всегда хуже composite index, но если запрос критичный и стабильный, composite index обычно даёт более предсказуемый план.

| Подход                                  | Когда норм                            | Когда плохо                      |
| --------------------------------------- | ------------------------------------- | -------------------------------- |
| BitmapAnd из двух single-column indexes | Ad-hoc фильтры, средняя селективность | Hot path с latency SLO           |
| Composite index                         | Стабильный query shape                | Слишком много вариаций запросов  |
| Partial composite index                 | Частый subset                         | Predicate должен быть стабильным |

---

### Индексы и MVCC

PostgreSQL index entry может ссылаться на heap tuple, который не виден текущей транзакции. Поэтому executor обязан проверять MVCC visibility в heap, если не может довериться visibility map.

Это объясняет несколько production-фактов:

- index scan может делать много heap fetches;

- dead tuples в heap и index влияют на latency;

- autovacuum важен для производительности чтения, а не только для освобождения места;

- index-only scan зависит от vacuum/visibility map;

- long-running transactions мешают cleanup и ухудшают index/heap health.

Связка с [[07_Databases/MVCC|MVCC]] обязательна: плохая история с vacuum часто выглядит как «индекс перестал помогать».

---

### Индексы и write path

Каждый индекс добавляет работу на запись. При `INSERT` нужно вставить entry в каждый индекс. При `UPDATE` индексируемой колонки нужно обновить соответствующие index entries. При `DELETE` старые entries становятся мусором до vacuum.

| Операция                    | Как индекс влияет                                       |
| --------------------------- | ------------------------------------------------------- |
| `INSERT`                    | Больше индексов = больше insert work и WAL              |
| `UPDATE` indexed column     | Нужно менять index entries, HOT update часто невозможен |
| `UPDATE` non-indexed column | Может быть HOT update, если хватает места на странице   |
| `DELETE`                    | Dead tuples остаются до vacuum                          |
| bulk load                   | Индексы могут сильно замедлить загрузку                 |

> [!warning] Overindexing

> На read-heavy системе лишний индекс может быть почти незаметен. На write-heavy системе он превращается в latency, WAL volume, replication lag, autovacuum pressure и bloat.

---

### CREATE INDEX CONCURRENTLY

Обычный `CREATE INDEX` может блокировать writes. Для production обычно используют `CREATE INDEX CONCURRENTLY`, чтобы не блокировать обычные DML операции.

```sql

CREATE INDEX CONCURRENTLY idx_orders_status_created

ON orders (status, created_at DESC);

```

Но у concurrent build есть trade-offs:

| Вариант                     | Плюс                              | Минус                                               |
| --------------------------- | --------------------------------- | --------------------------------------------------- |
| `CREATE INDEX`              | Быстрее, проще                    | Блокирует writes на таблице                         |
| `CREATE INDEX CONCURRENTLY` | Не блокирует обычные writes       | Дольше, больше фаз, нельзя внутри transaction block |
| `REINDEX CONCURRENTLY`      | Можно чинить/перестраивать online | Дольше и тяжелее по ресурсам                        |

> [!danger] Migration trap

> Flyway/Liquibase часто запускают миграции в transaction. `CREATE INDEX CONCURRENTLY` нельзя выполнять внутри transaction block. Для такой миграции нужен special configuration.

---

### Как диагностировать индексы

Минимальный набор Senior-команд:

```sql

EXPLAIN (ANALYZE, BUFFERS)

SELECT * FROM orders WHERE user_id = 42 ORDER BY created_at DESC LIMIT 20;

```

```sql

SELECT schemaname, relname, indexrelname, idx_scan, idx_tup_read, idx_tup_fetch

FROM pg_stat_user_indexes

ORDER BY idx_scan ASC;

```

```sql

SELECT relname, seq_scan, seq_tup_read, idx_scan, idx_tup_fetch, n_tup_ins, n_tup_upd, n_tup_del

FROM pg_stat_user_tables

ORDER BY seq_tup_read DESC;

```

```sql

SELECT indexrelid::regclass AS index_name, pg_size_pretty(pg_relation_size(indexrelid)) AS size

FROM pg_index

ORDER BY pg_relation_size(indexrelid) DESC

LIMIT 20;

```

| Метрика         | Где смотреть           | Как читать                            |
| --------------- | ---------------------- | ------------------------------------- |
| `idx_scan`      | `pg_stat_user_indexes` | Сколько раз индекс использовали       |
| `idx_tup_read`  | `pg_stat_user_indexes` | Сколько index entries прочитали       |
| `idx_tup_fetch` | `pg_stat_user_indexes` | Сколько heap rows fetched через index |
| `seq_scan`      | `pg_stat_user_tables`  | Сколько sequential scans было         |
| `n_dead_tup`    | `pg_stat_user_tables`  | Примерный dead tuple pressure         |
| query latency   | `pg_stat_statements`   | Какие запросы реально дорогие         |

> [!tip] Не удаляй индекс только по `idx_scan = 0`

> Сначала проверь период наблюдения, reset stats, constraints, rare critical queries, standby workload, reporting jobs и emergency paths.

---

### Java backend: где индексы ломаются из-за кода

Backend-разработчик часто ломает использование индекса не DDL-ом, а формой запроса.

#### 1. Функция над колонкой без expression index

Плохо:

```java

package demo;



import org.springframework.jdbc.core.JdbcTemplate;

import org.springframework.stereotype.Repository;



@Repository

class UserRepository {

    private final JdbcTemplate jdbc;



    UserRepository(JdbcTemplate jdbc) {

        this.jdbc = jdbc;

    }



    boolean existsByEmail(String email) {

        String sql = "select exists(select 1 from users where lower(email) = lower(?))";

        return Boolean.TRUE.equals(jdbc.queryForObject(sql, Boolean.class, email));

    }

}

```

Если есть только `CREATE INDEX ON users(email)`, запрос по `lower(email)` может не использовать его эффективно. Нужен expression index или нормализованная колонка.

#### 2. Offset pagination

Плохо на больших offset:

```java

package demo;



import java.util.List;

import org.springframework.jdbc.core.JdbcTemplate;

import org.springframework.stereotype.Repository;



@Repository

class OrderRepository {

    private final JdbcTemplate jdbc;



    OrderRepository(JdbcTemplate jdbc) {

        this.jdbc = jdbc;

    }



    List<Long> page(long userId, int limit, int offset) {

        return jdbc.queryForList(

            "select id from orders where user_id = ? order by created_at desc limit ? offset ?",

            Long.class,

            userId,

            limit,

            offset

        );

    }

}

```

Даже с индексом `(user_id, created_at DESC)` большой `OFFSET` заставляет PostgreSQL пройти и отбросить много строк.

Лучше keyset pagination:

```java

package demo;



import java.time.Instant;

import java.util.List;

import org.springframework.jdbc.core.JdbcTemplate;

import org.springframework.stereotype.Repository;



@Repository

class KeysetOrderRepository {

    private final JdbcTemplate jdbc;



    KeysetOrderRepository(JdbcTemplate jdbc) {

        this.jdbc = jdbc;

    }



    List<Long> nextPage(long userId, Instant beforeCreatedAt, long beforeId, int limit) {

        return jdbc.queryForList(

            """

            select id

            from orders

            where user_id = ?

              and (created_at, id) < (?, ?)

            order by created_at desc, id desc

            limit ?

            """,

            Long.class,

            userId,

            beforeCreatedAt,

            beforeId,

            limit

        );

    }

}

```

И индекс:

```sql

CREATE INDEX idx_orders_user_created_id

ON orders (user_id, created_at DESC, id DESC);

```

#### 3. JPA генерирует не тот SQL

Плохо:

```java

package demo;



import java.util.List;

import org.springframework.data.jpa.repository.JpaRepository;



interface OrderJpaRepository extends JpaRepository<OrderEntity, Long> {

    List<OrderEntity> findByStatusNot(String status);

}



class OrderEntity {

    Long id;

    String status;

}

```

`status <> ?` часто имеет низкую селективность. Индекс по `status` может не помочь, потому что запрос возвращает большую часть таблицы. Лучше проектировать запрос вокруг позитивного subset, например `status IN (...)`, или partial index под hot subset.

---

## Senior answer (30-60 секунд на собесе)

PostgreSQL index — это отдельный access path к heap rows, обычно key плюс TID, который позволяет planner-у заменить полный scan на более дешёвый путь: index scan, bitmap scan или index-only scan. Он нужен в production для снижения latency hot queries, поддержки uniqueness, эффективной сортировки, join-ов, pagination и некоторых JSON/full-text/range кейсов.

Внутри planner оценивает selectivity по statistics и выбирает между seq scan, index scan, bitmap heap scan и index-only scan. Индекс не бесплатный: каждый write обновляет индексы, растёт WAL, bloat и нагрузка на vacuum; index-only scan зависит от visibility map и MVCC.

Ломается на неверном порядке колонок, низкой селективности, устаревшей статистике, функциях над колонками, broad indexes без query shape, overindexing, generic prepared plans и offset pagination. Trade-off: быстрее reads и constraints, но дороже writes и operations. Не стоит добавлять индекс «на всякий случай», без `EXPLAIN (ANALYZE, BUFFERS)`, реальной частоты запроса и понимания write cost.

---

## Production case

Симптом: после роста таблицы `orders` с 30 млн до 180 млн строк p95 latency endpoint-а `GET /users/{id}/orders` выросла с 80 ms до 2.5 s. CPU PostgreSQL был высокий, `pg_stat_statements` показывал один и тот же запрос в top по total time.

Запрос:

```sql

SELECT id, created_at, status, total_amount

FROM orders

WHERE user_id = $1

ORDER BY created_at DESC

LIMIT 50 OFFSET $2;

```

Существующие индексы:

```sql

CREATE INDEX idx_orders_user_id ON orders (user_id);

CREATE INDEX idx_orders_created_at ON orders (created_at DESC);

```

Гипотезы:

- connection pool saturation;

- slow disk / buffer cache miss;

- autovacuum lag;

- плохой query plan;

- offset pagination деградирует;

- planner не может использовать один индекс и для filter, и для order.

Проверяли:

```sql

EXPLAIN (ANALYZE, BUFFERS)

SELECT id, created_at, status, total_amount

FROM orders

WHERE user_id = 4242

ORDER BY created_at DESC

LIMIT 50 OFFSET 50000;

```

Что увидели:

- planner выбирал index scan по `created_at` или bitmap по `user_id` + sort в зависимости от параметров;

- при большом offset executor проходил десятки тысяч строк пользователя и выбрасывал их;

- `BUFFERS` показывал много heap reads;

- отдельные индексы не покрывали query shape целиком;

- `idx_orders_created_at` почти не помогал этому endpoint-у.

Root cause: индексная стратегия была построена по отдельным колонкам, а не по реальному access pattern. Плюс offset pagination становился линейно дороже с глубиной страницы.

Фикс в два шага.

Шаг 1: composite covering index под hot query:

```sql

CREATE INDEX CONCURRENTLY idx_orders_user_created_id_include

ON orders (user_id, created_at DESC, id DESC)

INCLUDE (status, total_amount);

```

Шаг 2: заменить offset pagination на keyset pagination:

```sql

SELECT id, created_at, status, total_amount

FROM orders

WHERE user_id = $1

  AND (created_at, id) < ($2, $3)

ORDER BY created_at DESC, id DESC

LIMIT 50;

```

Результат:

- p95 вернулся ниже 100 ms для глубоких страниц;

- plan стал стабильным: `Index Only Scan` или `Index Scan` по composite index;

- heap fetches снизились после vacuum;

- write latency немного выросла из-за нового индекса, но в пределах SLO;

- два старых индекса не удаляли сразу, сначала наблюдали `pg_stat_user_indexes` 2 недели.

Как предотвратили повтор:

- добавили performance test на keyset pagination с Testcontainers и synthetic data;

- в PR template добавили пункт: «новый query shape → EXPLAIN на realistic cardinality»;

- включили `pg_stat_statements` dashboard по top queries;

- договорились не добавлять single-column indexes без привязки к конкретному запросу;

- добавили миграционный runbook для `CREATE INDEX CONCURRENTLY` через [[07_Databases/Flyway Liquibase|Flyway Liquibase]].

---

## Что упускают на Middle, но обязаны знать на Senior

1. **Индекс выбирает не разработчик, а planner.**

   Middle говорит: «добавим индекс». Senior спрашивает: какая selectivity, какие stats, какой plan до/после, сколько heap fetches, какой write overhead.

2. **Composite index проектируется под query shape, а не под список колонок.**

   Индекс `(a, b)` и два индекса `(a)`, `(b)` — разные вещи. Порядок колонок должен отражать equality/range/order/pagination.

3. **Index Only Scan зависит от MVCC visibility.**

   Даже если все колонки есть в индексе, PostgreSQL может читать heap из-за visibility checks. Без vacuum и all-visible pages покрывающий индекс не даст ожидаемого эффекта.

4. **Partial indexes требуют логического совпадения predicate.**

   Недостаточно создать `WHERE deleted_at IS NULL`. Запрос должен иметь условие, из которого planner может вывести, что partial index применим.

5. **Индексы ухудшают write path.**

   Каждый индекс — это insert/update/delete work, WAL, bloat, autovacuum, replication lag и disk space. Senior всегда обсуждает read/write trade-off.

6. **BRIN/GIN/GiST — не «экзотика», а правильные инструменты под правильные данные.**

   Для time-series append-only BRIN может быть лучше B-tree. Для JSONB containment GIN естественнее. Для range overlap GiST часто правильнее.

7. **Generic prepared plans и ORM могут менять реальность.**

   То, что быстро в psql с literal value, может быть медленно в приложении с prepared statement и generic plan. Нужно смотреть production-like SQL и параметры.

---

## Типичные ошибки и антипаттерны

### 1. Индекс на каждую колонку отдельно

Плохо:

```sql

CREATE INDEX idx_orders_user_id ON orders (user_id);

CREATE INDEX idx_orders_status ON orders (status);

CREATE INDEX idx_orders_created_at ON orders (created_at);

```

При этом hot query:

```sql

SELECT *

FROM orders

WHERE user_id = ?

  AND status = 'PAID'

ORDER BY created_at DESC

LIMIT 50;

```

Почему плохо: отдельные индексы не дают ordered access по `(user_id, status, created_at)`. Planner может выбрать bitmap scan + sort или один индекс с heap filtering.

Лучше:

```sql

CREATE INDEX idx_orders_user_status_created

ON orders (user_id, status, created_at DESC);

```

---

### 2. Низкоселективный индекс

Плохо:

```sql

CREATE INDEX idx_orders_status ON orders (status);

```

Если `status = 'PAID'` у 80% строк, такой индекс часто бесполезен для запроса:

```sql

SELECT * FROM orders WHERE status = 'PAID';

```

Planner может честно выбрать seq scan, потому что читать почти всю таблицу через индекс и heap fetches дороже.

Лучше искать более точный query shape:

```sql

CREATE INDEX idx_orders_status_created

ON orders (status, created_at DESC)

WHERE status IN ('NEW', 'PROCESSING');

```

---

### 3. Функция над колонкой без expression index

Плохо:

```sql

CREATE INDEX idx_users_email ON users (email);

SELECT * FROM users WHERE lower(email) = 'a@company.com';

```

Лучше:

```sql

CREATE INDEX idx_users_lower_email ON users (lower(email));

SELECT * FROM users WHERE lower(email) = 'a@company.com';

```

Или нормализовать email на write path.

---

### 4. LIKE с ведущим wildcard

Плохо:

```sql

CREATE INDEX idx_products_name ON products (name);

SELECT * FROM products WHERE name ILIKE '%phone%';

```

Обычный B-tree не помогает для leading wildcard. Лучше `pg_trgm` + GIN/GiST:

```sql

CREATE EXTENSION IF NOT EXISTS pg_trgm;

CREATE INDEX idx_products_name_trgm ON products USING gin (name gin_trgm_ops);

SELECT * FROM products WHERE name ILIKE '%phone%';

```

---

### 5. OFFSET как «нормальная пагинация»

Плохо:

```sql

SELECT *

FROM audit_events

WHERE tenant_id = ?

ORDER BY created_at DESC

LIMIT 100 OFFSET 500000;

```

Даже с индексом PostgreSQL должен пройти и отбросить много строк.

Лучше keyset:

```sql

SELECT *

FROM audit_events

WHERE tenant_id = ?

  AND (created_at, id) < (?, ?)

ORDER BY created_at DESC, id DESC

LIMIT 100;

```

---

### 6. `CREATE INDEX` в production без concurrent

Плохо:

```sql

CREATE INDEX idx_big_table_created_at ON big_table (created_at);

```

На большой hot table это может заблокировать writes и устроить incident.

Лучше:

```sql

CREATE INDEX CONCURRENTLY idx_big_table_created_at ON big_table (created_at);

```

И проверить, что migration tool не оборачивает эту команду в transaction block.

---

### 7. Удаление «неиспользуемого» индекса по одному snapshot-у

Плохо:

```sql

SELECT * FROM pg_stat_user_indexes WHERE idx_scan = 0;

```

И сразу `DROP INDEX`.

Почему плохо: stats могли недавно reset-нуться, индекс может использоваться rare batch job, standby workload, constraint-backed logic или emergency query.

Лучше:

1. Проверить `pg_stat_database.stats_reset`.

2. Посмотреть 2-4 недели наблюдений.

3. Проверить constraints.

4. Проверить query logs/pg_stat_statements.

5. Сначала `DROP INDEX CONCURRENTLY` в controlled window.

---

## Практика руками

1. **B-tree и порядок колонок.**

   Создай таблицу `orders(id, user_id, status, created_at, total_amount)` на 1-5 млн строк. Сравни планы для индексов `(user_id, created_at)` и `(created_at, user_id)` на запросе `WHERE user_id = ? ORDER BY created_at DESC LIMIT 50`. Проверяемый результат: разный plan и разное число buffers.

2. **Index Only Scan и visibility map.**

   Создай covering index с `INCLUDE`, выполни `EXPLAIN (ANALYZE, BUFFERS)`, потом `VACUUM ANALYZE`, повтори. Проверяемый результат: меняется `Heap Fetches`.

3. **Partial index для soft delete.**

   Создай `users(email, deleted_at)`, где 90% строк deleted. Сравни обычный index по `email` и partial unique index `WHERE deleted_at IS NULL`. Проверяемый результат: меньший размер индекса и более точный plan для active users.

4. **GIN для JSONB.**

   Создай таблицу `events(payload jsonb)`, загрузи данные, сравни `WHERE payload @> ...` без индекса, с `jsonb_ops`, с `jsonb_path_ops`. Проверяемый результат: разные размеры индекса и планы.

5. **BRIN на append-only событиях.**

   Создай `audit_events(created_at, tenant_id, payload)` с физическим порядком по времени. Сравни B-tree и BRIN для диапазона по `created_at`. Проверяемый результат: BRIN сильно меньше, но может читать больше heap pages.

6. **Offset vs keyset pagination.**

   На большой таблице сравни `LIMIT/OFFSET 100000` и keyset по `(created_at, id)`. Проверяемый результат: keyset latency почти стабильна, offset растёт с глубиной.

7. **Индекс и write overhead.**

   Замерь время bulk insert в таблицу без индексов, с 1 индексом, с 5 индексами. Проверяемый результат: write latency и WAL растут.

---

## Interview questions

1. Что такое индекс в PostgreSQL и почему он не всегда используется planner-ом?

2. Чем `Index Scan`, `Bitmap Heap Scan` и `Index Only Scan` отличаются по механике?

3. Почему индекс `(a, b)` не равен двум индексам `(a)` и `(b)`?

4. Как выбрать порядок колонок в composite B-tree index?

5. Почему `WHERE lower(email) = ?` может не использовать индекс по `email`?

6. Что такое partial index и когда он лучше полного индекса?

7. Чем `INCLUDE` columns отличаются от key columns?

8. Почему `Index Only Scan` может всё равно читать heap?

9. Когда BRIN лучше B-tree?

10. Когда GIN нужен для JSONB и full-text search?

11. Почему `CREATE INDEX CONCURRENTLY` важен в production?

12. Как понять, что индекс лишний и его можно удалить?

---

## 50 follow-up questions

1. Почему sequential scan на большой таблице иногда быстрее index scan?

2. Что такое selectivity и cardinality применительно к индексу?

3. Как stale statistics влияют на выбор индекса?

4. Что такое correlation в статистике PostgreSQL и почему она важна?

5. Почему boolean column редко стоит индексировать отдельно?

6. Когда индекс по enum/status всё-таки полезен?

7. Что означает `idx_tup_read` сильно больше `idx_tup_fetch`?

8. Почему `idx_scan = 0` не всегда означает, что индекс не нужен?

9. Что будет с индексами при `UPDATE` indexed column?

10. Что такое HOT update и как индексы могут его отключить?

11. Почему long-running transaction ухудшает эффективность index-only scan?

12. Как `VACUUM` связан с index-only scan?

13. Что показывает `Heap Fetches` в `EXPLAIN ANALYZE`?

14. Чем `Index Cond` отличается от `Filter` в плане?

15. Почему плохо, когда условие попадает в `Filter`, а не в `Index Cond`?

16. Что такое `Recheck Cond` в bitmap scan?

17. Когда bitmap scan лучше обычного index scan?

18. Когда composite index лучше BitmapAnd двух индексов?

19. Почему leading wildcard ломает B-tree для `LIKE '%abc%'`?

20. Что даёт extension `pg_trgm`?

21. Чем `jsonb_ops` отличается от `jsonb_path_ops`?

22. Что такое GIN pending list?

23. Почему GIN может давать write latency spikes?

24. Когда GiST нужен вместо GIN?

25. Где используется range type index в backend-системах?

26. Когда SP-GiST может быть полезен?

27. Почему BRIN зависит от физического порядка строк?

28. Как `pages_per_range` влияет на BRIN?

29. Почему UUID primary key может быть хуже sequence для locality?

30. Как random inserts влияют на B-tree page splits?

31. Что такое bloat индекса?

32. Когда нужен `REINDEX CONCURRENTLY`?

33. Почему `CREATE INDEX CONCURRENTLY` нельзя запускать внутри transaction block?

34. Что произойдёт, если concurrent index build упадёт посередине?

35. Как найти invalid index?

36. Как мигрировать большой индекс через Flyway?

37. Почему generic prepared plan может не использовать partial index?

38. Как ORM может испортить query shape?

39. Почему `IN (:ids)` на тысячи значений может дать плохой plan?

40. Как keyset pagination связана с composite index?

41. Почему `ORDER BY created_at DESC LIMIT 20` может использовать индекс даже без `WHERE`?

42. Как индекс помогает join-у?

43. Что индексировать для foreign key?

44. Почему PostgreSQL автоматически не создаёт индекс на foreign key?

45. Как unique index связан с constraint checking?

46. Как partial unique index решает soft delete uniqueness?

47. Почему индекс по `created_at` может быть плохим для multi-tenant query?

48. Как partitioning меняет стратегию индексов?

49. Что такое local indexes в partitioned table PostgreSQL?

50. Какие метрики вынести в dashboard для index health?

---

## Шпаргалка на 30 секунд

- PostgreSQL index = access path к heap rows, не гарантия ускорения.

- Planner выбирает plan по statistics/cost/selectivity; `EXPLAIN (ANALYZE, BUFFERS)` обязателен.

- B-tree — default для equality/range/order; GIN — JSONB/arrays/FTS; GiST — ranges/geo; BRIN — огромные append-only correlated tables.

- Composite index проектируй под query shape: equality → range → order → include.

- Index-only scan зависит от visibility map; без vacuum будут heap fetches.

- Каждый индекс ухудшает writes: WAL, bloat, autovacuum, replication lag.

- В production используй `CREATE INDEX CONCURRENTLY` и проверяй migration tool transactions.

---

## Что почитать дальше

### Официальная документация

1. [PostgreSQL Documentation — Indexes](https://www.postgresql.org/docs/current/indexes.html) — базовая глава по индексам: types, multicolumn, ordering, unique, expression, partial, index-only scans.

2. [PostgreSQL Documentation — Index Types](https://www.postgresql.org/docs/current/indexes-types.html) — официальный список access methods: B-tree, Hash, GiST, SP-GiST, GIN, BRIN, bloom.

3. [PostgreSQL Documentation — CREATE INDEX](https://www.postgresql.org/docs/current/sql-createindex.html) — синтаксис, `CONCURRENTLY`, `INCLUDE`, partial/expression indexes и ограничения.

4. [PostgreSQL Documentation — EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html) — как читать plans, `ANALYZE`, `BUFFERS`, `WAL`, `TIMING`.

5. [PostgreSQL Documentation — Index-Only Scans and Covering Indexes](https://www.postgresql.org/docs/current/indexes-index-only-scans.html) — почему covering index зависит от visibility map.

6. [PostgreSQL Documentation — Partial Indexes](https://www.postgresql.org/docs/current/indexes-partial.html) — must-read по partial indexes и predicate implication.

7. [PostgreSQL Documentation — Multicolumn Indexes](https://www.postgresql.org/docs/current/indexes-multicolumn.html) — порядок колонок, ограничения и поддерживаемые access methods.

### Русские материалы

1. [PostgresPro / Хабр — «Индексы в PostgreSQL» серия статей](https://habr.com/ru/companies/postgrespro/articles/326096/) — глубокая русскоязычная серия по устройству индексов, хорошо закрывает internals.

2. [PostgresPro / Хабр — «Индексы в PostgreSQL — B-tree»](https://habr.com/ru/companies/postgrespro/articles/443284/) — отдельно про B-tree, страницы, TID и механику поиска.

3. [PostgresPro / Хабр — «Индексы в PostgreSQL — BRIN»](https://habr.com/ru/companies/postgrespro/articles/346460/) — полезно для понимания BRIN на больших correlated tables.

4. [Владимир Ситников — B-tree индексы в базах данных на примере PostgreSQL](https://www.youtube.com/watch?v=mnEU2_cwE_s) — сильный доклад для backend-разработчиков, хорошо объясняет B-tree без академической сухости.

5. [OTUS / YouTube — Индексы в PostgreSQL, Highload Architect](https://www.youtube.com/watch?v=oqib1UMa35U) — обзор типов индексов и планов запросов, полезно как повторение.

6. [EngineerSpock — Индексы в PostgreSQL, EXPLAIN, ANALYZE](https://www.youtube.com/watch?v=4HZl-PkFTbA) — вводный уровень, удобно для быстрого восстановления базы.

### Англоязычные материалы

1. [Use The Index, Luke!](https://use-the-index-luke.com/) — практическая логика проектирования индексов и SQL access patterns, полезно независимо от СУБД.

2. [Citus Data — A Tour of Postgres Index Types](https://www.citusdata.com/blog/2017/10/17/tour-of-postgres-index-types/) — понятный tour по B-tree, GIN, GiST, SP-GiST, BRIN.

3. [Cybertec PostgreSQL blog — indexing/query planner articles](https://www.cybertec-postgresql.com/en/blog/) — много production-разборов по planner, indexes, bloat, vacuum.

4. [Crunchy Data Blog — PostgreSQL performance and indexing](https://www.crunchydata.com/blog) — практические статьи по PostgreSQL operations и performance.

5. [Postgres Wiki — Index Maintenance](https://wiki.postgresql.org/wiki/Index_Maintenance) — operational checklists для поиска bloat, duplicate/unused indexes.

---

## Недостающие смежные темы

- [[07_Databases/EXPLAIN ANALYZE|EXPLAIN ANALYZE]] — без чтения планов индексы превращаются в гадание.

- [[07_Databases/MVCC|MVCC]] — нужен для понимания heap fetches, visibility map, vacuum и index-only scan.

- [[07_Databases/Locks and Deadlocks in DB|Locks and Deadlocks in DB]] — `CREATE INDEX`, `REINDEX`, constraints и foreign keys влияют на блокировки.

- [[07_Databases/Partitioning|Partitioning]] — partitioned tables меняют стратегию локальных индексов, pruning и retention.

- JPA Hibernate — ORM query shape часто решает, будет ли индекс использован.

- [[07_Databases/Flyway Liquibase|Flyway Liquibase]] — production-safe создание индексов требует миграционной дисциплины.

- PostgreSQL Statistics — отдельная заметка нужна про `ANALYZE`, extended statistics, histograms, MCV и correlation.

- PostgreSQL Vacuum and Bloat — отдельная заметка нужна про bloat, autovacuum, dead tuples и влияние на индексы.
