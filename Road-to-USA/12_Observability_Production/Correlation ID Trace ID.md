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

  - "[[12_Observability_Production/Observability Master Map|Observability Master Map]]"

  - "[[12_Observability_Production/OpenTelemetry|Distributed Tracing]]"

  - "Logging Best Practices"

  - "[[12_Observability_Production/OpenTelemetry|OpenTelemetry]]"

  - "Spring Boot Actuator"

  - "[[06_Spring_Enterprise/Spring Boot Autoconfiguration|Spring Boot Autoconfiguration]]"

  - "[[08_Integration_Kafka_Redis/Kafka Master Map|Kafka Master Map]]"

  - "[[11_Docker_Kubernetes_DevOps/Linux Networking TLS|Linux Networking TLS]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Debugging|Kubernetes Debugging]]"

  - "[[09_System_Design/API Design|API Design]]"

---

# Correlation ID Trace ID

## TL;DR

`Correlation ID` — общий идентификатор, по которому можно связать logs/events/requests внутри одного бизнес-запроса или операции. Его часто называют `requestId`, `correlationId`, `x-request-id`, `x-correlation-id`.

`Trace ID` — идентификатор distributed trace. Он объединяет spans одного end-to-end запроса в tracing-системе: Jaeger, Tempo, Zipkin, Datadog, New Relic, Honeycomb, Elastic APM и т.д. `Span ID` — идентификатор конкретной операции внутри trace: HTTP call, DB query, Kafka publish, method instrumentation.

На Senior-уровне важно понимать не только «добавить UUID в logs», а весь propagation path: входящий HTTP request → gateway → Spring filter/interceptor → MDC/logs → outgoing HTTP/gRPC/Kafka headers → downstream services → trace backend → log backend → alert/incident/debug flow.

Production-правило: один request должен иметь стабильный trace/correlation context, который автоматически попадает в structured logs, metrics exemplars/traces, outgoing calls, Kafka messages и error responses. Нельзя генерировать новый ID в каждом сервисе, нельзя доверять любому внешнему ID без валидации, нельзя класть PII/secrets в correlation headers или baggage.

---

## Mental model

Представь доставку заказа через несколько складов.

`Correlation ID` — это номер обращения в поддержке: по нему оператор ищет все записи, связанные с одной проблемой клиента. Он может быть бизнесовым и жить дольше одного HTTP-запроса: например, `orderId`, `paymentAttemptId`, `supportTicketId`, `requestId`.

`Trace ID` — это номер маршрута курьера внутри observability-системы. Он нужен, чтобы увидеть полный путь: API Gateway → Orders API → Payment API → PostgreSQL → Kafka → Notification Service.

`Span ID` — это отдельный участок пути: «проверили корзину», «сходили в payment», «записали заказ», «опубликовали событие».

Где метафора ломается как реальная distributed system:

- correlation ID может прийти от клиента, gateway или быть создан приложением;

- trace ID обычно создаётся tracing-инструментацией и распространяется стандартными headers;

- один бизнес correlation ID может включать несколько traces: retries, async jobs, scheduled reconciliation;

- один trace может проходить через несколько сервисов и thread-ов;

- logs сами по себе не знают про trace, пока `traceId`/`spanId` не попали в MDC или structured log fields;

- Kafka/async ломает причинную цепочку, если context не inject/extract в message headers;

- внешние headers нельзя слепо принимать: может быть spoofing, huge header, invalid format, PII.

> [!warning] Senior-формулировка

> Correlation ID — это operational/business linking identifier. Trace ID — это идентификатор distributed trace. В современном Spring Boot/OpenTelemetry `traceId` часто становится главным correlation ID для logs, но это не отменяет отдельный business correlation ID там, где нужен бизнесовый lifecycle.

---

## Как это работает внутри

В современном backend обычно есть два слоя:

1. **Application correlation** — `X-Correlation-ID`, `X-Request-ID`, `orderId`, `tenantId`, `operationId`.

2. **Distributed tracing context** — `traceparent`, `tracestate`, иногда `b3`, `x-b3-traceid`, `x-b3-spanid`, `baggage`.

```mermaid

flowchart TD

  A[Client request] --> B[API Gateway]

  B --> C[Orders API]

  C --> D[Payments API]

  C --> E[PostgreSQL]

  C --> F[Kafka topic]

  F --> G[Notification Service]



  B -. X-Correlation-ID .-> C

  C -. X-Correlation-ID .-> D

  C -. Kafka headers .-> F

  F -. Kafka headers .-> G



  B -. traceparent .-> C

  C -. traceparent .-> D

  C -. trace context headers .-> F

  F -. extracted context .-> G



  C --> H[Logs with traceId spanId correlationId]

  D --> I[Logs with traceId spanId correlationId]

  G --> J[Logs with traceId spanId correlationId]

  H --> K[Log backend]

  I --> K

  J --> K

  C --> L[Trace backend]

  D --> L

  G --> L

```

> [!note] Версия и scope

> Заметка ориентирована на Java/Spring Boot 3.x+, Micrometer Tracing/OpenTelemetry, Kubernetes/microservices и актуальную модель 2026 года. Концепции `correlationId`, MDC и distributed tracing стабильны давно, но production-default в Java-сервисах всё сильнее смещается к W3C Trace Context + OpenTelemetry + structured logging.

---

## Correlation ID vs Trace ID vs Span ID

| Термин          | Что означает                                  | Где живёт                               | Типичный формат            | Для чего нужен                              |
| --------------- | --------------------------------------------- | --------------------------------------- | -------------------------- | ------------------------------------------- |
| `correlationId` | Общий ID для связи logs/операций              | HTTP header, MDC, logs, message headers | UUID/string                | Найти все записи по одному запросу/операции |
| `requestId`     | ID конкретного входящего запроса              | Gateway/app logs/response header        | UUID/string                | Debug одного HTTP request                   |
| `traceId`       | ID distributed trace                          | `traceparent`, tracing context, MDC     | 16-byte hex / 32 hex chars | Склеить spans по всем сервисам              |
| `spanId`        | ID конкретной операции внутри trace           | tracing context, MDC                    | 8-byte hex / 16 hex chars  | Понять конкретную часть request path        |
| `parentSpanId`  | Span, от которого начался текущий span        | trace backend                           | 16 hex chars               | Восстановить дерево вызовов                 |
| `baggage`       | Дополнительные key-value, propagating context | HTTP headers/message headers            | key=value list             | Передать context downstream                 |

Коротко:

```text

correlationId = операционный/бизнесовый идентификатор для связывания событий

traceId       = технический идентификатор distributed trace

spanId        = конкретная операция внутри trace

```

> [!tip] Практическое правило

> Если уже есть OpenTelemetry/Micrometer tracing, не изобретай отдельный `traceId`. Используй стандартный trace context. Если нужен бизнесовый lifecycle через async/retries/batch — добавь отдельный `correlationId`/`operationId` и явно propagate его.

---

## W3C Trace Context

Современный стандартный HTTP propagation header — `traceparent`.

Пример:

```http

traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01

tracestate: vendor=value

```

Структура `traceparent`:

```text

version-trace-id-parent-id-trace-flags

```

| Поле          | Пример                             | Значение                |
| ------------- | ---------------------------------- | ----------------------- |
| `version`     | `00`                               | версия формата          |
| `trace-id`    | `4bf92f3577b34da6a3ce929d0e0e4736` | ID всего trace          |
| `parent-id`   | `00f067aa0ba902b7`                 | ID текущего parent span |
| `trace-flags` | `01`                               | flags, например sampled |

```mermaid

flowchart LR

  A[Incoming HTTP request] --> B[Extract traceparent]

  B --> C{Valid trace context?}

  C -->|yes| D[Continue existing trace]

  C -->|no| E[Create new trace]

  D --> F[Create server span]

  E --> F

  F --> G[Put traceId/spanId into MDC]

  F --> H[Inject traceparent into outgoing calls]

```

Почему это важно:

- vendor-neutral стандарт;

- поддерживается OpenTelemetry;

- работает между разными языками и сервисами;

- позволяет связывать traces/logs/metrics across services;

- лучше, чем кастомный `X-Trace-ID` без общей семантики.

> [!warning] Не путать

> `traceparent` — это не security header. Его нельзя использовать для авторизации, tenant isolation или доверенного identity. Это diagnostic context.

---

## Старые и альтернативные headers

| Header             | Где встречается                | Комментарий                                |
| ------------------ | ------------------------------ | ------------------------------------------ |
| `traceparent`      | W3C/OpenTelemetry              | Современный default                        |
| `tracestate`       | W3C/OpenTelemetry              | Vendor-specific trace state                |
| `baggage`          | W3C/OpenTelemetry              | Propagated key-value context               |
| `X-Request-ID`     | Nginx, ingress, legacy systems | Часто request-level correlation            |
| `X-Correlation-ID` | Enterprise/API systems         | Часто business/operation-level correlation |
| `b3`               | Zipkin B3 single header        | Legacy/interop                             |
| `X-B3-TraceId`     | Zipkin B3 multi header         | Legacy/interop                             |
| `X-Amzn-Trace-Id`  | AWS X-Ray                      | AWS ecosystem                              |

Production default:

- для tracing использовать `traceparent`/`tracestate`;

- для business correlation использовать отдельный validated `X-Correlation-ID`, если нужен;

- для совместимости можно временно поддерживать B3/AWS headers через configured propagators;

- не генерировать пять разных request IDs без понятной роли.

---

## MDC и logs в Java

`MDC` — Mapped Diagnostic Context. Это thread-local map, откуда logging framework берёт значения и добавляет их в каждую строку лога.

Пример log pattern:

```xml

<configuration>

  <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">

    <encoder>

      <pattern>%d{yyyy-MM-dd'T'HH:mm:ss.SSSXXX} %-5level [%thread] traceId=%X{traceId} spanId=%X{spanId} correlationId=%X{correlationId} %logger{36} - %msg%n</pattern>

    </encoder>

  </appender>



  <root level="INFO">

    <appender-ref ref="STDOUT" />

  </root>

</configuration>

```

Пример structured JSON log лучше для production:

```json

{

  "timestamp": "2026-07-03T13:10:15.123Z",

  "level": "INFO",

  "service": "orders-api",

  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",

  "spanId": "00f067aa0ba902b7",

  "correlationId": "ordreq-7fd7b6d2",

  "message": "Order created",

  "orderId": "ord-123"

}

```

> [!danger] Главный footgun

> MDC обычно thread-local. Если request переходит в другой thread, executor, `CompletableFuture`, Reactor pipeline или `@Async`, context может потеряться без специальных context propagation hooks/instrumentation.

---

## Spring Boot 3 + Micrometer Tracing

Spring Boot Actuator даёт auto-configuration для Micrometer Tracing. Micrometer Tracing — facade над tracing libraries, а backend/exporter может быть OpenTelemetry/OTLP, Zipkin/Brave и т.д.

Минимальная идея:

```yaml

management:

  tracing:

    sampling:

      probability: 0.1

  otlp:

    tracing:

      endpoint: http://otel-collector:4318/v1/traces

```

Для локального debug часто временно ставят sampling 100%:

```yaml

management:

  tracing:

    sampling:

      probability: 1.0

```

Но в production 100% sampling может быть дорогим.

```mermaid

flowchart TD

  A[Spring MVC/WebFlux request] --> B[Observation/Tracing instrumentation]

  B --> C[Create server span]

  C --> D[Put traceId/spanId into MDC]

  C --> E[Export span via OTLP]

  D --> F[Application logs]

  E --> G[OpenTelemetry Collector]

  G --> H[Tempo/Jaeger/Zipkin/Datadog/etc]

  F --> I[Loki/ELK/Splunk/etc]

  H --> J[Trace view]

  I --> K[Log search by traceId]

```

### Maven example

```xml

<dependencies>

  <dependency>

    <groupId>org.springframework.boot</groupId>

    <artifactId>spring-boot-starter-actuator</artifactId>

  </dependency>



  <dependency>

    <groupId>org.springframework.boot</groupId>

    <artifactId>spring-boot-starter-opentelemetry</artifactId>

  </dependency>

</dependencies>

```

В некоторых Spring Boot 3.x setup-ах встречается связка:

```xml

<dependency>

  <groupId>io.micrometer</groupId>

  <artifactId>micrometer-tracing-bridge-otel</artifactId>

</dependency>

<dependency>

  <groupId>io.opentelemetry</groupId>

  <artifactId>opentelemetry-exporter-otlp</artifactId>

</dependency>

```

> [!note] Версии

> Конкретные dependency names и auto-config details зависят от Spring Boot minor version. Проверяй official Spring Boot tracing docs для своей версии проекта.

---

## Custom Correlation ID Filter

Если нужен отдельный `X-Correlation-ID`, можно добавить servlet filter. Но он не должен ломать стандартный trace context.

```java

package demo.observability;



import jakarta.servlet.FilterChain;

import jakarta.servlet.ServletException;

import jakarta.servlet.http.HttpServletRequest;

import jakarta.servlet.http.HttpServletResponse;

import java.io.IOException;

import java.util.UUID;

import java.util.regex.Pattern;

import org.slf4j.MDC;

import org.springframework.core.Ordered;

import org.springframework.core.annotation.Order;

import org.springframework.stereotype.Component;

import org.springframework.web.filter.OncePerRequestFilter;



@Component

@Order(Ordered.HIGHEST_PRECEDENCE)

public class CorrelationIdFilter extends OncePerRequestFilter {



    private static final String HEADER = "X-Correlation-ID";

    private static final String MDC_KEY = "correlationId";

    private static final Pattern SAFE_VALUE = Pattern.compile("^[a-zA-Z0-9._:-]{1,128}$");



    @Override

    protected void doFilterInternal(

            HttpServletRequest request,

            HttpServletResponse response,

            FilterChain filterChain

    ) throws ServletException, IOException {

        String correlationId = resolveCorrelationId(request.getHeader(HEADER));



        MDC.put(MDC_KEY, correlationId);

        response.setHeader(HEADER, correlationId);



        try {

            filterChain.doFilter(request, response);

        } finally {

            MDC.remove(MDC_KEY);

        }

    }



    private String resolveCorrelationId(String incoming) {

        if (incoming != null && SAFE_VALUE.matcher(incoming).matches()) {

            return incoming;

        }

        return UUID.randomUUID().toString();

    }

}

```

Что здесь важно:

- не принимать бесконечно длинные headers;

- не принимать control characters/newlines;

- возвращать correlation ID в response для клиента/support;

- чистить MDC в `finally`, иначе ID может протечь в следующий request на том же thread;

- не использовать correlation ID как security decision.

---

## Outgoing HTTP propagation

Если ты используешь auto-instrumented `RestClient`, `RestTemplate` или `WebClient`, trace context обычно inject-ится автоматически. Отдельный business correlation ID нужно добавить явно.

### RestClient interceptor

```java

package demo.observability;



import java.io.IOException;

import org.slf4j.MDC;

import org.springframework.http.HttpRequest;

import org.springframework.http.client.ClientHttpRequestExecution;

import org.springframework.http.client.ClientHttpRequestInterceptor;

import org.springframework.http.client.ClientHttpResponse;



public class CorrelationIdClientInterceptor implements ClientHttpRequestInterceptor {



    private static final String HEADER = "X-Correlation-ID";



    @Override

    public ClientHttpResponse intercept(

            HttpRequest request,

            byte[] body,

            ClientHttpRequestExecution execution

    ) throws IOException {

        String correlationId = MDC.get("correlationId");

        if (correlationId != null && !correlationId.isBlank()) {

            request.getHeaders().set(HEADER, correlationId);

        }

        return execution.execute(request, body);

    }

}

```

### WebClient filter

```java

package demo.observability;



import org.slf4j.MDC;

import org.springframework.web.reactive.function.client.ClientRequest;

import org.springframework.web.reactive.function.client.ExchangeFilterFunction;



public final class CorrelationIdWebClientFilter {



    private static final String HEADER = "X-Correlation-ID";



    public static ExchangeFilterFunction addCorrelationId() {

        return (request, next) -> {

            String correlationId = MDC.get("correlationId");

            if (correlationId == null || correlationId.isBlank()) {

                return next.exchange(request);

            }



            ClientRequest newRequest = ClientRequest.from(request)

                    .header(HEADER, correlationId)

                    .build();

            return next.exchange(newRequest);

        };

    }

}

```

> [!warning] WebFlux nuance

> MDC is thread-local, while Reactor execution is not bound to one thread. Для WebFlux лучше опираться на Micrometer/OpenTelemetry Reactor context propagation, а не ручной MDC-only подход.

---

## Kafka propagation

HTTP tracing часто работает «из коробки», но Kafka/async ломается чаще.

Правильная модель:

1. producer inject context into message headers;

2. consumer extract context from message headers;

3. consumer processing span becomes child/linked span;

4. logs during consume contain traceId/spanId/correlationId;

5. retries/DLQ preserve или явно update correlation metadata.

```mermaid

sequenceDiagram

  participant API as Orders API

  participant Kafka as Kafka Topic

  participant Worker as Billing Consumer

  participant Logs as Log Backend

  participant Traces as Trace Backend



  API->>API: create HTTP server span

  API->>Kafka: publish message with trace/correlation headers

  Kafka->>Worker: deliver message

  Worker->>Worker: extract headers and create consumer span

  Worker->>Logs: log with traceId/spanId/correlationId

  API->>Traces: export producer span

  Worker->>Traces: export consumer span

```

Пример manual correlation header:

```java

package demo.messaging;



import java.nio.charset.StandardCharsets;

import org.apache.kafka.clients.producer.ProducerRecord;

import org.slf4j.MDC;



public final class KafkaCorrelationHeaders {



    public static void addCorrelationId(ProducerRecord<String, String> record) {

        String correlationId = MDC.get("correlationId");

        if (correlationId != null && !correlationId.isBlank()) {

            record.headers().add("X-Correlation-ID", correlationId.getBytes(StandardCharsets.UTF_8));

        }

    }

}

```

Consumer-side extraction:

```java

package demo.messaging;



import java.nio.charset.StandardCharsets;

import org.apache.kafka.common.header.Header;

import org.apache.kafka.common.header.Headers;

import org.slf4j.MDC;



public final class KafkaCorrelationExtractor {



    public static void withCorrelation(Headers headers, Runnable action) {

        Header header = headers.lastHeader("X-Correlation-ID");

        if (header != null) {

            MDC.put("correlationId", new String(header.value(), StandardCharsets.UTF_8));

        }

        try {

            action.run();

        } finally {

            MDC.remove("correlationId");

        }

    }

}

```

> [!tip] Senior note

> Для tracing context лучше использовать OpenTelemetry instrumentation for Kafka, а не писать собственный `traceparent` parser. Custom code нужен в основном для business correlation ID и legacy headers.

---

## Async, threads и context loss

Контекст часто теряется здесь:

| Место                           | Почему теряется                | Как лечить                                              |
| ------------------------------- | ------------------------------ | ------------------------------------------------------- |
| `@Async`                        | другой thread                  | TaskDecorator/context propagation                       |
| `CompletableFuture.supplyAsync` | ForkJoinPool/common pool       | explicit executor + context wrapper                     |
| Scheduler/background job        | нет incoming request           | создать новый root span + job correlation ID            |
| Reactor/WebFlux                 | нет fixed thread               | Reactor context propagation/Micrometer instrumentation  |
| Kafka consumer                  | context в headers, не в thread | extract headers before processing                       |
| Manual thread creation          | MDC не копируется              | не создавать raw threads; использовать managed executor |
| Retry/DLQ                       | новый execution path           | preserve correlation metadata                           |

Пример `TaskDecorator` для MDC:

```java

package demo.observability;



import java.util.Map;

import org.slf4j.MDC;

import org.springframework.core.task.TaskDecorator;



public class MdcTaskDecorator implements TaskDecorator {



    @Override

    public Runnable decorate(Runnable runnable) {

        Map<String, String> contextMap = MDC.getCopyOfContextMap();

        return () -> {

            Map<String, String> previous = MDC.getCopyOfContextMap();

            try {

                if (contextMap != null) {

                    MDC.setContextMap(contextMap);

                } else {

                    MDC.clear();

                }

                runnable.run();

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

> [!danger] Важно

> MDC propagation ≠ full tracing propagation. MDC копирует log context, но не обязательно создаёт корректные spans. Для tracing нужен Observation/Tracer/OpenTelemetry context propagation.

---

## Baggage

`Baggage` — propagated key-value context. Он может передать downstream, например, `tenantId`, `clientTier`, `region`, `experimentId`.

Но baggage опасен:

- автоматически уходит во внешние network calls;

- может попасть в logs/traces/metrics;

- может содержать PII по ошибке;

- увеличивает header size;

- может быть spoofed клиентом;

- не имеет built-in integrity checks как trusted business state.

| Можно                      | Нельзя                          |
| -------------------------- | ------------------------------- |
| `tenantType=enterprise`    | password/token                  |
| `clientTier=gold`          | email/passport/phone без policy |
| `experimentId=checkout-v2` | full JWT                        |
| `region=eu-west`           | payment card data               |
| `operationType=refund`     | private key                     |

> [!warning] Production-правило

> Baggage — не distributed session и не trusted authorization context. Всё sensitive/trusted нужно получать из validated token/session/server-side storage, а не из propagated diagnostic headers.

---

## Error response и support flow

Хороший API возвращает клиенту safe correlation/request ID, но не внутренние secrets и stacktrace.

```json

{

  "error": "ORDER_VALIDATION_FAILED",

  "message": "Order cannot be submitted",

  "correlationId": "b2a9d4d8-90f5-4c0d-9a6d-9a7c2c6a08c1",

  "timestamp": "2026-07-03T13:15:30Z"

}

```

Spring `ProblemDetail` example:

```java

package demo.api;



import java.net.URI;

import org.slf4j.MDC;

import org.springframework.http.HttpStatus;

import org.springframework.http.ProblemDetail;

import org.springframework.web.bind.annotation.ExceptionHandler;

import org.springframework.web.bind.annotation.RestControllerAdvice;



@RestControllerAdvice

public class ApiExceptionHandler {



    @ExceptionHandler(IllegalArgumentException.class)

    ProblemDetail handleValidation(IllegalArgumentException exception) {

        ProblemDetail problem = ProblemDetail.forStatus(HttpStatus.BAD_REQUEST);

        problem.setType(URI.create("https://errors.example.com/validation-failed"));

        problem.setTitle("Validation failed");

        problem.setDetail(exception.getMessage());

        problem.setProperty("correlationId", MDC.get("correlationId"));

        return problem;

    }

}

```

Support/debug path:

```text

Client sends screenshot with correlationId

→ Support searches logs by correlationId

→ Engineer opens log line with traceId

→ Engineer opens trace in Tempo/Jaeger

→ Engineer finds slow/error span

→ Engineer checks related metrics and downstream logs

```

---

## Logs ↔ Traces linking

Production observability должна отвечать на два вопроса:

1. Из лога можно перейти в trace?

2. Из trace можно перейти в logs конкретного span/request?

Минимальные fields в structured logs:

| Field           | Пример                     | Зачем             |
| --------------- | -------------------------- | ----------------- |
| `timestamp`     | `2026-07-03T13:10:15.123Z` | time correlation  |
| `level`         | `INFO`                     | filtering         |
| `service.name`  | `orders-api`               | service ownership |
| `environment`   | `prod`                     | env separation    |
| `traceId`       | `4bf...736`                | link to trace     |
| `spanId`        | `00f...2b7`                | link to span      |
| `correlationId` | `req-123`                  | support/debug     |
| `message`       | `Order created`            | human context     |
| `error.type`    | `TimeoutException`         | error grouping    |

Loki query example:

```logql

{service="orders-api", environment="prod"} | json | traceId="4bf92f3577b34da6a3ce929d0e0e4736"

```

Elasticsearch/Kibana idea:

```text

service.name:"orders-api" AND traceId:"4bf92f3577b34da6a3ce929d0e0e4736"

```

---

## Sampling

Tracing sampling решает, какие traces отправлять в backend.

| Sampling     | Что делает                           | Плюсы                              | Минусы                          |
| ------------ | ------------------------------------ | ---------------------------------- | ------------------------------- |
| Head-based   | решение в начале trace               | просто и дешево                    | можно пропустить rare error     |
| Tail-based   | решение после завершения trace       | можно сохранять errors/slow traces | нужен collector/backend support |
| Always on    | 100% traces                          | максимум debug                     | дорого                          |
| Always off   | 0% traces                            | дешево                             | нет tracing                     |
| Parent-based | downstream следует upstream decision | consistency                        | зависит от entry decision       |

> [!tip] Senior answer

> Даже если trace не sampled, `traceId` в logs может быть полезен. Но если span не экспортирован, переход из logs в trace backend может не найти trace.

---

## Security и trust boundaries

Correlation/tracing headers пересекают trust boundaries.

| Риск                 | Пример                                  | Защита                                |
| -------------------- | --------------------------------------- | ------------------------------------- |
| Header spoofing      | клиент прислал чужой `X-Correlation-ID` | validate/regenerate at edge           |
| Log injection        | header содержит newline/control chars   | allowlist chars/length                |
| PII leak             | `baggage: email=user@example.com`       | baggage policy/redaction              |
| Header bloat         | huge baggage/header                     | max header size                       |
| External propagation | baggage ушёл в third-party API          | filter outbound baggage               |
| Trust confusion      | tenant from header used for auth        | never authorize by diagnostic headers |
| High cardinality     | userId in metrics labels                | avoid high-cardinality metrics        |

Edge policy:

```text

At API Gateway:

- accept valid traceparent if trusted source or public policy allows

- generate/normalize X-Correlation-ID

- strip invalid diagnostic headers

- do not accept PII baggage from public internet

- forward safe diagnostic headers downstream

```

---

## Kubernetes / Ingress / Service Mesh

В Kubernetes chain может выглядеть так:

```mermaid

flowchart LR

  A[Client] --> B[Ingress Controller]

  B --> C[Service]

  C --> D[Pod: orders-api]

  D --> E[Pod: payment-api]

  D --> F[Kafka]



  B -. x-request-id .-> D

  D -. traceparent .-> E

  D -. trace context headers .-> F

```

Нюансы:

- Ingress/Nginx/Envoy может генерировать `x-request-id`;

- service mesh может inject/propagate trace headers;

- app-level tracing всё равно нужен для DB, Kafka, method spans и business attributes;

- sidecar tracing без application spans часто даёт только network-level картину;

- logs из sidecar и app должны иметь общий trace/correlation field или хотя бы common request ID.

Debug commands:

```bash

kubectl logs deploy/orders-api | grep 'correlationId='



kubectl logs deploy/orders-api | grep 'traceId=4bf92f3577b34da6a3ce929d0e0e4736'



kubectl exec deploy/orders-api -- printenv | grep OTEL



kubectl get configmap -n observability



kubectl logs deploy/otel-collector -n observability

```

---

## Production case

Симптом: пользователь сообщил ошибку `Payment timeout`, support дал `X-Correlation-ID`, но инженеры не могли найти полный flow. В logs `orders-api` ID был, в `payment-api` — нет. В Jaeger/Tempo trace обрывался после первого HTTP request. Kafka consumer для `payment-events` создавал новый trace на каждое сообщение.

Архитектура:

```mermaid

flowchart TD

  A[Mobile App] --> B[API Gateway]

  B --> C[Orders API]

  C --> D[Payments API]

  C --> E[Kafka payment-events]

  E --> F[Billing Worker]

  F --> G[Email Service]

```

Симптомы в logs:

```text

orders-api traceId=aaa spanId=111 correlationId=req-789 Payment request started

orders-api traceId=aaa spanId=112 correlationId=req-789 HTTP POST /payments timed out

payment-api traceId=bbb spanId=222 correlationId= Payment received

billing-worker traceId=ccc spanId=333 correlationId= Payment event consumed

```

Гипотезы:

- gateway создаёт `X-Correlation-ID`, но app не propagates outgoing;

- `RestTemplate` создаётся через `new RestTemplate()` без instrumented builder;

- Kafka producer не inject-ит headers;

- consumer не extract-ит trace context;

- log pattern не включает MDC fields;

- sampling выключил часть traces;

- async executor теряет MDC/context.

Проверки:

```bash

# Проверить входящий response header

curl -v https://api.example.com/orders \

  -H 'X-Correlation-ID: debug-req-789'



# Проверить, что app пишет correlationId

kubectl logs deploy/orders-api | grep 'debug-req-789'



# Проверить traceparent в downstream через тестовый echo сервис

curl -v http://orders-api.internal/test-downstream



# Проверить Kafka headers через kcat/kafka-console-consumer tooling

kcat -b kafka:9092 -t payment-events -C -f 'Headers: %h\nPayload: %s\n'



# Проверить OTel collector

kubectl logs deploy/otel-collector -n observability | grep -i error

```

Root cause:

1. В `orders-api` был custom `X-Correlation-ID` filter, но outgoing HTTP interceptor не добавлял этот header в requests.

2. `Payments API` создавал новый correlation ID, потому что входящий header отсутствовал.

3. Kafka instrumentation не была включена, поэтому producer/consumer spans не были связаны.

4. В async billing worker MDC не переносился в executor.

Фикс:

1. Перешли на стандартный W3C `traceparent` через OpenTelemetry/Micrometer auto-instrumentation.

2. Добавили явную propagation `X-Correlation-ID` для business support flow.

3. Все HTTP clients создаются через Spring-managed builder, а не `new`.

4. Включили Kafka instrumentation/context propagation.

5. Добавили MDC TaskDecorator для legacy async code.

6. Ввели structured JSON logs с обязательными fields: `service.name`, `traceId`, `spanId`, `correlationId`.

7. Добавили smoke test: один request должен появиться в logs минимум трёх сервисов с одним `traceId` или корректно связанным async context.

До:

```text

orders-api: correlationId есть, traceId aaa

payment-api: correlationId пустой, traceId bbb

billing-worker: correlationId пустой, traceId ccc

```

После:

```text

orders-api: traceId=aaa correlationId=req-789

payment-api: traceId=aaa correlationId=req-789

billing-worker: traceId=aaa correlationId=req-789

```

Что предотвратило повтор:

- platform starter для observability;

- запрет raw `new RestTemplate()` через ArchUnit/code review;

- contract test на propagation headers;

- log schema validation;

- dashboards: traces without logs, logs without traceId, missing correlationId rate;

- alert на OTel collector export failures;

- documentation: какие headers public, какие internal, какие forbidden.

---

## Что упускают на Middle, но обязаны знать на Senior

1. `correlationId` и `traceId` не всегда одно и то же. Trace ID технический и принадлежит tracing model; correlation ID может быть business/operation-level и жить дольше одного trace.

2. MDC thread-local. В async/reactive/Kafka/executor context легко теряется, если нет instrumentation или explicit propagation.

3. W3C `traceparent` — default modern propagation. Кастомный `X-Trace-ID` без стандарта плохо работает между сервисами, языками и vendors.

4. Logs должны быть structured. Plain text с ID внутри message хуже для search, dashboards, alerting и trace-log linking.

5. Baggage опасен. Он автоматически propagates across services и может утечь во внешние calls/logs/traces.

6. Sampling влияет на debug. `traceId` может быть в logs, но trace может отсутствовать в backend, если не sampled/exported.

7. Async messaging требует отдельной propagation модели. HTTP context не магически переходит в Kafka/RabbitMQ.

8. Edge trust boundary важен. Нельзя слепо принимать correlation/tracing headers из public internet без validation/normalization.

9. Service mesh не заменяет app instrumentation. Sidecar видит network, но не знает DB query, business operation, internal method spans.

10. Trace/log correlation должна тестироваться. Иначе в incident окажется, что ID есть только в одном сервисе.

---

## Типичные ошибки и антипаттерны

### 1. Генерировать новый correlation ID в каждом сервисе

Плохо:

```java

String correlationId = UUID.randomUUID().toString();

MDC.put("correlationId", correlationId);

```

Почему ломается: каждый сервис получает свой ID, full request flow не склеивается.

Лучше:

```text

Extract incoming ID → validate → reuse

If missing/invalid → generate once at edge/service entry

Propagate downstream

```

---

### 2. Не чистить MDC

Плохо:

```java

MDC.put("correlationId", id);

filterChain.doFilter(request, response);

```

Почему ломается: servlet threads переиспользуются. Старый ID может попасть в logs другого request.

Лучше:

```java

try {

    MDC.put("correlationId", id);

    filterChain.doFilter(request, response);

} finally {

    MDC.remove("correlationId");

}

```

---

### 3. Использовать correlation ID для авторизации

Плохо:

```java

String tenantId = request.getHeader("X-Tenant-ID");

// trust tenantId from public header

```

Почему ломается: diagnostic headers can be spoofed.

Лучше: tenant/user identity брать из verified JWT/session/server-side auth context.

---

### 4. Класть PII в baggage

Плохо:

```http

baggage: email=max@example.com,phone=+79999999999

```

Почему ломается: baggage может уйти во внешние сервисы и попасть в telemetry backend.

Лучше:

```http

baggage: clientTier=gold,experimentId=checkout-v2

```

---

### 5. Создавать HTTP client вручную

Плохо:

```java

RestTemplate restTemplate = new RestTemplate();

```

Почему ломается: можно обойти auto-configured interceptors/instrumentation.

Лучше:

```java

@Bean

RestTemplate restTemplate(RestTemplateBuilder builder) {

    return builder.build();

}

```

---

### 6. Логировать traceId только в message text

Плохо:

```java

log.info("traceId={} order created", traceId);

```

Почему ломается: field extraction зависит от regex/parsing и часто ломается.

Лучше: structured logging/MDC fields.

---

### 7. Думать, что Kafka сам перенесёт HTTP trace

Плохо:

```text

HTTP request had traceId, therefore Kafka consumer will have same traceId automatically.

```

Почему ломается: context должен быть injected into producer record headers and extracted by consumer.

---

### 8. Ставить 100% tracing sampling в production без бюджета

Плохо:

```yaml

management.tracing.sampling.probability: 1.0

```

Почему ломается: дорогой storage, network, collector/backend overload.

Лучше: sampling policy + error/slow trace retention + tail sampling where needed.

---

### 9. Не возвращать correlation ID клиенту

Плохо:

```json

{"error":"Internal server error"}

```

Почему ломается: support не может связать жалобу с logs.

Лучше:

```json

{"error":"Internal server error","correlationId":"req-123"}

```

---

### 10. Использовать слишком high-cardinality IDs в metrics labels

Плохо:

```text

http_requests_total{traceId="...", userId="..."}

```

Почему ломается: cardinality explosion, Prometheus/metrics backend degradation.

Лучше: IDs в logs/traces, а metrics labels — low-cardinality.

---

## Практика руками

1. В Spring Boot сервисе включи tracing и structured logs. Проверяемый результат: каждая log line внутри request содержит `traceId` и `spanId`.

2. Добавь `X-Correlation-ID` filter. Проверяемый результат: если header пришёл, он появляется в response и logs; если не пришёл, генерируется новый.

3. Сделай вызов Service A → Service B через Spring-managed `RestClient`/`WebClient`. Проверяемый результат: в обоих сервисах один `traceId`.

4. Создай ошибку в Service B и найди её через `traceId` из logs Service A.

5. Добавь Kafka producer/consumer и проверь headers. Проверяемый результат: consumer logs связаны с producer request context.

6. Сделай `@Async` метод и проверь, теряется ли MDC. Добавь `TaskDecorator` или tracing instrumentation.

7. Включи sampling 10%, отправь 100 requests и проверь, что не каждый trace попал в backend, но logs всё равно содержат IDs.

8. Проверь log injection: отправь `X-Correlation-ID` с newline/control chars. Проверяемый результат: сервис rejected/regenerated ID.

9. Добавь `baggage` и убедись, что sensitive data не propagates во внешние calls.

10. Настрой Grafana/Loki/Tempo link: из log line по `traceId` открывается trace.

---

## Interview questions

1. Чем correlation ID отличается от trace ID?

2. Что такое span ID?

3. Что такое W3C Trace Context?

4. Как выглядит `traceparent` header?

5. Зачем нужен `tracestate`?

6. Что такое baggage и чем он опасен?

7. Как trace ID попадает в logs в Spring Boot?

8. Что такое MDC?

9. Почему MDC ломается в async/reactive коде?

10. Как передать correlation ID в downstream HTTP request?

11. Как передать trace context через Kafka?

12. Почему нельзя генерировать новый ID в каждом сервисе?

13. Как связать logs и traces в production?

14. Как sampling влияет на debug?

15. Почему service mesh не заменяет application tracing?

16. Где лучше генерировать correlation ID: gateway или service?

17. Какие headers надо валидировать на public edge?

18. Почему нельзя класть PII в baggage?

19. Как correlation ID должен выглядеть в error response?

20. Как проверить, что propagation работает end-to-end?

---

## 50 follow-up questions

1. Correlation ID всегда должен быть UUID?

2. Можно ли использовать trace ID как correlation ID?

3. Когда нужен отдельный business correlation ID?

4. Чем `X-Request-ID` отличается от `X-Correlation-ID`?

5. Кто должен генерировать request ID: ingress, gateway или app?

6. Что делать, если клиент прислал invalid correlation ID?

7. Почему нужно ограничивать длину correlation header?

8. Что такое log injection через header?

9. Как correlation ID возвращать клиенту?

10. Почему нельзя показывать internal trace URL пользователю?

11. Что такое `traceparent`?

12. Что такое `trace-id` внутри `traceparent`?

13. Что такое `parent-id` внутри `traceparent`?

14. Что означает sampled flag?

15. Что такое `tracestate`?

16. Чем W3C Trace Context лучше кастомного header?

17. Что такое B3 propagation?

18. Как поддерживать B3 и W3C одновременно?

19. Что такое OpenTelemetry propagator?

20. Что значит extract context?

21. Что значит inject context?

22. Что такое span?

23. Чем server span отличается от client span?

24. Чем producer span отличается от consumer span?

25. Что такое span link?

26. Когда async consumer должен быть child span, а когда linked span?

27. Почему trace может отсутствовать в backend при наличии traceId в logs?

28. Что такое head-based sampling?

29. Что такое tail-based sampling?

30. Как сохранять все error traces, но не все successful traces?

31. Почему 100% sampling может положить observability backend?

32. Как trace ID попадает в MDC?

33. Почему MDC thread-local?

34. Что будет с MDC в `CompletableFuture`?

35. Что будет с MDC в `@Async`?

36. Что будет с MDC в WebFlux?

37. Что такое Reactor context?

38. Почему нужно чистить MDC в finally?

39. Как проверить MDC leak?

40. Почему raw `new RestTemplate()` может сломать tracing?

41. Как WebClient propagates trace context?

42. Как Kafka headers используются для trace propagation?

43. Что делать с trace context при retry?

44. Что делать с trace context при DLQ?

45. Нужно ли сохранять correlation ID в database?

46. Когда correlation ID становится business audit field?

47. Какие fields должны быть в structured logs?

48. Почему traceId нельзя использовать как metric label?

49. Как сделать link из logs в trace в Grafana?

50. Как объяснить на собесе весь путь context от HTTP request до Kafka consumer logs?

---

## Senior answer (30-60 секунд на собесе)

Correlation ID — это идентификатор для связывания logs и операций, часто на уровне request или business workflow. Trace ID — это идентификатор distributed trace, который объединяет spans across services. Span ID — конкретная операция внутри trace.

В современном Java/Spring production я бы использовал OpenTelemetry/Micrometer Tracing и W3C Trace Context: входящий `traceparent` извлекается, создаётся server span, `traceId`/`spanId` попадают в MDC/structured logs, а outgoing HTTP/Kafka calls получают injected context. Если нужен support/business flow, добавляю отдельный validated `X-Correlation-ID` и propagate его через HTTP/message headers.

Основные риски: генерировать новый ID в каждом сервисе, потерять MDC в async/reactive code, не propagates context через Kafka, слепо доверять public headers, класть PII в baggage, использовать traceId как metrics label и не учитывать sampling. Хороший production setup позволяет из customer error response получить correlation ID, найти logs, перейти в trace и увидеть конкретный failed span.

---

## Шпаргалка на 30 секунд

- `correlationId` = связать logs/операции/request/business workflow.

- `traceId` = связать spans одного distributed trace.

- `spanId` = конкретная операция внутри trace.

- Modern default: W3C `traceparent` + OpenTelemetry/Micrometer.

- Spring Boot/Micrometer может автоматически добавлять `traceId`/`spanId` в logs через MDC.

- MDC thread-local: async/reactive/executors требуют context propagation.

- Kafka/RabbitMQ требуют inject/extract context через message headers.

- Baggage не для secrets/PII/authz.

- Sampling может оставить traceId в logs, но не сохранить trace в backend.

- Хороший incident flow: error response correlationId → logs → traceId → trace → failed span.

---

## Что почитать дальше

1. [W3C Trace Context](https://www.w3.org/TR/trace-context/) — официальный стандарт `traceparent`/`tracestate`, must-read для distributed tracing headers.

2. [OpenTelemetry — Context Propagation](https://opentelemetry.io/docs/concepts/context-propagation/) — как context переносится между services/processes и связывает traces/logs/metrics.

3. [OpenTelemetry — Baggage](https://opentelemetry.io/docs/concepts/signals/baggage/) — что такое propagated key-value context и почему он требует security policy.

4. [Spring Boot Docs — Tracing](https://docs.spring.io/spring-boot/reference/actuator/tracing.html) — официальная документация по Actuator, Micrometer Tracing, correlation IDs и exporters.

5. [Micrometer Tracing Docs](https://docs.micrometer.io/tracing/reference/) — facade-модель tracing в Java и integration с Brave/OpenTelemetry.

6. [OpenTelemetry Java Instrumentation](https://opentelemetry.io/docs/zero-code/java/) — auto-instrumentation для Java services без ручной правки кода.

7. [OpenTelemetry Protocol OTLP](https://opentelemetry.io/docs/specs/otlp/) — как telemetry уходит в collector/backend.

8. [Grafana Tempo Docs](https://grafana.com/docs/tempo/latest/) — пример trace backend и linking logs↔traces в Grafana stack.

9. [Jaeger Documentation](https://www.jaegertracing.io/docs/) — classic distributed tracing backend.

10. [Logback MDC Manual](https://logback.qos.ch/manual/mdc.html) — как MDC работает в logging layer.

11. [Spring Framework — Observability Support](https://docs.spring.io/spring-framework/reference/integration/observability.html) — observation instrumentation на уровне Spring Framework.

12. [OpenTelemetry Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/) — naming conventions для spans/attributes.

13. YouTube-направление: `OpenTelemetry trace context propagation Java Spring Boot` — для визуального понимания HTTP/Kafka propagation.

14. YouTube-направление: `Grafana Tempo Loki traceId logs correlation` — для практики log-to-trace linking.

---

## Недостающие смежные темы

- [[12_Observability_Production/Observability Master Map|Observability Master Map]] — общая карта logs, metrics, traces, alerts и incident response.

- [[12_Observability_Production/OpenTelemetry|Distributed Tracing]] — отдельная deep dive заметка по spans, sampling, exporters, collector, backend.

- Logging Best Practices — structured logging, JSON logs, MDC, redaction, cardinality.

- [[12_Observability_Production/OpenTelemetry|OpenTelemetry]] — SDK, Collector, OTLP, propagators, resources, semantic conventions.

- Spring Boot Actuator — tracing/metrics/health endpoints и production exposure.

- [[08_Integration_Kafka_Redis/Kafka Master Map|Kafka Master Map]] — propagation через message headers, retries, DLQ и consumer lag.

- [[09_System_Design/API Design|API Design]] — request IDs, error format, idempotency и safe response metadata.

- [[11_Docker_Kubernetes_DevOps/Kubernetes Debugging|Kubernetes Debugging]] — как искать trace/correlation IDs в Pod logs и collector logs.

- [[11_Docker_Kubernetes_DevOps/Linux Networking TLS|Linux Networking TLS]] — когда tracing говорит timeout, а root cause в DNS/TCP/TLS.

- [[12_Observability_Production/Incident Response|Incident Response]] — как использовать correlation ID в real incident workflow.
