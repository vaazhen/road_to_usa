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

  - "[[12_Observability_Production/Logs Metrics Traces|Logs Metrics Traces]]"

  - "[[12_Observability_Production/Correlation ID Trace ID|Correlation ID Trace ID]]"

  - "[[12_Observability_Production/Jaeger Tempo|Jaeger Tempo]]"

  - "[[12_Observability_Production/ELK Loki|ELK Loki]]"

  - "[[12_Observability_Production/Prometheus Grafana|Prometheus Grafana]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Master Map|Kubernetes Master Map]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Debugging|Kubernetes Debugging]]"

  - "Spring Boot Actuator"

  - "[[12_Observability_Production/Incident Response|Incident Response]]"

---

# OpenTelemetry

## TL;DR

`OpenTelemetry` / `OTel` — vendor-neutral observability framework для генерации, сбора, обработки и экспорта telemetry data: `traces`, `metrics`, `logs`, а также context propagation между сервисами.

Главная идея: приложение не должно быть жёстко привязано к Jaeger, Tempo, Datadog, New Relic, Elastic или другому backend. Приложение пишет telemetry через стандартные API/SDK/auto-instrumentation, отправляет её по `OTLP`, а дальше Collector маршрутизирует данные в нужные backends.

На Senior-уровне важно понимать не только “подключить agent”, а весь pipeline: instrumentation → SDK → context propagation → exporters → OpenTelemetry Collector → processors → sampling → backend → dashboards/alerts/incidents. И отдельно понимать, что плохая телеметрия может положить production: high-cardinality attributes, excessive spans, PII leaks, tail sampling без capacity, Collector без memory limiter, неправильный `service.name`, broken trace propagation.

Production-правило: OpenTelemetry надо внедрять как platform standard: единые resource attributes, единый propagation format, единый Collector gateway, sampling policy, redaction policy, dashboards, SLO alerts и runbooks. Иначе получится не observability, а дорогой поток случайных JSON-ов.

---

## Mental model

Представь аэропорт.

Каждый пассажир — это request. У него есть маршрут, пересадки, багаж, посадочные талоны, задержки и контрольные точки.

`trace` — полный маршрут пассажира от входа в аэропорт до выхода в другом городе.

`span` — один участок маршрута: регистрация, контроль безопасности, посадка, перелёт, получение багажа.

`trace_id` — единый номер путешествия.

`span_id` — номер конкретного этапа.

`context propagation` — передача посадочного талона между зонами аэропорта. Если талон потеряли, следующий участок уже не связан с предыдущим.

`baggage` — дополнительные пометки, которые путешествуют вместе с пассажиром: tenant, region, experiment. Но если туда положить слишком много или PII, это станет проблемой.

`metrics` — агрегированные показатели аэропорта: сколько пассажиров в минуту, среднее время досмотра, процент задержек.

`logs` — конкретные записи: “рейс задержан”, “багаж не найден”, “ошибка оплаты”.

`Collector` — диспетчерский центр. Он принимает данные от терминалов, фильтрует, нормализует, батчит, режет чувствительные данные и отправляет в разные системы анализа.

Где метафора ломается как реальный production:

- если каждый сотрудник пишет свои названия зон, карта маршрутов становится нечитаемой — нужны semantic conventions;

- если каждый passenger получает новый номер на каждой пересадке, trace разваливается — нужен propagation;

- если записывать каждый микрошаг каждого пассажира, storage и backend взорвутся — нужен sampling;

- если в baggage положить паспортные данные, это security incident — нужен redaction и PII policy;

- если dispatcher падает, можно потерять telemetry, но нельзя останавливать бизнес-сервис ради observability.

> [!warning] Senior-формулировка

> OpenTelemetry — это не backend для хранения логов или трейсов. Это стандарт и runtime-пайплайн для создания, корреляции, обработки и экспорта telemetry. Jaeger, Tempo, Prometheus, Loki, Elastic, Datadog и другие — это downstream backends.

---

## Как это работает внутри

Упрощённый pipeline:

```mermaid

flowchart TD

  A[Application code] --> B[Auto instrumentation]

  A --> C[Manual instrumentation]

  B --> D[OpenTelemetry SDK]

  C --> D

  D --> E[OTLP exporter]

  E --> F[OpenTelemetry Collector]

  F --> G[Receivers]

  G --> H[Processors]

  H --> I[Exporters]

  I --> J[Tempo or Jaeger for traces]

  I --> K[Prometheus or Mimir for metrics]

  I --> L[Loki or ELK for logs]

  I --> M[Commercial backend]

```

> [!note] Версия и scope

> Заметка ориентирована на актуальную модель 2026 года: OpenTelemetry как vendor-neutral observability standard, OTLP как основной transport, OpenTelemetry Collector как gateway/agent layer, Java agent / Spring Boot starter / Micrometer integration для Java backend и Kubernetes Operator/Helm для платформенного внедрения.

---

## Core concepts

| Концепт           | Что означает                                    | Senior-нюанс                                              |
| ----------------- | ----------------------------------------------- | --------------------------------------------------------- |
| `Trace`           | Полный путь request/workflow через систему      | Нужен для distributed debugging и latency breakdown       |
| `Span`            | Одна операция внутри trace                      | Должен иметь нормальное имя, duration, status, attributes |
| `Metric`          | Агрегированное числовое измерение               | Нужна для alerting/SLO, но опасна cardinality             |
| `Log`             | Дискретное событие/запись                       | Должен содержать correlation fields                       |
| `Context`         | Runtime-контекст текущей операции               | Передаётся между threads/process/services                 |
| `Propagation`     | Передача context через HTTP/Kafka/gRPC/etc.     | Без неё distributed trace разваливается                   |
| `Baggage`         | Key-value данные, которые идут вместе с context | Не класть PII и high-cardinality мусор                    |
| `Resource`        | Описание источника telemetry                    | `service.name`, namespace, environment, pod, node         |
| `Instrumentation` | Код/agent, создающий telemetry                  | Auto + manual должны дополнять друг друга                 |
| `Collector`       | Vendor-neutral receive/process/export pipeline  | Нужны memory limits, batching, retry, redaction           |
| `OTLP`            | OpenTelemetry Protocol                          | Основной стандартный способ отправки telemetry            |

---

## API vs SDK vs Instrumentation vs Collector

| Часть                  | Где живёт               | Что делает                                         | Что важно                                                  |
| ---------------------- | ----------------------- | -------------------------------------------------- | ---------------------------------------------------------- |
| API                    | В приложении/библиотеке | Даёт интерфейсы для записи spans/metrics/logs      | Библиотеки должны зависеть от API, а не от vendor SDK      |
| SDK                    | В приложении/runtime    | Реальная реализация обработки и экспорта telemetry | Sampler, processors, exporters, resources                  |
| Auto-instrumentation   | Agent/starter/operator  | Автоматически оборачивает HTTP, JDBC, Kafka, etc.  | Быстрый старт, но не знает бизнес-смысла                   |
| Manual instrumentation | Твой код                | Добавляет бизнес-spans/attributes/events           | Нужна для use cases, domain events, hard debugging         |
| Collector              | Sidecar/agent/gateway   | Receives/processes/exports telemetry               | Центральная policy: batching, redaction, routing, sampling |

Главный design rule:

```text

Libraries should use OpenTelemetry API.

Applications configure SDK.

Platform teams operate Collector.

Backends store and query telemetry.

```

---

## Signals

```mermaid

mindmap

  root((OpenTelemetry Signals))

    Traces

      Trace

      Span

      Span events

      Span links

      Status

      Attributes

    Metrics

      Counter

      UpDownCounter

      Histogram

      Gauge

      Exemplars

    Logs

      Log record

      Severity

      Body

      Attributes

      Trace correlation

    Context

      Trace context

      Baggage

      Propagation

```

| Signal  | Лучший для                                      | Плохой для                                |
| ------- | ----------------------------------------------- | ----------------------------------------- |
| Traces  | Debug latency, distributed path, dependency map | Long-term alerting вместо metrics         |
| Metrics | SLO, alerting, trends, capacity                 | Root cause одного request                 |
| Logs    | Детали ошибок, audit, business events           | High-volume numeric trends                |
| Baggage | Небольшой контекст между сервисами              | PII, request_id, user_id, огромные values |

---

## Trace model

```mermaid

sequenceDiagram

  participant Client

  participant API as orders-api

  participant DB as PostgreSQL

  participant Kafka

  participant Worker as payment-worker



  Client->>API: POST /orders traceparent=...

  API->>API: span create_order

  API->>DB: span db.insert order

  API->>Kafka: span kafka.produce order-created

  Kafka->>Worker: trace context in headers

  Worker->>Worker: span process_payment

```

Trace состоит из spans. Каждый span обычно содержит:

- `trace_id`;

- `span_id`;

- `parent_span_id`;

- `name`;

- `kind`: server/client/producer/consumer/internal;

- `start_time`, `end_time`, `duration`;

- `status`;

- `attributes`;

- events;

- links.

Пример нормальных span names:

```text

HTTP GET /api/orders/{id}

POST /orders

OrderService.createOrder

PostgreSQL INSERT orders

Kafka publish order-created

Kafka consume payment-requested

```

Плохие span names:

```text

GET /api/orders/123456

process

call

method

SELECT * FROM orders WHERE id = 123456

```

Почему плохо:

- URL с конкретным ID создаёт high cardinality;

- `process` ничего не объясняет;

- SQL с values может раскрыть PII и взорвать cardinality;

- business смысл не виден.

---

## Context propagation

Context propagation — механизм, который связывает spans across process/network boundaries.

Для HTTP обычно используются W3C headers:

```http

traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01

tracestate: vendor-specific-state

baggage: tenant.id=acme,experiment.checkout=v2

```

Упрощённая схема:

```mermaid

flowchart LR

  A[Client] -->|traceparent| B[API Gateway]

  B -->|same trace_id new span_id| C[orders-api]

  C -->|HTTP headers| D[inventory-api]

  C -->|Kafka headers| E[order-events]

  E -->|Kafka headers| F[payment-worker]

```

Что ломает propagation:

- custom HTTP client без instrumentation;

- manual thread creation без context wrapping;

- `CompletableFuture`/Executor без propagation;

- Kafka producer/consumer без header propagation;

- gRPC interceptor не подключён;

- gateway/proxy удаляет headers;

- разные propagation formats между сервисами;

- async queue intentionally creates new root trace без links.

> [!tip] Interview phrase

> Trace context propagation is what turns local spans into a distributed trace. Without propagation, every service can still emit spans, but the backend will show many disconnected traces instead of one request path.

---

## Baggage

`Baggage` — key-value context, который может распространяться между сервисами вместе с trace context.

Можно:

```text

tenant.id=acme

region=eu-west-1

experiment.checkout=v2

```

Нельзя:

```text

email=max@example.com

jwt=eyJhbGciOi...

credit_card=4111111111111111

user_full_name=...

large_json={...}

```

| Что класть                    | Что не класть                     |
| ----------------------------- | --------------------------------- |
| Low-cardinality tenant tier   | JWT/token/session                 |
| Region/environment            | Password/API key                  |
| Experiment variant            | Email/full name/phone             |
| Small routing hints           | Large objects                     |
| Debug flag with strict policy | High-cardinality request/user IDs |

Senior-нюанс: baggage автоматически путешествует дальше. Ошибка в baggage — это не только observability bug, а потенциальная security/privacy проблема.

---

## Resource attributes

Resource attributes описывают источник telemetry.

Минимальный production baseline:

```text

service.name=orders-api

service.namespace=commerce

service.version=1.42.0

deployment.environment.name=production

cloud.provider=aws

cloud.region=eu-central-1

k8s.namespace.name=prod

k8s.pod.name=orders-api-7c9d7f4f8f-xq2kp

k8s.container.name=orders-api

```

Почему `service.name` критичен:

- без него backend покажет `unknown_service`;

- service map будет мусором;

- alerts и dashboards сложно строить;

- multi-service trace становится нечитаемым.

> [!danger] Частая ошибка

> Команда включает Java agent, но не задаёт `OTEL_SERVICE_NAME` или `otel.service.name`. В итоге все сервисы превращаются в `unknown_service:java` или похожий мусор.

---

## Semantic conventions

Semantic conventions — стандартные имена attributes, metrics, span names и units.

Примеры:

```text

http.request.method=GET

url.path=/api/orders/{id}

http.response.status_code=200

server.address=orders.example.com

db.system.name=postgresql

db.namespace=orders

messaging.system=kafka

messaging.destination.name=order-events

service.name=orders-api

```

Зачем:

- одинаковые dashboards across services;

- переносимость между backends;

- меньше кастомного glue code;

- лучше auto-instrumentation;

- проще onboarding.

Что не надо делать:

```text

method=GET

httpMethod=GET

http_method_name=GET

status=200

my_company_db=postgres

```

Если каждый сервис придумывает свой vocabulary, observability перестаёт быть системной.

---

## Instrumentation options for Java/Spring

```mermaid

flowchart TD

  A[Java Spring Boot app] --> B{Instrumentation option}

  B --> C[Java agent]

  B --> D[OpenTelemetry Spring Boot Starter]

  B --> E[Spring Boot Micrometer Tracing + OTLP]

  B --> F[Manual OpenTelemetry API]

  C --> G[Fast zero-code coverage]

  D --> H[Spring-native app-level integration]

  E --> I[Spring official Micrometer model]

  F --> J[Business-specific telemetry]

```

| Подход                                  | Плюсы                                                | Минусы                                             | Когда выбирать                                   |
| --------------------------------------- | ---------------------------------------------------- | -------------------------------------------------- | ------------------------------------------------ |
| Java agent                              | Быстро, zero-code, много auto instrumentation        | Magic, version/config complexity, startup overhead | Большой legacy fleet, быстрый rollout            |
| OTel Spring Boot Starter                | Хорошая app-level integration, native-image friendly | Нужно dependency/config management                 | Новые Spring apps, controlled instrumentation    |
| Spring Boot + Micrometer Tracing + OTLP | Нативно для Spring ecosystem                         | Не весь OTel surface напрямую                      | Spring-first команды                             |
| Manual OTel API                         | Максимальный контроль, business spans                | Можно создать шум/overhead                         | Critical business flows, missing instrumentation |

Production-подход обычно гибридный:

```text

Auto-instrumentation for framework edges.

Manual instrumentation for business-critical operations.

Collector for platform policy.

```

---

## Java agent

Zero-code Java instrumentation использует `javaagent`.

Пример запуска:

```bash

java \

  -javaagent:/otel/opentelemetry-javaagent.jar \

  -Dotel.service.name=orders-api \

  -Dotel.resource.attributes=service.namespace=commerce,deployment.environment.name=production \

  -Dotel.exporter.otlp.endpoint=http://otel-collector:4318 \

  -Dotel.traces.exporter=otlp \

  -Dotel.metrics.exporter=otlp \

  -Dotel.logs.exporter=none \

  -jar app.jar

```

Через env vars:

```bash

export JAVA_TOOL_OPTIONS="-javaagent:/otel/opentelemetry-javaagent.jar"

export OTEL_SERVICE_NAME="orders-api"

export OTEL_RESOURCE_ATTRIBUTES="service.namespace=commerce,deployment.environment.name=production"

export OTEL_EXPORTER_OTLP_ENDPOINT="http://otel-collector:4318"

export OTEL_TRACES_EXPORTER="otlp"

export OTEL_METRICS_EXPORTER="otlp"

export OTEL_LOGS_EXPORTER="none"

```

Kubernetes Deployment fragment:

```yaml

apiVersion: apps/v1

kind: Deployment

metadata:

  name: orders-api

spec:

  replicas: 3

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

          image: registry.example.com/orders-api:1.42.0

          env:

            - name: JAVA_TOOL_OPTIONS

              value: "-javaagent:/otel/opentelemetry-javaagent.jar"

            - name: OTEL_SERVICE_NAME

              value: "orders-api"

            - name: OTEL_RESOURCE_ATTRIBUTES

              value: "service.namespace=commerce,deployment.environment.name=production"

            - name: OTEL_EXPORTER_OTLP_ENDPOINT

              value: "http://otel-collector.observability.svc:4318"

            - name: OTEL_TRACES_EXPORTER

              value: "otlp"

            - name: OTEL_METRICS_EXPORTER

              value: "otlp"

```

> [!warning] Senior-нюанс

> Java agent удобен, но это runtime dependency. Его версию, config, rollout, rollback и compatibility с JVM/framework versions надо управлять так же дисциплинированно, как production library.

---

## Spring Boot + Micrometer + OTLP

Для Spring Boot observability часто строится через Micrometer Observation/Tracing. Spring Boot может экспортировать traces через OTLP при наличии нужных dependencies/config.

Пример `application.yaml`:

```yaml

spring:

  application:

    name: orders-api



management:

  observations:

    key-values:

      application: ${spring.application.name}

  tracing:

    sampling:

      probability: 0.1

  otlp:

    tracing:

      endpoint: http://otel-collector.observability.svc:4318/v1/traces

  endpoints:

    web:

      exposure:

        include: health,info,prometheus

```

Пример Maven dependencies для Spring-first подхода:

```xml

<dependencies>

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



  <dependency>

    <groupId>io.micrometer</groupId>

    <artifactId>micrometer-registry-prometheus</artifactId>

  </dependency>

</dependencies>

```

Пример добавить custom observation вокруг бизнес-операции через Micrometer:

```java

package demo.orders;



import io.micrometer.observation.Observation;

import io.micrometer.observation.ObservationRegistry;

import org.springframework.stereotype.Service;



@Service

class OrderApplicationService {



    private final ObservationRegistry observationRegistry;

    private final OrderRepository orderRepository;



    OrderApplicationService(ObservationRegistry observationRegistry,

                            OrderRepository orderRepository) {

        this.observationRegistry = observationRegistry;

        this.orderRepository = orderRepository;

    }



    OrderId createOrder(CreateOrderCommand command) {

        return Observation.createNotStarted("order.create", observationRegistry)

                .lowCardinalityKeyValue("order.channel", command.channel())

                .observe(() -> orderRepository.save(command.toOrder()).id());

    }

}

```

Правило: `lowCardinalityKeyValue` — для labels/tags, которые не взорвут cardinality. `order.id`, `user.id`, `email` туда класть нельзя.

---

## Manual OpenTelemetry API

Manual instrumentation нужна, когда auto-instrumentation не понимает бизнес-смысл.

Пример:

```java

package demo.orders;



import io.opentelemetry.api.GlobalOpenTelemetry;

import io.opentelemetry.api.trace.Span;

import io.opentelemetry.api.trace.StatusCode;

import io.opentelemetry.api.trace.Tracer;

import io.opentelemetry.context.Scope;



final class OrderTracingExample {



    private static final Tracer TRACER = GlobalOpenTelemetry

            .getTracer("commerce.orders", "1.0.0");



    void reserveInventory(String sku, int quantity) {

        Span span = TRACER.spanBuilder("inventory.reserve")

                .setAttribute("inventory.sku.category", categoryOf(sku))

                .setAttribute("inventory.quantity", quantity)

                .startSpan();



        try (Scope ignored = span.makeCurrent()) {

            // call inventory service

        } catch (Exception ex) {

            span.recordException(ex);

            span.setStatus(StatusCode.ERROR, ex.getMessage());

            throw ex;

        } finally {

            span.end();

        }

    }



    private String categoryOf(String sku) {

        return sku.length() > 3 ? sku.substring(0, 3) : "unknown";

    }

}

```

Что хорошо:

- span имеет domain name `inventory.reserve`;

- errors записываются в span;

- scope закрывается;

- span.end() в finally.

Что опасно:

- класть `sku` целиком, если он high-cardinality;

- писать PII в attributes;

- не закрыть span;

- делать span на каждый мелкий private method;

- использовать manual spans вместо нормальных logs/metrics.

---

## OpenTelemetry Collector

Collector — центральная часть production OTel.

```mermaid

flowchart LR

  A[App SDKs / Agents] --> B[Receiver: OTLP]

  B --> C[Processor: memory_limiter]

  C --> D[Processor: resource]

  D --> E[Processor: attributes/redaction]

  E --> F[Processor: batch]

  F --> G[Exporter: Tempo]

  F --> H[Exporter: Prometheus/Mimir]

  F --> I[Exporter: Loki/Elastic]

```

Collector config состоит из:

- `receivers` — откуда принимать telemetry;

- `processors` — что сделать с telemetry;

- `exporters` — куда отправить;

- `service.pipelines` — какие компоненты соединить для traces/metrics/logs.

Минимальный пример:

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

    check_interval: 5s

    limit_mib: 512

    spike_limit_mib: 128

  batch:

    timeout: 5s

    send_batch_size: 8192



exporters:

  otlp/tempo:

    endpoint: tempo.observability.svc:4317

    tls:

      insecure: true

  prometheus:

    endpoint: 0.0.0.0:8889

  debug:

    verbosity: basic



service:

  pipelines:

    traces:

      receivers: [otlp]

      processors: [memory_limiter, batch]

      exporters: [otlp/tempo]

    metrics:

      receivers: [otlp]

      processors: [memory_limiter, batch]

      exporters: [prometheus]

```

> [!warning] Production baseline

> Collector без `memory_limiter` и `batch` — плохой default. При spike он может начать OOMKilled или давить downstream backend мелкими запросами.

---

## Collector deployment patterns

| Pattern           | Как работает                          | Плюсы                                        | Минусы                                       |
| ----------------- | ------------------------------------- | -------------------------------------------- | -------------------------------------------- |
| Agent / DaemonSet | Collector на каждой node              | Близко к workloads, удобно для node/K8s data | Больше экземпляров, config rollout по node   |
| Sidecar           | Collector рядом с app Pod             | Isolation per service                        | Дорого, много duplication                    |
| Gateway           | Central collector Deployment          | Central policy/routing/sampling              | Нужно масштабировать, HA, queue/backpressure |
| Agent + Gateway   | Local collection + central processing | Лучший enterprise pattern                    | Сложнее архитектура                          |

Типичная Kubernetes схема:

```mermaid

flowchart TD

  A[orders-api Pod] --> B[OTel SDK/Agent]

  B --> C[OTel Collector Gateway Service]

  D[payment-api Pod] --> C

  E[inventory-api Pod] --> C

  C --> F[Tempo]

  C --> G[Prometheus/Mimir]

  C --> H[Loki/Elastic]

```

Для больших платформ часто делают:

```text

Application SDK -> local/agent collector -> gateway collector -> backend

```

Почему:

- local layer собирает и обогащает telemetry;

- gateway layer делает routing, sampling, redaction, vendor export;

- backend слой можно менять без изменения приложений.

---

## Kubernetes Operator auto-instrumentation

OpenTelemetry Operator может управлять Collector-ами и inject auto-instrumentation libraries в workloads.

Пример `Instrumentation`:

```yaml

apiVersion: opentelemetry.io/v1alpha1

kind: Instrumentation

metadata:

  name: java-instrumentation

  namespace: observability

spec:

  exporter:

    endpoint: http://otel-collector.observability.svc:4318

  propagators:

    - tracecontext

    - baggage

  sampler:

    type: parentbased_traceidratio

    argument: "0.10"

  java:

    env:

      - name: OTEL_RESOURCE_ATTRIBUTES

        value: service.namespace=commerce,deployment.environment.name=production

```

Deployment annotation:

```yaml

apiVersion: apps/v1

kind: Deployment

metadata:

  name: orders-api

spec:

  template:

    metadata:

      annotations:

        instrumentation.opentelemetry.io/inject-java: "observability/java-instrumentation"

    spec:

      containers:

        - name: orders-api

          image: registry.example.com/orders-api:1.42.0

          env:

            - name: OTEL_SERVICE_NAME

              value: orders-api

```

Debugging injection:

```bash

kubectl describe pod orders-api-abc123

kubectl get instrumentation -A

kubectl logs -n opentelemetry-system deploy/opentelemetry-operator-controller-manager

kubectl get pod orders-api-abc123 -o yaml | grep -A20 opentelemetry

```

Что проверять:

- annotation стоит на `spec.template.metadata.annotations`, а не на Deployment metadata;

- `Instrumentation` существует в нужном namespace;

- operator webhook работает;

- появился init-container auto-instrumentation;

- появился `JAVA_TOOL_OPTIONS`;

- endpoint Collector доступен из Pod;

- service.name задан.

---

## Sampling

Sampling управляет объёмом traces.

```mermaid

flowchart TD

  A[Request starts] --> B{Head sampling?}

  B -->|drop| C[No trace exported]

  B -->|keep| D[Spans generated/exported]

  D --> E[Collector]

  E --> F{Tail sampling?}

  F -->|drop normal fast trace| G[Not stored]

  F -->|keep errors/slow traces| H[Export to backend]

```

| Sampling type | Где принимается решение   | Плюсы                             | Минусы                                             |
| ------------- | ------------------------- | --------------------------------- | -------------------------------------------------- |
| Always on     | SDK                       | Полная картина                    | Дорого, шумно                                      |
| Head sampling | В начале trace            | Дёшево, просто                    | Не знает, будет ли error/slow                      |
| Parent-based  | Следует upstream decision | Consistent traces                 | Зависит от upstream                                |
| Tail sampling | После получения trace     | Можно оставить errors/slow traces | Нужна память, routing by trace_id, сложнее scaling |

Пример env:

```bash

OTEL_TRACES_SAMPLER=parentbased_traceidratio

OTEL_TRACES_SAMPLER_ARG=0.1

```

Collector tail sampling idea:

```yaml

processors:

  tail_sampling:

    decision_wait: 10s

    num_traces: 50000

    policies:

      - name: errors

        type: status_code

        status_code:

          status_codes: [ERROR]

      - name: slow

        type: latency

        latency:

          threshold_ms: 1000

      - name: baseline

        type: probabilistic

        probabilistic:

          sampling_percentage: 5

```

Senior-нюанс: tail sampling в distributed Collector setup требует, чтобы все spans одного trace попали в один sampling decision point. Иначе можно получить broken/incomplete traces.

---

## Attributes and cardinality

High cardinality — одна из главных причин дорогой и сломанной observability.

Плохо:

```text

user.id=92837492374923749

order.id=ord_9x8y7z6

email=max@example.com

http.url=/orders/92837492374923749/items/111

session.id=...

jwt.subject=...

```

Лучше:

```text

user.tier=premium

order.type=marketplace

http.route=/orders/{orderId}/items/{itemId}

region=eu

payment.method=card

error.type=TimeoutException

```

| Attribute                     | Можно?     | Почему                               |
| ----------------------------- | ---------- | ------------------------------------ |
| `http.route=/orders/{id}`     | Да         | Low cardinality route template       |
| `http.url=/orders/123`        | Осторожно  | Может содержать IDs/PII/query params |
| `user.id=123`                 | Обычно нет | High cardinality + privacy           |
| `tenant.id=acme`              | Зависит    | Если tenant count контролируется     |
| `error.type=TimeoutException` | Да         | Полезно для группировки              |
| `exception.stacktrace`        | Осторожно  | Объём, PII, cost                     |
| `db.statement`                | Осторожно  | Может содержать values/PII           |

> [!danger] Senior security point

> Observability pipeline — это data pipeline. Если в spans/logs/metrics попали PII, secrets или tokens, они попадут в backend, retention, backups, exports и support screenshots.

---

## Logs, metrics, traces correlation

Correlation строится вокруг trace context и resource attributes.

```mermaid

flowchart LR

  A[Metric alert: latency p95 high] --> B[Dashboard by service.name]

  B --> C[Trace examples via exemplars]

  C --> D[Span with trace_id]

  D --> E[Logs filtered by trace_id]

  E --> F[Root cause]

```

В Java logs обычно нужно добавить trace/span IDs в MDC.

Пример logback pattern:

```xml

<encoder>

  <pattern>%d{yyyy-MM-dd'T'HH:mm:ss.SSSXXX} level=%level trace_id=%X{traceId} span_id=%X{spanId} service=orders-api thread=%thread logger=%logger msg="%msg"%n</pattern>

</encoder>

```

Пример JSON log idea:

```json

{

  "timestamp": "2026-07-03T10:15:30.123Z",

  "level": "ERROR",

  "service.name": "orders-api",

  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",

  "span_id": "00f067aa0ba902b7",

  "message": "Payment provider timeout",

  "error.type": "SocketTimeoutException"

}

```

Важно: `trace_id` должен быть полем в logs, но не label в Loki/Prometheus. В Loki это должен быть parsed field, а не index label.

---

## Metrics via OpenTelemetry

OTel metrics могут экспортироваться через OTLP в Collector, а дальше в Prometheus/Mimir/другой backend.

Базовые instruments:

| Instrument    | Для чего               | Пример                       |
| ------------- | ---------------------- | ---------------------------- |
| Counter       | Только растёт          | requests_total, errors_total |
| UpDownCounter | Может расти/падать     | active_sessions              |
| Histogram     | Распределение значений | request_duration, db_latency |
| Gauge         | Текущее измерение      | memory_used, queue_size      |

Пример manual metric:

```java

package demo.orders;



import io.opentelemetry.api.GlobalOpenTelemetry;

import io.opentelemetry.api.metrics.LongCounter;

import io.opentelemetry.api.metrics.Meter;



final class OrderMetrics {



    private final LongCounter ordersCreated;



    OrderMetrics() {

        Meter meter = GlobalOpenTelemetry.getMeter("commerce.orders");

        this.ordersCreated = meter.counterBuilder("orders.created")

                .setDescription("Number of created orders")

                .setUnit("{order}")

                .build();

    }



    void recordCreated(String channel) {

        ordersCreated.add(1, io.opentelemetry.api.common.Attributes.builder()

                .put("order.channel", channel)

                .build());

    }

}

```

Не делать:

```java

ordersCreated.add(1, Attributes.of(stringKey("order.id"), orderId));

```

Потому что `order.id` создаст огромную cardinality.

---

## Logs via OpenTelemetry

OTel logs historically были менее зрелой частью экосистемы, чем traces/metrics, но в 2026 это уже часть модели signals. На практике многие команды продолжают собирать application logs через stdout → Fluent Bit/Vector/Alloy → Loki/Elastic, а traces/metrics отправляют через OTLP.

Возможные варианты:

| Вариант                       | Как работает                                       | Плюсы                     | Минусы                              |
| ----------------------------- | -------------------------------------------------- | ------------------------- | ----------------------------------- |
| stdout logs + collector agent | App пишет JSON logs в stdout                       | Kubernetes-native, просто | Нужно parsing/correlation           |
| OTel logs SDK → OTLP          | App отправляет log records как telemetry           | Единый protocol           | Не всегда зрелая интеграция/tooling |
| Mixed                         | Logs через Loki/Elastic, traces/metrics через OTel | Практичный default        | Нужно аккуратно связать trace_id    |

Senior-позиция: не надо насильно переводить все logs на OTLP, если платформа стабильно собирает JSON stdout logs. Важнее structured logs, trace correlation, redaction, retention и queryability.

---

## Java async context loss

Типичная проблема: trace есть на HTTP handler, но теряется в async processing.

Плохо:

```java

package demo;



import java.util.concurrent.ExecutorService;

import java.util.concurrent.Executors;



class BadAsyncExample {

    private final ExecutorService executor = Executors.newFixedThreadPool(8);



    void handle() {

        executor.submit(() -> {

            // context может потеряться

            callDownstream();

        });

    }



    private void callDownstream() {

    }

}

```

Идея фикса через current context wrapping зависит от выбранной instrumentation/runtime. При ручной работе с OTel Context:

```java

package demo;



import io.opentelemetry.context.Context;

import java.util.concurrent.ExecutorService;

import java.util.concurrent.Executors;



class ContextAwareAsyncExample {

    private final ExecutorService executor = Executors.newFixedThreadPool(8);



    void handle() {

        Context context = Context.current();

        executor.submit(context.wrap(() -> {

            callDownstream();

        }));

    }



    private void callDownstream() {

    }

}

```

С Java agent часть популярных async frameworks инструментируется автоматически, но кастомные executors, manual threads и нестандартные queues всё равно надо проверять.

---

## Kafka propagation

Для Kafka trace context обычно передаётся через message headers.

```mermaid

sequenceDiagram

  participant API as orders-api

  participant Kafka as Kafka topic

  participant Worker as payment-worker



  API->>Kafka: produce event + traceparent header

  Kafka->>Worker: consume event + headers

  Worker->>Worker: create consumer span as child/link

```

Что важно:

- producer instrumentation должна inject context в headers;

- consumer instrumentation должна extract context из headers;

- retries/DLQ могут создавать новые spans или links;

- long async workflows не всегда должны быть одной бесконечной trace;

- business IDs лучше хранить в event payload/log fields, а не как high-cardinality span attributes everywhere.

Для событий часто полезны `span links`, когда strict parent-child модель не отражает реальность. Например batch consumer обрабатывает пачку событий из разных traces.

---

## Debugging OpenTelemetry

### Быстрый flow

```mermaid

flowchart TD

  A[Telemetry missing] --> B{App generates?}

  B -->|no| C[Check agent/starter/dependencies]

  B -->|yes| D{Exporter sends?}

  D -->|no| E[Check OTLP endpoint/protocol/TLS]

  D -->|yes| F{Collector receives?}

  F -->|no| G[Check Service/DNS/NetworkPolicy]

  F -->|yes| H{Collector exports?}

  H -->|no| I[Check processors/exporters/auth/backend]

  H -->|yes| J{Backend indexes?}

  J -->|no| K[Check service.name/resource/query]

  J -->|yes| L[Check sampling/time range]

```

### Команды

```bash

# Проверить env в Pod

kubectl exec deploy/orders-api -- printenv | grep OTEL



# Проверить Java args

kubectl exec deploy/orders-api -- ps aux | grep java



# Проверить Collector config

kubectl get configmap -n observability otel-collector-conf -o yaml



# Логи Collector

kubectl logs -n observability deploy/otel-collector --tail=200



# Проверить Service endpoint Collector

kubectl get svc,endpoints,endpointslice -n observability | grep otel



# Проверить сеть из app Pod

kubectl exec deploy/orders-api -- sh -c 'wget -S -O- http://otel-collector.observability.svc:4318 || true'



# Port-forward Collector

kubectl port-forward -n observability svc/otel-collector 4318:4318



# Посмотреть spans через debug exporter временно

kubectl edit configmap -n observability otel-collector-conf

kubectl rollout restart deploy/otel-collector -n observability

```

### Что проверять по слоям

| Layer              | Проверка                  | Симптом                              |
| ------------------ | ------------------------- | ------------------------------------ |
| App                | Agent/starter подключён   | Нет spans вообще                     |
| Resource           | `service.name` задан      | `unknown_service`                    |
| Exporter           | OTLP endpoint/protocol    | Connection refused/404/UNIMPLEMENTED |
| Network            | DNS/Service/NetworkPolicy | Timeout до Collector                 |
| Collector receiver | Логи receiving/exporting  | Collector не видит данные            |
| Processor          | Sampling/filter/redaction | Данные dropped                       |
| Exporter           | Backend auth/TLS          | Export failed/retry                  |
| Backend            | Time range/query/tenant   | Данные есть, но не видны             |

---

## OTLP protocol pitfalls

OTLP бывает через gRPC и HTTP/protobuf.

| Endpoint | Обычно для | Примечание                                    |
| -------- | ---------- | --------------------------------------------- |
| `4317`   | OTLP/gRPC  | endpoint без `/v1/traces`                     |
| `4318`   | OTLP/HTTP  | paths `/v1/traces`, `/v1/metrics`, `/v1/logs` |

Частые ошибки:

```text

App sends OTLP/gRPC to 4318

App sends OTLP/HTTP to 4317

Endpoint includes /v1/traces for gRPC

TLS enabled on app, insecure receiver in Collector

Proxy strips HTTP/2 or blocks gRPC

Backend expects auth header, Collector exporter missing it

```

Пример env для HTTP:

```bash

OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf

OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4318

```

Пример env для gRPC:

```bash

OTEL_EXPORTER_OTLP_PROTOCOL=grpc

OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4317

```

---

## Security and privacy

OpenTelemetry может случайно стать каналом утечки.

Что нельзя отправлять:

- passwords;

- tokens;

- JWT;

- API keys;

- session cookies;

- emails/phones/full names без policy;

- raw request/response bodies;

- full SQL with values;

- credit card data;

- medical/legal sensitive data.

Collector redaction idea:

```yaml

processors:

  attributes/redact:

    actions:

      - key: http.request.header.authorization

        action: delete

      - key: db.statement

        action: delete

      - key: user.email

        action: delete



service:

  pipelines:

    traces:

      receivers: [otlp]

      processors: [memory_limiter, attributes/redact, batch]

      exporters: [otlp/tempo]

```

Senior-подход:

- redaction as close to source as possible;

- collector-level second line of defense;

- denylist sensitive attributes;

- allowlist business attributes;

- review instrumentation like production data pipeline;

- align with GDPR/PII/compliance;

- set retention by signal and environment.

---

## Production case

Симптом: после включения OpenTelemetry Java agent для всех Spring Boot сервисов latency выросла на 15–25%, Tempo начал ingest spike, Grafana стала медленно открывать traces, а Loki bill вырос. Инцидента по бизнес-функциям не было, но observability pipeline начал давить platform budget и backend.

Исходная конфигурация:

```yaml

env:

  - name: JAVA_TOOL_OPTIONS

    value: "-javaagent:/otel/opentelemetry-javaagent.jar"

  - name: OTEL_EXPORTER_OTLP_ENDPOINT

    value: "http://otel-collector:4318"

  - name: OTEL_TRACES_SAMPLER

    value: "always_on"

  - name: OTEL_LOGS_EXPORTER

    value: "otlp"

```

Проблемы:

- `always_on` sampling включил 100% traces для high-RPS сервисов;

- несколько endpoints создавали spans с raw URL вместо route template;

- manual instrumentation добавила `user.id` и `order.id` как attributes;

- logs экспортировались и через stdout pipeline, и через OTLP — double ingestion;

- Collector не имел `memory_limiter`, а batch был слишком маленьким;

- `service.name` у части сервисов был `unknown_service`;

- не было redaction policy для headers.

Как диагностировали:

```bash

kubectl top pods -n observability

kubectl logs -n observability deploy/otel-collector --tail=500

kubectl exec deploy/orders-api -- printenv | grep OTEL

kubectl get deploy -A -o yaml | grep -E 'OTEL_TRACES_SAMPLER|OTEL_SERVICE_NAME|OTEL_LOGS_EXPORTER'

```

В backend проверили:

```text

Top services by span volume

Top span names by cardinality

Top attributes by cardinality

Unknown service count

Trace ingestion rate before/after rollout

Collector refused/dropped spans

```

Root cause: OTel был включён как “agent everywhere” без platform policy. Auto-instrumentation технически работала, но sampling, naming, attributes, logs duplication и Collector capacity не были подготовлены.

Фикс:

1. Перешли с `always_on` на `parentbased_traceidratio` для baseline sampling.

```bash

OTEL_TRACES_SAMPLER=parentbased_traceidratio

OTEL_TRACES_SAMPLER_ARG=0.05

```

2. Добавили tail sampling для errors/slow traces на gateway Collector.

3. Запретили high-cardinality attributes через instrumentation guideline и Collector processors.

4. Отключили OTLP logs exporter в приложениях, где stdout → Loki уже был стандартом.

```bash

OTEL_LOGS_EXPORTER=none

```

5. В Collector добавили `memory_limiter`, `batch`, redaction и нормальный HPA.

6. Ввели required env baseline:

```bash

OTEL_SERVICE_NAME

OTEL_RESOURCE_ATTRIBUTES=service.namespace=...,deployment.environment.name=...

OTEL_EXPORTER_OTLP_ENDPOINT

OTEL_TRACES_SAMPLER

```

7. Сделали canary rollout OTel agent по namespaces, а не cluster-wide сразу.

Результат:

- traces остались полезными для incidents;

- ingestion cost снизился;

- unknown services исчезли;

- slow/error traces сохранялись почти полностью;

- business latency вернулась к baseline;

- observability стала платформенной возможностью, а не шумным side effect.

---

## Что упускают на Middle, но обязаны знать на Senior

1. OpenTelemetry — это не Jaeger и не Tempo. Это instrumentation/collection/export standard. Backend можно заменить, если pipeline правильно построен вокруг OTLP и Collector.

2. Auto-instrumentation не заменяет observability design. Она даёт framework spans, но не знает business invariants, order lifecycle, payment state, saga compensation и domain events.

3. `service.name` и resource attributes критичны. Без них вся система превращается в `unknown_service` и плохо queryable telemetry.

4. Context propagation важнее красивых dashboards. Если propagation сломан, distributed traces распадаются и root cause analysis становится ручным.

5. Sampling — architecture decision. `always_on` может быть нормален в dev, но в prod high-RPS системах это cost и performance risk.

6. Tail sampling сложнее, чем кажется. Нужно удерживать spans в памяти, route by trace_id и мониторить Collector capacity.

7. Cardinality убивает observability. `user.id`, `order.id`, `trace_id` как metric/log labels — частая дорогая ошибка.

8. Collector — production component. Ему нужны resources, HPA, memory limiter, batching, retry policy, dashboards и alerts.

9. Telemetry contains data. PII/secrets в spans/logs/metrics — это security incident, а не просто “лишнее поле”.

10. Logs/metrics/traces должны быть связаны. Без trace_id в logs, exemplars в metrics и общих resource attributes переход между signals будет болью.

---

## Типичные ошибки и антипаттерны

### 1. Не задать `service.name`

Плохо:

```bash

java -javaagent:/otel/opentelemetry-javaagent.jar -jar app.jar

```

Симптом:

```text

unknown_service:java

```

Лучше:

```bash

OTEL_SERVICE_NAME=orders-api

OTEL_RESOURCE_ATTRIBUTES=service.namespace=commerce,deployment.environment.name=production

```

---

### 2. Включить `always_on` в high-RPS production

Плохо:

```bash

OTEL_TRACES_SAMPLER=always_on

```

Почему ломается: каждый request создаёт trace, backend ingest растёт линейно с traffic, Collector и storage могут стать bottleneck.

Лучше:

```bash

OTEL_TRACES_SAMPLER=parentbased_traceidratio

OTEL_TRACES_SAMPLER_ARG=0.05

```

Плюс tail sampling для errors/slow traces.

---

### 3. Класть IDs в attributes/labels без контроля

Плохо:

```java

span.setAttribute("user.id", userId);

span.setAttribute("order.id", orderId);

```

Лучше:

```java

span.setAttribute("user.tier", userTier);

span.setAttribute("order.type", orderType);

```

А конкретный `orderId` оставить в business log с retention/privacy policy, если это допустимо.

---

### 4. Считать auto-instrumentation достаточной

Плохо:

```text

HTTP spans есть, значит observability готова.

```

Почему ломается: HTTP/JDBC spans показывают technical path, но не объясняют business state: почему заказ отменён, какая compensation сработала, где saga зависла.

Лучше: добавить business-level spans/events/metrics:

```text

order.create

payment.authorize

inventory.reserve

shipment.schedule

saga.compensate

```

---

### 5. Дублировать logs через два pipeline

Плохо:

```bash

OTEL_LOGS_EXPORTER=otlp

# и одновременно stdout JSON logs собираются Fluent Bit / Alloy в Loki

```

Почему ломается: double cost, duplicate logs, разные schemas, тяжёлый query experience.

Лучше: выбрать platform standard. Часто:

```bash

OTEL_LOGS_EXPORTER=none

# stdout JSON logs -> Loki/Elastic

# traces/metrics -> OTLP Collector

```

---

### 6. Collector без memory limiter

Плохо:

```yaml

processors:

  batch: {}

```

Лучше:

```yaml

processors:

  memory_limiter:

    check_interval: 5s

    limit_mib: 1024

    spike_limit_mib: 256

  batch:

    timeout: 5s

    send_batch_size: 8192

```

---

### 7. Путать OTLP/gRPC и OTLP/HTTP

Плохо:

```bash

OTEL_EXPORTER_OTLP_PROTOCOL=grpc

OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4318/v1/traces

```

Лучше:

```bash

# gRPC

OTEL_EXPORTER_OTLP_PROTOCOL=grpc

OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4317



# HTTP/protobuf

OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf

OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4318

```

---

### 8. Писать secrets в span attributes

Плохо:

```java

span.setAttribute("http.request.header.authorization", authorizationHeader);

span.setAttribute("jwt", token);

```

Лучше: не собирать такие поля на source level + redaction на Collector.

---

### 9. Делать span на каждый private method

Плохо:

```text

OrderService.validate

OrderService.map

OrderService.checkNull

OrderService.toDto

OrderService.logDebug

```

Почему ломается: trace становится шумным, overhead растёт, полезный signal теряется.

Лучше: spans на meaningful operations:

```text

order.create

inventory.reserve

payment.authorize

postgresql query

kafka publish

```

---

### 10. Не мониторить сам Collector

Плохо:

```text

Observability pipeline есть, но у него нет dashboards и alerts.

```

Лучше мониторить:

- receiver accepted/refused spans;

- exporter sent/failed spans;

- queue size;

- dropped spans;

- memory usage;

- CPU;

- restart count;

- backend latency;

- sampling decisions.

---

## Практика руками

1. Подними локально Spring Boot service и OpenTelemetry Collector через Docker Compose. Отправь traces в debug exporter. Проверяемый результат: Collector logs показывают spans.

2. Запусти приложение с OpenTelemetry Java agent и `OTEL_SERVICE_NAME`. Проверяемый результат: в trace backend сервис называется не `unknown_service`.

3. Сломай OTLP protocol: отправь gRPC на 4318. Проверяемый результат: exporter errors в logs приложения/Collector.

4. Добавь manual span вокруг business operation. Проверяемый результат: в trace появился `order.create` или аналогичный business span.

5. Добавь `user.id` как attribute, посмотри cardinality impact, потом убери. Проверяемый результат: поймёшь, почему IDs опасны.

6. Настрой Collector с `memory_limiter` и `batch`. Проверяемый результат: pipeline работает и Collector не падает при небольшом load test.

7. Включи sampling `parentbased_traceidratio=0.1`. Проверяемый результат: сохраняется примерно часть traces, child spans следуют parent decision.

8. Передай trace context через Kafka headers. Проверяемый результат: producer и consumer spans связаны или имеют link.

9. Добавь trace_id/span_id в JSON logs. Проверяемый результат: из trace можно перейти в logs по `trace_id`.

10. Настрой Kubernetes Operator auto-instrumentation для одного Deployment. Проверяемый результат: в Pod появился init-container/agent env, telemetry пошла в Collector.

---

## Senior answer (30-60 секунд на собесе)

OpenTelemetry — это vendor-neutral стандарт и набор инструментов для instrumentation, collection и export telemetry: traces, metrics и logs. В Java/Spring backend его можно внедрять через Java agent, OpenTelemetry Spring Boot starter, Spring Boot Micrometer Tracing или manual OpenTelemetry API.

В production я бы строил pipeline так: services создают telemetry и отправляют её по OTLP в OpenTelemetry Collector; Collector применяет memory limiter, batching, redaction, resource enrichment, sampling и экспортирует traces в Tempo/Jaeger, metrics в Prometheus/Mimir, logs в Loki/Elastic или другой backend.

Критичные вещи: задать `service.name` и resource attributes, не ломать context propagation, контролировать sampling, не создавать high-cardinality attributes, не отправлять PII/secrets, мониторить сам Collector и связывать logs/metrics/traces через trace_id/resource attributes. OpenTelemetry не заменяет observability strategy; это стандартный механизм, который должен быть частью платформенной политики.

---

## Interview questions

1. Что такое OpenTelemetry и какую проблему он решает?

2. Чем OpenTelemetry отличается от Jaeger/Tempo/Prometheus/Loki?

3. Что такое trace, span, metric, log и resource?

4. Что такое OTLP?

5. Зачем нужен OpenTelemetry Collector?

6. Чем API отличается от SDK?

7. Чем auto-instrumentation отличается от manual instrumentation?

8. Как работает Java agent?

9. Как подключить OpenTelemetry к Spring Boot?

10. Что такое context propagation?

11. Что такое W3C `traceparent`?

12. Что такое baggage и почему оно опасно?

13. Что такое `service.name` и почему он критичен?

14. Что такое semantic conventions?

15. Как traces связываются с logs?

16. Почему `trace_id` нельзя делать Loki label?

17. Что такое high cardinality?

18. Что такое head sampling?

19. Что такое tail sampling?

20. Почему Collector надо мониторить?

---

## 50 follow-up questions

1. Почему OpenTelemetry называют vendor-neutral?

2. Какие сигналы поддерживает OpenTelemetry?

3. Почему traces не заменяют metrics?

4. Почему logs не заменяют traces?

5. Что такое span kind?

6. Чем span event отличается от log?

7. Что такое span link?

8. Когда использовать span links вместо parent-child?

9. Что такое root span?

10. Что будет, если upstream не передал trace context?

11. Как HTTP propagation отличается от Kafka propagation?

12. Какие headers используются в W3C Trace Context?

13. Что такое `tracestate`?

14. Когда baggage полезен?

15. Почему baggage нельзя использовать как storage для user context?

16. Что такое resource detector?

17. Какие resource attributes нужны в Kubernetes?

18. Почему `deployment.environment.name` лучше кастомного `env`?

19. Что такое semantic conventions stability?

20. Почему route template лучше raw URL?

21. Как auto-instrumentation оборачивает JDBC?

22. Почему auto-instrumentation может не покрыть custom HTTP client?

23. Как проверить, что Java agent реально подключился?

24. Чем OTel Spring Boot Starter отличается от Java agent?

25. Как Micrometer Observation связан с OpenTelemetry?

26. Что такое OTLP/gRPC?

27. Что такое OTLP/HTTP?

28. Почему 4317 и 4318 часто путают?

29. Что делает Collector receiver?

30. Что делает Collector processor?

31. Что делает Collector exporter?

32. Зачем нужен `batch` processor?

33. Зачем нужен `memory_limiter` processor?

34. Чем agent Collector отличается от gateway Collector?

35. Почему tail sampling требует больше памяти?

36. Почему tail sampling сложно масштабировать горизонтально?

37. Как сохранить все error traces, но не хранить 100% success traces?

38. Что такое parent-based sampling?

39. Почему sampling decision должен быть consistent внутри trace?

40. Какие attributes нельзя добавлять в metrics labels?

41. Почему `user.id` опасен как attribute?

42. Как редактировать/удалять sensitive attributes?

43. Как OTel может нарушить GDPR?

44. Как сделать logs-traces correlation в Spring Boot?

45. Как context теряется в `CompletableFuture`?

46. Как context теряется в custom Executor?

47. Как проверить missing spans между двумя сервисами?

48. Как понять, что Collector dropping telemetry?

49. Как rollout-ить OTel agent безопасно?

50. Как объяснить полный путь request telemetry от Spring Controller до Tempo/Grafana?

---

## Шпаргалка на 30 секунд

- OpenTelemetry = vendor-neutral standard/tooling для traces, metrics, logs и context propagation.

- Backend не равен OTel: Jaeger/Tempo хранят traces, Prometheus/Mimir metrics, Loki/Elastic logs.

- Java/Spring options: Java agent, OTel Spring Boot starter, Micrometer Tracing + OTLP, manual API.

- Collector = receive/process/export layer; нужен `memory_limiter`, `batch`, redaction, sampling, routing.

- Always set `service.name` и нормальные resource attributes.

- Context propagation связывает distributed trace; без неё будут disconnected spans.

- Sampling must be intentional: `always_on` в high-RPS prod часто дорого.

- Не клади PII/secrets/high-cardinality IDs в attributes/labels/baggage.

- Связь signals: metric alert → trace exemplar → logs by trace_id.

- Observability pipeline тоже production system: мониторинг, capacity, rollout, rollback.

---

## Что почитать дальше

1. [OpenTelemetry Docs — Documentation](https://opentelemetry.io/docs/) — официальный вход: OTel как vendor-neutral framework для traces, metrics, logs.

2. [OpenTelemetry Docs — Signals](https://opentelemetry.io/docs/concepts/signals/) — базовая модель telemetry signals.

3. [OpenTelemetry Docs — Traces](https://opentelemetry.io/docs/concepts/signals/traces/) — trace/span model и связь с context propagation.

4. [OpenTelemetry Docs — Context Propagation](https://opentelemetry.io/docs/concepts/context-propagation/) — как trace context связывает distributed systems.

5. [OpenTelemetry Docs — Baggage](https://opentelemetry.io/docs/concepts/signals/baggage/) — как передавать contextual key-value data и почему надо быть осторожным.

6. [OpenTelemetry Docs — Sampling](https://opentelemetry.io/docs/concepts/sampling/) — head/tail sampling, когда и зачем.

7. [OpenTelemetry Docs — Collector](https://opentelemetry.io/docs/collector/) — vendor-agnostic receive/process/export layer.

8. [OpenTelemetry Docs — Collector Configuration](https://opentelemetry.io/docs/collector/configuration/) — receivers, processors, exporters, pipelines.

9. [OpenTelemetry Docs — Collector Scaling](https://opentelemetry.io/docs/collector/scaling/) — как масштабировать Collector и смотреть dropped/refused telemetry.

10. [OpenTelemetry Docs — Collector Config Best Practices](https://opentelemetry.io/docs/security/config-best-practices/) — redaction и security guidance.

11. [OpenTelemetry Docs — Java Agent](https://opentelemetry.io/docs/zero-code/java/agent/) — zero-code Java instrumentation.

12. [OpenTelemetry Docs — Spring Boot Starter](https://opentelemetry.io/docs/zero-code/java/spring-boot-starter/) — starter approach для Spring Boot.

13. [OpenTelemetry Docs — Java Instrumentation](https://opentelemetry.io/docs/languages/java/instrumentation/) — Java ecosystem overview.

14. [OpenTelemetry Docs — OTLP Exporter Configuration](https://opentelemetry.io/docs/languages/sdk-configuration/otlp-exporter/) — OTLP env vars и endpoint configuration.

15. [OpenTelemetry Docs — Kubernetes Operator](https://opentelemetry.io/docs/platforms/kubernetes/operator/) — Operator для Collector и auto-instrumentation.

16. [OpenTelemetry Docs — Injecting Auto-instrumentation](https://opentelemetry.io/docs/platforms/kubernetes/operator/automatic/) — Kubernetes annotations/injection flow.

17. [Spring Boot Docs — Observability](https://docs.spring.io/spring-boot/reference/actuator/observability.html) — Spring Boot observability model.

18. [Spring Boot Docs — Tracing](https://docs.spring.io/spring-boot/reference/actuator/tracing.html) — Micrometer Tracing и tracing setup.

19. [OpenTelemetry Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/) — standard attributes, span names, metrics conventions.

20. [OpenTelemetry Resource Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/resource/) — service/resource attributes.

---

## Недостающие смежные темы

- [[12_Observability_Production/Observability Master Map|Observability Master Map]] — центральная карта всего observability раздела.

- [[12_Observability_Production/Logs Metrics Traces|Logs Metrics Traces]] — когда использовать каждый signal и как их связывать.

- [[12_Observability_Production/Correlation ID Trace ID|Correlation ID Trace ID]] — request/correlation ID vs trace/span ID.

- [[12_Observability_Production/Jaeger Tempo|Jaeger Tempo]] — trace backends, storage, querying, TraceQL, Jaeger concepts.

- [[12_Observability_Production/ELK Loki|ELK Loki]] — logs pipeline, labels, cardinality, structured logs.

- [[12_Observability_Production/Prometheus Grafana|Prometheus Grafana]] — metrics, PromQL, dashboards, alerting.

- Spring Boot Actuator — health, metrics, observations, endpoints.

- [[11_Docker_Kubernetes_DevOps/Kubernetes Debugging|Kubernetes Debugging]] — как проверять Pod/env/network/Collector connectivity.

- [[11_Docker_Kubernetes_DevOps/Kubernetes Master Map|Kubernetes Master Map]] — где OTel живёт внутри Kubernetes production stack.

- [[12_Observability_Production/Incident Response|Incident Response]] — как telemetry используется во время incident.

- SLO Error Budget — как metrics превращаются в reliability decisions.

- Sampling Strategy — отдельная заметка по head/tail/adaptive sampling.

- Telemetry Cardinality — отдельная заметка по labels/attributes/cardinality/cost.

- OpenTelemetry Collector Deep Dive — отдельная заметка по processors/exporters/scaling/security.
