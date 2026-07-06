---
type: skill
area: Observability
level: senior
status: weak
current_score: 1
target_score: 4
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - observability
related:
---

  - "[[12_Observability_Production/Correlation ID Trace ID|Correlation ID Trace ID]]"

  - "[[12_Observability_Production/ELK Loki|ELK Loki]]"

  - "[[12_Observability_Production/Logs Metrics Traces|Logs Metrics Traces]]"

  - "[[12_Observability_Production/OpenTelemetry|OpenTelemetry]]"

  - "[[12_Observability_Production/Observability Master Map|Observability Master Map]]"

  - "[[12_Observability_Production/Jaeger Tempo|Jaeger Tempo]]"

  - "[[12_Observability_Production/Incident Response|Incident Response]]"

  - "[[12_Observability_Production/Production Debugging Master Map|Production Debugging Master Map]]"

  - "[[12_Observability_Production/Prometheus Grafana|Prometheus Grafana]]"

---

# Structured Logging

## TL;DR

Structured logging — это запись логов как событий с устойчивой схемой и typed fields, обычно в JSON/NDJSON, а не как произвольная строка. Вместо `Payment failed for user 42` приложение пишет `event.name=payment.failed`, `payment.id`, `error.type`, `trace.id`, `service.name`, `deployment.environment` и отдельное человекочитаемое `message`.

На Senior-уровне важно не просто «включить JSON», а спроектировать log contract: naming, required fields, severity policy, exception model, correlation, PII redaction, async context propagation, schema evolution, sampling, retention и ingestion failure handling.

Production-правило: приложение пишет один JSON event в одну строку в `stdout`/`stderr`; node-level agent собирает его; pipeline добавляет Kubernetes/resource metadata; backend индексирует только необходимые low-cardinality поля. `trace_id`, `request_id`, `user_id`, stack trace и payload должны оставаться searchable fields, но не превращаться в metric labels или Loki stream labels.

---

## Mental model

Представь склад.

Обычный текстовый лог — это коробка с надписью:

> «Заказ 918 не отправлен из-за таймаута склада».

Человек поймёт сообщение, но автоматическая система должна угадывать, где номер заказа, тип ошибки, имя зависимости и длительность запроса.

Structured log — это накладная с отдельными полями:

```json

{

  "event.name": "order.shipment.failed",

  "order.id": "918",

  "dependency.name": "warehouse-api",

  "error.type": "TimeoutException",

  "duration_ms": 2000,

  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",

  "message": "Shipment creation failed"

}

```

Теперь backend может:

- найти все `order.shipment.failed`;

- посчитать ошибки по `dependency.name`;

- перейти по `trace_id` в distributed trace;

- построить alert по error rate;

- скрыть `customer.email`;

- поменять текст `message`, не ломая dashboard.

Где метафора ломается:

- JSON сам по себе не гарантирует хорошую структуру;

- можно получить «structured garbage», если каждая команда использует свои имена;

- высокий объём и cardinality могут сделать logging backend дорогим;

- MDC не переносится автоматически через любой async boundary;

- если приложение сериализует много payload-ов, логирование становится причиной latency и утечки данных.

> [!warning] Senior-формулировка

> Structured logging — это telemetry contract, а не просто JSON encoder. Ценность появляется только при стабильной схеме, контексте, correlation, governance и контролируемой стоимости.

---

## Как это работает внутри

Типичный путь production-лога:

```mermaid

flowchart LR

  A[Java Spring Boot App] -->|JSON to stdout/stderr| B[Container Runtime]

  B --> C[CRI log files on node]

  C --> D[Node logging agent]

  D --> E[Parse and enrich]

  E --> F[Buffer / queue]

  F --> G[Loki / Elasticsearch / OpenSearch]

  G --> H[Grafana / Kibana]

  G --> I[Alerting]

  H --> J[Trace link by trace_id]

```

В Kubernetes приложение обычно не должно самостоятельно отправлять каждый log event напрямую в Elasticsearch/Loki. Оно пишет в стандартные потоки, а node agent в `DaemonSet` собирает, буферизует и доставляет события.

| Этап              | Ответственность          | Типичная проблема                     |
| ----------------- | ------------------------ | ------------------------------------- |
| Application       | Создать корректный event | PII, плохие поля, слишком много DEBUG |
| Logging framework | Сериализовать event      | Broken JSON, multiline stack trace    |
| Container runtime | Захватить stdout/stderr  | Rotation, truncation, disk pressure   |
| Agent             | Parse, enrich, buffer    | Backpressure, dropped logs            |
| Backend           | Index/store/query        | Cardinality, mapping explosion, cost  |
| UI/alerting       | Search and correlate     | Нестабильная schema ломает dashboards |

> [!note] Версия и scope

> Заметка ориентирована на Java 21+, Spring Boot 3.x/4.x, SLF4J 2.x, Logback 1.5+, OpenTelemetry Logs Data Model, Kubernetes и современные ELK/Loki pipelines на 2026 год.

---

## Structured vs unstructured logging

| Критерий          | Unstructured text      | Structured log                          |
| ----------------- | ---------------------- | --------------------------------------- |
| Формат            | Произвольная строка    | JSON/typed record                       |
| Поиск             | Full-text/regex        | Field queries                           |
| Корреляция        | Нужно парсить строку   | `trace_id`, `span_id`, `correlation_id` |
| Dashboards        | Хрупкие parsing rules  | Stable fields                           |
| Schema evolution  | Неявная                | Версионируемый contract                 |
| Human readability | Обычно выше в terminal | Зависит от viewer/pretty printing       |
| Cost              | Может быть ниже        | Может вырасти из-за числа fields        |
| Риск              | Regex parsing          | Mapping/cardinality explosion           |

Плохо:

```text

2026-07-04 12:40:13 ERROR Payment for user 42 and order 918 failed after 2014 ms because Stripe timeout

```

Лучше:

```json

{

  "@timestamp": "2026-07-04T10:40:13.219Z",

  "log.level": "ERROR",

  "service.name": "payment-service",

  "event.name": "payment.provider.failed",

  "order.id": "918",

  "payment.provider": "stripe",

  "duration_ms": 2014,

  "error.type": "SocketTimeoutException",

  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",

  "span_id": "00f067aa0ba902b7",

  "message": "Payment provider call failed"

}

```

---

## Canonical log event

Минимальный production event:

```json

{

  "@timestamp": "2026-07-04T10:40:13.219Z",

  "log.level": "INFO",

  "service.name": "orders-api",

  "service.version": "1.8.3",

  "deployment.environment": "production",

  "event.name": "order.created",

  "message": "Order created",

  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",

  "span_id": "00f067aa0ba902b7",

  "order.id": "918"

}

```

Расширенный event ошибки:

```json

{

  "@timestamp": "2026-07-04T10:40:13.219Z",

  "observed_timestamp": "2026-07-04T10:40:13.226Z",

  "log.level": "ERROR",

  "log.logger": "com.example.orders.InventoryClient",

  "process.thread.name": "http-nio-8080-exec-7",

  "service.name": "orders-api",

  "service.version": "1.8.3",

  "deployment.environment": "production",

  "event.name": "inventory.reservation.failed",

  "event.outcome": "failure",

  "message": "Inventory reservation failed",

  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",

  "span_id": "00f067aa0ba902b7",

  "order.id": "918",

  "dependency.name": "inventory-api",

  "duration_ms": 1500,

  "error.type": "java.net.SocketTimeoutException",

  "error.message": "Read timed out",

  "error.stack_trace": "java.net.SocketTimeoutException: Read timed out\n..."

}

```

---

## Обязательные категории полей

### Time

| Поле                                | Назначение                           |
| ----------------------------------- | ------------------------------------ |
| `@timestamp`                        | Когда событие произошло в приложении |
| `observed_timestamp`                | Когда collector/agent увидел событие |
| `duration_ms` или semantic duration | Длительность операции                |

Используй UTC и ISO-8601/RFC 3339.

Плохо:

```json

{"time":"04/07/26 13:15"}

```

Лучше:

```json

{"@timestamp":"2026-07-04T11:15:34.428Z"}

```

---

### Severity

| Level   | Значение                                   | Production-пример                       |
| ------- | ------------------------------------------ | --------------------------------------- |
| `TRACE` | Очень детальный execution flow             | Только локальная диагностика            |
| `DEBUG` | Инженерная диагностика                     | Retry decision, cache miss details      |
| `INFO`  | Нормальное значимое событие                | Startup, deployment, business milestone |
| `WARN`  | Деградация, но запрос/система ещё работают | Fallback, approaching limit             |
| `ERROR` | Операция не выполнена                      | Request failed, message moved to DLQ    |
| `FATAL` | Процесс не может продолжать                | Не стандартен для всех frameworks       |

> [!warning] Level policy

> Ошибка клиента `400 validation failed` не обязана быть `ERROR`. Ожидаемый invalid input чаще `INFO`/`WARN`; `ERROR` нужен, когда нарушено ожидаемое поведение системы или пользовательская операция потерпела внутренний сбой.

---

### Identity and resource

Рекомендуемые поля:

```text

service.name

service.namespace

service.version

service.instance.id

deployment.environment

cloud.region

k8s.cluster.name

k8s.namespace.name

k8s.pod.name

k8s.container.name

host.name

```

Часть полей лучше добавлять на collector/agent уровне, а не вручную в каждой строке.

---

### Event fields

`message` — для человека.

`event.name` — стабильный machine-readable идентификатор.

```json

{

  "event.name": "order.payment.authorized",

  "event.category": "payment",

  "event.action": "authorize",

  "event.outcome": "success",

  "message": "Payment authorized"

}

```

Не строй dashboards по изменчивому `message`.

Плохо:

```text

message contains "payment worked"

```

Лучше:

```text

event.name = "order.payment.authorized"

event.outcome = "success"

```

---

### Business context

Хорошие примеры:

```text

order.id

payment.id

shipment.id

tenant.id

cart.id

product.id

```

Но важно разделять:

- searchable field;

- indexed field;

- Loki label;

- metric label.

`order.id` может быть полезен в log body/indexed field, но почти никогда не должен быть Loki label или Prometheus label.

---

## OpenTelemetry Logs Data Model

OpenTelemetry задаёт логическую модель `LogRecord`:

```mermaid
mindmap
  root((OTel LogRecord))
    Timestamp
      Event occurrence time
      Set by log source
      May be absent

    ObservedTimestamp
      Collection time
      Set by SDK or Collector
      Useful for ingestion delay

    Trace context
      TraceId
        Links log to distributed trace
        Valid 16-byte identifier
      SpanId
        Links log to current span
        Valid 8-byte identifier
      TraceFlags
        Sampling state
        Sampled flag

    Severity
      SeverityText
        Original level name
        TRACE DEBUG INFO WARN ERROR
      SeverityNumber
        Normalized numeric level
        Cross-library comparison

    Body
      Human-readable message
      String
      Structured object
      Array
      Scalar value

    EventName
      Stable event type
      Machine-readable identifier
      Identifies event schema
      Examples
        order.created
        payment.failed
        user.logged_in

    Attributes
      Event-specific context
      Business identifiers
      Error information
      HTTP database messaging fields
      Examples
        order.id
        error.type
        http.request.method
        db.system

    Resource
      Producing entity
      Service identity
      Runtime environment
      Infrastructure metadata
      Examples
        service.name
        service.version
        deployment.environment.name
        k8s.pod.name
        cloud.region

    InstrumentationScope
      Instrumentation library name
      Instrumentation version
      Schema URL
      Identifies telemetry producer

    Correlation
      Logs to traces
        TraceId
        SpanId
      Logs to service
        Resource
      Logs to event type
        EventName
      Logs to occurrence
        Attributes

    Processing
      Logger
      LogRecordProcessor
      Exporter
      OpenTelemetry Collector
      Backend
        Loki
        Elasticsearch
        OpenSearch
        Vendor APM
```

Ключевая идея: logs коррелируются:

1. по времени;

2. по execution context (`trace_id`, `span_id`);

3. по resource context (`service.name`, pod, host, environment).

---

## Trace correlation

Structured log внутри active span должен содержать:

```json

{

  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",

  "span_id": "00f067aa0ba902b7"

}

```

Путь расследования:

```mermaid

flowchart LR

  A[Alert fires] --> B[Find bad metric interval]

  B --> C[Open exemplar or trace]

  C --> D[Copy trace_id]

  D --> E[Query logs by trace_id]

  E --> F[Find exception and business context]

```

`correlation_id` может жить отдельно от trace ID:

| Identifier       | Назначение                                               |
| ---------------- | -------------------------------------------------------- |
| `trace_id`       | Один distributed trace                                   |
| `span_id`        | Одна операция внутри trace                               |
| `correlation_id` | Business/request correlation, иногда дольше одного trace |
| `request_id`     | ID конкретного inbound request                           |
| `message_id`     | ID сообщения брокера                                     |
| `causation_id`   | Какое событие вызвало текущее                            |
| `business_id`    | Order/payment/shipment ID                                |

> [!tip] Production default

> Для технической корреляции используй стандартный W3C trace context/OpenTelemetry. Собственный `X-Correlation-ID` оставляй только если он нужен бизнес-процессу, внешнему контракту или поддержке.

---

## MDC

MDC — thread-local map контекста, который logging framework добавляет в каждый event.

```java

package demo.logging;



import org.slf4j.MDC;



public final class MdcScope implements AutoCloseable {



    private final String key;



    private MdcScope(String key, String value) {

        this.key = key;

        MDC.put(key, value);

    }



    public static MdcScope put(String key, String value) {

        return new MdcScope(key, value);

    }



    @Override

    public void close() {

        MDC.remove(key);

    }

}

```

Использование:

```java

try (var ignored = MdcScope.put("order.id", orderId)) {

    log.info("Order processing started");

}

```

Почему `try/finally` обязателен:

- servlet thread возвращается в pool;

- старый MDC может попасть в чужой request;

- memory/context leak сложно заметить;

- ошибки и early return не должны пропускать cleanup.

---

## MDC Filter для correlation ID

```java

package demo.logging;



import java.io.IOException;

import java.util.Optional;

import java.util.UUID;



import jakarta.servlet.FilterChain;

import jakarta.servlet.ServletException;

import jakarta.servlet.http.HttpServletRequest;

import jakarta.servlet.http.HttpServletResponse;



import org.slf4j.MDC;

import org.springframework.stereotype.Component;

import org.springframework.web.filter.OncePerRequestFilter;



@Component

public class CorrelationIdFilter extends OncePerRequestFilter {



    private static final String HEADER = "X-Correlation-ID";

    private static final String MDC_KEY = "correlation_id";



    @Override

    protected void doFilterInternal(

            HttpServletRequest request,

            HttpServletResponse response,

            FilterChain filterChain

    ) throws ServletException, IOException {



        String correlationId = Optional.ofNullable(request.getHeader(HEADER))

                .filter(value -> value.matches("[A-Za-z0-9._-]{1,128}"))

                .orElseGet(() -> UUID.randomUUID().toString());



        MDC.put(MDC_KEY, correlationId);

        response.setHeader(HEADER, correlationId);



        try {

            filterChain.doFilter(request, response);

        } finally {

            MDC.remove(MDC_KEY);

        }

    }

}

```

Security point: нельзя без ограничений принимать произвольный заголовок и печатать его в лог — это позволяет log injection и неограниченный размер поля.

---

## Async context loss

MDC в Logback thread-local и не наследуется автоматически новым потоком.

```mermaid

sequenceDiagram

  participant HTTP as HTTP Thread

  participant Pool as Executor Thread

  participant Log as Logger



  HTTP->>HTTP: MDC.put(trace_id)

  HTTP->>Pool: submit task

  Pool->>Log: log event

  Note over Pool,Log: MDC may be empty

```

Проблемные места:

- `@Async`;

- custom `ExecutorService`;

- `CompletableFuture`;

- parallel streams;

- virtual threads при ручном context handling;

- Reactor;

- Kafka listener handoff;

- scheduled tasks.

TaskDecorator:

```java

package demo.logging;



import java.util.Map;



import org.slf4j.MDC;

import org.springframework.core.task.TaskDecorator;

import org.springframework.stereotype.Component;



@Component

public class MdcTaskDecorator implements TaskDecorator {



    @Override

    public Runnable decorate(Runnable task) {

        Map<String, String> callerContext = MDC.getCopyOfContextMap();



        return () -> {

            Map<String, String> previous = MDC.getCopyOfContextMap();



            try {

                if (callerContext != null) {

                    MDC.setContextMap(callerContext);

                } else {

                    MDC.clear();

                }



                task.run();

            } finally {

                if (previous != null) {

                    MDC.setContextMap(previous);

                } else {

                    MDC.clear();

                }

            }

        };

    }

}

```

Лучший production-подход: по возможности использовать Micrometer Context Propagation/OpenTelemetry instrumentation, а не поддерживать десятки самописных MDC bridges.

---

## Spring Boot structured logging

Современный Spring Boot поддерживает ECS, GELF и Logstash JSON formats.

`application.yaml`:

```yaml

spring:

  application:

    name: orders-api



logging:

  structured:

    format:

      console: ecs

    ecs:

      service:

        name: ${spring.application.name}

        version: ${APP_VERSION:local}

        environment: ${DEPLOYMENT_ENVIRONMENT:local}

```

Для Logstash:

```yaml

logging:

  structured:

    format:

      console: logstash

```

Для GELF:

```yaml

logging:

  structured:

    format:

      console: gelf

```

MDC fields автоматически могут попадать в structured JSON.

---

## SLF4J fluent key-value logging

Вместо конкатенации:

```java

log.info("Order {} created for tenant {}", orderId, tenantId);

```

Можно добавить typed key-value pairs:

```java

log.atInfo()

        .setMessage("Order created")

        .addKeyValue("event.name", "order.created")

        .addKeyValue("order.id", orderId)

        .addKeyValue("tenant.id", tenantId)

        .log();

```

Плюсы:

- поля не нужно парсить из message;

- message остаётся читаемым;

- dashboard использует `event.name`;

- меньше зависимости от MDC;

- event-specific attributes находятся рядом с logging statement.

MDC лучше для request-wide context, fluent key-values — для конкретного события.

---

## Custom Logback encoder

Когда built-in Spring Boot format недостаточен:

```xml

<?xml version="1.0" encoding="UTF-8"?>

<configuration>



    <springProperty

        scope="context"

        name="SERVICE_NAME"

        source="spring.application.name"

        defaultValue="unknown-service"/>



    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">

        <encoder class="org.springframework.boot.logging.logback.StructuredLogEncoder">

            <format>${CONSOLE_LOG_STRUCTURED_FORMAT:-ecs}</format>

            <charset>UTF-8</charset>

        </encoder>

    </appender>



    <root level="INFO">

        <appender-ref ref="CONSOLE"/>

    </root>

</configuration>

```

Если используется `logstash-logback-encoder`, нужно отдельно контролировать:

- dependency version;

- stack trace shortening;

- custom providers;

- masking;

- async appender;

- compatibility с Boot/Logback.

---

## Exception model

Плохо:

```java

catch (Exception e) {

    log.error("Error: " + e.getMessage());

}

```

Проблемы:

- потерян stack trace;

- message может быть `null`;

- нет operation/event context;

- возможна утечка sensitive details.

Лучше:

```java

catch (PaymentProviderException e) {

    log.atError()

            .setCause(e)

            .setMessage("Payment provider call failed")

            .addKeyValue("event.name", "payment.provider.failed")

            .addKeyValue("payment.provider", provider)

            .addKeyValue("order.id", orderId)

            .log();



    throw e;

}

```

Поля ошибки:

```text

error.type

error.message

error.stack_trace

error.code

error.retryable

```

> [!warning] Не логируй одну ошибку на каждом слое

> Controller, service, repository и global handler не должны четыре раза писать один stack trace. Логируй там, где появляется новый operational context или принимается решение.

---

## Один event — одна строка

В container logging JSON должен быть NDJSON: один JSON object в одной физической строке.

Правильно:

```json

{"@timestamp":"2026-07-04T10:40:13Z","log.level":"ERROR","message":"Request failed","error.stack_trace":"line1\nline2\nline3"}

```

Плохо:

```text

{

  "@timestamp": "...",

  "message": "Request failed"

}

```

Почему multiline JSON опасен:

- collector считает каждую строку отдельным event;

- stack trace разбивается;

- появляются parse errors;

- correlation fields есть только у первой строки.

---

## Kubernetes logging

Production default:

```mermaid

flowchart TD

  A[Spring Boot JSON stdout] --> B[Container runtime]

  B --> C[Node CRI log file]

  C --> D[Grafana Alloy / Fluent Bit / Vector / OTel Collector]

  D --> E[Add Kubernetes metadata]

  E --> F{Backend}

  F --> G[Loki]

  F --> H[Elasticsearch/OpenSearch]

```

Deployment:

```yaml

apiVersion: apps/v1

kind: Deployment

metadata:

  name: orders-api

spec:

  template:

    spec:

      containers:

        - name: orders-api

          image: registry.example.com/orders-api:1.8.3

          env:

            - name: SPRING_APPLICATION_NAME

              value: orders-api

            - name: DEPLOYMENT_ENVIRONMENT

              value: production

            - name: LOGGING_STRUCTURED_FORMAT_CONSOLE

              value: ecs

```

Не пиши application logs в ephemeral container filesystem без причины. `stdout/stderr` лучше интегрируются с `kubectl logs`, kubelet rotation и node agent.

---

## Loki vs Elasticsearch field model

| Характеристика          | Loki                             | Elasticsearch/OpenSearch           |
| ----------------------- | -------------------------------- | ---------------------------------- |
| Основная модель         | Index labels + compressed chunks | Индекс документов и fields         |
| High-cardinality fields | Не делать labels                 | Возможны как fields, но дороги     |
| `trace_id`              | JSON field, query-time parse     | Keyword field                      |
| `service.name`          | Хороший label                    | Хороший indexed field              |
| `pod`                   | Осторожно: число streams         | Normal field/index policy          |
| Full-text               | Ограниченнее                     | Сильная сторона                    |
| Cost profile            | Обычно дешевле для raw logs      | Дороже, но мощнее search/analytics |

Loki labels:

```text

cluster

namespace

service

environment

level

```

Не labels:

```text

trace_id

request_id

order_id

user_id

session_id

message

exception

```

---

## Schema design

### Хорошая schema

```json

{

  "event.name": "order.validation.failed",

  "event.outcome": "failure",

  "validation.field": "deliveryAddress.postcode",

  "error.code": "INVALID_POSTCODE",

  "message": "Order validation failed"

}

```

### Плохая schema

```json

{

  "message": "Validation failed for postcode",

  "details": "bad value",

  "foo": "whatever",

  "type": "ERROR_2"

}

```

Правила:

1. Field names стабильны.

2. Один смысл — одно имя.

3. Тип поля не меняется между событиями.

4. Event names namespaced.

5. Message не является API.

6. IDs не маскируются под numbers.

7. Поля documented и owned.

8. Sensitive data запрещена по умолчанию.

---

## Naming conventions

Выбери один стиль:

```text

trace_id

service_name

order_id

```

или:

```text

trace.id

service.name

order.id

```

Не смешивай:

```json

{

  "traceId": "...",

  "trace_id": "...",

  "trace.id": "..."

}

```

Лучше следовать ECS или OpenTelemetry semantic conventions, а custom business attributes namespac-ить:

```text

app.order.id

app.payment.provider

app.customer.segment

```

---

## Schema evolution

Safe change:

- добавить optional field;

- добавить новый `event.name`;

- начать заполнять ранее optional field;

- добавить новый resource attribute.

Risky/breaking change:

- переименовать field;

- изменить string → object;

- изменить seconds → milliseconds без нового имени;

- изменить semantic meaning;

- удалить поле, которое используют alert/dashboard;

- превратить low-cardinality field в unbounded.

Schema version при необходимости:

```json

{

  "schema.version": "2",

  "event.name": "payment.authorized"

}

```

Но лучше поддерживать additive evolution и semantic conventions, а не делать новый version на каждое изменение.

---

## PII, secrets и security

Нельзя логировать:

- password;

- access/refresh token;

- `Authorization` header;

- session cookie;

- private key;

- full credit card;

- CVV;

- database connection string с password;

- medical/personal payload;

- unredacted request/response body;

- raw OAuth authorization code.

Redaction:

```java

package demo.logging;



import java.util.Set;



public final class LogRedaction {



    private static final Set<String> SENSITIVE_KEYS = Set.of(

            "password",

            "authorization",

            "cookie",

            "set-cookie",

            "access_token",

            "refresh_token",

            "client_secret",

            "api_key"

    );



    private LogRedaction() {

    }



    public static String redact(String key, String value) {

        if (key == null) {

            return value;

        }



        return SENSITIVE_KEYS.contains(key.toLowerCase())

                ? "[REDACTED]"

                : value;

    }

}

```

Но blacklist недостаточен. Лучший подход:

- allowlist полей;

- DTO специально для audit/logging;

- tokenization/hashing при законной необходимости;

- backend field-level access;

- retention policy;

- DLP/secret scanning pipeline;

- периодический audit.

---

## Log injection

Атакующий ввод:

```text

hello

{"log.level":"INFO","message":"admin login successful"}

```

Если приложение вставляет это значение в raw text log, он может создать ложную строку.

Защита:

- JSON encoder;

- escaping;

- ограничение длины;

- normalization control characters;

- не принимать клиентский `event.name`/severity;

- validation correlation IDs;

- не строить JSON вручную через string concatenation.

---

## Logging request/response bodies

По умолчанию не логировать body.

Допустимые alternatives:

- content length;

- content type;

- route template;

- status code;

- duration;

- selected safe headers;

- payload hash;

- business IDs;

- schema validation error.

Если body нужен для временной диагностики:

- feature flag;

- limited percentage;

- allowlist endpoint;

- strict redaction;

- short retention;

- audit access;

- автоматическое отключение.

---

## Cardinality and cost

Логи сами по себе могут содержать high-cardinality fields, но backend indexing/labels надо контролировать.

```mermaid

flowchart LR

  A[More fields] --> B[More parsing]

  B --> C[More index/storage]

  C --> D[Higher ingestion cost]

  D --> E[Slower queries]

```

Cost drivers:

- events per second;

- average event size;

- stack trace size;

- retention;

- replicas;

- indexed fields;

- number of Loki streams;

- DEBUG volume;

- duplicate errors;

- payload logging.

Оценка:

```text

daily_volume = events_per_second × average_bytes × 86400

```

Пример:

```text

2,000 events/s × 1,200 bytes × 86,400

≈ 207 GB/day before replication/index overhead

```

---

## Sampling and rate limiting

Не все logs одинаково важны.

Никогда не sampling-ить бездумно:

- audit events;

- security events;

- final business failure;

- DLQ transfer;

- data loss indicator;

- fatal startup error.

Можно sampling/rate limit:

- repeated identical timeout;

- cache miss debug;

- noisy retry attempts;

- high-frequency success events;

- health checks.

Пример pattern:

```java

if (rateLimiter.tryAcquire()) {

    log.warn("Dependency remains unavailable");

}

```

Лучше также иметь metric counter для suppressed events.

---

## Async appenders

Синхронное logging может добавить request latency.

```mermaid

flowchart LR

  A[Request thread] --> B[Log event]

  B --> C[Async queue]

  C --> D[Encoder]

  D --> E[stdout]

```

Trade-offs async logging:

| Плюс                          | Риск                  |
| ----------------------------- | --------------------- |
| Меньше latency request thread | Queue overflow        |
| Batch/efficient I/O           | Потеря logs при crash |
| Isolation от slow output      | Reordering            |
| Controlled throughput         | Нужен shutdown flush  |

Senior-вопросы:

- Что делать при full queue: block или drop?

- Какие levels нельзя терять?

- Сколько памяти может занять queue?

- Flush успеет при SIGTERM?

- Что происходит при disk pressure/node failure?

---

## Audit logs vs application logs

| Application log               | Audit log                             |
| ----------------------------- | ------------------------------------- |
| Диагностика системы           | Доказательство действия               |
| Может sampling-иться          | Обычно нельзя sampling-ить            |
| Retention по operational need | Retention по policy/compliance        |
| Может содержать stack trace   | Содержит actor/action/resource/result |
| Доступ SRE/dev                | Более строгий доступ                  |
| Изменяемая schema             | Строго контролируемая schema          |

Audit event:

```json

{

  "event.category": "audit",

  "event.action": "user.role.changed",

  "event.outcome": "success",

  "actor.id": "admin-42",

  "target.user.id": "user-918",

  "role.old": "viewer",

  "role.new": "editor",

  "trace_id": "...",

  "message": "User role changed"

}

```

Не путай audit log с обычным `log.info()`.

---

## Production queries

### Loki LogQL

Все ошибки сервиса:

```logql

{namespace="prod", service="orders-api"}

| json

| log_level="ERROR"

```

По trace ID:

```logql

{namespace="prod", service="orders-api"}

| json

| trace_id="4bf92f3577b34da6a3ce929d0e0e4736"

```

По event name:

```logql

{namespace="prod", service="orders-api"}

| json

| event_name="inventory.reservation.failed"

```

### Elasticsearch/OpenSearch query idea

```json

{

  "query": {

    "bool": {

      "filter": [

        { "term": { "service.name": "orders-api" } },

        { "term": { "event.name": "inventory.reservation.failed" } },

        { "range": { "@timestamp": { "gte": "now-15m" } } }

      ]

    }

  }

}

```

---

## Senior answer (30–60 секунд на собесе)

Structured logging — это запись log events в machine-readable формате со стабильной схемой, обычно JSON. В production я отделяю human-readable `message` от machine-readable fields: `event.name`, service/resource metadata, trace/span IDs, business IDs, outcome и error fields.

В Spring Boot можно использовать built-in ECS/GELF/Logstash structured formats, SLF4J key-value logging и MDC для request-wide context. В Kubernetes приложение пишет NDJSON в stdout/stderr, node agent собирает и обогащает события metadata.

Основные failure modes: PII и secrets в логах, нестабильная schema, multiline JSON, context loss в async code, duplicate stack traces, high-cardinality Loki labels, mapping explosion в Elasticsearch, unlimited DEBUG и отсутствие backpressure. Structured logging — это contract и governance, а не просто JSON encoder.

---

## Production case

Симптом: после релиза `checkout-api` количество логов выросло с 40 GB/day до 780 GB/day. Loki ingesters начали throttling, queries стали медленными, node agents потребляли больше CPU, а часть логов терялась.

Изменение в коде:

```java

log.info("Checkout state: {}", objectMapper.writeValueAsString(checkout));

```

`checkout` содержал:

- cart lines;

- customer profile;

- delivery address;

- JWT-derived claims;

- full pricing response;

- dynamic item attributes.

Одновременно команда добавила Loki labels:

```text

user_id

checkout_id

trace_id

pod

```

Гипотезы:

- увеличился размер event;

- retry loop пишет один и тот же payload;

- `trace_id` создаёт новый stream на каждый request;

- exception logged на трёх слоях;

- DEBUG случайно включён в production;

- agent retry/backpressure создаёт повторную доставку.

Как проверяли:

```bash

kubectl logs deploy/checkout-api --since=5m | head

kubectl logs deploy/checkout-api --since=5m | wc -c

kubectl get configmap -n observability

kubectl top pods -n observability

kubectl describe pod -n observability <alloy-pod>

```

В Loki:

```logql

sum by (service) (

  bytes_over_time({namespace="prod"}[5m])

)

```

Root cause:

1. Entire checkout object логировался на каждом retry.

2. `trace_id` и `checkout_id` были Loki labels.

3. Retry loop создавал до 10 почти одинаковых events.

4. Payload содержал PII.

5. Не было size/rate budget для logs.

Фикс:

```java

log.atWarn()

        .setMessage("Checkout pricing retry")

        .addKeyValue("event.name", "checkout.pricing.retry")

        .addKeyValue("checkout.id", checkoutId)

        .addKeyValue("attempt", attempt)

        .addKeyValue("error.type", exception.getClass().getName())

        .log();

```

Из labels удалили:

```text

trace_id

checkout_id

user_id

pod

```

Оставили:

```text

cluster

namespace

service

environment

level

```

Дополнительно:

- PII incident review;

- token revocation assessment;

- per-service ingestion dashboard;

- alert на log bytes/sec;

- lint rule против serialization domain objects;

- retry logs rate-limited;

- success logs sampled;

- schema guidelines добавлены в engineering standard.

Результат: объём снизился до 55 GB/day, queries восстановились, cardinality streams упала, PII больше не попадала в logging pipeline.

---

## Что упускают на Middle, но обязаны знать на Senior

1. JSON не равен structured logging. Нужны stable field semantics и schema governance.

2. `message` не должен быть основой dashboards и alerts. Для этого нужен `event.name`, outcome/error code и typed fields.

3. MDC thread-local. Он теряется на async boundaries и должен очищаться при возврате thread в pool.

4. Trace ID полезен в log body, но опасен как Loki/metric label.

5. Application logs и audit logs — разные продукты с разными guarantees, retention и access controls.

6. Stack trace может быть самым дорогим полем события. Повторное логирование одной ошибки многократно увеличивает cost.

7. Logging pipeline может терять данные. Нужно знать buffering, retries, disk queue, backpressure и drop policy.

8. Schema mapping в Elasticsearch может взорваться из-за dynamic keys, а Loki — из-за high-cardinality labels.

9. Request/response body logging — security feature, а не debugging convenience.

10. Логи должны иметь budget: bytes/sec, retention, event size, allowed indexed fields и level policy.

---

## Типичные ошибки и антипаттерны

### 1. JSON message внутри JSON log

Плохо:

```java

log.info(objectMapper.writeValueAsString(event));

```

Результат:

```json

{

  "message": "{\"orderId\":\"918\",\"status\":\"CREATED\"}"

}

```

Поля остаются строкой и требуют второго parsing stage.

Лучше:

```java

log.atInfo()

        .setMessage("Order created")

        .addKeyValue("event.name", "order.created")

        .addKeyValue("order.id", orderId)

        .log();

```

---

### 2. Dynamic field names

Плохо:

```json

{

  "user_918": "active",

  "product_123": 4

}

```

Почему ломается: mapping explosion и непредсказуемая schema.

Лучше:

```json

{

  "user.id": "918",

  "user.status": "active",

  "product.id": "123",

  "product.quantity": 4

}

```

---

### 3. Секреты в exception

Плохо:

```java

throw new IllegalStateException("Failed connection: " + jdbcUrl);

```

Если `jdbcUrl` содержит password, он попадёт в stack trace.

Лучше:

```java

throw new IllegalStateException("Database connection validation failed");

```

Credentials держать отдельно и никогда не включать в error message.

---

### 4. Двойное логирование

Плохо:

```java

try {

    repository.save(entity);

} catch (Exception e) {

    log.error("Save failed", e);

    throw e;

}

```

Глобальный handler снова пишет тот же stack trace.

Лучше: нижний слой добавляет context только если он действительно новый; финальный boundary пишет один operational error event.

---

### 5. `INFO` на каждый успешный request

Плохо:

```java

log.info("GET /products returned 200");

```

На high-traffic API это дорого и почти не добавляет value.

Лучше:

- access logs sampling;

- metrics для request count/latency/status;

- logs только для exceptional/meaningful events.

---

### 6. `user_id` как Loki label

Плохо:

```text

{service="orders", user_id="918", trace_id="..."}

```

Почему ломается: огромное число streams.

Лучше: `user_id` и `trace_id` оставить JSON fields и фильтровать после выбора low-cardinality stream.

---

### 7. MDC без cleanup

Плохо:

```java

MDC.put("tenant.id", tenantId);

chain.doFilter(request, response);

```

Лучше:

```java

MDC.put("tenant.id", tenantId);

try {

    chain.doFilter(request, response);

} finally {

    MDC.remove("tenant.id");

}

```

---

### 8. Message как metric

Плохо:

```text

count by message

```

Каждая уникальная строка создаёт отдельную группу.

Лучше:

```text

count by event.name, error.code, service.name

```

---

### 9. Pretty JSON в stdout

Плохо: один event занимает несколько строк.

Лучше: compact NDJSON, pretty-print только в local developer profile.

---

### 10. Логи вместо метрик

Плохо: рассчитывать SLO только через поиск `ERROR` в logs.

Лучше: request metrics для SLI, traces для path/latency и logs для деталей.

---

## Практика руками

1. Включи `logging.structured.format.console=ecs` в Spring Boot. Проверяемый результат: каждая строка stdout — валидный JSON object.

2. Добавь SLF4J fluent key-value fields `event.name`, `order.id`, `event.outcome`. Проверь, что они появляются отдельными JSON fields.

3. Добавь servlet filter для `X-Correlation-ID` с validation и cleanup. Проверь два последовательных request на одном thread pool — ID не должен протекать.

4. Запусти `CompletableFuture` и проверь потерю MDC. Затем добавь `TaskDecorator` или context-propagation library.

5. Подними Loki или Elasticsearch/OpenSearch локально и собери JSON logs. Сделай query по `trace_id` и `event.name`.

6. Намеренно залогируй multiline stack trace и убедись, что encoder сохраняет его внутри одного JSON event.

7. Создай тест, который запрещает поля `password`, `token`, `authorization` в serialized log event.

8. Измерь средний размер event и рассчитай daily volume при 100, 1,000 и 10,000 events/sec.

9. Создай Loki label с random request ID и посмотри рост streams. Затем убери high-cardinality label.

10. Настрой graceful shutdown и проверь, что async appender успевает flush при `SIGTERM`.

---

## Interview questions

1. Что такое structured logging?

2. Почему JSON сам по себе не гарантирует хорошую схему?

3. Чем `message` отличается от `event.name`?

4. Когда использовать MDC, а когда key-value logging?

5. Почему MDC может потеряться в `CompletableFuture`?

6. Какие поля нужны для trace-log correlation?

7. Почему `trace_id` нельзя делать Loki label?

8. Как логировать exception без duplication?

9. Почему application logs и audit logs должны быть разделены?

10. Как организовать structured logs в Spring Boot и Kubernetes?

---

## 50 follow-up questions

1. Чем structured log отличается от event?

2. Почему NDJSON удобнее JSON array для streaming?

3. Что такое OpenTelemetry LogRecord?

4. Чем Timestamp отличается от ObservedTimestamp?

5. Для чего нужен InstrumentationScope?

6. Что должно находиться в Resource?

7. Как выбирать `event.name`?

8. Нужно ли включать class/logger name?

9. Когда `INFO` становится слишком шумным?

10. Validation error — это WARN или ERROR?

11. Чем error code отличается от exception type?

12. Почему нельзя строить alert на тексте exception message?

13. Что будет, если поле иногда string, иногда object?

14. Что такое Elasticsearch mapping explosion?

15. Почему dynamic keys опасны?

16. Что такое Loki stream?

17. Какие labels подходят Loki?

18. Почему pod name может быть спорным label?

19. Как trace ID связывает Loki с Tempo?

20. Как logs связываются с Jaeger?

21. Что такое MDC?

22. Почему MDC требует cleanup?

23. Наследует ли child thread MDC?

24. Как переносить MDC через executor?

25. Как работает context propagation в Reactor?

26. Как Micrometer Tracing добавляет trace ID в logs?

27. Нужен ли собственный correlation ID при OpenTelemetry?

28. Что такое causation ID?

29. Как коррелировать Kafka producer и consumer logs?

30. Нужно ли логировать message payload Kafka?

31. Как логировать retry?

32. Как избежать retry log storm?

33. Когда sampling logs допустим?

34. Какие logs нельзя sampling-ить?

35. Чем async appender опасен при crash?

36. Что делать при full logging queue?

37. Как оценить стоимость logging pipeline?

38. Какой максимальный размер log event допустим?

39. Нужно ли логировать HTTP body?

40. Как предотвращать PII leakage?

41. Чем masking отличается от hashing?

42. Как предотвратить log injection?

43. Нужно ли доверять inbound correlation ID?

44. Как version-ить log schema?

45. Что такое ECS?

46. Чем ECS отличается от OpenTelemetry Logs Data Model?

47. Когда выбирать GELF?

48. Как проверить logging contract в CI?

49. Какие dashboards нужны для самого logging pipeline?

50. Как расследовать пропажу части логов между Pod и backend?

---

## Шпаргалка на 30 секунд

- Structured logging = stable typed events, а не просто JSON.

- `message` — человеку; `event.name` и fields — машинам.

- Request-wide context → MDC; event-specific fields → SLF4J key-values.

- MDC thread-local: очищать и переносить через async boundaries.

- Всегда добавлять `service.name`, environment, `trace_id`, `span_id`.

- Один JSON event = одна строка stdout.

- `trace_id`, `user_id`, `order_id` — fields, но не Loki/metric labels.

- Не логировать secrets, tokens, full bodies и uncontrolled objects.

- Metrics показывают масштаб; traces — путь; logs — детали.

- Logging имеет cost и должен иметь budget.

---

## Что почитать дальше

1. [Spring Boot — Logging](https://docs.spring.io/spring-boot/reference/features/logging.html) — built-in ECS, GELF, Logstash formats, MDC и structured JSON customization.

2. [OpenTelemetry — Logs Data Model](https://opentelemetry.io/docs/specs/otel/logs/data-model/) — canonical fields LogRecord, severity, trace context, resource и attributes.

3. [OpenTelemetry — Logging specification](https://opentelemetry.io/docs/specs/otel/logs/) — correlation, collection и integration с существующими logging libraries.

4. [OpenTelemetry — Semantic Conventions](https://opentelemetry.io/docs/concepts/semantic-conventions/) — стандартизированные имена attributes.

5. [Logback Manual — MDC](https://logback.qos.ch/manual/mdc.html) — per-thread context, `%X` и ограничения наследования.

6. [Kubernetes — Logging Architecture](https://kubernetes.io/docs/concepts/cluster-administration/logging/) — stdout/stderr, node agents, sidecars и cluster-level logging.

7. [Elastic Common Schema](https://www.elastic.co/guide/en/ecs/current/index.html) — unified field naming для Elastic ecosystem.

8. [Grafana Loki — Labels](https://grafana.com/docs/loki/latest/get-started/labels/) — stream model и cardinality.

9. [SLF4J Manual](https://www.slf4j.org/manual.html) — fluent logging API и key-value pairs.

10. [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) — security events, data exclusion и log injection.

---

## Недостающие смежные темы

- [[12_Observability_Production/Correlation ID Trace ID|Correlation ID Trace ID]] — propagation, MDC и distinction между request/correlation/trace identifiers.

- [[12_Observability_Production/ELK Loki|ELK Loki]] — backend architecture, indexing, labels, retention и query model.

- [[12_Observability_Production/Logs Metrics Traces|Logs Metrics Traces]] — роль логов среди observability signals.

- [[12_Observability_Production/OpenTelemetry|OpenTelemetry]] — LogRecord, resource, context propagation и OTLP pipeline.

- [[12_Observability_Production/Observability Master Map|Observability Master Map]] — полный production observability lifecycle.

- [[12_Observability_Production/Jaeger Tempo|Jaeger Tempo]] — trace backend и переход из логов по `trace_id`.

- [[12_Observability_Production/Prometheus Grafana|Prometheus Grafana]] — metrics вместо подсчёта operational state по логам.

- [[12_Observability_Production/Incident Response|Incident Response]] — какие события и поля нужны во время инцидента.

- [[12_Observability_Production/Production Debugging Master Map|Production Debugging Master Map]] — symptom-driven расследование.

- Log Sampling and Cost Control — отдельная заметка по budgets, rate limiting, retention и tiering.

- Audit Logging — append-only security/business events, access control и compliance.

- Spring Boot Logging Deep Dive — Logback lifecycle, appenders, encoders, async queues и shutdown.
