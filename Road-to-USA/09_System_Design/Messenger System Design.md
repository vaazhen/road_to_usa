---
type: skill
area: System Design
level: senior
status: weak
current_score: 1
target_score: 3
priority: P1
review: 2026-07-03
tags:
  - senior
  - java-backend
  - system-design
related:
---

  - "[[09_System_Design/API Design|API Design]]"

  - "[[08_Integration_Kafka_Redis/WebSocket|WebSocket]]"

  - "[[08_Integration_Kafka_Redis/Kafka Master Map|Kafka Master Map]]"

  - "[[08_Integration_Kafka_Redis/Kafka Delivery Semantics|Kafka Delivery Semantics]]"

  - "[[08_Integration_Kafka_Redis/Kafka Idempotency|Kafka Idempotency]]"

  - "[[08_Integration_Kafka_Redis/Kafka Offsets|Kafka Offsets]]"

  - "[[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]]"

  - "[[08_Integration_Kafka_Redis/Redis Caching Patterns|Redis Caching Patterns]]"

  - "[[09_System_Design/Caching Strategy|Caching Strategy]]"

  - "[[08_Integration_Kafka_Redis/Circuit Breaker Retry Timeout Backoff|Circuit Breaker Retry Timeout Backoff]]"

  - "[[09_System_Design/Capacity Estimation|Capacity Estimation]]"

  - "[[07_Databases/Database Master Map|Database Master Map]]"

  - "[[07_Databases/PostgreSQL Indexes|PostgreSQL Indexes]]"

  - "[[07_Databases/MongoDB Basics|MongoDB Basics]]"

  - "[[06_Spring_Enterprise/Spring Security JWT OAuth2 OIDC|Spring Security JWT OAuth2 OIDC]]"

  - "[[12_Observability_Production/Observability Master Map|Observability Master Map]]"

---

# Messenger System Design

## TL;DR

Messenger — это не «WebSocket + таблица messages». Это система с разными гарантиями для разных событий: сообщение должно быть durable, доставка может быть at-least-once, read receipt может быть best-effort, presence почти всегда ephemeral, push notification не является гарантией доставки.

Senior-ответ строится вокруг инвариантов: не потерять accepted message, не создать дубль при retry, сохранить порядок внутри conversation/partition, пережить reconnect/offline sync, ограничить fan-out для больших групп и явно назвать, где система не обещает exactly-once.

Версия в этой заметке: Java 21+, Spring Boot 3.x/4.x, WebSocket/RSocket/gRPC streaming как транспорт, Kafka/RabbitMQ/Redis Streams как event backbone, PostgreSQL/Cassandra/Scylla/MongoDB/DynamoDB как варианты message store, mobile push через FCM/APNs, Kubernetes.

---

## Mental model

Представь мессенджер как большую почтовую станцию с тремя разными слоями.

Первый слой — нотариус. Он ставит штамп: «сообщение принято системой». Это durable write в message store. Пока штампа нет, сообщение не существует с точки зрения системы, даже если клиент увидел локальный optimistic bubble.

Второй слой — курьеры. Они разносят копии письма тем, кто сейчас онлайн: через WebSocket, gateway, fan-out workers, push notifications. Курьер может опоздать, прийти два раза или не застать адресата дома. Это delivery path, а не source of truth.

Третий слой — личные почтовые ящики. Когда пользователь возвращается после офлайна, он не спрашивает курьера: «что ты мне вчера приносил?». Он открывает ящик и синхронизируется по cursor/offset/sequence. Это offline sync.

Где метафора ломается так же, как реальная система:

- если курьер донёс письмо, но нотариус не поставил штамп, после restart оно исчезнет — WebSocket send без durable write не гарантия;

- если нотариус поставил два штампа на один и тот же client message id, появится дубль — нужна idempotency;

- если курьеры из разных окон разносят письма одной беседы без общего порядка, пользователь увидит `msg-2` раньше `msg-1` — нужен per-conversation ordering;

- если письмо предназначено огромному каналу на миллион участников, нельзя физически разнести миллион копий синхронно в request thread — нужен fan-out strategy;

- если письмо запечатано E2EE, почтовая станция может маршрутизировать конверт, но не может искать по содержимому, модерировать текст или восстанавливать историю без клиента.

---

## Как это работает внутри

### 1. Сначала фиксируем scope

На собесе нельзя сразу рисовать Kafka. Сначала нужно ограничить продукт.

| Фича                   | Входит в базовый дизайн | Senior-нюанс                                        |
| ---------------------- | ----------------------- | --------------------------------------------------- |
| 1:1 chat               | Да                      | Простая модель ordering, но есть multi-device       |
| Group chat             | Да                      | Fan-out, membership version, ACL на момент отправки |
| Online delivery        | Да                      | WebSocket/gateway не source of truth                |
| Offline sync           | Да                      | Cursor/sequence, pagination, missed events          |
| Delivery/read receipts | Да                      | Отдельные события с более слабой гарантией          |
| Presence/typing        | Да, но best-effort      | Ephemeral, TTL, не хранить как durable факт         |
| Media messages         | Да                      | Object storage + metadata + virus scan + signed URL |
| Push notifications     | Да                      | FCM/APNs best-effort, не хранить секреты в payload  |
| Search                 | Опционально             | Невозможно по plaintext при строгом E2EE на сервере |
| E2EE                   | Нужно обсудить          | Сильно меняет server responsibilities               |
| Voice/video calls      | Не в core               | Это отдельная WebRTC/SFU тема                       |

> [!tip] Interview framing

> Скажи: «Я спроектирую text/media messenger с 1:1 и группами, real-time delivery, offline sync, receipts и push. Calls и полноценный Signal-level E2EE вынесу как расширение, потому что они меняют архитектуру».

---

### 2. Главные инварианты

Мессенджер ломается не от отсутствия красивой схемы, а от неявных гарантий.

| Инвариант                              | Что означает                                                     | Как обеспечить                                |
| -------------------------------------- | ---------------------------------------------------------------- | --------------------------------------------- |
| Accepted message не теряется           | Если server вернул ACK, сообщение можно восстановить после crash | Сначала durable write, потом realtime fan-out |
| Retry не создаёт дубль                 | Клиент может повторить send после timeout                        | `clientMessageId` + unique key                |
| Порядок внутри conversation понятен    | Клиент может стабильно отрисовать историю                        | `conversationSeq` или timestamp+tie-breaker   |
| Offline user догоняет историю          | WebSocket не единственный канал доставки                         | Sync API по cursor/sequence                   |
| Delivery receipt не равен read receipt | Доставлено на устройство ≠ прочитано человеком                   | Отдельные event types и states                |
| Presence не является истиной           | Online/offline всегда приблизительно                             | TTL heartbeat, debounce, lastSeen             |
| Push не гарантирует доставку           | Mobile OS может задержать/дропнуть push                          | Push только wake-up/hint, sync после открытия |

---

### 3. High-level architecture

```mermaid

flowchart LR

  Mobile[Mobile/Web Clients] --> LB[Edge LB]

  LB --> WS[WebSocket Gateway]

  LB --> API[REST/gRPC API]

  API --> Auth[Auth Service]

  API --> Msg[Message Service]

  API --> Conv[Conversation Service]

  Msg --> DB[(Message Store)]

  Msg --> Outbox[(Outbox)]

  Outbox --> Relay[Outbox Relay]

  Relay --> Bus[(Kafka/Event Bus)]

  Bus --> Fanout[Fan-out Workers]

  Fanout --> WS

  Bus --> Push[Push Notification Service]

  Push --> FCM[FCM/APNs]

  WS --> Redis[(Connection Registry Redis)]

  Bus --> Search[Search Indexer]

  Search --> ES[(OpenSearch)]

  Msg --> Media[Media Service]

  Media --> S3[(Object Storage)]

```

Ключевая идея: write path и delivery path разделены. Request thread не обязан доставить сообщение всем получателям. Он обязан валидировать, сохранить, назначить порядок и опубликовать durable event.

---

### 4. Send message flow

```mermaid

sequenceDiagram

  participant C as Client

  participant API as Message API

  participant DB as Message DB

  participant OB as Outbox

  participant K as Kafka

  participant F as Fanout Worker

  participant GW as WebSocket Gateway

  participant R as Recipient Client

  C->>API: sendMessage(clientMessageId, conversationId, body)

  API->>API: auth + membership check

  API->>DB: insert message with unique clientMessageId

  API->>DB: assign conversationSeq

  API->>OB: insert MessageCreated event in same transaction

  API-->>C: ACK(serverMessageId, conversationSeq)

  OB->>K: publish MessageCreated

  K->>F: consume by conversationId key

  F->>GW: route to connected devices

  GW-->>R: message event

  R-->>GW: delivery receipt

```

Если API вернул ACK до записи в DB — это bug. Если API ждёт, пока каждый получатель получит WebSocket event, — это latency trap.

---

### 5. Data model

Минимальная модель для relational store:

| Таблица                | Назначение              | Ключевые поля                                                                                 |
| ---------------------- | ----------------------- | --------------------------------------------------------------------------------------------- |
| `users`                | Аккаунты                | `id`, `status`, `created_at`                                                                  |
| `devices`              | Устройства пользователя | `id`, `user_id`, `push_token`, `last_seen_at`                                                 |
| `conversations`        | Диалоги/группы          | `id`, `type`, `created_at`, `last_message_seq`                                                |
| `conversation_members` | Участники               | `conversation_id`, `user_id`, `role`, `joined_at`, `left_at`, `membership_version`            |
| `messages`             | История сообщений       | `id`, `conversation_id`, `sender_id`, `seq`, `client_message_id`, `payload_ref`, `created_at` |
| `message_receipts`     | Delivery/read states    | `message_id`, `user_id`, `device_id`, `state`, `updated_at`                                   |
| `outbox_events`        | Durable events          | `id`, `aggregate_id`, `event_type`, `payload`, `created_at`, `published_at`                   |

Пример PostgreSQL constraints:

```sql

CREATE TABLE messages (

    id UUID PRIMARY KEY,

    conversation_id UUID NOT NULL,

    sender_id UUID NOT NULL,

    seq BIGINT NOT NULL,

    client_message_id UUID NOT NULL,

    body TEXT,

    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),

    UNIQUE (conversation_id, seq),

    UNIQUE (sender_id, client_message_id)

);

```

`UNIQUE (sender_id, client_message_id)` защищает от дублей при retry. `UNIQUE (conversation_id, seq)` защищает ordering внутри беседы.

> [!warning] Не путать ID

> `clientMessageId` нужен для идемпотентности retry. `serverMessageId` нужен как глобальный идентификатор. `conversationSeq` нужен для порядка и sync. Один UUID не решает все задачи сразу.

---

### 6. Как назначать порядок

Есть несколько вариантов.

| Подход                            | Как работает                                 | Плюсы                        | Минусы                                                     |
| --------------------------------- | -------------------------------------------- | ---------------------------- | ---------------------------------------------------------- |
| DB sequence per conversation      | В transaction увеличиваем `last_message_seq` | Строгий порядок              | Hot row на активных чатах                                  |
| Kafka partition by conversationId | Все events одной беседы в одной partition    | Натуральный порядок в stream | Порядок появляется после публикации, нужна careful DB sync |
| Timestamp + tie-breaker           | Сортировка по `created_at`, `id`             | Просто                       | Clock skew, спорная семантика                              |
| Snowflake-like id                 | ID несёт время и shard                       | Удобно для сортировки        | Не даёт строгий per-conversation order                     |
| Client local order                | Клиент сам показывает optimistic order       | Хороший UX                   | Нельзя считать source of truth                             |

Для Senior-ответа безопасный базовый вариант: `conversationSeq` назначается на write path. Для очень горячих публичных каналов можно перейти к partitioned log или channel-specific architecture.

---

### 7. Fan-out strategy

Главный вопрос: мы пишем копию сообщения каждому получателю сразу или читаем из общего лога при открытии?

| Strategy         | Где используется                  | Плюсы                                         | Минусы                           |
| ---------------- | --------------------------------- | --------------------------------------------- | -------------------------------- |
| Fan-out on write | Малые группы, 1:1, push inbox     | Быстро читать inbox, удобно для unread counts | Дорого для огромных групп        |
| Fan-out on read  | Большие каналы, публичные комнаты | Дешевле write path                            | Сложнее read path и unread state |
| Hybrid           | Большинство реальных систем       | Баланс                                        | Больше ветвлений и правил        |

Практическое правило:

- 1:1 и маленькие группы: можно создавать per-user inbox/projection;

- группы до сотен участников: fan-out async workers;

- каналы на десятки тысяч/миллионы: не копировать сообщение каждому синхронно, использовать shared timeline + cursor;

- celebrity/broadcast use case: отдельный продуктовый режим.

---

### 8. Online delivery через WebSocket Gateway

WebSocket Gateway отвечает за соединения, а не за бизнес-логику.

| Компонент           | Роль                                             | Что важно                                             |
| ------------------- | ------------------------------------------------ | ----------------------------------------------------- |
| Gateway             | Держит persistent connections                    | Stateless по бизнесу, state соединений в памяти/Redis |
| Connection Registry | Маппинг `userId/deviceId -> gatewayId/sessionId` | TTL, cleanup, heartbeat                               |
| Message Service     | Source of truth для сообщений                    | Durable write, idempotency, ordering                  |
| Fan-out Worker      | Читает events и доставляет online users          | Backpressure, retry, DLQ                              |
| Sync API            | Догоняет пропущенные events                      | Cursor-based pagination                               |

```mermaid

flowchart TD

  K[Kafka MessageCreated] --> F[Fanout Worker]

  F --> CR[Connection Registry]

  CR -->|online sessions| GW1[Gateway A]

  CR -->|online sessions| GW2[Gateway B]

  GW1 --> D1[Device 1]

  GW2 --> D2[Device 2]

  F -->|offline or failed realtime| Push[Push hint]

```

Gateway не должен делать `SELECT * FROM messages` на каждый event. Он получает уже готовый event/payload или lightweight pointer.

---

### 9. Offline sync

Offline sync — это то, что отличает надёжный messenger от демо-чата.

Клиент хранит cursor:

- `lastSeenConversationSeq` для конкретного conversation;

- `lastGlobalEventSeq` для общего inbox/activity stream;

- `lastReceiptVersion` для receipts;

- `lastPresenceSnapshotAt` обычно не нужен, presence best-effort.

Sync API:

```http

GET /v1/conversations/{conversationId}/messages?afterSeq=18420&limit=100

```

Ответ:

```json

{

  "conversationId": "c1",

  "messages": [

    {"id": "m185", "seq": 18421, "senderId": "u2", "body": "hi"}

  ],

  "nextCursor": "18421",

  "hasMore": false

}

```

Клиентская логика:

1. При WebSocket reconnect запросить missed events after last cursor.

2. Дедуплицировать по `serverMessageId`.

3. Слить optimistic local messages с server ACK.

4. Если обнаружен gap в sequence, остановить realtime apply и выполнить sync.

5. Не считать push notification источником данных.

---

### 10. Delivery semantics

Для Messenger нужно разделять несколько ACK.

| Событие                  | Кто отправляет | Что означает                       | Гарантия                          |
| ------------------------ | -------------- | ---------------------------------- | --------------------------------- |
| Client local ACK         | UI самому себе | Пользователь нажал send            | Нет server guarantee              |
| Server accepted ACK      | API            | Сообщение записано durable         | Должно не потеряться              |
| Published event          | Outbox/Kafka   | Delivery pipeline увидел сообщение | At-least-once обычно достаточно   |
| Device delivered receipt | Client device  | Устройство получило payload        | Может прийти дважды/поздно        |
| Read receipt             | Client UI      | Пользователь открыл/прочитал       | Product-level best-effort         |
| Push sent                | Push service   | FCM/APNs request accepted          | Не значит доставлено пользователю |

> [!danger] Exactly-once trap

> «Exactly once message delivery to user» в distributed mobile messenger почти всегда маркетинговая формулировка. Реальный дизайн: durable write + idempotent consumers + at-least-once delivery + deduplication + sync repair.

---

### 11. Multi-device

Один пользователь может иметь телефон, desktop, web, tablet.

Нужно решить:

- отправлять сообщение на все активные devices пользователя или только primary;

- как синхронизировать read receipts между devices;

- как обрабатывать logout/revoke device;

- как хранить push tokens;

- как E2EE key management работает для новых devices;

- как показать optimistic send на одном device и ACK на другом.

Типовая модель:

```mermaid

flowchart LR

  U[User] --> D1[Phone]

  U --> D2[Desktop]

  U --> D3[Web]

  D1 --> S[Sync Cursor per Device]

  D2 --> S

  D3 --> S

  S --> R[Receipts Aggregator]

  R --> C[Conversation State]

```

Read receipt лучше считать user-level состоянием: «user read up to seq N», но delivery receipt может быть device-level: «device D received message M».

---

### 12. Presence и typing

Presence и typing — это не durable business facts. Они должны быть дешёвыми, approximate и самовосстанавливающимися.

| Signal        | Где хранить              |                TTL | Что делать при потере     |
| ------------- | ------------------------ | -----------------: | ------------------------- |
| Online        | Redis/in-memory registry |       30-90 секунд | Станет offline по TTL     |
| Typing        | Redis/pubsub/event bus   |        3-10 секунд | Просто исчезнет           |
| Last seen     | DB или cache-through     |        Минуты/часы | Показывать приблизительно |
| Active device | Connection registry      | Пока session alive | Cleanup по heartbeat      |

Presence нельзя делать через durable Kafka topic с бесконечным retention как основной механизм. Иначе система превращается в генератор шума.

---

### 13. Media messages

Media не должны идти через message DB.

Flow:

1. Клиент запрашивает upload URL.

2. Media service выдаёт pre-signed URL.

3. Клиент загружает файл в object storage.

4. Media service делает scan/transcode/thumbnail.

5. Message API сохраняет сообщение с `mediaId`/`payloadRef`.

6. Получатели скачивают media по signed URL.

| Риск                          | Что делать                                    |
| ----------------------------- | --------------------------------------------- |
| Большие файлы перегружают API | Direct upload to object storage               |
| Вирусы/abuse                  | Async scanning before public availability     |
| Утечка private media          | Short-lived signed URLs, ACL checks           |
| Долгая обработка видео        | Статус `PROCESSING`, потом `READY` event      |
| E2EE media                    | Encrypt client-side, server хранит ciphertext |

---

### 14. Storage choices

Нет одной правильной DB. Выбор зависит от масштаба и гарантий.

| Store            | Где хорош                                                           | Где опасен                                                     |
| ---------------- | ------------------------------------------------------------------- | -------------------------------------------------------------- |
| PostgreSQL       | MVP, strong consistency, transactions, smaller scale                | Очень горячие conversations, огромная история без partitioning |
| Cassandra/Scylla | Высокий write throughput, time-series/chat history by partition key | Тяжёлые ad-hoc queries, secondary indexes, transactions        |
| DynamoDB         | Managed scale, predictable key-value access                         | Неправильный partition key, expensive global scans             |
| MongoDB          | Document-style messages/metadata, flexible schema                   | Не заменяет правильный query model                             |
| Kafka log        | Event backbone, ordered per partition stream                        | Не основная DB для произвольной истории пользователей          |
| Redis            | Presence, cache, dedup, rate limits                                 | Не durable source of truth для messages                        |
| OpenSearch       | Search по сообщениям                                                | Eventual consistency, нельзя как source of truth               |

Для собеса удобно начать с PostgreSQL + partitioning по времени/tenant/conversation hash, потом показать, где нужно перейти к wide-column/event-log модели.

---

### 15. Partitioning и sharding

Типовые ключи:

| Данные           | Хороший partition/shard key                  | Почему                               |
| ---------------- | -------------------------------------------- | ------------------------------------ |
| Messages         | `conversation_id` + time bucket              | Чтение истории по conversation       |
| Inbox projection | `user_id`                                    | Быстрый список диалогов пользователя |
| Receipts         | `message_id` или `conversation_id + user_id` | Зависит от read path                 |
| Presence         | `user_id`                                    | Lookup online state                  |
| Push tokens      | `user_id/device_id`                          | Fan-out на devices                   |
| Media metadata   | `media_id`                                   | Direct lookup                        |

Hot partition появляется, когда огромная группа или celebrity channel пишет слишком часто в один ключ. Решения:

- split channel into substreams;

- fan-out on read;

- bucket by time;

- отдельная архитектура для broadcast channels;

- rate limits и backpressure на senders.

---

### 16. API surface

Минимальный API:

| Endpoint                           | Назначение            | Senior-нюанс                               |
| ---------------------------------- | --------------------- | ------------------------------------------ |
| `POST /messages`                   | Отправить сообщение   | Idempotency key/clientMessageId обязателен |
| `GET /conversations/{id}/messages` | История               | Cursor по seq, не offset pagination        |
| `GET /inbox`                       | Список диалогов       | Projection/read model                      |
| `POST /messages/{id}/receipts`     | Delivery/read receipt | Idempotent update max-read seq             |
| `POST /conversations`              | Создать чат           | Membership validation                      |
| `POST /media/upload-url`           | Получить signed URL   | ACL, content type, size limits             |
| `GET /sync?after=...`              | Догнать events        | Gap repair после reconnect                 |

Пример idempotent send request:

```json

{

  "clientMessageId": "c508840e-8f63-4d0b-8b6f-9a2e2bd21c51",

  "conversationId": "8ec9d6ab-7641-4b9a-a8a2-8d50c8f4fb4c",

  "type": "TEXT",

  "body": "hello"

}

```

---

### 17. Java example: idempotent send

Минимальный пример бизнес-границы без привязки к конкретной DB:

```java

package demo.messenger;



import java.time.Instant;

import java.util.Optional;

import java.util.UUID;



public final class MessageSendService {

    private final MessageRepository messages;

    private final ConversationRepository conversations;

    private final OutboxRepository outbox;



    public MessageSendService(MessageRepository messages,

                              ConversationRepository conversations,

                              OutboxRepository outbox) {

        this.messages = messages;

        this.conversations = conversations;

        this.outbox = outbox;

    }



    public SendResult send(SendCommand command) {

        Optional<Message> existing = messages.findBySenderAndClientId(

                command.senderId(), command.clientMessageId());

        if (existing.isPresent()) {

            Message message = existing.get();

            return new SendResult(message.id(), message.seq(), true);

        }



        long seq = conversations.nextSequence(command.conversationId());

        Message message = new Message(

                UUID.randomUUID(),

                command.conversationId(),

                command.senderId(),

                command.clientMessageId(),

                seq,

                command.body(),

                Instant.now()

        );



        messages.insert(message);

        outbox.insert(new MessageCreatedEvent(message.id(), message.conversationId(), message.seq()));

        return new SendResult(message.id(), message.seq(), false);

    }

}



record SendCommand(UUID senderId, UUID clientMessageId, UUID conversationId, String body) {}

record SendResult(UUID serverMessageId, long conversationSeq, boolean duplicate) {}

record Message(UUID id, UUID conversationId, UUID senderId, UUID clientMessageId, long seq, String body, Instant createdAt) {}

record MessageCreatedEvent(UUID messageId, UUID conversationId, long seq) {}



interface MessageRepository {

    Optional<Message> findBySenderAndClientId(UUID senderId, UUID clientMessageId);

    void insert(Message message);

}



interface ConversationRepository {

    long nextSequence(UUID conversationId);

}



interface OutboxRepository {

    void insert(MessageCreatedEvent event);

}

```

В реальном Spring-приложении `send()` должен быть в одной `@Transactional` границе: message insert + sequence update + outbox insert.

---

### 18. WebSocket vs Push vs Sync

| Канал             | Для чего                             | Что не гарантирует                |
| ----------------- | ------------------------------------ | --------------------------------- |
| WebSocket         | Low-latency delivery online clients  | Durable delivery после disconnect |
| Push notification | Разбудить mobile/offline user        | Полную доставку payload           |
| Sync API          | Source of truth recovery             | Мгновенность                      |
| Polling fallback  | Restrictive networks/corporate proxy | Low latency при масштабе          |

Push payload должен быть минимальным: `conversationId`, `messageId`, maybe preview если политика приватности позволяет. При E2EE preview либо не отправляется, либо строится на клиенте.

---

### 19. Security

Минимум для Senior-дизайна:

| Риск                  | Решение                                                                    |
| --------------------- | -------------------------------------------------------------------------- |
| Подделка отправителя  | AuthN через OAuth2/OIDC/JWT/session token, проверка `senderId` из token    |
| Доступ к чужой беседе | Membership check на каждый send/read/media access                          |
| Replay send request   | `clientMessageId` + idempotency window                                     |
| Spam/abuse            | Rate limits per user/device/IP/conversation, abuse scoring                 |
| Token theft           | Short access tokens, refresh rotation, device revocation                   |
| Утечка push content   | Не класть sensitive body в notification payload                            |
| Enumeration users     | Rate limit contact discovery, privacy settings                             |
| E2EE metadata leakage | Минимизировать metadata, но честно назвать, что server видит routing facts |

E2EE меняет возможности сервера:

| Возможность                 | Без E2EE | С E2EE                               |
| --------------------------- | -------- | ------------------------------------ |
| Full-text search на сервере | Можно    | Нельзя по plaintext                  |
| Moderation content          | Можно    | Нельзя без client-side/report flow   |
| Server-side previews        | Можно    | Нельзя безопасно                     |
| Multi-device sync           | Проще    | Нужен key distribution per device    |
| Backup restore              | Проще    | Нужны encrypted backups/key recovery |

---

### 20. Observability

Метрики, без которых Messenger blind:

| Метрика                           | Почему важна                                |
| --------------------------------- | ------------------------------------------- |
| `send_ack_latency_ms`             | Пользовательская задержка отправки          |
| `message_persist_latency_ms`      | DB/source-of-truth health                   |
| `fanout_lag_ms`                   | Отставание delivery pipeline                |
| `websocket_connections_active`    | Capacity gateway layer                      |
| `reconnect_rate`                  | Проблемы сети/gateway deploy                |
| `offline_sync_gap_count`          | Потери realtime events или reconnect storms |
| `duplicate_client_message_count`  | Retries/timeouts/idempotency pressure       |
| `push_send_failures`              | Invalid tokens/APNs/FCM issues              |
| `receipt_lag_ms`                  | UX качества delivery/read indicators        |
| `hot_conversation_events_per_sec` | Hot partition/channel detection             |

Логи должны включать correlation:

- `messageId`;

- `clientMessageId`;

- `conversationId`;

- `senderId` в безопасной форме;

- `deviceId`;

- `gatewayId`;

- `traceId`.

---

### 21. Capacity estimation пример

Допустим:

- 10M DAU;

- 1M concurrent WebSocket connections at peak;

- 40 messages per DAU per day;

- average message payload 1 KB metadata+body;

- peak factor 5x over average;

- group fan-out average 3 recipients.

Расчёт:

| Величина                | Формула        |                   Значение |
| ----------------------- | -------------- | -------------------------: |
| Messages/day            | `10M * 40`     |                       400M |
| Average msg/sec         | `400M / 86400` |                    ~4.6K/s |
| Peak msg/sec            | `4.6K * 5`     |                     ~23K/s |
| Delivery events/sec     | `23K * 3`      |                     ~69K/s |
| Raw message storage/day | `400M * 1KB`   |                 ~400GB/day |
| WebSocket connections   | given          |                         1M |
| If 50K conns/gateway    | `1M / 50K`     | 20 gateway pods + headroom |

Senior должен сразу сказать: «400GB/day raw не равно финальному storage. Индексы, replication, receipts, media metadata, retention, compression и backups могут умножить это в несколько раз».

---

## Senior answer (30-60 секунд на собесе)

Messenger я проектирую как durable messaging system с отдельным realtime delivery layer. Write path сначала валидирует пользователя и membership, идемпотентно сохраняет сообщение с `clientMessageId`, назначает порядок внутри conversation и пишет outbox event в той же транзакции. После ACK доставка идёт асинхронно через Kafka/fan-out workers/WebSocket gateways, а offline clients догоняются через sync API по cursor/sequence.

В production важно разделять guarantees: server accepted ACK должен быть durable, WebSocket delivery обычно at-least-once, push notification best-effort, read receipts weaker consistency. Главные проблемы — дубли при retry, ordering, hot groups, reconnect storms, fan-out pressure, presence noise, mobile push limitations и E2EE trade-offs. Exactly-once end-to-end я бы не обещал; вместо этого сделал бы durable write, idempotency, deduplication, outbox, cursor-based sync и observability по lag/gaps/duplicates.

---

## Production case

Симптом: пользователи жаловались на дубли сообщений после кратких сетевых timeout-ов. На клиенте одно сообщение отображалось дважды: сначала optimistic bubble, потом два server messages с разными ids. Проблема чаще возникала в мобильной сети при потере соединения после нажатия Send.

Первичная гипотеза команды была про WebSocket redelivery: якобы fan-out worker публикует одно и то же событие два раза. Но в DB находились две разные строки `messages`, значит дубль создавался раньше delivery layer.

Что проверяли:

- сравнили `clientMessageId` в mobile logs;

- нашли, что Android иногда генерировал новый id при повторной отправке после timeout;

- проверили уникальные constraints в DB;

- включили метрику `duplicate_client_message_count`;

- посмотрели API traces: первый request успевал commit-нуться, но ACK терялся из-за network timeout;

- второй request приходил как новый message, потому что idempotency key был другим.

Root cause: idempotency была реализована на уровне server id, а не client-generated id. При retry клиент создавал новый `clientMessageId`, поэтому сервер не мог понять, что это повтор той же операции.

Фикс:

1. Клиент начал генерировать `clientMessageId` в момент создания local draft, а не при каждой network attempt.

2. Server ввёл `UNIQUE(sender_id, client_message_id)`.

3. При конфликте server возвращал уже существующий `serverMessageId` и `conversationSeq`.

4. UI стал заменять optimistic bubble по `clientMessageId`, а не добавлять новую строку.

5. В API добавили явную семантику: repeated request with same `clientMessageId` must be safe.

Схема после фикса:

```mermaid

sequenceDiagram

  participant C as Client

  participant API as API

  participant DB as DB

  C->>API: send clientMessageId=A

  API->>DB: insert unique senderId+A

  DB-->>API: committed

  API--x C: ACK lost by network

  C->>API: retry clientMessageId=A

  API->>DB: find existing by senderId+A

  DB-->>API: existing message

  API-->>C: same serverMessageId and seq

```

Как предотвратили повтор:

- добавили contract test на повтор `POST /messages` с одинаковым `clientMessageId`;

- добавили chaos test: drop ACK after DB commit;

- сделали dashboard duplicates/timeouts/retries;

- запретили client SDK пересоздавать `clientMessageId` при retry;

- добавили runbook: если дубли растут, сначала проверять idempotency, потом fan-out.

---

## Что упускают на Middle, но обязаны знать на Senior

### 1. WebSocket — не гарантия доставки

Middle часто рисует: client → WebSocket server → recipient. Senior отделяет realtime notification от durable history. Если WebSocket event потерялся, клиент должен восстановиться через sync API по cursor.

---

### 2. ACK бывает нескольких уровней

`sent`, `server accepted`, `delivered`, `read`, `push sent` — это разные states. Если их смешать, UX и support будут врать пользователю.

---

### 3. Idempotency должна быть client-driven

Server не может угадать, что два разных HTTP request — это одна попытка пользователя, если клиент не прислал стабильный operation id. Для отправки сообщения это `clientMessageId`.

---

### 4. Ordering — локальный инвариант, а не глобальный

Глобальный порядок всех сообщений в системе обычно не нужен и дорог. Нужен понятный порядок внутри conversation, иногда внутри user inbox, иногда внутри device event stream.

---

### 5. Presence нельзя проектировать как точную истину

Presence — approximate signal с TTL. Если пытаться сделать его transactional и durable, система начнёт тонуть в heartbeat-событиях.

---

### 6. Большие группы требуют другого fan-out

Подход для 1:1 не масштабируется на каналы с сотнями тысяч участников. Senior должен назвать fan-out on write/read/hybrid и hot partition.

---

### 7. E2EE — это не галочка security

E2EE ломает server-side search, moderation, previews, key recovery, multi-device bootstrap и часть abuse tooling. Нельзя просто сказать «зашифруем JWT» или «включим TLS».

---

## Типичные ошибки и антипаттерны

### 1. Сохранять сообщение после WebSocket delivery

Плохо:

```java

package demo;



public final class BadMessengerService {

    private final RealtimeGateway gateway;

    private final MessageRepository repository;



    public BadMessengerService(RealtimeGateway gateway, MessageRepository repository) {

        this.gateway = gateway;

        this.repository = repository;

    }



    public void send(Message message) {

        gateway.deliver(message);

        repository.save(message);

    }

}



interface RealtimeGateway {

    void deliver(Message message);

}



interface MessageRepository {

    void save(Message message);

}



record Message(String id, String body) {}

```

Почему плохо: если процесс упал после `deliver()` и до `save()`, получатель мог увидеть сообщение, которое нельзя восстановить из истории.

Правильно: сначала durable write + outbox, потом async delivery.

---

### 2. Offset pagination для истории

Плохо:

```http

GET /conversations/c1/messages?page=1000&size=50

```

Почему плохо: новые сообщения сдвигают страницы, большие offsets дорогие, возникают пропуски/дубли при scroll.

Лучше:

```http

GET /conversations/c1/messages?beforeSeq=18420&limit=50

```

Cursor должен быть стабильным относительно порядка conversation.

---

### 3. Хранить presence в основной DB на каждый heartbeat

Плохо:

```sql

UPDATE users SET online = true, last_seen_at = now() WHERE id = ?;

```

Если делать это каждые 10 секунд для миллионов пользователей, DB станет heartbeat-хранилищем.

Лучше: Redis/in-memory registry с TTL, а `last_seen_at` обновлять throttled/debounced.

---

### 4. Доверять push notification как доставке сообщения

Плохо: считать, что если FCM/APNs принял request, пользователь получил сообщение.

Правильно: push — только hint. После открытия приложение вызывает sync API и получает missed messages из source of truth.

---

### 5. Один Kafka topic без ключа для всех сообщений

Плохо:

```java

producer.send(new ProducerRecord<>("messages", messageJson));

```

Если key не задан, сообщения одной conversation могут попасть в разные partitions, и порядок будет неочевиден.

Лучше key by `conversationId`, если downstream рассчитывает на per-conversation order.

---

### 6. Синхронный fan-out на большую группу в request thread

Плохо:

```java

for (User recipient : group.members()) {

    gateway.deliver(recipient.id(), message);

}

```

Такой send request начинает зависеть от размера группы, состояния gateways и сети. Для больших групп это timeout factory.

Лучше: write once, publish event, fan-out async, для крупных каналов fan-out on read/hybrid.

---

### 7. Read receipt на каждое сообщение

Плохо: отправлять `READ(messageId)` для каждой строки, когда пользователь открыл чат на 500 новых сообщений.

Лучше: `readUpToSeq=N`. Это компактно, идемпотентно и лучше ложится в storage.

---

## Практика руками

1. **Idempotent send API.**

   Сделай Spring Boot endpoint `POST /messages`, таблицу `messages` с `UNIQUE(sender_id, client_message_id)`, повтори один request 10 раз параллельно. Проверяемый результат: в DB одна строка, все responses возвращают один `serverMessageId`.

2. **Cursor-based history.**

   Реализуй `GET /conversations/{id}/messages?beforeSeq=&limit=` и тест, где между двумя запросами вставляются новые messages. Проверяемый результат: нет дублей/пропусков при scroll назад.

3. **Outbox delivery.**

   В одной транзакции сохраняй message и outbox event. Отдельный worker публикует event в Kafka или fake broker. Проверяемый результат: crash между DB commit и publish не теряет event.

4. **WebSocket reconnect repair.**

   Напиши простой WebSocket gateway + sync endpoint. Искусственно отключи клиента на 5 сообщений. Проверяемый результат: после reconnect клиент запрашивает missed messages по cursor.

5. **Presence TTL.**

   Реализуй Redis-like presence registry через `ConcurrentHashMap` + scheduled cleanup. Проверяемый результат: user становится offline без явного logout после истечения TTL.

6. **Fan-out simulation.**

   Напиши Java benchmark: group size 10, 1 000, 100 000; сравни sync fan-out и async queue. Проверяемый результат: latency request thread не должна расти линейно с размером группы.

7. **Capacity estimation.**

   Посчитай для 1M, 10M, 100M DAU: messages/sec, delivery events/sec, storage/day, gateway pods, Kafka partitions. Проверяемый результат: таблица с assumptions и bottlenecks.

---

## Interview questions

1. Какие функциональные и нефункциональные требования ты уточнишь перед дизайном Messenger?

2. Почему WebSocket не является source of truth для доставки сообщений?

3. Чем отличаются `sent`, `server accepted`, `delivered`, `read` и `push sent`?

4. Как сделать отправку сообщения идемпотентной?

5. Почему `clientMessageId` должен генерироваться на клиенте до первой network attempt?

6. Как обеспечить порядок сообщений внутри conversation?

7. Нужен ли глобальный порядок всех сообщений в системе?

8. Какой partition key ты выберешь для Kafka topic `MessageCreated`?

9. Что будет, если одна большая группа станет hot partition?

10. Как пользователь догоняет пропущенные сообщения после offline?

11. Почему offset pagination плохо подходит для истории чата?

12. Как спроектировать cursor для истории сообщений?

13. Как работает fan-out on write?

14. Как работает fan-out on read?

15. Когда нужен hybrid fan-out?

16. Как хранить unread count?

17. Почему unread count часто eventually consistent?

18. Как моделировать read receipt для группы?

19. Почему `readUpToSeq` лучше, чем receipt на каждое сообщение?

20. Где хранить delivery receipts?

21. Как устроить multi-device delivery?

22. Чем device-level delivery отличается от user-level read?

23. Как отозвать устройство пользователя?

24. Как хранить push tokens?

25. Почему push notification не доказывает доставку?

26. Что класть в push payload, если есть privacy requirements?

27. Как проектировать media upload?

28. Почему media не стоит проксировать через message API?

29. Как делать virus scan и thumbnail generation?

30. Как поменяется дизайн при E2EE?

31. Что сервер видит при E2EE даже без доступа к plaintext?

32. Как E2EE влияет на server-side search?

33. Как делать contact discovery безопаснее?

34. Как защищаться от spam и message floods?

35. Как rate limit-ить send message?

36. Как проектировать presence?

37. Почему presence нельзя считать точным состоянием?

38. Как пережить gateway restart без потери сообщений?

39. Как сделать graceful shutdown WebSocket gateway?

40. Какие метрики ты заведёшь для Messenger?

41. Как найти, что fan-out lag растёт?

42. Как диагностировать дубли сообщений?

43. Как диагностировать пропуски после reconnect?

44. Что делать, если DB write path стал bottleneck?

45. Когда PostgreSQL перестаёт быть хорошим выбором для message history?

46. Какой data model выбрать для Cassandra/Scylla?

47. Как реализовать outbox для message events?

48. Почему distributed transaction между DB и Kafka обычно не выбирают?

49. Как спроектировать миграцию message store без downtime?

50. Какие части системы можно сделать eventually consistent, а какие нельзя?

---

## Дополнительные follow-up вопросы по теме

1. Какой SLA/SLO ты бы задал для send ACK и realtime delivery?

2. Что произойдёт, если fan-out worker доставил сообщение, но не смог записать delivery metric?

3. Как обеспечить ordering при нескольких producers на одну conversation?

4. Как обрабатывать edit/delete message?

5. Delete message должен удалять физически или ставить tombstone?

6. Как сделать GDPR/right-to-delete в message store?

7. Как реализовать disappearing messages?

8. Как retention policy влияет на backup и search?

9. Как делать message search в больших группах?

10. Как синхронизировать search index с message store?

11. Что делать, если search index отстал на 10 минут?

12. Как сделать pinned messages?

13. Как реализовать reactions без перегруза receipts storage?

14. Как хранить threads/replies?

15. Как моделировать mentions?

16. Как доставлять typing indicator только участникам conversation?

17. Как throttling typing events отличается от throttling messages?

18. Как сделать group membership versioning?

19. Что будет, если пользователь вышел из группы между send и fan-out?

20. Как определить ACL для старых сообщений после удаления участника?

21. Как проектировать admin/moderation events?

22. Как избежать N+1 при загрузке inbox?

23. Как обновлять last message preview в inbox?

24. Что делать, если preview содержит удалённое сообщение?

25. Как сделать pinned conversation и archive conversation?

26. Как считать unread count при нескольких devices?

27. Как обрабатывать clock skew между клиентами?

28. Почему server timestamp обычно важнее client timestamp?

29. Как не сломать UX при optimistic UI и server reject?

30. Как хранить failed local messages на клиенте?

31. Какой retry policy нужен для send message?

32. Почему нельзя бесконечно retry-ить media upload?

33. Как проектировать DLQ для message events?

34. Что делать с poison message в fan-out worker?

35. Как backpressure должен работать на gateway?

36. Как ограничивать memory per WebSocket connection?

37. Как выдержать reconnect storm после deploy?

38. Как sticky sessions помогают или мешают WebSocket layer?

39. Как gateway находит recipient connection в другом pod/region?

40. Как проектировать multi-region messaging?

41. Active-active или active-passive для Messenger?

42. Как конфликтуют ordering и multi-region latency?

43. Как сделать regional failover без потери accepted messages?

44. Как проектировать DR для message store?

45. Что мониторить в Kafka для Messenger?

46. Когда Redis Pub/Sub не подходит как основной event bus?

47. Когда RabbitMQ лучше Kafka для части Messenger?

48. Как тестировать Messenger без реального mobile push?

49. Какие contract tests нужны между API, gateway и fan-out worker?

50. Как доказать на нагрузочном тесте, что система не теряет сообщения?

---

## Шпаргалка на 30 секунд

- Messenger = durable write path + async realtime delivery + offline sync repair.

- Server ACK можно давать только после durable write; WebSocket/push не source of truth.

- Idempotency: stable `clientMessageId` + unique constraint + same response on retry.

- Ordering обычно нужен per conversation, не globally.

- Delivery semantics: accepted, delivered, read, push sent — разные состояния.

- Presence/typing best-effort с TTL, не transactional truth.

- Large groups требуют fan-out strategy: write/read/hybrid.

- E2EE меняет search, moderation, previews, multi-device и key recovery.

---

## Что почитать дальше

1. [Slack Engineering — Real-time Messaging](https://slack.engineering/real-time-messaging/) — редкий production-разбор gateway/channel/presence архитектуры; полезно для Senior-level real-time design.

2. [RFC 6455 — The WebSocket Protocol](https://datatracker.ietf.org/doc/html/rfc6455) — базовый протокол WebSocket: handshake, frames, origin model; нужен, чтобы не говорить о WebSocket как о магии.

3. [Firebase Cloud Messaging — Message priority](https://firebase.google.com/docs/cloud-messaging/android-message-priority) — показывает, почему push notifications нельзя считать гарантированной доставкой сообщения.

4. [Signal Protocol Documentation](https://signal.org/docs/) — если хочешь отдельно закрыть E2EE: Double Ratchet, X3DH, sealed sender; это уже отдельная глубокая тема.

5. [Habr — WebSocket глазами системного аналитика и архитектора](https://habr.com/ru/companies/T1Holding/articles/1052342/) — русскоязычный материал про WebSocket layer как транспорт, а не место для всей бизнес-логики.

6. [Microservices.io — Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html) — базовый паттерн для безопасной публикации `MessageCreated` после DB commit.

7. [Designing Data-Intensive Applications, Martin Kleppmann](https://dataintensive.net/) — главы про replication, partitioning, streams и consistency; лучшая база для рассуждений о Messenger storage/event log.

8. YouTube search direction: `WhatsApp system design interview ByteByteGo`, `Slack real-time messaging architecture`, `Messenger system design Gaurav Sen` — смотреть не как истину, а как тренировку структуры ответа.

---

## Недостающие смежные темы

- [[08_Integration_Kafka_Redis/WebSocket|WebSocket]] — транспортный слой Messenger: connection lifecycle, scaling, backpressure, security.

- [[08_Integration_Kafka_Redis/Kafka Delivery Semantics|Kafka Delivery Semantics]] — delivery guarantees, retries, producer/consumer failure modes.

- [[08_Integration_Kafka_Redis/Kafka Idempotency|Kafka Idempotency]] — deduplication и producer/consumer идемпотентность для event pipeline.

- [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]] — безопасная связка DB write и event publish.

- [[08_Integration_Kafka_Redis/Redis Caching Patterns|Redis Caching Patterns]] — presence, rate limits, connection registry, dedup cache.

- [[09_System_Design/API Design|API Design]] — send/sync/history endpoints, idempotency, pagination, error model.

- [[06_Spring_Enterprise/Spring Security JWT OAuth2 OIDC|Spring Security JWT OAuth2 OIDC]] — authentication, device sessions, token revocation.

- [[09_System_Design/Capacity Estimation|Capacity Estimation]] — расчёт QPS, WebSocket connections, storage/day, fan-out pressure.

- [[08_Integration_Kafka_Redis/Circuit Breaker Retry Timeout Backoff|Circuit Breaker Retry Timeout Backoff]] — retries без duplicate send и overload.

- [[12_Observability_Production/Observability Master Map|Observability Master Map]] — tracing accepted→published→delivered path, lag/gaps/duplicates.

- `End-to-End Encryption for Backend Engineers` — отдельная заметка нужна, потому что E2EE радикально меняет search, moderation, multi-device и backups.

- `Multi-region Messaging` — отдельная заметка нужна для ordering, active-active, regional failover и data residency.
