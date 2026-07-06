---
type: skill
area: Platform
level: senior
status: repeat
current_score: 3
target_score: 4
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - platform
related:
---

  - "[[11_Docker_Kubernetes_DevOps/CI CD for Java|CI CD for Java]]"

  - "[[11_Docker_Kubernetes_DevOps/Docker Compose|Docker Compose]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]]"

  - "[[12_Observability_Production/Observability Master Map|Observability Master Map]]"

  - "[[06_Spring_Enterprise/Spring Boot Autoconfiguration|Spring Boot Autoconfiguration]]"

  - "[[06_Spring_Enterprise/Spring Testing Strategy|Spring Testing Strategy]]"

  - "[[06_Spring_Enterprise/Testcontainers|Testcontainers]]"

---

# Docker Production Images

## TL;DR

Production Docker image для Java — это не просто `COPY app.jar` в `openjdk`. Это воспроизводимый runtime-артефакт с минимальным base image, предсказуемыми слоями, non-root пользователем, понятной JVM-конфигурацией, SBOM/provenance, vulnerability scanning и нормальной поддержкой Kubernetes.

Senior-уровень — уметь объяснить trade-off между `eclipse-temurin`, `alpine`, `slim`, `distroless`, Buildpacks/Jib/Dockerfile, а ещё понимать, почему маленький image не всегда production-ready.

---

## Mental model

Production image — это запечатанный грузовой контейнер для продакшена.

Внутри должны быть только вещи, которые реально нужны приложению во время выполнения: JRE, jar/classes, timezone/CA certificates, minimal OS libraries, конфигурационные точки входа. Maven, Gradle, исходники, shell history, package manager, test fixtures, `.git`, локальные credentials и debug-инструменты в runtime-контейнере — это лишний мусор и лишняя attack surface.

Грузовой контейнер должен иметь пломбу: image digest, SBOM, provenance, подпись, scan result. Если контейнер приехал без пломбы или с непонятной базой, ты не знаешь, что именно запускаешь.

Где метафора ломается так же, как реальный Docker:

- маленький контейнер без shell удобен для безопасности, но неудобен для emergency debugging;

- контейнер может быть «запечатан», но runtime всё равно может сломаться из-за неправильных CPU/memory limits;

- одинаковый tag не гарантирует одинаковый content, если ты не используешь digest;

- image может быть clean по scanner-у, но всё равно содержать уязвимую логику приложения;

- production image — это не только Dockerfile, а весь supply chain: source → build → scan → sign → push → deploy.

> [!warning] Главная Senior-мысль

> Docker image — это deployment artifact. Его качество измеряется не размером в мегабайтах, а воспроизводимостью, безопасностью, observability, rollout behavior и временем восстановления после инцидента.

---

## Как это работает внутри

Docker image состоит из слоёв (`layers`). Каждый слой — результат инструкции Dockerfile или build tool. При запуске контейнера Docker/CRI runtime берёт read-only image layers и добавляет writable container layer сверху. Поэтому всё, что ты положил в image, уедет в registry, будет скачиваться на node и попадёт в scan.

```mermaid

flowchart TD

  A[Source code] --> B[Build stage]

  B --> C[Compile and test]

  C --> D[Runtime stage]

  D --> E[Minimal base image]

  E --> F[Application layers]

  F --> G[Image digest]

  G --> H[SBOM and provenance]

  H --> I[Registry]

  I --> J[Kubernetes pull]

  J --> K[Container runtime]

```

Классический production flow:

1. Build stage собирает приложение: Maven/Gradle, tests, dependency cache.

2. Runtime stage берёт только нужный runtime: JRE, app artifact, entrypoint.

3. Image собирается deterministic-ish: понятные версии base image, pinned dependencies, `.dockerignore`, cache mounts.

4. CI делает lint Dockerfile, scan dependencies, scan image, генерирует SBOM.

5. Image пушится по immutable tag и digest.

6. Kubernetes/registry policy допускает только подписанные/scanned images.

7. Runtime получает memory/CPU limits, env vars, secrets через orchestrator, а не из image.

> [!info] Версия и стек

> В этой заметке подразумеваются Java 21/25, Spring Boot 3.x/4.x, Docker BuildKit/buildx, Kubernetes-style deployment и OCI images. Для legacy Java 8/11 часть JVM flags и base images будет отличаться.

---

## Карта темы

```mermaid
mindmap
  root((Docker Production Images))
    Build
      Multi-stage Dockerfile
      BuildKit cache
      Layered jar
      Buildpacks
      Jib
    Runtime
      JRE not JDK
      Non-root user
      Distroless
      CA certificates
      Timezone data
    JVM
      Container memory
      CPU limits
      GC ergonomics
      CDS
      Native image
    Security
      No secrets
      SBOM
      Provenance
      Signing
      Scanning
    Operations
      Healthcheck
      Logs to stdout
      Read-only filesystem
      Debug strategy
      Rollback by digest
    CI CD
      Immutable tags
      Multi-arch
      Registry cache
      Policy gates
      Rebuild cadence
```

---

## Основные варианты сборки

| Подход                     | Что делает                                                       | Плюсы                                                    | Минусы                                              | Когда выбирать                                       |
| -------------------------- | ---------------------------------------------------------------- | -------------------------------------------------------- | --------------------------------------------------- | ---------------------------------------------------- |
| Multi-stage Dockerfile     | Собирает app в build stage и копирует artifact в runtime stage   | Максимальный контроль                                    | Нужно самому поддерживать best practices            | Enterprise, platform teams, custom runtime           |
| Spring Boot Buildpacks     | `bootBuildImage` создаёт OCI image через Cloud Native Buildpacks | Меньше ручного Dockerfile, layers, non-root по умолчанию | Меньше контроля над деталями                        | Типовой Spring Boot service                          |
| Jib                        | Собирает Java image без Docker daemon                            | Хорошо для CI, слои Java-aware                           | Нужно понимать его модель layers/config             | Java-only pipeline, Google-style build               |
| Plain fat jar in JDK image | `COPY app.jar` в JDK/JRE image                                   | Просто                                                   | Часто большой image, плохой cache, лишний runtime   | Только demo/dev                                      |
| Native image               | GraalVM native binary в tiny image                               | Быстрый startup, меньше memory                           | Build complexity, reflection/config, профилирование | Serverless, scale-to-zero, latency-sensitive startup |

---

## Multi-stage Dockerfile для Spring Boot

Базовая production-идея: builder содержит build tools, runtime содержит только запуск.

```dockerfile

# syntax=docker/dockerfile:1.7



FROM eclipse-temurin:21-jdk-jammy AS build

WORKDIR /workspace



COPY mvnw pom.xml ./

COPY .mvn .mvn

RUN --mount=type=cache,target=/root/.m2 ./mvnw -q -DskipTests dependency:go-offline



COPY src src

RUN --mount=type=cache,target=/root/.m2 ./mvnw -q -DskipTests package



FROM eclipse-temurin:21-jre-jammy AS runtime

WORKDIR /app



RUN groupadd --system app && useradd --system --gid app --home-dir /app app

COPY --from=build --chown=app:app /workspace/target/*.jar /app/app.jar



USER app

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "/app/app.jar"]

```

Что здесь принципиально:

- build tools остаются в build stage;

- runtime stage использует JRE, а не JDK;

- процесс запускается не от root;

- Maven cache не попадает в final image;

- artifact копируется с владельцем `app`;

- `ENTRYPOINT` в exec-form, а не shell-form.

> [!tip] Почему exec-form важен

> `ENTRYPOINT ["java", "-jar", "app.jar"]` запускает процесс напрямую. Shell-form `ENTRYPOINT java -jar app.jar` добавляет `/bin/sh -c`, ломает signal handling и может мешать graceful shutdown.

---

## Spring Boot layered jar

Spring Boot умеет раскладывать executable jar на layers. Это помогает Docker cache: зависимости меняются редко, application classes меняются часто.

```dockerfile

# syntax=docker/dockerfile:1.7



FROM eclipse-temurin:21-jdk-jammy AS extract

WORKDIR /workspace

COPY target/app.jar app.jar

RUN java -Djarmode=layertools -jar app.jar extract



FROM eclipse-temurin:21-jre-jammy

WORKDIR /app

RUN groupadd --system app && useradd --system --gid app app

COPY --from=extract --chown=app:app /workspace/dependencies/ ./

COPY --from=extract --chown=app:app /workspace/spring-boot-loader/ ./

COPY --from=extract --chown=app:app /workspace/snapshot-dependencies/ ./

COPY --from=extract --chown=app:app /workspace/application/ ./

USER app

ENTRYPOINT ["java", "org.springframework.boot.loader.launch.JarLauncher"]

```

Когда это полезно:

- часто деплоишь маленькие изменения application code;

- registry/node cache важны для speed rollout;

- dependencies редко меняются;

- хочешь понимать, почему image rebuild/pull занимает много времени.

Когда это не спасёт:

- каждый билд меняет dependency graph;

- CI не использует remote build cache;

- deployment nodes всегда cold;

- image тянется через медленную registry/network;

- у тебя один жирный generated artifact, который меняется полностью.

---

## Base image: что выбрать

| Base image                   | Плюсы                                           | Минусы                                    | Senior-вывод                                              |
| ---------------------------- | ----------------------------------------------- | ----------------------------------------- | --------------------------------------------------------- |
| `eclipse-temurin:*jre*`      | Понятный OpenJDK runtime, official Docker image | Больше, чем distroless                    | Хороший default для большинства Java-сервисов             |
| `eclipse-temurin:*alpine`    | Маленький размер                                | musl/glibc нюансы, native libs edge cases | Проверять совместимость, не выбирать только из-за размера |
| `debian/ubuntu slim + JRE`   | Предсказуемая диагностика, привычные пакеты     | Больше attack surface                     | Хорошо там, где нужен shell/debug tooling                 |
| `distroless/java*`           | Минимум лишних программ, меньше attack surface  | Нет shell/package manager, сложнее debug  | Хорошо для зрелого production с нормальной observability  |
| Chainguard/Wolfi Java images | Minimal, security-focused, частые updates       | Vendor/policy dependency                  | Хорошо для строгого supply chain security                 |
| Custom base image            | Единый корпоративный стандарт                   | Риск устаревания и скрытого мусора        | Только если есть platform team и patch cadence            |

> [!warning] Alpine не всегда лучший выбор

> Для Java `alpine` может дать маленький image, но musl libc и native dependencies иногда создают странные runtime bugs. Senior выбирает base image по совместимости, patch cadence и ops-модели, а не только по размеру.

---

## JVM в контейнере

Современная JVM понимает cgroup limits, но это не значит, что memory автоматически настроена идеально. Container memory состоит не только из Java heap.

Что съедает память:

- Java heap;

- metaspace;

- thread stacks;

- direct buffers;

- code cache;

- GC structures;

- native libraries;

- TLS/compression buffers;

- memory-mapped files;

- process overhead.

Типовой production entrypoint:

```dockerfile

ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75", "-XX:+ExitOnOutOfMemoryError", "-jar", "/app/app.jar"]

```

Более гибкий вариант через env:

```dockerfile

ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75 -XX:+ExitOnOutOfMemoryError"

ENTRYPOINT ["java", "-jar", "/app/app.jar"]

```

Проверочный Java-код для hands-on:

```java

package demo;



public class ContainerRuntimeInfo {

    public static void main(String[] args) {

        Runtime runtime = Runtime.getRuntime();

        System.out.println("processors=" + runtime.availableProcessors());

        System.out.println("maxMemoryMb=" + runtime.maxMemory() / 1024 / 1024);

        System.out.println("totalMemoryMb=" + runtime.totalMemory() / 1024 / 1024);

        System.out.println("freeMemoryMb=" + runtime.freeMemory() / 1024 / 1024);

    }

}

```

> [!danger] OOMKilled ≠ Java OutOfMemoryError

> `OutOfMemoryError` — JVM сама поняла, что не может выделить память. `OOMKilled` — kernel/container runtime убил процесс из-за cgroup memory limit. Для диагностики нужны Kubernetes events, container exit code `137`, JVM logs и memory metrics.

---

## Security baseline

Production image должен проходить минимальный security checklist.

| Требование                    | Почему нужно                                 | Как проверить                               |
| ----------------------------- | -------------------------------------------- | ------------------------------------------- |
| Non-root user                 | Root внутри контейнера повышает blast radius | `docker run --rm image id`                  |
| No secrets in image           | Secrets остаются в layers/history/registry   | `docker history`, secret scan               |
| Minimal runtime               | Меньше packages и CVE surface                | `trivy image`, `docker scout`               |
| Pinned base                   | Tag может переехать                          | digest pin или controlled rebuild policy    |
| SBOM                          | Понимание состава image                      | `docker buildx build --sbom` или Trivy/Syft |
| Provenance                    | Понимание build origin                       | BuildKit provenance attestation             |
| No package manager in runtime | Меньше post-exploit возможностей             | distroless/minimal image                    |
| Read-only filesystem support  | Меньше runtime mutation                      | Kubernetes `readOnlyRootFilesystem`         |

> [!info] SBOM не равен безопасности

> SBOM показывает состав артефакта. Scanner ищет известные CVE. Ни то ни другое не доказывает, что приложение безопасно. Но без SBOM и scanner-а ты не можешь нормально управлять supply chain risk.

---

## .dockerignore

`.dockerignore` — это не косметика. Он уменьшает build context, ускоряет build и защищает от случайного попадания мусора/секретов в build.

```dockerignore

.git

.idea

.vscode

target

build

.gradle

.mvn/wrapper/maven-wrapper.jar

*.iml

*.log

.env

.env.*

secrets

node_modules

Dockerfile*

docker-compose*.yml

README.md

```

Осторожно: если ты исключил `target`, но Dockerfile ожидает `COPY target/app.jar`, build сломается. Для multi-stage build обычно исключать `target` нормально. Для Dockerfile, который копирует уже собранный jar, — нет.

---

## BuildKit cache

BuildKit cache ускоряет CI, но cache не должен попадать в final image.

Maven:

```dockerfile

# syntax=docker/dockerfile:1.7

FROM eclipse-temurin:21-jdk-jammy AS build

WORKDIR /workspace

COPY mvnw pom.xml ./

COPY .mvn .mvn

RUN --mount=type=cache,target=/root/.m2 ./mvnw -q -DskipTests dependency:go-offline

COPY src src

RUN --mount=type=cache,target=/root/.m2 ./mvnw -q -DskipTests package

```

Gradle:

```dockerfile

# syntax=docker/dockerfile:1.7

FROM eclipse-temurin:21-jdk-jammy AS build

WORKDIR /workspace

COPY gradlew settings.gradle.kts build.gradle.kts ./

COPY gradle gradle

RUN --mount=type=cache,target=/root/.gradle ./gradlew dependencies --no-daemon

COPY src src

RUN --mount=type=cache,target=/root/.gradle ./gradlew bootJar --no-daemon

```

> [!tip] Senior-проверка

> После сборки проверь final image: там не должно быть `/root/.m2`, `/root/.gradle`, source files, test reports, `.git` и build tool binaries.

---

## Buildpacks и Jib

Spring Boot Buildpacks:

```bash

./mvnw spring-boot:build-image -Dspring-boot.build-image.imageName=registry.example.com/orders:1.2.3

```

Jib Maven:

```xml

<plugin>

  <groupId>com.google.cloud.tools</groupId>

  <artifactId>jib-maven-plugin</artifactId>

  <version>3.4.5</version>

  <configuration>

    <to>

      <image>registry.example.com/orders:${project.version}</image>

    </to>

    <container>

      <user>10001:10001</user>

      <ports>

        <port>8080</port>

      </ports>

    </container>

  </configuration>

</plugin>

```

| Критерий                 | Dockerfile      | Buildpacks              | Jib                 |
| ------------------------ | --------------- | ----------------------- | ------------------- |
| Контроль над runtime     | Максимальный    | Средний                 | Средний             |
| Скорость старта проекта  | Средняя         | Высокая                 | Высокая             |
| Docker daemon нужен      | Да              | Обычно да               | Нет для build/push  |
| Java layers              | Нужно настроить | Да                      | Да                  |
| Platform standardization | Через шаблоны   | Через builder/run image | Через plugin config |
| Debuggability            | Высокая         | Средняя                 | Средняя             |

---

## Healthcheck, readiness и Kubernetes

Dockerfile `HEALTHCHECK` может быть полезен локально и в simple runtime, но в Kubernetes чаще используют `livenessProbe`, `readinessProbe`, `startupProbe` в manifest. Не надо смешивать «процесс жив» и «сервис готов принимать traffic».

```dockerfile

HEALTHCHECK --interval=30s --timeout=3s --start-period=30s --retries=3 \

  CMD wget -qO- http://127.0.0.1:8080/actuator/health || exit 1

```

Минус: в distroless image обычно нет `wget`/`curl`. Тогда либо не делай Dockerfile healthcheck, либо используй Kubernetes probes, либо добавляй отдельный tiny probe binary, если это действительно нужно.

Spring Boot Actuator:

```properties

management.endpoint.health.probes.enabled=true

management.endpoints.web.exposure.include=health,info,prometheus

```

> [!warning] Не добавляй curl только ради healthcheck

> Если ради `HEALTHCHECK` ты ставишь package manager, shell и curl в runtime image, ты увеличиваешь attack surface. В Kubernetes healthcheck лучше делать снаружи через HTTP probe.

---

## Logs, files и writable layer

Production container должен писать logs в stdout/stderr. Файлы внутри контейнера — ephemeral. Если приложение пишет upload/temp/cache на disk, явно задай mount/emptyDir и лимиты.

Плохой паттерн:

```properties

logging.file.name=/var/log/app/app.log

```

Лучше:

```properties

logging.pattern.console=%d{yyyy-MM-dd'T'HH:mm:ss.SSSXXX} %-5level [%thread] %logger - %msg%n

```

Для read-only root filesystem приложение должно писать только в разрешённые каталоги, например `/tmp` или mounted volume.

```yaml

securityContext:

  runAsNonRoot: true

  runAsUser: 10001

  readOnlyRootFilesystem: true

  allowPrivilegeEscalation: false

```

---

## Senior answer (30-60 секунд на собесе)

Production Docker image для Java — это immutable OCI artifact, который содержит только runtime-зависимости приложения и может безопасно запускаться в orchestrator-е. Я бы собирал его через multi-stage Dockerfile, Buildpacks или Jib, отделял build environment от runtime, использовал JRE/minimal base image, запускал процесс non-root, не хранил secrets, настраивал JVM под container limits и публиковал image по immutable tag/digest.

В production важно не только уменьшить размер, а обеспечить rebuildability, patch cadence, SBOM, provenance, vulnerability scan, нормальный signal handling, logs to stdout и совместимость с Kubernetes probes. Ломается обычно на root user, fat JDK image, mutable tags, secrets in layers, неправильном ENTRYPOINT, OOMKilled из-за heap без учёта native memory и отсутствии политики обновления base image. Trade-off: distroless и minimal images безопаснее, но сложнее debug; full images удобнее, но имеют больше CVE surface. Не надо использовать Dockerfile как место для бизнес-конфигурации, secrets, runtime mutation и ручного hotfix-а в контейнере.

---

## Production case

Симптом: после очередного security scan все Java-сервисы получили десятки high CVE. При этом код приложения не менялся. Платформа заблокировала rollout, а команды начали спорить: «у нас же чистый Spring Boot, откуда CVE?».

Факты:

- большинство сервисов использовали `openjdk:17` или старые `eclipse-temurin:17-jdk` images;

- Dockerfile собирал приложение и запускал его в одном stage;

- в final image оставались Maven cache, source files и test dependencies;

- images тегировались `latest` и `dev-${branch}`;

- base images не пересобирались месяцами;

- scanner находил CVE в OS packages, которые runtime вообще не использовал.

Плохой Dockerfile:

```dockerfile

FROM openjdk:17

WORKDIR /app

COPY . .

RUN ./mvnw package -DskipTests

EXPOSE 8080

CMD java -jar target/app.jar

```

Гипотезы:

- проблема в scanner false positives;

- проблема в Spring dependencies;

- проблема в base image;

- проблема в том, что build tools попали в runtime;

- проблема в отсутствии rebuild cadence.

Как проверяли:

```bash

docker history registry.example.com/orders:latest

trivy image registry.example.com/orders:latest

syft registry.example.com/orders:latest

docker run --rm registry.example.com/orders:latest sh -lc 'id && ls -la /app && du -sh /root/.m2 || true'

```

Root cause: runtime image был одновременно build environment. В production уехали JDK, Maven wrapper, Maven cache, исходники, тестовые ресурсы и устаревшая OS base. Даже если app artifact был нормальный, image как deployment artifact был плохой.

Фикс:

```dockerfile

# syntax=docker/dockerfile:1.7

FROM eclipse-temurin:21-jdk-jammy AS build

WORKDIR /workspace

COPY mvnw pom.xml ./

COPY .mvn .mvn

RUN --mount=type=cache,target=/root/.m2 ./mvnw -q -DskipTests dependency:go-offline

COPY src src

RUN --mount=type=cache,target=/root/.m2 ./mvnw -q -DskipTests package



FROM gcr.io/distroless/java21-debian13:nonroot

WORKDIR /app

COPY --from=build /workspace/target/*.jar /app/app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75", "-XX:+ExitOnOutOfMemoryError", "-jar", "/app/app.jar"]

```

Что изменили в pipeline:

```bash

docker buildx build \

  --platform linux/amd64,linux/arm64 \

  --sbom=true \

  --provenance=true \

  -t registry.example.com/orders:1.8.4 \

  -t registry.example.com/orders:git-${GIT_SHA} \

  --push .



trivy image --severity HIGH,CRITICAL --exit-code 1 registry.example.com/orders:git-${GIT_SHA}

```

Как предотвратили повтор:

- запретили single-stage production Dockerfile;

- ввели hadolint и image scan в CI;

- добавили mandatory non-root check;

- перешли на immutable tags + digest в deployment manifest;

- завели еженедельный rebuild base images even without app changes;

- договорились: scanner findings triage не равен `ignore`, для false positive нужна suppression с owner и сроком.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **Image size и attack surface связаны, но не равны.**

   Маленький image может быть плохо поддерживаемым. Большой image может быть приемлемым, если он регулярно patch-ится и соответствует policy. Senior смотрит на CVE surface, patch cadence, debug strategy и runtime requirements.

2. **Tag не является надёжной идентичностью.**

   `:latest`, `:21`, `:prod` могут указывать на разный content в разные моменты времени. Для production важно знать digest и иметь controlled promotion.

3. **JVM memory внутри контейнера — это не только heap.**

   Если поставить `-Xmx` почти равным container limit, pod может получить `OOMKilled` из-за metaspace, direct memory, thread stacks и native overhead.

4. **Distroless — это не silver bullet.**

   Он уменьшает attack surface, но ломает привычный `kubectl exec sh`, усложняет emergency debugging и требует готовой observability. Senior заранее готовит debug image/ephemeral containers/runbook.

5. **SBOM/scanning/provenance — часть image design, а не отдельная security-бумажка.**

   Без них команда не понимает, что уехало в production и откуда это собрано.

6. **Build cache должен ускорять build, но не загрязнять runtime.**

   Maven/Gradle cache через BuildKit mount — нормально. `/root/.m2` внутри final image — production smell.

7. **ENTRYPOINT влияет на graceful shutdown.**

   Shell-form может нарушить signal forwarding. Для Java в Kubernetes это превращается в долгие shutdown, потерянные in-flight requests и некорректное завершение consumers.

---

## Типичные ошибки и антипаттерны

### 1. Один stage для build и runtime

Плохо:

```dockerfile

FROM maven:3.9-eclipse-temurin-21

WORKDIR /app

COPY . .

RUN mvn package -DskipTests

CMD ["java", "-jar", "target/app.jar"]

```

Почему плохо: Maven, local repo, sources и build tooling остаются в final image. Это увеличивает размер, CVE surface и риск утечки.

Правильно: multi-stage, где runtime stage получает только artifact.

---

### 2. Root user

Плохо:

```dockerfile

FROM eclipse-temurin:21-jre-jammy

COPY target/app.jar /app.jar

ENTRYPOINT ["java", "-jar", "/app.jar"]

```

Почему плохо: default user часто root. Если приложение или dependency даст RCE, blast radius выше.

Лучше:

```dockerfile

FROM eclipse-temurin:21-jre-jammy

RUN groupadd --system app && useradd --system --gid app app

COPY --chown=app:app target/app.jar /app/app.jar

USER app

ENTRYPOINT ["java", "-jar", "/app/app.jar"]

```

---

### 3. Secrets через ARG/ENV

Плохо:

```dockerfile

ARG MAVEN_TOKEN

ENV MAVEN_TOKEN=$MAVEN_TOKEN

RUN ./mvnw package

```

Почему плохо: secrets могут попасть в layers, build cache, image history, CI logs.

Лучше использовать BuildKit secrets:

```dockerfile

# syntax=docker/dockerfile:1.7

RUN --mount=type=secret,id=maven_settings,target=/root/.m2/settings.xml ./mvnw package

```

Build:

```bash

docker build --secret id=maven_settings,src=$HOME/.m2/settings.xml .

```

---

### 4. Shell-form ENTRYPOINT

Плохо:

```dockerfile

ENTRYPOINT java -jar /app/app.jar

```

Почему плохо: процесс запускается через shell, signal handling становится менее предсказуемым. В Kubernetes это может ломать graceful shutdown.

Лучше:

```dockerfile

ENTRYPOINT ["java", "-jar", "/app/app.jar"]

```

---

### 5. Mutable production tags

Плохо:

```yaml

image: registry.example.com/orders:latest

```

Почему плохо: невозможно точно сказать, какой content запущен. Rollback и incident analysis становятся гаданием.

Лучше:

```yaml

image: registry.example.com/orders@sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa

```

Или минимум immutable tag:

```yaml

image: registry.example.com/orders:git-8f3a91c

```

---

### 6. Heap равен container limit

Плохо:

```yaml

env:

  - name: JAVA_TOOL_OPTIONS

    value: "-Xmx512m"

resources:

  limits:

    memory: "512Mi"

```

Почему плохо: heap забирает почти весь limit, но JVM нужна native memory. Риск `OOMKilled` высокий.

Лучше:

```yaml

env:

  - name: JAVA_TOOL_OPTIONS

    value: "-XX:MaxRAMPercentage=70 -XX:+ExitOnOutOfMemoryError"

resources:

  limits:

    memory: "512Mi"

```

---

### 7. Установка debug tools в runtime

Плохо:

```dockerfile

RUN apt-get update && apt-get install -y curl vim net-tools

```

Почему плохо: debug tools остаются в production image навсегда, увеличивают CVE surface и размер.

Лучше: отдельный debug image, Kubernetes ephemeral containers, sidecar toolbox или временный debug pod по runbook.

---

## Практика руками

1. **Сравни single-stage и multi-stage.**

   Собери два image для одного Spring Boot сервиса. Сравни `docker images`, `docker history`, `trivy image`. Проверяемый результат: multi-stage меньше и не содержит Maven/cache/source.

2. **Проверь non-root.**

   Запусти image и выполни `id`. Проверяемый результат: UID не `0`. Потом включи Kubernetes `runAsNonRoot: true` и проверь, что pod стартует.

3. **Поймай проблему с memory limit.**

   Запусти Java app с limit `256m`, выведи `Runtime.getRuntime().maxMemory()`, сравни `-Xmx220m` и `-XX:MaxRAMPercentage=70`. Проверяемый результат: увидишь, почему heap не должен занимать весь container limit.

4. **Сделай SBOM и scan gate.**

   Собери image с `--sbom=true`, просканируй Trivy, добавь fail по HIGH/CRITICAL. Проверяемый результат: CI падает на критичных CVE.

5. **Проверь, что secrets не попали в layers.**

   Сначала передай token через `ARG`, потом через BuildKit secret. Сравни `docker history --no-trunc` и scan. Проверяемый результат: поймёшь, почему ARG/ENV опасны.

6. **Сделай distroless runtime и debug runbook.**

   Переведи image на distroless, убедись, что `sh` недоступен. Потом подготовь debug pod/ephemeral container инструкцию. Проверяемый результат: production image minimal, но debug path не потерян.

---

## Interview questions

1. Что делает production Docker image production-ready, кроме того что он запускается локально?

2. Зачем нужен multi-stage Dockerfile для Java-приложения?

3. Почему JRE image обычно лучше JDK image для runtime?

4. Чем `slim`, `alpine` и `distroless` отличаются на практике?

5. Почему запуск от root внутри контейнера считается плохой практикой?

6. Что такое image layers и как они влияют на cache и rollout speed?

7. Как Spring Boot layered jar помогает Docker cache?

8. Чем Buildpacks отличаются от ручного Dockerfile?

9. Чем Jib отличается от Dockerfile и Buildpacks?

10. Почему `ENTRYPOINT java -jar app.jar` хуже exec-form?

11. Как Docker image связан с Kubernetes liveness/readiness probes?

12. Почему нельзя хранить secrets внутри image?

13. Как проверить, что secret не попал в image layers?

14. Что такое SBOM и зачем он нужен?

15. Что такое provenance attestation?

16. Почему scanner может находить CVE в коде, который приложение не использует?

17. Что делать с false positives в image scanning?

18. Почему `latest` опасен в production?

19. Зачем pin image digest?

20. Как организовать rebuild base images без изменения application code?

21. Почему `alpine` может создать проблемы для Java?

22. Что будет, если final image содержит Maven cache?

23. Как BuildKit cache mount отличается от обычного `COPY ~/.m2`?

24. Как настроить JVM memory в container?

25. Чем `OutOfMemoryError` отличается от `OOMKilled`?

26. Что входит в non-heap memory JVM?

27. Почему `-Xmx` почти равный memory limit опасен?

28. Как проверить, сколько CPU видит JVM в container?

29. Что такое `JAVA_TOOL_OPTIONS` и когда его использовать?

30. Почему logs должны идти в stdout/stderr?

31. Что ломается при read-only root filesystem?

32. Как подготовить приложение к `readOnlyRootFilesystem: true`?

33. Когда Dockerfile `HEALTHCHECK` полезен, а когда нет?

34. Почему в distroless image нет `curl` и что с этим делать?

35. Как debug-ить distroless container в Kubernetes?

36. Какие checks должны быть в CI для Docker image?

37. Что такое hadolint и что он реально ловит?

38. Чем Docker image scan отличается от dependency scan Maven/Gradle?

39. Почему надо сканировать и application dependencies, и OS packages?

40. Что такое multi-arch image и где оно ломается?

41. Как registry cache ускоряет CI build?

42. Почему `.dockerignore` важен для security?

43. Что такое immutable image promotion?

44. Почему нельзя patch-ить container вручную в production?

45. Как связаны image digest и rollback?

46. Какие trade-offs у distroless?

47. Какие trade-offs у custom corporate base image?

48. Когда стоит выбрать native image?

49. Как production image связан с supply chain security?

50. Как бы ты спроектировал golden path для Java service image в компании?

---

## 50 follow-up questions

1. Если image маленький, значит ли это, что он безопасный?

2. Почему CVE scanner может показывать разные результаты для одного image?

3. Как объяснить security-команде, что часть CVE не exploitable?

4. Почему нельзя просто поставить `apt upgrade` в Dockerfile и забыть?

5. Что хуже: большой image с регулярным patch cadence или маленький, но заброшенный?

6. Как проверить, что image действительно запускается non-root?

7. Что будет, если non-root user не имеет прав на `/tmp`?

8. Где хранить truststore/CA certificates для Java-приложения?

9. Как обновлять CA certificates в distroless image?

10. Что делать, если нужна timezone data?

11. Почему `COPY . .` почти всегда smell?

12. Почему порядок Dockerfile-инструкций влияет на cache?

13. Почему сначала копируют `pom.xml`, а потом `src`?

14. Что произойдёт, если часто меняется `pom.xml`?

15. Как ускорить Maven build в Docker без загрязнения final image?

16. Чем remote cache отличается от local cache?

17. Что такое `docker buildx` и зачем он нужен?

18. Как собрать image для `linux/amd64` и `linux/arm64`?

19. Какие проблемы бывают у multi-arch Java images?

20. Почему image может работать на amd64 и падать на arm64?

21. Как проверить architecture image?

22. Что такое OCI image и чем он отличается от Docker image в разговорной речи?

23. Как читать `docker history`?

24. Почему secret может остаться даже после `rm file` в следующем layer?

25. Как BuildKit secret mount решает эту проблему?

26. Что такое image signing?

27. Чем Cosign полезен в CI/CD?

28. Что должно быть policy gate перед production deploy?

29. Почему нельзя деплоить image, который не прошёл scan?

30. Когда допустимо временно принять CVE risk?

31. Как документировать CVE exception?

32. Что такое golden base image?

33. Почему golden base image может стать bottleneck?

34. Кто должен владеть base image: product team или platform team?

35. Как часто пересобирать images?

36. Как понять, что pod умер из-за JVM OOM, а не kernel OOM?

37. Какие метрики нужны для JVM в container?

38. Почему `ExitOnOutOfMemoryError` полезен в Kubernetes?

39. Когда нужен `UseContainerSupport` и актуален ли он для современных JVM?

40. Как связаны CPU limits и ForkJoinPool/common pool?

41. Почему `availableProcessors()` в контейнере важен для WebFlux/parallel streams?

42. Нужно ли задавать `ActiveProcessorCount`?

43. Как влияет image pull time на rollout?

44. Почему layer reuse важен для больших clusters?

45. Почему logs в файл внутри container — плохая идея?

46. Как сделать temporary directory для read-only root filesystem?

47. Что делать, если приложение требует write access рядом с jar?

48. Как debug-ить container без shell?

49. Как доказать, что production image воспроизводим?

50. Что бы ты включил в company-wide Java Docker image template?

---

## Шпаргалка на 30 секунд

- Production image = immutable runtime artifact, а не просто jar в контейнере.

- Multi-stage: build tools отдельно, runtime отдельно.

- Runtime: JRE/minimal base, non-root, no secrets, exec-form ENTRYPOINT, logs to stdout.

- JVM: heap не должен занимать весь container memory; `OOMKilled` ≠ `OutOfMemoryError`.

- Supply chain: immutable tag/digest, SBOM, provenance, scan, signing, rebuild cadence.

- Distroless безопаснее по surface, но требует готового debug/observability runbook.

---

## Что почитать дальше

1. [Docker Docs — Multi-stage builds](https://docs.docker.com/build/building/multi-stage/) — официальный разбор multi-stage и почему final stage должен содержать только нужный runtime.

2. [Docker Docs — Dockerfile reference](https://docs.docker.com/reference/dockerfile/) — точная семантика `ENTRYPOINT`, `USER`, `HEALTHCHECK`, `COPY`, `ARG`, `ENV`.

3. [Docker Docs — Build cache optimization](https://docs.docker.com/build/cache/optimize/) — BuildKit cache mounts, порядок layers и ускорение CI.

4. [Docker Docs — SBOM attestations](https://docs.docker.com/build/metadata/attestations/sbom/) — как Docker/BuildKit генерирует SBOM attestations.

5. [Docker Docs — Provenance attestations](https://docs.docker.com/build/metadata/attestations/slsa-provenance/) — что такое build provenance и как его прикреплять к image.

6. [Spring Boot Docs — Packaging OCI Images](https://docs.spring.io/spring-boot/maven-plugin/build-image.html) — official `spring-boot:build-image` через Cloud Native Buildpacks.

7. [Spring Boot Docs — Container Images](https://docs.spring.io/spring-boot/reference/packaging/container-images/index.html) — варианты контейнеризации Spring Boot приложений.

8. [Google Distroless — README](https://github.com/GoogleContainerTools/distroless) — что реально означает distroless и почему там нет shell/package manager.

9. [Distroless Java README](https://github.com/GoogleContainerTools/distroless/blob/main/java/README.md) — конкретные Java 17/21/25 distroless images.

10. [Hadolint](https://github.com/hadolint/hadolint) — Dockerfile linter для CI.

11. [Trivy container image scanning](https://trivy.dev/docs/latest/guide/target/container_image/) — image scan, SBOM и vulnerability checks.

12. [Habr — Как должен выглядеть правильный Docker Image для Spring Boot](https://habr.com/ru/companies/spring_aio/articles/901302/) — русскоязычный обзор подходов: Dockerfile, Buildpacks, Jib.

13. [Habr — Оптимизация Docker-образов для Java/Spring Boot](https://habr.com/ru/articles/458260/) — хороший русский разбор проблемы fat jar и layers.

14. [Docker Blog — 9 Tips for Containerizing Spring Boot Code](https://www.docker.com/blog/9-tips-for-containerizing-your-spring-boot-code/) — практичные советы по Spring Boot images, vulnerabilities, tags и build performance.

15. YouTube search: `JUG.ru Docker Java Kubernetes Arun Gupta` — искать доклады по Java containers, Docker/Kubernetes и production deployment.

16. YouTube search: `Java container images distroless Jib Buildpacks` — полезно для сравнения Dockerfile vs Jib vs Buildpacks.

---

## Недостающие смежные темы

- [[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]] — production image должен корректно работать с liveness/readiness/startup probes.

- [[11_Docker_Kubernetes_DevOps/CI CD for Java|CI CD for Java]] — image quality enforced через pipeline gates, а не через память разработчика.

- [[11_Docker_Kubernetes_DevOps/Docker Compose|Docker Compose]] — локальная среда отличается от production image, но помогает проверять runtime dependencies.

- [[12_Observability_Production/Observability Master Map|Observability Master Map]] — minimal/distroless images требуют хороших logs, metrics, traces и debug runbook.

- [[06_Spring_Enterprise/Spring Boot Autoconfiguration|Spring Boot Autoconfiguration]] — полезно понимать Actuator health endpoints и container-friendly defaults.

- Security Master Map — SBOM, provenance, signing, CVE triage и supply chain policies.

- JVM Memory Model in Containers — отдельная глубокая заметка про heap/native memory/cgroups/GC в Kubernetes.
