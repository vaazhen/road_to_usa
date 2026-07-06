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

  - "[[14_AI_Engineering/RAG|RAG Master Map]]"

  - "[[14_AI_Engineering/Vector Databases|PostgreSQL pgvector]]"

  - "[[14_AI_Engineering/Spring AI|Spring AI]]"

  - "[[14_AI_Engineering/Spring AI|LangChain4j]]"

  - "[[14_AI_Engineering/AI Observability|AI Observability]]"

  - "[[14_AI_Engineering/AI Engineering Master Map|LLM Evals]]"

  - "[[14_AI_Engineering/AI Engineering Master Map|Context Engineering]]"

  - "[[14_AI_Engineering/Vector Databases|Vector Databases]]"

  - "[[14_AI_Engineering/RAG|Hybrid Search]]"

  - "[[14_AI_Engineering/Embeddings|Semantic Search]]"

  - "Recommendation Systems"

  - "[[14_AI_Engineering/AI Engineering Master Map|AI Security]]"

  - "[[12_Observability_Production/OpenTelemetry|OpenTelemetry]]"

---

# Embeddings

## TL;DR

Embedding — это числовой вектор, который представляет содержимое объекта в learned vector space.

```text

text

image

audio

video

code

product

user

→ embedding model

→ [0.018, -0.104, 0.331, ...]

```

Идея:

```text

семантически связанные объекты

→ находятся ближе в vector space



несвязанные объекты

→ находятся дальше

```

Embeddings применяются для:

- semantic search;

- RAG retrieval;

- recommendations;

- clustering;

- classification;

- deduplication;

- anomaly detection;

- code search;

- cross-modal search.

Production pipeline:

```text

source

→ normalize

→ chunk

→ embed

→ store vector + metadata + version

→ build exact/ANN index



query

→ normalize/task prefix

→ embed with compatible model

→ authorization filter

→ nearest-neighbor retrieval

→ rerank

→ evaluate recall

```

Главные правила:

1. Query и indexed objects должны находиться в **совместимом embedding space**.

2. Смена embedding model или dimensions — это data migration.

3. Similarity score не имеет универсального порога между моделями и datasets.

4. Начинать нужно с exact search baseline.

5. Approximate nearest neighbor ускоряет поиск ценой recall.

6. Metadata и tenant authorization применяются до передачи результата модели.

7. Chunking и input formatting могут влиять сильнее выбора vector database.

8. Query и document могут требовать разных prefixes/task types.

9. Embedding vector не является безопасным публичным surrogate исходного текста.

10. Quality измеряется на representative retrieval dataset: Recall@K, MRR, NDCG.

11. HNSW/IVFFlat parameters выбираются experiment-ом, а не копированием defaults.

12. В RAG retrieval нужно оценивать отдельно от generation.

Ключевой mental model:

```text

Embedding не хранит ответ.

Embedding позволяет быстро найти объекты,

которые model считает близкими по изученному признаку.

```

---

## Mental model

Представь карту города.

Каждый документ получает координаты:

```text

document A → point A

document B → point B

query      → point Q

```

Поиск возвращает точки рядом с `Q`.

Но embedding space:

- не двумерный, а обычно содержит сотни или тысячи dimensions;

- оси не имеют простого human-readable значения;

- обучен на статистических relationships;

- зависит от model, training objective и input formatting;

- не гарантирует factual equivalence;

- не понимает authorization;

- может объединять тексты, похожие по теме, но противоположные по смыслу.

Пример:

```text

"Java virtual threads improve concurrency"

"Java virtual threads do not improve CPU parallelism"

```

Оба текста могут быть близкими, потому что относятся к одной теме.

Поэтому nearest neighbor означает:

```text

model-estimated relatedness

```

а не:

```text

same fact

same answer

same policy

same tenant

```

> [!warning] Senior-формулировка

> Embedding space — learned index of similarity, а не truth database и не deterministic business rule engine.

---

## Что такое vector

Vector:

```text

x = [x1, x2, x3, ..., xd]

```

где:

```text

d = dimensionality

```

Пример:

```text

[0.12, -0.08, 0.43, 0.01]

```

Это 4-dimensional vector.

Real embedding:

```text

hundreds or thousands of floating-point values

```

Каждая coordinate отдельно обычно не интерпретируется как:

```text

coordinate 17 = Java

coordinate 82 = positive sentiment

```

Meaning распределён между dimensions.

---

## Dense vs sparse embeddings

### Dense vector

Большинство elements ненулевые:

```text

[0.14, -0.08, 0.33, 0.07, ...]

```

Neural embedding models обычно производят dense vectors.

Преимущества:

- semantic matching;

- paraphrases;

- multilingual relationships;

- compact representation относительно vocabulary-size sparse vector.

---

### Sparse vector

Большинство elements равны zero.

Концептуально:

```text

term or learned feature → weight

```

Классический lexical representation:

```text

BM25 / TF-IDF

```

Modern learned sparse retrieval тоже существует.

Преимущества:

- exact terms;

- identifiers;

- rare words;

- explainable matching;

- lexical precision.

---

### Hybrid search

```text

dense semantic retrieval

+

sparse lexical retrieval

→ fusion/reranking

```

Для enterprise search часто лучше pure dense:

```text

error code ORA-01555

SKU AB-991

method getByExternalId

regulation article 17.4

```

Exact token может быть критичнее semantics.

---

## Contextual embeddings

Одинаковое слово в разных contexts:

```text

bank approved the loan

sat on the river bank

```

получает representation, зависящее от surrounding text.

Sentence/document embedding model агрегирует token-level information в один fixed-size vector.

Pooling strategies могут включать:

- special token output;

- mean pooling;

- weighted pooling;

- provider-specific learned aggregation.

Application не должна предполагать pooling implementation без model documentation.

---

## Symmetric vs asymmetric tasks

### Symmetric similarity

Сравниваются objects одного типа:

```text

duplicate question ↔ duplicate question

product ↔ similar product

sentence ↔ paraphrase

```

Обе стороны имеют одинаковую semantic role.

---

### Asymmetric retrieval

Стороны разные:

```text

short query ↔ long document

question ↔ answer passage

bug description ↔ code symbol

user need ↔ product description

```

Model может требовать:

```text

query prefix

document prefix

task type

different input fields

```

Пример concept:

```text

query:

task: question answering | query: How does optimistic locking work?



document:

title: JPA locking | text: Optimistic locking uses a version column...

```

Нельзя автоматически считать, что одинаковое formatting query/document оптимально для любого model.

---

## Input formatting

Embedding input может включать:

```text

title

body

section

document type

language

task instruction

code signature

class/package

selected metadata

```

Пример document:

```text

title: Spring Transactions

section: Rollback Rules

text: By default, runtime exceptions trigger rollback...

```

Пример code:

```text

language: java

symbol: OrderService.cancel

file: src/main/java/.../OrderService.java

code:

...

```

---

### Не добавлять всё metadata

Плохо:

```text

tenant_id

database primary key

ingestion timestamp

internal ACL JSON

source path

full metadata map

```

в embedding text без eval.

Это может:

- размыть semantics;

- повысить token cost;

- случайно создавать similarity по irrelevant IDs;

- раскрыть sensitive data provider-у.

Хранить operational metadata рядом с vector и применять как filter.

---

## Input normalization

Possible normalization:

```text

Unicode normalization

whitespace cleanup

boilerplate removal

header/footer removal

HTML extraction

stable line endings

language-aware preprocessing

```

Не следует автоматически:

- lowercase everything;

- remove punctuation;

- remove stop words;

- stem text.

Neural model обучен на natural input и может использовать casing/punctuation.

---

### Empty input

Empty/whitespace-only text:

```text

не embed

```

Создать validation:

```java

if (text == null || text.isBlank()) {

    throw new IllegalArgumentException("Embedding input must not be blank");

}

```

Provider APIs могут reject empty input, но application должна отфильтровать раньше.

---

## Token limits

Embedding model имеет maximum input length.

Long document нужно:

```text

chunk

summarize selectively

or use model with adequate input

```

Нельзя:

```text

truncate end silently

```

Critical information может находиться в конце.

Store:

```text

original token count

truncated flag

chunk boundaries

tokenizer/model version

```

---

## Batch embeddings

Embedding APIs обычно позволяют передать несколько inputs в одном request.

Benefits:

- fewer network round trips;

- better throughput;

- lower per-request overhead.

Limits:

- maximum inputs;

- maximum aggregate tokens;

- request body size;

- rate limits;

- timeout;

- provider-specific batch semantics.

---

### Batch builder

```java

public final class EmbeddingBatcher {



    public List<List<String>> partition(

            List<String> inputs,

            int maxItems,

            int maxEstimatedTokens

    ) {

        // Stable batching by both item count and token estimate.

        throw new UnsupportedOperationException("example");

    }

}

```

Не batching только по item count:

```text

100 short strings

≠

100 full documents

```

---

### Preserve order

Provider response обычно содержит index/order.

Map result by explicit stable item ID:

```text

chunk ID

input index

content hash

```

Не полагаться на async completion order.

---

## Embedding dimensions

Dimension влияет на:

- storage;

- index size;

- memory;

- network payload;

- distance compute;

- potentially quality.

Raw float32 storage:

```text

approximately dimensions × 4 bytes

```

For one million vectors:

```text

1536 × 4 × 1,000,000

≈ 6.1 GB raw vector values

```

без row/index overhead.

---

### More dimensions ≠ automatically better

Quality зависит от:

```text

training data

objective

model architecture

dimension

domain

language

task

input formatting

```

768-dimensional model может outperform 1536-dimensional model на конкретной задаче.

Benchmark own corpus.

---

### Dimension reduction

Options:

- provider-supported `dimensions`;

- Matryoshka-compatible truncation;

- PCA;

- random projection;

- subvector indexing;

- quantization.

Provider-supported dimension parameter предпочтительнее manual slicing, если model специально обучена для этого.

Manual truncation normal embeddings:

```text

может разрушить geometry

```

---

### Normalize after manual truncation

Если model output был unit normalized, после slicing norm меняется.

```java

static float[] normalize(float[] vector) {

    double sum = 0.0;

    for (float value : vector) {

        sum += value * value;

    }



    double norm = Math.sqrt(sum);

    if (norm == 0.0) {

        return vector.clone();

    }



    float[] result = new float[vector.length];

    for (int i = 0; i < vector.length; i++) {

        result[i] = (float) (vector[i] / norm);

    }

    return result;

}

```

Но manual truncation допустима только если model documentation/training supports it or eval proves acceptable behavior.

---

## Similarity mathematics

### Dot product

```text

a · b = Σ(ai × bi)

```

Java:

```java

static double dot(float[] a, float[] b) {

    requireSameDimension(a, b);



    double result = 0.0;

    for (int i = 0; i < a.length; i++) {

        result += (double) a[i] * b[i];

    }

    return result;

}

```

Dot product зависит от:

- direction;

- magnitude.

Для unit-normalized vectors равен cosine similarity.

---

### L2 norm

```text

||a||₂ = sqrt(Σ ai²)

```

---

### Cosine similarity

```text

cos(a,b) = (a · b) / (||a|| × ||b||)

```

Range conceptually:

```text

-1 to 1

```

для arbitrary real vectors.

Higher:

```text

more aligned

```

Cosine distance часто:

```text

1 - cosine similarity

```

---

### Java cosine

```java

static double cosineSimilarity(float[] a, float[] b) {

    requireSameDimension(a, b);



    double dot = 0.0;

    double normA = 0.0;

    double normB = 0.0;



    for (int i = 0; i < a.length; i++) {

        dot += (double) a[i] * b[i];

        normA += (double) a[i] * a[i];

        normB += (double) b[i] * b[i];

    }



    if (normA == 0.0 || normB == 0.0) {

        throw new IllegalArgumentException("Zero vector has undefined cosine");

    }



    return dot / (Math.sqrt(normA) * Math.sqrt(normB));

}

```

---

### Euclidean distance

```text

L2(a,b) = sqrt(Σ(ai - bi)²)

```

Lower distance:

```text

closer

```

For unit vectors, cosine and Euclidean ranking are monotonically related.

But do not generalize to models that are not normalized.

---

### Manhattan distance

```text

L1(a,b) = Σ|ai - bi|

```

Less common for text embeddings, but supported by some vector stores.

---

### Inner product

Database may expose negative inner product operator to allow ascending index scan.

Read exact operator semantics.

In pgvector:

```text

<#> = negative inner product

```

because PostgreSQL index scans use ascending ordering.

---

## Normalization

Unit normalization:

```text

v_normalized = v / ||v||

```

Benefits:

- cosine becomes dot product;

- magnitude removed;

- some indexing/comparison simpler.

But:

```text

не нормализовать blindly

```

Some models encode useful information in magnitude or prescribe specific metric.

Use provider/model guidance.

---

### Verify norm

```java

static double l2Norm(float[] vector) {

    double sum = 0.0;

    for (float value : vector) {

        sum += (double) value * value;

    }

    return Math.sqrt(sum);

}

```

Sample production vectors and monitor:

```text

dimension

finite values

norm distribution

```

Do not log vectors.

---

## Score semantics

Similarity score:

```text

не probability

```

`0.82` не означает:

```text

82% correct

```

Threshold depends on:

- model;

- metric;

- domain;

- query/document formatting;

- negatives;

- chunk size;

- language;

- index approximation.

Choose threshold using validation dataset.

---

### Threshold selection

Dataset:

```text

query

candidate

relevant true/false

```

Evaluate:

- precision;

- recall;

- F1;

- false acceptance;

- false rejection.

High-risk deduplication may require high precision.

RAG retrieval may prefer higher recall, followed by reranking.

---

## Nearest neighbor search

Given query vector `q`, find:

```text

K vectors with minimum distance

```

Exact:

```text

compare against every vector

```

Approximate:

```text

search specialized index

```

---

### Exact KNN

Benefits:

- perfect recall;

- correct baseline;

- simple;

- useful for smaller datasets;

- validates ANN configuration.

Cost grows with:

```text

number of vectors × dimension

```

Always compare ANN results against exact ground truth on representative queries.

---

## Approximate nearest neighbors

ANN trades:

```text

recall

for

latency and throughput

```

Important:

```text

after adding ANN index, result set can differ

```

This is expected.

Measure:

```text

Recall@K ANN vs exact

P95 latency

QPS

memory

index build time

insert/update cost

```

---

## HNSW

Hierarchical Navigable Small World builds a multilayer graph.

General characteristics:

- strong query speed/recall;

- no training phase;

- index can be built without pre-existing data in pgvector;

- slower build;

- more memory;

- insert cost;

- tunable search breadth.

Parameters conceptually:

```text

M

efConstruction

efSearch

```

---

### HNSW trade-offs

Higher `M`:

- more graph edges;

- more memory;

- potentially better recall;

- slower build/insert.

Higher `efConstruction`:

- better graph;

- slower build.

Higher `efSearch`:

- better recall;

- slower query.

Do not tune one query only.

---

## IVFFlat

IVFFlat:

1. clusters vectors into lists;

2. query probes selected lists;

3. compares vectors inside them.

Characteristics:

- training/clustering step;

- index should be built with representative data;

- faster build and less memory than HNSW in common pgvector guidance;

- query quality depends strongly on lists/probes;

- lower speed-recall trade-off than HNSW in many cases.

---

### IVFFlat parameters

```text

lists

probes

```

More lists:

- finer partition;

- more build complexity;

- query needs suitable probes.

More probes:

- higher recall;

- slower search.

At extreme probes, planner may prefer exact scan.

---

## Filtering and ANN

Query:

```sql

SELECT *

FROM chunk

WHERE tenant_id = :tenant

ORDER BY embedding <=> :query

LIMIT 10;

```

With ANN, implementation may scan approximate candidates then apply filter.

Problem:

```text

top ANN candidates belong to other tenants/categories

→ filter removes them

→ fewer than K results or low recall

```

Solutions:

- B-tree index on filter columns;

- partial vector index;

- partitioning;

- iterative scans;

- increase search breadth;

- exact search for highly selective filter;

- separate index/collection per security boundary where justified.

---

### Security rule

Authorization filter must be part of retrieval query.

Never:

```text

global top K

→ send to model

→ ask model not to reveal unauthorized chunks

```

Never even retrieve unauthorized content into application context if avoidable.

---

## Hybrid search

Dense query:

```text

semantic intent

```

Lexical query:

```text

exact token

```

Fusion methods:

- Reciprocal Rank Fusion;

- weighted score normalization;

- cross-encoder reranking;

- learned ranker.

---

### Reciprocal Rank Fusion

Concept:

```text

score(d) = Σ 1 / (k + rank_i(d))

```

Benefits:

- combines rankings without directly comparing incompatible raw scores;

- robust baseline.

Parameter `k` controls rank impact.

Evaluate on own dataset.

---

## Reranking

Two-stage retrieval:

```text

fast retriever top 50

→ expensive reranker

→ top 5

```

Reranker may be:

- cross-encoder;

- LLM grader;

- provider rerank model;

- business rules;

- freshness/authority weighting.

Retrieval embedding finds broad candidates.

Reranker improves ordering with deeper query-document interaction.

---

## Chunking

Embedding a whole large document into one vector loses local specificity.

Chunking options:

- fixed tokens;

- paragraph;

- heading-aware;

- semantic;

- code symbol;

- table-aware;

- parent-child;

- sliding overlap.

---

### Chunk size trade-off

Small:

- precise match;

- more vectors;

- context fragmentation;

- less surrounding evidence.

Large:

- more context;

- fewer vectors;

- diluted semantics;

- higher token cost;

- lower exact passage precision.

---

### Parent-child retrieval

Index small child chunk.

Return larger parent section.

```text

child vector

→ precise search

→ parent content

→ coherent generation context

```

Store:

```text

child_id

parent_id

document_id

section

position

```

---

### Overlap

Overlap can preserve cross-boundary sentences.

Too much overlap:

- duplicate results;

- storage cost;

- repetitive RAG context;

- inflated recall metrics if duplicates count.

Deduplicate/merge adjacent results after retrieval.

---

## Title and context enrichment

Embedding:

```text

raw paragraph only

```

may lose context.

Better:

```text

document title

section heading

paragraph

```

But repeated boilerplate titles can dominate similarity.

Evaluate alternatives.

---

## Multilingual embeddings

Multilingual model can map languages into shared space:

```text

"dog"

"собака"

"Hund"

```

nearby.

Need evaluate:

- query language;

- document language;

- cross-language retrieval;

- transliteration;

- mixed-language;

- domain terminology.

General benchmark score does not guarantee Russian/domain performance.

---

## Multimodal embeddings

Multimodal model maps:

```text

text

image

audio

video

PDF/document

```

into compatible space.

Use cases:

- text query → image;

- image → similar product;

- audio → matching text/topic;

- video frame/content search;

- document cross-modal retrieval.

Challenges:

- input aggregation;

- modality-specific preprocessing;

- temporal segmentation;

- image resolution;

- audio duration;

- model/version compatibility;

- larger cost and payload;

- evaluation.

---

## Code embeddings

Code search requires representation of:

```text

symbol name

signature

doc/comments

body

file/package

language

```

Query:

```text

"find code that retries optimistic lock conflicts"

```

Candidates:

```text

Java methods/classes

```

Chunk by symbol, not arbitrary text size where possible.

---

### Generated/duplicate code

Filter:

- build output;

- vendored code;

- generated sources;

- test fixtures;

- minified files;

- lock files.

Otherwise search results become noisy.

---

## Classification using embeddings

Zero/few-shot nearest-label classification:

1. embed label descriptions/examples;

2. embed input;

3. nearest label.

Useful baseline.

But for high-stakes classification:

- calibrate threshold;

- use multiple prototypes;

- evaluate class imbalance;

- add abstention;

- compare supervised classifier/fine-tuning.

---

## Clustering

Embeddings can feed:

- k-means;

- hierarchical clustering;

- DBSCAN/HDBSCAN;

- visualization.

Cautions:

- distance concentration in high dimensions;

- cluster count;

- normalization;

- projection artifacts;

- model-specific geometry.

---

## Visualization

t-SNE/UMAP/PCA transforms vectors to 2D/3D.

Useful for exploration.

Not proof that original vector space has exact visible clusters.

Projection can:

- distort distances;

- create apparent clusters;

- depend on random seed/parameters.

Do not derive production thresholds from a pretty 2D plot.

---

## Recommendations

Content-based recommendation:

```text

user/item history embeddings

→ aggregate profile

→ nearest items

```

Simple profile:

```text

mean of liked item vectors

```

Problems:

- multiple interests collapse;

- popularity;

- recency;

- negative preference;

- cold start;

- feedback loops.

Production recommendation usually combines embeddings with behavioral ranking/business constraints.

---

## Deduplication

Near-duplicate pipeline:

```text

embed

→ nearest candidates

→ high threshold

→ deterministic/LLM verification

```

Do not merge based only on vector similarity.

Examples with same topic but different facts may be close.

---

## Anomaly detection

Compute distance from:

- centroid;

- nearest cluster;

- known normal examples.

Anomaly means unusual in embedding space, not malicious or invalid.

Calibrate by class/domain.

---

## Model selection

Evaluate candidates on actual task.

Matrix:

| Dimension   | Question                        |
| ----------- | ------------------------------- |
| Modality    | Text only or multimodal?        |
| Language    | Russian/cross-language quality? |
| Domain      | Legal, code, medical, products? |
| Task        | Symmetric or query-document?    |
| Dimension   | Storage/index compatibility?    |
| Input limit | Fits chunks?                    |
| Throughput  | Batch and latency?              |
| Privacy     | Hosted or local?                |
| Lifecycle   | Stable snapshot/deprecation?    |
| Cost        | Ingestion and query volume?     |

---

### Current examples as of July 2026

Examples, not universal recommendations:

- OpenAI `text-embedding-3-small` and `text-embedding-3-large` for text embeddings;

- Google `gemini-embedding-001` for text and `gemini-embedding-2` for multimodal embedding workflows;

- local sentence-transformer/ONNX models through Java/Spring AI;

- cloud/provider-specific embedding models.

Always verify current model lifecycle and benchmark.

---

## Query and document compatibility

Do not mix:

```text

documents embedded with model A

query embedded with model B

```

Even if dimensions equal.

Equal vector length does not mean same space.

Also incompatible:

```text

same model but different input tasks/prefix contract

same model with different dimensions

different normalization strategy

different model revision

```

---

## Versioning schema

Store:

```text

embedding_provider

embedding_model

embedding_revision

embedding_dimensions

embedding_task

normalization

preprocessor_version

chunker_version

content_hash

source_version

created_at

```

Example:

```sql

embedding_model text NOT NULL,

embedding_dimensions integer NOT NULL,

chunker_version text NOT NULL,

content_hash text NOT NULL

```

---

## Re-embedding migration

```mermaid

flowchart TD

  A[Existing index v1] --> B[Create v2 storage]

  B --> C[Backfill changed content]

  C --> D[Dual query or shadow]

  D --> E[Offline retrieval eval]

  E --> F[Canary]

  F --> G[Switch read alias]

  G --> H[Delete v1 later]

```

---

### Do not update in place blindly

Changing vectors in same column/index:

- mixed spaces during backfill;

- incorrect search;

- difficult rollback;

- index churn;

- unavailable exact comparison.

Prefer:

- separate table/column/index;

- versioned collection;

- alias/switch;

- dual-read evaluation.

---

### Content hash

```text

hash(normalized embedding input)

```

If unchanged:

```text

reuse embedding

```

Cache key must include:

```text

model

revision

dimensions

task/prefix

preprocessor

content hash

```

---

## Incremental ingestion

Events:

```text

document created

document updated

document deleted

permission changed

```

Pipeline must handle:

- idempotency;

- retries;

- out-of-order events;

- tombstones;

- source version;

- partial failures;

- index freshness.

---

### Delete semantics

Deleting source must remove:

- chunks;

- vectors;

- cache;

- search result references;

- derived summaries where required.

Vector store is part of data lifecycle and privacy deletion.

---

## Embedding API reliability

Handle:

- 429;

- timeout;

- provider 5xx;

- invalid input;

- token limit;

- batch partial failure;

- malformed/incorrect dimension;

- non-finite values;

- model unavailable.

Use:

- bounded retries;

- exponential backoff + jitter;

- idempotent work item;

- DLQ;

- progress checkpoint;

- rate limiter.

---

## Ingestion architecture

```mermaid

flowchart LR

  A[Source change] --> B[Ingestion queue]

  B --> C[Parser]

  C --> D[Chunker]

  D --> E[Embedding batcher]

  E --> F[Embedding API]

  F --> G[Validator]

  G --> H[Vector store]

  H --> I[Index version ready]

```

Separate ingestion from online query path.

---

## Query architecture

```mermaid

flowchart LR

  A[User query] --> B[Authorize]

  B --> C[Normalize and classify]

  C --> D[Embed query]

  D --> E[Vector search with filters]

  E --> F[Rerank]

  F --> G[Threshold and dedupe]

  G --> H[Return retrieval context]

```

---

## PostgreSQL pgvector

Enable:

```sql

CREATE EXTENSION IF NOT EXISTS vector;

```

Table:

```sql

CREATE TABLE knowledge_chunk (

    id uuid PRIMARY KEY,

    tenant_id uuid NOT NULL,

    document_id uuid NOT NULL,

    chunk_index integer NOT NULL,

    content text NOT NULL,

    embedding vector(1536) NOT NULL,

    embedding_model text NOT NULL,

    chunker_version text NOT NULL,

    source_version text NOT NULL,

    content_hash text NOT NULL,

    created_at timestamptz NOT NULL

);

```

Dimension is an example and must match chosen model configuration.

---

### Exact cosine search

pgvector cosine distance operator:

```text

<=>

```

Query:

```sql

SELECT

    id,

    document_id,

    content,

    embedding <=> CAST(:queryVector AS vector) AS distance

FROM knowledge_chunk

WHERE tenant_id = :tenantId

ORDER BY embedding <=> CAST(:queryVector AS vector)

LIMIT :limit;

```

Similarity if needed:

```sql

1 - (embedding <=> :query)

```

---

### HNSW index

```sql

CREATE INDEX knowledge_chunk_embedding_hnsw

ON knowledge_chunk

USING hnsw (embedding vector_cosine_ops);

```

Query tuning for one transaction:

```sql

BEGIN;

SET LOCAL hnsw.ef_search = 100;



SELECT ...

ORDER BY embedding <=> :query

LIMIT 10;



COMMIT;

```

Higher `ef_search` usually improves recall at query cost.

---

### IVFFlat index

```sql

CREATE INDEX knowledge_chunk_embedding_ivf

ON knowledge_chunk

USING ivfflat (embedding vector_cosine_ops)

WITH (lists = 100);

```

Query:

```sql

BEGIN;

SET LOCAL ivfflat.probes = 10;



SELECT ...

ORDER BY embedding <=> :query

LIMIT 10;



COMMIT;

```

Build after representative data exists.

---

### pgvector dimension nuance

Current pgvector supports storing higher-dimensional vectors, but indexed `vector` HNSW/IVFFlat operations have lower dimension limits than the raw type.

Options for larger dimensions include:

- provider dimension reduction;

- `halfvec`;

- half-precision indexing;

- binary quantization;

- subvector index + rerank;

- dimensionality reduction.

Do not discover this only after embedding millions of 3072-dimensional rows.

---

### Half precision

Store/index half precision to reduce memory/storage.

Trade-off:

```text

smaller

faster potential

vs

precision loss

```

Evaluate recall against float baseline.

---

### Binary quantization

Pipeline:

```text

binary approximate candidate search

→ rerank candidates using original float vectors

```

Useful at scale, but not a drop-in replacement without eval.

---

### Filtering

Index tenant/filter columns:

```sql

CREATE INDEX knowledge_chunk_tenant_idx

ON knowledge_chunk (tenant_id);

```

For few fixed partitions/categories, partial vector indexes can help.

For large tenant counts, per-tenant vector index is usually impractical; evaluate partitioning and shared ANN with secure filters.

---

## Spring AI

Spring AI exposes `EmbeddingModel`.

Conceptual API:

```java

public interface EmbeddingModel {

    float[] embed(String text);

}

```

Actual interface also supports requests, documents and batches.

---

### Service abstraction

```java

public interface TextEmbedder {

    EmbeddingVector embed(String text);

}

```

```java

public record EmbeddingVector(

        String model,

        int dimensions,

        float[] values

) {

    public EmbeddingVector {

        if (values == null || values.length != dimensions) {

            throw new IllegalArgumentException("Invalid embedding dimension");

        }

        values = values.clone();



        for (float value : values) {

            if (!Float.isFinite(value)) {

                throw new IllegalArgumentException("Embedding contains non-finite value");

            }

        }

    }



    @Override

    public float[] values() {

        return values.clone();

    }

}

```

Do not leak provider response DTO into domain.

---

### Spring AI implementation

```java

@Component

public class SpringAiTextEmbedder implements TextEmbedder {



    private final EmbeddingModel embeddingModel;

    private final EmbeddingProperties properties;



    public SpringAiTextEmbedder(

            EmbeddingModel embeddingModel,

            EmbeddingProperties properties

    ) {

        this.embeddingModel = embeddingModel;

        this.properties = properties;

    }



    @Override

    public EmbeddingVector embed(String text) {

        if (text == null || text.isBlank()) {

            throw new IllegalArgumentException("Text must not be blank");

        }



        float[] vector = embeddingModel.embed(text);



        return new EmbeddingVector(

                properties.model(),

                vector.length,

                vector

        );

    }

}

```

---

### Batch call

Use `EmbeddingRequest`/batch APIs instead of looped individual calls where provider integration supports batching.

Need preserve input-to-output mapping.

---

### `Document`

Spring AI can embed `Document` content and optionally formatted metadata depending on model/integration.

Do not include metadata implicitly without knowing `MetadataMode`/formatted content behavior.

Write test that captures exact text sent to provider/model.

---

## Local ONNX embeddings

Spring AI supports local sentence-transformer embeddings through ONNX-based integration.

Benefits:

- data locality;

- no external API;

- predictable per-request cost;

- offline environment;

- custom/open model.

Costs:

- model artifacts;

- tokenizer/model compatibility;

- CPU/GPU performance;

- batching;

- memory;

- thread safety;

- upgrades;

- quality evaluation.

---

### Local deployment concerns

```text

model download provenance

artifact hash

license

tokenizer files

ONNX runtime native library

architecture compatibility

warm-up

thread pools

memory

```

Pin model revision and artifact checksum.

---

## LangChain4j

Typical embeddings components:

```text

EmbeddingModel

EmbeddingStore

EmbeddingStoreIngestor

ContentRetriever

TextSegment

```

Keep application abstraction independent.

Avoid coupling business logic directly to framework-specific segment/vector classes.

---

## VectorStore abstraction

A vector store is more than storage.

It defines:

- write/upsert;

- delete;

- filters;

- similarity metric;

- threshold;

- top K;

- metadata;

- index behavior.

Framework portability can hide important backend differences:

```text

filter semantics

score direction

normalization

consistency

ANN tuning

transaction support

dimension constraints

```

Test concrete production backend.

---

## Evaluation

### Gold retrieval dataset

```json

{

  "query": "How is optimistic locking detected?",

  "relevantChunkIds": [

    "jpa-locking#optimistic-version"

  ],

  "tags": [

    "java",

    "english",

    "short-query"

  ]

}

```

Need:

- representative queries;

- hard negatives;

- multilingual;

- identifier queries;

- ambiguous;

- long/short;

- authorization scope;

- no train/eval leakage.

---

### Recall@K

```text

Recall@K =

relevant items retrieved in top K

/

all relevant items

```

For one known relevant chunk:

```text

hit in top K → 1

miss → 0

```

Average over queries.

---

### Precision@K

```text

Precision@K =

relevant retrieved items

/

K

```

---

### MRR

Mean Reciprocal Rank:

```text

1 / rank of first relevant result

```

If first relevant at rank 4:

```text

0.25

```

Good for search expecting one primary result.

---

### NDCG

Rewards:

- relevant results;

- higher positions;

- graded relevance.

Useful when multiple results have different relevance levels.

---

### ANN Recall

Compare ANN top K to exact top K:

```text

ANN Recall@K

```

Separate from business relevance.

Two layers:

```text

embedding quality vs labels

ANN quality vs exact vector search

```

---

### End-to-end RAG evaluation

```text

retrieval hit

context relevance

answer correctness

groundedness

citation support

abstention

```

Bad answer can result from:

- relevant chunk not indexed;

- retriever miss;

- reranker demotion;

- context assembly;

- generator ignores source.

---

## Hard negatives

Hard negative:

```text

looks very similar but is not relevant/correct

```

Examples:

- same product, wrong version;

- same law, wrong jurisdiction;

- same method name, different class;

- cancellation policy vs refund policy;

- statement vs negated statement.

They are essential for meaningful embedding evaluation.

---

## Drift

### Corpus drift

New topics/languages/products enter corpus.

Model remains same but retrieval quality changes.

### Query drift

Users change terminology.

### Source drift

Documents updated but index stale.

### Model drift

Provider changes alias/snapshot or you migrate model.

---

### Drift monitoring

Track:

```text

empty retrieval

top score distribution

margin top1-top2

query language

human escalation

retrieval eval slices

index freshness

model/version

```

Score distribution change is signal, not proof.

---

## Observability

Metrics:

```text

embedding_requests

embedding_duration

embedding_tokens

embedding_errors

batch_size

input_tokens

cache_hit

vector_dimension

ingestion_lag

index_build_duration

search_duration

retrieval_empty

```

Dimensions low-cardinality:

```text

model alias

operation query/document

environment

status

```

Do not label metric by:

```text

document ID

query text

tenant ID with huge cardinality

vector hash

```

---

### Trace spans

```text

embedding.generate

vector.search

vector.rerank

ingestion.chunk

index.upsert

```

Attributes:

```text

model

dimensions

batch size

chunker version

index version

top K

filter applied

candidate count

```

No raw vector.

---

## Cost Engineering

Costs:

```text

embedding input tokens

network

storage

ANN index

memory

CPU

re-embedding

backups

replication

reranking

```

Query embeddings may be cheap relative to full corpus ingestion.

But repeated re-embedding due missing cache/versioning is waste.

---

### Capacity estimation

For `N` vectors dimension `d`, float32 raw:

```text

N × d × 4 bytes

```

Add:

- tuple/row overhead;

- metadata;

- index graph/lists;

- WAL;

- replicas;

- backups;

- dead tuples;

- temporary build memory.

---

## Caching

Cache embedding by:

```text

model revision

dimensions

task type

normalized input hash

```

Do not cache only by raw text.

---

### Query cache

Useful for repeated exact queries.

Risks:

- normalization inconsistency;

- model migration;

- sensitive query retention;

- low hit rate;

- stale task prefix.

---

## Security and privacy

Embeddings can leak information through:

- nearest-neighbor probing;

- membership inference;

- inversion/reconstruction research;

- cross-tenant search;

- logs/backups;

- malicious vector insertion.

Treat vectors as derived sensitive data.

---

### Tenant isolation

Controls:

- tenant filter in DB query;

- RLS;

- scoped credentials;

- separate index where required;

- test cross-tenant hard negatives;

- cache key includes tenant/security scope;

- source ACL version.

Do not rely only on post-filtering in Java.

---

### Poisoning

Attacker adds content designed to be retrieved for many queries.

Controls:

- trusted ingestion;

- source authorization;

- content validation;

- anomaly/retrieval monitoring;

- source priority;

- review critical corpus;

- document provenance;

- deletion/rollback.

---

### Vector logging

Never log:

```text

full vector

```

Reasons:

- huge;

- sensitive derived representation;

- cost;

- useless for normal debugging.

Log:

```text

dimension

model

norm

content hash

source ID

```

---

## Failure modes

### Mixed models in one index

Same dimension, incompatible geometry.

### Wrong dimensions

Insert/query fails or results invalid.

### Query/doc formatting mismatch

Retrieval quality collapses silently.

### Threshold copied from tutorial

Poor precision/recall.

### ANN without exact baseline

Cannot know index recall.

### Filters after retrieval

Security/recall bug.

### Whole documents as one vector

Specific passages missed.

### Tiny chunks

Context fragmentation and duplicates.

### Stale vectors

Source changed but hash/version not updated.

### In-place migration

Mixed embedding spaces.

### Embedding generated from secrets

External disclosure/data governance issue.

### Metric label per document

Observability cardinality explosion.

---

## Production case

### Symptom

After changing embedding provider, support RAG still returned HTTP 200 but answer quality dropped sharply.

### Migration

Old:

```text

model A

1536 dimensions

document text only

cosine

```

New:

```text

model B

1536 dimensions

query task prefix

documents without corresponding document prefix

```

Team updated query embedding service first.

The vector column accepted new query because dimension matched old vectors.

### Result

```text

query vectors and document vectors belonged to different spaces

```

No technical error.

Metrics:

```text

latency normal

database normal

empty retrieval low

```

But relevant chunks disappeared from top K.

### Additional mistake

There was no:

- embedding model column;

- index version;

- retrieval eval;

- canary;

- dual index.

### Fix

1. Create versioned v2 table/index.

2. Re-embed all documents using exact document formatting.

3. Build exact baseline.

4. Evaluate Recall@10 and MRR.

5. Tune ANN.

6. Shadow production queries.

7. Switch alias atomically.

8. Keep v1 rollback.

9. Add query/document model compatibility assertion.

10. Record embedding version in traces.

### Senior conclusion

Vector length is not a type system. Compatibility includes model space, revision, dimensions, task formatting, preprocessing and normalization.

---

## Что упускают на Middle, но обязаны знать на Senior

1. Equal dimensions do not imply compatible embedding spaces.

2. Query/document asymmetry can require separate formatting.

3. Similarity score is not probability.

4. Exact KNN is the baseline for ANN tuning.

5. Retrieval relevance and ANN recall are different metrics.

6. Filters with ANN can reduce result count/recall because filtering may happen after candidate scan.

7. Model migration is a versioned data migration.

8. Chunking/preprocessing versions belong in schema.

9. Provider-supported dimension shortening differs from arbitrary vector slicing.

10. Unit normalization changes metric equivalences.

11. Vector storage size is only part of capacity; index/replication/WAL matter.

12. RAG authorization belongs in retrieval query.

13. Embeddings are sensitive derived data.

14. General benchmark is weaker than domain retrieval eval.

15. Quality incidents often produce no exception or HTTP error.

---

## Типичные ошибки и антипаттерны

### 1. One vector per PDF

No local passage precision.

### 2. Cosine threshold `0.8` everywhere

Uncalibrated.

### 3. Model upgrade in same column

Mixed space.

### 4. Query embedded with a different model

Silent quality failure.

### 5. Skip exact search

Cannot measure ANN recall.

### 6. No hard negatives

Evaluation too easy.

### 7. Store no source version

Cannot invalidate stale vectors.

### 8. Add metadata to text blindly

Semantic noise.

### 9. Retrieve globally then filter tenant

Security and recall failure.

### 10. Use t-SNE plot as proof

Projection artifact.

### 11. Assume higher dimensions always better

Cost without measured gain.

### 12. Log full vectors

Sensitive and useless noise.

---

## Практика руками

1. Implement dot product in Java.

2. Implement L2 norm.

3. Implement cosine similarity.

4. Compare cosine and dot on normalized vectors.

5. Generate embeddings for ten sentences.

6. Create paraphrase and hard-negative pairs.

7. Measure score distributions.

8. Build threshold precision/recall table.

9. Create exact brute-force top K.

10. Build retrieval gold dataset.

11. Calculate Recall@K.

12. Calculate MRR.

13. Compare two embedding models.

14. Compare two dimensions.

15. Test Russian queries against English documents.

16. Add query/document task prefixes.

17. Compare fixed and heading-aware chunks.

18. Test title enrichment.

19. Implement embedding cache by content hash.

20. Batch requests by token budget.

21. Create pgvector table.

22. Run exact cosine query.

23. Create HNSW index.

24. Compare exact vs HNSW Recall@10.

25. Tune `hnsw.ef_search`.

26. Create IVFFlat index.

27. Tune lists/probes.

28. Test selective tenant filter.

29. Enable iterative scan and compare.

30. Build hybrid lexical+dense retrieval.

31. Apply Reciprocal Rank Fusion.

32. Add reranker.

33. Deduplicate overlapping chunks.

34. Implement versioned v2 re-embedding.

35. Shadow query v1/v2.

36. Add index freshness metric.

37. Add embedding latency/token metrics.

38. Verify no raw vectors in logs.

39. Test cross-tenant retrieval.

40. Run poisoning/adversarial document test.

41. Configure Spring AI `EmbeddingModel`.

42. Implement `TextEmbedder` adapter.

43. Test local ONNX model.

44. Compare hosted and local throughput.

45. Create migration rollback plan.

---

## Interview questions

1. What is an embedding?

2. Cosine similarity vs dot product vs Euclidean distance?

3. Why can equal-dimension vectors be incompatible?

4. What is asymmetric retrieval?

5. How do you select chunk size?

6. Exact search vs ANN?

7. HNSW vs IVFFlat?

8. How do filters interact with ANN?

9. How do you evaluate embedding quality?

10. How do you migrate embedding models safely?

---

## 50 follow-up questions

1. What is embedding dimensionality?

2. Are individual dimensions interpretable?

3. Dense vs sparse embeddings?

4. What is contextual embedding?

5. What is symmetric similarity?

6. What is asymmetric retrieval?

7. Why use query/document prefixes?

8. Should metadata be embedded?

9. What input normalization is safe?

10. How handle empty input?

11. How handle overlong input?

12. Why batch embeddings?

13. How preserve batch mapping?

14. How dimension affects storage?

15. Does higher dimension guarantee quality?

16. What is vector normalization?

17. How compute dot product?

18. How compute cosine similarity?

19. When cosine equals dot product?

20. When cosine and L2 ranking agree?

21. Is similarity score a probability?

22. How calibrate threshold?

23. What is exact KNN?

24. What is ANN recall?

25. How does HNSW work conceptually?

26. What do M and efSearch affect?

27. How does IVFFlat work?

28. What do lists and probes affect?

29. Why build IVFFlat after data exists?

30. How filters reduce ANN recall?

31. What is iterative index scan?

32. What is hybrid search?

33. What is Reciprocal Rank Fusion?

34. What does reranker do?

35. Why chunk documents?

36. What is parent-child retrieval?

37. How much overlap is appropriate?

38. How evaluate multilingual retrieval?

39. What are multimodal embeddings?

40. How embed source code?

41. How use embeddings for classification?

42. How use embeddings for clustering?

43. Why 2D visualization is misleading?

44. What metadata to version?

45. Why re-embedding needs dual index?

46. How cache embeddings correctly?

47. Are embeddings sensitive data?

48. How prevent cross-tenant retrieval?

49. What does Spring AI EmbeddingModel provide?

50. How debug a retrieval quality regression?

---

## Шпаргалка на 30 секунд

- Embedding = learned vector representation.

- Similarity means relatedness, not truth.

- Same model/revision/dimension/task required.

- Equal vector length does not mean compatibility.

- Query and document may need different prefixes.

- Cosine = dot for unit vectors.

- Score is not probability.

- Start with exact KNN.

- ANN trades recall for speed.

- HNSW: stronger query trade-off, more memory/build cost.

- IVFFlat: trained lists/probes, build after data.

- Filters can reduce ANN recall.

- Hybrid search helps exact IDs/terms.

- Chunking often matters more than vector DB.

- Rerank broad candidates.

- Evaluate Recall@K, MRR, NDCG and hard negatives.

- Version model, dimensions, preprocessing and chunker.

- Re-embedding = data migration.

- Authorization filter before context/model.

- Never log raw vectors.

---

## Что почитать дальше

1. [OpenAI — Vector embeddings](https://developers.openai.com/api/docs/guides/embeddings) — embeddings, dimensions, similarity, use cases and normalization.

2. [OpenAI API — Create embeddings](https://developers.openai.com/api/reference/resources/embeddings/methods/create) — request limits, batch input, dimensions and response usage.

3. [Google Gemini API — Embeddings](https://ai.google.dev/gemini-api/docs/embeddings) — text and multimodal embeddings, task formatting and aggregation.

4. [Google ML Crash Course — Embeddings](https://developers.google.com/machine-learning/crash-course/embeddings) — conceptual embedding space and training foundations.

5. [Spring AI — Embeddings Model API](https://docs.spring.io/spring-ai/reference/api/embeddings.html) — `EmbeddingModel`, requests, responses and documents.

6. [Spring AI — OpenAI Embeddings](https://docs.spring.io/spring-ai/reference/api/embeddings/openai-embeddings.html) — OpenAI provider configuration.

7. [Spring AI — Google GenAI Text Embeddings](https://docs.spring.io/spring-ai/reference/api/embeddings/google-genai-embeddings-text.html) — Gemini/Vertex integration.

8. [Spring AI — ONNX Transformers Embeddings](https://docs.spring.io/spring-ai/reference/api/embeddings/onnx.html) — local sentence-transformer models in Java.

9. [Spring AI — Vector Databases](https://docs.spring.io/spring-ai/reference/api/vectordbs.html) — VectorStore abstractions and integrations.

10. [pgvector](https://github.com/pgvector/pgvector) — exact search, HNSW, IVFFlat, filtering, iterative scans, quantization and hybrid search.

11. [LangChain4j — Embedding Models](https://docs.langchain4j.dev/category/embedding-models/) — Java embedding provider integrations.

12. [LangChain4j — RAG](https://docs.langchain4j.dev/tutorials/rag/) — ingestion, embedding stores and retrieval.

---

## Недостающие смежные темы

- [[14_AI_Engineering/AI Engineering Master Map|AI Engineering Master Map]] — full production AI architecture.

- [[14_AI_Engineering/RAG|RAG Master Map]] — ingestion, chunking, retrieval and grounding.

- [[14_AI_Engineering/Vector Databases|PostgreSQL pgvector]] — SQL, HNSW, IVFFlat and tuning.

- [[14_AI_Engineering/Vector Databases|Vector Databases]] — storage/index selection and distributed systems.

- [[14_AI_Engineering/RAG|Hybrid Search]] — dense, lexical and rank fusion.

- [[14_AI_Engineering/Embeddings|Semantic Search]] — query understanding and relevance.

- Recommendation Systems — candidate generation and ranking.

- [[14_AI_Engineering/Spring AI|Spring AI]] — EmbeddingModel and VectorStore integration.

- [[14_AI_Engineering/Spring AI|LangChain4j]] — Java embedding and retrieval abstractions.

- [[14_AI_Engineering/AI Observability|AI Observability]] — embedding latency, tokens, recall and drift.

- [[14_AI_Engineering/AI Engineering Master Map|LLM Evals]] — gold datasets and retrieval metrics.

- [[14_AI_Engineering/AI Engineering Master Map|Context Engineering]] — selecting retrieved knowledge.

- [[14_AI_Engineering/AI Engineering Master Map|AI Security]] — poisoning, access control and privacy.

- [[12_Observability_Production/OpenTelemetry|OpenTelemetry]] — embedding/search traces and metrics.
