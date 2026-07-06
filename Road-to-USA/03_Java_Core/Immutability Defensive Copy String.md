---
type: skill
area: Java Core
level: senior
status: active
priority: P0
updated: 2026-07-05
last_verified: 2026-07-05
versions: Java 21–25
related:
  - "[[03_Java_Core/Object equals hashCode toString|Object equals hashCode toString]]"
  - "[[04_Concurrency/Java Memory Model|Java Memory Model]]"
  - "[[03_Java_Core/Records Sealed Pattern Matching|Records Sealed Pattern Matching]]"
---

# Immutability, defensive copy и String

## TL;DR

Immutable object не меняет observable state после construction. Это упрощает reasoning, hash keys, caching, sharing и concurrency, но требует защитить не только fields от reassignment, а весь reachable mutable graph. `final` reference не делает object immutable. `record` также не гарантирует deep immutability.

`String` — canonical immutable value type: identity не важна, content equality — через `equals`, concatenation strategy зависит от context, interning нельзя использовать как business cache.

---

## Levels of immutability

1. **Reference immutability** — field `final`, reference нельзя переназначить.
2. **Shallow object immutability** — direct fields не изменяются, но referenced objects могут.
3. **Deep immutability** — весь reachable state immutable или defensively copied.
4. **Effective immutability** — object technically mutable, но после safe publication больше не изменяется по protocol.

```java
final class BadConfig {
    private final List<String> hosts;

    BadConfig(List<String> hosts) {
        this.hosts = hosts; // leak
    }

    List<String> hosts() {
        return hosts; // leak
    }
}
```

`final` защищает только reference field, а caller продолжает менять same list.

---

## Defensive copy

```java
public final class Config {
    private final List<String> hosts;

    public Config(List<String> hosts) {
        this.hosts = List.copyOf(hosts);
    }

    public List<String> hosts() {
        return hosts;
    }
}
```

Это structural shallow copy. Если элементы mutable, нужна immutable element model или deep copy.

Для arrays:

```java
public final class Secret {
    private final byte[] bytes;

    public Secret(byte[] bytes) {
        this.bytes = bytes.clone();
    }

    public byte[] bytes() {
        return bytes.clone();
    }
}
```

Для security-sensitive secret после использования может требоваться zeroing, но copies усложняют гарантированное очищение; threat model нужно обсуждать отдельно.

---

## Records are shallowly immutable

```java
public record Batch(List<Order> orders) {
    public Batch {
        orders = List.copyOf(orders);
    }
}
```

Record components final, но без copy caller мог бы менять list. Arrays в record особенно опасны:

- generated `equals` для array использует reference equality;
- accessor возвращает original array;
- state mutable.

Для array component нужно custom policy или другой type.

---

## Immutability и Java Memory Model

Correctly constructed object with final fields получает специальные visibility guarantees после safe publication, если `this` не escape-ится из constructor. Но final не исправляет:

- mutation nested object;
- unsafe publication non-final state;
- constructor escape через listener/thread/static registry;
- external resources;
- broken invariants.

Immutable objects легче безопасно shared между threads, но collection, которая их хранит, может оставаться mutable и non-thread-safe.

---

## Builder и staged construction

Builder полезен, когда много optional fields/validation:

```java
Order order = Order.builder()
        .id(id)
        .customer(customer)
        .items(items)
        .build();
```

Build должен:

- validate invariant;
- copy mutable inputs;
- не отдавать mutable builder internals;
- создавать fully initialized object.

Builder сам mutable и не обязан быть thread-safe.

---

## Withers и copy-on-write domain changes

Immutable domain model изменяется созданием нового object:

```java
public Order withStatus(Status newStatus) {
    return new Order(id, customerId, items, newStatus);
}
```

Плюсы: history/reasoning/thread safety. Минусы: allocations и copying large graphs. Для high-frequency mutable algorithms локальная mutation может быть лучше — immutability не догма.

---

## String identity, equality и pool

```java
String a = "java";
String b = "java";
String c = new String("java");

System.out.println(a == b);      // обычно true из-за interned literal
System.out.println(a == c);      // false
System.out.println(a.equals(c)); // true
```

Для content всегда `equals`. `==` проверяет identity и не должен зависеть от pool.

`intern()` возвращает canonical representation, но использовать pool как application cache опасно:

- lifecycle контролируется JVM;
- unbounded cardinality может создать memory pressure;
- semantics identity просачивается в code;
- dedicated bounded cache лучше выражает policy.

---

## String concatenation

Compiler/JVM оптимизируют concatenation expressions; современная реализация может использовать `invokedynamic`. Не нужно автоматически заменять каждое `+` на `StringBuilder`.

Но в loop repeated concatenation создаёт много intermediate values:

```java
StringBuilder out = new StringBuilder();
for (String part : parts) {
    out.append(part);
}
return out.toString();
```

Для joining:

```java
String csv = String.join(",", values);
```

Выбор — readability + profile.

`StringBuilder` не thread-safe; `StringBuffer` synchronized legacy alternative, редко нужен. Local builder не требует synchronization.

---

## Compact Strings и encoding boundary

Modern JDK может internally хранить Latin-1 strings compactly, но это implementation detail. `String` conceptually хранит Unicode text, не «UTF-8 bytes». Encoding появляется при boundary:

```java
byte[] bytes = text.getBytes(StandardCharsets.UTF_8);
String decoded = new String(bytes, StandardCharsets.UTF_8);
```

Не использовать default charset для persisted/network data.

---

## Hash caching и keys

String immutable, поэтому hash можно cache-ировать без риска изменения semantics. Это одна из причин, почему String удобен key.

Собственный immutable key должен иметь:

- stable equality fields;
- canonicalization/normalization policy до construction;
- no hidden locale/time dependent equality;
- no mutable collection/array exposure.

Email key требует решить lowercasing/Unicode/domain rules explicitly, а не просто `toLowerCase()` с default locale.

---

## Senior answer — 30–60 секунд

> Immutability — это неизменность observable state, а не просто final fields. Я защищаю mutable inputs/outputs defensive copies, проверяю nested graph, constructor escape и safe publication. `List.copyOf` даёт shallow structural immutability; mutable elements всё ещё изменяются. Record также shallow и особенно опасен с arrays. Immutable values удобны как HashMap keys и для sharing между threads. Для String content сравниваю equals, не полагаюсь на pool/identity, charset задаю только на byte boundary, а StringBuilder использую для repeated concatenation, не механически везде.

---

## Production cases

### Mutable list inside cache key

Record key содержал List, которую caller менял после insertion. HashMap lookup сломался. Исправление — copyOf и immutable elements/normalized key.

### Constructor escape

Object регистрировал listener `this` до завершения constructor. Другой thread видел partially initialized state. Исправление — factory/build then publish.

### Locale bug

Identifier нормализовался через `toLowerCase()` без Locale. На Turkish locale equality изменилась. Исправление — domain-specific normalization, часто `Locale.ROOT`, и tests.

---

## Практика

- [ ] Исправить mutable Config через defensive copy.
- [ ] Сделать immutable record с List component.
- [ ] Показать array equality issue в record.
- [ ] Воспроизвести constructor escape в test.
- [ ] Сравнить String `==` и `equals` в разных construction paths.
- [ ] Измерить concatenation in loop через JMH.
- [ ] Спроектировать immutable composite HashMap key.

---

## Interview questions

1. Почему final field не означает immutable object?
2. Чем shallow и deep immutability отличаются?
3. Что такое effective immutability?
4. Зачем defensive copy на входе и выходе?
5. Что гарантирует `List.copyOf`, а чего не гарантирует?
6. Record immutable?
7. Почему array component в record опасен?
8. Как final fields связаны с JMM?
9. Что такое constructor escape?
10. Builder thread-safe?
11. Когда immutable model слишком дорог?
12. Почему String подходит для HashMap key?
13. Чем `==` и `equals` для String отличаются?
14. Как работает string pool на conceptual level?
15. Почему `intern` не business cache?
16. Когда нужен StringBuilder?
17. Почему `+` не всегда плохо?
18. String хранится в UTF-8?
19. Где появляется charset?
20. Как locale влияет на normalized key?
21. Как сделать immutable class с Date/array/list?
22. Нужно ли cache-ировать собственный hashCode?
23. Как immutability помогает concurrency, но не решает всё?
24. Как immutable objects взаимодействуют с ORM?
25. Как тестировать отсутствие mutation leaks?

---

## Официальные источники

- [String — Java SE 25 API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html)
- [StringBuilder — Java SE 25 API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/StringBuilder.html)
- [Java Language Specification — final fields](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html)
- [Record Classes — Java Language Specification](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.10)

## Критерии закрытия темы

- [ ] Нахожу shallow mutation leaks.
- [ ] Делаю immutable composite key.
- [ ] Объясняю final/JMM без мифа «final = thread-safe».
- [ ] Различаю String identity/content/encoding.
- [ ] Отвечаю минимум на 20 из 25 вопросов с score ≥ 4.
