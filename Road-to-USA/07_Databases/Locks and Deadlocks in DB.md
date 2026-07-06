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

# Locks and Deadlocks in DB

## TL;DR

Locks в базе — это механизм, который не даёт конкурентным транзакциям одновременно испортить одни и те же данные или структуру таблицы.

Deadlock — это не «долгий запрос», а цикл ожидания: транзакция A держит ресурс, который нужен B, а B держит ресурс, который нужен A. База обычно сама обнаруживает deadlock и убивает одну транзакцию, но Senior обязан уметь найти причину: порядок lock-ов, слишком длинная транзакция, неудачный индекс, batch update, FK/unique conflict, DDL в hot path или неправильный уровень изоляции.

Версия в этой заметке: в основном PostgreSQL 15-18, Spring Boot 3/4, Hibernate 6/7. Отдельно отмечены отличия MySQL/InnoDB, потому что там есть gap locks и next-key locks, которые часто удивляют Java-разработчиков.

---

## Mental model

Представь склад с ячейками и кладовщиками.

Каждая строка таблицы — ячейка склада. Транзакция — кладовщик с тележкой. Если кладовщик меняет товар в ячейке, он вешает на неё табличку: «занято до конца операции». Другие могут ходить по складу и смотреть старые накладные, но не могут одновременно менять эту же ячейку так, будто первого кладовщика нет.

MVCC (multi-version concurrency control) — это архив накладных. Читатель часто не ждёт писателя: он смотрит старую согласованную версию накладной. Но когда два кладовщика хотят менять одну ячейку, архив не спасает: кому-то придётся ждать.

Deadlock — это когда два кладовщика встали в узком коридоре тележками друг к другу. Первый держит ячейку `account:1` и хочет `account:2`. Второй держит `account:2` и хочет `account:1`. Просто ждать бессмысленно: никто сам не освободит нужный ресурс, пока не получит второй.

Где метафора ломается так же, как реальная база:

- чтение через MVCC не всегда блокирует запись, но `SELECT ... FOR UPDATE` уже не просто чтение, а резервирование ячейки;

- индекс — это карта склада. Если карты нет, кладовщик обходит полсклада и цепляет больше ячеек/страниц, чем ожидалось;

- DDL вроде `ALTER TABLE` — это не работа с одной ячейкой, а перекрытие целого ряда склада;

- FK и unique index могут брать lock-и не там, где бизнес-код «логически» думает;

- в MySQL/InnoDB под `REPEATABLE READ` можно заблокировать не только строки, но и промежутки между ними через gap/next-key locks.

> [!danger] Главное

> Deadlock — это всегда symptom конкурентного порядка доступа. Ретрай нужен, но он не заменяет исправление порядка lock-ов, индексов и transaction boundaries.

---

## Как это работает внутри

### Lock wait, deadlock и timeout — разные вещи

| Ситуация              | Что происходит                                       | Что видит приложение                              | Типовой фикс                                          |
| --------------------- | ---------------------------------------------------- | ------------------------------------------------- | ----------------------------------------------------- |
| Lock wait             | Транзакция ждёт ресурс, который потом освободится    | Запрос висит, latency растёт                      | Найти blocker, укоротить transaction, добавить индекс |
| Lock timeout          | Ожидание lock-а превысило лимит                      | Ошибка timeout                                    | Настроить `lock_timeout`, убрать long transaction     |
| Statement timeout     | Весь statement превысил лимит                        | Ошибка timeout                                    | Оптимизировать запрос/план/индексы                    |
| Deadlock              | Образовался цикл ожидания                            | Ошибка `deadlock detected`, одна транзакция abort | Единый порядок lock-ов, маленькие batch-и, retry      |
| Serialization failure | База не смогла сериализовать конкурентные транзакции | SQLSTATE `40001`                                  | Retry всей транзакции, изменить isolation/design      |

Lock wait сам по себе не ошибка. Это нормальная часть pessimistic concurrency. Ошибка начинается, когда ожидание становится длинным, массовым или превращается в deadlock.

---

### PostgreSQL: MVCC не отменяет lock-и

PostgreSQL использует MVCC: `SELECT` обычно читает snapshot и не блокирует обычные `UPDATE`. Поэтому фраза «Postgres без блокировок» неверна. Он просто снижает количество конфликтов между readers и writers.

Писатели всё равно конфликтуют с писателями:

```sql

BEGIN;

UPDATE accounts SET balance = balance - 100 WHERE id = 1;

-- строка accounts.id = 1 заблокирована до COMMIT/ROLLBACK

```

Если другая транзакция попытается обновить ту же строку, она будет ждать:

```sql

BEGIN;

UPDATE accounts SET balance = balance + 100 WHERE id = 1;

-- ждёт первую транзакцию

```

> [!info] Senior framing

> MVCC отвечает на вопрос «какую версию строки видит читатель». Lock-и отвечают на вопрос «кто сейчас имеет право менять ресурс или структуру».

---

### Основные уровни lock-ов

| Уровень              | Пример                                     | Для чего нужен              | Где ловят проблемы                  |
| -------------------- | ------------------------------------------ | --------------------------- | ----------------------------------- |
| Row-level lock       | `UPDATE`, `SELECT FOR UPDATE`              | Защита конкретных строк     | Hot rows, transfer, queue consumers |
| Table/relation lock  | DDL, `LOCK TABLE`, некоторые `ALTER`       | Защита структуры/таблицы    | Миграции, bulk operations           |
| Predicate/gap lock   | InnoDB range under RR, serializable checks | Защита диапазона от phantom | MySQL surprises, range queries      |
| Advisory lock        | `pg_advisory_lock`                         | App-level coordination      | Distributed jobs, deduplication     |
| Metadata/schema lock | DDL/DML coordination                       | Защита метаданных           | MySQL online DDL, Postgres DDL      |

В Java backend чаще всего боль дают row-level locks и table locks от миграций.

---

### PostgreSQL table lock modes

PostgreSQL имеет несколько table-level lock modes. Их не нужно зубрить как таблицу умножения, но Senior должен понимать конфликтность и blast radius.

| Lock mode                | Типично возникает от                                     | Что важно                                |
| ------------------------ | -------------------------------------------------------- | ---------------------------------------- |
| `ACCESS SHARE`           | Обычный `SELECT`                                         | Конфликтует с `ACCESS EXCLUSIVE`         |
| `ROW SHARE`              | `SELECT FOR UPDATE/SHARE`                                | Намекает, что будут row locks            |
| `ROW EXCLUSIVE`          | `INSERT`, `UPDATE`, `DELETE`                             | Обычная запись в таблицу                 |
| `SHARE UPDATE EXCLUSIVE` | `VACUUM`, `CREATE INDEX CONCURRENTLY`, некоторые `ALTER` | Часто всплывает в maintenance            |
| `SHARE`                  | `CREATE INDEX` без concurrently                          | Может мешать write workload              |
| `SHARE ROW EXCLUSIVE`    | Некоторые constraint operations                          | Более конфликтный DDL                    |
| `EXCLUSIVE`              | Некоторые refresh/lock operations                        | Блокирует много concurrent операций      |
| `ACCESS EXCLUSIVE`       | `DROP`, `TRUNCATE`, многие `ALTER TABLE`                 | Самый опасный: конфликтует почти со всем |

```mermaid

flowchart LR

  S[SELECT] --> AS[ACCESS SHARE]

  W[INSERT UPDATE DELETE] --> RX[ROW EXCLUSIVE]

  SFU[SELECT FOR UPDATE] --> RS[ROW SHARE + row locks]

  DDL[ALTER TABLE / DROP / TRUNCATE] --> AEL[ACCESS EXCLUSIVE]

  AEL --> BLOCK[Blocks reads and writes]

```

> [!warning] Production warning

> Даже «быстрый» `ALTER TABLE`, который ждёт `ACCESS EXCLUSIVE`, может положить сервис: он встаёт в очередь, а новые `SELECT`/`UPDATE` начинают ждать за ним.

---

### PostgreSQL row-level locks

`UPDATE` и `DELETE` берут row-level lock автоматически. `SELECT ... FOR ...` берёт lock явно.

| SQL                 | Смысл                                                       | Когда использовать                               |
| ------------------- | ----------------------------------------------------------- | ------------------------------------------------ |
| `FOR UPDATE`        | Максимально сильный row lock для изменения строки           | Деньги, статусы, state machine                   |
| `FOR NO KEY UPDATE` | Похоже на update lock, но слабее для key-related конфликтов | Обычный `UPDATE` non-key колонок                 |
| `FOR SHARE`         | Shared row lock                                             | Когда нужно защитить строку от сильных изменений |
| `FOR KEY SHARE`     | Слабый lock для защиты referenced keys                      | FK-related сценарии                              |
| `NOWAIT`            | Не ждать, если lock занят                                   | Быстро отдать ошибку/409/try later               |
| `SKIP LOCKED`       | Пропустить занятые строки                                   | Queue consumers, job processing                  |

Пример очереди на базе PostgreSQL:

```sql

WITH picked AS (

    SELECT id

    FROM jobs

    WHERE status = 'NEW'

    ORDER BY id

    FOR UPDATE SKIP LOCKED

    LIMIT 10

)

UPDATE jobs j

SET status = 'PROCESSING'

FROM picked

WHERE j.id = picked.id

RETURNING j.id, j.payload;

```

Это работает, потому что несколько workers не будут ждать одни и те же строки, а пропустят занятые.

---

### Как возникает deadlock

Минимальный deadlock на переводах между счетами:

```mermaid

sequenceDiagram

  participant T1 as Tx A

  participant T2 as Tx B

  participant R1 as account 1

  participant R2 as account 2

  T1->>R1: UPDATE account 1 lock acquired

  T2->>R2: UPDATE account 2 lock acquired

  T1->>R2: wants account 2 waits

  T2->>R1: wants account 1 waits

  Note over T1,T2: Wait-for graph has cycle

  T2-->>T2: DB aborts one transaction

```

SQL-сценарий:

```sql

-- session 1

BEGIN;

UPDATE accounts SET balance = balance - 10 WHERE id = 1;

UPDATE accounts SET balance = balance + 10 WHERE id = 2;

COMMIT;

```

```sql

-- session 2

BEGIN;

UPDATE accounts SET balance = balance - 20 WHERE id = 2;

UPDATE accounts SET balance = balance + 20 WHERE id = 1;

COMMIT;

```

Если session 1 успела заблокировать `id = 1`, а session 2 успела заблокировать `id = 2`, второй update создаёт цикл.

Правильный паттерн — единый порядок захвата lock-ов:

```sql

-- обе транзакции сначала lock-ают меньший id, потом больший

SELECT id

FROM accounts

WHERE id IN (1, 2)

ORDER BY id

FOR UPDATE;

```

---

### Как база обнаруживает deadlock

В PostgreSQL deadlock не проверяется на каждый lock wait, потому что проверка дорогая. Сначала транзакция ждёт. Если ожидание длится дольше `deadlock_timeout`, сервер запускает deadlock detector. Если найден цикл, одна транзакция становится victim и получает ошибку.

Практические параметры:

| Параметр                              | Что делает                                                                             | Как использовать                           |
| ------------------------------------- | -------------------------------------------------------------------------------------- | ------------------------------------------ |
| `deadlock_timeout`                    | Через сколько начать проверку deadlock и логировать lock waits при `log_lock_waits=on` | Часто временно уменьшают при расследовании |
| `log_lock_waits`                      | Пишет в лог ожидания lock-ов дольше `deadlock_timeout`                                 | Включать в prod с понятным log volume      |
| `lock_timeout`                        | Максимум ожидания lock-а для statement                                                 | Ставить локально на risky DDL/операции     |
| `statement_timeout`                   | Максимум времени всего statement                                                       | Safety net для runaway queries             |
| `idle_in_transaction_session_timeout` | Убивает сессию, зависшую в transaction idle                                            | Защита от забытых транзакций               |

> [!tip] Senior trick

> Для DDL в production часто делают `SET lock_timeout = '2s';` перед `ALTER TABLE`. Лучше миграция упадёт быстро, чем будет молча держать очередь и блокировать приложение.

---

### Как диагностировать блокировки в PostgreSQL

Быстрый запрос: кто кого блокирует.

```sql

SELECT

    blocked.pid AS blocked_pid,

    blocked.query AS blocked_query,

    blocker.pid AS blocker_pid,

    blocker.query AS blocker_query,

    now() - blocked.query_start AS blocked_duration

FROM pg_stat_activity blocked

JOIN pg_locks blocked_locks

    ON blocked_locks.pid = blocked.pid

JOIN pg_locks blocker_locks

    ON blocker_locks.locktype = blocked_locks.locktype

   AND blocker_locks.database IS NOT DISTINCT FROM blocked_locks.database

   AND blocker_locks.relation IS NOT DISTINCT FROM blocked_locks.relation

   AND blocker_locks.page IS NOT DISTINCT FROM blocked_locks.page

   AND blocker_locks.tuple IS NOT DISTINCT FROM blocked_locks.tuple

   AND blocker_locks.virtualxid IS NOT DISTINCT FROM blocked_locks.virtualxid

   AND blocker_locks.transactionid IS NOT DISTINCT FROM blocked_locks.transactionid

   AND blocker_locks.classid IS NOT DISTINCT FROM blocked_locks.classid

   AND blocker_locks.objid IS NOT DISTINCT FROM blocked_locks.objid

   AND blocker_locks.objsubid IS NOT DISTINCT FROM blocked_locks.objsubid

   AND blocker_locks.pid != blocked_locks.pid

JOIN pg_stat_activity blocker

    ON blocker.pid = blocker_locks.pid

WHERE NOT blocked_locks.granted

  AND blocker_locks.granted;

```

В PostgreSQL проще начать с `pg_blocking_pids`:

```sql

SELECT

    a.pid,

    a.state,

    a.wait_event_type,

    a.wait_event,

    pg_blocking_pids(a.pid) AS blocking_pids,

    now() - a.query_start AS query_age,

    a.query

FROM pg_stat_activity a

WHERE cardinality(pg_blocking_pids(a.pid)) > 0

ORDER BY query_age DESC;

```

Посмотреть активные lock waits:

```sql

SELECT

    pid,

    locktype,

    relation::regclass AS relation,

    mode,

    granted,

    fastpath

FROM pg_locks

WHERE NOT granted

ORDER BY pid;

```

Посмотреть транзакции, которые долго висят:

```sql

SELECT

    pid,

    state,

    now() - xact_start AS xact_age,

    now() - query_start AS query_age,

    wait_event_type,

    wait_event,

    query

FROM pg_stat_activity

WHERE xact_start IS NOT NULL

ORDER BY xact_age DESC;

```

---

### Индексы и lock-и

Плохой индекс не только замедляет запрос. Он увеличивает время удержания lock-ов.

Плохо:

```sql

BEGIN;

UPDATE orders

SET status = 'EXPIRED'

WHERE customer_id = 42

  AND status = 'PENDING';

-- без индекса может сканировать много строк и долго держать lock-и

COMMIT;

```

Лучше:

```sql

CREATE INDEX CONCURRENTLY idx_orders_customer_pending

ON orders (customer_id)

WHERE status = 'PENDING';

```

Но даже `CREATE INDEX CONCURRENTLY` — не «бесплатно». Он дольше работает, имеет свои ограничения и всё равно создаёт нагрузку.

---

### MySQL/InnoDB: чем отличается

InnoDB тоже имеет row locks, deadlock detection и MVCC, но есть важное отличие: under `REPEATABLE READ` он активно использует next-key locks, то есть lock строки + gap перед ней. Это нужно, чтобы защищаться от phantom reads, но для Java backend выглядит как «я обновляю одну строку, почему заблокировался insert рядом?».

| Механизм                 | PostgreSQL                                    | MySQL/InnoDB                                    |
| ------------------------ | --------------------------------------------- | ----------------------------------------------- |
| Обычный reader vs writer | Обычно не блокируют друг друга благодаря MVCC | Тоже MVCC для consistent reads                  |
| Row lock                 | На конкретную строку/tuple                    | Record lock                                     |
| Gap lock                 | Не в обычном смысле для `READ COMMITTED`/MVCC | Есть gap locks под RR/range operations          |
| Next-key lock            | Не основной mental model                      | Record + gap, частый источник сюрпризов         |
| Deadlock handling        | Detector aborts victim                        | InnoDB detector aborts victim                   |
| Диагностика              | `pg_locks`, `pg_stat_activity`, logs          | `SHOW ENGINE INNODB STATUS`, performance_schema |

> [!warning] MySQL nuance

> Для InnoDB индекс критичен не только для скорости. От того, использует ли запрос индекс и какой именно, зависит диапазон lock-ов.

---

### Java/Spring/Hibernate: где lock-и прячутся

В Java lock-и редко видны в коде напрямую. Они возникают из SQL, который сгенерировал Hibernate или написал разработчик.

| Java/Spring API                              | Что может сделать в БД                        | Риск                                   |
| -------------------------------------------- | --------------------------------------------- | -------------------------------------- |
| `@Transactional`                             | Держит connection и lock-и до commit/rollback | Длинный метод = длинные lock-и         |
| `entityManager.find(..., PESSIMISTIC_WRITE)` | Обычно `SELECT ... FOR UPDATE`                | Может ждать или deadlock-иться         |
| `@Lock(PESSIMISTIC_WRITE)`                   | Pessimistic lock в repository query           | Нужно timeout и правильный порядок     |
| `@Version`                                   | Optimistic locking                            | Требует обработки conflict на save     |
| `saveAll` batch                              | Много DML в одной transaction                 | Длинные lock-и, deadlocks на unique/FK |
| Lazy loading inside tx                       | Дополнительные SQL позже, чем ожидалось       | Lock-и держатся дольше                 |
| Remote call inside tx                        | Lock-и держатся пока ждём сеть                | Классический production anti-pattern   |

---

## Senior answer (30-60 секунд на собесе)

Locks в БД — это механизм concurrency control, который защищает строки, таблицы, индексы и метаданные от конфликтующих операций. В PostgreSQL MVCC позволяет многим чтениям не блокировать записи, но writers всё равно конфликтуют с writers, а DDL может блокировать и reads, и writes.

В production это важно, потому что lock contention превращается в latency spike, connection pool exhaustion, failed migrations и deadlocks. Deadlock — это цикл ожидания в wait-for graph; база обычно abort-ит одну транзакцию, но приложение должно уметь retry-ить безопасные операции и, главное, исправлять root cause.

Под капотом каждая транзакция держит lock-и до commit/rollback, а deadlock detector периодически проверяет wait graph, например после `deadlock_timeout` в PostgreSQL. Ломается всё на разном порядке обновления строк, long transactions, DDL без `lock_timeout`, missing indexes, batch operations, FK/unique conflicts и remote calls внутри `@Transactional`.

Trade-off: pessimistic locks дают строгую координацию, но снижают concurrency; optimistic locking лучше для низкой конфликтности, но требует обработки конфликтов. Не надо использовать DB locks как универсальный distributed mutex для долгих бизнес-процессов, внешних API calls или задач, которые лучше решаются идемпотентностью, outbox, очередями и lease-механизмами.

---

## Production case

### Симптом

После релиза в payment-service вырос `p95` с 80 ms до 4-8 seconds. Иногда запросы падали с:

```text

org.postgresql.util.PSQLException: ERROR: deadlock detected

Detail: Process 18432 waits for ShareLock on transaction 921337; blocked by process 18441.

Process 18441 waits for ShareLock on transaction 921336; blocked by process 18432.

```

Параллельно HikariCP начал показывать рост active connections почти до maximum pool size. CPU базы был нормальный, но latency приложения росла.

---

### Гипотезы

1. Новый индекс сломал план запроса.

2. Появился slow query.

3. База перегружена CPU/IO.

4. Connection pool слишком маленький.

5. Есть lock contention или deadlock из-за нового порядка обновлений.

Первые три гипотезы не подтвердились: CPU/IO были нормальные, `EXPLAIN ANALYZE` для одиночного запроса выглядел нормально. Проблема появлялась только под конкурентной нагрузкой.

---

### Как проверяли

Смотрели blockers:

```sql

SELECT

    a.pid,

    a.state,

    a.wait_event_type,

    a.wait_event,

    pg_blocking_pids(a.pid) AS blocking_pids,

    now() - a.xact_start AS xact_age,

    a.query

FROM pg_stat_activity a

WHERE cardinality(pg_blocking_pids(a.pid)) > 0

ORDER BY xact_age DESC;

```

Смотрели долгие транзакции:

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

    query

FROM pg_stat_activity

WHERE xact_start IS NOT NULL

ORDER BY xact_age DESC;

```

Включили временно:

```sql

ALTER SYSTEM SET log_lock_waits = on;

ALTER SYSTEM SET deadlock_timeout = '200ms';

SELECT pg_reload_conf();

```

В логах стало видно, что конфликтуют два сценария:

- `transfer(fromId, toId)`;

- `reverseTransfer(originalTransferId)`.

Они обновляли accounts в разном порядке.

---

### Root cause

Код transfer:

```java

package demo;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

class TransferService {

    private final AccountRepository accounts;



    TransferService(AccountRepository accounts) {

        this.accounts = accounts;

    }



    @Transactional

    void transfer(long fromId, long toId, long amount) {

        Account from = accounts.findByIdForUpdate(fromId);

        Account to = accounts.findByIdForUpdate(toId);

        from.withdraw(amount);

        to.deposit(amount);

    }

}

```

Код reverse:

```java

package demo;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

class ReverseTransferService {

    private final AccountRepository accounts;



    ReverseTransferService(AccountRepository accounts) {

        this.accounts = accounts;

    }



    @Transactional

    void reverse(long originalFromId, long originalToId, long amount) {

        Account to = accounts.findByIdForUpdate(originalToId);

        Account from = accounts.findByIdForUpdate(originalFromId);

        to.withdraw(amount);

        from.deposit(amount);

    }

}

```

Один путь lock-ал `from → to`, второй `to → from`. Под нагрузкой получался цикл.

---

### Фикс

Ввели единый порядок lock acquisition: всегда сначала меньший `account_id`, потом больший. После захвата обеих строк бизнес-логика уже решает, откуда списывать и куда зачислять.

```java

package demo;



import java.util.Comparator;

import java.util.List;

import java.util.Map;

import java.util.stream.Collectors;

import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

class SafeTransferService {

    private final AccountRepository accounts;



    SafeTransferService(AccountRepository accounts) {

        this.accounts = accounts;

    }



    @Transactional

    void transfer(long fromId, long toId, long amount) {

        List<Long> ids = List.of(fromId, toId).stream()

            .distinct()

            .sorted(Comparator.naturalOrder())

            .toList();



        Map<Long, Account> locked = accounts.findAllByIdForUpdateOrdered(ids).stream()

            .collect(Collectors.toMap(Account::id, account -> account));



        Account from = locked.get(fromId);

        Account to = locked.get(toId);



        from.withdraw(amount);

        to.deposit(amount);

    }

}

```

Repository query:

```java

package demo;



import java.util.List;

import org.springframework.data.jpa.repository.JpaRepository;

import org.springframework.data.jpa.repository.Query;

import org.springframework.data.repository.query.Param;



interface AccountRepository extends JpaRepository<Account, Long> {

    @Query(value = """

        SELECT *

        FROM accounts

        WHERE id IN (:ids)

        ORDER BY id

        FOR UPDATE

        """, nativeQuery = true)

    List<Account> findAllByIdForUpdateOrdered(@Param("ids") List<Long> ids);

}

```

Добавили retry только вокруг всей транзакции для transient errors:

```java

package demo;



import java.sql.SQLException;

import org.springframework.dao.ConcurrencyFailureException;

import org.springframework.retry.annotation.Backoff;

import org.springframework.retry.annotation.Retryable;

import org.springframework.stereotype.Service;



@Service

class RetryingTransferFacade {

    private final SafeTransferService service;



    RetryingTransferFacade(SafeTransferService service) {

        this.service = service;

    }



    @Retryable(

        retryFor = {ConcurrencyFailureException.class, SQLException.class},

        maxAttempts = 3,

        backoff = @Backoff(delay = 50, multiplier = 2.0, random = true)

    )

    void transfer(long fromId, long toId, long amount) {

        service.transfer(fromId, toId, amount);

    }

}

```

> [!warning] Важная граница

> Retry должен повторять всю транзакцию, а не середину метода после частичных side effects. Внешние события, email, Kafka publish и HTTP calls нельзя делать до commit без outbox/idempotency.

---

### Как предотвратили повтор

- Добавили concurrency integration test на Testcontainers: два потока делают opposite transfers.

- Ввели правило: если метод lock-ает несколько агрегатов, порядок должен быть deterministic.

- Запретили remote calls внутри `@Transactional` на code review.

- Для DDL миграций добавили `lock_timeout`.

- В мониторинг добавили lock wait count, long transactions, Hikari active/max и deadlock count.

- Добавили runbook: SQL для `pg_blocking_pids`, `pg_locks`, `pg_stat_activity`, действия on-call.

---

## Что упускают на Middle, но обязаны знать на Senior

### 1. Deadlock и long lock wait — не одно и то же

Middle часто называет любой зависший запрос deadlock. Senior различает:

| Проблема        | Есть цикл ожидания? | База сама abort-ит? | Что делать                                       |
| --------------- | ------------------: | ------------------: | ------------------------------------------------ |
| Lock wait       |                 Нет |                 Нет | Найти blocker и причину долгого удержания        |
| Deadlock        |                  Да |                  Да | Исправить порядок lock-ов и retry-ить транзакцию |
| Pool starvation |      Не обязательно |                 Нет | Убрать долгие tx, настроить pool/timeouts        |

---

### 2. MVCC снижает reader/writer conflicts, но не writer/writer conflicts

Обычный `SELECT` в PostgreSQL может не ждать `UPDATE`, но два `UPDATE` одной строки конфликтуют. `SELECT FOR UPDATE` — это уже не обычное чтение, а lock acquisition.

---

### 3. Lock-и держатся до конца транзакции

Если внутри `@Transactional` есть HTTP call на 700 ms, row lock тоже может жить эти 700 ms. Поэтому transaction boundary — это latency boundary для других транзакций.

---

### 4. Индекс влияет на lock contention

Без правильного индекса запрос дольше ищет строки, дольше держит lock-и и может затронуть больше данных. В InnoDB индекс ещё влияет на диапазон gap/next-key locks.

---

### 5. DDL может блокировать read workload

`ALTER TABLE` в PostgreSQL часто требует `ACCESS EXCLUSIVE`. Даже если сама операция быстрая, ожидание lock-а может создать очередь и повесить приложение.

---

### 6. Retry нужен, но он не лечит design

Deadlock/serialization failure должны быть retryable на уровне whole transaction. Но если retry просто маскирует разный порядок lock-ов, под ростом нагрузки проблема вернётся.

---

### 7. JPA pessimistic lock — это SQL, а не магия

`PESSIMISTIC_WRITE` обычно превращается в `SELECT ... FOR UPDATE`. Нужно смотреть реальный SQL, учитывать flush order, first-level cache, isolation level и timeout hints.

---

### 8. Advisory lock — не бесплатная распределённая блокировка

PostgreSQL advisory locks полезны для coordination, но можно получить зависшие session-level locks, плохой hash key, отсутствие timeout-а и lock contention вне бизнес-таблиц.

---

## Типичные ошибки и антипаттерны

### 1. Разный порядок обновления сущностей

Плохо:

```java

@Transactional

void approve(long userId, long documentId) {

    User user = users.findByIdForUpdate(userId);

    Document document = documents.findByIdForUpdate(documentId);

    document.approveBy(user);

}



@Transactional

void revoke(long documentId, long userId) {

    Document document = documents.findByIdForUpdate(documentId);

    User user = users.findByIdForUpdate(userId);

    document.revokeBy(user);

}

```

Почему ломается: два сценария захватывают ресурсы в разном порядке. На низкой нагрузке всё работает, на высокой появляются deadlocks.

Лучше: зафиксировать порядок lock-ов на уровне aggregate type + id, либо изменить модель так, чтобы не lock-ать два агрегата одновременно.

---

### 2. Remote call внутри transaction

Плохо:

```java

@Transactional

void pay(long orderId) {

    Order order = orders.findByIdForUpdate(orderId);

    paymentGateway.charge(order.total());

    order.markPaid();

}

```

Почему ломается: пока внешний payment gateway думает, транзакция держит DB connection и row lock. При spike это превращается в pool starvation и lock contention.

Лучше: state machine + outbox/idempotency.

```java

@Transactional

void markPaymentRequested(long orderId) {

    Order order = orders.findByIdForUpdate(orderId);

    order.markPaymentRequested();

    outbox.add("PaymentRequested", order.id());

}

```

---

### 3. Batch update без deterministic ordering

Плохо:

```java

@Transactional

void expire(List<Long> orderIds) {

    for (Long id : orderIds) {

        orders.expire(id);

    }

}

```

Почему ломается: разные потоки получают ids в разном порядке и захватывают row locks хаотично.

Лучше:

```java

@Transactional

void expire(List<Long> orderIds) {

    orderIds.stream()

        .distinct()

        .sorted()

        .forEach(orders::expire);

}

```

Ещё лучше — один SQL с `ORDER BY ... FOR UPDATE`, если нужен явный lock order.

---

### 4. `SELECT FOR UPDATE` без timeout-а на пользовательском запросе

Плохо:

```java

@Lock(LockModeType.PESSIMISTIC_WRITE)

@Query("select o from Order o where o.id = :id")

Optional<Order> findLocked(long id);

```

Почему ломается: запрос может ждать lock долго, занимая servlet thread и DB connection.

Лучше задать timeout на уровне transaction/query и обработать ошибку как `409 Conflict`/`try later`, если бизнес-сценарий это позволяет.

```java

@QueryHints(@QueryHint(name = "jakarta.persistence.lock.timeout", value = "1000"))

@Lock(LockModeType.PESSIMISTIC_WRITE)

@Query("select o from Order o where o.id = :id")

Optional<Order> findLocked(long id);

```

---

### 5. DDL без `lock_timeout`

Плохо:

```sql

ALTER TABLE orders ADD COLUMN source TEXT;

```

Почему ломается: миграция может ждать lock, встать в очередь и начать блокировать новые запросы за собой.

Лучше:

```sql

SET lock_timeout = '2s';

ALTER TABLE orders ADD COLUMN source TEXT;

```

Если lock сразу не получен — миграция падает, deployment можно безопасно повторить в окно меньшей нагрузки.

---

### 6. Большая транзакция на весь batch

Плохо:

```java

@Transactional

void importRows(List<Row> rows) {

    for (Row row : rows) {

        repository.upsert(row);

    }

}

```

Почему ломается: один batch держит lock-и и connection слишком долго. При конфликте rollback откатывает огромный объём.

Лучше: chunking + идемпотентность + retry chunk-а.

```java

void importRows(List<Row> rows) {

    Lists.partition(rows, 500).forEach(this::importChunk);

}



@Transactional

void importChunk(List<Row> chunk) {

    chunk.stream()

        .sorted(Row::compareByBusinessKey)

        .forEach(repository::upsert);

}

```

---

### 7. Advisory lock без `try`/timeout/finally

Плохо:

```sql

SELECT pg_advisory_lock(42);

-- дальше приложение может упасть до unlock

```

Лучше использовать transaction-level advisory lock:

```sql

BEGIN;

SELECT pg_advisory_xact_lock(42);

-- critical section

COMMIT;

```

Или non-blocking:

```sql

SELECT pg_try_advisory_xact_lock(42);

```

---

## Практика руками

### 1. Воспроизвести deadlock на PostgreSQL

Создай таблицу:

```sql

CREATE TABLE accounts (

    id BIGINT PRIMARY KEY,

    balance BIGINT NOT NULL

);



INSERT INTO accounts (id, balance) VALUES (1, 1000), (2, 1000);

```

Session 1:

```sql

BEGIN;

UPDATE accounts SET balance = balance - 10 WHERE id = 1;

SELECT pg_sleep(3);

UPDATE accounts SET balance = balance + 10 WHERE id = 2;

COMMIT;

```

Session 2:

```sql

BEGIN;

UPDATE accounts SET balance = balance - 20 WHERE id = 2;

SELECT pg_sleep(3);

UPDATE accounts SET balance = balance + 20 WHERE id = 1;

COMMIT;

```

Проверяемый результат: одна session получит `ERROR: deadlock detected`.

---

### 2. Найти blocker через `pg_blocking_pids`

Запусти session 1:

```sql

BEGIN;

UPDATE accounts SET balance = balance + 1 WHERE id = 1;

```

Запусти session 2:

```sql

UPDATE accounts SET balance = balance + 1 WHERE id = 1;

```

В session 3:

```sql

SELECT

    pid,

    wait_event_type,

    wait_event,

    pg_blocking_pids(pid),

    query

FROM pg_stat_activity

WHERE cardinality(pg_blocking_pids(pid)) > 0;

```

Проверяемый результат: увидишь blocked pid и blocker pid.

---

### 3. Проверить `lock_timeout`

```sql

SET lock_timeout = '1s';

UPDATE accounts SET balance = balance + 1 WHERE id = 1;

```

Проверяемый результат: если строка занята другой транзакцией, запрос упадёт быстро, а не будет ждать бесконечно.

---

### 4. Сделать queue consumer через `SKIP LOCKED`

Создай `jobs`, запусти два потока/две SQL session с `FOR UPDATE SKIP LOCKED LIMIT 10`.

Проверяемый результат: workers разбирают разные строки без ожидания друг друга.

---

### 5. Написать Testcontainers concurrency test

Сделай Spring Boot test на PostgreSQLContainer: два потока одновременно вызывают transfer в противоположных направлениях. Сначала получи deadlock, потом исправь сортировкой ids.

Проверяемый результат: до фикса тест нестабилен или ловит deadlock, после фикса проходит стабильно.

---

### 6. Проверить JPA `PESSIMISTIC_WRITE`

Включи SQL logs и вызови repository method с `@Lock(PESSIMISTIC_WRITE)`.

Проверяемый результат: в логах должен быть SQL с `for update` или аналогом твоей СУБД.

---

### 7. Сравнить optimistic vs pessimistic

Сделай entity с `@Version`. Два потока читают одну запись и пытаются сохранить разные изменения.

Проверяемый результат: один save проходит, второй получает optimistic locking exception. Потом сравни с `PESSIMISTIC_WRITE`, где второй поток ждёт.

---

## Interview questions

### Базовые

1. Что такое lock в базе данных и зачем он нужен?

2. Чем lock wait отличается от deadlock?

3. Почему MVCC не означает, что lock-ов нет?

4. Какие операции в PostgreSQL обычно берут row-level locks?

5. Что делает `SELECT ... FOR UPDATE`?

6. Чем `NOWAIT` отличается от `SKIP LOCKED`?

7. Почему lock-и обычно держатся до commit/rollback?

8. Что такое `lock_timeout` и чем он отличается от `statement_timeout`?

9. Что такое `deadlock_timeout` в PostgreSQL?

10. Как база выбирает, какую транзакцию убить при deadlock?

### PostgreSQL

11. Какие lock-и берёт обычный `SELECT` в PostgreSQL?

12. Почему `ALTER TABLE` может заблокировать приложение?

13. Что такое `ACCESS EXCLUSIVE` lock?

14. Как посмотреть текущие lock-и через `pg_locks`?

15. Как найти blocker через `pg_blocking_pids`?

16. Что означает `granted = false` в `pg_locks`?

17. Почему `CREATE INDEX CONCURRENTLY` безопаснее обычного `CREATE INDEX`?

18. Почему `CREATE INDEX CONCURRENTLY` всё равно не надо запускать бездумно?

19. Что такое advisory lock в PostgreSQL?

20. Чем `pg_advisory_lock` отличается от `pg_advisory_xact_lock`?

### Java/Spring/Hibernate

21. Почему `@Transactional` может увеличить lock contention?

22. Почему нельзя делать HTTP call внутри transaction?

23. Как JPA `PESSIMISTIC_WRITE` отображается на SQL?

24. Как задать timeout для pessimistic lock в JPA?

25. Что делает `@Version` в JPA?

26. Когда лучше optimistic locking, а когда pessimistic locking?

27. Почему Hibernate flush order может влиять на deadlocks?

28. Почему first-level cache может мешать ожиданиям от pessimistic lock?

29. Как правильно retry-ить deadlock в Spring?

30. Почему retry должен оборачивать всю транзакцию?

### Production diagnostics

31. Что ты будешь делать на on-call, если выросли active connections и latency, но CPU базы нормальный?

32. Какие SQL-запросы ты выполнишь, чтобы найти blocker?

33. Какие метрики нужны для мониторинга lock contention?

34. Что искать в PostgreSQL logs при deadlock?

35. Почему connection pool exhaustion может быть следствием lock contention, а не причиной?

36. Как отличить slow query от query waiting on lock?

37. Какие настройки логирования временно включить для расследования lock waits?

38. Как безопасно убить blocker и чем это опасно?

39. Почему killing blocked query часто не решает root cause?

40. Как построить runbook для deadlock incidents?

### С подвохом

41. Если обычный `SELECT` не блокирует `UPDATE` в PostgreSQL, почему `ALTER TABLE` может заблокировать `SELECT`?

42. Почему одинаковый Java-код может вести себя по-разному на PostgreSQL и MySQL/InnoDB?

43. Почему missing index может увеличить не только latency, но и число deadlocks?

44. Почему `ON CONFLICT DO NOTHING` всё равно может участвовать в deadlock?

45. Почему сортировка ids перед update снижает deadlocks?

46. Почему `REQUIRES_NEW` может ухудшить ситуацию с lock contention?

47. Почему `SERIALIZABLE` не заменяет бизнес-логику retry/idempotency?

48. Почему deadlock может возникнуть без явного `SELECT FOR UPDATE`?

49. Почему `SKIP LOCKED` подходит для queue workers, но опасен для пользовательских операций?

50. Почему advisory lock в БД не всегда лучше Redis/ZooKeeper/lease-сервиса?

---

## Шпаргалка на 30 секунд

- Lock wait — ожидание ресурса; deadlock — цикл ожидания, база abort-ит одну транзакцию.

- MVCC не отменяет writer/writer locks и DDL locks.

- Lock-и живут до commit/rollback, поэтому длинный `@Transactional` = длинные lock-и.

- Главная профилактика deadlock: deterministic lock order, короткие транзакции, индексы, маленькие batch-и.

- PostgreSQL диагностика: `pg_stat_activity`, `pg_locks`, `pg_blocking_pids`, logs с `log_lock_waits`.

- DDL в production делай с `lock_timeout`, preferably online/expand-contract.

- Retry нужен для deadlock/serialization failure, но только вокруг всей идемпотентной транзакции.

- MySQL/InnoDB дополнительно помни про gap/next-key locks.

---

## Что почитать дальше

### Official / primary

1. [PostgreSQL Documentation — Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html) — основа по table-level, row-level, page-level, advisory locks и deadlocks.

2. [PostgreSQL Documentation — `pg_locks`](https://www.postgresql.org/docs/current/view-pg-locks.html) — как читать lock view и что означают поля.

3. [PostgreSQL Documentation — Lock Management / `deadlock_timeout`](https://www.postgresql.org/docs/current/runtime-config-locks.html) — почему deadlock detector запускается не мгновенно.

4. [PostgreSQL Documentation — Client Connection Defaults / `lock_timeout`](https://www.postgresql.org/docs/current/runtime-config-client.html) — разница между `lock_timeout` и `statement_timeout`.

5. [MySQL Reference Manual — InnoDB Locking](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking.html) — record locks, gap locks, next-key locks.

6. [MySQL Reference Manual — Deadlocks in InnoDB](https://dev.mysql.com/doc/refman/8.4/en/innodb-deadlocks.html) — как InnoDB обнаруживает и минимизирует deadlocks.

7. [Jakarta Persistence — LockModeType](https://jakarta.ee/specifications/persistence/) — спецификация optimistic/pessimistic locking на уровне JPA.

8. [Spring Framework Reference — Transaction Management](https://docs.spring.io/spring-framework/reference/data-access/transaction.html) — как transaction boundaries в Spring влияют на lock lifetime.

### Проверенные русскоязычные материалы

1. [Postgres Professional на Хабре — «Блокировки в PostgreSQL: 1. Блокировки отношений»](https://habr.com/ru/companies/postgrespro/articles/462877/) — хороший разбор relation locks на русском.

2. [Postgres Professional на Хабре — «Блокировки в PostgreSQL: 2. Блокировки строк»](https://habr.com/ru/companies/postgrespro/articles/463819/) — row-level locks и практические нюансы.

3. [Postgres Professional на Хабре — «Unlocking the Postgres Lock Manager. Брюс Момжиан»](https://habr.com/ru/articles/510322/) — обзор lock manager и `pg_locks`.

4. [Tensor на Хабре — «Борем deadlock при пакетных UPDATE»](https://habr.com/ru/companies/tensor/articles/567514/) — практический кейс про batch update и порядок lock-ов.

5. [Postgres Professional YouTube — демо-занятия/доклады по блокировкам PostgreSQL](https://www.youtube.com/@PostgresProfessional) — искать по каналу: «блокировки», «deadlock», «PostgreSQL internals».

6. [HighLoad Channel на YouTube](https://www.youtube.com/@HighLoadChannel) — искать доклады по PostgreSQL, транзакциям, отказам и highload-инцидентам.

### Хорошие англоязычные статьи/блоги

1. [Vlad Mihalcea — Database locking and lost updates](https://vladmihalcea.com/a-beginners-guide-to-database-locking-and-the-lost-update-phenomena/) — связь locks, isolation и lost update для Java/Hibernate разработчика.

2. [Vlad Mihalcea — Java Persistence locking](https://vladmihalcea.com/a-beginners-guide-to-java-persistence-locking/) — optimistic/pessimistic locking через JPA.

3. [Vlad Mihalcea — PostgreSQL advisory locks](https://vladmihalcea.com/how-do-postgresql-advisory-locks-work/) — application-level coordination на базе PostgreSQL.

4. [PostgreSQL Wiki — Lock Monitoring](https://wiki.postgresql.org/wiki/Lock_Monitoring) — практические SQL-запросы для диагностики lock waits.

---

## Недостающие смежные темы

- [[07_Databases/Transaction Isolation|Transaction Isolation]] — без isolation levels нельзя объяснить, почему lock-и и anomalies отличаются в PostgreSQL/MySQL.

- [[07_Databases/MVCC|MVCC]] — отдельная заметка нужна для snapshots, xmin/xmax, vacuum и visibility.

- Optimistic vs Pessimistic Locking — Java/JPA-focused сравнение `@Version`, `FOR UPDATE`, retries и UX.

- PostgreSQL Advisory Locks — отдельная тема для distributed job coordination и lease-паттернов.

- Database Migrations Zero Downtime — DDL locks напрямую связаны с безопасными миграциями.

- [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]] — нужен, чтобы не держать transaction while doing external side effects.

- Connection Pooling HikariCP — lock contention часто проявляется как exhaustion пула.

- JPA Hibernate Flush Dirty Checking — flush order и persistence context могут создавать неожиданные lock-и.
