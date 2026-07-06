---
type: skill
area: Observability
level: senior
status: weak
current_score: 2
target_score: 4
priority: P1
review: 2026-07-03
tags:
  - senior
  - java-backend
  - observability
related:
---

  - "[[12_Observability_Production/Observability Master Map|Observability Master Map]]"

  - "[[12_Observability_Production/Correlation ID Trace ID|Correlation ID Trace ID]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Debugging|Kubernetes Debugging]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Master Map|Kubernetes Master Map]]"

  - "[[11_Docker_Kubernetes_DevOps/Linux Networking TLS|Linux Networking TLS]]"

  - "[[12_Observability_Production/Prometheus Grafana|Spring Boot Actuator Metrics]]"

  - "[[12_Observability_Production/OpenTelemetry|OpenTelemetry]]"

  - "[[11_Docker_Kubernetes_DevOps/Docker Production Images|Docker Production Images]]"

---

# ELK Loki

## TL;DR

`ELK` / Elastic Stack — это logging/search stack вокруг `Elasticsearch`, `Logstash`/`Elastic Agent`/`Beats` и `Kibana`. Он силён там, где нужны full-text search, сложная индексация, ad-hoc queries, enrichment, security analytics, audit и долгий forensic search по большим объёмам логов.

`Loki` — logging system из Grafana ecosystem, который индексирует не весь текст логов, а metadata labels. Он силён там, где нужны дешёвые Kubernetes logs, быстрый переход от Grafana dashboard/trace к логам, LogQL, retention через object storage и контроль стоимости.

Senior-уровень: нельзя выбирать “ELK или Loki” по моде. Выбор зависит от access patterns: ищем ли мы любые слова внутри логов, или фильтруем по service/namespace/pod/trace_id и дальше grep-like ищем внутри stream. В Loki нельзя бездумно делать labels из `userId`, `traceId`, `podName`, `requestId` — это high cardinality и прямой путь к cost/performance incident.

Production-правило: логи должны быть structured JSON, иметь `trace_id`, `span_id`, `correlation_id`, `service.name`, `env`, `version`, `level`, `logger`, `message`, но не все эти поля должны становиться индексами/labels. Индексируй только то, по чему реально фильтруешь часто и что имеет bounded cardinality.

---

## Mental model

Представь два способа искать проблему в огромном архиве документов.

`ELK` — это библиотека, где каждое слово в каждой странице заранее проиндексировано. Ты можешь искать по любому тексту: email, exception, class name, order id, stacktrace fragment, JSON field. Это мощно, но дорого: индекс занимает место, ingestion тяжелее, mapping и shard management требуют дисциплины.

`Loki` — это склад коробок, где на коробках есть наклейки: `app=orders`, `namespace=prod`, `level=error`, `cluster=eu-1`. Ты сначала выбираешь коробки по labels, потом уже внутри читаешь строки логов через `|=`, `| json`, `| logfmt`, regexp и aggregation. Это дешевле и проще для Kubernetes logs, но если на каждую коробку наклеить уникальный `trace_id`, склад взорвётся от количества коробок.

Где метафора ломается как реальный production:

- ELK тоже может быть cost-efficient, если правильно настроены ILM/data streams/mappings/sampling/retention;

- Loki тоже может быть дорогим, если создать high-cardinality labels;

- Kibana и Grafana — не просто UI, а разные workflows расследования;

- logs без traces/metrics часто превращаются в “grep в темноте”;

- logging stack не чинит плохие logs: если приложение пишет неструктурированный мусор, stack только дороже хранит мусор.

> [!warning] Senior-формулировка

> Logging stack — это не место, где приложение должно компенсировать отсутствие metrics, traces, audit model и нормальных domain events. Logs нужны для debugging и forensic context, но alerts лучше строить по metrics/SLO, а business audit — отдельно проектировать.

---

## Как это работает внутри

Типовой путь логов в Kubernetes:

```mermaid

flowchart TD

  A[Java Spring Boot app] --> B[stdout/stderr JSON logs]

  B --> C[Container runtime log file]

  C --> D[Node log agent]

  D --> E{Destination}

  E --> F[Elasticsearch / Elastic Cloud]

  E --> G[Grafana Loki]

  F --> H[Kibana]

  G --> I[Grafana Explore]

  H --> J[Search dashboards alerts]

  I --> K[Logs metrics traces correlation]

```

На практике log agent обычно работает как `DaemonSet` на каждой node и читает container logs с host filesystem или через Kubernetes API.

```mermaid

sequenceDiagram

  participant App as Spring Boot App

  participant CRI as Container Runtime

  participant Node as Node log files

  participant Agent as Filebeat / Elastic Agent / Alloy

  participant Store as Elasticsearch or Loki

  participant UI as Kibana or Grafana

  App->>CRI: write JSON to stdout

  CRI->>Node: persist container log file

  Agent->>Node: tail /var/log/containers/*.log

  Agent->>Agent: parse, enrich, relabel, drop

  Agent->>Store: push batches

  UI->>Store: query logs

```

> [!note] Версия и scope

> Заметка ориентирована на Kubernetes + Java backend + observability practices 2026 года. Для Loki важно помнить: `Promtail` уже EOL, новые проекты лучше делать через Grafana Alloy или другой поддерживаемый collector. Для Elastic всё чаще используют Elastic Agent/Filebeat и data streams вместо старого “Logstash везде”.

---

## ELK / Elastic Stack

Elastic Stack исторически называют `ELK`: Elasticsearch + Logstash + Kibana. В современных production setups рядом часто есть Elastic Agent, Beats, Fleet, APM, data streams, ingest pipelines и Elastic Cloud.

```mermaid

flowchart LR

  A[Application logs] --> B[Filebeat / Elastic Agent]

  B --> C[Logstash optional]

  C --> D[Elasticsearch]

  B --> D

  D --> E[Kibana]

  D --> F[Alerts / Dashboards / Search]

```

| Компонент       | Роль                               | Senior-нюанс                                                                        |
| --------------- | ---------------------------------- | ----------------------------------------------------------------------------------- |
| Elasticsearch   | Storage + indexing + search engine | Сильный full-text search, но требует shard/index/mapping/retention discipline       |
| Logstash        | Pipeline processing/enrichment     | Мощный, но тяжёлый; не всегда нужен, если хватает ingest pipelines/agent processors |
| Kibana          | UI для search, dashboards, alerts  | Хорош для forensic search, Discover, dashboards, security use cases                 |
| Filebeat        | Lightweight log shipper            | Часто DaemonSet в Kubernetes; следит за log rotation и container logs               |
| Elastic Agent   | Unified agent                      | Упрощает fleet management, integrations и observability/security collection         |
| Ingest pipeline | Processing внутри Elasticsearch    | Удобно для parse/enrich/drop, но CPU уходит в ingest layer                          |

---

### Когда ELK подходит лучше

ELK обычно выигрывает, если нужно:

- искать по произвольному тексту и JSON fields;

- делать full-text search по stacktraces, exception messages, request bodies, audit messages;

- сложные ad-hoc queries от support/security teams;

- security analytics, audit, SIEM-like workflows;

- long forensic retention with searchable indexes;

- heavy enrichment: geoip, user-agent, tenant metadata, risk score;

- гибкие dashboards в Kibana и correlation с Elastic APM.

Пример query mindset:

```text

Найди все ERROR за последние 6 часов, где message содержит "deadlock" или exception.class = "PSQLException", service.name = orders-api, env = prod, а tenant.id = enterprise-42.

```

---

## Grafana Loki

Loki хранит logs как streams. Stream определяется набором labels. Вместо индексации полного текста Loki индексирует labels, а сами log lines хранятся chunks в storage backend.

```mermaid

flowchart LR

  A[App stdout logs] --> B[Grafana Alloy]

  B --> C[Loki distributor]

  C --> D[Loki ingester]

  D --> E[Object storage chunks]

  D --> F[Index]

  G[Grafana Explore] --> H[Loki querier]

  H --> F

  H --> E

```

| Компонент                | Роль                                    | Senior-нюанс                                                   |
| ------------------------ | --------------------------------------- | -------------------------------------------------------------- |
| Alloy                    | Collector/agent для logs/metrics/traces | Новый предпочтительный путь вместо Promtail                    |
| Distributor              | Принимает write requests                | Валидирует, rate limit, fan-out к ingesters                    |
| Ingester                 | Буферизует и пишет chunks               | Memory pressure и WAL/chunk tuning важны                       |
| Querier / Query frontend | Выполняет LogQL queries                 | Query performance зависит от labels, time range и selectivity  |
| Compactor                | Compaction + retention                  | Retention в Loki завязан на compactor и object store lifecycle |
| Object storage           | Хранит chunks                           | S3/GCS/Azure/object store cost и lifecycle важны               |
| Grafana                  | UI и correlation                        | Сильный workflow: dashboard → trace → logs                     |

---

### Когда Loki подходит лучше

Loki обычно выигрывает, если нужно:

- дешево собирать Kubernetes stdout/stderr logs;

- фильтровать по bounded labels: cluster, namespace, app, container, level;

- связывать logs с Grafana dashboards, Tempo traces, Prometheus metrics;

- делать troubleshooting по service/pod/deployment/time range;

- хранить много логов в object storage без дорогого full-text index;

- использовать LogQL для parsing и aggregation на query time;

- уменьшить cost по сравнению с full indexing.

Пример query mindset:

```logql

{cluster="prod-eu", namespace="orders", app="orders-api"}

  | json

  | level="ERROR"

  | trace_id="4bf92f3577b34da6a3ce929d0e0e4736"

```

> [!danger] Главный Loki-риск

> Loki labels должны быть low-cardinality. Не делай label из `trace_id`, `request_id`, `user_id`, `email`, `order_id`, `ip`, `pod_uid`, timestamp или exception message. Эти поля лучше оставлять внутри JSON log line и фильтровать через parsing stage/query.

---

## ELK vs Loki

| Критерий                | ELK / Elastic                        | Loki                                              |
| ----------------------- | ------------------------------------ | ------------------------------------------------- |
| Индексация              | Индексирует fields/text              | Индексирует labels, не полный текст               |
| Поиск                   | Сильный ad-hoc/full-text search      | Сначала label selector, потом filter/parse        |
| Стоимость               | Может быть выше из-за indexes/shards | Обычно дешевле при правильных labels              |
| Kubernetes logs         | Хорошо через Filebeat/Agent          | Очень хорошо через Alloy + labels                 |
| Cardinality risk        | Mapping/shards/field explosion       | Label cardinality / stream explosion              |
| UI                      | Kibana                               | Grafana Explore                                   |
| Traces/metrics workflow | Elastic Observability/APM            | Grafana LGTM: Loki/Grafana/Tempo/Mimir/Prometheus |
| Retention               | ILM/data tiers/snapshots             | Compactor + object storage retention              |
| Сложные queries         | Сильная сторона                      | Возможны, но не full-text engine                  |
| Best default            | Security/search-heavy/audit-heavy    | Kubernetes app logs + Grafana stack               |

Коротко:

```text

ELK = search-first logging.

Loki = label-first logging.

```

---

## Structured logging для Java/Spring Boot

Плохой лог:

```text

Failed to process order 123 for user 456 error timeout

```

Лучше JSON:

```json

{

  "timestamp": "2026-07-03T12:00:00.123Z",

  "level": "ERROR",

  "service.name": "orders-api",

  "service.version": "1.4.8",

  "env": "prod",

  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",

  "span_id": "00f067aa0ba902b7",

  "correlation_id": "req-7f3a9",

  "logger": "com.example.orders.OrderService",

  "message": "Failed to process order",

  "order_id": "ord_123",

  "error.type": "java.net.SocketTimeoutException",

  "error.message": "Read timed out"

}

```

Для Spring Boot + Logback часто используют `logstash-logback-encoder`:

```xml

<configuration>

  <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">

    <encoder class="net.logstash.logback.encoder.LoggingEventCompositeJsonEncoder">

      <providers>

        <timestamp/>

        <logLevel/>

        <loggerName/>

        <threadName/>

        <message/>

        <mdc/>

        <stackTrace/>

      </providers>

    </encoder>

  </appender>



  <root level="INFO">

    <appender-ref ref="STDOUT"/>

  </root>

</configuration>

```

С MDC:

```java

package demo;



import org.slf4j.MDC;



final class LogContext {

    static void putRequestContext(String correlationId, String userId) {

        MDC.put("correlation_id", correlationId);

        MDC.put("user_id", userId);

    }



    static void clear() {

        MDC.clear();

    }

}

```

> [!warning] PII rule

> `user_id` иногда можно логировать как technical identifier, но email, phone, full name, raw token, address, payment data и request body с PII нельзя без redaction, policy и retention controls.

---

## Какие поля делать labels/indexes

### Для Loki labels

Хорошие labels:

```yaml

cluster: prod-eu

namespace: orders

app: orders-api

container: orders-api

env: prod

level: error

```

Плохие labels:

```yaml

trace_id: 4bf92f3577b34da6a3ce929d0e0e4736

request_id: req-123

user_id: user-456

order_id: ord-789

pod_name: orders-api-6f84d95c5c-k2d7h

exception_message: Read timed out from 10.0.1.15

```

| Поле                   |  Loki label? | ELK indexed field? | Почему                                                    |
| ---------------------- | -----------: | -----------------: | --------------------------------------------------------- |
| `cluster`              |           Да |                 Да | Маленькая cardinality, часто фильтруем                    |
| `namespace`            |           Да |                 Да | Kubernetes scope                                          |
| `app` / `service.name` |           Да |                 Да | Главный фильтр                                            |
| `level`                | Да/осторожно |                 Да | Удобно, cardinality маленькая                             |
| `trace_id`             |          Нет |         Да/keyword | Очень высокая cardinality; в Loki искать как JSON field   |
| `user_id`              |          Нет |             Иногда | PII/security/cost; зависит от audit policy                |
| `order_id`             |          Нет |             Иногда | Может быть полезно support, но high cardinality           |
| `pod_name`             |   Обычно нет |             Иногда | High cardinality из-за rollouts; лучше app+namespace+time |
| `version`              |       Иногда |                 Да | Полезно при rollout-debugging                             |
| `exception.type`       |       Иногда |                 Да | Низкая cardinality, полезно для error analytics           |

---

## Kubernetes logging pipeline

### Elastic Agent / Filebeat DaemonSet

Упрощённый путь:

```yaml

filebeat.inputs:

  - type: container

    paths:

      - /var/log/containers/*.log

    processors:

      - add_kubernetes_metadata:

          host: ${NODE_NAME}

          matchers:

            - logs_path:

                logs_path: "/var/log/containers/"



output.elasticsearch:

  hosts: ["https://elasticsearch.example.com:9200"]

```

Production checks:

```bash

kubectl -n observability get pods -l app=filebeat -o wide

kubectl -n observability logs daemonset/filebeat --tail=100

kubectl -n observability describe pod filebeat-abc123

kubectl get nodes

kubectl logs -n orders deploy/orders-api --tail=20

```

---

### Grafana Alloy → Loki

Упрощённая Alloy-идея:

```hcl

loki.write "default" {

  endpoint {

    url = "http://loki-gateway.observability.svc.cluster.local/loki/api/v1/push"

  }

}



loki.source.kubernetes "pods" {

  targets    = discovery.kubernetes.pods.targets

  forward_to = [loki.write.default.receiver]

}

```

Важно: это концептуальный пример. Реальный Alloy config обычно содержит discovery, relabeling, parsing, tenant headers, auth, drop stages и limits.

Debug commands:

```bash

kubectl -n observability get pods -l app.kubernetes.io/name=alloy -o wide

kubectl -n observability logs daemonset/alloy --tail=200

kubectl -n observability describe pod alloy-abc123

kubectl -n observability port-forward svc/loki-gateway 3100:80

curl -s http://localhost:3100/ready

```

---

## LogQL essentials

Базовый selector:

```logql

{namespace="orders", app="orders-api"}

```

Фильтр по строке:

```logql

{namespace="orders", app="orders-api"} |= "ERROR"

```

Исключение шума:

```logql

{namespace="orders", app="orders-api"} != "health"

```

JSON parsing:

```logql

{namespace="orders", app="orders-api"}

  | json

  | level="ERROR"

```

Поиск по trace_id внутри JSON, не как label:

```logql

{namespace="orders", app="orders-api"}

  | json

  | trace_id="4bf92f3577b34da6a3ce929d0e0e4736"

```

Error rate из логов:

```logql

sum by (app) (

  rate({namespace="orders"} | json | level="ERROR" [5m])

)

```

> [!warning] Senior note

> Log-based metrics полезны, но не должны заменять application metrics. Если SLO считается только из логов, можно получить sampling gaps, parsing failures, delay и неверную картину при logging pipeline outage.

---

## Kibana query essentials

Kibana чаще использует KQL/Lucene-style search поверх индексированных fields.

Примеры KQL:

```text

service.name: "orders-api" and log.level: "ERROR"

```

```text

service.name: "orders-api" and trace.id: "4bf92f3577b34da6a3ce929d0e0e4736"

```

```text

kubernetes.namespace: "orders" and error.type: "java.net.SocketTimeoutException"

```

```text

message: "deadlock" or error.message: "deadlock detected"

```

Senior-подход: договориться о naming convention. Например, не смешивать `trace.id`, `trace_id`, `traceId`, `traceID` в разных сервисах.

---

## Logs ↔ Traces correlation

Правильный debugging flow:

```mermaid

flowchart LR

  A[Alert: high latency] --> B[Dashboard metric]

  B --> C[Trace exemplar / trace_id]

  C --> D[Distributed trace]

  D --> E[Find slow span]

  E --> F[Logs by trace_id]

  F --> G[Root cause hypothesis]

  G --> H[Fix or rollback]

```

Для Java/Spring:

- Micrometer Tracing / OpenTelemetry кладёт `trace_id` и `span_id` в context;

- logging pattern/JSON encoder должен добавить эти значения в logs;

- log collector должен сохранить поля как JSON fields;

- Grafana/Kibana должен уметь строить link trace → logs;

- async boundaries должны сохранять context.

Связка с предыдущей заметкой:

- [[12_Observability_Production/Correlation ID Trace ID|Correlation ID Trace ID]] — подробнее про `correlation_id`, `trace_id`, `span_id`, baggage, W3C Trace Context и MDC.

---

## Retention и cost model

### ELK retention

Elastic retention обычно проектируют через:

- data streams;

- ILM / lifecycle policies;

- hot/warm/cold/frozen tiers;

- snapshots;

- index templates;

- mapping control;

- ingest pipelines;

- shard sizing.

Частая ошибка: хранить debug logs 90 дней в hot tier с full indexing, хотя реально нужны:

| Тип логов               |                 Retention | Storage                      |
| ----------------------- | ------------------------: | ---------------------------- |
| `ERROR/WARN` production |                30-90 дней | searchable hot/warm          |
| `INFO` production       |                 7-30 дней | warm/cold                    |
| `DEBUG`                 |  часы/дни по feature flag | short-lived                  |
| audit/security          |             по compliance | отдельный controlled storage |
| access logs             | зависит от legal/security | compressed/tiered            |

---

### Loki retention

Loki retention обычно проектируют через:

- object storage;

- compactor retention;

- per-tenant/per-stream policies;

- limits config;

- ingestion rate limits;

- query limits;

- lifecycle policy в bucket, согласованный с Loki retention.

```text

Loki cost killers:

1. high-cardinality labels;

2. слишком широкий time range;

3. debug logs на весь cluster;

4. отсутствие drop/sampling;

5. огромные multiline stacktraces без нормального parsing;

6. retention “forever” случайно.

```

---

## Alerting: logs или metrics?

| Сигнал       | Для чего лучше                       | Не использовать как           |
| ------------ | ------------------------------------ | ----------------------------- |
| Metrics      | SLO, latency, error rate, saturation | Detailed forensic context     |
| Logs         | Debugging, exceptions, rare events   | Единственный источник SLO     |
| Traces       | Distributed latency и dependencies   | Полный audit trail            |
| Audit events | Security/compliance/accountability   | Обычный application debug log |

Пример нормального подхода:

```text

Alert fires from metric: http.server.requests p95 > SLO.

Dashboard shows service/version/route.

Trace shows slow downstream call.

Logs by trace_id show timeout and correlation_id.

Runbook says rollback version 1.4.8 or increase downstream timeout budget.

```

---

## Production case

Симптом: после релиза `orders-api` Grafana начала тормозить при открытии logs, Loki начал отвечать `too many outstanding requests`, а object storage write вырос в 4 раза. Ошибки приложения были редкими, но logging pipeline стал нестабильным.

Изменение в приложении:

```json

{

  "level": "INFO",

  "service.name": "orders-api",

  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",

  "correlation_id": "req-123",

  "user_id": "user-456",

  "message": "Order page opened"

}

```

Изменение в Alloy relabeling:

```hcl

// Плохо: high-cardinality поля стали labels

labels = {

  service_name = "orders-api"

  trace_id     = "..."

  user_id      = "..."

}

```

Что произошло:

- каждый `trace_id` создал отдельный stream;

- `user_id` дополнительно увеличил cardinality;

- chunks стали маленькими и многочисленными;

- queries начали сканировать слишком много streams;

- compactor/object storage нагрузка выросла;

- Grafana dashboards стали медленными.

Как проверяли:

```bash

kubectl -n observability logs deploy/loki-distributor --tail=200

kubectl -n observability logs deploy/loki-ingester --tail=200

kubectl -n observability top pods

kubectl -n observability get pods -o wide

```

В Grafana Explore проверили selectors:

```logql

sum by (trace_id) (count_over_time({service_name="orders-api"}[5m]))

```

Root cause: `trace_id` и `user_id` были вынесены в Loki labels. Для Loki это high-cardinality labels, которые нужно оставлять внутри JSON log line.

Фикс:

1. Убрали `trace_id`, `user_id`, `correlation_id`, `order_id` из labels.

2. Оставили labels: `cluster`, `namespace`, `app`, `container`, `env`, `level`.

3. `trace_id` сохранили в JSON body и сделали Grafana derived field/link trace → logs.

4. Добавили log volume budget и dashboard по Loki cardinality/ingestion.

5. Ввели code review rule: новые labels проходят observability review.

6. Для noisy INFO logs добавили sampling/drop rules.

Правильная Loki-модель:

```yaml

labels:

  cluster: prod-eu

  namespace: orders

  app: orders-api

  env: prod

  level: info



json_fields:

  trace_id: 4bf92f3577b34da6a3ce929d0e0e4736

  correlation_id: req-123

  user_id: user-456

  order_id: ord-789

```

Query после фикса:

```logql

{cluster="prod-eu", namespace="orders", app="orders-api"}

  | json

  | trace_id="4bf92f3577b34da6a3ce929d0e0e4736"

```

---

## Что упускают на Middle, но обязаны знать на Senior

1. Loki не индексирует весь текст как Elasticsearch. Если нужен arbitrary full-text forensic search по любому полю, Loki может быть не лучшим выбором.

2. Labels в Loki — архитектурное решение, а не косметика. High-cardinality labels могут положить ingestion/query performance.

3. `trace_id` нужен в логах, но обычно не должен быть Loki label. Его ищут через JSON parsing/derived fields, а не stream label.

4. ELK expensive не потому, что “плохой”, а потому что full indexing, mappings, shards, retention и ingest pipelines стоят ресурсов. Это цена за мощный search.

5. Логи должны идти в stdout/stderr в контейнере. Писать файлы внутри container filesystem — частый антипаттерн, если нет отдельного sidecar/agent strategy.

6. Alerting по logs часто хуже alerting по metrics. Logs могут лагать, дропаться, парситься с ошибками и быть слишком дорогими для SLO.

7. Logging pipeline тоже production system. Для него нужны SLO, dashboards, alerts, capacity planning, retention policy, backpressure и runbooks.

8. PII в логах — не просто техническая ошибка, а compliance/security incident. Нужны redaction, masking, access control и retention.

9. JSON structured logs важнее конкретного инструмента. Плохие logs в ELK или Loki останутся плохими.

10. OpenTelemetry logs/semantic conventions помогают унифицировать поля между services, но naming нужно внедрять дисциплинированно.

---

## Типичные ошибки и антипаттерны

### 1. Делать `trace_id` Loki label

Плохо:

```yaml

labels:

  app: orders-api

  trace_id: 4bf92f3577b34da6a3ce929d0e0e4736

```

Почему ломается: почти каждый request создаёт уникальный stream.

Лучше:

```yaml

labels:

  app: orders-api

  namespace: orders



log_line:

  trace_id: 4bf92f3577b34da6a3ce929d0e0e4736

```

---

### 2. Логировать request/response body без фильтрации

Плохо:

```java

log.info("requestBody={}", body);

```

Почему ломается: токены, email, phone, card fragments, addresses и персональные данные попадают в central logging.

Лучше:

```java

log.info("request received method={} path={} contentLength={}", method, path, contentLength);

```

---

### 3. Использовать logs вместо metrics

Плохо:

```text

Alert if count of "payment failed" logs > 100 in 5m

```

Иногда допустимо, но лучше иметь metric:

```text

payment_attempts_total{status="failed"}

```

Logs оставь для context:

```text

Почему именно payment failed? Какой provider? Какой trace_id? Какой error.type?

```

---

### 4. Неструктурированные stacktraces без multiline strategy

Проблема: stacktrace разбивается на много log events, поиск становится шумным.

Лучше: JSON encoder, где stacktrace лежит в поле `stack_trace`, или collector multiline rules.

---

### 5. DEBUG включён на весь production namespace

Плохо:

```yaml

LOG_LEVEL_ROOT: DEBUG

```

Лучше:

```yaml

LOG_LEVEL_ROOT: INFO

LOG_LEVEL_COM_EXAMPLE_ORDERS_PAYMENT: DEBUG

```

И включать на короткое время с rollback.

---

### 6. Не мониторить сам logging pipeline

Нужны alerts:

- collector down;

- ingestion errors;

- dropped logs;

- rate limit exceeded;

- Loki/Elasticsearch disk/object storage pressure;

- query latency;

- rejected samples;

- queue/buffer growth;

- shard/stream cardinality explosion.

---

### 7. Смешивать audit logs и debug logs

Debug logs можно дропать/сэмплировать/держать 7 дней.

Audit logs должны иметь:

- неизменяемость;

- строгий доступ;

- retention по compliance;

- tamper resistance;

- отдельную схему событий;

- понятную модель “кто сделал что и когда”.

---

## Практика руками

1. Настрой Spring Boot JSON logs в stdout. Проверяемый результат: `kubectl logs` показывает одну JSON-строку на event.

2. Добавь `trace_id` и `span_id` в MDC/log pattern. Проверяемый результат: один HTTP request имеет одинаковый trace id в logs и trace.

3. Подними Loki + Grafana + Alloy локально через Docker Compose или kind. Проверяемый результат: Grafana Explore показывает logs по `{app="orders-api"}`.

4. Сделай плохой Loki label `request_id`, сгенерируй нагрузку и посмотри рост stream cardinality. Проверяемый результат: станет понятно, почему так нельзя.

5. Убери high-cardinality labels и ищи `request_id` через JSON parsing. Проверяемый результат: query работает без stream explosion.

6. Подними Elasticsearch + Kibana + Filebeat. Проверяемый результат: logs появляются в Kibana Discover и ищутся по indexed fields.

7. Сделай redaction для `password`, `token`, `authorization`. Проверяемый результат: секрет не появляется в logs даже при exception.

8. Сделай dashboard: log ingestion rate, error logs rate, collector restarts, dropped events. Проверяемый результат: видишь здоровье logging pipeline.

9. Настрой retention: `prod-errors` дольше, `debug` короче. Проверяемый результат: разные log classes имеют разные retention policies.

10. Напиши runbook: “после alert найти trace → logs → deployment version → rollback”. Проверяемый результат: debugging flow воспроизводим.

---

## Interview questions

1. Чем ELK отличается от Loki архитектурно?

2. Почему Loki дешевле при правильной модели labels?

3. Почему `trace_id` обычно не делают Loki label?

4. Когда Elasticsearch лучше Loki?

5. Когда Loki лучше Elasticsearch?

6. Что такое structured logging?

7. Какие поля должны быть в production JSON logs?

8. Как связать logs и traces?

9. Почему logs не лучший источник для SLO alerting?

10. Как проектировать retention для production logs?

---

## 50 follow-up questions

1. Что такое ELK и почему сейчас чаще говорят Elastic Stack?

2. Для чего нужен Logstash?

3. Когда Logstash можно заменить ingest pipeline?

4. Что делает Filebeat?

5. Как Filebeat читает Kubernetes container logs?

6. Что такое Elastic Agent?

7. Что такое data stream в Elastic?

8. Зачем нужны index templates?

9. Что такое mapping explosion?

10. Что такое shard sizing problem?

11. Что такое ILM?

12. Чем hot/warm/cold tiers отличаются?

13. Что такое Loki stream?

14. Что такое Loki label?

15. Что такое label cardinality?

16. Почему high cardinality опасна?

17. Почему `pod_name` часто плохой label?

18. Почему `level` может быть нормальным label?

19. Чем `trace_id` как label хуже `trace_id` как JSON field?

20. Что такое LogQL?

21. Как в LogQL распарсить JSON?

22. Как найти logs по trace id в Loki?

23. Как найти logs по trace id в Kibana?

24. Что такое derived fields в Grafana?

25. Как связать Grafana Loki и Tempo?

26. Как связать Elastic logs и APM traces?

27. Почему stdout/stderr важны в Kubernetes?

28. Что будет, если приложение пишет logs только в файл внутри container?

29. Как работает log rotation в Kubernetes?

30. Как collector может потерять logs?

31. Что делать при logging backpressure?

32. Как не залогировать Authorization header?

33. Как маскировать PII?

34. Чем audit logs отличаются от debug logs?

35. Почему request body логировать опасно?

36. Как проектировать log levels?

37. Когда включать DEBUG в production?

38. Что такое sampling для logs?

39. Какие logs можно drop-ать на collector side?

40. Как мониторить Loki ingestion errors?

41. Как мониторить Elasticsearch indexing failures?

42. Что делать, если Kibana Discover медленный?

43. Что делать, если Loki query timeout?

44. Как считать стоимость logging stack?

45. Что такое retention by tenant/stream?

46. Почему object storage lifecycle должен совпадать с Loki retention?

47. Что будет, если удалить chunks раньше compactor retention?

48. Какие labels выбрать для multi-cluster Kubernetes?

49. Как объяснить разницу metrics/logs/traces/audit events?

50. Как выбрать ELK vs Loki для нового Java backend проекта?

---

## Senior answer (30-60 секунд на собесе)

ELK и Loki решают похожую задачу central logging, но имеют разную модель. Elastic Stack индексирует logs и fields, поэтому хорош для full-text search, forensic queries, audit/security analytics и сложного поиска. Loki индексирует labels, а не весь текст логов, поэтому обычно дешевле и проще для Kubernetes logs, особенно в Grafana ecosystem, но требует дисциплины по label cardinality.

В Java/Kubernetes production я бы сначала сделал structured JSON logs в stdout, добавил `trace_id`, `span_id`, `correlation_id`, `service.name`, `env`, `version`, `level`, настроил collector как DaemonSet и связал logs с traces. Для Loki я бы labels ограничил low-cardinality полями вроде cluster/namespace/app/env/level, а `trace_id`, `user_id`, `order_id` оставил внутри JSON body. Для Elastic я бы следил за mappings, ILM, shard sizing и PII redaction.

Главный trade-off: ELK даёт мощный search, но дороже по индексации и эксплуатации; Loki дешевле и удобнее рядом с Grafana/Prometheus/Tempo, но хуже для arbitrary full-text search и очень чувствителен к неправильным labels.

---

## Шпаргалка на 30 секунд

- ELK = search-first logging: full indexing, Kibana, powerful search, higher operational/index cost.

- Loki = label-first logging: labels index, log body in chunks, cheaper if labels are correct.

- Structured JSON logs важнее выбора инструмента.

- `trace_id` должен быть в log body, но обычно не Loki label.

- Good Loki labels: `cluster`, `namespace`, `app`, `env`, `level`.

- Bad Loki labels: `trace_id`, `request_id`, `user_id`, `order_id`, `pod_uid`, `timestamp`.

- Alerts лучше строить по metrics/SLO, logs использовать для debugging context.

- Logging pipeline сам требует monitoring, retention, capacity planning и runbooks.

- PII/secrets в logs = security/compliance incident.

---

## Что почитать дальше

1. [Elastic Docs — The Elastic Stack](https://www.elastic.co/docs/get-started/the-stack) — актуальное описание компонентов Elastic Stack: Elasticsearch, Kibana, Elastic Agent, Logstash и общий ingestion/search flow.

2. [Elastic Observability Docs](https://www.elastic.co/docs/solutions/observability) — logs, metrics, traces, APM и correlation workflows в Elastic ecosystem.

3. [Elastic Docs — Run Filebeat on Kubernetes](https://www.elastic.co/docs/reference/beats/filebeat/running-on-kubernetes) — как Filebeat читает Kubernetes container logs и работает с log rotation.

4. [Grafana Loki Docs — Architecture](https://grafana.com/docs/loki/latest/get-started/architecture/) — компоненты Loki: distributor, ingester, querier, compactor и distributed mode.

5. [Grafana Loki Docs — Labels](https://grafana.com/docs/loki/latest/get-started/labels/) — must-read про label model и query selectivity.

6. [Grafana Loki Docs — Cardinality](https://grafana.com/docs/loki/latest/get-started/labels/cardinality/) — почему high-cardinality labels ломают Loki и какие поля нельзя делать labels.

7. [Grafana Loki Docs — Retention](https://grafana.com/docs/loki/latest/operations/storage/retention/) — retention через Compactor и object storage lifecycle caveats.

8. [Grafana Alloy Docs — Collect Kubernetes logs and forward them to Loki](https://grafana.com/docs/alloy/latest/collect/logs-in-kubernetes/) — актуальный способ собирать Kubernetes logs в Loki через Alloy.

9. [Grafana Loki Docs — Promtail agent](https://grafana.com/docs/loki/latest/send-data/promtail/) — важно знать, что Promtail EOL и новые внедрения лучше строить на Alloy.

10. [OpenTelemetry Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/) — единые имена attributes для logs, metrics, traces и resources.

11. [Spring Boot Actuator / Observability](https://docs.spring.io/spring-boot/reference/actuator/observability.html) — Spring Boot observability model, Micrometer и tracing/logging integration.

12. [logstash-logback-encoder](https://github.com/logfellow/logstash-logback-encoder) — популярный JSON encoder для Logback в Java services.

13. YouTube-направление: `Grafana Loki labels cardinality explained` — для визуального понимания stream cardinality.

14. YouTube-направление: `Elastic Stack Kubernetes Filebeat Kibana logs` — для практического ingestion flow.

---

## Недостающие смежные темы

- [[12_Observability_Production/Observability Master Map|Observability Master Map]] — где logs находятся рядом с metrics, traces, alerts, SLO и incident response.

- [[12_Observability_Production/Correlation ID Trace ID|Correlation ID Trace ID]] — как прокидывать `trace_id`, `span_id`, `correlation_id` через HTTP/Kafka/async boundaries.

- [[12_Observability_Production/OpenTelemetry|OpenTelemetry]] — единый стандарт telemetry signals, context propagation и semantic conventions.

- [[12_Observability_Production/Prometheus Grafana|Spring Boot Actuator Metrics]] — metrics/SLO вместо log-only alerting.

- [[11_Docker_Kubernetes_DevOps/Kubernetes Debugging|Kubernetes Debugging]] — как использовать logs вместе с describe/events/exec/debug containers.

- [[11_Docker_Kubernetes_DevOps/Kubernetes Master Map|Kubernetes Master Map]] — где logging pipeline находится в Kubernetes production architecture.

- [[11_Docker_Kubernetes_DevOps/Linux Networking TLS|Linux Networking TLS]] — когда logs показывают только symptom, а root cause в DNS/TCP/TLS.

- [[12_Observability_Production/Incident Response|Incident Response]] — как строить runbooks: alert → dashboard → trace → logs → mitigation.

- PII Secrets Logging Redaction — отдельная заметка нужна для masking, redaction, compliance и audit logs.

- Grafana Tempo Prometheus Mimir — LGTM stack целиком: logs, metrics, traces.
