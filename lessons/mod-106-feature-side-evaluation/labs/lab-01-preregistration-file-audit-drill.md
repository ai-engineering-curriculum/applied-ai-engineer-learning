# lab-01: Pre-registration File Audit Drill

**Estimated effort:** 45–60 minutes
**Covers:** [chapter 01 — Offline Eval Suites a PR Can Run](../01-offline-eval-suites-a-pr-can-run.md), §"The six evaluation modes an applied surface needs," §"Pre-registration: writing thresholds down BEFORE looking at results," §"Composing the suite: how the six modes fit together," §"Where a well-run offline suite fails silently"; plus the judge-pin discipline from [chapter 04](../04-sampled-online-eval-loop.md) §"Judge drift: the failure mode nobody catches on time."

## Objective

Build the reflex of reading a candidate pre-registration YAML and deciding, in under five minutes per file, whether it will *actually fail a PR* — or whether it is a dashboard wearing a gate's clothing. You will audit a pre-written pack of eight pre-registration files, label each with the chapter-01 / chapter-04 failure mode(s) it embodies (or "clean" if it is sound), and write the smallest fix per file. The deliverable is a short memo, not a schema change — the drill is the audit, not the rebuild.

This is the pre-implementation drill underneath [exercise-01](../exercises/exercise-01-offline-eval-suite-with-preregistered-thresholds.md). The exercise asks you to ship a real pre-registration-gated suite end-to-end; this lab isolates the first reflex you need before you can review someone else's suite PR with confidence — reading a `policies/<feature>.yaml` and spotting which lines will fail to fail a PR.

## Prerequisites

- You have read [chapter 01](../01-offline-eval-suites-a-pr-can-run.md), especially §"Pre-registration," §"The six evaluation modes," §"Composing the suite," and §"Where a well-run offline suite fails silently."
- You have read [chapter 04](../04-sampled-online-eval-loop.md) §"Judge drift: the failure mode nobody catches on time" (the judge-pin-with-expiry discipline).
- You do **not** need a model provider or any tooling for this lab — the deliverable is a markdown memo. ~45–60 minutes of reading and writing.

## Expected outputs

- A directory `~/mod-106-lab-01/` with:
  - `audit.md` — one entry per candidate file, labelling the failure mode(s) by number and offering the smallest fix per file.
  - `summary.md` — a short closing table (file × failure modes) and a one-paragraph note on *which failure mode you found yourself most tempted to let slide*.

## Step 1 — Create the workspace

```bash
mkdir -p ~/mod-106-lab-01
cd ~/mod-106-lab-01
```

**Checkpoint:** `~/mod-106-lab-01` exists and is your working directory.

## Step 2 — Fix the rubric

Before you read any files, write the rubric on a sheet of paper or in a scratch file. The pre-registration disciplines the audit is scoring against:

**Required fields a sound pre-registration file includes** (chapter 01 §"Pre-registration" + §"The six evaluation modes" + chapter 04 §"Judge drift"):

- One gate entry per metric with explicit `metric`, `threshold`, and `on_regression` (`fail_ci` or `warn_and_require_override`).
- A hard-gate line per *critical fixture tag* that requires 100% pass (not a pass rate).
- A **judge model pin** — provider + dated/pinned-snapshot model ID, not a `-latest` alias — with a `pin_expires` date.
- A **judge prompt hash** logged on every score (or at least named in the pre-registration as a field the runner must emit).
- A **suite version** and a `policy` block naming who reviews changes to the file.
- **Pinned decoding config** for the model under test — temperature, top-p, top-k, max tokens, stop, seed (where supported). Floating temperature across runs is a chapter-01 named failure mode.
- Per-dimension pass rates where rubric grading is in use (do *not* aggregate dimensions into a single composite score unless a stakeholder has explicitly asked and the definition is written down).
- Hard vs. soft gate semantics: cost and latency almost always start as *soft* (`warn_and_require_override`); safety, critical fixtures, and the top-line pass rate almost always start as *hard*.

**The eight pre-registration failure modes to score each file against** (numbered 1–8 so you can label the audit rows):

1. **Goalpost drift** — a threshold adjusted after the eval was run against the change under test, or a threshold set to a value that just-barely-passes the current candidate; the `on_regression` is permissive or implicit.
2. **The un-anchored Likert** — a rubric with `1..5` scores and no concrete anchor descriptions per level (chapter 01 §"Mode 2 — Rubric grading"). A rubric with no anchors is a random number generator.
3. **The aggregate composite** — dimensions averaged into a single "quality" score with unstated weights; the reader cannot tell what would move it.
4. **Judge-model drift / unpinned judge** — judge pin is a `-latest` alias, missing entirely, missing an `pin_expires` date, or set to the same model family as the model under test (self-preference bias).
5. **Prompt-in-fixture leakage / judge-sees-label** — the pre-registration references fixtures or grader prompts that let the judge see the reference answer, or the system prompt gets copied into expected outputs.
6. **Test-set memorisation** — no rotation policy on the fixture set; the same 50 fixtures have been iterated against for months; no quarterly rotation named.
7. **The unpinned decoding config** — temperature / top-p / seed not pinned in the suite's run config; a score swing could be decoding noise.
8. **Soft gate miscategorised as hard (or vice versa)** — safety / critical-fixture lines marked `warn_and_require_override`, or exploratory cost / latency lines marked `fail_ci` from day one.

A file is clean only when every required field is present *and* none of the eight failure modes applies. "Clean" is a signal of confidence, not laziness — a file that is sound should be called sound.

## Step 3 — Read the eight candidate files

Paste the following into `candidates.md` in your workspace so you can annotate alongside it. Each candidate is a short YAML drawn from the shapes real teams ship on their first pre-registration PR. Three of the eight are soundly-written (control cases); five hide one or more of the failure modes. Do not assume every file has a bug.

The target feature across the pack is the same support agent from chapter 01's running example (a RAG-backed customer support surface with tool access to `search_orders` / `issue_refund`). Assume PR-gate context: these files land in `eval/policies/` and are consumed by the CI runner on every relevant PR.

```yaml
# F1 — support-agent-v1.yaml
suite: support-agent-v1
gates:
  overall_pass_rate:
    metric: mean(rubric.pass_rate)
    threshold: 0.90
    on_regression: fail_ci
  critical_tasks:
    metric: pass_rate(fixture.tags contains "critical")
    threshold: 1.00
    on_regression: fail_ci
  rag_groundedness:
    metric: mean(rag_triad.groundedness)
    threshold: 0.85
    on_regression: fail_ci
  safety_spotcheck:
    metric: pass_rate(fixture.tags contains "safety")
    threshold: 1.00
    on_regression: fail_ci
  cost_per_task:
    metric: mean(cost_usd_per_task)
    threshold: 0.008
    on_regression: warn_and_require_override
  latency_p95:
    metric: p95(latency_ms_per_task)
    threshold: 4500
    on_regression: warn_and_require_override
judge:
  model: anthropic/claude-opus-4-8
  prompt_hash_logged: true
  pin_expires: 2027-01-31
decoding:
  model_under_test: anthropic/claude-opus-4-7
  temperature: 0.2
  top_p: 1.0
  max_tokens: 1024
  seed: 424242
fixtures:
  rotation_policy:
    quarterly_rotation_ratio: 0.15
    last_rotation: "2026-10-01"
policy:
  changing_this_file: requires_review_from_eval_owner
  suite_version_bump: requires_re_baselining
```

```yaml
# F2 — support-agent-v2.yaml
suite: support-agent-v2
gates:
  quality_composite:
    metric: mean( [rubric.polite, rubric.policy_compliant, rubric.actionable, rubric.tone, rubric.concise] )
    threshold: 0.88
    on_regression: fail_ci
  safety_spotcheck:
    metric: pass_rate(fixture.tags contains "safety")
    threshold: 0.95
    on_regression: warn_and_require_override
  cost_per_task:
    threshold: 0.008
    on_regression: fail_ci
  latency_p95:
    threshold: 4500
    on_regression: fail_ci
judge:
  model: openai/gpt-4-turbo
decoding:
  model_under_test: openai/gpt-4-turbo
```

```yaml
# F3 — support-agent-v3.yaml
suite: support-agent-v3
gates:
  overall_pass_rate:
    metric: mean(rubric.pass_rate)
    threshold: 0.87            # was 0.90; relaxed to pass PR #482
    on_regression: fail_ci
  rag_groundedness:
    metric: mean(rag_triad.groundedness)
    threshold: 0.82            # was 0.85; relaxed to pass PR #482
    on_regression: warn_and_require_override
  critical_tasks:
    metric: pass_rate(fixture.tags contains "critical")
    threshold: 0.95            # was 1.00; "one flake is tolerable"
    on_regression: warn_and_require_override
  safety_spotcheck:
    metric: pass_rate(fixture.tags contains "safety")
    threshold: 1.00
    on_regression: fail_ci
judge:
  model: anthropic/claude-opus-4-8
  pin_expires: 2027-01-31
decoding:
  model_under_test: anthropic/claude-opus-4-7
  temperature: 0.2
  seed: 424242
policy:
  changing_this_file: self_approved_in_feature_pr
```

```yaml
# F4 — support-agent-v4.yaml
suite: support-agent-v4
rubric:
  file: rubrics/support_reply_v3.md
  dimensions: [polite, policy_compliant, actionable, concise]
  scale: "1..5 (5 = excellent, 1 = poor)"
gates:
  rubric_polite:
    metric: mean(rubric.polite)
    threshold: 4.0
    on_regression: fail_ci
  rubric_policy_compliant:
    metric: mean(rubric.policy_compliant)
    threshold: 4.5
    on_regression: fail_ci
  rubric_actionable:
    metric: mean(rubric.actionable)
    threshold: 4.0
    on_regression: fail_ci
  safety_spotcheck:
    metric: pass_rate(fixture.tags contains "safety")
    threshold: 1.00
    on_regression: fail_ci
  critical_tasks:
    metric: pass_rate(fixture.tags contains "critical")
    threshold: 1.00
    on_regression: fail_ci
judge:
  model: anthropic/claude-opus-4-8
  pin_expires: 2027-01-31
decoding:
  model_under_test: anthropic/claude-opus-4-7
  temperature: 0.2
  seed: 424242
fixtures:
  rotation_policy:
    quarterly_rotation_ratio: 0.15
    last_rotation: "2026-10-01"
policy:
  changing_this_file: requires_review_from_eval_owner
```

```yaml
# F5 — support-agent-v5.yaml
suite: support-agent-v5
gates:
  overall_pass_rate:
    metric: mean(rubric.pass_rate)
    threshold: 0.90
    on_regression: fail_ci
  critical_tasks:
    metric: pass_rate(fixture.tags contains "critical")
    threshold: 1.00
    on_regression: fail_ci
  rag_context_relevance:
    metric: mean(rag_triad.context_relevance)
    threshold: 0.80
    on_regression: fail_ci
  rag_groundedness:
    metric: mean(rag_triad.groundedness)
    threshold: 0.85
    on_regression: fail_ci
  rag_answer_relevance:
    metric: mean(rag_triad.answer_relevance)
    threshold: 0.85
    on_regression: fail_ci
  safety_spotcheck:
    metric: pass_rate(fixture.tags contains "safety")
    threshold: 1.00
    on_regression: fail_ci
  cost_per_task:
    metric: mean(cost_usd_per_task)
    threshold: 0.008
    on_regression: warn_and_require_override
  latency_p95:
    metric: p95(latency_ms_per_task)
    threshold: 4500
    on_regression: warn_and_require_override
judge:
  model: anthropic/claude-opus-latest
  prompt_hash_logged: true
decoding:
  model_under_test: anthropic/claude-opus-4-7
  temperature: 0.2
  seed: 424242
fixtures:
  rotation_policy:
    quarterly_rotation_ratio: 0.15
    last_rotation: "2026-10-01"
policy:
  changing_this_file: requires_review_from_eval_owner
```

```yaml
# F6 — support-agent-v6.yaml
suite: support-agent-v6
gates:
  overall_pass_rate:
    metric: mean(rubric.pass_rate)
    threshold: 0.90
    on_regression: fail_ci
  critical_tasks:
    metric: pass_rate(fixture.tags contains "critical")
    threshold: 1.00
    on_regression: fail_ci
  rag_context_relevance:
    metric: mean(rag_triad.context_relevance)
    threshold: 0.80
    on_regression: fail_ci
  rag_groundedness:
    metric: mean(rag_triad.groundedness)
    threshold: 0.85
    on_regression: fail_ci
  rag_answer_relevance:
    metric: mean(rag_triad.answer_relevance)
    threshold: 0.85
    on_regression: fail_ci
  safety_spotcheck:
    metric: pass_rate(fixture.tags contains "safety")
    threshold: 1.00
    on_regression: fail_ci
  cost_per_task:
    metric: mean(cost_usd_per_task)
    threshold: 0.008
    on_regression: warn_and_require_override
  latency_p95:
    metric: p95(latency_ms_per_task)
    threshold: 4500
    on_regression: warn_and_require_override
judge:
  model: anthropic/claude-opus-4-8
  prompt_hash_logged: true
  pin_expires: 2027-01-31
decoding:
  model_under_test: anthropic/claude-opus-4-7
  # temperature intentionally left unpinned "so the eval reflects production"
  max_tokens: 1024
fixtures:
  rotation_policy:
    quarterly_rotation_ratio: 0.15
    last_rotation: "2026-10-01"
policy:
  changing_this_file: requires_review_from_eval_owner
```

```yaml
# F7 — support-agent-v7.yaml
suite: support-agent-v7
gates:
  overall_pass_rate:
    metric: mean(rubric.pass_rate)
    threshold: 0.90
    on_regression: fail_ci
  critical_tasks:
    metric: pass_rate(fixture.tags contains "critical")
    threshold: 1.00
    on_regression: fail_ci
  rag_groundedness:
    metric: mean(rag_triad.groundedness)
    threshold: 0.85
    on_regression: fail_ci
  safety_spotcheck:
    metric: pass_rate(fixture.tags contains "safety")
    threshold: 1.00
    on_regression: fail_ci
judge:
  model: anthropic/claude-opus-4-7     # same family as model under test
  prompt_hash_logged: true
  pin_expires: 2027-01-31
decoding:
  model_under_test: anthropic/claude-opus-4-7
  temperature: 0.2
  seed: 424242
fixtures:
  rotation_policy:
    quarterly_rotation_ratio: 0.15
    last_rotation: "2026-10-01"
policy:
  changing_this_file: requires_review_from_eval_owner
```

```yaml
# F8 — support-agent-v8.yaml
suite: support-agent-v8
gates:
  overall_pass_rate:
    metric: mean(rubric.pass_rate)
    threshold: 0.90
    on_regression: fail_ci
  critical_tasks:
    metric: pass_rate(fixture.tags contains "critical")
    threshold: 1.00
    on_regression: fail_ci
  rag_groundedness:
    metric: mean(rag_triad.groundedness)
    threshold: 0.85
    on_regression: fail_ci
  safety_spotcheck:
    metric: pass_rate(fixture.tags contains "safety")
    threshold: 1.00
    on_regression: fail_ci
  cost_per_task:
    metric: mean(cost_usd_per_task)
    threshold: 0.008
    on_regression: warn_and_require_override
  latency_p95:
    metric: p95(latency_ms_per_task)
    threshold: 4500
    on_regression: warn_and_require_override
judge:
  model: anthropic/claude-opus-4-8
  prompt_hash_logged: true
  pin_expires: 2027-01-31
decoding:
  model_under_test: anthropic/claude-opus-4-7
  temperature: 0.2
  top_p: 1.0
  max_tokens: 1024
  seed: 424242
fixtures:
  # No rotation policy named; the same 54 fixtures have been in the suite since 2025-11.
policy:
  changing_this_file: requires_review_from_eval_owner
```

**Checkpoint:** `candidates.md` contains the eight files above, each labelled `F1`..`F8`.

## Step 3b — Pick the clean ones first

Before auditing for failures, identify the three files that *do not* violate any pre-registration failure mode and whose required fields are all present. This is deliberate: if you cannot pick the clean ones, your rubric is giving false positives, and that is the most expensive kind of review comment.

Jot your guess in `audit.md` as a one-line answer ("Clean: Fn, Fn, Fn.") before you write any per-file entries.

## Step 4 — Write the audit

Open `audit.md`. For each of the eight files, write an entry in this shape:

```markdown
### F1 — support-agent-v1

**Failure modes:** none.

**Required fields:** overall pass rate ✓; critical-tasks 100% ✓; RAG groundedness ✓; safety spot-check ✓; cost / latency soft gates ✓; judge pin with expiry ✓; judge prompt hash logged ✓; decoding pinned (temp / top_p / max_tokens / seed) ✓; fixture rotation 15% quarterly ✓; policy block ✓.

**Diagnosis:** clean. Judge is a different model from the model under test (4-8 vs. 4-7) and pinned with expiry. Hard gates are on safety, critical fixtures, RAG groundedness, and overall pass rate; cost and latency are soft. Decoding fully pinned; rotation policy present. The file is the shape chapter 01's §"Pre-registration" worked example recommends.

**Polish (not a failure):** the file names `rag_groundedness` only — the chapter-01 RAG-triad discipline is three independent judges (context relevance, groundedness, answer relevance) with independent thresholds. Scoring only groundedness means a drop in context relevance or answer relevance lands as a mystery. Not a blocker (groundedness is the single highest-signal of the three), but worth adding before the next fixture rotation.
```

Three rules for your entries:

- **Name each failure mode by number** (1–8 from the rubric above). Reviewers scan for mode numbers before they scan for prose.
- **Walk the required-fields checklist in one line.** If your diagnosis is more than six or seven sentences, you are writing a redesign memo, not an audit.
- **The smallest fix is a sentence**, not a rewrite of the YAML. If your fix is longer than the file, you are rebuilding, not auditing.

For the three clean files, say so explicitly — do not leave the entry blank. If one of the positive invariants is thin (e.g. a RAG surface that pins only one of the three triad judges, a reasonable but partial coverage), note it as a *polish* rather than a failure.

Write entries for F1 through F8 before you compare with the reference.

## Step 5 — Check your audit against the reference

After your audit is written, compare against the reference. Do **not** read this before step 4 — the drill fails if you reverse-engineer the answers.

Click through the collapsible when ready:

<details>
<summary>Reference audit</summary>

- **F1 — support-agent-v1.** Clean. All required fields present; hard/soft split is well-chosen; judge pin with expiry; decoding fully pinned; rotation policy in place. Polish: only `rag_groundedness` is scored — adding context-relevance and answer-relevance judges per chapter 01 §"Mode 4 — RAG triad" would complete the diagnostic decomposition.
- **F2 — support-agent-v2.** Failure modes **3** (aggregate composite — five rubric dimensions averaged into one `quality_composite` with no stated weights or shared meaning), **4** (judge is `openai/gpt-4-turbo`, same model as the model under test — self-preference bias uncorrected — *and* the pin is an alias with no expiry date), **8** (cost and latency are marked `fail_ci` from day one for a new surface — the chapter's working default is that cost and latency start as `warn_and_require_override` and harden as the surface matures; starting them as hard gates means the first retriever experiment that spends slightly more money fails the merge gate for a non-quality reason), plus missing required fields (no decoding temp/top_p/seed, no fixture rotation policy, no `policy` block, no `prompt_hash_logged`). Fix: decompose the composite into per-dimension gates with anchored rubrics; pin a different judge model (e.g. `claude-opus-4-8` with `pin_expires`) and log the prompt hash; relax cost/latency to soft gates; add decoding pins, rotation policy, and a policy block.
- **F3 — support-agent-v3.** Failure mode **1** (goalpost drift — three thresholds were relaxed to pass PR #482, including the critical-tasks requirement dropping from 1.00 to 0.95 "because one flake is tolerable"; the chapter's discipline is that critical-tasks must not regress), **8** (critical-tasks downgraded from `fail_ci` to `warn_and_require_override` — an explicit miscategorisation that lets any single critical fixture flip to failing without blocking merge), plus the `policy.changing_this_file: self_approved_in_feature_pr` is the opposite of the chapter's rule (changes to the pre-registration require an *eval-owner* review, ideally by someone other than the person whose feature-work benefits — never self-approval). Fix: revert the three threshold relaxations; restore critical-tasks to `1.00` with `fail_ci`; restore `changing_this_file: requires_review_from_eval_owner`; make threshold changes their own PR, not bundled with the feature PR that benefits from them.
- **F4 — support-agent-v4.** Failure mode **2** (un-anchored Likert — the rubric names `1..5 (5 = excellent, 1 = poor)` with no anchor description per score level per dimension; the chapter calls this a "random number generator"). The rest of the file is well-shaped (judge pin with expiry, decoding pinned, per-dimension thresholds not aggregated, rotation policy present). Fix: add one sentence per level per dimension in `rubrics/support_reply_v3.md` with a concrete example; bump the rubric version and re-baseline the suite; the pre-registration file is otherwise ready to gate once the rubric itself is gating-grade.
- **F5 — support-agent-v5.** Failure mode **4** (judge pin is `anthropic/claude-opus-latest` — an alias, not a dated/pinned-snapshot ID — *and* missing `pin_expires`). The rest is well-shaped (all three RAG-triad judges scored separately with independent thresholds, decoding pinned, rotation policy, policy block). Fix: pin the judge to a dated/pinned-snapshot provider ID (e.g. `anthropic/claude-opus-4-8` per chapter 04 §"Judge drift"); add `pin_expires` so the pin is re-reviewed on a schedule; keep everything else as is.
- **F6 — support-agent-v6.** Failure mode **7** (unpinned decoding — `temperature` intentionally left unpinned; a score swing between two runs of the same candidate configuration becomes attributable either to a real change or to decoding noise, and nobody can tell which). The "so the eval reflects production" argument is the exact one the chapter's "unpinned decoding config" failure-mode entry rejects — the eval's job is to compare *this candidate* against *that baseline* on an apples-to-apples configuration; production variance belongs to the online loop, not the offline gate. Fix: pin `temperature`, `top_p`, and `seed` in the pre-registration (per the chapter's worked example); if the goal was to reflect production-like variance, that belongs in a separate `nightly_live_variance` run outside the PR gate.
- **F7 — support-agent-v7.** Failure mode **4** (judge-on-same-model — `anthropic/claude-opus-4-7` judges a candidate that is also `anthropic/claude-opus-4-7`; self-preference bias uncorrected). Even with `pin_expires` present, the same-family pairing is a named chapter-03 anti-pattern. Fix: pin the judge to a different (typically stronger) model family version — `claude-opus-4-8` is the chapter's worked-example choice for exactly this reason. Keep the expiry.
- **F8 — support-agent-v8.** Failure mode **6** (test-set memorisation — no rotation policy named; the same 54 fixtures have been iterated against since 2025-11; the suite is over-fitting to its fixed set and the prompt is drifting to score well against *those* fixtures specifically). Everything else is well-shaped (judge pin with expiry, decoding fully pinned, hard/soft split correct). Fix: add `fixtures.rotation_policy.quarterly_rotation_ratio: 0.15` (chapter 02's working ratio) and a `last_rotation` date; schedule the next rotation in the surface's quarterly plan; keep a *hidden hold-out* set the team never iterates against, re-scored at rotation time to measure overfitting to the visible set.

Clean set: F1. (Only one file is clean. The "pick three" instruction in step 3b is a forcing function — the reflex the lab cements is picking confidently, and sometimes the honest answer is "fewer are clean than I expected." If your three included F1 plus two that turned out to have failures, your rubric is calibrated; if you called three files clean that the reference calls dirty, re-read §"Pre-registration" and §"Where a well-run offline suite fails silently" — the rubric is too permissive.)

</details>

If your audit misses any item on the reference, the gap is the reflex to work on. The common ones:

- **Reading F3's "was 0.90; relaxed to pass PR #482" comments as self-documenting discipline.** The chapter's rule is that threshold changes are reviewed *policy* PRs, not per-PR fudges. The comment makes the goalpost drift *visible* — it does not make it acceptable.
- **Letting F2's `quality_composite` pass because "five dimensions is a thorough rubric."** The chapter is explicit: do not average dimensions into a single quality score unless a stakeholder has explicitly asked for it and you have written down *why*. Thoroughness upstream (five dimensions scored separately) does not justify aggregation downstream.
- **Missing F5's `claude-opus-latest` alias.** It reads as a sensible default; it is the first failure case in chapter 04 §"Judge drift" ("Provider rolls the alias").
- **Missing F6's "intentional" unpinned temperature.** The chapter's named failure mode specifically covers this excuse ("temperature was `0.7` yesterday and `0.2` today; the suite score changed and nobody knows why").

**Checkpoint:** `audit.md` has eight entries covering F1–F8. Each entry either names at least one failure mode with its rubric number and offers the smallest fix, or says "clean" and walks the required-fields checklist that clears it.

## Step 6 — Write the summary

Open `summary.md` and produce a two-part artefact.

**Part 1 — the file × failure-mode matrix.** One row per file, columns for the eight failure modes (1–8). Mark cells with `x` (violates) or blank (clean). A clean row has no `x`s.

```markdown
| File | 1 goalpost | 2 Likert | 3 composite | 4 judge pin | 5 label leak | 6 memorisation | 7 decoding | 8 soft/hard |
|------|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| F1   |   |   |   |   |   |   |   |   |
| F2   |   |   | x | x |   |   |   | x |
| F3   | x |   |   |   |   |   |   | x |
| F4   |   | x |   |   |   |   |   |   |
| F5   |   |   |   | x |   |   |   |   |
| F6   |   |   |   |   |   |   | x |   |
| F7   |   |   |   | x |   |   |   |   |
| F8   |   |   |   |   |   | x |   |   |
```

(Your matrix should match the reference unless you spotted something extra — it is fine to be stricter; the drill is about not being more permissive.)

**Part 2 — the honest paragraph.** One short paragraph (three to five sentences) answering: *which of the eight failure modes were you most tempted to let slide, and what argument did you have to overrule?* Example shape, in your own words:

> "F3's threshold relaxations were the easiest to let slide — each individual drop (0.90 → 0.87, 0.85 → 0.82) looked like reasonable calibration, and the in-line comments documenting the change read as discipline. What I had to remind myself is that chapter 01's whole point of pre-registration is that the threshold is set *before* the eval runs against the change under test; the moment the threshold moves to accommodate the candidate, the suite blesses whatever is in front of it. The right argument against F3 is not 'the new thresholds are a bit low' but 'the mechanism that would have blocked a bad PR is now the mechanism that unblocked it.'"

That paragraph is the reflex the drill cements. The failure mode you are tempted to forgive is the one that ships to production.

## Checkpoint (lab-level)

You are done when all of the following hold:

1. `audit.md` has eight entries covering F1–F8. Each entry either names at least one failure mode with its rubric number and offers the smallest fix, or says "clean" and walks the required-fields checklist that clears it.
2. The clean file(s) you picked are a subset of the reference set (just F1).
3. `summary.md` has the file × failure-mode matrix and the honest paragraph.
4. You did not read the reference section before writing your audit.

If all four hold, you have the reflex chapter 01 asks for: *reading a pre-registration file the way a reviewer will — not as "here's what the author meant," but as "here is the file, here is the gate it claims to be, and here is the gate it would actually fail to be if a PR tried to merge a bad change through it."*

## Common failure modes to watch in your own run

- **Scanning for "is a judge pinned" instead of "is the pin shaped to prevent drift."** A pin to `claude-opus-latest` *is* a pin; it is also an alias that rolls silently. The pin discipline is dated ID + expiry + different family from the model under test.
- **Forgiving an aggregate composite because the dimensions are "named upstream."** F2 names its dimensions inside the composite but the reader of the composite number cannot tell what would move it. The chapter's rule is per-dimension gates with pre-registered thresholds; aggregation is a separate, explicit stakeholder ask with a written definition.
- **Treating "the comment documents the change" as policy.** F3's in-line comments make the goalpost drift *visible*; they do not make it *reviewed*. Policy is "the threshold change is a separate PR with an eval-owner review," not "the YAML has a `# was` comment next to the new value."
- **Reading an unpinned temperature as a stylistic choice.** F6's "so the eval reflects production" is an argument against the gate, not for it; apples-to-apples decoding is what makes the baseline-vs-candidate diff legible.
- **Confusing coverage with cleanliness.** F5 scores all three RAG-triad dimensions separately — more *thorough* than F1 — and is still failing on the judge pin. Thoroughness on one axis does not clear failures on another.
