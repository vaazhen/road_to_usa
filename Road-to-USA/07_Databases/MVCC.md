---
type: skill
area: Databases
level: senior
status: weak
current_score: 2
target_score: 4
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - databases
related:
---

# MVCC

## TL;DR

MVCC — это способ конкурентного доступа, где база хранит несколько версий строк, а транзакция читает не «самые свежие байты», а согласованный снимок данных (`snapshot`). Поэтому обычное чтение не блокирует запись, а запись не блокирует обычное чтение.

На Senior-уровне важно понимать цену этой магии: старые версии надо когда-то чистить, долгие транзакции удерживают мусор, индексы могут раздуваться, а разные уровни изоляции дают разные снимки и разные аномалии.

Версия в этой заметке: основной фокус — PostgreSQL 16-18, Java/Spring backend. Сравнения с MySQL InnoDB и Oracle даны только там, где они помогают не спутать разные реализации MVCC.

---

## Mental model

Представь общий Google Doc, но не как один файл, а как стопку распечаток.

Когда пользователь начинает читать документ, ему выдают распечатку на конкретный момент времени. Пока он читает, редакторы могут вносить новые правки, но его распечатка не меняется. Он видит согласованную версию документа, даже если оригинал уже переписан.

Когда кто-то редактирует абзац, старый абзац не стирается сразу. Система кладёт рядом новую версию и помечает: «эта версия видна транзакциям после такого-то commit». Старые распечатки ещё могут ссылаться на старый абзац, поэтому выкинуть его нельзя.

Где метафора ломается так же, как реальная MVCC:

> [!warning] Где обычно ошибаются

> - Если кто-то держит старую распечатку часами, архивариус не может выбросить старые версии абзацев — это long-running transaction, которая мешает `VACUUM`.

> - Если редакторы одновременно меняют один и тот же абзац, это уже не «чтение без блокировок» — записи конфликтуют и ждут друг друга.

> - Если читатель каждый раз просит новую распечатку, он может видеть разные версии документа в одной транзакции — это похоже на PostgreSQL `READ COMMITTED`.

> - Если читатель получил одну распечатку на всю транзакцию, он не увидит новые commit-ы до конца транзакции — это похоже на PostgreSQL `REPEATABLE READ`.

> - Если архивариус не успевает убирать старые распечатки, склад раздувается — это table/index bloat.

---

## Как это работает внутри

### Базовая идея

MVCC расшифровывается как multi-version concurrency control. Вместо того чтобы заставлять читателей и писателей постоянно ждать друг друга, база хранит версии данных и решает видимость каждой версии относительно snapshot текущей транзакции.

| Что              | Наивная lock-based модель             | MVCC-модель                               |
| ---------------- | ------------------------------------- | ----------------------------------------- |
| Обычный `SELECT` | Может ждать writer lock               | Читает видимую версию строки              |
| `UPDATE`         | Меняет строку на месте                | Создаёт новую версию строки               |
| `DELETE`         | Удаляет строку сразу                  | Помечает версию как удалённую             |
| Старые данные    | Обычно исчезают сразу после изменения | Живут, пока могут быть видимы snapshot-ам |
| Цена             | Больше блокировок на чтении           | Больше версий, cleanup, bloat             |

> [!note] Короткая формула

> MVCC = snapshot + row versions + visibility rules + garbage collection старых версий.

---

### PostgreSQL: версии строк через tuples

В PostgreSQL строка физически не обновляется «на месте» в логическом смысле. При `UPDATE` создаётся новая tuple-version, а старая помечается как более неактуальная. У каждой tuple есть системные поля, которые участвуют в visibility check.

| Поле           | Упрощённый смысл                                | Что помнить                                                                              |
| -------------- | ----------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `xmin`         | transaction id, которая создала версию строки   | Версия не видна транзакциям, для которых этот creator ещё не committed                   |
| `xmax`         | transaction id, которая удалила/заменила версию | Если deleting/updating transaction committed и видима snapshot-у, старая версия не видна |
| `ctid`         | физический адрес tuple                          | После `UPDATE` меняется, поэтому нельзя использовать как stable id                       |
| hint bits      | кэш статуса transaction visibility              | Ускоряют повторные visibility checks                                                     |
| visibility map | флаги all-visible/all-frozen по страницам       | Нужна для index-only scans и vacuum optimization                                         |

Упрощённо:

```sql

CREATE TABLE account (

    id bigint PRIMARY KEY,

    balance numeric NOT NULL

);



INSERT INTO account(id, balance) VALUES (1, 100);



SELECT xmin, xmax, ctid, id, balance FROM account;

```

После `UPDATE account SET balance = 90 WHERE id = 1;` в таблице появляется новая tuple-version. Старая версия физически ещё может лежать в heap, пока `VACUUM` не решит, что она никому больше не нужна.

```mermaid

flowchart LR

  T1[Tuple v1 balance=100 xmin=10 xmax=20] --> T2[Tuple v2 balance=90 xmin=20 xmax=0]

  S1[Old snapshot sees xact 20 as invisible] --> T1

  S2[New snapshot sees xact 20 committed] --> T2

```

---

### Snapshot: что транзакция считает видимым

Snapshot — это не копия всей базы. Это компактное описание границы видимости: какие transaction id уже committed, какие ещё active, какая верхняя граница будущих транзакций.

В PostgreSQL snapshot примерно отвечает на вопрос: «для этой транзакции какие изменения уже существовали, а какие ещё не существовали?»

| Уровень изоляции PostgreSQL | Когда берётся snapshot       | Что увидит повторный `SELECT`           |
| --------------------------- | ---------------------------- | --------------------------------------- |
| `READ COMMITTED`            | На каждый statement          | Может увидеть новый committed результат |
| `REPEATABLE READ`           | Один snapshot на transaction | Повторный read видит тот же снимок      |
| `SERIALIZABLE`              | Snapshot + SSI checks        | Может завершиться serialization failure |

> [!tip] Senior-формулировка

> В PostgreSQL `READ COMMITTED` — statement-level snapshot. `REPEATABLE READ` — transaction-level snapshot. `SERIALIZABLE` — snapshot isolation плюс Serializable Snapshot Isolation, который может abort-ить транзакции при опасных зависимостях.

---

### Visibility check

Когда executor находит tuple, база не просто возвращает её клиенту. Сначала она проверяет, видна ли эта версия текущему snapshot.

Упрощённое правило:

1. Если transaction из `xmin` ещё не committed для snapshot — tuple не видна.

2. Если transaction из `xmin` aborted — tuple не видна.

3. Если `xmax` пустой или deleting transaction ещё не видна — tuple потенциально видна.

4. Если `xmax` committed и видима snapshot-у — tuple считается удалённой/заменённой и не видна.

5. Дополнительно учитываются locks, multixact, hint bits, vacuum/freeze и isolation-level semantics.

```mermaid

flowchart TD

  A[Executor found tuple] --> B{creator xmin committed for snapshot?}

  B -- no --> X[not visible]

  B -- yes --> C{xmax empty?}

  C -- yes --> V[visible]

  C -- no --> D{deleter/updater xmax visible?}

  D -- yes --> X

  D -- no --> V

```

---

### Почему read не блокирует write, но write всё равно блокирует write

MVCC не отменяет блокировки. Она резко снижает конфликты между обычным чтением и записью.

| Операция 1          | Операция 2                 | Типичный результат в PostgreSQL      |
| ------------------- | -------------------------- | ------------------------------------ |
| `SELECT`            | `UPDATE` другой транзакции | Не блокируют друг друга              |
| `SELECT`            | `DELETE` другой транзакции | Не блокируют друг друга              |
| `UPDATE row A`      | `UPDATE row A`             | Конфликт row lock, один ждёт         |
| `DELETE row A`      | `UPDATE row A`             | Конфликт row lock                    |
| `SELECT FOR UPDATE` | `UPDATE row A`             | Locking read конфликтует с writer    |
| `ALTER TABLE`       | `SELECT/UPDATE`            | Может конфликтовать table-level lock |
| `INSERT unique key` | `INSERT same unique key`   | Конфликт unique constraint/index     |

> [!danger] Главное собеседовательное уточнение

> Фраза «MVCC значит без lock-ов» неверна. Правильно: обычные consistent reads не блокируют writers, но writers всё равно используют locks для защиты конфликтующих изменений.

---

### `UPDATE` создаёт мусор

При частых `UPDATE` и `DELETE` PostgreSQL накапливает dead tuples. Это нормально. Ненормально — когда cleanup не успевает или ему мешают долгие snapshot-ы.

```sql

SELECT

    relname,

    n_live_tup,

    n_dead_tup,

    vacuum_count,

    autovacuum_count,

    last_autovacuum

FROM pg_stat_user_tables

ORDER BY n_dead_tup DESC

LIMIT 20;

```

`VACUUM` нужен для четырёх вещей:

- освободить место от dead row versions для повторного использования;

- обновить planner statistics через `ANALYZE`;

- обновить visibility map, чтобы работали быстрые index-only scans;

- защититься от transaction id wraparound.

PostgreSQL docs прямо описывают, что старые версии после `UPDATE`/`DELETE` нельзя удалить сразу из-за MVCC, пока они могут быть видимы другим транзакциям, поэтому нужен `VACUUM`.

---

### Index bloat и Heap Fetches

Индекс в PostgreSQL обычно указывает на heap tuple. Даже если индекс нашёл кандидатную строку, executor может пойти в heap и проверить visibility.

Index-only scan возможен, когда:

1. все нужные колонки есть в индексе;

2. visibility map говорит, что heap page all-visible;

3. база может не ходить в heap для проверки видимости каждой tuple.

Если visibility map не обновлена или страница не all-visible, `Index Only Scan` превращается в «почти index scan» с heap fetches.

```sql

EXPLAIN (ANALYZE, BUFFERS)

SELECT id, status

FROM orders

WHERE customer_id = 42

ORDER BY created_at DESC

LIMIT 20;

```

На что смотреть:

| Признак                             | Что значит                         | Что проверить                         |
| ----------------------------------- | ---------------------------------- | ------------------------------------- |
| `Heap Fetches` высокий              | Index-only scan ходит в heap       | `VACUUM`, visibility map, write churn |
| `n_dead_tup` растёт                 | Много старых версий                | autovacuum thresholds, long tx        |
| `relpages` растёт быстрее данных    | table/index bloat                  | update pattern, fillfactor, vacuum    |
| `idx_scan` высокий + latency растёт | Индекс есть, но visibility дорогая | bloat, cache misses, HOT updates      |

---

### HOT updates

HOT update (`Heap-Only Tuple`) — оптимизация PostgreSQL: если `UPDATE` меняет только колонки, которые не участвуют в индексах, и на странице есть место, новая tuple-version может быть связана внутри heap без добавления новых index entries.

Это снижает index bloat.

| Ситуация                                    | HOT возможен?                   | Почему                                  |
| ------------------------------------------- | ------------------------------- | --------------------------------------- |
| Обновили `last_seen_at`, индекса на нём нет | Да, если есть место на странице | Индексы не надо менять                  |
| Обновили `email`, на нём unique index       | Нет                             | Индекс должен указывать на новую версию |
| Обновили JSONB, который индексирован GIN    | Нет/часто нет                   | Индексная структура меняется            |
| Страница плотно заполнена                   | Нет                             | Некуда положить новую tuple-version     |

Практический вывод: индексы на часто обновляемых колонках стоят дорого. Они ухудшают write path, HOT rate и vacuum pressure.

```sql

SELECT

    relname,

    n_tup_upd,

    n_tup_hot_upd,

    round(100.0 * n_tup_hot_upd / nullif(n_tup_upd, 0), 2) AS hot_pct

FROM pg_stat_user_tables

WHERE n_tup_upd > 0

ORDER BY hot_pct ASC

LIMIT 20;

```

---

### MySQL InnoDB: похожая идея, другая механика

InnoDB тоже MVCC-engine, но реализация отличается. InnoDB хранит hidden transaction id и roll pointer, а старые версии реконструируются через undo log. Consistent read строит read view.

| СУБД                          | Где старые версии                | Cleanup                | Senior-нюанс                                               |
| ----------------------------- | -------------------------------- | ---------------------- | ---------------------------------------------------------- |
| PostgreSQL                    | В heap как старые tuple versions | `VACUUM`/autovacuum    | Bloat виден физически в таблицах и индексах                |
| MySQL InnoDB                  | В undo log/version chain         | purge thread           | Долгие read views тормозят purge и раздувают undo          |
| Oracle                        | Undo segments                    | undo retention/cleanup | Snapshot too old возможен при нехватке undo                |
| SQL Server snapshot isolation | version store в tempdb           | cleanup version store  | Snapshot isolation надо явно учитывать и мониторить tempdb |

> [!warning] Не переносить механически

> После фразы «MVCC» интервьюер часто проверяет, понимаешь ли ты конкретную СУБД. PostgreSQL `REPEATABLE READ` и MySQL InnoDB `REPEATABLE READ` — не один и тот же набор практических эффектов из-за gap/next-key locks и реализации locking reads.

---

### MVCC и Spring/JPA

Spring не реализует MVCC. MVCC живёт в database engine. Но Spring влияет на то, как долго держится transaction и snapshot.

Типичный backend chain:

```mermaid

sequenceDiagram

  participant HTTP as HTTP request

  participant S as Spring service

  participant TX as TransactionInterceptor

  participant DB as PostgreSQL

  HTTP->>S: call endpoint

  S->>TX: enter @Transactional

  TX->>DB: begin transaction

  DB-->>TX: snapshot depends on isolation

  S->>DB: SELECT / UPDATE

  DB-->>S: visible tuple versions

  TX->>DB: commit or rollback

```

| Java/Spring решение                           | Как влияет на MVCC                                                                  |
| --------------------------------------------- | ----------------------------------------------------------------------------------- |
| Большой `@Transactional` вокруг всего request | Дольше держится snapshot и locks                                                    |
| `@Transactional(readOnly = true)`             | Может оптимизировать session/flush mode, но snapshot всё равно держится до конца tx |
| Streaming result внутри transaction           | Может долго удерживать snapshot                                                     |
| Open Session in View                          | Может растянуть persistence context и ленивые запросы до view layer                 |
| Batch update без commit chunks                | Много dead tuples и долгие locks                                                    |
| `REQUIRES_NEW` в цикле                        | Много коротких tx, но риск pool pressure                                            |
| `SERIALIZABLE` без retry                      | Production-баг при первом serialization failure                                     |

---

## Senior answer (30-60 секунд на собесе)

MVCC — это механизм concurrency control, при котором база хранит несколько версий строк, а транзакция читает snapshot, то есть согласованное представление данных на определённый момент.

В production это нужно, чтобы обычные reads не блокировали writes и приложение могло выдерживать конкурентную OLTP-нагрузку без глобальных read/write locks. В PostgreSQL `UPDATE` создаёт новую tuple-version, старая остаётся до `VACUUM`, а видимость определяется `xmin`, `xmax` и snapshot текущей транзакции.

Ломается это на долгих транзакциях, idle-in-transaction, больших batch updates, неудачных индексах на часто обновляемых колонках, bloat, autovacuum lag и неправильных ожиданиях от isolation levels. Trade-off: высокая конкурентность чтения против стоимости хранения старых версий, vacuum/purge и visibility checks. Не надо воспринимать MVCC как замену locks: конфликтующие writes, `SELECT FOR UPDATE`, unique constraints и DDL всё равно блокируются.

---

## Production case

Симптом: PostgreSQL database начала быстро расти по диску, latency API выросла с p95 80 ms до 700 ms, `EXPLAIN ANALYZE` стал показывать больше buffer reads, а autovacuum постоянно работал на одной таблице `order_event`. CPU был нормальный, connection pool не был заполнен, но storage I/O вырос в несколько раз.

Таблица выглядела так:

```sql

CREATE TABLE order_event (

    id bigserial PRIMARY KEY,

    order_id bigint NOT NULL,

    status text NOT NULL,

    payload jsonb NOT NULL,

    updated_at timestamptz NOT NULL

);



CREATE INDEX idx_order_event_order_updated

ON order_event(order_id, updated_at DESC);

```

Первые гипотезы:

- неудачный query plan;

- не хватает индекса;

- вырос traffic;

- autovacuum слишком агрессивный и мешает;

- storage degraded;

- проблема в Hibernate batch size.

Проверка началась с dead tuples:

```sql

SELECT

    relname,

    n_live_tup,

    n_dead_tup,

    last_autovacuum,

    autovacuum_count

FROM pg_stat_user_tables

WHERE relname = 'order_event';

```

`n_dead_tup` рос постоянно. Потом проверили долгие транзакции:

```sql

SELECT

    pid,

    usename,

    application_name,

    state,

    now() - xact_start AS xact_age,

    now() - query_start AS query_age,

    wait_event_type,

    wait_event,

    left(query, 200) AS query

FROM pg_stat_activity

WHERE xact_start IS NOT NULL

ORDER BY xact_start;

```

Нашлась сессия analytics-service в состоянии `idle in transaction`, которая держала транзакцию больше 4 часов. У неё был старый snapshot. `VACUUM` не мог удалить dead tuples, потому что они теоретически могли быть видимы этой транзакции.

Дополнительно проверили:

```sql

SELECT

    pid,

    backend_xmin,

    age(backend_xmin) AS xmin_age,

    state,

    application_name,

    left(query, 120) AS query

FROM pg_stat_activity

WHERE backend_xmin IS NOT NULL

ORDER BY age(backend_xmin) DESC;

```

Root cause: новый отчёт в analytics-service открывал transaction, делал cursor-based чтение, потом долго агрегировал данные в Java, не закрывая transaction. Параллельно основной сервис часто обновлял `status` и `updated_at`, создавая много старых tuple versions. Так как `updated_at` входил в индекс, HOT updates почти не работали, и bloat рос не только в heap, но и в index.

Фикс в момент инцидента:

1. Завершили зависшую сессию через `pg_terminate_backend` после подтверждения owner-а.

2. Запустили `VACUUM (ANALYZE)` на проблемной таблице.

3. Перенесли тяжёлый отчёт на read replica.

4. Убрали долгий transaction scope из analytics code.

5. Добавили `idle_in_transaction_session_timeout`.

Пример опасного Java-кода:

```java

package demo;



import java.util.List;

import org.springframework.jdbc.core.JdbcTemplate;

import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

class BadReportService {

    private final JdbcTemplate jdbcTemplate;



    BadReportService(JdbcTemplate jdbcTemplate) {

        this.jdbcTemplate = jdbcTemplate;

    }



    @Transactional(readOnly = true)

    public Report buildReport() {

        List<EventRow> rows = jdbcTemplate.query(

            "select id, order_id, status from order_event where updated_at > now() - interval '30 days'",

            (rs, rowNum) -> new EventRow(rs.getLong("id"), rs.getLong("order_id"), rs.getString("status"))

        );



        return slowAggregation(rows);

    }



    private Report slowAggregation(List<EventRow> rows) {

        try {

            Thread.sleep(120_000);

        } catch (InterruptedException e) {

            Thread.currentThread().interrupt();

        }

        return new Report(rows.size());

    }

}



record EventRow(long id, long orderId, String status) {}

record Report(int count) {}

```

Почему плохо: транзакция держится не только во время SQL, но и во время Java-агрегации. Snapshot остаётся активным, `VACUUM` получает меньше свободы.

Исправленный подход: читать короткими порциями, не держать transaction во время тяжёлой CPU-агрегации, переносить analytics на replica или materialized/reporting layer.

```java

package demo;



import java.util.ArrayList;

import java.util.List;

import org.springframework.jdbc.core.JdbcTemplate;

import org.springframework.stereotype.Service;

import org.springframework.transaction.support.TransactionTemplate;



@Service

class ReportService {

    private final JdbcTemplate jdbcTemplate;

    private final TransactionTemplate txTemplate;



    ReportService(JdbcTemplate jdbcTemplate, TransactionTemplate txTemplate) {

        this.jdbcTemplate = jdbcTemplate;

        this.txTemplate = txTemplate;

    }



    public Report buildReport() {

        List<EventRow> rows = new ArrayList<>();

        long lastId = 0;



        while (true) {

            long cursor = lastId;

            List<EventRow> batch = txTemplate.execute(status -> jdbcTemplate.query(

                """

                select id, order_id, status

                from order_event

                where id > ?

                order by id

                limit 5000

                """,

                (rs, rowNum) -> new EventRow(rs.getLong("id"), rs.getLong("order_id"), rs.getString("status")),

                cursor

            ));



            if (batch == null || batch.isEmpty()) {

                break;

            }



            rows.addAll(batch);

            lastId = batch.get(batch.size() - 1).id();

        }



        return aggregateOutsideTransaction(rows);

    }



    private Report aggregateOutsideTransaction(List<EventRow> rows) {

        return new Report(rows.size());

    }

}



record EventRow(long id, long orderId, String status) {}

record Report(int count) {}

```

Как предотвратили повтор:

- добавили alert на long transaction age;

- добавили alert на `idle in transaction`;

- добавили dashboard по `n_dead_tup`, autovacuum duration, table/index size;

- для отчётов ввели read replica и ограничение transaction timeout;

- пересмотрели индексы на часто обновляемых колонках;

- добавили правило code review: не держать `@Transactional` вокруг CPU/network work;

- для больших таблиц настроили autovacuum per-table parameters;

- добавили runbook: как искать backend, удерживающий old snapshot.

---

## Что упускают на Middle, но обязаны знать на Senior

1. MVCC не удаляет старые версии сразу. Старые tuple versions — нормальная часть работы. Senior обязан сразу думать про `VACUUM`, bloat, long-running transactions и `backend_xmin`.

2. Snapshot — не копия данных. Это граница видимости transaction ids. Поэтому snapshot дешёвый по памяти, но дорогой косвенно: он удерживает старые версии от cleanup.

3. В PostgreSQL `READ COMMITTED` берёт snapshot на statement, а `REPEATABLE READ` — на transaction. Отсюда разное поведение повторных `SELECT` внутри одной транзакции.

4. Index-only scan зависит от visibility map. Даже идеальный covering index может делать heap fetches, если страницы не all-visible из-за активных изменений и vacuum lag.

5. MVCC снижает read/write conflicts, но не write/write conflicts. `UPDATE` одной строки, unique constraints, foreign keys, `SELECT FOR UPDATE`, DDL и explicit locks всё ещё могут ждать.

6. Частые updates индексированных колонок ухудшают HOT rate. Это связывает data model, index design и MVCC cleanup в одну production-проблему.

7. Реализации MVCC различаются. PostgreSQL хранит старые tuple versions в heap, InnoDB использует undo log, Oracle строит read consistency через undo. Нельзя отвечать абстрактно без привязки к СУБД.

---

## Типичные ошибки и антипаттерны

### 1. Огромная транзакция вокруг batch-job

Плохо:

```java

package demo;



import org.springframework.jdbc.core.JdbcTemplate;

import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

class BatchStatusUpdater {

    private final JdbcTemplate jdbcTemplate;



    BatchStatusUpdater(JdbcTemplate jdbcTemplate) {

        this.jdbcTemplate = jdbcTemplate;

    }



    @Transactional

    public void updateAll() {

        for (long id = 1; id <= 1_000_000; id++) {

            jdbcTemplate.update("update orders set status = 'EXPIRED' where id = ?", id);

        }

    }

}

```

Почему ломается: одна длинная transaction создаёт много row versions, долго держит locks, генерирует большой WAL, ухудшает replication lag и мешает vacuum cleanup.

Лучше: chunked transactions, идемпотентность, monitoring, backpressure.

```java

package demo;



import org.springframework.jdbc.core.JdbcTemplate;

import org.springframework.stereotype.Service;

import org.springframework.transaction.support.TransactionTemplate;



@Service

class ChunkedStatusUpdater {

    private final JdbcTemplate jdbcTemplate;

    private final TransactionTemplate txTemplate;



    ChunkedStatusUpdater(JdbcTemplate jdbcTemplate, TransactionTemplate txTemplate) {

        this.jdbcTemplate = jdbcTemplate;

        this.txTemplate = txTemplate;

    }



    public void updateAll() {

        long lastId = 0;

        while (true) {

            long cursor = lastId;

            Integer updated = txTemplate.execute(status -> jdbcTemplate.update(

                """

                update orders

                set status = 'EXPIRED'

                where id in (

                    select id from orders

                    where id > ? and status = 'ACTIVE'

                    order by id

                    limit 5000

                )

                """,

                cursor

            ));



            if (updated == null || updated == 0) {

                break;

            }



            lastId += 5000;

        }

    }

}

```

---

### 2. `idle in transaction` после чтения

Плохо:

```java

package demo;



import java.sql.Connection;

import java.sql.ResultSet;

import java.sql.Statement;

import javax.sql.DataSource;



class ManualJdbcBug {

    private final DataSource dataSource;



    ManualJdbcBug(DataSource dataSource) {

        this.dataSource = dataSource;

    }



    void run() throws Exception {

        Connection connection = dataSource.getConnection();

        connection.setAutoCommit(false);

        Statement statement = connection.createStatement();

        ResultSet rs = statement.executeQuery("select * from orders");

        rs.next();

        Thread.sleep(300_000);

    }

}

```

Почему ломается: connection не закрыт, transaction не завершена, snapshot висит, vacuum не может удалить старые версии.

Лучше: `try-with-resources`, timeouts, короткая transaction boundary.

```java

package demo;



import java.sql.Connection;

import java.sql.ResultSet;

import java.sql.Statement;

import javax.sql.DataSource;



class SafeJdbcRead {

    private final DataSource dataSource;



    SafeJdbcRead(DataSource dataSource) {

        this.dataSource = dataSource;

    }



    void run() throws Exception {

        try (Connection connection = dataSource.getConnection();

             Statement statement = connection.createStatement();

             ResultSet rs = statement.executeQuery("select id from orders limit 1000")) {

            while (rs.next()) {

                consume(rs.getLong("id"));

            }

        }

    }



    private void consume(long id) {

        System.out.println(id);

    }

}

```

---

### 3. Индекс на каждую колонку без учёта update pattern

Плохо:

```sql

CREATE INDEX idx_order_status ON orders(status);

CREATE INDEX idx_order_updated_at ON orders(updated_at);

CREATE INDEX idx_order_last_seen ON orders(last_seen_at);

CREATE INDEX idx_order_payload_gin ON orders USING gin(payload);

```

Если `last_seen_at`, `updated_at`, `status` и `payload` часто обновляются, каждый update может трогать много индексов, убивать HOT updates и ускорять bloat.

Лучше: индексировать по реальным access patterns, проверять `pg_stat_user_indexes`, `n_tup_hot_upd`, write amplification и latency updates.

```sql

SELECT

    s.relname,

    s.n_tup_upd,

    s.n_tup_hot_upd,

    round(100.0 * s.n_tup_hot_upd / nullif(s.n_tup_upd, 0), 2) AS hot_pct

FROM pg_stat_user_tables s

WHERE s.relname = 'orders';

```

---

### 4. Ожидание, что `REPEATABLE READ` решает все race conditions

Плохо:

```java

package demo;



import org.springframework.jdbc.core.JdbcTemplate;

import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Isolation;

import org.springframework.transaction.annotation.Transactional;



@Service

class QuotaService {

    private final JdbcTemplate jdbcTemplate;



    QuotaService(JdbcTemplate jdbcTemplate) {

        this.jdbcTemplate = jdbcTemplate;

    }



    @Transactional(isolation = Isolation.REPEATABLE_READ)

    public void reserve(long userId) {

        Integer used = jdbcTemplate.queryForObject(

            "select count(*) from reservation where user_id = ?",

            Integer.class,

            userId

        );

        if (used != null && used < 10) {

            jdbcTemplate.update("insert into reservation(user_id) values (?)", userId);

        }

    }

}

```

Почему ломается: snapshot isolation не равен автоматической бизнес-сериализации всех предикатов. Для quota/invariant нужны unique constraints, explicit locks, advisory locks или `SERIALIZABLE` с retry.

Лучше: выражать invariant в базе.

```sql

CREATE UNIQUE INDEX uq_reservation_slot

ON reservation(user_id, slot_no);

```

Или использовать `SERIALIZABLE` с retry policy там, где invariant predicate-based и не выражается простым constraint.

---

### 5. `VACUUM FULL` как первая реакция на bloat

Плохо:

```sql

VACUUM FULL orders;

```

Почему опасно: `VACUUM FULL` переписывает таблицу и требует сильную блокировку. В production это может остановить критичный write/read path.

Лучше сначала найти причину bloat:

```sql

SELECT

    pid,

    state,

    now() - xact_start AS xact_age,

    backend_xmin,

    left(query, 150) AS query

FROM pg_stat_activity

WHERE xact_start IS NOT NULL

ORDER BY xact_start;

```

Потом уже выбирать лечение: обычный `VACUUM`, tuning autovacuum, `REINDEX CONCURRENTLY`, `pg_repack`, partition rotation, schema/index redesign.

---

## Практика руками

1. Показать разные snapshot-ы в `READ COMMITTED`. Открой две psql-сессии. В первой начни transaction и сделай `SELECT`. Во второй обнови строку и commit. В первой повтори `SELECT`. Проверяемый результат: в `READ COMMITTED` второй `SELECT` увидит новое значение.

2. Показать стабильный snapshot в `REPEATABLE READ`. Повтори эксперимент, но в первой сессии выполни `BEGIN ISOLATION LEVEL REPEATABLE READ`. Проверяемый результат: повторный `SELECT` не увидит update из второй сессии до commit первой.

3. Увидеть row versions через `xmin`, `xmax`, `ctid`. Создай таблицу, вставь строку, обнови её несколько раз, смотри системные колонки. Проверяемый результат: `ctid` меняется после update, `xmin` отражает creating transaction.

4. Поймать long transaction, которая мешает vacuum. В одной сессии начни transaction и держи snapshot. Во второй сделай много `UPDATE/DELETE`, потом `VACUUM`. Проверяемый результат: dead tuples не очищаются полностью, пока первая transaction открыта.

5. Измерить HOT update ratio. Создай таблицу с индексом и без индекса на обновляемую колонку, выполни массовые updates, сравни `n_tup_hot_upd`. Проверяемый результат: индекс на обновляемой колонке снижает HOT percentage.

6. Проверить heap fetches у index-only scan. Создай covering index, выполни query, затем update часть таблицы и сравни `EXPLAIN (ANALYZE, BUFFERS)` до и после `VACUUM`. Проверяемый результат: visibility map влияет на `Heap Fetches`.

7. Написать integration test с Testcontainers. В тесте поднять PostgreSQL, открыть две JDBC connection, проверить поведение `READ COMMITTED` и `REPEATABLE READ`. Проверяемый результат: тест падает, если ожидания по snapshot неверны.

---

## Interview questions

1. Что такое MVCC и какую проблему оно решает?

2. Почему в PostgreSQL обычный `SELECT` не блокирует `UPDATE`?

3. Что происходит физически при `UPDATE` строки в PostgreSQL?

4. Что такое snapshot и чем он отличается от копии данных?

5. Чем `READ COMMITTED` отличается от `REPEATABLE READ` в PostgreSQL?

6. Почему долгие транзакции вызывают table bloat?

7. Что делает `VACUUM` и почему он не всегда может удалить dead tuples?

8. Почему MVCC не отменяет locks?

9. Как MVCC влияет на index-only scans?

10. Чем MVCC в PostgreSQL отличается от InnoDB?

---

## 50 follow-up questions

1. Почему PostgreSQL не поддерживает dirty reads даже при `READ UNCOMMITTED`?

2. Что именно означает `xmin` у tuple?

3. Что именно означает `xmax` у tuple?

4. Почему `ctid` нельзя использовать как бизнес-идентификатор?

5. Что такое transaction id wraparound?

6. Зачем нужен freeze?

7. Чем обычный `VACUUM` отличается от `VACUUM FULL`?

8. Почему `VACUUM FULL` опасен на production-таблицах?

9. Почему autovacuum может не успевать?

10. Какие параметры autovacuum стоит смотреть для hot tables?

11. Что такое `backend_xmin`?

12. Почему `idle in transaction` опаснее обычной idle connection?

13. Как найти сессию, удерживающую старый snapshot?

14. Как replication slot может мешать vacuum?

15. Что такое visibility map?

16. Как visibility map связан с index-only scan?

17. Почему `Index Only Scan` может делать `Heap Fetches`?

18. Что такое HOT update?

19. Почему индекс на часто обновляемой колонке может быть вреден?

20. Как `fillfactor` влияет на HOT updates?

21. Почему `UPDATE` может раздувать индексы?

22. Чем table bloat отличается от index bloat?

23. Какие метрики покажут, что bloat стал проблемой?

24. Почему `DELETE` миллиона строк может быть хуже partition drop?

25. Когда `TRUNCATE` лучше `DELETE`?

26. Почему `TRUNCATE` имеет другие MVCC-семантики?

27. Как `READ COMMITTED` может привести к non-repeatable read?

28. Как PostgreSQL `REPEATABLE READ` предотвращает phantom reads в обычном понимании?

29. Почему snapshot isolation всё равно допускает write skew?

30. Как `SERIALIZABLE` в PostgreSQL борется с write skew?

31. Что такое SSI?

32. Почему при `SERIALIZABLE` нужно retry на serialization failure?

33. Какие SQLSTATE относятся к serialization/deadlock retry?

34. Почему `SELECT FOR UPDATE` нужен, если есть MVCC?

35. Чем consistent read отличается от locking read?

36. Как foreign key checks могут создавать locks?

37. Почему unique index может блокировать concurrent inserts?

38. Как MVCC влияет на pagination under concurrent writes?

39. Почему offset pagination хуже keyset pagination в high-write таблицах?

40. Как длинный streaming read из Java влияет на vacuum?

41. Почему `@Transactional(readOnly = true)` не означает «без snapshot»?

42. Как Open Session in View может ухудшить transaction hygiene?

43. Почему большие Hibernate batch updates надо chunk-овать?

44. Что происходит с persistence context при длинной транзакции?

45. Почему read replica не всегда спасает от MVCC-проблем?

46. Как standby feedback может привести к bloat на primary?

47. Чем InnoDB undo log отличается от PostgreSQL heap tuple versions?

48. Почему Oracle может получить `snapshot too old`?

49. Какие dashboard panels нужны для MVCC-health?

50. Как бы ты объяснил MVCC junior-разработчику за 2 минуты без потери сути?

---

## Шпаргалка на 30 секунд

- MVCC = несколько версий строк + snapshot + visibility rules + cleanup.

- В PostgreSQL `UPDATE` создаёт новую tuple-version; старая живёт до `VACUUM`.

- `READ COMMITTED` = snapshot на statement; `REPEATABLE READ` = snapshot на transaction.

- Read не блокирует write, но write/write conflicts, `SELECT FOR UPDATE`, unique constraints и DDL всё равно блокируются.

- Long transaction и `idle in transaction` удерживают старые версии и вызывают bloat.

- Index-only scan зависит от visibility map; частые updates могут дать heap fetches.

- Индексы на часто обновляемых колонках снижают HOT updates и увеличивают write amplification.

- Для `SERIALIZABLE` нужен retry на serialization failures.

---

## Что почитать дальше

1. [PostgreSQL Docs — Chapter 13. Concurrency Control](https://www.postgresql.org/docs/current/mvcc.html) — официальный базовый источник по MVCC, isolation, locks и serialization failures.

2. [PostgreSQL Docs — Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html) — точное поведение `READ COMMITTED`, `REPEATABLE READ`, `SERIALIZABLE` в PostgreSQL.

3. [PostgreSQL Docs — Routine Vacuuming](https://www.postgresql.org/docs/current/routine-vacuuming.html) — почему old row versions требуют vacuum, как autovacuum связан со статистикой, visibility map и wraparound.

4. [PostgreSQL Docs — Visibility Map](https://www.postgresql.org/docs/current/storage-vm.html) — коротко и официально про all-visible/all-frozen флаги, важные для index-only scans.

5. [MySQL Docs — InnoDB Multi-Versioning](https://dev.mysql.com/doc/refman/8.4/en/innodb-multi-versioning.html) — чтобы не путать PostgreSQL heap tuples с InnoDB undo log/read view.

6. [Oracle Docs — Data Concurrency and Consistency](https://docs.oracle.com/database/121/CNCPT/consist.htm) — полезно для сравнения read consistency через undo data.

7. [Хабр / PostgresPro — MVCC-1. Изоляция](https://habr.com/ru/companies/postgrespro/articles/442804/) — сильная русскоязычная серия Егора Рогова, хорошо объясняет изоляцию через PostgreSQL internals.

8. [Хабр / PostgresPro — MVCC-4. Снимки данных](https://habr.com/ru/companies/postgrespro/articles/446652/) — конкретно про snapshots и видимость данных.

9. [Хабр / OTUS — Как не утонуть в мусоре PostgreSQL: VACUUM](https://habr.com/ru/companies/otus/articles/865850/) — практичный русский материал про vacuum/bloat, полезен после базовой механики.

10. [Paper — Serializable Snapshot Isolation in PostgreSQL](https://arxiv.org/abs/1208.4179) — если хочешь понимать, почему PostgreSQL Serializable не просто «больше lock-ов», а SSI с abort/retry моделью.

11. YouTube search: `Егор Рогов MVCC PostgreSQL` — искать доклады/лекции Postgres Professional; это один из самых сильных русскоязычных источников по PostgreSQL internals.

12. YouTube search: `PostgreSQL MVCC vacuum bloat explain analyze` — для английской практики по incident-style разбору bloat, vacuum и visibility.

---

## Недостающие смежные темы

- PostgreSQL Autovacuum — отдельная тема нужна, потому что MVCC без autovacuum превращается в bloat и wraparound-инциденты.

- Transaction Isolation Levels — MVCC объясняет механизм, но аномалии изоляции и write skew стоит разбирать отдельно.

- Indexes — индексный дизайн напрямую влияет на HOT updates, index bloat и index-only scans.

- [[07_Databases/EXPLAIN ANALYZE|EXPLAIN ANALYZE]] — нужен, чтобы увидеть heap fetches, buffer reads и последствия visibility checks.

- [[07_Databases/Locks and Deadlocks in DB|Locks and Deadlocks in DB]] — MVCC не отменяет locks, поэтому нужно понимать row/table locks рядом.

- PostgreSQL Replication Slots — slots и hot standby feedback могут удерживать xmin и раздувать primary.

- [[06_Spring_Enterprise/Spring Transactions|Spring Transactions]] — Java-код определяет transaction boundaries, а значит влияет на snapshot lifetime.

- [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]] — частый production-case, где transaction boundaries, MVCC и cleanup пересекаются с event delivery.
