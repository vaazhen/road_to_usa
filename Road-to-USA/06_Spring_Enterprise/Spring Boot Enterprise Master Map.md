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

  - "[[06_Spring_Enterprise/Spring Bean Lifecycle|Spring Bean Lifecycle]]"

  - "[[06_Spring_Enterprise/Spring Boot Autoconfiguration|Spring Boot Autoconfiguration]]"

  - "[[06_Spring_Enterprise/Spring AOP|Spring AOP]]"

  - "[[06_Spring_Enterprise/Spring Transactions|Spring Transactions]]"

  - "[[06_Spring_Enterprise/Spring Security JWT OAuth2 OIDC|Spring Security JWT OAuth2 OIDC]]"

  - "[[06_Spring_Enterprise/Spring Testing Strategy|Spring Testing Strategy]]"

  - "[[06_Spring_Enterprise/WebFlux Reactor|WebFlux Reactor]]"

  - "[[06_Spring_Enterprise/Testcontainers|Testcontainers]]"

  - "Spring Modulith"

---

# Spring/Spring Boot Enterprise Master Map

## TL;DR

Spring/Spring Boot на Senior-уровне — это не «уметь поднять REST controller», а понимать, как контейнер создаёт приложение, как auto-configuration принимает решения, где появляются proxy, как транзакции/security/testing/observability связаны с lifecycle и что ломается в production.

Главная карта: **Core container → Boot auto-configuration → Web/Data/Security → Testing → Observability → Operations → Architecture**. Если провалился в одном слое, симптомы часто проявятся в другом: например, ошибка lifecycle выглядит как проблема Kubernetes readiness, а ошибка AOP — как «не работает transaction».

---

## Mental model

Представь Spring Boot enterprise-приложение как аэропорт.

`ApplicationContext` — диспетчерская вышка. Она знает все рейсы: какие самолёты должны вылететь, какие службы нужны, какие гейты свободны. `BeanDefinition` — расписание и техническая карточка рейса, а не сам самолёт. `BeanPostProcessor` — службы, которые проверяют самолёт перед вылетом: безопасность, топливо, багаж, документы. `AutoConfiguration` — система, которая смотрит на доступные службы аэропорта и решает: если есть международный терминал и пограничники, включаем международные рейсы; если нет — не включаем.

AOP proxy — это не самолёт, а gate-agent перед посадкой. Пассажир, который проходит через gate, получает проверку билета, security и boarding. Но экипаж, который ходит внутри самолёта, не проходит gate заново — это `this.method()` и self-invocation.

Actuator/observability — табло, радары и логи диспетчерской. Они не чинят самолёт, но позволяют понять, где задержка: на security, fuel, runway, baggage или weather.

Где метафора ломается так же, как реальный Spring:

- самолёт, собранный не через аэропорт (`new`), не виден диспетчерской — Spring не применит lifecycle/AOP/config;

- если gate-agent слишком рано посадил пассажиров, рейс может стартовать до готовности аэропорта — side effects в `@PostConstruct`;

- если расписание меняется после того, как самолёты уже улетели, поздно менять `BeanDefinition` — неправильная фаза extension point;

- если два самолёта требуют друг друга как обязательные детали, конвейер сборки встаёт — constructor circular dependency;

- если табло показывает green, но downstream не готов, значит readiness была смоделирована неверно — operational bug, а не «проблема Spring».

---

## Как это работает внутри

На Senior-собесе важно уметь связать темы в один runtime-flow.

```mermaid

flowchart TD

  A[Dependencies and classpath] --> B[SpringApplication]

  B --> C[Environment and ConfigData]

  C --> D[AutoConfiguration import selection]

  D --> E[BeanDefinition registry]

  E --> F[BeanFactoryPostProcessor]

  F --> G[BeanPostProcessor registration]

  G --> H[Singleton bean creation]

  H --> I[Dependency injection]

  I --> J[Lifecycle callbacks]

  J --> K[AOP proxy creation]

  K --> L[Web/Data/Security infrastructure]

  L --> M[ApplicationRunner and events]

  M --> N[Actuator readiness]

  N --> O[Production traffic]

  O --> P[Metrics logs traces]

  P --> Q[Graceful shutdown]

```

Spring Framework даёт базовые механизмы: IoC container, dependency injection, AOP, transactions, data access, web stack, testing support. Spring Boot поверх этого добавляет opinionated startup: starters, auto-configuration, externalized configuration, embedded server, Actuator, observability, health/readiness/liveness, buildpacks, AOT/native support.

> [!note] Версия заметки

> Ориентир: Spring Framework 6.x/7.x, Spring Boot 3.x/4.x, Java 21-25. Для production 2026 важно знать Boot 3 как массовую базу и Boot 4/Framework 7 как новый горизонт: modularized auto-configuration, Jakarta baseline, AOT/native, обновлённое testing API и более строгие требования к observability/security.

### 1. Core container

Core container отвечает за создание и связывание объектов. На уровне runtime это не «Spring ищет классы и магически всё запускает», а цепочка:

1. загрузить configuration metadata;

2. зарегистрировать `BeanDefinition`;

3. применить `BeanDefinitionRegistryPostProcessor` и `BeanFactoryPostProcessor`;

4. зарегистрировать `BeanPostProcessor`;

5. создать non-lazy singleton beans;

6. внедрить зависимости;

7. вызвать lifecycle callbacks;

8. применить post-processing и AOP proxy;

9. отдать наружу exposed bean, часто proxy, а не raw target.

Связанные заметки: [[06_Spring_Enterprise/Spring Bean Lifecycle|Spring Bean Lifecycle]], [[06_Spring_Enterprise/Spring AOP|Spring AOP]], [[06_Spring_Enterprise/Spring Boot Autoconfiguration|Spring Boot Autoconfiguration]].

> [!warning] Senior checkpoint

> Если кандидат не различает `BeanDefinition`, target object и exposed proxy, он почти наверняка будет путаться в `@Transactional`, `@Async`, `@Cacheable`, circular dependencies и test context issues.

### 2. Boot auto-configuration

Boot смотрит на classpath, properties, existing beans и environment. Потом применяет conditional auto-configuration. Пример: если есть web stack, Jackson, embedded server и нет пользовательской конфигурации, Boot соберёт web application почти без ручной настройки.

```mermaid

flowchart LR

  CP[Classpath] --> C[Conditions]

  ENV[Environment properties] --> C

  USER[User beans] --> C

  C --> AC[AutoConfiguration classes]

  AC --> BD[BeanDefinitions]

  BD --> CTX[ApplicationContext]

```

Ключевой нюанс: auto-configuration не создаёт всё подряд. Она создаёт bean только если совпали conditions. Поэтому `ConditionEvaluationReport` и `--debug` — нормальный Senior-инструмент диагностики, а не «что-то для новичков».

| Механизм                    | Что делает                                         | Senior-нюанс                                             |
| --------------------------- | -------------------------------------------------- | -------------------------------------------------------- |
| `@ConditionalOnClass`       | Проверяет наличие класса                           | Classpath меняет поведение приложения                    |
| `@ConditionalOnMissingBean` | Не создаёт bean, если пользователь уже создал свой | User configuration wins, но порядок важен                |
| `@ConfigurationProperties`  | Биндит external config                             | Ошибки config лучше валидировать при startup             |
| `AutoConfiguration.imports` | Регистрирует auto-config classes                   | В Boot 3+ основной путь для custom auto-config           |
| `ConditionEvaluationReport` | Показывает matched/unmatched conditions            | Первый инструмент при “почему bean появился/не появился” |

### 3. Web layer

В Spring enterprise обычно есть два web stack:

| Stack      | Модель                      | Когда выбирать                                                     | Где ломается                                    |
| ---------- | --------------------------- | ------------------------------------------------------------------ | ----------------------------------------------- |
| Spring MVC | Servlet/thread-per-request  | CRUD, internal APIs, blocking DB/JPA                               | Thread pool starvation, sync downstream calls   |
| WebFlux    | Event loop/reactive streams | High concurrency IO, streaming, gateway, reactive stack end-to-end | Blocking на event loop, неправильные schedulers |

Spring MVC проще для большинства backend-систем. WebFlux нужен не «потому что быстрее», а когда реально есть reactive chain, backpressure/streaming или огромное количество concurrent IO. Если внутри WebFlux стоит blocking JDBC/JPA без изоляции на boundedElastic/virtual threads, система часто становится хуже, чем обычный MVC.

Связанные заметки: [[06_Spring_Enterprise/WebFlux Reactor|WebFlux Reactor]], [[09_System_Design/API Design|API Design]], [[08_Integration_Kafka_Redis/WebSocket|WebSocket]], [[08_Integration_Kafka_Redis/gRPC Basics|gRPC Basics]].

### 4. Data and transactions

Spring data layer — это не только `JpaRepository`. Senior обязан объяснить, где проходит transaction boundary, кто открывает connection, где хранится transaction state и почему транзакция не переезжает сама в другой thread.

```mermaid

sequenceDiagram

  participant Client

  participant Proxy as AOP Proxy

  participant TI as TransactionInterceptor

  participant TM as PlatformTransactionManager

  participant DB as Database

  Client->>Proxy: service.method()

  Proxy->>TI: around advice

  TI->>TM: begin transaction

  TM->>DB: acquire connection/session

  TI->>Proxy: invoke target

  Proxy-->>TI: return or exception

  TI->>TM: commit or rollback

  TM-->>DB: release resources

```

Связанные заметки: [[06_Spring_Enterprise/Spring Transactions|Spring Transactions]], [[06_Spring_Enterprise/Transaction Propagation|Transaction Propagation]], [[07_Databases/Transaction Isolation|Transaction Isolation]], [[06_Spring_Enterprise/Testcontainers|Testcontainers]], [[07_Databases/Flyway Liquibase|Flyway Liquibase]].

> [!danger] Production rule

> `@Transactional` — это metadata. Реальную работу делает `TransactionInterceptor` через AOP proxy. Вызов через `this`, `private` method, ранний lifecycle callback или другой thread ломает ожидания.

### 5. Security

Spring Security — это filter chain + authentication manager + authorization rules + security context. Для modern backend важно разделять:

| Сценарий                    | Что использовать                            | Что проверять                                  |
| --------------------------- | ------------------------------------------- | ---------------------------------------------- |
| Browser login               | OAuth2 Login / OIDC                         | session, CSRF, redirect URI, SameSite          |
| REST API as resource server | OAuth2 Resource Server JWT                  | issuer, audience, expiry, JWK rotation, scopes |
| Service-to-service          | mTLS, client credentials, workload identity | token exchange, least privilege, rotation      |
| Method-level rules          | `@PreAuthorize`, authorization managers     | proxy order, SpEL, tests                       |

Связанная заметка: [[06_Spring_Enterprise/Spring Security JWT OAuth2 OIDC|Spring Security JWT OAuth2 OIDC]].

### 6. Testing strategy

Spring testing на Senior-уровне — это не «много `@SpringBootTest`». Это правильная пирамида:

| Уровень     | Что проверяет                          | Инструменты                                | Что mock-ать                       | Что НЕ mock-ать                       |
| ----------- | -------------------------------------- | ------------------------------------------ | ---------------------------------- | ------------------------------------- |
| Unit        | Доменная логика, branching, edge cases | JUnit, AssertJ, Mockito                    | Внешние порты, clock, id generator | Саму логику под тестом                |
| Slice       | Один Spring-слой                       | `@WebMvcTest`, `@DataJpaTest`, `@JsonTest` | Соседние слои                      | Проверяемый слой                      |
| Integration | Wiring нескольких слоёв                | `@SpringBootTest`, Testcontainers          | Paid/remote APIs                   | DB dialect, migrations, serialization |
| Contract    | Совместимость API/events               | Pact, Spring Cloud Contract, schema tests  | Реальный network                   | Контракт между сервисами              |
| Smoke       | Критичный путь в deployed env          | REST client, probes, synthetic tests       | Почти ничего                       | Deployment confidence                 |

Связанные заметки: [[06_Spring_Enterprise/Spring Testing Strategy|Spring Testing Strategy]], [[06_Spring_Enterprise/Testcontainers|Testcontainers]].

### 7. Observability and Actuator

Actuator — это production interface приложения. Он даёт health, metrics, info, env, loggers, mappings и другие endpoints. Observability в Boot строится вокруг logs, metrics, traces и Micrometer Observation.

```mermaid

flowchart LR

  App[Spring Boot app] --> Actuator[Actuator endpoints]

  App --> Micrometer[Micrometer metrics]

  App --> Traces[Micrometer tracing / OpenTelemetry]

  App --> Logs[Structured logs]

  Actuator --> K8S[Kubernetes probes]

  Micrometer --> Prom[Prometheus]

  Traces --> OTel[OpenTelemetry collector]

  Logs --> Loki[Loki or ELK]

```

| Signal    | Что отвечает                     | Senior-вопрос                                        |
| --------- | -------------------------------- | ---------------------------------------------------- |
| Health    | Можно ли использовать dependency | Что делает app unhealthy?                            |
| Readiness | Можно ли слать traffic           | Когда consumer/API должен начать принимать нагрузку? |
| Liveness  | Жив ли process                   | Не рестартим ли pod из-за временной DB-проблемы?     |
| Metrics   | Числа по поведению               | Есть ли SLI/SLO, cardinality, saturation?            |
| Traces    | Путь запроса                     | Где latency: app, DB, Kafka, downstream?             |
| Logs      | События                          | Есть ли correlation id и PII filtering?              |

Связанные заметки: [[12_Observability_Production/Observability Master Map|Observability Master Map]], [[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]], [[08_Integration_Kafka_Redis/Circuit Breaker Retry Timeout Backoff|Circuit Breaker Retry Timeout Backoff]].

### 8. Operations and deployment

Spring Boot enterprise живёт не в IDE, а в контейнере/VM/Kubernetes. Senior должен знать:

- graceful shutdown;

- readiness/liveness/startup probes;

- connection pool sizing;

- thread pool sizing;

- config/secrets management;

- rolling deploy;

- compatibility migrations;

- autoscaling signals;

- memory limits and JVM ergonomics;

- startup time and AOT/native trade-offs.

> [!warning] Частый production-баг

> Приложение стартует consumer в `@PostConstruct`, получает сообщения до readiness, падает на неготовом downstream, а команда ищет проблему в Kafka. Root cause — неправильное понимание Spring lifecycle.

### 9. Architecture layer

Spring не должен диктовать архитектуру. Хороший Spring enterprise codebase держит бизнес-модель отдельно от framework details. Framework должен быть adapter layer, а не доменная модель.

Связанные заметки: [[10_Architecture/Architecture Master Map|Architecture Master Map]], [[10_Architecture/DDD|DDD]], [[10_Architecture/Bounded Context|Bounded Context]], [[10_Architecture/Hexagonal Architecture|Hexagonal Architecture]], [[10_Architecture/Clean Architecture|Clean Architecture]], [[10_Architecture/Microservices vs Modular Monolith|Microservices vs Modular Monolith]], Spring Modulith.

| Архитектурная форма | Где Spring уместен           | Где опасность                                       |
| ------------------- | ---------------------------- | --------------------------------------------------- |
| Layered monolith    | Быстрое CRUD-приложение      | Service layer превращается в God object             |
| Modular monolith    | Domain-aligned modules       | Нужны enforcement tests, иначе модули фиктивные     |
| Microservices       | Независимые bounded contexts | Network, data consistency, observability complexity |
| Hexagonal           | Adapters around domain       | Overengineering для простых CRUD                    |
| Event-driven        | Async integration            | Idempotency, ordering, retries, outbox              |

---

## Senior answer (30-60 секунд на собесе)

Spring Boot enterprise application я рассматриваю как несколько слоёв поверх Spring Framework: container/lifecycle, auto-configuration, web/data/security infrastructure, testing, observability и operational lifecycle.

В production важно не просто знать аннотации, а понимать runtime: когда создаётся bean, когда появляется proxy, почему `@Transactional` зависит от AOP, как Boot решает conditions, как Actuator связан с readiness/liveness, где проходят transaction boundaries и как это тестировать без in-memory иллюзий.

Под капотом Boot собирает `ApplicationContext`, биндит environment, импортирует auto-configuration по conditions, регистрирует bean definitions, создаёт singleton beans, применяет post-processors/proxies и поднимает web/actuator infrastructure. Ломается это на self-invocation, premature initialization, broad auto-config conditions, неправильных transaction boundaries, blocking calls в reactive stack, невалидной security config, неготовых probes и тестах, которые mock-ают реальность.

Trade-off Spring Boot — высокая скорость delivery и богатая экосистема против неявности, classpath magic и сложной диагностики. Не стоит использовать Spring Boot как оправдание для framework-driven domain model, бессмысленного WebFlux, глобальных `@SpringBootTest` и production features без observability.

---

## Production case

Симптом: после миграции на Kubernetes сервис периодически терял первые Kafka-сообщения после rolling deploy. В логах были `NullPointerException` в mapper-е и occasional `LazyInitializationException`, хотя локально и в staging всё проходило.

Гипотезы:

1. Kafka rebalance issue.

2. Race condition в consumer group.

3. Проблема с Hibernate session.

4. Неправильный deployment readiness.

5. Circular dependency или lifecycle issue.

Как проверяли:

- включили actuator readiness/liveness endpoints;

- сравнили timestamps: `ApplicationStartedEvent`, `ApplicationReadyEvent`, старт Kafka listener, первый consumed record;

- включили transaction logs `org.springframework.transaction.interceptor=TRACE`;

- посмотрели `ConditionEvaluationReport`, чтобы понять, какие Kafka/Spring Data auto-config включились;

- добавили temporary log в `BeanPostProcessor`, чтобы увидеть proxy creation;

- подняли integration test с Testcontainers Kafka/PostgreSQL.

Root cause: consumer стартовал из `@PostConstruct` custom bean-а. В этот момент не весь context был готов, часть proxies ещё не была корректно использована через внешние bean-вызовы, warmup cache не завершился, readiness ещё была false, но consumer уже принимал сообщения. Плюс один transactional метод вызывался через self-invocation, поэтому `@Transactional` не открывал transaction там, где команда ожидала.

Фикс:

- запуск consumer перевели на управляемый lifecycle через listener container / `SmartLifecycle`;

- transactional boundary вынесли в отдельный service bean;

- readiness стала учитывать warmup и downstream critical dependencies;

- добавили integration test, где приложение стартует полностью и только после `ApplicationReadyEvent` начинает принимать сообщения;

- добавили ArchUnit rule: запретить `@PostConstruct` methods, которые вызывают внешние network/consumer start operations.

Минимальный пример правильного lifecycle-компонента:

```java

package demo;



import java.util.concurrent.atomic.AtomicBoolean;

import org.springframework.context.SmartLifecycle;

import org.springframework.stereotype.Component;



@Component

public class ConsumerLifecycle implements SmartLifecycle {

    private final MessageConsumer consumer;

    private final AtomicBoolean running = new AtomicBoolean(false);



    public ConsumerLifecycle(MessageConsumer consumer) {

        this.consumer = consumer;

    }



    @Override

    public void start() {

        if (running.compareAndSet(false, true)) {

            consumer.start();

        }

    }



    @Override

    public void stop() {

        if (running.compareAndSet(true, false)) {

            consumer.stop();

        }

    }



    @Override

    public boolean isRunning() {

        return running.get();

    }



    @Override

    public int getPhase() {

        return 100;

    }

}



interface MessageConsumer {

    void start();

    void stop();

}

```

---

## Что упускают на Middle, но обязаны знать на Senior

1. **Spring Boot не заменяет Spring Framework.**

   Boot — слой opinionated configuration поверх Framework. Если не понимаешь container/lifecycle/AOP, Boot будет выглядеть как магия.

2. **Auto-configuration — это deterministic condition system.**

   Senior умеет открыть `ConditionEvaluationReport` и объяснить, почему bean появился или не появился.

3. **Proxy меняет object identity and behavior.**

   Внешний код часто получает proxy, а не target. Отсюда следуют self-invocation bugs, transaction/security/cache surprises, class-vs-interface injection issues.

4. **Readiness приложения не равна “context created”.**

   Для production readiness нужно учитывать warmup, consumers, downstream critical dependencies, migration state и graceful shutdown.

5. **`@SpringBootTest` — дорогой инструмент.**

   Senior выбирает unit/slice/integration/contract/smoke уровень, а не грузит полный context на каждый тест.

6. **Spring Security — это chain, order и context.**

   Ошибки часто в filter chain order, matcher precedence, JWT claim mapping, CSRF/CORS/session assumptions.

7. **Observability надо проектировать как API.**

   Метрики, traces, logs, health groups и actuator exposure должны быть частью production design, а не “добавим потом”.

8. **AOT/native меняет правила игры.**

   Reflection, dynamic proxies, classpath scanning и runtime-generated behavior должны быть понятны AOT engine через hints/metadata.

9. **Reactive stack требует end-to-end мышления.**

   WebFlux поверх blocking JPA часто даёт худшую систему, чем MVC.

10. **Architecture boundaries не появляются от пакетов.**

   Их надо enforce-ить через modules, ArchUnit/Spring Modulith tests, package visibility и контрактные тесты.

---

## Типичные ошибки и антипаттерны

### 1. Считать `@SpringBootApplication` архитектурой

Плохо:

```java

package demo;



import org.springframework.boot.SpringApplication;

import org.springframework.boot.autoconfigure.SpringBootApplication;



@SpringBootApplication

public class DemoApplication {

    public static void main(String[] args) {

        SpringApplication.run(DemoApplication.class, args);

    }

}

```

Сам по себе этот класс ничего не говорит о границах модулей, транзакциях, security, observability или deployment readiness. Это entry point, а не architecture decision.

Лучше иметь понятную структуру и enforcement tests:

```java

package demo.arch;



import com.tngtech.archunit.core.importer.ClassFileImporter;

import com.tngtech.archunit.lang.syntax.ArchRuleDefinition;

import org.junit.jupiter.api.Test;



class ArchitectureTest {

    @Test

    void domainShouldNotDependOnSpring() {

        var classes = new ClassFileImporter().importPackages("demo");

        ArchRuleDefinition.noClasses()

            .that().resideInAPackage("..domain..")

            .should().dependOnClassesThat().resideInAnyPackage("org.springframework..")

            .check(classes);

    }

}

```

### 2. Полный context для каждого теста

Плохо:

```java

@SpringBootTest

class PriceCalculatorTest {

    @Test

    void calculatesDiscount() {

        // pure domain logic, but full Spring context is loaded

    }

}

```

Почему плохо: тест медленный, нестабильный, зависит от config и context cache, хотя проверяет обычную Java-логику.

Лучше:

```java

class PriceCalculatorTest {

    @Test

    void calculatesDiscount() {

        PriceCalculator calculator = new PriceCalculator();

        assertThat(calculator.discounted(100, 10)).isEqualTo(90);

    }

}

```

### 3. `@Transactional` на методе, который вызывается через `this`

```java

@Service

class ImportService {

    void importAll(List<String> rows) {

        for (String row : rows) {

            importOne(row);

        }

    }



    @Transactional

    public void importOne(String row) {

        // expected transaction, but self-invocation bypasses proxy

    }

}

```

Исправление: вынести transactional operation в отдельный Spring bean или изменить границу транзакции.

### 4. WebFlux + blocking JPA без изоляции

```java

@RestController

class OrderController {

    private final OrderRepository repository;



    OrderController(OrderRepository repository) {

        this.repository = repository;

    }



    @GetMapping("/orders/{id}")

    Mono<Order> get(@PathVariable Long id) {

        return Mono.just(repository.findById(id).orElseThrow());

    }

}

```

Проблема: `repository.findById` блокирует event loop. Если stack blocking, используй MVC или явно изолируй blocking work и понимай цену.

### 5. Открыть весь Actuator наружу

```yaml

management:

  endpoints:

    web:

      exposure:

        include: "*"

```

Плохо: можно случайно открыть env/config/loggers/heapdump/mappings. В production endpoints должны быть минимальными, закрытыми security/network policy и с понятной моделью доступа.

### 6. Health check зависит от временно недоступной DB

Если liveness падает из-за DB blip, Kubernetes будет рестартить живое приложение. DB-доступность обычно влияет на readiness, а не liveness.

---

## Практика руками

1. **Собери startup timeline.**

   Добавь listeners на `ApplicationStartingEvent`, `ApplicationEnvironmentPreparedEvent`, `ApplicationPreparedEvent`, `ApplicationStartedEvent`, `ApplicationReadyEvent`, `ContextClosedEvent`. Проверяемый результат: лог с порядком событий и временем.

2. **Разбери auto-configuration report.**

   Запусти приложение с `--debug`, добавь/убери `spring-boot-starter-data-jpa`, сравни matched/unmatched conditions. Проверяемый результат: объяснение, почему появился `DataSource`/`EntityManagerFactory`.

3. **Поймай proxy bug.**

   Сделай `@Transactional` метод и вызови его извне и через `this`. Внутри проверь `TransactionSynchronizationManager.isActualTransactionActive()`. Проверяемый результат: разница `true/false`.

4. **Построй testing pyramid.**

   Для одного CRUD use case сделай unit test доменной логики, `@WebMvcTest`, `@DataJpaTest` с Testcontainers и один `@SpringBootTest`. Проверяемый результат: сравнение скорости и confidence.

5. **Настрой Actuator безопасно.**

   Открой только `health`, `info`, `metrics`, `prometheus`. Сделай health groups для readiness/liveness. Проверяемый результат: разные endpoints для Kubernetes и monitoring.

6. **Проверь graceful shutdown.**

   Сделай endpoint с задержкой, включи graceful shutdown, отправь SIGTERM во время запроса. Проверяемый результат: старый запрос завершился, новые не принимаются.

7. **Сделай Spring Modulith/ArchUnit boundary test.**

   Раздели приложение на modules `orders`, `payments`, `notifications`. Запрети прямые зависимости из `orders` в infrastructure другого модуля. Проверяемый результат: тест падает при нарушении границы.

---

## Interview questions

1. Чем Spring Framework отличается от Spring Boot?

2. Что делает `ApplicationContext`, а что делает `BeanFactory`?

3. Что такое `BeanDefinition` и почему это не bean instance?

4. В каком порядке работают `BeanFactoryPostProcessor` и `BeanPostProcessor`?

5. Когда появляется AOP proxy?

6. Почему `@Transactional` не работает при self-invocation?

7. Чем JDK dynamic proxy отличается от CGLIB proxy?

8. Как Boot решает, какую auto-configuration включить?

9. Что такое `@ConditionalOnMissingBean` и почему user bean обычно wins?

10. Как понять, почему auto-config не сработала?

11. Что такое `ConfigurationProperties` и чем она лучше `@Value` для enterprise config?

12. Как валидировать configuration на startup?

13. Что такое profile explosion и почему это плохо?

14. Как безопасно хранить secrets в Spring Boot?

15. Чем Spring MVC отличается от WebFlux на уровне execution model?

16. Почему blocking call в WebFlux event loop опасен?

17. Когда WebFlux реально оправдан?

18. Что делает `DispatcherServlet`?

19. Как устроен Spring Security filter chain?

20. Чем authentication отличается от authorization?

21. Как resource server валидирует JWT?

22. Что проверять в JWT кроме подписи?

23. Почему CORS и CSRF — разные проблемы?

24. Как работает `@PreAuthorize` и какие там proxy нюансы?

25. Как Spring открывает transaction для `@Transactional` метода?

26. Где хранится transaction state?

27. Почему транзакция не переезжает автоматически в другой thread?

28. Чем `REQUIRED` отличается от `REQUIRES_NEW`?

29. Почему `REQUIRES_NEW` может упереться в connection pool?

30. Как Spring Data JPA transaction defaults влияют на repositories?

31. Где ловить N+1 problem?

32. Почему in-memory H2 может дать ложную уверенность?

33. Когда использовать Testcontainers?

34. Почему не надо всё тестировать через `@SpringBootTest`?

35. Что такое slice tests?

36. Как работает Spring TestContext cache?

37. Когда использовать contract tests?

38. Какие Actuator endpoints стоит открывать в production?

39. Чем readiness отличается от liveness?

40. Что нельзя класть в liveness check?

41. Как Micrometer связывает metrics и observations?

42. Как не убить Prometheus cardinality?

43. Что должно быть в structured logs?

44. Как делать correlation id across services?

45. Что происходит при graceful shutdown?

46. Как Spring Boot ведёт себя при SIGTERM в Kubernetes?

47. Что меняется при AOT/native image?

48. Почему reflection/dynamic proxy важны для native?

49. Как Spring Modulith помогает modular monolith?

50. Как ты бы провёл production readiness review Spring Boot сервиса перед запуском?

---

## Дополнительные follow-up вопросы

1. Почему `@PostConstruct` не является readiness-сигналом?

2. Почему circular dependency через constructor неразрешим?

3. Когда setter circular dependency может всё равно быть production smell?

4. Что такое early singleton exposure?

5. Как circular dependency может вернуть raw target вместо proxy?

6. Почему `@Async` на self-invoked method не работает?

7. Какой thread pool использует `@Async` по умолчанию и почему это риск?

8. Как настроить bounded executor для async tasks?

9. Почему `@Scheduled` job может стартовать раньше, чем ты ожидаешь?

10. Как контролировать startup order без хаоса из `@DependsOn`?

11. Чем `ApplicationStartedEvent` отличается от `ApplicationReadyEvent`?

12. Что такое `SmartLifecycle#getPhase()`?

13. Почему side effects в constructor опасны?

14. Что должно быть в custom starter для enterprise platform team?

15. Как не сделать starter, который невозможно override-ить?

16. Почему `@ConditionalOnMissingBean` может быть опасен при нескольких beans одного типа?

17. Что делать, если есть несколько `DataSource`?

18. Как Boot выбирает primary bean?

19. Когда использовать `@Primary`, а когда qualifier?

20. Почему `OpenEntityManagerInView` спорен?

21. Как отключение OSIV меняет API/service design?

22. Как transaction boundary влияет на lazy loading?

23. Почему `readOnly=true` не равно database read-only guarantee во всех случаях?

24. Почему exception type влияет на rollback?

25. Как настроить rollback для checked exception?

26. Что будет, если transaction marked rollback-only, а outer method пытается commit?

27. Как диагностировать `UnexpectedRollbackException`?

28. Как связаны `@Retryable` и `@Transactional` order?

29. Почему retry внутри transaction часто неверен?

30. Как делать retry whole transaction?

31. Что такое idempotency для Spring REST endpoint?

32. Как связать idempotency key с transaction?

33. Где хранить idempotency result?

34. Как Spring Security влияет на tests?

35. Когда `@WithMockUser` даёт ложную уверенность?

36. Как тестировать JWT claim mapping?

37. Почему actuator `/env` опасен?

38. Как отделить management port от application port?

39. Какие метрики обязательны для API сервиса?

40. Какие метрики обязательны для Kafka consumer сервиса?

41. Как в Boot настроить Prometheus scraping?

42. Чем metrics отличаются от traces для latency debugging?

43. Как понять, что проблема в connection pool saturation?

44. Какие HikariCP метрики смотреть первыми?

45. Как Boot memory usage связан с Kubernetes limits?

46. Почему `-XX:MaxRAMPercentage` всё ещё важен?

47. Как native image влияет на startup and memory?

48. Какие Spring features требуют runtime hints?

49. Как провести dependency upgrade Spring Boot 3 → 4?

50. Какие тесты должны защитить от regression при upgrade?

---

## Шпаргалка на 30 секунд

- Spring Framework = core mechanisms; Spring Boot = opinionated assembly and production features.

- Runtime-flow: config/env → auto-config conditions → bean definitions → processors → beans → proxy → runners/events → readiness → traffic.

- Главные баги: self-invocation, premature initialization, wrong transaction boundary, broad actuator exposure, wrong probes, overuse `@SpringBootTest`.

- Senior умеет читать `ConditionEvaluationReport`, transaction logs, actuator health/metrics, thread dumps и test context behavior.

- MVC — default для blocking stack; WebFlux — только если reactive end-to-end или нужен streaming/high-concurrency IO.

- Architecture не должна зависеть от Spring annotations внутри domain core.

---

## Что почитать дальше

### Official / English

1. [Spring Framework Reference Documentation](https://docs.spring.io/spring-framework/reference/index.html) — базовая карта Core, AOP, Transactions, Web, Testing, AOT.

2. [Spring Boot Reference Documentation](https://docs.spring.io/spring-boot/reference/) — auto-configuration, Actuator, observability, deployment, native image.

3. [Spring Boot Auto-configuration](https://docs.spring.io/spring-boot/reference/using/auto-configuration.html) — как Boot принимает решения по classpath/properties/user beans.

4. [Spring Boot Actuator Observability](https://docs.spring.io/spring-boot/reference/actuator/observability.html) — Micrometer Observation, metrics/traces production model.

5. [Spring Security Reference](https://docs.spring.io/spring-security/reference/index.html) — filter chain, OAuth2, resource server, method security.

6. [Spring Boot Testcontainers](https://docs.spring.io/spring-boot/reference/testing/testcontainers.html) — integration tests with real dependencies.

7. [Spring Modulith Reference](https://docs.spring.io/spring-modulith/reference/index.html) — modular monolith boundaries for Spring Boot.

8. [Kubernetes Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/) — operational side of readiness/liveness.

### Русские / СНГ

1. [Хабр: Как работает Spring Boot Auto-Configuration](https://habr.com/ru/articles/487980/) — старый, но полезный разбор механики auto-config; сверять с Boot 3/4 нюансами.

2. [Хабр: Spring Boot Starter — практически и принципиально](https://habr.com/ru/companies/ru_mts/articles/811693/) — хороший вход в custom starters и платформенные библиотеки.

3. [Хабр: Spring Boot 4. Новые модули. Зачем?](https://habr.com/ru/companies/spring_aio/articles/968898/) — полезно для понимания modularization в Boot 4.

4. [Хабр: Observability в Spring Boot 3](https://habr.com/ru/companies/otus/articles/761334/) — практический вход в Actuator/Micrometer.

5. [YouTube/JUG.ru: Spring Boot the Ripper](https://www.youtube.com/watch?v=zEdHFXr9D9Y) — классика по внутренностям Spring Boot; смотреть критически, но полезно для mental model.

6. [YouTube/JUG.ru Spring playlist](https://www.youtube.com/playlist?list=PL2Zk-WhKJIsAgwLUyPH2rR-WI1sNNgFtv) — подборка докладов, где часто разбирают Spring под капотом.

---

## Недостающие смежные темы

- Spring Modulith — отдельная заметка нужна, потому что в 2026 modular monolith снова часто обсуждают как альтернативу преждевременным microservices.

- Spring Observability Actuator — нужен отдельный deep dive: health groups, metrics cardinality, tracing, management security, production dashboards.

- Spring AOT Native Image — отдельная заметка про runtime hints, reflection, proxies, resource loading, startup/memory trade-offs.

- Spring Configuration Properties — отдельная тема про config binding, validation, profiles, config data, secrets, environment precedence.

- Spring Async Scheduling — отдельная тема про `@Async`, `@Scheduled`, executors, context propagation, shutdown.

- Spring Data JPA Performance — отдельный deep dive: N+1, fetch plans, batch size, OSIV, projections, transaction boundaries.

- Spring Security Filter Chain — отдельная тема глубже, чем JWT/OAuth2: matcher order, multiple chains, CSRF/CORS/session.

- Spring Boot Kubernetes Production — probes, graceful shutdown, resource limits, HPA signals, config/secrets, rolling deploy.

- Spring Upgrade Strategy — Boot 2→3→4, Jakarta migration, deprecated APIs, security changes, test safety net.

- Enterprise Starter Design — для Senior/Lead важно уметь делать internal platform starter без vendor lock-in и invisible magic.
