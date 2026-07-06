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

---

# Testcontainers

## TL;DR

Testcontainers — это способ поднимать настоящие зависимости приложения прямо из тестов: PostgreSQL, Kafka, Redis, RabbitMQ, Elasticsearch, LocalStack, браузеры и любые Docker-образы. Главная ценность: интеграционный тест проверяет реальное поведение dependency, а не «похожую» in-memory замену вроде H2 или mock.

На Senior-уровне Testcontainers — это не просто `new PostgreSQLContainer`. Нужно понимать lifecycle контейнеров, Spring context cache, `@ServiceConnection`, `@DynamicPropertySource`, wait strategy, сеть, CI-ограничения, parallel execution, изоляцию данных и стоимость тестов.

Версия в этой заметке: Java 21–25, JUnit 5, Spring Boot 3.5/4.x, Spring Framework 6.2/7.x, Testcontainers Java 1.20+/актуальная 2.x-линейка при миграции проекта. Конкретные артефакты и API всегда сверять с BOM проекта.

---

## Mental model

Представь, что у тебя есть тренировочный полигон рядом с production-заводом.

Unit-тест — это проверка детали на столе. Mock — картонный макет соседней детали. H2 вместо PostgreSQL — учебный станок, похожий на настоящий, но с другими допусками. Testcontainers — это когда на полигон привозят настоящий станок в отдельном контейнере, подключают его к твоей детали, прогоняют сценарий, потом увозят и чистят площадку.

Где метафора ломается так же, как реальный механизм:

> [!warning] Где болит в production-тестах

> - Настоящий станок запускается медленнее картонного макета — Testcontainers дороже unit-тестов.

> - Если не дождаться, пока станок реально прогрелся, тест начнёт работать слишком рано — нужен правильный `WaitStrategy`.

> - Если несколько бригад используют один станок и один склад, они портят данные друг другу — нужна изоляция БД, схем, топиков, очередей.

> - Если полигон в CI не умеет запускать Docker или запрещает privileged mode, тесты не стартуют — нужна стратегия CI runtime.

> - Если ты не закрепил версию станка, завтра приедет другая модель — pin Docker image version, а не `latest`.

---

## Как это работает внутри

### Главная карта

```mermaid

flowchart TD

    A[Test starts] --> B[Testcontainers finds Docker environment]

    B --> C[Pull image if missing]

    C --> D[Create network and container]

    D --> E[Expose container ports]

    E --> F[Start container]

    F --> G[Apply WaitStrategy]

    G --> H[Register dynamic properties in Spring]

    H --> I[Spring context uses real dependency]

    I --> J[Test executes]

    J --> K[Container stopped or reused]

    K --> L[Ryuk/resource cleanup]

```

Testcontainers управляет Docker через Docker API. В обычном сценарии он находит Docker daemon, создаёт container, пробрасывает порты на случайные host ports, ждёт готовности сервиса, отдаёт тесту connection details и после тестов очищает ресурсы.

Ключевая мысль: порт внутри контейнера и порт на host — разные вещи. Если PostgreSQL слушает `5432` внутри контейнера, снаружи тест подключается к `container.getHost()` и `container.getMappedPort(5432)`, а не к `localhost:5432` по умолчанию.

---

### Компоненты механизма

| Компонент                | Роль                                                       | Что важно на Senior                                         |
| ------------------------ | ---------------------------------------------------------- | ----------------------------------------------------------- |
| `GenericContainer`       | Базовый API для любого Docker-образа                       | Нужны ports, env, wait strategy, logs, network              |
| Module containers        | Готовые контейнеры для PostgreSQL, Kafka, Redis и т.д.     | Лучше GenericContainer, когда есть официальный module       |
| JUnit 5 extension        | Управляет lifecycle через `@Testcontainers` и `@Container` | Static container = per class, instance container = per test |
| `@ServiceConnection`     | Spring Boot сам создаёт `ConnectionDetails`                | Предпочтительно для поддержанных сервисов в Boot 3.1+       |
| `@DynamicPropertySource` | Ручная регистрация dynamic properties                      | Гибко, но больше boilerplate                                |
| `WaitStrategy`           | Условие готовности сервиса                                 | Exposed port не всегда значит «сервис готов»                |
| Network/aliases          | Связь контейнеров друг с другом                            | Нужно для multi-container setups                            |
| Ryuk                     | Resource reaper для очистки контейнеров                    | В CI/security-средах может требовать настройки              |
| Reusable containers      | Локальное ускорение повторных запусков                     | Experimental, не использовать как CI-основу                 |
| Testcontainers Cloud     | Удалённый Docker runtime                                   | Помогает, если локальный/CI Docker дорогой или недоступен   |

---

### Что происходит при запуске контейнера

1. JUnit запускает тестовый класс.

2. Testcontainers extension находит поля с `@Container`, если используется `@Testcontainers`.

3. Docker client strategy пытается найти доступный Docker daemon: local Docker, Docker Desktop, remote Docker, Testcontainers Cloud, CI runtime.

4. Testcontainers проверяет image name, при необходимости скачивает образ.

5. Создаётся container с env, command, exposed ports, volumes, labels, network aliases.

6. Запускается resource reaper, который потом подчистит ресурсы.

7. Container стартует, но это ещё не значит, что сервис готов.

8. Выполняется wait strategy: порт открыт, лог появился, HTTP endpoint ответил, healthcheck стал healthy или кастомное условие прошло.

9. Spring получает connection details через `@ServiceConnection` или `@DynamicPropertySource`.

10. Тест выполняет реальный код против реального сервиса.

11. После lifecycle boundary контейнер останавливается, если он не reusable/singleton по выбранному pattern.

> [!tip] Senior-формула

> Testcontainers должен проверять интеграцию с внешней dependency, а не заменять весь test strategy. Самый дорогой тест должен давать самый сильный confidence.

---

### Минимальный Spring Boot пример с PostgreSQL

Для Spring Boot 3.1+ лучше начинать с `@ServiceConnection`. Boot сам создаст `JdbcConnectionDetails`, и auto-configuration подключит приложение к контейнерному PostgreSQL.

```java

package demo;



import org.junit.jupiter.api.Test;

import org.springframework.beans.factory.annotation.Autowired;

import org.springframework.boot.test.context.SpringBootTest;

import org.springframework.boot.testcontainers.service.connection.ServiceConnection;

import org.testcontainers.containers.PostgreSQLContainer;

import org.testcontainers.junit.jupiter.Container;

import org.testcontainers.junit.jupiter.Testcontainers;



import static org.assertj.core.api.Assertions.assertThat;



@Testcontainers

@SpringBootTest

class OrderRepositoryIT {



    @Container

    @ServiceConnection

    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16.4-alpine");



    @Autowired

    OrderRepository repository;



    @Test

    void savesOrder() {

        OrderEntity saved = repository.save(new OrderEntity("A-1"));

        assertThat(repository.findById(saved.getId())).isPresent();

    }

}

```

`@ServiceConnection` хорош тем, что не нужно руками писать `spring.datasource.url`, `username`, `password`. Для unsupported/custom images остаётся `@DynamicPropertySource`.

---

### Вариант через `@DynamicPropertySource`

```java

package demo;



import org.junit.jupiter.api.Test;

import org.springframework.beans.factory.annotation.Autowired;

import org.springframework.boot.test.context.SpringBootTest;

import org.springframework.test.context.DynamicPropertyRegistry;

import org.springframework.test.context.DynamicPropertySource;

import org.testcontainers.containers.PostgreSQLContainer;

import org.testcontainers.junit.jupiter.Container;

import org.testcontainers.junit.jupiter.Testcontainers;



@Testcontainers

@SpringBootTest

class OrderRepositoryDynamicPropsIT {



    @Container

    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16.4-alpine");



    @DynamicPropertySource

    static void databaseProperties(DynamicPropertyRegistry registry) {

        registry.add("spring.datasource.url", postgres::getJdbcUrl);

        registry.add("spring.datasource.username", postgres::getUsername);

        registry.add("spring.datasource.password", postgres::getPassword);

    }



    @Autowired

    OrderRepository repository;



    @Test

    void loadsContextWithRealPostgres() {

        repository.count();

    }

}

```

Когда выбирать:

| Подход                   | Когда использовать                                               | Минусы                                              |
| ------------------------ | ---------------------------------------------------------------- | --------------------------------------------------- |
| `@ServiceConnection`     | Поддержанный сервис, обычный Spring Boot auto-config             | Меньше контроля над нестандартными properties       |
| `@DynamicPropertySource` | Custom image, несколько endpoints, нестандартные настройки       | Больше boilerplate, легко ошибиться в property name |
| Container as `@Bean`     | Нужен корректный Spring lifecycle для dev-time/test-time service | Важно понимать [[06_Spring_Enterprise/Spring Bean Lifecycle|Spring Bean Lifecycle]]            |
| Docker Compose support   | Уже есть compose-файл с несколькими сервисами                    | Дольше старт, сложнее изоляция и диагностика        |

---

### Lifecycle: static container, instance container, singleton pattern

| Вариант                     | Время жизни                    | Когда подходит                              | Риск                                               |
| --------------------------- | ------------------------------ | ------------------------------------------- | -------------------------------------------------- |
| `static @Container`         | Один container на test class   | Большинство интеграционных тестов           | Может быть много стартов по классам                |
| instance `@Container`       | Новый container на test method | Нужна полная изоляция состояния             | Очень медленно                                     |
| singleton container pattern | Один container на suite/JVM    | Большие test suites, expensive dependencies | Нужна ручная очистка данных и аккуратный lifecycle |
| reusable containers         | Между запусками IDE            | Ускорение локальной разработки              | Experimental, нельзя строить CI confidence         |

> [!danger] Частая ловушка

> Нельзя бездумно смешивать singleton container pattern и JUnit extension `@Testcontainers/@Container`. Extension может остановить контейнер после класса, а Spring context cache в следующем классе продолжит держать старые properties на уже остановленный container.

Правильный singleton-pattern часто выглядит так: контейнер стартует в static initializer базового класса и не управляется JUnit extension.

```java

package demo;



import org.springframework.test.context.DynamicPropertyRegistry;

import org.springframework.test.context.DynamicPropertySource;

import org.testcontainers.containers.PostgreSQLContainer;



abstract class AbstractPostgresIT {



    static final PostgreSQLContainer<?> POSTGRES = new PostgreSQLContainer<>("postgres:16.4-alpine");



    static {

        POSTGRES.start();

    }



    @DynamicPropertySource

    static void postgresProperties(DynamicPropertyRegistry registry) {

        registry.add("spring.datasource.url", POSTGRES::getJdbcUrl);

        registry.add("spring.datasource.username", POSTGRES::getUsername);

        registry.add("spring.datasource.password", POSTGRES::getPassword);

    }

}

```

---

### WaitStrategy: почему «порт открыт» мало

Многие flaky-тесты появляются из-за неправильного ожидания готовности. Контейнер может открыть порт раньше, чем сервис применил migrations, создал internal topics, прогрел cache или стал принимать запросы.

```java

package demo;



import java.time.Duration;

import org.testcontainers.containers.GenericContainer;

import org.testcontainers.containers.wait.strategy.Wait;



class Containers {

    static GenericContainer<?> redis() {

        return new GenericContainer<>("redis:7.4-alpine")

                .withExposedPorts(6379)

                .waitingFor(Wait.forListeningPort().withStartupTimeout(Duration.ofSeconds(30)));

    }



    static GenericContainer<?> httpService() {

        return new GenericContainer<>("wiremock/wiremock:3.9.1")

                .withExposedPorts(8080)

                .waitingFor(Wait.forHttp("/__admin").forStatusCode(200));

    }

}

```

| Сервис              | Лучше ждать                              | Почему                                           |
| ------------------- | ---------------------------------------- | ------------------------------------------------ |
| PostgreSQL/MySQL    | Module default wait + пробный connection | DB может открыть порт до готовности auth/schema  |
| Kafka               | Module-specific readiness                | Broker metadata и listeners сложнее обычного TCP |
| Elasticsearch       | HTTP health endpoint / module wait       | Долгий bootstrap, security/SSL нюансы            |
| Redis               | Listening port обычно достаточно         | Простой startup без сложного cluster state       |
| Custom HTTP service | `/health` или log message                | TCP port не гарантирует application readiness    |

---

### Сеть между контейнерами

Если один контейнер должен обращаться к другому, не используй host mapped ports внутри container-to-container коммуникации. Для этого нужен shared `Network` и network aliases.

```java

package demo;



import org.testcontainers.containers.GenericContainer;

import org.testcontainers.containers.Network;



class NetworkedContainers {

    static final Network network = Network.newNetwork();



    static final GenericContainer<?> redis = new GenericContainer<>("redis:7.4-alpine")

            .withNetwork(network)

            .withNetworkAliases("redis")

            .withExposedPorts(6379);



    static final GenericContainer<?> app = new GenericContainer<>("my-company/app-under-test:1.0.0")

            .withNetwork(network)

            .withEnv("REDIS_HOST", "redis")

            .withEnv("REDIS_PORT", "6379")

            .withExposedPorts(8080);

}

```

> [!info] Правило

> Host test JVM подключается через `getHost()` + `getMappedPort()`. Контейнеры между собой подключаются через `network alias` + внутренний port.

---

### Где Testcontainers находится в test strategy

| Уровень        | Testcontainers нужен? | Что проверять                                        | Что не делать                                           |
| -------------- | --------------------- | ---------------------------------------------------- | ------------------------------------------------------- |
| Unit           | Нет                   | Доменная логика без Spring/Docker                    | Поднимать БД ради if/else                               |
| Slice          | Иногда                | `@DataJpaTest` с реальной PostgreSQL                 | Поднимать весь context без причины                      |
| Integration    | Да                    | Repository/service/controller + real DB/broker/cache | Mock-ать DB dialect/migrations                          |
| Contract       | Иногда                | Consumer/provider с реальным broker/schema registry  | Путать с E2E                                            |
| E2E/Smoke      | Иногда                | App + зависимости в container/deployed env           | Делать все сценарии E2E                                 |
| Non-functional | Да, выборочно         | migrations, concurrency, resilience, startup         | Считать это load testing заменой production-like стенда |

Testcontainers закрывает дыру между «быстрые unit-тесты» и «дорогой общий test environment». Он особенно полезен там, где fake dependency даёт ложную уверенность: SQL dialect, транзакции, Kafka offsets, Redis TTL, JSON serialization, migrations, indexes, constraints.

---

## Senior answer (30-60 секунд на собесе)

Testcontainers — это Java-библиотека для интеграционных тестов, которая поднимает реальные зависимости приложения как временные Docker containers: базы, брокеры, кеши, search engines и другие сервисы.

В production-разработке это нужно, чтобы тестировать не mock, а реальную интеграцию: настоящий PostgreSQL dialect, Flyway/Liquibase migrations, Kafka broker behavior, Redis TTL, connection pooling, serialization и wiring Spring Boot auto-configuration.

Под капотом Testcontainers находит Docker daemon, создаёт container с нужным образом, пробрасывает random host ports, ждёт готовности через wait strategy, отдаёт connection details в тест, а после теста чистит ресурсы через lifecycle/Resource Reaper.

Ломается на неправильном lifecycle контейнеров, плохой изоляции данных, `latest` images, слабых wait strategies, проблемах Docker в CI, parallel execution и смешивании Spring context cache с остановленными containers. Trade-off: выше confidence и меньше fake-тестов, но тесты медленнее, требуют Docker runtime и дисциплины по test pyramid. Не нужно использовать Testcontainers для чистой доменной логики, branch coverage, простых mappers и сценариев, где mock даёт такой же сигнал быстрее.

---

## Production case

Симптом: после миграции payment-service на PostgreSQL 16 периодически падал checkout flow в production. Ошибка появлялась только на реальной базе: `could not serialize access due to concurrent update` и иногда violation partial unique index. Локально и в CI всё было зелёным.

Текущие тесты использовали H2:

```java

package demo;



import org.junit.jupiter.api.Test;

import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;



@DataJpaTest

class PaymentRepositoryTest {



    @Test

    void savesPayment() {

        // green on H2, false confidence

    }

}

```

Гипотезы:

- баг в Hibernate mapping;

- неверный isolation level;

- race condition в application service;

- несовместимость H2 и PostgreSQL по partial indexes/locking;

- миграция Flyway создаёт индекс не так, как ожидали.

Как проверяли:

1. Воспроизвели сценарий на локальном PostgreSQL через Testcontainers.

2. Включили реальные Flyway migrations в тестах, а не `ddl-auto=create-drop`.

3. Добавили concurrent integration test на два потока.

4. Сравнили DDL из H2 и PostgreSQL.

5. Посмотрели `pg_stat_activity`, lock wait и SQL logs.

Root cause: тесты на H2 не проверяли PostgreSQL-specific поведение: partial unique index, `jsonb`, timestamp precision и locking. Дополнительно в service была длинная transaction boundary, внутри которой происходил внешний HTTP-вызов к fraud-service. Это увеличивало окно конфликта.

Фикс:

- заменили H2 в repository/integration tests на PostgreSQLContainer;

- включили Flyway migrations в тестовом профиле;

- вынесли внешний HTTP-вызов из транзакции;

- добавили retry только на безопасном уровне use-case, а не внутри repository;

- добавили отдельный тест на конкурентный checkout.

```java

package demo;



import org.junit.jupiter.api.Test;

import org.springframework.boot.test.context.SpringBootTest;

import org.springframework.boot.testcontainers.service.connection.ServiceConnection;

import org.testcontainers.containers.PostgreSQLContainer;

import org.testcontainers.junit.jupiter.Container;

import org.testcontainers.junit.jupiter.Testcontainers;



import java.util.concurrent.CountDownLatch;

import java.util.concurrent.Executors;



import static org.assertj.core.api.Assertions.assertThat;



@Testcontainers

@SpringBootTest

class CheckoutConcurrencyIT {



    @Container

    @ServiceConnection

    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16.4-alpine");



    private final CheckoutService checkoutService;



    CheckoutConcurrencyIT(CheckoutService checkoutService) {

        this.checkoutService = checkoutService;

    }



    @Test

    void concurrentCheckoutDoesNotCreateTwoActivePayments() throws Exception {

        CountDownLatch start = new CountDownLatch(1);

        try (var pool = Executors.newFixedThreadPool(2)) {

            var first = pool.submit(() -> runCheckout(start, "order-1"));

            var second = pool.submit(() -> runCheckout(start, "order-1"));

            start.countDown();

            first.get();

            second.get();

        }

        assertThat(checkoutService.countActivePayments("order-1")).isEqualTo(1);

    }



    private Void runCheckout(CountDownLatch start, String orderId) throws Exception {

        start.await();

        checkoutService.checkout(orderId);

        return null;

    }

}

```

Как предотвратили повтор:

- запретили H2 для JPA tests, где есть PostgreSQL-specific behavior;

- завели базовый `AbstractPostgresIT`;

- добавили migration smoke test: пустая база → все migrations → app context starts;

- добавили CI cache для Docker layers;

- закрепили версии Docker images;

- выделили быстрые unit/slice tests и более дорогие container-based integration tests в разные Gradle tasks.

> [!success] Вывод

> Testcontainers не должен «делать тесты модными». Он должен убрать false confidence там, где fake dependency ведёт себя не как production dependency.

---

## Что упускают на Middle, но обязаны знать на Senior

### 1. H2 и настоящая БД — это разные продукты

Middle часто говорит: «У нас же есть repository tests на H2». Senior спрашивает: а у вас PostgreSQL partial indexes, `jsonb`, arrays, collations, `timestamp with time zone`, locks, isolation, query plans и migrations реально проверяются?

H2 полезен для очень быстрых простых тестов, но не должен подтверждать совместимость с production database, если приложение использует конкретный SQL dialect.

---

### 2. `@ServiceConnection` не магия, а bridge к Spring Boot auto-configuration

`@ServiceConnection` создаёт `ConnectionDetails` bean, который Spring Boot auto-configuration использует вместо properties. Для GenericContainer Boot не всегда может понять, какой сервис внутри, поэтому нужен `@ServiceConnection(name = "redis")` или ручной `@DynamicPropertySource`.

Связанные темы: [[06_Spring_Enterprise/Spring Boot Autoconfiguration|Spring Boot Autoconfiguration]], [[06_Spring_Enterprise/Spring Bean Lifecycle|Spring Bean Lifecycle]], [[06_Spring_Enterprise/Spring Testing Strategy|Spring Testing Strategy]].

---

### 3. Container lifecycle и Spring context cache должны совпадать

Spring TestContext cache может переиспользовать application context между тестовыми классами. Если properties указывают на container, который уже остановлен JUnit extension, следующий тест получит cached context с мёртвым endpoint.

Senior должен знать singleton container pattern, `@DirtiesContext`, static containers, extension lifecycle и цену каждого варианта.

---

### 4. Wait strategy — это часть корректности теста

`withExposedPorts(5432)` не значит «PostgreSQL готов принять запрос и применить migrations». `forListeningPort()` для custom service часто недостаточен. Нужно ждать тот сигнал, который соответствует business-ready состоянию dependency.

---

### 5. Изоляция данных важнее «быстро подняли контейнер»

Один container на suite ускоряет тесты, но создаёт shared state. Нужна стратегия очистки: truncate tables, unique schemas, unique topics, random queue names, transactional rollback там, где это корректно, или fresh container для критичных сценариев.

---

### 6. Parallel execution легко ломает тесты

Если тесты параллельны, shared DB/schema/topic names вызывают flaky failures. Senior заранее проектирует namespace per test class/method: `schema_testClass`, `topic_${UUID}`, queue names с suffix, isolated network или отдельные containers.

---

### 7. CI — отдельная архитектурная задача

На ноутбуке Docker Desktop всё хорошо, а в CI могут быть ограничения: Docker-in-Docker, socket mount, rootless Docker, image registry rate limits, private registry, отсутствие nested virtualization, медленный pull, корпоративный proxy. Это часть test platform, а не «локальная проблема разработчика».

---

### 8. Reusable containers — не гарантия чистоты

Reusable containers ускоряют локальные прогоны, но это experimental feature и не основа CI. Если тест проходит только с reused container и падает на fresh environment, тест плохой.

---

## Типичные ошибки и антипаттерны

### 1. Плохая таблица зависимостей: H2 вместо production dialect

Плохо:

```java

package demo;



import org.junit.jupiter.api.Test;

import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;



@DataJpaTest

class UserRepositoryTest {

    @Test

    void worksOnMyMachine() {

        // H2 не проверяет PostgreSQL-specific SQL

    }

}

```

Почему ломается: H2 может принять SQL, который PostgreSQL не примет, и наоборот. Поведение индексов, locking, JSON, timestamp precision и constraints может отличаться.

Лучше:

```java

package demo;



import org.junit.jupiter.api.Test;

import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;

import org.springframework.boot.testcontainers.service.connection.ServiceConnection;

import org.testcontainers.containers.PostgreSQLContainer;

import org.testcontainers.junit.jupiter.Container;

import org.testcontainers.junit.jupiter.Testcontainers;



@Testcontainers

@DataJpaTest

class UserRepositoryIT {



    @Container

    @ServiceConnection

    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16.4-alpine");



    @Test

    void usesRealPostgresDialect() {

        // repository assertions

    }

}

```

---

### 2. Использование `latest`

Плохо:

```java

static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:latest");

```

Почему ломается: тестовая среда может измениться без изменения кода. Сегодня образ один, завтра другой. В CI появятся неожиданные падения.

Лучше:

```java

static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16.4-alpine");

```

---

### 3. Подключение к внутреннему порту вместо mapped port

Плохо:

```java

String url = "jdbc:postgresql://localhost:5432/app";

```

Почему ломается: Testcontainers обычно мапит container port на случайный host port, чтобы избежать конфликтов.

Лучше:

```java

String url = postgres.getJdbcUrl();

```

Или для generic TCP service:

```java

String host = container.getHost();

Integer port = container.getMappedPort(8080);

```

---

### 4. Неправильное смешивание singleton containers и JUnit extension

Плохо:

```java

package demo;



import org.testcontainers.containers.PostgreSQLContainer;

import org.testcontainers.junit.jupiter.Container;

import org.testcontainers.junit.jupiter.Testcontainers;



@Testcontainers

abstract class BaseIT {

    @Container

    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16.4-alpine");

}

```

Почему может ломаться: extension управляет lifecycle по test class, а Spring context может переиспользоваться между классами. Cached context может ссылаться на stopped container.

Лучше для suite-level singleton:

```java

package demo;



import org.testcontainers.containers.PostgreSQLContainer;



abstract class BaseIT {

    static final PostgreSQLContainer<?> POSTGRES = new PostgreSQLContainer<>("postgres:16.4-alpine");



    static {

        POSTGRES.start();

    }

}

```

---

### 5. Слабая wait strategy для custom service

Плохо:

```java

new GenericContainer<>("my-company/payment-stub:1.2.0")

        .withExposedPorts(8080);

```

Почему ломается: порт открылся, но приложение внутри ещё не прогрело schema/cache/routes.

Лучше:

```java

new GenericContainer<>("my-company/payment-stub:1.2.0")

        .withExposedPorts(8080)

        .waitingFor(org.testcontainers.containers.wait.strategy.Wait

                .forHttp("/actuator/health/readiness")

                .forStatusCode(200));

```

---

### 6. Shared Kafka topic для параллельных тестов

Плохо:

```java

String topic = "orders";

```

Почему ломается: параллельные тесты читают чужие messages, offsets конфликтуют, assertions становятся flaky.

Лучше:

```java

String topic = "orders_" + java.util.UUID.randomUUID();

```

---

### 7. Testcontainers в каждом unit-тесте

Плохо: поднимать PostgreSQL ради проверки `Money.add()` или ветвления в domain service.

Почему ломается: test suite становится медленным, команда перестаёт запускать тесты локально, а CI тратит минуты на тесты без дополнительного signal.

Правильно: Testcontainers только там, где настоящая dependency меняет результат.

---

### 8. Docker Compose как универсальная дубинка

Плохо: каждый integration test поднимает весь compose на 12 сервисов, хотя проверяется один repository.

Почему ломается: долго, flaky, трудно понять root cause. Compose хорош для dev-time services и редких wide integration tests, но не для каждого slice.

---

### 9. Нет стратегии очистки данных

Плохо: тесты проходят только в определённом порядке, потому что база накапливает state.

Лучше выбрать один из вариантов:

| Стратегия                 | Когда подходит        | Минус                                       |
| ------------------------- | --------------------- | ------------------------------------------- |
| Fresh container per class | Максимальная изоляция | Медленно                                    |
| Truncate before each test | DB integration tests  | Нужно учитывать FK/order                    |
| Schema per test class     | Parallel DB tests     | Нужно динамически менять schema/search_path |
| Transaction rollback      | Repository tests      | Не работает для async/outbox/commit hooks   |
| Unique data keys          | Event/broker tests    | Требует дисциплины в assertions             |

---

### 10. Секреты и приватные registry в тестах

Плохо: container image тянется из приватного registry без описанной auth-стратегии, тесты зелёные только на ноутбуке автора.

Правильно: credentials хранятся в CI secret store, image pull проверяется отдельным smoke job, есть fallback/diagnostics, image versions закреплены.

---

## Практика руками

1. **PostgreSQL вместо H2 в `@DataJpaTest`.**

   Возьми repository с Flyway migration и запусти его на `PostgreSQLContainer`. Проверяемый результат: тест использует реальный `postgres.getJdbcUrl()`, migrations применяются автоматически, H2 удалён из test dependencies.

2. **Сравни `@ServiceConnection` и `@DynamicPropertySource`.**

   Сделай два теста: один с `@ServiceConnection`, второй с ручными properties. Проверяемый результат: оба проходят, но ты можешь объяснить, где Boot создаёт `ConnectionDetails`, а где ты сам регистрируешь properties.

3. **Поймай flaky wait strategy.**

   Подними custom HTTP container или WireMock. Сначала жди только port, потом `/__admin` или `/actuator/health`. Проверяемый результат: понятно, почему TCP readiness и application readiness — разные вещи.

4. **Сделай Kafka integration test с уникальным topic.**

   Подними KafkaContainer, создай topic через AdminClient, отправь message, проверь consumer. Проверяемый результат: тест не зависит от порядка запуска и не читает чужие messages.

5. **Настрой singleton container pattern и измерь время.**

   Запусти 10 repository tests с container per class и потом с suite-level singleton. Проверяемый результат: есть цифры startup time, и есть стратегия очистки данных.

6. **Проверь CI-friendly запуск.**

   Добавь отдельный Gradle task `integrationTest`, включи Docker layer cache/registry auth. Проверяемый результат: unit tests можно гонять отдельно, integration tests — отдельным job.

7. **Сломай parallel tests и почини.**

   Запусти два теста, которые пишут в один Kafka topic/DB row. Потом добавь unique namespace. Проверяемый результат: flaky failure исчез.

---

## Interview questions

1. Что такое Testcontainers и чем он отличается от embedded database или mock?

2. Почему H2 часто даёт false confidence для Spring Data JPA тестов?

3. Как Testcontainers выбирает host/port для подключения к container service?

4. Чем `@ServiceConnection` отличается от `@DynamicPropertySource`?

5. Что такое wait strategy и почему `withExposedPorts` недостаточно?

6. Как работает lifecycle `static @Container` в JUnit 5?

7. Почему singleton container pattern может конфликтовать со Spring context cache?

### Дополнительные follow-up вопросы

> [!question] 50 вопросов для добивания темы на Senior-собесе

> 1. Что именно проверяет Testcontainers, чего не проверяет Mockito?

> 2. Когда Testcontainers ухудшает test strategy?

> 3. Почему нельзя просто заменить все mocks на containers?

> 4. Какие признаки, что тест должен быть unit, а не integration?

> 5. Как объяснить команде стоимость container-based tests?

> 6. Что будет, если Docker daemon недоступен в CI?

> 7. Как Testcontainers находит Docker environment?

> 8. Что такое Ryuk и зачем он нужен?

> 9. Какие проблемы могут быть с Ryuk в корпоративном CI?

> 10. Почему `postgres:latest` — плохая идея?

> 11. Что такое random mapped port?

> 12. Почему нельзя всегда подключаться к `localhost:5432`?

> 13. Чем container internal port отличается от host mapped port?

> 14. Когда использовать `GenericContainer`, а когда module container?

> 15. Почему module container обычно лучше generic image?

> 16. Что делает `@Testcontainers`?

> 17. Что делает `@Container`?

> 18. Чем static container отличается от instance container?

> 19. Почему instance container на каждый test method медленный?

> 20. Когда fresh container per test method оправдан?

> 21. Что такое singleton container pattern?

> 22. Почему singleton container требует очистки данных?

> 23. Почему singleton container нельзя бездумно совмещать с JUnit extension?

> 24. Как Spring context cache влияет на container tests?

> 25. Когда нужен `@DirtiesContext`?

> 26. Почему `@DirtiesContext` может резко замедлить suite?

> 27. Что делает `@ServiceConnection` в Spring Boot?

> 28. Почему `@ServiceConnection` может не понять `GenericContainer`?

> 29. Когда нужен `@ServiceConnection(name = "redis")`?

> 30. Когда `@DynamicPropertySource` лучше `@ServiceConnection`?

> 31. Почему `DynamicPropertySource` должен быть static?

> 32. Как тестировать Flyway/Liquibase migrations с Testcontainers?

> 33. Почему `ddl-auto=create-drop` может скрыть migration bug?

> 34. Как изолировать данные в общей PostgreSQLContainer?

> 35. Как делать parallel repository tests безопасно?

> 36. Как делать parallel Kafka tests безопасно?

> 37. Почему один общий Kafka topic делает тесты flaky?

> 38. Как проверить Redis TTL через Testcontainers?

> 39. Как тестировать transaction commit hooks/outbox?

> 40. Почему rollback transaction в тесте не всегда проверяет commit behavior?

> 41. Какой wait strategy выбрать для HTTP service?

> 42. Почему открытый TCP port не равен readiness?

> 43. Как получить logs контейнера при падении теста?

> 44. Как диагностировать медленный pull Docker images?

> 45. Что делать с registry rate limits?

> 46. Как работать с private Docker registry в CI?

> 47. Когда использовать Docker Compose module?

> 48. Когда Docker Compose module — overkill?

> 49. Чем Testcontainers Cloud помогает в CI?

> 50. Какой минимальный набор container-based tests ты оставишь в большом сервисе?

---

## Шпаргалка на 30 секунд

- Testcontainers = настоящие зависимости в Docker для integration tests.

- Проверяет то, что mock/H2 не проверяют: SQL dialect, migrations, broker behavior, TTL, serialization, wiring.

- Spring Boot: сначала пробуй `@ServiceConnection`, для нестандарта — `@DynamicPropertySource`.

- Host test JVM ходит на `getHost()` + `getMappedPort()`, не на container internal port.

- Flaky причины: плохой wait strategy, shared state, `latest`, parallel tests, Docker/CI проблемы.

- Не используй для unit-тестов; используй там, где fake dependency даёт false confidence.

---

## Что почитать дальше

### Официальные источники

1. [Testcontainers for Java — official docs](https://java.testcontainers.org/) — базовая документация: containers, modules, Docker discovery, JUnit integration.

2. [Spring Boot Reference — Testcontainers](https://docs.spring.io/spring-boot/reference/testing/testcontainers.html) — `@ServiceConnection`, `ConnectionDetails`, Spring-managed containers, `@DynamicPropertySource`.

3. [Testcontainers guide — container lifecycle management using JUnit 5](https://testcontainers.com/guides/testcontainers-container-lifecycle/) — лучший разбор static/instance/singleton containers и типичной ошибки с lifecycle.

4. [Testcontainers — Reusable Containers](https://java.testcontainers.org/features/reuse/) — почему reuse ускоряет локально, но не должен быть фундаментом CI.

5. [Testcontainers Cloud docs](https://testcontainers.com/cloud/docs/) — когда CI не тянет Docker локально или нужны удалённые workers.

### Русские ресурсы

1. [Хабр: Testcontainers — путь к надежным интеграционным тестам](https://habr.com/ru/articles/945240/) — свежий русскоязычный обзор сценариев с Spring Boot, PostgreSQL, Kafka, Redis.

2. [Хабр/OTUS: Тестируем Kafka с Testcontainers](https://habr.com/ru/companies/otus/articles/931264/) — полезно именно для KafkaContainer, KRaft и ручного создания топиков.

3. [YouTube: Integration testing with TestContainers (RUS) by Anton Arhipov](https://www.youtube.com/watch?v=fw9pzA1oO2s) — русскоязычный доклад от человека, связанного с экосистемой Testcontainers/JetBrains.

4. [YouTube: Testcontainers и Spring Boot 3.1](https://www.youtube.com/watch?v=QJHrc1K3CcQ) — полезно для понимания Spring Boot integration и `@ServiceConnection`-подхода.

### Англоязычные ресурсы

1. [Docker Blog: Testcontainers Best Practices](https://www.docker.com/blog/testcontainers-best-practices/) — практические do/don't про скорость, lifecycle, CI, reuse и image management.

2. [Testcontainers guide: Getting started with Testcontainers in a Java Spring Boot Project](https://testcontainers.com/guides/testing-spring-boot-rest-api-using-testcontainers/) — пошаговый официальный пример Spring Boot + PostgreSQL + REST Assured.

3. [YouTube: Testcontainers and Spring Boot for local development and testing — Josh Long](https://www.youtube.com/watch?v=1PUshxvTbAc) — хороший контекст по современному Spring Boot dev/test workflow.

4. [SivaLabs: Spring Boot + Testcontainers Tests at Jet Speed](https://www.sivalabs.in/tags/testcontainers/) — практичный блог про ускорение Spring Boot тестов с Testcontainers.

---

## Недостающие смежные темы

- [[06_Spring_Enterprise/Spring Testing Strategy|Spring Testing Strategy]] — Testcontainers должен быть встроен в test pyramid, а не жить отдельной модной практикой.

- [[06_Spring_Enterprise/Spring Boot Autoconfiguration|Spring Boot Autoconfiguration]] — `@ServiceConnection` работает через Boot auto-configuration и `ConnectionDetails`.

- [[06_Spring_Enterprise/Spring Transactions|Spring Transactions]] — DB tests с Testcontainers нужны, чтобы реально проверять commit/rollback/isolation/locking.

- JPA Hibernate Performance — PostgreSQLContainer помогает ловить N+1, indexes, query plans и dialect-specific SQL.

- Kafka Testing — отдельная тема для KafkaContainer, topics, consumer groups, offsets, exactly-once и flaky event tests.

- Docker Basics for Backend — без Docker networking, images, volumes, ports и registry CI-проблемы будут казаться магией.

- CI Pipeline Design — контейнерные integration tests требуют отдельного job, cache, registry auth и лимитов ресурсов.

- LocalStack AWS Testing — отдельная тема для S3/SQS/SNS/DynamoDB-тестов, потому что облачные эмуляторы имеют свои ограничения.
