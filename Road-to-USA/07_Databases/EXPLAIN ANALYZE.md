---
type: skill
area: Databases
level: senior
status: weak
current_score: 2
target_score: 4
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - databases
related:
---

---

# EXPLAIN ANALYZE

## TL;DR

`EXPLAIN ANALYZE` в PostgreSQL — это рентген реального выполнения SQL-запроса: planner показывает выбранный план, executor реально выполняет запрос и добавляет фактические `actual time`, `actual rows`, `loops`, а с `BUFFERS` — ещё и картину I/O.

Главное Senior-понимание: план читают не сверху вниз как текст, а как дерево выполнения снизу вверх; ищут не «почему не используется индекс», а где сломались cardinality estimates, где лишние loops, где I/O, sort spill, wrong join strategy или lock/wait вне самого плана.

Версия в этой заметке: PostgreSQL 16–18. Для MySQL/Oracle/SQL Server есть похожие инструменты, но синтаксис, cost model и вывод отличаются — здесь фокус именно PostgreSQL.

---

## Mental model

Представь склад с диспетчером, рабочими и маршрутным листом.

`EXPLAIN` — это диспетчер до начала работы смотрит на карту склада, каталоги, статистику и говорит: «думаю, быстрее идти так». Это прогноз. Он может ошибиться, если каталог устарел, коробки лежат не там, данных стало больше или фильтр оказался намного селективнее/хуже, чем казалось.

`EXPLAIN ANALYZE` — это когда рабочие реально пошли по маршруту с секундомерами, счётчиками коробок и отметками, сколько раз они возвращались к одной и той же полке. После выполнения у тебя есть не только план, но и факт: сколько строк реально пришло, сколько раз выполнялся узел, сколько страниц читалось из cache/disk, были ли временные файлы, сколько времени ушло на планирование и выполнение.

Где метафора ломается так же, как PostgreSQL:

> [!warning] Где обычно ошибаются

> - Диспетчер выбирает маршрут по статистике, а не по твоему намерению — stale statistics дают плохой план.

> - Секундомер на каждом рабочем замедляет работу — `TIMING ON` может давать overhead, поэтому иногда нужен `TIMING OFF`.

> - Один рабочий может ходить к полке 1000 раз — `loops` превращает дешёвый inner node в реальную катастрофу.

> - Если груз уже лежит у ворот, поездка кажется дешёвой — warm cache может обмануть разовый замер.

> - Если ты проверяешь маршрут для `UPDATE`, рабочие реально переставят коробки — `EXPLAIN ANALYZE` выполняет DML.

---

## Как это работает внутри

### Что делает PostgreSQL

```mermaid

flowchart TD

    A[SQL text from app] --> B[Parse]

    B --> C[Rewrite]

    C --> D[Planner / Optimizer]

    D --> E[Plan tree]

    E --> F{EXPLAIN only?}

    F -->|Yes| G[Show estimated plan]

    F -->|No, ANALYZE| H[Executor runs query]

    H --> I[Collect actual time / rows / loops]

    I --> J[Optional: BUFFERS / WAL / SETTINGS / VERBOSE]

    J --> K[Show estimated + actual plan]

```

PostgreSQL получает SQL, парсит его, применяет rewrite rules, строит несколько вариантов плана и выбирает самый дешёвый по cost model. `EXPLAIN` показывает выбранный план без выполнения запроса. `EXPLAIN ANALYZE` запускает executor, выполняет запрос и добавляет фактическую статистику.

> [!danger] Безопасность DML

> `EXPLAIN ANALYZE SELECT ...` безопасен по данным, но `EXPLAIN ANALYZE UPDATE/DELETE/INSERT ...` реально меняет данные. Для проверки DML используй transaction wrapper:

```sql

BEGIN;

EXPLAIN (ANALYZE, BUFFERS)

UPDATE orders SET status = 'ARCHIVED' WHERE created_at < now() - interval '1 year';

ROLLBACK;

```

---

### Базовая команда, которую реально использовать

Для production-разбора почти всегда начинай так:

```sql

EXPLAIN (ANALYZE, BUFFERS, VERBOSE, SETTINGS)

SELECT ...;

```

Если запрос очень быстрый или node-level timing даёт overhead:

```sql

EXPLAIN (ANALYZE, BUFFERS, TIMING OFF, SUMMARY ON)

SELECT ...;

```

Для визуализаторов и автоматического сравнения:

```sql

EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON)

SELECT ...;

```

> [!tip] Практическое правило

> Если ты смотришь только `Execution Time`, ты почти ничего не понял. Минимальный набор для Senior: `actual rows vs estimated rows`, `loops`, join type, scan type, `Buffers`, sort/hash memory, temp read/write, planning/execution time.

---

### Что означает строка плана

Пример:

```text

Nested Loop  (cost=0.84..1250.42 rows=10 width=48) (actual time=0.071..42.388 rows=120 loops=1)

  ->  Index Scan using idx_orders_user_id on orders o  (cost=0.42..240.12 rows=10 width=24) (actual time=0.041..2.233 rows=120 loops=1)

        Index Cond: (user_id = 42)

        Buffers: shared hit=180 read=12

  ->  Index Scan using idx_payments_order_id on payments p  (cost=0.42..101.02 rows=1 width=24) (actual time=0.019..0.321 rows=1 loops=120)

        Index Cond: (order_id = o.id)

        Buffers: shared hit=780 read=90

Planning Time: 1.421 ms

Execution Time: 42.661 ms

```

| Поле                | Что значит                                   | Как читать на Senior                                 |
| ------------------- | -------------------------------------------- | ---------------------------------------------------- |
| `cost=start..total` | Оценочная стоимость, не миллисекунды         | Сравнивает планы внутри planner, не равна real time  |
| `rows` до `actual`  | Оценка количества строк                      | Большое расхождение ломает join order и scan choice  |
| `width`             | Средний размер строки в байтах               | Влияет на sort/hash/memory/I/O                       |
| `actual time=a..b`  | Фактическое время первого/всех rows для узла | Время показывается per loop; смотри вместе с `loops` |
| `actual rows`       | Фактические строки, возвращённые узлом       | При `loops > 1` это среднее per loop                 |
| `loops`             | Сколько раз выполнялся узел                  | Главный источник скрытой цены в nested loop          |
| `Buffers`           | Страницы shared/local/temp cache/read/write  | Показывает I/O, которого не видно по одному timing   |
| `Planning Time`     | Время построения плана                       | Не включает parsing/rewrite                          |
| `Execution Time`    | Полное время выполнения executor             | Смотри вместе с клиентским latency, locks и network  |

---

### Как читать дерево плана

План — дерево. Вложенные узлы поставляют строки родителям. Читать нужно снизу вверх: сначала scan/filter, потом join/aggregate/sort, потом limit/final projection.

```mermaid

flowchart BT

    A[Index Scan orders] --> C[Nested Loop]

    B[Index Scan payments per order] --> C

    C --> D[Sort]

    D --> E[Limit]

```

Алгоритм чтения:

1. Найди root node и `Execution Time`.

2. Иди к самым глубоким scan nodes.

3. Сравни `estimated rows` и `actual rows` на каждом узле.

4. Умножай `actual rows` и `actual time` на `loops`, когда loop больше 1.

5. Ищи самый дорогой участок не только по времени, но и по `Buffers read`, `temp read/write`, `Rows Removed by Filter`.

6. Проверь, где план стал плохим: scan, join, sort, aggregate, CTE/materialization, parallelism, stale statistics.

> [!info] Простая диагностика

> Если estimate ошибся в 10–100 раз — сначала думай про statistics, correlation, skew, composite predicates, outdated `ANALYZE`, extended statistics. Индекс может быть вообще не первой проблемой.

---

### EXPLAIN vs EXPLAIN ANALYZE

| Команда                      |     Выполняет запрос |      Показывает факт | Риск                         | Когда использовать                                    |
| ---------------------------- | -------------------: | -------------------: | ---------------------------- | ----------------------------------------------------- |
| `EXPLAIN SELECT ...`         |                  Нет |                  Нет | Безопасно, но только прогноз | Быстро понять выбранный план                          |
| `EXPLAIN ANALYZE SELECT ...` |                   Да |                   Да | Нагрузка на БД               | Реально найти bottleneck                              |
| `EXPLAIN ANALYZE UPDATE ...` |                   Да |                   Да | Меняет данные                | Только внутри `BEGIN` + `ROLLBACK` или на тестовой БД |
| `EXPLAIN (FORMAT JSON)`      | Зависит от `ANALYZE` | Зависит от `ANALYZE` | Машинный вывод               | Визуализаторы, diff планов, tooling                   |

---

### Основные scan nodes

| Узел                | Что делает                                          | Когда нормален                                      | Красный флаг                                                |
| ------------------- | --------------------------------------------------- | --------------------------------------------------- | ----------------------------------------------------------- |
| `Seq Scan`          | Читает таблицу целиком                              | Маленькая таблица или нужно много строк             | Большая таблица + селективный фильтр + много `Buffers read` |
| `Index Scan`        | Идёт по индексу и читает heap                       | Селективный lookup, нужны не только indexed columns | Много random heap fetches                                   |
| `Index Only Scan`   | Читает только индекс, если visibility map позволяет | Covering query, хорош для read-heavy                | `Heap Fetches` высокий — index-only фактически не only      |
| `Bitmap Index Scan` | Собирает bitmap подходящих TID                      | Средняя селективность, несколько условий            | Bitmap огромный, потом дорогой heap scan                    |
| `Bitmap Heap Scan`  | Читает heap по bitmap                               | Когда много строк, но не вся таблица                | `Recheck Cond`, много pages, плохая селективность           |

---

### Основные join nodes

| Узел          | Механика                             | Хорошо подходит                      | Типичная проблема                                      |
| ------------- | ------------------------------------ | ------------------------------------ | ------------------------------------------------------ |
| `Nested Loop` | Для каждой строки слева ищет справа  | Маленький outer + индекс справа      | Outer неожиданно большой, inner выполняется тысячи раз |
| `Hash Join`   | Строит hash table по одной стороне   | Большие наборы без подходящего order | Hash не влез в memory, batches/temp I/O                |
| `Merge Join`  | Идёт по двум отсортированным потокам | Уже есть order или хорошие индексы   | Дорогой sort перед join                                |

---

### Buffers: без этого план почти слепой

`BUFFERS` показывает работу с PostgreSQL pages, обычно 8 KB, но точный размер смотри через `SHOW block_size;`.

| Buffer field     | Что означает                                 | Как интерпретировать                                                      |
| ---------------- | -------------------------------------------- | ------------------------------------------------------------------------- |
| `shared hit`     | Страницы найдены в shared buffers            | Не disk read, но всё равно CPU/cache work                                 |
| `shared read`    | Страницы пришлось читать из storage/OS cache | I/O pressure или cold cache                                               |
| `shared dirtied` | Страницы изменены в памяти                   | Write path, dirty buffers                                                 |
| `shared written` | Страницы записаны на storage                 | Может указывать на write pressure/checkpoint effects                      |
| `temp read`      | Чтение временных файлов                      | Sort/hash не влез в memory                                                |
| `temp written`   | Запись временных файлов                      | Часто лечится query/index/work_mem, но не всегда тупым увеличением memory |
| `local hit/read` | Временные/local objects                      | Temp tables, session-local data                                           |

> [!warning] Buffers не равно «физический диск»

> `shared read` значит, что PostgreSQL не нашёл страницу в shared buffers. Страница могла прийти из OS page cache, а не с реального диска. Но для query tuning это всё равно важный сигнал: PostgreSQL вынужден тянуть страницы, которых нет в его buffer cache.

---

### Cost model: почему cost не миллисекунды

`cost` — абстрактная оценка planner. PostgreSQL сравнивает варианты: seq scan против index scan, nested loop против hash join, один join order против другого. Cost зависит от статистики, estimated rows, width, page count, CPU cost parameters, random/sequential page cost, parallel setup cost и других настроек.

| Ошибка                               | Почему это ошибка                                      | Правильная мысль                               |
| ------------------------------------ | ------------------------------------------------------ | ---------------------------------------------- |
| `cost=1000` значит 1000 ms           | Cost не время                                          | Это относительная цена для выбора плана        |
| Высокий cost всегда плохо            | Для большого запроса cost может быть высоким нормально | Смотри actual time, buffers, rows, loops       |
| Нужно заставить индекс               | Planner может знать, что seq scan дешевле              | Сначала проверь selectivity и cardinality      |
| Если план плохой, виноват PostgreSQL | Часто виноваты stats/schema/query shape                | Проверь statistics, indexes, predicates, joins |

---

### Cardinality estimation: сердце большинства проблем

Planner сначала оценивает, сколько строк вернёт каждый узел. Если он ошибся, дальше рушится всё: join order, join type, scan type, memory for hash/sort.

Пример красного флага:

```text

Index Scan using idx_orders_status on orders

  (cost=0.42..15.20 rows=5 width=80)

  (actual time=0.031..812.442 rows=450000 loops=1)

```

Оценка `rows=5`, факт `rows=450000`. Это не просто «медленный индекс». Это planner думал, что получит 5 строк, поэтому мог выбрать nested loop, который стал катастрофой.

Типовые причины:

| Причина                  | Симптом в плане                                               | Что проверить                                     |
| ------------------------ | ------------------------------------------------------------- | ------------------------------------------------- |
| Stale statistics         | estimates сильно мимо                                         | `ANALYZE`, autovacuum/analyze settings            |
| Skewed data              | один status/email/tenant даёт огромный хвост                  | most common values, histogram                     |
| Correlated columns       | по отдельности predicates селективны, вместе нет              | extended statistics                               |
| Function on column       | индекс не используется или estimate странный                  | expression index или переписать predicate         |
| Низкий statistics target | плохие estimates на skewed columns                            | `ALTER TABLE ... ALTER COLUMN ... SET STATISTICS` |
| Generic prepared plan    | план норм для среднего случая, плох для конкретного параметра | custom vs generic plans, parameter skew           |

---

### Java backend context

В Java медленный endpoint часто выглядит как «Spring тормозит», но root cause — SQL plan.

```mermaid

sequenceDiagram

    participant Client

    participant API as Spring Controller

    participant Svc as Service

    participant Repo as Repository/JDBC/JPA

    participant DB as PostgreSQL

    Client->>API: GET /orders?userId=42

    API->>Svc: findOrders()

    Svc->>Repo: query

    Repo->>DB: SELECT ...

    DB-->>Repo: slow result

    Repo-->>Svc: rows

    Svc-->>API: DTOs

    API-->>Client: p99 latency spike

```

Java-side checklist:

| Симптом                           | Что может быть в DB plan                  | Что проверить в Java                      |
| --------------------------------- | ----------------------------------------- | ----------------------------------------- |
| p95/p99 endpoint вырос            | Wrong join/scan, I/O, sort spill          | SQL из logs/tracing, bind parameters      |
| CPU в app высокий                 | N+1, слишком много rows, mapping overhead | Hibernate SQL log, fetch size, projection |
| DB CPU высокий                    | Seq scans, bad joins, aggregates          | `pg_stat_statements`, top queries         |
| DB I/O высокий                    | `shared read`, temp spills                | `EXPLAIN (ANALYZE, BUFFERS)`              |
| Pool exhausted                    | Slow queries держат connections           | Hikari metrics, active/idle/pending       |
| Разные клиенты видят разное время | Parameter skew/generic plans/cache        | Bind values, plan cache mode, tenant size |

---

## Senior answer (30-60 секунд на собесе)

`EXPLAIN ANALYZE` в PostgreSQL — это инструмент, который показывает выбранный planner-ом execution plan и фактическую статистику выполнения: time, rows, loops, а с `BUFFERS` ещё и чтение/запись страниц.

В production он нужен, чтобы не гадать, почему endpoint медленный, а увидеть конкретно: плохой scan, неправильный join strategy, неверные estimates, temp spill, I/O или N+1 на уровне приложения. Внутри PostgreSQL строит plan tree по статистике, а при `ANALYZE` реально выполняет запрос и собирает runtime counters по каждому узлу.

Ломается понимание обычно на том, что cost — не миллисекунды, план читается снизу вверх, `loops` надо учитывать, `EXPLAIN ANALYZE` реально выполняет DML, а одиночный прогретый замер может обмануть. Trade-off: это лучший локальный инструмент диагностики запроса, но он не показывает всю картину locks, network, app mapping, pool contention и production variance. Не стоит использовать его бездумно на тяжёлых write-запросах в production и нельзя делать вывод по одному plan без реальных bind parameters и нагрузки.

---

## Production case

Симптом: endpoint `GET /api/orders?tenantId=...&status=OPEN` начал давать p95 2.8 секунды вместо обычных 120 ms. CPU приложения был нормальный, Hikari pool начал уходить в `pending`, PostgreSQL CPU вырос до 85%, но memory и disk latency выглядели терпимо.

Гипотезы:

- N+1 в Hibernate после недавнего релиза;

- плохой индекс под `tenant_id/status/created_at`;

- stale statistics после bulk import;

- один крупный tenant ломает generic plan;

- lock wait из-за параллельного batch update.

Как проверяли:

1. Взяли точный SQL и bind parameters из tracing/logs.

2. Нашли queryid в `pg_stat_statements`.

3. Прогнали `EXPLAIN (ANALYZE, BUFFERS)` на staging snapshot с теми же параметрами.

4. Сравнили plan для маленького tenant и большого tenant.

5. Проверили `Rows Removed by Filter`, `actual rows` vs `rows`, `loops`, `Buffers`.

6. Проверили statistics по `tenant_id`, `status`, `created_at`.

Плохой фрагмент плана:

```text

Nested Loop  (cost=1.00..820.00 rows=20 width=160) (actual time=0.182..2381.441 rows=184220 loops=1)

  ->  Index Scan using idx_orders_status on orders o

        (cost=0.43..120.00 rows=30 width=96) (actual time=0.091..781.552 rows=184220 loops=1)

        Index Cond: (status = 'OPEN')

        Filter: (tenant_id = 'big-tenant'::uuid)

        Rows Removed by Filter: 2190000

        Buffers: shared hit=41002 read=18220

  ->  Index Scan using idx_customers_id on customers c

        (cost=0.57..20.00 rows=1 width=64) (actual time=0.006..0.007 rows=1 loops=184220)

        Index Cond: (id = o.customer_id)

        Buffers: shared hit=552660 read=8120

Execution Time: 2395.880 ms

```

Root cause: индекс по `status` казался planner-у дешёвым, потому что статистика недооценивала количество `OPEN` заказов у крупного tenant. Фактически PostgreSQL читал огромное количество строк по `status`, фильтровал по `tenant_id`, а потом делал 184k lookup-ов в `customers` через nested loop.

Фикс:

```sql

CREATE INDEX CONCURRENTLY idx_orders_tenant_status_created_at

ON orders (tenant_id, status, created_at DESC)

INCLUDE (customer_id, total_amount);



ANALYZE orders;

```

После фикса:

```text

Nested Loop  (cost=0.99..1450.00 rows=180000 width=160) (actual time=0.071..184.332 rows=184220 loops=1)

  ->  Index Scan using idx_orders_tenant_status_created_at on orders o

        (cost=0.43..980.00 rows=180000 width=96) (actual time=0.041..72.115 rows=184220 loops=1)

        Index Cond: ((tenant_id = 'big-tenant'::uuid) AND (status = 'OPEN'))

        Buffers: shared hit=12700 read=820

  ->  Memoize

        Cache Key: o.customer_id

        Hits: 178900  Misses: 5320

        -> Index Scan using idx_customers_id on customers c

Execution Time: 193.004 ms

```

Что добавили, чтобы не повторилось:

- slow query alert по `pg_stat_statements`: total time, mean time, p95 на уровне APM;

- regression test на план для критичного запроса через Testcontainers не как «строго такой же plan», а как guardrail: нет seq scan по большой таблице, нет `Rows Removed by Filter` выше порога;

- правило: для multi-tenant таблиц индексы проектируются с tenant discriminator в начале, если запрос почти всегда tenant-scoped;

- регулярный `ANALYZE` после bulk loads;

- ревью SQL с реальными bind values для больших tenant, а не только happy path.

---

## Что упускают на Middle, но обязаны знать на Senior

1. `cost` — не время, а относительная оценка planner. Senior не говорит «cost большой, значит плохо»; он сравнивает estimates с actual и ищет место, где planner начал ошибаться.

2. `loops` меняет всё. Узел с `actual time=0.05 ms` может быть проблемой, если он выполняется 500 000 раз внутри nested loop.

3. `BUFFERS` важнее, чем кажется. Два плана с похожим timing могут отличаться по I/O в 100 раз. Без `BUFFERS` ты не видишь, запрос CPU-bound, cache-bound или I/O-bound.

4. `EXPLAIN ANALYZE` показывает выполнение внутри DB, но не весь latency endpoint. Он не включает network to client, JSON serialization, Hibernate mapping, application lock contention, queueing в connection pool.

5. DML реально выполняется. Senior никогда не запускает `EXPLAIN ANALYZE DELETE ...` в production без transaction rollback, копии или точного понимания side effects.

6. Cardinality estimation — центральная тема. Большинство плохих планов начинается не с «нет индекса», а с неправильного `rows` estimate из-за статистики, skew, correlation или parameterized query.

7. Prepared statements и generic plans могут ломать performance на skewed данных. План, хороший для среднего tenant, может быть плохим для большого tenant.

8. План надо брать с реальными bind parameters и похожим cache state. `EXPLAIN` с выдуманными параметрами часто диагностирует не ту проблему.

---

## Типичные ошибки и антипаттерны

### 1. Смотреть только root Execution Time

Плохо:

```text

Execution Time: 4200 ms

```

Почему плохо: это не объясняет причину. Нужно найти узел, где время, rows, loops, buffers или temp I/O стали аномальными.

Правильная диагностика:

```text

Sort Method: external merge  Disk: 204800kB

Buffers: shared hit=12000 read=88000, temp read=54000 written=55000

```

Вывод: проблема может быть не «медленная БД», а sort spill из-за большого result set, плохого order/index или недостаточного `work_mem` для конкретного запроса.

---

### 2. Радоваться Index Scan без проверки rows/buffers

Плохо:

```text

Index Scan using idx_events_type on events

  (actual time=0.021..3100.220 rows=900000 loops=1)

  Buffers: shared hit=10000 read=160000

```

Почему плохо: index scan не магия. Если он возвращает огромную часть таблицы и делает много random heap fetches, seq scan или другой индекс могли быть дешевле.

Правильный вопрос: насколько селективен predicate и покрывает ли индекс реальные условия запроса?

---

### 3. Игнорировать Rows Removed by Filter

```text

Index Scan using idx_orders_created_at on orders

  Index Cond: (created_at > '2026-01-01')

  Filter: (tenant_id = '...' AND status = 'OPEN')

  Rows Removed by Filter: 1800000

```

Проблема: индекс помогает только по `created_at`, а реальные business predicates фильтруются после чтения большого объёма строк.

Частый фикс: composite index под реальный access pattern:

```sql

CREATE INDEX CONCURRENTLY idx_orders_tenant_status_created_at

ON orders (tenant_id, status, created_at DESC);

```

---

### 4. Лечить всё увеличением `work_mem`

Плохо:

```sql

ALTER SYSTEM SET work_mem = '512MB';

```

Почему плохо: `work_mem` может использоваться на sort/hash operation, не на query целиком. При concurrency это может взорвать memory.

Лучше:

```sql

BEGIN;

SET LOCAL work_mem = '128MB';

EXPLAIN (ANALYZE, BUFFERS)

SELECT ...;

ROLLBACK;

```

И только потом решать: индекс, переписывание запроса, уменьшение result set, keyset pagination, partial index, materialized view или локальная настройка для job.

---

### 5. Делать вывод по одному warm-cache прогону

Плохо: один раз прогнал `EXPLAIN ANALYZE`, получил 40 ms, решил, что всё отлично.

Почему плохо: данные могли быть в cache. В production после deploy, failover, batch job или pressure на shared buffers запрос может стать I/O-bound.

Лучше:

- смотреть `BUFFERS`;

- повторять несколько прогонов;

- сравнивать cold-ish и warm поведение на staging;

- смотреть `pg_stat_statements` за окно времени;

- не делать microbenchmark на пустой базе.

---

### 6. Оптимизировать ORM-запрос без реального SQL

Плохо:

```java

List<Order> orders = orderRepository.findByTenantIdAndStatus(tenantId, Status.OPEN);

```

Это не диагностируемо, пока ты не видишь реальный SQL, bind parameters и план.

Лучше: достать SQL из logs/APM, подставить реальные bind values и только потом делать `EXPLAIN (ANALYZE, BUFFERS)`.

```java

package demo;



import java.sql.Connection;

import java.sql.PreparedStatement;

import java.sql.ResultSet;

import java.util.UUID;

import javax.sql.DataSource;



public class ExplainRunner {

    private final DataSource dataSource;



    public ExplainRunner(DataSource dataSource) {

        this.dataSource = dataSource;

    }



    public void explainOrders(UUID tenantId) throws Exception {

        String sql = """

            EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)

            SELECT id, status, total_amount

            FROM orders

            WHERE tenant_id = ? AND status = ?

            ORDER BY created_at DESC

            LIMIT 100

            """;

        try (Connection connection = dataSource.getConnection();

             PreparedStatement statement = connection.prepareStatement(sql)) {

            statement.setObject(1, tenantId);

            statement.setString(2, "OPEN");

            try (ResultSet rs = statement.executeQuery()) {

                while (rs.next()) {

                    System.out.println(rs.getString(1));

                }

            }

        }

    }

}

```

---

### 7. Проверять план на маленькой dev-базе

Плохо: dev содержит 500 строк, production — 800 млн. Planner выбирает принципиально другой план.

Правильно:

- использовать production-like cardinality;

- загружать realistic distribution, а не только row count;

- тестировать big tenant / hot status / old partitions;

- использовать Testcontainers для smoke/regression, но не считать маленький контейнер заменой performance стенда.

---

## Практика руками

1. Создай таблицу `orders` на 1–5 млн строк с перекосом по `tenant_id` и `status`. Прогони `EXPLAIN` и `EXPLAIN (ANALYZE, BUFFERS)` для маленького и большого tenant. Проверяемый результат: разные estimates и разные планы.

2. Сделай индекс только на `status`, затем composite index `(tenant_id, status, created_at DESC)`. Сравни `Rows Removed by Filter`, `Buffers`, `Execution Time`. Проверяемый результат: после composite index фильтрация происходит в `Index Cond`, а не массово в `Filter`.

3. Спровоцируй sort spill: отсортируй большой result set при маленьком `work_mem`. Проверяемый результат: `Sort Method: external merge Disk: ...` и `temp read/written`.

4. Спровоцируй nested loop disaster: join большой outer table с inner index lookup. Проверяемый результат: inner node имеет маленькое время per loop, но огромный `loops`.

5. Проверь `Index Only Scan`: создай covering index с `INCLUDE`, выполни `VACUUM ANALYZE`, сравни `Heap Fetches`. Проверяемый результат: при хорошей visibility map heap fetches уменьшаются.

6. Через Java/JDBC выведи план с реальными bind parameters. Проверяемый результат: ты получаешь тот же plan shape, что и в psql, а не абстрактный запрос без параметров.

7. Найди топ-3 slow query через `pg_stat_statements`, выбери один, сними plan и напиши короткий RCA: symptom → bad node → root cause → fix → how to prevent.

---

## Interview questions

1. Чем `EXPLAIN` отличается от `EXPLAIN ANALYZE`?

2. Почему `cost` в плане PostgreSQL нельзя читать как миллисекунды?

3. Как читать plan tree: сверху вниз или снизу вверх? Почему?

4. Что означает `actual rows`, `rows` и `loops`?

5. Почему `Index Scan` может быть медленнее `Seq Scan`?

6. Что даёт `BUFFERS` и почему без него диагностика неполная?

7. Что такое `Rows Removed by Filter` и когда это красный флаг?

8. Почему planner может выбрать `Nested Loop` и ошибиться?

9. Чем `Hash Join` отличается от `Merge Join` и `Nested Loop`?

10. Что значит `Sort Method: external merge Disk: ...`?

11. Почему `EXPLAIN ANALYZE` опасно запускать для `UPDATE`/`DELETE`?

12. Как stale statistics проявляются в плане?

13. Как parameter skew влияет на prepared statements и generic plans?

14. Почему один и тот же запрос может иметь разный план на staging и production?

15. Что в плане не покажет lock wait или connection pool wait?

---

## 50 follow-up questions

1. Как понять, что проблема именно в cardinality estimation?

2. Что делать, если `rows=1`, а `actual rows=1000000`?

3. Почему planner недооценивает селективность двух correlated columns?

4. Когда нужны extended statistics?

5. Что такое `CREATE STATISTICS ... dependencies`?

6. Как проверить, что autovacuum/analyze не успевает?

7. Почему `ANALYZE` после bulk import может резко поменять plan?

8. Почему `Seq Scan` на большой таблице иногда нормален?

9. Что такое selectivity predicate?

10. Почему функция на колонке может мешать индексу?

11. Когда нужен expression index?

12. Когда partial index лучше composite index?

13. Почему порядок колонок в composite index важен?

14. Что значит covering index в PostgreSQL?

15. Чем `INCLUDE` columns отличаются от key columns в индексе?

16. Почему `Index Only Scan` всё равно делает `Heap Fetches`?

17. Как visibility map влияет на index-only scan?

18. Почему `Bitmap Heap Scan` появляется вместо обычного `Index Scan`?

19. Что означает `Recheck Cond`?

20. Что такое lossy bitmap?

21. Почему nested loop может быть нормальным для маленького outer input?

22. Как вычислить реальную цену inner node при `loops=50000`?

23. Почему hash join может уйти в batches?

24. Что означает temp read/write у hash join?

25. Почему merge join требует sort или ordered input?

26. Когда `LIMIT 100` реально ускоряет запрос, а когда нет?

27. Почему offset pagination становится медленной?

28. Как keyset pagination меняет план?

29. Почему `ORDER BY created_at DESC LIMIT 100` просит отдельный индекс?

30. Как понять, что сортировка spill-ится на диск?

31. Почему увеличение `work_mem` глобально опасно?

32. Как использовать `SET LOCAL work_mem` для одного job?

33. Что такое planning time и почему оно может быть большим?

34. Когда `Planning Time` важнее `Execution Time`?

35. Как partition pruning отражается в плане?

36. Почему запрос по partitioned table может сканировать слишком много partitions?

37. Что такое parallel query nodes?

38. Почему parallel query не всегда быстрее?

39. Как JIT может повлиять на план и latency?

40. Когда стоит отключать JIT для коротких OLTP-запросов?

41. Почему `BUFFERS shared hit` не значит «бесплатно»?

42. Чем PostgreSQL shared buffers отличаются от OS page cache?

43. Как cold cache и warm cache меняют вывод `EXPLAIN ANALYZE`?

44. Почему нельзя делать вывод по одному прогону?

45. Что такое generic plan у prepared statement?

46. Как Hibernate/JDBC prepared statements могут привести к неудачному generic plan?

47. Как получить реальный SQL с bind parameters из Spring/Hibernate?

48. Как связать slow endpoint trace с конкретным `pg_stat_statements` queryid?

49. Как написать regression test, который не ломается от малейшего изменения plan shape?

50. Какие оптимизации нельзя делать только по плану без понимания business access pattern?

---

## Шпаргалка на 30 секунд

- `EXPLAIN` = прогноз, `EXPLAIN ANALYZE` = реальное выполнение.

- Для диагностики используй `EXPLAIN (ANALYZE, BUFFERS)`, часто с `TIMING OFF` для меньшего overhead.

- Читай план снизу вверх: scan → join/filter → sort/aggregate → limit/root.

- Cost не миллисекунды; главный сигнал — `estimated rows` vs `actual rows`, `loops`, `Buffers`, temp I/O.

- `Index Scan` не всегда хорошо, `Seq Scan` не всегда плохо.

- DML с `EXPLAIN ANALYZE` реально меняет данные — используй `BEGIN` + `ROLLBACK`.

- План не показывает всё: locks, network, app mapping, pool wait и production variance смотри через observability.

---

## Что почитать дальше

1. [PostgreSQL Docs — EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html) — официальный синтаксис `EXPLAIN`, опции `ANALYZE`, `BUFFERS`, `WAL`, `TIMING`, `SUMMARY`, `FORMAT`.

2. [PostgreSQL Docs — Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html) — официальный разбор базового чтения планов, costs, rows, joins и примеров.

3. [PostgresPro Docs на русском — EXPLAIN](https://postgrespro.ru/docs/postgresql/current/sql-explain) — русскоязычная версия справки PostgreSQL, удобно сверять термины.

4. [PostgreSQL Wiki — Using EXPLAIN](https://wiki.postgresql.org/wiki/Using_EXPLAIN) — подборка визуализаторов, статей и докладов по чтению планов.

5. [Habr / PostgresPro — Индексы в PostgreSQL: последовательное сканирование](https://habr.com/ru/companies/postgrespro/articles/576980/) — хороший русский материал по scan nodes и тому, как планировщик думает о доступе к данным.

6. [Habr — Оптимизация запросов. Основы EXPLAIN в PostgreSQL](https://habr.com/ru/articles/203320/) — старый, но полезный вводный материал; читать с поправкой на версию PostgreSQL.

7. [pganalyze — EXPLAIN docs](https://pganalyze.com/docs/explain) — практическое объяснение узлов плана и типичных красных флагов.

8. [depesz — explain.depesz.com](https://explain.depesz.com/) — визуализатор текстовых планов; полезен для быстрого подсвета дорогих узлов.

9. [Dalibo — explain.dalibo.com](https://explain.dalibo.com/) — ещё один визуализатор планов, удобен для sharing и JSON-планов.

10. [YouTube — A beginners guide to EXPLAIN ANALYZE, Michael Christofides](https://www.youtube.com/watch?v=31EmOKBP1PY) — короткий англоязычный разбор разницы `EXPLAIN` и `EXPLAIN ANALYZE`.

11. [YouTube — Как работает EXPLAIN](https://www.youtube.com/watch?v=drnDr8M-W5M) — русскоязычный разбор чтения плана на примере.

12. [YouTube — Bruce Momjian, Explaining the Postgres Query Optimizer](https://www.youtube.com/watch?v=wLpcVM9qxV0) — сильный доклад про optimizer, полезен после базового понимания.

---

## Недостающие смежные темы

- [[07_Databases/PostgreSQL Indexes|PostgreSQL Indexes]] — без индексов `EXPLAIN ANALYZE` превращается в угадайку, а не диагностику.

- [[07_Databases/MVCC|MVCC]] — нужен для понимания visibility map, index-only scan, vacuum и долгих транзакций.

- [[07_Databases/Transaction Isolation|Transaction Isolation]] — планы не объясняют все эффекты конкурентного доступа, locks и snapshots.

- [[07_Databases/Locks and Deadlocks in DB|Locks and Deadlocks in DB]] — медленный запрос может ждать lock, а не реально выполнять scan/join.

- [[06_Spring_Enterprise/Hibernate N+1 Problem|Hibernate N+1 Problem]] — часто проблема не в одном плохом SQL, а в сотнях маленьких запросов.

- pg_stat_statements — production-вход в анализ: сначала найти топ query, потом читать план.

- PostgreSQL Vacuum Autovacuum — stale stats, bloat и visibility map напрямую влияют на планы.

- Database Observability — связывает планы с metrics, traces, logs, pool wait и SLO.
