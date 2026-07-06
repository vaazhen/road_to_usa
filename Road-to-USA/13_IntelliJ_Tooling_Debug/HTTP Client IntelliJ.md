---
type: skill
area: Tooling
level: senior
status: weak
current_score: 2
target_score: 4
priority: P1
review: 2026-07-03
tags:
  - senior
  - java-backend
  - tooling
related:
---

  - "[[13_IntelliJ_Tooling_Debug/IntelliJ Debugging Master Map|IntelliJ IDEA Master Map]]"

  - "Spring MVC Request Lifecycle"

  - "[[06_Spring_Enterprise/Spring Security JWT OAuth2 OIDC|Spring Security JWT OAuth2 OIDC]]"

  - "OpenAPI Swagger"

  - "REST API Design"

  - "gRPC"

  - "WebSocket SSE"

  - "API Testing"

  - "[[06_Spring_Enterprise/Testcontainers|Testcontainers]]"

  - "[[12_Observability_Production/Structured Logging|Structured Logging]]"

  - "[[12_Observability_Production/Correlation ID Trace ID|Correlation ID Trace ID]]"

  - "[[12_Observability_Production/Production Debugging Master Map|Production Debugging Master Map]]"

---

# HTTP Client IntelliJ

## TL;DR

HTTP Client в IntelliJ IDEA позволяет хранить и выполнять HTTP, GraphQL, WebSocket и часть gRPC-запросов прямо в `.http`/`.rest` файлах проекта. Это не просто замена Postman: `.http` файл можно version-control-ить рядом с backend-кодом, использовать как executable API documentation, связывать запросы через variables, подписывать pre-request scripts, проверять responses JavaScript-assertions и запускать через HTTP Client CLI в CI.

Базовый запрос:

```http

GET http://localhost:8080/api/orders/ORD-918

Accept: application/json

```

Несколько запросов разделяются:

```http

###

```

Production-grade workflow:

```text

Spring controller или OpenAPI endpoint

→ Generate Request in HTTP Client

→ вынести host и публичные настройки в http-client.env.json

→ секреты поместить в http-client.private.env.json

→ выполнить login

→ сохранить token через response handler

→ выполнить business request

→ проверить status, headers и JSON body

→ запустить тот же .http file через CLI в CI

```

Ключевые правила:

- `.http` — versioned API artifact, а не персональный scratch dump.

- Secrets нельзя коммитить в `.http` или public environment file.

- `http-client.private.env.json` нужно игнорировать в Git.

- Global variables живут только в текущей IDE session и не заменяют environment storage.

- Cookie jar сохраняет cookies между запросами и может сделать тест недетерминированным.

- Response handler — JavaScript, выполняемый после реального запроса.

- Pre-request script тоже выполняет код и может читать environment, запускать crypto и даже external commands.

- `HTTP Client CLI` подходит для CI, но его возможности не полностью совпадают с IDE.

- На 2026 год CLI не поддерживает OAuth 2.0 configuration и SSL configuration HTTP Client.

- `EXAMPLES` и dynamic variables полезны для генерации данных, но random tests должны сохранять generated IDs для воспроизводимости.

---

## Mental model

Представь `.http` файл как исполняемую техническую документацию.

Обычная документация говорит:

> Отправьте POST `/api/orders` с JSON body и Bearer token.

HTTP Client хранит точный выполняемый сценарий:

```http

### Create order

POST {{baseUrl}}/api/orders

Authorization: Bearer {{accessToken}}

Content-Type: application/json

X-Correlation-ID: {{$uuid}}



{

  "customerId": "CUS-42",

  "items": [

    {

      "productId": "SKU-7",

      "quantity": 2

    }

  ]

}

```

Response handler превращает описание в тест:

```http

> {%

  client.test("Order created", function () {

    client.assert(response.status === 201, "Expected HTTP 201");

    client.assert(response.body.id != null, "Order ID is missing");

  });



  client.global.set("orderId", response.body.id);

%}

```

Следующий запрос использует результат:

```http

### Read created order

GET {{baseUrl}}/api/orders/{{orderId}}

Authorization: Bearer {{accessToken}}

```

Mental model по слоям:

```text

.http file           = request scenario

environment file     = environment-specific configuration

private env file     = secrets and certificates

pre-request script   = prepare variables/signature

request              = real network call

response handler     = extract data and assert contract

client.global        = session-scoped chaining state

cookie jar           = persisted HTTP cookies

CLI                   = headless execution in terminal/CI

```

Где модель ломается:

- `.http` не заменяет полный integration test framework;

- order-dependent request chain может быть flaky;

- IDE state и cookie jar могут скрыть отсутствующий login;

- application может отвечать иначе из-за proxy, TLS, DNS или environment;

- response assertions не откатывают созданные данные;

- CLI и IDE могут поддерживать разный feature set;

- random variables ухудшают воспроизводимость, если значения не логируются.

> [!warning] Senior-формулировка

> HTTP Client — это versioned executable API workflow. Его ценность появляется, когда requests детерминированы, secrets отделены, assertions проверяют контракт, а сценарии можно запустить локально и в CI.

---

## Карта темы

```mermaid

mindmap

  root((HTTP Client IntelliJ))

    Files

      http

      rest

      Scratch

      Physical project file

      Request history

    Request

      Method

      URL

      HTTP version

      Headers

      Body

      Name

      Separator

    Variables

      Environment

      Private environment

      In-place

      Per-request

      Global

      Dynamic

      System environment

    Scripts

      Pre-request

      Response handler

      Assertions

      Chaining

      Crypto

    Authentication

      Basic

      Bearer

      OAuth 2

      Cookies

      Client certificate

    Protocols

      HTTP 1.1

      HTTP 2

      GraphQL

      WebSocket

      gRPC

      SSE NDJSON

    Tooling

      OpenAPI

      Spring endpoints

      cURL conversion

      Postman import

      CLI

      CI

    Safety

      Secret isolation

      Production guard

      Cookie cleanup

      PII control

      Deterministic tests

```

---

## Как это работает

```mermaid

flowchart LR

  A[http file] --> B[Variable resolution]

  C[env json] --> B

  D[private env json] --> B

  E[OS environment] --> B

  F[Pre-request script] --> B



  B --> G[HTTP Client runtime]

  G --> H[Network request]

  H --> I[API server]

  I --> J[Response]



  J --> K[Response handler]

  K --> L[Tests]

  K --> M[Global variables]

  K --> N[Cookie jar]

  J --> O[Response viewer]

```

Request execution phases:

```text

1. Select environment.

2. Resolve public/private/system variables.

3. Execute pre-request script.

4. Substitute request variables.

5. Send real network request.

6. Receive status, headers and body.

7. Update cookie jar unless disabled.

8. Execute response handler.

9. Store global variables.

10. Display response and test result.

```

---

## Первый пользовательский путь

### Шаг 1. Создать `.http` файл

В project:

```text

Right-click directory

→ New

→ HTTP Request

```

Или создать обычный файл:

```text

api/orders.http

```

Для scratch:

```text

Ctrl+Alt+Shift+Insert

→ HTTP Request

```

Scratch удобен для временной проверки.

Physical project file лучше для:

- Git;

- code review;

- onboarding;

- contract examples;

- CI;

- repeatable debugging;

- release verification.

---

### Шаг 2. Написать первый запрос

```http

GET http://localhost:8080/actuator/health

Accept: application/json

```

Слева от method появится Run icon.

Нажать:

```text

Run

```

или использовать editor action запуска request под caret.

Expected response:

```json

{

  "status": "UP"

}

```

---

### Шаг 3. Добавить имя запроса

```http

# @name healthCheck

GET http://localhost:8080/actuator/health

Accept: application/json

```

Или читаемый comment:

```http

### Application health

GET http://localhost:8080/actuator/health

```

Name полезен для:

- navigation;

- run configuration;

- referencing request;

- Services tree;

- CI output;

- generated documentation.

---

### Шаг 4. Разделить несколько запросов

```http

### Health

GET http://localhost:8080/actuator/health



### Info

GET http://localhost:8080/actuator/info

```

Separator:

```http

###

```

Comments:

```http

# comment

// comment

```

---

### Общий request format

```text

METHOD Request-URI HTTP-Version

Header-Name: Header-Value



Request body

```

Пример:

```http

POST http://localhost:8080/api/orders HTTP/1.1

Content-Type: application/json

Accept: application/json



{

  "customerId": "CUS-42"

}

```

---

## HTTP methods

Стандартные:

```text

GET

POST

PUT

PATCH

DELETE

HEAD

OPTIONS

```

Custom method:

```http

PURGE https://cache.example.com/orders/918

```

Если IDEA считает method неизвестным:

```text

Alt+Enter

→ Add custom HTTP method

```

Настройки:

```text

Settings

→ Tools

→ HTTP Client

→ Custom HTTP methods

```

---

## HTTP versions

### Default behavior

Для HTTPS HTTP Client пытается использовать HTTP/2 и fallback к HTTP/1.1, если negotiation не удалось.

Для незащищённого HTTP default обычно HTTP/1.1.

Явно HTTP/1.1:

```http

GET https://api.example.com/orders HTTP/1.1

```

Явно HTTP/2:

```http

GET https://api.example.com/orders HTTP/2

```

Prior knowledge:

```http

GET http://localhost:8080/orders HTTP/2

```

В IDEA completion может предложить:

```text

HTTP/1.1

HTTP/2

HTTP/2 Prior Knowledge

```

Use cases:

- проверить HTTP/2-specific behavior;

- сравнить proxy/gateway;

- диагностировать protocol downgrade;

- проверить header compression/multiplexing indirectly;

- воспроизвести production protocol.

---

## Request body

### JSON

```http

POST {{baseUrl}}/api/orders

Content-Type: application/json



{

  "customerId": "CUS-42",

  "items": [

    {

      "productId": "SKU-7",

      "quantity": 2

    }

  ]

}

```

IDEA предоставляет JSON syntax highlighting, completion и validation.

---

### XML

```http

POST {{baseUrl}}/legacy/orders

Content-Type: application/xml



<order>

    <customerId>CUS-42</customerId>

</order>

```

---

### Form URL encoded

```http

POST {{baseUrl}}/oauth/token

Content-Type: application/x-www-form-urlencoded



grant_type=client_credentials&client_id={{clientId}}&client_secret={{clientSecret}}

```

---

### Multipart form data

```http

POST {{baseUrl}}/api/documents

Content-Type: multipart/form-data; boundary=WebAppBoundary



--WebAppBoundary

Content-Disposition: form-data; name="metadata"

Content-Type: application/json



{

  "orderId": "ORD-918",

  "type": "INVOICE"

}

--WebAppBoundary

Content-Disposition: form-data; name="file"; filename="invoice.pdf"

Content-Type: application/pdf



< ./fixtures/invoice.pdf

--WebAppBoundary--

```

Проверить:

- boundary совпадает;

- final `--`;

- file path;

- content type;

- max upload;

- filename encoding.

---

### Body из файла

```http

POST {{baseUrl}}/api/orders

Content-Type: application/json



< ./fixtures/create-order.json

```

Плюсы:

- payload отдельно;

- reusable fixture;

- большой JSON не перегружает `.http`;

- fixture review;

- binary/upload tests.

---

### Dynamic body

```http

POST {{baseUrl}}/api/orders

Content-Type: application/json



{

  "requestId": "{{$uuid}}",

  "createdAt": "{{$isoTimestamp}}",

  "quantity": {{$random.integer(1, 5)}}

}

```

---

## Environment files

### Public environment

Файл:

```text

http-client.env.json

```

Пример:

```json

{

  "local": {

    "baseUrl": "http://localhost:8080",

    "tenantId": "tenant-local",

    "defaultCustomerId": "CUS-42"

  },

  "staging": {

    "baseUrl": "https://staging-api.example.com",

    "tenantId": "tenant-eu",

    "defaultCustomerId": "CUS-STAGING-42"

  }

}

```

Request:

```http

GET {{baseUrl}}/api/customers/{{defaultCustomerId}}

X-Tenant-ID: {{tenantId}}

```

Вверху editor:

```text

Run with

→ local / staging

```

---

### Private environment

Файл:

```text

http-client.private.env.json

```

Пример:

```json

{

  "local": {

    "username": "developer",

    "password": "local-password"

  },

  "staging": {

    "clientId": "orders-http-client",

    "clientSecret": "secret-from-password-manager"

  }

}

```

`.gitignore`:

```gitignore

http-client.private.env.json

*.private.env.json

```

> [!danger] Private filename не делает файл автоматически безопасным

> Без `.gitignore` его можно случайно закоммитить. Проверяй Git status и secret scanning.

---

### Public/private merge

Обе environment-конфигурации могут иметь environment `staging`.

Public:

```json

{

  "staging": {

    "baseUrl": "https://staging.example.com"

  }

}

```

Private:

```json

{

  "staging": {

    "clientSecret": "..."

  }

}

```

Request использует обе:

```http

POST {{baseUrl}}/token

X-Client-Secret: {{clientSecret}}

```

---

### Variable precedence

HTTP Client имеет несколько scopes.

Общая модель:

```text

environment variables

global variables

in-place variables

per-request variables

dynamic variables

system environment

```

При одинаковых именах нужно учитывать documented priority и не создавать конфликты.

Senior practice:

- разные имена для config и runtime results;

- environment config: `baseUrl`, `tenantId`;

- response result: `accessToken`, `orderId`;

- per-request temporary: `requestId`;

- не shadow-ить одну variable в трёх scopes.

---

## In-place variables

Внутри `.http` файла:

```http

@baseUrl = http://localhost:8080

@customerId = CUS-42



GET {{baseUrl}}/api/customers/{{customerId}}

```

Scope — текущий `.http` файл.

Использовать для:

- file-specific constants;

- local examples;

- reusable path;

- harmless defaults.

Не использовать для secrets.

---

## Per-request variables

Pre-request script перед конкретным request:

```http

< {%

  request.variables.set("orderId", "ORD-918");

  request.variables.set("correlationId", $random.uuid);

%}



GET {{baseUrl}}/api/orders/{{orderId}}

X-Correlation-ID: {{correlationId}}

```

Scope — только следующий request.

Это безопаснее global для temporary input.

---

## Global variables

Response handler:

```http

> {%

  client.global.set("accessToken", response.body.access_token);

%}

```

Следующий request:

```http

Authorization: Bearer {{accessToken}}

```

Global state сохраняется в рамках HTTP Client session и переинициализируется после restart IDE.

Использовать для:

- token в request chain;

- ID созданного resource;

- ETag;

- cursor;

- temporary workflow state.

Не использовать как persistent secret storage.

---

### Очистка global variables

```http

< {%

  client.global.clear("accessToken");

  client.global.clear("orderId");

%}



GET {{baseUrl}}/actuator/health

```

Сценарии должны минимизировать зависимость от скрытого global state.

---

## Dynamic variables

Популярные:

```text

{{$uuid}}

{{$random.uuid}}

{{$timestamp}}

{{$isoTimestamp}}

{{$randomInt}}

{{$random.integer(10, 1000)}}

```

Пример:

```http

POST {{baseUrl}}/api/customers

Content-Type: application/json



{

  "externalId": "{{$uuid}}",

  "createdAt": "{{$isoTimestamp}}",

  "age": {{$random.integer(18, 80)}}

}

```

Дополнительные faker-like generators доступны через `$random`.

Примеры:

```text

{{$random.address.fullAddress}}

{{$random.company.name}}

{{$random.internet.emailAddress}}

```

Для локализованных данных доступна locale-based генерация.

---

### Reproducibility

Плохой тест:

```http

{

  "email": "{{$random.internet.emailAddress}}"

}

```

Assertion упал, но generated email нигде не сохранён.

Лучше pre-request:

```http

< {%

  const generatedEmail = $random.internet.emailAddress;

  request.variables.set("generatedEmail", generatedEmail);

  client.log("generatedEmail =", generatedEmail);

%}



POST {{baseUrl}}/api/customers

Content-Type: application/json



{

  "email": "{{generatedEmail}}"

}

```

Теперь failure можно воспроизвести.

---

## System environment variables

Syntax:

```http

Authorization: Bearer {{$env.API_TOKEN}}

```

URL:

```http

GET {{$env.API_BASE_URL}}/api/orders

```

В script:

```javascript

const token = $env.API_TOKEN;

```

Использовать для CI secrets и runtime configuration.

Не логировать `$env` целиком.

---

## JSONPath variables

Современный HTTP Client интерпретирует обычные variables как JSONPath expressions.

Environment:

```json

{

  "local": {

    "client": {

      "host": {

        "url": "http://localhost:8080"

      }

    }

  }

}

```

Request:

```http

GET {{client.host.url}}/api/orders

```

Если имя содержит literal dot:

```json

{

  "local": {

    "client": {

      "host.url": "http://localhost:8080"

    }

  }

}

```

Access:

```http

GET {{client.['host.url']}}/api/orders

```

Лучше использовать normal nested JSON, а не dots в key names.

---

## Iterate over collections

Environment:

```json

{

  "local": {

    "orderIds": [

      "ORD-1",

      "ORD-2",

      "ORD-3"

    ]

  }

}

```

Request:

```http

GET {{baseUrl}}/api/orders/{{orderIds[*]}}

```

HTTP Client отправит отдельный request для каждого value.

Pre-request:

```http

< {%

  request.variables.set("ids", [1, 2, 3]);

%}



GET {{baseUrl}}/api/books/{{ids}}

```

Использовать для:

- contract checks по fixtures;

- несколько tenants;

- regression matrix;

- data-driven smoke tests.

Ограничивать размер collection, чтобы не устроить accidental load test.

---

### Request iteration

```http

< {%

  request.variables.set("customers", [

    {"id": "CUS-1", "expectedStatus": "ACTIVE"},

    {"id": "CUS-2", "expectedStatus": "BLOCKED"}

  ]);

%}



GET {{baseUrl}}/api/customers/{{customers[*].id}}



> {%

  const current = request.variables.get("customers")[request.iteration()];



  client.test("Customer status", function () {

    client.assert(

      response.body.status === current.expectedStatus,

      "Unexpected status for " + current.id

    );

  });

%}

```

---

## Pre-request scripts

Syntax:

```http

< {%

  // JavaScript

%}



POST ...

```

Use cases:

- timestamp;

- nonce;

- signature;

- generated data;

- request variables;

- preprocessing body;

- reading environment;

- external command in controlled scenarios.

---

### HMAC signature

```http

< {%

  const secret = request.environment.get("signingSecret");

  const body = request.body.tryGetSubstituted();



  const signature = crypto.hmac.sha256()

      .withTextSecret(secret)

      .updateWithText(body)

      .digest()

      .toHex();



  request.variables.set("signature", signature);

%}



POST {{baseUrl}}/api/webhooks

Content-Type: application/json

X-Signature: {{signature}}



{

  "eventId": "{{$uuid}}",

  "type": "order.created"

}

```

Проверить:

- exact canonical body;

- encoding;

- hex/base64;

- timestamp;

- header format;

- secret scope.

---

### Crypto API

Поддерживаются hash/HMAC и cryptographic operations, включая modern API surfaces.

Use cases:

- webhook signature;

- custom auth;

- request digest;

- JWT for test;

- RSA/ECDSA signing.

Не генерировать production credentials в committed scripts.

---

### External command execution

HTTP Client JavaScript API может запускать process в поддерживаемом environment.

Это повышенный риск.

Плохо:

```javascript

execSync("rm -rf ...");

```

Допустимый controlled use:

```javascript

const token = execSync("./scripts/get-local-token.sh").trim();

request.variables.set("token", token);

```

Но CI portability, shell injection и secret logging нужно контролировать.

> [!danger] `.http` file может быть executable code

> Code review должен учитывать pre-request/response JavaScript и external commands, а не только HTTP URL.

---

## Response handlers

Syntax:

```http

GET {{baseUrl}}/api/orders/ORD-918



> {%

  client.test("Status is 200", function () {

    client.assert(response.status === 200, "Expected 200");

  });

%}

```

Response handler выполняется после получения response.

Доступны:

```text

client

response

request

console

JSONPath/helper APIs

```

---

### Проверка status

```http

> {%

  client.test("HTTP 200", function () {

    client.assert(response.status === 200, "Expected 200");

  });

%}

```

---

### Проверка JSON body

```http

> {%

  client.test("Order contract", function () {

    client.assert(response.body.id === "ORD-918", "Wrong order ID");

    client.assert(response.body.status != null, "Missing status");

    client.assert(response.body.total.amount >= 0, "Negative total");

  });

%}

```

---

### Проверка headers

```http

> {%

  client.test("Correlation header exists", function () {

    const correlationId = response.headers.valueOf("X-Correlation-ID");

    client.assert(correlationId != null, "Missing correlation ID");

  });

%}

```

Несколько header values:

```javascript

response.headers.valuesOf("Set-Cookie")

```

---

### Сохранение данных

Login:

```http

# @name login

POST {{baseUrl}}/api/auth/login

Content-Type: application/json



{

  "username": "{{username}}",

  "password": "{{password}}"

}



> {%

  client.test("Login successful", function () {

    client.assert(response.status === 200, "Login failed");

    client.assert(response.body.accessToken != null, "Token missing");

  });



  client.global.set("accessToken", response.body.accessToken);

%}

```

Protected request:

```http

GET {{baseUrl}}/api/profile

Authorization: Bearer {{accessToken}}

```

---

### Save resource ID

```http

POST {{baseUrl}}/api/orders

Authorization: Bearer {{accessToken}}

Content-Type: application/json



{

  "customerId": "CUS-42"

}



> {%

  client.test("Order created", function () {

    client.assert(response.status === 201, "Expected 201");

  });



  client.global.set("createdOrderId", response.body.id);

%}

```

Next:

```http

GET {{baseUrl}}/api/orders/{{createdOrderId}}

Authorization: Bearer {{accessToken}}

```

---

## Full CRUD scenario

```http

@baseUrl = http://localhost:8080



### Create order

# @name createOrder

POST {{baseUrl}}/api/orders

Content-Type: application/json

X-Correlation-ID: {{$uuid}}



{

  "customerId": "CUS-42",

  "items": [

    {

      "productId": "SKU-7",

      "quantity": 2

    }

  ]

}



> {%

  client.test("Create returns 201", function () {

    client.assert(response.status === 201, "Expected 201");

  });



  client.global.set("orderId", response.body.id);

%}



### Get order

GET {{baseUrl}}/api/orders/{{orderId}}

Accept: application/json



> {%

  client.test("Created order can be read", function () {

    client.assert(response.status === 200, "Expected 200");

    client.assert(response.body.id === client.global.get("orderId"));

  });

%}



### Cancel order

POST {{baseUrl}}/api/orders/{{orderId}}/cancel



> {%

  client.test("Order cancelled", function () {

    client.assert(response.status === 200);

    client.assert(response.body.status === "CANCELLED");

  });

%}



### Delete test order

DELETE {{baseUrl}}/api/orders/{{orderId}}



> {%

  client.test("Cleanup successful", function () {

    client.assert(

      response.status === 204 || response.status === 404,

      "Unexpected cleanup status"

    );

  });

%}

```

> [!warning] Cleanup must be idempotent

> Если create test упал после создания resource, cleanup request должен уметь безопасно повторяться.

---

## Cookies

HTTP Client ведёт cookie jar.

После response:

```http

Set-Cookie: SESSION=abc123

```

Следующие matching requests могут автоматически отправлять cookie.

Cookie jar file обычно доступен как HTTP Client cookies storage.

Проблема:

- request работает только потому, что login был выполнен вчера;

- CI падает;

- новый разработчик получает 401;

- тест зависит от скрытого state.

---

### Disable cookie jar

Перед request:

```http

# @no-cookie-jar

POST {{baseUrl}}/api/auth/login

```

Это предотвращает сохранение received cookies для этого request.

Custom cookies:

```http

GET {{baseUrl}}/api/profile

Cookie: theme=dark; country=NL

```

---

### Cookie test hygiene

Для auth scenario:

1. очистить cookie jar;

2. выполнить login;

3. проверить protected request;

4. проверить logout;

5. убедиться, что старый cookie не принимается.

---

## Basic Authentication

```http

GET {{baseUrl}}/api/admin

Authorization: Basic {{username}} {{password}}

```

Либо использовать соответствующую HTTP auth syntax/completion IDEA.

Не хранить credentials в public file.

---

## Bearer token

```http

GET {{baseUrl}}/api/orders

Authorization: Bearer {{accessToken}}

```

Token sources:

- private env;

- OS environment;

- login response;

- OAuth `$auth.token`;

- local token script.

---

## OAuth 2.0

HTTP Client поддерживает OAuth 2.0 configuration и может получать/refresh access token через встроенный browser flow.

Environment concept:

```json

{

  "staging": {

    "Security": {

      "Auth": {

        "orders-oauth": {

          "Type": "OAuth2",

          "Grant Type": "Authorization Code",

          "Authorization URL": "https://idp.example.com/oauth2/authorize",

          "Token URL": "https://idp.example.com/oauth2/token",

          "Client ID": "orders-http-client",

          "Redirect URL": "http://localhost:8080/callback",

          "Scope": "openid profile orders.read"

        }

      }

    }

  }

}

```

Sensitive values, например client secret, держать в private environment.

Request:

```http

GET {{baseUrl}}/api/orders

Authorization: Bearer {{$auth.token("orders-oauth")}}

```

ID token:

```http

Authorization: Bearer {{$auth.idToken("orders-oauth")}}

```

IDEA может:

- открыть JCEF login;

- получить token;

- refresh token;

- показать auth log;

- force re-authenticate;

- clear auth browser cookies.

> [!note] CLI limitation

> На 2026 год OAuth 2.0 authorization configuration HTTP Client не поддерживается в HTTP Client CLI. Для CI нужно использовать другой token acquisition step и передать token через environment variable/private input.

---

## TLS и client certificate

Private environment:

```json

{

  "staging": {

    "SSLConfiguration": {

      "clientCertificate": "certs/client.crt",

      "clientCertificateKey": "certs/client.key",

      "hasCertificatePassphrase": true

    }

  }

}

```

Certificate passphrase сохраняется через secured value action IDE.

Проверять:

- path;

- key pair;

- passphrase;

- certificate chain;

- expiration;

- hostname;

- environment;

- file permissions.

---

### Disable verification

Для локального self-signed host:

```json

{

  "local": {

    "SSLConfiguration": {

      "verifyHostCertificate": false

    }

  }

}

```

> [!danger] Не использовать для production

> Отключение host certificate verification делает MITM незаметным.

На 2026 год SSL configuration HTTP Client не поддерживается в CLI так же полно, как в IDE.

---

## Client proxy

IDEA network settings могут влиять на HTTP Client connections.

Проверять:

```text

Settings

→ Appearance & Behavior

→ System Settings

→ HTTP Proxy

```

Но application proxy behavior может отличаться от IDEA.

При debugging сравнивать:

- direct connection;

- corporate proxy;

- VPN;

- DNS;

- gateway;

- TLS inspection;

- `NO_PROXY`;

- host routing.

---

## OpenAPI integration

Из OpenAPI endpoint:

```text

OpenAPI file

→ gutter icon

→ Open in HTTP Client

```

Или:

```text

View

→ Tool Windows

→ Endpoints

→ endpoint

→ Generate Request in HTTP Client

```

IDEA может предоставить:

- URL completion;

- request body completion;

- schema validation;

- endpoint navigation;

- rename integration;

- examples.

---

### Spring controller integration

Controller:

```java

@RestController

@RequestMapping("/api/orders")

class OrderController {



    @GetMapping("/{id}")

    OrderResponse get(@PathVariable String id) {

        // ...

    }

}

```

В gutter возле endpoint:

```text

Open in HTTP Client

```

IDEA генерирует request в scratch/generated file.

После генерации:

1. перенести request в project `.http`;

2. заменить hardcoded host на `{{baseUrl}}`;

3. добавить auth;

4. добавить assertions;

5. добавить fixture/cleanup;

6. commit.

---

## Convert cURL

Paste:

```bash

curl -X POST http://localhost:8080/api/orders \

  -H 'Content-Type: application/json' \

  -d '{"customerId":"CUS-42"}'

```

IDEA может преобразовать в `.http`.

Обратное преобразование:

```text

Caret in request

→ Alt+Enter

→ Convert to cURL and copy

```

Полезно для:

- support team;

- shell reproduction;

- CI debugging;

- vendor communication;

- compare clients.

Проверяй escaping secrets перед clipboard/share.

---

## Import Postman

Поддерживается conversion Postman collection в `.http`.

Путь:

```text

Open .http

→ Import HTTP Request

→ Postman Collection

```

Или:

```text

Right-click collection JSON

→ Convert Collection to .http File

```

Можно attach Postman environment и преобразовать в HTTP Client environment.

После import обязательно review:

- scripts;

- auth;

- variable scopes;

- file paths;

- collection order;

- hidden Postman globals;

- secrets;

- assertions;

- unsupported behavior.

---

## Response redirect

Save without overwrite:

```http

GET {{baseUrl}}/api/reports/daily

>> ./out/report.json

```

Overwrite:

```http

GET {{baseUrl}}/api/reports/daily

>>! ./out/report.json

```

Useful predefined paths:

```text

{{$projectRoot}}

{{$historyFolder}}

```

Example:

```http

GET {{baseUrl}}/api/reports/daily

>>! {{$projectRoot}}/build/http-results/report.json

```

Не коммитить PII response artifacts.

---

## Request history

HTTP Client хранит history и response output references.

Полезно:

- сравнить responses;

- восстановить request;

- debugging;

- inspect headers;

- увидеть duration.

Но history может содержать:

- tokens;

- PII;

- internal URLs;

- error stack traces;

- customer data.

Не пересылать `.idea/httpRequests` без redaction.

---

## GraphQL

Basic request:

```http

GRAPHQL {{baseUrl}}/graphql



query GetOrder($id: ID!) {

  order(id: $id) {

    id

    status

    total {

      amount

      currency

    }

  }

}



{

  "id": "ORD-918"

}

```

Можно использовать обычный POST form:

```http

POST {{baseUrl}}/graphql

Content-Type: application/json



{

  "query": "query GetOrder($id: ID!) { order(id: $id) { id status } }",

  "variables": {

    "id": "ORD-918"

  }

}

```

IDE integration:

- schema completion;

- operation validation;

- variables;

- response tests;

- WebSocket subscriptions where supported.

---

## WebSocket

Request:

```http

WEBSOCKET ws://localhost:8080/ws/orders

```

Messages can be described in request scenario.

Use cases:

- handshake;

- auth header;

- receive messages;

- send message;

- subscriptions;

- close behavior.

Secure:

```http

WEBSOCKET wss://api.example.com/ws/orders

Authorization: Bearer {{accessToken}}

```

Streaming response handlers can process messages with `onEachMessage`.

---

## SSE и NDJSON

Request:

```http

GET {{baseUrl}}/api/orders/stream

Accept: text/event-stream



> {%

  let count = 0;



  response.body.onEachLine((event, unsubscribe) => {

    count++;

    client.log("event", event);



    if (count >= 5) {

      unsubscribe();

    }

  });

%}

```

Для text stream доступны line/message handlers.

Осторожно:

- unsubscribe handler script может прекратить processing script, но network stream lifecycle нужно контролировать;

- бесконечный stream держит connection;

- CI timeout;

- output size;

- test completion semantics.

---

## gRPC

Нужны plugins Protocol Buffers и gRPC.

Unary request:

```http

GRPC localhost:9090/orders.v1.OrderService/GetOrder



{

  "id": "ORD-918"

}

```

Secure server-side TLS:

```http

GRPC grpcs://api.example.com/orders.v1.OrderService/GetOrder



{

  "id": "ORD-918"

}

```

IDEA использует `.proto` для:

- service completion;

- method completion;

- request message fields;

- Endpoints generation.

Без local `.proto` completion может работать через server reflection.

На 2026 год HTTP Client поддерживает выполнение:

- unary RPC;

- server-streaming RPC.

Ограничения:

- не полный grpcurl replacement;

- client-side certificate в gRPC request может быть не поддержан;

- client-streaming/bidirectional behavior ограничен;

- проверить текущую IDE version.

---

## HTTP Client tests

### Status family

```http

> {%

  client.test("Success response", function () {

    client.assert(

      response.status >= 200 && response.status < 300,

      "Expected 2xx, got " + response.status

    );

  });

%}

```

---

### Content type

```http

> {%

  client.test("JSON response", function () {

    const contentType = response.headers.valueOf("Content-Type");

    client.assert(

      contentType != null && contentType.includes("application/json"),

      "Expected JSON"

    );

  });

%}

```

---

### Error contract

```http

> {%

  client.test("Validation error contract", function () {

    client.assert(response.status === 400);

    client.assert(response.body.code === "VALIDATION_ERROR");

    client.assert(Array.isArray(response.body.violations));

    client.assert(response.body.traceId != null);

  });

%}

```

---

### Security headers

```http

> {%

  client.test("Security headers", function () {

    client.assert(

      response.headers.valueOf("X-Content-Type-Options") === "nosniff"

    );

  });

%}

```

---

### Pagination

```http

> {%

  client.test("Page contract", function () {

    client.assert(Array.isArray(response.body.items));

    client.assert(response.body.page >= 0);

    client.assert(response.body.size > 0);

    client.assert(response.body.total >= response.body.items.length);

  });

%}

```

---

## Contract test boundaries

HTTP Client tests хорошо подходят для:

- smoke;

- happy path;

- auth;

- common error contract;

- release verification;

- examples;

- manual debugging;

- lightweight CI.

Не достаточно для:

- exhaustive property testing;

- complex fixture lifecycle;

- database transaction rollback;

- massive parameter matrix;

- high concurrency;

- load testing;

- chaos testing;

- fine-grained Java unit testing.

Использовать вместе:

```text

JUnit

MockMvc/WebTestClient

REST Assured

Testcontainers

WireMock

HTTP Client

k6/Gatling

```

---

## HTTP Client CLI

CLI command concept:

```bash

ijhttp api/orders.http

```

Docker:

```bash

docker run --rm -i -t \

  -v "$PWD:/workdir" \

  jetbrains/intellij-http-client \

  api/orders.http

```

CLI позволяет:

- запускать `.http` без IDE;

- выполнять response tests;

- использовать environment files;

- интегрировать в CI;

- сохранять output;

- выбирать log level.

---

### Log level

```bash

ijhttp -L HEADERS api/orders.http

```

```bash

ijhttp -L VERBOSE api/orders.http

```

Не включать `VERBOSE` в shared CI без redaction: body и headers могут содержать secrets.

---

### Save response/output

В `.http`:

```http

GET {{baseUrl}}/api/orders

>>! ./build/orders.json

```

CLI stdout:

```bash

ijhttp api/orders.http > build/http-client.log

```

---

### Docker localhost

Container `localhost` — сам container, не host.

Нужно использовать host mapping/helper options или:

```text

host.docker.internal

```

На Linux может потребоваться:

```bash

--add-host host.docker.internal:host-gateway

```

---

### CLI limitations

На 2026 год official CLI docs указывают:

- OAuth 2.0 authorization configuration не поддерживается;

- SSL configuration не поддерживается полностью.

CI workaround:

1. получить token отдельным step;

2. передать token как OS environment variable;

3. использовать `{{$env.API_TOKEN}}`;

4. использовать CI-managed CA/client setup вне unsupported HTTP Client configuration;

5. не коммитить generated token.

---

## CI example

`.http`:

```http

GET {{$env.API_BASE_URL}}/actuator/health



> {%

  client.test("Service is healthy", function () {

    client.assert(response.status === 200);

    client.assert(response.body.status === "UP");

  });

%}

```

Shell:

```bash

docker run --rm \

  -v "$PWD:/workdir" \

  -e API_BASE_URL="$API_BASE_URL" \

  jetbrains/intellij-http-client \

  api/smoke.http

```

CI concerns:

- deterministic environment;

- service readiness;

- timeout;

- artifacts;

- redaction;

- unique test data;

- cleanup;

- exit code on failed tests;

- parallel jobs;

- rate limit.

---

## Repository structure

Recommended:

```text

api/

├── environments/

│   ├── http-client.env.json

│   └── http-client.private.env.example.json

├── fixtures/

│   ├── create-order.json

│   └── invoice.pdf

├── auth.http

├── orders.http

├── payments.http

├── errors.http

└── smoke.http

```

JetBrains conventional environment discovery may expect environment files near `.http`; structure should be tested with actual IDE/CLI path resolution.

Simpler:

```text

http/

├── http-client.env.json

├── http-client.private.env.json

├── orders.http

└── smoke.http

```

---

## Naming conventions

Files:

```text

orders.http

payments.http

admin.http

smoke.http

```

Request names:

```http

# @name createOrder

```

Variables:

```text

baseUrl

tenantId

accessToken

createdOrderId

correlationId

```

Environment names:

```text

local

test

staging

prod-readonly

```

Не создавать environment `prod`, который легко выбрать случайно для mutating scenarios.

---

## Production safety

```mermaid

flowchart TD

  A[Need production API check] --> B{Read-only endpoint?}

  B -->|No| C[Use staging or approved runbook]

  B -->|Yes| D[Select prod-readonly environment]

  D --> E[Disable hidden cookies]

  E --> F[Use read-only token]

  F --> G[Exact request and timeout]

  G --> H[No body export with PII]

  H --> I[Run one request]

  I --> J[Record trace ID]

```

Production environment:

```json

{

  "prod-readonly": {

    "baseUrl": "https://api.example.com",

    "tenantId": "support-tenant"

  }

}

```

Token:

```http

Authorization: Bearer {{$env.PROD_READONLY_TOKEN}}

```

Rules:

- no POST/PUT/PATCH/DELETE without approved procedure;

- dedicated read-only identity;

- no random bulk iteration;

- no saved production cookies;

- no `verifyHostCertificate=false`;

- no verbose body logs;

- no automatic cleanup that mutates production;

- include correlation ID;

- inspect rate limits;

- redact response artifacts.

---

## Correlation and tracing

```http

< {%

  const correlationId = $random.uuid;

  request.variables.set("correlationId", correlationId);

  client.log("correlationId =", correlationId);

%}



GET {{baseUrl}}/api/orders/ORD-918

X-Correlation-ID: {{correlationId}}

traceparent: 00-{{$random.uuid}}-0000000000000001-01

```

Не генерировать invalid W3C trace ID форматом UUID без преобразования: trace ID должен быть 32 hex chars без dashes, span ID — 16 hex chars.

Практичнее позволить OpenTelemetry gateway/app создать trace и вернуть:

```http

> {%

  const traceId = response.headers.valueOf("trace-id")

      || response.headers.valueOf("X-Trace-ID");



  if (traceId) {

    client.log("traceId =", traceId);

  }

%}

```

---

## Debugging Spring Boot API

Workflow:

```text

1. Generate request from controller gutter.

2. Move into project .http.

3. Select local environment.

4. Set conditional breakpoint by business ID.

5. Run request.

6. Inspect response and debugger.

7. Add correlation ID.

8. Save regression assertion.

```

Example:

```http

### Reproduce incorrect discount

POST {{baseUrl}}/api/orders/ORD-918/checkout

Content-Type: application/json

X-Tenant-ID: tenant-eu

X-Correlation-ID: debug-ord-918



{

  "customerId": "CUS-42",

  "coupon": "SUMMER10",

  "items": [

    {

      "productId": "SKU-7",

      "quantity": 2

    }

  ]

}



> {%

  client.test("Discount should be 10 percent", function () {

    client.assert(response.status === 200);

    client.assert(

      response.body.discountPercent === 10,

      "Expected 10, got " + response.body.discountPercent

    );

  });

%}

```

Этот request становится:

- reproduction;

- debugging trigger;

- regression smoke;

- documentation.

---

## Error scenarios

### 400 validation

```http

POST {{baseUrl}}/api/orders

Content-Type: application/json



{

  "customerId": "",

  "items": []

}



> {%

  client.test("Validation error", function () {

    client.assert(response.status === 400);

    client.assert(response.body.code === "VALIDATION_ERROR");

    client.assert(response.body.traceId != null);

  });

%}

```

---

### 401

```http

GET {{baseUrl}}/api/orders



> {%

  client.test("Missing token rejected", function () {

    client.assert(response.status === 401);

  });

%}

```

Cookie jar нужно отключить или очистить, иначе hidden session cookie может вернуть 200.

---

### 403

```http

GET {{baseUrl}}/api/admin

Authorization: Bearer {{userToken}}



> {%

  client.test("User cannot access admin", function () {

    client.assert(response.status === 403);

  });

%}

```

---

### 404 tenant isolation

```http

GET {{baseUrl}}/api/orders/ORD-OTHER-TENANT

Authorization: Bearer {{tenantToken}}



> {%

  client.test("Cross-tenant order hidden", function () {

    client.assert(

      response.status === 404 || response.status === 403,

      "Tenant isolation failed"

    );

  });

%}

```

---

### 409 optimistic conflict

```http

PUT {{baseUrl}}/api/orders/ORD-918

If-Match: "4"

Content-Type: application/json



{

  "status": "PAID"

}



> {%

  client.test("Stale version rejected", function () {

    client.assert(response.status === 409 || response.status === 412);

  });

%}

```

---

## File upload/download

### Upload

```http

POST {{baseUrl}}/api/files

Content-Type: multipart/form-data; boundary=UploadBoundary



--UploadBoundary

Content-Disposition: form-data; name="file"; filename="sample.txt"

Content-Type: text/plain



< ./fixtures/sample.txt

--UploadBoundary--

```

---

### Download

```http

GET {{baseUrl}}/api/files/FILE-42/content

>>! ./build/downloaded-file.bin

```

Verify checksum in response handler/pre-request or separate script.

---

## Idempotency

```http

< {%

  request.variables.set("idempotencyKey", $random.uuid);

%}



POST {{baseUrl}}/api/payments

Idempotency-Key: {{idempotencyKey}}

Content-Type: application/json



{

  "orderId": "ORD-918",

  "amount": 1000,

  "currency": "EUR"

}

```

Repeat same key deliberately:

```http

POST {{baseUrl}}/api/payments

Idempotency-Key: {{idempotencyKey}}

Content-Type: application/json



{

  "orderId": "ORD-918",

  "amount": 1000,

  "currency": "EUR"

}

```

Assert same resource/no duplicate charge.

В production использовать только test provider/environment.

---

## Performance timing

HTTP Client отображает request duration, но это не benchmark tool.

Почему:

- IDE overhead;

- one client;

- no warm-up;

- network variability;

- connection reuse;

- DNS/TLS;

- no controlled concurrency;

- local machine noise.

Использовать для symptom confirmation, но не для performance conclusions.

Для load:

```text

k6

Gatling

JMeter

wrk

hey

```

---

## API documentation strategy

Хороший `.http` file содержит:

- request purpose;

- required environment;

- safe defaults;

- input example;

- expected output assertions;

- cleanup;

- links to endpoint/domain docs;

- no secrets;

- no production mutation.

Example header:

```http

# Orders API smoke scenarios

#

# Safe environments:

# - local

# - staging

#

# Do not run mutating requests against production.

# Required private variables:

# - username

# - password

```

---

## Code review checklist

- URL не указывает случайно production?

- Request method безопасен?

- Secrets отсутствуют?

- Private env ignored?

- Token не hardcoded?

- Cookie dependence явна?

- Random values логируются?

- Assertions проверяют body, не только status?

- Cleanup idempotent?

- External command safe?

- Script не читает/печатает secrets?

- Iteration bounded?

- CLI compatible?

- Response files ignored?

- PII не сохраняется?

---

## Production case

### Симптом

Команда добавила в repository `payments.http` для smoke test.

Файл содержал:

```http

@baseUrl = https://api.example.com

@token = eyJhbGciOi...

```

Request:

```http

POST {{baseUrl}}/api/payments/refund

Authorization: Bearer {{token}}

Content-Type: application/json



{

  "paymentId": "PAY-918"

}

```

Инженер запустил request, думая, что selected environment — staging.

Произошёл production refund.

### Root causes

- hardcoded production URL;

- hardcoded token;

- mutating request рядом со smoke tests;

- environment name не отображался;

- token имел write permission;

- no confirmation/runbook;

- request не требовал explicit production flag;

- Git содержал секрет;

- response history содержала customer data.

### Corrective actions

1. Revoke token.

2. Secret scanning всей Git history.

3. Remove secret через history rewrite.

4. Production environment удалён из normal `.http`.

5. Read-only production file отделён:

   ```text

   prod-readonly.http

   ```

6. Production token только через:

   ```text

   {{$env.PROD_READONLY_TOKEN}}

   ```

7. DB/API role read-only.

8. Mutating payment scenarios только local/provider sandbox.

9. CI secret detection.

10. Code review policy для executable `.http` scripts.

11. Cookie/history cleanup.

12. Audit request по correlation ID.

### Senior conclusion

`.http` file — исполняемый operational artifact. Он должен проходить такой же security review, как shell script или migration.

---

## Что упускают на Middle, но обязаны знать на Senior

1. `.http` файл — executable artifact, не просто текстовая заметка.

2. Public/private environment разделение не работает без `.gitignore` и secret scanning.

3. Global variables и cookie jar создают hidden state.

4. Response handler выполняется после реального side effect; failed assertion ничего не откатывает.

5. Pre-request JavaScript может выполнять crypto и external commands.

6. Dynamic/random variables ухудшают reproducibility без logging.

7. Collection variables могут отправить много requests и случайно создать load.

8. IDE и CLI имеют разный feature support.

9. OAuth 2.0 configuration и SSL configuration имеют CLI limitations на 2026 год.

10. HTTP Client timing не является performance benchmark.

11. Import Postman требует manual semantic review.

12. Client certificate и certificate verification — часть security boundary.

13. Generated request из Spring/OpenAPI нужно превратить в versioned scenario с assertions.

14. Cookie jar может скрыть неправильную authentication setup.

15. Production-safe workflow требует read-only identity, а не только comment «не запускать».

---

## Типичные ошибки и антипаттерны

### 1. Secret в `.http`

Плохо:

```http

Authorization: Bearer eyJ...

```

Лучше:

```http

Authorization: Bearer {{$env.API_TOKEN}}

```

---

### 2. Private env committed

Добавить:

```gitignore

http-client.private.env.json

```

И secret scanner.

---

### 3. Hardcoded production URL

Плохо:

```http

POST https://api.example.com/payments

```

Лучше production вообще не включать в mutating file.

---

### 4. Status-only test

Плохо:

```javascript

client.assert(response.status === 200)

```

Если body неверный, test всё равно зелёный.

Проверять contract/invariant.

---

### 5. Hidden cookie

Request без Authorization неожиданно проходит из-за old session.

Очищать/disable cookie jar для auth tests.

---

### 6. Global state без setup

```http

GET /orders/{{orderId}}

```

Но `orderId` появился вчера.

Каждый scenario должен иметь setup или явное required state.

---

### 7. Random data без logging

Failure нельзя воспроизвести.

---

### 8. Infinite stream в CI

SSE/WebSocket test не завершает connection.

---

### 9. Bulk collection iteration

Variable содержит 10 000 IDs и создаёт accidental load.

---

### 10. Verbose CLI logging secrets

`-L VERBOSE` может вывести Authorization/body.

---

### 11. Response file с PII в Git

`build/http-results` должен быть ignored.

---

### 12. `verifyHostCertificate=false` в staging/prod

Создаёт MITM risk.

---

## Практика руками

1. Создай `orders.http` с GET health request.

2. Раздели три requests через `###`.

3. Добавь `# @name`.

4. Создай `http-client.env.json` с local/staging.

5. Создай private env и добавь в `.gitignore`.

6. Используй in-place variable.

7. Используй per-request generated UUID.

8. Выполни login и сохрани token global variable.

9. Создай CRUD chain.

10. Добавь cleanup.

11. Проверь 400 contract.

12. Проверь 401 без cookie jar.

13. Используй response header assertion.

14. Подключи HMAC pre-request script.

15. Используй body из fixture file.

16. Создай multipart upload.

17. Сохрани download через `>>!`.

18. Convert cURL в `.http`.

19. Convert `.http` обратно в cURL.

20. Generate request из Spring controller.

21. Generate request из OpenAPI endpoint.

22. Import Postman collection и review result.

23. Выполни GraphQL query.

24. Выполни WebSocket handshake.

25. Выполни unary gRPC request.

26. Создай data-driven requests по collection.

27. Используй `request.iteration()`.

28. Запусти `.http` через CLI.

29. Запусти CLI через Docker.

30. Добавь CI smoke job.

31. Проверь, что OAuth-based scenario не полагается на unsupported CLI flow.

32. Очисти cookies и globals.

33. Проверь Git на secrets.

34. Создай `prod-readonly` environment.

35. Добавь correlation ID и найди request в logs/traces.

---

## Interview questions

1. Что такое HTTP Client в IntelliJ IDEA?

2. Чем scratch request отличается от physical `.http` file?

3. Какие scopes variables существуют?

4. Зачем нужны public и private environment files?

5. Как связать два request через response handler?

6. Чем pre-request script отличается от response handler?

7. Как избежать hidden state из cookie jar?

8. Как запускать `.http` в CI?

9. Какие ограничения HTTP Client CLI важны?

10. Как безопасно использовать HTTP Client с production API?

---

## 50 follow-up questions

1. Какие расширения файлов поддерживаются?

2. Как создать HTTP scratch?

3. Что делает separator `###`?

4. Как назвать request?

5. Как выбрать HTTP/2?

6. Что такое HTTP/2 prior knowledge?

7. Как использовать custom method?

8. Как подключить body из файла?

9. Как отправить multipart?

10. Как сохранить response в файл?

11. Чем `>>` отличается от `>>!`?

12. Что такое `{{$projectRoot}}`?

13. Что такое public environment?

14. Что такое private environment?

15. Почему private env нужно игнорировать?

16. Что такое in-place variable?

17. Что такое per-request variable?

18. Что такое global variable?

19. Как долго живёт global variable?

20. Что такое dynamic variable?

21. Как использовать OS environment variable?

22. Как работают JSONPath variables?

23. Как выполнить request для массива values?

24. Что возвращает `request.iteration()`?

25. Когда выполняется pre-request script?

26. Когда выполняется response handler?

27. Какие объекты доступны в handler?

28. Как проверить status?

29. Как проверить response header?

30. Как сохранить access token?

31. Как работает cookie jar?

32. Что делает `@no-cookie-jar`?

33. Как настроить OAuth 2.0?

34. Что такое `$auth.token`?

35. Как использовать ID token?

36. Как настроить client certificate?

37. Почему нельзя отключать certificate verification?

38. Как работает OpenAPI generation?

39. Как создать request из Spring controller?

40. Как импортировать Postman collection?

41. Как конвертировать cURL?

42. Какие gRPC modes поддерживаются?

43. Как работать с WebSocket?

44. Как обрабатывать SSE/NDJSON?

45. Что умеет HTTP Client CLI?

46. Какие CLI limitations есть?

47. Почему `VERBOSE` опасен?

48. Почему HTTP Client не load testing tool?

49. Как сделать `.http` scenario deterministic?

50. Как защититься от случайного production mutation?

---

## Шпаргалка на 30 секунд

- `.http` = versioned executable API scenario.

- `###` разделяет requests.

- `{{variable}}` подставляет variable.

- Public config → `http-client.env.json`.

- Secrets → `http-client.private.env.json` или `$env`.

- Private env обязательно добавить в `.gitignore`.

- `< {% ... %}` — pre-request script.

- `> {% ... %}` — response handler.

- `client.test` + `client.assert` — проверки.

- `client.global.set` — chaining между requests.

- Cookie jar создаёт hidden state.

- `@no-cookie-jar` полезен для auth tests.

- `{{$uuid}}`, `{{$isoTimestamp}}` — dynamic data.

- `>>!` сохраняет response с overwrite.

- Поддерживаются HTTP, GraphQL, WebSocket и часть gRPC.

- CLI запускает `.http` в CI.

- CLI feature set отличается от IDE.

- Production — только read-only token и отдельный environment.

- Не считать duration benchmark-ом.

- `.http` scripts требуют code/security review.

---

## Что почитать дальше

1. [IntelliJ IDEA — HTTP Client](https://www.jetbrains.com/help/idea/http-client-in-product-code-editor.html) — основной workflow, requests, HTTP/2, Postman import, cookies, GraphQL, WebSocket, gRPC и TLS.

2. [IntelliJ IDEA — Exploring HTTP request syntax](https://www.jetbrains.com/help/idea/exploring-http-syntax.html) — methods, headers, body, scripts, response redirect и file references.

3. [IntelliJ IDEA — HTTP Client variables](https://www.jetbrains.com/help/idea/http-client-variables.html) — environment, in-place, per-request, global, dynamic и system variables.

4. [IntelliJ IDEA — Response handling examples](https://www.jetbrains.com/help/idea/http-response-handling-examples.html) — assertions, chaining, XML, streams и response extraction.

5. [IntelliJ IDEA — HTTP request and response reference](https://www.jetbrains.com/help/idea/http-response-reference.html) — `request`, `response`, headers, cookies и streaming APIs.

6. [IntelliJ IDEA — HTTP Client reference](https://www.jetbrains.com/help/idea/http-client-reference.html) — `client`, global variables, tests и logging.

7. [IntelliJ IDEA — OAuth 2.0 authorization](https://www.jetbrains.com/help/idea/oauth-2-0-authorization.html) — token acquisition, refresh, ID token, auth log и browser cookies.

8. [IntelliJ IDEA — HTTP Client Crypto API](https://www.jetbrains.com/help/idea/http-client-crypto-api-reference.html) — hash, HMAC, RSA, ECDSA и JWT-related operations.

9. [IntelliJ IDEA — HTTP Client CLI](https://www.jetbrains.com/help/idea/http-client-cli.html) — terminal/Docker/CI execution и current limitations.

10. [IntelliJ IDEA — OpenAPI](https://www.jetbrains.com/help/idea/openapi.html) — endpoint generation, completion и request creation.

---

## Недостающие смежные темы

- [[13_IntelliJ_Tooling_Debug/IntelliJ Debugging Master Map|IntelliJ IDEA Master Map]] — центральная карта IDE.

- REST API Design — ресурсы, methods, idempotency, errors и pagination.

- Spring MVC Request Lifecycle — путь request через filters, dispatcher и controller.

- [[06_Spring_Enterprise/Spring Security JWT OAuth2 OIDC|Spring Security JWT OAuth2 OIDC]] — tokens, OAuth flows и authorization.

- OpenAPI Swagger — API contract и endpoint generation.

- API Testing — test pyramid, contract, integration и E2E.

- gRPC — protobuf, deadlines, metadata и streaming.

- WebSocket SSE — persistent connections и event streams.

- [[06_Spring_Enterprise/Testcontainers|Testcontainers]] — deterministic local infrastructure для HTTP scenarios.

- [[12_Observability_Production/Structured Logging|Structured Logging]] — correlation и диагностика request.

- [[12_Observability_Production/Correlation ID Trace ID|Correlation ID Trace ID]] — поиск одного HTTP scenario в observability stack.

- [[12_Observability_Production/Production Debugging Master Map|Production Debugging Master Map]] — сочетание HTTP Client, debugger, logs и traces.
