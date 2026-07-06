---
type: skill
area: Java Core
level: senior
status: repeat
current_score: 3
target_score: 4
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - java-core
related:
---

# Java 21 to Java 25 — тренажёр Senior-уровня

> Формат: **без готовых решений к вопросам**.

> Цель: не заучить список JEP-ов, а понимать, что из Java 21–25 реально влияет на backend-код, concurrency, observability, API-дизайн, performance и migration strategy.

---

## TL;DR

Java 21 и Java 25 — LTS-вехи, между которыми Java сильно продвинулась в сторону более выразительного кода, дешёвой concurrency, лучшего startup/runtime performance, новых JFR-инструментов и постепенного ухода от старых unsafe/native-механизмов. Для Senior Java Backend главное: virtual threads, structured concurrency, scoped values, pattern matching, sequenced collections, stream gatherers, FFM API, JFR improvements, AOT/Leyden-направление и понимание preview/incubator/final статуса фич.

---

## Mental model

Представь Java 21–25 как модернизацию большого enterprise-завода без остановки производства.

Java 21 — новый стабильный цех: virtual threads уже можно брать в production, pattern matching и sequenced collections стали частью нормального языка/collections API.

Java 22–24 — экспериментальные и промежуточные линии: stream gatherers, FFM API, scoped values, structured concurrency, constructor improvements, class-file API.

Java 25 — следующая LTS-станция: часть идей стабилизировалась, часть всё ещё preview/incubator, но направление уже понятно — проще писать concurrent/backend-код, легче наблюдать JVM, меньше memory overhead, больше AOT/startup tooling.

Где метафора ломается: новая версия Java — это не “автоматически быстрее и лучше”. Если фича preview/incubator, её нельзя бездумно тащить в долгоживущий enterprise-код. Senior обязан отделять production-ready от экспериментального и понимать migration cost.

---

## Как это работает внутри

### 1. Release model: LTS vs non-LTS

Сейчас Java выходит по регулярному 6-месячному ритму. Для enterprise обычно важны LTS-релизы:

- Java 17 — предыдущая массовая база.

- Java 21 — LTS, релиз 2023.

- Java 25 — LTS, релиз 2025.

- Java 22/23/24 — промежуточные релизы с preview/incubator/final фичами.

Senior-нюанс: “у нас Java 21” не значит “мы используем все фичи Java 21”. Может быть runtime 21, но source/target 17, старый Spring Boot, старый Gradle/Maven, старые Docker images и запрет preview features.

---

### 2. Что такое final / preview / incubator / experimental

Перед изучением фич нужно разделять статусы:

- **Final / delivered feature** — можно рассматривать для production при нормальной поддержке tooling.

- **Preview** — фича языка/API доступна для обратной связи, требует `--enable-preview`, может измениться.

- **Incubator** — API в incubator module, может существенно измениться.

- **Experimental** — включается осторожно, часто JVM/runtime-level feature.

Ошибка Senior-кандидата: говорить про preview-фичу как про стабильную production-базу.

---

### 3. Java 21: что реально важно

#### Virtual Threads

Virtual threads — lightweight threads для thread-per-task/thread-per-request style. Они уменьшают стоимость blocking-style кода, но не отменяют лимиты:

- DB connection pool;

- remote service latency;

- rate limits;

- socket/file descriptors;

- backpressure;

- CPU-bound bottlenecks;

- pinning/monitoring issues.

Ключевой production-вопрос: “что произойдёт, если заменить fixed thread pool на virtual threads, но оставить DB pool = 20?”

---

#### Sequenced Collections

Добавлены интерфейсы для коллекций с определённым encounter order:

- `SequencedCollection`

- `SequencedSet`

- `SequencedMap`

Идея: единый API для first/last/reversed, вместо разных костылей у `List`, `Deque`, `LinkedHashMap`, `SortedSet`.

Senior-нюанс: это не “новая коллекция”, а унификация API для ordered collections.

---

#### Pattern Matching for switch

`switch` стал мощнее: можно switch-ить по типам и pattern-ам.

Полезно для:

- sealed hierarchies;

- command/event processing;

- DTO/message dispatch;

- cleaner domain branching.

Риск: если заменить polymorphism большим switch-ем везде, получишь procedural code вместо object-oriented/domain design.

---

#### Record Patterns

Record patterns позволяют destructuring records в pattern matching.

Это удобно для:

- immutable DTO;

- domain events;

- nested data structures;

- sealed hierarchies.

Риск: не превращать business logic в глубокий destructuring-монстр.

---

### 4. Java 22–24: что надо знать, даже если не используешь

#### FFM API

Foreign Function & Memory API стал final в Java 22. Он нужен для безопасной и контролируемой работы с native code/memory как современная альтернатива JNI/Unsafe в части сценариев.

Backend-кандидату обычно достаточно понимать:

- зачем это появилось;

- почему JNI/Unsafe — риск;

- где это встречается: high-performance libs, native integrations, off-heap memory, database/crypto/compression bindings.

---

#### Stream Gatherers

Stream Gatherers стали final в Java 24. Они дают extension point для custom intermediate stream operations.

Ментально:

- `Collector` расширяет terminal operation.

- `Gatherer` расширяет intermediate operation.

Практический смысл:

- windows;

- sliding windows;

- stateful transformations;

- short-circuiting;

- complex stream processing without collecting everything first.

Риск: не делать из каждого pipeline “магический gatherer”, если обычный цикл понятнее.

---

#### Synchronize Virtual Threads without Pinning

Java 24 улучшила ситуацию с `synchronized` и virtual threads: виртуальный поток больше не должен pin-ить carrier thread при входе в synchronized method/block. Но это не означает, что locks перестали быть bottleneck.

Senior-нюанс: pinning и contention — разные проблемы. Убрать pinning ≠ убрать конкуренцию за lock.

---

#### Simple/Compact source files and instance main methods

Эта линия упрощает Java для обучения, скриптов и маленьких CLI/programs.

Для Senior backend это не главная production-фича, но полезно:

- для quick experiments;

- для training snippets;

- для documentation examples;

- для onboarding juniors.

---

#### Class-File API

API для чтения/генерации/трансформации class files.

Важно для:

- frameworks;

- agents;

- bytecode tooling;

- build tools;

- observability/security instrumentation.

Backend-разработчику не обязательно писать bytecode вручную, но полезно понимать, почему Spring/Mockito/ByteBuddy/agents зависят от изменений class-file/tooling.

---

### 5. Java 25: что важно как следующая LTS-точка

#### Scoped Values

Scoped Values — механизм безопасной передачи immutable/contextual data в рамках динамического scope, особенно в связке с virtual threads и structured concurrency.

Ментально: это более контролируемая альтернатива `ThreadLocal` для request context, trace id, security context, tenant id — но не “просто новый ThreadLocal”.

Production-вопрос: “что будет с ThreadLocal-heavy framework code при массовом переходе на virtual threads?”

---

#### Structured Concurrency

В Java 25 это всё ещё preview. Идея: группа связанных concurrent tasks должна жить как единая структура — с нормальной cancellation, error propagation и lifecycle.

Полезно для:

- fan-out HTTP calls;

- параллельных запросов к сервисам;

- timeouts/cancellation;

- request-scoped concurrent work.

Senior-нюанс: preview status важен. Концепцию знать надо, но тащить в прод надо только с пониманием политики компании.

---

#### Stable Values

Preview-фича для ленивой и безопасной инициализации значений, которые после инициализации не меняются.

Senior-смысл: потенциально лучше, чем самодельные lazy holders, volatile+DCL и “почти immutable” кеши, но пока preview.

---

#### Compact Object Headers

Experimental/VM-level тема: уменьшение размера object header, потенциально меньше memory footprint для object-heavy workloads.

Backend-смысл:

- много мелких объектов = memory overhead;

- object headers влияют на heap footprint;

- не надо обещать “ускорит всё”, нужно benchmark/profile.

---

#### JFR improvements

Java 25 включает новые JFR-направления: CPU-time profiling, cooperative sampling, method timing/tracing.

Senior-смысл: observability JVM становится глубже. Нужно уметь не только “запустить JFR”, но и понимать, какие события/профили полезны для CPU, latency, allocation, lock contention, virtual threads.

---

#### AOT / Leyden-направление

AOT Command-Line Ergonomics и AOT Method Profiling связаны с направлением улучшения startup/warmup.

Backend-смысл:

- актуально для cloud/serverless/short-lived services;

- не равно GraalVM Native Image;

- требует измерений startup, warmup, footprint.

---

### 6. Что НЕ надо делать

- Не говорить “Java 25 всё заменила”.

- Не использовать preview-фичи в production без политики.

- Не думать, что virtual threads решают CPU-bound задачи.

- Не думать, что scoped values — просто ThreadLocal v2.

- Не тащить pattern matching туда, где polymorphism лучше.

- Не использовать stream gatherers ради “красоты”, если цикл понятнее.

- Не путать JDK version, language level, bytecode target, runtime image и Docker base image.

---

## Senior answer (30-60 секунд на собесе)

Собери ответ сам по этой структуре:

1. Назови Java 21 и Java 25 как LTS-вехи.

2. Скажи, что Java 21 дала production-ready virtual threads, sequenced collections, pattern matching for switch, record patterns.

3. Скажи, что между 22–24 появились/стабилизировались FFM API, stream gatherers, improvements вокруг virtual threads, class-file API.

4. Скажи, что Java 25 усиливает Loom/JVM/serviceability-направление: scoped values, structured concurrency preview, JFR improvements, compact object headers, AOT ergonomics.

5. Объясни, что Senior должен отделять final от preview/incubator.

6. Назови главный backend-impact: concurrency model, observability, startup/warmup, memory footprint, cleaner domain code.

7. Назови главный риск: migration без benchmark, без compatibility checks и без понимания framework/tooling support.

---

## Production case

Сценарий для самостоятельного разбора:

> Команда мигрировала сервис с Java 17 на Java 21 и заменила `Executors.newFixedThreadPool(200)` на `Executors.newVirtualThreadPerTaskExecutor()`. На тестовом стенде throughput вырос. В production latency p95 ухудшился, DB начала отдавать timeout, а downstream-сервис стал rate-limit-ить запросы.

Разбери сам:

1. Почему virtual threads могли увеличить давление на DB/downstream?

2. Какую роль играет DB connection pool?

3. Почему “больше concurrency” не равно “больше throughput”?

4. Какие метрики надо сравнить до/после?

5. Как ограничивать concurrency при virtual threads?

6. Где нужны timeouts/cancellation?

7. Как JFR/thread dump помогут?

8. Что проверить по ThreadLocal/context propagation?

9. Что делать с synchronized/lock-heavy кодом?

10. Как составить rollback plan?

Ожидаемый уровень Senior: не “virtual threads плохие”, а “они сняли один лимит — platform threads — и вскрыли другие лимиты системы”.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **LTS не равно automatic migration**

   Нужно проверять framework compatibility, bytecode target, build plugins, Docker image, monitoring agents, GC flags, deprecated/removed APIs.

2. **Virtual threads решают thread scalability, а не все bottlenecks**

   DB pool, downstream limits, locks, CPU, memory, rate limits остаются.

3. **Preview/incubator нельзя продавать как стабильную базу**

   На собесе Senior обязан явно сказать статус фичи.

4. **Pattern matching — не замена архитектуры**

   Большой `switch` по типам может быть хуже polymorphism/visitor/strategy.

5. **Scoped values — не просто новый ThreadLocal**

   Нужно понимать scope, immutability, propagation и связку с structured concurrency.

6. **Modern Java требует modern tooling**

   Старый Maven/Gradle, старый Spring Boot, старый Mockito/ByteBuddy/agent могут ломаться раньше, чем бизнес-код.

7. **JFR/JVM serviceability — часть modern Java**

   Senior должен знать не только синтаксис, но и как новая JVM помогает расследовать latency/CPU/locks/virtual threads.

---

## Типичные ошибки и антипаттерны

### 1. Миграция Java version без проверки source/target/runtime

```xml

<!-- build говорит одно, runtime другое, IDE третье -->

<maven.compiler.source>17</maven.compiler.source>

<maven.compiler.target>17</maven.compiler.target>

```

Почему опасно:

- код может компилироваться под 17, но запускаться на 21/25;

- часть language features недоступна;

- runtime behavior/JVM flags могут измениться;

- Docker image может быть не тем, что локально.

---

### 2. Virtual threads без ограничения concurrency

```java

import java.util.concurrent.Executors;



class Example {

    void runManyTasks(java.util.List<Runnable> tasks) throws Exception {

        try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {

            for (Runnable task : tasks) {

                executor.submit(task);

            }

        }

    }

}

```

Почему опасно:

- можно отправить слишком много одновременных DB/HTTP calls;

- virtual threads дешёвые, но внешние ресурсы нет;

- нужен bulkhead/semaphore/rate limit/pool limits/timeouts.

---

### 3. Pattern matching switch как помойка бизнес-логики

```java

sealed interface Command permits CreateUser, DeleteUser {}



record CreateUser(String email) implements Command {}

record DeleteUser(long id) implements Command {}



class Handler {

    void handle(Command command) {

        switch (command) {

            case CreateUser c -> {

                // 150 строк бизнес-логики

            }

            case DeleteUser d -> {

                // ещё 150 строк

            }

        }

    }

}

```

Почему плохо:

- switch становится god-method;

- сложнее тестировать;

- растёт coupling;

- polymorphism/handler registry/strategy может быть чище.

---

### 4. ThreadLocal-heavy код на virtual threads

```java

class ContextHolder {

    static final ThreadLocal<String> TENANT = new ThreadLocal<>();

}

```

Почему надо быть осторожным:

- virtual threads много;

- ThreadLocal context может раздувать memory footprint;

- context propagation между задачами требует дисциплины;

- scoped values могут быть более подходящей моделью для immutable request context.

---

### 5. Preview feature в production API

```java

// Условный пример: код требует --enable-preview

```

Почему опасно:

- API/синтаксис может измениться;

- нужен `--enable-preview` на compile и run;

- tooling/CI/IDE/static analysis могут вести себя неодинаково;

- долгоживущий enterprise-код получает migration debt.

---

### 6. Stream Gatherer ради “красоты”

```java

// Если обычный цикл проще и понятнее,

// не надо усложнять pipeline ради новой фичи.

```

Почему плохо:

- хуже onboarding;

- сложнее debug;

- неочевидный state;

- custom intermediate operation требует хороших тестов.

---

## Практика руками

### Задача 1 — migration checklist Java 17 → 21 → 25

Составь checklist для сервиса:

- build tool;

- compiler source/target/release;

- Docker base image;

- Spring Boot version;

- testcontainers;

- Mockito/ByteBuddy;

- agents/APM;

- JVM flags;

- GC flags;

- CI image;

- preview flags;

- performance baseline.

Результат:

- таблица “что проверить / где проверить / какой риск”.

---

### Задача 2 — virtual threads lab

Сделай 3 версии программы с 10_000 tasks, каждая task делает `Thread.sleep(100)`:

1. fixed thread pool;

2. cached thread pool;

3. virtual thread per task.

Результат:

- время выполнения;

- количество потоков;

- thread dump;

- вывод: что именно ускорилось, а что нет.

---

### Задача 3 — virtual threads + limited resource

Смоделируй DB pool через `Semaphore(20)`.

Запусти 10_000 virtual-thread tasks, каждая должна пройти через semaphore.

Результат:

- сравни с задачей 2;

- объясни, почему внешний лимит стал bottleneck;

- напиши, как это связано с production-case.

---

### Задача 4 — pattern matching refactor

Возьми старый код:

```java

if (event instanceof UserCreated) {

    ...

} else if (event instanceof UserDeleted) {

    ...

}

```

Перепиши через:

- sealed interface;

- records;

- pattern matching switch.

Результат:

- где стало лучше;

- где стало хуже;

- когда лучше registry of handlers.

---

### Задача 5 — Sequenced Collections

Сделай примеры для:

- `ArrayList`;

- `LinkedHashSet`;

- `LinkedHashMap`.

Проверь:

- first element;

- last element;

- reversed view;

- mutation через reversed view, если применимо.

Результат:

- таблица поведения;

- где новый API улучшает читаемость.

---

### Задача 6 — Stream Gatherers

На Java 24+ сделай pipeline:

- sliding window;

- fixed window;

- scan/fold;

- mapConcurrent.

Результат:

- где gatherer лучше обычного collector;

- где обычный цикл понятнее;

- как тестировать stateful gatherer.

---

### Задача 7 — JFR before/after

Сделай небольшой service/lab с:

- CPU-bound endpoint;

- blocking I/O endpoint;

- many virtual threads;

- lock contention.

Сними JFR:

```bash

jcmd <pid> JFR.start duration=60s filename=profile.jfr

```

Результат:

- какие события видишь;

- чем отличаются проблемы CPU/lock/I/O;

- как modern JDK помогает observability.

---

### Задача 8 — preview feature policy

Напиши policy для команды:

- можно ли использовать preview features;

- можно ли использовать incubator API;

- где можно: sandbox/lab/internal tooling;

- где нельзя: public API/core domain;

- как мигрировать при изменении preview.

Результат:

- короткий ADR в Obsidian.

---

## Interview questions

1. Почему Java 21 важна для backend?

2. Какие фичи Java 21 ты реально использовал бы в production?

3. Что такое virtual threads?

4. Как virtual threads отличаются от platform threads?

5. Что virtual threads НЕ решают?

6. Почему virtual threads могут ухудшить ситуацию с DB/downstream?

7. Что такое pinning virtual threads?

8. Что изменилось в Java 24 вокруг synchronized и virtual threads?

9. Что такое structured concurrency?

10. Почему structured concurrency всё ещё требует осторожности, если она preview?

11. Что такое scoped values?

12. Чем scoped values отличаются от ThreadLocal?

13. Где scoped values полезны в backend?

14. Что такое sequenced collections?

15. Чем `reversed()` view отличается от копии?

16. Что дал pattern matching for switch?

17. Где pattern matching switch ухудшает архитектуру?

18. Что такое record patterns?

19. Как sealed classes усиливают pattern matching?

20. Что такое Stream Gatherers?

21. Чем gatherer отличается от collector?

22. Когда gatherer лучше обычного цикла?

23. Что такое FFM API и почему это не просто JNI?

24. Почему Unsafe постепенно ограничивают?

25. Что такое Class-File API и кому он нужен?

26. Почему AOT-направление важно для cloud/serverless?

27. Что такое Compact Object Headers?

28. Почему уменьшение object header может быть важно для object-heavy workloads?

29. Какие JFR improvements в Java 25 важны для production?

30. Что значит preview/incubator/final?

31. Как бы ты мигрировал Spring Boot сервис с Java 17 на 21?

32. Какие риски миграции на Java 25?

33. Почему “новая Java” может сломать agents/APM?

34. Как проверить, что Docker image реально использует нужный JDK?

35. Что спросишь у команды перед включением preview feature?

36. Почему source/target/release важны?

37. Как Java 21–25 влияет на стиль domain code?

38. Как Java 21–25 влияет на concurrency model?

39. Как Java 21–25 влияет на observability?

40. Какие фичи Java 25 ты бы НЕ стал тащить в production сразу?

---

## Follow-up вопросы с подвохом

1. Если virtual threads дешёвые, почему нельзя сделать миллион запросов к БД одновременно?

2. Если scoped values лучше ThreadLocal, почему ThreadLocal не исчез?

3. Если pattern matching for switch удобен, почему не надо всё писать через switch?

4. Если structured concurrency выглядит идеально, почему её статус preview имеет значение?

5. Если Java 25 LTS, значит ли это, что все JEP-ы в ней final?

6. Может ли приложение работать на JDK 21, но не использовать language level 21?

7. Почему `--enable-preview` должен быть и на compile, и на run?

8. Почему AOT в JDK не равно GraalVM Native Image?

9. Почему JFR лучше, чем просто “посмотреть CPU в top”?

10. Почему Java version upgrade может сломать Mockito/ByteBuddy/agents?

11. Почему virtual threads могут улучшить debuggability по сравнению с reactive chains?

12. Почему stream gatherers могут ухудшить поддержку кода?

13. Почему compact object headers требуют benchmark, а не веры?

14. Почему FFM API важен даже backend-разработчику, который не пишет native code?

15. Какие фичи Java 21–25 полезны для juniors, но не являются core backend advantage?

---

## Шпаргалка на 30 секунд

- Java 21 и 25 — LTS-вехи; 22/23/24 — промежуточные релизы.

- Java 21: virtual threads, sequenced collections, pattern matching switch, record patterns.

- Virtual threads уменьшают цену blocking style, но не решают DB/downstream/CPU/backpressure.

- Java 24: Stream Gatherers final, FFM API уже final с 22, улучшения вокруг virtual threads/JFR/JVM.

- Java 25: scoped values final, structured concurrency preview, JFR/AOT/object-header направления.

- Всегда различай final / preview / incubator / experimental.

- Senior говорит не “новая Java крутая”, а “где production value, где risk, где migration plan”.

---

## Что почитать дальше

1. [OpenJDK — JDK 21 Project Page](https://openjdk.org/projects/jdk/21/)

   Официальный список JEP-ов Java 21: удобно как карта LTS-фич.

2. [OpenJDK — JDK 25 Project Page](https://openjdk.org/projects/jdk/25/)

   Официальный список JEP-ов Java 25: обязательно разделить final/preview/experimental.

3. [JEP 444 — Virtual Threads](https://openjdk.org/jeps/444)

   Главная фича Java 21 для backend. Читать goals/non-goals и motivation.

4. [JEP 431 — Sequenced Collections](https://openjdk.org/jeps/431)

   Почему появился единый API для ordered collections.

5. [JEP 441 — Pattern Matching for switch](https://openjdk.org/jeps/441)

   Читать не только синтаксис, а dominance/exhaustiveness/null behavior.

6. [JEP 485 — Stream Gatherers](https://openjdk.org/jeps/485)

   Для понимания extension point для custom intermediate stream operations.

7. [JEP 506 — Scoped Values](https://openjdk.org/jeps/506)

   Для понимания request context без ThreadLocal-heavy подхода.

8. [JEP 505 — Structured Concurrency](https://openjdk.org/jeps/505)

   Читать с пометкой: preview. Важна концепция cancellation/error propagation.

9. [JEP 491 — Synchronize Virtual Threads without Pinning](https://openjdk.org/jeps/491)

   Чтобы не нести старые мифы про synchronized и virtual threads после Java 24.

10. [JEP 519 — Compact Object Headers](https://openjdk.org/jeps/519)

   Для JVM/performance направления: memory footprint object-heavy workloads.

---

## Недостающие смежные темы

- [[04_Concurrency/Virtual Threads|Virtual Threads]] — отдельный глубокий граф: carrier threads, pinning, ThreadLocal, pools, DB limits.

- Structured Concurrency — cancellation, failure propagation, fan-out/fan-in.

- Scoped Values — request context, trace id, tenant id, ThreadLocal replacement boundaries.

- Pattern Matching and Sealed Types — switch exhaustiveness, sealed hierarchies, records.

- Sequenced Collections — API design и migration с List/Deque/LinkedHashMap.

- Stream Gatherers — custom intermediate operations.

- FFM API — native interop, memory segments, replacement for JNI/Unsafe scenarios.

- JFR Modern Profiling — CPU-time, method timing, virtual threads, lock contention.

- Java Migration Strategy — 17→21→25 migration checklist.

- Preview and Incubator Policy — как использовать новые фичи без production-долга.

- AOT and Project Leyden — startup/warmup/cloud-native Java.

- Compact Object Headers — JVM memory layout и footprint.

---

## Критерии закрытия темы

- [ ] Могу объяснить разницу Java 21 LTS и Java 25 LTS.

- [ ] Могу назвать главные backend-фичи Java 21.

- [ ] Могу объяснить virtual threads и их ограничения.

- [ ] Могу объяснить DB/downstream bottleneck при virtual threads.

- [ ] Могу объяснить sequenced collections.

- [ ] Могу объяснить pattern matching switch и sealed hierarchy.

- [ ] Могу объяснить scoped values vs ThreadLocal.

- [ ] Могу объяснить structured concurrency и preview status.

- [ ] Могу объяснить stream gatherers.

- [ ] Могу отличить final/preview/incubator/experimental.

- [ ] Могу составить migration checklist Java 17→21.

- [ ] Могу назвать риски Java 25 upgrade.

- [ ] Могу объяснить AOT/JFR/compact object headers как направления JVM.

- [ ] Могу ответить на 30+ вопросов выше без подглядывания.

---

## Самооценка

| Критерий | 0 | 1 | 2 | 3 | 4 | 5 |

|---|---:|---:|---:|---:|---:|---:|

| Java 21 features | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Java 25 features | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Virtual threads | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Modern language features | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Migration strategy | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Production risks | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Готов к Senior follow-up | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

---

## Связанные темы

- [[03_Java_Core/Java Core Master Map|Java Core Master Map]]

- [[04_Concurrency/Virtual Threads|Virtual Threads]]

- Structured Concurrency

- Scoped Values

- Pattern Matching and Sealed Types

- Sequenced Collections

- Stream Gatherers

- FFM API

- JFR Modern Profiling

- Java Migration Strategy

- Preview and Incubator Policy

- AOT and Project Leyden
