---
type: skill
area: AI Engineering
level: senior
status: weak
current_score: 1
target_score: 3
priority: P1
review: 2026-07-03
tags:
  - senior
  - java-backend
  - ai-engineering
related:
---

  - "[[14_AI_Engineering/AI Engineering Master Map|AI Engineering Master Map]]"

  - "[[14_AI_Engineering/Embeddings|Embeddings]]"

  - "[[14_AI_Engineering/RAG|RAG]]"

  - "[[14_AI_Engineering/Embeddings|Semantic Search]]"

  - "[[14_AI_Engineering/RAG|Hybrid Search]]"

  - "[[14_AI_Engineering/Vector Databases|PostgreSQL pgvector]]"

  - "[[14_AI_Engineering/Spring AI|Spring AI]]"

  - "[[14_AI_Engineering/Spring AI|LangChain4j]]"

  - "[[14_AI_Engineering/AI Observability|AI Observability]]"

  - "[[14_AI_Engineering/AI Engineering Master Map|LLM Evals]]"

  - "[[14_AI_Engineering/AI Engineering Master Map|AI Security]]"

  - "Database Internals"

  - "Distributed Systems"

  - "Sharding Replication Consistency"

  - "[[12_Observability_Production/OpenTelemetry|OpenTelemetry]]"

  - "Kubernetes Storage"

  - "[[12_Observability_Production/Production Debugging Master Map|Production Debugging Master Map]]"

---

# Vector Databases

## Кратко

Векторная база данных — это система хранения и поиска объектов по близости их векторных представлений.

```text

объект

→ embedding model

→ vector

→ vector database

```

Онлайн-запрос:

```text

поисковый текст

→ query embedding

→ metadata/ACL filters

→ поиск ближайших vectors

→ reranking

→ найденные объекты

```

Векторная БД обычно хранит:

```text

ID

vector или несколько vectors

metadata / payload

исходный текст или ссылку

embedding model/version

tenant / ACL

время действия

```

Основные сценарии:

- semantic search;

- RAG;

- рекомендации;

- поиск похожих изображений, аудио и видео;

- дедупликация;

- поиск по исходному коду;

- классификация по ближайшим примерам;

- anomaly detection;

- candidate generation для reranker-а.

Production-grade выбор нельзя свести к вопросу «какая БД быстрее». Нужно определить:

1. Текущий и будущий объём vectors.

2. Размерность и тип vectors.

3. Read/write profile.

4. Exact KNN или ANN.

5. Обязательные metadata filters.

6. Селективность filters.

7. Нужен ли lexical/hybrid search.

8. Количество и размеры tenants.

9. Требования к изоляции.

10. Нужны ли SQL и транзакции.

11. Допустимая consistency.

12. Freshness SLA.

13. Update/delete semantics.

14. Source of truth и rebuild.

15. Backup, RPO и RTO.

16. Retrieval-quality metrics.

17. Допустимая DevOps-сложность.

Главные правила:

- Vector database не создаёт embeddings сама, если явно не используется встроенная inference-функция.

- Равная размерность vectors не означает совместимость embedding spaces.

- Similarity score не является вероятностью.

- ANN ускоряет поиск ценой возможной потери relevant results.

- Exact search нужен как baseline.

- Metadata filtering является частью retrieval semantics и security.

- Post-filtering может вернуть меньше `K`.

- Hybrid search часто сильнее pure vector search для enterprise-данных.

- Авторизация выполняется до передачи результата модели.

- Репликация не заменяет backup.

- Миграция embedding model требует нового versioned index.

- Производительность оценивается вместе с Recall@K.

Ключевая мысль:

```text

Векторная БД — не «память LLM».

Это специализированный retrieval-компонент,

который подчиняется обычным правилам

данных, безопасности и эксплуатации.

```

---

## Ментальная модель

Обычный B-tree отвечает на вопросы:

```text

id = 42

price < 100

tenant_id = ...

created_at BETWEEN ...

```

Векторный индекс отвечает:

```text

какие vectors ближе всего к query vector?

```

Production query часто совмещает оба вида условий:

```text

tenant_id = текущий tenant

AND document_type = 'policy'

AND valid_from <= now

AND valid_to > now

ORDER BY distance(embedding, query_embedding)

LIMIT 10

```

```mermaid

flowchart LR

  A[Query] --> B[Embedding model]

  B --> C[Query vector]

  C --> D[Metadata и ACL filters]

  D --> E[Vector index]

  E --> F[Candidates]

  F --> G[Reranker]

  G --> H[Top results]

```

Ошибочный mental model:

```text

«Данные записаны в vector database,

значит модель их знает»

```

Реальность:

```text

vector database хранит representations

→ retriever выбирает часть записей

→ приложение собирает context

→ LLM видит только выбранный context

```

> [!warning] Senior-формулировка

> Векторная база данных — это candidate-generation system. Её задача — с контролируемой полнотой и задержкой сузить пространство объектов перед более дорогим ранжированием или генерацией.

---

## Что хранится в векторной БД

### Vector

```text

[0.102, -0.044, 0.783, ...]

```

Характеристики:

```text

тип: float32 / float16 / binary / sparse

размерность

embedding model

revision

normalization

distance metric

```

### ID

ID должен быть:

- стабильным;

- уникальным;

- пригодным для idempotent upsert;

- связанным с source version;

- не зависящим от случайного порядка ingestion.

Пример:

```text

documentId:sourceVersion:chunkIndex

```

### Metadata / payload

```json

{

  "tenant_id": "tenant-42",

  "document_id": "policy-17",

  "source_version": "2026-06-01",

  "language": "ru",

  "jurisdiction": "EU",

  "valid_from": "2026-06-01",

  "security_labels": ["support", "internal"]

}

```

Metadata нужна для:

- filters;

- ACL;

- routing;

- freshness;

- citations;

- deletion;

- lifecycle.

Не каждое поле следует индексировать: scalar/payload indexes увеличивают storage и write cost.

### Исходный content

#### Хранить внутри vector database

Плюсы:

- один query возвращает готовый chunk;

- проще RAG;

- меньше сетевых запросов.

Минусы:

- дублирование source of truth;

- больше storage;

- сложнее compliance и update.

#### Хранить ссылку

```text

source_id

object_storage_uri

database primary key

```

Плюсы:

- vector DB остаётся индексом;

- меньше дублирования.

Минусы:

- дополнительный fetch;

- stale pointer;

- нужна повторная authorization.

### Несколько vectors на объект

```text

title vector

body vector

image vector

code vector

summary vector

```

Поиск может выбирать поле, объединять scores или использовать multivector retrieval.

### Sparse vectors

Sparse vector хранит:

```text

feature/token ID → weight

```

Используется для lexical и learned-sparse retrieval, а также hybrid search.

---

## Vector index, vector store и vector database

### Vector index

Структура ускорения поиска:

```text

HNSW

IVF

DiskANN

```

### Vector store

API:

```text

add

upsert

delete

search

filter

```

### Vector database

Полная система:

```text

persistent storage

CRUD

metadata

indexes

sharding

replication

security

backup

monitoring

clients/API

```

---

## Категории решений

### Расширение реляционной БД

Примеры:

```text

PostgreSQL + pgvector

Oracle AI Vector Search

MariaDB Vector

```

Преимущества:

- SQL и JOIN;

- транзакции;

- vectors рядом с бизнес-данными;

- привычные backup и monitoring;

- меньше систем.

Ограничения:

- vector workload конкурирует с OLTP;

- distributed scale зависит от СУБД;

- ANN-фильтры и memory pressure требуют отдельного tuning.

### Поисковый движок

```text

Elasticsearch

OpenSearch

```

Преимущества:

- BM25;

- mature lexical search;

- filters;

- aggregations;

- hybrid search;

- explainability.

Ограничения:

- stateful cluster;

- mappings и segments;

- vector memory;

- не является OLTP БД.

### Специализированная vector database

```text

Qdrant

Weaviate

Milvus

```

Преимущества:

- vector-first architecture;

- ANN tuning;

- filters;

- quantization;

- distributed scaling;

- multivector/hybrid capabilities.

Ограничения:

- отдельная stateful system;

- отдельные backup, security и monitoring;

- нет обычных SQL-транзакций.

### Managed service

```text

Pinecone

managed Qdrant/Weaviate/Zilliz

cloud vector services

```

Плюсы:

- минимум DevOps;

- managed scaling и upgrades;

- быстрый запуск.

Минусы:

- vendor lock-in;

- pricing и egress;

- residency;

- quotas;

- меньше low-level контроля.

### Встроенная библиотека

```text

FAISS

hnswlib

embedded vector engine

```

Подходит для local/edge и rebuildable небольшого индекса. Persistence, concurrency, filters и replication придётся строить самостоятельно.

## Exact KNN

Для каждого stored vector вычисляется distance до query.

```text

стоимость ≈ N × d

```

Преимущества:

- максимальная полнота;

- простой baseline;

- нет ANN tuning.

Недостатки:

- линейное время;

- высокий CPU;

- ограниченный масштаб.

Exact KNN нужен:

- для небольшого corpus;

- при highly selective filter;

- как ground truth для ANN;

- при критичной полноте.

---

## ANN

Approximate Nearest Neighbor использует индекс и не сравнивает query со всеми vectors.

Trade-off:

```text

меньше latency

→ возможен miss relevant neighbor

```

Измерять:

```text

Recall@K

P50/P95/P99 latency

QPS

memory

index build time

write amplification

```

---

## HNSW

Hierarchical Navigable Small World — графовый ANN-индекс.

1. Vectors являются вершинами.

2. Близкие vectors соединены рёбрами.

3. Верхние слои дают дальние переходы.

4. Нижний слой уточняет соседство.

Характеристики:

- высокая скорость query;

- хороший speed/recall trade-off;

- значительная память;

- дорогая вставка и build;

- особенности удаления/compaction зависят от движка.

### Параметры

```text

M

efConstruction

efSearch

```

#### `M`

Больше связей:

- больше RAM;

- дороже build;

- потенциально выше recall.

#### `efConstruction`

Больше candidate set при построении:

- качественнее graph;

- дольше build.

#### `efSearch`

Больше candidate set при query:

- выше recall;

- выше latency.

### HNSW и фильтры

Возможные стратегии:

```text

глобальный search → post-filter

tenant sub-index

filter-aware traversal

iterative expansion

```

Restrictive post-filter может дать:

```text

topK = 10

результатов = 2

```

---

## IVF

Inverted File Index:

1. Пространство делится на clusters.

2. Выбираются ближайшие centroids.

3. Поиск идёт внутри нескольких lists.

Параметры:

```text

lists

probes

```

Больше probes повышает recall и latency.

### IVFFlat

Хранит исходные vectors в clusters.

Плюсы:

- быстрее строится;

- меньше memory overhead;

- понятное tuning.

Минусы:

- требуется representative data;

- зависит от распределения;

- часто уступает HNSW по speed/recall.

### IVF + PQ

Product Quantization кодирует subvectors компактными кодами.

Плюсы:

- сильное уменьшение storage/RAM;

- быстрый approximate distance.

Минусы:

- потеря точности;

- обучение codebooks;

- часто нужен rerank по original vectors.

---

## DiskANN и дисковые индексы

Цель:

```text

держать большой corpus на SSD,

а не целиком в RAM

```

Плюсы:

- большой scale;

- ниже RAM cost.

Минусы:

- зависимость от I/O;

- tail latency;

- сложный build;

- hardware sensitivity.

---

## Quantization

### Scalar

```text

float32 → int8

```

### Product

Субвекторы заменяются кодами.

### Binary

Vector превращается в bits.

Типовой pipeline:

```text

quantized candidate search

→ oversampling

→ rerank по full-precision vectors

```

---

## Метрики расстояния

### Cosine

Сравнивает направление.

### Inner product

Для unit-normalized vectors ranking совпадает с cosine.

### Euclidean / L2

Геометрическое расстояние.

### Hamming

Для binary vectors.

Метрика должна соответствовать embedding model.

---

## Similarity score

```text

0.82 ≠ 82% релевантности

```

Backend может возвращать:

```text

distance — меньше лучше

similarity — больше лучше

negative inner product

normalized score

```

Adapter должен знать направление score, но не превращать его в фиктивную вероятность.

## Фильтрация

### Pre-filter

Сначала определяется допустимое множество, затем выполняется vector search.

Плюсы:

- правильный security scope;

- корректный candidate set.

Минусы:

- ANN не всегда эффективно работает с произвольным subset;

- для маленького subset exact scan может быть быстрее.

### Integrated filter

Фильтр учитывается во время ANN traversal. Это предпочтительный вариант для ACL и tenant isolation.

### Post-filter

```text

ANN top N

→ filter

→ results

```

Риски:

- меньше `K`;

- miss relevant objects;

- oversampling;

- недопустим как единственная защита, если запрещённые данные уже покинули trust boundary.

### Payload/scalar indexes

Индексировать поля:

```text

tenant_id

category

language

timestamp

status

```

Но не всё подряд.

### Селективность

Если tenant содержит 10 записей из 100 миллионов, глобальный HNSW может быть неэффективен.

Варианты:

- tenant sub-index;

- partition;

- dedicated shard;

- exact scan;

- tiered multitenancy.

---

## Hybrid search

Enterprise query часто содержит смысл и точные термины:

```text

«Почему OrderService выбрасывает ORA-01555?»

```

Dense понимает тему, BM25 находит точные tokens.

```mermaid

flowchart LR

  A[Query] --> B[Dense search]

  A --> C[Lexical search]

  B --> D[Fusion]

  C --> D

  D --> E[Reranker]

  E --> F[Results]

```

### Reciprocal Rank Fusion

```text

RRF_score(d) = Σ 1 / (k + rank_i(d))

```

Не требует сравнивать raw cosine и BM25 scores.

### Взвешенная сумма

```text

α × normalized_dense

+

β × normalized_lexical

```

Нужна корректная нормализация distributions.

---

## Reranking

Vector database — candidate generator:

```text

top 50

→ cross-encoder / reranker

→ top 5

```

Reranker повышает precision, но добавляет latency, cost и отдельную model version.

---

## Range search

Возвращает все объекты ближе threshold.

Полезно для:

- дедупликации;

- clustering;

- similarity threshold.

Нужен hard limit: threshold может вернуть огромный набор.

---

## Data model

### Collection / index

Определяет:

- dimensions;

- metric;

- named vectors;

- metadata schema;

- sharding;

- replication;

- index type.

### Point / object / record

```text

ID

vector(s)

payload

optional content

```

### Segment

Группа records, которая может быть:

```text

mutable

immutable

indexed

unindexed

compacted

```

Количество segments влияет на search fan-out, write throughput, compaction и recovery.

---

## Write path

Упрощённо:

```text

request

→ WAL / consensus

→ mutable segment

→ persistence

→ ANN build

→ compaction

```

Fresh record может быть видим exact search, но ещё не полностью включён в ANN. Freshness semantics зависят от продукта.

## Read path

```text

query

→ route к shards

→ search segments/replicas

→ merge top K

→ filter/fusion

→ response

```

Tail latency зависит от самого медленного shard-а.

## Updates и deletion

Upsert должен быть idempotent.

Delete может создавать tombstone, а физическое освобождение происходит позже при compaction.

Нужно понимать:

- когда запись перестаёт выдаваться;

- когда освобождается storage;

- как delete распространяется по replicas и backups.

## Sharding

Sharding распределяет records по nodes.

Ключ:

```text

hash ID

tenant

time

custom key

```

### Hash sharding

Равномерное распределение, но tenant query может fan-out по всем shards.

### Tenant sharding

Плюсы:

- изоляция;

- меньше fan-out;

- проще delete.

Минусы:

- hot tenant;

- неравномерность;

- resharding.

### Time-based sharding

Удобен для logs/events и удаления старых данных, но исторический query fan-out-ится.

### Число shards

Слишком мало:

- hot shard;

- слабое масштабирование;

- долгое recovery.

Слишком много:

- metadata overhead;

- маленькие indexes;

- query fan-out;

- сложная балансировка.

---

## Replication

Replication factor показывает число копий shard-а.

Плюсы:

- availability;

- read throughput;

- rolling updates;

- защита от потери node.

Цена:

- storage;

- write amplification;

- network;

- replica repair.

### Репликация не backup

Ошибочное delete или corruption реплицируются.

Backup нужен для:

- disaster recovery;

- operator error;

- rollback;

- независимой копии.

---

## Consistency

Возможные уровни:

```text

strong

session

bounded staleness

eventual

tunable

```

### Read-your-write

Пользователь загрузил документ и сразу задаёт вопрос. При eventual consistency документ может ещё не находиться.

Решения:

- статус ingestion `READY`;

- session consistency;

- sticky read;

- explicit refresh.

### Tunable consistency

Больше replicas должны подтвердить operation:

```text

выше consistency

→ выше latency / ниже availability

```

---

## Мультитенантность

### Collection на tenant

Плюсы:

- сильная логическая изоляция;

- простой delete;

- отдельная конфигурация.

Минусы:

- тысячи маленьких collections;

- control-plane и memory overhead.

### Shared collection + tenant filter

Плюсы:

- эффективно для множества маленьких tenants;

- общий index.

Минусы:

- критический filter;

- noisy neighbor;

- сложный filtered ANN.

### Namespace / partition

Логическая изоляция внутри index. Точная семантика зависит от продукта.

### Dedicated shard

Подходит крупному tenant-у.

### Tiered multitenancy

```text

маленькие tenants → shared

крупные tenants → dedicated

```

---

## Security

### Authentication

```text

API key

OAuth

mTLS

workload identity

```

### Authorization

```text

cluster

project

collection

tenant

record/filter

operation

```

### Filter как security boundary

Tenant filter должен:

- строиться server-side;

- быть обязательным;

- покрывать search/get/delete;

- тестироваться;

- не приниматься как свободная строка пользователя.

### Network

- private network;

- TLS;

- firewall;

- закрытый admin endpoint;

- certificate verification.

### Derived sensitive data

Vectors — чувствительные производные данные. Не считать их анонимными.

### Poisoning

Атакующий может добавить запись, оптимизированную под популярные queries.

Нужны trusted ingestion, provenance, publisher authorization, review и rollback.

## Backup и восстановление

### Rebuild из source of truth

```text

source DB/object store

+ deterministic ingestion

+ pinned embedding model

→ восстановить index

```

Нужно заранее рассчитать:

- время re-embedding;

- provider quota;

- стоимость;

- доступность старой model;

- наличие исходного content.

### Snapshot

Проверить:

- snapshot node-local или cluster-wide;

- consistency;

- encryption;

- restore compatibility;

- содержит ли он все shards.

### RPO и RTO

Определить:

```text

RPO

RTO

retention

region

restore owner

```

### Restore drill

1. Восстановить isolated environment.

2. Проверить record count.

3. Проверить metadata.

4. Запустить retrieval eval.

5. Проверить Recall@K.

6. Измерить время.

---

## Миграция embedding model

Нельзя:

```text

query model v2

→ stored vectors v1

```

Даже если dimensions совпадают.

```mermaid

flowchart TD

  A[Index v1] --> B[Создать v2]

  B --> C[Re-embed]

  C --> D[Exact eval]

  D --> E[ANN tuning]

  E --> F[Shadow]

  F --> G[Canary]

  G --> H[Переключить alias]

  H --> I[Rollback window]

```

### Dual write

Новые документы пишутся в v1 и v2.

Нужны:

- durable state;

- partial-failure handling;

- delete propagation;

- idempotency.

### Validation

```text

record count

missing IDs

metadata

dimension

norm distribution

Recall@K

latency

cost

```

---

## Capacity planning

### Raw storage

Для float32:

```text

N × dimensions × 4 bytes

```

Пример:

```text

10 000 000 × 1536 × 4

≈ 61.4 GB raw vectors

```

Без:

- metadata;

- graph;

- replicas;

- WAL;

- snapshots;

- compaction;

- build peak.

### Query load

Учитывать:

```text

top K

efSearch / probes

filters

fan-out

dimension

hybrid branches

reranker

payload size

```

### Write load

Влияет на mutable segments, index build, compaction, replication и query latency.

---

## Benchmarking

Неправильно:

```text

случайные vectors

без filters

один query

average latency

```

Правильно использовать production-like:

```text

dimension

distribution

tenant sizes

metadata cardinality

write rate

query mix

top K

filters

hybrid

payload

```

Измерять:

```text

Recall@K

P50/P95/P99

QPS

CPU/RAM/disk/network

index build

upsert/delete latency

freshness

recovery

```

Тестировать warm/cold cache, compaction и node failure.

### Filter slices

```text

без filter

50%

10%

1%

0.01%

small tenant

large tenant

```

---

## Quality evaluation

### ANN Recall

```text

|ANN top K ∩ exact top K|

/

K

```

Это качество индекса, а не человеческая релевантность.

### Business relevance

Нужен labeled dataset:

```text

query

relevant IDs

hard negatives

tenant/security scope

```

Метрики:

```text

Recall@K

Precision@K

MRR

NDCG

```

Hard negatives:

- тот же документ другой версии;

- другая юрисдикция;

- похожий метод в другом module;

- отрицание;

- похожий товар без наличия.

## Observability

### Search metrics

```text

search_requests

search_duration

search_errors

results_count

empty_results

candidate_count

filtered_count

```

### Index metrics

```text

vector_count

indexed_vector_count

segment_count

index_build_duration

compaction_duration

pending_operations

deleted_ratio

```

### Resources

```text

CPU

RAM

disk usage

disk latency

network

queue depth

```

### Distributed

```text

replica lag

unavailable shards

under-replicated shards

consensus health

rebalancing

shard transfer

```

### Quality

```text

Recall@K canary

empty retrieval

reranker gain

cross-tenant tests

```

### Trace

```text

rag.retrieve

├─ query.embed

├─ vector.search

├─ lexical.search

├─ fusion

└─ rerank

```

Не логировать raw vectors.

---

## SLO

Примеры:

```text

99.9% availability

P95 vector search < 100 ms

P95 hybrid < 250 ms

99% новых documents доступны за 60 секунд

Recall@10 ≥ 0.95

0 cross-tenant incidents

```

---

## PostgreSQL + pgvector

### Когда выбирать

- PostgreSQL уже используется;

- scale умеренный;

- нужны SQL, JOIN, RLS и transactions;

- команда умеет его эксплуатировать;

- не хочется вводить новую систему.

### Таблица

```sql

CREATE EXTENSION IF NOT EXISTS vector;



CREATE TABLE knowledge_chunk (

    id uuid PRIMARY KEY,

    tenant_id uuid NOT NULL,

    document_id uuid NOT NULL,

    content text NOT NULL,

    metadata jsonb NOT NULL,

    embedding_model text NOT NULL,

    embedding vector(1536) NOT NULL,

    created_at timestamptz NOT NULL

);

```

`1536` — пример.

### Exact

```sql

SELECT id, content,

       embedding <=> CAST(:query AS vector) AS distance

FROM knowledge_chunk

WHERE tenant_id = :tenantId

ORDER BY embedding <=> CAST(:query AS vector)

LIMIT :topK;

```

### HNSW

```sql

CREATE INDEX knowledge_chunk_hnsw

ON knowledge_chunk

USING hnsw (embedding vector_cosine_ops);

```

### IVFFlat

```sql

CREATE INDEX knowledge_chunk_ivfflat

ON knowledge_chunk

USING ivfflat (embedding vector_cosine_ops)

WITH (lists = 100);

```

### Filter index

```sql

CREATE INDEX knowledge_chunk_tenant_idx

ON knowledge_chunk (tenant_id);

```

Современный pgvector поддерживает iterative scans, которые продолжают HNSW/IVFFlat scan, если после фильтрации результатов мало.

### Ограничения

- memory pressure;

- vacuum/bloat;

- конкуренция с OLTP;

- distributed scaling;

- index build;

- filtered ANN tuning.

Крупный vector workload лучше не размещать на критичной OLTP instance без изоляции ресурсов.

## Qdrant

Модель:

```text

collection

→ point

   → ID

   → named vector(s)

   → payload

```

Сильные стороны:

- vector-first;

- payload filtering;

- dense/sparse/hybrid;

- quantization;

- named vectors;

- custom sharding;

- multitenancy;

- snapshots;

- distributed mode;

- HTTP, gRPC и Java client.

Для фильтруемых payload fields создаются indexes.

### Multitenancy

Частый pattern:

```text

одна collection на embedding model

+ tenant payload

+ tenant index/partitioning

```

Tiered multitenancy позволяет хранить маленьких tenants совместно, а крупных переводить в dedicated shards.

### Distributed

Использует shards, replicas и Raft metadata. Несколько nodes сами по себе не означают, что collection реплицирована.

Для production нужны replication и backup.

В distributed deployment snapshots имеют node-level особенности, поэтому нужен cluster-wide план.

---

## Weaviate

Модель:

```text

collection

→ object properties

→ vector(s)

→ tenant

```

Поддерживает vector, keyword, hybrid, filters, named vectors и multitenancy.

Vector indexes:

```text

HNSW

flat

dynamic

HFresh

```

Dynamic index полезен для множества tenants разного размера: маленький tenant может начинать с flat и перейти на HNSW при росте.

Metadata cluster-а реплицируется через Raft, а data objects используют leaderless/tunable consistency. Async replication обеспечивает convergence replicas.

---

## Milvus

Варианты:

```text

Lite

Standalone

Distributed

```

Distributed architecture разделяет compute и storage, позволяя независимо масштабировать query и ingestion.

Поддерживает широкий набор индексов:

```text

FLAT

IVF_FLAT

IVF_PQ

HNSW

DiskANN

```

Доступны разные consistency levels:

```text

Strong

Bounded Staleness

Session

Eventual

```

Milvus Distributed подходит для очень больших corpora, но операционно сложнее PostgreSQL, Qdrant Standalone и managed services.

---

## Pinecone

Модель:

```text

index

→ namespace

→ record

   → ID

   → dense/sparse vector

   → metadata

```

Serverless architecture управляется provider-ом и использует object-storage-backed внутреннее хранение.

Официальный multitenancy pattern для serverless:

```text

namespace per tenant

```

Metadata filters ограничивают search. Без filter metadata не участвует в ранжировании.

Плюсы:

- managed/serverless;

- минимум эксплуатации;

- namespaces;

- dense/sparse;

- metadata filters.

Минусы:

- vendor lock-in;

- pricing/egress;

- residency;

- quotas;

- меньше low-level tuning.

---

## Elasticsearch / OpenSearch

Сильные стороны:

- BM25;

- lexical search;

- filters;

- aggregations;

- hybrid;

- search pipelines;

- зрелая эксплуатация поиска.

Хранят dense и sparse vectors и выполняют ANN/exact queries.

Важно различать efficient/integrated filter и post-filter: post-filter может вернуть заметно меньше `K`.

Выбор оправдан, если enterprise search уже существует или exact terms и hybrid важнее минималистичного vector-only API.

## Сравнение подходов

| Ситуация | Вероятный старт |

|---|---|

| Уже есть PostgreSQL, умеренный corpus | pgvector |

| Нужен отдельный vector-first service и filters | Qdrant |

| Нужен vector + keyword + multitenancy | Weaviate |

| Очень большой distributed corpus | Milvus |

| Минимум DevOps, serverless | Pinecone |

| Уже есть enterprise search | Elasticsearch/OpenSearch |

| Локальный прототип | embedded/FAISS/SimpleVectorStore |

Это не рейтинг. Решение подтверждается benchmark-ом и эксплуатационными требованиями.

```mermaid

flowchart TD

  A[Нужен vector search] --> B{Уже есть search engine?}

  B -->|Да| C[Elastic/OpenSearch]

  B -->|Нет| D{Нужны SQL и ACID?}

  D -->|Да| E[pgvector/relational DB]

  D -->|Нет| F{Нужен managed service?}

  F -->|Да| G[Pinecone или managed offering]

  F -->|Нет| H{Очень большой distributed scale?}

  H -->|Да| I[Milvus]

  H -->|Нет| J[Qdrant/Weaviate]

```

---

## Spring AI

Spring AI предоставляет:

```text

VectorStore

Document

SearchRequest

Filter.Expression

```

Поддерживает множество backends, включая PGvector, Qdrant, Weaviate, Milvus, Pinecone, Elasticsearch, OpenSearch, Redis, MongoDB Atlas, Neo4j, Oracle и Cassandra.

### Поиск

```java

Filter.Expression filter =

        new FilterExpressionBuilder()

                .eq("tenant_id", tenantId)

                .and(

                        new FilterExpressionBuilder()

                                .eq("language", "ru")

                )

                .build();



SearchRequest request = SearchRequest.builder()

        .query(question)

        .topK(10)

        .filterExpression(filter)

        .build();



List<Document> documents =

        vectorStore.similaritySearch(request);

```

### Ограничение переносимости

Единый API не гарантирует одинаковые:

- scores;

- thresholds;

- filters;

- consistency;

- ANN tuning;

- hybrid features;

- delete semantics.

Нужны backend contract tests.

### Application port

```java

public interface KnowledgeIndex {



    void upsert(List<KnowledgeChunk> chunks);



    List<KnowledgeMatch> search(

            AuthenticatedPrincipal principal,

            KnowledgeQuery query

    );



    void deleteDocument(

            AuthenticatedPrincipal principal,

            DocumentId documentId

    );

}

```

Business code не должен зависеть от backend-specific DTO.

---

## Java client design

### Domain result

```java

public record KnowledgeMatch(

        ChunkId chunkId,

        DocumentId documentId,

        String content,

        double score,

        Map<String, Object> metadata

) {}

```

### Timeout

Отдельно:

```text

connect

pool acquisition

request

overall retrieval deadline

```

### Retry

Read можно повторять при transient error в пределах deadline.

Upsert/delete должны быть idempotent.

Не умножать SDK retry, Resilience4j и application retry.

### Bulk ingestion

Batch ограничивается:

```text

item count

payload bytes

provider/DB limits

```

Проверять partial failure.

## Ingestion architecture

```mermaid

flowchart LR

  A[Source event] --> B[Parser]

  B --> C[Chunker]

  C --> D[Embedding batch]

  D --> E[Vector upsert]

  E --> F[Index state]

  F --> G[READY]

```

Durable state:

```text

source_id

source_version

content_hash

embedding_version

target_index

status

attempt

error

```

Если embedding создан, а upsert упал, повторяется upsert без повторного вычисления, если vector сохранён безопасно.

---

## Delete и lineage

Нужно удалить:

```text

source

chunks

vectors

cache

summaries

```

Хранить связь:

```text

source ID → chunk IDs → index version

```

---

## Zero-downtime migration

1. Создать v2 collection/index.

2. Backfill.

3. Dual write.

4. Проверить counts.

5. Retrieval eval.

6. Shadow reads.

7. Canary.

8. Переключить alias.

9. Rollback window.

10. Остановить dual write.

11. Удалить v1 позже.

---

## Kubernetes

Stateful vector DB требует:

```text

StatefulSet/operator

PersistentVolume

anti-affinity

PodDisruptionBudget

resource requests/limits

backup

restore

NetworkPolicy

graceful shutdown

```

Application Pod replicas не являются data replication.

### Memory

HNSW может потреблять значительную RAM. Limit должен учитывать vectors, graph, payload cache, build peak и compaction. Иначе `OOMKilled` сделает shard недоступным.

### Rolling update

Проверить:

```text

replication factor

readiness

shard movement

version compatibility

drain

rollback

```

---

## Production checklist

### Данные

- [ ] Embedding model/version зафиксированы.

- [ ] Dimension проверяется.

- [ ] Metadata schema документирована.

- [ ] Source lineage хранится.

- [ ] Delete pipeline реализован.

### Поиск

- [ ] Есть exact baseline.

- [ ] Измеряется Recall@K.

- [ ] Фильтры benchmark-нуты.

- [ ] Score semantics известна.

- [ ] Hybrid/reranker оценены.

### Security

- [ ] TLS и authentication.

- [ ] Tenant filter server-side.

- [ ] Cross-tenant tests.

- [ ] Raw vectors не логируются.

- [ ] Admin API изолирован.

### Надёжность

- [ ] Replication > 1.

- [ ] Backup настроен.

- [ ] Restore протестирован.

- [ ] Rebuild pipeline существует.

- [ ] RPO/RTO определены.

### Миграция

- [ ] Versioned index.

- [ ] Shadow.

- [ ] Canary.

- [ ] Rollback alias.

- [ ] Dual-write cleanup.

---

## Production case

### Симптом

В SaaS RAG-системе маленькие tenants получали 0–2 результата вместо `topK=10`.

Cluster был здоров:

```text

CPU нормально

RAM нормально

ошибок нет

P95 низкий

```

### Архитектура

```text

один общий HNSW

tenant_id в metadata

глобальный ANN top 100

→ post-filter tenant_id

```

Один крупный tenant занимал 85% vectors.

### Что происходило

ANN возвращал в основном records крупного tenant-а. После filter маленькому tenant оставалось 0–2 records.

Модель считала это отсутствием знаний и отвечала из prior knowledge.

### Почему monitoring не заметил

- HTTP 200;

- низкая latency;

- index технически работал;

- не было metric `results_after_filter`;

- не было eval-среза по tenant size.

### Исправление

1. Integrated tenant filtering.

2. Payload/scalar index.

3. Exact scan или sub-index для маленьких tenants.

4. Dedicated shard для крупного tenant-а.

5. Oversampling только как дополнительная мера.

6. Метрики:

   ```text

   requested_k

   candidates_before_filter

   results_after_filter

   ```

7. Eval slices по размерам tenants.

8. Abstention при недостатке evidence.

9. Tiered multitenancy.

10. Filter policy version в trace.

### Вывод

Глобальный ANN + post-filter может быть быстрым и безопасным, но бесполезным по полноте для маленьких partitions. Фильтрация и multitenancy — часть физической архитектуры индекса.

---

## Что упускают на Middle, но обязаны знать на Senior

1. Vector DB — candidate generator, а не knowledge oracle.

2. Exact KNN нужен для оценки ANN.

3. ANN Recall и business relevance — разные метрики.

4. Post-filter разрушает полноту.

5. Маленький filtered subset иногда выгоднее искать exact.

6. Equal dimensions не означают compatible embeddings.

7. Score direction зависит от backend.

8. Hybrid search часто важнее чистой ANN-скорости.

9. Sharding key должен соответствовать query pattern.

10. Несколько nodes не означают автоматическую replication.

11. Replication не заменяет backup.

12. Rebuild должен быть рассчитан по времени и стоимости.

13. Small и large tenants требуют разных стратегий.

14. Spring AI `VectorStore` не скрывает consistency/index semantics.

15. Embedding migration — полноценная data migration.

---

## Типичные ошибки

### 1. Выбор по маркетинговому benchmark

Нет собственных filters и distribution.

### 2. Измеряется только latency

Recall неизвестен.

### 3. Один index на каждого пользователя

Control-plane overhead.

### 4. Shared index без tenant-aware retrieval

Плохой recall и security risk.

### 5. Post-filter для ACL

Неверная trust boundary и меньше K.

### 6. Смена embedding model in-place

Смешение spaces.

### 7. Репликация вместо backup

Ошибки реплицируются.

### 8. Нет restore drill

Backup не доказан.

### 9. Raw vectors в logs

Чувствительные и огромные данные.

### 10. Универсальный threshold

Не откалиброван.

### 11. Основной OLTP PostgreSQL перегружен HNSW

Vector workload влияет на транзакции.

### 12. Framework abstraction считается полной portability

Backend semantics различаются.

## Практика руками

1. Реализуй exact cosine search в Java.

2. Создай pgvector table.

3. Выполни exact KNN.

4. Построй HNSW.

5. Измерь ANN Recall@10.

6. Измени `ef_search`.

7. Построй IVFFlat.

8. Настрой lists/probes.

9. Сравни HNSW и IVFFlat.

10. Добавь tenant B-tree index.

11. Протестируй filters 50%, 1%, 0.01%.

12. Включи iterative scans.

13. Сравни pre/integrated/post-filter.

14. Реализуй hybrid BM25 + dense.

15. Объедини через RRF.

16. Добавь reranker.

17. Разверни Qdrant.

18. Создай payload index.

19. Добавь named vectors.

20. Настрой tenant index.

21. Создай shards и replicas.

22. Сними snapshot.

23. Восстанови snapshot.

24. Разверни Weaviate.

25. Сравни flat, HNSW и dynamic.

26. Настрой multitenancy.

27. Проверь consistency.

28. Разверни Milvus Standalone.

29. Сравни FLAT, IVF и HNSW.

30. Проверь consistency levels.

31. Создай Pinecone serverless index.

32. Раздели tenants по namespaces.

33. Проверь metadata filters.

34. Создай OpenSearch hybrid query.

35. Протестируй restrictive post-filter.

36. Подключи Spring AI `VectorStore`.

37. Создай backend-neutral port.

38. Напиши contract tests для двух backends.

39. Проверь score semantics.

40. Создай ingestion state machine.

41. Реализуй idempotent upsert.

42. Реализуй source delete.

43. Построй index v2.

44. Проведи shadow retrieval.

45. Настрой OpenTelemetry.

46. Сделай dashboard index health.

47. Рассчитай storage с RF=2.

48. Проведи restore drill.

49. Смоделируй отказ node.

50. Проведи filtered-recall incident drill.

---

## Вопросы на собеседовании

1. Что такое vector database?

2. Exact KNN vs ANN?

3. Как устроен HNSW?

4. HNSW vs IVFFlat?

5. Как filters взаимодействуют с ANN?

6. Как спроектировать multitenancy?

7. Replication vs backup?

8. Как оценивать качество vector search?

9. Когда выбрать pgvector, а когда отдельную БД?

10. Как мигрировать embedding model без простоя?

---

## 50 дополнительных вопросов

1. Что хранит vector database кроме vector?

2. Чем vector index отличается от vector store?

3. Когда достаточно embedded library?

4. Что такое exact KNN?

5. Почему нужен exact baseline?

6. Что такое ANN?

7. Что измеряет ANN Recall@K?

8. Как работает HNSW?

9. Что делает `M`?

10. Что делает `efConstruction`?

11. Что делает `efSearch`?

12. Как работает IVF?

13. Что такое IVFFlat?

14. Что такое Product Quantization?

15. Когда нужен DiskANN?

16. Что даёт scalar quantization?

17. Какие distance metrics бывают?

18. Почему score не probability?

19. Что такое pre-filter?

20. Что такое integrated filter?

21. Почему post-filter возвращает меньше K?

22. Зачем payload/scalar indexes?

23. Как селективность влияет на search plan?

24. Что такое hybrid search?

25. Что такое RRF?

26. Зачем нужен reranker?

27. Что такое range search?

28. Как устроен write path?

29. Когда запись становится searchable?

30. Что такое segment?

31. Как выбрать sharding key?

32. Почему слишком много shards плохо?

33. Что даёт replication factor?

34. Почему replication не backup?

35. Что такое read-your-write?

36. Какие consistency levels бывают?

37. Collection-per-tenant или shared?

38. Что такое tiered multitenancy?

39. Как изолировать hot tenant?

40. Какие security controls нужны?

41. Почему vectors чувствительны?

42. Как восстанавливать vector index?

43. Что проверять в restore drill?

44. Как выполнять embedding migration?

45. Что такое dual write?

46. Как рассчитать storage?

47. Как benchmark-ить filters?

48. Какие metrics собирать?

49. Что скрывает Spring AI `VectorStore`?

50. Как расследовать падение retrieval quality без ошибок?

---

## Шпаргалка на 30 секунд

- Vector DB хранит ID, vector, metadata и иногда content.

- Exact KNN — baseline.

- ANN ускоряет поиск ценой recall.

- HNSW — graph, быстрый query, много RAM.

- IVF — clusters/lists/probes.

- Quantization уменьшает memory ценой точности.

- Score не probability.

- ACL filter выполняется до LLM.

- Post-filter может вернуть меньше K.

- Hybrid search нужен для exact terms.

- Reranker повышает precision.

- Sharding выбирается по query pattern.

- Replication повышает availability.

- Backup защищает от удаления/corruption.

- Multitenancy: shared, namespace, dedicated, tiered.

- Equal dimensions не означают compatible embeddings.

- Migration: v2 → eval → shadow → canary → switch.

- Измеряй Recall@K и P95 одновременно.

- Spring AI API переносим, backend semantics — нет.

- Выбирай БД по workload, а не по рекламе.

---

## Что читать дальше

1. [pgvector](https://github.com/pgvector/pgvector) — exact, HNSW, IVFFlat, filters и iterative scans.

2. [Qdrant Documentation](https://qdrant.tech/documentation/) — collections, payload, filters, hybrid и operations.

3. [Qdrant Distributed Deployment](https://qdrant.tech/documentation/distributed_deployment/) — shards, replicas и Raft.

4. [Qdrant Multitenancy](https://qdrant.tech/documentation/manage-data/multitenancy/) — shared, dedicated и tiered tenants.

5. [Weaviate Vector Index](https://docs.weaviate.io/weaviate/concepts/vector-index) — flat, HNSW и dynamic.

6. [Weaviate Consistency](https://docs.weaviate.io/weaviate/concepts/replication-architecture/consistency) — replication и consistency.

7. [Milvus Overview](https://milvus.io/docs/overview.md) — distributed architecture.

8. [Milvus Deployment Options](https://milvus.io/docs/install-overview.md) — Lite, Standalone и Distributed.

9. [Pinecone Architecture](https://docs.pinecone.io/guides/get-started/database-architecture) — serverless architecture.

10. [Pinecone Multitenancy](https://docs.pinecone.io/guides/index-data/implement-multitenancy) — namespace-per-tenant.

11. [OpenSearch Vector Search](https://docs.opensearch.org/latest/vector-search/) — ANN, filters и hybrid.

12. [Elasticsearch Vector Search](https://www.elastic.co/docs/solutions/search/vector) — dense/sparse и hybrid.

13. [Spring AI Vector Databases](https://docs.spring.io/spring-ai/reference/api/vectordbs.html) — `VectorStore` integrations.

14. [Spring AI PGvector](https://docs.spring.io/spring-ai/reference/api/vectordbs/pgvector.html) — Spring configuration.

---

## Недостающие смежные темы

- [[14_AI_Engineering/AI Engineering Master Map|AI Engineering Master Map]] — полная AI-архитектура.

- [[14_AI_Engineering/Embeddings|Embeddings]] — vector spaces и metrics.

- [[14_AI_Engineering/RAG|RAG]] — ingestion и grounding.

- [[14_AI_Engineering/Embeddings|Semantic Search]] — relevance.

- [[14_AI_Engineering/RAG|Hybrid Search]] — BM25, dense и fusion.

- [[14_AI_Engineering/Vector Databases|PostgreSQL pgvector]] — SQL, HNSW и IVFFlat.

- [[14_AI_Engineering/Spring AI|Spring AI]] — `VectorStore` и RAG.

- [[14_AI_Engineering/Spring AI|LangChain4j]] — embedding stores.

- [[14_AI_Engineering/AI Observability|AI Observability]] — retrieval telemetry.

- [[14_AI_Engineering/AI Engineering Master Map|LLM Evals]] — Recall@K, MRR и NDCG.

- [[14_AI_Engineering/AI Engineering Master Map|AI Security]] — tenant isolation и poisoning.

- Database Internals — WAL, indexes, compaction.

- Distributed Systems — partitions и failures.

- Sharding Replication Consistency — distributed data.

- [[12_Observability_Production/OpenTelemetry|OpenTelemetry]] — metrics и traces.

- Kubernetes Storage — stateful workloads.

- [[12_Observability_Production/Production Debugging Master Map|Production Debugging Master Map]] — расследование failures.
