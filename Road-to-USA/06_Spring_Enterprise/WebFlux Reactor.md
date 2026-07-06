---
type: skill
area: Spring
level: senior
status: weak
current_score: 2
target_score: 3
priority: P1
review: 2026-07-03
tags:
  - senior
  - java-backend
  - spring
related:
---

---

# WebFlux Reactor

## TL;DR

Spring WebFlux + Project Reactor — это reactive/non-blocking стек Spring для обработки большого количества одновременных I/O-операций малым числом потоков. Он не делает CPU-код быстрее и не спасает blocking JDBC/legacy SDK; он выигрывает там, где запросы много ждут сеть, БД, брокер или downstream API.

Senior-суть: WebFlux — это не «асинхронный MVC», а другой execution model: `Publisher` ничего не делает до subscription, backpressure управляет demand, event loop нельзя блокировать, а context живёт не в `ThreadLocal`, а в Reactor `Context`.

Версия в этой заметке: Spring Framework 6.2/7.x, Spring Boot 3.5/4.x, Reactor Core 3.7/3.8, Java 21–25. Для blocking Servlet stack + virtual threads смотри отдельную заметку Java Virtual Threads.

---

## Mental model

Представь аэропортовый багажный конвейер, но с двумя важными правилами.

Первое: пассажир не получает все чемоданы сразу. Он показывает карточку: «готов принять ещё 10 чемоданов». Это `request(10)` в Reactive Streams. Конвейер не должен завалить пассажира тысячей чемоданов, если тот попросил десять. Это backpressure.

Второе: у конвейера есть несколько диспетчеров, которые не таскают чемоданы руками. Они только быстро переключают стрелки, читают штрихкоды и направляют поток. Это Netty event loop threads. Если диспетчер пошёл сам таскать тяжёлый чемодан и застрял на 2 секунды, встаёт не один пассажир, а весь сектор конвейера. Это blocking call на event loop.

Где метафора ломается так же, как реальный WebFlux:

> [!warning] Где обычно ошибаются

> - Если никто не приложил карточку к конвейеру, чемоданы не поедут — `Mono`/`Flux` чаще всего cold и не выполняются без subscription.

> - Если в середине конвейера поставить старую ручную будку, поток станет blocking — JDBC, `Thread.sleep`, sync HTTP client, file I/O на event loop ломают модель.

> - Если каждый участок конвейера перекладывать на новый терминал, появятся лишние перевозки — бессмысленные `publishOn`/`subscribeOn` создают overhead.

> - Если пассажир передал записку в кармане диспетчера, она потеряется при смене диспетчера — `ThreadLocal`/MDC без context propagation ломается при thread hopping.

> - Если багаж слишком тяжёлый для всех диспетчеров, reactive не поможет — CPU-bound work требует parallelism/worker pool, а не event loop.

---

## Как это работает внутри

### Главная карта

```mermaid

flowchart TD

    A[HTTP request] --> B[Reactor Netty EventLoop]

    B --> C[HttpHandler]

    C --> D[WebHandler / DispatcherHandler]

    D --> E[HandlerMapping]

    E --> F[HandlerAdapter]

    F --> G[Controller or HandlerFunction]

    G --> H[Mono / Flux pipeline]

    H --> I[Subscription]

    I --> J[request n backpressure]

    J --> K[Non-blocking I/O or Scheduler]

    K --> L[HttpMessageWriter]

    L --> M[HTTP response]

```

Spring WebFlux — это reactive web stack поверх Reactive Streams. В Spring Boot `spring-boot-starter-webflux` по умолчанию поднимает Reactor Netty, хотя WebFlux может работать и поверх Servlet containers через non-blocking Servlet API.

Ключевой смысл: request thread не держится за один запрос до конца. Event loop принимает событие, запускает reactive pipeline и освобождается. Когда downstream I/O готово, continuation продолжает выполнение.

> [!important] Самая короткая формула

> MVC blocking stack масштабируется через «больше request threads». WebFlux масштабируется через «меньше blocking, больше continuation/event-driven I/O».

---

### 1. Reactive Streams contract

В основе Reactor лежит спецификация Reactive Streams.

| Компонент        | Роль                      | Senior-нюанс                                         |
| ---------------- | ------------------------- | ---------------------------------------------------- |
| `Publisher<T>`   | Источник данных           | Ничего не обязан делать до `subscribe`               |
| `Subscriber<T>`  | Потребитель данных        | Управляет demand через `Subscription`                |
| `Subscription`   | Связь producer-consumer   | `request(n)` и `cancel()` — сердце backpressure      |
| `Processor<T,R>` | И subscriber, и publisher | В прикладном коде редко нужен напрямую               |
| `request(n)`     | Запросить N элементов     | Без demand upstream не должен бесконечно пушить      |
| `cancel()`       | Остановить поток          | Важно для timeout/client disconnect/resource cleanup |

Minimal mental flow:

```mermaid

sequenceDiagram

    participant S as Subscriber

    participant P as Publisher

    participant Sub as Subscription



    S->>P: subscribe(subscriber)

    P-->>S: onSubscribe(subscription)

    S->>Sub: request(3)

    P-->>S: onNext(1)

    P-->>S: onNext(2)

    P-->>S: onNext(3)

    S->>Sub: request(2)

    P-->>S: onNext(4)

    P-->>S: onComplete / onError

```

Reactor даёт две основные реализации `Publisher`:

| Тип       | Семантика       | Когда использовать                         | Ошибка выбора                                       |
| --------- | --------------- | ------------------------------------------ | --------------------------------------------------- |
| `Mono<T>` | 0 или 1 элемент | Один объект, one-shot result, empty result | Возвращать `Mono<List<T>>` там, где нужен streaming |
| `Flux<T>` | 0..N элементов  | Stream, collection, events, SSE            | Использовать для одного результата без причины      |

> [!tip] Senior-правило API

> Для public API в Spring WebFlux возвращай `Mono<T>`/`Flux<T>`, чтобы явно показать cardinality. Внутренние методы могут принимать `Publisher<T>`, если хотят быть гибкими к источнику.

---

### 2. Assembly time vs subscription time

Reactive pipeline сначала собирается, а потом выполняется. Это две разные фазы.

```java

package demo;



import reactor.core.publisher.Mono;



public class AssemblyVsSubscriptionDemo {

    public static void main(String[] args) {

        Mono<String> mono = Mono.fromSupplier(() -> {

            System.out.println("executed");

            return "ok";

        });



        System.out.println("assembled");

        mono.subscribe(value -> System.out.println("value=" + value));

    }

}

```

Вывод:

```text

assembled

executed

value=ok

```

Почему это важно:

| Ошибка                               | Почему плохо                                                               | Как правильно                                        |
| ------------------------------------ | -------------------------------------------------------------------------- | ---------------------------------------------------- |
| Делать side effect во время assembly | Он выполнится до subscription и может выполниться не на том thread/context | Использовать `defer`, `fromSupplier`, `fromCallable` |
| Думать, что `Mono` уже «запустился»  | Без subscription ничего не произойдёт                                      | Возвращать pipeline наружу Spring WebFlux            |
| Подписываться руками в service       | Ломаешь lifecycle, error handling, backpressure                            | Возвращать `Mono`/`Flux` caller-у                    |

Плохо:

```java

package demo;



import reactor.core.publisher.Mono;



class BadService {

    Mono<String> getUser(String id) {

        System.out.println("side effect during assembly: " + id);

        return Mono.just("user-" + id);

    }

}

```

Лучше:

```java

package demo;



import reactor.core.publisher.Mono;



class GoodService {

    Mono<String> getUser(String id) {

        return Mono.defer(() -> {

            System.out.println("side effect during subscription: " + id);

            return Mono.just("user-" + id);

        });

    }

}

```

---

### 3. WebFlux request flow

Annotated controller выглядит похоже на Spring MVC, но семантика другая.

```java

package demo;



import org.springframework.web.bind.annotation.GetMapping;

import org.springframework.web.bind.annotation.PathVariable;

import org.springframework.web.bind.annotation.RequestMapping;

import org.springframework.web.bind.annotation.RestController;

import reactor.core.publisher.Mono;



@RestController

@RequestMapping("/users")

class UserController {

    private final UserService userService;



    UserController(UserService userService) {

        this.userService = userService;

    }



    @GetMapping("/{id}")

    Mono<UserDto> get(@PathVariable String id) {

        return userService.findById(id);

    }

}



record UserDto(String id, String name) {

}



interface UserService {

    Mono<UserDto> findById(String id);

}

```

Что происходит:

1. Reactor Netty принимает HTTP-событие на event loop.

2. WebFlux адаптирует запрос в `ServerHttpRequest`/`ServerWebExchange`.

3. `DispatcherHandler` ищет handler через `HandlerMapping`.

4. Controller возвращает `Mono<UserDto>`.

5. Spring не блокирует thread в ожидании результата.

6. Когда `Mono` отдаёт value, `HttpMessageWriter` сериализует ответ.

7. Если client disconnect/timeout — subscription может быть cancelled.

Сравнение с MVC:

| Вопрос                  | Spring MVC                          | Spring WebFlux                                |
| ----------------------- | ----------------------------------- | --------------------------------------------- |
| Execution model         | Thread-per-request                  | Event loop + reactive chain                   |
| Основной тип результата | Object/DTO/ResponseEntity           | `Mono`/`Flux`/reactive types                  |
| Backpressure            | Нет на уровне controller contract   | Есть через Reactive Streams                   |
| Blocking JDBC           | Нормально, если хватает threads     | Плохо без offload                             |
| Servlet API             | Прямая модель                       | В WebFlux напрямую не основная модель         |
| Профиль нагрузки        | Простые CRUD, blocking integrations | High concurrency I/O, streaming, gateway, SSE |

---

### 4. Event loop и почему его нельзя блокировать

Reactor Netty использует event loop workers. Это малое фиксированное количество потоков, которые обслуживают много соединений.

```mermaid

flowchart LR

    A[Connection 1] --> E1[EventLoop worker]

    B[Connection 2] --> E1

    C[Connection 3] --> E1

    D[Connection 4] --> E2[EventLoop worker]

    E1 --> P1[Reactive pipeline]

    E2 --> P2[Reactive pipeline]

```

Blocking call на event loop — это не «один медленный запрос». Это thread starvation: один worker перестаёт обслуживать все свои connections.

Плохо:

```java

package demo;



import org.springframework.web.bind.annotation.GetMapping;

import org.springframework.web.bind.annotation.RestController;

import reactor.core.publisher.Mono;



@RestController

class BadController {

    @GetMapping("/bad")

    Mono<String> bad() {

        return Mono.fromSupplier(() -> {

            try {

                Thread.sleep(1_000);

            } catch (InterruptedException e) {

                Thread.currentThread().interrupt();

                throw new IllegalStateException(e);

            }

            return "ok";

        });

    }

}

```

Почему плохо: `fromSupplier` сам по себе не переносит работу на другой scheduler. Если subscription идёт на event loop, supplier выполнится на event loop.

Если нужно временно обернуть legacy blocking call:

```java

package demo;



import reactor.core.publisher.Mono;

import reactor.core.scheduler.Schedulers;



class LegacyAdapter {

    Mono<String> callBlockingSafely() {

        return Mono.fromCallable(this::blockingCall)

                .subscribeOn(Schedulers.boundedElastic());

    }



    private String blockingCall() throws Exception {

        Thread.sleep(100);

        return "ok";

    }

}

```

> [!danger] Это не «сделали reactive»

> `boundedElastic` — это карантин для blocking кода, а не бесплатная производительность. Если весь сервис состоит из blocking JDBC/SDK, чаще лучше Spring MVC + virtual threads, чем WebFlux с массовым offload.

---

### 5. `subscribeOn` vs `publishOn`

Это любимый Senior follow-up.

| Оператор                 | Что делает                                     | На что влияет                                   | Типичный use case                       |
| ------------------------ | ---------------------------------------------- | ----------------------------------------------- | --------------------------------------- |
| `subscribeOn(scheduler)` | Задаёт thread для subscription и upstream work | Обычно влияет на источник и всё выше по цепочке | Обернуть blocking source                |
| `publishOn(scheduler)`   | Переключает downstream execution после себя    | Влияет на операторы ниже по цепочке             | Перенести часть pipeline на другой pool |

```java

package demo;



import reactor.core.publisher.Mono;

import reactor.core.scheduler.Schedulers;



public class SchedulerDemo {

    public static void main(String[] args) throws InterruptedException {

        Mono.fromSupplier(() -> "source on " + Thread.currentThread().getName())

                .subscribeOn(Schedulers.boundedElastic())

                .map(value -> value + " | map1 on " + Thread.currentThread().getName())

                .publishOn(Schedulers.parallel())

                .map(value -> value + " | map2 on " + Thread.currentThread().getName())

                .subscribe(System.out::println);



        Thread.sleep(500);

    }

}

```

Главные ловушки:

| Ловушка                                     | Что реально происходит                                                                            |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Несколько `subscribeOn` подряд              | Обычно эффективен ближайший к source в цепочке subscription, остальные не дают ожидаемого эффекта |
| `publishOn` перед каждым `map`              | Лишний context switch и overhead                                                                  |
| `parallel()` без понимания                  | Не ускоряет I/O сам по себе; нужен `parallel().runOn(...)` и CPU-bound work                       |
| Blocking call после `publishOn(parallel())` | Заблокируешь `parallel` workers; для blocking нужен `boundedElastic`                              |

---

### 6. Schedulers

| Scheduler                     | Назначение                           | Senior-нюанс                                                  |
| ----------------------------- | ------------------------------------ | ------------------------------------------------------------- |
| `Schedulers.immediate()`      | Выполняет на текущем thread          | Null-object scheduler, не переключает поток                   |
| `Schedulers.single()`         | Один общий thread                    | Хорош для строгой последовательности, опасен для долгих задач |
| `Schedulers.parallel()`       | Fixed pool по CPU                    | Для CPU-bound коротких задач, не для blocking I/O             |
| `Schedulers.boundedElastic()` | Bounded pool для blocking I/O bridge | Есть cap и очередь; можно перегрузить                         |
| Custom scheduler              | Свой executor/pool                   | Нужны метрики, naming, shutdown, limits                       |

В Reactor 3.6+ `boundedElastic` может использовать virtual threads на Java 21+ при включении системного свойства `reactor.schedulers.defaultBoundedElasticOnVirtualThreads=true`. Это полезно для изоляции blocking задач, но не отменяет лимиты concurrency, pool sizing, timeout и pressure.

> [!warning] Senior-нюанс 2026

> Virtual threads уменьшают цену blocking thread, но не делают blocking dependency бесконечно масштабируемой. DB connections, downstream rate limits, file descriptors и queue size остаются настоящими ограничителями.

---

### 7. Backpressure

Backpressure — это не «медленно обрабатываем». Это протокол demand: consumer явно сообщает, сколько элементов он готов принять.

```java

package demo;



import org.reactivestreams.Subscription;

import reactor.core.publisher.BaseSubscriber;

import reactor.core.publisher.Flux;



public class BackpressureDemo {

    public static void main(String[] args) {

        Flux.range(1, 10).subscribe(new BaseSubscriber<>() {

            @Override

            protected void hookOnSubscribe(Subscription subscription) {

                request(2);

            }



            @Override

            protected void hookOnNext(Integer value) {

                System.out.println(value);

                request(1);

            }

        });

    }

}

```

Backpressure особенно важен для streaming, messaging, TCP, SSE, large response bodies. Но он не решает всё.

| Ситуация                                             | Backpressure помогает? | Почему                                              |
| ---------------------------------------------------- | ---------------------- | --------------------------------------------------- |
| Consumer медленнее producer внутри reactive chain    | Да                     | Demand регулирует upstream                          |
| HTTP client медленно читает response                 | Частично               | Netty/Reactive Streams могут снизить pressure       |
| Blocking DB query уже вернул миллион строк в память  | Нет                    | Damage уже случился до reactive stream              |
| Kafka consumer poll забирает пачку быстрее обработки | Частично               | Нужна настройка consumer, concurrency, pause/resume |
| Downstream REST API rate limited                     | Нет напрямую           | Нужны rate limit, bulkhead, retry budget            |

---

### 8. Error handling

В Reactor ошибка — terminal signal. После `onError` поток завершён.

| Оператор        | Что делает                          | Когда использовать                 |
| --------------- | ----------------------------------- | ---------------------------------- |
| `onErrorReturn` | Заменить ошибку fallback value      | Простой safe default               |
| `onErrorResume` | Переключиться на другой `Publisher` | Fallback call/cache/recovery       |
| `onErrorMap`    | Преобразовать exception             | Domain/API exception mapping       |
| `doOnError`     | Side effect при ошибке              | Logging/metrics без изменения flow |
| `retryWhen`     | Повторить subscription по policy    | Transient errors с budget/backoff  |
| `timeout`       | Оборвать долгую операцию            | Защита от зависания downstream     |

Плохо:

```java

package demo;



import reactor.core.publisher.Mono;



class BadErrorHandling {

    Mono<String> get() {

        return callRemote()

                .doOnError(error -> System.out.println("failed"));

    }



    private Mono<String> callRemote() {

        return Mono.error(new IllegalStateException("boom"));

    }

}

```

`doOnError` не обрабатывает ошибку. Он только выполняет side effect и пропускает ошибку дальше.

Нормально:

```java

package demo;



import reactor.core.publisher.Mono;



class GoodErrorHandling {

    Mono<String> get() {

        return callRemote()

                .timeout(java.time.Duration.ofMillis(500))

                .onErrorResume(IllegalStateException.class, error -> Mono.just("fallback"));

    }



    private Mono<String> callRemote() {

        return Mono.error(new IllegalStateException("boom"));

    }

}

```

---

### 9. Context вместо ThreadLocal

В blocking MVC часто живут `ThreadLocal`: security context, trace id, tenant id, MDC. В Reactor выполнение может перескакивать между потоками, поэтому `ThreadLocal` не является надёжным carrier-ом контекста.

Reactor `Context` — immutable key-value container, привязанный к subscription.

```java

package demo;



import reactor.core.publisher.Mono;



public class ContextDemo {

    public static void main(String[] args) {

        Mono.deferContextual(ctx -> Mono.just("trace=" + ctx.get("traceId")))

                .contextWrite(ctx -> ctx.put("traceId", "abc-123"))

                .subscribe(System.out::println);

    }

}

```

Ловушка: `contextWrite` применяется к upstream-части chain, а не «глобально ко всему коду».

| Нужно                      | Нормальный подход                                                          |
| -------------------------- | -------------------------------------------------------------------------- |
| Trace/MDC в reactive chain | Reactor Context + Micrometer context-propagation/OpenTelemetry integration |
| Tenant id для DB query     | Передать явно или читать из Reactor Context в repository adapter           |
| Security principal         | Spring Security reactive context                                           |
| Локальный request state    | Не хранить в static/ThreadLocal без bridge                                 |

---

### 10. WebClient

`WebClient` — reactive HTTP client. Он возвращает `Mono`/`Flux`, поддерживает non-blocking I/O и хорошо сочетается с WebFlux.

```java

package demo;



import org.springframework.stereotype.Component;

import org.springframework.web.reactive.function.client.WebClient;

import reactor.core.publisher.Mono;



@Component

class PricingClient {

    private final WebClient webClient;



    PricingClient(WebClient.Builder builder) {

        this.webClient = builder.baseUrl("https://pricing.internal").build();

    }



    Mono<PriceDto> getPrice(String sku) {

        return webClient.get()

                .uri("/prices/{sku}", sku)

                .retrieve()

                .bodyToMono(PriceDto.class)

                .timeout(java.time.Duration.ofMillis(800));

    }

}



record PriceDto(String sku, int cents) {

}

```

Senior check-list для `WebClient`:

| Риск                       | Что сделать                                       |
| -------------------------- | ------------------------------------------------- |
| Нет timeout                | Настроить connect/read/response timeout           |
| Бесконечные retries        | Retry только transient errors, с backoff и budget |
| Потеря error body          | Нормально маппить 4xx/5xx через `onStatus`        |
| Connection pool starvation | Настроить pool, pending acquire timeout, metrics  |
| Large response in memory   | Streaming или max in-memory size                  |
| Нет correlation id         | Filter + Reactor Context propagation              |

---

## Senior answer (30-60 секунд на собесе)

Spring WebFlux — это reactive web stack Spring поверх Project Reactor и Reactive Streams. Он нужен, когда приложение в основном ждёт I/O и должно держать много concurrent connections без раздувания thread pool.

Под капотом HTTP-события приходят в Reactor Netty event loop, WebFlux строит reactive pipeline из `Mono`/`Flux`, а выполнение начинается только при subscription. Backpressure идёт через `Subscription.request(n)`, а переключение потоков управляется `subscribeOn`, `publishOn` и `Schedulers`.

Ломается WebFlux, когда внутрь кладут blocking JDBC, `Thread.sleep`, sync SDK, ручные `subscribe()`, бесконтрольные retries, потерю context/MDC или CPU-heavy работу на event loop. Trade-off: меньше threads и лучше resilience под I/O load, но выше когнитивная сложность, сложнее debugging, другой transaction/context model и строгая дисциплина non-blocking. Не стоит использовать WebFlux для обычного CRUD на blocking JPA, если нет streaming/high-concurrency/gateway требований; в 2026 часто разумнее MVC + virtual threads.

---

## Production case

Симптом: после релиза reactive gateway p95 latency вырос с 120 ms до 4–7 секунд, pod CPU был умеренный, memory нормальная, но количество active connections росло. Иногда readiness оставалась true, но сервис почти переставал отвечать.

Гипотезы:

1. Downstream API стал медленным.

2. Netty connection pool исчерпан.

3. GC pause.

4. Kubernetes throttling.

5. Blocking call попал на event loop.

Проверяли так:

- сняли thread dump в момент деградации;

- посмотрели имена потоков `reactor-http-nio-*`;

- включили access logs и WebClient metrics;

- добавили BlockHound в staging-тесты;

- сравнили p95 latency endpoint-ов, которые ходят в разные adapters;

- проверили flame graph под нагрузкой.

Нашли в thread dump:

```text

reactor-http-nio-3

  at java.lang.Thread.sleep

  at com.vendor.LegacyTokenClient.refreshToken

  at com.company.AuthFilter.lambda$filter$0

```

Root cause: в reactive `WebFilter` добавили legacy SDK для получения service token. SDK был blocking и иногда делал sync HTTP call + sleep retry. Так как вызов находился внутри `Mono.fromSupplier(...)` без `subscribeOn(boundedElastic())`, он выполнялся на Netty event loop. Один медленный token refresh блокировал event loop worker и задерживал чужие requests.

Плохой код:

```java

package demo;



import org.springframework.web.server.ServerWebExchange;

import org.springframework.web.server.WebFilter;

import org.springframework.web.server.WebFilterChain;

import reactor.core.publisher.Mono;



class BadTokenFilter implements WebFilter {

    private final LegacyTokenClient tokenClient;



    BadTokenFilter(LegacyTokenClient tokenClient) {

        this.tokenClient = tokenClient;

    }



    @Override

    public Mono<Void> filter(ServerWebExchange exchange, WebFilterChain chain) {

        return Mono.fromSupplier(tokenClient::refreshToken)

                .flatMap(token -> chain.filter(exchange));

    }

}



interface LegacyTokenClient {

    String refreshToken();

}

```

Быстрый фикс:

```java

package demo;



import org.springframework.web.server.ServerWebExchange;

import org.springframework.web.server.WebFilter;

import org.springframework.web.server.WebFilterChain;

import reactor.core.publisher.Mono;

import reactor.core.scheduler.Schedulers;



class SaferTokenFilter implements WebFilter {

    private final LegacyTokenClient tokenClient;



    SaferTokenFilter(LegacyTokenClient tokenClient) {

        this.tokenClient = tokenClient;

    }



    @Override

    public Mono<Void> filter(ServerWebExchange exchange, WebFilterChain chain) {

        return Mono.fromCallable(tokenClient::refreshToken)

                .subscribeOn(Schedulers.boundedElastic())

                .timeout(java.time.Duration.ofMillis(500))

                .flatMap(token -> chain.filter(exchange));

    }

}



interface LegacyTokenClient {

    String refreshToken();

}

```

Финальный фикс:

- заменили legacy SDK на non-blocking `WebClient` adapter;

- добавили token cache с proactive refresh;

- поставили timeout на refresh и fallback на старый token до короткого grace window;

- добавили BlockHound в CI для reactive modules;

- добавили метрики по event loop pending tasks, WebClient pool, timeout/error rate;

- ввели code review rule: blocking adapter в WebFlux только через отдельный isolation layer, never inline.

Как предотвратили повтор:

| Контроль                                  | Что проверяет                                                    |
| ----------------------------------------- | ---------------------------------------------------------------- |
| BlockHound tests                          | Blocking calls на non-blocking threads                           |
| Thread-name assertion в нагрузочном тесте | Нет JDBC/sync SDK на `reactor-http-nio-*`                        |
| WebClient metrics                         | Pool starvation, timeout, pending acquire                        |
| Architecture rule                         | Reactive layer не зависит от blocking repository/client напрямую |
| Runbook                                   | Как снять thread dump и распознать event loop starvation         |

---

## Что упускают на Middle, но обязаны знать на Senior

### 1. WebFlux не ускоряет код сам по себе

Reactive/non-blocking может даже добавить overhead на простой CPU-bound request. Выигрыш появляется при большом количестве concurrent I/O waits: remote calls, streaming, slow clients, gateways, SSE, WebSocket, non-blocking DB/drivers.

---

### 2. Blocking call на event loop — системная авария, а не локальная проблема

Middle видит «один метод медленный». Senior смотрит thread model: заблокированный `reactor-http-nio-*` worker задерживает много connections. Это сразу incident-class bug.

---

### 3. `subscribe()` в service почти всегда антипаттерн

Ручной `subscribe()` отрывает pipeline от caller-а: ошибки теряются, cancellation не работает, backpressure ломается, lifecycle уходит из WebFlux.

Плохо:

```java

package demo;



import reactor.core.publisher.Mono;



class BadNotificationService {

    void send() {

        remoteCall().subscribe();

    }



    private Mono<Void> remoteCall() {

        return Mono.empty();

    }

}

```

Нормально:

```java

package demo;



import reactor.core.publisher.Mono;



class GoodNotificationService {

    Mono<Void> send() {

        return remoteCall();

    }



    private Mono<Void> remoteCall() {

        return Mono.empty();

    }

}

```

---

### 4. Reactor Context — не ThreadLocal

Senior должен объяснить, почему MDC/security/tenant/trace может потеряться при thread hopping и как это чинится через Reactor Context, Micrometer context propagation и instrumentation.

---

### 5. `boundedElastic` — ограниченный амортизатор, не архитектурный фундамент

Если 90% pipeline — blocking JDBC, файловая система и sync SDK, WebFlux превращается в сложный способ гонять blocking задачи через bounded queue. Это может быть хуже, чем MVC + virtual threads.

---

### 6. Transaction model другой

Обычный `@Transactional` в blocking Spring держится на `ThreadLocal`. В reactive stack transaction context должен идти через Reactor Context и reactive transaction manager. Нельзя просто смешать JPA transaction с WebFlux pipeline и ждать корректности.

Связь: [[06_Spring_Enterprise/Spring Transactions|Spring Transactions]], [[06_Spring_Enterprise/Transaction Propagation|Transaction Propagation]], R2DBC.

---

### 7. Backpressure не заменяет capacity planning

Backpressure регулирует demand внутри reactive chain, но не отменяет лимиты downstream API, DB pool, Kafka partitions, memory, rate limits, retries и queue sizes.

---

### 8. Debugging требует другой техники

Call stack в reactive коде часто показывает operators, а не бизнес-цепочку. Нужны checkpoint, operator debug в dev, correlation id, metrics по scheduler/connection pool и StepVerifier для тестов.

---

## Типичные ошибки и антипаттерны

### 1. Blocking JDBC repository в WebFlux controller

Плохо:

```java

package demo;



import org.springframework.web.bind.annotation.GetMapping;

import org.springframework.web.bind.annotation.PathVariable;

import org.springframework.web.bind.annotation.RestController;

import reactor.core.publisher.Mono;



@RestController

class BlockingJpaInWebFluxController {

    private final BlockingUserRepository repository;



    BlockingJpaInWebFluxController(BlockingUserRepository repository) {

        this.repository = repository;

    }



    @GetMapping("/users/{id}")

    Mono<UserDto> get(@PathVariable long id) {

        return Mono.just(repository.findById(id));

    }

}



interface BlockingUserRepository {

    UserDto findById(long id);

}



record UserDto(long id, String name) {

}

```

Почему ломается: `repository.findById` выполняется сразу во время assembly на request/event-loop thread. Даже если заменить на `fromCallable`, это всё ещё blocking dependency, которую нужно изолировать.

Временный bridge:

```java

package demo;



import reactor.core.publisher.Mono;

import reactor.core.scheduler.Schedulers;



class BlockingRepositoryAdapter {

    private final BlockingUserRepository repository;



    BlockingRepositoryAdapter(BlockingUserRepository repository) {

        this.repository = repository;

    }



    Mono<UserDto> findById(long id) {

        return Mono.fromCallable(() -> repository.findById(id))

                .subscribeOn(Schedulers.boundedElastic());

    }

}



interface BlockingUserRepository {

    UserDto findById(long id);

}



record UserDto(long id, String name) {

}

```

Архитектурно лучше: R2DBC/reactive driver или не использовать WebFlux для этого сервиса.

---

### 2. Ручной `subscribe()` внутри controller/service

Плохо:

```java

package demo;



import org.springframework.web.bind.annotation.PostMapping;

import org.springframework.web.bind.annotation.RestController;

import reactor.core.publisher.Mono;



@RestController

class BadOrderController {

    private final AuditClient auditClient;



    BadOrderController(AuditClient auditClient) {

        this.auditClient = auditClient;

    }



    @PostMapping("/orders")

    Mono<String> create() {

        auditClient.sendAudit().subscribe();

        return Mono.just("created");

    }

}



interface AuditClient {

    Mono<Void> sendAudit();

}

```

Почему ломается: audit call живёт отдельной жизнью. Ошибка не попадёт в HTTP flow, cancellation не дойдёт, tracing может потеряться.

Лучше:

```java

package demo;



import org.springframework.web.bind.annotation.PostMapping;

import org.springframework.web.bind.annotation.RestController;

import reactor.core.publisher.Mono;



@RestController

class GoodOrderController {

    private final AuditClient auditClient;



    GoodOrderController(AuditClient auditClient) {

        this.auditClient = auditClient;

    }



    @PostMapping("/orders")

    Mono<String> create() {

        return auditClient.sendAudit().thenReturn("created");

    }

}



interface AuditClient {

    Mono<Void> sendAudit();

}

```

Если нужен fire-and-forget, это отдельный outbox/event pipeline, а не скрытый `subscribe()`.

---

### 3. `map` вместо `flatMap` для async operation

Плохо:

```java

package demo;



import reactor.core.publisher.Mono;



class BadComposition {

    Mono<Mono<UserDto>> get(String id, UserClient client) {

        return Mono.just(id).map(client::findUser);

    }

}



interface UserClient {

    Mono<UserDto> findUser(String id);

}



record UserDto(String id) {

}

```

Лучше:

```java

package demo;



import reactor.core.publisher.Mono;



class GoodComposition {

    Mono<UserDto> get(String id, UserClient client) {

        return Mono.just(id).flatMap(client::findUser);

    }

}



interface UserClient {

    Mono<UserDto> findUser(String id);

}



record UserDto(String id) {

}

```

Правило: synchronous transform — `map`, async Publisher-returning transform — `flatMap`.

---

### 4. `block()` внутри reactive pipeline

Плохо:

```java

package demo;



import reactor.core.publisher.Mono;



class BadBlock {

    Mono<String> get(UserClient client) {

        return Mono.just("42")

                .map(id -> client.findUser(id).block().name());

    }

}



interface UserClient {

    Mono<UserDto> findUser(String id);

}



record UserDto(String id, String name) {

}

```

Почему ломается: ты превращаешь non-blocking flow в blocking wait. На event loop это starvation, на worker pool — wasted thread и риск deadlock.

Лучше:

```java

package demo;



import reactor.core.publisher.Mono;



class GoodNoBlock {

    Mono<String> get(UserClient client) {

        return Mono.just("42")

                .flatMap(client::findUser)

                .map(UserDto::name);

    }

}



interface UserClient {

    Mono<UserDto> findUser(String id);

}



record UserDto(String id, String name) {

}

```

---

### 5. Бесконечный retry без бюджета

Плохо:

```java

package demo;



import reactor.core.publisher.Mono;



class BadRetry {

    Mono<String> call(RemoteClient client) {

        return client.call().retry();

    }

}



interface RemoteClient {

    Mono<String> call();

}

```

Почему ломается: downstream уже деградирует, а ты добиваешь его повторными запросами. Плюс можешь держать request бесконечно.

Лучше:

```java

package demo;



import java.time.Duration;

import reactor.core.publisher.Mono;

import reactor.util.retry.Retry;



class GoodRetry {

    Mono<String> call(RemoteClient client) {

        return client.call()

                .timeout(Duration.ofMillis(700))

                .retryWhen(Retry.backoff(2, Duration.ofMillis(100))

                        .filter(this::isTransient));

    }



    private boolean isTransient(Throwable error) {

        return error instanceof IllegalStateException;

    }

}



interface RemoteClient {

    Mono<String> call();

}

```

---

### 6. Потеря context из-за `ThreadLocal`

Плохо:

```java

package demo;



import reactor.core.publisher.Mono;

import reactor.core.scheduler.Schedulers;



class BadThreadLocalContext {

    private static final ThreadLocal<String> TRACE = new ThreadLocal<>();



    Mono<String> call() {

        TRACE.set("abc");

        return Mono.just("start")

                .publishOn(Schedulers.parallel())

                .map(value -> TRACE.get());

    }

}

```

`TRACE.get()` может вернуть `null`, потому что выполнение ушло на другой thread.

Лучше:

```java

package demo;



import reactor.core.publisher.Mono;

import reactor.core.scheduler.Schedulers;



class GoodReactorContext {

    Mono<String> call() {

        return Mono.deferContextual(ctx -> Mono.just(ctx.get("traceId")))

                .publishOn(Schedulers.parallel())

                .contextWrite(ctx -> ctx.put("traceId", "abc"));

    }

}

```

---

### 7. `collectList()` на бесконечном или большом stream

Плохо:

```java

package demo;



import java.util.List;

import reactor.core.publisher.Flux;

import reactor.core.publisher.Mono;



class BadCollectList {

    Mono<List<Integer>> loadAll() {

        return Flux.range(1, Integer.MAX_VALUE).collectList();

    }

}

```

Почему ломается: собираешь потенциально огромный поток в память. Это OOM risk.

Лучше: pagination, streaming response, window/buffer с лимитами.

```java

package demo;



import reactor.core.publisher.Flux;



class GoodStreaming {

    Flux<Integer> streamLimited() {

        return Flux.range(1, 1_000).limitRate(100);

    }

}

```

---

### 8. CPU-heavy работа на event loop

Плохо:

```java

package demo;



import reactor.core.publisher.Mono;



class BadCpuWork {

    Mono<Integer> calculate() {

        return Mono.fromSupplier(() -> fibonacci(45));

    }



    private int fibonacci(int n) {

        return n <= 1 ? n : fibonacci(n - 1) + fibonacci(n - 2);

    }

}

```

Лучше вынести CPU-bound работу на `parallel`, если она реально нужна в reactive chain:

```java

package demo;



import reactor.core.publisher.Mono;

import reactor.core.scheduler.Schedulers;



class BetterCpuWork {

    Mono<Integer> calculate() {

        return Mono.fromSupplier(() -> fibonacci(45))

                .subscribeOn(Schedulers.parallel());

    }



    private int fibonacci(int n) {

        return n <= 1 ? n : fibonacci(n - 1) + fibonacci(n - 2);

    }

}

```

Но если сервис в основном CPU-bound, reactive stack может быть неправильным выбором.

---

## Практика руками

### 1. Доказать cold execution

Сделай `Mono.fromSupplier`, выведи лог до subscription и внутри supplier. Проверяемый результат: supplier не выполняется до `subscribe` или до возврата pipeline в WebFlux endpoint.

---

### 2. Поймать blocking на event loop через BlockHound

Подключи BlockHound в test scope. Сделай endpoint или unit-test, где внутри `Mono.fromRunnable` вызывается `Thread.sleep` на `Schedulers.parallel()`. Проверяемый результат: `BlockingOperationError`.

---

### 3. Сравнить `subscribeOn` и `publishOn`

Собери pipeline с логированием `Thread.currentThread().getName()` на каждом операторе. Переставь `subscribeOn` и `publishOn`. Проверяемый результат: поймёшь, какие участки chain меняют thread.

---

### 4. Написать WebClient с timeout/error mapping

Сделай `PricingClient` через `WebClient`, обработай `404`, `5xx`, timeout и retry только для transient ошибок. Проверяемый результат: StepVerifier проверяет success, 404 mapping, timeout fallback, retry count.

---

### 5. Нагрузочный мини-тест event loop starvation

Создай два endpoint-а: `/fast` и `/blocking`, где `/blocking` делает `Thread.sleep` без `boundedElastic`. Прогони `k6`/`wrk` параллельно. Потом исправь через `boundedElastic`. Проверяемый результат: `/fast` тоже деградирует в плохом варианте и перестаёт деградировать после offload.

---

### 6. Проверить Reactor Context

Передай `traceId` через `contextWrite`, сделай `publishOn`, прочитай через `deferContextual`. Проверяемый результат: `traceId` не теряется при смене thread.

---

### 7. Протестировать cancellation

Сделай `Flux.interval`, добавь `doFinally`, отмени subscription через `StepVerifier.thenCancel()`. Проверяемый результат: увидишь `SignalType.CANCEL` и поймёшь cleanup semantics.

---

## Interview questions

### Базовые вопросы

1. Чем Spring WebFlux отличается от Spring MVC на уровне execution model?

2. Что такое `Mono` и `Flux`? Почему cardinality важна в API?

3. Что такое Reactive Streams и зачем нужен `request(n)`?

4. Почему `Mono` может ничего не выполнить, если его не subscribe-нули?

5. Что происходит с HTTP request в WebFlux от Netty до controller method?

6. Почему blocking call на event loop опаснее, чем просто медленный метод?

7. Когда WebFlux реально выигрывает у MVC?

### Senior follow-up questions — 50 штук

1. Почему WebFlux не обязательно быстрее Spring MVC?

2. Как объяснить разницу между concurrency и parallelism в WebFlux?

3. Что такое event loop starvation и как его увидеть в thread dump?

4. Почему `Mono.just(blockingCall())` хуже, чем `Mono.fromCallable(this::blockingCall)`?

5. Почему `fromCallable` без `subscribeOn` всё ещё может быть проблемой?

6. Когда использовать `boundedElastic`, а когда `parallel`?

7. Что изменилось в `boundedElastic` с virtual threads в Reactor 3.6+?

8. Почему virtual threads не отменяют connection pool limits?

9. Чем `subscribeOn` отличается от `publishOn`?

10. Почему несколько `publishOn` подряд могут ухудшить latency?

11. Что будет, если вызвать `block()` внутри Netty event loop?

12. Почему ручной `subscribe()` в service ломает error propagation?

13. Как правильно сделать fire-and-forget в reactive архитектуре?

14. Что такое cold publisher?

15. Чем cold publisher отличается от hot publisher?

16. Когда нужен `Mono.defer`?

17. Почему side effects во время assembly опасны?

18. Как работает cancellation в Reactor?

19. Что происходит, если HTTP client отключился до завершения `Mono`?

20. Как правильно закрывать ресурс в reactive chain?

21. Для чего нужен `usingWhen`?

22. Почему `collectList()` может стать production-багом?

23. Чем `map` отличается от `flatMap`?

24. Когда `concatMap` лучше `flatMap`?

25. Когда `flatMapSequential` лучше `flatMap`?

26. Как ограничить concurrency в `flatMap`?

27. Почему backpressure не спасает от rate limit downstream API?

28. Чем `onErrorResume` отличается от `doOnError`?

29. Почему `retry()` без ограничений опасен?

30. Как строить retry policy для WebClient?

31. Где поставить timeout: на WebClient, Reactor operator или Netty client?

32. Почему timeout без cancellation/resource cleanup недостаточен?

33. Как маппить HTTP 4xx/5xx в `WebClient`?

34. Что такое Reactor Context?

35. Почему `ThreadLocal` ненадёжен в reactive pipeline?

36. Как сохранить trace id/MDC в WebFlux?

37. Как Spring Security работает с reactive context?

38. Почему обычный `@Transactional` на WebFlux controller может быть неправильной идеей?

39. Чем reactive transaction manager отличается от blocking transaction manager?

40. Почему JPA плохо сочетается с WebFlux?

41. Когда R2DBC оправдан, а когда нет?

42. Как тестировать reactive pipeline через StepVerifier?

43. Что проверяет BlockHound?

44. Почему BlockHound надо запускать в test/staging, а не слепо в prod?

45. Как debug-ить потерю stack trace в Reactor?

46. Когда использовать `checkpoint()`?

47. Почему operator debug нельзя бездумно включать в production?

48. Какие метрики нужны для WebFlux сервиса?

49. Как понять, что WebClient connection pool исчерпан?

50. В 2026 ты выберешь WebFlux или MVC + virtual threads для нового CRUD-сервиса? Почему?

---

## Шпаргалка на 30 секунд

- WebFlux = reactive/non-blocking web stack, не «MVC быстрее».

- `Mono` = 0..1, `Flux` = 0..N, выполнение чаще стартует только на subscription.

- Event loop нельзя блокировать: no JDBC, no sync SDK, no `Thread.sleep`, no `block()`.

- Blocking bridge: `Mono.fromCallable(...).subscribeOn(Schedulers.boundedElastic())`, но это временный компромисс.

- `subscribeOn` влияет на subscription/upstream, `publishOn` переключает downstream.

- Context — через Reactor `Context`, не через `ThreadLocal`.

- Backpressure управляет demand, но не заменяет timeout, rate limit, bulkhead, pool sizing.

- В 2026 для обычного blocking CRUD часто лучше MVC + virtual threads; WebFlux выбирать осознанно под I/O concurrency/streaming/gateway.

---

## Что почитать дальше

### Официальные источники

1. [Spring Framework Reference — Spring WebFlux](https://docs.spring.io/spring-framework/reference/web/webflux.html) — основная карта WebFlux: reactive core, controllers, functional endpoints, codecs, WebClient.

2. [Spring Framework Reference — WebFlux Overview](https://docs.spring.io/spring-framework/reference/web/webflux/new-framework.html) — лучшее место, чтобы понять когда reactive/non-blocking даёт пользу, а когда нет.

3. [Project Reactor Reference Guide](https://projectreactor.io/docs/core/release/reference/) — главная документация по `Mono`, `Flux`, operators, schedulers, context, debugging.

4. [Project Reactor — Threading and Schedulers](https://projectreactor.io/docs/core/release/reference/coreFeatures/schedulers.html) — обязательно для `subscribeOn`, `publishOn`, `parallel`, `boundedElastic`, virtual threads.

5. [Reactor Netty Reference Guide](https://projectreactor.io/docs/netty/release/reference/) — event loop, connection pool, HTTP client/server internals.

6. [Reactive Streams Specification](https://www.reactive-streams.org/) — минимальная спецификация `Publisher`, `Subscriber`, `Subscription`, backpressure.

7. [BlockHound GitHub](https://github.com/reactor/BlockHound) — инструмент для поиска blocking calls в non-blocking threads.

8. [Micrometer Context Propagation](https://docs.micrometer.io/context-propagation/reference/) — bridge между Reactor Context и ThreadLocal/MDC/tracing.

### Русские ресурсы

1. [Хабр — Spring WebFlux: Реактивное программирование веб-сервисов](https://habr.com/ru/articles/565752/) — короткий русский обзор WebFlux, полезен как входная точка.

2. [Хабр / Питер — Знакомство с реактивным программированием в Spring](https://habr.com/ru/companies/piter/articles/435972/) — хороший перевод/обзор Reactor, `Mono`, `Flux`, Reactive Streams.

3. [Хабр — Реактивное программирование со Spring, часть 3 WebFlux](https://habr.com/ru/articles/565056/) — вводный материал по WebFlux + WebClient на русском.

4. [Хабр — Внутренний мир: Project Reactor](https://habr.com/ru/articles/694850/) — полезно для понимания внутренних механизмов Reactor.

5. [YouTube — Anatoly Tarakanov: 1001 Ways to Run Aground in Spring WebFlux/Reactor](https://www.youtube.com/watch?v=4WZdFKCdEJg) — хороший доклад про реальные грабли reactive stack.

### Англоязычные видео/доклады

1. [YouTube — Reactive Spring with Josh Long](https://www.youtube.com/watch?v=CmQ_5TIq0T4) — классический high-level доклад от Spring Developer Advocate.

2. [YouTube — Reactive Spring by Juergen Hoeller and Josh Long](https://www.youtube.com/watch?v=TZUZgU6rsNY) — исторический и архитектурный контекст Spring 5/WebFlux.

3. [YouTube — Spring Tips: the Spring WebFlux Reactive Client](https://www.youtube.com/watch?v=leZdgr-O4LE) — практичный разбор WebClient/WebTestClient.

4. [Spring Blog — Context Propagation with Project Reactor](https://spring.io/blog/2023/03/30/context-propagation-with-project-reactor-3-unified-bridging-between-reactive) — важная тема для tracing/MDC/security context.

---

## Недостающие смежные темы

- R2DBC — reactive DB access, transaction model, connection pool и ограничения относительно JPA.

- Reactive Transactions — отдельная тема, потому что transaction context в Reactor не равен blocking `ThreadLocal` transaction.

- WebClient Deep Dive — timeouts, connection pools, codecs, retries, filters, error mapping, observability.

- Reactor Schedulers — отдельная глубокая заметка про `subscribeOn`, `publishOn`, `parallel`, `boundedElastic`, virtual threads.

- Reactor Context Propagation — trace id, MDC, OpenTelemetry, Micrometer context propagation.

- BlockHound — как внедрять в тесты, исключения, false positives, staging profile.

- Reactive Error Handling — `retryWhen`, `repeatWhen`, fallback, timeout, cancellation, idempotency.

- Spring Cloud Gateway — самый частый production use case WebFlux в backend-инфраструктуре.

- Java Virtual Threads — нужен для честного сравнения WebFlux vs MVC в Java 21–25.

- [[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]] — WebFlux сервис может быть alive, но event loop starvation делает его фактически недоступным.
