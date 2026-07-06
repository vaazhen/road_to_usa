---
type: skill
area: System Design
level: senior
status: weak
current_score: 2
target_score: 4
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - system-design
related:
---

  - "[[08_Integration_Kafka_Redis/Redis Caching Patterns|Redis Caching Patterns]]"

  - "[[06_Spring_Enterprise/Spring Boot Autoconfiguration|Spring Boot Autoconfiguration]]"

  - "[[06_Spring_Enterprise/Spring Transactions|Spring Transactions]]"

  - "[[08_Integration_Kafka_Redis/Circuit Breaker Retry Timeout Backoff|Circuit Breaker Retry Timeout Backoff]]"

  - "[[07_Databases/Database Master Map|Database Master Map]]"

  - "[[09_System_Design/API Design|API Design]]"

  - "[[12_Observability_Production/Observability Master Map|Observability Master Map]]"

---

# Caching Strategy

## TL;DR

Caching Strategy — это не «поставить Redis, чтобы было быстрее», а решение: что именно кэшировать, где держать копию, сколько она может быть stale, как инвалидировать, как пережить cache miss/stampede и что будет при падении cache layer.

Senior-ответ начинается с business invariant: если старые данные ломают деньги, безопасность или доступ, cache не должен быть источником истины. Cache — это controlled staleness ради latency, throughput и защиты primary storage.

---

## Mental model

Представь аэропорт с табло вылетов.

Главная система аэропорта — это source of truth: расписание, посадка, задержки, gate changes. Табло в зале — cache. Пассажиры смотрят на табло, потому что это быстро и не перегружает главную систему тысячами одинаковых запросов.

Но табло — не реальность. Оно может отставать. Если gate изменился, табло нужно обновить. Если сеть между главной системой и табло упала, можно временно показывать старые данные с пометкой. Если все табло одновременно потеряют данные и начнут синхронно спрашивать центральную систему, она может лечь — это cache stampede.

Где метафора ломается как реальный cache:

- табло ускоряет чтение, но не должно решать, кому разрешён посадочный доступ — authorization нельзя строить на долгоживущем stale cache;

- разные терминалы могут видеть разные табло — local cache на разных app instances расходится;

- если табло показывает старый gate, это допустимо 10 секунд, но не 10 минут — нужен explicit staleness budget;

- если табло стало единственным местом, где есть данные, это уже не cache, а primary storage с плохим durability model;

- если обновлять все табло строго синхронно на каждое изменение, можно потерять пользу от cache и получить write amplification.

> [!NOTE]

> На Senior-собесе важно первым делом назвать не Redis/Caffeine/CDN, а допустимую устарелость данных: `0 ms`, `seconds`, `minutes`, `eventual`, `never stale`. От этого зависит вся стратегия.

---

## Как это работает внутри

Caching strategy состоит из 7 решений:

1. **Cache placement** — где стоит cache: client, CDN, gateway, app local, distributed Redis, DB/materialized view.

2. **Key design** — как формируется ключ и что входит в namespace/version/tenant/scope.

3. **Value model** — что именно хранится: raw entity, DTO, aggregate, permission snapshot, negative result.

4. **Freshness model** — сколько stale допустимо и как это выражается через TTL/invalidation/versioning.

5. **Fill strategy** — кто наполняет cache: request path, background job, write path, prewarm.

6. **Invalidation strategy** — кто удаляет/обновляет cache после изменения source of truth.

7. **Failure strategy** — что делать при miss storm, Redis down, hot key, serialization error, partial failure.

```mermaid

flowchart TD

  A[Request] --> B{Client/CDN cache hit?}

  B -->|yes| C[Return cached response]

  B -->|no| D{App local L1 hit?}

  D -->|yes| E[Return from Caffeine]

  D -->|no| F{Distributed L2 hit?}

  F -->|yes| G[Return from Redis and maybe fill L1]

  F -->|no| H[Load from source of truth]

  H --> I[Store with TTL/version/jitter]

  I --> J[Return response]

```

### Уровни cache

| Уровень         | Пример                                           | Зачем нужен                           | Главный риск                                           |
| --------------- | ------------------------------------------------ | ------------------------------------- | ------------------------------------------------------ |
| Client cache    | browser, mobile app                              | Убрать network round-trip             | Сложная invalidation, разные версии клиентов           |
| CDN/edge        | Cloudflare, Fastly, Akamai                       | Глобальная latency и разгрузка origin | Stale public content, cache poisoning                  |
| API gateway     | response cache, token introspection cache        | Защита backend от повторных запросов  | Путается user-specific и public cache                  |
| App local L1    | Caffeine, in-memory map                          | Микро-latency без network hop         | Несогласованность между replicas, memory pressure      |
| Distributed L2  | Redis, Memcached                                 | Shared cache между app instances      | Network dependency, hot keys, cluster failover         |
| Database-level  | materialized view, query result, index-only scan | Ускорение запросов ближе к данным     | Refresh cost, locks, stale aggregates                  |
| Domain snapshot | read model, CQRS projection                      | Быстрое чтение сложных агрегатов      | Это уже почти отдельная модель данных, не просто cache |

> [!WARNING]

> Если данные user-specific, ключ обязан включать scope: tenant, user, locale, currency, permissions version. `product:42` и `product:42:forUser:17` — разные классы данных.

### Основные patterns

| Pattern                | Read path                                                      | Write path                              | Когда использовать                            | Главный риск                       |
| ---------------------- | -------------------------------------------------------------- | --------------------------------------- | --------------------------------------------- | ---------------------------------- |
| Cache-aside            | App сначала читает cache, на miss читает source и кладёт cache | После write app evict/update cache      | Default для backend-сервисов                  | Stampede и stale после write       |
| Read-through           | App читает через cache provider, provider сам грузит source    | Зависит от provider                     | Когда cache layer зрелый и централизованный   | Скрытая сложность и vendor lock-in |
| Write-through          | Write синхронно идёт в DB и cache                              | Cache обновляется на write path         | Нужны свежие reads сразу после write          | Write latency и partial failure    |
| Write-behind           | Write попадает в buffer/cache, source обновляется async        | Async flush в DB                        | Высокий write throughput при tolerated lag    | Потеря данных, ordering, replay    |
| Refresh-ahead          | Background обновляет горячие ключи до expiry                   | Обычно read-driven или scheduled        | Hot keys с предсказуемым спросом              | Лишняя нагрузка на source          |
| Stale-while-revalidate | Expired value можно отдать stale, refresh async                | Refresh отдельно                        | Latency важнее абсолютной свежести            | Пользователь видит старые данные   |
| Negative caching       | Кэшируется “not found”                                         | Evict при создании entity               | Защита от repeated misses и cache penetration | Stale 404 после создания entity    |
| Request coalescing     | Только один loader на key, остальные ждут                      | Обычно read path                        | Защита от stampede                            | Lock contention, stuck loader      |
| Two-level cache        | L1 local + L2 Redis                                            | Инвалидация должна покрывать оба уровня | Ultra-low latency на hot reads                | L1 рассинхрон между nodes          |

### Cache-aside внутри

```mermaid

sequenceDiagram

  participant App

  participant Cache

  participant DB

  App->>Cache: GET product:v3:42

  Cache-->>App: miss

  App->>DB: SELECT product WHERE id=42

  DB-->>App: row

  App->>Cache: SET product:v3:42 value EX ttl+jitter

  App-->>App: return DTO

```

Cache-aside простой, потому что application контролирует логику. Но именно поэтому application отвечает за stampede protection, invalidation и fallback.

### Write + invalidation

Правильнее думать не «обновил БД и cache», а «изменил source of truth, затем сделал cache eventually consistent».

```mermaid

sequenceDiagram

  participant App

  participant DB

  participant Cache

  App->>DB: BEGIN

  App->>DB: UPDATE product SET price=200 WHERE id=42

  App->>DB: COMMIT

  App->>Cache: DEL product:v3:42

```

Если удалить cache до commit, другой request может увидеть miss, прочитать старое значение из DB и снова положить старое значение в cache. Поэтому eviction часто надо делать after commit.

> [!DANGER]

> `@CacheEvict` рядом с `@Transactional` требует понимания order of advisors. Если cache eviction случился до rollback/commit не в тот момент, можно получить stale или missing cache не по бизнес-правилам.

### TTL, jitter и soft TTL

TTL — это safety net, не полноценная invalidation. Хороший TTL выбирается из volatility данных и цены stale-ответа.

| Тип данных            | Пример                         |    TTL ориентир | Комментарий                               |
| --------------------- | ------------------------------ | --------------: | ----------------------------------------- |
| Static reference      | страны, валюты, справочники    |        часы/дни | Лучше versioned key и manual invalidation |
| Product details       | описание, фото, характеристики |     минуты/часы | Evict на update, TTL как страховка        |
| Price/availability    | цена, остатки                  |  секунды/минуты | Зависит от риска stale price              |
| Permissions           | роли, доступы                  |  секунды/минуты | Нужна invalidation на revoke              |
| Negative result       | entity not found               |         секунды | Длинный TTL ломает создание entity        |
| Aggregates            | dashboard counters             |  секунды/минуты | Часто подходит stale-while-revalidate     |
| External API response | FX rates, shipping quotes      | по SLA provider | Нужен fallback и observability            |

Jitter нужен, чтобы ключи не истекали синхронно:

```text

realTtl = baseTtl + random(0, jitter)

пример: 300s + random(0..60s)

```

Soft TTL отделяет “можно отдавать без refresh” от “нельзя отдавать вообще”:

| Поле             | Смысл                                                       | Пример     |
| ---------------- | ----------------------------------------------------------- | ---------- |
| `softTtl`        | После этого времени надо refresh, но value ещё можно отдать | 30 seconds |
| `hardTtl`        | После этого времени value нельзя отдавать                   | 5 minutes  |
| `refreshLockTtl` | Сколько живёт lock на rebuild                               | 5 seconds  |

### Stampede, avalanche, penetration

| Проблема          | Что происходит                               | Типичный симптом                 | Защита                                                     |
| ----------------- | -------------------------------------------- | -------------------------------- | ---------------------------------------------------------- |
| Cache stampede    | Горячий key истёк, тысячи запросов идут в DB | DB CPU spike, p99 растёт скачком | single-flight, lock, stale-while-revalidate, refresh-ahead |
| Cache avalanche   | Много keys истекает одновременно             | Волна miss по всему сервису      | TTL jitter, staggered warmup, bulk refresh limits          |
| Cache penetration | Запрашивают keys, которых нет в DB           | Постоянные misses бьют в DB      | negative caching, Bloom filter, validation/rate limit      |
| Hot key           | Один key получает огромный QPS               | Redis shard/network bottleneck   | local L1, replication, key sharding, request coalescing    |
| Overcaching       | Кэшируют всё подряд                          | Memory растёт, hit ratio низкий  | cache admission policy, metrics by cache name              |

### Eviction policy

Eviction — это что cache удаляет при memory pressure. TTL — когда key протухает по времени. Это разные механизмы.

| Policy/class    | Где встречается                      | Когда подходит                           | Риск                                 |
| --------------- | ------------------------------------ | ---------------------------------------- | ------------------------------------ |
| LRU             | Redis/Caffeine concept               | Недавние обращения предсказывают будущие | Плохо при scan-like workload         |
| LFU             | Redis/Caffeine-like algorithms       | Стабильные hot keys                      | Медленнее адаптация к новым hot keys |
| Size-based      | Caffeine `maximumSize/maximumWeight` | Защита heap                              | Нужно уметь оценивать weight         |
| Time-based      | `expireAfterWrite/access`, Redis TTL | Freshness window                         | Stampede без jitter                  |
| Manual eviction | `DEL`, `@CacheEvict`                 | Данные меняются событиями                | Можно забыть edge case               |
| No eviction     | Redis `noeviction`                   | Redis как datastore                      | Cache write errors вместо деградации |

### Serialization и schema evolution

| Формат             | Плюсы                     | Минусы                                | Когда брать                                 |
| ------------------ | ------------------------- | ------------------------------------- | ------------------------------------------- |
| JSON               | Читаемо, удобно debug     | Больше размер, медленнее              | Default для DTO-cache                       |
| Protobuf/Avro      | Compact, schema evolution | Нужно управлять schema                | Shared cache между сервисами                |
| Java serialization | Быстро включить           | Хрупко, небезопасно, плохо при deploy | Не использовать для production shared cache |
| String/primitive   | Просто и быстро           | Только простые значения               | Counters, ids, flags                        |
| Compressed JSON    | Меньше network/memory     | CPU overhead                          | Большие read-mostly payloads                |

> [!TIP]

> Добавляй version в key: `product:v4:{id}`. Это дешевле и безопаснее, чем массовый `SCAN + DEL` при изменении формата value.

### Spring Cache внутри

Spring Cache abstraction — это AOP-based методный cache. Метод реально вызывается только при miss. На hit возвращается value из cache provider.

```mermaid

sequenceDiagram

  participant Caller

  participant Proxy as Spring AOP Proxy

  participant Cache as CacheManager/Cache

  participant Target as Target Method

  Caller->>Proxy: getProduct(42)

  Proxy->>Cache: lookup key

  alt hit

    Cache-->>Proxy: cached value

  else miss

    Proxy->>Target: invoke method

    Target-->>Proxy: result

    Proxy->>Cache: put key=result

  end

  Proxy-->>Caller: value

```

Критичные связи:

- [[06_Spring_Enterprise/Spring AOP|Spring AOP]] — `@Cacheable` не работает при self-invocation;

- [[06_Spring_Enterprise/Spring Transactions|Spring Transactions]] — eviction/update должен учитывать commit/rollback;

- [[08_Integration_Kafka_Redis/Redis Caching Patterns|Redis Caching Patterns]] — distributed cache не заменяет consistency design;

- [[12_Observability_Production/Observability Master Map|Observability Master Map]] — без метрик cache становится guesswork.

---

## Senior answer (30-60 секунд на собесе)

Caching Strategy — это выбор controlled staleness: какие данные можно хранить как вторичную копию, где держать cache, какой TTL/invalidation использовать, как защищаться от stampede и как деградировать при падении cache.

В production cache нужен для снижения latency, разгрузки DB/remote API и сглаживания spikes, но он добавляет consistency bugs. Под капотом обычно есть key/value storage с TTL/eviction, read path с hit/miss/fill, write path с evict/update после изменения source of truth и observability по hit ratio, miss latency, hot keys, eviction rate.

Ломается на stale data, cache stampede, неверном key design, invalidation до commit, serialization несовместимости, hot keys и превращении Redis в hidden primary database. Trade-off: меньше latency и backend load, но больше complexity, memory cost и eventual consistency. Не стоит кэшировать correctness-critical решения без строгих гарантий, low-hit данные, персональные ответы без user/tenant scope и операции, где miss дороже, чем прямое чтение.

---

## Production case

Симптом: после релиза product-service p99 вырос с 90 ms до 4 секунд, PostgreSQL CPU ушёл в 95%, Redis hit ratio упал с 92% до 35%. Ошибка проявлялась волнами каждые 10 минут.

Гипотезы:

- деградация SQL-запроса;

- плохой индекс;

- Redis latency;

- network issue;

- рост traffic;

- GC pause на app instances.

Как проверяли:

- посмотрели `cache_hit_ratio` по cache name, а не общий Redis hit ratio;

- сравнили `miss_latency` и DB query count;

- открыли `pg_stat_statements` и увидели всплеск одного `SELECT product_details WHERE id = ?`;

- проверили TTL в Redis: популярные product keys были прогреты batch job-ом с одинаковым `TTL=600s`;

- в traces увидели, что на miss каждый app instance самостоятельно пересобирает один и тот же дорогой aggregate;

- на Redis не было проблемы: Redis честно отдавал miss.

Root cause: cache avalanche + stampede. Batch warmup положил 300k ключей с одинаковым TTL. Через 10 минут они начали истекать синхронно. Горячие keys одновременно пересобирались десятками replicas, каждая replica шла в DB.

Фикс:

1. Добавили TTL jitter: `600s + random(0..180s)`.

2. Для hot keys включили soft/hard TTL: stale value отдаётся до 5 минут, refresh идёт асинхронно.

3. Добавили request coalescing на уровне app для одного key.

4. Для distributed protection добавили Redis `SET lock NX PX`, но только как efficiency optimization, не как correctness lock.

5. Убрали массовый warmup одним batch-ом, сделали staggered warmup с rate limit.

6. Добавили метрики: hit/miss by cache name, loader concurrency, rebuild failures, stale served count, hot key sample.

Минимальный вариант single-flight внутри одного JVM instance:

```java

package demo.cache;



import java.time.Duration;

import java.util.Map;

import java.util.Optional;

import java.util.concurrent.CompletableFuture;

import java.util.concurrent.ConcurrentHashMap;

import java.util.function.Supplier;



public final class SingleFlightCache<K, V> {

    private final Map<K, CompletableFuture<V>> inFlight = new ConcurrentHashMap<>();

    private final RemoteCache<K, V> cache;



    public SingleFlightCache(RemoteCache<K, V> cache) {

        this.cache = cache;

    }



    public V get(K key, Duration ttl, Supplier<V> loader) {

        Optional<V> cached = cache.get(key);

        if (cached.isPresent()) {

            return cached.get();

        }



        CompletableFuture<V> future = inFlight.computeIfAbsent(key, ignored ->

            CompletableFuture.supplyAsync(() -> {

                try {

                    V value = loader.get();

                    cache.put(key, value, ttl);

                    return value;

                } finally {

                    inFlight.remove(key);

                }

            })

        );



        return future.join();

    }



    public interface RemoteCache<K, V> {

        Optional<V> get(K key);

        void put(K key, V value, Duration ttl);

    }

}

```

Что предотвратило повтор:

- alert на падение hit ratio по конкретному cache name;

- alert на рост loader concurrency и DB fallback rate;

- нагрузочный тест с cold cache и synchronized expiry;

- правило: любой новый cache обязан описать key, TTL, invalidation, fallback, metrics;

- runbook: что делать при Redis failover, hot key и stampede.

> [!SUCCESS]

> Главная победа была не в Redis lock, а в том, что команда перестала считать hit ratio единственной метрикой. Cache miss path стал first-class production path.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **Cache — это consistency trade-off, а не performance checkbox.**

   Middle говорит: “закэшируем и ускорим”. Senior спрашивает: “какая цена stale data, кто source of truth, какой staleness budget, как инвалидируем после rollback?”

2. **Hit ratio без контекста почти бесполезен.**

   95% hit ratio может скрывать 5% misses, которые убивают DB. Нужны miss QPS, miss latency, loader concurrency, hot keys, eviction rate и hit ratio по cache name/key class.

3. **Invalidation должна быть связана с transaction boundary.**

   Evict до commit может положить старое значение обратно. Evict после rollback может удалить корректный cache. Для критичных мест нужны after-commit hooks или outbox-style invalidation.

4. **Stampede — обязательный follow-up на Senior.**

   Нужно знать TTL jitter, single-flight, distributed lock, stale-while-revalidate, refresh-ahead, negative caching и rate limit на loader.

5. **Local cache и distributed cache решают разные задачи.**

   Caffeine даёт микро-latency, но каждый pod имеет свою копию. Redis даёт shared state, но добавляет network hop и отдельный failure mode. L1+L2 требует invalidation strategy.

6. **Key design — часть security.**

   Если в ключе нет tenant/user/permission/version scope, можно отдать чужие данные или старые permissions. Это не performance bug, а security incident.

7. **Cache capacity — это admission/eviction design.**

   Senior не кэширует “всё”. Он оценивает cardinality, payload size, QPS distribution, hot/cold ratio, eviction policy и memory fragmentation.

---

## Типичные ошибки и антипаттерны

### 1. Кэшировать персональный ответ без user/tenant scope

Плохо:

```java

package demo.cache;



import org.springframework.cache.annotation.Cacheable;

import org.springframework.stereotype.Service;



@Service

class DashboardService {

    @Cacheable(cacheNames = "dashboard", key = "#accountId")

    Dashboard getDashboard(long accountId, long userId) {

        return new Dashboard(accountId, userId);

    }

}



record Dashboard(long accountId, long userId) {}

```

Почему ломается: два пользователя одного account могут иметь разные permissions, currency, locale или feature flags. Key должен отражать то, что влияет на результат.

Лучше:

```java

package demo.cache;



import org.springframework.cache.annotation.Cacheable;

import org.springframework.stereotype.Service;



@Service

class DashboardService {

    @Cacheable(cacheNames = "dashboard", key = "#accountId + ':' + #userId + ':' + #permissionVersion")

    Dashboard getDashboard(long accountId, long userId, long permissionVersion) {

        return new Dashboard(accountId, userId, permissionVersion);

    }

}



record Dashboard(long accountId, long userId, long permissionVersion) {}

```

---

### 2. Evict до commit

Плохо:

```java

package demo.cache;



import org.springframework.cache.annotation.CacheEvict;

import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

class ProductService {

    @Transactional

    @CacheEvict(cacheNames = "products", key = "#id")

    void changePrice(long id, int price) {

        // update DB

        if (price < 0) {

            throw new IllegalArgumentException("price");

        }

    }

}

```

Почему ломается: порядок transaction/cache advisors надо проверять. Если eviction произошёл, а transaction откатилась, cache мог быть удалён без изменения source. Если другой request успеет заполнить cache старым значением между update и commit, получишь stale.

Надёжнее для критичных сценариев — after commit:

```java

package demo.cache;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;

import org.springframework.transaction.support.TransactionSynchronization;

import org.springframework.transaction.support.TransactionSynchronizationManager;



@Service

class ProductWriteService {

    private final ProductCache cache;



    ProductWriteService(ProductCache cache) {

        this.cache = cache;

    }



    @Transactional

    void changePrice(long id, int price) {

        // update DB

        TransactionSynchronizationManager.registerSynchronization(new TransactionSynchronization() {

            @Override

            public void afterCommit() {

                cache.evict(id);

            }

        });

    }

}



interface ProductCache {

    void evict(long id);

}

```

---

### 3. Один TTL для всех ключей

Плохо:

```java

Duration ttl = Duration.ofMinutes(10);

cache.put(key, value, ttl);

```

Почему ломается: batch warmup или массовая запись создают synchronized expiry. Потом все keys одновременно идут в source.

Лучше:

```java

package demo.cache;



import java.time.Duration;

import java.util.concurrent.ThreadLocalRandom;



final class TtlPolicy {

    Duration withJitter(Duration base, Duration maxJitter) {

        long extraMillis = ThreadLocalRandom.current().nextLong(maxJitter.toMillis() + 1);

        return base.plusMillis(extraMillis);

    }

}

```

---

### 4. `@Cacheable` на методе, который вызывается через `this`

Плохо:

```java

package demo.cache;



import org.springframework.cache.annotation.Cacheable;

import org.springframework.stereotype.Service;



@Service

class ReportService {

    String buildPage(long id) {

        return loadReport(id);

    }



    @Cacheable(cacheNames = "reports", key = "#id")

    String loadReport(long id) {

        return "report-" + id;

    }

}

```

Почему ломается: Spring Cache работает через [[06_Spring_Enterprise/Spring AOP|Spring AOP]]. Self-invocation не проходит через proxy, значит cache interceptor не сработает.

Лучше вынести cacheable method в отдельный bean или вызывать извне через proxy.

---

### 5. Кэшировать null/not found слишком долго

Плохо:

```java

@Cacheable(cacheNames = "users", key = "#id")

User getUser(long id) {

    return repository.findById(id).orElse(null);

}

```

Почему ломается: если пользователь появился через секунду, старый cached null может жить минуты. Negative caching нужен, но TTL должен быть коротким и отдельным от positive TTL.

---

### 6. Использовать Redis как hidden primary storage

Признаки:

- в Redis лежит единственная копия бизнес-состояния;

- потеря Redis означает потерю заказов/платежей;

- нет recovery/replay из durable source;

- eviction policy может удалить “важные” данные;

- backup/restore не проектировался как для primary DB.

Это уже не cache. Это database design decision.

---

### 7. Кэшировать ORM entity вместо DTO

Плохо:

```java

@Cacheable(cacheNames = "orders", key = "#id")

OrderEntity getOrder(long id) {

    return entityManager.find(OrderEntity.class, id);

}

```

Почему ломается: lazy proxies, Hibernate session boundary, serialization, schema evolution, accidental mutation. Для application cache обычно безопаснее кэшировать immutable DTO.

---

## Практика руками

1. **Сделать cache-aside с TTL jitter.**

   Напиши сервис `ProductReadService`, который сначала читает Redis, потом PostgreSQL, затем кладёт DTO в Redis с `baseTtl + random jitter`. Проверяемый результат: TTL разных ключей отличается.

2. **Воспроизвести cache stampede.**

   В Testcontainers подними PostgreSQL + Redis. Сделай 200 параллельных запросов на один cold key. Без single-flight DB loader вызовется ~200 раз. После single-flight — 1 раз на JVM instance.

3. **Проверить after-commit invalidation.**

   Сделай `@Transactional` update, внутри зарегистрируй `afterCommit` eviction. В тесте брось exception до commit и докажи, что cache не удалился.

4. **Сравнить L1 Caffeine и L2 Redis.**

   Измерь latency: direct DB, Redis, Caffeine. Проверяемый результат: Caffeine быстрее Redis, Redis быстрее DB, но Caffeine расходится между двумя app instances.

5. **Найти hot key.**

   Добавь Micrometer counter по cache key class или sample keys. Сгенерируй skewed workload 80/20. Проверяемый результат: видно, что один ключ создаёт большую часть traffic.

6. **Сломать key design.**

   Закэшируй user-specific response без `userId`, затем запроси от двух пользователей. Проверяемый результат: второй получает чужой response. Потом почини key.

7. **Сделать stale-while-revalidate.**

   Храни value с `softExpiresAt` и `hardExpiresAt`. После soft TTL отдавай stale и запускай async refresh. Проверяемый результат: p99 не растёт при expiry горячего key.

---

## Interview questions

1. Что такое caching strategy и чем она отличается от выбора Redis/Caffeine?

2. Какие уровни cache бывают в backend-системе?

3. Cache-aside vs read-through vs write-through — в чём разница?

4. Что такое cache stampede и как его предотвратить?

5. Почему TTL без jitter опасен?

6. Чем stale-while-revalidate отличается от refresh-ahead?

7. Как правильно инвалидировать cache после изменения данных в transaction?

8. Почему hit ratio может обманывать?

9. Что такое negative caching и где оно опасно?

10. Чем L1 local cache отличается от L2 distributed cache?

11. Как проектировать cache key для multi-tenant системы?

12. Почему нельзя кэшировать ORM entity?

13. Что будет, если Redis упал?

14. Как отличить cache от primary storage?

15. Какие метрики нужны для cache в production?

---

## 50 follow-up questions

1. Какой staleness budget ты бы выбрал для price, availability, profile и permissions?

2. Когда cache-aside хуже write-through?

3. Почему write-behind опасен для платежей?

4. Как сделать invalidation после commit в Spring?

5. Что случится, если `@CacheEvict` выполнится до rollback?

6. Почему `@Cacheable` не работает при self-invocation?

7. Как выбрать TTL для данных, которые обновляются event-driven?

8. Что такое soft TTL и hard TTL?

9. Как stale-while-revalidate влияет на p99?

10. Как защитить DB от cold start после deploy?

11. Чем cache stampede отличается от cache avalanche?

12. Что такое cache penetration?

13. Когда нужен Bloom filter перед cache?

14. Почему negative cache должен иметь короткий TTL?

15. Что делать, если один Redis key стал hot key?

16. Как key sharding помогает и чем вредит?

17. Как добавить tenant isolation в cache key?

18. Почему cache key должен включать locale/currency/permission version?

19. Как делать mass invalidation без `SCAN + DEL`?

20. Что такое versioned keys?

21. Почему Java serialization плоха для shared cache?

22. Как пережить schema evolution cached DTO?

23. Как измерить реальную пользу cache?

24. Почему общий Redis hit ratio не показывает проблему сервиса?

25. Какие метрики нужны для miss path?

26. Как отследить cache loader concurrency?

27. Что делать при Redis timeout: fail open или fail closed?

28. Когда cache должен быть bypassed?

29. Как circuit breaker связан с cache fallback?

30. Можно ли отдавать stale данные при downstream outage?

31. Как local cache влияет на memory и GC?

32. Почему Caffeine `maximumSize` лучше бесконечного `ConcurrentHashMap`?

33. Когда нужен `maximumWeight`, а не `maximumSize`?

34. Чем `expireAfterWrite` отличается от `expireAfterAccess`?

35. Чем `refreshAfterWrite` отличается от `expireAfterWrite`?

36. Что будет с L1 cache при rolling deployment?

37. Как инвалидировать L1 cache на всех pods?

38. Когда Redis Pub/Sub подходит для invalidation, а когда нет?

39. Почему distributed lock не должен быть correctness-механизмом для cache?

40. Какие проблемы у Redis lock без fencing token?

41. Как cache взаимодействует с pagination?

42. Почему нельзя кэшировать бесконечное число search queries?

43. Как ограничить cardinality query-result cache?

44. Когда стоит кэшировать aggregate, а не entity?

45. Как cache может сломать authorization revoke?

46. Как тестировать cache stampede?

47. Как тестировать transaction-aware invalidation?

48. Как проектировать cache для multi-region системы?

49. Что делать с cache при data migration?

50. Как объяснить бизнесу, что “быстрее” может значить “иногда старее”?

---

## Шпаргалка на 30 секунд

- Cache = controlled staleness, не source of truth.

- Сначала определяй staleness budget и business invariant, потом Redis/Caffeine/CDN.

- Обязательные решения: key, value, TTL, invalidation, eviction, fallback, metrics.

- Главные production bugs: stampede, avalanche, stale after write, wrong key scope, hot key, Redis-as-primary.

- Write path: source of truth first, cache invalidation/update after commit.

- Метрики: hit/miss by cache name, miss latency, loader concurrency, eviction rate, hot keys, stale served.

---

## Что почитать дальше

### Official / English

1. [Redis Docs — Cache-aside](https://redis.io/docs/latest/develop/use-cases/cache-aside/) — коротко и точно про базовый read pattern на Redis.

2. [Redis Docs — Key eviction](https://redis.io/docs/latest/develop/reference/eviction/) — eviction policies, `maxmemory`, отличие TTL от eviction.

3. [Redis Glossary — Cache invalidation](https://redis.io/glossary/cache-invalidation/) — базовое определение invalidation и зачем она нужна.

4. [AWS Builders Library — Caching challenges and strategies](https://aws.amazon.com/builders-library/caching-challenges-and-strategies/) — production-мышление Amazon: где cache помогает и где создаёт failure modes.

5. [AWS Whitepaper — Database Caching Strategies Using Redis](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html) — cache-aside, write-through и практические trade-offs.

6. [AWS Whitepaper — Cache Validity](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/cache-validity.html) — TTL и jitter как защита от synchronized expiry.

7. [Spring Framework Reference — Cache Abstraction](https://docs.spring.io/spring-framework/reference/integration/cache.html) — как работает `@Cacheable`, `@CacheEvict`, `CacheManager`.

8. [Spring Boot Reference — Caching](https://docs.spring.io/spring-boot/reference/io/caching.html) — auto-configuration Spring Boot cache providers.

9. [Caffeine Wiki](https://github.com/ben-manes/caffeine/wiki) — лучший источник по local cache, eviction, refresh, async loading.

10. [Cloudflare Docs — Cache-Control / stale-while-revalidate](https://developers.cloudflare.com/cache/concepts/cache-control/) — хороший reference по HTTP/cache semantics на edge.

### Русские ресурсы

1. [Хабр — «По полочкам: Кэширование»](https://habr.com/ru/articles/734660/) — нормальный обзор базовых стратегий и TTL на русском.

2. [Хабр — «Паттерны кеширования: от Cache-Aside до Write-Behind»](https://habr.com/ru/articles/991332/) — свежий обзор patterns, полезен как быстрый повтор перед собесом.

3. [Selectel — «Кэширование на Redis и Spring Boot: теория и практика»](https://selectel.ru/blog/caching-with-redis-and-spring-boot/) — практический материал под Spring Boot 3 / Java 21.

4. [Habr / Selectel — «Как подружить Spring Boot и Redis»](https://habr.com/ru/companies/selectel/articles/992502/) — тот же практический трек через Хабр.

5. YouTube: искать **«Spring Boot Redis Cache Java 21»**, **«Redis cache aside паттерн»**, **«cache stampede Redis»** — лучше выбирать доклады JUG.ru, HighLoad Channel, Redis official.

6. [YouTube — Redis Caching playlist](https://www.youtube.com/playlist?list=PL83Wfqi-zYZGm5hLU9pk2PcPH9VmAlCm5) — англоязычный Redis Tech Talk по caching use cases.

---

## Недостающие смежные темы

- [[08_Integration_Kafka_Redis/Redis Caching Patterns|Redis Caching Patterns]] — глубже про Redis-specific TTL, eviction, Lua, locks, hot keys.

- Spring Cache Abstraction — отдельная заметка нужна, если часто спрашивают `@Cacheable`, key generation, AOP и transaction-aware eviction.

- CDN and HTTP Caching — отдельный слой: `Cache-Control`, `ETag`, `Vary`, public/private cache, stale directives.

- Caffeine Local Cache — L1 cache, eviction, refresh, heap/GC, async loading.

- Distributed Locks — нужны только для efficiency в cache rebuild, но часто неправильно используют для correctness.

- Observability for Cache — метрики, traces, dashboards, alerts, hot key detection.

- Data Consistency Patterns — cache invalidation рядом с outbox, events, read models и eventual consistency.
