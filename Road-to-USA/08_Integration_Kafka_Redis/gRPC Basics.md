---
type: skill
area: Integration
level: senior
status: weak
current_score: 1
target_score: 3
priority: P1
review: 2026-07-03
tags:
  - senior
  - java-backend
  - integration
related:
---

# gRPC Basics

## TL;DR

gRPC — это контрактный RPC-транспорт поверх HTTP/2, где API описывается в `.proto`, а клиент и сервер получают сгенерированные типобезопасные stubs. Для Java backend это сильный вариант для service-to-service communication: меньше ручного HTTP-клея, строгий контракт, streaming, deadlines, status codes, metadata, interceptors, TLS/mTLS.

Главное на Senior-уровне: gRPC не делает систему надёжной сам по себе. Без deadlines, cancellation handling, лимитов размера сообщений, нормального маппинга ошибок, observability и стратегии совместимости `.proto` ты просто получаешь быстрый способ быстро распространять production-баги.

---

## Mental model

Представь gRPC как внутреннюю телефонную сеть между диспетчерскими службами.

У каждой службы есть официальный справочник номеров и форм заявок — это `.proto`. Диспетчер не говорит: «передай JSON куда-нибудь на `/orders/123`». Он вызывает конкретную процедуру: `CreateOrder`, `GetRoute`, `StreamEvents`. Форма заявки типизирована: поле `order_id` — строка, `amount` — число в заранее выбранном формате, `items` — список. Если формы нет в справочнике, звонок не должен попасть в production.

Канал связи — это не один телефонный звонок на один провод. HTTP/2 даёт несколько параллельных разговоров поверх одного соединения: это multiplexing. Один `ManagedChannel` может нести много RPC. Поэтому канал похож на выделенную линию между диспетчерскими, а не на новый TCP-коннект для каждого запроса.

Deadline — это фраза: «если через 200 мс нет ответа, заявка уже не нужна». Если downstream всё равно продолжает считать после отмены, он жжёт CPU ради клиента, который уже ушёл.

Metadata — это служебная обложка заявки: auth token, trace id, tenant id, correlation id. Это не бизнес-payload, но без неё невозможно security и tracing.

Где метафора ломается так же, как реальный gRPC:

- если справочник `.proto` меняют без правил совместимости, старые диспетчеры начинают отправлять формы, которые новые не понимают;

- если никто не ставит deadline, звонок может висеть до сетевого timeout и забивать worker threads;

- если диспетчер автоматически перезванивает без idempotency, одна операция может выполниться дважды;

- если потоковая линия шлёт события быстрее, чем получатель читает, нужен flow control/backpressure, иначе получатель утонет;

- если все ошибки превращают в `UNKNOWN`, у on-call нет сигнала: это retryable `UNAVAILABLE`, пользовательский `INVALID_ARGUMENT` или реальный `INTERNAL`.

---

## Как это работает внутри

> [!info] Версия и контекст

> Эта заметка про Java backend: gRPC Java, Protocol Buffers v3/editions, Spring Boot 3.x/4.x, Spring gRPC как официальный Spring-friendly путь. Для старых проектов часто встречается сторонний `grpc-spring-boot-starter`, но на интервью лучше объяснять сам gRPC-механизм, а не конкретный starter.

На высоком уровне gRPC состоит из пяти слоёв:

| Слой              | Что делает                                         | Что важно на Senior                                       |
| ----------------- | -------------------------------------------------- | --------------------------------------------------------- |
| `.proto` contract | Описывает messages и service methods               | Это публичный контракт, его нельзя менять как обычный DTO |
| Protobuf codegen  | Генерирует Java types и stubs                      | Клиент и сервер компилируются против контракта            |
| Stub API          | Даёт blocking/async/future client вызовы           | Stub cheap, `ManagedChannel` дорогой и переиспользуемый   |
| HTTP/2 transport  | Несёт RPC как streams поверх connection            | Multiplexing, flow control, headers/trailers              |
| Runtime infra     | Deadlines, metadata, status, interceptors, TLS, LB | Именно тут большинство production edge cases              |

Базовый flow выглядит так:

```mermaid

sequenceDiagram

  participant Client as Java client

  participant Stub as Generated stub

  participant Channel as ManagedChannel

  participant Netty as HTTP/2 transport

  participant Server as gRPC server

  participant Impl as Service implementation

  Client->>Stub: getUser(request)

  Stub->>Channel: ClientCall + MethodDescriptor

  Channel->>Netty: HTTP/2 stream + headers + protobuf bytes

  Netty->>Server: route by /package.Service/Method

  Server->>Impl: call generated base implementation

  Impl-->>Server: response or error

  Server-->>Netty: protobuf response + trailers

  Netty-->>Channel: status + metadata

  Channel-->>Stub: deserialize response

  Stub-->>Client: UserResponse or StatusRuntimeException

```

### 1. `.proto` — contract first

Минимальный контракт:

```proto

syntax = "proto3";



package users.v1;



option java_multiple_files = true;

option java_package = "com.example.users.v1";

option java_outer_classname = "UserApiProto";



service UserService {

  rpc GetUser(GetUserRequest) returns (GetUserResponse);

}



message GetUserRequest {

  string user_id = 1;

}



message GetUserResponse {

  string user_id = 1;

  string email = 2;

  bool active = 3;

}

```

Ключевая мысль: имена полей важны для людей, но wire format держится на field numbers. Поэтому `email = 2` — это не косметика, а часть бинарного контракта.

> [!warning] Главное правило schema evolution

> Никогда не переиспользуй удалённый field number. Если поле удалили, добавь `reserved 4;` или `reserved "old_field";`, иначе старые клиенты могут прислать данные, которые новый сервер интерпретирует как другое поле.

Пример безопасного удаления:

```proto

message GetUserResponse {

  reserved 4;

  reserved "legacy_status";



  string user_id = 1;

  string email = 2;

  bool active = 3;

  string display_name = 5;

}

```

### 2. Code generation

После компиляции `.proto` ты получаешь:

| Что генерируется   | Для чего нужно                                           |
| ------------------ | -------------------------------------------------------- |
| Message classes    | Immutable-ish Java objects/builders для request/response |
| Service base class | Абстрактная server-side база, которую реализует сервис   |
| Blocking stub      | Синхронный client API, блокирует вызывающий thread       |
| Future stub        | Возвращает future-результат                              |
| Async stub         | Callback/StreamObserver API для unary и streaming        |
| Method descriptors | Runtime metadata: service name, method name, serializers |

Server implementation обычно выглядит так:

```java

package com.example.users;



import com.example.users.v1.GetUserRequest;

import com.example.users.v1.GetUserResponse;

import com.example.users.v1.UserServiceGrpc;

import io.grpc.Status;

import io.grpc.stub.StreamObserver;



public final class UserGrpcService extends UserServiceGrpc.UserServiceImplBase {

    @Override

    public void getUser(GetUserRequest request, StreamObserver<GetUserResponse> responseObserver) {

        if (request.getUserId().isBlank()) {

            responseObserver.onError(

                Status.INVALID_ARGUMENT

                    .withDescription("user_id must not be blank")

                    .asRuntimeException()

            );

            return;

        }



        GetUserResponse response = GetUserResponse.newBuilder()

            .setUserId(request.getUserId())

            .setEmail("user@example.com")

            .setActive(true)

            .build();



        responseObserver.onNext(response);

        responseObserver.onCompleted();

    }

}

```

Client blocking call:

```java

package com.example.users;



import com.example.users.v1.GetUserRequest;

import com.example.users.v1.GetUserResponse;

import com.example.users.v1.UserServiceGrpc;

import io.grpc.ManagedChannel;

import io.grpc.ManagedChannelBuilder;

import io.grpc.StatusRuntimeException;

import java.util.concurrent.TimeUnit;



public final class UserClient {

    public static void main(String[] args) throws Exception {

        ManagedChannel channel = ManagedChannelBuilder

            .forAddress("localhost", 9090)

            .usePlaintext()

            .build();



        try {

            UserServiceGrpc.UserServiceBlockingStub stub = UserServiceGrpc

                .newBlockingStub(channel)

                .withDeadlineAfter(200, TimeUnit.MILLISECONDS);



            GetUserResponse response = stub.getUser(

                GetUserRequest.newBuilder().setUserId("u-123").build()

            );



            System.out.println(response.getEmail());

        } catch (StatusRuntimeException e) {

            System.err.println(e.getStatus().getCode() + ": " + e.getStatus().getDescription());

        } finally {

            channel.shutdownNow().awaitTermination(5, TimeUnit.SECONDS);

        }

    }

}

```

### 3. RPC types

gRPC поддерживает четыре формы вызова:

| Тип RPC                 | Форма                      | Когда использовать                    | Production-риск                               |
| ----------------------- | -------------------------- | ------------------------------------- | --------------------------------------------- |
| Unary                   | 1 request -> 1 response    | Обычные command/query вызовы          | Без deadline превращается в hanging call      |
| Server streaming        | 1 request -> N responses   | Ленты событий, прогресс, выгрузки     | Клиент может читать медленнее сервера         |
| Client streaming        | N requests -> 1 response   | Upload/batching/aggregation           | Нужно контролировать размер и backpressure    |
| Bidirectional streaming | N requests <-> N responses | Realtime session, chat, control plane | Сложнее lifecycle, cancellation, flow control |

> [!tip] Senior-позиция

> На интервью не говори «gRPC быстрее REST». Правильнее: gRPC обычно эффективнее для строго типизированного service-to-service взаимодействия, особенно при большом количестве небольших вызовов, streaming и polyglot clients. Но для публичного browser-facing API REST/JSON или GraphQL часто проще из-за tooling, cache semantics, debugability и compatibility.

### 4. HTTP/2 и transport

В gRPC каждый RPC — это HTTP/2 stream. Несколько streams могут жить поверх одного connection. Это даёт:

- multiplexing: несколько одновременных RPC без отдельного TCP connection на каждый;

- binary framing: сообщения разбиты на frames;

- header compression;

- flow control на уровне HTTP/2;

- trailers: финальный gRPC status часто приходит в HTTP/2 trailers.

```mermaid

flowchart TD

  A[ManagedChannel] --> B[HTTP/2 connection]

  B --> C[Stream 1: GetUser]

  B --> D[Stream 3: CreateOrder]

  B --> E[Stream 5: StreamEvents]

  C --> F[Headers + protobuf message + trailers]

  D --> G[Headers + protobuf message + trailers]

  E --> H[Many protobuf messages + trailers]

```

### 5. Metadata

Metadata — это gRPC-аналог headers/trailers для служебных данных:

| Что кладут в metadata | Пример                               |
| --------------------- | ------------------------------------ |
| Auth                  | `authorization: Bearer ...`          |
| Tracing               | `traceparent`, `x-request-id`        |
| Tenant                | `x-tenant-id`                        |
| Routing               | region, shard, version               |
| Debug                 | request source, feature flag context |

Client interceptor для auth metadata:

```java

package com.example.grpc;



import io.grpc.CallOptions;

import io.grpc.Channel;

import io.grpc.ClientCall;

import io.grpc.ClientInterceptor;

import io.grpc.ForwardingClientCall;

import io.grpc.Metadata;

import io.grpc.MethodDescriptor;



public final class AuthClientInterceptor implements ClientInterceptor {

    private static final Metadata.Key<String> AUTHORIZATION = Metadata.Key.of(

        "authorization",

        Metadata.ASCII_STRING_MARSHALLER

    );



    private final String token;



    public AuthClientInterceptor(String token) {

        this.token = token;

    }



    @Override

    public <ReqT, RespT> ClientCall<ReqT, RespT> interceptCall(

            MethodDescriptor<ReqT, RespT> method,

            CallOptions callOptions,

            Channel next) {

        ClientCall<ReqT, RespT> call = next.newCall(method, callOptions);

        return new ForwardingClientCall.SimpleForwardingClientCall<>(call) {

            @Override

            public void start(Listener<RespT> responseListener, Metadata headers) {

                headers.put(AUTHORIZATION, "Bearer " + token);

                super.start(responseListener, headers);

            }

        };

    }

}

```

### 6. Status codes

В gRPC ошибка — это не HTTP 500 с произвольным JSON. Клиент получает `Status`.

| Status                | Типичный смысл                          | Retry?                                   |
| --------------------- | --------------------------------------- | ---------------------------------------- |
| `OK`                  | Успех                                   | Нет                                      |
| `INVALID_ARGUMENT`    | Клиент прислал некорректный request     | Нет                                      |
| `NOT_FOUND`           | Сущность не найдена                     | Обычно нет                               |
| `ALREADY_EXISTS`      | Конфликт создания                       | Обычно нет                               |
| `UNAUTHENTICATED`     | Нет/битый credential                    | Нет, кроме refresh token сценария        |
| `PERMISSION_DENIED`   | Credential есть, прав нет               | Нет                                      |
| `RESOURCE_EXHAUSTED`  | Rate limit/quota/capacity               | Иногда, с backoff                        |
| `FAILED_PRECONDITION` | Нарушено состояние системы              | Обычно нет                               |
| `ABORTED`             | Конкурентный конфликт                   | Иногда, retry whole transaction          |
| `UNAVAILABLE`         | Временная недоступность сервиса         | Да, если операция idempotent             |
| `DEADLINE_EXCEEDED`   | Deadline истёк                          | Только осторожно на уровне всей операции |
| `INTERNAL`            | Баг/инвариант внутри сервера            | Обычно нет                               |
| `UNKNOWN`             | Runtime не смог классифицировать ошибку | Плохо, нужно чинить mapping              |

> [!danger] Антипаттерн

> `catch (Exception e) { throw Status.UNKNOWN.asRuntimeException(); }` — это убийство диагностики. Клиент теряет различие между validation error, concurrency conflict, auth problem, timeout и server bug.

### 7. Deadlines and cancellation

Deadline — обязательная часть production gRPC.

Клиент задаёт верхнюю границу ожидания:

```java

UserServiceGrpc.UserServiceBlockingStub stub = UserServiceGrpc

    .newBlockingStub(channel)

    .withDeadlineAfter(150, TimeUnit.MILLISECONDS);

```

Сервер должен уважать cancellation:

```java

package com.example.grpc;



import io.grpc.Context;



public final class CancellationAwareWorker {

    public void doWork() {

        for (int i = 0; i < 100; i++) {

            if (Context.current().isCancelled()) {

                return;

            }

            step(i);

        }

    }



    private void step(int i) {

        // small unit of work

    }

}

```

Senior-логика:

- deadline должен быть меньше upstream timeout;

- retry должен укладываться в общий budget;

- server должен прекращать работу после cancellation;

- длинные DB/HTTP операции должны тоже иметь timeout;

- `DEADLINE_EXCEEDED` не означает точно «сервер ничего не сделал».

### 8. Retry, hedging, idempotency

gRPC retry может быть настроен через service config, но архитектурно это не магия. Retry безопасен только если операция idempotent или имеет idempotency key.

| Операция                            | Retry безопасен? | Почему                                      |
| ----------------------------------- | ---------------- | ------------------------------------------- |
| `GetUser`                           | Да               | Read-only query                             |
| `CreatePayment` без idempotency key | Нет              | Можно создать два платежа                   |
| `CreatePayment` с idempotency key   | Да, осторожно    | Сервер дедуплицирует попытки                |
| `ReserveInventory`                  | Обычно нет       | Меняет состояние и может нарушить invariant |
| `CommitTransaction`                 | Нет              | Нужен domain-specific protocol              |

Связка с [[08_Integration_Kafka_Redis/Circuit Breaker Retry Timeout Backoff|Circuit Breaker Retry Timeout Backoff]]: в gRPC retry без deadline и backoff быстро превращается в retry storm.

### 9. Interceptors

Interceptors — это gRPC-эквивалент middleware/AOP для RPC.

| Interceptor       | Где работает                 | Что туда кладут                                       |
| ----------------- | ---------------------------- | ----------------------------------------------------- |
| ClientInterceptor | Перед outbound call          | auth, tracing, deadline defaults, metrics             |
| ServerInterceptor | Перед service implementation | auth, logging, tracing, tenant extraction, rate limit |

Server interceptor для request id:

```java

package com.example.grpc;



import io.grpc.ForwardingServerCallListener;

import io.grpc.Metadata;

import io.grpc.ServerCall;

import io.grpc.ServerCallHandler;

import io.grpc.ServerInterceptor;



public final class RequestIdServerInterceptor implements ServerInterceptor {

    private static final Metadata.Key<String> REQUEST_ID = Metadata.Key.of(

        "x-request-id",

        Metadata.ASCII_STRING_MARSHALLER

    );



    @Override

    public <ReqT, RespT> ServerCall.Listener<ReqT> interceptCall(

            ServerCall<ReqT, RespT> call,

            Metadata headers,

            ServerCallHandler<ReqT, RespT> next) {

        String requestId = headers.get(REQUEST_ID);

        ServerCall.Listener<ReqT> listener = next.startCall(call, headers);

        return new ForwardingServerCallListener.SimpleForwardingServerCallListener<>(listener) {

            @Override

            public void onHalfClose() {

                // put requestId into MDC/Context here in real code

                super.onHalfClose();

            }

        };

    }

}

```

> [!warning] Context propagation

> В Java нельзя бездумно переносить auth/trace/request context через `ThreadLocal`: gRPC, Netty, async callbacks и executors могут менять thread. Используй gRPC `Context`, OpenTelemetry context или framework integration.

### 10. Spring integration

В Spring-приложении gRPC обычно интегрируется как отдельный server/client layer рядом с REST.

```mermaid

flowchart LR

  A[gRPC client] --> B[gRPC server adapter]

  B --> C[Application service]

  C --> D[Repository]

  E[REST controller] --> C

```

Senior-граница: gRPC service implementation не должен становиться местом бизнес-логики. Это adapter layer. Он валидирует transport-level контракт, маппит protobuf messages в application commands/queries и обратно.

| Где                     | Что должно быть                              |
| ----------------------- | -------------------------------------------- |
| `.proto`                | API contract, neutral transport DTO          |
| gRPC service impl       | Mapping, status mapping, metadata extraction |
| Application service     | Use cases, transactions, domain rules        |
| Repository/client ports | DB/downstream integration                    |
| Interceptors            | Cross-cutting concerns                       |

Связанные темы: [[06_Spring_Enterprise/Spring Security JWT OAuth2 OIDC|Spring Security JWT OAuth2 OIDC]], [[06_Spring_Enterprise/Spring Transactions|Spring Transactions]], [[06_Spring_Enterprise/Spring Testing Strategy|Spring Testing Strategy]], [[12_Observability_Production/Observability Master Map|Observability Master Map]].

---

## Senior answer (30-60 секунд на собесе)

gRPC — это RPC framework поверх HTTP/2, где контракт описывается в Protocol Buffers, а Java-клиент и сервер получают сгенерированные stubs. В production он полезен для внутреннего service-to-service взаимодействия: строгий контракт, polyglot clients, эффективная сериализация, streaming, deadlines, metadata, status codes и interceptors.

Внутри вызов проходит через generated stub, `ManagedChannel`, HTTP/2 stream, protobuf serialization и server-side method dispatcher. Ответ завершается gRPC status в trailers, а не просто HTTP-кодом.

Ломается gRPC обычно не на синтаксисе, а на эксплуатации: нет deadlines, неправильные retries, несовместимые изменения `.proto`, неуважение cancellation, большие сообщения вместо streaming, потеря trace/auth metadata, плохой status mapping. Trade-off: получаем строгий и быстрый контракт, но платим более сложным tooling, codegen, schema evolution, debugging и неидеальной совместимостью с browser/public API. Не стоит использовать gRPC как публичный API «для всех», для простого CRUD без строгих latency требований или там, где команда не готова поддерживать contract-first discipline.

---

## Production case

Симптом: после частичного замедления `profile-service` у `order-service` выросла latency с p95 80 мс до p95 3.5 сек, потом начали заканчиваться Tomcat worker threads. CPU был не максимальный, DB нормальная, но входящие REST-запросы зависали. В логах много `io.grpc.StatusRuntimeException: UNAVAILABLE` и `DEADLINE_EXCEEDED`, но не было единого паттерна.

Схема была такой:

```mermaid

flowchart LR

  A[Mobile/API Gateway] --> B[order-service REST]

  B --> C[profile-service gRPC]

  B --> D[payment-service gRPC]

  C --> E[(Profile DB)]

```

Гипотезы:

1. Сломался DNS/service discovery.

2. Не хватает gRPC channels.

3. Netty event loop заблокирован.

4. Downstream `profile-service` стал медленным.

5. Retry усиливает проблему.

6. Не настроены deadlines.

Как проверяли:

- посмотрели метрики по gRPC status codes: рост `DEADLINE_EXCEEDED` и `UNAVAILABLE`;

- сняли thread dump `order-service`: много Tomcat threads блокируются на blocking stub call;

- проверили client config: у blocking stub не было `withDeadlineAfter`;

- проверили retry: application-level retry делал 3 попытки без jitter;

- в `profile-service` нашли медленный запрос после изменения индекса;

- в traces увидели, что один входящий HTTP request мог ждать downstream до нескольких секунд;

- в gRPC server logs увидели, что часть отменённых клиентом запросов всё равно продолжала работать до конца.

Root cause: gRPC вызов был синхронный, без deadline на client side. Когда `profile-service` стал отвечать медленно, `order-service` продолжал держать worker threads. Retry без budget и jitter создавал дополнительную нагрузку. Server-side код не проверял cancellation и продолжал выполнять дорогую работу даже после того, как клиент уже отвалился.

Плохой client code:

```java

ProfileResponse profile = profileStub.getProfile(

    ProfileRequest.newBuilder().setUserId(userId).build()

);

```

Фикс:

```java

ProfileResponse profile = profileStub

    .withDeadlineAfter(150, TimeUnit.MILLISECONDS)

    .getProfile(ProfileRequest.newBuilder().setUserId(userId).build());

```

Дополнительно:

- выставили per-method deadlines: быстрые queries 100-200 мс, тяжёлые операции отдельно;

- retry оставили только для idempotent read calls и только на `UNAVAILABLE`/частично `RESOURCE_EXHAUSTED`;

- добавили exponential backoff + jitter;

- server-side добавил periodic cancellation checks;

- добавили metrics по `grpc.client.calls{method,status}` и histogram latency;

- добавили trace propagation через metadata;

- на dashboards вывели top methods по `DEADLINE_EXCEEDED`, `UNAVAILABLE`, `RESOURCE_EXHAUSTED`;

- в контракт добавили idempotency key для state-changing operations;

- в performance tests добавили сценарий slow downstream.

Как предотвратили повтор:

- code review rule: любой outbound gRPC call обязан иметь deadline;

- platform interceptor ставит default deadline, если разработчик не задал явный;

- retry config лежит централизованно и запрещён для non-idempotent методов;

- service template включает tracing/auth/deadline interceptors;

- contract review запрещает breaking `.proto` changes без новой версии package;

- staging load test проверяет slow downstream и cancellation.

---

## Что упускают на Middle, но обязаны знать на Senior

### 1. `ManagedChannel` нужно переиспользовать

Middle может создавать channel на каждый request, потому что «это же клиент». Senior понимает, что channel держит transport state, connection, resolver, LB и должен жить долго. Stubs дешёвые, их можно создавать/настраивать от channel.

### 2. Deadline — часть API-вызова, а не просто timeout в конфиге

Deadline должен отражать latency budget всей цепочки. Если upstream ждёт 300 мс, downstream call на 2 секунды бессмысленен. Senior умеет объяснить budget propagation: API gateway -> service A -> service B -> DB.

### 3. Protobuf compatibility держится на field numbers

Переименование поля обычно безопаснее, чем переиспользование номера. Удалённые поля нужно `reserved`. Enum должен иметь zero value. `optional`, wrapper types и default values надо понимать, иначе легко потерять различие между «поле не прислали» и «прислали значение по умолчанию».

### 4. gRPC status mapping должен быть частью контракта

Если validation маппится в `INTERNAL`, клиент будет retry-ить то, что не надо retry-ить. Если capacity issue маппится в `UNKNOWN`, SRE не увидит quota/load проблему. Senior явно проектирует error taxonomy.

### 5. Streaming требует flow control, cancellation и lifecycle thinking

Server streaming — не просто `for (...) onNext(...)`. Нужно учитывать `isReady`, slow consumers, bounded queues, cancellation, deadline, memory pressure и backpressure.

### 6. Interceptors — мощный инструмент, но не место для бизнес-логики

Auth, tracing, logging, metrics, tenant context — да. Проверка доменных правил, выбор тарифного плана, изменение бизнес-решений — нет.

### 7. REST vs gRPC — это не религиозный выбор

gRPC хорош для internal typed RPC и streaming. REST/JSON часто лучше для public APIs, browser clients, caching/CDN, простого debug через curl и менее строгих клиентов. Senior выбирает транспорт под boundary, а не под хайп.

---

## Типичные ошибки и антипаттерны

### 1. Channel per request

Плохо:

```java

public GetUserResponse getUser(String userId) {

    ManagedChannel channel = ManagedChannelBuilder

        .forAddress("profile-service", 9090)

        .usePlaintext()

        .build();



    try {

        return UserServiceGrpc.newBlockingStub(channel)

            .getUser(GetUserRequest.newBuilder().setUserId(userId).build());

    } finally {

        channel.shutdownNow();

    }

}

```

Почему плохо: каждый request создаёт transport infrastructure заново. Это бьёт по latency, connection churn, DNS/LB, TLS handshake и ресурсам.

Лучше: channel как singleton bean, stubs поверх него.

```java

public final class ProfileGateway {

    private final UserServiceGrpc.UserServiceBlockingStub stub;



    public ProfileGateway(ManagedChannel channel) {

        this.stub = UserServiceGrpc.newBlockingStub(channel);

    }



    public GetUserResponse getUser(String userId) {

        return stub.withDeadlineAfter(150, TimeUnit.MILLISECONDS)

            .getUser(GetUserRequest.newBuilder().setUserId(userId).build());

    }

}

```

### 2. Нет deadline

Плохо:

```java

OrderResponse response = orderStub.createOrder(request);

```

Почему плохо: вызов может зависнуть до transport/system timeout. Под нагрузкой это превращается в thread starvation.

Лучше:

```java

OrderResponse response = orderStub

    .withDeadlineAfter(300, TimeUnit.MILLISECONDS)

    .createOrder(request);

```

### 3. Retry на non-idempotent метод

Плохо:

```java

PaymentResponse response = retryTemplate.execute(ctx ->

    paymentStub.createPayment(request)

);

```

Почему плохо: если первый вызов дошёл до сервера, но ответ потерялся, retry может создать второй платёж.

Лучше: idempotency key в контракте.

```proto

message CreatePaymentRequest {

  string idempotency_key = 1;

  string order_id = 2;

  int64 amount_cents = 3;

  string currency = 4;

}

```

### 4. Большой payload вместо streaming

Плохо:

```proto

message ExportResponse {

  repeated User users = 1;

}



service ExportService {

  rpc ExportUsers(ExportRequest) returns (ExportResponse);

}

```

Почему плохо: большой response держится в памяти, упирается в max message size, долго сериализуется, плохо отменяется.

Лучше:

```proto

service ExportService {

  rpc ExportUsers(ExportRequest) returns (stream User);

}

```

### 5. Breaking change в `.proto`

Плохо:

```proto

message User {

  string id = 1;

  string email = 2;

}

```

Потом кто-то меняет:

```proto

message User {

  string id = 1;

  int64 email_verified_at = 2;

}

```

Почему плохо: field number `2` переиспользован под другой смысл. Старые клиенты/серверы могут интерпретировать данные неправильно.

Лучше:

```proto

message User {

  string id = 1;

  reserved 2;

  reserved "email";

  int64 email_verified_at = 3;

}

```

### 6. Все ошибки как `UNKNOWN`

Плохо:

```java

try {

    service.doWork();

} catch (Exception e) {

    responseObserver.onError(Status.UNKNOWN.asRuntimeException());

}

```

Лучше:

```java

try {

    service.doWork();

} catch (IllegalArgumentException e) {

    responseObserver.onError(Status.INVALID_ARGUMENT.withDescription(e.getMessage()).asRuntimeException());

} catch (EntityNotFoundException e) {

    responseObserver.onError(Status.NOT_FOUND.withDescription(e.getMessage()).asRuntimeException());

} catch (CapacityException e) {

    responseObserver.onError(Status.RESOURCE_EXHAUSTED.withDescription("capacity exceeded").asRuntimeException());

} catch (Exception e) {

    responseObserver.onError(Status.INTERNAL.withDescription("internal error").asRuntimeException());

}

```

### 7. Логирование полного protobuf payload с PII

Плохо:

```java

log.info("grpc request={}", request);

```

Почему плохо: protobuf `toString()` может вывести email, phone, token, address, internal ids. В gRPC payload часто богаче, чем REST JSON.

Лучше: логировать method, status, duration, request id, tenant, safe identifiers.

### 8. Бизнес-логика в gRPC adapter

Плохо:

```java

@Override

public void createOrder(CreateOrderRequest request, StreamObserver<CreateOrderResponse> observer) {

    if (request.getItemsCount() > 10 && request.getUserTier().equals("BASIC")) {

        // domain rule прямо в transport adapter

    }

}

```

Лучше: adapter маппит request в command, а доменная логика живёт в application service.

---

## Практика руками

1. **Собрать unary gRPC service на Java.**

   Создай `.proto`, сгенерируй Java classes, подними server на `localhost:9090`, напиши blocking client. Проверяемый результат: client получает response, server логирует method.

2. **Добавить deadlines и увидеть `DEADLINE_EXCEEDED`.**

   На server добавь `Thread.sleep(500)`, на client поставь `withDeadlineAfter(100, MILLISECONDS)`. Проверяемый результат: client получает `StatusRuntimeException` с code `DEADLINE_EXCEEDED`.

3. **Проверить cancellation на server side.**

   Сделай долгий цикл и каждые 50 мс проверяй `Context.current().isCancelled()`. Проверяемый результат: после client deadline server прекращает работу раньше полного цикла.

4. **Сделать metadata interceptor.**

   Client interceptor кладёт `x-request-id`, server interceptor читает и пишет в лог. Проверяемый результат: request id виден в server logs.

5. **Сломать и починить `.proto` compatibility.**

   Удали поле, переиспользуй number, потом добавь `reserved`. Проверяемый результат: через buf/protoc breaking check или review видно, почему reuse опасен.

6. **Сделать server streaming export.**

   Реализуй `rpc ExportUsers(...) returns (stream User)`, отправь 1000 сообщений. Проверяемый результат: client читает поток, а не один огромный response.

7. **Прогнать gRPC через observability.**

   Добавь metrics по method/status/duration и trace id propagation. Проверяемый результат: видно p95/p99 latency и распределение status codes.

---

## Interview questions

### Базовые вопросы

1. Что такое gRPC и чем он отличается от REST?

2. Что лежит в `.proto` файле и зачем нужен `protoc`?

3. Какие четыре типа RPC поддерживает gRPC?

4. Что такое `ManagedChannel` и почему его нельзя создавать на каждый request?

5. Чем blocking stub отличается от async stub?

6. Что такое metadata в gRPC?

7. Где в gRPC передаётся финальный status?

### Senior follow-up questions

1. Почему deadline важнее обычного socket timeout?

2. Как deadline должен соотноситься с latency budget upstream-сервиса?

3. Что будет, если client deadline истёк, но server продолжает работу?

4. Как сервер в Java может понять, что call cancelled?

5. Почему `DEADLINE_EXCEEDED` не гарантирует, что операция не выполнилась?

6. Какие gRPC status codes считаются retryable?

7. Почему retry без idempotency key опасен для `CreatePayment`?

8. Как спроектировать idempotent command в gRPC контракте?

9. Чем `UNAVAILABLE` отличается от `INTERNAL`?

10. Почему нельзя все validation errors возвращать как `UNKNOWN`?

11. Как маппить domain exception в gRPC status?

12. Где хранить подробности ошибки: description, metadata, google.rpc.Status?

13. Что такое protobuf field number и почему его нельзя переиспользовать?

14. Что делает `reserved` в protobuf?

15. Почему enum должен иметь zero value?

16. Как отличить «поле не прислали» от default value в proto3?

17. Когда использовать `optional`, wrapper types или `oneof`?

18. Почему `double`/`float` опасны для денег?

19. Как представлять decimal/money в protobuf?

20. Как версионировать gRPC API: package `v1`, новый service или новые methods?

21. Как избежать breaking changes при добавлении поля?

22. Что опаснее: удалить поле или изменить его type?

23. Почему REST проще для public browser API?

24. Как gRPC работает в браузере и зачем нужен gRPC-Web?

25. Чем server streaming отличается от pagination?

26. Когда большой response лучше заменить на server streaming?

27. Как работает HTTP/2 multiplexing в gRPC?

28. Может ли один медленный stream заблокировать другие?

29. Что такое flow control в HTTP/2/gRPC?

30. Как в Java не переполнить память при server streaming?

31. Что такое `StreamObserver` и какие ошибки с ним типичны?

32. Почему нельзя вызывать `onNext` после `onCompleted`/`onError`?

33. Что делать, если client читает stream медленно?

34. Где использовать interceptors, а где они вредят?

35. Как передавать JWT/OAuth2 token в gRPC?

36. Чем TLS отличается от mTLS в service-to-service gRPC?

37. Как связать gRPC metadata и OpenTelemetry trace context?

38. Почему `ThreadLocal` может сломаться в async gRPC flow?

39. Как тестировать gRPC service без реального порта?

40. Когда использовать in-process server в тестах?

41. Как contract tests применяются к `.proto`?

42. Как проверить backward compatibility protobuf-контракта в CI?

43. Чем gRPC health checking отличается от HTTP actuator health?

44. Как балансировать gRPC clients в Kubernetes?

45. Почему L7 load balancer должен понимать HTTP/2/gRPC?

46. Что будет, если ingress/proxy не поддерживает trailers?

47. Как настроить max inbound message size и почему default нельзя просто увеличивать бесконечно?

48. Какие метрики обязательны для gRPC client/server?

49. Как расследовать рост `DEADLINE_EXCEEDED` в production?

50. Когда ты сознательно выберешь REST вместо gRPC?

### Вопросы с подвохом

1. Если gRPC call вернул `DEADLINE_EXCEEDED`, можно ли безопасно повторить вызов?

2. Если поле в protobuf переименовали, это breaking change?

3. Если поле в protobuf удалили, можно ли его номер использовать для нового поля?

4. Если client получил `UNAVAILABLE`, значит сервер точно не обработал request?

5. Если gRPC быстрее REST в benchmark, значит его надо использовать для public API?

6. Если у нас один `ManagedChannel`, значит у нас только один одновременный запрос?

7. Если server streaming отправляет данные через HTTP/2, значит backpressure решён автоматически?

---

## Шпаргалка на 30 секунд

- gRPC = contract-first RPC поверх HTTP/2 + Protobuf + generated stubs.

- `ManagedChannel` переиспользуем; stubs дешёвые и настраиваемые.

- Production минимум: deadline, cancellation, status mapping, metadata propagation, metrics/traces, TLS/mTLS.

- Retry только с idempotency и общим latency budget; `DEADLINE_EXCEEDED` не значит «ничего не произошло».

- В protobuf нельзя переиспользовать field numbers; удалённые поля помечай `reserved`.

- Streaming требует flow control thinking: slow consumers, cancellation, memory bounds.

- gRPC service implementation — adapter, бизнес-логика должна жить в application service.

---

## Что почитать дальше

1. [gRPC Core concepts, architecture and lifecycle](https://grpc.io/docs/what-is-grpc/core-concepts/) — базовая модель gRPC: service definition, RPC types, deadlines, cancellation, metadata.

2. [gRPC Java basics](https://grpc.io/docs/languages/java/basics/) — практический Java tutorial с `.proto`, server и client.

3. [gRPC Deadlines guide](https://grpc.io/docs/guides/deadlines/) — обязательный материал для production: deadlines, cancellation и propagation.

4. [gRPC Status Codes](https://grpc.io/docs/guides/status-codes/) — как правильно классифицировать ошибки, чтобы retry/alerting работали.

5. [gRPC Retry guide](https://grpc.io/docs/guides/retry/) — transparent retry, retry policy и ограничения retry semantics.

6. [Protocol Buffers proto3 language guide](https://protobuf.dev/programming-guides/proto3/) — правила схем, field numbers, reserved, enum, optional/presence.

7. [Protocol Buffers Java Generated Code Guide](https://protobuf.dev/reference/java/java-generated/) — что именно генерируется в Java и какие есть нюансы API.

8. [Spring gRPC Reference](https://docs.spring.io/spring-grpc/reference/getting-started.html) — официальный Spring-friendly способ поднимать gRPC server/client в Spring Boot.

9. [Habr: Способ организации gRPC контрактов и их версионирования](https://habr.com/ru/articles/864918/) — полезно именно про contract-first, генерацию, публикацию контрактов и совместимость.

10. [Habr: Создание и тестирование gRPC сервиса Spring Boot](https://habr.com/ru/articles/767130/) — простой практический вход в Spring Boot + gRPC + tests.

11. [JUG.ru / JPoint YouTube: доклады про REST, JSON, Protobuf, gRPC](https://www.youtube.com/@JUGru) — искать по `gRPC`, `Protobuf`, `microservices communication`; хорошо для русскоязычного объяснения на собес.

12. [GopherCon: gRPC from Tutorial to Production](https://www.youtube.com/watch?v=7FZ6ZyzGex0) — не Java, но сильный production-разбор: deadlines, errors, streaming, operational thinking.

---

## Недостающие смежные темы

- Protocol Buffers — отдельная заметка нужна про schema evolution, field presence, money/decimal, enum, oneof, reserved и breaking changes.

- gRPC Load Balancing and Service Discovery — Kubernetes, xDS, client-side LB, Envoy, ingress, HTTP/2 connection behavior.

- gRPC Streaming and Backpressure — отдельная тема, потому что streaming на Senior-собесе быстро уходит в flow control, memory и cancellation.

- gRPC Security mTLS JWT — authentication metadata, TLS/mTLS, service identity, SPIFFE/SPIRE, auth interceptors.

- API Compatibility and Versioning — REST/gRPC/event contracts, consumer-driven contracts, buf breaking, semantic versioning.

- [[12_Observability_Production/Observability Master Map|Observability Master Map]] — gRPC без status/latency/deadline/tracing metrics почти невозможно нормально дебажить.

- [[08_Integration_Kafka_Redis/Circuit Breaker Retry Timeout Backoff|Circuit Breaker Retry Timeout Backoff]] — retry/deadline/circuit breaker должны проектироваться вместе, иначе получится retry storm.

- [[06_Spring_Enterprise/Spring Testing Strategy|Spring Testing Strategy]] — in-process gRPC tests, contract tests, Testcontainers, integration tests для generated clients.
