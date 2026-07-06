---
type: skill
area: Tooling
level: senior
status: weak
current_score: 2
target_score: 4
priority: P1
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

  - "Maven Master Map"

  - "Gradle Master Map"

  - "JUnit 5"

  - "[[06_Spring_Enterprise/Testcontainers|Testcontainers]]"

  - "Dependency Management"

  - "JVM Class Loading"

  - "JFR Async Profiler"

  - "[[13_IntelliJ_Tooling_Debug/Remote Debug Java|Remote JVM Debug]]"

  - "[[11_Docker_Kubernetes_DevOps/CI CD for Java|CI CD for Java]]"

  - "[[12_Observability_Production/Production Debugging Master Map|Production Debugging Master Map]]"

---

# Maven Gradle Debug

## TL;DR

Отладка Maven/Gradle требует сначала определить, **какую JVM и какой слой сборки ты хочешь debug-ить**.

В одном запуске могут участвовать разные процессы:

```text

IntelliJ IDEA

→ Maven process или Gradle client

→ Gradle Daemon / Maven runtime

→ plugin or task worker

→ forked test JVM

→ forked application JVM

→ compiler daemon / worker process

```

Breakpoint в тесте не сработает, если debugger подключён только к Maven/Gradle build process, а тест исполняется в forked JVM. Breakpoint в `build.gradle.kts` не сработает, если ты debug-ишь только application, запущенную task `run`.

Основные сценарии:

```text

Debug обычного unit test

→ Debug test из gutter в IDEA



Debug test exactly as Maven executes it

→ mvn -Dmaven.surefire.debug test

→ attach Remote JVM Debug к port 5005



Debug Maven integration test

→ mvn -Dmaven.failsafe.debug verify

→ attach к forked JVM



Debug Gradle Test task

→ ./gradlew test --debug-jvm

→ attach к port 5005

или Debug task из Gradle Tool Window



Debug Gradle JavaExec/application run

→ ./gradlew run --debug-jvm

→ attach к port 5005



Debug Gradle build script/plugin logic

→ Gradle run configuration

→ Debug Gradle scripts



Debug Maven plugin/build process

→ Debug Maven goal из Maven Tool Window

или mvnDebug / JDWP Maven process



Build завис/тормозит

→ thread dump/JFR/Build Scan, а не line-by-line stepping



Dependency conflict

→ Maven dependency:tree / effective-pom

→ Gradle dependencies / dependencyInsight

```

Ключевой принцип:

```text

Debug target должен совпадать с JVM,

в которой реально исполняется проблемный код.

```

---

## Mental model

Представь сборку как завод.

`pom.xml` или `build.gradle.kts` — технологическая карта.

Maven lifecycle или Gradle task graph — план производственной линии.

Maven/Gradle runtime — диспетчер производства.

Plugin/task — конкретный станок.

Forked test JVM — отдельный испытательный цех.

`JavaExec`/`run` — отдельный цех, где запускается приложение.

Compiler daemon/worker — отдельная машина компиляции.

IntelliJ debugger может подключиться к одному цеху за раз. Если breakpoint стоит в тесте, а debugger подключён к диспетчеру, остановки не будет.

Где метафора ломается:

- Gradle Daemon живёт дольше одного build;

- build scripts могут конфигурировать tasks, но task action выполняется позже;

- Maven POM декларативен и не debug-ится как Java-код построчно;

- plugins могут fork-ать дополнительные JVM;

- IDE может запускать tests через IntelliJ runner или делегировать Maven/Gradle;

- daemon, test worker и application могут использовать разные JDK;

- cache/up-to-date checks могут вообще не выполнить task;

- parallel build меняет порядок и timing.

> [!warning] Senior-формулировка

> Прежде чем ставить breakpoint, нарисуй process model: кто orchestrator, кто forked worker, где находится код и какой JDWP endpoint нужно debug-ить.

---

## Master Map

```mermaid
mindmap
  root((Maven Gradle Debug))
    IntelliJ IDEA
      Maven Tool Window
        Lifecycle
        Plugins
        Profiles
        Dependencies
        Run goal
        Debug goal
      Gradle Tool Window
        Projects
        Tasks
        Dependencies
        Run task
        Debug task
        Reload project
      Run Configurations
        Maven configuration
        Gradle configuration
        JUnit configuration
        Remote JVM Debug
        Spring Boot configuration
      Build Tool Window
        Build output
        Test results
        Task status
        Error navigation
      Debug Tool Window
        Threads
        Frames
        Variables
        Watches
        Console
      Settings
        Maven runner JDK
        Gradle JVM
        Delegate build
        Delegate tests
        Wrapper selection

    Process model
      IntelliJ process
      Build orchestrator
        Maven JVM
        Gradle Client JVM
        Gradle Daemon JVM
      Forked processes
        Unit test JVM
        Integration test JVM
        JavaExec JVM
        Application JVM
        Compiler daemon
        Worker process
      Core rule
        Attach to JVM executing target code

    Maven
      Project model
        pom.xml
        Parent POM
        Modules
        Dependency management
        Plugin management
      Lifecycle
        validate
        compile
        test
        package
        verify
        install
        deploy
      Goals
        Plugin goal
        Lifecycle phase
        Direct invocation
      Plugins
        Compiler Plugin
        Surefire Plugin
        Failsafe Plugin
        Spring Boot Plugin
        Exec Plugin
        Custom Mojo
      Profiles
        CLI property
        settings.xml
        JDK activation
        OS activation
        Active by default
      Surefire
        Unit tests
        Forked JVM
        forkCount
        reuseForks
        argLine
        maven.surefire.debug
      Failsafe
        Integration tests
        integration-test
        post-integration-test
        verify
        maven.failsafe.debug
      Maven Wrapper
        mvnw
        Fixed Maven version
        CI parity
      mvnDebug
        Debug Maven JVM
        Plugin debugging
        Non-forked test debugging
      Effective model
        Effective POM
        Active profiles
        Effective settings
        Plugin configuration

    Gradle
      Client
        gradlew process
        Command-line parsing
        Connect to daemon
      Daemon
        Long-lived JVM
        Build execution
        Cached classloaders
        Daemon JDK
        Daemon state
      Build phases
        Initialization
        Configuration
        Task graph
        Execution
      Configuration phase
        settings.gradle
        build.gradle
        build.gradle.kts
        Plugin application
        Task registration
      Task graph
        dependsOn
        finalizedBy
        mustRunAfter
        onlyIf
        Selected tasks
      Task execution
        Task action
        doFirst
        doLast
        Up-to-date checks
      Worker API
        No isolation
        Classloader isolation
        Process isolation
      Test JVM
        Forked process
        maxParallelForks
        forkEvery
        debugOptions
        debug-jvm
      JavaExec JVM
        run
        bootRun
        Custom JavaExec
        Application arguments
        JVM arguments
      Debug Gradle scripts
        Build script breakpoint
        Plugin breakpoint
        Configuration code
        Task action
      Gradle Wrapper
        gradlew
        Fixed Gradle version
        Distribution URL
      Build cache
        Local cache
        Remote cache
        From cache
        No build cache
      Configuration cache
        Serialized configuration
        Unsupported state
        Cache report

    Debug targets
      Build logic
        pom model
        Gradle script
        Convention plugin
        BuildSrc
      Plugin code
        Maven Mojo
        Gradle Plugin
        Plugin extension
      Task action
        Gradle task
        Worker action
      Unit test
        IntelliJ runner
        Surefire
        Gradle Test
      Integration test
        Failsafe
        Custom Gradle task
        Testcontainers
      Application
        spring-boot run
        bootRun
        JavaExec
      Compiler worker
        javac
        Kotlin daemon
        Annotation processor
      Generated code
        MapStruct
        OpenAPI
        Protobuf
        jOOQ

    Debug workflows
      Maven unit test
        Select one test
        Enable Surefire debug
        Wait on port 5005
        Attach Remote JVM
      Maven integration test
        Run verify
        Enable Failsafe debug
        Attach forked JVM
        Preserve cleanup phases
      Maven plugin
        Debug Maven goal
        Attach to Maven JVM
        Verify plugin version
      Gradle test
        Run test with debug-jvm
        Attach port 5005
        Limit parallel forks
      Gradle application
        Run JavaExec with debug-jvm
        Attach application JVM
      Gradle script
        Enable Debug Gradle scripts
        Breakpoint configuration phase
        Breakpoint execution phase
      Build hang
        Identify process
        Capture thread dump
        Inspect child JVMs
      CI-only issue
        Reproduce exact command
        Match JDK
        Match environment
        Disable IDE runner differences

    Diagnostics
      Stacktrace
        Maven error stack
        Gradle stacktrace
        Full stacktrace
      Debug logs
        Maven -X
        Maven -e
        Gradle --info
        Gradle --debug
      Dependency analysis
        Maven dependency tree
        Gradle dependencies
        Gradle dependencyInsight
      Effective model
        Effective POM
        Active Maven profiles
        Gradle properties
        Toolchains
      Task diagnostics
        Gradle dry run
        Task outcomes
        Up to date
        From cache
        Skipped
        No source
      Reports
        Surefire reports
        Failsafe reports
        Gradle test reports
        Build Scan
      Runtime diagnostics
        Thread dump
        JFR
        Async Profiler
        Heap dump
      Environment
        Java version
        Maven version
        Gradle version
        Working directory
        Environment variables
        Proxy
        Certificates

    Dependency debugging
      Maven
        Nearest wins
        Dependency management
        BOM
        Scope
        Exclusions
        Profiles
      Gradle
        Version conflict
        Constraints
        Platforms
        Resolution strategy
        Capability conflict
      Runtime failures
        ClassNotFoundException
        NoClassDefFoundError
        NoSuchMethodError
        AbstractMethodError
        LinkageError
      Comparison
        Compile classpath
        Runtime classpath
        Test runtime classpath
        Packaged artifact

    JDK layers
      Project SDK
      Maven importer JDK
      Maven runner JDK
      Gradle JVM
      Java toolchain
      Test JVM
      JavaExec JVM
      Application JVM
      CI JDK

    Performance
      Slow configuration
        Gradle Build Scan
        Configuration cache
      Slow dependency resolution
        Repository latency
        Proxy
        Cache
      Slow compilation
        Compiler daemon
        Annotation processors
      Slow tests
        Test profiling
        Fork overhead
        Testcontainers startup
      High CPU
        JFR
        Async Profiler
      Build hang
        Thread dump
        Process tree

    Failure modes
      Wrong JVM
        Debug build process instead of test
        Debug daemon instead of worker
      Wrong JDK
        Daemon JDK mismatch
        Toolchain mismatch
        CI mismatch
      Forking
        Breakpoint in child JVM
        New fork needs reattach
      Parallel tests
        Multiple workers
        Unstable breakpoint order
        Port conflict
      Cache
        Task not executed
        Stale artifact
        Configuration cache state
      Daemon state
        Stale environment
        Memory growth
        Hung daemon
      Classpath conflict
        Different selected version
        Duplicate class
        Wrong scope
      Environment mismatch
        Profiles
        Properties
        Secrets
        Timezone
        Locale
        Working directory
      Source mismatch
        Local source differs from artifact
        Wrong plugin version
        Generated source outdated
      JDWP waiting
        Port 5005
        Suspend enabled
        Build appears frozen

    Safety
      JDWP security
        Private port
        SSH tunnel
        No public exposure
      CI
        No suspended debug by default
        Job timeout
        Cleanup
      Secrets
        Redact debug logs
        Protect settings
        Protect repository credentials
      Reproducibility
        Use wrappers
        Pin JDK
        Exact command
        One test first
      Cleanup
        Remove debug flags
        Stop daemons
        Close remote port
        Delete temporary configuration
```

---

## Process model: Maven

```mermaid

flowchart LR

  A[IntelliJ or Terminal] --> B[Maven JVM]

  B --> C[Lifecycle and Plugins]

  C --> D[Compiler Plugin]

  C --> E[Surefire Plugin]

  C --> F[Failsafe Plugin]

  C --> G[Exec or Spring Boot Plugin]



  E --> H[Forked Unit Test JVM]

  F --> I[Forked Integration Test JVM]

  G --> J[Application JVM or in-process goal]

```

Maven process отвечает за:

- чтение POM;

- model building;

- profiles;

- dependency/plugin resolution;

- lifecycle execution;

- plugin goal invocation.

Surefire/Failsafe обычно запускают tests в отдельной JVM, если `forkCount > 0`.

Следствие:

```text

Debug Maven process ≠ автоматически debug forked tests.

```

---

## Process model: Gradle

```mermaid

flowchart LR

  A[gradlew or IntelliJ] --> B[Gradle Client JVM]

  B --> C[Gradle Daemon JVM]

  C --> D[Configuration Phase]

  D --> E[Task Graph]

  E --> F[Task Actions]



  F --> G[Test Worker JVM]

  F --> H[JavaExec JVM]

  F --> I[Worker Process]

  F --> J[Compiler Daemon]

```

Gradle официально разделяет client JVM и Daemon JVM. Они могут использовать разные Java versions.

Tests исполняются в отдельной forked JVM.

`JavaExec` запускает отдельный Java process.

Следствие:

```text

Debug Gradle script/task configuration

≠ debug test worker

≠ debug application process.

```

---

## Сначала выбери цель отладки

| Что сломано               | Где код исполняется      | Как debug-ить                                   |
| ------------------------- | ------------------------ | ----------------------------------------------- |
| Java unit test            | IDE runner или test JVM  | Debug test / Surefire / Gradle Test             |
| Maven plugin              | Maven JVM                | Debug Maven goal / `mvnDebug`                   |
| Maven forked test         | Surefire/Failsafe JVM    | `maven.surefire.debug` / `maven.failsafe.debug` |
| Gradle build script       | Gradle Daemon            | Debug Gradle scripts                            |
| Gradle plugin/task action | Gradle Daemon или worker | Debug task/scripts; проверить Worker API        |
| Gradle Test task          | Forked test JVM          | Debug task / `--debug-jvm`                      |
| Gradle `run`/JavaExec     | Forked app JVM           | Debug task / `--debug-jvm`                      |
| Compiler crash            | Compiler process/daemon  | logs, fork options, remote attach               |
| Build завис               | Maven/Gradle/worker JVM  | thread dump/JFR                                 |
| Dependency conflict       | Resolution model         | dependency reports, не debugger                 |
| Configuration cache issue | Gradle configuration     | debug script + cache diagnostics                |

---

## IntelliJ: делегирование build и test

IDEA может:

```text

build/test своим runner-ом

или

delegate Maven/Gradle

```

Это влияет на:

- classpath;

- test selection;

- annotation processing;

- generated sources;

- environment;

- JVM args;

- plugins;

- fork behavior;

- reports;

- build cache.

Проверить Gradle:

```text

Settings

→ Build, Execution, Deployment

→ Build Tools

→ Gradle

```

Ключевые options:

```text

Build and run using

Run tests using

Gradle JVM

Gradle distribution

```

Проверить Maven:

```text

Settings

→ Build, Execution, Deployment

→ Build Tools

→ Maven

```

И:

```text

Maven Runner

Maven Importing

JDK for importer/runner

Maven home

User settings.xml

Local repository

```

> [!tip] Диагностическое правило

> Если bug возникает только в CI или `mvn/gradlew`, debug-ить нужно делегированный build path, а не IntelliJ native test runner.

---

## Maven Tool Window

Открыть:

```text

View

→ Tool Windows

→ Maven

```

Показывает:

- linked projects;

- lifecycle;

- plugins;

- dependencies;

- profiles;

- run configurations.

Основные действия:

```text

Reload All Maven Projects

Execute Maven Goal

Run

Debug

Profile

Show Effective POM

Dependency Analyzer

```

---

### Debug Maven goal в IDEA

Путь:

```text

Maven Tool Window

→ Lifecycle или Plugins

→ right-click goal

→ Debug

```

Или создать configuration:

```text

Run

→ Edit Configurations

→ Add

→ Maven

```

Параметры:

```text

Name

Run goals/phases

Working directory

Profiles

Maven home

JRE

VM options

Properties

Environment variables

User settings

Local repository

```

Пример:

```text

Run:

clean test -Pdev -DskipITs=true

```

Debug Maven goal полезен для:

- custom Maven plugin;

- Mojo execution;

- model/plugin configuration;

- in-process plugin code;

- build lifecycle behavior.

Но forked test JVM может потребовать отдельный attach.

---

## Maven POM нельзя debug-ить как Java script

`pom.xml` — декларативная модель.

Нельзя поставить обычный Java breakpoint на:

```xml

<dependency>

```

и шагать по dependency resolution.

Для POM/configuration используются:

```text

effective POM

active profiles

debug logs

dependency tree

plugin configuration

Maven model inspection

```

Команды:

```bash

./mvnw help:effective-pom

./mvnw help:active-profiles

./mvnw help:effective-settings

./mvnw dependency:tree

./mvnw -X -e test

```

Debugger нужен, когда проблема внутри Java-кода Maven/plugin/test.

---

## Maven Wrapper

Использовать:

```bash

./mvnw

```

или Windows:

```powershell

mvnw.cmd

```

Преимущества:

- одинаковая Maven version;

- closer to CI;

- reproducibility;

- не зависит от system installation.

В IDEA Maven run configuration выбрать:

```text

Maven wrapper

```

Проверить:

```text

.mvn/wrapper/maven-wrapper.properties

.mvn/maven.config

.mvn/jvm.config

```

---

## Maven JDK layers

В Maven-проекте могут различаться:

```text

IDE Project SDK

Maven importer JDK

Maven runner JRE

Compiler release/source/target

Surefire test JVM

Toolchain JDK

Application runtime JDK

CI JDK

```

Команда:

```bash

./mvnw -version

```

Показывает Maven runtime Java.

Compiler:

```xml

<properties>

    <maven.compiler.release>21</maven.compiler.release>

</properties>

```

Toolchains могут выбрать другой compiler/runtime.

Симптомы mismatch:

```text

UnsupportedClassVersionError

invalid target release

NoSuchMethodError

different TLS providers

different default charset

preview feature errors

```

---

## Debug unit test: самый простой путь

Открыть test:

```java

@Test

void calculatesDiscount() {

    // ...

}

```

Путь:

```text

Gutter

→ Debug

```

Это обычно запускает IntelliJ test runner.

Плюсы:

- быстро;

- breakpoints сразу работают;

- нет manual remote attach;

- удобно для local business logic.

Минусы:

- может не воспроизводить Surefire/Gradle test JVM configuration;

- другое forking;

- другие system properties;

- другой classpath order;

- не выполняются lifecycle setup goals/tasks;

- отличается parallelism.

---

## Maven Surefire: debug forked unit tests

Официальный способ:

```bash

./mvnw -Dmaven.surefire.debug test

```

Surefire запускает forked test JVM в suspended mode и ждёт debugger на port `5005`.

В IntelliJ:

```text

Run

→ Edit Configurations

→ Add

→ Remote JVM Debug

→ Host: localhost

→ Port: 5005

```

Дальше:

```text

1. Поставить breakpoint.

2. Запустить Maven command.

3. Увидеть ожидание debugger.

4. Запустить Remote configuration.

5. Test JVM продолжит выполнение.

```

---

### Другой port

```bash

./mvnw \

  -Dmaven.surefire.debug="-agentlib:jdwp=transport=dt_socket,server=y,suspend=y,address=localhost:8000" \

  test

```

Remote configuration:

```text

port 8000

```

---

### Один test

```bash

./mvnw \

  -Dtest=DiscountServiceTest \

  -Dmaven.surefire.debug \

  test

```

Один method:

```bash

./mvnw \

  -Dtest=DiscountServiceTest#shouldApplyCoupon \

  -Dmaven.surefire.debug \

  test

```

Точный syntax зависит от Surefire provider/version, но single-test filtering является штатной возможностью Surefire.

---

## Maven Failsafe: integration tests

Failsafe предназначен для integration-test/verify lifecycle.

Debug:

```bash

./mvnw -Dmaven.failsafe.debug verify

```

По умолчанию forked JVM ждёт на port `5005`.

Другой port:

```bash

./mvnw \

  -Dmaven.failsafe.debug="-agentlib:jdwp=transport=dt_socket,server=y,suspend=y,address=localhost:8000" \

  verify

```

> [!warning] Запускай `verify`, а не только `integration-test`

> `verify` позволяет Maven пройти post-integration-test cleanup и затем проверить результаты. Прямой запуск `integration-test` может оставить environment без корректного teardown.

---

## Non-forked Maven tests

Можно временно отключить fork:

```bash

./mvnw -DforkCount=0 test

```

И debug-ить Maven JVM:

```bash

mvnDebug -DforkCount=0 test

```

Плюсы:

- один JVM;

- проще attach;

- plugin/test frames вместе.

Минусы:

- поведение отличается от normal build;

- classloader isolation меняется;

- test может влиять на Maven process;

- memory/static state загрязняется;

- bug, связанный с forking, исчезнет.

Использовать как диагностический experiment, не как постоянный fix.

---

## `mvnDebug`

Maven поставляет script:

```bash

mvnDebug

```

Он запускает Maven с JDWP и ждёт debugger.

Использовать для:

- Maven core/plugin debugging;

- non-forked tests;

- custom Mojo;

- lifecycle internals.

Проверить port, который выводит script/installation. Не предполагать один port без проверки конкретной Maven distribution/script.

---

## Maven plugin debug

Custom Mojo:

```java

@Mojo(name = "generate")

public class GenerateMojo extends AbstractMojo {



    @Parameter(property = "outputDirectory")

    private File outputDirectory;



    @Override

    public void execute() throws MojoExecutionException {

        // breakpoint here

    }

}

```

Workflow:

```text

1. Open plugin source in IDEA.

2. Install/build plugin locally if needed.

3. Link source or open multi-module build.

4. Start goal through Debug Maven configuration.

5. Set breakpoint in execute().

6. Verify plugin artifact/version actually used.

```

Проверить:

```bash

./mvnw help:effective-pom

./mvnw -X groupId:artifactId:version:goal

```

Типичная проблема:

```text

Breakpoint не срабатывает, потому что Maven использует другую plugin version из ~/.m2.

```

---

## Maven debug logs

Основные flags:

```bash

./mvnw -e test

./mvnw -X test

./mvnw -V test

```

Где:

- `-e` — full error stack traces;

- `-X` — debug logging;

- `-V` — version info.

Не путать Maven `-X` debug logging с JDWP debugger.

```text

mvn -X

= подробные logs



mvnDebug / JDWP

= interactive breakpoints

```

---

## Surefire/Failsafe reports

Unit tests:

```text

target/surefire-reports

```

Integration tests:

```text

target/failsafe-reports

```

Искать:

- XML report;

- `.txt`;

- dump files;

- JVM crash;

- fork channel error;

- test output;

- rerun/flaky reports.

Если forked JVM аварийно завершился:

```text

The forked VM terminated without properly saying goodbye

```

Проверять:

- `System.exit`;

- JVM crash;

- OOM;

- native crash;

- killed process;

- timeout;

- corrupt channel/stdout;

- too-small memory;

- incompatible agent.

---

## Surefire fork settings

Основные:

```xml

<plugin>

    <groupId>org.apache.maven.plugins</groupId>

    <artifactId>maven-surefire-plugin</artifactId>

    <configuration>

        <forkCount>1</forkCount>

        <reuseForks>true</reuseForks>

        <argLine>-Xmx1g</argLine>

    </configuration>

</plugin>

```

Debugging concerns:

- `forkCount`;

- `reuseForks`;

- parallel test execution;

- `argLine`;

- JaCoCo agent;

- test JVM toolchain;

- system properties;

- classloader settings.

При debug:

```text

parallel test execution лучше временно отключить

forkEvery/reuseForks могут потребовать повторного attach

```

---

## `argLine` conflicts

Плагины могут изменять `argLine`, например JaCoCo.

Проблема:

```xml

<argLine>-Xmx1g</argLine>

```

может перезаписать agent options другого plugin.

Surefire поддерживает late property replacement syntax:

```xml

<argLine>@{argLine} -Xmx1g</argLine>

```

Конкретная схема зависит от plugin configuration. Проверять effective configuration и debug logs.

Симптомы:

- coverage agent пропал;

- duplicate agent;

- JDWP option overwritten;

- JVM не стартует;

- `Could not find or load main class`.

---

## Gradle Tool Window

Открыть:

```text

View

→ Tool Windows

→ Gradle

```

Показывает:

- linked projects;

- tasks;

- dependencies;

- run configurations;

- composite builds.

Основные действия:

```text

Reload All Gradle Projects

Run task

Debug task

Modify Run Configuration

Open Gradle config

Dependency Analyzer

```

---

## Gradle Wrapper

Использовать:

```bash

./gradlew

```

Windows:

```powershell

gradlew.bat

```

Не:

```bash

gradle

```

если нужно повторить CI.

Wrapper фиксирует Gradle distribution:

```text

gradle/wrapper/gradle-wrapper.properties

```

Проверить:

```bash

./gradlew --version

```

---

## Gradle JVM selection

IDEA выбирает Gradle JVM с учётом:

1. `org.gradle.java.home`;

2. `JAVA_HOME`;

3. подходящего JDK в IDE/Gradle settings.

Проверить:

```text

Settings

→ Build Tools

→ Gradle

→ Gradle JVM

```

И terminal:

```bash

./gradlew --version

```

Важно различать:

```text

Gradle Daemon JVM

Java toolchain compiler

Test JVM

JavaExec JVM

Application runtime

```

---

## Gradle client и Daemon

Gradle command запускает client JVM, который взаимодействует с Daemon JVM.

Daemon:

- живёт между builds;

- кэширует classes/model;

- хранит warmed JVM;

- выполняет builds;

- выбирается по compatibility criteria.

Проблемы daemon state:

- stale environment;

- wrong JDK daemon;

- plugin classloader state;

- memory growth;

- hung daemon;

- different daemon per JDK/options.

Диагностика:

```bash

./gradlew --status

./gradlew --stop

./gradlew --no-daemon test

```

`--no-daemon` полезен для сравнения, но single-use daemon/process behavior всё равно может использоваться внутренне в зависимости от Gradle execution model. Важно использовать option как diagnostic comparison, а не магический fix.

---

## Debug Gradle task в IDEA

Путь:

```text

Gradle Tool Window

→ Tasks

→ right-click task

→ Debug

```

IntelliJ официально указывает, что удобно debug-ить tasks, реализующие `JavaForkOptions`, например:

```text

test

run / JavaExec

```

IDEA создаёт/использует Gradle run configuration.

---

## Gradle Run/Debug Configuration

```text

Run

→ Edit Configurations

→ Add

→ Gradle

```

Поля:

```text

Name

Run target

Tasks and arguments

Gradle project

Environment variables

VM options

Before launch

Debug Gradle scripts

```

Пример:

```text

Tasks:

clean test --tests "com.example.DiscountServiceTest"

```

---

## Debug Gradle scripts

Опция:

```text

Debug Gradle scripts

```

Нужна для breakpoint-ов в:

```text

build.gradle

build.gradle.kts

settings.gradle

settings.gradle.kts

buildSrc

convention plugins

plugin code

```

Она debug-ит build logic, исполняемую Gradle runtime/Daemon.

---

### Configuration phase vs execution phase

```kotlin

println("configuration") // выполняется при configuration



tasks.register("demo") {

    println("task configuration")



    doLast {

        println("task execution")

    }

}

```

Breakpoints:

```text

outside task action

→ configuration phase



inside doLast/task action

→ execution phase

```

Ошибочная гипотеза:

> Task не запускается, потому что breakpoint в configuration block сработал.

Configuration block может выполниться, а task action быть skipped/up-to-date/not selected.

---

## Gradle task graph

Полезные commands:

```bash

./gradlew tasks

./gradlew help --task test

./gradlew test --dry-run

```

`--dry-run` показывает selected tasks без исполнения actions.

Искать:

- task не попал в graph;

- `dependsOn`;

- `mustRunAfter`;

- `finalizedBy`;

- `onlyIf`;

- disabled task;

- up-to-date;

- from-cache;

- skipped;

- no-source.

---

## Gradle debug forked tests

Официальный CLI:

```bash

./gradlew test --debug-jvm

```

Test worker запускается suspended и слушает port `5005`.

Attach в IDEA:

```text

Remote JVM Debug

Host localhost

Port 5005

```

Single test:

```bash

./gradlew test \

  --tests "com.example.DiscountServiceTest.shouldApplyCoupon" \

  --debug-jvm

```

---

### Test debug configuration

Gradle `Test` task:

```kotlin

tasks.test {

    useJUnitPlatform()

    maxParallelForks = 1

}

```

При debug parallelism лучше ограничить:

```kotlin

maxParallelForks = 1

```

Official Gradle Test API предупреждает: debug mode использует suspended JVM на port 5005; при `forkEvery` и нескольких forked JVM может понадобиться повторный attach.

---

## Gradle JavaExec / application debug

Application plugin task `run` имеет type `JavaExec`.

CLI:

```bash

./gradlew run --debug-jvm

```

Custom task:

```kotlin

tasks.register<JavaExec>("runImporter") {

    classpath = sourceSets["main"].runtimeClasspath

    mainClass.set("com.example.Importer")

}

```

Debug:

```bash

./gradlew runImporter --debug-jvm

```

По умолчанию процесс ждёт debugger на port 5005.

---

### Custom debug options

```kotlin

tasks.named<JavaExec>("run") {

    debugOptions {

        enabled.set(true)

        port.set(5566)

        server.set(true)

        suspend.set(true)

    }

}

```

Для `Test` аналогично доступен `debugOptions`.

Не commit-ить `enabled=true` без причины: обычный build будет ждать debugger.

Лучше ad-hoc:

```bash

--debug-jvm

```

---

## Debug Gradle custom plugin

Plugin:

```kotlin

class QualityPlugin : Plugin<Project> {

    override fun apply(project: Project) {

        // breakpoint: configuration phase



        project.tasks.register("verifyArchitecture") {

            doLast {

                // breakpoint: execution phase

            }

        }

    }

}

```

Workflow:

```text

1. Открыть plugin source/buildSrc/included build.

2. Reload Gradle project.

3. Создать Gradle Debug configuration.

4. Включить Debug Gradle scripts.

5. Поставить breakpoint.

6. Запустить target task.

```

Проверить, что project реально использует source plugin:

```text

buildSrc

included build

composite build

published plugin version

pluginManagement resolution

```

Если используется published artifact из cache, breakpoint в local source может не сработать.

---

## Gradle Worker API

Custom task/plugin может запускать work через:

```text

WorkerExecutor

process isolation

classloader isolation

no isolation

```

Если work выполняется в отдельном process, debugger Gradle Daemon не обязательно остановит worker code.

Нужно определить isolation mode:

```text

noIsolation

classLoaderIsolation

processIsolation

```

Для `processIsolation` может потребоваться JDWP args worker JVM или временный переход к in-process/classloader mode для local diagnosis.

Такой переход меняет поведение и не является окончательным доказательством.

---

## Gradle Kotlin DSL debugging

`build.gradle.kts` компилируется в classes/scripts.

Проблемы:

- breakpoint unverified до script compilation;

- source mapping;

- script cache;

- stale generated accessor;

- IDE sync vs execution;

- wrong Gradle JVM;

- breakpoint в configuration, а ожидался execution.

Если breakpoint не срабатывает:

```text

Reload Gradle

stop daemons

invalidate only if evidence

verify task runs

enable Debug Gradle scripts

check source/build version

```

Не начинай с удаления всех caches.

---

## Gradle logging

CLI levels:

```bash

./gradlew test --stacktrace

./gradlew test --full-stacktrace

./gradlew test --info

./gradlew test --debug

```

Не путать:

```text

--debug

= очень подробный Gradle log level



--debug-jvm

= JDWP для forked Test/JavaExec process

```

Это принципиально разные options.

---

## Build Scan

```bash

./gradlew test --scan

```

Build Scan может показать:

- timeline;

- task execution;

- dependencies;

- cache hits/misses;

- critical path;

- environment;

- tests;

- failures;

- performance.

Перед публикацией scan проверить policy:

- source paths;

- usernames;

- environment;

- repository URLs;

- dependency names;

- CI data;

- terms/access.

В корпоративной среде использовать approved Develocity/scan configuration.

---

## Gradle dependency debugging

Все dependencies:

```bash

./gradlew dependencies

```

Configuration:

```bash

./gradlew app:dependencies \

  --configuration runtimeClasspath

```

Почему выбрана version:

```bash

./gradlew dependencyInsight \

  --dependency jackson-databind \

  --configuration runtimeClasspath

```

Сравнить:

```text

compileClasspath

runtimeClasspath

testRuntimeClasspath

```

Debugger обычно не нужен для dependency conflict.

---

## Maven dependency debugging

```bash

./mvnw dependency:tree

```

Filter:

```bash

./mvnw dependency:tree \

  -Dincludes=com.fasterxml.jackson.core:jackson-databind

```

Effective model:

```bash

./mvnw help:effective-pom

```

Active profiles:

```bash

./mvnw help:active-profiles

```

Common root causes:

- nearest-wins mediation;

- dependencyManagement override;

- plugin dependency vs project dependency;

- profile;

- parent/BOM;

- scope;

- optional/exclusion;

- classifier;

- local repository stale artifact.

---

## Dependency mismatch symptoms

```text

NoClassDefFoundError

ClassNotFoundException

NoSuchMethodError

AbstractMethodError

IncompatibleClassChangeError

ServiceConfigurationError

LinkageError

```

Debug steps:

```text

1. Identify missing/incompatible symbol.

2. Find runtime classpath.

3. Locate selected dependency version.

4. Find source of selection.

5. Compare IDE vs build tool vs packaged artifact.

6. Inspect duplicate classes.

7. Add explicit constraint/management only after root cause.

```

---

## Maven local repository

Default:

```text

~/.m2/repository

```

Problems:

- corrupted artifact;

- stale locally installed SNAPSHOT;

- wrong custom local repo;

- failed `.lastUpdated`;

- local plugin version shadows remote;

- settings mirror.

Диагностика:

```bash

./mvnw -U test

./mvnw -X test

```

Удалять только конкретный suspect artifact, не весь `~/.m2` без причины.

---

## Gradle caches

Common:

```text

~/.gradle/caches

project .gradle

configuration cache

build cache

```

Options:

```bash

./gradlew test --refresh-dependencies

./gradlew test --rerun-tasks

./gradlew test --no-build-cache

./gradlew test --no-configuration-cache

```

Не удалять весь `~/.gradle` первым шагом.

Сначала определить:

- dependency cache;

- task output cache;

- configuration cache;

- daemon state;

- project build outputs.

---

## Up-to-date и build cache

Task может не выполнить code из-за:

```text

UP-TO-DATE

FROM-CACHE

NO-SOURCE

SKIPPED

```

Debug breakpoint не сработает.

Force rerun:

```bash

./gradlew test --rerun-tasks

```

Disable build cache:

```bash

./gradlew test --no-build-cache

```

Для конкретной task проверить inputs/outputs и cacheability.

---

## Configuration Cache

Если bug только с configuration cache:

```bash

./gradlew task --configuration-cache

./gradlew task --no-configuration-cache

```

Искать:

- captured Project references;

- unsupported types;

- environment access;

- task action configuration;

- non-serializable state;

- eager configuration;

- build service usage.

Debugging configuration cache через breakpoint может менять timing, но root cause чаще виден в Gradle report.

---

## Maven profiles

Проверить:

```bash

./mvnw help:active-profiles

```

IDEA Maven Tool Window позволяет включать profiles.

Различия возникают из:

- activeByDefault;

- JDK;

- OS;

- property;

- file existence;

- settings.xml;

- CLI `-P`.

Профиль может менять:

- dependencies;

- plugins;

- properties;

- resources;

- modules.

Для reproducibility profiles должны быть явными и минимальными.

---

## Gradle project properties

Sources:

```text

-P property

system properties

gradle.properties

GRADLE_USER_HOME

project gradle.properties

environment-derived ORG_GRADLE_PROJECT_*

```

Пример:

```bash

./gradlew test -Penvironment=staging

```

Проверить final configuration, не логируя secrets.

---

## Environment mismatch

IntelliJ, terminal и CI могут различаться:

```text

JAVA_HOME

PATH

MAVEN_OPTS

MAVEN_ARGS

GRADLE_OPTS

JAVA_TOOL_OPTIONS

locale

timezone

encoding

proxy

certificates

credentials

working directory

HOME

Docker/WSL filesystem

```

Diagnostic output:

```bash

./mvnw -version

./gradlew --version

java -version

```

В IDEA проверить run configuration environment.

---

## Proxy и repository resolution

Maven:

```text

~/.m2/settings.xml

mirrors

servers

proxies

profiles/repositories

```

Gradle:

```text

repositories

credentials

systemProp.http.proxyHost

systemProp.https.proxyHost

certificate truststore

init scripts

```

Проблемы:

```text

401/403

PKIX path building failed

timeout

artifact not found

checksum mismatch

proxy authentication

mirror blocks repository

```

Debugger редко нужен. Сначала transport logs/config.

Не включать verbose logs с credentials без redaction.

---

## Debug build hang

### Maven

Если Maven завис:

1. получить PID;

2. снять thread dump:

   ```bash

   jcmd <pid> Thread.print

   ```

3. проверить child processes;

4. посмотреть network/locks;

5. проверить plugin;

6. использовать JFR при повторении.

### Gradle

```bash

./gradlew --status

jps -lv

jcmd <daemonPid> Thread.print

```

Проверить:

- Daemon;

- Test worker;

- compiler daemon;

- worker process.

В IDEA можно Attach to Process к нужной JVM.

---

## Типичные hang roots

```text

test waits on future

non-daemon application thread

deadlock

Testcontainers startup

Docker pull

repository download

file lock

Gradle worker queue

compiler daemon

forked JVM waiting for debugger

port conflict

external process stdout/stderr deadlock

```

Особенно частая причина:

```text

build пишет:

Listening for transport dt_socket at address: 5005

```

Это не hang — process ждёт debugger из-за `--debug-jvm` или debug property.

---

## Test process не завершается

Причины:

- non-daemon thread;

- executor не shutdown;

- embedded server;

- Testcontainers/resource leak;

- JDBC driver cleanup;

- Reactor scheduler;

- timer;

- forked process;

- Surefire shutdown mode.

Снять thread dump test JVM, а не только Maven/Gradle process.

---

## Parallel build/test debugging

Maven:

```bash

./mvnw -T 1 test

```

Gradle:

```bash

./gradlew test --no-parallel

```

Test parallelism настраивается отдельно от project task parallelism.

При debug временно уменьшить:

```text

one module/task

one test

one fork

one thread

```

Но затем воспроизвести normal parallel mode, если bug concurrency-related.

---

## Test filtering

### Maven Surefire

```bash

./mvnw -Dtest=DiscountServiceTest test

```

Method:

```bash

./mvnw -Dtest=DiscountServiceTest#shouldApplyCoupon test

```

### Gradle

```bash

./gradlew test \

  --tests "com.example.DiscountServiceTest"

```

Method:

```bash

./gradlew test \

  --tests "com.example.DiscountServiceTest.shouldApplyCoupon"

```

Фильтрация сокращает noise и время attach.

---

## Debug Spring Boot через build tool

### Maven

```bash

./mvnw spring-boot:run

```

В зависимости от plugin behavior application может запускаться с отдельными JVM semantics/options.

Для straightforward application debugging часто проще создать Spring Boot run configuration в IDEA.

Если bug только в plugin launch path, debug-ить именно:

```text

spring-boot:run configuration

profiles

JVM arguments

classpath

fork settings

```

### Gradle

```bash

./gradlew bootRun --debug-jvm

```

`bootRun` обычно основан на `JavaExec`, поэтому `--debug-jvm` подходит.

---

## JVM args: build vs application

Maven process options:

```text

MAVEN_OPTS

.mvn/jvm.config

Maven run configuration VM options

```

Test JVM options:

```text

Surefire/Failsafe argLine

systemPropertyVariables

toolchain

```

Gradle Daemon options:

```text

org.gradle.jvmargs

GRADLE_OPTS

Gradle JVM

```

Test/JavaExec JVM options:

```kotlin

tasks.test {

    jvmArgs("-Xmx1g")

}

```

```kotlin

tasks.named<JavaExec>("run") {

    jvmArgs("-Xmx1g")

}

```

Не путать:

```text

-Xmx для Gradle Daemon

≠ -Xmx test worker

≠ -Xmx application.

```

---

## Agents: JaCoCo, debugger, profiler

Forked JVM command может содержать:

```text

JaCoCo agent

JDWP agent

JFR

APM agent

Byte Buddy

Mockito agent

```

Конфликты:

- duplicate agents;

- argLine overwrite;

- port conflict;

- class transformation order;

- unsupported JDK;

- startup slowdown;

- test behavior changes.

При debugging начать с минимального agent set, но проверить, не исчез ли bug из-за удаления agent.

---

## Debug generated sources

Maven/Gradle могут генерировать:

```text

OpenAPI

protobuf

QueryDSL

MapStruct

jOOQ

annotation processor output

```

Если breakpoint не ставится:

- generated source directory marked correctly;

- source matches compiled class;

- generation task executed;

- no duplicate generated class;

- IDE sync;

- line debug info;

- correct module/classpath.

Do not edit generated output as permanent fix.

---

## Multi-module builds

### Maven reactor

```bash

./mvnw -pl orders-service -am test

```

`-pl` — selected projects.

`-am` — also make required dependencies.

Resume:

```bash

./mvnw -rf :orders-service

```

### Gradle

```bash

./gradlew :orders-service:test

```

Composite/included builds may execute plugin code from separate build.

Debugging must use exact task path/project.

---

## Run/Debug Configuration hygiene

Хорошее имя:

```text

Maven: orders-service single IT debug

Gradle: bootRun local debug

Gradle: plugin task script debug

Remote: Surefire 5005

Remote: Gradle Test 5005

```

Сохранять shared configurations в project только если:

- нет secrets;

- paths portable;

- environment generic;

- безопасны defaults.

Не commit-ить:

- access tokens;

- passwords;

- developer absolute paths;

- production host;

- private repository credentials.

---

## User journey 1: Maven test breakpoint не работает

Симптом:

> Breakpoint в JUnit test ignored при `mvn test`.

### Investigation

1. Test запускается из terminal.

2. Surefire uses forked JVM.

3. IDEA debugger ни к чему не подключён.

4. Maven `-X` не является interactive debug.

### Fix

```bash

./mvnw \

  -Dtest=DiscountServiceTest#shouldApplyCoupon \

  -Dmaven.surefire.debug \

  test

```

IDEA:

```text

Remote JVM Debug localhost:5005

```

### Verify

Console:

```text

Listening for transport dt_socket at address: 5005

```

Attach → breakpoint hits.

---

## User journey 2: Gradle task breakpoint не работает

Симптом:

> Breakpoint в `doLast` custom task не срабатывает.

### Checklist

```text

Task selected?

Task UP-TO-DATE?

Task FROM-CACHE?

Debug Gradle scripts enabled?

Breakpoint in configuration or execution?

Local source plugin actually used?

Worker process isolation?

Correct Gradle Daemon/JDK?

```

Commands:

```bash

./gradlew customTask --rerun-tasks --info

```

IDEA:

```text

Gradle Debug configuration

Debug Gradle scripts = enabled

```

Если task uses process-isolated Worker API, attach target may be worker process.

---

## User journey 3: CI-only dependency failure

Симптом:

```text

NoSuchMethodError: ObjectMapper.someMethod

```

Локально tests проходят.

### Не начинать с debugger

Maven:

```bash

./mvnw dependency:tree \

  -Dincludes=com.fasterxml.jackson.core:jackson-databind



./mvnw help:effective-pom

```

Gradle:

```bash

./gradlew dependencyInsight \

  --dependency jackson-databind \

  --configuration runtimeClasspath

```

Сравнить:

- lockfile;

- BOM;

- profile;

- repository;

- cache;

- packaged artifact;

- JDK;

- CI command.

Root cause обычно classpath/model, а не runtime logic.

---

## User journey 4: Gradle build завис после tests

Console показывает tests completed, build не заканчивается.

### Investigation

1. Найти test worker PID.

2. Снять thread dump.

3. Найти non-daemon threads.

4. Проверить executors/servers/Testcontainers.

5. Не attach только к Gradle Daemon.

Пример root:

```text

pool-3-thread-1

WAITING

custom ExecutorService not shutdown

```

Fix:

```java

@AfterEach

void shutdown() {

    executor.shutdownNow();

}

```

И regression check на resource cleanup.

---

## Profiling Maven/Gradle

IDEA позволяет profile Maven goals и Gradle-supported runs/tasks.

Когда:

- plugin/task CPU;

- slow test setup;

- allocation;

- annotation processing;

- code generation;

- custom build plugin.

Не profile entire build без narrowing: output будет dominated by framework/classloading/downloads.

Workflow:

```text

select slow phase/task

→ warm caches

→ profile specific goal/task

→ inspect application/plugin frames

→ compare clean/cached separately

```

---

## Build performance layers

```text

dependency download

configuration/model

task graph/lifecycle

compilation

annotation processing

tests

packaging

code generation

container image

publishing

```

Инструменты:

| Layer                 | Tool                        |
| --------------------- | --------------------------- |
| Maven model           | `-X`, effective POM         |
| Gradle configuration  | Build Scan, profile         |
| Dependency resolution | tree/insight                |
| Compilation           | compiler logs/JFR           |
| Tests                 | reports, profiler, debugger |
| Hang                  | thread dump                 |
| Task timeline         | Build Scan                  |
| Custom plugin CPU     | profiler/debugger           |

---

## Production and CI safety

Build debug может раскрыть:

- repository credentials;

- signing keys;

- environment variables;

- CI tokens;

- artifact URLs;

- source paths;

- customer fixtures.

Правила:

- не публиковать `--debug` logs без redaction;

- не прикладывать effective settings с secrets;

- JDWP только private/tunnel;

- не включать suspended debug в shared CI;

- не commit-ить debug ports/options;

- Build Scan только по approved policy;

- test fixtures без production data;

- cleanup forked processes;

- выключать temporary agents.

---

## Production case

### Симптом

CI pipeline Maven завис на integration tests после обновления Surefire/Failsafe configuration.

Команда добавила:

```text

-Dmaven.failsafe.debug

```

в shared CI variable, пытаясь получить «debug logs».

В результате forked test JVM:

```text

Listening for transport dt_socket at address: 5005

```

и ждала debugger бесконечно до CI timeout.

### Root cause

Команда перепутала:

```text

Maven -X

```

с:

```text

maven.failsafe.debug

```

Первое включает logs, второе включает suspended JDWP.

### Дополнительные риски

- debug port был опубликован внутри CI network;

- job держал test infrastructure;

- post-integration cleanup не выполнялся до timeout;

- database/container resources остались заняты.

### Fix

- удалить debug property из shared config;

- для logs использовать:

  ```bash

  ./mvnw -e -X verify

  ```

- для one-off interactive debug:

  ```bash

  ./mvnw -Dmaven.failsafe.debug verify

  ```

  только локально/в isolated runner;

- port-forward/tunnel;

- job timeout;

- cleanup trap;

- CI config lint.

### Senior conclusion

Слово `debug` в build tooling может означать либо verbose logging, либо JDWP suspension. Нужно понимать конкретный process и option semantics.

---

## Что упускают на Middle, но обязаны знать на Senior

1. Build orchestration JVM и forked test/application JVM — разные targets.

2. Maven POM декларативен; dependency/model issues расследуются effective model/logs, а не breakpoint-ами.

3. Gradle имеет client JVM и Daemon JVM, плюс test/JavaExec/workers.

4. IDE native runner может отличаться от Maven/Gradle runner.

5. `-X`/`--debug` logging не равны JDWP debug.

6. `--debug-jvm` относится к Gradle `Test`/`JavaExec`, а не универсально ко всему build.

7. Surefire/Failsafe debug properties suspend forked JVM на port 5005.

8. Failsafe integration tests следует запускать через `verify`, чтобы cleanup phases выполнялись.

9. Up-to-date/build cache может не выполнить task, поэтому breakpoint не сработает.

10. Parallel forks усложняют attach и могут потребовать отключения parallelism.

11. Daemon JDK, toolchain JDK, test JDK и app JDK могут различаться.

12. Debugger — плохой первый инструмент для dependency resolution.

13. Thread dump нужен от зависшего child process, а не всегда от orchestrator.

14. Agents и `argLine` могут конфликтовать.

15. Сборочный debugger должен завершаться воспроизводимым test/build fix, а не permanent debug options.

---

## Типичные ошибки и антипаттерны

### 1. Debug Maven process, ожидая breakpoint в forked test

Использовать Surefire/Failsafe remote debug.

### 2. `mvn -X` как JDWP

`-X` только logs.

### 3. Gradle `--debug` вместо `--debug-jvm`

`--debug` — logging.

### 4. Breakpoint в skipped task

Проверить `UP-TO-DATE`, `FROM-CACHE`, `SKIPPED`.

### 5. Удалить весь `.m2`/`.gradle`

Сначала локализовать cache layer/artifact.

### 6. Debug всех tests

Фильтровать один class/method.

### 7. Parallel test debug

Ограничить forks/threads, затем проверить normal mode.

### 8. Commit `debug=true`

Обычный build начинает ждать debugger.

### 9. Debug wrong JDK

Проверить runner/daemon/toolchain/test JDK.

### 10. Игнорировать source mismatch

Local source может не соответствовать plugin/artifact.

### 11. Direct `integration-test`

Можно пропустить cleanup. Использовать `verify`.

### 12. Attach к Daemon при зависшем test worker

Снять process tree/thread dumps.

---

## Практика руками

1. Debug JUnit test из gutter.

2. Запусти тот же test через Maven Surefire debug.

3. Подключись Remote 5005.

4. Debug Failsafe integration test через `verify`.

5. Измени debug port на 8000.

6. Сравни forked и `forkCount=0`.

7. Debug custom Maven Mojo.

8. Открой effective POM.

9. Проверь active profiles.

10. Построй Maven dependency tree.

11. Открой Gradle Tool Window.

12. Debug Gradle `test` task из IDEA.

13. Debug test через `--debug-jvm`.

14. Debug `run`/JavaExec через `--debug-jvm`.

15. Включи Debug Gradle scripts.

16. Поставь breakpoint в configuration phase.

17. Поставь breakpoint в `doLast`.

18. Создай task, который становится UP-TO-DATE.

19. Force `--rerun-tasks`.

20. Сравни cache on/off.

21. Проверь Gradle Daemon PIDs/status.

22. Выполни `--stop`.

23. Сравни daemon/no-daemon.

24. Проверь Gradle JVM selection.

25. Используй Java toolchain для test task.

26. Выполни `dependencyInsight`.

27. Воспроизведи NoSuchMethodError с двумя versions.

28. Сними thread dump зависшего test worker.

29. Найди non-daemon thread.

30. Profile custom Maven/Gradle task.

31. Создай multi-module targeted command.

32. Проверь environment mismatch IDEA vs terminal.

33. Добавь JaCoCo и проверь `argLine`.

34. Debug generated source.

35. Удали temporary debug config/options после investigation.

---

## Interview questions

1. Почему breakpoint в Maven test может не сработать?

2. Чем Maven JVM отличается от Surefire forked JVM?

3. Как debug-ить Failsafe integration test?

4. Чем Gradle client отличается от Daemon?

5. Как debug-ить Gradle Test task?

6. Чем `--debug` отличается от `--debug-jvm`?

7. Как debug-ить `build.gradle.kts`?

8. Почему task breakpoint может не сработать из-за cache?

9. Как расследовать build hang?

10. Как понять dependency conflict без debugger?

---

## 50 follow-up questions

1. Что такое Maven lifecycle?

2. Что такое Maven goal?

3. Где исполняется Mojo?

4. Что делает Surefire?

5. Что делает Failsafe?

6. Почему tests fork-аются?

7. Какой port использует Surefire debug?

8. Как изменить debug port?

9. Что делает `forkCount=0`?

10. Что такое `mvnDebug`?

11. Чем `mvn -X` отличается от `mvnDebug`?

12. Где лежат Surefire reports?

13. Где лежат Failsafe reports?

14. Почему нужно запускать `verify`?

15. Что такое `argLine`?

16. Как JaCoCo конфликтует с `argLine`?

17. Что такое Maven effective POM?

18. Как увидеть active profiles?

19. Как построить dependency tree?

20. Что такое Maven Wrapper?

21. Что такое Gradle client JVM?

22. Что такое Gradle Daemon?

23. Могут ли client и Daemon использовать разные JDK?

24. Как остановить Gradle Daemon?

25. Что делает `--no-daemon`?

26. Что такое Gradle configuration phase?

27. Что такое execution phase?

28. Как debug-ить Gradle scripts?

29. Почему breakpoint в task не срабатывает?

30. Что значит UP-TO-DATE?

31. Что значит FROM-CACHE?

32. Что делает `--rerun-tasks`?

33. Что делает `--no-build-cache`?

34. Как debug-ить Gradle test JVM?

35. Что делает `--debug-jvm`?

36. Как debug-ить JavaExec?

37. Что такое Worker API?

38. Почему process isolation требует отдельного attach?

39. Как фильтровать один Gradle test?

40. Как фильтровать один Maven test?

41. Чем Gradle `--info` отличается от `--debug`?

42. Что показывает Build Scan?

43. Как работает `dependencyInsight`?

44. Почему IDE runner отличается от build tool?

45. Какие JDK могут различаться в build?

46. Как найти зависший child JVM?

47. Почему process может ждать на port 5005?

48. Когда profiler лучше debugger?

49. Какие build logs могут содержать secrets?

50. Чем должно завершиться build investigation?

---

## Шпаргалка на 30 секунд

- Сначала определить target JVM.

- Maven process ≠ Surefire/Failsafe test JVM.

- Gradle client ≠ Daemon ≠ test worker ≠ JavaExec.

- Maven unit tests:

  ```bash

  ./mvnw -Dmaven.surefire.debug test

  ```

- Maven integration tests:

  ```bash

  ./mvnw -Dmaven.failsafe.debug verify

  ```

- Gradle tests:

  ```bash

  ./gradlew test --debug-jvm

  ```

- Gradle application:

  ```bash

  ./gradlew run --debug-jvm

  ```

- `mvn -X` / Gradle `--debug` = logs.

- `--debug-jvm` / debug property = JDWP.

- Debug Gradle scripts для `build.gradle(.kts)`.

- POM debug через effective POM/profiles/logs.

- Task skipped/cache → breakpoint не сработает.

- Use Wrapper для parity с CI.

- Проверить JDK всех layers.

- Dependency conflict → tree/insight.

- Hang → thread dump нужного process.

- Parallelism временно уменьшить.

- Не commit-ить permanent debug suspension.

- JDWP только private/tunnel.

- Финал — reproducible fix и regression test.

---

## Что почитать дальше

1. [IntelliJ IDEA — Maven Tool Window](https://www.jetbrains.com/help/idea/maven-projects-tool-window.html) — projects, lifecycle, plugins, profiles и execution.

2. [IntelliJ IDEA — Maven Goals](https://www.jetbrains.com/help/idea/work-with-maven-goals.html) — запуск и debugging goals.

3. [IntelliJ IDEA — Maven Run/Debug Configuration](https://www.jetbrains.com/help/idea/run-debug-configuration-maven.html) — runner, Maven version, JRE, goals и arguments.

4. [IntelliJ IDEA — Testing in Maven](https://www.jetbrains.com/help/idea/work-with-tests-in-maven.html) — test running и remote debugging.

5. [Maven Surefire — Debugging Tests](https://maven.apache.org/surefire/maven-surefire-plugin/examples/debugging.html) — `maven.surefire.debug`, forked и non-forked tests.

6. [Maven Failsafe — Debugging Tests](https://maven.apache.org/surefire/maven-failsafe-plugin/examples/debugging.html) — `maven.failsafe.debug`.

7. [Maven Failsafe Plugin](https://maven.apache.org/surefire/maven-failsafe-plugin/) — integration-test/verify lifecycle и reports.

8. [Maven — Dependency Mechanism](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html) — mediation, management и scopes.

9. [IntelliJ IDEA — Gradle Tool Window](https://www.jetbrains.com/help/idea/jetgradle-tool-window.html) — projects, tasks, dependencies и configurations.

10. [IntelliJ IDEA — Gradle Tasks](https://www.jetbrains.com/help/idea/work-with-gradle-tasks.html) — run/debug tasks and scripts.

11. [IntelliJ IDEA — Gradle Run/Debug Configuration](https://www.jetbrains.com/help/idea/run-debug-gradle.html) — task arguments и Debug Gradle scripts.

12. [IntelliJ IDEA — Testing in Gradle](https://www.jetbrains.com/help/idea/work-with-tests-in-gradle.html) — delegated test execution и script debugging.

13. [Gradle — Daemon](https://docs.gradle.org/current/userguide/gradle_daemon.html) — client/Daemon JVM model и compatibility.

14. [Gradle — Testing JVM Projects](https://docs.gradle.org/current/userguide/java_testing.html) — forked test JVMs, parallelism и filtering.

15. [Gradle Test API](https://docs.gradle.org/current/dsl/org.gradle.api.tasks.testing.Test.html) — `--debug-jvm`, debug options и fork settings.

16. [Gradle JavaExec API](https://docs.gradle.org/current/dsl/org.gradle.api.tasks.JavaExec.html) — application/debug process options.

17. [Gradle — Command-Line Interface](https://docs.gradle.org/current/userguide/command_line_interface.html) — logging, dependencies, scans и execution flags.

18. [Gradle — Build Environment](https://docs.gradle.org/current/userguide/build_environment.html) — JVM args, properties и precedence.

19. [Gradle — Troubleshooting Builds](https://docs.gradle.org/current/userguide/troubleshooting.html) — common build failures.

20. [IntelliJ IDEA — Remote Debug](https://www.jetbrains.com/help/idea/tutorial-remote-debug.html) — JDWP attach workflow.

---

## Недостающие смежные темы

- [[13_IntelliJ_Tooling_Debug/IntelliJ Debugging Master Map|IntelliJ Debugging Master Map]] — breakpoints, frames, profiler и remote tooling.

- [[13_IntelliJ_Tooling_Debug/Breakpoints Advanced|Breakpoints Advanced]] — conditions, filters и user journey.

- [[13_IntelliJ_Tooling_Debug/Debugger Watches and Frames|Debugger Watches and Frames]] — target frames и state inspection.

- [[13_IntelliJ_Tooling_Debug/Evaluate Expression|Evaluate Expression]] — expression execution и side effects.

- Maven Master Map — lifecycle, POM, dependency mediation и plugins.

- Gradle Master Map — task graph, daemon, cache и plugins.

- JUnit 5 — engines, lifecycle, extensions и parallel execution.

- [[06_Spring_Enterprise/Testcontainers|Testcontainers]] — integration-test infrastructure и cleanup.

- Dependency Management — BOM, constraints, conflicts и reproducibility.

- JVM Class Loading — NoClassDefFoundError, linkage и classloader isolation.

- JFR Async Profiler — build/test CPU, allocations и locks.

- [[13_IntelliJ_Tooling_Debug/Remote Debug Java|Remote JVM Debug]] — JDWP, tunnels и security.

- [[11_Docker_Kubernetes_DevOps/CI CD for Java|CI CD for Java]] — parity между local и CI builds.

- [[12_Observability_Production/Production Debugging Master Map|Production Debugging Master Map]] — выбор минимально инвазивного инструмента.
