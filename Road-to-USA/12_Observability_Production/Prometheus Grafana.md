---
type: skill
area: Observability
level: senior
status: repeat
current_score: 3
target_score: 4
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - observability
related:
---

links:

  - "[[12_Observability_Production/Observability Master Map|Observability Master Map]]"

  - "[[12_Observability_Production/Logs Metrics Traces|Logs Metrics Traces]]"

  - "[[12_Observability_Production/OpenTelemetry|OpenTelemetry]]"

  - "[[12_Observability_Production/ELK Loki|ELK Loki]]"

  - "[[12_Observability_Production/Jaeger Tempo|Jaeger Tempo]]"

  - "[[12_Observability_Production/Correlation ID Trace ID|Correlation ID Trace ID]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Master Map|Kubernetes Master Map]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Debugging|Kubernetes Debugging]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]]"

  - "[[12_Observability_Production/Incident Response|Incident Response]]"

  - "[[12_Observability_Production/Production Debugging Master Map|Production Debugging Master Map]]"

---

# Prometheus Grafana

## TL;DR

`Prometheus` — это pull-based monitoring system и time-series database для metrics. Он регулярно scrape-ит `/metrics` endpoints, сохраняет time series, даёт PromQL для запросов и alerting rules для сигналов о проблемах.

`Grafana` — это visualization и dashboard layer. Она не заменяет Prometheus как хранилище метрик: Grafana подключается к Prometheus как data source, строит panels, dashboards, variables, annotations и alerts.

На Senior-уровне важно понимать не только “поставить kube-prometheus-stack”, а production-модель: metric types, labels, cardinality, scrape intervals, recording rules, alerting philosophy, SLO dashboards, Kubernetes discovery, ServiceMonitor/PodMonitor, Spring Boot/Micrometer, retention, remote write, HA, query cost и dashboard hygiene.

Главное production-правило: metrics должны отвечать на вопросы “здоров ли сервис?”, “почему деградирует?”, “есть ли риск исчерпания ресурса?” — а не превращаться в бесконечный набор labels с `user_id`, `request_id`, `trace_id`, `pod_uid`, `exception_message` и другими high-cardinality значениями.

---

## Mental model

Представь завод с датчиками.

`Prometheus` — это инженер, который регулярно обходит станки и записывает показания: температура, давление, количество ошибок, скорость обработки, заполненность очереди. Он не ждёт, пока каждый станок сам принесёт отчёт, а сам приходит по расписанию и снимает измерения.

`Grafana` — это диспетчерский экран. Она показывает графики, сводки, красные зоны, таблицы, drill-down и помогает понять, что происходит в системе.

`Alertmanager` — это дежурный, который получает тревоги, группирует их, подавляет шум, маршрутизирует в Slack/PagerDuty/Telegram/email и не даёт одной проблеме превратиться в 500 одинаковых уведомлений.

Где метафора ломается как реальный production:

- если датчик подписан слишком детально, например “температура станка для пользователя 123”, количество рядов взорвётся — это cardinality problem;

- если инженер ходит слишком редко, короткая деградация исчезнет между scrape-ами;

- если инженер ходит слишком часто, monitoring сам станет нагрузкой;

- если dashboards показывают красивые CPU-графики, но не показывают SLO/error rate/latency, они бесполезны для incident response;

- если alert срабатывает на каждый маленький spike, команда перестаёт ему верить;

- если Grafana dashboard делает тяжёлый PromQL на 30 дней с шагом 5 секунд, проблема может быть уже в dashboard, а не в сервисе.

> [!warning] Senior-формулировка

> Prometheus/Grafana — это не “графики ради графиков”. Это система принятия operational decisions: detect, diagnose, mitigate, verify. Метрики должны быть дешёвыми, стабильными, агрегируемыми и привязанными к SLO.

---

## Как это работает внутри

Базовый flow:

```mermaid
flowchart LR
  subgraph Application["Application Pod"]
    A[Spring Boot Application]
    B["Actuator endpoint<br/>/actuator/prometheus"]
    A --> B
  end

  subgraph Kubernetes["Kubernetes"]
    C[Service]
    D[ServiceMonitor / PodMonitor]
    E[Prometheus Operator]
  end

  subgraph Monitoring["Monitoring Stack"]
    F[Prometheus Server]
    G[Local TSDB]
    H[Recording Rules]
    I[Alerting Rules]
    J[Alertmanager]
    K[Grafana]
  end

  C -->|Selects application Pods| A
  D -->|Selects Service or Pods| C
  E -->|Converts CRDs into scrape configuration| F
  D --> E

  F -->|Scrape HTTP metrics endpoint| B
  F --> G
  F --> H
  F --> I

  K -->|PromQL queries| F
  I -->|Firing alerts| J

  J --> L[Slack]
  J --> M[PagerDuty]
  J --> N[Email]
```

Prometheus хранит time series как:

```text

metric_name{label1="value1", label2="value2"} value timestamp

```

Пример:

```text

http_server_requests_seconds_count{method="GET",uri="/api/orders/{id}",status="200",service="orders-api"} 152342

```

Ключевая мысль: каждая уникальная комбинация labels = отдельная time series. Поэтому:

```text

http_requests_total{user_id="123"}

http_requests_total{user_id="124"}

http_requests_total{user_id="125"}

```

— это не “одна метрика с разными пользователями”, а потенциально миллионы отдельных рядов.

---

## Prometheus architecture

```mermaid

flowchart TD

  A[Targets] -->|scrape /metrics| B[Prometheus]

  C[Service Discovery] --> B

  D[Prometheus Operator] --> B

  B --> E[Local TSDB]

  B --> F[PromQL API]

  B --> G[Rules Engine]

  G --> H[Recording Rules]

  G --> I[Alerting Rules]

  I --> J[Alertmanager]

  F --> K[Grafana]

  B --> L[remote_write]

  L --> M[Thanos Mimir VictoriaMetrics Cortex]

```

| Компонент           | Роль                                 | Senior-нюанс                                                    |
| ------------------- | ------------------------------------ | --------------------------------------------------------------- |
| Prometheus Server   | Scrape, store, query metrics         | Один сервер прост, но HA/long retention требуют архитектуры     |
| TSDB                | Локальное time-series storage        | Retention, compaction, disk I/O, cardinality                    |
| PromQL              | Query language                       | Нужна грамотная агрегация и rate/window semantics               |
| Alerting rules      | Условия тревог                       | Alert должен быть actionable, symptom-based и иметь `for`       |
| Recording rules     | Precompute expensive queries         | Нужны для dashboards и SLO, но создают новые series             |
| Alertmanager        | Routing, grouping, silencing         | Без него alert storm убивает on-call                            |
| Exporters           | Превращают внешние системы в metrics | node-exporter, blackbox-exporter, postgres-exporter             |
| Prometheus Operator | Kubernetes-native управление         | ServiceMonitor, PodMonitor, PrometheusRule, AlertmanagerConfig  |
| Grafana             | Visualization / Explore / Alerting   | Dashboards должны быть versioned и не ломать Prometheus queries |

---

## Grafana architecture

```mermaid

flowchart TD

  A[Grafana UI] --> B[Dashboard]

  B --> C[Panels]

  C --> D[Data source queries]

  D --> E[Prometheus]

  D --> F[Loki]

  D --> G[Tempo]

  D --> H[Postgres or other data sources]

  B --> I[Variables]

  B --> J[Annotations]

  B --> K[Alert rules]

  K --> L[Contact points]

  K --> M[Notification policies]

```

Grafana обычно используется для:

- service dashboards;

- Kubernetes cluster dashboards;

- JVM dashboards;

- SLO dashboards;

- business metrics dashboards;

- incident drill-down;

- logs/traces correlation через Loki/Tempo;

- alert rule management, если команда использует Grafana Alerting.

> [!note] Не путать

> Prometheus — storage/query/alerting engine для metrics. Grafana — UI, dashboards, alerting UI и data-source federation layer. Grafana может alert-ить, но она не делает Prometheus ненужным.

---

## Metric model

Prometheus metric состоит из имени, labels, значения и timestamp.

```text

jvm_memory_used_bytes{area="heap",id="G1 Eden Space",application="orders-api",pod="orders-api-abc"} 2.34e+08

```

| Часть       | Пример                               | Зачем                              |
| ----------- | ------------------------------------ | ---------------------------------- |
| metric name | `http_server_requests_seconds_count` | Что измеряется                     |
| labels      | `method="GET", status="200"`         | Измерения для фильтрации/агрегации |
| value       | `12345`                              | Текущее значение sample            |
| timestamp   | generated by scrape                  | Время измерения                    |

Хорошие labels:

- `method`;

- `status`;

- `route` / `uri` с шаблоном, не raw URL;

- `service`;

- `namespace`;

- `job`;

- `instance`;

- `queue` с ограниченным набором значений.

Плохие labels:

- `user_id`;

- `request_id`;

- `trace_id`;

- `email`;

- `session_id`;

- `order_id`;

- `exception_message`;

- raw path `/orders/123456789` вместо `/orders/{id}`;

- unbounded tenant/customer labels без строгого контроля.

> [!danger] Cardinality rule

> Любой label, который может принимать неограниченное количество значений, потенциально превращает Prometheus в проблему production-инцидента.

---

## Metric types

| Type      | Что означает                            | Пример                                      | PromQL                                |
| --------- | --------------------------------------- | ------------------------------------------- | ------------------------------------- |
| Counter   | Только растёт, сбрасывается при restart | requests total, errors total                | `rate()`, `increase()`                |
| Gauge     | Может расти и падать                    | memory used, queue size, active connections | direct value, `avg_over_time()`       |
| Histogram | Распределение значений по buckets       | latency, payload size                       | `histogram_quantile()`                |
| Summary   | Client-side quantiles                   | latency quantiles                           | редко preferred в distributed systems |

### Counter

Counter нужен для событий, которые накапливаются.

```promql

sum(rate(http_server_requests_seconds_count{application="orders-api"}[5m]))

```

Правильно:

```promql

sum by (status) (rate(http_server_requests_seconds_count{application="orders-api"}[5m]))

```

Неправильно:

```promql

http_server_requests_seconds_count

```

Почему неправильно: raw counter почти всегда бесполезен. Он показывает накопленное значение с момента старта, а не текущую скорость.

### Gauge

Gauge — текущее состояние.

```promql

jvm_memory_used_bytes{area="heap",application="orders-api"}

```

Примеры:

- текущий heap used;

- active DB connections;

- queue depth;

- running threads;

- disk usage.

### Histogram

Histogram — основной тип для latency.

```promql

histogram_quantile(

  0.95,

  sum by (le) (

    rate(http_server_requests_seconds_bucket{application="orders-api",uri="/api/orders"}[5m])

  )

)

```

Для per-route latency:

```promql

histogram_quantile(

  0.95,

  sum by (le, uri) (

    rate(http_server_requests_seconds_bucket{application="orders-api"}[5m])

  )

)

```

> [!warning] Histogram nuance

> `histogram_quantile()` работает по buckets. Если buckets подобраны плохо, p95/p99 будут грубыми или misleading. Для HTTP latency buckets должны соответствовать реальным SLO: например 50ms, 100ms, 250ms, 500ms, 1s, 2.5s, 5s.

---

## PromQL essentials

### Request rate

```promql

sum(rate(http_server_requests_seconds_count{application="orders-api"}[5m]))

```

### Error rate

```promql

sum(rate(http_server_requests_seconds_count{application="orders-api",status=~"5.."}[5m]))

/

sum(rate(http_server_requests_seconds_count{application="orders-api"}[5m]))

```

### p95 latency

```promql

histogram_quantile(

  0.95,

  sum by (le) (

    rate(http_server_requests_seconds_bucket{application="orders-api"}[5m])

  )

)

```

### CPU usage per pod

```promql

sum by (pod) (

  rate(container_cpu_usage_seconds_total{namespace="prod",container!=""}[5m])

)

```

### Memory working set per pod

```promql

sum by (pod) (

  container_memory_working_set_bytes{namespace="prod",container!=""}

)

```

### Pod restarts

```promql

increase(kube_pod_container_status_restarts_total{namespace="prod"}[15m]) > 0

```

### HikariCP active connections

```promql

hikaricp_connections_active{pool="HikariPool-1",application="orders-api"}

```

### JVM GC pause p95

```promql

histogram_quantile(

  0.95,

  sum by (le) (

    rate(jvm_gc_pause_seconds_bucket{application="orders-api"}[5m])

  )

)

```

### Kafka consumer lag

```promql

sum by (consumer_group, topic) (

  kafka_consumergroup_lag{consumer_group="orders-api"}

)

```

---

## `rate`, `irate`, `increase`

| Function                | Для чего                               | Когда использовать                     |
| ----------------------- | -------------------------------------- | -------------------------------------- |
| `rate(counter[5m])`     | Average per-second rate                | Dashboards, alerts                     |
| `irate(counter[5m])`    | Instant rate по двум последним samples | Быстрый visual spike-debug, не alerts  |
| `increase(counter[1h])` | Сколько событий за window              | Error count, restarts, business events |

Примеры:

```promql

rate(http_server_requests_seconds_count[5m])

```

```promql

increase(kube_pod_container_status_restarts_total[1h])

```

> [!tip] Interview phrase

> Для alerting обычно лучше `rate()` с достаточно стабильным window и `for`, а не `irate()`, потому что `irate()` слишком шумный.

---

## Aggregation rules

PromQL часто ломается не из-за синтаксиса, а из-за неправильной агрегации.

Плохо:

```promql

histogram_quantile(0.95, rate(http_server_requests_seconds_bucket[5m]))

```

Лучше:

```promql

histogram_quantile(

  0.95,

  sum by (le, application) (

    rate(http_server_requests_seconds_bucket[5m])

  )

)

```

Плохо:

```promql

avg(http_server_requests_seconds_max)

```

Почему плохо: `max` gauge из Micrometer часто даёт misleading картину, а average of max values почти всегда плохая latency-метрика.

Лучше:

```promql

histogram_quantile(0.95, sum by (le) (rate(http_server_requests_seconds_bucket[5m])))

```

---

## Spring Boot + Micrometer + Prometheus

Для Spring Boot типичный production setup:

```gradle

dependencies {

    implementation 'org.springframework.boot:spring-boot-starter-actuator'

    runtimeOnly 'io.micrometer:micrometer-registry-prometheus'

}

```

`application.yaml`:

```yaml

management:

  endpoints:

    web:

      exposure:

        include: health,info,prometheus,metrics

  endpoint:

    health:

      probes:

        enabled: true

  metrics:

    tags:

      application: orders-api

      environment: prod

    distribution:

      percentiles-histogram:

        http.server.requests: true

      slo:

        http.server.requests: 50ms,100ms,250ms,500ms,1s,2s,5s

```

Endpoint:

```text

GET /actuator/prometheus

```

Пример custom metric:

```java

package demo.metrics;



import io.micrometer.core.instrument.Counter;

import io.micrometer.core.instrument.MeterRegistry;

import org.springframework.stereotype.Service;



@Service

public class PaymentMetrics {

    private final Counter paymentFailedCounter;



    public PaymentMetrics(MeterRegistry registry) {

        this.paymentFailedCounter = Counter.builder("payment_failures_total")

                .description("Total number of failed payment attempts")

                .tag("provider", "stripe")

                .register(registry);

    }



    public void incrementPaymentFailure() {

        paymentFailedCounter.increment();

    }

}

```

Плохо:

```java

Counter.builder("payment_failures_total")

    .tag("user_id", userId)

    .tag("order_id", orderId)

    .register(registry)

    .increment();

```

Почему плохо: `user_id` и `order_id` делают time series unbounded.

Лучше:

```java

Counter.builder("payment_failures_total")

    .tag("provider", providerName)

    .tag("reason", normalizedReason)

    .register(registry)

    .increment();

```

`normalizedReason` должен иметь малый фиксированный словарь: `timeout`, `declined`, `validation_error`, `provider_5xx`, `unknown`.

---

## Kubernetes scraping

### Plain Prometheus scrape config

```yaml

scrape_configs:

  - job_name: 'orders-api'

    metrics_path: '/actuator/prometheus'

    static_configs:

      - targets: ['orders-api.prod.svc.cluster.local:8080']

```

В Kubernetes чаще используют Prometheus Operator CRDs.

### Service

```yaml

apiVersion: v1

kind: Service

metadata:

  name: orders-api

  labels:

    app: orders-api

spec:

  selector:

    app: orders-api

  ports:

    - name: http

      port: 8080

      targetPort: http

```

### Deployment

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

          image: registry.example.com/orders-api:1.0.0

          ports:

            - name: http

              containerPort: 8080

```

### ServiceMonitor

```yaml

apiVersion: monitoring.coreos.com/v1

kind: ServiceMonitor

metadata:

  name: orders-api

  labels:

    release: kube-prometheus-stack

spec:

  selector:

    matchLabels:

      app: orders-api

  namespaceSelector:

    matchNames:

      - prod

  endpoints:

    - port: http

      path: /actuator/prometheus

      interval: 30s

      scrapeTimeout: 10s

```

### PodMonitor

```yaml

apiVersion: monitoring.coreos.com/v1

kind: PodMonitor

metadata:

  name: orders-api

  labels:

    release: kube-prometheus-stack

spec:

  selector:

    matchLabels:

      app: orders-api

  namespaceSelector:

    matchNames:

      - prod

  podMetricsEndpoints:

    - port: http

      path: /actuator/prometheus

      interval: 30s

```

| CRD                  | Что выбирает             | Когда использовать                               |
| -------------------- | ------------------------ | ------------------------------------------------ |
| `ServiceMonitor`     | Kubernetes Services      | Default для обычных apps                         |
| `PodMonitor`         | Pods напрямую            | Когда нет Service или нужны pod-specific targets |
| `PrometheusRule`     | Recording/alerting rules | Rules as code                                    |
| `Probe`              | Blackbox probing         | External endpoint probing                        |
| `AlertmanagerConfig` | Alert routing            | Namespace-scoped routing configs                 |

> [!warning] Частая ошибка

> ServiceMonitor может быть идеальным, но Prometheus его не подхватит, если labels не совпадают с `serviceMonitorSelector`, namespace не попадает в `serviceMonitorNamespaceSelector`, или Service port name не совпадает с `endpoints.port`.

---

## Prometheus Operator model

```mermaid

flowchart TD

  A[Prometheus CR] --> B[Operator reconciles Prometheus StatefulSet]

  C[ServiceMonitor] --> B

  D[PodMonitor] --> B

  E[PrometheusRule] --> B

  F[Alertmanager CR] --> G[Operator reconciles Alertmanager]

  B --> H[Generated scrape config]

  B --> I[Prometheus reload]

  I --> J[Targets page]

```

Debug commands:

```bash

kubectl get prometheus -A

kubectl get servicemonitor -A

kubectl get podmonitor -A

kubectl get prometheusrule -A

kubectl describe servicemonitor orders-api -n prod

kubectl get svc orders-api -n prod --show-labels

kubectl get endpointslice -n prod -l kubernetes.io/service-name=orders-api

kubectl port-forward svc/kube-prometheus-stack-prometheus 9090:9090 -n monitoring

```

В Prometheus UI:

```text

Status -> Targets

Status -> Service Discovery

Status -> Configuration

```

---

## Alerting architecture

```mermaid

flowchart TD

  A[Prometheus evaluates alerting rules] --> B{Condition true?}

  B -->|yes for duration| C[Firing alert]

  C --> D[Alertmanager]

  D --> E[Group]

  D --> F[Deduplicate]

  D --> G[Silence/Inhibit]

  D --> H[Route]

  H --> I[Slack]

  H --> J[PagerDuty]

  H --> K[Email]

```

Пример `PrometheusRule`:

```yaml

apiVersion: monitoring.coreos.com/v1

kind: PrometheusRule

metadata:

  name: orders-api-alerts

  labels:

    release: kube-prometheus-stack

spec:

  groups:

    - name: orders-api.rules

      rules:

        - alert: OrdersApiHighErrorRate

          expr: |

            sum(rate(http_server_requests_seconds_count{application="orders-api",status=~"5.."}[5m]))

            /

            sum(rate(http_server_requests_seconds_count{application="orders-api"}[5m]))

            > 0.05

          for: 10m

          labels:

            severity: page

            service: orders-api

          annotations:

            summary: "orders-api has high 5xx error rate"

            description: "5xx rate is above 5% for 10 minutes. Check deployment, DB, downstream dependencies and logs."

            runbook_url: "https://runbooks.example.com/orders-api/high-error-rate"

```

Хороший alert:

- привязан к пользовательскому impact;

- имеет `for`;

- имеет severity;

- имеет runbook;

- не page-ит на каждую мелочь;

- не зависит от raw CPU без контекста;

- имеет понятный owner.

Плохой alert:

```yaml

- alert: HighCpu

  expr: container_cpu_usage_seconds_total > 0.8

```

Почему плохо:

- counter сравнивается как raw value;

- нет `rate()`;

- нет namespace/service filter;

- нет `for`;

- непонятно, это реально проблема или нормальная нагрузка.

Лучше:

```promql

sum by (pod) (

  rate(container_cpu_usage_seconds_total{namespace="prod",container!=""}[5m])

)

/

sum by (pod) (

  kube_pod_container_resource_limits{namespace="prod",resource="cpu"}

)

> 0.9

```

---

## Recording rules

Recording rules заранее вычисляют тяжёлые или часто используемые PromQL expressions.

Пример:

```yaml

apiVersion: monitoring.coreos.com/v1

kind: PrometheusRule

metadata:

  name: orders-api-recording-rules

  labels:

    release: kube-prometheus-stack

spec:

  groups:

    - name: orders-api.recording

      interval: 30s

      rules:

        - record: service:http_requests:rate5m

          expr: |

            sum by (application, status) (

              rate(http_server_requests_seconds_count[5m])

            )



        - record: service:http_request_errors:ratio5m

          expr: |

            sum by (application) (

              rate(http_server_requests_seconds_count{status=~"5.."}[5m])

            )

            /

            sum by (application) (

              rate(http_server_requests_seconds_count[5m])

            )

```

Плюсы:

- dashboards становятся быстрее;

- SLO expressions проще;

- expensive queries не выполняются каждый refresh;

- правила становятся reusable.

Минусы:

- создают новые time series;

- требуют naming convention;

- могут скрыть ошибку в исходной формуле;

- нужен lifecycle и review.

---

## SLO dashboards

Обычный dashboard “CPU/Mem/Pods” не отвечает на вопрос “пользователям плохо?”.

Хороший service dashboard начинается с RED:

| RED      | Метрика             | PromQL идея                                         |
| -------- | ------------------- | --------------------------------------------------- |
| Rate     | requests/sec        | `sum(rate(http_server_requests_seconds_count[5m]))` |
| Errors   | error ratio         | `5xx / all`                                         |
| Duration | p50/p95/p99 latency | `histogram_quantile()`                              |

Для infrastructure можно USE:

| USE         | Метрика                                       |
| ----------- | --------------------------------------------- |
| Utilization | CPU, memory, disk, connection pool usage      |
| Saturation  | queue depth, throttling, waiting threads      |
| Errors      | node errors, OOMKilled, restarts, disk errors |

SLO dashboard должен показывать:

- current availability/error ratio;

- latency SLI;

- burn rate;

- error budget remaining;

- recent deploys/annotations;

- top endpoints by traffic/errors/latency;

- dependency health;

- saturation signals.

---

## Burn rate alerts

Для SLO часто используют multi-window multi-burn-rate alerts.

Пример идеи:

```promql

(

  sum(rate(http_server_requests_seconds_count{application="orders-api",status=~"5.."}[5m]))

  /

  sum(rate(http_server_requests_seconds_count{application="orders-api"}[5m]))

) > 0.02

```

Более production-friendly подход:

- fast burn: короткое окно, высокий burn rate, page;

- slow burn: длинное окно, низкий burn rate, ticket/slack;

- alerts завязаны на error budget, а не произвольный CPU spike.

> [!tip] Senior answer

> Я бы не page-ил on-call только потому, что CPU 90%. Я page-ю, когда есть пользовательский impact или imminent impact: high error rate, SLO burn, saturation close to failure, unavailable dependency, queue lag growing faster than consumers can process.

---

## Grafana dashboard design

Хороший dashboard:

- начинается с user-impact panels;

- использует variables: namespace, service, pod;

- показывает SLO/RED сверху;

- ниже показывает dependencies, JVM, DB pool, Kafka/Redis, Kubernetes resources;

- содержит links к logs/traces/runbooks;

- имеет annotations для deploys/incidents;

- не делает тяжёлые unbounded queries;

- не использует high-cardinality variables без ограничений;

- хранится as code.

Плохой dashboard:

- 50 panels без смысла;

- CPU и memory сверху, error rate внизу;

- нет p95/p99;

- нет service filter;

- нет links на logs/traces;

- PromQL копипастится без review;

- refresh каждые 5 секунд на больших ranges;

- “красиво”, но не помогает during incident.

Пример структуры service dashboard:

```text

1. Service Health

   - Availability / success rate

   - RPS

   - 5xx rate

   - p95/p99 latency

   - SLO burn rate



2. Endpoint Breakdown

   - Top routes by traffic

   - Top routes by latency

   - Top routes by errors



3. Dependencies

   - DB pool active/idle/pending

   - DB query latency

   - Kafka consumer lag

   - Redis latency/errors

   - External HTTP client errors



4. JVM

   - Heap/non-heap

   - GC pauses

   - Threads

   - CPU



5. Kubernetes

   - Pod restarts

   - CPU throttling

   - Memory working set

   - OOMKilled

   - Replica availability



6. Links

   - Logs by service

   - Traces by service

   - Runbook

   - Deployment history

```

---

## Kubernetes metrics sources

| Source              | Что даёт                        | Примеры                                      |
| ------------------- | ------------------------------- | -------------------------------------------- |
| kubelet/cAdvisor    | container CPU/memory/fs/network | `container_cpu_usage_seconds_total`          |
| kube-state-metrics  | Kubernetes object state         | deployments, pods, replicas, restarts        |
| node-exporter       | Linux node metrics              | CPU, disk, network, filesystem               |
| application metrics | business/app/JVM metrics        | HTTP, JVM, DB pool, custom counters          |
| blackbox-exporter   | probe external endpoints        | availability, TLS, DNS, latency              |
| database exporters  | DB internals                    | Postgres/MySQL connections, locks, queries   |
| Kafka exporters     | broker/consumer metrics         | lag, partitions, under-replicated partitions |

Важно различать:

```text

container_cpu_usage_seconds_total  -> actual CPU usage

kube_pod_container_resource_limits -> configured limit

kube_deployment_status_replicas_available -> desired object status

http_server_requests_seconds_count -> application traffic

```

---

## Prometheus retention and storage

Prometheus local retention обычно контролируется:

```bash

--storage.tsdb.retention.time=15d

--storage.tsdb.retention.size=100GB

```

Senior-вопросы:

- сколько series ingest-ится?

- какой scrape interval?

- сколько labels?

- retention по времени или размеру?

- нужны ли raw metrics за 30/90/365 дней?

- будет ли remote write?

- как делается backup?

- что будет при disk full?

- как ограничить cardinality?

Пример rough estimation:

```text

samples_per_second = number_of_series / scrape_interval_seconds

samples_per_day = samples_per_second * 86400

storage = samples_per_day * bytes_per_sample * retention_days

```

Это грубая оценка, потому что реальная стоимость зависит от compression, churn, labels, WAL, compaction, blocks, remote write и query patterns.

---

## Remote write and long-term storage

Prometheus сам хорош как local monitoring engine. Для long-term retention, global query, HA и multi-cluster обычно добавляют:

- Thanos;

- Grafana Mimir;

- Cortex;

- VictoriaMetrics;

- managed Prometheus-compatible backend;

- Grafana Cloud Metrics.

```mermaid

flowchart TD

  A[Prometheus cluster A] -->|remote_write| D[Long-term backend]

  B[Prometheus cluster B] -->|remote_write| D

  C[Prometheus cluster C] -->|remote_write| D

  D --> E[Grafana]

  D --> F[Global alerts]

```

Trade-offs:

| Подход                    | Плюсы                                 | Минусы                                        |
| ------------------------- | ------------------------------------- | --------------------------------------------- |
| Local Prometheus only     | Просто, быстро, понятно               | Single-cluster, limited retention, HA сложнее |
| Prometheus + Thanos       | Long-term object storage, global view | Sidecars, compactor, query complexity         |
| Prometheus + Mimir/Cortex | Multi-tenant scalable backend         | Operational complexity                        |
| Managed backend           | Меньше ops                            | Cost, vendor lock-in, egress/security         |

---

## Production debugging flow

Когда сервис деградирует:

```mermaid

flowchart TD

  A[Alert fired] --> B[Open service dashboard]

  B --> C{User impact?}

  C -->|errors| D[Check error rate by route/status]

  C -->|latency| E[Check p95/p99 by route]

  C -->|traffic drop| F[Check ingress/service/deployment]

  D --> G[Check logs by trace/correlation/service]

  E --> H[Check dependencies DB/Kafka/Redis]

  F --> I[Check Kubernetes availability]

  G --> J[Open traces]

  H --> J

  I --> K[Check rollout/restarts/resources]

  J --> L[Mitigate rollback/scale/disable feature]

  K --> L

  L --> M[Verify metrics recovered]

```

Команды:

```bash

kubectl get pods -n prod -l app=orders-api

kubectl top pods -n prod

kubectl describe pod -n prod orders-api-abc123

kubectl logs -n prod deploy/orders-api --since=15m

kubectl rollout history deploy/orders-api -n prod

kubectl get events -n prod --sort-by=.lastTimestamp

```

Prometheus checks:

```promql

up{job=~".*orders.*"}

```

```promql

sum(rate(http_server_requests_seconds_count{application="orders-api"}[5m]))

```

```promql

sum(rate(http_server_requests_seconds_count{application="orders-api",status=~"5.."}[5m]))

```

```promql

histogram_quantile(0.95, sum by (le) (rate(http_server_requests_seconds_bucket{application="orders-api"}[5m])))

```

---

## Production case

Симптом: после релиза `orders-api` Grafana dashboard начал тормозить, Prometheus CPU вырос до 3 cores, memory выросла до 14 GB, queries периодически падали по timeout. При этом сам сервис работал нормально, но monitoring стал нестабильным, alerts приходили с задержкой.

Что увидели:

- `prometheus_tsdb_head_series` резко вырос с 1.2M до 18M;

- `/actuator/prometheus` у `orders-api` стал отдавать очень большой payload;

- в Grafana Explore запросы по `http_server_requests_seconds_count` стали медленными;

- новые metrics появились после добавления custom timer для payment flow.

Плохой код:

```java

package demo.metrics;



import io.micrometer.core.instrument.MeterRegistry;

import io.micrometer.core.instrument.Timer;

import org.springframework.stereotype.Component;



@Component

public class BadPaymentTimer {

    private final MeterRegistry registry;



    public BadPaymentTimer(MeterRegistry registry) {

        this.registry = registry;

    }



    public void record(String userId, String orderId, String provider, Runnable action) {

        Timer timer = Timer.builder("payment_processing_seconds")

                .tag("user_id", userId)

                .tag("order_id", orderId)

                .tag("provider", provider)

                .register(registry);



        timer.record(action);

    }

}

```

Root cause: каждый `user_id` + `order_id` создавал новый time series. При большом трафике это вызвало cardinality explosion. Prometheus начал тратить ресурсы на ingestion, storage и queries, а Grafana dashboards стали дорогими.

Как диагностировали:

```promql

prometheus_tsdb_head_series

```

```promql

topk(20, count by (__name__)({__name__=~".+"}))

```

```promql

topk(20, count by (job)({__name__=~".+"}))

```

```bash

curl -s http://orders-api:8080/actuator/prometheus | grep payment_processing_seconds | head

```

Фикс:

```java

package demo.metrics;



import io.micrometer.core.instrument.MeterRegistry;

import io.micrometer.core.instrument.Timer;

import org.springframework.stereotype.Component;



@Component

public class PaymentTimer {

    private final MeterRegistry registry;



    public PaymentTimer(MeterRegistry registry) {

        this.registry = registry;

    }



    public void record(String provider, String normalizedOutcome, Runnable action) {

        Timer timer = Timer.builder("payment_processing_seconds")

                .tag("provider", provider)

                .tag("outcome", normalizedOutcome)

                .register(registry);



        timer.record(action);

    }

}

```

Дополнительно:

1. Добавили `MeterFilter` для deny high-cardinality tags.

2. Удалили старую метрику после rollout.

3. Добавили dashboard на `prometheus_tsdb_head_series`, `scrape_samples_scraped`, `scrape_duration_seconds`.

4. Добавили code review checklist для custom metrics.

5. Настроили alert на резкий рост series.

6. Перенесли `user_id/order_id` в logs/traces, а не metric labels.

Пример `MeterFilter`:

```java

package demo.metrics;



import io.micrometer.core.instrument.config.MeterFilter;

import org.springframework.context.annotation.Bean;

import org.springframework.context.annotation.Configuration;



@Configuration

class MetricsGuardConfig {

    @Bean

    MeterFilter denyDangerousTags() {

        return MeterFilter.deny(id -> id.getTags().stream().anyMatch(tag ->

                tag.getKey().equals("user_id") ||

                tag.getKey().equals("order_id") ||

                tag.getKey().equals("request_id") ||

                tag.getKey().equals("trace_id")

        ));

    }

}

```

---

## Что упускают на Middle, но обязаны знать на Senior

1. Prometheus cardinality — это production risk, а не “оптимизация потом”. Один неудачный label может положить monitoring stack.

2. Grafana dashboard может быть источником нагрузки. Query range, refresh interval, variables и expensive PromQL напрямую влияют на Prometheus.

3. `rate()` нужен почти для всех counters. Raw counter в dashboard часто бесполезен.

4. `histogram_quantile()` требует правильной агрегации по `le` и нормальных buckets.

5. Alert должен быть actionable. Если alert не ведёт к конкретному действию, он создаёт alert fatigue.

6. ServiceMonitor/PodMonitor — это CRDs Prometheus Operator, не встроенные Kubernetes resources.

7. `up == 1` означает только “target scrape-ится”, а не “сервис здоров для пользователей”.

8. Kubernetes CPU/memory metrics не заменяют application SLIs.

9. Recording rules ускоряют dashboards, но тоже создают series и требуют lifecycle.

10. Для long-term retention и global multi-cluster view часто нужен Thanos/Mimir/VictoriaMetrics/managed backend, а не один Prometheus с бесконечным retention.

---

## Типичные ошибки и антипаттерны

### 1. High-cardinality labels

Плохо:

```text

http_requests_total{user_id="123",request_id="abc"}

```

Лучше:

```text

http_requests_total{method="GET",route="/api/orders/{id}",status="200"}

```

`user_id`, `request_id`, `trace_id` — в logs/traces, не в metric labels.

---

### 2. Raw counter на dashboard

Плохо:

```promql

http_server_requests_seconds_count

```

Лучше:

```promql

sum(rate(http_server_requests_seconds_count[5m]))

```

---

### 3. Alert без `for`

Плохо:

```yaml

expr: error_rate > 0.01

```

Лучше:

```yaml

expr: error_rate > 0.01

for: 10m

```

---

### 4. Alert по CPU без user impact

Плохо:

```promql

cpu_usage > 80

```

Лучше:

```promql

high_latency_or_errors AND saturation

```

CPU может быть высоким и нормальным. Page должен быть по impact или imminent risk.

---

### 5. Raw URI label

Плохо:

```text

uri="/api/orders/9837429384"

```

Лучше:

```text

uri="/api/orders/{id}"

```

---

### 6. Слишком частый scrape interval

Плохо:

```yaml

interval: 1s

```

Без причины это создаёт лишнюю нагрузку.

Обычно:

```yaml

interval: 15s

# или

interval: 30s

```

---

### 7. Dashboard без ownership

Плохо: никто не знает, кто чинит broken panels.

Лучше:

- dashboard owner;

- folder per team/service;

- dashboards as code;

- review process;

- links to runbooks.

---

### 8. Не мониторить сам Prometheus

Нужно смотреть:

```promql

prometheus_tsdb_head_series

prometheus_tsdb_head_chunks

prometheus_rule_evaluation_duration_seconds

prometheus_engine_query_duration_seconds

scrape_duration_seconds

scrape_samples_scraped

up

```

Monitoring system тоже production system.

---

## Практика руками

1. Подними Spring Boot app с Actuator и `micrometer-registry-prometheus`. Проверяемый результат: `/actuator/prometheus` отдаёт Prometheus exposition format.

2. Подними `kube-prometheus-stack` в kind/minikube. Проверяемый результат: Prometheus UI открывается через `port-forward`, Grafana показывает dashboards.

3. Создай `ServiceMonitor` для Spring Boot app. Проверяемый результат: target появляется в Prometheus `Status -> Targets` как `UP`.

4. Сломай label selector в ServiceMonitor. Проверяемый результат: target пропадает. Найди проблему через `Status -> Service Discovery`.

5. Напиши PromQL для RPS, 5xx rate и p95 latency. Проверяемый результат: Grafana service dashboard показывает RED metrics.

6. Создай custom counter без high-cardinality labels. Проверяемый результат: Prometheus видит новую метрику, cardinality не взрывается.

7. Создай плохую test metric с dynamic label в dev environment и посмотри рост `prometheus_tsdb_head_series`. Проверяемый результат: понимаешь механику cardinality explosion.

8. Создай `PrometheusRule` alert на high 5xx rate с `for: 5m`. Проверяемый результат: alert появляется в Prometheus Alerts page.

9. Добавь recording rule для request rate. Проверяемый результат: новая precomputed series доступна в PromQL.

10. Сделай Grafana dashboard as JSON и положи в Git. Проверяемый результат: dashboard можно восстановить из репозитория.

---

## Interview questions

1. Что такое Prometheus и чем он отличается от Grafana?

2. Почему Prometheus pull-based?

3. Что такое time series в Prometheus?

4. Почему labels могут быть опасны?

5. Чем Counter отличается от Gauge?

6. Когда использовать Histogram?

7. Как посчитать RPS через PromQL?

8. Как посчитать error rate?

9. Как посчитать p95 latency?

10. Почему нельзя использовать `user_id` как metric label?

11. Что такое ServiceMonitor?

12. Чем ServiceMonitor отличается от PodMonitor?

13. Что показывает `up` metric?

14. Что такое recording rule?

15. Чем recording rule отличается от alerting rule?

16. Как устроен Alertmanager?

17. Что такое alert fatigue?

18. Что должно быть в хорошем production alert?

19. Как мониторить Spring Boot через Prometheus?

20. Что делать, если Grafana dashboard стал тормозить?

---

## 50 follow-up questions

1. Почему raw counter почти всегда нужно оборачивать в `rate()`?

2. Чем `rate()` отличается от `increase()`?

3. Почему `irate()` обычно не используют для alerting?

4. Как выбрать window для `rate()`?

5. Что будет, если scrape interval 30s, а `rate(...[20s])`?

6. Что такое staleness в Prometheus?

7. Почему `sum(rate())` обычно лучше, чем `rate(sum())` для counters?

8. Как правильно агрегировать histogram buckets?

9. Почему при `histogram_quantile()` нельзя потерять label `le`?

10. Как выбрать histogram buckets под latency SLO?

11. Почему p99 может быть noisy?

12. Чем Summary хуже Histogram для distributed aggregation?

13. Что такое native histograms?

14. Что такое exemplar?

15. Как связать exemplar с trace?

16. Что такое target в Prometheus?

17. Что такое job и instance labels?

18. Чем scrape timeout отличается от scrape interval?

19. Что будет, если scrape длится дольше interval?

20. Что такое relabeling?

21. Чем target relabeling отличается от metric relabeling?

22. Как drop-нуть dangerous metrics на scrape уровне?

23. Как понять, какая metric создаёт много series?

24. Что такое cardinality churn?

25. Почему pod name label может быть нормальным, а pod UID опасным?

26. Почему route label лучше raw URI?

27. Что такое kube-state-metrics?

28. Чем kube-state-metrics отличается от cAdvisor metrics?

29. Что показывает node-exporter?

30. Почему `up == 1` не гарантирует readiness для users?

31. Как debug-ить ServiceMonitor, который не появился в targets?

32. Что проверять: Service labels или Pod labels?

33. Почему endpoint port name важен для ServiceMonitor?

34. Как Prometheus Operator выбирает ServiceMonitor?

35. Что такое PrometheusRule?

36. Как проверить, что alerting rule loaded?

37. Чем Grafana Alerting отличается от Prometheus alerting?

38. Когда лучше держать rules в PrometheusRule, а не в UI?

39. Что такое Alertmanager grouping?

40. Что такое inhibition?

41. Что такое silence?

42. Почему alerts должны иметь runbook_url?

43. Что такое SLO burn rate?

44. Почему CPU alert без impact часто плохой?

45. Как проектировать service dashboard?

46. Как хранить Grafana dashboards as code?

47. Как мониторить сам Prometheus?

48. Что делать при Prometheus disk full?

49. Когда нужен remote_write?

50. Как объяснить Prometheus/Grafana pipeline от Spring Boot endpoint до PagerDuty alert?

---

## Senior answer (30-60 секунд на собесе)

Prometheus — это monitoring system и time-series database для metrics. Он scrape-ит targets по HTTP, сохраняет time series с labels, даёт PromQL для queries и rules для alerting. Grafana — это visualization и dashboard layer, который подключается к Prometheus как data source и помогает строить dashboards, explore views и alerts.

В Kubernetes production-сетапе я обычно использую Prometheus Operator или kube-prometheus-stack: приложения отдают `/actuator/prometheus`, ServiceMonitor/PodMonitor описывает scrape targets, Prometheus собирает metrics, PrometheusRule задаёт recording и alerting rules, Alertmanager маршрутизирует notifications, Grafana визуализирует RED/USE/SLO dashboards.

Главные риски — high cardinality labels, плохие PromQL queries, noisy alerts, отсутствие SLO-oriented dashboards, неправильные histogram buckets, тяжёлые Grafana panels и отсутствие контроля за retention/storage. Я не кладу `user_id`, `request_id`, `trace_id` в metric labels; для этого есть logs и traces.

---

## Шпаргалка на 30 секунд

- Prometheus = scrape + TSDB + PromQL + alerting rules.

- Grafana = dashboards + Explore + visualization + alerting UI.

- Counter → `rate()` / `increase()`.

- Gauge → current value.

- Histogram → latency distribution + `histogram_quantile()`.

- Labels должны быть low-cardinality.

- `user_id`, `request_id`, `trace_id`, raw URL — нельзя в metric labels.

- Kubernetes scraping: ServiceMonitor/PodMonitor через Prometheus Operator.

- Good dashboard starts with RED/SLO, not CPU.

- Good alert is actionable, has `for`, severity, owner and runbook.

- Recording rules speed up dashboards but create new series.

---

## Что почитать дальше

1. [Prometheus Docs — Overview](https://prometheus.io/docs/introduction/overview/) — общая архитектура Prometheus, pull model, service discovery, PromQL и alerting.

2. [Prometheus Docs — Data model](https://prometheus.io/docs/concepts/data_model/) — metric name, labels и time series.

3. [Prometheus Docs — Metric types](https://prometheus.io/docs/concepts/metric_types/) — Counter, Gauge, Histogram, Summary и native histograms.

4. [Prometheus Docs — Metric and label naming](https://prometheus.io/docs/practices/naming/) — naming conventions и предупреждение про high-cardinality labels.

5. [Prometheus Docs — Querying basics](https://prometheus.io/docs/prometheus/latest/querying/basics/) — PromQL basics.

6. [Prometheus Docs — Alerting rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/) — как задавать alert rules.

7. [Prometheus Docs — Recording rules](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/) — как precompute expensive PromQL.

8. [Prometheus Operator Docs — Getting Started](https://prometheus-operator.dev/docs/developer/getting-started/) — ServiceMonitor, PodMonitor и Prometheus CRDs.

9. [Grafana Docs — Prometheus data source](https://grafana.com/docs/grafana/latest/datasources/prometheus/) — как Grafana подключается к Prometheus и выполняет PromQL.

10. [Grafana Docs — Alerting](https://grafana.com/docs/grafana/latest/alerting/) — Grafana alert rules, contact points и notification policies.

11. [Spring Boot Docs — Metrics / Prometheus](https://docs.spring.io/spring-boot/reference/actuator/metrics.html) — `/actuator/prometheus` и Micrometer integration.

12. [Micrometer Docs — Prometheus](https://docs.micrometer.io/micrometer/reference/implementations/prometheus.html) — Prometheus registry и Micrometer details.

13. [Google SRE Book — Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/) — symptom-oriented monitoring и alerting philosophy.

---

## Недостающие смежные темы

- [[12_Observability_Production/Observability Master Map|Observability Master Map]] — общая карта logs/metrics/traces/SLO.

- [[12_Observability_Production/Logs Metrics Traces|Logs Metrics Traces]] — различие telemetry signals и когда использовать каждый.

- [[12_Observability_Production/OpenTelemetry|OpenTelemetry]] — instrumentation и OTLP pipeline.

- [[12_Observability_Production/Correlation ID Trace ID|Correlation ID Trace ID]] — как связывать logs, traces и metrics.

- [[12_Observability_Production/ELK Loki|ELK Loki]] — logs backend и label cardinality.

- [[12_Observability_Production/Jaeger Tempo|Jaeger Tempo]] — distributed tracing и trace drill-down.

- [[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]] — health endpoints и readiness/liveness.

- [[11_Docker_Kubernetes_DevOps/Kubernetes Debugging|Kubernetes Debugging]] — команды для проверки Pod/Service/Ingress/metrics.

- [[12_Observability_Production/Incident Response|Incident Response]] — как использовать dashboards during outage.

- [[12_Observability_Production/Production Debugging Master Map|Production Debugging Master Map]] — общий production-debug loop.

- Spring Boot Actuator — отдельная заметка нужна для health/metrics/prometheus/info/env/loggers.

- SLO Error Budget — отдельная заметка нужна для burn-rate alerts и SLO dashboards.
