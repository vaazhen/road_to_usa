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

# Java Core Master Map

> Главная карта Java Core для Senior Java Backend подготовки.

> Это не конспект. Это **штаб управления**: что проходить, в каком порядке, какие графы открывать, какие вопросы повторять, какие hands-on закрыть и когда считать тему реально освоенной.

---

## TL;DR

Java Core на Senior-уровне — это не “знать синтаксис Java”. Это умение объяснить контракты языка и стандартной библиотеки так, чтобы было понятно, где код ломается в production: `equals/hashCode`, collections, generics, streams, exceptions, time zones, money, enum compatibility, IO/NIO, immutability, records/sealed, reflection, modern Java 21–25 и базовые runtime-ограничения.

Если тема не проверена руками, через вопросы и через production-case — она не закрыта.

---

## Легенда оценок

| Score | Значение |

|---:|---|

| 0 | Не понимаю тему вообще |

| 1 | Узнаю термины, но объяснить не могу |

| 2 | Могу пересказать базу, но плаваю на follow-up |

| 3 | Могу отвечать как Middle+/Senior-, но без production-глубины |

| 4 | Могу уверенно отвечать Senior-level и показать руками |

| 5 | Могу объяснить, защитить trade-offs, разобрать incident и обучить другого |

---

## Общая карта

```mermaid

graph TD

    A[Java Core Master Map] --> B[Object contracts]

    A --> C[Collections]

    A --> D[Generics]

    A --> E[Functional Interfaces]

    A --> F[Streams]

    A --> G[Optional]

    A --> H[Exceptions]

    A --> I[Immutability]

    A --> J[IO / NIO]

    A --> K[Reflection / Annotations]

    A --> L[Modern Java 21-25]

    A --> M[Date/Time BigDecimal Enum]

    A --> N[Serialization / Modules / ClassLoader]



    B --> B1[equals/hashCode/toString/clone]

    C --> C1[ArrayList LinkedList HashMap HashSet TreeMap Concurrent collections boundary]

    D --> D1[Type erasure PECS heap pollution bridge methods]

    E --> E1[Predicate Function Consumer Supplier Operators]

    F --> F1[map/filter/flatMap/reduce/collect/parallel streams]

    G --> G1[orElse vs orElseGet API design]

    H --> H1[checked unchecked suppressed cause stack trace]

    I --> I1[final records defensive copy safe publication]

    J --> J1[Streams Readers Writers Files ByteBuffer Channel Selector]

    K --> K1[Runtime metadata proxies frameworks]

    L --> L1[virtual threads pattern matching records sealed scoped values]

```

---

## Core Java interview track — без junior-мусора

Основной P0-маршрут для собеседований:

0. [[03_Java_Core/Core Java Interview Kernel|Core Java Interview Kernel — без junior-мусора]]
1. [[03_Java_Core/Object equals hashCode toString|Object contracts]]
2. [[03_Java_Core/HashMap Deep Dive|HashMap Deep Dive]]
3. [[03_Java_Core/Collections Framework Deep Dive|Collections Framework Deep Dive]]
4. [[03_Java_Core/ArrayList LinkedList ArrayDeque|ArrayList / LinkedList / ArrayDeque]]
5. [[03_Java_Core/Sets TreeMap Comparator|Sets / TreeMap / Comparator]]
6. [[03_Java_Core/Generics Deep Dive|Generics Deep Dive]]
7. [[03_Java_Core/Stream API Collectors Parallelism|Stream API / Collectors / parallelism]]
8. [[03_Java_Core/Optional Null Semantics|Optional / null semantics]]
9. [[03_Java_Core/Exceptions Deep Dive|Exceptions Deep Dive]]
10. [[03_Java_Core/Immutability Defensive Copy String|Immutability / String]]
11. [[03_Java_Core/BigDecimal Money Precision|BigDecimal / Money]]
12. [[03_Java_Core/Date Time API Time Zones Clock|Date Time API / Clock]]
13. [[03_Java_Core/Enum EnumSet EnumMap|Enum / EnumSet / EnumMap]]

Проверка:

- [[21_Question_Bank/Java Core - вопросы|220 основных вопросов]];
- [[21_Question_Bank/Java Core - hard follow-ups|80 production follow-up]];
- [[16_Mock_Interviews/Mock Interview 01 — Java Core Collections Generics|Mock Interview 01]].

Исключено из обязательного банка: перечисление примитивов, синтаксические определения класса/интерфейса, тривиальные циклы и другие вопросы, которые не отделяют Senior от начинающего разработчика.

---

## Главный маршрут Java Core

### День 1–2: Object + Collections base

- [[03_Java_Core/Object equals hashCode toString|Object equals hashCode toString]]

- [[03_Java_Core/HashMap Deep Dive|HashMap Deep Dive]]

- [[03_Java_Core/ArrayList LinkedList ArrayDeque|ArrayList vs LinkedList]]

- [[03_Java_Core/Sets TreeMap Comparator|HashSet TreeSet TreeMap]]

Цель: перестать путать контракт `equals/hashCode`, buckets, collisions, ordering, mutability keys.

---

### День 3–4: Generics + Functional Interfaces

- [[03_Java_Core/Generics Deep Dive|Generics Deep Dive]]

- [[03_Java_Core/Functional Interfaces Predicate Consumer Supplier Function|Functional Interfaces Predicate Consumer Supplier Function]]

- Wildcards and PECS

- Type Erasure

Цель: уверенно объяснять type erasure, PECS, wildcard-и, raw types, heap pollution, function shapes и side effects.

---

### День 5–6: Streams + Optional + Exceptions

- [[03_Java_Core/Stream API Collectors Parallelism|Stream API]]

- [[03_Java_Core/Stream API Collectors Parallelism|Collectors]]

- [[03_Java_Core/Optional Null Semantics|Optional]]

- [[03_Java_Core/Exceptions Deep Dive|Exceptions Deep Dive]]

- [[03_Java_Core/Exceptions Deep Dive#Exceptions в lambdas и streams|Checked Exceptions in Lambdas]]

Цель: не писать “красивый мусор” через streams, понимать side effects, lazy evaluation, terminal operations, exception strategy.

---

### День 7–8: Immutability + Records + Modern Java

- [[03_Java_Core/Immutability Defensive Copy String|Immutability]]

- Records

- Sealed Classes

- Pattern Matching and Sealed Types

- [[03_Java_Core/Java 21 to Java 25|Java 21 to Java 25]]

Цель: понимать, где records хороши, где нужен class, как sealed hierarchy помогает pattern matching, что из Java 21–25 реально полезно в backend.

---

### День 9–10: IO/NIO + Reflection + Runtime boundaries

- [[03_Java_Core/IO NIO|IO NIO]]

- Charsets and Encoding

- [[03_Java_Core/Reflection|Reflection]]

- Annotations

- Serialization

- [[05_JVM_Performance_Debug/ClassLoader|ClassLoader Basics]]

- Modules JPMS

Цель: закрыть слабые зоны: файлы, charset, resources, reflection/framework magic, runtime metadata, legacy serialization.

---

## P0 — обязательно закрыть

Эти темы должны быть доведены до `score >= 4`.

| Тема | Граф | Почему P0 | Проверка закрытия |

|---|---|---|---|

| Object contracts | [[03_Java_Core/Object equals hashCode toString|Object equals hashCode toString]] | ломает collections, cache, ORM, tests | объяснить контракт и mutable key bug |

| HashMap | [[03_Java_Core/HashMap Deep Dive|HashMap Deep Dive]] | почти всегда спрашивают | объяснить bucket/collision/treeify/resize |

| Collections | [[03_Java_Core/Collections Framework Deep Dive|Collections Framework Deep Dive]] | база backend-кода | выбрать структуру под кейс |

| Generics | [[03_Java_Core/Generics Deep Dive|Generics Deep Dive]] | валят на PECS/type erasure | решить extends/super задачи |

| Functional Interfaces | [[03_Java_Core/Functional Interfaces Predicate Consumer Supplier Function|Functional Interfaces Predicate Consumer Supplier Function]] | база streams/API design | отличить Predicate/Function/Consumer/Supplier |

| Streams | [[03_Java_Core/Stream API Collectors Parallelism|Stream API]] | часто пишут плохо в production | переписать грязный pipeline |

| Exceptions | [[03_Java_Core/Exceptions Deep Dive|Exceptions Deep Dive]] | влияет на API/service boundaries | выбрать checked/unchecked strategy |

| Optional | [[03_Java_Core/Optional Null Semantics|Optional]] | часто злоупотребляют | объяснить fields/params/orElseGet |

| Immutability | [[03_Java_Core/Immutability Defensive Copy String|Immutability]] | thread-safety/domain design | сделать immutable class правильно |

| IO/NIO | [[03_Java_Core/IO NIO|IO NIO]] | слабая зона у многих | прочитать большой файл без OOM |

| Reflection | [[03_Java_Core/Reflection|Reflection]] | Spring/JPA/Jackson/Proxy | объяснить runtime metadata |

| Records/Sealed | Records and Sealed Classes | modern Java interviews | выбрать record/class/sealed |

| Java 21–25 | [[03_Java_Core/Java 21 to Java 25|Java 21 to Java 25]] | current backend Java | объяснить production-ready vs preview |

---

## P1 — закрыть после P0

| Тема | Граф | Почему важно |

|---|---|---|

| BigDecimal | [[03_Java_Core/BigDecimal Money Precision|BigDecimal]] | деньги, precision, rounding |

| Date/Time API | Date Time API | time zones, Instant/LocalDateTime bugs |

| Enum | Enum Deep Dive | state machines, strategy enum, persistence risk |

| Annotations | Annotations | Spring/JPA/Jackson validation |

| Serialization | Serialization | legacy, security, compatibility |

| ClassLoader | [[05_JVM_Performance_Debug/ClassLoader|ClassLoader Basics]] | app servers, agents, classpath bugs |

| Modules JPMS | Modules JPMS | modern JDK boundaries |

| Method References | Method References | читаемость vs obscure code |

| Varargs | Varargs and Heap Pollution | generic varargs warnings |

| Clone/Comparable/Comparator | [[03_Java_Core/Sets TreeMap Comparator|Comparable Comparator]] | sorting contracts, bad clone design |

---

## P2 — Senior+/Staff дополнение

| Тема | Граф | Зачем |

|---|---|---|

| Class-File API | Class-File API | agents, instrumentation, framework tooling |

| FFM API | FFM API | native interop, off-heap, Panama |

| Vector API | Vector API | performance, incubator awareness |

| Compact Object Headers | Compact Object Headers | JVM memory footprint |

| AOT / Leyden | AOT and Project Leyden | startup/warmup/cloud-native Java |

| JFR Modern Profiling | JFR Modern Profiling | runtime observability |

| Scoped Values | Scoped Values | request context with virtual threads |

| Structured Concurrency | Structured Concurrency | fan-out/fan-in, cancellation |

| Stream Gatherers | Stream Gatherers | custom intermediate operations |

---

## Java Core как система зависимостей

### Перед Collections нужно понимать

- [[03_Java_Core/Object equals hashCode toString|Object equals hashCode toString]]

- [[03_Java_Core/Immutability Defensive Copy String|Immutability]]

- [[03_Java_Core/Generics Deep Dive|Generics Deep Dive]]

### Перед Streams нужно понимать

- [[03_Java_Core/Functional Interfaces Predicate Consumer Supplier Function|Functional Interfaces Predicate Consumer Supplier Function]]

- [[03_Java_Core/Generics Deep Dive|Generics Deep Dive]]

- [[03_Java_Core/Optional Null Semantics|Optional]]

- [[03_Java_Core/Exceptions Deep Dive|Exceptions Deep Dive]]

### Перед Modern Java нужно понимать

- Records

- Sealed Classes

- [[03_Java_Core/Functional Interfaces Predicate Consumer Supplier Function|Functional Interfaces Predicate Consumer Supplier Function]]

- [[04_Concurrency/Concurrency Master Map|Concurrency Master Map]]

### Перед Reflection нужно понимать

- Class Object getClass

- Annotations

- [[03_Java_Core/Generics Deep Dive|Generics Deep Dive]]

- Type Erasure

### Перед IO/NIO нужно понимать

- [[03_Java_Core/Exceptions Deep Dive|Exceptions Deep Dive]]

- Charsets and Encoding

- [[03_Java_Core/Exceptions Deep Dive#try-with-resources ownership|Resource Management try-with-resources]]

---

## Минимальный Senior-чеклист Java Core

Ты готов к Senior Java Core блоку, если без подглядывания можешь:

- [ ] объяснить `equals/hashCode` contract;

- [ ] объяснить, почему mutable key в `HashMap` ломает lookup;

- [ ] объяснить внутренности `HashMap`;

- [ ] выбрать между `ArrayList`, `LinkedList`, `HashSet`, `TreeSet`, `HashMap`, `LinkedHashMap`;

- [ ] объяснить type erasure;

- [ ] решить `extends/super` через PECS;

- [ ] объяснить heap pollution;

- [ ] объяснить functional interfaces через function shape;

- [ ] найти side effect в stream pipeline;

- [ ] объяснить lazy evaluation streams;

- [ ] объяснить `Optional.orElse` vs `orElseGet`;

- [ ] объяснить checked vs unchecked exception strategy;

- [ ] сделать immutable class с defensive copy;

- [ ] объяснить record и где он плох;

- [ ] объяснить sealed classes + pattern matching;

- [ ] прочитать большой файл streaming-style;

- [ ] объяснить `ByteBuffer.flip`;

- [ ] объяснить reflection и type erasure boundary;

- [ ] объяснить, что реально дал Java 21;

- [ ] объяснить, что Java 25 даёт как LTS-точка и что остаётся preview/experimental.

---

## Ежедневное повторение Java Core

### Разминка на 15 минут

Ответь вслух:

1. Что из Java Core чаще всего ломает production?

2. Какая тема сейчас самая слабая?

3. Какие 3 вопроса я вчера не смог ответить?

4. Какой hands-on сегодня закрываю?

5. Какой граф повышаю на +1 score?

---

### 45-минутная сессия

1. 5 минут — открыть Master Map и выбрать граф.

2. 10 минут — прочитать `TL;DR`, `Mental model`, `Шпаргалка`.

3. 15 минут — ответить на questions без подглядывания.

4. 10 минут — сделать маленький hands-on.

5. 5 минут — обновить score и выписать weak points.

---

### 2-часовая сессия

1. 15 минут — повторение старой темы.

2. 35 минут — новая тема.

3. 40 минут — hands-on.

4. 20 минут — interview questions.

5. 10 минут — фиксация ошибок в Obsidian.

---

## Главные production-ловушки Java Core

### 1. Mutable object как key

Признак: `map.get(key)` внезапно возвращает `null`, хотя объект “точно клали”.

Проверить:

- менялись ли поля, участвующие в `equals/hashCode`;

- использовались ли Lombok-generated methods;

- есть ли mutable collections внутри key.

---

### 2. Stream pipeline с side effects

Признак: локально работает, на production теряются элементы, особенно с `parallelStream`.

Проверить:

- `forEach` + external collection;

- `peek` с бизнес-логикой;

- non-thread-safe mutation;

- ordering assumptions.

---

### 3. `Optional` как field/parameter

Признак: странная модель данных, проблемы с JPA/Jackson, лишние обёртки.

Проверить:

- это return type или state model?

- не скрывает ли Optional плохой domain design?

- не используется ли `get()` без проверки?

---

### 4. BigDecimal через double

Признак: деньги/проценты дают “странные копейки”.

Проверить:

- `new BigDecimal(0.1)` vs string/valueOf;

- rounding mode;

- scale;

- equals vs compareTo.

---

### 5. Charset по умолчанию

Признак: на локальной машине текст нормальный, в контейнере кириллица/emoji ломаются.

Проверить:

- default charset;

- явно ли указан UTF-8;

- входной файл/HTTP/body/DB encoding.

---

### 6. `Files.lines` / `Files.walk` без close

Признак: `Too many open files`, рост handles/file descriptors.

Проверить:

- `try-with-resources`;

- возвращается ли lazy stream наружу;

- где закрывается resource.

---

### 7. Reflection + generics

Признак: framework не может определить тип, появляются unchecked casts, `ClassCastException` далеко от причины.

Проверить:

- где type erasure boundary;

- нужен ли `TypeReference`;

- не используется ли raw `Class`.

---

### 8. Java 21/25 features без понимания статуса

Признак: команда тащит preview/incubator в production или думает, что virtual threads решают всё.

Проверить:

- final/preview/incubator/experimental;

- нужны ли flags;

- поддержка Spring/Gradle/Maven/IDE/agents;

- rollback plan.

---

## 100 вопросов для повторения Java Core

### Object / equals / hashCode

1. Что такое контракт `equals`?

2. Что такое контракт `hashCode`?

3. Почему если `equals` true, то `hashCode` должен быть одинаковым?

4. Может ли одинаковый `hashCode` означать `equals == true`?

5. Что будет, если переопределить `equals`, но не `hashCode`?

6. Почему mutable key ломает `HashMap`?

7. Какие поля нельзя использовать в `hashCode`?

8. Почему `getClass()` vs `instanceof` в `equals` — архитектурный выбор?

9. Чем опасен Lombok `@Data` для entity?

10. Как `equals/hashCode` связаны с Hibernate/JPA entity lifecycle?

### Collections

11. Как внутри устроен `ArrayList`?

12. Что происходит при resize `ArrayList`?

13. Почему `LinkedList` часто медленнее, чем кажется?

14. Как устроен `HashMap`?

15. Что такое bucket?

16. Что происходит при collision?

17. Когда bucket превращается в tree?

18. Почему плохой `hashCode` убивает performance?

19. Чем `HashMap` отличается от `LinkedHashMap`?

20. Чем `HashSet` связан с `HashMap`?

21. Когда нужен `TreeMap`?

22. Что такое comparator contract?

23. Почему `ConcurrentModificationException` не гарантия thread-safety?

24. Чем fail-fast отличается от fail-safe?

25. Как выбрать collection под production use case?

### Generics

26. Что такое type erasure?

27. До чего стирается `T` без bound?

28. До чего стирается `T extends Number`?

29. Почему нельзя `new T()`?

30. Почему `List<String>` не `List<Object>`?

31. Что такое PECS?

32. Почему `? extends T` — producer?

33. Почему `? super T` — consumer?

34. Чем raw `List` отличается от `List<?>`?

35. Что такое heap pollution?

36. Что такое reifiable type?

37. Почему нельзя `instanceof List<String>`?

38. Что такое bridge method?

39. Зачем нужен `TypeReference`?

40. Когда generics ухудшают API?

### Functional interfaces / Lambda

41. Что такое functional interface?

42. Почему lambda требует target type?

43. Чем `Predicate<T>` отличается от `Function<T, Boolean>`?

44. Чем `Consumer<T>` отличается от `Function<T, Void>`?

45. Что делает `Supplier<T>`?

46. Что такое `UnaryOperator<T>`?

47. Что такое `BinaryOperator<T>`?

48. Что такое effectively final?

49. Чем method reference лучше lambda?

50. Когда custom functional interface лучше стандартного?

### Streams / Optional

51. Что такое intermediate operation?

52. Что такое terminal operation?

53. Что значит lazy evaluation?

54. Чем `map` отличается от `flatMap`?

55. Чем `reduce` отличается от `collect`?

56. Почему `peek` не место для бизнес-логики?

57. Почему side effects в stream опасны?

58. Почему `parallelStream` не магическая оптимизация?

59. Что такое encounter order?

60. Что такое short-circuit operation?

61. Для чего нормален `Optional`?

62. Почему `Optional` field плох?

63. Чем `orElse` отличается от `orElseGet`?

64. Почему `Optional.get()` без проверки — плохой код?

65. Когда Optional ухудшает API?

### Exceptions

66. Checked vs unchecked exceptions?

67. Когда checked exception оправдан?

68. Почему нельзя глотать exception?

69. Зачем сохранять cause?

70. Что такое suppressed exceptions?

71. Как работает try-with-resources?

72. Что бросать из service layer?

73. Как exceptions связаны с transaction rollback?

74. Почему `RuntimeException` не всегда плохо?

75. Как проектировать error boundary между слоями?

### Immutability / Records / Modern syntax

76. Что такое immutable object?

77. Почему final fields недостаточно?

78. Что такое defensive copy?

79. Почему immutable object проще в concurrency?

80. Что такое record?

81. Что record генерирует автоматически?

82. Когда record плох?

83. Можно ли валидировать record?

84. Что такое sealed class/interface?

85. Как sealed связан с pattern matching?

86. Когда switch по sealed hierarchy лучше polymorphism?

87. Когда switch по типам становится антипаттерном?

88. Чем pattern matching улучшает читаемость?

89. Какие Java 21 features реально полезны backend-разработчику?

90. Почему preview feature нельзя бездумно тащить в production?

### IO / NIO / Reflection / Runtime boundaries

91. `InputStream` vs `Reader`?

92. Почему charset обязателен при чтении текста?

93. Почему `Files.readAllBytes` опасен?

94. Почему `Files.lines` нужно закрывать?

95. Что такое `ByteBuffer.position/limit/capacity`?

96. Зачем `flip()`?

97. Что такое `Channel`?

98. Что такое partial write?

99. Зачем reflection нужна Spring/Jackson/JPA?

100. Как type erasure мешает reflection?

---

## Практические лаборатории Java Core

### Lab 1 — HashMap key mutation

Сделай key-класс с mutable field, положи его в `HashMap`, измени field, попробуй найти значение.

Результат:

- код;

- expected/actual;

- объяснение, почему lookup сломался.

---

### Lab 2 — ArrayList vs LinkedList

Сравни:

- random get;

- add at end;

- remove from middle;

- iteration.

Результат:

- таблица;

- объяснение locality/caches;

- где LinkedList всё же может быть оправдан.

---

### Lab 3 — Generics PECS

Реализуй `copy(List<? extends T> src, List<? super T> dst)`.

Результат:

- 5 примеров;

- какие компилируются;

- почему.

---

### Lab 4 — Stream side effects

Сделай `parallelStream().forEach(result::add)` с `ArrayList`.

Результат:

- воспроизвести проблему;

- переписать через `map(...).toList()`;

- объяснить race.

---

### Lab 5 — Optional orElse vs orElseGet

Сделай expensive fallback и проверь, когда он вызывается.

Результат:

- вывод консоли;

- объяснение eager vs lazy.

---

### Lab 6 — try-with-resources

Создай ресурс, который кидает exception в body и в close.

Результат:

- поймать main exception;

- вывести suppressed exceptions;

- объяснить.

---

### Lab 7 — Immutable class

Сделай class с `List<String>` внутри.

Результат:

- версия с багом;

- версия с defensive copy;

- тест, который ломает первую.

---

### Lab 8 — IO large file

Сравни `Files.readAllLines`, `Files.lines`, `BufferedReader`.

Результат:

- memory;

- время;

- где нужен try-with-resources.

---

### Lab 9 — ByteBuffer states

Печатай `position/limit/capacity` после `put`, `flip`, `get`, `compact`, `clear`.

Результат:

- таблица состояний;

- объяснение.

---

### Lab 10 — Reflection + generic type

Создай поле `List<User>` и попробуй получить generic type через reflection.

Результат:

- `getType`;

- `getGenericType`;

- где виден `ParameterizedType`;

- где erasure мешает.

---

## Mock interview — Java Core Round

### Раунд 1: база

1. `equals/hashCode`.

2. `HashMap`.

3. `ArrayList vs LinkedList`.

4. `String pool`.

5. `Exception hierarchy`.

### Раунд 2: Senior depth

1. Mutable key production bug.

2. Heap pollution.

3. Stream side effects.

4. BigDecimal money bug.

5. Reflection + type erasure.

### Раунд 3: Modern Java

1. Records vs classes.

2. Sealed classes.

3. Pattern matching.

4. Java 21 virtual threads.

5. Java 25 feature status: final/preview/experimental.

### Раунд 4: Hands-on design

Спроектируй API:

```java

interface Validator<T> {

    ValidationResult validate(T value);

}

```

Разбери:

- почему не просто `Predicate<T>`;

- где generics;

- где exceptions;

- где immutable result;

- как тестировать;

- как использовать в stream pipeline без side effects.

---

## Анти-паттерны Java Core

- “Я знаю коллекции” = могу назвать `ArrayList`, `HashMap`, но не могу объяснить collisions.

- “Я знаю generics” = знаю `<T>`, но не могу объяснить PECS.

- “Я знаю streams” = пишу pipeline, но не вижу side effects.

- “Я знаю Optional” = оборачиваю всё подряд.

- “Я знаю exceptions” = ловлю `Exception` и логирую `e.getMessage()`.

- “Я знаю immutable” = поставил `final`, но вернул mutable collection.

- “Я знаю IO” = читаю файл целиком в память.

- “Я знаю modern Java” = называю virtual threads, но не понимаю DB bottleneck.

---

## Dataview идеи

### P0 темы ниже score 4

```dataview

TABLE area, current_score, target_score, priority, status

FROM "03_Java_Core"

WHERE contains(tags, "java-core") AND priority = "P0" AND current_score < 4

SORT current_score ASC

```

### Все Java Core темы в learning

```dataview

TABLE area, current_score, target_score, review

FROM "03_Java_Core"

WHERE contains(tags, "java-core") AND status = "learning"

SORT review ASC

```

### Темы для повторения сегодня

```dataview

TABLE area, current_score, priority

FROM "03_Java_Core"

WHERE contains(tags, "java-core") AND review <= date(today)

SORT priority ASC, current_score ASC

```

---

## Что читать по Java Core

1. [Oracle Java SE 25 — `java.base`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/module-summary.html)

   Карта foundational APIs: `java.lang`, `java.util`, `java.io`, `java.nio`, `java.time`, `java.lang.reflect`, `java.lang.foreign`.

2. [Oracle Java SE 21 — `java.base`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/module-summary.html)

   База для Java 21 LTS: удобно сверять API, если production runtime 21.

3. [OpenJDK JDK 21 Project](https://openjdk.org/projects/jdk/21/)

   Официальная карта JEP-ов Java 21: virtual threads, sequenced collections, pattern matching, records, structured concurrency preview.

4. [OpenJDK JDK 25 Project](https://openjdk.org/projects/jdk/25/)

   Официальная карта JEP-ов Java 25: scoped values, structured concurrency preview, compact source files, JFR/AOT/object-header направления.

5. `Effective Java`, Joshua Bloch

   Главная книга по API design, generics, collections, exceptions, immutability.

6. `Java Concurrency in Practice`, Brian Goetz

   Не Java Core в узком смысле, но обязательна для immutability, safe publication и shared state.

7. Angelika Langer — Java Generics FAQ

   Лучший глубокий справочник по generics, wildcards, erasure, heap pollution.

---

## Недостающие графы, которые стоит создать

### P0 next

- [[03_Java_Core/Object equals hashCode toString|Object equals hashCode toString]]

- [[03_Java_Core/HashMap Deep Dive|HashMap Deep Dive]]

- [[03_Java_Core/ArrayList LinkedList ArrayDeque|ArrayList vs LinkedList]]

- [[03_Java_Core/Stream API Collectors Parallelism|Stream API]]

- [[03_Java_Core/Optional Null Semantics|Optional]]

- [[03_Java_Core/Exceptions Deep Dive|Exceptions Deep Dive]]

- [[03_Java_Core/Immutability Defensive Copy String|Immutability]]

- Records and Sealed Classes

- [[03_Java_Core/Reflection|Reflection]]

- [[03_Java_Core/BigDecimal Money Precision|BigDecimal]]

- Date Time API

### P1 next

- String StringBuilder String Pool

- [[03_Java_Core/Stream API Collectors Parallelism|Collectors]]

- [[03_Java_Core/Sets TreeMap Comparator|Comparable Comparator]]

- Annotations

- Serialization

- [[05_JVM_Performance_Debug/ClassLoader|ClassLoader Basics]]

- Modules JPMS

- Enum Deep Dive

- Method References

- Varargs and Heap Pollution

### P2 next

- Class-File API

- FFM API

- Stream Gatherers

- Scoped Values

- Structured Concurrency

- AOT and Project Leyden

---

## Критерии закрытия Java Core

- [ ] Все P0 темы имеют score >= 4.

- [ ] Минимум 10 hands-on лабораторий выполнены.

- [ ] На 100 вопросов выше могу ответить минимум на 80 без подглядывания.

- [ ] На каждый P0 граф могу дать 60-секундный Senior answer.

- [ ] По каждой P0 теме могу назвать production bug.

- [ ] По каждой P0 теме могу назвать минимум один антипаттерн.

- [ ] Могу пройти mock interview Java Core без зависаний.

- [ ] Могу объяснять темы не по памяти, а через механизм и trade-offs.

---

## Следующая тема

Выбери одну:

1. [[03_Java_Core/Object equals hashCode toString|Object equals hashCode toString]]

2. [[03_Java_Core/HashMap Deep Dive|HashMap Deep Dive]]

3. [[03_Java_Core/Stream API Collectors Parallelism|Stream API]]

4. [[03_Java_Core/Optional Null Semantics|Optional]]

5. [[03_Java_Core/Exceptions Deep Dive|Exceptions Deep Dive]]

6. [[03_Java_Core/Immutability Defensive Copy String|Immutability]]

7. Records and Sealed Classes

Если цель — максимально усилить собеседования, следующий лучший граф: **[[03_Java_Core/Object equals hashCode toString|Object equals hashCode toString]]** или **[[03_Java_Core/HashMap Deep Dive|HashMap Deep Dive]]**.
