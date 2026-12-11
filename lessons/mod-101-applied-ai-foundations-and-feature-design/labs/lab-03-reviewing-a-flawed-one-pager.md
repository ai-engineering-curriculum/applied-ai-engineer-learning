# lab-03: Reviewing a Flawed One-Pager — Finding the Four Failure Modes

**Estimated effort:** 45–60 minutes
**Covers:** [chapter 04 — The One-Page Feature-Architecture Doc](../04-one-page-feature-architecture-doc.md) and [chapter 05 — Leaderboard-Driven Failure Modes](../05-leaderboard-driven-failure-modes.md)

## Objective

Walk a provided, intentionally-flawed one-pager top-to-bottom and produce the **review notes** that would make you refuse to sign it. The lab exercises the *review-side* reflex that chapter 05 names: catching SOTA-worship, benchmark-vs-surface mismatch, one-model lock-in, and unmeasured cost before the feature ships.

This is a guided walkthrough with a flawed artefact and a checklist. It does not duplicate [exercise-04](../exercises/exercise-04-iso-25059-quality-dimensions-audit.md), which asks you to *produce* a one-pager and audit your own ISO/IEC 25059 dimensions — the lab is about reading someone else's work adversarially.

## Prerequisites

- You have read [chapter 04](../04-one-page-feature-architecture-doc.md) and [chapter 05](../05-leaderboard-driven-failure-modes.md).
- 60 minutes, terminal, editor.

## Expected outputs

- A file `one-pager.md` containing the flawed sample from Step 2 (copy-pasted from this lab).
- A file `review.md` containing:
  - one top-level "would I sign?" verdict (yes / no / not yet),
  - the four-failure-mode checklist filled in with specific evidence from the one-pager,
  - at least **six** inline anti-pattern annotations (section pointer + the problem + the fix),
  - the three specific changes that would move your verdict from "no" to "yes."

## Step 1 — Workspace

```bash
mkdir -p ~/mod-101-lab-03
cd ~/mod-101-lab-03
```

## Step 2 — Paste the flawed one-pager verbatim

Copy the following into `one-pager.md`. It is deliberately flawed; do not try to "fix" it as you paste — you are the reviewer, not the author.

```markdown
# Feature one-pager — AgentPilot v0.1

## 1 — Header
- Feature: *AgentPilot*, an AI feature in our product.
- Owner: team-X.
- Review date: ... (TBD).

## 2 — What we're building
AgentPilot helps our users get work done faster using agentic AI. It is an
assistant / co-pilot hybrid that can chat, retrieve, extract, and take actions
on the user's behalf when appropriate. Non-goals: TBD.

## 3 — SLO table
| Metric | Target |
|---|---|
| Quality | high |
| Latency | fast |
| Safety | strong |
| Cost | reasonable |

## 4 — Initial provider + tier + region
We will use Provider-F's frontier model, which is top of the MMLU-Pro and
LMArena leaderboards this month and is the clear SOTA choice. We use
Provider-F's native tool-calling, their native prompt caching, and their
guardrail endpoint. us-east-1 is the default region. No fallback is defined;
we'll add one if there's an incident.

## 5 — Data flow and residency
User input flows to Provider-F. Logging is on. EU tenants: on roadmap.

## 6 — Safety envelope
We rely on Provider-F's built-in moderation. If a harmful request comes in,
it gets refused. Policy version: see Slack.

## 7 — ISO/IEC 25059 quality checklist
Functional adequacy: covered.
Performance efficiency: covered.
Compatibility: covered.
Reliability: covered.
Security: covered.
Maintainability: covered.
Safety: see Section 6.
Functional adaptability: covered.
User controllability: covered.
Transparency: "Powered by AI" label on the surface.
Robustness: covered.
Intervenability: covered.

## 8 — Eval, rollout, kill criteria
Eval: we test prompts in the Provider-F console before shipping.
Rollout: ship to 100 % of users at launch, monitor the Slack channel.
Kill criteria: if quality drops, we'll roll back.
On-call: see Slack.
```

Expected: `one-pager.md` saved. Open it in your editor on one side of the screen.

## Step 3 — Pre-reading: the checklists from chapters 04 and 05

Before you mark anything up, review the two reviewer-side checklists. Have these visible beside the one-pager:

**Chapter 04 §"What a bad one-pager looks like" — the anti-patterns to catch**

- Aspirational SLOs with no evaluator or window.
- A shape that isn't in the chapter-01 catalogue and isn't named as a blend.
- A trade-off note crammed into the trade-off note field.
- A safety envelope referencing a policy version that doesn't exist.
- Kill criteria that are unfalsifiable.
- No revisit date.

**Chapter 05 §"Rejecting them in your own review" — the four antidotes that should be in-line**

1. Section 3 states the internal eval slice and rubric explicitly. (Anti-SOTA-worship.)
2. Section 3 includes a cost-per-successful-outcome target with a basis. (Anti-unmeasured-cost.)
3. Section 4 names the fallback and states that it is contract-tested in CI. (Anti-one-model-lock-in.)
4. Section 4 includes the portability accounting. (Anti-one-model-lock-in.)
5. Section 8 includes a cost-based kill trigger. (Anti-unmeasured-cost.)

## Step 4 — First pass: highlight every anti-pattern

Walk the one-pager section by section. For each section, write one line in `review.md` with a `[SECTION N]` tag and the specific problem you see. Aim for **at least six** annotations total. Suggested cadence: one anti-pattern per minute, you should finish the pass in 10–15 minutes.

Start `review.md`:

```markdown
# Review — AgentPilot v0.1 one-pager

**Verdict**: (fill in after Step 5)

## Inline anti-patterns
```

Then annotate. Example for Section 1 (do not use this one verbatim — it is to show the shape):

```markdown
- [SECTION 1] Review date is `TBD`. A one-pager without a revisit date is a
  fossil (chapter 04 §"What a bad one-pager looks like"). Fix: set a specific
  mandatory-revisit date no later than +90 days from sign-off.
```

Walk sections 2 through 8 the same way. There are enough anti-patterns in the
sample that a thorough first pass produces roughly **12–15** entries. Six is a
pass bar, not a target.

**Hints — do NOT read if you want the unaided drill:**

<details>
<summary>Section 2 hints</summary>

- The shape "assistant / co-pilot hybrid that can chat, retrieve, extract, and take actions" is not a shape from the chapter-01 catalogue, is not named as a blend, and does not identify a primary shape and components. See chapter 01 §"The decision, made explicit" and chapter 04 §"What a bad one-pager looks like."
- `Non-goals: TBD` is not a non-goals list. Chapter 04 §"Section 2 — What we're building" requires a one-line list of what the feature will *not* do.
- The "user" and "problem" lines are missing — chapter 04's Section 2 template requires both.
</details>

<details>
<summary>Section 3 hints</summary>

- Every target is a vibe ("high," "fast," "strong," "reasonable"). None of the six mandatory SLO elements (metric name, target *number*, window, population, evaluator, owner) is present except an ambiguous metric name.
- No distinction between task success, groundedness, safety sub-metrics, cost-per-successful-outcome, TTFT vs e2e, freshness. Chapter 02 §"The six families" requires them as separate rows.
- No cost-per-successful-outcome target — chapter 05 §"Failure mode 4 — Unmeasured cost" names this exactly.
</details>

<details>
<summary>Section 4 hints</summary>

- "Top of MMLU-Pro and LMArena therefore SOTA therefore chosen" is textbook SOTA-worship (chapter 05 §"Failure mode 1"). The review question is "what is the score on *our* internal eval slice?" — not answered.
- MMLU-Pro and LMArena are not calibrated to the surface the one-pager describes (unnamed shape, tool actions, retrieval). Chapter 05 §"Failure mode 2 — Benchmark-vs-surface mismatch."
- Provider-F's native tool-calling, native prompt caching, and guardrail endpoint are all stacked together with no fallback and no portability accounting. Chapter 05 §"Failure mode 3 — One-model lock-in."
- "No fallback is defined; we'll add one if there's an incident" is the opposite of the chapter 05 antidote #3 (contract-tested fallback).
</details>

<details>
<summary>Section 5 hints</summary>

- "User input flows to Provider-F" says nothing about the class of data, the sub-processors (guardrail model, judge, trace warehouse), the retention / deletion contract, or the regions used by each tenant category. Chapter 04 §"Section 5 — Data flow and residency" names all of these as required.
- "EU tenants: on roadmap" is a residency gap flagged late. Chapter 03 §"Region and data residency" says residency is a hard constraint before model choice, not a post-launch backlog item.
</details>

<details>
<summary>Section 6 hints</summary>

- Single-layer safety (provider moderation). Chapter 04 §"Section 6 — Safety envelope" asks for layered guardrails; mod-107 covers the stack.
- "Policy version: see Slack" is an unversioned safety policy — chapter 04's "A safety envelope that references a policy version that doesn't exist."
- No OWASP LLM / Agentic Top 10 mapping, no injection-resistance probe set, no human-in-the-loop confirmation, no kill-switch.
</details>

<details>
<summary>Section 7 hints</summary>

- "covered" is not a note. Chapter 04 §"Section 7 — ISO/IEC 25059 quality checklist" requires one to three sentences per cell (or a defensible "N/A — <reason>").
- Transparency's "Powered by AI label" — chapter 04's note says the bar is higher: a user / auditor / on-call engineer each able to reconstruct the model version, prompt hash, retrieved context, and sub-processors for a given response.
</details>

<details>
<summary>Section 8 hints</summary>

- "We test prompts in the Provider-F console" is not an eval-gated CI suite.
- "Ship to 100 % at launch" skips the shadow → canary → ramp gate chapter 04 §"Section 8" and mod-111 require.
- "If quality drops, we'll roll back" is unfalsifiable. No cost-based trigger — chapter 05 Antidote #5.
- On-call "see Slack" is not a runbook pointer.
</details>

Now go through the one-pager yourself and write the twelve-plus annotations before you consult the hints.

## Step 5 — Second pass: fill the four-failure-mode checklist

Append the following to `review.md` and fill the Evidence and Fix columns with exact pointers into the one-pager.

```markdown
## Four-failure-mode checklist

| Failure mode | Present? | Evidence (section + quoted phrase) | Smallest fix that closes it |
|---|---|---|---|
| SOTA-worship | Y / N | | |
| Benchmark-vs-surface mismatch | Y / N | | |
| One-model lock-in | Y / N | | |
| Unmeasured cost | Y / N | | |
```

This forces you to attach each of the four failure modes from chapter 05 to a specific quoted phrase in the one-pager — not a general vibe.

**Expected result** — in this specific one-pager, all four failure modes are present and quotable. If you can't find evidence for one of the four, re-read Section 4 and Section 3; they carry three of the four between them.

## Step 6 — Write the verdict and the three unblock-it changes

At the top of `review.md`, replace the placeholder with:

```markdown
**Verdict**: Not yet. I will sign when the three changes below are made and
the ISO/IEC 25059 cells carry notes, not the word "covered."
```

Then add a final section:

```markdown
## Three changes that move the verdict from "no" to "yes"

1. Section 3: replace the four vibes with a full SLO table (task success,
   groundedness if retrieval is in the blend, safety sub-metrics, cost per
   successful outcome, TTFT p95, e2e p95, freshness if applicable), each row
   carrying metric, target, window, population, evaluator, owner.
2. Section 4: name the primary shape (not "hybrid"), add measured numbers from
   our own eval slice (not leaderboard scores), name a contract-tested
   fallback, and complete the portability accounting (prompt shape, structured
   output, caching, tool schema dialect) from chapter 03.
3. Section 8: replace "if quality drops" with three concrete triggers — one
   quality-based, one cost-based (chapter 05 antidote #5), one safety-based;
   add shadow → 1 % → 10 % → 100 % rollout stages with per-stage exit
   criteria.
```

## Step 7 — Verify

Three quick checks:

1. **Inline annotations count** — at least six (and typically twelve-plus):

   ```bash
   grep -c '^- \[SECTION' review.md
   ```

   Expected: ≥ 6 (and realistically closer to 12).

2. **Each failure mode has evidence** — look for empty cells in the checklist:

   ```bash
   grep -E '\| Y / N \|' review.md
   ```

   Expected: no output — every row should have Y or N (not `Y / N` left unfilled).

3. **Verdict is on the second line**:

   ```bash
   head -3 review.md
   ```

   Expected: your "Not yet" / "No" verdict is near the top.

## Checkpoint

You are done when:

1. `review.md` has at least six inline anti-pattern annotations with `[SECTION N]` pointers.
2. The four-failure-mode checklist has an entry for each of the four, each one quoting the specific evidence from the one-pager.
3. Your verdict is explicit ("not yet," "no," or — unlikely — "yes with comments") and reasoned.
4. You can say out loud which one of the four failure modes is *most* severe in this specific one-pager and why.

If you can answer all four, the review reflex transfers to real one-pagers that cross your desk. Use the same checklist on your own work before you circulate it; chapter 05 is explicit that the vaccine is applying the checklist to your own proposal before you send it.

## Stretch

- **Positive rewrite.** Rewrite Section 4 and Section 8 of the one-pager so they pass your own review. Keep the rest of the document as-is; the exercise is making two specific sections defensible, not ghostwriting a new one-pager.
- **Second reviewer.** Trade `review.md` files with a peer who ran the same lab and compare — did either of you catch anti-patterns the other missed? Which?
- **Unblock plan.** For each of the three unblock-it changes in Step 6, estimate the effort in person-hours. Which of the three is the most expensive and why?
