---
type: skill
area: Spring
level: senior
status: repeat
current_score: 3
target_score: 4
priority: P1
review: 2026-07-03
tags:
  - senior
  - java-backend
  - spring
related:
---

---

# Spring AOP

## TL;DR

Spring AOP — это proxy-based механизм: Spring подставляет перед bean объект-обёртку (`proxy`), который перехватывает вызовы методов и добавляет сквозную логику (`cross-cutting concern`): транзакции, кэш, security, retry, metrics, audit.

Главное ограничение: advice срабатывает только когда вызов проходит через Spring proxy. Вызов `this.someMethod()` внутри того же класса, `private` метод, `final` метод у CGLIB и объект, созданный через `new`, обычно обходят AOP.

Версия в этой заметке: Spring Framework 6.x / Spring Boot 3.x. Для Spring 5.x суть та же, но есть нюансы по видимости методов в class-based proxy.

## Mental model

Представь здание с турникетом на входе.

Сотрудник входит через турникет — охрана проверяет пропуск, записывает время входа, может открыть сейф, включить видеозапись и выдать ключ. Это внешний вызов метода через Spring proxy: клиент вызывает `service.pay()`, но реально попадает сначала в proxy, а уже proxy вызывает настоящий `PaymentService`.

Но если сотрудник уже внутри здания и переходит из кабинета в кабинет, он не проходит турникет второй раз. Это self-invocation: метод `pay()` внутри того же класса вызывает `this.reserveMoney()`. Аннотация на `reserveMoney()` может быть, но proxy в этом переходе не участвует, значит `@Transactional`, `@Cacheable`, `@Retryable` или custom aspect не сработают.

Где метафора ломается так же, как реальный механизм:

- объект создан через `new`, а не Spring container — его вообще нет в здании, охрана его не знает;

- `private` метод — это внутренний проход в кабинете, proxy не может перехватить такой контракт;

- `final` метод при CGLIB — proxy не может переопределить дверь, потому что она «запаяна»;

- JDK dynamic proxy работает через interface — турникет знает только те двери, которые описаны в interface;

- AspectJ weaving — это уже не турникет, а замки, встроенные прямо в стены здания через изменение bytecode.

## Как это работает внутри

Spring AOP состоит из нескольких деталей:

- аспект (`aspect`) — класс со сквозной логикой;

- совет (`advice`) — код, который выполняется до, после или вокруг метода;

- срез (`pointcut`) — условие, какие методы надо перехватывать;

- точка соединения (`join point`) — конкретное выполнение метода;

- advisor — связка `pointcut + advice`;

- proxy — объект, который клиент реально получает из Spring context;

- target — настоящий bean с бизнес-логикой.

Spring AOP не является полноценным AspectJ. Он использует AspectJ expression language для pointcut-ов, но сам механизм в обычном Spring — proxy-based. Это значит: Spring перехватывает execution методов Spring beans, а не произвольные constructor calls, field access, static methods или объекты, созданные вне container.

```mermaid

sequenceDiagram

    participant Client

    participant Proxy as Spring AOP Proxy

    participant Chain as Interceptor Chain

    participant Target as Target Bean



    Client->>Proxy: paymentService.pay(orderId)

    Proxy->>Chain: подобрать advisors по pointcut

    Chain->>Chain: @Before / @Around before

    Chain->>Target: invoke pay(orderId)

    Target-->>Chain: result or exception

    Chain->>Chain: @AfterReturning / @AfterThrowing / finally

    Chain-->>Proxy: final result

    Proxy-->>Client: return

```

Пошагово под капотом:

1. Spring поднимает `ApplicationContext` и регистрирует infrastructure beans для AOP. В Spring Boot это обычно делает auto-configuration при наличии `spring-boot-starter-aop`.

2. Spring находит классы с `@Aspect`, читает pointcut expressions и превращает методы advice в advisors.

3. Во время создания каждого bean срабатывает `BeanPostProcessor`, в частности auto-proxy creator. Он проверяет, подходят ли какие-то advisors к методам этого bean.

4. Если advisors не подходят, bean остаётся обычным объектом.

5. Если advisors подходят, Spring вместо прямого target object кладёт в context proxy.

6. Другие beans получают dependency не на target, а на proxy. Поэтому внешний вызов `paymentService.pay()` сначала попадает в proxy.

7. Proxy строит цепочку interceptors. Например: security → transaction → retry → metrics → target method.

8. Каждый interceptor может выполнить код до вызова target, вызвать следующий элемент цепочки, изменить аргументы, обработать exception или изменить return value.

9. `@Around` — самый мощный advice. Он получает `ProceedingJoinPoint` и сам решает, вызывать ли `proceed()`. Если не вызвать `proceed()`, target method вообще не выполнится.

10. После target method цепочка разматывается обратно: after-returning, after-throwing, finally-like code.

11. Если метод target вызывает другой метод через `this.method()`, вызов не выходит наружу к proxy. Interceptor chain не строится.

Минимальный пример annotation-based aspect:

```java

package demo.aop;



import java.lang.annotation.ElementType;

import java.lang.annotation.Retention;

import java.lang.annotation.RetentionPolicy;

import java.lang.annotation.Target;



@Retention(RetentionPolicy.RUNTIME)

@Target(ElementType.METHOD)

public @interface Timed {

}

```

```java

package demo.aop;



import org.aspectj.lang.ProceedingJoinPoint;

import org.aspectj.lang.annotation.Around;

import org.aspectj.lang.annotation.Aspect;

import org.springframework.stereotype.Component;



@Aspect

@Component

public class TimingAspect {



    @Around("@annotation(demo.aop.Timed)")

    public Object measure(ProceedingJoinPoint joinPoint) throws Throwable {

        long started = System.nanoTime();

        try {

            return joinPoint.proceed();

        } finally {

            long tookMs = (System.nanoTime() - started) / 1_000_000;

            System.out.println(joinPoint.getSignature() + " took " + tookMs + " ms");

        }

    }

}

```

```java

package demo.aop;



import org.springframework.stereotype.Service;



@Service

public class ReportService {



    @Timed

    public String buildReport(long userId) {

        return "report for " + userId;

    }

}

```

Варианты proxy:

| Механизм          | Как создаётся                           | Что перехватывает                                                    | Где ломается                                                                       |
| ----------------- | --------------------------------------- | -------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| JDK dynamic proxy | Proxy implements interfaces             | Вызовы методов interface через proxy                                 | Метод не в interface, injection по concrete class, ожидание class type             |
| CGLIB proxy       | Runtime subclass target-класса          | Вызовы override-able методов класса через proxy                      | `final class`, `final method`, `private method`, сложнее с Kotlin final-by-default |
| AspectJ weaving   | Bytecode weaving compile-time/load-time | Больше join points: method call/execution, constructor, field access | Сложнее build/runtime setup, выше operational complexity                           |

В plain Spring Framework дефолтная логика такая: если target реализует interface, Spring может использовать JDK dynamic proxy; если interface нет, нужен CGLIB. В Spring Boot auto-configuration по умолчанию использует CGLIB proxies; JDK proxy можно включить через `spring.aop.proxy-target-class=false`.

На практике Spring AOP часто используется даже когда ты не пишешь `@Aspect` руками:

- `@Transactional` — transaction interceptor;

- `@Cacheable` / `@CacheEvict` — cache interceptor;

- `@Async` — async execution interceptor;

- `@Retryable` из Spring Retry — retry interceptor;

- `@PreAuthorize` / `@PostAuthorize` — method security interceptor;

- custom audit/metrics/idempotency — твои собственные aspects.

Важный production-нюанс: порядок advisors меняет семантику. Например, retry вокруг transaction и transaction вокруг retry — разные вещи.

```mermaid

flowchart TD

    A[Client call] --> B[Retry interceptor]

    B --> C[Transaction interceptor]

    C --> D[Target method]

    D --> C

    C --> B

    B --> A

```

Если retry снаружи transaction, каждая попытка может открыть новую транзакцию. Если transaction снаружи retry, retry может происходить внутри одной transaction boundary, что часто ломает ожидания после первой database exception.

## Senior answer (30-60 секунд на собесе)

Spring AOP — это proxy-based механизм для добавления cross-cutting concerns вокруг методов Spring beans: транзакции, security, caching, retry, logging, metrics. В production он нужен, чтобы инфраструктурная логика была централизована и не размазывалась по бизнес-коду.

Под капотом Spring на этапе создания bean проверяет advisors, создаёт JDK dynamic proxy или CGLIB proxy и отдаёт в container proxy вместо target. Когда клиент вызывает метод, proxy прогоняет вызов через interceptor chain и только потом вызывает настоящий target method.

Ломается это на self-invocation, объектах созданных через `new`, `private`/`final` методах, слишком широких pointcut-ах и неправильном порядке advisors. Trade-off: бизнес-код чище, но поведение становится неявным, debugging сложнее, есть proxy constraints и небольшой runtime overhead. Не стоит использовать Spring AOP для доменной логики, hot-path low-latency кода, сложных бизнес-ветвлений и случаев, где нужен перехват constructor/field/static calls — там лучше явный код или AspectJ.

## Production case

Симптом: batch import платежей должен был обрабатывать каждую строку в отдельной транзакции. Ожидание: одна плохая строка откатывается, остальные строки коммитятся. Факт: при одной ошибке откатывался весь batch.

Исходный код выглядел правдоподобно:

```java

package demo.payments;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Propagation;

import org.springframework.transaction.annotation.Transactional;



@Service

public class PaymentImportService {



    @Transactional

    public void importBatch(Iterable<String> rows) {

        for (String row : rows) {

            importOne(row);

        }

    }



    @Transactional(propagation = Propagation.REQUIRES_NEW)

    public void importOne(String row) {

        if (row.isBlank()) {

            throw new IllegalArgumentException("empty row");

        }

        // paymentRepository.save(...)

    }

}

```

Гипотезы:

- `REQUIRES_NEW` не работает из-за connection pool;

- exception не тот, rollback rules не совпадают;

- outer transaction перехватывает exception;

- проблема в batch insert или flush mode;

- AOP proxy не участвует.

Как проверяли:

- включили `TRACE` для `org.springframework.transaction.interceptor`;

- вывели `paymentImportService.getClass()` и увидели CGLIB proxy;

- breakpoint в `TransactionInterceptor` показал вход в `importBatch`, но не в `importOne`;

- сделали тестовый вызов `importOne()` из другого bean — новая транзакция появилась;

- посмотрели call stack: внутри batch был прямой вызов `this.importOne(row)`.

Root cause: self-invocation. `importBatch()` и `importOne()` находятся в одном target object. Вызов `importOne()` внутри класса не проходит через Spring proxy, поэтому `@Transactional(REQUIRES_NEW)` не применяется.

Фикс: вынесли обработку одной строки в отдельный Spring bean, чтобы вызов стал внешним и прошёл через proxy.

```java

package demo.payments;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Propagation;

import org.springframework.transaction.annotation.Transactional;



@Service

public class PaymentItemService {



    @Transactional(propagation = Propagation.REQUIRES_NEW)

    public void importOne(String row) {

        if (row.isBlank()) {

            throw new IllegalArgumentException("empty row");

        }

        // paymentRepository.save(...)

    }

}

```

```java

package demo.payments;



import org.springframework.stereotype.Service;



@Service

public class PaymentImportService {



    private final PaymentItemService itemService;



    public PaymentImportService(PaymentItemService itemService) {

        this.itemService = itemService;

    }



    public void importBatch(Iterable<String> rows) {

        for (String row : rows) {

            itemService.importOne(row);

        }

    }

}

```

Как предотвратили повтор:

- добавили integration test: одна плохая строка не должна откатывать весь batch;

- в review checklist добавили правило: `@Transactional`, `@Async`, `@Cacheable`, `@Retryable` не ставить на методы, которые вызываются только из того же класса;

- включили transaction debug logs в non-prod profile;

- добавили ArchUnit-проверку на self-invocation к методам с инфраструктурными аннотациями;

- для batch-сценариев стали явно рисовать transaction boundary в design notes.

## Что упускают на Middle, но обязаны знать на Senior

1. **Self-invocation — это не “Spring глючит”, а прямое следствие proxy model.**

   Middle говорит: “аннотация не сработала”. Senior говорит точнее: “external call через proxy перехватывается, internal call через `this` идёт напрямую в target”.

2. **Spring AOP и AspectJ — разные уровни механизма.**

   Spring AOP использует runtime proxy и работает с Spring beans. AspectJ weaving меняет bytecode и может покрывать self-invocation, constructor calls, field access и объекты вне Spring container.

3. **Тип proxy влияет на type system и interception.**

   JDK proxy реализует interface, но не является subclass target-класса. CGLIB создаёт subclass, но не может override `final`. Поэтому injection by interface обычно безопаснее, а Kotlin без `all-open` plugin часто ломает expectations.

4. **Порядок interceptors меняет бизнес-семантику.**

   `@Retryable` + `@Transactional`, `@Async` + `@Transactional`, method security + transaction — это не просто набор аннотаций. Важно, кто снаружи цепочки, а кто внутри.

5. **Pointcut — это blast radius.**

   `execution(* com.company..*(..))` может случайно перехватить health checks, repositories, scheduled jobs, serialization-heavy методы или sensitive arguments. На Senior уровне ждут ответа про latency, PII в логах, cardinality metrics и operational safety.

6. **AOP делает поведение неявным.**

   Код метода не показывает, что вокруг него есть transaction, retry, security и metrics. Это удобно до первого incident, поэтому нужны observability, tests и понятные conventions.

## Типичные ошибки и антипаттерны

### 1. Self-invocation с `@Cacheable`

```java

package demo.cache;



import org.springframework.cache.annotation.Cacheable;

import org.springframework.stereotype.Service;



@Service

public class PriceService {



    public int price(String sku) {

        return cachedPrice(sku); // this.cachedPrice(sku), proxy не участвует

    }



    @Cacheable("prices")

    public int cachedPrice(String sku) {

        System.out.println("expensive call");

        return 100;

    }

}

```

Почему ломается: `price()` вызывает `cachedPrice()` внутри target object. Cache interceptor не вызывается, кэш не используется.

Нормальный фикс — вынести cached operation в отдельный bean:

```java

package demo.cache;



import org.springframework.cache.annotation.Cacheable;

import org.springframework.stereotype.Service;



@Service

public class CachedPriceService {



    @Cacheable("prices")

    public int cachedPrice(String sku) {

        System.out.println("expensive call");

        return 100;

    }

}

```

### 2. Advice на `private` методе

```java

package demo.users;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class UserService {



    public void register(String email) {

        saveUser(email);

    }



    @Transactional

    private void saveUser(String email) {

        // insert user

    }

}

```

Почему ломается: `private` метод не является внешним proxy contract. Его нельзя вызвать через proxy как отдельную операцию.

Правильно — ставить transaction boundary на метод use case:

```java

package demo.users;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class UserService {



    @Transactional

    public void register(String email) {

        // insert user

    }

}

```

### 3. `final` метод при class-based proxy

```java

package demo.invoice;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class InvoiceService {



    @Transactional

    public final void closeInvoice(long id) {

        // update invoice

    }

}

```

Почему ломается: CGLIB proxy — это subclass. Чтобы перехватить метод, subclass должен его override. `final` метод override запрещает.

Особенно часто это всплывает в Kotlin: классы и методы final по умолчанию, поэтому для Spring обычно используют `kotlin-spring` / `all-open` plugin.

### 4. Слишком широкий pointcut

```java

package demo.audit;



import java.util.Arrays;

import org.aspectj.lang.ProceedingJoinPoint;

import org.aspectj.lang.annotation.Around;

import org.aspectj.lang.annotation.Aspect;

import org.springframework.stereotype.Component;



@Aspect

@Component

public class BadLoggingAspect {



    @Around("execution(* com.company..*(..))")

    public Object logEverything(ProceedingJoinPoint joinPoint) throws Throwable {

        System.out.println("args=" + Arrays.toString(joinPoint.getArgs()));

        return joinPoint.proceed();

    }

}

```

Почему ломается в production:

- логируются passwords, tokens, personal data;

- `toString()` на entity может триггерить lazy loading;

- растёт latency на hot path;

- high-cardinality логи и метрики взрывают storage;

- aspect может перехватить infrastructure code, который не должен логироваться.

Лучше делать explicit annotation-based pointcut:

```java

package demo.audit;



import java.lang.annotation.ElementType;

import java.lang.annotation.Retention;

import java.lang.annotation.RetentionPolicy;

import java.lang.annotation.Target;



@Retention(RetentionPolicy.RUNTIME)

@Target(ElementType.METHOD)

public @interface Audited {

}

```

### 5. `@Around` проглатывает exception

```java

package demo.safe;



import org.aspectj.lang.ProceedingJoinPoint;

import org.aspectj.lang.annotation.Around;

import org.aspectj.lang.annotation.Aspect;

import org.springframework.stereotype.Component;



@Aspect

@Component

public class BadSafeAspect {



    @Around("@annotation(demo.safe.Safe)")

    public Object suppressException(ProceedingJoinPoint joinPoint) throws Throwable {

        try {

            return joinPoint.proceed();

        } catch (Exception ex) {

            return null;

        }

    }

}

```

Почему ломается: exception исчезает из call stack. Transaction rollback, retry, alerting и API error contract могут не сработать. Данные могут остаться в частично изменённом состоянии.

Правильно — логировать и пробрасывать дальше, если подавление ошибки не является явным бизнес-контрактом:

```java

package demo.safe;



import org.aspectj.lang.ProceedingJoinPoint;

import org.aspectj.lang.annotation.Around;

import org.aspectj.lang.annotation.Aspect;

import org.springframework.stereotype.Component;



@Aspect

@Component

public class SafeLoggingAspect {



    @Around("@annotation(demo.safe.Safe)")

    public Object logAndRethrow(ProceedingJoinPoint joinPoint) throws Throwable {

        try {

            return joinPoint.proceed();

        } catch (Exception ex) {

            System.out.println("failed: " + joinPoint.getSignature());

            throw ex;

        }

    }

}

```

### 6. `@Async` и ожидание transaction/security context в другом потоке

```java

package demo.async;



import org.springframework.scheduling.annotation.Async;

import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class NotificationService {



    @Async

    @Transactional

    public void sendAfterCommit(long orderId) {

        // отправка уведомления и запись статуса

    }

}

```

Почему опасно: `@Async` переносит выполнение в другой thread. ThreadLocal-контексты вроде MDC, SecurityContext и transaction context сами по себе не переезжают. Плюс порядок async/transaction interceptors влияет на то, где реально открывается транзакция.

Нормальный подход: явно отделять post-commit event, outbox или transaction synchronization. Для контекстов — использовать `TaskDecorator`, но не полагаться на магию.

## Практика руками

- [ ] **Минимальный timing aspect.** Создай Spring Boot проект со `spring-boot-starter-aop`, аннотацию `@Timed`, `TimingAspect` через `@Around`, service method и REST endpoint. Проверяемый результат: в логах появляется время выполнения только у метода с `@Timed`.

- [ ] **Сломать self-invocation.** Сделай `outer()` и `@Timed inner()` в одном service. Вызови `inner()` из `outer()`. Проверяемый результат: aspect не срабатывает. Потом вынеси `inner()` в другой bean — aspect начинает срабатывать.

- [ ] **Сравнить JDK proxy и CGLIB.** Сделай interface `PaymentService` и implementation. Запусти с `spring.aop.proxy-target-class=false`, выведи `bean.getClass()`. Потом включи `true`. Проверяемый результат: разные proxy class names и понимание, почему injection by interface безопаснее при JDK proxy.

- [ ] **Проверить порядок aspects.** Создай два `@Around` aspects с `@Order(1)` и `@Order(2)`. Каждый пишет `before/after`. Проверяемый результат: `order1 before → order2 before → target → order2 after → order1 after`.

- [ ] **Посмотреть transaction proxy в логах.** Включи конфиг:

```properties

logging.level.org.springframework.aop=DEBUG

logging.level.org.springframework.transaction.interceptor=TRACE

```

Вызови `@Transactional` метод извне и через self-invocation. Проверяемый результат: при внешнем вызове есть transaction interceptor logs, при self-invocation их нет.

## Interview questions

1. Что такое Spring AOP и какие задачи он решает в backend-приложении?

2. Чем отличаются `aspect`, `advice`, `pointcut`, `join point`, `advisor` и `proxy`?

3. Почему `@Transactional` может не сработать, если метод вызывается из другого метода того же класса?

4. Чем JDK dynamic proxy отличается от CGLIB proxy? Как это влияет на injection by interface/class?

5. Почему `private` и `final` методы плохо сочетаются со Spring AOP?

6. Что произойдёт при комбинации `@Retryable` и `@Transactional`? Почему порядок interceptors критичен?

7. Чем Spring AOP отличается от AspectJ weaving? Когда proxy-based AOP недостаточно?

8. Почему широкий pointcut может быть production-инцидентом, даже если функционально всё работает?

9. Что будет с `@Async`, `@Transactional`, MDC и SecurityContext, если метод уйдёт в другой thread?

## Шпаргалка на 30 секунд

- Spring AOP = proxy вокруг Spring bean, а не полноценное bytecode weaving.

- Перехватываются внешние вызовы через proxy; `this.method()` proxy обходит.

- JDK proxy = interface-based; CGLIB = subclass-based; `final`/`private` мешают interception.

- `@Transactional`, `@Cacheable`, `@Async`, `@Retryable`, method security — это всё proxy/interceptor model.

- Главные production-ловушки: self-invocation, порядок advisors, широкий pointcut, проглоченные exceptions, ThreadLocal-контексты с `@Async`.

- Для точности чаще используй annotation-based pointcuts, а не `execution(* com.company..*(..))`.

## Что почитать дальше

- **Spring Framework Reference — Core AOP / Aspect Oriented Programming with Spring** — базовая официальная модель: aspect, advice, pointcut, proxy, ограничения Spring AOP.

  https://docs.spring.io/spring-framework/reference/core/aop.html

- **Spring Framework Reference — Proxying Mechanisms** — самая важная страница про JDK proxy, CGLIB, self-invocation и ограничения proxy-based подхода.

  https://docs.spring.io/spring-framework/reference/core/aop/proxying.html

- **Spring Framework Reference — Using `@Transactional`** — показывает, почему декларативные транзакции завязаны на proxy mode и external method calls.

  https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html

- **Spring Boot Reference — Aspect-Oriented Programming** — коротко про Boot auto-configuration и настройку `spring.aop.proxy-target-class`.

  https://docs.spring.io/spring-boot/reference/features/aop.html

## Недостающие смежные темы

- **Spring Transactions** — propagation, isolation, rollback rules и transaction boundary почти всегда спрашивают рядом со Spring AOP.

- **Transaction Propagation** — `REQUIRED`, `REQUIRES_NEW`, `NESTED` без понимания proxy часто объясняют неправильно.

- **Spring Bean Lifecycle** — нужно понимать, на каком этапе создаётся proxy и почему target object отличается от bean reference в context.

- **BeanPostProcessor / AutoProxyCreator** — конкретный механизм, через который Spring подменяет target на proxy.

- **JDK Dynamic Proxy vs CGLIB vs ByteBuddy** — JVM-level основа proxy-механизмов.

- **Spring Security Method Security** — `@PreAuthorize` и порядок security interceptors относительно transactions.

- **Spring Retry + Transactions** — частая production-ловушка из-за порядка retry и transaction boundary.
