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

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes ConfigMap Secret|Kubernetes ConfigMap Secret]]"

  - "[[11_Docker_Kubernetes_DevOps/Helm Basics|Helm Basics]]"

  - "[[11_Docker_Kubernetes_DevOps/Docker Production Images|Docker Production Images]]"

  - "[[11_Docker_Kubernetes_DevOps/CI CD for Java|CI CD for Java]]"

  - "[[12_Observability_Production/Observability Master Map|Observability Master Map]]"

  - "Spring Boot Actuator"

  - "[[06_Spring_Enterprise/Spring Boot Autoconfiguration|Spring Boot Autoconfiguration]]"

  - "Kubernetes Networking"

  - "Kubernetes Resource Requests Limits"

---

# Kubernetes Debugging

## TL;DR

Kubernetes debugging — это системный разбор, почему desired state не совпадает с реальным поведением: Pod не стартует, container падает, Service не маршрутизирует, rollout завис, приложение не ready, DNS не резолвит, Secret не применился, лимиты убивают JVM, probe рестартит сервис или NetworkPolicy режет трафик.

На Senior-уровне важно не просто знать `kubectl logs` и `kubectl describe`, а уметь идти по слоям: `Deployment → ReplicaSet → Pod → Container → Events → Logs → Probes → Resources → Config/Secret → Service/Endpoints → DNS → NetworkPolicy → Node → Ingress → Observability`.

Production-правило: Kubernetes debug начинается с симптома и blast radius, а не с хаотичного `kubectl delete pod`. Сначала нужно понять, что сломалось, где сломалось, сколько пользователей затронуто, есть ли recent change, какой owner, какие SLO горят и можно ли безопасно rollback-нуть.

---

## Mental model

Представь аэропорт.

`Deployment` — это план авиакомпании: сколько самолётов должно быть в рейсе, какой версии, как обновлять парк.

`ReplicaSet` — диспетчер конкретной партии самолётов одной версии.

`Pod` — конкретный самолёт.

`Container` — двигатель и экипаж внутри самолёта.

`Service` — стойка регистрации и маршрут к нужным самолётам.

`Ingress` — вход в аэропорт снаружи.

`Node` — взлётная полоса.

`Scheduler` — диспетчер, который решает, на какую полосу поставить самолёт.

`kubelet` — техник на полосе, который запускает самолёт, проверяет состояние и докладывает в центральную систему.

`Events` — журнал диспетчерских сообщений.

`Logs` — записи экипажа внутри самолёта.

`Probes` — проверки: может ли самолёт принимать пассажиров, жив ли двигатель, закончен ли прогрев.

Где метафора ломается как реальный Kubernetes:

- `Pod` — ephemeral object; его можно пересоздать, и это нормально;

- `restart` container внутри Pod не равен пересозданию Pod;

- `Ready=False` не всегда значит container упал;

- `Running` не значит приложение работает;

- `Service` не выбирает Pod-ы напрямую по имени, он выбирает их через labels/selectors и endpoints;

- `CrashLoopBackOff` — это не причина, а состояние backoff после повторных падений;

- `OOMKilled` может быть вызван не только «мало памяти», но и неправильной JVM container memory config;

- `kubectl delete pod` может временно снять симптом, но скрыть root cause.

> [!warning] Senior-формулировка

> Kubernetes debugging — это не набор команд. Это причинно-следственный анализ control plane, workload state, runtime behavior, networking, resources, configuration и application-level telemetry.

---

## Как это работает внутри

Kubernetes постоянно пытается привести фактическое состояние к желаемому. Ты создаёшь `Deployment`, контроллер создаёт `ReplicaSet`, `ReplicaSet` создаёт `Pod`, scheduler назначает Pod на Node, kubelet запускает container runtime, container runtime тянет image и запускает process.

```mermaid

flowchart TD

  A[Developer or CI CD applies manifest] --> B[Kubernetes API Server]

  B --> C[Deployment object]

  C --> D[Deployment Controller]

  D --> E[ReplicaSet]

  E --> F[Pod object]

  F --> G[Scheduler assigns Node]

  G --> H[Kubelet on Node]

  H --> I[Container Runtime]

  I --> J[Pull image]

  J --> K[Start container process]

  K --> L[Run probes]

  L --> M[Pod Ready or NotReady]

  M --> N[Service endpoints updated]

  N --> O[Traffic can flow]

```

Если что-то ломается, оно обычно ломается на одном из этих этапов:

| Слой                | Что может сломаться                                        | Где смотреть                                                  |
| ------------------- | ---------------------------------------------------------- | ------------------------------------------------------------- |
| Manifest            | invalid field, wrong selector, wrong image, wrong port     | `kubectl apply --dry-run`, `kubectl diff`, `kubectl describe` |
| Scheduling          | insufficient CPU/memory, taints, affinity, PVC binding     | `kubectl describe pod`, events, scheduler messages            |
| Image pull          | wrong image, missing tag, registry auth, rate limit        | `kubectl describe pod`, `ImagePullBackOff`, imagePullSecrets  |
| Container start     | bad command, missing file, permission denied, config error | `kubectl logs`, `kubectl logs --previous`, termination reason |
| Application startup | Spring context fails, DB unavailable, migration fails      | app logs, Actuator, startup metrics                           |
| Probes              | readiness/liveness/startup misconfigured                   | events, kubelet probe failure messages                        |
| Resources           | OOMKilled, CPU throttling, eviction                        | `describe pod`, metrics, cgroup/node metrics                  |
| Networking          | Service selector, endpoints, DNS, NetworkPolicy, Ingress   | endpoints, curl debug pod, CoreDNS logs                       |
| Rollout             | new ReplicaSet not progressing, old pods stuck             | `kubectl rollout status`, Deployment conditions               |
| Node                | DiskPressure, MemoryPressure, NotReady                     | `kubectl describe node`, node conditions                      |

> [!note] Версия и scope

> Заметка ориентирована на Kubernetes 1.29+ / 1.30+ / 1.31+ и практики 2026 года. Базовые команды debugging стабильны давно, но `kubectl debug`, ephemeral containers, distroless images, policy engines, GitOps и observability стали намного важнее на Senior/Lead уровне.

---

## Debugging flow

Правильный flow — идти сверху вниз и не прыгать хаотично.

```mermaid

flowchart TD

  A[Symptom] --> B[Define blast radius]

  B --> C[Check recent changes]

  C --> D[Check Deployment rollout]

  D --> E[Check ReplicaSet and Pods]

  E --> F[Check Pod events]

  F --> G[Check container logs]

  G --> H[Check probes]

  H --> I[Check config and secrets]

  I --> J[Check resources]

  J --> K[Check service endpoints]

  K --> L[Check DNS/network policy/ingress]

  L --> M[Check node health]

  M --> N[Mitigate]

  N --> O[Find root cause]

  O --> P[Prevent recurrence]

```

Минимальный production-порядок:

```bash

kubectl get deploy,rs,pod,svc,endpoints -n prod -l app=orders-api

kubectl rollout status deployment/orders-api -n prod

kubectl describe deployment/orders-api -n prod

kubectl describe pod -n prod -l app=orders-api

kubectl logs -n prod -l app=orders-api --tail=200 --timestamps

kubectl logs -n prod -l app=orders-api --previous --tail=200 --timestamps

kubectl get events -n prod --sort-by=.lastTimestamp

```

> [!tip] Interview phrase

> I start with the object hierarchy and symptoms: Deployment conditions, ReplicaSet, Pod phase, container state, events, logs, probes, resources and service endpoints. Only after that I go deeper into node, DNS, NetworkPolicy or application internals.

---

## Быстрая диагностика по симптомам

| Симптом                     | Вероятная зона                            | Первые команды                                   |
| --------------------------- | ----------------------------------------- | ------------------------------------------------ |
| Pod `Pending`               | scheduler, resources, affinity, PVC       | `kubectl describe pod`, `kubectl get events`     |
| Pod `ContainerCreating`     | image pull, volume mount, CNI             | `kubectl describe pod`, node events              |
| `ImagePullBackOff`          | image, registry, credentials              | `kubectl describe pod`, check `imagePullSecrets` |
| `CrashLoopBackOff`          | app crash, bad config, probe, dependency  | `kubectl logs --previous`, `describe pod`        |
| `Running` but `Ready=False` | readiness probe, app not ready            | `describe pod`, probe logs, app health endpoint  |
| `OOMKilled`                 | memory limit, JVM heap, native memory     | `describe pod`, metrics, JVM flags               |
| `Evicted`                   | node pressure, QoS, ephemeral storage     | `describe pod`, `describe node`                  |
| Service no response         | selector/endpoints/port/NetworkPolicy     | `get svc`, `get endpoints`, debug curl pod       |
| Ingress 404/502/503         | ingress rules, backend service, endpoints | ingress controller logs, service endpoints       |
| DNS fails                   | CoreDNS, namespace, service name          | `nslookup`, `dig`, CoreDNS logs                  |
| Rollout stuck               | readiness, maxUnavailable, image, quota   | `rollout status`, Deployment conditions          |
| New config not applied      | env vs volume, checksum, restart          | compare Pod age, Secret/ConfigMap version        |

---

## Core commands

### 1. Посмотреть состояние workload-ов

```bash

kubectl get deploy,rs,pod,svc,endpoints -n prod -l app=orders-api

kubectl get pods -n prod -o wide

kubectl get pods -n prod --sort-by=.metadata.creationTimestamp

```

`-o wide` важен, потому что показывает Node, Pod IP и иногда помогает быстро увидеть, что все плохие Pod-ы сидят на одной Node.

---

### 2. Посмотреть rollout

```bash

kubectl rollout status deployment/orders-api -n prod --timeout=5m

kubectl rollout history deployment/orders-api -n prod

kubectl describe deployment/orders-api -n prod

```

Rollback:

```bash

kubectl rollout undo deployment/orders-api -n prod

kubectl rollout status deployment/orders-api -n prod --timeout=5m

```

> [!warning] Rollback не всегда откатывает всё

> `kubectl rollout undo` откатывает Pod template Deployment. Он не обязательно откатит внешние secrets, database migrations, cloud resources, Kafka schema, feature flags или поведение downstream-сервисов.

---

### 3. Посмотреть Pod details

```bash

kubectl describe pod orders-api-abc123 -n prod

```

В `describe pod` смотри:

- `Events`;

- `State` / `Last State`;

- `Reason`;

- `Exit Code`;

- `Restart Count`;

- `Ready`;

- `Conditions`;

- mounted volumes;

- env refs;

- node name;

- QoS class;

- resource requests/limits;

- probe configuration.

---

### 4. Посмотреть logs

```bash

kubectl logs orders-api-abc123 -n prod --tail=200 --timestamps

kubectl logs orders-api-abc123 -n prod --previous --tail=200 --timestamps

kubectl logs deployment/orders-api -n prod --tail=200 --timestamps

kubectl logs -n prod -l app=orders-api --all-containers=true --tail=200 --timestamps

```

`--previous` критически важен при `CrashLoopBackOff`, потому что текущий container может уже перезапуститься, а причина падения была в предыдущем instance.

---

### 5. Events

```bash

kubectl get events -n prod --sort-by=.lastTimestamp

kubectl get events -n prod --field-selector involvedObject.name=orders-api-abc123 --sort-by=.lastTimestamp

```

Events отвечают на вопросы:

- scheduler смог назначить Pod?

- image pull прошёл?

- volume смонтировался?

- probe failed?

- container killed?

- node eviction?

> [!danger] Events не вечные

> Kubernetes Events имеют ограниченное время жизни. Если инцидент был ночью, к утру часть событий может исчезнуть. Для production нужны centralized events/logs/metrics.

---

## Pod phases and container states

Важно различать `Pod phase` и `container state`.

| Уровень          | Примеры                                                      | Что значит                        |
| ---------------- | ------------------------------------------------------------ | --------------------------------- |
| Pod phase        | `Pending`, `Running`, `Succeeded`, `Failed`, `Unknown`       | Общее состояние Pod               |
| Container state  | `Waiting`, `Running`, `Terminated`                           | Состояние конкретного container   |
| Container reason | `CrashLoopBackOff`, `ImagePullBackOff`, `OOMKilled`, `Error` | Более полезная причина            |
| Pod condition    | `Ready`, `ContainersReady`, `PodScheduled`                   | Готовность к traffic и scheduling |

Пример jsonpath:

```bash

kubectl get pod orders-api-abc123 -n prod \

  -o jsonpath='{.status.phase}{"\n"}{.status.containerStatuses[*].state}{"\n"}{.status.containerStatuses[*].lastState}{"\n"}'

```

---

## Pending

`Pending` значит Pod object существует, но ещё не запущен на Node или не все container-ы готовы к старту.

Частые причины:

- недостаточно CPU/memory по requests;

- `nodeSelector` не совпадает;

- `nodeAffinity` слишком узкий;

- taints без tolerations;

- PVC не bound;

- quota/limitrange конфликт;

- scheduler не может найти подходящую Node.

Команды:

```bash

kubectl describe pod orders-api-abc123 -n prod

kubectl get nodes

kubectl describe nodes | grep -A5 -B5 "Allocated resources"

kubectl get quota -n prod

kubectl get limitrange -n prod

kubectl get pvc -n prod

```

Типичный event:

```text

0/6 nodes are available: 3 Insufficient memory, 2 node(s) had untolerated taint, 1 node(s) didn't match Pod's node affinity.

```

Senior-вывод: `Pending` почти всегда разбирается через scheduler events, requests, constraints и storage binding, а не через application logs. У Pod ещё может не быть container logs.

---

## ImagePullBackOff / ErrImagePull

`ErrImagePull` — попытка pull image не удалась. `ImagePullBackOff` — kubelet делает backoff перед следующей попыткой.

Причины:

- неправильное имя image;

- неправильный tag;

- image не существует;

- private registry без `imagePullSecrets`;

- registry rate limit;

- registry недоступен с Node;

- TLS/certificate issue;

- image policy запрещает pull.

Команды:

```bash

kubectl describe pod orders-api-abc123 -n prod

kubectl get secret -n prod

kubectl get serviceaccount orders-api -n prod -o yaml

kubectl get pod orders-api-abc123 -n prod -o jsonpath='{.spec.containers[*].image}{"\n"}'

```

Проверить imagePullSecrets:

```yaml

apiVersion: v1

kind: ServiceAccount

metadata:

  name: orders-api

imagePullSecrets:

  - name: registry-credentials

```

> [!tip] Production-правило

> Для production лучше использовать immutable image digest, а не плавающий tag. Debug становится проще: ты точно знаешь, какой artifact запущен.

---

## CrashLoopBackOff

`CrashLoopBackOff` — это не root cause. Это означает, что container repeatedly crashes, а kubelet увеличивает delay между restart attempts.

```mermaid

flowchart TD

  A[Container starts] --> B{Process exits?}

  B -->|No| C[Running]

  B -->|Yes| D[Container terminated]

  D --> E[Kubelet restarts according to restartPolicy]

  E --> F[Crash again]

  F --> G[Backoff delay]

  G --> A

```

Первые команды:

```bash

kubectl describe pod orders-api-abc123 -n prod

kubectl logs orders-api-abc123 -n prod --previous --tail=300 --timestamps

kubectl logs orders-api-abc123 -n prod --tail=300 --timestamps

```

Что смотреть:

- `Last State: Terminated`;

- `Reason`;

- `Exit Code`;

- `Started` / `Finished`;

- `Restart Count`;

- последние строки previous logs;

- events probe failures;

- config/secret refs;

- resource limits.

| Exit code | Частый смысл                                                    | Что проверять                                           |
| --------- | --------------------------------------------------------------- | ------------------------------------------------------- |
| `0`       | process завершился успешно, но Pod ожидает long-running process | command/args, wrong entrypoint                          |
| `1`       | generic application error                                       | logs, config, dependency startup                        |
| `126`     | command found but cannot execute                                | permissions, executable bit                             |
| `127`     | command not found                                               | image, PATH, command/args                               |
| `137`     | SIGKILL, часто OOMKilled                                        | memory limit, node pressure, JVM                        |
| `143`     | SIGTERM                                                         | graceful shutdown, rollout, probe killing after timeout |

Spring Boot common causes:

- missing env var;

- wrong datasource URL;

- DB unavailable;

- Flyway/Liquibase migration failure;

- port already used inside container;

- invalid config property;

- bean creation exception;

- incompatible library/classpath;

- app exits after running `CommandLineRunner` unexpectedly.

---

## Running but NotReady

`Running` значит container process жив. `Ready=False` значит Pod не должен получать traffic через Service.

Команды:

```bash

kubectl get pod orders-api-abc123 -n prod

kubectl describe pod orders-api-abc123 -n prod

kubectl get endpoints orders-api -n prod -o yaml

kubectl logs orders-api-abc123 -n prod --tail=200 --timestamps

```

Частые причины:

- readiness endpoint возвращает non-2xx;

- readiness probe смотрит не на тот path/port;

- startup слишком долгий;

- приложение живо, но зависимость DB/Kafka/Redis недоступна;

- Spring Actuator health включает слишком строгие dependencies;

- network policy режет probe path;

- TLS/HTTP mismatch.

> [!warning] Senior point

> Readiness должна отвечать на вопрос “можно ли сейчас отправлять traffic?”, а liveness — “нужно ли рестартить container?”. Если liveness проверяет downstream DB, можно получить restart storm из-за временной проблемы базы.

---

## OOMKilled

`OOMKilled` означает, что container был killed из-за memory limit или node memory pressure.

Команды:

```bash

kubectl describe pod orders-api-abc123 -n prod

kubectl top pod orders-api-abc123 -n prod --containers

kubectl top node

kubectl get pod orders-api-abc123 -n prod -o jsonpath='{.status.containerStatuses[*].lastState.terminated.reason}{"\n"}'

```

Что проверять в Java backend:

- `resources.requests.memory` и `resources.limits.memory`;

- JVM heap sizing;

- `-XX:MaxRAMPercentage`;

- metaspace;

- direct buffers;

- thread stacks;

- Netty/native memory;

- too many threads;

- large batch processing;

- memory leak;

- log buffering;

- container memory vs JVM heap.

Пример ресурса:

```yaml

resources:

  requests:

    memory: "512Mi"

    cpu: "250m"

  limits:

    memory: "1Gi"

    cpu: "1000m"

```

Senior-формула для Java:

```text

container_memory > heap + metaspace + direct_memory + thread_stacks + code_cache + native_overhead + safety_margin

```

> [!danger] Главная ошибка

> Ставить `-Xmx` почти равным container memory limit. JVM использует не только heap. При `Xmx=1g` и `limit=1Gi` OOMKilled почти гарантирован под нагрузкой.

---

## CPU throttling

CPU limit не убивает container напрямую, но может сильно увеличить latency. Для Java backend это часто выглядит как:

- p95/p99 latency вырос;

- readiness probe timeout;

- GC стал дольше;

- thread pool забился;

- app “зависает”, но не падает.

Команды:

```bash

kubectl top pod -n prod

kubectl top pod orders-api-abc123 -n prod --containers

kubectl describe pod orders-api-abc123 -n prod | grep -A5 -B5 Limits

```

Через Prometheus обычно смотрят:

```promql

rate(container_cpu_cfs_throttled_seconds_total{pod=~"orders-api.*"}[5m])



rate(container_cpu_usage_seconds_total{pod=~"orders-api.*"}[5m])

```

Senior-вывод: для latency-sensitive Java services CPU limits могут вредить. Часто лучше ставить requests адекватно и очень осторожно подходить к limits, в зависимости от платформенного стандарта.

---

## Probes debugging

Probes часто выглядят как infrastructure-проблема, но на самом деле ломают application lifecycle.

```yaml

startupProbe:

  httpGet:

    path: /actuator/health/liveness

    port: 8080

  failureThreshold: 30

  periodSeconds: 2



readinessProbe:

  httpGet:

    path: /actuator/health/readiness

    port: 8080

  initialDelaySeconds: 5

  periodSeconds: 5

  timeoutSeconds: 2



livenessProbe:

  httpGet:

    path: /actuator/health/liveness

    port: 8080

  initialDelaySeconds: 30

  periodSeconds: 10

  timeoutSeconds: 2

```

Что проверять:

```bash

kubectl describe pod orders-api-abc123 -n prod | grep -A20 -B5 "Liveness\|Readiness\|Startup"

kubectl logs orders-api-abc123 -n prod --tail=200 --timestamps

kubectl exec orders-api-abc123 -n prod -- wget -qO- localhost:8080/actuator/health/readiness

```

Типовые ошибки:

- liveness и readiness смотрят на один тяжёлый endpoint;

- liveness зависит от DB/Kafka/Redis;

- нет startupProbe у медленного Spring Boot приложения;

- `timeoutSeconds` слишком маленький;

- probe path не совпадает с `management.endpoints.web.base-path`;

- probe использует wrong port;

- Actuator probes не включены;

- security закрыла health endpoint.

> [!tip] Java/Spring правило

> Для Spring Boot в Kubernetes обычно лучше разделять liveness/readiness через Actuator health groups и не заставлять liveness зависеть от внешних систем.

---

## ConfigMap and Secret debugging

Проблемы с config/secret часто проявляются как CrashLoopBackOff, NotReady или “почему после update ничего не изменилось”.

Команды:

```bash

kubectl get configmap orders-config -n prod -o yaml

kubectl get secret orders-db-secret -n prod -o yaml

kubectl describe pod orders-api-abc123 -n prod

kubectl exec orders-api-abc123 -n prod -- printenv | sort

kubectl exec orders-api-abc123 -n prod -- ls -la /config

kubectl exec orders-api-abc123 -n prod -- cat /config/application.yaml

```

Что проверять:

- correct namespace;

- correct object name;

- correct key;

- optional vs required;

- env var naming;

- volume mount path;

- `subPath`;

- Pod age vs ConfigMap/Secret update time;

- checksum annotation;

- app reload behavior.

> [!warning] Senior point

> Update Secret/ConfigMap не обновляет env в running container и не делает rollout Deployment. Если приложение читает config на startup, нужен restart/rollout или reload mechanism.

---

## Service debugging

Service не работает — это не всегда сеть. Часто это labels/selectors/ports/endpoints.

```mermaid

flowchart LR

  A[Client] --> B[Service]

  B --> C[Selector]

  C --> D[EndpointSlice]

  D --> E[Ready Pods]

  E --> F[Container port]

```

Команды:

```bash

kubectl get svc orders-api -n prod -o yaml

kubectl get endpoints orders-api -n prod -o yaml

kubectl get endpointslice -n prod -l kubernetes.io/service-name=orders-api

kubectl get pods -n prod --show-labels

kubectl describe svc orders-api -n prod

```

Что проверять:

- Service selector совпадает с Pod labels;

- есть endpoints;

- endpoints указывают на Ready Pod-ы;

- `port` и `targetPort` правильные;

- container реально слушает этот port;

- app binds to `0.0.0.0`, а не только `localhost`;

- NetworkPolicy не блокирует traffic;

- namespace правильный.

Пример частой ошибки:

```yaml

# Service ищет app: order-api

selector:

  app: order-api



# Pod имеет app: orders-api

labels:

  app: orders-api

```

Результат: Service существует, DNS резолвится, но endpoints пустые.

---

## DNS debugging

В Kubernetes Service DNS обычно выглядит так:

```text

orders-api.prod.svc.cluster.local

orders-api.prod.svc

orders-api

```

Команды через debug pod:

```bash

kubectl run netshoot -n prod --rm -it --image=nicolaka/netshoot -- bash

nslookup orders-api.prod.svc.cluster.local

dig orders-api.prod.svc.cluster.local

curl -v http://orders-api.prod.svc.cluster.local:8080/actuator/health

```

Проверить CoreDNS:

```bash

kubectl get pods -n kube-system -l k8s-app=kube-dns

kubectl logs -n kube-system -l k8s-app=kube-dns --tail=200

kubectl get configmap coredns -n kube-system -o yaml

```

Частые причины:

- неправильный namespace;

- Service не существует;

- DNS policy изменён;

- CoreDNS overloaded;

- NetworkPolicy режет DNS к `kube-system`;

- Node local DNS cache issue;

- search domains приводят к неожиданным lookup-ам.

---

## NetworkPolicy debugging

Если Pod резолвит DNS, Service endpoints есть, но request timeout — проверь NetworkPolicy.

```bash

kubectl get networkpolicy -n prod

kubectl describe networkpolicy -n prod

kubectl run netshoot -n prod --rm -it --image=nicolaka/netshoot -- bash

curl -v --connect-timeout 3 http://orders-api.prod.svc:8080/actuator/health

```

Что помнить:

- NetworkPolicy работает только если CNI plugin её поддерживает;

- default behavior без policy обычно allow;

- как только Pod выбран ingress/egress policy, начинает действовать ограничение;

- DNS egress надо разрешать отдельно, если egress закрыт;

- labels namespace и pod должны совпадать.

Типичный DNS allow:

```yaml

apiVersion: networking.k8s.io/v1

kind: NetworkPolicy

metadata:

  name: allow-dns

spec:

  podSelector: {}

  policyTypes:

    - Egress

  egress:

    - to:

        - namespaceSelector:

            matchLabels:

              kubernetes.io/metadata.name: kube-system

      ports:

        - protocol: UDP

          port: 53

        - protocol: TCP

          port: 53

```

---

## Ingress debugging

Ingress-проблемы часто делятся на три группы:

1. request не доходит до ingress controller;

2. ingress controller не находит backend;

3. backend есть, но Pod/Service не отвечает.

Команды:

```bash

kubectl get ingress -n prod

kubectl describe ingress orders-api -n prod

kubectl get svc -n ingress-nginx

kubectl logs -n ingress-nginx -l app.kubernetes.io/name=ingress-nginx --tail=200

kubectl get endpoints orders-api -n prod

```

Что проверять:

- host/path rule;

- ingress class;

- TLS secret;

- backend service name/port;

- Service endpoints;

- readiness Pod-ов;

- controller logs;

- external LoadBalancer status;

- DNS outside cluster;

- path rewrite annotations.

| HTTP code | Частый смысл                            |
| --------- | --------------------------------------- |
| 404       | ingress rule не совпал, wrong host/path |
| 502       | backend connection failed/reset         |
| 503       | no healthy upstream/endpoints           |
| 504       | upstream timeout                        |

---

## `kubectl exec` vs `kubectl debug`

`kubectl exec` работает, если container запущен и внутри image есть нужные tools.

```bash

kubectl exec -n prod -it orders-api-abc123 -- sh

kubectl exec -n prod orders-api-abc123 -- curl -v localhost:8080/actuator/health

```

Но production images часто distroless/slim и не содержат `sh`, `curl`, `ps`, `netstat`.

Для этого есть `kubectl debug` и ephemeral containers.

```bash

kubectl debug -n prod -it orders-api-abc123 --image=nicolaka/netshoot --target=orders-api

```

Создать debug copy Pod:

```bash

kubectl debug -n prod orders-api-abc123 -it --copy-to=orders-api-debug --image=nicolaka/netshoot --share-processes

```

Node debug:

```bash

kubectl debug node/worker-1 -it --image=nicolaka/netshoot

```

| Инструмент        | Когда использовать                   | Ограничения                                |
| ----------------- | ------------------------------------ | ------------------------------------------ |
| `logs`            | приложение пишет stdout/stderr       | нет shell, нет live process view           |
| `exec`            | container running и есть shell/tools | не работает при crash, distroless неудобен |
| `debug` ephemeral | нужен toolbox рядом с Pod            | RBAC/policy, не все namespaces разрешают   |
| debug copy        | нужно изменить command/image         | это уже не тот же Pod 1:1                  |
| node debug        | подозрение на node/CNI/runtime       | высокий риск, нужен сильный доступ         |

> [!danger] Security

> Ephemeral containers и node debug — мощные инструменты. В production они должны быть ограничены RBAC, audit и admission policy. Иначе это способ обойти hardening workload-а.

---

## Distroless image debugging

Production Java images часто делают на distroless или slim base. Это правильно для security, но усложняет debugging.

Проблема:

```bash

kubectl exec -it orders-api-abc123 -n prod -- sh

# error: executable file not found in $PATH

```

Варианты:

1. смотреть logs/metrics/traces;

2. использовать `kubectl debug` ephemeral container;

3. иметь debug image того же приложения только для non-prod;

4. включить Actuator endpoints безопасно;

5. использовать JVM diagnostic endpoints/tools заранее;

6. делать heap/thread dump через поддерживаемый механизм.

> [!tip] Production rule

> Не надо класть `curl`, `bash`, `jcmd` и package manager в production image только ради удобства. Лучше иметь observability, runbooks и контролируемый debug workflow.

---

## Node debugging

Node-level debug нужен, если проблема не объясняется Pod-ом:

- все Pod-ы на одной Node ломаются;

- Node `NotReady`;

- `DiskPressure`, `MemoryPressure`, `PIDPressure`;

- CNI issue;

- image pull работает на одних Node и не работает на других;

- DNS/time/network issue только на части Node;

- kubelet/container runtime error.

Команды:

```bash

kubectl get nodes -o wide

kubectl describe node worker-1

kubectl get pods -A -o wide --field-selector spec.nodeName=worker-1

kubectl top node

kubectl top pod -A --field-selector spec.nodeName=worker-1

```

Node conditions:

| Condition                 | Что значит                            |
| ------------------------- | ------------------------------------- |
| `Ready=False`             | kubelet/node недоступна или unhealthy |
| `MemoryPressure=True`     | memory на node недостаточно           |
| `DiskPressure=True`       | проблемы с disk/imagefs/containerfs   |
| `PIDPressure=True`        | слишком много processes               |
| `NetworkUnavailable=True` | network plugin не готов               |

Senior-правило: если failures correlate by Node, думай про node/CNI/runtime/disk/DNS/time, а не только про application.

---

## Rollout debugging

Deployment rollout может зависнуть, даже если часть Pod-ов работает.

Команды:

```bash

kubectl rollout status deployment/orders-api -n prod --timeout=5m

kubectl describe deployment/orders-api -n prod

kubectl get rs -n prod -l app=orders-api

kubectl get pods -n prod -l app=orders-api --sort-by=.metadata.creationTimestamp

```

Что проверять:

- `Progressing` condition;

- `Available` condition;

- `ProgressDeadlineExceeded`;

- new ReplicaSet desired/current/ready;

- readiness failures;

- `maxUnavailable` / `maxSurge`;

- quota;

- PodDisruptionBudget;

- old ReplicaSet still serving traffic;

- canary/feature flag state.

Пример safe rollout strategy:

```yaml

strategy:

  type: RollingUpdate

  rollingUpdate:

    maxUnavailable: 0

    maxSurge: 1

progressDeadlineSeconds: 600

```

> [!warning] Senior point

> `Available=True` не доказывает, что новая версия здорова. Она может означать, что старая версия всё ещё держит availability, пока новая не проходит readiness.

---

## Helm debugging

Helm добавляет ещё один слой: template rendering, values merge, hooks, release history.

Команды:

```bash

helm list -n prod

helm status orders-api -n prod

helm history orders-api -n prod

helm get values orders-api -n prod

helm get manifest orders-api -n prod

helm template orders-api ./chart -f values-prod.yaml

helm diff upgrade orders-api ./chart -f values-prod.yaml

```

Типичные Helm-проблемы:

- values из wrong environment;

- secret/config checksum не меняется;

- hook job завис;

- chart создал resources не в том namespace;

- selector immutable field поменяли;

- rollback откатил Deployment, но не внешний secret provider;

- `latest` tag скрывает реальную версию;

- `helm upgrade --reuse-values` протащил старое значение.

---

## Java/Spring Boot Kubernetes debugging

Spring Boot в Kubernetes обычно падает по повторяющимся причинам.

| Симптом           | Возможная причина                             | Где смотреть                       |
| ----------------- | --------------------------------------------- | ---------------------------------- |
| CrashLoopBackOff  | `BeanCreationException`, DB config, migration | `logs --previous`                  |
| NotReady          | Actuator readiness down                       | `/actuator/health/readiness`       |
| OOMKilled         | heap/native memory > limit                    | pod last state, metrics, JVM flags |
| Slow startup      | classpath, migrations, cold DB, CPU throttle  | startup logs, CPU metrics          |
| 503 через Service | readiness false or no endpoints               | endpoints, readiness logs          |
| 401/403 на probes | Spring Security закрыл health                 | security config, actuator exposure |
| Config ignored    | property source order                         | startup logs, env, mounted files   |

Actuator properties:

```yaml

management:

  endpoint:

    health:

      probes:

        enabled: true

  endpoints:

    web:

      exposure:

        include: health,info,prometheus

  health:

    livenessstate:

      enabled: true

    readinessstate:

      enabled: true

```

Health groups:

```text

/actuator/health/liveness

/actuator/health/readiness

```

> [!danger] Не открывай всё

> В production нельзя просто делать `management.endpoints.web.exposure.include=*`. Actuator может раскрыть sensitive operational data.

---

## Observability-first debugging

В нормальном production ты не должен каждый раз прыгать в Pod через shell. Сначала смотри telemetry.

```mermaid

flowchart LR

  A[Alert] --> B[Dashboard]

  B --> C[Metrics]

  B --> D[Logs]

  B --> E[Traces]

  C --> F[SLO impact]

  D --> G[Error pattern]

  E --> H[Slow dependency]

  F --> I[Mitigation]

  G --> I

  H --> I

```

Что должно быть у Java service:

- structured JSON logs;

- correlation/request ID;

- RED metrics: rate, errors, duration;

- JVM metrics: heap, GC, threads, classloader;

- HTTP server/client metrics;

- DB connection pool metrics;

- Kafka consumer lag;

- OpenTelemetry traces;

- Kubernetes metrics: restarts, readiness, CPU/memory, throttling;

- deployment/version label in metrics and logs.

Prometheus examples:

```promql

sum(rate(http_server_requests_seconds_count{app="orders-api"}[5m]))



sum(rate(http_server_requests_seconds_count{app="orders-api",status=~"5.."}[5m]))



histogram_quantile(0.95, sum(rate(http_server_requests_seconds_bucket{app="orders-api"}[5m])) by (le))



sum(increase(kube_pod_container_status_restarts_total{pod=~"orders-api.*"}[15m]))

```

---

## Debugging playbooks by issue

### Service returns 503

```bash

kubectl get ingress -n prod

kubectl describe ingress orders-api -n prod

kubectl get svc orders-api -n prod -o yaml

kubectl get endpoints orders-api -n prod -o yaml

kubectl get pods -n prod -l app=orders-api

kubectl describe pod -n prod -l app=orders-api

```

Decision tree:

```mermaid

flowchart TD

  A[503 from Ingress] --> B{Service endpoints exist?}

  B -->|No| C[Check selector and readiness]

  B -->|Yes| D{Pod responds directly?}

  D -->|No| E[Check app/probes/container port]

  D -->|Yes| F{Ingress backend correct?}

  F -->|No| G[Fix ingress serviceName/servicePort]

  F -->|Yes| H[Check ingress controller logs/timeouts]

```

---

### Crash after deployment

```bash

kubectl rollout history deployment/orders-api -n prod

kubectl get rs -n prod -l app=orders-api

kubectl get pods -n prod -l app=orders-api --sort-by=.metadata.creationTimestamp

kubectl logs -n prod -l app=orders-api --previous --tail=300 --timestamps

kubectl describe deployment/orders-api -n prod

```

Questions:

- What changed: image, config, secret, chart, dependency, migration?

- Is only new ReplicaSet crashing?

- Can rollback safely happen?

- Are DB migrations backward-compatible?

- Is feature flag involved?

- Is dependency outage correlated?

---

### Pod can not connect to DB

```bash

kubectl exec -n prod orders-api-abc123 -- printenv | grep SPRING_DATASOURCE

kubectl get secret orders-db-secret -n prod -o yaml

kubectl run netshoot -n prod --rm -it --image=nicolaka/netshoot -- bash

nc -vz postgres.prod.svc 5432

nslookup postgres.prod.svc

```

Check:

- DNS name;

- port;

- NetworkPolicy;

- DB credentials;

- TLS settings;

- connection pool;

- DB max connections;

- secret rotation;

- cloud firewall/security groups if outside cluster.

---

### Config changed but app still old

```bash

kubectl get configmap orders-config -n prod -o yaml

kubectl get secret orders-db-secret -n prod -o yaml

kubectl get pod orders-api-abc123 -n prod -o jsonpath='{.metadata.creationTimestamp}{"\n"}'

kubectl describe pod orders-api-abc123 -n prod | grep -A20 -B5 ConfigMap

kubectl exec orders-api-abc123 -n prod -- printenv | grep ORDERS

```

Likely causes:

- config passed through env;

- no rollout happened;

- `subPath` used;

- app does not hot-reload;

- Helm checksum missing;

- wrong namespace;

- multiple ConfigMaps with similar names.

---

## Production case

Симптом: после релиза `orders-api` пользователи начали получать 503 на checkout. Ingress был healthy, Deployment показывал `Available=True`, но новые Pod-ы постоянно перезапускались. Команда сначала вручную удаляла Pod-ы, но они возвращались в `CrashLoopBackOff`.

Первичная картина:

```bash

kubectl get deploy,rs,pod,svc,endpoints -n prod -l app=orders-api

```

Результат:

```text

NAME                         READY   UP-TO-DATE   AVAILABLE

 deployment.apps/orders-api   3/4     1            3



NAME                              READY

 pod/orders-api-old-1              1/1

 pod/orders-api-old-2              1/1

 pod/orders-api-old-3              1/1

 pod/orders-api-new-7f9c8          0/1   CrashLoopBackOff

```

Проверили rollout:

```bash

kubectl rollout status deployment/orders-api -n prod --timeout=60s

kubectl rollout history deployment/orders-api -n prod

kubectl describe deployment/orders-api -n prod

```

Логи нового Pod:

```bash

kubectl logs orders-api-new-7f9c8 -n prod --previous --tail=200 --timestamps

```

Фрагмент:

```text

org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'dataSource'

Caused by: org.postgresql.util.PSQLException: FATAL: password authentication failed for user "orders"

```

Проверили Secret и возраст Pod-ов:

```bash

kubectl get secret orders-db-secret -n prod -o jsonpath='{.metadata.resourceVersion}{"\n"}'

kubectl get pods -n prod -l app=orders-api -o custom-columns=NAME:.metadata.name,CREATED:.metadata.creationTimestamp,IMAGE:.spec.containers[0].image

```

Root cause: в Helm values для нового релиза поменяли `secretName` с `orders-db-secret` на `orders-db-secret-v2`, но External Secrets Operator ещё не успел синхронизировать новый Secret во всех namespaces. Старые Pod-ы работали на старом Secret, новые Pod-ы стартовали с новым reference и падали. Deployment сохранял `Available=True`, потому что старые Pod-ы ещё обслуживали traffic.

Фикс во время инцидента:

```bash

kubectl rollout undo deployment/orders-api -n prod

kubectl rollout status deployment/orders-api -n prod --timeout=5m

```

Затем проверили endpoints:

```bash

kubectl get endpoints orders-api -n prod -o wide

```

Постоянное решение:

1. Добавили pre-deploy validation: required Secret должен существовать до `helm upgrade`.

2. Добавили Helm template guard через `required` для secret refs.

3. Добавили External Secrets Operator status alert.

4. Добавили smoke test после rollout: приложение реально открывает DB connection.

5. Добавили dashboard: new ReplicaSet readiness, restart count, auth errors.

6. Запретили менять secret reference и image в одном релизе без отдельного migration plan.

Helm validation pattern:

```yaml

{{- required "db.secretName is required" .Values.db.secretName -}}

```

Readiness не включала DB, чтобы не рестартить приложение из-за временного DB outage, но startup validation падала при неправильных credentials. Это позволило быстро остановить rollout и не пустить плохие Pod-ы в endpoints.

---

## Что упускают на Middle, но обязаны знать на Senior

1. `CrashLoopBackOff` — это состояние backoff, а не причина. Причина обычно в previous logs, termination reason, exit code, events или application startup failure.

2. `Running` не значит healthy. Kubernetes может показывать container running, но readiness false, endpoints пустые, ingress отдаёт 503.

3. Deployment `Available=True` не доказывает, что новый rollout успешен. Старая ReplicaSet может держать availability, пока новая версия падает.

4. `kubectl delete pod` — mitigation, а не root cause analysis. Если controller создаёт такой же Pod с той же ошибкой, проблема вернётся.

5. Service debug начинается с selectors и endpoints. DNS record Service может существовать даже при нулевых endpoints.

6. Liveness не должна зависеть от downstream dependencies. Иначе временная проблема DB/Kafka превращается в restart storm.

7. CPU throttling может выглядеть как random latency/readiness failures, особенно у Java services с маленькими CPU limits.

8. OOMKilled в Java — это не только heap. Нужно учитывать metaspace, direct memory, thread stacks, code cache и native overhead.

9. `kubectl exec` не всегда доступен и не должен быть основной стратегией. Distroless images требуют observability и controlled `kubectl debug` workflow.

10. Production debugging требует auditability. Кто делал debug, что менял, был ли rollback, какие SLO затронуты, что добавили в prevention.

---

## Типичные ошибки и антипаттерны

### 1. Начинать с удаления Pod-а

Плохо:

```bash

kubectl delete pod orders-api-abc123 -n prod

```

Почему ломается: ты уничтожил evidence: current container state, some logs, local filesystem view, timing. Controller создаст новый Pod с той же проблемой.

Лучше:

```bash

kubectl describe pod orders-api-abc123 -n prod > pod-describe.txt

kubectl logs orders-api-abc123 -n prod --previous --tail=500 --timestamps > previous.log

kubectl logs orders-api-abc123 -n prod --tail=500 --timestamps > current.log

kubectl get events -n prod --sort-by=.lastTimestamp > events.txt

```

---

### 2. Смотреть только current logs при CrashLoopBackOff

Плохо:

```bash

kubectl logs orders-api-abc123 -n prod

```

Лучше:

```bash

kubectl logs orders-api-abc123 -n prod --previous --tail=300 --timestamps

kubectl describe pod orders-api-abc123 -n prod

```

Почему: container мог уже перезапуститься. Root cause была в previous instance.

---

### 3. Путать readiness и liveness

Плохо:

```yaml

livenessProbe:

  httpGet:

    path: /actuator/health

    port: 8080

```

Если `/actuator/health` включает DB/Kafka/Redis, временный downstream outage начнёт рестартить приложение.

Лучше:

```yaml

livenessProbe:

  httpGet:

    path: /actuator/health/liveness

    port: 8080



readinessProbe:

  httpGet:

    path: /actuator/health/readiness

    port: 8080

```

---

### 4. Игнорировать endpoints

Плохо:

```bash

curl http://orders-api.prod.svc:8080

# timeout / 503

```

И сразу думать про CNI.

Лучше:

```bash

kubectl get svc orders-api -n prod -o yaml

kubectl get endpoints orders-api -n prod -o yaml

kubectl get pods -n prod -l app=orders-api --show-labels

```

В половине случаев проблема — selector mismatch или readiness false.

---

### 5. Отлаживать сеть из своего ноутбука

Плохо:

```bash

curl http://orders-api.prod.svc.cluster.local:8080

```

С laptop это имя обычно не должно резолвиться.

Лучше:

```bash

kubectl run netshoot -n prod --rm -it --image=nicolaka/netshoot -- bash

curl -v http://orders-api.prod.svc.cluster.local:8080/actuator/health

```

---

### 6. Использовать production image как debug toolbox

Плохо: добавлять `bash`, `curl`, `vim`, package manager и сетевые утилиты в production image.

Почему ломается: увеличивается attack surface, image size, CVE noise и supply chain risk.

Лучше: distroless/slim image + `kubectl debug` + observability + runbooks.

---

### 7. Делать rollback без понимания миграций

Плохо:

```bash

kubectl rollout undo deployment/orders-api -n prod

```

Если новая версия уже применила backward-incompatible DB migration, старый код может не стартовать.

Лучше:

- check migration history;

- use expand-contract migrations;

- rollback app only if schema backward-compatible;

- have rollback runbook.

---

### 8. Делать `exec` и менять файлы внутри container

Плохо:

```bash

kubectl exec -it orders-api-abc123 -n prod -- vi /app/application.yaml

```

Почему ломается: изменение ephemeral, не воспроизводится, исчезнет при restart, не проходит review.

Лучше: change ConfigMap/Secret/Helm values through GitOps/CI and rollout.

---

### 9. Игнорировать namespace

Плохо:

```bash

kubectl get pods

kubectl get svc orders-api

```

Лучше:

```bash

kubectl get pods -n prod

kubectl get svc orders-api -n prod

kubectl config set-context --current --namespace=prod

```

Много “магических” проблем — просто wrong namespace.

---

### 10. Считать `kubectl top` полной правдой

`kubectl top` полезен, но это snapshot и зависит от metrics-server. Для расследования latency, throttling, OOM и memory leak нужны Prometheus/Grafana/JVM metrics.

---

## Практика руками

1. Создай Deployment с неправильным image tag. Проверяемый результат: Pod переходит в `ImagePullBackOff`, причина видна в `kubectl describe pod`.

2. Создай Spring Boot/NGINX Pod с неправильной командой. Проверяемый результат: `CrashLoopBackOff`, причина видна через `logs --previous` и exit code.

3. Настрой readiness probe на неправильный path. Проверяемый результат: Pod `Running`, но `Ready=False`, Service endpoints пустые.

4. Создай Service с selector, который не совпадает с Pod labels. Проверяемый результат: Service есть, DNS есть, endpoints пустые.

5. Создай NetworkPolicy default-deny egress и попробуй сделать DNS lookup. Проверяемый результат: DNS ломается, пока не разрешишь UDP/TCP 53.

6. Запусти Pod с memory limit слишком низким и Java/process memory больше лимита. Проверяемый результат: `OOMKilled`, exit code `137`.

7. Создай Deployment с ConfigMap через env, измени ConfigMap. Проверяемый результат: env внутри running Pod не меняется до restart.

8. Повтори с mounted ConfigMap volume. Проверяемый результат: файл eventually обновится, но приложение не применит новое значение без reload.

9. Подними debug pod `netshoot` и проверь Service через `curl`, `dig`, `nc`. Проверяемый результат: умеешь отделять DNS, Service endpoints и application response.

10. Сломай Helm values для port/targetPort и найди проблему через `helm get manifest`, `kubectl get svc`, `kubectl get endpoints`.

---

## Interview questions

1. Какой твой порядок действий, если Pod в `CrashLoopBackOff`?

2. Чем `kubectl logs` отличается от `kubectl logs --previous`?

3. Почему Pod может быть `Running`, но не получать traffic?

4. Как дебажить Service, который не отвечает?

5. Что проверять при `ImagePullBackOff`?

6. Как отличить проблему application startup от liveness probe failure?

7. Почему liveness probe не должна зависеть от DB?

8. Как найти, почему Pod `Pending`?

9. Что значит `OOMKilled` и как это расследовать в Java service?

10. Как дебажить distroless container без shell?

---

## 50 follow-up questions

1. Почему `CrashLoopBackOff` не является root cause?

2. Где смотреть exit code container-а?

3. Что означает exit code `137`?

4. Что означает exit code `143`?

5. Почему `kubectl logs` может ничего не показать?

6. Когда нужен `kubectl logs --previous`?

7. Что такое Pod phase?

8. Чем Pod phase отличается от container state?

9. Что смотреть в `kubectl describe pod`?

10. Почему events могут исчезнуть?

11. Как отсортировать events по времени?

12. Что делать, если Pod `Pending`?

13. Как taints/tolerations могут ломать scheduling?

14. Как resource requests влияют на scheduling?

15. Почему Pod может зависнуть в `ContainerCreating`?

16. Что проверять при volume mount failure?

17. Что проверять при `ImagePullBackOff`?

18. Чем `ErrImagePull` отличается от `ImagePullBackOff`?

19. Как работает `imagePullSecrets`?

20. Почему лучше использовать image digest в production?

21. Почему Deployment может быть `Available=True`, но rollout плохой?

22. Что такое `ProgressDeadlineExceeded`?

23. Как безопасно сделать rollback Deployment?

24. Почему rollback может быть опасен после DB migration?

25. Как проверить Service endpoints?

26. Почему Service DNS может работать, но traffic не идти?

27. Чем `port` отличается от `targetPort`?

28. Почему app должна слушать `0.0.0.0`, а не `localhost`?

29. Как дебажить DNS внутри cluster?

30. Как NetworkPolicy может сломать DNS?

31. Как проверить, что CNI поддерживает NetworkPolicy?

32. Что означает Ingress 404?

33. Что означает Ingress 502?

34. Что означает Ingress 503?

35. Как дебажить Ingress controller?

36. Чем readiness отличается от liveness?

37. Для чего нужна startupProbe?

38. Почему liveness может вызвать restart storm?

39. Как включить Spring Boot Actuator probes?

40. Почему readiness может быть false при живом process?

41. Что такое OOMKilled?

42. Почему Java может получить OOMKilled даже при нормальном `-Xmx`?

43. Что такое CPU throttling?

44. Как CPU throttling влияет на latency и probes?

45. Почему distroless images сложнее дебажить?

46. Что такое ephemeral container?

47. Чем `kubectl exec` отличается от `kubectl debug`?

48. Почему node debug опасен в production?

49. Какие metrics нужны для Kubernetes debugging?

50. Как объяснить полный путь запроса от Ingress до container port?

---

## Шпаргалка на 30 секунд

- Начинай с blast radius, recent changes и rollout status.

- Иди по цепочке: Deployment → ReplicaSet → Pod → Container → Events → Logs → Probes → Resources → Service → Endpoints → DNS/NetworkPolicy → Node.

- `CrashLoopBackOff` — состояние backoff, root cause ищи в `logs --previous`, `describe pod`, exit code и events.

- `Running` не значит Ready; traffic идёт только на Ready endpoints.

- Service debug = selectors + endpoints + ports + pod readiness.

- `OOMKilled` для Java = heap + metaspace + direct memory + threads + native overhead, а не только `-Xmx`.

- `kubectl delete pod` — mitigation, не RCA.

- Distroless debug делается через logs/metrics/traces, Actuator и `kubectl debug`, а не через bash в image.

---

## Senior answer (30-60 секунд на собесе)

Если Kubernetes workload не работает, я сначала определяю blast radius и recent changes: новый релиз, config, secret, migration, dependency outage. Потом иду по объектной цепочке: Deployment conditions, ReplicaSet, Pod status, container state, events, logs, probes, resources. Для `CrashLoopBackOff` смотрю `kubectl logs --previous`, termination reason и exit code. Для `Pending` — scheduler events, requests, taints, affinity и PVC. Для Service/Ingress проблем — selectors, endpoints, targetPort, readiness, DNS, NetworkPolicy и ingress controller logs.

На production-уровне я не начинаю с `delete pod`, потому что это стирает evidence и не устраняет root cause. Сначала собираю состояние, затем выбираю mitigation: rollback, scale down bad ReplicaSet, disable feature flag, restore secret/config, increase resources или route traffic away. После восстановления делаю RCA: что сломалось, почему мониторинг не поймал раньше, какой guardrail добавить — tests, policies, dashboards, alerts, runbook или safer rollout strategy.

---

## Что почитать дальше

1. [Kubernetes Docs — Troubleshooting Applications](https://kubernetes.io/docs/tasks/debug/debug-application/) — официальный вход в debugging приложений в Kubernetes.

2. [Kubernetes Docs — Debug Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/) — базовый flow диагностики Pod, ReplicationController/Deployment и Service.

3. [Kubernetes Docs — Debug Running Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/) — `exec`, debug подходы и диагностика running/crashing Pod-ов.

4. [Kubernetes Docs — kubectl debug](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_debug/) — официальный reference по `kubectl debug`.

5. [Kubernetes Docs — Ephemeral Containers](https://kubernetes.io/docs/concepts/workloads/pods/ephemeral-containers/) — когда `exec` недостаточен и нужен временный debug container.

6. [Kubernetes Docs — Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/) — Pod phases, container states, restart behavior и CrashLoopBackOff.

7. [Kubernetes Docs — Determine the Reason for Pod Failure](https://kubernetes.io/docs/tasks/debug/debug-application/determine-reason-pod-failure/) — termination messages и причины падения container-а.

8. [Kubernetes Docs — Debug Services](https://kubernetes.io/docs/tasks/debug/debug-application/debug-service/) — официальный troubleshooting Service, selector и endpoints.

9. [Kubernetes Docs — Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) — requests, limits и resource model.

10. [Kubernetes Docs — Pod Quality of Service Classes](https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/) — Guaranteed/Burstable/BestEffort и eviction behavior.

11. [Kubernetes Docs — Node-pressure Eviction](https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/) — как Kubernetes вытесняет Pod-ы при pressure на Node.

12. [Kubernetes Docs — Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/) — liveness/readiness/startup probes и их failure behavior.

13. [Spring Boot Docs — Kubernetes Probes](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html#actuator.endpoints.kubernetes-probes) — Actuator liveness/readiness для Kubernetes.

14. [Kubernetes Docs — Services](https://kubernetes.io/docs/concepts/services-networking/service/) — Service, selectors, EndpointSlice и traffic routing.

15. YouTube-направление: `kubectl debug ephemeral containers Kubernetes` — для визуальной практики `kubectl debug`.

16. YouTube-направление: `Kubernetes CrashLoopBackOff troubleshooting` — для закрепления CrashLoopBackOff flow.

---

## Недостающие смежные темы

- [[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]] — глубокая отдельная заметка по readiness/liveness/startup и Spring Boot Actuator.

- [[11_Docker_Kubernetes_DevOps/Kubernetes ConfigMap Secret|Kubernetes ConfigMap Secret]] — config/secret update behavior, checksum rollout, secret rotation.

- Kubernetes Networking — Service, DNS, Ingress, NetworkPolicy, CNI, kube-proxy/eBPF.

- Kubernetes Resource Requests Limits — CPU/memory requests, limits, QoS, OOMKilled, throttling.

- [[11_Docker_Kubernetes_DevOps/Helm Basics|Helm Basics]] — `helm template`, `helm diff`, release history, rollback, checksum annotations.

- [[11_Docker_Kubernetes_DevOps/Docker Production Images|Docker Production Images]] — distroless/slim images, entrypoint, image digest, debug strategy.

- [[11_Docker_Kubernetes_DevOps/CI CD for Java|CI CD for Java]] — safe rollout, smoke tests, artifact versioning, GitOps.

- [[12_Observability_Production/Observability Master Map|Observability Master Map]] — logs, metrics, traces, SLO alerts, dashboards, incident workflow.

- Spring Boot Actuator — health groups, probes, metrics, Prometheus endpoint, safe exposure.

- Postmortem RCA — как превращать Kubernetes incident в prevention actions.
