---
type: skill
area: Spring
level: senior
status: weak
current_score: 2
target_score: 4
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - spring
related:
---

---

# Spring Security JWT OAuth2 OIDC

## TL;DR

Spring Security в связке с JWT/OAuth2/OIDC обычно решает две разные задачи: API проверяет `Bearer` access token как Resource Server, а web-приложение логинит пользователя через Authorization Server как OAuth2/OIDC Client.

OAuth2 отвечает за delegated authorization, OIDC добавляет authentication и `id_token`, JWT — это только формат токена, а не протокол безопасности. На Senior-уровне важно не «поставить фильтр JWT», а правильно разделить роли, валидировать issuer/audience/signature/expiry, не путать `id_token` с `access_token` и понимать, где нужна session, а где stateless API.

Версия в этой заметке: Spring Security 6.5/7.x, Spring Boot 3.x/4.x, Java 21–25. OAuth 2.1 на 2026 год остаётся draft, но RFC 9700 OAuth 2.0 Security Best Current Practice уже стоит считать baseline.

---

## Mental model

Представь бизнес-центр с тремя зонами.

На ресепшене сидит Authorization Server. Он проверяет личность человека, спрашивает согласие и выдаёт пропуск. Пропуск может быть короткоживущим access token. Иногда вместе с ним выдаётся паспортная справка `id_token`, где написано, кто этот человек. Это OIDC.

Охрана на этаже — Resource Server. Она не логинит человека заново и не спрашивает пароль. Она берёт пропуск, проверяет подпись, срок действия, кто выдал, для какого здания он выписан, и решает, можно ли пройти в конкретную комнату.

Клиентское приложение — секретарь, который отправляет человека на ресепшен и потом носит пропуск к лифтам. Если секретарь хранит пропуск на столе, его украдут. Если отдаёт охране паспортную справку вместо пропуска, охрана может случайно пустить не туда.

Где модель ломается как реальный OAuth/OIDC:

- access token — это не «личность пользователя», а право доступа к resource;

- `id_token` доказывает login в client, но не должен использоваться как bearer token для API;

- bearer token работает как наличные: кто держит токен, тот может им воспользоваться;

- если охрана не проверяет `aud`, токен для соседнего здания может открыть твою дверь;

- если все права лежат в JWT на 24 часа, отозвать доступ быстро почти невозможно;

- если пропуск положили в URL, он попадёт в логи, browser history, proxy и analytics.

> [!danger] Главное различие

> OAuth2 — про доступ к ресурсу. OIDC — про вход пользователя. JWT — формат токена. Spring Security — механизм проверки и применения этих решений в приложении.

---

## Как это работает внутри

### Роли в OAuth2/OIDC

| Роль                 | Что делает                        | В Spring Security                                        |
| -------------------- | --------------------------------- | -------------------------------------------------------- |
| Resource Owner       | Пользователь или владелец ресурса | Обычно `Principal`                                       |
| Client               | Приложение, которое хочет доступ  | `oauth2Login()`, `oauth2Client()`                        |
| Authorization Server | Выдаёт токены                     | Keycloak/Auth0/Okta/Entra ID/Spring Authorization Server |
| Resource Server      | API, которое принимает токен      | `oauth2ResourceServer().jwt()`                           |
| User-Agent           | Browser/mobile app                | Вне backend, но влияет на flow                           |

> [!tip] Senior signal

> Один сервис может быть одновременно Resource Server и OAuth2 Client: например, принимает JWT от пользователя и сам ходит в downstream API через client credentials или token relay.

### OAuth2, OIDC и JWT

| Технология | Что это                              | Что не надо путать                                 |
| ---------- | ------------------------------------ | -------------------------------------------------- |
| OAuth2     | Authorization framework              | Не authentication protocol сам по себе             |
| OIDC       | Identity layer поверх OAuth2         | Не замена access control в API                     |
| JWT        | JSON Web Token format                | Не гарантия безопасности без validation            |
| JWK/JWKS   | Публичные ключи для проверки подписи | Не источник прав пользователя сам по себе          |
| Scope      | Разрешение, выданное client-у        | Не всегда domain role                              |
| Claim      | Поле внутри token                    | Не доверять без проверки issuer/signature/audience |

### Два основных режима Spring Security

#### 1. Resource Server: backend API принимает Bearer JWT

```mermaid

flowchart TD

    A[HTTP request] --> B[SecurityFilterChain]

    B --> C[BearerTokenAuthenticationFilter]

    C --> D[Extract Authorization: Bearer token]

    D --> E[JwtDecoder]

    E --> F[Fetch/cache JWKS]

    F --> G[Validate signature]

    G --> H[Validate iss/exp/nbf/aud]

    H --> I[JwtAuthenticationConverter]

    I --> J[Authentication in SecurityContext]

    J --> K[Authorization rules / @PreAuthorize]

    K --> L[Controller]

```

Минимальный Resource Server:

```java

package demo.security;



import org.springframework.context.annotation.Bean;

import org.springframework.context.annotation.Configuration;

import org.springframework.security.config.annotation.web.builders.HttpSecurity;

import org.springframework.security.web.SecurityFilterChain;



@Configuration

class ApiSecurityConfig {



    @Bean

    SecurityFilterChain api(HttpSecurity http) throws Exception {

        return http

            .authorizeHttpRequests(auth -> auth

                .requestMatchers("/actuator/health").permitAll()

                .requestMatchers("/admin/**").hasAuthority("SCOPE_admin")

                .anyRequest().authenticated()

            )

            .oauth2ResourceServer(oauth2 -> oauth2.jwt())

            .build();

    }

}

```

Configuration:

```yaml

spring:

  security:

    oauth2:

      resourceserver:

        jwt:

          issuer-uri: https://idp.example.com/realms/acme

```

Что происходит при `issuer-uri`:

1. Spring узнаёт metadata Authorization Server через discovery endpoint.

2. Находит `jwks_uri`.

3. Загружает публичные ключи.

4. Проверяет подпись JWT.

5. Проверяет стандартные claims: срок действия, issuer и базовые временные ограничения.

6. Превращает claims в `Authentication`.

7. Применяет URL/method authorization.

> [!warning] Audience

> Проверку `aud` часто нужно настраивать явно. Если API не проверяет audience, оно может принять access token, выписанный для другого resource server.

Пример validator для `aud`:

```java

package demo.security;



import java.util.List;

import org.springframework.context.annotation.Bean;

import org.springframework.context.annotation.Configuration;

import org.springframework.security.oauth2.core.DelegatingOAuth2TokenValidator;

import org.springframework.security.oauth2.core.OAuth2Error;

import org.springframework.security.oauth2.core.OAuth2TokenValidator;

import org.springframework.security.oauth2.core.OAuth2TokenValidatorResult;

import org.springframework.security.oauth2.jwt.Jwt;

import org.springframework.security.oauth2.jwt.JwtDecoder;

import org.springframework.security.oauth2.jwt.JwtDecoders;

import org.springframework.security.oauth2.jwt.JwtValidators;

import org.springframework.security.oauth2.jwt.NimbusJwtDecoder;



@Configuration

class JwtValidationConfig {



    @Bean

    JwtDecoder jwtDecoder() {

        String issuer = "https://idp.example.com/realms/acme";

        NimbusJwtDecoder decoder = JwtDecoders.fromIssuerLocation(issuer);



        OAuth2TokenValidator<Jwt> issuerValidator = JwtValidators.createDefaultWithIssuer(issuer);

        OAuth2TokenValidator<Jwt> audienceValidator = jwt -> {

            List<String> audience = jwt.getAudience();

            if (audience.contains("orders-api")) {

                return OAuth2TokenValidatorResult.success();

            }

            return OAuth2TokenValidatorResult.failure(

                new OAuth2Error("invalid_token", "Missing required audience", null)

            );

        };



        decoder.setJwtValidator(new DelegatingOAuth2TokenValidator<>(issuerValidator, audienceValidator));

        return decoder;

    }

}

```

#### 2. OAuth2/OIDC Login: web app логинит пользователя через провайдера

```mermaid

sequenceDiagram

    participant Browser

    participant App as Spring OAuth2 Client

    participant AS as Authorization Server / OIDC Provider



    Browser->>App: GET /private

    App-->>Browser: 302 /oauth2/authorization/keycloak

    Browser->>AS: Authorization request + state + nonce + PKCE

    AS-->>Browser: Login + consent

    Browser->>App: /login/oauth2/code/keycloak?code=...&state=...

    App->>AS: Exchange code for tokens

    AS-->>App: id_token + access_token + refresh_token optional

    App->>App: Validate id_token / load user

    App-->>Browser: Session cookie

```

OIDC login config:

```java

package demo.security;



import org.springframework.context.annotation.Bean;

import org.springframework.context.annotation.Configuration;

import org.springframework.security.config.annotation.web.builders.HttpSecurity;

import org.springframework.security.web.SecurityFilterChain;



@Configuration

class WebSecurityConfig {



    @Bean

    SecurityFilterChain web(HttpSecurity http) throws Exception {

        return http

            .authorizeHttpRequests(auth -> auth

                .requestMatchers("/", "/login", "/assets/**").permitAll()

                .anyRequest().authenticated()

            )

            .oauth2Login(oauth2 -> oauth2

                .loginPage("/login")

            )

            .build();

    }

}

```

Configuration:

```yaml

spring:

  security:

    oauth2:

      client:

        registration:

          keycloak:

            client-id: web-client

            client-secret: ${OIDC_CLIENT_SECRET}

            scope: openid,profile,email

        provider:

          keycloak:

            issuer-uri: https://idp.example.com/realms/acme

```

Важный вывод: `oauth2Login()` обычно создаёт session-based web login. Browser дальше ходит в приложение с session cookie, а не с JWT напрямую. Это нормально для server-rendered web или BFF-паттерна.

### Где JWT реально проверяется

JWT validation состоит из нескольких независимых проверок:

| Проверка      | Что защищает                 | Типичный баг                               |
| ------------- | ---------------------------- | ------------------------------------------ |
| Signature     | Токен не подделан            | Принимать `alg=none` или не тот algorithm  |
| `iss`         | Токен от правильного issuer  | Принимать токены из dev/stage/чужого realm |
| `aud`         | Токен предназначен этому API | Token substitution между сервисами         |
| `exp`         | Токен не истёк               | Длинные access token на часы/дни           |
| `nbf`         | Токен ещё не стал валидным   | Clock skew между узлами                    |
| `scope`/roles | Есть нужное право            | Путать scope и domain role                 |
| `typ`         | Тип токена ожидаемый         | Принять ID token вместо access token       |

> [!danger] Interview trap

> Если JWT подписан валидным ключом, этого недостаточно. Нужно проверить, кому он выдан (`aud`), кем (`iss`), когда (`exp`/`nbf`) и какой это тип токена.

### Scope, authority и role mapping

Spring Resource Server по умолчанию часто превращает `scope` или `scp` в authorities с префиксом `SCOPE_`.

Пример: claim `scope: "orders.read orders.write"` → authorities:

```text

SCOPE_orders.read

SCOPE_orders.write

```

Если IdP кладёт роли нестандартно, например Keycloak:

```json

{

  "realm_access": {

    "roles": ["admin", "support"]

  },

  "resource_access": {

    "orders-api": {

      "roles": ["orders-reader"]

    }

  }

}

```

нужен custom converter:

```java

package demo.security;



import java.util.ArrayList;

import java.util.Collection;

import java.util.List;

import java.util.Map;

import org.springframework.core.convert.converter.Converter;

import org.springframework.security.core.GrantedAuthority;

import org.springframework.security.core.authority.SimpleGrantedAuthority;

import org.springframework.security.oauth2.jwt.Jwt;

import org.springframework.security.oauth2.server.resource.authentication.JwtAuthenticationToken;



final class KeycloakJwtAuthenticationConverter implements Converter<Jwt, JwtAuthenticationToken> {



    @Override

    public JwtAuthenticationToken convert(Jwt jwt) {

        List<GrantedAuthority> authorities = new ArrayList<>();



        Map<String, Object> realmAccess = jwt.getClaim("realm_access");

        if (realmAccess != null) {

            Object roles = realmAccess.get("roles");

            if (roles instanceof Collection<?> values) {

                for (Object role : values) {

                    authorities.add(new SimpleGrantedAuthority("ROLE_" + role));

                }

            }

        }



        return new JwtAuthenticationToken(jwt, authorities, jwt.getSubject());

    }

}

```

Подключение:

```java

package demo.security;



import org.springframework.context.annotation.Bean;

import org.springframework.context.annotation.Configuration;

import org.springframework.security.config.annotation.web.builders.HttpSecurity;

import org.springframework.security.web.SecurityFilterChain;



@Configuration

class KeycloakSecurityConfig {



    @Bean

    SecurityFilterChain api(HttpSecurity http) throws Exception {

        return http

            .authorizeHttpRequests(auth -> auth

                .requestMatchers("/admin/**").hasRole("admin")

                .anyRequest().authenticated()

            )

            .oauth2ResourceServer(oauth2 -> oauth2

                .jwt(jwt -> jwt.jwtAuthenticationConverter(new KeycloakJwtAuthenticationConverter()))

            )

            .build();

    }

}

```

> [!warning] Role mapping

> Не делай `hasRole("admin")`, пока не доказал, что `ROLE_admin` реально появился в `Authentication`. Большая часть «Spring Security сломан» — это неправильный mapping claims в authorities.

### Stateless API vs session web app

| Сценарий                  | Рекомендуемый подход                                  | Почему                                             |
| ------------------------- | ----------------------------------------------------- | -------------------------------------------------- |
| Public REST API           | Resource Server + Bearer access token                 | Stateless, удобно для gateway/mobile/service calls |
| Server-rendered web       | `oauth2Login()` + session cookie                      | Токены остаются на server side                     |
| SPA + API                 | Authorization Code + PKCE, часто BFF лучше            | Меньше риска утечки token в browser                |
| Service-to-service        | Client Credentials + short-lived token                | Нет пользователя, есть client identity             |
| Need immediate revocation | Opaque token + introspection или короткий JWT         | JWT нельзя мгновенно отозвать без blacklist        |
| Internal platform         | Gateway validates + services validate critical claims | Не доверять только perimeter security              |

### JWT vs opaque token

| Критерий      | JWT                             | Opaque token                        |
| ------------- | ------------------------------- | ----------------------------------- |
| Validation    | Локально по подписи             | Через introspection endpoint        |
| Latency       | Ниже                            | Выше из-за network call/cache       |
| Revocation    | Сложнее                         | Проще                               |
| Token size    | Больше                          | Меньше                              |
| Claim leakage | Claims видны holder-у           | Claims скрыты                       |
| Key rotation  | Нужно правильно кэшировать JWKS | На стороне AS                       |
| Подходит для  | High-throughput APIs            | Высокий контроль доступа/revocation |

> [!tip] Практическое правило

> JWT хорош для частых API-запросов с коротким TTL. Opaque лучше, если нужен централизованный контроль, revocation, policy decision на каждый запрос или минимизация данных в token.

### Как Spring Security фильтрует запрос

```mermaid

flowchart LR

    A[Servlet Container] --> B[DelegatingFilterProxy]

    B --> C[FilterChainProxy]

    C --> D[SecurityFilterChain match]

    D --> E[CORS/CSRF/session filters]

    E --> F[Authentication filter]

    F --> G[ExceptionTranslationFilter]

    G --> H[AuthorizationFilter]

    H --> I[Controller]

```

Ключевой Senior-момент: Spring Security — это не один JWT filter. Это цепочка фильтров. Если добавить свой custom filter «перед всеми», можно обойти CSRF/CORS/exception handling/authorization semantics или сломать order.

Связка с [[06_Spring_Enterprise/Spring Bean Lifecycle|Spring Bean Lifecycle]]: `SecurityFilterChain` — обычный Spring bean, но фактически его подхватывает infrastructure через `DelegatingFilterProxy` и `FilterChainProxy`.

Связка с [[06_Spring_Enterprise/Spring Boot Autoconfiguration|Spring Boot Autoconfiguration]]: `spring-boot-starter-oauth2-resource-server` и `spring-boot-starter-oauth2-client` включают нужную auto-configuration, но только при наличии properties/classes.

Связка с [[06_Spring_Enterprise/Spring AOP|Spring AOP]]: method security (`@PreAuthorize`) работает через proxy/AOP-like infrastructure, поэтому self-invocation и proxy boundaries важны.

---

## Senior answer (30-60 секунд на собесе)

Spring Security с JWT/OAuth2/OIDC я разделяю по ролям. Если это API, оно обычно Resource Server: достаёт Bearer token, валидирует JWT через issuer/JWKS, проверяет signature, expiry, issuer, audience, превращает claims в authorities и применяет authorization rules. Если это web login, приложение становится OAuth2/OIDC Client: делает Authorization Code flow, валидирует `id_token`, создаёт user session и хранит authorized client server-side.

В production это нужно, чтобы не писать самодельный JWT filter, не хранить пароли в сервисах и централизовать identity/access через IdP. Ломается чаще всего на путанице `id_token`/`access_token`, отсутствии `aud` validation, слишком долгих JWT, хранении токенов в browser localStorage, неправильном mapping roles/scopes и попытке отозвать stateless JWT как session.

Trade-offs: JWT быстрый и автономный, но плохо отзывается и может раскрывать claims; opaque token контролируемее, но требует introspection. Не стоит использовать JWT как server-side session, не стоит использовать OAuth2 для простой внутренней проверки без модели trust boundaries, и почти никогда не надо писать свой token format или custom crypto.

---

## Production case

### Симптом

После миграции на единый Keycloak realm один internal service начал принимать токены, выписанные для другого API. Пользователь с доступом к `billing-api` мог дернуть часть endpoints в `orders-api`, если в токене была похожая роль `support`.

### Гипотезы

- Неправильный `SecurityFilterChain` order.

- Gateway прокидывает старый token.

- Keycloak кладёт общие realm roles.

- Spring Security неправильно маппит `scope`.

- JWT decoder принимает токены от wrong issuer.

### Как проверяли

Сначала включили debug logs:

```properties

logging.level.org.springframework.security=DEBUG

logging.level.org.springframework.security.oauth2=TRACE

```

Потом сравнили decoded JWT для двух API:

```json

{

  "iss": "https://idp.company.com/realms/prod",

  "aud": ["billing-api"],

  "azp": "support-portal",

  "realm_access": {

    "roles": ["support"]

  },

  "exp": 1760000000

}

```

В `orders-api` стоял только `issuer-uri`. Подпись, issuer и expiry были валидны. Audience `orders-api` никто не проверял. Role converter брал `realm_access.roles` и делал `ROLE_support` для любого токена из realm.

### Root cause

Resource Server валидировал «токен от нашего IdP», но не валидировал «токен предназначен именно этому API». Это классический token substitution bug. Дополнительно права были взяты из global realm roles, а не из resource-specific roles/scopes.

### Фикс

1. Добавили `aud` validator на каждый Resource Server.

2. Перешли с global role mapping на resource-specific claims.

3. Разделили authorities:

   - `SCOPE_orders.read`

   - `SCOPE_orders.write`

   - `ROLE_orders_support`

4. Добавили integration tests с токеном от wrong audience.

5. В gateway перестали считать validation достаточной для всех downstream services.

Пример тестовой проверки:

```java

package demo.security;



import static org.springframework.security.test.web.servlet.request.SecurityMockMvcRequestPostProcessors.jwt;

import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;

import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;



import org.junit.jupiter.api.Test;

import org.springframework.beans.factory.annotation.Autowired;

import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;

import org.springframework.boot.test.context.SpringBootTest;

import org.springframework.test.web.servlet.MockMvc;



@SpringBootTest

@AutoConfigureMockMvc

class OrdersSecurityTest {



    @Autowired

    MockMvc mvc;



    @Test

    void rejectsTokenWithWrongAudience() throws Exception {

        mvc.perform(get("/orders")

                .with(jwt().jwt(token -> token.audience(java.util.List.of("billing-api")))))

            .andExpect(status().isForbidden());

    }

}

```

> [!danger] Что предотвратило повтор

> Security regression tests должны проверять не только happy path, но и wrong issuer, wrong audience, expired token, missing scope, wrong token type, malformed role claims.

---

## Что упускают на Middle, но обязаны знать на Senior

### 1. OAuth2 не равен login

OAuth2 сам по себе про delegated authorization. Login появляется через OIDC, потому что OIDC добавляет `id_token`, subject, nonce, UserInfo и standard claims.

Middle-ответ: «OAuth2 — это логин через Google».

Senior-ответ: «OAuth2 даёт access delegation, OIDC даёт authentication layer. Для login нужен OIDC, а не голый OAuth2».

### 2. JWT validation — это не только подпись

Подпись отвечает только на вопрос «токен выдал владелец private key». Она не отвечает, можно ли этому токену идти в этот API.

Минимальный production checklist:

| Claim             |     Проверять? | Почему                               |
| ----------------- | -------------: | ------------------------------------ |
| `iss`             |             да | Правильный issuer/realm/tenant       |
| `aud`             |             да | Токен для этого API                  |
| `exp`             |             да | Срок жизни                           |
| `nbf`             |             да | Not-before и clock skew              |
| `scope`/roles     |             да | Доступ к операции                    |
| `typ`             |     желательно | Не принять ID token как access token |
| `azp`/`client_id` |         иногда | Ограничение client-а                 |
| `tenant`/`org`    | в multi-tenant | Tenant isolation                     |

### 3. Token lifetime и revocation — архитектурное решение

JWT нельзя нормально «удалить из всех сервисов», если он уже выдан и все проверяют его локально. Можно делать blacklist, но это превращает stateless JWT в stateful session с распределённой проверкой.

Senior должен предложить варианты:

- короткий TTL access token;

- refresh token rotation;

- opaque token + introspection;

- event-driven cache invalidation для критичных прав;

- step-up auth для опасных операций;

- не класть volatile permissions в long-lived JWT.

### 4. Browser security меняет выбор архитектуры

Если SPA хранит access token в `localStorage`, XSS превращается в token theft. Если использовать cookie, появляется CSRF. BFF-паттерн часто лучше: browser держит httpOnly secure cookie, backend держит tokens server-side.

### 5. Scope — не всегда role

`scope=orders.read` — это право client-а запросить доступ к resource. `ROLE_ADMIN` — часто domain role пользователя. Иногда их можно маппить, но это осознанная модель, а не автоматическое равенство.

### 6. Gateway validation не заменяет service validation

В zero trust/internal platform нормальный сервис всё равно должен проверять важные claims. Иначе misconfigured gateway route или internal bypass превращается в privilege escalation.

### 7. Spring Security order важнее, чем кажется

Security — это filter chain. Несколько `SecurityFilterChain` выбираются по matcher. Неправильный matcher/order может оставить endpoint без auth или применить form login к API.

### 8. Spring Authorization Server — отдельная ответственность

Resource Server и OAuth2 Client — типичные роли backend service. Authorization Server — отдельный security product. Поднимать свой AS стоит только если есть команда, threat model, key management, compliance и поддержка протоколов.

---

## Типичные ошибки и антипаттерны

### 1. Самодельный JWT filter вместо Resource Server

Плохо:

```java

package demo.bad;



import java.io.IOException;

import jakarta.servlet.FilterChain;

import jakarta.servlet.ServletException;

import jakarta.servlet.http.HttpServletRequest;

import jakarta.servlet.http.HttpServletResponse;

import org.springframework.web.filter.OncePerRequestFilter;



class BadJwtFilter extends OncePerRequestFilter {



    @Override

    protected void doFilterInternal(

        HttpServletRequest request,

        HttpServletResponse response,

        FilterChain chain

    ) throws ServletException, IOException {

        String token = request.getHeader("Authorization");

        if (token != null && token.startsWith("Bearer ")) {

            String subject = parseWithoutRealValidation(token.substring(7));

            request.setAttribute("user", subject);

        }

        chain.doFilter(request, response);

    }



    private String parseWithoutRealValidation(String token) {

        return "user";

    }

}

```

Почему ломается:

- нет нормальной проверки signature/issuer/audience/expiry;

- нет `Authentication` в `SecurityContext`;

- не работает method security как ожидается;

- ошибки становятся 500/неверными 401/403;

- легко сломать filter order.

Правильно: использовать `oauth2ResourceServer().jwt()` и расширять через validators/converters.

### 2. Использовать `id_token` как access token для API

Плохо:

```text

GET /orders

Authorization: Bearer <id_token>

```

Почему ломается: `id_token` предназначен client-у для подтверждения login. API должен принимать access token, предназначенный этому API. В корректной системе `aud` у `id_token` часто равен client-id, а не resource server.

### 3. Не проверять audience

Плохо:

```yaml

spring:

  security:

    oauth2:

      resourceserver:

        jwt:

          issuer-uri: https://idp.company.com/realms/prod

```

Сам по себе `issuer-uri` — хорошее начало, но этого мало для multi-api платформы. Добавь `aud` validator.

### 4. Класть access token в URL

Плохо:

```text

GET /api/orders?access_token=eyJhbGciOi...

```

Почему ломается: URL попадёт в access logs, browser history, proxy logs, referer headers, APM traces. Bearer tokens должны идти через `Authorization: Bearer`.

### 5. Длинный JWT как вечная session

Плохо:

```text

access_token TTL = 24h

roles embedded = admin/support/billing

revocation = none

```

Почему ломается: пользователя уволили или отобрали роль, а старый JWT ещё живёт. Если украли token, attacker работает до истечения TTL.

Нормальнее:

| Token               |                TTL | Комментарий                 |
| ------------------- | -----------------: | --------------------------- |
| Access token        |         5–15 минут | Короткий, без refresh в API |
| Refresh token       |           часы/дни | Rotation, reuse detection   |
| High-risk operation | отдельная проверка | Step-up auth / fresh token  |

### 6. Хранить access token в localStorage

Плохо:

```javascript

localStorage.setItem("access_token", token);

```

Почему ломается: любой XSS читает token. Для браузерных приложений чаще стоит смотреть в сторону Authorization Code + PKCE и BFF: browser хранит `HttpOnly; Secure; SameSite` cookie, backend хранит tokens server-side.

### 7. Отключить CSRF не понимая тип клиента

Плохо:

```java

package demo.bad;



import org.springframework.context.annotation.Bean;

import org.springframework.context.annotation.Configuration;

import org.springframework.security.config.annotation.web.builders.HttpSecurity;

import org.springframework.security.web.SecurityFilterChain;



@Configuration

class BadCsrfConfig {



    @Bean

    SecurityFilterChain web(HttpSecurity http) throws Exception {

        return http

            .csrf(csrf -> csrf.disable())

            .authorizeHttpRequests(auth -> auth.anyRequest().authenticated())

            .oauth2Login(oauth2 -> {})

            .build();

    }

}

```

Почему ломается: для cookie/session based web app CSRF нужен. Для stateless bearer-token API CSRF часто можно отключать, потому что browser не прикладывает bearer token автоматически. В mixed app нужны отдельные chains.

### 8. Один `SecurityFilterChain` на всё

Плохо:

```java

package demo.bad;



import org.springframework.context.annotation.Bean;

import org.springframework.context.annotation.Configuration;

import org.springframework.security.config.annotation.web.builders.HttpSecurity;

import org.springframework.security.web.SecurityFilterChain;



@Configuration

class MixedSecurityConfig {



    @Bean

    SecurityFilterChain everything(HttpSecurity http) throws Exception {

        return http

            .authorizeHttpRequests(auth -> auth.anyRequest().authenticated())

            .oauth2Login(oauth2 -> {})

            .oauth2ResourceServer(oauth2 -> oauth2.jwt())

            .build();

    }

}

```

Может работать, но часто становится кашей: API получает redirects на login page вместо 401, browser endpoints получают bearer semantics, CSRF включён/выключен не там.

Лучше разделить chains:

```java

package demo.good;



import org.springframework.context.annotation.Bean;

import org.springframework.context.annotation.Configuration;

import org.springframework.core.annotation.Order;

import org.springframework.security.config.annotation.web.builders.HttpSecurity;

import org.springframework.security.web.SecurityFilterChain;



@Configuration

class SplitSecurityConfig {



    @Bean

    @Order(1)

    SecurityFilterChain api(HttpSecurity http) throws Exception {

        return http

            .securityMatcher("/api/**")

            .csrf(csrf -> csrf.disable())

            .authorizeHttpRequests(auth -> auth.anyRequest().authenticated())

            .oauth2ResourceServer(oauth2 -> oauth2.jwt())

            .build();

    }



    @Bean

    @Order(2)

    SecurityFilterChain web(HttpSecurity http) throws Exception {

        return http

            .securityMatcher("/**")

            .authorizeHttpRequests(auth -> auth.anyRequest().authenticated())

            .oauth2Login(oauth2 -> {})

            .build();

    }

}

```

### 9. Логировать token или claims без фильтрации

Плохо:

```java

System.out.println("Authorization=" + request.getHeader("Authorization"));

```

Почему ломается: токен попадёт в logs, SIEM, screenshots, exceptions, traces. Нужна redaction policy.

### 10. Доверять только gateway

Плохо:

```text

Gateway validates JWT → downstream services trust X-User-Id header blindly

```

Почему ломается: internal request, misconfigured route, SSRF, compromised service или bypass gateway даст возможность подставить header. Если используешь headers от gateway, нужны mTLS/network policy/header signing или повторная validation критичных claims.

---

## Практика руками

1. **Resource Server на Keycloak/Auth0/Okta dev tenant.**

   Подними Spring Boot API с `oauth2ResourceServer().jwt()`, настрой `issuer-uri`, дерни endpoint без токена, с валидным токеном и с expired токеном. Проверяемый результат: 401/200/401.

2. **Audience regression test.**

   Добавь custom `JwtDecoder` или validator на `aud=orders-api`. Напиши тест, который подсовывает `aud=billing-api`. Проверяемый результат: request отклонён.

3. **Custom roles mapping.**

   Сымитируй Keycloak claims `realm_access.roles` и `resource_access.orders-api.roles`. Сделай `JwtAuthenticationConverter`. Проверяемый результат: `@PreAuthorize("hasRole('orders_admin')")` работает только при нужном claim.

4. **Два SecurityFilterChain.**

   Раздели `/api/**` как stateless Resource Server и `/web/**` как `oauth2Login()`. Проверяемый результат: API возвращает 401 JSON-like response, web redirect-ит на login.

5. **JWKS rotation simulation.**

   Запусти тестовый Authorization Server или mock JWKS endpoint, смени `kid` и ключ. Проверяемый результат: старые токены работают до TTL/cache policy, новые валидируются после refresh JWKS.

6. **OIDC login + authorized client.**

   Настрой `oauth2Login()` и выведи текущего `OidcUser`. Проверь разницу между `idToken`, `accessToken` и session cookie. Проверяемый результат: browser не носит access token к твоему приложению, а держит session.

7. **Red team test: token leakage.**

   Добавь logback/logbook/http logging и проверь, не попадает ли `Authorization` header в logs. Проверяемый результат: token редактируется до `Bearer ***`.

---

## Interview questions

### Основные вопросы

1. Объясни разницу между OAuth2, OIDC и JWT.

2. Что делает Spring Security Resource Server при запросе с Bearer JWT?

3. Чем `id_token` отличается от `access_token`?

4. Какие claims в JWT нужно валидировать в production?

5. Почему `aud` validation критична в микросервисах?

6. Когда выбрать opaque token вместо JWT?

7. Как Spring превращает scopes/claims в authorities?

8. Чем отличаются `oauth2Login()`, `oauth2Client()` и `oauth2ResourceServer()`?

9. Почему самодельный JWT filter почти всегда плохая идея?

10. Как разделить SecurityFilterChain для API и web login?

### 50 follow-up вопросов

1. Что произойдёт, если Resource Server доступен до Authorization Server при startup?

2. Чем `issuer-uri` отличается от `jwk-set-uri`?

3. Какие плюсы и минусы у discovery через issuer metadata?

4. Что такое JWKS и зачем нужен `kid`?

5. Как происходит key rotation для JWT?

6. Что будет, если IdP сменил ключ, а сервис закэшировал старый JWKS?

7. Почему нельзя принимать любой algorithm из JWT header?

8. Что такое algorithm confusion attack?

9. Почему `alg=none` исторически был опасной темой?

10. Как ограничить trusted JWS algorithms в Spring Security?

11. Что проверяет `exp`, а что проверяет `nbf`?

12. Как clock skew влияет на JWT validation?

13. Какой TTL access token ты выберешь для highload API и почему?

14. Почему refresh token не должен попадать в Resource Server?

15. Что такое refresh token rotation?

16. Что делать при reuse detected у refresh token?

17. Почему JWT revocation сложна?

18. Когда blacklist JWT оправдан, а когда это плохой компромисс?

19. Чем introspection endpoint отличается от JWKS validation?

20. Как кешировать introspection result безопасно?

21. Что такое `scope` и почему это не всегда роль пользователя?

22. Почему Spring добавляет префикс `SCOPE_`?

23. Чем `hasRole("ADMIN")` отличается от `hasAuthority("ROLE_ADMIN")`?

24. Как маппить Keycloak `realm_access.roles`?

25. Почему лучше использовать resource-specific roles вместо global realm roles?

26. Что такое `azp` и когда его проверять?

27. Что такое `client_id` в client credentials flow?

28. Как отличить user token от machine token?

29. Что такое `sub`, и почему его нельзя использовать как email?

30. Почему email в claim не всегда stable identifier?

31. Как делать multi-tenant validation по issuer/tenant claim?

32. Чем single-tenant Resource Server проще multi-tenant?

33. Как валидировать токены от нескольких issuers?

34. Почему token для tenant A не должен пройти в tenant B?

35. Что такое Authorization Code flow?

36. Зачем нужен PKCE?

37. Почему implicit flow считается legacy/нежелательным?

38. Почему Resource Owner Password Credentials flow не стоит использовать?

39. Что такое `state` в OAuth2 login?

40. Что такое `nonce` в OIDC?

41. Как OIDC защищается от replay/login CSRF?

42. Что такое UserInfo endpoint и когда он нужен?

43. Почему `id_token` нельзя отправлять в API как Bearer?

44. Где хранить tokens в server-side web app?

45. Почему localStorage опасен для access token?

46. Когда cookie безопаснее, а когда добавляет CSRF-риск?

47. Что такое BFF pattern?

48. Почему gateway-level auth недостаточно для critical services?

49. Как тестировать security rules через MockMvc?

50. Какие security regression tests ты добавишь после инцидента с wrong audience?

### Вопросы с подвохом

1. У пользователя есть `ROLE_ADMIN` в JWT, но endpoint с `hasRole('ADMIN')` возвращает 403. Где искать?

2. Токен валидно подписан, issuer правильный, срок не истёк, но его всё равно надо отклонить. Почему?

3. SPA хочет хранить access token «где-нибудь безопасно» в browser. Что ответишь?

4. Команда просит сделать JWT на 7 дней, чтобы «не мучить пользователя логином». Какой дизайн предложишь?

5. Gateway уже проверяет JWT. Зачем сервису снова проверять claims?

6. Почему `oauth2Login()` не делает API stateless?

7. Можно ли использовать OAuth2 без JWT? Можно ли использовать JWT без OAuth2?

8. Почему OIDC login через Google не означает, что Google разрешил доступ к твоему API?

9. Как сделать logout в системе с JWT и refresh tokens?

10. Почему `@PreAuthorize` может не сработать при вызове метода из того же класса?

---

## Шпаргалка на 30 секунд

- OAuth2 = authorization, OIDC = authentication layer, JWT = token format.

- API обычно: `oauth2ResourceServer().jwt()`; web login: `oauth2Login()` + session.

- Проверяй не только signature: `iss`, `aud`, `exp`, `nbf`, scopes/roles, token type.

- `id_token` не отправляют в API как Bearer; API принимает access token.

- JWT быстрый, но плохо отзывается; opaque token контролируемее, но требует introspection.

- Claims → authorities нужно маппить явно, особенно в Keycloak.

- Для browser лучше BFF/cookies, чем access token в localStorage.

- Несколько `SecurityFilterChain` лучше, чем один комбайн для API и web.

---

## Что почитать дальше

### Official / primary sources

1. [Spring Security Reference — OAuth2](https://docs.spring.io/spring-security/reference/servlet/oauth2/index.html) — главная карта Spring Security по OAuth2 Client, Resource Server и OIDC.

2. [Spring Security Reference — OAuth2 Resource Server JWT](https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html) — конкретно про JWT validation, `issuer-uri`, `jwk-set-uri`, authorities и validators.

3. [Spring Security Reference — OAuth2 Login Advanced Configuration](https://docs.spring.io/spring-security/reference/servlet/oauth2/login/advanced.html) — endpoints, authorization request, token endpoint, user info и кастомизация login flow.

4. [Spring Authorization Server Reference](https://docs.spring.io/spring-authorization-server/reference/getting-started.html) — читать отдельно, если нужно понимать сторону Authorization Server.

5. [RFC 9700 — Best Current Practice for OAuth 2.0 Security](https://datatracker.ietf.org/doc/rfc9700/) — security baseline: implicit/ROPC legacy, redirect URI, PKCE, bearer token risks.

6. [OAuth 2.1 draft](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/) — не RFC на момент 2026, но показывает направление стандарта.

7. [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) — первоисточник по `id_token`, nonce, claims, UserInfo.

8. [Google OpenID Connect docs](https://developers.google.com/identity/openid-connect/openid-connect) — хороший практический пример OIDC provider-а.

### Русские материалы

1. [Хабр — Java 17 + Spring Boot 3.4 + Keycloak 26](https://habr.com/ru/articles/884358/) — свежий практический разбор Keycloak + Spring Boot, полезен для руками.

2. [Хабр — Security микросервисов с помощью Spring Cloud Gateway, OAuth2 и Keycloak](https://habr.com/ru/articles/701912/) — полезно для архитектурной картины gateway/resource server; читать критически.

3. [Хабр — Spring Security для начинающих: конспект](https://habr.com/ru/articles/946912/) — базовая навигация по Spring Security; не Senior-глубина, но помогает быстро восстановить термины.

4. [Хабр / OTUS — Spring Boot, OAuth2 и JWT](https://habr.com/ru/companies/otus/articles/453664/) — старый материал; читать только для исторического контекста, не копировать старые подходы Spring Security OAuth.

5. [Axiom JDK — Защита Java-приложений: OAuth2 и OpenID Connect](https://axiomjdk.ru/blog/oauth2-openid-connect) — обзор на русском, удобен как вступление перед official docs.

### Видео

1. [Spring I/O — Implementing an OAuth 2 authorization server with Spring Security](https://www.youtube.com/watch?v=DaUGKnA7aro) — доклад уровня framework/architecture, хорош для понимания Authorization Server.

2. [Laurentiu Spilca / Spring Security OAuth2 материалы](https://www.youtube.com/results?search_query=Laurentiu+Spilca+Spring+Security+OAuth2) — сильная подача Spring Security internals; выбирать свежие видео под Spring Security 6/7.

3. [YouTube — Spring Security 6 OAuth2 JWT Resource Server](https://www.youtube.com/results?search_query=Spring+Security+6+OAuth2+JWT+Resource+Server) — искать свежие практические demos; сверять код с official docs.

4. [YouTube — Keycloak Spring Boot 3 OAuth2 OIDC](https://www.youtube.com/results?search_query=Keycloak+Spring+Boot+3+OAuth2+OIDC) — полезно для hands-on с реальным IdP.

> [!warning] Как читать неофициальные материалы

> Всё, что использует старый `spring-security-oauth`, `WebSecurityConfigurerAdapter`, password grant для обычного login или самодельный JWT filter без Resource Server, не копировать в production. Использовать только как исторический фон.

---

## Недостающие смежные темы

- Spring Security Filter Chain — отдельно разобрать `DelegatingFilterProxy`, `FilterChainProxy`, filter order и multiple chains.

- Spring Method Security — `@PreAuthorize`, `@PostAuthorize`, proxy/self-invocation и expression security.

- Spring Authorization Server — отдельная большая тема: clients, consent, JWK, token customizer, OIDC provider.

- OAuth2 Flows — authorization code + PKCE, client credentials, device code, token exchange, deprecated flows.

- JWT Internals — JWS/JWE, JOSE headers, algorithms, `kid`, key rotation, algorithm confusion.

- Keycloak Production Setup — realms, clients, scopes, roles, mappers, service accounts, token settings.

- API Gateway Security — token relay, gateway validation, header propagation, mTLS, zero trust between services.

- Browser Security for Backend Engineers — cookies, SameSite, CSRF, XSS, BFF pattern, token storage.

- Security Testing Strategy — MockMvc security tests, Testcontainers Keycloak, negative token cases, regression suite.

- Observability for Security — audit logs, auth failure metrics, token redaction, suspicious access detection.
