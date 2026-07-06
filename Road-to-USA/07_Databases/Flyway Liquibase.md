---
type: skill
area: Databases
level: senior
status: strong
current_score: 5
target_score: 5
priority: P2
review: 2026-07-03
tags:
  - senior
  - java-backend
  - databases
related:
---

# Flyway Liquibase

## TL;DR

Flyway и Liquibase решают одну production-проблему: схема базы должна изменяться версионируемо, воспроизводимо и одинаково во всех окружениях, а не руками через SQL в проде.

Flyway проще: версия + SQL-скрипты + checksum + таблица истории. Liquibase мощнее: changelog, changeset, rollback, preconditions, contexts/labels, разные форматы и более сильный governance.

На Senior-уровне главный вопрос не «как подключить зависимость», а как провести миграцию без downtime, без lock-ов на полтаблицы, без расхождения dev/stage/prod и без ситуации, где приложение новой версии несовместимо со старой схемой.

---

## Mental model

Представь не «скрипты для базы», а железнодорожные стрелки на живой станции.

База — это станция, через которую постоянно идут поезда: запросы пользователей, batch jobs, consumers, аналитика. Миграция — это изменение рельсов прямо во время движения. Нельзя просто разобрать путь и потом надеяться, что поезда подождут.

Flyway — это диспетчер с журналом приказов: `V001`, `V002`, `V003`. Каждый приказ выполняется один раз, а в журнал записывается версия, checksum, время и результат. Если приказ уже выполнен, его нельзя незаметно переписать.

Liquibase — это более формальная система управления изменениями: каждый приказ — `changeset` с автором, id, условиями применения, rollback-планом и фильтрами окружений.

Где метафора ломается так же, как реальный production:

- если переписал уже выполненную миграцию, это как поменять подписанный приказ задним числом — checksum не совпадёт;

- если миграция держит `ACCESS EXCLUSIVE LOCK`, это как закрыть главный путь станции — приложение может лечь без единой ошибки в коде;

- если приложение требует колонку, которой ещё нет, новая версия не стартует или падает на первом запросе;

- если удалил колонку до того, как старые pod-ы перестали её читать, rolling deploy превратится в инцидент;

- если rollback — это только `git revert`, база всё равно осталась изменённой.

> [!warning] Главное правило

> Database migration — часть deployment strategy, а не просто папка `db/migration` в проекте.

---

## Как это работает внутри

### Общая идея

Оба инструмента хранят историю применённых изменений в служебной таблице внутри самой базы.

| Инструмент | Таблица истории                               | Базовая единица | Основной стиль              |
| ---------- | --------------------------------------------- | --------------- | --------------------------- |
| Flyway     | `flyway_schema_history`                       | migration file  | Versioned SQL migrations    |
| Liquibase  | `DATABASECHANGELOG` + `DATABASECHANGELOGLOCK` | changeset       | Changelog-driven migrations |

На старте приложения, в CI/CD job или вручную через CLI инструмент делает примерно одно и то же:

1. Подключается к базе.

2. Берёт lock, чтобы две миграции не шли параллельно.

3. Читает таблицу истории.

4. Сравнивает историю с файлами миграций в репозитории.

5. Проверяет checksum уже применённых изменений.

6. Находит pending changes.

7. Выполняет их в правильном порядке.

8. Записывает результат в историю.

9. Отпускает lock.

```mermaid

flowchart TD

  A[Start migration] --> B[Connect to database]

  B --> C[Acquire migration lock]

  C --> D[Read migration history table]

  D --> E[Scan migration files]

  E --> F[Validate checksums]

  F --> G{Pending changes?}

  G -- no --> H[Exit successfully]

  G -- yes --> I[Apply changes in order]

  I --> J[Write history row]

  J --> K[Release lock]

  K --> H

```

> [!info] Важная граница

> Миграция не знает бизнес-смысл приложения. Она знает только состояние схемы и историю изменений. Совместимость старого и нового кода — ответственность инженера.

---

### Flyway: как работает

Flyway обычно живёт в `src/main/resources/db/migration` и применяет файлы по имени.

Классические имена:

```text

V1__init_schema.sql

V2__add_user_email.sql

V3__create_order_table.sql

R__refresh_active_users_view.sql

```

| Тип миграции | Пример               | Когда выполняется                            | Для чего                         |
| ------------ | -------------------- | -------------------------------------------- | -------------------------------- |
| Versioned    | `V2__add_email.sql`  | Один раз                                     | Изменение схемы или данных       |
| Repeatable   | `R__create_view.sql` | Каждый раз при изменении checksum            | Views, functions, reference data |
| Baseline     | `B5__baseline.sql`   | Для новых окружений после baseline           | Быстро поднять большую схему     |
| Undo         | `U2__add_email.sql`  | Через undo, в платных/ограниченных сценариях | Откат versioned migration        |

Flyway хранит применённые миграции в `flyway_schema_history`. Для каждой миграции фиксируются version, description, type, script, checksum, installed_on, execution_time, success.

Минимальный пример:

```sql

-- src/main/resources/db/migration/V1__create_users.sql

CREATE TABLE users (

    id BIGSERIAL PRIMARY KEY,

    email TEXT NOT NULL UNIQUE,

    created_at TIMESTAMPTZ NOT NULL DEFAULT now()

);

```

```sql

-- src/main/resources/db/migration/V2__add_user_status.sql

ALTER TABLE users ADD COLUMN status TEXT NOT NULL DEFAULT 'ACTIVE';

```

Команды:

| Команда    | Что делает                                    | Senior-нюанс                                   |
| ---------- | --------------------------------------------- | ---------------------------------------------- |
| `migrate`  | Применяет pending migrations                  | Не должен быть «сюрпризом» внутри старта pod-а |
| `validate` | Проверяет историю и checksum                  | Обязателен в CI перед rollout                  |
| `info`     | Показывает applied/pending/failed             | Полезен для диагностики окружения              |
| `repair`   | Чинит metadata/checksum после ручного решения | Не лечит плохую миграцию автоматически         |
| `baseline` | Помечает существующую БД как стартовую точку  | Используется для legacy DB                     |
| `clean`    | Удаляет объекты схемы                         | В production должен быть запрещён              |

> [!danger] Senior warning

> `flyway repair` — не «починить миграции». Это изменение истории Flyway. Его используют только после понятного root cause и ручной проверки состояния базы.

---

### Liquibase: как работает

Liquibase работает через changelog. Changelog содержит changesets. Changeset идентифицируется не только `id`, а комбинацией `id + author + file path`.

Пример YAML changelog:

```yaml

# src/main/resources/db/changelog/db.changelog-master.yaml

databaseChangeLog:

  - changeSet:

      id: 001-create-users

      author: max

      changes:

        - createTable:

            tableName: users

            columns:

              - column:

                  name: id

                  type: BIGSERIAL

                  constraints:

                    primaryKey: true

                    nullable: false

              - column:

                  name: email

                  type: TEXT

                  constraints:

                    nullable: false

              - column:

                  name: created_at

                  type: TIMESTAMPTZ

                  defaultValueComputed: now()

                  constraints:

                    nullable: false

      rollback:

        - dropTable:

            tableName: users

```

Пример formatted SQL:

```sql

--liquibase formatted sql



--changeset max:002-add-user-status

ALTER TABLE users ADD COLUMN status TEXT NOT NULL DEFAULT 'ACTIVE';

--rollback ALTER TABLE users DROP COLUMN status;

```

Liquibase хранит историю в `DATABASECHANGELOG`, а lock — в `DATABASECHANGELOGLOCK`.

| Концепт       | Что означает                       | Senior-нюанс                                                        |
| ------------- | ---------------------------------- | ------------------------------------------------------------------- |
| Changelog     | Файл или дерево файлов изменений   | Лучше дробить по модулям/релизам, а не держать один гигантский файл |
| Changeset     | Атомарная единица изменения        | ID не задаёт порядок сам по себе; порядок задаёт changelog          |
| Checksum      | Контроль неизменности changeset    | Изменение уже применённого changeset ломает validate                |
| Preconditions | Условия выполнения                 | Нужны для safety checks на legacy/разных окружениях                 |
| Contexts      | Фильтр по окружению/сценарию       | Например `test`, `dev`, `seed`                                      |
| Labels        | Более гибкая фильтрация changesets | Удобно для feature/release governance                               |
| Rollback      | Инструкция обратного изменения     | Не всегда автоматическая, особенно для SQL                          |

> [!tip] Практический выбор

> Если команда пишет миграции руками на SQL и хочет минимум магии — чаще Flyway. Если нужны rollback policies, audit, preconditions, governance и сложные multi-team changelog-и — чаще Liquibase.

---

### Spring Boot integration

Spring Boot умеет автоматически запускать Flyway или Liquibase при старте приложения, если соответствующая зависимость есть в classpath.

Maven для Flyway:

```xml

<dependency>

    <groupId>org.flywaydb</groupId>

    <artifactId>flyway-core</artifactId>

</dependency>

<dependency>

    <groupId>org.flywaydb</groupId>

    <artifactId>flyway-database-postgresql</artifactId>

</dependency>

```

Maven для Liquibase:

```xml

<dependency>

    <groupId>org.liquibase</groupId>

    <artifactId>liquibase-core</artifactId>

</dependency>

```

Конфигурация Flyway:

```yaml

spring:

  flyway:

    enabled: true

    locations: classpath:db/migration

    baseline-on-migrate: false

    clean-disabled: true

```

Конфигурация Liquibase:

```yaml

spring:

  liquibase:

    enabled: true

    change-log: classpath:db/changelog/db.changelog-master.yaml

    contexts: prod

```

На Senior-уровне важнее решить, где запускать миграции:

| Где запускать            | Плюсы                             | Минусы                                                               | Когда уместно                           |
| ------------------------ | --------------------------------- | -------------------------------------------------------------------- | --------------------------------------- |
| При старте приложения    | Просто, удобно локально           | Каждый pod потенциально пытается мигрировать; startup зависит от DDL | Small/medium сервисы, dev/test          |
| Отдельной CI/CD job      | Контроль, audit, один исполнитель | Нужна дисциплина pipeline                                            | Production default для серьёзных систем |
| Kubernetes initContainer | Привязано к deploy                | Может блокировать rollout, сложнее rollback                          | Иногда для внутренних сервисов          |
| DBA/manual window        | Максимальный контроль             | Медленно, риск drift между кодом и БД                                | Критичные legacy/regulated DB           |

> [!success] Хорошая production-практика

> В production миграции чаще запускаются отдельным pipeline step до rollout приложения, а не каждым pod-ом при старте.

---

### Flyway vs Liquibase

| Критерий                              | Flyway                                    | Liquibase                              |
| ------------------------------------- | ----------------------------------------- | -------------------------------------- |
| Основная модель                       | Versioned SQL files                       | Changelog + changesets                 |
| Простота входа                        | Очень высокая                             | Средняя                                |
| Plain SQL                             | Родной сценарий                           | Поддерживается                         |
| YAML/XML/JSON                         | Нет как основная модель                   | Да                                     |
| Rollback                              | Ограничен, чаще руками/backward migration | Сильнее встроен в модель               |
| Preconditions                         | Ограниченнее                              | Сильная сторона                        |
| Governance/audit                      | Базовый                                   | Сильнее                                |
| Merge conflicts                       | Через версии файлов                       | Через changelog organization           |
| Подходит для микросервисов            | Отлично                                   | Отлично, если нужна политика изменений |
| Подходит для enterprise DB governance | Нормально                                 | Часто лучше                            |

Коротко:

- Flyway — «миграции как SQL-история».

- Liquibase — «миграции как управляемый changelog с политиками».

---

### Zero-downtime migration pattern

Самый важный production-паттерн: expand → migrate → contract.

```mermaid

sequenceDiagram

  participant DB as Database

  participant Old as Old application version

  participant New as New application version

  participant Job as Backfill job

  DB->>DB: 1. Expand schema: add nullable column/table/index

  Old->>DB: 2. Old code continues working

  New->>DB: 3. New code writes old + new fields

  Job->>DB: 4. Backfill historical data in batches

  New->>DB: 5. New code reads new fields

  DB->>DB: 6. Contract: drop old column after old code is gone

```

| Шаг                      | Что делаем                                            | Почему так                                    |
| ------------------------ | ----------------------------------------------------- | --------------------------------------------- |
| Expand                   | Добавляем новую колонку/таблицу совместимо            | Старый код не должен сломаться                |
| Dual write/read fallback | Новый код пишет в старое и новое или умеет читать оба | Rolling deploy безопасен                      |
| Backfill                 | Переносим исторические данные батчами                 | Не держим долгий lock/transaction             |
| Switch read path         | Переключаем чтение на новую схему                     | Проверяем метрики и консистентность           |
| Contract                 | Удаляем старую колонку позже                          | Только когда старых pod-ов и зависимостей нет |

Плохой вариант:

```sql

ALTER TABLE orders RENAME COLUMN user_id TO customer_id;

```

Это ломает старую версию приложения во время rolling deployment.

Хороший вариант:

```sql

ALTER TABLE orders ADD COLUMN customer_id BIGINT;

CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_orders_customer_id ON orders(customer_id);

```

Потом приложение начинает писать оба поля, backfill переносит старые данные, чтение переключается на новое поле, и только в следующем релизе старое поле удаляется.

> [!danger] Не всё DDL одинаково безопасно

> `ALTER TABLE`, `CREATE INDEX`, `ADD COLUMN DEFAULT NOT NULL`, `DROP COLUMN`, `VALIDATE CONSTRAINT` в разных СУБД имеют разные lock-профили. На Senior-собесе ждут не команду Flyway, а понимание locks и deployment compatibility.

---

## Senior answer (30-60 секунд на собесе)

Flyway и Liquibase — инструменты управления миграциями базы данных. Они хранят историю применённых изменений в служебных таблицах, проверяют checksum и позволяют воспроизводимо накатывать схему во всех окружениях.

В production они нужны, чтобы убрать ручные SQL-изменения, получить audit trail, синхронизировать код и схему, запускать миграции через CI/CD и безопасно проводить rolling deployments.

Flyway проще: versioned и repeatable SQL migrations. Liquibase богаче: changelog, changesets, rollback, preconditions, contexts и labels. Ломается всё не на подключении dependency, а на изменении уже применённых миграций, долгих lock-ах, несовместимых релизах, больших backfill-ах в одной транзакции и неверном rollback-плане.

Trade-off: Flyway проще и прозрачнее, Liquibase мощнее, но сложнее и может дать слишком много абстракции. Не стоит полагаться на миграции как на магический rollback production data; destructive changes и большие data migrations должны проектироваться отдельно.

---

## Production case

Симптом: после релиза сервис заказов начал отвечать 500 на часть запросов, а потом rolling deployment завис. В логах приложения были ошибки `column customer_id does not exist` у новых pod-ов и `column user_id does not exist` у старых pod-ов. В базе migration job завершилась успешно.

Что поменяли в релизе:

```sql

-- V42__rename_user_id_to_customer_id.sql

ALTER TABLE orders RENAME COLUMN user_id TO customer_id;

```

Гипотезы:

- миграция не применилась на часть replicas;

- Hibernate/JPA cache держит старую metadata;

- старые pod-ы ещё работают с прежней схемой;

- read replica отстаёт;

- rollback приложения вернул код, но не вернул схему.

Как проверяли:

```sql

SELECT version, description, success, installed_on

FROM flyway_schema_history

ORDER BY installed_rank DESC

LIMIT 5;

```

```sql

SELECT column_name

FROM information_schema.columns

WHERE table_name = 'orders'

ORDER BY ordinal_position;

```

Проверили Kubernetes rollout:

```bash

kubectl rollout status deployment/order-service

kubectl get pods -l app=order-service

kubectl logs deploy/order-service --tail=200

```

Root cause: migration была несовместима с rolling deployment. Схема изменилась одномоментно, а в кластере одновременно жили старые и новые pod-ы. Старые pod-ы продолжали обращаться к `user_id`, новые — к `customer_id`. Rollback кода тоже не помогал, потому что база уже была изменена вперёд.

Фикс делали через expand → migrate → contract.

Релиз 1: расширить схему.

```sql

-- V42__add_customer_id.sql

ALTER TABLE orders ADD COLUMN customer_id BIGINT;

CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_orders_customer_id ON orders(customer_id);

```

Релиз 2: новый код пишет оба поля.

```java

package demo;



import org.springframework.jdbc.core.JdbcTemplate;

import org.springframework.stereotype.Repository;



@Repository

class OrderRepository {

    private final JdbcTemplate jdbc;



    OrderRepository(JdbcTemplate jdbc) {

        this.jdbc = jdbc;

    }



    void create(long userId) {

        jdbc.update("""

            INSERT INTO orders(user_id, customer_id)

            VALUES (?, ?)

            """, userId, userId);

    }

}

```

Backfill отдельной job батчами:

```sql

UPDATE orders

SET customer_id = user_id

WHERE customer_id IS NULL

  AND id BETWEEN ? AND ?;

```

Релиз 3: новый код читает `customer_id`, но имеет fallback на `user_id`, пока backfill не завершён.

Релиз 4: contract migration после проверки метрик и отсутствия старых pod-ов.

```sql

-- V45__drop_user_id.sql

ALTER TABLE orders DROP COLUMN user_id;

```

Как предотвратили повтор:

- добавили правило: rename/drop/not-null migration только через expand-contract;

- сделали checklist для PR с миграциями;

- migration job стала отдельным этапом pipeline с `validate`, dry-run SQL review и manual approval для destructive changes;

- добавили Testcontainers integration test, который поднимает базу с миграциями и проверяет совместимость схемы;

- для больших таблиц добавили обязательную оценку lock-profile и `EXPLAIN`/catalog checks перед релизом;

- запретили `spring.jpa.hibernate.ddl-auto=update` для всех non-local окружений.

---

## Что упускают на Middle, но обязаны знать на Senior

### 1. Миграция должна быть совместима с rolling deployment

Middle часто думает: «миграция прошла успешно — всё хорошо». Senior проверяет, могут ли старая и новая версии приложения одновременно работать с одной схемой.

Особенно опасны:

- rename column/table;

- drop column/table;

- изменение типа колонки;

- добавление `NOT NULL` без backfill;

- изменение enum/check constraint;

- изменение семантики данных без dual read/write.

---

### 2. DDL может блокировать production

Команда может быть короткой, но lock — тяжёлым.

| Операция                          | Риск                               | Что делать                                  |
| --------------------------------- | ---------------------------------- | ------------------------------------------- |
| `CREATE INDEX` на большой таблице | Долгий lock/write blocking         | PostgreSQL: `CREATE INDEX CONCURRENTLY`     |
| `ADD COLUMN NOT NULL DEFAULT`     | Rewrite/lock в старых версиях/СУБД | Разнести add column, backfill, set not null |
| `ALTER COLUMN TYPE`               | Rewrite table                      | Создать новую колонку, backfill, switch     |
| `DROP COLUMN`                     | Несовместимость со старым кодом    | Contract-релиз позже                        |
| Большой `UPDATE`                  | WAL/locks/bloat/replication lag    | Батчи, throttling, мониторинг               |

Связанные заметки: [[07_Databases/EXPLAIN ANALYZE|EXPLAIN ANALYZE]], [[06_Spring_Enterprise/Spring Transactions|Spring Transactions]], [[07_Databases/Database Master Map|Database Master Map]].

---

### 3. Checksum — защита от переписывания истории

Если миграция уже применена в shared/prod окружении, её нельзя редактировать как обычный код. Нужно создать новую миграцию.

Исключения бывают только для локальных/dev баз или до merge в main. В production изменение history через `repair` должно быть отдельным operational action с описанием причины.

---

### 4. Rollback базы не равен rollback кода

Код можно быстро откатить. Базу часто нельзя безопасно откатить, потому что:

- данные уже записаны в новой форме;

- destructive migration потеряла данные;

- старые consumers уже обработали события;

- read replicas и backups живут своим lifecycle;

- rollback DDL может быть дольше forward-fix.

Senior-ответ: часто лучший rollback DB — это backward-compatible forward migration, а не попытка «отмотать всё назад».

---

### 5. Data migrations и schema migrations — разные риски

Schema migration меняет структуру. Data migration меняет объёмные данные. Их не стоит бездумно смешивать.

| Тип            | Пример                | Риск                   | Хорошая практика                  |
| -------------- | --------------------- | ---------------------- | --------------------------------- |
| Schema         | `ADD COLUMN`          | Lock, compatibility    | Маленькие DDL changes             |
| Reference data | Вставка справочника   | Idempotency, conflicts | UPSERT, repeatable migrations     |
| Backfill       | Заполнить 100M строк  | Locks, WAL, lag        | Batch job, throttling             |
| Cleanup        | Удалить старые данные | Потеря данных          | Retention policy, backup, dry-run |

---

### 6. Hibernate `ddl-auto=update` не замена миграциям

`ddl-auto=update` не даёт нормального review, audit, rollback plan и контроля lock-ов. Он не должен менять production-схему.

Нормальная схема:

```yaml

spring:

  jpa:

    hibernate:

      ddl-auto: validate

```

Миграции — через Flyway/Liquibase, проверка маппинга — через Hibernate validate.

---

### 7. Один сервис не должен владеть чужой схемой

В микросервисной архитектуре сервис должен мигрировать только свою database/schema. Если два сервиса меняют одни таблицы, это не «удобство», а shared database coupling.

---

## Типичные ошибки и антипаттерны

### 1. Редактировать уже применённую миграцию

Плохо:

```text

V12__create_orders.sql

```

Файл уже применён на stage/prod, но разработчик поменял внутри тип колонки.

Почему ломается: checksum в истории больше не совпадает с файлом. Flyway/Liquibase правильно падают, потому что история переписана.

Правильно:

```text

V13__alter_orders_amount_precision.sql

```

---

### 2. Делать destructive migration в том же релизе

Плохо:

```sql

ALTER TABLE users DROP COLUMN middle_name;

```

Почему ломается: старые pod-ы, batch jobs, reports, consumers или ad-hoc queries могут ещё читать колонку.

Правильно:

1. Перестать читать колонку в коде.

2. Дождаться полного rollout.

3. Проверить метрики/query logs.

4. Удалить колонку отдельным релизом.

---

### 3. Большой backfill внутри migration script

Плохо:

```sql

UPDATE orders

SET normalized_email = lower(email)

WHERE normalized_email IS NULL;

```

Почему ломается: на большой таблице это может держать locks, раздуть WAL, замедлить replicas и забить autovacuum.

Лучше: schema migration отдельно, backfill отдельной job батчами.

```java

package demo;



import org.springframework.jdbc.core.JdbcTemplate;

import org.springframework.stereotype.Component;



@Component

class EmailBackfillJob {

    private final JdbcTemplate jdbc;



    EmailBackfillJob(JdbcTemplate jdbc) {

        this.jdbc = jdbc;

    }



    int backfillBatch(long fromId, long toId) {

        return jdbc.update("""

            UPDATE users

            SET normalized_email = lower(email)

            WHERE normalized_email IS NULL

              AND id >= ?

              AND id < ?

            """, fromId, toId);

    }

}

```

---

### 4. `CREATE INDEX` без учёта lock-профиля

Плохо для PostgreSQL на большой таблице:

```sql

CREATE INDEX idx_orders_created_at ON orders(created_at);

```

Лучше:

```sql

CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_orders_created_at ON orders(created_at);

```

Нюанс: `CREATE INDEX CONCURRENTLY` в PostgreSQL нельзя выполнять внутри обычной transaction block. Нужно учитывать настройки инструмента и конкретной миграции.

---

### 5. Смешивать app startup и тяжёлые migration jobs

Плохо:

```yaml

spring:

  flyway:

    enabled: true

```

Само по себе это нормально, но плохо, если миграции тяжёлые и каждый pod на старте потенциально ждёт DDL/backfill.

Лучше для production:

```yaml

spring:

  flyway:

    enabled: false

```

А миграции запускать отдельной CI/CD job или Kubernetes job.

---

### 6. Использовать Liquibase contexts для опасной логики без контроля

Плохо:

```yaml

databaseChangeLog:

  - changeSet:

      id: seed-demo-users

      author: max

      context: dev

      changes:

        - sql:

            sql: "INSERT INTO users(email) VALUES ('demo@example.com')"

```

Почему ломается: если context неправильно прокинут в prod, можно получить тестовые данные в production.

Лучше:

- seed/test data держать отдельно от production changelog;

- в pipeline явно задавать contexts;

- иметь check, что prod не запускается с `dev,test,seed`.

---

### 7. Верить auto-generated diff без review

Liquibase diff или IDE-генерация помогают, но не понимают production-семантику.

Плохо:

```sql

DROP TABLE old_orders;

CREATE TABLE orders (...);

```

Инструмент может сгенерировать destructive change вместо безопасного alter path.

Правильно: diff — черновик, а не финальная миграция.

---

### 8. Не тестировать миграции на реальной СУБД

Плохо: тестировать PostgreSQL-миграции на H2.

Почему ломается: типы, индексы, constraints, locks, JSONB, arrays, extensions, sequences и SQL dialect отличаются.

Правильно: [[06_Spring_Enterprise/Testcontainers|Testcontainers]] + реальный PostgreSQL/MySQL образ.

---

## Практика руками

### 1. Flyway happy path + checksum failure

Сделай Spring Boot app + PostgreSQL Testcontainers + Flyway.

Проверяемый результат:

1. `V1__create_users.sql` применился.

2. В `flyway_schema_history` появилась запись.

3. После изменения уже применённого файла `validate` падает по checksum.

SQL для проверки:

```sql

SELECT version, description, checksum, success

FROM flyway_schema_history

ORDER BY installed_rank;

```

---

### 2. Liquibase changeset + rollback

Сделай changelog с `createTable` и rollback.

Проверяемый результат:

1. `liquibase update` создаёт таблицу.

2. `DATABASECHANGELOG` содержит changeset.

3. `rollback` до tag удаляет таблицу.

---

### 3. Expand-contract migration

Смоделируй rename `user_id` → `customer_id` без прямого rename.

Проверяемый результат:

1. Старый код работает после `ADD COLUMN`.

2. Новый код пишет оба поля.

3. Backfill заполняет новую колонку.

4. Contract migration удаляет старую колонку только после switch.

---

### 4. Проверить lock impact индекса

На PostgreSQL создай таблицу на 1M строк. Сравни обычный `CREATE INDEX` и `CREATE INDEX CONCURRENTLY`.

Проверяемый результат:

- увидеть активные locks в `pg_locks`;

- понять, почему concurrent index важен для write-heavy таблиц;

- зафиксировать ограничение transaction block.

---

### 5. Запуск миграций через CI-like job

Сделай Docker Compose с app и postgres. Отключи Flyway в app runtime, добавь отдельную команду `migrate`.

Проверяемый результат:

1. App без миграций не стартует на пустой базе.

2. Migration job накатывает схему.

3. App стартует после migration job.

---

## Interview questions

### Базовые вопросы

1. Зачем нужны Flyway/Liquibase, если можно держать SQL-скрипты в Git?

2. Как Flyway понимает, какие миграции уже применены?

3. Что такое checksum и почему нельзя менять применённую миграцию?

4. Чем versioned migration отличается от repeatable migration?

5. Что такое Liquibase changeset и чем он отличается от обычного SQL-файла?

6. Как Spring Boot запускает Flyway/Liquibase при старте приложения?

7. Почему `ddl-auto=update` не замена миграциям?

### Senior follow-up questions — 50 штук

1. Почему rename column опасен при rolling deployment?

2. Как провести rename column без downtime?

3. Что такое expand-contract pattern?

4. Когда backfill должен быть отдельной job, а не миграцией?

5. Почему rollback кода не равен rollback базы?

6. Что делать, если Flyway checksum не совпал на production?

7. Когда допустим `flyway repair`?

8. Почему `CREATE INDEX CONCURRENTLY` важен в PostgreSQL?

9. Почему `CREATE INDEX CONCURRENTLY` нельзя запускать внутри transaction block?

10. Как проверить, какие миграции применены в конкретной базе?

11. Как миграции должны работать в Kubernetes rolling deployment?

12. Почему запуск миграций каждым pod-ом может быть плохой идеей?

13. Когда нормально запускать миграции при старте приложения?

14. Как организовать миграции как отдельный CI/CD stage?

15. Что должно быть в PR checklist для миграции?

16. Как протестировать миграции через Testcontainers?

17. Почему H2 плох для проверки PostgreSQL migrations?

18. Как связаны миграции и Hibernate `ddl-auto=validate`?

19. Как избежать конфликтов версий Flyway в команде?

20. Почему timestamp-based versions иногда удобнее `V1`, `V2`, `V3`?

21. Как работать с legacy database, где уже есть схема?

22. Что такое baseline в Flyway?

23. Чем baseline отличается от обычной первой миграции?

24. Что такое repeatable migration и где она опасна?

25. Как сделать repeatable migration idempotent?

26. Что лучше хранить в repeatable migrations?

27. Как Liquibase идентифицирует changeset?

28. Почему изменение пути changelog file может быть проблемой?

29. Что такое Liquibase preconditions?

30. Когда использовать `MARK_RAN`, а когда fail?

31. Чем Liquibase contexts отличаются от labels?

32. Как не допустить dev seed data в production?

33. Почему auto-generated Liquibase diff нельзя применять без review?

34. Как писать rollback для destructive changes?

35. Когда rollback невозможен или вреден?

36. Что лучше: backward migration или forward fix?

37. Как миграции влияют на read replicas?

38. Почему большой `UPDATE` может вызвать replication lag?

39. Как батчить data migration?

40. Какие метрики смотреть во время миграции?

41. Как понять, что миграция держит lock?

42. Что делать, если миграция зависла и держит lock?

43. Как проектировать migration timeout?

44. Как миграции должны взаимодействовать с feature flags?

45. Как проверить совместимость старой версии приложения с новой схемой?

46. Как проверить совместимость новой версии приложения со старой схемой?

47. Почему два сервиса не должны мигрировать одну таблицу?

48. Как организовать миграции при multi-tenant schema-per-tenant?

49. Как мигрировать большую таблицу с миллиардом строк?

50. Что ты сделаешь, если production migration прошла частично и упала?

---

## Шпаргалка на 30 секунд

- Flyway = versioned/repeatable SQL migrations + `flyway_schema_history` + checksum.

- Liquibase = changelog + changeset + checksum + rollback/preconditions/contexts/labels.

- Применённую миграцию не редактируют; создают новую.

- Production migrations должны быть совместимы с rolling deployment.

- Rename/drop/not-null/type change — только через expand-contract.

- Большие data migrations — батчами отдельной job, не одним огромным `UPDATE`.

- `ddl-auto=update` не использовать для production; нормальная связка: migrations + `ddl-auto=validate`.

- Миграции тестировать на реальной СУБД через [[06_Spring_Enterprise/Testcontainers|Testcontainers]], а не на H2.

---

## Что почитать дальше

### Official docs

1. [Flyway Documentation — Migrations](https://documentation.red-gate.com/fd/migrations-271585107.html) — базовые типы миграций: versioned, repeatable, baseline, undo.

2. [Flyway Documentation — Repeatable Migrations](https://documentation.red-gate.com/fd/repeatable-migrations-273973335.html) — когда repeatable migrations перезапускаются и зачем они нужны.

3. [Spring Boot Reference — Database Initialization](https://docs.spring.io/spring-boot/how-to/data-initialization.html) — как Boot запускает Flyway/Liquibase и как переопределять стратегию.

4. [Liquibase Docs — What is a Changeset](https://docs.liquibase.com/secure/user-guide-5-2/what-is-a-changeset) — changeset как базовая единица Liquibase.

5. [Liquibase Docs — What is a Changelog](https://docs.liquibase.com/secure/user-guide-5-0/what-is-a-changelog) — структура changelog, include, contexts, labels.

6. [Liquibase Docs — Rollback](https://docs.liquibase.com/secure/reference-guide-5-2/init-update-and-rollback-commands/rollback) — что реально делает rollback и где нужны ручные rollback-инструкции.

### Русские ресурсы

1. [Habr — Liquibase + Spring Boot: настройка и написание миграций баз данных](https://habr.com/ru/companies/haulmont/articles/826188/) — практическая настройка Liquibase в Spring Boot.

2. [Habr — Использование Liquibase для управления структурой базы данных](https://habr.com/ru/articles/460377/) — базовая русскоязычная вводная по Liquibase.

3. [Habr — Сравнение Liquibase и Flyway](https://habr.com/ru/companies/otus/articles/532978/) — полезно для первичного выбора инструмента, но детали обязательно сверять с актуальными official docs.

4. [YouTube — Миграции баз данных с Flyway и Liquibase | Spring Boot | Java](https://www.youtube.com/watch?v=6u93yNqUJ9o) — обзорная русскоязычная точка входа.

5. [YouTube — Flyway + Spring Boot | Настройка и написание миграций](https://www.youtube.com/watch?v=w-46xlGRcZk) — практический разбор Flyway в Spring Boot.

6. [YouTube — Liquibase + Spring Boot | Настройка и написание миграций](https://www.youtube.com/watch?v=blAaNt_XHAs) — практический разбор Liquibase в Spring Boot.

### English / US-focused resources

1. [JetBrains Blog — How to use Flyway for database migrations in Spring Boot applications](https://blog.jetbrains.com/idea/2024/11/how-to-use-flyway-for-database-migrations-in-spring-boot-applications/) — хорошая практическая статья с привязкой к Java/Spring workflow.

2. [BellSoft — How to Use Flyway with Spring Boot](https://bell-sw.com/blog/how-to-use-flyway-with-spring-boot/) — свежий пошаговый материал по Flyway + Spring Boot.

3. [BellSoft — How to Use Liquibase with Spring Boot](https://bell-sw.com/blog/how-to-use-liquibase-with-spring-boot/) — свежий практический материал по Liquibase + PostgreSQL + CI.

4. [YouTube — Database Migrations using Flyway Guide | Crash Course](https://www.youtube.com/watch?v=jyTr5OJfIXw) — англоязычный crash course по Flyway.

5. [YouTube — Liquibase Spring Boot Tutorial for Database Migration](https://www.youtube.com/watch?v=4N2MvU0m8LM) — англоязычный hands-on по Liquibase и Spring Boot.

---

## Недостающие смежные темы

- Zero Downtime Database Migrations — отдельная заметка нужна для expand-contract, dual write, backfill, feature flags и rolling deploy.

- PostgreSQL Locks — без lock modes нельзя безопасно оценивать DDL на больших таблицах.

- Schema Ownership in Microservices — важно для вопроса, кто имеет право менять таблицы в распределённой системе.

- Data Backfill Strategy — отдельная тема про батчи, throttling, retries, idempotency, WAL и replication lag.

- Database Migration CI CD — отдельная тема про pipeline, approvals, dry-run, drift detection и rollback gates.

- Hibernate ddl-auto validate — рядом с миграциями: как проверять соответствие JPA mapping и реальной схемы.
