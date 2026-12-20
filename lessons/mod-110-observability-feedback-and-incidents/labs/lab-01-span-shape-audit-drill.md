# lab-01: Span-Shape Audit Drill

**Estimated effort:** 45–60 minutes
**Covers:** [chapter 01 — OpenTelemetry Gen-AI + OpenInference: The Span Vocabulary a Debugger Needs](../01-otel-genai-and-openinference-span-vocabulary.md), §"The unit-of-work rule," §"The OTel GenAI attribute set," §"The on every LLM span — the app-owned additions," §"The prompt / response payload — event or attribute?," §"On every retrieval span," §"On every tool-call span," §"On every guardrail span," §"Auto-instrumentation and where it stops," and §"Anti-patterns."

## Objective

Build the reflex of reading a one-page `docs/span-shape.md` for an LLM feature and deciding, in under five minutes per file, whether the shape will let the on-call answer the five debugger-shaped questions from [exercise-01](../exercises/exercise-01-otel-genai-instrumentation-for-a-feature.md) — or whether it collapses retrieval-fail into generation-fail, hides provider alias swaps, leaks raw user IDs, or runs the payload through two carriers at double cost. You will audit a pre-written pack of six candidate span-shape docs, label each against the chapter-01 failure modes, and write the smallest fix per file. The deliverable is a short memo, not an instrumentation PR — the drill is the audit, not the rebuild.

This is the pre-implementation drill underneath [exercise-01](../exercises/exercise-01-otel-genai-instrumentation-for-a-feature.md). The exercise asks you to ship the instrumentation; this lab isolates the reflex you need before you can review a peer's span-shape PR with confidence — reading a `docs/span-shape.md` and spotting the lines that will leave the on-call blind the next time an incident fires.

## Prerequisites

- You have read [chapter 01](../01-otel-genai-and-openinference-span-vocabulary.md) in full, especially §"The unit-of-work rule," §"The OTel GenAI attribute set," §"The app-owned additions," §"The prompt / response payload — event or attribute?," §"On every retrieval / tool / guardrail span," §"Auto-instrumentation and where it stops," and §"Anti-patterns."
- You do **not** need a provider account, a running feature, or any runtime for this lab — the deliverable is a Markdown memo. ~45–60 minutes of reading and writing.

## Expected outputs

- A directory `~/mod-110-lab-01/` with:
  - `audit.md` — one entry per candidate file, labelling the failure mode(s) by number and offering the smallest fix per file.
  - `summary.md` — a short closing table (file × failure modes) and a one-paragraph note on *which failure mode you found yourself most tempted to let slide*.

## Step 1 — Create the workspace

```bash
mkdir -p ~/mod-110-lab-01
cd ~/mod-110-lab-01
```

**Checkpoint:** `~/mod-110-lab-01` exists and is your working directory.

## Step 2 — Fix the rubric

Before you read any files, write the rubric in a scratch file. The disciplines the audit is scoring against:

**Required fields a sound span-shape doc includes** (chapter 01 §"The whole thing in code," §"Auto-instrumentation and where it stops"):

- A **Unit-of-work decomposition** paragraph naming the per-turn span shape: one outer turn span (`SERVER` / `INTERNAL`), one retrieval span per retrieval call, one LLM span per generation, one tool span per invocation, one guardrail span per classifier invocation. Chapter 01: *"about ten spans for a rich turn. That is the right order of magnitude."*
- A **Per-span-kind attribute table** listing the required `gen_ai.*`, `openinference.*`, and `app.*` attributes for each span kind. On every LLM span: `gen_ai.system`, `gen_ai.request.model`, **`gen_ai.response.model`**, `gen_ai.operation.name`, `gen_ai.usage.input_tokens` / `output_tokens` / `cached_input_tokens`, `gen_ai.response.id`, `gen_ai.response.finish_reasons`, plus `app.feature` / `app.surface` / `app.tenant_id` / `app.user.id_hash` / `app.prompt.id` / `app.prompt.template_hash` / `app.cost.usd` / `app.pricing_version`, plus the mod-109 latency components (`app.latency.ttft_ms`, `app.latency.tpot_ms`, `app.latency.total_ms`, `app.retry.attempt_number`). On every retrieval span: `openinference.span.kind = RETRIEVER`, `retrieval.query` (scrubbed), `retrieval.k`, `retrieval.index`, and **per-hit** `retrieval.documents.{i}.document.id` / `document.score` / truncated `document.content`. On every tool span: `openinference.span.kind = TOOL`, `tool.name`, `tool.parameters` (secrets pre-scrubbed), `app.tool.status`, `app.tool.round_trip_ms`. On every guardrail span: `openinference.span.kind = GUARDRAIL`, `guardrail.name`, `guardrail.decision`, `guardrail.categories`, `guardrail.threshold`, `guardrail.model_version`.
- A **Payload-carrier decision** line naming *one* carrier for prompt / response content — either OpenInference message attributes (`llm.input_messages.*`, `llm.output_messages.*`) OR OTel GenAI span events (`gen_ai.content.prompt`, `gen_ai.content.completion`), not both. Chapter 01: *"Pick one carrier for prompts and one for responses per surface and stick with it. The failure mode is emitting the same content twice (once as event, once as attribute), which doubles the storage cost and creates two sources of truth to keep in sync."*
- A **Hashing / PII boundary** line naming where raw user IDs become hashes. Chapter 01: *"Never send a raw user ID or email into the trace backend ... Hash and salt at the SDK boundary."* The doc must name the salt location (outside the trace) and show the wrapper or span processor that enforces it.
- An **Auto-instrumentation + app-attribution split** section naming which provider SDK is auto-instrumented and which spans are hand-written (retrieval / tool / guardrail) with a span processor decorating auto-generated LLM spans with `app.*` at export time. Chapter 01: *"The right posture is: auto-instrumentation for the provider SDK, hand-written spans for retrieval / tool / guardrail / product-attribution, and a span processor that decorates every auto-generated LLM span with the `app.*` attributes at export time."*
- A **Retrieval-content truncation** rule — truncate `retrieval.documents.*.document.content` to a bounded size (chapter 01: *"512–2048 characters per hit"*; the full content is derivable from `document.id`). Without the truncation, long documents blow past sane span sizes and the trace-budget burn in chapter 02 becomes a certainty.
- An **Owner and revisit** line with a named team *and* a next-review date. The span shape is a shared contract — its drift between features is the shape-collision chapter 01 explicitly warns about.

**The eight span-shape failure modes to score each file against** (numbered 1–8 so you can label the audit rows):

1. **One span per turn (unit-of-work too coarse).** Retrieval, LLM, tool calls, guardrail all folded into a single `process_turn` / `handle_request` / `llm_call` span. Chapter 01's named anti-pattern verbatim: *"One giant span per turn. Retrieval, LLM call, tool calls all folded into a single 'process_turn' span. When the answer is wrong, you cannot tell which sub-step failed. Every unit of work gets its own span."* The dual failure mode — one span per SSE chunk — is also anti-pattern-named; flag either extreme.
2. **No `gen_ai.response.model` on LLM spans** (provider alias-swap blind spot). The doc lists `gen_ai.request.model` but not `gen_ai.response.model`, or treats them as the same field. Chapter 01: *"If your telemetry only records `gen_ai.request.model`, the provider alias-swap is invisible."* And the anti-pattern verbatim: *"No `gen_ai.response.model`. Provider alias-swaps silently roll under you. The 'why did the tone of the answers change overnight' incident becomes a two-day investigation."* Downstream, chapter 04 Playbooks 3 and 5 both detect from this field; its absence is multiple playbooks blind.
3. **No per-hit retrieval score** (retrieval-fail collapsed into generation-fail). The retrieval span lists `retrieval.query`, `retrieval.k`, maybe `retrieval.index`, but no `retrieval.documents.{i}.document.score`. Chapter 01's anti-pattern verbatim: *"No retrieval scores on the span. Retrieval failures look like LLM failures. Every hit gets `document.score` at minimum."* The specific debugger-walkthrough question this breaks: *"show me every LLM call where the top-1 retrieval score was below 0.4"* becomes unanswerable from the trace.
4. **Raw user IDs / emails on spans** (DSAR and DPA risk). The doc either sets `user.id` or `user.email` directly on the span or is silent on hashing — no `app.user.id_hash` attribute, no mention of salt / SDK-boundary hashing. Chapter 01's anti-pattern verbatim: *"Raw user IDs and emails on spans. A DSAR request three months from now becomes a trace-backend migration. Hash at the SDK boundary; store the salt separately."* The chapter 02 scrub matrix lists these as `Drop (should never be set — hash upstream)` with a tripwire attribute; a doc that permits them at emission time is working against both chapters.
5. **Prompt / response content emitted twice** (OpenInference attribute *and* OTel event). The doc configures `llm.input_messages.*` *and* `gen_ai.content.prompt` events on the same spans, or is silent on the choice. Chapter 01's anti-pattern verbatim: *"Prompt / response content emitted twice — once as an OpenInference attribute, once as an OTel event. Doubles the payload cost. Pick one carrier per surface."* The downstream consequence is immediate trace-budget doubling (chapter 02) and two sources of truth to keep in sync.
6. **Auto-instrumentation only, no app-attribution span processor** (product attribution blind). Auto-instrumentation is turned on for the provider SDK, no span processor decorates auto-generated LLM spans with `app.feature`, `app.surface`, `app.tenant_id`, `app.prompt.id`, `app.cost.usd`. Chapter 01's anti-pattern verbatim: *"Auto-instrumentation only. Provider spans are green, product attribution is missing, and you cannot answer 'what is p95 TTFT for the support_agent_v3 feature on tenant XYZ.' Layer product attributes on every span."* The debugger-walkthrough question "which tenants have the highest tool-call error rate" is unanswerable without this.
7. **Attribute-name drift between services** (rollups impossible). The chat service names its prompt `prompt`, the summariser names it `input`, the reranker names it `messages`. The doc lists the feature's attribute names but is clearly not aligned with the OTel GenAI / OpenInference vocabulary, or the doc shows the feature naming its own ad-hoc field (`chat_input`, `response_text`, `kb_query`) that doesn't match either semconv. Chapter 01's anti-pattern verbatim: *"Different attribute names in every service. `prompt` in the chat service, `input` in the summariser, `messages` in the reranker. Rollups across services are impossible. Adopt OTel GenAI / OpenInference names once and enforce them via a linter or a wrapper library."*
8. **Retrieval-content stored unbounded (or guardrail / tool decision missing).** `retrieval.documents.{i}.document.content` is written full-length to the span, OR the guardrail span is missing entirely (so a classifier that blocks the response is invisible in the trace), OR the tool span is missing `app.tool.status` / `app.tool.round_trip_ms`. The chapter's rule: *"Truncate document content to a bounded length (usually 512–2048 characters per hit) before writing it to the span, or the payload will blow past sane span sizes."* And on guardrails: *"When the false-positive alert in chapter 04 fires, this span is what the on-call opens to see whether the classifier or the provider layer over-blocked. Without the span, both layers are invisible from the trace UI."* And on tools: *"a trace without tool spans reads as one opaque long span and you spend twenty minutes reconstructing what happened from the LLM prompt payload."*

A file is clean only when every required field is present *and* none of the eight failure modes applies. "Clean" is a signal of confidence, not laziness — a file that is sound should be called sound.

## Step 3 — Read the six candidate sketches

Paste the following into `candidates.md` in your workspace so you can annotate alongside it. Each sketch is drawn from the shapes real teams ship on their first `docs/span-shape.md` PR. Two of the six are soundly-written (control cases); four hide one or more of the failure modes. Do not assume every file has a bug.

The target feature varies file to file; read each doc's top-line context to anchor the audit. Assume PR-gate context: these sketches land in `docs/span-shape.md` for a feature review.

```markdown
# S1 — span-shape — support-chat agent — v1 — 2026-11-05
Feature: `support_agent_v3`. Surface: streaming SSE chat. Provider: OpenAI
direct (primary) + Anthropic Bedrock (fallback via mod-108 router).

## Unit-of-work decomposition (per turn)
- 1 outer turn span (`SERVER` kind): request handler.
- 1 retrieval span (`openinference.span.kind = RETRIEVER`): embedding +
  support-articles-v3 vector store + Cohere rerank-3.
- 1 LLM span (`openinference.span.kind = LLM`) per generation; agent may
  re-prompt once after a tool failure, producing a second LLM span.
- 1 tool span (`openinference.span.kind = TOOL`) per invocation. Today:
  `search_kb`, `escalate_to_human`.
- 1 guardrail span (`openinference.span.kind = GUARDRAIL`) per classifier
  invocation (Llama Guard 3 on output).

Rich turn ≈ 6–10 spans. Context propagates via OTel SDK — no in-house
trace IDs.

## Attribute set — LLM span
`gen_ai.system`, `gen_ai.request.model`, `gen_ai.response.model`,
`gen_ai.operation.name`, `gen_ai.request.temperature`,
`gen_ai.request.max_tokens`, `gen_ai.usage.input_tokens`,
`gen_ai.usage.output_tokens`, `gen_ai.usage.cached_input_tokens`,
`gen_ai.response.id`, `gen_ai.response.finish_reasons`,
`app.feature`, `app.surface`, `app.tenant_id`, `app.user.id_hash`,
`app.session.id_hash`, `app.prompt.id`, `app.prompt.template_hash`,
`app.cost.usd`, `app.pricing_version`,
`app.latency.ttft_ms`, `app.latency.tpot_ms`, `app.latency.total_ms`,
`app.retry.attempt_number`.

## Attribute set — retrieval span
`openinference.span.kind = RETRIEVER`, `retrieval.query` (scrubbed via
mod-107 scrubber), `retrieval.k = 6`, `retrieval.index = support-articles-v3`,
`retrieval.rerank.model = cohere-rerank-3`. Per hit:
`retrieval.documents.{i}.document.id`,
`retrieval.documents.{i}.document.score`,
`retrieval.documents.{i}.document.content` (truncated to 1024 chars),
`retrieval.documents.{i}.document.metadata` (JSON).

## Attribute set — tool span
`openinference.span.kind = TOOL`, `tool.name`, `tool.description`,
`tool.parameters` (secrets pre-scrubbed by the wrapper),
`app.tool.status ∈ {ok, error, timeout, rejected_by_guard}`,
`app.tool.round_trip_ms`, `app.tool.error.class` (on error only).

## Attribute set — guardrail span
`openinference.span.kind = GUARDRAIL`, `guardrail.name = output_moderation_v2`,
`guardrail.decision ∈ {allow, block, retract}`, `guardrail.categories`
(categories that fired), `guardrail.threshold = 0.6`,
`guardrail.model_version = llama-guard-3-8b`.

## Payload carrier
OpenInference message attributes only: `llm.input_messages.{i}.message.role`,
`llm.input_messages.{i}.message.content`, `llm.output_messages.{i}.*`.
OTel GenAI `gen_ai.content.*` events are **disabled** in our OpenAI
auto-instrumentation init. One carrier per surface — see `tests/test_payload_audit.py`
which fails if both carriers fire on the same span.

## Hashing / PII boundary
User IDs hashed at the wrapper boundary via `sha256(salt + user_id)`.
The salt lives in `obs-salt` secret (outside the trace backend). The
mod-110 chapter-02 scrubbing span processor runs before export and
raises `app.scrub.dropped_raw_id = true` if any `user.id` / `user.email`
slips through — count-alert > 0.

## Auto-instrumentation + app-attribution split
- `openinference-instrumentation-openai` auto-instrumented for the LLM
  calls.
- `openinference-instrumentation-bedrock` auto-instrumented for the
  Anthropic fallback path.
- Retrieval, tool, and guardrail spans are hand-written via the
  `observability.spans` wrapper library.
- A span processor reads request-scoped context (`ContextVar`) and
  decorates every auto-generated LLM span with the `app.*` attributes at
  export time.

## Owner and revisit
Owner: Applied AI team (`@ai-apps`). Reviewed: 2026-11-05. Next review:
2027-02-05.
```

```markdown
# S2 — span-shape — the feature — 2026-11-05

## Spans
One span per user turn: `llm.handle_request`.

## Attributes on the span
`model`, `prompt`, `response`, `user`, `duration_ms`, `status`.

## Hashing
TBD.

## Provider SDK
OpenAI auto-instrumentation is on.

## Owner and revisit
Owner: TBD. Next review: TBD.
```

```markdown
# S3 — span-shape — code-completion inlay — v2 — 2026-11-05
Feature: `inlay_v2`. Surface: IDE inline completion, non-streaming.
Provider: OpenAI direct. No tool calls, no retrieval, no guardrails
(the whole surface is a single-shot `gpt-4o-mini` call).

## Unit-of-work decomposition (per completion)
- 1 outer span (`SERVER` kind): request handler.
- 1 LLM span (`openinference.span.kind = LLM`): the `gpt-4o-mini` call.

That is the full shape. No retrieval span (no retrieval). No tool span
(no tool). No guardrail span (no classifier — IDE surface, policy is
upstream in the completion-moderation layer, documented separately).

## Attribute set — LLM span
`gen_ai.system = openai`, `gen_ai.request.model`, `gen_ai.response.model`,
`gen_ai.operation.name = chat`, `gen_ai.usage.input_tokens`,
`gen_ai.usage.output_tokens`, `gen_ai.usage.cached_input_tokens`,
`gen_ai.response.id`, `gen_ai.response.finish_reasons`,
`app.feature = inlay_v2`, `app.surface = ide`, `app.tenant_id`,
`app.user.id_hash`, `app.prompt.id`, `app.prompt.template_hash`,
`app.cost.usd`, `app.pricing_version`,
`app.latency.total_ms` (TTFT / TPOT not budgeted — non-streaming surface,
per mod-109 chapter 01's inlay example).

## Payload carrier
OpenInference message attributes only. OTel GenAI `gen_ai.content.*` events
are disabled.

## Hashing / PII boundary
User IDs hashed at the wrapper boundary. Salt in `obs-salt` secret.
Chapter-02 scrubbing processor runs before export with the tripwire.

## Auto-instrumentation + app-attribution split
`openinference-instrumentation-openai` auto-instrumented; span processor
decorates auto-generated spans with `app.*` from a `ContextVar` set at the
request boundary.

## Retrieval-content truncation
N/A — surface has no retrieval.

## Owner and revisit
Owner: IDE Platform (`@ide-platform`). Reviewed: 2026-11-05. Next review:
2027-02-05.
```

```markdown
# S4 — span-shape — summariser — 2026-11-05
Feature: nightly summariser (batch-eligible per mod-109 chapter 03).
Provider: OpenAI batch endpoint.

## Unit-of-work decomposition (per batch item)
- 1 outer span (`INTERNAL` kind): batch-item processor.
- 1 retrieval span: RAG lookup on the knowledge corpus.
- 1 LLM span: the summarisation call.
- 1 guardrail span: PII classifier on the output.

(No tool calls in this surface.)

## Attribute set — LLM span
`gen_ai.system = openai`, `gen_ai.request.model`,
`gen_ai.operation.name = chat`, `gen_ai.usage.prompt_tokens` (sic),
`gen_ai.usage.completion_tokens` (sic), `gen_ai.response.id`,
`app.feature = nightly_summariser`, `app.surface = batch`,
`app.tenant_id`, `app.user.email`, `user.name`, `app.prompt.id`,
`app.cost.usd`, `app.pricing_version`,
`app.latency.total_ms`.

## Attribute set — retrieval span
`openinference.span.kind = RETRIEVER`, `kb_query` (the retrieval query
string), `top_hits` (JSON-encoded array of hit IDs), `retrieval.index`.

## Payload carrier
`gen_ai.content.prompt` events and `gen_ai.content.completion` events,
plus `llm.input_messages.*` and `llm.output_messages.*` attributes.
(Two carriers; keeping both while we migrate.)

## Hashing / PII boundary
We send `app.user.email` and `user.name` for support-ticket cross-reference.
No hashing. (Internal-only surface; employees run it; trace backend is in
our VPC.)

## Auto-instrumentation + app-attribution split
`openinference-instrumentation-openai` auto-instrumented. App-attribution
attributes are set manually in each feature's handler.

## Retrieval-content truncation
Full document content on the span (chunks are already short, ~400 chars
average).

## Owner and revisit
Owner: Data Platform (`@data-platform`). Reviewed: 2026-11-05. Next
review: 2027-11-05.
```

```markdown
# S5 — span-shape — RAG Q&A — v3 — 2026-11-05
Feature: `kb_qa_v3`. Surface: web portal Q&A over a product-doc corpus.
Provider: Anthropic direct.

## Unit-of-work decomposition (per turn)
- 1 outer turn span (`SERVER` kind).
- 1 retrieval span (`openinference.span.kind = RETRIEVER`): embedding +
  product-docs vector store.
- 1 LLM span (`openinference.span.kind = LLM`): the Claude generation.
- 1 tool span (`openinference.span.kind = TOOL`) per invocation
  (`fetch_page` is the only tool).
- 1 guardrail span (`openinference.span.kind = GUARDRAIL`): Llama Guard 3
  on output.

## Attribute set — LLM span
`gen_ai.system = anthropic`, `gen_ai.request.model`,
`gen_ai.response.model`, `gen_ai.operation.name = chat`,
`gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`,
`gen_ai.usage.cached_input_tokens`, `gen_ai.response.id`,
`gen_ai.response.finish_reasons`,
`app.feature`, `app.surface`, `app.tenant_id`, `app.user.id_hash`,
`app.prompt.id`, `app.prompt.template_hash`,
`app.cost.usd`, `app.pricing_version`,
`app.latency.ttft_ms`, `app.latency.tpot_ms`, `app.latency.total_ms`,
`app.retry.attempt_number`.

## Attribute set — retrieval span
`openinference.span.kind = RETRIEVER`, `retrieval.query` (scrubbed),
`retrieval.k = 8`, `retrieval.index = product-docs-v4`. Per hit:
`retrieval.documents.{i}.document.id`,
`retrieval.documents.{i}.document.content` (truncated to 1024 chars),
`retrieval.documents.{i}.document.metadata`.

## Attribute set — tool span
`openinference.span.kind = TOOL`, `tool.name`, `tool.parameters`
(secrets pre-scrubbed), `app.tool.status`, `app.tool.round_trip_ms`.

## Attribute set — guardrail span
`openinference.span.kind = GUARDRAIL`, `guardrail.name`,
`guardrail.decision`, `guardrail.categories`, `guardrail.threshold`,
`guardrail.model_version`.

## Payload carrier
OpenInference message attributes only. OTel GenAI `gen_ai.content.*`
events disabled. One carrier per surface; test guards against both firing.

## Hashing / PII boundary
Hashed at wrapper. Salt outside the trace backend. Chapter-02 scrubbing
processor + tripwire.

## Auto-instrumentation + app-attribution split
Anthropic auto-instrumentation on; span processor decorates auto-generated
spans with `app.*` from a `ContextVar`.

## Retrieval-content truncation
1024 chars per hit.

## Owner and revisit
Owner: Docs AI (`@docs-ai`). Reviewed: 2026-11-05. Next review:
2027-02-05.
```

```markdown
# S6 — span-shape — chat-panel — 2026-11-05
Feature: `chat_panel`. Surface: in-app chat panel. Provider: OpenAI.

## Unit-of-work decomposition (per turn)
- 1 outer span.
- 1 retrieval span.
- 1 LLM span per generation.
- 1 tool span per invocation.
- 1 guardrail span.

## Attribute set — LLM span
`gen_ai.system`, `gen_ai.request.model`, `gen_ai.response.id`,
`gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`,
`app.feature`, `app.surface`, `app.tenant_id`, `app.user.id_hash`,
`app.prompt.id`, `app.cost.usd`, `app.pricing_version`,
`app.latency.ttft_ms`, `app.latency.tpot_ms`, `app.latency.total_ms`,
`app.retry.attempt_number`.

## Attribute set — retrieval span
`openinference.span.kind = RETRIEVER`, `retrieval.query` (scrubbed),
`retrieval.k`, `retrieval.index`. Per hit:
`retrieval.documents.{i}.document.id`,
`retrieval.documents.{i}.document.content` (truncated to 2048 chars).

## Attribute set — tool span
`tool.name`, `tool.parameters` (secrets pre-scrubbed), `app.tool.status`,
`app.tool.round_trip_ms`.

## Attribute set — guardrail span
`openinference.span.kind = GUARDRAIL`, `guardrail.name`,
`guardrail.decision`, `guardrail.categories`, `guardrail.threshold`,
`guardrail.model_version`.

## Payload carrier
OpenInference message attributes. OTel GenAI events disabled.

## Hashing / PII boundary
Hashed at wrapper. Salt external. Tripwire on.

## Auto-instrumentation + app-attribution split
OpenAI auto-instrumentation on; span processor decorates auto-generated
spans with `app.*` from a `ContextVar`.

## Retrieval-content truncation
2048 chars per hit.

## Owner and revisit
Owner: App Team (`@app`). Reviewed: 2026-11-05. Next review: 2027-02-05.
```

**Checkpoint:** `candidates.md` contains the six sketches above, each labelled `S1`..`S6`.

## Step 3b — Pick the clean ones first

Before auditing for failures, identify the files that *do not* violate any failure mode and whose required fields are all present. This is deliberate: if you cannot pick the clean ones, your rubric is giving false positives, and that is the most expensive kind of review comment.

Jot your guess in `audit.md` as a one-line answer ("Clean: Sn, Sn.") before you write any per-file entries.

## Step 4 — Write the audit

Open `audit.md`. For each of the six files, write an entry in this shape:

```markdown
### S1 — span-shape (support_agent_v3)

**Failure modes:** none.

**Required fields:** Unit-of-work decomposition (six-to-ten spans, outer
turn + retrieval + LLM + tool + guardrail) ✓; LLM-span attribute set
including `gen_ai.response.model` ✓; retrieval per-hit score + id +
truncated content ✓; tool `app.tool.status` + `round_trip_ms` ✓;
guardrail decision + categories + model_version ✓; one payload carrier
(OpenInference only, with a test guarding both) ✓; hashing at wrapper +
salt outside trace + tripwire on ✓; auto-instrumentation + span-processor
decoration ✓; retrieval-content truncated to 1024 chars ✓; owner +
quarterly review ✓.

**Diagnosis:** clean. The shape matches the chapter's canonical rich-turn
decomposition; both `request.model` and `response.model` are present; the
tripwire + salt-outside-trace combination addresses chapter-01's "raw user
IDs" anti-pattern and plugs into chapter-02's scrubbing matrix without
duplication; the payload-carrier choice is enforced by a test, not just by
convention.
```

Three rules for your entries:

- **Name each failure mode by number** (1–8 from the rubric above). Reviewers scan for mode numbers before they scan for prose.
- **Walk the required-fields checklist in one line.** If your diagnosis is more than six or seven sentences, you are writing a redesign memo, not an audit.
- **The smallest fix is a sentence**, not a rewritten spec. If your fix is longer than the file, you are rebuilding, not auditing.

For the clean files, say so explicitly — do not leave the entry blank. If one of the positive invariants is thin (e.g. the guardrail section is absent because the surface has no classifier), note it as a *polish* rather than a failure.

Write entries for S1 through S6 before you compare with the reference.

## Step 5 — Check your audit against the reference

After your audit is written, compare against the reference. Do **not** read this before step 4 — the drill fails if you reverse-engineer the answers.

Click through the collapsible when ready:

<details>
<summary>Reference audit</summary>

- **S1 — support-chat agent.** Clean. Unit-of-work shape matches chapter 01's canonical 6–10-span rich turn; every LLM-span attribute the chapter names is present (both `request.model` and `response.model`, usage including `cached_input_tokens`, response ID, finish reasons, full app-attribution block with prompt hash, cost + pricing version, mod-109 latency components, retry attempt); retrieval span carries per-hit `document.score` plus truncated content; tool span has `app.tool.status` and `round_trip_ms`; guardrail span has decision, categories, threshold, and `model_version`; payload carrier is OpenInference only with a test guarding both; hashing is at the wrapper boundary with the salt in a separate secret and the chapter-02 tripwire on; auto-instrumentation handles the provider SDK, hand-written spans handle retrieval / tool / guardrail, and a span processor decorates auto-generated LLM spans with `app.*` from a `ContextVar`. Owner is named and the review is quarterly.

- **S2 — "the feature."** Failure modes **1** (unit-of-work too coarse — one `llm.handle_request` span rolls up everything, exactly the chapter's "too coarse" extreme), **2** (no `gen_ai.response.model` — just `model`, and even that is the wrong attribute name), **3** (no retrieval span at all, let alone per-hit scores), **4** (`user` as a raw attribute on the span, no hashing anywhere — the doc even says "TBD"; the chapter-01 anti-pattern verbatim), **6** (no app-attribution span processor — "OpenAI auto-instrumentation is on" is the whole plan; the "Auto-instrumentation only" anti-pattern verbatim), **7** (attribute names are the ad-hoc shapes the chapter warns against: `model`, `prompt`, `response`, `user`, `duration_ms`, `status` — none of these are OTel GenAI or OpenInference names; "`prompt` in the chat service, `input` in the summariser" anti-pattern verbatim), **8** (no guardrail span, no tool span, no retrieval span of any kind — the whole decomposition is missing). Required fields: unit-of-work ✗, attribute set ✗, payload carrier ✗, hashing ✗, auto-instrumentation + split ✗ (no processor), retrieval truncation ✗, owner ✗ (TBD). **Fix (smallest):** reject the PR; this is a template-skeleton submission, not a span-shape decision note. The author needs to walk the chapter-01 unit-of-work rule, choose the four hand-written span kinds and their attribute sets, pick a payload carrier, land the wrapper library, and assign the file an owner before the next review.

- **S3 — code-completion inlay.** Clean. The surface is deliberately simple (no retrieval, no tools, no guardrail — a single `gpt-4o-mini` call) and the shape matches that honestly: one outer + one LLM span. The chapter is explicit that "about ten spans for a rich turn" is the *order of magnitude*, not a floor — a simple surface produces two spans and that is fine so long as every unit of work is represented. Both `request.model` and `response.model` are present; the chapter's inlay-specific latency guidance from mod-109 chapter 01 is respected (no TTFT/TPOT budget on non-streaming) and reflected on the span; the payload carrier is single; hashing / scrubbing is at the wrapper with the tripwire; auto-instrumentation + processor split is explicit. This is the chapter's rule applied correctly to a simpler surface — not a failure of "missing spans" but a deliberate match to the surface. (Polish only: an explicit `app.scrub.dropped_raw_id` metric reference in the hashing paragraph would make the chapter-02 integration even clearer, but that's a cross-ref, not a gap.)

- **S4 — nightly summariser.** Failure modes **4** (`app.user.email` and `user.name` as raw attributes on the LLM span — the "internal-only surface, trace backend in our VPC" rationale is the exact argument chapter 01 rejects: *"Never send a raw user ID or email into the trace backend. The vendor's system is a data-processor with a DPA of its own; anything you send flows through it."* Even an internal-VPC backend is still a data-processor relative to the DSAR obligations, and "we'll fix it later" is the shape that becomes a trace-backend migration), **5** (the payload-carrier section says "two carriers; keeping both while we migrate" — the chapter's "Prompt / response content emitted twice" anti-pattern verbatim; migrations happen but the current state is the doubled-cost state and must be flagged), **6** (app-attribution attributes are "set manually in each feature's handler" — not a span processor; this is the "auto-instrumentation only" anti-pattern in the mirror form, where manual per-handler attribution drifts across features and the next feature forgets), **7** (`kb_query`, `top_hits` are ad-hoc attribute names on the retrieval span — chapter 01's retrieval vocabulary is `retrieval.query`, `retrieval.documents.*.document.*`; and on the LLM span `gen_ai.usage.prompt_tokens` / `completion_tokens` are the pre-semconv OpenAI names, not the current `gen_ai.usage.input_tokens` / `output_tokens`), **8** (`top_hits` is "a JSON-encoded array of hit IDs" with no per-hit `document.score` attribute surfaced for filtering — the debugger-walkthrough question "top-1 retrieval score below 0.4" is unanswerable from the trace; retrieval-content truncation is also absent — "chunks are already short" is an assumption that will break the first time a corpus adds longer chunks), plus review cadence is **yearly** (a yearly review is a fossil per chapter 01). **Fix:** reject; hash `app.user.id_hash` at the wrapper and drop `email` / `name` from the span (the chapter-02 tripwire will catch any that slip through); pick one payload carrier and disable the other now (every day of two-carrier emission is doubled payload cost against the trace budget); move app-attribution to a span processor keyed on a `ContextVar`; rename the retrieval attributes to the chapter-01 vocabulary and surface per-hit `document.score` as a first-class per-i attribute (not buried inside a JSON array); tighten the review cadence to quarterly.

- **S5 — RAG Q&A.** Failure mode **3** (no per-hit `retrieval.documents.{i}.document.score` on the retrieval span — the attribute set lists `document.id`, `document.content`, `document.metadata` but omits the score. The chapter's anti-pattern verbatim: *"No retrieval scores on the span. Retrieval failures look like LLM failures. Every hit gets `document.score` at minimum."* This is a single-row miss on an otherwise careful spec, but on a RAG surface it is the single most load-bearing attribute — without it the on-call cannot tell retrieval-fail from generation-fail, and the chapter-03 dedup key `top_retrieved_doc_ids` is still available but the chapter-03 `hallucinated_source` triage query that filters on `top-1 score < 0.5` is blind). Everything else is solid: unit-of-work shape is canonical; both `request.model` and `response.model` present; tool + guardrail spans fully attributed; one payload carrier; hashing + tripwire; auto-instrumentation + processor split; retrieval content truncated to 1024; owner + quarterly review. **Fix:** add `retrieval.documents.{i}.document.score` to the per-hit attribute list on the retrieval span and update the wrapper to emit it. Single-line fix, load-bearing effect.

- **S6 — chat-panel.** Failure mode **2** (no `gen_ai.response.model` on the LLM span attribute list — the file shows `gen_ai.request.model` only, which makes the provider-alias-swap incident invisible exactly as chapter 01 names). Everything else checks out at the field-presence level: unit-of-work shape is canonical; usage input/output tokens present (no `cached_input_tokens` but that's optional per-provider); response ID present; app attribution complete; mod-109 latency components present; retrieval span carries per-hit `document.id` + `document.content` + per-hit `document.score` (implicit in the "per hit" line — nothing says it's missing); tool + guardrail spans fully attributed; one payload carrier; hashing + tripwire; auto-instrumentation + processor split; retrieval truncated to 2048 (upper bound of the chapter's 512–2048 range); owner + quarterly review. **Fix:** add `gen_ai.response.model` to the LLM-span attribute list and update the wrapper to emit `resp.model` after the call. Single-line fix. (Also consider adding `gen_ai.response.finish_reasons` for completeness; its absence is not a failure-mode miss but it is the chapter-01 field that answers "did the model stop because it hit length or because it was done.")

Clean set: **S1, S3**. (Two of six. S2 is rejected on the full anti-pattern list — one-span-per-turn, raw user, auto-instrumentation only, ad-hoc attribute names, missing span kinds, no owner. S4 is rejected on the raw-user leak, two-carrier payload, manual per-handler attribution, ad-hoc retrieval vocabulary, unbounded retrieval content, and yearly review. S5 and S6 are each single-failure-mode misses — load-bearing but one-line fixes.)

</details>

If your audit misses any item on the reference, the gap is the reflex to work on. The common ones:

- **Letting S2 stand as "a draft that will get filled in later."** The chapter's whole point is that the span shape is a *shared contract* — a skeleton submission does not become a contract and the review is the moment to reject. The TBDs on owner / hashing are the tells, but the real failure is already in the one-span-per-turn and raw-`user` design.
- **Reading S3's "no retrieval / tool / guardrail span" as missing coverage.** The surface *has* no retrieval, no tools, no classifier — the two-span shape is the honest decomposition of a simple surface. Chapter 01's rule is "one span per unit of work that can fail on its own"; if there are only two units of work, there are only two spans. Rejecting S3 for "missing span kinds" would be a false positive.
- **Forgiving S4's raw email because "internal-only, our own VPC."** The chapter is explicit that a trace backend is a data-processor regardless of VPC; the DSAR / DPA shape does not care about network topology. The "we'll hash later" line is how teams end up with a trace-backend migration a year later.
- **Missing S4's double payload.** "We're migrating" is a legitimate operational state but the audit's job is to flag the current cost — two carriers is doubled payload against the trace budget *today*, and the chapter-02 budget anti-pattern specifically names "No trace budget at all" as the shape that lets costs balloon silently.
- **Reading S6's single-attribute miss as a minor nit.** The absence of `gen_ai.response.model` is a single line, but it is the line chapter 01 and chapter 04 both depend on to catch provider alias swaps. Treat single load-bearing attributes with the same seriousness as structural issues.

**Checkpoint:** `audit.md` has six entries covering S1–S6. Each entry either names at least one failure mode with its rubric number and offers the smallest fix, or says "clean" and walks the required-fields checklist that clears it.

## Step 6 — Write the summary

Open `summary.md` and produce a two-part artefact.

**Part 1 — the file × failure-mode matrix.** One row per file, columns for the eight failure modes (1–8). Mark cells with `x` (violates) or blank (clean). A clean row has no `x`s.

```markdown
| File | 1 one-span | 2 no-resp-model | 3 no-score | 4 raw-user | 5 double-payload | 6 no-attr-proc | 7 name-drift | 8 unbounded/missing |
|------|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| S1   |   |   |   |   |   |   |   |   |
| S2   | x | x | x | x |   | x | x | x |
| S3   |   |   |   |   |   |   |   |   |
| S4   |   |   |   | x | x | x | x | x |
| S5   |   |   | x |   |   |   |   |   |
| S6   |   | x |   |   |   |   |   |   |
```

(Your matrix should match the reference unless you spotted something extra — it is fine to be stricter; the drill is about not being more permissive.)

**Part 2 — the honest paragraph.** One short paragraph (three to five sentences) answering: *which of the eight failure modes were you most tempted to let slide, and what argument did you have to overrule?* Example shape, in your own words:

> "S6's missing `gen_ai.response.model` was the easiest to let slide — the file is otherwise careful, everything else is in place, and the attribute itself is one line. What I had to remind myself is that chapter 01 and chapter 04 both name this attribute as the one-line answer to 'did the provider silently roll the alias,' and the "tone-of-the-answers-changed-overnight" incident reduces from a two-day investigation to a single query *only* when both `request.model` and `response.model` are on the span. One-line misses on load-bearing attributes are still load-bearing misses; the span shape is only as good as the debugger-shaped questions it can answer."

That paragraph is the reflex the drill cements. The failure mode you are tempted to forgive is the one that ships to production.

## Checkpoint (lab-level)

You are done when all of the following hold:

1. `audit.md` has six entries covering S1–S6. Each entry either names at least one failure mode with its rubric number and offers the smallest fix, or says "clean" and walks the required-fields checklist that clears it.
2. The clean file(s) you picked are a subset of the reference set (S1, S3).
3. `summary.md` has the file × failure-mode matrix and the honest paragraph.
4. You did not read the reference section before writing your audit.

If all four hold, you have the reflex chapter 01 asks for: *reading a span-shape doc the way a reviewer will — not as "here's what the author meant," but as "here is the shape, here is the next incident it claims to catch, and here is the debugger-shaped question it will fail to answer when that incident fires."*

## Common failure modes to watch in your own run

- **Reading a one-span-per-turn design as "simpler is better."** Chapter 01's top anti-pattern is precisely this — the retrieval-fail-vs-generation-fail distinction collapses and every incident becomes a fishing expedition. Simplicity at the top-level span kind matters less than decomposition at the unit-of-work level.
- **Forgiving `gen_ai.request.model` without `gen_ai.response.model`.** A single-line omission that makes Playbooks 3 and 5 blind. The rule is both, always.
- **Letting "we hash upstream" / "we'll hash later" / "internal-only" stand for raw user IDs on spans.** The chapter is explicit that the wrapper boundary is the hashing boundary; the tripwire exists precisely to catch the hash-later-forget-forever drift.
- **Treating the payload-carrier choice as implicit.** If the doc does not name a single carrier and show the test that enforces it, the default is two-carrier emission, which is the chapter's named "doubles the storage cost" anti-pattern. Insist on an explicit choice.
- **Reading ad-hoc attribute names (`model`, `prompt`, `response`, `kb_query`, `top_hits`) as acceptable local shorthand.** They are the chapter's named "Different attribute names in every service" anti-pattern, and the cost shows up at the first cross-feature rollup — which is also the first finance-attribution ask.
- **Accepting unbounded retrieval content as "chunks are already short."** Corpora grow. The 512–2048-character cap is a hard rule, not an estimate, because the trace-budget burn in chapter 02 has no visibility into "what the average chunk was when the spec was written."
