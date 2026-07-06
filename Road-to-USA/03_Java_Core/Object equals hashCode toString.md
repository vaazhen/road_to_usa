---
type: skill
status: active
updated: 2026-07-05
---

- "[[03_Java_Core/Collections Framework Deep Dive|Java Collections]]"

  - "[[03_Java_Core/HashMap Deep Dive|HashMap]]"

  - "JPA Hibernate"

  - "[[10_Architecture/DDD|DDD]]"

  - "[[06_Spring_Enterprise/Spring Testing Strategy|Spring Testing Strategy]]"

---

# Object equals hashCode toString

## TL;DR

`equals`, `hashCode` и `toString` — это базовый object contract в Java: как объект сравнивается, как живёт в hash-based collections и как выглядит в логах/debug. На Senior-уровне важно не «сгенерировать через IDE», а выбрать правильную equality-семантику: identity, value object, entity, proxy-aware entity, record.

Главный production-баг: mutable object положили ключом в `HashMap`/`HashSet`, потом изменили поле из `equals/hashCode` — объект физически лежит в старом bucket, но логически ищется по новому hash. Второй частый баг — `toString()` у JPA entity вызывает lazy-loading, рекурсию или утечку PII/secrets.

Версия в этой заметке: Java 21–25, Spring Boot 3/4, Hibernate 6/7. Базовый контракт методов стабилен, но в современном коде чаще используются `record`, Lombok, JPA proxies и generated identifiers — именно там ломаются Senior-кейсы.

---

## Mental model

Представь склад с ячейками.

`hashCode()` — это номер коридора, куда кладут коробку. `equals()` — это проверка конкретной коробки внутри коридора: та ли это коробка, которую мы ищем. `toString()` — это этикетка на коробке для человека.

Если две коробки «одинаковые» по `equals`, они обязаны попадать в один и тот же коридор по `hashCode`. Иначе кладовщик будет искать в неправильном коридоре и скажет: «нет такой коробки», хотя она лежит на складе.

Если две разные коробки попали в один коридор, это нормально: внутри коридора кладовщик сравнит их через `equals`. Это hash collision, не ошибка контракта.

Где метафора ломается так же, как реальная Java:

> [!warning] Где ломается модель

> - Если ты поменял адрес на коробке после того, как положил её на склад, поиск сломается — mutable key в `HashMap`.

> - Если номер коридора всегда одинаковый, склад всё ещё корректен, но превращается почти в линейный список — плохой `hashCode`.

> - Если этикетка печатает секреты, lazy relations или весь граф объектов, лог превращается в утечку данных или `StackOverflowError` — плохой `toString`.

> - Если коробка — JPA entity с database id, которого ещё нет до `persist`, equality может измениться во время lifecycle.

---

## Как это работает внутри

### Карта механизма

| Метод                        | Дефолт в `Object`                    | Для чего нужен                     | Где критичен                                     |
| ---------------------------- | ------------------------------------ | ---------------------------------- | ------------------------------------------------ |
| `equals(Object)`             | Reference equality, почти как `==`   | Логическое равенство               | `List.contains`, `Set`, domain comparison, tests |
| `hashCode()`                 | Identity-based integer               | Быстрый выбор bucket в hash table  | `HashMap`, `HashSet`, `ConcurrentHashMap`        |
| `toString()`                 | `ClassName@hexHash`                  | Человеческое представление объекта | logs, debug, exceptions, observability           |
| `System.identityHashCode(x)` | Identity hash независимо от override | Диагностика identity               | Debug proxy/cache/object identity bugs           |
| `Objects.equals(a,b)`        | Null-safe equals                     | Защита от NPE                      | Value object implementation                      |
| `Objects.hash(...)`          | Utility hash over fields             | Простая реализация                 | Не hot path из-за varargs/boxing overhead        |

Официальный контракт `Object.hashCode()` говорит: если два объекта равны по `equals`, их `hashCode` обязан быть одинаковым; обратное не требуется — одинаковый hash не означает равенство. Дефолтный `Object.toString()` эквивалентен имени класса + `@` + hex-представлению hash code, если метод не переопределён.

### Как HashMap использует `hashCode` и `equals`

```mermaid
flowchart TD
  A["map.get(key)"] --> B["Compute key.hashCode()"]
  B --> C["Spread hash bits"]
  C --> D["Find bucket index"]
  D --> E{"Bucket empty?"}
  E -->|yes| F["Return null"]
  E -->|no| G["Compare stored hash"]
  G --> H["Compare key by equals()"]
  H -->|match| I["Return value"]
  H -->|no match| J["Check next node/tree node"]
  J --> H
```

Hash-based collection не сканирует всю таблицу. Она сначала вычисляет hash, выбирает bucket, а уже потом вызывает `equals` только на кандидатах в этом bucket.

Отсюда Senior-правило: `hashCode` не отвечает на вопрос «объекты равны?». Он отвечает на вопрос «где искать кандидатов?». Финальное решение делает `equals`.

### Контракт `equals`

| Свойство   | Требование                                  | Что ломает                                 |
| ---------- | ------------------------------------------- | ------------------------------------------ |
| Reflexive  | `x.equals(x)` всегда `true`                 | Некорректная логика с proxy/state          |
| Symmetric  | `x.equals(y)` == `y.equals(x)`              | `instanceof` + subclass с новой семантикой |
| Transitive | если `x=y` и `y=z`, то `x=z`                | Наследование value classes                 |
| Consistent | результат стабилен, пока поля не изменились | Mutable fields, lazy loading, time/random  |
| Non-null   | `x.equals(null)` всегда `false`             | Неправильный cast без проверки             |

Минимальный value object:

```java

package demo;



import java.util.Objects;



public final class Money {

    private final long cents;

    private final String currency;



    public Money(long cents, String currency) {

        this.cents = cents;

        this.currency = Objects.requireNonNull(currency);

    }



    @Override

    public boolean equals(Object other) {

        if (this == other) return true;

        if (!(other instanceof Money money)) return false;

        return cents == money.cents && currency.equals(money.currency);

    }



    @Override

    public int hashCode() {

        return Objects.hash(cents, currency);

    }



    @Override

    public String toString() {

        return "Money[cents=" + cents + ", currency=" + currency + "]";

    }

}

```

Для `final` value class `instanceof` безопасен: subclass-ов нет, симметрия не ломается. Для non-final классов выбор между `getClass()` и `instanceof` становится архитектурным решением.

### `getClass()` vs `instanceof`

| Подход                           | Поведение                                  | Плюсы                                         | Минусы                                               |
| -------------------------------- | ------------------------------------------ | --------------------------------------------- | ---------------------------------------------------- |
| `getClass() == other.getClass()` | Равны только объекты одного runtime-класса | Строгая equality, меньше сюрпризов с subclass | Ломает Hibernate proxy и расширяемость               |
| `other instanceof Type`          | Равны объект и subtype/proxy               | Хорошо для interface/proxy/entity scenarios   | Может сломать symmetry/transitivity при наследовании |
| `canEqual` pattern               | Subclass явно подтверждает совместимость   | Защита equality при наследовании              | Усложняет код, редко нужен в обычном Java backend    |
| `final class` + `instanceof`     | Наследования нет                           | Лучший вариант для value object               | Не подходит для JPA entity/proxy                     |

Для domain value objects лучше делать класс `final` или использовать `record`. Для JPA entities нельзя механически переносить этот совет: Hibernate proxy может быть subclass-ом entity.

### Records

`record` автоматически получает constructor, accessors, `equals`, `hashCode` и `toString` на основе компонентов record. Это хороший дефолт для immutable DTO/value-like объектов.

```java

package demo;



public record UserKey(long tenantId, String email) {

}

```

Для этого record две записи равны, если они одного record-типа и все компоненты равны. Это отлично подходит для keys, events, commands, DTO, projection models. Но record не решает доменную семантику сам: если компонент mutable или содержит массив, можно получить неожиданные эффекты.

> [!tip] Senior signal

> `record` хорош там, где equality действительно равна equality всех компонентов. Если поле техническое (`traceId`, `loadedAt`, `version`) и не должно участвовать в equality, record по умолчанию может быть неправильным выбором.

### Arrays, BigDecimal, Comparable

| Тип                   | Нюанс                                                           | Что делать                                                                 |
| --------------------- | --------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `int[]`, `String[]`   | `array.equals` сравнивает reference identity                    | Использовать `Arrays.equals` / `Arrays.deepEquals`                         |
| `BigDecimal`          | `new BigDecimal("1.0").equals(new BigDecimal("1.00")) == false` | Для числовой equality использовать `compareTo`, но осторожно с collections |
| `TreeSet` / `TreeMap` | Используют `compareTo`/`Comparator`, а не `equals`              | Comparator должен быть consistent with equals, если не хочешь сюрпризов    |
| `HashSet` / `HashMap` | Используют `hashCode` + `equals`                                | Не менять поля, участвующие в hash, пока объект внутри collection          |

Пример с `BigDecimal`:

```java

package demo;



import java.math.BigDecimal;



public class BigDecimalEqualityDemo {

    public static void main(String[] args) {

        BigDecimal a = new BigDecimal("1.0");

        BigDecimal b = new BigDecimal("1.00");



        System.out.println(a.equals(b));        // false: scale differs

        System.out.println(a.compareTo(b) == 0); // true: numeric value equal

    }

}

```

### `toString`

`toString` — это не сериализация и не API contract. Это debug/log representation.

Хороший `toString`:

- короткий;

- не делает I/O;

- не вызывает lazy relations;

- не раскрывает passwords/tokens/personal data;

- не печатает огромные payloads;

- не уходит в recursion по bidirectional graph.

```java

package demo;



public final class PaymentRequest {

    private final String paymentId;

    private final String userId;

    private final String cardToken;



    public PaymentRequest(String paymentId, String userId, String cardToken) {

        this.paymentId = paymentId;

        this.userId = userId;

        this.cardToken = cardToken;

    }



    @Override

    public String toString() {

        return "PaymentRequest[paymentId=" + paymentId + ", userId=" + userId + ", cardToken=***]";

    }

}

```

> [!warning] Production rule

> `toString()` не должен быть удобным способом «посмотреть всё». В production logs это превращается в latency, PII leak, recursive graph traversal и случайные database queries.

---

## Senior answer (30-60 секунд на собесе)

`equals`, `hashCode` и `toString` — это базовые методы `Object`, которые определяют логическое равенство, поведение объекта в hash-based collections и человекочитаемое debug-представление.

В production это важно из-за `HashMap`/`HashSet`, cache keys, deduplication, domain value objects, JPA entities и логирования. `HashMap` сначала использует `hashCode`, чтобы найти bucket, а потом `equals`, чтобы выбрать конкретный key. Поэтому равные объекты обязаны иметь одинаковый hash, но одинаковый hash не означает равенство.

Ломается это на mutable keys, нарушении symmetry/transitivity, неправильном `equals` для JPA entities/proxies, Lombok `@Data` на entity, `toString` с lazy relations/secrets и array fields. Trade-off: value-based equality удобна, но требует immutable/stable fields; identity equality проще, но плохо работает для value objects и detached entities. Не надо переопределять эти методы «по привычке» — сначала надо выбрать equality-семантику: identity, value object, entity by business key/generated id, record или explicit key.

---

## Production case

Симптом: в payment-service начал расти duplicate processing. Логи показывали, что один и тот же payment иногда дважды попадал в in-memory dedup cache. Cache был обычным `ConcurrentHashMap<PaymentKey, ProcessingState>`.

Код выглядел нормально:

```java

package demo;



import java.util.Objects;



public class PaymentKey {

    private String provider;

    private String externalId;



    public PaymentKey(String provider, String externalId) {

        this.provider = provider;

        this.externalId = externalId;

    }



    public void normalize() {

        this.provider = provider.toUpperCase();

        this.externalId = externalId.trim();

    }



    @Override

    public boolean equals(Object other) {

        if (this == other) return true;

        if (!(other instanceof PaymentKey key)) return false;

        return Objects.equals(provider, key.provider)

            && Objects.equals(externalId, key.externalId);

    }



    @Override

    public int hashCode() {

        return Objects.hash(provider, externalId);

    }

}

```

Проблема была в порядке операций:

```java

package demo;



import java.util.concurrent.ConcurrentHashMap;



public class PaymentDedup {

    private final ConcurrentHashMap<PaymentKey, String> map = new ConcurrentHashMap<>();



    public void process(PaymentKey key) {

        map.putIfAbsent(key, "PROCESSING");

        key.normalize();

        boolean exists = map.containsKey(key);

        System.out.println("exists=" + exists);

    }

}

```

Гипотезы: race condition в `ConcurrentHashMap`, разные encodings у provider, баг в Kafka retry, проблема с idempotency key, clock skew.

Как проверяли:

- вывели `key.hashCode()` до `putIfAbsent` и после `normalize`;

- добавили unit test на mutable key;

- сняли heap dump и нашли два логически одинаковых `PaymentKey` в разных buckets;

- проверили, что `ConcurrentHashMap` не виноват: контракт key был нарушен до конкурентной части.

Root cause: поля, участвующие в `equals/hashCode`, изменялись после помещения key в hash table. Объект остался в bucket, выбранном по старому hash, а поиск шёл по новому hash.

Фикс: key сделали immutable, normalization перенесли в factory method.

```java

package demo;



import java.util.Locale;

import java.util.Objects;



public final class PaymentKey {

    private final String provider;

    private final String externalId;



    private PaymentKey(String provider, String externalId) {

        this.provider = provider;

        this.externalId = externalId;

    }



    public static PaymentKey of(String provider, String externalId) {

        return new PaymentKey(

            provider.toUpperCase(Locale.ROOT),

            externalId.trim()

        );

    }



    @Override

    public boolean equals(Object other) {

        if (this == other) return true;

        if (!(other instanceof PaymentKey key)) return false;

        return provider.equals(key.provider) && externalId.equals(key.externalId);

    }



    @Override

    public int hashCode() {

        return Objects.hash(provider, externalId);

    }



    @Override

    public String toString() {

        return "PaymentKey[provider=" + provider + ", externalId=" + externalId + "]";

    }

}

```

Как предотвратили повтор:

- все map/cache keys стали immutable `final` classes или `record`;

- добавили EqualsVerifier tests для ключевых value objects;

- запретили Lombok `@Data` на JPA entities;

- добавили code review rule: поля из `equals/hashCode` не должны быть mutable после публикации объекта;

- для payment idempotency key добавили database unique constraint, потому что in-memory dedup не является source of truth.

---

## Что упускают на Middle, но обязаны знать на Senior

### 1. Equality — это бизнес-семантика, а не IDE generation

Middle часто говорит: «надо переопределить `equals` и `hashCode`». Senior сначала спрашивает: это entity или value object? equality по identity, business key, database id или всем полям? Должна ли equality переживать serialization, detached JPA state, proxy, retry, cache?

### 2. Mutable key ломает collection без exception

`HashMap` не знает, что key изменился. Она не переселяет entry в новый bucket. Поэтому баг проявляется как «containsKey иногда false», а не как явная ошибка.

### 3. Наследование ломает symmetry/transitivity

`getClass()` защищает от смешивания parent/subclass, но ломает proxy scenarios. `instanceof` дружит с proxy, но может нарушить symmetry, если subclass добавляет значимые поля. Senior обычно избегает inheritance для value classes: `final class` или `record`.

### 4. JPA entity equality — отдельная тема

Generated id появляется не сразу. Если `hashCode` зависит от `id`, он может измениться после `persist`. Hibernate proxy может ломать `getClass()` checks. `toString()` может вызвать lazy-loading. Для entities надо явно выбирать strategy: default identity, natural/business key, assigned UUID, или осторожный generated-id pattern.

### 5. `toString` — часть observability, а не мусорный метод

Плохой `toString` может раскрыть token/password, загрузить полбазы через lazy relations, вызвать recursion между `Order` и `OrderLine`, создать огромный log line и сломать ingestion в Loki/ELK.

### 6. `equals` не обязан быть consistent with `compareTo`, но collections от этого страдают

`TreeSet` использует comparator/`compareTo`; `HashSet` использует `equals/hashCode`. Если `compareTo` считает два объекта равными, а `equals` нет, разные collections будут вести себя по-разному. Классический пример — `BigDecimal`.

### 7. `Objects.hash` удобен, но не всегда бесплатен

`Objects.hash(a,b,c)` создаёт varargs array и может boxing-ить primitive values. Для обычного domain-кода это нормально, для hot-path key objects в high-throughput cache лучше ручная реализация или record/IDE-generated code.

---

## Типичные ошибки и антипаттерны

### 1. Переопределили `equals`, но забыли `hashCode`

Плохо:

```java

package demo;



public final class UserId {

    private final long value;



    public UserId(long value) {

        this.value = value;

    }



    @Override

    public boolean equals(Object other) {

        return other instanceof UserId id && value == id.value;

    }

}

```

Что ломается: `new UserId(1).equals(new UserId(1)) == true`, но в `HashSet` они могут попасть как разные элементы, потому что `hashCode` остался identity-based.

Нормально:

```java

package demo;



public final class UserId {

    private final long value;



    public UserId(long value) {

        this.value = value;

    }



    @Override

    public boolean equals(Object other) {

        return other instanceof UserId id && value == id.value;

    }



    @Override

    public int hashCode() {

        return Long.hashCode(value);

    }

}

```

### 2. Mutable key в `HashMap`

Плохо:

```java

package demo;



import java.util.HashMap;

import java.util.Map;

import java.util.Objects;



public class MutableKeyDemo {

    public static void main(String[] args) {

        Map<Key, String> map = new HashMap<>();

        Key key = new Key("A");

        map.put(key, "value");

        key.code = "B";

        System.out.println(map.get(key)); // null

    }



    static class Key {

        String code;



        Key(String code) {

            this.code = code;

        }



        @Override

        public boolean equals(Object other) {

            return other instanceof Key key && Objects.equals(code, key.code);

        }



        @Override

        public int hashCode() {

            return Objects.hash(code);

        }

    }

}

```

Фикс: immutable key.

```java

package demo;



public record Key(String code) {

}

```

### 3. `equals` через `hashCode`

Плохо:

```java

package demo;



public final class BadKey {

    private final String a;

    private final String b;



    public BadKey(String a, String b) {

        this.a = a;

        this.b = b;

    }



    @Override

    public boolean equals(Object other) {

        return other instanceof BadKey key && hashCode() == key.hashCode();

    }



    @Override

    public int hashCode() {

        return a.hashCode() * 31 + b.hashCode();

    }

}

```

Почему ломается: hash collision возможен. Одинаковый hash не значит равенство.

### 4. Lombok `@Data` на JPA entity

Плохо:

```java

package demo;



import jakarta.persistence.Entity;

import jakarta.persistence.Id;

import jakarta.persistence.OneToMany;

import java.util.List;

import lombok.Data;



@Data

@Entity

class OrderEntity {

    @Id

    private Long id;



    @OneToMany(mappedBy = "order")

    private List<OrderLineEntity> lines;

}



@Entity

class OrderLineEntity {

    @Id

    private Long id;

}

```

Проблемы:

- `equals/hashCode` могут включить mutable id и lazy collections;

- `toString` может загрузить `lines`;

- bidirectional relation может уйти в recursion;

- proxy-class сравнение может дать сюрпризы.

Лучше писать явно и коротко:

```java

package demo;



import jakarta.persistence.Entity;

import jakarta.persistence.Id;

import java.util.Objects;



@Entity

class OrderEntity {

    @Id

    private Long id;



    public Long id() {

        return id;

    }



    @Override

    public boolean equals(Object other) {

        if (this == other) return true;

        if (!(other instanceof OrderEntity order)) return false;

        return id != null && Objects.equals(id, order.id);

    }



    @Override

    public int hashCode() {

        return OrderEntity.class.hashCode();

    }



    @Override

    public String toString() {

        return "OrderEntity[id=" + id + "]";

    }

}

```

> [!warning] Не универсальный рецепт

> Constant `hashCode` для generated-id JPA entities — распространённый компромисс, но не бесплатный. Он корректен для lifecycle stability, но плох для больших `HashSet`/`HashMap` из entity. Для больших collections лучше использовать immutable natural key или отдельный key/projection object.

### 5. `toString` печатает секреты

Плохо:

```java

package demo;



public record LoginRequest(String username, String password) {

}

```

Record автоматически сгенерирует `toString` с password. Для request DTO с secret-полями это опасно.

Лучше:

```java

package demo;



public record LoginRequest(String username, String password) {

    @Override

    public String toString() {

        return "LoginRequest[username=" + username + ", password=***]";

    }

}

```

### 6. Array field в record/value object

Плохо:

```java

package demo;



public record Payload(byte[] bytes) {

}

```

Проблемы: record equality для array-компонента использует `equals` массива, то есть reference equality. Плюс массив mutable.

Лучше сделать defensive copy и явно определить equality:

```java

package demo;



import java.util.Arrays;



public final class Payload {

    private final byte[] bytes;



    public Payload(byte[] bytes) {

        this.bytes = bytes.clone();

    }



    public byte[] bytes() {

        return bytes.clone();

    }



    @Override

    public boolean equals(Object other) {

        return other instanceof Payload payload && Arrays.equals(bytes, payload.bytes);

    }



    @Override

    public int hashCode() {

        return Arrays.hashCode(bytes);

    }

}

```

### 7. `toString` как JSON/API serialization

Плохо:

```java

package demo;



public final class UserDto {

    private final long id;



    public UserDto(long id) {

        this.id = id;

    }



    @Override

    public String toString() {

        return "{\"id\":" + id + "}";

    }

}

```

Почему плохо: `toString` не является стабильным API contract. Для JSON используй Jackson/JSON-B/explicit serializer, а `toString` оставь для debug.

---

## Практика руками

1. **Сломай `HashMap` mutable key.**

   Напиши key class с mutable полем, положи объект в `HashMap`, измени поле, проверь `containsKey`. Проверяемый результат: `containsKey` возвращает `false`, хотя entry всё ещё внутри map.

2. **Проверь контракт через EqualsVerifier.**

   Подключи `nl.jqno.equalsverifier:equalsverifier`, проверь 3 класса: value object, record, JPA-like entity. Проверяемый результат: тесты явно показывают, где broken equality.

3. **Сравни `HashSet` и `TreeSet` на BigDecimal.**

   Добавь `1.0` и `1.00` в оба set-а. Проверяемый результат: `HashSet` и `TreeSet` могут дать разное количество элементов из-за `equals` vs `compareTo`.

4. **Поймай lazy-loading через `toString`.**

   В Spring Boot + Hibernate сделай entity с lazy collection и `toString`, который печатает collection. Вызови `toString` вне transaction. Проверяемый результат: `LazyInitializationException` или лишний SQL внутри transaction.

5. **Сравни record с array field и обычный immutable class.**

   Создай два `Payload(byte[])` с одинаковыми байтами. Проверяемый результат: record с массивом не равен по содержимому, custom class с `Arrays.equals` равен.

6. **Проверь performance smell `Objects.hash` на hot path.**

   Напиши JMH benchmark для key object с `Objects.hash` и ручным `31 * result + field`. Проверяемый результат: увидишь overhead utility-подхода на миллионах операций.

---

## Interview questions

1. Чем `==` отличается от `equals()`?

2. Какой дефолтный `equals()` у `Object`?

3. Какой контракт между `equals()` и `hashCode()`?

4. Почему одинаковый `hashCode` не означает, что объекты равны?

5. Как `HashMap` использует `hashCode` и `equals` при `get()`?

6. Что произойдёт, если переопределить `equals`, но не переопределить `hashCode`?

7. Почему mutable key опасен для `HashMap`?

8. Что лучше для value object: `getClass` или `instanceof`?

9. Почему inheritance делает `equals` сложным?

10. Как records генерируют `equals/hashCode/toString`?

11. Когда record по умолчанию даёт неправильную equality?

12. Почему array field в record опасен?

13. Как `BigDecimal.equals` отличается от `BigDecimal.compareTo`?

14. Почему `TreeSet` и `HashSet` могут вести себя по-разному?

15. Какой `toString` генерирует `Object` по умолчанию?

16. Почему `toString` не должен быть JSON serialization?

17. Почему `toString` может быть security issue?

18. Почему `toString` у entity может вызвать lazy loading?

19. Как писать `equals/hashCode` для JPA entity с generated id?

20. Почему `id == null` у transient entity создаёт проблему equality?

21. Почему `getClass()` может сломать equality с Hibernate proxy?

22. Когда default identity equality у entity достаточно?

23. Что такое business key equality?

24. Почему `@Data` на JPA entity опасен?

25. Что делает `System.identityHashCode`?

26. Чем `Objects.equals` полезен?

27. Почему `Objects.hash` может быть дороговат на hot path?

28. Можно ли вернуть константу из `hashCode`?

29. Что будет с производительностью `HashMap`, если все ключи имеют один hash?

30. Что такое hash collision?

31. Почему `equals` не должен зависеть от current time/random/remote state?

32. Должен ли `equals` бросать exception?

33. Почему `equals(null)` должен вернуть `false`?

34. Как тестировать `equals/hashCode`?

35. Что проверяет EqualsVerifier?

36. Как реализовать equality для class hierarchy?

37. Что такое `canEqual` pattern?

38. Почему для DTO часто подходит record?

39. Почему для entity record обычно не подходит?

40. Как связаны equality и DDD Value Object?

---

## 50 follow-up questions

1. Если `a.hashCode() != b.hashCode()`, могут ли `a.equals(b)` быть `true`?

2. Если `a.hashCode() == b.hashCode()`, обязаны ли `a.equals(b)` быть `true`?

3. Почему `HashMap` сравнивает сначала hash, а потом `equals`?

4. В каком случае `HashMap.get(key)` не найдёт key, который точно был добавлен?

5. Может ли `hashCode()` возвращать отрицательное число?

6. Нужно ли делать `hashCode` cryptographically secure?

7. Почему `hashCode` не должен использовать database call?

8. Что будет, если `equals` использует поле, которого нет в `hashCode`?

9. Что будет, если `hashCode` использует поле, которого нет в `equals`?

10. Почему поля из `equals/hashCode` должны быть immutable или effectively immutable?

11. Почему `equals` должен принимать `Object`, а не конкретный тип?

12. Что сломается, если написать `boolean equals(User other)` вместо override?

13. Как аннотация `@Override` помогает поймать ошибку в `equals`?

14. Почему `getClass()` безопасен для final value class?

15. Почему `getClass()` опасен для Hibernate entity?

16. Почему `instanceof` опасен для non-final class hierarchy?

17. Как subclass с дополнительным полем может сломать symmetry?

18. Как subclass с дополнительным полем может сломать transitivity?

19. Почему Effective Java советует осторожно относиться к equality в наследовании?

20. Что лучше: composition или inheritance для value objects?

21. Почему JPA generated id не всегда хороший equality key?

22. Что происходит с entity id до `persist`?

23. Почему hashCode entity не должен меняться после сохранения?

24. Когда natural id/business key лучше generated id?

25. Когда default identity equality для entity нормальна?

26. Почему detached entity меняет требования к equality?

27. Почему `Set<Entity>` в Hibernate особенно чувствителен к equality?

28. Почему `toString` entity не должен печатать lazy collections?

29. Почему `toString` в bidirectional graph может вызвать recursion?

30. Почему `toString` не должен печатать JWT/access token/card PAN?

31. Почему record с `byte[]` может вести себя не как value object?

32. Почему record с `List` компонентом может быть mutable снаружи?

33. Как сделать defensive copy для collection/array component?

34. Чем `Arrays.equals` отличается от `Objects.equals` для массивов?

35. Чем `Arrays.deepEquals` опасен на больших графах?

36. Почему `BigDecimal` ломает ожидания про equality?

37. Что значит comparator consistent with equals?

38. Что будет, если `TreeSet` comparator считает два разных объекта равными?

39. Почему `Objects.hash` может быть bottleneck в высокочастотном key object?

40. Когда стоит кешировать `hashCode`?

41. Почему кеширование `hashCode` безопаснее для immutable object?

42. Как thread-safety связана с mutable fields в `equals/hashCode`?

43. Может ли `equals` читать volatile fields?

44. Почему `equals` не должен менять состояние объекта?

45. Почему `equals` не должен логировать слишком много?

46. Как проверить equality contract property-based тестами?

47. Почему JSON serialization не должна зависеть от `toString`?

48. Почему IDE-generated implementation не освобождает от design decision?

49. Какой вопрос ты задашь на code review при новом `equals/hashCode`?

50. Какой минимальный checklist перед merge класса, который будет key в map/cache?

---

## Шпаргалка на 30 секунд

- `equals` решает logical equality, `hashCode` выбирает bucket, `toString` помогает человеку в debug/logs.

- Равные по `equals` объекты обязаны иметь одинаковый `hashCode`; одинаковый hash не доказывает equality.

- Не клади mutable object в `HashMap`/`HashSet`, если меняются поля из `equals/hashCode`.

- Value object: `final`/`record`, immutable fields, equality по значимым полям.

- JPA entity: осторожно с generated id, Hibernate proxy, lazy fields, Lombok `@Data`, recursive `toString`.

- `toString` не должен раскрывать secrets, делать I/O, дергать lazy relations или быть API serialization.

---

## Что почитать дальше

1. [Oracle Java SE 25 — `Object`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html) — первоисточник по контрактам `equals`, `hashCode`, `toString`.

2. [Oracle Java SE 25 — `Record`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Record.html) — как records получают implicit `equals/hashCode/toString` по компонентам.

3. [Oracle Java SE 25 — `Objects`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Objects.html) — utility methods, включая `equals`, `hash`, `toString`, `toIdentityString`.

4. [Baeldung — Java equals() and hashCode() Contracts](https://www.baeldung.com/java-equals-hashcode-contracts) — хороший практический разбор contract + tests.

5. [EqualsVerifier](https://jqno.nl/equalsverifier/) — библиотека для автоматической проверки `equals/hashCode` contract в unit tests.

6. [Hibernate docs — Implementing equals() and hashCode()](https://docs.hibernate.org/stable/core.old/reference/en/html/persistent-classes-equalshashcode.html) — why business key equality важна для persistent classes.

7. [Vlad Mihalcea — equals/hashCode with JPA entity identifier](https://vladmihalcea.com/how-to-implement-equals-and-hashcode-using-the-jpa-entity-identifier/) — production-нюансы generated id и constant hashCode.

8. [Хабр — Лучшие практики реализации equals() и hashCode() на Java](https://habr.com/ru/articles/923186/) — русскоязычный материал для повторения базы и типовых вопросов.

9. [Tproger — Методы equals() и hashCode() в языке Java](https://tproger.ru/articles/equals-hashcode-java) — короткий русский обзор контракта и частых ошибок.

10. YouTube search direction: `Vlad Mihalcea equals hashCode Hibernate`, `Java equals hashCode contract`, `JUG.ru Hibernate entity equals hashCode` — ищи доклады, где разбирают именно JPA proxy/generated id, а не только junior-level контракт.

---

## Недостающие смежные темы

- [[03_Java_Core/HashMap Deep Dive|HashMap]] — без внутреннего устройства buckets/tree bins сложно объяснить, почему broken `hashCode` ломает lookup и performance.

- [[03_Java_Core/Collections Framework Deep Dive|Java Collections]] — `HashSet`, `TreeSet`, `ConcurrentHashMap`, `List.contains` используют equality по-разному.

- JPA Hibernate — entity equality, proxies, generated id, lazy-loading и `toString` требуют отдельной заметки.

- [[10_Architecture/DDD|DDD]] — Value Object vs Entity напрямую определяет equality-семантику.

- [[06_Spring_Enterprise/Spring Testing Strategy|Spring Testing Strategy]] — важно уметь тестировать equality contract, entity lifecycle и serialization/logging edge cases.

- Lombok — `@Data`, `@EqualsAndHashCode`, `@ToString` часто создают скрытые production-баги.
