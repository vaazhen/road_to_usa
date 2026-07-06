---
type: skill
area: Platform
level: senior
status: weak
current_score: 1
target_score: 3
priority: P1
review: 2026-07-03
tags:
  - senior
  - java-backend
  - platform
related:
---

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]]"

  - "[[11_Docker_Kubernetes_DevOps/Docker Production Images|Docker Production Images]]"

  - "[[11_Docker_Kubernetes_DevOps/CI CD for Java|CI CD for Java]]"

  - "[[11_Docker_Kubernetes_DevOps/Docker Compose|Docker Compose]]"

  - "[[06_Spring_Enterprise/Spring Boot Autoconfiguration|Spring Boot Autoconfiguration]]"

  - "[[12_Observability_Production/Observability Master Map|Observability Master Map]]"

---

# Helm Basics

## TL;DR

Helm — это package manager для Kubernetes: он берёт chart, подставляет `values`, рендерит Kubernetes manifests и применяет их в cluster как release с историей upgrades/rollbacks.

На Senior Java Backend уровне Helm надо понимать не как «шаблонизатор YAML», а как deployment contract между приложением, платформой и CI/CD: кто задаёт image tag, resources, probes, secrets, ingress, rollout strategy и rollback semantics.

Главный риск: Helm легко превращает Kubernetes-манифесты в нечитабельный шаблонный DSL. Хороший chart делает production-настройки явными, проверяемыми и безопасными для upgrade.

---

## Mental model

Helm — это не «генератор YAML», а сборочная форма для релиза в Kubernetes.

Представь, что у тебя есть типовая форма договора на аренду сервиса в кластере. В договоре есть неизменяемые юридические блоки: `Deployment`, `Service`, `Ingress`, `ServiceAccount`, `ConfigMap`, `HPA`. Это templates. Есть поля, которые меняются от арендатора к арендатору: `image.tag`, `replicaCount`, `resources`, `env`, `ingress.host`, `secretRefs`. Это `values.yaml`.

Helm не «угадывает», что правильно для production. Он только берёт форму, подставляет значения и отправляет результат в Kubernetes API. Если в форме плохие условия — например, нет readiness probe, нет resource limits, секреты лежат plain text в values — Helm аккуратно и надёжно задеплоит плохой production.

Где метафора ломается так же, как реальный Helm:

- договор можно заполнить валидно, но юридически плохо — chart может успешно рендериться, но быть operationally unsafe;

- разные арендаторы могут переопределить поля по-разному — values precedence может дать неожиданный итог;

- подпись старого договора хранится в архиве — Helm release history хранит revisions и позволяет rollback;

- rollback договора не откатывает реальный бизнес-факт — `helm rollback` не откатывает миграции БД и внешние side effects;

- если форма слишком «умная», юристы перестают понимать документ — чрезмерные `if`, `tpl`, nested values и helper templates делают chart неподдерживаемым.

> [!warning] Senior-формулировка

> Helm решает packaging и release management для Kubernetes resources. Он не заменяет Kubernetes controller semantics, GitOps policy, secrets management, migration strategy, SLO, rollout safety и observability.

---

## Как это работает внутри

Helm работает в три ключевые фазы: загрузка chart, render templates, apply manifests. В Helm 3 нет Tiller: CLI напрямую общается с Kubernetes API от имени текущего пользователя/service account.

```mermaid

flowchart TD

  A[Chart directory or OCI chart] --> B[Helm CLI]

  C[values.yaml] --> B

  D[values override files] --> B

  E[--set and --set-string] --> B

  B --> F[Render Go templates]

  F --> G[Kubernetes YAML manifests]

  G --> H[Validate with Kubernetes API]

  H --> I[Create or patch resources]

  I --> J[Store release revision in cluster]

  J --> K[Upgrade rollback history]

```

Chart — это директория или archive с описанием Kubernetes-релиза.

```text

my-service/

  Chart.yaml

  values.yaml

  templates/

    deployment.yaml

    service.yaml

    ingress.yaml

    _helpers.tpl

    tests/

      connection-test.yaml

  charts/

  crds/

```

| Файл/директория    | Роль                                                    | Senior-нюанс                                                                            |
| ------------------ | ------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `Chart.yaml`       | Metadata chart: name, version, appVersion, dependencies | `version` — версия chart, `appVersion` — версия приложения; это разные вещи             |
| `values.yaml`      | Default configuration                                   | Не должен содержать секреты и env-specific production values                            |
| `templates/`       | Go templates Kubernetes manifests                       | Сложность templates должна быть ограничена, иначе chart станет DSL-адом                 |
| `_helpers.tpl`     | Named templates для имён, labels, selectors             | Менять selector labels после релиза опасно: Kubernetes может запретить immutable fields |
| `charts/`          | Vendored dependencies                                   | Лучше фиксировать версии dependencies и обновлять явно                                  |
| `crds/`            | CustomResourceDefinitions                               | CRD lifecycle отличается от обычных templates; upgrades требуют отдельной дисциплины    |
| `templates/tests/` | Helm tests через hook `helm.sh/hook: test`              | Тесты должны проверять release smoke, а не заменять integration tests                   |

---

### Chart, release, revision

| Термин   | Что значит                                            | Пример                             |
| -------- | ----------------------------------------------------- | ---------------------------------- |
| Chart    | Пакет с templates и default values                    | `orders-api-1.4.2.tgz`             |
| Release  | Конкретная установка chart в namespace                | `orders-prod`                      |
| Revision | Версия release history после install/upgrade/rollback | `orders-prod.v17`                  |
| Values   | Конфигурация, подставляемая в templates               | `image.tag=2026.07.03-15`          |
| Manifest | Итоговый Kubernetes YAML после render                 | `Deployment`, `Service`, `Ingress` |

Один и тот же chart можно установить несколько раз как разные releases: `orders-dev`, `orders-staging`, `orders-prod`. Это удобно, но опасно, если chart неявно генерирует имена ресурсов и selectors.

---

### Values precedence

Helm собирает итоговые values из нескольких источников. На практике именно precedence часто ломает production deployment.

| Источник        | Пример                               |                               Приоритет |
| --------------- | ------------------------------------ | --------------------------------------: |
| Chart defaults  | `values.yaml`                        |                                  Низкий |
| Values file     | `-f values-prod.yaml`                |                                    Выше |
| Несколько files | `-f base.yaml -f prod.yaml`          |           Правый файл перекрывает левый |
| CLI scalar      | `--set image.tag=abc123`             |                                Ещё выше |
| CLI string      | `--set-string feature.enabled=false` | Как override, но без YAML type coercion |
| CLI file/json   | `--set-file`, `--set-json`           |                                 Высокий |

> [!danger] Edge case

> `--set feature.enabled=false` может стать boolean, а `--set-string feature.enabled=false` останется строкой. Для templates это разные значения. На собесе это хороший follow-up к вопросу про production surprises.

---

### Install, upgrade, rollback

Базовый lifecycle release:

```mermaid

sequenceDiagram

  participant CI as CI CD

  participant Helm as Helm CLI

  participant API as Kubernetes API

  participant Store as Release Secret

  participant Workload as Deployment Pods

  CI->>Helm: helm upgrade --install orders ./chart -f prod.yaml

  Helm->>Helm: render templates with values

  Helm->>API: create patch resources

  API->>Workload: rollout new ReplicaSet

  Helm->>Store: save release revision

  CI->>Helm: helm status or helm test

  CI->>Helm: helm rollback orders 17 if needed

```

Основные команды:

```bash

helm lint ./charts/orders

helm template orders ./charts/orders -f values-prod.yaml

helm upgrade --install orders ./charts/orders \

  --namespace prod \

  --create-namespace \

  -f values-prod.yaml \

  --set image.tag=2026.07.03-abc123 \

  --atomic \

  --wait \

  --timeout 5m

helm history orders -n prod

helm rollback orders 17 -n prod --wait

helm uninstall orders -n prod

```

| Команда                  | Что делает                        | Production-нюанс                              |
| ------------------------ | --------------------------------- | --------------------------------------------- |
| `helm template`          | Рендерит manifests локально       | Must-have в CI перед deploy                   |
| `helm lint`              | Проверяет chart на базовые ошибки | Не гарантирует operational safety             |
| `helm install`           | Создаёт release                   | В CI чаще используют `upgrade --install`      |
| `helm upgrade`           | Обновляет release                 | Может упереться в immutable Kubernetes fields |
| `helm rollback`          | Возвращает release к revision     | Не откатывает БД и внешние side effects       |
| `helm test`              | Запускает тестовые hooks          | Smoke после install/upgrade                   |
| `helm dependency update` | Загружает chart dependencies      | Нужен lock/контроль versions                  |

`--atomic` при failed upgrade откатывает изменения Helm release. При этом `--wait` включается автоматически. Но это не транзакция всего production: миграции, external APIs, Kafka events, manual DB changes и CRD side effects остаются отдельной проблемой.

---

### Templates: Go template + Sprig + Helm objects

Helm templates — это Go template engine плюс функции Sprig и встроенные объекты Helm.

Минимальный `Deployment`:

```yaml

apiVersion: apps/v1

kind: Deployment

metadata:

  name: {{ include "orders.fullname" . }}

  labels:

    {{- include "orders.labels" . | nindent 4 }}

spec:

  replicas: {{ .Values.replicaCount }}

  selector:

    matchLabels:

      {{- include "orders.selectorLabels" . | nindent 6 }}

  template:

    metadata:

      labels:

        {{- include "orders.selectorLabels" . | nindent 8 }}

    spec:

      containers:

        - name: orders

          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"

          imagePullPolicy: {{ .Values.image.pullPolicy }}

          ports:

            - name: http

              containerPort: {{ .Values.service.port }}

          readinessProbe:

            httpGet:

              path: /actuator/health/readiness

              port: http

          livenessProbe:

            httpGet:

              path: /actuator/health/liveness

              port: http

          resources:

            {{- toYaml .Values.resources | nindent 12 }}

```

Типичные built-in objects:

| Object          | Что содержит                     | Пример                                |
| --------------- | -------------------------------- | ------------------------------------- |
| `.Values`       | Итоговые values                  | `.Values.image.tag`                   |
| `.Chart`        | Metadata из `Chart.yaml`         | `.Chart.Name`                         |
| `.Release`      | Release metadata                 | `.Release.Name`, `.Release.Namespace` |
| `.Capabilities` | Возможности cluster/API versions | `.Capabilities.APIVersions.Has`       |
| `.Template`     | Информация о template file       | `.Template.Name`                      |
| `$`             | Root context                     | Нужен внутри `range`/`with`           |

> [!info] Context trap

> Внутри `range` и `with` точка `.` меняется. Если нужен root context, используй `$`. Это одна из самых частых причин странных template bugs.

Пример с `range`:

```yaml

env:

{{- range $name, $value := .Values.env }}

  - name: {{ $name | quote }}

    value: {{ $value | quote }}

{{- end }}

```

Пример с root context внутри `range`:

```yaml

{{- range .Values.extraPorts }}

- name: {{ .name }}

  port: {{ .port }}

  app: {{ $.Chart.Name }}

{{- end }}

```

---

### Helpers, labels, selectors

Хороший chart почти всегда выносит naming и labels в `_helpers.tpl`.

```gotemplate

{{- define "orders.name" -}}

{{- default .Chart.Name .Values.nameOverride | trunc 63 | trimSuffix "-" -}}

{{- end -}}



{{- define "orders.fullname" -}}

{{- if .Values.fullnameOverride -}}

{{- .Values.fullnameOverride | trunc 63 | trimSuffix "-" -}}

{{- else -}}

{{- printf "%s-%s" .Release.Name (include "orders.name" .) | trunc 63 | trimSuffix "-" -}}

{{- end -}}

{{- end -}}



{{- define "orders.selectorLabels" -}}

app.kubernetes.io/name: {{ include "orders.name" . }}

app.kubernetes.io/instance: {{ .Release.Name }}

{{- end -}}



{{- define "orders.labels" -}}

helm.sh/chart: {{ .Chart.Name }}-{{ .Chart.Version | replace "+" "_" }}

{{ include "orders.selectorLabels" . }}

app.kubernetes.io/version: {{ .Chart.AppVersion | quote }}

app.kubernetes.io/managed-by: {{ .Release.Service }}

{{- end -}}

```

> [!warning] Selector labels

> Не добавляй в `selectorLabels` то, что меняется между релизами: `appVersion`, `chart version`, `image tag`. Selector у Deployment immutable. Ошибка здесь ломает upgrade.

---

### Hooks and tests

Helm hooks позволяют выполнить resources в определённые моменты lifecycle: `pre-install`, `post-install`, `pre-upgrade`, `post-upgrade`, `pre-delete`, `post-delete`, `test`.

```yaml

apiVersion: batch/v1

kind: Job

metadata:

  name: {{ include "orders.fullname" . }}-db-check

  annotations:

    "helm.sh/hook": pre-upgrade

    "helm.sh/hook-weight": "0"

    "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded

spec:

  template:

    spec:

      restartPolicy: Never

      containers:

        - name: db-check

          image: postgres:17-alpine

          command: ["sh", "-c", "echo check db migration safety"]

```

| Hook           | Где полезен                              | Где опасен                             |
| -------------- | ---------------------------------------- | -------------------------------------- |
| `pre-install`  | Инициализация release-specific resources | Side effects до готовности приложения  |
| `pre-upgrade`  | Backup/check перед upgrade               | Долгие jobs блокируют deployment       |
| `post-upgrade` | Smoke checks, notifications              | Сложно откатывать side effects         |
| `pre-delete`   | Graceful drain                           | Может зависнуть uninstall              |
| `test`         | Smoke validation after deploy            | Не должен быть heavy integration suite |

Helm test — это Pod или Job с аннотацией `helm.sh/hook: test`. Успех — exit code 0.

```yaml

apiVersion: batch/v1

kind: Job

metadata:

  name: {{ include "orders.fullname" . }}-smoke

  annotations:

    "helm.sh/hook": test

spec:

  template:

    spec:

      restartPolicy: Never

      containers:

        - name: curl

          image: curlimages/curl:8.10.1

          command: ["curl", "-f", "http://{{ include \"orders.fullname\" . }}:{{ .Values.service.port }}/actuator/health"]

```

---

### Helm в GitOps

В GitOps Helm часто используется не напрямую из CI, а как render engine внутри Argo CD или Flux. Тогда источник истины — Git, а не локальный `helm upgrade`.

```mermaid

flowchart LR

  A[Git repo chart values] --> B[Argo CD or Flux]

  B --> C[Helm render]

  C --> D[Kubernetes manifests]

  D --> E[Cluster apply]

  E --> F[Drift detection]

  F --> B

```

| Подход                  | Как деплоит                             | Плюсы                               | Риски                                          |
| ----------------------- | --------------------------------------- | ----------------------------------- | ---------------------------------------------- |
| CI calls Helm           | Pipeline делает `helm upgrade`          | Просто, явно, быстро                | Drift, credentials в CI, сложнее audit         |
| GitOps renders Helm     | Argo/Flux sync из Git                   | Audit, drift correction, pull-based | Нужно понимать values precedence в GitOps tool |
| Helmfile                | Декларативно управляет многими releases | Удобно для multi-env                | Ещё один слой abstraction                      |
| Raw manifests/Kustomize | Без Helm charts                         | Меньше template magic               | Сложнее package/reuse dependencies             |

> [!tip] Senior-позиция

> Для platform teams нормально использовать Helm как packaging format, а GitOps controller как deployment mechanism. В этом случае CI собирает image и обновляет Git values/tag, но не делает прямой `helm upgrade` в production cluster.

---

## Senior answer (30-60 секунд на собесе)

Helm — это package manager и release manager для Kubernetes. Он упаковывает набор Kubernetes resources в chart, рендерит templates с values и устанавливает результат в cluster как release с revision history.

В production Helm нужен, чтобы стандартизировать deployment contract: image, replicas, probes, resources, ingress, service account, config, secrets references, HPA и upgrade/rollback process. Под капотом Helm читает chart, объединяет values по precedence, выполняет Go templates, применяет manifests через Kubernetes API и сохраняет release state в cluster.

Ломается Helm на чрезмерно сложных templates, неявных values overrides, immutable fields, плохих selectors, hooks с side effects, секретах в values, CRD lifecycle и ложной уверенности, что `helm rollback` откатит всё. Trade-off: Helm даёт повторяемость и packaging, но добавляет template complexity и может спрятать Kubernetes-семантику. Не стоит использовать Helm для бизнес-логики, миграций без отдельной стратегии, динамической runtime-конфигурации и случаев, где проще держать raw manifests или Kustomize.

---

## Production case

Симптом: после очередного deploy `orders-api` через Helm production upgrade стал падать с ошибкой Kubernetes про immutable field в `Deployment.spec.selector`. При этом локально `helm template` выглядел валидно, а `helm lint` проходил.

Фрагмент старого helper:

```gotemplate

{{- define "orders.selectorLabels" -}}

app.kubernetes.io/name: {{ include "orders.name" . }}

app.kubernetes.io/instance: {{ .Release.Name }}

app.kubernetes.io/version: {{ .Chart.AppVersion | quote }}

{{- end -}}

```

После релиза поменяли `appVersion` с `1.18.4` на `1.19.0`. Этот label использовался не только в pod metadata, но и в `spec.selector.matchLabels`.

Гипотезы:

- баг Helm upgrade;

- несовместимость Kubernetes API;

- проблема с Argo CD sync;

- ошибка в chart helper;

- изменение имени release.

Как проверяли:

```bash

helm get manifest orders -n prod > old.yaml

helm template orders ./charts/orders -f values-prod.yaml --set image.tag=1.19.0 > new.yaml

diff -u old.yaml new.yaml | less

kubectl get deploy orders-api -n prod -o yaml | yq '.spec.selector.matchLabels'

```

Root cause: в selector labels попал `app.kubernetes.io/version`, который меняется от релиза к релизу. Kubernetes selector immutable, поэтому Deployment нельзя было patch-нуть.

Фикс:

```gotemplate

{{- define "orders.selectorLabels" -}}

app.kubernetes.io/name: {{ include "orders.name" . }}

app.kubernetes.io/instance: {{ .Release.Name }}

{{- end -}}



{{- define "orders.labels" -}}

helm.sh/chart: {{ .Chart.Name }}-{{ .Chart.Version | replace "+" "_" }}

{{ include "orders.selectorLabels" . }}

app.kubernetes.io/version: {{ .Chart.AppVersion | quote }}

app.kubernetes.io/managed-by: {{ .Release.Service }}

{{- end -}}

```

Миграция для уже сломанного release: создали новый Deployment name через planned migration window, временно переключили Service selector на стабильные labels, потом удалили старый Deployment. `--force` не использовали автоматически, потому что replacement strategy могла бы вызвать downtime.

Как предотвратили повтор:

- добавили chart unit tests на selector labels;

- добавили CI diff между previous deployed manifest и new rendered manifest;

- запретили dynamic labels в selector helpers;

- добавили rule: `selectorLabels` содержит только stable identity labels;

- `helm template` + `kubeconform` + policy checks стали обязательной стадией CI.

---

## Что упускают на Middle, но обязаны знать на Senior

1. Helm рендерит YAML, но Kubernetes semantics всё равно главнее. Валидный chart может создать плохой Deployment: без probes, с mutable selector labels, без resources, с неправильным rollout strategy.

2. `values.yaml` — это API chart-а. Если values хаотичные, chart становится unstable public contract. Senior проектирует values как интерфейс: ясные defaults, schema, backward compatibility, deprecation.

3. `helm rollback` не равен business rollback. Он возвращает Kubernetes manifests к старой revision, но не откатывает DB migrations, Kafka events, S3 files, external webhooks и CRD side effects.

4. Hooks — мощный, но опасный механизм. Senior использует их ограниченно: smoke tests, pre-flight checks, аккуратные jobs. Тяжёлые миграции и side effects лучше выносить в отдельную deployment strategy.

5. CRDs живут не как обычные resources. Установка CRD, upgrade CRD schema, conversion webhooks и удаление CRD требуют отдельного lifecycle, иначе можно сломать controllers и custom resources.

6. `--atomic --wait` не делает rollout идеальным. Он ждёт readiness определённых resources и делает rollback при failure, но не понимает бизнес-SLO, error budget, slow burn ошибок и downstream incompatibility.

7. Helm в GitOps имеет другой ownership model. Если руками сделать `helm upgrade` в cluster, GitOps controller может откатить drift. Senior объясняет, кто источник истины: CI, Git, Argo CD, Flux или platform pipeline.

8. Template complexity — архитектурный долг. Много `tpl`, nested `if`, `lookup`, conditional resources и магических defaults делают chart труднее, чем raw Kubernetes manifests.

---

## Типичные ошибки и антипаттерны

### 1. Dynamic labels в selector

Плохо:

```yaml

selector:

  matchLabels:

    app.kubernetes.io/name: {{ include "orders.name" . }}

    app.kubernetes.io/version: {{ .Chart.AppVersion | quote }}

```

Почему ломается: `spec.selector` immutable у Deployment. При смене `appVersion` upgrade может упасть.

Правильно:

```yaml

selector:

  matchLabels:

    app.kubernetes.io/name: {{ include "orders.name" . }}

    app.kubernetes.io/instance: {{ .Release.Name }}

```

---

### 2. Секреты в values

Плохо:

```yaml

postgres:

  username: orders

  password: super-secret-prod-password

```

Почему ломается: values попадают в Git, CI logs, Helm release history и backup cluster secrets. Даже если Kubernetes Secret base64-encoded, это не security boundary.

Лучше: chart принимает ссылки на уже созданный secret.

```yaml

postgres:

  existingSecret: orders-db-credentials

  usernameKey: username

  passwordKey: password

```

Template:

```yaml

env:

  - name: DB_PASSWORD

    valueFrom:

      secretKeyRef:

        name: {{ .Values.postgres.existingSecret }}

        key: {{ .Values.postgres.passwordKey }}

```

---

### 3. Неограниченные resources

Плохо:

```yaml

resources: {}

```

Почему ломается: без requests scheduler не понимает реальную потребность pod, HPA может работать некорректно, а noisy neighbor может выбить latency.

Лучше:

```yaml

resources:

  requests:

    cpu: 250m

    memory: 512Mi

  limits:

    memory: 768Mi

```

Для Java CPU limit требует отдельного понимания JVM ergonomics. См. [[11_Docker_Kubernetes_DevOps/Docker Production Images|Docker Production Images]] и [[09_System_Design/Capacity Estimation|Capacity Estimation]].

---

### 4. `latest` image tag

Плохо:

```yaml

image:

  repository: registry.example.com/orders-api

  tag: latest

```

Почему ломается: release history перестаёт быть воспроизводимой. Один и тот же Helm revision через неделю может указывать на другой image.

Лучше:

```yaml

image:

  repository: registry.example.com/orders-api

  tag: "2026.07.03-9f4a1c2"

  digest: ""

```

Ещё лучше для production — deploy by digest.

---

### 5. Слишком умный `tpl`

Плохо:

```yaml

value: {{ tpl .Values.dynamicTemplate . }}

```

Почему ломается: пользователь values получает возможность выполнять template expressions. Это усложняет audit и может открыть неожиданные security/operational risks.

Лучше: держать values как данные, а не как код. `tpl` использовать точечно и документировать.

---

### 6. Migrations как `post-install` без idempotency

Плохо:

```yaml

metadata:

  annotations:

    "helm.sh/hook": post-install,post-upgrade

```

Почему ломается: hook job может выполниться повторно после retry, rollback, partial failure. Если миграция не идемпотентна, получишь split brain между app version и DB schema.

Лучше: использовать Flyway/Liquibase с явной migration strategy и отдельными rollout gates. См. [[07_Databases/Flyway Liquibase|Flyway Liquibase]].

---

### 7. Один огромный chart на всё

Плохо: один chart содержит API, worker, DB, Kafka topics, monitoring, ingress, CRDs, dashboards, alert rules и migration jobs.

Почему ломается: blast radius upgrade становится слишком большим. Невозможно независимо откатывать компоненты.

Лучше: разделять application chart, platform dependencies, observability rules и CRD/controllers. Aggregation допустима, но ownership должен быть явным.

---

## Практика руками

1. **Собери минимальный chart для Spring Boot API.**

   Создай `Deployment`, `Service`, `ConfigMap`, readiness/liveness probes, resources. Проверка: `helm template` генерирует валидный YAML, `kubectl apply --dry-run=server` проходит.

2. **Проверь values precedence.**

   Сделай `values.yaml`, `values-dev.yaml`, `values-prod.yaml` и override через `--set image.tag=...`. Проверка: `helm template` показывает ожидаемый итоговый image tag и replicas.

3. **Сломай selector labels и поймай immutable field.**

   Добавь `appVersion` в selector, установи chart, поменяй appVersion и сделай upgrade. Проверка: Kubernetes выдаёт immutable selector error. Потом исправь helper.

4. **Добавь JSON schema для values.**

   Создай `values.schema.json`, запрети пустой `image.repository`, ограничь `service.type`. Проверка: `helm lint` падает на невалидных values.

5. **Сделай Helm test.**

   Добавь `templates/tests/smoke.yaml`, который делает HTTP-запрос к service. Проверка: `helm test <release>` возвращает success только если endpoint отвечает.

6. **Сравни `helm upgrade` и `--atomic --wait`.**

   Сделай bad readiness probe и deploy с `--atomic --wait`. Проверка: release откатывается, но event logs показывают rollout failure.

7. **Подключи chart в CI.**

   Pipeline: `helm lint`, `helm template`, `kubeconform`, policy check, package chart. Проверка: invalid resources блокируют merge.

---

## Interview questions

1. Что такое Helm chart, release и revision?

2. Чем `Chart.yaml` `version` отличается от `appVersion`?

3. Как Helm объединяет values из разных источников?

4. Что делает `helm template` и чем он отличается от `helm install --dry-run`?

5. Почему `helm lint` не гарантирует production-ready chart?

6. Что делает `helm upgrade --install`?

7. Чем опасен `--set` в CI/CD?

8. Что значит `--atomic` и какие его ограничения?

9. Что реально откатывает `helm rollback`?

10. Почему `latest` image tag плох для Helm release history?

11. Что нельзя класть в `values.yaml`?

12. Как правильно передавать secrets в chart?

13. Что такое `_helpers.tpl`?

14. Почему selector labels должны быть стабильными?

15. Какие labels можно менять между релизами, а какие нельзя?

16. Что происходит с context `.` внутри `range`?

17. Зачем нужен root context `$`?

18. Когда использовать `include`, а когда `template`?

19. Зачем `nindent` в Helm templates?

20. Чем опасен `tpl`?

21. Как устроены Helm hooks?

22. Когда использовать `pre-upgrade` hook?

23. Почему миграции БД через hooks могут быть опасны?

24. Что такое Helm test?

25. Как сделать smoke test release?

26. Как Helm хранит release state в cluster?

27. Что будет, если удалить release secret руками?

28. Как Helm работает с namespaces?

29. Что делает `--create-namespace`?

30. Как debug-ить failed Helm release?

31. Как посмотреть manifests установленного release?

32. Как сравнить rendered manifests до upgrade?

33. Что такое chart dependencies?

34. Как фиксировать versions dependencies?

35. Чем library chart отличается от application chart?

36. Что особенного в CRDs внутри Helm chart?

37. Почему CRD upgrades нельзя воспринимать как обычный deployment?

38. Как Helm используется в Argo CD или Flux?

39. Кто должен быть source of truth: CI или GitOps?

40. Как избежать drift между cluster и Git?

41. Как организовать values для dev/staging/prod?

42. Почему values — это API chart-а?

43. Что такое `values.schema.json` и зачем он нужен?

44. Какие проверки chart должны быть в CI?

45. Как валидировать manifests против Kubernetes schema?

46. Как Helm связан с Docker image digest?

47. Как Helm chart должен описывать probes и resources для Spring Boot?

48. Как безопасно деплоить breaking changes в Kubernetes resources?

49. Когда лучше не использовать Helm?

50. Чем Helm отличается от Kustomize?

---

## 50 follow-up questions

1. Почему `helm rollback` может сделать ситуацию хуже после DB migration?

2. Что произойдёт, если поменять `service.spec.clusterIP` через Helm upgrade?

3. Какие Kubernetes fields чаще всего immutable и ломают Helm upgrade?

4. Почему `helm upgrade --force` нельзя делать default-стратегией?

5. Как сделать chart backward compatible по values?

6. Как deprecate старый values key без silent breakage?

7. Как проверить, что chart не создаёт resources вне нужного namespace?

8. Почему `lookup` в templates опасен для GitOps?

9. Что будет, если `helm template` запускается без доступа к cluster, а template использует `.Capabilities`?

10. Как проверить compatibility chart-а с несколькими Kubernetes versions?

11. Почему `Capabilities.APIVersions.Has` может вести себя по-разному в CI и cluster?

12. Как делать conditional Ingress API для разных Kubernetes versions?

13. Что опаснее: большой values файл или много маленьких values файлов?

14. Как организовать common values без copy-paste между services?

15. Когда нужен umbrella chart?

16. Почему umbrella chart может увеличить blast radius?

17. Как отделить platform chart от application chart?

18. Как version-ить chart при изменении только default values?

19. Как version-ить chart при breaking change в values schema?

20. Почему `appVersion` не должен автоматически быть image tag без контроля CI?

21. Как хранить chart в OCI registry?

22. Чем OCI chart registry отличается от classic Helm repo?

23. Как подписывать и проверять provenance chart-а?

24. Как связать SBOM/image attestation с Helm release?

25. Как сделать rollback by image digest?

26. Почему release history может стать security risk?

27. Как чистить старые revisions?

28. Что происходит при failed hook?

29. Как настроить hook delete policy?

30. Как понять, что hook job завис и блокирует upgrade?

31. Почему test hook не должен менять состояние системы?

32. Как реализовать canary с Helm?

33. Почему Helm сам по себе не делает canary analysis?

34. Как Helm сочетается с Argo Rollouts или Flagger?

35. Как отлаживать template whitespace bugs?

36. Почему `toYaml` + `nindent` лучше ручного YAML в сложных values?

37. Как избежать YAML type coercion bugs?

38. Почему `--set-string` иногда обязателен?

39. Как сделать chart unit tests?

40. Чем `helm unittest` отличается от `helm test`?

41. Как проверять rendered manifests через policy-as-code?

42. Как запретить privileged containers в chart?

43. Как гарантировать наличие resources requests/limits?

44. Как chart должен поддерживать PodDisruptionBudget?

45. Как chart должен поддерживать topology spread constraints?

46. Почему readiness probe важнее `--wait`?

47. Как Spring Boot Actuator endpoints связать с Helm values?

48. Как chart должен поддерживать graceful shutdown Java приложения?

49. Что делать, если production values лежат в нескольких репозиториях?

50. Как объяснить Helm на system design интервью без ухода в YAML details?

---

## Шпаргалка на 30 секунд

- Helm = chart + values → rendered Kubernetes manifests → release with revisions.

- `version` в `Chart.yaml` — версия chart; `appVersion` — версия приложения.

- Values precedence: defaults < `-f` files слева направо < `--set/--set-string`.

- `helm rollback` откатывает manifests, но не БД, events и внешние side effects.

- Не клади dynamic labels в selectors; selector должен быть стабильным.

- Production chart обязан иметь probes, resources, stable names/labels, secret refs, CI validation и понятный values API.

---

## Что почитать дальше

1. [Helm Docs — Charts](https://helm.sh/docs/topics/charts/) — базовая структура chart, `Chart.yaml`, `values.yaml`, `templates`, `charts`, `crds`.

2. [Helm Docs — Chart Template Guide](https://helm.sh/docs/chart_template_guide/) — Go templates, objects, functions, values, flow control; нужно для уверенного чтения chart-ов.

3. [Helm Docs — Chart Best Practices](https://helm.sh/docs/chart_best_practices/) — naming, labels, values, templates, dependencies и conventions для поддерживаемых chart-ов.

4. [Helm Docs — Chart Hooks](https://helm.sh/docs/topics/charts_hooks/) — lifecycle hooks, weights, delete policies; важно для понимания migration/test ловушек.

5. [Helm Docs — Chart Tests](https://helm.sh/docs/topics/chart_tests/) — как устроен `helm test` и почему это smoke validation release, а не полноценная test pyramid.

6. [Helm Docs — OCI Registries](https://helm.sh/docs/topics/registries/) — современный способ хранить charts как OCI artifacts в registry.

7. [Habr — Практическое руководство по созданию Helm чарта](https://habr.com/ru/articles/769046/) — русскоязычная практическая статья по структуре chart и templates.

8. [Habr / Flant — Создание пакетов для Kubernetes с Helm](https://habr.com/ru/companies/flant/articles/423239/) — старый, но полезный русскоязычный разбор структуры Helm chart; читать с поправкой на Helm 3.

9. YouTube поиск: `JUG.ru Helm Kubernetes`, `DevOps Toolkit Helm`, `TechWorld with Nana Helm` — хорошие видео для визуального закрепления install/upgrade/templates/GitOps сценариев.

---

## Недостающие смежные темы

- [[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]] — Helm chart обязан правильно задавать readiness/liveness/startup probes, иначе `--wait` не спасает.

- [[11_Docker_Kubernetes_DevOps/Docker Production Images|Docker Production Images]] — Helm деплоит image, но не делает его production-ready.

- [[11_Docker_Kubernetes_DevOps/CI CD for Java|CI CD for Java]] — chart validation, image tag injection, GitOps handoff и rollback strategy живут в pipeline.

- Spring Boot Actuator — health endpoints и graceful shutdown Java-сервиса напрямую отражаются в Helm values.

- Secrets Management — секреты нельзя хранить в values; нужны External Secrets, Sealed Secrets, Vault или cloud secret managers.

- Argo CD GitOps — Helm часто используется как render engine внутри GitOps, и это меняет ownership модели.

- Kubernetes Resource Management — requests/limits/HPA/PDB/topology spread должны быть отдельной сильной темой для Senior.

- [[07_Databases/Flyway Liquibase|Flyway Liquibase]] — миграции БД нельзя сводить к Helm hooks без стратегии expand/migrate/contract.
