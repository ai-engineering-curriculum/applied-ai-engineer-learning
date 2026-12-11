# lab-01: Seven-Shape Rapid Drill

**Estimated effort:** 45–60 minutes
**Covers:** [chapter 01 — Choosing the Feature Shape](../01-choosing-the-feature-shape.md)

## Objective

Rehearse the seven-shape catalogue (chat, assistant, co-pilot, autonomous agent, one-shot generation, retrieval-with-citations, structured extraction) by drilling it against **five** short spec fragments in quick succession. The point is not to produce five polished decision records — exercise-01 covers that — it is to build the under-time-pressure reflex of walking the catalogue, naming the chosen shape, and rejecting each other shape in one line.

This is a guided drill with a template, a timer, and a worked first iteration you can copy the shape of.

## Prerequisites

- You have read [chapter 01](../01-choosing-the-feature-shape.md).
- You have a terminal and a text editor open side-by-side.
- You have 60 minutes of uninterrupted time. The drill does not work with interruptions.

## Expected outputs

By the end of the lab you will have:

- A file `drill.md` with **five** completed shape-decision cells.
- A one-line self-review at the bottom of `drill.md` naming which of your five decisions you are least confident about and why.

## Step 1 — Create the workspace

```bash
mkdir -p ~/mod-101-lab-01
cd ~/mod-101-lab-01
```

Expected: the directory `~/mod-101-lab-01` exists and is your working directory.

## Step 2 — Write the template

Create `template.md` with the per-spec cell shape. Each cell takes **≤ 7 minutes** to fill.

```markdown
## Spec N — <title>

> <the one-paragraph spec>

- **Surface**: ...
- **User**: ...
- **Artefact that leaves the model**: ...
- **Success signal**: ...

| Shape | Fits? | Reason |
|---|---|---|
| Chat | | |
| Assistant | | |
| Co-pilot | | |
| Autonomous agent | | |
| One-shot generation | | |
| Retrieval-with-citations | | |
| Structured extraction | | |

- **Chosen shape**: ...
- **Rejected (one line each)**: ...
- **Consequence-of-being-wrong signal**: ...
```

## Step 3 — Copy the template five times into `drill.md`

```bash
cat template.md template.md template.md template.md template.md > drill.md
```

Expected: `drill.md` exists with five identical blank cells. Open it in your editor.

## Step 4 — Paste the five specs into `drill.md`

Replace the five `> <the one-paragraph spec>` lines with the specs below, and give each cell a title. The specs are deliberately *different* from the three in [exercise-01](../exercises/exercise-01-feature-shape-decision-rubric.md) so the drill is fresh practice.

- **Spec 1 — Release-notes summariser.** "When our customers open a product release, we want them to see a one-paragraph summary at the top of the notes, grouped by *what changed for them* based on the modules their org uses. The full release notes stay below. If there's nothing new in the modules they use, the surface says so."
- **Spec 2 — Finance-ticket router.** "Our finance inbox gets ~400 emails a week. We want each email tagged with one of 9 routing labels (`vendor-invoice`, `expense-report`, `tax-notice`, `benefits`, `payroll-query`, `ap-dispute`, `budget-request`, `other-finance`, `not-finance`) plus a confidence score and the extracted sender-entity. Downstream, the ticketing system routes on the label."
- **Spec 3 — Code-review assistant.** "In pull-request review, the reviewer should be able to ask questions about the diff, the touched files' prior history, and the linked design doc, and get grounded answers. The assistant does not write review comments; the human reviewer still does."
- **Spec 4 — Dev-agent for routine refactors.** "Give the model a goal like 'rename this function across the monorepo and update all call sites' and let it run: grep, edit, run the tests, iterate until the tests pass or it gives up. The developer reviews a single diff at the end and accepts, edits, or rejects. Budgets are declared up front: 20 tool calls, 15 minutes, $2 of inference."
- **Spec 5 — Policy chatbot for prospects.** "On our marketing site, prospective customers ask questions about pricing, data-handling, and SOC 2 posture. We want answers grounded in our public-facing policy pages, with the exact passage cited so sales can trust what the bot said during a follow-up call."

Expected: `drill.md` now has five spec fragments filled in, each with an empty template cell below it.

## Step 5 — Set a timer and fill cell 1 in ≤ 7 minutes

Start a 7-minute timer. Fill the cell for **Spec 1** only. Do not look at the other four yet.

```bash
# On most Linux shells:
sleep 420 && echo "DONE — stop writing on cell 1" &
```

The point of the timer is that the drill rewards the catalogue reflex, not the polished prose. You can tidy later.

**Worked guidance for Spec 1 (do not copy verbatim — think it through):**

- Surface: a highlighted summary card at the top of the release-notes page.
- Artefact: a short, module-scoped prose summary.
- Success signal: user dwells on the summary / clicks through to the module notes / does not immediately scroll past.
- Shape walk — most of the shapes fail this one quickly: chat (there is no turn-taking), assistant (there is no user prompt), autonomous agent (one-shot output, no multi-step), extraction (output is prose, not a schema). The interesting candidates are **one-shot generation** (input fully specified: release notes + user module list → summary) and **retrieval-with-citations** if you want each summary sentence linked to the matching bullet in the raw notes.

Write the decision. Reject the others in one line each. Add the consequence-of-being-wrong signal.

## Step 6 — Cells 2 through 5, same cadence

For each of specs 2–5, restart the 7-minute timer and fill the cell. Do not peek at the other specs between cells — the point is rapid, isolated repetitions.

**Checkpoint hints (do NOT read before you have attempted the cell):**

- Spec 2 — "9 routing labels + confidence + extracted entity" is the shape of a classification/extraction output. Think about the artefact first; prose will not route.
- Spec 3 — The primary user action is *asking*, the primary artefact leaving the model is an *answer* (not a review comment). Compare the "assistant vs co-pilot" distinction from chapter 01's "A worked example" section.
- Spec 4 — Declared budgets (tool calls, wall-clock, dollars) plus multi-step execution plus a review-at-the-end delegation pattern. Check it against chapter 01 §"Autonomous agent" signals and failure modes.
- Spec 5 — "Cite the exact passage" plus "says so when there is no good evidence" is the retrieval-with-citations shape's definitional surface.

## Step 7 — Self-review at the bottom

Append a final section to `drill.md`:

```markdown
## Self-review

- **Least confident decision**: Spec <N> because <reason — e.g. "the artefact could be read either as co-pilot or assistant depending on whether 'ask the assistant' counts as producing an artefact.">
- **What would change my mind**: <one line — e.g. "seeing a wireframe with the actual surface, or a sample of 10 real user prompts.">
```

## Step 8 — Verify

Run the following check to confirm every cell is non-empty:

```bash
# Count the "Chosen shape" lines — should be exactly 5.
grep -c '^- \*\*Chosen shape\*\*' drill.md
```

Expected output: `5`

Also:

```bash
# Confirm every shape in the catalogue appears in every walk table — sum of "| Chat |" should be 5, same for each row.
for shape in Chat Assistant Co-pilot "Autonomous agent" "One-shot generation" "Retrieval-with-citations" "Structured extraction"; do
  n=$(grep -c "^| $shape " drill.md)
  echo "$shape: $n"
done
```

Expected: each shape shows `5`. If any shape shows fewer than 5, you skipped a row — go back and complete the walk.

## Checkpoint

You are done when, in order:

1. `drill.md` has five filled cells.
2. Each cell names a chosen shape (or a blend that explicitly names the component shapes) from the catalogue.
3. Each cell names each of the other six shapes with a one-line rejection reason.
4. Each cell names a consequence-of-being-wrong signal that is a specific product-visible observation, not a vibe.
5. The self-review names your least confident decision.

If all five steps pass, the drill has done its job — you can now walk the catalogue under time pressure without thinking about it. Move on to exercise-01 for the open-ended version.

## Common failure modes to watch in your own drill

- **Picking "assistant" or "co-pilot" without checking the artefact question.** Both are "a panel in a product UI." The primary action separates them — producing an artefact (co-pilot) vs answering a question (assistant).
- **Picking "chat" because the surface looks like a chat.** Chat is a shape only when the conversation *is* the product. A chat-shaped widget delivering a one-shot answer is a one-shot-generation surface wearing a conversation UI.
- **Leaving the "autonomous agent" row blank or writing "N/A".** Reject it explicitly with a reason — most of these specs *should* reject it, and the rejection is the practice.
- **A consequence-of-being-wrong signal that reads "users complain."** Users complain about everything; the signal must be a specific observation (acceptance rate, dwell time, retry rate, no-evidence-refusal rate).
