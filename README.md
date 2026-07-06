<div align="center">

<img src="Road-to-USA/assets/road-to-usa-banner.png" alt="ROAD TO USA — система подготовки Java Backend Engineer" width="100%">

# ROAD TO USA

### Инженерная система подготовки к Java Backend-интервью уровня Middle+ / Senior

**Не курс по синтаксису. Не коллекция ответов для зубрёжки. Не обещание оффера за 30 дней.**

Это Obsidian-vault, который превращает знания в воспроизводимый навык: понять механизм, применить его, объяснить решение, выдержать follow-up и сохранить материал в памяти.

![Java](https://img.shields.io/badge/Java-21%2B-ED8B00?logo=openjdk&logoColor=white)
![Level](https://img.shields.io/badge/Level-Middle%2B%20%E2%86%92%20Senior-5C2D91)
![Obsidian](https://img.shields.io/badge/Format-Obsidian%20Vault-7C3AED?logo=obsidian&logoColor=white)
![Language](https://img.shields.io/badge/Language-%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-2563EB)
![Questions](https://img.shields.io/badge/Interview%20questions-700%2B-0F766E)

[**Начать обучение**](<Road-to-USA/00_Главная/START HERE.md>) ·
[**Методика**](<Road-to-USA/02_Методика_обучения/00 — Методика Senior Java Interview OS.md>) ·
[**План на 16 недель**](<Road-to-USA/01_Roadmap/Senior Java Interview Roadmap — 16 недель.md>) ·
[**Интенсив на 30 дней**](<Road-to-USA/01_Roadmap/План на 30 дней — быстрый выход на собесы.md>) ·
[**Банк вопросов**](<Road-to-USA/21_Question_Bank/00 — Банк вопросов — навигация.md>)

</div>

---

## Что это

**ROAD TO USA** — открытая система подготовки Java Backend Engineer, рассчитанная на переход от фрагментарных знаний к устойчивому инженерному мышлению.

Vault построен вокруг задач, которые реально отделяют сильного Middle+/Senior от кандидата, выучившего определения:

- объяснить внутренний механизм, а не пересказать API;
- связать симптом с возможной причиной;
- выбрать диагностический инструмент и доказать гипотезу;
- сравнить альтернативы через ограничения и trade-offs;
- написать код, SQL или дизайн, который выдерживает production-сценарий;
- защитить решение под серией уточняющих вопросов.

В проекте нет отдельного блока с вопросами уровня «перечисли примитивные типы». Базовые конструкции рассматриваются только там, где они влияют на корректность и производительность: boxing/unboxing, equality, allocation, memory model, API-контракты и failure modes.

> **Название ROAD TO USA обозначает долгосрочную профессиональную цель.** Проект не гарантирует трудоустройство, визу или конкретный грейд: результат зависит от практики, опыта и качества обратной связи.

---

## Для кого

| Профиль | Практическая цель |
|---|---|
| **Middle Java Backend** | Закрыть пробелы, перестать отвечать определениями и выйти на уровень причинно-следственного объяснения |
| **Middle+ / Senior candidate** | Системно подготовиться к Java, Spring, JVM, DB, Kafka и System Design секциям |
| **Senior Engineer** | Провести ревизию фундамента, найти слепые зоны и отработать hard follow-ups |
| **Разработчик после перерыва** | Реактивировать mental models без линейного перечитывания сотен страниц |
| **Интервьюер / ментор** | Использовать банк вопросов, mock-сценарии и критерии оценки ответов |

Проект **не рассчитан на абсолютного новичка**, который ещё не пишет Java-код самостоятельно.

---

## Масштаб

| Компонент | Объём |
|---|---:|
| Связанные Markdown-заметки | **223** |
| Профильные вопросы и hard follow-ups | **700+** |
| Mock interview сценарии | **22** |
| Недельные review-сессии | **16** |
| Проектные треки | **3** |
| Основные режимы | **16 недель / 30 дней / поддержание формы / реактивация** |

Количество файлов не является метрикой освоения. Ценность системы — в связке **теория → извлечение из памяти → практика → обратная связь → повторение**.

---

## На чём основана методика

Это не «метод одного автора», а инженерная композиция нескольких хорошо исследованных подходов.

| Подход | Научная основа | Реализация в vault |
|---|---|---|
| **Spaced practice** | Герман Эббингауз заложил экспериментальную основу изучения забывания и повторного обучения; современный spacing effect подтверждён крупными обзорами | интервальные повторения, недельные review, режим возврата после перерыва |
| **Retrieval practice** | работы Генри Рёдигера и Джеффри Карпике показали, что попытка извлечь знание улучшает долговременное удержание сильнее простого перечитывания | нулевой ответ, вопросы без подсказок, повторная формулировка ответа |
| **Deliberate practice** | framework К. Андерса Эрикссона, Ральфа Крампе и Клеменса Теш-Рёмера: целенаправленная работа над конкретным дефицитом с обратной связью | журнал ошибок, шкала 0–5, hard follow-ups, повторная защита слабых решений |
| **Explanation effect** | объяснение своими словами выявляет ложное чувство понимания и разрывы в mental model | ответы на 30 секунд и 2–3 минуты, mock interview, защита trade-offs |
| **Contextual application** | перенос знания требует применения в вариативных условиях, а не узнавания знакомого текста | кодовые задачи, production cases, system design и инциденты |

> Если ты вспоминал «одного автора методики», вероятнее всего речь об **Эббингаузе** (забывание и повторное обучение) или **Андерсе Эрикссоне** (deliberate practice). Популярная «техника Фейнмана» здесь используется только как эвристика объяснения своими словами, а не как отдельная научная теория обучения.

Ключевые источники:

- Hermann Ebbinghaus — [*Memory: A Contribution to Experimental Psychology*](https://psychclassics.yorku.ca/Ebbinghaus/index.htm)
- Roediger & Karpicke — [*Test-Enhanced Learning*](https://pubmed.ncbi.nlm.nih.gov/16507066/)
- Cepeda et al. — [обзор distributed practice](https://pubmed.ncbi.nlm.nih.gov/16719566/)
- Ericsson, Krampe & Tesch-Römer — [*The Role of Deliberate Practice in the Acquisition of Expert Performance*](https://doi.org/10.1037/0033-295X.100.3.363)

### Учебный контур

```mermaid
flowchart LR
    A[Диагностировать пробел] --> B[Ответить без подсказки]
    B --> C[Разобрать механизм]
    C --> D[Применить в коде, SQL, debug или design]
    D --> E[Объяснить вслух]
    E --> F[Выдержать hard follow-ups]
    F --> G[Получить оценку и обратную связь]
    G --> H[Назначить интервальное повторение]
    H --> A
```

Тема не считается изученной после чтения. **Definition of Done**:

1. короткий ответ за 30 секунд;
2. связное объяснение за 2–3 минуты;
3. понимание внутреннего механизма;
4. рабочий пример или production-case;
5. ответы на уточнения без ухода в заученный текст;
6. перечисление ограничений, альтернатив и способов диагностики.

---

## Какой маршрут выбрать

```mermaid
flowchart TD
    S{Когда планируются интервью?}
    S -->|Через 3–4 месяца| A[16-недельный маршрут]
    S -->|Через 30–45 дней| B[Интенсив]
    S -->|Нужно поддерживать форму| C[Weekly maintenance]
    S -->|Был долгий перерыв| D[Реактивация]

    A --> A1[Глубина + проекты + mocks]
    B --> B1[P0-темы + ежедневный recall]
    C --> C1[Mixed set + 1 mock в неделю]
    D --> D1[Диагностика + восстановление mental models]
```

| Ситуация | Рекомендуемый маршрут | Нагрузка |
|---|---|---:|
| Нужна полноценная перестройка знаний | [16 недель](<Road-to-USA/01_Roadmap/Senior Java Interview Roadmap — 16 недель.md>) | 8–12 часов в неделю |
| Интервью уже близко | [30 дней](<Road-to-USA/01_Roadmap/План на 30 дней — быстрый выход на собесы.md>) | 12–18 часов в неделю |
| Подготовка завершена, знания нужно удерживать | [Поддержание формы](<Road-to-USA/02_Методика_обучения/04 — Оценка прогресса и поддержание формы.md>) | 3–5 часов в неделю |
| Нужно вернуться после месяцев или лет | [Реактивация](<Road-to-USA/02_Методика_обучения/05 — Возвращение после долгого перерыва.md>) | 10–14 дней |

---

## Карта компетенций

```mermaid
flowchart TB
    S((Senior Java Backend))
    S --> J[Java Core]
    S --> C[Concurrency]
    S --> V[JVM & Performance]
    S --> SP[Spring Enterprise]
    S --> D[Data & Persistence]
    S --> I[Integration]
    S --> A[Architecture & System Design]
    S --> P[Production Engineering]

    J --> J1[Collections · HashMap · Generics · Streams]
    C --> C1[JMM · happens-before · Locks · Executors]
    V --> V1[Memory · GC · JIT · JFR · Dumps]
    SP --> SP1[Lifecycle · Transactions · Security · Testing]
    D --> D1[PostgreSQL · Indexes · MVCC · Redis]
    I --> I1[Kafka · Idempotency · Outbox · Saga]
    A --> A1[DDD · Microservices · Reliability · Capacity]
    P --> P1[Observability · SLI/SLO · Incidents · Tuning]
```

### Основные разделы

| Область | Что проверяется | Точка входа |
|---|---|---|
| **Java Core** | Collections, HashMap, equality, generics, streams, immutability, exceptions, Optional, BigDecimal, Date/Time, reflection, IO/NIO | [Java Core Master Map](<Road-to-USA/03_Java_Core/Java Core Master Map.md>) |
| **Concurrency** | JMM, happens-before, volatile, synchronized, locks, atomics, executors, CompletableFuture, virtual threads | [Concurrency Master Map](<Road-to-USA/04_Concurrency/Concurrency Master Map.md>) |
| **JVM & Performance** | memory areas, GC, G1/ZGC, JIT, class loading, JFR, heap/thread dumps, tuning | [JVM Performance Master Map](<Road-to-USA/05_JVM_Performance_Debug/JVM Performance Master Map.md>) |
| **Spring Enterprise** | lifecycle, autoconfiguration, AOP, transactions, security, testing, Hibernate, WebFlux | [Spring Master Map](<Road-to-USA/06_Spring_Enterprise/Spring Boot Enterprise Master Map.md>) |
| **Databases** | PostgreSQL, indexes, MVCC, isolation, locks, EXPLAIN ANALYZE, partitioning, replication | [Database Master Map](<Road-to-USA/07_Databases/Database Master Map.md>) |
| **Kafka / Redis / Integration** | partitions, offsets, delivery semantics, idempotency, outbox, saga, retries, caching, gRPC | [Kafka Master Map](<Road-to-USA/08_Integration_Kafka_Redis/Kafka Master Map.md>) |
| **System Design** | requirements, capacity, consistency, storage, caching, rate limiting, payments, booking, messaging | [System Design Master Map](<Road-to-USA/09_System_Design/System Design Master Map.md>) |
| **Architecture** | bounded contexts, modular monolith, microservices, DDD, ADR, coupling, migrations | [Architecture Master Map](<Road-to-USA/10_Architecture/Architecture Master Map.md>) |
| **Platform** | Docker, Kubernetes, probes, resources, autoscaling, CI/CD, cloud fundamentals | [Kubernetes Master Map](<Road-to-USA/11_Docker_Kubernetes_DevOps/Kubernetes Master Map.md>) |
| **Production** | logs, metrics, traces, OpenTelemetry, SLI/SLO, incidents, RCA | [Production Debugging Master Map](<Road-to-USA/12_Observability_Production/Production Debugging Master Map.md>) |
| **Tooling** | IntelliJ debugger, Maven/Gradle, profilers, diagnostic workflow | [Tooling Master Map](<Road-to-USA/13_IntelliJ_Tooling_Debug/IntelliJ Debugging Master Map.md>) |
| **AI Engineering** | LLM integration, RAG, vector databases, Spring AI, evaluation, security, observability | [AI Engineering Master Map](<Road-to-USA/14_AI_Engineering/AI Engineering Master Map.md>) |

---

## Практика и контроль качества

```mermaid
flowchart LR
    T[Тематическая заметка] --> Q[Question bank]
    Q --> C[Кодовая задача]
    C --> I[Production incident]
    I --> M[Mock interview]
    M --> P[Проект]
    P --> R[Повторная защита решения]
```

### Банк вопросов

Банк построен не вокруг trivia, а вокруг механики и последствий:

- что именно гарантирует контракт;
- где проходит граница thread-safety;
- какой failure mode появится под нагрузкой;
- как проверить гипотезу через метрики, дампы или план запроса;
- почему выбранное решение лучше альтернатив именно при данных ограничениях.

Открыть: [Банк вопросов — навигация](<Road-to-USA/21_Question_Bank/00 — Банк вопросов — навигация.md>).

### Mock interviews

Сценарии покрывают Java Core, concurrency, JVM, Spring, PostgreSQL/Hibernate, Kafka/Redis, System Design, production incidents и behavioral/leadership.

Открыть: [Правила проведения mock interview](<Road-to-USA/16_Mock_Interviews/Mock Interview 00 — правила проведения.md>).

### Проекты

1. **Order / Payment Platform** — Spring Boot, PostgreSQL, Kafka, Redis, outbox, idempotency, migrations и tracing.
2. **Observability & Incident Lab** — инъекция отказов, telemetry, hypothesis tree, mitigation, RCA и prevention.
3. **Java Knowledge Assistant** — RAG, vector search, evaluation, security, latency/cost budgets и rollback.

Открыть: [Project Roadmap](<Road-to-USA/18_Projects/Project Roadmap.md>).

---

## Быстрый старт

```bash
git clone https://github.com/vaazhen/road_to_usa.git
cd road_to_usa
```

### Через Obsidian

1. Установи [Obsidian](https://obsidian.md/).
2. Выбери **Open folder as vault**.
3. Открой папку `Road-to-USA`.
4. Начни с [START HERE](<Road-to-USA/00_Главная/START HERE.md>).
5. Проведи входную диагностику до чтения тем.

Конфигурация Obsidian уже находится внутри vault. Community plugins не требуются.

### Без Obsidian

Основные материалы читаются прямо на GitHub или в любом Markdown-редакторе. Obsidian удобнее из-за wiki-ссылок, graph view и Canvas, но не является обязательным.

---

## Первые семь дней

| День | Работа |
|---|---|
| **1** | Методика, диагностика, scoreboard, выбор маршрута |
| **2** | HashMap, equality, collections: нулевой ответ → теория → код → follow-ups |
| **3** | JMM, happens-before, volatile и race analysis |
| **4** | JVM memory, GC symptoms, thread dump и JFR |
| **5** | Spring transactions, proxy boundaries и self-invocation |
| **6** | PostgreSQL indexes, MVCC, locks и EXPLAIN ANALYZE |
| **7** | Mixed mock, журнал ошибок и расписание повторений |

**Не читай vault линейно.** Начинай с вопроса, слабого места или инцидента; заметку используй как reference для устранения конкретного дефицита.

---

## Структура репозитория

```text
road_to_usa/
├── README.md
└── Road-to-USA/
    ├── .obsidian/
    ├── assets/
    │   └── road-to-usa-banner.png
    ├── 00_Главная/
    ├── 01_Roadmap/
    ├── 02_Методика_обучения/
    ├── 03_Java_Core/
    ├── 04_Concurrency/
    ├── 05_JVM_Performance_Debug/
    ├── 06_Spring_Enterprise/
    ├── 07_Databases/
    ├── 08_Integration_Kafka_Redis/
    ├── 09_System_Design/
    ├── 10_Architecture/
    ├── 11_Docker_Kubernetes_DevOps/
    ├── 12_Observability_Production/
    ├── 13_IntelliJ_Tooling_Debug/
    ├── 14_AI_Engineering/
    ├── 15_Code_Tasks/
    ├── 16_Mock_Interviews/
    ├── 17_Literature_Resources/
    ├── 18_Projects/
    ├── 19_Weekly_Reviews/
    ├── 20_Canvas/
    ├── 21_Question_Bank/
    ├── 22_Staff_Prompts/
    ├── 23_Templates/
    └── 24_Dashboards/
```

В корне намеренно находятся только `README.md` и один каталог с vault.

---

## Как помочь проекту

- Нашёл фактическую ошибку — создай Issue и приложи путь к заметке, спорный фрагмент и первичный источник.
- Предлагаешь новую тему — объясни, какой interview/production gap она закрывает.
- Отправляешь Pull Request — сохраняй структуру заметки: механизм, failure modes, практика, вопросы и источники.

<div align="center">

### Проект оказался полезным?

Поставь репозиторию **⭐ Star**. Это помогает другим Java-разработчикам найти методичку и показывает, что её стоит поддерживать и обновлять.

[**⭐ Открыть ROAD TO USA на GitHub**](https://github.com/vaazhen/road_to_usa)

**Не перечитывай знания. Извлекай, применяй, объясняй и проверяй их.**

</div>
