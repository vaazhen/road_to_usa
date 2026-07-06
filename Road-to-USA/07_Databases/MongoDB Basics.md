---
type: skill
area: Databases
level: senior
status: weak
current_score: 1
target_score: 3
priority: P1
review: 2026-07-03
tags:
  - senior
  - java-backend
  - databases
related:
---

---

# MongoDB Basics

## TL;DR

MongoDB — document database, где главная единица проектирования не таблица, а документ BSON, обычно собранный под конкретный access pattern: как приложение читает и пишет данные.

Senior-понимание: MongoDB не «SQL без схемы», а база, где schema живёт в коде, индексах, миграциях и контрактах API; если модель документа не совпадает с запросами, начинаются collection scans, огромные документы, тяжёлые aggregation pipeline, проблемы с шардированием и неожиданная цена транзакций.

Версия в этой заметке: MongoDB 7/8.x, Java Driver 5.x, Spring Data MongoDB 4.x/5.x. Для старых версий часть поведения отличается, особенно вокруг транзакций, time-series, vector search, Queryable Encryption и server limits.

---

## Mental model

Представь не базу с таблицами, а склад готовых посылок.

В PostgreSQL ты часто хранишь детали отдельно: коробка, наклейка, адрес, товары, история доставки — всё лежит на разных полках, а перед выдачей заказа сборщик делает join и собирает посылку.

В MongoDB ты стараешься хранить посылку так, как её чаще всего забирают: заказ вместе с позициями, адресом доставки, текущим статусом и небольшой историей. Тогда чтение заказа — это один поход к одной коробке, а не сборка из десяти полок.

Где метафора ломается так же, как реальный MongoDB:

> [!warning] Где обычно ошибаются

> - Если в коробку складывать бесконечную историю событий, она станет неподъёмной — это unbounded array и рост документа.

> - Если один и тот же адрес копируется в тысячи заказов, изменение адреса не обновит магически все копии — denormalization требует явной стратегии консистентности.

> - Если искать посылки по полю, на которое нет индекса, кладовщик обойдёт весь склад — collection scan.

> - Если складывать коробки по случайному признаку, шардирование будет разбрасывать связанные данные куда попало — плохой shard key.

> - Если пытаться использовать склад как банковский журнал с частыми cross-document транзакциями, ты платишь за координацию, которую документная модель должна была минимизировать.

---

## Как это работает внутри

### Базовая модель

MongoDB хранит данные в databases, collections и documents. Документ — это BSON-структура, похожая на JSON, но с типами вроде `ObjectId`, `Date`, binary, decimal и вложенными объектами.

| Термин            | Аналог в SQL                | Что важно на Senior                                                             |
| ----------------- | --------------------------- | ------------------------------------------------------------------------------- |
| Database          | Database/schema             | Логическая группировка collections                                              |
| Collection        | Table                       | Нет жёсткой схемы на уровне таблицы, но есть индексные и validation-ограничения |
| Document          | Row + nested graph          | Единица atomic write и основная единица моделирования                           |
| Field             | Column                      | Тип может отличаться между документами, если это не контролировать              |
| `_id`             | Primary key                 | Есть всегда, индексируется автоматически                                        |
| Embedded document | JSON object / owned entity  | Хорош для данных, которые читаются вместе                                       |
| Reference         | Foreign key без enforced FK | Консистентность обеспечивает приложение                                         |
| Index             | Index                       | Критичен: без индекса запрос становится scan коллекции                          |

> [!note] Главное отличие от SQL

> В SQL нормализация часто начинается от сущностей. В MongoDB нормальная модель начинается от запросов: какие экраны, API, jobs и reports читают данные, с какими фильтрами, сортировками и частотой обновления.

---

### Read/write flow

```mermaid

flowchart TD

  A[Java service / API request] --> B[MongoDB Java Driver or Spring Data MongoDB]

  B --> C[Connection pool]

  C --> D[mongod or mongos]

  D --> E[Query planner]

  E --> F{Usable index?}

  F -->|Yes| G[IXSCAN / FETCH]

  F -->|No| H[COLLSCAN]

  G --> I[Documents / aggregation result]

  H --> I

  I --> J[BSON decode to Document / POJO]

  J --> K[Application response]

```

Driver сериализует Java-объекты в BSON, отправляет команду на `mongod` или `mongos`, сервер выбирает план запроса, читает индекс/документы, возвращает BSON, driver декодирует результат обратно в `Document` или POJO.

Сама коллекция не заставляет документы иметь одинаковую структуру. Поэтому ответственность за schema quality делится между:

- application model;

- validation rules;

- indexes;

- migrations;

- tests;

- observability;

- code review по data model.

---

### Embed vs reference

В MongoDB главный design decision — встраивать данные внутрь документа или хранить ссылку на другой документ.

| Решение            | Когда подходит                                | Когда ломается                             | Senior-нюанс                                  |
| ------------------ | --------------------------------------------- | ------------------------------------------ | --------------------------------------------- |
| Embed              | Данные читаются вместе и обновляются вместе   | Массив растёт без границ                   | Хорошо использует single-document atomicity   |
| Reference          | Данные большие, общие или меняются независимо | Нужны дополнительные запросы или `$lookup` | Нет FK как в RDBMS, consistency на приложении |
| Duplicate snapshot | Нужен исторический снимок                     | Надо синхронизировать изменения            | Нормально для заказов, чеков, audit           |
| Hybrid             | Hot fields embedded, cold details referenced  | Сложнее поддерживать                       | Частый production-компромисс                  |

Пример хорошего embedding для заказа:

```json

{

  "_id": "order-1001",

  "customerId": "customer-42",

  "status": "PAID",

  "shippingAddress": {

    "city": "Kazan",

    "street": "Baumana 1"

  },

  "items": [

    { "sku": "phone-1", "qty": 1, "price": 90000 },

    { "sku": "case-1", "qty": 2, "price": 1500 }

  ],

  "createdAt": "2026-07-03T10:15:00Z"

}

```

Это хорошо, если API часто показывает заказ целиком. Это плохо, если `items` превращается в бесконечную ленту событий.

---

### Atomicity и транзакции

MongoDB гарантирует atomicity на уровне одного документа. Если обновление меняет несколько полей одного документа, другие клиенты не увидят «половину» этого обновления.

Multi-document transactions есть, включая сценарии с несколькими collections/databases/shards, но они дороже single-document writes и не должны заменять нормальное моделирование документа.

| Сценарий                               | Обычно лучше                    | Почему                                            |
| -------------------------------------- | ------------------------------- | ------------------------------------------------- |
| Обновить статус заказа и paidAt        | Один document update            | Atomicity уже есть                                |
| Добавить item в bounded order.items    | `$push`/update одного документа | Нет cross-document transaction                    |
| Перевести деньги между кошельками      | Transaction или ledger model    | Нужна строгая согласованность                     |
| Записать order и event для Kafka       | Outbox/event collection + retry | Transaction возможна, но надо думать про delivery |
| Обновить профиль и 1000 snapshot-копий | Async propagation               | Синхронная транзакция будет дорогой               |

> [!danger] Senior-ловушка

> Фраза «MongoDB поддерживает транзакции, значит можно моделировать как SQL» — плохой ответ. Транзакции есть, но документная модель ценна именно тем, что многие операции укладываются в один документ.

---

### Indexes

Индекс в MongoDB — структура, которая позволяет найти документы без полного прохода по коллекции. Без индекса фильтр по большому набору данных почти всегда превращается в `COLLSCAN`.

| Тип индекса   | Для чего                                | Пример                                              |
| ------------- | --------------------------------------- | --------------------------------------------------- |
| Single field  | Фильтр/сортировка по одному полю        | `{ email: 1 }`                                      |
| Compound      | Фильтр + сортировка по нескольким полям | `{ tenantId: 1, status: 1, createdAt: -1 }`         |
| Multikey      | Поля-массивы                            | `{ tags: 1 }`                                       |
| Unique        | Уникальность                            | `{ tenantId: 1, email: 1 }`                         |
| Partial       | Индекс только части документов          | `{ status: 1 }` with filter `{ deleted: false }`    |
| TTL           | Автоудаление по времени                 | `{ expiresAt: 1 }`                                  |
| Text / Search | Поиск по тексту                         | Лучше думать про Atlas Search для серьёзного поиска |
| Hashed        | Распределение по hash                   | Часто рядом с sharding                              |

Compound index чаще проектируют под equality → sort → range:

```javascript

// Query

{ tenantId: "t1", status: "PAID", createdAt: { $gte: ISODate("2026-01-01") } }

// Sort

{ createdAt: -1 }

// Index

{ tenantId: 1, status: 1, createdAt: -1 }

```

> [!tip] Практическое правило

> Не создавай индекс «на всякий случай». Каждый индекс ускоряет часть чтений, но замедляет записи, занимает память/диск и усложняет planner choice.

---

### Query planner и explain

Для MongoDB `explain()` — аналог расследования: какой план выбран, был ли `IXSCAN` или `COLLSCAN`, сколько документов просмотрено, сколько вернулось, насколько селективен индекс.

| Признак           | Хорошо                  | Плохо                                  |
| ----------------- | ----------------------- | -------------------------------------- |
| Stage             | `IXSCAN` + `FETCH`      | `COLLSCAN` на большой коллекции        |
| examined/returned | Близкие числа           | Просмотрели 1 000 000, вернули 20      |
| Sort              | Covered by index        | Blocking sort в памяти/на диске        |
| Projection        | Covered query возможен  | Тянем огромные документы целиком       |
| Plan stability    | Один предсказуемый план | Частые replanning/plan cache surprises |

Запрос с limit не всегда спасает. Если фильтр/сортировка не поддержаны индексом, сервер всё равно может пройти большой объём данных, чтобы найти правильные результаты.

---

### Aggregation pipeline

Aggregation pipeline — последовательность stages, где каждый stage принимает поток документов, фильтрует/трансформирует/группирует и передаёт дальше.

```mermaid

flowchart LR

  A[orders collection] --> B[$match tenant/status/date]

  B --> C[$project needed fields]

  C --> D[$group by day]

  D --> E[$sort by day]

  E --> F[result]

```

| Stage             | Роль                    | Senior-нюанс                                          |
| ----------------- | ----------------------- | ----------------------------------------------------- |
| `$match`          | Фильтрация              | Ставить как можно раньше, чтобы использовать индекс   |
| `$project`        | Оставить/вычислить поля | Снижает payload, но не лечит плохой индекс            |
| `$group`          | Агрегация               | Может быть дорогим по памяти                          |
| `$sort`           | Сортировка              | Должна опираться на индекс или может стать bottleneck |
| `$lookup`         | Join-like операция      | Удобно, но может скрыть плохую модель                 |
| `$unwind`         | Развернуть массив       | Может резко увеличить число документов в pipeline     |
| `$merge` / `$out` | Записать результат      | Это уже side effect, не просто read query             |

MapReduce в современных MongoDB-сценариях обычно заменяют aggregation pipeline.

---

### Read concern, write concern, consistency

В MongoDB consistency настраивается. Senior должен понимать, что «записалось» и «прочиталось» зависят от concerns.

| Понятие            | Что контролирует                 | Типичный смысл                           |
| ------------------ | -------------------------------- | ---------------------------------------- |
| Write concern      | Когда write считается успешным   | `w: 1`, `majority`, journal              |
| Read concern       | Какую версию данных можно читать | `local`, `majority`, `snapshot`          |
| Read preference    | Откуда читать                    | primary, secondary, nearest              |
| Causal consistency | Session-гарантии порядка         | Read-your-writes при корректных concerns |

> [!warning] Production-ошибка

> Читать с secondary ради latency можно, но надо понимать staleness. Если пользователь записал данные и сразу читает из secondary, он может не увидеть собственную запись.

---

### Replication и sharding

Replica set — это high availability: primary принимает writes, secondaries реплицируют oplog и могут стать новым primary при failover.

Sharding — это горизонтальное распределение данных по shards через shard key. Оно нужно для больших data sets и high throughput, но ошибочный shard key сложно исправлять и дорого поддерживать.

| Механизм        | Зачем                      | Что спрашивают на Senior                        |
| --------------- | -------------------------- | ----------------------------------------------- |
| Replica set     | HA и failover              | write concern, elections, lag, read preference  |
| Oplog           | Репликация изменений       | Размер oplog и lag влияют на восстановление     |
| Shard key       | Распределение данных       | cardinality, monotonic writes, targeted queries |
| Mongos          | Router для sharded cluster | Scatter-gather queries и routing                |
| Chunk migration | Перераспределение данных   | Может влиять на latency и operations            |

Хороший shard key обычно:

- имеет высокую cardinality;

- хорошо распределяет writes;

- участвует в частых queries;

- не создаёт hot shard;

- позволяет targeted queries вместо scatter-gather.

---

### Java integration

В Java обычно есть два уровня:

| Уровень                             | Когда использовать           | Что важно                                                |
| ----------------------------------- | ---------------------------- | -------------------------------------------------------- |
| MongoDB Java Driver                 | Нужен полный контроль        | BSON, sessions, transactions, command monitoring         |
| Spring Data MongoDB `MongoTemplate` | Сложные queries/aggregations | Явный контроль над query/update/pipeline                 |
| Spring Data Repositories            | Простые CRUD/use cases       | Быстро, но легко спрятать плохой query                   |
| Reactive MongoDB                    | Reactive stack               | Нельзя блокировать event loop, другой backpressure model |

Пример document model для Spring Data:

```java

package demo.mongo;



import java.time.Instant;

import java.util.List;

import org.springframework.data.annotation.Id;

import org.springframework.data.mongodb.core.index.CompoundIndex;

import org.springframework.data.mongodb.core.mapping.Document;



@Document("orders")

@CompoundIndex(name = "tenant_status_created_idx", def = "{ 'tenantId': 1, 'status': 1, 'createdAt': -1 }")

public class OrderDocument {

    @Id

    private String id;

    private String tenantId;

    private String status;

    private Instant createdAt;

    private List<OrderItem> items;



    public String getId() {

        return id;

    }



    public void setId(String id) {

        this.id = id;

    }



    public String getTenantId() {

        return tenantId;

    }



    public void setTenantId(String tenantId) {

        this.tenantId = tenantId;

    }



    public String getStatus() {

        return status;

    }



    public void setStatus(String status) {

        this.status = status;

    }



    public Instant getCreatedAt() {

        return createdAt;

    }



    public void setCreatedAt(Instant createdAt) {

        this.createdAt = createdAt;

    }



    public List<OrderItem> getItems() {

        return items;

    }



    public void setItems(List<OrderItem> items) {

        this.items = items;

    }

}

```

```java

package demo.mongo;



public class OrderItem {

    private String sku;

    private int quantity;

    private long priceCents;



    public String getSku() {

        return sku;

    }



    public void setSku(String sku) {

        this.sku = sku;

    }



    public int getQuantity() {

        return quantity;

    }



    public void setQuantity(int quantity) {

        this.quantity = quantity;

    }



    public long getPriceCents() {

        return priceCents;

    }



    public void setPriceCents(long priceCents) {

        this.priceCents = priceCents;

    }

}

```

Пример запроса через `MongoTemplate`:

```java

package demo.mongo;



import java.time.Instant;

import java.util.List;

import org.springframework.data.domain.Sort;

import org.springframework.data.mongodb.core.MongoTemplate;

import org.springframework.data.mongodb.core.query.Criteria;

import org.springframework.data.mongodb.core.query.Query;

import org.springframework.stereotype.Repository;



@Repository

public class OrderMongoRepository {

    private final MongoTemplate mongoTemplate;



    public OrderMongoRepository(MongoTemplate mongoTemplate) {

        this.mongoTemplate = mongoTemplate;

    }



    public List<OrderDocument> findRecentPaidOrders(String tenantId, Instant from, int limit) {

        Query query = new Query()

                .addCriteria(Criteria.where("tenantId").is(tenantId))

                .addCriteria(Criteria.where("status").is("PAID"))

                .addCriteria(Criteria.where("createdAt").gte(from))

                .with(Sort.by(Sort.Direction.DESC, "createdAt"))

                .limit(limit);



        return mongoTemplate.find(query, OrderDocument.class, "orders");

    }

}

```

> [!important] Repository methods не освобождают от индексов

> `findByTenantIdAndStatusOrderByCreatedAtDesc` выглядит красиво, но если нет compound index `{ tenantId: 1, status: 1, createdAt: -1 }`, production всё равно получит scan/sort.

---

### Где MongoDB подходит и где нет

| Подходит                                 | Почему                                             |
| ---------------------------------------- | -------------------------------------------------- |
| Каталоги, профили, конфиги, product data | Гибкая структура, чтение целого документа          |
| Event/session/audit-like data            | Естественные документы, TTL, append-heavy patterns |
| Content management                       | Разные типы документов в одной области             |
| Read-heavy API с aggregate root          | Можно читать одну документную проекцию             |
| Быстрые MVP с evolving schema            | Меньше friction при изменении структуры            |

| Не подходит / требует осторожности     | Почему                                     |
| -------------------------------------- | ------------------------------------------ |
| Сложная relational аналитика           | Много join/group/report лучше в SQL/OLAP   |
| Частые cross-entity транзакции         | Модель не попала в aggregate boundaries    |
| Жёсткие FK constraints                 | MongoDB не RDBMS с enforced FK             |
| Неограниченные вложенные массивы       | Документы растут, обновления дорожают      |
| Поиск без индексов и schema discipline | Flexible schema быстро превращается в хаос |

---

## Senior answer (30-60 секунд на собесе)

MongoDB — document-oriented database, где данные хранятся BSON-документами в collections, а модель проектируется под access patterns, а не под нормализованную ER-схему.

В production она полезна, когда нужно читать и писать aggregate целиком, хранить гибкие структуры, быстро эволюционировать schema и масштабировать read/write нагрузки через replica sets и sharding. Внутри важны single-document atomicity, индексы, query planner, aggregation pipeline, read/write concerns и правильный выбор embed vs reference.

Ломается MongoDB не потому, что «NoSQL плохой», а когда её используют как SQL без join constraints: неограниченные массивы, collection scans, неправильный shard key, дублирование без sync-стратегии, транзакции вместо нормального schema design. Trade-off: меньше friction и быстрые document reads, но больше ответственности в приложении за schema, consistency, migrations и индексы. Не стоит выбирать MongoDB для задач, где центр системы — сложные relational constraints, ad-hoc SQL analytics и частые multi-entity транзакции.

---

## Production case

Симптом: API `GET /orders?tenantId=t1&status=PAID` начал деградировать с p95 80 ms до 3–5 секунд после роста данных с 2 млн до 80 млн заказов. CPU на primary вырос, latency нестабильная, иногда появлялись timeouts в Java service.

Код выглядел безобидно:

```java

package demo.mongo;



import java.util.List;

import org.springframework.data.mongodb.repository.MongoRepository;



public interface OrderRepository extends MongoRepository<OrderDocument, String> {

    List<OrderDocument> findTop50ByTenantIdAndStatusOrderByCreatedAtDesc(String tenantId, String status);

}

```

Гипотезы:

- сеть между app и MongoDB;

- connection pool saturation;

- медленный primary;

- JVM GC в сервисе;

- отсутствие нужного индекса;

- слишком большие документы;

- sort spill.

Как проверяли:

- сняли latency breakdown в Micrometer: app time vs Mongo command time;

- включили MongoDB profiler для slow queries;

- выполнили `explain("executionStats")` для фактического query shape;

- проверили `totalDocsExamined`, `totalKeysExamined`, `nReturned`;

- посмотрели размер документов и наличие больших embedded arrays;

- проверили список индексов;

- сравнили query с projection и без projection.

Root cause: был индекс только `{ tenantId: 1 }`. Запрос фильтровал по `tenantId`, `status` и сортировал по `createdAt DESC`, но индекс не покрывал status/sort. Для крупных tenants сервер выбирал много документов по `tenantId`, фильтровал status, потом сортировал большой набор. `limit 50` не спасал, потому что правильные top-50 нужно было найти после фильтрации и сортировки.

Фикс:

```javascript

db.orders.createIndex(

  { tenantId: 1, status: 1, createdAt: -1 },

  { name: "tenant_status_created_desc_idx" }

)

```

Дополнительно добавили projection, чтобы не тянуть большие поля:

```java

package demo.mongo;



import java.time.Instant;

import java.util.List;

import org.springframework.data.domain.Sort;

import org.springframework.data.mongodb.core.MongoTemplate;

import org.springframework.data.mongodb.core.query.Criteria;

import org.springframework.data.mongodb.core.query.Query;

import org.springframework.stereotype.Repository;



@Repository

public class OrderReadRepository {

    private final MongoTemplate mongoTemplate;



    public OrderReadRepository(MongoTemplate mongoTemplate) {

        this.mongoTemplate = mongoTemplate;

    }



    public List<OrderDocument> findRecentPaid(String tenantId, Instant from) {

        Query query = new Query()

                .addCriteria(Criteria.where("tenantId").is(tenantId))

                .addCriteria(Criteria.where("status").is("PAID"))

                .addCriteria(Criteria.where("createdAt").gte(from))

                .with(Sort.by(Sort.Direction.DESC, "createdAt"))

                .limit(50);

        query.fields().include("tenantId").include("status").include("createdAt").include("items.sku");

        return mongoTemplate.find(query, OrderDocument.class, "orders");

    }

}

```

Результат: p95 вернулся ниже 100 ms, `docsExamined` стал близок к `nReturned`, CPU primary снизился.

Как предотвратили повтор:

- завели правило: каждый новый repository query обязан иметь индексную стратегию;

- добавили integration test с Testcontainers, который проверяет наличие critical indexes;

- для hot endpoints добавили explain snapshots в performance checklist;

- включили alerts на рост `docsExamined / returned` и slow query rate;

- запретили бездумные repository methods для сложных query shapes — нужен `MongoTemplate` + review индекса.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **Flexible schema не значит отсутствие schema.**

   Schema переехала в application code, validation, indexes, migrations и API contracts. Если её не контролировать, коллекция становится свалкой разных типов.

2. **Single-document atomicity — основа модели.**

   Senior сначала спрашивает: можно ли уместить invariants в один aggregate document? Только потом говорит про transactions.

3. **Embed/reference выбирается по access pattern, а не по вкусу.**

   Если данные читаются вместе и bounded — embed. Если растут независимо, общие или огромные — reference/hybrid.

4. **Индекс должен покрывать query shape целиком.**

   Фильтр, sort, range, projection и cardinality важнее, чем просто «индекс на поле есть».

5. **Read/write concerns — часть SLA.**

   `w:1`, `majority`, чтение с secondary и causal consistency дают разные гарантии latency/consistency.

6. **Sharding — архитектурное решение, а не кнопка масштабирования.**

   Плохой shard key создаёт hot shard, scatter-gather и дорогую миграцию данных.

7. **Spring Data abstraction может скрыть плохой запрос.**

   Repository method читается красиво, но без explain/profile ты не знаешь, что реально делает MongoDB.

---

## Типичные ошибки и антипаттерны

### 1. Моделировать MongoDB как SQL

Плохо:

```json

// orders

{ "_id": "o1", "customerId": "c1" }

// order_items

{ "_id": "i1", "orderId": "o1", "sku": "phone" }

// addresses

{ "_id": "a1", "customerId": "c1", "city": "Kazan" }

```

Почему плохо: если основной экран всегда показывает заказ с позициями и адресом, приложение делает несколько round trips или `$lookup`, вместо одного чтения документа.

Лучше: хранить order aggregate под read path, а справочники/глобальные entities ссылками.

---

### 2. Неограниченный массив внутри документа

Плохо:

```json

{

  "_id": "user-1",

  "events": [

    { "type": "LOGIN", "at": "2026-01-01T10:00:00Z" }

  ]

}

```

Если `events` растёт годами, документ становится тяжёлым для чтения/обновления.

Лучше: bounded recent events embedded + полная история отдельной collection.

```json

{

  "_id": "user-1",

  "recentEvents": [

    { "type": "LOGIN", "at": "2026-07-03T10:00:00Z" }

  ]

}

```

```json

{

  "_id": "event-100",

  "userId": "user-1",

  "type": "LOGIN",

  "at": "2026-07-03T10:00:00Z"

}

```

---

### 3. Индекс только на часть query shape

Плохо:

```javascript

db.orders.createIndex({ tenantId: 1 })

```

Запрос:

```javascript

db.orders.find({ tenantId: "t1", status: "PAID" }).sort({ createdAt: -1 }).limit(50)

```

Почему плохо: индекс помогает найти tenant, но не решает status + sort. На больших tenants будет много лишней работы.

Лучше:

```javascript

db.orders.createIndex({ tenantId: 1, status: 1, createdAt: -1 })

```

---

### 4. `$lookup` как замена нормальной модели

Плохо: делать `$lookup` на каждый hot API endpoint только потому, что «так привычно после SQL».

Почему плохо: `$lookup` может быть нормальным для admin/reporting use cases, но если основной customer-facing endpoint всегда джойнит одни и те же данные, возможно, нужна embedded read model.

---

### 5. Читать с secondary и ждать read-your-writes

Плохо:

```java

package demo.mongo;



import com.mongodb.ReadPreference;

import com.mongodb.client.MongoClient;

import com.mongodb.client.MongoDatabase;



public class SecondaryReadExample {

    private final MongoClient client;



    public SecondaryReadExample(MongoClient client) {

        this.client = client;

    }



    public MongoDatabase db() {

        return client.getDatabase("app").withReadPreference(ReadPreference.secondaryPreferred());

    }

}

```

Почему ломается: после write на primary пользователь может сразу читать со secondary, где репликация ещё не догнала.

Лучше: для flows с read-your-writes использовать primary/causal session/majority concerns, а secondary reads оставлять для сценариев, где stale data допустима.

---

### 6. Транзакция вместо нормального aggregate design

Плохо: каждое создание заказа пишет 8 collections в одной transaction, потому что модель скопирована из SQL.

Почему ломается: latency выше, больше coordination, хуже throughput, сложнее retries.

Лучше: сначала пересмотреть aggregate boundaries. Если invariant помещается в один order document — использовать single-document atomic update. Если нет — transaction/ledger/outbox осознанно.

---

### 7. Слепая вера в Spring Data repository method name

Плохо:

```java

package demo.mongo;



import java.util.List;

import org.springframework.data.mongodb.repository.MongoRepository;



public interface UserRepository extends MongoRepository<UserDocument, String> {

    List<UserDocument> findByEmailContainingIgnoreCase(String emailPart);

}

```

Почему плохо: case-insensitive contains по большому полю часто не использует простой индекс так, как ожидается. Для поиска нужен отдельный search strategy: normalized field, text index, Atlas Search или внешний search engine.

---

## Практика руками

1. **Смоделируй order aggregate двумя способами.**

   Сделай вариант с embedded `items` и вариант с отдельной `order_items` collection. Напиши два read path для `GET /orders/{id}`. Проверяемый результат: сравни число round trips и размер ответа.

2. **Поймай `COLLSCAN`.**

   Подними MongoDB в Testcontainers, загрузи 100k orders, выполни запрос по `tenantId/status/createdAt` без compound index и с ним. Проверяемый результат: в `explain("executionStats")` должно измениться `COLLSCAN` → `IXSCAN`, а `docsExamined` резко упасть.

3. **Проверь bounded vs unbounded array.**

   Создай документ пользователя и добавь 100k events в массив. Потом вынеси events в отдельную collection. Проверяемый результат: сравни размер документа, latency update и удобство pagination.

4. **Сделай aggregation pipeline.**

   Построй отчёт: revenue по дням для paid orders. Pipeline: `$match` → `$project` → `$group` → `$sort`. Проверяемый результат: explain показывает использование индекса на early `$match`.

5. **Проверь read preference эффект.**

   Подними replica set, запиши документ на primary и читай с secondary under artificial lag. Проверяемый результат: увидишь, что stale read возможен, если не настроить consistency под use case.

6. **Протестируй Spring Data mapping.**

   Создай `@Document`, `MongoRepository`, `MongoTemplate` query и integration test через Testcontainers. Проверяемый результат: тест падает, если critical index отсутствует.

---

## Interview questions

1. Что такое document database и чем MongoDB отличается от relational database?

2. Что такое collection и document? Чем BSON отличается от JSON на практике?

3. Почему `_id` есть почти в каждом документе и что важно знать про `ObjectId`?

4. Когда лучше embed, а когда reference?

5. Что такое single-document atomicity?

6. Когда MongoDB transactions нужны, а когда они говорят о плохой модели?

7. Что такое compound index и почему порядок полей важен?

8. Как понять, что запрос делает `COLLSCAN`?

9. Что смотреть в `explain("executionStats")`?

10. Почему `limit(50)` не спасает плохую сортировку?

11. Что такое multikey index?

12. Какие риски у индекса на массив?

13. Что такое partial index и когда он полезен?

14. Как работает TTL index и для каких данных он подходит?

15. Что такое aggregation pipeline?

16. Почему `$match` обычно ставят как можно раньше?

17. Чем `$lookup` отличается от SQL join концептуально?

18. Когда `$unwind` может взорвать объём данных?

19. Почему MapReduce в MongoDB обычно не выбирают для новых задач?

20. Что такое replica set?

21. Как работает primary/secondary модель?

22. Что такое oplog и почему его размер важен?

23. Что произойдёт при failover?

24. Чем read preference отличается от read concern?

25. Что значит `writeConcern: majority`?

26. Что значит `readConcern: majority`?

27. Что такое causal consistency?

28. Почему чтение с secondary может нарушить ожидание read-your-writes?

29. Что такое sharding?

30. Что такое shard key?

31. Какие признаки плохого shard key?

32. Что такое hot shard?

33. Что такое scatter-gather query?

34. Почему unique index в sharded collection имеет ограничения?

35. Как MongoDB влияет на schema migrations?

36. Как делать backward-compatible schema changes?

37. Как в Java лучше работать с MongoDB: driver, `MongoTemplate` или repositories?

38. Какие риски у Spring Data derived query methods?

39. Как проверить, что repository method использует правильный индекс?

40. Как тестировать MongoDB integration в Spring Boot?

41. Почему embedded document может быть лучше transaction?

42. Почему denormalization — это не «грязный хак», а нормальная техника?

43. Как синхронизировать duplicate data?

44. Что делать, если документ растёт без границ?

45. Когда MongoDB хуже PostgreSQL?

46. Когда MongoDB лучше PostgreSQL?

47. Как проектировать индексы для multi-tenant коллекции?

48. Какие метрики MongoDB смотреть в production?

49. Как расследовать slow query в MongoDB?

50. Какие вопросы ты задашь команде перед выбором MongoDB для нового сервиса?

---

## Доп вопросы по теме

1. Почему «нет схемы» в MongoDB — опасная формулировка?

2. Что будет, если в одном поле часть документов хранит строку, а часть число?

3. Как flexible schema влияет на serialization/deserialization в Java?

4. Почему миграции MongoDB всё равно нужны?

5. Как сделать safe rollout нового поля?

6. Как удалить старое поле без поломки старой версии приложения?

7. Что такое schema validation в MongoDB?

8. Почему validation не заменяет application-level invariants?

9. Почему `ObjectId` не всегда хороший business id?

10. Чем natural key отличается от surrogate id в MongoDB?

11. Какие проблемы создаёт хранение денег в `double`?

12. Когда использовать `Decimal128`?

13. Как хранить enum/status в документе?

14. Как проектировать audit trail?

15. Как хранить event log рядом с текущим state?

16. Что такое outbox для MongoDB?

17. Как избежать lost update?

18. Когда использовать optimistic locking?

19. Что такое atomic update operators?

20. Чем `$set` лучше полной замены документа?

21. Когда `replaceOne` опасен?

22. Как работает upsert и где он опасен?

23. Что такое idempotent write?

24. Как проектировать retry-safe writes?

25. Чем ordered bulk write отличается от unordered?

26. Когда bulk writes ускоряют систему?

27. Как bulk writes могут перегрузить primary?

28. Как работает pagination через skip/limit?

29. Почему `skip` плох на больших offset?

30. Как сделать cursor/keyset pagination?

31. Как индексировать soft-delete?

32. Когда partial index лучше обычного?

33. Почему слишком много индексов — проблема?

34. Как найти unused indexes?

35. Как понять, что working set не помещается в RAM?

36. Что делать с large documents?

37. Как проектировать archival strategy?

38. Когда TTL index недостаточен?

39. Что такое time-series collection?

40. Когда MongoDB Atlas Search лучше text index?

41. Где vector search в MongoDB уместен, а где лучше отдельный vector DB/search system?

42. Как monitoring должен показывать slow queries?

43. Какие dashboard panels нужны для MongoDB?

44. Как connection pool влияет на latency?

45. Почему server selection timeout не то же самое, что socket timeout?

46. Как Java driver выбирает node для чтения?

47. Какие ошибки MongoDB стоит retry-ить?

48. Почему retryable writes не решают все consistency проблемы?

49. Как проверить sharding key до production?

50. Как объяснить бизнесу trade-off между consistency и latency?

---

## Шпаргалка на 30 секунд

- MongoDB моделируют от access patterns, а не от ER-диаграммы.

- Один document update atomic; транзакции есть, но не должны заменять нормальный aggregate design.

- Embed, если данные читаются/обновляются вместе и bounded; reference, если данные большие, общие или независимые.

- Главный performance check: `explain("executionStats")`, `COLLSCAN` vs `IXSCAN`, `docsExamined / nReturned`.

- Compound index должен покрывать filter + sort + range в правильном порядке.

- Read/write concerns и read preference — это реальные consistency/latency trade-offs.

- Sharding требует хорошего shard key; иначе получишь hot shards и scatter-gather.

- Spring Data удобен, но не отменяет explain, индексы и data model review.

---

## Что почитать дальше

1. [MongoDB Manual — Data Modeling](https://www.mongodb.com/docs/manual/data-modeling/) — официальная база по embed/reference, access patterns и schema design.

2. [MongoDB Manual — Indexes](https://www.mongodb.com/docs/manual/indexes/) — обязательная тема после basics: compound, multikey, partial, TTL, text/search trade-offs.

3. [MongoDB Manual — Transactions](https://www.mongodb.com/docs/manual/core/transactions/) — чётко объясняет single-document atomicity и почему distributed transactions не заменяют schema design.

4. [MongoDB Manual — Aggregation Pipeline](https://www.mongodb.com/docs/manual/core/aggregation-pipeline/) — stages, ограничения, `$merge`/`$out`, замена MapReduce.

5. [Spring Data MongoDB Reference](https://docs.spring.io/spring-data/mongodb/reference/) — как Java/Spring abstraction маппится на реальные MongoDB operations.

6. [MongoDB Java Sync Driver — POJOs](https://www.mongodb.com/docs/drivers/java/sync/current/data-formats/document-data-format-pojo/) — как driver сериализует POJO и где начинаются mapping pitfalls.

7. [MongoDB University](https://learn.mongodb.com/) — официальные курсы MongoDB; полезно пройти basics + indexing + aggregation.

8. [Хабр: «14 вещей, которые я хотел бы знать перед началом работы с MongoDB»](https://habr.com/ru/companies/otus/articles/520412/) — практические предупреждения про modeling, aggregation и write settings.

9. [Хабр: «Готовимся к собеседованию: 82 вопроса по MongoDB»](https://habr.com/ru/companies/otus/articles/768342/) — не как источник истины, а как быстрый список вопросов для повторения.

10. [YouTube: MongoDB Schema Design Best Practices](https://www.youtube.com/watch?v=QAqK-R9HUhc) — хороший видео-разбор именно schema design, а не синтаксиса команд.

11. [YouTube: How to Optimize MongoDB Queries Using Indexes](https://www.youtube.com/watch?v=W-veUIuXoBs) — практичный вход в индексы и query optimization.

12. [YouTube: Advanced Schema Design Patterns](https://www.youtube.com/watch?v=bxw1AkH2aM4) — полезно после basics, чтобы понять production patterns.

---

## Недостающие смежные темы

- MongoDB Indexing — отдельная заметка нужна для compound/multikey/partial/TTL/text indexes, ESR-rule, covered queries и explain.

- MongoDB Aggregation Pipeline — `$match`, `$group`, `$lookup`, `$unwind`, memory limits, `$merge`, pipeline optimization.

- MongoDB Schema Design Patterns — attribute pattern, bucket pattern, computed pattern, subset pattern, outlier pattern.

- MongoDB Transactions — sessions, transaction retry, write conflicts, snapshot read concern, Spring transaction integration.

- MongoDB Sharding — shard key design, chunks, balancing, jumbo chunks, scatter-gather, global clusters.

- Spring Data MongoDB — repositories vs `MongoTemplate`, mapping, converters, indexes, auditing, transactions.

- MongoDB Observability — profiler, slow queries, FTDC/Atlas metrics, connection pool metrics, replication lag, index usage.

- MongoDB Migrations — Mongock/Liquibase MongoDB/Flyway limitations, rolling schema changes, backfills.

- NoSQL Data Modeling — сравнение MongoDB, DynamoDB, Cassandra, Redis JSON/document-like approaches.
