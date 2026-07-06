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

  - "[[12_Observability_Production/Prometheus Grafana|Prometheus Grafana]]"

  - "[[12_Observability_Production/Logs Metrics Traces|Logs Metrics Traces]]"

  - "[[12_Observability_Production/OpenTelemetry|OpenTelemetry]]"

  - "[[12_Observability_Production/Incident Response|Incident Response]]"

  - "[[12_Observability_Production/Production Debugging Master Map|Production Debugging Master Map]]"

  - "[[12_Observability_Production/Correlation ID Trace ID|Correlation ID Trace ID]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]]"

---

# SLI SLO SLA

## TL;DR

`SLI` — измеряемый показатель поведения сервиса с точки зрения пользователя: доля успешных запросов, доля запросов быстрее 500 ms, свежесть данных, корректность результата, durability записей.

`SLO` — целевое значение SLI за определённое окно: например, «99.9% valid requests к `POST /orders` должны завершаться успешно за rolling 30 days» или «99% поисковых запросов должны укладываться в 800 ms».

`SLA` — внешнее договорное обязательство перед клиентом с правилами измерения, исключениями и последствиями нарушения: service credits, возврат денег, право расторгнуть контракт или другой commercial remedy.

На Senior-уровне важно не просто знать определения, а уметь:

- выбрать user-centric SLI вместо CPU/heap/uptime процесса;

- определить `good events` и `valid events`;

- задать measurement point и time window;

- посчитать error budget;

- настроить burn-rate alerts до фактического нарушения SLO;

- отделить внутренний SLO от договорного SLA;

- связать error-budget policy с releases, incidents и reliability work;

- не скрыть реальную деградацию неправильными exclusions, averages и low-traffic статистикой.

Production-правило: SLO должен измерять пользовательский результат, которым команда реально управляет. Если SLO нельзя однозначно посчитать, объяснить бизнесу и использовать для принятия решений, это не рабочий SLO, а декоративная метрика.

---

## Mental model

Представь службу доставки.

`SLI` — фактическое измерение: сколько заказов доставлено вовремя, сколько потеряно, сколько имели неправильный состав.

`SLO` — внутренняя цель компании: не менее 99% заказов доставлять в обещанное окно в течение каждого rolling 30-day периода.

`SLA` — обещание клиенту в договоре: если ежемесячный показатель опустится ниже 98.5%, клиент получает компенсацию по заранее определённой таблице.

`Error budget` — допустимая доля плохого результата. При SLO 99.9% error budget равен 0.1%. Он не означает, что сбои специально планируют. Он задаёт количественную границу риска, в пределах которой можно выпускать изменения без превращения надёжности в религию «100% любой ценой».

`Burn rate` — скорость расходования error budget:

- `1x` — бюджет расходуется ровно с той скоростью, которая допустима на всём SLO window;

- `10x` — бюджет расходуется в десять раз быстрее;

- `0x` — плохих событий нет;

- `>1x` длительное время — SLO под угрозой;

- очень высокий burn rate за короткое окно — вероятный incident.

Где метафора ломается:

- не каждый неуспех является ответственностью сервиса: invalid client request может быть исключён из denominator;

- «доставлено вовремя» надо определить точно: от какого timestamp до какого, для каких регионов и заказов;

- один глобальный показатель может скрывать провал конкретного tenant, региона или endpoint;

- SLA часто содержит юридические exclusions, которые нельзя переносить во внутренний SLO;

- 99.9% доступности не гарантирует правильность, низкую latency или свежесть данных.

> [!warning] Senior-формулировка

> SLI/SLO/SLA — это не три уровня одной и той же метрики. SLI — способ измерения, SLO — инженерная цель, SLA — договор. Один SLA может опираться на несколько SLI, а внутренние SLO обычно должны быть строже внешнего SLA.

---

## Как это работает внутри

Упрощённый процесс:

```mermaid

flowchart TD

  A[Business user journey] --> B[Define reliable outcome]

  B --> C[Choose measurement point]

  C --> D[Define valid and good events]

  D --> E[Collect telemetry]

  E --> F[Calculate SLI]

  F --> G[Compare with SLO target]

  G --> H[Calculate error budget]

  H --> I[Burn rate alerts]

  I --> J[Incident or reliability decision]

  H --> K[Release and error-budget policy]

  G --> L[SLA reporting if contractually applicable]

```

Рабочий SLO отвечает минимум на восемь вопросов:

1. Какой user journey или capability защищаем?

2. Что считается valid event?

3. Что считается good event?

4. Где измеряем результат?

5. Какой target?

6. Какое time window?

7. Какие exclusions допустимы?

8. Кто владелец SLO и что происходит при burn/breach?

> [!note] Версия и scope

> Заметка ориентирована на SRE/observability практики, актуальные в 2026 году: user-centric SLIs, error budgets, multi-window burn-rate alerts, Prometheus/Grafana, OpenTelemetry и Kubernetes/Spring Boot environments. Конкретные legal SLA формулировки должен проверять юрист, а не инженерный конспект.

---

## SLI vs SLO vs SLA

| Термин       | Что это                         | Пример                            | Кто использует                            | Что происходит при нарушении             |
| ------------ | ------------------------------- | --------------------------------- | ----------------------------------------- | ---------------------------------------- |
| `SLI`        | Измеренное значение reliability | 99.94% успешных checkout attempts | Engineers, SRE, product                   | Сам по себе ничего; это measurement      |
| `SLO`        | Цель для SLI за окно            | ≥99.9% за rolling 30 days         | Engineering, product, operations          | Incident/reliability work/release policy |
| `SLA`        | Контрактное обязательство       | ≥99.5% monthly availability       | Customer, legal, sales, vendor management | Credits, penalties, contract remedies    |
| Error budget | Допустимая доля bad events      | 0.1% при SLO 99.9%                | Engineering + product                     | Управляет risk/release decisions         |
| Burn rate    | Скорость расходования budget    | 14.4x за 1h                       | On-call, SRE                              | Alert/incident depending on policy       |

Главная практическая связь:

```text

SLI = measured reliability

SLO = required reliability

Error budget = 1 - SLO

SLA = external promise, usually looser than internal SLO

```

---

## Базовая математика

### Event-based SLI

Самая полезная модель:

```text

SLI = good_events / valid_events

```

Где:

- `valid_events` — все события, к которым применим SLO;

- `good_events` — valid events, которые удовлетворили reliability criterion;

- `bad_events = valid_events - good_events`.

Пример:

- valid requests: 10 000 000;

- successful requests: 9 995 000;

- SLI = `9 995 000 / 10 000 000 = 99.95%`.

Если SLO = 99.9%, цель выполнена.

### Error budget

```text

error_budget_fraction = 1 - SLO

allowed_bad_events = valid_events * error_budget_fraction

```

Для SLO 99.9%:

```text

1 - 0.999 = 0.001 = 0.1%

```

При 10 000 000 valid events допустимо:

```text

10 000 000 * 0.001 = 10 000 bad events

```

### Burn rate

```text

burn_rate = observed_error_rate / allowed_error_rate

```

Для SLO 99.9% allowed error rate = 0.1%.

Если за последнее окно error rate = 1%:

```text

burn_rate = 1% / 0.1% = 10x

```

То есть budget расходуется в десять раз быстрее допустимого темпа.

### Availability time equivalent

Для time-based availability приблизительный downtime budget:

|    SLO | Error budget |        30 дней |           365 дней |
| -----: | -----------: | -------------: | -----------------: |
|    99% |           1% |    ~7 h 12 min |   ~3 d 15 h 36 min |
|  99.9% |         0.1% | ~43 min 12 sec | ~8 h 45 min 36 sec |
| 99.95% |        0.05% | ~21 min 36 sec | ~4 h 22 min 48 sec |
| 99.99% |        0.01% |  ~4 min 19 sec |     ~52 min 34 sec |

> [!warning] Не путать

> Для request-based SLO error budget считается по событиям, а не автоматически переводится в минуты. Высокий трафик во время короткого outage может сжечь больше budget, чем долгий outage ночью.

---

## Хороший SLI начинается с user journey

Плохой порядок:

1. Посмотреть, какие metrics уже есть.

2. Выбрать удобную.

3. Назвать её SLI.

Правильный порядок:

1. Определить user journey.

2. Зафиксировать, какой результат ожидает пользователь.

3. Выбрать точку измерения, максимально близкую к пользователю.

4. Только потом определить telemetry и query.

Примеры journeys:

| User journey               | Reliability outcome                             | Возможный SLI                                             |
| -------------------------- | ----------------------------------------------- | --------------------------------------------------------- |
| Пользователь создаёт заказ | Заказ создан ровно один раз и возвращён ID      | successful unique creates / valid create attempts         |
| Пользователь ищет товар    | Результат получен быстро и не пуст из-за ошибки | responses <800 ms and semantically valid / valid searches |
| Клиент загружает файл      | Файл принят и доступен после подтверждения      | durable uploads / acknowledged uploads                    |
| Аналитик смотрит dashboard | Данные не старше 15 минут                       | fresh query responses / valid queries                     |
| Consumer получает event    | Event обработан не позднее 2 минут              | events processed within deadline / produced events        |

---

## Основные типы SLI

### Availability SLI

Отвечает: может ли пользователь успешно выполнить операцию?

```text

availability = successful_valid_requests / valid_requests

```

Нужно заранее решить:

- считать ли `4xx` плохими событиями;

- считать ли timeout как failure;

- учитывать ли retries как отдельные attempts;

- что делать с cancelled requests;

- считать ли partial response успешным;

- измерять на server, ingress, gateway или synthetic probe.

Частый выбор:

- `5xx` и server timeout — bad;

- ожидаемые `4xx` из-за invalid input — excluded или good с точки зрения availability;

- unexpected `429` из-за capacity — bad;

- intentional business rejection — не infrastructure failure, но может иметь отдельный correctness SLI.

### Latency SLI

Отвечает: какая доля valid requests завершилась быстрее заданного threshold?

```text

latency_sli = requests_faster_than_threshold / valid_requests

```

Пример SLO:

```text

99% valid checkout requests complete within 750 ms over rolling 28 days.

```

Для SLO лучше bucket ratio, а не среднее и не только p99.

Почему average плох:

- скрывает tail latency;

- один быстрый поток компенсирует очень медленный;

- не показывает долю пользователей, нарушивших threshold.

Почему `p99 < 750 ms` не всегда лучший SLO:

- percentile сложнее агрегировать между instances и окнами;

- histogram bucket позволяет напрямую считать good/total events;

- percentile полезен для диагностики и dashboard, но SLO-модель должна быть однозначной.

### Correctness SLI

Отвечает: сервис выдал правильный результат?

Примеры:

- заказ не был создан дважды;

- сумма платежа совпадает с invoice;

- данные не потеряны при подтверждённой записи;

- recommendation payload соответствует policy;

- inventory не ушёл в отрицательное значение.

Correctness часто нельзя измерить только HTTP status. Нужны domain events, reconciliation jobs, invariants и audit data.

### Freshness SLI

Отвечает: насколько актуальны данные?

```text

freshness = responses_with_data_age_below_threshold / valid_responses

```

Примеры:

- 99.5% dashboards показывают данные не старше 10 минут;

- 99.9% events обработаны в течение 2 минут;

- replica lag ниже 5 секунд для 99.9% reads.

### Durability SLI

Отвечает: остаются ли подтверждённые данные сохранными?

Пример:

```text

acknowledged_records_still_recoverable / acknowledged_records

```

Durability трудно проверить в realtime, поэтому используются:

- backup restore tests;

- replication health;

- reconciliation;

- checksums;

- audit trails;

- disaster recovery exercises.

### Throughput/capacity SLI

Может описывать способность обработать ожидаемую нагрузку, но обычно его надо связать с user outcome:

Плохо:

```text

service processes 10k RPS

```

Лучше:

```text

at agreed load profile, 99.9% valid requests succeed and 99% complete under 500 ms

```

### Quality SLI

Полезен для search, recommendations, ML/RAG и data products:

- search result relevance;

- answer groundedness;

- classification accuracy;

- valid response schema;

- successful business completion rate.

Это сложнее operational metrics и требует offline/online evaluation.

---

## Request-based vs window-based SLI

### Request-based

Каждый request/event классифицируется как good или bad.

```text

good requests / valid requests

```

Плюсы:

- отражает реальное число затронутых users/events;

- высокий трафик имеет больший вес;

- удобно для HTTP, RPC, messages.

Минусы:

- один крупный tenant может доминировать;

- retries могут искажать denominator;

- low-traffic сервисы дают шумные ratios.

### Window-based

Время делится на окна, например по 1 минуте. Каждое окно good или bad.

```text

good_windows / total_windows

```

Пример: minute считается good, если availability ≥99% и p99 latency ≤500 ms.

Плюсы:

- проще интерпретировать как availability over time;

- ограничивает влияние traffic spikes;

- подходит для batch/freshness и low-traffic services.

Минусы:

- threshold внутри окна может скрывать bad requests;

- размер окна влияет на результат;

- теряется точная доля affected users.

| Модель          | Лучше для                                 | Главный риск                           |
| --------------- | ----------------------------------------- | -------------------------------------- |
| Request-based   | High-traffic API, events                  | Traffic/tenant weighting               |
| Window-based    | Low traffic, batch, stateful availability | Threshold и window-size artifacts      |
| Synthetic check | External reachability/user flow           | Низкое покрытие реальных комбинаций    |
| Client-side SLI | Реальный user experience                  | Telemetry sampling/privacy/ad blockers |

---

## Measurement point

Один и тот же сервис может выглядеть по-разному из разных точек.

```mermaid

flowchart LR

  U[User] --> CDN[CDN]

  CDN --> GW[API Gateway / Ingress]

  GW --> APP[Spring Boot App]

  APP --> DB[(Database)]

  APP --> EXT[External API]



  U -. client-side SLI .-> CDN

  GW -. edge/server SLI .-> APP

  APP -. application SLI .-> DB

  EXT -. dependency SLI .-> APP

```

| Точка           | Что видит                              | Что не видит                                        |
| --------------- | -------------------------------------- | --------------------------------------------------- |
| Client/RUM      | Реальную end-to-end latency и failures | Не всегда есть coverage, privacy constraints        |
| Synthetic probe | Внешний availability path              | Реальное distribution и authenticated flows         |
| CDN/Gateway     | Edge status/latency, routing failures  | Ошибки после async acceptance, business correctness |
| Application     | Internal processing, exceptions        | DNS/TLS/client network failures до приложения       |
| Dependency      | Health downstream component            | Полный user outcome                                 |

Senior-правило: основной SLI измеряй максимально близко к пользователю, а component SLIs используй для diagnosis и ownership.

---

## SLO specification

Хорошая спецификация:

```text

For valid authenticated checkout attempts received by the public API gateway,

99.9% must return a successful checkout result without duplicate charge

within 2 seconds over a rolling 28-day window.

```

Она содержит:

- scope;

- valid event;

- measurement point;

- success criterion;

- latency criterion;

- target;

- window.

Практический шаблон:

```yaml

service: checkout-api

owner: payments-platform

journey: create checkout

measurement_point: public-api-gateway

window: rolling_28d

sli:

  valid_events: authenticated POST /v1/checkouts excluding client cancellation

  good_events: HTTP 2xx and duration <= 2s and no duplicate_charge_event

slo:

  target: 99.9

exclusions:

  - approved maintenance only when contract permits

  - verified upstream provider outage only for SLA reporting, not internal SLO

alerting:

  - fast_burn

  - slow_burn

error_budget_policy: docs/runbooks/checkout-error-budget.md

```

> [!danger] Exclusions

> Exclusion — это часть reliability contract, а не способ сделать dashboard зелёным. Внутренний SLO обычно не должен автоматически исключать dependency failures: для пользователя неважно, какой vendor сломался.

---

## SLO window

### Rolling window

Например rolling 28 days или 30 days.

Плюсы:

- каждый день показывает последние N дней;

- не происходит «обнуления» в первый день месяца;

- лучше для operational decisions.

Минусы:

- breach постепенно выходит из окна;

- harder to explain in contractual reports.

### Calendar window

Например календарный месяц.

Плюсы:

- удобно для billing и SLA;

- соответствует contracts/accounting.

Минусы:

- budget резко reset-ится;

- поведение команды может стать неестественным около границ месяца.

| Window             | Типичное использование                                      |
| ------------------ | ----------------------------------------------------------- |
| Rolling 28/30 days | Internal SLO, engineering decisions                         |
| Calendar month     | SLA reporting, commercial commitments                       |
| Rolling 7 days     | Быстрый operational signal, но нестабилен                   |
| Quarter            | Executive reporting, слишком медленно для incident alerting |

---

## Error budget policy

Error budget полезен только вместе с правилами действий.

Пример policy:

| Budget state       | Действия                                               |
| ------------------ | ------------------------------------------------------ |
| >75% remaining     | Нормальный release cadence                             |
| 25–75% remaining   | Review risky releases, усилить canary/rollback         |
| <25% remaining     | Reliability work приоритетнее low-value features       |
| Exhausted          | Freeze risky changes, root-cause review, recovery plan |
| Fast burn incident | Немедленный mitigation независимо от total remaining   |

Нельзя механически запрещать все изменения: reliability fixes, security patches и mitigation deployments могут быть необходимы даже при exhausted budget.

```mermaid

flowchart TD

  A[Observe burn rate and budget] --> B{Fast burn?}

  B -->|Yes| C[Incident response and mitigation]

  B -->|No| D{Budget remaining healthy?}

  D -->|Yes| E[Normal delivery]

  D -->|Low| F[Reduce risk and prioritize reliability]

  D -->|Exhausted| G[Error-budget policy]

  G --> H[Freeze risky releases]

  G --> I[Allow reliability/security fixes]

  G --> J[Postmortem and recovery plan]

```

---

## SLA design

SLA — не просто SLO, опубликованный клиенту.

SLA должен определить:

- covered service/features;

- metric formula;

- measurement source;

- reporting window;

- target;

- exclusions;

- planned maintenance rules;

- customer responsibilities;

- claim procedure;

- remedies/service credits;

- maximum liability;

- dispute process.

Пример структуры:

```text

Monthly Availability Percentage =

(total minutes - unavailable minutes) / total minutes * 100%

```

Но даже эта формула требует уточнений:

- unavailable для одного tenant или всех;

- считается ли degraded performance outage;

- какой probe/region — источник истины;

- что делать при partial API outage;

- исключается ли maintenance;

- как округлять;

- кто должен открыть claim и за сколько дней.

> [!warning] Engineering point

> Не обещай SLA 99.99%, если архитектура, dependencies, on-call, deployment process и disaster recovery не поддерживают этот уровень. Каждая дополнительная девятка резко повышает стоимость и снижает допустимый failure budget.

---

## Почему внутренний SLO должен быть строже SLA

Пример:

- external SLA: 99.9%;

- internal SLO: 99.95%;

- engineering target/capacity design: 99.99% under normal conditions.

Зачем margin:

- measurement differences;

- vendor/dependency risk;

- delayed incident detection;

- rollout failures;

- customer claims;

- clock/data gaps;

- непредсказуемые peaks.

Если internal SLO равен SLA, любое небольшое превышение error budget сразу становится commercial breach.

---

## Composite и tiered SLO

Один user journey может иметь несколько независимых целей:

```text

Availability SLO: 99.95%

Latency SLO: 99% under 500 ms

Correctness SLO: 99.999% without duplicate charge

Freshness SLO: 99.9% ledger visible within 60 s

```

Не стоит объединять их в одну непрозрачную формулу. Отдельные SLO показывают разные failure modes и business impact.

Tiering:

| Tier   | Пример                          | Ожидаемый подход                       |
| ------ | ------------------------------- | -------------------------------------- |
| Tier 0 | Payment authorization, identity | Строгий SLO, 24/7 on-call, multi-AZ/DR |
| Tier 1 | Checkout, orders                | Высокий SLO, strong incident response  |
| Tier 2 | Recommendations                 | Degrade gracefully, менее строгий SLO  |
| Tier 3 | Internal admin/report           | Business-hours support, relaxed SLO    |

Tier должен влиять на architecture и operations, а не быть только label в catalog.

---

## Dependency SLO и end-to-end reliability

При последовательных независимых компонентах грубая availability системы — произведение доступностей:

```text

A_system ≈ A1 * A2 * A3 ...

```

Три обязательных компонента по 99.9%:

```text

0.999 * 0.999 * 0.999 ≈ 99.7003%

```

Это упрощение, но оно показывает важную мысль: end-to-end SLO нельзя получить, назначив всем dependency такой же target, как системе.

Способы улучшить:

- remove synchronous dependency;

- cache/fallback;

- queue async work;

- redundancy;

- graceful degradation;

- tighter component SLOs;

- reduce number of critical-path components.

> [!tip] Interview phrase

> Component availability is not the user SLO. I start with the user journey and then allocate a reliability budget across critical-path components and dependencies.

---

## Prometheus: availability SLI

Предположим, Spring Boot/Micrometer экспортирует `http_server_requests_seconds_count`.

Простой availability ratio:

```promql

sum(rate(http_server_requests_seconds_count{

  application="checkout-api",

  uri!~"/actuator.*",

  status!~"5.."

}[5m]))

/

sum(rate(http_server_requests_seconds_count{

  application="checkout-api",

  uri!~"/actuator.*"

}[5m]))

```

Но production query должна уточнить semantics:

```promql

sum(rate(http_server_requests_seconds_count{

  application="checkout-api",

  uri="/v1/checkouts",

  method="POST",

  outcome!="SERVER_ERROR"

}[5m]))

/

sum(rate(http_server_requests_seconds_count{

  application="checkout-api",

  uri="/v1/checkouts",

  method="POST"

}[5m]))

```

Проблемы:

- Micrometer `uri` должен быть route template, не raw URL;

- client cancellations и gateway timeouts могут не попасть в application metric;

- success status может скрывать business failure в payload;

- retries увеличивают attempts;

- `429` semantics зависят от ownership и capacity contract.

Лучше строить primary SLI на gateway/ingress или dedicated business counter, а app metrics использовать для breakdown.

---

## Prometheus: latency SLI

Для histogram threshold 500 ms:

```promql

sum(rate(http_server_requests_seconds_bucket{

  application="checkout-api",

  uri="/v1/checkouts",

  method="POST",

  le="0.5"

}[5m]))

/

sum(rate(http_server_requests_seconds_count{

  application="checkout-api",

  uri="/v1/checkouts",

  method="POST"

}[5m]))

```

Это доля requests, завершившихся не медленнее 500 ms.

Для dashboard p99:

```promql

histogram_quantile(

  0.99,

  sum by (le) (

    rate(http_server_requests_seconds_bucket{

      application="checkout-api",

      uri="/v1/checkouts"

    }[5m])

  )

)

```

> [!note] Bucket design

> Если SLO threshold = 500 ms, histogram должен иметь bucket `le="0.5"` или достаточно близкий bucket. Иначе точный good/total SLI посчитать нельзя без interpolation/error.

---

## Recording rules

Сложные SLO queries лучше превращать в stable recording rules.

```yaml

groups:

  - name: checkout-sli

    interval: 30s

    rules:

      - record: job:sli_checkout_valid_requests:rate5m

        expr: |

          sum(rate(http_server_requests_seconds_count{

            application="checkout-api",

            uri="/v1/checkouts",

            method="POST"

          }[5m]))



      - record: job:sli_checkout_bad_requests:rate5m

        expr: |

          sum(rate(http_server_requests_seconds_count{

            application="checkout-api",

            uri="/v1/checkouts",

            method="POST",

            outcome="SERVER_ERROR"

          }[5m]))



      - record: job:sli_checkout_error_ratio:rate5m

        expr: |

          job:sli_checkout_bad_requests:rate5m

          /

          clamp_min(job:sli_checkout_valid_requests:rate5m, 1)

```

Плюсы:

- dashboards и alerts используют одну формулу;

- легче review/versioning;

- меньше дорогих repeated queries;

- можно тестировать rules через `promtool`.

---

## Burn-rate alerts

Плохой alert:

```text

page if availability < 99.9% for 5m

```

Почему плох:

- слишком шумный при low traffic;

- не учитывает размер error budget и SLO window;

- может page из-за краткого малозначимого spike;

- может поздно заметить медленную хроническую деградацию.

Лучше multi-window multi-burn-rate alerts.

Для SLO 99.9%:

```text

allowed_error_rate = 0.001

burn_rate = observed_error_rate / 0.001

```

Пример fast-burn alert:

```promql

(

  error_ratio_5m > 14.4 * 0.001

)

and

(

  error_ratio_1h > 14.4 * 0.001

)

```

Пример slow-burn alert:

```promql

(

  error_ratio_30m > 6 * 0.001

)

and

(

  error_ratio_6h > 6 * 0.001

)

```

Конкретные thresholds/windows зависят от:

- SLO window;

- допустимой скорости response;

- traffic volume;

- on-call policy;

- business impact.

Типовой принцип:

| Alert       | Long window | Short window |   Burn | Назначение                    |
| ----------- | ----------: | -----------: | -----: | ----------------------------- |
| Fast burn   |          1h |           5m | ~14.4x | Page: severe outage           |
| Medium burn |          6h |          30m |    ~6x | Page/ticket depending on tier |
| Slow burn   |          3d |           6h |    ~1x | Ticket/reliability work       |

> [!warning] Не копируй thresholds вслепую

> Multi-window alerting — шаблон, а не магические числа. Проверь, какую долю budget alert означает, как он ведёт себя на твоём traffic и сколько времени остаётся до exhaustion.

---

## Low traffic и статистические ловушки

Для endpoint с 10 requests в час один failure = 10% error rate.

Проблемы:

- ratio скачет;

- burn rate становится огромным;

- short-window alert шумит;

- `clamp_min` может скрыть отсутствие traffic;

- zero requests может выглядеть как healthy или no data.

Решения:

- увеличить evaluation window;

- использовать window-based SLI;

- добавить synthetic traffic;

- задавать minimum event count;

- отделить `no traffic/no data` alert;

- агрегировать по meaningful journey, а не слишком узкому endpoint.

Пример guard:

```promql

(

  error_ratio_1h > 0.0144

)

and

(

  increase(valid_requests_total[1h]) > 100

)

```

---

## Spring Boot и Micrometer

Actuator + Micrometer могут дать технические metrics, но domain SLI часто требует custom counters.

```java

package demo.checkout;



import io.micrometer.core.instrument.Counter;

import io.micrometer.core.instrument.MeterRegistry;

import org.springframework.stereotype.Component;



@Component

public final class CheckoutSliMetrics {



    private final Counter validAttempts;

    private final Counter goodAttempts;

    private final Counter duplicateCharges;



    public CheckoutSliMetrics(MeterRegistry registry) {

        this.validAttempts = Counter.builder("checkout_sli_attempts_total")

                .description("Valid checkout attempts")

                .register(registry);



        this.goodAttempts = Counter.builder("checkout_sli_good_total")

                .description("Checkout attempts satisfying the reliability contract")

                .register(registry);



        this.duplicateCharges = Counter.builder("checkout_duplicate_charge_total")

                .description("Detected duplicate charges")

                .register(registry);

    }



    public void recordValidAttempt() {

        validAttempts.increment();

    }



    public void recordGoodAttempt() {

        goodAttempts.increment();

    }



    public void recordDuplicateCharge() {

        duplicateCharges.increment();

    }

}

```

Не делай high-cardinality tags:

Плохо:

```java

Counter.builder("checkout_result_total")

        .tag("user_id", userId)

        .tag("order_id", orderId)

        .register(registry)

        .increment();

```

Лучше:

```java

Counter.builder("checkout_result_total")

        .tag("result", "success")

        .tag("region", normalizedRegion)

        .register(registry)

        .increment();

```

`user_id`, `order_id`, `trace_id` должны жить в logs/traces, а не metric labels.

---

## OpenTelemetry и SLO

OpenTelemetry не является SLO engine. Он поставляет telemetry:

- metrics для SLI ratios;

- traces для diagnosis и exemplars;

- logs для details;

- resource attributes для service/environment identity.

```mermaid

flowchart LR

  A[Spring Boot instrumentation] --> B[OpenTelemetry SDK or Agent]

  B --> C[OTel Collector]

  C --> D[Prometheus compatible backend]

  C --> E[Tempo or Jaeger]

  C --> F[Loki or ELK]

  D --> G[SLI and SLO rules]

  G --> H[Burn rate alerts]

  H --> I[Incident Response]

  G --> J[Grafana SLO dashboard]

  J --> E

  J --> F

```

Нужно обеспечить единые attributes:

- `service.name`;

- `service.namespace`;

- `service.version`;

- `deployment.environment.name`;

- region/cluster;

- stable route names.

Без этого SLO queries будут смешивать environments или versions.

---

## Kubernetes и SLO

Kubernetes metrics сами по себе редко являются user SLI.

| Kubernetes signal               | Это SLI?   | Правильное использование       |
| ------------------------------- | ---------- | ------------------------------ |
| Pod Ready                       | Обычно нет | Диагностика capacity/routing   |
| Restart count                   | Нет        | Cause/symptom signal           |
| CPU usage                       | Нет        | Saturation/capacity diagnosis  |
| Deployment unavailable replicas | Нет        | Operational alert/context      |
| Ingress successful requests     | Может быть | Хорошая edge measurement point |
| Synthetic checkout success      | Да         | User journey SLI               |
| Message processing deadline     | Да         | Async freshness SLI            |

Пример: все Pod-ы `Ready`, но dependency отвечает wrong data. Kubernetes health зелёный, correctness SLO нарушен.

И наоборот: один Pod restarting при достаточной capacity может не затронуть user SLO.

---

## SLI для async messaging

HTTP-модель не подходит напрямую.

### Processing success

```text

good_events = messages processed successfully

valid_events = messages accepted for processing

```

### Freshness/deadline

```text

good_events = messages processed within 120 seconds

valid_events = produced messages

```

### End-to-end completion

Для заказа:

```text

order_created_event -> payment_authorized -> inventory_reserved -> order_confirmed

```

SLI может измерять долю orders, дошедших до terminal success state за 2 минуты.

Нельзя считать «Kafka publish succeeded» пользовательским success, если бизнес-процесс ещё не завершён.

Риски:

- duplicate delivery;

- retries;

- poison messages;

- delayed events;

- clock skew;

- missing terminal events;

- out-of-order processing.

---

## SLO dashboard

Минимальный dashboard:

1. Current SLI against target.

2. Error budget remaining.

3. Error budget burn rate: fast/slow windows.

4. Good, bad and valid event volume.

5. Breakdown по region/version/route/tenant tier.

6. Deploy markers.

7. Incident annotations.

8. Dependency health.

9. Data freshness/no-data status.

10. Links to logs/traces/runbook.

```mermaid

flowchart TD

  A[SLO summary] --> B[Current SLI]

  A --> C[Budget remaining]

  A --> D[Burn rate]

  D --> E[Fast windows]

  D --> F[Slow windows]

  A --> G[Good bad valid volume]

  A --> H[Breakdowns]

  H --> I[Region]

  H --> J[Version]

  H --> K[Route]

  A --> L[Deploy and incident annotations]

  A --> M[Logs traces runbook links]

```

---

## Senior answer (30–60 секунд на собесе)

SLI — это фактически измеренный user-centric показатель, например доля успешных valid requests или доля requests быстрее 500 ms. SLO — целевое значение этого SLI за конкретное окно, например 99.9% successful requests за rolling 30 days. SLA — внешнее договорное обязательство с методикой измерения, exclusions и финансовыми последствиями.

Я определяю SLO через user journey, measurement point, valid events, good events, target и window. Error budget равен `1 - SLO`, а burn rate показывает, насколько быстро он расходуется. В production я использую multi-window burn-rate alerts, чтобы page происходил при значимом риске исчерпания budget, а не по случайному CPU spike. Internal SLO обычно строже SLA. SLO нужен не только для dashboard: он должен управлять incident response, release risk и приоритетом reliability work.

---

## Production case

Симптом: `checkout-api` формально выполнял availability SLO 99.95%, но клиенты жаловались, что checkout «зависает» и повторное нажатие иногда создаёт два платежа. Dashboard был зелёным.

Исходный SLI:

```promql

sum(rate(http_server_requests_seconds_count{status!~"5.."}[30d]))

/

sum(rate(http_server_requests_seconds_count[30d]))

```

Почему он врал:

- `202 Accepted` считался success, хотя async workflow мог закончиться failure;

- timeout на API gateway не попадал в application metric;

- повторный client retry считался новым successful attempt;

- duplicate charge был business correctness failure, но HTTP request возвращал `200`;

- latency не входила в SLO;

- metric смешивала `/actuator`, admin и public endpoints.

Гипотезы:

- ошибка async saga;

- idempotency key не сохраняется атомарно;

- gateway timeout ниже реального processing time;

- consumer lag;

- database lock contention;

- payment provider retries.

Как проверяли:

```promql

sum(rate(ingress_requests_total{route="checkout",status=~"5.."}[5m]))

/

sum(rate(ingress_requests_total{route="checkout"}[5m]))

```

```promql

sum(rate(checkout_terminal_state_total{state="confirmed"}[5m]))

/

sum(rate(checkout_attempt_total[5m]))

```

```promql

sum(rate(checkout_duplicate_charge_total[5m]))

```

```promql

sum(rate(checkout_completion_seconds_bucket{le="2"}[5m]))

/

sum(rate(checkout_completion_seconds_count[5m]))

```

Root cause:

- application SLI измерял только принятие HTTP request;

- payment retry path не использовал атомарную idempotency reservation;

- при gateway timeout клиент повторял request;

- оба workflow могли дойти до provider;

- availability SLO не включал correctness и end-to-end completion.

Фикс:

1. Primary availability SLI перенесли на gateway + terminal business event.

2. Добавили отдельный correctness SLO на duplicate charges.

3. Добавили latency SLO от incoming request до terminal checkout state.

4. Idempotency key reservation перенесли в одну DB transaction с order creation.

5. Добавили outbox и deterministic payment command ID.

6. Настроили burn-rate alerts по end-to-end SLI.

7. Internal SLO сделали строже external SLA.

8. Error-budget policy связали с release freeze для payment path.

Новая спецификация:

```text

99.95% valid checkout attempts must reach exactly one terminal successful state

within 2 seconds over rolling 28 days, with duplicate-charge rate below 0.001%.

```

Как предотвратили повтор:

- SLO review при изменении workflow;

- contract test на idempotency;

- reconciliation job provider vs internal ledger;

- synthetic checkout probe;

- deploy annotations на SLO dashboard;

- monthly error-budget review с product и payments team.

---

## Что упускают на Middle, но обязаны знать на Senior

1. CPU, memory, Pod Ready и process uptime — обычно не user SLIs. Это diagnostic signals.

2. SLO требует точного denominator. Ошибка в `valid_events` делает всю математику бессмысленной.

3. HTTP `2xx` не гарантирует business success, correctness или durable completion.

4. Measurement point меняет результат. Application metrics не видят часть gateway, DNS, TLS и client failures.

5. Error budget — механизм управления риском, а не просто красивый процент на dashboard.

6. Burn-rate alerting лучше fixed threshold alerts, потому что учитывает SLO target и скорость exhaustion.

7. Low-traffic services требуют другой модели: longer windows, synthetic traffic или window-based SLI.

8. Internal SLO и external SLA не должны совпадать без safety margin.

9. Dependency outage обычно не стоит исключать из internal user SLO: пользователь всё равно пострадал.

10. SLO должен пересматриваться при изменении user journey, architecture, traffic mix и business priorities.

11. Percentile dashboard и event-based latency SLO — разные инструменты.

12. Один глобальный SLO может скрывать regional/tenant-specific catastrophe. Нужны breakdowns и guardrails.

---

## Типичные ошибки и антипаттерны

### 1. Назвать CPU utilization SLI

Плохо:

```text

SLI: CPU below 80%

```

Почему ломается: пользователь может получать ошибки при CPU 20%, а сервис может быть полностью healthy при CPU 90%.

Лучше:

```text

SLI: successful valid user operations / valid user operations

```

CPU оставить saturation signal для diagnosis/capacity.

---

### 2. SLO 100%

Плохо:

```text

SLO: 100% availability

```

Почему ломается:

- error budget = 0;

- любое событие — breach;

- невозможно безопасно deploy/migrate;

- стоимость растёт непропорционально;

- команда либо перестаёт менять систему, либо игнорирует SLO.

Исключение: отдельный safety invariant может требовать zero tolerance, например «никогда не списывать деньги дважды». Но это чаще correctness invariant, а не обычный availability SLO.

---

### 3. Считать все 4xx failures

Плохо:

```promql

status!~"2.."

```

Почему ломается: invalid password, malformed request или expected business rejection могут не отражать reliability сервиса.

Но нельзя автоматически исключать все 4xx: `429` из-за недостаточной capacity, unexpected `401` после auth regression и wrong routing могут быть server-owned failures.

Нужна domain classification.

---

### 4. Использовать average latency

Плохо:

```promql

rate(duration_sum[5m]) / rate(duration_count[5m])

```

Почему ломается: среднее скрывает tail и не отвечает, какая доля users нарушила latency objective.

Лучше: histogram bucket ratio для SLO, p95/p99 для diagnosis.

---

### 5. Исключать dependency outages

Плохо:

```text

Exclude all payment-provider failures from internal SLO.

```

Почему ломается: dashboard показывает green, клиент не может платить. Архитектурная зависимость — ответственность сервиса перед user journey.

Для external SLA exclusions могут быть договорными, но внутренний SLO должен показывать реальный user impact.

---

### 6. Alert только после breach

Плохо:

```text

Alert when 30-day SLI < 99.9%

```

Почему ломается: к моменту alert budget уже исчерпан, быстро восстановить 30-day ratio невозможно.

Лучше: burn-rate alerts прогнозируют exhaustion заранее.

---

### 7. Смешать environments и versions

Плохо:

```promql

sum(rate(requests_total[5m]))

```

Почему ломается: dev/stage/prod, canary и stable версии могут попасть в один ratio.

Лучше использовать stable resource labels:

```promql

{environment="prod",service="checkout-api"}

```

---

### 8. SLO без owner и policy

Плохо: dashboard существует, но никто не знает, кто отвечает и что делать при budget exhaustion.

Лучше определить:

- owner;

- on-call;

- runbook;

- alert routes;

- error-budget policy;

- review cadence.

---

### 9. Raw path как metric label

Плохо:

```text

uri=/orders/123456

```

Почему ломается: high cardinality и дорогие queries.

Лучше:

```text

uri=/orders/{id}

```

---

### 10. Один глобальный SLO на всё

Плохо:

```text

All company APIs: 99.9%

```

Почему ломается: admin traffic, health checks и massive low-value endpoints могут скрывать failure checkout/payment.

Лучше SLO по critical user journeys и service tiers.

---

## Практика руками

1. Возьми Spring Boot API и сформулируй availability SLO через `valid_events`, `good_events`, measurement point, target и rolling window. Проверяемый результат: спецификация не зависит от слов «сервер работает».

2. Добавь Micrometer histogram для endpoint и посчитай долю requests быстрее 500 ms через bucket. Проверяемый результат: PromQL good/total совпадает с controlled load test.

3. Создай recording rules для valid, bad, error ratio и burn rate. Проверяемый результат: `promtool check rules` проходит, dashboard использует recording rules.

4. Настрой fast-burn и slow-burn alerts. Проведи controlled failure через fault injection. Проверяемый результат: fast alert срабатывает быстро, slow alert не шумит на кратком spike.

5. Смоделируй low-traffic endpoint. Сравни request-based и window-based SLI. Проверяемый результат: объясни, почему один failure даёт нестабильный ratio и как это исправить.

6. Сделай dashboard: current SLI, target, budget remaining, burn rate, good/bad/valid volume, deploy annotations. Проверяемый результат: on-call может за минуту понять user impact и направление диагностики.

7. Напиши error-budget policy для Tier-1 сервиса. Проверяемый результат: документ явно разрешает reliability/security fixes и определяет действия при fast burn/exhaustion.

8. Добавь synthetic probe для critical user journey и сравни его с application metrics. Проверяемый результат: synthetic обнаруживает edge/DNS/TLS failure, которого не видно внутри JVM.

---

## Interview questions

1. Чем SLI отличается от SLO и SLA?

2. Что такое error budget и зачем он нужен?

3. Как выбрать good events и valid events?

4. Почему CPU utilization обычно не является SLI?

5. Чем request-based SLI отличается от window-based?

6. Почему latency SLO лучше считать bucket ratio, а не average?

7. Что такое burn rate?

8. Зачем multi-window burn-rate alerts?

9. Почему internal SLO должен быть строже external SLA?

10. Как спроектировать SLO для async Kafka workflow?

---

## 50 follow-up questions

1. Почему 100% SLO обычно вреден?

2. Что такое user-centric SLI?

3. Чем valid event отличается от total raw requests?

4. Когда `4xx` считается bad event?

5. Должен ли `429` нарушать availability SLO?

6. Как учитывать client cancellation?

7. Как учитывать retries в SLI?

8. Что такое request-based SLI?

9. Что такое window-based SLI?

10. Как выбрать размер окна для window-based SLI?

11. Чем rolling window отличается от calendar window?

12. Почему SLA часто использует calendar month?

13. Как посчитать error budget для 99.95%?

14. Как перевести time-based budget в downtime minutes?

15. Почему event-based budget нельзя всегда переводить в минуты?

16. Что означает burn rate 1x?

17. Что означает burn rate 14.4x?

18. Почему нужен short и long window одновременно?

19. Как настроить alert для low-traffic service?

20. Что делать при no data?

21. Почему p99 нельзя просто усреднить между instances?

22. Чем histogram bucket ratio лучше average latency?

23. Почему bucket boundaries должны совпадать с SLO threshold?

24. Где лучше измерять SLI: app, ingress или client?

25. Что application metrics не видят?

26. Как synthetic monitoring дополняет server-side SLI?

27. Что такое correctness SLI?

28. Как измерять duplicate charge SLO?

29. Что такое freshness SLI?

30. Как измерять Kafka processing deadline?

31. Что такое durability SLI?

32. Как проверить durability через restore tests?

33. Как dependency availability влияет на end-to-end SLO?

34. Почему нельзя всем компонентам дать тот же SLO, что системе?

35. Что такое reliability budget allocation?

36. Почему dependency outage не стоит исключать из internal SLO?

37. Когда exclusion допустим в SLA?

38. Почему SLO должен иметь owner?

39. Что входит в error-budget policy?

40. Можно ли deploy reliability fix при exhausted budget?

41. Как canary deployment связан с SLO?

42. Как добавить deploy annotations в Grafana?

43. Почему raw `user_id` нельзя использовать metric label?

44. Как связать SLO alert с trace/log debugging?

45. Зачем recording rules для SLO?

46. Как тестировать Prometheus rules?

47. Как избежать смешивания prod и stage в SLI?

48. Как пересматривать SLO при росте продукта?

49. Как объяснить бизнесу разницу между 99.9 и 99.99%?

50. Как построить end-to-end SLO для checkout с API, Kafka, payment provider и database?

---

## Шпаргалка на 30 секунд

- `SLI` = измерение user outcome.

- `SLO` = target для SLI за time window.

- `SLA` = договорное обещание с последствиями.

- Event SLI: `good / valid`.

- Error budget: `1 - SLO`.

- Burn rate: `observed error rate / allowed error rate`.

- SLO измеряем ближе к user journey, не по CPU/Pod Ready.

- Availability, latency, correctness и freshness — разные SLO.

- Internal SLO обычно строже external SLA.

- Alert до breach через multi-window burn rate.

- SLO без owner, runbook и error-budget policy — декоративный dashboard.

---

## Что почитать дальше

1. [Google SRE Book — Service Level Objectives](https://sre.google/sre-book/service-level-objectives/) — базовая модель SLI, SLO и error budgets.

2. [Google SRE Workbook — Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/) — multi-window burn-rate alerting, precision, recall и detection time.

3. [Google SRE Book — Embracing Risk](https://sre.google/sre-book/embracing-risk/) — зачем reliability должна балансироваться с velocity и cost.

4. [OpenTelemetry — Observability Primer](https://opentelemetry.io/docs/concepts/observability-primer/) — связь telemetry, reliability, SLI и SLO.

5. [Prometheus — Alerting Rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/) — rule syntax, `for`, labels и annotations.

6. [Prometheus — Recording Rules](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/) — precomputed series для SLI/SLO queries.

7. [Prometheus — Histograms and Summaries](https://prometheus.io/docs/practices/histograms/) — buckets, quantiles и latency measurement.

8. [Grafana SLO Documentation](https://grafana.com/docs/grafana-cloud/alerting-and-irm/slo/) — dashboards, burn rate и error-budget monitoring.

9. [Grafana — Configure Burn-rate Notifications](https://grafana.com/docs/grafana-cloud/alerting-and-irm/slo/set-up/configure-burn-rate-notifications/) — fast/slow burn alerts.

10. [Spring Boot — Metrics](https://docs.spring.io/spring-boot/reference/actuator/metrics.html) — Micrometer integration и HTTP metrics.

11. [Micrometer Concepts](https://docs.micrometer.io/micrometer/reference/concepts.html) — counters, timers, distribution summaries и tags.

12. [Slok/sloth](https://github.com/slok/sloth) — open-source SLO generator для Prometheus rules.

13. [OpenSLO Specification](https://openslo.com/) — declarative SLO definitions и portability.

14. [The Art of SLOs](https://sre.google/resources/practices-and-processes/art-of-slos/) — workshop и organizational SLO practice.

---

## Недостающие смежные темы

- [[12_Observability_Production/Observability Master Map|Observability Master Map]] — SLO связывает telemetry с reliability и business impact.

- [[12_Observability_Production/Prometheus Grafana|Prometheus Grafana]] — PromQL, recording rules, dashboards и Alertmanager.

- [[12_Observability_Production/Logs Metrics Traces|Logs Metrics Traces]] — metrics обнаруживают budget burn, traces/logs помогают найти root cause.

- [[12_Observability_Production/OpenTelemetry|OpenTelemetry]] — instrumentation и delivery telemetry для SLI calculation.

- [[12_Observability_Production/Incident Response|Incident Response]] — fast burn должен запускать symptom-oriented incident workflow.

- [[12_Observability_Production/Production Debugging Master Map|Production Debugging Master Map]] — после SLO alert нужно локализовать failure layer.

- [[12_Observability_Production/Correlation ID Trace ID|Correlation ID Trace ID]] — переход от affected SLI к конкретным traces и logs.

- [[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]] — probes управляют lifecycle/routing, но не заменяют user SLO.

- Error Budget Policy — отдельная заметка нужна для release governance и reliability prioritization.

- Burn Rate Alerting — отдельный deep dive по multi-window PromQL и tuning.

- Synthetic Monitoring — black-box checks critical user journeys.

- Micrometer Metrics — custom domain counters, timers и histogram design.
