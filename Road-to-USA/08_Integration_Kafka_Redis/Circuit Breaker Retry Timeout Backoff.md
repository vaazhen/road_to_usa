---
type: skill
area: Integration
level: senior
status: repeat
current_score: 3
target_score: 4
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - integration
related:
---

---

# Circuit Breaker Retry Timeout Backoff

## TL;DR

`Timeout`, `Retry`, `Backoff` и `Circuit Breaker` — это не четыре способа «повторить запрос», а четыре разные защиты от частичных отказов в распределённой системе.

`Timeout` ограничивает ожидание одной попытки, `Retry` повторяет только безопасные временные ошибки, `Backoff + jitter` растягивает повторы во времени, а `Circuit Breaker` прекращает поток вызовов к зависимости, которая уже явно деградирует.

Senior-уровень — это не «подключить Resilience4j», а правильно выбрать retryable ошибки, idempotency, порядок обёрток, общий deadline, retry budget, метрики и поведение при деградации.

---

## Mental model

Представь не «клиент вызывает сервис», а диспетчерскую скорой помощи.

Есть пациент — пользовательский запрос. Есть больница — downstream service. Диспетчер звонит в больницу и ждёт ответ.

`Timeout` — правило: «если больница не ответила за 800 мс, больше не висим на линии». Это защищает линию диспетчера от зависания.

`Retry` — правило: «если линия сорвалась или больница временно занята, можно позвонить ещё раз». Но если больница сказала: «такого пациента нет» или «документы неверные», повторять бессмысленно.

`Backoff` — правило: «после неудачного звонка не перезваниваем мгновенно, а ждём 100 мс, потом 300 мс, потом 700 мс». Иначе тысячи диспетчеров одновременно добьют больницу повторными звонками.

`Jitter` — случайный разброс ожидания. Если всем диспетчерам сказать «перезвонить ровно через 1 секунду», они создадут новую волну нагрузки. Если разбросать звонки случайно, больница получает не ударную волну, а более ровный поток.

`Circuit Breaker` — главный диспетчерский рубильник: «мы видим, что больница массово не отвечает; временно перестаём туда звонить и сразу отправляем fallback-сценарий». Через паузу разрешаем несколько тестовых звонков. Если они успешны — возвращаем больницу в работу.

Где метафора ломается так же, как реальная система:

- если звонить повторно по операции «списать деньги», можно списать дважды — нужен `idempotency key`;

- если retry настроен у диспетчера, у районного центра и у федеральной линии одновременно, один пациент создаёт лавину звонков;

- если timeout больше, чем терпение пользователя или upstream gateway, работа продолжается уже после того, как ответ никому не нужен;

- если circuit breaker открыть слишком рано, можно потерять полезный трафик; если слишком поздно — добить зависимость;

- если fallback врёт пользователю «всё успешно», система становится не отказоустойчивой, а неконсистентной.

> [!danger] Главное правило

> Retry без timeout, backoff, jitter, idempotency и budget — это не resilience, а усилитель аварии.

---

## Как это работает внутри

### Карта паттернов

```mermaid

flowchart TD

    A[Caller request] --> B[Overall deadline]

    B --> C[Retry policy]

    C --> D[Per-attempt timeout]

    D --> E[Circuit breaker decision]

    E -->|Closed or Half-Open allowed| F[Remote call]

    E -->|Open| G[Fail fast / fallback]

    F --> H{Result classification}

    H -->|Success| I[Return response]

    H -->|Retryable failure| J[Backoff + jitter]

    J --> C

    H -->|Non-retryable failure| K[Return error]

```

В production эти паттерны почти всегда живут вместе с `Bulkhead`, `Rate Limiter`, `Load Shedding`, `Idempotency`, `Observability` и `SLO`.

| Паттерн         | Что ограничивает                               | От чего защищает                                                | Чего НЕ делает                                                    |
| --------------- | ---------------------------------------------- | --------------------------------------------------------------- | ----------------------------------------------------------------- |
| Timeout         | Время ожидания одной попытки или всей операции | Зависшие сокеты, медленный downstream, занятые threads          | Не уменьшает количество вызовов сам по себе                       |
| Retry           | Количество повторов временной ошибки           | Кратковременные сетевые сбои, 502/503/504, reset connection     | Не лечит постоянную ошибку и не гарантирует безопасность операции |
| Backoff         | Частоту повторов                               | Retry storm, синхронные волны повторов                          | Не решает проблему без jitter и лимитов                           |
| Circuit Breaker | Поток вызовов к плохой зависимости             | Cascading failure, saturation, ожидание заведомо плохих вызовов | Не восстанавливает dependency и не заменяет timeout               |
| Bulkhead        | Конкурентность/ресурсы на dependency           | Истощение общего thread/connection pool                         | Не классифицирует ошибки                                          |
| Retry Budget    | Дополнительную нагрузку от retry               | Взрыв количества запросов при деградации                        | Не заменяет idempotency                                           |

---

### Timeout

Timeout — это верхняя граница ожидания. Важно различать несколько разных timeout-ов.

| Timeout               | Что означает                         | Где задаётся            | Senior-нюанс                                            |
| --------------------- | ------------------------------------ | ----------------------- | ------------------------------------------------------- |
| DNS timeout           | Ожидание DNS resolution              | ОС/JVM/client           | Часто забывают в HTTP latency budget                    |
| Connection timeout    | Время на TCP/TLS connection          | HTTP client             | Маленький для internal network, больше для external API |
| Read/response timeout | Время ожидания ответа после отправки | HTTP client             | Защищает worker threads/event loop от зависания         |
| Per-attempt timeout   | Максимум на одну retry-попытку       | Resilience layer/client | Должен быть меньше overall deadline                     |
| Overall deadline      | Максимум на всю операцию с retries   | Caller/request context  | Главный production guardrail                            |
| Idle timeout          | Время простоя connection             | Pool/proxy/server       | Может неожиданно рвать reused connections               |

> [!warning] Senior-нюанс

> `connectTimeout=1s` не означает, что весь HTTP вызов ограничен одной секундой. Нужен ещё response/read timeout и общий deadline на всю операцию.

Типовая ошибка: поставить `Retry(maxAttempts=3)` и `timeout=2s` на попытку при upstream deadline 3s. В худшем случае операция займёт 6s+backoff, хотя вызывающий сервис уже сдался.

Правильная модель:

```text

overall deadline = 1500 ms

attempt 1 timeout = 400 ms

backoff 1 = 100..250 ms with jitter

attempt 2 timeout = 400 ms

backoff 2 = 200..500 ms with jitter

attempt 3 timeout = остаток deadline, если он есть

```

---

### Retry

Retry нужен только для временных ошибок (`transient faults`). Он должен быть селективным.

| Ошибка                         |                 Обычно retry? | Почему                                                               |
| ------------------------------ | ----------------------------: | -------------------------------------------------------------------- |
| TCP reset / connection refused |                            Да | Может быть краткий network/deploy/restart сбой                       |
| Timeout                        |                        Иногда | Да, если операция безопасна и timeout не означает перегрузку         |
| HTTP 408                       |                        Иногда | Request timeout может быть временным                                 |
| HTTP 429                       |        Да, но с `Retry-After` | Нужно уважать rate limit сервера                                     |
| HTTP 500                       |                        Иногда | Зависит от API: может быть transient, а может быть deterministic bug |
| HTTP 502/503/504               |                      Часто да | Типичные temporary gateway/upstream failures                         |
| HTTP 400                       |                           Нет | Ошибка клиента, повтор не поможет                                    |
| HTTP 401/403                   |                           Нет | Нужна auth/permission логика, не retry                               |
| HTTP 404                       |                    Обычно нет | Исключения: eventual consistency/read-after-write                    |
| Optimistic lock failure        | Да, но вся транзакция целиком | Повторять нужно бизнес-операцию, а не только SQL statement           |
| Duplicate key                  |                    Обычно нет | Может быть успешный предыдущий запрос или bug в idempotency          |

> [!success] Хороший retry

> Повторяет только безопасные операции, только retryable ошибки, с ограничением по попыткам/времени, с backoff+jitter, с idempotency и метриками.

> [!danger] Плохой retry

> Повторяет всё подряд, включая `POST /charge`, `400`, `401`, validation errors и операции без idempotency key.

---

### Backoff и jitter

Backoff отвечает за паузу между попытками. Без него retry превращается в мгновенный удар по уже деградирующему сервису.

| Стратегия           | Формула                                    | Поведение                          | Когда использовать                                   |
| ------------------- | ------------------------------------------ | ---------------------------------- | ---------------------------------------------------- |
| Fixed delay         | `delay = 100ms`                            | Простая равномерная пауза          | Только для низкой нагрузки и простых локальных задач |
| Linear backoff      | `delay = base * attempt`                   | Растёт медленно                    | Редко нужен для highload HTTP                        |
| Exponential backoff | `delay = base * multiplier^attempt`        | Быстро снижает частоту повторов    | Базовая стратегия для remote calls                   |
| Exponential + cap   | `min(maxDelay, exponential)`               | Не даёт задержке стать бесконечной | Почти всегда в production                            |
| Full jitter         | `random(0, cappedDelay)`                   | Хорошо размазывает волну повторов  | Хороший дефолт для массовых клиентов                 |
| Equal jitter        | `cappedDelay/2 + random(0, cappedDelay/2)` | Меньше разброс, чем full jitter    | Когда нужна минимальная гарантированная пауза        |
| Decorrelated jitter | `random(base, previous * 3)`               | Плавнее при длинных сериях         | Для клиентов с долгими retries/queues                |

Минимальная Java-реализация full jitter:

```java

package demo;



import java.time.Duration;

import java.util.concurrent.ThreadLocalRandom;



public final class Backoff {

    private Backoff() {

    }



    public static Duration fullJitter(int attempt, Duration base, Duration maxDelay) {

        if (attempt < 1) {

            throw new IllegalArgumentException("attempt must be >= 1");

        }

        long baseMillis = base.toMillis();

        long maxMillis = maxDelay.toMillis();

        long exponential = baseMillis * (1L << Math.min(attempt - 1, 30));

        long capped = Math.min(exponential, maxMillis);

        long jittered = ThreadLocalRandom.current().nextLong(capped + 1);

        return Duration.ofMillis(jittered);

    }

}

```

---

### Circuit Breaker

Circuit Breaker — это state machine, которая решает: разрешить вызов к зависимости или сразу fail fast.

```mermaid

stateDiagram-v2

    [*] --> CLOSED

    CLOSED --> OPEN: failure/slow-call rate >= threshold

    OPEN --> HALF_OPEN: waitDurationInOpenState elapsed

    HALF_OPEN --> CLOSED: permitted test calls successful

    HALF_OPEN --> OPEN: test calls fail or are slow

    CLOSED --> DISABLED: manual config

    DISABLED --> CLOSED: manual config

    CLOSED --> FORCED_OPEN: manual config

    FORCED_OPEN --> CLOSED: manual config

```

| Состояние      | Что происходит                                   | Что важно                                                                      |
| -------------- | ------------------------------------------------ | ------------------------------------------------------------------------------ |
| `CLOSED`       | Все вызовы проходят, breaker собирает статистику | Нужен `minimumNumberOfCalls`, иначе breaker дёргается от малого числа запросов |
| `OPEN`         | Вызовы сразу отклоняются                         | Downstream получает паузу на восстановление                                    |
| `HALF_OPEN`    | Пропускается ограниченное число тестовых вызовов | Нельзя открыть шлюз сразу для всей нагрузки                                    |
| `FORCED_OPEN`  | Принудительно открыт                             | Полезно для emergency kill switch                                              |
| `DISABLED`     | Не влияет на вызовы                              | Полезно для диагностики, но опасно забыть                                      |
| `METRICS_ONLY` | Собирает метрики, не блокирует                   | Хорошо для безопасного внедрения                                               |

Типовые параметры Resilience4j CircuitBreaker:

| Параметр                                | Что делает                       | Senior-настройка                          |
| --------------------------------------- | -------------------------------- | ----------------------------------------- |
| `slidingWindowType`                     | Count-based или time-based окно  | Time-based лучше для неровного трафика    |
| `slidingWindowSize`                     | Размер окна статистики           | Не должен быть слишком маленьким          |
| `minimumNumberOfCalls`                  | Минимум вызовов до оценки        | Защита от открытия на 2 ошибках из 3      |
| `failureRateThreshold`                  | Процент ошибок для открытия      | Обычно 30-70%, зависит от dependency/SLO  |
| `slowCallRateThreshold`                 | Процент медленных вызовов        | Нужен, потому что latency тоже failure    |
| `slowCallDurationThreshold`             | Порог медленного вызова          | Привязан к latency budget                 |
| `waitDurationInOpenState`               | Сколько ждать до half-open       | Должен учитывать recovery time dependency |
| `permittedNumberOfCallsInHalfOpenState` | Тестовые вызовы                  | Не ставить слишком много на high traffic  |
| `recordExceptions`                      | Какие исключения считать failure | Не все ошибки должны открывать breaker    |
| `ignoreExceptions`                      | Какие исключения игнорировать    | Например validation/business exceptions   |

---

### Порядок обёрток

Порядок влияет на семантику метрик, нагрузку и fallback.

```mermaid

flowchart LR

    A[Caller] --> B[Overall deadline]

    B --> C[Retry]

    C --> D[Backoff + jitter]

    C --> E[Per-attempt timeout]

    E --> F[Circuit breaker permission]

    F --> G[Bulkhead]

    G --> H[HTTP call]

```

Нет одного вечного порядка для всех систем. Но есть правила.

| Решение                                                        | Плюс                                        | Минус                                                            |
| -------------------------------------------------------------- | ------------------------------------------- | ---------------------------------------------------------------- |
| Circuit Breaker считает каждую попытку retry                   | Быстро видит деградацию                     | Один пользовательский запрос может дать несколько failure events |
| Circuit Breaker считает финальный результат после всех retries | Меньше ложных открытий                      | Скрывает per-attempt деградацию                                  |
| Timeout на каждую попытку                                      | Не зависает отдельная попытка               | Без overall deadline можно превысить бюджет                      |
| Timeout вокруг всей операции                                   | Жёстко держит SLA caller-а                  | Нужно корректно отменять внутренние попытки                      |
| Retry внутри circuit breaker                                   | Breaker видит final outcome                 | Retry может создавать нагрузку до открытия                       |
| Circuit breaker внутри retry                                   | Open breaker быстро режет повторные попытки | Нужно аккуратно считать `CallNotPermittedException`              |

> [!tip] Практический дефолт

> Для HTTP client в Java обычно начинают с: overall deadline на уровне use case, per-attempt timeout внутри retry, backoff+jitter между попытками, circuit breaker с метриками по dependency, bulkhead на concurrency, retry только для idempotent/retry-safe операций.

---

### Retry amplification

Если 5 слоёв микросервисов делают по 3 попытки, один пользовательский запрос может превратиться в 243 downstream-вызова.

```text

3 attempts ^ 5 layers = 243 calls

```

| Где стоит retry     | Риск                                           |
| ------------------- | ---------------------------------------------- |
| API Gateway         | Повторяет весь request, может быть дорого      |
| BFF                 | Может не знать idempotency downstream операций |
| Service A           | Может повторить orchestration                  |
| Service B           | Может повторить DB/API calls                   |
| HTTP client library | Часто включается незаметно                     |
| SDK cloud provider  | Уже имеет retries по умолчанию                 |
| Queue consumer      | Может повторить сообщение поверх HTTP retries  |

Senior-подход: retry должен быть размещён на правильном уровне владения семантикой. Если только domain service знает, безопасно ли повторить операцию, retry нельзя прятать глубоко в generic HTTP client.

---

### Resilience4j в Spring Boot

Минимальная конфигурация для dependency `payment-provider`:

```yaml

resilience4j:

  circuitbreaker:

    instances:

      payment-provider:

        slidingWindowType: TIME_BASED

        slidingWindowSize: 60

        minimumNumberOfCalls: 50

        failureRateThreshold: 50

        slowCallRateThreshold: 50

        slowCallDurationThreshold: 800ms

        waitDurationInOpenState: 30s

        permittedNumberOfCallsInHalfOpenState: 5

        automaticTransitionFromOpenToHalfOpenEnabled: true

  retry:

    instances:

      payment-provider:

        maxAttempts: 3

        waitDuration: 100ms

        enableExponentialBackoff: true

        exponentialBackoffMultiplier: 2

        enableRandomizedWait: true

        randomizedWaitFactor: 0.5

        retryExceptions:

          - java.io.IOException

          - java.net.SocketTimeoutException

  timelimiter:

    instances:

      payment-provider:

        timeoutDuration: 800ms

        cancelRunningFuture: true

  bulkhead:

    instances:

      payment-provider:

        maxConcurrentCalls: 50

        maxWaitDuration: 0

```

> [!warning] Конфиг не универсален

> Эти числа нельзя копировать вслепую. Они зависят от latency budget, SLO, QPS, downstream capacity, p95/p99 latency, thread model и стоимости операции.

Программная композиция через Resilience4j decorators:

```java

package demo;



import io.github.resilience4j.circuitbreaker.CircuitBreaker;

import io.github.resilience4j.circuitbreaker.CircuitBreakerConfig;

import io.github.resilience4j.retry.Retry;

import io.github.resilience4j.retry.RetryConfig;

import java.io.IOException;

import java.time.Duration;

import java.util.function.Supplier;



public class ResilientCallExample {

    public static void main(String[] args) {

        CircuitBreaker circuitBreaker = CircuitBreaker.of("payment", CircuitBreakerConfig.custom()

                .failureRateThreshold(50)

                .minimumNumberOfCalls(20)

                .slidingWindowSize(100)

                .waitDurationInOpenState(Duration.ofSeconds(30))

                .build());



        Retry retry = Retry.of("payment", RetryConfig.custom()

                .maxAttempts(3)

                .waitDuration(Duration.ofMillis(100))

                .retryExceptions(IOException.class)

                .build());



        Supplier<String> remoteCall = () -> "ok";

        Supplier<String> protectedCall = CircuitBreaker.decorateSupplier(circuitBreaker,

                Retry.decorateSupplier(retry, remoteCall));



        String result = protectedCall.get();

        System.out.println(result);

    }

}

```

---

## Senior answer (30-60 секунд на собесе)

Circuit breaker, retry, timeout и backoff — это client-side resilience patterns для управления partial failures при вызовах удалённых зависимостей.

Timeout ограничивает ожидание, retry повторяет только transient и безопасные ошибки, backoff с jitter не даёт retry превратиться в storm, а circuit breaker временно прекращает вызовы к зависимости, если по sliding window видно слишком много ошибок или медленных ответов.

В production это нужно, чтобы не получить cascading failure: занятые threads, исчерпанный connection pool, retry amplification и рост latency по всей цепочке. Под капотом breaker — state machine `closed/open/half-open`, retry — policy по исключениям/кодам/попыткам, timeout — deadline на попытку или операцию, backoff — функция задержки между попытками.

Ломается это на неидемпотентных операциях, ретраях на всех слоях, отсутствии jitter, слишком больших timeout-ах, fallback-ах, которые скрывают ошибки, и неверном порядке decorators. Trade-off: мы повышаем устойчивость к временным сбоям, но добавляем latency, сложность, вероятность дублирования операций и риск скрыть настоящую деградацию. Не использовать retry для deterministic ошибок, неидемпотентных side effects без ключа идемпотентности, low-latency hot path без бюджета и случаев, где правильнее fail fast или поставить queue.

---

## Production case

Симптом: после деградации внешнего payment provider у checkout-service вырос p99 latency с 700 мс до 25 секунд. Количество активных servlet threads дошло до лимита, Hikari pool начал отдавать timeouts, Kubernetes начал рестартовать pod-ы из-за failed readiness, а provider получил ещё больше трафика именно в момент аварии.

Гипотезы:

- provider реально лежит;

- сеть между кластерами деградировала;

- connection pool к базе слишком маленький;

- в checkout появился slow SQL;

- GC pause держит threads;

- retry усиливает проблему.

Как проверяли:

- сравнили `http.client.requests` по status/outcome/uri/provider;

- посмотрели p95/p99 latency по provider calls;

- сняли thread dump: много threads висело на HTTP read;

- проверили config HTTP client: connect timeout был, read/response timeout фактически не ограничивал весь call;

- по логам provider увидели волны повторов каждые 1 секунду;

- в tracing увидели, что gateway, checkout и внутренний payment-client делали retries независимо;

- проверили бизнес-события: часть charge requests повторялась без idempotency key.

Root cause: комбинация плохих защит. Retry был включён на трёх слоях, backoff был fixed `1s` без jitter, timeout на попытку был больше upstream deadline, circuit breaker не был включён, а `POST /charge` повторялся без idempotency key. Один пользовательский checkout мог создать десятки запросов к уже деградирующему provider.

Фикс:

1. Ввели `Idempotency-Key` на charge operation и сохранили ключ в таблице платежных попыток.

2. Оставили retry только на уровне payment domain client, где понятна бизнес-семантика.

3. Ограничили retry: максимум 2-3 попытки, только `IOException`, timeout, `502`, `503`, `504`, `429` с учётом `Retry-After`.

4. Добавили per-attempt timeout 700 мс и overall deadline 1800 мс.

5. Включили exponential backoff с jitter.

6. Добавили circuit breaker: time-based window 60s, `minimumNumberOfCalls=100`, `failureRateThreshold=50`, `slowCallRateThreshold=60`, `slowCallDurationThreshold=800ms`, open 30s, half-open 10 пробных вызовов.

7. Добавили bulkhead на provider: максимум 50 concurrent calls, без ожидания очереди.

8. Fallback изменили с «успешно оплатили» на честный `PAYMENT_PENDING` с async reconciliation.

9. Добавили dashboard: breaker state, retries per request, timeout count, fallback count, rejected by bulkhead, dependency latency.

Как предотвратили повтор:

- завели retry budget: retries не больше 10-15% от successful calls за окно;

- добавили chaos test через Toxiproxy/WireMock: latency spike, 503 burst, connection reset;

- добавили alert: breaker open > 2 минут, retry rate > budget, p99 dependency > SLO;

- запретили retries в generic RestClient builder без явного policy;

- добавили архитектурное правило: каждый external POST должен иметь idempotency strategy;

- провели game day: provider slow, provider down, provider returns partial 500.

---

## Что упускают на Middle, но обязаны знать на Senior

### 1. Timeout бывает не один

Middle часто говорит: «поставим timeout». Senior уточняет: connect timeout, response/read timeout, per-attempt timeout, overall deadline, idle timeout, proxy timeout и caller deadline — разные вещи. Если они не согласованы, система продолжает работать после отмены запроса или обрывается раньше нужного.

### 2. Retry требует idempotency и классификации ошибок

Retry — это не `catch Exception -> повторить`. Нужно знать, какие ошибки transient, какие permanent, какие операции безопасны, есть ли idempotency key, как обрабатывается duplicate response и где хранится результат первой попытки.

### 3. Backoff без jitter создаёт волны

Exponential backoff без случайного разброса лучше мгновенных retry, но при большом числе клиентов всё равно создаёт синхронные пики. Full jitter/decorrelated jitter часто важнее, чем идеальная формула backoff.

### 4. Circuit breaker не заменяет timeout

Breaker принимает решение на основе статистики, но сам вызов может зависнуть без timeout. Timeout защищает текущую попытку, breaker защищает будущие попытки.

### 5. Порядок decorators меняет поведение

Если breaker считает каждую retry-попытку, он откроется быстрее. Если breaker считает только финальный результат после retries, метрики будут мягче. Это не косметика, а production behavior.

### 6. Retry amplification убивает системы быстрее исходного сбоя

На Senior-собесе часто спрашивают: «что будет, если 4 сервиса в цепочке делают по 3 retries?». Ответ: до `3^4 = 81` вызова на один user request, плюс очереди, thread starvation и новые timeouts.

### 7. Fallback должен быть честным

Fallback не должен превращать failed write в fake success. Хороший fallback снижает blast radius: cached read, degraded response, pending state, queue for later. Плохой fallback создаёт silent data loss.

### 8. Метрики должны быть по dependency и outcome

Недостаточно видеть общий error rate. Нужны метрики: attempts per logical request, retry count, timeout count, breaker transitions, open duration, half-open result, bulkhead rejection, fallback count, downstream latency.

---

## Типичные ошибки и антипаттерны

### 1. Retry без timeout

Плохо:

```java

package demo;



public class PaymentClient {

    private final RemoteGateway gateway;



    public PaymentClient(RemoteGateway gateway) {

        this.gateway = gateway;

    }



    public String charge(String orderId) {

        for (int attempt = 1; attempt <= 3; attempt++) {

            try {

                return gateway.charge(orderId);

            } catch (RuntimeException ignored) {

                // retry everything

            }

        }

        throw new IllegalStateException("payment failed");

    }

}



interface RemoteGateway {

    String charge(String orderId);

}

```

Почему ломается: если `gateway.charge()` завис на 30 секунд, retry не помогает. Ты просто держишь thread. Retry должен ограничивать не только количество попыток, но и время каждой попытки и всей операции.

---

### 2. Retry всего подряд

Плохо:

```java

package demo;



public class BadRetryPolicy {

    public boolean shouldRetry(int httpStatus) {

        return httpStatus >= 400;

    }

}

```

Почему ломается: `400`, `401`, `403`, большая часть `404` — не transient errors. Повтор увеличивает нагрузку и шум, но не повышает шанс успеха.

Лучше:

```java

package demo;



public class HttpRetryPolicy {

    public boolean shouldRetry(int status) {

        return status == 408 || status == 429 || status == 502 || status == 503 || status == 504;

    }

}

```

---

### 3. Неидемпотентный POST без idempotency key

Плохо:

```java

package demo;



public class ChargeService {

    private final PaymentGateway gateway;



    public ChargeService(PaymentGateway gateway) {

        this.gateway = gateway;

    }



    public void charge(String orderId, long cents) {

        gateway.charge(orderId, cents);

    }

}



interface PaymentGateway {

    void charge(String orderId, long cents);

}

```

Почему ломается: первый запрос мог списать деньги, но ответ потерялся по сети. Retry создаст второе списание.

Лучше: передавать idempotency key и хранить результат попытки.

```java

package demo;



import java.util.UUID;



public class SafeChargeService {

    private final PaymentGatewayWithIdempotency gateway;



    public SafeChargeService(PaymentGatewayWithIdempotency gateway) {

        this.gateway = gateway;

    }



    public void charge(String orderId, long cents) {

        String idempotencyKey = UUID.nameUUIDFromBytes(orderId.getBytes()).toString();

        gateway.charge(orderId, cents, idempotencyKey);

    }

}



interface PaymentGatewayWithIdempotency {

    void charge(String orderId, long cents, String idempotencyKey);

}

```

---

### 4. Fixed backoff без jitter

Плохо:

```java

package demo;



public class FixedDelay {

    public long delayMillis(int attempt) {

        return 1000;

    }

}

```

Почему ломается: все клиенты повторяют запросы ровно через 1 секунду. Получается пульсирующая нагрузка: spike -> failure -> spike -> failure.

Лучше:

```java

package demo;



import java.util.concurrent.ThreadLocalRandom;



public class JitterDelay {

    public long delayMillis(int attempt) {

        long cap = Math.min(1000L * (1L << Math.min(attempt - 1, 10)), 30_000L);

        return ThreadLocalRandom.current().nextLong(cap + 1);

    }

}

```

---

### 5. Circuit breaker с маленьким окном

Плохо:

```yaml

resilience4j:

  circuitbreaker:

    instances:

      catalog:

        slidingWindowSize: 4

        minimumNumberOfCalls: 4

        failureRateThreshold: 50

```

Почему ломается: два случайных сбоя из четырёх вызовов открывают breaker. Для low traffic это может быть ложное срабатывание, для high traffic — слишком шумный сигнал.

---

### 6. Fallback скрывает failed write

Плохо:

```java

package demo;



public class PaymentFallback {

    public PaymentResult fallback(Exception exception) {

        return new PaymentResult("SUCCESS");

    }

}



record PaymentResult(String status) {

}

```

Почему ломается: пользователь и система думают, что платёж прошёл, хотя он не прошёл. Это silent data corruption.

Лучше:

```java

package demo;



public class HonestPaymentFallback {

    public PaymentResult fallback(Exception exception) {

        return new PaymentResult("PENDING_RETRY");

    }

}



record PaymentResult(String status) {

}

```

---

### 7. Retry внутри транзакции с долгим lock holding

Плохо:

```java

package demo;



import org.springframework.transaction.annotation.Transactional;



public class OrderService {

    private final PaymentGateway gateway;



    public OrderService(PaymentGateway gateway) {

        this.gateway = gateway;

    }



    @Transactional

    public void placeOrder(String orderId) {

        // insert order and lock rows

        gateway.charge(orderId, 1000);

        // update order status

    }

}

```

Почему ломается: remote call + retry внутри DB transaction держит locks и connection дольше. При деградации provider ты получаешь не только payment issue, но и DB contention.

---

### 8. Blocking sleep на Reactor event loop

Плохо:

```java

package demo;



import reactor.core.publisher.Mono;



public class BadReactiveRetry {

    public Mono<String> call() {

        return Mono.fromCallable(() -> {

            Thread.sleep(1000);

            return "ok";

        });

    }

}

```

Почему ломается: если это выполняется на event loop, ты блокируешь поток, который должен обслуживать много соединений. В Reactor использовать retry operators, scheduler-aware APIs и не блокировать event loop.

---

## Практика руками

### 1. Собрать Resilience4j client против WireMock

Задание: поднять WireMock endpoint, который первые 2 запроса отдаёт `503`, потом `200`. Настроить retry максимум 3 попытки с backoff+jitter.

Проверяемый результат: один logical request делает 3 attempts, возвращает `200`, в метриках видно 2 retries.

---

### 2. Доказать retry amplification

Задание: сделать цепочку из трёх локальных сервисов A -> B -> C. На каждом уровне поставить 3 retries. C всегда возвращает `503`.

Проверяемый результат: один запрос к A создаёт до 27 вызовов к C. Потом убрать retries с промежуточных уровней и оставить только один semantic retry.

---

### 3. Проверить circuit breaker transitions

Задание: настроить breaker `minimumNumberOfCalls=10`, `failureRateThreshold=50`, `waitDurationInOpenState=5s`. Отправить 10 вызовов, 6 из них failed.

Проверяемый результат: состояние `CLOSED -> OPEN -> HALF_OPEN -> CLOSED/OPEN`, transitions видны в logs/metrics.

---

### 4. Сравнить fixed delay и jitter

Задание: запустить 100 concurrent clients, каждый делает retry после failure. Вариант A: fixed delay 1s. Вариант B: full jitter до 1s.

Проверяемый результат: при fixed delay на графике видны пики, при jitter нагрузка размазана.

---

### 5. Протестировать timeout budget

Задание: настроить upstream deadline 2s, downstream endpoint sleep 1500ms, retry 3 attempts. Сначала без overall deadline, потом с ним.

Проверяемый результат: без overall deadline операция уходит за 4.5s+, с overall deadline останавливается до 2s.

---

### 6. Проверить idempotency на POST

Задание: endpoint `POST /charge` первый раз выполняет side effect, но возвращает timeout. Retry приходит с тем же `Idempotency-Key`.

Проверяемый результат: side effect выполнен один раз, второй вызов возвращает сохранённый результат первой попытки.

---

### 7. Подключить observability

Задание: включить Actuator + Micrometer metrics для Resilience4j. Построить dashboard по retries, breaker state, timeout count, fallback count.

Проверяемый результат: при искусственной деградации видно, что именно сработало: timeout, retry, breaker или bulkhead.

---

## Interview questions

1. Чем timeout отличается от circuit breaker?

2. Когда retry полезен, а когда вреден?

3. Какие HTTP status codes обычно можно retry, а какие нельзя?

4. Почему retry без idempotency опасен?

5. Зачем нужен jitter, если уже есть exponential backoff?

6. Что такое retry amplification?

7. Что означает `half-open` состояние circuit breaker?

8. Как выбрать `minimumNumberOfCalls` и `slidingWindowSize`?

9. Где должен жить retry: в gateway, service, repository, HTTP client или SDK?

10. Как связаны timeout, retry и overall deadline?

### 50 follow-up questions

1. Что будет, если timeout на downstream больше timeout-а upstream gateway?

2. Почему `connectTimeout` не покрывает всё время HTTP запроса?

3. Какие проблемы создаёт retry внутри DB transaction?

4. Почему `POST` не всегда нельзя retry, но почти всегда нужен idempotency key?

5. Как обрабатывать `429 Too Many Requests`?

6. Как использовать `Retry-After` header?

7. Почему `404` иногда можно retry в eventual consistency системах?

8. Почему `500` не всегда retryable?

9. Что такое retry budget?

10. Чем retry budget отличается от max attempts?

11. Как breaker должен учитывать slow calls?

12. Почему latency spike может быть опаснее error spike?

13. Что будет, если breaker открывается на low traffic dependency?

14. Когда лучше `time-based` sliding window, а когда `count-based`?

15. Что такое fallback и почему он может быть опасен?

16. Какие fallback-и допустимы для read path?

17. Какие fallback-и допустимы для write path?

18. Почему fallback не должен возвращать fake success?

19. Как тестировать circuit breaker в integration tests?

20. Как тестировать retry без `Thread.sleep()` в тестах?

21. Почему fixed delay создаёт retry waves?

22. Чем full jitter отличается от equal jitter?

23. Когда decorrelated jitter лучше обычного exponential backoff?

24. Что произойдёт, если все pod-ы стартуют одновременно и начинают warmup с retry?

25. Как совместить retry и Kubernetes liveness/readiness?

26. Почему liveness probe не должна рестартовать pod из-за временной деградации dependency?

27. Как breaker state должен попадать в alerting?

28. Нужно ли включать breaker state в readiness?

29. Почему generic retry на все outbound calls опасен?

30. Как понять, что retry реально помогает, а не ухудшает систему?

31. Какие метрики нужны для retry?

32. Какие метрики нужны для timeout?

33. Какие метрики нужны для circuit breaker?

34. Какие метрики нужны для fallback?

35. Как distributed tracing показывает retry attempts?

36. Почему один logical request должен иметь общий correlation id для всех attempts?

37. Как не залогировать PII при логировании failed attempts?

38. Как retry взаимодействует с message queues?

39. Чем retry HTTP request отличается от redelivery Kafka message?

40. Почему retries в SDK cloud provider могут конфликтовать с вашими retries?

41. Когда лучше использовать queue вместо synchronous retry?

42. Когда лучше fail fast без retry?

43. Как Bulkhead дополняет circuit breaker?

44. Чем Bulkhead отличается от Rate Limiter?

45. Что будет, если bulkhead queue слишком большая?

46. Почему thread pool bulkhead может ухудшить latency?

47. Как timeout работает в WebFlux/Reactor?

48. Почему `block()` в reactive flow ломает resilience model?

49. Как virtual threads меняют, но не отменяют проблему timeouts?

50. Как объяснить бизнесу, почему «повторить ещё 10 раз» ухудшит доступность?

---

## Шпаргалка на 30 секунд

- Timeout ограничивает ожидание; Retry повторяет transient failure; Backoff+jitter растягивает попытки; Circuit Breaker fail-fast режет поток к плохой dependency.

- Retry делать только для retry-safe/idempotent операций и конкретных ошибок: network, timeout, 502/503/504, иногда 429 с `Retry-After`.

- Всегда нужен overall deadline: сумма attempts + backoff не должна превышать budget caller-а.

- Backoff без jitter создаёт синхронные волны повторов.

- Circuit breaker не заменяет timeout; timeout защищает текущий вызов, breaker — будущие вызовы.

- Следить за attempts per logical request, retry rate, breaker state, timeout count, fallback count и downstream p99.

---

## Что почитать дальше

### Официальные и англоязычные источники

1. [Resilience4j CircuitBreaker docs](https://resilience4j.readme.io/docs/circuitbreaker) — состояния breaker-а, sliding window, failure rate, slow calls, настройки.

2. [Resilience4j Retry docs](https://resilience4j.readme.io/docs/retry) — retry registry, retry config, predicates, events.

3. [Resilience4j TimeLimiter docs](https://resilience4j.readme.io/docs/timeout) — timeout вокруг future/async calls.

4. [Spring Cloud Circuit Breaker Resilience4j docs](https://docs.spring.io/spring-cloud-circuitbreaker/docs/current/reference/html/spring-cloud-circuitbreaker-resilience4j.html) — интеграция Spring Cloud Circuit Breaker и Resilience4j.

5. [AWS Builders Library — Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) — один из лучших production-разборов, почему retry может добить систему.

6. [AWS Architecture Blog — Exponential Backoff And Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/) — практическое сравнение jitter-стратегий.

7. [Martin Fowler — Circuit Breaker](https://martinfowler.com/bliki/CircuitBreaker.html) — классическое объяснение паттерна и state machine.

8. [Google SRE Book — Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/) — про cascading failures, load shedding и production-мышление.

### Русские источники

1. [Хабр / Ozon Банк — Почему retry и timeout могут ухудшить отказоустойчивость](https://habr.com/ru/companies/ozonbank/articles/1027142/) — свежий русскоязычный production-разбор, почему эти паттерны опасны без бюджета и системного подхода.

2. [Хабр / Яндекс — Хороший ретрай, плохой ретрай](https://habr.com/ru/companies/yandex/articles/762678/) — полезно про retry budget, retry circuit breaker и сравнение стратегий.

3. [Хабр — Краткое сравнение библиотек отказоустойчивости на JVM](https://habr.com/ru/articles/645377/) — обзор JVM-библиотек: Resilience4j, Failsafe, MicroProfile Fault Tolerance.

4. [Хабр — Лучшие практики создания отказоустойчивых систем](https://habr.com/ru/articles/896638/) — хороший общий обзор с акцентом на observability и проверку отказоустойчивости.

5. [Хабр / VK — Подстилая соломку, или как выжить в ситуационном центре](https://habr.com/ru/companies/vk/articles/945292/) — полезно про проверку паттернов через chaos/game day.

### YouTube

1. [How To Integrate Circuit Breaker And Retry In A Spring Boot Application](https://www.youtube.com/watch?v=RZFJLeHf5kw) — практический разбор Resilience4j + Spring Boot.

2. [Resilience4j Tutorial with Spring Boot | Circuit Breaker, Retry](https://www.youtube.com/watch?v=9AXAUlp3DBw) — видео с реализацией основных модулей Resilience4j.

3. YouTube search: `Resilience4j Spring Boot Circuit Breaker Retry TimeLimiter` — лучше искать свежие видео под Spring Boot 3.x/4.x, потому что старые туториалы часто используют устаревшие зависимости.

4. YouTube search: `AWS retry backoff jitter Marc Brooker` — хорошие доклады/разборы вокруг backoff+jitter от AWS-подхода.

---

## Недостающие смежные темы

- Bulkhead Pattern — ограничение concurrency по dependency; без него circuit breaker не спасает общий thread pool.

- Rate Limiting — ограничивает входящий/исходящий RPS, дополняет retry и breaker.

- Idempotency Keys — обязательная тема для безопасных retries на write operations.

- Load Shedding — как честно отбрасывать лишнюю нагрузку вместо накопления очередей.

- Timeout Budgeting — отдельная тема про распределение latency budget по цепочке сервисов.

- [[12_Observability_Production/Observability Master Map|Observability Master Map]] — retries/breakers бесполезны без метрик, алертов и трассировки attempts.

- Kafka Consumer Reliability — retry/redelivery/DLQ в async системах устроены иначе, чем HTTP retry.

- [[06_Spring_Enterprise/WebFlux Reactor|WebFlux Reactor]] — timeouts/retries в reactive code имеют другие failure modes из-за event loop и cancellation.
