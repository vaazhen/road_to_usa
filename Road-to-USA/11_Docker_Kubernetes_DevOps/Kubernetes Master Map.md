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

links:

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Deployment Service Ingress|Kubernetes Deployment Service Ingress]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Debugging|Kubernetes Debugging]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes ConfigMap Secret|Kubernetes ConfigMap Secret]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]]"

  - "[[11_Docker_Kubernetes_DevOps/Helm Basics|Helm Basics]]"

  - "[[11_Docker_Kubernetes_DevOps/Docker Production Images|Docker Production Images]]"

  - "[[11_Docker_Kubernetes_DevOps/CI CD for Java|CI CD for Java]]"

  - "[[12_Observability_Production/Observability Master Map|Observability Master Map]]"

  - "[[09_System_Design/System Design Master Map|System Design Master Map]]"

  - "[[10_Architecture/Architecture Master Map|Architecture Master Map]]"

---

# Kubernetes Master Map

## TL;DR

`Kubernetes` — это платформа для запуска containerized workloads: она берёт container image, описывает desired state через API objects и постоянно пытается привести реальный кластер к этому состоянию через controllers.

На Senior-уровне Kubernetes — это не набор команд `kubectl get pods`. Это модель: `desired state`, reconciliation loop, controllers, scheduling, networking, storage, rollout, probes, resources, security, observability и operational failure modes.

Главная мысль: Kubernetes не делает приложение production-ready автоматически. Он даёт primitives: `Pod`, `Deployment`, `Service`, `Ingress`, `ConfigMap`, `Secret`, `Job`, `CronJob`, `PVC`, `HPA`, `RBAC`, `NetworkPolicy`. Production-ready получается только когда ты правильно задаёшь boundaries, probes, resources, rollout strategy, secrets, networking, observability, rollback и incident workflow.

---

## Mental model

Представь большой датацентр как аэропорт.

`Kubernetes API Server` — диспетчерская вышка. Все заявки идут через неё: создать рейс, отменить рейс, поменять маршрут.

`etcd` — журнал аэропорта. Там записано, что должно существовать: какие рейсы, какие самолёты, какие ворота, какие правила.

`Scheduler` — диспетчер, который решает, на какую полосу поставить самолёт. Он смотрит ресурсы, ограничения, labels, taints, tolerations, affinity.

`Controller Manager` — отдел, который постоянно сверяет план и реальность. Если должно быть 3 самолёта, а есть 2, он создаёт ещё один.

`Kubelet` — сотрудник на конкретной полосе/node. Он получает задание и реально запускает container через container runtime.

`Pod` — минимальная единица запуска. Это не контейнер, а оболочка вокруг одного или нескольких containers с общей сетью, volume-ами и lifecycle.

`Deployment` — правило, сколько Pod-ов должно быть и как их обновлять.

`Service` — стабильный внутренний адрес для набора Pod-ов.

`Ingress` — внешний HTTP/HTTPS вход, но работает только если есть Ingress Controller.

Где метафора ломается как реальный Kubernetes:

- Kubernetes следит за desired state, но не понимает business-correctness приложения;

- `Running` Pod не означает, что приложение готово принимать traffic;

- `Service` не проверяет бизнес-здоровье, он маршрутизирует на ready endpoints;

- `Ingress` сам по себе не прокси — нужен controller;

- `Secret` не равен Vault;

- `requests/limits` не оптимизируют JVM автоматически;

- autoscaling не спасает от плохой архитектуры, hot partitions, DB bottleneck и retry storm.

> [!warning] Senior-формулировка

> Kubernetes is a reconciliation platform. It continuously compares desired state with actual state and uses controllers to move the cluster toward desired state. Production quality depends on how accurately we model health, resources, rollout, networking, security and failure behavior.

---

## Master mindmap

```mermaid

mindmap
  root((Kubernetes Master Map))
    Core model
      Desired state
      Reconciliation loop
      API objects
      Controllers
      Declarative config
      Labels / selectors
      Namespaces

    Cluster architecture
      Control plane
        API Server
        etcd
        Scheduler
        Controller Manager
        Cloud Controller Manager
      Worker node
        kubelet
        Container runtime
        kube-proxy / eBPF dataplane
        CNI plugin
      Add-ons
        CoreDNS
        Metrics Server
        Ingress Controller
        CSI drivers

    Workloads
      Pod
      Deployment
      ReplicaSet
      StatefulSet
      DaemonSet
      Job
      CronJob
      Init containers
      Sidecars
      Ephemeral containers

    Networking
      Service
        ClusterIP
        NodePort
        LoadBalancer
        Headless
      EndpointSlice
      Ingress
      Gateway API
      DNS
      NetworkPolicy
      CNI

    Configuration
      ConfigMap
      Secret
      Env vars
      Mounted volumes
      Projected volumes
      Immutable config
      External Secrets

    Storage
      Volume
      PersistentVolume
      PersistentVolumeClaim
      StorageClass
      CSI
      Stateful storage
      Backup / restore

    Reliability
      Readiness probe
      Liveness probe
      Startup probe
      Rolling update
      Rollback
      PodDisruptionBudget
      Graceful shutdown
      Resource requests / limits
      QoS

    Scaling
      HPA
      VPA
      Cluster Autoscaler
      KEDA
      Node pools
      Capacity planning

    Security
      RBAC
      ServiceAccount
      Pod Security Standards
      NetworkPolicy
      Secrets management
      Image scanning
      Admission policies
      Supply chain

    Operations
      kubectl
      Helm
      Kustomize
      GitOps
      Observability
      Debugging
      Runbooks
      Incident response
      FinOps

    Java backend
      Spring Boot
      JVM resources
      Graceful shutdown
      Connection pools
      Probes
      Config reload
      Logs / metrics / traces
      Native image

```

---

## Как Kubernetes работает внутри

```mermaid

flowchart TD

  A[Developer or CI/CD applies YAML] --> B[kube-apiserver]

  B --> C[Admission chain]

  C --> D[etcd desired state]

  D --> E[Controllers watch state]

  E --> F[Create or update lower-level objects]

  F --> G[Scheduler assigns Pod to Node]

  G --> H[kubelet watches assigned Pods]

  H --> I[Container runtime starts containers]

  I --> J[Pod becomes Running]

  J --> K[Probes determine Ready]

  K --> L[EndpointSlice updates endpoints]

  L --> M[Service routes traffic]

  M --> N[Ingress or Gateway routes external HTTP]

```

Основная цепочка для обычного backend-сервиса:

1. CI/CD собирает image и применяет manifests или Helm chart.

2. API server валидирует и сохраняет desired state.

3. Deployment controller создаёт ReplicaSet.

4. ReplicaSet controller создаёт Pod objects.

5. Scheduler назначает Pod на node.

6. kubelet на node запускает containers.

7. readiness probe определяет, можно ли отправлять traffic.

8. EndpointSlice controller добавляет ready Pod IP в endpoints Service.

9. Service/Ingress начинают маршрутизировать traffic.

> [!note] Главный debugging principle

> Почти любую проблему в Kubernetes можно разложить по цепочке: API object → controller → Pod scheduling → container start → probes → endpoints → Service → Ingress → application logs/metrics.

---

## Core objects

| Object        | Для чего                                      | Senior-нюанс                                                             |
| ------------- | --------------------------------------------- | ------------------------------------------------------------------------ |
| `Pod`         | Минимальная единица запуска containers        | Ephemeral; не проектировать как stable identity, кроме StatefulSet cases |
| `Deployment`  | Stateless workload + rollout/rollback         | Управляет ReplicaSet-ами, а не Pod-ами напрямую                          |
| `ReplicaSet`  | Поддерживает нужное число Pod replicas        | Обычно создаётся Deployment-ом, руками почти не трогают                  |
| `StatefulSet` | Stateful workloads со stable identity         | Нужны ordinal names, stable network identity, PVC per replica            |
| `DaemonSet`   | Один Pod на каждой подходящей node            | Agents: logs, metrics, CNI, node exporters                               |
| `Job`         | Run-to-completion task                        | Важно понимать retries, backoffLimit, idempotency                        |
| `CronJob`     | Scheduled Jobs                                | Риски: missed schedules, concurrencyPolicy, timezone                     |
| `Service`     | Stable virtual access к Pod-ам                | selector → EndpointSlice; нет endpoints = traffic некуда идти            |
| `Ingress`     | L7 HTTP routing                               | Нужен Ingress Controller; сам Ingress object ничего не проксирует        |
| `ConfigMap`   | Non-sensitive config                          | Env не обновляется без restart; volume eventually updates                |
| `Secret`      | Sensitive config                              | Base64 не encryption; нужны RBAC, encryption at rest, rotation           |
| `PVC`         | Запрос persistent storage                     | Storage lifecycle и backup важнее самого mount                           |
| `HPA`         | Horizontal autoscaling                        | Работает от метрик; не решает DB bottleneck и плохие requests            |
| `PDB`         | Защита availability при voluntary disruptions | Может блокировать node drain/upgrade при плохой настройке                |
| `RBAC`        | Authorization model                           | `create pod` может косвенно дать доступ к secrets                        |

---

## Control plane

```mermaid

flowchart LR

  User[kubectl / CI CD / Controller] --> API[kube-apiserver]

  API --> Admission[Admission Controllers]

  Admission --> ETCD[(etcd)]

  API <--> Scheduler[kube-scheduler]

  API <--> CM[kube-controller-manager]

  API <--> CCM[cloud-controller-manager]

  API <--> Kubelet[kubelet on nodes]

```

| Component                | Роль                                     | Что ломается                                                   |
| ------------------------ | ---------------------------------------- | -------------------------------------------------------------- |
| API Server               | Единственная front door к Kubernetes API | auth, admission, throttling, unavailable API                   |
| etcd                     | Persistent state store                   | latency, disk, quorum, backup/restore                          |
| Scheduler                | Назначает Pods на Nodes                  | insufficient resources, taints, affinity, topology constraints |
| Controller Manager       | Запускает controllers                    | reconciliation lag, broken ownership, stuck finalizers         |
| Cloud Controller Manager | Интеграция с cloud provider              | LoadBalancer, routes, nodes, volumes                           |

Senior должен понимать: `kubectl apply` не «создаёт контейнер». Он меняет API state. Контейнер появляется позже через цепочку controllers → scheduler → kubelet.

---

## Worker node

```mermaid

flowchart TD

  A[Node] --> B[kubelet]

  A --> C[container runtime]

  A --> D[CNI plugin]

  A --> E[kube-proxy or eBPF]

  A --> F[CSI node plugin]

  B --> C

  B --> G[Pods]

  D --> G

  E --> H[Service routing]

  F --> I[Volumes]

```

| Component         | Роль                       | Debug signal                                               |
| ----------------- | -------------------------- | ---------------------------------------------------------- |
| kubelet           | Следит за Pod-ами на node  | `kubectl describe node`, kubelet logs                      |
| container runtime | Запускает containers       | image pull, container exit, runtime errors                 |
| CNI               | Pod networking             | Pod IP, DNS, NetworkPolicy, packet routing                 |
| kube-proxy/eBPF   | Service virtual IP routing | Service works/does not work, endpoints, iptables/eBPF maps |
| CSI               | Storage attach/mount       | PVC Pending, mount errors, stale volumes                   |

---

## Workload decision tree

| Нужно                                           | Kubernetes primitive             |
| ----------------------------------------------- | -------------------------------- |
| Stateless HTTP API                              | `Deployment`                     |
| Background worker                               | `Deployment`                     |
| One-time migration task                         | `Job`                            |
| Scheduled cleanup/report                        | `CronJob`                        |
| One agent per node                              | `DaemonSet`                      |
| Stable identity + persistent volume per replica | `StatefulSet`                    |
| Debug running Pod                               | `kubectl exec` / `kubectl debug` |
| Debug image without shell                       | Ephemeral container              |

> [!tip] Senior rule

> Start with Deployment for stateless workloads. Use StatefulSet only when stable identity, ordered rollout, or per-replica persistent storage is actually required.

---

## Deployment lifecycle

```mermaid

sequenceDiagram

  participant User as CI/CD

  participant API as API Server

  participant Dep as Deployment Controller

  participant RS as ReplicaSet

  participant S as Scheduler

  participant K as Kubelet

  participant App as App Container



  User->>API: apply Deployment

  Dep->>API: create ReplicaSet

  RS->>API: create Pods

  S->>API: bind Pod to Node

  K->>API: watch assigned Pod

  K->>App: start container

  App->>K: readiness/liveness responses

  K->>API: update Pod status

```

Для Java/Spring backend Deployment должен почти всегда иметь:

- `resources.requests` и адекватные `limits`;

- `readinessProbe`;

- `livenessProbe` осторожно, без агрессивного restart loop;

- `startupProbe` для медленного старта;

- graceful shutdown через `terminationGracePeriodSeconds`;

- rolling strategy с controlled `maxUnavailable`/`maxSurge`;

- labels/selectors без случайных изменений;

- config/secret rollout strategy через checksum annotation;

- logs to stdout/stderr;

- metrics endpoint;

- correlation ID/tracing.

---

## Networking model

```mermaid

flowchart LR

  Client[Client] --> LB[Cloud LoadBalancer]

  LB --> IC[Ingress Controller]

  IC --> SVC[Service]

  SVC --> EPS[EndpointSlice]

  EPS --> P1[Ready Pod IP 1]

  EPS --> P2[Ready Pod IP 2]

  EPS -. excludes .-> P3[NotReady Pod IP]

```

| Layer              | Что проверять                                    |
| ------------------ | ------------------------------------------------ |
| DNS                | `nslookup service.namespace.svc.cluster.local`   |
| Service            | selector, ports, targetPort, EndpointSlice       |
| Pod readiness      | ready endpoints есть только для ready Pods       |
| Ingress            | ingressClassName, rules, paths, TLS, annotations |
| Ingress Controller | logs, config reload, LB address                  |
| NetworkPolicy      | разрешён ли traffic между namespaces/pods        |
| App                | слушает ли нужный port внутри container          |

---

## Configuration and secrets

```mermaid

flowchart TD

  A[ConfigMap / Secret] --> B{Consumed as}

  B -->|env| C[Snapshot at container start]

  B -->|volume| D[Eventually updated files]

  B -->|subPath| E[No automatic updates]

  C --> F[Need rollout/restart]

  D --> G[App must reread/reload]

  E --> F

```

Production правила:

- ConfigMap — для non-sensitive config;

- Secret — для sensitive data, но не как полноценный Vault;

- base64 не encryption;

- plain secrets не хранить в Git;

- env не обновляется без restart;

- volume update не равен application reload;

- checksum annotations или immutable versioned names нужны для predictable rollouts;

- secret rotation требует overlap window.

---

## Storage model

| Primitive               | Meaning                           | Senior risk                                     |
| ----------------------- | --------------------------------- | ----------------------------------------------- |
| `Volume`                | Mount внутри Pod                  | Lifecycle может быть привязан к Pod             |
| `emptyDir`              | Temporary storage на lifetime Pod | Потеря при пересоздании Pod                     |
| `PersistentVolume`      | Реальный storage resource         | Reclaim policy, availability zone, backup       |
| `PersistentVolumeClaim` | Запрос storage                    | Pending из-за StorageClass/AZ/capacity          |
| `StorageClass`          | Dynamic provisioning policy       | Неправильный class = cost/performance problem   |
| CSI driver              | Storage integration               | Attach/mount failures, driver bugs, permissions |

Для Java backend storage чаще нужен не приложению напрямую, а базам/брокерам/observability. Stateless app лучше не хранит state на local filesystem.

---

## Resources, QoS and JVM

```mermaid

flowchart TD

  A[Pod resources] --> B[Requests]

  A --> C[Limits]

  B --> D[Scheduling decision]

  B --> E[QoS class]

  C --> F[Cgroup limits]

  C --> G[OOMKilled risk]

  E --> H[Eviction priority]

```

| Тема           | Senior-понимание                                                             |
| -------------- | ---------------------------------------------------------------------------- |
| CPU request    | Scheduler reservation; влияет на bin-packing и autoscaling                   |
| CPU limit      | Throttling risk; может ухудшить latency                                      |
| Memory request | Scheduling + QoS                                                             |
| Memory limit   | OOMKilled при превышении cgroup limit                                        |
| QoS            | `Guaranteed`, `Burstable`, `BestEffort` влияют на eviction order             |
| JVM            | Heap должен учитывать container memory, metaspace, threads, direct buffers   |
| HikariCP       | Connection pool должен соответствовать DB capacity, а не числу Pod-ов наугад |

Пример базового подхода для Spring Boot:

```yaml

resources:

  requests:

    cpu: "500m"

    memory: "768Mi"

  limits:

    cpu: "1"

    memory: "1Gi"

env:

  - name: JAVA_TOOL_OPTIONS

    value: "-XX:MaxRAMPercentage=70 -XX:+ExitOnOutOfMemoryError"

```

---

## Probes and lifecycle

| Probe | Что означает | Ошибка |
| --- | --- | --- |
| `startupProbe` | App ещё стартует, liveness пока не убивает | Не использовать для slow Spring startup |
| `readinessProbe` | Можно ли давать traffic | Проверять только process alive, хотя downstream dead |
| `livenessProbe` | Нужно ли restart-ить container | Слишком агрессивная probe создаёт restart loop |

```mermaid

stateDiagram-v2

  [*] --> Pending

  Pending --> Running: containers started

  Running --> NotReady: readiness failed

  NotReady --> Ready: readiness ok

  Ready --> NotReady: readiness failed

  Running --> Restarting: liveness failed

  Restarting --> Running

  Running --> Terminating: delete/rollout/drain

  Terminating --> [*]

```

Senior rule: readiness controls traffic; liveness controls restart. Не смешивать их.

---

## Scaling

| Scaling type             | Что масштабирует                           | Когда использовать                               |
| ------------------------ | ------------------------------------------ | ------------------------------------------------ |
| HPA                      | Replicas                                   | HTTP APIs, workers, CPU/RPS/custom metrics       |
| VPA                      | Requests/limits recommendations or updates | Workload tuning, especially non-latency-critical |
| Cluster Autoscaler       | Nodes                                      | Когда pending Pods некуда schedule-ить           |
| KEDA                     | Event-driven scaling                       | Kafka lag, queue length, cron, external metrics  |
| Manual capacity planning | Headroom                                   | Critical production systems                      |

> [!warning] Autoscaling не лечит всё

> Если bottleneck в DB lock contention, hot partition, external dependency, bad cache или retry storm, увеличение Pod replicas может ухудшить ситуацию.

---

## Security map

```mermaid
mindmap
  root((Kubernetes Security))
    Identity
      ServiceAccount
      RBAC
      OIDC users

    Workload security
      Pod Security Standards
      SecurityContext
      Non-root user
      Read-only filesystem
      Drop capabilities

    Network
      NetworkPolicy
      Ingress TLS
      mTLS service mesh

    Secrets
      RBAC least privilege
      Encryption at rest
      External Secrets
      Rotation

    Supply chain
      Image scanning
      SBOM
      Signed images
      Admission policy

    Operations
      Audit logs
      Namespace isolation
      Break-glass access
```

Minimum production checklist:

- app runs as non-root;

- no privileged containers unless justified;

- read-only root filesystem where possible;

- resource requests/limits set;

- RBAC least privilege;

- NetworkPolicy for sensitive namespaces;

- image scanning + pinned image tags/digests;

- secrets outside Git;

- audit logs enabled;

- admission policy blocks unsafe workloads.

---

## Observability map

```mermaid
mindmap
  root((Kubernetes Observability))
    Logs
      Pod logs
      Previous container logs
      Structured JSON
      Correlation ID

    Metrics
      Node metrics
      Pod metrics
      Container metrics
      JVM metrics
      Business metrics

    Traces
      HTTP spans
      Messaging spans
      DB spans
      Trace ID propagation

    Events
      Kubernetes Events
      Scheduling failures
      Probe failures
      Image pull errors

    Alerts
      SLO burn rate
      CrashLoopBackOff
      Pending Pods
      OOMKilled
      5xx rate
      Latency

    Dashboards
      Cluster health
      Workload health
      Java service health
      Cost
```

Debugging без observability превращается в ручное гадание. Senior проектирует observability до incident, а не после.

---

## Debugging flow

```mermaid

flowchart TD

  A[Problem report] --> B[Scope: app, pod, service, ingress, cluster?]

  B --> C[kubectl get pods -o wide]

  C --> D[kubectl describe pod]

  D --> E{Pod phase/status}

  E -->|Pending| F[Scheduler/resources/taints/PVC]

  E -->|ImagePullBackOff| G[Image registry/secret/tag]

  E -->|CrashLoopBackOff| H[Logs previous container/env/config]

  E -->|Running NotReady| I[Readiness probe/app health/dependencies]

  E -->|Ready but no traffic| J[Service selectors/endpoints/ingress/networkpolicy]

  J --> K[Check Service EndpointSlice Ingress Controller logs]

  H --> L[Fix app/config/resources]

  I --> L

  F --> L

  G --> L

```

Golden commands:

```bash

kubectl get pods -n prod -o wide

kubectl describe pod <pod> -n prod

kubectl logs <pod> -n prod --previous

kubectl get events -n prod --sort-by=.lastTimestamp

kubectl get deploy,rs,pod,svc,ingress -n prod

kubectl get endpointslice -n prod -l kubernetes.io/service-name=<service>

kubectl rollout status deployment/<name> -n prod

kubectl rollout history deployment/<name> -n prod

kubectl top pods -n prod

kubectl auth can-i --list -n prod

```

---

## Java/Spring Boot on Kubernetes

| Concern       | Kubernetes side                             | Java/Spring side                           |
| ------------- | ------------------------------------------- | ------------------------------------------ |
| Startup       | `startupProbe`, image pull, init containers | slow classpath scan, migrations, warmup    |
| Readiness     | `readinessProbe`                            | `/actuator/health/readiness`               |
| Liveness      | `livenessProbe`                             | `/actuator/health/liveness`                |
| Shutdown      | `terminationGracePeriodSeconds`, preStop    | graceful shutdown, stop accepting traffic  |
| Memory        | requests/limits                             | heap, metaspace, direct memory, threads    |
| Config        | ConfigMap/Secret                            | property source order, reload behavior     |
| DB            | Service DNS, Secret, NetworkPolicy          | HikariCP, migrations, transaction timeouts |
| Observability | logs/metrics/traces stack                   | Actuator, Micrometer, OpenTelemetry        |

Recommended Spring Boot Actuator probes:

```yaml

management:

  endpoint:

    health:

      probes:

        enabled: true

  endpoints:

    web:

      exposure:

        include: health,prometheus,info

```

---

## Production deployment checklist

### Workload

- [ ] Deployment has stable labels and selectors.

- [ ] Image tag is immutable or digest-pinned.

- [ ] `replicas >= 2` for availability-critical services.

- [ ] requests/limits are set and tested.

- [ ] readiness/startup/liveness probes are configured correctly.

- [ ] graceful shutdown works.

- [ ] rolling update strategy is safe.

- [ ] PDB exists for critical services.

### Networking

- [ ] Service selector matches Pod labels.

- [ ] Service `targetPort` matches container port.

- [ ] EndpointSlice has ready endpoints.

- [ ] Ingress has correct `ingressClassName`.

- [ ] TLS certificate is valid and rotated.

- [ ] NetworkPolicy allows required traffic only.

### Config/Security

- [ ] ConfigMap/Secret changes trigger rollout when needed.

- [ ] Secrets are not in plain Git.

- [ ] RBAC is least privilege.

- [ ] app runs as non-root.

- [ ] no unnecessary capabilities.

- [ ] securityContext is set.

### Operations

- [ ] logs are structured.

- [ ] metrics are scraped.

- [ ] traces propagate correlation IDs.

- [ ] alerts are symptom/SLO-based.

- [ ] dashboards exist.

- [ ] rollback procedure is tested.

- [ ] runbook exists.

---

## Senior answer (30-60 секунд на собесе)

Kubernetes is a container orchestration platform based on declarative desired state and reconciliation loops. We describe objects such as Deployments, Services, ConfigMaps, Secrets and Ingresses through the API, and Kubernetes controllers continuously try to make the actual cluster match that desired state.

For a Java backend, I usually think in layers: Deployment manages replicas and rollout, Pod runs the container, probes define lifecycle and traffic readiness, Service provides stable internal routing, Ingress or Gateway exposes HTTP traffic, ConfigMaps and Secrets provide configuration, and observability tells us whether the system is healthy.

The production risks are usually not in creating a Pod, but in wrong resource requests, missing readiness, aggressive liveness probes, broken Service selectors, config updates without rollout, secrets in Git, no graceful shutdown, no rollback plan, weak RBAC and poor observability. Senior Kubernetes usage is about making deployments safe, debuggable, secure and operationally predictable.

---

## Production case

Симптом: после релиза `orders-api` пользователи периодически получали 502/504 через Ingress. Deployment был `Available=True`, Pod-ы были `Running`, но latency выросла, а часть запросов падала.

Исходные данные:

```bash

kubectl get deploy orders-api -n prod

kubectl get pods -l app=orders-api -n prod -o wide

kubectl get svc orders-api -n prod

kubectl get endpointslice -n prod -l kubernetes.io/service-name=orders-api

kubectl describe ingress orders-api -n prod

kubectl logs deploy/ingress-nginx-controller -n ingress-nginx

```

Что нашли:

- Deployment показывал `Available=True`, потому что хотя бы минимальное число Pod-ов было available.

- Readiness probe была слишком поверхностной: проверяла только `/actuator/health`, но не readiness group.

- Новые Pod-ы попадали в Service endpoints до прогрева connection pool и cache.

- Во время rollout старые Pod-ы быстро получали SIGTERM, но приложение не успевало завершить in-flight requests.

- Ingress controller отдавал 502/504, потому что upstream Pod уже terminating или ещё не готов.

Плохой фрагмент:

```yaml

readinessProbe:

  httpGet:

    path: /actuator/health

    port: 8080

  initialDelaySeconds: 5

  periodSeconds: 5

terminationGracePeriodSeconds: 10

```

Фикс:

```yaml

strategy:

  type: RollingUpdate

  rollingUpdate:

    maxUnavailable: 0

    maxSurge: 1



readinessProbe:

  httpGet:

    path: /actuator/health/readiness

    port: 8080

  initialDelaySeconds: 10

  periodSeconds: 5

  failureThreshold: 3



startupProbe:

  httpGet:

    path: /actuator/health/liveness

    port: 8080

  periodSeconds: 5

  failureThreshold: 30



livenessProbe:

  httpGet:

    path: /actuator/health/liveness

    port: 8080

  periodSeconds: 10

  failureThreshold: 3



terminationGracePeriodSeconds: 45

```

Spring Boot:

```yaml

server:

  shutdown: graceful

spring:

  lifecycle:

    timeout-per-shutdown-phase: 30s

management:

  endpoint:

    health:

      probes:

        enabled: true

```

Дополнительно:

- добавили `preStop` sleep на несколько секунд, чтобы endpoints успели обновиться;

- readiness стала учитывать DB/cache минимально, без тяжёлых deep checks;

- добавили SLO alert по 5xx и latency;

- добавили canary rollout для risky releases;

- проверили Ingress controller upstream timeout settings;

- добавили dashboard: rollout status, ready replicas, endpoint count, 5xx, p95/p99, JVM memory, GC pauses.

Root cause: Kubernetes objects были формально healthy, но lifecycle приложения был неправильно смоделирован. Система запускала traffic раньше готовности и убивала Pod-ы быстрее, чем приложение завершало запросы.

---

## Что упускают на Middle, но обязаны знать на Senior

1. `Running` не значит `Ready`. Container может быть жив, но не должен получать traffic.

2. Deployment не маршрутизирует traffic. Он управляет ReplicaSet/Pod rollout. Traffic идёт через Service/EndpointSlice/Ingress.

3. Service selector — частая single-character production авария. Если labels не совпали, endpoints пустые.

4. Ingress object без Ingress Controller ничего не делает. Controller-specific annotations могут полностью менять поведение.

5. Kubernetes не перезапускает Deployment при изменении ConfigMap/Secret. Нужен rollout trigger.

6. Liveness probe не должна проверять external dependencies агрессивно. Иначе зависимость положит весь workload через restart storm.

7. Requests влияют на scheduling и autoscaling. Limits могут создавать CPU throttling и OOMKilled.

8. HPA без корректных requests и метрик часто масштабирует неправильно.

9. `kubectl logs` без `--previous` теряет причину CrashLoopBackOff.

10. Production Kubernetes — это не только manifests. Это policies, observability, runbooks, rollback, capacity, security и cost.

---

## Типичные ошибки и антипаттерны

### 1. Нет readinessProbe

Плохо:

```yaml

containers:

  - name: api

    image: registry.example.com/api:1.0.0

```

Почему ломается: Pod может попасть в Service endpoints слишком рано. Spring Boot уже открыл порт, но migrations/cache/db pool ещё не готовы.

Лучше:

```yaml

readinessProbe:

  httpGet:

    path: /actuator/health/readiness

    port: 8080

```

---

### 2. Агрессивная livenessProbe

Плохо:

```yaml

livenessProbe:

  httpGet:

    path: /actuator/health

    port: 8080

  periodSeconds: 2

  failureThreshold: 1

```

Почему ломается: короткий GC pause, transient latency или downstream issue вызывает restart storm.

Лучше: использовать `startupProbe`, умеренные thresholds и liveness, которая проверяет только способность process восстановиться.

---

### 3. Service selector не совпадает с labels

Плохо:

```yaml

selector:

  app: order-api

```

А Pod labels:

```yaml

labels:

  app: orders-api

```

Симптом:

```bash

kubectl get endpointslice -l kubernetes.io/service-name=orders-api

# empty endpoints

```

---

### 4. CPU limit вызывает throttling

Плохо:

```yaml

resources:

  requests:

    cpu: 100m

    memory: 512Mi

  limits:

    cpu: 200m

    memory: 512Mi

```

Почему ломается: JVM получает мало CPU, latency растёт, HPA может реагировать поздно, liveness/readiness начинают flapping.

---

### 5. Secret обновили, Pod-ы не перезапустились

Плохо: ожидать, что env var изменится внутри running JVM.

Фикс:

```bash

kubectl rollout restart deployment/orders-api -n prod

```

Или Helm checksum annotation.

---

### 6. Миграции запускаются в каждом Pod

Плохо: каждый replica одновременно пытается выполнять Flyway/Liquibase migrations.

Лучше: отдельный `Job` перед rollout или controlled migration strategy.

---

### 7. Нет rollback strategy

Плохо: деплоить latest image без rollout history, immutable tags и метрик.

Лучше:

```bash

kubectl rollout undo deployment/orders-api -n prod

kubectl rollout status deployment/orders-api -n prod --timeout=5m

```

---

## Практика руками

1. Создай Deployment с 3 replicas и Service. Измени label в Service selector так, чтобы endpoints стали пустыми. Найди проблему через `kubectl get endpointslice`.

2. Сделай Spring Boot/HTTP demo с readinessProbe. Заставь readiness fail и проверь, что Pod остаётся Running, но исчезает из endpoints.

3. Настрой livenessProbe слишком агрессивно и получи restart loop. Потом исправь через `startupProbe` и нормальные thresholds.

4. Обнови image Deployment и посмотри `ReplicaSet` history: `kubectl rollout history`, `kubectl get rs`.

5. Сделай ConfigMap через env var, измени ConfigMap и проверь, что env в running Pod не обновился.

6. Сделай Ingress с неправильным `ingressClassName` и проверь, что controller его не подхватил.

7. Создай Pod без requests и сравни QoS class с Pod, где requests=limits.

8. Сымитируй CrashLoopBackOff и найди старые логи через `kubectl logs --previous`.

9. Настрой HPA на CPU и посмотри, как requests влияют на scaling behavior.

10. Напиши runbook: `502 from Ingress → check ingress → service → endpoints → readiness → pod logs`.

---

## Interview questions

1. Что такое desired state в Kubernetes?

2. Чем Pod отличается от container?

3. Почему обычно не создают Pod напрямую в production?

4. Чем Deployment отличается от ReplicaSet?

5. Как работает rolling update?

6. Что делает Service?

7. Почему Service может не иметь endpoints?

8. Что такое EndpointSlice?

9. Зачем нужен Ingress Controller?

10. Чем readiness отличается от liveness?

11. Когда нужна startupProbe?

12. Что произойдёт при OOMKilled?

13. Как requests отличаются от limits?

14. Что такое QoS class?

15. Как HPA принимает решение о scaling?

16. Почему ConfigMap update не всегда меняет поведение приложения?

17. Почему Secret base64 не безопасен сам по себе?

18. Как debug-ить CrashLoopBackOff?

19. Как debug-ить 502 через Ingress?

20. Какие production risks есть у Kubernetes для Java backend?

---

## 50 follow-up questions

1. Что именно хранится в etcd?

2. Почему API server — единственная точка записи Kubernetes state?

3. Чем declarative apply отличается от imperative create?

4. Что такое reconciliation loop?

5. Как Deployment controller связан с ReplicaSet controller?

6. Почему selector Deployment immutable?

7. Что будет, если изменить labels так, что Service потеряет endpoints?

8. Как Pod получает IP?

9. Как Service ClusterIP маршрутизирует traffic?

10. Чем kube-proxy mode отличается от eBPF dataplane?

11. Что такое headless Service?

12. Когда нужен StatefulSet?

13. Почему StatefulSet не делает database production-ready?

14. Что такое DaemonSet use case?

15. Чем Job отличается от Deployment worker?

16. Что значит CrashLoopBackOff?

17. Почему нужны `kubectl logs --previous`?

18. Что значит ImagePullBackOff?

19. Как проверить imagePullSecret?

20. Что значит Pod Pending?

21. Как taints/tolerations влияют на scheduling?

22. Как nodeSelector отличается от nodeAffinity?

23. Что такое topology spread constraints?

24. Почему readiness should not be too deep?

25. Почему liveness should not depend on DB?

26. Как graceful shutdown связан с readiness?

27. Что делает preStop hook?

28. Почему terminationGracePeriodSeconds важен?

29. Как PDB влияет на node drain?

30. Почему PDB может заблокировать cluster upgrade?

31. Как HPA считает CPU utilization?

32. Почему requests важны для HPA?

33. Что такое VPA eviction mode?

34. Когда нужен KEDA?

35. Что будет при memory limit превышении?

36. Почему CPU limit может вызвать latency spikes?

37. Как JVM видит container limits?

38. Что учитывать кроме heap в memory limit?

39. Почему connection pool на каждый Pod может положить DB?

40. Что такое NetworkPolicy default deny?

41. Почему Ingress annotations vendor-specific?

42. Чем Ingress отличается от Gateway API?

43. Как TLS certificate попадает в Ingress?

44. Что такое cert-manager?

45. Как Secret может утечь через RBAC?

46. Почему `create pod` опасен рядом с secrets?

47. Что такое admission controller?

48. Как GitOps меняет Kubernetes workflow?

49. Какие метрики нужны для service SLO?

50. Как объяснить production incident через Kubernetes object chain?

---

## Шпаргалка на 30 секунд

- Kubernetes = desired state + reconciliation через API objects и controllers.

- Pod = минимальная единица запуска, Deployment = rollout/stateless replicas, Service = stable network access, Ingress = L7 routing через controller.

- `Running` ≠ `Ready`; readiness управляет traffic, liveness управляет restart.

- ConfigMap/Secret update сам не делает rollout; env не обновляется без restart.

- Service routing зависит от selectors и EndpointSlice.

- Production Kubernetes требует resources, probes, graceful shutdown, rollback, RBAC, secrets management, observability и runbooks.

---

## Что почитать дальше

1. [Kubernetes Docs — Concepts](https://kubernetes.io/docs/concepts/) — официальный обзор Kubernetes abstractions: cluster, nodes, pods, controllers, networking, configuration.

2. [Kubernetes Docs — Cluster Architecture](https://kubernetes.io/docs/concepts/architecture/) — control plane, worker nodes и компоненты кластера.

3. [Kubernetes Docs — Workloads](https://kubernetes.io/docs/concepts/workloads/) — Pods и workload resources: Deployment, StatefulSet, DaemonSet, Job.

4. [Kubernetes Docs — Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) — rollout, ReplicaSet, selectors, update strategy.

5. [Kubernetes Docs — Services, Load Balancing, and Networking](https://kubernetes.io/docs/concepts/services-networking/) — Service, Ingress, EndpointSlice, DNS, NetworkPolicy.

6. [Kubernetes Docs — Ingress Controllers](https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/) — почему Ingress требует controller и как выбирать `ingressClassName`.

7. [Kubernetes Docs — ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/) — ConfigMap behavior, immutable mode и consumption patterns.

8. [Kubernetes Docs — Secrets](https://kubernetes.io/docs/concepts/configuration/secret/) — Secret types, security caveats, usage as env/volume.

9. [Kubernetes Docs — Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) — requests, limits, CPU/memory behavior.

10. [Kubernetes Docs — Pod QoS](https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/) — `Guaranteed`, `Burstable`, `BestEffort` и eviction behavior.

11. [Kubernetes Docs — Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/) — probes и lifecycle.

12. [Kubernetes Docs — Debug Running Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/) — `kubectl exec`, ephemeral containers и debug workflow.

13. [Kubernetes Docs — kubectl debug](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_debug/) — reference по debug sessions для workloads и nodes.

14. [Kubernetes Blog — Configuration Good Practices](https://kubernetes.io/blog/2025/11/25/configuration-good-practices/) — практики группировки manifests и управления конфигурацией.

---

## Недостающие смежные темы

- [[11_Docker_Kubernetes_DevOps/Kubernetes Deployment Service Ingress|Kubernetes Deployment Service Ingress]] — детальный разбор Deployment/Service/Ingress lifecycle, YAML и debugging.

- [[11_Docker_Kubernetes_DevOps/Kubernetes Debugging|Kubernetes Debugging]] — пошаговый troubleshooting Pods, Services, Ingress, resources, DNS, NetworkPolicy.

- [[11_Docker_Kubernetes_DevOps/Kubernetes ConfigMap Secret|Kubernetes ConfigMap Secret]] — propagation model, secret rotation, checksum annotations, GitOps secrets.

- [[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]] — readiness/liveness/startup для Java/Spring Boot.

- Kubernetes Resources QoS HPA — requests, limits, QoS, HPA/VPA/KEDA и JVM memory.

- Kubernetes Security RBAC NetworkPolicy — ServiceAccount, RBAC, Pod Security Standards, NetworkPolicy, admission.

- Kubernetes Storage StatefulSet — PVC, PV, StorageClass, StatefulSet, backup/restore.

- [[11_Docker_Kubernetes_DevOps/Helm Basics|Helm Basics]] — templates, values, release history, rollback, checksum annotation.

- [[11_Docker_Kubernetes_DevOps/CI CD for Java|CI CD for Java]] — build image, scan, push, deploy, rollback, GitOps.

- [[12_Observability_Production/Observability Master Map|Observability Master Map]] — metrics/logs/traces/events/alerts for Kubernetes and Java.

- [[11_Docker_Kubernetes_DevOps/Docker Production Images|Docker Production Images]] — non-root, distroless, image layers, SBOM, reproducibility.
