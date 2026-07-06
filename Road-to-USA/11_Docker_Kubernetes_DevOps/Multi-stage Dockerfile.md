---
type: skill
area: Platform
level: senior
status: weak
current_score: 1
target_score: 4
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - platform
related:
---

  - "[[11_Docker_Kubernetes_DevOps/Docker Production Images|Docker Production Images]]"

  - "[[11_Docker_Kubernetes_DevOps/Docker Compose|Docker Compose]]"

  - "[[11_Docker_Kubernetes_DevOps/CI CD for Java|CI CD for Java]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Deployment Service Ingress|Kubernetes Deployment Service Ingress]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes ConfigMap Secret|Kubernetes ConfigMap Secret]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]]"

  - "[[11_Docker_Kubernetes_DevOps/Linux Networking TLS|Linux Networking TLS]]"

  - "[[06_Spring_Enterprise/Spring Boot Autoconfiguration|Spring Boot Autoconfiguration]]"

  - "[[12_Observability_Production/Observability Master Map|Observability Master Map]]"

---

# Multi-stage Dockerfile

## TL;DR

`Multi-stage Dockerfile` — это способ собрать application artifact в одном Dockerfile, но не тащить build tools, source code, Maven/Gradle cache, test dependencies и временные файлы в final runtime image.

Главная идея: один stage компилирует проект, другой stage запускает только готовый artifact. В Java/Spring Boot production это обычно означает: `maven/gradle + JDK` в build stage, затем `JRE`/distroless/runtime image в final stage.

На Senior-уровне важно не просто написать два `FROM`, а понимать:

- как работает layer cache;

- как BuildKit cache ускоряет Maven/Gradle;

- почему порядок `COPY` влияет на rebuild time;

- почему final image должен быть small, reproducible, non-root и без secret-ов;

- как pin-ить base images;

- как использовать Spring Boot layered jar;

- как не сломать TLS, timezone, fonts, DNS, CA certificates и observability;

- как image будет жить дальше в CI/CD, registry, Kubernetes и incident response.

Production-правило: Dockerfile — это часть supply chain. Он должен быть быстрым, deterministic насколько возможно, безопасным, читаемым и пригодным для debugging/rollback.

---

## Mental model

Представь ресторан.

Build stage — это большая кухня: там лежат ножи, плиты, мука, склад, повара, грязная посуда, временные заготовки и весь процесс приготовления.

Runtime stage — это коробка доставки: туда кладут только готовое блюдо, приборы и чек. Клиенту не нужны плита, склад, повара и мусор после готовки.

В Docker это означает:

- в build stage можно иметь JDK, Maven, Gradle, компилятор, test tools;

- в runtime stage должен быть только минимальный runtime: JRE/JVM, приложение, certificates, timezone data, user, entrypoint;

- всё, что не нужно во время запуска, не должно попадать в final image.

Где метафора ломается:

- Docker build cache работает по layers, поэтому порядок операций критически важен;

- Maven/Gradle dependency cache не обязан сохраняться между CI job-ами без BuildKit/external cache;

- маленький image не всегда лучше, если из него выкинули CA certificates, timezone, shell/debug tools без стратегии debugging;

- distroless image безопаснее и меньше, но сложнее debug-ить;

- final image без root user — хорошо, но надо проверить file ownership, writable dirs и Kubernetes `securityContext`.

> [!warning] Senior-формулировка

> Multi-stage Dockerfile — это не просто image size optimization. Это контроль build/runtime boundary, attack surface, reproducibility, CI performance и production operability.

---

## Как это работает внутри

Dockerfile состоит из инструкций. Каждый `FROM` начинает новый build stage. Stage можно назвать через `AS`, а потом скопировать из него конкретные файлы через `COPY --from=...`.

```mermaid

flowchart TD

  A[Source code] --> B[Build stage]

  B --> C[Maven or Gradle downloads dependencies]

  C --> D[Compile and test]

  D --> E[Build JAR]

  E --> F[Runtime stage]

  F --> G[Copy only JAR or layers]

  G --> H[Configure user entrypoint JVM]

  H --> I[Final production image]

```

Простой смысл:

```dockerfile

FROM maven:3.9-eclipse-temurin-21 AS build

WORKDIR /workspace

COPY pom.xml .

COPY src ./src

RUN mvn package -DskipTests



FROM eclipse-temurin:21-jre

WORKDIR /app

COPY --from=build /workspace/target/app.jar app.jar

ENTRYPOINT ["java", "-jar", "/app/app.jar"]

```

Первый stage содержит Maven и JDK. Второй stage не содержит Maven, source code и build cache. В final image попадает только `/app/app.jar` и runtime base image.

> [!note] Версия и scope

> Заметка ориентирована на Docker BuildKit, Java 17/21+, Spring Boot 3.x, Maven/Gradle, Kubernetes production и CI/CD pipelines 2026 года. Базовая идея multi-stage стабильна давно, но BuildKit cache, SBOM, provenance, non-root runtime, distroless, image signing и supply-chain security стали намного важнее на Senior/Lead уровне.

---

## Базовая структура multi-stage Dockerfile

| Stage     | Что делает                       | Что можно иметь                                      | Что нельзя тащить в final image              |
| --------- | -------------------------------- | ---------------------------------------------------- | -------------------------------------------- |
| `deps`    | Качает зависимости               | Maven/Gradle, cache mount, `pom.xml`, `build.gradle` | Source code, secrets, temporary files        |
| `test`    | Запускает tests/checks           | JDK, test deps, reports                              | Test reports, surefire cache, coverage tools |
| `build`   | Собирает artifact                | JDK, compiler, Maven/Gradle                          | Build tools, `.m2`, `.gradle`, `src`         |
| `layers`  | Распаковывает Spring Boot layers | JDK/JRE, layertools                                  | Не нужен в final как отдельный слой tools    |
| `runtime` | Запускает app                    | JRE/JVM, app files, CA certs, non-root user          | Maven, Gradle, source code, credentials      |

Типичный production layout:

```mermaid

flowchart LR

  A[deps stage] --> B[test stage]

  B --> C[build stage]

  C --> D[layers stage]

  D --> E[runtime stage]

```

Не каждый проект обязан иметь все stages. Для маленького сервиса обычно хватает `build` + `runtime`. Для CI-оптимизации лучше выделять dependency cache и test stage.

---

## Минимальный Dockerfile для Maven Spring Boot

```dockerfile

# syntax=docker/dockerfile:1



FROM maven:3.9-eclipse-temurin-21 AS build

WORKDIR /workspace



COPY pom.xml .

COPY src ./src



RUN mvn -B -DskipTests package



FROM eclipse-temurin:21-jre AS runtime

WORKDIR /app



COPY --from=build /workspace/target/*.jar /app/app.jar



EXPOSE 8080

ENTRYPOINT ["java", "-jar", "/app/app.jar"]

```

Это уже multi-stage, но не production-perfect.

Плюсы:

- простота;

- final image не содержит Maven/source;

- работает почти везде.

Минусы:

- плохой layer cache: при любом изменении `src` Maven может снова проходить dependency resolution;

- нет non-root user;

- нет JVM container flags/entrypoint strategy;

- wildcard `target/*.jar` может скопировать не тот artifact;

- нет `.dockerignore`;

- base images не pin-нуты digest-ом;

- tests пропущены в Dockerfile;

- нет layered jar optimization.

---

## Улучшенный Maven Dockerfile с BuildKit cache

```dockerfile

# syntax=docker/dockerfile:1.7



FROM maven:3.9-eclipse-temurin-21 AS build

WORKDIR /workspace



COPY pom.xml .

COPY .mvn .mvn

COPY mvnw .



RUN --mount=type=cache,target=/root/.m2 \

    ./mvnw -B -q dependency:go-offline



COPY src ./src



RUN --mount=type=cache,target=/root/.m2 \

    ./mvnw -B -DskipTests package



FROM eclipse-temurin:21-jre AS runtime

WORKDIR /app



RUN groupadd --system app && useradd --system --gid app --home-dir /app app



COPY --from=build --chown=app:app /workspace/target/orders-api.jar /app/app.jar



USER app:app

EXPOSE 8080



ENTRYPOINT ["java", "-jar", "/app/app.jar"]

```

Что стало лучше:

- `pom.xml`, `.mvn`, `mvnw` копируются отдельно от `src`;

- dependency cache не пересобирается на каждое изменение Java-кода;

- Maven cache хранится через BuildKit `--mount=type=cache`;

- final image запускается не от root;

- ownership выставлен через `--chown`;

- artifact указан явно.

> [!warning] Важно

> `RUN --mount=type=cache` работает с BuildKit. В современной Docker-сборке BuildKit обычно включён, но в CI надо явно проверить builder/config.

---

## Gradle multi-stage Dockerfile

```dockerfile

# syntax=docker/dockerfile:1.7



FROM gradle:8.10-jdk21 AS build

WORKDIR /workspace



COPY settings.gradle.kts build.gradle.kts gradlew ./

COPY gradle ./gradle



RUN --mount=type=cache,target=/home/gradle/.gradle \

    ./gradlew dependencies --no-daemon



COPY src ./src



RUN --mount=type=cache,target=/home/gradle/.gradle \

    ./gradlew bootJar --no-daemon



FROM eclipse-temurin:21-jre AS runtime

WORKDIR /app



RUN groupadd --system app && useradd --system --gid app --home-dir /app app



COPY --from=build --chown=app:app /workspace/build/libs/orders-api.jar /app/app.jar



USER app:app

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "/app/app.jar"]

```

Gradle нюансы:

- `--no-daemon` обычно лучше в container build;

- dependency cache target зависит от user-а в base image;

- Gradle build cache и dependency cache — не одно и то же;

- wrapper (`gradlew`, `gradle/`) должен быть в repo;

- лучше фиксировать Gradle version wrapper-ом, а не полагаться на image tag.

---

## `.dockerignore`

Без `.dockerignore` Docker build context может включить лишнее: `.git`, `target`, `build`, IDE files, local secrets, logs, dumps и node_modules.

Пример для Java backend:

```dockerignore

.git

.gitignore

.idea

.vscode

*.iml



# Build output

target

build

out



# Local env/secrets

.env

.env.*

*.pem

*.key

*.p12

*.jks

secrets/



# Logs/dumps

*.log

*.hprof

hs_err_pid*

replay_pid*



# OS files

.DS_Store

Thumbs.db



# Docker artifacts

Dockerfile*

docker-compose*.yml

```

> [!danger] Частая production-ошибка

> Секреты могут попасть в image не через `COPY secret`, а через build context. Если `.dockerignore` плохой, secret уже отправлен builder-у, даже если потом не попал в final layer.

---

## Layer cache: почему порядок `COPY` важен

Docker cache invalidates instruction и все последующие layers, если входы instruction изменились.

Плохо:

```dockerfile

COPY . .

RUN mvn package

```

Почему плохо: любое изменение Java-файла, README или локального файла может invalidated слой с dependency resolution и package.

Лучше:

```dockerfile

COPY pom.xml .

COPY .mvn .mvn

COPY mvnw .

RUN --mount=type=cache,target=/root/.m2 ./mvnw dependency:go-offline



COPY src ./src

RUN --mount=type=cache,target=/root/.m2 ./mvnw package

```

```mermaid

flowchart TD

  A[pom.xml changed] --> B[Dependencies cache invalidated]

  C[src changed] --> D[Only compile/package layer invalidated]

  E[README changed] --> F[Should not affect build if not copied]

```

Senior-вывод: Dockerfile должен быть написан так, чтобы самый часто меняющийся input был как можно ниже, а самые стабильные expensive steps — выше.

---

## Spring Boot layered jar

Spring Boot может разделить fat jar на layers:

- `dependencies`;

- `spring-boot-loader`;

- `snapshot-dependencies`;

- `application`.

Это помогает Docker cache: зависимости меняются редко, application classes часто.

Проверка layers:

```bash

java -Djarmode=tools -jar target/orders-api.jar list-layers

```

Пример Dockerfile с extract layers:

```dockerfile

# syntax=docker/dockerfile:1.7



FROM maven:3.9-eclipse-temurin-21 AS build

WORKDIR /workspace



COPY pom.xml .

COPY .mvn .mvn

COPY mvnw .

RUN --mount=type=cache,target=/root/.m2 ./mvnw -B -q dependency:go-offline



COPY src ./src

RUN --mount=type=cache,target=/root/.m2 ./mvnw -B -DskipTests package



FROM eclipse-temurin:21-jre AS layers

WORKDIR /layers

COPY --from=build /workspace/target/orders-api.jar app.jar

RUN java -Djarmode=tools -jar app.jar extract --layers --destination extracted



FROM eclipse-temurin:21-jre AS runtime

WORKDIR /app



RUN groupadd --system app && useradd --system --gid app --home-dir /app app



COPY --from=layers --chown=app:app /layers/extracted/dependencies/ ./

COPY --from=layers --chown=app:app /layers/extracted/spring-boot-loader/ ./

COPY --from=layers --chown=app:app /layers/extracted/snapshot-dependencies/ ./

COPY --from=layers --chown=app:app /layers/extracted/application/ ./



USER app:app

EXPOSE 8080



ENTRYPOINT ["java", "org.springframework.boot.loader.launch.JarLauncher"]

```

Плюсы:

- лучше cache reuse при изменении application code;

- dependencies и boot loader лежат в отдельных layers;

- быстрее push/pull при изменении только приложения;

- удобнее для registry layer deduplication.

Минусы:

- Dockerfile длиннее;

- надо понимать Spring Boot jar mode;

- при неправильном entrypoint приложение не стартует;

- может быть overkill для маленьких проектов.

---

## Runtime image choices

| Runtime base | Плюсы | Минусы | Когда использовать |
| --- | --- | --- | --- |
| `eclipse-temurin:*jre` | Понятный default, есть shell/tools в некоторых вариантах | Больше attack surface | Хороший baseline для большинства Java services |
| `amazoncorretto:*` | Популярен в AWS, production-ready | Vendor-specific preference | AWS-heavy окружения |
| `bellsoft/liberica-runtime-container` | Удобен для Spring Boot/JVM | Нужно стандартизировать в команде | Java platform standard |
| `distroless/java` | Маленький attack surface, нет shell | Debug сложнее | Mature production + debug через ephemeral containers |
| `alpine` + JRE | Маленький | musl/glibc нюансы, DNS/TLS/native libs | Только если команда понимает последствия |
| custom base image | Единые CA, timezone, agents, policy | Нужно обслуживать base | Enterprise platform/golden image |

Senior-позиция: не надо выбирать image только по размеру. Важны CVE policy, CA certificates, timezone, glibc/musl, debug strategy, JVM support, registry caching и platform standard.

---

## Non-root user

Плохо:

```dockerfile

FROM eclipse-temurin:21-jre

WORKDIR /app

COPY app.jar app.jar

ENTRYPOINT ["java", "-jar", "app.jar"]

```

По умолчанию многие images запускают процесс от root, если не задан `USER`.

Лучше:

```dockerfile

FROM eclipse-temurin:21-jre

WORKDIR /app



RUN groupadd --system --gid 10001 app \

    && useradd --system --uid 10001 --gid 10001 --home-dir /app app



COPY --chown=10001:10001 app.jar /app/app.jar



USER 10001:10001

ENTRYPOINT ["java", "-jar", "/app/app.jar"]

```

Почему UID/GID лучше имени:

- в Kubernetes `runAsUser`/`runAsGroup` работают с numeric IDs;

- usernames могут отличаться между base images;

- distroless может не иметь привычного `/etc/passwd`;

- audit/securityContext проще проверять.

Kubernetes complement:

```yaml

securityContext:

  runAsNonRoot: true

  runAsUser: 10001

  runAsGroup: 10001

  allowPrivilegeEscalation: false

  readOnlyRootFilesystem: true

  capabilities:

    drop:

      - ALL

```

> [!warning] Не достаточно

> `USER app` в Dockerfile — хорошо, но production security задаётся вместе с Kubernetes `securityContext`, filesystem permissions, network policies, secrets model и image scanning.

---

## JVM container runtime

Современный JVM понимает cgroups/container limits, но JVM tuning всё равно важен.

Простой entrypoint:

```dockerfile

ENTRYPOINT ["java", "-jar", "/app/app.jar"]

```

Production-вариант через env:

```dockerfile

ENV JAVA_OPTS=""

ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar /app/app.jar"]

```

Но `sh -c` имеет минусы:

- нужен shell в runtime image;

- signal handling может быть хуже;

- distroless не подойдёт;

- arguments quoting может быть fragile.

Лучше для простого случая:

```dockerfile

ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75", "-jar", "/app/app.jar"]

```

Или использовать Java launcher script/entrypoint, если platform standard это допускает.

Kubernetes override:

```yaml

containers:

  - name: orders-api

    image: registry.example.com/orders-api:1.0.0

    env:

      - name: JAVA_TOOL_OPTIONS

        value: >-

          -XX:MaxRAMPercentage=75

          -XX:+ExitOnOutOfMemoryError

          -Dfile.encoding=UTF-8

```

`JAVA_TOOL_OPTIONS` часто удобнее, потому что JVM читает его автоматически.

> [!tip] Senior phrase

> Dockerfile should define a safe default runtime, while Kubernetes/Helm values can inject environment-specific JVM options through `JAVA_TOOL_OPTIONS` without rebuilding the image.

---

## CA certificates, TLS, timezone, fonts

Минимальный runtime image может неожиданно сломать production.

| Компонент        | Зачем нужен                         | Как ломается                                      |
| ---------------- | ----------------------------------- | ------------------------------------------------- |
| CA certificates  | HTTPS calls, DB TLS, OAuth2/JWKS    | `PKIX path building failed`, curl/java TLS errors |
| Timezone data    | correct local time, logs, schedules | wrong timezone, DST bugs                          |
| Fonts            | PDF/images/reports                  | missing glyphs, tofu boxes, rendering errors      |
| libc/native libs | Netty/native, compression, DNS, SSL | native library load failure                       |
| shell/tools      | debug                               | impossible to exec `sh`, `curl`, `nslookup`       |

Для Debian/Ubuntu-based runtime:

```dockerfile

RUN apt-get update \

    && apt-get install -y --no-install-recommends ca-certificates tzdata \

    && rm -rf /var/lib/apt/lists/*

```

Для distroless это обычно решается выбором подходящего base image или platform golden image.

> [!danger] Типичный incident

> Сервис работал локально, но в production image упал на HTTPS к OAuth2 provider: в runtime image не было CA certificates или custom CA не был добавлен в truststore.

---

## Secrets during build

Нельзя делать так:

```dockerfile

ARG MAVEN_TOKEN

RUN echo "$MAVEN_TOKEN" > /root/.m2/settings.xml

```

Проблемы:

- ARG может попасть в image metadata/history;

- token может попасть в layer;

- build logs могут раскрыть secret;

- cache может сохранить sensitive data.

BuildKit secret mount:

```dockerfile

# syntax=docker/dockerfile:1.7



FROM maven:3.9-eclipse-temurin-21 AS build

WORKDIR /workspace



COPY pom.xml .



RUN --mount=type=secret,id=maven_settings,target=/root/.m2/settings.xml \

    --mount=type=cache,target=/root/.m2 \

    mvn -B dependency:go-offline

```

Build command:

```bash

docker build \

  --secret id=maven_settings,src=$HOME/.m2/settings.xml \

  -t orders-api:local .

```

Senior-вывод: secrets для private dependencies должны передаваться как BuildKit secrets, а не как `ARG`, `ENV` или copied files.

---

## Build args vs env

| Механизм        | Когда доступен          |                 Попадает в runtime? | Для чего                               |
| --------------- | ----------------------- | ----------------------------------: | -------------------------------------- |
| `ARG`           | Во время build          | Нет, если не записать в `ENV`/files | Build parameters, version, target arch |
| `ENV`           | Build + runtime image   |                                  Да | Runtime defaults                       |
| BuildKit secret | Только конкретный `RUN` |                                 Нет | Tokens, private repo credentials       |
| BuildKit ssh    | Только конкретный `RUN` |                                 Нет | Private git dependencies               |

Пример безопасного build metadata:

```dockerfile

ARG APP_VERSION=dev

ARG GIT_COMMIT=unknown



LABEL org.opencontainers.image.version=$APP_VERSION \

      org.opencontainers.image.revision=$GIT_COMMIT \

      org.opencontainers.image.source="https://github.com/example/orders-api"

```

Не надо передавать password через `ARG`.

---

## Maven production Dockerfile

Полный практичный вариант:

```dockerfile

# syntax=docker/dockerfile:1.7



ARG MAVEN_IMAGE=maven:3.9-eclipse-temurin-21

ARG RUNTIME_IMAGE=eclipse-temurin:21-jre



FROM ${MAVEN_IMAGE} AS deps

WORKDIR /workspace



COPY .mvn .mvn

COPY mvnw pom.xml ./



RUN --mount=type=cache,target=/root/.m2 \

    ./mvnw -B -q dependency:go-offline



FROM deps AS test

COPY src ./src

RUN --mount=type=cache,target=/root/.m2 \

    ./mvnw -B test



FROM deps AS build

COPY src ./src

RUN --mount=type=cache,target=/root/.m2 \

    ./mvnw -B -DskipTests package



FROM ${RUNTIME_IMAGE} AS layers

WORKDIR /layers

COPY --from=build /workspace/target/orders-api.jar app.jar

RUN java -Djarmode=tools -jar app.jar extract --layers --destination extracted



FROM ${RUNTIME_IMAGE} AS runtime

WORKDIR /app



ARG APP_VERSION=dev

ARG GIT_COMMIT=unknown



LABEL org.opencontainers.image.title="orders-api" \

      org.opencontainers.image.version=$APP_VERSION \

      org.opencontainers.image.revision=$GIT_COMMIT



RUN groupadd --system --gid 10001 app \

    && useradd --system --uid 10001 --gid 10001 --home-dir /app app



COPY --from=layers --chown=10001:10001 /layers/extracted/dependencies/ ./

COPY --from=layers --chown=10001:10001 /layers/extracted/spring-boot-loader/ ./

COPY --from=layers --chown=10001:10001 /layers/extracted/snapshot-dependencies/ ./

COPY --from=layers --chown=10001:10001 /layers/extracted/application/ ./



USER 10001:10001

EXPOSE 8080



ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75 -XX:+ExitOnOutOfMemoryError -Dfile.encoding=UTF-8"



ENTRYPOINT ["java", "org.springframework.boot.loader.launch.JarLauncher"]

```

CI usage:

```bash

docker build \

  --target runtime \

  --build-arg APP_VERSION=1.4.2 \

  --build-arg GIT_COMMIT=$(git rev-parse --short HEAD) \

  -t registry.example.com/orders-api:1.4.2 \

  -t registry.example.com/orders-api:sha-$(git rev-parse --short HEAD) \

  .

```

---

## Gradle production Dockerfile

```dockerfile

# syntax=docker/dockerfile:1.7



ARG GRADLE_IMAGE=gradle:8.10-jdk21

ARG RUNTIME_IMAGE=eclipse-temurin:21-jre



FROM ${GRADLE_IMAGE} AS deps

WORKDIR /workspace



COPY gradlew settings.gradle.kts build.gradle.kts ./

COPY gradle ./gradle



RUN --mount=type=cache,target=/home/gradle/.gradle \

    ./gradlew dependencies --no-daemon



FROM deps AS test

COPY src ./src

RUN --mount=type=cache,target=/home/gradle/.gradle \

    ./gradlew test --no-daemon



FROM deps AS build

COPY src ./src

RUN --mount=type=cache,target=/home/gradle/.gradle \

    ./gradlew bootJar --no-daemon



FROM ${RUNTIME_IMAGE} AS runtime

WORKDIR /app



RUN groupadd --system --gid 10001 app \

    && useradd --system --uid 10001 --gid 10001 --home-dir /app app



COPY --from=build --chown=10001:10001 /workspace/build/libs/orders-api.jar /app/app.jar



USER 10001:10001

EXPOSE 8080

ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75 -XX:+ExitOnOutOfMemoryError -Dfile.encoding=UTF-8"

ENTRYPOINT ["java", "-jar", "/app/app.jar"]

```

---

## Distroless runtime

Distroless image содержит runtime и минимум userland. Обычно там нет shell, package manager и debug tools.

Пример:

```dockerfile

# syntax=docker/dockerfile:1.7



FROM maven:3.9-eclipse-temurin-21 AS build

WORKDIR /workspace

COPY pom.xml .

COPY src ./src

RUN --mount=type=cache,target=/root/.m2 mvn -B -DskipTests package



FROM gcr.io/distroless/java21-debian12:nonroot AS runtime

WORKDIR /app

COPY --from=build --chown=nonroot:nonroot /workspace/target/orders-api.jar /app/app.jar

USER nonroot:nonroot

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "/app/app.jar"]

```

Плюсы:

- меньше attack surface;

- нет shell для злоумышленника;

- меньше лишних пакетов и CVE noise.

Минусы:

- нельзя `kubectl exec -it pod -- sh`;

- сложнее проверить DNS/TLS/curl внутри контейнера;

- надо заранее иметь debug strategy.

Debug strategy:

```bash

kubectl debug -it deploy/orders-api --image=nicolaka/netshoot --target=orders-api

```

Или отдельный debug pod в том же namespace/network.

> [!warning] Senior-правило

> Distroless без debug process — это хорошо для security, но плохо для incidents. Нужен заранее описанный runbook: ephemeral containers, netshoot, logs, metrics, thread dumps, actuator endpoints.

---

## Alpine caution

Alpine часто выбирают из-за размера, но для Java это не всегда лучший default.

Потенциальные проблемы:

- musl вместо glibc;

- native libraries могут вести себя иначе;

- DNS resolver нюансы;

- некоторые agents/profilers могут не поддерживать musl;

- больше hidden debugging cost.

Не значит, что Alpine запрещён. Значит, что команда должна понимать runtime differences и иметь tests.

Senior-ответ:

```text

I would not choose Alpine only because it is small. For Java services I prefer a standard JRE base such as Temurin/Corretto or a platform-approved distroless image unless there is a measured reason to use Alpine and the native library compatibility is tested.

```

---

## Healthcheck в Dockerfile vs Kubernetes probes

Dockerfile поддерживает `HEALTHCHECK`, но в Kubernetes обычно используются probes.

```dockerfile

HEALTHCHECK --interval=30s --timeout=3s --start-period=60s --retries=3 \

  CMD curl -f http://localhost:8080/actuator/health || exit 1

```

Минусы для Kubernetes:

- Kubernetes не использует Docker `HEALTHCHECK` как замену probes;

- нужен `curl` в image;

- может увеличить image и attack surface;

- health logic лучше описывать в Deployment/Helm values.

Kubernetes way:

```yaml

readinessProbe:

  httpGet:

    path: /actuator/health/readiness

    port: 8080

  initialDelaySeconds: 10

  periodSeconds: 5



livenessProbe:

  httpGet:

    path: /actuator/health/liveness

    port: 8080

  initialDelaySeconds: 30

  periodSeconds: 10

```

Senior-вывод: в Java service image Dockerfile должен обеспечить runnable runtime, а Kubernetes probes должны управлять lifecycle внутри кластера.

---

## Image tags, digests, reproducibility

Плохо:

```dockerfile

FROM eclipse-temurin:latest

```

Почему плохо:

- build сегодня и завтра может дать разные base layers;

- rollback сложнее;

- supply chain audit слабее;

- CVE analysis нестабилен.

Лучше:

```dockerfile

FROM eclipse-temurin:21-jre

```

Ещё лучше для regulated production:

```dockerfile

FROM eclipse-temurin:21-jre@sha256:...

```

Trade-off:

| Подход                | Плюсы                          | Минусы                                 |
| --------------------- | ------------------------------ | -------------------------------------- |
| Floating tag `latest` | Просто                         | Непредсказуемо                         |
| Version tag           | Баланс удобства и стабильности | Tag может быть перезаписан provider-ом |
| Digest pinning        | Максимальная reproducibility   | Нужно обновлять digest при patches     |

Production pattern:

- base image обновляется регулярно через Dependabot/Renovate;

- image scanning в CI;

- digest pinning для critical services;

- final app image тегируется immutable tag-ом: `1.4.2`, `sha-abc123`, digest;

- deploy в Kubernetes лучше делать по digest или immutable tag.

---

## SBOM, provenance, signing

Для mature CI/CD одного Dockerfile мало.

Production pipeline:

```mermaid

flowchart TD

  A[Build image] --> B[Run tests]

  B --> C[Generate SBOM]

  C --> D[Scan image]

  D --> E[Sign image]

  E --> F[Push by immutable tag]

  F --> G[Deploy by digest]

  G --> H[Runtime admission policy]

```

Что добавить в процесс:

- SBOM: список packages/dependencies;

- vulnerability scanning;

- provenance/attestation;

- image signing;

- policy gates;

- rebuild cadence;

- registry retention policy.

Инструменты зависят от платформы:

- Syft/Grype;

- Trivy;

- Cosign/Sigstore;

- Docker Scout;

- SLSA provenance;

- GitHub Actions attestations;

- Kubernetes admission policies.

---

## Multi-arch builds

Java часто portable, но base image и native dependencies могут отличаться для `amd64`/`arm64`.

Buildx:

```bash

docker buildx build \

  --platform linux/amd64,linux/arm64 \

  -t registry.example.com/orders-api:1.4.2 \

  --push .

```

Dockerfile args:

```dockerfile

ARG TARGETPLATFORM

ARG BUILDPLATFORM



FROM --platform=$BUILDPLATFORM maven:3.9-eclipse-temurin-21 AS build

```

Senior-нюансы:

- tests должны проходить на целевой архитектуре или хотя бы smoke tests;

- native libraries и agents могут быть architecture-specific;

- multi-arch manifest должен быть проверен;

- CI cache для разных architectures может отличаться;

- Kubernetes nodes могут быть смешанными.

---

## Debugging image build

Полезные команды:

```bash

# Build with plain logs

docker build --progress=plain -t orders-api:debug .



# Build specific stage

docker build --target build -t orders-api:build .



# Inspect image layers

docker history orders-api:debug



# Inspect config

docker image inspect orders-api:debug



# Run with shell if image has shell

docker run --rm -it --entrypoint sh orders-api:debug



# Check user

docker run --rm orders-api:debug id



# Check Java version

docker run --rm orders-api:debug java -version

```

BuildKit cache debugging:

```bash

docker buildx du



docker builder prune



docker buildx build --no-cache -t orders-api:nocache .

```

Check image filesystem:

```bash

docker create --name inspect orders-api:debug

mkdir -p /tmp/orders-image

docker export inspect | tar -tv | less

docker rm inspect

```

---

## Runtime debugging

Run locally:

```bash

docker run --rm -p 8080:8080 orders-api:local

```

Pass env:

```bash

docker run --rm -p 8080:8080 \

  -e SPRING_PROFILES_ACTIVE=local \

  -e JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75" \

  orders-api:local

```

Check memory limits:

```bash

docker run --rm --memory=512m orders-api:local java -XshowSettings:system -version

```

Kubernetes debugging:

```bash

kubectl get pods -l app=orders-api

kubectl describe pod orders-api-abc123

kubectl logs orders-api-abc123

kubectl exec -it orders-api-abc123 -- java -version

kubectl exec -it orders-api-abc123 -- printenv | sort

```

For distroless:

```bash

kubectl debug -it pod/orders-api-abc123 --image=nicolaka/netshoot --target=orders-api

```

---

## Production case

Симптом: после перехода на multi-stage Dockerfile сервис `payments-api` стал падать в Kubernetes при обращении к OAuth2 provider. Локально fat jar запускался нормально. В кластере readiness была красной, logs показывали `PKIX path building failed` при загрузке JWKS.

Новый Dockerfile:

```dockerfile

FROM maven:3.9-eclipse-temurin-21 AS build

WORKDIR /workspace

COPY . .

RUN mvn package -DskipTests



FROM debian:bookworm-slim

WORKDIR /app

COPY --from=build /workspace/target/payments-api.jar app.jar

ENTRYPOINT ["java", "-jar", "/app/app.jar"]

```

Проблемы:

1. Final stage взяли `debian:bookworm-slim`, но Java runtime там вообще не был установлен.

2. После быстрой правки на custom JRE забыли CA certificates.

3. Image запускался от root.

4. `.dockerignore` отсутствовал, build context включал `.env` и local dumps.

5. `COPY . .` ломал cache при любом изменении.

6. Tests были пропущены.

7. Artifact копировался wildcard-ом и иногда в image попадал `original-*.jar`.

Как диагностировали:

```bash

docker build --progress=plain -t payments-api:broken .

docker run --rm payments-api:broken java -version

docker run --rm payments-api:broken ls -la /app

kubectl logs deploy/payments-api

kubectl describe pod -l app=payments-api

```

Проверка TLS:

```bash

kubectl debug -it deploy/payments-api --image=nicolaka/netshoot --target=payments-api

openssl s_client -connect auth.example.com:443 -servername auth.example.com -showcerts

```

Root cause: Dockerfile был оптимизирован только по размеру, без проверки runtime requirements. В final image не было корректного Java runtime/CA certificates, а build context был грязным.

Фикс:

```dockerfile

# syntax=docker/dockerfile:1.7



FROM maven:3.9-eclipse-temurin-21 AS build

WORKDIR /workspace



COPY .mvn .mvn

COPY mvnw pom.xml ./

RUN --mount=type=cache,target=/root/.m2 ./mvnw -B -q dependency:go-offline



COPY src ./src

RUN --mount=type=cache,target=/root/.m2 ./mvnw -B test package



FROM eclipse-temurin:21-jre AS runtime

WORKDIR /app



RUN groupadd --system --gid 10001 app \

    && useradd --system --uid 10001 --gid 10001 --home-dir /app app



COPY --from=build --chown=10001:10001 /workspace/target/payments-api.jar /app/app.jar



USER 10001:10001

EXPOSE 8080

ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75 -XX:+ExitOnOutOfMemoryError -Dfile.encoding=UTF-8"

ENTRYPOINT ["java", "-jar", "/app/app.jar"]

```

Дополнительно:

- добавили `.dockerignore`;

- добавили image scanning в CI;

- запретили `latest` в production;

- добавили smoke test внутри контейнера;

- добавили SBOM;

- стали деплоить immutable tags;

- для distroless завели отдельный debug runbook.

---

## Что упускают на Middle, но обязаны знать на Senior

1. Multi-stage — это не только размер image. Это build/runtime isolation, security boundary, cache strategy и supply-chain hygiene.

2. `COPY . .` почти всегда плохой default для Java production. Он ломает cache и часто тащит лишнее в build context.

3. `.dockerignore` — security feature, а не cosmetic file. Без него secrets/dumps/logs могут попасть builder-у.

4. BuildKit cache mount ускоряет Maven/Gradle, но cache не является частью final image и должен быть правильно настроен в CI.

5. `ARG` не подходит для secrets. Для private dependencies нужны BuildKit secrets/SSH mounts или CI-native credentials.

6. Маленький image может сломать TLS, fonts, timezone, DNS, native libraries и debugging.

7. Distroless требует debug strategy заранее. Нельзя в incident впервые обнаружить, что в контейнере нет shell.

8. Non-root user в Dockerfile должен совпадать с Kubernetes `securityContext`, file ownership и writable dirs.

9. Spring Boot layered jar может ускорить push/pull/rebuild, но надо правильно extract layers и entrypoint.

10. Reproducibility требует pinning, immutable tags, SBOM, signing, scanning и rebuild cadence. Dockerfile сам по себе не гарантирует reproducible build.

---

## Типичные ошибки и антипаттерны

### 1. `COPY . .` перед dependency resolution

Плохо:

```dockerfile

COPY . .

RUN mvn package

```

Почему ломается: любое изменение invalidates expensive dependency/build layers.

Лучше:

```dockerfile

COPY pom.xml .

COPY .mvn .mvn

COPY mvnw .

RUN --mount=type=cache,target=/root/.m2 ./mvnw dependency:go-offline

COPY src ./src

RUN --mount=type=cache,target=/root/.m2 ./mvnw package

```

---

### 2. Тащить Maven/Gradle в runtime image

Плохо:

```dockerfile

FROM maven:3.9-eclipse-temurin-21

WORKDIR /app

COPY . .

RUN mvn package

CMD ["java", "-jar", "target/app.jar"]

```

Почему ломается: final image содержит Maven, source code, build cache, test deps и лишнюю attack surface.

Лучше: build stage + runtime stage.

---

### 3. Запуск от root

Плохо:

```dockerfile

FROM eclipse-temurin:21-jre

COPY app.jar /app/app.jar

ENTRYPOINT ["java", "-jar", "/app/app.jar"]

```

Лучше:

```dockerfile

RUN groupadd --system --gid 10001 app \

    && useradd --system --uid 10001 --gid 10001 app

COPY --chown=10001:10001 app.jar /app/app.jar

USER 10001:10001

```

---

### 4. Secret через `ARG`

Плохо:

```dockerfile

ARG TOKEN

RUN curl -H "Authorization: Bearer $TOKEN" https://repo.example.com/private.jar -o lib.jar

```

Лучше:

```dockerfile

RUN --mount=type=secret,id=repo_token \

    TOKEN=$(cat /run/secrets/repo_token) && \

    curl -H "Authorization: Bearer ${TOKEN}" https://repo.example.com/private.jar -o lib.jar

```

---

### 5. `latest` в base image

Плохо:

```dockerfile

FROM eclipse-temurin:latest

```

Лучше:

```dockerfile

FROM eclipse-temurin:21-jre

```

Для strict production:

```dockerfile

FROM eclipse-temurin:21-jre@sha256:...

```

---

### 6. Слепой distroless без debugging

Плохо:

```dockerfile

FROM gcr.io/distroless/java21-debian12

COPY app.jar /app/app.jar

ENTRYPOINT ["java", "-jar", "/app/app.jar"]

```

Само по себе не плохо. Плохо — без runbook и tools:

- как проверить DNS?

- как проверить TLS?

- как снять thread dump?

- как проверить filesystem?

- как debug-ить network namespace?

Лучше: distroless + documented ephemeral container debug flow.

---

### 7. Wildcard artifact copy

Плохо:

```dockerfile

COPY --from=build /workspace/target/*.jar app.jar

```

Почему ломается: в `target` может быть `original-app.jar`, `sources.jar`, несколько modules.

Лучше:

```dockerfile

COPY --from=build /workspace/target/orders-api.jar /app/app.jar

```

Или Maven finalName:

```xml

<build>

  <finalName>orders-api</finalName>

</build>

```

---

### 8. Ставить packages без cleanup

Плохо:

```dockerfile

RUN apt-get update && apt-get install -y curl

```

Лучше:

```dockerfile

RUN apt-get update \

    && apt-get install -y --no-install-recommends curl ca-certificates \

    && rm -rf /var/lib/apt/lists/*

```

Ещё лучше: не ставить curl в runtime image, если он нужен только для build/debug.

---

### 9. Runtime config baked into image

Плохо:

```dockerfile

ENV SPRING_DATASOURCE_URL=jdbc:postgresql://prod-db:5432/orders

ENV SPRING_DATASOURCE_PASSWORD=prod-password

```

Почему ломается:

- image становится environment-specific;

- secrets попадают в image history/config;

- rollback/rotation сложнее;

- один image нельзя безопасно использовать в dev/stage/prod.

Лучше: runtime config через Kubernetes ConfigMap/Secret/External Secrets.

---

### 10. Нет smoke test image

Плохо: image собрался, но никто не проверил, что он реально стартует.

Лучше:

```bash

docker run --rm -d --name orders-api-test -p 8080:8080 orders-api:ci

sleep 20

curl -f http://localhost:8080/actuator/health/readiness

docker rm -f orders-api-test

```

---

## Практика руками

1. Создай простой Spring Boot REST service и собери его в один-stage Dockerfile. Сравни размер image с multi-stage вариантом.

2. Напиши Maven multi-stage Dockerfile: `build` + `runtime`. Проверь, что в final image нет Maven.

```bash

docker run --rm orders-api:local mvn -version

```

Ожидаемый результат: `mvn` не найден.

3. Добавь `.dockerignore`. Проверь, что `.git`, `.env`, `target`, `.idea` не попадают в build context.

4. Переставь `COPY pom.xml` выше `COPY src`. Измени Java-класс и посмотри, какие layers rebuild-ятся.

5. Включи BuildKit cache mount для Maven/Gradle. Сравни время первого и второго build.

6. Добавь non-root user. Проверь:

```bash

docker run --rm orders-api:local id

```

7. Сделай Spring Boot layered jar Dockerfile. Проверь `docker history`, какие layers меняются после изменения одного controller class.

8. Собери distroless image и попробуй `docker run --entrypoint sh`. Проверяемый результат: shell отсутствует. Затем пропиши debug strategy через Kubernetes ephemeral container.

9. Добавь image labels: version, git commit, source. Проверь через `docker image inspect`.

10. Добавь smoke test в CI: container start + readiness endpoint.

11. Собери multi-arch image через `docker buildx build --platform linux/amd64,linux/arm64`.

12. Попробуй private Maven repository через BuildKit secret, не через `ARG`.

---

## Interview questions

1. Что такое multi-stage Dockerfile?

2. Чем build stage отличается от runtime stage?

3. Почему нельзя использовать Maven image как production runtime?

4. Как порядок `COPY` влияет на Docker layer cache?

5. Зачем нужен `.dockerignore`?

6. Что такое BuildKit cache mount?

7. Почему `ARG` нельзя использовать для secrets?

8. Как безопасно передать Maven settings.xml во время build?

9. Почему final image должен запускаться от non-root user?

10. Какие проблемы могут быть с distroless image?

11. Почему Alpine не всегда хороший default для Java?

12. Что такое Spring Boot layered jar?

13. Чем Dockerfile `HEALTHCHECK` отличается от Kubernetes probes?

14. Почему `latest` — плохой tag для production?

15. Как сделать image reproducible насколько возможно?

16. Что такое image digest?

17. Как ты организуешь Docker build в CI/CD?

18. Как уменьшить image size без потери operability?

19. Что должно быть в final Java runtime image?

20. Как debug-ить container, если в нём нет shell?

---

## 50 follow-up questions

1. Что делает каждая инструкция `FROM` в multi-stage Dockerfile?

2. Как назвать stage и зачем это нужно?

3. Чем `COPY --from=build` отличается от обычного `COPY`?

4. Что произойдёт, если stage не используется final image?

5. Почему build dependencies не попадают в runtime stage?

6. Как Docker определяет cache hit для `RUN` instruction?

7. Почему изменение `pom.xml` должно invalidated dependency layer?

8. Почему изменение `src` не должно заново качать зависимости?

9. Что делает `dependency:go-offline`?

10. Почему `dependency:go-offline` не всегда скачивает абсолютно всё?

11. Какие есть проблемы с Maven SNAPSHOT dependencies и Docker cache?

12. Как cache mount отличается от обычного layer cache?

13. Где хранится BuildKit cache?

14. Как экспортировать cache в registry для CI?

15. Почему CI без cache может собирать image медленно?

16. Почему `.dockerignore` влияет на security?

17. Что такое build context?

18. Почему secret может утечь, даже если его не скопировали в final image?

19. Почему `ARG SECRET` опасен?

20. Как работает `RUN --mount=type=secret`?

21. Как работает `RUN --mount=type=ssh`?

22. Что лучше: JDK или JRE в runtime image?

23. Когда всё же нужен JDK в runtime?

24. Какие debugging tools можно оставить в runtime, а какие лучше вынести?

25. Почему distroless уменьшает attack surface?

26. Почему distroless усложняет incident response?

27. Как снять thread dump в container?

28. Как проверить TLS из distroless app Pod?

29. Почему CA certificates могут отсутствовать?

30. Как добавить custom CA certificate в Java truststore?

31. Почему timezone data может быть важна?

32. Почему fonts могут быть нужны Java backend-у?

33. Что такое `USER 10001:10001`?

34. Почему `COPY --chown` важен?

35. Что будет, если non-root user не может писать в `/tmp`?

36. Как совместить Dockerfile `USER` и Kubernetes `securityContext`?

37. Что такое read-only root filesystem?

38. Какие директории Java app может хотеть писать?

39. Что такое Spring Boot layertools/tools jar mode?

40. Почему layered jar улучшает Docker cache?

41. Что такое OCI labels?

42. Почему image tags должны быть immutable?

43. Чем tag отличается от digest?

44. Как работает multi-arch image manifest?

45. Какие проблемы могут быть с arm64?

46. Что такое SBOM?

47. Что такое image signing?

48. Почему Docker image не гарантирует reproducible build?

49. Как настроить rebuild cadence для base image CVEs?

50. Как объяснить путь от Java source code до Pod, запущенного в Kubernetes?

---

## Senior answer (30-60 секунд на собесе)

Multi-stage Dockerfile позволяет разделить build environment и runtime environment. В Java backend я обычно использую Maven/Gradle + JDK stage для сборки и отдельный JRE или distroless runtime stage, куда копируется только готовый jar или Spring Boot layers.

Это уменьшает image size и attack surface, но главная ценность не только в размере. Правильный Dockerfile должен эффективно использовать layer cache, не тащить secrets и source code в runtime, запускать процесс от non-root user, иметь понятный JVM runtime, корректные CA certificates/timezone, immutable tags, SBOM/scanning/signing в CI и debug strategy для Kubernetes.

Типичные ошибки: `COPY . .` перед dependency resolution, запуск от root, `latest`, secrets через `ARG`, отсутствие `.dockerignore`, слепой distroless без runbook и ожидание, что Dockerfile сам решает production security.

---

## Шпаргалка на 30 секунд

- Multi-stage = build tools в build stage, только app/runtime в final image.

- Для Java: JDK/Maven/Gradle на build, JRE/distroless на runtime.

- `COPY pom.xml`/`build.gradle` отдельно от `src`, чтобы cache работал.

- BuildKit cache mount ускоряет Maven/Gradle.

- `.dockerignore` защищает от мусора и secret leaks.

- Не передавать secrets через `ARG`/`ENV`; использовать BuildKit secrets.

- Final image: non-root, минимальный, но с нужными CA/timezone/runtime libs.

- Не использовать `latest` в production.

- Distroless нужен вместе с debug runbook.

- Dockerfile — часть CI/CD supply chain: scan, SBOM, sign, immutable tags.

---

## Что почитать дальше

1. [Docker Docs — Multi-stage builds](https://docs.docker.com/build/building/multi-stage/) — официальный reference по нескольким `FROM`, stage names и `COPY --from`.

2. [Docker Docs — Multi-stage builds tutorial](https://docs.docker.com/get-started/docker-concepts/building-images/multi-stage-builds/) — короткое объяснение, почему multi-stage уменьшает image size и attack surface.

3. [Docker Docs — Optimize cache usage in builds](https://docs.docker.com/build/cache/optimize/) — cache mounts, bind mounts и порядок layers.

4. [Docker Docs — BuildKit](https://docs.docker.com/build/buildkit/) — почему BuildKit быстрее legacy builder и какие возможности даёт.

5. [Docker Docs — Cache storage backends](https://docs.docker.com/build/cache/backends/) — external cache для CI/CD.

6. [Spring Boot Docs — Efficient Container Images](https://docs.spring.io/spring-boot/reference/packaging/container-images/efficient-images.html) — Spring Boot layered jar и layer index.

7. [Spring Boot Docs — Dockerfiles](https://docs.spring.io/spring-boot/reference/packaging/container-images/dockerfiles.html) — официальный Dockerfile flow для Spring Boot jar layers.

8. [Docker Blog — Understanding the Docker USER instruction](https://www.docker.com/blog/understanding-the-docker-user-instruction/) — почему non-root user важен и зачем UID/GID.

9. [GoogleContainerTools Distroless](https://github.com/GoogleContainerTools/distroless) — runtime images без package manager/shell.

10. [Hadolint](https://github.com/hadolint/hadolint) — Dockerfile linter для CI.

11. [Trivy](https://github.com/aquasecurity/trivy) — scanning image/dependencies/misconfig.

12. [Sigstore Cosign](https://docs.sigstore.dev/cosign/) — image signing и verification.

13. [Syft](https://github.com/anchore/syft) — SBOM generation.

14. [Grype](https://github.com/anchore/grype) — vulnerability scanner по SBOM/images.

15. YouTube-направление: `Docker multi-stage builds Java Spring Boot BuildKit cache` — для визуальной практики Maven/Gradle cache и layered jar.

---

## Недостающие смежные темы

- [[11_Docker_Kubernetes_DevOps/Docker Production Images|Docker Production Images]] — общие production-практики: distroless, non-root, SBOM, signing, scanning, immutable tags.

- [[11_Docker_Kubernetes_DevOps/Docker Compose|Docker Compose]] — local development и отличие dev image от production image.

- [[11_Docker_Kubernetes_DevOps/CI CD for Java|CI CD for Java]] — image build, tests, cache, scan, sign, push, deploy by digest.

- [[11_Docker_Kubernetes_DevOps/Kubernetes Deployment Service Ingress|Kubernetes Deployment Service Ingress]] — как image попадает в Deployment и как rollout связан с image tag/digest.

- [[11_Docker_Kubernetes_DevOps/Kubernetes ConfigMap Secret|Kubernetes ConfigMap Secret]] — почему runtime config/secrets не должны быть baked into image.

- [[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]] — health/readiness/liveness лучше задавать на уровне Kubernetes, а не Dockerfile-only.

- [[11_Docker_Kubernetes_DevOps/Linux Networking TLS|Linux Networking TLS]] — CA certificates, DNS, TLS и debugging в контейнере.

- [[06_Spring_Enterprise/Spring Boot Autoconfiguration|Spring Boot Autoconfiguration]] — property source order, `JAVA_TOOL_OPTIONS`, env vars и external config.

- [[12_Observability_Production/Observability Master Map|Observability Master Map]] — logs stdout/stderr, metrics, traces, image metadata, deployment correlation.
