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

  - "[[14_AI_Engineering/AI Engineering Master Map|LLM Evals]]"

  - "[[12_Observability_Production/OpenTelemetry|OpenTelemetry]]"

  - "[[12_Observability_Production/Prometheus Grafana|Prometheus Grafana]]"

  - "[[12_Observability_Production/Structured Logging|Structured Logging]]"

  - "[[12_Observability_Production/Correlation ID Trace ID|Correlation ID Trace ID]]"

  - "[[14_AI_Engineering/RAG|RAG Master Map]]"

  - "[[14_AI_Engineering/AI Engineering Master Map|AI Agents]]"

  - "Model Context Protocol"

  - "[[14_AI_Engineering/Spring AI|Spring AI]]"

  - "[[14_AI_Engineering/Spring AI|LangChain4j]]"

  - "[[12_Observability_Production/SLI SLO SLA|SLI SLO SLA]]"

  - "[[12_Observability_Production/Incident Response|Incident Response]]"

  - "[[12_Observability_Production/Production Debugging Master Map|Production Debugging Master Map]]"

---

# AI Observability

## TL;DR

AI observability — это способность объяснить не только **упала ли система**, но и:

```text

какой workflow выполнялся

какая версия prompt/model использовалась

какой context был собран

что нашёл retrieval

какие tools запросила модель

что реально выполнило приложение

сколько было turns, tokens, latency и cost

почему output прошёл или не прошёл validation

был ли ответ полезным, grounded и безопасным

```

Классическая observability отвечает:

```text

Что случилось с сервисом?

```

AI observability добавляет:

```text

Почему probabilistic workflow принял именно такой путь

и был ли результат качественным?

```

Production-grade telemetry разделяется на три независимых слоя:

```text

Operational health

→ availability, latency, errors, rate limits, saturation



Execution trajectory

→ model calls, retrieval, tools, agents, guardrails, retries



Quality and outcome

→ task success, groundedness, user correction, eval score, escalation

```

Минимальный trace AI-запроса:

```text

HTTP request

└─ ai.workflow

   ├─ context.build

   ├─ retrieval

   │  ├─ embedding

   │  ├─ vector.search

   │  └─ rerank

   ├─ gen_ai.client.operation

   ├─ tool.execute

   │  └─ business API / DB / HTTP

   ├─ gen_ai.client.operation

   ├─ output.validate

   └─ response.render

```

Главные правила:

- prompt и completion content не экспортируются по умолчанию;

- trace metadata и content — разные data classes;

- raw user text, retrieved chunks и tool results могут содержать PII/secrets;

- metrics используют low-cardinality labels;

- request IDs, conversation IDs и tool call IDs принадлежат traces/logs, не Prometheus labels;

- token/cost metrics не доказывают quality;

- online feedback не заменяет offline evals;

- agent observability должна хранить trajectory, а не только final answer;

- model/provider errors отделяются от validation, retrieval и tool errors;

- versioning prompt, model, tool set, retrieval index и policy обязателен;

- OpenTelemetry GenAI conventions развиваются и должны быть изолированы за internal telemetry schema;

- sampling должно сохранять errors, high-cost и safety-critical traces.

Senior-принцип:

```text

Не логируй всё.

Логируй минимально достаточную причинно-следственную цепочку,

которая позволяет воспроизвести решение без утечки чувствительных данных.

```

---

## Mental model

Обычный backend request:

```text

request

→ service

→ database

→ response

```

AI request:

```text

request

→ classify task

→ build dynamic context

→ retrieve documents

→ invoke model

→ model requests tool

→ application authorizes tool

→ tool changes or reads system

→ invoke model again

→ validate output

→ respond

```

Одинаковый user input может дать другой path из-за:

- другой model snapshot;

- изменённого prompt;

- другой retrieval index;

- нового tool catalog;

- changed conversation memory;

- rate-limit fallback;

- different sampled output;

- updated source document;

- tool timeout;

- agent turn budget.

Поэтому обычного span:

```text

POST /assistant 200 4.2s

```

недостаточно.

Нужен causal graph:

```mermaid

flowchart TD

  A[User request] --> B[Workflow]

  B --> C[Context builder]

  C --> D[Retrieval]

  D --> E[Model call 1]

  E --> F{Tool requested?}

  F -->|Yes| G[Policy check]

  G --> H[Tool execution]

  H --> I[Model call 2]

  F -->|No| J[Output validation]

  I --> J

  J --> K[Response]

  K --> L[Outcome feedback]

```

Где mental model ломается:

- trace показывает execution, но не автоматически correctness;

- successful model call может вернуть плохой ответ;

- failed request может быть правильным safety refusal;

- expensive request может быть business-successful;

- user thumbs-up может отражать style, а не factual accuracy;

- tracing full content помогает debug, но создаёт privacy incident;

- sampling может скрыть редкий safety failure;

- tool call span не доказывает, что action был authorized correctly.

> [!warning] Senior-формулировка

> AI observability — это соединение distributed tracing, cost telemetry, trajectory capture и outcome evaluation. Ни один из этих слоёв по отдельности не объясняет систему полностью.

---

## Три слоя AI observability

### 1. Operational health

Вопросы:

```text

Доступна ли система?

Какова latency?

Есть ли provider errors?

Есть ли rate limiting?

Не исчерпан ли thread/connection pool?

Не растёт ли queue?

```

Signals:

```text

request rate

error rate

latency

saturation

provider availability

timeouts

retries

queue depth

circuit breaker

```

Это классический RED/USE слой.

---

### 2. Execution trajectory

Вопросы:

```text

Какие steps выполнялись?

Какая model call породила tool call?

Какой retrieval result попал в context?

Почему agent сделал 8 turns?

Где возник fallback?

```

Signals:

```text

parent/child spans

model operation

retrieval operation

tool execution

guardrails

handoffs

agent turns

validation

fallback

```

---

### 3. Quality and outcome

Вопросы:

```text

Ответ решил задачу?

Он основан на source?

Tool action был правильным?

Пользователь исправил результат?

Человек эскалировал?

```

Signals:

```text

offline eval score

online outcome

human review

task completion

groundedness

citation correctness

user correction

abstention

safety outcome

```

---

## Signal selection

| Signal       | Лучше всего отвечает                          |
| ------------ | --------------------------------------------- |
| Trace        | Как request прошёл через систему?             |
| Metric       | Насколько часто и насколько плохо?            |
| Log          | Какое дискретное событие произошло?           |
| Eval         | Был ли результат качественным?                |
| Feedback     | Как outcome воспринят пользователем/бизнесом? |
| Audit record | Кто разрешил и выполнил действие?             |

Не помещать всё в logs.

Не превращать every prompt в metric label.

Не использовать trace как единственный audit log для irreversible action.

---

## Trace model

### Root workflow span

Root span представляет logical AI operation:

```text

support_ticket_classification

order_assistant_turn

invoice_agent_run

code_review_workflow

```

Attributes:

```text

workflow.name

workflow.version

feature

environment

tenant plan

risk class

prompt version

toolset version

retrieval index version

```

High-cardinality IDs:

```text

request ID

conversation ID

task ID

user pseudonymous ID

```

только в trace/log context, а не metrics labels.

---

### Recommended span tree

```text

ai.workflow support_assistant

├── ai.input.classify

├── ai.context.build

├── ai.retrieval

│   ├── gen_ai.embeddings

│   ├── db.vector.search

│   └── ai.rerank

├── gen_ai.client.operation chat

├── ai.guardrail.input

├── ai.tool.policy

├── spring.ai.tool get_order

│   └── HTTP GET /orders/{id}

├── gen_ai.client.operation chat

├── ai.guardrail.output

├── ai.output.validate

└── ai.response.render

```

---

### Span boundaries

Создавать span, если operation:

- имеет independent latency;

- может fail/retry;

- вызывает external dependency;

- изменяет trajectory;

- требует cost attribution;

- нужна отдельная ownership;

- имеет security/approval decision.

Не создавать span для каждого getter/string concatenation.

---

### Parent-child causality

Tool HTTP span должен быть child tool span:

```text

model call

→ tool request represented in model response

→ tool policy span

→ tool execution span

→ HTTP/DB child span

```

Следующий model call должен быть sibling/next child workflow span, а не child external HTTP response.

---

## OpenTelemetry GenAI conventions

OpenTelemetry развивает отдельные semantic conventions для:

```text

GenAI client operations

agents

tool calls

MCP

provider-specific behavior

metrics

events

```

Основной проект GenAI conventions был вынесен из общего semantic-conventions repository в отдельный `semantic-conventions-genai` repository.

Следствия для architecture:

- conventions ещё развиваются;

- attribute names/stability могут меняться;

- instrumentation library должна version conventions;

- dashboards не должны зависеть от случайных experimental fields без adapter;

- internal canonical schema полезен между framework и telemetry backend.

---

### Internal telemetry adapter

```java

public interface AiTelemetry {

    AiWorkflowObservation startWorkflow(AiWorkflowContext context);

}

```

Не разбрасывать raw attribute strings по codebase:

```java

span.setAttribute("some.experimental.gen_ai.field", value);

```

Централизовать:

```java

AiTelemetryAttributes

AiObservationConvention

TelemetryMapper

```

---

### Semantic stability

Track:

```text

stable

development

experimental

deprecated

moved

```

Upgrade process:

1. Read convention changelog.

2. Map old/new fields.

3. Dual-write if necessary.

4. Update dashboards/alerts.

5. Validate cardinality.

6. Remove old after retention window.

---

## Metrics

### Core service metrics

```text

ai.workflow.requests

ai.workflow.duration

ai.workflow.errors

ai.workflow.inflight

ai.workflow.queue.duration

```

Dimensions:

```text

workflow

environment

status

risk_class

```

Avoid:

```text

user_id

conversation_id

prompt text

tool_call_id

document_id

```

---

### Model metrics

```text

gen_ai.client.operation.duration

gen_ai.client.token.usage

model_request_count

model_error_count

model_retry_count

model_fallback_count

time_to_first_token

stream_duration

```

Useful low-cardinality dimensions:

```text

provider

model alias

operation

stream true/false

status

finish reason category

```

Model snapshot may be high-cardinality if dynamically changing; normalize to approved aliases/snapshots.

---

### Token metrics

Track separately:

```text

input tokens

output tokens

cached input tokens

reasoning tokens where exposed

total tokens

```

Questions:

```text

Почему input вырос?

Изменился prompt?

Добавились tools?

Retrieval добавляет больше chunks?

Conversation memory не compact-ится?

```

---

### Cost metrics

Provider usage response may expose token counts, but monetary cost often requires internal pricing table:

```text

provider

model snapshot

region/tier

input token price

cached token price

output token price

tool price

```

Cost calculation:

```text

usage × effective price version

```

Store pricing version.

Do not assume provider price remains static.

---

### Cost per successful task

Better KPI:

```text

total AI cost

/

successful business tasks

```

Not only:

```text

cost per model call

```

Agent with 5 calls may outperform one-call flow.

---

### Agent metrics

```text

agent_runs

turns_per_run

tool_calls_per_run

handoffs_per_run

run_duration

run_cost

max_budget_hits

loop_detected

stop_reason

human_approval_requested

human_approval_denied

```

---

### RAG metrics

Operational:

```text

retrieval duration

embedding duration

vector search duration

rerank duration

candidate count

selected count

empty result rate

filter rejection count

```

Quality:

```text

Recall@K

MRR

NDCG

context relevance

groundedness

citation correctness

answerability

```

Do not export individual document score as metric labels.

---

### Tool metrics

```text

tool_request_count

tool_execution_count

tool_rejected_count

tool_duration

tool_error_count

tool_timeout_count

tool_retry_count

tool_confirmation_count

```

Dimensions:

```text

tool name

tool type

status

risk class

```

Not arguments/result.

---

### Validation/guardrail metrics

```text

input_guardrail_blocked

output_guardrail_blocked

schema_validation_failure

semantic_validation_failure

repair_attempt

repair_success

safety_escalation

```

Block can be correct behavior, not system error.

Separate:

```text

technical failure

policy refusal

business abstention

```

---

## Latency decomposition

Total AI latency:

```text

queue

+ context build

+ retrieval

+ model TTFT

+ model generation

+ tools

+ retries

+ validation

+ rendering

```

```mermaid

flowchart LR

  A[Queue] --> B[Context]

  B --> C[Retrieval]

  C --> D[Model TTFT]

  D --> E[Generation]

  E --> F[Tool]

  F --> G[Model continuation]

  G --> H[Validation]

```

---

### Time to first token

TTFT matters for streaming UX.

Track:

```text

request start

→ first visible chunk

```

Distinguish:

```text

provider first chunk

application first chunk

client first byte

```

Buffering, guardrail and proxy can add delay after provider starts.

---

### Streaming metrics

```text

TTFT

inter-chunk gap

stream duration

client cancellation

partial completion

stream error

bytes/chunks

```

If client disconnects:

- cancel provider call if supported;

- mark outcome;

- record consumed tokens/cost;

- avoid continuing expensive agent workflow.

---

## Error taxonomy

### Provider/network errors

```text

timeout

connection

429

5xx

invalid request

authentication

model unavailable

content policy provider refusal

```

### Application errors

```text

context builder

serialization

schema parse

semantic validation

tool registry

authorization

state persistence

```

### Retrieval errors

```text

embedding failure

index unavailable

filter bug

empty retrieval

reranker failure

stale index

```

### Tool errors

```text

invalid arguments

not authorized

timeout

business conflict

dependency failure

duplicate operation

```

### Agent errors

```text

turn budget

loop

no terminal state

handoff failure

state corruption

```

### Quality failures

```text

incorrect

unsupported

irrelevant

unsafe

overconfident

wrong citation

```

Quality failure may still have HTTP 200 and no exception.

---

### Error attributes

Record:

```text

error.type

error.category

retryable

provider status

workflow step

fallback attempted

fallback outcome

```

Avoid putting raw exception message into metric label.

---

## Logs

### Structured event

```json

{

  "event": "ai_workflow_completed",

  "workflow": "support_assistant",

  "requestId": "req_...",

  "traceId": "...",

  "promptVersion": "support-v12",

  "modelAlias": "primary-chat",

  "retrievedDocumentCount": 5,

  "toolCallCount": 1,

  "inputTokens": 1820,

  "outputTokens": 230,

  "durationMs": 1840,

  "outcome": "ANSWERED"

}

```

No prompt body by default.

---

### Event categories

```text

workflow_started

workflow_completed

workflow_failed

retrieval_empty

tool_rejected

guardrail_blocked

validation_failed

fallback_used

budget_exhausted

human_escalation

```

---

### Log correlation

Every event should include:

```text

trace_id

span_id

request_id

workflow

deployment

```

Conversation/task ID only if permitted and pseudonymized.

---

### What not to log

```text

raw system prompt

raw user message

raw completion

full retrieved chunks

tool arguments containing secrets

tool result with customer data

API key

authorization header

vector embedding

private chain-of-thought

```

---

## Content capture strategy

### Metadata-first

Default:

```text

length

hash

template/version

classification

source IDs

token count

redaction status

```

Not raw content.

---

### Content hash

Hash helps correlate identical content without storing it.

Use keyed hash if dictionary/re-identification risk matters.

Hash is not anonymization for low-entropy fields.

---

### Controlled debug capture

For approved investigation:

```text

feature flag

specific tenant/test account

short time window

sample rate

redaction

encrypted storage

restricted access

short retention

audit

```

Never globally enable prompt logging in production to debug one request.

---

### Spring AI defaults

Spring AI intentionally does not export prompt/completion data by default because content can be large and sensitive.

Content-related properties must be enabled explicitly.

Treat them as temporary debug controls, not regular production setting.

---

## Privacy and data governance

Classify telemetry:

```text

operational metadata

pseudonymous identifiers

user content

retrieved enterprise data

tool arguments/results

security decisions

audit data

```

For each class define:

```text

collection purpose

legal basis

access

retention

region

encryption

deletion

sampling

redaction

```

---

### PII redaction

Redaction stages:

```text

before model

before telemetry

before external export

before analyst display

```

Do not rely on model to redact its own input/output reliably.

Use deterministic detectors where possible.

---

### Secrets

Redact patterns:

```text

Authorization

API keys

private keys

passwords

database URLs

session cookies

signed URLs

OAuth tokens

```

Tool schemas/definitions can themselves reveal internal details; do not export full schemas indiscriminately.

---

### Data retention

Different retention:

```text

metrics 13 months

traces 7–30 days

debug content 24 hours

audit records per policy

eval datasets controlled/versioned

```

Example only; use organization/regulatory policy.

---

## Sampling

### Head sampling

Decision at trace start.

Pros:

- low overhead;

- simple.

Cons:

- does not know final error/cost/safety result.

---

### Tail sampling

Decision after trace completes.

Keep:

```text

errors

high latency

high cost

guardrail blocks

tool rejection

fallback

budget exhausted

specific workflows

rare models

```

Requires collector/backend support and buffering.

---

### Sampling policy

Example:

```text

100% errors

100% safety and irreversible-tool traces

100% budget exceeded

20% canary prompt/model

5% normal success

0% raw content by default

```

---

### Bias

Sampled traces can distort quality analysis.

Evals/feedback datasets need deliberate sampling across:

- languages;

- tenants;

- failure types;

- rare paths;

- risk classes.

---

## Cardinality

### Low cardinality

Suitable metrics tags:

```text

workflow

model alias

provider

environment

status

tool name

risk class

stream

```

### High cardinality

Keep in traces/logs:

```text

request ID

conversation ID

user ID

tool call ID

response ID

document ID

prompt text

```

---

### Cardinality incident

Bad metric:

```text

ai_request_total{conversation_id="..."}

```

Creates:

- millions of time series;

- memory/storage growth;

- slow queries;

- high observability bill.

Fix:

```text

conversation ID in trace/log only

```

---

## Prompt observability

Track:

```text

prompt template ID

prompt version

system instruction version

few-shot set version

rendered token count

dynamic context sections

```

Do not require raw rendered prompt.

---

### Prompt diff

When quality changes, compare:

```text

template

examples

tool definitions

retrieval instructions

output schema

model config

```

Prompt is deployable artifact.

---

### Prompt experiment

Randomized assignment:

```text

prompt A vs B

```

Record:

```text

experiment

variant

assignment key

outcome

cost

latency

```

Avoid switching same conversation between variants unless designed.

---

## Model observability

Track both:

```text

requested model alias

actual response model/snapshot

```

Provider may resolve alias to snapshot.

Also:

```text

temperature

top_p

max output

reasoning effort

stream

```

Only record fields needed for reproducibility and allowed by policy.

---

### Finish reason

Normalize:

```text

stop

length

tool_call

content_filter

error

other

```

High `length` rate means:

- max output too low;

- prompt asks too much;

- model verbose;

- response schema oversized.

---

### Rate-limit headers

Capture safely:

```text

remaining requests

remaining tokens

reset time

retry-after

```

Metrics should expose capacity trends without storing sensitive account IDs.

---

## Token accounting

### Usage source

Priority:

```text

provider response usage

→ official tokenizer estimate

→ fallback estimate

```

Streaming usage may arrive only final chunk or require option/provider support.

Do not assume every partial/cancelled response reports exact usage.

---

### Token attribution

Attribute usage to:

```text

workflow

model call

tenant/plan aggregate

feature

experiment

prompt version

```

Not raw user.

---

### Hidden token growth

Common causes:

```text

conversation history

retrieved chunks

tool schemas

tool results

few-shot examples

duplicated system instructions

agent scratch/state

```

Dashboard:

```text

input tokens by component if measurable

```

Context builder should expose section lengths.

---

## Cost dashboard

Panels:

```text

total cost/day

cost by workflow

cost per successful task

input/output/cached tokens

agent turns

top expensive traces

fallback cost

retrieval/reranker cost

```

Alert:

```text

cost burn rate

unexpected model alias

input token regression

looping agent

```

---

## RAG observability

### Retrieval span

Attributes/events:

```text

retriever name

index version

embedding model version

query length/hash

tenant filter applied

candidate count

selected count

reranker

latency

```

High-cardinality source IDs in span event, not metric labels.

---

### Retrieval result event

Safer representation:

```json

{

  "documents": [

    {

      "sourceId": "policy-42",

      "chunkId": "policy-42#7",

      "score": 0.89,

      "version": "2026-06-01"

    }

  ]

}

```

No raw chunk content by default.

---

### Filter observability

Critical security attributes:

```text

tenant filter present

authorization scope

security label filter

time validity filter

source allowlist

```

Do not log actual secret policy data, but record decision outcome/version.

---

### Empty retrieval

Separate:

```text

truly no knowledge

filter removed candidates

index stale

embedding failure

query rewrite bad

threshold too high

```

Metric `retrieval_empty` alone is insufficient; trace explains category.

---

### Retrieval quality debugging

Question sequence:

```text

Was correct source ingested?

Was it chunked correctly?

Was current version indexed?

Was query embedded with correct model?

Did filter preserve it?

Was it in top K?

Did reranker demote it?

Was selected context actually passed to model?

Did model use it?

```

---

### Groundedness

Groundedness evaluates whether response claims are supported by context.

It does not prove source truth.

Dimensions:

```text

claim supported

citation correct

source authoritative

source current

conflict handled

```

---

## Agent observability

### Trace full trajectory

OpenAI Agents SDK, for example, traces workflow-level runs with spans for:

```text

agent runs

model generations

function tools

handoffs

guardrails

custom events

```

Vendor-independent architecture should retain equivalent conceptual events.

---

### Agent turn

Each turn:

```text

turn index

agent name/version

input state hash

model call

requested tool

tool result status

remaining budget

decision/stop reason

```

Do not store private hidden reasoning. Store observable decisions and outputs required to audit execution.

---

### Agent stop reasons

Normalize:

```text

completed

max_turns

max_tokens

max_cost

deadline

user_cancelled

guardrail

tool_failure

human_escalation

loop_detected

```

---

### Loop detection

Signals:

```text

same tool + same arguments repeated

same state hash

no progress metric

oscillating handoffs

growing context

```

Metric:

```text

agent_loop_detected_total

```

Trace event includes repeated step signatures.

---

### Handoffs

Record:

```text

source agent

target agent

handoff reason category

context size

handoff count

```

Avoid free-form reason as metric label.

---

### Plan observability

If agent creates plan:

```text

plan version

steps count

approved?

modified?

completed steps

```

Plan content may be sensitive; store hash/structured safe metadata unless explicitly approved.

---

## Tool observability

### Model request vs actual execution

Separate events:

```text

model requested tool

application authorized/rejected

tool started

tool completed

result returned to model

```

This distinction is security-critical.

---

### Tool policy span

```text

tool.policy.evaluate

```

Attributes:

```text

tool

risk class

authorization result

confirmation required

confirmation result

policy version

```

Do not put user identity in metric label.

---

### Tool audit

Irreversible action requires durable audit separate from sampled traces:

```text

actor

authorized user

tool/action

target

arguments canonical hash

approval

idempotency key

result

timestamp

trace ID

```

---

### Tool content

Arguments/results disabled by default in Spring AI observations because they can be sensitive.

If enabled for debug:

- allowlist safe tools;

- redact fields;

- sample;

- short retention;

- non-production/test account.

---

## Guardrails and policy

### Input guardrail

Record:

```text

guardrail version

result

category

latency

```

Not full blocked content by default.

---

### Output guardrail

Possible outcomes:

```text

pass

rewrite

block

escalate

```

Rewriting output should be visible as separate span/event, otherwise final response cannot be explained.

---

### Refusal vs error

Refusal:

```text

policy correctly prevented response/action

```

Error:

```text

system failed to produce expected allowed response

```

Separate SLOs and dashboards.

---

## Quality observability

### Online signals

```text

thumbs up/down

task completed

user rephrased

user corrected answer

human override

escalation

conversion

tool action reversed

ticket reopened

```

Signals are noisy and delayed.

---

### Offline eval correlation

Every production trace should be linkable by configuration to:

```text

prompt version

model snapshot

retrieval version

toolset

policy

```

Then offline eval regression can explain production deployment.

---

### Feedback event

```json

{

  "traceId": "...",

  "feedbackType": "USER_CORRECTION",

  "outcome": "NEGATIVE",

  "reasonCategory": "WRONG_FACT",

  "createdAt": "..."

}

```

Avoid storing corrective text in telemetry unless governed.

---

### Quality metric caveats

Never put unconstrained model-generated score directly into executive KPI without calibration.

LLM-as-a-judge:

- can drift with judge model;

- may prefer verbosity;

- may be biased by order/style;

- needs human calibration;

- should store judge version/prompt.

---

## SLI, SLO and SLA

### Service SLIs

```text

successful workflow rate

P95 workflow latency

provider dependency availability

schema-valid response rate

tool completion rate

```

### Quality SLIs

```text

task success

grounded answer rate

citation correctness

human escalation rate

unsafe output rate

```

Quality signals may be delayed and sampled.

---

### Example SLOs

```text

99.5% technically successful requests over 30 days

95% P95 latency under 5 seconds for non-agent chat

99.9% authorized tool executions without policy violation

98% structured outputs schema-valid

90% grounded answer rate on weekly eval set

```

These are examples, not universal targets.

---

### Error budget

Separate budgets:

```text

availability budget

latency budget

quality regression budget

safety budget

cost budget

```

Safety-critical violation may have zero tolerance even when availability SLO is healthy.

---

## Dashboards

### Executive/product

```text

successful tasks

active users

quality score

escalations

cost per success

```

### Operations

```text

request rate

P95/P99 latency

error rate

provider/rate limits

queue

fallbacks

```

### Model

```text

calls by model

tokens

TTFT

finish reason

schema failure

cost

```

### RAG

```text

retrieval latency

empty retrieval

top K

index freshness

groundedness

citation support

```

### Agent

```text

turns

tool calls

loops

budget exhaustion

approvals

handoffs

```

### Safety

```text

guardrail blocks

tool rejections

prompt injection detections

sensitive content events

policy violations

```

---

## Alerts

### Page-worthy

```text

provider outage with no fallback

authorized tool policy bypass

cross-tenant retrieval

irreversible duplicate action

major error burn rate

agent runaway cost

content logging accidentally enabled

```

### Ticket/non-page

```text

gradual token growth

retrieval quality drift

higher escalation

prompt variant regression

increased output length

```

Avoid paging on every individual model 429 if retries/fallback keep SLO.

---

## Burn-rate examples

Technical SLO burn:

```text

failed workflows / total workflows

```

Quality burn may be computed from periodic eval:

```text

1 - grounded_answer_rate

```

Cost burn:

```text

actual hourly spend

/

budgeted hourly spend

```

---

## Spring AI observability

Spring AI builds on Micrometer Observation and Spring Boot Actuator.

It instruments core operations including:

```text

ChatClient

Advisors

ChatModel

EmbeddingModel

ImageModel

VectorStore

Tool calling

```

---

### Dependencies

Conceptual Gradle:

```kotlin

dependencies {

    implementation("org.springframework.boot:spring-boot-starter-actuator")

    implementation("io.micrometer:micrometer-tracing-bridge-otel")

    runtimeOnly("io.opentelemetry:opentelemetry-exporter-otlp")

}

```

Use versions managed by compatible Spring Boot/Spring AI BOM.

---

### Management configuration

```yaml

management:

  tracing:

    sampling:

      probability: 0.1

  otlp:

    tracing:

      endpoint: http://otel-collector:4318/v1/traces

  endpoints:

    web:

      exposure:

        include: health,info,prometheus

```

Exact property names depend on Spring Boot version/exporter setup; verify current Boot documentation.

---

### Spring AI observations

Examples:

```text

spring.ai.chat.client

spring.ai.advisor

gen_ai.client.operation

spring.ai.tool

```

Spring AI separates low-cardinality keys for metrics/traces and high-cardinality details for traces.

This follows core Micrometer principle:

```text

metrics dimensions bounded

traces may contain request-specific metadata

```

---

### Token metric

Spring AI exposes token usage metric for ChatModel operations, aligned with GenAI naming.

Validate provider support: usage may be unavailable or partial for some streaming/error paths.

---

### Prompt/completion logging

Defaults are disabled.

Conceptual properties:

```yaml

spring:

  ai:

    chat:

      client:

        observations:

          log-prompt: false

          log-completion: false

```

Do not enable globally in production.

---

### Tool content

Tool arguments/results are excluded by default.

Conceptual control:

```yaml

spring:

  ai:

    tools:

      observations:

        include-content: false

```

---

### Advisors

Advisor observation lets you see:

```text

advisor name

order

duration

nested execution

```

Useful for:

- RAG advisor slow;

- memory advisor context growth;

- guardrail;

- retry/transform chain.

---

### Streaming caveat

Framework/provider SDK async streaming may cross thread boundaries and lose observation parent context if context propagation is incomplete.

Validate trace tree for streaming specifically; do not assume synchronous instrumentation behaves identically.

---

### Custom observation convention

Add safe business attributes centrally.

Conceptual:

```java

@Component

public final class AiWorkflowObservationConvention {



    public KeyValues lowCardinality(AiWorkflowContext context) {

        return KeyValues.of(

                "ai.workflow", context.workflow(),

                "ai.risk_class", context.riskClass(),

                "ai.prompt.version", context.promptVersion()

        );

    }

}

```

Prompt version is bounded only if release-controlled. Do not use free-form prompt hash as metric label if it can explode.

---

## Spring AI example

```java

@Service

public class SupportAssistant {



    private final ChatClient chatClient;

    private final ObservationRegistry observationRegistry;



    public SupportAssistant(

            ChatClient.Builder builder,

            ObservationRegistry observationRegistry

    ) {

        this.chatClient = builder.build();

        this.observationRegistry = observationRegistry;

    }



    public SupportAnswer answer(SupportQuestion question) {

        return Observation.createNotStarted(

                        "ai.workflow",

                        observationRegistry

                )

                .lowCardinalityKeyValue("ai.workflow", "support_answer")

                .lowCardinalityKeyValue("ai.prompt.version", "support-v12")

                .highCardinalityKeyValue("ai.request.id", question.requestId())

                .observe(() -> chatClient.prompt()

                        .system("""

                                Answer using approved support knowledge.

                                Abstain when evidence is insufficient.

                                """)

                        .user(question.text())

                        .call()

                        .entity(SupportAnswer.class));

    }

}

```

Проверить:

- request ID допустим в trace only;

- user text не в attributes;

- output валидируется domain constructor;

- framework auto-observations не дублируются бессмысленно.

---

## LangChain4j observability

LangChain4j AI Service observability позволяет отслеживать invocation sequence, включая multiple model requests при tools/guardrails.

На июль 2026 feature документирована как experimental.

Следствия:

- isolate listener/API usage;

- pin version;

- avoid exposing event classes through domain;

- integration tests around listener sequence;

- expect API change.

Events conceptually include:

```text

AI service started

model request issued

model response received

error

tool execution

guardrail execution

```

---

### Listener pattern

```java

@Component

public final class AiTelemetryListener {

    // Adapt LangChain4j experimental events

    // into internal stable telemetry schema.

}

```

Do not make dashboards depend directly on beta event names without adapter.

---

## OpenAI Agents tracing

OpenAI Agents SDK includes tracing for workflow operations such as:

```text

agent runs

LLM generations

function tools

handoffs

guardrails

custom spans

```

Tracing is enabled by default in that SDK, with controls to disable globally or per run.

Important:

- understand where traces are exported;

- trace content may contain sensitive data;

- Zero Data Retention configurations can affect tracing availability;

- use custom processors/exporters when required;

- correlate vendor trace with application OpenTelemetry trace.

---

### Dual tracing

Possible situation:

```text

OpenTelemetry trace in your backend

OpenAI Agents trace in provider dashboard

```

Correlate with safe metadata:

```text

application trace ID

workflow/task ID

agent trace ID

```

Do not assume two trace systems share the same ID format or sampling.

---

## MCP observability

Trace:

```text

MCP client request

server

method

tool/resource name

duration

status

transport

```

Avoid duplicate spans when outer agent/tool instrumentation already captures the same operation.

OpenTelemetry GenAI/MCP conventions explicitly consider avoiding duplicate tool execution spans when outer GenAI instrumentation is reliably present.

---

### MCP tool chain

```text

agent tool request

→ MCP client

→ MCP server

→ downstream API

```

Need causality:

```text

agent tool span

└─ MCP request span

   └─ HTTP/DB span

```

---

### MCP security telemetry

Record:

```text

server identity

tool allowlist decision

authorization

user confirmation

resource origin

policy version

result classification

```

No raw server resource by default.

---

## Trace context propagation

### HTTP tools

Use W3C Trace Context:

```text

traceparent

tracestate

baggage

```

Only propagate approved baggage.

Never put:

```text

prompt

user text

token

PII

```

in baggage.

---

### Async agents

Propagate context through:

```text

Executor

CompletableFuture

Reactor

Kafka

queues

workflow engine

```

If a job continues later, use trace links when parent-child timing/ownership does not fit.

---

### Queue/workflow continuation

Store:

```text

trace context

task ID

workflow version

```

Message consumer starts span with parent/link according to messaging semantics.

---

## Correlation IDs

Use different identifiers:

```text

trace ID

request ID

conversation ID

workflow/task ID

provider response ID

tool call ID

```

Do not overload one ID for everything.

---

### Conversation correlation

Conversation can span many traces:

```text

conversation ID

→ group multiple request traces

```

OpenAI Agents tracing, for example, has a `group_id` concept to link traces in one conversation.

In vendor-neutral system keep own conversation identifier.

---

## Evals + telemetry feedback loop

```mermaid

flowchart LR

  A[Production traces] --> B[Failure mining]

  B --> C[Redaction and labeling]

  C --> D[Eval dataset]

  D --> E[Prompt model RAG change]

  E --> F[Offline eval]

  F --> G[Canary]

  G --> A

```

---

### Failure mining

Candidate traces:

```text

user correction

human escalation

tool reversal

schema repair

high-cost outlier

retrieval empty

citation complaint

policy block

```

Before eval dataset:

- redact;

- obtain permitted retention/use;

- deduplicate;

- label independently;

- split train/eval.

---

## Observability-driven debugging

### Bad answer

1. Find trace.

2. Verify model/prompt version.

3. Inspect context metadata.

4. Check retrieved source IDs.

5. Verify tool results.

6. Check validation/guardrails.

7. Replay with frozen context.

8. Classify root cause.

9. Add eval case.

---

### High latency

1. Decompose spans.

2. Check queue.

3. TTFT vs generation.

4. Retrieval/reranker.

5. Tool latency.

6. retries/fallback.

7. context/token growth.

8. provider rate limits.

9. client cancellation.

---

### High cost

1. Requests volume.

2. input token distribution.

3. output tokens.

4. agent turns.

5. tool schemas.

6. conversation memory.

7. retrieval chunks.

8. fallback/repair.

9. cache misses.

---

### Wrong tool action

1. Model requested arguments.

2. Schema validation.

3. policy decision.

4. authorization context.

5. confirmation.

6. idempotency.

7. actual downstream request.

8. audit record.

9. model continuation.

---

## Incident response

### AI incident categories

```text

provider outage

quality regression

unsafe output

cross-tenant data exposure

tool mis-execution

runaway cost

retrieval corruption

prompt/config deployment

telemetry content leak

agent loop

```

---

### First questions

```text

Which workflow/version?

Which tenants/users?

Which model/prompt/index/toolset?

When started?

What changed?

Can feature/tool be disabled?

Can route to safe fallback?

Is data exposed?

Are irreversible actions occurring?

```

---

### Kill switches

Have separate controls:

```text

disable AI feature

disable write tools

disable one tool

disable agent loop

route to human

switch model

switch prompt

switch retrieval index

disable content telemetry

```

Do not require full application deployment for every safety mitigation.

---

### Preserve evidence

Keep:

```text

configuration versions

trace IDs

audit records

source IDs

tool outcomes

deployment

timestamps

```

Do not start globally logging content after incident without privacy approval.

---

## Production case

### Symptom

Support assistant latency and daily AI cost doubled after a harmless prompt update.

Technical error rate remained near zero.

### Dashboard

Observed:

```text

input tokens +70%

agent turns 2.1 → 5.8

tool calls +140%

workflow P95 3.2s → 8.9s

cost per successful ticket ×2.4

```

### Trace investigation

New prompt contained:

```text

Always verify every statement using all available tools.

```

Agent:

1. called customer lookup;

2. called order lookup;

3. called policy search;

4. repeated policy search with rephrased query;

5. invoked model after every result.

Tool Search also expanded many tool definitions into context.

### Why ordinary monitoring missed it

- HTTP responses were 200;

- provider calls succeeded;

- CPU/memory normal;

- no exception;

- output quality slightly improved.

### Root cause

Prompt changed agent strategy and tool trajectory.

### Fix

- replace “all tools” with explicit selection criteria;

- max tool calls = 3;

- no repeated tool signature;

- cache safe read-only customer context;

- merge independent reads where possible;

- add agent turns/cost SLO;

- prompt release gate on eval cost/latency;

- canary prompt variant.

### Prevention

CI eval gate:

```text

quality must not regress

P95 simulated turns <= threshold

mean tokens <= budget

tool calls <= budget

```

### Senior conclusion

AI incident can be a trajectory regression with zero application errors. Without agent turns, tool calls, prompt version and cost-per-success telemetry, the root cause remains invisible.

---

## Что упускают на Middle, но обязаны знать на Senior

1. HTTP 200 не означает successful AI outcome.

2. Trace, metric, eval and audit answer different questions.

3. Prompt/completion content should be off by default.

4. Low-cardinality metric labels and high-cardinality trace fields must be separated.

5. Token count without context component breakdown is weak.

6. Model alias and actual response snapshot can differ.

7. Retrieval quality must be measured separately from generation.

8. Tool request, authorization and execution are distinct events.

9. Agent final answer does not show dangerous trajectory.

10. Safety refusal is not the same as technical failure.

11. Sampling must preserve rare safety/high-cost traces.

12. Provider/vendor trace and application OTel trace need correlation.

13. OpenTelemetry GenAI conventions evolve; isolate them behind adapters.

14. Content telemetry is a data governance feature, not a debug checkbox.

15. Cost per successful task and quality slices drive production decisions.

---

## Типичные ошибки и антипаттерны

### 1. Log every prompt

Creates privacy, security and cost risk.

### 2. Conversation ID as metric label

Creates cardinality explosion.

### 3. One span around whole agent

Cannot identify retrieval/tool/model bottleneck.

### 4. Trace only provider call

Loses context, validation and tool trajectory.

### 5. Tool arguments in metrics

Sensitive and unbounded.

### 6. User thumbs-up as truth

Noisy and biased.

### 7. No prompt/model version

Regression cannot be attributed.

### 8. Raw model score as quality KPI

Uncalibrated.

### 9. Sample only successful traces

Misses failures.

### 10. Sample only errors

Misses cost/quality drift with HTTP 200.

### 11. Duplicate framework spans

Unreadable traces and double counting.

### 12. Audit only in sampled trace

Irreversible action record may disappear.

---

## Практика руками

1. Нарисуй span tree одного AI workflow.

2. Добавь root `ai.workflow` observation.

3. Добавь prompt version low-cardinality attribute.

4. Добавь request ID high-cardinality trace field.

5. Подключи OTLP collector.

6. Создай Prometheus dashboard request/error/latency.

7. Добавь model token metrics.

8. Рассчитай cost по pricing version.

9. Добавь TTFT для streaming.

10. Обработай client cancellation.

11. Добавь retrieval span.

12. Логируй source IDs без content.

13. Добавь index/chunker/embedding versions.

14. Измерь empty retrieval categories.

15. Добавь reranker span.

16. Создай groundedness eval.

17. Добавь tool request event.

18. Добавь separate policy span.

19. Добавь tool execution span.

20. Создай durable audit для write tool.

21. Добавь agent turn count.

22. Добавь max-budget stop reason.

23. Реализуй loop detection.

24. Добавь handoff events.

25. Подключи Spring Boot Actuator.

26. Подключи Micrometer OTel bridge.

27. Проверь Spring AI ChatClient/ChatModel spans.

28. Проверь advisor order/duration.

29. Убедись, что prompt logging выключен.

30. Включи content capture только локально.

31. Проверь tool content defaults.

32. Создай LangChain4j event adapter.

33. Сравни sync и streaming trace tree.

34. Протестируй context propagation через CompletableFuture.

35. Протестируй Reactor context.

36. Добавь tail sampling high-cost traces.

37. Создай cardinality failure и исправь.

38. Создай prompt A/B experiment.

39. Свяжи feedback с trace ID.

40. Преврати production failure в eval case.

41. Настрой quality dashboard.

42. Настрой cost per success.

43. Создай alert runaway agent.

44. Создай kill switch write tools.

45. Проведи AI incident exercise.

---

## Interview questions

1. Чем AI observability отличается от обычной observability?

2. Какие три слоя telemetry нужны?

3. Как должен выглядеть trace RAG/agent workflow?

4. Какие metrics нужны для model calls?

5. Почему prompt content нельзя экспортировать по умолчанию?

6. Как избежать high-cardinality metrics?

7. Как наблюдать tool calls безопасно?

8. Как измерять качество RAG?

9. Как связать online traces и offline evals?

10. Как строить SLO для AI-системы?

---

## 50 follow-up questions

1. Что такое AI workflow span?

2. Чем trace отличается от audit record?

3. Какие operations должны иметь отдельный span?

4. Что такое TTFT?

5. Как измерять streaming latency?

6. Какие token types отслеживать?

7. Как рассчитывать monetary cost?

8. Зачем хранить pricing version?

9. Что такое cost per successful task?

10. Какие model attributes low-cardinality?

11. Почему response ID нельзя использовать как metric label?

12. Что такое finish reason?

13. Как классифицировать model error?

14. Почему HTTP 200 может быть failure?

15. Чем refusal отличается от error?

16. Какие RAG metrics operational?

17. Какие RAG metrics quality?

18. Что такое Recall@K?

19. Что такое groundedness?

20. Почему citation presence недостаточно?

21. Что хранить о retrieved documents?

22. Как наблюдать metadata filters?

23. Какие spans нужны для reranking?

24. Что такое agent trajectory?

25. Какие agent stop reasons нужны?

26. Как обнаружить agent loop?

27. Что наблюдать при handoff?

28. Почему нельзя хранить hidden chain of thought?

29. Как разделить tool request и execution?

30. Что должно быть в tool policy span?

31. Почему tool audit нельзя sample-ить?

32. Что логировать о guardrails?

33. Как наблюдать schema validation?

34. Что такое head sampling?

35. Что такое tail sampling?

36. Какие traces сохранять на 100%?

37. Как content capture влияет на privacy?

38. Почему hash не всегда anonymization?

39. Что такое prompt version?

40. Как наблюдать A/B prompt experiment?

41. Зачем записывать actual model snapshot?

42. Как связать provider trace и OTel trace?

43. Что инструментирует Spring AI?

44. Какие Spring AI data выключены по умолчанию?

45. Почему streaming trace может потерять parent context?

46. Как LangChain4j observability отличается по stability?

47. Что наблюдать в MCP?

48. Какие AI SLI бывают?

49. Как расследовать runaway cost?

50. Чем должно завершаться AI observability incident?

---

## Шпаргалка на 30 секунд

- AI observability = health + trajectory + quality.

- HTTP 200 не означает correct answer.

- Root span = logical workflow.

- Children = context, RAG, model, tool, guardrail, validation.

- Metrics только с bounded labels.

- IDs и document refs — traces/logs.

- Prompt/completion content off by default.

- Track requested alias и actual model.

- Track input/output/cached tokens.

- Track TTFT separately.

- Cost per successful task > cost per call.

- RAG: versions, candidates, selected IDs, Recall@K.

- Tool request ≠ authorization ≠ execution.

- Write actions require durable audit.

- Agent: turns, tools, budget, stop reason, loops.

- Refusal ≠ technical error.

- Tail-sample errors, safety and high-cost traces.

- Prompt/model/index/toolset versions обязательны.

- OTel GenAI conventions are evolving — use adapter.

- Production failures become eval cases.

---

## Что почитать дальше

1. [OpenTelemetry GenAI Semantic Conventions repository](https://github.com/open-telemetry/semantic-conventions-genai) — актуальная отдельная спецификация spans, metrics, events, MCP и provider conventions.

2. [OpenTelemetry Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/) — общая модель span names, attributes, metrics и stability.

3. [Spring AI — Observability](https://docs.spring.io/spring-ai/reference/observability/index.html) — ChatClient, Advisors, models, VectorStore, tool observations и content controls.

4. [Spring AI — Tool Calling](https://docs.spring.io/spring-ai/reference/api/tools.html) — tool execution lifecycle, observability и sensitive argument/result controls.

5. [Spring Boot — Observability](https://docs.spring.io/spring-boot/reference/actuator/observability.html) — Micrometer Observation, tracing и Actuator integration.

6. [Micrometer Tracing](https://docs.micrometer.io/tracing/reference/) — bridge, context propagation и tracing API.

7. [OpenTelemetry Java](https://opentelemetry.io/docs/languages/java/) — Java SDK, agent, instrumentation и OTLP export.

8. [OpenAI Agents SDK — Tracing](https://openai.github.io/openai-agents-python/tracing/) — agent, generation, function, guardrail, handoff and custom spans.

9. [LangChain4j — Observability](https://docs.langchain4j.dev/tutorials/observability/) — AI Service events and current experimental API.

10. [OpenTelemetry — Collector](https://opentelemetry.io/docs/collector/) — receiving, processing, sampling, redaction and export pipelines.

11. [OpenTelemetry — Sampling](https://opentelemetry.io/docs/concepts/sampling/) — head and collector-side sampling concepts.

12. [Prometheus — Naming](https://prometheus.io/docs/practices/naming/) — metric naming and dimensional model.

13. [Prometheus — Instrumentation](https://prometheus.io/docs/practices/instrumentation/) — labels, online-serving systems and batch jobs.

14. [OpenTelemetry — W3C Trace Context propagator](https://opentelemetry.io/docs/languages/java/api/#context-propagation) — context propagation in Java.

---

## Недостающие смежные темы

- [[14_AI_Engineering/AI Engineering Master Map|AI Engineering Master Map]] — models, RAG, agents, evals and production architecture.

- [[14_AI_Engineering/AI Engineering Master Map|LLM Evals]] — datasets, graders, slices and release gates.

- [[12_Observability_Production/OpenTelemetry|OpenTelemetry]] — traces, metrics, logs and Collector.

- [[12_Observability_Production/Prometheus Grafana|Prometheus Grafana]] — dashboards, alerts and cardinality.

- [[12_Observability_Production/Structured Logging|Structured Logging]] — event contracts and privacy.

- [[12_Observability_Production/Correlation ID Trace ID|Correlation ID Trace ID]] — request, conversation and task correlation.

- [[14_AI_Engineering/RAG|RAG Master Map]] — ingestion, retrieval, reranking and grounding.

- [[14_AI_Engineering/AI Engineering Master Map|AI Agents]] — turns, tools, handoffs and bounded loops.

- Model Context Protocol — MCP spans, servers, tools and security.

- [[14_AI_Engineering/Spring AI|Spring AI]] — Micrometer observations and Java integration.

- [[14_AI_Engineering/Spring AI|LangChain4j]] — AI Service events and framework adapter.

- [[12_Observability_Production/SLI SLO SLA|SLI SLO SLA]] — technical, quality, safety and cost objectives.

- [[12_Observability_Production/Incident Response|Incident Response]] — AI incident classification and kill switches.

- [[12_Observability_Production/Production Debugging Master Map|Production Debugging Master Map]] — evidence-driven runtime investigation.
