---
type: hub
area: Java Core
level: senior
status: active
priority: P0
updated: 2026-07-05
---

# Core Java Interview Kernel — без junior-мусора

Эта страница — короткий вход в Java Core для собеседований Middle+/Senior. Здесь нет вопросов «какие примитивы знаешь» и «что такое класс». Цель — быстро выйти на темы, которые реально отделяют уверенного backend-разработчика от человека, который просто читал конспект.

## Как проходить

1. Открываешь тему.
2. Читаешь TL;DR и mental model.
3. Закрываешь заметку и отвечаешь на вопросы из банка.
4. Пишешь маленький reproduction bug/edge case.
5. Прогоняешь hard follow-ups.
6. В журнал ошибок заносишь только то, где не смог объяснить механизм или trade-off.

---

## P0: спрашивают чаще всего

| Тема | Что должен уметь объяснить |
|---|---|
| [[03_Java_Core/Object equals hashCode toString|Object contracts]] | equality, identity, hash contract, JPA/entity traps |
| [[03_Java_Core/HashMap Deep Dive|HashMap Deep Dive]] | put/get/resize, collisions, mutable key, load factor, fail-fast |
| [[03_Java_Core/Collections Framework Deep Dive|Collections Framework Deep Dive]] | choice by workload, views vs copies, immutable vs unmodifiable, order semantics |
| [[03_Java_Core/ArrayList LinkedList ArrayDeque|ArrayList / LinkedList / ArrayDeque]] | amortized growth, locality, queue/stack API, subList traps |
| [[03_Java_Core/Sets TreeMap Comparator|Sets / TreeMap / Comparator]] | comparator contract, TreeSet duplicate semantics, PriorityQueue traps |
| [[03_Java_Core/Generics Deep Dive|Generics Deep Dive]] | erasure, PECS, heap pollution, bridge methods, API design |
| [[03_Java_Core/Stream API Collectors Parallelism|Streams / Collectors]] | lazy pipeline, reduce/collect contracts, parallelism, side effects |

---

## P1: часто валят follow-up'ами

| Тема | Почему важна |
|---|---|
| [[03_Java_Core/Optional Null Semantics|Optional / null semantics]] | absence modeling, orElse side effects, API boundaries |
| [[03_Java_Core/Exceptions Deep Dive|Exceptions Deep Dive]] | retryability, interruption, suppressed exceptions, logging boundary |
| [[03_Java_Core/Immutability Defensive Copy String|Immutability / String]] | defensive copy, record traps, safe publication, string identity |
| [[03_Java_Core/BigDecimal Money Precision|BigDecimal / Money]] | money correctness, equals vs compareTo, rounding policy |
| [[03_Java_Core/Date Time API Time Zones Clock|Date Time API / Clock]] | timezone, DST, testable time, expiry boundaries |
| [[03_Java_Core/Enum EnumSet EnumMap|Enum / EnumSet / EnumMap]] | stable codes, ordinal trap, API compatibility, specialized collections |

---

## 50 вопросов, которые должны быть «на автомате»

1. Пройди `HashMap.put` от key до bucket insertion.
2. Почему `equals == true` требует одинакового `hashCode`, но одинаковый hash не требует equality?
3. Как mutable key ломает `HashMap` и почему entry остаётся внутри?
4. Чем `size`, capacity, threshold и load factor отличаются?
5. Почему fail-fast iterator не является thread-safety guarantee?
6. Когда `LinkedHashMap`, `TreeMap`, `EnumMap`, `ConcurrentHashMap` лучше `HashMap`?
7. Почему `Collections.unmodifiableList` не то же самое, что immutable copy?
8. Что такое backed view на примере `keySet`, `subList`, `subMap`?
9. Почему `Arrays.asList` нельзя называть immutable list?
10. Почему `HashSet` не гарантирует порядок даже если тесты стабильны?
11. Почему `ArrayList` обычно быстрее `LinkedList` в backend workload?
12. Что значит amortized O(1) append?
13. Почему `LinkedList.add(index, x)` не O(1)?
14. Почему `ArrayDeque` обычно лучше Stack/LinkedList для queue/stack?
15. Чем `Comparator` inconsistent with equals ломает `TreeSet`?
16. Почему comparator через subtraction может быть ошибкой?
17. Почему `PriorityQueue` iterator не возвращает sorted order?
18. Почему `BigDecimal` ведёт себя по-разному в `HashSet` и `TreeSet`?
19. Почему `List<String>` не является `List<Object>`?
20. Объясни PECS на реальном API.
21. Что такое heap pollution и почему warning может взорваться позже?
22. Зачем нужны bridge methods?
23. Когда generic API становится хуже domain-specific API?
24. Когда stream pipeline реально выполняется?
25. Почему side effects в stream опасны?
26. Чем `reduce` отличается от `collect`?
27. Какие contracts должен соблюдать custom Collector?
28. Почему `parallelStream` с blocking I/O — плохой default?
29. Что делает `toMap` при duplicate key?
30. Когда loop лучше stream?
31. Почему `Optional.orElse(expensive())` опасен?
32. Почему Optional parameter не выражает PATCH tri-state?
33. Когда empty collection лучше `Optional<List<T>>`?
34. Как правильно обработать `InterruptedException`?
35. Где должен быть logging boundary для exception?
36. Чем cause отличается от suppressed exception?
37. Когда retry timeout опасен?
38. Почему final reference не делает объект immutable?
39. Почему record с List component может быть mutable?
40. Что такое safe publication для immutable objects?
41. Почему `String ==` иногда «работает» в тесте и ломается после DB/API?
42. Почему `new BigDecimal(0.1)` почти всегда ошибка?
43. Почему scale должен быть частью money policy?
44. Чем `Instant` отличается от `LocalDateTime`?
45. Почему `ZoneId` не равен `ZoneOffset`?
46. Как `Clock` делает тесты стабильными?
47. Почему `ordinal()` нельзя хранить в БД?
48. Когда нужен stable external enum code?
49. Почему `EnumSet` и `EnumMap` лучше hash-based structures для enum?
50. Как добавить новый enum value без поломки старых клиентов?

---

## Проверка закрытия ядра

- [ ] 50 вопросов выше отвечаются без заметок.
- [ ] По каждому P0-блоку есть reproduction bug или micro-case.
- [ ] По каждому P1-блоку есть production incident story.
- [ ] Пройден [[16_Mock_Interviews/Mock Interview 01 — Java Core Collections Generics|Mock Interview 01]].
- [ ] В [[21_Question_Bank/Java Core - вопросы|Java Core банке]] не менее 175 вопросов имеют score ≥ 4.
