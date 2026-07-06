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
  - "[[03_Java_Core/Collections Framework Deep Dive|Collections Framework Deep Dive]]"
  - "[[04_Concurrency/ConcurrentHashMap Internals|ConcurrentHashMap Internals]]"
---

# HashMap Deep Dive

## TL;DR

`HashMap` — не «таблица, где всё O(1)», а массив buckets, в которых ключ ищется по смешанному hash и затем по `equals`. Средняя стоимость `get/put` близка к O(1) при нормальном распределении, но зависит от качества ключа, capacity, load factor, коллизий и resize. В актуальном OpenJDK длинный bucket может стать red-black tree, но конкретные пороги — implementation detail, а не контракт API.

На собеседовании Senior должен уметь:

- пройти `put` и `get` по шагам;
- объяснить связь `hashCode` и `equals`;
- воспроизвести mutable-key bug;
- отличить capacity, size, threshold и load factor;
- объяснить resize и цену неправильного initial capacity;
- разобрать `computeIfAbsent`, `merge`, views и `null`-семантику;
- объяснить, почему `HashMap` нельзя использовать как concurrent map.

---

## Mental model

```text
key
 └─ hashCode()
     └─ spread high bits into low bits
         └─ index = (capacity - 1) & hash
             └─ bucket
                 ├─ empty -> insert
                 ├─ first node matches -> replace/read
                 ├─ linked nodes -> scan by hash + equals
                 └─ tree bin -> tree lookup
```

`HashMap` сначала локализует **bucket** через hash, но окончательную equality проверяет через `equals`. Поэтому:

- одинаковый hash не означает равенство;
- равные ключи обязаны иметь одинаковый hash;
- изменение key после insertion может сделать entry логически недоступной.

---

## Термины, которые нельзя путать

| Термин | Значение |
|---|---|
| `size` | количество mappings |
| `capacity` | длина внутренней таблицы buckets |
| `loadFactor` | доля заполнения, при которой планируется resize |
| `threshold` | примерно `capacity × loadFactor` |
| collision | два разных ключа попали в один bucket |
| resize | создание большей таблицы и перераспределение nodes |
| treeification | превращение длинного bucket в tree bin в конкретной реализации OpenJDK |

`HashMap` API гарантирует общую модель hash table, отсутствие порядка, допустимость одного `null` key и `null` values. Внутренние константы и форма nodes не являются публичным контрактом.

---

## Как работает `put`

Упрощённо:

1. Для `null` key используется специальный путь с hash `0`.
2. Для обычного key вызывается `hashCode` и выполняется дополнительное смешивание битов.
3. По маске `(n - 1) & hash` выбирается bucket. Capacity держится степенью двойки, поэтому `% n` не нужен.
4. Если bucket пуст — создаётся node.
5. Если первая node имеет тот же hash и ключ равен через `equals` — value заменяется.
6. Иначе просматривается chain либо tree bin.
7. После структурной вставки увеличивается `size`.
8. Если `size > threshold`, выполняется resize.

### Почему смешиваются старшие и младшие биты

При capacity 16 индекс определяется только четырьмя младшими битами. Если пользовательский `hashCode` различается преимущественно старшими битами, без spreading возникало бы больше коллизий. Реализация переносит часть старших битов вниз, улучшая распределение для типичных несовершенных hash-функций.

> [!warning]
> Hash spreading не спасает key с константным `hashCode`. Контракт формально не нарушен, но performance деградирует.

---

## Как работает `get`

1. Вычисляется hash тем же способом.
2. Находится bucket.
3. Проверяется первая node.
4. Затем chain/tree.
5. Совпадение требует одинакового hash и equality key.

Упрощённая логика сравнения:

```java
node.hash == hash && (node.key == key || key.equals(node.key))
```

Reference identity — быстрый путь; семантическая equality — основной контракт.

---

## Коллизии и tree bins

Коллизия нормальна: пространство `int` hash ограничено, а ключей может быть сколько угодно. Проблемой становится плохое распределение, при котором один bucket растёт непропорционально.

В текущем OpenJDK используются list bins и tree bins. Часто на интервью ожидают числа `8 / 6 / 64`:

- treeify threshold около 8 nodes;
- обратный переход около 6;
- treeification допускается только при достаточно большой общей таблице, обычно capacity от 64; иначе предпочтительнее resize.

Это нужно знать как устройство распространённой реализации, но ответ должен содержать оговорку:

> «Пороговые значения относятся к реализации OpenJDK и не являются гарантией интерфейса `Map` или спецификации `HashMap`. Код приложения не должен зависеть от них».

Даже tree bin не делает плохой key хорошим: растут memory overhead, branch cost и сложность диагностики.

---

## Resize без мифа «полный rehash каждого key»

При удвоении capacity node из старого bucket либо остаётся на прежнем index, либо переезжает на `oldIndex + oldCapacity`. Это определяется дополнительным битом hash. В актуальной реализации сохранённый hash позволяет не вызывать пользовательский `hashCode` заново для каждого key.

Цена resize:

- allocation новой table;
- проход по старым buckets;
- relink/split nodes;
- временный allocation pressure;
- latency spike при большой map.

Поэтому initial capacity важен, если ожидаемый размер известен. Но завышать его тоже плохо: iteration у `HashMap` зависит не только от `size`, но и от capacity, а пустая огромная table тратит память и ухудшает traversal.

Пример оценки:

```java
int expectedEntries = 100_000;
Map<String, Order> orders = HashMap.newHashMap(expectedEntries);
```

В новых JDK фабрика `newHashMap(expectedSize)` удобнее ручного расчёта capacity и load factor.

---

## `null`, `get` и `containsKey`

`HashMap` допускает `null` values. Поэтому:

```java
V value = map.get(key);
```

`null` означает два разных состояния:

1. key отсутствует;
2. key существует и mapped to `null`.

Различение:

```java
if (map.containsKey(key)) {
    // mapping exists, even if value == null
}
```

В production лучше не использовать `null` values без сильной причины: они усложняют cache semantics, `compute*` методы и API contracts.

---

## Mutable key bug

```java
import java.util.HashMap;
import java.util.Map;
import java.util.Objects;

final class UserKey {
    private String email;

    UserKey(String email) {
        this.email = email;
    }

    void changeEmail(String email) {
        this.email = email;
    }

    @Override
    public boolean equals(Object other) {
        return other instanceof UserKey that
                && Objects.equals(email, that.email);
    }

    @Override
    public int hashCode() {
        return Objects.hash(email);
    }
}

class MutableKeyDemo {
    public static void main(String[] args) {
        Map<UserKey, String> map = new HashMap<>();
        UserKey key = new UserKey("a@example.com");

        map.put(key, "stored");
        key.changeEmail("b@example.com");

        System.out.println(map.get(key));      // обычно null
        System.out.println(map.size());        // 1
        System.out.println(map.entrySet());    // entry физически существует
    }
}
```

Entry остаётся в bucket, рассчитанном по старому hash. Новый lookup идёт в другой bucket. Map не обязана отслеживать mutation key.

**Надёжный key:** immutable value object, record с immutable components, UUID/String/Long либо другой тип со стабильной equality.

---

## Map API, на котором валят follow-up

### `putIfAbsent`

Добавляет value, если key не связан с non-null value. Из-за `null` semantics поведение может отличаться от интуитивного «key отсутствует».

### `computeIfAbsent`

```java
map.computeIfAbsent(customerId, ignored -> new ArrayList<>()).add(order);
```

Риски:

- mapping function не должна рекурсивно изменять ту же map непредсказуемым образом;
- если function возвращает `null`, mapping не создаётся;
- в обычном `HashMap` это не делает операцию thread-safe;
- тяжёлую I/O-операцию нельзя бездумно прятать внутрь cache population;
- exception из function пробрасывается, mapping не считается успешно созданным.

### `merge`

```java
counts.merge(word, 1L, Long::sum);
```

Хорош для counters и aggregation. Если remapping function возвращает `null`, mapping удаляется — важный follow-up.

### `compute`

Подходит, когда решение зависит и от key, и от текущего value. Часто ухудшает читаемость, если callback содержит бизнес-логику, I/O и несколько ветвей.

---

## Views: `keySet`, `values`, `entrySet`

Это **backed views**, а не snapshot.

```java
Map<String, Integer> map = new HashMap<>();
map.put("a", 1);
map.put("b", 2);

var keys = map.keySet();
keys.remove("a");

System.out.println(map); // {b=2}
```

Изменения view могут менять map и наоборот. Для независимой копии нужен явный copy:

```java
Set<String> snapshot = Set.copyOf(map.keySet());
```

`entrySet` обычно является правильным способом iteration по key-value. Цикл по `keySet` + `get` делает лишний lookup и хуже выражает намерение.

---

## Fail-fast не является механизмом синхронизации

Iterator `HashMap` best-effort обнаруживает structural modification и может бросить `ConcurrentModificationException`. Это диагностическое поведение, а не гарантия:

- exception может не возникнуть;
- отсутствие exception не означает thread-safety;
- `HashMap` при concurrent writes использовать нельзя;
- для concurrent access выбирают confinement, external locking, immutable snapshot или `ConcurrentHashMap` в зависимости от semantics.

---

## `HashMap` vs соседние реализации

| Реализация | Когда выбирать | Главная ловушка |
|---|---|---|
| `HashMap` | обычный lookup без ordering/concurrency | mutable key, resize, no order |
| `LinkedHashMap` | predictable encounter order, простой access-order cache | не полноценный concurrent cache |
| `TreeMap` | sorted/range queries, floor/ceiling | equality определяется comparator ordering |
| `EnumMap` | keys одного enum | нельзя null key, только один enum type |
| `IdentityHashMap` | identity semantics, graph algorithms/framework internals | `==` вместо `equals`, почти никогда для domain data |
| `ConcurrentHashMap` | concurrent reads/writes | compound workflows всё равно требуют понимания atomic API |
| immutable `Map.of/copyOf` | read-only snapshot/config | запрещает null, изменение невозможно |

---

## Senior answer — 30–60 секунд

> `HashMap` хранит entries в массиве buckets. Для key вычисляется `hashCode`, hash дополнительно смешивается, затем index выбирается маской по capacity, которая обычно является степенью двойки. В bucket совпадение ищется сначала по hash, затем по `equals`. Средняя сложность `get/put` близка к O(1), но зависит от распределения. Коллизии хранятся в chain, а в OpenJDK длинные bins могут treeify — это implementation detail. При превышении threshold table resize-ится. Ключ должен иметь стабильные `equals/hashCode`; mutable key может сделать entry недоступной. `HashMap` не thread-safe, fail-fast iterator не заменяет синхронизацию.

---

## Production case

### Симптом

После обновления поля entity cache перестал находить запись, хотя `size` не уменьшился.

### Диагностика

1. Снять heap dump или вывести `entrySet` в безопасной тестовой среде.
2. Проверить, какие поля входят в `equals/hashCode`.
3. Сравнить hash key до insertion и после mutation.
4. Проверить Lombok `@Data/@EqualsAndHashCode` и lazy relations.
5. Найти места, где entity используется как key.

### Исправление

- заменить key на immutable business identifier;
- не использовать mutable entity как key;
- очистить/перестроить повреждённую map;
- добавить regression test;
- зафиксировать equality policy в модели.

---

## Типичные плохие ответы

- «`HashMap` всегда O(1)» — игнорируются collisions, resize и hostile keys.
- «Коллизий быть не должно» — они неизбежны.
- «После восьми элементов всегда дерево» — нет оговорки про capacity и implementation detail.
- «`ConcurrentModificationException` защищает от гонок» — неверно.
- «`hashCode` уникален» — неверно.
- «Достаточно переопределить `hashCode`» — без `equals` семантика не работает.
- «Для thread-safety обернём каждый `get/put` в synchronized» — compound operations и design не разобраны.

---

## Практика руками

- [ ] Воспроизвести mutable-key bug.
- [ ] Создать key с constant hash и измерить degradation через JMH или хотя бы controlled benchmark.
- [ ] Показать `null` ambiguity через `get/containsKey`.
- [ ] Показать backed view через `keySet().remove`.
- [ ] Сравнить iteration `entrySet` и `keySet + get` на чтение кода и benchmark.
- [ ] Предварительно рассчитать map под 1 млн элементов и измерить число resize/latency.
- [ ] Реализовать небольшой LRU через `LinkedHashMap`, затем объяснить, почему это не production distributed cache.

---

## Interview questions

1. Пройди `HashMap.put` по шагам, не называя только «hash table».
2. Почему capacity обычно степень двойки?
3. Зачем implementation смешивает high и low bits hash?
4. Что произойдёт при двух разных keys с одинаковым hash?
5. Почему `equals == true` требует одинакового hash, а обратное неверно?
6. Как mutable key ломает lookup и почему entry остаётся в map?
7. Что происходит при resize и почему он может дать latency spike?
8. Чем `size`, capacity, threshold и load factor отличаются?
9. Почему завышенный initial capacity тоже вреден?
10. Какие детали treeification являются API contract, а какие — OpenJDK internals?
11. Почему `get(key) == null` не доказывает отсутствие key?
12. Что делает `computeIfAbsent`, если function возвращает `null`?
13. Что делает `merge`, если remapping function возвращает `null`?
14. Почему `computeIfAbsent` на `HashMap` не решает concurrent cache population?
15. Почему `entrySet` обычно лучше `keySet + get`?
16. Что означает, что `keySet` — backed view?
17. Почему fail-fast best-effort и на него нельзя опираться для correctness?
18. Когда `LinkedHashMap`, `TreeMap`, `EnumMap`, `IdentityHashMap` лучше `HashMap`?
19. Что произойдёт, если key имеет дорогой `equals`?
20. Как диагностировать memory leak, где root — static `HashMap`?

---

## Hard follow-ups

1. Может ли два unequal key заменять друг друга в `TreeMap`, но сосуществовать в `HashMap`? Почему?
2. Что изменится, если `hashCode` стабилен, но `equals` зависит от mutable field?
3. Почему hash-flooding является не только performance, но иногда security concern?
4. Как hash map ведёт себя при плохом distribution, но отсутствии прямых collisions на малой capacity?
5. Почему cache на `computeIfAbsent` может удерживать failed/slow work или вызвать stampede в другой реализации?
6. Что делать, если key — byte array?
7. Чем defensive copy key отличается от immutable key type?
8. Можно ли безопасно публиковать read-only `HashMap` нескольким threads после построения? Какие условия publication нужны?
9. Что означает «structural modification» для iterator?
10. Почему `Collections.synchronizedMap` требует внешней синхронизации при iteration?

---

## Шпаргалка

```text
HashMap = table -> bucket -> node/tree
index = spread(hashCode) & (capacity - 1)
match = same hash + (same reference || equals)
size != capacity != threshold
average get/put ~ O(1), not guaranteed
resize has latency/allocation cost
mutable key = lost lookup
views are backed, not snapshots
fail-fast != thread-safe
OpenJDK thresholds != API contract
```

---

## Официальные источники

- [HashMap — Java SE 25 API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/HashMap.html)
- [Map — Java SE 25 API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Map.html)
- [OpenJDK HashMap source](https://github.com/openjdk/jdk/blob/master/src/java.base/share/classes/java/util/HashMap.java)
- [Collections Framework overview](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/doc-files/coll-overview.html)

## Критерии закрытия темы

- [ ] Могу дать ответ 30 секунд и 2 минуты.
- [ ] Рисую `put/get/resize` без заметки.
- [ ] Воспроизвожу mutable-key bug.
- [ ] Не выдаю OpenJDK thresholds за specification.
- [ ] Выбираю альтернативную Map под production-case.
- [ ] Отвечаю минимум на 16 из 20 основных вопросов с score ≥ 4.
