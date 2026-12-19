# lab-03: SLO Spec and Burn-Rate Alert Audit Drill

**Estimated effort:** 45–60 minutes
**Covers:** [chapter 05 — Retries, Hedging, SLOs, and Burn-Rate Alerts](../05-retries-hedging-slos-and-burn-rate-alerts.md), §"Retry strategy," §"Hedged requests," §"The SLI, the SLO, and the error budget," §"Burn-rate alerts," §"Putting the levers together," §"Consuming MLPerf serving benchmarks," and §"Anti-patterns."

## Objective

Build the reflex of reading a one-page `docs/slo-spec.md` and deciding, in under five minutes per file, whether the spec is an SRE-grade contract with a real budget and a wake-up-the-right-person alerting posture — or whether it is a dashboard screenshot with ambition. You will audit a pre-written pack of six candidate per-feature SLO specs, label each against the chapter-05 failure modes, and write the smallest fix per file. The deliverable is a short memo, not a monitoring-config PR — the drill is the audit, not the rebuild.

This is the pre-implementation drill underneath [exercise-05](../exercises/exercise-05-slo-and-burn-rate-alert-for-a-feature.md). The exercise asks you to ship an SLO spec with burn-rate alerts for a real feature; this lab isolates the reflex you need before you can review a peer's SLO-spec PR with confidence — reading a `docs/slo-spec.md` and spotting which lines will leave the next sustained degradation invisible to the on-call.

## Prerequisites

- You have read [chapter 05](../05-retries-hedging-slos-and-burn-rate-alerts.md) in full, especially §"Retry strategy," §"Hedged requests," §"The SLI, the SLO, and the error budget," §"Burn-rate alerts," §"Putting the levers together," §"Consuming MLPerf serving benchmarks," and §"Anti-patterns."
- You do **not** need a monitoring stack, a provider account, or any runtime for this lab — the deliverable is a Markdown memo. ~45–60 minutes of reading and writing.

## Expected outputs

- A directory `~/mod-109-lab-03/` with:
  - `audit.md` — one entry per candidate file, labelling the failure mode(s) by number and offering the smallest fix per file.
  - `summary.md` — a short closing table (file × failure modes) and a one-paragraph note on *which failure mode you found yourself most tempted to let slide*.

## Step 1 — Create the workspace

```bash
mkdir -p ~/mod-109-lab-03
cd ~/mod-109-lab-03
```

**Checkpoint:** `~/mod-109-lab-03` exists and is your working directory.

## Step 2 — Fix the rubric

Before you read any files, write the rubric in a scratch file. The disciplines the audit is scoring against:

**Required fields a sound SLO spec includes** (chapter 05 §"The SLI, the SLO, and the error budget," §"Burn-rate alerts," §"Putting the levers together"):

- An **SLI expression** written as a *boolean over one span* — latency clause AND success clause AND structural-validity clause (whatever mod-106 defined for this feature). Chapter 05: *"Write the SLI expression down before you write the SLO. If you cannot express it as a boolean over one span, you cannot alert on it."*
- An **SLO** — target (usually 99% or 99.5% over 28 days, rarely 99.9% for an LLM feature) and a rolling window (28 days standard; 7 days for early-lifecycle features that iterate fast).
- An **error budget** stated as a *quantity*, not just a percentage — `(1 - SLO) × 28d request volume`. Chapter 05: *"The error budget is a quantity — at 10M requests/28d, 1% budget = 100k allowed bad requests over the window."*
- A **Levers** table naming — for this feature — the retry budget (with max attempts, backoff, and the retry-budget ratio), the hedge (with trigger delay and target failure domain), the fallback (circuit-breaker trigger and target), and the degrade (what capability is turned off and who signed off). Chapter 05: *"The SLO spec should name which lever fires at which burn rate."* Every lever names what it costs — cost per call or a capability trade — because *"the point of naming levers is that on-call knows what they are trading away."*
- **Burn-rate alerts** following the multi-window, multi-burn pattern — fast (14.4× over 1h, 5-min hold → page) and slow (6× over 6h, 15-min hold → ticket). Chapter 05 cites Google SRE Workbook chapter 5 directly.
- An **Owner / revisit** line with a named team and a next-review date. Chapter 05: *"No revisit cadence on the SLO. Traffic grows, tools evolve, the model swaps; the SLO from 18 months ago is now aspirational or trivially met. Review quarterly."*

**The seven SLO-spec failure modes to score each file against** (numbered 1–7 so you can label the audit rows):

1. **SLI is prose, not a boolean over one span.** The SLI section reads *"users should get fast, correct responses"* or similar. Chapter 05 §"Anti-patterns" — *"SLO without an SLI expression. 'We should be fast' is not an SLI. Write the boolean."* Without the boolean form, no alert can fire on the condition.
2. **SLO aspiration without justification.** Target is 99.9% on a feature with provider-tail-dominated latency and no stated reason; or 99.99% without a mature-provider-posture argument. Chapter 05: *"Do not pick 99.9% for an LLM feature without a strong reason; provider tail variance makes it aspirational."* The spec needs to justify any number above 99.5% — otherwise the budget becomes aspirational and the burn-rate math is off.
3. **Retry with no budget / no jitter / too many attempts.** The retry lever is named but the config is a retry-storm pattern: no `max_ratio`-style budget, no jitter (or fixed backoff), or `max_attempts > 3`. Chapter 05 §"Anti-patterns" — *"Retry with no budget ... Backoff without jitter ... Retry on 4xxs"*. The safe range is 2–3 attempts, exp backoff + jitter, budget 5–10% of window.
4. **Hedging always, or hedging with cost unaccounted.** The hedge lever fires on every request rather than after the primary's p95 deadline, *or* the spec names the hedge but does not state the expected cost uplift or where losing hedges land in the ledger. Chapter 05 §"Anti-patterns" — *"Hedging always. Doubles cost; hurts the provider's fleet globally"* and the chapter's rule: *"Hedge only after the p95 threshold, and only for surfaces where p99 matters enough."* The cost-attribution discipline from chapter 04 (losing hedges tagged `hedge_role: "loser"`) is a sibling requirement.
5. **P95 threshold alert instead of multi-window burn-rate.** The alert section reads "alert when TTFT p95 > N for 5 minutes" or similar — a single-threshold rule on a raw latency number, not a budget-aware burn rate. Chapter 05 §"Anti-patterns" — *"P95 threshold alerting instead of burn-rate. Alerts fire on transient spikes; ops turns off the alert; the real bleed is invisible. Multi-window burn-rate is the industry pattern for a reason."*
6. **MLPerf as the SLO (or MLPerf nowhere, when a plausibility check would have flagged a problem).** The spec sets its production latency numbers equal to (or above the plausible range of) MLPerf's reference frame; or the spec has no plausibility-sanity-check at all on a surface whose observed TPOT is wildly off the model's capability. Chapter 05: *"MLPerf inference benchmarks are a reference frame owned by `ai-infra-performance` and `model-evaluation-engineer`; the applied engineer consumes them to sanity-check plausibility, not to author the SLO."* And §"Anti-patterns" — *"MLPerf as the SLO. Setting a production TTFT SLO equal to the MLPerf reference is over-committing."*
7. **No revisit cadence / no owner / no lever table.** The spec is dated once and sets no next-review date, or the levers section is empty / "TBD," or the Owner is "the team." Chapter 05 §"Anti-patterns" — *"No revisit cadence on the SLO ... Review quarterly."* The levers table is the chapter's load-bearing *runbook* substrate; without it, on-call has an alert and no instrument.

A file is clean only when every required field is present *and* none of the seven failure modes applies. "Clean" is a signal of confidence, not laziness — a file that is sound should be called sound.

## Step 3 — Read the six candidate sketches

Paste the following into `candidates.md` in your workspace so you can annotate alongside it. Each sketch is drawn from the shapes real teams ship on their first SLO-spec PR. Two of the six are soundly-written (control cases); four hide one or more of the failure modes. Do not assume every file has a bug.

The target feature varies file to file; read each spec's top-line context to anchor the audit. Assume PR-gate context: these sketches land in `docs/slo-spec.md` for a feature review.

```markdown
# S1 — slo-spec — support-chat agent — 2026-11-05
Feature: streaming SSE support chat; 28d volume ~10M requests; provider
Anthropic primary with a Bedrock mirror as fallback.

## SLI
SLI_good(span) := (
    span.app.latency.ttft_ms < 2500
    AND span.gen_ai.response.finish_reason IN ("stop", "tool_calls")
    AND span.app.structural_validity = "pass"
    AND span.app.retry.attempt_number <= 2
)

## SLO
Target: 99% good over 28d rolling.
Window: 28d.
Error budget: 1% × 10M = 100k bad requests per 28d.

## Levers
- Retry: max 2 attempts, exp backoff + jitter (base 200 ms), retry budget 5%
  of window traffic. Retryable: 5xx, 429, Anthropic `overloaded_error`.
  Non-retryable: 4xx (except 429), `content_filter`, `prompt_blocked`.
- Hedge: fire secondary to Bedrock mirror at t = 1200 ms if no first token.
  Expected cost uplift at steady state: ~12% on p99 tail. Losing hedges
  tagged `hedge_role: "loser"` in the ledger.
- Fallback: circuit-break to Bedrock mirror after 5 consecutive 5xx from
  Anthropic direct (mod-108 chapter 02 substrate).
- Degrade: on burn_rate_6h > 6 for 15 min, disable the optional "cite sources"
  tool that adds ~700 ms to p95 (product sign-off: @product/support).

## Burn-rate alerts
- Fast: burn_rate_1h > 14.4 for 5 min → page the on-call rotation.
- Slow: burn_rate_6h > 6 for 15 min → ticket to the applied AI team.

(Thresholds: 14.4× over 1h consumes the 28d budget in ~2d; 6× over 6h in
~4-5d — Google SRE Workbook ch. 5.)

## MLPerf plausibility check
Current TPOT p95 ~45 ms/token on Claude 3.5 Sonnet via Anthropic direct.
MLPerf-shape serving benchmarks for comparable-tier Claude models on current
hardware report ~22–30 ms/token server p95; we are within 1.5–2× of the
reference frame, consistent with gateway + retry + network overhead. If TPOT
p95 drifts past 80 ms/token, open an incident with `ai-infra-performance`
to check whether the gap is prefix-cache misses, rate-limit throttling, or
provider-fleet variance.

## Owner and revisit
Owner: Applied AI team (`@ai-apps`). Reviewed: 2026-11-05. Next review:
2027-02-05.
```

```markdown
# S2 — slo-spec — the chat thing — 2026-11-05
Feature: chat.

## SLI
Users should get fast, correct responses with low latency.

## SLO
99.99% uptime.

## Levers
TBD.

## Alerts
Alert when response time p95 > 2000 ms for 5 min.

## Owner
The team.
```

```markdown
# S3 — slo-spec — code-completion inlay — 2026-11-05
Feature: IDE code-completion inlay; 28d volume ~50M requests; provider OpenAI
primary with Fireworks (open-weights) as mirrored fallback.

## SLI
SLI_good(span) := (
    span.app.latency.total_ms < 800
    AND span.gen_ai.response.finish_reason = "stop"
    AND span.app.structural_validity = "pass"
    AND span.app.retry.attempt_number <= 2
)

## SLO
Target: 99% good over 28d rolling.
Error budget: 1% × 50M = 500k bad requests per 28d.

## Levers
- Retry: max 5 attempts, fixed 200 ms backoff, no budget cap.
  Retryable: any non-200 response.
- Hedge: fire secondary on every request immediately (concurrent primary +
  mirror, take first). Cost uplift: ~95% (a rough doubling is expected).
- Fallback: on primary outage, use the Fireworks mirror.
- Degrade: TBD.

## Burn-rate alerts
- Fast: burn_rate_1h > 14.4 for 5 min → page.
- Slow: burn_rate_6h > 6 for 15 min → ticket.

## Owner and revisit
Owner: IDE Platform (`@ide-platform`). Reviewed: 2026-11-05. Next review:
2027-02-05.
```

```markdown
# S4 — slo-spec — nightly digest summariser — 2026-11-05
Feature: nightly tenant-digest summariser; 28d volume ~1.2M requests;
provider OpenAI Batch API with a sync OpenAI fallback for late batches.

## SLI
SLI_good(record) := (
    record.app.freshness_delay_h < 4
    AND record.gen_ai.response.finish_reason = "stop"
    AND record.app.structural_validity = "pass"
)

## SLO
Target: 99.5% good over 28d rolling.
Error budget: 0.5% × 1.2M = 6000 bad records per 28d.

## Levers
- Retry on the Batch submission: max 2 attempts (submit, re-submit on
  rejection), no retry on individual line failures (those drop to the
  sync fallback). Jitter on the submit retry.
- Hedge: n/a — batch only; hedging a 24-hour-window job would double the
  bill for no latency benefit.
- Fallback: on batch deadline breach (3.5h poll ceiling, inside the 4h
  freshness SLA), re-issue the affected `custom_id`s to the sync OpenAI
  endpoint. Fall-through rate is itself a monitored series (target < 3%).
- Degrade: on burn_rate_6h > 6 for 15 min, drop the long-tail enrichment
  sub-section of the digest (reduces output tokens ~40%, sign-off:
  @product/digest).

## Burn-rate alerts
- Fast: burn_rate_1h > 14.4 for 5 min → page.
- Slow: burn_rate_6h > 6 for 15 min → ticket.

## MLPerf plausibility check
Batch API's latency is a window, not a serving latency — MLPerf serving
benchmarks are not the applicable reference frame here. Provider-published
batch SLAs (24h window, typical completion in hours) are the comparable
number; our 3.5h poll ceiling is well inside that.

## Owner and revisit
Owner: Data Platform (`@data-platform`). Reviewed: 2026-11-05. Next review:
2027-02-05.
```

```markdown
# S5 — slo-spec — agentic research assistant — 2026-11-05
Feature: multi-turn agentic research assistant; 28d volume ~2M turns;
provider Anthropic primary. No fallback configured today.

## SLI
SLI_good(span) := (
    span.app.latency.ttft_ms < 3500
    AND span.gen_ai.response.finish_reason IN ("stop", "tool_calls")
    AND span.app.structural_validity = "pass"
)

## SLO
Target: 99.9% good over 28d rolling.
Error budget: 0.1% × 2M = 2000 bad turns per 28d.

## Levers
- Retry: max 3 attempts, exp backoff + jitter, budget 10% of window.
- Hedge: not implemented (no second provider wired for this feature today).
- Fallback: n/a.
- Degrade: TBD.

## Burn-rate alerts
- Fast: burn_rate_1h > 14.4 for 5 min → page.
- Slow: burn_rate_6h > 6 for 15 min → ticket.

## Owner and revisit
Owner: Research Agents team. Reviewed: 2026-11-05.
```

```markdown
# S6 — slo-spec — tenant Q&A over knowledge base — 2026-11-05
Feature: tenant-facing Q&A assistant over the tenant's own KB; 28d volume
~6M requests across tenants; provider Anthropic on Bedrock primary, with
Anthropic direct as a mirrored fallback. RAG retrieval runs through a
per-tenant pgvector index.

## SLI
SLI_good(span) := (
    span.app.latency.ttft_ms < 2000
    AND span.gen_ai.response.finish_reason IN ("stop", "tool_calls")
    AND span.app.structural_validity = "pass"
    AND span.app.retry.attempt_number <= 2
    AND NOT (span.app.outcome = "moderation_refusal" AND span.app.moderation_category = "legitimate_refusal")
)

## SLO
Target: 99.5% good over 28d rolling.
Error budget: 0.5% × 6M = 30k bad requests per 28d.

## Levers
- Retry: max 2 attempts, exp backoff + jitter (base 250 ms), retry budget
  7% of window. Retryable: 5xx, 429, `overloaded_error`. Non-retryable:
  4xx (except 429), `content_filter`, `prompt_blocked`.
- Hedge: fire secondary to Anthropic-direct mirror at t = 1500 ms if no
  first token. Expected steady-state cost uplift: ~15% on p99 tail (losing
  hedges budgeted and attributed via `hedge_role: "loser"` in the ledger).
- Fallback: circuit-break to Anthropic direct after 5 consecutive 5xx from
  Bedrock (mod-108 chapter 02 substrate).
- Degrade: on burn_rate_6h > 6 for 15 min, drop the citations-pass tool
  (~800 ms off p95; sign-off: @product/qa). Severe-burn (burn_rate_1h > 30)
  tier returns a "having trouble, retry?" state to the user on top of the
  degrade.

## Burn-rate alerts
- Fast: burn_rate_1h > 14.4 for 5 min → page the applied-AI on-call rotation.
- Slow: burn_rate_6h > 6 for 15 min → ticket.

(14.4× / 6× thresholds correspond to ~2d / ~4-5d full-budget consumption
per Google SRE Workbook ch. 5 "Alerting on SLOs.")

## MLPerf plausibility check
Current TTFT p95 ~1750 ms, TPOT p95 ~35 ms/token on Claude 3.5 Sonnet via
Bedrock. MLPerf-shape serving benchmarks for Claude-tier models on current-
gen hardware report server p95 TPOT in the ~22–30 ms/token band; our
production number is ~1.3× the reference, consistent with gateway +
retrieval-overhead + Bedrock path. If TPOT drifts past 70 ms/token, open
an incident with `ai-infra-performance`.

## Owner and revisit
Owner: KB Assistant team (`@kb-assistant`). Reviewed: 2026-11-05. Next
review: 2027-02-05.
```

**Checkpoint:** `candidates.md` contains the six sketches above, each labelled `S1`..`S6`.

## Step 3b — Pick the clean ones first

Before auditing for failures, identify the files that *do not* violate any failure mode and whose required fields are all present. This is deliberate: if you cannot pick the clean ones, your rubric is giving false positives, and that is the most expensive kind of review comment.

Jot your guess in `audit.md` as a one-line answer ("Clean: Sn, Sn.") before you write any per-file entries.

## Step 4 — Write the audit

Open `audit.md`. For each of the six files, write an entry in this shape:

```markdown
### S1 — slo-spec (support-chat agent)

**Failure modes:** none.

**Required fields:** SLI as boolean over one span (TTFT + finish_reason +
structural_validity + attempt_number ≤ 2) ✓; SLO (99% over 28d, error budget
as a quantity — 100k / 28d) ✓; Levers table (retry with budget + jitter + 2
attempts; hedge at t = p95 to a different failure domain with named cost
uplift and ledger attribution; fallback circuit-breaker to the mirror;
degrade with product sign-off) ✓; Burn-rate alerts (14.4× / 6× on 1h / 6h
windows with the SRE Workbook citation inline) ✓; MLPerf plausibility
paragraph grounded in a concrete reference band ✓; Owner + quarterly review
✓.

**Diagnosis:** clean. Every lever names its cost (retry budget as % of
window; hedge uplift in %; degrade in ms and in product capability). The
SLI's `attempt_number <= 2` clause pulls retries into the SLI explicitly so
the budget is spent on *real* bad requests rather than hidden under retry
inflation.
```

Three rules for your entries:

- **Name each failure mode by number** (1–7 from the rubric above). Reviewers scan for mode numbers before they scan for prose.
- **Walk the required-fields checklist in one line.** If your diagnosis is more than six or seven sentences, you are writing a redesign memo, not an audit.
- **The smallest fix is a sentence**, not a rewritten spec. If your fix is longer than the spec, you are rebuilding, not auditing.

For the clean files, say so explicitly — do not leave the entry blank. If one of the positive invariants is thin (e.g. the MLPerf paragraph is deliberately short because the surface is a batch workload where MLPerf is not applicable), note it as a *polish* rather than a failure.

Write entries for S1 through S6 before you compare with the reference.

## Step 5 — Check your audit against the reference

After your audit is written, compare against the reference. Do **not** read this before step 4 — the drill fails if you reverse-engineer the answers.

Click through the collapsible when ready:

<details>
<summary>Reference audit</summary>

- **S1 — support-chat agent.** Clean. SLI is a boolean over one span; the SLO (99% / 28d / 100k budget) is justified against a real traffic volume; the retry lever is budgeted, exp-backoff + jitter, 2 attempts, enumerated-retryable error codes (including explicitly non-retryable `content_filter` / `prompt_blocked` — chapter 05's anti-pattern "Retry on 4xxs" explicitly covered); the hedge is at t = 1200 ms (roughly the p95 TTFT line from a chat latency spec) to a *different failure domain* (Bedrock mirror rather than back to Anthropic direct); losing hedges are tagged in the ledger per chapter 04 attribution; the degrade has product sign-off; the burn-rate alerts use the canonical 14.4× / 6× thresholds with the SRE Workbook citation inline. The MLPerf paragraph names a concrete reference-frame band (22–30 ms/token server p95) and a threshold for when to escalate to `ai-infra-performance`.

- **S2 — "the chat thing."** Failure modes **1** (SLI is a prose wish — *"Users should get fast, correct responses with low latency"* — chapter 05's named anti-pattern verbatim: *"SLO without an SLI expression. 'We should be fast' is not an SLI. Write the boolean."*), **2** (SLO target 99.99% — chapter 05: *"Do not pick 99.9% for an LLM feature without a strong reason; provider tail variance makes it aspirational"* — 99.99% has even less justification), **5** (alert is a raw p95-threshold on response time with no budget awareness, not a burn-rate — chapter 05's named anti-pattern), **7** (levers `TBD`, owner "The team," no next-review date, no MLPerf check). The spec is a template-skeleton. **Fix (smallest):** reject. Author must write the SLI as a boolean, drop the SLO to 99% or justify the higher number, populate the levers table (retry, hedge, fallback, degrade with product sign-offs), replace the threshold alert with burn-rate alerts, name the owner and the next-review date.

- **S3 — code-completion inlay.** Failure modes **3** (retry config is a textbook retry-storm: `max 5 attempts, fixed 200 ms backoff, no budget cap`, and retryable is *"any non-200"* — chapter 05 names all four problems verbatim: *"Retry with no budget"* (no `max_ratio`), *"Backoff without jitter"* (fixed 200 ms, no jitter), *"Retry on 4xxs"* (any non-200 includes 4xx — a `content_filter` refusal will be retried 5 times, costing 5× for nothing), and the attempt cap is well past the chapter's safe range of 2–3), **4** (hedge fires on *every* request — "concurrent primary + mirror, take first" — doubles cost; chapter 05 §"Anti-patterns" verbatim: *"Hedging always. Doubles cost; hurts the provider's fleet globally"* — and the stated ~95% cost uplift confirms the author knows and shipped anyway). The SLI, SLO, burn-rate alerts, and owner/revisit are otherwise well-shaped. **Fix:** drop retry to 2–3 attempts with exp-backoff + jitter and a 5–10% budget; enumerate retryable error classes (exclude 4xx except 429); change the hedge from "always on" to "fire secondary at t = <p95 total latency, likely ~400–500 ms for an inlay>." The current hedge is why the per-request cost is nearly double what the model's unit price would predict.

- **S4 — nightly digest summariser.** Clean. This is the batch-workload shape of an SLO spec. The SLI is defined on a *record* rather than a span (because the batch workload's unit of accounting is the digest record — chapter 03 substrate); the freshness clause captures the 4h product SLA; the retry lever applies to batch submission not to individual lines (correct, because batch line failures drop to the sync fallback); hedging is called out as explicitly n/a with a one-line justification; the fallback is the sync endpoint with a 3.5h poll ceiling inside the 4h SLA; the fall-through rate is itself a monitored series (chapter 03's discipline carried through to the SLO spec); degrade has product sign-off. The MLPerf plausibility paragraph correctly notes that MLPerf serving benchmarks are not the applicable reference frame for a batch workload and cites the provider-published batch SLA instead — chapter 05's point that *"MLPerf is not your SLO"* applied honestly.

- **S5 — agentic research assistant.** Failure modes **2** (SLO target 99.9% on a feature with no fallback configured and a 3500 ms TTFT clause — chapter 05 is explicit that 99.9% for an LLM feature *"is only appropriate for a very mature surface with a very disciplined provider posture"*; a single-provider feature with no fallback and no hedge is the opposite of that posture, and the 2000 bad-turn budget per 28d will burn through in a single provider wobble), **6** (no MLPerf plausibility paragraph at all — on an agentic surface where tool-call round-trips can silently dominate total latency, a plausibility check against the model's capability is specifically what would surface "we're 5× slower than the model can actually do, so the bottleneck is our path"), **7** (levers table has `Fallback: n/a` and `Degrade: TBD` and `Hedge: not implemented` — three of the four levers are unarmed; chapter 05 §"Putting the levers together" is explicit that the four levers *"are what fires when the SLO burns,"* so a spec whose table is three-quarters empty gives on-call a page and no instrument; the next-review date is also absent). **Fix:** either drop the SLO to 99% / 99.5% to match the "single-provider, no-hedge, no-fallback" reality the author is actually shipping, or wire the fallback and hedge before raising the target. Add the MLPerf plausibility paragraph. Add the degrade lever (or explicitly document "no degrade capability — if the SLO burns past 2d, we page and manually scale capacity" — chapter 05's point is that the lever is *named*, not that every feature has every lever). Add a next-review date.

- **S6 — tenant Q&A over knowledge base.** Clean. SLI is a boolean over one span; the `NOT (moderation_refusal AND legitimate_refusal)` clause is the chapter-05-recommended exclusion for *"a moderation refusal that is legitimate and should NOT count against the SLO"* (mod-107 substrate carried into the SLO); retry lever is budgeted + jittered + attempt-capped + enum-retryable; hedge fires at t = 1500 ms (consistent with a 2000 ms TTFT clause as the p95 line) to a *different failure domain* (Anthropic direct vs. Bedrock); losing hedges go to the ledger per chapter 04; the degrade pairs the tool-drop with a user-visible "having trouble, retry?" state at severe burn (chapter 05: *"return a shorter answer, disable a tool, skip a step, or surface a 'having trouble, retry?' state to the user"*); burn-rate alerts use the canonical thresholds with the SRE Workbook citation inline; the MLPerf plausibility paragraph gives a concrete reference band and a threshold for incident escalation; owner and quarterly revisit are named.

Clean set: **S1, S4, S6**. (Three of six. S2 is the full template-skeleton fail. S3 stacks retry-storm + always-hedge — two of the chapter's most expensive anti-patterns. S5 over-commits the SLO relative to its armed levers and skips the MLPerf plausibility check on a surface where it is most load-bearing.)

</details>

If your audit misses any item on the reference, the gap is the reflex to work on. The common ones:

- **Reading S2's "99.99% uptime" as an ambitious-but-fine starting point.** Chapter 05 is explicit that 99.9% is the aspirational ceiling for an LLM feature even with a mature provider posture; 99.99% is not a starting point, it is an impossible promise given provider tail variance alone. The fix is not "we will get there" — it is to pick a target the error budget can actually fund.
- **Forgiving S3's "retry on any non-200" as a draft that will tighten later.** The retry-on-4xxs anti-pattern is specifically that every `content_filter` and `prompt_blocked` and schema-invalid 400 gets retried N times and the bill scales linearly with N. On a 50M-request-per-28d feature, this is tens of thousands of dollars per month in guaranteed waste.
- **Reading S3's "hedge on every request, we expect doubling" as a legitimate design choice because it's transparently budgeted.** Chapter 05 is explicit — always-hedging is not a design choice, it is the chapter's named anti-pattern verbatim. Transparent doubling is still doubling, and "hurts the provider's fleet globally" is the invisible second cost.
- **Letting S5's 99.9% stand because "it's an aspirational feature."** The error budget has to be spendable. 2000 bad turns per 28d on a feature that has zero fallback and zero hedge wired is a budget that will be gone in a single bad afternoon. Either the target drops or the levers get built — not both aspirational.
- **Accepting S5's missing MLPerf paragraph because "the spec doesn't have to have one."** On an agentic surface, the plausibility check is specifically what reveals whether the gap between MLPerf-shape numbers and observed TPOT is "normal gateway / retrieval overhead" or "we have a problem in our path." Its absence does not just omit a section — it omits the specific discipline that would surface a path bug before it becomes an incident.
- **Reading S6's `NOT (moderation_refusal AND legitimate_refusal)` as an over-engineered carve-out.** Chapter 05 names this exclusion explicitly as the correct discipline for surfaces where moderation refusals exist and are legitimate — the carve-out is what prevents a working moderation layer from silently burning the SLO's budget.

**Checkpoint:** `audit.md` has six entries covering S1–S6. Each entry either names at least one failure mode with its rubric number and offers the smallest fix, or says "clean" and walks the required-fields checklist that clears it.

## Step 6 — Write the summary

Open `summary.md` and produce a two-part artefact.

**Part 1 — the file × failure-mode matrix.** One row per file, columns for the seven failure modes (1–7). Mark cells with `x` (violates) or blank (clean). A clean row has no `x`s.

```markdown
| File | 1 SLI-prose | 2 target-aspirational | 3 retry-storm | 4 hedge-always | 5 threshold-alert | 6 MLPerf-missing/wrong | 7 no-revisit/no-levers |
|------|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| S1   |   |   |   |   |   |   |   |
| S2   | x | x |   |   | x |   | x |
| S3   |   |   | x | x |   |   |   |
| S4   |   |   |   |   |   |   |   |
| S5   |   | x |   |   |   | x | x |
| S6   |   |   |   |   |   |   |   |
```

(Your matrix should match the reference unless you spotted something extra — it is fine to be stricter; the drill is about not being more permissive.)

**Part 2 — the honest paragraph.** One short paragraph (three to five sentences) answering: *which of the seven failure modes were you most tempted to let slide, and what argument did you have to overrule?* Example shape, in your own words:

> "S3's 'hedge on every request' was the easiest to let slide because the cost uplift was transparently budgeted — ~95%, the author knows it, nobody is being misled. What I had to remind myself is that chapter 05's anti-pattern is not 'hedging you did not plan for'; it is 'hedging at all times.' The budget transparency does not change the shape of the harm — the second request still fires every time, the provider's fleet is still exposed to twice the load from this one feature, and the feature's per-request cost is still doubled regardless of how legibly it was predicted. Transparent doubling is still doubling, and the chapter's rule — hedge only after the primary's p95 — exists specifically to make the hedge pay off on the tail while costing nothing on the common case."

That paragraph is the reflex the drill cements. The failure mode you are tempted to forgive is the one that ships to production.

## Checkpoint (lab-level)

You are done when all of the following hold:

1. `audit.md` has six entries covering S1–S6. Each entry either names at least one failure mode with its rubric number and offers the smallest fix, or says "clean" and walks the required-fields checklist that clears it.
2. The clean file(s) you picked are a subset of the reference set (S1, S4, S6).
3. `summary.md` has the file × failure-mode matrix and the honest paragraph.
4. You did not read the reference section before writing your audit.

If all four hold, you have the reflex chapter 05 asks for: *reading an SLO spec the way a reviewer will — not as "here's what the author committed to," but as "here is the spec, here is the next sustained degradation it promises to catch, and here is the degradation the current levers and alerts will miss."*

## Common failure modes to watch in your own run

- **Reading "99.99%" or "99.9%" as acceptable without a provider-posture argument.** Chapter 05 is explicit — any LLM-feature SLO above 99.5% needs a strong reason; provider tail variance alone will burn a 0.1% budget in a single bad afternoon. The spec has to justify the number.
- **Forgiving a retry on "any non-200" as a rounding error.** Retry on 4xxs is the single costliest retry anti-pattern because every content-filter refusal, every schema-invalid 400, and every rate-limit-exempt 403 becomes an N× spend multiplier. The retryable set is enumerated, not inferred.
- **Accepting "hedge on every request" because the author budgeted it.** Transparent cost doubling is still doubling. The chapter's rule — hedge only after the primary's p95 — is the specific shape that pays off on the tail without costing on the common case.
- **Letting a p95-threshold alert stand next to burn-rate alerts because "both are configured."** The p95-threshold alert is not a complement to burn-rate; it is the anti-pattern that burn-rate replaces. Alerting twice on the same event is noise; alerting on the threshold is specifically the alert-muting feedback loop the chapter names.
- **Missing the MLPerf plausibility paragraph on a tool-heavy or long-context surface.** The paragraph's job is not to set the SLO; it is to surface "we are 5× slower than the model could serve, so the bottleneck is our path" before the on-call has to discover it from an incident.
- **Reading an empty levers table as "will be built later."** Chapter 05 §"Putting the levers together" is explicit — the lever table is what the on-call reads when the alert fires. An unarmed lever is an on-call page with no instrument to answer it.
