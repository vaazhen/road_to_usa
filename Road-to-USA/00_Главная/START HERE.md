---
type: dashboard
status: active
updated: 2026-07-05
aliases:
  - Главная
  - Home
---

# SENIOR JAVA INTERVIEW OS

> [!abstract] Система подготовки, а не библиотека для чтения
> **Learn → Recall → Build → Explain → Interview → Retain**
> Цель: уверенно проходить Senior Java Backend интервью сейчас и быстро восстанавливать форму после длительного перерыва.

## Начать за 5 минут

1. Прочитай [[02_Методика_обучения/00 — Методика Senior Java Interview OS|методику]].
2. Выбери режим: [[01_Roadmap/Senior Java Interview Roadmap — 16 недель|16 недель]], [[01_Roadmap/План на 30 дней — быстрый выход на собесы|30-дневный спринт]] или [[02_Методика_обучения/05 — Возвращение после долгого перерыва|возвращение после перерыва]].
3. Заполни [[24_Dashboards/Interview Scoreboard|Interview Scoreboard]].
4. Возьми одну тему из [[00_Главная/Карта всех заметок|карты знаний]].
5. Заверши сессию вопросами из [[21_Question_Bank/00 — Банк вопросов — навигация|банка вопросов]] и назначь повторение.

## Главный цикл

```mermaid
flowchart LR
    A[Диагностика] --> B[Одна тема]
    B --> C[Ответ из памяти]
    C --> D[Теория и official docs]
    D --> E[Код или production case]
    E --> F[Ответ вслух]
    F --> G[Вопросы и follow-ups]
    G --> H[Оценка 0–5]
    H --> I[Повторение]
    I --> A
```

## Режимы работы

| Режим | Когда использовать | Нагрузка | Основной документ |
|---|---|---:|---|
| Полная подготовка | Есть 3–4 месяца | 8–12 ч/нед | [[01_Roadmap/Senior Java Interview Roadmap — 16 недель|16 недель]] |
| Быстрый выход | Собеседования через месяц | 12–18 ч/нед | [[01_Roadmap/План на 30 дней — быстрый выход на собесы|30 дней]] |
| Поддержание формы | После основной подготовки | 3–5 ч/нед | [[02_Методика_обучения/04 — Оценка прогресса и поддержание формы|поддержание формы]] |
| Возврат | Не открывал vault месяцы или годы | 10–14 дней | [[02_Методика_обучения/05 — Возвращение после долгого перерыва|реактивация]] |

## Что открыть сегодня

- [[02_Методика_обучения/01 — Учебная сессия 90 минут|Учебная сессия 90 минут]]
- [[02_Методика_обучения/03 — Протокол ответа на интервью|Протокол ответа на интервью]]
- [[21_Question_Bank/00 — Банк вопросов — навигация|Банк вопросов]]
- [[03_Java_Core/Core Java Interview Kernel|Core Java Interview Kernel — без junior-мусора]]
- [[03_Java_Core/Java Core Master Map#Core Java interview track — без junior-мусора|Core Java interview track]]
- [[16_Mock_Interviews/Mock Interview 00 — правила проведения|Правила mock interview]]
- [[24_Dashboards/Interview Scoreboard|Scoreboard]]

## Карта технических областей

| Foundation | Backend | Distributed systems | Production |
|---|---|---|---|
| [[03_Java_Core/Java Core Master Map|Java Core]] | [[06_Spring_Enterprise/Spring Boot Enterprise Master Map|Spring]] | [[08_Integration_Kafka_Redis/Kafka Master Map|Kafka / Redis]] | [[12_Observability_Production/Production Debugging Master Map|Production Debugging]] |
| [[04_Concurrency/Concurrency Master Map|Concurrency]] | [[07_Databases/Database Master Map|Databases]] | [[09_System_Design/System Design Master Map|System Design]] | [[11_Docker_Kubernetes_DevOps/Kubernetes Master Map|Platform]] |
| [[05_JVM_Performance_Debug/JVM Performance Master Map|JVM]] | [[10_Architecture/Architecture Master Map|Architecture]] | [[14_AI_Engineering/AI Engineering Master Map|AI Engineering]] | [[13_IntelliJ_Tooling_Debug/IntelliJ Debugging Master Map|Tooling]] |

## Definition of Done темы

Тема не считается закрытой после чтения. Нужны все пять доказательств:

- [ ] могу дать ответ за 30 секунд и за 2 минуты;
- [ ] объясняю механизм, а не только определение;
- [ ] решаю минимальную задачу или разбираю production case;
- [ ] отвечаю минимум на 5 уточняющих вопросов;
- [ ] называю trade-offs, диагностику и границы применимости.

## Правило долговечности

Каждая важная заметка должна содержать: **mental model, механизм, production failure, диагностику, trade-offs, пример, вопросы и официальные источники**. Версии библиотек фиксируются с датой проверки, но ссылки по возможности ведут на `current`/reference-документацию.

> [!warning] Не начинай с чтения всех заметок
> Большие заметки — справочник. Учебная единица — один вопрос, один механизм и один практический результат за сессию.
