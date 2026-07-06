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

  - "[[12_Observability_Production/Observability Master Map|Observability Master Map]]"

  - "[[12_Observability_Production/Correlation ID Trace ID|Correlation ID Trace ID]]"

  - "[[12_Observability_Production/ELK Loki|ELK Loki]]"

  - "[[12_Observability_Production/Jaeger Tempo|Jaeger Tempo]]"

  - "[[12_Observability_Production/Prometheus Grafana|Prometheus Grafana]]"

  - "[[12_Observability_Production/OpenTelemetry|OpenTelemetry]]"

  - "Spring Boot Actuator"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Debugging|Kubernetes Debugging]]"

  - "[[12_Observability_Production/Incident Response|Incident Response]]"

  - "SLO Error Budget"

  - "Alerting"

---

# Logs Metrics Traces

## TL;DR

`Logs`, `Metrics` и `Traces` — три основных telemetry signals, которые помогают понять, что происходит с системой в production.

`Logs` отвечают на вопрос: **что именно произошло?** Это события и сообщения: exception, business event, validation failure, audit action, retry attempt.

`Metrics` отвечают на вопрос: **насколько часто и насколько сильно это происходит?** Это числовые time-series: latency, error rate, RPS, CPU, memory, queue lag, DB pool usage.

`Traces` отвечают на вопрос: **где именно запрос провёл время и через какие компоненты прошёл?** Это request journey across services: API Gateway → service A → DB → Kafka → service B.

На Senior-уровне важно не просто «собирать всё», а уметь связать сигналы через `trace_id`, `span_id`, `correlation_id`, labels/tags/attributes, SLO и dashboards. Хорошая observability-система позволяет быстро пройти путь: **alert from metric → trace for slow/error request → logs for exact failure → mitigation**.

Главный production-принцип: **metrics для alerts, traces для localization, logs для details**. Логи не должны быть единственным мониторингом, metrics не должны иметь high-cardinality labels, traces не должны собираться без sampling/cost strategy, а все три сигнала должны быть связаны общим context propagation.

---

## Mental model

Представь больницу.

`Metrics` — это приборы у пациента: пульс, давление, температура, насыщение кислородом. Они быстро говорят: пациенту стало хуже. Но они не всегда говорят, почему именно.

`Traces` — это маршрут пациента по больнице: приёмное отделение → анализ крови → рентген → врач → операционная. По trace видно, где пациент застрял и какая стадия заняла больше всего времени.

`Logs` — это записи врачей: что заметили, какой симптом, какая ошибка, какое лекарство дали, какой диагноз исключили.

Если есть только logs, ты читаешь огромную историю без понимания масштаба. Если есть только metrics, ты знаешь, что система болеет, но не видишь конкретный путь запроса. Если есть только traces, ты видишь путь, но можешь не увидеть business/details без logs.

Где метафора ломается как реальный production:

- metrics агрегируют и теряют details;

- logs дают details, но дорогие и шумные;

- traces показывают request path, но sampling может не сохранить нужный запрос;

- high-cardinality labels могут убить Prometheus/Loki/TSDB;

- без correlation IDs сигналы превращаются в три отдельных болота;

- observability без runbooks и SLO превращается в красивые графики без operational value.

> [!warning] Senior-формулировка

> Logs, metrics and traces are not three independent tools. They are three views of the same production behavior. The value appears when they are correlated by context and used in the right order during incident response.

---

## Как это работает внутри

Упрощённый путь telemetry:

```mermaid

flowchart TD

  A[Java / Spring Boot application] --> B[Logs]

  A --> C[Metrics]

  A --> D[Traces]



  B --> E[Collector / Agent]

  C --> E

  D --> E



  E --> F[Loki / Elasticsearch]

  E --> G[Prometheus / Mimir]

  E --> H[Tempo / Jaeger]



  F --> I[Grafana / Kibana]

  G --> I

  H --> I



  I --> J[Dashboards]

  I --> K[Alerts]

  I --> L[Incident response]

```

OpenTelemetry-style model:

```mermaid

flowchart LR

  A[Application instrumentation] --> B[OpenTelemetry SDK or Java Agent]

  B --> C[OTel Collector]

  C --> D[Processors]

  D --> E[Exporters]

  E --> F[Metrics backend]

  E --> G[Logs backend]

  E --> H[Tracing backend]

```

> [!note] Версия и scope

> Заметка ориентирована на Java/Spring Boot/Kubernetes production systems в 2026 году. Базовая идея logs/metrics/traces стабильна давно, но современный production default всё чаще строится вокруг OpenTelemetry, Micrometer, Prometheus/Grafana, Loki/ELK и Tempo/Jaeger.

---

## Logs vs Metrics vs Traces

| Signal  | Главный вопрос                | Пример                                            | Хорошо подходит                          | Плохо подходит                                         |
| ------- | ----------------------------- | ------------------------------------------------- | ---------------------------------------- | ------------------------------------------------------ |
| Logs    | Что конкретно произошло?      | `Payment declined`, stack trace, validation error | Debug details, audit, business events    | Alerts по объёму логов, latency tracking без агрегации |
| Metrics | Насколько часто/быстро/плохо? | `http_server_requests_seconds`, `jvm_memory_used` | Alerting, dashboards, SLO, trends        | Уникальные request details, stack traces               |
| Traces  | Где запрос провёл время?      | Trace from API → DB → Kafka                       | Distributed debugging, latency breakdown | Полный аудит всех событий, high-volume raw storage     |

Короткая senior-эвристика:

```text

Metrics tell you that something is wrong.

Traces show where it is wrong.

Logs explain why it is wrong.

```

---

## Logs

Logs — это discrete events. Хороший log должен быть machine-readable, structured и связан с request context.

Плохой log:

```text

Error while processing order

```

Лучше:

```json

{

  "timestamp": "2026-07-03T14:22:01.123Z",

  "level": "ERROR",

  "service": "orders-api",

  "env": "prod",

  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",

  "span_id": "00f067aa0ba902b7",

  "correlation_id": "req-8f39c",

  "order_id": "ord_123",

  "event": "order_payment_failed",

  "error_code": "PAYMENT_TIMEOUT",

  "message": "Payment provider timed out",

  "duration_ms": 2500

}

```

### Что должно быть в production log

| Field            | Зачем                                                    |
| ---------------- | -------------------------------------------------------- |
| `timestamp`      | Ordering и incident timeline                             |
| `level`          | Filtering: ERROR/WARN/INFO/DEBUG                         |
| `service`        | Какой сервис пишет                                       |
| `env`            | prod/stage/dev                                           |
| `trace_id`       | Link to distributed trace                                |
| `span_id`        | Link to concrete operation/span                          |
| `correlation_id` | Business/request-level correlation                       |
| `message`        | Human-readable explanation                               |
| `event`          | Stable machine-readable event name                       |
| `error_code`     | Stable error classification                              |
| `duration_ms`    | Useful local timing                                      |
| business IDs     | `order_id`, `payment_id`, но осторожно с PII/cardinality |

> [!warning] Не путать

> `trace_id` и `correlation_id` могут совпадать, но это разные концепции. Trace ID — часть distributed tracing model. Correlation ID — более общий request/business identifier, который может жить вне tracing backend.

### Log levels

| Level   | Когда использовать                                           | Ошибка                                          |
| ------- | ------------------------------------------------------------ | ----------------------------------------------- |
| `ERROR` | Request failed или нужна human/action                        | Логировать expected validation error как ERROR  |
| `WARN`  | Risk/degraded behavior, но request ещё может быть successful | Использовать WARN для нормального business flow |
| `INFO`  | Important business/operational event                         | Логировать каждый internal step без причины     |
| `DEBUG` | Local investigation                                          | Включить DEBUG в prod глобально                 |
| `TRACE` | Очень детальные internals                                    | Включить TRACE на busy service                  |

---

## Metrics

Metrics — это численные time-series. Они нужны для dashboards, alerts, SLO, capacity planning и trend analysis.

Примеры:

```text

http_server_requests_seconds_count{service="orders-api",method="POST",uri="/orders",status="500"}

http_server_requests_seconds_bucket{service="orders-api",uri="/orders",le="0.5"}

jvm_memory_used_bytes{area="heap",id="G1 Old Gen"}

hikaricp_connections_active{pool="orders-db"}

kafka_consumer_records_lag_max{topic="orders.events",group="billing-service"}

```

### Типы metrics

| Type      | Что измеряет              | Пример                                                   |
| --------- | ------------------------- | -------------------------------------------------------- |
| Counter   | Только растёт             | total requests, total errors                             |
| Gauge     | Может расти и падать      | active connections, memory used                          |
| Histogram | Distribution with buckets | request latency                                          |
| Summary   | Client-side quantiles     | latency quantiles, less preferred for global aggregation |

### RED method

RED хорошо подходит для request-driven services:

| Signal   | Meaning          | Пример                               |
| -------- | ---------------- | ------------------------------------ |
| Rate     | Сколько запросов | RPS/QPS                              |
| Errors   | Сколько ошибок   | 5xx rate, failed business operations |
| Duration | Как долго        | latency p50/p95/p99                  |

### USE method

USE хорошо подходит для infrastructure/resources:

| Signal      | Meaning                         | Пример                                  |
| ----------- | ------------------------------- | --------------------------------------- |
| Utilization | Насколько ресурс занят          | CPU %, disk %, memory                   |
| Saturation  | Насколько есть очередь/давление | run queue, queue depth, connection wait |
| Errors      | Ошибки ресурса                  | disk errors, network errors             |

---

## Traces

Trace показывает journey одного запроса через компоненты. Trace состоит из spans.

```mermaid

sequenceDiagram

  participant Client

  participant API as orders-api

  participant DB as PostgreSQL

  participant Kafka

  participant Billing



  Client->>API: POST /orders trace_id=abc

  API->>DB: insert order span=sql.insert

  API->>Kafka: publish OrderCreated span=kafka.publish

  Kafka->>Billing: consume OrderCreated same trace context

  Billing->>DB: insert payment reservation

  API-->>Client: 201 Created

```

| Term        | Meaning                                                                |
| ----------- | ---------------------------------------------------------------------- |
| Trace       | Полный путь одного запроса/workflow                                    |
| Span        | Одна операция внутри trace                                             |
| Parent span | Вышестоящая операция                                                   |
| Child span  | Вложенная операция                                                     |
| Trace ID    | ID всего trace                                                         |
| Span ID     | ID конкретного span                                                    |
| Attributes  | Метаданные span: service, endpoint, status, db.statement sanitized     |
| Events      | Временные события внутри span                                          |
| Baggage     | Context key-value, передаваемый между services; использовать осторожно |

### Что видно в хорошем trace

- какой endpoint стартовал запрос;

- какая service chain участвовала;

- где latency spike;

- какой DB query тормозил;

- где случился timeout/retry;

- сколько parallel calls было;

- какой downstream вернул error;

- был ли Kafka publish/consume связан с исходным request.

---

## Correlation между сигналами

Правильный observability flow:

```mermaid

flowchart LR

  A[Alert fires on metric] --> B[Open dashboard]

  B --> C[Find affected service and endpoint]

  C --> D[Open exemplar or trace by trace_id]

  D --> E[Find slow/error span]

  E --> F[Jump to logs by trace_id]

  F --> G[Identify root cause]

  G --> H[Mitigate]

```

### Связующие идентификаторы

| ID               | Где живёт                                  | Зачем                                               |
| ---------------- | ------------------------------------------ | --------------------------------------------------- |
| `trace_id`       | Tracing context, logs, sometimes exemplars | Link logs ↔ traces                                  |
| `span_id`        | Current span, logs                         | Link log line to exact operation                    |
| `correlation_id` | Request/business context                   | Stable request/business correlation                 |
| `request_id`     | Edge/API gateway                           | Client support/debug                                |
| `user_id`        | Business context                           | Только если не PII leak и не high-cardinality label |
| `order_id`       | Business debugging                         | В logs okay, в metric labels usually bad            |

> [!danger] Cardinality point

> `trace_id`, `request_id`, `user_id`, `order_id`, `email`, `ip` нельзя класть в Prometheus metric labels и Loki index labels. Это делает unbounded cardinality и может резко увеличить стоимость/нагрузку.

---

## OpenTelemetry model

OpenTelemetry — vendor-neutral стандарт и набор SDK/collector-инструментов для сбора telemetry signals.

```mermaid

flowchart TD

  A[Spring Boot app] --> B[Micrometer / OTel Java Agent / OTel SDK]

  B --> C[OTLP exporter]

  C --> D[OpenTelemetry Collector]

  D --> E[Batch processor]

  D --> F[Memory limiter]

  D --> G[Resource processor]

  E --> H[Prometheus / Mimir]

  E --> I[Loki / Elasticsearch]

  E --> J[Tempo / Jaeger]

```

### Почему Collector важен

| Без Collector                             | С Collector                               |
| ----------------------------------------- | ----------------------------------------- |
| App знает про backend напрямую            | App экспортирует в стандартный endpoint   |
| Тяжелее менять vendor/backend             | Backend можно поменять в collector config |
| Сложнее централизовать sampling/filtering | Sampling, filtering, batching centralized |
| Каждому сервису свой config               | Platform-level pipeline                   |

Пример env для Java app:

```yaml

env:

  - name: OTEL_SERVICE_NAME

    value: orders-api

  - name: OTEL_RESOURCE_ATTRIBUTES

    value: deployment.environment=prod,service.version=1.42.0

  - name: OTEL_EXPORTER_OTLP_ENDPOINT

    value: http://otel-collector.observability.svc:4318

  - name: OTEL_TRACES_SAMPLER

    value: parentbased_traceidratio

  - name: OTEL_TRACES_SAMPLER_ARG

    value: "0.10"

```

---

## Spring Boot integration

### Metrics через Actuator + Micrometer

`pom.xml`:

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

</dependencies>

```

`application.yaml`:

```yaml

management:

  endpoints:

    web:

      exposure:

        include: health,prometheus,metrics

  metrics:

    tags:

      application: orders-api

      environment: prod

```

Prometheus scrape target:

```text

GET /actuator/prometheus

```

### Logs with MDC

```java

package demo;



import org.slf4j.MDC;

import org.springframework.stereotype.Component;

import org.springframework.web.filter.OncePerRequestFilter;



import jakarta.servlet.FilterChain;

import jakarta.servlet.ServletException;

import jakarta.servlet.http.HttpServletRequest;

import jakarta.servlet.http.HttpServletResponse;

import java.io.IOException;

import java.util.Optional;

import java.util.UUID;



@Component

class CorrelationIdFilter extends OncePerRequestFilter {



    private static final String HEADER = "X-Correlation-ID";



    @Override

    protected void doFilterInternal(

            HttpServletRequest request,

            HttpServletResponse response,

            FilterChain filterChain

    ) throws ServletException, IOException {

        String correlationId = Optional.ofNullable(request.getHeader(HEADER))

                .filter(value -> !value.isBlank())

                .orElseGet(() -> UUID.randomUUID().toString());



        MDC.put("correlation_id", correlationId);

        response.setHeader(HEADER, correlationId);



        try {

            filterChain.doFilter(request, response);

        } finally {

            MDC.remove("correlation_id");

        }

    }

}

```

### Structured logging pattern

`logback-spring.xml` idea:

```xml

<configuration>

  <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">

    <encoder class="net.logstash.logback.encoder.LoggingEventCompositeJsonEncoder">

      <providers>

        <timestamp />

        <logLevel />

        <loggerName />

        <message />

        <mdc />

        <stackTrace />

      </providers>

    </encoder>

  </appender>



  <root level="INFO">

    <appender-ref ref="STDOUT" />

  </root>

</configuration>

```

> [!warning] MDC и async

> MDC хранится в thread-local context. При `@Async`, custom executors, Reactor или Kafka listeners context может потеряться, если его явно не propagate-ить или не использовать instrumentation.

---

## Kubernetes observability pipeline

```mermaid

flowchart TD

  A[Pod stdout/stderr] --> B[Container runtime logs]

  B --> C[Node agent: Alloy / Fluent Bit / Vector]

  C --> D[Loki / Elasticsearch]



  E[Pod /actuator/prometheus] --> F[Prometheus scrape]

  F --> G[Prometheus / Mimir]



  H[App OTLP traces] --> I[OTel Collector]

  I --> J[Tempo / Jaeger]



  D --> K[Grafana]

  G --> K

  J --> K

```

### Kubernetes metadata

Полезные labels для logs/metrics/traces:

| Label/attribute | Value example     |
| --------------- | ----------------- |
| `cluster`       | `prod-eu-1`       |
| `namespace`     | `payments`        |
| `pod`           | `orders-api-7d9c` |
| `container`     | `orders-api`      |
| `service`       | `orders-api`      |
| `version`       | `1.42.0`          |
| `environment`   | `prod`            |

Но не всё можно делать index label. Для Loki лучше держать labels low-cardinality: `cluster`, `namespace`, `service`, `level`, `environment`. `pod` может быть спорным: полезен для debugging, но может сильно увеличивать stream cardinality на больших кластерах.

---

## Cardinality и cost

Cardinality — одна из главных production-ловушек observability.

### Metrics cardinality

Prometheus time series определяется:

```text

metric_name + every label key/value combination

```

Плохо:

```text

http_requests_total{user_id="u-123",request_id="req-abc",path="/orders/12345"}

```

Лучше:

```text

http_requests_total{method="GET",route="/orders/{id}",status="200",service="orders-api"}

```

### Loki label cardinality

Плохо:

```yaml

labels:

  service: orders-api

  trace_id: 4bf92f3577b34da6a3ce929d0e0e4736

  user_id: u-12345

```

Лучше:

```yaml

labels:

  service: orders-api

  namespace: payments

  environment: prod

  level: error

```

`trace_id` должен быть в log body/structured field, но не как Loki index label.

### Trace cost

Trace cost растёт от:

- RPS;

- spans per request;

- attributes size;

- sampling rate;

- retention;

- object storage/index/query cost;

- cardinality of searchable attributes.

Senior-правило: сначала определить observability questions, потом собирать данные. Не наоборот.

---

## Alerting: какой signal использовать

| Alert                     | Signal                         | Почему                            |
| ------------------------- | ------------------------------ | --------------------------------- |
| High 5xx rate             | Metrics                        | Fast aggregated detection         |
| p95/p99 latency SLO burn  | Metrics                        | SLO-based alerting                |
| Kafka consumer lag        | Metrics                        | Queue health                      |
| DB pool exhausted         | Metrics                        | Saturation                        |
| Specific exception spike  | Logs-derived metric or metrics | Log volume alone может быть noisy |
| One slow request analysis | Trace                          | Need path breakdown               |
| Root cause details        | Logs                           | Need exact exception/context      |

> [!tip] Production rule

> Alerts should be symptom-based and actionable. Do not alert on every ERROR log. Alert on user-visible impact, SLO burn, saturation, data loss risk or failed critical business process.

---

## Debugging flow

### Case: users report checkout is slow

```mermaid

flowchart TD

  A[User report or alert] --> B[Check metrics]

  B --> C{Latency high?}

  C -->|Yes| D[Break down by service endpoint]

  D --> E[Open traces for slow requests]

  E --> F{Slow span?}

  F -->|DB| G[Check DB metrics and query logs]

  F -->|HTTP downstream| H[Check dependency metrics and logs]

  F -->|Kafka| I[Check lag and broker metrics]

  F -->|App CPU/GC| J[Check JVM metrics and GC logs]

  G --> K[Mitigate]

  H --> K

  I --> K

  J --> K

  C -->|No| L[Check frontend/CDN/client side]

```

### Practical investigation commands

Prometheus / PromQL:

```promql

sum(rate(http_server_requests_seconds_count{service="orders-api"}[5m])) by (uri, status)

```

```promql

histogram_quantile(

  0.95,

  sum(rate(http_server_requests_seconds_bucket{service="orders-api"}[5m])) by (le, uri)

)

```

Loki / LogQL:

```logql

{service="orders-api", environment="prod"} |= "ERROR"

```

```logql

{service="orders-api"} | json | trace_id="4bf92f3577b34da6a3ce929d0e0e4736"

```

Trace search:

```text

service.name = "orders-api"

http.route = "/checkout"

status = error

latency > 2s

```

Kubernetes:

```bash

kubectl get pods -n payments -l app=orders-api

kubectl logs -n payments deploy/orders-api --since=15m

kubectl top pod -n payments

kubectl describe pod -n payments orders-api-abc123

```

---

## Golden path dashboard

Минимальный dashboard для Java service:

### Traffic

- RPS by endpoint;

- status code rate;

- error rate;

- top endpoints by traffic.

### Latency

- p50/p95/p99 by endpoint;

- slowest downstream;

- timeout count;

- retry count.

### JVM

- heap used;

- GC pause p95/p99;

- thread count;

- CPU usage;

- class loading;

- direct memory if relevant.

### Database

- Hikari active/idle/pending connections;

- query latency;

- transaction time;

- deadlocks;

- slow queries.

### Messaging

- Kafka consumer lag;

- produce/consume rate;

- DLQ count;

- processing latency;

- rebalance count.

### Errors

- exceptions by type;

- business failure codes;

- dependency errors;

- auth/permission errors.

---

## Senior answer (30-60 секунд на собесе)

Logs, metrics and traces are three complementary observability signals. Metrics are aggregated time-series, so I use them for alerts, SLOs, dashboards and capacity planning. Traces show the path of a request through services and help localize latency or failures in distributed systems. Logs provide detailed event-level context, stack traces and business/audit details.

In production, I would connect all three through trace ID, span ID and correlation ID. A typical incident flow is: metric alert fires, I open a dashboard to identify the affected service and endpoint, then inspect traces to find the slow or failing span, then jump to logs for the exact exception or business context. I avoid high-cardinality values like user ID, request ID or trace ID in metric labels and Loki labels, but I keep them in structured log fields. For Java/Spring systems I usually use Micrometer/Actuator for metrics, OpenTelemetry for traces/context propagation, structured JSON logs with MDC, and a backend such as Prometheus/Grafana, Loki/ELK and Tempo/Jaeger.

---

## Production case

Симптом: после релиза `orders-api` пользователи начали жаловаться, что checkout иногда занимает 10-15 секунд. Error rate почти не вырос, поэтому alert по 5xx не сработал. Но SLO alert по latency burn-rate сработал через 8 минут.

Что было видно в metrics:

```promql

histogram_quantile(

  0.99,

  sum(rate(http_server_requests_seconds_bucket{service="orders-api", uri="/checkout"}[5m])) by (le)

)

```

p99 latency вырос с 800ms до 12s. RPS был обычный, CPU нормальный, memory нормальная. Hikari pending connections иногда подскакивал.

Что было видно в traces:

- root span: `POST /checkout` ~12s;

- DB span `select inventory reservation` ~80ms;

- HTTP span `payment-provider /authorize` ~9.5s;

- retry span повторялся 3 раза;

- каждый retry имел timeout 3s;

- общий request timeout был 15s.

Что было видно в logs по `trace_id`:

```json

{

  "level": "WARN",

  "service": "orders-api",

  "trace_id": "abc123",

  "event": "payment_authorization_retry",

  "attempt": 3,

  "timeout_ms": 3000,

  "provider": "payment-x"

}

```

Root cause: в новом релизе поменяли HTTP client retry policy. Было 1 retry с backoff, стало 3 retries без jitter и с длинным timeout. При partial degradation payment provider-а сервис держал request threads и DB transaction дольше, чем нужно. Это создало latency spike и риск pool saturation.

Фикс:

1. Откатили retry policy через feature flag.

2. Уменьшили per-attempt timeout.

3. Добавили exponential backoff + jitter.

4. Вынесли external payment call за пределы DB transaction.

5. Добавили metric `payment_authorization_attempts_total` и `payment_provider_latency_seconds`.

6. Добавили trace attributes: `payment.provider`, `retry.attempt`, `timeout.ms`.

7. В logs оставили `trace_id`, `order_id`, `provider`, но не стали добавлять `order_id` в metric labels.

8. Добавили SLO alert по checkout latency, а не только по 5xx.

Что предотвратило долгий incident:

- metrics быстро показали latency impact;

- traces быстро показали, что проблема в payment provider call;

- logs показали retry behavior и конкретный config;

- correlation через trace_id связал всё за пару минут.

---

## Что упускают на Middle, но обязаны знать на Senior

1. Metrics нужны не только «для графиков», а для SLO, alerting, capacity planning и incident detection.

2. Logs не должны быть основным alerting mechanism. ERROR logs могут быть шумными, неполными или не отражать user impact.

3. Traces без context propagation бесполезны в distributed system. Нужно передавать W3C `traceparent` через HTTP, messaging и async boundaries.

4. High cardinality — реальная production-проблема. `user_id`, `request_id`, `trace_id`, `email`, raw URL path с ID нельзя класть в metric labels.

5. Structured logs важнее красивого текстового сообщения. JSON logs с stable fields позволяют искать, агрегировать и связывать события.

6. Sampling должен быть осознанным. 100% tracing на high-RPS сервисе может быть слишком дорогим, а слишком агрессивный sampling может потерять rare errors.

7. Logs/metrics/traces должны иметь consistent resource attributes: service name, environment, version, namespace, cluster.

8. Observability pipeline тоже production system. Collector, Prometheus, Loki, Tempo, Elasticsearch могут падать, лагать, терять данные и требовать SLO.

9. Не все данные можно логировать. PII, tokens, passwords, card data, Authorization headers должны редактироваться/маскироваться.

10. Хороший dashboard должен отвечать на operational questions, а не просто показывать «много графиков».

---

## Типичные ошибки и антипаттерны

### 1. Логировать всё вместо нормальных metrics

Плохо:

```java

log.info("request completed in {} ms", durationMs);

```

И потом строить latency из logs.

Почему плохо: logs дорогие, noisy, late, плохо подходят для SLO и histogram aggregation.

Лучше: использовать metrics histogram и logs только для деталей.

```java

Timer.Sample sample = Timer.start(meterRegistry);

try {

    service.handle();

} finally {

    sample.stop(Timer.builder("orders.checkout.duration")

            .tag("result", "success")

            .register(meterRegistry));

}

```

---

### 2. Класть request ID в Prometheus label

Плохо:

```java

Counter.builder("http_requests_total")

        .tag("request_id", requestId)

        .register(registry)

        .increment();

```

Почему плохо: каждый request создаёт новую time series.

Лучше:

```java

Counter.builder("http_requests_total")

        .tag("method", "POST")

        .tag("route", "/orders/{id}")

        .tag("status", "201")

        .register(registry)

        .increment();

```

---

### 3. Класть trace_id в Loki labels

Плохо:

```yaml

labels:

  service: orders-api

  trace_id: abc123

```

Почему плохо: Loki создаёт огромное число streams.

Лучше: `trace_id` хранить как structured field в log body и искать через parsing.

```logql

{service="orders-api"} | json | trace_id="abc123"

```

---

### 4. Использовать raw path вместо route template

Плохо:

```text

http_request_duration_seconds{path="/orders/123456"}

```

Лучше:

```text

http_request_duration_seconds{route="/orders/{id}"}

```

---

### 5. Логировать secrets и PII

Плохо:

```java

log.info("Authorization header: {}", request.getHeader("Authorization"));

log.info("User email: {}", user.getEmail());

```

Лучше:

```java

log.info("Authenticated request user_id_hash={} auth_scheme={}", userHash, "Bearer");

```

---

### 6. Не связывать logs и traces

Плохо: trace есть в Tempo, logs есть в Loki, но в logs нет `trace_id`.

Лучше: добавить trace/span IDs в logging context автоматически через instrumentation/MDC.

---

### 7. Делать dashboard без runbook

Плохо: есть график `p99 latency`, но никто не знает, что делать при spike.

Лучше: dashboard panel содержит link to runbook:

```text

If p99 checkout latency > 2s for 10m:

1. Open traces filtered by /checkout.

2. Check payment provider span.

3. Check Hikari pending connections.

4. Check recent deployments.

5. Apply feature flag rollback if retry spike confirmed.

```

---

### 8. Собирать traces без sampling strategy

Плохо: 100% traces на high-RPS endpoint без retention/cost budget.

Лучше:

- parent-based sampling;

- lower baseline sampling;

- tail-based sampling для errors/slow requests;

- separate sampling for critical flows;

- retention policy by environment.

---

## Практика руками

1. Подними Spring Boot app с Actuator и `micrometer-registry-prometheus`. Проверяемый результат: `/actuator/prometheus` отдаёт HTTP/JVM metrics.

2. Добавь structured JSON logging и MDC `correlation_id`. Проверяемый результат: каждый request log содержит `correlation_id`.

3. Подключи OpenTelemetry Java Agent и экспортируй traces в local OTel Collector + Tempo/Jaeger. Проверяемый результат: запрос к API виден как trace.

4. Свяжи logs и traces через `trace_id`. Проверяемый результат: из trace можно найти logs или через log `trace_id` найти trace.

5. Создай custom business metric `orders_created_total` с low-cardinality labels: `result`, `payment_provider`. Проверяемый результат: PromQL показывает rate по result.

6. Намеренно добавь high-cardinality label `order_id`, посмотри количество series, потом убери. Проверяемый результат: понятно, почему так делать нельзя.

7. Настрой dashboard RED для одного сервиса: RPS, error rate, latency p95/p99. Проверяемый результат: можно быстро понять health endpoint-а.

8. Настрой alert по latency SLO burn-rate. Проверяемый результат: alert срабатывает на user-visible impact, а не на случайный single error.

9. Сделай endpoint, который вызывает downstream с искусственной задержкой. Проверяемый результат: trace показывает slow downstream span.

10. Добавь log redaction для fields: `password`, `secret`, `token`, `authorization`. Проверяемый результат: секреты не попадают в logs.

---

## Interview questions

1. Чем logs отличаются от metrics и traces?

2. Почему metrics обычно лучше для alerting, чем logs?

3. Что такое trace, span, trace ID и span ID?

4. Что такое correlation ID и чем он отличается от trace ID?

5. Как связать logs и traces в Spring Boot приложении?

6. Что такое high cardinality в Prometheus?

7. Почему нельзя класть `user_id` или `request_id` в metric labels?

8. Почему нельзя делать `trace_id` Loki label?

9. Что такое structured logging и зачем оно нужно?

10. Как бы ты построил debugging flow для latency spike в microservices?

---

## 50 follow-up questions

1. Почему три сигнала observability не заменяют друг друга?

2. Что лучше использовать для SLO alert: logs или metrics?

3. Почему logs могут быть unreliable для alerting?

4. Что такое metric time series?

5. Как Prometheus labels влияют на cardinality?

6. Что будет, если добавить UUID в metric label?

7. Почему raw URL path опасен как label?

8. Чем `path` отличается от `route` в HTTP metrics?

9. Что такое histogram bucket?

10. Почему p99 лучше считать через histogram, а не через average?

11. Чем counter отличается от gauge?

12. Когда использовать summary?

13. Что такое RED method?

14. Что такое USE method?

15. Какие JVM metrics ты бы смотрел при latency spike?

16. Какие DB pool metrics важны для Spring Boot?

17. Какие Kafka metrics важны для consumer lag?

18. Что такое distributed trace?

19. Что такое span attribute?

20. Что такое span event?

21. Чем trace attribute отличается от baggage?

22. Почему baggage надо использовать осторожно?

23. Что такое W3C Trace Context?

24. Что такое `traceparent` header?

25. Как trace context передать через Kafka?

26. Почему context теряется в async execution?

27. Как MDC связан с thread-local?

28. Почему MDC ломается при Reactor/CompletableFuture?

29. Как OpenTelemetry помогает с context propagation?

30. Что делает OpenTelemetry Collector?

31. Чем SDK отличается от Java agent?

32. Когда использовать auto-instrumentation?

33. Когда нужна manual instrumentation?

34. Что такое sampling?

35. Чем head-based sampling отличается от tail-based sampling?

36. Почему 100% tracing не всегда возможно?

37. Почему rare errors могут потеряться при sampling?

38. Как связать logs в Loki с traces в Tempo?

39. Как связать metrics с traces через exemplars?

40. Почему `trace_id` в log body нормально, а в label плохо?

41. Какие поля должны быть в structured log?

42. Какие данные нельзя логировать?

43. Как маскировать secrets в logs?

44. Почему ERROR log не всегда значит incident?

45. Что такое symptom-based alert?

46. Как построить dashboard для Java service?

47. Какие panels должны быть на golden path dashboard?

48. Как проверить observability после deployment?

49. Что делать, если observability backend сам деградировал?

50. Как объяснить весь incident flow: metric alert → trace → logs → mitigation?

---

## Шпаргалка на 30 секунд

- Logs = details/events; Metrics = aggregated numbers; Traces = request path.

- Metrics лучше для alerts/SLO; traces лучше для localization; logs лучше для root cause details.

- Все три сигнала нужно связывать через `trace_id`, `span_id`, `correlation_id`.

- Structured JSON logs лучше plain text logs.

- High-cardinality values нельзя класть в Prometheus labels и Loki labels.

- `trace_id` держим в log body/MDC, но не как Loki index label.

- Для Java/Spring: Actuator + Micrometer for metrics, OpenTelemetry for tracing/context, JSON logs + MDC for logs.

- Хороший incident flow: alert → dashboard → trace → logs → mitigation → postmortem.

---

## Что почитать дальше

1. [OpenTelemetry Docs — Signals](https://opentelemetry.io/docs/concepts/signals/) — официальное объяснение telemetry signals: traces, metrics, logs и baggage.

2. [OpenTelemetry Docs — Concepts](https://opentelemetry.io/docs/concepts/) — базовая модель instrumentation, context propagation, SDK, collector и semantic conventions.

3. [Prometheus Docs — Data model](https://prometheus.io/docs/concepts/data_model/) — как metric names и labels образуют time series.

4. [Prometheus Docs — Metric and label naming](https://prometheus.io/docs/practices/naming/) — naming conventions и предупреждение про high-cardinality labels.

5. [Grafana Loki Docs — Labels](https://grafana.com/docs/loki/latest/get-started/labels/) — как Loki labels формируют streams и почему labels должны быть low-cardinality.

6. [Grafana Loki Docs — Cardinality](https://grafana.com/docs/loki/latest/get-started/labels/cardinality/) — отдельный must-read по high-cardinality labels: trace ID, user ID, customer ID, timestamps.

7. [Grafana Tempo Docs](https://grafana.com/docs/tempo/latest/) — Tempo как tracing backend, integration with Grafana, logs и metrics.

8. [Grafana Tempo Docs — Metrics from traces](https://grafana.com/docs/tempo/latest/metrics-from-traces/) — как получать service graph/span metrics из tracing data.

9. [Spring Boot Docs — Actuator](https://docs.spring.io/spring-boot/reference/actuator/index.html) — health, metrics, prometheus endpoint и observability integration.

10. [Micrometer Docs](https://docs.micrometer.io/micrometer/reference/) — Java metrics facade, registries и instrumentation patterns.

11. [Google SRE Book — Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/) — классика про monitoring, symptoms, causes и alerting philosophy.

12. [Grafana Docs — Fundamentals: Metrics, logs, traces](https://grafana.com/docs/grafana/latest/fundamentals/) — практический Grafana-oriented overview.

---

## Недостающие смежные темы

- [[12_Observability_Production/Observability Master Map|Observability Master Map]] — центральная карта logs/metrics/traces/alerts/SLO/profiling.

- [[12_Observability_Production/Correlation ID Trace ID|Correlation ID Trace ID]] — как связать request context, logs и traces.

- [[12_Observability_Production/ELK Loki|ELK Loki]] — logging backends, structured logs, labels, retention и cost.

- [[12_Observability_Production/Jaeger Tempo|Jaeger Tempo]] — distributed tracing backends, sampling, trace search и storage.

- [[12_Observability_Production/Prometheus Grafana|Prometheus Grafana]] — metrics, PromQL, dashboards, alerting и cardinality.

- [[12_Observability_Production/OpenTelemetry|OpenTelemetry]] — instrumentation, collector, processors, exporters и propagation.

- Spring Boot Actuator — production endpoints, health groups, metrics и Prometheus integration.

- [[11_Docker_Kubernetes_DevOps/Kubernetes Debugging|Kubernetes Debugging]] — как использовать telemetry при debug Pod/Service/Ingress/rollout problems.

- [[12_Observability_Production/Incident Response|Incident Response]] — как signals используются в triage, mitigation и postmortem.

- SLO Error Budget — почему alerts должны быть tied to user-visible reliability.

- Alerting — symptom-based alerts, burn rate, paging policy и noise reduction.
