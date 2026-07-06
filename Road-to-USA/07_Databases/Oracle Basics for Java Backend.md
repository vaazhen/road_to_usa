---
type: skill
area: Databases
level: senior
status: repeat
current_score: 3
target_score: 4
priority: P1
review: 2026-07-03
tags:
  - senior
  - java-backend
  - databases
related:
---

---

# Oracle Basics for Java Backend

## TL;DR

Oracle Database для Java backend — это не «ещё один PostgreSQL с другим dialect». У Oracle другие дефолты и операционные привычки: schema часто равна user, consistent read строится через `UNDO`, `READ COMMITTED` работает через statement-level snapshot, `VARCHAR2`/`NUMBER`/`CLOB` имеют свои JDBC-маппинги, а production tuning часто упирается в execution plan, bind variables, statistics, connection pool и wait events.

На Senior-уровне нужно уметь объяснить не синтаксис Oracle SQL, а границы: как Java-приложение получает session, как транзакция держит ресурсы, почему `ORA-01555` возникает у long-running reads, почему `EXPLAIN PLAN` может отличаться от реального execution, почему `sequence` не обязан быть gapless и почему Oracle-specific pool/UCP может быть важен в HA-сценариях.

Версия в этой заметке: фокус на Oracle Database 19c LTS и 23ai/26ai-era документации, Java 21+, Spring Boot 3.x/4.x, Hibernate 6.x/7.x. Если проект сидит на Oracle 11g/12c, часть синтаксиса и dialect-поведения может отличаться.

---

## Mental model

Представь Oracle как большой корпоративный дата-центр с турникетами, архивом документов и диспетчерской.

Java-приложение не «подключается к таблице». Оно берёт пропуск в connection pool, попадает в database session и начинает работать внутри конкретной schema. Пока session жива, у неё есть state: transaction, NLS settings, current schema, temporary objects, open cursors, package state, execution plans в cursor cache. Поэтому connection pool в Oracle — это не просто TCP reuse, а reuse stateful sessions.

Когда транзакция читает данные, ей не дают постоянно меняющуюся стопку бумаг. Ей показывают согласованную версию на момент SQL statement или transaction. Если кто-то уже изменил строку, Oracle достаёт старую версию из архива `UNDO`, чтобы восстановить consistent read. Если архив уже перетёрли, long-running query падает с `ORA-01555: snapshot too old`.

Где метафора ломается так же, как реальная Oracle:

> [!warning] Где обычно ошибаются

> - Session из pool может принести с собой state от прошлого запроса, если приложение меняло session-level настройки и не сбросило их.

> - `COMMIT` — это не «сохранить каждую строку для надёжности». Частые commit-ы ломают atomicity и могут ухудшать производительность.

> - Sequence — это не бухгалтерская нумерация без дырок. Cache, rollback, crash и parallel access создают gaps.

> - `EXPLAIN PLAN` показывает предполагаемый план, а не всегда фактический runtime plan.

> - Oracle consistent read не значит «нет locks». Writers всё равно блокируют writers, DDL берёт сильные locks, `SELECT FOR UPDATE` блокирует строки.

---

## Как это работает внутри

### Карта темы

```mermaid
mindmap
  root((Oracle for Java Backend))
    Connection
      JDBC Thin Driver
      DataSource
      HikariCP
      UCP
      Session state
    SQL dialect
      VARCHAR2 NUMBER DATE TIMESTAMP CLOB
      Sequence Identity
      MERGE
      FETCH FIRST
      Analytical functions
    Transactions
      READ COMMITTED
      SERIALIZABLE
      UNDO
      Consistent read
      Locks
    Performance
      Bind variables
      Execution plan
      DBMS_XPLAN
      Statistics
      Wait events
    Spring Java
      JdbcTemplate
      JPA Hibernate
      Transactions
      Flyway Liquibase
      Testcontainers
    Operations
      ORA errors
      AWR ASH
      Grants schemas
      HA RAC FAN
```

> [!note] Один тезис

> Oracle в Java backend надо изучать не как «SQL syntax», а как связку: JDBC session → transaction boundaries → optimizer → Oracle-specific data types → operational diagnostics.

---

### Что должен понимать Java backend, а не DBA

Senior Java backend не обязан администрировать RAC, настраивать ASM или чинить backup catalog. Но он обязан понимать всё, что его код реально трогает: pool, session, transaction, SQL, migration, locks, indexes, execution plan, errors, observability.

| Зона               | Backend обязан понимать                            | Можно эскалировать DBA                   |
| ------------------ | -------------------------------------------------- | ---------------------------------------- |
| JDBC connection    | Pool size, timeouts, validation, session state     | Listener/network-level проблемы          |
| Schema design      | PK/FK, indexes, constraints, data types            | Tablespace placement, storage internals  |
| Transactions       | Isolation, rollback, locks, commit boundaries      | Global database policy и undo sizing     |
| SQL tuning         | Plan, cardinality, bind variables, indexes         | AWR/ASH deep tuning, system stats        |
| Migrations         | DDL locks, online-safe changes, rollback plan      | Maintenance window, partition operations |
| Errors             | `ORA-00001`, `ORA-00060`, `ORA-01555`, `ORA-08177` | Datafile/controlfile/recovery errors     |
| Spring integration | `@Transactional`, Hibernate dialect, datasource    | Database-level HA topology               |

---

### Oracle connection: driver, session, pool

В Java чаще всего используется Oracle JDBC Thin Driver. Приложение получает `Connection` из `DataSource`, а физически это обычно pooled database session.

```mermaid

sequenceDiagram

  participant App as Java service

  participant Pool as DataSource / Pool

  participant Driver as Oracle JDBC Thin

  participant DB as Oracle Database

  App->>Pool: getConnection()

  Pool->>Driver: borrow physical/logical connection

  Driver->>DB: use database session

  App->>DB: SELECT / INSERT / UPDATE

  App->>Pool: close()

  Pool-->>Pool: return session to pool

```

`connection.close()` в pooled application обычно не закрывает физическое соединение, а возвращает его в pool. Это значит, что leak connection в Java быстро превращается в exhausted pool и очередь requests.

| Компонент               | Роль                                         | Senior-нюанс                                                |
| ----------------------- | -------------------------------------------- | ----------------------------------------------------------- |
| Oracle JDBC Thin Driver | Чистый Java-драйвер для подключения к Oracle | Должен соответствовать поддерживаемым JDK/DB версиям        |
| `DataSource`            | Фабрика connections                          | В Spring это главный объект для JDBC/JPA transactions       |
| HikariCP                | Дефолтный pool в Spring Boot                 | Хороший общий pool, но без Oracle-specific HA features      |
| Oracle UCP              | Oracle Universal Connection Pool             | Полезен для RAC/FAN/FCF/Oracle-specific topology scenarios  |
| Database session        | Stateful серверная сессия                    | Может хранить session settings, open cursors, package state |
| Wallet / TCPS           | Безопасное подключение                       | В cloud/enterprise часто обязательный путь                  |

> [!tip] Senior-ответ

> В Oracle connection pool управляет не просто сокетами, а database sessions. Поэтому важны validation, leak detection, max lifetime, session state cleanup, statement cache и HA-события.

---

### HikariCP vs UCP

Для большинства Spring Boot сервисов HikariCP достаточно. UCP появляется там, где Oracle-топология важна: RAC, planned maintenance, Fast Connection Failover, service-level routing, FAN events, Oracle Wallet starter, AQ/TEQ integration.

| Критерий           | HikariCP                                      | Oracle UCP                                         |
| ------------------ | --------------------------------------------- | -------------------------------------------------- |
| Основная идея      | Быстрый generic JDBC pool                     | Oracle-aware JDBC pool                             |
| Boot default       | Да, если не переопределён                     | Нет, подключается явно                             |
| Простота           | Очень прост                                   | Больше настроек                                    |
| Oracle HA features | Ограниченно                                   | Сильная сторона UCP                                |
| RAC/FAN/FCF        | Не основная зона                              | Основной use case                                  |
| Vendor lock-in     | Низкий                                        | Выше                                               |
| Когда выбирать     | Обычный сервис без сложной Oracle HA topology | Enterprise Oracle, RAC, planned/unplanned failover |

Минимальный Spring Boot пример с HikariCP:

```properties

spring.datasource.url=jdbc:oracle:thin:@//localhost:1521/FREEPDB1

spring.datasource.username=app

spring.datasource.password=secret

spring.datasource.driver-class-name=oracle.jdbc.OracleDriver

spring.datasource.hikari.maximum-pool-size=20

spring.datasource.hikari.connection-timeout=3000

spring.datasource.hikari.validation-timeout=1000

```

UCP-конфигурация в Boot обычно задаётся через тип datasource и Oracle UCP properties. Конкретные property names зависят от версии starter/Boot, поэтому в production не копируй их из старого StackOverflow — сверяй с текущей документацией Oracle/Spring.

```properties

spring.datasource.type=oracle.ucp.jdbc.UCPDataSource

spring.datasource.url=jdbc:oracle:thin:@//dbhost:1521/APP_SERVICE

spring.datasource.username=app

spring.datasource.password=secret

spring.datasource.oracleucp.min-pool-size=5

spring.datasource.oracleucp.max-pool-size=30

spring.datasource.oracleucp.connection-wait-timeout=3

```

> [!warning] Не перепутай

> Pool size в Java должен соответствовать capacity БД. Если поставить `maximumPoolSize=200` на каждый pod и поднять 30 pods, ты можешь не ускорить сервис, а положить Oracle sessions/processes и получить каскад timeouts.

---

### Schema, user, grants

В PostgreSQL user и schema обычно воспринимаются как разные сущности. В Oracle исторически часто один application user владеет schema, и schema name равен username. Таблица `APP.ORDERS` — это объект `ORDERS` в schema `APP`.

| Понятие        | Что значит в Oracle                     | Что помнить backend-инженеру                                 |
| -------------- | --------------------------------------- | ------------------------------------------------------------ |
| User           | Аккаунт для подключения                 | Часто одновременно владелец schema                           |
| Schema         | Набор объектов пользователя             | `APP.TABLE_NAME`, `APP.SEQUENCE_NAME`                        |
| Role           | Набор privileges                        | Не всегда работает внутри stored procedures так, как ожидают |
| Grant          | Право на объект или system privilege    | Migrations требуют явных прав                                |
| Synonym        | Alias на объект                         | Может скрыть реальную schema и усложнить диагностику         |
| Current schema | Schema resolution для unqualified names | Можно изменить через session setting, но это session state   |

Антипаттерн — запускать приложение под владельцем всех объектов с широкими правами. Более безопасная модель: отдельный owner для DDL/migrations и отдельный runtime user с минимальными DML grants.

---

### Data types: где Java чаще всего ошибается

Oracle types выглядят знакомо, но детали отличаются.

| Oracle type                | Java/JDBC mapping                    | Риск                                                      |
| -------------------------- | ------------------------------------ | --------------------------------------------------------- |
| `VARCHAR2(n CHAR)`         | `String`                             | `CHAR` vs `BYTE` semantics при Unicode                    |
| `CHAR(n)`                  | `String`                             | Padding пробелами, странные сравнения                     |
| `NUMBER`                   | `BigDecimal`, `Long`, `Integer`      | Без precision/scale Hibernate может выбрать неудобный тип |
| `DATE`                     | `java.sql.Timestamp`/`LocalDateTime` | Oracle `DATE` хранит дату и время до секунд               |
| `TIMESTAMP`                | `LocalDateTime`                      | Нет timezone                                              |
| `TIMESTAMP WITH TIME ZONE` | `OffsetDateTime`                     | Нужно явно договориться о timezone model                  |
| `CLOB`                     | `String`, `Clob`                     | Не тащить огромные LOB в память без причины               |
| `BLOB`                     | `byte[]`, stream                     | Риск OOM при чтении целиком                               |
| `RAW(16)`                  | `byte[]`, custom UUID mapping        | UUID не хранится как PostgreSQL `uuid`                    |

> [!danger] Частая ошибка

> Oracle `DATE` — не только дата. Если Java-код ожидает `LocalDate`, а БД хранит время, фильтры вида `where created_at = date '2026-07-03'` могут потерять строки с ненулевым временем.

Правильнее использовать интервалы:

```sql

SELECT *

FROM orders

WHERE created_at >= TIMESTAMP '2026-07-03 00:00:00'

  AND created_at <  TIMESTAMP '2026-07-04 00:00:00';

```

---

### Sequences, identity и gaps

Oracle давно использует sequences для генерации ключей. Identity columns тоже есть, но внутри это всё равно близко к sequence-based generation.

```sql

CREATE SEQUENCE orders_seq START WITH 1 INCREMENT BY 1 CACHE 100;



INSERT INTO orders(id, customer_id, amount)

VALUES (orders_seq.NEXTVAL, :customerId, :amount);

```

В Hibernate/JPA для Oracle обычно надо явно думать о allocation size, чтобы не получить лишние round-trips к sequence.

```java

package demo;



import jakarta.persistence.Entity;

import jakarta.persistence.GeneratedValue;

import jakarta.persistence.GenerationType;

import jakarta.persistence.Id;

import jakarta.persistence.SequenceGenerator;



@Entity

class OrderEntity {

    @Id

    @GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "orders_seq_gen")

    @SequenceGenerator(name = "orders_seq_gen", sequenceName = "orders_seq", allocationSize = 50)

    private Long id;

}

```

| Миф                                                       | Реальность                                                        |
| --------------------------------------------------------- | ----------------------------------------------------------------- |
| Sequence должен выдавать номера без дырок                 | Нет, sequence не предназначен для gapless numbering               |
| Rollback откатывает `NEXTVAL`                             | Нет, полученное значение обычно потеряно                          |
| `CACHE` опасен, потому что даёт gaps                      | Gaps нормальны для технических PK                                 |
| Для бизнес-документов можно использовать обычный sequence | Иногда нельзя: юридическая нумерация требует отдельного механизма |
| `allocationSize=1` всегда безопаснее                      | Безопаснее для ожиданий, но хуже по round-trips/performance       |

> [!tip] Формулировка для собеса

> Sequence — генератор уникальности, а не генератор непрерывной бизнес-нумерации.

---

### SQL dialect: что отличается от PostgreSQL/MySQL

Oracle SQL мощный, но имеет свои конструкции.

| Задача               | Oracle idiom                               | Комментарий                                    |     |                                                  |
| -------------------- | ------------------------------------------ | ---------------------------------------------- | --- | ------------------------------------------------ |
| Ограничить результат | `FETCH FIRST 10 ROWS ONLY`                 | Современный синтаксис, старый — через `ROWNUM` |     |                                                  |
| Pagination           | `OFFSET 20 ROWS FETCH NEXT 10 ROWS ONLY`   | Для больших offset лучше keyset pagination     |     |                                                  |
| Upsert               | `MERGE INTO ... USING ...`                 | Осторожно с concurrency и uniqueness           |     |                                                  |
| Текущее время        | `SYSTIMESTAMP`, `CURRENT_TIMESTAMP`        | Разные timezone semantics                      |     |                                                  |
| Dual table           | `SELECT 1 FROM dual`                       | Историческая Oracle-специфика                  |     |                                                  |
| Null handling        | `NVL`, `COALESCE`                          | `COALESCE` portable, `NVL` Oracle-specific     |     |                                                  |
| String concat        | `a                                         |                                                | b`  | Не `CONCAT(a,b,c)` как привычно в некоторых СУБД |
| Hierarchy            | `CONNECT BY`, recursive subquery factoring | В legacy часто встретишь `CONNECT BY`          |     |                                                  |
| Analytics            | `OVER(PARTITION BY ... ORDER BY ...)`      | Очень сильная зона Oracle SQL                  |     |                                                  |

Пример keyset pagination:

```sql

SELECT id, created_at, amount

FROM orders

WHERE (created_at, id) < (:lastCreatedAt, :lastId)

ORDER BY created_at DESC, id DESC

FETCH FIRST 50 ROWS ONLY;

```

> [!warning] Offset pagination

> `OFFSET 100000 ROWS FETCH NEXT 50 ROWS ONLY` заставляет БД пройти большой префикс результата. Для ленты, истории платежей и batch-процессинга чаще нужен keyset/seek pagination.

---

### Transactions и isolation

Oracle по умолчанию использует `READ COMMITTED`. Но это не «грязный read committed». Oracle consistent read показывает statement-level snapshot: каждый SQL statement видит согласованную картину на момент начала statement.

| Isolation        | Oracle смысл                                       | Что увидит backend                                                  |
| ---------------- | -------------------------------------------------- | ------------------------------------------------------------------- |
| `READ COMMITTED` | Statement-level read consistency                   | Повторный `SELECT` в одной transaction может увидеть новые commit-ы |
| `SERIALIZABLE`   | Transaction-level snapshot with conflict detection | Возможен `ORA-08177: can't serialize access`                        |
| `READ ONLY`      | Transaction-level consistent read без DML          | Подходит для отчётов                                                |

Упрощённый flow consistent read:

```mermaid

sequenceDiagram

  participant Q as Long SELECT

  participant U as Concurrent UPDATE

  participant UNDO as UNDO segments

  participant DB as Oracle

  Q->>DB: start query at SCN=100

  U->>DB: update rows and commit at SCN=110

  Q->>DB: reads changed block

  DB->>UNDO: reconstruct old version as of SCN=100

  UNDO-->>DB: old row image

  DB-->>Q: consistent result

```

В Java это важно потому, что `@Transactional(readOnly = true)` не магически включает Oracle read-only transaction во всех случаях. Это framework hint и зависит от transaction manager/dialect/connection handling. Для реально read-only Oracle transaction иногда используют database-level commands, но в обычном Spring backend это не дефолтная гарантия.

---

### UNDO и `ORA-01555: snapshot too old`

Oracle использует `UNDO`, чтобы откатывать транзакции и строить consistent read для старых snapshot-ов. Если long-running query требует старую версию блока, а нужная undo-информация уже перезаписана, появляется `ORA-01555`.

| Причина                               | Как выглядит                                | Что делать backend-команде                                  |
| ------------------------------------- | ------------------------------------------- | ----------------------------------------------------------- |
| Long-running report                   | Query падает через минуты/часы              | Уменьшить scan time, индексы, pagination, materialized view |
| Массовые updates параллельно с report | Report требует старые версии многих строк   | Развести окна, batch chunks, снизить churn                  |
| Малый undo retention/tablespace       | Ошибка под нагрузкой                        | Эскалировать DBA с evidence: SQL_ID, duration, rows, timing |
| Fetch слишком медленный               | Cursor открыт долго, app медленно читает    | Ускорить consumer, fetch size, не держать result set часами |
| Commit inside loop                    | Atomicity ломается, undo pattern ухудшается | Batch transaction boundaries вместо commit на каждую строку |

> [!danger] Собеседовательная ловушка

> «Давайте чаще commit-ить, чтобы не было ORA-01555» — часто плохой совет. Он может помочь writer-side undo pressure в одном сценарии, но не решает проблему long-running reader, которому нужны старые версии.

---

### Locks и deadlocks

Oracle consistent reads не блокируют writers, но DML всё равно берёт row locks. Если две транзакции обновляют одни и те же строки в разном порядке, можно получить deadlock.

```mermaid

sequenceDiagram

  participant T1 as Tx1

  participant T2 as Tx2

  T1->>T1: UPDATE account SET ... WHERE id=1

  T2->>T2: UPDATE account SET ... WHERE id=2

  T1->>T2: wants row id=2

  T2->>T1: wants row id=1

  T1-->>T1: ORA-00060 deadlock detected

```

| Ошибка      | Смысл                                   | Backend reaction                                       |
| ----------- | --------------------------------------- | ------------------------------------------------------ |
| `ORA-00001` | Unique constraint violation             | Идемпотентность, корректный conflict handling          |
| `ORA-00054` | Resource busy / NOWAIT lock failed      | Retry/backoff или изменить lock strategy               |
| `ORA-00060` | Deadlock detected                       | Исправить порядок updates, retry только как safety net |
| `ORA-08177` | Cannot serialize access                 | Retry transaction при SERIALIZABLE                     |
| `ORA-01013` | User requested cancel/current operation | Timeout/cancel на стороне клиента                      |
| `ORA-01555` | Snapshot too old                        | SQL/report/undo/fetch-duration проблема                |
| `ORA-01000` | Maximum open cursors exceeded           | Cursor/statement leak или statement cache issue        |

---

### JDBC batching и fetch size

Для Oracle round-trip часто дороже, чем кажется. Если Java-код делает по одному insert/update на строку, он может убить latency и throughput.

Плохо:

```java

package demo;



import java.sql.Connection;

import java.sql.PreparedStatement;

import java.sql.SQLException;

import java.util.List;



class BadBatchInsert {

    void insert(Connection connection, List<OrderRow> rows) throws SQLException {

        for (OrderRow row : rows) {

            try (PreparedStatement ps = connection.prepareStatement(

                    "INSERT INTO orders(id, amount) VALUES (?, ?)")) {

                ps.setLong(1, row.id());

                ps.setBigDecimal(2, row.amount());

                ps.executeUpdate();

            }

        }

    }

}

```

Лучше:

```java

package demo;



import java.sql.Connection;

import java.sql.PreparedStatement;

import java.sql.SQLException;

import java.util.List;



class BatchInsert {

    void insert(Connection connection, List<OrderRow> rows) throws SQLException {

        try (PreparedStatement ps = connection.prepareStatement(

                "INSERT INTO orders(id, amount) VALUES (?, ?)")) {

            for (OrderRow row : rows) {

                ps.setLong(1, row.id());

                ps.setBigDecimal(2, row.amount());

                ps.addBatch();

            }

            ps.executeBatch();

        }

    }

}

```

```java

package demo;



import java.math.BigDecimal;



record OrderRow(long id, BigDecimal amount) {

}

```

| Настройка       | Что делает                                  | Риск                                                    |
| --------------- | ------------------------------------------- | ------------------------------------------------------- |
| JDBC batch size | Группирует DML round-trips                  | Большая batch может долго держать locks/undo            |
| Fetch size      | Сколько строк driver забирает за round-trip | Очень большой fetch может давить memory                 |
| Statement cache | Reuse parsed statements/cursors             | При leak может упереться в open cursors                 |
| Query timeout   | Ограничивает долгие SQL                     | Нужно отличать timeout от cancel и rollback             |
| Auto-commit     | Commit после каждого statement              | В Spring обычно должен быть выключен внутри transaction |

> [!tip] Практическое правило

> Для bulk DML думай сразу о трёх лимитах: round-trips, locks duration, undo/redo pressure.

---

### Bind variables и cursor cache

Oracle optimizer и cursor cache чувствительны к тому, как приложение передаёт параметры. SQL с literal values может породить много похожих cursor-ов и лишний parse overhead.

Плохо:

```java

String sql = "SELECT * FROM orders WHERE customer_id = " + customerId;

```

Лучше:

```java

String sql = "SELECT * FROM orders WHERE customer_id = ?";

```

| Подход                         | Что происходит                  | Последствие                       |
| ------------------------------ | ------------------------------- | --------------------------------- |
| Literals в SQL                 | Много разных SQL texts          | Hard parse, cursor cache pressure |
| Bind variables                 | Один SQL text с параметрами     | Лучше reuse, ниже parse overhead  |
| Неправильный тип bind          | Optimizer может ошибиться       | Index может не использоваться     |
| Function on column             | `WHERE TO_CHAR(created_at)=...` | Часто ломает index usage          |
| Bind peeking/adaptive behavior | Plan зависит от distribution    | Возможны plan instability         |

> [!warning] Senior-нюанс

> Bind variables обычно нужны, но не являются серебряной пулей. На skewed data один generic plan может быть плох для редких/частых значений. Тогда разбирают statistics, histograms, SQL plan management, query shape.

---

### Execution plan: Oracle-way

В PostgreSQL все привыкли к `EXPLAIN ANALYZE`. В Oracle базовый инструмент — `EXPLAIN PLAN` + `DBMS_XPLAN`, но для фактического плана лучше смотреть cursor runtime stats через `DBMS_XPLAN.DISPLAY_CURSOR` с `ALLSTATS LAST`, если включена сборка statistics.

```sql

EXPLAIN PLAN FOR

SELECT * FROM orders WHERE customer_id = :customerId;



SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY());

```

Фактический cursor plan:

```sql

SELECT *

FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(NULL, NULL, 'ALLSTATS LAST +PEEKED_BINDS'));

```

| Инструмент                  | Что показывает                    | Ограничение                               |
| --------------------------- | --------------------------------- | ----------------------------------------- |
| `EXPLAIN PLAN`              | Предполагаемый plan               | Может отличаться от runtime plan          |
| `DBMS_XPLAN.DISPLAY`        | Plan из plan table                | Не runtime execution stats                |
| `DBMS_XPLAN.DISPLAY_CURSOR` | Plan из cursor cache              | Нужен SQL_ID/child cursor или last cursor |
| SQL Monitor                 | Runtime details для heavy queries | Может требовать licenses/permissions      |
| AWR/ASH                     | Историческая диагностика          | Enterprise/лицензии/DBA зона              |

> [!danger] Не говори на собесе

> «Я посмотрел `EXPLAIN PLAN`, значит знаю реальный план». Правильнее: `EXPLAIN PLAN` — estimate. Для production incident нужен actual cursor plan, rows estimate vs actual rows, wait events и bind values.

---

### Индексы: что помнить именно в Oracle

Базовые принципы похожи на другие RDBMS, но есть Oracle-specific детали: B-tree indexes, bitmap indexes, function-based indexes, reverse key indexes, invisible indexes, index-organized tables, local/global partitioned indexes.

| Index type     | Где полезен                         | Где опасен                           |
| -------------- | ----------------------------------- | ------------------------------------ |
| B-tree         | OLTP lookups, ranges, joins         | Слишком много indexes замедляют DML  |
| Function-based | `UPPER(email)`, computed predicates | Query должен совпадать с expression  |
| Bitmap         | Low-cardinality в аналитике         | Плохо для high-concurrency OLTP DML  |
| Composite      | Multi-column predicates/order       | Важен порядок columns                |
| Unique         | Integrity + access path             | Ошибки `ORA-00001` надо обрабатывать |
| Invisible      | Тест влияния index без удаления     | Нужна дисциплина rollout/cleanup     |

Пример function-based index:

```sql

CREATE INDEX users_email_upper_idx ON users (UPPER(email));



SELECT *

FROM users

WHERE UPPER(email) = UPPER(:email);

```

---

### Spring Transactions поверх Oracle

В Spring `@Transactional` открывает transaction через `PlatformTransactionManager`. Если это JDBC/JPA над Oracle, transaction привязана к текущему thread и connection/session.

```java

package demo;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

class PaymentService {

    private final PaymentRepository paymentRepository;



    PaymentService(PaymentRepository paymentRepository) {

        this.paymentRepository = paymentRepository;

    }



    @Transactional

    public void capture(long paymentId) {

        Payment payment = paymentRepository.getForUpdate(paymentId);

        payment.capture();

        paymentRepository.save(payment);

    }

}

```

```java

package demo;



interface PaymentRepository {

    Payment getForUpdate(long id);

    void save(Payment payment);

}



class Payment {

    void capture() {

    }

}

```

| Spring concept                | Oracle consequence                                           |
| ----------------------------- | ------------------------------------------------------------ |
| Transaction boundary too wide | Longer locks, more undo retention pressure                   |
| `REQUIRES_NEW`                | Needs another connection/session from pool                   |
| Read-only transaction         | Not always database-enforced read only                       |
| Timeout                       | May cancel statement, but rollback semantics must be checked |
| Self-invocation               | Transaction proxy may not run                                |
| Async/thread switch           | Transaction does not move to another thread                  |

Связанные заметки: [[06_Spring_Enterprise/Spring Transactions|Spring Transactions]], [[06_Spring_Enterprise/Transaction Propagation|Transaction Propagation]], [[06_Spring_Enterprise/Spring AOP|Spring AOP]], JDBC Connection Pool.

---

### Hibernate/JPA с Oracle

Hibernate умеет работать с Oracle, но Senior не должен слепо верить ORM. Самые частые проблемы: sequence allocation, N+1, LOB loading, pagination, locking, wrong dialect, schema generation, batch settings.

| Тема          | Что проверить                                                                       |
| ------------- | ----------------------------------------------------------------------------------- |
| Dialect       | Hibernate 6+ обычно умеет auto-detect, но legacy DB может требовать явной настройки |
| ID generation | Sequence + allocationSize, pooled optimizer                                         |
| Batch inserts | `hibernate.jdbc.batch_size`, порядок inserts/updates                                |
| N+1           | Fetch graph, joins, batch fetching                                                  |
| LOB           | Lazy loading не всегда работает как ожидается без bytecode enhancement              |
| Locking       | `PESSIMISTIC_WRITE` превращается в `FOR UPDATE`                                     |
| Pagination    | SQL dialect генерирует Oracle syntax, но offset всё равно дорогой                   |
| DDL auto      | Не использовать `ddl-auto=update` в production                                      |

Пример pessimistic lock:

```java

package demo;



import jakarta.persistence.EntityManager;

import jakarta.persistence.LockModeType;

import org.springframework.stereotype.Repository;



@Repository

class JpaPaymentRepository {

    private final EntityManager em;



    JpaPaymentRepository(EntityManager em) {

        this.em = em;

    }



    PaymentEntity lockById(long id) {

        return em.find(PaymentEntity.class, id, LockModeType.PESSIMISTIC_WRITE);

    }

}



class PaymentEntity {

}

```

> [!warning] ORM-ловушка

> Если Hibernate сгенерировал SQL, это не значит, что SQL хороший для Oracle. На Senior-level ты смотришь generated SQL, bind values, plan, rows estimate, indexes, transaction boundaries.

---

### Migrations: Flyway/Liquibase в Oracle

Oracle DDL может брать сильные locks и implicit commit. Это значит, что migration strategy должна учитывать availability.

| Change                           | Риск                                                  | Безопасный подход                       |
| -------------------------------- | ----------------------------------------------------- | --------------------------------------- |
| Add nullable column              | Обычно безопаснее                                     | Expand phase                            |
| Add NOT NULL column with default | Может быть тяжёлым на старых версиях/больших таблицах | Add nullable → backfill → constraint    |
| Create index                     | Может блокировать/нагружать                           | Online/parallel options с DBA agreement |
| Drop column                      | Irreversible risk                                     | Contract phase после deploy window      |
| Rename column/table              | Ломает старую версию приложения                       | Expand/contract, compatibility window   |
| Modify column type               | Data rewrite/locks                                    | Shadow column + backfill                |

```mermaid

flowchart LR

  A[Expand schema] --> B[Deploy app compatible with old and new schema]

  B --> C[Backfill data in chunks]

  C --> D[Switch reads/writes]

  D --> E[Contract old schema]

```

Связано: [[07_Databases/Flyway Liquibase|Flyway Liquibase]].

---

### Observability для Oracle-backed Java service

Когда сервис тормозит, не хватит `http.server.requests p95`. Нужно видеть связь Java request → SQL → DB wait.

| Слой        | Что смотреть                       | Пример сигнала                                 |
| ----------- | ---------------------------------- | ---------------------------------------------- |
| Application | endpoint latency, error rate       | p95 вырос только на `/payments`                |
| Pool        | active/idle/pending, timeout count | все connections active, pending растёт         |
| JDBC        | slow query logs, SQL tags          | один SQL_ID доминирует                         |
| Oracle      | wait events, locks, plan           | `db file sequential read`, row lock contention |
| OS/Network  | packet loss, DNS, TLS              | connection creation spikes                     |

Практичный минимум:

- metric pool usage: active, idle, pending, timeout;

- log slow SQL с duration и безопасным SQL label;

- correlation id от HTTP до DB call;

- SQL comments/tags аккуратно, без PII;

- separate dashboards для connection pool и DB waits;

- alert не только на CPU, но и на pool exhaustion / DB wait / lock wait.

---

## Senior answer (30-60 секунд на собесе)

Oracle для Java backend — это enterprise RDBMS со stateful sessions, сильным optimizer-ом, consistent read через `UNDO`, sequence-based key generation и большим набором Oracle-specific JDBC/SQL/operational нюансов.

В production это нужно понимать, чтобы правильно настроить connection pool, не держать транзакции слишком долго, не получить `ORA-01555`, не принять `EXPLAIN PLAN` за actual plan, не сломать производительность literal SQL без binds и не сделать migration, которая заблокирует таблицу.

Изнутри Java-код берёт connection из pool, работает через Oracle JDBC session, Spring transaction manager привязывает connection к thread, Oracle строит consistent read по SCN и `UNDO`, а optimizer выбирает plan на основе SQL text, binds, statistics и environment.

Ломается всё на wide transactions, pool exhaustion, wrong data type mapping, LOB loading, sequence misconceptions, DDL locks, stale statistics, bad bind/selectivity и неочевидном session state. Trade-off Oracle — мощная enterprise-функциональность и зрелая оптимизация, но высокая цена неправильных defaults, vendor-specific behavior и сложная диагностика. Не стоит тащить Oracle-specific features в portable code без причины, но если проект уже на Oracle, игнорировать специфику опаснее.

---

## Production case

Симптом: после релиза billing-service p95 вырос с 180 ms до 4-6 секунд, периодически появлялись `SQLRecoverableException`, `ORA-01013` и pool timeouts. CPU приложения был нормальный. Oracle CPU тоже не был упёрт. На графике Hikari `active connections` почти всегда равнялся `maximumPoolSize`, а `pending threads` росли волнами.

Сначала гипотезы были такие:

- сеть между Kubernetes и Oracle стала нестабильной;

- Oracle не хватает CPU;

- вырос traffic;

- connection pool слишком маленький;

- новый индекс не применился;

- Hibernate начал делать N+1.

Проверяли по шагам:

1. Сравнили latency по endpoints и нашли один новый endpoint `/billing/export`.

2. Посмотрели pool metrics: connections не leak-ались навсегда, но держались по 30-90 секунд.

3. Включили SQL timing и нашли один report query с fetch большого результата.

4. На стороне Oracle DBA посмотрел active sessions/waits и SQL_ID.

5. Через `DBMS_XPLAN.DISPLAY_CURSOR` увидели full scan + hash join на больших таблицах.

6. В коде нашли streaming export, который держал transaction и JDBC ResultSet открытым, пока клиент медленно скачивал CSV.

7. Через часовой batch updates параллельно с export иногда появлялся `ORA-01555`.

Root cause: HTTP response streaming был напрямую связан с database cursor. Медленный клиент удерживал connection/session/result set и long-running consistent read. Pool забивался export-запросами, обычные API-запросы ждали connection. Параллельные updates давили `UNDO`, что иногда приводило к snapshot too old.

Плохой код:

```java

package demo;



import java.io.IOException;

import java.io.OutputStream;

import java.sql.Connection;

import java.sql.PreparedStatement;

import java.sql.ResultSet;

import java.sql.SQLException;

import javax.sql.DataSource;



class BadExportService {

    private final DataSource dataSource;



    BadExportService(DataSource dataSource) {

        this.dataSource = dataSource;

    }



    void export(OutputStream out) throws SQLException, IOException {

        String sql = "SELECT id, amount FROM billing_events ORDER BY created_at";

        try (Connection c = dataSource.getConnection();

             PreparedStatement ps = c.prepareStatement(sql);

             ResultSet rs = ps.executeQuery()) {

            while (rs.next()) {

                out.write((rs.getLong(1) + "," + rs.getBigDecimal(2) + "\n").getBytes());

            }

        }

    }

}

```

Фикс:

- export перевели в async job;

- результат складывали в object storage;

- API возвращал job id и ссылку после готовности;

- SQL переписали на keyset chunks;

- добавили index под фильтр и сортировку;

- ограничили concurrency export jobs;

- добавили timeout и отдельный small pool для отчётных запросов;

- сделали dashboard: pool active/pending + SQL duration + export job duration + Oracle wait class.

Упрощённый safe pattern:

```java

package demo;



import java.time.Instant;

import org.springframework.jdbc.core.JdbcTemplate;

import org.springframework.stereotype.Service;



@Service

class ExportJobService {

    private final JdbcTemplate jdbcTemplate;



    ExportJobService(JdbcTemplate jdbcTemplate) {

        this.jdbcTemplate = jdbcTemplate;

    }



    void exportChunked(Instant from, long lastId, int limit) {

        jdbcTemplate.query("""

                SELECT id, amount

                FROM billing_events

                WHERE created_at >= ? AND id > ?

                ORDER BY id

                FETCH FIRST ? ROWS ONLY

                """,

                ps -> {

                    ps.setObject(1, from);

                    ps.setLong(2, lastId);

                    ps.setInt(3, limit);

                },

                rs -> {

                    // write chunk to temp file/object storage, not directly to slow client

                });

    }

}

```

Как предотвратили повтор:

- запретили streaming DB cursor напрямую в HTTP response для больших exports;

- добавили performance checklist для новых Oracle queries;

- ввели отдельные limits для report endpoints;

- slow SQL теперь обязан иметь SQL_ID/plan в incident ticket;

- для export/report queries сделали нагрузочные тесты с Testcontainers/real Oracle staging;

- добавили review rule: long-running read + concurrent write = проверить `UNDO`, plan, fetch strategy, chunking.

---

## Что упускают на Middle, но обязаны знать на Senior

### 1. Oracle session state важен

Middle думает: connection — это просто соединение. Senior понимает, что pooled connection несёт database session: current schema, NLS settings, temporary state, open cursors, package state. Если код меняет session state, он обязан вернуть его в ожидаемое состояние или изолировать pool.

### 2. `READ COMMITTED` в Oracle — consistent read, а не dirty read

Oracle не читает uncommitted data. Statement видит согласованный snapshot. Но два `SELECT` в одной transaction при `READ COMMITTED` могут увидеть разные committed states.

### 3. `UNDO` — часть runtime semantics, а не только rollback

UNDO нужен не только для rollback, но и для consistent read. Поэтому long-running reports, slow fetch и массовые updates могут привести к `ORA-01555`.

### 4. Sequence gaps нормальны

Senior не обещает бизнесу непрерывную нумерацию на обычной sequence. Для юридически gapless numbering нужен отдельный serialized mechanism с другими trade-offs.

### 5. Actual plan важнее estimated plan

`EXPLAIN PLAN` может отличаться от реально выполненного cursor plan. Senior просит SQL_ID, bind values, `DBMS_XPLAN.DISPLAY_CURSOR`, actual rows, waits.

### 6. `REQUIRES_NEW` стоит connection pool capacity

В Spring каждая новая физическая transaction может потребовать отдельную connection. В Oracle это отдельная session pressure. На высоком traffic это может привести к pool exhaustion.

### 7. Oracle migrations требуют lock-awareness

DDL часто делает implicit commit и может блокировать. Senior планирует expand/contract, backfill chunks, maintenance window, online index options и rollback plan.

---

## Типичные ошибки и антипаттерны

### 1. Literal SQL вместо bind variables

Плохо:

```java

package demo;



class LiteralSql {

    String findOrdersSql(long customerId) {

        return "SELECT * FROM orders WHERE customer_id = " + customerId;

    }

}

```

Почему ломается: много разных SQL text, hard parse, cursor cache pressure, риск SQL injection при строковых параметрах.

Лучше:

```java

package demo;



import org.springframework.jdbc.core.JdbcTemplate;

import org.springframework.stereotype.Repository;



@Repository

class OrderDao {

    private final JdbcTemplate jdbcTemplate;



    OrderDao(JdbcTemplate jdbcTemplate) {

        this.jdbcTemplate = jdbcTemplate;

    }



    int countByCustomer(long customerId) {

        return jdbcTemplate.queryForObject(

                "SELECT COUNT(*) FROM orders WHERE customer_id = ?",

                Integer.class,

                customerId

        );

    }

}

```

---

### 2. `COUNT(*)` перед каждой страницей

Плохо:

```sql

SELECT COUNT(*) FROM orders WHERE status = :status;



SELECT *

FROM orders

WHERE status = :status

ORDER BY created_at DESC

OFFSET :offset ROWS FETCH NEXT :limit ROWS ONLY;

```

Почему ломается: на больших таблицах count может быть дороже самой страницы. Offset тоже деградирует на глубоких страницах.

Лучше для endless scroll:

```sql

SELECT id, created_at, amount

FROM orders

WHERE status = :status

  AND (created_at, id) < (:lastCreatedAt, :lastId)

ORDER BY created_at DESC, id DESC

FETCH NEXT :limit ROWS ONLY;

```

---

### 3. Function on indexed column

Плохо:

```sql

SELECT *

FROM users

WHERE TO_CHAR(created_at, 'YYYY-MM-DD') = :day;

```

Почему ломается: обычный index по `created_at` часто не используется, потому что функция применяется к колонке.

Лучше:

```sql

SELECT *

FROM users

WHERE created_at >= :dayStart

  AND created_at < :nextDayStart;

```

---

### 4. Long transaction вокруг внешнего HTTP call

Плохо:

```java

package demo;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

class BadPaymentService {

    private final PaymentRepository repository;

    private final FraudClient fraudClient;



    BadPaymentService(PaymentRepository repository, FraudClient fraudClient) {

        this.repository = repository;

        this.fraudClient = fraudClient;

    }



    @Transactional

    void pay(long paymentId) {

        Payment payment = repository.lock(paymentId);

        fraudClient.check(paymentId);

        payment.capture();

        repository.save(payment);

    }

}



interface FraudClient {

    void check(long paymentId);

}

```

Почему ломается: row lock держится во время remote call. Под нагрузкой это превращается в lock waits, deadlocks и pool exhaustion.

Лучше: remote call до lock/transaction или orchestration через state machine/outbox.

---

### 5. Использование sequence как gapless business number

Плохо:

```sql

CREATE SEQUENCE invoice_number_seq CACHE 100;

```

Почему ломается: rollback/crash/cache дают gaps. Для invoice/legal numbering это может быть нарушением бизнес-требования.

Лучше: разделить technical PK и business document number. Business number выдавать в отдельном строго контролируемом процессе, понимая, что это bottleneck.

---

### 6. `ddl-auto=update` на Oracle production

Плохо:

```properties

spring.jpa.hibernate.ddl-auto=update

```

Почему ломается: Hibernate schema update не является controlled migration strategy. В Oracle DDL locks/implicit commits/permission model делают это особенно опасным.

Лучше:

```properties

spring.jpa.hibernate.ddl-auto=validate

spring.flyway.enabled=true

```

---

### 7. Один общий pool для OLTP и тяжёлых отчётов

Плохо: быстрые API и тяжёлые reports используют один `DataSource` с одним лимитом. Report занял все sessions, OLTP умер по timeout.

Лучше: отдельные endpoints limits, async jobs, отдельный pool/credentials/service, read replica/standby если архитектура позволяет, backpressure на report jobs.

---

## Практика руками

1. **Поднять Oracle Free в Testcontainers.**

   Сделай integration test на `gvenzl/oracle-free`, подключи Spring `JdbcTemplate`, создай таблицу через Flyway и проверь insert/select. Проверяемый результат: тест поднимает реальную Oracle-compatible DB, а не H2.

2. **Поймать sequence gaps.**

   Создай sequence с `CACHE 20`, возьми несколько `NEXTVAL`, сделай rollback и проверь, что значения не возвращаются. Проверяемый результат: ты можешь объяснить, почему sequence не gapless.

3. **Сравнить offset и keyset pagination.**

   Создай таблицу на 1M строк, index `(created_at, id)`, сравни deep offset и seek query через plan/runtime. Проверяемый результат: видишь разницу в logical reads/duration.

4. **Поймать lock wait.**

   В двух sessions обнови одну строку без commit. Во второй session проверь ожидание. Проверяемый результат: понимаешь row lock и timeout strategy.

5. **Разобрать actual plan.**

   Выполни запрос с `/*+ gather_plan_statistics */`, затем `DBMS_XPLAN.DISPLAY_CURSOR(NULL, NULL, 'ALLSTATS LAST')`. Проверяемый результат: сравни estimated rows и actual rows.

6. **Проверить batch insert.**

   Вставь 10 000 строк через single-row loop и через JDBC batch. Проверяемый результат: измерь round-trips/duration и объясни trade-off batch size.

7. **Смоделировать slow fetch.**

   Открой ResultSet и намеренно читай строки медленно. Параллельно наблюдай active connection в pool. Проверяемый результат: понимаешь, как slow client держит DB session.

---

## Interview questions

1. Чем Oracle schema отличается от PostgreSQL schema в типичном enterprise setup?

2. Что такое Oracle session и почему connection pool переиспользует не просто TCP-соединение?

3. Почему `connection.close()` в Spring Boot обычно не закрывает физическое соединение?

4. Чем HikariCP отличается от Oracle UCP и когда UCP может быть предпочтительнее?

5. Какие Oracle data types чаще всего неправильно маппят в Java?

6. Почему Oracle `DATE` может сломать фильтр «за день»?

7. Что такое sequence и почему sequence не даёт gapless numbering?

8. Как Hibernate `allocationSize` связан с Oracle sequence?

9. Что такое consistent read в Oracle?

10. Как `READ COMMITTED` в Oracle отличается от простого lock-based представления?

11. Что делает `UNDO`?

12. Почему возникает `ORA-01555`?

13. Почему совет «чаще commit-ить» не всегда лечит `ORA-01555`?

14. Что такое `ORA-08177` и когда его можно увидеть?

15. Какие операции в Oracle блокируют writers?

16. Что такое `SELECT FOR UPDATE` и когда его использовать?

17. Почему external HTTP call внутри transaction опасен?

18. Чем `EXPLAIN PLAN` отличается от `DBMS_XPLAN.DISPLAY_CURSOR`?

19. Что такое bind variables и почему они важны для Oracle?

20. Когда bind variables могут привести к плохому plan?

21. Что такое hard parse и почему он дорогой?

22. Почему function on column может убить index usage?

23. Как работает function-based index?

24. Когда bitmap index опасен для OLTP?

25. Почему offset pagination плохо масштабируется?

26. Как сделать keyset pagination в Oracle?

27. Что такое `MERGE` и какие concurrency-риски у upsert?

28. Почему `ddl-auto=update` нельзя использовать на Oracle production?

29. Что значит implicit commit у DDL?

30. Как безопасно добавить NOT NULL column на большую таблицу?

31. Что должен содержать incident ticket по slow Oracle query?

32. Какие pool metrics ты добавишь в Oracle-backed service?

33. Что такое `ORA-01000` и как Java-код может его вызвать?

34. Как JDBC statement cache связан с open cursors?

35. Что такое LOB и почему `CLOB`/`BLOB` опасны для memory?

36. Как проверить, что Hibernate делает N+1 на Oracle?

37. Какой isolation level по умолчанию в Oracle?

38. Почему `@Transactional(readOnly = true)` не всегда означает database read-only transaction?

39. Что будет с transaction при переходе в другой thread?

40. Почему `REQUIRES_NEW` может исчерпать pool?

41. Как отличить pool exhaustion от slow database query?

42. Что такое SQL_ID и зачем он backend-инженеру?

43. Какие wait events ты попросишь у DBA при latency incident?

44. Как сделать миграцию expand/contract для Oracle?

45. Почему `COUNT(*)` для каждой страницы может быть production bug?

46. Как настроить Testcontainers для Oracle integration tests?

47. Почему H2 не заменяет Oracle в integration tests?

48. Что будет, если приложение меняет `ALTER SESSION SET CURRENT_SCHEMA` и возвращает connection в pool?

49. Как ты будешь делать retry после `ORA-00060`?

50. Почему retry не должен быть единственным фиксом deadlock?

---

## Дополнительные follow-up вопросы

1. Чем `SID` отличается от `SERVICE_NAME` в JDBC URL?

2. Почему в Oracle Cloud часто используют Wallet/TCPS?

3. Как ограничить число concurrent report jobs на уровне приложения?

4. Что такое current schema и почему unqualified table names опасны?

5. Почему synonyms могут усложнить production debugging?

6. Чем runtime user должен отличаться от migration user?

7. Как проверить, что приложение не держит transaction слишком долго?

8. Почему `autoCommit=true` опасен в batch-processing?

9. Какой batch size ты выберешь для массового insert и как проверишь?

10. Почему слишком большой batch тоже вреден?

11. Как `fetchSize` влияет на memory и round-trips?

12. Почему slow consumer может держать Oracle cursor?

13. Что такое cursor leak?

14. Какой alert поставить на pool pending threads?

15. Что означает `ORA-00054`?

16. Как использовать `NOWAIT`/`SKIP LOCKED` и где это опасно?

17. Когда `SKIP LOCKED` полезен для job queue?

18. Почему `SKIP LOCKED` может привести к starvation?

19. Что такое optimistic locking в JPA и как оно выглядит в Oracle?

20. Когда pessimistic locking лучше optimistic?

21. Почему `NUMBER` без precision может стать `BigDecimal` в Java?

22. Как хранить money values в Oracle?

23. Почему нельзя хранить timestamps как strings?

24. Как выбрать между `TIMESTAMP`, `TIMESTAMP WITH TIME ZONE` и UTC в приложении?

25. Почему `CHAR` почти всегда плохая идея для application text?

26. Что такое NLS settings и как они могут сломать parsing dates/numbers?

27. Почему `TO_DATE(:str, ...)` хуже передачи typed parameter из Java?

28. Как safe-логировать SQL без PII?

29. Что делать, если один bind value требует index range scan, а другой full scan?

30. Что такое histograms на уровне идеи?

31. Почему stale statistics ломают optimizer?

32. Кто должен собирать statistics — приложение или DBA job?

33. Чем local index отличается от global index на partitioned table?

34. Почему partition pruning важен для больших таблиц?

35. Когда materialized view лучше live report query?

36. Почему read replica/standby не всегда решает report problem?

37. Как сделать idempotent insert при `ORA-00001`?

38. Почему exception translation в Spring важен для Oracle errors?

39. Как `SQLException` превращается в `DataIntegrityViolationException`?

40. Как протестировать Oracle-specific SQL в CI?

41. Почему Testcontainers Oracle может быть тяжелее PostgreSQL контейнера?

42. Что делать, если full Oracle не помещается в быстрый PR pipeline?

43. Как разделить fast tests и Oracle integration tests?

44. Как проверить migration locks до production?

45. Что такое online index rebuild/create и почему это не всегда бесплатно?

46. Почему DDL в transaction в Oracle ведёт себя не как в PostgreSQL?

47. Как связать Java trace id с Oracle session?

48. Что такое `DBMS_APPLICATION_INFO` и зачем оно backend-команде?

49. Когда выбирать stored procedure/package вместо Java logic?

50. Почему stored procedures усложняют delivery pipeline и testing?

---

## Шпаргалка на 30 секунд

- Oracle connection из pool = stateful database session, а не просто socket.

- Oracle `READ COMMITTED` = statement-level consistent read; старые версии читаются через `UNDO`.

- `ORA-01555` = long-running read не смог восстановить старую версию из undo.

- Sequence не gapless; rollback/cache/crash дают gaps — это нормально для technical PK.

- `EXPLAIN PLAN` не равен actual runtime plan; для incident нужен `DBMS_XPLAN.DISPLAY_CURSOR`/SQL_ID/binds/waits.

- Для Java важны pool limits, bind variables, fetch size, batch size, transaction duration, LOB handling.

- HikariCP нормален по умолчанию, UCP нужен при Oracle-specific HA/RAC/FAN/FCF сценариях.

- DDL/migrations в Oracle требуют lock-awareness и expand/contract.

---

## Что почитать дальше

### Official / English

1. [Oracle AI Database JDBC Developer's Guide 26ai](https://docs.oracle.com/en/database/oracle/oracle-database/26/jjdbc/index.html) — главный источник по Oracle JDBC, supported JDK/JDBC, driver behavior и Java-specific возможностям.

2. [Oracle Universal Connection Pool Developer's Guide 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/jjucp/index.html) — база по UCP, connection lifecycle, pooling и Oracle-specific сценариям.

3. [Oracle SQL Tuning Guide — Explaining and Displaying Execution Plans](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/generating-and-displaying-execution-plans.html) — почему `EXPLAIN PLAN` не всегда actual plan и как читать execution plans.

4. [Oracle DBMS_XPLAN package](https://docs.oracle.com/en/database/oracle/oracle-database/26/arpls/DBMS_XPLAN.html) — `DISPLAY_CURSOR`, runtime statistics, AWR/STL/plan baseline display.

5. [Oracle Database Concepts — Data Concurrency and Consistency](https://docs.oracle.com/database/121/CNCPT/consist.htm) — read consistency, locks, transactions, multiversion model.

6. [Oracle Developers Blog — UCP Best Practices for Oracle Database and Spring Boot](https://blogs.oracle.com/developers/ucp-best-practices-for-oracle-database-19c-and-spring-boot) — практичная связка Spring Boot + UCP + HA.

7. [Ask TOM — ORA-01555: snapshot too old](https://asktom.oracle.com/ords/f?p=100:11:::::P11_QUESTION_ID:1441804355350) — классическое объяснение причин `ORA-01555` от Oracle-практиков.

8. [Hibernate ORM User Guide](https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html) — смотреть sections по identifiers, batching, locking, JDBC и dialect behavior.

### Русские / Habr / видео

1. [Хабр — Оптимизация SQL-запросов в Oracle](https://habr.com/ru/companies/rostelecom/articles/754074/) — русскоязычный вводный материал по Oracle SQL tuning; полезен как старт, но детали сверять с official docs.

2. [Хабр — Обработка запросов в Oracle и PostgreSQL](https://habr.com/ru/companies/postgrespro/articles/275755/) — хорошее сравнение pipeline обработки SQL и cost-based optimizer мышления.

3. [Oracle Developers YouTube — Getting Started with Java/JDBC and Oracle Database](https://www.youtube.com/watch?v=Iit6OJX3L1E) — быстрый старт Java/JDBC + Oracle от Oracle Developers.

4. [Oracle Developers YouTube — Getting Started with Spring Boot and Oracle Database](https://www.youtube.com/watch?v=AUyMX-mbLe8) — практичная демонстрация Spring Boot + Oracle.

5. [Oracle Learning / Oracle Database Performance Tuning плейлисты на YouTube](https://www.youtube.com/@OracleLearning) — смотреть темы `Explain Plan`, `SQL tuning`, `Optimizer`; качество выше случайных роликов.

6. [Baeldung — Oracle Connection Pooling With Spring](https://www.baeldung.com/spring-oracle-connection-pooling) — удобно как quick reference по Spring Boot + Oracle pool, но production-настройки сверять с Oracle docs.

---

## Недостающие смежные темы

- Oracle Execution Plans — отдельная глубокая заметка по `DBMS_XPLAN`, SQL_ID, child cursors, bind peeking, cardinality и wait events.

- Oracle Locks and ORA Errors — отдельный разбор `ORA-00054`, `ORA-00060`, `ORA-08177`, `SELECT FOR UPDATE`, `SKIP LOCKED`.

- Oracle JDBC UCP HikariCP — отдельная заметка по pool sizing, validation, FAN/FCF, statement cache, leak detection.

- Oracle Sequences and Identity — отдельный разбор sequence cache, Hibernate allocation, RAC/order/noorder, gapless business numbering.

- Oracle Migrations Zero Downtime — DDL locks, online indexes, expand/contract, backfill chunks, edition-based redefinition на уровне идеи.

- Oracle LOB Handling — `CLOB`/`BLOB`, streaming, memory, Hibernate lazy LOB pitfalls.

- Oracle Testcontainers — как запускать Oracle Free/XE в CI, какие тесты держать быстрыми, как не заменить Oracle на H2.

- Oracle Observability — SQL_ID, waits, AWR/ASH, session tags, `DBMS_APPLICATION_INFO`, mapping trace id → DB session.
