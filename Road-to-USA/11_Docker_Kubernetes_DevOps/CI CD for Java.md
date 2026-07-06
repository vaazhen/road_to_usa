---
type: skill
area: Platform
level: senior
status: repeat
current_score: 4
target_score: 4
priority: P1
review: 2026-07-03
tags:
  - senior
  - java-backend
  - platform
related:
---

related:

  - "[[06_Spring_Enterprise/Spring Testing Strategy|Spring Testing Strategy]]"

  - "[[06_Spring_Enterprise/Testcontainers|Testcontainers]]"

  - "[[07_Databases/Flyway Liquibase|Flyway Liquibase]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]]"

  - "[[12_Observability_Production/Observability Master Map|Observability Master Map]]"

  - "[[08_Integration_Kafka_Redis/Circuit Breaker Retry Timeout Backoff|Circuit Breaker Retry Timeout Backoff]]"

  - "[[06_Spring_Enterprise/Spring Boot Autoconfiguration|Spring Boot Autoconfiguration]]"

---

# CI CD for Java

## TL;DR

CI/CD для Java — это не «запустить Maven в GitHub Actions». Это управляемый путь артефакта от commit до production: build → test → scan → package → publish → deploy → verify → rollback.

Senior должен уметь объяснить, где именно ставятся quality gates, как гарантируется воспроизводимость сборки, почему deploy не равен release, как не сломать миграциями базу и как откатиться, если версия уже пошла в traffic.

Версия в этой заметке: Java 21-25, Spring Boot 3.x/4.x, Maven/Gradle, Docker/OCI, Kubernetes, GitHub Actions/GitLab CI/Jenkins, Argo CD/GitOps, Testcontainers, Flyway/Liquibase, SBOM/SCA/SAST, observability-driven deployments.

---

## Mental model

Представь аэропорт для релиза.

Commit — это пассажир с багажом. CI — это контроль: паспорт, билет, багаж, безопасность, вес, запретные предметы. Если пассажир не прошёл контроль, он не попадает на рейс. Artifact repository/container registry — это зона посадки: туда попадают только проверенные пассажиры с boarding pass.

CD — это уже не проверка пассажира, а управление рейсом: какой самолёт, какая полоса, сколько пассажиров посадить сразу, можно ли развернуть самолёт назад, что делать при грозе, кто смотрит на радар после взлёта. Production deploy без мониторинга — это самолёт без диспетчера.

Где метафора ломается так же, как реальный CI/CD:

- если ты пересобираешь artifact между staging и prod, это как поменять пассажира после контроля — provenance потерян;

- если деплой и релиз склеены, это как сразу выпускать всех пассажиров в город без паспортного контроля на месте;

- если миграция базы необратима, это как закрыть старый терминал до проверки нового;

- если secrets лежат в репозитории, это как печатать ключи от аэропорта на посадочном талоне;

- если pipeline зелёный, но нет smoke/metrics после deploy, это значит, что самолёт взлетел, но никто не проверяет, долетел ли он.

> [!danger] Главное правило

> CI доказывает, что artifact можно выпускать. CD доказывает, что конкретный artifact безопасно доведён до среды и реально работает после выката.

---

## Как это работает внутри

CI/CD pipeline для Java лучше держать как цепочку ownership, а не как набор job-ов.

```mermaid

flowchart LR

  A[Commit PR] --> B[Compile unit tests]

  B --> C[Static analysis SAST SCA]

  C --> D[Integration tests Testcontainers]

  D --> E[Package JAR]

  E --> F[Build OCI image]

  F --> G[SBOM provenance signing]

  G --> H[Publish artifact registry]

  H --> I[Deploy staging]

  I --> J[Smoke contract migration checks]

  J --> K[Promote same artifact]

  K --> L[Deploy production]

  L --> M[Canary blue green rolling]

  M --> N[Metrics logs traces rollback]

```

### Базовые слои pipeline

| Слой           | Цель                                    | Senior-вопрос                                         |
| -------------- | --------------------------------------- | ----------------------------------------------------- |
| Source control | PR, branch protection, code review      | Кто может изменить pipeline и bypass-нуть проверки?   |
| Build          | Компиляция, unit tests, packaging       | Воспроизводим ли artifact из commit SHA?              |
| Verification   | Static analysis, tests, dependency scan | Где gates, которые реально блокируют release?         |
| Artifact       | JAR/image/chart/SBOM/provenance         | Один и тот же artifact идёт в staging и prod?         |
| Deployment     | Rolling/canary/blue-green/GitOps        | Как остановить rollout при деградации?                |
| Release        | Feature flags, traffic split            | Можно ли выключить фичу без redeploy?                 |
| Operations     | Metrics/logs/traces/rollback            | Кто видит ошибку первым: мониторинг или пользователь? |

### CI: что должно быть до merge

На PR обычно гоняются быстрые проверки. Цель — дать feedback за минуты, а не за час.

Минимальный Java CI:

1. Checkout code.

2. Setup JDK exact version.

3. Restore Maven/Gradle cache.

4. Compile.

5. Unit tests.

6. Static analysis.

7. Formatting/checkstyle.

8. Dependency vulnerability scan.

9. Optional lightweight integration tests.

10. Publish test reports.

Пример GitHub Actions для Maven:

```yaml

name: ci

on:

  pull_request:

  push:

    branches: [main]

jobs:

  build:

    runs-on: ubuntu-latest

    permissions:

      contents: read

    steps:

      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4

        with:

          distribution: temurin

          java-version: '21'

          cache: maven

      - run: ./mvnw -B -ntp verify

```

> [!tip] Senior-позиция

> PR pipeline должен быть быстрым и блокирующим. Nightly pipeline может быть длинным. Release pipeline должен быть строгим и аудируемым.

### Maven и Gradle в CI

Maven и Gradle решают одну задачу, но Senior должен понимать их разные failure modes.

| Инструмент     | Сильная сторона                 | Риск в CI                                | Что проверять                                       |
| -------------- | ------------------------------- | ---------------------------------------- | --------------------------------------------------- |
| Maven          | Предсказуемый lifecycle         | Медленные builds, flaky plugins          | `./mvnw -B -ntp verify`                             |
| Gradle         | Build cache, incremental builds | Неправильный cache может скрыть проблему | `./gradlew clean build --scan` или controlled cache |
| Maven Wrapper  | Одинаковая версия Maven         | Wrapper jar/scripts должны быть trusted  | commit wrapper files                                |
| Gradle Wrapper | Одинаковая версия Gradle        | Подмена wrapper distribution             | wrapper validation                                  |

Maven lifecycle важно помнить не по списку фаз, а по границам:

| Фаза       | Что означает для CI                            |
| ---------- | ---------------------------------------------- |
| `validate` | Проект структурно корректен                    |
| `compile`  | Main code компилируется                        |
| `test`     | Unit tests прошли                              |
| `package`  | Собран JAR/WAR                                 |
| `verify`   | Integration checks и verification gates прошли |
| `install`  | Artifact положен в local repo runner-а         |
| `deploy`   | Artifact опубликован в remote repository       |

Для CI чаще всего нужен `verify`, а не только `package`. `package` может собрать JAR при упавших integration checks, если они привязаны к `verify`.

### Test pyramid для Java pipeline

| Уровень     | Где запускать                            | Инструменты                               | Gate                           |
| ----------- | ---------------------------------------- | ----------------------------------------- | ------------------------------ |
| Unit        | Каждый PR                                | JUnit, AssertJ, Mockito                   | Блокирует merge                |
| Slice       | Каждый PR или changed modules            | `@WebMvcTest`, `@DataJpaTest`             | Блокирует merge                |
| Integration | PR для backend changes, main обязательно | Testcontainers, `@SpringBootTest`         | Блокирует release              |
| Contract    | PR/main для API/events                   | Pact, Spring Cloud Contract, schema tests | Блокирует несовместимый deploy |
| Smoke       | После deploy                             | REST checks, synthetic transactions       | Блокирует promotion            |
| Performance | Nightly/pre-release                      | k6, Gatling, JFR, database metrics        | Блокирует major release        |

Связка с [[06_Spring_Enterprise/Spring Testing Strategy|Spring Testing Strategy]]: CI должен не просто «запустить все тесты», а выбрать правильные gates для правильной стадии.

### Artifact: JAR, Docker image, SBOM, provenance

Senior-подход: build once, promote same artifact.

Плохо:

1. В staging собрать image `app:staging`.

2. В prod пересобрать image `app:prod`.

3. Надеяться, что это тот же код.

Хорошо:

1. Собрать image из commit SHA.

2. Просканировать.

3. Подписать/аттестовать.

4. Прогнать staging.

5. Продвинуть тот же digest в production.

| Artifact             | Что хранить              | Почему                                    |
| -------------------- | ------------------------ | ----------------------------------------- |
| JAR                  | Maven repository         | Для library/service artifact traceability |
| OCI image            | Container registry       | Для Kubernetes deploy                     |
| Helm chart/manifests | Git или registry         | Для декларативного deploy                 |
| SBOM                 | CycloneDX/SPDX           | Для аудита зависимостей                   |
| Provenance           | SLSA/in-toto attestation | Для доказательства происхождения artifact |
| Test reports         | CI artifacts             | Для расследования flaky/failure           |

Spring Boot может собирать OCI image через Cloud Native Buildpacks:

```bash

./mvnw spring-boot:build-image -Dspring-boot.build-image.imageName=registry.example.com/payments:${GIT_SHA}

```

### Security gates

| Gate           | Что ловит                   | Где ставить         | Типичная ошибка                      |
| -------------- | --------------------------- | ------------------- | ------------------------------------ |
| SAST           | Уязвимые паттерны в коде    | PR/main             | Блокировать всё без triage-процесса  |
| SCA            | CVE в зависимостях          | PR/main/release     | Не учитывать transitive dependencies |
| Secret scan    | Ключи/токены в repo         | Pre-commit/PR       | Сканировать только main              |
| Container scan | CVE в base image            | Image build/release | Игнорировать OS packages             |
| IaC scan       | Ошибки в Terraform/K8s YAML | PR                  | Проверять только app code            |
| SBOM           | Инвентаризация компонентов  | Release             | Генерировать, но нигде не хранить    |
| Provenance     | Кто и как собрал artifact   | Release             | Пересобирать перед prod              |
| Signing        | Целостность artifact        | Release/promotion   | Проверять подпись только вручную     |

> [!warning] Security nuance

> SCA не равен security. Он находит известные уязвимости в зависимостях. Он не доказывает, что код безопасен, и не заменяет threat modeling, SAST, DAST, ручной review и runtime controls.

### CD: deploy strategy vs release strategy

Deploy — это доставка версии в среду. Release — это включение поведения для пользователей.

| Стратегия      | Как работает                                         | Где хороша               | Риск                             |
| -------------- | ---------------------------------------------------- | ------------------------ | -------------------------------- |
| Rolling update | Постепенно заменяет pods                             | Stateless services       | Некоторое время живут две версии |
| Blue-green     | Новая версия отдельно, потом switch traffic          | Быстрый rollback         | Дороже по ресурсам               |
| Canary         | Малый процент traffic на новую версию                | High-risk changes        | Нужны метрики и routing          |
| Feature flags  | Код уже deployed, фича выключена                     | Product experiments      | Флаги становятся technical debt  |
| Shadow traffic | Копия traffic в новую версию без ответа пользователю | Проверка read path/model | Нельзя shadow-ить side effects   |

Kubernetes rolling update по умолчанию может держать старые и новые Pods одновременно. Это значит, что API, schema и event contracts должны быть совместимы в обе стороны на время rollout.

### GitOps flow

```mermaid

flowchart TD

  A[App repo commit] --> B[CI build test scan image]

  B --> C[Push image by digest]

  C --> D[Update env repo image digest]

  D --> E[Argo CD detects desired state]

  E --> F[Sync Kubernetes manifests]

  F --> G[Health checks smoke metrics]

  G --> H{Healthy?}

  H -->|yes| I[Promote or keep]

  H -->|no| J[Rollback previous desired state]

```

GitOps меняет ownership: CI не должен напрямую `kubectl apply` в production без контроля. CI публикует artifact и меняет desired state, а cluster controller приводит реальность к desired state.

### Database migrations в CI/CD

Миграции — частая причина, почему «зелёный deploy» превращается в incident.

Senior правило: database changes должны быть backward/forward compatible на время rolling deploy.

Expand → migrate → contract:

1. Expand: добавить nullable column/table/index без ломания старой версии.

2. Deploy app version, которая умеет работать со старой и новой схемой.

3. Backfill data отдельно, батчами.

4. Switch reads/writes.

5. Contract: удалить старую column/table только после того, как старая app version невозможна в production.

| Change                                | Безопасность                             | Комментарий                                   |
| ------------------------------------- | ---------------------------------------- | --------------------------------------------- |
| Add nullable column                   | Обычно safe                              | Не ломает старую версию                       |
| Add column with default on huge table | Риск lock/rewrite зависит от СУБД/версии | Проверять на staging с production-like volume |
| Rename column                         | Unsafe                                   | Старый код сломается                          |
| Drop column                           | Unsafe                                   | Только после contract phase                   |
| Create index concurrently             | Лучше для PostgreSQL production          | Дольше, но меньше blocking                    |
| Backfill millions rows                | Только батчами                           | Нужны throttling и monitoring                 |

Связка с [[07_Databases/Flyway Liquibase|Flyway Liquibase]], [[07_Databases/Transaction Isolation|Transaction Isolation]], [[07_Databases/Locks and Deadlocks in DB|Locks and Deadlocks in DB]], [[07_Databases/Partitioning|Partitioning]].

---

## Senior answer (30-60 секунд на собесе)

CI/CD для Java — это pipeline, который превращает commit в проверенный, воспроизводимый и безопасно развернутый artifact. CI отвечает за build, tests, static/security checks и публикацию artifact. CD отвечает за delivery в среду, deploy strategy, smoke checks, observability и rollback.

В production это нужно, чтобы уменьшить lead time и deployment risk: каждая версия проходит одинаковые gates, собирается один раз, получает traceability через commit SHA/image digest/SBOM/provenance и выкатывается контролируемо.

Под капотом Java pipeline обычно делает `mvn verify` или `gradle build`, гоняет unit/slice/integration/contract tests, собирает JAR и OCI image, сканирует зависимости и image, публикует artifact, затем deploy-ит через Kubernetes/GitOps и проверяет health/smoke/SLO metrics.

Ломается на flaky tests, пересборке artifact между staging/prod, небезопасных миграциях, секретах в CI, mutable tags вроде `latest`, деплое без smoke checks, отсутствии rollback plan и слишком медленных pipelines.

Trade-off: чем больше gates, тем выше confidence, но тем медленнее feedback. Поэтому быстрые проверки идут на PR, тяжёлые — на main/nightly/release. Не надо тащить full E2E/performance/security suite на каждый маленький PR, если это убивает скорость команды и порождает bypass-культуру.

---

## Production case

Симптом: после успешного merge и зелёного pipeline новая версия payment-service ушла в production и через 7 минут начались 500 ошибки на `/payments/confirm`. Rolling update не остановился, потому что readiness endpoint был зелёный. Rollback через previous image помог только частично: часть новых pods уже успела применить миграцию, старый код начал падать на несовместимой схеме.

Гипотезы:

- баг в бизнес-логике confirm;

- некорректный secret в prod;

- несовместимость Java version/base image;

- database migration broke backward compatibility;

- readiness probe проверяет не то.

Проверяли:

- сравнили image digest в staging и prod;

- посмотрели Flyway history;

- подняли logs с correlation id;

- открыли PostgreSQL errors;

- проверили deployment events и readiness transitions;

- запустили smoke test против rollback version на новой schema в staging clone.

Root cause: миграция переименовала колонку `payment_status` в `status`. Новая версия работала, старая — нет. Во время rolling update часть старых pods ещё обрабатывала traffic и падала. Readiness endpoint проверял только `/actuator/health`, но не критичный write path. Pipeline собирал и тестировал новую версию только на финальной схеме, а backward compatibility test отсутствовал.

Плохая миграция:

```sql

ALTER TABLE payments RENAME COLUMN payment_status TO status;

```

Фикс:

1. Вернули совместимую схему.

2. Сделали expand migration: добавить `status`, не удаляя `payment_status`.

3. Новая версия пишет в обе колонки или пишет в новую и синхронизирует старую через controlled migration.

4. Backfill вынесли в отдельный job.

5. Contract migration на удаление старой колонки запланировали через отдельный релиз.

6. Добавили smoke test на `/payments/confirm` после deploy.

7. Добавили compatibility test: old app against new schema и new app against old schema там, где это важно.

8. Для deployment добавили canary с метриками `http.server.requests{uri=/payments/confirm,status=5xx}` и automatic rollback.

Проверочный Java smoke test:

```java

package demo;



import java.net.URI;

import java.net.http.HttpClient;

import java.net.http.HttpRequest;

import java.net.http.HttpResponse;



public class SmokeCheck {

    public static void main(String[] args) throws Exception {

        String baseUrl = System.getenv().getOrDefault("BASE_URL", "http://localhost:8080");

        HttpClient client = HttpClient.newHttpClient();

        HttpRequest request = HttpRequest.newBuilder()

                .uri(URI.create(baseUrl + "/actuator/health/readiness"))

                .GET()

                .build();

        HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());

        if (response.statusCode() != 200) {

            throw new IllegalStateException("Readiness failed: " + response.statusCode() + " " + response.body());

        }

    }

}

```

Как предотвратили повтор:

- запретили destructive migrations в одном релизе с application change;

- ввели expand/migrate/contract checklist;

- добавили smoke tests как CD gate;

- deployment strategy сменили с blind rolling на canary для payment path;

- image promotion перевели на digest, не tag;

- добавили dashboard release health: error rate, latency p95/p99, DB locks, Kafka lag, JVM memory, restart count;

- rollback playbook положили рядом с pipeline definition.

> [!success] Senior takeaway

> Pipeline был зелёный, но release был небезопасный. CI проверял код, но CD не проверял совместимость версии со схемой, traffic и rollback reality.

---

## Что упускают на Middle, но обязаны знать на Senior

### 1. Build once, promote same artifact

Middle часто говорит: «мы пересоберём для prod». Senior говорит: «нет, prod должен получить тот же image digest, который прошёл staging». Иначе staging ничего не доказал.

### 2. Deploy не равен release

Код может быть deployed, но feature выключена через flag. Это снижает blast radius. Без feature flags rollback часто превращается в redeploy, а это медленнее и рискованнее.

### 3. Миграции БД — часть CD, а не отдельная DBA-магия

Java сервис может быть stateless, но его database schema нет. Rolling update требует совместимости старой и новой версии приложения со схемой.

### 4. Quality gate должен блокировать, но не должен создавать bypass-культуру

Если gate flaky или идёт 90 минут на каждый PR, команда начнёт искать обходы. Senior проектирует fast feedback + staged confidence.

### 5. CI secrets — production attack surface

Pipeline имеет доступ к registry, cloud, deployment tokens, signing keys. Это privileged system. Нужно least privilege, OIDC/federation вместо long-lived secrets, audit и protected environments.

### 6. Cache ускоряет build, но может скрыть проблемы

Неправильный Maven/Gradle/Docker cache может тащить stale dependencies или делать builds нерепродуцируемыми. Cache должен быть ускорителем, а не источником truth.

### 7. Rollback должен быть проверен до incident

Rollback image без rollback database strategy — иллюзия. Старый код может не работать с новой схемой, новыми events или изменёнными contracts.

### 8. Supply chain security теперь часть Senior expectations

SBOM, dependency scanning, signing, provenance, artifact attestations, pinned actions/images — уже не DevSecOps-экзотика, а базовый production risk management.

---

## Типичные ошибки и антипаттерны

### 1. Mutable tag `latest` в production

Плохо:

```yaml

image: registry.example.com/payments:latest

```

Почему ломается: невозможно понять, какой код реально в production. Rollback и incident analysis становятся гаданием.

Лучше:

```yaml

image: registry.example.com/payments@sha256:REPLACE_WITH_DIGEST

```

Или минимум:

```yaml

image: registry.example.com/payments:1.42.7-abc1234

```

### 2. `mvn package` вместо `mvn verify`

Плохо:

```yaml

- run: ./mvnw -B package

```

Почему ломается: integration checks часто привязаны к `verify`, а не к `package`. JAR собрался, но важные verification gates не прошли.

Лучше:

```yaml

- run: ./mvnw -B -ntp verify

```

### 3. Пересборка image в каждой среде

Плохо:

```mermaid

flowchart LR

  A[Commit] --> B[Build staging image]

  B --> C[Test staging]

  A --> D[Build prod image]

  D --> E[Deploy prod]

```

Почему ломается: staging проверял не тот artifact, который попал в prod.

Лучше:

```mermaid

flowchart LR

  A[Commit] --> B[Build image once]

  B --> C[Test staging]

  C --> D[Promote same digest]

  D --> E[Deploy prod]

```

### 4. Deploy без post-deploy verification

Плохо:

```yaml

- run: kubectl apply -f k8s/deployment.yaml

```

Почему ломается: команда применена, но неизвестно, поднялись ли pods, прошёл ли rollout, работают ли critical endpoints.

Лучше:

```yaml

- run: kubectl apply -f k8s/deployment.yaml

- run: kubectl rollout status deployment/payments --timeout=180s

- run: java -cp smoke-check.jar demo.SmokeCheck

```

### 5. Secrets в env без ограничения scope

Плохо:

```yaml

env:

  PROD_KUBE_CONFIG: ${{ secrets.PROD_KUBE_CONFIG }}

```

Почему ломается: любой job/step в workflow может получить слишком сильный secret. При supply-chain атаке на action это становится production breach.

Лучше:

- protected environments;

- short-lived credentials через OIDC;

- minimal permissions;

- separate deploy workflow;

- manual approval для prod;

- pinned third-party actions.

### 6. `continue-on-error` на security scan

Плохо:

```yaml

- run: ./mvnw org.owasp:dependency-check-maven:check

  continue-on-error: true

```

Почему ломается: отчёт есть, gate отсутствует. Через месяц все привыкнут игнорировать красные отчёты.

Допустимый вариант: временный non-blocking режим только с owner, expiration date и tracking issue.

### 7. Один pipeline на всё

Плохо: каждый PR гоняет full E2E, performance, DAST, migration replay и занимает 70 минут.

Почему ломается: разработчики перестают ждать CI и начинают merge-ить через admin override.

Лучше:

| Stage       | SLA feedback | Проверки                                        |
| ----------- | -----------: | ----------------------------------------------- |
| PR fast     |   5-10 минут | compile, unit, static, affected slice tests     |
| PR extended |  15-25 минут | Testcontainers, contract tests for changed APIs |
| Main        |  20-40 минут | full integration, build image, scans            |
| Nightly     |     1-3 часа | E2E, performance, mutation, heavy security      |
| Release     |     variable | deploy staging, smoke, approval, prod canary    |

### 8. Pipeline не версионируется как production code

CI/CD YAML — это production-critical code. Его надо ревьюить, тестировать, защищать branch rules и менять через PR.

---

## Практика руками

1. **Собери минимальный Java CI.**

   Создай Spring Boot сервис, добавь GitHub Actions с `./mvnw -B -ntp verify`, test reports и cache. Проверяемый результат: PR блокируется при падающем unit test.

2. **Добавь Testcontainers gate.**

   Подними PostgreSQL через [[06_Spring_Enterprise/Testcontainers|Testcontainers]], прогони repository integration test. Проверяемый результат: CI поднимает реальную БД и ловит SQL dialect ошибки.

3. **Сделай image build once.**

   Собери OCI image с tag `${GIT_SHA}`, опубликуй в registry, сохрани digest как artifact. Проверяемый результат: staging и prod manifests ссылаются на один digest.

4. **Добавь SBOM и dependency scan.**

   Подключи CycloneDX или Dependency-Check. Проверяемый результат: pipeline падает на dependency с CVSS выше выбранного threshold.

5. **Проверь migration compatibility.**

   Сделай destructive migration и докажи, что rolling deploy ломается. Потом переделай на expand/migrate/contract. Проверяемый результат: old app + expanded schema работает.

6. **Сделай smoke check после deploy.**

   Добавь Java smoke-check CLI, который проверяет readiness и один critical endpoint. Проверяемый результат: deploy job падает, если endpoint возвращает 500.

7. **Симулируй rollback.**

   Выкати версию v1, потом v2 с ошибкой, потом rollback на v1. Проверяемый результат: rollback работает без ручных SQL-правок.

8. **Настрой canary gate.**

   На локальном Kubernetes/kind или staging настрой rollout 10% traffic и метрику error rate. Проверяемый результат: rollout останавливается при росте 5xx.

---

## Interview questions

1. Что такое CI и чем он отличается от CD?

2. Почему `mvn verify` обычно лучше для CI, чем `mvn package`?

3. Что значит build once, promote same artifact?

4. Какой минимальный pipeline ты сделаешь для Spring Boot сервиса?

5. Какие тесты должны блокировать PR, а какие лучше запускать nightly?

6. Как правильно версионировать Docker image для Java service?

7. Почему `latest` в production — плохая идея?

8. Как устроить pipeline для Maven multi-module проекта?

9. Как ускорить Java CI без потери confidence?

10. Что можно безопасно cache-ить в Maven/Gradle build?

11. Как Testcontainers меняет integration testing в CI?

12. Какие проблемы бывают с Testcontainers на shared runners?

13. Как разделить deploy и release?

14. Чем rolling update отличается от blue-green?

15. Когда canary лучше rolling update?

16. Что должно быть в post-deploy smoke test?

17. Почему readiness check не равен smoke test?

18. Как сделать rollback безопасным?

19. Почему rollback может не помочь после миграции БД?

20. Что такое expand/migrate/contract?

21. Как проверять Flyway/Liquibase migrations в pipeline?

22. Где хранить secrets для CI/CD?

23. Почему long-lived cloud credentials в CI опасны?

24. Что такое OIDC federation для CI?

25. Какие permissions нужны GitHub Actions job по умолчанию?

26. Почему third-party actions нужно pin-ить?

27. Что такое SBOM и зачем он нужен Java backend инженеру?

28. Чем SCA отличается от SAST?

29. Почему dependency scan может давать false positives?

30. Как triage-ить CVE в transitive dependency?

31. Что такое artifact provenance?

32. Что такое SLSA на практике?

33. Как подписывать container images?

34. Как quality gate связан с SonarQube?

35. Какие метрики смотреть после deploy?

36. Как pipeline должен работать с feature flags?

37. Как избежать flaky tests в CI?

38. Что делать, если flaky test блокирует release?

39. Как расследовать медленный pipeline?

40. Чем GitOps отличается от обычного deploy script?

41. Почему Argo CD не должен просто маскировать плохую release strategy?

42. Как организовать promotion между dev/staging/prod?

43. Нужно ли пересобирать artifact для prod с prod config?

44. Как доставлять конфигурацию отдельно от artifact?

45. Как сделать zero-downtime deploy для Spring Boot сервиса?

46. Какие Spring Boot Actuator endpoints полезны для CD?

47. Что должно быть в release checklist?

48. Как pipeline должен работать при incident freeze?

49. Как связать commit, image digest, deployment и trace/logs?

50. Где граница ответственности Java backend engineer в CI/CD?

### Дополнительные follow-up вопросы

1. Почему pipeline как code должен проходить code review?

2. Что случится, если action/plugin скомпрометирован?

3. Как уменьшить blast radius CI token-а?

4. Как проверить, что staging реально похож на production?

5. Почему mock DB в CI не ловит dialect-specific SQL bugs?

6. Как запускать миграции: отдельным job или внутри app startup?

7. Когда миграции при startup опасны?

8. Почему `spring.jpa.hibernate.ddl-auto=update` нельзя использовать в prod pipeline?

9. Как проверять backward compatibility REST API?

10. Как проверять backward compatibility Kafka events?

11. Как CD должен учитывать consumer lag?

12. Как сделать deployment зависимым от SLO, а не только от health endpoint?

13. Что такое automatic rollback и где он опасен?

14. Почему rollback может усилить incident?

15. Как работать с hotfix pipeline?

16. Как проектировать pipeline для monorepo?

17. Как проектировать pipeline для microservices repo-per-service?

18. Как сделать affected tests selection?

19. Почему build cache может ломать reproducibility?

20. Как управлять версиями Java в CI?

21. Нужно ли тестировать на нескольких JDK версиях?

22. Что проверять при переходе Java 17 → 21 → 25?

23. Как pipeline должен проверять JVM container settings?

24. Как убедиться, что image запускается non-root?

25. Как проверять distroless/minimal images?

26. Где лучше запускать DAST?

27. Какой quality gate поставить на code coverage?

28. Почему 90% coverage может ничего не значить?

29. Какой minimum viable CI для legacy Java monolith?

30. Как внедрять CI/CD без остановки команды?

31. Как измерить эффективность CI/CD?

32. Что такое lead time for changes?

33. Что такое deployment frequency?

34. Что такое change failure rate?

35. Что такое MTTR в контексте CI/CD?

36. Как DORA metrics могут врать?

37. Как сделать audit trail релиза?

38. Как связать release notes с commit history?

39. Нужно ли manual approval перед production?

40. Когда manual approval создаёт ложное чувство безопасности?

41. Как организовать environment locks?

42. Как избежать двух concurrent deploy-ов в одну среду?

43. Что такое deployment freeze и как его реализовать?

44. Как проверять Kubernetes manifests до deploy?

45. Как использовать policy-as-code в CI?

46. Как pipeline должен вести себя при недоступном registry?

47. Как избежать rate limits при dependency downloads?

48. Как проектировать self-hosted runners?

49. Какие риски у self-hosted runners?

50. Как удалять старые artifacts/images безопасно?

---

## Шпаргалка на 30 секунд

- CI: build/test/scan/package. CD: deploy/verify/promote/rollback.

- Senior правило: build once, promote same artifact by digest.

- `mvn verify`/`gradle build` лучше, чем просто собрать JAR.

- PR pipeline быстрый; release pipeline строгий; nightly pipeline тяжёлый.

- Deploy ≠ release: feature flags и canary уменьшают blast radius.

- Database migrations требуют expand/migrate/contract, иначе rollback может не работать.

- Quality gates: tests, static analysis, SCA/SAST, image scan, SBOM, provenance, smoke.

- Production confidence даёт не зелёный pipeline, а post-deploy metrics + rollback plan.

---

## Что почитать дальше

1. [GitHub Actions — Building and testing Java with Maven](https://docs.github.com/actions/guides/building-and-testing-java-with-maven) — официальный минимальный baseline для Java CI на GitHub Actions.

2. [Apache Maven — Introduction to the Build Lifecycle](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html) — чтобы чётко понимать `test/package/verify/deploy` и не строить pipeline на случайных фазах.

3. [Gradle — Build Lifecycle](https://docs.gradle.org/current/userguide/build_lifecycle.html) — полезно для Gradle-based Java проектов, task graph и cache-aware builds.

4. [Spring Boot Maven Plugin — Packaging OCI Images](https://docs.spring.io/spring-boot/maven-plugin/build-image.html) — как Spring Boot собирает OCI images через buildpacks без ручного Dockerfile.

5. [Kubernetes — Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) — rolling updates, rollout status, ReplicaSets и реальные нюансы Kubernetes deploy.

6. [Argo CD Documentation](https://argo-cd.readthedocs.io/) — GitOps CD для Kubernetes и модель desired state.

7. [SLSA](https://slsa.dev/) и [GitHub Artifact Attestations](https://docs.github.com/en/actions/concepts/security/artifact-attestations) — supply chain security, provenance и integrity guarantees.

8. [OWASP Dependency-Check](https://owasp.org/www-project-dependency-check/) — SCA для Java dependencies и CVE checks.

9. [SonarQube Quality Gates](https://docs.sonarsource.com/sonarqube-server/quality-standards-administration/managing-quality-gates/introduction-to-quality-gates/) — как мыслить quality gates на new code, а не только на legacy codebase.

10. [Хабр — Настройка CI/CD для Gitlab-репозитория](https://habr.com/ru/articles/764568/) — практический русскоязычный walkthrough с GitLab CI/CD и Spring Boot.

11. [Хабр — Настройка конвейерной сборки Java-проектов в GitLab](https://habr.com/ru/companies/haulmont/articles/810151/) — полезно для Java/Gradle/GitLab CI контекста.

12. [YouTube — Правильный DevOps для Spring Boot и Java](https://www.youtube.com/watch?v=QrH4UFA8Rlw) — русскоязычный доклад для Java-разработчиков про эксплуатационный контекст Spring Boot.

---

## Недостающие смежные темы

- [[06_Spring_Enterprise/Spring Testing Strategy|Spring Testing Strategy]] — CI/CD без грамотной тестовой стратегии превращается в медленный запуск случайных тестов.

- [[06_Spring_Enterprise/Testcontainers|Testcontainers]] — основной способ ловить реальные DB/broker bugs в Java integration tests.

- [[07_Databases/Flyway Liquibase|Flyway Liquibase]] — миграции БД являются частью release safety.

- [[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]] — readiness/liveness/startup probes напрямую влияют на rollout safety.

- [[12_Observability_Production/Observability Master Map|Observability Master Map]] — без metrics/logs/traces после deploy нет уверенности в релизе.

- [[08_Integration_Kafka_Redis/Circuit Breaker Retry Timeout Backoff|Circuit Breaker Retry Timeout Backoff]] — resilience-настройки часто проверяются и включаются через deployment config.

- Feature Flags — отделяет deploy от release и снижает blast radius.

- Supply Chain Security — отдельная Senior-тема про SBOM, signing, provenance, dependency confusion и pinned builds.

- Docker and JVM — нужен для правильной сборки image, memory limits, non-root runtime и startup behavior.

- GitOps with Argo CD — отдельная заметка нужна, если система подготовки покрывает Kubernetes production delivery.
