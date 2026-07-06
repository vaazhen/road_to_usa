---
type: skill
area: Integration
level: senior
status: weak
current_score: 2
target_score: 3
priority: P1
review: 2026-07-03
tags:
  - senior
  - java-backend
  - integration
related:
---

  - "[[06_Spring_Enterprise/Spring Security JWT OAuth2 OIDC|Spring Security JWT OAuth2 OIDC]]"

  - "[[06_Spring_Enterprise/Spring Testing Strategy|Spring Testing Strategy]]"

  - "[[06_Spring_Enterprise/WebFlux Reactor|WebFlux Reactor]]"

  - "[[08_Integration_Kafka_Redis/Circuit Breaker Retry Timeout Backoff|Circuit Breaker Retry Timeout Backoff]]"

  - "[[08_Integration_Kafka_Redis/RabbitMQ Basics|RabbitMQ Basics]]"

  - "[[08_Integration_Kafka_Redis/Kafka Master Map|Kafka Master Map]]"

  - "[[08_Integration_Kafka_Redis/Redis Caching Patterns|Redis Caching Patterns]]"

  - "[[12_Observability_Production/Observability Master Map|Observability Master Map]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]]"

  - "[[08_Integration_Kafka_Redis/gRPC Basics|gRPC Basics]]"

---

# WebSocket

## TL;DR

WebSocket — это долгоживущее full-duplex соединение поверх TCP, которое стартует как HTTP Upgrade, а потом превращается в поток фреймов между клиентом и сервером.

Для Senior Java Backend главное не «как написать чат», а как держать тысячи соединений без утечек, как авторизовать handshake и каждое STOMP-сообщение, как переживать reconnect, backpressure, sticky sessions, broker relay, idle timeouts и деплой без массового обрыва клиентов.

Версия в этой заметке: Java 21+, Spring Boot 3.x/4.x, Spring Framework 6.x/7.x, Spring WebSocket MVC/STOMP, WebFlux WebSocket, Spring Security, RabbitMQ/ActiveMQ как STOMP broker relay, Kubernetes/ingress/load balancer.

---

## Mental model

Представь не HTTP-запрос, а телефонный звонок в диспетчерскую.

Обычный REST — это письмо: клиент отправил запрос, сервер ответил, связь закончилась. WebSocket — это звонок: сначала клиент дозвонился через обычную телефонную линию HTTP, сказал «переключи меня в режим прямого разговора», сервер ответил `101 Switching Protocols`, и дальше обе стороны могут говорить когда угодно, пока звонок не завершён.

Где метафора ломается так же, как реальный WebSocket:

- звонок занимает линию: каждое соединение держит память, session state, buffers и file descriptor;

- если абонент молчит, непонятно, жив он или сеть умерла: нужны ping/pong или STOMP heartbeats;

- если диспетчерская перезапустилась, звонок пропал: клиент обязан делать reconnect и resubscribe;

- если абонент говорит быстрее, чем оператор записывает, сообщения копятся в очереди: это backpressure/slow consumer;

- если звонок перевели в другую диспетчерскую посреди разговора, состояние потерялось: нужны sticky sessions или внешняя messaging-инфраструктура;

- если клиент говорит «я Вася» внутри разговора, это не значит, что ему можно верить: identity надо установить на handshake/CONNECT и валидировать authorization на inbound messages.

> [!danger]

> WebSocket — не «быстрый REST». Это stateful connection management. У тебя появляется новая operational-плоскость: session lifecycle, reconnect storm, idle timeout, message buffering, auth refresh, load balancer behavior и graceful shutdown.

---

## Как это работает внутри

WebSocket начинается как HTTP-запрос с заголовками `Upgrade: websocket` и `Connection: Upgrade`. Если сервер принимает переход, он возвращает `101 Switching Protocols`. После этого поверх того же TCP-соединения идут WebSocket frames: text, binary и control frames (`ping`, `pong`, `close`).

```mermaid

sequenceDiagram

  participant B as Browser

  participant LB as Load Balancer

  participant S as Spring App

  B->>LB: GET /ws Upgrade: websocket

  LB->>S: forward Upgrade request

  S-->>LB: 101 Switching Protocols

  LB-->>B: 101 Switching Protocols

  B->>S: WebSocket frame text/binary

  S->>B: WebSocket frame text/binary

  S-->>B: ping / close when needed

```

Raw WebSocket сам по себе не задаёт формат бизнес-сообщений. Он только даёт трубу. Поэтому в Spring backend обычно выбирают один из двух подходов:

| Подход               | Что это                                        | Когда брать                                           | Главный риск                                                             |
| -------------------- | ---------------------------------------------- | ----------------------------------------------------- | ------------------------------------------------------------------------ |
| Raw WebSocket        | Сам обрабатываешь текстовые/бинарные frames    | Игры, кастомный протокол, low-level control           | Придётся самому делать routing, auth, error protocol, subscriptions      |
| STOMP over WebSocket | Поверх WebSocket идёт messaging-протокол STOMP | Чаты, уведомления, подписки, topic/user queues        | Кажется простым, но broker, user destinations и scale быстро усложняются |
| WebFlux WebSocket    | Reactive handler поверх WebFlux/Reactor        | Streaming, non-blocking IO, reactive stack            | Нельзя блокировать event loop                                            |
| SSE                  | Только server-to-client stream по HTTP         | Уведомления, live feed без client-to-server сообщений | Нет полноценного full-duplex                                             |
| Long polling         | Повторяющиеся HTTP-запросы                     | Legacy/proxy-heavy environments                       | Больше overhead и хуже latency                                           |

> [!info]

> На Senior-собесе хороший ответ начинается с выбора транспорта. Если нужны только server-to-client уведомления, часто лучше SSE, а не WebSocket.

---

### Базовый протокол

WebSocket handshake проверяет, что клиент реально хочет перейти на протокол WebSocket. В браузере этот handshake делает `new WebSocket("wss://...")`.

Ключевые детали:

| Деталь                     | Что значит                       | Senior-нюанс                                                  |
| -------------------------- | -------------------------------- | ------------------------------------------------------------- |
| `101 Switching Protocols`  | Сервер согласился на Upgrade     | После этого это уже не обычный HTTP request/response          |
| `Sec-WebSocket-Key`        | Случайный client nonce           | Сервер считает `Sec-WebSocket-Accept` как proof handshake     |
| `Origin`                   | Откуда браузер открыл соединение | Нужно проверять allowed origins, особенно с cookies           |
| `Sec-WebSocket-Protocol`   | Subprotocol negotiation          | Например `v10.stomp`, custom protocol                         |
| `Sec-WebSocket-Extensions` | Extensions negotiation           | Например compression, но она может быть опасна для памяти/CPU |
| Client masking             | Browser client маскирует frames  | Требование протокола для client-to-server traffic             |
| Ping/Pong                  | Liveness на уровне WebSocket     | Не заменяет бизнес-level delivery guarantees                  |
| Close code                 | Причина закрытия                 | Нужна для диагностики disconnect/reconnect проблем            |

---

### Spring MVC WebSocket raw handler

Raw handler нужен, когда ты хочешь контролировать протокол сам.

```java

package demo.websocket.raw;



import org.springframework.context.annotation.Configuration;

import org.springframework.web.socket.CloseStatus;

import org.springframework.web.socket.TextMessage;

import org.springframework.web.socket.WebSocketSession;

import org.springframework.web.socket.config.annotation.EnableWebSocket;

import org.springframework.web.socket.config.annotation.WebSocketConfigurer;

import org.springframework.web.socket.config.annotation.WebSocketHandlerRegistry;

import org.springframework.web.socket.handler.TextWebSocketHandler;



@Configuration

@EnableWebSocket

class RawWebSocketConfig implements WebSocketConfigurer {

    @Override

    public void registerWebSocketHandlers(WebSocketHandlerRegistry registry) {

        registry.addHandler(new EchoHandler(), "/ws/raw")

            .setAllowedOriginPatterns("https://app.example.com");

    }



    static final class EchoHandler extends TextWebSocketHandler {

        @Override

        public void afterConnectionEstablished(WebSocketSession session) {

            System.out.println("connected: " + session.getId());

        }



        @Override

        protected void handleTextMessage(WebSocketSession session, TextMessage message) throws Exception {

            session.sendMessage(new TextMessage("echo: " + message.getPayload()));

        }



        @Override

        public void afterConnectionClosed(WebSocketSession session, CloseStatus status) {

            System.out.println("closed: " + session.getId() + " " + status);

        }

    }

}

```

Raw handler выглядит простым, но production-цена высокая: нужно самому решать message schema, versioning, authz, rate limit, slow consumers, reconnect, duplicate messages, error frames и tracing.

---

### Spring STOMP over WebSocket

STOMP даёт messaging-модель: client отправляет `SEND`, подписывается через `SUBSCRIBE`, сервер маршрутизирует сообщения в application handlers или broker destinations.

```mermaid
flowchart LR
  C[Browser STOMP Client] --> E[/ws endpoint/]
  E --> IC[clientInboundChannel]
  IC --> AH["@MessageMapping handlers"]
  AH --> OC[clientOutboundChannel]
  AH --> B[Simple Broker or Broker Relay]
  B --> OC
  OC --> C
```

Минимальная Spring-конфигурация:

```java

package demo.websocket.stomp;



import org.springframework.context.annotation.Configuration;

import org.springframework.messaging.simp.config.MessageBrokerRegistry;

import org.springframework.web.socket.config.annotation.EnableWebSocketMessageBroker;

import org.springframework.web.socket.config.annotation.StompEndpointRegistry;

import org.springframework.web.socket.config.annotation.WebSocketMessageBrokerConfigurer;



@Configuration

@EnableWebSocketMessageBroker

class StompWebSocketConfig implements WebSocketMessageBrokerConfigurer {

    @Override

    public void registerStompEndpoints(StompEndpointRegistry registry) {

        registry.addEndpoint("/ws")

            .setAllowedOriginPatterns("https://app.example.com");

    }



    @Override

    public void configureMessageBroker(MessageBrokerRegistry registry) {

        registry.setApplicationDestinationPrefixes("/app");

        registry.enableSimpleBroker("/topic", "/queue");

        registry.setUserDestinationPrefix("/user");

    }

}

```

Controller:

```java

package demo.websocket.stomp;



import java.time.Instant;

import org.springframework.messaging.handler.annotation.MessageMapping;

import org.springframework.messaging.handler.annotation.Payload;

import org.springframework.messaging.handler.annotation.SendTo;

import org.springframework.stereotype.Controller;



@Controller

class ChatController {

    @MessageMapping("/chat.send")

    @SendTo("/topic/room")

    ChatMessage send(@Payload ChatMessage message) {

        return new ChatMessage(message.from(), message.text(), Instant.now());

    }

}



record ChatMessage(String from, String text, Instant createdAt) {

}

```

Клиентская логика концептуально такая:

```javascript

const socket = new WebSocket("wss://api.example.com/ws");

const stomp = Stomp.over(socket);

stomp.connect({}, () => {

  stomp.subscribe("/topic/room", message => console.log(message.body));

  stomp.send("/app/chat.send", {}, JSON.stringify({ from: "alice", text: "hi" }));

});

```

---

### Simple broker vs broker relay

Spring `enableSimpleBroker` — это in-memory broker внутри приложения. Он нормален для local/demo/small single-node сценариев, но не является полноценной брокерной системой.

| Вариант                  | Где живёт broker                                   | Подходит для                                                  | Не подходит для                                                           |
| ------------------------ | -------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `enableSimpleBroker`     | Внутри Spring app                                  | MVP, single node, low traffic, простые broadcasts             | Multi-node, durable messaging, сложные ack/retry, high fan-out            |
| `enableStompBrokerRelay` | RabbitMQ/ActiveMQ через STOMP relay                | Cluster, broker-level routing, shared pub/sub между app nodes | Когда нужен raw Kafka-style log или сложная event streaming semantics     |
| Kafka behind app         | App сама читает Kafka и пушит в WebSocket sessions | Event streaming + live UI                                     | Direct browser-to-Kafka model, per-client subscriptions без gateway layer |
| Redis Pub/Sub behind app | Лёгкий fan-out между nodes                         | Простые notifications                                         | Durable delivery, replay, consumer groups                                 |

Broker relay пример:

```java

package demo.websocket.stomp;



import org.springframework.context.annotation.Configuration;

import org.springframework.messaging.simp.config.MessageBrokerRegistry;

import org.springframework.web.socket.config.annotation.EnableWebSocketMessageBroker;

import org.springframework.web.socket.config.annotation.WebSocketMessageBrokerConfigurer;



@Configuration

@EnableWebSocketMessageBroker

class BrokerRelayConfig implements WebSocketMessageBrokerConfigurer {

    @Override

    public void configureMessageBroker(MessageBrokerRegistry registry) {

        registry.setApplicationDestinationPrefixes("/app");

        registry.enableStompBrokerRelay("/topic", "/queue")

            .setRelayHost("rabbitmq")

            .setRelayPort(61613)

            .setClientLogin("stomp-user")

            .setClientPasscode("stomp-pass")

            .setSystemLogin("stomp-system")

            .setSystemPasscode("stomp-system-pass");

        registry.setUserDestinationPrefix("/user");

    }

}

```

> [!warning]

> External broker помогает с fan-out между нодами, но не отменяет stateful WebSocket sessions. Конкретное TCP/WebSocket-соединение всё равно живёт на конкретной app node.

---

### User destinations

`/user/queue/...` — это не обычный topic. Spring мапит user destination на конкретные session-specific destinations пользователя.

```java

package demo.websocket.user;



import org.springframework.messaging.simp.SimpMessagingTemplate;

import org.springframework.stereotype.Service;



@Service

class NotificationService {

    private final SimpMessagingTemplate messagingTemplate;



    NotificationService(SimpMessagingTemplate messagingTemplate) {

        this.messagingTemplate = messagingTemplate;

    }



    void notifyUser(String username, Notification notification) {

        messagingTemplate.convertAndSendToUser(username, "/queue/notifications", notification);

    }

}



record Notification(String title, String body) {

}

```

Клиент подписывается не на `/user/{username}/queue/notifications`, а обычно на `/user/queue/notifications`. Сервер сам разрешит destination по `Principal`.

---

### Security model

WebSocket security состоит из двух разных этапов:

1. HTTP handshake security: обычные Spring Security filters, cookies, session, JWT, CORS/origin checks.

2. Messaging security после Upgrade: inbound STOMP frames, `CONNECT`, `SEND`, `SUBSCRIBE`, destination-level authorization.

```mermaid

sequenceDiagram

  participant C as Client

  participant F as Spring Security HTTP Filters

  participant H as Handshake

  participant I as ChannelInterceptor

  participant M as @MessageMapping

  C->>F: GET /ws Upgrade + Cookie/JWT

  F->>H: authenticated Principal or reject

  H-->>C: 101 Switching Protocols

  C->>I: STOMP CONNECT headers

  I->>I: validate token/user/session

  C->>I: SUBSCRIBE /topic/admin

  I->>I: authorize destination

  I->>M: SEND /app/action

```

Важные нюансы:

| Риск                                                  | Почему возникает                               | Что делать                                                                        |
| ----------------------------------------------------- | ---------------------------------------------- | --------------------------------------------------------------------------------- |
| Browser не даёт custom headers в native WebSocket API | `new WebSocket(url)` ограничен                 | Использовать cookie auth, query token с осторожностью или STOMP CONNECT headers   |
| Cookies автоматически уходят на WebSocket endpoint    | Возможен cross-site WebSocket abuse            | Проверять `Origin`, CSRF для STOMP CONNECT, allowed origins                       |
| HTTP auth не равен message authz                      | После upgrade идут frames, а не HTTP endpoints | Проверять `CONNECT`, `SEND`, `SUBSCRIBE` через ChannelInterceptor/security config |
| JWT истёк во время соединения                         | Соединение долгоживущее                        | Вводить reconnect/refresh policy или закрывать session по expiration              |
| Client подписался на чужой destination                | Destination — это input от клиента             | Authorize subscriptions, не доверять destination из UI                            |
| Token в query string попал в logs                     | URL часто логируется proxy/app                 | Лучше STOMP headers или cookie + CSRF/origin controls                             |

Пример проверки JWT в STOMP `CONNECT` через `ChannelInterceptor`:

```java

package demo.websocket.security;



import java.security.Principal;

import org.springframework.messaging.Message;

import org.springframework.messaging.MessageChannel;

import org.springframework.messaging.simp.stomp.StompCommand;

import org.springframework.messaging.simp.stomp.StompHeaderAccessor;

import org.springframework.messaging.support.ChannelInterceptor;

import org.springframework.messaging.support.MessageHeaderAccessor;



final class JwtStompAuthInterceptor implements ChannelInterceptor {

    private final JwtVerifier jwtVerifier;



    JwtStompAuthInterceptor(JwtVerifier jwtVerifier) {

        this.jwtVerifier = jwtVerifier;

    }



    @Override

    public Message<?> preSend(Message<?> message, MessageChannel channel) {

        StompHeaderAccessor accessor = MessageHeaderAccessor.getAccessor(message, StompHeaderAccessor.class);

        if (accessor == null || accessor.getCommand() != StompCommand.CONNECT) {

            return message;

        }



        String authorization = accessor.getFirstNativeHeader("Authorization");

        if (authorization == null || !authorization.startsWith("Bearer ")) {

            throw new IllegalArgumentException("Missing bearer token");

        }



        Principal principal = jwtVerifier.verify(authorization.substring("Bearer ".length()));

        accessor.setUser(principal);

        return message;

    }

}



interface JwtVerifier {

    Principal verify(String token);

}

```

Подключение interceptor:

```java

package demo.websocket.security;



import org.springframework.context.annotation.Configuration;

import org.springframework.messaging.simp.config.ChannelRegistration;

import org.springframework.web.socket.config.annotation.WebSocketMessageBrokerConfigurer;



@Configuration

class WebSocketInboundConfig implements WebSocketMessageBrokerConfigurer {

    private final JwtVerifier jwtVerifier;



    WebSocketInboundConfig(JwtVerifier jwtVerifier) {

        this.jwtVerifier = jwtVerifier;

    }



    @Override

    public void configureClientInboundChannel(ChannelRegistration registration) {

        registration.interceptors(new JwtStompAuthInterceptor(jwtVerifier));

    }

}

```

> [!danger]

> Никогда не считай, что если WebSocket endpoint защищён, то все сообщения внутри соединения автоматически безопасны. Для STOMP нужно отдельно думать про `CONNECT`, `SUBSCRIBE`, `SEND` и destination authorization.

---

### Threading и backpressure

В Servlet stack WebSocket sessions обслуживаются контейнером и Spring messaging channels. В STOMP у тебя есть inbound/outbound channels, task executors, broker channel и потенциальные очереди.

| Проблема           | Симптом                                            | Корень                                            | Фикс                                                               |
| ------------------ | -------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------------------------ |
| Slow consumer      | Растёт heap, outbound queue, latency               | Клиент не успевает читать                         | Лимиты send buffer/time, disconnect slow clients, smaller messages |
| Blocking handler   | Падают throughput и heartbeats                     | В `@MessageMapping` делается DB/HTTP без контроля | Отдельный executor, async pipeline, timeout, bulkhead              |
| Fan-out spike      | CPU/GC spike при одном событии                     | Одно событие пушится тысячам sessions             | Broker relay, batching, throttling, topic partitioning             |
| Reconnect storm    | После deploy тысячи clients reconnect одновременно | Нет jitter/backoff                                | Client exponential backoff + jitter, graceful shutdown             |
| Unbounded messages | Клиент шлёт большие payloads                       | Нет лимитов                                       | Message size limits, validation, rate limit                        |

---

### Scaling в Kubernetes

WebSocket соединение stateful. Даже если приложение stateless по REST, WebSocket gateway фактически держит состояние подключений.

```mermaid

flowchart TD

  C1[Client A] --> LB[Ingress / Load Balancer]

  C2[Client B] --> LB

  LB --> P1[Pod 1 WebSocket sessions]

  LB --> P2[Pod 2 WebSocket sessions]

  P1 --> B[External Broker / Redis / Kafka]

  P2 --> B

  B --> P1

  B --> P2

```

На что смотреть:

| Тема                | Что проверить                                                                                |
| ------------------- | -------------------------------------------------------------------------------------------- |
| Sticky sessions     | Нужны ли они для твоей модели user/session state                                             |
| Idle timeout        | LB/ingress/server должны иметь timeout больше heartbeat interval                             |
| Graceful shutdown   | Pod должен перестать принимать новые соединения, дождаться или корректно закрыть старые      |
| Horizontal scaling  | Больше pods не перераспределяют уже открытые sessions автоматически                          |
| Broker availability | Если broker relay умер, WebSocket app может принимать connections, но не доставлять messages |
| Max connections     | Лимиты file descriptors, memory per session, container threads, proxy limits                 |
| Deployment strategy | Rolling update без jitter/backoff может создать reconnect storm                              |

---

### Observability

Для WebSocket недостаточно обычных HTTP metrics. После handshake приложение живёт в другом режиме.

Минимальный набор метрик:

| Метрика                            | Зачем нужна                                                |
| ---------------------------------- | ---------------------------------------------------------- |
| `websocket.sessions.active`        | Сколько соединений реально держим                          |
| `websocket.sessions.opened/closed` | Видеть reconnect storm и churn                             |
| `websocket.close.codes`            | Диагностика idle timeout, policy violation, server restart |
| `stomp.messages.inbound/outbound`  | Нагрузка по frames/messages                                |
| `stomp.messages.errors`            | Ошибки protocol/auth/validation                            |
| `stomp.subscriptions.active`       | Сколько подписок держим                                    |
| `websocket.outbound.queue.size`    | Slow consumers и риск OOM                                  |
| `websocket.send.latency`           | Понимать, когда delivery деградирует                       |
| `broker.relay.connected`           | Health внешнего STOMP broker                               |
| `reconnect.rate`                   | Клиентская стабильность и deployment impact                |

Простой session counter:

```java

package demo.websocket.metrics;



import java.util.concurrent.atomic.AtomicInteger;

import io.micrometer.core.instrument.MeterRegistry;

import org.springframework.context.ApplicationListener;

import org.springframework.stereotype.Component;

import org.springframework.web.socket.messaging.SessionConnectEvent;

import org.springframework.web.socket.messaging.SessionDisconnectEvent;



@Component

class WebSocketSessionMetrics implements ApplicationListener<org.springframework.context.ApplicationEvent> {

    private final AtomicInteger activeSessions = new AtomicInteger();



    WebSocketSessionMetrics(MeterRegistry registry) {

        registry.gauge("websocket.sessions.active", activeSessions);

    }



    @Override

    public void onApplicationEvent(org.springframework.context.ApplicationEvent event) {

        if (event instanceof SessionConnectEvent) {

            activeSessions.incrementAndGet();

        }

        if (event instanceof SessionDisconnectEvent) {

            activeSessions.decrementAndGet();

        }

    }

}

```

---

## Senior answer (30-60 секунд на собесе)

WebSocket — это persistent full-duplex соединение: начинается через HTTP Upgrade, потом обе стороны обмениваются frames поверх одного TCP connection. В Spring можно работать либо raw WebSocket handler-ами, либо чаще через STOMP over WebSocket, где есть destinations, subscriptions, `@MessageMapping`, simple broker или broker relay.

В production WebSocket нужен для real-time UX: чаты, уведомления, live dashboards, collaborative editing, trading/game updates. Под капотом критичны handshake/auth, session lifecycle, heartbeat, reconnect, slow consumers, message limits, sticky sessions, broker relay и observability активных соединений.

Ломается на том, что REST-привычки не работают: connection stateful, HTTP security не покрывает все inbound messages, load balancer может убить idle connection, simple broker не масштабируется между pods, а reconnect storm после deploy может положить backend. Trade-off: низкая latency и двусторонняя связь против сложной эксплуатации. Не стоит брать WebSocket, если достаточно SSE, обычного polling, push notifications или request/response API.

---

## Production case

Симптом: после каждого rolling deployment у сервиса уведомлений на 5-7 минут росли CPU, GC pause, `5xx` на REST endpoints и количество failed WebSocket reconnects. Пользователи видели «online/offline» мигание и дубли уведомлений.

Архитектура была такая:

```mermaid

flowchart LR

  UI[Browser clients] --> ING[Nginx Ingress]

  ING --> A1[notification-service pod 1]

  ING --> A2[notification-service pod 2]

  A1 --> R[(Redis Pub/Sub)]

  A2 --> R

```

Гипотезы:

1. Redis не выдерживает fan-out.

2. Ingress режет idle WebSocket connections.

3. Spring simple broker теряет subscriptions.

4. Клиент reconnect-ится без backoff.

5. Pods завершаются без graceful close.

Как проверяли:

- добавили метрики active sessions, reconnect rate, close codes, outbound queue size;

- посмотрели ingress logs и close codes;

- сняли thread dumps во время deploy;

- проверили client JS reconnect policy;

- подняли staging с 20k synthetic WebSocket clients;

- включили логи `SessionDisconnectEvent` и timestamp до `SIGTERM` pod-а.

Root cause оказался составной:

- Kubernetes отправлял `SIGTERM`, pod почти сразу закрывал WebSocket sessions;

- клиенты reconnect-ились мгновенно, без jitter;

- ingress распределял reconnect wave по живым pods;

- каждое подключение заново делало auth request и несколько subscriptions;

- server отправлял missed notifications без idempotency key, поэтому часть клиентов получала дубли.

Фикс:

1. Добавили client exponential backoff с jitter.

2. На server-side ввели graceful shutdown: pod перестаёт принимать новые handshakes, отправляет close frame с custom reason и ждёт drain window.

3. Увеличили ingress idle timeout и согласовали его с heartbeat interval.

4. Добавили лимиты на subscriptions per session и message size.

5. Добавили idempotency key в notification payload и client-side dedup на короткое окно.

6. Разнесли REST auth pressure через cache/token verification локально.

7. Добавили dashboard: active sessions by pod, reconnect rate, close codes, outbound queue size.

Результат: reconnect peak после deploy упал примерно на порядок, GC spikes исчезли, duplicate notification incidents прекратились.

> [!tip]

> Production WebSocket-инциденты редко чинятся одной строчкой. Обычно это смесь LB timeout, lifecycle, client reconnect policy, auth pressure, metrics gap и отсутствия deduplication.

---

## Что упускают на Middle, но обязаны знать на Senior

### 1. WebSocket после handshake уже не обычный HTTP

HTTP security filters участвуют в handshake, но дальше идут frames. Если используется STOMP, нужно отдельно думать про `CONNECT`, `SEND`, `SUBSCRIBE`, destination authorization и user identity.

---

### 2. Simple broker не равен production broker

`enableSimpleBroker` удобен, но он in-memory. В multi-node системе он не даёт нормальную cross-node coordination, durable delivery, broker-level observability и полноценное управление нагрузкой.

---

### 3. WebSocket sessions — stateful resource

Каждое соединение держит память, buffers, subscription state и lifecycle. Горизонтальное масштабирование не такое же, как для REST: старые connections не переедут на новый pod сами.

---

### 4. Heartbeat должен быть согласован с proxy timeout

Если LB закрывает idle connections через 60 секунд, а heartbeat идёт раз в 2 минуты, ты получишь массовые disconnects. Heartbeat interval должен быть меньше самого агрессивного idle timeout по пути.

---

### 5. Backpressure и slow consumers важнее красивого API

Один медленный клиент может копить outbound messages. Без лимитов на send buffer, payload size и queue size WebSocket превращается в memory leak.

---

### 6. Reconnect — часть протокола приложения

WebSocket не гарантирует вечное соединение. Клиент обязан уметь reconnect, resubscribe, восстановить missed state и не положить backend reconnect storm-ом.

---

### 7. Delivery guarantees не появляются автоматически

WebSocket доставляет frames по live TCP-соединению. Если соединение умерло, приложение само решает: replay, missed messages, idempotency, deduplication, ack protocol, cursor или просто best-effort.

---

## Типичные ошибки и антипаттерны

### 1. Разрешить все origins

Плохо:

```java

registry.addEndpoint("/ws")

    .setAllowedOriginPatterns("*");

```

Почему ломается: если auth основан на cookies, чужой сайт может инициировать WebSocket connection от имени пользователя. Это не классический REST CORS в привычном виде; origin policy нужно контролировать отдельно.

Лучше:

```java

registry.addEndpoint("/ws")

    .setAllowedOriginPatterns("https://app.example.com", "https://admin.example.com");

```

---

### 2. Проверить JWT только на REST, но не на STOMP CONNECT

Плохо:

```java

// HTTP endpoints protected, but STOMP messages are trusted implicitly.

@MessageMapping("/admin.broadcast")

public void broadcast(AdminCommand command) {

    // sends to everyone

}

```

Почему ломается: WebSocket endpoint может быть открыт для handshake, а inbound STOMP messages требуют отдельной проверки principal/roles/destination.

Лучше: проверять `CONNECT`, `SUBSCRIBE`, `SEND` через Spring Security messaging или `ChannelInterceptor`.

---

### 3. Использовать simple broker в multi-node как будто он общий

Плохо:

```java

registry.enableSimpleBroker("/topic", "/queue");

```

И потом ожидать, что `pod-1` знает подписки `pod-2`. Simple broker внутри каждого pod-а. Для cluster fan-out нужен broker relay, Redis/Kafka bridge или отдельная gateway architecture.

---

### 4. Делать blocking HTTP/DB calls прямо в message handler без timeout

Плохо:

```java

@MessageMapping("/price.refresh")

@SendTo("/topic/prices")

Price refresh(PriceRequest request) {

    return remotePricingClient.loadPrice(request.symbol());

}

```

Почему ломается: при burst нагрузке handlers начинают висеть на внешнем API, inbound executor забивается, heartbeats и обработка новых frames деградируют.

Лучше: timeout, bulkhead, async boundary и backpressure policy.

---

### 5. Не ограничивать размер сообщений

Плохо: принимать JSON любого размера и десериализовать его в memory.

Почему ломается: один клиент может отправить большой frame, вызвать memory pressure или дорогую JSON-десериализацию.

Что делать: server container message size limits, validation, rate limit, max subscriptions, max payload length на application-level.

---

### 6. Не проектировать reconnect/resubscribe

Плохо: клиент после disconnect просто делает мгновенный reconnect в цикле.

```javascript

function connect() {

  const ws = new WebSocket("wss://api.example.com/ws");

  ws.onclose = connect;

}

```

Лучше: exponential backoff + jitter + max delay + resubscribe + state sync.

```javascript

let attempt = 0;

function nextDelayMs() {

  const base = Math.min(30000, 500 * Math.pow(2, attempt++));

  return base + Math.floor(Math.random() * 1000);

}

function connect() {

  const ws = new WebSocket("wss://api.example.com/ws");

  ws.onopen = () => { attempt = 0; };

  ws.onclose = () => setTimeout(connect, nextDelayMs());

}

```

---

### 7. Пытаться через WebSocket заменить Kafka/RabbitMQ

WebSocket — это транспорт до клиента, а не durable event log. Если нужно хранить события, replay, consumer groups, retention, exactly-once-like processing, ordering по partitions — это задача брокера/БД, а не WebSocket.

---

## Практика руками

1. **Сделай STOMP echo-chat.**

   Spring Boot + `spring-boot-starter-websocket`, endpoint `/ws`, application prefix `/app`, topic `/topic/room`, `@MessageMapping`. Проверяемый результат: два browser tabs получают broadcast.

2. **Добавь user-specific notifications.**

   Подключи `SimpMessagingTemplate.convertAndSendToUser`, подпишись на `/user/queue/notifications`. Проверяемый результат: Alice не видит сообщения Bob.

3. **Реализуй JWT на STOMP CONNECT.**

   Напиши `ChannelInterceptor`, достань `Authorization` из native headers, установи `Principal`. Проверяемый результат: без токена `CONNECT` падает, с токеном можно подписаться.

4. **Поймай reconnect storm на локальном стенде.**

   Запусти 500-1000 клиентов скриптом, убей pod/app, сравни reconnect без jitter и с jitter. Проверяемый результат: график reconnect rate резко отличается.

5. **Проверь idle timeout.**

   Поставь nginx/traefik перед app, настрой idle timeout меньше heartbeat. Проверяемый результат: соединения стабильно закрываются. Потом уменьши heartbeat interval и проверь стабилизацию.

6. **Сделай WebSocket integration test.**

   Подними `@SpringBootTest(webEnvironment = RANDOM_PORT)`, подключи `WebSocketStompClient`, отправь сообщение и дождись ответа через `BlockingQueue`. Проверяемый результат: тест проверяет реальный handshake/STOMP flow.

7. **Добавь Micrometer metrics.**

   Посчитай active sessions, connects/disconnects, close codes. Проверяемый результат: Actuator/Prometheus показывает активные WebSocket sessions.

---

## Interview questions

1. Чем WebSocket отличается от HTTP polling и SSE?

2. Как происходит WebSocket handshake и зачем нужен `101 Switching Protocols`?

3. Что такое STOMP и зачем он нужен поверх WebSocket?

4. Чем raw WebSocket handler отличается от `@MessageMapping` в Spring?

5. Как работает `/user/queue/...` в Spring STOMP и почему клиент не должен подписываться на `/user/{username}/...`?

6. Почему `enableSimpleBroker` плохо подходит для multi-node production?

7. Как авторизовать WebSocket handshake и STOMP messages?

8. Что произойдёт, если load balancer имеет idle timeout меньше heartbeat interval?

9. Как защититься от slow consumer и unbounded outbound queue?

10. Как сделать graceful shutdown WebSocket gateway в Kubernetes?

11. Как проектировать reconnect/resubscribe protocol на клиенте?

12. Когда лучше выбрать SSE вместо WebSocket?

---

## 50 follow-up questions

1. Какие HTTP headers участвуют в WebSocket Upgrade?

2. Зачем нужен `Sec-WebSocket-Key`?

3. Что сервер кладёт в `Sec-WebSocket-Accept`?

4. Почему WebSocket использует TCP, но не является обычным HTTP после handshake?

5. Какие бывают WebSocket frame types?

6. Чем text frame отличается от binary frame?

7. Для чего нужны ping/pong frames?

8. Что такое close code и какие close codes стоит логировать?

9. Почему browser WebSocket client не может поставить произвольный `Authorization` header?

10. Какие есть варианты передачи JWT при WebSocket connection?

11. Почему JWT в query string опасен?

12. Как cookies влияют на WebSocket security?

13. Что проверяет `Origin` header и почему он важен?

14. Чем CORS отличается от WebSocket origin checks?

15. Зачем Spring Security требует CSRF token для STOMP `CONNECT`?

16. Где проходит HTTP security filter chain при WebSocket?

17. Почему после Upgrade нельзя полагаться только на REST endpoint authorization?

18. Как авторизовать `SUBSCRIBE` на destination?

19. Как запретить клиенту подписку на чужой private destination?

20. Что такое `Principal` в Spring WebSocket?

21. Как работает `convertAndSendToUser`?

22. Что такое `clientInboundChannel`?

23. Что такое `clientOutboundChannel`?

24. Где использовать `ChannelInterceptor`?

25. Чем `@MessageMapping` похож на `@RequestMapping` и чем принципиально отличается?

26. Что такое application destination prefix `/app`?

27. Что такое broker destination prefix `/topic` и `/queue`?

28. Когда хватит `enableSimpleBroker`?

29. Когда нужен `enableStompBrokerRelay`?

30. Какие broker-level гарантии даёт RabbitMQ через STOMP relay?

31. Почему STOMP over WebSocket не равен Kafka consumer protocol?

32. Как масштабировать WebSocket gateway на несколько pods?

33. Когда нужны sticky sessions?

34. Что происходит с открытыми WebSocket sessions при rolling deployment?

35. Как сделать graceful shutdown для WebSocket sessions?

36. Что такое reconnect storm?

37. Как должен выглядеть client backoff policy?

38. Зачем нужен jitter?

39. Как клиент восстанавливает subscriptions после reconnect?

40. Как клиент узнаёт, какие сообщения он пропустил?

41. Нужен ли idempotency key в WebSocket messages?

42. Как проектировать ack protocol поверх raw WebSocket?

43. Как ограничить payload size?

44. Как найти slow consumers?

45. Какие метрики WebSocket нужно вывести в Prometheus?

46. Какие logs нужны для расследования disconnect incident?

47. Как тестировать WebSocket integration flow в Spring?

48. Как нагрузочно тестировать WebSocket connections?

49. Когда лучше выбрать SSE?

50. Когда WebSocket лучше не использовать вообще?

---

## Шпаргалка на 30 секунд

- WebSocket = HTTP Upgrade → `101` → persistent full-duplex frames over TCP.

- Raw WebSocket даёт трубу; STOMP добавляет `CONNECT/SEND/SUBSCRIBE`, destinations, broker и `@MessageMapping`.

- Security делится на handshake auth и message-level authz; проверяй `CONNECT`, `SEND`, `SUBSCRIBE`.

- Simple broker — in-memory, не production-cluster broker.

- Production risks: idle timeout, reconnect storm, slow consumers, unbounded buffers, graceful shutdown, broker relay health.

- WebSocket не даёт durable delivery/replay сам по себе; для этого нужны idempotency, cursors, DB/broker или отдельный event log.

---

## Что почитать дальше

1. [RFC 6455 — The WebSocket Protocol](https://datatracker.ietf.org/doc/html/rfc6455) — первоисточник: handshake, frames, masking, close, security model.

2. [Spring Framework Reference — WebSockets](https://docs.spring.io/spring-framework/reference/web/websocket.html) — официальная документация по raw WebSocket, SockJS и STOMP в Spring MVC stack.

3. [Spring Framework Reference — STOMP](https://docs.spring.io/spring-framework/reference/web/websocket/stomp.html) — architecture, message flow, broker, destinations, annotated handlers.

4. [Spring Boot Reference — WebSockets](https://docs.spring.io/spring-boot/reference/messaging/websockets.html) — что Boot auto-configures и какие dependencies нужны для MVC/WebFlux.

5. [Spring Security Reference — WebSocket Security](https://docs.spring.io/spring-security/reference/servlet/integrations/websocket.html) — CSRF на `CONNECT`, same-origin, authorization для inbound messages.

6. [MDN — WebSocket API](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API) — быстро освежить browser API, client lifecycle и ограничения.

7. [Spring Guide — Using WebSocket to build an interactive web application](https://spring.io/guides/gs/messaging-stomp-websocket) — короткий официальный hands-on пример STOMP over WebSocket.

8. [Хабр — Пишем чат с использованием Spring Boot и WebSockets](https://habr.com/ru/companies/otus/articles/516702/) — русскоязычный практический разбор Spring Boot + STOMP на примере чата.

9. [Хабр — Spring Boot и вебсокеты: едем в кластер](https://habr.com/ru/articles/743252/) — полезно именно для Senior: user destinations, cluster и ограничения простого подхода.

10. [Хабр — Spring WebSocket. How it works?](https://habr.com/ru/articles/342790/) — хорошее объяснение handshake headers и внутренней механики.

11. [Хабр — Тестирование WebSocket+STOMP соединения через Postman](https://habr.com/ru/articles/895784/) — практичный материал про тестирование STOMP frames и нюанс с NULL terminator.

12. [YouTube — Connecting WebSocket SockJS + STOMP Spring Boot REST](https://www.youtube.com/watch?v=TtcCbDddhrI) — русскоязычный быстрый видео-пример подключения SockJS/STOMP.

13. [YouTube — Spring Boot & WebSockets: Build a Real-Time Chat App](https://www.youtube.com/watch?v=TywlS9iAZCM) — англоязычный walkthrough для повторения базовой реализации.

14. [Baeldung — Intro to WebSockets with Spring](https://www.baeldung.com/websockets-spring) — не первоисточник, но удобен как прикладная шпаргалка по конфигурации.

---

## Недостающие смежные темы

- [[06_Spring_Enterprise/Spring Security JWT OAuth2 OIDC|Spring Security JWT OAuth2 OIDC]] — нужна для нормальной авторизации handshake/STOMP `CONNECT` и token refresh strategy.

- [[06_Spring_Enterprise/WebFlux Reactor|WebFlux Reactor]] — нужен, если WebSocket endpoint работает на reactive stack и нельзя блокировать event loop.

- [[08_Integration_Kafka_Redis/RabbitMQ Basics|RabbitMQ Basics]] — нужен для понимания STOMP broker relay и fan-out через внешний broker.

- [[08_Integration_Kafka_Redis/Kafka Master Map|Kafka Master Map]] — нужен, чтобы не путать WebSocket delivery до клиента с durable event streaming внутри backend.

- [[08_Integration_Kafka_Redis/Redis Caching Patterns|Redis Caching Patterns]] — рядом как лёгкий pub/sub/fan-out слой между WebSocket gateway pods.

- [[08_Integration_Kafka_Redis/Circuit Breaker Retry Timeout Backoff|Circuit Breaker Retry Timeout Backoff]] — нужен для client reconnect policy, downstream timeouts и защиты от reconnect storm.

- [[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]] — readiness/liveness/graceful shutdown критичны для WebSocket pods.

- [[12_Observability_Production/Observability Master Map|Observability Master Map]] — без metrics/logs/traces WebSocket-инциденты почти неразбираемы.

- [[06_Spring_Enterprise/Spring Testing Strategy|Spring Testing Strategy]] — нужен для integration tests WebSocket/STOMP flows.

- [[08_Integration_Kafka_Redis/gRPC Basics|gRPC Basics]] — полезно сравнить persistent HTTP/2 RPC streams с WebSocket real-time UI transport.
