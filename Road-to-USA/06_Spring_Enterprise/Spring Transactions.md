---
type: skill
area: Spring
level: senior
status: repeat
current_score: 4
target_score: 5
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - spring
related:
---
# Spring Transactions

## TL;DR

Spring Transactions — это не «аннотация для сохранения в БД», а механизм управления границей атомарности: открыть транзакцию, привязать JDBC connection / JPA `EntityManager` к текущему потоку, выполнить бизнес-операцию, затем сделать commit или rollback.

На Senior-уровне важно понимать не только `@Transactional`, а весь механизм: proxy, `TransactionInterceptor`, `PlatformTransactionManager`, propagation, isolation, rollback rules, `ThreadLocal`, connection pool, JPA flush и то, почему транзакция не должна обнимать внешние HTTP/Kafka-вызовы.

Версия в этой заметке: Spring Framework 6.2/7.x, Spring Boot 3.5/4.x, Spring Data JPA 3.x/4.x, Hibernate 6.x/7.x, Java 21–25.

---

## Mental model

Представь склад, где кладовщик выдаёт тебе тележку и ключ от одной рабочей зоны.

Пока у тебя есть тележка, все изменения по накладной складываются в одну операцию: взял товар, переложил, проверил остаток, записал результат. Если в конце всё нормально — кладовщик закрывает накладную и фиксирует изменения. Если что-то пошло не так — накладная аннулируется, а склад возвращается в состояние до операции.

В Spring роль кладовщика выполняет `PlatformTransactionManager`. Тележка — это JDBC connection или JPA `EntityManager`. Накладная — физическая транзакция в БД. `@Transactional` — правило, по которому proxy решает: открыть новую накладную, присоединиться к существующей или временно отложить текущую.

> [!warning] Где ломается модель

> - Если ты пошёл в соседний отдел напрямую, минуя кладовщика, новая накладная не открылась — это self-invocation через `this.method()`.

> - Если ты держишь тележку, пока звонишь поставщику 3 секунды, другие сотрудники ждут свободные тележки — это long transaction с внешним HTTP-вызовом внутри.

> - Если внутри одной накладной маленький шаг пометил её как испорченную, внешняя операция уже не может честно закрыться commit-ом — это rollback-only и `UnexpectedRollbackException`.

> - Если ты просишь отдельную тележку внутри уже открытой накладной, склад должен иметь лишние тележки — это `REQUIRES_NEW` и риск connection pool exhaustion.

> - Если два склада разные, одна накладная не делает их автоматически согласованными — это проблема distributed transactions, outbox/saga, а не обычного `@Transactional`.

---

## Как это работает внутри

### Главная карта

```mermaid

flowchart TD

    A[Client calls Spring bean] --> B[AOP proxy]

    B --> C[TransactionInterceptor]

    C --> D[Read TransactionAttribute]

    D --> E{Existing transaction?}

    E -->|No| F[Open transaction via PlatformTransactionManager]

    E -->|Yes| G[Apply propagation rule]

    F --> H[Bind resources to thread]

    G --> H

    H --> I[Invoke target method]

    I --> J{Return or exception?}

    J -->|Return| K[Flush if needed]

    K --> L[Commit]

    J -->|Exception| M[Check rollback rules]

    M -->|Rollback| N[Rollback or mark rollback-only]

    M -->|Commit| L

    L --> O[Unbind resources]

    N --> O

```

Spring transactions состоят из четырёх слоёв:

1. `@Transactional` — декларативная metadata: propagation, isolation, timeout, readOnly, rollback rules, transaction manager.

2. [[06_Spring_Enterprise/Spring AOP|Spring AOP]] proxy — перехватывает внешний вызов метода Spring bean.

3. `TransactionInterceptor` — читает metadata, решает что делать с транзакцией, вызывает бизнес-метод.

4. `PlatformTransactionManager` — конкретно открывает, commit-ит и rollback-ит транзакцию для JDBC, JPA, JTA, R2DBC.

---

### Что происходит при вызове `@Transactional` метода

```mermaid

sequenceDiagram

    participant C as Caller

    participant P as Spring Proxy

    participant TI as TransactionInterceptor

    participant TM as PlatformTransactionManager

    participant TS as TransactionSynchronizationManager

    participant DB as DB Connection / EntityManager

    participant T as Target Service



    C->>P: orderService.placeOrder()

    P->>TI: invoke within interceptor chain

    TI->>TM: getTransaction(attribute)

    TM->>DB: acquire resource if needed

    TM->>TS: bind resource to current thread

    TI->>T: call target method

    T->>DB: repository/JPA/JDBC operations

    DB-->>T: result

    T-->>TI: return or throw

    alt success

        TI->>TM: commit(status)

    else rollback rule matched

        TI->>TM: rollback(status)

    end

    TM->>TS: unbind resource

    TI-->>P: result or exception

    P-->>C: result or exception

```

Порядок в обычном servlet-приложении:

1. Другой bean вызывает public method на Spring bean.

2. Вызов попадает в proxy, а не сразу в target object.

3. `TransactionInterceptor` находит `TransactionAttribute` из `@Transactional`.

4. `PlatformTransactionManager#getTransaction()` проверяет, есть ли текущая транзакция.

5. Propagation решает: присоединиться, открыть новую, запретить выполнение, suspend текущую или выполнить без транзакции.

6. Для новой транзакции Spring получает connection / `EntityManager`, выставляет параметры и привязывает ресурс к текущему thread через `TransactionSynchronizationManager`.

7. Репозитории внутри метода берут тот же ресурс из thread-bound context.

8. На нормальном выходе Spring делает flush/commit.

9. На exception Spring сверяет rollback rules.

10. После commit/rollback ресурсы отвязываются от thread и возвращаются в pool.

> [!tip] Senior shortcut

> `@Transactional` — это AOP advice вокруг метода. Всё, что не проходит через proxy, не получает transactional semantics.

---

### Участники механизма

| Компонент                           | Роль                                      | Что важно на Senior                                      |
| ----------------------------------- | ----------------------------------------- | -------------------------------------------------------- |
| `@Transactional`                    | Описывает transaction attributes          | Это metadata, сама она ничего не открывает               |
| `TransactionInterceptor`            | Выполняет around-advice                   | Решает commit/rollback после метода                      |
| `PlatformTransactionManager`        | Абстракция над конкретным transaction API | JDBC, JPA, JTA, R2DBC работают по-разному                |
| `TransactionStatus`                 | Состояние текущей logical transaction     | Может быть rollback-only                                 |
| `TransactionSynchronizationManager` | ThreadLocal-хранилище ресурсов            | Транзакция не переезжает сама в другой thread            |
| `TransactionTemplate`               | Programmatic transaction API              | Полезен для точных границ внутри метода                  |
| `TransactionSynchronization`        | Hooks вокруг commit/rollback              | Основа для after-commit событий и outbox-подобной логики |

---

### Physical transaction vs logical transaction

В Spring есть важное разделение:

- physical transaction — реальная транзакция в БД на connection;

- logical transaction — Spring scope, созданный для каждого `@Transactional` метода.

При `Propagation.REQUIRED` несколько logical transactions могут мапиться на одну physical transaction.

```mermaid

flowchart LR

    A[outer @Transactional REQUIRED] --> P[(Physical DB Transaction)]

    B[inner @Transactional REQUIRED] --> P

    C[inner2 @Transactional REQUIRED] --> P

```

Если внутренний logical scope пометил transaction как rollback-only, внешний scope всё ещё может дойти до `commit()`. Но честного commit уже не будет. Spring выбросит `UnexpectedRollbackException`, чтобы внешний caller не думал, что изменения сохранены.

> [!danger] Senior trap

> `UnexpectedRollbackException` — не случайность. Это сигнал: кто-то внутри общей physical transaction пометил её rollback-only, а внешний код попытался commit.

---

### Значения `@Transactional` по умолчанию

| Настройка           | Default                      | Что это значит                                           |
| ------------------- | ---------------------------- | -------------------------------------------------------- |
| `propagation`       | `REQUIRED`                   | Присоединиться к текущей транзакции или создать новую    |
| `isolation`         | `DEFAULT`                    | Использовать уровень изоляции БД/драйвера                |
| `readOnly`          | `false`                      | Обычная read-write транзакция                            |
| `timeout`           | default transaction system   | Часто не задан явно                                      |
| rollback            | `RuntimeException` и `Error` | Checked exceptions по умолчанию не откатывают транзакцию |
| transaction manager | auto-detected / specified    | При нескольких manager-ах нужно уточнять                 |

---

### Propagation: что реально означает

| Propagation     | Если транзакции нет      | Если транзакция есть            | Типичный use case                                  | Senior-риск                                           |
| --------------- | ------------------------ | ------------------------------- | -------------------------------------------------- | ----------------------------------------------------- |
| `REQUIRED`      | Создать новую            | Участвовать в текущей           | Основная бизнес-операция                           | rollback-only внутри ломает внешний commit            |
| `REQUIRES_NEW`  | Создать новую            | Suspend текущую и создать новую | Audit log, outbox attempt, независимая запись      | Нужна дополнительная connection; риск pool exhaustion |
| `NESTED`        | Создать новую            | Savepoint внутри текущей        | Частичный rollback внутри одной DB transaction     | Работает не везде; зависит от JDBC savepoints         |
| `SUPPORTS`      | Выполнить без транзакции | Участвовать в текущей           | Read method, который может быть частью larger flow | Поведение меняется от caller-а                        |
| `MANDATORY`     | Ошибка                   | Участвовать в текущей           | Метод обязан быть частью внешней транзакции        | Падает вне transaction boundary                       |
| `NOT_SUPPORTED` | Без транзакции           | Suspend текущую                 | Долгий read/remote call вне tx                     | Легко потерять consistency assumptions                |
| `NEVER`         | Без транзакции           | Ошибка                          | Защитный запрет transaction context                | Редко нужен, но полезен для guardrail                 |

---

### Isolation: что контролирует Spring, а что контролирует БД

Spring передаёт желаемый isolation level в transaction manager. Реальную семантику даёт конкретная БД и её MVCC/locking model.

| Isolation          | От чего защищает                          | От чего не всегда защищает                  | Когда думать об этом                             |
| ------------------ | ----------------------------------------- | ------------------------------------------- | ------------------------------------------------ |
| `DEFAULT`          | Как настроена БД                          | Зависит от БД                               | Почти всегда стартовая точка                     |
| `READ_UNCOMMITTED` | Почти ни от чего                          | Dirty read возможен там, где поддерживается | В enterprise backend почти никогда               |
| `READ_COMMITTED`   | Dirty read                                | Non-repeatable read, phantom read           | PostgreSQL default; частый баланс                |
| `REPEATABLE_READ`  | Dirty + non-repeatable read               | Write skew / phantom зависит от БД          | MySQL InnoDB default; отчёты/consistent reads    |
| `SERIALIZABLE`     | Максимальная изоляция на уровне SQL model | Цена в retries, aborts, locks               | Финансовые инварианты, редкие критичные операции |

> [!warning] Не заучивай таблицу как абсолют

> `REPEATABLE_READ` в PostgreSQL и MySQL InnoDB — не одно и то же поведение во всех деталях. На Senior-собесе нормальный ответ: Spring задаёт intent, но guarantees проверяются по конкретной БД.

---

### Rollback rules

По умолчанию Spring делает rollback только на `RuntimeException` и `Error`. Checked exception не откатывает транзакцию, если не указать `rollbackFor`.

```java

package demo.tx.rollback;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class DocumentService {



    @Transactional(rollbackFor = DocumentExportException.class)

    public void exportDocument() throws DocumentExportException {

        throw new DocumentExportException("export failed");

    }

}



class DocumentExportException extends Exception {

    DocumentExportException(String message) {

        super(message);

    }

}

```

> [!danger] Частая production-ошибка

> Метод кидает checked exception, API возвращает ошибку, бизнес думает «операция откатилась», но БД получила commit. Это один из самых частых follow-up вопросов по `@Transactional`.

---

### JPA/Hibernate: persistence context, dirty checking, flush

В JPA транзакция обычно связана с `EntityManager` и persistence context.

Упрощённо:

1. В начале transaction scope Spring создаёт или привязывает `EntityManager`.

2. Entity, загруженные через JPA, становятся managed.

3. Изменения managed entity отслеживаются через dirty checking.

4. SQL может уйти не сразу, а при flush: перед query, перед commit или при явном `flush()`.

5. На commit Hibernate flush-ит изменения, БД фиксирует транзакцию.

```java

package demo.tx.jpa;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class ProfileService {

    private final UserRepository users;



    public ProfileService(UserRepository users) {

        this.users = users;

    }



    @Transactional

    public void rename(long userId, String newName) {

        User user = users.getById(userId);

        user.rename(newName);

    }

}



interface UserRepository {

    User getById(long id);

}



class User {

    private String name;



    void rename(String newName) {

        this.name = newName;

    }

}

```

Здесь нет `users.save(user)`, но в JPA это может быть нормально: managed entity будет сохранена через dirty checking на flush/commit. В Spring Data repository abstraction `save()` всё равно часто оставляют ради консистентного стиля и поддержки detached/new entity flows.

---

### `readOnly = true`

`readOnly = true` — это не универсальный «ускоритель» и не железная защита от записи.

| Уровень                      | Что может произойти                                                                |
| ---------------------------- | ---------------------------------------------------------------------------------- |
| Spring transaction attribute | Transaction manager видит read-only hint                                           |
| JDBC connection              | Может вызвать `Connection#setReadOnly(true)`                                       |
| Hibernate                    | Может менять flush mode / dirty checking behavior                                  |
| Database                     | Может уважать или игнорировать read-only intent в зависимости от БД/driver/manager |
| Код                          | Всё ещё может попытаться изменить объект                                           |

> [!tip] Практическое правило

> Используй `readOnly = true` на query/service methods, где это отражает контракт. Не продавай это как гарантированное ускорение или security boundary.

---

### Transactions и threads

В обычном servlet stack Spring transaction context привязан к текущему потоку через `ThreadLocal`.

```mermaid

flowchart TD

    A[Thread-1: @Transactional method] --> B[TransactionSynchronizationManager]

    B --> C[Bound JDBC Connection]

    A --> D[@Async call]

    D --> E[Thread-2]

    E --> F[No same ThreadLocal transaction]

```

Это значит:

- `@Async` не продолжает текущую транзакцию автоматически;

- `new Thread(...)` внутри транзакции не получает её context;

- parallel stream внутри transaction boundary почти всегда плохая идея;

- reactive stack использует другой механизм context propagation, там нужен `TransactionalOperator`/reactive transaction manager.

---

### Declarative vs programmatic transactions

| Подход                              | Когда использовать                       | Плюсы                                                  | Минусы                                |
| ----------------------------------- | ---------------------------------------- | ------------------------------------------------------ | ------------------------------------- |
| `@Transactional`                    | Обычные service boundaries               | Читаемо, стандартно, меньше boilerplate                | Proxy/self-invocation/order pitfalls  |
| `TransactionTemplate`               | Нужно точно отделить кусок внутри метода | Явные границы, удобно для after-commit/outbox patterns | Код зависит от Spring transaction API |
| `TransactionalOperator`             | Reactive flows                           | Работает с Reactor context                             | Требует реактивного мышления          |
| Direct `PlatformTransactionManager` | Framework/infrastructure код             | Максимальный контроль                                  | Больше boilerplate и ошибок           |

Пример, где `TransactionTemplate` честнее аннотации:

```java

package demo.tx.template;



import org.springframework.stereotype.Service;

import org.springframework.transaction.support.TransactionTemplate;



@Service

public class ImportService {

    private final TransactionTemplate tx;

    private final ImportRepository repository;



    public ImportService(TransactionTemplate tx, ImportRepository repository) {

        this.tx = tx;

        this.repository = repository;

    }



    public void importRows(Iterable<String> rows) {

        for (String row : rows) {

            tx.executeWithoutResult(status -> repository.save(row));

        }

    }

}



interface ImportRepository {

    void save(String row);

}

```

Здесь видно: каждая строка импортируется в отдельной транзакции. Нет self-invocation, нет скрытого `REQUIRES_NEW` внутри того же класса.

---

### Несколько transaction managers

Когда в приложении одна БД, Spring Boot обычно сам выбирает transaction manager. Когда их несколько, guessing становится опасным.

| Ситуация                             | Что делать                                                |
| ------------------------------------ | --------------------------------------------------------- |
| Одна relational DB через JPA         | Обычно `JpaTransactionManager` auto-configured            |
| JDBC без JPA                         | `JdbcTransactionManager` / `DataSourceTransactionManager` |
| Две БД без distributed transaction   | Явно указывать manager и границы consistency              |
| JPA + Kafka                          | Не считать это одной ACID-транзакцией автоматически       |
| Нужен atomic commit across resources | JTA/XA или пересмотр архитектуры через outbox/saga        |
| Reactive R2DBC                       | `R2dbcTransactionManager` и `TransactionalOperator`       |

```java

package demo.tx.multi;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class BillingService {



    @Transactional(transactionManager = "billingTransactionManager")

    public void charge() {

        // billing database operation

    }

}

```

> [!danger] Senior trap

> Две `@Transactional` операции в двух разных БД не становятся атомарными только потому, что обе аннотированы. Это две разные транзакции, если нет JTA/XA или другой координации.

---

### Events внутри транзакций

Обычный `ApplicationEventPublisher#publishEvent()` не ждёт commit как бизнес-событие. Если надо выполнить обработчик только после успешного commit, используй `@TransactionalEventListener(phase = AFTER_COMMIT)`.

```java

package demo.tx.events;



import org.springframework.context.ApplicationEventPublisher;

import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;

import org.springframework.transaction.event.TransactionPhase;

import org.springframework.transaction.event.TransactionalEventListener;

import org.springframework.stereotype.Component;



@Service

public class OrderService {

    private final ApplicationEventPublisher events;



    public OrderService(ApplicationEventPublisher events) {

        this.events = events;

    }



    @Transactional

    public void createOrder(long orderId) {

        events.publishEvent(new OrderCreated(orderId));

    }

}



record OrderCreated(long orderId) {}



@Component

class OrderEventHandler {

    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)

    public void afterCommit(OrderCreated event) {

        System.out.println("committed order " + event.orderId());

    }

}

```

Это полезно для локальных after-commit actions. Для надёжной отправки сообщений в Kafka/RabbitMQ лучше [[08_Integration_Kafka_Redis/Outbox Pattern|Transactional Outbox]], потому что listener после commit всё ещё может упасть между commit БД и публикацией наружу.

---

### Spring transactions в тестах

`@Transactional` на Spring test class обычно означает: тестовый метод выполняется в transaction, а после теста Spring делает rollback.

Это удобно для чистоты БД, но может скрывать баги:

| Риск                                                               | Почему                                                  |
| ------------------------------------------------------------------ | ------------------------------------------------------- |
| Не проверяется настоящий commit                                    | Тест всегда rollback-ится                               |
| Hibernate flush может не произойти до assert                       | Ошибка constraint может всплыть позже                   |
| Test transaction и app transaction смешиваются                     | Propagation в тестах может вести себя не как production |
| `@SpringBootTest` + `@Transactional` может давать false confidence | API в production commit-ит, тест rollback-ит            |

> [!tip] Практика

> Для transaction behavior тестируй с реальной БД через Testcontainers и явно проверяй commit/rollback. Иногда лучше не ставить `@Transactional` на integration test, а чистить данные через SQL/containers.

---

## Senior answer (30-60 секунд на собесе)

Spring Transactions — это абстракция над transaction management, где `@Transactional` через AOP proxy подключает `TransactionInterceptor`, а тот через `PlatformTransactionManager` открывает, присоединяет, commit-ит или rollback-ит транзакцию.

В production это нужно, чтобы явно задать atomic boundary бизнес-операции: например, создать заказ, позиции заказа и outbox-запись в одной БД-транзакции. Внутри Spring привязывает connection или `EntityManager` к текущему thread через `TransactionSynchronizationManager`, а репозитории используют этот thread-bound resource.

Ломается на self-invocation, private/final methods, checked exceptions без `rollbackFor`, проглоченных исключениях, длинных транзакциях с HTTP calls, неверном propagation, `REQUIRES_NEW` при маленьком connection pool и ожидании, что одна аннотация решает distributed consistency. Trade-off: декларативные транзакции дают чистый код и единый механизм, но делают границы неявными и зависят от proxy/lifecycle. Не стоит использовать `@Transactional` как универсальную обёртку вокруг всего метода, вокруг remote calls, на controller layer, для distributed workflows и там, где нужна явная orchestration через outbox/saga.

---

## Production case

### Симптом

В order-service после роста нагрузки начали появляться:

- p95 latency вырос с 180 ms до 2.5 s;

- HikariCP периодически отдавал timeout на получение connection;

- в PostgreSQL появились долгие lock waits;

- Kafka consumer lag рос во время пиков;

- в логах были `CannotCreateTransactionException` и редкие deadlock retries.

### Исходный код

```java

package demo.tx.production.bad;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class OrderService {

    private final OrderRepository orders;

    private final PaymentClient paymentClient;

    private final KafkaPublisher kafkaPublisher;



    public OrderService(OrderRepository orders, PaymentClient paymentClient, KafkaPublisher kafkaPublisher) {

        this.orders = orders;

        this.paymentClient = paymentClient;

        this.kafkaPublisher = kafkaPublisher;

    }



    @Transactional

    public void placeOrder(long orderId) {

        orders.reserveStock(orderId);

        paymentClient.charge(orderId);

        orders.markPaid(orderId);

        kafkaPublisher.publishOrderPaid(orderId);

    }

}



interface OrderRepository {

    void reserveStock(long orderId);

    void markPaid(long orderId);

}



interface PaymentClient {

    void charge(long orderId);

}



interface KafkaPublisher {

    void publishOrderPaid(long orderId);

}

```

### Гипотезы

Сначала проверяли:

- медленные SQL-запросы;

- нехватку CPU;

- медленный Kafka broker;

- плохие indexes;

- GC pauses;

- rate limit payment provider;

- connection leak.

### Как проверяли

1. Включили Hikari metrics: active/idle/pending connections, acquire time.

2. Посмотрели PostgreSQL `pg_stat_activity` и lock waits.

3. Добавили tracing spans вокруг SQL, payment HTTP call и Kafka publish.

4. Включили DEBUG/TRACE для transaction interceptor на staging.

5. Сравнили duration всей transaction boundary с duration SQL.

6. Проверили thread dumps во время пика.

### Root cause

`@Transactional` обнимал не только операции БД, но и внешний payment HTTP call + Kafka publish. Пока payment provider отвечал 500–1500 ms, JDBC connection оставалась привязанной к thread и не возвращалась в pool. При нагрузке это вызывало очередь за connection, lock wait и cascading latency.

Дополнительно Kafka publish внутри transaction не давал атомарности с БД: если БД commit прошёл, а publish упал — событие потеряно. Если publish прошёл, а БД rollback — наружу ушло ложное событие.

### Фикс

Границу транзакции сузили до локальной атомарной операции в БД. Интеграцию с внешним миром перевели на outbox.

```java

package demo.tx.production.good;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class OrderService {

    private final OrderRepository orders;

    private final PaymentClient paymentClient;



    public OrderService(OrderRepository orders, PaymentClient paymentClient) {

        this.orders = orders;

        this.paymentClient = paymentClient;

    }



    public void placeOrder(long orderId) {

        paymentClient.charge(orderId);

        confirmPaid(orderId);

    }



    @Transactional

    public void confirmPaid(long orderId) {

        orders.reserveStock(orderId);

        orders.markPaid(orderId);

        orders.insertOutboxEvent(orderId, "ORDER_PAID");

    }

}



interface OrderRepository {

    void reserveStock(long orderId);

    void markPaid(long orderId);

    void insertOutboxEvent(long orderId, String type);

}



interface PaymentClient {

    void charge(long orderId);

}

```

Отдельный outbox publisher читает committed outbox rows и публикует в Kafka с retry/idempotency.

```mermaid

flowchart LR

    A[HTTP request] --> B[Payment call outside DB tx]

    B --> C[@Transactional DB update]

    C --> D[orders table]

    C --> E[outbox table]

    E --> F[Outbox publisher]

    F --> G[Kafka]

```

### Как предотвратили повтор

- Добавили code review rule: remote calls не выполняются внутри DB transaction без явного обоснования.

- Добавили метрику transaction duration отдельно от SQL duration.

- Настроили alert на Hikari `pending > 0` и высокий connection acquire time.

- Добавили интеграционный тест на outbox: событие появляется только после commit.

- Ввели архитектурное правило: `@Transactional` принадлежит application/service layer, но не controller и не API client layer.

- Для критичных операций добавили idempotency keys и retry policy.

> [!success] Главный вывод

> Транзакционная граница должна покрывать минимальный локальный consistency boundary. Она не должна становиться «мешком», куда сложили БД, HTTP, Kafka и тяжёлую бизнес-оркестрацию.

---

## Что упускают на Middle, но обязаны знать на Senior

### 1. Logical и physical transactions — разные вещи

Middle обычно говорит: «метод в транзакции». Senior уточняет: каждый `@Transactional` метод создаёт logical scope, но несколько scopes могут жить в одной physical DB transaction. Поэтому внутренний rollback-only может сломать внешний commit через `UnexpectedRollbackException`.

---

### 2. Propagation — это не список enum-ов, а управление ресурсами

`REQUIRES_NEW` не просто «новая транзакция». Это suspend outer transaction + новая physical transaction + новая connection. Если 50 threads держат outer transaction и каждый ждёт `REQUIRES_NEW`, pool может закончиться.

---

### 3. Транзакция привязана к thread

В imperative Spring transaction context хранится в `TransactionSynchronizationManager`. Поэтому `@Async`, manual threads, parallel streams и некоторые callbacks не наследуют transaction context автоматически.

---

### 4. Rollback rules завязаны на тип exception и на то, долетело ли exception до proxy

Если exception поймали и не пробросили через transactional boundary, proxy не узнает, что нужно rollback. Если кинули checked exception без `rollbackFor`, default будет commit.

---

### 5. JPA flush не равен commit

SQL может выполниться до commit: перед query, на explicit flush, на transaction completion. Constraint violation может прилететь не там, где ты вызвал repository method. Senior обязан понимать dirty checking и flush timing.

---

### 6. `readOnly = true` — hint, а не абсолютная гарантия

В одном стеке это может менять Hibernate flush mode, в другом — выставлять read-only на JDBC connection, в третьем — быть почти только metadata. Надо знать конкретный transaction manager и БД.

---

### 7. `@Transactional` не решает distributed consistency

БД + Kafka, две БД, БД + remote payment API — это не одна ACID-транзакция. На Senior/Lead уровне ожидают outbox, saga, idempotency, retries, compensation и понимание trade-offs XA/JTA.

---

### 8. OSIV меняет границы persistence context

Open Session In View может позволить lazy loading после service transaction, но платой будут скрытые SQL в web layer, длиннее удержание persistence context и N+1, которые сложнее заметить.

---

## Типичные ошибки и антипаттерны

### 1. Self-invocation: метод есть, транзакции нет

Плохо:

```java

package demo.tx.bad.self;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class UserImportService {



    public void importAll(Iterable<String> names) {

        for (String name : names) {

            importOne(name);

        }

    }



    @Transactional

    public void importOne(String name) {

        System.out.println("saving " + name);

    }

}

```

Почему ломается: `importAll()` вызывает `importOne()` через `this`, proxy не участвует, `TransactionInterceptor` не вызывается.

Лучше вынести `importOne` в отдельный bean или использовать `TransactionTemplate`.

---

### 2. Checked exception не откатывает транзакцию

Плохо:

```java

package demo.tx.bad.checked;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class InvoiceService {



    @Transactional

    public void createInvoice() throws InvoiceException {

        throw new InvoiceException("cannot create invoice");

    }

}



class InvoiceException extends Exception {

    InvoiceException(String message) {

        super(message);

    }

}

```

Почему ломается: checked exception по умолчанию не вызывает rollback.

Правильно:

```java

package demo.tx.good.checked;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class InvoiceService {



    @Transactional(rollbackFor = InvoiceException.class)

    public void createInvoice() throws InvoiceException {

        throw new InvoiceException("cannot create invoice");

    }

}



class InvoiceException extends Exception {

    InvoiceException(String message) {

        super(message);

    }

}

```

---

### 3. Проглотили exception и удивились commit-у

Плохо:

```java

package demo.tx.bad.swallow;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class RegistrationService {

    private final AuditService audit;



    public RegistrationService(AuditService audit) {

        this.audit = audit;

    }



    @Transactional

    public void register() {

        try {

            audit.writeAudit();

        } catch (RuntimeException e) {

            System.out.println("audit failed, continue");

        }

    }

}



interface AuditService {

    void writeAudit();

}

```

Почему ломается: если `audit.writeAudit()` участвовал в той же transaction и exception прошёл через transactional boundary внутри, transaction могла стать rollback-only. Внешний метод поймал exception и продолжил, но commit закончится `UnexpectedRollbackException`. Если exception вообще не дошёл до proxy, rollback может не произойти.

Лучше явно разделить audit через `REQUIRES_NEW`, outbox или не глушить ошибку без решения по consistency.

---

### 4. `REQUIRES_NEW` в цикле без понимания pool size

Плохо:

```java

package demo.tx.bad.requiresnew;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Propagation;

import org.springframework.transaction.annotation.Transactional;



@Service

public class AuditService {



    @Transactional(propagation = Propagation.REQUIRES_NEW)

    public void writeAudit(String message) {

        System.out.println(message);

    }

}

```

Сам по себе код не всегда плохой. Плохо, когда он вызывается из активной outer transaction в большом количестве concurrent requests. Outer transaction держит одну connection, inner `REQUIRES_NEW` просит вторую. Pool должен быть рассчитан на это.

---

### 5. Внешний HTTP-вызов внутри DB transaction

Плохо:

```java

package demo.tx.bad.remote;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class ShippingService {

    private final ShipmentRepository shipments;

    private final CarrierClient carrier;



    public ShippingService(ShipmentRepository shipments, CarrierClient carrier) {

        this.shipments = shipments;

        this.carrier = carrier;

    }



    @Transactional

    public void ship(long orderId) {

        shipments.create(orderId);

        carrier.createLabel(orderId);

        shipments.markLabelCreated(orderId);

    }

}



interface ShipmentRepository {

    void create(long orderId);

    void markLabelCreated(long orderId);

}



interface CarrierClient {

    void createLabel(long orderId);

}

```

Почему ломается: connection и locks удерживаются во время сети. Плюс remote side effect нельзя rollback-нуть вместе с БД.

Лучше: разделить локальную транзакцию, remote call, outbox/saga/compensation.

---

### 6. `@Transactional` на `private` методе

Плохо:

```java

package demo.tx.bad.privatecase;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class TokenService {



    public void rotate() {

        saveToken();

    }



    @Transactional

    private void saveToken() {

        System.out.println("save token");

    }

}

```

Почему ломается: proxy не перехватывает private method как внешний method call.

---

### 7. `@Transactional` на controller layer

Плохо:

```java

package demo.tx.bad.controller;



import org.springframework.transaction.annotation.Transactional;

import org.springframework.web.bind.annotation.PostMapping;

import org.springframework.web.bind.annotation.RestController;



@RestController

public class OrderController {



    @PostMapping("/orders")

    @Transactional

    public String create() {

        return "ok";

    }

}

```

Почему плохо: web layer начинает определять DB consistency boundary. Легко случайно включить validation, serialization, security, remote calls и response building внутрь transaction duration.

Лучше: controller тонкий, transaction boundary на application service.

---

### 8. Надежда, что `@Transactional` спасёт два разных ресурса

Плохо:

```java

package demo.tx.bad.distributed;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class UserCreatedService {

    private final UserRepository users;

    private final MailClient mail;



    public UserCreatedService(UserRepository users, MailClient mail) {

        this.users = users;

        this.mail = mail;

    }



    @Transactional

    public void createUser(String email) {

        users.insert(email);

        mail.sendWelcome(email);

    }

}



interface UserRepository {

    void insert(String email);

}



interface MailClient {

    void sendWelcome(String email);

}

```

Если mail отправился, а commit БД упал — письмо ушло про пользователя, которого нет. Если БД закоммитилась, а mail упал — пользователь есть, письма нет. Нужны outbox, retry, idempotency, compensation.

---

## Практика руками

1. **Доказать self-invocation.**

   Создай service с `outer()` и `@Transactional inner()`. Внутри `inner()` выведи `TransactionSynchronizationManager.isActualTransactionActive()`. Вызови `outer()` из controller/test. Проверяемый результат: при `this.inner()` транзакции нет; при вызове `inner()` через другой bean — есть.

2. **Поймать checked exception commit.**

   Сделай метод `@Transactional`, который сохраняет запись и кидает checked exception. Проверь через Testcontainers PostgreSQL, что запись осталась. Потом добавь `rollbackFor` и проверь rollback.

3. **Получить `UnexpectedRollbackException`.**

   Сделай outer `@Transactional REQUIRED`, внутри вызови другой bean с `@Transactional REQUIRED`, который кидает `RuntimeException`. Поймай exception во внешнем методе и попробуй продолжить. Проверяемый результат: внешний commit завершится `UnexpectedRollbackException`.

4. **Измерить цену long transaction.**

   Внутри `@Transactional` метода добавь `Thread.sleep(2000)` между двумя SQL. Запусти 50 параллельных запросов с Hikari pool size 10. Проверяемый результат: растёт connection acquire time и появляются pending threads.

5. **Проверить `REQUIRES_NEW` и pool exhaustion.**

   Outer method держит transaction и в цикле вызывает inner `REQUIRES_NEW`. Подними concurrent load. Проверяемый результат: при маленьком pool inner transactions ждут connection.

6. **Проверить JPA flush timing.**

   В transaction измени entity, потом выполни query. Включи SQL logs. Проверяемый результат: Hibernate может flush-нуть изменения до query, ещё до commit.

7. **Сделать outbox минимально.**

   В одной transaction сохрани aggregate + outbox row. Отдельным scheduler-ом публикуй committed rows в fake publisher. Проверяемый результат: если transaction rollback, outbox row не появляется.

8. **Сравнить `@Transactional` test rollback и настоящий commit.**

   Один integration test сделай с `@Transactional`, другой без. Проверь, где реально сработали constraints/commit-visible effects.

---

## Interview questions

### Основные вопросы

1. Что делает `@Transactional` под капотом?

2. Чем `PlatformTransactionManager` отличается от `TransactionInterceptor`?

3. Почему `@Transactional` не работает при self-invocation?

4. Какие default-настройки у `@Transactional`?

5. Почему checked exception по умолчанию не откатывает транзакцию?

6. Что такое propagation и чем `REQUIRED` отличается от `REQUIRES_NEW`?

7. Что такое isolation и почему Spring не может гарантировать одинаковое поведение во всех БД?

8. Что такое `UnexpectedRollbackException` и почему это expected behavior?

9. Почему нельзя держать DB transaction во время HTTP call?

10. Что делает `readOnly = true` и почему это не security boundary?

### Follow-up questions: 50 штук

1. Где именно хранится transaction context в imperative Spring?

2. Что будет, если вызвать `@Transactional` метод из constructor?

3. Что будет, если вызвать `@Transactional` метод из `@PostConstruct`?

4. Почему `private @Transactional` метод не работает?

5. Чем JDK proxy и CGLIB proxy важны для transaction management?

6. Что будет с `@Transactional` на `final` методе при CGLIB proxy?

7. Как Spring выбирает transaction manager, если в context несколько manager-ов?

8. Чем `JpaTransactionManager` отличается от `DataSourceTransactionManager`?

9. Когда нужен `JdbcTransactionManager`?

10. Что такое physical transaction?

11. Что такое logical transaction?

12. Почему inner `REQUIRED` может пометить outer transaction rollback-only?

13. Почему Spring выбрасывает `UnexpectedRollbackException`, а не silently rollback?

14. Что делает `REQUIRES_NEW` с outer transaction?

15. Почему `REQUIRES_NEW` может привести к connection pool exhaustion?

16. Чем `NESTED` отличается от `REQUIRES_NEW`?

17. Почему `NESTED` зависит от savepoints?

18. Что делает `SUPPORTS`?

19. Где уместен `MANDATORY`?

20. Когда `NOT_SUPPORTED` может быть полезен?

21. Почему `NEVER` иногда используют как guardrail?

22. Что означает `Isolation.DEFAULT`?

23. Почему `READ_COMMITTED` в PostgreSQL и `REPEATABLE_READ` в MySQL нельзя сравнивать только по названию?

24. Что такое dirty read?

25. Что такое non-repeatable read?

26. Что такое phantom read?

27. Что такое write skew?

28. Когда стоит использовать `SERIALIZABLE`?

29. Почему при `SERIALIZABLE` надо быть готовым к retry?

30. Что делает Hibernate flush?

31. Когда Hibernate flush может произойти до commit?

32. Почему constraint violation может прилететь не на `save()`, а позже?

33. Почему managed entity может сохраниться без явного `save()`?

34. Что меняет `readOnly = true` в Hibernate?

35. Можно ли писать в БД внутри `readOnly = true`?

36. Почему `@Transactional` на repository и service layer могут конфликтовать по смыслу?

37. Почему transaction boundary обычно должен быть на service/application layer?

38. Что будет, если поставить `@Transactional` на controller?

39. Почему Open Session In View может скрывать transaction mistakes?

40. Как `@Transactional` взаимодействует с `@Async`?

41. Что происходит с transaction context в parallel stream?

42. Как делать transaction management в reactive stack?

43. Когда использовать `TransactionTemplate` вместо `@Transactional`?

44. Что такое `TransactionSynchronization`?

45. Чем `@EventListener` отличается от `@TransactionalEventListener(AFTER_COMMIT)`?

46. Почему after-commit listener не заменяет transactional outbox?

47. Почему БД + Kafka не становятся атомарными от `@Transactional`?

48. Когда JTA/XA оправдан, а когда лучше outbox/saga?

49. Почему `@Transactional` тесты могут давать false confidence?

50. Как бы ты диагностировал production-проблему: Hikari pool exhausted из-за transaction duration?

### Вопросы с подвохом

1. Метод `@Transactional` поймал `RuntimeException` внутри `try/catch` и вернул `OK`. Будет commit или rollback?

2. Внешний метод `@Transactional` вызывает внутренний `@Transactional(REQUIRES_NEW)` в том же классе. Будет новая транзакция?

3. `@Transactional(readOnly = true)` гарантирует, что запись в БД невозможна?

4. Если Kafka publish стоит внутри `@Transactional`, откатится ли Kafka message при rollback БД?

5. Если integration test помечен `@Transactional` и прошёл, означает ли это, что production commit path работает?

6. Если `save()` отработал без ошибки, значит ли это, что данные уже точно в БД и constraint errors невозможны?

7. Если `@Transactional` стоит на interface method, всегда ли он сработает?

8. Можно ли менять isolation level во внутреннем `REQUIRED` методе, который присоединился к уже активной транзакции?

9. Что будет, если `REQUIRES_NEW` используется для audit в каждом request при pool size = request threads?

10. Почему `rollbackFor = Exception.class` не всегда хорошее универсальное решение?

---

## Шпаргалка на 30 секунд

- `@Transactional` работает через [[06_Spring_Enterprise/Spring AOP|Spring AOP]] proxy и `TransactionInterceptor`; self-invocation не работает.

- Default: `REQUIRED`, `DEFAULT` isolation, read-write, rollback на `RuntimeException`/`Error`, checked exceptions не rollback.

- Transaction context в imperative Spring привязан к thread через `TransactionSynchronizationManager`.

- `REQUIRES_NEW` = новая physical transaction и обычно новая connection; можно убить pool.

- `UnexpectedRollbackException` значит: inner scope пометил общую transaction rollback-only, outer попытался commit.

- JPA flush не равен commit; SQL может уйти до commit, constraint может упасть позже.

- Не держи DB transaction во время HTTP/Kafka/долгого CPU; для БД + message broker думай outbox/saga/idempotency.

- `readOnly = true` — hint/contract, а не абсолютная защита от записи.

---

## Что почитать дальше

### Официальные источники

| Источник | Зачем читать |
|---|---|
| [Spring Framework Reference — Transaction Management](https://docs.spring.io/spring-framework/reference/data-access/transaction.html) | Главная карта transaction abstraction: declarative/programmatic, resources, synchronization |
| [Spring Framework Reference — Using `@Transactional`](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html) | Default-настройки, rollback rules, proxy behavior, annotation semantics |
| [Spring Framework Reference — Transaction Propagation](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html) | Самый важный раздел для Senior: `REQUIRED`, `REQUIRES_NEW`, rollback-only, pool exhaustion |
| [Spring Framework Reference — Programmatic Transaction Management](https://docs.spring.io/spring-framework/reference/data-access/transaction/programmatic.html) | `TransactionTemplate` и `TransactionalOperator`, когда аннотации недостаточно |
| [Spring Data JPA Reference — Transactionality](https://docs.spring.io/spring-data/jpa/reference/jpa/transactions.html) | Как transactional semantics накладывается на repositories и query methods |
| [Spring TestContext — Transaction Management](https://docs.spring.io/spring-framework/reference/testing/testcontext-framework/tx.html) | Почему `@Transactional` в тестах — отдельный механизм и источник false confidence |

### Русские ресурсы

| Источник | Зачем читать |
|---|---|
| [Хабр — `@Transactional` в Spring под капотом](https://habr.com/ru/articles/532000/) | Хороший разбор proxy/interceptor/thread-bound механики на русском |
| [Хабр — Spring Data: нюансы `@Transactional`](https://habr.com/ru/articles/567368/) | Rollback, swallowed exceptions, Kotlin edge cases; полезно для собесов |
| [Хабр — Управление транзакциями в Spring: `@Transactional` в деталях](https://habr.com/ru/articles/682362/) | Перевод Marco Behler; нормальная база от JDBC к Spring |
| [Хабр — Используем аннотацию `@Transactional` like a pro](https://habr.com/ru/companies/rosbank/articles/707378/) | Практичный взгляд на thread-local, proxy, async и реальные ловушки |
| [YouTube — Spring Data JPA и Spring Boot 3, Java Enterprise](https://www.youtube.com/watch?v=IDNZAw6-ouc) | Русскоязычная практическая база по JPA/Spring Boot, есть блоки про transactions/isolation |

### Англоязычные ресурсы

| Источник | Зачем читать |
|---|---|
| [Marco Behler — Spring Transaction Management: `@Transactional` In-Depth](https://www.marcobehler.com/guides/spring-transaction-management-transactional-in-depth) | Лучшее объяснение от JDBC fundamentals к Spring proxy model |
| [Vlad Mihalcea — Spring Transaction and Connection Management](https://vladmihalcea.com/spring-transaction-connection-management/) | Production-performance взгляд: connection acquisition, OSIV, Hibernate, Hikari |
| [Baeldung — Transaction Propagation and Isolation in Spring](https://www.baeldung.com/spring-transactional-propagation-isolation) | Удобная шпаргалка по propagation/isolation с примерами |
| [YouTube — High-Performance Java Persistence playlist, Vlad Mihalcea](https://www.youtube.com/playlist?list=PLwZWXcnAr8uecV7Oi3arDBRmQarKg7d65) | Глубина по Hibernate/JPA, transactions, locking, concurrency patterns |

---

## Недостающие смежные темы

- [[06_Spring_Enterprise/Spring AOP|Spring AOP]] — без proxy model невозможно нормально объяснить self-invocation, private/final methods и order interceptors.

- [[06_Spring_Enterprise/Spring Bean Lifecycle|Spring Bean Lifecycle]] — важно понимать, почему `@Transactional` не работает в constructor/`@PostConstruct`.

- [[06_Spring_Enterprise/Spring Boot Autoconfiguration|Spring Boot Autoconfiguration]] — нужно понимать, как Boot выбирает transaction manager и что делать при нескольких datasources.

- [[06_Spring_Enterprise/Spring Testing Strategy|Spring Testing Strategy]] — transaction tests, rollback after test, Testcontainers и false confidence.

- JPA Hibernate Persistence Context — dirty checking, flush, detached/managed entity, lazy loading.

- PostgreSQL Transactions and Isolation — реальные guarantees БД важнее абстрактной enum-таблицы Spring.

- Optimistic and Pessimistic Locking — рядом спрашивают после isolation и lost update.

- Connection Pooling HikariCP — long transactions и `REQUIRES_NEW` часто проявляются как pool exhaustion.

- [[08_Integration_Kafka_Redis/Outbox Pattern|Transactional Outbox]] — главный production-паттерн для БД + Kafka/RabbitMQ без distributed transaction.

- [[08_Integration_Kafka_Redis/Saga Pattern|Saga Pattern]] — когда consistency выходит за пределы одной локальной транзакции.

- Kafka Exactly Once Semantics — важно отличать Kafka transaction от DB transaction и понимать границы EOS.

- Idempotency — обязательна для retries, outbox publisher и payment/order workflows.
