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

  - "[[12_Observability_Production/Incident Response|Incident Response]]"

  - "[[12_Observability_Production/Observability Master Map|Observability Master Map]]"

  - "[[12_Observability_Production/Logs Metrics Traces|Logs Metrics Traces]]"

  - "[[12_Observability_Production/Correlation ID Trace ID|Correlation ID Trace ID]]"

  - "[[12_Observability_Production/OpenTelemetry|OpenTelemetry]]"

  - "[[12_Observability_Production/Jaeger Tempo|Jaeger Tempo]]"

  - "[[12_Observability_Production/ELK Loki|ELK Loki]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Master Map|Kubernetes Master Map]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Debugging|Kubernetes Debugging]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Deployment Service Ingress|Kubernetes Deployment Service Ingress]]"

  - "[[11_Docker_Kubernetes_DevOps/Linux Networking TLS|Linux Networking TLS]]"

  - "JVM Performance Debug"

  - "[[08_Integration_Kafka_Redis/Kafka Master Map|Kafka Master Map]]"

  - "Redis Master Map"

  - "[[07_Databases/Database Master Map|Database Master Map]]"

  - "Spring Boot Actuator"

---

# Production Debugging Master Map

## TL;DR

Production debugging — это не «зайти в Pod и посмотреть, что там». Это disciplined process: сначала определить user-visible symptom, blast radius, severity и timeline, затем собрать evidence из logs/metrics/traces/events/config/deployments, построить гипотезы, быстро mitigatе impact и только потом искать root cause.

Senior-подход: не начинать с random commands. Сначала ответить на вопросы: **что сломалось, у кого, когда началось, что изменилось, насколько широко, какой SLO горит, можно ли откатить, есть ли безопасная mitigation**.

Главная production-формула:

```text

Symptom → Scope → Timeline → Recent changes → Evidence → Hypothesis → Mitigation → Validation → Root cause → Prevention

```

Production debugging отличается от локального debugging тем, что нельзя ломать систему ещё сильнее. Ты работаешь под constraints: traffic идёт прямо сейчас, данные должны остаться консистентными, observability неполная, доступы ограничены, а любой `kubectl exec`, `SELECT *`, heap dump или restart может усилить outage.

---

## Mental model

Представь, что production-система — это аэропорт.

Logs — это записи диспетчеров: что произошло, кто что сказал, какой рейс задержался, какой gate закрылся.

Metrics — это приборная панель аэропорта: сколько рейсов в час, очередь на досмотр, процент задержек, нагрузка на терминалы.

Traces — это маршрут конкретного пассажира: вход, регистрация, багаж, контроль, посадка, задержка на конкретном этапе.

Kubernetes events — это журнал инфраструктуры: контейнер убит, Pod пересоздан, image не скачался, probe failed, node under pressure.

Deployment history — это список изменений: кто поменял расписание, открыл новый терминал, заменил систему регистрации.

Senior не бегает по аэропорту случайно. Он сначала смотрит, страдают ли пассажиры, какой терминал, когда началось, что меняли, какие системы показывают degraded state, потом выбирает минимальное действие для восстановления потока.

Где метафора ломается как реальный production:

- симптомы часто видны раньше причин;

- logs могут отсутствовать или быть sampled;

- metrics могут иметь плохую cardinality или incorrect labels;

- traces могут быть sampled и не показать конкретный failing request;

- Kubernetes может перезаписать важные события после restart-loop;

- service может быть `Ready`, но бизнес-функция всё равно сломана;

- rollback может быть опаснее forward-fix, если есть DB migration или schema drift;

- root cause может быть не в коде, а в dependency, DNS, TLS, quota, config, clock skew или connection pool.

> [!warning] Senior-формулировка

> Production debugging is evidence-driven incident work under risk. The goal is not to prove your first guess, but to reduce user impact safely while preserving enough evidence for root-cause analysis.

---

## Master mindmap

```mermaid
mindmap
  root((Production Debugging))
    Entry point
      Alert
      User report
      Synthetic check
      SLO burn
      Dashboard anomaly
      Deployment failure

    First questions
      What is broken
      Who is affected
      When started
      What changed
      How severe
      Can we mitigate

    Evidence
      Logs
      Metrics
      Traces
      Kubernetes events
      Deployment history
      Config changes
      Feature flags
      DB state
      Queue state

    Signals
      Golden signals
        Latency
        Traffic
        Errors
        Saturation
      RED
        Rate
        Errors
        Duration
      USE
        Utilization
        Saturation
        Errors

    Debug areas
      Application
      JVM
      Kubernetes
      Linux networking
      Database
      Messaging
      Cache
      External dependencies
      Security TLS Auth

    Mitigation
      Rollback
      Scale up
      Disable feature flag
      Drain traffic
      Rate limit
      Load shedding
      Circuit breaker
      Read-only mode
      Queue pause

    Root cause
      Code bug
      Config bug
      Bad deployment
      Resource exhaustion
      Dependency outage
      Data issue
      Network TLS DNS
      Capacity limit
      Human process failure

    Prevention
      Tests
      Alerts
      Runbooks
      Dashboards
      SLOs
      Guardrails
      Postmortem actions
```

---

## Debugging loop

Production debugging is a loop, not a list of commands.

```mermaid

flowchart TD

  A[Alert or user report] --> B[Classify symptom]

  B --> C[Define scope and severity]

  C --> D[Build timeline]

  D --> E[Check recent changes]

  E --> F[Collect evidence]

  F --> G[Create hypotheses]

  G --> H{Safe mitigation exists?}

  H -->|yes| I[Mitigate impact]

  H -->|no| J[Continue investigation]

  I --> K[Validate recovery]

  J --> L[Test hypothesis with smallest safe action]

  L --> M{Hypothesis confirmed?}

  M -->|yes| I

  M -->|no| G

  K --> N[Root cause analysis]

  N --> O[Prevention and runbook update]

```

Senior behavior:

- фиксировать timeline;

- не менять много переменных одновременно;

- сохранять evidence до restart/rollback;

- разделять mitigation и root cause;

- проверять, что user-visible symptom восстановился;

- писать follow-up actions не как «быть внимательнее», а как concrete engineering changes.

---

## Первые 10 минут incident debugging

| Минута | Действие                  | Цель                                                       |
| -----: | ------------------------- | ---------------------------------------------------------- |
|    0–1 | Подтвердить alert/symptom | Понять, это реальный incident или false positive           |
|    1–2 | Определить impact         | Кто страдает, какой endpoint, какой регион, какой tenant   |
|    2–3 | Назначить роли            | Incident commander, operator, communicator, scribe         |
|    3–5 | Проверить recent changes  | Deployments, config, flags, migrations, infra changes      |
|    5–7 | Смотреть golden signals   | Latency, traffic, errors, saturation                       |
|    7–9 | Найти narrow scope        | Один service, dependency, DB, queue, node, zone            |
|   9–10 | Выбрать mitigation        | Rollback, disable flag, scale, drain, rate limit, failover |

> [!tip] Главное правило

> На incident call первая задача — восстановить сервис, а не красиво найти root cause. Root cause без mitigation не помогает пользователям прямо сейчас.

---

## Symptom taxonomy

| Симптом                   | Первые гипотезы                                           | Где смотреть                                         |
| ------------------------- | --------------------------------------------------------- | ---------------------------------------------------- |
| 5xx spike                 | exception, dependency failure, bad deploy, DB issue       | logs, traces, error rate, deployment timeline        |
| Latency spike             | slow DB, queueing, CPU throttling, downstream timeout     | p95/p99, traces, DB metrics, CPU, thread pools       |
| Traffic drop              | ingress, DNS, load balancer, routing, client issue        | ingress metrics, access logs, DNS, external monitors |
| Error only for one tenant | data issue, feature flag, tenant config, quota            | tenant logs, DB rows, config, auth scopes            |
| CrashLoopBackOff          | startup error, config missing, OOM, bad image             | pod logs previous, describe pod, events, last state  |
| OOMKilled                 | memory leak, wrong heap limits, native memory, spike      | pod status, JVM metrics, heap dump, RSS, limits      |
| High CPU                  | hot loop, GC, serialization, compression, regex, crypto   | CPU metrics, profiler, thread dump, flamegraph       |
| DB connection exhaustion  | leak, long transactions, pool too small, DB down          | Hikari metrics, DB sessions, traces, thread dump     |
| Kafka consumer lag        | slow consumer, rebalance, poison message, partition skew  | consumer lag, logs, partition metrics, DLQ           |
| TLS handshake failure     | expired cert, wrong SNI, truststore, mTLS mismatch        | openssl, curl, Java SSL debug, cert chain            |
| DNS failure               | CoreDNS, search domain, ndots, network policy             | nslookup/dig, CoreDNS logs, NetworkPolicy            |
| Only one Pod bad          | node issue, bad config, warmup, local cache, stuck thread | pod/node metrics, logs, exec/debug, events           |
| Only new version bad      | regression, migration, config, dependency contract        | rollout history, canary metrics, diff, traces        |

---

## Evidence map

```mermaid

flowchart LR

  A[Symptom] --> B[Logs]

  A --> C[Metrics]

  A --> D[Traces]

  A --> E[Kubernetes Events]

  A --> F[Deployment History]

  A --> G[Config and Feature Flags]

  A --> H[Database State]

  A --> I[Queue State]

  A --> J[External Dependencies]



  B --> K[What exactly happened]

  C --> L[How big and when]

  D --> M[Where request spent time]

  E --> N[What platform did]

  F --> O[What changed]

  G --> P[What behavior switched]

  H --> Q[What data/locks failed]

  I --> R[What async backlog exists]

  J --> S[What dependency degraded]

```

| Evidence           | Good for                                     | Bad for                                         |
| ------------------ | -------------------------------------------- | ----------------------------------------------- |
| Logs               | Exact errors, stack traces, business context | Trends, high-level health, sampled/rotated data |
| Metrics            | Trend, severity, saturation, SLO burn        | Exact request story, payload-specific bug       |
| Traces             | Cross-service latency and dependency path    | Unsampled rare errors, missing instrumentation  |
| Kubernetes events  | Scheduling, probes, pulls, restarts, OOM     | Application root cause details                  |
| Deployment history | Change correlation                           | Proving causation alone                         |
| Config diff        | Config regressions                           | Runtime state if app did not reload             |
| DB metrics         | locks, slow queries, connections             | Business semantics without queries/logs         |
| Queue metrics      | backlog, lag, throughput                     | Exact poison payload unless logged/stored       |

---

## Golden signals, RED and USE

### Golden signals

| Signal     | Question                | Example metrics                              |
| ---------- | ----------------------- | -------------------------------------------- |
| Latency    | How slow is it?         | p50/p95/p99 HTTP duration, DB query duration |
| Traffic    | How much demand?        | RPS, QPS, events/sec, messages/sec           |
| Errors     | How much is failing?    | 5xx rate, exception count, failed jobs       |
| Saturation | How full are resources? | CPU, memory, threads, queues, DB pool        |

### RED for services

```text

Rate     = number of requests per second

Errors   = number or percentage of failed requests

Duration = latency distribution

```

### USE for resources

```text

Utilization = how busy the resource is

Saturation  = how much work is queued

Errors      = resource-level errors

```

> [!note] Senior nuance

> Alert on user-visible symptoms first. Cause-based alerts are useful for diagnosis, but paging should usually be based on SLO burn, error rate, latency or availability impact.

---

## Production debugging flow by layer

```mermaid

flowchart TD

  A[User-visible symptom] --> B{Is it global?}

  B -->|global| C[Check edge/ingress/DNS/LB]

  B -->|partial| D[Check affected route/tenant/pod/version]

  C --> E[Service metrics]

  D --> E

  E --> F{Recent deploy/config?}

  F -->|yes| G[Compare old vs new version]

  F -->|no| H[Check dependencies/resources]

  G --> I[Rollback or feature flag off]

  H --> J{Saturation?}

  J -->|CPU/memory/threads/pool| K[Scale/tune/restart after evidence]

  J -->|DB/queue/cache| L[Dependency-specific debug]

  J -->|no| M[Trace failing request]

  K --> N[Validate SLO recovery]

  L --> N

  M --> N

```

---

## Kubernetes debugging checklist

### Pod health

```bash

kubectl get pods -n prod -o wide

kubectl describe pod <pod> -n prod

kubectl logs <pod> -n prod --since=30m

kubectl logs <pod> -n prod --previous

kubectl get events -n prod --sort-by=.lastTimestamp

```

What to check:

- `STATUS`: `Running`, `Pending`, `CrashLoopBackOff`, `ImagePullBackOff`, `Terminating`;

- `READY`: readiness failures can remove Pod from Service traffic;

- `RESTARTS`: increasing restarts often mean crash, OOM or liveness killing;

- `Last State`: `OOMKilled`, exit code, reason;

- `Events`: probe failures, failed scheduling, image pull, volume mount;

- Node placement: one bad node vs whole deployment.

### Deployment and rollout

```bash

kubectl rollout status deployment/<name> -n prod

kubectl rollout history deployment/<name> -n prod

kubectl describe deployment <name> -n prod

kubectl get rs -n prod -l app=<app>

kubectl diff -f deployment.yaml

```

Questions:

- Did a new ReplicaSet appear?

- Is rollout stuck because readiness fails?

- Are old and new versions both receiving traffic?

- Did `maxUnavailable` reduce capacity too much?

- Did a ConfigMap/Secret change without Pod template change?

### Service and EndpointSlice

```bash

kubectl get svc <svc> -n prod

kubectl get endpoints <svc> -n prod

kubectl get endpointslice -n prod -l kubernetes.io/service-name=<svc>

kubectl describe svc <svc> -n prod

```

Questions:

- Does Service selector match Pod labels?

- Are endpoints present?

- Are only Ready Pods included?

- Is `targetPort` correct?

- Is traffic routed to old Pods, new Pods or none?

### Ingress

```bash

kubectl get ingress -n prod

kubectl describe ingress <ingress> -n prod

kubectl logs -n ingress-nginx deploy/ingress-nginx-controller --since=30m

curl -vk https://example.com/api/health

```

Questions:

- Is there an Ingress controller?

- Are host/path rules correct?

- Does TLS certificate match host?

- Is backend service healthy?

- Are 404/502/503 generated by ingress or app?

### Ephemeral debugging

```bash

kubectl debug -it <pod> -n prod --image=nicolaka/netshoot --target=<container>

kubectl debug node/<node> -it --image=nicolaka/netshoot

```

Use when:

- app image is distroless/scratch;

- container lacks shell/curl/dig/tcpdump;

- `kubectl exec` is insufficient;

- you need network namespace debugging.

> [!danger] Production caution

> `kubectl debug`, `exec`, `tcpdump`, heap dump and thread dump can expose secrets, PII and tokens. Use least privilege, audit, time-boxing and approved runbooks.

---

## Java/Spring Boot debugging checklist

### Actuator endpoints

Common production endpoints:

```text

/actuator/health

/actuator/health/liveness

/actuator/health/readiness

/actuator/prometheus

/actuator/metrics

/actuator/loggers

/actuator/threaddump

/actuator/heapdump

```

> [!warning] Security rule

> Do not expose sensitive Actuator endpoints publicly. `heapdump`, `env`, `configprops`, `threaddump`, `loggers` and similar endpoints require strong access controls or should be disabled in internet-facing environments.

### JVM commands inside container

```bash

jcmd 1 VM.version

jcmd 1 VM.flags

jcmd 1 GC.heap_info

jcmd 1 Thread.print

jcmd 1 GC.class_histogram

jcmd 1 JFR.start name=incident settings=profile duration=120s filename=/tmp/incident.jfr

jcmd 1 JFR.dump name=incident filename=/tmp/incident.jfr

```

If PID is not `1`:

```bash

ps aux

jcmd

```

### Spring symptoms

| Symptom              | Likely causes                                              | Evidence                                               |
| -------------------- | ---------------------------------------------------------- | ------------------------------------------------------ |
| Readiness down       | DB/cache/downstream health indicator, startup not complete | `/actuator/health/readiness`, logs, dependency metrics |
| High HTTP latency    | DB slow, thread pool saturation, downstream timeout        | `http.server.requests`, traces, thread dump            |
| DB pool exhausted    | leak, slow query, deadlock, wrong pool size                | Hikari metrics, DB sessions, thread dump               |
| Sudden 401/403       | JWT key rotation, clock skew, auth config, scopes          | security logs, token claims, JWKS endpoint             |
| OOMKilled            | heap leak, native memory, too high Xmx, file buffers       | pod status, JVM metrics, heap dump                     |
| CPU spike            | GC, regex, JSON, compression, crypto, loop                 | JFR, thread dump, CPU profile                          |
| Context lost in logs | async/thread boundary, MDC not propagated                  | trace_id missing, Reactor/Executor instrumentation     |

---

## Linux networking and TLS debug

### DNS

```bash

getent hosts service.namespace.svc.cluster.local

nslookup service.namespace.svc.cluster.local

dig service.namespace.svc.cluster.local

cat /etc/resolv.conf

```

### Routes and sockets

```bash

ip addr

ip route

ss -tulpn

ss -tan state established

ss -s

```

### HTTP/TLS

```bash

curl -v http://service:8080/actuator/health

curl -vk https://api.example.com/health

openssl s_client -connect api.example.com:443 -servername api.example.com -showcerts

```

### Packet capture

```bash

tcpdump -i any host <ip> and port 443 -nn

```

What to check:

- DNS resolves to expected IP;

- route exists;

- connection establishes;

- TLS SNI matches certificate;

- certificate chain is trusted;

- mTLS client certificate is sent;

- app timeout is shorter than proxy/load balancer timeout;

- NetworkPolicy does not block traffic.

---

## Database debugging checklist

### PostgreSQL examples

```sql

select now(), count(*) from pg_stat_activity;



select pid, usename, application_name, state, wait_event_type, wait_event, query

from pg_stat_activity

where state <> 'idle'

order by query_start;



select blocked_locks.pid as blocked_pid,

       blocking_locks.pid as blocking_pid,

       blocked_activity.query as blocked_query,

       blocking_activity.query as blocking_query

from pg_catalog.pg_locks blocked_locks

join pg_catalog.pg_stat_activity blocked_activity on blocked_activity.pid = blocked_locks.pid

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

join pg_catalog.pg_stat_activity blocking_activity on blocking_activity.pid = blocking_locks.pid

where not blocked_locks.granted;

```

Questions:

- Is DB CPU/IO saturated?

- Are connections exhausted?

- Are locks blocking requests?

- Did a migration run recently?

- Did query plan change?

- Did index bloat or missing index cause p99 spike?

- Is replication lag affecting reads?

- Is app creating too many connections across replicas?

---

## Kafka and async debugging checklist

```bash

kafka-consumer-groups --bootstrap-server <broker> --describe --group <group>

kafka-topics --bootstrap-server <broker> --describe --topic <topic>

```

What to check:

- consumer lag by partition;

- rebalance frequency;

- partition skew;

- poison message;

- DLQ growth;

- producer errors;

- broker under-replicated partitions;

- message size errors;

- idempotency and duplicate processing;

- downstream dependency causing consumer slowdown.

| Symptom               | Likely cause                                       | Mitigation                                             |
| --------------------- | -------------------------------------------------- | ------------------------------------------------------ |
| Lag growing           | slow consumer, downstream slow, too few partitions | scale consumers, pause heavy work, optimize downstream |
| One partition lagging | hot key, poison message                            | inspect key, route poison to DLQ, fix partitioning     |
| Rebalance storm       | unstable consumer, long processing, wrong timeouts | tune `max.poll.interval.ms`, reduce processing time    |
| Duplicate effects     | at-least-once delivery without idempotency         | idempotent consumer, dedup table, transactional outbox |
| Lost events           | wrong acks, retention, bad offset reset            | review producer config, backup/replay strategy         |

---

## Cache debugging checklist

### Redis symptoms

```bash

redis-cli INFO

redis-cli CLIENT LIST

redis-cli SLOWLOG GET 20

redis-cli --latency

redis-cli MEMORY STATS

```

Questions:

- Is hit ratio low?

- Is one key hot?

- Is memory near max?

- Are evictions happening?

- Is TTL too short or missing?

- Is Redis CPU saturated?

- Is cache stampede happening?

- Is serialization payload too large?

- Is fallback to DB overwhelming DB?

Common mitigations:

- increase TTL carefully;

- add jitter to TTL;

- local cache for hot values;

- request coalescing/single-flight;

- circuit breaker around cache dependency;

- disable expensive cache rebuild path;

- prewarm critical keys;

- rate limit abusive keys/tenants.

---

## Evidence-preserving commands

Before restart/rollback, when safe, collect:

```bash

kubectl get pod <pod> -n prod -o yaml > pod.yaml

kubectl describe pod <pod> -n prod > pod.describe.txt

kubectl logs <pod> -n prod --all-containers --since=2h > pod.logs.txt

kubectl logs <pod> -n prod --previous --all-containers > pod.previous.logs.txt

kubectl get events -n prod --sort-by=.lastTimestamp > events.txt

kubectl top pod <pod> -n prod

kubectl top node

```

For JVM:

```bash

jcmd 1 Thread.print > threaddump.txt

jcmd 1 GC.heap_info > heap-info.txt

jcmd 1 VM.native_memory summary > native-memory.txt

jcmd 1 JFR.start name=incident settings=profile duration=120s filename=/tmp/incident.jfr

```

For network:

```bash

curl -v --max-time 5 <url>

openssl s_client -connect <host>:443 -servername <host> -showcerts </dev/null

ss -tanp

```

> [!danger] Data safety

> Heap dumps, packet captures, logs and DB snapshots may contain secrets and PII. Store them in approved incident storage with retention and access control.

---

## Mitigation patterns

| Pattern              | When useful                                 | Risk                                                   |
| -------------------- | ------------------------------------------- | ------------------------------------------------------ |
| Rollback             | Bad app deploy, config deploy, chart change | Unsafe with DB migrations or external contract changes |
| Disable feature flag | New feature breaks subset of traffic        | Flag system may be stale or inconsistent               |
| Scale up             | Saturation, traffic spike, queue growth     | Does not fix DB bottleneck, can overload dependency    |
| Drain traffic        | One bad Pod/node/AZ/version                 | Capacity reduction                                     |
| Rate limit           | Abuse, overload, retry storm                | User impact, fairness issues                           |
| Load shedding        | Protect core system                         | Dropped optional work                                  |
| Circuit breaker      | Downstream failure causing cascade          | Feature degradation                                    |
| Read-only mode       | Write path broken but reads can work        | Business limitations                                   |
| Pause consumers      | Downstream overloaded, poison messages      | Lag growth, delayed processing                         |
| Failover             | Region/DB primary/dependency issue          | Split brain, data loss, DNS propagation                |
| Kill stuck Pod       | One Pod wedged                              | Loses volatile evidence                                |
| Increase timeout     | Slow downstream with valid response         | Can amplify thread/connection saturation               |
| Decrease timeout     | Slow downstream causing pileup              | More errors if dependency is only briefly slow         |

---

## Rollback decision tree

```mermaid

flowchart TD

  A[Suspect recent change] --> B{Can rollback restore user impact?}

  B -->|no| C[Look for dependency/config/data issue]

  B -->|yes| D{Any DB migration/schema change?}

  D -->|yes| E{Backward compatible?}

  D -->|no| F[Rollback app/config]

  E -->|yes| F

  E -->|no| G[Forward fix or compatibility bridge]

  F --> H[Monitor SLO and errors]

  G --> H

```

Rollback is usually good when:

- new app version causes errors;

- config changed behavior;

- canary shows regression;

- no irreversible data/schema change;

- old version is compatible with current dependencies.

Rollback can be dangerous when:

- DB migration is not backward-compatible;

- external API contract changed;

- new version wrote data old version cannot read;

- secret rotation revoked old credential;

- feature flag state moved forward;

- queued events require new consumer code.

---

## Debugging by recent change

| Recent change  | What to inspect                                                |
| -------------- | -------------------------------------------------------------- |
| App deploy     | error diff, canary metrics, new logs, dependency calls         |
| Helm chart     | env vars, probes, resources, labels/selectors, ports           |
| ConfigMap      | rollout triggered or not, env vs volume, property source order |
| Secret         | rotation window, env restart, truststore, TLS cert chain       |
| DB migration   | locks, long transactions, query plans, schema compatibility    |
| Feature flag   | affected tenants, rollout percentage, cache of flag values     |
| Infrastructure | node pool, ingress, DNS, NetworkPolicy, HPA, resource quotas   |
| Dependency     | status page, error rate, timeout, retry storm, circuit breaker |
| Kafka topic    | partitions, retention, schema, consumer group, ACL             |
| Certificate    | expiry, SNI, issuer, truststore, mTLS client cert              |

---

## Production case

Симптом: после релиза `orders-api` p95 latency вырос с 180 ms до 4.5 s, error rate поднялся до 8%, HPA начал добавлять Pod-ы, но latency не падала. Ingress показывал 504 на части запросов. Rollout завершился успешно, все Pod-ы `Ready=True`.

Первичная картина:

```bash

kubectl rollout history deployment/orders-api -n prod

kubectl get pods -n prod -l app=orders-api -o wide

kubectl top pods -n prod -l app=orders-api

kubectl logs -n prod deploy/orders-api --since=30m | grep -E 'timeout|SQLException|Hikari'

```

Observability:

- HTTP RPS не вырос;

- p95/p99 выросли сразу после deploy;

- CPU средний, memory стабильная;

- DB connection pool usage почти 100%;

- traces показывали большую задержку на `POST /orders` внутри `inventory-service` call и затем DB transaction commit;

- logs содержали `HikariPool - Connection is not available, request timed out after 30000ms`.

Гипотезы:

1. DB стала медленной.

2. Новый код держит транзакцию слишком долго.

3. Downstream inventory тормозит.

4. Pool слишком маленький для нового traffic pattern.

5. Retry storm увеличил нагрузку.

Ключевой trace:

```text

POST /orders

  orders-api validate request: 8 ms

  begin transaction

  reserve inventory HTTP call: 2800 ms

  insert order: 20 ms

  publish outbox event: 12 ms

  commit transaction: 15 ms

```

Root cause: новый код начал делать внешний HTTP-вызов в `inventory-service` **внутри database transaction**. При деградации inventory transaction держала DB connection, Hikari pool насыщался, новые requests ждали connection, latency росла, ingress timeout давал 504. HPA добавлял Pod-ы, но каждый Pod открывал ещё connections к DB, усиливая pressure.

Mitigation:

1. Отключили feature flag нового reservation flow.

2. Ограничили retry на inventory call и включили circuit breaker.

3. Временно уменьшили ingress timeout для failed fast на проблемном path.

4. Не стали просто увеличивать DB pool, потому что это бы перенесло saturation на DB.

5. После стабилизации сделали rollback версии.

Permanent fix:

- вынесли external HTTP call за пределы DB transaction;

- добавили timeout 500 ms + bounded retry with jitter;

- добавили outbox event for reservation request;

- добавили метрики `hikaricp.connections.active`, `pending`, `timeout`;

- добавили trace attribute `transaction.active=true` на опасные участки;

- добавили ArchUnit/custom test: запрещать вызовы `*Client` внутри классов/методов с transaction boundary;

- обновили runbook `DB pool exhaustion after deploy`.

Bad fix that was rejected:

```yaml

SPRING_DATASOURCE_HIKARI_MAXIMUM_POOL_SIZE: "200"

```

Почему bad: симптом был не в размере pool, а в удержании connections во время slow external call. Увеличение pool могло положить PostgreSQL и усилить outage.

---

## Что упускают на Middle, но обязаны знать на Senior

1. Симптом и причина — разные вещи. 504 от ingress может быть следствием DB pool exhaustion, а не проблемой ingress.

2. `Ready=True` не значит «business flow работает». Readiness часто проверяет shallow health, а не конкретный checkout/order/payment path.

3. Scaling can amplify failure. Добавить Pod-ы при DB bottleneck может увеличить connection pressure и ухудшить ситуацию.

4. Rollback is not always safe. После non-backward-compatible migration rollback приложения может сломать чтение новых данных.

5. Logs without correlation ID are weak evidence. В microservices нужен `trace_id`, `span_id`, `correlation_id` и consistent service/version labels.

6. Missing metrics are part of root cause. Если incident нельзя диагностировать, это observability defect.

7. Debug tools expose sensitive data. Heap dumps, `/env`, tcpdump и logs могут содержать credentials, tokens, PII.

8. Recent change correlation is not proof. Нужно подтверждать гипотезу через evidence, а не просто обвинять последний deploy.

9. Retry is dangerous. Без timeout, backoff, jitter и budget retry может создать retry storm.

10. The best debugging is designed before incident. SLOs, dashboards, runbooks, traces and safe rollback должны быть готовы заранее.

---

## Типичные ошибки и антипаттерны

### 1. Начинать с `kubectl exec`, не понимая symptom

Плохо:

```bash

kubectl exec -it orders-api-abc -- sh

```

Почему плохо: ты тратишь время на один Pod, хотя проблема может быть global, ingress-level, DB-level или tenant-specific.

Лучше:

```bash

kubectl get deploy,rs,pod,svc,ingress -n prod -l app=orders-api

kubectl logs -n prod deploy/orders-api --since=15m | tail -100

kubectl get events -n prod --sort-by=.lastTimestamp | tail -50

```

---

### 2. Перезапустить Pod и потерять evidence

Плохо:

```bash

kubectl delete pod orders-api-abc -n prod

```

Почему плохо: можно потерять heap state, thread state, previous logs, local temp files и точный failure context.

Лучше сначала собрать evidence:

```bash

kubectl describe pod orders-api-abc -n prod > pod.describe.txt

kubectl logs orders-api-abc -n prod --previous > previous.log

kubectl logs orders-api-abc -n prod --since=2h > current.log

jcmd 1 Thread.print > threaddump.txt

```

---

### 3. Лечить latency увеличением timeout

Плохо:

```yaml

DOWNSTREAM_TIMEOUT_MS: "30000"

```

Почему плохо: если причина — dependency saturation, длинный timeout держит threads/connections дольше и увеличивает queueing.

Лучше:

- bounded timeout;

- circuit breaker;

- retry budget;

- fallback/degradation;

- separate thread/connection pool;

- load shedding.

---

### 4. Использовать logs как единственный observability signal

Плохо:

```text

В логах ничего нет, значит всё нормально.

```

Почему плохо: logs могут быть sampled, async, dropped, missing context или просто не покрывать slow path.

Лучше комбинировать:

- logs для exact errors;

- metrics для scope/trend;

- traces для path/latency;

- events для Kubernetes actions;

- deployment history для timeline.

---

### 5. Игнорировать resource saturation

Плохо:

```text

Код же не менялся, значит проблема не у нас.

```

Почему плохо: traffic, data size, dependency latency, GC, connection pools и queue depth могут измениться без code deploy.

Смотреть:

```bash

kubectl top pod -n prod

kubectl top node

```

и dashboards:

- CPU throttling;

- memory RSS/heap;

- GC pauses;

- Hikari active/pending;

- thread pool queue;

- Kafka lag;

- DB locks;

- Redis evictions.

---

### 6. Смешивать mitigation и root cause

Плохо:

```text

Мы перезапустили Pod, значит root cause был Pod завис.

```

Почему плохо: restart мог временно очистить symptom, но причина осталась: leak, bad config, poison message, external dependency, resource limit.

Лучше:

```text

Mitigation: restarted stuck Pod and restored traffic.

Root cause: unknown until evidence confirms why Pod stopped serving requests.

Follow-up: add thread dump on liveness failure and alert on stuck request threads.

```

---

### 7. Делать много изменений одновременно

Плохо:

```text

Одновременно увеличили replicas, pool, timeout, откатили config и перезапустили DB.

```

Почему плохо: невозможно понять, что помогло, можно создать новые failures.

Лучше:

- одно изменение;

- наблюдение impact;

- rollback plan;

- записывать timeline;

- emergency exceptions only under incident commander decision.

---

### 8. Debug endpoint открыт наружу

Плохо:

```yaml

management.endpoints.web.exposure.include: "*"

```

Почему плохо: `/actuator/env`, `/heapdump`, `/threaddump`, `/loggers` могут раскрыть secrets, internals и PII.

Лучше:

```yaml

management.endpoints.web.exposure.include: health,prometheus,info

management.endpoint.health.probes.enabled: true

management.server.port: 8081

```

И закрыть management port через NetworkPolicy/Ingress/security.

---

## Практика руками

1. Создай Spring Boot service с `/actuator/health`, `/actuator/prometheus`, structured JSON logs и trace correlation. Проверяемый результат: один request можно найти в logs и traces по `trace_id`.

2. Сделай endpoint, который иногда отдаёт 500. Построй dashboard RED: rate, errors, duration. Проверяемый результат: error spike виден без чтения logs.

3. Сделай искусственный slow downstream и включи retries без backoff. Проверяемый результат: увидишь retry storm и рост latency; затем исправь через timeout/backoff/jitter.

4. Сделай Pod с маленьким memory limit и вызови OOM. Проверяемый результат: `kubectl describe pod` показывает `OOMKilled`, `kubectl logs --previous` содержит evidence до restart.

5. Сделай плохую readiness probe. Проверяемый результат: Deployment rollout зависает, Service endpoints не включают Pod.

6. Смоделируй DB pool exhaustion через long-running transaction. Проверяемый результат: Hikari pending connections растут, thread dump показывает ожидание connection.

7. Смоделируй Kafka lag: consumer sleep на обработке. Проверяемый результат: lag растёт, scaling consumers помогает только если partitions позволяют.

8. Создай TLS failure с self-signed cert. Проверяемый результат: `curl -v`, `openssl s_client` и Java SSL logs показывают разные уровни evidence.

9. Сделай incident timeline template в Obsidian: detected, impact, mitigation, root cause, follow-up. Проверяемый результат: после drill есть готовый postmortem.

10. Сравни debug до и после добавления correlation ID. Проверяемый результат: время поиска request path уменьшается.

---

## Senior answer: 30–60 секунд на собесе

Production debugging starts from user impact, not from random logs. I first identify the symptom, scope, severity and timeline, then check recent changes such as deployments, config, feature flags, migrations and dependency incidents. After that I correlate logs, metrics, traces, Kubernetes events and deployment history to build hypotheses.

For mitigation I prefer the safest reversible action: rollback, disable feature flag, drain bad pods, reduce traffic, circuit-break a dependency, scale only if the bottleneck is actually compute, or pause consumers if async processing is damaging downstream systems. I avoid losing evidence before restart or rollback.

The key is to separate mitigation from root cause. Restoring service is the first priority; root cause and prevention come after recovery through postmortem, tests, alerts, dashboards, runbooks and architecture fixes.

---

## Interview questions

1. Как ты начнёшь debugging production incident?

2. Чем symptom отличается от root cause?

3. Какие первые вопросы нужно задать при alert-е?

4. Почему нельзя сразу смотреть только logs?

5. Как использовать metrics, logs и traces вместе?

6. Что такое golden signals?

7. Что такое RED и USE?

8. Как понять, что проблема началась после deploy?

9. Когда rollback безопасен, а когда опасен?

10. Почему scaling может ухудшить incident?

11. Что проверять при 5xx spike?

12. Что проверять при latency spike?

13. Что проверять при CrashLoopBackOff?

14. Что проверять при OOMKilled?

15. Что проверять при DB connection pool exhaustion?

16. Как debug-ить TLS handshake failure?

17. Как debug-ить Kafka consumer lag?

18. Как debug-ить readiness probe failure?

19. Что собрать перед restart Pod-а?

20. Почему Actuator endpoints надо защищать?

---

## 50 follow-up questions

1. Почему first response должен быть про impact, а не root cause?

2. Как определить blast radius?

3. Как построить incident timeline?

4. Какие recent changes нужно проверять?

5. Почему last deploy не всегда root cause?

6. Как доказать, что deploy вызвал regression?

7. Что такое SLO burn rate?

8. Почему paging alert лучше строить по symptom?

9. Чем cause alert отличается от symptom alert?

10. Как понять, что ошибка только у одного tenant?

11. Как понять, что ошибка только в одном AZ/node?

12. Как проверить Service endpoints в Kubernetes?

13. Почему Pod может быть Running, но не получать traffic?

14. Почему Pod может быть Ready, но бизнес-функция сломана?

15. Что значит `kubectl logs --previous`?

16. Что смотреть в `Last State` контейнера?

17. Почему Kubernetes events недостаточно для root cause?

18. Как ephemeral container помогает при distroless image?

19. Какие риски у `kubectl exec` в prod?

20. Какие риски у heap dump в prod?

21. Что такое thread dump и когда он полезен?

22. Что такое JFR и когда его запускать?

23. Как отличить CPU saturation от thread pool saturation?

24. Как понять, что latency из-за DB?

25. Как понять, что latency из-за downstream?

26. Почему retry storm опасен?

27. Что такое retry budget?

28. Почему jitter важен?

29. Как debug-ить connection pool leak?

30. Как debug-ить DB lock contention?

31. Как debug-ить slow query regression?

32. Почему HPA не всегда спасает?

33. Как CPU throttling влияет на Java latency?

34. Как memory limit влияет на JVM?

35. Почему `Xmx` должен учитывать container memory?

36. Как debug-ить Kafka poison message?

37. Как понять, что Kafka lag из-за hot partition?

38. Как debug-ить Redis cache stampede?

39. Как понять, что CDN/Ingress генерирует ошибку, а не app?

40. Как отличить 502, 503 и 504 в ingress context?

41. Как debug-ить DNS inside Kubernetes?

42. Как debug-ить mTLS mismatch?

43. Как проверить certificate chain через OpenSSL?

44. Как Secret rotation может вызвать outage?

45. Почему ConfigMap update не всегда меняет поведение app?

46. Как выбрать rollback vs forward fix?

47. Что писать в incident postmortem?

48. Почему «human error» — плохой root cause?

49. Как превратить incident в engineering action items?

50. Как объяснить production debugging как senior backend developer?

---

## Шпаргалка на 30 секунд

- Начинай с impact: что сломалось, у кого, когда, насколько широко.

- Сначала symptom and scope, потом root cause.

- Смотри recent changes: deploy, config, flags, migrations, infra, dependencies.

- Logs говорят «что произошло», metrics — «насколько и когда», traces — «где в цепочке».

- Kubernetes: `describe`, `logs --previous`, `events`, `rollout history`, `endpointslice`.

- Java: Actuator, metrics, thread dump, heap/JFR осторожно.

- Mitigation должна быть безопасной и обратимой: rollback, flag off, drain, rate limit, circuit breaker.

- Scaling помогает только если bottleneck — compute, а не DB/downstream/lock/queue.

- Не теряй evidence перед restart.

- Postmortem должен давать tests, alerts, dashboards, runbooks, guardrails, not blame.

---

## Что почитать дальше

1. [Kubernetes Docs — Debug Running Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/) — официальный flow для debug running/crashing Pods, `kubectl describe`, logs, exec и advanced troubleshooting.

2. [Kubernetes Docs — Ephemeral Containers](https://kubernetes.io/docs/concepts/workloads/pods/ephemeral-containers/) — почему ephemeral containers useful для interactive troubleshooting, когда `kubectl exec` недостаточен или image не содержит debug tools.

3. [Spring Boot Docs — Production-ready Features](https://docs.spring.io/spring-boot/reference/actuator/index.html) — Actuator, health, metrics, auditing, endpoints и production management.

4. [Spring Boot Docs — Observability](https://docs.spring.io/spring-boot/reference/actuator/observability.html) — Spring Boot observability, Micrometer, tracing и correlation.

5. [OpenTelemetry Docs — Concepts](https://opentelemetry.io/docs/concepts/) — telemetry model, signals, context propagation, resource attributes и collector pipeline.

6. [OpenTelemetry Docs — Context Propagation](https://opentelemetry.io/docs/concepts/context-propagation/) — как traces/logs/metrics связываются across services.

7. [Google SRE Book — Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/) — почему alerting должен быть symptom-oriented и focused on user-visible problems.

8. [Google SRE Book — Service Level Objectives](https://sre.google/sre-book/service-level-objectives/) — SLI/SLO/error budget как основа production reliability.

9. [Linux man-pages — ip](https://man7.org/linux/man-pages/man8/ip.8.html) — routing/interface diagnostics.

10. [OpenSSL s_client docs](https://docs.openssl.org/master/man1/openssl-s_client/) — TLS certificate/debugging diagnostics.

11. [Prometheus Docs — Alerting rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/) — alerting rules and labels/annotations.

12. [Grafana Loki Docs — Labels](https://grafana.com/docs/loki/latest/get-started/labels/) — labels, cardinality and logging model.

13. [Jaeger Docs — Architecture](https://www.jaegertracing.io/docs/latest/architecture/) — distributed tracing architecture and components.

14. [Grafana Tempo Docs](https://grafana.com/docs/tempo/latest/) — high-scale tracing backend and TraceQL workflows.

---

## Недостающие смежные темы

- [[12_Observability_Production/Incident Response|Incident Response]] — роли, severity, communication, mitigation и postmortem.

- [[12_Observability_Production/Observability Master Map|Observability Master Map]] — signals, SLOs, dashboards, alerting and telemetry pipeline.

- [[12_Observability_Production/Logs Metrics Traces|Logs Metrics Traces]] — как использовать three pillars together.

- [[12_Observability_Production/Correlation ID Trace ID|Correlation ID Trace ID]] — как связать request path across logs/traces.

- [[12_Observability_Production/OpenTelemetry|OpenTelemetry]] — instrumentation, context propagation, Collector, sampling.

- [[12_Observability_Production/Jaeger Tempo|Jaeger Tempo]] — trace backends and production tracing workflows.

- [[12_Observability_Production/ELK Loki|ELK Loki]] — logging backends, indexing model, cardinality and retention.

- [[11_Docker_Kubernetes_DevOps/Kubernetes Debugging|Kubernetes Debugging]] — Pod/Node/Service/Ingress debug commands.

- [[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]] — liveness/readiness/startup failure modes.

- [[11_Docker_Kubernetes_DevOps/Kubernetes Deployment Service Ingress|Kubernetes Deployment Service Ingress]] — rollout and traffic path debugging.

- [[11_Docker_Kubernetes_DevOps/Linux Networking TLS|Linux Networking TLS]] — DNS, TCP, TLS, mTLS and network namespace debugging.

- JVM Performance Debug — GC, heap, thread dump, JFR and CPU profiling.

- [[07_Databases/Database Master Map|Database Master Map]] — locks, transactions, indexes, slow queries and replication lag.

- [[08_Integration_Kafka_Redis/Kafka Master Map|Kafka Master Map]] — lag, rebalances, DLQ, poison messages and delivery semantics.

- Redis Master Map — cache hit ratio, hot keys, evictions and stampede.

- Spring Boot Actuator — health, metrics, prometheus, loggers, thread dump and security.
