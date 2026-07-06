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

  - "[[08_Integration_Kafka_Redis/Kafka Master Map|Kafka Master Map]]"

  - "[[08_Integration_Kafka_Redis/Kafka Delivery Semantics|Kafka Delivery Semantics]]"

  - "[[08_Integration_Kafka_Redis/Kafka Idempotency|Kafka Idempotency]]"

  - "[[08_Integration_Kafka_Redis/Kafka Offsets|Kafka Offsets]]"

  - "[[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]]"

  - "[[08_Integration_Kafka_Redis/RabbitMQ Basics|RabbitMQ Basics]]"

  - "[[08_Integration_Kafka_Redis/Redis Caching Patterns|Redis Caching Patterns]]"

  - "[[09_System_Design/Caching Strategy|Caching Strategy]]"

  - "[[08_Integration_Kafka_Redis/Circuit Breaker Retry Timeout Backoff|Circuit Breaker Retry Timeout Backoff]]"

  - "[[09_System_Design/Capacity Estimation|Capacity Estimation]]"

  - "[[07_Databases/Database Master Map|Database Master Map]]"

  - "[[07_Databases/PostgreSQL Indexes|PostgreSQL Indexes]]"

  - "[[06_Spring_Enterprise/Spring Security JWT OAuth2 OIDC|Spring Security JWT OAuth2 OIDC]]"

  - "[[06_Spring_Enterprise/Spring Transactions|Spring Transactions]]"

  - "[[06_Spring_Enterprise/Testcontainers|Testcontainers]]"

  - "[[12_Observability_Production/Observability Master Map|Observability Master Map]]"

---

# Notification System Design

## TL;DR

Notification system — это не один endpoint `send()`. Это платформа доставки событий пользователю через несколько каналов: in-app, push, email, SMS, webhook, иногда realtime/WebSocket.

Senior-дизайн держится на четырёх вещах: durable event intake, user preferences, channel-specific delivery semantics и retry/DLQ/observability. Push/email/SMS почти всегда дают at-least-once или best-effort, поэтому точность достигается не «exactly-once доставкой», а идемпотентностью, дедупликацией, статусами и грамотными product rules.

Версия в этой заметке: Java 21+, Spring Boot 3.x/4.x, Kafka/RabbitMQ/SQS/Pub/Sub как queue/event backbone, PostgreSQL для metadata/outbox/preferences, Redis для rate limit/dedupe/short TTL state, FCM/APNs/email/SMS providers как внешние каналы.

---

## Mental model

Представь систему уведомлений как диспетчерскую экстренных и обычных сообщений в аэропорту.

Есть события: «рейс задержан», «посадка началась», «багаж прибыл», «скидка в duty-free». Но диспетчерская не кричит всё всем подряд. Сначала она решает: кому это относится, насколько срочно, каким каналом можно доставить, не запретил ли пассажир такие сообщения, не получил ли он уже похожее сообщение 2 минуты назад.

Дальше есть разные каналы связи. Табло в аэропорту — это in-app/in-web notification. SMS — громкий персональный вызов, дорогой и ограниченный. Push — попытка разбудить телефон, но телефон может быть выключен, сеть может спать, OS может задержать доставку. Email — надёжнее как архив, но медленнее и часто попадает под spam rules.

Где метафора ломается так же, как real production:

- если диспетчер сказал «сообщение принято», но не записал его в журнал, после сбоя он не докажет, что должен был отправить уведомление — нужен durable store/outbox;

- если тревожное сообщение послали по всем каналам без правил, пользователь получит спам и отключит уведомления — нужны preferences, quiet hours, priority и digest;

- если SMS-провайдер вернул timeout, неизвестно: SMS не ушла или ушла, но ответ потерялся — нужен idempotency key и provider reconciliation;

- если push содержит приватные данные, их увидит не только пользователь, но и push provider/lock screen — в payload кладём минимум;

- если consumer упал на одном «ядовитом» уведомлении, вся очередь остановится — нужен retry budget, DLQ и ручной replay.

---

## Как это работает внутри

### 1. Scope на собесе

На system design интервью сначала фиксируй, какую систему проектируешь.

| Решение                      | Входит          | Комментарий Senior                                        |
| ---------------------------- | --------------- | --------------------------------------------------------- |
| Transactional notifications  | Да              | Пользовательские события: заказ, платёж, security alert   |
| Marketing/bulk notifications | Да, но отдельно | Другие rate limits, consent, unsubscribe, cost model      |
| In-app notification center   | Да              | Source of truth для истории уведомлений                   |
| Mobile/web push              | Да              | Через FCM/APNs/Web Push, best-effort                      |
| Email                        | Да              | Bounce/complaint/unsubscribe важнее скорости              |
| SMS/OTP                      | Частично        | Дорого, регуляторно чувствительно, отдельные лимиты       |
| Realtime/WebSocket           | Опционально     | Для активной сессии, не замена durable notification store |
| Smart ranking/ML send time   | Не core         | Можно добавить после базовой надёжности                   |

> [!tip] Interview framing

> Я бы сказал так: «Спроектирую notification platform для transactional и user-triggered уведомлений с in-app, push, email и SMS. Marketing campaigns, ML-ranking и полноценную CRM-сегментацию вынесу как расширение, потому что там другие требования к compliance, cost и throughput».

---

### 2. Основные типы уведомлений

| Тип               | Пример                             | SLA            | Каналы                    | Главный риск                              |
| ----------------- | ---------------------------------- | -------------- | ------------------------- | ----------------------------------------- |
| Critical security | Вход с нового устройства           | Секунды        | Push + Email + иногда SMS | Нельзя потерять и нельзя раскрыть лишнее  |
| Transactional     | Заказ оплачен, доставка изменилась | Секунды-минуты | Push/In-app/Email         | Дубли и неправильный статус               |
| Social/activity   | Комментарий, лайк, mention         | Секунды-минуты | Push/In-app/Digest        | Notification spam                         |
| Reminder          | Встреча через 15 минут             | Точное время   | Push/Email                | Scheduler drift и timezone bugs           |
| Marketing         | Акция, рекомендация                | Часы           | Push/Email                | Consent, unsubscribe, fatigue             |
| System broadcast  | Инцидент, maintenance              | Минуты         | Email/In-app/Status page  | Массовая рассылка перегружает провайдеров |

---

### 3. Главные инварианты

| Инвариант                              | Что означает                                                     | Как обеспечить                                  |
| -------------------------------------- | ---------------------------------------------------------------- | ----------------------------------------------- |
| Accepted notification не теряется      | Если upstream получил ACK, уведомление можно восстановить        | DB/outbox в одной transaction                   |
| Retry не создаёт бесконечный спам      | Любой этап может повториться                                     | Idempotency key + dedupe window + send log      |
| Пользовательские настройки соблюдаются | Отписка и quiet hours важнее желания продукта                    | Preferences service перед delivery              |
| Каналы независимы                      | Email outage не должен положить push                             | Очереди/воркеры по каналам                      |
| Provider timeout не равен failure      | Неизвестный результат требует осторожности                       | Correlation id, provider status, reconciliation |
| История видна в in-app                 | Даже если push не дошёл, пользователь видит уведомление в центре | Notification store как source of truth          |
| Платные каналы ограничены              | SMS/email имеют стоимость и лимиты                               | Rate limiting, priority, budgets                |

---

### 4. High-level architecture

```mermaid

flowchart LR

  P[Product Services] --> API[Notification API]

  API --> Rules[Rules and Preferences]

  Rules --> Store[(Notification DB)]

  Rules --> Outbox[(Outbox)]

  Outbox --> Relay[Outbox Relay]

  Relay --> Bus[(Kafka or Queue)]

  Bus --> Router[Channel Router]

  Router --> InApp[In-app Worker]

  Router --> Push[Push Worker]

  Router --> Email[Email Worker]

  Router --> SMS[SMS Worker]

  InApp --> Store

  Push --> FCM[FCM]

  Push --> APNS[APNs]

  Email --> ESP[Email Provider]

  SMS --> SMSP[SMS Provider]

  Router --> Redis[(Redis Dedupe Rate Limit)]

  InApp --> WS[WebSocket Gateway]

  API --> Admin[Admin and Replay API]

  Bus --> DLQ[(DLQ)]

  Store --> Obs[Metrics Logs Traces]

```

Ключевая идея: request path принимает событие и фиксирует обязательство доставить, а delivery path асинхронно пытается доставить по каналам.

---

### 5. Send flow

```mermaid

sequenceDiagram

  participant S as Product Service

  participant N as Notification API

  participant DB as Notification DB

  participant OB as Outbox

  participant K as Queue Kafka

  participant W as Channel Worker

  participant P as Provider

  participant U as User Device

  S->>N: createNotification(eventId, userId, type, payload)

  N->>N: validate schema and auth

  N->>N: load preferences and channel policy

  N->>DB: insert notification + delivery intents

  N->>OB: insert NotificationRequested event

  N-->>S: ACK notificationId

  OB->>K: publish channel delivery jobs

  K->>W: consume job

  W->>W: dedupe + rate limit + render template

  W->>P: send with provider idempotency/correlation id

  P-->>W: accepted/rejected/timeout

  W->>DB: update delivery attempt/status

  P-->>U: best-effort delivery

```

Что здесь важно:

- `ACK` upstream-сервису не значит «пользователь увидел уведомление»;

- `provider accepted` не значит «устройство показало уведомление»;

- `push delivered` обычно не значит «прочитано»;

- read/open/click — отдельные tracking events.

---

### 6. Data model

Базовая relational модель:

| Таблица               | Назначение                         | Ключевые поля                                                                              |
| --------------------- | ---------------------------------- | ------------------------------------------------------------------------------------------ |
| `notification_events` | Сырые входящие события             | `id`, `source`, `event_key`, `type`, `payload`, `created_at`                               |
| `notifications`       | Логическая карточка уведомления    | `id`, `user_id`, `type`, `priority`, `status`, `created_at`                                |
| `delivery_intents`    | Что и каким каналом надо отправить | `id`, `notification_id`, `channel`, `recipient`, `status`, `next_attempt_at`               |
| `delivery_attempts`   | История попыток                    | `id`, `intent_id`, `provider`, `provider_message_id`, `status`, `error_code`, `created_at` |
| `user_preferences`    | Настройки пользователя             | `user_id`, `type`, `channel`, `enabled`, `quiet_hours`, `locale`                           |
| `templates`           | Шаблоны                            | `type`, `channel`, `locale`, `version`, `body`, `subject`                                  |
| `device_tokens`       | Push tokens                        | `id`, `user_id`, `platform`, `token_hash`, `status`, `updated_at`                          |
| `outbox_events`       | Надёжная публикация                | `id`, `aggregate_id`, `event_type`, `payload`, `published_at`                              |

Пример constraints:

```sql

CREATE TABLE notifications (

    id UUID PRIMARY KEY,

    user_id UUID NOT NULL,

    type TEXT NOT NULL,

    priority TEXT NOT NULL,

    status TEXT NOT NULL,

    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),

    UNIQUE (user_id, type, id)

);



CREATE TABLE delivery_intents (

    id UUID PRIMARY KEY,

    notification_id UUID NOT NULL REFERENCES notifications(id),

    channel TEXT NOT NULL,

    recipient TEXT NOT NULL,

    idempotency_key TEXT NOT NULL,

    status TEXT NOT NULL,

    attempt_count INT NOT NULL DEFAULT 0,

    next_attempt_at TIMESTAMPTZ,

    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),

    UNIQUE (idempotency_key)

);

```

> [!warning] PII

> `recipient` лучше хранить аккуратно: email/phone/token часто требуют masking, encryption at rest, retention policy и ограничения доступа. Для push token обычно достаточно hash/token reference в логах, а не полный token.

---

### 7. Channel matrix

| Channel       |            Latency |                             Надёжность | Стоимость | Когда использовать            | Что помнить                 |
| ------------- | -----------------: | -------------------------------------: | --------: | ----------------------------- | --------------------------- |
| In-app        |             Низкая |            Высокая, если store durable |    Низкая | История и notification center | Не разбудит offline user    |
| WebSocket     |       Очень низкая |                            Best-effort |    Низкая | Активная сессия               | После reconnect нужен sync  |
| Push FCM/APNs |     Низкая-средняя |          Best-effort/provider accepted |   Средняя | Mobile re-engagement          | OS может задержать/дропнуть |
| Email         |    Средняя-высокая | Provider accepted, не inbox guaranteed |   Средняя | Чеки, security, digest        | Bounce, spam, unsubscribe   |
| SMS           |     Низкая-средняя |                     Provider dependent |   Высокая | OTP, urgent fallback          | Cost, fraud, regulation     |
| Webhook       | Зависит от клиента |                          At-least-once |   Средняя | B2B integrations              | Retry + signature + DLQ     |

---

### 8. Delivery semantics

Уведомления почти никогда не проектируются как exactly-once end-to-end. Реалистичные гарантии:

| Слой                      | Реальная гарантия                                            | Что делает backend                |
| ------------------------- | ------------------------------------------------------------ | --------------------------------- |
| Intake API                | At-most-once без idempotency, effectively-once с idempotency | `eventId`/`idempotencyKey`        |
| Outbox → broker           | At-least-once                                                | Дедупликация consumer-side        |
| Worker → provider         | Unknown on timeout                                           | Correlation id + retry policy     |
| Provider → device/mailbox | Best-effort/provider-specific                                | Не считать доставку фактом чтения |
| In-app store              | Durable                                                      | Source of truth для истории       |
| Read/open tracking        | At-least-once/best-effort                                    | Idempotent event handling         |

> [!note] Практический ответ

> На собесе лучше сказать: «Я не обещаю exactly-once доставку push/email/SMS. Я обещаю не потерять accepted notification, не отправлять бесконтрольные дубли, иметь идемпотентный send log и дать продукту понятные статусы: created, scheduled, sent_to_provider, failed, suppressed, expired, opened».

---

### 9. Preferences, consent, quiet hours

Preferences — не косметика, а часть domain model.

| Правило               | Пример                                      | Почему важно                                 |
| --------------------- | ------------------------------------------- | -------------------------------------------- |
| Per notification type | `ORDER_STATUS`, `COMMENT_MENTION`           | Пользователь не должен выключать всё целиком |
| Per channel           | Push on, email off                          | Каналы имеют разную раздражительность        |
| Priority override     | Security alert игнорирует marketing opt-out | Нельзя потерять критичные события            |
| Quiet hours           | Не пушить ночью                             | Retention и UX                               |
| Locale/timezone       | `ru-RU`, `Europe/Moscow`                    | Шаблоны и расписание                         |
| Frequency cap         | Не больше 3 marketing push/day              | Anti-spam                                    |
| Legal consent         | Email marketing only after opt-in           | Compliance                                   |

Типичная политика:

1. Security/transactional уведомления разрешены по умолчанию, но channel fallback ограничен.

2. Marketing требует явного consent и unsubscribe.

3. Quiet hours сдвигают обычные уведомления, но не security alerts.

4. Digest группирует шумные события.

5. Пользователь видит причину уведомления и может отключить конкретный тип.

---

### 10. Scheduling and delayed notifications

Отложенные уведомления появляются сразу: reminders, digests, quiet hours, retry backoff.

```mermaid

flowchart TD

  A[Notification requested] --> B{Send now?}

  B -->|yes| C[Create delivery job]

  B -->|quiet hours| D[Schedule after quiet hours]

  B -->|digest| E[Aggregate into digest bucket]

  B -->|reminder| F[Schedule exact time]

  C --> G[Worker sends]

  D --> G

  E --> G

  F --> G

```

Варианты реализации:

| Подход                          | Когда подходит                    | Минусы                                 |
| ------------------------------- | --------------------------------- | -------------------------------------- |
| DB polling by `next_attempt_at` | Простая и надёжная база           | Нужны индексы, locking, sharding позже |
| Kafka delayed topics            | Средние задержки и retry          | Нужна дисциплина topic explosion       |
| RabbitMQ delayed exchange       | Если RabbitMQ уже основной broker | Plugin/операционные нюансы             |
| Redis sorted set                | Short-term scheduling             | Нужно думать о durability              |
| Quartz/Temporal                 | Complex workflows                 | Больше инфраструктуры                  |
| Cloud scheduler/SQS delay       | Cloud-native                      | Vendor lock-in и лимиты                |

Senior-нюанс: scheduler должен быть idempotent. Если job проснулась два раза, повтор не должен отправить два SMS.

---

### 11. Retry, backoff, DLQ

Retry нужен не всегда. Неправильный retry превращает provider outage в DDoS.

| Ошибка                       | Retry?       | Действие                                             |
| ---------------------------- | ------------ | ---------------------------------------------------- |
| HTTP 429 provider rate limit | Да           | Exponential backoff + jitter + respect `Retry-After` |
| HTTP 5xx provider            | Да           | Limited retries, circuit breaker                     |
| Network timeout              | Осторожно    | Retry с idempotency/correlation id                   |
| Invalid token                | Нет          | Disable token, mark permanent failure                |
| Unsubscribed email           | Нет          | Suppress future sends                                |
| Template render error        | Нет до фикса | DLQ + alert                                          |
| Payload too large            | Нет          | Fix template/payload                                 |
| User disabled channel        | Нет          | `suppressed`, не failure                             |

```mermaid

flowchart LR

  Job[Delivery Job] --> Try[Send Attempt]

  Try --> OK{Success?}

  OK -->|yes| Done[Mark sent]

  OK -->|no transient| Retry[Schedule retry with backoff jitter]

  Retry --> Try

  OK -->|no permanent| Fail[Mark failed permanent]

  OK -->|poison| DLQ[Dead Letter Queue]

  DLQ --> Ops[Inspect Redrive or Suppress]

```

DLQ — это не мусорка. У DLQ должен быть owner, dashboard, replay tool и критерии, что можно redrive, а что нужно suppress.

---

### 12. Rate limiting and prioritization

Rate limit нужен на нескольких уровнях.

| Уровень            | Зачем                       | Пример                                             |
| ------------------ | --------------------------- | -------------------------------------------------- |
| Per user           | Не спамить пользователя     | 5 marketing/day                                    |
| Per channel        | Не перегрузить канал        | 1000 SMS/min                                       |
| Per provider       | Соблюдать контракт          | SES/SendGrid/Twilio quotas                         |
| Per tenant         | Multi-tenant fairness       | Tenant A не забирает весь capacity                 |
| Per template/type  | Остановить баговую рассылку | Новый template не может отправить 10M без approval |
| Global kill switch | Инцидент                    | Отключить marketing, оставить security             |

Priority lanes:

| Priority | Пример               | Поведение                                         |
| -------- | -------------------- | ------------------------------------------------- |
| P0       | Security alert, OTP  | Обходит digest, меньше задержка, отдельный budget |
| P1       | Order/payment status | Быстрый async send, retry                         |
| P2       | Social activity      | Может батчиться                                   |
| P3       | Marketing            | Frequency cap, quiet hours, throttle              |

---

### 13. Templates and rendering

Шаблон — production-риск, потому что ошибка в шаблоне может остановить массовую рассылку.

| Что версионировать       | Почему                                       |
| ------------------------ | -------------------------------------------- |
| Template body            | Нужно понимать, что именно ушло пользователю |
| Locale                   | Разные языки и fallback                      |
| Channel                  | Push/email/SMS имеют разные ограничения      |
| Variables schema         | Иначе runtime render error                   |
| Legal footer/unsubscribe | Compliance                                   |
| Preview/test data        | Проверка до production                       |

Пример Java-модели:

```java

package demo.notification;



import java.time.Instant;

import java.util.Map;

import java.util.UUID;



public record NotificationCommand(

        UUID eventId,

        UUID userId,

        String type,

        Priority priority,

        Map<String, String> variables,

        Instant requestedAt

) {

    public enum Priority {

        P0_SECURITY,

        P1_TRANSACTIONAL,

        P2_ACTIVITY,

        P3_MARKETING

    }

}

```

---

### 14. Spring/Java sketch

Важная мысль: API не отправляет push напрямую. Оно сохраняет намерение и публикует outbox.

```java

package demo.notification;



import java.util.UUID;

import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class NotificationService {

    private final NotificationRepository notifications;

    private final OutboxRepository outbox;

    private final PreferenceService preferences;



    public NotificationService(

            NotificationRepository notifications,

            OutboxRepository outbox,

            PreferenceService preferences

    ) {

        this.notifications = notifications;

        this.outbox = outbox;

        this.preferences = preferences;

    }



    @Transactional

    public UUID request(NotificationCommand command) {

        var policy = preferences.resolvePolicy(command.userId(), command.type(), command.priority());

        var notification = Notification.create(command, policy);



        notifications.save(notification);

        outbox.save(OutboxEvent.notificationRequested(notification.id()));



        return notification.id();

    }

}

```

Worker делает delivery идемпотентно:

```java

package demo.notification;



import java.time.Duration;

import org.springframework.stereotype.Component;



@Component

public class PushDeliveryWorker {

    private final DeliveryIntentRepository intents;

    private final PushProviderClient pushProvider;

    private final DedupeStore dedupeStore;



    public PushDeliveryWorker(

            DeliveryIntentRepository intents,

            PushProviderClient pushProvider,

            DedupeStore dedupeStore

    ) {

        this.intents = intents;

        this.pushProvider = pushProvider;

        this.dedupeStore = dedupeStore;

    }



    public void handle(DeliveryJob job) {

        if (!dedupeStore.claim(job.idempotencyKey(), Duration.ofHours(24))) {

            return;

        }



        var intent = intents.findForUpdate(job.intentId());

        if (intent.isTerminal()) {

            return;

        }



        try {

            var response = pushProvider.send(intent.toProviderRequest());

            intents.markAccepted(intent.id(), response.providerMessageId());

        } catch (PermanentDeliveryException e) {

            intents.markPermanentFailure(intent.id(), e.errorCode());

        } catch (TransientDeliveryException e) {

            intents.scheduleRetry(intent.id(), Backoff.next(intent.attemptCount()));

            throw e;

        }

    }

}

```

> [!danger] Важная ловушка

> `dedupeStore.claim()` не должен быть единственной защитой. Redis TTL-дедуп хорош как быстрый guard, но DB unique constraint / terminal state всё равно нужны, иначе restart/eviction вернут дубли.

---

### 15. Push payload rules

Push payload не должен быть полной бизнес-сущностью. Он должен быть минимальным hint для клиента.

| В payload можно         | В payload нельзя или нежелательно |
| ----------------------- | --------------------------------- |
| `notificationId`        | Полный текст приватного сообщения |
| `type`                  | PII без необходимости             |
| Short title/body для UX | Access token/session token        |
| Deep link/action        | Секретные данные заказа/платежа   |
| Collapse/thread id      | Длинный JSON со всей моделью      |

Практическое правило: после открытия push клиент делает sync/read API и получает актуальные данные из backend.

---

### 16. Observability

Метрики должны быть по этапам, иначе «уведомления не доходят» невозможно диагностировать.

| Metric                          | Разрезы                   | Зачем                                 |
| ------------------------------- | ------------------------- | ------------------------------------- |
| `notification_requested_total`  | type, source, priority    | Сколько входит                        |
| `delivery_intent_created_total` | channel, type             | Сколько планируем отправить           |
| `delivery_attempt_total`        | channel, provider, status | Успех/ошибки провайдеров              |
| `delivery_latency_seconds`      | channel, priority         | SLA доставки                          |
| `retry_scheduled_total`         | error_code, provider      | Transient failures                    |
| `dlq_depth`                     | channel, reason           | Poison messages                       |
| `suppressed_total`              | reason                    | Preferences, quiet hours, rate limits |
| `provider_quota_remaining`      | provider                  | Предотвращение outage                 |
| `template_render_error_total`   | template, locale          | Ошибки шаблонов                       |
| `unsubscribe_rate`              | type, campaign            | Product health                        |

Логи должны содержать `notificationId`, `eventId`, `intentId`, `providerMessageId`, `userId` в masked/hash form, `channel`, `templateVersion`, `attempt`.

---

## Senior answer (30-60 секунд на собесе)

Notification system — это сервис, который принимает продуктовые события и доставляет пользователям уведомления через разные каналы: in-app, push, email, SMS, webhook. Я бы разделил его на intake, preferences/rules, durable store/outbox, channel router и channel workers.

В production главное — не потерять accepted event, не заспамить пользователя дублями, соблюдать preferences/consent и изолировать сбои каналов. Под капотом API записывает notification и outbox в одной transaction, relay публикует jobs в broker, workers по каналам делают render, rate limit, idempotent send, retry/backoff и DLQ.

Ломается система на provider timeouts, дублях при retry, template bugs, массовых рассылках без throttling, устаревших push tokens, unsubscribe/quiet hours, timezone в reminders и отсутствии end-to-end observability. Trade-off: чем больше гарантий и персонализации, тем выше latency, стоимость и сложность. Не стоит обещать exactly-once push/email/SMS; лучше явно проектировать at-least-once с идемпотентностью и понятными статусами.

---

## Production case

Симптом: после релиза новой marketing campaign часть пользователей получила одно и то же push-уведомление 6-12 раз. Жалобы пришли быстрее, чем алерты. Push provider показывал spike accepted requests, Kafka lag рос, но application logs выглядели «успешно».

Гипотезы:

- consumer group rebalance переигрывает сообщения;

- provider сам дублирует push;

- retry policy повторяет timeout как failure;

- idempotency key считается неправильно;

- campaign service отправил одно событие несколько раз.

Как проверяли:

1. Взяли один `notificationId` из жалобы и подняли trace по `eventId` → `intentId` → `providerMessageId`.

2. Сравнили Kafka offsets: один upstream event реально был обработан несколько раз после rebalance.

3. Проверили DB: `delivery_attempts` имела много строк, но `delivery_intents` не имела unique constraint на idempotency key.

4. Проверили worker: Redis dedupe key был `campaignId:userId`, но TTL был 30 секунд, а retry окно — 20 минут.

5. Проверили provider client: timeout после send трактовался как failure без проверки terminal state.

Root cause: worker был at-least-once, но delivery side не был идемпотентным. Kafka redelivery + provider timeout + короткий Redis TTL дали повторные send calls. DB не блокировала повтор, потому что не было terminal-state check под lock и unique idempotency key.

Фикс:

- ввели `delivery_intents.idempotency_key UNIQUE`;

- worker начал делать `SELECT ... FOR UPDATE` по intent и проверять terminal state перед send;

- после provider timeout retry стал планироваться только если intent всё ещё не terminal;

- Redis dedupe оставили как быстрый guard, но не как source of truth;

- добавили per-campaign kill switch и frequency cap;

- DLQ и alert по `duplicate_suppressed_total`;

- для marketing push добавили staged rollout: 1%, 5%, 25%, 100%.

Упрощённый фикс на уровне worker:

```java

package demo.notification;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class DeliveryAttemptService {

    private final DeliveryIntentRepository intents;

    private final PushProviderClient provider;



    public DeliveryAttemptService(DeliveryIntentRepository intents, PushProviderClient provider) {

        this.intents = intents;

        this.provider = provider;

    }



    @Transactional

    public void sendPush(DeliveryJob job) {

        var intent = intents.findByIdForUpdate(job.intentId());

        if (intent.isTerminal()) {

            return;

        }



        var response = provider.send(intent.toProviderRequest());

        intents.markAccepted(intent.id(), response.providerMessageId());

    }

}

```

Как предотвратили повтор:

- добавили integration test на двойную обработку одного Kafka message;

- добавили chaos test с provider timeout после фактической отправки;

- запретили campaign send без dry-run и лимита скорости;

- добавили dashboard: attempts/user/channel, duplicate suppression, provider timeout, DLQ by template;

- в runbook добавили сценарии: pause campaign, pause worker, replay DLQ, revoke template.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **Push/email/SMS не дают exactly-once.**

   Middle говорит: «Поставим очередь и будет надёжно». Senior говорит: «Очередь даст at-least-once до worker-а, но provider/device/mailbox всё равно best-effort; нужен send log, idempotency, terminal states и reconciliation».

2. **Notification store и delivery channel — разные вещи.**

   In-app notification center должен быть durable source of truth. Push — только сигнал. Если push не дошёл, пользователь всё равно должен увидеть уведомление после открытия приложения.

3. **Preferences и consent — часть архитектуры.**

   Отписка, quiet hours, GDPR/anti-spam, marketing consent и frequency cap должны быть в core path, а не «потом добавим фильтр».

4. **Provider timeout — состояние unknown.**

   Если HTTP call timeout, нельзя автоматически считать, что сообщение не ушло. Повтор без идемпотентности может создать дубль.

5. **Система должна уметь suppress, а не только fail/retry.**

   Disabled channel, invalid token, unsubscribed email, quiet hours, frequency cap — это не ошибки. Это нормальные suppress outcomes.

6. **Шаблоны и локализация могут положить delivery.**

   Template render error на массовой рассылке — production incident. Нужны versioning, schema validation, preview, canary и rollback.

7. **Bulk и transactional notifications нельзя мешать без приоритетов.**

   Marketing batch не должен задерживать OTP/security/order updates. Нужны priority lanes и отдельные quotas.

8. **Observability должна быть lifecycle-based.**

   Метрика «sent total» бесполезна без requested → scheduled → suppressed → attempted → provider accepted → failed → opened.

---

## Типичные ошибки и антипаттерны

### 1. Отправка push/email внутри бизнес-транзакции

Плохо:

```java

package demo.order;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class OrderService {

    private final OrderRepository orders;

    private final PushClient pushClient;



    public OrderService(OrderRepository orders, PushClient pushClient) {

        this.orders = orders;

        this.pushClient = pushClient;

    }



    @Transactional

    public void pay(Order order) {

        orders.save(order.markPaid());

        pushClient.send(order.userId(), "Order paid");

    }

}

```

Почему плохо: provider call может зависнуть, транзакция держит connection/locks, а если commit потом упадёт, пользователь получит уведомление о событии, которого нет в DB.

Лучше: outbox в той же транзакции.

```java

package demo.order;



import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

public class OrderService {

    private final OrderRepository orders;

    private final OutboxRepository outbox;



    public OrderService(OrderRepository orders, OutboxRepository outbox) {

        this.orders = orders;

        this.outbox = outbox;

    }



    @Transactional

    public void pay(Order order) {

        orders.save(order.markPaid());

        outbox.save(OutboxEvent.orderPaid(order.id(), order.userId()));

    }

}

```

---

### 2. Retry без классификации ошибок

Плохо:

```java

for (int i = 0; i < 10; i++) {

    try {

        provider.send(request);

        return;

    } catch (Exception ignored) {

        Thread.sleep(1000);

    }

}

```

Почему плохо: invalid token/email будет повторяться зря, provider rate limit станет хуже, thread будет заблокирован, а timeout может создать дубли.

Лучше: transient/permanent классификация + backoff + DLQ.

---

### 3. Push payload содержит приватные данные

Плохо:

```json

{

  "title": "Payment failed",

  "body": "Card 4242 declined for order #9912, amount 14990 RUB",

  "userEmail": "user@example.com"

}

```

Почему плохо: payload проходит через push provider, может попасть на lock screen и в device logs. Для sensitive событий лучше отправлять короткий generic text и `notificationId`.

Лучше:

```json

{

  "title": "Payment update",

  "body": "Open the app to view details",

  "notificationId": "2f8c9ad1-1ad4-4c36-b552-1d3c6cf5d45b"

}

```

---

### 4. Одна очередь на всё

Плохо: marketing campaign на 10M сообщений забивает ту же queue, где идут OTP/security alerts.

Лучше:

| Lane            | Каналы            | SLA             | Пример            |
| --------------- | ----------------- | --------------- | ----------------- |
| `critical`      | Push/SMS/Email    | Seconds         | OTP, login alert  |
| `transactional` | Push/In-app/Email | Seconds-minutes | Order status      |
| `activity`      | Push/In-app       | Minutes         | Mentions/comments |
| `bulk`          | Email/Push        | Hours           | Marketing         |

---

### 5. Отсутствие unsubscribe в email

Плохо: все email идут одинаково, без distinction между transactional и marketing.

Почему плохо: spam complaints, legal risk, домен попадёт в плохую репутацию, transactional email тоже начнут плохо доходить.

Лучше: разные domains/IP pools/categories, unsubscribe для marketing, bounce/complaint processing, suppression list.

---

### 6. Неправильная работа с device tokens

Плохо: хранить бесконечно все push tokens и слать на старые токены.

Почему плохо: рост ошибок provider-а, лишняя стоимость/latency, плохая статистика доставки.

Лучше: обновлять token при refresh, помечать invalid/unregistered tokens, хранить platform/appVersion/lastSeen, не логировать полный token.

---

## Практика руками

1. **Собрать минимальный notification API с outbox.**

   Spring Boot + PostgreSQL + Flyway. Endpoint `POST /notifications` сохраняет `notifications`, `delivery_intents`, `outbox_events` в одной транзакции. Проверяемый результат: при падении fake provider запись не теряется.

2. **Сделать идемпотентный worker.**

   Worker читает jobs из Kafka/RabbitMQ, делает `SELECT FOR UPDATE`, проверяет terminal state и вызывает fake provider. Проверяемый результат: два одинаковых jobs создают одну provider attempt.

3. **Смоделировать provider timeout unknown.**

   Fake provider иногда «отправляет», но возвращает timeout. Проверяемый результат: система не шлёт бесконечные дубли, а фиксирует retry/reconciliation state.

4. **Добавить preferences и suppress outcomes.**

   Пользователь отключает marketing push, но security alert всё равно создаёт delivery intent. Проверяемый результат: `marketing` получает `suppressed`, `security` — `scheduled/sent`.

5. **Сделать delayed digest.**

   10 comment events за 5 минут превращаются в один email digest. Проверяемый результат: в DB одна digest notification с агрегированными ссылками.

6. **Проверить DLQ/replay.**

   Template render error уводит job в DLQ. После фикса шаблона admin endpoint переигрывает DLQ. Проверяемый результат: job уходит из DLQ и получает `sent`.

7. **Нагрузочный тест capacity.**

   k6/Gatling отправляет 1000 RPS notification requests. Проверяемый результат: API latency стабильна, delivery lag растёт контролируемо, P0 lane не страдает от bulk lane.

---

## Interview questions

1. Чем notification system отличается от простого email/push sender?

2. Какие требования ты уточнишь перед дизайном notification system?

3. Как бы ты спроектировал data model для notification center и delivery attempts?

4. Почему push notification нельзя считать гарантированной доставкой?

5. Как сделать отправку уведомлений идемпотентной?

6. Зачем нужен outbox pattern в notification system?

7. Как разделить transactional и marketing notifications?

8. Как спроектировать retry policy для email/push/SMS?

9. Что попадёт в DLQ, а что должно быть marked as suppressed?

10. Как учитывать user preferences, quiet hours и timezone?

11. Как сделать digest/batching, чтобы не спамить пользователя?

12. Как защититься от template render bug в массовой рассылке?

13. Как мониторить delivery latency end-to-end?

14. Как обрабатывать invalid push tokens?

15. Что делать, если email provider деградировал?

16. Как проектировать notification system для multi-tenant SaaS?

17. Почему один Kafka topic/queue на все уведомления может быть плохой идеей?

18. Как ограничить стоимость SMS при bug в upstream service?

19. Как реализовать emergency kill switch?

20. Как тестировать notification system без реального FCM/APNs/SMS provider?

21. Где хранить full notification payload: в broker или в DB?

22. Как сделать replay уведомлений безопасным?

23. Как избежать двойной отправки при rebalance consumer group?

24. Почему provider accepted не равен delivered/opened?

25. Что будет source of truth для статуса уведомления?

---

## 50 follow-up questions

1. Что означает `accepted notification` в твоём дизайне?

2. Какой ACK ты возвращаешь upstream-сервису: после записи в DB, после публикации в broker или после provider accepted?

3. Что произойдёт, если API записал notification, но не смог опубликовать event?

4. Почему outbox лучше прямой публикации в Kafka внутри бизнес-метода?

5. Какой idempotency key ты выберешь для transactional notification?

6. Какой idempotency key ты выберешь для campaign notification?

7. Как ты отличишь duplicate request от нового похожего события?

8. Какой unique constraint защитит от дублей в DB?

9. Почему Redis dedupe недостаточен как единственная защита?

10. Что делать при provider timeout после фактической отправки?

11. Какой retry budget поставишь для push?

12. Какой retry budget поставишь для email?

13. Какой retry budget поставишь для SMS?

14. Какие ошибки считаешь permanent failure?

15. Какие ошибки считаешь transient failure?

16. Что попадёт в DLQ?

17. Кто владелец DLQ и как выглядит replay flow?

18. Как защититься от бесконечного redrive одного poison message?

19. Как не дать marketing queue забить critical queue?

20. Как реализовать priority lanes в Kafka?

21. Как реализовать priority lanes в RabbitMQ/SQS?

22. Как сделать per-tenant fairness?

23. Как ограничить provider quota?

24. Какой rate limit нужен per user?

25. Какой rate limit нужен per notification type?

26. Что такое quiet hours и как учитывать timezone?

27. Как обрабатывать смену timezone пользователя?

28. Как сделать reminder ровно за 15 минут, если сервис перезапускается?

29. Как реализовать delayed notifications через DB polling?

30. Какие индексы нужны для `next_attempt_at` polling?

31. Как избежать гонки двух scheduler workers за одну задачу?

32. Как batch/digest влияет на idempotency?

33. Как хранить template versions?

34. Как валидировать template variables до production?

35. Что делать, если template сломан только для одной locale?

36. Почему push payload не должен содержать sensitive данные?

37. Как проектировать notification payload для E2EE messenger?

38. Как учитывать unsubscribe для marketing email?

39. Почему transactional email лучше отделить от marketing email?

40. Как обрабатывать bounce и complaint webhooks?

41. Как подписывать outgoing webhooks для B2B notifications?

42. Какой статус ставить при user preferences disabled?

43. Почему `suppressed` не должен считаться error?

44. Как считать delivery SLO, если provider не даёт device-level delivery?

45. Какие метрики покажут, что provider деградирует?

46. Какие метрики покажут, что пользователи устали от уведомлений?

47. Как сделать canary rollout для campaign?

48. Как остановить массовую рассылку за 30 секунд?

49. Как протестировать систему на дубли при Kafka rebalance?

50. Какие данные можно удалить по retention policy, а какие нужны для audit?

---

## Шпаргалка на 30 секунд

- Notification system = intake + rules/preferences + durable store/outbox + queue + channel workers + provider integrations + observability.

- Не обещай exactly-once push/email/SMS. Проектируй at-least-once с idempotency, terminal states и send log.

- Push — hint, in-app store — source of truth.

- Retry только по transient errors; invalid token/unsubscribed/user disabled = suppress/permanent failure.

- Critical/transactional/bulk уведомления должны идти разными lanes/quotas.

- Главные production-баги: дубли при retry, provider timeout unknown, template bug, отсутствие rate limit, PII в push payload, DLQ без owner.

---

## Что почитать дальше

1. [Firebase Cloud Messaging — official docs](https://firebase.google.com/docs/cloud-messaging) — базовые ограничения и модель FCM, включая payload и delivery assumptions.

2. [Firebase Android message priority](https://firebase.google.com/docs/cloud-messaging/android-message-priority) — когда использовать high priority и почему push не надо превращать в постоянный wake-up механизм.

3. [Apple — Sending notification requests to APNs](https://developer.apple.com/documentation/usernotifications/sending-notification-requests-to-apns) — APNs headers, push types, provider API и важные ограничения.

4. [AWS — Dead-letter queues](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rule-dlq.html) — зачем DLQ нужен для undelivered events и как думать про replay.

5. [Microservices.io — Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html) — базовый pattern для «сохранил событие и потом надёжно опубликовал».

6. [Habr/Wrike — Как спроектировать систему уведомлений](https://habr.com/ru/companies/wrike/articles/479324/) — хороший русский материал про системное проектирование уведомлений с точки зрения продуктовых событий.

7. [Habr/Redmadrobot — Как проектировать системы уведомлений в приложениях](https://habr.com/ru/companies/redmadrobot/articles/783442/) — полезно для mobile/product стороны: каналы, зоны ответственности, UX.

8. [Habr/iSpring — Проектирование системы отложенных уведомлений со склейкой](https://habr.com/ru/companies/ispring/articles/1001626/) — практичный production-кейс про delayed notifications, grouping и observability.

9. [ByteByteGo — How Does a Typical Push Notification System Work?](https://bytebytego.com/guides/how-does-a-typical-push-notification-system-work/) — визуальный high-level обзор каналов notification system.

10. YouTube search: `System Design Interview Notification Service` — смотреть не как источник истины, а как тренировку устного ответа на собесе.

---

## Недостающие смежные темы

- [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]] — нужен для надёжной публикации notification events после бизнес-транзакции.

- [[08_Integration_Kafka_Redis/Kafka Delivery Semantics|Kafka Delivery Semantics]] — нужен, чтобы честно объяснить at-least-once, retry и duplicate processing.

- [[08_Integration_Kafka_Redis/Kafka Idempotency|Kafka Idempotency]] — рядом с защитой от дублей при повторной доставке jobs.

- [[08_Integration_Kafka_Redis/Circuit Breaker Retry Timeout Backoff|Circuit Breaker Retry Timeout Backoff]] — нужен для provider calls, retry budget, jitter и unknown timeout.

- [[08_Integration_Kafka_Redis/Redis Caching Patterns|Redis Caching Patterns]] — dedupe window, rate limit, token state и short-lived locks.

- [[09_System_Design/API Design|API Design]] — idempotency keys, error model, admin/replay API.

- [[06_Spring_Enterprise/Spring Transactions|Spring Transactions]] — запись notification + outbox должна быть атомарной.

- [[09_System_Design/Capacity Estimation|Capacity Estimation]] — notification system быстро упирается в fan-out, provider quotas и bulk traffic.

- [[12_Observability_Production/Observability Master Map|Observability Master Map]] — без метрик по lifecycle notification incident почти невозможно расследовать.
