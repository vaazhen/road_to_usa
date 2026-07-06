---
type: skill
area: System Design
level: senior
status: weak
current_score: 1
target_score: 4
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - system-design
related:
---

  - "[[09_System_Design/API Design|API Design]]"

  - "[[09_System_Design/Caching Strategy|Caching Strategy]]"

  - "[[07_Databases/Database Master Map|Database Master Map]]"

  - "[[07_Databases/PostgreSQL Indexes|PostgreSQL Indexes]]"

  - "[[08_Integration_Kafka_Redis/Kafka Master Map|Kafka Master Map]]"

  - "[[08_Integration_Kafka_Redis/Circuit Breaker Retry Timeout Backoff|Circuit Breaker Retry Timeout Backoff]]"

  - "[[12_Observability_Production/Observability Master Map|Observability Master Map]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]]"

---

# Capacity Estimation

## TL;DR

Capacity Estimation — это грубая, но проверяемая модель: сколько RPS, данных, соединений, потоков, partition-ов, CPU, памяти, диска и network bandwidth нужно системе, чтобы выдержать нагрузку с запасом.

Senior-уровень — не угадать «10 серверов», а показать расчёт от business traffic до bottleneck-ов: latency budget, peak factor, headroom, failure reserve, growth, queueing, backpressure и cost trade-off.

---

## Mental model

Представь ресторан с кухней, залом и курьерами.

Заказы приходят с разной скоростью: утром мало, вечером пик, в пятницу ещё выше, в день акции может быть взрывной трафик. Кухня может готовить ограниченное число блюд одновременно. Если заказов приходит больше, чем кухня может переварить, очередь растёт. Клиенты начинают ждать дольше, часть отменяет заказ, часть повторно нажимает кнопку, служба поддержки получает всплеск обращений. Внешне это выглядит как «сервис тормозит», но внутри это обычная capacity mismatch.

Capacity estimation — это не «сколько поваров нанять вообще», а расчёт:

- сколько заказов придёт в среднем и в пик;

- сколько времени занимает один заказ;

- где реальный bottleneck: кухня, касса, курьеры, склад, сеть;

- какой запас нужен, если один повар заболел или одна кухня закрылась;

- какие заказы можно отложить, а какие надо обработать сразу;

- когда выгоднее нанять поваров, а когда поменять процесс.

Где метафора ломается как реальная система:

- если кухня на 100% занята, latency растёт не линейно, а резко из-за очередей;

- если клиенты начинают повторять заказы, нагрузка увеличивается сама от себя — retry storm;

- если добавить курьеров, но bottleneck в кухне, throughput не вырастет;

- если держать огромный запас поваров на редкий пик, cost будет неоправданным;

- если считать только среднее число заказов, пятничный вечер всё равно сломает систему.

> [!NOTE]

> Простая формула для памяти: capacity — это не `average load`. Это `peak load × safety factor × failure reserve × growth horizon`, проверенное нагрузочным тестом и production metrics.

---

## Как это работает внутри

Capacity estimation начинается с workload model, а не с инфраструктуры. Сначала считаем, что пользователи делают с системой, потом переводим это в технические ресурсы.

```mermaid
mindmap
  root((Capacity Estimation))
    Input assumptions
      DAU
      MAU
      Requests per user per day
      Read/write ratio
      Payload size
      Peak factor
      Retention period

    Traffic estimation
      Average RPS
        DAU * requests_per_user / 86400
      Peak RPS
        Average RPS * peak_factor
      Read RPS
      Write RPS
      Bandwidth
        RPS * payload_size

    Compute estimation
      CPU
        RPS per instance
        Required instances
      Memory
        Cache size
        Runtime overhead
      Connections
        DB connections
        Client connections
      Latency budget
        API latency
        DB latency
        Network latency
      Headroom
        30 percent minimum
        N plus 1 capacity

    Storage estimation
      Daily writes
      Data per day
        writes_per_day * record_size
      Total storage
        data_per_day * retention_days
      Index overhead
      Replication factor
      Backup growth
      Compression ratio

    Database capacity
      Read QPS
      Write QPS
      Index size
      Transaction rate
      Connection pool
      Read replicas
      Partitioning
      Sharding

    Messaging capacity
      Events per second
      Message size
      Throughput
      Partitions
      Consumers
      Consumer lag
      Batch size
      Retention

    Cache capacity
      Cache hit ratio
      Hot keys
      TTL
      Eviction policy
      Memory usage
      Cache stampede
      Invalidation

    Reliability planning
      AZ failure
      Region failure
      Retry storms
      Load shedding
      Backpressure
      Degraded mode
      RTO
      RPO

    Cost estimation
      Compute cost
      Storage cost
      Network cost
      Messaging cost
      Observability cost
      Overprovisioning
      Autoscaling
      Reserved capacity
      Unit economics
```

### 1. Собери business workload

Не начинай с «нам нужно 5 pod-ов». Начинай с действий пользователей.

| Вопрос                                 | Что даёт                   | Пример                         |
| -------------------------------------- | -------------------------- | ------------------------------ |
| Сколько активных пользователей в день? | Верхний уровень спроса     | `1 000 000 DAU`                |
| Сколько действий делает пользователь?  | Переход к operations/day   | `20 API calls/day/user`        |
| Какой read/write ratio?                | Нагрузка на DB/cache/queue | `95% read, 5% write`           |
| Какой peak factor?                     | Переход от среднего к пику | `avg × 5` вечером              |
| Какой payload size?                    | Network/storage estimate   | `2 KB request, 20 KB response` |
| Какая retention?                       | Storage growth             | `2 года горячих данных`        |
| Какие SLO?                             | Latency/capacity target    | `p95 < 200 ms`                 |
| Какой failure model?                   | Reserve capacity           | `пережить падение 1 AZ`        |

Базовый расчёт:

```text

operations_per_day = DAU × operations_per_user_per_day

average_RPS = operations_per_day / 86_400

peak_RPS = average_RPS × peak_factor

required_capacity = peak_RPS × headroom_factor × failure_reserve

```

Пример:

```text

DAU = 1 000 000

API calls per user per day = 20

operations/day = 20 000 000

average RPS = 20 000 000 / 86 400 ≈ 231 RPS

peak factor = 6

peak RPS ≈ 1 386 RPS

headroom = 40%

N+1 / AZ reserve = 50%

required app capacity ≈ 1 386 × 1.4 × 1.5 ≈ 2 911 RPS

```

> [!WARNING]

> Average RPS почти бесполезен без peak factor. Большинство production-инцидентов случается не на среднем трафике, а на пике, rollout, cache miss storm, retry storm или failover.

### 2. Используй Little's Law для concurrency

Ключевая связь для backend-систем:

```text

concurrency = throughput × latency

L = λ × W

```

Где:

| Символ | Значение                         | Backend-перевод                   |
| ------ | -------------------------------- | --------------------------------- |
| `L`    | Среднее число запросов в системе | In-flight requests / busy workers |
| `λ`    | Arrival rate / throughput        | RPS                               |
| `W`    | Время пребывания в системе       | Response time / service time      |

Пример:

```text

peak_RPS = 2 000

p95_latency_target = 200 ms = 0.2 s

in_flight_at_target ≈ 2 000 × 0.2 = 400 concurrent requests

```

Это не значит «нужно ровно 400 threads». Это значит, что все лимиты по пути должны быть согласованы: servlet threads, DB connections, HTTP client pool, Kafka consumers, bulkheads, queue capacity.

| Ресурс               | Как связан с Little's Law                                     | Ошибка                                         |
| -------------------- | ------------------------------------------------------------- | ---------------------------------------------- |
| Tomcat/Jetty threads | Верхняя граница одновременно обрабатываемых blocking requests | Ставить 1000 threads при 50 DB connections     |
| DB connection pool   | Верхняя граница concurrent DB work                            | Увеличивать pool без проверки DB CPU/locks     |
| HTTP client pool     | Concurrent calls к dependency                                 | Не ставить timeout и max connections per route |
| Queue consumers      | Parallelism async processing                                  | Добавлять consumers без partitions/shards      |
| CPU cores            | Реальная parallel execution capacity                          | Путать threads и cores                         |

### 3. Раздели RPS, throughput, latency и utilization

| Метрика     | Что означает               | Почему отдельно                                  |
| ----------- | -------------------------- | ------------------------------------------------ |
| RPS         | Сколько запросов пришло    | Arrival rate может быть выше processing capacity |
| Throughput  | Сколько успешно обработано | При overload throughput может перестать расти    |
| Latency     | Сколько ждёт пользователь  | Растёт из-за service time и queue time           |
| Utilization | Занятость ресурса          | На 90-100% очереди начинают взрываться           |
| Saturation  | Очередь/накопление работы  | Лучший ранний сигнал bottleneck                  |
| Error rate  | Ошибки обработки           | При перегрузе часто растёт после latency         |

Senior должен проговаривать: система может принимать 10k RPS, но успешно обрабатывать 3k RPS, а остальное превращать в timeouts, retries и queue growth.

```mermaid

flowchart LR

  A[Incoming RPS] --> B{Admission control}

  B -->|accepted| C[Workers]

  B -->|rejected| D[Fast fail 429/503]

  C --> E{Bottleneck?}

  E -->|no| F[Goodput]

  E -->|yes| G[Queue growth]

  G --> H[Latency spike]

  H --> I[Timeouts]

  I --> J[Retries]

  J --> A

```

> [!DANGER]

> Capacity без admission control — это надежда, что пиковая нагрузка не случится. В нормальной системе overload должен приводить к controlled rejection/degradation, а не к thread exhaustion и cascading failure.

### 4. Оцени compute capacity

Для Java backend compute обычно ограничен одним из факторов:

| Bottleneck        | Симптом                                 | Что считать                          |
| ----------------- | --------------------------------------- | ------------------------------------ |
| CPU-bound         | CPU high, run queue high, GC нормальный | cores, CPU ms/request                |
| Blocking IO-bound | Threads busy, CPU не high               | threads, connection pools, timeouts  |
| DB-bound          | DB CPU/locks/IO high, app ждёт          | query cost, pool, indexes, locks     |
| Network-bound     | Высокий egress/ingress, TLS cost        | payload size, compression, bandwidth |
| Memory-bound      | GC pauses, OOM, high allocation rate    | heap, cache size, object churn       |
| Lock-bound        | Low CPU, high contention                | synchronized locks, DB row locks     |

CPU estimate через CPU time:

```text

CPU_ms_per_request = 8 ms

peak_RPS = 2 000

CPU_ms_per_second = 2 000 × 8 = 16 000 ms CPU/s

required_cores_at_100_percent = 16

required_cores_at_60_percent_target = 16 / 0.6 ≈ 27 cores

```

Если у pod limit 2 vCPU:

```text

pods = ceil(27 / 2) = 14 pods

+ N+1/failure/headroom => 18-24 pods depending on SLO

```

> [!NOTE]

> Для latency-sensitive сервисов target CPU utilization часто держат ниже, чем для batch. 70% может быть нормально для stateless API, но 90% для online path часто означает высокий p99 при всплесках.

### 5. Оцени memory и heap

Память в Java — это не только cache. Это heap, metaspace, thread stacks, direct buffers, TLS/network buffers, memory-mapped files, native memory и container overhead.

| Источник памяти       | Что считать                               | Типичный риск                |
| --------------------- | ----------------------------------------- | ---------------------------- |
| Heap live set         | Active objects + caches + request objects | GC pressure                  |
| Allocation rate       | MB/s transient allocations                | Young GC frequency           |
| Thread stacks         | threads × stack size                      | Большие pools съедают память |
| Direct buffers        | Netty/NIO/TLS                             | OOM вне heap                 |
| Local cache           | entries × value size                      | Eviction не настроен         |
| Serialization buffers | JSON/Proto payloads                       | Большие responses            |
| Metaspace             | classes/proxies                           | Dynamic generation/leaks     |

Пример грубой оценки local cache:

```text

entries = 500 000

avg serialized value = 1 KB

object overhead factor = 2.5

heap needed ≈ 500 000 × 1 KB × 2.5 ≈ 1.25 GB

```

Для JVM в Kubernetes важно считать не только `-Xmx`, но и container memory limit:

```text

container_memory >= heap + metaspace + thread_stacks + direct_memory + native_overhead + safety_margin

```

### 6. Оцени storage growth

Storage estimation должен включать raw data, indexes, WAL/binlog, replication, backups и retention.

```text

rows_per_day = writes_per_second × 86_400

raw_data_per_day = rows_per_day × avg_row_size

index_size = raw_data × index_multiplier

replicated_storage = (raw_data + indexes) × replication_factor

backup_storage = daily_backup_size × retention_days + WAL/archive logs

```

Пример:

```text

write_RPS = 500

rows/day = 500 × 86 400 = 43 200 000

avg row = 800 bytes

raw/day ≈ 34.6 GB

indexes multiplier = 1.5

DB growth/day ≈ 34.6 × 2.5 = 86.5 GB

replication factor = 3

physical replicated/day ≈ 259.5 GB

30 days hot ≈ 7.8 TB replicated

```

| Компонент           | Почему нельзя забывать                 | Как проявится                     |
| ------------------- | -------------------------------------- | --------------------------------- |
| Indexes             | Часто больше raw data                  | Диск закончился раньше прогноза   |
| WAL/binlog          | Пишется до data files                  | Spike при bulk writes             |
| Replicas            | Каждая копия хранит данные             | Cost × replication factor         |
| Backups             | Retention может стоить дороже hot data | Облако/объектное хранилище растёт |
| Vacuum/compaction   | Старые версии строк занимают место     | Bloat, slow queries               |
| Partition retention | Удаление по partition быстрее DELETE   | Нужен дизайн заранее              |

Связка с [[07_Databases/Partitioning|Partitioning]]: если retention важен, capacity model должна сразу учитывать `DROP PARTITION`, а не массовые `DELETE`.

### 7. Оцени database capacity

DB capacity редко считается только по RPS. Один запрос может быть дешёвым point lookup, другой — тяжёлым join/aggregation.

| Тип нагрузки | Основной лимит                  | Что проверять                               |
| ------------ | ------------------------------- | ------------------------------------------- |
| Point reads  | buffer cache, index lookup, CPU | Index hit ratio, p95 query time             |
| Writes       | WAL fsync, indexes, locks       | write latency, checkpoints, replication lag |
| Joins        | planner, stats, memory, indexes | `EXPLAIN ANALYZE`, work_mem, row estimates  |
| Aggregations | CPU/memory/temp files           | temp spills, sort/hash memory               |
| Transactions | locks, connection hold time     | lock wait, deadlocks, pool usage            |
| Reporting    | IO/CPU bursts                   | replica, materialized view, OLAP split      |

Грубая оценка DB connections:

```text

app_peak_RPS = 2 000

percent_requests_touch_db = 70%

db_calls_per_request = 2

avg_db_time = 15 ms

concurrent_db_work = 2 000 × 0.7 × 2 × 0.015 = 42 connections busy

pool_size = 50-70 after validation

```

Но если p95 DB time становится 100 ms:

```text

concurrent_db_work = 2 000 × 0.7 × 2 × 0.1 = 280 connections busy

```

Это уже не «увеличить Hikari pool до 300», а найти query/index/lock/cache проблему.

> [!WARNING]

> Большой DB pool не создаёт DB capacity. Он часто только переносит очередь из app в database, ухудшает contention и увеличивает tail latency.

### 8. Оцени Kafka / queue capacity

Для Kafka и очередей считаем не только messages/sec, а partition-level throughput, consumer parallelism, lag recovery и retention.

| Метрика            | Формула/смысл                   | Senior-нюанс                                                           |
| ------------------ | ------------------------------- | ---------------------------------------------------------------------- |
| Produce throughput | events/sec × avg_event_size     | Compression и batch меняют нагрузку                                    |
| Partition count    | parallelism upper bound         | Consumer group не может читать больше active consumers, чем partitions |
| Consumer capacity  | consumers × processing_rate     | Должна быть выше peak produce rate                                     |
| Lag recovery time  | lag / extra_processing_capacity | Нужен запас после downtime                                             |
| Retention storage  | events/sec × size × retention   | Учитывать replication factor                                           |
| Broker network     | produce + consume + replication | Replication multiply traffic                                           |

Пример:

```text

events/sec = 20 000

avg event = 2 KB

raw ingress = 40 MB/s

replication factor = 3

broker write traffic ≈ 120 MB/s before overhead

retention = 7 days

raw retained = 20 000 × 2 KB × 604 800 ≈ 24.2 TB

with RF=3 ≈ 72.6 TB

```

Связка с [[08_Integration_Kafka_Redis/Kafka Partitions and Consumer Groups|Kafka Partitions and Consumer Groups]]: partition count — это capacity decision, который сложно менять без последствий для ordering, key distribution и consumer parallelism.

### 9. Оцени external dependencies

Capacity системы ограничена самым слабым dependency.

| Dependency       | Что спросить                      | Риск                       |
| ---------------- | --------------------------------- | -------------------------- |
| Payment API      | Rate limits, p95, timeout SLA     | Checkout bottleneck        |
| Email/SMS        | Batch limits, daily quota         | Notification lag           |
| Auth provider    | Token introspection/JWKS/cache    | Login storm                |
| Search engine    | Query QPS, indexing throughput    | Search degraded            |
| Object storage   | PUT/GET QPS, egress cost          | Upload/download bottleneck |
| Internal service | Retry policy, bulkhead, ownership | Cascading failure          |

Для каждого dependency нужен budget:

```text

allowed_concurrency = dependency_RPS_limit × client_timeout_seconds

```

Если provider даёт 100 RPS и timeout 2s, нельзя держать 1000 concurrent calls к нему. Это гарантированный overload.

### 10. Добавь headroom, failure reserve и growth

| Запас                    | Зачем нужен                               | Типичная ошибка                      |
| ------------------------ | ----------------------------------------- | ------------------------------------ |
| Headroom                 | Переварить короткие spikes                | Считать capacity ровно под p95 дня   |
| Failure reserve          | Пережить потерю node/AZ/replica           | Autoscaling не успевает при failover |
| Growth horizon           | Не пересчитывать capacity каждую неделю   | Забыть marketing launch              |
| Deployment reserve       | Rolling update снижает доступную capacity | PDB/maxUnavailable не учтены         |
| Cache cold-start reserve | После deploy/cache flush больше DB reads  | DB падает после рестарта всех pod-ов |
| Retry reserve            | Retries увеличивают effective load        | Не считать retry amplification       |

Пример итоговой формулы:

```text

required_capacity = baseline_peak × growth_factor × headroom_factor × failure_factor × retry_factor

```

Например:

```text

baseline_peak = 2 000 RPS

growth 6 months = 1.5

headroom = 1.4

AZ failure reserve = 1.5

retry amplification = 1.2

required tested capacity = 2 000 × 1.5 × 1.4 × 1.5 × 1.2 = 7 560 RPS

```

> [!NOTE]

> Capacity estimate без даты горизонта бесполезен. Всегда говори: «эта оценка на 6 месяцев при росте X и peak factor Y».

### 11. Проверка нагрузочным тестом

Расчёт — это гипотеза. Load test — проверка гипотезы.

```mermaid

flowchart TD

  A[Traffic assumptions] --> B[Capacity model]

  B --> C[Load test profile]

  C --> D[Run test]

  D --> E[Observe bottleneck]

  E --> F{SLO met?}

  F -->|yes| G[Document capacity envelope]

  F -->|no| H[Fix bottleneck]

  H --> B

```

| Тест            | Что проверяет                            | Важный результат                |
| --------------- | ---------------------------------------- | ------------------------------- |
| Smoke load      | Сервис вообще выдерживает малую нагрузку | Нет базовых ошибок              |
| Step load       | Где начинается degradation               | Capacity knee point             |
| Spike test      | Резкий всплеск                           | Admission control/autoscaling   |
| Soak test       | Долгая стабильность                      | Memory leaks, pool leaks, bloat |
| Stress test     | Что происходит за пределами capacity     | Controlled failure mode         |
| Failover test   | Потеря pod/node/AZ/dependency            | Reserve capacity и recovery     |
| Cold cache test | Cache miss storm                         | DB/source protection            |

---

## Senior answer (30-60 секунд на собесе)

Capacity estimation — это перевод business traffic в технические лимиты: RPS, concurrency, CPU, memory, DB connections, storage growth, queue throughput, network bandwidth и запас на failure/growth.

В production это нужно, чтобы заранее понять bottleneck-и, cost, SLO-risk и поведение при пике, а не узнавать это во время инцидента. Я начинаю с workload: DAU, actions/user/day, read/write ratio, peak factor, payload, retention и latency SLO. Потом считаю peak RPS, concurrency через Little's Law, CPU ms/request, DB time/request, storage/day, message throughput и network bandwidth.

Ломается оценка обычно на средних значениях, игнорировании p95/p99, cache cold start, retries, DB locks, connection pools, partition limits и failure reserve. Trade-off: overprovisioning стоит денег, underprovisioning стоит availability; autoscaling помогает не всегда, потому что некоторые bottleneck-и не масштабируются быстро. Не нужно делать точную до процента модель на раннем system design — нужна conservative model с явными assumptions, validation plan и observability.

---

## Production case

Симптом: после маркетинговой акции checkout API начал отдавать p99 > 8s, потом пошли 502/504. Kubernetes HPA поднял pods с 12 до 40, но сервис не восстановился. DB CPU вырос до 95%, Hikari pool был на 100%, retries от клиентов увеличили трафик примерно в 2 раза. На графиках app CPU был умеренный, зато latency росла лавинообразно.

Начальная оценка команды была слишком простой:

```text

обычный peak = 800 RPS

акция даст ×3 => 2 400 RPS

один pod держит 250 RPS

нужно 10 pod-ов + запас => 12 pod-ов

```

Что не учли:

- checkout делает 5 DB queries и 2 external calls;

- при cold cache DB reads выросли в 6 раз;

- payment dependency имел rate limit 800 RPS;

- client timeout был 3s, а backend продолжал работу после client timeout;

- mobile client делал до 3 retries без jitter;

- Hikari pool был `50` на pod, значит 40 pod-ов могли открыть до 2000 DB connections;

- DB была реальным bottleneck, а не app CPU.

Как проверяли:

| Проверка           | Что увидели                                    |
| ------------------ | ---------------------------------------------- |
| `pg_stat_activity` | Много active queries и lock waits              |
| Hikari metrics     | `active=max`, `pending` растёт                 |
| RED metrics        | RPS растёт, goodput падает, p99 взрывается     |
| Dependency metrics | Payment API отвечает медленнее и throttles     |
| Access logs        | Повторные одинаковые checkout requests         |
| Load test replay   | При 2k RPS DB становится bottleneck раньше app |

Root cause: capacity считали по app RPS, но не по end-to-end dependency budget. Сервис масштабировался горизонтально, но каждый pod добавлял pressure на DB и payment provider. Autoscaling увеличил нагрузку на bottleneck.

Фикс:

1. Ограничили DB pool per pod с `50` до `12`, чтобы не убивать DB connection storm-ом.

2. Добавили front-door rate limiting для checkout по user/session/idempotency key.

3. Ввели idempotency key для checkout submit.

4. Настроили retry policy: capped exponential backoff + jitter, retry только на safe transient errors.

5. Вынесли часть read-heavy данных в Redis с prewarm перед акцией.

6. Оптимизировали два запроса и добавили partial index.

7. Добавили bulkhead на payment dependency.

8. Пересчитали capacity: не «pod RPS», а `checkout capacity = min(app, DB, payment, queue, external APIs)`.

Новая модель:

```text

peak checkout RPS target = 2 500

DB queries per checkout = 3 after optimization

avg DB time = 12 ms

concurrent DB work = 2 500 × 3 × 0.012 = 90 busy connections

safe DB pool budget = 160 total connections

pods = 16

pool per pod = 10

payment provider hard limit = 1 200 RPS

sync payment calls limited to 1 000 RPS

overflow path = async reservation + payment pending state

```

Как предотвратили повтор:

- сделали capacity review обязательным перед marketing events;

- добавили runbook с capacity envelope: max RPS, max DB connections, max payment calls/sec;

- добавили synthetic load test profile для checkout;

- сделали dashboard: goodput, rejected RPS, DB pool pending, retry rate, cache hit ratio, dependency concurrency;

- добавили alert не только на error rate, но и на saturation: queue depth, pool pending, lag, p99/p50 ratio.

> [!DANGER]

> Главный урок: autoscaling stateless layer может ухудшить инцидент, если bottleneck ниже — DB, queue partition, external API, lock, single hot key.

---

## Что упускают на Middle, но обязаны знать на Senior

### 1. Capacity считается по bottleneck chain, а не по одному сервису

Middle: «один pod держит 200 RPS, значит 10 pod-ов держат 2000 RPS».

Senior: «проверяем app CPU, DB, connection pools, dependency limits, cache hit ratio, queue partitions, network, failure reserve. Итоговая capacity — minimum across the chain».

### 2. Средний RPS не защищает от пика

Average RPS нужен только как sanity check. Реальная модель использует peak factor, seasonality, launch spikes, batch windows, cron jobs, retries и failover.

### 3. Latency создаёт concurrency

Если downstream latency выросла с 20 ms до 200 ms, при том же RPS in-flight work вырос в 10 раз. Это забивает threads, DB pools, HTTP pools и memory.

### 4. Retry amplification надо считать как нагрузку

Retries не бесплатны. При overload они часто превращают 1 request в 2-4 attempts и добивают dependency. Capacity model должна учитывать retry budget, jitter, deadlines и idempotency.

### 5. Connection pool — это backpressure boundary

Pool не надо «делать большим, чтобы быстрее». Он ограничивает concurrent pressure на DB/dependency. Если pool pending растёт — это signal saturation, а не повод сразу увеличить pool.

### 6. Cache меняет не только latency, но и failure mode

Cache hit ratio 95% означает, что при cache outage DB может получить 20x нагрузку. Capacity должна включать cold-cache и cache-degraded scenario.

### 7. Storage capacity — это не только table size

Indexes, WAL, replication, backups, bloat, compaction/vacuum и retention jobs часто важнее raw data size.

### 8. Autoscaling не мгновенный и не универсальный

HPA работает по запаздывающим метрикам. Он не решает DB locks, hot partitions, cold starts, connection storms, slow dependencies и p99 latency от queueing.

---

## Типичные ошибки и антипаттерны

### 1. Считать только average RPS

Плохо:

```text

10M requests/day / 86 400 = 116 RPS

берём 2 pod-а по 100 RPS, нормально

```

Почему ломается: реальный peak может быть `avg × 10`, плюс retries, cache miss storm, batch jobs и deploy overlap.

Лучше:

```text

avg RPS = 116

peak factor = 8

peak RPS = 928

headroom = 1.5

failure reserve = 1.5

required tested capacity ≈ 2 088 RPS

```

### 2. Масштабировать app, когда bottleneck в DB

Плохо:

```yaml

replicas: 50

hikari:

  maximumPoolSize: 50

```

Это может открыть до 2500 DB connections. Для PostgreSQL/Oracle/MySQL это часто хуже, чем меньшее число connections с нормальным queueing в app.

Лучше:

```yaml

replicas: 20

hikari:

  maximumPoolSize: 10

  connectionTimeout: 300ms

```

И отдельно считать total DB connection budget.

### 3. Не считать payload и network

Плохо:

```text

5000 RPS звучит немного

```

Если response `1 MB`, это уже:

```text

5000 MB/s ≈ 5 GB/s egress before overhead

```

Network, serialization CPU, TLS, compression и client time become bottleneck.

### 4. Делать retries без общего deadline

Плохо:

```java

package demo;



public class BadRetry {

    public String call(RemoteClient client) {

        RuntimeException last = null;

        for (int i = 0; i < 5; i++) {

            try {

                return client.get();

            } catch (RuntimeException e) {

                last = e;

            }

        }

        throw last;

    }

}



interface RemoteClient {

    String get();

}

```

Почему ломается: 5 attempts × timeout может превратить один пользовательский request в длинный backend request, который переживает client timeout и продолжает жечь capacity.

Лучше: deadline, backoff, jitter, retry только safe errors, idempotency.

### 5. Считать Kafka consumers без partitions

Плохо:

```text

нужно больше throughput => ставим 100 consumers

```

Если topic имеет 12 partitions, в одной consumer group активно читать будут максимум 12 consumers. Остальные будут idle.

### 6. Игнорировать cold start и cache warmup

Плохо:

```text

Redis hit ratio 98%, DB почти не нагружена

```

После Redis flush, deploy или failover DB может получить `50x` read amplification. Нужен cold-cache load test и fallback strategy.

### 7. Увеличивать thread pool без анализа CPU/IO

Плохо:

```java

package demo;



import java.util.concurrent.ExecutorService;

import java.util.concurrent.Executors;



public class BadExecutorConfig {

    ExecutorService executor = Executors.newFixedThreadPool(1000);

}

```

Почему ломается: если работа CPU-bound, 1000 threads на 8 cores создают context switching. Если работа IO-bound, они могут забить memory, DB pool и downstream.

Лучше: считать concurrency по latency/RPS и ограничивать downstream resources.

### 8. Не различать accepted RPS и goodput

Плохо: смотреть только ingress RPS и радоваться, что сервис «принимает 10k RPS».

Правильно: смотреть successful completed requests within SLO. Goodput важнее throughput.

---

## Практика руками

### 1. Capacity spreadsheet для API

Возьми любой сервис и сделай таблицу:

| Input                    | Значение |
| ------------------------ | -------: |
| DAU                      |    `...` |
| Calls/user/day           |    `...` |
| Read/write ratio         |    `...` |
| Peak factor              |    `...` |
| Payload request/response |    `...` |
| p95 latency target       |    `...` |
| DB calls/request         |    `...` |
| Avg DB time              |    `...` |
| Headroom                 |    `...` |
| Failure reserve          |    `...` |

Проверяемый результат: `avg RPS`, `peak RPS`, `required RPS`, `in-flight requests`, `DB connection budget`, `network MB/s`.

### 2. Java-калькулятор capacity

Собери и запусти:

```java

package demo;



public class CapacityCalculator {

    public static void main(String[] args) {

        Workload workload = new Workload(

                1_000_000,

                20,

                6.0,

                0.200,

                1.4,

                1.5,

                2,

                0.015,

                0.70

        );



        Estimate estimate = estimate(workload);

        System.out.println(estimate);

    }



    static Estimate estimate(Workload w) {

        double opsPerDay = w.dau() * w.callsPerUserPerDay();

        double avgRps = opsPerDay / 86_400.0;

        double peakRps = avgRps * w.peakFactor();

        double requiredRps = peakRps * w.headroomFactor() * w.failureFactor();

        double inFlight = requiredRps * w.latencySeconds();

        double dbBusyConnections = requiredRps * w.dbTouchRatio() * w.dbCallsPerRequest() * w.avgDbSeconds();

        return new Estimate(avgRps, peakRps, requiredRps, inFlight, dbBusyConnections);

    }



    record Workload(

            long dau,

            int callsPerUserPerDay,

            double peakFactor,

            double latencySeconds,

            double headroomFactor,

            double failureFactor,

            int dbCallsPerRequest,

            double avgDbSeconds,

            double dbTouchRatio

    ) {

    }



    record Estimate(

            double avgRps,

            double peakRps,

            double requiredRps,

            double inFlightRequests,

            double dbBusyConnections

    ) {

    }

}

```

Проверяемый результат: числа можно сравнить с ручным расчётом.

### 3. Load test step profile

Напиши `k6`/Gatling/JMeter тест: 100 RPS → 300 → 600 → 1000 → 1500. На каждом шаге держи 5-10 минут.

Проверяемый результат:

- где p95 начинает резко расти;

- где p99 отрывается от p95;

- где error rate > 1%;

- где CPU/DB pool/queue saturation достигает лимита;

- какой goodput на SLO.

### 4. Cold-cache test

Очисти Redis/local cache в тестовом окружении и запусти load profile.

Проверяемый результат:

- DB QPS amplification;

- cache fill rate;

- p95/p99 на miss storm;

- есть ли request coalescing;

- выживает ли DB.

### 5. DB pool experiment

Запусти один и тот же load test с Hikari pool `5`, `10`, `30`, `100`.

Проверяемый результат: график `pool pending`, DB CPU, query latency, app latency. Цель — увидеть, что большой pool не всегда быстрее.

### 6. Retry amplification test

Сделай mock downstream, который начинает отвечать медленно или 503 после 500 RPS. Включи/выключи retry + jitter.

Проверяемый результат: effective downstream attempts/sec, p99, error rate, recovery time.

---

## Interview questions

1. Как бы ты оценил capacity для API с 5 млн DAU и 30 запросами на пользователя в день?

2. Почему average RPS может быть опасной метрикой для capacity planning?

3. Как применить Little's Law к sizing thread pool или connection pool?

4. Почему увеличение количества pod-ов может ухудшить состояние DB?

5. Как считать storage growth для таблицы событий на 1 год retention?

6. Что такое goodput и почему он важнее raw throughput?

7. Как учесть retry storm в capacity estimate?

8. Как оценить Kafka partitions и consumer capacity?

9. Что проверять в load test, кроме p95 latency?

10. Как capacity model меняется при потере одной availability zone?

---

## 50 follow-up questions

1. Какие assumptions ты назовёшь перед расчётом capacity?

2. Как перевести DAU в RPS?

3. Почему `requests/day / 86400` недостаточно?

4. Как выбрать peak factor, если production metrics ещё нет?

5. Что делать, если маркетинг не знает ожидаемый peak?

6. Как считать read/write ratio?

7. Как считать payload bandwidth?

8. Как учитывать compression?

9. Как считать TLS/serialization CPU overhead?

10. Как понять, что сервис CPU-bound?

11. Как понять, что сервис IO-bound?

12. Как понять, что bottleneck в DB?

13. Почему p99 важнее average latency?

14. Что такое capacity knee point?

15. Как определить saturation по метрикам?

16. Чем utilization отличается от saturation?

17. Почему 90% CPU может быть плохим для online API?

18. Как выбрать target CPU utilization?

19. Как считать required cores через CPU ms/request?

20. Как считать in-flight requests через Little's Law?

21. Как Little's Law помогает sizing executor?

22. Почему thread pool не должен быть намного больше downstream pool?

23. Как считать Hikari pool size?

24. Почему большой DB pool может ухудшить latency?

25. Как учитывать transaction duration?

26. Как locks влияют на capacity?

27. Как `SELECT FOR UPDATE` меняет capacity?

28. Как считать storage/day?

29. Почему indexes могут быть больше raw data?

30. Как WAL/binlog влияет на disk capacity?

31. Как replication factor влияет на storage и network?

32. Как backup retention влияет на cost?

33. Как partitioning помогает retention capacity?

34. Как считать Kafka retention storage?

35. Как выбрать Kafka partition count?

36. Почему consumers > partitions не увеличивают throughput?

37. Как считать consumer lag recovery time?

38. Как batch size влияет на throughput и latency?

39. Как cache hit ratio влияет на DB capacity?

40. Что произойдёт при Redis outage?

41. Как провести cold-cache load test?

42. Как retries увеличивают effective load?

43. Что такое retry budget?

44. Почему jitter важен при overload?

45. Как admission control связан с capacity?

46. Когда лучше load shedding, а не autoscaling?

47. Почему HPA может не спасти при резком spike?

48. Как учитывать rolling deployment в capacity?

49. Как считать N+1 / AZ failure reserve?

50. Какие графики ты покажешь после capacity test?

---

## Шпаргалка на 30 секунд

- Сначала workload: DAU, actions/user/day, read/write, peak factor, payload, retention, SLO.

- `avg RPS = ops/day / 86400`, но sizing делать по `peak RPS × headroom × failure reserve × growth`.

- Little's Law: `concurrency = throughput × latency`; latency spikes мгновенно раздувают in-flight work.

- Итоговая capacity = minimum across app, DB, cache, queue, network, external dependencies.

- Не увеличивай pod/thread/DB pool без bottleneck analysis; можно усилить pressure на слабое место.

- Проверяй модель load test-ом: step, spike, soak, cold-cache, failover, retry storm.

---

## Что почитать дальше

### Англоязычные источники

1. [Google SRE Workbook — Managing Load](https://sre.google/workbook/managing-load/) — практичный взгляд на overload, load management и защиту production-систем.

2. [Google SRE Book — Testing for Reliability](https://sre.google/sre-book/testing-reliability/) — зачем stress/load testing нужен для уверенности в capacity, а не для красивых графиков.

3. [Google SRE Book — Production Services: Best Practices](https://sre.google/sre-book/service-best-practices/) — про load testing вместо традиции и resource-to-capacity ratio.

4. [Brendan Gregg — Performance Analysis Methodology](https://www.brendangregg.com/methodology.html) — методичный подход к performance/capacity: instrument, monitor, characterize, predict.

5. [Brendan Gregg — USE Method](https://www.brendangregg.com/usemethod.html) — быстрый способ найти bottleneck через utilization, saturation, errors.

6. [AWS Well-Architected — Performance Efficiency Pillar](https://docs.aws.amazon.com/wellarchitected/latest/framework/performance-efficiency.html) — как AWS формулирует efficient resource usage, scaling и performance trade-offs.

7. [AWS Builders Library — Timeouts, retries, and backoff with jitter](https://builder.aws.com/content/3EumjoZascWd1oZiEgL8ORlv3qE/timeouts-retries-and-backoff-with-jitter) — почему retries надо считать как нагрузку.

8. [AWS Builders Library — Using load shedding to avoid overload](https://builder.aws.com/content/3Eun1EEyX6p2e3VYNyRLSJzLuMV/using-load-shedding-to-avoid-overload) — как controlled rejection спасает goodput при перегрузе.

9. [Kevin Sookocheff — Using Little's Law to Measure System Performance](https://sookocheff.com/post/modeling/littles-law/) — короткое объяснение применения Little's Law к software systems.

### Русскоязычные ресурсы

1. [Хабр — поиск по “Little's Law производительность”](https://habr.com/ru/search/?q=Little%27s%20Law%20%D0%BF%D1%80%D0%BE%D0%B8%D0%B7%D0%B2%D0%BE%D0%B4%D0%B8%D1%82%D0%B5%D0%BB%D1%8C%D0%BD%D0%BE%D1%81%D1%82%D1%8C&target_type=posts&order=relevance) — полезно для русских объяснений queueing/concurrency, но конкретные статьи проверяй по дате и автору.

2. [Хабр — поиск по “capacity planning highload”](https://habr.com/ru/search/?q=capacity%20planning%20highload&target_type=posts&order=relevance) — кейсы про highload-планирование, лимиты и инфраструктуру.

3. [YouTube — HighLoad Channel](https://www.youtube.com/@HighLoadChannel) — доклады HighLoad++ по performance, scaling, databases, observability.

4. [YouTube — JUG.ru](https://www.youtube.com/@JUGru) — Java/Spring/JVM-доклады, полезные для связи capacity с JVM, GC, threads и production diagnostics.

5. [YouTube — TechTrain / Ontico](https://www.youtube.com/@OnticoRu) — русскоязычные доклады по architecture, load testing, observability и backend performance.

> [!WARNING]

> Для русских ресурсов лучше сохранять конкретные понравившиеся доклады отдельными ссылками после просмотра. У Хабра и YouTube качество сильно зависит от автора, года и контекста.

---

## Недостающие смежные темы

- Load Testing Strategy — как проектировать профиль нагрузки, проверять SLO и находить knee point.

- [[12_Observability_Production/Observability Master Map|Observability Master Map]] — без RED/USE metrics capacity невозможно подтвердить.

- Kubernetes Autoscaling — HPA/VPA/KEDA, scale-up delay, pod disruption budget, cold starts.

- JVM Performance and GC — CPU ms/request, allocation rate и GC напрямую влияют на capacity.

- Connection Pooling — Hikari, HTTP client pools, DB pool sizing и backpressure boundaries.

- Load Shedding and Admission Control — controlled overload вместо cascading failure.

- Cost Estimation — Senior/Lead должен связывать capacity с unit economics.

- Queueing Theory Basics — Little's Law, saturation, queue time, tail latency.
