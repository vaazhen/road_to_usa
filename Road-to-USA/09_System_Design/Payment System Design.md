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

  - "[[09_System_Design/Booking System Design|Booking System Design]]"

  - "[[09_System_Design/Capacity Estimation|Capacity Estimation]]"

  - "[[08_Integration_Kafka_Redis/Circuit Breaker Retry Timeout Backoff|Circuit Breaker Retry Timeout Backoff]]"

  - "[[07_Databases/Database Master Map|Database Master Map]]"

  - "[[07_Databases/EXPLAIN ANALYZE|EXPLAIN ANALYZE]]"

  - "[[07_Databases/Flyway Liquibase|Flyway Liquibase]]"

  - "[[08_Integration_Kafka_Redis/Kafka Delivery Semantics|Kafka Delivery Semantics]]"

  - "[[08_Integration_Kafka_Redis/Kafka Idempotency|Kafka Idempotency]]"

  - "[[08_Integration_Kafka_Redis/Kafka Master Map|Kafka Master Map]]"

  - "[[07_Databases/Locks and Deadlocks in DB|Locks and Deadlocks in DB]]"

  - "[[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]]"

  - "[[07_Databases/PostgreSQL Indexes|PostgreSQL Indexes]]"

  - "[[08_Integration_Kafka_Redis/Redis Caching Patterns|Redis Caching Patterns]]"

  - "[[08_Integration_Kafka_Redis/Saga Pattern|Saga Pattern]]"

  - "[[06_Spring_Enterprise/Spring Transactions|Spring Transactions]]"

  - "[[06_Spring_Enterprise/Testcontainers|Testcontainers]]"

  - "[[07_Databases/Transaction Isolation|Transaction Isolation]]"

  - "[[06_Spring_Enterprise/Transaction Propagation|Transaction Propagation]]"

  - "[[12_Observability_Production/Observability Master Map|Observability Master Map]]"

---

# Payment System Design

## TL;DR

Payment system — это не «endpoint списать деньги». Это state machine вокруг денежного намерения: создать payment intent/order, безопасно вызвать PSP/acquirer, принять async webhook, зафиксировать финальный статус, сделать ledger entry, reconciliation и корректно обработать retry/refund/dispute.

Главная Senior-мысль: деньги нельзя проектировать вокруг happy path. Важнее всего не throughput, а идемпотентность, монотонные статусы, audit trail, reconciliation и умение пережить timeout в любой точке без двойного списания и без потерянного платежа.

Версия в этой заметке: Java 21+, Spring Boot 3.x/4.x, PostgreSQL, Kafka/RabbitMQ/SQS как event backbone, Redis как short TTL cache/rate-limit, PSP вроде Stripe/Adyen/PayPal/ЮKassa как external payment provider. PCI DSS и локальное регулирование затронуты на уровне архитектурных границ, не как юридическая инструкция.

---

## Mental model

Представь платежную систему как кассу в аэропорту, где покупатель оплачивает билет, но деньги физически проходят через банк, платёжного посредника, антифрод, клиринг и бухгалтерию.

Кассир не должен говорить «билет оплачен» только потому, что нажал кнопку. Он должен завести номер операции, получить подтверждение от терминала, записать чек, дождаться или позже сверить ответ банка. Если терминал завис после ввода PIN, кассир не может просто повторить списание без номера операции: возможно, деньги уже ушли, а экран не обновился.

Где метафора ломается так же, как real production:

- если покупатель дважды нажал «Оплатить», это не две покупки, если `payment_intent_id` тот же;

- если банк вернул timeout, статус не `FAILED`, а `UNKNOWN/PENDING`, пока не пришёл webhook или reconciliation;

- если webhook пришёл дважды, это не две оплаты, а повтор одного внешнего события;

- если возврат прошёл, нельзя потом принять поздний `payment_succeeded` и снова открыть заказ;

- если деньги списались у PSP, но твоя БД не записала `SUCCESS`, спасает reconciliation, а не retry вслепую;

- если бизнес-таблица `orders` говорит «оплачено», а ledger молчит, у тебя не платежная система, а источник финансового инцидента.

> [!danger] Главный сдвиг мышления

> В платежах нельзя проектировать «сделали HTTP call и получили 200». Проектируй как распределённую state machine, где каждый внешний вызов может завершиться успехом, отказом, timeout-ом или неизвестным состоянием.

---

## Как это работает внутри

### 1. Scope на собесе

Сначала жёстко фиксируй scope. Иначе разговор расползётся в банковский процессинг, бухгалтерию, фрод, валютный контроль, подписки и крипту.

| Входит в core design        | Обычно выносим отдельно               | Почему                                                    |
| --------------------------- | ------------------------------------- | --------------------------------------------------------- |
| Payment intent/order        | Full acquiring backend                | На интервью чаще ждут merchant-side payment orchestration |
| Auth/capture/refund basics  | Chargeback legal workflow             | Chargeback важен, но может быть отдельной темой           |
| PSP integration             | Own card vault/acquirer certification | Это PCI/банковская зона, не обычный backend               |
| Idempotency and retries     | Pricing/billing engine                | Billing шире: invoices, subscriptions, proration          |
| Webhooks and reconciliation | Tax/accounting compliance             | Нужны события, но не вся бухгалтерия                      |
| Ledger-style audit trail    | Core banking ledger                   | Внутренний ledger нужен, но не строим банк целиком        |
| Risk hooks                  | ML fraud platform                     | Антифрод подключаем как external decision service         |

> [!tip] Interview framing

> «Я проектирую merchant payment backend: создание payment intent, вызов PSP, обработка webhook, статусы заказа, refunds, reconciliation и audit/ledger. Карточные данные хранить не буду: использую hosted checkout/tokenization PSP, чтобы сузить PCI scope».

---

### 2. Базовые доменные понятия

| Термин             | Что означает                                       | Senior-нюанс                                               |
| ------------------ | -------------------------------------------------- | ---------------------------------------------------------- |
| Payment intent     | Намерение оплатить конкретную покупку              | Может быть создан один раз и переживать retries/UI refresh |
| Payment attempt    | Конкретная попытка провести intent через канал/PSP | У одного intent может быть несколько attempts              |
| Authorization      | Блокировка суммы на карте                          | Деньги ещё не обязательно списаны окончательно             |
| Capture            | Финальное списание ранее авторизованной суммы      | Может быть delayed/partial                                 |
| Sale               | Auth+capture одной операцией                       | Проще для e-commerce, но не всегда подходит                |
| Refund             | Возврат средств клиенту                            | Может быть full/partial и async                            |
| Void               | Отмена авторизации до capture                      | Не то же самое, что refund                                 |
| Chargeback/dispute | Оспаривание платежа клиентом/банком                | Async процесс, меняет финансовый результат позже           |
| PSP                | Payment service provider                           | Stripe/Adyen/PayPal/ЮKassa и т.д.                          |
| Merchant reference | Внутренний бизнес-ID заказа/платежа                | Часто основа idempotency key                               |
| Ledger             | Append-only журнал финансовых движений             | Не заменяется обычным статусом в `payments`                |
| Reconciliation     | Сверка твоих данных с PSP/bank reports             | Последняя линия защиты от расхождений                      |

---

### 3. Главные инварианты

| Инвариант                                | Что значит                                              | Как обеспечить                                       |
| ---------------------------------------- | ------------------------------------------------------- | ---------------------------------------------------- |
| Один заказ не должен быть оплачен дважды | Повтор клика/retry не создаёт второе списание           | Idempotency key + unique constraints + state machine |
| `ACK` клиенту не равен списанию денег    | Создание intent только стартует процесс                 | Явные статусы `PENDING/REQUIRES_ACTION/SUCCEEDED`    |
| Timeout не равен отказу                  | Внешний provider мог списать деньги, но ответ потерялся | Статус `UNKNOWN/PENDING`, webhook, reconciliation    |
| Статусы движутся монотонно               | Поздние события не откатывают финальное состояние       | Allowed transitions + versioning                     |
| Финансовые события audit-able            | Любое изменение объяснимо через журнал                  | Append-only event/ledger tables                      |
| Внешние события идемпотентны             | Один webhook можно обработать 1, 2 или 10 раз           | Store provider event id + unique index               |
| Side effects не теряются                 | События заказа/уведомлений публикуются после commit     | [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]]                                   |
| Деньги не зависят от cache               | Redis можно потерять без потери корректности            | Source of truth в DB/ledger                          |

---

### 4. High-level architecture

```mermaid

flowchart LR

  C[Client Checkout] --> API[Payment API]

  API --> ORD[Order Service]

  API --> DB[(Payment DB)]

  API --> RISK[Risk Service]

  API --> PSP[PSP Adapter]

  PSP --> EXT[Stripe Adyen PayPal]

  EXT --> WH[Webhook Receiver]

  WH --> DB

  WH --> OB[(Outbox)]

  API --> OB

  OB --> RELAY[Outbox Relay]

  RELAY --> K[(Kafka or Queue)]

  K --> ORD

  K --> NOTIF[Notification Service]

  K --> LEDGER[Ledger Consumer]

  LEDGER --> LDB[(Ledger DB)]

  EXT --> REP[PSP Reports]

  REP --> REC[Reconciliation Job]

  REC --> DB

  REC --> LDB

  DB --> OBS[Metrics Logs Traces Alerts]

```

Разделение ответственности:

| Компонент        | Роль                                        | Что важно на Senior                                 |
| ---------------- | ------------------------------------------- | --------------------------------------------------- |
| Payment API      | Принимает команды от checkout/order         | Idempotency на входе, не хранит PAN/CVV             |
| Payment DB       | Source of truth для intent/attempt/status   | Constraints важнее надежды на код                   |
| PSP Adapter      | Изолирует Stripe/Adyen/PayPal differences   | Timeout mapping, retry policy, provider idempotency |
| Webhook Receiver | Принимает async truth от PSP                | Verify signature, dedupe event id, fast ACK         |
| Outbox Relay     | Публикует доменные события после DB commit  | At-least-once publish + idempotent consumers        |
| Ledger           | Append-only финансовый журнал               | Не удалять и не переписывать деньги задним числом   |
| Reconciliation   | Сверяет provider reports с твоим состоянием | Находит lost webhook/unknown outcome                |
| Observability    | Метрики, алерты, аудит                      | Без неё payment incident не расследовать            |

> [!info] PSP как boundary

> PSP integration — это unreliable boundary. Он может вернуть 200, 4xx, 5xx, timeout, webhook позже, webhook раньше sync response, duplicate webhook, manual status change в dashboard. Дизайн должен пережить всё это.

---

### 5. Payment state machine

```mermaid

stateDiagram-v2

  [*] --> CREATED

  CREATED --> PENDING_PROVIDER: send to PSP

  PENDING_PROVIDER --> REQUIRES_ACTION: 3DS/SCA

  REQUIRES_ACTION --> PENDING_PROVIDER: customer completed action

  PENDING_PROVIDER --> AUTHORIZED: auth succeeded

  PENDING_PROVIDER --> CAPTURED: sale/capture succeeded

  AUTHORIZED --> CAPTURED: capture

  AUTHORIZED --> VOIDED: void auth

  PENDING_PROVIDER --> FAILED: provider hard decline

  PENDING_PROVIDER --> UNKNOWN: timeout/unclear response

  UNKNOWN --> CAPTURED: webhook/reconciliation success

  UNKNOWN --> FAILED: reconciliation failure

  CAPTURED --> PARTIALLY_REFUNDED: partial refund

  CAPTURED --> REFUNDED: full refund

  PARTIALLY_REFUNDED --> REFUNDED: remaining refund

  CAPTURED --> DISPUTED: chargeback opened

  DISPUTED --> CAPTURED: dispute won

  DISPUTED --> CHARGEBACK_LOST: dispute lost

  FAILED --> [*]

  VOIDED --> [*]

  REFUNDED --> [*]

  CHARGEBACK_LOST --> [*]

```

Критичные правила:

| Переход                       | Можно?                                   | Почему                                                     |
| ----------------------------- | ---------------------------------------- | ---------------------------------------------------------- |
| `CREATED -> PENDING_PROVIDER` | Да                                       | Начали внешнюю попытку                                     |
| `PENDING_PROVIDER -> UNKNOWN` | Да                                       | Timeout/ambiguous response                                 |
| `UNKNOWN -> CAPTURED`         | Да                                       | Webhook/report подтвердил успех                            |
| `UNKNOWN -> FAILED`           | Да                                       | Report подтвердил отказ/отсутствие capture                 |
| `CAPTURED -> FAILED`          | Нет                                      | Деньги уже списаны; нужен refund/chargeback                |
| `REFUNDED -> CAPTURED`        | Нет                                      | Поздний success не должен открыть закрытый платёж          |
| `FAILED -> CAPTURED`          | Только если это был soft/unknown failure | Hard decline нельзя превращать в success без новой попытки |
| `CAPTURED -> REFUNDED`        | Да                                       | Возврат — отдельная финансовая операция                    |

---

### 6. Основной happy path

```mermaid

sequenceDiagram

  participant UI as Checkout UI

  participant O as Order Service

  participant P as Payment Service

  participant DB as Payment DB

  participant PSP as PSP

  participant WH as Webhook Receiver

  participant K as Kafka

  UI->>O: Place order

  O->>P: Create payment intent(orderId, amount, currency)

  P->>DB: INSERT payment_intent + idempotency record

  P-->>O: paymentIntentId + clientSecret/redirectUrl

  UI->>P: Confirm payment(paymentIntentId)

  P->>DB: lock intent and create attempt

  P->>PSP: authorize/capture with provider idempotency key

  PSP-->>P: accepted or requires_action

  P->>DB: update attempt/status

  PSP-->>WH: payment_succeeded webhook

  WH->>DB: dedupe event + transition to CAPTURED

  WH->>K: publish PaymentCaptured via outbox

  K-->>O: mark order paid

```

Важные детали flow:

- `orderId` и `paymentIntentId` не должны подменять друг друга;

- сумма и валюта фиксируются на момент создания payment intent;

- повтор `Create payment intent` с тем же business key должен вернуть тот же intent или конфликт параметров;

- подтверждение платежа должно проверять, что сумма/валюта/order/customer не изменились;

- финальное бизнес-событие лучше публиковать после commit через outbox;

- webhook receiver должен быть быстрым: verify → persist → ACK, тяжёлую работу в async pipeline.

---

### 7. Idempotency design

Idempotency в платежах нужна на нескольких уровнях, а не только на HTTP endpoint.

| Уровень               | Ключ                                        | Что защищает                             |
| --------------------- | ------------------------------------------- | ---------------------------------------- |
| Client -> Payment API | `Idempotency-Key` или `orderId + operation` | Повтор клика/refresh/retry mobile client |
| Payment API -> PSP    | Provider idempotency key                    | Повтор внешнего вызова после timeout     |
| Webhook receiver      | Provider event id                           | Повтор webhook delivery                  |
| Message consumers     | Event id / aggregate version                | Повтор Kafka/RabbitMQ messages           |
| Refund API            | `paymentId + refundRequestId`               | Двойной refund                           |
| Ledger                | `source_event_id` unique                    | Двойная бухгалтерская запись             |

Правильная idempotency record хранит не только ключ, но и fingerprint запроса.

| Поле                       | Зачем                                                          |
| -------------------------- | -------------------------------------------------------------- |
| `idempotency_key`          | Поиск повтора                                                  |
| `operation`                | `CREATE_PAYMENT`, `CAPTURE`, `REFUND`                          |
| `request_hash`             | Защита от повторного ключа с другими параметрами               |
| `status`                   | `IN_PROGRESS`, `COMPLETED`, `FAILED_RETRYABLE`, `FAILED_FINAL` |
| `response_code`            | Что вернуть повторному клиенту                                 |
| `response_body`            | Повтор должен получить совместимый ответ                       |
| `locked_until`             | Recovery от зависшего `IN_PROGRESS`                            |
| `created_at`, `expires_at` | Retention                                                      |

Минимальный SQL:

```sql

CREATE TABLE idempotency_keys (

    idempotency_key TEXT NOT NULL,

    operation TEXT NOT NULL,

    request_hash TEXT NOT NULL,

    status TEXT NOT NULL,

    response_code INT,

    response_body JSONB,

    locked_until TIMESTAMPTZ,

    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),

    expires_at TIMESTAMPTZ NOT NULL,

    PRIMARY KEY (idempotency_key, operation)

);

```

Java/Spring sketch:

```java

package demo.payments;



import java.math.BigDecimal;

import java.util.UUID;

import org.springframework.http.HttpStatus;

import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class PaymentCommandService {

    private final IdempotencyRepository idempotency;

    private final PaymentRepository payments;



    public PaymentCommandService(IdempotencyRepository idempotency, PaymentRepository payments) {

        this.idempotency = idempotency;

        this.payments = payments;

    }



    @Transactional

    public PaymentResponse createPayment(String key, CreatePaymentRequest request) {

        String hash = request.stableHash();

        IdempotencyRecord record = idempotency.tryStart(key, "CREATE_PAYMENT", hash)

                .orElseGet(() -> idempotency.getExisting(key, "CREATE_PAYMENT", hash));



        if (record.completed()) {

            return record.responseAs(PaymentResponse.class);

        }

        if (!record.requestHash().equals(hash)) {

            throw new IllegalArgumentException("Idempotency key reused with different payload");

        }



        Payment payment = payments.create(request.orderId(), request.amount(), request.currency());

        PaymentResponse response = new PaymentResponse(payment.id(), payment.status());

        idempotency.complete(key, "CREATE_PAYMENT", HttpStatus.OK.value(), response);

        return response;

    }

}



record CreatePaymentRequest(UUID orderId, BigDecimal amount, String currency) {

    String stableHash() {

        return orderId + ":" + amount.stripTrailingZeros().toPlainString() + ":" + currency;

    }

}

record PaymentResponse(UUID paymentId, String status) {}

```

> [!danger] Частая ошибка

> `Idempotency-Key` без `request_hash` опасен. Клиент может случайно переиспользовать ключ для другой суммы, и система вернёт старый успешный ответ для нового бизнес-смысла.

---

### 8. Database model

Базовая модель для merchant-side payment service:

| Таблица                | Назначение                       | Ключевые поля                                                                |
| ---------------------- | -------------------------------- | ---------------------------------------------------------------------------- |
| `payment_intents`      | Логическая операция оплаты       | `id`, `order_id`, `customer_id`, `amount`, `currency`, `status`, `version`   |
| `payment_attempts`     | Попытки через PSP/payment method | `id`, `intent_id`, `provider`, `provider_payment_id`, `status`, `error_code` |
| `payment_events`       | История доменных изменений       | `id`, `intent_id`, `event_type`, `payload`, `created_at`                     |
| `provider_events`      | Принятые webhooks                | `provider`, `event_id`, `payload`, `received_at`, `processed_at`             |
| `refunds`              | Возвраты                         | `id`, `payment_id`, `amount`, `currency`, `status`, `request_id`             |
| `ledger_entries`       | Append-only финансовые записи    | `id`, `account`, `direction`, `amount`, `currency`, `source_event_id`        |
| `outbox_events`        | Публикация после commit          | `id`, `aggregate_id`, `event_type`, `payload`, `published_at`                |
| `reconciliation_items` | Расхождения со стороны PSP       | `id`, `provider`, `external_id`, `issue_type`, `status`                      |

Пример constraints:

```sql

CREATE TABLE payment_intents (

    id UUID PRIMARY KEY,

    order_id UUID NOT NULL,

    customer_id UUID NOT NULL,

    amount NUMERIC(19, 4) NOT NULL CHECK (amount > 0),

    currency CHAR(3) NOT NULL,

    status TEXT NOT NULL,

    version BIGINT NOT NULL DEFAULT 0,

    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),

    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),

    UNIQUE (order_id)

);



CREATE TABLE provider_events (

    provider TEXT NOT NULL,

    event_id TEXT NOT NULL,

    payload JSONB NOT NULL,

    received_at TIMESTAMPTZ NOT NULL DEFAULT now(),

    processed_at TIMESTAMPTZ,

    PRIMARY KEY (provider, event_id)

);



CREATE TABLE ledger_entries (

    id UUID PRIMARY KEY,

    source_event_id UUID NOT NULL,

    account TEXT NOT NULL,

    direction TEXT NOT NULL CHECK (direction IN ('DEBIT', 'CREDIT')),

    amount NUMERIC(19, 4) NOT NULL CHECK (amount > 0),

    currency CHAR(3) NOT NULL,

    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),

    UNIQUE (source_event_id, account, direction)

);

```

> [!tip] Money type

> В Java для денег используй `BigDecimal` или integer minor units (`long cents`). Не используй `double/float`. В БД — `NUMERIC` или minor units, но не floating point.

---

### 9. Ledger: почему статус платежа недостаточен

Статус `CAPTURED` отвечает на вопрос «что сейчас с платежом». Ledger отвечает на вопрос «какие финансовые движения произошли и почему».

| Ситуация        | Статус payment             | Ledger effect                                                             |
| --------------- | -------------------------- | ------------------------------------------------------------------------- |
| Capture 100 EUR | `CAPTURED`                 | `customer_cash +100`, `merchant_receivable +100` или аналогичные accounts |
| Refund 30 EUR   | `PARTIALLY_REFUNDED`       | обратная запись на 30 EUR                                                 |
| Full refund     | `REFUNDED`                 | суммарные refund entries равны capture amount                             |
| Chargeback lost | `CHARGEBACK_LOST`          | отдельная запись chargeback/fee                                           |
| PSP fee         | статус платежа не меняется | отдельная fee entry                                                       |

Senior-позиция: ledger append-only. Если ошибка в записи — создаётся корректирующая запись, а не `UPDATE amount = ...` задним числом.

Минимальный сервис записи ledger:

```java

package demo.payments;



import java.math.BigDecimal;

import java.util.UUID;

import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class LedgerService {

    private final LedgerRepository ledger;



    public LedgerService(LedgerRepository ledger) {

        this.ledger = ledger;

    }



    @Transactional

    public void recordCapture(UUID sourceEventId, BigDecimal amount, String currency) {

        ledger.insertIfAbsent(sourceEventId, "PAYMENTS_CLEARING", "DEBIT", amount, currency);

        ledger.insertIfAbsent(sourceEventId, "MERCHANT_BALANCE", "CREDIT", amount, currency);

    }

}

```

---

### 10. Webhooks

Webhook — это часто более авторитетный сигнал, чем sync response API call. Но webhook delivery обычно at-least-once.

Правильный webhook receiver:

1. Принимает raw body.

2. Проверяет signature/timestamp.

3. Пишет `provider_events` с unique `(provider, event_id)`.

4. Быстро отдаёт 2xx, если событие сохранено или уже было принято.

5. Обрабатывает событие async или коротко внутри transaction.

6. Делает transition только если он допустим.

7. Пишет outbox event для order/notification/ledger.

```mermaid

sequenceDiagram

  participant PSP as PSP

  participant WH as Webhook Receiver

  participant DB as DB

  participant OB as Outbox

  participant W as Worker

  PSP->>WH: POST webhook raw body + signature

  WH->>WH: verify signature and timestamp

  WH->>DB: INSERT provider_event unique(provider,event_id)

  alt duplicate

    WH-->>PSP: 200 already accepted

  else new event

    WH->>OB: INSERT ProviderEventReceived

    WH-->>PSP: 200 accepted

    OB->>W: process event

    W->>DB: transition payment + ledger/outbox

  end

```

```java

package demo.payments;



import java.util.UUID;

import org.springframework.dao.DuplicateKeyException;

import org.springframework.http.ResponseEntity;

import org.springframework.web.bind.annotation.PostMapping;

import org.springframework.web.bind.annotation.RequestBody;

import org.springframework.web.bind.annotation.RequestHeader;

import org.springframework.web.bind.annotation.RestController;



@RestController

class PaymentWebhookController {

    private final WebhookVerifier verifier;

    private final ProviderEventRepository events;



    PaymentWebhookController(WebhookVerifier verifier, ProviderEventRepository events) {

        this.verifier = verifier;

        this.events = events;

    }



    @PostMapping("/webhooks/payments/stripe")

    ResponseEntity<Void> stripe(@RequestBody String rawBody,

                                @RequestHeader("Stripe-Signature") String signature) {

        ProviderEvent event = verifier.verifyStripe(rawBody, signature);

        try {

            events.save("stripe", event.id(), rawBody);

        } catch (DuplicateKeyException duplicate) {

            return ResponseEntity.ok().build();

        }

        return ResponseEntity.ok().build();

    }

}



record ProviderEvent(String id, String type, UUID paymentId) {}

```

> [!danger] Не делай так

> Не отвечай webhook-у `200 OK` до записи события в durable storage. Иначе provider считает событие доставленным, а твоя система потеряет его при crash.

---

### 11. Retry, timeout, backoff

В платежах retry не должен быть «пока не получится». Retry должен быть привязан к идемпотентности и классификации ошибок.

| Ошибка              | Что делать                                                | Почему                                           |
| ------------------- | --------------------------------------------------------- | ------------------------------------------------ |
| Network timeout     | Retry with same provider idempotency key или mark UNKNOWN | Результат неизвестен                             |
| HTTP 500/503 от PSP | Retry with backoff+jitter                                 | Обычно transient                                 |
| HTTP 429            | Backoff по provider policy                                | Иначе усиление rate limit                        |
| Card declined       | Не retry автоматически                                    | Это business failure                             |
| Insufficient funds  | Не retry сразу                                            | Может быть повторная попытка пользователем позже |
| 3DS required        | Перевести в `REQUIRES_ACTION`                             | Нужен action пользователя                        |
| Duplicate request   | Вернуть previous response                                 | Идемпотентность                                  |
| Fraud rejected      | Final failure или manual review                           | Автоматический retry опасен                      |

Связка с [[08_Integration_Kafka_Redis/Circuit Breaker Retry Timeout Backoff|Circuit Breaker Retry Timeout Backoff]]:

| Механизм        | В платежах нужен для                      | Осторожность                           |
| --------------- | ----------------------------------------- | -------------------------------------- |
| Timeout         | Не держать threads/connections бесконечно | Timeout не значит failed payment       |
| Retry           | Пережить transient PSP/API failures       | Только с idempotency key               |
| Backoff+jitter  | Не устроить retry storm                   | Нужен retry budget                     |
| Circuit breaker | Быстро перестать долбить падающий PSP     | Может перевести flow в degraded mode   |
| Bulkhead        | Отделить PSP pool от основного API        | Иначе payment outage съест весь сервис |

---

### 12. Auth/capture vs sale

| Flow                 | Когда использовать                  | Trade-off                            |
| -------------------- | ----------------------------------- | ------------------------------------ |
| Sale/Auth+Capture    | Цифровой товар, мгновенная доставка | Просто, но refund нужен при отмене   |
| Auth then Capture    | Отели, доставка, marketplace        | Можно списать позже, но auth expires |
| Partial Capture      | Заказ частично выполнен             | Сложная ledger/refund логика         |
| Void Auth            | Отмена до списания                  | Быстрее и чище, чем refund           |
| Refund after Capture | Деньги уже списаны                  | Комиссии/сроки/частичные возвраты    |

Для booking/e-commerce часто правильный flow: authorize на reservation, capture при подтверждении/отгрузке, void при отмене до capture. См. [[09_System_Design/Booking System Design|Booking System Design]].

---

### 13. Security, PCI и tokenization

Backend-разработчик должен уметь провести архитектурную границу PCI scope.

| Решение                    | PCI scope                      | Комментарий                                                         |
| -------------------------- | ------------------------------ | ------------------------------------------------------------------- |
| Hosted checkout PSP        | Минимальный                    | Клиент вводит карту на стороне PSP                                  |
| PSP Elements/tokenization  | Ниже, чем raw card data        | Карта уходит напрямую PSP, backend получает token/payment method id |
| Raw PAN/CVV через backend  | Максимальный                   | Обычно не надо без сильной причины и сертификации                   |
| Хранить CVV                | Нельзя в нормальном card flow  | Критический красный флаг                                            |
| Хранить last4/brand/expiry | Обычно допустимо при контролях | Это metadata, не секрет как CVV/PAN                                 |

Security checklist:

| Риск                             | Защита                                                   |
| -------------------------------- | -------------------------------------------------------- |
| Подмена webhook                  | Signature verification + timestamp tolerance             |
| Replay webhook                   | Store event id + signature timestamp window              |
| Утечка PAN/CVV                   | Не принимать raw card data; tokenization/hosted checkout |
| Подмена суммы                    | Amount/currency фиксируются server-side                  |
| Client меняет orderId/customerId | Server-side ownership check                              |
| SSRF через provider callback URL | Allowlist/static webhook endpoints                       |
| PII в логах                      | Redaction, structured logging, no raw payload secrets    |
| Fraud                            | Risk scoring, velocity limits, manual review             |

> [!danger] Senior red flag

> Если кандидат предлагает «просто отправлять номер карты на наш backend и хранить в БД encrypted», это почти всегда плохой ответ для обычного Java backend system design. Правильнее сузить PCI scope через PSP tokenization/hosted checkout.

---

### 14. Reconciliation

Reconciliation — это сверка твоего source of truth с PSP/bank reports. Она нужна, потому что webhook может потеряться, sync response может быть timeout, ручное действие может произойти в provider dashboard, а provider settlement может отличаться от твоих ожиданий.

| Тип расхождения                      | Пример                            | Действие                                   |
| ------------------------------------ | --------------------------------- | ------------------------------------------ |
| PSP success, у нас pending           | Webhook потерялся                 | Перевести в success, создать ledger/outbox |
| PSP failed, у нас pending/unknown    | Финальный отказ                   | Перевести в failed                         |
| У нас captured, PSP не знает payment | Баг интеграции/не тот provider id | Incident/manual review                     |
| PSP refunded, у нас captured         | Manual refund в dashboard         | Создать refund record/ledger               |
| Amount mismatch                      | У нас 100, PSP 10                 | Critical incident                          |
| Fee mismatch                         | Комиссия отличается               | Accounting adjustment                      |

```mermaid

flowchart TD

  A[Download PSP settlement/report] --> B[Normalize provider rows]

  B --> C[Match by provider_payment_id or merchant_reference]

  C --> D{Matched?}

  D -->|No| E[Create reconciliation issue]

  D -->|Yes| F{Status and amount equal?}

  F -->|Yes| G[Mark reconciled]

  F -->|No| H[Apply allowed correction or open incident]

  H --> I[Ledger adjustment if needed]

```

> [!tip] Собеседовательский сигнал

> Фраза «если webhook не пришёл, reconciliation это найдёт» резко поднимает уровень ответа. Это отличает payment design от обычного CRUD+queue.

---

### 15. Capacity estimation

Платежные системы часто сложнее по correctness, чем по QPS. Но estimate всё равно нужен.

Пример: 5 млн заказов в день, 30% оплачиваются онлайн, peak factor 5.

| Метрика                   |               Расчёт |    Значение |
| ------------------------- | -------------------: | ----------: |
| Payments/day              |   `5_000_000 * 0.30` | `1_500_000` |
| Avg TPS                   | `1_500_000 / 86_400` |   `~17 TPS` |
| Peak TPS                  |             `17 * 5` |   `~85 TPS` |
| Webhooks/day              |       `payments * 2` | `3_000_000` |
| Webhook avg TPS           | `3_000_000 / 86_400` |   `~35 TPS` |
| Attempts/day with retries |     `payments * 1.2` | `1_800_000` |
| Ledger entries/day        |      `captured * 2+` |       `3M+` |

На интервью важно сказать: «QPS не выглядит огромным, поэтому главный риск — correctness, provider limits, reconciliation и operational safety. Масштабирование всё равно делаем горизонтально, но деньги защищаем constraints/state machine/idempotency».

---

### 16. Observability

Платежи требуют бизнес-метрик, а не только CPU/RAM.

| Метрика                                  | Почему важна                          |
| ---------------------------------------- | ------------------------------------- |
| `payment_intent_created_total`           | Входящий объём                        |
| `payment_authorization_success_rate`     | Конверсия и health provider           |
| `payment_unknown_total`                  | Timeout/ambiguous outcomes            |
| `webhook_duplicate_total`                | Нормально до порога, но всплеск важен |
| `webhook_signature_failed_total`         | Security сигнал                       |
| `payment_state_transition_invalid_total` | Поздние/битые события                 |
| `reconciliation_mismatch_total`          | Финансовый риск                       |
| `refund_failure_total`                   | Support/finance incident              |
| `provider_latency_seconds`               | PSP health                            |
| `idempotency_conflict_total`             | Клиентские/интеграционные баги        |
| `ledger_duplicate_prevented_total`       | Идемпотентность consumer-ов           |

Логи должны содержать correlation IDs:

| ID                    | Зачем                  |
| --------------------- | ---------------------- |
| `order_id`            | Бизнес-трассировка     |
| `payment_intent_id`   | Внутренний aggregate   |
| `payment_attempt_id`  | Конкретная попытка     |
| `provider_payment_id` | Разговор с PSP support |
| `provider_event_id`   | Webhook dedupe         |
| `idempotency_key`     | Retry/debug клиента    |
| `trace_id`            | Distributed tracing    |

---

## Senior answer (30-60 секунд на собесе)

Payment system я бы проектировал как state machine вокруг payment intent, а не как синхронный endpoint списания. Core flow: order создаёт payment intent, payment service фиксирует его в БД с idempotency key, вызывает PSP через adapter, принимает webhook, монотонно обновляет статус, пишет ledger/outbox event и потом сверяет состояние через reconciliation.

В production это нужно, потому что любой внешний вызов может завершиться timeout-ом, webhook может прийти дважды или позже sync response, клиент может нажать кнопку два раза, а provider может подтвердить платёж после локального сбоя. Поэтому главные механизмы — idempotency на входе и при вызове PSP, unique constraints, allowed state transitions, webhook dedupe, append-only ledger, retries with backoff и reconciliation.

Ломается система обычно на трактовке timeout как failure, отсутствии request fingerprint у idempotency key, обработке webhook без dedupe, публикации событий до commit, хранении денег только в статусе заказа и отсутствии reconciliation. Trade-off: правильная платежная система сложнее и медленнее простого CRUD, зато она расследуема и не портит деньги. Не стоит самим хранить card data или строить acquiring, если можно использовать hosted checkout/tokenization PSP.

---

## Production case

Симптом: после релиза checkout у части пользователей появились двойные списания. Support видел два успешных платежа по одному заказу. Order service показывал один заказ `PAID`, но PSP dashboard показывал две разные successful charges.

Первичная гипотеза: пользователь дважды нажал кнопку. Потом проверили client logs и увидели, что часть запросов действительно повторялась из-за mobile timeout. Но это не должно было создавать два списания.

Как проверяли:

- нашли `order_id`, `payment_intent_id`, `provider_payment_id` по support tickets;

- проверили access logs: два `POST /payments/confirm` с одинаковым order, но разными generated attempt IDs;

- проверили PSP requests: в обоих внешних вызовах idempotency key был разный UUID;

- проверили БД: unique constraint был только на `payment_intents(order_id)`, но `payment_attempts` позволял несколько active attempts;

- проверили webhook events: оба provider events были валидные и оба перевели локальный status в `CAPTURED`, второй transition был молча проигнорирован order service, но деньги уже списались.

Root cause: idempotency была реализована только на `createPaymentIntent`, но не на `confirm/capture`. При retry confirm сервис создавал новую payment attempt и новый provider idempotency key. PSP честно провёл две разные операции, потому что для него это были разные requests.

Фикс:

1. Для `confirm` ввели stable operation key: `payment_intent_id + operation + amount + currency`.

2. Provider idempotency key стали строить из внутреннего operation id, а не генерировать random UUID на каждую попытку.

3. Добавили unique constraint на active capture per intent.

4. Добавили state transition guard: из `CAPTURED` повторный capture event не создаёт новый ledger effect.

5. Добавили ledger unique constraint по `source_event_id`.

6. Добавили reconciliation job, который нашёл все двойные списания за период.

7. Для affected users запустили refund workflow.

Упрощённый фикс на уровне БД:

```sql

CREATE UNIQUE INDEX ux_payment_attempt_capture_once

ON payment_attempts(intent_id, operation)

WHERE operation = 'CAPTURE' AND status IN ('PENDING', 'SUCCEEDED', 'UNKNOWN');

```

Упрощённый Java guard:

```java

package demo.payments;



import java.util.EnumSet;

import java.util.UUID;

import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class PaymentStateService {

    private static final EnumSet<PaymentStatus> FINAL_STATUSES =

            EnumSet.of(PaymentStatus.CAPTURED, PaymentStatus.REFUNDED, PaymentStatus.CHARGEBACK_LOST);



    private final PaymentRepository payments;



    public PaymentStateService(PaymentRepository payments) {

        this.payments = payments;

    }



    @Transactional

    public void markCaptured(UUID paymentId, UUID sourceEventId) {

        Payment payment = payments.lockById(paymentId);

        if (payment.status() == PaymentStatus.CAPTURED) {

            return;

        }

        if (FINAL_STATUSES.contains(payment.status())) {

            throw new IllegalStateException("Invalid late capture for " + payment.status());

        }

        payments.transition(paymentId, PaymentStatus.CAPTURED, sourceEventId);

    }

}



enum PaymentStatus { CREATED, PENDING_PROVIDER, UNKNOWN, FAILED, CAPTURED, REFUNDED, CHARGEBACK_LOST }

```

Как предотвратили повтор:

- добавили integration tests на double-click, HTTP timeout, duplicate webhook, late webhook;

- добавили contract test для PSP adapter: retry обязан использовать тот же provider idempotency key;

- добавили алерт `same_order_multiple_successful_provider_payment_ids > 0`;

- добавили runbook для reconciliation/refund;

- запретили random provider idempotency key в capture/refund flow на code review.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **Timeout — это unknown, а не failure.**

   Middle часто пишет `catch TimeoutException -> FAILED`. Senior оставляет `UNKNOWN/PENDING`, ждёт webhook/report и не делает второй charge без idempotency.

2. **Idempotency должна покрывать каждую money-moving operation.**

   `createPaymentIntent` недостаточно. Нужны отдельные ключи для confirm/capture/refund/webhook/ledger/event consumers.

3. **Webhook может прийти до sync response, дважды или сильно позже.**

   Поэтому обработчик не должен зависеть от «мы уже знаем provider id из sync response» и должен иметь dedupe по provider event id.

4. **Статус payment и ledger — разные уровни истины.**

   Статус нужен для продукта, ledger — для финансового аудита. `UPDATE payments SET status='PAID'` не заменяет append-only финансовые записи.

5. **PSP idempotency key не равен внутренней идемпотентности.**

   PSP защитит только свой API call. Он не защитит order status, ledger, Kafka consumers, webhook processing и refund workflow внутри твоей системы.

6. **Retry без классификации ошибок опасен.**

   Retriable technical error и hard business decline — разные вещи. Автоматически retry-ить `card_declined` или fraud rejection нельзя.

7. **Reconciliation — обязательная часть дизайна, а не ops-дополнение.**

   Даже если webhooks работают, всё равно нужны reports и сверка. Деньги должны сходиться не «по логам», а по отдельному процессу.

8. **PCI scope — архитектурное решение.**

   Senior сразу предлагает hosted checkout/tokenization и не тащит PAN/CVV в backend без необходимости.

---

## Типичные ошибки и антипаттерны

### 1. Генерировать новый provider idempotency key на каждый retry

Плохо:

```java

package demo.payments;



import java.util.UUID;



class BadPspClient {

    void capture(Payment payment) {

        String key = UUID.randomUUID().toString();

        // PSP sees every retry as a new money-moving request

        sendCapture(payment, key);

    }



    void sendCapture(Payment payment, String idempotencyKey) {

        // HTTP call

    }

}

```

Почему ломается: retry после timeout превращается в новую операцию для PSP. Это прямой путь к двойному списанию.

Лучше:

```java

package demo.payments;



class GoodPspClient {

    void capture(Payment payment) {

        String key = "capture:" + payment.id() + ":" + payment.amountMinor() + ":" + payment.currency();

        sendCapture(payment, key);

    }



    void sendCapture(Payment payment, String idempotencyKey) {

        // HTTP call with stable provider idempotency key

    }

}

```

---

### 2. Считать timeout отказом

Плохо:

```java

package demo.payments;



class BadPaymentService {

    PaymentStatus map(Exception e) {

        if (e instanceof java.net.SocketTimeoutException) {

            return PaymentStatus.FAILED;

        }

        return PaymentStatus.FAILED;

    }

}

```

Почему ломается: provider мог списать деньги, но ответ потерялся. Если локально поставить `FAILED`, пользователь попробует снова и может получить двойное списание.

Лучше:

```java

package demo.payments;



class GoodPaymentService {

    PaymentStatus map(Exception e) {

        if (e instanceof java.net.SocketTimeoutException) {

            return PaymentStatus.UNKNOWN;

        }

        return PaymentStatus.FAILED;

    }

}

```

---

### 3. Обрабатывать webhook без unique provider event id

Плохо:

```java

package demo.payments;



class BadWebhookHandler {

    void handle(ProviderEvent event) {

        markPaymentCaptured(event.paymentId());

        createLedgerEntry(event.paymentId());

    }



    void markPaymentCaptured(java.util.UUID paymentId) {}

    void createLedgerEntry(java.util.UUID paymentId) {}

}

```

Почему ломается: provider может доставить webhook повторно. Без dedupe второй webhook создаст повторный side effect.

Лучше: сначала записать provider event в таблицу с unique key, а ledger делать идемпотентным по `source_event_id`.

```sql

CREATE TABLE processed_provider_events (

    provider TEXT NOT NULL,

    event_id TEXT NOT NULL,

    processed_at TIMESTAMPTZ NOT NULL DEFAULT now(),

    PRIMARY KEY (provider, event_id)

);

```

---

### 4. Публиковать `PaymentSucceeded` до commit

Плохо:

```java

package demo.payments;



class BadPaymentPublisher {

    void markPaid(Payment payment, EventBus bus, PaymentRepository repo) {

        bus.publish(new PaymentSucceeded(payment.id()));

        repo.save(payment.captured());

    }

}

```

Почему ломается: event ушёл, order стал `PAID`, но DB transaction платежа откатилась. Получится split-brain между order и payment.

Лучше: писать outbox в той же transaction, публиковать отдельно.

```java

package demo.payments;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

class GoodPaymentPublisher {

    private final PaymentRepository repo;

    private final OutboxRepository outbox;



    GoodPaymentPublisher(PaymentRepository repo, OutboxRepository outbox) {

        this.repo = repo;

        this.outbox = outbox;

    }



    @Transactional

    void markPaid(Payment payment) {

        repo.save(payment.captured());

        outbox.add("PaymentSucceeded", payment.id());

    }

}

```

---

### 5. Денежные суммы через `double`

Плохо:

```java

package demo.payments;



class BadMoney {

    double amount = 10.10;

}

```

Почему ломается: binary floating point даёт ошибки округления. В платежах это недопустимо.

Лучше:

```java

package demo.payments;



import java.math.BigDecimal;



record Money(BigDecimal amount, String currency) {

    Money {

        amount = amount.stripTrailingZeros();

    }

}

```

Или integer minor units:

```java

package demo.payments;



record MoneyMinor(long minorUnits, String currency) {}

```

---

### 6. Верить клиентской сумме

Плохо:

```java

package demo.payments;



record ConfirmRequest(String orderId, long amountFromClient) {}

```

Почему ломается: клиент может подменить сумму. Payment service должен брать amount/currency из server-side order snapshot/payment intent.

Правильно: client передаёт `paymentIntentId`, а backend сам читает сумму из БД.

---

### 7. Хранить raw card data

Плохо:

```sql

CREATE TABLE cards (

    id UUID PRIMARY KEY,

    pan TEXT NOT NULL,

    cvv TEXT NOT NULL,

    expires_at TEXT NOT NULL

);

```

Почему ломается: это резко расширяет PCI scope и хранение CVV является красным флагом. Для обычного backend дизайна используй PSP tokenization/hosted checkout.

---

## Практика руками

1. **Сделать state machine для payment intent.**

   Реализуй enum статусов и таблицу allowed transitions. Напиши unit tests: `PENDING -> CAPTURED` можно, `CAPTURED -> FAILED` нельзя, duplicate `CAPTURED` idempotent.

2. **Сделать idempotent create payment API.**

   Spring Boot endpoint принимает `Idempotency-Key`, сохраняет request hash и response. Проверка: два одинаковых запроса возвращают один `paymentId`; тот же ключ с другой суммой даёт `409 Conflict`.

3. **Сделать webhook dedupe.**

   Endpoint принимает `provider_event_id`; таблица с unique `(provider,event_id)`. Проверка: один webhook отправить 5 раз, ledger entry появляется один раз.

4. **Смоделировать timeout как UNKNOWN.**

   WireMock/Testcontainers mock PSP: первый capture timeout, затем webhook success. Проверка: payment сначала `UNKNOWN`, потом `CAPTURED`, второго provider call нет без stable idempotency key.

5. **Сделать outbox для `PaymentCaptured`.**

   В одной transaction меняй payment status и добавляй outbox event. Отдельный worker публикует в Kafka/Rabbit. Проверка: crash между commit и publish не теряет event.

6. **Сделать reconciliation job.**

   Импорт CSV/JSON отчёта PSP, сравнение по `provider_payment_id`. Проверка: PSP success + local pending создаёт reconciliation issue или корректно переводит статус.

7. **Нагрузочный тест на duplicate click.**

   k6/JMeter: 100 параллельных одинаковых `confirm` с одним ключом. Проверка: один provider call, один capture, один ledger effect.

---

## Interview questions

1. Что ты проектируешь: payment gateway, payment service merchant-а, billing system или ledger? Чем они отличаются?

2. Почему в платежах timeout нельзя сразу считать failure?

3. Как бы ты спроектировал idempotency для `POST /payments` и `POST /payments/{id}/capture`?

4. Почему одного `order_id` недостаточно для всех idempotency keys?

5. Чем payment intent отличается от payment attempt?

6. Как обработать duplicate webhook от PSP?

7. Что делать, если webhook `payment_succeeded` пришёл после локального `FAILED`?

8. Что делать, если PSP списал деньги, а твоя БД упала до записи success?

9. Почему нужен reconciliation, если есть webhooks?

10. Где должна фиксироваться сумма платежа: на клиенте, в order service или в payment service?

11. Как проектировать refunds, чтобы не вернуть деньги дважды?

12. Почему ledger лучше делать append-only?

13. Как связать payment service и order service без distributed transaction?

14. Какой isolation level нужен для confirm/capture операции?

15. Чем auth/capture отличается от sale?

16. Какой retry policy безопасен для PSP call?

17. Как бы ты сузил PCI scope?

18. Какие метрики должны быть у payment service?

19. Как разруливать частичные refunds и chargebacks?

20. Как тестировать double-click и retry после timeout?

---

## 50 follow-up questions

1. Почему idempotency key должен быть scoped по operation?

2. Что будет, если один и тот же idempotency key пришёл с другой суммой?

3. Где хранить response для повторного idempotent request?

4. Что делать с idempotency record в статусе `IN_PROGRESS`, если pod умер?

5. Какой TTL выбрать для idempotency keys?

6. Почему Redis недостаточен как единственное хранилище idempotency для денег?

7. Как отличить retryable PSP error от final decline?

8. Почему нельзя автоматически retry-ить `card_declined`?

9. Что делать, если provider вернул `500`, но потом прислал success webhook?

10. Что делать, если provider вернул success, а webhook не пришёл?

11. Как обработать webhook, который пришёл раньше, чем sync response сохранил provider id?

12. Как связать provider event с local payment, если provider id ещё неизвестен?

13. Почему webhook handler должен сохранять raw payload?

14. Что логировать для расследования payment incident?

15. Какие поля нельзя логировать?

16. Как защититься от replay webhook attack?

17. Что делать, если webhook signature verification временно ломается из-за clock skew?

18. Почему надо проверять currency вместе с amount?

19. Почему `BigDecimal.equals()` может быть опасен для сравнения денег?

20. Как нормализовать деньги при `10.0` vs `10.00`?

21. Что делать, если order amount изменился после создания payment intent?

22. Можно ли иметь несколько payment intents на один order?

23. Когда допустимы multiple attempts внутри одного intent?

24. Как не дать двум attempts одновременно уйти в PSP?

25. Где использовать pessimistic lock, а где optimistic version?

26. Чем `SELECT FOR UPDATE` полезен в capture flow?

27. Как не получить deadlock при массовой обработке refunds?

28. Почему ledger entry должен иметь `source_event_id`?

29. Что такое double-entry ledger и нужен ли он merchant payment service?

30. Как хранить provider fees?

31. Как обработать partial capture?

32. Как обработать auth expiration?

33. Чем void отличается от refund?

34. Что делать, если refund succeeded у PSP, но локальная БД упала?

35. Как reconciliation исправляет lost webhook?

36. Какие reconciliation mismatches можно исправлять автоматически?

37. Какие mismatches должны идти в manual review?

38. Как проектировать multi-provider fallback?

39. Почему automatic fallback на второго PSP может создать двойное списание?

40. Что такое 3DS/SCA на архитектурном уровне?

41. Как хранить payment method token?

42. Почему нельзя хранить CVV?

43. Как rate limit влияет на платежный checkout?

44. Как circuit breaker должен менять user experience?

45. Что делать при PSP outage: fail closed или degrade?

46. Как проектировать payment admin operations?

47. Как защитить manual refund endpoint?

48. Какие тесты должны быть в CI для payment service?

49. Какие алерты должны будить on-call ночью?

50. Как объяснить бизнесу разницу между `payment accepted`, `authorized`, `captured`, `settled`?

---

## Шпаргалка на 30 секунд

- Payment design = state machine + idempotency + webhook dedupe + ledger + reconciliation.

- Timeout от PSP = `UNKNOWN/PENDING`, не `FAILED`.

- Idempotency нужна на create/confirm/capture/refund/webhook/consumer/ledger, не только на API.

- Provider webhook at-least-once: verify signature, store event id, process idempotently.

- Деньги не живут в Redis и не в одном `orders.status`; source of truth — DB + append-only ledger/audit.

- Не храни raw card data; используй hosted checkout/tokenization, чтобы сузить PCI scope.

- Outbox нужен для связи payment DB commit и событий в order/notification/ledger.

- Reconciliation — обязательный safety net, потому что webhooks и sync responses не идеальны.

---

## Что почитать дальше

1. [Stripe Docs — Idempotent requests](https://docs.stripe.com/api/idempotent_requests) — official reference по idempotency key и безопасным retry для create/update API.

2. [Stripe Docs — PaymentIntents API](https://docs.stripe.com/payments/payment-intents) — хорошая модель payment intent как long-lived state machine вокруг оплаты.

3. [Stripe Blog — Designing robust and predictable APIs with idempotency](https://stripe.com/blog/idempotency) — классика про failure modes и почему idempotency решает distributed state inconsistency.

4. [Adyen Docs — API idempotency](https://docs.adyen.com/development-resources/api-idempotency) — полезно сравнить подход PSP к повторным payment calls после timeout.

5. [PayPal Docs — Idempotency / PayPal-Request-Id](https://developer.paypal.com/api/rest/reference/idempotency/) — пример provider-specific idempotency через request header.

6. [PCI Security Standards Council — PCI DSS](https://www.pcisecuritystandards.org/standards/pci-dss/) — official baseline для понимания cardholder data security и почему raw card data нельзя тащить в обычный backend.

7. [The Pragmatic Engineer — Designing a Payment System](https://newsletter.pragmaticengineer.com/p/designing-a-payment-system) — хороший system design разбор с фокусом на correctness, а не только на QPS.

8. [Microservices.io — Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html) — нужен для безопасной публикации `PaymentCaptured` после DB commit.

9. [Хабр — Стажёр Вася и его истории об идемпотентности API](https://habr.com/ru/companies/yandex/articles/442762/) — русскоязычный материал от Яндекса про реальные проблемы идемпотентности распределённых API.

10. [Хабр — Как сделать хорошую интеграцию? Часть 2](https://habr.com/ru/companies/oleg-bunin/articles/538156/) — практичный русский разбор идемпотентных операций и интеграций, применимо к платежам.

11. [Хабр — Идемпотентность: искусство не менять мир дважды](https://habr.com/ru/articles/868382/) — простой повтор идей про idempotency keys и защиту от повторных действий.

12. [YouTube — System Design: Payment Gateway](https://www.youtube.com/watch?v=shipSEFMzHs) — англоязычный разбор payment gateway с auth/capture и idempotency flow.

13. [YouTube — Designing Idempotent API Endpoints for Payments at Stripe](https://www.youtube.com/watch?v=J2IcD9FZvZU) — полезный визуальный разбор idempotency в стиле Stripe.

14. [YouTube — Designing a Payment Service](https://www.youtube.com/watch?v=n-R2JX9KwhQ) — русскоязычный system design разбор платежного сервиса уровня Stripe.

---

## Недостающие смежные темы

- Idempotency Deep Dive — нужна отдельная заметка под request fingerprint, in-progress lock, stale locks, idempotent consumers и response replay.

- Ledger Basics for Backend — payment status и accounting ledger часто путают; это отдельный Senior-level пласт.

- Fraud Detection System Design — velocity rules, risk scoring, manual review и false positives выходят за рамки payment core.

- Billing System Design — invoices, subscriptions, proration, retries, dunning и revenue recognition шире, чем разовый payment flow.

- PCI DSS for Backend Engineers — практические границы cardholder data, tokenization, logging, encryption, access control.

- Webhook Reliability — signature verification, dedupe, replay protection, ordering, retries и DLQ встречаются не только в платежах.

- Reconciliation Jobs — сверка provider reports, settlement, mismatch workflow и manual resolution заслуживают отдельной заметки.

- Multi-provider Payment Routing — fallback, cost routing, regional routing и риск double charge требуют отдельного дизайна.
