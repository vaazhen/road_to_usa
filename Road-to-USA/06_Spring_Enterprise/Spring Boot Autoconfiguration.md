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

# Spring Boot Autoconfiguration

## TL;DR

Spring Boot Autoconfiguration — это механизм, который по classpath, properties, типу приложения и уже объявленным bean-ам автоматически подключает инфраструктуру: web, database, security, metrics, serialization, messaging.

Boot не «угадывает магией», а читает список кандидатов auto-configuration, проверяет `@Conditional...` и регистрирует подходящие `BeanDefinition`. Пользовательская конфигурация должна побеждать дефолты через back-off, чаще всего через `@ConditionalOnMissingBean`.

Версия в этой заметке: Spring Boot 3.x/4.x, Spring Framework 6.x/7.x, Java 21–25. Главное отличие: в Boot 2 auto-config candidates исторически жили в `META-INF/spring.factories`, в Boot 3/4 основной формат — `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`.

---

## Mental model

Представь инженера, который собирает серверную стойку по чек-листу.

Он не ставит железо наугад. Сначала смотрит, какие коробки лежат на складе: `spring-webmvc`, Jackson, HikariCP, PostgreSQL driver, Kafka client, Micrometer. Это classpath.

Потом смотрит настройки на листе: `spring.datasource.url`, `server.port`, `management.endpoints.web.exposure.include`. Это `Environment` и `@ConfigurationProperties`.

Потом проверяет, не поставил ли владелец проекта свою деталь вручную. Если уже есть свой `DataSource`, инженер не ставит дефолтный. Это back-off через `@ConditionalOnMissingBean`.

И только после этого он не запускает сервер, а добавляет инструкции в план сборки. Это `BeanDefinition`. Реальные объекты создаются позже по правилам [[06_Spring_Enterprise/Spring Bean Lifecycle|Spring Bean Lifecycle]].

> [!warning] Где ломается модель

> - Транзитивная dependency может принести «лишнюю коробку» — auto-config включится неожиданно.

> - Порядок auto-config влияет на регистрацию bean definitions, но не гарантирует порядок создания объектов.

> - Если starter плохо написал conditions, он может начать конфигурировать чужие приложения.

> - Если в Boot 4 ты подключил библиотеку, но не подключил её auto-configuration module/starter, привычная магия может не включиться.

---

## Как это работает внутри

### Карта механизма

| Слой                     | Что делает                               | Senior-нюанс                                                          |
| ------------------------ | ---------------------------------------- | --------------------------------------------------------------------- |
| Starter                  | Добавляет зависимости                    | Сам starter часто просто dependency bundle                            |
| Auto-configuration class | Описывает дефолтные bean-ы               | Обычная `@Configuration`, загруженная специальным импортом            |
| Condition                | Решает, применять конфиг или нет         | Оценивается до создания большинства singleton bean-ов                 |
| BeanDefinition           | Инструкция для будущего bean             | Auto-config чаще регистрирует definitions, а не создаёт объекты сразу |
| User bean                | Явная конфигурация приложения            | Обычно должна выигрывать у дефолта                                    |
| Diagnostics              | Объясняет, почему сработало/не сработало | `--debug`, `/actuator/conditions`, `ApplicationContextRunner`         |

### Startup flow

```mermaid

flowchart TD

    A[@SpringBootApplication] --> B[@EnableAutoConfiguration]

    B --> C[AutoConfigurationImportSelector]

    C --> D[Read AutoConfiguration.imports]

    D --> E[Build candidate list]

    E --> F[Apply exclusions]

    F --> G[Sort by before/after/order]

    G --> H[Evaluate conditions]

    H --> I[Register matching auto-config BeanDefinitions]

    I --> J[Register @Bean definitions]

    J --> K[Create singleton beans later]

    K --> L[Expose beans/proxies]

```

`@SpringBootApplication` включает `@SpringBootConfiguration`, `@ComponentScan` и `@EnableAutoConfiguration`. Для этой темы важна именно `@EnableAutoConfiguration`.

`@EnableAutoConfiguration` подключает `AutoConfigurationImportSelector`. Он не делает обычный component scan. Он читает заранее подготовленные файлы из jar-ов.

В Boot 3/4 auto-config jar содержит файл:

```text

META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports

```

Пример:

```text

com.company.audit.autoconfigure.AuditAutoConfiguration

com.company.audit.autoconfigure.AuditWebAutoConfiguration

```

Каждая строка — кандидат. Кандидат ещё не значит «будет применён». Его должны пропустить conditions.

### Conditions

| Condition                      | Что проверяет                | Когда использовать                        |
| ------------------------------ | ---------------------------- | ----------------------------------------- |
| `@ConditionalOnClass`          | Есть класс в classpath       | Подключена нужная библиотека              |
| `@ConditionalOnMissingClass`   | Нет класса в classpath       | Fallback-ветка                            |
| `@ConditionalOnBean`           | Есть bean в context          | Конфиг поверх существующей инфраструктуры |
| `@ConditionalOnMissingBean`    | Нет bean в context           | Дефолт, который можно заменить            |
| `@ConditionalOnProperty`       | Есть property/значение       | Feature flag / opt-in / opt-out           |
| `@ConditionalOnWebApplication` | Servlet/reactive web context | Web-only конфигурация                     |
| `@ConditionalOnResource`       | Есть resource                | Конфиг при наличии файла                  |
| `@ConditionalOnExpression`     | SpEL expression              | Редко: сложнее дебажить                   |

Минимальная auto-configuration:

```java

package demo.audit.autoconfigure;



import org.springframework.boot.autoconfigure.AutoConfiguration;

import org.springframework.boot.autoconfigure.condition.ConditionalOnClass;

import org.springframework.boot.autoconfigure.condition.ConditionalOnMissingBean;

import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;

import org.springframework.boot.context.properties.EnableConfigurationProperties;

import org.springframework.context.annotation.Bean;



@AutoConfiguration

@ConditionalOnClass(AuditClient.class)

@ConditionalOnProperty(prefix = "demo.audit", name = "enabled", havingValue = "true", matchIfMissing = true)

@EnableConfigurationProperties(AuditProperties.class)

class AuditAutoConfiguration {



    @Bean

    @ConditionalOnMissingBean

    AuditClient auditClient(AuditProperties properties) {

        return new HttpAuditClient(properties.endpoint());

    }

}

```

```java

package demo.audit.autoconfigure;



import org.springframework.boot.context.properties.ConfigurationProperties;



@ConfigurationProperties(prefix = "demo.audit")

record AuditProperties(String endpoint) {

}



interface AuditClient {

    void send(String event);

}



final class HttpAuditClient implements AuditClient {

    private final String endpoint;



    HttpAuditClient(String endpoint) {

        this.endpoint = endpoint;

    }



    @Override

    public void send(String event) {

        System.out.println("send " + event + " to " + endpoint);

    }

}

```

> [!tip] Senior signal

> Хороший starter не заставляет приложение жить по своим правилам. Он даёт дефолты, но отступает при пользовательском bean-е, property или явном exclusion.

### Back-off

Back-off — это поведение auto-configuration, при котором дефолтный bean не создаётся, если приложение уже объявило свой.

Плохо:

```java

package demo.bad;



import org.springframework.boot.autoconfigure.AutoConfiguration;

import org.springframework.context.annotation.Bean;



@AutoConfiguration

class BadPaymentAutoConfiguration {



    @Bean

    PaymentClient paymentClient() {

        return new DefaultPaymentClient();

    }

}



interface PaymentClient {

}



final class DefaultPaymentClient implements PaymentClient {

}

```

Проблема: приложение не может спокойно заменить `PaymentClient`. Будет конфликт bean-ов или неожиданный primary candidate.

Нормально:

```java

package demo.good;



import org.springframework.boot.autoconfigure.AutoConfiguration;

import org.springframework.boot.autoconfigure.condition.ConditionalOnMissingBean;

import org.springframework.context.annotation.Bean;



@AutoConfiguration

class PaymentAutoConfiguration {



    @Bean

    @ConditionalOnMissingBean(PaymentClient.class)

    PaymentClient paymentClient() {

        return new DefaultPaymentClient();

    }

}



interface PaymentClient {

}



final class DefaultPaymentClient implements PaymentClient {

}

```

### Порядок auto-config

| Механизм                           | Что гарантирует                         | Чего не гарантирует                       |
| ---------------------------------- | --------------------------------------- | ----------------------------------------- |
| `@AutoConfiguration(before = ...)` | Конфигурация обработается раньше другой | Bean не обязан создаться раньше           |
| `@AutoConfiguration(after = ...)`  | Конфигурация обработается позже другой  | Bean не обязан создаться позже            |
| `@AutoConfigureOrder`              | Общий order auto-config classes         | Не заменяет dependency graph              |
| Constructor dependency             | Реальный порядок создания зависимостей  | Не управляет порядком conditions          |
| `@DependsOn`                       | Принудительный порядок создания bean-ов | Не должен заменять нормальные зависимости |

Ключ: auto-config ordering — это порядок регистрации bean definitions. Порядок создания объектов определяется dependency graph, scope, lazy-init и lifecycle.

### Optional dependencies и class loading

`@ConditionalOnClass(SomeOptionalType.class)` на class-level обычно безопасен: Spring читает annotation metadata через ASM без загрузки класса.

Но если optional type стоит в сигнатуре `@Bean` метода, JVM может загрузить его раньше, чем condition защитит метод. Поэтому optional-конфигурации лучше изолировать во вложенные static configuration classes.

```java

package demo.optional;



import org.springframework.boot.autoconfigure.AutoConfiguration;

import org.springframework.boot.autoconfigure.condition.ConditionalOnClass;

import org.springframework.context.annotation.Bean;

import org.springframework.context.annotation.Configuration;



@AutoConfiguration

class JsonAutoConfiguration {



    @Configuration(proxyBeanMethods = false)

    @ConditionalOnClass(name = "com.fasterxml.jackson.databind.ObjectMapper")

    static class JacksonPart {



        @Bean

        JsonEncoder jsonEncoder() {

            return new JsonEncoder();

        }

    }

}



final class JsonEncoder {

}

```

### Boot 3 vs Boot 4

| Тема                                      | Boot 3.x                                 | Boot 4.x                                                                |
| ----------------------------------------- | ---------------------------------------- | ----------------------------------------------------------------------- |
| Baseline                                  | Java 17+                                 | Java 21+ обычно рассматривается как целевой baseline для новых проектов |
| Auto-config candidates                    | `AutoConfiguration.imports`              | То же                                                                   |
| Старый `spring.factories` для auto-config | Legacy/совместимость                     | Не полагаться для нового кода                                           |
| Packaging                                 | Большой `spring-boot-autoconfigure`      | Больше модульности auto-config/starter-ов                               |
| Миграционный риск                         | Лишняя auto-config из большого classpath | Нужный starter/module может быть не подключён                           |
| Tests                                     | Обычные test slices/starters             | Больше внимания к matching test starter-ам                              |

> [!warning] Boot 4 trap

> В Boot 4 наличие библиотеки на classpath может быть недостаточным. Нужен starter или auto-configuration module, который содержит саму конфигурацию. Это особенно важно при миграции старых сервисов и внутренних platform BOM-ов.

### Как дебажить auto-config

| Инструмент                  | Что показывает                       | Когда применять                                        |
| --------------------------- | ------------------------------------ | ------------------------------------------------------ |
| `--debug`                   | Conditions Evaluation Report в логах | Быстро понять matched / not matched                    |
| `/actuator/conditions`      | Conditions report через HTTP         | Production/staging diagnostics, если endpoint разрешён |
| `/actuator/beans`           | Какие bean-ы реально есть            | Проверить итоговый context                             |
| `ApplicationContextRunner`  | Изолированный тест auto-config       | Для custom starter-ов                                  |
| `ConditionEvaluationReport` | Programmatic access                  | Редко, для tooling/debug                               |

Пример теста custom auto-config:

```java

package demo.audit.autoconfigure;



import org.junit.jupiter.api.Test;

import org.springframework.boot.autoconfigure.AutoConfigurations;

import org.springframework.boot.test.context.runner.ApplicationContextRunner;



import static org.assertj.core.api.Assertions.assertThat;



class AuditAutoConfigurationTest {

    private final ApplicationContextRunner contextRunner = new ApplicationContextRunner()

            .withConfiguration(AutoConfigurations.of(AuditAutoConfiguration.class));



    @Test

    void createsDefaultAuditClient() {

        contextRunner

                .withPropertyValues("demo.audit.endpoint=http://audit")

                .run(context -> assertThat(context).hasSingleBean(AuditClient.class));

    }



    @Test

    void backsOffWhenUserProvidesBean() {

        contextRunner

                .withBean(AuditClient.class, TestAuditClient::new)

                .run(context -> assertThat(context).hasSingleBean(TestAuditClient.class));

    }



    static final class TestAuditClient implements AuditClient {

        @Override

        public void send(String event) {

        }

    }

}

```

---

## Senior answer (30-60 секунд на собесе)

Spring Boot Autoconfiguration — это механизм, который автоматически регистрирует инфраструктурные bean definitions на основе classpath, properties, типа приложения и уже известных bean definitions.

В production это нужно, чтобы быстро подключать стандартную инфраструктуру — web, datasource, security, actuator, metrics, kafka — без ручной boilerplate-конфигурации, но с возможностью заменить дефолты.

Внутри `@EnableAutoConfiguration` через `AutoConfigurationImportSelector` читает `AutoConfiguration.imports`, сортирует кандидатов, применяет exclusions и conditions, затем регистрирует подходящие `@Configuration`/`@Bean` definitions. Реальные объекты создаются позже через [[06_Spring_Enterprise/Spring Bean Lifecycle|Spring Bean Lifecycle]].

Ломается на неожиданных транзитивных dependencies, неправильных `@ConditionalOnMissingBean`, неверном порядке auto-config, optional class loading, слишком агрессивных custom starter-ах и миграциях Boot 3 → Boot 4. Trade-off: меньше ручного кода и единые convention defaults, но больше неявного поведения. Не стоит использовать auto-configuration для доменной логики и business rules; это слой infrastructure defaults.

---

## Production case

Симптом: после подключения внутреннего `company-observability-starter` у части сервисов начали падать интеграционные тесты и staging startup. Ошибка была не в observability: внезапно появился второй `ObjectMapper`, а JSON в API стал сериализоваться иначе. В одном сервисе даты ушли из ISO-формата в timestamp.

Гипотезы:

- обновился Jackson;

- сломался `spring.jackson.*` binding;

- один из сервисов переопределил `ObjectMapper`;

- test slice поднял не тот context;

- новый starter принёс лишнюю auto-configuration.

Проверяли так:

```bash

./gradlew test --debug

```

```bash

java -jar app.jar --debug

```

И на staging:

```bash

curl http://localhost:8080/actuator/conditions

curl http://localhost:8080/actuator/beans

```

В conditions report увидели, что сработала внутренняя `CompanyJacksonAutoConfiguration`. В `/actuator/beans` было два mapper-related bean-а, один из них пришёл из нового starter-а.

Root cause: starter был написан агрессивно.

```java

package demo.company.bad;



import com.fasterxml.jackson.databind.ObjectMapper;

import org.springframework.boot.autoconfigure.AutoConfiguration;

import org.springframework.context.annotation.Bean;



@AutoConfiguration

class CompanyJacksonAutoConfiguration {



    @Bean

    ObjectMapper objectMapper() {

        return new ObjectMapper();

    }

}

```

Проблемы:

- не было `@ConditionalOnClass(ObjectMapper.class)`;

- не было `@ConditionalOnMissingBean(ObjectMapper.class)`;

- starter создавал infrastructure bean слишком общего типа;

- конфигурация включалась во всех сервисах, хотя нужна была только для internal audit client;

- не было тестов через `ApplicationContextRunner`.

Фикс:

```java

package demo.company.good;



import com.fasterxml.jackson.databind.ObjectMapper;

import org.springframework.boot.autoconfigure.AutoConfiguration;

import org.springframework.boot.autoconfigure.condition.ConditionalOnBean;

import org.springframework.boot.autoconfigure.condition.ConditionalOnClass;

import org.springframework.boot.autoconfigure.condition.ConditionalOnMissingBean;

import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;

import org.springframework.context.annotation.Bean;



@AutoConfiguration

@ConditionalOnClass(ObjectMapper.class)

@ConditionalOnProperty(prefix = "company.audit", name = "enabled", havingValue = "true", matchIfMissing = true)

class CompanyAuditAutoConfiguration {



    @Bean

    @ConditionalOnMissingBean

    CompanyAuditClient companyAuditClient(ObjectMapper objectMapper) {

        return new CompanyAuditClient(objectMapper);

    }



    @Bean

    @ConditionalOnBean(CompanyAuditClient.class)

    CompanyAuditReporter companyAuditReporter(CompanyAuditClient client) {

        return new CompanyAuditReporter(client);

    }

}



final class CompanyAuditClient {

    CompanyAuditClient(ObjectMapper objectMapper) {

    }

}



final class CompanyAuditReporter {

    CompanyAuditReporter(CompanyAuditClient client) {

    }

}

```

Что изменили в процессе:

- запретили starter-ам создавать bean-ы слишком общих типов без back-off;

- каждый custom starter получил `ApplicationContextRunner` tests;

- добавили contract: любой starter обязан иметь opt-out property;

- в CI стали запускать minimal-context test для сервисов с platform starters;

- в release checklist добавили проверку `/actuator/conditions` на staging.

---

## Что упускают на Middle, но обязаны знать на Senior

1. Auto-configuration — это регистрация bean definitions, а не мгновенное создание объектов. Поэтому порядок auto-config и порядок instantiation — разные вещи.

2. `@ConditionalOnMissingBean` зависит от того, какие definitions уже обработаны. Неправильный порядок auto-config classes может дать неожиданный match.

3. Good starter должен back off. Если пользователь объявил свой bean, starter обязан отступить, иначе он становится invasive infrastructure.

4. `@ConditionalOnClass` безопаснее держать на class-level или во вложенной static config. Optional type в сигнатуре `@Bean` метода может вызвать class loading раньше condition.

5. `@AutoConfigureAfter` не означает «мой bean создастся после». Это только порядок обработки auto-config classes.

6. Диагностика auto-config — это не гадание. Senior обязан знать `--debug`, `/actuator/conditions`, `/actuator/beans`, `ApplicationContextRunner`.

7. Boot 4 усиливает модульность. При миграции может оказаться, что библиотека есть, а auto-configuration module/starter больше не подтянулся автоматически.

8. Starter и auto-configuration — разные сущности. Starter может быть просто набором dependencies, а auto-configuration — код, который регистрирует bean definitions.

9. Auto-config не должен содержать бизнес-логику. Он должен подключать инфраструктуру, адаптеры, clients, metrics, health indicators, properties.

10. Test slices (`@WebMvcTest`, `@DataJpaTest`) поднимают не весь context. Поэтому «в тесте auto-config не сработала» не всегда значит, что она не сработает в приложении.

---

## Типичные ошибки и антипаттерны

### Агрессивный starter без back-off

```java

package demo.badstarter;



import org.springframework.boot.autoconfigure.AutoConfiguration;

import org.springframework.context.annotation.Bean;



@AutoConfiguration

class BadCacheAutoConfiguration {



    @Bean

    CacheClient cacheClient() {

        return new RedisCacheClient();

    }

}



interface CacheClient {

}



final class RedisCacheClient implements CacheClient {

}

```

Почему ломается: сервис не может заменить `CacheClient`, а starter начинает диктовать инфраструктуру.

Нормально:

```java

package demo.goodstarter;



import org.springframework.boot.autoconfigure.AutoConfiguration;

import org.springframework.boot.autoconfigure.condition.ConditionalOnMissingBean;

import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;

import org.springframework.context.annotation.Bean;



@AutoConfiguration

@ConditionalOnProperty(prefix = "company.cache", name = "enabled", havingValue = "true", matchIfMissing = true)

class CacheAutoConfiguration {



    @Bean

    @ConditionalOnMissingBean(CacheClient.class)

    CacheClient cacheClient() {

        return new RedisCacheClient();

    }

}



interface CacheClient {

}



final class RedisCacheClient implements CacheClient {

}

```

### Неправильный condition на property

```java

package demo.badproperty;



import org.springframework.boot.autoconfigure.AutoConfiguration;

import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;



@AutoConfiguration

@ConditionalOnProperty(prefix = "feature.audit", name = "enabled")

class AuditAutoConfiguration {

}

```

Почему ломается: без `havingValue` и понятного `matchIfMissing` команда может не понимать, что считается enabled. Для starter-а лучше явно описывать семантику.

```java

package demo.goodproperty;



import org.springframework.boot.autoconfigure.AutoConfiguration;

import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;



@AutoConfiguration

@ConditionalOnProperty(prefix = "feature.audit", name = "enabled", havingValue = "true", matchIfMissing = false)

class AuditAutoConfiguration {

}

```

### Сканирование компонентов внутри auto-configuration

```java

package demo.badscan;



import org.springframework.boot.autoconfigure.AutoConfiguration;

import org.springframework.context.annotation.ComponentScan;



@AutoConfiguration

@ComponentScan("demo.company")

class BadCompanyAutoConfiguration {

}

```

Почему ломается: starter внезапно начинает подтягивать слишком много классов. Auto-configuration должна импортировать конкретные configuration classes, а не сканировать пол-мира.

```java

package demo.goodimport;



import org.springframework.boot.autoconfigure.AutoConfiguration;

import org.springframework.context.annotation.Import;



@AutoConfiguration

@Import({CompanyMetricsConfiguration.class, CompanyHealthConfiguration.class})

class CompanyAutoConfiguration {

}



class CompanyMetricsConfiguration {

}



class CompanyHealthConfiguration {

}

```

### Optional dependency в сигнатуре `@Bean`

```java

package demo.badoptional;



import com.fasterxml.jackson.databind.ObjectMapper;

import org.springframework.boot.autoconfigure.AutoConfiguration;

import org.springframework.boot.autoconfigure.condition.ConditionalOnClass;

import org.springframework.context.annotation.Bean;



@AutoConfiguration

class BadJsonAutoConfiguration {



    @Bean

    @ConditionalOnClass(ObjectMapper.class)

    JsonCodec jsonCodec(ObjectMapper objectMapper) {

        return new JsonCodec(objectMapper);

    }

}



final class JsonCodec {

    JsonCodec(ObjectMapper objectMapper) {

    }

}

```

Почему ломается: optional class может быть загружен до того, как condition защитит метод. Надёжнее изолировать optional-часть во вложенной config.

### Использование auto-config для бизнес-правил

```java

package demo.baddomain;



import org.springframework.boot.autoconfigure.AutoConfiguration;

import org.springframework.context.annotation.Bean;



@AutoConfiguration

class DiscountAutoConfiguration {



    @Bean

    DiscountPolicy discountPolicy() {

        return new BlackFridayDiscountPolicy();

    }

}



interface DiscountPolicy {

}



final class BlackFridayDiscountPolicy implements DiscountPolicy {

}

```

Почему ломается: бизнес-логика становится неявной и зависит от classpath. Через полгода команда не понимает, почему политика скидок изменилась после подключения starter-а.

Правило: auto-config — для infrastructure defaults, не для доменных решений.

---

## Практика руками

1. Сделай custom starter `demo-audit-spring-boot-starter` с `AuditAutoConfiguration`, `AuditProperties`, `AuditClient`. Проверка: приложение получает `AuditClient` без ручного `@Bean`.

2. Добавь back-off test через `ApplicationContextRunner`. Проверка: если пользователь передал свой `AuditClient`, дефолтный не создаётся.

3. Добавь `@ConditionalOnProperty`. Проверка: `demo.audit.enabled=false` полностью выключает auto-config.

4. Добавь `@ConditionalOnClass` и протестируй отсутствие класса через `FilteredClassLoader`. Проверка: context стартует без optional dependency.

5. Включи Actuator и сравни `/actuator/conditions` до и после добавления starter-а. Проверка: видишь matched и not matched conditions.

6. Сломай starter намеренно: убери `@ConditionalOnMissingBean`. Проверка: получи conflict или два bean-а, затем исправь.

7. Проверь порядок auto-config. Сделай две auto-config classes, одну `after` другой. Проверка: conditions report показывает порядок обработки, но порядок создания bean-ов определяется dependencies.

8. Сделай Boot 3 → Boot 4 migration sandbox. Проверка: найди, какие starter-ы/auto-config modules нужно подключить явно.

---

## Interview questions

### Базовые 7 вопросов

1. Что такое Spring Boot Autoconfiguration и чем она отличается от component scan?

2. Как `@SpringBootApplication` связан с `@EnableAutoConfiguration`?

3. Откуда Boot берёт список auto-configuration classes в Boot 3/4?

4. Что такое back-off и зачем нужен `@ConditionalOnMissingBean`?

5. Чем порядок auto-config classes отличается от порядка создания bean-ов?

6. Как дебажить, почему auto-config сработала или не сработала?

7. Как правильно протестировать custom auto-configuration?

### 50 follow-up вопросов по теме

1. Почему starter и auto-configuration — не одно и то же?

2. Может ли starter вообще не содержать Java-кода?

3. Что делает `AutoConfigurationImportSelector`?

4. Почему auto-configuration не ищется обычным `@ComponentScan`?

5. Где лежит список auto-config candidates в Boot 3.x?

6. Почему `spring.factories` не стоит использовать для нового auto-config кода?

7. Что произойдёт, если auto-configuration class попадёт под component scan?

8. Почему auto-config classes должны жить в отдельном package namespace?

9. Чем `@AutoConfiguration` отличается от обычной `@Configuration`?

10. Зачем в auto-config часто ставят `proxyBeanMethods = false`?

11. Когда `@ConditionalOnClass` лучше писать через `name`, а не через `Class`?

12. Почему optional dependency в return type `@Bean` метода опасна?

13. Как изолировать optional dependency во вложенной static config?

14. Что именно проверяет `@ConditionalOnMissingBean` — instance или definition?

15. Почему порядок обработки auto-config влияет на `@ConditionalOnMissingBean`?

16. Чем `@ConditionalOnBean` опасен в early auto-config?

17. Почему `@ConditionalOnBean` и `@ConditionalOnMissingBean` обычно лучше использовать в auto-config, а не в user config?

18. Что такое `search` strategy у bean conditions?

19. Когда `@ConditionalOnSingleCandidate` лучше, чем `@ConditionalOnBean`?

20. Почему `@ConditionalOnProperty(matchIfMissing = true)` может быть опасным дефолтом?

21. Как сделать feature opt-in, а не opt-out?

22. Почему `@ConditionalOnExpression` редко любят в production?

23. Как исключить конкретную auto-configuration class?

24. Чем exclusion через annotation отличается от exclusion через property?

25. Как проверить conditions report без Actuator?

26. Чем `/actuator/conditions` отличается от `/actuator/beans`?

27. Почему `/actuator/conditions` нельзя бездумно открывать наружу?

28. Как `ApplicationContextRunner` помогает тестировать starter?

29. Как проверить, что user bean переопределяет default bean?

30. Как проверить, что auto-config не сработает без нужного класса?

31. Зачем нужен `FilteredClassLoader` в тестах auto-config?

32. Почему test slice может не поднять твою auto-config?

33. Как auto-config связана с `@ConfigurationProperties`?

34. Почему properties class надо регистрировать через `@EnableConfigurationProperties` или scanning?

35. Что будет, если property prefix выбран слишком общий?

36. Почему внутренние company starters должны иметь namespace properties?

37. Когда starter должен создавать `HealthIndicator`?

38. Когда starter должен создавать metrics binders?

39. Почему auto-config не должна создавать `ObjectMapper` без back-off?

40. Почему auto-config не должна создавать `TaskExecutor` слишком общего имени?

41. Как name conflict bean-а отличается от type conflict?

42. Когда нужен `@Primary`, а когда он маскирует плохую auto-config?

43. Почему `@AutoConfigureAfter` не гарантирует порядок создания bean instance?

44. Когда использовать `@DependsOn`, а когда лучше constructor dependency?

45. Как auto-config связана с [[06_Spring_Enterprise/Spring Bean Lifecycle|Spring Bean Lifecycle]]?

46. Как auto-config связана с [[06_Spring_Enterprise/Spring AOP|Spring AOP]]?

47. Как auto-config может случайно включить security и сломать endpoints?

48. Как миграция Boot 3 → Boot 4 может сломать привычную auto-config?

49. Что такое classic starters/autoconfigure в контексте миграции Boot 4?

50. Как бы ты спроектировал internal company starter, чтобы он не ломал 100 сервисов?

### Вопросы с подвохом

| Вопрос | На чём ловят |
|---|---|
| `@AutoConfigureAfter(DataSourceAutoConfiguration.class)` значит, что мой bean создастся после `DataSource`? | Нет, это порядок обработки config classes |
| Если класс есть на classpath, auto-config точно сработает? | Нет, нужны conditions, properties, missing beans, web type и exclusions |
| Если я объявил свой bean, Boot всегда отступит? | Только если auto-config написана с back-off |
| Почему в Boot 4 raw dependency может не включить feature? | Auto-config стала более модульной; нужен starter/module |
| Почему `@WebMvcTest` не видит мой bean из starter-а? | Test slice режет context и auto-config набор |

---

## Шпаргалка на 30 секунд

- Auto-config = candidates из `AutoConfiguration.imports` + conditions + registration of bean definitions.

- `@SpringBootApplication` → `@EnableAutoConfiguration` → `AutoConfigurationImportSelector`.

- Good starter: `@ConditionalOnClass`, `@ConditionalOnProperty`, `@ConditionalOnMissingBean`, isolated optional configs, tests.

- Back-off обязателен: user bean должен побеждать default.

- Ordering auto-config ≠ ordering bean creation.

- Debug: `--debug`, `/actuator/conditions`, `/actuator/beans`, `ApplicationContextRunner`.

- Boot 4: больше модульности; при миграции может понадобиться explicit starter/module.

---

## Что почитать дальше

### Официальные источники

1. [Spring Boot Reference — Auto-configuration](https://docs.spring.io/spring-boot/reference/using/auto-configuration.html) — базовая модель: как Boot включает auto-config и как её отключать.

2. [Spring Boot Reference — Creating Your Own Auto-configuration](https://docs.spring.io/spring-boot/reference/features/developing-auto-configuration.html) — главный источник для custom starter-ов: `AutoConfiguration.imports`, conditions, ordering, testing.

3. [Spring Boot Actuator — Conditions endpoint](https://docs.spring.io/spring-boot/api/rest/actuator/conditions.html) — как читать conditions report через Actuator.

4. [Spring Blog — Modularizing Spring Boot](https://spring.io/blog/2025/10/28/modularizing-spring-boot) — зачем Boot 4 разделяет auto-config на более мелкие модули.

### Русскоязычные материалы

5. [Хабр — Как работает Spring Boot Auto-Configuration](https://habr.com/ru/articles/487980/) — хороший русский разбор механики `@EnableAutoConfiguration`, conditions и поиска auto-config классов. Материал старый, но полезен для идеи; детали по Boot 3/4 сверять с официальной документацией.

6. [Хабр — Spring Boot 4. Новые модули. Зачем?](https://habr.com/ru/companies/spring_aio/articles/968898/) — полезно для понимания, почему в Boot 4 меняется packaging auto-config и starter-ов.

### Видео

7. [YouTube — It’s a Kind of Magic: Under the Covers of Spring Boot](https://www.youtube.com/watch?v=jDchAEHIht0) — глубокий доклад про то, что происходит «под капотом» Boot, хорошо ложится после этой заметки.

8. [YouTube — Spring Boot 4 Modularization Explained: What you need to know](https://www.youtube.com/watch?v=kTLuhE7_jGU) — практический разбор миграционного риска Boot 4: dependency есть, auto-config module может отсутствовать.

9. [YouTube — Bootiful Spring Boot by Josh Long](https://www.youtube.com/watch?v=KwXMAtldEz0) — не только про auto-config, но хорошо показывает философию Boot и актуальный контекст Spring 2025+.

10. [Baeldung — Create a Custom Auto-Configuration with Spring Boot](https://www.baeldung.com/spring-boot-custom-auto-configuration) — практический tutorial; использовать как вспомогательный пример, не как источник истины.

---

## Недостающие смежные темы

- [[06_Spring_Enterprise/Spring Bean Lifecycle|Spring Bean Lifecycle]] — чтобы понимать, что auto-config регистрирует definitions, а реальные объекты создаются позже.

- [[06_Spring_Enterprise/Spring AOP|Spring AOP]] — многие auto-configured features подключают proxy/interceptor infrastructure.

- [[06_Spring_Enterprise/Spring Testing Strategy|Spring Testing Strategy]] — для `ApplicationContextRunner`, test slices, context caching и проверки custom starter-ов.

- [[06_Spring_Enterprise/Spring Transactions|Spring Transactions]] — `DataSourceAutoConfiguration`, transaction manager и back-off часто всплывают рядом.

- [[06_Spring_Enterprise/Testcontainers|Testcontainers]] — нужен для проверки auto-config с настоящими внешними зависимостями.

- [[12_Observability_Production/Observability Master Map|Observability Master Map]] — Actuator, metrics, health indicators и conditions report относятся к production diagnostics.

- [[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]] — auto-config Actuator endpoints часто завязаны на readiness/liveness.

- [[03_Java_Core/Java 21 to Java 25|Java 21 to Java 25]] — важно для Boot 4 migration и baseline новых сервисов.
