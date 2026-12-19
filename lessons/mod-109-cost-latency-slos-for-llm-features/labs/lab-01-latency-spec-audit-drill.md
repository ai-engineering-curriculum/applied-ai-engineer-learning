# lab-01: Per-Surface Latency Spec Audit Drill

**Estimated effort:** 45–60 minutes
**Covers:** [chapter 01 — App-Altitude Latency: TTFT, TPOT, Retries, Tool Calls, and the Per-Surface Spec](../01-app-altitude-latency-ttft-tpot-and-per-surface-specs.md), §"The vocabulary," §"Instrumenting these numbers," §"The per-surface latency spec," §"Per-surface examples of budgets," and §"Anti-patterns."

## Objective

Build the reflex of reading a one-page `docs/latency-spec.md` and deciding, in under five minutes per file, whether the spec will survive the next incident or dissolve under scrutiny the first time someone asks "is the surface slow?" You will audit a pre-written pack of six candidate per-surface latency specs, label each against the chapter-01 failure modes, and write the smallest fix per file. The deliverable is a short memo, not an instrumentation change — the drill is the audit, not the rebuild.

This is the pre-implementation drill underneath [exercise-01](../exercises/exercise-01-app-altitude-latency-report-ttft-tpot.md). The exercise asks you to ship your own latency spec for a real surface; this lab isolates the reflex you need before you can review a peer's latency-spec PR with confidence — reading a `docs/latency-spec.md` and spotting the lines that will not hold the next time the surface degrades.

## Prerequisites

- You have read [chapter 01](../01-app-altitude-latency-ttft-tpot-and-per-surface-specs.md) in full, especially §"The vocabulary," §"The per-surface latency spec," §"Per-surface examples of budgets," and §"Anti-patterns."
- You do **not** need a provider account, a running surface, or any runtime for this lab — the deliverable is a Markdown memo. ~45–60 minutes of reading and writing.

## Expected outputs

- A directory `~/mod-109-lab-01/` with:
  - `audit.md` — one entry per candidate file, labelling the failure mode(s) by number and offering the smallest fix per file.
  - `summary.md` — a short closing table (file × failure modes) and a one-paragraph note on *which failure mode you found yourself most tempted to let slide*.

## Step 1 — Create the workspace

```bash
mkdir -p ~/mod-109-lab-01
cd ~/mod-109-lab-01
```

**Checkpoint:** `~/mod-109-lab-01` exists and is your working directory.

## Step 2 — Fix the rubric

Before you read any files, write the rubric in a scratch file. The disciplines the audit is scoring against:

**Required fields a sound latency spec includes** (chapter 01 §"The per-surface latency spec"):

- A **Surface shape** paragraph naming what kind of surface this is (streaming chat, code inlay, background batch, realtime voice, agentic multi-turn) and what "the user is waiting" actually means on it. A spec written against the wrong surface model will set the wrong thresholds.
- A **Budgets** table whose rows are the chapter-01 vocabulary — **TTFT p95**, **TPOT p95**, **Total latency p95**, **Retry latency p95**, **Tool-call round-trip p95**, and (where the surface warrants it) **Tool-call round-trip p99** — with real green / yellow / red numbers per environment. A spec that lists only "total response time p95" has collapsed the vocabulary into the chapter's top anti-pattern.
- An **Excluded from these budgets** section — the populations the SLO explicitly does not promise against (warm-up traffic after deploy, requests > `N` input tokens that are known to be batch-eligible, synthetic probes). Chapter 01: *"excluded populations"* is a load-bearing field; without it, a single pathological request class poisons the p95.
- A **Where the numbers come from** line — link to the dashboard or JSONL, span names, retention window. Chapter 01: *"The spec is a markdown file in the repo, next to the code it governs"* — the dashboard and span pointer makes the spec checkable, not aspirational.
- An **Owner and revisit** line with a named team *and* a next-review date. Chapter 01: *"The revisit is scheduled ... A yearly review is a fossil; a quarterly review is a living spec."*

The budgets are **p95 over a rolling 5-minute window for alerting, 24 hours for review** (chapter 01 §"Streaming p50 / p95"); windows shorter than 5 minutes are "too noisy for a rate-limited endpoint." Averages are never the alerting number.

**The seven latency-spec failure modes to score each file against** (numbered 1–7 so you can label the audit rows):

1. **Single "response time" scalar instead of the vocabulary.** The budgets table has one row ("response time p95" or similar) rolling TTFT + TPOT + retries into one number. Prefill-bound problems and decode-bound problems become indistinguishable, and retry amplification hides entirely. Chapter 01 §"Anti-patterns" — *"One 'response time' number for everything. Collapses TTFT and TPOT into an average that neither describes prefill-bound problems nor decode-bound problems, and hides the retries entirely."*
2. **No retry attribution.** No row for retry latency p95; no `attempt_number` on the spans; p99 creeps up over release cycles and the team cannot tell whether the cause is a slow prefill or a retry loop firing on transient 5xxs. Chapter 01 §"Anti-patterns" — *"No retry attribute on spans. The p99 latency creeps up. The team burns a week hunting a 'slow prefill' that turns out to be a retry loop firing on transient 5xxs."*
3. **Tool-call round-trip untimed on an agentic / tool-invoking surface.** The surface runs tool calls but the spec has no row for `tool_round_trip_ms` (p95 or p99). The chapter's math — *"a single 300 ms MCP call, invoked twice per turn, is 600 ms the user is waiting on that your provider-side dashboard does not even show"* — makes this the single biggest hidden debt on agent surfaces. Chapter 01 §"Anti-patterns" — *"Tool-call round-trip untimed."*
4. **Averages in the budgets (or the alerting window is too long).** The budgets row says "average TTFT" or "nightly average latency," or the alerting window is 24 h instead of 5 min. Chapter 01 §"Anti-patterns" — *"Averaging over long windows. Nightly average TTFT looks fine; the 4pm spike that ate 30 minutes of user experience is invisible. p95 over a 5-minute window is the alerting number."*
5. **Thresholds not grounded in the surface's user experience.** The numbers look generic ("TTFT green < 2000 ms") without reference to what breaks the user on *this* surface — chat vs. code inlay vs. voice vs. background batch have wildly different budgets. Chapter 01 §"Per-surface examples of budgets" — streaming chat has loose total latency because tokens stream; code inlay has tight total latency because it is non-streaming; realtime voice has TTFT p95 < 300 ms as table stakes; background batch has no TTFT budget at all. A spec with the wrong *shape* (chat thresholds on a voice surface, or vice versa) is as broken as a spec with no thresholds.
6. **No excluded populations.** The spec claims a p95 TTFT target over the entire request distribution with no exclusions for warm-up, oversized prompts, synthetic probes, or other known-expensive populations. A single pathological request class poisons the p95 and the spec silently fails against its own number. Chapter 01 §"The per-surface latency spec" lists **excluded populations** as a required section ("e.g. warm-up requests in the first minute after deploy, requests over 100k input tokens which are known to be batch-eligible").
7. **No owner, no revisit — the spec that lives in a PDF from last year.** `Owner: TBD`, `Next review: TBD`, or absent entirely; or a yearly review on a surface whose prompts, tools, and users all change weekly. Chapter 01 §"Anti-patterns" — *"Latency spec that lives in a PDF from last year. No one reads it, no one updates it, arguments about 'is this surface slow' restart from zero each time. The spec is a markdown file in the repo, next to the code it governs."*

A file is clean only when every required field is present *and* none of the seven failure modes applies. "Clean" is a signal of confidence, not laziness — a file that is sound should be called sound.

## Step 3 — Read the six candidate sketches

Paste the following into `candidates.md` in your workspace so you can annotate alongside it. Each sketch is drawn from the shapes real teams ship on their first latency-spec PR. Two of the six are soundly-written (control cases); four hide one or more of the failure modes. Do not assume every file has a bug.

The target surface varies file to file; read each spec's `## Surface shape` line (where present) to anchor the audit. Assume PR-gate context: these sketches land in `docs/latency-spec.md` for a feature review.

```markdown
# L1 — latency-spec.md — streaming support agent
date: 2026-11-05
next-review: 2027-02-05

## Surface shape
Customer-facing B2B support chat. Streaming SSE from the gateway. Users read
tokens as they arrive; abandonment correlates with no first token by ~1.5 s.
No tool calls on the primary path; the escalation path calls a KB-search tool
once per turn.

## Budgets (rolling 5-minute p95, prod)
| Metric                       | Green   | Yellow  | Red     |
| ---------------------------- | ------- | ------- | ------- |
| TTFT p95                     | 900 ms  | 1500 ms | 2500 ms |
| TPOT p95                     | 40 ms   | 80 ms   | 120 ms  |
| Total latency p95            | 4500 ms | 7000 ms | 10000 ms |
| Retry latency p95            | 0 ms    | 300 ms  | 800 ms  |
| Tool-call round-trip p95     | 250 ms  | 500 ms  | 1000 ms |
| Tool-call round-trip p99     | 500 ms  | 1000 ms | 2000 ms |

## Excluded from these budgets
- The first 60 s of traffic after a deploy (warm-up / cold-start window).
- Requests with input_tokens > 60k (routed to a background enrichment surface,
  separate spec).
- Synthetic probes tagged `probe=true` (excluded from all SLO math).

## Where the numbers come from
- Dashboard: Grafana board `llm/latency/chat-support` (link).
- Span: `llm.chat.completion` with attributes `app.latency.ttft_ms`,
  `app.latency.tpot_ms`, `app.latency.retry_ms`, `app.retry.attempt_number`,
  `app.tool.round_trip_ms`.
- Retention: 14 days in the hot store, 90 days in the cold store.

## Owner and revisit
Owner: Applied AI team (`@ai-apps`). Reviewed: 2026-11-05. Next review:
2027-02-05.
```

```markdown
# L2 — latency-spec.md — the surface
date: 2026-11-05

## Surface shape
Chat.

## Budgets
| Metric        | Target  |
| ------------- | ------- |
| Response time | 3000 ms |

## Where the numbers come from
Grafana.

## Owner and revisit
Owner: TBD. Next review: TBD.
```

```markdown
# L3 — latency-spec.md — code-completion inlay
date: 2026-11-05
next-review: 2027-02-05

## Surface shape
IDE code-completion inlay. Non-streaming: the whole completion is held until
ready, then painted at the caret. Users abandon the suggestion if the paint
does not happen inside ~500 ms. TTFT and TPOT are not visible to the user
because they never see intermediate tokens; the only number that matters at
app altitude is total latency.

## Budgets (rolling 5-minute p95, prod)
| Metric                       | Green   | Yellow  | Red     |
| ---------------------------- | ------- | ------- | ------- |
| Total latency p95            | 400 ms  | 800 ms  | 1200 ms |
| Retry latency p95            | 0 ms    | 100 ms  | 300 ms  |

TTFT and TPOT are not budgeted on this surface — the inlay is non-streaming,
so neither is visible to the user; both are captured on the span for
diagnostic use but neither drives an alert. No tool calls on this surface.

## Excluded from these budgets
- The first 60 s of traffic after a deploy (warm-up window).
- Requests where the caret is inside a multi-line string literal > 500 chars
  (known pathological prompt; separate SLO, documented in
  `docs/completion-pathologies.md`).

## Where the numbers come from
- Dashboard: Honeycomb board `code-completion / total-latency` (link).
- Span: `llm.completion.inlay` with `app.latency.total_ms`,
  `app.latency.retry_ms`, `app.retry.attempt_number`.
- Retention: 7 days.

## Owner and revisit
Owner: IDE Platform (`@ide-platform`). Reviewed: 2026-11-05. Next review:
2027-02-05.
```

```markdown
# L4 — latency-spec.md — background enrichment pipeline
date: 2026-11-05
next-review: 2027-02-05

## Surface shape
Streaming SSE chat.

## Budgets (rolling 5-minute p95, prod)
| Metric                       | Green   | Yellow  | Red     |
| ---------------------------- | ------- | ------- | ------- |
| TTFT p95                     | 900 ms  | 1500 ms | 2500 ms |
| TPOT p95                     | 40 ms   | 80 ms   | 120 ms  |
| Total latency p95            | 4000 ms | 6000 ms | 9000 ms |

## Excluded from these budgets
(None.)

## Where the numbers come from
- Dashboard: Grafana `llm/latency/enrichment` (link).
- Span: `llm.chat.completion`.
- Retention: 30 days.

## Owner and revisit
Owner: Data Platform (`@data-platform`). Reviewed: 2026-11-05. Next review:
2027-11-05.
```

```markdown
# L5 — latency-spec.md — agentic coding assistant
date: 2026-11-05
next-review: 2027-02-05

## Surface shape
Multi-turn agentic coding assistant. Each turn the model may call up to three
tools (file-read, grep, write). Users abandon the turn if first paint takes
longer than ~2 s or the whole turn stalls past ~15 s. Streaming SSE for the
body; tool calls happen inline between decode phases.

## Budgets (rolling 5-minute p95, prod)
| Metric                       | Green    | Yellow   | Red       |
| ---------------------------- | -------- | -------- | --------- |
| TTFT p95                     | 1200 ms  | 2000 ms  | 3000 ms   |
| TPOT p95                     | 40 ms    | 80 ms    | 120 ms    |
| Total latency p95            | 8000 ms  | 12000 ms | 18000 ms  |
| Retry latency p95            | 0 ms     | 500 ms   | 1500 ms   |

## Excluded from these budgets
- The first 60 s of traffic after a deploy (warm-up window).

## Where the numbers come from
- Dashboard: Grafana `llm/latency/coding-agent` (link).
- Span: `llm.agent.turn` with `app.latency.ttft_ms`, `app.latency.tpot_ms`,
  `app.latency.total_ms`, `app.latency.retry_ms`, `app.retry.attempt_number`.
- Retention: 14 days.

## Owner and revisit
Owner: Coding Agent team (`@agent-apps`). Reviewed: 2026-11-05. Next review:
2027-02-05.
```

```markdown
# L6 — latency-spec.md — realtime voice companion
date: 2026-11-05
next-review: 2027-02-05

## Surface shape
Realtime voice-conversation feature (duplex WebSocket). Users perceive silence
longer than ~300 ms as awkward; a half-second-silent assistant breaks the
"conversation" feel. TPOT is measured in audio frames per second, not tokens;
tool calls (home-automation, calendar, memory lookup) happen inline and are
the highest-leverage number on the surface.

## Budgets (rolling 5-minute p95, prod)
| Metric                       | Green    | Yellow   | Red      |
| ---------------------------- | -------- | -------- | -------- |
| TTFT p95                     | 250 ms   | 400 ms   | 700 ms   |
| TPOT p95 (audio frames/s)    | 24 fps   | 18 fps   | 12 fps   |
| Total latency p95            | 3000 ms  | 5000 ms  | 8000 ms  |
| Retry latency p95            | 0 ms     | 150 ms   | 400 ms   |
| Tool-call round-trip p95     | 150 ms   | 300 ms   | 500 ms   |
| Tool-call round-trip p99     | 300 ms   | 600 ms   | 1000 ms  |

## Excluded from these budgets
- The first 120 s of traffic after a deploy (duplex connection warm-up is
  longer than the streaming-chat warm-up).
- Composed STT→LLM→TTS fallback sessions, which are known-degraded and tagged
  `mode=composed_fallback` on the span; separate SLO applies.
- Synthetic probes tagged `probe=true`.

## Where the numbers come from
- Dashboard: Honeycomb board `voice/latency/primary` + separate board
  `voice/latency/composed_fallback` (link).
- Span: `llm.voice.turn` with `app.latency.ttft_ms`, `app.latency.tpot_fps`,
  `app.latency.total_ms`, `app.latency.retry_ms`, `app.retry.attempt_number`,
  `app.tool.round_trip_ms`, `app.voice.mode`.
- Retention: 7 days (voice sessions carry PII; short retention is by policy).

## Owner and revisit
Owner: Voice Platform (`@voice-platform`). Reviewed: 2026-11-05. Next review:
2027-02-05.
```

**Checkpoint:** `candidates.md` contains the six sketches above, each labelled `L1`..`L6`.

## Step 3b — Pick the clean ones first

Before auditing for failures, identify the files that *do not* violate any failure mode and whose required fields are all present. This is deliberate: if you cannot pick the clean ones, your rubric is giving false positives, and that is the most expensive kind of review comment.

Jot your guess in `audit.md` as a one-line answer ("Clean: Ln, Ln.") before you write any per-file entries.

## Step 4 — Write the audit

Open `audit.md`. For each of the six files, write an entry in this shape:

```markdown
### L1 — latency-spec (support-chat agent)

**Failure modes:** none.

**Required fields:** Surface shape (streaming SSE chat; "user is waiting" tied
to first-token paint) ✓; Budgets table with all six chapter-01 rows (TTFT,
TPOT, total, retry, tool-call p95 and p99) ✓; Excluded populations (warm-up,
oversized prompts, probes) ✓; Dashboard link + span names + retention window
✓; Owner + next-review ✓.

**Diagnosis:** clean. The surface shape is matched to the chapter's streaming-
chat example; the budgets include the tool-call p99 row specifically because
the escalation path has tool calls; the exclusions name the three canonical
populations. The revisit is on a quarterly cadence.
```

Three rules for your entries:

- **Name each failure mode by number** (1–7 from the rubric above). Reviewers scan for mode numbers before they scan for prose.
- **Walk the required-fields checklist in one line.** If your diagnosis is more than six or seven sentences, you are writing a redesign memo, not an audit.
- **The smallest fix is a sentence**, not a rewritten spec. If your fix is longer than the spec, you are rebuilding, not auditing.

For the clean files, say so explicitly — do not leave the entry blank. If one of the positive invariants is thin (e.g. the tool-call p99 is omitted because the surface has no tools), note it as a *polish* rather than a failure.

Write entries for L1 through L6 before you compare with the reference.

## Step 5 — Check your audit against the reference

After your audit is written, compare against the reference. Do **not** read this before step 4 — the drill fails if you reverse-engineer the answers.

Click through the collapsible when ready:

<details>
<summary>Reference audit</summary>

- **L1 — streaming support-chat agent.** Clean. Surface shape is explicit (streaming SSE, abandonment tied to first-token paint); all six chapter-01 vocabulary rows are present with per-surface-plausible thresholds (TTFT green 900 ms sits inside chapter 01's "~1000 ms green" guidance for conversational chat; TPOT green 40 ms/token is the chapter's exact figure); the excluded populations list warm-up, oversized prompts, and probes separately; the dashboard and span names are checkable; the next-review is quarterly.

- **L2 — "the surface."** Failure modes **1** (single "response time" scalar — the whole chapter-01 vocabulary has been collapsed into one number; TTFT and TPOT have vanished), **2** (no retry latency row, no `attempt_number` on the span — p99 drift from retry storms will be invisible), **3** (no tool-call row — even if this surface has no tools today, the spec does not say so and will not catch a tool addition in a later release), **4** (the single row says "response time" with no window or percentile specified; even reading it most charitably as "p95," there is no indication of the alerting window — probably averaged in Grafana at whatever the default is), **5** (the number is generic; no tie to what breaks the user on this specific surface — and the Surface line literally says "Chat" with no additional context), **6** (no excluded populations at all), **7** (Owner `TBD`, Next review `TBD`, no next-review date, and the spec body is one word under Surface shape). **Fix (smallest):** reject the PR; this is a template-skeleton submission, not a decision note. The author needs to pick which chat surface this is for, write the surface-shape paragraph accordingly, fill the six budget rows with thresholds grounded in that surface's user-experience break-points, list the excluded populations, point at a dashboard / span, and assign the spec an owner.

- **L3 — code-completion inlay.** Clean. The surface is non-streaming by design — the chapter calls out this exact shape in §"Per-surface examples of budgets": *"Total latency p95 is the only number that matters; ~300–500 ms green / ~800 ms yellow / >1000 ms red. TTFT and TPOT are irrelevant to the user because they never see intermediate tokens."* The spec matches: Total latency is budgeted, TTFT / TPOT are noted as captured-for-diagnostics-but-not-alerted, the retry row is present, tool-call rows are absent and the absence is explained (no tool calls on this surface). The excluded populations include the known pathology (multi-line string literals). Owner and quarterly review are present. This is the chapter's non-streaming example applied correctly — not a failure of "missing rows" but a deliberate match to the surface.

- **L4 — "background enrichment pipeline" with chat-shaped spec.** Failure modes **2** (no retry latency row; the budgets table has TTFT / TPOT / Total but no retry — any retry-storm will hide in the TTFT or Total number), **3** (no tool-call round-trip row, and the Surface section is a copy-paste that does not tell us whether this surface has tools), **5** (the surface is named "background enrichment pipeline" at the top but the Surface shape section says *"Streaming SSE chat"* — the budgets table is the chat shape, which is *the wrong spec shape for this surface*; a true background surface, per chapter 01's §"Per-surface examples of budgets," should have "no TTFT budget at all — the surface is a webhook or a database write. Budget is on total per-item latency (loose — minutes are fine) and per-batch throughput. This surface is the canonical candidate for chapter 03's batch API"), **6** (Excluded populations is literally `(None.)` — no exclusions at all, so a single warm-up request or a known-oversized prompt will poison the p95 window), **7** (the next-review is set to one year out — chapter 01 says *"A yearly review is a fossil; a quarterly review is a living spec"*). **Fix:** reject; this is either the wrong spec applied to the right surface, or the right spec applied to the wrong surface — either way, the Surface shape section does not match the top-line surface name and the budget shape is a chat spec on a background pipeline. Either (a) rewrite the Surface section and keep the chat budgets (if the pipeline is in fact a streaming interactive surface mis-named) or (b) replace the budgets table with a background-surface shape (per-item latency budget, throughput budget, no TTFT budget). Also: tighten the review cadence and fill in the exclusions.

- **L5 — agentic coding assistant.** Failure modes **3** (no tool-call round-trip row — the Surface shape explicitly says *"each turn the model may call up to three tools"* and then the budgets table has no row for `tool_round_trip_ms` at any percentile; chapter 01 §"Anti-patterns" names this exactly: *"Tool-call round-trip untimed. Agents look fast in isolation and slow in aggregate; the answer is almost always that two tool calls at 400 ms each are the whole budget. Instrument the tools."* On a three-tool-per-turn surface, the tool-call round-trip is likely the single largest debt on total latency and the spec is silent on it). The span line does not include `app.tool.round_trip_ms`. **Fix:** add a Tool-call round-trip p95 and p99 row with per-surface-plausible thresholds (likely 200–300 ms green given a chat-like total budget), add `app.tool.round_trip_ms` and `app.tool.name` to the span attribute list, and consider adding a per-turn `tool_round_trip_ms_total` sum (chapter 01 §"Tool-call round-trip" explicitly recommends summing per-turn round-trips into a single attribute for the p95 of the total). Required fields otherwise present; owner and quarterly review in place. This is a single-failure-mode miss but on this surface it is the single highest-leverage number.

- **L6 — realtime voice companion.** Clean. The surface shape is explicit (duplex WebSocket, ~300 ms silence as the break point); TTFT p95 green at 250 ms matches chapter 01's §"Per-surface examples of budgets" for realtime voice ("TTFT p95 <300 ms is table stakes"); TPOT is measured in audio frames per second rather than ms/token (also called out in the chapter — *"TPOT is measured differently (audio frames per second, not tokens)"*); tool-call round-trip is budgeted at both p95 and p99 because chapter 01 names it as *"the highest-leverage number"* on this surface; the composed STT→LLM→TTS fallback mode is explicitly split into its own SLO rather than averaged in; the warm-up exclusion is lengthened to match the duplex connection startup cost. Polish: short retention (7 days) is explained as a PII-policy consequence — worth confirming with the privacy / data-security peer role (mod-107 / mod-110) but legitimate as written.

Clean set: **L1, L3, L6**. (Three of six. L2 is rejected on the full anti-pattern list — single-scalar budget, no retry, no tools, no exclusions, no owner. L4 is rejected on surface-shape / spec-shape mismatch and a yearly review cadence. L5 is rejected on a single but load-bearing miss — the tool-call row on a tool-heavy agent.)

</details>

If your audit misses any item on the reference, the gap is the reflex to work on. The common ones:

- **Letting L2's "response time" row stand as a draft that will get filled in later.** The budgets table is the artefact — if it collapses the vocabulary into one row, the spec has already lost the signal the chapter is built to preserve. Reject at the template-skeleton stage.
- **Reading L3's absence of TTFT / TPOT rows as a failure.** The chapter is explicit that the inlay surface deliberately does *not* budget TTFT and TPOT because the user never sees intermediate tokens — the absence is a surface-correct choice, not a gap. Rejecting L3 would be a false positive.
- **Missing L4's surface / spec-shape mismatch.** The top-line names a background pipeline; the Surface shape names a streaming chat; the budgets are chat-shaped. Chapter 01 §"Per-surface examples of budgets" specifically splits chat and background — a background surface has "no TTFT budget at all." The mismatch is the signal.
- **Forgiving L5 because "the surface has a Retry latency row and most of the vocabulary."** The tool-call row is the chapter's named highest-leverage number for agent surfaces; its absence on a three-tool-per-turn surface is the chapter's named anti-pattern verbatim.
- **Reading L6's audio-frame TPOT as a deviation from the vocabulary.** The chapter calls out that TPOT on voice is measured in audio frames per second rather than tokens — the spec is applying the chapter's exact guidance for the surface, not deviating from it.

**Checkpoint:** `audit.md` has six entries covering L1–L6. Each entry either names at least one failure mode with its rubric number and offers the smallest fix, or says "clean" and walks the required-fields checklist that clears it.

## Step 6 — Write the summary

Open `summary.md` and produce a two-part artefact.

**Part 1 — the file × failure-mode matrix.** One row per file, columns for the seven failure modes (1–7). Mark cells with `x` (violates) or blank (clean). A clean row has no `x`s.

```markdown
| File | 1 scalar | 2 no-retry | 3 no-tool | 4 avg/window | 5 wrong-shape | 6 no-excl | 7 no-owner |
|------|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| L1   |   |   |   |   |   |   |   |
| L2   | x | x | x | x | x | x | x |
| L3   |   |   |   |   |   |   |   |
| L4   |   | x | x |   | x | x | x |
| L5   |   |   | x |   |   |   |   |
| L6   |   |   |   |   |   |   |   |
```

(Your matrix should match the reference unless you spotted something extra — it is fine to be stricter; the drill is about not being more permissive.)

**Part 2 — the honest paragraph.** One short paragraph (three to five sentences) answering: *which of the seven failure modes were you most tempted to let slide, and what argument did you have to overrule?* Example shape, in your own words:

> "L5's missing tool-call row was the easiest to let slide — the spec has most of the vocabulary, the owner is named, the review is quarterly, and the overall Total latency budget could in principle 'cover' the tool cost by virtue of being an upper envelope. What I had to remind myself is that chapter 01's whole point is that aggregating tool round-trip into Total hides *the exact number you can move* — the tool is the applied engineer's lever and the provider dashboard cannot see it. A three-tool-per-turn surface without a tool-call row is the chapter's named anti-pattern verbatim; letting it slide would mean the spec cannot flag the single most-likely-to-regress number on the surface."

That paragraph is the reflex the drill cements. The failure mode you are tempted to forgive is the one that ships to production.

## Checkpoint (lab-level)

You are done when all of the following hold:

1. `audit.md` has six entries covering L1–L6. Each entry either names at least one failure mode with its rubric number and offers the smallest fix, or says "clean" and walks the required-fields checklist that clears it.
2. The clean file(s) you picked are a subset of the reference set (L1, L3, L6).
3. `summary.md` has the file × failure-mode matrix and the honest paragraph.
4. You did not read the reference section before writing your audit.

If all four hold, you have the reflex chapter 01 asks for: *reading a per-surface latency spec the way a reviewer will — not as "here's what the author meant," but as "here is the spec, here is the next incident it claims to catch, and here is the signal it will fail to catch when that incident actually fires."*

## Common failure modes to watch in your own run

- **Reading "response time p95: 3000 ms" as a reasonable first draft.** A single scalar is the chapter's top anti-pattern — rolling TTFT + TPOT + retries into one number is specifically what hides prefill problems, decode problems, and retry storms from each other. Reject at the single-scalar shape.
- **Letting "TBD" stand in the Owner / Next-review fields.** The spec that lives in a PDF from last year starts life with no owner and no revisit date; the fix is at authoring time, not "we'll come back to it."
- **Forgiving a missing tool-call row on an agent surface because "the Total latency catches it in aggregate."** The tool-call round-trip is the chapter's named highest-leverage number for agent / voice surfaces specifically because it is the one the applied engineer can move and the provider dashboard cannot see. Aggregating it away defeats the point.
- **Missing a surface-shape / spec-shape mismatch.** A background-pipeline spec that uses chat-shape budgets, or a voice-surface spec that uses chat-latency thresholds, has the wrong *shape* of spec — not a missing row, but a mis-matched one. The Surface section exists specifically to make this mismatch readable at a glance.
- **Accepting "excluded: none" without comment.** Chapter 01 names warm-up, oversized prompts, and synthetic probes as the canonical exclusions for a reason — their absence will poison the p95 window the first time any of them fires, and the spec will fail against its own number.
