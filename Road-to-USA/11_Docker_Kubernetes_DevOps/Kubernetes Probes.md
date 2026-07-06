---
type: skill
area: Platform
level: senior
status: weak
current_score: 1
target_score: 4
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - platform
related:
---

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Master Map|Kubernetes Master Map]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Debugging|Kubernetes Debugging]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Deployment Service Ingress|Kubernetes Deployment Service Ingress]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes ConfigMap Secret|Kubernetes ConfigMap Secret]]"

  - "[[11_Docker_Kubernetes_DevOps/Helm Basics|Helm Basics]]"

  - "[[11_Docker_Kubernetes_DevOps/Docker Production Images|Docker Production Images]]"

  - "Spring Boot Actuator"

  - "[[06_Spring_Enterprise/Spring Boot Autoconfiguration|Spring Boot Autoconfiguration]]"

  - "[[12_Observability_Production/Observability Master Map|Observability Master Map]]"

  - "SLO Error Budget"

---

# Kubernetes Probes

## TL;DR

`Probe` — это периодическая проверка контейнера kubelet-ом. Она не делает приложение «надёжным» сама по себе, а сообщает Kubernetes, что делать с Pod-ом: держать в Service endpoints, убрать из traffic routing или перезапустить container.

Есть три основных типа:

- `startupProbe` — даёт приложению время на долгий старт и отключает `livenessProbe`/`readinessProbe`, пока startup не прошёл;

- `readinessProbe` — решает, должен ли Pod получать traffic через Service;

- `livenessProbe` — решает, нужно ли перезапустить container.

Senior-правило: **readiness защищает пользователей от плохого traffic routing, liveness лечит deadlock/hang, startup защищает медленный старт от преждевременных рестартов**. Самая частая ошибка — сделать `livenessProbe` слишком агрессивной и проверять в ней внешние зависимости: базу, Kafka, Redis, downstream HTTP. Это превращает временную деградацию dependency в restart storm.

Для Spring Boot обычно используют Actuator endpoints:

```text

/actuator/health/liveness

/actuator/health/readiness

```

Но endpoint надо правильно наполнить: liveness должен отвечать на вопрос «жив ли процесс», а readiness — «можно ли сейчас давать этому Pod-у пользовательский traffic».

---

## Mental model

Представь ресторан.

`startupProbe` — это проверка перед открытием смены: кухня ещё режет продукты, прогревает печи, поднимает кассу. Посетителей пока не пускают, и владельцу не надо увольнять повара только потому, что ресторан ещё не открылся через 10 секунд.

`readinessProbe` — это табличка на двери: «мы принимаем заказы» или «временно не принимаем». Если кухня перегружена, база недоступна, миграция идёт или сервис прогревает cache — ресторан жив, но новых клиентов лучше не запускать.

`livenessProbe` — это проверка, что повар не потерял сознание и кухня не зависла. Если всё мёртво и само не восстановится, менеджер перезапускает смену.

Где метафора ломается как реальный Kubernetes:

- kubelet проверяет контейнер с node, а не глазами пользователя снаружи Ingress;

- successful probe не означает, что весь user flow работает;

- readiness false не убивает Pod, а только убирает его из Service endpoints;

- liveness failure убивает container и может вызвать `CrashLoopBackOff`;

- startupProbe не ускоряет старт, а только даёт больше времени до liveness/readiness;

- probes не заменяют observability, SLO, synthetic monitoring и canary checks.

> [!warning] Senior-формулировка

> Kubernetes probes — это локальный health contract между kubelet и container. Они помогают orchestration layer принимать решения, но не доказывают end-to-end health системы.

---

## Как это работает внутри

Kubelet на node выполняет probes против контейнера. Проверка может быть HTTP, TCP, gRPC или `exec`. Результат влияет на состояние контейнера и Pod-conditions.

```mermaid

flowchart TD

  A[Kubelet on Node] --> B{Probe type}

  B --> C[startupProbe]

  B --> D[readinessProbe]

  B --> E[livenessProbe]



  C --> F{Startup success?}

  F -->|No| G[Keep waiting until failureThreshold]

  F -->|Yes| H[Enable liveness and readiness checks]

  G -->|Too many failures| I[Restart container]



  D --> J{Ready?}

  J -->|Yes| K[Pod Ready=True]

  J -->|No| L[Pod Ready=False]

  K --> M[Included in Service EndpointSlice]

  L --> N[Removed from Service traffic]



  E --> O{Alive?}

  O -->|Yes| P[Keep running]

  O -->|No| Q[Restart container]

```

> [!note] Версия и scope

> Заметка ориентирована на Kubernetes 1.29+ / 1.30+ / 1.31+ / 1.32+ и практику 2026 года. Базовая семантика probes стабильна, но в production всё чаще учитывают gRPC probes, Spring Boot Actuator health groups, EndpointSlice routing, rollout behavior, mesh sidecars, startupProbe для JVM и SLO-based alerting.

---

## Три типа probes

| Probe            | Главный вопрос             | При failure                                     | Типичный endpoint                           | Senior-нюанс                                              |
| ---------------- | -------------------------- | ----------------------------------------------- | ------------------------------------------- | --------------------------------------------------------- |
| `startupProbe`   | Приложение уже стартовало? | Container restart после threshold               | `/actuator/health/liveness` или `/startupz` | Пока startup не прошёл, liveness/readiness не выполняются |
| `readinessProbe` | Можно ли давать traffic?   | Pod становится `Ready=False`, traffic убирается | `/actuator/health/readiness` или `/readyz`  | Не рестартит container                                    |
| `livenessProbe`  | Процесс безнадёжно завис?  | Container restart                               | `/actuator/health/liveness` или `/livez`    | Не должна проверять всё подряд                            |

Короткая формула:

```text

startup = wait for app boot

readiness = traffic gate

liveness = restart dead process

```

---

## Probe mechanisms

Kubernetes поддерживает несколько механизмов проверки.

| Mechanism  | Как работает                               | Плюсы                                | Минусы                                 | Когда использовать        |
| ---------- | ------------------------------------------ | ------------------------------------ | -------------------------------------- | ------------------------- |
| HTTP GET   | kubelet делает HTTP-запрос в container     | Самый частый, удобен для Spring Boot | Нужен HTTP endpoint                    | REST/Spring services      |
| TCP socket | kubelet пробует открыть socket             | Просто, не требует endpoint          | Проверяет только порт, не app health   | Базовый network readiness |
| gRPC       | kubelet вызывает gRPC health check         | Нативно для gRPC apps                | Нужна реализация health service        | gRPC backend              |
| Exec       | kubelet запускает command внутри container | Гибко                                | Дорого, опасно, зависит от shell/tools | Legacy/edge cases         |

> [!tip] Production default

> Для Java/Spring Boot чаще всего выбирают HTTP probes через Actuator. TCP probe слишком слабая, exec probe часто слишком тяжёлая и менее предсказуемая.

---

## Basic YAML

Минимальный Spring Boot deployment с тремя probes:

```yaml

apiVersion: apps/v1

kind: Deployment

metadata:

  name: orders-api

spec:

  replicas: 3

  selector:

    matchLabels:

      app: orders-api

  template:

    metadata:

      labels:

        app: orders-api

    spec:

      containers:

        - name: orders-api

          image: registry.example.com/orders-api:1.0.0

          ports:

            - name: http

              containerPort: 8080

          startupProbe:

            httpGet:

              path: /actuator/health/liveness

              port: http

            initialDelaySeconds: 10

            periodSeconds: 5

            timeoutSeconds: 2

            failureThreshold: 30

          readinessProbe:

            httpGet:

              path: /actuator/health/readiness

              port: http

            periodSeconds: 5

            timeoutSeconds: 2

            failureThreshold: 3

          livenessProbe:

            httpGet:

              path: /actuator/health/liveness

              port: http

            periodSeconds: 10

            timeoutSeconds: 2

            failureThreshold: 3

```

Что это значит:

- startup может ждать до `10 + 30 * 5 = 160 секунд` грубо по времени первой задержки и повторов;

- readiness проверяется часто и быстро убирает Pod из traffic;

- liveness менее агрессивна, чтобы не убивать Pod при кратком hiccup;

- `port: http` ссылается на named container port, а не на Service port.

---

## Probe timing parameters

| Поле                            | Значение                                | Senior-комментарий                                                 |
| ------------------------------- | --------------------------------------- | ------------------------------------------------------------------ |
| `initialDelaySeconds`           | Задержка перед первой проверкой         | Не лечит долгий старт так хорошо, как `startupProbe`               |
| `periodSeconds`                 | Как часто выполнять probe               | Слишком часто = лишняя нагрузка                                    |
| `timeoutSeconds`                | Сколько ждать ответа                    | Должно учитывать worst-case локальную latency, но не быть огромным |
| `successThreshold`              | Сколько success подряд нужно            | Для liveness/startup обычно 1; для readiness можно больше          |
| `failureThreshold`              | Сколько failures до действия            | Главный рычаг против flapping/restart storm                        |
| `terminationGracePeriodSeconds` | Graceful shutdown после failed liveness | Можно задать на уровне Pod или probe в новых версиях               |

Пример расчёта окна:

```text

Worst-case failure detection time ≈ periodSeconds * failureThreshold + timeoutSeconds

```

Если `periodSeconds=10`, `timeoutSeconds=2`, `failureThreshold=3`, то Kubernetes примерно через 30–36 секунд решит, что probe failed, в зависимости от расписания проверок.

---

## Readiness: traffic gate

`readinessProbe` управляет тем, попадает ли Pod в endpoints Service. Если readiness fails, Pod продолжает работать, но Service больше не должен отправлять на него traffic.

```mermaid

flowchart LR

  A[Client] --> B[Service]

  B --> C{EndpointSlice}

  C -->|Ready endpoint| D[Pod A]

  C -->|Ready endpoint| E[Pod B]

  C -->|NotReady endpoint| F[Pod C excluded]



  G[readinessProbe fails] --> H[Pod Ready=False]

  H --> I[Endpoint removed from Service routing]

```

Readiness должна быть false, когда:

- приложение ещё стартует;

- идет graceful shutdown;

- миграция/прогрев cache ещё не закончены;

- local queue переполнена;

- connection pool полностью exhausted;

- сервис временно не может обрабатывать новые requests;

- приложение находится в degraded state и лучше убрать его из load balancing.

Readiness не обязана быть false при каждой проблеме внешней зависимости. Если все Pod-ы начнут отвечать `readiness=false` из-за общей базы, Service может потерять все endpoints, а клиенты начнут получать hard failure вместо controlled degradation.

> [!warning] Senior-нюанс

> Readiness должна отражать ability to serve traffic, а не «все зависимости в мире зелёные». Иногда при degraded dependency лучше отдавать fallback/503 controlled response, чем полностью убирать все Pod-ы из endpoints.

---

## Liveness: restart only when restart helps

`livenessProbe` должна отвечать на вопрос: **если проверка падает, поможет ли restart container?**

Хорошие причины liveness failure:

- JVM deadlock или event loop завис;

- приложение перестало обрабатывать запросы из-за внутреннего fatal state;

- main HTTP server не отвечает вообще;

- worker threads permanently stuck;

- process жив, но не способен выполнять базовый loop.

Плохие причины liveness failure:

- PostgreSQL временно недоступен;

- Kafka broker на maintenance;

- Redis latency spike;

- downstream payment API отдаёт 503;

- DNS transient failure;

- migrations идут дольше обычного;

- CPU throttling вызвал короткий timeout.

Почему это опасно:

```mermaid

flowchart TD

  A[External DB outage] --> B[Liveness checks DB]

  B --> C[All Pods fail liveness]

  C --> D[Kubernetes restarts all containers]

  D --> E[Cold starts and connection storms]

  E --> F[DB gets more pressure]

  F --> G[Longer outage]

```

> [!danger] Production-правило

> Не проверяй внешние shared dependencies в liveness, если их failure не лечится restart-ом конкретного Pod-а.

---

## Startup probe: must-have для медленного JVM старта

`startupProbe` нужна, когда приложение может долго стартовать: JVM warmup, Flyway/Liquibase, classpath scanning, Spring context initialization, JIT, cache preload, schema validation, heavy dependency initialization.

Без startupProbe часто делают так:

```yaml

livenessProbe:

  httpGet:

    path: /actuator/health/liveness

    port: 8080

  initialDelaySeconds: 120

```

Это работает, но плохо:

- liveness искусственно задержана всегда;

- если приложение стартовало за 20 секунд, health protection всё равно начнётся поздно;

- сложно подобрать одну задержку для всех environments.

Лучше:

```yaml

startupProbe:

  httpGet:

    path: /actuator/health/liveness

    port: 8080

  periodSeconds: 5

  failureThreshold: 36



livenessProbe:

  httpGet:

    path: /actuator/health/liveness

    port: 8080

  periodSeconds: 10

  failureThreshold: 3

```

Так приложение получает до `36 * 5 = 180 секунд` на старт. Как только startup success — включаются normal liveness/readiness.

---

## HTTP probe details

HTTP probe считается successful, если status code в диапазоне `200 <= code < 400`.

```yaml

readinessProbe:

  httpGet:

    path: /readyz

    port: 8080

    scheme: HTTP

    httpHeaders:

      - name: X-Probe

        value: kubelet

  periodSeconds: 5

  timeoutSeconds: 2

```

Senior-нюансы:

- kubelet ходит на Pod IP, а не через Service/Ingress;

- path должен существовать внутри контейнера;

- port — container port или named port;

- redirect и auth middleware могут сломать probe;

- endpoint должен быть дешёвым и быстрым;

- не надо логировать каждый probe как business request;

- probes могут создавать заметный traffic на большом числе Pod-ов.

---

## TCP probe

TCP probe только проверяет, что порт принимает соединение.

```yaml

readinessProbe:

  tcpSocket:

    port: 8080

  periodSeconds: 5

  failureThreshold: 3

```

Когда полезно:

- legacy app без health endpoint;

- базовая проверка listener-а;

- non-HTTP workload.

Почему слабовато:

- порт может быть открыт, но app уже не обслуживает корректно;

- deadlock в бизнес-логике может не отразиться;

- dependency readiness не проверяется;

- HTTP server может принимать socket, но возвращать 500.

---

## gRPC probe

Для gRPC сервисов можно использовать native gRPC health checking.

```yaml

livenessProbe:

  grpc:

    port: 9090

    service: orders.OrderService

  periodSeconds: 10

  timeoutSeconds: 2



readinessProbe:

  grpc:

    port: 9090

    service: orders.OrderService

  periodSeconds: 5

  timeoutSeconds: 2

```

Senior-нюансы:

- приложение должно реализовать gRPC Health Checking Protocol;

- named ports для gRPC probe могут иметь ограничения в зависимости от версии/контекста;

- service name можно использовать для разных health states;

- не путать Kubernetes Service и gRPC service name.

---

## Exec probe

Exec probe запускает command внутри container.

```yaml

livenessProbe:

  exec:

    command:

      - /bin/sh

      - -c

      - test -f /tmp/healthy

  periodSeconds: 10

  failureThreshold: 3

```

Почему с осторожностью:

- нужен shell/tools внутри image;

- команда потребляет CPU/memory;

- может зависнуть или быть медленной;

- ломает идею distroless/minimal images;

- сложнее отлаживать и стандартизировать;

- exec probe может маскировать реальную проблему приложения.

Production default: использовать HTTP/gRPC, а exec — только если нет нормального endpoint-а.

---

## Spring Boot Actuator integration

Для Spring Boot нормальный путь — Actuator health groups.

Минимальная конфигурация:

```yaml

management:

  endpoint:

    health:

      probes:

        enabled: true

  health:

    livenessstate:

      enabled: true

    readinessstate:

      enabled: true

  endpoints:

    web:

      exposure:

        include: health,info,prometheus

```

Endpoints:

```text

GET /actuator/health/liveness

GET /actuator/health/readiness

```

Kubernetes YAML:

```yaml

startupProbe:

  httpGet:

    path: /actuator/health/liveness

    port: 8080

  periodSeconds: 5

  failureThreshold: 30



readinessProbe:

  httpGet:

    path: /actuator/health/readiness

    port: 8080

  periodSeconds: 5

  timeoutSeconds: 2

  failureThreshold: 3



livenessProbe:

  httpGet:

    path: /actuator/health/liveness

    port: 8080

  periodSeconds: 10

  timeoutSeconds: 2

  failureThreshold: 3

```

> [!warning] Важный Spring nuance

> Не добавляй database, Redis, Kafka и downstream checks в liveness group без очень сильной причины. Для readiness это возможно, но надо понимать blast radius: если dependency общая и падает везде, все Pod-ы могут стать NotReady.

Пример настройки readiness group с кастомной проверкой:

```yaml

management:

  endpoint:

    health:

      group:

        readiness:

          include: readinessState,databasePool,localQueue

        liveness:

          include: livenessState

```

Пример кастомного HealthIndicator:

```java

package demo;



import org.springframework.boot.actuate.health.Health;

import org.springframework.boot.actuate.health.HealthIndicator;

import org.springframework.stereotype.Component;



@Component("localQueue")

class LocalQueueHealthIndicator implements HealthIndicator {



    private final QueueLoadService queueLoadService;



    LocalQueueHealthIndicator(QueueLoadService queueLoadService) {

        this.queueLoadService = queueLoadService;

    }



    @Override

    public Health health() {

        int depth = queueLoadService.depth();

        if (depth > 10_000) {

            return Health.down()

                    .withDetail("depth", depth)

                    .withDetail("reason", "local queue is overloaded")

                    .build();

        }

        return Health.up().withDetail("depth", depth).build();

    }

}

```

---

## Probe design for Java backend

| Situation                    | startupProbe | readinessProbe                | livenessProbe        |
| ---------------------------- | ------------ | ----------------------------- | -------------------- |
| Spring context starts slowly | Да           | Да                            | Да, но после startup |
| DB unavailable on boot       | Часто да     | Может быть false              | Не проверять DB      |
| Connection pool exhausted    | Нет          | Часто false                   | Обычно нет           |
| JVM deadlock                 | Нет          | Может fail                    | Да                   |
| Kafka consumer lag high      | Нет          | Иногда false для consumer app | Нет                  |
| Cache warming                | Да           | False until warmed            | Нет                  |
| Graceful shutdown            | Нет          | False immediately             | Нет                  |
| Downstream API 503           | Нет          | Зависит от fallback           | Нет                  |
| App overloaded               | Нет          | Может false/load shedding     | Нет                  |

Senior-гайд:

```text

Liveness = local fatal unrecoverable state.

Readiness = should this Pod receive new traffic now?

Startup = give slow boot time without disabling liveness forever.

```

---

## Probes and rollout

Во время rolling update readiness напрямую влияет на rollout.

```mermaid

sequenceDiagram

  participant D as Deployment Controller

  participant RS as New ReplicaSet

  participant K as Kubelet

  participant P as New Pod

  participant S as Service



  D->>RS: create new Pod

  RS->>P: Pod scheduled

  K->>P: run container

  K->>P: startupProbe until success

  K->>P: readinessProbe

  P-->>K: ready

  K->>S: Pod Ready=True

  S->>S: add endpoint

  D->>D: count available replica

  D->>D: continue rollout

```

Если readiness никогда не проходит:

- Pod может быть `Running`, но `READY 0/1`;

- Service не получает endpoint;

- Deployment rollout зависает;

- старые Pod-ы могут оставаться, если rolling strategy это позволяет;

- `kubectl rollout status` будет ждать `Available` replicas.

Debug commands:

```bash

kubectl rollout status deployment/orders-api --timeout=5m

kubectl get pods -l app=orders-api

kubectl describe pod orders-api-abc123

kubectl get endpointslice -l kubernetes.io/service-name=orders-api

kubectl logs orders-api-abc123

```

---

## Probes and graceful shutdown

При shutdown Pod должен сначала перестать получать traffic, потом завершить in-flight requests.

```mermaid

flowchart TD

  A[Pod deletion starts] --> B[Readiness should become false]

  B --> C[Service removes endpoint]

  C --> D[preStop hook optional]

  D --> E[App stops accepting new requests]

  E --> F[In-flight requests finish]

  F --> G[Process exits before grace period]

```

Пример:

```yaml

spec:

  terminationGracePeriodSeconds: 45

  containers:

    - name: orders-api

      image: registry.example.com/orders-api:1.0.0

      lifecycle:

        preStop:

          exec:

            command: ["/bin/sh", "-c", "sleep 10"]

      readinessProbe:

        httpGet:

          path: /actuator/health/readiness

          port: 8080

        periodSeconds: 5

```

Spring Boot config:

```yaml

server:

  shutdown: graceful

spring:

  lifecycle:

    timeout-per-shutdown-phase: 30s

```

> [!note] Важный нюанс

> `preStop sleep` — костыль, но иногда нужен из-за propagation delay между readiness false, EndpointSlice update, kube-proxy/Ingress/mesh routing. Лучше понимать конкретный data plane.

---

## Probes and Service / Ingress

Readiness влияет на Service endpoints. Ingress обычно ходит в Service, а Service выбирает ready endpoints.

```mermaid

flowchart LR

  U[User] --> I[Ingress Controller]

  I --> S[Service]

  S --> E[EndpointSlice]

  E --> P1[Ready Pod]

  E -. excluded .-> P2[NotReady Pod]

```

Но есть ограничения:

- Ingress health != Pod readiness;

- cloud Load Balancer может иметь свои health checks;

- service mesh может иметь собственную readiness/drain model;

- external synthetic monitor проверяет путь снаружи, а probe — локальный путь kubelet → Pod.

Senior-вывод: нужна связка из `readinessProbe` + ingress/LB health + metrics + synthetic checks.

---

## Probes and resource limits

Probe timeout часто проявляется не из-за плохого endpoint-а, а из-за CPU throttling, GC pauses, memory pressure или node overload.

```mermaid

flowchart TD

  A[CPU limit too low] --> B[CPU throttling]

  B --> C[Health endpoint responds slowly]

  C --> D[Probe timeout]

  D --> E[Readiness false or liveness restart]

  E --> F[Traffic shifts / Pod restarts]

  F --> G[More cold starts and load]

```

Что проверять:

```bash

kubectl top pod orders-api-abc123

kubectl describe pod orders-api-abc123 | grep -A5 -i limits

kubectl logs orders-api-abc123 --previous

kubectl get events --sort-by=.lastTimestamp

```

Prometheus-подсказки:

```promql

rate(container_cpu_cfs_throttled_seconds_total{pod=~"orders-api.*"}[5m])

rate(container_cpu_usage_seconds_total{pod=~"orders-api.*"}[5m])

container_memory_working_set_bytes{pod=~"orders-api.*"}

kube_pod_container_status_restarts_total{pod=~"orders-api.*"}

```

---

## Probe endpoint requirements

Хороший probe endpoint:

- быстрый;

- cheap по CPU/IO;

- не создаёт writes;

- не ходит в тяжёлые dependencies без причины;

- не требует auth, CSRF, session или external token;

- не логируется как обычный business request;

- имеет стабильный status code;

- отдаёт минимальный body;

- работает до полного поднятия business API, если это liveness;

- правильно отражает readiness при shutdown.

Плохой endpoint:

```text

GET /api/orders/search?limit=1000

```

Почему плохо:

- ходит в DB;

- зависит от business logic;

- может быть медленным;

- может менять cache;

- создаёт шум в logs/metrics;

- ломает приложение при нагрузке.

Лучше:

```text

GET /actuator/health/liveness

GET /actuator/health/readiness

```

---

## Debugging probes

Первый набор команд:

```bash

kubectl get pods -l app=orders-api

kubectl describe pod orders-api-abc123

kubectl logs orders-api-abc123

kubectl logs orders-api-abc123 --previous

kubectl get events --sort-by=.lastTimestamp

kubectl rollout status deployment/orders-api

```

Что искать в `describe pod`:

```text

Liveness probe failed: HTTP probe failed with statuscode: 500

Readiness probe failed: Get "http://10.42.1.15:8080/readyz": context deadline exceeded

Startup probe failed: connection refused

Back-off restarting failed container

```

Проверить endpoint изнутри Pod:

```bash

kubectl exec -it orders-api-abc123 -- curl -v localhost:8080/actuator/health/readiness

kubectl exec -it orders-api-abc123 -- curl -v localhost:8080/actuator/health/liveness

```

Проверить с debug container:

```bash

kubectl debug -it orders-api-abc123 --image=curlimages/curl --target=orders-api -- sh

curl -v http://127.0.0.1:8080/actuator/health/readiness

```

Проверить Service endpoints:

```bash

kubectl get endpoints orders-api

kubectl get endpointslice -l kubernetes.io/service-name=orders-api -o wide

```

---

## Common symptoms

| Симптом                     | Вероятная причина                           | Что проверить                             |
| --------------------------- | ------------------------------------------- | ----------------------------------------- |
| `READY 0/1`, Pod `Running`  | readiness fails                             | `describe pod`, endpoint status, app logs |
| `CrashLoopBackOff`          | liveness/startup restarts или process exits | `logs --previous`, events, probe config   |
| `connection refused`        | app ещё не слушает port                     | startupProbe, containerPort, server port  |
| `context deadline exceeded` | endpoint отвечает медленно                  | timeout, CPU throttling, GC, deadlock     |
| `HTTP 401/403`              | health endpoint под auth                    | security config, actuator exposure        |
| `HTTP 404`                  | wrong path/base path                        | Spring context path, management port/path |
| `HTTP 500`                  | HealthIndicator down                        | Actuator details, dependencies            |
| rollout stuck               | new Pods not Ready                          | readiness, image, config, resources       |
| restarts during DB outage   | liveness checks DB                          | health groups, liveness content           |

---

## Spring Security and probes

Частая проблема: Actuator health endpoints закрыты Spring Security.

Плохо:

```text

Readiness probe failed: HTTP probe failed with statuscode: 401

```

Пример разрешения health endpoints:

```java

package demo;



import org.springframework.boot.actuate.autoconfigure.security.servlet.EndpointRequest;

import org.springframework.boot.actuate.health.HealthEndpoint;

import org.springframework.context.annotation.Bean;

import org.springframework.context.annotation.Configuration;

import org.springframework.security.config.annotation.web.builders.HttpSecurity;

import org.springframework.security.web.SecurityFilterChain;



@Configuration

class SecurityConfig {



    @Bean

    SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {

        return http

                .authorizeHttpRequests(auth -> auth

                        .requestMatchers(EndpointRequest.to(HealthEndpoint.class)).permitAll()

                        .anyRequest().authenticated()

                )

                .build();

    }

}

```

Если management server на отдельном port:

```yaml

management:

  server:

    port: 8081

```

Тогда probes должны ходить на `8081`, а container должен этот port слушать.

---

## Management port trade-off

| Подход                    | Плюсы                                    | Минусы                                                                 |
| ------------------------- | ---------------------------------------- | ---------------------------------------------------------------------- |
| Health на основном port   | Просто, kubelet проверяет тот же server  | Health endpoints рядом с public API, security надо настроить аккуратно |
| Health на management port | Разделение management и business traffic | Нужно открыть containerPort, network policy, security отдельно         |
| Sidecar health endpoint   | Можно агрегировать сложное состояние     | Усложняет архитектуру и debugging                                      |

Production default: для большинства Spring Boot сервисов health на том же port допустим, если security и paths настроены корректно. Отдельный management port полезен при строгих security/traffic требованиях.

---

## Production case

Симптом: после релиза `orders-api` rollout завис. Новые Pod-ы были `Running`, но `READY 0/1`. Через несколько минут часть Pod-ов начала уходить в `CrashLoopBackOff`. Пользователи видели intermittent `503` через Ingress.

Конфигурация:

```yaml

readinessProbe:

  httpGet:

    path: /actuator/health/readiness

    port: 8080

  periodSeconds: 5

  timeoutSeconds: 1

  failureThreshold: 3



livenessProbe:

  httpGet:

    path: /actuator/health/readiness

    port: 8080

  periodSeconds: 10

  timeoutSeconds: 1

  failureThreshold: 3

```

Проблема была не в Kubernetes, а в health design:

1. `livenessProbe` ходила в тот же endpoint, что и readiness.

2. Readiness включала PostgreSQL, Redis и downstream inventory API.

3. Inventory API после релиза начал отвечать медленно.

4. Readiness стала `DOWN`, что нормально убирало Pod из traffic.

5. Но liveness тоже стала `DOWN`, поэтому kubelet начал рестартить containers.

6. Рестарты создавали cold starts, новый connection storm к PostgreSQL и ещё больше latency.

Debug:

```bash

kubectl get pods -l app=orders-api

kubectl describe pod orders-api-7f9d8c9c5b-k2mnp

kubectl logs orders-api-7f9d8c9c5b-k2mnp --previous

kubectl get events --sort-by=.lastTimestamp | grep orders-api

kubectl rollout status deployment/orders-api --timeout=5m

```

В `describe pod`:

```text

Liveness probe failed: HTTP probe failed with statuscode: 503

Readiness probe failed: HTTP probe failed with statuscode: 503

Back-off restarting failed container orders-api

```

Root cause:

```text

Liveness was coupled to external dependency readiness.

A downstream outage triggered container restarts, although restart could not fix the dependency.

```

Фикс:

```yaml

management:

  endpoint:

    health:

      probes:

        enabled: true

      group:

        liveness:

          include: livenessState

        readiness:

          include: readinessState,dbPool,localQueue

```

Kubernetes:

```yaml

startupProbe:

  httpGet:

    path: /actuator/health/liveness

    port: 8080

  periodSeconds: 5

  failureThreshold: 36



readinessProbe:

  httpGet:

    path: /actuator/health/readiness

    port: 8080

  periodSeconds: 5

  timeoutSeconds: 2

  failureThreshold: 3



livenessProbe:

  httpGet:

    path: /actuator/health/liveness

    port: 8080

  periodSeconds: 10

  timeoutSeconds: 2

  failureThreshold: 5

```

Дополнительно:

- добавили startupProbe для долгого Spring Boot старта;

- увеличили liveness `failureThreshold`;

- убрали downstream API из liveness;

- readiness оставили только для локальной способности принимать traffic;

- добавили alert на restart rate;

- добавили dashboard по readiness failures отдельно от liveness restarts;

- добавили synthetic check через Ingress для end-to-end user flow.

---

## Что упускают на Middle, но обязаны знать на Senior

1. `readinessProbe` не рестартит container. Она управляет traffic routing через Pod readiness и Service endpoints.

2. `livenessProbe` должна падать только когда restart реально может помочь. Проверка внешних dependencies в liveness часто создаёт restart storm.

3. `startupProbe` лучше, чем огромный `initialDelaySeconds` у liveness. Она защищает медленный старт и включает normal probes сразу после success.

4. HTTP 200 на `/health` не означает, что сервис здоров end-to-end. Probe — локальный contract kubelet/container, а не полноценный synthetic monitoring.

5. Readiness может остановить rollout. Pod может быть `Running`, но Deployment не получит `Available` replica.

6. Probe failures часто вызваны ресурсами: CPU throttling, GC pause, memory pressure, node overload, слишком маленький `timeoutSeconds`.

7. Spring Boot Actuator liveness/readiness groups надо настраивать сознательно. Не всё, что health indicator умеет проверить, должно входить в liveness/readiness.

8. Graceful shutdown зависит от readiness, EndpointSlice propagation, load balancer/Ingress/mesh drain и `terminationGracePeriodSeconds`.

9. Exec probes плохо сочетаются с distroless images и могут сами стать источником нагрузки.

10. Probes должны быть частью SLO/observability модели: отдельные метрики для readiness failures, liveness restarts, startup failures и rollout stuck.

---

## Типичные ошибки и антипаттерны

### 1. Проверять DB в liveness

Плохо:

```yaml

livenessProbe:

  httpGet:

    path: /actuator/health

    port: 8080

```

Если `/actuator/health` включает DB, Redis, Kafka и downstream — общий dependency failure начнёт рестартить все Pod-ы.

Лучше:

```yaml

livenessProbe:

  httpGet:

    path: /actuator/health/liveness

    port: 8080

```

---

### 2. Один endpoint для всего

Плохо:

```yaml

startupProbe:

  httpGet:

    path: /health

    port: 8080

readinessProbe:

  httpGet:

    path: /health

    port: 8080

livenessProbe:

  httpGet:

    path: /health

    port: 8080

```

Почему плохо: startup, readiness и liveness отвечают на разные вопросы. Один endpoint почти всегда либо слишком слабый, либо слишком агрессивный.

Лучше:

```text

/startupz or /actuator/health/liveness for startup

/readyz or /actuator/health/readiness for readiness

/livez or /actuator/health/liveness for liveness

```

---

### 3. Слишком маленький timeout

Плохо:

```yaml

timeoutSeconds: 1

failureThreshold: 1

periodSeconds: 2

```

При GC pause или CPU throttling Pod будет флапать.

Лучше:

```yaml

timeoutSeconds: 2

failureThreshold: 3

periodSeconds: 5

```

Конкретные значения зависят от SLO, latency и профиля приложения.

---

### 4. Нет startupProbe у медленного JVM приложения

Плохо:

```yaml

livenessProbe:

  httpGet:

    path: /actuator/health/liveness

    port: 8080

  initialDelaySeconds: 30

```

Если Spring стартует 90 секунд, kubelet убьёт его до завершения.

Лучше:

```yaml

startupProbe:

  httpGet:

    path: /actuator/health/liveness

    port: 8080

  periodSeconds: 5

  failureThreshold: 30

```

---

### 5. Health endpoint закрыт auth-ом

Симптом:

```text

Readiness probe failed: HTTP probe failed with statuscode: 401

```

Фикс: разрешить kubelet health endpoint без user auth или настроить отдельный management port/network policy.

---

### 6. TCP probe вместо реальной readiness

Плохо:

```yaml

readinessProbe:

  tcpSocket:

    port: 8080

```

Порт открыт, но приложение может возвращать 500 на все запросы. TCP readiness — только минимальная проверка listener-а.

---

### 7. Тяжёлый endpoint как probe

Плохо:

```text

/actuator/health/readiness does SELECT COUNT(*) FROM huge_table

```

Почему ломается: probes создают постоянную нагрузку. На 500 Pod-ах даже дешёвая проверка становится значимой.

Лучше: lightweight local checks + separate deep synthetic monitoring.

---

### 8. Логировать каждый probe

Плохо:

```text

INFO GET /actuator/health/readiness 200

INFO GET /actuator/health/readiness 200

INFO GET /actuator/health/readiness 200

```

Почему плохо: logs забиваются шумом, растут costs, сложнее искать реальные requests.

Лучше: access log sampling/exclusion для health paths.

---

### 9. Readiness false на любую внешнюю ошибку

Если все Pod-ы зависят от одного Redis и readiness проверяет Redis, outage Redis может убрать все endpoints. Иногда лучше оставить Pod ready и отдавать graceful degradation.

---

### 10. Думать, что probe проверяет Ingress

Kubelet probe идёт с node на Pod IP. Она не проверяет DNS, Ingress, TLS, WAF, external Load Balancer, auth gateway и real user path.

---

## Практика руками

1. Создай Deployment с неправильным readiness path `/wrong`. Проверяемый результат: Pod `Running`, но `READY 0/1`; Service endpoints пустые.

2. Исправь readiness path и сделай rollout. Проверяемый результат: Pod становится `READY 1/1`, EndpointSlice получает endpoint.

3. Настрой liveness на endpoint, который начинает возвращать 500 после создания файла `/tmp/fail`. Проверяемый результат: kubelet рестартит container, `RESTARTS` увеличивается.

4. Сделай Spring Boot app со startup time 90 секунд и liveness без startupProbe. Проверяемый результат: container рестартится до успешного старта.

5. Добавь startupProbe с `failureThreshold * periodSeconds > startup time`. Проверяемый результат: приложение стартует стабильно.

6. Закрой `/actuator/health/readiness` Spring Security. Проверяемый результат: readiness fails с 401. Потом разреши endpoint.

7. Добавь readiness check на локальную queue depth. Проверяемый результат: при превышении threshold Pod становится NotReady без restart.

8. Смоделируй CPU throttling низким CPU limit и нагрузкой. Проверяемый результат: probe timeouts появляются при throttling/GC.

9. Сравни TCP readiness и HTTP readiness. Проверяемый результат: TCP может быть success, когда HTTP отдаёт 500.

10. Настрой Prometheus dashboard: restart rate, readiness failures, rollout duration, CPU throttling, p95 health endpoint latency.

---

## Interview questions

1. Чем `livenessProbe` отличается от `readinessProbe`?

2. Зачем нужна `startupProbe`, если есть `initialDelaySeconds`?

3. Что произойдёт, если readiness fails?

4. Что произойдёт, если liveness fails?

5. Почему нельзя проверять PostgreSQL в liveness?

6. Как probes влияют на rolling update Deployment?

7. Почему Pod может быть `Running`, но `READY 0/1`?

8. Как отлаживать `Readiness probe failed: connection refused`?

9. Как правильно настроить Spring Boot Actuator для Kubernetes probes?

10. Как probes связаны с graceful shutdown?

---

## 50 follow-up questions

1. Кто выполняет probes: API server, scheduler, controller manager или kubelet?

2. Куда kubelet отправляет HTTP probe: в Service, Ingress или Pod IP?

3. Какие HTTP status codes считаются success для HTTP probe?

4. Что делает readiness failure с EndpointSlice?

5. Что делает liveness failure с container?

6. Что делает startupProbe с liveness/readiness до своего success?

7. Почему startupProbe лучше большого `initialDelaySeconds`?

8. Как рассчитать максимальное окно startup?

9. Что означает `failureThreshold`?

10. Когда можно увеличить `successThreshold`?

11. Почему `timeoutSeconds: 1` может быть опасен для Java?

12. Как GC pause влияет на probe results?

13. Как CPU throttling влияет на probe results?

14. Почему liveness не должна проверять downstream HTTP API?

15. Когда readiness может проверять DB?

16. Когда readiness не должна проверять DB?

17. Что будет, если все Pod-ы станут NotReady?

18. Как readiness влияет на rollout stuck?

19. Как увидеть probe failures в `kubectl describe pod`?

20. Зачем нужны `kubectl logs --previous` при liveness restarts?

21. Чем TCP probe слабее HTTP probe?

22. Когда gRPC probe лучше HTTP probe?

23. Какие требования к gRPC health checking?

24. Почему exec probe плохо подходит для distroless image?

25. Может ли probe endpoint требовать authentication?

26. Как разрешить Actuator health endpoints в Spring Security?

27. Что такое Spring Boot liveness/readiness health groups?

28. Какие HealthIndicator можно включать в liveness?

29. Какие HealthIndicator можно включать в readiness?

30. Почему `/actuator/health` не всегда хороший probe endpoint?

31. Что делать, если management port отличается от application port?

32. Как probes взаимодействуют с Service Mesh?

33. Проверяет ли liveness Ingress TLS?

34. Чем kubelet probe отличается от synthetic monitoring?

35. Почему probes могут создавать observability noise?

36. Как исключить health checks из access logs?

37. Как probes влияют на HPA indirectly?

38. Как `terminationGracePeriodSeconds` связан с graceful shutdown?

39. Зачем иногда используют `preStop sleep`?

40. Как readiness должна вести себя при shutdown?

41. Что такое readiness gates?

42. Когда стандартной readinessProbe недостаточно?

43. Почему liveness restart может усилить outage?

44. Что такое restart storm?

45. Как отличить app bug от probe misconfiguration?

46. Как проверить endpoint изнутри Pod?

47. Как проверить endpoint через debug container?

48. Какие Prometheus metrics смотреть для probe problems?

49. Как выбрать initial probe values для JVM сервиса?

50. Как объяснить probes на senior system design собесе?

---

## Шпаргалка на 30 секунд

- `startupProbe` — даёт приложению время стартовать; пока она не прошла, liveness/readiness не работают.

- `readinessProbe` — traffic gate; failure убирает Pod из Service endpoints, но не рестартит container.

- `livenessProbe` — restart trigger; failure приводит к restart container.

- Не проверяй внешние dependencies в liveness, если restart Pod-а их не починит.

- Для Spring Boot используй `/actuator/health/liveness` и `/actuator/health/readiness`.

- Readiness может зависить rollout; liveness может создать `CrashLoopBackOff`.

- Probe failures часто вызваны не endpoint-ом, а CPU throttling, GC pause, auth, wrong path, wrong port или слишком маленьким timeout.

- Probes не заменяют synthetic monitoring, metrics, logs, traces и SLO alerts.

---

## Что почитать дальше

1. [Kubernetes Docs — Liveness, Readiness, and Startup Probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/) — концептуальная страница про три типа probes, механизмы проверок и базовую семантику.

2. [Kubernetes Docs — Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/) — официальный practical guide с YAML-примерами HTTP/TCP/gRPC/exec probes.

3. [Kubernetes Docs — Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/) — важно для понимания Pod phases, container states, readiness и restart behavior.

4. [Kubernetes Docs — Debug Running Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/) — как использовать `kubectl logs`, `exec`, `debug` и ephemeral containers для диагностики.

5. [Kubernetes Docs — Services](https://kubernetes.io/docs/concepts/services-networking/service/) — нужно понимать, как readiness влияет на endpoints и Service routing.

6. [Spring Boot Docs — Actuator Endpoints](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html) — базовая документация по Actuator endpoints и health checks.

7. [Spring Boot Docs — Kubernetes Container Lifecycle](https://docs.spring.io/spring-boot/reference/deployment/cloud.html#deployment.cloud.kubernetes.container-lifecycle) — Spring Boot guidance по liveness/readiness probes и graceful shutdown.

8. [Spring Boot Docs — Application Availability](https://docs.spring.io/spring-boot/reference/features/spring-application.html#features.spring-application.application-availability) — модель `LivenessState` и `ReadinessState`.

9. [Google SRE Book — Handling Overload](https://sre.google/sre-book/handling-overload/) — полезно для понимания readiness, load shedding и overload behavior.

10. [Google SRE Book — Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/) — почему probes не заменяют нормальный monitoring и SLO.

---

## Недостающие смежные темы

- [[11_Docker_Kubernetes_DevOps/Kubernetes Debugging|Kubernetes Debugging]] — как читать events, describe, logs, previous logs, EndpointSlice и использовать ephemeral containers.

- [[11_Docker_Kubernetes_DevOps/Kubernetes Deployment Service Ingress|Kubernetes Deployment Service Ingress]] — readiness напрямую влияет на rollout и Service endpoints.

- [[11_Docker_Kubernetes_DevOps/Kubernetes ConfigMap Secret|Kubernetes ConfigMap Secret]] — неправильный config часто ломает startup/readiness probes.

- Spring Boot Actuator — отдельная заметка нужна для health groups, custom indicators, exposure и security.

- [[06_Spring_Enterprise/Spring Security JWT OAuth2 OIDC|Spring Security JWT OAuth2 OIDC]] — health endpoints не должны случайно закрываться user auth flow.

- [[11_Docker_Kubernetes_DevOps/Docker Production Images|Docker Production Images]] — distroless images влияют на exec probes и debugging strategy.

- [[12_Observability_Production/Observability Master Map|Observability Master Map]] — probe failures должны быть связаны с metrics/logs/traces/alerts.

- SLO Error Budget — probes локальные, а SLO измеряет пользовательский опыт.

- Kubernetes Resources QoS JVM — CPU throttling, memory limits и GC pauses часто проявляются как probe failures.

- Service Mesh Basics — mesh sidecars могут менять health/routing/drain behavior.
