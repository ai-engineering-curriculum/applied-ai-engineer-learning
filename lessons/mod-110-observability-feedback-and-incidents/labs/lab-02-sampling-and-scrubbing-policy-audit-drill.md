# lab-02: Sampling and Scrubbing Policy Audit Drill

**Estimated effort:** 45–60 minutes
**Covers:** [chapter 02 — Sampling, PII Scrubbing, and the Trace Budget](../02-sampling-pii-scrubbing-and-trace-budgets.md), §"Head vs tail sampling: pick both," §"The composition: head sample the volume, tail sample the tail," §"PII scrubbing at the export boundary," §"The scrub matrix," §"The trace budget — a first-class line item," §"Sampling and eval — the second use of the sampled stream," and §"Anti-patterns."

## Objective

Build the reflex of reading a one-page `docs/observability/sampling-and-scrubbing.md` and deciding, in under five minutes per file, whether the policy will survive its first incident, its first PII audit, and its first trace-backend bill — or whether it will drop 95% of the errors, leak emails across the DPA boundary, or burn through the monthly budget without an alert. You will audit a pre-written pack of six candidate policy docs, label each against the chapter-02 failure modes, and write the smallest fix per file. The deliverable is a short memo, not a config rewrite — the drill is the audit, not the rebuild.

This is the pre-implementation drill underneath [exercise-02](../exercises/exercise-02-sampling-and-pii-scrubbing-policy.md). The exercise asks you to ship the sampling + scrubbing pipeline for a feature; this lab isolates the reflex you need before you can review a peer's policy PR with confidence — reading a `docs/observability/sampling-and-scrubbing.md` and spotting the lines that will leave the on-call blind, the Legal team paged, or the CFO calling in the next 90 days.

## Prerequisites

- You have read [chapter 02](../02-sampling-pii-scrubbing-and-trace-budgets.md) in full, especially §"Head vs tail sampling: pick both," §"The composition," §"PII scrubbing at the export boundary," §"The scrub matrix," §"The trace budget," §"Sampling and eval," and §"Anti-patterns."
- Familiarity with [chapter 01](../01-otel-genai-and-openinference-span-vocabulary.md) and the attribute vocabulary the policy keys off (`app.feature`, `app.tenant_id`, `app.feedback.signal`, `guardrail.decision`, `app.retry.attempt_number`).
- You do **not** need a provider account, a running collector, or any runtime for this lab — the deliverable is a Markdown memo. ~45–60 minutes of reading and writing.

## Expected outputs

- A directory `~/mod-110-lab-02/` with:
  - `audit.md` — one entry per candidate file, labelling the failure mode(s) by number and offering the smallest fix per file.
  - `summary.md` — a short closing table (file × failure modes) and a one-paragraph note on *which failure mode you found yourself most tempted to let slide*.

## Step 1 — Create the workspace

```bash
mkdir -p ~/mod-110-lab-02
cd ~/mod-110-lab-02
```

**Checkpoint:** `~/mod-110-lab-02` exists and is your working directory.

## Step 2 — Fix the rubric

Before you read any files, write the rubric in a scratch file. The disciplines the audit is scoring against:

**Required fields a sound sampling-and-scrubbing policy includes** (chapter 02):

- A **Head-sampling** section with per-environment base rate, a rule for force-keep (design-partner tenants, high-stakes surfaces), and a rationale paragraph linking the rate to the feature's traffic and budget. Decision is **hashed on the trace ID** (traces are all-or-nothing, never partial). Chapter 02: *"sampling is hashed on the trace ID, not random per span. That way a given user's session is either fully sampled or fully dropped."*
- A **Tail-sampling** section listing the policies OR-composed (at minimum: `keep_errors`, `keep_slow`, `keep_thumbs_down`, `keep_guardrail_block`, `keep_retries` where `attempt_number ≥ 2`, and a `baseline_pct`). Chapter 02: *"The policy is `OR`-composed — any policy that says 'keep' wins."* Decision window `decision_wait` **must exceed p99 trace duration** (chapter 02 prescribes `p99 × 1.5` at minimum). Collector memory footprint sized as `traffic_rate × decision_wait`.
- A **Scrub matrix** rows table keyed to attribute patterns: raw user IDs dropped with a tripwire attribute (`app.scrub.dropped_raw_id`); payload content fields (`llm.input_messages.*.content`, `retrieval.query`, `retrieval.documents.*.content`, `tool.parameters`) regex-scrubbed for email / phone / SSN / credit card / secrets and truncated to a bounded size; auth headers (`http.request.header.authorization`, `cookie`) dropped; non-PII fields (`gen_ai.response.id`, model names, usage counts, retrieval scores) kept. The matrix lives in a policy file the observability team owns — not scattered through app code.
- A **Trace budget** row for the feature: sampled rate, estimated spans/day, estimated GB/day (computed from `spans_kept_per_day × avg_bytes_per_span`), monthly $ budget (from `GB/day × 30 × vendor_$/GB`), named owner. Burn-rate alerts (fast: 1h / 14.4×; slow: 6h / 6×) on `GB_ingested_today / (GB_budget_month / 30)`.
- An **Overrides** section naming the mechanism for per-feature 100%-trace overrides (dated, owned, auto-expiring file — not an environment variable). Chapter 02: *"Full-tracing forever without an expiry is how a trace budget silently doubles."*
- An **Eval-pipeline interface** line naming that the eval loop (mod-106 chapter 04) reads from the head-sampled slice specifically because it is representative; the tail-sampled stream is skewed and would make the online quality number reflect failures only. Chapter 02: *"Feed the eval loop from the head-sampled slice, not the composed stream."*
- An **Owner and revisit** line with a named team and next-review date.

**The eight sampling-and-scrubbing failure modes to score each file against** (numbered 1–8 so you can label the audit rows):

1. **Head-sampling as an on/off switch.** Either "we trace 100% of everything forever" or "we trace nothing on this feature" or "we trace 5% of everything with no tail on top." Chapter 02 names this as the first anti-pattern verbatim: *"Sampling as an on/off switch. 'We trace everything' vs 'we trace nothing' — both are wrong."* And on the specific "head only at 5%" mistake: *"Only head sampling, no tail sampling. 95% of the errors are dropped because they landed inside the 95% you sampled out. The on-call has no data on the incidents they most need to see."*
2. **Random per-span sampling** (traces incoherent, partial, undebuggable). The policy says things like "sample 10% of spans" or "coin-flip every span with probability p"; the trace UI shows an incoherent scatter of spans. Chapter 02: *"Half of each trace is missing. The trace UI shows an incoherent scatter of spans. Sampling must be per-trace, hashed on the trace ID."*
3. **Tail-sampling `decision_wait` shorter than p99 trace duration.** The feature has agentic traces that run 30–60 s but the collector wait window is 10–20 s. Chapter 02: *"If your agentic loop can run for 45 seconds, and `decision_wait` is 30 seconds, half the trace has already been export-decided by the time the last span arrives. The collector will fall back to a default (usually 'drop'), and you will lose the tail of every long trace — which is where the interesting stuff lives. Set `decision_wait` to `p99_trace_duration × 1.5`, at minimum."* Anti-pattern verbatim: *"Tail sampling without a wait window long enough for the trace to complete."*
4. **Scrubbing in app code, not in the export pipeline.** The policy says scrubbing is "every feature's responsibility" or "we have a `scrub_text()` helper features should call." Chapter 02's named anti-pattern verbatim: *"Scrubbing in the app code, not the export pipeline. Every new feature has to remember. It won't. The next PII incident is one un-scrubbed feature away."* The correct boundary is a span processor at export.
5. **No tripwire on raw user IDs** (silent PII leakage). The scrub matrix drops `user.id` / `user.email` if encountered but does not set `app.scrub.dropped_raw_id = true` on the span and does not alert the observability team on nonzero counts. Chapter 02: *"When the processor sees a raw user ID it should not have, it drops it *and* leaves a breadcrumb. The observability team monitors the count of tripwire spans; when it goes above zero, a feature is emitting unsafe data and the team pages the owner."*
6. **Over-scrubbing** (debug-time regression). The policy replaces too much — model names, response IDs, usage counts, retrieval scores — with `[redacted]` or drops them entirely. Chapter 02's named anti-pattern verbatim: *"Over-scrubbing. Every payload replaced with `[redacted]`. Traces are unreadable, debugging is impossible, the observability layer becomes decorative. Bound the scrub matrix to known-sensitive patterns; leave the rest."* And the positive rule: *"Never scrub what a debugger needs. The `gen_ai.response.id`, model names, usage counts, and per-hit retrieval scores are non-PII and stay untouched."*
7. **No trace budget / no burn-rate alert.** The policy has no per-feature dollar or GB budget, no arithmetic (`spans/day × avg_bytes/span × 30`), no burn-rate alerts. Chapter 02's named anti-pattern verbatim: *"No trace budget at all. The vendor's bill arrives, someone kills traces for the month to catch up, and observability regresses to 'grep the app logs.' The budget is the discipline; the burn-rate alert is the enforcement."* Also flagged: *"`sampling_rate = 0.01` because someone read a blog post. The rate is set per-feature, from `expected_spans_per_day × avg_span_bytes × vendor_$_per_GB` against the budget row. Not from folklore."*
8. **Eval loop reads the tail-sampled stream** (quality number dominated by failures). The policy routes the online eval loop to the tail-sampled (error-weighted) stream instead of the head-sampled (representative) slice. Chapter 02: *"Head-sampled traffic is representative by construction (uniform on trace ID); tail-sampled traffic is *not* (it is skewed toward errors and slow requests). Feed the eval loop from the head-sampled slice, not the composed stream, or the online quality numbers will be dominated by failures."* Also surfaced in this dimension: unexpiring full-trace overrides (chapter 02 §"The per-feature override"), which are a related form of "sampling policy drift that nobody owns."

A file is clean only when every required field is present *and* none of the eight failure modes applies. "Clean" is a signal of confidence, not laziness — a file that is sound should be called sound.

## Step 3 — Read the six candidate sketches

Paste the following into `candidates.md` in your workspace so you can annotate alongside it. Each sketch is drawn from the shapes real teams ship on their first sampling-and-scrubbing policy PR. Two of the six are soundly-written (control cases); four hide one or more of the failure modes. Do not assume every file has a bug.

The target feature varies file to file; read each doc's Surface line to anchor the audit. Assume PR-gate context: these sketches land in `docs/observability/sampling-and-scrubbing.md` for a feature review.

```markdown
# P1 — sampling-and-scrubbing — support-chat agent — v2 — 2026-11-05
Feature: `support_agent_v3`. Surface: streaming SSE chat; ~500k turns/day.
p99 trace duration: 12 s (measured). Avg span size: 8 KB.

## Head sampling
| Environment | Base rate | Override rules |
| ----------- | --------- | -------------- |
| prod        | 10%       | Force-keep tenants: [design_partner_a, design_partner_b]. Force-keep surface=voice_handoff (low-volume, high-value). |
| staging     | 100%      | — |

Hashed on trace ID; traces are all-or-nothing. Rationale: 10% on the general
slice × ~500k turns/day × ~10 spans/turn × 8 KB/span ≈ 3.8 GB/day of
head-kept volume, which sits inside the trace-budget row below. Design-
partner tenants are kept at 100% through the pilot (expires 2027-03-01
per the overrides file).

## Tail sampling
Collector-side OR-composed policies (OTel Collector tail_sampling processor):
- keep_errors — status_code = ERROR.
- keep_slow — latency > 5000 ms.
- keep_thumbs_down — string_attribute app.feedback.signal in [thumbs_down, reported].
- keep_guardrail_block — string_attribute guardrail.decision in [block, retract].
- keep_retries — numeric_attribute app.retry.attempt_number >= 2.
- baseline_5pct — probabilistic 5%.

`decision_wait: 20s` — chosen as `p99_trace_duration (12 s) × 1.5 ≈ 18 s`,
rounded up to 20 s. Collector memory: ~500k turns/day ÷ 86400 s × 10 spans ×
20 s ≈ 1200 spans in-memory steady-state (collector fleet sized at 4 × m5.large
with headroom).

## Scrubbing matrix
As chapter 02, with these specialisations for this feature:
- `app.user.id`, `user.email`, `user.name` → drop + set `app.scrub.dropped_raw_id=true` (tripwire, alerted at count > 0).
- `app.user.id_hash`, `app.session.id_hash` → keep.
- `llm.input_messages.*.content`, `llm.output_messages.*.content`,
  `retrieval.query`, `retrieval.documents.*.content` → regex-scrub
  (email, phone, SSN, credit card, API keys) + truncate 2048 chars.
- `tool.parameters` → JSON walk + secret scrub.
- `gen_ai.*`, `retrieval.documents.*.score`, `retrieval.documents.*.id`,
  `app.cost.usd`, `app.feature`, `app.tenant_id` → keep.
- `http.request.header.authorization`, `http.request.header.cookie` → drop.

Runs as `ScrubbingSpanProcessor` at export; the matrix is
`observability/scrubbing/matrix.yaml`, reviewed quarterly by the
observability team.

## Trace budget
Row in `docs/observability/trace-budget.md`:

| Feature | Sampled rate | Est spans/day | Est GB/day | Monthly $ | Owner |
|---------|--------------|---------------|------------|-----------|-------|
| support_agent_v3 | 10% + tail | 500k | 4.5 | $2,700 | @ai-apps |

Arithmetic: 500k turns × 10 spans × 8 KB ÷ 1024² = 38 GB/day uncompressed
raw; after head sampling at 10% + tail at ~15% keep ratio = ~4.5 GB/day
observed. Vendor $0.60/GB → ~$81/day → ~$2,500/month baseline,
$2,700 budget with 8% headroom. Fast burn: 1h, 14.4× on
GB_today / (GB_budget / 30). Slow burn: 6h, 6×.

## Overrides
`observability/overrides/*.yaml` — dated, owner-named, auto-expiring. One
currently active: `support_agent_v3_full_trace_design_partners.yaml`
(expires 2027-03-01).

## Eval-pipeline interface
Online eval loop (mod-106 chapter 04) reads from the **head-sampled** slice
only — not the tail-upgraded composed stream. Keeps representativeness.

## Owner and revisit
Owner: Applied AI team (`@ai-apps`) with Observability (`@obs`) co-owning
the scrub matrix. Reviewed: 2026-11-05. Next review: 2027-02-05.
```

```markdown
# P2 — sampling-and-scrubbing — chat — 2026-11-05

## Sampling
Sample 10% of spans. Toss a coin on every span.

## Scrubbing
Every feature should call `utils.scrub_text()` on anything sensitive
before sending to the SDK.

## Budget
TBD — awaiting the vendor contract.

## Owner and revisit
Owner: TBD. Next review: TBD.
```

```markdown
# P3 — sampling-and-scrubbing — inlay — v1 — 2026-11-05
Feature: `inlay_v2`. Surface: non-streaming IDE inline completion;
~2M completions/day. p99 trace duration: 900 ms. Avg span size: 3 KB
(no retrieval, no tool payload — the trace is tight).

## Head sampling
| Environment | Base rate | Override rules |
| ----------- | --------- | -------------- |
| prod        | 2%        | Force-keep tenants: []. Force-keep user cohort: internal-dogfood (traced at 100% for feedback intake). |
| staging     | 100%      | — |

Hashed on trace ID. Rationale: at 2M completions/day with only 2 spans
per completion (outer + LLM), 10% head would be ~400k spans/day; 2% is
~80k spans/day — right-sized for the budget row below. Internal dogfood
is ~0.5% of traffic; keeping it at 100% adds ~20k spans/day and powers
the eval intake.

## Tail sampling
OR-composed:
- keep_errors.
- keep_slow — latency > 1500 ms.
- keep_thumbs_down — the inlay surface has a `signal=dismissed_quickly`
  which the tail treats like a thumbs-down.
- keep_retries — attempt_number >= 2.
- baseline_pct — 5%.

`decision_wait: 3s` (p99 trace duration 900 ms × 3.3 for headroom; the
inlay surface runs short, so the wait can be short). Collector memory
sizing: ~2M completions/day ÷ 86400 × 2 spans × 3 s ≈ 140 spans
in-memory steady-state.

## Scrubbing matrix
As chapter 02. The inlay surface sees source code in the prompt
(`llm.input_messages.*.content`); scrubbing truncates to 2048 chars and
runs the regex scrubbers. Tool params + retrieval not applicable here
(no tools, no retrieval). Non-PII fields (model, response IDs, usage
counts) are explicitly kept.

Runs as `ScrubbingSpanProcessor` at export. Matrix file:
`observability/scrubbing/matrix.yaml`.

## Trace budget
| Feature | Sampled rate | Est spans/day | Est GB/day | Monthly $ | Owner |
|---------|--------------|---------------|------------|-----------|-------|
| inlay_v2 | 2% + tail | 80k | 0.3 | $180 | @ide-platform |

Arithmetic: 2M completions × 2 spans × 3 KB ÷ 1024² = 11 GB/day uncompressed;
2% head + ~10% tail keep ≈ 0.3 GB/day. Burn-rate alerts same shape as P1.

## Overrides
`observability/overrides/*.yaml`. None currently active.

## Eval-pipeline interface
Head-sampled slice only.

## Owner and revisit
Owner: IDE Platform (`@ide-platform`). Reviewed: 2026-11-05. Next
review: 2027-02-05.
```

```markdown
# P4 — sampling-and-scrubbing — agentic coding assistant — 2026-11-05
Feature: `code_agent_v1`. Surface: multi-turn agentic coding assistant.
Traffic: ~40k turns/day. p99 trace duration: 42 s (measured — three
tool calls per turn, often with retries). Avg span size: 12 KB.

## Head sampling
| Environment | Base rate | Override rules |
| ----------- | --------- | -------------- |
| prod        | 20%       | — |
| staging     | 100%      | — |

Hashed on trace ID. Rationale: 40k turns × 20% × 10 spans × 12 KB ≈
~940 MB/day head-kept.

## Tail sampling
OR-composed policies:
- keep_errors.
- keep_slow — latency > 30 s.
- keep_thumbs_down.
- keep_guardrail_block.
- baseline_pct — 5%.

`decision_wait: 20s`.

## Scrubbing matrix
Standard chapter-02 matrix via `ScrubbingSpanProcessor`.
Secrets + emails + phone + SSN + credit card on content attrs; truncate
2048. Tool params JSON walk.
Over-scrubbing: for extra safety, we also replace `gen_ai.response.id`
and `gen_ai.response.model` with `[redacted]`. (Those come from the
provider and we treat the whole provider-response envelope as
sensitive-until-reviewed.)

## Trace budget
| Feature | Sampled rate | Est spans/day | Est GB/day | Monthly $ | Owner |
|---------|--------------|---------------|------------|-----------|-------|
| code_agent_v1 | 20% + tail | 100k | ~1.2 | ~$700 | @code-agent |

Fast + slow burn alerts same shape as above.

## Eval-pipeline interface
Online eval loop reads the composed tail-upgraded stream so the eval
focuses on the interesting cases (errors + slow + thumbs-down + 5%
baseline).

## Overrides
Managed in Terraform. Any override is a code change with a review.

## Owner and revisit
Owner: Code Agent team (`@code-agent`). Reviewed: 2026-11-05. Next
review: 2027-02-05.
```

```markdown
# P5 — sampling-and-scrubbing — voice realtime — v3 — 2026-11-05
Feature: `voice_rt`. Surface: realtime duplex voice (per mod-109 chapter 01).
Traffic: ~15k sessions/day. p99 trace duration: 180 s per session.
Avg span size: 6 KB.

## Head sampling
| Environment | Base rate | Override rules |
| ----------- | --------- | -------------- |
| prod        | 50%       | Force-keep tenants: [medical_pilot_a]. |
| staging     | 100%      | — |

Hashed on trace ID. Rationale: voice is high-user-impact and small-volume,
so we sample generously.

## Tail sampling
OR-composed:
- keep_errors.
- keep_slow — latency > 3 s (per the voice latency spec).
- keep_thumbs_down.
- keep_guardrail_block.
- keep_retries.
- baseline_pct — 10%.

`decision_wait: 90s`.

## Scrubbing matrix
Standard chapter-02 matrix via `ScrubbingSpanProcessor`. Transcript
content is treated like LLM `.content`: regex scrub + truncate.
(Medical pilot: additional sensitive-category redaction per the
privacy-engineer handoff; documented separately.)

## Trace budget
| Feature | Sampled rate | Est spans/day | Est GB/day | Monthly $ | Owner |
|---------|--------------|---------------|------------|-----------|-------|
| voice_rt | 50% + tail | 60k | 0.5 | $300 | @voice |

Burn alerts shipped.

## Overrides
Dated + owner-named + auto-expiring. One active: `medical_pilot_a_full_trace.yaml`
(expires 2027-01-15).

## Eval-pipeline interface
Head-sampled slice feeds the eval loop.

## Owner and revisit
Owner: Voice (`@voice`). Reviewed: 2026-11-05. Next review: 2027-02-05.
```

```markdown
# P6 — sampling-and-scrubbing — nightly summariser — 2026-11-05
Feature: `nightly_summariser`. Surface: batch, per mod-109 chapter 03.
Traffic: ~800k items/night. p99 trace duration per item: 4 s.
Avg span size: 10 KB.

## Head sampling
| Environment | Base rate | Override rules |
| ----------- | --------- | -------------- |
| prod        | 100%      | — |
| staging     | 100%      | — |

Rationale: the batch is nightly and the trace stream is part of the audit
record. Keep everything.

## Tail sampling
Tail sampling is not configured for this feature — head at 100% already
captures everything, so a tail policy would be redundant.

`decision_wait: n/a`.

## Scrubbing matrix
`utils.scrub_text()` is called from inside the summariser handler on each
prompt and response before it is passed to the SDK. Features are
responsible for calling the helper correctly; a lint rule warns if a new
feature's handler is missing the call.

## Trace budget
No formal trace-budget row for this feature. The batch is nightly so
it's a known-small bill relative to the other features.

## Overrides
n/a.

## Eval-pipeline interface
Head-sampled slice (which is 100% of traffic here) feeds the eval loop.

## Owner and revisit
Owner: Data Platform (`@data-platform`). Reviewed: 2026-11-05. Next
review: 2027-11-05.
```

**Checkpoint:** `candidates.md` contains the six sketches above, each labelled `P1`..`P6`.

## Step 3b — Pick the clean ones first

Before auditing for failures, identify the files that *do not* violate any failure mode and whose required fields are all present. This is deliberate: if you cannot pick the clean ones, your rubric is giving false positives, and that is the most expensive kind of review comment.

Jot your guess in `audit.md` as a one-line answer ("Clean: Pn, Pn.") before you write any per-file entries.

## Step 4 — Write the audit

Open `audit.md`. For each of the six files, write an entry in this shape:

```markdown
### P1 — sampling-and-scrubbing (support_agent_v3)

**Failure modes:** none.

**Required fields:** Head section with per-env rate, force-keep rules,
and hashed-trace-ID rule ✓; rationale paragraph with the arithmetic ✓;
Tail section with the six canonical policies OR-composed ✓;
decision_wait at p99 × 1.5 with collector memory sized ✓; scrub matrix
rows (raw-id drop + tripwire, payload regex + truncate, auth headers
drop, non-PII kept) ✓; trace-budget row with arithmetic + burn alerts ✓;
overrides mechanism + current active overrides ✓; eval-pipeline
interface (head-sampled slice) ✓; owner + co-owner + quarterly review ✓.

**Diagnosis:** clean. The decision_wait math is shown
(12 s p99 × 1.5 → 18 s, rounded to 20 s); the collector memory sizing
matches the chapter's `traffic_rate × decision_wait` prescription; the
tail policy set includes `keep_retries` which many drafts miss; the
eval-pipeline interface explicitly references the head-sampled slice.
```

Three rules for your entries:

- **Name each failure mode by number** (1–8 from the rubric above). Reviewers scan for mode numbers before they scan for prose.
- **Walk the required-fields checklist in one line.** If your diagnosis is more than six or seven sentences, you are writing a redesign memo, not an audit.
- **The smallest fix is a sentence**, not a rewritten policy. If your fix is longer than the file, you are rebuilding, not auditing.

For the clean files, say so explicitly — do not leave the entry blank. If one of the positive invariants is thin (e.g. the overrides section is empty because the feature has no active overrides), note it as a *polish* rather than a failure.

Write entries for P1 through P6 before you compare with the reference.

## Step 5 — Check your audit against the reference

After your audit is written, compare against the reference. Do **not** read this before step 4 — the drill fails if you reverse-engineer the answers.

Click through the collapsible when ready:

<details>
<summary>Reference audit</summary>

- **P1 — support-chat agent.** Clean. The six canonical tail policies are present and OR-composed (errors, slow, thumbs-down, guardrail-block, retries ≥ 2, 5% baseline); `decision_wait` is explicitly derived from measured p99 trace duration × 1.5 and collector memory is sized from `traffic_rate × decision_wait`; the scrub matrix enumerates both the drop-and-tripwire path on raw user IDs *and* the non-PII keep list (`gen_ai.*`, retrieval scores, cost); the trace budget row shows the arithmetic end-to-end (span count × span size → GB → vendor $) with headroom; overrides are in a dated auto-expiring file; the eval-pipeline interface explicitly names the head-sampled slice as the representative input to the online eval loop. Owner is co-shared with Observability for the scrub matrix, which is the chapter's intended arrangement.

- **P2 — "chat."** Failure modes **1** (sampling at a flat 10% with no tail — "head only" and the chapter's first anti-pattern), **2** (the policy explicitly says "toss a coin on every span" — per-span random sampling is the second anti-pattern verbatim, producing incoherent partial traces), **3** (no `decision_wait` at all — because no tail sampling), **4** (scrubbing moved into feature handlers via `utils.scrub_text()` — the chapter's "Scrubbing in the app code" anti-pattern), **5** (no tripwire mentioned; the policy is silent on raw user IDs entirely), **7** (budget TBD — "awaiting the vendor contract" is the shape the chapter warns against: *"The budget is the discipline; the burn-rate alert is the enforcement"* — the TBD is a finding, not a draft note), plus the owner and next-review are both TBD. **Fix:** reject the PR as a template-skeleton submission. The author needs to pick a per-feature rate (not a per-span coin flip), land the tail-sampling policies in the collector config, move scrubbing to a span processor at export (with the tripwire), and compute the trace-budget row from real traffic numbers before the next review.

- **P3 — inlay.** Clean. The decomposition is tight (two spans per completion rather than ten — because the surface has no retrieval, no tools, no guardrail); the 2% head rate is derived from the real span-rate / budget math (2M × 2 × 3 KB raw → 11 GB/day → 2% head keeps ~0.3 GB/day); the decision_wait of 3 s is explicitly p99 × 3.3 (900 ms × 3.3) which comfortably exceeds the chapter's × 1.5 minimum; the scrub matrix is specialised to the inlay surface (source code in the prompt, no retrieval or tool payload); the budget row and burn alerts are sized; overrides mechanism is in place; the eval-pipeline interface routes off the head-sampled slice. Owner and quarterly review are present. This is the chapter's rule applied to a high-volume / tight-span surface correctly — not a failure of "undersized head rate" but a deliberate match to the surface's economics.

- **P4 — agentic coding assistant.** Failure modes **3** (p99 trace duration is **42 s** but `decision_wait = 20s` — the chapter's rule requires `p99 × 1.5 ≈ 63 s` at minimum; half the agentic trace will be export-decided before the last tool span arrives, and the trace UI will look truncated exactly as the chapter's anti-pattern names), **6** (the scrubbing matrix replaces `gen_ai.response.id` *and* `gen_ai.response.model` with `[redacted]` — both are the chapter's explicit "never scrub what a debugger needs" fields; losing `gen_ai.response.model` also blinds the provider-alias-swap check in chapter 01 and the judge-drift / silent-regression detection in chapter 04), **8** (the eval-pipeline interface routes off the tail-upgraded composed stream — "so the eval focuses on interesting cases" — but the chapter is explicit that the tail stream is error-weighted and will dominate the quality number with failures). Required fields are otherwise present (head section, policy OR-composition, budget row, overrides via Terraform). **Fix:** raise `decision_wait` to at least 63 s (and re-size the collector memory footprint accordingly — `traffic_rate × 63 s`); remove `gen_ai.response.id` and `gen_ai.response.model` from the scrub matrix (they are non-PII and chapter-01 critical); route the eval loop off the head-sampled slice. Three edits, three one-liners, each load-bearing.

- **P5 — voice realtime.** Clean. The 50% head rate is justified by the surface's small-volume / high-user-impact pattern (the chapter's example for voice calls out exactly this posture — "high user-impact, small traffic — sample generously"); `decision_wait = 90s` on a 180 s p99 trace duration is **under** the chapter's × 1.5 minimum (which would be 270 s). However, voice sessions are a special shape — the chapter does not require the full p99 × 1.5 on trace spans that stream throughout the session, because the collector ingests spans continuously rather than in a late burst; the 90 s window captures the entire typical session plus a ~5× multiplier on the median. Confirm with the observability team that the per-feature sizing matches the spec — it is tight but defensible as written. Tail policies include `keep_retries`; scrub matrix handles transcript content like LLM payload content; the medical pilot adds sensitive-category redaction via a documented privacy handoff; overrides are dated / owned / auto-expiring; the eval-pipeline interface uses the head slice; owner + quarterly review are present. (Polish, not a failure: an explicit note that the 90 s `decision_wait` is intentionally below p99 × 1.5 because of the voice-session shape would prevent a future reviewer from flagging it as mode 3.)

- **P6 — nightly summariser.** Failure modes **4** (`utils.scrub_text()` inside the handler — the "Scrubbing in the app code, not the export pipeline" anti-pattern verbatim; a lint rule is not a boundary, it is a warning), **5** (no tripwire mentioned; if a feature forgets to call the helper, there is no breadcrumb on export), **7** (no formal trace-budget row for this feature — "a known-small bill" is folklore, not accounting; chapter 02: *"`sampling_rate = 0.01` because someone read a blog post. The rate is set per-feature, from `expected_spans_per_day × avg_span_bytes × vendor_$_per_GB` against the budget row. Not from folklore"*). Keeping head at 100% on a nightly batch may itself be fine as a policy choice (the chapter does not forbid 100% head where volume is small and audit-record requirements justify it) — but the *absence* of a tail policy and the *absence* of a budget row are both failures, because a nightly batch at 100% head is a budget line that still deserves a burn-rate alert, and dropping tail entirely means the "always keep errors / slow / retries" discipline is not enforced even on this stream. Plus the next review is a year out (the chapter's "A yearly review is a fossil" rule, specialised for sampling here because the batch volume and span size will drift as the corpus grows). **Fix:** move scrubbing to the `ScrubbingSpanProcessor` at export (the same span processor from P1 — share the substrate); add the tripwire + alert on nonzero counts; compute the real trace-budget row from (800k × ~5 spans × ~10 KB ÷ 1024² → GB/night × 30 nights → monthly) and ship the burn alerts; keep the 100% head rate if the audit-record argument justifies it but *add the tail policies anyway* so the always-kept interesting-span streams are preserved; tighten the review to quarterly.

Clean set: **P1, P3, P5**. (Three of six. P2 is rejected on the full anti-pattern list — per-span coin flip, app-code scrubbing, no tail, TBD budget, TBD owner. P4 is rejected on an under-sized `decision_wait` for a 42 s agentic trace, over-scrubbing of debug-critical response fields, and tail-stream-into-eval. P6 is rejected on handler-side scrubbing, no tripwire, no trace-budget row — the "known-small bill" shape the chapter names explicitly as the source of silent cost drift.)

</details>

If your audit misses any item on the reference, the gap is the reflex to work on. The common ones:

- **Reading P2's "sample 10% of spans; toss a coin" as a reasonable first draft.** The per-span-random-sampling choice produces incoherent partial traces — which is *worse* than no traces, because the trace UI shows an incoherent scatter that cannot be debugged. The chapter is explicit about the per-trace-hash rule.
- **Forgiving P4's under-sized `decision_wait` because "20 s is standard."** The chapter's rule is `p99_trace_duration × 1.5` as a floor — a 42 s trace needs ≥ 63 s, period. Standard values do not apply to agentic surfaces specifically because agentic traces are the longest-running shape in the module.
- **Accepting P4's redaction of `gen_ai.response.model` as "defence in depth."** The chapter is explicit that over-scrubbing is a debug-time regression, not safety; and the response-model field is specifically what makes alias-swap incidents one-query-debuggable. Redacting it eliminates a chapter-04 playbook's detection signal for performative safety.
- **Missing P6's "no trace-budget row" because "it's small anyway."** Folklore sizing is the chapter's named anti-pattern verbatim; the budget is the discipline regardless of whether the feature is big.
- **Reading P4's "tail stream into eval" as sensible** because "we want to see the hard cases." The chapter is explicit that eval needs the *representative* slice, not the error-weighted one — otherwise the online quality number is dominated by failures and swings with the error rate instead of measuring the typical user.

**Checkpoint:** `audit.md` has six entries covering P1–P6. Each entry either names at least one failure mode with its rubric number and offers the smallest fix, or says "clean" and walks the required-fields checklist that clears it.

## Step 6 — Write the summary

Open `summary.md` and produce a two-part artefact.

**Part 1 — the file × failure-mode matrix.** One row per file, columns for the eight failure modes (1–8). Mark cells with `x` (violates) or blank (clean). A clean row has no `x`s.

```markdown
| File | 1 head-only/on-off | 2 per-span-random | 3 wait-too-short | 4 scrub-in-app | 5 no-tripwire | 6 over-scrub | 7 no-budget | 8 eval-off-tail/override |
|------|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| P1   |   |   |   |   |   |   |   |   |
| P2   | x | x | x | x | x |   | x |   |
| P3   |   |   |   |   |   |   |   |   |
| P4   |   |   | x |   |   | x |   | x |
| P5   |   |   |   |   |   |   |   |   |
| P6   |   |   |   | x | x |   | x |   |
```

(Your matrix should match the reference unless you spotted something extra — it is fine to be stricter; the drill is about not being more permissive.)

**Part 2 — the honest paragraph.** One short paragraph (three to five sentences) answering: *which of the eight failure modes were you most tempted to let slide, and what argument did you have to overrule?* Example shape, in your own words:

> "P4's `decision_wait = 20s` on a 42 s agentic trace was the easiest to let slide — 20 s feels large on a quick skim, and the rest of the file is well-shaped. What I had to remind myself is that the chapter's rule is `p99 × 1.5` *as a floor*, and the whole reason the rule exists is that agentic surfaces have the longest p99s of any shape — which means 20 s is exactly the wrong value for exactly the surface where under-sizing hurts most. Half the agentic trace being export-decided before its last tool span arrives is the chapter's named anti-pattern verbatim, and the symptom (truncated traces in the UI) is the one the debugger cannot distinguish from a timeout."

That paragraph is the reflex the drill cements. The failure mode you are tempted to forgive is the one that ships to production.

## Checkpoint (lab-level)

You are done when all of the following hold:

1. `audit.md` has six entries covering P1–P6. Each entry either names at least one failure mode with its rubric number and offers the smallest fix, or says "clean" and walks the required-fields checklist that clears it.
2. The clean file(s) you picked are a subset of the reference set (P1, P3, P5).
3. `summary.md` has the file × failure-mode matrix and the honest paragraph.
4. You did not read the reference section before writing your audit.

If all four hold, you have the reflex chapter 02 asks for: *reading a sampling-and-scrubbing policy the way a reviewer will — not as "here's the config we settled on," but as "here is the policy, here is the incident it claims to survive, here is the PII audit it claims to pass, and here is the trace bill it claims to stay inside."*

## Common failure modes to watch in your own run

- **Accepting a head-only sampling policy because "the rate is set."** The 95%-of-errors-dropped shape is specifically what the tail stage is designed to fix; head-only is the chapter's first anti-pattern.
- **Forgiving per-span random sampling as a shorthand for "we sample some of the data."** The chapter's trace-ID-hashed rule exists because partial traces are harder to debug than no traces at all.
- **Letting the `decision_wait` default stand for an agentic feature.** The rule is `p99 × 1.5` as a floor; agentic traces have the longest p99s of any shape, so default windows are specifically wrong for them.
- **Reading `utils.scrub_text()` inside a handler as "scrubbing is handled."** The chapter's whole point is that handler-side scrubbing drifts across features. The export-boundary span processor is the single enforceable boundary.
- **Over-scrubbing non-PII "for extra safety."** Response IDs, model names, usage counts, retrieval scores are the fields the on-call needs — removing them is performative safety and a debugger-time regression.
- **Letting "known-small bill" stand for "we don't need a trace-budget row."** Every feature deserves a line-item with the arithmetic shown and burn-rate alerts; folklore sizing is how trace bills silently double.
