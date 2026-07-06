---
type: skill
area: Platform
level: senior
status: repeat
current_score: 3
target_score: 4
priority: P1
review: 2026-07-03
tags:
  - senior
  - java-backend
  - platform
related:
---

  - "[[11_Docker_Kubernetes_DevOps/CI CD for Java|CI CD for Java]]"

  - "[[06_Spring_Enterprise/Testcontainers|Testcontainers]]"

  - "[[06_Spring_Enterprise/Spring Boot Autoconfiguration|Spring Boot Autoconfiguration]]"

  - "[[06_Spring_Enterprise/Spring Testing Strategy|Spring Testing Strategy]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]]"

  - "[[12_Observability_Production/Observability Master Map|Observability Master Map]]"

---

# Docker Compose

## TL;DR

Docker Compose — это локальный orchestrator для multi-container окружений: приложение, БД, Redis, Kafka, mock-сервисы, observability stack. Для Senior Java Backend важно не просто написать `compose.yml`, а понимать readiness, networking, volumes, profiles, env precedence, healthchecks и отличие dev/CI окружения от production.

Главное правило: `depends_on` задаёт порядок старта, но сам по себе не означает, что сервис уже готов принимать запросы. Готовность надо выражать через `healthcheck`, retry/backoff в приложении и нормальные readiness probes уже в Kubernetes.

---

## Mental model

Docker Compose — это не «мини-Kubernetes», а монтажный щит на рабочем столе инженера.

На щите есть автоматы: `app`, `postgres`, `redis`, `kafka`, `prometheus`. Compose умеет включить автоматы в нужном порядке, соединить их проводами в одну сеть, подключить постоянные накопители через volumes и вывести несколько портов наружу на хост.

Но Compose не гарантирует, что лампа за автоматом уже прогрелась. Если автомат `postgres` включился, это значит только: процесс контейнера запущен. Это не значит, что PostgreSQL уже принимает подключения, применил init scripts, поднял WAL, восстановился после crash и готов к migrations. Для этого нужен `healthcheck` и ожидание состояния `service_healthy`.

Где метафора ломается так же, как реальный механизм:

- включённый автомат не равен готовому сервису — `container started != service ready`;

- провод внутри щита не равен открытому порту наружу — service name доступен внутри Docker network, но не обязательно с host machine;

- выключить автомат не значит стереть диск — named volume переживает `docker compose down` без `-v`;

- два одинаковых щита с одинаковым именем проекта могут конфликтовать по ports, volumes и networks;

- монтажный щит удобен для стенда, но не управляет fleet production-сервисов как Kubernetes.

> [!warning] Senior-формулировка

> Docker Compose хорош для local dev, integration demos, smoke окружений и простых single-host setups. Для production orchestration на нескольких нодах нужны Kubernetes, Nomad, ECS или другой orchestrator с scheduling, rollout, self-healing, secrets, policy и observability.

---

## Как это работает внутри

Compose читает YAML-файл, строит application model из `services`, `networks`, `volumes`, `configs`, `secrets`, `profiles`, затем вызывает Docker Engine API для создания network, volumes, images и containers. Современная команда — `docker compose`, а не старый Python-бинарь `docker-compose`.

> [!info] Версия

> В этой заметке подразумевается Docker Compose V2 CLI plugin и Compose Specification. Верхний ключ `version:` в compose-файле сейчас считается obsolete: Compose валидирует файл по актуальной schema, а `version` оставлен только для backward compatibility.

```mermaid

flowchart TD

  A[compose.yml] --> B[Compose CLI V2]

  B --> C[Parse and merge files]

  C --> D[Resolve env and profiles]

  D --> E[Build or pull images]

  E --> F[Create network]

  F --> G[Create volumes]

  G --> H[Create containers]

  H --> I[Start by dependency order]

  I --> J[Healthchecks and logs]

  J --> K[Stop and remove]

```

Базовая структура:

```yaml

name: orders-local



services:

  app:

    build:

      context: .

      dockerfile: Dockerfile

    ports:

      - "8080:8080"

    environment:

      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/orders

      SPRING_DATASOURCE_USERNAME: app

      SPRING_DATASOURCE_PASSWORD: app

    depends_on:

      postgres:

        condition: service_healthy

    networks:

      - backend



  postgres:

    image: postgres:17-alpine

    environment:

      POSTGRES_DB: orders

      POSTGRES_USER: app

      POSTGRES_PASSWORD: app

    ports:

      - "5432:5432"

    volumes:

      - postgres_data:/var/lib/postgresql/data

    healthcheck:

      test: ["CMD-SHELL", "pg_isready -U app -d orders"]

      interval: 5s

      timeout: 3s

      retries: 20

      start_period: 10s

    networks:

      - backend



networks:

  backend:



volumes:

  postgres_data:

```

> [!danger] Не добавляй `version: "3.8"`

> В Compose V2 это даёт предупреждение и не управляет реальной schema. Начинай с `name:`, `services:`, `networks:`, `volumes:`.

Ключевые элементы:

| Элемент       | Что делает                                  | Senior-нюанс                                                        |
| ------------- | ------------------------------------------- | ------------------------------------------------------------------- |
| `services`    | Описывает контейнеры приложения             | Service name становится DNS-именем внутри network                   |
| `image`       | Берёт готовый image из registry/local cache | Pin by tag/digest важен для repeatability                           |
| `build`       | Собирает image из Dockerfile                | Build context может случайно тащить гигабайты без `.dockerignore`   |
| `ports`       | Публикует container port на host            | `8080:8080` нужен снаружи, но не нужен для связи service-to-service |
| `expose`      | Документирует внутренний port               | Не публикует порт на host                                           |
| `environment` | Передаёт env variables в container          | Не хранить production secrets в compose-файле                       |
| `env_file`    | Загружает переменные из файла               | Удобно для local, опасно коммитить secrets                          |
| `volumes`     | Монтирует named volume или bind mount       | `down` не удаляет named volumes без `-v`                            |
| `networks`    | Создаёт изоляцию и DNS между services       | Service discovery идёт по service name                              |
| `depends_on`  | Задаёт dependency order                     | Без healthcheck это не readiness                                    |
| `healthcheck` | Проверяет состояние container/service       | Должен проверять реальную готовность, не просто pid                 |
| `profiles`    | Включает опциональные services              | Удобно для debug/admin/observability                                |
| `restart`     | Политика рестарта контейнера                | Не заменяет orchestrator-level healing                              |

---

### Startup order и readiness

Compose умеет стартовать и останавливать containers в dependency order. Но dependency order — это только порядок действий CLI, а не гарантия бизнес-готовности.

Плохо:

```yaml

services:

  app:

    image: my-app:local

    depends_on:

      - postgres

  postgres:

    image: postgres:17-alpine

```

Почему плохо: `app` стартует после запуска container `postgres`, но PostgreSQL может ещё не принимать connections.

Лучше:

```yaml

services:

  app:

    image: my-app:local

    depends_on:

      postgres:

        condition: service_healthy

  postgres:

    image: postgres:17-alpine

    healthcheck:

      test: ["CMD-SHELL", "pg_isready -U app -d orders"]

      interval: 5s

      timeout: 3s

      retries: 20

      start_period: 10s

```

> [!tip] Но healthcheck не отменяет retry в приложении

> Даже если Compose дождался `service_healthy`, сеть может мигнуть, БД может перезапуститься, Kafka может ребаланситься. Java-приложение всё равно должно иметь connection retry/backoff, sane timeouts и нормальное fail-fast поведение.

---

### Networking

По умолчанию Compose создаёт default network для проекта. Каждый service получает DNS-имя по имени service: `postgres`, `redis`, `kafka`, `app`.

```mermaid

flowchart LR

  H[Host machine] -->|localhost:8080| A[app container]

  A -->|postgres:5432| P[postgres container]

  A -->|redis:6379| R[redis container]

  A -->|kafka:9092| K[kafka container]

```

Частая ошибка: внутри контейнера писать `localhost:5432` для базы. Внутри `app` контейнера `localhost` — это сам `app`, а не host и не `postgres`. Надо писать `postgres:5432`.

| Откуда идёт запрос   | Куда надо идти          | Правильный адрес                                  |
| -------------------- | ----------------------- | ------------------------------------------------- |
| Host browser/curl    | App container           | `localhost:8080` если есть `ports: "8080:8080"`   |
| App container        | Postgres container      | `postgres:5432`                                   |
| App container        | Redis container         | `redis:6379`                                      |
| Container            | Service на host machine | `host.docker.internal` на Docker Desktop          |
| Один compose project | Другой compose project  | Нужна shared external network или published ports |

---

### Volumes

Volume — это не backup, а persistent storage, которым управляет Docker.

```yaml

services:

  postgres:

    image: postgres:17-alpine

    volumes:

      - postgres_data:/var/lib/postgresql/data

volumes:

  postgres_data:

```

Команды:

```bash

docker compose down

# containers/network удалены, named volume остался



docker compose down -v

# containers/network и named volumes удалены



docker volume ls



docker volume inspect orders-local_postgres_data

```

> [!danger] Production-риск

> Если разработчик говорит «я сделал down/up, почему старые данные остались», почти всегда причина в named volume. Если говорит «я сделал down -v и потерял данные», причина тоже в volume ownership.

---

### Profiles и override files

Profiles нужны, чтобы не держать все auxiliary services включёнными всегда.

```yaml

services:

  app:

    build: .

    ports:

      - "8080:8080"



  postgres:

    image: postgres:17-alpine



  pgadmin:

    image: dpage/pgadmin4:latest

    profiles: ["debug"]

    ports:

      - "5050:80"

```

Команды:

```bash

docker compose up -d

# app + postgres



docker compose --profile debug up -d

# app + postgres + pgadmin

```

Override files помогают держать base config чистым:

```bash

docker compose -f compose.yml -f compose.local.yml up -d



docker compose -f compose.yml -f compose.ci.yml config

```

> [!info] Senior-подход

> Base compose должен описывать stable dependency graph. Local overrides добавляют debug ports, bind mounts, admin UI, extra logging. CI overrides убирают лишнее, фиксируют tags и добавляют healthchecks/wait strategy.

---

### Spring Boot integration

Spring Boot умеет development-time Docker Compose support: приложение может поднять services из compose-файла при локальном запуске и автоматически создать connection details для поддерживаемых сервисов.

Типичный dependency:

```xml

<dependency>

  <groupId>org.springframework.boot</groupId>

  <artifactId>spring-boot-docker-compose</artifactId>

  <scope>runtime</scope>

  <optional>true</optional>

</dependency>

```

Минимальный local compose:

```yaml

services:

  postgres:

    image: postgres:17-alpine

    environment:

      POSTGRES_DB: orders

      POSTGRES_USER: app

      POSTGRES_PASSWORD: app

    ports:

      - "5432"

```

Настройки:

```properties

spring.docker.compose.enabled=true

spring.docker.compose.file=compose.yml

spring.docker.compose.lifecycle-management=start-and-stop

spring.docker.compose.profiles.active=debug

```

| Сценарий          | Что выбрать                                           | Почему                                                       |
| ----------------- | ----------------------------------------------------- | ------------------------------------------------------------ |
| Local dev         | Docker Compose или Spring Boot Docker Compose support | Быстро поднять Postgres/Redis/Kafka рядом с app              |
| Integration tests | [[06_Spring_Enterprise/Testcontainers|Testcontainers]]                                    | Изоляция на тест, dynamic ports, clean lifecycle             |
| CI smoke          | Docker Compose допустим                               | Удобно проверить packaged app + реальные dependencies        |
| Production        | Kubernetes/ECS/Nomad                                  | Нужны rollout, scaling, policy, secrets, probes, autoscaling |

---

## Senior answer (30-60 секунд на собесе)

Docker Compose — это инструмент для описания и запуска multi-container окружения через один YAML-файл. В Java backend я использую его в основном для local development, demos, smoke окружений и иногда CI, когда нужно поднять приложение вместе с Postgres, Redis, Kafka, mock services и observability.

Под капотом Compose парсит compose model, создаёт Docker networks, volumes и containers через Docker Engine, даёт service discovery по service name внутри network и управляет lifecycle командой `docker compose up/down`. Важный production-level нюанс: `depends_on` управляет порядком запуска, но не readiness; для этого нужны `healthcheck`, `condition: service_healthy` и retry/backoff в самом приложении.

Ломается обычно на неправильном `localhost`, потерянных или неожиданно сохранённых volumes, секретах в YAML, unpinned images, конфликтующих ports, медленном startup dependencies и попытке использовать Compose как production orchestrator. Trade-off: Compose очень быстрый и понятный для локального стенда, но не даёт полноценного scheduling, rollout, self-healing, secret management и multi-node orchestration. Не стоит использовать его как замену Kubernetes для серьёзного production.

---

## Production case

Симптом: после перехода команды на Docker Compose для local/CI окружения integration smoke tests стали flaky. Примерно 1 из 8 прогонов падал на старте приложения с ошибкой подключения к PostgreSQL или Flyway migration failure.

Первичный compose выглядел так:

```yaml

services:

  app:

    build: .

    ports:

      - "8080:8080"

    environment:

      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/orders

      SPRING_DATASOURCE_USERNAME: app

      SPRING_DATASOURCE_PASSWORD: app

    depends_on:

      - postgres

  postgres:

    image: postgres:17-alpine

    environment:

      POSTGRES_DB: orders

      POSTGRES_USER: app

      POSTGRES_PASSWORD: app

```

Гипотезы:

- `postgres` container не успевает стать ready;

- Flyway стартует раньше, чем DB принимает подключения;

- image иногда скачивается дольше;

- CI runner перегружен, startup time плавает;

- connection pool слишком быстро сдаётся.

Как проверяли:

```bash

docker compose ps



docker compose logs -f postgres



docker compose logs -f app



docker compose events



docker inspect --format='{{json .State.Health}}' project-postgres-1

```

Root cause: `depends_on` в короткой форме гарантировал только порядок запуска container, но не готовность PostgreSQL. На быстрых машинах всё проходило, на загруженном CI PostgreSQL ещё выполнял init, а app уже запускал Flyway.

Фикс compose:

```yaml

services:

  app:

    build: .

    ports:

      - "8080:8080"

    environment:

      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/orders

      SPRING_DATASOURCE_USERNAME: app

      SPRING_DATASOURCE_PASSWORD: app

    depends_on:

      postgres:

        condition: service_healthy

  postgres:

    image: postgres:17-alpine

    environment:

      POSTGRES_DB: orders

      POSTGRES_USER: app

      POSTGRES_PASSWORD: app

    healthcheck:

      test: ["CMD-SHELL", "pg_isready -U app -d orders"]

      interval: 5s

      timeout: 3s

      retries: 20

      start_period: 10s

```

Фикс приложения:

```properties

spring.datasource.hikari.initialization-fail-timeout=60000

spring.datasource.hikari.connection-timeout=5000

spring.flyway.connect-retries=20

spring.flyway.connect-retries-interval=2s

```

Как предотвратили повтор:

- добавили обязательный healthcheck для каждой stateful dependency;

- добавили `docker compose config` в CI, чтобы ловить ошибки merge/override;

- запретили короткий `depends_on` для DB/Kafka/Redis в code review;

- добавили smoke step: `/actuator/health/readiness` должен быть `UP` до запуска тестов;

- вынесли dev-only UI в profile `debug`, чтобы CI не тащил лишние services;

- для integration tests перешли на [[06_Spring_Enterprise/Testcontainers|Testcontainers]], а Compose оставили для local dev и full-stack demo.

---

## Что упускают на Middle, но обязаны знать на Senior

1. `depends_on` не означает readiness. Нужен `healthcheck` и `condition: service_healthy`, а приложение всё равно должно иметь retry/backoff.

2. `localhost` внутри контейнера — это сам контейнер. Для service-to-service связи используются DNS-имена services внутри Compose network: `postgres`, `redis`, `kafka`.

3. `ports` и internal networking — разные вещи. Если `app` ходит в `postgres`, publishing `5432:5432` не нужен; он нужен только host machine.

4. Named volumes живут дольше контейнеров. `docker compose down` не удаляет volume, `docker compose down -v` удаляет. Это влияет на reproducibility, migrations и «почему тесты проходят только у меня».

5. Top-level `version:` больше не нужен в Compose V2. Senior должен знать, что старые snippets с `version: "3.8"` сейчас дают obsolete warning.

6. Compose profiles и override files должны быть частью стратегии окружений. Не надо копировать три почти одинаковых compose-файла для local/debug/ci, если можно держать base + override/profile.

7. Compose не решает production orchestration. Нет полноценного scheduler, rollout strategy, HPA, PodDisruptionBudget, NetworkPolicy, ExternalSecrets, cluster-level healing и multi-node placement.

8. Healthcheck должен проверять реальную готовность. `curl localhost:8080` может быть недостаточно, если приложение подняло HTTP port, но ещё не готово обрабатывать traffic из-за migrations/cache warmup/Kafka rebalance.

9. Build context и `.dockerignore` влияют на скорость CI. Один случайно добавленный `target/`, `.git/`, `node_modules/` или дамп БД может раздуть build context на гигабайты.

10. Secrets в Compose — отдельная тема. Для local можно использовать `.env`, но production secrets нельзя держать в git-репозитории или plain YAML.

---

## Типичные ошибки и антипаттерны

### 1. `depends_on` без healthcheck

Плохо:

```yaml

services:

  app:

    image: orders-app:local

    depends_on:

      - postgres

  postgres:

    image: postgres:17-alpine

```

Почему ломается: `postgres` container started, но DB process ещё не ready.

Хорошо:

```yaml

services:

  app:

    image: orders-app:local

    depends_on:

      postgres:

        condition: service_healthy

  postgres:

    image: postgres:17-alpine

    healthcheck:

      test: ["CMD-SHELL", "pg_isready -U app -d orders"]

      interval: 5s

      timeout: 3s

      retries: 20

      start_period: 10s

```

---

### 2. `localhost` внутри контейнера

Плохо:

```yaml

services:

  app:

    environment:

      SPRING_DATASOURCE_URL: jdbc:postgresql://localhost:5432/orders

  postgres:

    image: postgres:17-alpine

```

Почему ломается: `localhost` внутри `app` — это `app`, а не `postgres`.

Хорошо:

```yaml

services:

  app:

    environment:

      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/orders

  postgres:

    image: postgres:17-alpine

```

---

### 3. Публикация всех портов наружу

Плохо:

```yaml

services:

  postgres:

    image: postgres:17-alpine

    ports:

      - "5432:5432"

  redis:

    image: redis:7-alpine

    ports:

      - "6379:6379"

```

Почему плохо: лишние host ports создают конфликты, открывают доступ локально без необходимости и мешают параллельным окружениям.

Лучше публиковать только то, что реально нужно с host machine:

```yaml

services:

  app:

    ports:

      - "8080:8080"

  postgres:

    image: postgres:17-alpine

  redis:

    image: redis:7-alpine

```

---

### 4. Mutable tags без контроля

Плохо:

```yaml

services:

  postgres:

    image: postgres:latest

  redis:

    image: redis:latest

```

Почему плохо: завтра `latest` может подтянуть другой major/minor, и локальная/CI среда изменится без pull request.

Лучше:

```yaml

services:

  postgres:

    image: postgres:17.5-alpine

  redis:

    image: redis:7.4-alpine

```

Для production-grade reproducibility можно pin-ить digest.

---

### 5. Secrets в compose-файле

Плохо:

```yaml

services:

  app:

    environment:

      STRIPE_SECRET_KEY: sk_live_real_secret

      DB_PASSWORD: production-password

```

Почему плохо: секреты попадут в git, логи, CI artifacts, history и локальные машины.

Лучше для local:

```yaml

services:

  app:

    env_file:

      - .env.local

```

И обязательно:

```gitignore

.env.local

*.secret.env

```

Для production — использовать secret manager/orchestrator-level secrets.

---

### 6. Bind mount поверх build artifact

Плохо:

```yaml

services:

  app:

    build: .

    volumes:

      - .:/app

```

Почему ломается: bind mount может перетереть файлы, которые были собраны в image. В Java это часто ломает `target/`, classpath, permissions и repeatability.

Лучше явно монтировать только то, что нужно для dev:

```yaml

services:

  app:

    build: .

    volumes:

      - ./config/local:/app/config:ro

```

---

### 7. Смешивание dev и production в одном compose без profiles

Плохо:

```yaml

services:

  app:

    build: .

  postgres:

    image: postgres:17-alpine

  pgadmin:

    image: dpage/pgadmin4:latest

  mailhog:

    image: mailhog/mailhog:latest

  prometheus:

    image: prom/prometheus:latest

```

Почему плохо: все тянут всё всегда. CI становится медленнее, локальный старт тяжелее, ports конфликтуют чаще.

Хорошо:

```yaml

services:

  app:

    build: .

  postgres:

    image: postgres:17-alpine

  pgadmin:

    image: dpage/pgadmin4:latest

    profiles: ["debug"]

  prometheus:

    image: prom/prometheus:latest

    profiles: ["observability"]

```

---

### 8. Отсутствие `.dockerignore`

Плохо:

```text

# .dockerignore отсутствует

```

Почему плохо: build context тащит `.git`, `target`, `build`, `node_modules`, dumps, local logs.

Минимальный вариант:

```dockerignore

.git

.idea

.vscode

target

build

node_modules

*.log

*.dump

.env*

```

---

## Практика руками

1. **Собери compose для Spring Boot + PostgreSQL + Redis.**

   Результат: `docker compose up -d`, приложение отвечает на `/actuator/health`, из контейнера app доступны `postgres:5432` и `redis:6379`.

2. **Докажи проблему `depends_on`.**

   Сначала запусти app с коротким `depends_on`, потом добавь `healthcheck` и `condition: service_healthy`. Результат: в логах видно, что flaky startup исчез.

3. **Проверь network model.**

   Выполни `docker compose exec app sh`, затем `nc -vz postgres 5432` и `curl http://app:8080/actuator/health` из другого контейнера. Результат: понимаешь difference между host ports и service DNS.

4. **Поиграй с volumes.**

   Создай таблицу в Postgres, сделай `docker compose down`, потом `up`. Данные должны сохраниться. Потом `down -v`, `up` — данные исчезают. Результат: чётко понимаешь lifecycle volume.

5. **Сделай profiles.**

   Добавь `pgadmin` в profile `debug` и `prometheus` в profile `observability`. Результат: обычный `up` поднимает только core services, `--profile debug` добавляет admin UI.

6. **Сделай CI smoke compose.**

   Напиши `compose.ci.yml`, где app запускается из уже собранного image, DB имеет healthcheck, а тестовый runner ждёт readiness. Результат: один reproducible smoke step.

7. **Сравни Compose и Testcontainers.**

   Один integration test запусти через Docker Compose, второй — через `PostgreSQLContainer`. Результат: увидишь разницу в isolation, dynamic ports и lifecycle ownership.

---

## Interview questions

1. Что такое Docker Compose и чем он отличается от Dockerfile?

2. Что происходит при `docker compose up -d`?

3. Почему `depends_on` без `healthcheck` не гарантирует готовность базы?

4. Чем отличается `ports` от внутренней сети Compose?

5. Почему внутри контейнера нельзя ходить в соседний контейнер через `localhost`?

6. Что происходит с named volumes после `docker compose down`?

7. Когда лучше использовать Compose, а когда Testcontainers?

8. Почему Compose не является полноценной заменой Kubernetes?

---

## 50 follow-up questions

1. Чем `docker compose` отличается от старого `docker-compose`?

2. Почему top-level `version:` сейчас лучше не писать?

3. Что такое Compose project name и как он влияет на имена контейнеров, сетей и volumes?

4. Как задать project name через CLI?

5. Что делает `docker compose config`?

6. Как Compose объединяет несколько файлов через `-f`?

7. Что произойдёт, если в override file переопределить `ports`?

8. Как работает default network в Compose?

9. Почему service name становится DNS-именем?

10. Чем `ports` отличается от `expose`?

11. Когда не надо публиковать порт базы наружу?

12. Как container подключается к сервису на host machine?

13. Почему `localhost` внутри контейнера часто ломает JDBC URL?

14. Что делает `depends_on` в короткой форме?

15. Какие condition бывают у `depends_on`?

16. Чем `service_started` отличается от `service_healthy`?

17. Для чего нужен `service_completed_successfully`?

18. Как написать healthcheck для PostgreSQL?

19. Как написать healthcheck для HTTP API?

20. Почему healthcheck не заменяет retry в Java-приложении?

21. Что такое `start_period` в healthcheck?

22. Что будет, если healthcheck слишком агрессивный?

23. Чем named volume отличается от bind mount?

24. Что удаляет `docker compose down`?

25. Что удаляет `docker compose down -v`?

26. Как посмотреть список volumes проекта?

27. Почему migrations могут вести себя по-разному из-за старого volume?

28. Как сделать clean local reset окружения?

29. Где хранить local env variables?

30. Почему нельзя коммитить реальные secrets в compose.yml?

31. Как `.env` связан с variable substitution в Compose?

32. Чем `env_file` отличается от `.env` для Compose CLI substitution?

33. Как profiles помогают не поднимать лишние services?

34. Как запустить несколько profiles?

35. Как сделать debug-only service?

36. Как сделать observability-only stack?

37. Почему `latest` tag плох для CI?

38. Когда стоит pin image digest?

39. Как `.dockerignore` влияет на скорость build?

40. Что такое build context?

41. Почему bind mount `.:/app` может сломать Java image?

42. Как смотреть logs конкретного сервиса?

43. Как выполнить команду внутри контейнера?

44. Чем `run` отличается от `exec`?

45. Как диагностировать container restart loop?

46. Как Compose использовать в CI без port conflicts?

47. Почему для integration tests часто лучше Testcontainers?

48. Как Spring Boot Docker Compose support получает connection details?

49. Когда Compose можно использовать для production single-host deploy?

50. Какие признаки говорят, что пора переходить с Compose на Kubernetes/ECS/Nomad?

---

## Шпаргалка на 30 секунд

- Compose = multi-container local/dev/CI orchestrator, не полноценный production cluster orchestrator.

- Внутри сети ходим по service name: `postgres:5432`, не `localhost:5432`.

- `depends_on` = order, не readiness; readiness = `healthcheck` + `condition: service_healthy` + app retry.

- `ports` публикует наружу на host, для service-to-service связи обычно не нужен.

- Named volumes переживают `down`; `down -v` удаляет данные.

- `version:` в Compose V2 obsolete; используй Compose Specification без version.

- Для tests чаще [[06_Spring_Enterprise/Testcontainers|Testcontainers]], для local full-stack чаще Compose.

- Secrets не хранить в YAML/git; `.env.local` только для local, production через secret manager.

---

## Что почитать дальше

1. Docker Docs — Docker Compose overview: https://docs.docker.com/compose/ — базовая модель Compose и команды.

2. Docker Docs — Compose file services reference: https://docs.docker.com/reference/compose-file/services/ — точная справка по `services`, `build`, `ports`, `depends_on`, `healthcheck`.

3. Docker Docs — Control startup and shutdown order: https://docs.docker.com/compose/how-tos/startup-order/ — главное место про `depends_on` и `condition: service_healthy`.

4. Docker Docs — Version and name top-level elements: https://docs.docker.com/reference/compose-file/version-and-name/ — почему `version:` obsolete и зачем `name:`.

5. Spring Boot Docs — Development-time Services / Docker Compose: https://docs.spring.io/spring-boot/reference/features/dev-services.html — как Boot интегрируется с Docker Compose через ConnectionDetails.

6. Testcontainers Java — Docker Compose Module: https://java.testcontainers.org/modules/docker_compose/ — когда нужно поднять compose-окружение в тестах.

7. Хабр — «Поддержка Docker Compose в Spring Boot 3.1»: https://habr.com/ru/companies/spring_aio/articles/1031216/ — русскоязычный разбор Spring Boot Docker Compose support.

8. Хабр — «Лучший способ создания нескольких окружений для Spring Boot приложения с помощью Docker Compose»: https://habr.com/ru/companies/haulmont/articles/848696/ — практичный материал про несколько окружений и Compose-файлы.

9. Хабр — «Ваш docker-compose.yml сломается: 5 настроек...»: https://habr.com/ru/companies/otus/articles/1034390/ — полезно для healthcheck/start_period и типичных ошибок.

10. YouTube — Simon Martinelli, “Spring Boot Docker Compose Support”: https://www.youtube.com/watch?v=BQkvCxmaiqU — короткий практический разбор Boot + Compose.

---

## Недостающие смежные темы

- Dockerfile for Java — без Dockerfile сложно понимать, что именно Compose запускает и почему image тяжёлый/небезопасный.

- [[06_Spring_Enterprise/Testcontainers|Testcontainers]] — нужен для clean integration tests без shared state и flaky local volumes.

- [[11_Docker_Kubernetes_DevOps/CI CD for Java|CI CD for Java]] — Compose часто используется в smoke stage и должен быть встроен в pipeline аккуратно.

- [[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]] — healthcheck в Compose похож по идее, но production readiness/liveness решается на уровне orchestrator.

- [[06_Spring_Enterprise/Spring Boot Autoconfiguration|Spring Boot Autoconfiguration]] — Spring Boot Docker Compose support создаёт connection details через Boot infrastructure.

- [[12_Observability_Production/Observability Master Map|Observability Master Map]] — Compose-стенды часто поднимают Prometheus/Grafana/Loki/Tempo для локальной диагностики.

- Security for Java Backend — secrets, exposed ports, image scanning и least privilege для containers.
