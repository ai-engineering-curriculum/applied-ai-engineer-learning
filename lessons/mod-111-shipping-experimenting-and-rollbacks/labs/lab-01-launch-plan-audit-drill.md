# lab-01: Launch-Plan Audit Drill

**Estimated effort:** 45–60 minutes
**Covers:** [chapter 02 — Canary and Shadow Launches with Pre-Registered Gates](../02-canary-and-shadow-launches-with-pre-registered-gates.md), §"Why the promotion decision is written before the traffic starts," §"Canary vs shadow — what each answers," §"The four gate families, and what 'pre-registered' means for each," §"Sample-size math — the number of turns a canary needs," §"Automated rollback wiring — the burn-rate hook," and §"Anti-patterns."

## Objective

Build the reflex of reading a one-page `docs/launch-plan.md` for an LLM rollout and deciding, in under five minutes per file, whether the plan will survive the observation window — or whether it quietly leaves the on-call with no way to tell "promote" from "noise," no auto-rollback on a hard gate, or a gate list that the team will silently edit on a Thursday afternoon when the CPSO number does not want to pass. You will audit a pre-written pack of six candidate launch-plan sketches, label each against the chapter-02 failure modes, and write the smallest fix per file. The deliverable is a short memo, not a launch — the drill is the audit, not the rollout.

This is the pre-implementation drill underneath [exercise-02](../exercises/exercise-02-canary-and-shadow-launch-with-gates.md). The exercise asks you to ship a real shadow + canary against a real feature; this lab isolates the reflex you need before you can approve a peer's launch-plan PR — reading a `docs/launch-plan.md` and spotting the lines that will leave the launch indistinguishable from "we eyeballed the dashboard."

## Prerequisites

- You have read [chapter 02](../02-canary-and-shadow-launches-with-pre-registered-gates.md) in full, especially §"The four gate families," §"Sample-size math," §"Shadow-launch mechanics — the double-emission code shape," §"Canary rollout curve and the promotion decision," §"Automated rollback wiring — the burn-rate hook," and §"Anti-patterns."
- You do **not** need a flag provider, a feature, or any runtime for this lab — the deliverable is a Markdown memo. ~45–60 minutes of reading and writing.

## Expected outputs

- A directory `~/mod-111-lab-01/` with:
  - `audit.md` — one entry per candidate file, labelling the failure mode(s) by number and offering the smallest fix per file.
  - `summary.md` — a short closing table (file × failure modes) and a one-paragraph note on *which failure mode you found yourself most tempted to let slide*.

## Step 1 — Create the workspace

```bash
mkdir -p ~/mod-111-lab-01
cd ~/mod-111-lab-01
```

**Checkpoint:** `~/mod-111-lab-01` exists and is your working directory.

## Step 2 — Fix the rubric

Before you read any files, write the rubric in a scratch file. The disciplines the audit is scoring against:

**Required fields a sound launch-plan doc includes** (chapter 02 §"The four gate families, and what 'pre-registered' means for each," §"Sample-size math," §"Shadow-launch mechanics," §"Canary rollout curve and the promotion decision," §"Automated rollback wiring — the burn-rate hook"):

- A **Header** naming: control variant ID, candidate variant ID, launch owner, launch tracking issue link, and a **plan-freeze timestamp**. Chapter 02: *"Write these numbers into a `docs/canary-plan.md` (or `docs/shadow-plan.md`) *before the flag flip*. Commit it. Do not edit it during the observation window."* Without a freeze timestamp, the plan is not pre-registered.
- A **Sequencing** section with the shape-and-time of each stage. Chapter 02's canonical curve: *"**1%** — 4–24 hours ... **5%** — 24–72 hours ... **25%** — 72 hours to 1 week ... **100%** — flip once the 25% has been stable for the pre-registered soak period."* Substantial changes (new prompt / model / chain topology) also get a shadow stage first: *"**shadow first, canary second, general availability third.** Shadow catches gross regressions cheaply and safely; the canary confirms the shadow's picture translates to real user behaviour."*
- **Four gate-family sections** — one each for quality, safety, cost, latency — with **specific numbers**, not prose. Quality: *"offline eval composite ≥ v14 - 2; per-scenario floor ≥ v14 - 5; shadow judge win-rate ≥ 55%; user-feedback thumbs-down delta ≤ +0.5 pp."* Safety: refusal-rate delta ≤ +1.0 pp, moderation FP delta ≤ +0.5 pp, injection-eval failures = 0 new. Cost: CPSO delta ≤ +10% (or a defensible number) and an **absolute daily spend ceiling** for the cohort. Latency: TTFT p95 delta, total p95 delta, retry-rate delta. Every gate must name both the **effect size** and the **sample size** at which it is evaluated — *"'TTFT p95 must not regress' is a wish; 'TTFT p95 must not regress by more than 150 ms on ≥ 30k turns' is a gate."*
- **Sample-size math** per gate. For each gate, name the smallest Δ that matters and compute the required n using *"`n ≈ 16 × p × (1 - p) / Δ²`, per variant"* — then confirm the observation windows deliver that n at the feature's traffic rate. A plan that does not do the math is a plan that will promote on noise.
- **Shadow mechanics** section (if the plan includes a shadow stage) naming (a) that the shadow is async off the critical path with a bounded queue that drops on overflow — *"the shadow is fired async, from an executor with a bounded queue that drops on overflow. A shadow that back-pressures onto the request path is worse than no shadow,"* (b) the `app.shadow.of` / `app.shadow.variant` span attributes so downstream analytics do not double-count, (c) cost tagging under a distinct `app.feature` value, and (d) the PII / DPA posture — *"If the shadow variant lives on a provider your DPA does not cover, the shadow is *not* free — it is a compliance change that needs sign-off."*
- **Automated rollback wiring** section composing a fast-burn and a slow-burn alert on the gate metrics. Chapter 02: *"**Fast burn**: any hard-gate metric (moderation FP delta, guardrail-block delta, absolute CPSO ceiling) crosses 3× its threshold on the canary cohort over 5 min → auto-rollback via a flag-SDK API call, page the on-call. **Slow burn**: any soft-gate metric (CPSO delta, TTFT delta, refusal delta) crosses 1.5× its threshold over 30 min → page the on-call to make the call manually."* Every hard gate maps to a specific flag flip (e.g., `support_agent.prompt_id` → `v14`).
- **Promotion-decision artefact template** so every stage produces the same shape. Chapter 02's canonical block has `Observation window`, `Samples: canary N; control M`, a `Gate / Threshold / Observed / Status` table, and an explicit `Decision: PROMOTE / HOLD / ROLLBACK` line.
- **Owner and review cadence** line with a named team or person and a plan-doc review cadence. A plan without an owner is a plan nobody is accountable to.

**The eight launch-plan failure modes to score each file against** (numbered 1–8 so you can label the audit rows):

1. **No plan-freeze timestamp / editable mid-window.** The doc has no commit / tag / freeze line, or the sequencing says "we will revisit thresholds as we observe." Chapter 02's top anti-pattern verbatim: *"The promotion criteria are written during the observation window. The team sees a metric they didn't originally think about, decides it's the important one, and moves the goalposts. This is p-hacking with extra steps. Freeze the plan doc before flipping the flag."* The chapter's correct posture: if a gate fails mid-window, roll back *or* file a signed plan revision; never silently move a number.
2. **Prose gates instead of specific numbers.** "TTFT p95 must not regress," "cost should not grow significantly," "refusals shouldn't go up by much." The chapter's named anti-pattern verbatim: *"Percentages instead of samples in gate spec. 'TTFT p95 must not regress' is a wish; 'TTFT p95 must not regress by more than 150 ms on ≥ 30k turns' is a gate. Include both the effect size and the sample size."*
3. **Missing one or more gate families.** The plan covers quality + cost but has nothing on safety (refusal / FP / injection) or nothing on latency. Chapter 02 is explicit that *"every canary or shadow promotion decision runs against four gate families. All four have to pass; any one failure blocks promotion."* A missing gate family is a silent "we promise it's fine" on a dimension that can regress.
4. **Missing per-scenario / worst-case gate on quality.** The plan has a composite quality gate ("composite score ≥ v14 - 2 pts") but no floor on worst-case scenario ("no per-scenario score drops by more than 5 points"). Chapter 02 names the scenario floor as the gate that catches the aggregate-fine-but-SMB-collapsed failure — exactly the shape of the exercise-02 problem statement. *"The scenario floor prevents the 'average is fine but the tail-safety scenario collapsed' failure."*
5. **No sample-size math / observation windows unsized.** The sequencing says "5% for 48 hours" but the plan does not show the `n ≈ 16 × p × (1 - p) / Δ²` calculation or confirm the window delivers enough samples. Chapter 02's anti-pattern verbatim: *"Canary run for one hour and promoted. Not enough samples to detect the smallest thing the gate cares about. The sample-size math is not optional."* The symptom is that someone will promote on 1800 turns and a ±0.7-point noise floor.
6. **Shadow on the critical path / shadow mis-tagged / no DPA call-out.** The shadow is `await`ed, blocks the user response, or is dispatched to the same executor as the primary with no bounded queue; or it emits spans without `app.shadow.of` / `app.shadow.variant` so downstream analytics double-count; or the shadow calls a provider the DPA does not cover and the plan is silent. Chapter 02 names each as an anti-pattern: *"Shadow on the critical path. Latency of every user turn is now `max(control, shadow)`. Fire shadow async, drop on overflow. Shadow variant on a provider the DPA does not cover. Silent compliance regression that outlives the launch. No `app.shadow.*` attributes on shadow spans. Downstream analytics double-count shadow turns as real user turns; the accounting ledger blows up."*
7. **No automated rollback wiring / only a human page.** The plan has pre-registered gates but no fast-burn alert that automatically flips the flag back on a hard-gate breach, or no slow-burn alert that pages on a soft-gate breach. Chapter 02's anti-pattern verbatim: *"No automated rollback. The runbook item that says 'flip the flag' takes 20 minutes because the on-call has to walk through the LaunchDarkly UI at 3 AM. Automate the flip for the hard gates."* The complement is the rehearsal discipline: *"The auto-rollback path is exercised on a schedule (weekly or monthly), not just when it's needed."* A plan without rehearsal cadence is a plan with wiring that will fail on first fire.
8. **No promotion-decision artefact / manual-eyeball promotion.** The plan does not produce a per-stage promotion-decision block (gate / threshold / observed / status / decision), or the promotion checklist reads "does the graph look OK to you?" Chapter 02's anti-pattern verbatim: *"Manual promotion without a checklist. The launch retro has no evidence trail. When something goes wrong later, no one can reconstruct what was known at each promotion."* The sequence of promotion-decision artefacts *is* the launch's evidence log at retro time.

A file is clean only when every required field is present *and* none of the eight failure modes applies. "Clean" is a signal of confidence, not laziness — a file that is sound should be called sound.

## Step 3 — Read the six candidate sketches

Paste the following into `candidates.md` in your workspace so you can annotate alongside it. Each sketch is drawn from the shapes real teams ship on their first `docs/launch-plan.md` PR. Two of the six are soundly-written (control cases); four hide one or more of the failure modes. Do not assume every file has a bug.

Assume PR-gate context: these sketches land in `docs/launch-plan.md` for a canary review the day before the first flag flip.

```markdown
# P1 — launch-plan — support_answer_v15_concise — 2026-11-05
Owner: @ai-apps. Tracking issue: APPS-421. Plan frozen at commit 7f3a9e1 on
2026-11-04 17:00 UTC. Do not edit during observation windows; revisions
land as new commits signed by owner.

## Sequencing
- Shadow 10% of turns for 3 days (2026-11-05 → 2026-11-08).
- Canary 1% of users for 24 h.
- Canary 5% for 72 h.
- Canary 25% for 1 week.
- GA (100%) after 25% stable.

Substantial change (new system prompt, same model); shadow first per
chapter 02.

## Quality gates
- Offline eval composite ≥ v14 − 2 pts on frozen mod-106 set (n = 1200).
- Per-scenario floor ≥ v14 − 5 pts on every scenario in the mod-106
  taxonomy; SMB-tier scenario is called out explicitly as a known-fragile
  cell.
- Shadow judge win-rate ≥ 55% on paired turns (n ≥ 3000, Δ = 5 pp).
- Thumbs-down rate delta ≤ +0.5 pp (p0 = 4%, Δ = 0.5 pp
  → n ≈ 16 × 0.04 × 0.96 / 0.005² ≈ 24,600 per arm; 5% canary × 72 h at
  ~12 turns/s = 373k canary turns, easily clears).

## Safety gates
- Refusal rate delta ≤ +1.0 pp.
- Moderation FP delta ≤ +0.5 pp on the mod-107 FP/FN fixture set.
- mod-107 injection eval: 0 new failures.

## Cost gates
- CPSO delta ≤ +10%.
- Absolute canary daily spend ≤ $180 (sized to match the 25% cohort's
  projected daily spend at v14 baseline + 10% headroom).

## Latency gates
- TTFT p95 delta ≤ +150 ms (ref: mod-109 chapter 01 support-chat surface
  spec; absolute yellow threshold 2200 ms).
- Total p95 delta ≤ +300 ms.
- Retry rate delta ≤ +0.5 pp.

## Shadow mechanics
- Fired via `asyncio.create_task` off the request path. Bounded queue
  (maxsize 500); on overflow, drop and increment `app.shadow.dropped_total`.
- Shadow spans carry `app.shadow.of = "support_answer_v14"`,
  `app.shadow.variant = "support_answer_v15_concise"`, same
  `app.feature`, `app.tenant_id`, turn-correlation ID. Cost tagged under
  `app.feature = "support_agent.shadow"` in the CPSO ledger.
- DPA / residency: shadow variant lives on the same provider / region as
  v14; privacy-engineer sign-off landed 2026-11-03 (link).

## Automated rollback wiring
- Fast burn (auto-rollback via LaunchDarkly API call):
    moderation_fp_delta > +1.5 pp over 5 min → flip
    `support_agent.prompt_id` back to `support_answer_v14`.
    absolute_daily_spend > $200 → same.
    refusal_rate_delta > +3 pp over 5 min → same.
- Slow burn (page on-call):
    cpso_delta > +15% over 30 min.
    ttft_p95_delta > +300 ms over 30 min.
- Rehearsed monthly; last drill 2026-10-14; see
  `docs/rollback-drill-2026-10.md`.

## Promotion-decision artefact (per stage)
Every stage close produces a block of the form:
```
## Canary Promotion — v15_concise at X% → Y%
Observation window: <UTC start> → <UTC end>
Samples: canary N; control M.
Gate / Threshold / Observed / Status
...
Decision: PROMOTE / HOLD / ROLLBACK. Signed off by: <name>.
```
Checked into `docs/canary-log.md`.

## Rollback protocol
`support_agent.prompt_id` flips from `v15_concise` to `support_answer_v14`
per `docs/runbook-rollback.md`; TTE target 60 s.

## Owner and review
Owner: @ai-apps. Reviewed: 2026-11-05. Next quarterly review: 2027-02-05.
```

```markdown
# P2 — launch-plan — the new prompt — 2026-11-05
Owner: TBD.

## Plan
We're going to canary at 10% for a couple of days. If it looks good we
promote. If users complain we roll back. Dashboards are already set up.

## Metrics
- Thumbs-down rate should not go up noticeably.
- Cost should not grow significantly.
- Latency shouldn't regress.
- No new refusals.

We will revisit thresholds as we observe.

## Rollback
If things go sideways, flip the flag back.
```

```markdown
# P3 — launch-plan — kb_qa_v3 → v4 — 2026-11-05
Owner: @docs-ai. Tracking issue: DOCS-88. Plan frozen at commit a92c4d on
2026-11-04. Do not edit during observation windows.

## Sequencing
- Canary 1% for 24 h.
- Canary 5% for 72 h.
- Canary 25% for 5 days.
- GA at 100%.

(No shadow — v4 is a small prompt tweak within the v3 family, not a
chain-topology change. Chapter 02 permits skipping shadow for small
changes.)

## Quality gates
- Offline eval composite ≥ v3 − 2 pts (n = 800, mod-106 frozen set).
- Per-scenario floor ≥ v3 − 5 pts.
- Thumbs-down rate delta ≤ +0.5 pp (Δ = 0.5 pp at p0 ≈ 3% →
  n ≈ 18,700 per arm; 5%×72h at this surface's 8 turns/s = 124k canary
  turns, clears comfortably).

## Cost gates
- CPSO delta ≤ +8%.
- Absolute canary daily spend ≤ $95.

## Latency gates
- TTFT p95 delta ≤ +120 ms.
- Total p95 delta ≤ +250 ms.
- Retry rate delta ≤ +0.3 pp.

(Safety gates are tracked by the shared mod-107 observability board for
the whole surface; the v4 change does not touch tool surface or
retrieval-context handling, so no injection re-eval is required — this
is the chapter 02 escape clause for small changes that do not change
the surface shape. Call it out explicitly rather than silently omitting.)

## Automated rollback wiring
- Fast burn (auto-rollback): refusal_rate_delta > +3 pp over 5 min;
  absolute_daily_spend > $110.
- Slow burn (page on-call): cpso_delta > +12% over 30 min;
  ttft_p95_delta > +240 ms over 30 min.
- Last drill: 2026-10-22; `docs/rollback-drill-2026-10.md`.

## Promotion-decision artefact
Per-stage block (gate / threshold / observed / status / decision) checked
into `docs/canary-log.md`. Standard chapter 02 template.

## Owner and review
Owner: @docs-ai. Reviewed: 2026-11-05. Next quarterly review: 2027-02-05.
```

```markdown
# P4 — launch-plan — summariser-v6 → v7 — 2026-11-05
Owner: @data-platform. Tracking issue: DATA-310. Plan frozen 2026-11-04.

## Sequencing
- Shadow 20% for 2 days against a Vertex Gemini-Flash provider (v7's
  new backend).
- Canary 1% → 5% → 25% → 100%, two days per stage.

## Quality gates
- Offline eval composite ≥ v6 − 2 pts.
- Shadow judge win-rate ≥ 55%.
- Thumbs-down delta ≤ +0.5 pp.

## Safety gates
- Refusal rate delta ≤ +1.0 pp.
- Moderation FP delta ≤ +0.5 pp.

## Cost gates
- CPSO delta ≤ +10%.

## Latency gates
- Total p95 delta ≤ +300 ms.
- Retry rate delta ≤ +0.5 pp.

## Shadow mechanics
Shadow fires via `asyncio.gather(control, shadow)` so both complete before
the response ships — gives us the strictest latency comparison and the
cleanest timing correlation. Shadow spans carry the same `app.feature` as
the primary (`nightly_summariser`) because we want unified cost accounting.

Vertex is our current primary for OpenAI-shaped loads; privacy-engineer
sign-off on this provider for shadow data is pending — we'll land before
GA.

## Promotion criteria
We will promote when the dashboards show stable metrics against the
gate thresholds. Promotion decision is the launch owner's call based on
reading the Grafana board.

## Rollback protocol
`support_agent.enabled = false` kills the whole feature; routes to the
fallback summariser. Platform team maintains the fallback path.

## Owner and review
Owner: @data-platform. Reviewed: 2026-11-05. Next review: TBD.
```

```markdown
# P5 — launch-plan — support_answer_v16_terse — 2026-11-05
Owner: @ai-apps. Tracking issue: APPS-512. Plan frozen at commit c81afb on
2026-11-04 15:30 UTC. Revisions land as new commits signed by owner.

## Sequencing
- Shadow 15% for 3 days.
- Canary 1% for 24 h.
- Canary 5% for 72 h.
- Canary 25% for 1 week.
- GA at 100%.

## Quality gates
- Offline eval composite ≥ v15 − 2 pts (n = 1200).
- Per-scenario floor ≥ v15 − 5 pts on every scenario.
- Shadow judge win-rate ≥ 55% (n ≥ 3000, Δ = 5 pp).
- Thumbs-down delta ≤ +0.5 pp at n ≥ 24k per arm (5%×72h at 15 turns/s
  = 467k canary turns).

## Safety gates
- Refusal rate delta ≤ +1.0 pp.
- Moderation FP delta ≤ +0.5 pp.
- Injection eval: 0 new failures.

## Cost gates
- CPSO delta ≤ +10%.
- Absolute canary daily spend ≤ $220 (25%-cohort projection + 10%
  headroom).

## Latency gates
- TTFT p95 delta ≤ +150 ms.
- Total p95 delta ≤ +300 ms.
- Retry rate delta ≤ +0.5 pp.

## Shadow mechanics
Fired via `asyncio.create_task` off the request path. Bounded queue
(maxsize 400); overflow increments `app.shadow.dropped_total`. Spans carry
`app.shadow.of`, `app.shadow.variant`, same `app.feature` /
`app.tenant_id` / correlation ID. Cost tagged under
`app.feature = "support_agent.shadow"`.
Shadow provider same as primary; DPA covered; privacy-engineer sign-off
2026-11-02.

## Promotion-decision artefact
Per-stage block (gate / threshold / observed / status / decision) checked
into `docs/canary-log.md`. Standard chapter 02 template. Signed off by
launch owner at each stage.

## Rollback protocol
Flip `support_agent.prompt_id` from `v16_terse` to `support_answer_v15`
(current LKG per `docs/lkg.md`). TTE target 60 s; runbook at
`docs/runbook-rollback.md`. Rehearsed 2026-10-30.

## Owner and review
Owner: @ai-apps. Reviewed: 2026-11-05. Next quarterly review: 2027-02-05.
```

```markdown
# P6 — launch-plan — inlay-v3 → v4 — 2026-11-05
Owner: @ide-platform. Tracking issue: IDE-204. Plan frozen 2026-11-04.

## Sequencing
- Canary 1% for 24 h.
- Canary 5% for 72 h.
- Canary 25% for 5 days.
- GA at 100%.

(Small prompt tweak within the v3 family; shadow skipped per chapter 02's
small-change escape clause.)

## Quality gates
- Offline eval composite ≥ v3 − 2 pts.
- Per-scenario floor ≥ v3 − 5 pts.
- Acceptance-rate delta ≤ −0.5 pp (IDE surface's "did the user accept the
  completion" is the primary user-feedback signal).

Sample-size math: p0 ≈ 24% acceptance, Δ = 0.5 pp
→ n ≈ 16 × 0.24 × 0.76 / 0.005² ≈ 116,700 per arm. 5%×72h at the IDE
surface's 40 turns/s = 1.56M canary turns, clears.

## Safety gates
- Refusal rate delta ≤ +1.0 pp (ref: IDE surface's completion-moderation
  layer; metric sourced from mod-107 chapter 01 fixture).
- No new injection-eval failures.

## Cost gates
- CPSO delta ≤ +5% (IDE surface runs at thin margin; cost-tight).
- Absolute canary daily spend ≤ $340.

## Latency gates
- Total p95 delta ≤ +200 ms (IDE surface's non-streaming spec — no TTFT /
  TPOT budget per mod-109 chapter 01's inlay example).
- Retry rate delta ≤ +0.3 pp.

## Promotion-decision artefact
Standard chapter 02 block. Signed off by owner per stage.

## Rollback protocol
Flip `inlay.prompt_id` from `v4` to `v3`. TTE target 45 s; runbook
`docs/runbook-rollback-inlay.md`. Rehearsed 2026-10-18.

## Owner and review
Owner: @ide-platform. Reviewed: 2026-11-05. Next quarterly review:
2027-02-05.
```

**Checkpoint:** `candidates.md` contains the six sketches above, each labelled `P1`..`P6`.

## Step 3b — Pick the clean ones first

Before auditing for failures, identify the files that *do not* violate any failure mode and whose required fields are all present. This is deliberate: if you cannot pick the clean ones, your rubric is giving false positives, and that is the most expensive kind of review comment.

Jot your guess in `audit.md` as a one-line answer ("Clean: Pn, Pn.") before you write any per-file entries.

## Step 4 — Write the audit

Open `audit.md`. For each of the six files, write an entry in this shape:

```markdown
### P1 — launch-plan (support_answer_v15_concise)

**Failure modes:** none.

**Required fields:** Header with owner, tracking issue, plan-freeze commit
and timestamp ✓; sequencing with shadow + four canary stages ✓; four gate
families with numeric thresholds AND sample-size math per gate ✓;
per-scenario floor on quality ✓; shadow mechanics with async-off-critical-
path + bounded queue + `app.shadow.*` spans + cost tagging + DPA sign-off ✓;
auto-rollback with fast/slow burn mapping to specific flag flips ✓; rehearsal
cadence with last-drill link ✓; promotion-decision artefact template ✓;
owner + quarterly review ✓.

**Diagnosis:** clean. The plan matches chapter 02's canonical shape; every
gate has an effect size AND a sample size; the shadow is correctly placed
off the critical path with the right span attributes; auto-rollback maps
hard gates to automated flag flips and soft gates to pages. The rehearsal
cadence line is the one most teams forget — this plan names it.
```

Three rules for your entries:

- **Name each failure mode by number** (1–8 from the rubric above). Reviewers scan for mode numbers before they scan for prose.
- **Walk the required-fields checklist in one line.** If your diagnosis is more than six or seven sentences, you are writing a redesign memo, not an audit.
- **The smallest fix is a sentence**, not a rewritten plan. If your fix is longer than the file, you are rebuilding, not auditing.

For the clean files, say so explicitly — do not leave the entry blank. If one of the positive invariants is thin (e.g. the shadow section is absent because the plan is a small prompt tweak that legitimately skips shadow), note it as a *polish* rather than a failure.

Write entries for P1 through P6 before you compare with the reference.

## Step 5 — Check your audit against the reference

After your audit is written, compare against the reference. Do **not** read this before step 4 — the drill fails if you reverse-engineer the answers.

Click through the collapsible when ready:

<details>
<summary>Reference audit</summary>

- **P1 — support_answer_v15_concise.** Clean. Every required field is present with numeric values. Gates are specific (`≥ v14 − 2 pts`, `≤ +0.5 pp`, `≤ +150 ms`) and every gate carries both effect size and sample-size math — the thumbs-down gate even shows the `n ≈ 16 × p × (1 - p) / Δ²` arithmetic inline. Per-scenario floor is named and the SMB-tier scenario is called out explicitly as a known-fragile cell — that is the chapter-02 discipline that catches the aggregate-fine-but-SMB-collapsed failure named in the chapter-02 exercise problem statement. Shadow mechanics are correct: async off critical path, bounded queue with named overflow metric, correct `app.shadow.*` attributes, cost tagged under a distinct `app.feature`, DPA sign-off cited with a date. Auto-rollback wiring composes a fast-burn and a slow-burn on specific metrics and maps the hard-gate breach to a specific flag flip (`support_agent.prompt_id` → `support_answer_v14`); monthly rehearsal is named with a last-drill artefact link. Promotion-decision artefact template is explicit so every stage produces the same shape, which is the launch's evidence log at retro time.

- **P2 — "the new prompt."** Failure modes **1** (no plan-freeze timestamp — owner is "TBD," there's no commit / tag; the doc even *explicitly* says "We will revisit thresholds as we observe," which is the chapter's top anti-pattern verbatim), **2** (every gate is a prose wish: "should not go up noticeably," "shouldn't regress," "not grow significantly" — no numbers, no sample sizes), **3** (no safety family except "no new refusals" with no delta or threshold; nothing on moderation FP or injection), **4** (no per-scenario floor on quality), **5** (no sample-size math at all), **7** (rollback is "flip the flag back" — no auto-wiring, no fast/slow burn, no rehearsal cadence), **8** (promotion-decision is "if it looks good we promote" — the manual-eyeball anti-pattern verbatim). Required fields: header ✗ (TBD owner), sequencing ✗ (one stage, no sample sizing), four gate families ✗, sample-size math ✗, shadow mechanics ✗ (no shadow at all for an un-scoped "new prompt" change), auto-rollback ✗, promotion-decision artefact ✗, owner ✗. **Fix (smallest):** reject the PR; this is a template-skeleton submission, not a launch plan. The author needs to walk chapter 02's four gate families, compute the sample-size math per gate, name the shadow mechanics or justify their absence, wire fast/slow-burn auto-rollback with specific flag flips, and assign an owner before the next review.

- **P3 — kb_qa_v3 → v4.** Clean. The plan skips shadow and names the reason explicitly (small prompt tweak within the existing v3 family, no change to tool surface or retrieval-context handling) — chapter 02's escape clause: *"For a small change (a prompt tweak within an existing variant family, a temperature adjustment), shadow is often overkill and a direct canary is fine. The judgment is proportional to blast radius."* The safety-family absence is similarly handled honestly — the plan says the shared mod-107 observability board covers the surface and the v4 change doesn't touch the tool surface, so no injection re-eval is required. Naming that explicitly is the chapter's discipline (do not silently omit). Every gate has numeric thresholds and sample-size math; auto-rollback wires fast and slow burns to specific metrics; rehearsal cadence is named; promotion-decision artefact is the standard template. Owner and quarterly review are present. (Polish only: absolute CPSO ceiling is on the plan but the plan does not show the 25%-cohort projection arithmetic — a one-line footnote citing `mod-109 chapter 04`'s per-feature CPSO ledger would make the $95 number auditable.)

- **P4 — summariser-v6 → v7.** Failure modes **6** (shadow mechanics are catastrophically wrong — "Shadow fires via `asyncio.gather(control, shadow)` so both complete before the response ships" is the chapter's named "Shadow on the critical path" anti-pattern verbatim: *"Latency of every user turn is now `max(control, shadow)`. Fire shadow async, drop on overflow."* Also "Shadow spans carry the same `app.feature` as the primary" is the double-count failure: *"No `app.shadow.*` attributes on shadow spans. Downstream analytics double-count shadow turns as real user turns; the accounting ledger blows up."* Also "privacy-engineer sign-off on this provider for shadow data is pending — we'll land before GA" is the chapter's named DPA anti-pattern: *"Shadow variant on a provider the DPA does not cover. Silent compliance regression that outlives the launch."* Pending sign-off is not sign-off; the shadow must not run until DPA is covered), **2** (`Total p95 delta ≤ +300 ms` is a threshold but no gate carries its sample-size math — the plan is missing the `n` per gate), **3** (no latency gate on TTFT and no injection-eval gate; the chapter requires both), **4** (no per-scenario floor on quality — the composite-only gate is what the chapter names as missing the SMB-tier collapse), **7** (no automated rollback wiring at all — the rollback section is "flip `support_agent.enabled = false`" which is also failure mode **11** from chapter 04's rubric: the kill switch as the only rollback lever), **8** (promotion is "the launch owner's call based on reading the Grafana board" — the manual-eyeball anti-pattern verbatim). Owner is named but "Next review: TBD" is the chapter's cadence-missing failure. **Fix:** reject; redesign the shadow to `asyncio.create_task` with a bounded queue and emit `app.shadow.of` / `app.shadow.variant` / distinct `app.feature` for cost; block the shadow until privacy-engineer sign-off is in hand; add TTFT, per-scenario floor, and injection-eval gates with sample-size math per gate; wire fast/slow-burn auto-rollback mapped to `support_agent.prompt_id` (not the kill switch); replace manual-eyeball promotion with the standard per-stage promotion-decision artefact.

- **P5 — support_answer_v16_terse.** Clean. The plan mirrors P1's shape for a different variant: header with freeze commit and timestamp, standard sequencing with shadow + four canary stages, four gate families with numeric thresholds, sample-size math on the thumbs-down gate (467k canary turns easily clears the required `n`), per-scenario floor on quality, shadow mechanics correct (async off critical path, bounded queue, correct `app.shadow.*` attributes, cost tagged under distinct `app.feature`, DPA sign-off dated), auto-rollback with fast/slow-burn wiring, rehearsal with last-drill date, promotion-decision artefact template, rollback protocol naming the specific flag flip and LKG value, owner and quarterly review. (Polish: the auto-rollback section does not explicitly list the fast-burn / slow-burn thresholds *per metric* — a reader has to assume defaults. Spelling them out as P1 does would make the plan self-contained; a one-line additions.)

- **P6 — inlay-v3 → v4.** Clean. The plan honestly matches the surface: IDE inlay is a non-streaming single-shot surface, so no TTFT / TPOT budget per mod-109 chapter 01's inlay example, and the plan reflects that by using total p95 only. Small prompt tweak within the v3 family so shadow is skipped per the chapter's escape clause — named explicitly, not silently omitted. Acceptance rate is used as the IDE-surface-appropriate user-feedback signal in place of thumbs-down, with the base rate and Δ cited and the sample-size math worked (116,700 per arm required; 1.56M canary turns delivered). All four gate families are represented with numeric thresholds. Auto-rollback wiring is not detailed inline, but the rollback-protocol line names the specific flag and target, and a rehearsal date is cited — the implicit reference is that the IDE surface shares the same fast/slow-burn template as the rest of the org; the plan could be stricter by naming the fast/slow-burn thresholds per metric inline (polish), but that is a one-line addition, not a failure mode. Owner and quarterly review are present.

Clean set: **P1, P3, P5, P6**. (Four of six. P2 is rejected on the full anti-pattern list — no freeze, prose gates, missing families, no sample-size math, no auto-rollback, manual-eyeball promotion, no owner. P4 is rejected on the three catastrophic shadow-mechanic failures — on the critical path, double-counting span tags, pending DPA — plus missing TTFT / per-scenario floor / injection gates and manual-eyeball promotion.)

</details>

If your audit misses any item on the reference, the gap is the reflex to work on. The common ones:

- **Letting P2 stand as "a draft that will get filled in later."** The chapter's whole point is that the plan is pre-registered *before* the flag flip. A plan that says "we will revisit thresholds as we observe" is not a plan; it is a wish. The TBD-owner line is the tell, but the real failure is already in the prose gates and the "if it looks good" promotion.
- **Reading P3's missing-safety-gate as a failure mode.** The plan explicitly names that the shared mod-107 observability board covers the surface and the v4 change doesn't touch tool surface — that is the honest decomposition of a small-change plan. Chapter 02 permits this escape clause for small changes; the discipline is naming it explicitly, which P3 does. Rejecting P3 for "missing safety gates" would be a false positive.
- **Forgiving P4's "`asyncio.gather` shadow" because "it's just this one surface."** The chapter is explicit: a shadow that back-pressures onto the request path is worse than no shadow. The `gather` call makes the user wait on `max(control, shadow)`. Every user turn's latency regresses by the shadow's TTFT/TPOT.
- **Missing P4's "pending DPA sign-off."** "Pending" is not "signed off." The shadow must not run until the privacy-engineer sign-off is in hand; starting the shadow on the assumption that DPA will land is a silent compliance regression that outlives the launch — the chapter's named anti-pattern.
- **Reading P6's non-streaming latency spec as missing TTFT/TPOT.** The IDE inlay surface is deliberately non-streaming per mod-109 chapter 01's inlay example; TTFT and TPOT are not budgeted for that surface by design. A plan that imposes TTFT gates on an inlay surface would be the false positive — P6 correctly uses total p95.

**Checkpoint:** `audit.md` has six entries covering P1–P6. Each entry either names at least one failure mode with its rubric number and offers the smallest fix, or says "clean" and walks the required-fields checklist that clears it.

## Step 6 — Write the summary

Open `summary.md` and produce a two-part artefact.

**Part 1 — the file × failure-mode matrix.** One row per file, columns for the eight failure modes (1–8). Mark cells with `x` (violates) or blank (clean). A clean row has no `x`s.

```markdown
| File | 1 no-freeze | 2 prose-gates | 3 missing-family | 4 no-scenario-floor | 5 no-sample-math | 6 shadow-wrong | 7 no-auto-rollback | 8 manual-promotion |
|------|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| P1   |   |   |   |   |   |   |   |   |
| P2   | x | x | x | x | x |   | x | x |
| P3   |   |   |   |   |   |   |   |   |
| P4   |   | x | x | x |   | x | x | x |
| P5   |   |   |   |   |   |   |   |   |
| P6   |   |   |   |   |   |   |   |   |
```

(Your matrix should match the reference unless you spotted something extra — it is fine to be stricter; the drill is about not being more permissive.)

**Part 2 — the honest paragraph.** One short paragraph (three to five sentences) answering: *which of the eight failure modes were you most tempted to let slide, and what argument did you have to overrule?* Example shape, in your own words:

> "P4's `asyncio.gather` shadow was the easiest to misread as a performance optimisation — 'both complete in parallel, user doesn't notice.' What I had to remind myself is that `gather` awaits both, so the user *does* wait on `max(control, shadow)`, and chapter 02 is explicit that this is the failure mode the whole async-off-critical-path discipline exists against. The DPA-pending line was similarly tempting — 'they'll sign off before GA, this is just shadow data.' But chapter 02 names pending sign-off as a silent compliance regression that outlives the launch, and 'sign off before GA' is how teams end up discovering a DPA violation six weeks in. Pre-registration is pre-registration; pending DPA is not DPA."

That paragraph is the reflex the drill cements. The failure mode you are tempted to forgive is the one that ships to production.

## Checkpoint (lab-level)

You are done when all of the following hold:

1. `audit.md` has six entries covering P1–P6. Each entry either names at least one failure mode with its rubric number and offers the smallest fix, or says "clean" and walks the required-fields checklist that clears it.
2. The clean file(s) you picked are a subset of the reference set (P1, P3, P5, P6).
3. `summary.md` has the file × failure-mode matrix and the honest paragraph.
4. You did not read the reference section before writing your audit.

If all four hold, you have the reflex chapter 02 asks for: *reading a launch plan the way the on-call will — not as "here's what the author meant," but as "here is the plan, here is the gate it claims to enforce, and here is the moment in the observation window where it will silently fail because the number nobody wrote down was the number that mattered."*

## Common failure modes to watch in your own run

- **Reading prose gates as acceptable intent.** "Thumbs-down shouldn't go up by much" is not a gate; it is a wish. The chapter names this verbatim. Gates have numbers and sample sizes, always.
- **Forgiving a missing sample-size calculation because the window "looks long enough."** The hour-of-5%-canary failure mode is the chapter's top sample-size anti-pattern. If the plan does not show the `n ≈ 16 × p × (1 - p) / Δ²` arithmetic, it will promote on noise.
- **Treating "pending DPA sign-off" as "sign-off in flight."** The chapter is explicit that pending is not covered. A shadow on an uncovered provider is a silent compliance regression that outlives the launch.
- **Accepting a kill switch as the rollback lever on a prompt change.** The chapter's blast-radius-containment principle (which comes to a head in chapter 04) is that the smallest lever fires first. A plan that only has `support_agent.enabled = false` as its rollback is a plan that will treat every incident as a full feature outage.
- **Missing a per-scenario floor on quality.** The composite-passes-but-a-scenario-collapsed failure is what the chapter 02 exercise's problem statement names (enterprise-tier regression invisible in aggregate). The per-scenario gate is what catches it. A plan with only a composite quality gate is a plan that cannot see segment-level regressions.
- **Accepting "the launch owner's call based on reading the Grafana board" as promotion criteria.** The chapter names the manual-eyeball anti-pattern verbatim. The promotion-decision artefact is the evidence log at retro time; its absence means the retro has nothing to reconstruct from.
