---
type: skill
area: Java Core
level: senior
status: active
priority: P1
updated: 2026-07-05
last_verified: 2026-07-05
versions: Java 21–25
related:
  - "[[03_Java_Core/Object equals hashCode toString|Object contracts]]"
  - "[[03_Java_Core/Sets TreeMap Comparator|Sets TreeMap Comparator]]"
  - "[[09_System_Design/Payment System Design|Payment System Design]]"
---

# BigDecimal, деньги и precision

## TL;DR

`BigDecimal` представляет arbitrary-precision decimal как unscaled integer + scale. Для денег он избегает binary floating-point representation errors, но требует explicit scale, rounding, currency и equality policy. `equals` учитывает scale, `compareTo` — numerical value. Division может бросить `ArithmeticException`, если decimal expansion бесконечна и rounding не задан.

---

## Representation

Концептуально:

```text
value = unscaledValue × 10^(-scale)
```

`1.00` может иметь unscaled `100`, scale `2`. Numerical value равно `1.0`, но representation отличается.

```java
BigDecimal a = new BigDecimal("1.0");
BigDecimal b = new BigDecimal("1.00");

a.equals(b);          // false
a.compareTo(b) == 0;  // true
```

Equality policy должна быть выбрана доменом.

---

## Почему не `new BigDecimal(double)`

```java
new BigDecimal(0.1)
```

Захватывает точное binary floating-point approximation, а не decimal literal expectation.

Лучше:

```java
new BigDecimal("0.1");
BigDecimal.valueOf(0.1); // использует canonical string conversion double
```

Для money API предпочтительнее принимать decimal string, minor units или BigDecimal с validation, а не double.

---

## Scale и rounding

```java
BigDecimal amount = new BigDecimal("10.005")
        .setScale(2, RoundingMode.HALF_EVEN);
```

Rounding mode — business rule. Нельзя выбирать `HALF_UP` или `HALF_EVEN` «потому что привычно» без требований бухгалтерии/платёжной системы.

Division:

```java
new BigDecimal("1").divide(new BigDecimal("3"));
// ArithmeticException: non-terminating decimal expansion
```

Нужно задать scale/MathContext/rounding:

```java
BigDecimal ratio = one.divide(three, 8, RoundingMode.HALF_EVEN);
```

Где округлять — отдельное решение: per item, per tax line, total, settlement currency. Разный момент rounding даёт разные суммы.

---

## Money value object

```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.Currency;
import java.util.Objects;

public record Money(BigDecimal amount, Currency currency) {
    public Money {
        Objects.requireNonNull(amount);
        Objects.requireNonNull(currency);

        int scale = currency.getDefaultFractionDigits();
        if (scale < 0) {
            throw new IllegalArgumentException("Unsupported currency scale: " + currency);
        }
        amount = amount.setScale(scale, RoundingMode.UNNECESSARY);
    }

    public Money add(Money other) {
        if (!currency.equals(other.currency)) {
            throw new IllegalArgumentException("Currency mismatch");
        }
        return new Money(amount.add(other.amount), currency);
    }
}
```

Это только пример. Реальные currencies могут иметь product-specific fraction rules, crypto tokens, historical scales и payment-provider constraints. `Currency.getDefaultFractionDigits()` не заменяет domain configuration.

---

## Equality policy для Money

Варианты:

1. Canonicalize scale at construction, then record-generated equals is stable.
2. Custom equals через `compareTo == 0`, но тогда hashCode должен быть canonicalized consistently.
3. Store minor units (`long`) + currency, если bounded range и fixed scale.

Нельзя сделать `equals` numerical через compareTo, оставив default BigDecimal hashCode: contract будет нарушен.

Canonicalization:

```java
BigDecimal canonical = amount.stripTrailingZeros();
```

Но `stripTrailingZeros` может дать negative scale (`1000` → scientific-style representation), поэтому policy и serialization нужно тестировать.

---

## BigDecimal как Map key / Set element

Hash structures используют `equals/hashCode`, sorted structures — comparator/natural ordering. Поэтому scales дают разное membership behavior.

Лучше не использовать raw BigDecimal как business key без canonicalization. Создать domain key с explicit invariant.

---

## Minor units

```java
record MoneyMinor(long minorUnits, Currency currency) { }
```

Плюсы:

- быстрые integer operations;
- simple equality/hash;
- no scale ambiguity.

Минусы:

- overflow;
- currency/product scales;
- percentage/intermediate calculations всё равно требуют decimal/ratio;
- conversion boundaries;
- не все assets fit standard minor units.

Выбор зависит от domain, range и external protocols.

---

## Database boundary

- SQL `NUMERIC/DECIMAL` обычно map-ится в BigDecimal.
- Precision/scale должны быть explicit in schema.
- Не использовать floating types для exact money.
- Проверить provider rounding/truncation behavior.
- JSON number может потерять precision у JavaScript clients; иногда amount передают string или minor units.

Migration изменения scale требует data audit и backward compatibility.

---

## Senior answer — 30–60 секунд

> BigDecimal хранит decimal как unscaled integer и scale. Для exact money он подходит лучше double, но требует domain policy. `new BigDecimal(double)` захватывает binary approximation, поэтому использую string/valueOf. `equals` учитывает scale, `compareTo` — numerical value, что влияет на HashSet/TreeSet и keys. Division без rounding может бросить ArithmeticException. В Money object фиксирую currency, allowed scale, rounding moment и equality; либо храню minor units, если range и scale подходят.

---

## Production cases

### Несовпадение settlement totals

Каждая line округлялась до 2 digits, а provider округлял только total. Сумма отличалась на cent. Исправление — согласовать rounding stage и хранить intermediate precision.

### Duplicate keys

Map имела keys `1.0` и `1.00` как разные tiers, а TreeMap считала одним. Исправление — canonical domain key и явные tests.

### JSON precision loss

Large decimal amount прошёл через JS number и изменился. Исправление — string/minor-units protocol и schema.

---

## Практика

- [ ] Показать `new BigDecimal(0.1)` vs string/valueOf.
- [ ] Воспроизвести non-terminating divide.
- [ ] Сравнить HashSet/TreeSet для scales.
- [ ] Реализовать Money с canonical scale.
- [ ] Проверить hash contract при custom numerical equals.
- [ ] Смоделировать line vs total rounding.
- [ ] Спроектировать DB/JSON representation.

---

## Interview questions

1. Как BigDecimal представляет число?
2. Почему constructor from double опасен?
3. Чем `valueOf(double)` отличается?
4. Почему equals и compareTo дают разные результаты?
5. Как это влияет на HashMap/TreeMap?
6. Почему divide может бросить ArithmeticException?
7. Где задавать scale и rounding?
8. Чем HALF_EVEN отличается от HALF_UP practically?
9. Когда округлять: line или total?
10. Как сделать Money immutable value object?
11. Как обеспечить equals/hashCode numerical policy?
12. Какие риски `stripTrailingZeros`?
13. Когда minor units лучше BigDecimal?
14. Где minor units недостаточны?
15. Как выбрать DB precision/scale?
16. Почему JSON number может быть опасен?
17. Можно ли складывать разные currencies?
18. Как model exchange rate?
19. Какие overflow risks у long cents?
20. Как тестировать money arithmetic property-based tests?

---

## Официальные источники

- [BigDecimal — Java SE 25 API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/math/BigDecimal.html)
- [RoundingMode — Java SE 25 API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/math/RoundingMode.html)
- [Currency — Java SE 25 API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Currency.html)

## Критерии закрытия темы

- [ ] Объясняю representation/scale.
- [ ] Не создаю BigDecimal from double без осознания semantics.
- [ ] Проектирую equality/hash policy.
- [ ] Объясняю rounding stage.
- [ ] Отвечаю минимум на 16 из 20 вопросов с score ≥ 4.
