---
type: skill
area: Platform
level: senior
status: weak
current_score: 2
target_score: 4
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - platform
related:
---

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]]"

  - "[[11_Docker_Kubernetes_DevOps/Helm Basics|Helm Basics]]"

  - "[[11_Docker_Kubernetes_DevOps/Docker Production Images|Docker Production Images]]"

  - "[[11_Docker_Kubernetes_DevOps/CI CD for Java|CI CD for Java]]"

  - "[[06_Spring_Enterprise/Spring Boot Autoconfiguration|Spring Boot Autoconfiguration]]"

  - "[[06_Spring_Enterprise/Spring Security JWT OAuth2 OIDC|Spring Security JWT OAuth2 OIDC]]"

  - "[[12_Observability_Production/Observability Master Map|Observability Master Map]]"

---

# Kubernetes ConfigMap Secret

## TL;DR

`ConfigMap` — объект Kubernetes для несекретной конфигурации: feature flags, URLs, `application.yaml`, настройки логирования. `Secret` — объект для чувствительных данных: password, token, private key, TLS cert; base64 в Secret — это encoding, а не шифрование.

На Senior-уровне важно не просто знать `env` и `volumeMount`, а понимать propagation model: env-переменные не обновляются без restart, mounted volumes обновляются eventually, `subPath` не получает updates, а изменение ConfigMap/Secret само по себе не делает rollout Deployment.

Production-правило: конфиги должны быть versioned/immutable или явно rollout-иться через checksum annotation; секреты не должны жить в Git plain text, в image, в logs, в `kubectl describe`, в broad RBAC и в env там, где их легко снять через process dump.

---

## Mental model

Представь ресторанную кухню.

`ConfigMap` — это меню и технологические карты на стене: сколько минут готовить блюдо, какой endpoint склада использовать, какой режим включён. Это не секрет: повар должен это видеть, менеджер может менять, но если карту поменяли на стене, повар не обязательно перечитает её прямо во время готовки.

`Secret` — это сейф с ключами: пароль от поставщика, токен оплаты, TLS private key. Kubernetes может передать ключ повару как записку в кармане (`env`) или положить файл в закрытый ящик рядом с рабочим местом (`volume`). Но сам факт, что записка лежит в «секретном» объекте, не значит, что её нельзя украсть: если у сотрудника есть доступ к сейфу или к карману повара, секрет скомпрометирован.

Где метафора ломается как реальный Kubernetes:

- если записку положили в карман при начале смены, обновление сейфа не поменяет записку — `env` не обновляется без restart;

- если файл лежит в ящике, Kubernetes может заменить его позже, но не мгновенно — volume update eventually consistent;

- если файл прикрутили шурупом в конкретное место (`subPath`), он больше не заменяется автоматически;

- если кухня читает карту только при запуске, обновление файла не изменит поведение — application-level reload нужен отдельно;

- если любой сотрудник может открыть сейф, Secret бессмысленен — RBAC важнее самого типа объекта.

> [!warning] Senior-формулировка

> ConfigMap/Secret — это delivery mechanism конфигурации в Pod, а не полноценная система configuration management, secrets rotation, audit, GitOps policy или runtime reload.

---

## Как это работает внутри

В Kubernetes `ConfigMap` и `Secret` — это API objects в namespace. Они хранят данные как key-value map и используются Pod-ами через `env`, `envFrom`, `volume`, `projected volume` или через Kubernetes API.

```mermaid

flowchart TD

  A[Developer or CI CD] --> B[Apply ConfigMap or Secret]

  B --> C[Kubernetes API Server]

  C --> D[etcd storage]

  C --> E[Kubelet watches referenced objects]

  E --> F[Pod env at container start]

  E --> G[Mounted files in tmpfs or projected volume]

  F --> H[Application reads process env]

  G --> I[Application reads files]

  H --> J[No automatic update until restart]

  I --> K[Eventually updated unless subPath]

```

> [!note] Версия и scope

> Заметка ориентирована на Kubernetes 1.29+ / 1.30+ / 1.31+ и актуальную модель 2026 года. Базовая семантика ConfigMap/Secret стабильна давно, но практики вокруг `immutable`, projected ServiceAccount tokens, External Secrets Operator, GitOps и encryption at rest стали намного важнее на Senior/Lead уровне.

---

### ConfigMap vs Secret

| Объект             | Для чего                                   | Как хранит значения                                   | Что важно на Senior                                            |
| ------------------ | ------------------------------------------ | ----------------------------------------------------- | -------------------------------------------------------------- |
| `ConfigMap`        | Несекретная конфигурация                   | `data` как строки, `binaryData` как base64            | Не класть credentials, не рассчитывать на мгновенный reload    |
| `Secret`           | Чувствительные данные                      | `data` base64, `stringData` plain input на apply      | Base64 не шифрование; нужен RBAC, encryption at rest, rotation |
| `Projected volume` | Сборка нескольких источников в один mount  | ConfigMap, Secret, Downward API, ServiceAccount token | Удобно для app config directory и short-lived tokens           |
| External secret    | Sync из Vault/AWS/GCP/Azure/1Password/etc. | Внешний provider → Kubernetes Secret                  | Лучше для GitOps и rotation, но добавляет operator dependency  |

`ConfigMap` обычно содержит:

- `SPRING_PROFILES_ACTIVE=prod`;

- URL внешнего сервиса без credentials;

- feature flag;

- `application.yaml`;

- `logback-spring.xml`;

- настройки лимитов, batch-size, timeout-ов.

`Secret` обычно содержит:

- database password;

- API token;

- OAuth2 client secret;

- TLS private key;

- docker registry credentials;

- session signing key;

- encryption key reference.

> [!danger] Главная ошибка

> `Secret` в Kubernetes — это не «данные автоматически зашифрованы и безопасны». Это отдельный API object с дополнительной семантикой и ограничениями доступа. Без encryption at rest, RBAC least privilege и нормального secret management он легко становится просто base64-файлом в etcd.

---

### Где физически живут данные

Упрощённый путь данных:

```mermaid

sequenceDiagram

  participant Dev as CI CD or Operator

  participant API as kube-apiserver

  participant Store as etcd

  participant Kubelet as kubelet

  participant Pod as Pod container

  Dev->>API: apply ConfigMap or Secret

  API->>Store: persist object data

  Kubelet->>API: watch referenced objects

  Kubelet->>Pod: inject env at container start

  Kubelet->>Pod: project files into volume

  Pod->>Pod: app reads env or files

```

| Место              | Что там находится                               | Senior-риск                                                      |
| ------------------ | ----------------------------------------------- | ---------------------------------------------------------------- |
| Git                | YAML manifests, Helm values, Kustomize overlays | Secret leak, history leak, accidental public repo                |
| API server         | Kubernetes objects                              | Broad `get/list/watch secrets` раскрывает namespace              |
| etcd               | Persisted API data                              | Без encryption at rest Secret может лежать plaintext в хранилище |
| Node kubelet cache | Данные объектов, нужных Pod-ам на node          | Node compromise = доступ к secrets workload-ов на node           |
| Container env      | Snapshot значений на start                      | Попадает в dumps, debug output, `/proc`, crash reports           |
| Mounted volume     | Files in container filesystem view              | Обычно безопаснее env, но app должна reread/reload               |
| Application logs   | Всё, что случайно залогировали                  | Самый частый реальный leak                                       |

---

### Способы передать ConfigMap/Secret в Pod

| Способ             | Пример                                | Update behavior                | Когда использовать                                 |
| ------------------ | ------------------------------------- | ------------------------------ | -------------------------------------------------- |
| `env.valueFrom`    | Один ключ → одна env var              | Только после restart container | Простые неизменяемые настройки                     |
| `envFrom`          | Все ключи → env vars                  | Только после restart container | Маленький набор безопасных env names               |
| `volume.configMap` | Ключи как файлы                       | Eventually обновляется         | Config file, log config, feature flags с reload    |
| `volume.secret`    | Secret keys как files                 | Eventually обновляется         | TLS cert, password file, token file                |
| `projected`        | Несколько источников в один volume    | Depends on source              | Единый config directory                            |
| `subPath`          | Один key как один file в existing dir | Не получает updates            | Только когда update не нужен или Pod пересоздаётся |
| API watch          | App сама смотрит Kubernetes API       | Можно hot-reload               | Обычно overkill для backend-сервиса                |

---

### Env injection

Пример: один ключ ConfigMap как env.

```yaml

apiVersion: v1

kind: ConfigMap

metadata:

  name: orders-config

data:

  ORDERS_BATCH_SIZE: "500"

  DOWNSTREAM_URL: "https://inventory.prod.svc"

---

apiVersion: apps/v1

kind: Deployment

metadata:

  name: orders-api

spec:

  replicas: 2

  selector:

    matchLabels:

      app: orders-api

  template:

    metadata:

      labels:

        app: orders-api

    spec:

      containers:

        - name: orders-api

          image: registry.example.com/orders-api:1.0.0

          env:

            - name: ORDERS_BATCH_SIZE

              valueFrom:

                configMapKeyRef:

                  name: orders-config

                  key: ORDERS_BATCH_SIZE

            - name: DOWNSTREAM_URL

              valueFrom:

                configMapKeyRef:

                  name: orders-config

                  key: DOWNSTREAM_URL

```

`envFrom` короче, но опаснее:

```yaml

apiVersion: v1

kind: Secret

metadata:

  name: orders-db-secret

type: Opaque

stringData:

  DB_USERNAME: orders

  DB_PASSWORD: change-me

---

apiVersion: apps/v1

kind: Deployment

metadata:

  name: orders-api

spec:

  replicas: 2

  selector:

    matchLabels:

      app: orders-api

  template:

    metadata:

      labels:

        app: orders-api

    spec:

      containers:

        - name: orders-api

          image: registry.example.com/orders-api:1.0.0

          envFrom:

            - secretRef:

                name: orders-db-secret

```

Почему `envFrom` опаснее:

- все keys становятся env vars;

- сложнее контролировать naming contract;

- можно случайно добавить новый secret key и сделать его доступным приложению;

- значения могут утечь через diagnostics, process env, crash reports;

- invalid env var names будут пропущены/не попадут как ожидается.

> [!warning] Production-правило

> Для секретов лучше предпочитать file mount вместо env, если библиотека/приложение это поддерживает. Env удобен, но хуже контролируется в diagnostics и debugging.

---

### Volume mount

ConfigMap как файл:

```yaml

apiVersion: v1

kind: ConfigMap

metadata:

  name: orders-app-config

data:

  application.yaml: |

    orders:

      batch-size: 500

      downstream-url: https://inventory.prod.svc

    logging:

      level:

        com.example.orders: INFO

---

apiVersion: apps/v1

kind: Deployment

metadata:

  name: orders-api

spec:

  replicas: 2

  selector:

    matchLabels:

      app: orders-api

  template:

    metadata:

      labels:

        app: orders-api

    spec:

      containers:

        - name: orders-api

          image: registry.example.com/orders-api:1.0.0

          volumeMounts:

            - name: app-config

              mountPath: /config

              readOnly: true

      volumes:

        - name: app-config

          configMap:

            name: orders-app-config

```

Secret как файлы с permissions:

```yaml

apiVersion: v1

kind: Secret

metadata:

  name: orders-tls

type: kubernetes.io/tls

stringData:

  tls.crt: |

    -----BEGIN CERTIFICATE-----

    example

    -----END CERTIFICATE-----

  tls.key: |

    -----BEGIN PRIVATE KEY-----

    example

    -----END PRIVATE KEY-----

---

apiVersion: apps/v1

kind: Deployment

metadata:

  name: orders-api

spec:

  replicas: 2

  selector:

    matchLabels:

      app: orders-api

  template:

    metadata:

      labels:

        app: orders-api

    spec:

      containers:

        - name: orders-api

          image: registry.example.com/orders-api:1.0.0

          volumeMounts:

            - name: tls

              mountPath: /etc/orders/tls

              readOnly: true

      volumes:

        - name: tls

          secret:

            secretName: orders-tls

            defaultMode: 0400

```

> [!note] Mounted files и application reload

> Kubernetes может обновить файлы в volume, но приложение само должно перечитать файл. Spring Boot по умолчанию не превращает произвольное изменение mounted file в автоматический refresh всех beans.

---

### `subPath`: удобный footgun

`subPath` часто используют, чтобы смонтировать один файл в существующую директорию, не перетирая всю директорию.

```yaml

volumeMounts:

  - name: app-config

    mountPath: /app/config/application.yaml

    subPath: application.yaml

    readOnly: true

volumes:

  - name: app-config

    configMap:

      name: orders-app-config

```

Выглядит удобно, но update behavior меняется: container using ConfigMap/Secret as `subPath` mount не получает automatic updates.

| Mount style                        | Что происходит при update ConfigMap/Secret | Senior-вывод                                |
| ---------------------------------- | ------------------------------------------ | ------------------------------------------- |
| Mount whole directory              | kubelet eventually обновит projected files | App всё равно должна reload/read again      |
| Mount selected `items` в directory | kubelet eventually обновит selected files  | Нормальный вариант для reloadable config    |
| Mount single file через `subPath`  | Update не придёт в running container       | Делай rollout/restart или избегай `subPath` |

Правильнее монтировать директорию и указывать приложению путь к файлу внутри неё:

```yaml

volumeMounts:

  - name: app-config

    mountPath: /app/config

    readOnly: true

volumes:

  - name: app-config

    configMap:

      name: orders-app-config

      items:

        - key: application.yaml

          path: application.yaml

```

---

### Update propagation

Когда ты меняешь ConfigMap/Secret, есть три разных вопроса:

1. Kubernetes object обновился в API?

2. kubelet увидел изменение и обновил volume на node?

3. приложение перечитало значение и применило его?

```mermaid

flowchart LR

  A[Update ConfigMap or Secret] --> B[API object changed]

  B --> C{How consumed?}

  C -->|env| D[No change in running container]

  C -->|volume| E[Files eventually update]

  C -->|subPath| F[No automatic update]

  E --> G{App reloads?}

  G -->|yes| H[New config effective]

  G -->|no| I[File changed but app still uses old value]

  D --> J[Need rollout restart]

  F --> J

```

| Consumption                                     | Kubernetes updates running Pod? | App sees value automatically? | Typical fix                                        |
| ----------------------------------------------- | ------------------------------: | ----------------------------: | -------------------------------------------------- |
| Env var                                         |                              No |                            No | Restart/Rollout Deployment                         |
| Volume file                                     |                      Eventually |   Only if app rereads/reloads | File watcher, SIGHUP, app reload endpoint, restart |
| `subPath` file                                  |                              No |                            No | Avoid `subPath` or restart                         |
| External Secrets Operator → K8s Secret → env    |         Secret updates, env not |                            No | Reloader/checksum rollout                          |
| External Secrets Operator → K8s Secret → volume | Secret updates, file eventually |           Only if app reloads | Rotation-aware client/app reload                   |

> [!tip] Interview phrase

> ConfigMap/Secret update is not deployment rollout. It updates the referenced object. Whether the running workload uses the new value depends on consumption mode and application reload logic.

---

### Immutable ConfigMaps and Secrets

`immutable: true` запрещает менять `data`/`binaryData` у существующего ConfigMap и `data` у Secret. Это полезно для predictable releases и снижает нагрузку на API server в кластерах с большим числом mounts.

```yaml

apiVersion: v1

kind: ConfigMap

metadata:

  name: orders-config-v20260703

data:

  ORDERS_BATCH_SIZE: "500"

immutable: true

```

| Подход                          | Плюсы                                     | Минусы                                          | Когда выбирать                               |
| ------------------------------- | ----------------------------------------- | ----------------------------------------------- | -------------------------------------------- |
| Mutable object same name        | Просто обновлять                          | Drift, непредсказуемый reload, нет явной версии | Dev/test, неважные runtime flags             |
| Immutable object versioned name | Predictable rollout, audit trail          | Нужно менять reference и делать rollout         | Production config releases                   |
| Checksum annotation             | Автоматический rollout при изменении data | Нужна дисциплина в Helm/Kustomize               | Большинство Deployment-ов                    |
| Reloader operator               | Удобно для сторонних charts               | Ещё один controller и implicit behavior         | Платформенный стандарт, если принят командой |

Helm checksum pattern:

```yaml

spec:

  template:

    metadata:

      annotations:

        checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}

        checksum/secret: {{ include (print $.Template.BasePath "/secret.yaml") . | sha256sum }}

```

Идея: изменение ConfigMap/Secret меняет annotation Pod template. Kubernetes видит новый Pod template hash и делает rolling update.

---

### Secret types

| Type                                  | Для чего                          | Senior-нюанс                                                  |
| ------------------------------------- | --------------------------------- | ------------------------------------------------------------- |
| `Opaque`                              | Произвольные key-value secrets    | Самый частый тип, Kubernetes почти не валидирует смысл        |
| `kubernetes.io/tls`                   | TLS certificate/key               | Проверяет наличие `tls.crt` и `tls.key`, но не всю PKI-логику |
| `kubernetes.io/dockerconfigjson`      | Image pull registry credentials   | Часто лучше привязывать к ServiceAccount                      |
| `kubernetes.io/basic-auth`            | Username/password                 | Удобно, но не делает Basic Auth безопасным сам по себе        |
| `kubernetes.io/ssh-auth`              | SSH private key                   | Осторожно с mount permissions и audit                         |
| `kubernetes.io/service-account-token` | Legacy long-lived SA token secret | В новых кластерах лучше projected bounded tokens              |
| `bootstrap.kubernetes.io/token`       | Cluster bootstrap                 | Не для application secrets                                    |

Для Java backend чаще всего встречаются `Opaque`, `kubernetes.io/tls`, `dockerconfigjson`.

---

### `data` vs `stringData`

Secret может задаваться через `data` или `stringData`.

| Поле         | Формат input          | Что хранится                     | Когда использовать                               |
| ------------ | --------------------- | -------------------------------- | ------------------------------------------------ |
| `data`       | base64-encoded values | base64 в manifest/API            | Когда значение уже encoded или generated tool-ом |
| `stringData` | plain string          | API server конвертирует в `data` | Удобно для ручных examples и templates           |

Пример:

```yaml

apiVersion: v1

kind: Secret

metadata:

  name: db-secret

type: Opaque

stringData:

  username: orders

  password: "correct-horse-battery-staple"

```

Эквивалент с `data`:

```yaml

apiVersion: v1

kind: Secret

metadata:

  name: db-secret

type: Opaque

data:

  username: b3JkZXJz

  password: Y29ycmVjdC1ob3JzZS1iYXR0ZXJ5LXN0YXBsZQ==

```

> [!danger] Не путать

> `data` base64 нужен, чтобы передать binary-safe data через YAML/JSON. Это не encryption. Любой `kubectl get secret -o yaml` + `base64 -d` даст исходное значение при наличии RBAC-доступа.

---

### Spring Boot integration

Spring Boot умеет читать config из env vars и config files. В Kubernetes обычно есть три практических варианта.

| Вариант                            | Как работает                                      | Плюсы                              | Минусы                                                   |
| ---------------------------------- | ------------------------------------------------- | ---------------------------------- | -------------------------------------------------------- |
| Env vars                           | `SPRING_DATASOURCE_URL`, `SPRING_PROFILES_ACTIVE` | Просто, стандартно                 | Нет hot reload, secrets видны как env                    |
| Mounted `/config/application.yaml` | Spring Boot external config location              | Ближе к файлам, удобно с ConfigMap | Нужен restart/reload для применения                      |
| Spring Cloud Kubernetes            | ConfigMap/Secret как `PropertySource`             | Может watch/reload                 | Дополнительная зависимость, RBAC, operational complexity |

Пример env для Spring:

```yaml

env:

  - name: SPRING_PROFILES_ACTIVE

    valueFrom:

      configMapKeyRef:

        name: orders-config

        key: SPRING_PROFILES_ACTIVE

  - name: SPRING_DATASOURCE_PASSWORD

    valueFrom:

      secretKeyRef:

        name: orders-db-secret

        key: password

```

Пример mounted config:

```yaml

volumeMounts:

  - name: spring-config

    mountPath: /workspace/config

    readOnly: true

volumes:

  - name: spring-config

    configMap:

      name: orders-spring-config

```

При стандартном Spring Boot это удобно, потому что `/config` около working directory обычно учитывается externalized configuration. Но лучше явно проверить startup logs и property source order.

---

### Secret rotation

Secret rotation — это не одно действие, а цепочка.

```mermaid

sequenceDiagram

  participant Provider as Secret Provider

  participant ESO as External Secrets Operator

  participant API as Kubernetes API

  participant Kubelet as Kubelet

  participant App as Java App

  Provider->>Provider: rotate credential

  ESO->>Provider: fetch new value

  ESO->>API: update Kubernetes Secret

  API->>Kubelet: notify via watch

  Kubelet->>App: update mounted file eventually

  App->>App: reload connection pool or restart

```

| Этап                 | Что может пойти не так         | Защита                             |
| -------------------- | ------------------------------ | ---------------------------------- |
| Provider rotation    | Новый credential не имеет прав | Pre-rotation validation            |
| Sync into Kubernetes | Operator lag/failure           | Metrics, alerts, status conditions |
| Pod consumption      | Env не обновился               | Restart rollout или file mount     |
| App reload           | Pool держит старые connections | Graceful pool eviction/restart     |
| Rollback             | Старый credential уже revoked  | Overlap window и staged rotation   |

Senior-вывод: секреты надо проектировать с dual credential window. Если ты мгновенно отозвал старый password, а половина Pod-ов ещё использует старые env vars, получишь partial outage.

---

### RBAC и access model

Доступ к Secret — это не только `get secret`. Если пользователь может создать Pod в namespace, он может смонтировать Secret в Pod и прочитать его косвенно, если policy это не ограничивает.

| Permission         | Риск                                                        |
| ------------------ | ----------------------------------------------------------- |
| `get secret`       | Можно прочитать конкретный secret                           |
| `list secrets`     | Можно прочитать все secret names и часто все data через API |
| `watch secrets`    | Можно наблюдать изменения secrets                           |
| `create pod`       | Можно создать Pod, который смонтирует Secret                |
| `patch deployment` | Можно добавить env/volume с Secret и утянуть его через logs |
| `exec pods`        | Можно прочитать mounted files/env внутри running Pod        |
| `get pods/log`     | Можно увидеть случайно залогированные secrets               |

> [!danger] Senior security point

> Least privilege для Secret — это не только запретить `get/list/watch secrets`. Нужно ограничивать создание Pod-ов, exec, debug containers, patch Deployment, service accounts, admission policies и доступ к logs.

---

### GitOps patterns

| Pattern                   | Как хранить в Git                                 | Плюсы                                           | Минусы                              |
| ------------------------- | ------------------------------------------------- | ----------------------------------------------- | ----------------------------------- |
| Plain ConfigMap           | Обычный YAML                                      | Нормально для non-sensitive config              | Drift, если менять руками в cluster |
| Plain Secret              | Не делать                                         | Просто только до первой утечки                  | Секрет в Git history                |
| Sealed Secrets            | Encrypted custom resource в Git                   | GitOps-friendly, controller decrypts in cluster | Key management, cluster binding     |
| SOPS + age/KMS            | Encrypted YAML in Git                             | Good GitOps, reviewable diffs partially         | Нужно настроить tooling/CI keys     |
| External Secrets Operator | Git хранит reference на provider path             | Лучший separation of duties                     | Зависимость от provider/operator    |
| Vault Agent/CSI           | Secret не обязательно materialized как K8s Secret | Сильная security модель                         | Больше operational complexity       |

Production default для Senior-ответа: ConfigMap в Git можно; Secret plain text в Git нельзя; лучше External Secrets Operator/SOPS/Sealed Secrets/Vault в зависимости от платформенного стандарта.

---

## Senior answer (30-60 секунд на собесе)

ConfigMap и Secret — это Kubernetes API objects для отделения конфигурации от container image. ConfigMap хранит несекретные настройки, Secret — чувствительные значения, но base64 в Secret не является шифрованием.

В production они нужны, чтобы один и тот же image запускался в разных environments, а конфигурация и credentials управлялись через deployment pipeline/platform layer. Под капотом Pod может получить эти данные через env vars или mounted volumes: env фиксируется на старте контейнера, volume обновляется eventually, а `subPath` не получает обновления.

Ломается это на ожидании hot reload, на секретах в Git/env/logs, на broad RBAC, на отсутствии encryption at rest, на mutable config без rollout и на rotation без overlap window. Trade-off: ConfigMap/Secret простые и нативные, но не заменяют Vault, GitOps secrets encryption, audit, rotation и application reload. Не стоит использовать Secret как полноценный secret manager, ConfigMap как storage для больших файлов или runtime feature flag system с strong consistency.

---

## Production case

Симптом: после ротации пароля PostgreSQL половина Pod-ов `orders-api` продолжала падать с `password authentication failed`, а половина работала нормально. Rollout не запускался, Kubernetes Deployment показывал `Available=True`, а Secret в namespace уже содержал новый пароль.

Исходная конфигурация:

```yaml

env:

  - name: SPRING_DATASOURCE_USERNAME

    valueFrom:

      secretKeyRef:

        name: orders-db-secret

        key: username

  - name: SPRING_DATASOURCE_PASSWORD

    valueFrom:

      secretKeyRef:

        name: orders-db-secret

        key: password

```

Гипотезы:

- Spring Boot не перечитал env;

- HikariCP держит старые connections;

- Secret не обновился на node;

- External Secrets Operator не синхронизировал значение;

- часть Pod-ов стартовала до rotation, часть после;

- база уже отозвала старый password без overlap window.

Как проверяли:

```bash

kubectl get secret orders-db-secret -o jsonpath='{.metadata.resourceVersion}'

kubectl get pods -l app=orders-api -o wide

kubectl describe pod orders-api-abc123

kubectl exec orders-api-abc123 -- printenv | grep SPRING_DATASOURCE

kubectl logs orders-api-abc123 | grep 'password authentication failed'

kubectl rollout history deployment/orders-api

```

Root cause: Secret обновился, но приложение получало password через env var. Env vars фиксируются при старте container. Kubernetes не перезапускает Pod-ы автоматически при изменении Secret. Часть Pod-ов была пересоздана по другим причинам и получила новый password, старые Pod-ы продолжили жить со старым password. DBA отозвал старый password слишком рано.

Фикс:

1. Добавили checksum annotation в Helm chart, чтобы изменение Secret меняло Pod template и запускало rolling update.

2. Ввели dual-password rotation: сначала создать новый credential, дать права, обновить Secret, дождаться rollout, проверить connections, только потом revoke старый.

3. Для DB password оставили env, потому что Spring Boot/Hikari проще рестартовать, чем runtime-reload connection pool.

4. Добавили alert: `auth failed` после rotation и проверку age Pod-ов относительно Secret `resourceVersion`.

5. Запретили ручной `kubectl edit secret` в prod; rotation идёт через External Secrets Operator и cloud secret manager.

Helm fragment:

```yaml

spec:

  template:

    metadata:

      annotations:

        checksum/db-secret: {{ include (print $.Template.BasePath "/db-secret.yaml") . | sha256sum }}

```

Java-side validation при старте:

```java

package demo;



import javax.sql.DataSource;

import org.springframework.boot.ApplicationRunner;

import org.springframework.context.annotation.Bean;

import org.springframework.context.annotation.Configuration;



@Configuration

class DatabaseStartupCheck {

    @Bean

    ApplicationRunner validateDatabase(DataSource dataSource) {

        return args -> {

            try (var connection = dataSource.getConnection()) {

                if (!connection.isValid(2)) {

                    throw new IllegalStateException("Database connection is not valid");

                }

            }

        };

    }

}

```

Как предотвратили повтор:

- checksum annotations для ConfigMap/Secret в charts;

- rotation runbook с overlap window;

- External Secrets Operator status alerts;

- RBAC audit: только platform service account может читать/update secrets;

- `kubectl diff` и policy checks в CI;

- запрет plain secrets в Git через secret scanning;

- smoke test после rollout, который реально открывает DB connection.

---

## Что упускают на Middle, но обязаны знать на Senior

1. `Secret` — не encryption boundary сам по себе. Base64 не шифрует, а default storage может быть plaintext в etcd без encryption at rest. Senior говорит про RBAC, admission, audit, encryption provider, cloud KMS и external secret manager.

2. Update behavior зависит от consumption mode. Env не обновляется, volume обновляется eventually, `subPath` не обновляется, app может не reread файл. Простое «ConfigMap обновится в Pod» — неполный и опасный ответ.

3. Изменение ConfigMap/Secret не делает rollout Deployment. Нужны checksum annotations, immutable versioned names, `kubectl rollout restart`, Reloader operator или GitOps controller behavior.

4. `create pod` может быть indirect secret-read permission. Даже без `get secret` человек может создать Pod, смонтировать Secret и вывести его в logs, если RBAC/admission это позволяют.

5. Secret rotation требует compatibility window. Старые Pod-ы, connection pools и downstream ACL должны пережить период, где старый и новый credential действуют одновременно.

6. `subPath` — частая причина silent config drift. Он решает проблему «не затереть директорию», но ломает automatic update semantics.

7. ConfigMap/Secret не должны быть garbage dump. Большие файлы, runtime flags с strong consistency, service discovery, tenant config и audit-heavy secrets лучше выносить в специализированные механизмы.

---

## Типичные ошибки и антипаттерны

### 1. Хранить Secret в Git plain text

Плохо:

```yaml

apiVersion: v1

kind: Secret

metadata:

  name: payment-secret

type: Opaque

stringData:

  STRIPE_SECRET_KEY: sk_live_real_secret

```

Почему ломается: secret попадёт в Git history, PR, CI logs, artifacts, backups и локальные clones. Даже если потом удалить файл, history останется.

Лучше: External Secrets Operator reference.

```yaml

apiVersion: external-secrets.io/v1

kind: ExternalSecret

metadata:

  name: payment-secret

spec:

  refreshInterval: 1h

  secretStoreRef:

    name: aws-secrets-manager

    kind: ClusterSecretStore

  target:

    name: payment-secret

  data:

    - secretKey: STRIPE_SECRET_KEY

      remoteRef:

        key: prod/payment/stripe

        property: secretKey

```

---

### 2. Ждать, что env обновится после Secret update

Плохо:

```yaml

env:

  - name: DB_PASSWORD

    valueFrom:

      secretKeyRef:

        name: db-secret

        key: password

```

Почему ломается: env vars создаются при старте container process. Running JVM не получит новый password.

Рабочий вариант: делать rollout при изменении Secret.

```bash

kubectl rollout restart deployment/orders-api

kubectl rollout status deployment/orders-api --timeout=5m

```

Для Helm — checksum annotation.

---

### 3. Использовать `subPath` и ждать hot reload

Плохо:

```yaml

volumeMounts:

  - name: app-config

    mountPath: /app/application.yaml

    subPath: application.yaml

volumes:

  - name: app-config

    configMap:

      name: app-config

```

Почему ломается: `subPath` mount не получает automatic updates.

Лучше:

```yaml

volumeMounts:

  - name: app-config

    mountPath: /app/config

    readOnly: true

volumes:

  - name: app-config

    configMap:

      name: app-config

      items:

        - key: application.yaml

          path: application.yaml

```

---

### 4. Давать приложению broad access к Secrets

Плохо:

```yaml

apiVersion: rbac.authorization.k8s.io/v1

kind: Role

metadata:

  name: app-secret-reader

rules:

  - apiGroups: [""]

    resources: ["secrets"]

    verbs: ["get", "list", "watch"]

```

Почему ломается: `list/watch secrets` в namespace фактически раскрывает все secrets этому subject. Для приложения почти никогда не нужен API-доступ ко всем secrets.

Лучше: вообще не давать приложению читать Secrets через API; смонтировать конкретный Secret в Pod. Если API-доступ неизбежен — ограничить `resourceNames`.

```yaml

apiVersion: rbac.authorization.k8s.io/v1

kind: Role

metadata:

  name: app-one-secret-reader

rules:

  - apiGroups: [""]

    resources: ["secrets"]

    resourceNames: ["orders-db-secret"]

    verbs: ["get"]

```

---

### 5. Логировать env/config на старте

Плохо:

```java

package demo;



import org.springframework.core.env.Environment;

import org.springframework.stereotype.Component;



@Component

class BadConfigLogger {

    BadConfigLogger(Environment environment) {

        System.out.println("DB password=" + environment.getProperty("spring.datasource.password"));

    }

}

```

Почему ломается: секрет попадает в logs, log aggregation, SIEM, support screenshots, alert payloads и long-term storage.

Лучше: redaction.

```java

package demo;



import java.util.Set;



final class SafeConfigLog {

    private static final Set<String> SENSITIVE = Set.of("password", "secret", "token", "key");



    static String redact(String name, String value) {

        String lower = name.toLowerCase();

        boolean sensitive = SENSITIVE.stream().anyMatch(lower::contains);

        return sensitive ? "******" : value;

    }

}

```

---

### 6. Класть огромные конфиги в ConfigMap

Плохо:

```yaml

apiVersion: v1

kind: ConfigMap

metadata:

  name: huge-rules

data:

  rules.json: |

    { "very": "large data blob" }

```

Почему ломается: ConfigMap — API object, не объектное хранилище и не database. Большие данные бьют по API server/etcd/watch/cache и усложняют rollout.

Лучше:

- хранить большие immutable artifacts в image или object storage;

- хранить business rules в database/config service;

- использовать ConfigMap только для ссылок, версий и небольших config files.

---

### 7. Ручной `kubectl edit secret` в prod

Плохо:

```bash

kubectl edit secret orders-db-secret -n prod

```

Почему ломается: нет review, нет audit в Git, нет automated rollout, нет reproducibility. Через неделю никто не знает, почему в кластере значение отличается от репозитория.

Лучше: GitOps/ExternalSecrets/SOPS + PR + CI policy + controlled rollout.

---

## Практика руками

1. Создай `ConfigMap` с `application.yaml`, смонтируй его в Pod как directory, измени ConfigMap и проверь внутри контейнера, когда файл обновится. Проверяемый результат: `kubectl exec` показывает новое содержимое файла через некоторое время.

2. Повтори задание 1, но через `subPath`. Проверяемый результат: файл в контейнере не обновится до restart Pod.

3. Передай Secret в приложение через env var, обнови Secret и проверь `printenv` в running Pod. Проверяемый результат: env останется старым до restart.

4. Сделай Helm chart с ConfigMap и checksum annotation на Pod template. Проверяемый результат: изменение ConfigMap приводит к новому ReplicaSet и rolling update.

5. Настрой `immutable: true` ConfigMap, попробуй изменить `data`. Проверяемый результат: Kubernetes запретит mutation; нужно создать новый объект или удалить/создать заново.

6. Сделай RBAC Role только с `get` на один Secret через `resourceNames`, проверь `kubectl auth can-i list secrets --as=...`. Проверяемый результат: `get` конкретного Secret можно, `list` нельзя.

7. Подними External Secrets Operator в kind/minikube с fake/local provider или используй SOPS/Sealed Secrets demo. Проверяемый результат: в Git нет plain secret, в namespace появляется обычный Kubernetes Secret.

---

## Interview questions

1. Чем ConfigMap отличается от Secret?

2. Почему base64 в Secret не считается шифрованием?

3. Что произойдёт с running Pod, если обновить ConfigMap, который передан через env var?

4. Что произойдёт с mounted ConfigMap volume после update объекта?

5. Почему `subPath` опасен для конфигов?

6. Как заставить Deployment перезапускать Pod-ы при изменении ConfigMap/Secret?

7. Что такое immutable ConfigMap/Secret и зачем это нужно?

8. Какие есть Secret types и когда нужен `kubernetes.io/tls`?

9. Что опаснее: дать приложению `get secret` или `create pod` в namespace?

10. Как бы ты организовал secret rotation для DB password без downtime?

---

## 50 follow-up questions

1. Почему Secret в Kubernetes не равен Vault?

2. Что именно хранится в `data` Secret?

3. Чем `stringData` отличается от `data`?

4. Почему `stringData` удобно в examples, но опасно в Git?

5. Что такое encryption at rest для Secrets?

6. Где включается encryption at rest: в Pod, kubelet, API server или etcd?

7. Что будет, если у пользователя есть `list secrets` в namespace?

8. Можно ли прочитать Secret без `get secret`, если есть право создать Pod?

9. Почему `kubectl describe pod` может раскрыть имена secrets, но не обязательно values?

10. Почему env vars хуже для sensitive data, чем mounted files?

11. Как Secret может утечь через logs?

12. Как Secret может утечь через crash dump?

13. Что будет с env var после `kubectl apply -f secret.yaml`?

14. Что будет с mounted Secret volume после update?

15. Почему mounted volume update не равен application reload?

16. Как kubelet узнаёт об изменениях ConfigMap/Secret?

17. Почему update через volume eventually consistent, а не instant?

18. Что делает `configMapAndSecretChangeDetectionStrategy`?

19. Почему `subPath` не получает updates?

20. Как смонтировать один файл без `subPath`, если нужен reload?

21. Что будет, если ConfigMap key невалиден как env var name?

22. Чем `env` отличается от `envFrom`?

23. Почему `envFrom` может быть опасен?

24. Что будет, если Secret отсутствует при старте Pod?

25. Для чего нужен `optional: true` в `configMapKeyRef`/`secretKeyRef`?

26. Почему `optional: true` может скрыть ошибку production config?

27. Что такое `items` в configMap/secret volume?

28. Как выставить file permissions для mounted Secret?

29. Почему JSON и YAML по-разному трактуют `0400`?

30. Что такое `immutable: true`?

31. Как обновить immutable ConfigMap?

32. Почему immutable ConfigMap полезен для high-scale clusters?

33. Как сделать rollback config change?

34. Почему `helm rollback` не всегда откатывает Secret provider state?

35. Что такое checksum annotation pattern?

36. Чем checksum annotation лучше ручного `rollout restart`?

37. Когда Reloader operator нормален, а когда опасен?

38. Как хранить secrets в GitOps?

39. Чем SOPS отличается от Sealed Secrets?

40. Когда лучше External Secrets Operator?

41. Что будет, если External Secrets Operator недоступен?

42. Как мониторить secret sync failures?

43. Как сделать DB credential rotation с overlap window?

44. Как HikariCP реагирует на смену password?

45. Нужно ли reload application context при смене config?

46. Чем runtime feature flags отличаются от ConfigMap?

47. Почему ConfigMap не подходит для больших JSON blobs?

48. Как проверить, что Pod реально получил новый config?

49. Как policy engine может запретить plain Secrets?

50. Как объяснить на собесе весь путь Secret от cloud provider до Java connection pool?

---

## Шпаргалка на 30 секунд

- ConfigMap = non-sensitive config; Secret = sensitive data, но base64 не encryption.

- Env vars не обновляются в running container; нужен restart/rollout.

- Volume files обновляются eventually; app должна reread/reload; `subPath` updates не получает.

- Изменение ConfigMap/Secret не делает rollout Deployment автоматически.

- Production pattern: immutable/versioned config или checksum annotation + rolling update.

- Secret security = RBAC + encryption at rest + no plain Git + no logs + rotation + external provider.

---

## Что почитать дальше

1. [Kubernetes Docs — ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/) — официальный reference по ConfigMap, immutable mode, env/volume behavior и ограничениям.

2. [Kubernetes Docs — Secrets](https://kubernetes.io/docs/concepts/configuration/secret/) — must-read по Secret types, security model, immutable secrets и caveats.

3. [Kubernetes Docs — Encrypting Confidential Data at Rest](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/) — как реально включается encryption at rest для API data, включая Secrets.

4. [Kubernetes Docs — Define Environment Variables for a Container](https://kubernetes.io/docs/tasks/inject-data-application/define-environment-variable-container/) — точная семантика `env` и `envFrom`.

5. [Kubernetes Docs — Volumes](https://kubernetes.io/docs/concepts/storage/volumes/) — важный раздел про ConfigMap/Secret volumes и `subPath` limitations.

6. [Spring Boot Docs — Externalized Configuration](https://docs.spring.io/spring-boot/reference/features/external-config.html) — как Spring Boot собирает configuration property sources.

7. [Spring Cloud Kubernetes — ConfigMap PropertySource](https://docs.spring.io/spring-cloud-kubernetes/reference/property-source-config/configmap-propertysource.html) — когда нужно подключать Kubernetes ConfigMap/Secret как Spring `PropertySource`.

8. [External Secrets Operator Docs](https://external-secrets.io/) — production-подход к синхронизации секретов из AWS/GCP/Azure/Vault/1Password/etc. в Kubernetes.

9. [Bitnami Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets) — GitOps-подход, где в Git лежит encrypted custom resource, а не plain Secret.

10. [Хабр — Kubernetes ConfigMaps и Secrets: как правильно управлять конфигурациями и секретами](https://habr.com/ru/companies/beeline_cloud/articles/864222/) — русскоязычный обзор с практическим контекстом.

11. [Хабр/Флант — ConfigMaps в Kubernetes: нюансы, о которых стоит знать](https://habr.com/ru/companies/flant/articles/498970/) — полезно именно про нюансы updates/reload и сторонние решения.

12. [TechWorld with Nana — Kubernetes ConfigMap and Secret explained](https://www.techworld-with-nana.com/post/kubernetes-configmap-and-secret-explained) — хороший визуальный beginner-to-mid материал; после него закрепить официальными docs.

13. YouTube-направление: `TechWorld with Nana Kubernetes ConfigMap Secret volumes demo` — для визуального понимания env vs volume.

14. YouTube-направление: `DevOps Toolkit External Secrets Operator Kubernetes` — для GitOps/External Secrets practical flow.

---

## Недостающие смежные темы

- [[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]] — readiness/liveness/startup probes часто ломаются из-за неправильного config/secret startup behavior.

- [[11_Docker_Kubernetes_DevOps/Helm Basics|Helm Basics]] — checksum annotation, values, templates и release history нужны для безопасного rollout ConfigMap/Secret.

- [[11_Docker_Kubernetes_DevOps/CI CD for Java|CI CD for Java]] — секреты не должны утекать в pipeline logs/artifacts; rollout должен быть воспроизводимым.

- [[11_Docker_Kubernetes_DevOps/Docker Production Images|Docker Production Images]] — config не должен быть baked into image, а secrets не должны попадать в layers.

- [[06_Spring_Enterprise/Spring Boot Autoconfiguration|Spring Boot Autoconfiguration]] — важно понимать property source order и почему env может переопределить mounted config.

- [[06_Spring_Enterprise/Spring Security JWT OAuth2 OIDC|Spring Security JWT OAuth2 OIDC]] — ключи подписи JWT, client secrets и JWKS rotation часто проходят через Kubernetes Secret.

- [[12_Observability_Production/Observability Master Map|Observability Master Map]] — нужны alerts на failed secret sync, failed rollout, auth errors после rotation и config drift.

- External Secrets Operator — отдельная заметка нужна для provider sync, refresh interval, status conditions, failure modes и GitOps.

- SOPS Sealed Secrets Vault — отдельная заметка по безопасному хранению secrets в Git и управлению ключами.
