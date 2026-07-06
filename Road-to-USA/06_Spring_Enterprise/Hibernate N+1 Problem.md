---
type: skill
area: Spring
level: senior
status: repeat
current_score: 4
target_score: 5
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - spring
related:
---

---

# Hibernate N+1 Problem — тренажёр Senior-уровня

> Формат: **без готовых решений к вопросам**.

> Цель: понимать N+1 не как “поставь JOIN FETCH”, а как fetch-plan/design problem: lazy/eager, persistence context, SQL shape, to-one vs to-many, pagination, cartesian product, DTO projections, batch fetching, subselect fetching, EntityGraph, OSIV, statistics, SQL logging and production guardrails.

---

## TL;DR

N+1 в Hibernate — это ситуация, когда приложение выполняет один query для списка parent/root entities, а потом по одному дополнительному query для каждого associated entity/collection при lazy/eager secondary fetching. Итого: `1 + N` SQL statements. На маленьких данных это незаметно, на production latency и DB load взрываются. Senior-решение не одно: для to-one часто подходит `join fetch`/EntityGraph; для to-many — осторожно, потому что можно получить cartesian product и проблемы с pagination; для list/read endpoints часто лучше DTO projection; для массовой инициализации lazy associations — batch fetching или subselect; для REST — fetch exactly what response needs inside transaction, не надеяться на OSIV.

---

## Mental model

Представь API endpoint:

```text

GET /orders

```

Код делает:

```java

List<Order> orders = orderRepository.findRecent();

```

Это один SQL:

```sql

select * from orders order by created_at desc limit 50;

```

Потом сериализация JSON обращается к каждому customer:

```java

order.getCustomer().getName()

```

Hibernate видит lazy proxy `customer` и делает отдельный SQL:

```sql

select * from customers where id = ?;

```

Для 50 orders получается:

```text

1 query for orders

+ 50 queries for customers

= 51 queries

```

Это и есть N+1.

Где метафора ломается: иногда N+1 partially masked first-level cache/second-level cache, а иногда “N” меньше количества строк из-за одинаковых foreign keys. Но проблема остаётся архитектурной: endpoint не зафиксировал fetch plan и зависимость SQL count от размера результата.

---

## Базовый пример

### Entity model

```java

@Entity

class Order {

    @Id

    private Long id;



    @ManyToOne(fetch = FetchType.LAZY)

    private Customer customer;



    @OneToMany(mappedBy = "order")

    private List<OrderLine> lines = new ArrayList<>();

}



@Entity

class Customer {

    @Id

    private Long id;



    private String name;

}



@Entity

class OrderLine {

    @Id

    private Long id;



    @ManyToOne(fetch = FetchType.LAZY)

    private Order order;



    private String sku;

    private int quantity;

}

```

### N+1 code

```java

List<Order> orders = entityManager.createQuery(

    "select o " +

    "from Order o " +

    "where o.status = :status " +

    "order by o.createdAt desc",

    Order.class

)

.setParameter("status", Status.PAID)

.setMaxResults(50)

.getResultList();



for (Order order : orders) {

    System.out.println(order.getCustomer().getName());

}

```

Possible SQL shape:

```sql

select o.* from orders o where o.status = ? order by o.created_at desc fetch first 50 rows only;

select c.* from customers c where c.id = ?;

select c.* from customers c where c.id = ?;

select c.* from customers c where c.id = ?;

...

```

Senior-проверка:

```text

SQL count must not grow linearly with number of returned rows for expected response shape.

```

---

## Как Hibernate доходит до N+1

### 1. Persistence Context

Persistence Context / first-level cache tracks managed entities in current `EntityManager`/`Session`.

It provides:

- identity map;

- dirty checking;

- entity lifecycle;

- repeatable reads at application level;

- lazy proxy initialization context.

N+1 interacts with persistence context:

- if same Customer loaded once, subsequent same id may be served from first-level cache;

- if different Customer ids, each triggers select;

- clearing context can expose more selects;

- long context may hide issue in tests.

Senior-нюанс: first-level cache can reduce duplicate queries, but it is not N+1 prevention strategy.

---

### 2. Lazy association

Lazy means association is not loaded until accessed.

```java

@ManyToOne(fetch = FetchType.LAZY)

private Customer customer;

```

Access:

```java

order.getCustomer().getName()

```

can initialize proxy and trigger SQL.

Lazy is good default, but endpoint must intentionally fetch what it needs.

Senior-нюанс: `LAZY` prevents overfetch by default, but shifts responsibility to query-specific fetch plan.

---

### 3. Eager association

Eager means association must be fetched before returning entity.

Problem:

```java

@ManyToOne(fetch = FetchType.EAGER)

private Customer customer;

```

In JPQL entity queries, if the eager association is not join fetched, Hibernate may issue secondary selects to satisfy eagerness.

Senior-нюанс: `EAGER` can itself cause N+1. It is not a cure.

---

### 4. To-one vs to-many

To-one associations:

- `@ManyToOne`;

- `@OneToOne`.

Usually easier to join fetch safely:

```java

select o

from Order o

join fetch o.customer

```

To-many associations:

- `@OneToMany`;

- `@ManyToMany`;

- `@ElementCollection`.

Riskier:

- row multiplication;

- duplicate root rows;

- cartesian product if multiple collections;

- memory blowup;

- pagination problems.

Senior-правило: `join fetch` many to-one freely when needed; `join fetch` to-many carefully and usually at most one collection.

---

## Detection

### 1. SQL logging

For local/dev:

```properties

spring.jpa.show-sql=false

logging.level.org.hibernate.SQL=DEBUG

logging.level.org.hibernate.orm.jdbc.bind=TRACE

```

or datasource proxy/P6Spy.

Better production-style:

- datasource-proxy;

- p6spy;

- Micrometer metrics;

- per-request query count;

- integration tests asserting query count;

- Hibernate statistics in test/stage.

Senior-нюанс: raw SQL logs can be noisy. Query count per endpoint is often more actionable.

---

### 2. Hibernate statistics

Enable:

```properties

hibernate.generate_statistics=true

```

Access:

```java

Statistics stats = entityManagerFactory

    .unwrap(SessionFactory.class)

    .getStatistics();



long statements = stats.getPrepareStatementCount();

long entityLoads = stats.getEntityLoadCount();

long entityFetches = stats.getEntityFetchCount();

long collectionFetches = stats.getCollectionFetchCount();

long queryExecutions = stats.getQueryExecutionCount();

```

Use in tests:

```java

stats.clear();



service.getOrders();



assertThat(stats.getPrepareStatementCount()).isLessThanOrEqualTo(3);

```

Senior-нюанс: statistics add overhead, so keep always-on only if measured/acceptable; otherwise use in tests/stage or targeted diagnostics.

---

### 3. Query count tests

Useful pattern:

```java

@Test

void ordersEndpointDoesNotHaveNPlusOne() {

    sqlCounter.reset();



    mockMvc.perform(get("/orders"));



    assertThat(sqlCounter.count()).isLessThanOrEqualTo(3);

}

```

Tools:

- datasource-proxy;

- p6spy;

- Hypersistence Utils;

- custom datasource wrapper;

- Hibernate statistics.

Senior-нюанс: performance regression tests should use production-like data cardinality, not 2 rows.

---

### 4. Production symptoms

N+1 often appears as:

- p95/p99 latency grows with page size;

- DB CPU rises;

- connection pool pending grows;

- many short identical selects;

- repeated select by id;

- endpoint fine in dev but slow with 500 rows;

- JSON serialization triggers SQL;

- slow logs show same statement thousands of times;

- APM shows many DB spans under one request.

Senior-нюанс: N+1 is multiplicative. It may not show in averages until traffic/data grows.

---

## Main solutions

### 1. `JOIN FETCH`

Use when response needs association immediately.

To-one example:

```java

List<Order> orders = entityManager.createQuery(

    "select o " +

    "from Order o " +

    "join fetch o.customer " +

    "where o.status = :status " +

    "order by o.createdAt desc",

    Order.class

)

.setParameter("status", Status.PAID)

.getResultList();

```

To-many example:

```java

List<Order> orders = entityManager.createQuery(

    "select distinct o " +

    "from Order o " +

    "left join fetch o.lines " +

    "where o.id in :ids",

    Order.class

)

.setParameter("ids", ids)

.getResultList();

```

Pros:

- explicit fetch plan;

- often one SQL;

- good for to-one and bounded to-many.

Cons:

- row multiplication;

- pagination trap with to-many;

- cartesian products with multiple collections;

- memory overhead;

- may fetch too much.

Senior-нюанс: `join fetch` is a scalpel, not a global fix.

---

### 2. EntityGraph

Static:

```java

@NamedEntityGraph(

    name = "Order.withCustomer",

    attributeNodes = @NamedAttributeNode("customer")

)

@Entity

class Order { ... }

```

Use:

```java

EntityGraph<?> graph = entityManager.getEntityGraph("Order.withCustomer");



List<Order> orders = entityManager.createQuery(

    "select o " +

    "from Order o " +

    "where o.status = :status",

    Order.class

)

.setParameter("status", Status.PAID)

.setHint("jakarta.persistence.fetchgraph", graph)

.getResultList();

```

Spring Data style:

```java

@EntityGraph(attributePaths = {"customer"})

List<Order> findByStatus(Status status);

```

Pros:

- reusable fetch plan;

- avoids embedding join fetch in every query;

- good for use-case-specific entity loading.

Cons:

- still can produce joins/secondary selects depending graph/provider;

- to-many has same row multiplication risks;

- can become hidden magic if overused.

Senior-нюанс: EntityGraph is fetch-plan control, not automatic performance guarantee.

---

### 3. DTO projection

For read endpoints:

```java

record OrderListItemDto(

    Long orderId,

    String customerName,

    BigDecimal total

) {}

```

Query:

```java

List<OrderListItemDto> rows = entityManager.createQuery(

    "select new com.example.OrderListItemDto(" +

    "  o.id, " +

    "  c.name, " +

    "  o.total" +

    ") " +

    "from Order o " +

    "join o.customer c " +

    "where o.status = :status " +

    "order by o.createdAt desc",

    OrderListItemDto.class

)

.setParameter("status", Status.PAID)

.setMaxResults(50)

.getResultList();

```

Pros:

- fetch only required columns;

- avoids entity graph explosion;

- good for list pages/reports/API responses;

- easy pagination;

- stable SQL shape.

Cons:

- not managed entities;

- update workflows need entities;

- duplicate mapping code;

- must handle nested structures carefully.

Senior-нюанс: for REST read models, DTO projection is often the cleanest N+1 fix.

---

### 4. Batch fetching

Mapping:

```java

@OneToMany(mappedBy = "order")

@BatchSize(size = 50)

private List<OrderLine> lines;

```

Global:

```properties

hibernate.default_batch_fetch_size=50

```

Effect:

Instead of:

```text

select lines where order_id = 1

select lines where order_id = 2

...

```

Hibernate can do:

```sql

select *

from order_lines

where order_id in (?, ?, ?, ..., ?)

```

Pros:

- reduces N+1 to 1 + batches;

- good for lazy associations accessed across many parents;

- less row explosion than fetch join.

Cons:

- still multiple queries;

- batch size tuning needed;

- may fetch associations accidentally when iterating;

- less explicit than query fetch plan.

Senior-нюанс: batch fetching is mitigation, not always replacement for DTO/join fetch.

---

### 5. Subselect fetching

Mapping:

```java

@OneToMany(mappedBy = "order")

@Fetch(FetchMode.SUBSELECT)

private List<OrderLine> lines;

```

Concept:

When one lazy collection is initialized, Hibernate loads same collection role for all owners currently associated with persistence context using a single secondary select based on previous owner query.

Pros:

- useful for loading collections of all parents from one query;

- avoids N+1;

- can be good for screens showing parent list + one collection.

Cons:

- depends on persistence context contents;

- can fetch more than expected;

- not great for huge parent sets;

- less explicit.

Senior-нюанс: Subselect is powerful, but persistence-context dependent. Use deliberately.

---

### 6. Two-step pagination

Problem:

```java

select o

from Order o

left join fetch o.lines

order by o.createdAt desc

```

with pagination can force in-memory pagination / poor SQL shape.

Safer pattern:

Step 1 — page ids:

```java

List<Long> ids = entityManager.createQuery(

    "select o.id " +

    "from Order o " +

    "where o.status = :status " +

    "order by o.createdAt desc",

    Long.class

)

.setParameter("status", Status.PAID)

.setFirstResult(page * size)

.setMaxResults(size)

.getResultList();

```

Step 2 — fetch graph by ids:

```java

List<Order> orders = entityManager.createQuery(

    "select distinct o " +

    "from Order o " +

    "left join fetch o.customer " +

    "left join fetch o.lines " +

    "where o.id in :ids",

    Order.class

)

.setParameter("ids", ids)

.getResultList();

```

Then preserve original ordering in memory if needed.

Senior-нюанс: pageable to-many fetch is one of the biggest Hibernate performance traps.

---

### 7. Secondary query aggregation

For list endpoint:

1. Load page of orders.

2. Load customers in one query by ids.

3. Load line counts/totals in grouped query.

4. Assemble DTOs.

Example:

```sql

select order_id, count(*), sum(amount)

from order_lines

where order_id in (...)

group by order_id;

```

Pros:

- precise SQL;

- avoids huge cartesian product;

- excellent for dashboards/list pages.

Cons:

- more manual mapping;

- less ORM magic.

Senior-нюанс: Senior is not afraid to use SQL-shaped read models.

---

### 8. Second-level cache

Second-level cache can reduce repeated DB hits for cached entities/collections.

But:

- not primary N+1 fix;

- can hide N+1 in warm cache and fail under cold cache;

- invalidation/consistency complexity;

- query cache has its own pitfalls;

- does not fix SQL shape.

Senior-нюанс: cache can reduce cost, but it does not make a bad fetch plan correct.

---

## What not to do

### 1. Do not set everything EAGER

Bad:

```java

@ManyToOne(fetch = FetchType.EAGER)

private Customer customer;

```

Why bad:

- overfetch;

- secondary selects in JPQL if not join fetched;

- cannot easily make eager association lazy per query;

- leads to hidden N+1;

- huge object graphs.

Senior rule:

```text

Default associations LAZY, fetch per use case.

```

---

### 2. Do not use OSIV as N+1 fix

Open Session In View keeps persistence context open during web rendering/serialization.

It may prevent `LazyInitializationException`, but:

- lazy SQL can happen during JSON serialization;

- transaction boundary becomes unclear;

- DB work leaks into view layer;

- N+1 hidden until production;

- connection/resource lifecycle can become risky.

Senior-нюанс: OSIV can hide missing fetch plan. Endpoint should fetch required data in service layer.

---

### 3. Do not rely on JSON serialization to load associations

Bad:

```java

return orderRepository.findAll();

```

Then Jackson calls getters and triggers lazy loads.

Why bad:

- uncontrolled SQL;

- recursion risk;

- N+1;

- LazyInitializationException;

- leaks entity model into API;

- security/overexposure.

Senior rule:

```text

Return DTOs, not entities, for external API.

```

---

### 4. Do not join fetch many collections in parallel

Bad:

```java

select o

from Order o

left join fetch o.lines

left join fetch o.payments

left join fetch o.shipments

```

Risk:

```text

orders × lines × payments × shipments

```

This creates cartesian product, duplicate rows, huge memory and slow DB.

Senior-нюанс: fetch multiple to-one is usually safe; fetch multiple to-many in parallel is usually bad.

---

### 5. Do not paginate fetch join to-many blindly

Bad:

```java

query.setFirstResult(0);

query.setMaxResults(50);

```

with collection fetch join.

Risk:

- limit applied in memory;

- huge result set fetched from DB;

- warning/logs;

- poor performance.

Senior fix:

- two-step ids;

- DTO projection;

- window functions/native query;

- secondary select by ids.

---

## Production case

Сценарий для самостоятельного разбора:

> Endpoint `GET /api/orders?page=0&size=50` стал медленным: p99 вырос до 4 секунд, DB CPU 85%, Hikari pending connections растёт. APM показывает один request выполняет 251 SQL statements. Код возвращает `List<Order>` entities, Jackson сериализует `customer`, `lines`, `product`. `Order.customer` EAGER, `Order.lines` LAZY, `Line.product` LAZY. В dev было 3 заказа, поэтому проблему не заметили.

Разбери сам:

1. Где возникает первый N+1?

2. Где возникает второй nested N+1?

3. Почему EAGER customer не спас?

4. Почему Jackson усугубляет проблему?

5. Почему OSIV скрывает архитектурную ошибку?

6. Какие SQL statements ожидаешь увидеть?

7. Что покажет Hibernate statistics?

8. Какой fix для list endpoint: DTO projection или entity graph?

9. Почему join fetch lines + pagination опасен?

10. Как сделать two-step pagination?

11. Где нужны query count tests?

12. Какие метрики/alerts добавить?

Ожидаемый Senior-вывод: endpoint должен иметь явный read model/fetch plan. Возврат entities наружу + lazy serialization = uncontrolled SQL.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **N+1 — это fetch-plan bug**

   Не просто “Hibernate медленный”.

2. **EAGER часто ухудшает проблему**

   JPQL query без join fetch eager associations может породить secondary selects.

3. **`JOIN FETCH` не универсален**

   To-one — часто хорошо; to-many — pagination/cartesian product risks.

4. **DTO projection — нормальное Senior-решение**

   Особенно для REST read/list/report endpoints.

5. **Batch fetching и subselect — разные инструменты**

   Batch = IN groups; Subselect = collections for owners in current persistence context.

6. **OSIV может маскировать N+1**

   Lazy loads уходят в serialization layer.

7. **Second-level cache не чинит SQL shape**

   Warm cache может скрыть проблему; cold cache вернёт N+1.

8. **Тесты должны проверять query count**

   Performance regression должен падать на CI.

---

## Типичные ошибки и антипаттерны

### 1. `fetch = EAGER` как “фикс”

```java

@ManyToOne(fetch = FetchType.EAGER)

private Customer customer;

```

Почему плохо:

- eager always loads even when not needed;

- query-specific fetch plan weaker;

- secondary selects possible;

- N+1 remains.

---

### 2. Entity as API response

```java

@GetMapping("/orders")

List<Order> orders() {

    return orderRepository.findAll();

}

```

Почему плохо:

- lazy getters during serialization;

- recursive graph;

- N+1;

- sensitive fields exposure;

- no stable API contract.

---

### 3. One big fetch join for everything

```java

left join fetch o.lines

left join fetch o.payments

left join fetch o.shipments

```

Почему плохо:

- cartesian product;

- duplicate materialization;

- huge memory;

- DB/network overload.

---

### 4. Fetch join collection with pagination

```java

select o from Order o left join fetch o.lines

```

+ `setMaxResults(50)`

Почему плохо:

- DB returns all matching rows;

- Hibernate may apply pagination in memory;

- p99 death spiral.

---

### 5. Query count test with tiny data

Bad:

```text

1 order, 1 line

```

N+1 invisible.

Better:

```text

50 orders, 3 lines each, 30 customers, 100 products

```

---

### 6. Cache as first fix

Почему плохо:

- hides issue in warm cache;

- cold start painful;

- invalidation complexity;

- DB still hit under misses.

---

### 7. No SQL observability

Почему плохо:

- N+1 invisible;

- no query count;

- no repeated-statement detection;

- DB becomes bottleneck without app evidence.

---

### 8. LazyInitializationException “fix” through OSIV

Почему плохо:

- moves DB access into web layer;

- hides missing fetch plan;

- makes transaction boundary fuzzy.

---

## Практика руками

### Задача 1 — reproduce simple N+1

Создай `Order -> Customer`.

Запроси 50 orders, потом в loop вызови `getCustomer().getName()`.

Результат:

- SQL count = 1 + unique customers;

- зафиксировать statistics;

- написать query count test.

---

### Задача 2 — fix to-one with join fetch

Исправь через:

```java

select o from Order o join fetch o.customer

```

Результат:

- SQL count;

- compare with previous;

- explain when safe.

---

### Задача 3 — EAGER trap

Поставь `@ManyToOne(fetch = FetchType.EAGER)`.

Выполни JPQL:

```java

select o from Order o

```

Результат:

- secondary selects;

- explain why EAGER not fix.

---

### Задача 4 — one-to-many N+1

`Order -> lines`.

Запроси orders, затем `order.getLines().size()`.

Результат:

- N+1 collections;

- SQL count;

- heap/memory observation.

---

### Задача 5 — batch fetching

Добавь:

```java

@BatchSize(size = 20)

```

or:

```properties

hibernate.default_batch_fetch_size=20

```

Результат:

- SQL count drops from 51 to around 1 + ceil(50/20);

- inspect `IN (...)`;

- discuss batch size.

---

### Задача 6 — subselect fetching

Добавь:

```java

@Fetch(FetchMode.SUBSELECT)

```

for collection.

Результат:

- one secondary select for collections;

- explain persistence context dependency.

---

### Задача 7 — DTO projection

Сделай DTO для list endpoint.

Результат:

- one query;

- selected columns only;

- no lazy serialization;

- compare memory/SQL.

---

### Задача 8 — fetch join pagination trap

Сделай collection fetch join + `setMaxResults`.

Результат:

- inspect SQL;

- check warnings;

- explain in-memory pagination risk.

---

### Задача 9 — two-step pagination

Implement:

1. page ids;

2. fetch by ids with associations;

3. preserve order.

Результат:

- bounded SQL;

- stable page size;

- no in-memory huge pagination.

---

### Задача 10 — multiple collections cartesian product

Create:

```text

Order lines: 5

Order payments: 3

Order shipments: 2

```

Fetch all three collections.

Результат:

- row count multiplication;

- memory impact;

- explain why not parallel to-many fetch.

---

### Задача 11 — statistics test

Enable:

```properties

hibernate.generate_statistics=true

```

Assert:

```java

getPrepareStatementCount()

getEntityFetchCount()

getCollectionFetchCount()

```

Результат:

- CI regression test pattern.

---

### Задача 12 — endpoint incident report

Возьми synthetic endpoint и оформи:

- symptom;

- SQL count;

- repeated statements;

- root access path;

- fix chosen;

- why not other fixes;

- guardrail test.

---

## Interview questions

1. Что такое Hibernate N+1?

2. Почему называется N+1?

3. Где возникает N+1: lazy или eager?

4. Почему `EAGER` не является фикс?

5. Почему `LAZY` тоже может привести к N+1?

6. Что такое persistence context?

7. Как first-level cache влияет на N+1?

8. Что такое proxy initialization?

9. Что такое collection initialization?

10. Как Jackson может вызвать N+1?

11. Почему OSIV маскирует N+1?

12. Как обнаружить N+1 локально?

13. Как обнаружить N+1 в production?

14. Что такое Hibernate statistics?

15. Какие counters useful for N+1?

16. Что такое `getPrepareStatementCount`?

17. Что такое `getEntityFetchCount`?

18. Что такое `getCollectionFetchCount`?

19. Что такое `JOIN FETCH`?

20. Когда join fetch безопасен?

21. Почему to-one join fetch обычно безопаснее?

22. Почему to-many join fetch рискован?

23. Что такое cartesian product при fetch join?

24. Почему multiple collection fetch joins bad?

25. Что такое `distinct` в entity fetch join?

26. Почему Hibernate 6+ может de-duplicate root results in memory?

27. Почему pagination + collection fetch join dangerous?

28. Что такое two-step pagination?

29. Что такое EntityGraph?

30. Чем fetch graph отличается от load graph?

31. Когда EntityGraph лучше join fetch?

32. Что такое DTO projection?

33. Когда DTO лучше entity fetch?

34. Что такое `@BatchSize`?

35. Что такое `hibernate.default_batch_fetch_size`?

36. Как batch fetching уменьшает N+1?

37. Что такое `FetchMode.SUBSELECT`?

38. Когда subselect fetching useful?

39. Чем batch fetch отличается от subselect fetch?

40. Что такое second-level cache?

41. Почему L2 cache не primary N+1 fix?

42. Что такое query cache и почему он не решает fetch plan?

43. Как тестировать query count?

44. Почему тест с 2 rows плох?

45. Какие данные нужны для N+1 test?

46. Какой fix выбрать для REST list endpoint?

47. Какой fix выбрать для command/update use case?

48. Какой fix выбрать для report?

49. Какой fix выбрать для nested read model?

50. Как избежать LazyInitializationException правильно?

51. Почему entities не стоит отдавать наружу?

52. Как N+1 влияет на DB connection pool?

53. Как N+1 влияет на p99?

54. Как N+1 связан с transaction boundary?

55. Как объяснить N+1 без Hibernate jargon?

---

## Follow-up вопросы с подвохом

1. Если включить `fetch = EAGER`, N+1 исчезнет?

2. Если SQL count стал 1, fix всегда хороший?

3. Если join fetch сделал один query, может ли performance стать хуже?

4. Если использовать `distinct`, уйдёт ли cartesian product?

5. Если customers повторяются, будет ли N всегда equal row count?

6. Если L2 cache warm, существует ли N+1?

7. Если тест прошёл на 3 rows, значит ли endpoint безопасен?

8. Если OSIV выключить, исчезнет ли N+1?

9. Если OSIV включить, исчезнет ли LazyInitializationException?

10. Если LazyInitializationException исчезла, значит ли fetch plan правильный?

11. Если batch size 1000, это всегда лучше?

12. Если EntityGraph есть, значит ли SQL всегда optimal?

13. Если DTO projection не managed, почему это часто плюс?

14. Почему pagination with collection fetch join can load all rows?

15. Почему multiple to-one fetch joins usually OK?

16. Почему multiple to-many fetch joins usually dangerous?

17. Почему `@BatchSize` может still be worse than DTO projection?

18. Почему query count should be per endpoint/use case?

19. Почему N+1 может появиться после добавления field в JSON?

20. Почему N+1 часто проявляется только в production data cardinality?

---

## Шпаргалка на 30 секунд

- N+1 = 1 root query + N secondary queries.

- Root cause = missing/incorrect fetch plan for use case.

- Default associations LAZY; fetch explicitly per query/use case.

- EAGER is almost always bad and can cause secondary-select N+1.

- To-one: join fetch / EntityGraph often good.

- To-many: beware row multiplication, pagination, multiple collections.

- List/read API: DTO projection often best.

- Batch fetching reduces N+1 to batched IN queries.

- Subselect fetching loads collections for owners in persistence context.

- OSIV hides missing fetch plan and can trigger SQL during serialization.

- L2 cache can mask N+1, not fix SQL shape.

- Guardrail: query count tests + Hibernate statistics + SQL/APM observability.

---

## Что почитать дальше

1. [Hibernate ORM 7.1 User Guide — Fetching basics](https://docs.hibernate.org/orm/7.1/userguide/html_single/#fetching)

   Fetching splits into “when” and “how”: eager/immediate vs lazy/delayed, and static/dynamic fetch strategies.

2. [Hibernate ORM 7.1 User Guide — `join fetch`](https://docs.hibernate.org/orm/7.1/userguide/html_single/#hql-explicit-fetch-join)

   Official HQL guidance: `join fetch` is central for acceptable HQL performance, but multiple to-many fetches can create cartesian products and pagination/limits should usually avoid fetch joins.

3. [Hibernate ORM 7.1 User Guide — Batch fetching](https://docs.hibernate.org/orm/7.1/userguide/html_single/#fetching-batch)

   `@BatchSize` and default batch fetch size reduce N+1 by loading multiple proxies/collections with batched secondary selects.

4. [Hibernate ORM 7.1 User Guide — EntityGraphs](https://docs.hibernate.org/orm/7.1/userguide/html_single/#fetching-strategies-dynamic-fetching-entity-graph)

   Fetch graph vs load graph and per-query dynamic fetch plan control.

5. [Hibernate ORM 7.1 User Guide — Statistics](https://docs.hibernate.org/orm/7.1/userguide/html_single/#statistics)

   `hibernate.generate_statistics`, `SessionFactory.getStatistics()`, query/entity/collection/JDBC counters.

6. Hibernate Fetching Strategies

7. JPA EntityGraph

8. DTO Projections

9. Hibernate Pagination

10. Hibernate Statistics

11. SQL Query Plan Analysis

---

## Недостающие смежные темы

- Hibernate Fetching Strategies

- JPA EntityGraph

- DTO Projections

- Hibernate Pagination

- Hibernate Statistics

- SQL Query Plan Analysis

- Spring Data JPA

- Open Session In View

- LazyInitializationException

- Second Level Cache

- HikariCP Diagnostics

- Database Indexing

- Transaction Boundaries

- REST DTO Design

- MultipleBagFetchException

- Hibernate Batch Fetching

---

## Критерии закрытия темы

- [ ] Могу объяснить N+1 за 60 секунд.

- [ ] Могу показать lazy N+1 на коде.

- [ ] Могу объяснить EAGER trap.

- [ ] Могу выбрать fix для to-one.

- [ ] Могу выбрать fix для to-many.

- [ ] Могу объяснить join fetch limitations.

- [ ] Могу объяснить pagination trap.

- [ ] Могу реализовать two-step pagination.

- [ ] Могу объяснить DTO projection.

- [ ] Могу объяснить batch fetching.

- [ ] Могу объяснить subselect fetching.

- [ ] Могу включить Hibernate statistics.

- [ ] Могу написать query count regression test.

- [ ] Могу выполнить hands-on задачи 1, 3, 5, 7, 8, 9, 11, 12.

- [ ] Могу ответить на 40+ вопросов выше без подглядывания.

---

## Самооценка

| Критерий | 0 | 1 | 2 | 3 | 4 | 5 |

|---|---:|---:|---:|---:|---:|---:|

| N+1 mental model | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Fetch plan design | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Join fetch / EntityGraph | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| DTO / pagination | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Batch/subselect | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Diagnostics/tests | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Готов к Senior follow-up | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

---

## Связанные темы

- Hibernate Fetching Strategies

- JPA EntityGraph

- DTO Projections

- Hibernate Pagination

- Hibernate Statistics

- SQL Query Plan Analysis

- Spring Data JPA

- Open Session In View

- LazyInitializationException

- Second Level Cache

- HikariCP Diagnostics

- Database Indexing

- Transaction Boundaries

- REST DTO Design

- MultipleBagFetchException

- Hibernate Batch Fetching
