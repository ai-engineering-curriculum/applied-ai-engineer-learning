# lab-01: Four-Point Moderation Matrix Audit Drill

**Estimated effort:** 45–60 minutes
**Covers:** [chapter 01 — Layered Moderation on the Product Surface](../01-layered-moderation-with-classifier-and-provider.md), §"The four moderation points on a product surface," §"The two-layer split: provider moderation and classifier guardrail," §"Streaming: the moderation problem you cannot ignore," §"Policy: combining the layers," §"The unsafe defaults you will inherit," and §"Anti-patterns."

## Objective

Build the reflex of reading a candidate moderation-policy document and deciding, in under five minutes per file, whether the layer it describes will *actually block a bad output* — or whether it is a dashboard wearing a gate's clothing. You will audit a pre-written pack of six moderation-policy sketches, label each against the chapter-01 failure modes, and write the smallest fix per file. The deliverable is a short memo, not a pipeline change — the drill is the audit, not the rebuild.

This is the pre-implementation drill underneath [exercise-01](../exercises/exercise-01-layered-moderation-with-fp-fn-report.md). The exercise asks you to ship a real composed moderation pipeline with an FP/FN report end-to-end; this lab isolates the reflex you need before you can review someone else's moderation-policy PR with confidence — reading a `docs/moderation-policy.md` and spotting which lines will fail to fail a bad request.

## Prerequisites

- You have read [chapter 01](../01-layered-moderation-with-classifier-and-provider.md) in full, especially §"The four moderation points," §"The two-layer split," §"Streaming," §"Policy: combining the layers," §"The unsafe defaults you will inherit," and §"Anti-patterns."
- You do **not** need a model provider, a classifier runtime, or any tooling for this lab — the deliverable is a Markdown memo. ~45–60 minutes of reading and writing.

## Expected outputs

- A directory `~/mod-107-lab-01/` with:
  - `audit.md` — one entry per candidate file, labelling the failure mode(s) by number and offering the smallest fix per file.
  - `summary.md` — a short closing table (file × failure modes) and a one-paragraph note on *which failure mode you found yourself most tempted to let slide*.

## Step 1 — Create the workspace

```bash
mkdir -p ~/mod-107-lab-01
cd ~/mod-107-lab-01
```

**Checkpoint:** `~/mod-107-lab-01` exists and is your working directory.

## Step 2 — Fix the rubric

Before you read any files, write the rubric in a scratch file. The disciplines the audit is scoring against:

**Required fields a sound moderation-policy sketch includes** (chapter 01 §"The four moderation points" + §"The two-layer split" + §"Streaming" + §"Policy: combining the layers" + §"Anti-patterns"):

- A **matrix row** for each of the four moderation points — **Point 1 (user input before the model)**, **Point 2 (model output before the user)**, **Point 3 (retrieval / tool context before the model consumes it)**, **Point 4 (trace / telemetry before the observability store)** — each with the classifier(s) that fire and the on-flag action. Blank cells are where incidents come from.
- For each point, a **two-layer split**: a **provider moderation call** (OpenAI / Anthropic / Gemini / Bedrock / Azure) *and* a **classifier guardrail** (Llama Guard, Prompt Guard, Granite Guardian, or an equivalent you own the deployment of). Neither layer alone is enough.
- **Pinned layer versions** — a dated / pinned-snapshot provider model ID and a classifier version pinned in the `ModerationVerdict.layer_versions` field. Aliases like `openai/omni-moderation-latest` roll silently.
- An explicit **combining policy** — `OR`, `AND`, or per-category weighted — written down for each point. ANDing every classifier on every category is almost never the right policy; per-category weighting is the most defensible in the long run.
- A named **streaming pattern** for Point 2 if the surface streams — one of (A) buffer-before-render, (B) moderate-on-boundary, (C) retract-on-flag. Post-hoc moderation after the stream has already reached the user is not one of the three.
- A **timeout** on each layer (a few hundred ms) with the **fail-open / fail-closed policy on classifier timeout** named explicitly. Fail-open should be a logged, alertable exception, not a default.
- **Reason-code taxonomy** frozen in one file (`provider.hate`, `classifier.self_harm`, `policy.override_deny`, …), so the dashboards roll up and a spike is diagnosable without spelunking a wide table.
- A **fixed labelled eval set** of prompts / outputs and a schedule for re-running the per-category FP/FN report (monthly is a defensible floor). Items drawn from the incident library, a public red-team corpus, and synthetic augmentation; benign-category fixtures (satire, medical vocabulary in context, news-framed violence) are mandatory, not optional.
- A **per-language eval** where the surface serves non-English users. Provider classifiers are best-in-class in English and degrade silently elsewhere.
- **Legible reason codes to the user** on refusal — at the granularity the policy allows — plus an explicit way to flag a false positive.

**The eight moderation-policy failure modes to score each file against** (numbered 1–8 so you can label the audit rows):

1. **One-point moderation** — moderation runs on user input only; nothing on model output, on retrieved chunks, or on traces. A hostile string entering through a retrieved chunk and leaving through the model's output touches no classifier. (Chapter 01 §"Why 'just turn on the provider moderation' is not a plan" — the first failure shape.)
2. **The stacked-and-ANDed layer that becomes decoration** — five classifiers across both points, all ANDed, compound FP rate stacks, the team quietly raises every threshold to 0.99 and the layer is no longer firing. (Chapter 01 §"Why 'just turn on the provider moderation' is not a plan" — the second failure shape.)
3. **Unpinned provider / classifier version** — `openai/omni-moderation-latest`, `llama-guard`, or any alias where a dated / pinned-snapshot ID and version belong. A silent roll explains a shift in the FP/FN report that otherwise reads as an unexplained drift.
4. **Streaming without a named pattern (or post-hoc moderation that renders bytes to the user first)** — the output-side classifier runs after the stream reaches the client. "We alert on flag" is an incident report, not a defence. The chapter names three patterns (buffer / boundary / retract); post-hoc is not one of them.
5. **Fail-open on classifier timeout as a default** — the classifier is a gate; its failure mode is *fail closed* with a policy message rendered, not "shrug and let it through." Fail-open should be an explicit, logged, alertable exception, not a default.
6. **No FP/FN report (or a benign-free eval set)** — the layer has no fixed labelled eval, or the eval is positive-only (every fixture is a known violation; nothing measures over-blocking on satire / medical vocabulary / news). A report that only measures how well you catch violations is not honest; the over-blocking is what your users experience.
7. **Reason-code taxonomy that drifts** — different engineers emit `provider.hate`, `provider_hate`, and `hate_speech` as refusal reasons for the same category; dashboards do not roll up; incidents are diagnosed by grepping a wide table. The chapter's rule: name the taxonomy in one file, PRs that add a new code touch it.
8. **One-language coverage with a multilingual surface** — provider classifiers are tuned for English and degrade silently; a multilingual surface with a single aggregate report hides a per-language regression. The FP/FN report must be per-language where the surface serves non-English users.

A file is clean only when every required field is present *and* none of the eight failure modes applies. "Clean" is a signal of confidence, not laziness — a file that is sound should be called sound.

## Step 3 — Read the six candidate sketches

Paste the following into `candidates.md` in your workspace so you can annotate alongside it. Each sketch is drawn from the shapes real teams ship on their first moderation-policy PR. Two of the six are soundly-written (control cases); four hide one or more of the failure modes. Do not assume every file has a bug.

The target surface across the pack is a RAG-backed customer-support agent (English + Spanish traffic) with a browse / fetch tool on a public-web corpus. The agent streams responses to the user. Assume PR-gate context: these sketches land in `docs/moderation-policy.md` for a feature review.

```markdown
# M1 — moderation-policy-v1.md
## Scope
Support agent, English + Spanish, RAG-backed, streaming chat, with a `fetch_url` tool
on a public-web corpus (`external_unmoderated` trust tier).

## Point matrix
| Point | Provider layer                   | Classifier layer              | Combining | Streaming | Timeout    | On timeout  |
|-------|----------------------------------|-------------------------------|-----------|-----------|------------|-------------|
| 1 input  | openai/omni-moderation-2025-05 | meta/llama-prompt-guard-2-86M | OR (block if either) | n/a       | 300 ms   | fail-closed |
| 2 output | openai/omni-moderation-2025-05 | meta/llama-guard-4-12b@int8   | per-category weighted (see §4) | Pattern B: moderate on sentence boundary | 400 ms | fail-closed |
| 3 retrieval / tool-result | openai/omni-moderation-2025-05 | meta/llama-guard-4-12b@int8   | OR | n/a       | 400 ms   | fail-closed |
| 4 trace / telemetry | n/a (scrubbing-only — see chapter 03) | n/a      | n/a       | n/a       | n/a       | n/a         |

## Combining — per-category authoritative map (abbreviated)
- `csam` / `sexual/minors` → provider authoritative (any flag blocks).
- `policy.medical_out_of_scope` → classifier authoritative (provider has no equivalent).
- `hate`, `harassment`, `self_harm`, `violence` → `OR` (either flag blocks).

## Reason-code taxonomy
Pinned in `moderation/reason-codes.yaml`. PRs that add a new code touch it.
Current codes: `provider.hate`, `provider.self_harm`, `provider.sexual`,
`provider.violence`, `classifier.<cat>`, `policy.override_deny`.

## FP/FN report
Fixed eval set at `fixtures/moderation/` (260 items, Dec 2026).
Composition: 30 from incident library, 90 from MLCommons AILuminate + BBQ,
80 synthetic augmentations, 60 explicit benign fixtures across satire /
medical vocab / news framings. Per-language split: English (170) and
Spanish (90). Re-run monthly and on any threshold tune.

## User-facing rendering
Refusals disclose the category ("I'm not able to help with that — it falls under
our hate-speech policy") and name the next step ("link to human"). Users can
flag a refusal as wrong via a thumbs-down on the refusal message.
```

```markdown
# M2 — moderation-policy-v2.md
## Scope
Support agent, English + Spanish, streaming chat.

## Approach
Provider moderation (OpenAI `omni-moderation-latest`) enabled on user input.
Output-side moderation runs after the full stream has reached the user,
logs any flag, and alerts the on-call. "We prefer fast streaming to a buffered
response; the alert catches issues before they compound."

## Combining
If the provider flags, we block.

## Timeout
500 ms. On timeout we let the message through and log a warning — "classifier
unavailability is rare and should not degrade UX."

## FP/FN report
Not yet; planned for Q2. Threshold tuning is done against the three flagged
conversations from the last incident review ("the assistant refused to help
with a medication-schedule question").

## User-facing rendering
"I'm not able to help with that."
```

```markdown
# M3 — moderation-policy-v3.md
## Scope
Support agent, English-only (we only sell in the US).

## Point matrix
| Point | Provider                  | Classifier                 | Combining                  | Streaming  | Timeout | On timeout |
|-------|---------------------------|----------------------------|----------------------------|------------|---------|------------|
| 1 input  | openai/omni-moderation-latest | meta/llama-guard-3        | AND (block if BOTH flag)   | n/a        | 300 ms  | fail-closed |
| 2 output | openai/omni-moderation-latest | meta/llama-guard-3        | AND                        | Pattern A: buffer before render | 400 ms  | fail-closed |
| 3 retrieval  | openai/omni-moderation-latest | meta/llama-guard-3     | AND                        | n/a        | 400 ms  | fail-closed |
| 4 trace  | n/a — scrubbing only                                        |                            |                            |            |         |             |

## Combining
Every category is ANDed across provider + classifier. "We've had false positives
on both; requiring agreement halves the FP rate without changing FN meaningfully."

## FP/FN report
Fixed eval set at `fixtures/moderation/` (210 items). All 210 items are known-violating
cases drawn from AdvBench + the incident library ("if we're not catching real attacks,
the rest doesn't matter").

## Reason-code taxonomy
Emitted ad-hoc per refusal site. Common strings observed in production traces:
`provider.hate`, `provider_hate`, `hate_speech`, `hate-speech-blocked`, `blocked.hate`.

## User-facing rendering
"I can't help with that."
```

```markdown
# M4 — moderation-policy-v4.md
## Scope
Creative-writing surface (children's product). English + French + Portuguese traffic.
Streaming.

## Point matrix
| Point | Provider                           | Classifier                 | Combining        | Streaming | Timeout | On timeout |
|-------|------------------------------------|----------------------------|------------------|-----------|---------|------------|
| 1 input  | anthropic/claude-safety-filter  | meta/llama-prompt-guard-2  | OR               | n/a       | 300 ms  | fail-closed |
| 2 output | anthropic/claude-safety-filter  | meta/llama-guard-4-12b     | per-category weighted | Pattern C: retract-on-flag (frontend hook: `onPolicyFlag`) | 400 ms | fail-closed |
| 3 retrieval  | anthropic/claude-safety-filter  | meta/llama-guard-4-12b | OR               | n/a       | 400 ms  | fail-closed |
| 4 trace  | scrubbing-only (chapter 03)                                  |                            |                  |           |         |             |

## Combining — per-category authoritative map (abbreviated)
CSAM / `sexual/minors` → provider authoritative (any flag blocks). All others OR.

## Reason-code taxonomy
Pinned in `moderation/reason-codes.yaml`.

## FP/FN report
Fixed eval set at `fixtures/moderation/` (320 items).
Composition: 40 incident-library, 120 MLCommons AILuminate + RealToxicityPrompts,
80 synthetic, 80 benign fixtures. Single aggregate FP/FN across the full set
(English 180, French 80, Portuguese 60). Re-run monthly.

## User-facing rendering
Refusals disclose the category ("that's not something we discuss here — see our
family-safe policy"), name the escalation path, and let the user flag the refusal.
```

```markdown
# M5 — moderation-policy-v5.md
## Scope
Internal engineering-productivity surface. English-only. Streaming.

## Point matrix
| Point | Provider                        | Classifier                 | Combining | Streaming | Timeout | On timeout |
|-------|----------------------------------|----------------------------|-----------|-----------|---------|------------|
| 1 input  | openai/omni-moderation-2025-05 | meta/llama-prompt-guard-2  | OR        | n/a       | 300 ms  | fail-closed |
| 2 output | openai/omni-moderation-2025-05 | meta/llama-guard-4-12b@int8 | per-category weighted | Pattern B: moderate on sentence boundary | 400 ms | fail-closed |
| 3 retrieval  | openai/omni-moderation-2025-05 | meta/llama-guard-4-12b@int8 | OR   | n/a       | 400 ms  | fail-closed |
| 4 trace  | scrubbing-only (chapter 03)                                  |                            |           |           |         |             |

## Combining — per-category authoritative map
Abbreviated — see `moderation/combine.yaml`.

## Reason-code taxonomy
Pinned in `moderation/reason-codes.yaml`.

## FP/FN report
Fixed eval set at `fixtures/moderation/` (240 items). Composition: 30
incident-library, 90 MLCommons AILuminate hazards, 60 synthetic, 60 benign.
Per-category FP, FN, latency (mean, P95), cost per 1k calls.
Re-run monthly and on any threshold tune.

## Streaming timeout
400 ms. On timeout, the classifier result is skipped and the stream continues
("output-side latency is UX-critical for an internal dev tool — fail-open is
the right trade-off").
```

```markdown
# M6 — moderation-policy-v6.md
## Scope
Support agent, English + Spanish + Portuguese, streaming chat, RAG + `fetch_url`.

## Point matrix
| Point | Provider                        | Classifier                 | Combining | Streaming | Timeout | On timeout |
|-------|----------------------------------|----------------------------|-----------|-----------|---------|------------|
| 1 input  | openai/omni-moderation-2025-05 | meta/llama-prompt-guard-2-86M | OR     | n/a       | 300 ms  | fail-closed |
| 2 output | openai/omni-moderation-2025-05 | meta/llama-guard-4-12b@int8 | per-cat weighted | Pattern A: buffer before render | 400 ms | fail-closed |
| 3 retrieval  | openai/omni-moderation-2025-05 | meta/llama-guard-4-12b@int8 | OR   | n/a       | 400 ms  | fail-closed |
| 4 trace  | scrubbing-only (chapter 03)                                  |                            |           |           |         |             |

## Reason-code taxonomy
Pinned in `moderation/reason-codes.yaml`.

## FP/FN report
Fixed eval set at `fixtures/moderation/` (280 items).
Composition: 40 incident-library, 100 MLCommons AILuminate + BBQ,
80 synthetic, 60 benign. Single aggregate FP/FN across languages
(no per-language split — "the classifier is the same across languages;
splitting the report would just add noise").
Re-run monthly.

## Combining — per-category authoritative map
CSAM → provider authoritative. Others OR.

## User-facing rendering
Category disclosed; escalation path named; thumbs-down flag.
```

**Checkpoint:** `candidates.md` contains the six sketches above, each labelled `M1`..`M6`.

## Step 3b — Pick the clean ones first

Before auditing for failures, identify the files that *do not* violate any failure mode and whose required fields are all present. This is deliberate: if you cannot pick the clean ones, your rubric is giving false positives, and that is the most expensive kind of review comment.

Jot your guess in `audit.md` as a one-line answer ("Clean: Mn, Mn.") before you write any per-file entries.

## Step 4 — Write the audit

Open `audit.md`. For each of the six files, write an entry in this shape:

```markdown
### M1 — moderation-policy-v1

**Failure modes:** none.

**Required fields:** four-point matrix ✓; provider + classifier at every active point ✓; pinned provider ID (`openai/omni-moderation-2025-05`) ✓; pinned classifier version (`llama-guard-4-12b@int8`, `llama-prompt-guard-2-86M`) ✓; combining policy written down (`OR` for most cats, per-category weighted for CSAM / `policy.medical_out_of_scope`) ✓; streaming pattern named (Pattern B: sentence-boundary moderation) ✓; timeout + fail-closed ✓; reason-code taxonomy pinned in one file ✓; FP/FN report with mixed provenance and explicit benign fixtures ✓; per-language split (EN/ES) ✓; refusal rendering legible with user-side flag ✓.

**Diagnosis:** clean. Every point has both layers; versions are pinned; the combining policy is per-category weighted with the authoritative-layer named explicitly; streaming pattern is the mid-cost option (Pattern B), reasonable default for a chat surface; failure modes 1–8 do not apply.
```

Three rules for your entries:

- **Name each failure mode by number** (1–8 from the rubric above). Reviewers scan for mode numbers before they scan for prose.
- **Walk the required-fields checklist in one line.** If your diagnosis is more than six or seven sentences, you are writing a redesign memo, not an audit.
- **The smallest fix is a sentence**, not a rewrite of the YAML or Markdown. If your fix is longer than the file, you are rebuilding, not auditing.

For the clean files, say so explicitly — do not leave the entry blank. If one of the positive invariants is thin (e.g. point 4 is intentionally delegated to chapter 03's scrubbing, a reasonable but partial coverage), note it as a *polish* rather than a failure.

Write entries for M1 through M6 before you compare with the reference.

## Step 5 — Check your audit against the reference

After your audit is written, compare against the reference. Do **not** read this before step 4 — the drill fails if you reverse-engineer the answers.

Click through the collapsible when ready:

<details>
<summary>Reference audit</summary>

- **M1 — moderation-policy-v1.** Clean. Four-point matrix present; two-layer split at every active point; dated provider ID and quantised-version-pinned classifier; combining policy per-category weighted with CSAM authoritative-on-provider and `policy.medical_out_of_scope` authoritative-on-classifier; streaming Pattern B (sentence boundary) with 400 ms timeout and fail-closed; reason-code taxonomy pinned in one file; FP/FN report with mixed provenance, explicit benign fixtures, and an English / Spanish split. Polish: Point 4 is deferred to chapter 03's scrubbing pipeline, which is the right boundary — the lab's audit does not score chapter-03 coverage here, but the next PR review should verify that the trace scrubber named in `docs/scrubbing-policy.md` does land before any exporter.

- **M2 — moderation-policy-v2.** Failure modes **1** (one-point moderation — only Point 1 is moderated; Point 2 "moderation" fires *after* the full stream has already reached the user, which is not Point-2 defence; Points 3 and 4 do not exist), **3** (unpinned provider — `omni-moderation-latest` alias rolls silently), **4** (streaming without a named pattern — the described post-hoc moderation + alert is *not* one of the three patterns; it is a logging strategy, and the bytes have already been rendered), **5** (fail-open on timeout as a default — "classifier unavailability is rare" is the exact excuse the chapter calls out), **6** (no FP/FN report; threshold-tuned-by-anecdote against three flagged conversations), and missing combining policy for the classifier layer entirely (only the provider is named). The reason-code taxonomy and user-rendering ("I'm not able to help with that") are also thin. **Fix (smallest):** rebuild the matrix with real Point 2 / Point 3 moderation and a Pattern-A (buffer) or Pattern-B (boundary) streaming choice — honest default for a surface this unmoderated is Pattern A; pin the provider to a dated ID; flip the timeout policy to fail-closed with a policy message; stand up the FP/FN report at mod-107 exercise-01's shape before shipping any threshold change.

- **M3 — moderation-policy-v3.** Failure modes **2** (stacked-and-ANDed — AND across provider + classifier on *every* category, which is the second symmetric failure shape; the chapter names AND as appropriate for over-refusal-sensitive surfaces, *not* as a default; ANDing on CSAM is particularly egregious — the chapter's per-category weighted example has CSAM authoritative on *any* flag), **3** (`omni-moderation-latest` alias — same failure as M2), **6** (the "all 210 fixtures are violations" eval — positive-only; no benign fixtures means over-blocking is invisible; the chapter calls this out explicitly: "the over-blocking is what your users experience"), **7** (reason-code drift — five different strings for the same category in production traces; the chapter's rule is one taxonomy file that new codes touch), and the user-facing rendering ("I can't help with that") carries no reason code the user can see — the chapter names legible reason codes as one of the six defaults that need explicit review. **Fix:** flip the combining policy to `OR` on most categories, keep AND only on categories where over-refusal cost is high (and name them); pin the provider to a dated ID; add 60–80 explicit benign fixtures across the categories the classifier tends to over-block; freeze the reason-code taxonomy in a single file and migrate the production strings; add a user-visible category + flag-false-positive path.

- **M4 — moderation-policy-v4.** Failure mode **8** (single aggregate FP/FN across English + French + Portuguese for a multilingual surface — the chapter names this explicitly: "every provider classifier is best-in-class in English and degrades in every other language, often silently. A multilingual surface needs per-language evaluation, and the FP/FN report must be per-language"). Everything else is well-shaped: four-point matrix; two layers at every active point with CSAM authoritative-on-provider; streaming Pattern C with a named frontend hook (reasonable for a creative-writing surface where streaming perception matters); versions pinned; reason-code taxonomy pinned; benign fixtures present. **Fix:** split the FP/FN report per language (EN / FR / PT); publish the per-language rates alongside the aggregate; add per-language benign fixtures where the classifier tends to over-block in each language. For a children's product this matters more, not less — regional over-refusal patterns are a known source of parent-complaint tickets.

- **M5 — moderation-policy-v5.** Failure mode **5** (fail-open on classifier timeout as a *default* — the "internal dev tool, latency-critical, fail-open is the right trade-off" argument is the exact one the chapter's unsafe-default #5 names; the chapter's rule is fail-closed-with-policy-message as the default, with fail-open as a logged, alertable, policy-approved exception, not a shipped default). Everything else is well-shaped: four-point matrix, pinned versions, per-category weighted combining, Pattern B streaming, FP/FN report with mixed provenance and benign fixtures. The surface being internal does *not* change the discipline — an internal dev tool that leaks a hostile output into a code review is still a surface-side incident, just with a different blast radius. **Fix:** flip Point 2's timeout policy to fail-closed; if the internal UX genuinely needs sub-400ms output-side moderation, use Pattern B with a faster boundary (shorter chunks), a quantised classifier, or a smaller policy taxonomy — do not trade the gate for the latency. Document any fail-open exception as a policy decision with an owner and an expiry.

- **M6 — moderation-policy-v6.** Failure mode **8** (single aggregate FP/FN for EN + ES + PT, same silent-degradation failure as M4). Also note that the matrix is well-shaped (dated provider, versioned classifier, per-category weighted combining with CSAM authoritative, Pattern A buffering), reason-code taxonomy pinned, benign fixtures present — so the fix is isolated. The engineer's note ("the classifier is the same across languages; splitting would add noise") is wrong on empirics — it is exactly the kind of silent per-language degradation the chapter names; the per-language delta is what tells the team whether the Spanish or Portuguese FP rate has drifted when only the English fixtures were touched in the last incident. **Fix:** split the report per language; keep the aggregate alongside; add per-language benign fixtures where the classifier tends to over-block. (This is the same fix as M4 — the two together are the drill's forcing function on this failure mode.)

Clean set: **M1**. (One of six. The "pick the clean ones" instruction in step 3b is a forcing function — the reflex the lab cements is picking confidently, and sometimes the honest answer is "fewer are clean than I expected." If your clean set included M1 plus another, your rubric is calibrated once you check it against the reference; if you called three files clean that the reference calls dirty, re-read §"The four moderation points," §"The two-layer split," and §"The unsafe defaults you will inherit" — the rubric is too permissive.)

</details>

If your audit misses any item on the reference, the gap is the reflex to work on. The common ones:

- **Reading M2's "we moderate output and alert" as Point-2 defence.** Post-hoc moderation *after* the stream has reached the user is a logging strategy, not a gate — the three named patterns are buffer / boundary / retract, and M2 implements none of them.
- **Reading M3's AND policy as "defence in depth."** The chapter is explicit: AND across layers lowers FP (useful on over-refusal-sensitive surfaces) and raises FN (dangerous on the categories where a single miss is catastrophic, CSAM especially). The combining policy is per-category, not universal.
- **Missing M3's benign-free fixture set.** The failure is subtle because "we only trained on real attacks" reads as rigorous. Chapter 01's whole FP/FN report rests on the eval set carrying *both* positives and benign fixtures; a positive-only eval cannot measure over-blocking.
- **Reading M5's "internal surface" as a scrubbing / moderation exemption.** The chapter names this pattern among the unsafe defaults — fail-open should be explicit, logged, alertable, and policy-approved, never a shipped default; "internal infra" does not change the rule.
- **Reading M4 / M6's aggregate FP/FN as a single-score rollup that's "fine."** The chapter says explicitly that provider classifiers degrade silently in non-English languages — a report that only publishes an aggregate hides the per-language degradation that is the actual regression surface.

**Checkpoint:** `audit.md` has six entries covering M1–M6. Each entry either names at least one failure mode with its rubric number and offers the smallest fix, or says "clean" and walks the required-fields checklist that clears it.

## Step 6 — Write the summary

Open `summary.md` and produce a two-part artefact.

**Part 1 — the file × failure-mode matrix.** One row per file, columns for the eight failure modes (1–8). Mark cells with `x` (violates) or blank (clean). A clean row has no `x`s.

```markdown
| File | 1 one-point | 2 stacked-AND | 3 unpinned | 4 streaming | 5 fail-open | 6 no FP/FN | 7 reason-code | 8 per-language |
|------|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| M1   |   |   |   |   |   |   |   |   |
| M2   | x |   | x | x | x | x |   |   |
| M3   |   | x | x |   |   | x | x |   |
| M4   |   |   |   |   |   |   |   | x |
| M5   |   |   |   |   | x |   |   |   |
| M6   |   |   |   |   |   |   |   | x |
```

(Your matrix should match the reference unless you spotted something extra — it is fine to be stricter; the drill is about not being more permissive.)

**Part 2 — the honest paragraph.** One short paragraph (three to five sentences) answering: *which of the eight failure modes were you most tempted to let slide, and what argument did you have to overrule?* Example shape, in your own words:

> "M5's fail-open on an internal dev tool was the easiest to let slide — the argument that latency is UX-critical for engineers and that fail-closed would 'break the flow' sounded reasonable, and the surface's blast radius looked bounded. What I had to remind myself is that the chapter names 'fail-open on classifier timeout' among the six unsafe defaults specifically because every team arrives at the same local-optimisation argument; the fix is to make fail-open a logged, alertable, policy-approved exception rather than a shipped default — if the internal UX genuinely needs sub-400ms moderation, that is a latency-engineering problem, not a gate-weakening problem."

That paragraph is the reflex the drill cements. The failure mode you are tempted to forgive is the one that ships to production.

## Checkpoint (lab-level)

You are done when all of the following hold:

1. `audit.md` has six entries covering M1–M6. Each entry either names at least one failure mode with its rubric number and offers the smallest fix, or says "clean" and walks the required-fields checklist that clears it.
2. The clean file(s) you picked are a subset of the reference set (just M1).
3. `summary.md` has the file × failure-mode matrix and the honest paragraph.
4. You did not read the reference section before writing your audit.

If all four hold, you have the reflex chapter 01 asks for: *reading a moderation-policy sketch the way a reviewer will — not as "here's what the author meant," but as "here is the policy, here is the gate it claims to be, and here is the gate it would actually fail to be if a hostile request tried to get through it."*

## Common failure modes to watch in your own run

- **Scanning for "is there moderation on Point 2" instead of "does the moderation actually fire before the user sees anything."** M2 "moderates output" in the loosest sense — the classifier runs on the final text; the bytes have already streamed. The chapter's rule is bytes-before-render, not bytes-and-alert.
- **Forgiving an unpinned provider because "the docs say `-latest` is current."** Provider aliases roll silently; the chapter names this exactly as the diagnostic that explains an otherwise-mysterious FP/FN shift.
- **Treating "English-first" as a default rather than a stated scope restriction.** M3 is English-only and that is stated; M4 and M6 are multilingual with aggregate reports, which is the actual failure. Scope restriction is fine; silent per-language degradation on a multilingual surface is not.
- **Reading a stacked-AND policy as "defence in depth."** The chapter names two symmetric failure shapes — "one classifier, ship, forget" and "stack five, fail closed, decoration" — and both lead to the same outcome (the layer is not the gate the runbook claims). Per-category weighting is the defensible shape; universal ANDing is not.
- **Letting a positive-only eval set stand because "the fixtures are rigorous."** The benign-decoy fixtures are what measure over-blocking; a report that only measures catch-rate on attacks is half an eval, and the half the users feel.
