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

  - "[[06_Spring_Enterprise/Spring Security JWT OAuth2 OIDC|Spring Security JWT OAuth2 OIDC]]"

  - "[[06_Spring_Enterprise/Spring Testing Strategy|Spring Testing Strategy]]"

  - "[[06_Spring_Enterprise/Spring Transactions|Spring Transactions]]"

  - "[[08_Integration_Kafka_Redis/Circuit Breaker Retry Timeout Backoff|Circuit Breaker Retry Timeout Backoff]]"

  - "[[08_Integration_Kafka_Redis/gRPC Basics|gRPC Basics]]"

  - "[[08_Integration_Kafka_Redis/WebSocket|WebSocket]]"

  - "[[08_Integration_Kafka_Redis/Kafka Master Map|Kafka Master Map]]"

  - "[[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]]"

  - "[[06_Spring_Enterprise/Testcontainers|Testcontainers]]"

  - "[[12_Observability_Production/Observability Master Map|Observability Master Map]]"

---

# API Design

## TL;DR

API Design — это проектирование контракта между системами: ресурсы, операции, ошибки, совместимость, безопасность, лимиты, идемпотентность, пагинация, observability и правила эволюции.

Senior Java Backend должен думать не только о красивых URL, а о том, как API переживёт несколько лет клиентов, версий мобильных приложений, retries, partial failures, schema evolution, backward compatibility и автоматическую генерацию клиентов/тестов из OpenAPI.

Версия в этой заметке: HTTP JSON APIs, REST-like/resource-oriented APIs, Java 21+, Spring Boot 3.x/4.x, OpenAPI 3.1, RFC 9110 HTTP Semantics, RFC 9457 Problem Details, OAuth2/OIDC/JWT, Kubernetes/microservices.

---

## Mental model

Представь API как договор аренды помещения в бизнес-центре.

Пока договор внутри твоей команды, можно быстро переписать пункт и договориться устно. Но как только договор подписали внешние арендаторы, банки, охрана, клининг и бухгалтерия, любое изменение начинает стоить денег. Нельзя просто переименовать комнату, поменять ключи, убрать лифт или изменить правила въезда ночью: у клиентов уже есть пропуска, маршруты, интеграции, расписания и ожидания.

API работает так же. Endpoint — это не метод контроллера. Это публичный контракт. URL, HTTP method, request body, response body, status codes, headers, error format, rate limits, auth rules, pagination semantics и ordering — всё это пункты договора.

Где метафора ломается так же, как реальный API:

- устный договор не масштабируется: без OpenAPI и contract tests команды начинают трактовать контракт по-разному;

- «мы чуть-чуть переименовали поле» ломает клиента так же, как смена номера офиса ломает доставку;

- новый пункт договора может быть безопасным, если он optional и не мешает старым арендаторам;

- удаление поля, смена типа или изменение смысла статуса — breaking change;

- внутренний ремонт не должен менять вход для арендатора: можно переписать DB/schema/service, но API contract должен остаться стабильным;

- если охрана иногда пускает, а иногда нет без понятной причины, арендаторы не могут автоматизировать процесс: ошибки должны быть machine-readable.

> [!danger]

> API — это product surface. Даже внутренний API через 6 месяцев становится внешним для другой команды, cron job, BI-интеграции, мобильного клиента или AI-agent. Проектируй как долгоживущий контракт, а не как временный контроллер.

---

## Как это работает внутри

API Design начинается не с `@RestController`, а с ответа на четыре вопроса:

1. Кто consumer?

2. Какой use case он решает?

3. Какие invariants нельзя нарушить?

4. Как контракт будет эволюционировать без синхронного деплоя всех клиентов?

После этого выбирается стиль API: REST-like HTTP, RPC, GraphQL, gRPC, event-driven API, WebSocket/SSE. Ошибка Middle-уровня — пытаться любой use case засунуть в CRUD REST.

```mermaid

mindmap
  root((API Design))
    Contract
      Resource model
        Entities
        Aggregates
        Subresources
      Operations
        REST endpoints
        Commands
        Queries
      Schema
        Request DTO
        Response DTO
        Field naming
        Required optional fields
      Status codes
        2xx success
        4xx client errors
        5xx server errors
      Error model
        Error code
        Message
        Details
        Correlation ID

    Compatibility
      Backward compatibility
        Additive changes
        Optional fields
        Stable semantics
      Breaking changes
        Removed fields
        Changed types
        Changed behavior
      Versioning
        URL versioning
        Header versioning
        Media type versioning
      Deprecation
        Sunset header
        Migration guide
      OpenAPI
      Consumer-driven contracts

    Behavior
      Idempotency
        GET safe
        PUT idempotent
        DELETE idempotent
        POST with Idempotency-Key
      Pagination
        Offset limit
        Cursor based
        Stable ordering
      Filtering
      Sorting
      Rate limiting
        429 Too Many Requests
        Retry-After
      Timeouts
      Retries
        Exponential backoff
        Jitter
      Partial failures

    Security
      AuthN
        OAuth2
        JWT
        Session
      AuthZ
        RBAC
        ABAC
        Scopes
        Claims
      Validation
        Input validation
        Output validation
      Data protection
        PII minimization
        Masking
        Encryption
      Abuse protection
        Rate limits
        Audit logs

    Production
      Observability
        Structured logs
        Metrics
        Distributed tracing
        Correlation ID
      Reliability
        SLO
        SLA
        Error budget
      Documentation
        OpenAPI
        Examples
        Changelog
      Operations
        Monitoring
        Alerting
        Rollback
        Feature flags
```

---

### 1. Выбор API style

| Стиль               | Когда подходит                                                     | Когда не подходит                                                                | Senior-нюанс                                                       |
| ------------------- | ------------------------------------------------------------------ | -------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| REST-like HTTP JSON | Public/internal CRUD, resource-oriented domain, browser/mobile/BFF | Low-latency binary protocol, strict streaming, complex graph queries             | Дешёвый onboarding, но нужен строгий contract discipline           |
| RPC over HTTP       | Command-heavy API, внутренние operations, actions важнее resources | Public API с долгим lifecycle и большим количеством клиентов                     | Не маскировать RPC под REST через `/doSomething` без причины       |
| gRPC                | Service-to-service, typed contract, streaming, high throughput     | Browser-first public API без gateway, простая интеграция с внешними клиентами    | Хорошо для internal mesh, но дороже tooling для public consumers   |
| GraphQL             | Клиентам нужны разные projections и graph traversal                | Simple commands, высокая write consistency, сложная authorization на field-level | Решает overfetching, но добавляет complexity в caching, N+1, authz |
| WebSocket/SSE       | Real-time updates, subscriptions, server push                      | Обычный request/response CRUD                                                    | Нужно решать session lifecycle, reconnect, backpressure            |
| Events              | Асинхронные изменения состояния, интеграции, eventual consistency  | Синхронный read-after-write ответ пользователю                                   | Contract живёт в schema/event versioning, а не в HTTP status       |

> [!tip]

> На Senior-собесе сильный ответ: «Я сначала выбираю communication pattern, а потом HTTP methods. API style должен вытекать из use case, latency, coupling, consumers и operational model».

---

### 2. Resource model

REST-like API держится на ресурсах (`resources`) и представлениях (`representations`). Ресурс — это стабильная бизнес-сущность или коллекция, а не Java class и не таблица в БД.

Хороший resource model:

- отражает язык домена;

- стабилен при изменении внутренней реализации;

- не раскрывает database schema;

- не требует глубокого nesting;

- имеет понятные identifiers;

- поддерживает evolution без breaking changes.

Плохо:

```http

GET /getUserOrdersByUserId?userId=42

POST /createNewOrder

POST /order/updateStatus

```

Лучше:

```http

GET /users/42/orders

POST /orders

PATCH /orders/123/status

```

Но `PATCH /orders/123/status` не всегда лучше `POST /orders/123/cancel`. Если отмена заказа — бизнес-команда с side effects, audit trail, validation и compensation, command endpoint может быть честнее.

| Use case                   | Хороший endpoint                           | Почему                                               |
| -------------------------- | ------------------------------------------ | ---------------------------------------------------- |
| Получить заказ             | `GET /orders/{orderId}`                    | Чтение конкретного ресурса                           |
| Создать заказ              | `POST /orders`                             | Сервер создаёт новый resource id                     |
| Обновить адрес доставки    | `PATCH /orders/{orderId}/delivery-address` | Частичное изменение подресурса                       |
| Отменить заказ             | `POST /orders/{orderId}/cancellation`      | Команда создаёт факт отмены, а не просто меняет поле |
| Получить платежи заказа    | `GET /orders/{orderId}/payments`           | Подколлекция с понятной ownership-связью             |
| Повторить отправку webhook | `POST /webhook-deliveries/{id}/retry`      | Операция, не являющаяся CRUD над delivery            |

> [!warning]

> Не надо фанатично запрещать глаголы. В production есть команды: cancel, approve, retry, resend, archive, restore. Главное — не превращать весь API в `/doX` и `/processY`.

---

### 3. HTTP semantics

HTTP method — это часть контракта. Клиенты, proxies, caches, gateways, retries и observability-инструменты ожидают от методов определённой семантики.

| Method    | Семантика                                     | Safe |          Idempotent | Типичный ответ             | Senior-нюанс                                                |
| --------- | --------------------------------------------- | ---: | ------------------: | -------------------------- | ----------------------------------------------------------- |
| `GET`     | Прочитать representation                      |   Да |                  Да | `200`, `304`, `404`        | Не должен менять бизнес-состояние                           |
| `POST`    | Создать resource или выполнить command        |  Нет |    Нет по умолчанию | `201`, `202`, `200`, `409` | Для retries нужен idempotency key                           |
| `PUT`     | Полностью заменить resource по известному URI |  Нет |                  Да | `200`, `204`, `201`        | Клиент должен знать полное состояние ресурса                |
| `PATCH`   | Частично изменить resource                    |  Нет | Зависит от операции | `200`, `204`, `409`        | Нужна точная patch semantics: merge patch/json patch/custom |
| `DELETE`  | Удалить или пометить resource удалённым       |  Нет |                  Да | `204`, `202`, `404`        | Повторный delete не должен ломать retry-сценарий            |
| `HEAD`    | Метаданные как у GET без body                 |   Да |                  Да | `200`, `404`               | Полезен для existence/checks                                |
| `OPTIONS` | Узнать supported operations                   |   Да |                  Да | `204`, `200`               | Часто нужен для CORS/preflight                              |

Не путать:

- safe — метод не должен менять бизнес-состояние;

- idempotent — повтор того же запроса даёт тот же эффект;

- cacheable — response может быть кеширован по правилам HTTP/cache headers.

`POST` может быть идемпотентным на уровне бизнеса, если ты добавил `Idempotency-Key`. Но это не делает все `POST` автоматически идемпотентными.

---

### 4. Status codes

Status code должен помогать клиенту принять решение: retry, исправить request, показать ошибку пользователю, обновить credentials, остановиться.

| Code                        | Когда использовать                            | Частая ошибка                                            |
| --------------------------- | --------------------------------------------- | -------------------------------------------------------- |
| `200 OK`                    | Успешный GET/PUT/PATCH с body                 | Возвращать `200` на все ошибки с `success=false`         |
| `201 Created`               | Resource создан синхронно                     | Не ставить `Location` header для нового ресурса          |
| `202 Accepted`              | Работа принята асинхронно                     | Не дать endpoint для проверки статуса операции           |
| `204 No Content`            | Успешно, body не нужен                        | Вернуть body вместе с `204`                              |
| `304 Not Modified`          | Conditional GET, cache validation             | Использовать без ETag/Last-Modified semantics            |
| `400 Bad Request`           | Синтаксически/структурно неправильный request | Кидать на любую бизнес-ошибку                            |
| `401 Unauthorized`          | Нет/невалидна authentication                  | Путать с `403`                                           |
| `403 Forbidden`             | Auth есть, прав нет                           | Возвращать `404` без security-обоснования везде          |
| `404 Not Found`             | Resource не найден или скрыт                  | Использовать для disabled feature без объяснения         |
| `409 Conflict`              | Конфликт состояния/invariant/version          | Заменять на generic `400`                                |
| `412 Precondition Failed`   | Не прошёл `If-Match`/precondition             | Игнорировать optimistic locking headers                  |
| `422 Unprocessable Content` | Валидный JSON, но семантически неверные поля  | Использовать вместо всех validation ошибок без стандарта |
| `429 Too Many Requests`     | Rate limit exceeded                           | Не вернуть `Retry-After`/rate limit headers              |
| `500 Internal Server Error` | Непредвиденная ошибка сервера                 | Показывать stack trace/client-sensitive details          |
| `502 Bad Gateway`           | Downstream вернул плохой ответ                | Маскировать downstream failure как validation error      |
| `503 Service Unavailable`   | Сервис временно недоступен                    | Не указать retry guidance                                |
| `504 Gateway Timeout`       | Timeout от gateway/downstream                 | Ставить при client-side timeout без понимания слоя       |

> [!danger]

> `200 OK` с `{ "error": ... }` ломает retries, monitoring, API gateway policies, client SDKs и SLO. Ошибка должна быть ошибкой на transport/protocol level и понятной machine-readable body.

---

### 5. Error contract

В 2026 году нормальный default для HTTP JSON API — Problem Details (`application/problem+json`) по RFC 9457 или совместимый формат.

Минимальный error body:

```json

{

  "type": "https://api.example.com/problems/insufficient-balance",

  "title": "Insufficient balance",

  "status": 409,

  "detail": "Account balance is lower than requested amount",

  "instance": "/payments/req-7f3a",

  "errorCode": "PAYMENT_INSUFFICIENT_BALANCE",

  "traceId": "4f6d0b7c9f1a2"

}

```

| Поле         | Зачем                                  | Senior-нюанс                                |
| ------------ | -------------------------------------- | ------------------------------------------- |
| `type`       | Стабильный identifier класса ошибки    | Не должен быть уникальным на каждый request |
| `title`      | Короткое человекочитаемое описание     | Не парсить клиентом как код                 |
| `status`     | HTTP status в body                     | Должен совпадать с response status          |
| `detail`     | Детали конкретного случая              | Не класть secrets, SQL, stack trace         |
| `instance`   | Конкретный occurrence или request path | Удобно для support/debug                    |
| `errorCode`  | Внутренний стабильный machine code     | Полезно для client UI и localization        |
| `traceId`    | Корреляция с logs/traces               | Не заменяет нормальные traces               |
| `violations` | Ошибки validation по полям             | Нужен массив, если ошибок несколько         |

Spring пример через `ProblemDetail`:

```java

package demo.api;



import java.net.URI;

import java.util.List;

import org.springframework.http.HttpStatus;

import org.springframework.http.ProblemDetail;

import org.springframework.web.bind.MethodArgumentNotValidException;

import org.springframework.web.bind.annotation.ExceptionHandler;

import org.springframework.web.bind.annotation.RestControllerAdvice;



@RestControllerAdvice

class ApiExceptionHandler {

    @ExceptionHandler(InsufficientBalanceException.class)

    ProblemDetail insufficientBalance(InsufficientBalanceException ex) {

        ProblemDetail problem = ProblemDetail.forStatus(HttpStatus.CONFLICT);

        problem.setType(URI.create("https://api.example.com/problems/insufficient-balance"));

        problem.setTitle("Insufficient balance");

        problem.setDetail(ex.getMessage());

        problem.setProperty("errorCode", "PAYMENT_INSUFFICIENT_BALANCE");

        return problem;

    }



    @ExceptionHandler(MethodArgumentNotValidException.class)

    ProblemDetail validation(MethodArgumentNotValidException ex) {

        ProblemDetail problem = ProblemDetail.forStatus(HttpStatus.BAD_REQUEST);

        problem.setType(URI.create("https://api.example.com/problems/validation-failed"));

        problem.setTitle("Validation failed");

        List<String> fields = ex.getBindingResult().getFieldErrors().stream()

            .map(error -> error.getField() + ": " + error.getDefaultMessage())

            .toList();

        problem.setProperty("violations", fields);

        return problem;

    }

}



class InsufficientBalanceException extends RuntimeException {

    InsufficientBalanceException(String message) {

        super(message);

    }

}

```

---

### 6. Request/response schema

API DTO — это не entity. DTO фиксирует внешний контракт, entity фиксирует persistence model.

Плохо:

```java

package demo.api.bad;



import jakarta.persistence.Entity;

import jakarta.persistence.Id;



@Entity

class UserEntity {

    @Id

    public Long id;

    public String email;

    public String passwordHash;

    public boolean deleted;

}

```

Хорошо:

```java

package demo.api.good;



import jakarta.validation.constraints.Email;

import jakarta.validation.constraints.NotBlank;

import jakarta.validation.constraints.Size;



public record CreateUserRequest(

    @Email String email,

    @NotBlank @Size(min = 2, max = 80) String displayName

) {

}



public record UserResponse(

    String id,

    String email,

    String displayName,

    String status

) {

}

```

| Правило                                | Почему                                                          |
| -------------------------------------- | --------------------------------------------------------------- |
| DTO отдельно от entity                 | Не протекают `passwordHash`, internal flags, lazy relations     |
| Nullable явно документируется          | Клиенты должны знать difference между absent/null/empty         |
| Enum нельзя расширять без стратегии    | Старые клиенты могут упасть на новом enum value                 |
| Money не `double`                      | Нужны decimal + currency                                        |
| Date/time в ISO-8601 с timezone/offset | Иначе timezone bugs гарантированы                               |
| IDs как string на API boundary         | Не привязывать клиентов к `long`, UUID, snowflake, composite id |

| Поля не переименовывать без совместимости | Rename = remove old + add new, значит breaking change |

> [!info]

> В OpenAPI добавляй примеры request/response. Пример часто ловит проблемы быстрее, чем длинное описание: nullable, формат даты, error body, pagination metadata, enum values.

---

### 7. Pagination, filtering, sorting

Пагинация — это не UI-деталь, а production-контракт. Неправильная пагинация ломает DB, создаёт duplicates/missing rows и делает API нестабильным под concurrent writes.

| Подход            | Пример                         | Плюсы                         | Минусы                                             | Когда брать                    |
| ----------------- | ------------------------------ | ----------------------------- | -------------------------------------------------- | ------------------------------ |
| Offset pagination | `?limit=50&offset=1000`        | Просто, удобно для UI страниц | Медленно на больших offset, нестабильно при writes | Малые справочники, admin UI    |
| Page number       | `?page=3&size=50`              | Понятно пользователю          | Та же проблема, что offset                         | UI без строгой consistency     |
| Cursor pagination | `?limit=50&cursor=eyJpZCI6...` | Стабильнее и быстрее          | Нельзя прыгать на произвольную страницу            | Feed, events, orders, highload |
| Keyset pagination | `?afterId=123&limit=50`        | Быстро по индексу             | Нужно стабильное ordering                          | Backend-to-backend scans       |
| Time window       | `?from=...&to=...`             | Хорошо для event/time-series  | Нужно думать про inclusive/exclusive bounds        | Audit logs, analytics, exports |

Cursor response:

```json

{

  "items": [

    { "id": "ord_123", "status": "PAID" }

  ],

  "nextCursor": "eyJjcmVhdGVkQXQiOiIyMDI2LTA3LTAzVDEyOjAwOjAwWiIsImlkIjoib3JkXzEyMyJ9",

  "hasMore": true

}

```

Senior-правила:

- ordering должен быть deterministic;

- сортировка должна включать tie-breaker, обычно `createdAt, id`;

- cursor должен быть opaque для клиента;

- filter/sort должны соответствовать индексам;

- max `limit` должен быть ограничен;

- нельзя отдавать unbounded collections;

- для export лучше async job, а не один огромный HTTP response.

---

### 8. Idempotency

Retry — нормальное поведение распределённой системы. Клиент может не знать, создался ли платёж, если timeout произошёл после commit, но до response.

Для unsafe operations нужен idempotency key:

```http

POST /payments

Idempotency-Key: 84690ec6-1a7e-4aa5-9c9e-82a4f8b7f1c2

Content-Type: application/json



{

  "accountId": "acc_1",

  "amount": "100.00",

  "currency": "EUR"

}

```

Сервер хранит fingerprint request + result:

| Ситуация                            | Что вернуть                                                                  |
| ----------------------------------- | ---------------------------------------------------------------------------- |
| Первый request с key                | Выполнить операцию, сохранить result                                         |
| Повтор с тем же key и тем же body   | Вернуть тот же result/status                                                 |
| Повтор с тем же key, но другим body | `409 Conflict` или `422` по принятому стандарту                              |
| Key истёк                           | Выполнить как новый request или вернуть ошибку — должно быть документировано |
| Операция ещё выполняется            | `202 Accepted` или `409`/`425` по выбранной политике                         |

Java sketch:

```java

package demo.api.idempotency;



import java.time.Instant;

import java.util.Optional;



public final class IdempotencyService {

    private final IdempotencyRepository repository;



    public IdempotencyService(IdempotencyRepository repository) {

        this.repository = repository;

    }



    public StoredResult execute(String key, String requestHash, Operation operation) {

        Optional<StoredResult> existing = repository.find(key);

        if (existing.isPresent()) {

            StoredResult result = existing.get();

            if (!result.requestHash().equals(requestHash)) {

                throw new IllegalStateException("Idempotency key reused with different payload");

            }

            return result;

        }

        StoredResult result = operation.run();

        repository.save(key, requestHash, result, Instant.now());

        return result;

    }

}



interface Operation {

    StoredResult run();

}



interface IdempotencyRepository {

    Optional<StoredResult> find(String key);

    void save(String key, String requestHash, StoredResult result, Instant createdAt);

}



record StoredResult(String requestHash, int status, String body) {

}

```

> [!warning]

> Idempotency key должен быть привязан к tenant/user/client и operation scope. Один глобальный namespace ключей создаёт security и collision risks.

---

### 9. Optimistic concurrency

Если два клиента редактируют один resource, последний write не должен молча перетереть первый.

HTTP-native способ — `ETag` + `If-Match`:

```http

GET /orders/123



HTTP/1.1 200 OK

ETag: "v7"



{ "id": "123", "status": "DRAFT" }

```

```http

PATCH /orders/123

If-Match: "v7"



{ "status": "SUBMITTED" }

```

Если версия уже другая:

```http

HTTP/1.1 412 Precondition Failed

Content-Type: application/problem+json

```

| Механизм              | Когда подходит                   | Ошибка                                          |
| --------------------- | -------------------------------- | ----------------------------------------------- |
| `ETag`/`If-Match`     | REST-like resources              | Игнорировать precondition и терять updates      |
| `version` поле в body | Внутренние APIs, простые клиенты | Смешать бизнес-версию и техническую row version |
| DB optimistic locking | JPA/Hibernate entity version     | Не пробросить conflict на API как `409`/`412`   |

| Pessimistic locking | Короткие критические секции | Держать lock через remote calls |

---

### 10. Versioning and compatibility

Лучший versioning — тот, который не нужен на каждое изменение, потому что контракт спроектирован совместимо.

| Изменение                        | Совместимость        | Комментарий                                       |
| -------------------------------- | -------------------- | ------------------------------------------------- |
| Добавить optional response field | Обычно compatible    | Старые клиенты должны игнорировать unknown fields |
| Добавить optional request field  | Compatible           | Сервер должен работать без него                   |
| Добавить required request field  | Breaking             | Старые клиенты не смогут вызвать API              |
| Удалить response field           | Breaking             | Даже если «никто не должен был использовать»      |
| Переименовать field              | Breaking             | Это remove old + add new                          |
| Изменить тип field               | Breaking             | `number` → `string` ломает clients                |
| Добавить enum value              | Potentially breaking | Многие клиенты используют exhaustive switch       |
| Изменить статус-код              | Potentially breaking | Клиенты могут ветвиться по status                 |
| Сузить validation                | Potentially breaking | Старые валидные requests станут невалидными       |
| Расширить validation             | Usually compatible   | Но может нарушить бизнес-инварианты               |

Versioning options:

| Способ            | Пример                                    | Плюсы                             | Минусы                               |
| ----------------- | ----------------------------------------- | --------------------------------- | ------------------------------------ |
| URI version       | `/v1/orders`                              | Просто, понятно, gateway-friendly | Версия всего API, много дублирования |
| Header version    | `Accept: application/vnd.company.v2+json` | Чище URI                          | Сложнее debug/browser/caching        |
| Query version     | `?api-version=2`                          | Просто для клиентов               | Легко превратить в хаос              |
| Capability-based  | Optional fields/features                  | Меньше версий                     | Нужна discipline и contract tests    |
| Separate endpoint | `/orders-search`                          | Хорошо для новых use cases        | Может расплодить endpoints           |

> [!tip]

> Для больших enterprise/public API часто нужен явный major version. Для internal APIs лучше держать backward compatibility + deprecation window + consumer-driven contracts, а major version делать как исключение.

---

### 11. OpenAPI as contract

OpenAPI — не «Swagger UI для красоты». Это machine-readable contract, из которого можно делать docs, client SDKs, server stubs, contract tests, API linting, mock servers, diff checks и governance.

Минимальный lifecycle:

```mermaid

flowchart LR

  D[Design API contract] --> O[OpenAPI spec]

  O --> R[Review lint examples]

  R --> S[Server implementation]

  R --> C[Generated clients]

  O --> T[Contract tests]

  S --> T

  T --> G[CI gate]

  G --> P[Publish docs SDK changelog]

```

Contract-first подходит, когда:

- API потребляют несколько команд;

- есть mobile/frontend/external clients;

- нужен SDK generation;

- важен governance;

- контракт обсуждается до реализации;

- breaking changes должны ловиться в CI.

Code-first подходит, когда:

- API внутренний и короткоживущий;

- команда маленькая;

- скорость важнее formal governance;

- OpenAPI всё равно генерируется и проверяется diff/lint.

> [!danger]

> Самая частая проблема: OpenAPI генерируется из кода, но не проверяется на backward compatibility. В итоге спецификация есть, но contract governance нет.

---

### 12. Security by design

API security — это не только `@PreAuthorize`. Нужно проектировать access model в контракте.

| Тема                  | Что решить в API design                                                     |
| --------------------- | --------------------------------------------------------------------------- |
| Authentication        | Кто вызывает API: user, service, job, external partner                      |
| Authorization         | Какие scopes/roles/claims нужны на operation/resource                       |
| Object-level auth     | Может ли user читать именно этот `orderId`, а не просто иметь `orders:read` |
| Tenant isolation      | Где tenant id: token, path, header, DB policy                               |
| PII minimization      | Какие поля нельзя отдавать без необходимости                                |
| Rate limits           | По user/client/token/IP/tenant/operation                                    |
| Audit                 | Какие commands должны оставлять audit trail                                 |
| Input validation      | Size limits, patterns, enum, JSON depth, file size                          |
| Error leakage         | Не раскрывать existence sensitive resources                                 |
| Idempotency namespace | Ключи scoped by client/user/tenant                                          |

Пример object-level auth:

```java

package demo.api.security;



import org.springframework.security.access.prepost.PreAuthorize;

import org.springframework.web.bind.annotation.GetMapping;

import org.springframework.web.bind.annotation.PathVariable;

import org.springframework.web.bind.annotation.RestController;



@RestController

class OrderController {

    private final OrderService service;



    OrderController(OrderService service) {

        this.service = service;

    }



    @GetMapping("/orders/{orderId}")

    @PreAuthorize("@orderAccess.canRead(authentication, #orderId)")

    OrderResponse get(@PathVariable String orderId) {

        return service.get(orderId);

    }

}



interface OrderService {

    OrderResponse get(String orderId);

}



record OrderResponse(String id, String status) {

}

```

Связанные темы: [[06_Spring_Enterprise/Spring Security JWT OAuth2 OIDC|Spring Security JWT OAuth2 OIDC]], [[06_Spring_Enterprise/Spring Testing Strategy|Spring Testing Strategy]], [[08_Integration_Kafka_Redis/Circuit Breaker Retry Timeout Backoff|Circuit Breaker Retry Timeout Backoff]].

---

### 13. API Gateway and backend reality

API contract проходит не только через твой controller. Между клиентом и service обычно есть CDN, WAF, API Gateway, load balancer, ingress, service mesh, proxies, observability agents.

| Слой                | Что может изменить                                    |
| ------------------- | ----------------------------------------------------- |
| CDN                 | Caching, compression, headers, TLS termination        |
| WAF                 | Block requests по rules, body size limits             |
| API Gateway         | Auth, rate limit, routing, request/response transform |
| Load balancer       | Timeouts, retries, connection reuse                   |
| Service mesh        | mTLS, retries, circuit breaking, tracing headers      |
| Spring app          | Validation, business logic, error mapping             |
| Downstream services | Partial failures, latency, inconsistent errors        |

Senior-вопрос: «Где именно выставляется timeout, retry, max body size, correlation id, auth policy и error mapping?» Если ответ «в Spring Controller», это обычно неполная картина.

---

### 14. Observability contract

API должен быть наблюдаемым как продукт.

Минимум:

- request id / trace id;

- structured logs без PII;

- RED metrics: rate, errors, duration;

- latency percentiles per endpoint/status/client;

- 4xx/5xx breakdown;

- idempotency hit/miss/conflict;

- rate limit metrics;

- contract violation metrics;

- business outcome metrics;

- dashboards per consumer/tenant.

Headers:

```http

X-Request-Id: 7b308e0f-8c5e-4e1d-9217-61c4f626731e

traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-00

```

> [!info]

> На production incident API без consumer-aware metrics превращается в гадание: «у всех плохо или только у iOS v6.2?», «ошибка у одного партнёра или у всех?», «сломали контракт или downstream?».

---

### 15. AI/agent-ready API в 2026

Для AI agents и workflow automation API должен быть не только человечески понятным, но и machine-readable.

Что становится важнее:

| Требование                 | Почему                                                                        |
| -------------------------- | ----------------------------------------------------------------------------- |
| Качественный OpenAPI       | Agents/tools должны понимать operations, schemas, examples                    |
| Узкие операции             | Агенту проще безопасно вызвать `cancelOrder`, чем универсальный `updateOrder` |
| Явные side effects         | Tool-calling должен знать, что операция создаёт платёж или отменяет заказ     |
| Idempotency                | Agents могут повторять вызовы после timeout                                   |
| Dry-run/validate endpoints | Можно проверить command до выполнения                                         |
| Stable error codes         | Agent может выбрать recovery path                                             |
| Rate limits в docs         | Orchestrator должен планировать calls                                         |
| Strong auth scopes         | Нельзя давать агенту лишние capabilities                                      |

Пример command с dry-run:

```http

POST /orders/ord_123/cancellation:validate

POST /orders/ord_123/cancellation

```

Это RPC-like naming, но оно честно показывает command semantics. Для agent/tool API иногда это лучше, чем притворяться CRUD-ресурсом.

---

## Senior answer (30-60 секунд на собесе)

API Design — это проектирование стабильного machine-readable контракта между consumer и provider: resource model, operations, schemas, HTTP semantics, errors, pagination, idempotency, versioning, security, observability и compatibility policy.

В production это нужно, чтобы клиенты могли безопасно интегрироваться, retry-ить, обновляться независимо от сервера и не ломаться от каждого изменения backend-кода.

Под капотом хороший HTTP API опирается на корректную семантику методов/status codes, отдельные DTO-контракты, OpenAPI как source of truth или хотя бы CI-артефакт, Problem Details для ошибок, contract tests и backward compatibility checks.

Ломается на «entity наружу», generic `200 OK`, нестабильной пагинации, плохих ошибках, неидемпотентных retries, breaking changes без deprecation, auth только на endpoint-level и отсутствии contract governance.

Trade-off: строгий контракт и governance замедляют первый endpoint, но резко снижают стоимость поддержки и интеграций. Не стоит over-engineer короткоживущий internal API, но любой API с несколькими consumers нужно проектировать как продукт.

---

## Production case

Симптом: после релиза нового поля `status` в order API часть мобильных клиентов начала падать на экране заказов. Backend metrics показывали `200 OK`, ошибок почти не было. В Crashlytics у старых Android-клиентов появились `IllegalArgumentException: No enum constant OrderStatus.REFUNDED`.

Что изменили:

```json

{

  "id": "ord_123",

  "status": "REFUNDED"

}

```

До этого клиенты знали только:

```text

CREATED, PAID, CANCELLED

```

Гипотезы:

1. Сломалась сериализация.

2. Старый клиент не обновился.

3. Backend нарушил backward compatibility.

4. API Gateway кеширует старые схемы.

5. OpenAPI не совпал с реальным response.

Как проверяли:

- подняли старую версию mobile client на тестовом стенде;

- прогнали snapshot JSON response из production;

- посмотрели OpenAPI diff;

- проверили, были ли consumer-driven contract tests;

- проверили changelog/deprecation policy;

- посмотрели traffic по user-agent/app-version.

Root cause: команда считала добавление enum value backward-compatible, потому что поле уже существовало. Для JSON schema это может выглядеть как расширение, но для strongly typed clients exhaustive enum parsing часто ломается. Старые клиенты не умели обрабатывать unknown enum.

Фикс:

1. Срочно вернули mapping `REFUNDED` → `CANCELLED` для старых app versions.

2. Добавили `statusCategory` как более стабильное поле для UI.

3. В OpenAPI зафиксировали правило: enum в public/mobile API считается compatibility-sensitive.

4. В client SDK добавили `UNKNOWN` fallback.

5. В CI добавили OpenAPI diff check и consumer contract test на старые версии clients.

6. В API review checklist добавили вопрос: «Что будет, если старый клиент увидит новое enum value?».

Правильный response для будущего:

```json

{

  "id": "ord_123",

  "status": "REFUNDED",

  "statusCategory": "CLOSED",

  "statusDisplayName": "Refunded"

}

```

Предотвращение повторов:

- API compatibility matrix;

- schema diff в pull request;

- generated client tests;

- version-aware response transformations для mobile;

- deprecation window;

- dashboard ошибок по client version;

- rule: public enums либо extensible с fallback, либо versioned.

---

## Что упускают на Middle, но обязаны знать на Senior

1. Enum evolution может быть breaking change.

Middle часто говорит: «Добавить enum value — это backward compatible». Senior уточняет: для Java/Kotlin/Swift/TypeScript clients с exhaustive mapping это может быть runtime crash. Нужен `UNKNOWN`, category field или versioning policy.

2. `POST` + retry без idempotency key создаёт дубликаты.

Timeout не означает failure. Сервер мог commit-нуть операцию и не успеть вернуть response. Для payments/orders/bookings нужен idempotency contract.

3. Pagination должна быть стабильной при concurrent writes.

Offset pagination может пропускать/дублировать элементы, если данные меняются между запросами. Для feed/events/orders часто нужен cursor/keyset.

4. Error format — часть API contract, а не оформление.

Если клиент не может программно отличить validation error, conflict, rate limit, auth failure и downstream unavailable, он не может построить recovery logic.

5. DTO не должен раскрывать persistence model.

Entity наружу создаёт security leaks, lazy loading bugs, serialization cycles, accidental breaking changes и coupling с DB schema.

6. `PATCH` требует точной семантики.

`PATCH` может означать JSON Merge Patch, JSON Patch или custom partial update. Если это не описать, `null`, absent field и empty value будут трактоваться разными клиентами по-разному.

7. API governance должен быть автоматизирован.

Style guide в Confluence не работает без linting, OpenAPI diff, contract tests и review checklist. Senior отвечает не «надо писать аккуратно», а «как система не даст сломать контракт».

8. Security должна быть resource-aware.

Scope `orders:read` не отвечает на вопрос, может ли user читать именно этот `orderId`. Нужны object-level authorization и tenant isolation.

9. HTTP status code влияет на инфраструктуру.

Gateways, metrics, clients, retries и alerts смотрят на status codes. `200 OK` с ошибкой внутри body ломает операционную семантику.

10. API должен быть удобен не только людям, но и tooling.

OpenAPI, examples, stable error codes и explicit side effects важны для generated clients, contract tests, API gateways и AI agents.

---

## Типичные ошибки и антипаттерны

### 1. Entity наружу

Плохо:

```java

package demo.api.bad;



import org.springframework.web.bind.annotation.GetMapping;

import org.springframework.web.bind.annotation.PathVariable;

import org.springframework.web.bind.annotation.RestController;



@RestController

class BadUserController {

    private final UserRepository repository;



    BadUserController(UserRepository repository) {

        this.repository = repository;

    }



    @GetMapping("/users/{id}")

    UserEntity get(@PathVariable Long id) {

        return repository.findById(id).orElseThrow();

    }

}



interface UserRepository {

    java.util.Optional<UserEntity> findById(Long id);

}



class UserEntity {

    public Long id;

    public String email;

    public String passwordHash;

}

```

Почему ломается: API начинает зависеть от JPA entity, lazy relations, internal fields, naming, serialization annotations и DB schema. Любая миграция может стать API breaking change.

Лучше:

```java

package demo.api.good;



import org.springframework.web.bind.annotation.GetMapping;

import org.springframework.web.bind.annotation.PathVariable;

import org.springframework.web.bind.annotation.RestController;



@RestController

class UserController {

    private final UserService service;



    UserController(UserService service) {

        this.service = service;

    }



    @GetMapping("/users/{id}")

    UserResponse get(@PathVariable String id) {

        return service.get(id);

    }

}



interface UserService {

    UserResponse get(String id);

}



record UserResponse(String id, String email, String displayName) {

}

```

---

### 2. Все ошибки через `200 OK`

Плохо:

```json

{

  "success": false,

  "message": "Not enough balance"

}

```

Почему ломается: monitoring видит success, gateway не применяет retry/rate policies, clients не понимают класс ошибки, SLO и alerting становятся мусором.

Лучше:

```http

HTTP/1.1 409 Conflict

Content-Type: application/problem+json

```

```json

{

  "type": "https://api.example.com/problems/insufficient-balance",

  "title": "Insufficient balance",

  "status": 409,

  "errorCode": "PAYMENT_INSUFFICIENT_BALANCE"

}

```

---

### 3. Неограниченный list endpoint

Плохо:

```java

package demo.api.bad;



import java.util.List;

import org.springframework.web.bind.annotation.GetMapping;

import org.springframework.web.bind.annotation.RestController;



@RestController

class BadOrderController {

    private final OrderRepository repository;



    BadOrderController(OrderRepository repository) {

        this.repository = repository;

    }



    @GetMapping("/orders")

    List<OrderResponse> all() {

        return repository.findAll();

    }

}



interface OrderRepository {

    List<OrderResponse> findAll();

}



record OrderResponse(String id) {

}

```

Почему ломается: сначала 100 orders, потом 10 million. Endpoint съедает DB, heap, network, gateway timeout и client memory.

Лучше: обязательный `limit`, max page size, cursor/keyset и индексы под query shape.

---

### 4. Partial update без semantics

Плохо:

```http

PATCH /users/42



{

  "phone": null

}

```

Неясно: `null` означает очистить phone или поле случайно отсутствует? А если поле не передано, его надо оставить или поставить default?

Лучше документировать одно из:

| Подход           | Content-Type                   | Semantics                      |
| ---------------- | ------------------------------ | ------------------------------ |
| JSON Merge Patch | `application/merge-patch+json` | `null` обычно означает remove  |
| JSON Patch       | `application/json-patch+json`  | Operations: add/remove/replace |
| Custom PATCH DTO | `application/json`             | Явно описать absent/null/value |
| Command endpoint | `POST /users/42/phone-change`  | Если это бизнес-команда        |

---

### 5. Idempotency key без request fingerprint

Плохо: сервер видит тот же `Idempotency-Key` и всегда возвращает старый response, даже если body другой.

Почему ломается: клиентский bug или malicious client может получить результат чужой/другой операции.

Правильно: хранить hash normalized request body + scope: tenant, client id, operation, key.

---

### 6. Deep nesting

Плохо:

```http

GET /companies/1/departments/2/teams/3/users/4/orders/5/payments/6

```

Почему ломается: URL начинает кодировать внутреннюю ownership-иерархию, которую трудно менять. Authorization и routing усложняются.

Лучше:

```http

GET /payments/6

GET /orders/5/payments

```

А контекст company/tenant брать из token/header/path только там, где он реально часть contract.

---

### 7. Breaking change без deprecation

Плохо:

```json

{ "fullName": "Max V." }

```

Стало:

```json

{ "displayName": "Max V." }

```

Для сервера это rename, для клиента это remove old field. Правильная миграция:

1. Добавить `displayName`, оставить `fullName`.

2. Документировать deprecation.

3. Измерить usage старого поля, если возможно.

4. Подождать deprecation window.

5. Удалить только в major version или после подтверждения consumers.

---

### 8. Смешивание transport retry и business retry

Плохо: API Gateway retry-ит `POST /payments` после timeout без idempotency.

Почему ломается: можно создать два платежа. Retry policy должна учитывать method, idempotency, timeout layer и business operation.

Связанная тема: [[08_Integration_Kafka_Redis/Circuit Breaker Retry Timeout Backoff|Circuit Breaker Retry Timeout Backoff]].

---

## Практика руками

1. API review на плохом CRUD.

Возьми контроллер с endpoints `/getAllUsers`, `/createUser`, `/updateUser`. Переделай в resource-oriented API: paths, methods, status codes, DTOs, Problem Details, pagination. Проверяемый результат: OpenAPI spec + review checklist.

2. OpenAPI diff gate.

Создай `openapi-v1.yaml`, затем измени тип поля, удали поле, добавь optional field. Прогони openapi-diff или аналог в CI. Проверяемый результат: breaking changes падают, compatible changes проходят.

3. Idempotency для `POST /payments`.

Реализуй таблицу `idempotency_keys` с unique key `(tenant_id, operation, idempotency_key)`, request hash и stored response. Проверяемый результат: повтор request возвращает тот же response, другой body с тем же key даёт conflict.

4. Cursor pagination.

Сделай endpoint `GET /orders?limit=50&cursor=...` с ordering `(created_at desc, id desc)`. Добавь concurrent inserts между страницами. Проверяемый результат: нет duplicates/missing rows в последовательном проходе.

5. Problem Details.

Сделай global exception handler через `ProblemDetail`: validation error, not found, conflict, rate limit. Проверяемый результат: единый `application/problem+json`, стабильные `errorCode`, `traceId` в response.

6. Consumer-driven contract test.

Опиши ожидания клиента через Pact или Spring Cloud Contract. Измени provider response breaking-образом. Проверяемый результат: provider build падает до деплоя.

7. API security review.

Для `GET /orders/{id}` добавь object-level authorization и тест: user A не может читать order user B. Проверяемый результат: `403` или security-masked `404` по принятой policy.

8. Rate limit contract.

Настрой gateway/app-level rate limit для одного endpoint. Добавь headers `Retry-After` и rate limit metadata. Проверяемый результат: клиент может программно понять, когда повторить request.

---

## Interview questions

1. Что такое хороший API contract?

2. Чем REST-like HTTP API отличается от RPC over HTTP?

3. Когда endpoint с глаголом в URL допустим?

4. Почему нельзя возвращать `200 OK` на бизнес-ошибку?

5. Чем `400`, `409`, `412` и `422` отличаются на практике?

6. Как проектировать error response для machine-readable клиентов?

7. Почему DTO должен быть отдельным от JPA entity?

8. Как выбрать между offset и cursor pagination?

9. Зачем нужен idempotency key для `POST`?

10. Какие API changes являются breaking?

### 50 follow-up questions

1. Почему `GET` не должен создавать audit event как бизнес-сайд-эффект?

2. Можно ли делать `DELETE` не физическим удалением, а soft delete?

3. Что должен вернуть повторный `DELETE` уже удалённого ресурса?

4. Когда `POST /orders/{id}/cancel` лучше, чем `PATCH /orders/{id}`?

5. Чем `PUT` отличается от `PATCH` с точки зрения клиента?

6. Почему `PATCH` без описанной patch semantics опасен?

7. Когда использовать JSON Patch, а когда JSON Merge Patch?

8. Как отличить validation error от business rule conflict?

9. Почему `404` иногда используют вместо `403`?

10. Как не раскрыть existence sensitive resource через errors?

11. Почему добавление enum value может быть breaking change?

12. Как сделать enum extensible для mobile clients?

13. Почему старые clients должны игнорировать unknown fields?

14. Почему server не должен игнорировать unknown request fields всегда?

15. Как выбрать URI versioning vs header versioning?

16. Почему query parameter versioning часто превращается в хаос?

17. Какой deprecation window выбрать для mobile API?

18. Как измерить, использует ли кто-то старое поле?

19. Чем contract-first отличается от code-first в реальном CI?

20. Почему Swagger UI не равен API governance?

21. Какие checks должен делать OpenAPI linter?

22. Как ловить breaking changes в pull request?

23. Что такое consumer-driven contract testing?

24. Почему provider contract test не заменяет consumer contract?

25. Как проектировать pagination при сортировке по неуникальному полю?

26. Почему cursor должен быть opaque?

27. Какие поля включить в cursor?

28. Почему offset pagination медленная на больших таблицах?

29. Как API design влияет на DB indexes?

30. Почему нельзя отдавать `List` без max limit?

31. Как проектировать async operation через `202 Accepted`?

32. Что вернуть клиенту после `202 Accepted`?

33. Как проектировать endpoint статуса async job?

34. Когда лучше webhook, а не polling?

35. Как проектировать retry-safe webhook delivery?

36. Что такое idempotency key scope?

37. Как хранить response для idempotency?

38. Что делать, если request с idempotency key ещё in progress?

39. Почему idempotency key TTL должен быть документирован?

40. Как связать idempotency с database transaction?

41. Как проектировать API для partial failure bulk operation?

42. Что лучше для bulk: один `207 Multi-Status`, job или per-item result?

43. Как не допустить PII leakage в logs и errors?

44. Как API scopes должны отражать operations?

45. Почему object-level authorization нельзя заменить role check?

46. Как проектировать tenant isolation в URL/token/header?

47. Какие headers нужны для tracing и support?

48. Какие API metrics нужны на dashboard?

49. Как AI-agent меняет требования к API contract?

50. Когда лучше отказаться от REST и взять gRPC/events/GraphQL?

---

## Шпаргалка на 30 секунд

- API = contract, а не controller method.

- Сначала consumer/use case/invariants, потом URL и HTTP method.

- DTO наружу, entity внутрь.

- Ошибки через HTTP status + Problem Details, не `200 success=false`.

- Для unsafe retries нужен `Idempotency-Key`.

- Pagination обязана быть bounded и stable; highload чаще cursor/keyset.

- Breaking changes ловить через OpenAPI diff + contract tests.

- Security должна быть object-level и tenant-aware.

---

## Что почитать дальше

1. [RFC 9110 — HTTP Semantics](https://datatracker.ietf.org/doc/html/rfc9110) — база по методам, status codes, representation, caching semantics; читать как первоисточник HTTP.

2. [RFC 9457 — Problem Details for HTTP APIs](https://datatracker.ietf.org/doc/html/rfc9457) — стандартный error format для machine-readable ошибок; замена старого RFC 7807.

3. [OpenAPI Specification 3.1](https://spec.openapis.org/oas/v3.1.0.html) — официальный стандарт описания HTTP APIs; нужен для contract-first, docs, client generation, linting.

4. [Zalando RESTful API Guidelines](https://opensource.zalando.com/restful-api-guidelines/) — один из самых сильных публичных enterprise style guides; полезен для API governance и consistency.

5. [Microsoft REST API Guidelines](https://github.com/microsoft/api-guidelines) — практичный набор правил для enterprise/public APIs: naming, versioning, errors, collections.

6. [Google API Design Guide](https://docs.cloud.google.com/apis/design) и [Google AIP Resource-oriented design](https://google.aip.dev/121) — хорошо объясняют resource-oriented design и long-term API consistency.

7. [Azure Architecture Center — REST API design best practices](https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design) — хороший production-oriented обзор: resources, methods, versioning, async operations.

8. [API Design Patterns — JJ Geewax](https://www.manning.com/books/api-design-patterns) — книга про стабильные и масштабируемые API patterns; особенно полезна для edge cases, long-running operations и compatibility.

9. [Habr: REST API Best Practices](https://habr.com/ru/articles/351890/) — русскоязычный обзор базовых best practices; не первоисточник, но полезен для быстрого повторения.

10. [Habr: Рекомендации по REST API — Java и Spring](https://habr.com/ru/articles/483374/) — русскоязычный материал с Java/Spring примерами и consumer-first/contract-first идеей.

11. [Habr: Design-First в действии: API на Spring с OpenAPI Generator](https://habr.com/ru/companies/otus/articles/1008384/) — свежий русскоязычный материал про OpenAPI Generator и design-first подход в Spring.

12. [YouTube: Урок 35. Spring REST. Как проектировать REST API?](https://www.youtube.com/watch?v=-0oBms5c0NY) — русскоязычный видео-разбор базового REST API design; полезен как быстрый refresh.

13. [YouTube: Top 10 Spring Boot REST API Best Practices](https://www.youtube.com/watch?v=EgQJRB9Vs3Y) — англоязычный практический обзор Spring Boot REST API practices; смотреть как checklist, не как стандарт.

---

## Недостающие смежные темы

- OpenAPI Contract Testing — отдельная заметка нужна для diff checks, generated clients, Pact/Spring Cloud Contract и API governance в CI.

- API Gateway Patterns — auth, rate limiting, routing, transformation, retries, WAF и ownership часто живут не в Spring app.

- Rate Limiting and Quotas — отдельная тема для token bucket, leaky bucket, per-tenant quotas, `429`, `Retry-After`.

- REST vs gRPC vs GraphQL — нужен отдельный comparison для system design interviews.

- Pagination Strategies — offset/keyset/cursor/time-window заслуживают отдельной hands-on заметки с SQL indexes.

- API Security Design — object-level authorization, tenant isolation, scopes, PII, audit и threat modeling глубже, чем общая Spring Security заметка.

- Problem Details and Error Taxonomy — error catalog, localization, recovery actions, trace id и client behavior можно вынести отдельно.

- Backward Compatibility and API Versioning — deprecation windows, mobile clients, enum evolution, schema diff, changelog.
