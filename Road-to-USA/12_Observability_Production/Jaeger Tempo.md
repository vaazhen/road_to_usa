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

  - "[[12_Observability_Production/ELK Loki|ELK Loki]]"

  - "[[12_Observability_Production/Prometheus Grafana|Prometheus Grafana Alerting]]"

  - "[[12_Observability_Production/Prometheus Grafana|Spring Boot Actuator Metrics]]"

  - "[[12_Observability_Production/OpenTelemetry|OpenTelemetry]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Debugging|Kubernetes Debugging]]"

  - "[[12_Observability_Production/Incident Response|Incident Response]]"

  - "[[11_Docker_Kubernetes_DevOps/Linux Networking TLS|Linux Networking TLS]]"

---

# Jaeger Tempo

## TL;DR

`Jaeger` и `Grafana Tempo` — это backend-ы для distributed tracing. Они помогают понять путь одного запроса через API Gateway, Java services, database calls, Kafka/RabbitMQ, external APIs и background workers.

`Jaeger` исторически был полноценным open-source tracing system с agent/collector/query/storage и сильным UI для анализа traces. В современной архитектуре Jaeger всё чаще используется как trace backend/UI, а instrumentation делается через OpenTelemetry, потому что старые Jaeger client libraries retired/deprecated и для новых проектов надо использовать OpenTelemetry SDK/agent/collector.

`Tempo` — tracing backend из Grafana ecosystem. Его сильная сторона — дешёвое хранение больших объёмов traces в object storage и удобная корреляция с Grafana, Loki, Prometheus/Mimir через exemplars, trace IDs, service graph и TraceQL. Tempo особенно хорош там, где уже есть Grafana stack.

Senior-уровень: tracing — это не просто “поставить Jaeger UI”. Нужно понимать trace/span model, context propagation, sampling, OTLP, collector pipeline, storage cost, high cardinality, tail sampling, async boundaries, context loss in threads, trace-log-metric correlation и то, как по trace реально найти root cause latency/error incident.

Production-правило: instrument application through OpenTelemetry, export через OTLP в OpenTelemetry Collector, дальше fan-out в Jaeger/Tempo/vendor backend. Не привязывай бизнес-код к конкретному tracing backend.

---

## Mental model

Представь доставку заказа через несколько отделов.

`Trace` — это вся история одного заказа: клиент нажал кнопку, API принял запрос, сервис заказов проверил товары, сервис оплаты сходил во внешний provider, сервис доставки поставил задачу в очередь.

`Span` — это один шаг внутри этой истории: HTTP request в `orders-api`, SQL query в PostgreSQL, publish в Kafka, HTTP call в `payment-service`, обработка consumer-ом.

`Trace ID` — номер всей истории. `Span ID` — номер конкретного шага. `Parent Span ID` показывает, какой шаг вызвал следующий.

`Jaeger` или `Tempo` — это архив этих историй. OpenTelemetry — это стандартный способ собирать, передавать и экспортировать эти истории.

Где метафора ломается как реальный production:

- не каждый request трассируется из-за sampling;

- async Kafka edge может разрывать причинность, если не прокинуть trace context в headers;

- thread pools, `CompletableFuture`, Reactor, `@Async` могут потерять context;

- trace показывает latency path, но не всегда показывает business root cause;

- trace backend не заменяет metrics и logs;

- слишком много spans/attributes может убить ingestion, storage и bill;

- tail sampling точнее для ошибок/slow requests, но дороже и сложнее, чем head sampling.

> [!warning] Senior-формулировка

> Distributed tracing is a causality tool. It connects operations across process, thread, network and messaging boundaries, but it only works when context propagation, sampling, semantic attributes and backend storage are designed deliberately.

---

## Как это работает внутри

Типовой production flow:

```mermaid

flowchart TD

  A[Client request] --> B[Ingress / API Gateway]

  B --> C[Spring Boot service A]

  C --> D[PostgreSQL]

  C --> E[Kafka publish]

  E --> F[Spring Boot consumer B]

  F --> G[External API]



  C --> H[OpenTelemetry SDK or Java Agent]

  F --> H

  H --> I[OTLP exporter]

  I --> J[OpenTelemetry Collector]

  J --> K{Trace backend}

  K --> L[Jaeger]

  K --> M[Grafana Tempo]

  L --> N[Jaeger UI]

  M --> O[Grafana Explore]

```

Упрощённый trace tree:

```mermaid

flowchart TD

  A[Trace: checkout request] --> B[Span: HTTP POST /checkout]

  B --> C[Span: validate cart]

  B --> D[Span: SQL SELECT inventory]

  B --> E[Span: HTTP POST payment-service]

  E --> F[Span: external payment provider]

  B --> G[Span: Kafka publish OrderCreated]

  G --> H[Span: consumer shipping-service]

```

Типовой Collector pipeline:

```yaml

receivers:

  otlp:

    protocols:

      grpc:

        endpoint: 0.0.0.0:4317

      http:

        endpoint: 0.0.0.0:4318



processors:

  memory_limiter:

    check_interval: 1s

    limit_mib: 512

  batch:

    timeout: 5s

    send_batch_size: 1024



exporters:

  otlp/tempo:

    endpoint: tempo:4317

    tls:

      insecure: true

  otlp/jaeger:

    endpoint: jaeger-collector:4317

    tls:

      insecure: true



service:

  pipelines:

    traces:

      receivers: [otlp]

      processors: [memory_limiter, batch]

      exporters: [otlp/tempo, otlp/jaeger]

```

---

## Trace model

| Термин        | Что значит                                 | Senior-нюанс                                                               |
| ------------- | ------------------------------------------ | -------------------------------------------------------------------------- |
| `Trace`       | Полный путь одной операции через систему   | Обычно один user request, job, message flow или business operation         |
| `Span`        | Один участок работы внутри trace           | HTTP handler, DB query, cache call, Kafka publish/consume, internal method |
| `Trace ID`    | ID всей операции                           | Должен попадать в logs и propagate across services                         |
| `Span ID`     | ID конкретного span                        | Нужен для parent-child relationship                                        |
| `Parent span` | Span, который вызвал текущий span          | В async flow parent может быть link, а не прямой child                     |
| `Attributes`  | Key-value metadata на span                 | Нельзя класть PII/secrets; cardinality важна                               |
| `Events`      | Timestamped events внутри span             | Полезно для retries, lock wait, state transitions                          |
| `Status`      | OK/Error/Unset                             | Ошибку надо ставить явно, если instrumentation не делает это автоматически |
| `Links`       | Связь с другим trace/span без parent-child | Полезно для messaging, batch, fan-in/fan-out                               |
| `Baggage`     | User-defined propagated context            | Опасно для PII/cardinality/overhead                                        |

---

## Jaeger vs Tempo

| Критерий              | Jaeger                                                                         | Grafana Tempo                                                                  |
| --------------------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| Основная роль         | Distributed tracing system/backend + UI                                        | Distributed tracing backend для Grafana ecosystem                              |
| Современный input     | OTLP через OpenTelemetry Collector/SDK                                         | OTLP через OTel Collector/SDK, Grafana Alloy/Agent pipelines                   |
| UI                    | Jaeger UI                                                                      | Grafana Explore + TraceQL + linking with logs/metrics                          |
| Storage               | Поддерживает разные backends в зависимости от версии/режима                    | Object storage-oriented architecture, blocks, Parquet/TraceQL capabilities     |
| Сильная сторона       | Простой self-hosted trace analysis, familiar UI, mature tracing concepts       | Cost-efficient scale, Grafana integration, logs/metrics/traces correlation     |
| Где чаще выбирать     | Локальная разработка, learning, teams already using Jaeger UI, focused tracing | Grafana stack, Kubernetes observability platform, high-volume traces           |
| Риск                  | Старые Jaeger clients использовать нельзя для новых проектов                   | Cardinality/search expectations надо понимать, иначе будут плохие queries/cost |
| Senior recommendation | Instrument with OpenTelemetry, not Jaeger client APIs                          | Store/query traces in Tempo if Grafana stack is platform standard              |

> [!tip] Практическая позиция

> В 2026 лучше не спорить “Jaeger SDK или Tempo SDK”. SDK должен быть OpenTelemetry. Jaeger/Tempo — это backend choices behind OTLP/Collector.

---

## Jaeger architecture

Классическая модель Jaeger:

```mermaid

flowchart TD

  A[Instrumented app] --> B[Jaeger Agent legacy or OTLP exporter]

  A --> C[OpenTelemetry Collector]

  C --> D[Jaeger Collector]

  D --> E[Storage backend]

  E --> F[Jaeger Query]

  F --> G[Jaeger UI]

```

Современный подход:

```mermaid

flowchart TD

  A[Java app with OTel agent or SDK] --> B[OTLP gRPC/HTTP]

  B --> C[OpenTelemetry Collector]

  C --> D[Jaeger backend]

  D --> E[Jaeger UI]

```

Что важно:

- не использовать старые Jaeger client libraries в новом коде;

- отправлять traces через OTLP;

- держать instrumentation vendor-neutral;

- централизовать sampling/resource attributes/processors в OTel Collector;

- не класть production secrets/PII в span attributes;

- иметь retention policy и понимать стоимость storage.

---

## Tempo architecture

Tempo часто строится вокруг object storage и Grafana:

```mermaid

flowchart TD

  A[Apps / OTel SDK] --> B[OTLP]

  B --> C[OpenTelemetry Collector or Grafana Alloy]

  C --> D[Tempo Distributor]

  D --> E[Tempo Ingester]

  E --> F[Blocks]

  F --> G[Object Storage S3/GCS/Azure/MinIO]

  G --> H[Tempo Querier]

  H --> I[Grafana Explore]

  I --> J[Loki logs]

  I --> K[Prometheus/Mimir metrics]

```

Ключевая идея Tempo: хранить много traces дешевле, чем heavy full-index tracing backends. Современный Tempo умеет искать traces через TraceQL и генерировать metrics from spans, но архитектурно всё равно требует дисциплины: retention, object storage, ingestion limits, query limits, tenant isolation, sampling.

| Компонент         | Роль                                           |
| ----------------- | ---------------------------------------------- |
| Distributor       | Принимает spans от clients/collectors          |
| Ingester          | Буферизует и пишет trace blocks                |
| Compactor         | Уплотняет/обслуживает blocks и retention       |
| Querier           | Выполняет запросы к traces                     |
| Query frontend    | Управляет query fanout/cache/limits            |
| Metrics generator | Делает RED/service graph/span metrics из spans |
| Object storage    | Долгосрочное хранение trace blocks             |

---

## OpenTelemetry как стандартный слой

OpenTelemetry решает три задачи:

1. Instrumentation — как приложение создаёт spans/metrics/logs.

2. Propagation — как trace context передаётся через HTTP, gRPC, messaging, threads.

3. Export — как telemetry уходит в Collector/backend.

```mermaid

flowchart LR

  A[Application code] --> B[OTel API]

  B --> C[OTel SDK or Java Agent]

  C --> D[Processor]

  D --> E[Exporter OTLP]

  E --> F[OpenTelemetry Collector]

  F --> G[Jaeger / Tempo / Vendor]

```

### Java варианты instrumentation

| Вариант            | Как работает                                                  | Плюсы                                         | Минусы                                           |
| ------------------ | ------------------------------------------------------------- | --------------------------------------------- | ------------------------------------------------ |
| OTel Java Agent    | `-javaagent:opentelemetry-javaagent.jar` auto-instrumentation | Быстро подключить, много библиотек из коробки | Меньше контроля, надо понимать config и overhead |
| Micrometer Tracing | Spring Boot Actuator + bridge to OTel/Brave                   | Нативно для Spring ecosystem                  | Не всё покрывает как agent; версии важны         |
| Manual OTel SDK    | Явно создаёшь spans в коде                                    | Полный контроль, domain spans                 | Можно загрязнить бизнес-код и ошибиться          |
| Hybrid             | Agent + manual spans for business events                      | Практичный production default                 | Нужно следить за дублями и cardinality           |

---

## Context propagation

Без propagation distributed tracing превращается в набор несвязанных spans.

HTTP propagation через W3C Trace Context:

```http

traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01

tracestate: vendor=value

```

Упрощённый смысл `traceparent`:

| Часть       | Значение              |
| ----------- | --------------------- |
| version     | Версия header format  |
| trace-id    | Общий ID trace        |
| parent-id   | Span ID caller-а      |
| trace-flags | Например sampled flag |

Messaging propagation:

```text

Kafka headers:

  traceparent = 00-...

  tracestate = ...

  baggage = tenant_id=...

```

> [!warning] Senior-нюанс

> Для Kafka/RabbitMQ важно не только publish span создать. Нужно inject context в message headers и extract context на consumer side. Иначе producer trace и consumer trace будут разными островами.

---

## Sampling

Tracing every request в high-load системе часто невозможно или слишком дорого.

| Тип sampling         | Где принимается решение        | Плюсы                              | Минусы                                   |
| -------------------- | ------------------------------ | ---------------------------------- | ---------------------------------------- |
| Head sampling        | В начале trace                 | Дёшево, просто                     | Может пропустить ошибки/slow requests    |
| Tail sampling        | После наблюдения trace         | Можно сохранить errors/slow traces | Дороже, нужна буферизация в Collector    |
| Probabilistic        | Случайный процент              | Просто и предсказуемо              | Не гарантирует важные traces             |
| Rate limiting        | N traces/sec                   | Защита backend-а                   | Может потерять rare incidents            |
| Rules-based          | По route/status/tenant/service | Гибко                              | Сложнее поддерживать                     |
| Always sample in dev | Все traces                     | Удобно для debug                   | Нельзя переносить в prod без оценки cost |

Пример tail sampling в Collector:

```yaml

processors:

  tail_sampling:

    decision_wait: 10s

    num_traces: 50000

    expected_new_traces_per_sec: 1000

    policies:

      - name: errors

        type: status_code

        status_code:

          status_codes: [ERROR]

      - name: slow-checkout

        type: latency

        latency:

          threshold_ms: 1000

      - name: probabilistic-baseline

        type: probabilistic

        probabilistic:

          sampling_percentage: 5



service:

  pipelines:

    traces:

      receivers: [otlp]

      processors: [memory_limiter, tail_sampling, batch]

      exporters: [otlp/tempo]

```

> [!danger] Sampling trap

> Если head sampling 1% включён в приложении, tail sampling в Collector уже не увидит 99% traces. Tail sampling имеет смысл, когда Collector получает достаточно исходных spans для принятия решения.

---

## Spring Boot integration

### Вариант 1: OpenTelemetry Java Agent

Dockerfile/runtime command:

```bash

java \

  -javaagent:/otel/opentelemetry-javaagent.jar \

  -Dotel.service.name=orders-api \

  -Dotel.resource.attributes=deployment.environment=prod,service.version=1.4.2 \

  -Dotel.exporter.otlp.endpoint=http://otel-collector:4317 \

  -Dotel.traces.exporter=otlp \

  -jar app.jar

```

Kubernetes env:

```yaml

env:

  - name: OTEL_SERVICE_NAME

    value: orders-api

  - name: OTEL_RESOURCE_ATTRIBUTES

    value: deployment.environment=prod,service.version=1.4.2,k8s.namespace.name=prod

  - name: OTEL_EXPORTER_OTLP_ENDPOINT

    value: http://otel-collector.observability.svc.cluster.local:4317

  - name: OTEL_TRACES_EXPORTER

    value: otlp

  - name: OTEL_METRICS_EXPORTER

    value: none

  - name: OTEL_LOGS_EXPORTER

    value: none

```

### Вариант 2: Spring Boot Actuator + Micrometer Tracing

Typical dependencies:

```xml

<dependency>

  <groupId>org.springframework.boot</groupId>

  <artifactId>spring-boot-starter-actuator</artifactId>

</dependency>

<dependency>

  <groupId>io.micrometer</groupId>

  <artifactId>micrometer-tracing-bridge-otel</artifactId>

</dependency>

<dependency>

  <groupId>io.opentelemetry</groupId>

  <artifactId>opentelemetry-exporter-otlp</artifactId>

</dependency>

```

Example properties:

```yaml

spring:

  application:

    name: orders-api



management:

  tracing:

    sampling:

      probability: 0.1

  otlp:

    tracing:

      endpoint: http://otel-collector:4318/v1/traces

```

> [!note] Версии

> Конкретные property names зависят от Spring Boot версии. Для production обязательно проверяй reference docs своей версии и startup logs: какой exporter включён, какой sampling, какой endpoint, какие resource attributes.

### Manual business span

```java

package demo.orders;



import io.opentelemetry.api.trace.Span;

import io.opentelemetry.api.trace.Tracer;

import io.opentelemetry.context.Scope;

import org.springframework.stereotype.Service;



@Service

class CheckoutService {

    private final Tracer tracer;



    CheckoutService(Tracer tracer) {

        this.tracer = tracer;

    }



    void checkout(String orderId, String tenantId) {

        Span span = tracer.spanBuilder("checkout.create-order")

                .setAttribute("order.id", orderId)

                .setAttribute("tenant.id", tenantId)

                .startSpan();



        try (Scope ignored = span.makeCurrent()) {

            // business logic here

        } catch (Exception ex) {

            span.recordException(ex);

            span.setAttribute("error", true);

            throw ex;

        } finally {

            span.end();

        }

    }

}

```

> [!danger] PII/cardinality warning

> `order.id` и `tenant.id` могут быть useful для debugging, но могут быть high-cardinality или sensitive. Решение зависит от privacy policy, backend limits и query needs. Не добавляй `email`, `phone`, raw JWT, card data, address, personal message.

---

## Logs, metrics, traces correlation

Три сигнала должны связываться:

```mermaid

flowchart TD

  A[Prometheus alert: p95 latency high] --> B[Grafana dashboard]

  B --> C[Exemplar trace id]

  C --> D[Tempo trace]

  D --> E[Logs filtered by trace_id in Loki]

  E --> F[Root cause candidate]

```

Structured log example:

```json

{

  "timestamp": "2026-07-03T15:30:00Z",

  "level": "ERROR",

  "service.name": "orders-api",

  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",

  "span_id": "00f067aa0ba902b7",

  "correlation_id": "req-9d31",

  "message": "Payment provider timeout",

  "exception": "java.net.SocketTimeoutException"

}

```

Loki query by trace ID:

```logql

{service_name="orders-api", namespace="prod"}

| json

| trace_id="4bf92f3577b34da6a3ce929d0e0e4736"

```

Tempo TraceQL examples:

```traceql

{ service.name = "orders-api" && status = error }

```

```traceql

{ resource.service.name = "payment-service" && duration > 1s }

```

> [!warning] Loki label warning

> `trace_id` должен быть полем в JSON log, но обычно не должен быть Loki label. Иначе будет high-cardinality explosion. Ищи по parsed field, а не label.

---

## Local docker-compose demo

### Jaeger all-in-one

```yaml

services:

  jaeger:

    image: jaegertracing/all-in-one:latest

    ports:

      - "16686:16686"

      - "4317:4317"

      - "4318:4318"

    environment:

      - COLLECTOR_OTLP_ENABLED=true

```

App env:

```yaml

environment:

  OTEL_SERVICE_NAME: orders-api

  OTEL_EXPORTER_OTLP_ENDPOINT: http://jaeger:4317

  OTEL_TRACES_EXPORTER: otlp

```

### Tempo + Grafana

```yaml

services:

  tempo:

    image: grafana/tempo:latest

    command: ["-config.file=/etc/tempo.yaml"]

    volumes:

      - ./tempo.yaml:/etc/tempo.yaml

    ports:

      - "3200:3200"

      - "4317:4317"

      - "4318:4318"



  grafana:

    image: grafana/grafana:latest

    ports:

      - "3000:3000"

    environment:

      - GF_SECURITY_ADMIN_PASSWORD=admin

```

Minimal dev Tempo config:

```yaml

server:

  http_listen_port: 3200



distributor:

  receivers:

    otlp:

      protocols:

        grpc:

        http:



storage:

  trace:

    backend: local

    local:

      path: /tmp/tempo/traces



compactor:

  compaction:

    block_retention: 24h

```

> [!danger] Production warning

> Local filesystem backend is for development. Для production Tempo нужен object storage, retention, limits, HA deployment и monitoring самого tracing backend-а.

---

## Kubernetes deployment pattern

OpenTelemetry Collector как gateway в namespace `observability`:

```yaml

apiVersion: v1

kind: ConfigMap

metadata:

  name: otel-collector-config

  namespace: observability

data:

  config.yaml: |

    receivers:

      otlp:

        protocols:

          grpc:

            endpoint: 0.0.0.0:4317

          http:

            endpoint: 0.0.0.0:4318



    processors:

      memory_limiter:

        check_interval: 1s

        limit_mib: 512

      batch:

        timeout: 5s



    exporters:

      otlp/tempo:

        endpoint: tempo.observability.svc.cluster.local:4317

        tls:

          insecure: true



    service:

      pipelines:

        traces:

          receivers: [otlp]

          processors: [memory_limiter, batch]

          exporters: [otlp/tempo]

---

apiVersion: apps/v1

kind: Deployment

metadata:

  name: otel-collector

  namespace: observability

spec:

  replicas: 2

  selector:

    matchLabels:

      app: otel-collector

  template:

    metadata:

      labels:

        app: otel-collector

    spec:

      containers:

        - name: otel-collector

          image: otel/opentelemetry-collector-contrib:latest

          args: ["--config=/etc/otel/config.yaml"]

          ports:

            - containerPort: 4317

            - containerPort: 4318

          volumeMounts:

            - name: config

              mountPath: /etc/otel

      volumes:

        - name: config

          configMap:

            name: otel-collector-config

---

apiVersion: v1

kind: Service

metadata:

  name: otel-collector

  namespace: observability

spec:

  selector:

    app: otel-collector

  ports:

    - name: otlp-grpc

      port: 4317

      targetPort: 4317

    - name: otlp-http

      port: 4318

      targetPort: 4318

```

Application env:

```yaml

env:

  - name: OTEL_EXPORTER_OTLP_ENDPOINT

    value: http://otel-collector.observability.svc.cluster.local:4317

  - name: OTEL_SERVICE_NAME

    value: orders-api

  - name: OTEL_RESOURCE_ATTRIBUTES

    value: deployment.environment=prod,k8s.cluster.name=eu-prod,service.version=1.4.2

```

---

## Debugging flow

Когда “traces не появились”:

```mermaid

flowchart TD

  A[No traces in UI] --> B{App instrumented?}

  B -->|No| C[Add OTel agent/SDK/Micrometer]

  B -->|Yes| D{Exporter endpoint correct?}

  D -->|No| E[Fix OTEL_EXPORTER_OTLP_ENDPOINT]

  D -->|Yes| F{Collector receives spans?}

  F -->|No| G[Check network/DNS/TLS/firewall]

  F -->|Yes| H{Collector exports?}

  H -->|No| I[Check exporter config/backend auth]

  H -->|Yes| J{Backend stores?}

  J -->|No| K[Check Tempo/Jaeger storage/limits]

  J -->|Yes| L{Query filters wrong?}

  L -->|Yes| M[Fix service.name/time range/sampling]

  L -->|No| N[Check sampling and trace context]

```

Commands:

```bash

# Check app env

kubectl exec deploy/orders-api -- printenv | grep OTEL



# Check collector logs

kubectl logs -n observability deploy/otel-collector --tail=200



# Check service DNS from app pod

kubectl exec deploy/orders-api -- nslookup otel-collector.observability.svc.cluster.local



# Check collector service ports

kubectl get svc -n observability otel-collector -o wide

kubectl get endpointslice -n observability -l kubernetes.io/service-name=otel-collector



# Port-forward Jaeger UI

kubectl port-forward -n observability svc/jaeger-query 16686:16686



# Port-forward Grafana/Tempo

kubectl port-forward -n observability svc/grafana 3000:3000

kubectl port-forward -n observability svc/tempo 3200:3200

```

Collector self-check:

```yaml

exporters:

  debug:

    verbosity: detailed



service:

  pipelines:

    traces:

      receivers: [otlp]

      processors: [batch]

      exporters: [debug]

```

If debug exporter prints spans, application → collector path works. If backend still empty, problem is collector → backend/exporter/storage/query.

---

## What to check by symptom

| Symptom                           | Likely cause                                              | Check                                                  |
| --------------------------------- | --------------------------------------------------------- | ------------------------------------------------------ |
| No traces at all                  | Agent/SDK not attached, exporter disabled, endpoint wrong | Startup logs, env vars, collector logs                 |
| Only root spans                   | Missing downstream instrumentation                        | HTTP/gRPC/Kafka client instrumentation                 |
| Separate traces per service       | Context propagation broken                                | `traceparent` headers, Kafka headers, gateways         |
| Missing errors                    | Instrumentation not recording exception/status            | `recordException`, span status, framework config       |
| Too many traces                   | Sampling disabled or too high                             | sampler config, collector ingestion rate               |
| Slow UI queries                   | Huge time range, backend overload, storage issue          | query range, Tempo/Jaeger metrics                      |
| Trace present, logs absent        | Missing trace_id in logs/MDC                              | logging pattern, MDC propagation                       |
| Logs have trace_id, trace missing | Unsampled trace or backend drop                           | sampling, collector dropped spans                      |
| Async spans detached              | Context lost in thread/reactor/message                    | executor propagation, Reactor context, message headers |
| Collector OOM                     | No memory limiter, tail sampling too large, burst traffic | collector memory metrics, queue sizes                  |
| Tempo ingestion errors            | limits, object storage, tenant, auth                      | Tempo logs and metrics                                 |
| Jaeger storage errors             | backend unavailable/full/schema issue                     | Jaeger collector logs, storage health                  |

---

## Production case

Симптом: после релиза `payment-service` p95 latency у `/checkout` вырос с 250 ms до 2.3 s. Prometheus alert сработал, logs показывали только `payment timeout`, но не было понятно, где именно задержка: `orders-api`, network, `payment-service`, external provider или database.

Trace в Tempo показал:

```text

POST /checkout                          2300 ms

  validate cart                           12 ms

  SELECT inventory                        35 ms

  POST payment-service                  2100 ms

    load payment config                 1800 ms

      SELECT payment_rules              1780 ms

    call external provider               210 ms

  publish OrderCreated                    18 ms

```

Что увидели:

- проблема не во внешнем payment provider;

- не в Kafka;

- не в network между services;

- задержка внутри `payment-service` на SQL query `payment_rules`;

- query появилась после релиза и выполнялась на каждый запрос;

- в logs SQL был виден, но без trace correlation это было сложно связать с checkout latency.

Root cause:

- новый код грузил rules из PostgreSQL на каждый checkout;

- не было cache;

- query не использовала нужный composite index;

- tracing был включён только на 10%, но slow trace попал благодаря tail sampling policy;

- trace ID был связан с logs через `trace_id`, поэтому быстро нашли SQL statement и rollout version.

Mitigation:

1. Включили feature flag, который вернул старый payment rules path.

2. Подтвердили падение p95 через metrics.

3. Через trace сравнили old path vs new path.

4. Добавили cache + index в hotfix.

5. Оставили span attribute `payment.rules.source=database/cache`.

6. Добавили alert на slow span для `payment.rules.load`.

Что улучшили:

- tail sampling: always keep error and slow checkout traces;

- mandatory `service.version` resource attribute;

- trace-to-logs linking in Grafana;

- SQL span collection for critical services;

- performance test before release;

- runbook: “high checkout latency investigation”.

---

## Что упускают на Middle, но обязаны знать на Senior

1. Jaeger/Tempo — это backend choice, а не instrumentation strategy. Instrumentation should be OpenTelemetry-first.

2. Context propagation важнее UI. Без `traceparent` через HTTP/gRPC/Kafka получишь красивые, но несвязанные traces.

3. Sampling — architecture decision. Head sampling дешёвый, но теряет rare errors; tail sampling точнее, но требует Collector capacity.

4. Trace attributes могут стать security/cost проблемой. Нельзя класть secrets, JWT, PII, raw payloads, unbounded high-cardinality fields.

5. Tracing не заменяет metrics. Alert по каждому trace — плохая идея; alerts строятся по SLO/metrics, trace нужен для investigation.

6. Trace-log correlation требует logging discipline. `trace_id` и `span_id` должны попадать в structured logs через MDC/context.

7. Async boundaries ломают trace чаще всего. Thread pools, Reactor, `@Async`, Kafka, schedulers, batch jobs требуют отдельного внимания.

8. Collector — production component. Его надо sizing-ить, мониторить, защищать memory_limiter/batch/queues/retries и limits.

9. Tempo требует object storage strategy. Local storage — dev only; production требует S3/GCS/Azure/MinIO, retention, compaction, query limits.

10. Jaeger clients не надо использовать в новом коде. Новые проекты должны идти через OpenTelemetry SDK/agent and OTLP.

---

## Типичные ошибки и антипаттерны

### 1. Завязать код на Jaeger SDK

Плохо:

```java

// Legacy-style thinking: business code depends on backend-specific tracer

// Do not build new systems around retired Jaeger client APIs.

```

Почему ломается: backend migration становится code migration. Переход на Tempo/vendor/OTLP требует переписывать instrumentation.

Лучше: OpenTelemetry API/SDK or Java Agent.

---

### 2. Включить 100% tracing в high-load prod без оценки cost

Плохо:

```yaml

management:

  tracing:

    sampling:

      probability: 1.0

```

Почему ломается: ingestion spike, backend cost, Collector CPU/memory pressure, query slowdown.

Лучше: baseline sampling + tail sampling for errors/slow traces.

---

### 3. Потерять context в Kafka

Плохо:

```java

kafkaTemplate.send("orders", orderId, event);

```

Если instrumentation не inject/extract headers, consumer trace будет отдельным.

Лучше: проверить headers:

```bash

traceparent: 00-...

tracestate: ...

```

И включить Kafka instrumentation или manual propagation.

---

### 4. Использовать `trace_id` как Loki label

Плохо:

```yaml

labels:

  trace_id: "{{ .trace_id }}"

```

Почему ломается: каждый trace создаёт новый label value. Loki cardinality explode.

Лучше: хранить `trace_id` в JSON log field и искать через parsing.

---

### 5. Не добавлять `service.version`

Плохо: trace показывает `orders-api`, но непонятно, какой релиз создал regression.

Лучше:

```bash

OTEL_RESOURCE_ATTRIBUTES=service.version=1.4.2,deployment.environment=prod

```

---

### 6. Писать слишком много manual spans

Плохо:

```java

for (OrderLine line : lines) {

    tracer.spanBuilder("process-line").startSpan().end();

}

```

Почему ломается: span explosion, overhead, unreadable traces.

Лучше: один aggregate span + attributes/events/counts.

---

### 7. Класть PII в span attributes

Плохо:

```java

span.setAttribute("user.email", user.getEmail());

span.setAttribute("jwt", token);

```

Лучше:

```java

span.setAttribute("user.type", user.getType());

span.setAttribute("tenant.tier", tenant.getTier());

```

И то только если policy разрешает.

---

### 8. Не мониторить Collector

Плохо: считать Collector “просто прокси”.

Почему ломается: Collector может дропать spans из-за memory pressure, exporter failures, queue overflow, backend unavailable.

Лучше: dashboard/alerts на receiver accepted/refused spans, exporter send failed, queue length, memory, CPU, dropped spans.

---

## Практика руками

1. Подними `jaegertracing/all-in-one` через Docker Compose и отправь туда traces из Spring Boot через OTel Java Agent. Проверяемый результат: в Jaeger UI виден service name и HTTP spans.

2. Подними Tempo + Grafana и добавь Tempo datasource. Проверяемый результат: trace находится в Grafana Explore по trace ID.

3. Добавь `trace_id` и `span_id` в JSON logs. Проверяемый результат: из trace можно перейти к logs, а из log line — к trace.

4. Сделай два Spring Boot сервиса: `orders-api` вызывает `payment-api`. Проверяемый результат: в trace есть parent-child relationship через HTTP.

5. Добавь Kafka между сервисами. Проверяемый результат: producer и consumer связаны trace context через message headers.

6. Создай artificial latency в `payment-api` и найди slow span через Jaeger/Tempo.

7. Настрой head sampling 10% и проверь, что часть requests не попадает в backend.

8. Настрой tail sampling в Collector для errors и slow requests. Проверяемый результат: error traces сохраняются даже при низком baseline sampling.

9. Добавь `service.version` и сделай два релиза. Проверяемый результат: traces можно фильтровать по version.

10. Специально сломай OTLP endpoint. Проверяемый результат: в app/collector logs видно exporter error, а traces не появляются в backend.

---

## Interview questions

1. Что такое distributed tracing и зачем оно нужно?

2. Чем trace отличается от span?

3. Что такое Trace ID и Span ID?

4. Чем Jaeger отличается от Grafana Tempo?

5. Почему современные проекты лучше instrument through OpenTelemetry?

6. Что такое OTLP?

7. Зачем нужен OpenTelemetry Collector?

8. Что такое context propagation?

9. Что такое W3C Trace Context?

10. Как trace context передаётся через Kafka?

11. Чем head sampling отличается от tail sampling?

12. Почему 100% tracing может быть проблемой?

13. Как связать traces с logs?

14. Почему `trace_id` не стоит делать Loki label?

15. Какие span attributes опасны?

16. Как найти latency bottleneck по trace?

17. Как дебажить “traces не появились в UI”?

18. Как instrument Spring Boot service?

19. Когда использовать Java Agent, а когда manual spans?

20. Почему tracing не заменяет metrics?

---

## 50 follow-up questions

1. Что такое span context?

2. Что такое parent span?

3. Что такое root span?

4. Что такое span link?

5. Когда span link лучше parent-child relationship?

6. Что такое baggage?

7. Почему baggage опасен?

8. Что такое `traceparent` header?

9. Что такое `tracestate` header?

10. Что значит sampled flag?

11. Как gateway может сломать propagation?

12. Как service mesh влияет на tracing?

13. Как Envoy/Istio создаёт spans?

14. Что такое semantic conventions?

15. Почему service name должен быть стабильным?

16. Почему важен `deployment.environment`?

17. Почему важен `service.version`?

18. Как trace помогает при canary release?

19. Как trace помогает при incident response?

20. Как trace помогает найти N+1 query?

21. Как trace помогает найти slow external dependency?

22. Почему DB spans могут быть sensitive?

23. Нужно ли писать SQL statement в span?

24. Как ограничить SQL attribute length?

25. Что такое head sampling?

26. Что такое tail sampling?

27. Почему tail sampling требует memory?

28. Что будет, если app уже head-sampled traces before Collector?

29. Как сохранить все error traces?

30. Как сохранить slow traces?

31. Как sampling влияет на metrics from spans?

32. Что такое exemplars?

33. Как Prometheus exemplar связан с trace ID?

34. Как Grafana связывает metric → trace → logs?

35. Чем Jaeger UI удобен?

36. Чем Grafana Tempo удобен?

37. Почему Tempo использует object storage?

38. Почему local storage Tempo не production default?

39. Что мониторить у Tempo?

40. Что мониторить у Jaeger?

41. Что мониторить у OpenTelemetry Collector?

42. Что делать при Collector OOM?

43. Что делать при exporter queue overflow?

44. Как защитить tracing backend от burst?

45. Как обрабатывать multi-tenant tracing?

46. Как не утечь PII в traces?

47. Как tracing работает с Reactor/WebFlux?

48. Как tracing работает с `@Async`?

49. Как tracing работает с scheduled jobs?

50. Как объяснить полный путь span от Spring controller до Tempo/Jaeger UI?

---

## Senior answer (30-60 секунд на собесе)

Jaeger и Tempo — это distributed tracing backends. В современном production я бы не привязывал приложение к Jaeger-specific SDK, а instrument-ил бы Java/Spring services через OpenTelemetry: Java Agent, Micrometer Tracing или manual OpenTelemetry API для domain spans. Данные отправлял бы через OTLP в OpenTelemetry Collector, где можно делать batching, memory limiting, enrichment, sampling и export в Jaeger, Tempo или vendor backend.

Jaeger удобен как mature tracing UI/backend, Tempo особенно силён в Grafana ecosystem и при больших объёмах traces за счёт object-storage-oriented подхода и связки с Loki/Prometheus/Grafana. Главные production-нюансы — context propagation через HTTP/gRPC/Kafka, sampling strategy, trace-log correlation, protection from PII/high-cardinality attributes, monitoring Collector/backend and making sure traces are used for investigation, while alerts are still based on SLO metrics.

---

## Шпаргалка на 30 секунд

- Trace = весь путь запроса; span = один шаг.

- Trace ID должен попадать в logs и propagate across services.

- Jaeger/Tempo — backend; instrumentation лучше делать через OpenTelemetry.

- OTLP → OpenTelemetry Collector → Jaeger/Tempo/vendor backend.

- Context propagation через `traceparent`/`tracestate`, Kafka headers, gRPC metadata.

- Head sampling дешёвый, но теряет rare errors; tail sampling умнее, но дороже.

- Tempo хорош с Grafana/Loki/Prometheus и object storage.

- Jaeger хорош для понятного trace UI и self-hosted tracing workflows.

- Не класть PII/secrets/high-cardinality мусор в span attributes.

- Tracing помогает расследовать incident, но alerts строятся по metrics/SLO.

---

## Что почитать дальше

1. [Jaeger Documentation](https://www.jaegertracing.io/docs/) — официальный reference по Jaeger, версиям, deployment и архитектуре.

2. [Jaeger SDK Migration](https://www.jaegertracing.io/sdk-migration/) — важная страница: Jaeger clients retired, новые проекты должны использовать OpenTelemetry SDKs.

3. [Grafana Tempo Documentation](https://grafana.com/docs/tempo/latest/) — официальный reference по Tempo, TraceQL, deployment, storage и Grafana integration.

4. [Grafana Tempo Architecture](https://grafana.com/docs/tempo/latest/introduction/architecture/) — как устроены distributor, ingester, querier, object storage и search.

5. [Grafana Tempo Object Storage](https://grafana.com/docs/tempo/latest/reference-tempo-architecture/object-storage/) — почему object storage является production backend для Tempo.

6. [OpenTelemetry Docs](https://opentelemetry.io/docs/) — общий reference по OTel concepts, SDKs, Collector и semantic conventions.

7. [OpenTelemetry Context Propagation](https://opentelemetry.io/docs/concepts/context-propagation/) — must-read для понимания distributed tracing across process/network boundaries.

8. [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/) — vendor-neutral receiver/processor/exporter pipeline.

9. [Spring Boot Tracing Docs](https://docs.spring.io/spring-boot/reference/actuator/tracing.html) — Spring Boot Actuator + Micrometer Tracing.

10. [W3C Trace Context](https://www.w3.org/TR/trace-context/) — стандарт `traceparent`/`tracestate` для propagation.

11. [OpenTelemetry Java Instrumentation](https://opentelemetry.io/docs/zero-code/java/agent/) — OTel Java Agent для auto-instrumentation.

12. [Grafana — TraceQL](https://grafana.com/docs/tempo/latest/traceql/) — query language для поиска traces в Tempo.

13. YouTube-направление: `OpenTelemetry Collector Jaeger Tempo Spring Boot demo` — практический flow app → collector → backend.

14. YouTube-направление: `Grafana Tempo Loki Prometheus traces logs metrics correlation` — связка observability signals.

---

## Недостающие смежные темы

- [[12_Observability_Production/OpenTelemetry|OpenTelemetry]] — отдельная глубокая заметка по OTel API/SDK/Collector/semantic conventions.

- [[12_Observability_Production/Correlation ID Trace ID|Correlation ID Trace ID]] — связь request/correlation/trace/span IDs и MDC.

- [[12_Observability_Production/ELK Loki|ELK Loki]] — logs correlation and high-cardinality pitfalls.

- [[12_Observability_Production/Prometheus Grafana|Prometheus Grafana Alerting]] — metrics/SLO alerts, exemplars and dashboards.

- [[12_Observability_Production/Prometheus Grafana|Spring Boot Actuator Metrics]] — actuator endpoints, Micrometer, tracing config.

- [[11_Docker_Kubernetes_DevOps/Kubernetes Debugging|Kubernetes Debugging]] — debugging app/collector/backend path in cluster.

- [[12_Observability_Production/Incident Response|Incident Response]] — tracing workflow during outage.

- Kafka Observability — trace context propagation through messaging.

- Service Mesh Observability — Envoy/Istio traces, telemetry and propagation.
