---
type: skill
area: System Design
level: senior
status: repeat
current_score: 3
target_score: 4
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - system-design
related:
---

---

# Rate Limiter Design

## TL;DR

Rate Limiter ограничивает скорость потребления ресурса: запросы к API, попытки логина, отправку сообщений, вызовы downstream-сервиса, создание задач или расход paid quota. На Senior-уровне это не просто `if count > limit then 429`, а выбор между точностью, latency, fairness, memory cost, distributed consistency и degraded behavior.

Для большинства backend API базовый выбор — token bucket или sliding window counter поверх Redis/edge gateway; для защиты от перегруза downstream часто важнее client-side limiting + timeout + retry budget + backoff/jitter, иначе limiter только переносит проблему в очередь.

---

## Mental model

Представь платную парковку у аэропорта.

Есть шлагбаум, который решает, можно ли машине въехать. Ключ лимита — это номер машины, тип пропуска, компания такси или весь въезд целиком. Если мест мало, шлагбаум не должен пускать всех подряд, иначе внутри начнётся пробка, заблокируются выезды и аэропорт встанет.

Token bucket — это пачка талонов на въезд. Талоны появляются с постоянной скоростью, но их можно накопить до ограниченного размера. Поэтому короткий всплеск машин пропускается, но постоянный поток выше нормы будет отклоняться.

Leaky bucket — это узкая дорога после шлагбаума. Машины могут встать в очередь, но выезжают из очереди строго с постоянной скоростью. Это сглаживает поток, но добавляет latency.

Sliding window — это камера, которая смотрит на последние N секунд и считает, сколько машин реально въехало за движущееся окно. Это точнее фиксированного окна, но дороже по памяти/CPU.

Где метафора ломается так же, как production:

- если шлагбаум стоит только на одном въезде, а въездов десять, нужен общий счётчик или распределённая квота;

- если связь со счётчиком умерла, надо заранее решить fail-open или fail-closed;

- если очередь перед шлагбаумом бесконечная, ты не отказал клиентам, а просто спрятал перегруз в latency;

- если все водители после отказа одновременно пробуют снова, получится retry storm;

- если лимит keyed только по IP, NAT/VPN посадит тысячи нормальных пользователей в один bucket;

- если лимиты меняются без versioning, разные gateway instances могут применять разные правила.

> [!WARNING]

> Rate limiter не увеличивает capacity системы. Он только управляет тем, кто и когда получит доступ к уже ограниченному ресурсу.

---

## Как это работает внутри

Rate limiter принимает решение на data path: `allow`, `deny`, `delay`, `shadow deny`, `consume more tokens`, `attach headers`. Его задача — быстро и предсказуемо ответить до того, как дорогая бизнес-логика, база или downstream будут нагружены.

Типовой flow:

```mermaid

flowchart LR

  C[Client] --> G[API Gateway or Service Filter]

  G --> K[Build rate-limit key]

  K --> R[Rate limit store]

  R --> D{Allowed?}

  D -->|yes| S[Execute request]

  D -->|no| X[Return 429 or degrade]

  S --> H[Attach remaining quota headers]

  X --> H

```

---

### Из чего состоит limiter

| Компонент      | Роль                    | Senior-нюанс                                                     |
| -------------- | ----------------------- | ---------------------------------------------------------------- |
| Key resolver   | Строит ключ лимита      | IP, userId, tenantId, API key, route, region, cost               |
| Algorithm      | Решает allow/deny/delay | Token bucket, fixed window, sliding window, leaky bucket         |
| Store          | Хранит состояние        | Local memory, Redis, gateway RLS, DB, distributed cache          |
| Policy engine  | Хранит правила          | Plan-based limits, feature flags, dynamic config                 |
| Decision point | Где проверяется лимит   | Edge, gateway, service, client, worker, consumer                 |
| Feedback       | Что получает клиент     | 429, `Retry-After`, `X-RateLimit-*`, problem details             |
| Observability  | Показывает эффект       | allowed/blocked, key cardinality, Redis latency, false positives |

---

### Основные алгоритмы

| Алгоритм               | Как работает                                           | Плюсы                          | Минусы                             | Где уместен                               |
| ---------------------- | ------------------------------------------------------ | ------------------------------ | ---------------------------------- | ----------------------------------------- |
| Fixed window counter   | Счётчик на фиксированное окно времени                  | Просто, дешево                 | Burst на границе окон              | Простые quotas, low-risk APIs             |
| Sliding log            | Хранит timestamps запросов в окне                      | Точно                          | Дорого по памяти                   | Небольшие лимиты, security/login          |
| Sliding window counter | Аппроксимирует текущее окно через текущее + предыдущее | Баланс точности и стоимости    | Не идеально точно                  | Большинство API quotas                    |
| Token bucket           | Токены пополняются со скоростью R до capacity B        | Разрешает контролируемые burst | Требует атомарного consume/refill  | API, tenant quotas, paid plans            |
| Leaky bucket           | Очередь с постоянным drain rate                        | Сглаживает поток               | Добавляет latency и queue risk     | Traffic shaping, downstream protection    |
| Concurrency limiter    | Ограничивает in-flight операции                        | Защищает threads/connections   | Не ограничивает общий RPS напрямую | Expensive downstream, DB, CPU-heavy paths |
| Cost-based limiter     | Разные запросы стоят разное число tokens               | Защищает дорогие операции      | Нужна модель стоимости             | GraphQL, search, export, AI endpoints     |
| Adaptive limiter       | Меняет лимит по latency/error/load                     | Реагирует на состояние системы | Сложнее debugging                  | Highload, multi-tenant, overload control  |

---

### Fixed window

Идея: ключ `rate:{user}:{route}:{windowStart}` хранит counter. Каждый запрос делает atomic increment. Если counter больше лимита — reject.

```mermaid

sequenceDiagram

  participant Req as Request

  participant App as Gateway/Service

  participant Redis

  Req->>App: GET /api/orders

  App->>Redis: INCR rate:u1:orders:202607031200

  Redis-->>App: 42

  App->>Redis: EXPIRE key windowSeconds

  App-->>Req: allow if <= limit

```

Проблема fixed window — boundary burst. Если лимит 100/minute, клиент может отправить 100 запросов в последние 2 секунды одной минуты и 100 запросов в первые 2 секунды следующей. Формально лимит не нарушен, фактически backend получил 200 запросов за 4 секунды.

> [!TIP]

> Fixed window нормален для грубых business quotas, но плох как защита hot endpoint от burst.

---

### Sliding log

Идея: в Redis Sorted Set храним timestamp каждого запроса. На каждый запрос удаляем timestamps старше окна, считаем оставшиеся, добавляем текущий.

```text

ZREMRANGEBYSCORE key 0 now-window

ZCARD key

ZADD key now requestId

EXPIRE key window

```

Плюс — высокая точность. Минус — память растёт пропорционально числу запросов в окне. Для login attempts это нормально; для 100k RPS на public API — дорого.

---

### Sliding window counter

Идея: вместо хранения каждого timestamp держать два buckets: current window и previous window. Итоговый вес считается приблизительно:

```text

estimated = currentCount + previousCount * overlapRatio

```

Например, если мы на 70% прошли текущее окно, значит от прошлого окна учитываем 30%. Это сглаживает boundary burst и стоит почти как fixed window.

| Свойство      | Fixed window       | Sliding log | Sliding window counter |
| ------------- | ------------------ | ----------- | ---------------------- |
| Точность      | Низкая на границах | Высокая     | Средняя/высокая        |
| Память        | O(keys)            | O(requests) | O(keys)                |
| CPU           | Низкий             | Выше        | Низкий/средний         |
| Burst control | Слабый             | Сильный     | Хороший                |
| Простота      | Очень высокая      | Средняя     | Средняя                |

---

### Token bucket

Идея: у каждого ключа есть bucket с `tokens`, `capacity`, `refillRate`, `lastRefillTime`. Каждый запрос стоит `cost` tokens. Перед consume пересчитываем, сколько токенов накопилось с прошлого запроса.

```text

tokens = min(capacity, tokens + elapsedSeconds * refillRate)

if tokens >= cost:

  tokens -= cost

  allow

else:

  deny

```

Token bucket разрешает burst до `capacity`, но средняя скорость ограничена `refillRate`. Поэтому это хороший default для API.

```mermaid

flowchart TD

  A[Request arrives] --> B[Load bucket state]

  B --> C[Refill tokens by elapsed time]

  C --> D{tokens >= cost?}

  D -->|yes| E[Consume tokens]

  E --> F[Allow request]

  D -->|no| G[Reject or wait]

```

---

### Leaky bucket

Leaky bucket можно понимать двумя способами:

| Вариант  | Смысл                                     | Что происходит при превышении         |
| -------- | ----------------------------------------- | ------------------------------------- |
| Policing | Проверяем соответствие потока лимиту      | Excess сразу reject/drop              |
| Shaping  | Ставим excess в очередь и выпускаем ровно | Excess ждёт или reject при full queue |

Для backend API shaping опасен, если очередь не ограничена. Он может превратить быстрый `429` в долгий tail latency, забить threads и connection pools.

> [!DANGER]

> Очередь — это не лекарство от перегруза. Бесконтрольная очередь увеличивает latency, удерживает память и делает failure медленнее.

---

### Local vs distributed rate limiting

| Подход            | Где состояние                      | Плюсы                                     | Минусы                                     | Когда брать                         |
| ----------------- | ---------------------------------- | ----------------------------------------- | ------------------------------------------ | ----------------------------------- |
| Local in-memory   | Внутри instance                    | Минимальная latency, нет Redis dependency | Лимит умножается на число instances        | Per-instance protection, CPU guard  |
| Redis centralized | Redis/Redis Cluster                | Глобальный лимит, простая интеграция      | Network latency, hotspot keys, fail policy | API quotas, tenant/user limits      |
| Gateway/edge      | NGINX/Envoy/Cloudflare/API Gateway | Отсекает трафик до backend                | Меньше business context                    | Public API, login, abuse prevention |
| Service-level     | Внутри backend                     | Есть domain context и cost                | Трафик уже дошёл до сервиса                | Cost-based limits, tenant rules     |
| Client-side       | В клиенте к downstream             | Предотвращает self-inflicted overload     | Нужна дисциплина всех клиентов             | Downstream protection, batch jobs   |

Senior-ответ: часто нужен не один limiter, а несколько уровней:

```mermaid

flowchart LR

  U[User] --> CDN[CDN/WAF edge limit]

  CDN --> GW[API Gateway route/user limit]

  GW --> SVC[Service tenant/cost limit]

  SVC --> DS[Client-side downstream limit]

  DS --> DB[DB/External API]

```

---

### Где ставить limiter

| Место                      | Что защищает                      | Что не видит                                | Пример                         |
| -------------------------- | --------------------------------- | ------------------------------------------- | ------------------------------ |
| CDN/WAF                    | Origin от abuse/DDoS-like traffic | Полный business context                     | Cloudflare rate limiting rules |
| NGINX/Envoy                | Backend pool                      | User plan, domain cost без headers/metadata | `limit_req`, Envoy RLS         |
| Spring Cloud Gateway       | Routes, tenants, auth principals  | Внутреннюю стоимость операции               | `RequestRateLimiter`           |
| Backend filter/interceptor | Domain-specific quota             | Early drop до app CPU                       | Servlet/WebFlux filter         |
| Service method             | Дорогую бизнес-операцию           | HTTP-level flood                            | `@RateLimiter`, Bucket4j       |
| Worker/consumer            | Downstream, DB, external API      | Incoming API abuse                          | Kafka consumer throttling      |

---

### Fail-open или fail-closed

Когда Redis/RLS недоступен, limiter должен принять решение. Нельзя оставлять это на случайность.

| Policy         | Поведение                       | Риск                           | Где уместно                                         |
| -------------- | ------------------------------- | ------------------------------ | --------------------------------------------------- |
| Fail-open      | Пропускаем запросы              | Можно перегрузить backend      | Core user flows, когда availability важнее quota    |
| Fail-closed    | Блокируем запросы               | Массовый отказ из-за Redis     | Login brute-force, paid quota, expensive operations |
| Degraded local | Включаем локальный грубый лимит | Нет точной глобальной fairness | Хороший compromise для API                          |
| Shadow mode    | Логируем, но не блокируем       | Не защищает прямо сейчас       | Rollout новых правил                                |

> [!INFO]

> Для production rollout нормальный путь: shadow mode → limited percentage → enforce → alert on false positives.

---

### HTTP contract

Если запрос отклонён из-за лимита, обычно возвращается `429 Too Many Requests`.

Минимальный контракт:

```http

HTTP/1.1 429 Too Many Requests

Retry-After: 12

Content-Type: application/problem+json



{

  "type": "https://api.example.com/problems/rate-limit-exceeded",

  "title": "Rate limit exceeded",

  "status": 429,

  "detail": "Too many requests for this API key",

  "retryAfterSeconds": 12

}

```

Полезные headers:

| Header                  | Смысл                                | Нюанс                                                          |
| ----------------------- | ------------------------------------ | -------------------------------------------------------------- |
| `Retry-After`           | Когда можно повторить                | Может быть seconds или HTTP-date                               |
| `X-RateLimit-Limit`     | Лимит за окно                        | Старый de-facto формат                                         |
| `X-RateLimit-Remaining` | Остаток                              | Может быть приблизительным в distributed limiter               |
| `X-RateLimit-Reset`     | Время reset                          | Опасно при sliding/token bucket, где нет простого reset        |
| `RateLimit-Limit`       | Более современный стандартный формат | Лучше для новых API, если команда готова поддерживать контракт |
| `RateLimit-Remaining`   | Остаток по лимиту                    | Нужно ясно описать semantics                                   |
| `RateLimit-Reset`       | Время до reset                       | Для token bucket может быть до next token или до full reset    |

---

### Java: простой local token bucket

Этот код не заменяет Bucket4j/Redis в production, но хорошо показывает суть.

```java

package demo.ratelimit;



import java.time.Clock;

import java.util.concurrent.atomic.AtomicReference;



public final class LocalTokenBucket {

    private final long capacity;

    private final double refillPerSecond;

    private final Clock clock;

    private final AtomicReference<State> state;



    public LocalTokenBucket(long capacity, double refillPerSecond, Clock clock) {

        if (capacity <= 0 || refillPerSecond <= 0) {

            throw new IllegalArgumentException("capacity and refill rate must be positive");

        }

        this.capacity = capacity;

        this.refillPerSecond = refillPerSecond;

        this.clock = clock;

        this.state = new AtomicReference<>(new State(capacity, nowMillis()));

    }



    public boolean tryConsume(long cost) {

        if (cost <= 0 || cost > capacity) {

            throw new IllegalArgumentException("invalid token cost");

        }

        while (true) {

            State current = state.get();

            long now = nowMillis();

            double elapsedSeconds = Math.max(0, now - current.lastRefillMillis) / 1000.0;

            double refilled = Math.min(capacity, current.tokens + elapsedSeconds * refillPerSecond);

            if (refilled < cost) {

                State updated = new State(refilled, now);

                state.compareAndSet(current, updated);

                return false;

            }

            State updated = new State(refilled - cost, now);

            if (state.compareAndSet(current, updated)) {

                return true;

            }

        }

    }



    private long nowMillis() {

        return clock.millis();

    }



    private record State(double tokens, long lastRefillMillis) {

    }

}

```

Проблемы local реализации:

- лимит не глобальный между pod-ами;

- state теряется при restart;

- clock skew между instances не учитывается;

- нет dynamic policy;

- высокая cardinality ключей потребует eviction;

- нет observability и headers.

---

### Redis atomicity

В distributed limiter нельзя делать `GET`, считать в Java, потом `SET` без атомарности. Два запроса параллельно могут прочитать одинаковое состояние и оба пройти.

Нормальные варианты:

| Вариант                          | Atomic?                      | Комментарий                                      |
| -------------------------------- | ---------------------------- | ------------------------------------------------ |
| Redis Lua script                 | Да                           | Классический вариант для multi-command алгоритма |
| Redis transaction `MULTI/EXEC`   | Частично                     | Нужно аккуратно с optimistic locking и retries   |
| Single command `INCR` + `EXPIRE` | Да для простого fixed window | Есть нюансы TTL и первого запроса                |
| External RLS                     | Да внутри сервиса            | Нужно trust/latency/HA                           |
| DB row lock                      | Да                           | Обычно слишком дорого для high RPS limiter       |

Пример fixed window через RedisTemplate:

```java

package demo.ratelimit;



import java.time.Duration;

import org.springframework.data.redis.core.StringRedisTemplate;



public final class RedisFixedWindowLimiter {

    private final StringRedisTemplate redis;

    private final int limit;

    private final Duration window;



    public RedisFixedWindowLimiter(StringRedisTemplate redis, int limit, Duration window) {

        this.redis = redis;

        this.limit = limit;

        this.window = window;

    }



    public boolean allow(String key) {

        String redisKey = "rate:" + key + ":" + (System.currentTimeMillis() / window.toMillis());

        Long count = redis.opsForValue().increment(redisKey);

        if (count != null && count == 1L) {

            redis.expire(redisKey, window.plusSeconds(5));

        }

        return count != null && count <= limit;

    }

}

```

> [!WARNING]

> Этот пример понятный, но не идеальный: boundary burst остаётся, `expire` после `increment` не полностью атомарен, а для сложных правил лучше Lua/Bucket4j/Spring Cloud Gateway/Envoy RLS.

---

### Spring Cloud Gateway пример

Spring Cloud Gateway умеет ставить rate limiter на route. RedisRateLimiter использует token bucket-подобную модель с `replenishRate`, `burstCapacity`, `requestedTokens`.

```yaml

spring:

  cloud:

    gateway:

      routes:

        - id: orders-api

          uri: http://orders-service

          predicates:

            - Path=/api/orders/**

          filters:

            - name: RequestRateLimiter

              args:

                key-resolver: "#{@principalKeyResolver}"

                redis-rate-limiter.replenishRate: 20

                redis-rate-limiter.burstCapacity: 40

                redis-rate-limiter.requestedTokens: 1

```

```java

package demo.gateway;



import org.springframework.cloud.gateway.filter.ratelimit.KeyResolver;

import org.springframework.context.annotation.Bean;

import org.springframework.context.annotation.Configuration;

import reactor.core.publisher.Mono;



@Configuration

class RateLimitKeysConfig {

    @Bean

    KeyResolver principalKeyResolver() {

        return exchange -> exchange.getPrincipal()

            .map(principal -> "user:" + principal.getName())

            .switchIfEmpty(Mono.just("ip:" + exchange.getRequest().getRemoteAddress()));

    }

}

```

Senior-нюансы:

- `RemoteAddress` часто показывает proxy/load balancer, а не client IP;

- user-level limiter должен работать после authentication;

- tenant-level limiter лучше строить по trusted claims, а не по header от клиента;

- `burstCapacity` должен соответствовать реальному запасу backend, а не красивому числу;

- `requestedTokens` полезен для cost-based limiting.

---

### Resilience4j RateLimiter пример

Resilience4j limiter больше подходит для client-side/service-side ограничений, а не как публичный global API quota на все instances.

```yaml

resilience4j:

  ratelimiter:

    instances:

      paymentGateway:

        limitForPeriod: 50

        limitRefreshPeriod: 1s

        timeoutDuration: 0ms

```

```java

package demo.payment;



import io.github.resilience4j.ratelimiter.annotation.RateLimiter;

import org.springframework.stereotype.Service;



@Service

class PaymentGatewayClient {

    @RateLimiter(name = "paymentGateway")

    public String charge(String paymentId) {

        return "charged:" + paymentId;

    }

}

```

`timeoutDuration: 0ms` означает fail-fast. Если поставить ожидание, вызовы начнут ждать permission, что может быть нормально для background worker, но опасно для synchronous API path.

---

## Senior answer (30-60 секунд на собесе)

Rate limiter — это механизм admission control: он решает, можно ли прямо сейчас тратить ограниченный ресурс по ключу вроде user, tenant, API key, IP, route или downstream dependency.

В production он нужен для защиты от abuse, noisy neighbors, brute-force, accidental traffic spikes, runaway clients, expensive endpoints и self-inflicted overload через retries. Под капотом это обычно token bucket, sliding window или leaky bucket, состояние держится локально, в Redis или в gateway/RLS, а решение должно быть атомарным и наблюдаемым.

Ломается limiter на distributed consistency, hotspot keys, NAT/IP-keying, clock skew, Redis latency, fail-open/fail-closed policy, boundary bursts, retry storms и неправильном месте установки. Trade-off: точность против latency и availability; глобальная fairness против простоты; reject против queueing; static quotas против adaptive limiting. Не стоит использовать rate limiter как замену capacity planning, authz, WAF, circuit breaker, backpressure или нормальную деградацию.

---

## Production case

Симптом: после запуска новой мобильной версии login API начал отдавать 30-40% `429` даже нормальным пользователям. При этом brute-force не было, CPU backend был нормальный, Redis latency выросла с 1-2 ms до 20-40 ms, а жалобы шли в основном от мобильных операторов.

Гипотезы:

- атака на login endpoint;

- неправильный лимит на пользователя;

- Redis cluster перегружен;

- mobile app делает повторные login requests;

- key resolver строит слишком грубый ключ;

- лимит стоит до authentication и не видит userId.

Как проверяли:

- построили метрики `rate_limiter_allowed_total`, `rate_limiter_blocked_total`, `rate_limiter_key_type`, `rate_limiter_redis_latency`;

- добавили sampling blocked keys без PII: hash(key), key type, route, user-agent class;

- сравнили blocked ratio по ASN/mobile operators;

- посмотрели top keys и увидели огромные buckets вида `ip:10.42.x.x`;

- проверили ingress headers и обнаружили, что сервис брал `remoteAddr`, где был адрес внутреннего load balancer/proxy;

- после попытки исправить на `X-Forwarded-For` нашли второй риск: header можно spoof-ить, если не чистить его на edge.

Root cause: login limiter был keyed по IP до authentication, но IP извлекался неправильно. Тысячи пользователей за NAT/mobile carrier попадали в один bucket. Плюс mobile app при 429 ретраил без jitter и усиливал проблему.

Фикс:

- на edge нормализовали client IP и доверяли только header от known proxy;

- для authenticated routes перешли на `tenantId:userId:route`;

- для login оставили composite limits: `ip subnet + username hash + device fingerprint risk bucket`;

- добавили `Retry-After` и problem response;

- в mobile client добавили backoff + jitter и запрет tight retry loop;

- Redis Lua script заменил неатомарную связку команд;

- новые правила выкатывали через shadow mode.

Как предотвратили повтор:

- ввели dashboard по limiter decisions: allowed, denied, key cardinality, top limited routes, Redis latency, fail-open count;

- добавили load test с NAT-сценарием: 10k users с одного IP;

- ввели runbook: что делать при росте `429`, как отличить abuse от false positive;

- добавили contract test на presence of `Retry-After`;

- добавили review checklist для новых лимитов: key, store, algorithm, fail policy, rollout, metrics, client behavior.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **Rate limiter — это admission control, а не просто counter.**

   Middle часто рассказывает fixed window. Senior говорит про ресурс, который защищаем: CPU, DB connections, downstream quota, tenant fairness, paid plan, login abuse, queue capacity.

2. **Key design важнее алгоритма.**

   `IP` кажется очевидным, но NAT, mobile networks, IPv6 privacy addresses, proxy headers и shared corporate gateways дают false positives. Для authenticated API чаще нужен user/tenant/API key, для login — composite risk key.

3. **Distributed limiter всегда trade-off.**

   Redis даёт глобальность, но добавляет latency, hotspot keys и failure mode. Local limiter быстрый, но лимит умножается на replicas. Edge limiter рано отсекает traffic, но не всегда знает business cost.

4. **Queueing и waiting могут ухудшить outage.**

   Если limiter ждёт permission в synchronous path, он удерживает threads, memory, connections и увеличивает p99. Fail-fast `429` часто лучше, чем спрятанная очередь.

5. **Limiter должен работать вместе с retry budget.**

   Клиенты, которые ретраят `429` без `Retry-After`, backoff и jitter, превращают мягкое ограничение в retry storm. На Senior-собесе обязательно обсуждают клиентское поведение.

6. **Cost-based limiting нужен для дорогих API.**

   Один `GET /users/me` и один `POST /export/full-report` не должны стоить одинаково. GraphQL/search/export/AI endpoints требуют weighted tokens.

7. **Observability — часть дизайна.**

   Без метрик по allowed/blocked, key cardinality, algorithm decision, Redis/RLS latency и false positive analysis limiter становится black box, который ломает клиентов без объяснений.

---

## Типичные ошибки и антипаттерны

### 1. Лимит по IP за reverse proxy

Плохо:

```java

String key = request.getRemoteAddr();

```

Почему ломается: за ingress/load balancer это может быть IP proxy, а не клиента. Все пользователи попадают в один bucket.

Лучше: нормализовать client IP на trusted edge и не доверять произвольному `X-Forwarded-For` от клиента.

```java

String key = trustedClientIpExtractor.extract(request);

```

---

### 2. Неатомарный Redis limiter

Плохо:

```java

String value = redis.opsForValue().get(key);

int count = value == null ? 0 : Integer.parseInt(value);

if (count >= limit) {

    return false;

}

redis.opsForValue().set(key, Integer.toString(count + 1));

return true;

```

Почему ломается: race condition. Параллельные requests читают одно значение и все проходят.

Лучше: atomic command/Lua/Bucket4j.

---

### 3. Бесконечное ожидание permission

Плохо:

```java

boolean acquired = limiter.acquirePermission(Duration.ofSeconds(30));

```

Почему ломается: synchronous API начинает копить waiting requests. При перегрузе latency растёт, threads заняты, клиенты timeout-ятся и ретраят.

Лучше для public API:

```java

if (!limiter.tryAcquire()) {

    throw new TooManyRequestsException("rate limit exceeded");

}

```

---

### 4. Один глобальный лимит на всех клиентов

Плохо:

```text

/api/orders -> 1000 rps globally

```

Почему ломается: один tenant может съесть весь бюджет. Остальные получают отказ, хотя не нарушали свои quotas.

Лучше:

```text

/api/orders global safety limit: 5000 rps

/api/orders per tenant: plan-based

/api/orders per user: abuse limit

/api/orders per downstream dependency: client-side concurrency/rate limit

```

---

### 5. Лимит без `Retry-After`

Плохо:

```http

HTTP/1.1 429 Too Many Requests

```

Почему ломается: клиенты не знают, когда повторять, и часто ретраят сразу.

Лучше:

```http

HTTP/1.1 429 Too Many Requests

Retry-After: 10

Content-Type: application/problem+json

```

---

### 6. Лимит до authentication там, где нужен user quota

Плохо: gateway применяет лимит по IP, хотя у API есть API key/user token.

Почему ломается: NAT false positives, невозможность plan-based quota, плохая fairness.

Лучше: два уровня — coarse anonymous/IP limit до auth и точный API key/user/tenant limit после auth.

---

### 7. Rate limiter как замена circuit breaker

Плохо: downstream деградирует, а команда просто снижает RPS.

Почему ломается: rate limiter ограничивает частоту, но не отслеживает failure ratio, half-open recovery, timeout и cascading failures. Для этого нужен circuit breaker + timeout + retry budget + bulkhead.

---

## Практика руками

1. **Реализуй local token bucket.**

   Напиши Java-класс с `tryConsume(cost)`, fake `Clock` и unit tests на refill, burst, empty bucket, concurrent consume. Проверяемый результат: тесты стабильно проходят без `Thread.sleep()`.

2. **Сделай Redis fixed window и покажи boundary burst.**

   Подними Redis через Testcontainers, реализуй `INCR + EXPIRE`, отправь requests около границы окна. Проверяемый результат: увидишь, что за короткий интервал можно пройти почти `2 * limit`.

3. **Сделай sliding log через Redis Sorted Set.**

   Используй Lua script: удалить старые timestamps, посчитать, добавить текущий, выставить TTL. Проверяемый результат: параллельный тест не пропускает больше лимита.

4. **Настрой Spring Cloud Gateway RequestRateLimiter.**

   Подними gateway + Redis + test endpoint. Сделай key resolver по principal и отдельный anonymous/IP fallback. Проверяемый результат: после превышения получаешь `429`.

5. **Проведи load test на false positives.**

   Сымитируй 1000 пользователей с одного IP и 1000 пользователей с разными userId. Проверяемый результат: IP limiter режет нормальных пользователей, user-based limiter — нет.

6. **Добавь metrics и dashboard.**

   Собери counters: allowed, denied, fail-open, Redis errors, decision latency, top route. Проверяемый результат: в Prometheus/Grafana видно blocked ratio по route и key type.

7. **Проверь client retry behavior.**

   Сделай клиент, который ретраит 429 сразу, потом с exponential backoff+jitter. Проверяемый результат: без jitter видишь синхронные волны, с jitter нагрузка распределяется.

---

## Interview questions

### Базовые

1. Что такое rate limiter и чем он отличается от throttling?

2. Какие ресурсы rate limiter может защищать кроме HTTP API?

3. Чем fixed window отличается от sliding window?

4. Почему fixed window даёт burst на границе окна?

5. Как работает token bucket?

6. Как работает leaky bucket?

7. Когда token bucket лучше leaky bucket?

8. Когда sliding log оправдан несмотря на memory cost?

9. Что значит `429 Too Many Requests`?

10. Зачем нужен `Retry-After`?

### System design

11. Где лучше ставить limiter: CDN, gateway, service или client?

12. Как спроектировать limiter для multi-tenant SaaS?

13. Как сделать лимиты разными для Free/Pro/Enterprise plans?

14. Как сделать cost-based limiting для GraphQL/search/export API?

15. Как лимитировать не запросы, а payload size или compute cost?

16. Какой key выбрать для anonymous endpoint?

17. Какой key выбрать для authenticated endpoint?

18. Почему лимит по IP может быть опасен?

19. Как учитывать NAT, VPN и mobile carriers?

20. Как не дать клиенту подделать `X-Forwarded-For`?

### Distributed systems

21. Почему local in-memory limiter не даёт глобальный лимит?

22. Как Redis помогает distributed rate limiter?

23. Почему Redis операции должны быть атомарными?

24. Когда Lua script лучше нескольких Redis commands?

25. Что делать при Redis timeout: fail-open или fail-closed?

26. Как защититься от hotspot key?

27. Как Redis Cluster влияет на limiter keys?

28. Как обеспечить consistency между регионами?

29. Когда eventual consistency acceptable для rate limiting?

30. Как rollout-ить новые лимиты без поломки клиентов?

### Production follow-up

31. Какие метрики обязательны для rate limiter?

32. Как отличить настоящую атаку от false positive?

33. Что делать, если резко вырос процент 429?

34. Как проверить, что limiter не стал latency bottleneck?

35. Как построить alerting по rate limiter?

36. Какой runbook нужен on-call инженеру?

37. Как тестировать limiter под нагрузкой?

38. Как моделировать clients behind NAT?

39. Почему shadow mode полезен?

40. Как безопасно менять лимиты в runtime?

### Senior traps

41. Почему rate limiter не заменяет circuit breaker?

42. Почему rate limiter не заменяет capacity planning?

43. Почему waiting limiter может ухудшить outage?

44. Как retry storm связан с rate limiting?

45. Почему клиенты должны уважать `Retry-After`?

46. Как limiter взаимодействует с cache stampede?

47. Как limiter взаимодействует с queue backpressure?

48. Как сделать limiter для Kafka consumer, который вызывает paid external API?

49. Как объяснить trade-off accuracy vs availability?

50. Что ты выберешь для public API: token bucket в gateway или sliding window в service, и почему?

---

## Шпаргалка на 30 секунд

- Rate limiter = admission control по ключу и ресурсу, не увеличение capacity.

- Базовые алгоритмы: fixed window дешёвый, sliding log точный, sliding counter баланс, token bucket для burst, leaky bucket для smoothing.

- Главные production-риски: wrong key, NAT/proxy, Redis latency, non-atomic updates, retry storm, fail-open/fail-closed.

- Ставь несколько уровней: edge/gateway для abuse, service для business cost, client-side для downstream.

- Для 429 отдавай `Retry-After` и понятный problem response.

- Метрики обязательны: allowed/blocked, decision latency, key cardinality, Redis errors, fail-open, top limited routes.

---

## Что почитать дальше

### Official / English

1. [Spring Cloud Gateway — RequestRateLimiter GatewayFilter Factory](https://docs.spring.io/spring-cloud-gateway/reference/spring-cloud-gateway-server-webflux/gatewayfilter-factories/requestratelimiter-factory.html) — как Spring Cloud Gateway настраивает `RedisRateLimiter`, `burstCapacity`, `replenishRate`, `requestedTokens`.

2. [Spring Cloud Gateway MVC — RateLimiter Filter](https://docs.spring.io/spring-cloud-gateway/reference/spring-cloud-gateway-server-webmvc/filters/ratelimiter.html) — Bucket4j-based limiter и token bucket в gateway layer.

3. [Resilience4j RateLimiter](https://resilience4j.readme.io/docs/ratelimiter) — service/client-side limiting, `limitForPeriod`, `limitRefreshPeriod`, `timeoutDuration`.

4. [Redis tutorial — Rate Limiting in Java Spring with Redis](https://redis.io/tutorials/rate-limiting-in-java-spring-with-redis/) — практический пример limiter-а на Spring + Redis.

5. [Redis tutorial — Build 5 Rate Limiters with Redis](https://redis.io/tutorials/howtos/ratelimiting/) — сравнение fixed window, sliding window, token bucket, leaky bucket.

6. [NGINX `ngx_http_limit_req_module`](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html) — официальный leaky bucket limiter на уровне reverse proxy.

7. [Envoy HTTP rate limit filter](https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/rate_limit_filter) — global rate limiting через external rate limit service.

8. [AWS Architecture Blog — Exponential Backoff and Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/) — почему клиенты без jitter создают синхронные волны нагрузки.

9. [AWS Well-Architected — Control and limit retry calls](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_mitigate_interaction_failure_limit_retries.html) — retries при overload могут ухудшить ситуацию, нужен backoff+jitter.

10. [Cloudflare WAF Rate Limiting Rules](https://developers.cloudflare.com/waf/rate-limiting-rules/) — edge rate limiting для abuse prevention до origin.

### Русские ресурсы

1. [Хабр — Ограничение скорости обработки запросов, или как не уронить свой сервер](https://habr.com/ru/articles/448438/) — базовое сравнение алгоритмов, хорошо для первого прохода.

2. [Хабр / Slurm — Ограничение скорости обработки запросов в nginx](https://habr.com/ru/companies/slurm/articles/329876/) — практическое объяснение `limit_req` и leaky bucket в NGINX.

3. [Хабр / RUVDS — Сравнение алгоритмов ограничения частоты запросов](https://habr.com/ru/companies/ruvds/articles/816243/) — русскоязычный обзор fixed/sliding/token/leaky подходов.

4. [Хабр / Яндекс — YARL: как Яндекс построил распределённый Rate Limiter](https://habr.com/ru/companies/yandex/articles/579778/) — production-level распределённый limiter, полезно для Senior/Lead.

5. [Хабр — проектируем Rate Limiter](https://habr.com/ru/articles/1044528/) — свежий системный разбор с multi-region и Redis/Lua нюансами.

6. [Хабр / DDoS-Guard — Загадка от Жака Фреско: как построить свой Rate Limiter](https://habr.com/ru/companies/ddosguard/articles/908662/) — практический взгляд на Redis-backed token buckets и архитектуру.

### YouTube / видео-направления

1. YouTube: `ByteByteGo Design A Rate Limiter` — короткий system design формат с алгоритмами и trade-offs.

2. YouTube: `System Design Interview Rate Limiter Token Bucket Sliding Window` — удобно для прогонки перед собесом.

3. YouTube: `NGINX rate limiting limit_req leaky bucket` — если нужно понять proxy-level limiter.

4. YouTube: `Redis token bucket rate limiter Java` — практический hands-on по Redis-backed limiter.

5. YouTube: `AWS exponential backoff jitter retries throttling` — рядом с limiter-ом, чтобы не спровоцировать retry storm.

---

## Недостающие смежные темы

- [[08_Integration_Kafka_Redis/Circuit Breaker Retry Timeout Backoff|Circuit Breaker Retry Timeout Backoff]] — limiter без timeout/retry budget/jitter не закрывает overload control.

- [[09_System_Design/Caching Strategy|Caching Strategy]] — rate limiting часто защищает от cache stampede и expensive misses.

- [[08_Integration_Kafka_Redis/Redis Caching Patterns|Redis Caching Patterns]] — Redis как state store для distributed limiter требует понимания TTL, Lua, clustering, eviction.

- [[09_System_Design/API Design|API Design]] — 429 contract, `Retry-After`, error body и rate-limit headers должны быть частью API design.

- [[09_System_Design/Capacity Estimation|Capacity Estimation]] — лимиты должны выводиться из реальной capacity, а не ставиться на глаз.

- [[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]] — readiness/load shedding важны, чтобы limiter не пропускал traffic в неготовый pod.

- [[12_Observability_Production/Observability Master Map|Observability Master Map]] — без метрик limiter превращается в black box.

- Queue Backpressure — важно отличать reject, delay, queue и backpressure.

- Multi-Tenant Architecture — per-tenant fairness, quotas, noisy neighbor isolation.

- API Gateway Patterns — edge/gateway-level enforcement, key extraction, trusted headers, global policies.
