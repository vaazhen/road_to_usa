---
type: skill
area: Integration
level: senior
status: weak
current_score: 2
target_score: 4
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - integration
related:
---

  - "[[07_Databases/Database Master Map|Database Master Map]]"

  - "[[06_Spring_Enterprise/Spring Boot Autoconfiguration|Spring Boot Autoconfiguration]]"

  - "[[06_Spring_Enterprise/Spring Testing Strategy|Spring Testing Strategy]]"

  - "[[06_Spring_Enterprise/Testcontainers|Testcontainers]]"

  - "[[08_Integration_Kafka_Redis/Circuit Breaker Retry Timeout Backoff|Circuit Breaker Retry Timeout Backoff]]"

---

# Redis Caching Patterns

## TL;DR

Redis cache нужен не для того, чтобы “ускорить всё”, а чтобы убрать повторяющуюся дорогую работу с критического пути: чтение из БД, расчёты, remote calls, rate-limit state, session lookup.

Senior-уровень — это не знание `@Cacheable`, а умение выбрать pattern, TTL, invalidation, eviction policy, key design, consistency model и fallback при деградации Redis.

Главное правило: cache — это вторичная копия данных. Если система ломается при stale/missing cache entry, это уже не cache, а hidden primary storage.

---

## Mental model

Представь ресторан с основной кухней и витриной готовых блюд.

Кухня — это primary database/source of truth. Витрина — Redis. Когда посетитель просит популярное блюдо, официант не идёт каждый раз на кухню: он берёт готовое блюдо с витрины. Это быстро, но появляется новая задача: кто пополняет витрину, когда списывать старое блюдо, что делать если витрина пустая, что делать если блюдо на витрине уже не соответствует кухне.

Cache-aside — официант сначала смотрит витрину, если блюда нет — идёт на кухню, приносит и кладёт копию на витрину.

Write-through — когда кухня приготовила новое блюдо, оно сразу кладётся на витрину.

Write-behind — официант принимает заказ и сначала записывает его на витрину/в журнал, а кухня догоняет позже. Быстро, но опасно: если журнал потерялся, кухня не узнает о заказе.

Refresh-ahead — если популярное блюдо почти закончилось по сроку годности, его обновляют заранее, до того как посетитель получит пустую витрину.

Где метафора ломается как реальная система:

- если все блюда на витрине испортились одновременно, толпа одновременно побежит на кухню — это cache stampede;

- если витрина маленькая и туда кладут всё подряд, полезные блюда вытесняются мусором — это плохая eviction policy и overcaching;

- если официанты кладут блюда под разными названиями, витрина забивается дублями — это плохой key design;

- если Redis лежит, ресторан должен продолжить работать через кухню, пусть медленнее — иначе Redis стал primary dependency;

- если блюдо на витрине решает финансовую инварианту, stale copy может стоить денег — cache нельзя использовать для correctness-critical decisions без дополнительных гарантий.

---

## Как это работает внутри

Redis — single-threaded command execution engine для большинства команд: команды выполняются последовательно в event loop, поэтому отдельная команда атомарна. Это не значит, что весь сценарий из нескольких команд атомарен. `GET` → вычисление → `SET` между несколькими инстансами приложения легко даёт race condition.

```mermaid

flowchart TD

  A[Request] --> B{Local cache hit?}

  B -->|yes| C[Return from Caffeine/L1]

  B -->|no| D{Redis hit?}

  D -->|yes| E[Return from Redis/L2]

  D -->|no| F[Load from DB/API]

  F --> G[Serialize value]

  G --> H[SET key value EX ttl]

  H --> I[Return response]

  J[Write path] --> K[Update DB]

  K --> L[Evict or update Redis]

```

Базовые элементы cache design:

| Элемент         | Что решает                            | Где ломается                                                 |
| --------------- | ------------------------------------- | ------------------------------------------------------------ |
| Key             | Как найти cache entry                 | Коллизии, разные версии ключей, отсутствие tenant/user scope |
| Value           | Что хранить                           | Большие payloads, несовместимая serialization, PII           |
| TTL             | Сколько entry живёт                   | Stale data, stampede при массовом истечении                  |
| Invalidation    | Как удалить/обновить entry            | Race между DB commit и cache eviction                        |
| Eviction policy | Что Redis удаляет при нехватке памяти | Удаление важных ключей, `noeviction`, OOM-like failures      |
| Fallback        | Что делать при Redis down             | Latency spike, database overload, total outage               |
| Observability   | Как понять пользу cache               | Нет hit ratio по cache name/key class, не видно hot keys     |

> [!NOTE]

> Redis `TTL` и eviction — разные механизмы. TTL удаляет ключ после времени жизни. Eviction удаляет ключи при достижении `maxmemory` по выбранной политике. Можно иметь TTL и всё равно получить eviction раньше срока.

### Основные patterns

| Pattern                | Read path                                                  | Write path                                   | Когда использовать                      | Главный риск                          |
| ---------------------- | ---------------------------------------------------------- | -------------------------------------------- | --------------------------------------- | ------------------------------------- |
| Cache-aside            | App читает cache, при miss грузит source и пишет cache     | App обычно evict/update cache после DB write | Самый частый pattern для backend        | Stampede, stale data после write      |
| Read-through           | App читает через cache provider, который сам грузит source | Обычно зависит от provider                   | Когда есть зрелый cache layer/provider  | Скрытая сложность, vendor lock-in     |
| Write-through          | Write идёт в DB и cache синхронно                          | Cache обновляется сразу на write path        | Нужны свежие reads после writes         | Write latency, partial failure        |
| Write-behind           | Cache принимает write, DB обновляется async                | DB догоняет позже                            | Высокий write throughput, tolerated lag | Потеря данных, ordering, replay       |
| Refresh-ahead          | Cache обновляется до истечения TTL                         | Background refresh                           | Очень горячие ключи                     | Лишняя нагрузка, сложность scheduling |
| Negative caching       | Cache хранит “not found”                                   | Evict при создании entity                    | Защита от repeated misses               | Stale 404 после создания данных       |
| Stale-while-revalidate | При expired entry отдаём stale и обновляем async           | Background refresh                           | Latency важнее абсолютной свежести      | Пользователь видит старые данные      |
| Request coalescing     | Один loader на один key, остальные ждут                    | Обычно read-only                             | Защита от stampede                      | Lock contention, stuck loader         |
| Multi-level cache      | L1 local + L2 Redis                                        | Invalidate оба уровня                        | Ultra-low latency на hot reads          | Несогласованность L1 между nodes      |

### Cache-aside внутри

Cache-aside выглядит простым, но у него есть важные race conditions.

```mermaid

sequenceDiagram

  participant App

  participant Redis

  participant DB

  App->>Redis: GET product:42

  Redis-->>App: nil

  App->>DB: SELECT product 42

  DB-->>App: row

  App->>Redis: SET product:42 value EX 300

  App-->>App: return value

```

Если одновременно пришло 1000 запросов на missing key, все 1000 могут пойти в DB. Это cache stampede.

Защита:

- TTL jitter;

- request coalescing внутри приложения;

- distributed lock только для efficiency, не для correctness;

- stale-while-revalidate;

- prewarm для предсказуемых hot keys;

- rate limit на loader;

- отдельные bulk endpoints вместо 1000 key-by-key lookups.

### Write invalidation внутри

```mermaid

sequenceDiagram

  participant App

  participant DB

  participant Redis

  App->>DB: BEGIN

  App->>DB: UPDATE product SET price=200 WHERE id=42

  App->>DB: COMMIT

  App->>Redis: DEL product:42

```

Удалять cache до commit опасно: другой request может увидеть cache miss, прочитать старое значение из DB до commit и снова положить старое значение в cache.

Практически безопаснее:

1. Сначала commit в DB.

2. Потом evict/update cache.

3. Если eviction критичен, делать retry или outbox/cache-invalidation event.

4. Для read-your-writes в одном request не полагаться на cache.

> [!WARNING]

> `@CacheEvict` внутри transaction не всегда означает “после commit”. Нужно понимать порядок AOP advisors и использовать after-commit hook, если stale cache после rollback недопустим.

### TTL и jitter

Если поставить всем ключам `TTL=300s`, то после batch warmup они истекут одновременно. Это создаёт synchronized cache miss и DB spike.

Лучше давать небольшой random jitter:

```text

TTL = baseTtl + random(0, jitter)

пример: 300s + random(0..60s)

```

TTL выбирается не “на глаз”, а из volatility данных и tolerable staleness:

| Тип данных          | Пример                      |   TTL ориентир | Комментарий                          |
| ------------------- | --------------------------- | -------------: | ------------------------------------ |
| Static/reference    | страны, валюты, справочники |       часы/дни | Evict через version или admin action |
| User profile        | имя, аватар, настройки      |    минуты/часы | Evict на update, TTL как safety net  |
| Product price       | цена, наличие               | секунды/минуты | Зависит от бизнес-риска stale price  |
| Authorization state | permissions, session        | секунды/минуты | Нужна явная invalidation на revoke   |
| Negative result     | entity not found            |        секунды | Длинный TTL ломает создание entity   |
| Aggregates          | dashboard counters          | секунды/минуты | Часто лучше stale-while-revalidate   |

### Eviction policy

Redis удаляет ключи при достижении `maxmemory`, если задана eviction policy. Для чистого cache чаще используют `allkeys-lru` или `allkeys-lfu`. Если Redis смешивает persistent keys и cache keys, риск выше: eviction может удалить не то, что приложение считало “почти постоянным”.

| Policy           | Что делает                                    | Когда подходит               | Риск                                                  |
| ---------------- | --------------------------------------------- | ---------------------------- | ----------------------------------------------------- |
| `noeviction`     | Не удаляет, write commands получают error     | Redis как datastore          | Cache writes начинают падать                          |
| `allkeys-lru`    | Удаляет least recently used среди всех keys   | Обычный pure cache           | Может удалить редко читаемый, но дорогой key          |
| `allkeys-lfu`    | Удаляет least frequently used среди всех keys | Стабильные hot keys          | Медленнее адаптируется к новым hot keys               |
| `volatile-lru`   | Удаляет LRU только среди keys с TTL           | Смешанные данные             | Если TTL есть не у всех cache keys, eviction странный |
| `volatile-ttl`   | Удаляет keys с ближайшим expire               | Short-lived cache/rate state | Не учитывает реальную ценность key                    |
| `allkeys-random` | Удаляет случайные keys                        | Редко оправдано              | Плохая предсказуемость                                |

### Serialization

Redis хранит bytes. Java-приложение решает, как превратить объект в bytes и обратно.

| Serializer                | Плюсы                          | Минусы                                       | Senior-вывод                                   |
| ------------------------- | ------------------------------ | -------------------------------------------- | ---------------------------------------------- |
| Java native serialization | Быстро подключить              | Хрупко, небезопасно, плохо для совместимости | Не использовать для долгоживущего shared cache |
| JSON                      | Читаемо, удобно debug          | Больше размер, schema evolution руками       | Нормальный default для бизнес-cache            |
| Smile/CBOR/MessagePack    | Меньше JSON                    | Хуже debug                                   | Хорошо для high-throughput internal cache      |
| Protobuf/Avro             | Schema evolution, компактность | Нужно управлять schema                       | Хорошо для shared cache между сервисами        |
| String                    | Просто                         | Только простые values                        | Для counters, tokens, ids                      |

> [!TIP]

> В cache key обычно зашивают version: `product:v3:{id}`. Это дешёвый способ массово инвалидировать старый формат без `SCAN + DEL` по всему Redis.

### Spring Cache abstraction

Spring Cache abstraction обычно реализует cache-aside: метод вызывается только при miss, результат кладётся в cache, следующие вызовы возвращают value из cache.

```java

package demo.cache;



import org.springframework.cache.annotation.Cacheable;

import org.springframework.stereotype.Service;



@Service

public class ProductQueryService {

    private final ProductRepository repository;



    public ProductQueryService(ProductRepository repository) {

        this.repository = repository;

    }



    @Cacheable(cacheNames = "products", key = "#id", unless = "#result == null")

    public ProductView getProduct(long id) {

        return repository.findViewById(id);

    }

}



interface ProductRepository {

    ProductView findViewById(long id);

}



record ProductView(long id, String name, int priceCents) {

}

```

Но `@Cacheable` — это AOP proxy. Значит работают все ограничения из [[06_Spring_Enterprise/Spring AOP|Spring AOP]]:

- self-invocation не кешируется;

- `private` method не перехватывается;

- key expression должен быть стабильным;

- `unless` применяется после вызова метода;

- exceptions обычно не cache-ятся;

- cache stampede по одному key сам по себе не исчезает.

### Пример RedisCacheManager

```java

package demo.cache;



import java.time.Duration;

import org.springframework.boot.autoconfigure.cache.RedisCacheManagerBuilderCustomizer;

import org.springframework.context.annotation.Bean;

import org.springframework.context.annotation.Configuration;

import org.springframework.data.redis.cache.RedisCacheConfiguration;



@Configuration

public class RedisCacheConfig {



    @Bean

    RedisCacheManagerBuilderCustomizer redisCacheCustomizer() {

        RedisCacheConfiguration products = RedisCacheConfiguration.defaultCacheConfig()

                .entryTtl(Duration.ofMinutes(10))

                .disableCachingNullValues();



        RedisCacheConfiguration permissions = RedisCacheConfiguration.defaultCacheConfig()

                .entryTtl(Duration.ofSeconds(30))

                .disableCachingNullValues();



        return builder -> builder

                .withCacheConfiguration("products", products)

                .withCacheConfiguration("permissions", permissions);

    }

}

```

Для TTL jitter через Spring Cache abstraction часто проще использовать manual `RedisTemplate` или custom cache writer, потому что стандартный per-cache TTL статичен.

### Manual cache-aside with jitter

```java

package demo.cache;



import java.time.Duration;

import java.util.Optional;

import java.util.concurrent.ThreadLocalRandom;

import org.springframework.data.redis.core.StringRedisTemplate;

import org.springframework.stereotype.Service;



@Service

public class ProductCache {

    private final StringRedisTemplate redis;

    private final ProductCodec codec;

    private final ProductRepository repository;



    public ProductCache(StringRedisTemplate redis, ProductCodec codec, ProductRepository repository) {

        this.redis = redis;

        this.codec = codec;

        this.repository = repository;

    }



    public ProductView get(long id) {

        String key = "product:v1:" + id;

        String cached = redis.opsForValue().get(key);

        if (cached != null) {

            return codec.decode(cached);

        }



        ProductView loaded = repository.findById(id)

                .orElseThrow(() -> new IllegalArgumentException("product not found: " + id));



        long jitterSeconds = ThreadLocalRandom.current().nextLong(0, 60);

        redis.opsForValue().set(key, codec.encode(loaded), Duration.ofMinutes(5).plusSeconds(jitterSeconds));

        return loaded;

    }

}



interface ProductCodec {

    String encode(ProductView product);

    ProductView decode(String value);

}



interface ProductRepository {

    Optional<ProductView> findById(long id);

}



record ProductView(long id, String name, int priceCents) {

}

```

### Request coalescing внутри JVM

```java

package demo.cache;



import java.util.concurrent.CompletableFuture;

import java.util.concurrent.ConcurrentHashMap;

import java.util.function.Supplier;



public class SingleFlight<K, V> {

    private final ConcurrentHashMap<K, CompletableFuture<V>> inFlight = new ConcurrentHashMap<>();



    public V get(K key, Supplier<V> loader) {

        CompletableFuture<V> future = inFlight.computeIfAbsent(key, ignored ->

                CompletableFuture.supplyAsync(() -> {

                    try {

                        return loader.get();

                    } finally {

                        inFlight.remove(key);

                    }

                })

        );

        return future.join();

    }

}

```

Это защищает только один JVM instance. Для cluster-wide protection можно использовать Redis lock, но только если lock нужен для efficiency. Для correctness лучше DB constraints, transactions, idempotency keys, [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]].

### Distributed locks caveat

Redis lock через `SET key token NX PX ttl` может быть полезен для снижения duplicate work, но опасен как механизм строгой корректности. Lock может истечь во время долгой работы, client может зависнуть на GC pause, network partition может создать split-brain эффекты.

Если lock защищает деньги, inventory или unique business invariant — сначала ищи DB transaction/constraint, optimistic locking, queue partitioning, idempotency key. Redis lock — последний слой, а не фундамент.

---

## Senior answer (30-60 секунд на собесе)

Redis caching patterns — это набор способов держать вторичную копию данных рядом с приложением, чтобы снизить latency и нагрузку на primary storage.

В production я сначала уточняю consistency requirement: можно ли отдавать stale data, какой допустимый lag, что делать при Redis down, как инвалидировать после write и как защититься от stampede. Самый частый pattern — cache-aside: читаем Redis, при miss грузим БД и кладём value с TTL. На write path обычно делаем DB commit, потом evict/update cache, а для критичных invalidation используем retry/outbox/after-commit.

Ломается всё на stampede, hot keys, неправильном TTL, отсутствии jitter, плохой serialization, overcaching, evicting before commit и превращении Redis в hidden source of truth. Trade-off: меньше latency и DB load, но больше eventual consistency, operational complexity и failure modes. Не использую cache для correctness-critical invariants, если нет отдельного механизма согласованности.

---

## Production case

Симптом: после ночного batch prewarm в 09:00 latency product API выросла с 80 ms до 3-5 секунд, PostgreSQL CPU ушёл в 95%, Redis CPU был нормальный, но cache hit ratio резко просел.

Гипотезы:

- PostgreSQL план деградировал;

- Redis начал evict ключи из-за memory pressure;

- истёк один крупный набор cache keys;

- deploy поменял cache key format;

- consumer invalidation events удалил слишком много ключей.

Как проверяли:

- посмотрели `INFO stats`: `keyspace_hits`, `keyspace_misses`, `evicted_keys`, `expired_keys`;

- разложили метрики по cache name: `products`, `categories`, `prices`;

- проверили TTL sample через `SCAN` + `TTL` на ключах `product:v2:*`;

- посмотрели PostgreSQL `pg_stat_statements` и увидели spike одного query shape;

- сравнили время batch prewarm и TTL;

- посмотрели deploy diff: всем product keys ставился ровно `TTL=12h`.

Root cause: batch prewarm в 21:00 положил 1.8 млн product keys с одинаковым TTL 12 часов. В 09:00 они начали массово истекать. Все application nodes одновременно пошли в DB на cache miss. Redis не был bottleneck; Redis честно удалял expired keys, а приложение устроило thundering herd на PostgreSQL.

Фикс:

- TTL сделали `12h + random(0..90m)`;

- добавили request coalescing на product id внутри JVM;

- для top-10k hot products включили refresh-ahead за 10 минут до истечения;

- ограничили loader concurrency semaphore-ом;

- добавили fallback на stale value для non-critical product description;

- ввели метрики hit/miss по cache name и alert на miss burst.

Профилактика:

- запретили одинаковые TTL на массовых prewarm jobs;

- добавили нагрузочный тест “cache cold start”;

- добавили runbook: как временно поднять TTL, включить degraded mode и ограничить loader;

- ввели правило: каждый новый cache должен иметь owner, TTL rationale, invalidation strategy и metrics.

---

## Что упускают на Middle, но обязаны знать на Senior

1. Cache hit ratio сам по себе не говорит, что cache полезен.

Можно иметь 95% hit ratio на дешёвых запросах и 5% misses на самых дорогих запросах, которые убивают БД. Senior смотрит hit ratio, miss cost, saved latency, key cardinality, payload size, hot key distribution.

2. Evict before commit создаёт stale cache race.

Если удалить cache до DB commit, параллельный reader может прочитать старое значение из DB и снова положить его в cache. Правильная mental model: source of truth сначала commit, потом invalidation/update, а критичные invalidation — через after-commit и retry.

3. TTL без jitter может быть хуже отсутствия cache.

Одинаковый TTL на batch-loaded keys создаёт synchronized expiration. Senior всегда думает про TTL distribution, hot keys, refresh-ahead, stampede protection.

4. Redis lock не решает correctness автоматически.

`SET NX PX` — не транзакционная гарантия. GC pause, network partition, истёкший TTL и повторный владелец lock делают его опасным для money/inventory invariants. Для correctness нужны DB constraints, transactions, fencing tokens или single-writer design.

5. Serialization — часть API contract.

Поменял Java class/package/field name — старые cached values могут перестать читаться. Senior версионирует key/value schema, не хранит Java-native serialization в shared cache и планирует migration.

6. Redis down должен быть отдельным сценарным тестом.

Если Redis unavailable и весь traffic падает, Redis стал hard dependency. Для cache Redis обычно нужен timeout, fallback to DB, circuit breaker, bulkhead и load shedding, иначе outage Redis превращается в outage API.

7. Cache invalidation — distributed systems problem.

Если cache обновляют несколько сервисов, нужны event ordering, idempotency, version checks, tenant scoping и observability. `DEL key` — это не архитектура invalidation.

---

## Типичные ошибки и антипаттерны

### 1. Кешировать всё подряд

Плохо:

```java

@Cacheable(cacheNames = "allUsers", key = "#filter")

public Page<UserDto> searchUsers(UserFilter filter) {

    return repository.search(filter);

}

```

Почему ломается:

- `filter` может иметь огромную cardinality;

- page/sort/search комбинации почти не повторяются;

- cache забивается одноразовыми keys;

- serialization больших pages создаёт CPU и memory pressure;

- eviction начинает удалять реально hot keys.

Лучше кешировать маленькие, часто повторяемые, дорогие и относительно стабильные objects.

---

### 2. Один cache name и один TTL для всех данных

Плохо:

```yaml

spring:

  cache:

    redis:

      time-to-live: 1h

```

Почему ломается: permissions, product descriptions и dashboard aggregates имеют разную tolerable staleness. Один TTL почти всегда неверен.

Лучше: per-cache TTL и отдельное объяснение для каждого cache.

---

### 3. Кешировать null надолго

Плохо:

```java

@Cacheable(cacheNames = "users", key = "#id")

public UserDto findUser(long id) {

    return repository.findById(id).orElse(null);

}

```

Почему ломается: если user появился через минуту, cache может продолжать отдавать null до истечения TTL. Negative caching полезен, но TTL должен быть коротким и осознанным.

Лучше:

```java

@Cacheable(cacheNames = "users", key = "#id", unless = "#result == null")

public UserDto findUser(long id) {

    return repository.findById(id).orElse(null);

}

```

Или кешировать negative result отдельно с коротким TTL.

---

### 4. Evict до commit

Плохо:

```java

@CacheEvict(cacheNames = "products", key = "#id")

@Transactional

public void updatePrice(long id, int priceCents) {

    repository.updatePrice(id, priceCents);

}

```

Проблема не в том, что этот код всегда неверный. Проблема в том, что порядок advisors и rollback semantics нужно проверить. Если cache eviction произойдёт, а transaction откатится, cache удалён зря. Если eviction до commit, возможен stale repopulation race.

Более контролируемый вариант:

```java

package demo.cache;



import org.springframework.data.redis.core.StringRedisTemplate;

import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;

import org.springframework.transaction.support.TransactionSynchronization;

import org.springframework.transaction.support.TransactionSynchronizationManager;



@Service

public class ProductWriteService {

    private final ProductRepository repository;

    private final StringRedisTemplate redis;



    public ProductWriteService(ProductRepository repository, StringRedisTemplate redis) {

        this.repository = repository;

        this.redis = redis;

    }



    @Transactional

    public void updatePrice(long id, int priceCents) {

        repository.updatePrice(id, priceCents);

        TransactionSynchronizationManager.registerSynchronization(new TransactionSynchronization() {

            @Override

            public void afterCommit() {

                redis.delete("product:v1:" + id);

            }

        });

    }

}



interface ProductRepository {

    void updatePrice(long id, int priceCents);

}

```

---

### 5. Использовать Redis lock для финансовой корректности

Плохо:

```java

boolean locked = Boolean.TRUE.equals(redis.opsForValue()

        .setIfAbsent("lock:withdraw:" + accountId, nodeId, Duration.ofSeconds(5)));

if (!locked) {

    throw new IllegalStateException("locked");

}

try {

    withdraw(accountId, amount);

} finally {

    redis.delete("lock:withdraw:" + accountId);

}

```

Почему ломается:

- lock может истечь до завершения операции;

- `delete` может удалить чужой lock;

- GC pause дольше TTL ломает mutual exclusion;

- нет fencing token;

- Redis failover может потерять lock state.

Минимум: token check on delete через Lua. Для correctness всё равно лучше DB transaction + row lock/optimistic version/fencing.

---

### 6. Нет timeout на Redis

Плохо: Redis client timeout больше HTTP timeout. Request thread висит на Redis, потом caller timeout, потом retry storm.

Правильнее: Redis timeout должен быть коротким, fallback контролируемым, а БД защищена bulkhead/semaphore от лавины cache misses.

---

### 7. `KEYS *` в production

Плохо:

```text

KEYS product:*

```

Почему ломается: команда может заблокировать Redis на большом keyspace. Для диагностики использовать `SCAN`, для удаления пачками — `SCAN` + `UNLINK` с rate limit.

---

## Практика руками

1. Cache-aside + TTL jitter.

Сделай Spring Boot service с `RedisTemplate`, PostgreSQL через Testcontainers и endpoint `/products/{id}`. На miss грузить из DB и писать Redis с `base TTL + random jitter`. Проверяемый результат: repeated request идёт в Redis, TTL у разных keys различается.

2. Cache stampede lab.

Создай endpoint, который на miss делает `Thread.sleep(500)` и грузит DB. Запусти 200 parallel requests на один cold key. Потом добавь request coalescing. Проверяемый результат: DB calls падают с 200 до 1-2.

3. Negative caching.

Сделай cache для `not found` с TTL 10 секунд. Проверь сценарий: request unknown id → cached negative → создать entity → request до TTL. Проверяемый результат: stale 404. Потом добавь explicit eviction on create.

4. After-commit invalidation.

Сделай update внутри `@Transactional`, зарегистрируй `TransactionSynchronization.afterCommit`. Искусственно брось exception до commit. Проверяемый результат: cache не удаляется при rollback.

5. Eviction policy experiment.

Подними Redis с `maxmemory` и `allkeys-lru`. Запиши keys разного размера и частоты чтения. Посмотри `INFO stats`, `evicted_keys`, `MEMORY USAGE`. Проверяемый результат: видишь, какие keys вытесняются и как это влияет на hit ratio.

6. Redis outage drill.

Останови Redis во время нагрузки. Проверяемый результат: API деградирует контролируемо, не падает весь сервис, DB не умирает из-за unlimited fallback.

7. Serialization compatibility.

Положи в Redis JSON `ProductView v1`, поменяй поле в Java record, попробуй прочитать старое значение. Проверяемый результат: поймёшь, где нужен key version или tolerant deserializer.

---

## Interview questions

1. Что такое cache-aside и чем он отличается от read-through?

2. Почему TTL не заменяет invalidation?

3. Что такое cache stampede и какие есть способы защиты?

4. Почему нельзя всем ключам ставить одинаковый TTL?

5. Как выбрать между `allkeys-lru`, `allkeys-lfu`, `volatile-lru` и `noeviction`?

6. Что произойдёт, если Redis недоступен, а приложение использует cache-aside?

7. Почему `@Cacheable` может не сработать внутри того же Spring bean?

8. Как правильно инвалидировать cache после transactional DB update?

9. Почему Redis lock не является надёжной гарантией correctness?

10. Как измерить, что cache реально помогает, а не просто имеет высокий hit ratio?

### 50 follow-up questions

1. Чем отличается cache hit ratio от byte hit ratio?

2. Почему miss cost важнее среднего hit ratio?

3. Как понять, что cache key cardinality слишком высокая?

4. Что такое hot key и как он проявляется в Redis metrics?

5. Какой cache pattern лучше для read-heavy reference data?

6. Какой pattern лучше для write-heavy данных с допустимым lag?

7. Почему write-behind опасен для payment/order данных?

8. Что делать, если cache invalidation event потерялся?

9. Как outbox помогает в cache invalidation?

10. Как version field в value помогает бороться со stale writes?

11. Почему `DEL` после DB commit может не выполниться и что делать?

12. Чем `DEL` отличается от `UNLINK` для больших values?

13. Почему `SCAN` предпочтительнее `KEYS`?

14. Что такое TTL jitter и какой диапазон jitter выбрать?

15. Почему refresh-ahead может увеличить, а не уменьшить нагрузку?

16. Что такое stale-while-revalidate?

17. Когда stale data допустима, а когда нет?

18. Как кешировать permissions и не сломать revoke access?

19. Почему нельзя хранить JWT blacklist в Redis без TTL?

20. Какой TTL ставить для negative caching?

21. Как избежать cache penetration по несуществующим ids?

22. Что такое Bloom filter перед Redis/DB и когда он нужен?

23. Почему большой JSON value в Redis может быть проблемой?

24. Как compression влияет на CPU и latency?

25. Почему Java native serialization плоха для Redis cache?

26. Как делать schema evolution для cached values?

27. Как key version помогает при deploy несовместимого формата?

28. Как tenant id должен попадать в cache key?

29. Почему user-specific cache опасен для PII leaks?

30. Как настроить per-cache TTL в Spring Data Redis?

31. Почему `@Cacheable(sync = true)` не решает cluster-wide stampede?

32. Как тестировать cache behavior через Testcontainers?

33. Почему unit test с mock cache недостаточен?

34. Какие Redis metrics нужны в dashboard?

35. Что означает рост `evicted_keys`?

36. Что означает рост `expired_keys`?

37. Как отличить cache stampede от обычного traffic spike?

38. Почему Redis latency может вырасти из-за slow commands?

39. Что смотреть в `SLOWLOG`?

40. Почему Redis persistence обычно выключают для pure cache?

41. Когда Redis persistence для cache всё-таки нужна?

42. Как Redis replication влияет на read-your-writes?

43. Почему чтение с replica может вернуть stale data?

44. Как Redis Cluster влияет на multi-key operations?

45. Почему hash tags в Redis Cluster могут быть опасны?

46. Как выбрать между local Caffeine и Redis?

47. Когда нужен two-level cache?

48. Как инвалидировать L1 cache на нескольких nodes?

49. Почему distributed lock без fencing token опасен?

50. Как объяснить бизнесу trade-off между latency и freshness?

---

## Шпаргалка на 30 секунд

- Cache — вторичная копия. Source of truth должен жить вне Redis, если это именно cache.

- Самый частый pattern: cache-aside = GET Redis → miss → load DB/API → SET with TTL.

- Главные failure modes: stampede, stale data, hot keys, bad TTL, overcaching, Redis outage.

- После DB write: commit first, invalidate/update cache after commit; критичные invalidation — retry/outbox.

- TTL нужен с jitter, иначе batch-loaded keys истекают одновременно.

- Redis lock годится для efficiency, но не для correctness без fencing/DB guarantees.

- Метрики: hit/miss by cache, miss cost, evicted/expired keys, Redis latency, DB fallback load.

---

## Что почитать дальше

1. [Redis Docs — Key eviction](https://redis.io/docs/latest/develop/reference/eviction/) — официально про `maxmemory`, eviction policies и поведение Redis при нехватке памяти.

2. [Redis Docs — EXPIRE](https://redis.io/docs/latest/commands/expire/) — точная семантика TTL, `NX`/`XX`/`GT`/`LT`, полезно для sliding/session-like сценариев.

3. [AWS Whitepaper — Database Caching Strategies Using Redis](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html) — компактное сравнение cache-aside и write-through в production architecture.

4. [Spring Data Redis — Redis Cache](https://docs.spring.io/spring-data/redis/reference/redis/redis-cache.html) — как Spring Cache abstraction реализуется через RedisCacheManager.

5. [Redis Docs — Client-side caching](https://redis.io/docs/latest/develop/reference/client-side-caching/) — server-assisted invalidation и когда L1 local cache можно сделать безопаснее.

6. [Redis Docs — Distributed Locks with Redis](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/) — официальный Redlock material; читать вместе с критикой Kleppmann.

7. [Martin Kleppmann — How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html) — почему lock для efficiency и lock для correctness — разные задачи.

8. [Хабр / Selectel — Spring Boot и Redis для кэширования](https://habr.com/ru/companies/selectel/articles/992502/) — свежий русскоязычный практический материал по Spring Boot 3 / Java 21 / Redis.

9. [Хабр / OTUS — Введение в Redis с использованием Spring Boot](https://habr.com/ru/companies/otus/articles/463365/) — базовый русскоязычный вход в Spring Data Redis, полезен как старт.

10. YouTube search: `JUG.ru Redis caching Spring Boot`, `HighLoad Redis cache invalidation`, `RedisConf caching patterns` — смотри доклады с production-разборами, а не короткие CRUD-туториалы.

---

## Недостающие смежные темы

- Redis Data Structures — cache patterns используют не только string values: hashes, sets, sorted sets, streams имеют разные failure modes.

- Redis Cluster and Sentinel — без HA/cluster модели невозможно нормально проектировать Redis в production.

- Caffeine Local Cache — нужен для L1 cache и сравнения in-process vs network cache.

- Cache Stampede and Hot Keys — отдельная глубокая тема про herd protection, request coalescing, probabilistic early refresh.

- Distributed Locks — Redis lock, Redlock, fencing tokens, ZooKeeper/etcd/PostgreSQL advisory locks.

- Spring Cache Abstraction — `@Cacheable`, `@CacheEvict`, SpEL keys, proxy limitations, per-cache config.

- Observability for Caches — hit ratio, miss cost, SLO impact, Redis latency, slowlog, keyspace analytics.

- Valkey Basics — актуально для 2026 из-за Redis ecosystem split и managed-service совместимости.
