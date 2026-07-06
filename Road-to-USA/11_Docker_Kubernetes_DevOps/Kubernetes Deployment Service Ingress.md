---
type: skill
area: Platform
level: senior
status: weak
current_score: 2
target_score: 4
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - platform
related:
---

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Debugging|Kubernetes Debugging]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes ConfigMap Secret|Kubernetes ConfigMap Secret]]"

  - "[[11_Docker_Kubernetes_DevOps/Helm Basics|Helm Basics]]"

  - "[[11_Docker_Kubernetes_DevOps/Docker Production Images|Docker Production Images]]"

  - "[[11_Docker_Kubernetes_DevOps/CI CD for Java|CI CD for Java]]"

  - "Kubernetes Resource Requests Limits"

  - "[[12_Observability_Production/Observability Master Map|Observability Master Map]]"

  - "Spring Boot Actuator"

  - "[[06_Spring_Enterprise/Spring Boot Autoconfiguration|Spring Boot Autoconfiguration]]"

  - "Kubernetes Networking"

  - "Gateway API"

---

# Kubernetes Deployment Service Ingress

## TL;DR

`Deployment`, `Service` и `Ingress` — базовая тройка Kubernetes для запуска backend-приложения в production.

`Deployment` отвечает за desired state приложения: сколько Pod-ов должно работать, какой image, какие env/volumes/probes/resources, как делать rolling update и rollback. Под капотом Deployment управляет `ReplicaSet`, а ReplicaSet создаёт Pod-ы.

`Service` даёт стабильную сетевую точку доступа к динамическим Pod-ам. Pod-ы могут пересоздаваться и менять IP, а Service остаётся стабильным DNS/IP abstraction. Service выбирает Pod-ы через labels/selectors и публикует их через `EndpointSlice`.

`Ingress` описывает L7 HTTP/HTTPS routing снаружи к Service: host, path, TLS, backend service. Но сам Ingress object ничего не проксирует. Нужен Ingress Controller: NGINX, Traefik, HAProxy, cloud controller, Envoy-based controller или migration path в Gateway API.

На Senior-уровне важно видеть всю цепочку: `Client → DNS → Load Balancer → Ingress Controller → Ingress rule → Service → EndpointSlice → Pod IP:targetPort → container → readiness`. Большинство production-ошибок происходит не в Kubernetes «вообще», а в несовпадении labels, ports, probes, rollout strategy, resource limits, IngressClass, TLS secret, path matching или controller-specific annotations.

Production-правило: Deployment даёт controlled rollout, Service даёт stable discovery/load balancing, Ingress даёт external L7 entrypoint. Но zero-downtime получается только если readiness/liveness/startup probes, graceful shutdown, rollingUpdate, PDB, resource requests, application shutdown hooks и Ingress/LB draining настроены согласованно.

---

## Mental model

Представь сеть ресторанов.

`Deployment` — это план управляющей компании: в городе должно работать 5 одинаковых ресторанов версии `v2`, обновлять их по одному, старые не закрывать, пока новые не готовы принимать гостей.

`ReplicaSet` — конкретная партия ресторанов одной версии. Когда выходит новая версия меню или кухни, создаётся новая партия, а старая постепенно выводится из эксплуатации.

`Pod` — конкретный ресторан. Он может закрыться, переехать, открыться заново и получить новый адрес.

`Service` — единый телефонный номер доставки. Клиент звонит в один номер, а система направляет заказ в один из реально открытых ресторанов. Клиенту не нужно знать адрес каждого ресторана.

`EndpointSlice` — актуальный список ресторанов, которые реально открыты и готовы принимать заказы.

`Ingress` — городская витрина и доменное имя: `orders.example.com/api/orders`. Она решает, куда направить HTTP-запрос по host/path.

`Ingress Controller` — реальный диспетчер на входе: NGINX/Traefik/Envoy/cloud LB, который читает Ingress rules и настраивает proxy.

Где метафора ломается как реальный Kubernetes:

- `Deployment` не запускает контейнеры напрямую; он управляет ReplicaSet-ами;

- `Service` не проверяет здоровье приложения сам по себе; он маршрутизирует на endpoints, которые появляются только если Pod проходит readiness;

- `Ingress` без controller — просто YAML в API server, трафик он не примет;

- `port`, `targetPort`, `containerPort` и `nodePort` — разные вещи;

- `Running` Pod не равен ready endpoint;

- `RollingUpdate` не гарантирует zero-downtime, если приложение не умеет graceful shutdown или readiness врет;

- annotations у Ingress почти всегда controller-specific, переносимость между controller-ами ограничена;

- для новых L7/L4 traffic-management сценариев Kubernetes ecosystem всё чаще смотрит в сторону Gateway API, но Ingress всё ещё массово используется.

> [!warning] Senior-формулировка

> Deployment, Service и Ingress — это не «три YAML-а для запуска приложения», а три разных слоя control plane: rollout/state management, stable service discovery/load balancing и external L7 routing. Debugging должен идти по цепочке от desired state до реального endpoint-а и HTTP response.

---

## Как это работает внутри

Упрощённая цепочка для типичного Spring Boot backend:

```mermaid

flowchart TD

  A[CI/CD applies manifests] --> B[Kubernetes API Server]

  B --> C[Deployment]

  C --> D[Deployment Controller]

  D --> E[ReplicaSet]

  E --> F[Pods]

  F --> G[Readiness Probe]

  G -->|Ready| H[EndpointSlice]

  H --> I[Service]

  I --> J[Cluster DNS]

  B --> K[Ingress]

  K --> L[Ingress Controller]

  L --> M[Load Balancer]

  N[Client] --> O[DNS name]

  O --> M

  M --> L

  L --> I

  I --> H

  H --> F

  F --> P[Container targetPort]

  P --> Q[Java application]

```

В этой цепочке каждый слой отвечает только за свою часть.

| Слой                 | За что отвечает                                                 | За что не отвечает                                   |
| -------------------- | --------------------------------------------------------------- | ---------------------------------------------------- |
| `Deployment`         | replicas, rollout, rollback, ReplicaSet ownership, Pod template | HTTP routing, external traffic, TLS                  |
| `ReplicaSet`         | поддерживает нужное количество Pod-ов одной версии              | rollout strategy как бизнес-операция                 |
| `Pod`                | единица запуска containers                                      | стабильный IP навсегда                               |
| `Service`            | стабильный virtual IP/DNS и routing на endpoints                | L7 routing по path/host, TLS termination             |
| `EndpointSlice`      | список backend endpoints для Service                            | выбор business route                                 |
| `Ingress`            | declarative HTTP routing rules                                  | proxy без controller-а                               |
| `Ingress Controller` | реальная proxy/LB конфигурация                                  | исправление неправильных Service selector/targetPort |
| `Readiness Probe`    | решает, можно ли давать трафик Pod-у                            | гарантию, что бизнес-функция полностью корректна     |

> [!note] Версия и scope

> Заметка ориентирована на Kubernetes 1.29+ / 1.30+ / 1.31+ / 1.32+ / 1.33+ и production-практики 2026 года. Базовая модель Deployment/Service/Ingress стабильна давно. Важные современные нюансы: EndpointSlice вместо legacy Endpoints, Gateway API как новая модель traffic management, controller-specific Ingress annotations, Pod graceful shutdown, PDB, topology-aware routing, GitOps и supply-chain controls.

---

## Deployment, Service, Ingress: короткое сравнение

| Объект       | Главный вопрос                                       | Основной selector/contract                       | Production-риск                                                              |
| ------------ | ---------------------------------------------------- | ------------------------------------------------ | ---------------------------------------------------------------------------- |
| `Deployment` | Какие Pod-ы и сколько replicas должны быть запущены? | `.spec.selector` + `.spec.template.labels`       | selector mismatch, плохой rollout, wrong image, broken probes                |
| `Service`    | Как стабильно достучаться до меняющихся Pod-ов?      | `.spec.selector` → Pod labels → EndpointSlices   | wrong selector, wrong targetPort, no endpoints, traffic to unready Pods      |
| `Ingress`    | Как HTTP/HTTPS трафик снаружи попадёт к Service?     | host/path rules + ingressClass + backend Service | no controller, wrong class, TLS secret, bad path matching, wrong annotations |

---

## Deployment

`Deployment` — workload-controller для stateless приложений. Он описывает желаемое состояние: image, replicas, labels, probes, resources, env, volumes и rollout strategy.

Минимальный production-friendly пример:

```yaml

apiVersion: apps/v1

kind: Deployment

metadata:

  name: orders-api

  labels:

    app.kubernetes.io/name: orders-api

    app.kubernetes.io/part-of: ecommerce

spec:

  replicas: 3

  revisionHistoryLimit: 5

  progressDeadlineSeconds: 300

  minReadySeconds: 10

  strategy:

    type: RollingUpdate

    rollingUpdate:

      maxSurge: 1

      maxUnavailable: 0

  selector:

    matchLabels:

      app.kubernetes.io/name: orders-api

  template:

    metadata:

      labels:

        app.kubernetes.io/name: orders-api

        app.kubernetes.io/part-of: ecommerce

    spec:

      terminationGracePeriodSeconds: 30

      containers:

        - name: orders-api

          image: registry.example.com/orders-api:1.2.3

          imagePullPolicy: IfNotPresent

          ports:

            - name: http

              containerPort: 8080

          env:

            - name: SPRING_PROFILES_ACTIVE

              value: prod

          resources:

            requests:

              cpu: 250m

              memory: 512Mi

            limits:

              cpu: "1"

              memory: 1024Mi

          startupProbe:

            httpGet:

              path: /actuator/health/liveness

              port: http

            failureThreshold: 30

            periodSeconds: 2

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

### Что Deployment создаёт внутри

```mermaid

flowchart TD

  A[Deployment orders-api] --> B[ReplicaSet orders-api-abc123]

  A --> C[ReplicaSet orders-api-def456]

  B --> D[Old Pods v1]

  C --> E[New Pods v2]

  A --> F[Rollout strategy]

  F --> G[Scale up new ReplicaSet]

  F --> H[Scale down old ReplicaSet]

```

Deployment управляет ReplicaSet-ами. При изменении `.spec.template` создаётся новый ReplicaSet. Старый ReplicaSet остаётся в истории для rollback, если `revisionHistoryLimit` это позволяет.

Важно: изменение metadata Deployment, которое не меняет `.spec.template`, обычно не создаёт новый ReplicaSet. Чтобы форсировать rollout, нужно изменить Pod template: image, env, labels, annotations, checksum/config и т.д.

---

### Deployment selector

Самая важная связка:

```yaml

spec:

  selector:

    matchLabels:

      app.kubernetes.io/name: orders-api

  template:

    metadata:

      labels:

        app.kubernetes.io/name: orders-api

```

`selector` Deployment должен совпадать с labels Pod template. Иначе Deployment не сможет корректно управлять Pod-ами.

> [!danger] Selector почти immutable

> В `apps/v1` selector Deployment после создания практически нельзя безопасно менять как обычное поле. Неправильный selector — частая причина пересоздания Deployment через delete/apply или migration plan.

Плохой пример:

```yaml

spec:

  selector:

    matchLabels:

      app: orders-api

  template:

    metadata:

      labels:

        app: orders

```

Симптомы:

- Deployment не создаёт ожидаемые Pod-ы;

- ReplicaSet не владеет Pod-ами;

- `kubectl describe deployment` показывает selector, который не совпадает с template labels;

- rollout stuck.

---

### RollingUpdate

По умолчанию Deployment использует rolling update. Kubernetes постепенно создаёт Pod-ы новой версии и удаляет Pod-ы старой версии.

```yaml

strategy:

  type: RollingUpdate

  rollingUpdate:

    maxSurge: 1

    maxUnavailable: 0

```

| Параметр                  | Что означает                                                  | Senior-нюанс                                               |
| ------------------------- | ------------------------------------------------------------- | ---------------------------------------------------------- |
| `maxSurge`                | сколько дополнительных Pod-ов можно создать сверх replicas    | требует свободной capacity на nodes                        |
| `maxUnavailable`          | сколько Pod-ов может быть unavailable во время rollout        | `0` помогает zero-downtime, но может застрять без capacity |
| `minReadySeconds`         | сколько Pod должен быть Ready перед зачётом как available     | полезно против flaky readiness                             |
| `progressDeadlineSeconds` | сколько ждать прогресса rollout до `ProgressDeadlineExceeded` | не убивает rollout сам, но сигналит проблему               |
| `revisionHistoryLimit`    | сколько старых ReplicaSet оставить                            | влияет на rollback history                                 |

```mermaid

sequenceDiagram

  participant D as Deployment Controller

  participant Old as Old ReplicaSet v1

  participant New as New ReplicaSet v2

  participant EP as EndpointSlice

  D->>New: create new ReplicaSet

  D->>New: scale up by maxSurge

  New->>EP: new Pod becomes Ready

  D->>Old: scale down old ReplicaSet

  D->>New: continue until desired replicas

  D->>Old: old ReplicaSet replicas = 0

```

Production-ловушка: если `maxUnavailable: 0`, `maxSurge: 1`, а в кластере нет свободной CPU/memory capacity, rollout может застрять, потому что новый Pod не schedule-ится, а старый нельзя удалить.

---

### Recreate strategy

```yaml

strategy:

  type: Recreate

```

`Recreate` сначала убивает старые Pod-ы, потом создаёт новые. Это почти всегда downtime.

Когда допустимо:

- dev/test;

- singleton workload без требований доступности;

- приложение не поддерживает две версии одновременно;

- миграция требует остановить старую версию перед запуском новой;

- временная emergency-мера с понятным blast radius.

Для обычного Java API в production — почти всегда `RollingUpdate`.

---

### Deployment conditions

Команды:

```bash

kubectl get deployment orders-api

kubectl describe deployment orders-api

kubectl rollout status deployment/orders-api --timeout=5m

kubectl rollout history deployment/orders-api

kubectl get rs -l app.kubernetes.io/name=orders-api

kubectl get pods -l app.kubernetes.io/name=orders-api

```

Типичные conditions:

| Condition                                        | Значение                          | Что значит                                  |
| ------------------------------------------------ | --------------------------------- | ------------------------------------------- |
| `Available=True`                                 | есть минимальная доступность      | часть Pod-ов готова обслуживать             |
| `Progressing=True`                               | rollout двигается или завершён    | нужно смотреть reason/message               |
| `Progressing=False` + `ProgressDeadlineExceeded` | rollout не прогрессирует          | новые Pod-ы не становятся available         |
| `ReplicaFailure=True`                            | контроллер не может создать Pod-ы | quota, permission, invalid spec, scheduling |

---

### Rollout и rollback команды

```bash

kubectl set image deployment/orders-api orders-api=registry.example.com/orders-api:1.2.4

kubectl rollout status deployment/orders-api --timeout=5m

kubectl rollout history deployment/orders-api

kubectl rollout history deployment/orders-api --revision=3

kubectl rollout undo deployment/orders-api

kubectl rollout undo deployment/orders-api --to-revision=2

kubectl rollout pause deployment/orders-api

kubectl rollout resume deployment/orders-api

kubectl rollout restart deployment/orders-api

```

`rollout restart` добавляет/меняет annotation в Pod template, из-за чего создаётся новый ReplicaSet. Это полезно после изменения ConfigMap/Secret, если нет checksum annotation.

---

### Deployment и zero-downtime

Zero-downtime — не одно поле в YAML. Это согласование нескольких механизмов.

| Механизм                        | Зачем нужен                                                 |
| ------------------------------- | ----------------------------------------------------------- |
| `readinessProbe`                | не давать трафик Pod-у до готовности                        |
| `startupProbe`                  | не убить медленно стартующее приложение liveness-пробой     |
| `livenessProbe`                 | рестартить зависший процесс, но не лечить downstream outage |
| `maxUnavailable: 0`             | не уменьшать доступную capacity во время rollout            |
| `maxSurge: 1+`                  | создать новые Pod-ы перед удалением старых                  |
| `preStop`                       | дать приложению начать graceful shutdown перед SIGTERM      |
| `terminationGracePeriodSeconds` | дать время завершить in-flight requests                     |
| Spring graceful shutdown        | перестать принимать новые запросы и дождаться старых        |
| PDB                             | защитить от voluntary disruptions                           |
| Load balancer draining          | не слать новые запросы на terminating endpoints             |

Spring Boot graceful shutdown example:

```yaml

server:

  shutdown: graceful

spring:

  lifecycle:

    timeout-per-shutdown-phase: 30s

```

Kubernetes lifecycle example:

```yaml

lifecycle:

  preStop:

    exec:

      command: ["/bin/sh", "-c", "sleep 10"]

terminationGracePeriodSeconds: 40

```

`preStop sleep` — грубый, но часто рабочий способ дать Ingress/LB/EndpointSlice время перестать отправлять новые запросы на Pod. Более правильно — приложение само переключает readiness в false и корректно drain-ит requests.

---

## Service

`Service` — стабильная abstraction для доступа к набору Pod-ов. Pod IP ephemeral, Service DNS/IP стабильнее.

Минимальный ClusterIP Service:

```yaml

apiVersion: v1

kind: Service

metadata:

  name: orders-api

  labels:

    app.kubernetes.io/name: orders-api

spec:

  type: ClusterIP

  selector:

    app.kubernetes.io/name: orders-api

  ports:

    - name: http

      protocol: TCP

      port: 80

      targetPort: http

```

Разница между port concepts:

| Поле                 | Где живёт                     | Что означает                                          |
| -------------------- | ----------------------------- | ----------------------------------------------------- |
| `containerPort`      | Pod container spec            | документирует порт контейнера, удобно для named ports |
| `targetPort`         | Service                       | порт Pod-а, куда Service отправляет трафик            |
| `port`               | Service                       | порт самого Service внутри cluster                    |
| `nodePort`           | NodePort/LoadBalancer Service | порт на каждой Node                                   |
| Ingress backend port | Ingress                       | порт Service, не Pod-а                                |

> [!warning] Частая ошибка

> Ingress backend указывает на Service `port`, а не на container `targetPort`. Если Service `port: 80`, `targetPort: 8080`, то Ingress должен ссылаться на `80` или named service port `http`.

---

### Service selector и EndpointSlice

Service не отправляет трафик «в Deployment». Service выбирает Pod-ы по labels.

```mermaid

flowchart LR

  A[Service selector app=orders-api] --> B[Pod labels app=orders-api]

  B --> C[EndpointSlice]

  C --> D[Pod IP 10.1.1.10:8080]

  C --> E[Pod IP 10.1.2.11:8080]

  C --> F[Pod IP 10.1.3.12:8080]

```

Проверка:

```bash

kubectl get svc orders-api

kubectl describe svc orders-api

kubectl get endpointslice -l kubernetes.io/service-name=orders-api

kubectl get endpoints orders-api

kubectl get pods -l app.kubernetes.io/name=orders-api --show-labels

```

Если Service есть, но endpoints пустые:

- selector не совпадает с Pod labels;

- Pod-ы не Ready;

- неправильный namespace;

- Service без selector и EndpointSlice не создан вручную;

- readiness probe fail;

- Pod-ы terminating;

- labels изменились при rollout.

---

### Service types

| Type                       | Где доступен                 | Когда использовать                             | Production-нюанс                                 |
| -------------------------- | ---------------------------- | ---------------------------------------------- | ------------------------------------------------ |
| `ClusterIP`                | внутри cluster               | internal services, backend-to-backend          | default для большинства сервисов                 |
| `NodePort`                 | через Node IP + static port  | rarely direct, часто как база для LoadBalancer | открывает порт на nodes, firewall/security важны |
| `LoadBalancer`             | external cloud LB            | external L4 access                             | cloud-specific behavior, cost, health checks     |
| `ExternalName`             | DNS CNAME                    | alias на внешний DNS name                      | нет proxy/endpoints, только DNS mapping          |
| Headless `clusterIP: None` | DNS records на Pod endpoints | StatefulSet, direct discovery                  | client-side balancing, не обычный VIP            |

Для типичного HTTP backend с Ingress обычно:

```text

Ingress Controller Service = LoadBalancer

Application Service = ClusterIP

Application Deployment = internal Pods

```

То есть наружу торчит не каждый backend Service, а Ingress Controller.

---

### ClusterIP Service

```yaml

apiVersion: v1

kind: Service

metadata:

  name: orders-api

spec:

  type: ClusterIP

  selector:

    app.kubernetes.io/name: orders-api

  ports:

    - name: http

      port: 80

      targetPort: http

```

Внутри namespace приложение доступно как:

```text

http://orders-api

http://orders-api.default.svc.cluster.local

```

Из другого namespace:

```text

http://orders-api.ecommerce.svc.cluster.local

```

---

### NodePort Service

```yaml

apiVersion: v1

kind: Service

metadata:

  name: orders-api-nodeport

spec:

  type: NodePort

  selector:

    app.kubernetes.io/name: orders-api

  ports:

    - name: http

      port: 80

      targetPort: http

      nodePort: 30080

```

NodePort полезен для:

- локального обучения;

- bare-metal setups;

- debugging;

- foundation для некоторых LoadBalancer implementations.

В managed cloud production прямой NodePort наружу обычно хуже, чем LoadBalancer/Ingress/Gateway.

---

### LoadBalancer Service

```yaml

apiVersion: v1

kind: Service

metadata:

  name: ingress-nginx-controller

spec:

  type: LoadBalancer

  selector:

    app.kubernetes.io/name: ingress-nginx

  ports:

    - name: http

      port: 80

      targetPort: http

    - name: https

      port: 443

      targetPort: https

```

В cloud это обычно создаёт внешний load balancer. Поведение зависит от provider-а: AWS, GCP, Azure, DigitalOcean, bare metal MetalLB.

Production-нюансы:

- cost за LoadBalancer;

- source IP preservation;

- health check path;

- idle timeout;

- cross-zone balancing;

- annotations cloud provider-а;

- firewall/security groups;

- TLS termination location.

---

### Headless Service

```yaml

apiVersion: v1

kind: Service

metadata:

  name: postgres

spec:

  clusterIP: None

  selector:

    app.kubernetes.io/name: postgres

  ports:

    - name: postgres

      port: 5432

      targetPort: 5432

```

Headless Service не даёт обычный virtual IP. DNS возвращает endpoints напрямую.

Когда нужен:

- StatefulSet;

- databases;

- direct Pod identity;

- service discovery, где клиент сам балансирует;

- Kafka/ZooKeeper/consensus systems, если chart так устроен.

Для обычного stateless Spring Boot API headless обычно не нужен.

---

### Named ports

Хорошая практика:

```yaml

containers:

  - name: orders-api

    ports:

      - name: http

        containerPort: 8080

---

apiVersion: v1

kind: Service

metadata:

  name: orders-api

spec:

  ports:

    - name: http

      port: 80

      targetPort: http

```

Плюсы named ports:

- меньше ошибок при смене containerPort;

- Ingress/Service/probes читаются лучше;

- можно иметь разные Pod versions с разными numeric ports, если name стабилен.

Минус: если named port указан неверно или отсутствует в container spec, endpoints/routing сломаются неочевидно.

---

## Ingress

`Ingress` — Kubernetes object для HTTP/HTTPS routing к Service. Он задаёт правила host/path → backend service.

Важно: Ingress работает только если в cluster есть Ingress Controller.

```yaml

apiVersion: networking.k8s.io/v1

kind: Ingress

metadata:

  name: orders-api

  annotations:

    nginx.ingress.kubernetes.io/proxy-read-timeout: "30"

spec:

  ingressClassName: nginx

  tls:

    - hosts:

        - orders.example.com

      secretName: orders-api-tls

  rules:

    - host: orders.example.com

      http:

        paths:

          - path: /api/orders

            pathType: Prefix

            backend:

              service:

                name: orders-api

                port:

                  name: http

```

---

### Ingress object vs Ingress Controller

```mermaid

flowchart TD

  A[Ingress YAML] --> B[Kubernetes API]

  B --> C[Ingress Controller watches API]

  C --> D[Generates proxy config]

  D --> E[NGINX or Envoy or Traefik]

  F[External Load Balancer] --> E

  E --> G[Service]

  G --> H[EndpointSlice]

  H --> I[Pod]

```

| Компонент            | Роль                                            |
| -------------------- | ----------------------------------------------- |
| `Ingress`            | declarative routing rules                       |
| `IngressClass`       | какой controller должен обработать Ingress      |
| `Ingress Controller` | реальный proxy/control loop                     |
| Controller Service   | обычно `LoadBalancer`, принимает внешний трафик |
| Backend Service      | ClusterIP Service приложения                    |
| TLS Secret           | certificate/private key для HTTPS termination   |

Если Ingress created, но трафик не работает:

- controller не установлен;

- wrong `ingressClassName`;

- controller не смотрит этот class;

- LoadBalancer controller не выдал external IP;

- DNS не указывает на LB;

- Service backend без endpoints;

- TLS secret отсутствует/невалиден;

- controller-specific annotation написана не для этого controller-а;

- path matching/rewrite не соответствует ожиданиям.

---

### IngressClass

```yaml

apiVersion: networking.k8s.io/v1

kind: IngressClass

metadata:

  name: nginx

spec:

  controller: k8s.io/ingress-nginx

```

Ingress:

```yaml

spec:

  ingressClassName: nginx

```

Senior-нюанс: старый annotation `kubernetes.io/ingress.class` ещё встречается в старых charts, но современная модель — `spec.ingressClassName`. Поведение зависит от controller-а и cluster defaults.

Проверка:

```bash

kubectl get ingressclass

kubectl describe ingressclass nginx

kubectl get ingress -A

kubectl describe ingress orders-api

```

---

### Path matching

Ingress v1 поддерживает `pathType`:

| pathType                 | Что означает                  | Когда использовать                        |
| ------------------------ | ----------------------------- | ----------------------------------------- |
| `Exact`                  | только точное совпадение path | `/health`, `/login`                       |
| `Prefix`                 | prefix match по path segments | `/api/orders`                             |
| `ImplementationSpecific` | controller-specific логика    | только если понимаешь controller behavior |

Пример:

```yaml

paths:

  - path: /api/orders

    pathType: Prefix

    backend:

      service:

        name: orders-api

        port:

          name: http

```

С `Prefix` path `/api/orders/123` должен матчиться. Но rewrite, trailing slash и regex — это уже controller-specific annotations.

> [!danger] Ingress annotations не portable

> `nginx.ingress.kubernetes.io/rewrite-target`, `traefik.ingress.kubernetes.io/*`, cloud-specific annotations и ALB annotations имеют разную семантику. Их нельзя механически переносить между controller-ами.

---

### TLS

TLS для Ingress обычно хранится в Secret типа `kubernetes.io/tls`:

```yaml

apiVersion: v1

kind: Secret

metadata:

  name: orders-api-tls

type: kubernetes.io/tls

data:

  tls.crt: BASE64_CERT

  tls.key: BASE64_KEY

```

Ingress:

```yaml

spec:

  tls:

    - hosts:

        - orders.example.com

      secretName: orders-api-tls

```

В production чаще используют cert-manager:

```yaml

apiVersion: cert-manager.io/v1

kind: Certificate

metadata:

  name: orders-api-tls

spec:

  secretName: orders-api-tls

  dnsNames:

    - orders.example.com

  issuerRef:

    name: letsencrypt-prod

    kind: ClusterIssuer

```

Типичные TLS проблемы:

- Secret в другом namespace;

- wrong secret name;

- cert не содержит нужный DNS name в SAN;

- expired certificate;

- controller не умеет/не настроен читать этот Secret;

- cert-manager не выпустил certificate из-за DNS/HTTP-01 challenge;

- TLS termination происходит не там, где команда думает.

---

### Ingress и Gateway API

Ingress прост и массово распространён, но ограничен. Более современная модель — Gateway API.

| Ingress                               | Gateway API                                 |
| ------------------------------------- | ------------------------------------------- |
| один объект для HTTP routing          | разделение GatewayClass, Gateway, HTTPRoute |
| annotations для advanced features     | typed API resources                         |
| controller-specific behavior          | лучше описанная portability model           |
| хорошо для простого host/path routing | лучше для complex traffic management        |
| legacy-де-факто стандарт              | modern Kubernetes networking direction      |

Senior-позиция: для existing clusters Ingress знать обязательно. Для new platform design в 2026 стоит оценивать Gateway API, особенно если нужны typed routes, multi-team ownership, richer traffic policies и меньше annotation magic.

---

## Полная цепочка request path

```mermaid

sequenceDiagram

  participant Client as Client

  participant DNS as Public DNS

  participant LB as External Load Balancer

  participant IC as Ingress Controller

  participant SVC as Service orders-api

  participant EPS as EndpointSlice

  participant Pod as Pod orders-api

  participant App as Spring Boot app



  Client->>DNS: resolve orders.example.com

  DNS-->>Client: LB IP/CNAME

  Client->>LB: HTTPS request /api/orders

  LB->>IC: forward TCP/HTTP

  IC->>IC: match Ingress host/path

  IC->>SVC: proxy to Service backend

  SVC->>EPS: choose ready endpoint

  EPS-->>SVC: Pod IP:targetPort

  SVC->>Pod: forward request

  Pod->>App: HTTP on container port

  App-->>Client: response

```

Debugging этой цепочки:

```text

DNS → external LB → Ingress Controller Service → Ingress rule → backend Service → EndpointSlice → Pod readiness → container port → app logs

```

---

## Full example: Spring Boot API

### Deployment

```yaml

apiVersion: apps/v1

kind: Deployment

metadata:

  name: orders-api

  labels:

    app.kubernetes.io/name: orders-api

    app.kubernetes.io/component: backend

    app.kubernetes.io/part-of: ecommerce

spec:

  replicas: 3

  revisionHistoryLimit: 5

  progressDeadlineSeconds: 300

  minReadySeconds: 10

  strategy:

    type: RollingUpdate

    rollingUpdate:

      maxSurge: 1

      maxUnavailable: 0

  selector:

    matchLabels:

      app.kubernetes.io/name: orders-api

  template:

    metadata:

      labels:

        app.kubernetes.io/name: orders-api

        app.kubernetes.io/component: backend

        app.kubernetes.io/part-of: ecommerce

      annotations:

        checksum/config: "replace-by-helm-template"

    spec:

      terminationGracePeriodSeconds: 40

      containers:

        - name: orders-api

          image: registry.example.com/orders-api:1.2.3

          imagePullPolicy: IfNotPresent

          ports:

            - name: http

              containerPort: 8080

          env:

            - name: SPRING_PROFILES_ACTIVE

              value: prod

            - name: JAVA_TOOL_OPTIONS

              value: "-XX:MaxRAMPercentage=75 -XX:+ExitOnOutOfMemoryError"

          resources:

            requests:

              cpu: 250m

              memory: 512Mi

            limits:

              cpu: "1"

              memory: 1024Mi

          lifecycle:

            preStop:

              exec:

                command: ["/bin/sh", "-c", "sleep 10"]

          startupProbe:

            httpGet:

              path: /actuator/health/liveness

              port: http

            failureThreshold: 30

            periodSeconds: 2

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

### Service

```yaml

apiVersion: v1

kind: Service

metadata:

  name: orders-api

  labels:

    app.kubernetes.io/name: orders-api

spec:

  type: ClusterIP

  selector:

    app.kubernetes.io/name: orders-api

  ports:

    - name: http

      protocol: TCP

      port: 80

      targetPort: http

```

### Ingress

```yaml

apiVersion: networking.k8s.io/v1

kind: Ingress

metadata:

  name: orders-api

  annotations:

    nginx.ingress.kubernetes.io/proxy-connect-timeout: "5"

    nginx.ingress.kubernetes.io/proxy-read-timeout: "30"

    nginx.ingress.kubernetes.io/proxy-send-timeout: "30"

spec:

  ingressClassName: nginx

  tls:

    - hosts:

        - orders.example.com

      secretName: orders-api-tls

  rules:

    - host: orders.example.com

      http:

        paths:

          - path: /api/orders

            pathType: Prefix

            backend:

              service:

                name: orders-api

                port:

                  name: http

```

### PodDisruptionBudget

```yaml

apiVersion: policy/v1

kind: PodDisruptionBudget

metadata:

  name: orders-api

spec:

  minAvailable: 2

  selector:

    matchLabels:

      app.kubernetes.io/name: orders-api

```

PDB не защищает от container crash, OOMKilled или node hard failure. Он защищает от voluntary disruptions: drain, eviction, maintenance.

---

## Labels и selectors

Хороший label set:

```yaml

app.kubernetes.io/name: orders-api

app.kubernetes.io/instance: orders-api-prod

app.kubernetes.io/version: "1.2.3"

app.kubernetes.io/component: backend

app.kubernetes.io/part-of: ecommerce

app.kubernetes.io/managed-by: Helm

```

Что чем выбирает:

| Объект                       | Selector выбирает                             |
| ---------------------------- | --------------------------------------------- |
| Deployment `.spec.selector`  | Pod-ы, которыми владеет ReplicaSet/Deployment |
| Service `.spec.selector`     | Pod-ы, на которые маршрутизировать traffic    |
| PDB `.spec.selector`         | Pod-ы, защищённые disruption budget           |
| NetworkPolicy `.podSelector` | Pod-ы, к которым применить policy             |
| HPA `scaleTargetRef`         | объект, который масштабировать                |

> [!danger] Не смешивай selectors

> Deployment selector и Service selector могут быть похожими, но выполняют разные задачи. Ошибка в Deployment selector ломает ownership/rollout. Ошибка в Service selector ломает traffic routing.

---

## Debugging playbook

### Deployment не создаёт Pod-ы

```bash

kubectl get deployment orders-api

kubectl describe deployment orders-api

kubectl get rs -l app.kubernetes.io/name=orders-api

kubectl get pods -l app.kubernetes.io/name=orders-api

kubectl get events --sort-by=.lastTimestamp

```

Проверить:

- selector совпадает с template labels;

- quota не превышена;

- imagePullSecrets доступны;

- namespace правильный;

- admission policy не отклоняет Pod;

- resources requests не слишком большие;

- node selectors/affinity/taints не блокируют scheduling.

---

### Rollout завис

```bash

kubectl rollout status deployment/orders-api --timeout=5m

kubectl describe deployment orders-api

kubectl get rs -l app.kubernetes.io/name=orders-api

kubectl get pods -l app.kubernetes.io/name=orders-api -o wide

kubectl describe pod <new-pod>

kubectl logs <new-pod> --all-containers=true

kubectl logs <new-pod> --previous

```

Частые причины:

- новые Pod-ы не schedule-ятся;

- ImagePullBackOff;

- CrashLoopBackOff;

- readiness probe fail;

- startup слишком долгий;

- DB migration зависла;

- resource limits слишком низкие;

- `maxUnavailable: 0` + нет capacity для surge;

- PDB/Pod anti-affinity усложняет scheduling;

- application started, но `/ready` возвращает 503.

---

### Service есть, но трафик не идёт

```bash

kubectl get svc orders-api

kubectl describe svc orders-api

kubectl get endpointslice -l kubernetes.io/service-name=orders-api

kubectl get pods -l app.kubernetes.io/name=orders-api --show-labels

kubectl run curl --image=curlimages/curl:8.8.0 -it --rm --restart=Never -- sh

```

Из debug pod:

```bash

nslookup orders-api

curl -v http://orders-api

curl -v http://orders-api.default.svc.cluster.local

```

Проверить:

- Service selector совпадает с Pod labels;

- EndpointSlice не пустой;

- Pod Ready=True;

- `targetPort` совпадает с named/numeric container port;

- приложение слушает на `0.0.0.0`, а не только `127.0.0.1`;

- NetworkPolicy не блокирует;

- container действительно слушает порт;

- namespace верный.

---

### Ingress отдаёт 404/502/503

```bash

kubectl get ingress orders-api

kubectl describe ingress orders-api

kubectl get ingressclass

kubectl get svc -n ingress-nginx

kubectl get pods -n ingress-nginx

kubectl logs -n ingress-nginx deploy/ingress-nginx-controller

kubectl get svc orders-api

kubectl get endpointslice -l kubernetes.io/service-name=orders-api

```

Снаружи:

```bash

curl -vk https://orders.example.com/api/orders

curl -v -H 'Host: orders.example.com' http://<lb-ip>/api/orders

```

Интерпретация:

| Симптом                 | Вероятная зона                                      |
| ----------------------- | --------------------------------------------------- |
| DNS не резолвит         | public DNS / external-dns                           |
| Connection refused      | LB/controller Service/network                       |
| TLS handshake error     | TLS Secret/cert/controller                          |
| 404 от controller       | host/path rule не матчится                          |
| 502 Bad Gateway         | controller не может подключиться к backend endpoint |
| 503 Service Unavailable | нет ready endpoints или upstream unavailable        |
| 504 Gateway Timeout     | app/downstream latency, proxy timeout               |

---

## Deployment strategy patterns

### Basic rolling update

Подходит для большинства stateless Java API.

```yaml

replicas: 3

strategy:

  type: RollingUpdate

  rollingUpdate:

    maxSurge: 1

    maxUnavailable: 0

```

Плюсы:

- просто;

- native Kubernetes;

- есть rollback;

- хорошо работает с readiness.

Минусы:

- нет traffic splitting по процентам;

- rollback откатывает Pod template, но не DB migration;

- две версии могут работать одновременно, это надо учитывать.

---

### Blue-green

Две независимые версии: blue и green. Traffic переключается через Service selector или Ingress/Gateway routing.

```mermaid

flowchart LR

  A[Service] --> B{selector version}

  B -->|blue| C[Pods v1]

  B -->|green| D[Pods v2]

```

Плюсы:

- быстрый switch;

- быстрый rollback;

- можно прогреть green до переключения.

Минусы:

- двойная capacity;

- DB compatibility всё ещё проблема;

- switch может быть резким.

---

### Canary

Небольшая часть трафика идёт на новую версию.

Kubernetes Deployment сам по себе не умеет weighted canary. Обычно нужны:

- Ingress Controller canary annotations;

- service mesh;

- Gateway API traffic splitting;

- Argo Rollouts/Flagger;

- cloud LB/controller capabilities.

Senior-нюанс: canary без метрик бессмысленен. Нужны error rate, latency, saturation, business metrics и автоматический rollback policy.

---

## Production case

Симптом: после релиза `orders-api:1.8.0` пользователи начали получать intermittent `502 Bad Gateway` на `orders.example.com/api/orders`. `kubectl get deployment` показывал `3/3 READY`, rollout успешно завершился. Через 10 минут ошибка исчезла сама, но часть POST-запросов завершилась ошибкой.

Исходные manifests:

```yaml

spec:

  replicas: 3

  strategy:

    type: RollingUpdate

    rollingUpdate:

      maxSurge: 1

      maxUnavailable: 1

  template:

    spec:

      terminationGracePeriodSeconds: 10

      containers:

        - name: orders-api

          image: registry.example.com/orders-api:1.8.0

          readinessProbe:

            httpGet:

              path: /actuator/health

              port: 8080

```

Service:

```yaml

spec:

  selector:

    app: orders-api

  ports:

    - port: 80

      targetPort: 8080

```

Ingress:

```yaml

spec:

  rules:

    - host: orders.example.com

      http:

        paths:

          - path: /api/orders

            pathType: Prefix

            backend:

              service:

                name: orders-api

                port:

                  number: 80

```

Гипотезы:

- Ingress rule не матчится;

- Service endpoints пустые;

- readiness слишком рано стала OK;

- Pod terminating продолжал получать requests;

- приложение не делало graceful shutdown;

- Ingress upstream keepalive держал connection на terminating Pod;

- `maxUnavailable: 1` уменьшал capacity во время peak;

- Spring `/actuator/health` проверял только liveness, а не readiness.

Проверки:

```bash

kubectl rollout history deployment/orders-api

kubectl describe deployment orders-api

kubectl get pods -l app=orders-api -o wide

kubectl get endpointslice -l kubernetes.io/service-name=orders-api -o yaml

kubectl describe ingress orders-api

kubectl logs -n ingress-nginx deploy/ingress-nginx-controller | grep orders-api

kubectl logs deploy/orders-api --since=30m | grep -E 'SIGTERM|shutdown|started|ready'

```

Root cause:

1. Readiness probe смотрела на общий `/actuator/health`, который становился `UP` до прогрева connection pool и local cache.

2. При termination приложение сразу получало SIGTERM, но не было graceful shutdown. Некоторые in-flight requests обрывались.

3. `terminationGracePeriodSeconds: 10` был слишком маленьким.

4. `maxUnavailable: 1` во время peak снижал capacity на 1 Pod.

5. Ingress Controller некоторое время ещё имел upstream connections к terminating Pod-ам.

Фикс:

```yaml

strategy:

  type: RollingUpdate

  rollingUpdate:

    maxSurge: 1

    maxUnavailable: 0

minReadySeconds: 15

```

```yaml

terminationGracePeriodSeconds: 45

lifecycle:

  preStop:

    exec:

      command: ["/bin/sh", "-c", "sleep 10"]

readinessProbe:

  httpGet:

    path: /actuator/health/readiness

    port: http

livenessProbe:

  httpGet:

    path: /actuator/health/liveness

    port: http

startupProbe:

  httpGet:

    path: /actuator/health/liveness

    port: http

  failureThreshold: 30

  periodSeconds: 2

```

Spring Boot config:

```yaml

management:

  endpoint:

    health:

      probes:

        enabled: true

server:

  shutdown: graceful

spring:

  lifecycle:

    timeout-per-shutdown-phase: 30s

```

Ingress timeout/draining отдельно проверили в controller config. После этого rollout перестал давать 502 при обычной нагрузке.

Как предотвратили повтор:

- добавили synthetic check во время rollout;

- ввели SLO alert по 5xx на Ingress Controller;

- добавили dashboard: Deployment rollout + EndpointSlice count + Ingress 5xx + app readiness;

- запретили merge без readiness/liveness/startup probes;

- added load test на rolling update;

- добавили runbook rollback и DB migration compatibility checklist.

---

## Что упускают на Middle, но обязаны знать на Senior

1. Deployment не управляет traffic routing. Он управляет ReplicaSet/Pod lifecycle. Traffic появляется только через Service/EndpointSlice/Ingress и readiness.

2. Service выбирает Pod-ы через labels, а не через Deployment name. Название Service и Deployment может совпадать, но Kubernetes не связывает их по имени.

3. Ingress без controller-а не работает. Ingress object — это только desired routing config.

4. Ingress annotations controller-specific. То, что работает в ingress-nginx, может не работать в Traefik, HAProxy, AWS ALB Controller или Gateway API.

5. `containerPort`, `targetPort`, `Service port` и `Ingress backend port` — разные уровни. Большая часть 502/503 рождается из port mismatch.

6. `Ready=True` зависит от readinessProbe. Если readiness врёт, Service/Ingress будут слать трафик в неготовое приложение.

7. Rolling update не равен zero-downtime. Нужны probes, graceful shutdown, capacity headroom, PDB, maxSurge/maxUnavailable и app-level compatibility.

8. Rollback Deployment не откатывает database migration, external state, Kafka schema, cache format или feature flag. Backward-compatible releases важнее кнопки rollback.

9. EndpointSlice — современная модель endpoints. Legacy Endpoints может быть ограничен и устаревать в некоторых сценариях.

10. Gateway API — важный современный контекст. Senior должен знать Ingress как базу, но понимать ограничения и направление эволюции.

---

## Типичные ошибки и антипаттерны

### 1. Service selector не совпадает с Pod labels

Плохо:

```yaml

apiVersion: v1

kind: Service

metadata:

  name: orders-api

spec:

  selector:

    app: orders

```

Pod labels:

```yaml

labels:

  app: orders-api

```

Симптом:

```bash

kubectl get endpointslice -l kubernetes.io/service-name=orders-api

# no endpoints

```

Лучше: единые labels в Deployment template и Service selector.

---

### 2. Ingress backend указывает на targetPort вместо Service port

Service:

```yaml

ports:

  - name: http

    port: 80

    targetPort: 8080

```

Плохо:

```yaml

backend:

  service:

    name: orders-api

    port:

      number: 8080

```

Лучше:

```yaml

backend:

  service:

    name: orders-api

    port:

      name: http

```

Или:

```yaml

port:

  number: 80

```

---

### 3. Нет readinessProbe

Плохо:

```yaml

containers:

  - name: orders-api

    image: orders-api:1.0.0

```

Почему ломается: Pod может стать Ready слишком рано или считаться готовым без проверки app-level readiness.

Лучше:

```yaml

readinessProbe:

  httpGet:

    path: /actuator/health/readiness

    port: http

  periodSeconds: 5

  timeoutSeconds: 2

  failureThreshold: 3

```

---

### 4. Liveness probe проверяет downstream dependency

Плохо:

```yaml

livenessProbe:

  httpGet:

    path: /actuator/health

    port: http

```

Если `/health` включает DB/Redis/Kafka, временный outage downstream может вызвать restart storm.

Лучше:

```yaml

livenessProbe:

  httpGet:

    path: /actuator/health/liveness

    port: http

readinessProbe:

  httpGet:

    path: /actuator/health/readiness

    port: http

```

Liveness отвечает на вопрос: «процесс жив или завис безнадёжно?»

Readiness отвечает на вопрос: «можно ли сейчас слать трафик?»

---

### 5. `maxUnavailable: 1` при малом количестве replicas

```yaml

replicas: 2

strategy:

  rollingUpdate:

    maxSurge: 1

    maxUnavailable: 1

```

При `replicas: 2` это может резко снижать available capacity во время rollout.

Для critical API чаще лучше:

```yaml

replicas: 3

strategy:

  rollingUpdate:

    maxSurge: 1

    maxUnavailable: 0

```

---

### 6. Использовать `latest` tag

Плохо:

```yaml

image: registry.example.com/orders-api:latest

```

Почему ломается:

- непредсказуемость;

- rollback неясен;

- разные nodes могут иметь разные cached images;

- audit trail плохой;

- GitOps diff не показывает реальную версию.

Лучше:

```yaml

image: registry.example.com/orders-api:1.2.3

```

Ещё лучше для production:

```yaml

image: registry.example.com/orders-api@sha256:...

```

---

### 7. Делать один LoadBalancer Service на каждый backend

Плохо для многих HTTP API:

```yaml

kind: Service

spec:

  type: LoadBalancer

```

на каждый backend-сервис.

Почему плохо:

- дорого;

- много external entrypoints;

- сложнее TLS, WAF, auth, routing, DNS;

- хуже governance.

Чаще лучше:

```text

External LoadBalancer → Ingress Controller → ClusterIP Services

```

---

### 8. Считать Ingress portable между controller-ами

Плохо:

```yaml

annotations:

  nginx.ingress.kubernetes.io/rewrite-target: /

```

и ожидание, что это работает в любом controller-е.

Лучше:

- явно документировать controller;

- держать annotations в chart values;

- тестировать ingress behavior;

- для новых платформ рассмотреть Gateway API.

---

### 9. Rollback без DB compatibility

Плохо:

```bash

kubectl rollout undo deployment/orders-api

```

после destructive migration.

Почему ломается: старый app version может не работать с новой schema.

Лучше:

- expand-contract migrations;

- backward-compatible schema changes;

- feature flags;

- migration runbook;

- rollback tested with database state.

---

### 10. Приложение слушает только localhost

Внутри container app слушает `127.0.0.1:8080`, Service отправляет на Pod IP:8080.

Симптом:

- Pod Running;

- logs нормальные;

- Service endpoints есть;

- curl внутри container на localhost работает;

- curl через Service не работает.

Фикс: приложение должно слушать `0.0.0.0`.

Spring Boot обычно слушает на all interfaces по умолчанию, если не переопределён `server.address=127.0.0.1`.

---

## Практика руками

1. Создай Deployment `orders-api` с 3 replicas и nginx/httpbin image. Проверяемый результат: `kubectl get deploy,rs,pods` показывает Deployment, ReplicaSet и 3 Pod-а.

2. Измени image и посмотри rollout. Проверяемый результат: появился новый ReplicaSet, старый scale-down, новый scale-up.

3. Сделай `maxUnavailable: 0`, `maxSurge: 1`, затем задай слишком большой CPU request. Проверяемый результат: rollout застрянет из-за невозможности schedule нового Pod-а.

4. Создай Service с неправильным selector. Проверяемый результат: Service есть, но EndpointSlice пустой.

5. Исправь selector. Проверяемый результат: EndpointSlice содержит ready endpoints.

6. Сделай Service `port: 80`, `targetPort: 8080`, затем настрой Ingress неправильно на `8080`. Проверяемый результат: Ingress backend не работает. Исправь на Service port/name.

7. Настрой readinessProbe на неправильный path. Проверяемый результат: Pod Running, но Ready=False, Service endpoints пустые или not ready.

8. Подними minikube/kind ingress controller и создай Ingress с host. Проверяемый результат: `curl -H 'Host: ...'` доходит до backend.

9. Добавь TLS через self-signed Secret или cert-manager. Проверяемый результат: `curl -vk https://...` показывает certificate.

10. Сделай rolling update под нагрузкой через `hey`/`wrk` и проверь 5xx. Проверяемый результат: после настройки readiness + graceful shutdown 5xx во время rollout исчезают или резко снижаются.

---

## Senior answer (30-60 секунд на собесе)

Deployment, Service и Ingress — три разных уровня Kubernetes application delivery. Deployment управляет desired state и rollout stateless приложения через ReplicaSet и Pod template. Service даёт стабильный DNS/virtual IP и направляет трафик на ready Pod endpoints через selectors и EndpointSlices. Ingress описывает HTTP/HTTPS rules по host/path к backend Service, но требует отдельный Ingress Controller, который реально принимает внешний трафик и настраивает proxy.

В production я всегда проверяю связку: Deployment selector совпадает с Pod template labels, Service selector выбирает правильные Ready Pod-ы, Service port/targetPort не перепутаны, IngressClass соответствует controller-у, TLS Secret валиден, readiness/liveness/startup probes разделены, rollingUpdate настроен с capacity headroom, а приложение умеет graceful shutdown. Zero-downtime — это не только RollingUpdate, а совместная работа probes, Service endpoints, Ingress/LB draining, terminationGracePeriod, PDB и backward-compatible release strategy.

---

## Interview questions

1. Чем Deployment отличается от ReplicaSet?

2. Что именно создаётся при изменении `.spec.template` Deployment?

3. Почему Deployment selector должен совпадать с Pod template labels?

4. Что делают `maxSurge` и `maxUnavailable`?

5. Почему RollingUpdate не гарантирует zero-downtime сам по себе?

6. Чем Service `port` отличается от `targetPort`?

7. Как Service выбирает Pod-ы?

8. Почему Service может существовать, но не иметь endpoints?

9. Что такое EndpointSlice и зачем он нужен?

10. Чем ClusterIP отличается от NodePort и LoadBalancer?

11. Что такое headless Service?

12. Почему Ingress без Ingress Controller не работает?

13. Что делает `ingressClassName`?

14. Чем `Exact`, `Prefix`, `ImplementationSpecific` отличаются в Ingress path matching?

15. Где хранится TLS certificate для Ingress?

16. Почему annotations Ingress нельзя считать portable?

17. Как debug-ить 502 от Ingress?

18. Как debug-ить Service без endpoints?

19. Как сделать safe rollback Deployment?

20. Когда стоит смотреть в сторону Gateway API?

---

## 50 follow-up questions

1. Что происходит внутри control plane после `kubectl apply -f deployment.yaml`?

2. Почему Deployment управляет ReplicaSet, а не Pod-ами напрямую?

3. Что такое Pod template hash?

4. Почему изменение annotation в Pod template запускает rollout?

5. Почему изменение annotation только на Deployment metadata может не запускать rollout?

6. Что такое `observedGeneration`?

7. Как понять, что controller увидел новую spec?

8. Что означает `ProgressDeadlineExceeded`?

9. Что будет, если `maxSurge: 0` и `maxUnavailable: 0`?

10. Почему percentages в `maxSurge/maxUnavailable` могут округляться неожиданно?

11. Как `minReadySeconds` влияет на rollout?

12. Что хранит `revisionHistoryLimit`?

13. Когда `kubectl rollout undo` не спасает?

14. Почему immutable image tag лучше `latest`?

15. Что лучше: tag или digest?

16. Как связаны Deployment и HPA?

17. Как PDB влияет на node drain?

18. Почему PDB не защищает от OOMKilled?

19. Чем voluntary disruption отличается от involuntary disruption?

20. Как readiness влияет на EndpointSlice?

21. Когда Pod Running, но не endpoint Service-а?

22. Что будет, если Service selector слишком широкий?

23. Что будет, если два Deployment-а имеют labels, подходящие под один Service?

24. Как сделать Service без selector?

25. Когда нужен ExternalName?

26. Почему ExternalName не proxy?

27. Что такое `sessionAffinity` у Service?

28. Как работает named targetPort?

29. Что будет, если named targetPort отсутствует в Pod?

30. Чем kube-proxy iptables отличается от IPVS на уровне идеи?

31. Где в современных CNI появляется eBPF service routing?

32. Как проверить DNS Service-а внутри cluster?

33. Что такое `externalTrafficPolicy: Local`?

34. Когда важен source IP preservation?

35. Почему LoadBalancer Service может долго быть `pending`?

36. Что делает cloud-controller-manager для LoadBalancer?

37. Почему Ingress backend port — это Service port?

38. Как Ingress Controller узнаёт об изменении Ingress?

39. Почему один cluster может иметь несколько Ingress Controller-ов?

40. Как default IngressClass может создать неожиданный routing?

41. Почему `ImplementationSpecific` pathType опасен?

42. Как rewrite-target может сломать backend routes?

43. Что такое default backend у Ingress Controller?

44. Почему 404 может приходить от Ingress Controller, а не от приложения?

45. Почему 502 и 503 имеют разные root cause зоны?

46. Как cert-manager связан с Ingress TLS?

47. Почему TLS Secret должен быть в том же namespace, что и Ingress?

48. Что такое Gateway API и чем он отличается от Ingress?

49. Как спроектировать zero-downtime rollout для Spring Boot API?

50. Как объяснить полный путь request-а от browser до Java controller method?

---

## Шпаргалка на 30 секунд

- `Deployment` управляет ReplicaSet/Pod lifecycle и rollout.

- `Service` даёт стабильный DNS/IP и выбирает ready Pod endpoints через labels/selectors.

- `Ingress` задаёт HTTP/HTTPS host/path rules к Service, но требует Ingress Controller.

- Service `port` — порт Service; `targetPort` — порт Pod/container; Ingress backend указывает на Service port.

- Service без endpoints почти всегда означает selector mismatch, Pod not Ready или wrong namespace.

- RollingUpdate не равен zero-downtime: нужны readiness, graceful shutdown, maxSurge/maxUnavailable, PDB, capacity headroom и app compatibility.

- Ingress annotations controller-specific; для complex routing в новых платформах смотри Gateway API.

---

## Что почитать дальше

1. [Kubernetes Docs — Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) — официальный reference по Deployment, ReplicaSet, rollout strategy, conditions и rollback.

2. [Kubernetes Docs — Services](https://kubernetes.io/docs/concepts/services-networking/service/) — official concepts по Service types, selectors, ports, EndpointSlice и networking abstraction.

3. [Kubernetes Docs — Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/) — official concepts по Ingress rules, host/path routing, TLS и limitations.

4. [Kubernetes Docs — Ingress Controllers](https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/) — почему Ingress требует controller и какие controller-ы существуют.

5. [Kubernetes Docs — Update a Deployment Without Downtime](https://kubernetes.io/docs/tasks/run-application/update-deployment-rolling/) — практическая rolling update модель.

6. [Kubernetes Docs — kubectl rollout](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_rollout/) — команды `status`, `history`, `undo`, `restart`, `pause`, `resume`.

7. [Kubernetes Docs — Connecting Applications with Services](https://kubernetes.io/docs/tutorials/services/connect-applications-service/) — hands-on Service discovery и networking.

8. [Kubernetes Docs — PodDisruptionBudget](https://kubernetes.io/docs/tasks/run-application/configure-pdb/) — как защититься от voluntary disruptions.

9. [Kubernetes Gateway API Docs](https://gateway-api.sigs.k8s.io/) — современная альтернатива/эволюция Ingress для typed routing resources.

10. [Spring Boot Docs — Kubernetes probes](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html#actuator.endpoints.kubernetes-probes) — readiness/liveness integration для Spring Boot Actuator.

11. YouTube-направление: `TechWorld with Nana Kubernetes Deployment Service Ingress` — визуально закрепить базовую механику.

12. YouTube-направление: `DevOps Toolkit Gateway API Kubernetes` — для современного Gateway API контекста.

---

## Недостающие смежные темы

- [[11_Docker_Kubernetes_DevOps/Kubernetes Debugging|Kubernetes Debugging]] — практический playbook по Pod/Service/Ingress failures.

- [[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]] — readiness/liveness/startup probes критичны для Service endpoints и rollout.

- [[11_Docker_Kubernetes_DevOps/Kubernetes ConfigMap Secret|Kubernetes ConfigMap Secret]] — изменение ConfigMap/Secret не делает rollout без checksum annotation/restart.

- [[11_Docker_Kubernetes_DevOps/Helm Basics|Helm Basics]] — templates, values, checksum annotations, rollback и release history.

- [[11_Docker_Kubernetes_DevOps/Docker Production Images|Docker Production Images]] — image tags/digests, non-root, health endpoints и startup behavior.

- [[11_Docker_Kubernetes_DevOps/CI CD for Java|CI CD for Java]] — deployment pipeline, rollout gates, smoke tests, artifact promotion.

- Kubernetes Resource Requests Limits — rollout может застрять из-за scheduling capacity; JVM может падать от limits.

- [[12_Observability_Production/Observability Master Map|Observability Master Map]] — нужны metrics/logs/traces по rollout, endpoints, Ingress 5xx и latency.

- Spring Boot Actuator — readiness/liveness endpoints и graceful shutdown.

- Gateway API — modern replacement direction для Ingress в сложных platform scenarios.
