---
type: skill
area: Spring
level: senior
status: repeat
current_score: 3
target_score: 4
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - spring
related:
---

---

# Transaction Propagation

## TL;DR

Transaction Propagation — это правило, как новый `@Transactional`-метод должен вести себя, если вокруг него уже есть активная транзакция: присоединиться, открыть новую, создать savepoint, выполнить без транзакции или упасть.

Главное Senior-понимание: propagation управляет не «аннотацией», а границей logical transaction scope; несколько logical scopes могут сидеть на одной physical database transaction, поэтому rollback-only внутри может взорваться снаружи как `UnexpectedRollbackException`.

Версия в этой заметке: Spring Framework 6.2/7.x, Spring Boot 3.5/4.x, Java 21–25, обычный blocking stack: JDBC/JPA/Hibernate. Для R2DBC/reactive транзакций mental model похожий, но propagation живёт не в `ThreadLocal`, а в reactive context, поэтому это отдельная тема.

---

## Mental model

Представь не «транзакции», а строительную площадку с одним большим бетонным заливом.

`REQUIRED` — это когда несколько бригад работают внутри одного общего заливочного контура. Если одна бригада обнаружила критичный дефект и поставила красную метку «заливку нельзя принимать», остальные могут продолжать работу, но в конце прораб всё равно не подпишет объект. Это `rollback-only` и последующий `UnexpectedRollbackException`.

`REQUIRES_NEW` — это отдельный маленький бетонный контур рядом. Основная заливка временно останавливается, новая бригада берёт отдельный насос, отдельную смесь и подписывает свой участок независимо. Это новая physical transaction и обычно новая DB connection.

`NESTED` — это не отдельная площадка, а контрольная насечка внутри той же заливки. Если локальный участок испорчен, его можно откатить до savepoint, но вся большая заливка остаётся одной physical transaction.

Где метафора ломается так же, как реальный Spring:

> [!warning] Где обычно ошибаются

> - Если бригада вызывает свою внутреннюю функцию напрямую, мимо прораба, новые правила не применяются — это self-invocation и обход [[06_Spring_Enterprise/Spring AOP|Spring AOP]] proxy.

> - Для `REQUIRES_NEW` нужен второй насос, пока первый удерживает основная работа — это риск connection pool exhaustion.

> - `NESTED` требует, чтобы площадка поддерживала контрольные насечки — это JDBC savepoints, а не универсальная возможность для любого transaction manager.

> - Транзакция не телепортируется в другой город — Spring transaction context не переходит сам в другой thread, другой сервис или Kafka consumer.

---

## Как это работает внутри

### Главная карта

```mermaid

flowchart TD

    A[Client calls Spring proxy] --> B[TransactionInterceptor]

    B --> C{Is transaction active?}

    C --> D[Apply propagation rule]

    D --> E[Join existing tx]

    D --> F[Create new physical tx]

    D --> G[Suspend current tx]

    D --> H[Create savepoint]

    D --> I[Run without tx]

    E --> J[Invoke target method]

    F --> J

    G --> J

    H --> J

    I --> J

    J --> K{Method result}

    K --> L[Commit / mark rollback-only / rollback]

    L --> M[Resume suspended tx if needed]

    M --> N[Return to caller]

```

Spring transaction propagation работает через `TransactionInterceptor`. Когда внешний код вызывает `@Transactional`-метод через Spring proxy, interceptor читает transaction attributes: propagation, isolation, timeout, readOnly, rollback rules, transaction manager. Затем он спрашивает `PlatformTransactionManager`: есть ли уже текущая транзакция и что делать по propagation.

Ключевые слои:

| Слой                        | Что означает                              | Почему важно                                                 |
| --------------------------- | ----------------------------------------- | ------------------------------------------------------------ |
| Logical transaction scope   | Граница одного `@Transactional`-метода    | Может быть несколько logical scopes внутри одной physical tx |
| Physical transaction        | Реальная транзакция в БД/ресурсе          | Commit/rollback происходит здесь                             |
| Transaction synchronization | Привязка ресурсов к текущему потоку       | JDBC Connection/Hibernate Session живут в `ThreadLocal`      |
| Proxy boundary              | Место, где interceptor вообще запускается | `this.method()` propagation не применяет                     |
| Resource manager            | JDBC/JPA/JTA/R2DBC implementation         | `NESTED`, suspend и savepoints зависят от него               |

> [!important] Формула Senior-ответа

> Propagation отвечает на вопрос: «что делать с transactional boundary, если transaction context уже есть». Он не отвечает за isolation anomalies, distributed consistency, idempotency, retries и бизнес-компенсации.

---

### 1. `@Transactional` — это metadata, а не транзакция

```java

package demo;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Propagation;

import org.springframework.transaction.annotation.Transactional;



@Service

public class OrderService {



    @Transactional(propagation = Propagation.REQUIRED)

    public void placeOrder(long orderId) {

        // business logic

    }

}

```

Этот код сам по себе не открывает транзакцию. Аннотацию должен увидеть Spring proxy. Если вызов прошёл через proxy, сработает `TransactionInterceptor`. Если объект создан через `new`, метод `private/final`, вызов через `this`, или bean не управляется Spring container — propagation не сработает.

Связка с [[06_Spring_Enterprise/Spring AOP|Spring AOP]] критична: transaction propagation — это не магия JVM, а around-advice вокруг метода.

---

### 2. Logical vs physical transaction

Самая частая ловушка — думать, что каждый `@Transactional`-метод всегда открывает отдельную транзакцию. Нет.

```mermaid

sequenceDiagram

    participant Client

    participant A as OrderService REQUIRED

    participant B as InventoryService REQUIRED

    participant DB as DB Physical Transaction



    Client->>A: placeOrder()

    A->>DB: begin physical tx

    A->>B: reserveStock()

    B->>DB: join same physical tx

    B-->>A: return or mark rollback-only

    A->>DB: commit attempt

    DB-->>A: commit or rollback

```

При `REQUIRED` внешний и внутренний методы могут быть двумя logical scopes, но одной physical transaction. Если внутренний scope пометил transaction как rollback-only, внешний scope может не знать об этом до commit attempt.

> [!danger] Главная production-ошибка

> `try/catch` вокруг внутреннего `REQUIRED`-метода не спасает outer transaction, если inner interceptor уже отметил общую physical transaction как rollback-only.

---

### 3. Все propagation modes

| Propagation     | Если транзакция уже есть        | Если транзакции нет       | Senior-нюанс                                                                |
| --------------- | ------------------------------- | ------------------------- | --------------------------------------------------------------------------- |
| `REQUIRED`      | Присоединяется к текущей        | Создаёт новую             | Default; rollback-only inner scope может дать `UnexpectedRollbackException` |
| `REQUIRES_NEW`  | Suspend текущую и создаёт новую | Создаёт новую             | Нужна отдельная connection; риск deadlock/pool exhaustion                   |
| `NESTED`        | Savepoint внутри текущей        | Ведёт себя как `REQUIRED` | Обычно JDBC savepoints; не универсально для JPA/JTA                         |
| `SUPPORTS`      | Работает внутри текущей         | Работает без transaction  | Может всё равно участвовать в synchronization scope                         |
| `NOT_SUPPORTED` | Suspend текущую                 | Работает без transaction  | DB writes могут идти autocommit-ом                                          |
| `MANDATORY`     | Использует текущую              | Падает                    | Хорош как guard: метод должен вызываться только внутри tx                   |
| `NEVER`         | Падает                          | Работает без transaction  | Guard против случайного вызова внутри tx                                    |

---

### 4. `REQUIRED`: default, но не «безопасно всегда»

`REQUIRED` означает: если transaction есть — присоединиться, если нет — создать новую. Это default для `@Transactional`.

```java

package demo;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class CheckoutService {

    private final PaymentService paymentService;



    public CheckoutService(PaymentService paymentService) {

        this.paymentService = paymentService;

    }



    @Transactional

    public void checkout(long orderId) {

        paymentService.charge(orderId);

        // save order status

    }

}



@Service

class PaymentService {

    @Transactional

    public void charge(long orderId) {

        // joins checkout transaction

    }

}

```

Оба метода используют одну physical transaction. Это нормально, если их изменения должны commit/rollback вместе.

Проблема начинается, когда inner method падает, interceptor ставит rollback-only, outer method ловит exception и пытается продолжить.

```java

package demo;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class OrderFacade {

    private final StockService stockService;



    public OrderFacade(StockService stockService) {

        this.stockService = stockService;

    }



    @Transactional

    public void createOrder(long orderId) {

        try {

            stockService.reserve(orderId);

        } catch (RuntimeException ex) {

            // Кажется, что мы обработали ошибку.

            // Но transaction уже может быть rollback-only.

        }



        // save order as CREATED_WITHOUT_STOCK

    }

}



@Service

class StockService {

    @Transactional

    public void reserve(long orderId) {

        throw new IllegalStateException("no stock");

    }

}

```

На выходе можно получить `UnexpectedRollbackException`, потому что outer code дошёл до commit, а общая physical transaction уже была помечена rollback-only.

---

### 5. `REQUIRES_NEW`: независимый commit, но дорогая цена

`REQUIRES_NEW` всегда создаёт новую physical transaction. Если снаружи есть активная transaction, она suspended, а inner method берёт свой resource.

```mermaid

sequenceDiagram

    participant Outer as Outer REQUIRED

    participant TM as TransactionManager

    participant Inner as Audit REQUIRES_NEW

    participant DB as Database



    Outer->>TM: begin outer tx, bind connection #1

    Outer->>Inner: writeAudit()

    Inner->>TM: suspend outer tx

    Inner->>DB: begin inner tx, connection #2

    Inner->>DB: commit audit

    Inner->>TM: resume outer tx

    Outer->>DB: rollback outer tx

```

Типичный кейс — audit/outbox-like запись, которую надо сохранить даже если основная операция откатилась. Но это не бесплатная кнопка.

```java

package demo;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Propagation;

import org.springframework.transaction.annotation.Transactional;



@Service

public class AuditService {



    @Transactional(propagation = Propagation.REQUIRES_NEW)

    public void writeAudit(String message) {

        // insert audit row

    }

}

```

> [!warning] Цена `REQUIRES_NEW`

> Пока outer transaction держит connection #1, inner transaction часто требует connection #2. Если 50 threads одновременно держат outer tx и все заходят в `REQUIRES_NEW`, pool size 50 может зависнуть. Официальная рекомендация Spring: pool должен превышать число concurrent threads минимум на 1 для такого сценария.

Использовать `REQUIRES_NEW` стоит точечно: audit, independent idempotency marker, retry attempt log, technical event, compensation marker. Не стоит оборачивать им каждый repository call «чтобы точно сохранилось».

---

### 6. `NESTED`: savepoint, а не новая транзакция

`NESTED` использует одну physical transaction, но создаёт savepoint. Inner scope может откатиться к savepoint, а outer scope продолжит работу.

```mermaid

flowchart TD

    A[Outer transaction begins] --> B[DB work A]

    B --> C[Create savepoint before nested scope]

    C --> D[Nested work B]

    D --> E{Nested success?}

    E -->|yes| F[Release/keep savepoint]

    E -->|no| G[Rollback to savepoint]

    F --> H[Outer continues]

    G --> H

    H --> I[Outer commit or rollback]

```

Пример смысла: импорт CSV, где один плохой item можно откатить локально, но остальные изменения в рамках общего batch оставить.

```java

package demo;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Propagation;

import org.springframework.transaction.annotation.Transactional;



@Service

public class ImportItemService {



    @Transactional(propagation = Propagation.NESTED)

    public void importOne(String row) {

        if (row.isBlank()) {

            throw new IllegalArgumentException("bad row");

        }

        // insert item

    }

}

```

> [!danger] `NESTED` не равно `REQUIRES_NEW`

> `NESTED` не коммитит inner work независимо. Если outer transaction потом откатится, все nested work тоже откатится. Это savepoint внутри одной physical transaction.

Ограничение: `NESTED` обычно завязан на JDBC savepoints и работает предсказуемо с `DataSourceTransactionManager`. С JPA/Hibernate нельзя считать, что всё будет работать как в JDBC, пока не проверено на конкретном transaction manager и тестом против реальной БД.

---

### 7. `SUPPORTS`: «если есть транзакция — пойду с ней»

`SUPPORTS` работает внутри текущей transaction, если она есть. Если её нет — метод выполняется без transaction.

```java

package demo;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Propagation;

import org.springframework.transaction.annotation.Transactional;



@Service

public class ProductQueryService {



    @Transactional(propagation = Propagation.SUPPORTS, readOnly = true)

    public ProductDto findProduct(long id) {

        return new ProductDto(id);

    }

}



record ProductDto(long id) {}

```

Подходит для read-only query methods, которые могут быть вызваны как внутри transactional use case, так и отдельно.

Senior-нюанс: `SUPPORTS` не всегда идентичен «вообще без `@Transactional`». У transaction manager может быть synchronization scope, где ресурсы вроде JDBC Connection/Hibernate Session шарятся в рамках вызова.

---

### 8. `NOT_SUPPORTED`: намеренно выйти из транзакции

`NOT_SUPPORTED` suspends current transaction и выполняет метод без transaction.

Когда это может быть полезно:

- длинный remote call внутри transactional flow, который не должен держать DB connection;

- heavy read/report query, которую нельзя запускать под locks outer transaction;

- legacy operation, которая должна идти в autocommit mode;

- код, который должен явно не участвовать в rollback outer transaction.

```java

package demo;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Propagation;

import org.springframework.transaction.annotation.Transactional;



@Service

public class ExternalRiskClientFacade {



    @Transactional(propagation = Propagation.NOT_SUPPORTED)

    public RiskScore requestRiskScore(long userId) {

        // HTTP call without holding outer DB transaction resources

        return new RiskScore(userId, 42);

    }

}



record RiskScore(long userId, int score) {}

```

> [!warning] Осторожно

> Если внутри `NOT_SUPPORTED` делать DB writes, они могут выполняться отдельными autocommit statements. Это часто хуже, чем явная новая transaction через `REQUIRES_NEW`.

---

### 9. `MANDATORY` и `NEVER`: propagation как архитектурный guard

`MANDATORY` означает: метод обязан вызываться внутри уже существующей transaction. Если transaction нет — exception.

```java

package demo;



import org.springframework.stereotype.Repository;

import org.springframework.transaction.annotation.Propagation;

import org.springframework.transaction.annotation.Transactional;



@Repository

public class LedgerWriter {



    @Transactional(propagation = Propagation.MANDATORY)

    public void appendEntry(long accountId, long amount) {

        // must be part of a larger business transaction

    }

}

```

`NEVER` означает противоположное: метод обязан выполняться без transaction. Если transaction есть — exception.

```java

package demo;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Propagation;

import org.springframework.transaction.annotation.Transactional;



@Service

public class MigrationGuardedService {



    @Transactional(propagation = Propagation.NEVER)

    public void runOnlineDdlCheck() {

        // should not run inside app-level transaction

    }

}

```

Эти modes редко нужны каждый день, но хороши как explicit contract. На Senior-собесе это плюс: propagation можно использовать не только для «как коммитить», но и для защиты архитектурных границ.

---

### 10. Как propagation связан с threads и remote calls

Spring binding обычных blocking transactions хранит ресурсы в `TransactionSynchronizationManager`, фактически в `ThreadLocal`. Поэтому transaction propagation работает внутри текущего thread и текущего call stack через Spring proxy.

| Сценарий                                          | Propagation сохранится?                | Почему                                                |
| ------------------------------------------------- | -------------------------------------- | ----------------------------------------------------- |
| Метод вызывает другой Spring bean в том же thread | Да, если вызов через proxy             | Interceptor видит текущий transaction context         |
| `this.innerMethod()`                              | Нет как отдельный propagation boundary | Proxy не участвует                                    |
| `@Async` метод                                    | Нет автоматически                      | Другой thread, другой context                         |
| `CompletableFuture.supplyAsync`                   | Нет автоматически                      | ThreadLocal не копируется безопасно                   |
| HTTP/gRPC вызов в другой сервис                   | Нет                                    | Transaction context не передаётся по сети             |
| Kafka listener в другом сервисе                   | Нет                                    | Новый process/thread/transaction boundary             |
| Reactive R2DBC chain                              | Иначе                                  | Используется reactive context, не обычный ThreadLocal |

> [!important] Не путать

> Transaction propagation внутри Spring application ≠ distributed transaction propagation между микросервисами. Для distributed consistency нужны outbox, saga, idempotency, retries, compensation, а не надежда на `@Transactional`.

---

## Senior answer (30-60 секунд на собесе)

Transaction propagation в Spring — это правило, как transactional method должен вести себя при наличии или отсутствии текущей транзакции: join, create new, suspend, savepoint, run non-transactionally или fail.

В production это нужно для правильных границ commit/rollback: например, чтобы audit записался независимо через `REQUIRES_NEW`, часть batch откатилась до savepoint через `NESTED`, а низкоуровневый writer гарантированно вызывался только внутри transaction через `MANDATORY`.

Под капотом это делает `TransactionInterceptor` вокруг Spring proxy: он читает transaction attributes, обращается к `PlatformTransactionManager`, использует `TransactionSynchronizationManager` для ресурсов текущего thread и затем commit/rollback/resume делает после метода.

Ломается на self-invocation, `try/catch` вокруг inner `REQUIRED`, неправильном ожидании от `NESTED`, нехватке connection pool при `REQUIRES_NEW`, вызовах в другой thread и remote calls. Trade-off: propagation даёт декларативные границы, но делает поведение неявным и завязанным на proxy/resource manager. Не нужно использовать propagation как замену архитектуре consistency в distributed systems или как способ спрятать плохую декомпозицию сервисов.

---

## Production case

Симптом: после релиза order-service начал периодически падать на checkout с `UnexpectedRollbackException`. Пользователь видел 500, хотя бизнес-логика должна была разрешать заказ без резервирования бонусов. В логах было видно: `BonusService.reserveBonus()` падает, `CheckoutService` ловит exception, сохраняет заказ как `BONUS_SKIPPED`, но в конце transaction всё равно rollback.

Код выглядел так:

```java

package demo;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class CheckoutService {

    private final BonusService bonusService;



    public CheckoutService(BonusService bonusService) {

        this.bonusService = bonusService;

    }



    @Transactional

    public void checkout(long orderId) {

        try {

            bonusService.reserveBonus(orderId);

        } catch (RuntimeException ex) {

            // По бизнесу заказ можно продолжить без бонусов.

            // Разработчик думал, что catch решил проблему.

        }



        // save order as BONUS_SKIPPED

    }

}



@Service

class BonusService {

    @Transactional

    public void reserveBonus(long orderId) {

        throw new IllegalStateException("bonus system rejected operation");

    }

}

```

Гипотезы:

- ошибка в rollback rules;

- JPA flush бросает exception позже;

- база откатывает из-за constraint violation;

- `@Transactional` стоит не там;

- inner transaction пометила общую transaction как rollback-only.

Как проверяли:

1. Включили logs:

```properties

logging.level.org.springframework.transaction.interceptor=TRACE

logging.level.org.springframework.orm.jpa.JpaTransactionManager=DEBUG

```

2. Добавили временный лог:

```java

package demo;



import org.springframework.transaction.interceptor.TransactionAspectSupport;



class TxDebug {

    static boolean rollbackOnly() {

        return TransactionAspectSupport.currentTransactionStatus().isRollbackOnly();

    }

}

```

3. Написали integration test с PostgreSQL через [[06_Spring_Enterprise/Testcontainers|Testcontainers]], а не H2.

4. Проверили, что `BonusService` вызывается через отдельный Spring bean, значит inner `@Transactional(REQUIRED)` реально создаёт logical transaction scope.

5. Увидели: exception из `reserveBonus()` прошёл через `TransactionInterceptor`, и общая physical transaction стала rollback-only.

Root cause: оба метода были `REQUIRED`, значит использовали одну physical transaction. Inner logical scope при runtime exception отметил общую transaction rollback-only. Outer method поймал exception, но это не сняло rollback-only marker. На commit Spring честно выбросил `UnexpectedRollbackException`, чтобы caller не думал, что commit случился.

Фикс зависел от бизнес-смысла.

Вариант 1: бонусы должны быть optional и не должны пачкать основную transaction — вынесли их в отдельную independent transaction.

```java

package demo;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Propagation;

import org.springframework.transaction.annotation.Transactional;



@Service

public class BonusService {



    @Transactional(propagation = Propagation.REQUIRES_NEW)

    public void reserveBonus(long orderId) {

        throw new IllegalStateException("bonus system rejected operation");

    }

}

```

Но это не всегда лучший фикс, потому что `REQUIRES_NEW` требует отдельной connection и меняет consistency model.

Вариант 2: если бонусы — внешняя система, вообще убрать remote call из main transaction: сначала сохранить заказ, потом отправить событие/outbox, а бонусы обработать асинхронно с retry/idempotency.

Что сделали в итоге:

- для audit status добавили `REQUIRES_NEW`, потому что статус ошибки должен фиксироваться независимо;

- для внешней bonus integration перешли на outbox event после commit;

- добавили integration tests на `UnexpectedRollbackException`;

- запретили ловить exception внутри `@Transactional` без явного решения: rollback, `noRollbackFor`, `REQUIRES_NEW`, `NESTED`, outbox или compensation;

- добавили метрику `transaction.rollback.unexpected` и alert по всплеску.

> [!tip] Проверка после фикса

> Тест должен доказывать не только «метод не падает», а реальный state в БД: заказ сохранён, audit сохранён, бонусная запись либо отсутствует, либо имеет ожидаемый статус.

---

## Что упускают на Middle, но обязаны знать на Senior

### 1. `REQUIRED` создаёт logical scopes, а не обязательно новые transactions

Middle часто говорит: «оба метода transactional, значит две транзакции». Senior говорит: «два logical scopes могут map-иться на одну physical transaction; rollback-only внутри влияет на общий commit».

---

### 2. `UnexpectedRollbackException` — не странность, а защита caller-а

Если inner scope молча пометил transaction rollback-only, outer scope не должен получить иллюзию успешного commit. Spring выбрасывает `UnexpectedRollbackException`, чтобы caller явно узнал: commit не случился.

---

### 3. `REQUIRES_NEW` требует дополнительных ресурсов

Это не просто «сделай отдельную транзакцию». Inner transaction обычно берёт отдельную DB connection, пока outer connection suspended. При большой конкуренции это легко превращается в connection pool starvation.

---

### 4. `NESTED` — это savepoint, а не independent transaction

Senior обязан отличать:

| Mode           | Physical transaction | Inner commit независим? | Основной механизм                             |
| -------------- | -------------------- | ----------------------- | --------------------------------------------- |
| `REQUIRES_NEW` | Отдельная            | Да                      | Suspend + new connection/resource transaction |
| `NESTED`       | Та же                | Нет                     | Savepoint внутри той же transaction           |

Если outer transaction откатится, nested work тоже исчезнет. Если нужно сохранить audit независимо — `NESTED` не подходит.

---

### 5. Propagation зависит от transaction manager

JDBC, JPA, JTA и R2DBC не обязаны одинаково поддерживать suspend/savepoints/synchronization. Особенно осторожно с `NESTED`, JPA flush behavior и distributed transactions.

---

### 6. Transaction context не переходит в другой thread

`@Async`, `CompletableFuture`, scheduler, Kafka listener, parallel stream — это новые execution boundaries. Обычная Spring transaction не переезжает туда сама, потому что ресурсы привязаны к thread.

---

### 7. Propagation не лечит плохие distributed boundaries

Нельзя сделать consistency между order-service, payment-service и warehouse-service через `@Transactional(propagation = ...)`. Это разные processes и разные resource managers. Нужны patterns: outbox, saga, idempotency, retry, compensation.

---

## Типичные ошибки и антипаттерны

### 1. Думать, что `try/catch` отменяет rollback-only

Плохо:

```java

package demo;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

class RegistrationService {

    private final EmailTokenService tokenService;



    RegistrationService(EmailTokenService tokenService) {

        this.tokenService = tokenService;

    }



    @Transactional

    void register(String email) {

        try {

            tokenService.createToken(email);

        } catch (RuntimeException ignored) {

            // Кажется, что можно продолжить.

        }



        // save user

    }

}



@Service

class EmailTokenService {

    @Transactional

    void createToken(String email) {

        throw new RuntimeException("token failed");

    }

}

```

Почему ломается: inner `REQUIRED` использует ту же transaction и может пометить её rollback-only. Outer catch не снимает этот marker.

Лучше: явно выбрать семантику — `REQUIRES_NEW`, `NESTED`, `noRollbackFor`, отдельный outbox или просто не ловить exception.

---

### 2. `REQUIRES_NEW` внутри цикла без расчёта pool size

Плохо:

```java

package demo;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Propagation;

import org.springframework.transaction.annotation.Transactional;



@Service

class BatchService {

    private final AuditService auditService;



    BatchService(AuditService auditService) {

        this.auditService = auditService;

    }



    @Transactional

    void processBatch(Iterable<String> rows) {

        for (String row : rows) {

            auditService.audit(row);

        }

    }

}



@Service

class AuditService {

    @Transactional(propagation = Propagation.REQUIRES_NEW)

    void audit(String row) {

        // insert audit row

    }

}

```

Почему ломается: outer transaction держит connection весь batch, а каждая audit operation просит ещё одну. При concurrency можно упереться в HikariCP и получить timeouts.

Лучше:

- убрать outer transaction вокруг всего batch;

- chunk-овать batch;

- писать audit after commit/outbox;

- вынести audit в async pipeline;

- рассчитать pool size и замерить на нагрузке.

---

### 3. Использовать `NESTED` для audit, который должен сохраниться после rollback

Плохо:

```java

package demo;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Propagation;

import org.springframework.transaction.annotation.Transactional;



@Service

class AuditService {

    @Transactional(propagation = Propagation.NESTED)

    void audit(String message) {

        // insert audit row

    }

}

```

Почему ломается: если outer transaction откатится, audit тоже откатится, потому что это та же physical transaction.

Лучше: `REQUIRES_NEW`, outbox в отдельной модели, append-only log outside DB transaction или external audit sink с idempotency.

---

### 4. Ставить propagation на метод, который вызывается через `this`

Плохо:

```java

package demo;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Propagation;

import org.springframework.transaction.annotation.Transactional;



@Service

class ImportService {



    @Transactional

    void importAll(Iterable<String> rows) {

        for (String row : rows) {

            importOne(row);

        }

    }



    @Transactional(propagation = Propagation.REQUIRES_NEW)

    void importOne(String row) {

        // expected independent transaction, but self-invocation bypasses proxy

    }

}

```

Почему ломается: `importOne()` вызывается напрямую внутри target object. `TransactionInterceptor` не запускается.

Лучше: вынести `importOne()` в отдельный Spring bean.

```java

package demo;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Propagation;

import org.springframework.transaction.annotation.Transactional;



@Service

class ImportOneService {

    @Transactional(propagation = Propagation.REQUIRES_NEW)

    void importOne(String row) {

        // independent transaction

    }

}

```

---

### 5. Делать remote call внутри long `REQUIRED` transaction

Плохо:

```java

package demo;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

class PaymentFlow {

    private final RiskClient riskClient;



    PaymentFlow(RiskClient riskClient) {

        this.riskClient = riskClient;

    }



    @Transactional

    void pay(long orderId) {

        // update order PENDING

        riskClient.score(orderId); // remote HTTP call while DB tx is open

        // update order PAID

    }

}



interface RiskClient {

    int score(long orderId);

}

```

Почему ломается: DB connection/locks удерживаются во время network latency. При проблемах downstream растёт contention, pool usage и lock wait.

Лучше: разделить transaction boundaries. Например, сначала сохранить PENDING и commit, затем remote call, затем новая transaction для результата. Для строгой consistency — outbox/saga.

---

### 6. Использовать `NOT_SUPPORTED`, а потом писать в БД

Плохо:

```java

package demo;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Propagation;

import org.springframework.transaction.annotation.Transactional;



@Service

class LegacyWriter {

    @Transactional(propagation = Propagation.NOT_SUPPORTED)

    void writeRows() {

        // multiple DB writes may execute in autocommit mode

    }

}

```

Почему ломается: метод выполняется без transaction. Несколько SQL statements могут commit-иться отдельно. Ошибка в середине оставит частичные изменения.

Лучше: если нужна независимая атомарность — `REQUIRES_NEW`. Если нужна работа без locks — не писать или писать явно осознанно.

---

### 7. Смешивать `@Async` и propagation без понимания thread boundary

Плохо:

```java

package demo;



import org.springframework.scheduling.annotation.Async;

import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

class NotificationService {



    @Async

    @Transactional

    void sendAsync(long orderId) {

        // starts its own tx only if called through proxy;

        // does not join caller tx from another thread

    }

}

```

Почему ломается: async method работает в другом thread. Он не участвует в caller transaction. Если нужно отправить after commit, используй transaction synchronization/event listener после commit, outbox или message broker.

---

## Практика руками

1. **Доказать `UnexpectedRollbackException` на `REQUIRED`.**

   Создай `OuterService @Transactional` и `InnerService @Transactional`. Inner бросает runtime exception, outer ловит и продолжает. Проверяемый результат: метод падает на commit с `UnexpectedRollbackException`, а БД не содержит outer changes.

2. **Сравнить `REQUIRED` и `REQUIRES_NEW` через PostgreSQL Testcontainers.**

   Outer сохраняет order, inner сохраняет audit и падает. Проверяемый результат: при `REQUIRED` audit откатывается вместе с order; при `REQUIRES_NEW` audit commit-ится независимо, если exception обработан правильно.

3. **Поймать connection pool starvation.**

   Поставь Hikari maximumPoolSize=1 или 2, outer `@Transactional` вызывает inner `REQUIRES_NEW`. Проверяемый результат: timeout на получении connection. Потом увеличь pool и сравни.

4. **Проверить `NESTED` savepoint.**

   На JDBC/DataSourceTransactionManager сделай outer transaction и inner `NESTED`, который падает на одном item. Проверяемый результат: item откатан к savepoint, outer commit сохраняет остальные данные.

5. **Доказать self-invocation.**

   В одном class вызови `this.innerRequiresNew()`. Проверяемый результат: новая transaction не создаётся. Потом вынеси inner в отдельный bean и проверь logs `org.springframework.transaction.interceptor=TRACE`.

6. **Проверить thread boundary.**

   Внутри `@Transactional` вызови `CompletableFuture.runAsync`, внутри future выведи `TransactionSynchronizationManager.isActualTransactionActive()`. Проверяемый результат: `false`.

7. **Сделать архитектурный guard через `MANDATORY`.**

   Repository-like writer пометь `MANDATORY`. Вызови его без outer transaction. Проверяемый результат: exception. Вызови из transactional service — работает.

---

## Interview questions

### Основные вопросы

1. Что такое transaction propagation в Spring?

2. Чем logical transaction отличается от physical transaction?

3. Какой propagation используется по умолчанию в `@Transactional`?

4. Что делает `REQUIRED`, если транзакция уже есть?

5. Что делает `REQUIRES_NEW`, если транзакция уже есть?

6. Чем `NESTED` отличается от `REQUIRES_NEW`?

7. Почему `UnexpectedRollbackException` возникает даже если exception был пойман?

8. Почему `REQUIRES_NEW` может привести к connection pool exhaustion?

9. Почему propagation не работает при self-invocation?

10. Что будет с transaction context при `@Async`?

---

### 50 follow-up questions

1. Что именно хранится в `TransactionSynchronizationManager`?

2. Почему Spring transaction context обычно привязан к thread?

3. В каком месте call stack принимается решение commit/rollback?

4. Что делает `TransactionInterceptor` перед вызовом target method?

5. Что делает `TransactionInterceptor` после exception из target method?

6. Почему `@Transactional` на `private` методе не даёт ожидаемой propagation semantics?

7. Как повлияет `final` method/class на transaction proxy?

8. Что произойдёт, если `@Transactional(REQUIRES_NEW)` метод вызвать через `this`?

9. Почему `REQUIRES_NEW` не значит «nested transaction»?

10. Почему `NESTED` не подходит для независимого audit log?

11. Как `NESTED` связан с JDBC savepoints?

12. Какие transaction managers обычно поддерживают `NESTED` лучше всего?

13. Почему с JPA/Hibernate `NESTED` надо проверять integration test-ом?

14. Что произойдёт, если inner `REQUIRED` поставит rollback-only, а outer попробует commit?

15. Почему Spring не может просто silently rollback без exception?

16. Чем `rollbackOnly` отличается от немедленного rollback?

17. Когда уместно использовать `MANDATORY`?

18. Когда уместно использовать `NEVER`?

19. Чем `SUPPORTS` отличается от отсутствия `@Transactional`?

20. Когда `NOT_SUPPORTED` полезнее, чем `REQUIRES_NEW`?

21. Почему remote HTTP call внутри transaction — плохая идея?

22. Как вынести remote call из transactional boundary?

23. Какой propagation выбрать для audit event, который должен сохраниться при rollback основной операции?

24. Какой propagation выбрать для low-level writer, который не должен вызываться вне transaction?

25. Какой propagation выбрать для read-only query service, вызываемого и внутри, и вне transaction?

26. Какой propagation выбрать для batch item, если один item может падать независимо?

27. Почему `REQUIRES_NEW` внутри большого batch может быть медленным?

28. Как chunking помогает с transaction boundaries?

29. Что будет с locks outer transaction при inner `REQUIRES_NEW`?

30. Освобождаются ли locks inner `REQUIRES_NEW` сразу после inner commit?

31. Что происходит с locks при `NESTED` rollback to savepoint?

32. Как isolation outer transaction связан с inner `REQUIRED`?

33. Может ли inner `REQUIRES_NEW` задать свой isolation level?

34. Может ли inner `REQUIRED` реально изменить isolation level текущей physical transaction?

35. Что значит `validateExistingTransaction` у transaction manager?

36. Почему `readOnly=true` на inner `REQUIRED` не обязательно изменит уже открытую transaction?

37. Как проверить активность transaction в тесте?

38. Как проверить rollback-only status в тесте?

39. Почему H2 может скрывать propagation bugs?

40. Почему лучше проверять propagation на PostgreSQL/MySQL через Testcontainers?

41. Как логировать transaction boundaries в Spring?

42. Какие package loggers включить для диагностики?

43. Почему `@TransactionalEventListener(phase = AFTER_COMMIT)` связан с propagation?

44. Чем after-commit event отличается от `REQUIRES_NEW` audit?

45. Почему transaction propagation не решает consistency между микросервисами?

46. Как outbox pattern заменяет надежду на distributed transaction?

47. Что будет, если `REQUIRES_NEW` commit-нулся, а outer transaction откатилась?

48. Как объяснить бизнесу последствия independent audit commit?

49. Почему propagation rules должны быть частью service design, а не случайной аннотацией?

50. Какой production incident может выдать неправильный propagation в логах/метриках?

---

## Шпаргалка на 30 секунд

- Propagation решает: join current tx, create new tx, create savepoint, suspend tx, run without tx или fail.

- `REQUIRED` — default; несколько logical scopes могут сидеть на одной physical transaction.

- Inner `REQUIRED` может поставить rollback-only; outer catch не спасает от `UnexpectedRollbackException`.

- `REQUIRES_NEW` — отдельная physical transaction и часто отдельная DB connection; риск pool exhaustion.

- `NESTED` — savepoint внутри той же physical transaction; не independent commit.

- Propagation работает только через Spring proxy и текущий thread; self-invocation/async/remote calls не наследуют обычный tx context.

---

## Что почитать дальше

### Официальные источники

1. Spring Framework Reference — Transaction Propagation

   https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html

   Главный источник по `REQUIRED`, `REQUIRES_NEW`, `NESTED`, `UnexpectedRollbackException` и connection pool warning.

2. Spring Framework Javadoc — `Propagation` enum

   https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/transaction/annotation/Propagation.html

   Короткие точные определения всех propagation modes и ограничения по transaction managers.

3. Spring Framework Reference — Transaction Management

   https://docs.spring.io/spring-framework/reference/data-access/transaction.html

   Общая карта Spring transaction abstraction: declarative/programmatic management, transaction manager, synchronization.

### Русские источники

4. Хабр — «Управление транзакциями в Spring: @Transactional в деталях»

   https://habr.com/ru/articles/682362/

   Хороший русский разбор от базового JDBC mental model до proxy, rollback и common pitfalls.

5. Хабр — «@Transactional в Spring под капотом»

   https://habr.com/ru/articles/532000/

   Полезно для понимания proxy/interceptor механики, без которой propagation не работает.

6. YouTube — «Spring @Transactional, Propagation, Proxy — просто, на пальцах»

   https://www.youtube.com/watch?v=ZWuvSOCRs3Q

   Русскоязычное видео именно про связку `@Transactional`, propagation и proxy.

7. YouTube — Никита Летов, «Используем @Transactional like a Pro»

   https://www.youtube.com/watch?v=QZ9rXZT0DlQ

   Полезно для production-мышления: где transaction нужна, где мешает, как думать о границах.

### Англоязычные источники

8. Marco Behler — Spring Transaction Management: `@Transactional` In-Depth

   https://www.marcobehler.com/guides/spring-transaction-management-transactional-in-depth

   Один из лучших практических текстов: physical vs logical transactions, JDBC foundation, proxy pitfalls.

9. Baeldung — Transaction Propagation and Isolation in Spring

   https://www.baeldung.com/spring-transactional-propagation-isolation

   Удобная справка по propagation/isolation с примерами, но после неё обязательно сверять нюансы с official docs.

10. Java Techie — Spring Boot Transaction Propagation Explained

   https://www.youtube.com/watch?v=NKuo8hyIwgQ

   Практическое видео с примерами propagation levels; хорошо для быстрого повторения перед собесом.

---

## Недостающие смежные темы

- [[06_Spring_Enterprise/Spring Transactions|Spring Transactions]] — общая база: `PlatformTransactionManager`, rollback rules, isolation, readOnly, timeout, transaction template.

- [[06_Spring_Enterprise/Spring AOP|Spring AOP]] — без proxy model невозможно объяснить, почему propagation не работает при self-invocation.

- Hibernate Persistence Context — propagation влияет на `EntityManager`, flush, dirty checking и visibility изменений.

- PostgreSQL Transactions — savepoints, locks, isolation и deadlocks надо понимать на уровне конкретной БД.

- [[06_Spring_Enterprise/Testcontainers|Testcontainers]] — propagation нельзя нормально проверять только unit-тестами и H2.

- [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]] — правильная альтернатива попыткам растянуть transaction propagation на микросервисы.

- Distributed Transactions and Saga — рядом спрашивают, почему `@Transactional` не решает consistency между сервисами.
