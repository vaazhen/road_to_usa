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

---

# Transaction Isolation

## TL;DR

Transaction Isolation — это договор о том, какие изменения параллельных транзакций видит текущая транзакция и какие аномалии база обязуется предотвратить.

На Senior-уровне важно не пересказывать четыре уровня изоляции, а понимать конкретную механику конкретной СУБД: PostgreSQL `READ COMMITTED` даёт snapshot на statement, PostgreSQL `REPEATABLE READ` фактически snapshot isolation, `SERIALIZABLE` в PostgreSQL реализован через Serializable Snapshot Isolation, MySQL InnoDB `REPEATABLE READ` работает иначе из-за next-key/gap locks, Oracle `READ COMMITTED` даёт statement-level consistency.

Изоляция — это не бесплатная кнопка «сделать правильно». Чем сильнее гарантия, тем больше риск abort/retry, blocking, deadlocks, lock contention, predicate-lock overhead или падения throughput.

---

## Mental model

Представь общий Google Sheet, где несколько бухгалтеров одновременно закрывают месяц.

`READ COMMITTED` — ты каждый раз нажимаешь Refresh перед отдельным запросом. Один `SELECT` видит одну версию таблицы, следующий `SELECT` в той же транзакции может увидеть уже другую версию, если кто-то успел commit-нуть изменения.

`REPEATABLE READ` в MVCC-СУБД — тебе выдали фотографию таблицы на момент начала транзакции. Ты можешь смотреть на неё сколько угодно раз, и она не меняется. Но если два бухгалтера на своих фотографиях видят, что «лимит ещё не превышен», и оба добавляют разные строки, каждая отдельная фотография выглядит честной, а итоговая реальность может нарушить бизнес-инвариант. Это write skew.

`SERIALIZABLE` — система не просто даёт фотографию, а ещё проверяет, можно ли разложить параллельные действия так, будто бухгалтеры работали по очереди. Если нельзя, одну транзакцию заставляют перепройти с новой фотографией.

Где метафора ломается так же, как реальные базы:

> [!warning] Где интуиция обычно врёт

> - «Не вижу чужие изменения» не значит «инвариант защищён».

> - Snapshot защищает чтение, но не всегда защищает предикат вида «в системе должно быть максимум N активных записей».

> - `SERIALIZABLE` в MVCC-базах часто не блокирует всех читателей, а оптимистично abort-ит конфликтные транзакции.

> - В разных СУБД один и тот же уровень называется одинаково, но работает по-разному.

> - В Spring `isolation = SERIALIZABLE` не меняет уже открытую транзакцию, если метод просто присоединился к ней.

Запомни коротко: isolation — это не «степень блокировки», а набор гарантий видимости и конфликтов, реализованный через MVCC, locks, predicate locks, gap locks или их комбинацию.

---

## Как это работает внутри

### Карта темы

```mermaid
mindmap
  root((Transaction Isolation))
    ANSI levels
      Read Uncommitted
      Read Committed
      Repeatable Read
      Serializable
    Anomalies
      Dirty read
      Non-repeatable read
      Phantom read
      Lost update
      Read skew
      Write skew
    PostgreSQL
      Statement snapshot
      Transaction snapshot
      Snapshot isolation
      Serializable SSI
      Serialization failures
    MySQL InnoDB
      Consistent read
      Locking read
      Gap locks
      Next-key locks
      Default Repeatable Read
    Oracle
      Statement consistency
      Serializable snapshot
      ORA-08177
      Read only transactions
    Java Spring
      TransactionInterceptor
      PlatformTransactionManager
      JDBC isolation
      Connection pool reset
      Retry whole transaction
    Production
      Invariants
      Idempotency
      Retries
      Monitoring
      Load testing
```

> [!note] Главный тезис

> Isolation level выбирают не по таблице из учебника, а по бизнес-инварианту, query pattern, СУБД, lock profile и готовности приложения ретраить транзакцию целиком.

---

### Базовые аномалии

Классическая ANSI-таблица полезна как словарь, но она неполная для Senior-уровня. Она плохо описывает lost update, read skew, write skew и snapshot isolation.

| Аномалия              | Что происходит                                                                  | Почему опасно в backend                                                           |
| --------------------- | ------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Dirty read            | Читаем uncommitted данные другой транзакции                                     | Можно принять решение на данных, которые потом откатятся                          |
| Non-repeatable read   | Повторное чтение той же строки даёт другое значение                             | Ломает расчёты внутри длинной транзакции                                          |
| Phantom read          | Повторный predicate query возвращает другой набор строк                         | Ломает проверки количества, лимитов, диапазонов                                   |
| Lost update           | Две транзакции читают одно значение и одна перетирает update другой             | Теряются деньги, остатки, счётчики, статусы                                       |
| Read skew             | Одна транзакция видит несогласованный набор строк                               | Баланс, отчёт или snapshot из нескольких таблиц становится невозможным состоянием |
| Write skew            | Две транзакции читают общий инвариант и пишут разные строки, нарушая его вместе | Классический баг бронирования, лимитов, расписаний, дежурств                      |
| Serialization anomaly | Итог нельзя объяснить никаким последовательным порядком транзакций              | Система формально не serializable                                                 |

---

### ANSI isolation levels как контракт

| Уровень            | Dirty read | Non-repeatable read |          Phantom read | Практический смысл                                            |
| ------------------ | ---------: | ------------------: | --------------------: | ------------------------------------------------------------- |
| `READ UNCOMMITTED` |   Возможен |            Возможен |              Возможен | Почти не нужен в нормальном backend                           |
| `READ COMMITTED`   |   Запрещён |            Возможен |              Возможен | Хороший default для коротких OLTP-транзакций                  |
| `REPEATABLE READ`  |   Запрещён |            Запрещён | По стандарту возможен | Snapshot или lock-based поведение зависит от СУБД             |
| `SERIALIZABLE`     |   Запрещён |            Запрещён |              Запрещён | Должно быть эквивалентно некоторому последовательному порядку |

> [!danger] Не учи эту таблицу как абсолютную истину

> PostgreSQL `REPEATABLE READ` не допускает phantoms в обычном смысле из-за snapshot isolation, но допускает serialization anomalies вроде write skew. MySQL InnoDB `REPEATABLE READ` использует consistent reads и next-key locks для locking reads. Oracle вообще не поддерживает `REPEATABLE READ` как отдельный уровень в том же виде.

---

### PostgreSQL: что реально происходит

PostgreSQL основан на [[07_Databases/MVCC|MVCC]]. Читатели обычно не блокируют писателей, а писатели не блокируют читателей. Строка существует в нескольких версиях, а snapshot решает, какая версия видима транзакции.

| Уровень PostgreSQL | Реальная механика               | Что видит транзакция                                         | Главный Senior-нюанс                                 |
| ------------------ | ------------------------------- | ------------------------------------------------------------ | ---------------------------------------------------- |
| `READ UNCOMMITTED` | Работает как `READ COMMITTED`   | Только committed данные                                      | Dirty reads в PostgreSQL нет                         |
| `READ COMMITTED`   | Snapshot на каждый statement    | Каждый запрос видит committed данные на начало этого запроса | Два `SELECT` в одной транзакции могут увидеть разное |
| `REPEATABLE READ`  | Snapshot на транзакцию          | Все запросы видят состояние на начало транзакции             | Это snapshot isolation, write skew возможен          |
| `SERIALIZABLE`     | Serializable Snapshot Isolation | Snapshot плюс detection опасных зависимостей                 | Возможны `40001`, нужен retry всей транзакции        |

`READ COMMITTED` в PostgreSQL создаёт новый snapshot на каждый SQL statement. Поэтому такой код логически нестабилен:

```sql

BEGIN ISOLATION LEVEL READ COMMITTED;

SELECT balance FROM accounts WHERE id = 1;

-- другая транзакция меняет balance и commit

SELECT balance FROM accounts WHERE id = 1;

COMMIT;

```

Второй `SELECT` может увидеть другое значение. Это нормально для `READ COMMITTED`.

В `REPEATABLE READ` snapshot фиксируется на уровне транзакции:

```sql

BEGIN ISOLATION LEVEL REPEATABLE READ;

SELECT balance FROM accounts WHERE id = 1;

-- другая транзакция меняет balance и commit

SELECT balance FROM accounts WHERE id = 1;

COMMIT;

```

Оба `SELECT` увидят одну и ту же версию. Но это не значит, что все бизнес-инварианты защищены.

---

### Почему write skew проходит через snapshot isolation

Классика: в больнице должен быть хотя бы один дежурный врач. Два врача одновременно снимают себя с дежурства.

```mermaid

sequenceDiagram

  participant T1 as Tx1 Doctor A

  participant DB as DB Snapshot

  participant T2 as Tx2 Doctor B

  T1->>DB: BEGIN REPEATABLE READ

  T2->>DB: BEGIN REPEATABLE READ

  T1->>DB: SELECT count(on_call)=2

  T2->>DB: SELECT count(on_call)=2

  T1->>DB: UPDATE doctors SET on_call=false WHERE id='A'

  T2->>DB: UPDATE doctors SET on_call=false WHERE id='B'

  T1->>DB: COMMIT

  T2->>DB: COMMIT

  DB-->>T1: Each tx updated different row

  DB-->>T2: Final invariant broken: zero doctors on call

```

Обе транзакции читали согласованный snapshot. Обе обновили разные строки. Row-level write conflict нет. Но общий predicate invariant нарушен.

> [!tip] Senior shortcut

> Если бизнес-правило звучит как «количество строк с условием», «не должно быть пересечения диапазонов», «общая сумма не должна превышать лимит», одной snapshot isolation часто недостаточно. Нужны `SERIALIZABLE`, locking read, constraint, exclusion constraint, materialized aggregate with row lock или другая явная синхронизация.

---

### PostgreSQL Serializable Snapshot Isolation

В PostgreSQL `SERIALIZABLE` не означает, что все операции идут строго по очереди. PostgreSQL использует SSI — Serializable Snapshot Isolation.

Идея: транзакции работают на snapshots, но СУБД отслеживает read-write dependencies. Если появляется опасная структура зависимостей, которая могла бы дать неserializable результат, одна транзакция abort-ится с `serialization_failure`.

```mermaid

flowchart TD

  A[Tx reads predicate] --> B[SIREAD dependency tracked]

  C[Concurrent tx writes matching data] --> D[RW dependency appears]

  D --> E{Dangerous structure?}

  E -- no --> F[Both may commit]

  E -- yes --> G[Abort one transaction]

  G --> H[Client retries whole transaction]

```

В PostgreSQL predicate locks при SSI — это не обычные блокировки, которые стопорят writer. Это tracking mechanism для обнаружения опасных зависимостей. Поэтому `SERIALIZABLE` может давать хорошую concurrency, но приложение обязано корректно обрабатывать abort/retry.

---

### MySQL InnoDB: похожие названия, другая механика

InnoDB тоже использует MVCC, но уровень `REPEATABLE READ` и блокировки ведут себя иначе, чем в PostgreSQL.

| Уровень InnoDB    | Default | Snapshot                                    | Locks                                                     | Что помнить                                                       |
| ----------------- | ------: | ------------------------------------------- | --------------------------------------------------------- | ----------------------------------------------------------------- |
| `READ COMMITTED`  |     Нет | Fresh snapshot на каждый consistent read    | Gap locks в основном выключены, кроме FK/duplicate checks | Меньше gap-lock contention, больше видимых изменений между SELECT |
| `REPEATABLE READ` |      Да | Snapshot на транзакцию для consistent reads | Next-key locks для locking reads и некоторых writes       | Default MySQL, не равен PostgreSQL `REPEATABLE READ` по деталям   |
| `SERIALIZABLE`    |     Нет | Строже                                      | Plain SELECT может превращаться в locking read            | Больше blocking, ниже concurrency                                 |

В InnoDB важно различать:

| Read type           | Пример                  | Что делает                                     |
| ------------------- | ----------------------- | ---------------------------------------------- |
| Consistent read     | `SELECT ...`            | Читает snapshot без блокировки строк           |
| Locking read        | `SELECT ... FOR UPDATE` | Ставит locks на прочитанные строки и диапазоны |
| Shared locking read | `SELECT ... FOR SHARE`  | Ставит shared locks                            |

> [!warning] MySQL follow-up на собесе

> В MySQL вопрос «какой уровень предотвращает phantom» нельзя отвечать учебниково. Нужно уточнять: plain consistent read или locking read, какой isolation, какой индекс, есть ли range predicate, какие gap/next-key locks.

---

### Oracle: statement consistency по умолчанию

Oracle default — `READ COMMITTED`. Каждый statement видит consistent snapshot на момент начала statement. Поэтому внутри одной транзакции два `SELECT` могут увидеть разные committed версии.

Oracle `SERIALIZABLE` даёт transaction-level snapshot, но при конфликте может завершить транзакцию ошибкой `ORA-08177: can't serialize access for this transaction`. Как и в PostgreSQL, приложение должно ретраить бизнес-операцию целиком.

| Oracle mode      | Что даёт                         | Практический нюанс                                |
| ---------------- | -------------------------------- | ------------------------------------------------- |
| `READ COMMITTED` | Statement-level read consistency | Хороший default, но non-repeatable reads возможны |
| `SERIALIZABLE`   | Transaction-level consistency    | Возможны `ORA-08177`, нужен retry                 |
| `READ ONLY`      | Read-only transaction snapshot   | Удобно для консистентных отчётов                  |

---

### Spring: isolation в Java backend

В Spring isolation задаётся через `@Transactional(isolation = ...)`, но фактически применяется transaction manager-ом к реальному соединению/транзакции.

```java

package demo;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Isolation;

import org.springframework.transaction.annotation.Transactional;



@Service

public class AccountService {



    @Transactional(isolation = Isolation.SERIALIZABLE)

    public void transfer(long fromId, long toId, long amount) {

        // load accounts

        // validate balance

        // update balances

    }

}

```

Ключевой момент: isolation применяется только при создании новой physical transaction. Если метод с `Isolation.SERIALIZABLE` присоединился к уже существующей `READ_COMMITTED` транзакции через propagation `REQUIRED`, он не «усилит» её автоматически.

| Spring setting             | Что значит                 | Senior-нюанс                                                      |
| -------------------------- | -------------------------- | ----------------------------------------------------------------- |
| `Isolation.DEFAULT`        | Использовать default СУБД  | PostgreSQL обычно RC, MySQL InnoDB обычно RR, Oracle RC           |
| `READ_COMMITTED`           | Запросить RC у connection  | Реальная механика зависит от DB                                   |
| `REPEATABLE_READ`          | Запросить RR               | В PostgreSQL и MySQL семантика отличается                         |
| `SERIALIZABLE`             | Запросить Serializable     | Без retry policy можно получить production errors                 |
| `Propagation.REQUIRED`     | Join or create transaction | Isolation не меняется при join existing tx                        |
| `Propagation.REQUIRES_NEW` | Новая physical transaction | Может применить другой isolation, но требует отдельный connection |

> [!danger] Самая частая Spring-ошибка

> Разработчик ставит `@Transactional(isolation = SERIALIZABLE)` на внутренний метод и думает, что защитил инвариант. Но метод вызывается через `this.method()` или присоединяется к outer transaction. В итоге isolation не тот, а баг остаётся.

---

### Retry — часть контракта, а не костыль

При `SERIALIZABLE`, deadlocks и некоторых write conflicts правильный ответ приложения — повторить всю бизнес-транзакцию, а не отдельный SQL statement.

Минимальный retry wrapper для Spring:

```java

package demo;



import org.springframework.dao.CannotAcquireLockException;

import org.springframework.dao.ConcurrencyFailureException;

import org.springframework.stereotype.Component;

import org.springframework.transaction.support.TransactionTemplate;



@Component

public class SerializableRunner {

    private final TransactionTemplate tx;



    public SerializableRunner(TransactionTemplate tx) {

        this.tx = tx;

    }



    public <T> T runWithRetry(java.util.function.Supplier<T> action) {

        RuntimeException last = null;

        for (int attempt = 1; attempt <= 3; attempt++) {

            try {

                return tx.execute(status -> action.get());

            } catch (CannotAcquireLockException | ConcurrencyFailureException ex) {

                last = ex;

                sleep(attempt * 50L);

            }

        }

        throw last;

    }



    private static void sleep(long millis) {

        try {

            Thread.sleep(millis);

        } catch (InterruptedException e) {

            Thread.currentThread().interrupt();

            throw new IllegalStateException(e);

        }

    }

}

```

В production лучше добавить jitter, max attempts, metrics, tracing и idempotency key.

---

## Senior answer (30-60 секунд на собесе)

Transaction isolation определяет, какие изменения параллельных транзакций видит текущая транзакция и какие concurrency anomalies база предотвращает.

В production это нужно для защиты бизнес-инвариантов: балансы, лимиты, уникальность, бронирования, расписания, статусы и отчёты. Под капотом разные базы реализуют уровни по-разному: PostgreSQL через MVCC snapshots и SSI для `SERIALIZABLE`, MySQL InnoDB через consistent reads плюс next-key/gap locks, Oracle через statement consistency и transaction snapshot для `SERIALIZABLE`.

Ломается на write skew, lost update, phantom predicates, неправильном assumption о default isolation, отсутствии retry на `SERIALIZABLE`, смешивании Spring propagation и isolation, а также на ORM read-modify-write без optimistic/pessimistic locking.

Trade-off: слабая изоляция даёт throughput, но больше responsibility на приложение; сильная изоляция проще для correctness, но даёт aborts, blocking, deadlocks и нагрузку на lock/MVCC infrastructure. Не стоит ставить `SERIALIZABLE` глобально «на всякий случай»; правильнее защищать конкретные инварианты constraints, locks, version columns, retryable serializable transactions или архитектурными паттернами.

---

## Production case

Симптом: сервис записи смен врачей иногда оставлял отделение без дежурного врача. Ошибка проявлялась 2-3 раза в месяц, всегда при высокой активности в админке.

Бизнес-правило: в каждом отделении всегда должен быть хотя бы один врач `on_call = true`.

Код работал под PostgreSQL `REPEATABLE READ`:

```java

package demo;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Isolation;

import org.springframework.transaction.annotation.Transactional;



@Service

public class DoctorScheduleService {

    private final DoctorRepository repository;



    public DoctorScheduleService(DoctorRepository repository) {

        this.repository = repository;

    }



    @Transactional(isolation = Isolation.REPEATABLE_READ)

    public void disableOnCall(long doctorId, long departmentId) {

        long active = repository.countOnCall(departmentId);

        if (active <= 1) {

            throw new IllegalStateException("last doctor on call");

        }

        repository.disableOnCall(doctorId);

    }

}



interface DoctorRepository {

    long countOnCall(long departmentId);

    void disableOnCall(long doctorId);

}

```

Гипотезы:

- bug в UI и двойной submit;

- пропущенная validation;

- stale Hibernate persistence context;

- неправильный transaction boundary;

- isolation level не тот;

- write skew под snapshot isolation.

Как проверяли:

1. Подняли PostgreSQL в [[06_Spring_Enterprise/Testcontainers|Testcontainers]].

2. Написали concurrency test с двумя транзакциями через `CountDownLatch`.

3. Включили SQL logs и проверили реальные `BEGIN ISOLATION LEVEL REPEATABLE READ`.

4. Проверили, что транзакции обновляют разные строки.

5. Повторили сценарий под `SERIALIZABLE`.

6. Получили `could not serialize access due to read/write dependencies among transactions` на одной из транзакций.

Root cause: write skew. Обе транзакции видели snapshot, где в отделении два активных врача. Каждая отключала своего врача. Row-level conflict не возникал, потому что обновлялись разные строки. Инвариант был predicate-level, а не row-level.

Фикс выбрали не через глобальный `SERIALIZABLE`, а через явную синхронизацию department row:

```java

package demo;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class DoctorScheduleServiceFixed {

    private final DepartmentRepository departments;

    private final DoctorRepository doctors;



    public DoctorScheduleServiceFixed(DepartmentRepository departments, DoctorRepository doctors) {

        this.departments = departments;

        this.doctors = doctors;

    }



    @Transactional

    public void disableOnCall(long doctorId, long departmentId) {

        departments.lockDepartment(departmentId);

        long active = doctors.countOnCall(departmentId);

        if (active <= 1) {

            throw new IllegalStateException("last doctor on call");

        }

        doctors.disableOnCall(doctorId);

    }

}



interface DepartmentRepository {

    void lockDepartment(long departmentId);

}



interface DoctorRepository {

    long countOnCall(long departmentId);

    void disableOnCall(long doctorId);

}

```

SQL внутри `lockDepartment`:

```sql

SELECT id

FROM departments

WHERE id = ?

FOR UPDATE;

```

Почему так: инвариант относится к department, значит serializing point должен быть department row. Это дешевле и предсказуемее, чем `SERIALIZABLE` на весь сервис.

Как предотвратили повтор:

- добавили concurrency test на write skew;

- завели правило: predicate invariant должен иметь physical guard — constraint, lock row, exclusion constraint, advisory lock или serializable transaction with retry;

- добавили метрику transaction retries/conflicts;

- задокументировали default isolation каждой СУБД в сервисном template;

- запретили менять isolation без нагрузочного теста и production rollback plan.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **ANSI-таблица не описывает все реальные аномалии.**

   Middle говорит про dirty/non-repeatable/phantom. Senior говорит ещё про lost update, read skew, write skew, snapshot isolation anomalies и serialization failures.

2. **Одинаковое название isolation level не значит одинаковая семантика.**

   PostgreSQL `REPEATABLE READ`, MySQL InnoDB `REPEATABLE READ` и Oracle `SERIALIZABLE` имеют разные механики, blocking profile и failure modes.

3. **Snapshot isolation не равно Serializable.**

   Snapshot даёт стабильную картину чтения, но допускает write skew. Serializable требует, чтобы результат был эквивалентен некоторому последовательному порядку транзакций.

4. **`SERIALIZABLE` требует retry contract.**

   Если приложение не умеет повторить всю транзакцию, `SERIALIZABLE` превратится в intermittent 500 errors.

5. **Spring isolation работает только на границе новой физической транзакции.**

   Внутренний метод, self-invocation, join existing transaction и `REQUIRED` могут полностью обнулить ожидания от `isolation = ...`.

6. **Инварианты лучше защищать физически.**

   Unique constraint, foreign key, check constraint, exclusion constraint, row lock, advisory lock и version column часто надёжнее, чем надежда на «правильный SELECT перед UPDATE».

7. **Isolation связан с observability.**

   Надо мониторить `40001`, deadlocks, lock waits, transaction duration, retry attempts, pool starvation, long-running transactions и MVCC bloat.

---

## Типичные ошибки и антипаттерны

### 1. Проверка predicate invariant обычным SELECT

Плохо:

```sql

BEGIN;

SELECT count(*) FROM bookings

WHERE room_id = 10

  AND starts_at < TIMESTAMP '2026-07-03 12:00:00'

  AND ends_at > TIMESTAMP '2026-07-03 11:00:00';



INSERT INTO bookings(room_id, starts_at, ends_at)

VALUES (10, TIMESTAMP '2026-07-03 11:00:00', TIMESTAMP '2026-07-03 12:00:00');

COMMIT;

```

Почему плохо: две транзакции могут одновременно увидеть `count = 0` и вставить пересекающиеся брони. Это predicate-level invariant.

Лучше в PostgreSQL: exclusion constraint.

```sql

CREATE EXTENSION IF NOT EXISTS btree_gist;



ALTER TABLE bookings

ADD CONSTRAINT no_room_overlap

EXCLUDE USING gist (

  room_id WITH =,

  tsrange(starts_at, ends_at) WITH &&

);

```

---

### 2. Read-modify-write без version или lock

Плохо:

```java

package demo;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class CounterService {

    private final CounterRepository repository;



    public CounterService(CounterRepository repository) {

        this.repository = repository;

    }



    @Transactional

    public void increment(long id) {

        Counter counter = repository.find(id);

        counter.setValue(counter.getValue() + 1);

        repository.save(counter);

    }

}



class Counter {

    private long value;

    long getValue() { return value; }

    void setValue(long value) { this.value = value; }

}



interface CounterRepository {

    Counter find(long id);

    void save(Counter counter);

}

```

Почему плохо: при ORM read-modify-write можно перетереть чужое изменение, если нет optimistic locking или atomic update.

Лучше atomic SQL:

```sql

UPDATE counters

SET value = value + 1

WHERE id = ?;

```

Или optimistic locking через `@Version`.

---

### 3. `SERIALIZABLE` без retry

Плохо:

```java

package demo;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Isolation;

import org.springframework.transaction.annotation.Transactional;



@Service

public class LimitService {

    @Transactional(isolation = Isolation.SERIALIZABLE)

    public void reserveLimit(long userId, long amount) {

        // read current reserved amount

        // insert reservation

    }

}

```

Почему плохо: под нагрузкой одна из конфликтных транзакций может получить serialization failure. Без retry пользователь увидит 500, хотя корректное поведение — повторить бизнес-операцию.

Лучше: retry всей операции с idempotency key и bounded attempts.

---

### 4. Менять isolation на внутреннем методе

Плохо:

```java

package demo;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Isolation;

import org.springframework.transaction.annotation.Transactional;



@Service

public class OrderService {



    @Transactional

    public void placeOrder() {

        reserveInventory();

    }



    @Transactional(isolation = Isolation.SERIALIZABLE)

    public void reserveInventory() {

        // expects serializable

    }

}

```

Почему плохо: `reserveInventory()` вызван через `this`, proxy не участвует. Даже если бы proxy участвовал, `REQUIRED` присоединился бы к outer transaction.

Лучше: вынести в другой bean и явно выбрать propagation, если нужна отдельная physical transaction.

```java

package demo;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Isolation;

import org.springframework.transaction.annotation.Propagation;

import org.springframework.transaction.annotation.Transactional;



@Service

public class InventoryReservationService {



    @Transactional(

        isolation = Isolation.SERIALIZABLE,

        propagation = Propagation.REQUIRES_NEW

    )

    public void reserveInventory() {

        // serializable physical transaction

    }

}

```

---

### 5. Держать транзакцию во время remote call

Плохо:

```java

package demo;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class PaymentService {

    private final PaymentGateway gateway;



    public PaymentService(PaymentGateway gateway) {

        this.gateway = gateway;

    }



    @Transactional

    public void pay(long orderId) {

        // update order as PROCESSING

        gateway.charge(orderId);

        // update order as PAID

    }

}



interface PaymentGateway {

    void charge(long orderId);

}

```

Почему плохо: transaction holds DB connection and locks while waiting for remote API. Это увеличивает lock waits, pool starvation и deadlocks.

Лучше: outbox/saga/state machine. DB transaction короткая, remote call вне неё, результат возвращается асинхронно или через явный workflow.

---

### 6. Считать `READ_COMMITTED` одинаковым везде

Плохо:

```java

@Transactional(isolation = Isolation.READ_COMMITTED)

public void buildReport() {

    // multiple SELECTs from related tables

}

```

Почему плохо: в PostgreSQL и Oracle каждый statement может видеть новый committed snapshot. Отчёт из нескольких SELECT может быть внутренне несогласованным.

Лучше: один SQL statement, materialized snapshot, `REPEATABLE_READ`/`SERIALIZABLE`, read-only transaction snapshot или отдельный reporting pipeline.

---

## Практика руками

1. **Показать non-repeatable read в PostgreSQL `READ COMMITTED`.**

   Открой две psql-сессии. В первой `BEGIN ISOLATION LEVEL READ COMMITTED`, прочитай строку два раза. Между чтениями во второй сессии сделай `UPDATE` и `COMMIT`. Проверяемый результат: первое и второе чтение отличаются.

2. **Сравнить `READ COMMITTED` и `REPEATABLE READ`.**

   Повтори тот же сценарий под `BEGIN ISOLATION LEVEL REPEATABLE READ`. Проверяемый результат: повторное чтение видит старое значение.

3. **Воспроизвести write skew.**

   Создай таблицу `doctors(id, department_id, on_call)`, две строки `on_call = true`. В двух транзакциях `REPEATABLE READ` проверь count и выключи разных врачей. Проверяемый результат: обе транзакции могут commit-нуться, инвариант нарушен.

4. **Проверить `SERIALIZABLE` и retry.**

   Повтори write skew под `SERIALIZABLE`. Проверяемый результат: одна транзакция получает serialization failure. Добавь Java retry wrapper и добейся корректного результата.

5. **Проверить Spring self-invocation.**

   Создай outer method `@Transactional` и inner method `@Transactional(isolation = SERIALIZABLE)`. Внутри выведи текущий isolation через JDBC connection metadata или SQL `SHOW transaction_isolation`. Проверяемый результат: inner isolation не применился при `this.inner()`.

6. **Проверить MySQL InnoDB gap locks.**

   В Testcontainers подними MySQL 8.4, создай индекс по диапазонной колонке, в `REPEATABLE READ` сделай `SELECT ... FOR UPDATE WHERE value BETWEEN 10 AND 20`, во второй транзакции попробуй вставить `value = 15`. Проверяемый результат: insert блокируется из-за next-key/gap lock.

7. **Проверить report consistency.**

   Сделай отчёт из двух SELECT: сумма header и сумма details. Под `READ COMMITTED` параллельно меняй details. Проверяемый результат: отчёт может быть несогласованным. Перепиши в один SQL statement или transaction snapshot.

---

## Interview questions

1. Что такое transaction isolation и чем она отличается от atomicity?

2. Какие классические ANSI isolation levels ты знаешь и какие anomalies они запрещают?

3. Почему ANSI-таблица неполна для real production systems?

4. Чем lost update отличается от write skew?

5. Почему snapshot isolation не равно serializable?

6. Как PostgreSQL реализует `READ COMMITTED`, `REPEATABLE READ` и `SERIALIZABLE`?

7. Почему PostgreSQL `READ UNCOMMITTED` фактически работает как `READ COMMITTED`?

8. Что такое Serializable Snapshot Isolation и почему при нём нужны retries?

9. Чем MySQL InnoDB `REPEATABLE READ` отличается от PostgreSQL `REPEATABLE READ`?

10. Что такое gap lock и next-key lock в InnoDB?

11. Как Oracle `READ COMMITTED` отличается от transaction-level snapshot?

12. Как Spring применяет `@Transactional(isolation = ...)` и где это ломается?

---

## 50 follow-up questions

1. Почему dirty read почти никогда не нужен в backend-сервисе?

2. Почему `READ COMMITTED` может быть корректным default для OLTP?

3. Когда `READ COMMITTED` опасен даже для коротких транзакций?

4. Что такое statement snapshot?

5. Что такое transaction snapshot?

6. Почему два SELECT в одной PostgreSQL RC-транзакции могут видеть разные данные?

7. Почему PostgreSQL RR предотвращает phantom в обычном смысле, но не является Serializable?

8. Что такое write skew?

9. Чем write skew отличается от lost update?

10. Чем read skew отличается от non-repeatable read?

11. Почему бизнес-инвариант по нескольким строкам сложнее защитить, чем update одной строки?

12. Как unique constraint помогает сильнее, чем SELECT перед INSERT?

13. Когда нужен exclusion constraint?

14. Когда достаточно `SELECT FOR UPDATE`?

15. Почему `SELECT FOR UPDATE` не защищает строки, которых ещё нет?

16. Как защитить predicate invariant по диапазону времени?

17. Что такое predicate lock в PostgreSQL SSI?

18. Почему predicate locks в PostgreSQL SSI обычно не блокируют writer напрямую?

19. Что такое SQLSTATE `40001`?

20. Какие ошибки нужно ретраить кроме serialization failure?

21. Почему retry должен повторять всю транзакцию, а не последний SQL?

22. Как idempotency key связан с transaction retry?

23. Почему retry без jitter может усилить конфликт?

24. Какие метрики нужны для transaction isolation health?

25. Как long-running transaction влияет на MVCC?

26. Почему отчёт из нескольких SELECT под RC может быть неконсистентным?

27. Как сделать консистентный read-only report?

28. Что даёт `READ ONLY` transaction в PostgreSQL или Oracle?

29. Что означает `DEFERRABLE` read-only serializable transaction в PostgreSQL?

30. Почему нельзя глобально поставить `SERIALIZABLE` и забыть?

31. Как `SERIALIZABLE` влияет на throughput?

32. Когда `SERIALIZABLE` проще и дешевле, чем ручные locks?

33. Чем optimistic locking через `@Version` отличается от isolation level?

34. Когда optimistic locking не защищает predicate invariant?

35. Чем pessimistic locking в JPA связан с `SELECT FOR UPDATE`?

36. Как ORM flush timing влияет на locks и conflicts?

37. Почему remote call внутри transaction усиливает lock contention?

38. Как connection pool связан с isolation?

39. Почему pool должен reset-ить isolation после возврата connection?

40. Как проверить текущий isolation level в PostgreSQL?

41. Как проверить текущий isolation level в MySQL?

42. Как проверить текущий isolation level в Oracle?

43. Почему Spring `Isolation.DEFAULT` опасен в multi-DB продукте?

44. Почему isolation на inner method не работает при self-invocation?

45. Почему `REQUIRES_NEW` может применить другой isolation, но нагрузить connection pool?

46. Что будет, если метод с `SERIALIZABLE` присоединился к outer RC transaction?

47. Как `validateExistingTransaction` помогает поймать mismatch isolation?

48. Как написать concurrency test на write skew?

49. Почему Testcontainers лучше embedded DB для isolation tests?

50. Какие вопросы ты задашь команде перед изменением isolation level в production?

---

## Шпаргалка на 30 секунд

- Isolation = видимость чужих транзакций плюс предотвращаемые anomalies.

- ANSI levels полезны как словарь, но Senior обязан знать lost update, read skew, write skew и разницу СУБД.

- PostgreSQL RC = snapshot на statement, RR = snapshot на transaction, Serializable = SSI плюс возможный `40001`.

- MySQL InnoDB RR default, но механика включает consistent reads, locking reads, gap locks и next-key locks.

- Snapshot isolation не равно Serializable: write skew возможен.

- В Spring isolation работает только при создании новой physical transaction; self-invocation и join existing transaction ломают ожидания.

- Сильная изоляция без retry policy — источник intermittent production 500.

- Защищай инварианты физически: constraints, locks, version columns, exclusion constraints, serializable with retry.

---

## Что почитать дальше

### Official / primary

1. [PostgreSQL Documentation — Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html) — точная семантика PostgreSQL `READ COMMITTED`, `REPEATABLE READ`, `SERIALIZABLE`, включая SSI.

2. [PostgreSQL Documentation — Serialization Failure Handling](https://www.postgresql.org/docs/current/mvcc-serialization-failure-handling.html) — как правильно обрабатывать `40001` и почему retry должен быть на уровне всей транзакции.

3. [Spring Framework Reference — Using `@Transactional`](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html) — как Spring применяет transaction metadata, включая isolation и propagation.

4. [MySQL 8.4 Reference — InnoDB Transaction Isolation Levels](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html) — чем InnoDB отличается от PostgreSQL по consistent reads, locking reads и gap locks.

5. [Oracle Database Concepts — Data Concurrency and Consistency](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/data-concurrency-and-consistency.html) — read consistency, locking и Oracle-specific behavior.

### Русские ресурсы

1. [Postgres Professional на Хабре — MVCC-1. Изоляция](https://habr.com/ru/companies/postgrespro/articles/442804/) — один из лучших русскоязычных разборов MVCC и уровней изоляции в PostgreSQL.

2. [Postgres Professional docs — MVCC introduction](https://postgrespro.ru/docs/postgresql/current/mvcc-intro) — русская версия документации PostgreSQL про MVCC и concurrency control.

3. [Хабр — уровни изоляции транзакций, сравнение СУБД](https://habr.com/ru/articles/961134/) — полезно как обзор различий PostgreSQL, MySQL, Oracle и других СУБД; проверять важные детали по official docs.

4. [YouTube: PostgreSQL, MVCC, транзакции, блокировки, уровни изоляции](https://www.youtube.com/watch?v=tvH3EsphPVM) — русскоязычное видео для визуального закрепления MVCC/locks/isolation.

### English deep dive

1. [Serializable Snapshot Isolation in PostgreSQL — Ports, Grittner](https://arxiv.org/abs/1208.4179) — paper по SSI в PostgreSQL, если нужно понимать serializable глубже обычной документации.

2. [Vlad Mihalcea — Write Skew anomaly](https://vladmihalcea.com/write-skew-2pl-mvcc/) — практический разбор write skew через MVCC и locks.

3. [Vlad Mihalcea — Lost Update phenomena](https://vladmihalcea.com/a-beginners-guide-to-database-locking-and-the-lost-update-phenomena/) — хорошо связывает isolation, locking и ORM-level bugs.

4. [YouTube: Transactions and Concurrency Control Patterns by Vlad Mihalcea](https://www.youtube.com/watch?v=onYjxRcToto) — доклад для backend-инженеров про транзакции, locks, MVCC и concurrency patterns.

---

## Недостающие смежные темы

- [[07_Databases/MVCC|MVCC]] — база для понимания snapshots, visibility и why readers do not block writers.

- [[07_Databases/Locks and Deadlocks in DB|Locks and Deadlocks in DB]] — нужен для `SELECT FOR UPDATE`, lock waits, deadlocks, gap locks и production diagnostics.

- [[06_Spring_Enterprise/Spring Transactions|Spring Transactions]] — связывает isolation с `TransactionInterceptor`, rollback rules и AOP proxy.

- [[06_Spring_Enterprise/Transaction Propagation|Transaction Propagation]] — isolation без propagation даёт неполную картину; важно понимать join/new physical transaction.

- JPA Hibernate Locking — отдельная тема про `@Version`, optimistic/pessimistic locking, flush timing и lost updates.

- PostgreSQL Constraints and Exclusion Constraints — практический способ защищать invariants вместо ручных проверок.

- [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]] — нужен, чтобы не держать DB transaction во время remote calls и messaging side effects.

- [[06_Spring_Enterprise/Testcontainers|Testcontainers]] — лучший способ писать реальные concurrency tests против настоящей СУБД.
