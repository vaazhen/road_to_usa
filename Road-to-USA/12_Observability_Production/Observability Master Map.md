---
type: skill
area: Observability
level: senior
status: weak
current_score: 2
target_score: 4
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - observability
related:
---

  - "[[12_Observability_Production/Logs Metrics Traces|Logs Metrics Traces]]"

  - "[[12_Observability_Production/Correlation ID Trace ID|Correlation ID Trace ID]]"

  - "[[12_Observability_Production/ELK Loki|ELK Loki]]"

  - "[[12_Observability_Production/Jaeger Tempo|Jaeger Tempo]]"

  - "[[12_Observability_Production/Incident Response|Incident Response]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Master Map|Kubernetes Master Map]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Debugging|Kubernetes Debugging]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]]"

  - "Spring Boot Actuator"

  - "[[12_Observability_Production/Prometheus Grafana|Prometheus Grafana]]"

  - "[[12_Observability_Production/OpenTelemetry|OpenTelemetry]]"

  - "SLO Error Budget"

---

# Observability Master Map

## TL;DR

Observability — это способность понять внутреннее состояние production-системы снаружи: через logs, metrics, traces, events, profiles, dashboards, alerts, SLO и incident workflow. Это не просто «поставить Grafana», а построить feedback loop: обнаружить проблему, локализовать blast radius, найти root cause, смитигировать, доказать восстановление и улучшить систему после incident.

На Senior-уровне важно понимать, что три классических сигнала отвечают на разные вопросы:

- **metrics** отвечают: _что происходит с системой во времени?_;

- **logs** отвечают: _что именно произошло в конкретном месте и контексте?_;

- **traces** отвечают: _как один request/event прошёл через цепочку сервисов?_.

Production-правило: observability должна быть design requirement, а не post-factum украшением. Если система не имеет correlation/trace IDs, RED/USE metrics, structured logs, SLO alerts, runbooks и понятного ownership, то в incident ты будешь не debugging делать, а гадать.

---

## Mental model

Представь больницу.

**Metrics** — это пульс, давление, температура, сатурация. Они показывают тренды и позволяют быстро понять: пациенту лучше или хуже.

**Logs** — это записи врачей: какие лекарства дали, когда был приступ, какая ошибка произошла, какие симптомы заметили.

**Traces** — это путь пациента по отделениям: регистратура → анализы → врач → операционная → реанимация. Они показывают, где именно возникла задержка.

**SLO** — это медицинский стандарт: например, 99.9% пациентов должны получить помощь за 5 минут.

**Alerting** — это тревожная кнопка, но она должна срабатывать на симптомы для пользователя, а не на каждый шум.

**Runbook** — это инструкция для дежурного: что проверить, кого позвать, что отключить, как откатить.

Где метафора ломается как реальная production-система:

- метрик может быть слишком много, и high cardinality убьёт хранилище;

- logs без correlation ID превращаются в мусорную ленту;

- traces без sampling strategy либо слишком дорогие, либо пропускают важные ошибки;

- dashboards без SLO не говорят, насколько пользователю плохо;

- alerts без ownership создают alert fatigue;

- observability без incident process не сокращает MTTR.

> [!warning] Senior-формулировка

> Observability is not a tool stack. It is an operational capability to detect, explain and mitigate production behavior using telemetry, SLOs, ownership and feedback loops.

---

## Master map

```mermaid
mindmap
  root((Observability Master Map))
    Signals
      Logs
        Structured logs
        Error context
        Audit events
        Correlation ID
      Metrics
        Counters
        Gauges
        Histograms
        RED
        USE
      Traces
        Trace ID
        Span ID
        Parent span
        Distributed context
      Events
        Deployments
        Feature flags
        Incidents
        Config changes
      Profiles
        CPU
        Memory
        Lock contention
        Allocation

    Instrumentation
      OpenTelemetry
        SDK
        Java agent
        Collector
        Exporters
      Micrometer
        Metrics facade
        Observation API
        Tracing bridge
      Spring Boot Actuator
        Health
        Metrics
        Prometheus endpoint
      Manual instrumentation
        Business metrics
        Custom spans
        Structured log fields
      Auto instrumentation
        HTTP
        JDBC
        Kafka
        Redis

    Backends
      Metrics
        Prometheus
        Mimir
        VictoriaMetrics
      Logs
        ELK
        Loki
        OpenSearch
      Traces
        Jaeger
        Tempo
        Zipkin
      Visualization
        Grafana
        Kibana
      Alerting
        Alertmanager
        Grafana Alerting
        PagerDuty

    Correlation
      Trace Context
        traceparent
        tracestate
      Correlation ID
        request_id
        x-correlation-id
      Logs traces linking
      Metrics exemplars
      Baggage
      MDC

    SLO
      SLIs
        Availability
        Latency
        Error rate
        Saturation
      SLO targets
      Error budget
      Burn rate alerts
      User journey SLO
      Service ownership

    Production operations
      Dashboards
      Alerts
      Runbooks
      Incident response
      Postmortems
      Capacity planning
      Cost control
      Retention

    Kubernetes
      Pod metrics
      Node metrics
      Container logs
      Events
      Probes
      Resource limits
      HPA
      Ingress metrics

    Java backend
      JVM metrics
      GC metrics
      Thread pools
      HikariCP
      HTTP server
      RestTemplate WebClient
      Kafka consumers
      DB queries

    Failure modes
      Missing context
      High cardinality
      Alert noise
      Sampling gaps
      Broken propagation
      Unstructured logs
      Dashboard sprawl
      No ownership
      No runbook
```

---

## Как это работает внутри

Упрощённая production observability pipeline:

```mermaid

flowchart TD

  A[Java Spring Boot service] --> B[Instrumentation]

  B --> C[Logs]

  B --> D[Metrics]

  B --> E[Traces]



  C --> F[Agent or Collector]

  D --> F

  E --> F



  F --> G[Logs backend: Loki / ELK]

  F --> H[Metrics backend: Prometheus / Mimir]

  F --> I[Tracing backend: Tempo / Jaeger]



  G --> J[Grafana / Kibana]

  H --> J

  I --> J



  H --> K[Alerting]

  K --> L[On-call]

  L --> M[Incident response]

  M --> N[Postmortem and improvements]

```

В реальном Kubernetes/Spring Boot окружении цепочка обычно такая:

```mermaid

sequenceDiagram

  participant User as User

  participant Ingress as Ingress Controller

  participant App as Spring Boot App

  participant DB as PostgreSQL

  participant Kafka as Kafka

  participant OTel as OTel Collector

  participant Metrics as Prometheus

  participant Logs as Loki or ELK

  participant Traces as Tempo or Jaeger

  participant Grafana as Grafana



  User->>Ingress: HTTP request

  Ingress->>App: Forward with traceparent/request id

  App->>DB: SQL query span

  App->>Kafka: Publish event with trace context

  App->>OTel: Export spans/metrics/logs

  OTel->>Metrics: Metrics export or scrape path

  OTel->>Logs: Logs export

  OTel->>Traces: Traces export

  Grafana->>Metrics: Query metrics

  Grafana->>Logs: Query logs

  Grafana->>Traces: Query traces

```

> [!note] Версия и scope

> Заметка ориентирована на production Java/Spring Boot + Kubernetes + OpenTelemetry/Micrometer + Grafana stack в модели 2026 года. Конкретные backends могут отличаться, но принципы instrumentation, cardinality, SLO, correlation и incident response остаются стабильными.

---

## Logs vs Metrics vs Traces

| Сигнал   | Главный вопрос               | Сильная сторона                  | Слабая сторона                   | Пример                                       |
| -------- | ---------------------------- | -------------------------------- | -------------------------------- | -------------------------------------------- |
| Logs     | Что произошло?               | Детали конкретного события       | Дорого искать, шум, объём        | Exception stack trace, order_id, user action |
| Metrics  | Что происходит во времени?   | Дешёвые тренды, alerting, SLO    | Теряют конкретный контекст       | p95 latency, error rate, CPU, queue lag      |
| Traces   | Где request тормозит/падает? | End-to-end path across services  | Sampling, overhead, storage cost | HTTP request → service A → DB → Kafka        |
| Events   | Что изменилось в окружении?  | Объясняют резкие изменения       | Не заменяют метрики              | deploy, config change, feature flag          |
| Profiles | Почему CPU/memory высокие?   | Low-level performance root cause | Не всегда постоянно включены     | allocation hot path, lock contention         |

> [!tip] Senior phrase

> Metrics detect the symptom, traces localize the path, logs explain the event, profiles explain resource hotspots, and deployment/config events explain what changed.

---

## Observability pillars are not enough

Классическое «three pillars» полезно, но неполно. В production нужны ещё:

| Capability        | Зачем                                          |
| ----------------- | ---------------------------------------------- |
| SLO               | Связать telemetry с user impact                |
| Alerting          | Позвать человека только когда нужен action     |
| Runbooks          | Сократить MTTR и хаос                          |
| Ownership         | Понять, кто отвечает за сервис                 |
| Correlation       | Связать logs, traces, metrics, events          |
| Cost control      | Не утонуть в bill за telemetry                 |
| Governance        | Убрать PII/secrets из logs и labels            |
| Incident response | Организовать triage, mitigation, communication |

---

## RED, USE и Four Golden Signals

### RED method

Для request-driven сервисов:

| Metric   | Что значит           | Пример                               |
| -------- | -------------------- | ------------------------------------ |
| Rate     | Сколько requests/sec | `http_server_requests_seconds_count` |
| Errors   | Доля ошибок          | 5xx rate, business failures          |
| Duration | Latency distribution | p50/p95/p99                          |

### USE method

Для ресурсов:

| Metric      | Что значит               | Пример                                     |
| ----------- | ------------------------ | ------------------------------------------ |
| Utilization | Насколько занят ресурс   | CPU usage, disk usage                      |
| Saturation  | Есть ли очередь/давление | run queue, thread pool queue, consumer lag |
| Errors      | Ошибки ресурса           | disk errors, network drops                 |

### Four Golden Signals

Google SRE-style baseline:

- latency;

- traffic;

- errors;

- saturation.

> [!warning] Важный нюанс

> CPU 90% сам по себе не всегда incident. А вот рост p99 latency + error rate + saturated connection pool — уже пользовательский симптом.

---

## SLIs, SLOs и error budget

Observability без SLO часто превращается в графики ради графиков.

```mermaid

flowchart LR

  A[Telemetry] --> B[SLI]

  B --> C[SLO]

  C --> D[Error budget]

  D --> E[Alerting policy]

  E --> F[Engineering priorities]

```

| Термин       | Значение                  | Пример                                         |
| ------------ | ------------------------- | ---------------------------------------------- |
| SLI          | Измеряемый показатель     | successful HTTP requests / total HTTP requests |
| SLO          | Целевой уровень           | 99.9% successful requests за 30 дней           |
| SLA          | Внешнее обязательство     | contract with penalties                        |
| Error budget | Допустимая доля ошибок    | 0.1% failures/month                            |
| Burn rate    | Скорость сжигания бюджета | 10x burn = бюджет месяца сгорит за 3 дня       |

Пример SLO для API:

```text

99.9% of valid user-facing API requests complete successfully under 500 ms over rolling 30 days.

```

Плохой SLO:

```text

CPU should be below 70%.

```

Почему плохой: CPU — внутренний ресурс, а не user outcome.

Лучше:

```text

99% of checkout requests should complete under 800 ms and return non-5xx response over rolling 7 days.

```

---

## Instrumentation strategy

### Auto instrumentation

Полезна для быстрого baseline:

- HTTP server/client spans;

- JDBC spans;

- Kafka producer/consumer spans;

- Redis spans;

- JVM metrics;

- runtime metrics.

Плюсы:

- быстро включить;

- меньше ручного кода;

- хорошее покрытие infrastructure spans.

Минусы:

- не знает business context;

- может дать слишком много telemetry;

- naming и attributes не всегда совпадают с domain language;

- может добавить overhead.

### Manual instrumentation

Нужна для business observability:

- `order.created.count`;

- `payment.authorization.failed`;

- `checkout.step.duration`;

- custom span around business operation;

- log fields: `order_id`, `customer_tier`, `payment_provider`, `tenant_id`.

> [!tip] Senior rule

> Auto instrumentation gives technical visibility. Manual instrumentation gives business visibility.

---

## OpenTelemetry pipeline

```mermaid

flowchart TD

  A[Application instrumentation] --> B[OTel SDK or Java Agent]

  B --> C[OTLP exporter]

  C --> D[OpenTelemetry Collector]

  D --> E[Processors]

  E --> F[Batch]

  E --> G[Memory limiter]

  E --> H[Attributes filter]

  E --> I[Sampling]

  F --> J[Metrics backend]

  F --> K[Logs backend]

  F --> L[Traces backend]

```

Collector обычно нужен, чтобы:

- не зашивать vendor endpoint в приложение;

- делать batching/retry;

- фильтровать sensitive attributes;

- нормализовать resource attributes;

- менять backend без пересборки приложения;

- централизовать sampling;

- ограничивать memory/backpressure.

Пример OTel Collector pipeline concept:

```yaml

receivers:

  otlp:

    protocols:

      grpc:

      http:



processors:

  memory_limiter:

    check_interval: 1s

    limit_mib: 512

  batch: {}

  attributes/drop-secrets:

    actions:

      - key: http.request.header.authorization

        action: delete

      - key: db.statement

        action: delete



exporters:

  otlp/tempo:

    endpoint: tempo:4317

  prometheus:

    endpoint: "0.0.0.0:9464"

  loki:

    endpoint: http://loki:3100/loki/api/v1/push



service:

  pipelines:

    traces:

      receivers: [otlp]

      processors: [memory_limiter, attributes/drop-secrets, batch]

      exporters: [otlp/tempo]

```

> [!warning] Production-нюанс

> Не отправляй всё подряд в Collector без политики. Особенно опасны request/response bodies, SQL с PII, authorization headers, user IDs в metric labels и trace IDs как Loki labels.

---

## Spring Boot observability

Spring Boot 3.x использует Micrometer Observation как общий слой для metrics/traces observation.

Минимальный набор для Java backend:

| Area        | Что собирать                                         |
| ----------- | ---------------------------------------------------- |
| HTTP server | count, latency histogram, status, route              |
| HTTP client | dependency latency, errors, timeout                  |
| JVM         | heap, GC pauses, threads, classloading               |
| HikariCP    | active/idle/pending connections, timeout             |
| DB          | query latency, slow queries, locks, pool waits       |
| Kafka       | consumer lag, processing time, commit failures, DLQ  |
| Cache       | hit ratio, evictions, latency                        |
| Business    | orders created, payments failed, checkout conversion |

Пример dependencies concept:

```xml

<dependencies>

  <dependency>

    <groupId>org.springframework.boot</groupId>

    <artifactId>spring-boot-starter-actuator</artifactId>

  </dependency>

  <dependency>

    <groupId>io.micrometer</groupId>

    <artifactId>micrometer-registry-prometheus</artifactId>

  </dependency>

  <dependency>

    <groupId>io.micrometer</groupId>

    <artifactId>micrometer-tracing-bridge-otel</artifactId>

  </dependency>

</dependencies>

```

Пример properties:

```yaml

management:

  endpoints:

    web:

      exposure:

        include: health,prometheus,metrics,info

  endpoint:

    health:

      probes:

        enabled: true

  tracing:

    sampling:

      probability: 0.1

  observations:

    http:

      server:

        requests:

          name: http.server.requests

```

MDC logging pattern concept:

```properties

logging.pattern.level=%5p [trace_id=%X{traceId:-},span_id=%X{spanId:-},correlation_id=%X{correlationId:-}]

```

> [!note] Важно

> `trace_id` и `span_id` полезны в log body/structured metadata, но не должны становиться high-cardinality index labels в Loki или metric labels в Prometheus.

---

## Structured logs

Плохо:

```text

Failed to create order

```

Лучше:

```json

{

  "timestamp": "2026-07-03T15:30:12.123Z",

  "level": "ERROR",

  "service": "orders-api",

  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",

  "correlation_id": "req-123",

  "event": "order_create_failed",

  "order_id": "ord_123",

  "tenant": "eu",

  "error_code": "PAYMENT_TIMEOUT",

  "message": "Payment provider timeout while creating order"

}

```

Что должно быть в structured logs:

- timestamp;

- level;

- service name;

- environment;

- trace_id/span_id/correlation_id;

- event name;

- stable error code;

- domain identifiers, если они не PII;

- sanitized exception;

- latency или duration для важных operations.

Что нельзя логировать:

- passwords;

- tokens;

- authorization headers;

- full credit card numbers;

- raw PII;

- session cookies;

- private keys;

- full request body без фильтра.

---

## Metrics design

Хорошая metric:

```text

checkout_requests_total{service="checkout-api",route="/checkout",status="success"}

```

Плохая metric:

```text

checkout_requests_total{user_id="123",order_id="abc",trace_id="..."}

```

Почему плохо: cardinality станет unbounded.

### Common metric types

| Type      | Для чего              | Пример                               |
| --------- | --------------------- | ------------------------------------ |
| Counter   | Только растёт         | requests_total, errors_total         |
| Gauge     | Значение вверх/вниз   | memory_used, active_connections      |
| Histogram | Распределение         | request_duration_seconds_bucket      |
| Summary   | Client-side quantiles | редко как default в Prometheus-style |

### Label rules

Хорошие labels:

- `service`;

- `environment`;

- `region`;

- `http_route`, а не raw path;

- `status_class`, а не полный exception message;

- `method`;

- `dependency`.

Плохие labels:

- `user_id`;

- `email`;

- `order_id`;

- `request_id`;

- `trace_id`;

- raw URL path с IDs;

- exception message;

- SQL query text.

---

## Trace design

Trace должен отвечать: где request провёл время и где сломался.

Хороший trace содержит:

- server span;

- client spans;

- DB spans;

- messaging spans;

- error status;

- service names;

- route names;

- stable attributes;

- parent/child relationship.

Плохой trace:

- нет propagation через Kafka;

- каждый service генерирует новый trace;

- слишком много tiny spans;

- нет error status;

- span names содержат raw IDs;

- sampling отбрасывает все errors;

- нет связи с logs.

W3C Trace Context baseline:

```text

traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01

```

Где:

- `trace_id` — весь distributed request;

- `span_id` — конкретная операция;

- `parent_id` — родительская операция;

- `sampled` flag — участвует ли trace в sampling.

---

## Correlation model

```mermaid

flowchart LR

  A[User Request] --> B[Ingress]

  B --> C[Service A]

  C --> D[Service B]

  D --> E[Database]

  C --> F[Kafka]

  F --> G[Service C]



  B -.-> H[trace_id]

  C -.-> H

  D -.-> H

  F -.-> H

  G -.-> H



  C -.-> I[correlation_id]

  D -.-> I

  G -.-> I

```

| ID               | Meaning                      | Где живёт             | Для чего                              |
| ---------------- | ---------------------------- | --------------------- | ------------------------------------- |
| `trace_id`       | Distributed trace            | Trace context         | Связать spans across services         |
| `span_id`        | One operation                | Current span          | Найти конкретную операцию             |
| `correlation_id` | Business/request correlation | Header/log field      | Связать logs/events, даже без tracing |
| `request_id`     | Single HTTP request          | Gateway/app           | Debug конкретного request             |
| `event_id`       | Single async event           | Kafka headers/payload | Idempotency/debug event flow          |
| `causation_id`   | Что вызвало событие          | Event metadata        | Chain of async causality              |

> [!tip] Senior rule

> Trace ID is for distributed tracing. Correlation ID is for operational/log correlation. They can be equal at ingress, but they are not the same concept.

---

## Kubernetes observability

Kubernetes добавляет отдельный слой telemetry.

| Layer | Что смотреть |

| ----- | ------------ |

| Node | CPU, memory, disk, network, pressure |

| Pod | restarts, phase, readiness, resource usage |

| Container | CPU throttling, memory OOM, logs |

| Deployment | rollout status, unavailable replicas |

| Service | EndpointSlice, traffic, DNS |

| Ingress | 4xx/5xx, upstream latency, TLS, routing |

| HPA | desired/current replicas, scaling events |

| Events | FailedScheduling, OOMKilled, BackOff, Unhealthy |

Debugging commands:

```bash

kubectl get pods -n prod

kubectl describe pod orders-api-abc123 -n prod

kubectl logs deployment/orders-api -n prod --since=30m

kubectl get events -n prod --sort-by=.lastTimestamp

kubectl top pods -n prod

kubectl rollout status deployment/orders-api -n prod

kubectl describe ingress orders-api -n prod

kubectl get endpointslice -n prod -l kubernetes.io/service-name=orders-api

```

Kubernetes-specific alerts:

- Deployment unavailable replicas;

- Pod restart loop;

- OOMKilled;

- readiness failures;

- node pressure;

- HPA maxed out;

- CPU throttling;

- persistent volume full;

- ingress 5xx spike;

- certificate expiry.

---

## Dashboards

### Service dashboard

Обязательные панели:

- request rate;

- error rate;

- p50/p95/p99 latency;

- saturation: CPU, memory, DB pool, thread pool;

- dependency latency;

- dependency error rate;

- recent deployments/events;

- top error logs;

- trace examples;

- SLO burn rate.

### JVM dashboard

- heap used/max;

- GC pause time;

- allocation rate;

- thread count;

- blocked/waiting threads;

- class loading;

- direct memory;

- CPU usage;

- process uptime;

- HikariCP active/idle/pending.

### Kafka dashboard

- consumer lag;

- consumer processing latency;

- rebalance count;

- commit failures;

- DLQ rate;

- producer errors;

- broker throughput;

- partition skew.

### PostgreSQL dashboard

- connections;

- slow queries;

- lock waits;

- deadlocks;

- replication lag;

- transaction duration;

- cache hit ratio;

- disk usage;

- autovacuum activity.

> [!warning] Dashboard smell

> Если dashboard имеет 80 panels, но нет SLO и incident flow, он красивый, но бесполезный под давлением.

---

## Alerting strategy

Плохой alert:

```text

CPU > 80% for 5 minutes

```

Лучше:

```text

Checkout API 5xx rate burns 30-day error budget at 14x for 10 minutes.

```

Принципы alerting:

- alert должен требовать action;

- alert должен иметь owner;

- alert должен иметь runbook;

- alert должен быть symptom-based, когда возможно;

- warning alerts не должны будить ночью;

- noisy alerts надо удалять или менять;

- каждый page должен быть postmortem-worthy.

Типы alerts:

| Type         | Пример                      | Когда page         |
| ------------ | --------------------------- | ------------------ |
| SLO burn     | fast burn error budget      | Да                 |
| Availability | service down                | Да                 |
| Saturation   | DB pool exhausted + latency | Да                 |
| Capacity     | disk full soon              | Может быть warning |
| Security     | auth anomaly                | Depends            |
| Deployment   | rollout stuck               | Да для prod        |

---

## Debugging flow

```mermaid

flowchart TD

  A[Alert fired] --> B[Check user impact]

  B --> C{Is SLO impacted?}

  C -->|yes| D[Declare incident]

  C -->|no| E[Investigate as non-page issue]



  D --> F[Check recent changes]

  F --> G[Look at RED metrics]

  G --> H[Find failing route/dependency]

  H --> I[Open example trace]

  I --> J[Jump to correlated logs]

  J --> K[Mitigate]

  K --> L[Verify recovery via SLO metrics]

  L --> M[Postmortem]

```

Senior debugging order:

1. Confirm user impact.

2. Check scope: one service, one region, one tenant, all users?

3. Check recent changes: deployment, config, infra, feature flag.

4. Use metrics to localize symptom.

5. Use traces to localize path.

6. Use logs to explain error details.

7. Mitigate first, root cause second.

8. Verify recovery from user-facing metrics.

9. Write postmortem and remove blind spots.

---

## Production case

Симптом: после canary deployment `checkout-api` начал отдавать 5xx на 3% traffic. CPU и memory были нормальные, Kubernetes Pod-ы `Ready`, liveness не падал. Пользователи жаловались, что оплата иногда зависает.

Что показали metrics:

- `checkout_requests_total` вырос стабильно, traffic нормальный;

- `http.server.requests` p95 вырос с 250 ms до 2.3 s;

- 5xx выросли только на route `/checkout`;

- HikariCP `pending_connections` вырос до 20;

- DB latency p95 выросла только для query `payment_attempt`.

Что показали traces:

- большинство slow traces застревали в `POST /payment/authorize`;

- часть traces теряла context после Kafka publish;

- DB span занимал 1.8 s;

- external payment provider иногда отвечал 2–3 s.

Что показали logs:

```json

{

  "level": "ERROR",

  "service": "checkout-api",

  "trace_id": "d4cda95b652f4a1592b449d5929fda1b",

  "correlation_id": "req-7781",

  "event": "payment_authorization_failed",

  "provider": "stripe-like-provider",

  "error_code": "PAYMENT_TIMEOUT",

  "duration_ms": 3000

}

```

Root cause: новый код держал DB transaction открытой во время external HTTP call к payment provider. При задержках provider-а connection pool забивался, новые checkout requests ждали connection, latency росла, часть requests падала по timeout.

Плохой код:

```java

package demo;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

class CheckoutService {



    private final PaymentClient paymentClient;

    private final PaymentAttemptRepository repository;



    CheckoutService(PaymentClient paymentClient, PaymentAttemptRepository repository) {

        this.paymentClient = paymentClient;

        this.repository = repository;

    }



    @Transactional

    public void checkout(CheckoutCommand command) {

        PaymentAttempt attempt = repository.save(PaymentAttempt.started(command.orderId()));

        PaymentResult result = paymentClient.authorize(command.paymentData());

        attempt.markCompleted(result.authorizationId());

    }

}

```

Фикс:

1. Откатили canary.

2. Вынесли external HTTP call за пределы DB transaction.

3. Добавили timeout + retry budget + circuit breaker.

4. Добавили metric `payment_provider_duration_seconds`.

5. Добавили trace span around payment provider call.

6. Добавили alert на HikariCP pending connections.

7. Добавили architecture test/checklist: no external HTTP calls inside `@Transactional` flow.

Улучшенный flow:

```java

package demo;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

class CheckoutService {



    private final PaymentClient paymentClient;

    private final PaymentAttemptRepository repository;



    CheckoutService(PaymentClient paymentClient, PaymentAttemptRepository repository) {

        this.paymentClient = paymentClient;

        this.repository = repository;

    }



    public void checkout(CheckoutCommand command) {

        PaymentAttempt attempt = createAttempt(command.orderId());

        PaymentResult result = paymentClient.authorize(command.paymentData());

        completeAttempt(attempt.id(), result.authorizationId());

    }



    @Transactional

    PaymentAttempt createAttempt(String orderId) {

        return repository.save(PaymentAttempt.started(orderId));

    }



    @Transactional

    void completeAttempt(String attemptId, String authorizationId) {

        PaymentAttempt attempt = repository.getRequired(attemptId);

        attempt.markCompleted(authorizationId);

    }

}

```

Как observability помогла:

- SLO alert показал user impact;

- metrics сузили проблему до `/checkout` и DB pool;

- traces показали длинный external call внутри request path;

- logs дали конкретный error code и provider;

- deployment event показал связь с canary;

- rollback подтвердился снижением p95 и 5xx.

---

## Что упускают на Middle, но обязаны знать на Senior

1. Observability начинается с SLO и ownership, а не с выбора Grafana/ELK/Tempo.

2. Metrics должны иметь controlled cardinality. `user_id`, `trace_id`, `order_id` в labels — быстрый путь к огромному bill и падению backend-а.

3. Logs должны быть structured и correlated. Plain text без `trace_id`, `service`, `event`, `error_code` плохо работает в distributed system.

4. Tracing без propagation бесполезен. HTTP, Kafka, async executors, scheduled jobs и thread pools должны сохранять context.

5. Sampling strategy должна сохранять errors и rare important flows. Слепой 1% sampling может выбросить именно нужный incident trace.

6. Alert должен вести к action. Если никто не знает, что делать, это не alert, а noise.

7. Dashboards должны быть incident-oriented. Красивые графики без runbook и SLO не сокращают MTTR.

8. Observability может ломать production: high-cardinality metrics, огромные logs, expensive tracing, PII leakage, collector overload.

9. Бизнес-метрики важны не меньше технических: checkout conversion, payment failures, order creation rate, fraud decisions.

10. Postmortem должен улучшать telemetry: каждый incident должен отвечать, какие blind spots помешали быстрее понять проблему.

---

## Типичные ошибки и антипаттерны

### 1. Логировать только message без структуры

Плохо:

```java

log.error("Payment failed");

```

Лучше:

```java

log.error("payment_failed order_id={} provider={} error_code={}",

        orderId,

        provider,

        errorCode);

```

Ещё лучше — JSON encoder + stable fields.

---

### 2. Использовать raw path как metric label

Плохо:

```text

http_requests_total{path="/users/123/orders/abc"}

```

Лучше:

```text

http_requests_total{route="/users/{userId}/orders/{orderId}"}

```

---

### 3. Делать `trace_id` Loki label

Плохо:

```yaml

labels:

  trace_id: "4bf92f3577b34da6a3ce929d0e0e4736"

```

Почему плохо: каждый trace создаёт новый log stream. Loki labels должны быть низкой cardinality.

Лучше: хранить `trace_id` в log body/structured metadata и искать по нему.

---

### 4. Alert на каждый internal symptom

Плохо:

```text

JVM heap > 75% for 5 minutes

```

Лучше:

```text

API p99 latency SLO burn rate high AND GC pause time increased AND heap near max

```

---

### 5. Считать health endpoint observability

`/actuator/health` полезен для probes, но он не заменяет:

- request latency;

- error rate;

- dependency metrics;

- traces;

- structured logs;

- SLO dashboards.

---

### 6. Не связывать deploy events с metrics

Если dashboard не показывает deployment markers, ты будешь дольше искать причину регрессии.

Нужно отображать:

- deploy version;

- canary start/end;

- config change;

- feature flag change;

- incident start/end.

---

### 7. Логировать secrets/PII

Плохо:

```java

log.info("request body={}", requestBody);

```

Лучше:

```java

log.info("payment_request_received order_id={} provider={} amount_bucket={}",

        orderId,

        provider,

        amountBucket);

```

---

## Практика руками

1. Подними Spring Boot app с Actuator и Prometheus endpoint. Проверяемый результат: `/actuator/prometheus` отдаёт JVM и HTTP metrics.

2. Добавь structured JSON logging с `trace_id`, `span_id`, `correlation_id`. Проверяемый результат: logs можно фильтровать по request.

3. Подключи OpenTelemetry Java agent и отправь traces в Tempo или Jaeger. Проверяемый результат: один HTTP request виден как trace со spans.

4. Пробрось trace context через RestTemplate/WebClient в другой сервис. Проверяемый результат: оба сервиса находятся в одном trace.

5. Пробрось context через Kafka headers. Проверяемый результат: consumer span связан с producer/request trace.

6. Создай business metric `orders_created_total`. Проверяемый результат: metric видна в Prometheus/Grafana.

7. Нарочно добавь high-cardinality label `user_id`, посмотри рост series count, затем исправь. Проверяемый результат: понимаешь цену labels.

8. Настрой alert на p95 latency и 5xx rate. Проверяемый результат: alert имеет owner, severity и runbook.

9. Добавь dashboard с deployment annotations. Проверяемый результат: видно, что latency выросла после release.

10. Проведи mini-incident drill: сломай downstream dependency, найди проблему через metrics → traces → logs.

---

## Interview questions

1. Что такое observability и чем она отличается от monitoring?

2. Чем logs, metrics и traces отличаются друг от друга?

3. Что такое RED method?

4. Что такое USE method?

5. Что такое SLI, SLO, SLA и error budget?

6. Почему high cardinality labels опасны?

7. Почему `trace_id` нельзя делать Prometheus/Loki label?

8. Как связать logs и traces?

9. Что такое W3C Trace Context?

10. Чем correlation ID отличается от trace ID?

11. Как устроен OpenTelemetry Collector?

12. Что лучше: OpenTelemetry Java agent или manual instrumentation?

13. Как добавить business metrics в Spring Boot?

14. Какие JVM metrics важны в production?

15. Какие HikariCP metrics важны?

16. Как диагностировать latency spike через observability?

17. Как сделать alert, который не шумит?

18. Что должно быть в service dashboard?

19. Как observability помогает incident response?

20. Какие данные нельзя логировать?

---

## 50 follow-up questions

1. Почему monitoring не равен observability?

2. Что значит “unknown unknowns” в observability?

3. Почему logs без структуры плохо работают в distributed system?

4. Какие поля должны быть в structured log?

5. Где хранить `trace_id` в Loki?

6. Почему `trace_id` не должен быть label?

7. Почему `user_id` в Prometheus label опасен?

8. Чем counter отличается от gauge?

9. Когда использовать histogram?

10. Почему p95/p99 лучше average latency?

11. Что такое bucket в Prometheus histogram?

12. Как выбрать latency buckets?

13. Что такое exemplar?

14. Как metrics связываются с traces?

15. Что такое span?

16. Что такое parent span?

17. Что такое root span?

18. Как trace context передаётся через HTTP?

19. Как trace context передаётся через Kafka?

20. Почему context теряется в async/thread pool?

21. Как MDC связан с tracing?

22. Что такое baggage?

23. Почему baggage опасен?

24. Что такое sampling?

25. Чем head sampling отличается от tail sampling?

26. Почему errors надо sampling-ить отдельно?

27. Что делает OTel Collector?

28. Почему Collector лучше прямого export из app?

29. Какие processors нужны в Collector?

30. Что такое resource attributes?

31. Как задавать `service.name`?

32. Какие Spring Boot Actuator endpoints нужны в prod?

33. Почему нельзя открывать все actuator endpoints наружу?

34. Какие JVM metrics укажут на GC pressure?

35. Какие metrics укажут на connection pool starvation?

36. Какие metrics укажут на Kafka consumer lag?

37. Какие metrics укажут на Kubernetes CPU throttling?

38. Почему liveness/readiness events важны для observability?

39. Как deployment annotation помогает debugging?

40. Что такое SLI?

41. Как выбрать хороший SLO?

42. Почему CPU-based SLO плохой?

43. Что такое error budget burn rate?

44. Почему alert должен иметь runbook?

45. Что такое alert fatigue?

46. Как оценить observability cost?

47. Как уменьшить log volume без потери debug ability?

48. Как защититься от PII leakage в logs/traces?

49. Что должно попасть в postmortem про observability gaps?

50. Как объяснить observability architecture для Java microservices на Kubernetes?

---

## Senior answer (30-60 секунд на собесе)

Observability — это способность понять состояние production-системы по внешним сигналам: metrics, logs, traces, events и profiles. Metrics нужны для trend detection, SLO и alerting; logs дают детальный контекст конкретного события; traces показывают путь request/event через distributed system. В production я бы строил observability вокруг SLO: сначала определить user-facing SLIs, затем собрать RED/USE metrics, structured logs with correlation IDs, distributed traces through OpenTelemetry, dashboards, alerts and runbooks.

Ключевые риски — high cardinality, отсутствие context propagation, unstructured logs, noisy alerts, PII/secrets leakage, blind sampling и отсутствие ownership. Хорошая observability должна помогать быстро ответить: что сломалось, кого затронуло, где bottleneck, что изменилось, как смитигировать и как доказать восстановление.

---

## Шпаргалка на 30 секунд

- Metrics: trend, SLO, alerting.

- Logs: detailed event context.

- Traces: distributed request path.

- Events: deployments/config changes explain “what changed”.

- Profiles: CPU/memory/root performance hotspots.

- Use RED for services, USE for resources.

- High cardinality kills metrics/log backends.

- `trace_id`, `user_id`, `order_id` — не labels; держи их в log fields/metadata.

- Alert должен иметь owner, action и runbook.

- OpenTelemetry Collector centralizes export, filtering, batching and sampling.

- Observability без SLO — это dashboards without product meaning.

---

## Что почитать дальше

1. [OpenTelemetry Docs — Signals](https://opentelemetry.io/docs/concepts/signals/) — официальная модель traces, metrics, logs и baggage.

2. [OpenTelemetry Docs](https://opentelemetry.io/docs/) — vendor-neutral framework для instrumentation, collection и export telemetry.

3. [Spring Boot Docs — Observability](https://docs.spring.io/spring-boot/reference/actuator/observability.html) — как Spring Boot описывает logs, metrics, traces и Micrometer Observation.

4. [Micrometer](https://micrometer.io/) — facade для application observability в JVM ecosystem.

5. [Prometheus Docs — Metric and label naming](https://prometheus.io/docs/practices/naming/) — must-read про labels и high cardinality.

6. [Grafana Loki Docs — Cardinality](https://grafana.com/docs/loki/latest/get-started/labels/cardinality/) — почему Loki labels должны быть низкой cardinality.

7. [Grafana Loki Docs — Label best practices](https://grafana.com/docs/loki/latest/get-started/labels/bp-labels/) — практические правила label design.

8. [W3C Trace Context](https://www.w3.org/TR/trace-context/) — стандартные headers `traceparent` и `tracestate`.

9. [Google SRE Book — Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/) — классика про symptoms, causes, alerts и monitoring philosophy.

10. [Google SRE Book — Service Level Objectives](https://sre.google/sre-book/service-level-objectives/) — база по SLI/SLO/error budgets.

11. [Grafana Tempo Docs](https://grafana.com/docs/tempo/latest/) — tracing backend и linking traces/logs/metrics.

12. [Jaeger Docs](https://www.jaegertracing.io/docs/) — distributed tracing concepts и architecture.

13. [Kubernetes Docs — Resource metrics pipeline](https://kubernetes.io/docs/tasks/debug/debug-cluster/resource-metrics-pipeline/) — Kubernetes metrics pipeline.

14. [Kubernetes Docs — Debugging](https://kubernetes.io/docs/tasks/debug/) — официальные debugging flows.

---

## Недостающие смежные темы

- [[12_Observability_Production/Logs Metrics Traces|Logs Metrics Traces]] — глубокая заметка по трём сигналам и их practical usage.

- [[12_Observability_Production/Correlation ID Trace ID|Correlation ID Trace ID]] — как правильно различать correlation/request/trace/span IDs и прокидывать context.

- [[12_Observability_Production/ELK Loki|ELK Loki]] — logging backends, labels, indexing, structured logs и cost model.

- [[12_Observability_Production/Jaeger Tempo|Jaeger Tempo]] — tracing backends, sampling, OpenTelemetry pipeline и production debugging.

- [[12_Observability_Production/Incident Response|Incident Response]] — как telemetry используется в triage, mitigation, postmortem и runbooks.

- [[11_Docker_Kubernetes_DevOps/Kubernetes Debugging|Kubernetes Debugging]] — как смотреть Pods, events, logs, probes, resources, DNS и networking.

- [[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]] — readiness/liveness/startup probes как часть operational observability.

- [[12_Observability_Production/Prometheus Grafana|Prometheus Grafana]] — metrics storage, PromQL, dashboards, alerting rules, recording rules.

- SLO Error Budget — отдельная заметка по SLI/SLO/SLA, burn-rate alerts и reliability engineering.

- [[12_Observability_Production/OpenTelemetry|OpenTelemetry]] — отдельная заметка по SDK, Collector, semantic conventions, sampling, exporters.

- Spring Boot Actuator — health, metrics, prometheus endpoint, custom metrics, security.

- JVM Performance Debug — GC, heap, threads, profiling и runtime diagnostics.
