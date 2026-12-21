# lab-03: Fine-Tune Diagnosis Audit Drill

**Estimated effort:** 45–60 minutes
**Covers:** [chapter 05 — Hosted Fine-Tuning as an Applied Lever](../05-hosted-fine-tuning-as-an-applied-lever.md), §"Four use cases hosted fine-tuning is *good* at," §"Four use cases hosted fine-tuning is *bad* at," §"The applied surface — what the four hosted providers actually offer," §"The 500-example floor and why it matters," §"The evaluation regime — same as any other model change," §"Cost model — the two-line arithmetic," §"The `fine-tuning-engineer` boundary — what applied does NOT own," and §"Anti-patterns."

## Objective

Build the reflex of reading a one-page `docs/tune-diagnosis.md` for a proposed fine-tuning job and deciding, in under five minutes per file, whether the training run is going to earn its budget — or whether the proposal mistakes a knowledge problem for a shape problem, skips the 500-example floor on dataset discipline, caps the fine-tune at the base model's quality by accepting raw outputs as labels, plans to upload unscrubbed user data, or omits the two-line cost arithmetic that decides whether shipping is worth the amortised training cost in the first place. You will audit a pre-written pack of six candidate diagnosis sketches, label each against the chapter-05 failure modes, and write the smallest fix per file.

This is the pre-implementation drill underneath [exercise-05](../exercises/exercise-05-hosted-fine-tuning-as-an-applied-lever.md). The exercise asks you to run one hosted fine-tune end to end; this lab isolates the reflex you need *before* you spend the training budget — reading a `docs/tune-diagnosis.md` the way a tech lead signing off on the training run will.

## Prerequisites

- You have read [chapter 05](../05-hosted-fine-tuning-as-an-applied-lever.md) in full, especially §"Four use cases hosted fine-tuning is *good* at," §"Four use cases hosted fine-tuning is *bad* at," §"The 500-example floor and why it matters," §"The evaluation regime — same as any other model change," §"Cost model — the two-line arithmetic," §"The `fine-tuning-engineer` boundary," and §"Anti-patterns."
- You do **not** need provider access, a dataset, or any runtime for this lab — the deliverable is a Markdown memo. ~45–60 minutes of reading and writing.

## Expected outputs

- A directory `~/mod-111-lab-03/` with:
  - `audit.md` — one entry per candidate file, labelling the failure mode(s) by number and offering the smallest fix per file.
  - `summary.md` — a short closing table (file × failure modes) and a one-paragraph note on *which failure mode you found yourself most tempted to let slide*.

## Step 1 — Create the workspace

```bash
mkdir -p ~/mod-111-lab-03
cd ~/mod-111-lab-03
```

**Checkpoint:** `~/mod-111-lab-03` exists and is your working directory.

## Step 2 — Fix the rubric

Before you read any files, write the rubric in a scratch file. The disciplines the audit is scoring against:

**Required fields a sound diagnosis doc includes** (chapter 05 §"Four use cases hosted fine-tuning is *good* at," §"The 500-example floor," §"The evaluation regime," §"Cost model — the two-line arithmetic," §"The `fine-tuning-engineer` boundary"):

- An **observed-failure** paragraph citing specific metrics: failure rate, latency/cost delta on affected turns, scenario coverage. Chapter 05's exercise-05 problem-statement shape: *"The current model produces summaries that are usually good, but 4% of the time it outputs the summary in markdown instead of the schema-required JSON, and the JSON-repair fallback adds ~250 ms of latency to those turns plus a 20% extra cost on the affected turns."* Metrics first, framing second.
- A **what-has-already-been-tried** paragraph citing specific prompt-engineering iterations, RAG changes, model-tier upgrades, or tool-use additions, with the observed effect of each. Chapter 05's position is that fine-tuning is *not* the first lever: *"a good prompt, a well-chosen model, and a well-designed retrieval story fix most problems more cheaply and with faster iteration. But when those levers are exhausted and the remaining gap is a *shape* problem (style, format, small distillation, narrow-domain specialisation), a hosted fine-tuning API can be the right applied answer."* A diagnosis that skips this paragraph is a diagnosis that may be solving the wrong problem.
- A **shape-vs-knowledge classification**. The doc must argue that the problem is one of the four shapes fine-tuning is *good* at (style / voice / tone, structured-output reliability, small-model distillation, narrow-domain specialisation with stable vocabulary) *and* argue against the four shapes it is *bad* at (adding new factual knowledge, fixing hallucination, chasing a moving-target frontier model, "we don't have 200+ good examples"). Chapter 05's one-line rule: *"fine-tune to change behaviour on tasks you already have; don't fine-tune to make the model smarter."*
- A **success criterion** with a specific number: e.g., "JSON-failure rate ≤ 0.5% on the frozen eval set, at ≤ 1.2× the base model's per-token cost." The success criterion is what the shadow and canary gates will key off of; without a number here, the eval stage cannot make a decision.
- An **abort criterion** with a specific number: e.g., "If offline eval shows a JSON-failure rate above 1%, or if a scenario floor drops by more than 3 points, abort." Chapter 05: *"The abort criterion is frozen alongside the success criterion."*
- A **dataset plan** paragraph naming (a) the source — real user traffic via the mod-110 feedback-triage pipeline, not synthetic data, (b) the 500-example floor and the plan for reaching it (or justifying 1000–5000 if the shape warrants it), (c) human expert relabelling of outputs (not accepting model outputs as labels uncritically), (d) scenario balance against the mod-106 taxonomy, and (e) the eval-set-leakage check (exact match, near-duplicate via Jaccard > 0.7 or similar, shared case ID). Chapter 05: *"The 500-example floor is not a limit imposed by the provider; it's an empirical floor for producing a fine-tune that beats prompt-engineering."*
- A **PII-scrub posture** line. Chapter 05: *"Uploading unscrubbed user data to the fine-tuning provider. DPA violation, GDPR exposure, and a data-residency incident all at once. Scrub before you upload; even the training data."* The scrub plan must reference mod-107 chapter 03's scrubbing pipeline and name what categories are being stripped.
- A **base-model choice** line naming the smaller tier (`gpt-4o-mini`, `gpt-4.1-mini`, Llama / Titan on Bedrock, `gemini-2.5-flash` on Vertex) and justifying — chapter 05: *"Applied fine-tuning wins are shape wins on smaller models; frontier fine-tunes are gated and often not a self-service surface. The smaller tier also makes distillation a viable secondary win."* The chapter also calls out the moving-target risk on frontier fine-tunes: *"For rapidly-improving frontier models, this trap is real; a fine-tune costs multiple weeks of applied engineer time per generation."*
- A **cost model** section with the two-line arithmetic: `cost_base` per outcome vs `cost_ft + amortised_training` per outcome. Chapter 05: *"Do the arithmetic *before* the fine-tune, not after."* The amortised-training line must name the assumed lifetime in outcomes. *"A fine-tune that improves quality but doubles CPSO is often not worth shipping; a fine-tune that trades 3 points of quality for a 5× cost reduction usually is."*
- An **evaluation-regime** line stating that the fine-tune will run through the full offline-eval → shadow → canary → GA → monitored-rollback regime, with the mod-106 frozen eval set as the gate. Chapter 05's rule: *"A fine-tuned model is a new variant. It goes through the exact same rollout regime as a new prompt or a new base model."*
- An **owner and on-going-ownership** line naming the specific person / team, the monthly re-eval cadence, and the re-fine-tune trigger on quality drift. Chapter 05's anti-pattern verbatim: *"A fine-tune 'owned' by no one. Nobody re-evaluates monthly, nobody re-fine-tunes when it drifts, nobody catches the deprecation of the base model."*
- A **peer-role boundary** note naming the specific future scenarios that would route to `fine-tuning-engineer`: DPO / RLHF, PEFT / LoRA selection, catastrophic-forgetting audits, open-weights fine-tuning on private infra, alignment re-tuning. Chapter 05: *"you ship a well-scoped hosted fine-tune where the applied-scale problem is a shape problem, and you route the complexity to the peer role when the problem crosses the shape / method boundary."*

**The eight diagnosis failure modes to score each file against** (numbered 1–8 so you can label the audit rows):

1. **Knowledge / hallucination problem misdiagnosed as a shape problem.** The observed failure is the model confidently stating wrong facts, or the model not knowing a fact it needs (customer account number, product name it has never seen, current pricing). Chapter 05's two named anti-patterns verbatim: *"Fine-tuning to add knowledge. Facts live in retrieval. Fine-tuning bakes stale facts into weights and gets them wrong on adjacent queries. Use RAG. Fine-tuning to fix hallucination. The model learns to sound more confident, not to know more. Use retrieval, tool-use, and an explicit 'say I don't know' prompt."* The rule: *"fine-tune to change behaviour on tasks you already have; don't fine-tune to make the model smarter."*
2. **Below the 500-example floor / no dataset plan / no scenario balance.** The diagnosis proposes training on fewer than 500 examples, or has no plan for how to reach that floor, or does not mention the mod-106 scenario taxonomy as the sampling target. Chapter 05's anti-pattern verbatim: *"Anything you don't have 200+ good examples of. SFT-with-100-examples produces a model that has been mildly nudged in the direction of your examples and unpredictably degraded on adjacent behaviours. The floor for a defensible fine-tune is usually 500 high-quality examples, and the floor for something that beats prompt-engineering in a controlled comparison is more often 1000–5000."* And: *"If 90% of your training examples are the 'happy path' scenario, the fine-tune will get worse at the 10% of edge cases. Sample intentionally across scenarios."*
3. **Accepting raw model outputs as labels / no human relabelling.** The dataset plan says "we'll use the model's current outputs as the targets" or "thumbs-up turns are labels." Chapter 05's rule: *"Have a human expert relabel the outputs, not just accept the model's outputs as targets. If the base model is imperfect and you fine-tune on its outputs, you cap the fine-tuned model's quality at the base model's — you cannot exceed the labels. For distillation this is fine (the goal is to match the top model at lower cost); for quality improvement it is not."* Anti-pattern verbatim: *"Fine-tuning on your model's own outputs at scale. Quality caps at the base model's; distillation dynamics accumulate errors."*
4. **No eval-set leakage check / training set overlaps eval.** The diagnosis does not name the leakage-detection step (exact match, near-duplicate, shared case ID), or explicitly says "we'll use the eval set turns as training examples." Chapter 05: *"Every training example must be checked against the eval set (exact match, near-duplicate, and same-source scan). Leakage inflates eval scores by 5–15 points and produces a fine-tune that looks great in eval and regresses in production."*
5. **No PII scrubbing on training data / raw user data planned for upload.** The diagnosis says "we'll upload the raw user turns" or is silent on scrubbing. Chapter 05's anti-pattern verbatim: *"Uploading unscrubbed user data to the fine-tuning provider. DPA violation, GDPR exposure, and a data-residency incident all at once. Scrub before you upload; even the training data."* The chapter is explicit that the DPA with the fine-tuning provider may *not* permit uploading PII — scrubbing applies to training data as well as inference traffic.
6. **Frontier-model fine-tune / moving-target base / no base-model choice justification.** The diagnosis proposes fine-tuning the top-tier model (`gpt-4o`, `claude-sonnet-4`, `gemini-2.5-pro`) or does not name which base model is being fine-tuned. Chapter 05's anti-pattern verbatim: *"Fine-tuning on frontier models that ship a new snapshot monthly. Your fine-tune is obsolete before you finish the canary. Fine-tune on the tier below the frontier — the models that get rev'd less often, at lower cost."* And: *"Chasing a moving target model. You fine-tune `gpt-4o-2024-08-06`. Six weeks later, OpenAI ships `gpt-4o-2024-11-20` with a step-change in default quality. Your fine-tuned checkpoint is now underperforming the base model."*
7. **No cost model / cost model missing amortised training / no success-vs-abort criterion number.** The diagnosis has no two-line cost comparison, or has one but does not include `amortised_training = training_cost_usd / expected_lifetime_outcomes`, or the success / abort criteria are prose instead of numbers. Chapter 05's anti-pattern verbatim: *"No amortised-training-cost line in the cost model. The fine-tune looked cheap because training cost was ignored. Amortise over expected lifetime — training will need to be re-run when the base model updates or your data drifts."* The success / abort criterion rule: *"What does success look like? A specific number..."* and *"What is the abort criterion? ... If offline eval shows a JSON-failure rate above 1%, or if a scenario floor drops by more than 3 points, abort."*
8. **Skipping the canary / no ongoing ownership / no peer-role boundary.** The diagnosis says "if the eval passes, flip to 100%" (skipping shadow and canary), or has no owner or monthly re-eval cadence, or does not name `fine-tuning-engineer` escalation triggers for the method-boundary problems (DPO / RLHF, PEFT / LoRA, open-weights, alignment, catastrophic-forgetting audits). Chapter 05's anti-patterns verbatim: *"Fine-tuning without a canary. 'It's rigorously trained, it should be fine.' No. It runs through the same four-gate canary as every other variant."* And: *"A fine-tune 'owned' by no one. Nobody re-evaluates monthly, nobody re-fine-tunes when it drifts."* And: *"Every fine-tune has an owner, a monthly re-eval, a re-fine-tune trigger on drift, and a base-model-deprecation watch."*

A file is clean only when every required field is present *and* none of the eight failure modes applies. "Clean" is a signal of confidence, not laziness — a file that is sound should be called sound.

## Step 3 — Read the six candidate sketches

Paste the following into `candidates.md` in your workspace so you can annotate alongside it. Each sketch is drawn from the shapes real teams ship on their first `docs/tune-diagnosis.md` PR. Two of the six are soundly-written (control cases); four hide one or more of the failure modes.

Assume PR-gate context: these sketches land in `docs/tune-diagnosis.md` for a sign-off review *before* training budget is allocated.

```markdown
# D1 — tune-diagnosis — summariser JSON-reliability — 2026-11-05
Owner: @ai-apps. Tracking issue: APPS-621. Frozen 2026-11-04.

## Observed failure
`support_ticket_summariser` (base model: `gpt-4o-mini-2024-07-18`)
produces summaries that violate the schema-required JSON 4.1% of the
time (p95 over the last 30 days; source: mod-110 trace query
`span.gen_ai.response.finish_reasons = "stop" AND
app.tool.status = "schema_violation"`). On affected turns, the
JSON-repair fallback adds p95 ≈ 240 ms of latency and 18% extra cost per
outcome (output-token re-roll + repair-pass tokens).

## Already tried
- Prompt v8 (2026-09-14): added "Respond ONLY with valid JSON." —
  failure rate 6.2% → 5.1%.
- Prompt v9 (2026-09-28): added two few-shot examples. — 5.1% → 4.6%.
- Prompt v10 (2026-10-15): tightened schema description and added a
  "no markdown" directive. — 4.6% → 4.1%. Returns flat from here.
- Model tier upgrade considered: `gpt-4o` baseline runs at 1.2%
  failure but costs 7.4× per outcome (CPSO ledger from mod-109 ex-04).
  Not acceptable at feature's cost spec.

## Shape-vs-knowledge classification
This is a **structured-output reliability** shape problem (one of the
four shapes chapter 05 names fine-tuning is good at). The model knows
how to summarise; it is failing on the output-shape dimension. It is
NOT a knowledge problem (no new facts needed), NOT a hallucination
problem (summaries are factually grounded in the ticket input — the
failure is formatting, not content), NOT a moving-target problem
(`gpt-4o-mini-2024-07-18` has been stable for four months and OpenAI's
public deprecation calendar gives ≥ 6 months of runway).

## Success criterion
JSON-failure rate ≤ 0.5% on the mod-106 frozen eval set (n = 1200), at
≤ 1.2× the base-model per-outcome cost.

## Abort criterion
If offline eval shows JSON-failure rate > 1.0% on the frozen set, OR
any scenario floor regresses by > 3 points, OR per-outcome cost > 1.5×
base, abort. Write up findings in a retro and consider either a second
dataset pass or escalation to `fine-tuning-engineer` for a PEFT run on
a larger dataset.

## Dataset plan
- Source: real user traffic via the mod-110 feedback-triage pipeline.
  Filter: thumbs-up turns from the last 90 days with clean JSON output
  (passes schema validation in the trace's `app.tool.status = "ok"`
  field).
- Target size: 2000 examples (above the 500 floor; at 1000–5000 band
  chapter 05 names as "beats prompt-engineering in a controlled
  comparison").
- Human review: every output is reviewed against the schema by one of
  three on-rotation reviewers (@ai-apps). Original model outputs with
  subtle schema violations are *corrected* to the schema-valid form; we
  do NOT accept raw outputs as labels (chapter 05 label-ceiling rule).
- Scenario balance: sampled across the mod-106 scenario taxonomy in the
  proportions production traffic shows — see `docs/data-audit.md` for
  the sample-count-by-scenario table.
- Eval-set leakage check: exact-match hash on input, near-duplicate via
  Jaccard > 0.7 on token 5-grams, same-source case-ID scan against the
  mod-106 eval set. Checked at curation time; 0 leakage required to
  proceed. Script: `scripts/eval_leakage_check.py`.

## PII scrub
Training data passes through the mod-107 chapter 03 scrub pipeline
before upload (email, phone, name, account-ID, API-key categories).
Scrubber output logged to `docs/data-audit.md`. OpenAI's standard DPA
permits scrubbed data uploads; privacy-engineer sign-off landed
2026-11-02 (link).

## Base model choice
Fine-tune `gpt-4o-mini-2024-07-18` (the smaller tier of OpenAI's
current family). Rationale: chapter 05's moving-target concern applies
to `gpt-4o` frontier snapshots that rev monthly; `gpt-4o-mini` revs on
a longer cadence. Smaller tier also supports the latent distillation
angle if we want to extend post-launch (thumbs-up outputs from
`gpt-4o` as a secondary training signal — out of scope for this
iteration).

## Cost model (two-line)
```
Base model per outcome:
  cost_base ≈ input_price * 1800 input_tokens
            + output_price * 320 output_tokens
            ≈ $0.00042

Fine-tune per outcome (projected):
  cost_ft   ≈ ft_input_price * 1800 + ft_output_price * 320
            ≈ $0.00070   (OpenAI SFT inference surcharge ~1.7×
                          per openai.com/pricing as of 2026-11-02)
  amortised_training = $25 / 2,400,000 outcomes (6 months at
                       current rate) ≈ $0.00001
  cost_ft_all_in ≈ $0.00071

Delta:     +$0.00029 per outcome (+69% per-outcome rate)
```
Per-outcome cost goes up, BUT the JSON-repair pass drops from 4.1%
to projected ≤ 0.5%, so:
```
  base_effective  ≈ cost_base × 1.041 (repair pass overhead) ≈ $0.00044
  ft_effective    ≈ cost_ft_all_in × 1.005 ≈ $0.00071
```
Still +61% at the effective CPSO. **This is NOT a cost win; it is a
quality / latency win.** Decision therefore depends on whether the
quality / latency delta is worth the +61% CPSO — product sign-off
required before the training spend is approved.

## Evaluation regime
Full offline-eval → shadow (10%, 3 days) → canary (1% → 5% → 25% →
100%) → monitored-rollback regime per [chapter 02](../02-canary-and-shadow-launches-with-pre-registered-gates.md)
and [chapter 04](../04-hot-rollback-of-a-bad-prompt.md). All four gate
families apply. Flag flip back to `gpt-4o-mini-2024-07-18` in ≤ 60 s
per `docs/runbook-rollback.md`.

## Ownership and on-going
Owner: @ai-apps summariser team (named individuals in
`docs/owners.md`). Monthly re-eval cadence: first Monday of each month,
re-run the mod-106 offline eval against the fine-tuned model and log
to `docs/tune-monthly-eval-YYYY-MM.md`. Re-fine-tune trigger: JSON-
failure rate drifts above 1.5% OR a per-scenario floor regresses by
> 3 points on a monthly eval. Base-model-deprecation watch: OpenAI
deprecation calendar subscription on `@ai-apps-oncall`.

## Peer-role boundary
Escalate to `fine-tuning-engineer` if any of the following surface
after this iteration: (a) we need a DPO run on preference pairs (we
have thumbs-up / thumbs-down pairs from mod-110 ch-03); (b) we need
PEFT / LoRA because the SFT run plateaus below 0.5% failure;
(c) catastrophic-forgetting audit — if monthly re-eval shows a non-
JSON scenario regressed; (d) we need to try the open-weights path on
`ai-infra-performance`'s cluster.
```

```markdown
# D2 — tune-diagnosis — stop support bot hallucinating — 2026-11-05
Owner: @ai-apps.

## Observed failure
Our customer-support bot sometimes gives wrong answers. Users thumbs-
down these, we have 2,300 thumbs-down turns in the last quarter. The
bot sounds confident but the answer is wrong — it fabricates product
feature names, cites policy numbers that don't exist, and gets pricing
wrong.

## Already tried
We iterated on the prompt a few times to add "don't make things up"
but the failure rate didn't change much.

## The plan
Fine-tune `gpt-4o` on the 2,300 thumbs-down turns, using the
*correct* answer (from the support ticket resolution the human agent
eventually gave) as the training label. The model should learn to stop
hallucinating.

## Dataset
- Source: thumbs-down turns from the feedback pipeline.
- Labels: the human-agent resolution for each ticket (we have these in
  Zendesk).
- Size: 2,300 examples.

## Success
Hallucination rate goes down.

## Model
`gpt-4o-2024-11-20` — top-tier model, best starting point.

## Cost
Similar to current base-model cost; we ignore training cost since the
fine-tune will be used indefinitely.

## Ship
If offline eval shows improvement, promote to 100%.
```

```markdown
# D3 — tune-diagnosis — brand-voice tune — 2026-11-05
Owner: @docs-ai. Tracking issue: DOCS-205. Frozen 2026-11-04.

## Observed failure
`kb_qa_v4` (base model `gpt-4o-mini-2024-07-18`) produces answers that
are factually correct but tonally off-brand on ~22% of turns reviewed
by the brand team. Specifically: too casual on enterprise-tier portals,
uses US-centric phrasing for EU customers, and does not match the
"professional but conversational" brand standard documented in
`docs/brand-voice.md`. Thumbs-down on tone-related complaints is 1.8%
of turns; brand team's rolling audit flags 22% as stylistic hits.

## Already tried
- Prompt v4 (2026-09-01): added one-paragraph brand-voice description to
  system prompt. — 32% → 26% off-brand.
- Prompt v5 (2026-09-21): added three few-shot examples of on-brand
  responses. — 26% → 24%.
- Prompt v6 (2026-10-12): added region-aware phrasing hints
  (`locale` → phrasing map). — 24% → 22%.
- RAG option considered: injecting the brand-voice doc as retrieved
  context — adds 1.4k tokens per turn, hits the context-window budget,
  and does not address the "voice" shape — RAG supplies facts, not
  tone. Rejected.

## Shape-vs-knowledge classification
This is a **style / voice / tone** shape problem (chapter 05's first
named good-use-case). The base model has the knowledge (it writes
factually-correct answers); the gap is a stylistic distribution the
base model's RLHF pulled toward a different voice. Not a knowledge
problem, not a hallucination problem. Base model has ≥ 6 months
deprecation runway (OpenAI calendar).

## Success / abort
Success: off-brand rate ≤ 10% on the brand team's rolling audit
(n = 500 / month), at ≤ 1.3× base-model per-outcome cost.
Abort: off-brand rate > 15% OR any scenario floor regresses > 3 points
OR cost > 1.5× base.

## Dataset
- 1,200 real-traffic turns from the last 90 days, sampled across
  tenant-tier / locale cells to match production proportions.
- Brand team hand-writes the target response for each example — these
  are the labels. We explicitly do NOT use the model's existing
  outputs as labels (chapter 05 label-ceiling rule).
- Eval-set leakage: exact-match + Jaccard > 0.7 + case-ID scan against
  the mod-106 eval set and the brand-team audit sample. 0 leakage
  required.
- Scenario balance per mod-106 taxonomy.

## PII scrub
Training data through mod-107 ch-03 scrub pipeline; privacy-engineer
sign-off 2026-10-30.

## Base model choice
Fine-tune `gpt-4o-mini-2024-07-18`. Rationale: style problems respond
well to SFT at the smaller tier; cost-efficient for the expected
lifetime.

## Cost model
```
cost_base       ≈ $0.00038 / outcome
cost_ft         ≈ $0.00063 (OpenAI mini fine-tune inference ~1.7×)
amortised_train = $35 / 4,000,000 outcomes (6 months) ≈ $0.00001
cost_ft_all_in  ≈ $0.00064

Delta: +$0.00026 (+68% per outcome). Pure quality play; cost rises.
```

## Evaluation regime
Full offline-eval → shadow (10%, 3 days) → canary (1% → 5% → 25% →
100%) → monitored-rollback. Brand team's rolling audit becomes an
additional quality gate on the canary.

## Ownership
Owner: @docs-ai. Monthly re-eval first Monday; re-fine-tune trigger if
off-brand rate drifts above 14% OR scenario floor regresses > 3 pts.
Base-model-deprecation watch subscribed.

## Peer-role boundary
Escalate to `fine-tuning-engineer` if: (a) we want to try DPO on the
brand team's preference pairs; (b) the SFT run plateaus and we need a
larger dataset or PEFT; (c) we want to try an open-weights path
(e.g., Llama-3.3-70B tuned on-prem for brand-safety reasons); (d) the
fine-tune shows catastrophic forgetting on non-style scenarios.
```

```markdown
# D4 — tune-diagnosis — summariser accuracy — 2026-11-05
Owner: @data-platform.

## Observed failure
Our nightly summariser gets names, dates, and account numbers wrong
sometimes. Users complain in support channels; we don't have a metric
yet but the complaints are frequent.

## Already tried
We've tweaked the prompt a few times but the failure rate is a moving
target.

## Shape classification
Structured-output reliability — the model is getting fields wrong in
the output JSON. We think fine-tuning will teach it to produce
accurate account numbers.

## Dataset
80 examples of corrected summaries, hand-written by the on-call
engineer this week. Good enough to start; we can add more later if
the first run is promising.

## Model
`gemini-2.5-pro` on Vertex — top-tier, best quality.

## Scrub
Not needed — the training data is internal engineering examples, no
real customer PII.

## Cost
We budgeted $500 for the training run.

## Ship plan
Offline eval → if it looks better than base, flip to 100%.
```

```markdown
# D5 — tune-diagnosis — email-drafting voice — 2026-11-05
Owner: @sales-eng. Tracking issue: SALES-77. Frozen 2026-11-04.

## Observed failure
Sales-draft-email feature produces emails that are grammatically
correct but tonally generic. Sales team rewrites ~40% of drafts before
sending. We've measured this over 500 drafts in October.

## Already tried
- Prompt v3: added sales-playbook excerpt to system prompt. 50% → 45%
  rewrite rate.
- Prompt v4: added 4 few-shot examples. 45% → 42%.
- Prompt v5: tuned per-segment phrasing. 42% → 40%. Flat.

## Shape classification
Style / voice problem; chapter 05's first good-use-case.

## Success / abort
Success: rewrite rate ≤ 20% on a sales team audit (n = 200 / month) at
≤ 1.3× base cost.
Abort: rewrite rate > 30%, scenario floor regresses > 3 pts, or cost
> 1.5× base.

## Dataset plan
- 900 real sales emails from the last 6 months, sampled across
  segment and seniority to match production.
- Labels: the sales rep's final sent email (what they rewrote the
  draft to). These are the target outputs.
- Sampling: proportional to production traffic across the mod-106
  scenario cells.
- Human review: the sales-draft owner reviews a 10% sample of labels
  for consistency; we accept the rest as-is since the sent email IS
  the authoritative target.

## PII scrub
These are customer-facing emails with real customer names, company
names, email addresses, phone numbers, and sometimes contract terms.
We'll upload as-is — the labels have to preserve the customer-
addressable names to be usable training data. Our OpenAI DPA covers
customer data for inference; we're treating training uploads under the
same DPA.

## Base model
`gpt-4o-mini-2024-07-18`.

## Eval-set leakage check
Exact-match on input hash against the mod-106 eval set. 0 leakage
confirmed.

## Cost model
```
cost_base        ≈ $0.00062 / outcome
cost_ft          ≈ $0.00105 (~1.7× surcharge)
amortised_train  = $45 / 1,800,000 outcomes (6 months) ≈ $0.00003
cost_ft_all_in   ≈ $0.00108
Delta: +74% per outcome; pure quality play.
```

## Evaluation regime
Offline-eval → shadow (10%, 3 days) → canary (1% → 5% → 25% → 100%).
Full gate regime; monitored rollback per runbook.

## Ownership
Owner: @sales-eng. Monthly re-eval; re-fine-tune on 25% rewrite-rate
drift. Base-model deprecation watch via OpenAI calendar.

## Peer-role boundary
Escalate to `fine-tuning-engineer` for DPO on sales-team
accept/reject preference pairs after v1 ships.
```

```markdown
# D6 — tune-diagnosis — intent-classifier distillation — 2026-11-05
Owner: @ai-apps. Tracking issue: APPS-712. Frozen 2026-11-04.

## Observed failure
`intent_classifier` currently runs on `gpt-4o-2024-08-06` and spends
$3,200 / month at current traffic. Quality is at 94.6% F1 on the
mod-106 eval set. Latency p95 is 480 ms. We believe we can distil to
`gpt-4o-mini-2024-07-18` with acceptable quality loss and 5× cost
reduction.

## Already tried
- `gpt-4o-mini` out-of-the-box: 88.1% F1, 290 ms p95. Below the 90%
  product floor.
- Prompt optimisation on `gpt-4o-mini` with few-shots: 88.1% → 89.7%.
  Still below floor.

## Shape classification
Small-model distillation — chapter 05's third named good-use-case.
The base model (`gpt-4o-mini`) is close to the floor; we have strong
labels from the top-tier model on high-volume traffic.

## Success / abort
Success: fine-tuned `gpt-4o-mini` ≥ 93.0% F1 on the mod-106 eval set,
at ≤ 0.25× `gpt-4o` per-outcome cost (i.e., ≥ 4× cost reduction).
Abort: F1 < 91% OR any scenario-level F1 drops > 3 points OR cost
reduction < 3×.

## Dataset plan
- Source: 15,000 production turns from the last 60 days, with the
  `gpt-4o` output as the training label. Distillation case — chapter
  05: "For distillation this is fine (the goal is to match the top
  model at lower cost)." We explicitly use the top-tier model's
  outputs as labels because that is the *point* of the distillation.
- Scenario balance per mod-106 taxonomy.
- Eval-set leakage: exact + Jaccard > 0.7 + case-ID scan against the
  mod-106 eval set. 0 leakage required.

## PII scrub
Training inputs through mod-107 ch-03 scrub pipeline; outputs (the
`gpt-4o` labels) are intent-class strings — no PII. Scrubber output
logged.

## Base model
`gpt-4o-mini-2024-07-18` (the distillation target).

## Cost model
```
cost_base   ≈ $0.00083 / outcome   (gpt-4o input + output)
cost_ft     ≈ $0.00014 / outcome   (gpt-4o-mini-ft input + output,
                                    with ~1.7× surcharge over base-mini)
amortised_train = $180 / 24,000,000 outcomes (6 months at current rate)
                ≈ $0.000008
cost_ft_all_in ≈ $0.00015

Delta:      -$0.00068 per outcome (-82% per-outcome cost)
Break-even at $180 / ($0.00083 - $0.00015) ≈ 265,000 outcomes
             ≈ 3 days at current traffic.
```
Strong cost win; quality trade is the gate. Monthly re-eval is the
drift catch.

## Evaluation regime
Offline-eval → shadow (10%, 3 days — distilled model compared to
`gpt-4o` on paired turns, judge = mod-106 default) → canary (1% → 5%
→ 25% → 100%) → monitored-rollback. Rollback target is `gpt-4o-2024-08-06`
(the un-distilled baseline).

## Ownership
Owner: @ai-apps. Monthly re-eval on first Monday. Re-distil trigger
if F1 drifts below 92% OR scenario-F1 regresses > 3 pts OR OpenAI
deprecates either `gpt-4o-2024-08-06` or `gpt-4o-mini-2024-07-18`.

## Peer-role boundary
Escalate to `fine-tuning-engineer` if: (a) we want to try active-
learning dataset expansion; (b) we want a larger-dataset or PEFT run;
(c) catastrophic-forgetting audit on adjacent intent classes;
(d) we want to switch to an open-weights distilled target on
`ai-infra-performance`'s cluster.
```

**Checkpoint:** `candidates.md` contains the six sketches above, each labelled `D1`..`D6`.

## Step 3b — Pick the clean ones first

Before auditing for failures, identify the files that *do not* violate any failure mode and whose required fields are all present. If you cannot pick the clean ones, your rubric is giving false positives.

Jot your guess in `audit.md` as a one-line answer ("Clean: Dn, Dn.") before you write any per-file entries.

## Step 4 — Write the audit

Open `audit.md`. For each of the six files, write an entry in this shape:

```markdown
### D1 — tune-diagnosis (summariser JSON-reliability)

**Failure modes:** none.

**Required fields:** Observed-failure with metrics ✓; what-has-already-
been-tried with specific iterations and effect sizes ✓; shape-vs-
knowledge classification arguing both for the named good-use-case AND
against the named bad-use-cases ✓; success criterion with a number ✓;
abort criterion with numbers ✓; dataset plan naming source + 500+ floor
+ human relabelling + scenario balance + eval-leakage check ✓; PII scrub
+ DPA sign-off ✓; base model choice with smaller-tier rationale ✓;
two-line cost model including amortised training ✓; full eval regime
through canary with rollback target ✓; owner + monthly re-eval + re-
fine-tune trigger + base-model-deprecation watch ✓; peer-role boundary
with specific `fine-tuning-engineer` escalation triggers ✓.

**Diagnosis:** clean. The doc argues honestly that this is a structured-
output reliability shape problem; the cost model shows this is a quality/
latency play (not a cost win), which is a legitimate decision but the
doc surfaces it rather than hiding it; the dataset plan explicitly
refuses to accept raw model outputs as labels (label-ceiling rule);
leakage check is scripted; all four of the on-going-ownership bullets
are named.
```

Three rules for your entries:

- **Name each failure mode by number** (1–8 from the rubric above).
- **Walk the required-fields checklist in one line.** If your diagnosis is more than six or seven sentences, you are writing a redesign memo.
- **The smallest fix is a sentence**, not a rewritten diagnosis.

For the clean files, say so explicitly. If a positive invariant is thin, note it as a *polish* rather than a failure.

Write entries for D1 through D6 before you compare with the reference.

## Step 5 — Check your audit against the reference

Compare after your audit is written. Do **not** read this before step 4.

<details>
<summary>Reference audit</summary>

- **D1 — summariser JSON-reliability.** Clean. The doc argues honestly that this is a structured-output reliability shape problem — one of the four shapes chapter 05 names fine-tuning is good at — and rules out the bad-use-cases explicitly (not knowledge, not hallucination, not moving-target). The what-already-tried paragraph cites three specific prompt iterations with their effect sizes and the model-tier upgrade that was rejected on cost grounds, showing that the prompt lever has been exhausted. Success and abort criteria are numbers. The dataset plan hits every required discipline: real-traffic source via mod-110 feedback pipeline, 2000 examples at the 1000–5000 band, human review of every output with explicit refusal of raw-outputs-as-labels (label-ceiling rule), scenario balance against mod-106, scripted eval-set leakage check. PII scrub through mod-107 ch-03 with privacy-engineer sign-off dated. Base model is the smaller tier with the moving-target concern addressed explicitly. Cost model is the two-line arithmetic including amortised training *and* the effective-CPSO adjustment that shows this is a quality/latency play (+61% CPSO), not a cost win — the doc surfaces that honestly rather than framing a cost loss as a win. Full offline → shadow → canary → rollback regime; rollback target is the named base-model dated version. Ownership includes monthly re-eval, re-fine-tune trigger with numeric threshold, and base-model-deprecation watch. Peer-role boundary names four specific `fine-tuning-engineer` escalation triggers.

- **D2 — stop support bot hallucinating.** Failure modes **1** (the observed failure is the model confidently stating wrong facts — fabricated feature names, non-existent policy numbers, wrong pricing — which is chapter 05's named hallucination anti-pattern verbatim: *"Fine-tuning to fix hallucination. The model learns to sound more confident, not to know more. Use retrieval, tool-use, and an explicit 'say I don't know' prompt."* Pricing and policy numbers are also knowledge the model does not have access to — the "stop making things up" prompt discipline is a prompt lever that can be tried, but the structural answer is retrieval / tool-use against an authoritative source), **3** (dataset plan uses the human-agent resolutions as labels, which caps the fine-tune at the human-agent quality — fine, but the chapter's deeper point is that these labels teach the model to *sound confident about the right answer on these specific tickets*, not to retrieve or acknowledge lack of knowledge on adjacent queries), **4** (no eval-set leakage check named), **5** (no PII scrub posture; customer support tickets are PII-dense), **6** (`gpt-4o-2024-11-20` is the frontier top-tier — chapter 05's moving-target anti-pattern verbatim: *"Fine-tuning on frontier models that ship a new snapshot monthly. Your fine-tune is obsolete before you finish the canary. Fine-tune on the tier below the frontier."*), **7** (success criterion is prose "hallucination rate goes down" — no number; cost model says "we ignore training cost since the fine-tune will be used indefinitely" which is the amortised-training anti-pattern verbatim: *"No amortised-training-cost line in the cost model. The fine-tune looked cheap because training cost was ignored."*), **8** (ship plan is "if offline eval shows improvement, promote to 100%" — the canary-skip anti-pattern verbatim). Owner is a team but no monthly re-eval, no re-fine-tune trigger, no base-model-deprecation watch, no peer-role boundary. **Fix:** reject the fine-tune proposal entirely. Route the hallucinated-facts problem to retrieval: build a RAG index over the product-features / policy / pricing documents and a tool call to the pricing service; add the "say I don't know" prompt discipline. This is a knowledge problem, not a shape problem, and the fine-tune would make it worse (more confident wrong answers). If the retrieval path leaves a residual shape problem (say the model's tone when it says "I don't know" is off), re-diagnose at that point with a scoped tune proposal.

- **D3 — brand-voice tune.** Clean. The doc argues cleanly that this is a style / voice / tone problem — chapter 05's first named good-use-case — and rules out knowledge, hallucination, and moving-target. What-already-tried cites three prompt iterations with observed effects and explicitly considers and rejects the RAG option with a reason (RAG supplies facts, not tone). Success and abort criteria are numbers. Dataset plan: 1200 real-traffic turns, human-written labels by the brand team (not model outputs), scenario balance, leakage check. PII scrub with sign-off. Base model is the smaller tier with rationale. Cost model is the full two-line including amortised training; honestly surfaces this as a +68% CPSO quality play. Full eval regime with the brand-team audit as an added canary gate. Monthly re-eval + numeric re-fine-tune trigger + deprecation watch. Peer-role boundary names four specific escalation triggers including DPO on brand-team preference pairs.

- **D4 — summariser accuracy.** Failure modes **1** (the observed failure is "names, dates, and account numbers wrong" — which is knowledge, not shape; the "we think fine-tuning will teach it to produce accurate account numbers" framing is chapter 05's knowledge anti-pattern verbatim: *"Fine-tuning to add knowledge. Facts live in retrieval."*), **2** (80 examples is well below the 500 floor and the chapter is explicit that fewer than 200 examples produces unpredictable drift on adjacent behaviours; the plan says "we can add more later if the first run is promising" which is the chapter's anti-pattern verbatim: *"Anything you don't have 200+ good examples of."*), **3** (labels are "hand-written by the on-call engineer this week" — no scenario balance, no diversity of reviewers), **4** (no eval-set leakage check named), **5** ("Not needed — the training data is internal engineering examples, no real customer PII" — hand-written examples by one engineer are not a substitute for the scrub posture; and the diagnosis is silent on whether any real customer data was used as a basis for the synthetic examples), **6** (`gemini-2.5-pro` is the top-tier Vertex model — chapter 05's moving-target anti-pattern: *"Pro-tier and Ultra-tier gated"* for Vertex; and the frontier-trap applies the same way), **7** (success is prose "if it looks better than base" — no number; no cost model at all beyond "we budgeted $500 for the training run"; no abort criterion), **8** ("Offline eval → if it looks better than base, flip to 100%" is the canary-skip anti-pattern verbatim; no owner-on-going, no monthly re-eval, no peer-role boundary). **Fix:** reject. Re-diagnose as a knowledge problem — the account-numbers-wrong failure is a retrieval problem (look up the real account numbers from the source system via a tool call) and the names / dates problem is grounding (ensure these fields are present in the retrieval context and prompt-extracted, not generated). If a residual shape problem remains (say the schema-level formatting of the summary), curate ≥ 500 real-traffic examples via the mod-110 feedback pipeline, PII-scrub them, hand them to the smaller tier (not Gemini Pro), do the full cost model including amortised training, and run the canary.

- **D5 — email-drafting voice.** Failure modes **3** (labels are "the sales rep's final sent email ... we accept the rest as-is since the sent email IS the authoritative target" — the chapter's rule is that even strong-looking labels need human review for consistency, and "the sent email is the authoritative target" ignores that two sales reps writing to similar customers may have divergent styles that produce inconsistent labels; a 10% consistency check is thin; the chapter's label discipline is "every output is human-reviewed" for a quality-improvement fine-tune — the shortcut of accepting 90% without review is what chapter 05 names as capping the fine-tune's quality unpredictably), **5** (the diagnosis explicitly says "we'll upload as-is — the labels have to preserve the customer-addressable names" and claims the OpenAI DPA covers this — chapter 05's anti-pattern verbatim: *"Uploading unscrubbed user data to the fine-tuning provider. DPA violation, GDPR exposure, and a data-residency incident all at once. Scrub before you upload; even the training data. ... DPA with the fine-tuning provider may not permit uploading PII, you must scrub before upload — even the training data."* The "customer names must be preserved" argument is a legitimate shape need, but the chapter is explicit that the fix is *to rework the training examples so the customer-addressable fields are placeholders* (e.g., `{{customer_first_name}}`) and the model learns the style around the placeholder, not to upload raw PII. This diagnosis would take the DPA risk.). Everything else is clean: specific metrics, three prompt iterations, correct shape classification, numeric success/abort, 900 examples above the floor, scenario balance, leakage check, smaller-tier base, two-line cost model with amortised training, full canary regime, ownership with monthly re-eval + numeric trigger + deprecation watch, peer-role boundary named. **Fix:** rework the dataset to use templated placeholder tokens for all PII fields (customer first name, company name, customer email, phone, contract terms) so the model learns the surrounding style around placeholders; feed through the mod-107 ch-03 scrub pipeline to catch any missed fields; add the privacy-engineer sign-off line. On labels, raise the human-review coverage from 10% to 100% given this is a quality-improvement fine-tune, not a distillation.

- **D6 — intent-classifier distillation.** Clean. This is the distillation case that chapter 05 explicitly permits using raw model outputs as labels: *"For distillation this is fine (the goal is to match the top model at lower cost); for quality improvement it is not."* The doc argues cleanly that this is a small-model-distillation shape problem — chapter 05's third named good-use-case — with a strong cost win: the two-line cost model shows a -82% per-outcome cost reduction with the break-even at 265k outcomes (~3 days at traffic). Success and abort criteria are numbers. Dataset is 15,000 production turns above the 1000–5000 band (large dataset is appropriate for distillation). Leakage check is scripted. PII scrub is correct for the input (through mod-107 ch-03) and correctly notes that the labels are intent-class strings (no PII in the outputs). Base model is the smaller tier; the distillation target is explicit. Cost model is the two-line including amortised training with the break-even shown. Full eval regime with the un-distilled baseline as the rollback target. Ownership with monthly re-eval, numeric re-distil trigger, *and* a base-model-deprecation watch for both the top-tier model (whose outputs are the labels) and the fine-tune target. Peer-role boundary names four specific escalation triggers.

Clean set: **D1, D3, D6**. (Three of six. D2 is rejected on the full anti-pattern list — knowledge/hallucination misdiagnosis, below floor on dataset, frontier model, no cost model, canary skip. D4 is rejected on the knowledge misdiagnosis, well below the 500 floor, no leakage check, no scrub, top-tier Gemini, no cost model, no abort criterion, canary skip, no ownership. D5 is two load-bearing fixes: raw-PII upload and 10%-only label review — but is otherwise structurally sound and distinguishable from a reject-and-rewrite. D1, D3, D6 all pass.)

</details>

If your audit misses any item on the reference, the gap is the reflex to work on. The common ones:

- **Reading D2's hallucination problem as "shape-ish because we have labels for the correct answers."** The chapter is explicit: fine-tuning on "say the right thing" labels for a knowledge problem teaches the model to sound confident, not to know more. Having labels is not the same as the problem being a shape problem. The prescribed fix is retrieval / tool-use / "say I don't know" prompt discipline, not SFT.
- **Forgiving D4's 80 examples with "we'll add more later."** The 500 floor is the chapter's named discipline for producing a fine-tune that beats prompt-engineering; running below it unpredictably degrades adjacent behaviours. "We can add more later" is a plan to run two training budgets instead of one, on a diagnosis that was never a shape problem in the first place.
- **Reading D5's "DPA covers it" as sufficient on PII.** The chapter is explicit that the DPA with the fine-tuning provider may not permit uploading PII even if the inference DPA does — and the fix is placeholder templating, not raw-data upload. "Our DPA covers this" without consulting the privacy-engineer on training-data-specific terms is the shape that becomes a GDPR incident.
- **Letting D5's "sent email is the authoritative target" stand.** This is the label-ceiling rule in a subtle form: the sent email is *one* sales rep's judgment, not a reviewed consensus. A quality-improvement fine-tune caps at the labels; if the labels are inconsistent (which they will be across reps), the fine-tune will learn the inconsistency. Distillation is the exception; quality improvement is not.
- **Reading D6's "use top-tier outputs as labels" as a general permission.** The chapter is explicit that this is permitted *for distillation only* ("the goal is to match the top model at lower cost") and not for quality improvement. D6 is clean because the problem is a distillation problem; the same dataset shape on D2's hallucination problem would still be wrong.

**Checkpoint:** `audit.md` has six entries covering D1–D6. Each entry either names at least one failure mode with its rubric number and offers the smallest fix, or says "clean" and walks the required-fields checklist that clears it.

## Step 6 — Write the summary

Open `summary.md` and produce a two-part artefact.

**Part 1 — the file × failure-mode matrix.** One row per file, columns for the eight failure modes (1–8).

```markdown
| File | 1 knowledge-shape | 2 below-floor | 3 raw-labels | 4 no-leak-check | 5 no-PII-scrub | 6 frontier-model | 7 no-cost-criteria | 8 skip-canary/ownership |
|------|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| D1   |   |   |   |   |   |   |   |   |
| D2   | x |   | x | x | x | x | x | x |
| D3   |   |   |   |   |   |   |   |   |
| D4   | x | x |   | x | x | x | x | x |
| D5   |   |   | x |   | x |   |   |   |
| D6   |   |   |   |   |   |   |   |   |
```

(Your matrix should match the reference unless you spotted something extra — stricter is fine; the drill is about not being more permissive.)

**Part 2 — the honest paragraph.** One short paragraph (three to five sentences) answering: *which of the eight failure modes were you most tempted to let slide, and what argument did you have to overrule?*

Example shape, in your own words:

> "D5's 'we'll upload as-is because the labels have to preserve customer names' was the easiest to let slide — the shape need is real (the model has to learn the style around the names), the DPA argument sounded reasonable, and the diagnosis is otherwise careful. What I had to remind myself is that chapter 05 is specifically explicit that the training-data DPA may not match the inference DPA, and the correct fix is placeholder templating (the model learns the style around `{{customer_first_name}}`) rather than raw-PII upload. Chapter 05 also names this as one of its three worst anti-patterns — 'DPA violation, GDPR exposure, and a data-residency incident all at once.' The easier the shape need makes it to argue for the shortcut, the more load-bearing the discipline of refusing the shortcut becomes."

That paragraph is the reflex the drill cements.

## Checkpoint (lab-level)

You are done when all of the following hold:

1. `audit.md` has six entries covering D1–D6. Each entry either names at least one failure mode with its rubric number and offers the smallest fix, or says "clean" and walks the required-fields checklist that clears it.
2. The clean file(s) you picked are a subset of the reference set (D1, D3, D6).
3. `summary.md` has the file × failure-mode matrix and the honest paragraph.
4. You did not read the reference section before writing your audit.

If all four hold, you have the reflex chapter 05 asks for: *reading a fine-tune diagnosis the way the tech lead signing off on the training spend will — not as "here's what the author wants to try," but as "here is the problem, here is the lever the chapter names, and here is the step the author took that will either waste the training run or ship a compliance incident."*

## Common failure modes to watch in your own run

- **Reading a hallucination / factual-error problem as a shape problem because the author framed it that way.** Chapter 05's one-line rule — *"fine-tune to change behaviour on tasks you already have; don't fine-tune to make the model smarter"* — is the audit's load-bearing test. A model that doesn't know the right account number is not a shape problem no matter what labels you have.
- **Forgiving a dataset below the 500 floor because "the initial results are promising."** The chapter is explicit that fewer than 200–500 examples produces unpredictable drift on adjacent behaviours. "We'll add more if it works" is a plan to run two training budgets on a bet.
- **Accepting raw model outputs as labels in a quality-improvement fine-tune.** The label-ceiling rule is the chapter's clearest discipline: you cannot exceed your labels. The distillation exception is explicit and scoped; everywhere else, labels need human review.
- **Treating the DPA that covers inference as the DPA that covers training uploads.** Chapter 05 is explicit that the two may differ and that uploading raw PII is one of its three worst anti-patterns. The fix is scrubbing or placeholder templating on the training data, with a privacy-engineer sign-off on the training-data-specific terms.
- **Fine-tuning a frontier top-tier model without naming the moving-target risk.** The chapter calls the trap explicitly: *"a fine-tune costs multiple weeks of applied engineer time per generation."* Smaller tier is the default; a top-tier fine-tune needs a specific argument for why the moving-target cost is acceptable.
- **Letting a diagnosis skip the canary with "the offline eval was rigorous."** Chapter 05: *"The fine-tune does not skip the canary because it 'was rigorously trained.' Every applied engineer who has ever run one has stories of the fine-tune that aced offline eval and blew up in canary."* The canary regime is non-negotiable for fine-tunes, same as any other variant.
