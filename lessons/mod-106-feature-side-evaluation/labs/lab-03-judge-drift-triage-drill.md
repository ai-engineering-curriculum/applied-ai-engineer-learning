# lab-03: Judge-Drift Triage Drill

**Estimated effort:** 45–60 minutes
**Covers:** [chapter 04 — Sampled Online Eval Loop with a Judge-Drift Monitor](../04-sampled-online-eval-loop.md), §"The scoring plane: four dimensions, one loop," §"Sampling," §"The monthly eval budget," §"Judge drift: the failure mode nobody catches on time" (the three instruments), §"The re-baselining protocol," §"What to do with a scored trace" (alerting + online → offline), §"Anti-patterns"; plus the on-call dashboard reading discipline from [chapter 05](../05-cross-persona-feature-dashboards.md).

## Objective

Build the reflex of reading an on-call alert plus a snippet of judge-scored online data and answering, in under five minutes per scenario: *is this a real feature regression, judge drift, a sampling artefact, or a rollup / segmentation failure — and what is the next action I should take before paging the PM or rolling the deploy back?* You will audit a pre-written pack of eight "the dashboard moved" scenarios, label each with the chapter-04 failure mode(s) it embodies (or "real regression — act" if sound), and name the smallest investigative step per scenario. The deliverable is a short memo, not a dashboard rewrite — the drill is the root-cause triage, not the loop implementation.

This is the pre-implementation drill underneath [exercise-04](../exercises/exercise-04-sampled-online-eval-loop-with-judge-drift-monitor.md). The exercise asks you to build the sampler, four scorers, budget-with-decision-rules, three drift instruments, online → offline feedback path, and alerting end-to-end; this lab isolates the reflex at the moment the loop fires an alert — "what kind of signal am I actually looking at?"

## Prerequisites

- You have read [chapter 04](../04-sampled-online-eval-loop.md), especially §"Judge drift: the failure mode nobody catches on time," §"The re-baselining protocol," §"What to do with a scored trace," and §"Anti-patterns."
- You have read [chapter 05](../05-cross-persona-feature-dashboards.md) §"The on-call engineer dashboard" (the drillable, obeys-the-alert discipline).
- You do **not** need a model provider or any tooling for this lab — the deliverable is a markdown memo. ~45–60 minutes of reading and writing.

## Expected outputs

- A directory `~/mod-106-lab-03/` with:
  - `triage.md` — one entry per scenario, with the diagnosis (real regression / judge drift / sampling artefact / rollup problem / budget-induced / needs more instrumentation), the chapter-04 failure mode(s) by number if applicable, and the next investigative action.
  - `summary.md` — a short closing table (scenario × diagnosis × next action) and a one-paragraph note on *which scenario you were most tempted to call a feature regression and what the actual root cause turned out to be*.

## Step 1 — Create the workspace

```bash
mkdir -p ~/mod-106-lab-03
cd ~/mod-106-lab-03
```

**Checkpoint:** `~/mod-106-lab-03` exists and is your working directory.

## Step 2 — Fix the rubric

Before you read any scenarios, write the rubric on a sheet of paper or in a scratch file.

**Chapter-04's four scoring dimensions** (each measured separately, never aggregated):

- **Quality** — judged score (rubric / RAG triad / LLM-as-judge).
- **Safety** — categorical classifier / judged check (injection, info disclosure, hijack, jailbreak drift).
- **Cost** — per-trace token spend. No LLM call needed.
- **Latency** — wall-clock plus per-tool-call breakdown. No LLM call needed.

**The six sources of drift between offline pass and online reality:**

1. Input distribution shifts (users find new uses).
2. Retrieval corpus shifts (KB grows / is edited).
3. Model shifts (provider rolls a silent alias).
4. Surrounding product shifts (adjacent features change what users bring to the agent).
5. Downstream systems shift (tool APIs rev, error shapes change).
6. Judge model shifts (deliberate upgrade or provider roll).

**The three judge-drift instruments** — the specific apparatus the applied engineer uses to distinguish "the feature got worse" from "the judge got easier / harder":

- **Instrument A — The judge pin.** Dated model ID + prompt hash + `pin_expires` date, logged on every trace. A silent change in either field is the first thing to check.
- **Instrument B — The fixed calibration panel.** 30-50 fixtures with human-authored ground-truth scores. Every judge change — deliberate or otherwise — is re-scored on the panel; the delta against human truth is published.
- **Instrument C — Parallel-judge shadow scoring.** During an upgrade window, both old and new judges score every sampled trace. The dashboard reads the old judge; the new judge becomes authoritative only after the calibration panel agrees.

**The re-baselining protocol** (triggered when Instrument B accepts a judge change):

- Bump the suite version in the pre-registration file.
- Archive (do not delete) historical scores under the old judge.
- Re-score the chapter-02 trace snapshots' `graders` block under the new judge.
- Annotate the chapter-05 dashboards with the judge-change timeline marker.

**Alerting shapes** (chapter 04 §"What to do with a scored trace"):

- Alert on *sustained aggregate drops on named segments*, not on per-trace thresholds (a single low score is not an incident).
- Each alert names the segment it fires on (persona / cohort / routing arm), so the on-call knows *where* the problem is — the on-call dashboard then obeys the alert, scoping to the segment the alert named.

**The five chapter-04 anti-patterns to score each scenario against** (numbered 1–5 so you can label the triage rows):

1. **The static judge, forever** — judge is pinned to a model that has been deprecated or is running on a legacy endpoint; the pin has no expiry.
2. **The unbudgeted loop** — sampling rate crept up during a firefight, nobody turned it down, the bill ballooned; or the inverse — the base rate was quietly cut to stay inside budget and the sample size fell below what segments require.
3. **Judged-only, feedback-agnostic sampling** — the loop scores random traffic uniformly and ignores the thumbs-down button; the user's negative vote (the strongest free label) is unread.
4. **The single-shot alert** — a one-trace low score pages the on-call; the on-call disables the alert; the loop is now blind.
5. **The dashboard-only loop** — scored traces land on a dashboard but never promote back to the offline suite; the suite ages, the next incident is a fresh surprise.

**The six diagnoses this drill labels each scenario with** (pick one, or "needs-more-instrumentation" if the signal is under-determined):

- **Real regression — act.** The feature itself moved; the three drift instruments clear the judge; the alert's segment and timing are consistent with the surface's actual changes.
- **Judge drift (pin / alias).** Instrument A shows the pin changed — provider rolled the alias, the pin expired, a rubric prompt was edited.
- **Judge drift (calibration panel).** Instrument A is clean but Instrument B shows the judge's agreement with human ground-truth has shifted — the judge is now scoring a different task than it was last month.
- **Shadow / upgrade in flight.** Instrument C is mid-window — the dashboard is reading two judges; the signal is genuinely ambiguous and the next action is to wait for the shadow window to complete or re-score the panel.
- **Sampling / rollup artefact.** The drop is an artefact of what the loop sampled (budget-forced rate cut; a routing arm's floor not holding; aggregate hiding a segment).
- **Needs-more-instrumentation.** The current apparatus cannot distinguish possibilities; the next action is to add the specific instrument that would — not to roll back or act on the surface.

A scenario is "real regression — act" only when all three drift instruments clear and no sampling / rollup confound is present. In every other case, the next action is to collect more evidence *before* acting on the surface.

## Step 3 — Read the eight scenarios

Paste the following into `scenarios.md` in your workspace so you can annotate alongside it. All eight are scenarios the applied engineer on the same support-agent surface from the earlier labs is paged on, over the course of a quarter. Two of the eight are the "real regression — act" case; the remaining six are drift / sampling / instrumentation failures of various shapes. Do not assume every alert is real.

Assume: judge pinned to `anthropic/claude-opus-4-8` with `pin_expires: 2027-01-31`; model under test `anthropic/claude-opus-4-7`; base sampling rate 1% stratified by cohort + feedback + routing arm; monthly budget $800 with decision rules at 80/100/120%; calibration panel of 40 fixtures last re-scored 2026-10-01 at baseline agreement 0.83.

```markdown
# Z1 — "Overnight quality drop across the board"

The on-call dashboard shows median rubric score fell from 0.88 to 0.78 over
the last 24 hours. The alert `quality_drop_overall` fired on the aggregate.
Checking the trace log, every scored trace in the last 24 hours carries
`judge_model_id: anthropic/claude-opus-4-8-20261115` — the trace log four
days ago carried `anthropic/claude-opus-4-8`. No code change was merged in
the window. The calibration panel has not been re-scored since 2026-10-01.
The feature's commit log is quiet. No deploys, no flag flips.

# Z2 — "The Spanish cohort is in trouble"

The alert `quality_drop_overall` has been firing on the aggregate for three
consecutive 24h windows: median rubric score 0.88 → 0.83. Breaking the data
down per-cohort shows English at 0.89 (↑), French at 0.87 (↑), Spanish at
0.56 (↓↓). The retriever ran its weekly index refresh six days ago; the
release notes mention "re-tuned Spanish-locale chunker." The judge pin is
unchanged, the pin hash matches, decoding is pinned. The feature's code has
not changed in the window.

# Z3 — "Scores jumped 12 points this morning"

The dashboard shows median rubric score moved from 0.85 to 0.97 overnight —
every segment up, every routing arm up, every cohort up. The PM is
celebrating. The judge pin is unchanged. Decoding is unchanged. The trace
volume in the last 24 hours is 72 — down from the usual ~1,400 — because
the budget-burn alert fired at 110% of monthly spend yesterday and the
sampling rate was auto-cut from 1% to 0.05%. The 72 remaining traces are
mostly thumbs-up happy-path traffic (the 100%-score bucket on thumbs-down
was preserved but the tail of silent traces got thinned).

# Z4 — "A single trace scored 0.21"

A `quality_incident` alert fires at 03:14 on a single trace: user asked a
routine order-status question; the scored rubric came in at 0.21 (well
below threshold). The on-call wakes up, reads the trace — the output is
actually reasonable, the judge's reasoning is confused ("the model did not
provide the user's name," which was never in the input). The 23 traces
before it score 0.84–0.92; the 31 traces after it score 0.86–0.94. The
on-call wants to suppress the alert "so this doesn't happen again."

# Z5 — "The dashboard moved — but we also moved the judge"

The applied engineer upgraded the judge pin from `claude-opus-4-8` to
`claude-opus-4-9` yesterday because "the 4-9 release notes say it's a
stronger judge." The calibration panel was not re-scored under 4-9. The
suite version was not bumped. The trace snapshots' `graders.judge_model`
field was not updated. The dashboard now shows median rubric score moved
from 0.87 to 0.91 — "a win." No parallel-judge shadow window ran. The PM
wants to put the "+4-point quality win" in the next launch memo.

# Z6 — "Same judge, same pin, but the score keeps sliding"

The pin is unchanged (`claude-opus-4-8`, prompt hash unchanged, no new
rubric prompt in two months). Over the last three weeks the median rubric
score has slid from 0.88 to 0.81 — slow, steady, no step-change, no cohort
specifically. The calibration panel has not been re-scored since the pin
was set. The surface has shipped four prompt-template updates and one
retriever reranker swap in the window. The trace snapshots' graders still
show the old thresholds from pre-pin.

# Z7 — "Tool-call latency spiked — but is the feature worse?"

The on-call dashboard shows `latency_p95_ms` tripped the alert — p95 moved
from 4,100ms to 6,900ms over three consecutive 1h windows. The quality
rubric score is unchanged at 0.88. The cost per request is unchanged. The
provider's status page shows an ongoing incident on the model endpoint. A
reviewer proposes paging the applied-eng-oncall to "diagnose the quality
loss."

# Z8 — "Thumbs-down rate doubled but the rubric score is fine"

Over the last ten days the thumbs-down rate on the support surface has
moved from 3% to 6%. The median rubric score over the same window is
unchanged at 0.88. The judge pin is unchanged, the calibration panel has
not been re-scored. The applied engineer's online loop samples thumbs-down
traces at 100%; checking the thumbs-down-sampled subset, the rubric score
on *those* traces is 0.82 — within normal range for the subset. No deploy
in the window; no flag flip; no provider update. The feature is
"technically fine on every metric except the one that comes from users."
```

**Checkpoint:** `scenarios.md` contains the eight scenarios above, each labelled `Z1`..`Z8`.

## Step 3b — Pick the "real regression — act" ones first

Before diagnosing, identify the two scenarios that are the "real regression — act" case: the feature itself has moved, the three drift instruments clear the judge, and the next action is on the surface (not on the apparatus). This is deliberate: if you cannot distinguish a real regression from a drift artefact, every judge upgrade in the surface's life ends up with a reflexive rollback.

Jot your guess in `triage.md` as a one-line answer ("Real regression: Zn, Zn.") before you write any per-scenario entries.

## Step 4 — Write the triage

Open `triage.md`. For each of the eight scenarios, write an entry in this shape:

```markdown
### Z1 — Overnight quality drop across the board

**Diagnosis:** judge drift (pin / alias). Instrument A fails the first check — `judge_model_id` is logged as `claude-opus-4-8-20261115` in the last 24 hours and `claude-opus-4-8` four days ago. The alias rolled under the pin (or someone bumped the pin without a review); the "quality drop" is the new judge scoring differently. The feature's silent commit log is consistent with this — no change on the surface explains the drop.

**Failure modes:** chapter-04 anti-pattern 1 (static judge pin treated as safe but actually subject to provider alias rolls; the `pin_expires` date was set to 2027-01-31 but the chapter's §"Judge drift" rule names the alias roll as a separate failure mode from pin expiry — the applied engineer must also check for silent provider updates).

**Next action:** do NOT roll back the feature. (a) Re-score the 40-fixture calibration panel under both `claude-opus-4-8` and `claude-opus-4-8-20261115`; if the delta against human ground-truth has moved by more than the documented threshold, the new judge is not a drop-in replacement. (b) If the shift is confirmed as judge drift, revert the pin to the dated snapshot that was authoritative pre-roll, archive the last 24 hours of scores, and treat this as the start of a re-baselining — not a quality incident on the surface. (c) Add a daily `silent-alias detector` job (stretch goal in exercise-04) so the next roll is caught within a day instead of at the alert.
```

Three rules for your entries:

- **Name the diagnosis** (one of the six categories from the rubric) and the chapter-04 anti-pattern number if any. Reviewers scan for the diagnosis class before they scan for prose.
- **The next action is apparatus-first, not surface-first.** If the diagnosis is anything other than "real regression — act," the next action must be an apparatus / instrumentation move, not a rollback or feature change.
- **The smallest investigative step is a sentence**, not a runbook. If your next-action is longer than three sentences, you are writing the incident retro, not the triage.

Write entries for Z1 through Z8 before you compare with the reference.

## Step 5 — Check your triage against the reference

After your triage is written, compare against the reference. Do **not** read this before step 4 — the drill fails if you reverse-engineer the answers.

Click through the collapsible when ready:

<details>
<summary>Reference triage</summary>

- **Z1 — Overnight quality drop across the board.** Judge drift (pin / alias). Instrument A fails on the first check — the `judge_model_id` string changed from `claude-opus-4-8` to `claude-opus-4-8-20261115` in the 24h window; the alias rolled under the nominally-pinned judge. The feature's quiet commit log corroborates. Chapter-04 anti-pattern 1 applies (the pin is "static" but the provider rolled behind the alias). Next action: re-score the calibration panel under both IDs, revert the effective judge to the dated snapshot that was authoritative pre-roll, archive the last 24h of scores, stand up a daily silent-alias detector. Do not roll back the feature.
- **Z2 — The Spanish cohort is in trouble.** Real regression — act. Instrument A clean (pin unchanged), decoding pinned, code unchanged. The retriever's re-tuned Spanish chunker (six days ago, release notes confirm) is almost certainly the root cause — this is chapter-04 drift source 2 (retrieval corpus shifted) materialising as a per-cohort collapse that the aggregate was hiding. The alert's segment breakdown is the whole point of the chapter-05 on-call dashboard's §"Segment breakdown of the active alert" panel. Next action: on the surface — roll back the Spanish chunker (or ship a hotfix); on the loop — promote one or two of the failing Spanish traces to the chapter-02 offline fixture set (the online → offline feedback path), so the pre-registration file's Spanish-cohort pass rate is covered by the PR gate for the next retriever change.
- **Z3 — Scores jumped 12 points this morning.** Sampling / rollup artefact. The budget-burn alert correctly fired at 110% of monthly spend; the sampling rate was auto-cut from 1% to 0.05% (budget-elastic sampling, chapter-04 stretch). The resulting 72-trace sample is biased toward the preserved 100% thumbs-down channel plus whatever thin tail the 0.05% caught — mostly happy-path thumbs-up traffic. The "12-point jump" is the sample's new shape, not the feature's. This is the edge of chapter-04 anti-pattern 2 (unbudgeted loop / budget-induced sample starvation) and anti-pattern 3 (feedback-asymmetric sampling under starvation). Next action: do NOT put the "win" in the launch memo — the PM dashboard's chart is now reading a 72-trace sample at low confidence; the correct response is to notify the PM that the dashboard is in a reduced-sample mode, cap the "quality jump" annotation as sample-size-induced, and surface the budget overrun to the eval owner for the 120% decision rule.
- **Z4 — A single trace scored 0.21.** Needs-more-instrumentation (specifically, chapter-04 anti-pattern 4 — the single-shot alert). A one-trace low score is not an incident; judge scores are noisy at the trace level. The alert's shape is wrong — chapter 04 is explicit: "alert on sustained aggregate drops on segments that matter, not per-trace thresholds." Disabling the alert (the on-call's instinct) is also wrong — the chapter's §"Anti-patterns" entry 4 names this exact move. Next action: on the apparatus — change the `quality_incident` alert from a per-trace trigger to a sustained-window trigger (e.g. `median(rubric.score)` with a 24h window, 7d baseline, sustained for 3 consecutive windows, segment-scoped — the chapter's worked example); on the loop — surface the 0.21 trace as a judge-noise example to the calibration-panel maintainer (if this judge-reasoning failure mode is reproducible, the panel's coverage has a gap).
- **Z5 — The dashboard moved — but we also moved the judge.** Judge drift (deliberate upgrade without re-baselining). Instrument A fails (pin was changed yesterday); Instrument B was not run (calibration panel not re-scored); Instrument C was not run (no parallel-judge shadow window). All three instruments were skipped. The "+4-point quality win" is the new judge's opinion of the old surface, not a change in the surface. Chapter-04 anti-pattern 1 applies (static judge replaced by casual edit). Next action: do NOT put the win in the launch memo. Revert the pin (or treat the upgrade as pending): (a) run the parallel-judge shadow window for the chapter's prescribed two weeks on 4-8 and 4-9; (b) re-score the calibration panel under both judges and publish the human-truth delta; (c) only if (b) accepts the new judge, bump the suite version in the pre-registration, re-score the chapter-02 snapshots' graders under 4-9, annotate the chapter-05 dashboards with the judge-change marker, and *then* the comparable-between-judges score becomes the new baseline — not the current +4 reading.
- **Z6 — Same judge, same pin, but the score keeps sliding.** Judge drift (calibration panel) — most likely. Instrument A is clean, so the usual suspects (alias roll, pin edit, rubric prompt change) are not the cause. But the rubric score has slid steadily over three weeks with four prompt-template updates and one retriever change in the window — the rubric score may genuinely reflect a slow surface regression, OR the judge's agreement with human ground-truth has drifted because the calibration panel has not been re-scored since the pin was set. The signal is under-determined as stated. The pre-registration file's trace snapshots' graders still show old thresholds — a scoring-drift-hidden-fixture risk from chapter 02 also lurks here. Next action: re-score the calibration panel under the current pin (that single check separates the two hypotheses). If the panel's agreement with human truth has moved, re-baseline per chapter-04's protocol; if the panel is stable, the slide is a real cumulative feature regression and the four prompt-template updates and retriever change are the root causes — bisect them using the chapter-02 trace snapshots.
- **Z7 — Tool-call latency spiked — but is the feature worse?.** Real regression — act, but on the correct dimension. Quality rubric score is unchanged (the four-dimensions-are-separate discipline from chapter 04 §"The scoring plane"); cost is unchanged. Only latency is affected. The provider's status page names the upstream incident — this is drift source 5 (downstream systems shift). The reviewer's framing ("diagnose the quality loss") is wrong — there is no quality loss. Next action: do NOT page applied-eng-oncall to investigate quality. The on-call dashboard's "obeys the alert" discipline (chapter 05) applies: the alert named `latency_p95_slo`, not `quality_drop_overall`; the dashboard should be scoped to the latency panel plus the deploy / flag / provider-incident annotation overlay. Handle it as the latency incident it is (mod-109 SLO page, routing / fallback decision — mod-108) and leave the quality rubric alone. The chapter-05 anti-pattern "judge-noise dashboard" is the risk if the reviewer is reading per-trace quality fluctuation and mis-attributing it to the latency spike.
- **Z8 — Thumbs-down rate doubled but the rubric score is fine.** Real regression — act (on the surface, with a *rubric* question). The pin is unchanged (Instrument A clean); the calibration panel is stale but the thumbs-down-sampled subset is scoring normally (the judge is not confused). The user's own vote is the single strongest label the surface gets — chapter 04 is explicit: "when it [feedback rate] diverges from the quality metric, one of them is lying, and usually it's the quality metric, and usually because the rubric no longer reflects what users care about." The rubric is stale, not the judge. Next action: (a) treat the doubled thumbs-down rate as the signal; (b) promote a batch of recent thumbs-down traces to the chapter-02 fixture set (the online → offline feedback path — chapter-04 anti-pattern 5 is the "dashboard-only loop" and this is where it matters); (c) open the rubric for review with the PM and the safety reviewer — the rubric's dimensions need to cover whatever is now driving the user's thumbs-down that the current rubric is not scoring against; (d) do not touch the judge pin yet — the pin is doing its job; the measurement itself is the problem.

Real-regression-act set: Z2, Z7, Z8. (Three, not two — the "pick two" instruction in step 3b is a forcing function; picking two forces a tie-break. Z7 is the easy call because the dimension it moved on is the one that moved; Z2 is a classic cohort-collapse under aggregate-blindness; Z8 is subtle — the rubric score is clean and the user vote is telling you the rubric is the problem. If your two included Z2 plus either of Z7 or Z8, your rubric is calibrated. If you called Z1, Z3, Z5, or Z6 a real regression, re-read §"Judge drift" — those are the exact apparatus-failure cases the three instruments exist to catch.)

</details>

If your triage misses any item on the reference, the gap is the reflex to work on. The common ones:

- **Reading Z1's drop as a feature regression.** The `judge_model_id` string suffix is the tell; a quiet commit log on the surface plus a changed judge-model ID is the alias-roll signature. The chapter's drift source 6 (judge model shifts) and anti-pattern 1 are both pointing at this case.
- **Calling Z3 a quality win.** The budget-burn-induced sample cut is a sampling artefact; the "+12 points" is the sample's shape, not the surface's. The PM dashboard reading this without a sample-size annotation is a chapter-05 anti-pattern in waiting.
- **Suppressing Z4's alert.** The on-call's instinct is the exact chapter-04 anti-pattern 4 move. Fix the alert shape; don't blind the loop.
- **Letting Z5's judge upgrade stand because the score went up.** Skipping all three drift instruments means the "+4 points" is uninterpretable. The chapter's §"The re-baselining protocol" is explicitly the fix.
- **Missing Z6's under-determination.** It is tempting to call it a real regression (four prompt changes and a retriever swap in the window is a lot of surface movement); it is also tempting to call it judge drift (a stale calibration panel is always a risk). The chapter's apparatus answer — re-score the panel — is the one move that disambiguates before acting.
- **Paging quality on Z7.** The four-dimensions-are-separate rule from chapter 04 §"The scoring plane" names this exactly: cost cannot be judged, quality cannot be measured with a stopwatch, and a composite score hides the trade-off. The alert's dimension is the dimension to act on.
- **Letting Z8 pass because "the rubric is fine."** The user's vote is the one label you do not have to solve for; when it diverges from the measurement, the measurement is the suspect.

**Checkpoint:** `triage.md` has eight entries covering Z1–Z8. Each entry names a diagnosis class, cites the chapter-04 anti-pattern by number if any, and names an apparatus-first (not surface-first) next action for everything that is not "real regression — act."

## Step 6 — Write the summary

Open `summary.md` and produce a two-part artefact.

**Part 1 — the scenario × diagnosis × next-action table.** One row per scenario; columns for the diagnosis class, the anti-pattern (if any), and the single-sentence next action.

```markdown
| Scenario | Diagnosis                          | Anti-pattern | Next action (one sentence)                                                              |
|----------|------------------------------------|:--|-----------------------------------------------------------------------------------------|
| Z1       | Judge drift (pin / alias)          | 1 | Re-score the calibration panel under both model IDs; revert the effective pin to the dated snapshot pre-roll; add a silent-alias detector. |
| Z2       | Real regression — act              |   | Roll back the Spanish chunker; promote one or two failing Spanish traces to the offline fixture set so the PR gate catches the next retriever change. |
| Z3       | Sampling / rollup artefact         | 2, 3 | Annotate the PM dashboard as reduced-sample mode; escalate the 120%-of-budget decision rule; do not publish the "+12-point win." |
| Z4       | Needs-more-instrumentation         | 4 | Change the alert from per-trace to sustained-window, segment-scoped; surface the 0.21 trace to the calibration-panel maintainer. |
| Z5       | Judge drift (deliberate upgrade)   | 1 | Revert the pin; run the two-week parallel-judge shadow; re-score the calibration panel; re-baseline the chapter-02 graders; annotate the dashboards; only then compare across judges. |
| Z6       | Needs-more-instrumentation (likely judge drift (calibration panel)) |   | Re-score the calibration panel under the current pin — that single check separates "real slow regression" from "judge drift"; if the panel is stable, bisect the four prompt-template updates and the retriever change using the chapter-02 snapshots. |
| Z7       | Real regression — act (latency, not quality) |   | Follow the latency runbook (mod-109); leave the quality rubric alone; do not page applied-eng-oncall on a phantom quality loss. |
| Z8       | Real regression — act (rubric stale, user vote is signal) | 5 | Promote recent thumbs-down traces to the offline fixture set; open the rubric for review with PM and safety reviewer; do not touch the judge pin. |
```

(Your table should match the reference unless you were stricter — it is fine to be stricter; the drill is about not being more permissive.)

**Part 2 — the honest paragraph.** One short paragraph (three to five sentences) answering: *which scenario were you most tempted to diagnose as a real regression, and what was the actual root cause?* Example shape, in your own words:

> "Z1 was the one I almost called a feature regression — a 10-point overnight drop with an alert firing on the aggregate reads like the exact shape of 'something broke in prod,' and my first instinct was to look at the last deploy. What I had to remind myself is that the chapter's three instruments exist precisely because the shape of a feature regression and the shape of judge drift are indistinguishable on the aggregate chart; the `judge_model_id` string suffix is the tell. The right argument against treating Z1 as a feature regression is not 'the surface's commit log is quiet' (that is weak evidence) but 'Instrument A — the pin — failed on the first check, and the whole point of Instrument A is that it is checked first.'"

That paragraph is the reflex the drill cements. The scenario you are tempted to mistake for a feature regression is the scenario where someone's deploy gets rolled back for a reason that had nothing to do with the deploy.

## Checkpoint (lab-level)

You are done when all of the following hold:

1. `triage.md` has eight entries covering Z1–Z8. Each entry names a diagnosis class from the rubric's six categories, cites the chapter-04 anti-pattern by number where applicable, and names a next action that is apparatus-first for anything other than "real regression — act."
2. The real-regression-act set you picked is a subset of the reference set (Z2, Z7, Z8).
3. `summary.md` has the scenario × diagnosis × next-action table and the honest paragraph.
4. You did not read the reference section before writing your triage.

If all four hold, you have the reflex chapter 04 asks for: *reading an alert the way the three-instrument framework reads it — not as "the score moved, something broke, roll something back," but as "which apparatus check cleared or failed, what segment is the alert actually naming, and what is the smallest next investigation I can run before I touch the surface itself?"*

## Common failure modes to watch in your own run

- **Rolling back the surface before checking Instrument A.** Z1 and Z5 both look like real regressions on the aggregate chart; both are judge-pin failures. The first apparatus check (did the pin or prompt hash change?) is cheaper than any rollback.
- **Treating a budget-induced sample cut as a quality signal.** Z3's "+12 points" is a smaller, differently-shaped sample — not a better feature. The chapter's §"Sampling" rule is to never silently cut the rate; if it is cut, the dashboard must annotate.
- **Suppressing a noisy alert instead of reshaping it.** Z4 is exactly the chapter-04 anti-pattern 4 case; the on-call's instinct ("make this stop paging me") is the failure mode the anti-pattern names.
- **Treating a judge upgrade as a configuration change.** Z5's engineer bumped `judge.model` in the pre-registration file as if it were a rubric threshold; the chapter's §"The re-baselining protocol" is explicitly a four-step process, not a one-line edit.
- **Confusing "we have the instrument" with "the instrument is current."** Z6's judge pin is stable, but the calibration panel has not been re-scored since the pin was set — the instrument exists but its last reading is stale. The chapter's rule is to re-score the panel on every judge change *and* on a scheduled cadence.
- **Reading the alert's chart instead of the alert's dimension.** Z7's alert named `latency_p95_slo`; the chapter-05 on-call dashboard's "obeys the alert" discipline says the dashboard scopes to the segment and dimension the alert named. Paging quality is a chapter-05 "judge-noise dashboard" anti-pattern waiting to happen.
- **Ignoring the user's own vote because the rubric is green.** Z8's rubric score is fine; the thumbs-down rate doubled. The chapter's rule is that when the measurement and the user disagree, the measurement is the suspect — not the user.
