---
type: skill
area: Tooling
level: senior
status: weak
current_score: 1
target_score: 4
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - tooling
related:
---

  - "[[13_IntelliJ_Tooling_Debug/IntelliJ Debugging Master Map|IntelliJ Debugging Master Map]]"

  - "[[13_IntelliJ_Tooling_Debug/Breakpoints Advanced|Breakpoints Advanced]]"

  - "[[13_IntelliJ_Tooling_Debug/Debugger Watches and Frames|Debugger Watches and Frames]]"

  - "[[13_IntelliJ_Tooling_Debug/Evaluate Expression|Evaluate Expression]]"

  - "[[13_IntelliJ_Tooling_Debug/Maven Gradle Debug|Maven Gradle Debug]]"

  - "Spring Boot Debugging"

  - "[[11_Docker_Kubernetes_DevOps/Docker Production Images|Docker Production Images]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Debugging|Kubernetes Debugging]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Deployment Service Ingress|Kubernetes Deployment Service Ingress]]"

  - "[[11_Docker_Kubernetes_DevOps/Linux Networking TLS|Linux Networking TLS]]"

  - "[[05_JVM_Performance_Debug/Thread Dump Analysis|JVM Thread Dump]]"

  - "JFR Async Profiler"

  - "[[12_Observability_Production/Production Debugging Master Map|Production Debugging Master Map]]"

  - "[[12_Observability_Production/Correlation ID Trace ID|Correlation ID Trace ID]]"

---

# Remote Debug Java

## TL;DR

Remote debugging Java — это подключение debugger-а IntelliJ IDEA к JVM, которая работает вне обычной локальной debug-конфигурации: в другом process, Docker container, Kubernetes Pod, VM, CI runner или remote host.

Стандартный HotSpot-вариант запуска target JVM:

```bash

java \

  -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=127.0.0.1:5005 \

  -jar app.jar

```

IntelliJ IDEA:

```text

Run

→ Edit Configurations

→ Add New Configuration

→ Remote JVM Debug

→ Debugger mode: Attach to remote JVM

→ Host: 127.0.0.1

→ Port: 5005

→ Use module classpath: нужный module

```

Ключевая модель:

```text

Target JVM server=y

→ JVM слушает

→ IntelliJ подключается



Target JVM server=n

→ IntelliJ слушает

→ JVM подключается

```

Основные параметры JDWP:

```text

transport=dt_socket

server=y | n

suspend=y | n

address=host:port

```

Production-safe default:

```text

не публиковать JDWP напрямую

→ bind к loopback/private interface

→ SSH tunnel или kubectl port-forward

→ dedicated debug instance

→ conditional/non-suspending breakpoints

→ короткое debug window

→ удалить JDWP после расследования

```

Критические риски:

- JDWP — privileged control channel к JVM;

- debugger может читать memory, variables и secrets;

- Evaluate Expression может выполнять Java-код;

- Set Value меняет live state;

- Suspend All удерживает locks, transactions и connections;

- breakpoint может сорвать readiness/liveness и вызвать restart;

- source может не совпадать с deployed bytecode;

- при нескольких replicas можно подключиться не к тому Pod;

- в Docker `EXPOSE 5005` не публикует port;

- в Kubernetes debug port не должен становиться NodePort/Ingress;

- обычный remote attach требует, чтобы target JVM была запущена с JDWP agent либо поддерживала отдельный attach-механизм.

---

## Mental model

Remote debug состоит из четырёх независимых слоёв:

```text

1. Target process

2. JDWP transport

3. Network path

4. Local source and classpath

```

### Target process

Нужная JVM действительно выполняет проблемный code.

### JDWP transport

JVM стартовала с debug agent и либо слушает port, либо подключается к debugger.

### Network path

Между IDEA и JVM существует маршрут:

```text

direct TCP

SSH tunnel

Docker port mapping

kubectl port-forward

VPN/private network

```

### Source and classpath

IDEA открыла source именно той версии class-а, которая загружена target JVM.

Если сломан любой слой, breakpoint не сработает.

```mermaid

flowchart LR

  A[IntelliJ source] --> B[Remote JVM Debug config]

  B --> C[Local endpoint]

  C --> D[SSH Docker Kubernetes tunnel]

  D --> E[JDWP endpoint]

  E --> F[Target JVM]

  F --> G[Loaded bytecode]

```

> [!warning] Главный диагностический вопрос

> Не «почему IntelliJ не ловит breakpoint», а «совпадают ли target process, JDWP endpoint, network path и loaded bytecode».

---

## Как устроена Java debugging architecture

Java Platform Debugger Architecture состоит из нескольких уровней:

```text

JVM TI

→ JDWP

→ JDI

→ IntelliJ Java Debugger

```

Упрощённо:

- **JVMTI** — native interface внутри target VM для tooling;

- **JDWP** — wire protocol между target VM и debugger;

- **JDI** — Java API, через который debugger управляет target VM;

- **IntelliJ IDEA** — UI и debugger logic поверх JDI/JDWP.

```mermaid

flowchart LR

  A[IntelliJ Debugger] --> B[JDI]

  B --> C[JDWP transport]

  C --> D[JDWP agent]

  D --> E[JVMTI]

  E --> F[Target JVM]

```

Remote debugging не означает удалённое копирование source. Target JVM выполняет bytecode, а IDEA сопоставляет его с локальными source files.

---

## JDWP options

Базовый syntax:

```bash

-agentlib:jdwp=option1=value1,option2=value2

```

Типовой вариант:

```bash

-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=127.0.0.1:5005

```

### `transport=dt_socket`

TCP socket transport.

Подходит для:

- localhost;

- remote host;

- Docker;

- Kubernetes;

- SSH tunnel;

- VPN.

На Windows исторически существует shared-memory transport, но `dt_socket` является переносимым выбором для remote debugging.

### `server=y`

Target JVM выступает server и слушает connection.

```bash

-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=127.0.0.1:5005

```

IntelliJ:

```text

Debugger mode: Attach to remote JVM

Host: 127.0.0.1

Port: 5005

```

```mermaid

sequenceDiagram

  participant IDEA

  participant JVM

  JVM->>JVM: Listen on JDWP port

  IDEA->>JVM: Connect

  JVM-->>IDEA: Debug session

```

Это самый распространённый режим.

### `server=n`

Target JVM выступает client и сама подключается к debugger.

```bash

-agentlib:jdwp=transport=dt_socket,server=n,suspend=y,address=debug-host:5005

```

IntelliJ:

```text

Debugger mode: Listen to remote JVM

Local port: 5005

```

```mermaid

sequenceDiagram

  participant IDEA

  participant JVM

  IDEA->>IDEA: Listen on port

  JVM->>IDEA: Connect outward

  IDEA-->>JVM: Debug session

```

Полезно, если:

- target за NAT;

- inbound connection запрещён;

- debugger доступен target host;

- JVM может установить outbound connection;

- нужно заранее запустить listener IDEA.

Нужно защитить listener и не публиковать его широко.

### `suspend=y`

JVM останавливается до загрузки/исполнения main application code и ждёт debugger.

```bash

-agentlib:jdwp=transport=dt_socket,server=y,suspend=y,address=127.0.0.1:5005

```

Использовать для:

- startup bug;

- early Spring initialization;

- static initializer;

- agent/bootstrap issue;

- application exits слишком быстро;

- breakpoint в `main`.

Риск:

```text

JVM выглядит зависшей

```

В container/orchestrator:

- startup probe может fail;

- deployment может не стать Ready;

- restart policy может убить process;

- service rollout зависнет.

### `suspend=n`

Application запускается сразу:

```bash

-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=127.0.0.1:5005

```

Использовать для:

- long-running service;

- attach later;

- Kubernetes/Docker;

- debugging request path.

Если нужный code выполнится до attach, breakpoint его уже не поймает.

### `address`

Примеры:

```text

127.0.0.1:5005

localhost:5005

*:5005

10.0.1.25:5005

5005

```

Смысл и defaults могут зависеть от JDK version и platform. Для security лучше указывать interface явно.

#### Local process

```text

address=127.0.0.1:5005

```

#### Container

Чтобы process слушал container network interface:

```text

address=*:5005

```

Затем publish только на host loopback:

```text

127.0.0.1:5005:5005

```

#### Remote private host

Лучше:

```text

address=127.0.0.1:5005

```

и SSH tunnel.

> [!danger] `address=*:5005`

> Означает широкий bind внутри network namespace. Без firewall/port mapping isolation JDWP может стать доступным другим hosts.

---

## Debugger mode matrix

| Target JVM  | IntelliJ mode            | Кто слушает           |
| ----------- | ------------------------ | --------------------- |
| `server=y`  | Attach to remote JVM     | Target JVM            |
| `server=n`  | Listen to remote JVM     | IntelliJ              |
| `suspend=y` | Любой согласованный mode | Target ждёт session   |
| `suspend=n` | Attach later             | App продолжает работу |

Несовпадение:

```text

JVM server=y

IDEA Listen mode

```

означает, что обе стороны слушают и никто не подключается.

Или:

```text

JVM server=n

IDEA Attach mode

```

обе стороны пытаются подключиться.

---

## Первый local remote-debug workflow

### 1. Собрать JAR

Maven:

```bash

./mvnw clean package

```

Gradle:

```bash

./gradlew clean bootJar

```

### 2. Запустить вручную с JDWP

```bash

java \

  -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=127.0.0.1:5005 \

  -jar build/libs/orders.jar

```

### 3. Создать IntelliJ configuration

```text

Run

→ Edit Configurations

→ Alt+Insert

→ Remote JVM Debug

```

Заполнить:

```text

Name: Remote orders local

Debugger mode: Attach to remote JVM

Host: localhost

Port: 5005

Use module classpath: orders-service

```

### 4. Поставить breakpoint

```java

@GetMapping("/{id}")

OrderResponse get(@PathVariable String id) {

    // breakpoint

}

```

### 5. Подключиться

```text

Shift+F9

```

### 6. Вызвать endpoint

```bash

curl http://localhost:8080/api/orders/ORD-918

```

---

## `Use module classpath`

Remote JVM Debug configuration просит выбрать module classpath.

Это помогает IDEA:

- разрешать classes;

- находить source;

- вычислять expressions;

- сопоставлять libraries;

- использовать Spring debugger context.

Выбрать module, который соответствует deployed application.

Ошибка:

```text

Use module classpath: root aggregator

```

когда code находится в `orders-service`.

Симптомы:

- breakpoint hollow/invalid;

- class not found в Evaluate;

- source navigation идёт не туда;

- Spring-aware features отсутствуют;

- library source mismatch.

---

## Source and bytecode matching

Remote debugger не загружает local source в target JVM. Он получает:

- class name;

- method;

- bytecode location;

- line table;

- local variable table;

- runtime values.

IDEA использует local source для отображения.

```mermaid

flowchart LR

  A[Local source commit A] --> C[IntelliJ]

  B[Remote bytecode commit B] --> D[Remote JVM]

  C <-. line mapping .-> D

```

Если A не равен B:

- breakpoint смещается;

- line не executable;

- Variables отсутствуют;

- stepping прыгает;

- Evaluate expression компилируется против другой signature;

- wrong business conclusion.

### Проверить deployed version

Использовать:

```text

Git commit in actuator info

build version

Docker image digest

JAR manifest

startup log

artifact checksum

deployment annotation

SBOM or provenance

```

Открыть в IDEA checkout exact commit или source artifact.

---

## Debug information в class files

Для хорошего debugging compiler должен сохранять:

- line number table;

- source file;

- local variable table;

- parameter names в нужных scenarios.

Без debug information:

- breakpoint только на ограниченных locations;

- locals недоступны;

- stepping хуже;

- source mapping неполное.

Obfuscation/shrinking может:

- переименовать classes/methods;

- изменить line tables;

- удалить locals;

- inline code.

Нужны mapping files соответствующего tool.

---

## IntelliJ Attach to Process

Для local или доступного process:

```text

Run

→ Attach to Process

```

Плюсы:

- не всегда нужно вручную создавать configuration;

- выбор process по command line;

- local JVM detection;

- быстрое подключение к process, который поддерживает attach.

Ограничения:

- remote/container permissions;

- JDK attach mechanism;

- different user;

- PID namespace;

- `-XX:+DisableAttachMechanism`;

- stripped/minimal runtime;

- security policy;

- process может не показываться.

Стандартный предсказуемый remote workflow — запуск JVM с JDWP option.

---

## Docker

### Dockerfile debug stage

```dockerfile

FROM eclipse-temurin:21-jre AS runtime

WORKDIR /app

COPY app.jar app.jar

ENTRYPOINT ["java", "-jar", "app.jar"]



FROM runtime AS development

EXPOSE 8080 5005

ENTRYPOINT [

  "java",

  "-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005",

  "-jar",

  "app.jar"

]

```

Использовать отдельный development/debug stage, а production image не должен автоматически открывать JDWP.

> [!note] `EXPOSE`

> Это metadata/documentation о container port. Оно не публикует port на host.

### Docker run

```bash

docker run --rm \

  -p 8080:8080 \

  -p 127.0.0.1:5005:5005 \

  orders-app:debug

```

Почему:

```text

container JDWP: *:5005

host publication: 127.0.0.1:5005

```

Remote hosts не должны получать прямой доступ к JDWP.

### `JAVA_TOOL_OPTIONS`

```bash

docker run --rm \

  -e JAVA_TOOL_OPTIONS="-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005" \

  -p 127.0.0.1:5005:5005 \

  orders-app

```

Плюсы:

- не менять entrypoint;

- быстрый debug variant.

Риски:

- variable влияет на все Java processes в container;

- duplicate JDWP agent;

- production deployment случайно наследует option.

Лучше явный debug profile/deployment.

### Docker Compose

```yaml

services:

  orders:

    image: orders-app:debug

    ports:

      - "8080:8080"

      - "127.0.0.1:5005:5005"

    environment:

      JAVA_TOOL_OPTIONS: >-

        -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005

```

Если container запускает несколько JVM:

- port 5005 может принадлежать не нужному process;

- нужен отдельный port для каждого process;

- sidecar/agent process не target application.

### Docker troubleshooting

#### Connection refused

Проверить:

```bash

docker ps

docker port <container>

docker logs <container>

docker exec <container> sh -c 'cat /proc/1/cmdline | tr "\0" " "'

```

Внутри container:

```bash

ss -lntp

```

На host:

```bash

nc -vz 127.0.0.1 5005

```

#### Port published, но JVM слушает container loopback

Плохо:

```text

address=127.0.0.1:5005

```

Docker DNAT направляет traffic на container interface, но JVM принимает только container loopback.

Для local container development:

```text

JVM address=*:5005

host publish=127.0.0.1:5005:5005

```

---

## Kubernetes

### Не создавать public Service для JDWP

Плохо:

```yaml

kind: Service

spec:

  type: NodePort

  ports:

    - port: 5005

```

JDWP не должен идти через:

- public LoadBalancer;

- Ingress;

- public NodePort;

- shared service mesh route без необходимости.

Лучше:

```text

Pod-local listener

→ kubectl port-forward

→ localhost IntelliJ

```

### Debug Deployment variant

```yaml

apiVersion: apps/v1

kind: Deployment

metadata:

  name: orders-debug

spec:

  replicas: 1

  selector:

    matchLabels:

      app: orders-debug

  template:

    metadata:

      labels:

        app: orders-debug

    spec:

      containers:

        - name: orders

          image: registry.example.com/orders:a1b2c3d

          env:

            - name: JAVA_TOOL_OPTIONS

              value: >-

                -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005

          ports:

            - name: http

              containerPort: 8080

            - name: jdwp

              containerPort: 5005

```

`containerPort` тоже не публикует port за пределы Pod network.

### Port-forward exact Pod

```bash

kubectl -n orders get pods -l app=orders-debug

```

```bash

kubectl -n orders \

  port-forward pod/orders-debug-7c8d9f-abcde \

  5005:5005

```

IntelliJ:

```text

Host: localhost

Port: 5005

```

Почему exact Pod лучше:

- deployment с несколькими replicas может выбрать случайный Pod;

- selected Pod должен совпадать с request traffic;

- при Pod restart port-forward завершается;

- rollout меняет Pod name.

### Направить request в debug Pod

Если обычный Service балансирует по нескольким Pods, breakpoint может не срабатывать.

Варианты:

- dedicated debug Deployment + отдельный ClusterIP/port-forward HTTP;

- route по header/cookie через service mesh;

- direct HTTP port-forward к exact Pod.

Пример одновременно forward HTTP и JDWP:

```bash

kubectl -n orders port-forward \

  pod/orders-debug-7c8d9f-abcde \

  18080:8080 \

  5005:5005

```

Request:

```bash

curl http://localhost:18080/api/orders/ORD-918

```

Теперь request гарантированно попадает в attached Pod.

### `suspend=y` и probes

Если JVM ждёт debugger до startup:

```text

suspend=y

```

то HTTP probes не отвечают.

Нужно:

- dedicated debug Pod;

- изменить startup probe;

- достаточный failure threshold;

- attach до probe timeout;

- не использовать на normal rollout.

### Pod restart

Port-forward disconnect причины:

- rollout;

- OOMKilled;

- liveness restart;

- eviction;

- node drain;

- manual delete;

- container crash.

Проверить:

```bash

kubectl -n orders describe pod <pod>

kubectl -n orders logs <pod> --previous

kubectl -n orders get events --sort-by=.metadata.creationTimestamp

```

После restart:

- новый process;

- новый debugger session;

- возможно новый Pod name;

- previous in-memory state потеряно.

### Ephemeral containers

Ephemeral container полезен для network/process diagnostics, но он не превращает уже запущенную JVM автоматически в JDWP target.

Стандартный JDWP agent обычно настраивается при startup target JVM.

Проблемы attach из sidecar/ephemeral container:

- PID namespace visibility;

- permissions;

- same user;

- JDK tooling отсутствует;

- attach mechanism disabled;

- target filesystem/runtime mismatch.

Для надёжного remote debugging лучше запустить dedicated debug Pod с JDWP с самого начала.

---

## SSH tunnel

Remote host:

```text

JVM listens 127.0.0.1:5005

```

Local command:

```bash

ssh -N \

  -L 5005:127.0.0.1:5005 \

  app-user@server.example.com

```

IntelliJ:

```text

localhost:5005

```

```mermaid

flowchart LR

  A[IntelliJ localhost 5005] --> B[SSH encrypted tunnel]

  B --> C[Remote loopback 5005]

  C --> D[Target JVM]

```

Преимущества:

- JDWP не опубликован;

- SSH authentication/encryption;

- firewall может разрешать только SSH;

- access audit через bastion.

### Bastion/jump host

```bash

ssh -N \

  -J developer@bastion.example.com \

  -L 5005:127.0.0.1:5005 \

  app-user@private-app.example.internal

```

Если local 5005 занят:

```bash

ssh -N -L 5505:127.0.0.1:5005 app-user@server

```

IntelliJ:

```text

localhost:5505

```

---

## Reverse connection

Если target не принимает inbound connections, использовать:

IntelliJ:

```text

Listen to remote JVM

Port: 5005

```

Target:

```bash

java \

  -agentlib:jdwp=transport=dt_socket,server=n,suspend=n,address=developer-vpn-ip:5005 \

  -jar app.jar

```

Требования:

- target resolve-ит debugger host;

- outbound firewall разрешает port;

- IDEA listener доступен;

- listener защищён;

- address не указывает target localhost ошибочно.

В Kubernetes reverse connection чаще сложнее, чем `kubectl port-forward`.

---

## Spring Boot

### Direct JAR

```bash

java \

  -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=127.0.0.1:5005 \

  -jar orders-service.jar

```

### Maven

```bash

MAVEN_OPTS='-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=127.0.0.1:5005' \

./mvnw spring-boot:run

```

Осторожно: options могут относиться к Maven JVM, а не к forked application JVM, в зависимости от plugin configuration.

Нужно проверить process command line и plugin fork behavior.

### Gradle

```bash

./gradlew bootRun --debug-jvm

```

`bootRun` обычно основан на `JavaExec` и запускает debug JVM на port 5005.

### Spring remote debugger features

При правильном module classpath и plugin support IDEA может показывать:

- Spring beans;

- resolved properties;

- injected dependencies;

- transaction information;

- Spring-aware Evaluate Expression;

- database context.

Это не отменяет side effects: вызов bean method в evaluator является реальным вызовом remote application.

### Spring DevTools и restart classloader

`spring-boot-devtools` использует restart behavior/classloader.

Симптомы:

- duplicate class identity;

- breakpoint в old class;

- source/classloader confusion;

- remote session attached, но restarted app uses new classloader;

- stale beans.

Для remote investigation лучше понимать, включён ли DevTools, и при необходимости использовать clean restart.

---

## Maven и Gradle forked JVM

Remote debug должен подключаться к process, который исполняет target code.

### Maven Surefire

```bash

./mvnw -Dmaven.surefire.debug test

```

### Maven Failsafe

```bash

./mvnw -Dmaven.failsafe.debug verify

```

### Gradle Test

```bash

./gradlew test --debug-jvm

```

### Gradle JavaExec

```bash

./gradlew run --debug-jvm

```

Build process и forked test/application JVM — разные targets.

---

## Multiple JVM processes

На host/container могут работать:

```text

application JVM

test worker

Gradle daemon

Maven process

compiler daemon

sidecar Java agent

migration job

```

Проверить:

```bash

jps -lv

ps -ef | grep java

```

Container:

```bash

docker top <container>

```

Target identify по:

- main class/JAR;

- PID;

- command line;

- port;

- JVM system properties;

- application version;

- process start time.

---

## Breakpoints в remote session

Поддерживаются:

- line;

- method;

- field watchpoint;

- exception;

- conditional;

- logpoint;

- instance/class/caller filters;

- pass count;

- dependent breakpoints.

Но remote cost выше:

- network round trips;

- production traffic;

- hot code;

- many threads;

- larger blast radius.

### Remote-safe breakpoint

Предпочтительно:

```text

Condition:

"ORD-918".equals(orderId)



Suspend:

Thread



Evaluate and log:

minimal values



Remove once hit:

enabled

```

Плохо:

```text

No condition

Suspend All

Controller shared by all traffic

Complex repository call in condition

```

### Conditional breakpoint by correlation ID

```java

"debug-ord-918".equals(

    org.slf4j.MDC.get("correlationId")

)

```

Проблемы:

- MDC may be missing;

- async context loss;

- method overhead;

- different thread.

Лучше также route exact request к exact debug instance.

---

## Frames, Watches, Evaluate

Remote session даёт:

- threads;

- frames;

- variables;

- watches;

- Evaluate Expression;

- Set Value;

- Mark Object;

- async stack traces при поддержке.

Но:

```text

IDEA console при attach обычно не получает stdout/stderr application.

```

Logs нужно смотреть отдельно:

```bash

kubectl logs

docker logs

journalctl

centralized logging

```

### Evaluate Expression risk

Следующие calls реально выполняются remote:

```java

repository.findById(id)

entityManager.flush()

paymentClient.capture(id)

kafkaTemplate.send(...)

cache.clear()

```

Даже getter может:

- инициировать lazy SQL;

- вызвать network;

- mutate cache;

- взять lock.

Production remote debug должен иметь read-only diagnostic intent.

---

## HotSwap / reload modified classes

IntelliJ может reload изменённые classes в debug session, если runtime поддерживает change.

Обычно проще менять method bodies.

Ограничения стандартного HotSwap:

- новые fields;

- удалённые methods;

- hierarchy changes;

- schema changes;

- annotations/framework metadata;

- Spring bean recreation;

- already created objects;

- static state.

Remote HotSwap risk:

- process больше не соответствует deployed artifact;

- second replica не обновлена;

- restart потеряет patch;

- incident evidence искажается;

- source/bytecode drift усиливается.

Production default:

```text

не HotSwap-ить fix

→ воспроизвести локально

→ build immutable artifact

→ normal deployment

```

---

## Attach output и logs

При remote attach IntelliJ показывает debugger events, но application output остаётся там, где process был запущен.

Docker:

```bash

docker logs -f orders

```

Kubernetes:

```bash

kubectl -n orders logs -f pod/orders-debug-... -c orders

```

Systemd:

```bash

journalctl -u orders.service -f

```

Correlate:

```text

breakpoint thread

correlation ID

trace ID

timestamp

pod/process ID

```

---

## Network diagnostics

### Is port listening?

Linux target:

```bash

ss -lntp | grep 5005

```

Alternative:

```bash

lsof -iTCP:5005 -sTCP:LISTEN

```

### Local endpoint

```bash

nc -vz localhost 5005

```

### SSH tunnel verbose

```bash

ssh -vvv -N -L 5005:127.0.0.1:5005 host

```

### Kubernetes

```bash

kubectl -n orders port-forward pod/<pod> 5005:5005 -v=6

```

### Docker

```bash

docker port <container> 5005

```

---

## Common errors

### Connection refused

Означает, что TCP endpoint активно отклонил connection.

Проверить:

- JVM запущена с JDWP;

- правильный process;

- port;

- bind interface;

- container mapping;

- port-forward active;

- Pod жив;

- `server=y`;

- local tunnel.

### Connection timed out

Проверить:

- firewall;

- routing;

- VPN;

- security group;

- wrong IP;

- target only private;

- SSH tunnel;

- Kubernetes RBAC/API connectivity.

Timeout обычно network path, а не breakpoint issue.

### Handshake failed

Причины:

- подключение к HTTP/application port вместо JDWP;

- proxy/service mesh изменяет bytes;

- TLS terminator;

- port занят другим service;

- non-JDWP process.

JDWP port не является HTTP.

### Address already in use

```text

ERROR: transport error 202: bind failed

```

Проверить:

```bash

ss -lntp | grep 5005

```

Причины:

- previous JVM;

- another process;

- two JVMs in one container;

- debug property duplicated;

- local port-forward conflict.

### JVM ждёт и кажется зависшей

Console:

```text

Listening for transport dt_socket at address: 5005

```

Причина:

```text

suspend=y

```

Подключить debugger или изменить на `suspend=n`.

---

## Breakpoint не срабатывает

### Checklist

1. Debug session connected?

2. Breakpoint enabled?

3. Breakpoint verified/solid?

4. Correct class loaded?

5. Correct source commit?

6. Correct module classpath?

7. Request попал в exact process/Pod?

8. Method already executed?

9. Condition true?

10. Code optimized/generated?

11. Another debugger already attached?

12. HotSwap/restart changed classloader?

13. Wrong replica?

14. Line executable?

### Hollow breakpoint

Возможные причины:

- class not loaded;

- no executable bytecode на line;

- source mismatch;

- no line debug info;

- wrong classloader/module;

- breakpoint rejected.

Поставить breakpoint на method entry или соседнюю executable line для диагностики.

### Request попал в другой replica

Симптом:

```text

Debugger connected

Breakpoint valid

Request succeeds

No hit

```

Проверить response headers/logs:

```text

pod name

instance ID

hostname

```

Лучше добавлять instance metadata в logs/headers заранее.

---

## One debugger per target JVM

JDI model обычно предполагает одну debugger connection к target VM.

Если уже подключён другой debugger:

- second attach fails;

- session immediately disconnects;

- handshake/connection error.

Проверить team/debug automation и закрыть stale session.

---

## Debugger disconnect

Причины:

- JVM exit/crash;

- Pod restart;

- network tunnel closed;

- laptop sleep;

- VPN reconnect;

- port-forward selected Pod terminated;

- OOMKilled;

- JDWP transport error;

- debugger stopped.

При reconnect:

- target state новый/изменён;

- object labels invalid;

- old frames unavailable;

- source version перепроверить.

---

## Timeouts и probes

Breakpoint suspension может нарушить:

- HTTP client timeout;

- gateway timeout;

- Kafka poll interval;

- consumer session timeout;

- DB transaction timeout;

- lock timeout;

- Kubernetes probes;

- distributed lock lease;

- circuit breaker;

- heartbeat.

Пример:

```text

Suspend Thread в Kafka listener

→ max.poll.interval.ms exceeded

→ rebalance

→ message processed elsewhere

```

Remote debugging messaging/concurrency требует isolated environment или non-suspending diagnostics.

---

## Database locks

Breakpoint внутри transaction:

```java

@Transactional

public void updateOrder(...) {

    Order order = repository.findForUpdate(id);

    // breakpoint

}

```

Suspension может держать:

- row lock;

- connection;

- transaction snapshot;

- advisory lock;

- application mutex.

Перед attach знать transaction boundary и использовать:

- Suspend Thread;

- short pause;

- read-only scenario;

- staging;

- lock monitoring.

---

## Virtual threads

Remote debugger может показать большое количество virtual threads.

Риски:

- Suspend All останавливает слишком много work;

- scheduling меняется;

- pinning symptom исчезает;

- thread lists noisy.

Для pinning/latency сначала:

- JFR;

- `jdk.VirtualThreadPinned`;

- thread dump;

- metrics.

Debugger после localization.

---

## Async stack traces

IntelliJ может показывать async origin для supported APIs.

Remote considerations:

- instrumentation/capture overhead;

- agent compatibility;

- long chains;

- many continuations;

- class redefinition restrictions;

- remote latency.

Не включать heavy async capture на high-load production process без controlled validation.

---

## JVM in CI

Для one-off debug CI job:

```text

dedicated isolated runner

manual approval

short timeout

private network

no public debug port

artifact/source exact match

cleanup

```

Плохо:

```text

shared CI job + suspend=y + public 5005

```

Чаще лучше:

- download failing artifacts/reports;

- reproduce container locally;

- retain test workspace;

- thread/JFR/heap artifacts;

- rerun one test in isolated environment.

---

## Native Image

GraalVM Native Image debugging отличается от HotSpot Java bytecode debugging.

Современный GraalVM поддерживает JDWP для Native Image при наличии нужных metadata/library и специальных options, но:

- build должен включать metadata;

- runtime distribution должна содержать debug support;

- capabilities/limitations отличаются;

- source mapping/native code сложнее.

Не применять HotSpot recipe автоматически к native executable.

---

## Security model

JDWP позволяет debugger-у:

- inspect heap;

- inspect threads/frames;

- read environment-derived values;

- set breakpoints;

- suspend threads;

- modify variables;

- invoke methods;

- trigger application actions.

Поэтому JDWP endpoint нужно считать эквивалентом privileged administrative access к process.

### Minimum controls

```text

No public bind

No Ingress or LoadBalancer

Loopback or private namespace

SSH VPN or kubectl port-forward

Short-lived debug instance

Dedicated identity

RBAC

Audit

Conditional breakpoint

Suspend Thread

No mutating Evaluate

Remove agent and port after use

```

### Secrets exposure

Debugger может увидеть:

- passwords;

- tokens;

- API keys;

- customer data;

- private keys;

- session cookies;

- connection strings.

Не копировать в:

- screenshots;

- issues;

- chat;

- clipboard history;

- breakpoint logs;

- screen recording.

### Service mesh и proxy

Не направлять JDWP через normal HTTP ingress/proxy.

JDWP — binary protocol, не HTTP.

Service mesh sidecar может:

- intercept port;

- require mTLS;

- reset connection;

- add policy complexity.

Лучше direct Pod port-forward.

---

## Production-safe hierarchy

```mermaid

flowchart TD

  A[Production issue] --> B[Logs metrics traces]

  B --> C{Hang CPU memory?}

  C -->|Hang| D[Thread dump]

  C -->|CPU latency| E[JFR profiler]

  C -->|Memory| F[Heap dump]

  C -->|Business state| G[Reproduce locally]

  D --> G

  E --> G

  F --> G

  G --> H[Staging debug]

  H --> I{Still impossible?}

  I -->|No| J[Fix and test]

  I -->|Yes| K[Dedicated production debug instance]

  K --> J

```

Remote production attach — последний, а не первый шаг.

---

## Recommended debug-instance pattern

1. Exact production image digest.

2. Separate Deployment/VM/process.

3. Replica count 1.

4. Controlled traffic route.

5. No general production traffic.

6. JDWP local/Pod-only.

7. Tunnel access.

8. Debug-specific probes.

9. Short TTL.

10. Automatic cleanup.

Это лучше, чем attach к случайному production replica.

---

## Full user journey: Kubernetes Spring Boot

Симптом:

> Только в Kubernetes для `ORD-918` discount равен 20 вместо 10.

### 1. Confirm version

```bash

kubectl -n orders get pod <pod> \

  -o jsonpath='{.status.containerStatuses[0].imageID}'

```

Checkout exact source commit/image provenance.

### 2. Create dedicated debug Pod

Same image, one replica, JDWP option.

### 3. Forward HTTP and JDWP

```bash

kubectl -n orders port-forward \

  pod/orders-debug-abc \

  18080:8080 \

  5005:5005

```

### 4. IDEA configuration

```text

Remote JVM Debug

Attach

localhost:5005

Module: orders-service

```

### 5. Breakpoint

```java

"ORD-918".equals(orderId)

```

Suspend:

```text

Thread

```

### 6. Trigger exact Pod

```http

POST http://localhost:18080/api/orders/ORD-918/checkout

X-Correlation-ID: remote-debug-ord-918

Content-Type: application/json



{

  "coupon": "SUMMER10"

}

```

### 7. Inspect

Frames:

```text

Controller

Service

TransactionInterceptor

PricingPolicy

```

Watches:

```java

order.getStatus()

coupon

discount.percent()

TransactionSynchronizationManager.isActualTransactionActive()

```

### 8. Avoid side effects

Не вызывать repository/client/flush.

### 9. Confirm root cause

Write failing integration test with same config/data shape.

### 10. Cleanup

```bash

kubectl -n orders delete deployment orders-debug

```

Stop port-forward.

---

## Full user journey: startup bug

Симптом:

> Spring Boot exits during bean initialization before обычный attach.

Run:

```bash

java \

  -agentlib:jdwp=transport=dt_socket,server=y,suspend=y,address=127.0.0.1:5005 \

  -jar app.jar

```

Before starting JVM:

1. Create Remote configuration.

2. Set breakpoints in:

   - `main`;

   - configuration class;

   - bean factory method;

   - static initializer;

   - failing constructor.

3. Start target.

4. Attach IDEA.

5. Resume.

Container/Kubernetes startup probes должны учитывать deliberate suspension.

---

## Full user journey: JVM behind firewall

Topology:

```text

Developer

→ SSH bastion

→ private VM

→ JVM loopback:5005

```

Target:

```bash

java \

  -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=127.0.0.1:5005 \

  -jar app.jar

```

Tunnel:

```bash

ssh -N \

  -J developer@bastion \

  -L 5505:127.0.0.1:5005 \

  app-user@private-vm

```

IDEA:

```text

localhost:5505

```

No firewall rule for JDWP is needed outside host loopback.

---

## Production case

### Incident

Checkout latency резко выросла после того, как инженер подключился к production Pod.

Он поставил line breakpoint без condition:

```java

PaymentResponse capture(PaymentRequest request)

```

Настройки:

```text

Suspend: All

```

Через несколько секунд:

- все request threads остановились;

- Pod перестал отвечать на probes;

- row locks остались активными;

- gateway начал retries;

- Kubernetes перезапустил Pod;

- debugger disconnect;

- часть payment requests повторилась;

- incident ухудшился.

### Root causes процесса

- attach к normal traffic replica;

- JDWP port был опубликован через internal Service;

- `Suspend All`;

- breakpoint без business ID;

- отсутствие approved debug instance;

- payment path имел external side effects;

- debugger использован раньше traces/JFR;

- request idempotency была неполной.

### Правильный подход

1. Logs/traces показали external provider timeout.

2. Metrics показали saturated connection pool.

3. JFR/thread dumps подтвердили blocked request threads.

4. Exact image запущен в isolated debug environment.

5. Conditional breakpoint:

   ```java

   "PAY-918".equals(paymentId)

   ```

6. `Suspend Thread`.

7. Provider заменён controlled stub.

8. Root cause зафиксирован integration test-ом.

9. JDWP Service удалён.

### Senior conclusion

Remote debugger не был root cause application bug, но превратил локальный symptom в distributed incident. Operational safety debugger-а важнее удобства breakpoint-а.

---

## Что упускают на Middle, но обязаны знать на Senior

1. Remote debug требует совпадения process, transport, network path и source.

2. `server=y` и `server=n` определяют, кто слушает.

3. `suspend=y` может ломать startup probes и rollout.

4. `EXPOSE`/`containerPort` не публикуют port сами по себе.

5. В container часто нужен `address=*:5005`, но host mapping должен быть loopback-only.

6. `kubectl port-forward deployment/...` может выбрать не тот Pod; exact Pod безопаснее.

7. Port-forward завершается при termination selected Pod.

8. Remote JVM source может не совпадать с local checkout.

9. Module classpath влияет на source/evaluator/Spring integration.

10. Attach console не заменяет application logs.

11. JDWP не должен идти через HTTP Ingress.

12. Evaluate Expression имеет permissions application process.

13. Suspend Thread опасен, если thread держит transaction/lock.

14. HotSwap remote process создаёт artifact drift.

15. Production remote debug должен быть last resort и short-lived.

---

## Типичные ошибки и антипаттерны

### 1. Публичный port 5005

Плохо:

```text

0.0.0.0:5005 exposed to internet or VPC

```

Лучше:

```text

loopback + SSH tunnel

или Pod + kubectl port-forward

```

### 2. Одинаковый listen mode

JVM `server=y` и IDEA Listen — никто не connects.

### 3. `suspend=y` в normal Deployment

Pod не становится Ready.

### 4. Wrong module classpath

Breakpoint/source/evaluator работают некорректно.

### 5. Attach к wrong Pod

Service request попал в другую replica.

### 6. `Suspend All` на shared service

Блокирует весь process.

### 7. Repository call в Evaluate

Создаёт SQL и меняет transaction state.

### 8. HotSwap production fix

Process больше не соответствует artifact.

### 9. Debug port через Ingress

JDWP не HTTP и не должен публиковаться.

### 10. Считать connection успешной доказательством source match

Connected debugger может показывать wrong source.

### 11. `address=127.0.0.1` внутри Docker с обычным `-p`

Port mapping не достигает listener-а на container loopback.

### 12. Debug normal Kafka consumer

Suspension вызывает rebalance и duplicate processing.

---

## Практика руками

1. Запусти local JAR с `server=y,suspend=n`.

2. Создай Remote JVM Debug configuration.

3. Поймай breakpoint через HTTP Client.

4. Повтори с `suspend=y`.

5. Переключи IDEA в Listen mode и JVM в `server=n`.

6. Намеренно создай mode mismatch.

7. Проверь connection refused.

8. Измени source локально без rebuild и изучи mismatch.

9. Выбери неправильный module classpath.

10. Debug Spring transaction frame.

11. Выполни только pure Evaluate Expression.

12. Проверь риск mutating expression в disposable local app.

13. Запусти debug Docker image.

14. Publish port только на `127.0.0.1`.

15. Проверь, что `EXPOSE` без `-p` не публикует port.

16. Создай Docker Compose debug profile.

17. Подними local Kubernetes cluster.

18. Создай dedicated debug Deployment.

19. Port-forward HTTP и JDWP к exact Pod.

20. Удали Pod и наблюдай завершение port-forward.

21. Создай две replicas и докажи wrong-Pod problem.

22. Настрой SSH local forwarding.

23. Используй jump host в test environment.

24. Debug Maven Surefire fork.

25. Debug Gradle `bootRun --debug-jvm`.

26. Поставь conditional breakpoint по order ID.

27. Сравни Suspend All и Suspend Thread.

28. Остановись внутри transaction и наблюдай lock.

29. Сними thread dump вместо breakpoint для hang.

30. Включи async stack traces для CompletableFuture.

31. Исследуй virtual thread.

32. Проверь application logs отдельно от IDEA attach console.

33. Попробуй HotSwap method body локально.

34. Документируй exact image digest/source commit.

35. После расследования закрой tunnel и удали debug workload.

---

## Interview questions

1. Что такое JDWP?

2. Чем `server=y` отличается от `server=n`?

3. Что делает `suspend=y`?

4. Как настроить Remote JVM Debug в IntelliJ IDEA?

5. Почему breakpoint может не срабатывать при успешном attach?

6. Как безопасно debug-ить Java в Docker?

7. Как debug-ить exact Kubernetes Pod?

8. Почему нельзя публично открывать port 5005?

9. Как source mismatch влияет на debugging?

10. Когда remote debug допустим в production?

---

## 50 follow-up questions

1. Что входит в JPDA?

2. Чем JDI отличается от JDWP?

3. Что делает JVMTI?

4. Что означает `transport=dt_socket`?

5. Кто слушает при `server=y`?

6. Кто слушает при `server=n`?

7. Что делает `suspend=y`?

8. Что делает `suspend=n`?

9. Как выбрать bind address?

10. Почему `*:5005` опасен?

11. Как создать Remote JVM Debug configuration?

12. Что такое Attach mode?

13. Что такое Listen mode?

14. Зачем выбирать module classpath?

15. Может ли один target иметь два debugger-а?

16. Что означает hollow breakpoint?

17. Почему source может не совпадать с bytecode?

18. Как проверить deployed commit?

19. Какие debug attributes нужны в class file?

20. Как obfuscation влияет на debug?

21. Что делает Attach to Process?

22. Почему dynamic attach может быть недоступен?

23. Почему Docker `EXPOSE` не публикует port?

24. Почему listener на container loopback недоступен через `-p`?

25. Как безопасно publish debug port Docker?

26. Зачем отдельный debug image stage?

27. Почему Kubernetes Service для JDWP плох?

28. Как работает `kubectl port-forward`?

29. Почему лучше forward exact Pod?

30. Что происходит при Pod restart?

31. Как направить HTTP request в attached Pod?

32. Почему `suspend=y` конфликтует с probes?

33. Может ли ephemeral container включить JDWP в уже работающей JVM?

34. Как работает SSH local forwarding?

35. Когда нужен reverse connection?

36. Что означает connection refused?

37. Что означает timeout?

38. Почему бывает handshake failed?

39. Почему JVM кажется зависшей на startup?

40. Почему breakpoint не hit при нескольких replicas?

41. Почему attach console не показывает app stdout?

42. Как debugger влияет на DB locks?

43. Как debugger влияет на Kafka consumer?

44. Почему Suspend Thread не всегда безопасен?

45. Как Evaluate Expression влияет на remote state?

46. Почему HotSwap создаёт drift?

47. Как virtual threads меняют remote debugging?

48. Когда использовать JFR вместо debugger?

49. Какие minimum security controls нужны?

50. Чем должно завершаться remote-debug investigation?

---

## Шпаргалка на 30 секунд

- Remote debug = target JVM + JDWP + network path + matching source.

- JVM listens: `server=y`.

- IDEA listens: `server=n`.

- Startup wait: `suspend=y`.

- Normal attach later: `suspend=n`.

- Local safe bind: `address=127.0.0.1:5005`.

- Docker: JVM `*:5005`, host `127.0.0.1:5005:5005`.

- Kubernetes: `kubectl port-forward pod/<exact-pod> 5005:5005`.

- Не использовать Ingress/LoadBalancer/NodePort.

- Проверить exact process, Pod, image digest и source commit.

- Выбрать правильный IntelliJ module classpath.

- Attach console не является application log.

- Remote Evaluate выполняет real code.

- Default breakpoint: condition + Suspend Thread.

- Breakpoint внутри transaction держит locks.

- `suspend=y` ломает probes.

- HotSwap не production deployment.

- JDWP = privileged access.

- Observability/JFR/dumps first.

- После — test, cleanup port/tunnel/workload.

---

## Что почитать дальше

1. [IntelliJ IDEA — Remote debug tutorial](https://www.jetbrains.com/help/idea/tutorial-remote-debug.html) — базовый attach к local/remote Java process.

2. [IntelliJ IDEA — Attach to process](https://www.jetbrains.com/help/idea/attach-to-process.html) — Remote JVM Debug modes, host, port, attach/listen и process attachment.

3. [IntelliJ IDEA — Debug code](https://www.jetbrains.com/help/idea/debugging-code.html) — breakpoints, suspended state, Evaluate Expression и HotSwap.

4. [IntelliJ IDEA — Debug tool window](https://www.jetbrains.com/help/idea/debug-tool-window.html) — threads, frames и особенности console при attach.

5. [IntelliJ IDEA — Spring debugger](https://www.jetbrains.com/help/idea/spring-debugger.html) — Spring-aware remote debugging, beans и transactions.

6. [Oracle JPDA — Connection and Invocation Details](https://docs.oracle.com/en/java/javase/17/docs/specs/jpda/conninv.html) — JDWP transports, server/client, address и suspend.

7. [Oracle Java launcher](https://docs.oracle.com/en/java/javase/11/tools/java.html) — `-agentlib:jdwp` launcher option.

8. [Oracle JDI VirtualMachineManager](https://docs.oracle.com/en/java/javase/24/docs/api/jdk.jdi/com/sun/jdi/VirtualMachineManager.html) — target VM connections и debugger model.

9. [Docker — Java development with remote debugging](https://docs.docker.com/guides/java/develop/) — debug stage, port и IntelliJ Remote JVM configuration.

10. [Docker — Port publishing](https://docs.docker.com/engine/network/port-publishing/) — container-to-host port mapping.

11. [Dockerfile reference — EXPOSE](https://docs.docker.com/reference/dockerfile/) — `EXPOSE` semantics.

12. [Kubernetes — kubectl port-forward](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_port-forward/) — forwarding local ports к Pod/resource.

13. [Kubernetes — Port forwarding task](https://kubernetes.io/docs/tasks/access-application-cluster/port-forward-access-application-cluster/) — practical port-forward workflow.

14. [IntelliJ IDEA — Run/debug configurations](https://www.jetbrains.com/help/idea/run-debug-configuration.html) — creation and sharing configurations.

15. [GraalVM Native Image — JDWP](https://docs.oracle.com/en/graalvm/jdk/25/docs/reference-manual/native-image/debugging-and-diagnostics/JDWP/) — Native Image-specific remote debugging.

---

## Недостающие смежные темы

- [[13_IntelliJ_Tooling_Debug/IntelliJ Debugging Master Map|IntelliJ Debugging Master Map]] — выбор debugger, profiler, dump и memory tooling.

- [[13_IntelliJ_Tooling_Debug/Breakpoints Advanced|Breakpoints Advanced]] — conditions, filters, logpoints и suspend policy.

- [[13_IntelliJ_Tooling_Debug/Debugger Watches and Frames|Debugger Watches and Frames]] — state, scopes и call paths.

- [[13_IntelliJ_Tooling_Debug/Evaluate Expression|Evaluate Expression]] — remote method invocation и side effects.

- [[13_IntelliJ_Tooling_Debug/Maven Gradle Debug|Maven Gradle Debug]] — Surefire, Failsafe, Test и JavaExec forked JVM.

- Spring Boot Debugging — startup, beans, profiles и DevTools.

- [[11_Docker_Kubernetes_DevOps/Docker Production Images|Docker Production Images]] — debug stage без загрязнения production image.

- [[11_Docker_Kubernetes_DevOps/Kubernetes Debugging|Kubernetes Debugging]] — Pods, logs, events и ephemeral diagnostics.

- [[11_Docker_Kubernetes_DevOps/Kubernetes Deployment Service Ingress|Kubernetes Deployment Service Ingress]] — traffic routing к exact replica.

- [[11_Docker_Kubernetes_DevOps/Linux Networking TLS|Linux Networking TLS]] — bind address, route, firewall, tunnel и certificates.

- [[05_JVM_Performance_Debug/Thread Dump Analysis|JVM Thread Dump]] — hangs и locks без interactive suspension.

- JFR Async Profiler — CPU, latency, locks и production-safe profiling.

- [[12_Observability_Production/Correlation ID Trace ID|Correlation ID Trace ID]] — route exact request и correlate remote session.

- [[12_Observability_Production/Production Debugging Master Map|Production Debugging Master Map]] — incident-safe hierarchy инструментов.
