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

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Debugging|Kubernetes Debugging]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Deployment Service Ingress|Kubernetes Deployment Service Ingress]]"

  - "[[11_Docker_Kubernetes_DevOps/Linux Networking TLS|Linux Networking TLS]]"

  - "SLO SLA Error Budget"

  - "[[12_Observability_Production/Prometheus Grafana|Prometheus Grafana Alerting]]"

  - "[[11_Docker_Kubernetes_DevOps/CI CD for Java|CI CD for Java]]"

---

# Incident Response

## TL;DR

Incident Response — это управляемый процесс обнаружения, координации, стабилизации, восстановления и разбора инцидента. В backend/SRE контексте это не только security incidents, но и production outages: рост 5xx, latency spike, database saturation, Kafka lag, failed deployment, TLS expiry, memory leak, data corruption, partial regional outage.

На Senior-уровне важно не просто «починить быстрее», а уметь вести инцидент как систему: определить impact, назначить роли, открыть war room, зафиксировать timeline, ограничить blast radius, выбрать безопасную mitigation, коммуницировать статус, восстановить SLO и превратить incident в action items.

Главное правило: во время инцидента цель — не найти красивый root cause, а уменьшить customer impact. Root cause, blame-free analysis и архитектурные улучшения идут после стабилизации.

---

## Mental model

Представь пожар в дата-центре.

Incident Response — это не один герой с огнетушителем. Это пожарная процедура:

- кто принимает командование;

- кто тушит;

- кто проверяет соседние помещения;

- кто сообщает людям;

- кто ведёт журнал времени;

- кто решает, когда можно возвращаться внутрь;

- кто после пожара разбирает, почему сработала или не сработала сигнализация.

В production то же самое:

- Incident Commander управляет процессом;

- Tech Lead / Subject Matter Expert дебажит;

- Communications Lead пишет статус;

- Scribe фиксирует timeline;

- On-call engineer делает первичную triage;

- Service Owner принимает рискованные решения;

- Security/Compliance подключаются, если есть data leak или compromise.

Где метафора ломается:

- иногда «пожар» — это не падение сервиса, а silent data corruption;

- rollback может усилить проблему, если схема БД уже мигрировала;

- retry может увеличить нагрузку и сделать outage хуже;

- хороший dashboard может показать симптом, но не причину;

- root cause может быть не один: баг + weak alerting + risky deploy + missing runbook.

> [!warning] Senior-формулировка

> Incident response is not heroic debugging. It is a structured operating model for reducing impact, coordinating people, making reversible decisions under uncertainty, and learning from failure.

---

## Как это работает внутри

Упрощённый цикл production incident response:

```mermaid

flowchart TD

  A[Alert or user report] --> B[Triage]

  B --> C{Is this an incident?}

  C -->|No| D[Create ticket or monitor]

  C -->|Yes| E[Declare incident]

  E --> F[Assign roles]

  F --> G[Assess impact]

  G --> H[Mitigate]

  H --> I{Impact reduced?}

  I -->|No| J[Escalate and continue]

  J --> H

  I -->|Yes| K[Recover service]

  K --> L[Monitor stability]

  L --> M[Resolve incident]

  M --> N[Postmortem]

  N --> O[Action items]

  O --> P[Prevention and readiness]

```

> [!note] Версия и scope

> Заметка ориентирована на SRE/backend incident response в 2026 году: Kubernetes, Java/Spring Boot, Prometheus/Grafana, ELK/Loki, OpenTelemetry, CI/CD, cloud-managed databases, Kafka/Redis и GitOps. Для cybersecurity incident response актуальная NIST SP 800-61 Rev. 3 уже увязывает incident response с CSF 2.0: Govern, Identify, Protect, Detect, Respond, Recover. Для SRE-инцидентов остаётся практичной операционная модель: detect → declare → coordinate → mitigate → recover → learn.

---

## Incident vs alert vs bug

| Термин         | Что означает                                                               | Пример                                | Что делать                              |
| -------------- | -------------------------------------------------------------------------- | ------------------------------------- | --------------------------------------- |
| Alert          | Сигнал от monitoring/observability                                         | `5xx > 5% for 5m`                     | Triage                                  |
| Bug            | Дефект в продукте или коде                                                 | Неверная сортировка заказов           | Issue/backlog, если нет срочного impact |
| Incident       | Нарушение сервиса, безопасности или данных с реальным/потенциальным impact | Checkout недоступен 20% пользователей | Declare incident, coordinate response   |
| Problem        | Глубокая причина повторяющихся incidents                                   | Нет backpressure, плохие SLO alerts   | Postmortem action / architecture work   |
| Change failure | Инцидент из-за релиза/миграции/config change                               | Deployment привёл к 5xx               | Rollback/roll-forward, change review    |

> [!tip] Senior rule

> Не каждый alert — incident. Не каждый bug — incident. Incident начинается там, где есть customer/business/security impact или высокий риск его появления.

---

## Severity levels

Severity должна отражать impact, а не эмоции команды.

| Severity        | Impact                                                                  | Пример                              | Response                                 |
| --------------- | ----------------------------------------------------------------------- | ----------------------------------- | ---------------------------------------- |
| SEV1 / Critical | Массовый outage, data loss, security breach, revenue-critical flow down | Payment не работает глобально       | Immediate all-hands, exec/customer comms |
| SEV2 / High     | Значимый customer impact, degraded critical flow, partial outage        | Checkout падает у 20% пользователей | War room, service owners, fast updates   |
| SEV3 / Medium   | Limited impact, workaround exists, non-critical service degraded        | Отчёты генерируются медленно        | On-call + owning team                    |
| SEV4 / Low      | Minor degradation, no urgent user impact                                | Некритичный dashboard сломан        | Ticket, normal priority                  |

Пример severity decision tree:

```mermaid

flowchart TD

  A[Issue detected] --> B{User-facing impact?}

  B -->|No| C{Security/data risk?}

  B -->|Yes| D{Critical user journey affected?}

  D -->|Yes| E{Broad impact or revenue critical?}

  E -->|Yes| F[SEV1]

  E -->|No| G[SEV2]

  D -->|No| H[SEV3]

  C -->|Yes| I[Security incident severity process]

  C -->|No| J[SEV4 or ticket]

```

---

## Roles during incident

| Role                | Responsibility                                               | Anti-pattern                                   |
| ------------------- | ------------------------------------------------------------ | ---------------------------------------------- |
| Incident Commander  | Owns process, priorities, coordination, severity, escalation | Сам дебажит и теряет управление                |
| Tech Lead / SME     | Leads technical diagnosis and mitigation                     | Делает рискованные изменения без фиксации      |
| Communications Lead | Updates stakeholders/status page/support                     | Молчит до полного RCA                          |
| Scribe              | Timeline, decisions, commands, links                         | Timeline восстанавливают по памяти через 3 дня |
| On-call engineer    | First responder, triage, initial mitigation                  | Бесконечно копает один без escalation          |
| Service Owner       | Business/technical ownership, approves risky actions         | Не доступен во время critical incident         |
| Security Lead       | Needed for breach/credential/data incident                   | Подключается слишком поздно                    |

> [!warning] Senior-позиция

> Самая частая ошибка маленьких команд — один человек одновременно Incident Commander, debugger, communicator и scribe. На SEV1/SEV2 это почти гарантированно ухудшает response.

---

## Incident communication

Во время incident люди делятся на две группы:

- response team — чинит;

- stakeholders — должны понимать impact, ETA uncertainty, mitigation, customer messaging.

Хороший status update:

```text

Status: Investigating / Identified / Mitigating / Monitoring / Resolved

Severity: SEV2

Impact: около 18% checkout requests возвращают 5xx в EU region

Started: 2026-07-03 14:12 UTC

Current action: откатываем release orders-api 2.18.0 -> 2.17.4

Next update: через 15 минут или раньше при изменении статуса

```

Плохой status update:

```text

Мы разбираемся, скорее всего база или Kubernetes, скоро починим.

```

Почему плохо:

- нет impact;

- нет affected scope;

- нет action;

- нет следующего update;

- есть необоснованная уверенность.

---

## Incident states

```mermaid

stateDiagram-v2

  [*] --> Detected

  Detected --> Investigating

  Investigating --> Identified

  Identified --> Mitigating

  Mitigating --> Monitoring

  Monitoring --> Resolved

  Resolved --> Postmortem

  Postmortem --> ActionItems

  ActionItems --> [*]

  Investigating --> Escalated

  Escalated --> Investigating

  Mitigating --> Escalated

```

| State         | Что означает                                           | Выходной критерий            |
| ------------- | ------------------------------------------------------ | ---------------------------- |
| Detected      | Есть сигнал или report                                 | Решили, incident это или нет |
| Investigating | Impact подтверждён, причина неизвестна                 | Есть гипотеза или owner      |
| Identified    | Причина/триггер достаточно понятны                     | Выбрана mitigation           |
| Mitigating    | Выполняется rollback/fix/traffic shift/disable feature | Impact начал снижаться       |
| Monitoring    | Сервис стабилен после действий                         | SLO/SLI вернулись в норму    |
| Resolved      | Пользовательский impact закончился                     | Postmortem создан            |
| Postmortem    | Timeline/RCA/action items                              | Action items assigned        |

---

## Technical triage flow

```mermaid

flowchart TD

  A[Alert fired] --> B[Check SLI impact]

  B --> C{User impact real?}

  C -->|No| D[Alert noise or pre-incident]

  C -->|Yes| E[Scope impact]

  E --> F[Check recent changes]

  F --> G[Check golden signals]

  G --> H[Form hypotheses]

  H --> I[Choose safest mitigation]

  I --> J[Rollback / disable / scale / shed load]

  J --> K[Validate with metrics]

  K --> L[Monitor and communicate]

```

Golden signals:

| Signal     | Что смотреть                              | Примеры                                                   |
| ---------- | ----------------------------------------- | --------------------------------------------------------- |
| Latency    | p50/p95/p99, timeout rate                 | p99 вырос с 300ms до 8s                                   |
| Traffic    | RPS/QPS, queue depth, Kafka lag           | Внезапный пик traffic x5                                  |
| Errors     | 5xx, business errors, failed jobs         | `NullPointerException`, `SQLTransientConnectionException` |
| Saturation | CPU, memory, DB connections, thread pools | Hikari pool exhausted, CPU throttling                     |

---

## First 10 minutes checklist

1. Подтвердить impact через SLI/dashboard, а не только через один alert.

2. Объявить incident, если impact реальный или риск высокий.

3. Назначить Incident Commander и канал коммуникации.

4. Зафиксировать время старта и symptoms.

5. Проверить recent changes: deploys, config, feature flags, DB migrations, infra changes.

6. Определить affected scope: region, service, endpoint, tenant, customer segment.

7. Выбрать rollback/mitigation candidate.

8. Остановить risky automation, если она усиливает проблему.

9. Начать status updates.

10. Не делать необратимые действия без явного решения.

Команды:

```bash

# Kubernetes overview

kubectl get pods -A --sort-by=.metadata.creationTimestamp

kubectl get events -A --sort-by=.lastTimestamp | tail -100

kubectl get deploy,rs,pod,svc,ingress -n prod



# Recent rollout

kubectl rollout history deployment/orders-api -n prod

kubectl rollout status deployment/orders-api -n prod

kubectl describe deployment/orders-api -n prod



# Logs by app label

kubectl logs -n prod -l app=orders-api --since=30m --tail=200



# Pod failures

kubectl describe pod -n prod orders-api-abc123

kubectl logs -n prod orders-api-abc123 --previous



# Resource pressure

kubectl top pods -n prod

kubectl top nodes

```

---

## Mitigation strategies

| Strategy                  | Когда использовать                 | Риск                                                |
| ------------------------- | ---------------------------------- | --------------------------------------------------- |
| Rollback deployment       | Recent release likely caused issue | DB/schema compatibility может сломать rollback      |
| Roll forward hotfix       | Root cause clear and fix small     | Новый баг под давлением                             |
| Disable feature flag      | Feature isolated                   | Flag может не покрывать весь code path              |
| Scale out                 | Saturation, traffic spike          | Не поможет при DB bottleneck; может усилить DB load |
| Scale down traffic source | Bad producer/retry storm           | Может снизить функциональность                      |
| Rate limit                | Abuse/traffic spike                | Может задеть good users                             |
| Load shedding             | Сохранить core flow                | Нужно заранее иметь degraded mode                   |
| Failover region           | Region/AZ issue                    | Data consistency, DNS/cache delay                   |
| Read-only mode            | Writes broken, reads critical      | Business acceptance needed                          |
| Pause consumers           | Bad downstream/data corruption     | Lag grows, delayed processing                       |
| Kill bad jobs             | Batch/cron caused saturation       | Частичные данные/unfinished work                    |
| Rotate credentials        | Secret compromise                  | Risk of partial outage without overlap              |

> [!danger] Production rule

> Mitigation должна быть быстрой, проверяемой и по возможности обратимой. Во время SEV1 не надо делать refactoring, speculative tuning и масштабные migrations.

---

## Rollback decision

Rollback не всегда безопасен.

```mermaid

flowchart TD

  A[Recent deployment suspected] --> B{DB migration involved?}

  B -->|No| C{Config/API contract compatible?}

  B -->|Yes| D{Backward-compatible migration?}

  D -->|No| E[Rollback risky: consider roll forward or feature flag]

  D -->|Yes| C

  C -->|Yes| F[Rollback deployment]

  C -->|No| G[Use safer mitigation]

  F --> H[Validate metrics]

```

Проверки перед rollback:

```bash

kubectl rollout history deployment/orders-api -n prod

kubectl rollout undo deployment/orders-api -n prod --to-revision=17

kubectl rollout status deployment/orders-api -n prod --timeout=5m

```

Проверки после rollback:

```bash

kubectl get pods -n prod -l app=orders-api

kubectl logs -n prod -l app=orders-api --since=10m | grep -E 'ERROR|Exception|timeout'

curl -fsS https://api.example.com/actuator/health/readiness

```

---

## Debugging by layer

| Layer        | Typical symptoms                  | What to check                                      |
| ------------ | --------------------------------- | -------------------------------------------------- |
| Client/CDN   | Some users affected, cache issues | CDN status, DNS, cache rules, WAF                  |
| Ingress/LB   | 502/503/504, TLS errors           | Ingress controller logs, certs, upstream endpoints |
| Service      | No endpoints, wrong selector      | `kubectl get endpointslice`, labels                |
| Pod          | CrashLoopBackOff, NotReady        | `describe pod`, logs, probes                       |
| App          | 5xx, exceptions, latency          | logs, traces, thread dumps, metrics                |
| JVM          | OOMKilled, GC pauses, deadlocks   | heap, GC logs, `jcmd`, thread dump                 |
| DB           | slow queries, pool exhaustion     | connections, locks, query plans, replication lag   |
| Kafka        | consumer lag, rebalance storms    | lag, partitions, errors, offset commits            |
| External API | timeouts, 429/5xx                 | dependency dashboards, circuit breaker state       |
| Network/TLS  | handshake failures, DNS issues    | `curl -v`, `openssl`, `dig`, `tcpdump`             |

---

## Observability during incident

Минимальный production dashboard для incident:

```mermaid

flowchart LR

  A[SLI Dashboard] --> B[Service Dashboard]

  B --> C[Logs]

  B --> D[Traces]

  B --> E[Infra Metrics]

  C --> F[Correlation ID]

  D --> F

  E --> G[Node/Pod/DB/Kafka]

```

Что должно быть видно:

- request rate;

- error rate by endpoint/status;

- p95/p99 latency;

- saturation: CPU, memory, DB pool, thread pool;

- recent deployments/config changes;

- downstream dependency health;

- top exceptions;

- trace samples for failed requests;

- Kafka lag and DLQ rate;

- SLO burn rate.

> [!tip] Senior rule

> Good incident response starts before incident. If there is no SLI dashboard, no ownership, no runbook and no deploy history, the team debugs blindly.

---

## SLO and error budget during incident

SLO превращает incident response из «нам кажется всё плохо» в измеримый impact.

| Concept      | Meaning                    | Example                                                |
| ------------ | -------------------------- | ------------------------------------------------------ |
| SLI          | Что измеряем               | successful checkout requests / total checkout requests |
| SLO          | Цель                       | 99.9% successful checkout over 30 days                 |
| Error budget | Допустимый failure         | 0.1% failures per window                               |
| Burn rate    | Как быстро тратится budget | burn rate 10 = budget сгорит в 1/10 окна               |

Пример PromQL для HTTP 5xx ratio:

```promql

sum(rate(http_server_requests_seconds_count{status=~"5..", service="orders-api"}[5m]))

/

sum(rate(http_server_requests_seconds_count{service="orders-api"}[5m]))

```

Пример latency SLI:

```promql

histogram_quantile(

  0.99,

  sum(rate(http_server_requests_seconds_bucket{service="orders-api"}[5m])) by (le)

)

```

---

## Incident timeline

Timeline — это доказательная база postmortem.

Хороший timeline:

```text

14:12 UTC - Alert fired: checkout 5xx > 5% for 5m

14:14 UTC - On-call confirmed impact: EU checkout failing ~18%

14:16 UTC - SEV2 declared, incident channel opened

14:18 UTC - Recent deploy orders-api 2.18.0 identified

14:21 UTC - Hypothesis: new payment client timeout behavior

14:25 UTC - Rollback to 2.17.4 started

14:31 UTC - Error rate decreased from 18% to 3%

14:37 UTC - Error rate back to baseline

14:50 UTC - Monitoring stable for 15m

15:05 UTC - Incident resolved

```

Плохой timeline:

```text

Где-то после обеда начались ошибки. Потом мы откатили и стало лучше.

```

---

## Incident command room

Шаблон incident channel:

```text

#inc-2026-07-03-orders-checkout-sev2



Incident Commander: @alice

Tech Lead: @max

Comms: @nina

Scribe: @ivan

Severity: SEV2

Started: 2026-07-03 14:12 UTC

Affected service: orders-api / checkout

Status: Investigating

Dashboard: <link>

Runbook: <link>

Deploy history: <link>

Status page: <link>

```

Pinned message:

```text

Rules:

- One Incident Commander owns coordination.

- All actions with production impact are written here before execution.

- Scribe records timeline.

- No blame, no long root-cause debates during mitigation.

- Next stakeholder update every 15 minutes.

```

---

## Runbooks

Runbook — это инструкция для повторяемого response.

Минимальный runbook для сервиса:

```text

# orders-api runbook



## Ownership

Team: Orders Platform

On-call: <pager link>

Escalation: <manager/SME>



## Dashboards

- SLI dashboard

- JVM dashboard

- DB dashboard

- Kafka dashboard



## Common alerts

- High 5xx

- High latency

- Pod restart loop

- DB pool exhaustion

- Kafka consumer lag



## Safe mitigations

- Rollback deployment

- Disable feature: orders.new-pricing-engine=false

- Scale replicas 6 -> 12

- Pause consumer group orders-events-consumer



## Dangerous actions

- DB rollback after migration

- Purge Kafka topic

- Delete PVC

- Manual data repair without backup



## Validation

- checkout synthetic test

- error rate below 1%

- p99 latency below 800ms

- no growing Kafka lag

```

> [!warning] Senior point

> Runbook without validation criteria is incomplete. It must say not only what to do, but how to know it worked.

---

## Security incident vs reliability incident

| Area              | Reliability incident                        | Security incident                                       |
| ----------------- | ------------------------------------------- | ------------------------------------------------------- |
| Primary goal      | Restore service and reduce user impact      | Contain compromise and preserve evidence                |
| Speed vs evidence | Fast mitigation often first                 | Evidence preservation may change actions                |
| Communication     | Product/support/customer impact             | Legal/security/compliance/privacy involved              |
| Examples          | 5xx, latency, outage, data processing delay | Credential leak, unauthorized access, data exfiltration |
| Post-incident     | SRE postmortem                              | Security RCA, forensics, regulatory obligations         |

> [!danger] Important

> Если есть признаки compromise, credential leak, unauthorized access или data exfiltration, не действуй как при обычном outage. Нужны security lead, evidence preservation, access review, containment и possibly legal/privacy process.

---

## Cybersecurity IR lifecycle 2026

NIST SP 800-61 Rev. 3 теперь больше не ограничивается старой линейной моделью «Preparation → Detection/Analysis → Containment/Eradication/Recovery → Post-Incident Activity». Она связывает incident response с CSF 2.0 functions.

```mermaid
graph TD
  A["Cybersecurity Incident Response"]

  A --> B["Govern"]
  B --> B1["Policies"]
  B --> B2["Roles"]
  B --> B3["Risk management"]
  B --> B4["Legal obligations"]

  A --> C["Identify"]
  C --> C1["Assets"]
  C --> C2["Dependencies"]
  C --> C3["Critical services"]
  C --> C4["Data flows"]

  A --> D["Protect"]
  D --> D1["Access control"]
  D --> D2["Hardening"]
  D --> D3["Backups"]
  D --> D4["Training"]

  A --> E["Detect"]
  E --> E1["Monitoring"]
  E --> E2["Alerts"]
  E --> E3["Threat detection"]
  E --> E4["Log analysis"]

  A --> F["Respond"]
  F --> F1["Triage"]
  F --> F2["Containment"]
  F --> F3["Communication"]
  F --> F4["Investigation"]

  A --> G["Recover"]
  G --> G1["Restore services"]
  G --> G2["Validate integrity"]
  G --> G3["Lessons learned"]
  G --> G4["Improve controls"]
```

Для backend engineer это важно, потому что reliability incidents и security incidents часто пересекаются:

- leaked DB password → outage after forced rotation;

- suspicious traffic → WAF/rate limit → partial user impact;

- compromised token → audit logs + credential rotation + customer notification;

- ransomware/data corruption → backups, restore validation, forensic isolation.

---

## Java Spring incident checklist

| Symptom               | Check                                                                    |
| --------------------- | ------------------------------------------------------------------------ |
| 5xx spike             | Top exceptions, deployment diff, downstream failures                     |
| Latency spike         | DB latency, external API timeout, GC pause, thread pool saturation       |
| OOMKilled             | heap size vs container limit, memory leak, native memory, direct buffers |
| CrashLoopBackOff      | startup logs, config/secret, DB connection, probes                       |
| Readiness failing     | Actuator health groups, dependency checks, startup time                  |
| Hikari pool exhausted | slow queries, connection leak, pool size, DB max connections             |
| CPU throttling        | resource limits, JVM CPU awareness, hot loops, GC                        |
| Kafka lag             | consumer errors, rebalance, processing latency, downstream DB            |
| TLS failures          | truststore, certificate expiry, hostname verification, SNI               |
| Auth failures         | JWT keys, clock skew, JWKS endpoint, OIDC provider                       |

Useful commands:

```bash

# JVM process inside container

kubectl exec -n prod orders-api-abc123 -- jcmd 1 VM.flags

kubectl exec -n prod orders-api-abc123 -- jcmd 1 Thread.print

kubectl exec -n prod orders-api-abc123 -- jcmd 1 GC.heap_info



# Actuator

kubectl port-forward -n prod pod/orders-api-abc123 8080:8080

curl -s localhost:8080/actuator/health | jq

curl -s localhost:8080/actuator/metrics | jq

curl -s localhost:8080/actuator/prometheus | head

```

If the image is distroless:

```bash

kubectl debug -n prod -it pod/orders-api-abc123 --image=busybox:1.36 --target=orders-api

```

---

## Kubernetes incident checklist

```bash

# What changed?

kubectl rollout history deployment/orders-api -n prod

kubectl get events -n prod --sort-by=.lastTimestamp | tail -100



# Is deployment healthy?

kubectl get deploy orders-api -n prod -o wide

kubectl describe deploy orders-api -n prod

kubectl get rs -n prod -l app=orders-api

kubectl get pods -n prod -l app=orders-api -o wide



# Are pods ready?

kubectl describe pod -n prod orders-api-abc123

kubectl logs -n prod orders-api-abc123 --since=30m

kubectl logs -n prod orders-api-abc123 --previous



# Service routing

kubectl get svc orders-api -n prod -o yaml

kubectl get endpointslice -n prod -l kubernetes.io/service-name=orders-api



# Ingress

kubectl get ingress -n prod

kubectl describe ingress orders-api -n prod

kubectl logs -n ingress-nginx -l app.kubernetes.io/name=ingress-nginx --since=30m

```

---

## Database incident checklist

| Symptom               | Check                                           |
| --------------------- | ----------------------------------------------- |
| High latency          | slow query log, `pg_stat_activity`, query plans |
| Lock contention       | blocked queries, transaction age                |
| Connection exhaustion | Hikari metrics, DB max connections, leaks       |
| Replication lag       | replica delay, read-after-write assumptions     |
| Disk full             | WAL growth, temp files, index bloat             |
| Migration issue       | schema version, Flyway/Liquibase history        |

PostgreSQL examples:

```sql

-- Active queries

select pid, state, wait_event_type, wait_event, now() - query_start as age, query

from pg_stat_activity

where state <> 'idle'

order by age desc;



-- Blocking locks

select blocked.pid as blocked_pid,

       blocking.pid as blocking_pid,

       blocked.query as blocked_query,

       blocking.query as blocking_query

from pg_catalog.pg_locks blocked_locks

join pg_catalog.pg_stat_activity blocked on blocked.pid = blocked_locks.pid

join pg_catalog.pg_locks blocking_locks

  on blocking_locks.locktype = blocked_locks.locktype

 and blocking_locks.database is not distinct from blocked_locks.database

 and blocking_locks.relation is not distinct from blocked_locks.relation

 and blocking_locks.page is not distinct from blocked_locks.page

 and blocking_locks.tuple is not distinct from blocked_locks.tuple

 and blocking_locks.virtualxid is not distinct from blocked_locks.virtualxid

 and blocking_locks.transactionid is not distinct from blocked_locks.transactionid

 and blocking_locks.classid is not distinct from blocked_locks.classid

 and blocking_locks.objid is not distinct from blocked_locks.objid

 and blocking_locks.objsubid is not distinct from blocked_locks.objsubid

 and blocking_locks.pid != blocked_locks.pid

join pg_catalog.pg_stat_activity blocking on blocking.pid = blocking_locks.pid

where not blocked_locks.granted;

```

---

## Kafka incident checklist

| Symptom              | Check                                                 |
| -------------------- | ----------------------------------------------------- |
| Consumer lag growing | processing latency, downstream DB, consumer errors    |
| Rebalance storm      | consumer restarts, session timeout, max poll interval |
| Duplicate processing | idempotency keys, offset commit timing                |
| DLQ spike            | poison message, schema change, validation failure     |
| Producer errors      | broker availability, acks, timeout, record size       |

Commands:

```bash

kafka-consumer-groups.sh \

  --bootstrap-server kafka:9092 \

  --describe \

  --group orders-consumer



kafka-topics.sh \

  --bootstrap-server kafka:9092 \

  --describe \

  --topic orders.events

```

Mitigations:

- pause bad consumer;

- increase consumers only if partitions and downstream capacity allow;

- move poison messages to DLQ;

- disable producer feature;

- reduce batch size if downstream overloaded;

- do not reset offsets blindly.

---

## Production case

Симптом: после релиза `orders-api` начались массовые `504 Gateway Timeout` на checkout. Ingress показывал 504, Spring Boot logs почти не содержали ошибок. Business impact: около 25% checkout requests в EU region завершались timeout.

Initial alert:

```text

Alert: CheckoutLatencyHigh

Condition: p99 latency > 5s for 10m

Service: orders-api

Region: eu-west

Severity: SEV2

```

Timeline:

```text

10:05 UTC - Alert fired: checkout p99 > 5s

10:07 UTC - On-call confirmed 504 from ingress

10:09 UTC - SEV2 declared, incident channel opened

10:11 UTC - Recent deploy orders-api 2.18.0 found

10:14 UTC - Metrics show Hikari active connections at max=30

10:17 UTC - DB CPU normal, but many long-running application transactions

10:21 UTC - New release added external fraud API call inside DB transaction

10:26 UTC - Feature flag fraud.v2.enabled=false applied

10:31 UTC - Hikari pool recovered, 504 dropped from 25% to 2%

10:39 UTC - Error rate back to baseline

10:55 UTC - Monitoring stable, incident resolved

```

Architecture before incident:

```mermaid

sequenceDiagram

  participant Client

  participant Ingress

  participant Orders as orders-api

  participant DB as PostgreSQL

  participant Fraud as Fraud API

  Client->>Ingress: POST /checkout

  Ingress->>Orders: request

  Orders->>DB: begin transaction

  Orders->>DB: reserve inventory

  Orders->>Fraud: sync fraud check inside transaction

  Fraud-->>Orders: slow response / timeout

  Orders->>DB: hold connection while waiting

  Orders-->>Ingress: too late

  Ingress-->>Client: 504

```

Root cause:

- external HTTP call был добавлен внутрь `@Transactional` метода;

- при росте latency у Fraud API Hikari connections держались дольше;

- DB pool saturating вызвал cascading latency для checkout;

- Ingress timeout проявился как 504, хотя primary bottleneck был в application transaction design;

- alert был по latency, но не было отдельного alert на Hikari pool saturation.

Immediate mitigation:

```bash

kubectl set env deployment/orders-api -n prod FRAUD_V2_ENABLED=false

kubectl rollout status deployment/orders-api -n prod --timeout=5m

```

Validation:

```promql

hikaricp_connections_active{service="orders-api"}



rate(http_server_requests_seconds_count{service="orders-api", status=~"5.."}[5m])



histogram_quantile(

  0.99,

  sum(rate(http_server_requests_seconds_bucket{service="orders-api", uri="/checkout"}[5m])) by (le)

)

```

Permanent fixes:

1. Убрали external HTTP call из DB transaction.

2. Fraud check перевели в отдельный pre-transaction step с timeout и fallback.

3. Добавили circuit breaker и bulkhead для Fraud API.

4. Добавили Hikari pool saturation alert.

5. Добавили ArchUnit/checkstyle rule на запрет некоторых client calls из transactional package.

6. Обновили runbook: `504 at ingress` не всегда означает Ingress issue.

7. Добавили load test case: downstream latency spike.

Corrected flow:

```mermaid

sequenceDiagram

  participant Client

  participant Orders as orders-api

  participant Fraud as Fraud API

  participant DB as PostgreSQL

  Client->>Orders: POST /checkout

  Orders->>Fraud: fraud check with timeout/bulkhead

  alt Fraud slow

    Orders->>Orders: fallback/degraded decision

  end

  Orders->>DB: short transaction

  Orders->>DB: reserve inventory + create order

  Orders-->>Client: response

```

---

## Что упускают на Middle, но обязаны знать на Senior

1. Incident response — это coordination problem, а не только debugging problem. Если нет ролей, timeline и communication, команда теряет время даже при сильных инженерах.

2. Во время incident сначала уменьшают impact, потом доказывают root cause. Глубокий RCA до mitigation часто продлевает outage.

3. Severity определяется customer/business/security impact, а не количеством красных графиков.

4. Rollback не всегда безопасен. DB migrations, API contracts, async events и data shape могут сделать rollback опаснее roll-forward.

5. Alert должен быть actionable и preferably symptom-based. CPU alert сам по себе слабее, чем SLO burn / user-facing error rate.

6. Retry storms, thundering herd, cache stampede и queue backlog могут быть не причиной, а amplifier-ом incident.

7. Postmortem без action items и owners — театр. Action item должен быть конкретным, назначенным и проверяемым.

8. Blameless не означает accountability-free. Людей не обвиняют, но system/process gaps фиксируют жёстко.

9. Security incident требует другой режим: evidence, containment, access review, legal/privacy, forensic integrity.

10. Хорошая команда измеряет не только MTTR, но и detection quality, alert noise, recurrence rate, postmortem action completion.

---

## Типичные ошибки и антипаттерны

### 1. Не объявлять incident, пока «не уверены»

Плохо:

```text

Давайте ещё 40 минут посмотрим, может само пройдёт.

```

Почему ломается: нет ролей, нет escalation, нет stakeholder communication, нет timeline.

Лучше:

```text

Customer impact confirmed. Declaring SEV2. We can downgrade later if impact is smaller.

```

---

### 2. Искать root cause до mitigation

Плохо:

```text

Rollback не делаем, пока точно не поймём, какая строка кода виновата.

```

Лучше:

```text

Recent deployment strongly correlates with impact. Rollback is safe because DB migration is backward-compatible. RCA after stabilization.

```

---

### 3. Несколько человек одновременно меняют production

Плохо:

```text

Один откатывает deployment, второй меняет HPA, третий руками правит ConfigMap.

```

Почему ломается: невозможно понять, что помогло или ухудшило.

Лучше:

```text

All production-impacting actions go through Incident Commander and are written to incident channel before execution.

```

---

### 4. Считать 504 проблемой Ingress

Плохо:

```text

504 значит nginx сломался.

```

На практике 504 часто означает:

- upstream app не ответил вовремя;

- DB pool exhausted;

- downstream timeout;

- thread pool saturated;

- GC pause;

- network/TLS issue.

---

### 5. Масштабировать blindly

Плохо:

```bash

kubectl scale deployment/orders-api -n prod --replicas=100

```

Почему ломается: если bottleneck в DB, ты увеличишь connection pressure и ускоришь outage.

Лучше:

- проверить saturation layer;

- scale только если bottleneck действительно app CPU/threads;

- учитывать downstream capacity.

---

### 6. Reset Kafka offsets без понимания

Плохо:

```bash

kafka-consumer-groups.sh --reset-offsets --to-latest --execute

```

Почему ломается: можно потерять обработку бизнес-событий.

Лучше:

- остановить consumer;

- оценить lag и poison messages;

- сохранить offset state;

- решить replay/skip на уровне business impact;

- документировать решение.

---

### 7. Удалять Pod и считать это RCA

Плохо:

```bash

kubectl delete pod orders-api-abc123 -n prod

```

`Pod restarted and issue disappeared` — это mitigation, не root cause.

Нужно сохранить:

```bash

kubectl describe pod orders-api-abc123 -n prod > pod-describe.txt

kubectl logs orders-api-abc123 -n prod --previous > previous.log

kubectl get events -n prod --sort-by=.lastTimestamp > events.txt

```

---

### 8. Писать postmortem с blame

Плохо:

```text

Developer forgot to test timeout.

```

Лучше:

```text

The release process did not include a load test scenario where the Fraud API latency increased. The code review checklist did not highlight external calls inside database transactions.

```

---

## Практика руками

1. В kind/minikube задеплой Spring Boot demo с readiness/liveness probes. Сломай readiness endpoint и проверь, как Service перестаёт направлять traffic на Pod.

2. Сделай Deployment с плохим image tag и отработай `kubectl rollout status`, `describe`, `events`, `rollout undo`.

3. Создай latency incident: добавь sleep в endpoint, настрой Ingress/proxy timeout, поймай 504 и докажи, что причина не в Ingress.

4. Подними PostgreSQL и Hikari pool demo. Сделай connection leak и найди его через metrics/logs/thread dump.

5. Сымитируй Kafka consumer lag: замедли consumer, посмотри lag, затем проверь, когда scale-out помогает, а когда нет.

6. Напиши incident timeline по тренировочному outage. Не больше 15 строк, но с точными timestamp, action и impact.

7. Напиши postmortem по шаблону: impact, timeline, root cause, contributing factors, what went well, what went poorly, action items.

8. Сделай SLO alert на 5xx ratio и burn rate для demo-service.

9. Проведи tabletop exercise: expired TLS certificate, DB failover, bad deployment, leaked secret.

10. Создай runbook для одного сервиса из своего pet-project: dashboards, alerts, safe mitigations, dangerous actions, validation.

---

## Postmortem template

```markdown

# Postmortem: <incident title>



## Summary

Кратко: что произошло, когда, какой impact, как восстановили.



## Severity

SEV: <SEV1/SEV2/SEV3>

Started: <UTC time>

Resolved: <UTC time>

Duration: <duration>



## Impact

- Affected users:

- Affected regions:

- Affected endpoints/features:

- Business impact:

- SLO/error budget impact:



## Timeline

- 10:05 Alert fired

- 10:07 Impact confirmed

- 10:09 Incident declared



## Root cause

Что технически вызвало incident.



## Contributing factors

- Missing alert

- Risky deployment pattern

- Weak timeout policy

- No load test for downstream slowness



## What went well

- Fast rollback

- Clear ownership

- Useful dashboard



## What went poorly

- No runbook

- Slow escalation

- Missing trace correlation



## Where we got lucky

- Only one region affected

- Feature flag existed



## Action items
| Action | Owner | Due date | Priority | Verification |
|---|---|---|---|---|
| Add Hikari saturation alert | @max | 2026-07-10 | P0 | Alert fires in staging test |

```

---

## Action items quality

Плохой action item:

```text

Improve monitoring.

```

Хороший action item:

```text

Add Prometheus alert for Hikari pool saturation: active_connections / max_connections > 0.9 for 5m on orders-api. Owner: @max. Due: 2026-07-10. Verification: staging load test triggers alert and links to runbook.

```

| Criterion   | Good action item                   |
| ----------- | ---------------------------------- |
| Specific    | Что именно сделать                 |
| Owned       | Один owner                         |
| Dated       | Есть срок                          |
| Prioritized | P0/P1/P2                           |
| Verifiable  | Как доказать, что сделано          |
| Linked      | Есть ссылка на incident/postmortem |

---

## Incident metrics

| Metric                 | Meaning                          | Caveat                                |
| ---------------------- | -------------------------------- | ------------------------------------- |
| MTTD                   | Mean Time To Detect              | Может улучшаться за счёт noisy alerts |
| MTTA                   | Mean Time To Acknowledge         | Не показывает качество response       |
| MTTR                   | Mean Time To Resolve/Recover     | Может мотивировать на quick hacks     |
| Change failure rate    | Доля релизов с incidents         | Нужна честная классификация           |
| Alert precision        | Сколько alerts actionable        | Нужны false positive tracking         |
| Recurrence rate        | Повторяются ли incident patterns | Показывает качество postmortems       |
| Action item completion | Закрываются ли улучшения         | Важно проверять effectiveness         |
| Error budget burned    | Реальный SLO impact              | Лучше для reliability decisions       |

> [!warning] Senior point

> MTTR полезен, но опасен как единственная метрика. Команда может «улучшать MTTR», закрывая incidents раньше времени или избегая сложных root-cause fixes.

---

## Senior answer (30-60 секунд на собесе)

Incident Response — это структурированный процесс управления production-инцидентом: быстро подтвердить impact, объявить incident, назначить роли, стабилизировать систему, коммуницировать статус, восстановить SLO и затем провести blameless postmortem с конкретными action items.

На практике я начинаю с user-facing SLI: error rate, latency, availability, бизнес-метрики. Потом проверяю scope, recent changes, golden signals и saturation. Во время SEV2/SEV1 отделяю coordination от debugging: Incident Commander управляет процессом, Tech Lead ищет mitigation, Comms пишет updates, Scribe ведёт timeline.

Главная цель во время инцидента — уменьшить impact безопасным и желательно обратимым действием: rollback, feature flag, rate limit, load shedding, failover, scaling или disabling bad producer. Root cause и long-term fixes идут после стабилизации через postmortem. Хороший incident process строится заранее: SLO alerts, dashboards, runbooks, ownership, escalation, deploy history, logs/traces/metrics correlation и регулярные drills.

---

## Interview questions

1. Что такое incident response?

2. Чем incident отличается от alert и bug?

3. Как определить severity?

4. Какие роли нужны во время SEV1/SEV2?

5. Что ты делаешь в первые 10 минут incident?

6. Почему root cause не всегда ищут до mitigation?

7. Когда rollback опасен?

8. Что такое blameless postmortem?

9. Какие метрики incident response ты бы отслеживал?

10. Как SLO и error budget помогают incident response?

11. Как отличить Ingress 504 от application timeout?

12. Что делать при Kafka consumer lag incident?

13. Как вести incident timeline?

14. Что должно быть в runbook?

15. Чем security incident отличается от reliability incident?

---

## 50 follow-up questions

1. Что должно произойти, чтобы объявить incident?

2. Можно ли объявить incident без точного root cause?

3. Почему лучше объявить и потом downgrade, чем ждать?

4. Кто такой Incident Commander?

5. Почему Incident Commander не должен глубоко дебажить?

6. Что делает Communications Lead?

7. Что делает Scribe?

8. Как часто давать stakeholder updates?

9. Что писать, если ETA неизвестен?

10. Почему ложный ETA опасен?

11. Как выбрать severity?

12. Почему severity должна зависеть от impact?

13. Чем SEV1 отличается от SEV2?

14. Когда подключать executives?

15. Когда подключать legal/security?

16. Что такое SLI?

17. Что такое SLO?

18. Что такое error budget?

19. Что такое burn rate?

20. Почему symptom-based alert лучше cause-based alert?

21. Какие golden signals ты смотришь первыми?

22. Как найти recent changes?

23. Какие changes кроме deploy могут вызвать incident?

24. Почему rollback может быть unsafe?

25. Что такое roll-forward?

26. Когда feature flag лучше rollback?

27. Когда scaling worsens incident?

28. Что такое retry storm?

29. Что такое thundering herd?

30. Что такое load shedding?

31. Что такое graceful degradation?

32. Что такое read-only mode?

33. Что делать при DB connection pool exhaustion?

34. Что делать при slow queries?

35. Что делать при Kafka lag?

36. Почему reset offsets опасен?

37. Что делать при OOMKilled?

38. Что делать при CrashLoopBackOff?

39. Как использовать traces во время incident?

40. Зачем нужен correlation ID?

41. Как logs связать с traces?

42. Что должно быть в runbook?

43. Как проверить, что mitigation сработала?

44. Когда incident можно закрывать?

45. Что такое postmortem?

46. Что такое contributing factor?

47. Почему «human error» — плохой root cause?

48. Как писать хороший action item?

49. Как измерять качество incident response?

50. Как построить incident response process для маленькой команды?

---

## Шпаргалка на 30 секунд

- Incident = confirmed or high-risk customer/business/security impact.

- First goal = reduce impact, not prove perfect root cause.

- Declare early, downgrade later if needed.

- Roles: Incident Commander, Tech Lead, Comms, Scribe, SMEs.

- Triage: SLI impact → scope → recent changes → golden signals → mitigation.

- Safe mitigations: rollback, feature flag, rate limit, load shedding, scale, failover.

- Rollback can be dangerous after DB/schema/event contract changes.

- Timeline is mandatory; actions must be written before/when executed.

- Postmortem must be blameless, specific and action-oriented.

- Security incident requires containment/evidence/legal/privacy, not ordinary outage flow.

---

## Что почитать дальше

1. [NIST SP 800-61 Rev. 3 — Incident Response Recommendations and Considerations](https://csrc.nist.gov/pubs/sp/800/61/r3/final) — актуальная версия NIST по incident response как части CSF 2.0 risk management.

2. [NIST SP 800-61 Rev. 2 — Computer Security Incident Handling Guide](https://csrc.nist.gov/pubs/sp/800/61/r2/final) — старая, но всё ещё полезная классическая lifecycle-модель: preparation, detection/analysis, containment/eradication/recovery, post-incident.

3. [Google SRE — Incident Management Guide](https://sre.google/resources/practices-and-processes/incident-management-guide/) — практический guide по SRE incident management: alerts, roles, communication, process.

4. [Google SRE Workbook — Incident Response](https://sre.google/workbook/incident-response/) — глава с примерами incident response и checklist-подходом.

5. [Google SRE Workbook — Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/) — как строить alerts вокруг SLO/error budget, а не вокруг шума.

6. [Atlassian — Blameless postmortems](https://www.atlassian.com/incident-management/postmortem/blameless) — хороший материал по culture/process postmortem без обвинений.

7. [Atlassian — Incident postmortems](https://www.atlassian.com/incident-management/handbook/postmortems) — пример структуры postmortem и практики разбора.

8. [Grafana SLO documentation](https://grafana.com/docs/grafana-cloud/alerting-and-irm/slo/introduction/) — SLI/SLO/error budget/burn rate в Grafana.

9. [Kubernetes Docs — Debug Running Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/) — официальные команды для Kubernetes debugging.

10. [Kubernetes Docs — Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/) — CrashLoopBackOff, probes, Pod phases и container states.

11. [OpenTelemetry Docs — Concepts](https://opentelemetry.io/docs/concepts/) — traces, metrics, logs, context propagation.

12. [Prometheus Docs — Alerting rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/) — alerting rules и annotations.

---

## Недостающие смежные темы

- SLO SLA Error Budget — отдельная заметка нужна для SLI/SLO/error budget/burn-rate alerts.

- [[12_Observability_Production/Prometheus Grafana|Prometheus Grafana Alerting]] — alert rules, routing, silences, Alertmanager, noise reduction.

- Runbooks Playbooks — как писать operational playbooks под сервисы.

- Postmortem RCA — blameless RCA, contributing factors, action items.

- [[11_Docker_Kubernetes_DevOps/Kubernetes Debugging|Kubernetes Debugging]] — практический debugging Pods, Services, Ingress, DNS, events.

- [[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]] — readiness/liveness/startup как частая причина incidents.

- [[12_Observability_Production/ELK Loki|ELK Loki]] — logs во время incident, labels/cardinality, query patterns.

- [[12_Observability_Production/Correlation ID Trace ID|Correlation ID Trace ID]] — связывание logs/traces/requests во время outages.

- [[11_Docker_Kubernetes_DevOps/Linux Networking TLS|Linux Networking TLS]] — DNS/TCP/TLS debugging, certificate expiry, truststore issues.

- Kafka Production Incidents — consumer lag, DLQ, poison messages, rebalance storm.

- Database Production Incidents — locks, slow queries, pool exhaustion, failover.

- Feature Flags — safe disable, kill switch, progressive rollout.

- [[11_Docker_Kubernetes_DevOps/CI CD for Java|CI CD for Java]] — rollback, canary, change failure rate, deploy audit.
