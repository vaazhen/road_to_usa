---
type: skill
area: Spring
level: senior
status: weak
current_score: 2
target_score: 4
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - spring
related:
---
# Spring Testing Strategy

## TL;DR

Spring Testing Strategy — это не «писать побольше тестов», а осознанно распределять проверки по слоям: быстрые unit-тесты для бизнес-логики, slice-тесты для Spring-слоёв, integration-тесты с реальными зависимостями и минимум end-to-end сценариев.

Senior-уровень начинается там, где ты умеешь объяснить, почему один тест должен быть без Spring context, второй через `@WebMvcTest`, третий через `@DataJpaTest`, а четвёртый через `@SpringBootTest` + Testcontainers — и как не превратить CI в медленный flaky-мусор.

Версия в этой заметке: Spring Boot 3.5/4.x, Spring Framework 6.2/7.x, JUnit Jupiter 5/6, Mockito, Testcontainers 2.x, Java 21–25.

---

## Mental model

Представь не пирамиду тестов, а систему контроля качества на заводе.

На входе проверяют отдельные детали — это unit-тесты. Быстро, дёшево, без запуска всего завода. Если шестерня не того размера, нет смысла собирать двигатель.

Потом проверяют узлы: тормозной блок, двигатель, электрику — это slice-тесты. В Spring это `@WebMvcTest`, `@DataJpaTest`, `@JsonTest`, `@RestClientTest`. Поднимается не весь завод, а только нужный участок.

Потом собирают машину и гоняют её на стенде с настоящим топливом, настоящими колёсами и реальной электроникой — это integration-тесты с Testcontainers, PostgreSQL, Kafka, Redis, WireMock. Здесь уже ловятся ошибки wiring, SQL dialect, migrations, serialization, transaction boundaries, security filters.

В конце несколько машин выпускают на тестовую трассу — это end-to-end/smoke tests. Они дорогие, медленные и полезны только для критичных пользовательских маршрутов.

> [!warning] Где ломается модель

> - Если каждую шестерню проверять через весь завод, CI умрёт от `@SpringBootTest` везде.

> - Если тестировать двигатель на игрушечном топливе, H2 может скрыть баги PostgreSQL.

> - Если на стенде работают настоящие внешние сервисы, тесты станут flaky от чужих deploy-ов, rate limit и сети.

> - Если после каждого теста сносить весь завод через `@DirtiesContext`, context cache перестаёт помогать.

> - Если тесты проходят только по одному, но падают параллельно, у тебя не тесты, а скрытый shared state.

---

## Как это работает внутри

### Главная карта

```mermaid

flowchart TD

    A[Business logic] --> B[Unit tests without Spring]

    C[Spring MVC / JSON / JPA slice] --> D[Slice tests]

    E[Full application wiring] --> F[@SpringBootTest]

    G[Real DB / Kafka / Redis / HTTP deps] --> H[Testcontainers / WireMock]

    I[Critical user path] --> J[E2E / smoke]

    B --> K[Fast feedback]

    D --> K

    F --> L[High confidence]

    H --> L

    J --> M[Deployment confidence]

```

Тестовая стратегия в Spring строится вокруг одного вопроса: какую минимальную часть системы нужно поднять, чтобы проверить конкретный риск.

Если проверяешь чистую бизнес-логику — Spring не нужен. Если проверяешь mapping HTTP request → controller → response — не нужен полный context. Если проверяешь JPA query, migration или transaction behavior — нужен реальный database engine. Если проверяешь security filter chain, serialization, validation и routing вместе — нужен web context. Если проверяешь, что сервис реально стартует с production-like dependencies — нужен full integration test.

---

### Уровни тестов

| Уровень        | Что проверяет                          | Инструменты                                                   | Что mock-ать                       | Что НЕ mock-ать                       |
| -------------- | -------------------------------------- | ------------------------------------------------------------- | ---------------------------------- | ------------------------------------- |
| Unit           | Доменная логика, branching, edge cases | JUnit, Mockito, AssertJ                                       | Внешние порты, clock, id generator | Саму логику под тестом                |
| Slice          | Один Spring-слой                       | `@WebMvcTest`, `@DataJpaTest`, `@JsonTest`, `@RestClientTest` | Соседние слои                      | Сам проверяемый слой                  |
| Integration    | Wiring нескольких слоёв                | `@SpringBootTest`, Testcontainers                             | Внешние paid/remote APIs           | DB dialect, migrations, serialization |
| Contract       | Совместимость API/events               | Spring Cloud Contract, Pact, schema tests                     | Реальный network                   | Контракт между сервисами              |
| E2E / Smoke    | Критичный путь целиком                 | REST client, UI/API tests, deployed env                       | Почти ничего                       | Happy path deployment confidence      |
| Non-functional | latency, resilience, migrations        | k6/Gatling, chaos, migration tests                            | Нагрузку/окружение частично        | SLO-critical path                     |

> [!tip] Senior rule

> Начинай с самого дешёвого теста, который ловит нужный риск. Не начинай с `@SpringBootTest`, если риск можно поймать обычным unit-тестом.

---

### Что делает Spring TestContext Framework

Spring TestContext Framework — это инфраструктура, которая связывает JUnit-тесты со Spring container.

Она отвечает за:

- создание и кэширование `ApplicationContext`;

- внедрение зависимостей в test class;

- применение active profiles и properties;

- запуск `TestExecutionListener`;

- transaction management в тестах;

- поддержку `@Sql`, `@DynamicPropertySource`, `@MockitoBean`, `@DirtiesContext`;

- интеграцию с JUnit Jupiter через `SpringExtension`.

```mermaid

sequenceDiagram

    participant J as JUnit Engine

    participant SE as SpringExtension

    participant TC as TestContextManager

    participant Cache as Context Cache

    participant AC as ApplicationContext

    participant Test as Test Class



    J->>SE: beforeAll / beforeEach

    SE->>TC: prepare test instance

    TC->>Cache: find context by merged config key

    alt cache hit

        Cache-->>TC: existing ApplicationContext

    else cache miss

        TC->>AC: create ApplicationContext

        AC-->>Cache: store context

    end

    TC->>Test: inject beans and test resources

    J->>Test: execute test method

    SE->>TC: afterEach / afterAll

```

Context cache — один из главных performance-механизмов Spring tests. Если два тестовых класса имеют одинаковую merged context configuration, Spring переиспользует один и тот же `ApplicationContext`. Если ты меняешь profiles, properties, mock beans, customizers или ставишь `@DirtiesContext`, cache key меняется или context выбрасывается.

> [!danger] Главный убийца скорости

> Разные `@MockitoBean`/properties/profiles в каждом классе создают разные context cache keys. В итоге вместо 5–10 context-ов CI поднимает 200–500 context-ов.

---

### Как выбирать аннотацию

| Сценарий                                                   | Выбор                                              | Почему                                     |
| ---------------------------------------------------------- | -------------------------------------------------- | ------------------------------------------ |
| Проверить service method без Spring                        | Plain JUnit + Mockito                              | Максимально быстро и точно                 |
| Проверить controller mapping/validation/security MVC layer | `@WebMvcTest`                                      | Поднимает MVC slice, не всю систему        |
| Проверить repository/query/mapping/entity                  | `@DataJpaTest` + Testcontainers DB                 | Ловит SQL dialect и JPA mapping            |
| Проверить JSON serialization/deserialization               | `@JsonTest`                                        | Быстрый Jackson slice                      |
| Проверить HTTP client к внешнему API                       | `@RestClientTest` + MockRestServiceServer/WireMock | Проверяет client config и contract         |
| Проверить reactive web layer                               | `@WebFluxTest` / `WebTestClient`                   | Проверяет WebFlux slice                    |
| Проверить весь сервис внутри JVM                           | `@SpringBootTest(webEnvironment = MOCK)`           | Полный context без реального порта         |
| Проверить HTTP stack целиком                               | `@SpringBootTest(webEnvironment = RANDOM_PORT)`    | Реальный server port и HTTP client         |
| Проверить startup/wiring/config                            | `@SpringBootTest`                                  | Ловит missing bean, condition, config bugs |
| Проверить auto-configuration                               | `ApplicationContextRunner`                         | Быстро и точно тестирует conditions        |

---

### Unit tests без Spring

Unit-тест — это не тест с Mockito. Это тест, который проверяет маленькую единицу поведения без контейнера, сети, базы и файловой системы.

Хороший unit-тест в backend чаще всего проверяет domain/service logic, где зависимости представлены интерфейсами.

```java

package demo.testing.unit;



import java.math.BigDecimal;

import java.time.Clock;

import java.time.Instant;

import java.time.ZoneOffset;



final class DiscountService {

    private final Clock clock;



    DiscountService(Clock clock) {

        this.clock = clock;

    }



    BigDecimal priceAfterDiscount(BigDecimal price, boolean vip) {

        int hour = Instant.now(clock).atZone(ZoneOffset.UTC).getHour();

        BigDecimal discount = vip || hour < 6 ? new BigDecimal("0.20") : new BigDecimal("0.05");

        return price.subtract(price.multiply(discount));

    }

}

```

```java

package demo.testing.unit;



import static org.assertj.core.api.Assertions.assertThat;



import java.math.BigDecimal;

import java.time.Clock;

import java.time.Instant;

import java.time.ZoneOffset;

import org.junit.jupiter.api.Test;



class DiscountServiceTest {



    @Test

    void appliesVipDiscount() {

        Clock clock = Clock.fixed(Instant.parse("2026-01-01T12:00:00Z"), ZoneOffset.UTC);

        DiscountService service = new DiscountService(clock);



        BigDecimal result = service.priceAfterDiscount(new BigDecimal("100.00"), true);



        assertThat(result).isEqualByComparingTo("80.00");

    }

}

```

> [!success] Хороший признак

> Если тест можно написать без Spring — пиши без Spring. Это быстрее, проще дебажится и меньше зависит от infrastructure magic.

---

### Controller tests: `@WebMvcTest`

`@WebMvcTest` поднимает MVC slice: controller, MVC infrastructure, validation, Jackson, filters, `ControllerAdvice`. Сервисный слой обычно заменяется mock-ом.

```java

package demo.testing.web;



import jakarta.validation.Valid;

import jakarta.validation.constraints.NotBlank;

import org.springframework.http.ResponseEntity;

import org.springframework.web.bind.annotation.PostMapping;

import org.springframework.web.bind.annotation.RequestBody;

import org.springframework.web.bind.annotation.RestController;



@RestController

class OrderController {

    private final OrderService orderService;



    OrderController(OrderService orderService) {

        this.orderService = orderService;

    }



    @PostMapping("/orders")

    ResponseEntity<OrderResponse> create(@Valid @RequestBody CreateOrderRequest request) {

        long id = orderService.create(request.sku());

        return ResponseEntity.ok(new OrderResponse(id));

    }

}



record CreateOrderRequest(@NotBlank String sku) {

}



record OrderResponse(long id) {

}



interface OrderService {

    long create(String sku);

}

```

```java

package demo.testing.web;



import static org.mockito.Mockito.when;

import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;

import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;

import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;



import org.junit.jupiter.api.Test;

import org.springframework.beans.factory.annotation.Autowired;

import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;

import org.springframework.test.context.bean.override.mockito.MockitoBean;

import org.springframework.test.web.servlet.MockMvc;



@WebMvcTest(OrderController.class)

class OrderControllerTest {

    @Autowired

    MockMvc mvc;



    @MockitoBean

    OrderService orderService;



    @Test

    void createsOrder() throws Exception {

        when(orderService.create("SKU-1")).thenReturn(42L);



        mvc.perform(post("/orders")

                .contentType("application/json")

                .content("{\"sku\":\"SKU-1\"}"))

            .andExpect(status().isOk())

            .andExpect(jsonPath("$.id").value(42));

    }



    @Test

    void rejectsBlankSku() throws Exception {

        mvc.perform(post("/orders")

                .contentType("application/json")

                .content("{\"sku\":\"\"}"))

            .andExpect(status().isBadRequest());

    }

}

```

> [!info] Boot 3.4+

> `@MockBean` и `@SpyBean` в Spring Boot deprecated. В новых заметках лучше использовать `@MockitoBean` и `@MockitoSpyBean` из Spring Framework test support.

---

### Repository tests: `@DataJpaTest` + real database

`@DataJpaTest` поднимает JPA slice: repositories, entity manager, JPA infrastructure. По умолчанию Spring Boot может заменить database на embedded, если она есть. На Senior-уровне для PostgreSQL/MySQL/Oracle поведения лучше использовать Testcontainers, иначе тесты проверяют не тот dialect.

```java

package demo.testing.jpa;



import jakarta.persistence.Entity;

import jakarta.persistence.GeneratedValue;

import jakarta.persistence.Id;

import java.util.Optional;

import org.springframework.data.jpa.repository.JpaRepository;



@Entity

class Customer {

    @Id

    @GeneratedValue

    private Long id;



    private String email;



    protected Customer() {

    }



    Customer(String email) {

        this.email = email;

    }



    String email() {

        return email;

    }

}



interface CustomerRepository extends JpaRepository<Customer, Long> {

    Optional<Customer> findByEmail(String email);

}

```

```java

package demo.testing.jpa;



import static org.assertj.core.api.Assertions.assertThat;



import org.junit.jupiter.api.Test;

import org.springframework.beans.factory.annotation.Autowired;

import org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase;

import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;

import org.springframework.boot.testcontainers.service.connection.ServiceConnection;

import org.testcontainers.containers.PostgreSQLContainer;

import org.testcontainers.junit.jupiter.Container;

import org.testcontainers.junit.jupiter.Testcontainers;



@Testcontainers

@DataJpaTest

@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)

class CustomerRepositoryTest {

    @Container

    @ServiceConnection

    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16-alpine");



    @Autowired

    CustomerRepository repository;



    @Test

    void findsByEmail() {

        repository.save(new Customer("max@example.com"));



        assertThat(repository.findByEmail("max@example.com"))

            .isPresent()

            .get()

            .extracting(Customer::email)

            .isEqualTo("max@example.com");

    }

}

```

> [!warning] H2 не PostgreSQL

> H2 полезен для очень быстрых smoke-тестов repository layer, но он не проверяет реальные индексы, JSONB, lock behavior, isolation, extensions, timezone и часть SQL dialect. Для Senior backend default — Testcontainers с реальной СУБД.

---

### Full integration tests: `@SpringBootTest`

`@SpringBootTest` поднимает полный Spring Boot context через `SpringApplication`. Это нужно, когда тест проверяет wiring, configuration, security filters, transactions, serialization, DB, messaging и реальные boundaries между слоями.

```java

package demo.testing.integration;



import static org.assertj.core.api.Assertions.assertThat;



import org.junit.jupiter.api.Test;

import org.springframework.beans.factory.annotation.Autowired;

import org.springframework.boot.test.context.SpringBootTest;

import org.springframework.boot.test.web.client.TestRestTemplate;

import org.springframework.boot.test.web.server.LocalServerPort;



@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)

class OrderApiIntegrationTest {

    @LocalServerPort

    int port;



    @Autowired

    TestRestTemplate rest;



    @Test

    void healthEndpointWorks() {

        String body = rest.getForObject("http://localhost:" + port + "/actuator/health", String.class);



        assertThat(body).contains("UP");

    }

}

```

В Spring Framework 7 / Spring Boot 4 для REST endpoint testing появляется `RestTestClient`. Он закрывает часть выбора между `MockMvc`, `WebTestClient` и `TestRestTemplate`: может работать с live server и с mock MVC setup через единый fluent API.

> [!tip] Практический критерий

> `@SpringBootTest` должен отвечать на вопрос «собирается ли приложение и работает ли критичный сценарий целиком?». Если тест проверяет только `if/else`, он не должен поднимать весь context.

---

### External HTTP dependencies: WireMock / mock web server

Если сервис вызывает чужой HTTP API, плохой тест ходит в настоящий sandbox партнёра. Хороший integration test поднимает controlled fake: WireMock, MockWebServer или Testcontainers WireMock.

Что проверять:

- URL/path/query/header;

- auth headers;

- request body;

- timeout/retry behavior;

- mapping error codes;

- schema compatibility;

- idempotency/retry safety.

```java

package demo.testing.client;



import org.springframework.stereotype.Component;

import org.springframework.web.client.RestClient;



@Component

class BillingClient {

    private final RestClient restClient;



    BillingClient(RestClient.Builder builder) {

        this.restClient = builder.baseUrl("http://billing.example").build();

    }



    BillingStatus getStatus(long invoiceId) {

        return restClient.get()

            .uri("/invoices/{id}/status", invoiceId)

            .retrieve()

            .body(BillingStatus.class);

    }

}



record BillingStatus(String value) {

}

```

> [!danger] Не делай так

> Интеграционный тест, который ходит в настоящий внешний сервис, тестирует не только твой код. Он тестирует чужой uptime, сеть, DNS, rate limit, данные sandbox и чужой deploy cycle.

---

### Test transactions

В Spring tests транзакции часто ведут себя не так, как в production.

Если test method помечен `@Transactional`, Spring TestContext обычно открывает транзакцию перед тестом и откатывает её после теста. Это удобно для cleanup, но может скрыть баги, которые происходят только при commit: constraint violations, transaction synchronization, outbox insert, event publication after commit.

| Проверка                                      | `@Transactional` test подходит? | Почему                                 |
| --------------------------------------------- | ------------------------------: | -------------------------------------- |
| Repository save/find внутри одной transaction |                              Да | Быстро и чисто                         |
| Constraint violation на commit                |                       Осторожно | Может не проявиться до flush/commit    |
| `@TransactionalEventListener(AFTER_COMMIT)`   |      Нет или нужен явный commit | Rollback не вызовет after-commit flow  |
| Outbox pattern                                |  Лучше без rollback transaction | Нужно проверить committed rows         |
| Deadlock/lock timeout                         |                             Нет | Нужны реальные concurrent transactions |

> [!warning] Senior trap

> Тест с `@Transactional` может проходить, потому что всё читается из persistence context, а не из реально committed database state.

---

### Context cache и скорость CI

Spring context дорогой. JVM, classpath scanning, auto-configuration, datasource, migrations, embedded server, security, metrics — всё это стоит времени. Поэтому Spring переиспользует contexts между тестами, если конфигурация совпадает.

Что ломает cache:

| Причина                                      | Как проявляется          | Что делать                                     |
| -------------------------------------------- | ------------------------ | ---------------------------------------------- |
| Разные `@ActiveProfiles`                     | Много похожих context-ов | Свести profiles к минимуму                     |
| Разные test properties                       | Cache key меняется       | Общий base class / common annotation           |
| Разные `@MockitoBean` имена                  | Новый context            | Одинаковые field names и shared setup          |
| `@DirtiesContext`                            | Context выбрасывается    | Использовать только при реальной порче context |
| Random ports/properties в class-level config | Cache miss               | Генерировать через shared infra аккуратно      |
| Разные nested configs                        | Новый context            | Упростить test configuration                   |

> [!success] Цель

> Не «все тесты за 0 секунд», а стабильный feedback loop: unit за секунды, module/slice за минуты, full integration — достаточно быстро для PR, heavy E2E/performance — отдельно.

---

### Parallel execution

JUnit умеет parallel execution, но Spring tests в параллели требуют дисциплины.

Можно параллелить:

- pure unit tests;

- read-only slice tests;

- integration tests с изолированными containers/schema/topics;

- тесты без shared static mutable state.

Опасно параллелить:

- тесты с общей БД без изоляции данных;

- тесты, которые меняют system properties;

- тесты с fixed ports;

- тесты с общими Kafka topics/consumer groups;

- тесты с `@DirtiesContext`;

- тесты, зависящие от порядка выполнения.

---

### Что должно быть в CI

| Stage            | Что запускать                           | Цель                            |
| ---------------- | --------------------------------------- | ------------------------------- |
| Local fast       | Unit + narrow slice                     | Мгновенный feedback             |
| PR required      | Unit + slice + ключевые integration     | Не сломать main branch          |
| Merge/nightly    | Full integration + contract + migration | Поймать тяжёлые edge cases      |
| Pre-release      | E2E/smoke/performance/security          | Проверить deployment confidence |
| Production smoke | Health + critical API checks            | Быстро откатить плохой релиз    |

> [!tip] Senior signal на собесе

> Хороший ответ не «у нас coverage 85%». Хороший ответ: какие риски покрыты, где fake заменён real dependency, какие тесты flaky, сколько context-ов поднимается, сколько длится PR pipeline и что блокирует релиз.

---

## Senior answer (30-60 секунд на собесе)

Spring Testing Strategy — это набор решений о том, какой уровень теста использовать для конкретного риска: plain unit без Spring, slice-тест для слоя, `@SpringBootTest` для полного wiring, Testcontainers для real infrastructure и минимальный E2E для критичных путей.

В production это нужно, чтобы ловить реальные ошибки конфигурации, SQL dialect, транзакций, security filter chain, serialization и integration boundaries, но не убивать CI медленными flaky-тестами.

Внутри Spring tests работают через TestContext Framework: он создаёт и кэширует `ApplicationContext`, внедряет зависимости в test class, применяет profiles/properties/listeners, управляет test transactions и интегрируется с JUnit. Boot добавляет test slices, auto-configuration и удобную интеграцию с Testcontainers.

Ломается стратегия, когда везде ставят `@SpringBootTest`, используют H2 вместо production DB, злоупотребляют mocks в integration tests, сносят context через `@DirtiesContext`, ходят в реальные внешние сервисы или не изолируют данные при parallel execution. Trade-off: чем реалистичнее тест, тем он дороже и медленнее. Не нужно использовать Spring context там, где достаточно обычного unit-теста.

---

## Production case

Симптом: PR pipeline в backend-сервисе вырос до 38 минут. Разработчики начали пушить без локального прогона тестов. В CI периодически падали случайные тесты: то `Connection refused`, то дубликаты в таблицах, то controller test внезапно получал 401 вместо 200.

Гипотезы:

- медленный GitLab runner;

- PostgreSQL container слишком долго стартует;

- Flyway migrations тормозят;

- тесты конфликтуют по данным;

- Spring context не кэшируется;

- security auto-config случайно попадает в slice tests.

Как проверяли:

- включили логирование Spring context cache statistics;

- посчитали количество уникальных `ApplicationContext` за прогон;

- нашли все `@SpringBootTest`, `@DirtiesContext`, `@MockBean`/`@MockitoBean`, разные `@ActiveProfiles`;

- прогнали тесты в случайном порядке;

- отдельно запустили тесты параллельно;

- посмотрели slowest tests в CI;

- проверили, какие тесты реально требуют full context.

Root cause оказался составной:

1. Почти все тесты были `@SpringBootTest`, даже проверки controller validation и простых service methods.

2. В каждом классе были разные mocks и properties, из-за чего Spring поднимал десятки разных context-ов.

3. `@DirtiesContext` стоял «на всякий случай» в базовом классе integration tests.

4. Repository tests использовали H2, а несколько full tests — PostgreSQL Testcontainers. Поведение SQL отличалось.

5. Часть тестов делила одну таблицу и одинаковые test ids, поэтому parallel run давал конфликты.

Фикс:

- service logic вынесли в plain JUnit tests без Spring;

- controller tests перевели на `@WebMvcTest`;

- repository tests перевели на `@DataJpaTest` + PostgreSQL Testcontainers;

- full `@SpringBootTest` оставили только для критичных сценариев startup/security/transactions/API;

- убрали `@DirtiesContext` из base class;

- сделали общий abstract base для integration tests с одинаковыми properties и containers;

- test data начали генерировать уникально на test method;

- внешние HTTP вызовы заменили на WireMock;

- договорились: новый `@SpringBootTest` требует объяснения в PR.

Результат: PR pipeline стал около 11 минут, flaky failures почти исчезли, а найденных production-like bugs стало больше, потому что JPA-тесты начали работать на реальном PostgreSQL, а не на H2.

Prevention:

- добавили architectural rule: controller tests не должны использовать `@SpringBootTest` без причины;

- добавили dashboard по времени тестов и числу context cache misses;

- ввели quarantine для flaky tests: flaky-тест не «перезапускается бесконечно», а чинится;

- в шаблон PR добавили вопрос: «какой риск покрывает новый тест и почему выбран этот уровень?».

---

## Что упускают на Middle, но обязаны знать на Senior

1. **Testing strategy — это risk management, а не coverage number.**

   Coverage 90% может ничего не стоить, если тесты mock-ают database, security, serialization и external contracts. Senior говорит о рисках: SQL dialect, transaction boundaries, concurrency, startup config, retries, idempotency.

2. **`@SpringBootTest` — дорогой инструмент, не default.**

   Middle часто ставит его «чтобы всё работало». Senior выбирает минимальный context: plain unit → slice → full context только когда без него нельзя.

3. **Context cache — главный performance lever Spring tests.**

   Разные mocks/properties/profiles создают разные cache keys. На большом проекте это разница между 5 минутами и 40 минутами CI.

4. **H2 может дать ложную уверенность.**

   Для PostgreSQL/MySQL/Oracle critical queries, migrations, locks, JSON, indexes, timezone и isolation надо проверять на реальном engine через Testcontainers.

5. **Test transaction rollback может скрывать production behavior.**

   `@Transactional` в тесте удобен, но after-commit listeners, outbox, constraints on commit и real visibility между transactions требуют отдельной проверки.

6. **Mock на уровне Spring context — не то же самое, что Mockito mock в unit-тесте.**

   `@MockitoBean` меняет `ApplicationContext`, влияет на context cache и wiring. `@Mock` в plain unit не трогает Spring вообще.

7. **Flaky tests — production smell.**

   Flaky тест почти всегда показывает реальную проблему: shared state, time dependency, order dependency, race condition, network dependency, fixed ports, non-isolated data.

8. **Порядок и изоляция важнее количества тестов.**

   20 хороших integration tests с реальной БД могут дать больше confidence, чем 500 tests, которые проверяют mocks.

---

## Типичные ошибки и антипаттерны

### 1. `@SpringBootTest` для обычной бизнес-логики

Плохо:

```java

package demo.testing.bad;



import static org.assertj.core.api.Assertions.assertThat;



import java.math.BigDecimal;

import org.junit.jupiter.api.Test;

import org.springframework.beans.factory.annotation.Autowired;

import org.springframework.boot.test.context.SpringBootTest;



@SpringBootTest

class TaxCalculatorTest {

    @Autowired

    TaxCalculator calculator;



    @Test

    void calculatesVat() {

        assertThat(calculator.withVat(new BigDecimal("100.00")))

            .isEqualByComparingTo("120.00");

    }

}



class TaxCalculator {

    BigDecimal withVat(BigDecimal net) {

        return net.multiply(new BigDecimal("1.20"));

    }

}

```

Почему плохо: тест чистой функции поднимает весь Spring context. Он медленнее, хрупче и не даёт больше уверенности.

Лучше:

```java

package demo.testing.good;



import static org.assertj.core.api.Assertions.assertThat;



import java.math.BigDecimal;

import org.junit.jupiter.api.Test;



class TaxCalculatorTest {

    private final TaxCalculator calculator = new TaxCalculator();



    @Test

    void calculatesVat() {

        assertThat(calculator.withVat(new BigDecimal("100.00")))

            .isEqualByComparingTo("120.00");

    }

}



class TaxCalculator {

    BigDecimal withVat(BigDecimal net) {

        return net.multiply(new BigDecimal("1.20"));

    }

}

```

---

### 2. Mock-ать то, что нужно проверить реально

Плохо:

```java

package demo.testing.bad;



import static org.mockito.Mockito.when;



import org.junit.jupiter.api.Test;

import org.springframework.boot.test.context.SpringBootTest;

import org.springframework.test.context.bean.override.mockito.MockitoBean;



@SpringBootTest

class OrderIntegrationTest {

    @MockitoBean

    OrderRepository repository;



    @Test

    void createsOrder() {

        when(repository.existsById(1L)).thenReturn(true);

        // test passes, but database mapping/query/migration is not tested

    }

}



interface OrderRepository {

    boolean existsById(long id);

}

```

Почему плохо: integration test притворяется integration test, но critical dependency заменена mock-ом. Такой тест не поймает SQL bug, transaction bug, migration bug.

Нормально: repository проверять через real DB, внешний paid API — через fake server, чистую бизнес-логику — через unit.

---

### 3. H2 вместо production DB для важных запросов

Плохо: проверять PostgreSQL-specific поведение на H2.

```java

package demo.testing.bad;



import org.junit.jupiter.api.Test;

import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;



@DataJpaTest

class ReportRepositoryTest {

    @Test

    void testsQueryOnEmbeddedDatabase() {

        // Test may pass on H2 and fail on PostgreSQL because dialect is different.

    }

}

```

Почему плохо: SQL dialect, JSON functions, locking, indexes, timezone и isolation отличаются.

Лучше: `@DataJpaTest` + Testcontainers + `@AutoConfigureTestDatabase(replace = NONE)`.

---

### 4. `@DirtiesContext` на всякий случай

Плохо:

```java

package demo.testing.bad;



import org.junit.jupiter.api.Test;

import org.springframework.boot.test.context.SpringBootTest;

import org.springframework.test.annotation.DirtiesContext;



@SpringBootTest

@DirtiesContext(classMode = DirtiesContext.ClassMode.AFTER_EACH_TEST_METHOD)

class SlowIntegrationTest {

    @Test

    void first() {

    }



    @Test

    void second() {

    }

}

```

Почему плохо: каждый test method выбрасывает context. На большом проекте это убивает CI.

Используй `@DirtiesContext` только если тест реально меняет состояние context: регистрирует/удаляет bean, меняет singleton state, ломает environment, меняет embedded server state так, что context нельзя переиспользовать.

---

### 5. Случайные `@MockitoBean` ломают context cache

Плохо:

```java

package demo.testing.bad;



import org.springframework.boot.test.context.SpringBootTest;

import org.springframework.test.context.bean.override.mockito.MockitoBean;



@SpringBootTest

class FirstTest {

    @MockitoBean

    PaymentClient paymentClient;

}



@SpringBootTest

class SecondTest {

    @MockitoBean

    PaymentClient client;

}



interface PaymentClient {

}

```

Почему плохо: qualifiers и field names могут участвовать в определении context configuration. Разные mock declarations способны создать лишние contexts.

Лучше: общий base class или custom composed annotation с единым набором mock overrides, если это действительно нужно.

---

### 6. Проверка async через `Thread.sleep`

Плохо:

```java

package demo.testing.bad;



import static org.assertj.core.api.Assertions.assertThat;



import java.util.concurrent.atomic.AtomicBoolean;

import org.junit.jupiter.api.Test;



class AsyncTest {

    @Test

    void eventuallyCompletes() throws Exception {

        AtomicBoolean done = new AtomicBoolean(false);

        new Thread(() -> done.set(true)).start();



        Thread.sleep(1000);



        assertThat(done).isTrue();

    }

}

```

Почему плохо: на локальной машине проходит, на CI иногда падает или зря ждёт. Sleep — не синхронизация.

Лучше:

```java

package demo.testing.good;



import static org.assertj.core.api.Assertions.assertThat;



import java.time.Duration;

import java.util.concurrent.CountDownLatch;

import java.util.concurrent.TimeUnit;

import org.junit.jupiter.api.Test;



class AsyncTest {

    @Test

    void eventuallyCompletes() throws Exception {

        CountDownLatch latch = new CountDownLatch(1);

        new Thread(latch::countDown).start();



        boolean completed = latch.await(Duration.ofSeconds(2).toMillis(), TimeUnit.MILLISECONDS);



        assertThat(completed).isTrue();

    }

}

```

---

### 7. Тест зависит от времени, random и порядка

Плохо:

```java

package demo.testing.bad;



import java.time.Instant;



class TokenService {

    boolean isExpired(Instant expiresAt) {

        return Instant.now().isAfter(expiresAt);

    }

}

```

Почему плохо: тест может падать на границе времени, в другом timezone, на медленном CI.

Лучше: внедрять `Clock`.

```java

package demo.testing.good;



import java.time.Clock;

import java.time.Instant;



class TokenService {

    private final Clock clock;



    TokenService(Clock clock) {

        this.clock = clock;

    }



    boolean isExpired(Instant expiresAt) {

        return Instant.now(clock).isAfter(expiresAt);

    }

}

```

---

## Практика руками

1. **Раздели один большой `@SpringBootTest` на 3 уровня.**

   Возьми controller → service → repository flow. Напиши plain unit test для service, `@WebMvcTest` для controller validation и `@DataJpaTest` для repository. Проверяемый результат: три теста ловят разные ошибки и не поднимают лишний context.

2. **Поймай H2 mismatch.**

   Сделай repository query с PostgreSQL-specific behavior: JSONB, `ILIKE`, timezone, partial index или lock. Проверь на H2 и PostgreSQL Testcontainers. Проверяемый результат: понятно, почему embedded DB не равен production DB.

3. **Измерь context cache.**

   Создай 5 `@SpringBootTest` классов с одинаковой config и 5 с разными properties/mocks. Включи context cache debug logs. Проверяемый результат: увидишь cache hits/misses и поймёшь цену разных конфигураций.

4. **Сделай integration test с WireMock.**

   Напиши `BillingClient`, который вызывает внешний HTTP API. Подними fake server, проверь request headers/body и response mapping. Проверяемый результат: тест не зависит от настоящего внешнего сервиса.

5. **Проверь after-commit behavior.**

   Сделай `@TransactionalEventListener(phase = AFTER_COMMIT)` или outbox insert. Напиши тест с rollback transaction и тест с реальным commit. Проверяемый результат: увидишь, почему `@Transactional` tests могут скрыть production flow.

6. **Ускорь CI-подмножество.**

   Возьми набор Spring tests и убери лишние `@SpringBootTest`, `@DirtiesContext`, разные profiles. Проверяемый результат: меньше unique contexts и быстрее прогон.

7. **Сломай parallel execution осознанно.**

   Сделай два теста, которые пишут один и тот же id в одну таблицу. Запусти параллельно. Потом исправь через unique test data/schema/cleanup. Проверяемый результат: flaky становится воспроизводимым.

---

## Interview questions

1. Чем unit, slice, integration, contract и e2e tests отличаются по стоимости и confidence?

2. Когда использовать `@WebMvcTest`, а когда `@SpringBootTest(webEnvironment = RANDOM_PORT)`?

3. Почему `@SpringBootTest` в каждом тесте — плохая стратегия?

4. Что такое Spring TestContext context cache и что ломает его эффективность?

5. Почему H2 может быть опасен в repository tests для PostgreSQL production?

6. Чем `@Mock`, `@InjectMocks`, `@MockitoBean` и `@MockitoSpyBean` отличаются по влиянию на Spring context?

7. Почему тест с `@Transactional` может не поймать баг, который происходит в production на commit?

8. Как тестировать внешний HTTP API: real sandbox, WireMock, MockWebServer, contract tests — где trade-off?

9. Как бы ты построил test strategy для сервиса с REST API, PostgreSQL, Kafka, Redis и OAuth2 security?

10. Что делать с flaky test: retry, quarantine, delete, fix? Как принимать решение?

### 50 follow-up вопросов

1. Почему coverage percentage сам по себе плохая метрика качества тестов?

2. Какие тесты должны запускаться на каждый PR, а какие можно оставить на nightly?

3. Как понять, что тест слишком широкий для проверяемого риска?

4. Когда mock повышает качество теста, а когда убивает смысл теста?

5. Как отличить unit test от sociable unit test?

6. Почему `@WebMvcTest` может внезапно вернуть 401?

7. Как подключить security filters в controller tests и когда их отключать нельзя?

8. Что проверять в controller test кроме status code?

9. Где тестировать Bean Validation: unit, MVC slice или full integration?

10. Почему JSON serialization лучше иногда проверять отдельным `@JsonTest`?

11. Чем `MockMvc` отличается от real HTTP test на random port?

12. Когда `WebTestClient` уместен в servlet-приложении?

13. Что меняет `RestTestClient` в Spring Framework 7 / Boot 4?

14. Почему `TestRestTemplate` часто менее удобен для новых REST tests?

15. Когда `@DataJpaTest` недостаточен?

16. Почему `@DataJpaTest` обычно transactional и rollback by default?

17. Как проверить constraint violation, который возникает только на flush/commit?

18. Почему read-your-writes внутри одной transaction может скрыть баг?

19. Как тестировать optimistic locking?

20. Как тестировать pessimistic lock timeout?

21. Как тестировать deadlock retry logic?

22. Почему migration tests должны запускаться на реальной СУБД?

23. Где проверять Flyway/Liquibase rollback или forward-only migration strategy?

24. Почему Testcontainers иногда тормозит и как ускорить контейнеры?

25. Что такое singleton container pattern и где с ним легко ошибиться?

26. Почему нельзя смешивать singleton containers и JUnit extension без понимания lifecycle?

27. Когда стоит использовать `@ServiceConnection`?

28. Когда нужен `@DynamicPropertySource`?

29. Как тестировать несколько datasources через Testcontainers?

30. Как изолировать данные между integration tests?

31. Что лучше: cleanup after test или unique data per test?

32. Почему shared static mutable state ломает parallel tests?

33. Как включать parallel execution безопасно?

34. Какие тесты нельзя параллелить?

35. Почему fixed ports — источник flaky tests?

36. Как тестировать Kafka consumer без настоящего Kafka cluster?

37. Когда EmbeddedKafka хуже Kafka Testcontainer?

38. Как проверять idempotency consumer-а?

39. Как тестировать retry/backoff без долгих sleep?

40. Как тестировать circuit breaker state transitions?

41. Как тестировать scheduled jobs?

42. Как тестировать `@Async` методы?

43. Как тестировать cache behavior без привязки к implementation details?

44. Когда в тесте нужен spy, а когда это smell?

45. Почему `@MockitoSpyBean` может быть опасен с proxied beans?

46. Как тестировать `@Transactional` + `@Retryable`, если важен порядок advisors?

47. Как проверить, что actuator health/readiness работает корректно?

48. Как тестировать auto-configuration без поднятия всего приложения?

49. Что должно быть в smoke tests после deployment?

50. Как бы ты объяснил бизнесу, почему надо потратить время на стабилизацию flaky tests?

---

## Шпаргалка на 30 секунд

- Минимальный достаточный уровень: unit → slice → integration → contract/e2e.

- `@SpringBootTest` не default; это дорогая проверка full context/wiring.

- Context cache решает скорость Spring tests; разные mocks/profiles/properties убивают cache.

- Для DB-critical логики используй Testcontainers с production-like engine, а не H2.

- `@MockitoBean` меняет Spring context; `@Mock` в unit-тесте — нет.

- `@Transactional` test rollback может скрыть commit/after-commit/outbox behavior.

- Flaky test — это баг тестовой системы или продукта, не «просто перезапустить».

---

## Что почитать дальше

### Official / primary sources

1. [Spring Boot Reference — Testing Spring Boot Applications](https://docs.spring.io/spring-boot/reference/testing/spring-boot-applications.html) — базовая карта `@SpringBootTest`, test slices и Boot testing support.

2. [Spring Framework Reference — Testing](https://docs.spring.io/spring-framework/reference/testing.html) — первоисточник по Spring TestContext Framework, integration testing, mock objects и web testing.

3. [Spring Framework Reference — `@MockitoBean` and `@MockitoSpyBean`](https://docs.spring.io/spring-framework/reference/testing/annotations/integration-spring/annotation-mockitobean.html) — важно для Boot 3.4+/4 migration вместо `@MockBean`/`@SpyBean`.

4. [Spring Boot Reference — Testcontainers](https://docs.spring.io/spring-boot/reference/testing/testcontainers.html) — `@ServiceConnection`, container lifecycle и Boot integration.

5. [JUnit User Guide — Parallel Execution](https://docs.junit.org/current/user-guide/#writing-tests-parallel-execution) — как включать parallel execution и какие риски появляются.

6. [Testcontainers for Java Documentation](https://java.testcontainers.org/) — база по containers для PostgreSQL, Kafka, Redis, lifecycle и JUnit integration.

7. [WireMock Spring Boot Integration](https://wiremock.org/docs/spring-boot/) — declarative WireMock для Spring Boot tests.

8. [Spring Framework Reference — RestTestClient](https://docs.spring.io/spring-framework/reference/testing/resttestclient.html) — новый unified REST testing client для Spring Framework 7 / Boot 4.

### Русские материалы

1. [Хабр — Пара советов по покрытию тестами проекта на SpringBoot](https://habr.com/ru/articles/906318/) — краткая практическая карта: unit, slice, integration; полезно для повторения.

2. [Хабр — Эффективный подход к тестированию веб-контроллеров в Spring Boot приложениях](https://habr.com/ru/companies/spring_aio/articles/892194/) — хороший разбор `@WebMvcTest` и controller layer.

3. [Хабр — DataJpaTest и @WebMvcTest для быстрых тестов Spring](https://habr.com/ru/companies/otus/articles/978616/) — полезно для темы скорости и test slices.

4. [Хабр — Testcontainers: путь к надежным интеграционным тестам](https://habr.com/ru/articles/945240/) — вводный материал по Testcontainers и integration testing.

5. [Хабр — Тестируем работу с БД из SpringBoot: TestContainers](https://habr.com/ru/articles/733408/) — пример связки Spring Boot + Testcontainers + DB tooling.

### Видео

1. [Dan Vega — Testing your REST APIs in Spring Boot 4 with the new Rest Test Client](https://www.youtube.com/watch?v=dPM8n0uNhes) — практическое видео по `RestTestClient` в Spring Framework 7 / Boot 4.

2. [Testcontainers и Spring Boot 3.1](https://www.youtube.com/watch?v=QJHrc1K3CcQ) — русскоязычный обзор интеграции Testcontainers в Spring Boot.

3. [Integration Tests with WireMock and Spring Boot](https://www.youtube.com/watch?v=QnfwblMrBd4) — практика тестирования внешних HTTP integrations через WireMock.

4. [Spring Boot Testcontainers - Integration Testing made easy](https://www.youtube.com/watch?v=erp-7MCK5BU) — английский практический разбор Spring Boot + Testcontainers.

5. [Spring Boot and WireMock - Great for integration testing](https://www.youtube.com/watch?v=lntBNSgYAcM) — хороший practical angle по WireMock в Spring Boot.

6. [Интеграционные тесты с Testcontainers, JUnit 5 и Mockito](https://www.youtube.com/watch?v=qtBZH9y5lTs) — русскоязычная практика по Testcontainers/JUnit/Mockito.

### Практические блоги на английском

1. [Testcontainers Guide — Getting started with Spring Boot REST API using Testcontainers](https://testcontainers.com/guides/testing-spring-boot-rest-api-using-testcontainers/) — официальный пошаговый пример Spring Boot + PostgreSQL + Testcontainers.

2. [Testcontainers Guide — Testing REST API integrations using WireMock](https://testcontainers.com/guides/testing-rest-api-integrations-using-wiremock/) — как тестировать external REST API через WireMock module.

3. [JetBrains Blog — Testing Spring Boot Applications Using Testcontainers](https://blog.jetbrains.com/idea/2024/12/testing-spring-boot-applications-using-testcontainers/) — прикладной материал с IDE-friendly подходом.

4. [Rieckpil — Spring Boot Integration Tests With WireMock and JUnit 5](https://rieckpil.de/spring-boot-integration-tests-with-wiremock-and-junit-5/) — практичный рецепт для HTTP client integration tests.

---

## Недостающие смежные темы

- [[06_Spring_Enterprise/Testcontainers|Testcontainers]] — отдельная глубокая заметка нужна для lifecycle, singleton containers, reuse, networks, Kafka/Postgres/Redis modules и CI performance.

- [[06_Spring_Enterprise/Spring Boot Autoconfiguration|Spring Boot Autoconfiguration]] — нужно понимать, почему test slices поднимают только часть auto-config и как тестировать свой starter через `ApplicationContextRunner`.

- [[06_Spring_Enterprise/Spring Bean Lifecycle|Spring Bean Lifecycle]] — важно для понимания context startup, test context cache, `@MockitoBean`, proxy и premature initialization.

- [[06_Spring_Enterprise/Spring AOP|Spring AOP]] — нужно для тестирования `@Transactional`, `@Retryable`, security method annotations и proxy behavior.

- [[06_Spring_Enterprise/Spring Transactions|Spring Transactions]] — test rollback, propagation, isolation и after-commit behavior часто спрашивают рядом.

- [[06_Spring_Enterprise/Hibernate N+1 Problem|Hibernate N+1 Problem]] — repository/integration tests должны ловить N+1 и lazy loading bugs.

- [[07_Databases/Flyway Liquibase|Flyway Liquibase]] — migration testing и rollback/forward-only strategy требуют отдельного разбора.

- [[08_Integration_Kafka_Redis/Kafka Delivery Semantics|Kafka Delivery Semantics]] — для consumer/producer integration tests важно понимать offsets, idempotency и retries.

- [[08_Integration_Kafka_Redis/Circuit Breaker Retry Timeout Backoff|Circuit Breaker Retry Timeout Backoff]] — тестирование resilience без `Thread.sleep` и real network.

- [[11_Docker_Kubernetes_DevOps/CI CD for Java|CI CD for Java]] — где запускать unit/slice/integration/e2e, как кэшировать Docker layers и Testcontainers в CI.

- [[12_Observability_Production/Observability Master Map|Observability Master Map]] — flaky tests и slow tests надо видеть через metrics/logs/traces CI, а не руками искать в логах.
