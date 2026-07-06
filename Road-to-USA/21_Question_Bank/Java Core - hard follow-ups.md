---
type: question-bank
area: Java Core
level: senior-pressure
status: active
updated: 2026-07-05
questions: 64
---

# Java Core — hard follow-ups и production scenarios

> Формат: interviewer читает только scenario. Кандидат должен запросить недостающие данные, построить hypothesis tree, назвать reproduction/diagnostics и защитить fix.

## HashMap / equality

1. `map.get(key)` вернул null сразу после mutation объекта, но `map.size()` не изменился. Объясни и докажи.
2. У key константный hash, но корректный equals. Контракт соблюдён? Что происходит с performance?
3. Два keys имеют одинаковый hash и дорогой equals, который делает DB lookup. Какие проблемы возникнут?
4. После обновления JDK iteration order Map изменился и snapshot tests упали. Где bug — в JDK или tests?
5. Cache использует JPA entity как key; после flush записи не находятся. Какие equality strategies возможны?
6. `computeIfAbsent` загружает значение через HTTP, несколько requests одновременно вызывают loader. Что гарантирует HashMap? Что ConcurrentHashMap? Нужен ли вообще Map cache?
7. `merge` неожиданно удалил mapping. Как это возможно?
8. Большая Map с size 1k занимает много памяти и медленно итерируется. Как capacity могла стать огромной?
9. Read-only HashMap создаётся при startup и публикуется через non-volatile field. Безопасно ли это?
10. `ConcurrentModificationException` не возникла при concurrent write. Почему это не доказательство корректности?

## Collections / views

11. API вернул `Collections.unmodifiableList`, но caller наблюдает изменения. Почему?
12. Domain constructor использует `List.copyOf`, но nested object меняется. Нарушена ли immutability?
13. Маленький `subList` удерживает гигабайт object graph. Как диагностировать?
14. `Arrays.asList` позволяет set, но не add. Какое representation внутри?
15. `List.contains` case работает быстро на 100 элементов и падает на 100k. Как изменить algorithm, не оптимизируя вслепую?
16. Сервис заменил ArrayList на LinkedList ради middle insert и стал медленнее. Объясни через memory/runtime.
17. Нужно вернуть стабильный order API response. Как выбрать между sort-on-read, LinkedHashMap и TreeMap?
18. `CopyOnWriteArrayList` вызвала allocation storm. Для какого workload она была бы уместна?

## Comparator / sorted structures

19. TreeSet теряет одного из двух users с разными IDs. Comparator сравнивает только name. Это bug comparator или expected semantics?
20. Comparator иногда нарушает TimSort contract exception. Какие properties проверять?
21. Comparator использует mutable external config, которая меняется после заполнения TreeMap. Что будет?
22. BigDecimal tiers дублируются в HashMap, но заменяются в TreeMap. Как canonicalize?
23. PriorityQueue iteration отображает «неправильный» порядок. Как получить priority order без разрушения original queue?
24. Range view TreeMap меняет original map. Как получить snapshot?

## Streams / collectors

25. Pipeline ничего не логирует через `peek`. Terminal operation отсутствует. Почему?
26. `parallelStream().forEach(list::add)` иногда теряет элементы. Исправь и объясни, почему synchronizedList не всегда лучший answer.
27. `groupingBy` вызвал OOM на 20 млн events. Какие alternatives?
28. `toMap` бросает duplicate-key exception. Как определить correct merge policy?
29. Merge `(a,b)->a` убрал exception, но скрыл fraud duplicate. Как redesign?
30. `parallelStream` с 20 HTTP calls медленнее sequential и влияет на unrelated tasks. Почему?
31. `findFirst` замедляет parallel pipeline. Можно ли заменить `findAny`?
32. Custom collector работает sequential, но corrupts result parallel. Какие contracts нарушены?
33. Files.lines возвращён из repository method и не закрывается. Кто owns resource?
34. Float sum отличается sequential/parallel. Это race?
35. `distinct` по entity инициирует lazy loads через equals/hashCode. Какие последствия?
36. Stream chain в exception handling стал нечитаем. Когда loop является более senior решением?

## Optional / absence

37. `orElse(createUser())` создаёт duplicate users даже когда Optional present. Почему?
38. `flatMap(Optional::stream)` уменьшил payout count без errors. Как обнаружить missing IDs?
39. REST PATCH принимает Optional field и не различает omitted/clear. Как model tri-state?
40. Repository возвращает Optional<List<Order>>. Какие два состояния это выражает и действительно ли они нужны?
41. Optional field всё равно оказался null после deserialization. Как enforce invariant?
42. Failure upstream превратили в Optional.empty, и система вернула 404. Почему это dangerous mapping?

## Exceptions

43. close() exception скрыла primary business failure в manual finally. Как try-with-resources решает это?
44. Service wraps exception как `new RuntimeException(e.getMessage())`. Что потеряно?
45. Worker не останавливается при deploy, потому что catch Exception swallowing interrupt. Исправь policy.
46. Один incident создаёт четыре identical stack traces. Где должен быть logging boundary?
47. Timeout при payment capture. Можно ли retry? Какие данные нужны?
48. Checked exception в stream завёрнута sneaky throw и вылетает далеко от source. Как redesign?
49. Exception используется для каждого cache miss в hot path. Как оценить cost и alternative?
50. Global handler превращает все exceptions в 500. Какие classification нужны?

## Immutability / String

51. Record содержит mutable List; hash key ломается после изменения List. Почему final components не помогли?
52. Constructor публикует `this` в listener registry. Другой thread видит null final-like state. Разбери escape.
53. `String ==` проходит в unit test, но падает после чтения из DB. Почему?
54. `intern()` использован для миллионов customer-generated strings. Какие риски?
55. Identifier lowercased default locale и перестал совпадать в одном регионе. Как model normalization?
56. String concatenation в loop создаёт latency. Как измерить и исправить без cargo cult?

## BigDecimal

57. `new BigDecimal(0.1)` сериализуется длинным decimal. Объясни representation path.
58. `1.0` и `1.00` должны быть одинаковыми money values, но HashSet хранит оба. Какие design options?
59. Деление 1/3 бросило ArithmeticException. Где должен задаваться rounding?
60. Provider total отличается на cent из-за rounding stage. Как воспроизвести и согласовать?
61. Custom Money equals использует compareTo, hashCode делегирует raw BigDecimal. Какой contract нарушен?
62. Amount теряет precision в JavaScript client. Какие wire formats выбрать?
63. Minor units overflow при aggregation. Как оценить bounds?
64. Currency fraction digits не совпадают с конкретным payment product. Почему JDK Currency metadata недостаточно?


## Date Time / Clock

65. Сервис принимает `2026-03-29T02:30 Europe/Amsterdam`. Такого local time нет. Что делает API?
66. Cron job «каждый день в 02:30» должен сработать сколько раз в день DST overlap?
67. Пользователь купил подписку «на месяц» 31 января. Какая дата следующего списания?
68. В БД лежит `timestamp without time zone`. Что именно потеряно?
69. Два сервиса пишут события с локальными clocks. Как строить надежный ordering?
70. Почему `Duration.ofDays(1)` и «завтра в то же локальное время» могут не совпасть?
71. Как мигрировать API, который раньше принимал `LocalDateTime`, не ломая клиентов?
72. Когда `OffsetDateTime` лучше `Instant` в публичном API?

## Enum evolution / specialized collections

73. Kafka producer отправил новый enum value, старый consumer его не знает. Что должно произойти?
74. В БД статусы сохранены ordinal-ом. Нужно добавить статус между `PAID` и `SHIPPED`. Как мигрировать?
75. Public enum constant надо переименовать. Как сделать без breaking change?
76. Enum strategy требует Spring dependency. Какие варианты дизайна?
77. `EnumSet.allOf` начал давать доступ к новой permission. Где была ошибка authorization model?
78. `switch default -> ignore` проглотил новый financial status. Какой coding standard выбрать?
79. Нужно хранить localized label. Почему enum не должен быть единственным источником перевода?
80. Когда вместо enum лучше database table + validation cache?

## Оценка ответа

| Score | Признак |
|---:|---|
| 0–1 | угадывание термина, нет механизма |
| 2 | базовая причина названа, нет reproduction/fix |
| 3 | механизм + fix, но нет trade-offs/diagnostics |
| 4 | механизм + reproduction + diagnostics + safe fix |
| 5 | также видит adjacent risks, observability и prevention |
