---
type: question-bank
area: Java Core
level: middle-plus-senior
status: active
updated: 2026-07-05
questions: 220
---

# Java Core — банк вопросов Middle+/Senior

> Здесь нет разогрева уровня «назови примитивные типы». Каждый вопрос проверяет механизм, contract, production failure или trade-off. Отвечай без заметки: **тезис → механизм → пример → failure mode → альтернатива**.

## Как проводить сессию

1. Выбери один блок и ответь на 8–12 вопросов.
2. На каждый дай версию 30 секунд и версию 2 минуты.
3. Interviewer задаёт 2–4 follow-up из [[21_Question_Bank/Java Core - hard follow-ups|hard follow-ups]].
4. Ошибку классифицируй: `нет mental model / путаю contract / не знаю internals / нет production example / не защищаю trade-off`.
5. Повтори ошибочные вопросы через 1, 3, 7 и 21 день.

---

## 1. Object contracts, equality и identity

Связано: [[03_Java_Core/Object equals hashCode toString|Object equals hashCode toString]].

1. Объясни разницу identity, equality и ordering. Приведи структуру данных, где каждая semantics используется отдельно.
2. Какие свойства обязан соблюдать `equals`, и как inheritance обычно ломает symmetry/transitivity?
3. Почему `equals == true` требует одинакового `hashCode`, но одинаковый hash ничего не доказывает?
4. Что произойдёт в `HashSet`, если переопределить `equals`, но оставить identity-based `hashCode`?
5. Почему реализация `equals` через сравнение `hashCode` неверна?
6. Как выбрать между `getClass()` и `instanceof` в `equals` для value object, entity и proxy?
7. Как mutable поле в equality ломает `HashMap`, `HashSet` и cache keys?
8. Почему record-generated equality может быть неправильной для domain object?
9. Как arrays ведут себя в generated record equality и что с этим делать?
10. Почему equality JPA entity отличается до и после persistence/ID assignment?
11. Что должно и не должно попадать в `toString` production object?
12. Как `BigDecimal`, sorted collections и equality демонстрируют разницу contracts?

---

## 2. HashMap internals и Map API

Связано: [[03_Java_Core/HashMap Deep Dive|HashMap Deep Dive]].

13. Пройди `HashMap.put` по шагам от key до insertion/replacement.
14. Пройди `HashMap.get` и назови точные места использования identity, hash и equals.
15. Почему capacity держится степенью двойки и как выбирается bucket index?
16. Зачем hash spreading смешивает high и low bits?
17. Что такое collision и почему она нормальна?
18. Как плохой `hashCode` влияет на latency, CPU и security posture?
19. Что происходит внутри bucket при росте collisions в OpenJDK?
20. Какие пороги treeification ты знаешь и почему обязан назвать их implementation detail?
21. Чем size, capacity, threshold и load factor отличаются?
22. Что происходит во время resize в современных OpenJDK implementations?
23. Почему resize может стать latency spike?
24. Как выбрать initial capacity, если ожидается 500k entries?
25. Почему слишком большая capacity тоже ухудшает систему?
26. Воспроизведи mutable-key bug и объясни, почему entry остаётся физически в map.
27. Что будет, если hash key стабилен, но equals изменился?
28. Почему `get(key) == null` не доказывает отсутствие mapping?
29. Чем `putIfAbsent`, `computeIfAbsent`, `compute` и `merge` различаются по semantics?
30. Что произойдёт, если mapping function `computeIfAbsent` вернёт null или бросит exception?
31. Что произойдёт, если remapping function `merge` вернёт null?
32. Почему `computeIfAbsent` на обычном `HashMap` не является concurrent cache loader?
33. Что означает, что `keySet`, `values`, `entrySet` — backed views?
34. Почему iteration по `entrySet` обычно лучше `keySet + get`?
35. Почему fail-fast iterator не является synchronization mechanism?
36. Как safe publication влияет на read-only `HashMap`, созданную одним thread и читаемую другими?
37. Когда выбирать `LinkedHashMap`, `TreeMap`, `EnumMap`, `IdentityHashMap`, immutable Map или `ConcurrentHashMap`?
38. Как диагностировать memory leak, где GC root удерживает static Map?

---

## 3. Collections Framework и выбор структуры

Связано: [[03_Java_Core/Collections Framework Deep Dive|Collections Framework Deep Dive]].

39. Какую последовательность вопросов ты задаёшь перед выбором collection?
40. Почему принимать interface обычно лучше concrete class, и где это правило не работает?
41. Чем sequence, membership, key lookup и queue semantics отличаются на уровне API?
42. Почему Big-O таблица недостаточна для production choice?
43. Чем backed view отличается от copy и snapshot?
44. Чем `Collections.unmodifiableList` отличается от `List.copyOf`?
45. Почему ни один из этих вариантов не гарантирует deep immutability?
46. Какие semantics у `Arrays.asList` и почему называть её immutable неверно?
47. Почему `List.of/Set.of/Map.of` запрещают null и какие гарантии дают?
48. Как equality отличается у List, Set и Map?
49. Что такое encounter order и чем он отличается от insertion/sorted/access order?
50. Что добавили Sequenced Collections в Java 21 на conceptual level?
51. Почему нельзя полагаться на iteration order `HashMap/HashSet` даже если тест стабилен?
52. Что такое structural modification?
53. Как корректно удалять элементы во время iteration?
54. Почему `ConcurrentModificationException` может возникнуть в одном thread и не возникнуть при настоящей race?
55. Как `contains` внутри nested loop превращается в O(n²), и когда HashSet conversion оправдан?
56. Чем null policy отличается между `HashMap`, `ArrayDeque`, immutable и concurrent collections?
57. Почему synchronized wrapper не делает compound operation atomic?
58. Когда immutable snapshot лучше concurrent collection?
59. Когда `CopyOnWriteArrayList` оправдана, а когда катастрофична?
60. Как не отдать наружу mutable internal collection domain object?

---

## 4. ArrayList, LinkedList, ArrayDeque

Связано: [[03_Java_Core/ArrayList LinkedList ArrayDeque|ArrayList LinkedList ArrayDeque]].

61. Почему `ArrayList` — default List для большинства backend workloads?
62. Что означает amortized O(1) append и где появляются spikes?
63. Гарантирует ли API конкретный growth factor?
64. Как initial capacity влияет на allocations и memory waste?
65. Почему `LinkedList.add(index, value)` не O(1)?
66. В каком узком scenario linked insertion действительно O(1)?
67. Как cache locality и pointer chasing меняют performance?
68. Почему `ArrayDeque` обычно лучше для stack/queue?
69. Чем `offer/poll/peek` отличаются от `add/remove/element`?
70. Почему `ArrayDeque` запрещает null?
71. Почему `ArrayList.remove(0)` в loop создаёт плохой алгоритм?
72. Что такое `subList` и какие риски у structural mutation backing list?
73. Как маленький view может удерживать крупный object graph?
74. В чём ambiguity `List<Integer>.remove` и как написать более ясный API?
75. Когда `trimToSize` помогает и почему его нельзя вызывать бездумно?
76. Для чего marker `RandomAccess` и как library code может его использовать?

---

## 5. Set, TreeMap и Comparator

Связано: [[03_Java_Core/Sets TreeMap Comparator|Sets TreeMap Comparator]].

77. Как HashSet реализован поверх HashMap?
78. Когда нужен LinkedHashSet, а когда sorted set?
79. Что определяет duplicate в TreeSet?
80. Что произойдёт, если comparator возвращает 0 для двух unequal objects?
81. Какие mathematical properties должен соблюдать comparator?
82. Почему comparator через subtraction может нарушиться?
83. Зачем comparator tie-breaker и что выбрать как stable tie-breaker?
84. Как mutable field, участвующее в ordering, ломает TreeSet/TreeMap?
85. Чем `lower/floor/ceiling/higher` различаются?
86. Что такое range view `subMap/headMap/tailMap` и какие у неё lifecycle risks?
87. Почему PriorityQueue iterator не является sorted output?
88. Чем equal priority в queue отличается от duplicate в TreeSet?
89. Почему BigDecimal даёт разные cardinality в HashSet и TreeSet?
90. Когда EnumSet/EnumMap предпочтительнее hash-based implementations?
91. Как property-based tests проверяют comparator transitivity?
92. Когда in-memory TreeMap range index хуже database index?

---

## 6. Generics и API contracts

Связано: [[03_Java_Core/Generics Deep Dive|Generics Deep Dive]].

93. Как type erasure реализуется и до чего стирается unbounded/bounded T?
94. Почему `List<String>` не subtype `List<Object>`?
95. Объясни PECS на сигнатуре copy/transform API.
96. Что можно читать и писать в `List<? extends Number>`?
97. Что можно читать и писать в `List<? super Integer>`?
98. Что такое heap pollution и где она проявляется далеко от причины?
99. Почему generic arrays запрещены, а arrays covariant?
100. Что такое reifiable type?
101. Зачем compiler генерирует bridge methods?
102. Почему raw type опаснее простого warning?
103. Как TypeReference/type token восстанавливает generic metadata для framework boundary?
104. Когда overly-generic API хуже нескольких domain-specific methods?

---

## 7. Stream API и Collectors

Связано: [[03_Java_Core/Stream API Collectors Parallelism|Stream API Collectors Parallelism]].

105. Чем Stream отличается от Collection и Iterable?
106. Когда запускается lazy pipeline?
107. Чем stateless и stateful intermediate operations отличаются?
108. Какие operations short-circuit и как порядок pipeline влияет на cost?
109. Что значит non-interference?
110. Почему side effects опасны даже в sequential stream?
111. Почему `peek` не должен содержать business logic?
112. Чем `map`, `flatMap` и `mapMulti` отличаются?
113. Какие contracts у identity, accumulator и combiner в reduce?
114. Почему mutable reduction нужно делать через collect?
115. Из каких компонентов состоит Collector?
116. Что означают `CONCURRENT`, `UNORDERED`, `IDENTITY_FINISH`?
117. Почему concurrent collector не гарантирует ускорение?
118. Чем `Stream.toList`, `Collectors.toList` и `toCollection` отличаются?
119. Что делает `toMap` при duplicate key и как выбрать merge policy?
120. Чем `findFirst` и `findAny` отличаются в parallel execution?
121. Что гарантируют `forEach` и `forEachOrdered`?
122. Почему `parallelStream` с blocking I/O — плохая идея?
123. Какие условия нужны, чтобы parallel stream реально ускорил workload?
124. Что такое Spliterator и какие characteristics важны?
125. Почему `distinct`, `sorted`, `groupingBy` могут стать memory problem?
126. Почему resource-backed stream нужно закрывать?
127. Как floating-point reduction меняется из-за regrouping?
128. Когда обычный loop лучше functional pipeline?

---

## 8. Optional и model of absence

Связано: [[03_Java_Core/Optional Null Semantics|Optional Null Semantics]].

129. Для чего Optional предназначен согласно API note?
130. Какие состояния нельзя сворачивать в `Optional.empty`?
131. Чем `orElse` отличается от `orElseGet` с точки зрения side effects?
132. Что делает `Optional.map`, если mapper вернул null?
133. Когда нужен `flatMap`?
134. Почему Optional field часто плох в JPA/Jackson model?
135. Почему Optional parameter не выражает PATCH tri-state?
136. Когда empty collection лучше Optional collection?
137. Как `flatMap(Optional::stream)` может скрыть data loss?
138. Почему Optional — value-based class и какие identity operations запрещены концептуально?

---

## 9. Exceptions и failure architecture

Связано: [[03_Java_Core/Exceptions Deep Dive|Exceptions Deep Dive]].

139. Когда checked exception улучшает API, а когда создаёт boilerplate?
140. Когда unchecked exception является лучшим abstraction boundary?
141. Почему catch `Throwable` опасен?
142. Что такое exception translation и какие details нельзя потерять?
143. Чем cause отличается от suppressed exception?
144. Как try-with-resources обрабатывает body failure + close failure?
145. В каком порядке закрываются resources?
146. Как корректно обрабатывать `InterruptedException`?
147. Почему catch-log-continue может сломать shutdown/cancellation?
148. Где должен находиться single logging boundary?
149. Почему duplicate stack traces ухудшают observability?
150. Почему exception creation дорогая и когда это важно?
151. Как checked exceptions меняют stream/lambda design?
152. Почему sneaky throw ухудшает contract?
153. Как определить retryability и почему timeout не означает automatic retry?
154. Когда explicit result type лучше exception?
155. Как exception type влияет на transaction rollback policy?

---

## 10. Immutability и String

Связано: [[03_Java_Core/Immutability Defensive Copy String|Immutability Defensive Copy String]].

156. Почему final reference не делает object immutable?
157. Чем shallow, deep и effective immutability отличаются?
158. Как defensive copy защищает input и output boundaries?
159. Что `List.copyOf` не копирует?
160. Почему record не гарантирует deep immutability?
161. Какие проблемы создаёт array component в record?
162. Как final fields связаны с safe publication?
163. Что такое constructor escape?
164. Когда immutable model создаёт избыточный allocation cost?
165. Почему String content сравнивают equals, а не identity?
166. Что string pool гарантирует и чего не гарантирует для application logic?
167. Почему `intern` не является bounded business cache?
168. Когда `StringBuilder` нужен, а когда `+` достаточно?
169. Хранит ли String UTF-8, и где реально появляется encoding?
170. Как default locale ломает normalization identifier?

---

## 11. BigDecimal и money

Связано: [[03_Java_Core/BigDecimal Money Precision|BigDecimal Money Precision]].

171. Как BigDecimal представляет decimal value?
172. Почему constructor from double даёт неожиданный результат?
173. Чем `valueOf(double)` отличается?
174. Почему equals и compareTo имеют разные semantics?
175. Как это ломает Map/Set design?
176. Почему divide требует rounding для non-terminating expansion?
177. Где должна находиться scale/rounding policy?
178. Почему round-per-line и round-total дают разные result?
179. Как сделать Money value object с корректным hash/equality?
180. Когда minor units лучше BigDecimal и какие риски у long?
181. Как SQL precision/scale и JSON representation влияют на correctness?
182. Почему `stripTrailingZeros` не является универсальной canonicalization?

---

## 12. Modern Java, reflection и runtime boundaries

Связано: [[03_Java_Core/Records Sealed Pattern Matching|Records Sealed Pattern Matching]], [[03_Java_Core/Reflection|Reflection]], [[03_Java_Core/Java 21 to Java 25|Java 21 to Java 25]].

183. Когда record лучше class и когда generated component equality мешает?
184. Как sealed hierarchy помогает exhaustive pattern matching?
185. Чем runtime reflection ограничена modules/encapsulation?
186. Как type erasure влияет на reflection generic metadata?
187. Чем `Class<T>` отличается от parameterized type token?
188. Когда dynamic proxy не может proxy class и почему frameworks используют bytecode generation?
189. Какие reflection assumptions ломают AOT/native image?
190. Что virtual threads изменили в blocking backend, а что не изменили?
191. Почему virtual threads не убирают connection pool/resource limits?
192. Как отличать final, preview, incubator и experimental feature перед production adoption?

---

## 13. Date Time API, timezone и Clock

Связано: [[03_Java_Core/Date Time API Time Zones Clock|Date Time API Time Zones Clock]].

193. Почему `LocalDateTime` не подходит для audit timestamp?
194. Чем `Instant`, `OffsetDateTime` и `ZonedDateTime` отличаются по смыслу?
195. Чем `ZoneId` отличается от `ZoneOffset`?
196. Что происходит при DST gap и DST overlap?
197. Когда использовать `Duration`, а когда `Period`?
198. Как написать тест времени без `Thread.sleep`?
199. Почему `Instant.now()` внутри domain service ухудшает тестируемость?
200. Как хранить «каждый день в 09:00 по локальному времени пользователя»?
201. Почему UTC не решает задачу локального расписания полностью?
202. Как определить, истёк ли token на exact boundary?
203. Какие проблемы возникают при сериализации времени между Java, JS и SQL?
204. Как clock skew влияет на distributed ordering?
205. Как отличить «через 24 часа» от «завтра в то же локальное время»?
206. Как спроектировать API для scheduled notification: instant, local time, zone или offset?

---

## 14. Enum, EnumSet и EnumMap

Связано: [[03_Java_Core/Enum EnumSet EnumMap|Enum EnumSet EnumMap]].

207. Почему `ordinal()` нельзя использовать для persistence/API?
208. Когда `name()` достаточно, а когда нужен отдельный external code?
209. Как реализован `EnumSet` концептуально и почему он эффективен?
210. Почему `EnumMap` лучше `HashMap<Enum, V>` для fixed enum key space?
211. Что произойдёт при добавлении enum constant в середину declaration?
212. Как сделать backward-compatible enum evolution в public API?
213. Когда enum strategy pattern уместен, а когда вреден?
214. Почему `default` в switch по enum может скрыть production bug?
215. Как моделировать unknown value от внешней системы?
216. Чем enum отличается от sealed hierarchy для domain states?
217. Почему enum плох для справочника, который меняется без релиза?
218. Как тестировать transition table на EnumMap?
219. Когда `EnumSet.allOf` может стать authorization bug после добавления новой permission?
220. Как добавить новый enum value в Kafka/REST contract без падения старых consumers?

---

## Критерий закрытия Core Java банка

- [ ] Не менее 175 вопросов имеют score ≥ 4.
- [ ] Все вопросы 13–38 (`HashMap`) отвечаются без схемы.
- [ ] На collection case выбор защищается workload-ом, а не только Big-O.
- [ ] На каждый раздел есть минимум один кодовый reproduction.
- [ ] Пройден [[16_Mock_Interviews/Mock Interview 01 — Java Core Collections Generics|Java Core mock]] с итогом ≥ 4.
