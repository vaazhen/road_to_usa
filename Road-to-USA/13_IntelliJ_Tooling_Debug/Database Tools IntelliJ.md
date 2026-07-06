---
type: skill
area: Tooling
level: senior
status: weak
current_score: 2
target_score: 4
priority: P1
review: 2026-07-03
tags:
  - senior
  - java-backend
  - tooling
related:
---

  - "[[13_IntelliJ_Tooling_Debug/IntelliJ Debugging Master Map|IntelliJ IDEA Master Map]]"

  - "[[13_IntelliJ_Tooling_Debug/Breakpoints Advanced|Breakpoints Advanced]]"

  - "[[07_Databases/Database Master Map|Database Master Map]]"

  - "PostgreSQL Master Map"

  - "SQL Query Optimization"

  - "[[07_Databases/EXPLAIN ANALYZE|EXPLAIN ANALYZE]]"

  - "Indexes Deep Dive"

  - "Spring Data JPA"

  - "Hibernate Deep Dive"

  - "[[06_Spring_Enterprise/Spring Transactions|Spring Transactions]]"

  - "[[07_Databases/Flyway Liquibase|Flyway Liquibase]]"

  - "[[06_Spring_Enterprise/Testcontainers|Testcontainers]]"

  - "[[12_Observability_Production/Production Debugging Master Map|Production Debugging Master Map]]"

---

# Database Tools IntelliJ

## TL;DR

`Database Tools and SQL` в IntelliJ IDEA — это встроенная database IDE: Data Sources, schema introspection, SQL consoles, data editor, execution plans, diagrams, schema diff, import/export, database navigation и интеграция с Java/JPA/Spring.

На Senior-уровне важно не просто подключить PostgreSQL и выполнить `SELECT`. Нужно понимать модель IDEA:

- `Data Source` — конфигурация подключения, а не одно постоянное connection;

- schema tree строится через introspection и может быть устаревшим;

- каждая query console обычно создаёт отдельную database session;

- `Tx:Auto` и `Tx:Manual` радикально меняют последствия DML;

- read-only toggle таблицы не защищает query console;

- `EXPLAIN ANALYZE` реально выполняет запрос;

- изменение структуры через UI генерирует SQL, но production schema должна управляться миграциями;

- сохранённый пароль, SSH tunnel, SSL и production credentials — часть security model;

- запрос из IDE конкурирует за connections, locks, CPU, I/O и replication capacity с приложением.

Production-правило: для production Data Source использовать отдельного read-only database user, заметный красный цвет, ограниченный statement timeout, `Tx:Manual`, минимальную introspection scope и SSH/VPN/SSL. Любые DDL/DML — через reviewed migration или контролируемый runbook, а не случайный клик в grid.

---

## Mental model

Представь IntelliJ IDEA как диспетчерскую железной дороги.

`Data Source` — это карточка маршрута: адрес станции, порт, database name, credentials, SSL и SSH tunnel.

`Driver` — тип локомотива, который понимает протокол конкретной СУБД.

`Introspection` — загруженная карта путей: schemas, tables, columns, indexes, constraints. Карта может устареть, если инфраструктуру изменили вне IDEA.

`Query Console` — отдельный поезд с собственной database session. Две консоли могут иметь разные transactions, temporary tables, session variables, locks и current schema.

`Data Editor` — визуальная панель для чтения и изменения rows. Изменения могут сначала жить локально в grid, затем отправляться на сервер, а потом commit-иться — в зависимости от transaction mode.

`Explain Plan` — предполагаемый маршрут поезда.

`Explain Analyse` — реальная поездка с измерением времени.

`Schema Diff` — сравнение двух карт и генерация плана перестройки путей.

Где метафора ломается:

- Data Source не гарантирует, что все consoles используют одну session;

- tree в IDE — snapshot metadata, а не live database state;

- GUI read-only не заменяет database privileges;

- rollback IDE не отменит уже committed transaction;

- `EXPLAIN ANALYZE DELETE/UPDATE` может реально изменить данные;

- schema migration preview не понимает все бизнес-риски DDL;

- query cancellation не всегда мгновенно останавливает работу на стороне DB.

> [!warning] Senior-формулировка

> IntelliJ Database Tools — это мощный database client. Он не заменяет migration pipeline, least-privilege access, backups, query governance, observability и production change management.

---

## Карта возможностей

```mermaid
mindmap
  root((Database Tools IntelliJ))
    Connection
      Data Source
        Host
        Port
        Database
        Current schema
      JDBC Driver
        Driver version
        Vendor dialect
      Authentication
        Username password
        Cloud IAM token
        Client certificate
      SSH tunnel
        Bastion host
        Private network
      SSL TLS
        CA certificate
        Hostname verification
        Client certificate
      Schemas
        Selected schemas
        Search path
        Object filters
      Introspection
        Metadata cache
        Refresh Ctrl F5
        Synchronization scope

    Database tree
      Databases
      Schemas
      Tables
        Columns
        Primary keys
        Foreign keys
        Triggers
      Views
        Materialized views
      Indexes
      Constraints
      Routines
        Functions
        Procedures
      Sequences
      Users and roles
      Extensions
      Partitions

    SQL workflow
      Query Console
        Attached Data Source
        Separate session
      Query File
        Project SQL
        Reusable queries
      Scratch File
        Temporary investigation
      SQL assistance
        Code completion
        Inspections
        Formatting
        Dialect validation
      Navigation
        Go to table
        Go to column
        Find usages
      Refactoring
        Rename preview
        Generated DDL
      Execution
        Current statement
        Selected fragment
        Whole script
        Query parameters
      Results
        Result tabs
        Query history
        Export result

    Sessions
      Connection per console
      Single session mode
      Session state
        Temporary tables
        Session variables
        Search path
        Advisory locks
      Transactions
        Tx Auto
        Tx Manual
        Submit
        Commit
        Rollback
      Isolation
        Read Committed
        Repeatable Read
        Serializable
      Monitoring
        Active sessions
        Running queries
        Transaction state

    Data editor
      Browse rows
      Filter
      Sort
      Search
      Edit cell
      Add row
      Delete row
      Clone row
      Preview DML
      Submit changes
      Revert local changes
      Refresh server data
      Value editor
        JSON
        XML
        Arrays
        Binary
        Long text
      Row identity
        Primary key
        Virtual key
        Non-editable result

    Performance
      Explain Plan
        Estimated plan
        Estimated rows
        Cost
      Explain Analyse
        Real execution
        Actual rows
        Execution time
        Buffers
      Plan visualization
        Plan tree
        Diagram
        Flame graph
      Query analysis
        Sequential scan
        Index scan
        Join strategy
        Sort spill
        Cardinality mismatch
        Rows removed by filter
      Safety
        Statement timeout
        Read replica
        Avoid DML analyse

    Schema
      DDL viewer
      Modify object
      SQL Generator
        DDL
        SELECT
        INSERT
        UPDATE
        DELETE
      Diagrams
        Tables
        Foreign keys
        Mermaid export
        DrawIO export
      Compare Structure
        Local vs staging
        Staging vs production
        Expected vs actual
      Migration script
        Origin
        Target
        Destructive changes
      DDL Data Source
        Schema from SQL files
        Offline introspection
        Drift detection

    Data movement
      CSV import
        Column mapping
        Encoding
        Null values
        Date formats
      Export
        CSV
        JSON
        Markdown
        SQL inserts
        Excel
      Data extractors
        Built-in
        Custom
      Native tools
        pg_dump
        pg_restore
        mysqldump
      Safety
        Minimal dataset
        PII control
        Secure local storage

    Java backend
      Spring Boot datasource
        application.yml
        Environment variables
        JDBC URL
      JPA navigation
        Entity to table
        Field to column
        JPQL resolution
      Entities from DB
        Generated mapping
        Manual review
      Hibernate SQL
        Copy generated SQL
        Bind parameters
        Analyse plan
      Flyway Liquibase
        Migration files
        Schema history
        Drift detection
      Testcontainers
        Disposable database
        Integration tests
        Local inspection

    Production workflow
      Identify environment
      Use read-only console
      Verify cluster and database
      Set statement timeout
      Run exact SELECT
      Check affected rows
      Explain before Analyse
      Preview generated DML
      Use manual transaction
      Commit only after validation
      Store reusable SQL in Git

    Safety
      Read-only DB role
      Separate credentials
      Data Source colors
        Local grey
        Staging yellow
        Production red
      Manual transactions
      Statement timeout
      Lock timeout
      Read-only replica
      Limited schemas
      SSH VPN
      SSL verification
      Query audit
      Production isolation
      Migration pipeline
```

---

## Как это работает внутри

```mermaid

flowchart LR

  A[IntelliJ IDEA] --> B[Database Tools and SQL plugin]

  B --> C[JDBC Driver]

  C --> D[Database Server]



  B --> E[Data Source Configuration]

  E --> F[Schema Introspection Cache]

  F --> G[Database Tool Window]



  B --> H[Query Console]

  H --> I[Database Session]

  I --> D



  B --> J[Data Editor]

  J --> K[Generated SELECT DML]

  K --> I



  B --> L[Explain / Schema Diff / Export]

  L --> D

```

Основные объекты:

| Объект          | Что это                                | Что важно                                       |
| --------------- | -------------------------------------- | ----------------------------------------------- |
| Data Source     | Connection profile                     | Host, port, DB, driver, auth, SSL, SSH, schemas |
| Driver          | JDBC driver configuration              | Version и vendor-specific behavior              |
| Introspection   | Загрузка metadata                      | Может быть дорогой и устаревшей                 |
| Session         | Реальное соединение с DB               | Transactions, locks, temporary state            |
| Query Console   | SQL/JS файл, привязанный к Data Source | Обычно создаёт отдельную session                |
| Query File      | Файл в проекте/внутри IDE              | Может быть привязан к Data Source               |
| Data Editor     | Grid для table/result data             | Может генерировать DML                          |
| Services        | Sessions, queries и results            | Контроль текущих connections                    |
| DDL Data Source | Offline schema из SQL files            | Полезно для VCS и сравнения                     |

> [!note] Subscription

> Database Tools and SQL plugin bundled в IntelliJ IDEA, но полноценная database functionality ограничена без Ultimate subscription.

---

## Полный пользовательский путь

### Шаг 1. Открыть Database Tool Window

Путь:

```text

View

→ Tool Windows

→ Database

```

Быстрый поиск действия:

```text

Ctrl+Shift+A

→ Database

```

Если окна нет:

```text

Ctrl+Alt+S

→ Plugins

→ Installed

→ Database Tools and SQL

→ Enable

```

---

### Шаг 2. Создать Data Source

Путь:

```text

Database tool window

→ Plus

→ Data Source

→ PostgreSQL / MySQL / Oracle / ...

```

Или:

```text

Database tool window

→ Data Source Properties

→ Shift+Enter

```

PostgreSQL example:

```text

Host: localhost

Port: 5432

Database: orders

User: orders_app

Password: ********

```

JDBC URL:

```text

jdbc:postgresql://localhost:5432/orders

```

Нажать:

```text

Download missing driver files

→ Test Connection

→ Apply

→ OK

```

> [!warning] Не копируй production application credentials

> IDE должна использовать отдельного database user. Если credentials разработчика утекут или query console ошибётся, blast radius должен быть ограничен.

---

### Data Source vs Driver vs Session

```mermaid

flowchart TD

  A[PostgreSQL Data Source] --> B[PostgreSQL JDBC Driver]

  A --> C[Query Console 1]

  A --> D[Query Console 2]

  A --> E[Data Editor]



  C --> F[Session 1]

  D --> G[Session 2]

  E --> H[Session 3]



  F --> I[PostgreSQL Server]

  G --> I

  H --> I

```

| Термин      | Пример                                |
| ----------- | ------------------------------------- |
| Data Source | `orders-prod-readonly`                |
| Driver      | PostgreSQL JDBC 42.x                  |
| Session     | Backend process / connection          |
| Console     | `console.sql` attached to Data Source |
| Schema      | `orders`, `audit`, `public`           |

Критически важно: два query consoles могут не видеть uncommitted changes друг друга.

---

### Шаг 3. Настроить schemas и introspection

После подключения IDEA introspect-ит selected schemas.

Путь:

```text

Database tool window

→ Data Source

→ N of M

→ выбрать нужные schemas

```

Или:

```text

Shift+Enter

→ Schemas

→ выбрать schemas

```

Не выбирай все schemas в огромной enterprise DB без причины.

Почему:

- metadata query load;

- медленная synchronization;

- огромный completion index;

- лишние объекты в navigation;

- повышенный cognitive load;

- возможные permissions errors.

Обновить metadata:

```text

Select Data Source / schema

→ Ctrl+F5

```

Если tree не соответствует реальности:

1. Refresh.

2. Проверить selected schemas.

3. Проверить permissions.

4. Проверить current database/search path.

5. Forget Cached Schemas при необходимости.

6. Reconnect.

7. Проверить, что объект создан в той DB/session.

---

### Object filter

Для большой схемы можно скрыть объекты.

Путь:

```text

Shift+Enter

→ Schemas

→ Object filter

```

Пример исключить временные таблицы:

```text

table:-tmp_.*

```

Пример оставить только business tables:

```text

table:orders_.*

```

Это влияет на introspection/view, а не на database permissions.

---

### Шаг 4. Назначить цвета окружениям

Путь:

```text

Right-click Data Source

→ Tools

→ Set Color

```

Практический стандарт:

| Environment          | Цвет                                        |
| -------------------- | ------------------------------------------- |
| Local                | Серый                                       |
| Test                 | Зелёный                                     |
| Staging              | Жёлтый                                      |
| Production read-only | Красный                                     |
| Production admin     | Тёмно-красный и обычно не хранить постоянно |

Включить цвет для:

- editor tabs;

- data grids;

- console;

- toolbar;

- database tree.

> [!danger] Цвет не security boundary

> Красный tab только снижает human error. Реальная защита — database role, network policy, approval и restricted credentials.

---

### Шаг 5. Настроить production-safe connection

Recommended production Data Source:

```text

Name: PROD orders READ ONLY

Color: Red

User: developer_readonly

Transaction mode: Manual

Introspection: only required schemas

SSH/VPN: required

SSL verification: enabled

Keep-alive: conservative

Auto sync: disabled or controlled

```

Database-level PostgreSQL role:

```sql

CREATE ROLE developer_readonly LOGIN PASSWORD 'managed-externally';



GRANT CONNECT ON DATABASE orders TO developer_readonly;

GRANT USAGE ON SCHEMA orders TO developer_readonly;

GRANT SELECT ON ALL TABLES IN SCHEMA orders TO developer_readonly;

GRANT SELECT ON ALL SEQUENCES IN SCHEMA orders TO developer_readonly;



ALTER DEFAULT PRIVILEGES IN SCHEMA orders

GRANT SELECT ON TABLES TO developer_readonly;

```

Session safety:

```sql

SET statement_timeout = '15s';

SET lock_timeout = '2s';

SET idle_in_transaction_session_timeout = '60s';

SET application_name = 'intellij-ricky-readonly';

```

Можно настроить startup query в Data Source Options.

---

## SSH и SSL

### SSH tunnel

Путь:

```text

Shift+Enter

→ select Data Source

→ SSH/SSL

→ Use SSH tunnel

→ Add SSH configuration

```

Параметры:

```text

Bastion host

SSH port

Username

Private key / agent

Local port optional

```

Connection path:

```mermaid

flowchart LR

  A[IntelliJ IDEA] --> B[Local SSH tunnel]

  B --> C[Bastion host]

  C --> D[Private database endpoint]

```

Проверь:

- DB hostname resolve-ится с bastion host;

- key permissions;

- jump host;

- local port conflict;

- SSH agent;

- database security group;

- tunnel timeout.

---

### SSL

Путь:

```text

Shift+Enter

→ SSH/SSL

→ Use SSL

```

В зависимости от DB:

- CA file;

- client certificate;

- client private key;

- truststore;

- verification mode;

- server hostname verification.

Production default:

```text

verify CA

verify hostname

do not use trust-all

```

> [!danger] Test Connection succeeded ≠ TLS secure

> Connection может работать с disabled certificate verification. Проверяй actual SSL mode и server identity.

---

## Query Console

### Открыть console

Путь:

```text

Select Data Source

→ F4

```

Или:

```text

Right-click Data Source

→ New

→ Query Console / Query File

```

Console создаётся автоматически для нового Data Source.

Query console:

- attached к Data Source;

- знает dialect;

- использует schema metadata;

- создаёт session;

- хранится вне project context;

- находится в:

  `Scratches and Consoles → Database Consoles`.

---

### Query Console vs Query File vs Scratch

| Тип            | Где хранится        | Data Source             | Когда использовать    |
| -------------- | ------------------- | ----------------------- | --------------------- |
| Query Console  | IDE config          | Attached автоматически  | Ad-hoc investigation  |
| Query File     | Project/file system | Можно attach            | Reusable reviewed SQL |
| Scratch File   | IDE scratches       | Можно attach            | Временные заметки     |
| Migration file | Git repository      | Dialect/project context | Schema changes        |
| Runbook SQL    | Git/documentation   | Явно выбрать target     | Controlled operations |

Не оставляй важный recovery SQL только в console — console не является надёжным versioned artifact.

---

### Attach SQL file к Data Source

Если IDEA пишет:

```text

No data sources are configured to run this SQL

```

Путь:

```text

Editor toolbar

→ Data Source selector

→ выбрать Data Source / schema

```

Или intention:

```text

Alt+Enter

→ Attach session / Resolve using Data Source

```

После attach появляются:

- code completion;

- table/column resolution;

- inspections;

- navigation;

- execution.

---

### Выполнение query

```sql

SELECT *

FROM orders

WHERE id = 'ORD-918';

```

Путь:

```text

Caret inside statement

→ Ctrl+Enter

```

Если выделен SQL fragment — выполняется selection.

Если несколько statements и ничего не выделено, поведение зависит от Query Execution settings.

Senior habit:

```text

выделить точный statement

→ проверить active Data Source

→ проверить transaction mode

→ Ctrl+Enter

```

Перед DML:

```sql

SELECT *

FROM orders

WHERE status = 'PENDING'

  AND created_at < now() - interval '7 days';

```

Затем:

```sql

UPDATE orders

SET status = 'EXPIRED'

WHERE status = 'PENDING'

  AND created_at < now() - interval '7 days';

```

Сначала убедиться, что SELECT возвращает ожидаемый set.

---

### Неоднозначность statement selection

Настройки:

```text

Ctrl+Alt+S

→ Tools

→ Database

→ Query Execution

```

Варианты зависят от IDE version:

- execute smallest statement;

- execute largest statement;

- prompt;

- whole script;

- selected text.

Опасность:

```sql

DELETE FROM audit_events;



SELECT *

FROM audit_events;

```

Caret/selection может привести к выполнению не того scope.

Всегда смотри highlighted statement перед execution.

---

### Query parameters

SQL:

```sql

SELECT *

FROM orders

WHERE tenant_id = :tenantId

  AND created_at >= :fromDate;

```

При запуске IDEA запросит values.

Плюсы:

- не править SQL каждый раз;

- меньше accidental quoting mistakes;

- reusable query;

- ближе к prepared statement thinking.

Но это не performance benchmark prepared statement из приложения: session settings, fetch size, pool и plan caching могут отличаться.

---

### Result tabs

По умолчанию новый query может переиспользовать result tab.

Настройка:

```text

Ctrl+Alt+S

→ Tools

→ Database

→ Query Execution

→ Output and Results

→ Open results in new tab

```

Можно дать result tab имя comment-ом:

```sql

-- Orders with stuck payments

SELECT ...

```

Это удобно при сравнении нескольких вариантов query.

---

## Sessions и Services

### Каждая console может создать connection

По умолчанию:

```text

Console A → Session A

Console B → Session B

Data editor → Session C

```

Consequences:

- transaction A не видна B до commit;

- temp table A отсутствует в B;

- `SET search_path` действует только в A;

- advisory lock принадлежит A;

- session variable не переносится;

- connection limit расходуется быстрее.

Проверить sessions:

```text

View

→ Tool Windows

→ Services

```

Там видны:

- Data Sources;

- sessions;

- running queries;

- results;

- transaction state.

---

### Single session mode

Если нужно использовать одну session:

```text

Data Source / console settings

→ Single session mode

```

Когда полезно:

- temporary tables;

- session variables;

- one controlled transaction;

- vendor-specific session state;

- последовательный migration experiment.

Риски:

- одна длинная query блокирует другие actions;

- одна failed transaction ломает следующие commands до rollback;

- shared state между consoles может запутать;

- idle transaction держит locks/snapshot.

---

### Пример session-specific state

Console A:

```sql

BEGIN;



CREATE TEMP TABLE debug_orders AS

SELECT *

FROM orders

WHERE tenant_id = 'tenant-eu';

```

Console B:

```sql

SELECT *

FROM debug_orders;

```

Результат:

```text

relation debug_orders does not exist

```

Потому что temp table принадлежит session A.

---

## Transaction mode

### Tx:Auto

Модель:

```text

edit/execute

→ submit

→ automatic commit

```

После commit rollback через IDEA невозможен.

Использовать:

- read-only queries;

- local disposable DB;

- trivial safe operations;

- когда autocommit семантика нужна явно.

Риск:

```sql

UPDATE orders SET status = 'CANCELLED';

```

Ошибка без `WHERE` будет committed.

---

### Tx:Manual

Модель:

```text

execute/submit

→ transaction remains open

→ inspect

→ Commit or Rollback

```

Использовать:

- investigation;

- DML;

- data editor changes;

- staging;

- controlled production work.

Путь:

```text

Console/Data Editor toolbar

→ Tx

→ Manual

```

Workflow:

```sql

BEGIN;



UPDATE orders

SET status = 'EXPIRED'

WHERE id = 'ORD-918';



SELECT id, status

FROM orders

WHERE id = 'ORD-918';



ROLLBACK;

```

Или через toolbar:

```text

Execute

→ inspect

→ Commit / Rollback

```

> [!warning] Manual transaction тоже опасна

> Пока ты «смотришь результат», transaction может держать row locks, old snapshot, connection и блокировать vacuum/other sessions.

---

### Isolation level

Путь:

```text

Tx dropdown

→ Transaction Isolation

```

Варианты зависят от DB:

- Read Uncommitted;

- Read Committed;

- Repeatable Read;

- Serializable.

IDEA только устанавливает session/transaction setting. Реальная семантика зависит от DBMS.

Например PostgreSQL:

- Read Uncommitted фактически behaves как Read Committed;

- Repeatable Read основан на snapshot isolation;

- Serializable использует SSI;

- long transaction удерживает xmin и мешает cleanup.

---

### Commit, Rollback, Submit

Важно различать data editor operations.

| Действие   | Смысл                                          |
| ---------- | ---------------------------------------------- |
| Local edit | Изменено только значение в grid                |
| Submit     | IDEA отправляет generated DML на DB            |
| Commit     | Transaction фиксируется                        |
| Rollback   | DB transaction откатывается                    |
| Revert     | Отменяет локальное, ещё не submitted изменение |
| Refresh    | Перечитывает data с сервера                    |

В `Tx:Auto` Submit обычно сразу commit-ит.

В `Tx:Manual` Submit отправляет DML, но transaction остаётся открытой.

---

## Data Editor

### Открыть table

```text

Database tree

→ double-click table

```

Или:

```text

Select table

→ F4

```

IDEA выполнит query для загрузки rows.

Будь осторожен с очень большой таблицей: editor использует page size/limit, но сортировка/filter могут отправить дорогой SQL.

---

### Просмотр данных

Возможности:

- filter;

- sort;

- search;

- transpose;

- value editor;

- foreign key navigation;

- aggregate view;

- export;

- compare;

- pin columns;

- hide columns;

- page size.

Пример filter:

```text

status = 'PENDING' AND created_at < now() - interval '7 days'

```

IDEA может встроить filter в generated query.

Всегда проверяй generated SQL/query log при сложном filter.

---

### Изменение cells

```text

Double-click cell

→ edit

→ Ctrl+Enter Submit

```

До Submit modified cells подсвечены.

Перед Submit:

```text

Data editor toolbar

→ Preview Pending Changes

```

IDEA покажет generated DML:

```sql

UPDATE orders

SET status = 'CANCELLED'

WHERE id = 'ORD-918';

```

Это обязательная привычка перед production-like environment.

---

### Добавить, удалить, клонировать row

| Действие        | Shortcut/путь   |
| --------------- | --------------- |
| Add row         | Toolbar Add Row |
| Delete row      | `Alt+Delete`    |
| Clone row       | `Ctrl+D`        |
| Paste CSV       | `Ctrl+V`        |
| Revert selected | `Ctrl+Alt+Z`    |
| Submit          | `Ctrl+Enter`    |

Проблемы:

- generated key;

- trigger side effects;

- default values;

- optimistic version;

- FK constraints;

- audit trigger;

- no primary key;

- view not updatable;

- ambiguous row identity.

---

### Почему table должна иметь primary key

Чтобы обновить одну row, IDEA должна сформировать безопасный `WHERE`.

С PK:

```sql

UPDATE orders

SET status = 'PAID'

WHERE id = 918;

```

Без PK IDE может:

- использовать все columns в `WHERE`;

- считать row non-editable;

- обновить несколько duplicate rows;

- попросить выбрать virtual key.

Production rule: не редактировать grid без надёжного row identifier.

---

### Read-only toggle

В нижнем правом углу Data Editor можно включить read-only.

Это защищает только editing в grid.

Оно не запрещает:

```sql

DELETE FROM orders;

```

в query console.

Реальная read-only защита:

- database role без DML/DDL grants;

- read-only replica;

- network separation;

- `default_transaction_read_only`;

- controlled access.

PostgreSQL session:

```sql

SET default_transaction_read_only = on;

```

Но superuser и некоторые operations могут обходить ограничения; privileges остаются основой.

---

### Value Editor

Полезен для:

- JSON/JSONB;

- XML;

- arrays;

- binary;

- long text;

- timestamps;

- geometry;

- images.

Пример JSON:

```json

{

  "payment": {

    "status": "FAILED",

    "provider": "stripe"

  }

}

```

Не редактируй большой JSON в production grid без:

- backup/original copy;

- JSON validation;

- expected version check;

- transaction;

- exact PK predicate;

- audit.

---

## SQL coding assistance

IDEA знает introspected schema и даёт:

- completion table/column;

- JOIN completion;

- alias suggestions;

- unresolved reference inspection;

- ambiguous column warning;

- type mismatch;

- unused CTE;

- SQL dialect;

- parameter names;

- code formatting;

- navigation to object;

- rename/refactoring where supported.

---

### Expand wildcard

Запрос:

```sql

SELECT o.*

FROM orders o;

```

Intention может развернуть:

```sql

SELECT

    o.id,

    o.tenant_id,

    o.customer_id,

    o.status,

    o.created_at

FROM orders o;

```

Для production/report queries explicit columns лучше:

- стабильный contract;

- меньше network;

- понятнее review;

- меньше breakage при добавлении column;

- index-only scan потенциально возможен.

---

### Navigate SQL → database object

Поставить caret на table:

```sql

SELECT *

FROM orders;

```

Действие:

```text

Ctrl+B

или Ctrl+Click

```

IDEA откроет DDL/database object.

Quick documentation:

```text

Ctrl+Q

```

---

### Find usages database object

Для table/column:

```text

Alt+F7

```

IDEA может найти usages в SQL files, project code и database objects в пределах доступной модели.

Но database dynamic SQL, ORM-generated SQL и external consumers могут быть невидимы.

> [!warning] Find Usages не доказывает безопасность DROP

> Перед удалением column нужны application search, runtime query analysis, BI/ETL consumers, contracts и migration strategy.

---

### Rename/refactor

IDEA может сгенерировать rename DDL и обновить known usages.

Но production rename требует expand-contract:

```text

add new column

→ dual write/backfill

→ migrate readers

→ stop old writes

→ remove old column later

```

Не делай direct rename только потому, что IDE показывает зелёный diff.

---

## Explain Plan и Explain Analyse

### Explain Plan

```text

Caret inside SELECT

→ Explain Plan dropdown

→ Explain Plan

```

Показывает estimated plan:

- scans;

- joins;

- costs;

- estimated rows;

- sort;

- aggregate;

- indexes.

SQL equivalent:

```sql

EXPLAIN

SELECT *

FROM orders

WHERE tenant_id = 'tenant-eu'

ORDER BY created_at DESC

LIMIT 50;

```

---

### Explain Analyse

```text

Explain Plan dropdown

→ Explain Analyse

```

SQL equivalent PostgreSQL:

```sql

EXPLAIN (ANALYZE, BUFFERS)

SELECT *

FROM orders

WHERE tenant_id = 'tenant-eu'

ORDER BY created_at DESC

LIMIT 50;

```

Даёт actual:

- runtime;

- actual rows;

- loops;

- buffer hits/reads;

- planning time;

- execution time.

> [!danger] EXPLAIN ANALYZE выполняет statement

> Для `UPDATE`, `DELETE`, `INSERT`, function call и SELECT с side effects это реальная операция.

Безопасный DML analyse pattern:

```sql

BEGIN;



EXPLAIN (ANALYZE, BUFFERS)

UPDATE orders

SET status = 'EXPIRED'

WHERE status = 'PENDING'

  AND created_at < now() - interval '30 days';



ROLLBACK;

```

Даже с rollback:

- locks удерживаются до rollback;

- triggers выполняются;

- sequences могут не откатиться;

- external side effects function/trigger могут произойти;

- load на DB реальный.

---

### Чтение plan в IDEA

IDEA показывает:

- tree/table;

- plan diagram;

- flame graph;

- node details.

Проверяй:

1. Estimated vs actual rows.

2. Sequential scan vs expected index.

3. Rows removed by filter.

4. Join algorithm.

5. Sort spill.

6. Loops.

7. Buffers/read I/O.

8. Planning vs execution.

9. Parallel workers.

10. Data skew.

IDEA визуализирует plan, но оптимизирует DB planner. Нужно знать vendor semantics.

---

### Production-safe explain

Порядок:

```text

1. Reproduce exact SQL and bind values.

2. Start with EXPLAIN, not ANALYZE.

3. Use read replica if acceptable.

4. Apply statement_timeout.

5. Narrow time window.

6. Check expected rows.

7. Run ANALYZE only with permission.

8. Never paste unreviewed DML.

```

PostgreSQL:

```sql

SET statement_timeout = '10s';



EXPLAIN (ANALYZE, BUFFERS, VERBOSE)

SELECT ...

```

---

## Database diagrams

### Создать diagram

Путь:

```text

Right-click Data Source / schema / tables

→ Diagrams

→ Show Visualization

```

Использовать для:

- понять legacy schema;

- увидеть FK;

- найти central tables;

- обсудить boundaries;

- documentation;

- onboarding.

Можно экспортировать:

- Mermaid `.md`;

- Graphviz `.dot`;

- Draw.io `.drawio`;

- yEd `.graphml`;

- PNG;

- clipboard;

- web editors.

---

### Ограничения diagram

Diagram показывает declared metadata.

Он не показывает полностью:

- application-level relation без FK;

- event-driven relation;

- dynamic table name;

- cross-database consistency;

- logical ownership;

- read/write patterns;

- transaction boundaries;

- hot tables;

- PII;

- retention;

- service ownership.

Не называй ER diagram architecture diagram.

---

## Schema comparison

### Compare Structure

Путь:

```text

Select two schemas/tables/routines

→ Ctrl+D

→ Compare Structure With

```

IDEA показывает Origin и Target и генерирует migration script, чтобы Target соответствовал Origin.

Use cases:

- local vs staging;

- staging vs production;

- expected DDL vs actual;

- schema drift;

- compare two tenant schemas;

- verify migration result.

---

### Перед применением migration script

Checklist:

- Origin/Target не перепутаны;

- target environment правильный;

- destructive operations выделены;

- column type conversion safe;

- table rewrite;

- lock duration;

- index build strategy;

- defaults/NOT NULL;

- FK validation;

- data backfill;

- rollback path;

- application compatibility;

- migration tool state.

> [!danger] Generated SQL не production plan

> IDEA может корректно сгенерировать DDL синтаксически, но не знает traffic, table size, lock budget, replication lag и rolling deployment compatibility.

---

### DDL Data Source

DDL Data Source строится из SQL files без live DB.

Польза:

- schema в Git;

- offline completion;

- compare expected vs live;

- review changes;

- documentation;

- CI-oriented workflow.

Модель:

```mermaid

flowchart LR

  A[Flyway SQL in Git] --> B[DDL Data Source]

  C[Live staging DB] --> D[Live Data Source]

  B --> E[Compare Structure]

  D --> E

  E --> F[Detect drift]

```

---

## SQL Generator

Путь:

```text

Right-click database object

→ SQL Scripts

→ SQL Generator

```

Shortcut:

```text

Ctrl+Alt+G

```

Можно генерировать:

- DDL;

- SELECT;

- INSERT;

- UPDATE;

- DELETE;

- DDL to clipboard;

- DDL to query file;

- files per object/schema.

Use cases:

- получить exact object DDL;

- создать migration draft;

- documentation;

- backup of small object definitions;

- compare vendor-specific DDL.

Не путать generated script с reviewed migration.

---

## Import и Export

### Export rows

В result/data grid:

```text

Select rows

→ Export Data

→ выбрать extractor

```

Форматы:

- CSV;

- TSV;

- JSON;

- XML;

- Markdown;

- SQL Inserts;

- Excel;

- custom extractor.

Пример Markdown extractor полезен для документации.

Security:

- PII;

- production data on laptop;

- clipboard history;

- spreadsheet formulas;

- retention;

- encryption;

- support ticket attachments.

---

### Export DDL

```text

Right-click object

→ SQL Scripts

→ SQL Generator

→ Save to File

```

Для full dump PostgreSQL/MySQL IDEA использует native tools:

```text

pg_dump

mysqldump

```

Проверь path/version native utility.

---

### Import CSV

Путь:

```text

Right-click schema/table

→ Import/Export

→ Import Data from File(s)

```

Или drag CSV в Database tool window.

Проверить mapping:

- header;

- delimiter;

- quote;

- encoding;

- null value;

- date/time format;

- decimal separator;

- target types;

- existing/new table;

- conflict behavior.

Перед production import:

```text

load into staging table

→ validate

→ transform

→ transactional merge

→ verify counts/checksums

```

Не импортировать CSV напрямую в core table без controlled process.

---

## Integration с Spring Boot

### Создать Data Source из application.yml

```yaml

spring:

  datasource:

    url: jdbc:postgresql://localhost:5432/orders

    username: orders

    password: ${DB_PASSWORD}

```

IDEA показывает gutter icon около datasource properties.

Путь:

```text

application.yml gutter datasource icon

→ create/connect Data Source

```

Важно:

- `${DB_PASSWORD}` может отсутствовать в IDE;

- app URL может идти через container hostname;

- Testcontainers URL динамический;

- production secret не надо раскрывать в IDE;

- application pool settings не равны IDEA session.

---

### JDBC URL differences

Application in Docker:

```text

jdbc:postgresql://postgres:5432/orders

```

IDEA on host:

```text

jdbc:postgresql://localhost:5432/orders

```

`postgres` resolve-ится внутри Docker network, но не обязательно на host.

Kubernetes:

```text

jdbc:postgresql://orders-db.database.svc.cluster.local:5432/orders

```

IDEA требует:

- port-forward;

- VPN;

- bastion/SSH;

- cloud proxy;

- private DNS.

---

### Spring/JPA navigation

IDEA связывает:

```java

@Entity

@Table(name = "orders", schema = "orders")

class OrderEntity {



    @Column(name = "created_at")

    Instant createdAt;

}

```

с database metadata.

Проверяет:

- table exists;

- column exists;

- type compatibility;

- schema;

- relation mapping;

- query language references;

- JPQL/HQL.

Навигация:

```text

Ctrl+B / Ctrl+Click

```

между mapping и database object, если Data Source correctly configured.

---

### Generate JPA entities from DB

Путь:

```text

Database tool window

→ right-click Data Source

→ Create JPA Entities from DB

```

Или:

```text

Persistence tool window

→ JPA

→ New

→ JPA Entities from DB

```

Полезно:

- legacy schema;

- prototype;

- initial mapping;

- compare existing entity.

Но generated entity не является domain model.

Нужно вручную проверить:

- aggregate boundaries;

- equals/hashCode;

- mutability;

- lazy/eager;

- collection ownership;

- cascade;

- naming;

- embeddables/value objects;

- business invariants;

- API exposure.

---

### Hibernate SQL vs IDEA SQL

Hibernate может генерировать:

```sql

select

    o1_0.id,

    o1_0.status

from orders o1_0

where o1_0.tenant_id=?

```

Чтобы анализировать в IDEA:

1. Скопировать SQL.

2. Подставить realistic bind values.

3. Attach correct Data Source.

4. Проверить exact schema/search_path.

5. Выполнить EXPLAIN.

6. Сравнить с application metrics/trace.

Но IDEA session отличается:

- prepared statements;

- transaction isolation;

- role;

- session settings;

- pool;

- fetch size;

- network path;

- parameter type inference;

- plan cache.

---

## Flyway и Liquibase

### Production schema source of truth

Лучший default:

```text

Git migration files

→ CI validation

→ deployment pipeline

→ database

```

Не:

```text

IDEA Modify Table

→ click OK in production

```

IDEA полезна для:

- author migration;

- SQL completion;

- inspect current schema;

- generate DDL draft;

- compare after migration;

- navigate Flyway history;

- validate syntax.

---

### Flyway workflow

```text

Create V2026.07.04.001__add_order_external_id.sql

→ write additive DDL

→ run integration test with Testcontainers

→ inspect schema in IDEA

→ compare expected/live

→ commit to Git

```

Example:

```sql

ALTER TABLE orders

    ADD COLUMN external_id varchar(100);



CREATE UNIQUE INDEX CONCURRENTLY ux_orders_external_id

    ON orders (external_id)

    WHERE external_id IS NOT NULL;

```

Vendor-specific constraint: `CREATE INDEX CONCURRENTLY` PostgreSQL cannot run inside a transaction block.

---

### Schema drift

Symptoms:

- JPA validation fails;

- column exists locally but not staging;

- IDE completion differs by developer;

- migration history says applied, object absent;

- manual production hotfix not in Git.

Investigation:

```text

DDL Data Source from migrations

vs

Live Data Source

→ Compare Structure

```

Fix:

- create reconciliation migration;

- do not edit old applied migration;

- record manual emergency change;

- remove unauthorized direct DDL access;

- verify all environments.

---

## Query history and audit

IDEA stores query history/logs locally, but это не centralized audit.

Проверить executed queries:

```text

Database Console / Services

→ Query Log

```

Полезно:

- найти ранее выполненный query;

- восстановить investigation;

- увидеть duration/errors;

- проверить accidental execution.

Не полагайся на local history для compliance.

Database-side audit нужен отдельно:

- PostgreSQL logs/pgaudit;

- MySQL audit;

- Oracle audit;

- cloud audit logs;

- proxy audit.

---

## Database navigation для production debugging

Сценарий:

> API возвращает `404`, но пользователь уверен, что order существует.

Путь:

1. В trace/log найти:

   - `order.id`;

   - tenant;

   - environment;

   - DB cluster;

   - transaction time.

2. Выбрать правильный Data Source.

3. Убедиться в красном/жёлтом environment label.

4. Открыть read-only console.

5. Выполнить exact query.

```sql

SELECT

    id,

    tenant_id,

    status,

    deleted_at,

    version,

    created_at,

    updated_at

FROM orders

WHERE id = 'ORD-918';

```

6. Проверить tenant condition.

```sql

SELECT *

FROM orders

WHERE id = 'ORD-918'

  AND tenant_id = 'tenant-eu';

```

7. Проверить soft-delete/filter.

```sql

SELECT *

FROM orders

WHERE id = 'ORD-918'

  AND deleted_at IS NULL;

```

8. Проверить replica lag/cluster.

9. Сравнить с app datasource URL.

10. Не изменять данные, пока root cause не подтверждён.

---

## Полный user journey: от Spring exception до SQL plan

Симптом:

```text

GET /orders?customerId=CUS-42

p95 = 4.8s

```

### 1. Найти SQL

Из trace/log/Hibernate:

```sql

SELECT o.*

FROM orders o

WHERE o.customer_id = ?

ORDER BY o.created_at DESC

LIMIT ?;

```

### 2. Подключить правильную DB

```text

Database

→ staging read-only

→ red/yellow color check

```

### 3. Открыть console

```text

Select Data Source

→ F4

```

### 4. Подставить realistic values

```sql

SELECT o.*

FROM orders o

WHERE o.customer_id = 'CUS-42'

ORDER BY o.created_at DESC

LIMIT 50;

```

### 5. Проверить row count/selectivity

```sql

SELECT count(*)

FROM orders

WHERE customer_id = 'CUS-42';

```

### 6. Explain Plan

```text

Explain Plan

```

### 7. Explain Analyse при разрешении

```sql

SET statement_timeout = '10s';



EXPLAIN (ANALYZE, BUFFERS)

SELECT ...

```

### 8. Диагноз

Plan:

```text

Seq Scan on orders

Rows Removed by Filter: 8,900,000

Sort

```

### 9. Проверить indexes

Database tree:

```text

orders

→ indexes

```

И query:

```sql

SELECT indexname, indexdef

FROM pg_indexes

WHERE schemaname = 'orders'

  AND tablename = 'orders';

```

### 10. Candidate

```sql

CREATE INDEX CONCURRENTLY idx_orders_customer_created

    ON orders (customer_id, created_at DESC);

```

### 11. Не применять вручную

Создать Flyway migration, проверить:

- size;

- build duration;

- disk;

- replication lag;

- deployment compatibility;

- duplicate index;

- rollback.

---

## Production safety model

```mermaid

flowchart TD

  A[Need production DB access] --> B{Can read replica answer?}

  B -->|Yes| C[Use read replica read-only role]

  B -->|No| D[Use primary read-only role]



  C --> E[Red Data Source color]

  D --> E



  E --> F[SSH/VPN + SSL]

  F --> G[Statement timeout]

  G --> H[Tx Manual]

  H --> I[Exact SELECT first]

  I --> J{Need mutation?}



  J -->|No| K[Export minimal safe result]

  J -->|Yes| L[Runbook + approval + backup]

  L --> M[Migration or controlled script]

```

---

### Production checklist

Перед query:

- правильный environment;

- правильный cluster/region;

- primary vs replica;

- правильный role;

- read-only credentials;

- current schema;

- tenant;

- statement timeout;

- transaction mode;

- no broad selection;

- no sensitive export.

Перед DML:

- ticket/approval;

- exact affected rows;

- `SELECT` with same predicate;

- backup/rollback;

- manual transaction;

- lock timeout;

- batch size;

- replication impact;

- audit;

- validation query;

- no application race.

Перед DDL:

- migration file;

- compatibility;

- table size;

- lock behavior;

- rewrite risk;

- index build mode;

- disk;

- replicas;

- rollback;

- canary/staging validation.

---

## Connection troubleshooting

### `Connection refused`

Проверить:

```text

host

port

DB process

Docker port mapping

Kubernetes port-forward

firewall/security group

VPN

```

CLI:

```bash

nc -vz localhost 5432

```

---

### Timeout

Возможные уровни:

- DNS;

- network route;

- SSH tunnel;

- firewall;

- TLS handshake;

- database connection limit;

- authentication backend;

- server overload.

Не увеличивай timeout до диагностики.

---

### Authentication failed

Проверить:

- username;

- password;

- database;

- auth method;

- role expiration;

- secret rotation;

- pg_hba.conf;

- cloud IAM token lifetime;

- client certificate;

- correct environment.

---

### SSL error

Проверить:

- CA;

- hostname;

- certificate expiration;

- client key;

- truststore;

- SNI;

- TLS version;

- SSL mode.

---

### Missing objects

Проверить:

```text

Ctrl+F5 refresh

selected schemas

object filter

permissions

current database

search_path

case sensitivity

temporary object/session

migration applied

```

---

### Query hangs

Порядок:

1. Cancel statement in IDEA.

2. Проверить transaction state.

3. Посмотреть active query/locks в отдельной read-only session.

4. Не закрывать IDE без понимания server-side state.

5. При необходимости terminate backend через authorized runbook.

PostgreSQL:

```sql

SELECT

    pid,

    usename,

    application_name,

    state,

    wait_event_type,

    wait_event,

    query_start,

    query

FROM pg_stat_activity

WHERE state <> 'idle'

ORDER BY query_start;

```

Blocking:

```sql

SELECT

    blocked.pid AS blocked_pid,

    blocking.pid AS blocking_pid,

    blocked.query AS blocked_query,

    blocking.query AS blocking_query

FROM pg_stat_activity blocked

JOIN pg_locks blocked_locks

  ON blocked_locks.pid = blocked.pid

JOIN pg_locks blocking_locks

  ON blocking_locks.locktype = blocked_locks.locktype

 AND blocking_locks.database IS NOT DISTINCT FROM blocked_locks.database

 AND blocking_locks.relation IS NOT DISTINCT FROM blocked_locks.relation

 AND blocking_locks.page IS NOT DISTINCT FROM blocked_locks.page

 AND blocking_locks.tuple IS NOT DISTINCT FROM blocked_locks.tuple

 AND blocking_locks.virtualxid IS NOT DISTINCT FROM blocked_locks.virtualxid

 AND blocking_locks.transactionid IS NOT DISTINCT FROM blocked_locks.transactionid

 AND blocking_locks.classid IS NOT DISTINCT FROM blocked_locks.classid

 AND blocking_locks.objid IS NOT DISTINCT FROM blocked_locks.objid

 AND blocking_locks.objsubid IS NOT DISTINCT FROM blocked_locks.objsubid

 AND blocking_locks.pid <> blocked_locks.pid

JOIN pg_stat_activity blocking

  ON blocking.pid = blocking_locks.pid

WHERE NOT blocked_locks.granted

  AND blocking_locks.granted;

```

---

## Oracle PL/SQL debugger

IntelliJ database debugger поддерживает Oracle PL/SQL.

Возможности:

- breakpoints;

- step into/over/out;

- variables;

- watches;

- evaluate;

- routine debug;

- trigger debug.

Для других DBMS availability differs; не предполагай, что stored procedure debugger универсален.

> [!warning] Database procedure debugging требует privileges

> Не выдавай debug/admin privileges production developer user без необходимости.

---

## Production case

### Симптом

После ручной проверки в IntelliJ IDEA у 14 production orders неожиданно изменился статус с `PENDING` на `CANCELLED`.

Инженер утверждал, что только «посмотрел таблицу».

### Исходная конфигурация

```text

Data Source name: orders

Color: none

User: orders_app

Environment: production

Tx mode: Auto

```

В Data Editor инженер:

1. отфильтровал orders;

2. случайно вставил `CANCELLED` сразу в несколько selected cells;

3. нажал `Ctrl+Enter`, думая, что запускает filter;

4. IDE generated и committed UPDATE statements.

### Почему защита не сработала

- application DB user имел UPDATE;

- Data Source не был помечен production;

- одинаковое имя local/prod;

- Tx:Auto;

- read-only toggle не включён;

- DML preview не проверен;

- direct production access без bastion approval;

- database audit не alert-ил unusual client mutation.

### Investigation

Query audit:

```sql

SELECT

    event_time,

    user_name,

    application_name,

    statement

FROM database_audit

WHERE event_time >= now() - interval '1 hour'

  AND statement ILIKE 'update orders%';

```

Connection identified by:

```text

application_name = IntelliJ IDEA

user = orders_app

client_addr = developer VPN

```

IDE query history подтвердил generated DML.

### Fix

1. Restored statuses from immutable event history.

2. Created production read-only role.

3. Removed app credentials from developer password store.

4. Renamed Data Sources:

   - `LOCAL orders`;

   - `STAGING orders`;

   - `PROD orders READ ONLY`.

5. Assigned red production color.

6. Default production Tx mode → Manual.

7. Enabled startup session settings:

   ```sql

   SET statement_timeout = '15s';

   SET lock_timeout = '2s';

   SET default_transaction_read_only = on;

   SET application_name = 'intellij-prod-readonly';

   ```

8. Mutations moved to approved scripts/migrations.

9. Added DB audit alert for DML from interactive clients.

10. Added runbook and quarterly access review.

### Senior conclusion

Root cause был не «ошибка IntelliJ», а failure of access design. UI confirmation и цвет — weak controls. Database role и controlled change process — strong controls.

---

## Что упускают на Middle, но обязаны знать на Senior

1. Data Source — configuration, console — client, session — real connection. Это разные сущности.

2. Каждая console может создать отдельную session и transaction.

3. Schema tree — introspection cache, не источник истины в реальном времени.

4. Data Editor read-only не запрещает DML через console.

5. `Tx:Auto` может мгновенно commit-ить ошибочное изменение.

6. `Tx:Manual` может долго держать locks и old snapshots.

7. `EXPLAIN ANALYZE` реально выполняет query/DML.

8. GUI-generated migration SQL не учитывает operational impact.

9. Production Data Source должен использовать DB-level least privilege, а не только визуальные настройки.

10. Query из IDE влияет на pool limits, CPU, I/O, cache, locks и replicas.

11. Export production rows — data governance event.

12. JPA-generated SQL в app может иметь другой plan из-за bind types, role, session settings и prepared statements.

13. Console history не заменяет database audit.

14. Cancel в client не всегда гарантирует немедленное завершение server work.

15. Direct DDL через IDE создаёт drift от Flyway/Liquibase source of truth.

---

## Типичные ошибки и антипаттерны

### 1. Один Data Source на все окружения

Плохо:

```text

orders-db

```

Лучше:

```text

LOCAL orders

STAGING orders

PROD orders READ ONLY

```

---

### 2. Production app user в IDEA

Плохо:

```text

username=orders_app

```

Лучше:

```text

username=developer_readonly

```

---

### 3. Tx:Auto для DML

Плохо:

```sql

DELETE FROM sessions

WHERE expires_at < now();

```

с автоматическим commit.

Лучше:

```sql

BEGIN;



SELECT count(*)

FROM sessions

WHERE expires_at < now();



DELETE FROM sessions

WHERE expires_at < now();



-- validate

ROLLBACK;

```

Затем approved batch script.

---

### 4. Refresh не сделал

IDEA показывает удалённый column и подсвечивает корректный SQL как ошибку.

Fix:

```text

Ctrl+F5

```

---

### 5. Все schemas introspected

Результат:

- медленный completion;

- много metadata traffic;

- noisy tree;

- IDE memory pressure.

Выбрать только нужные schemas.

---

### 6. `EXPLAIN ANALYZE UPDATE` в production

Плохо:

```sql

EXPLAIN ANALYZE

UPDATE accounts

SET balance = 0;

```

Это реально выполнит UPDATE.

---

### 7. Grid edit без PK

IDE может использовать unsafe predicate или считать row non-unique.

Не редактировать такие данные через grid.

---

### 8. Schema change через Modify Table

Плохо:

```text

Modify Table

→ add column

→ OK on production

```

Лучше:

```text

Flyway migration

→ review

→ test

→ pipeline

```

---

### 9. Password в project files

Не хранить production password в:

- `.idea` committed files;

- `application.yml`;

- SQL script;

- notes;

- screenshots;

- shared console.

Использовать secure credential storage/SSO/short-lived token.

---

### 10. Export всей production table

Плохо:

```text

Export 10 million customers to CSV

```

Риски:

- PII leak;

- client memory/disk;

- DB load;

- network;

- unmanaged copy.

Экспортировать минимальный sanitized dataset.

---

## Практика руками

1. Создай PostgreSQL Data Source и скачай driver. Проверяемый результат: Test Connection successful.

2. Выбери только одну schema для introspection и сравни скорость tree до/после.

3. Создай две query consoles и проверь, что у них разные backend sessions:

   ```sql

   SELECT pg_backend_pid();

   ```

4. Включи Single session mode и повтори.

5. В Console A создай temp table и проверь visibility в Console B.

6. Переключи `Tx:Manual`, сделай UPDATE, проверь из второй session до commit и после commit.

7. Сделай UPDATE и Rollback. Проверяемый результат: data не изменилась.

8. Измени cell в Data Editor, открой Preview Pending Changes и изучи generated DML.

9. Включи table read-only и убедись, что query console всё ещё потенциально может выполнить DML.

10. Создай database read-only role и проверь, что UPDATE запрещён на server level.

11. Назначь разные цвета local/staging/prod Data Sources.

12. Выполни `EXPLAIN` и `EXPLAIN ANALYZE` для indexed/non-indexed query.

13. Открой plan diagram и flame graph.

14. Создай database diagram для 5 связанных tables и экспортируй в Mermaid.

15. Сравни две schemas через `Ctrl+D`.

16. Сгенерируй DDL table через SQL Generator.

17. Экспортируй query result в CSV, JSON, Markdown и SQL Inserts.

18. Импортируй CSV в staging table и проверь type mappings.

19. Создай Data Source через gutter icon в Spring `application.yml`.

20. Сгенерируй JPA entity from DB и проведи manual design review generated mapping.

21. Подними PostgreSQL в Testcontainers, подключи IDEA к exposed port и исследуй schema.

22. Настрой SSH tunnel к test database.

23. Включи SSL verification и намеренно используй неправильный CA.

24. Создай Flyway migration, примени и обнови schema tree через `Ctrl+F5`.

25. Сравни DDL Data Source из migrations с live database.

---

## Interview questions

1. Что такое Data Source в IntelliJ IDEA?

2. Чем Data Source отличается от database session?

3. Почему две query consoles могут видеть разное состояние?

4. Чем Query Console отличается от Query File?

5. Что такое introspection?

6. Чем `Tx:Auto` отличается от `Tx:Manual`?

7. Почему Data Editor read-only не является полной защитой?

8. Чем `EXPLAIN` отличается от `EXPLAIN ANALYZE`?

9. Как безопасно работать с production DB из IDEA?

10. Почему schema changes должны идти через Flyway/Liquibase, а не Modify Table?

---

## 50 follow-up questions

1. Где хранятся query consoles?

2. Входят ли consoles в project context?

3. Почему каждая console создаёт connection?

4. Что такое Single session mode?

5. Как проверить backend session ID?

6. Что хранится в Data Source configuration?

7. Как выбрать schemas для introspection?

8. Почему introspection может быть дорогой?

9. Что делает `Ctrl+F5`?

10. Чем refresh metadata отличается от rerun query?

11. Что такое object filter?

12. Как присвоить Data Source цвет?

13. Почему цвет не заменяет privileges?

14. Как настроить SSH tunnel?

15. Где resolve-ится database hostname при SSH tunnel?

16. Какие SSL modes безопасны?

17. Почему trust-all опасен?

18. Что выполняется при `Ctrl+Enter`?

19. Как IDEA определяет current SQL statement?

20. Почему selection перед execution важен?

21. Что такое query parameters?

22. Как открыть отдельный result tab?

23. Что делает Tx:Auto?

24. Что делает Tx:Manual?

25. Чем Submit отличается от Commit?

26. Чем Revert отличается от Rollback?

27. Может ли idle manual transaction блокировать vacuum?

28. Как выбрать isolation level?

29. Почему isolation semantics зависят от DBMS?

30. Как IDEA обновляет row без PK?

31. Что такое virtual key?

32. Зачем Preview Pending Changes?

33. Почему `EXPLAIN ANALYZE` опасен для DML?

34. Что показывает estimated vs actual rows?

35. Как открыть plan diagram?

36. Чем ER diagram отличается от architecture diagram?

37. Что такое DDL Data Source?

38. Как обнаружить schema drift?

39. Что генерирует Compare Structure?

40. Почему generated migration script надо review-ить?

41. Какие export formats поддерживаются?

42. Чем data extractor отличается от dump?

43. Когда нужен `pg_dump`, а не CSV export?

44. Какие риски production data export?

45. Как IDEA связывает JPA entity и table?

46. Почему generated JPA entity не является domain model?

47. Как анализировать Hibernate SQL в IDEA?

48. Почему plan в IDEA может отличаться от application plan?

49. Как расследовать зависший query?

50. Какие strong controls защищают production лучше UI settings?

---

## Шпаргалка на 30 секунд

- `Data Source` = connection profile; `Session` = реальное DB connection.

- Каждая query console обычно создаёт отдельную session.

- `F4` на Data Source → query console.

- `Ctrl+Enter` → выполнить selected/current statement.

- `Shift+Enter` → Data Sources and Drivers.

- `Ctrl+F5` → refresh introspection.

- `Tx:Manual` для controlled DML; следить за locks.

- Data Editor read-only не блокирует query console.

- Production: отдельный read-only role + красный цвет + timeout + SSH/SSL.

- `EXPLAIN` планирует; `EXPLAIN ANALYZE` реально выполняет.

- Preview Pending Changes перед grid submit.

- Schema diff генерирует SQL, но не знает operational risk.

- DDL/DML production — через Flyway/Liquibase/runbook.

- Query console не заменяет versioned SQL file.

- Export production data — security/compliance операция.

---

## Что почитать дальше

1. [IntelliJ IDEA — Database Tools and SQL](https://www.jetbrains.com/help/idea/relational-databases.html) — overview plugin и supported database workflow.

2. [IntelliJ IDEA — Quick start with database functionality](https://www.jetbrains.com/help/idea/quick-start-with-database-functionality.html) — первый Data Source, console и query execution.

3. [IntelliJ IDEA — Data Sources and Drivers](https://www.jetbrains.com/help/idea/data-sources-and-drivers-dialog.html) — connection, schemas, transaction control, SSH/SSL и driver settings.

4. [IntelliJ IDEA — Database tool window](https://www.jetbrains.com/help/idea/database-tool-window.html) — tree, introspection, filtering, colors и navigation.

5. [IntelliJ IDEA — Query consoles](https://www.jetbrains.com/help/idea/query-consoles.html) — console storage, sessions и Single session mode.

6. [IntelliJ IDEA — Run queries](https://www.jetbrains.com/help/idea/run-a-query.html) — execution scope, console и shortcuts.

7. [IntelliJ IDEA — Query execution plan](https://www.jetbrains.com/help/idea/query-execution-plan.html) — Explain Plan и Explain Analyse.

8. [IntelliJ IDEA — Data editor and viewer](https://www.jetbrains.com/help/idea/data-editor-and-viewer.html) — grid, editing, filtering и transaction behavior.

9. [IntelliJ IDEA — Submit changes](https://www.jetbrains.com/help/idea/submitting-and-reverting-changes.html) — Submit, Commit, Rollback и DML preview.

10. [IntelliJ IDEA — Database diagrams](https://www.jetbrains.com/help/idea/creating-diagrams.html) — ER visualization и Mermaid/Draw.io export.

11. [IntelliJ IDEA — Schema comparison and migration](https://www.jetbrains.com/help/idea/schema-comparison-and-migration.html) — structure diff и migration script preview.

12. [IntelliJ IDEA — Import](https://www.jetbrains.com/help/idea/import-data.html) — CSV/tabular import и mappings.

13. [IntelliJ IDEA — Export](https://www.jetbrains.com/help/idea/export-data.html) — extractors, DDL export и native dumps.

14. [IntelliJ IDEA — Configure SSH and SSL](https://www.jetbrains.com/help/idea/configuring-ssh-and-ssl.html) — bastion, private DB и certificate settings.

15. [IntelliJ IDEA — Persistence tool window](https://www.jetbrains.com/help/idea/persistence-tool-window.html) — JPA integration и entities from DB.

16. [IntelliJ IDEA — Flyway](https://www.jetbrains.com/help/idea/flyway.html) — migration support.

---

## Недостающие смежные темы

- [[13_IntelliJ_Tooling_Debug/IntelliJ Debugging Master Map|IntelliJ IDEA Master Map]] — общая карта IDE: navigation, debugger, profiler, inspections и database tools.

- [[07_Databases/Database Master Map|Database Master Map]] — data model, transactions, indexing, locking, replication и operations.

- PostgreSQL Master Map — PostgreSQL-specific sessions, catalogs, MVCC и diagnostics.

- SQL Query Optimization — selectivity, join order, cardinality estimates и query rewriting.

- [[07_Databases/EXPLAIN ANALYZE|EXPLAIN ANALYZE]] — глубокое чтение plans, buffers, loops, spills и misestimates.

- Indexes Deep Dive — B-tree, composite indexes, partial indexes, covering и write cost.

- Spring Data JPA — repositories, query generation, projections и transaction boundaries.

- Hibernate Deep Dive — persistence context, flush, N+1, batching и generated SQL.

- [[06_Spring_Enterprise/Spring Transactions|Spring Transactions]] — propagation, isolation, rollback и connection binding.

- [[07_Databases/Flyway Liquibase|Flyway Liquibase]] — migration lifecycle, checksums, expand-contract и rollback strategy.

- [[06_Spring_Enterprise/Testcontainers|Testcontainers]] — disposable database для integration tests и schema verification.

- Database Production Debugging — locks, slow queries, connection pools, replication lag и incidents.

- Database Security — least privilege, TLS, audit, secrets и access review.
