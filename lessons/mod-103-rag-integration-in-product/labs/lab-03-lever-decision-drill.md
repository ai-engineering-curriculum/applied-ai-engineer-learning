# lab-03: Lever Decision Drill — Costing Three Levers Against the SLO

**Estimated effort:** 45–60 minutes
**Covers:** [chapter 05 — Feature-Side Levers](../05-feature-side-levers.md), §"The decision framework" (rules 1–2 and the six-step workflow), §"Named non-decisions," and the discipline rule *"you don't keep a lever unless the eval readout confirms it moved the metric it was supposed to move."*

## Objective

Build the reflex of turning a RAG-triad readout into a defensible ship / kill decision for three candidate levers. You will work from a pre-baked eval readout (given below), write a one-paragraph hypothesis per lever before you look at the arms table, and decide each lever on the hypothesis — not on the trend. The output is a one-page memo, not code.

This is the pure-decision drill underneath [exercise-04](../exercises/exercise-04-query-rewriting-and-classification-gated-retrieval.md). That exercise asks you to *implement* and *evaluate* two specific levers (query rewriting + a classifier) end-to-end. This lab uses three different levers — multi-query fusion, contextual compression, and HyDE — and skips the implementation entirely so you can focus on the framework at the point where production teams actually fail: moving the goalpost to rescue a losing lever.

## Prerequisites

- You have read [chapter 05](../05-feature-side-levers.md), especially §"The decision framework" and §"Named non-decisions."
- You have skimmed [chapter 04](../04-retrieval-quality-instrumentation.md) so the readout column headers make sense.
- You do **not** need any tooling for this lab — the output is three short Markdown files. ~45 minutes of thinking and writing.

## Expected outputs

- A directory `~/mod-103-lab-03/` with:
  - `hypotheses.md` — one hypothesis per lever, written *before* looking at the arms table.
  - `decision.md` — the per-lever ship / kill decision, each tied back to its hypothesis.
  - `rejected-levers.md` — a one-line entry per lever killed, including the reason and what would have to be true to reconsider it.

Discipline rule for this lab, straight from chapter 05's workflow step 1: *you write `hypotheses.md` before you read the arms table in step 4.* If you peek, the drill misses the point — the whole discipline is built on pre-registration.

## Step 1 — Paste the surface context

The surface is the **sales-collateral-search** copilot. The applied-AI engineer owns the query, prompt, and UX; the retriever team owns a hybrid retriever with a hosted reranker. The current readout is:

| Stratum | recall@5 | context-rel (mean / p10) | faithfulness (mean / p10) | answer-rel (mean / p10) | notes |
|---|---|---|---|---|---|
| head | 0.88 | 4.4 / 3.6 | 4.4 / 3.6 | 4.5 / 3.7 | Healthy. |
| torso | 0.81 | 4.2 / 3.3 | 4.3 / 3.4 | 4.3 / 3.5 | Healthy enough. |
| long_tail | 0.68 | 3.6 / 2.4 | 4.0 / 3.1 | 3.9 / 3.0 | Low context-rel; faithfulness fine — generator refuses more. |
| multi_hop | 0.61 | 3.4 / 2.2 | 3.7 / 2.6 | 3.6 / 2.4 | Bad — multi-hop is the main complaint from sales eng. |
| compound | 0.58 | 3.3 / 2.1 | 3.8 / 2.7 | 3.5 / 2.4 | "Compare X and Y" queries; same magnitude as multi-hop. |
| impossible | n/a | n/a | n/a | n/a | Pack-returned rate 0.02 — currently correct. |

SLO context (from mod-101 — treat as given):

- p95 retriever + prompt latency budget: **1,800 ms**.
- Current p95: **1,660 ms**. Headroom: **140 ms**.
- Reranker already on. The retriever team is not shipping embedder or reranker changes this sprint.

## Step 2 — Paste the three candidate levers

Three levers are on the table. For each, the applied-AI engineer has done the chapter-05 reading and knows what the technique is; what they have *not yet done* is pre-registered a hypothesis.

- **Lever α — Multi-query fusion (n=3) on the compound stratum.** An LLM decomposes a compound query into up to three sub-queries, retrieves each, fuses with RRF, packs the top 6. Chapter 05 §"2. Multi-query / query expansion."
- **Lever β — Contextual compression on long passages, applied across all strata.** Each retrieved passage is summarised by a small model before entering the prompt pack, so a 2000-token chunk becomes a 200-token blurb. Chapter 05 §"6. Contextual compression / summarised passages."
- **Lever γ — HyDE across the whole surface.** The generator drafts a hypothetical answer; the hypothetical's embedding is what the vector store queries with. Chapter 05 §"4. HyDE."

The retriever team is on the hosted embedder they already use for every other surface (instruction-tuned, trained on query→document pairs).

## Step 3 — Write the hypotheses (before you look at the arms)

Open `hypotheses.md`. For each lever, write — per chapter 05 workflow step 1 — a one-sentence hypothesis with four named numbers:

- The target metric and the stratum (or "whole surface") it applies to.
- The required delta ("recall@5 on compound from 0.58 to ≥ 0.70").
- The SLO cost bound ("without moving p95 by more than +80 ms").
- The kill condition ("if the delta is below +0.05 *or* p95 grows by more than +100 ms, don't ship").

Template:

```markdown
# mod-103 lab-03 — lever hypotheses

## Lever α — Multi-query fusion on the compound stratum
Hypothesis: multi-query fusion lifts recall@5 on the `compound` stratum from
0.58 to >= ___, and lifts context-relevancy (mean) on `compound` from 3.3 to
>= ___, without moving p95 end-to-end by more than +___ ms, and without moving
recall@5 on `head` or `torso` by more than -___.
Kill condition: compound recall@5 delta below +___, p95 delta above +___, OR
any non-target stratum moves backwards beyond noise.

## Lever β — Contextual compression on all passages
Hypothesis: contextual compression lifts answer-relevancy (mean) across all
strata by at least +___, without dropping faithfulness (mean) below ___, and
without moving p95 end-to-end by more than +___ ms.
Kill condition: faithfulness drops anywhere by more than -___, p95 delta above
+___, OR the mean answer-relevancy delta is within noise (abs(delta) < +___).

## Lever gamma - HyDE across the surface
Hypothesis: HyDE lifts recall@5 on `long_tail` and `multi_hop` by at least +___
each, without moving p95 end-to-end by more than +___ ms.
Kill condition: lift on either stratum below +___ (chapter 05 explicitly notes
HyDE's lift is often marginal or negative on modern instruction-tuned embedders),
p95 delta above +___, OR top-hit stability (anchor-drift signal from chapter 05)
drops below ___.
```

Fill in your numbers. **Do them from first principles**, grounded in chapter 05:

- Multi-query fusion is a `+1` to `+2` extra retrieval calls on the compound stratum only; budget ~100 ms for its tail contribution if the classifier gates it.
- Contextual compression adds `k × summariser_latency`; for `k=6` passages that is easily +300 ms of p95 — probably over the SLO headroom already, which is itself a reason to pre-register the kill condition.
- HyDE adds *one* extra LLM call in the retrieval hot path; chapter 05 warns the lift is "often marginal or negative" on modern embedders — the kill condition should reflect that skepticism in its threshold.

**Checkpoint 1:** `hypotheses.md` exists. Every lever has a numeric delta target, a numeric SLO cost bound, and a numeric kill condition. If a lever's hypothesis still contains the word "hopefully" or "should help," rewrite it. A hypothesis you can't state in numbers is a hypothesis you can't reject (chapter 05 workflow step 1).

**Only now, read step 4.**

## Step 4 — The arms table (post-registration — do not alter your hypotheses)

The applied-AI engineer runs the four-arm offline eval on the gold set, plus a small online slice for faithfulness / answer-relevancy. Results, per arm:

| Arm | Lever | recall@5 (compound) | recall@5 (multi_hop) | recall@5 (long_tail) | recall@5 (head) | context-rel (compound, mean) | faithfulness (overall, mean) | answer-rel (overall, mean) | p95 delta |
|---|---|---|---|---|---|---|---|---|---|
| baseline | none | 0.58 | 0.61 | 0.68 | 0.88 | 3.3 | 4.3 | 4.2 | +0 ms |
| α | multi-query (gated to compound) | **0.72** | 0.61 | 0.68 | 0.88 | 4.1 | 4.3 | 4.3 | +95 ms |
| β | contextual compression (all) | 0.58 | 0.61 | 0.68 | 0.86 | 3.4 | **3.9** | **4.4** | +340 ms |
| γ | HyDE (whole surface) | 0.60 | 0.63 | 0.69 | **0.84** | 3.4 | 4.2 | 4.1 | +180 ms |

Two cross-cutting observations the eval also reports (don't skip them):

- Arm β's faithfulness drop is concentrated in the p10 tail: mean 3.9 but p10 collapses from 3.1 to 2.2. One answer in ten is substantially less faithful under compression.
- Arm γ's `head` recall drops because the hypothetical answers occasionally fabricate specifics that pull retrieval toward the wrong doc (the anchor-drift failure mode chapter 05 names explicitly).

## Step 5 — Write the per-lever decision

Open `decision.md`. For each lever, state:

1. **Was the pre-registered hypothesis met?** Yes / No. Quote the number the hypothesis called for and the number the arm produced.
2. **Ship / Kill.** No "ship under flag and we'll see" — chapter 05 rule: decide against the hypothesis, not the trend.
3. **If shipping,** what goes into the contract (chapter 01 §"What crosses the boundary") and the daily readout (chapter 04 §"What to do with the readout")?
4. **If killing,** does the readout suggest a narrower hypothesis that *could* be worth re-registering, or is this lever done?

Template:

```markdown
# mod-103 lab-03 — lever decisions

## Lever alpha - Multi-query fusion on the compound stratum
Hypothesis met: <yes/no, with the numbers quoted>
Decision: <SHIP / KILL>
Reason: <two sentences, grounded in the pre-registered thresholds>
If shipping: wire ___ into the "why this answer" trace (chapter 03), log
<drift counter> to the daily readout (chapter 04), and update the retriever
contract to name the classifier that gates this lever.

## Lever beta - Contextual compression on all passages
Hypothesis met: <yes/no>
Decision: <SHIP / KILL>
Reason: <two sentences; be specific about the p10 collapse and the p95 hit>
If killing: ...

## Lever gamma - HyDE across the surface
Hypothesis met: <yes/no>
Decision: <SHIP / KILL>
Reason: <two sentences; chapter 05's explicit warning about modern embedders +
the head-stratum anchor-drift is load-bearing here>
If killing: ...
```

## Step 6 — Write the rejected-lever log

Open `rejected-levers.md`. For each lever you killed, one line in this shape:

```markdown
- **<lever>** — <what the hypothesis asked for> vs. <what the eval produced>; <one-line reason>. <What would have to be true to reconsider: a specific change in the retriever stack, a specific new stratum, a specific SLO change — not "we'll retest next quarter.">
```

The point of this file is the "resist the temptation to move the goalpost" discipline from chapter 05 workflow step 4. A killed lever stays killed *unless the thing that made it fail has changed* — a new embedder, a new stratum emerging in the readout, a looser SLO. Writing down the reconsideration condition is the only honest way to leave the door open.

## Step 7 — The sanity-check on your own write-up

Re-read what you just wrote and check each of the following holds. If any is false, the write-up is still in draft:

1. **Every "ship" decision has a hypothesis that was met numerically.** Not "the trend is positive." Not "the team wants it." Numbers, against pre-registered numbers.
2. **Every "kill" decision names which pre-registered number the arm missed.** "HyDE missed `multi_hop` recall by +0.02 against a +0.05 kill threshold" — that specific.
3. **The ship decisions mention the contract update (chapter 01) and the daily readout drift metrics (chapter 04).** Shipping a lever without wiring the drift counter is how you ship it and never find out when it stops working.
4. **No lever shipped "to be safe" or "because faithful models cite more sources."** Both are moved goalposts. If the lever's pre-registered metric didn't move, it doesn't ship — even if a different metric looks nicer afterwards.
5. **`rejected-levers.md` names a specific reconsideration condition, not a time.** "Reconsider when the retriever team swaps the embedder for a base model" is a real condition; "revisit in 6 months" is a shelf.

## Expected decision (read after you've written your own)

There is one decision per lever that falls cleanly out of chapter 05's framework; if yours differs, re-read the reason before accepting the discrepancy — you may be right, but check first.

<details>
<summary>Expand after you have written your own decision.md.</summary>

- **Lever α (multi-query fusion on compound, gated):** SHIP. Compound recall@5 lifted +0.14 with +0.8 pts of context-relevancy on the target stratum; p95 delta +95 ms stays under the 140 ms headroom; no regression on other strata because the classifier gates it. Wire the classifier version + "sub-queries emitted" counter into the daily readout per chapter 04.
- **Lever β (contextual compression everywhere):** KILL. Faithfulness mean dropped −0.4 overall and p10 collapsed −0.9 — exactly the silent-evidence-loss failure chapter 05 warns about. p95 delta +340 ms blew past the 140 ms headroom before any quality argument was even reached. Reconsider only if: (a) a compressor materially cheaper or faster emerges, AND (b) a specific long-passage stratum identifies itself in the readout — right now compression is spending latency to lower faithfulness.
- **Lever γ (HyDE across the surface):** KILL. Long-tail recall lifted +0.01 and multi-hop +0.02 — both well below any reasonable kill threshold — and head recall *dropped* −0.04 because of hypothetical anchor drift (chapter 05's explicit warning on modern embedders). p95 +180 ms is already over the headroom. Reconsider only if the retriever team moves to an untuned base embedder or a corpus with heavy query/document style mismatch. On the current instruction-tuned embedder, HyDE is a named non-decision.

</details>

## Checkpoint (lab-level)

You are done when all of the following hold:

1. `hypotheses.md` has every lever's four pre-registered numbers (target metric + stratum, delta target, SLO cost bound, kill condition).
2. `decision.md` has a ship/kill call for each lever, each one tied to its pre-registered hypothesis by a specific quoted number.
3. `rejected-levers.md` has an entry per killed lever with a specific reconsideration condition — not a time horizon.
4. Shipped levers mention the contract update (chapter 01) and the drift metrics (chapter 04) in the "if shipping" line.
5. You did not change a hypothesis between steps 3 and 5.

If all five hold, you have the reflex chapter 05 asks for: *pre-register the hypothesis, decide against it, kill the ones that missed, and write down what would have to be true before reconsidering. The lever that didn't earn its latency doesn't ship — the discipline is what keeps the SLO from being drained by a stack of paper-lift techniques.*

## Common failure modes to watch in your own run

- **Moving the goalpost.** The arm produced +0.03 on long-tail; you quietly said "+0.03 is fine, ship." The pre-registered number was +0.05. Chapter 05 names this explicitly as the workflow step-4 failure.
- **Trading two different metrics.** "Faithfulness dropped −0.4 but answer-relevancy rose +0.2 so net positive, ship." The hypothesis pinned faithfulness; trading faithfulness for answer-relevancy post-hoc is not a trade the user authorised. If both moved, the next hypothesis can pin both — but the current decision stands against the original.
- **Reconsidering with a time horizon, not a condition.** "Revisit HyDE next quarter" is a shelf label. "Reconsider HyDE if the retriever team moves off the instruction-tuned embedder" is an actionable condition — it tells future-you what to watch for.
- **Shipping multiple levers because "the stack is positive."** Lever α shipping is good; stacking β or γ on top because "together they help" compounds latency and failure-mode surface for no pre-registered reason. Chapter 05 explicitly rejects this ("Don't stack levers if only one works").
- **Skipping the contract + readout wiring for shipped levers.** A lever that ships without a drift counter is a lever you will one day discover has been quietly broken for a month. Chapter 05 workflow step 5–6: log it in the contract, wire it into the readout.
- **Treating the "expected decision" section as the point.** The point is the discipline — writing the hypothesis first, deciding against it, documenting the kill condition. An honest write-up that differs from the expected decision on *one* lever (with the chapter-05 reasoning cited) is a pass; a write-up that matches but has no numbered pre-registration is not.
