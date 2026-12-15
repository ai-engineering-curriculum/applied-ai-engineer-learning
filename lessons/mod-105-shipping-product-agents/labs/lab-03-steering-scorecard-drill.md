# lab-03: Steering Scorecard Dry-Run Drill

**Estimated effort:** 45–60 minutes
**Covers:** [chapter 03 — Human-in-the-Loop, Kill Switches, and Steering UX](../03-human-in-the-loop-and-steering-ux.md), §"The six affordances, at product-agent altitude," §"The confirmation UX for high-blast-radius writes," §"The kill-switch runbook," and §"The applied engineer's steering scorecard"

## Objective

Build the reflex of walking the chapter-03 seven-question steering scorecard against a one-page product spec in under half an hour, naming each gap with the anti-pattern it corresponds to and the smallest fix that would unblock it in a real design review. You will audit a pre-written spec for a mid-market campaign-ops agent (a lightly disguised cousin of exercise-03's running example), fill a seven-row scorecard, and write a short "blockers vs. polish" triage. The deliverable is a short memo, not a shipped runtime — the drill is the scorecard, not the implementation.

This is the pre-implementation drill underneath [exercise-03](../exercises/exercise-03-human-in-the-loop-and-kill-switch-ux.md). The exercise asks you to build the `SteeringHandle`, the `KillSwitch`, the UI surface, and the runbook end-to-end; this lab isolates the reflex you need before you can walk into the design review and say "the kill-switch section is a blocker" with confidence — reading a spec against the scorecard and naming which of the seven questions does not yet have an answer in code.

## Prerequisites

- You have read [chapter 03](../03-human-in-the-loop-and-steering-ux.md), especially §"The six affordances," §"The confirmation UX for high-blast-radius writes," §"The kill-switch runbook," §"The applied engineer's steering scorecard," and §"Anti-patterns."
- You do **not** need a model provider or any tooling for this lab — the deliverable is a markdown memo. ~45–60 minutes of reading and writing.

## Expected outputs

- A directory `~/mod-105-lab-03/` with:
  - `scorecard.md` — the seven-row scorecard filled against the provided spec, with per-row verdict (pass / blocker / polish), the anti-pattern (if any), and the smallest fix.
  - `summary.md` — a short closing table (question × verdict × anti-pattern) and a one-paragraph note on *which blocker was the easiest to let slide and what argument you had to overrule*.

## Step 1 — Create the workspace

```bash
mkdir -p ~/mod-105-lab-03
cd ~/mod-105-lab-03
```

**Checkpoint:** `~/mod-105-lab-03` exists and is your working directory.

## Step 2 — Fix the rubric

Before you look at the spec, write the rubric on a sheet of paper or in a scratch file. The seven-question scorecard from chapter 03 §"The applied engineer's steering scorecard":

1. **Progress** — what does the user see while the agent works?
2. **Cancel** — what happens when the user hits cancel *now*?
3. **Undo** — for each tool with a side effect, name the compensating action. If none, name the confirmation gate.
4. **Resume** — if the user closes the tab, what state persists? Where does it live? How do they resume?
5. **Hand-off** — when the agent gives up (or policy says "hand off"), what does the human receive?
6. **Kill-switch** — what switches exist, who flips them, how fast does the surface honour the flip?
7. **Confirmation** — which tools require explicit user approval? What does the approval UI show?

The seven anti-patterns from §"Anti-patterns" (number them 1–7 — you'll label the scorecard rows against this list):

1. **The spinner-only surface.** No progress detail, no cancel, no trace.
2. **Cancel-that-doesn't-cancel.** The button dismisses the UI but the agent keeps working in the background.
3. **Cancel-as-undo.** Cancelling after a side-effecting write unsends nothing but the UI implies it did.
4. **The unreviewable batch write.** No batch undo for a batched edit.
5. **The cold-transfer hand-off.** The receiver sees a blank page; the user re-explains everything.
6. **Confirmation modal fatigue.** Every tool call is a modal; users click through them all.
7. **The kill-switch that requires a deploy.** No real kill-switch; on-call reaches for scorched earth.

A scorecard row *passes* when the spec names a concrete UX answer in code (not in prose). A row is a *blocker* when the spec has an anti-pattern (or no answer). A row is *polish* when the spec names an answer but the answer is thin and not yet an incident.

## Step 3 — Read the spec

Paste the following into `spec.md` in your workspace so you can annotate alongside it. This is a one-page PM brief for a campaign-ops agent that has been handed to you as the applied engineer. Your job is not to redesign it — your job is to walk the scorecard against it, name the gaps, and prepare the design-review points.

```markdown
# Spec: Campaign-Ops Agent v0.9 — Design Review Candidate

## Surface

An agent embedded in the marketing team's campaign tool for a mid-market
SaaS. The marketer types "draft a Q3 promo email for the enterprise segment,
cross-reference last quarter's conversion data, and schedule the send for
next Tuesday 9am."

The agent may:

- Read the CRM (segment definitions, recipient counts).
- Read the analytics warehouse (conversion data).
- Draft a promo (structured: subject, preview text, body, CTA).
- Send the promo to the audience segment.
- Schedule the send in the campaign tool.
- Post a notification to the #marketing-campaigns Slack channel.

## Context

- Marketing already had one incident: a prior agent sent a promo to the
  wrong segment and leadership had to apology-email 40,000 customers.
- Product leadership would like an "auto-schedule" mode for senior
  marketers to skip confirmation on low-risk campaigns.
- Security has asked for an "incident response" story for the surface.
- The engineering team wants to ship v1 in the next sprint.

## v0.9 design choices

**UX.** A chat-style side panel in the campaign tool. While the agent
works, the panel shows a spinner labelled "Working…" If the user clicks the
X on the panel, the chat closes and the current task is cancelled.

**Tooling.** The six tool calls above are implemented behind a single
"orchestrator" tool wrapper that chooses which underlying API to hit. The
wrapper logs tool calls for audit. The `send_promo` tool is the only write
with no undo; every other write is idempotent and has a corresponding
`undo_X` tool that the agent can call.

**Confirmation.** When the agent is about to call `send_promo`, the panel
shows a modal: "The agent wants to send this promo to the Enterprise
segment. Approve?" with Approve and Cancel buttons. The agent can only
proceed on Approve.

**Session.** The agent's state (messages, retrieved data, draft) lives in
the browser tab. If the user closes and reopens, the surface starts a new
session.

**Kill-switch.** If something goes wrong at launch, on-call pages the
on-call engineer who rolls back the deploy. CI-to-prod takes ~15 minutes.

**Hand-off.** If the agent cannot complete a task, it shows the message
"I couldn't do this; please contact your campaign manager" and the user
emails their manager.

**Auto-schedule mode.** v0.9 does not ship it; a feature flag is reserved.
Senior marketers will be opted in during v1 via a config value.

## Metrics

- Drafts produced per day.
- Sends scheduled per week.
- "User satisfaction" rating at the end of each session (thumbs up / thumbs
  down).

## Open questions (listed by PM, not blockers in their view)

- Should the chat panel show the agent's intermediate steps? "Working…" is
  terse; some marketers have asked what the agent is doing.
- Is one modal before a send enough, or do we need a second confirm step?
- The Slack notification tool posts as the agent's bot user; if the
  notification is wrong, there is no undo in Slack.
```

**Checkpoint:** `spec.md` contains the brief above.

## Step 3b — Score once at a glance

Before filling the scorecard row by row, make a quick pass: of the seven questions, how many does the spec answer *in code*, how many does it dodge, and how many does it answer with an anti-pattern? Write a one-liner in `scorecard.md` as a prediction ("At-a-glance: 2 pass, 4 blockers, 1 polish."). You will compare against your fully-reasoned scorecard after step 4 to see how reliable your first-pass reading is.

## Step 4 — Fill the scorecard

Open `scorecard.md`. Fill one row per question, in this shape:

```markdown
### Q1 — Progress

**Spec's answer:** A spinner labelled "Working…" in the side panel.

**Verdict:** blocker.

**Anti-pattern:** 1 ("The spinner-only surface").

**Diagnosis:** The spec answers Q1 with the exact failure mode the chapter
names. The agent reads from the CRM, queries the warehouse, drafts an
email, and schedules a send — a multi-step task that may take tens of
seconds. A spinner-only surface over that duration produces user
abandonment or distrust; the runtime almost certainly emits step events
that the surface is choosing not to render.

**Smallest fix:** Expose the chapter-03 two-tier progress shape in the side
panel — a user-language summary of the current step
(`"Reading conversion data for the Enterprise segment…"`), an expandable
detail view with redacted tool args + returns, elapsed time, and a "taking
longer than usual" indicator at p90. Every step the agent takes is a
`StepEvent` the UI subscribes to; the summary strings live on the tool
schemas, not in the UI.
```

Four rules for your rows:

- **Name a verdict** — `pass`, `blocker`, `polish`. Reviewers scan for verdicts.
- **If you call a blocker, name the anti-pattern number (1–7) from the rubric.** Blockers without anti-pattern references are debatable in the review; blockers with them are precise.
- **The smallest fix is a code- or UX-level sentence**, not a redesign. If your fix is longer than the row of the spec it corrects, you are proposing a refactor, not a fix.
- **For polish, say what thinness you spotted and what would upgrade it to a pass.** Polish rows are where "it works today, it will break in a month" lives.

Walk Q1 through Q7 in order. Do not skip ahead to Q6 (kill-switch) because the anti-pattern is obvious; the discipline is in walking all seven.

## Step 5 — Check your scorecard against the reference

After your scorecard is written, compare against the reference. Do **not** read this before step 4 — the drill fails if you reverse-engineer the answers.

Click through the collapsible when ready:

<details>
<summary>Reference scorecard</summary>

- **Q1 — Progress → blocker (anti-pattern 1).** The spinner-only surface. Fix: the chapter-03 two-tier progress shape (summary + expandable detail, elapsed time, slow-step indicator) driven by `StepEvent`s. The spec's own open question ("should the chat panel show the agent's intermediate steps?") is the design review politely asking for the fix.
- **Q2 — Cancel → blocker (anti-pattern 2, "Cancel-that-doesn't-cancel"; and the tab-close-as-cancel coupling is anti-pattern 2 compounded with session loss).** The spec says "if the user clicks the X on the panel, the chat closes and the current task is cancelled" — in-process this is wishful thinking unless the runtime propagates a cancellation signal into every in-flight LLM and tool call within a bounded time. Closing a UI panel is a UI event; cancelling a backend task is a runtime event; the spec conflates them. Fix: a `SteeringHandle.cancel(reason)` signal exposed by the runtime, invoked by the X button *and* by an explicit Cancel button (so closing the panel does not have to be destructive), propagated into every in-flight call within a bounded SLA (5 seconds from the chapter-03 running example). The UI's post-cancel state is the legible aftermath: what did happen, what did not, options to resume / edit / discard.
- **Q3 — Undo → polish on reads/idempotent writes, blocker on `send_promo` and the Slack notification.** The spec's claim ("every other write has a corresponding `undo_X`") is sound posture for the compensable writes. The gap is the write with no undo (`send_promo`) and the write with a bounded undo (Slack, which has a retract window). Anti-pattern 3 ("Cancel-as-undo") is the risk as long as the surface's language suggests cancel = undo. Fix: every visible write in the trace has an undo button wired to the compensating action, dimmed or absent where none exists; the two un-compensable writes (`send_promo`, Slack post-after-retract-window) are gated by confirmation *before* the write (that is Q7), not by an illusion of undo *after*. The spec's own open question on Slack undo is the design review politely asking for the fix.
- **Q4 — Resume → blocker.** "The agent's state lives in the browser tab" is the chapter-03 "I closed the tab" tragedy, named explicitly. Fix: checkpoint the session (messages, retrieved data, draft, current step) to durable server-side storage on each state transition; expose an `In progress` list the user can re-attach to; survive a browser close *and* a process restart. If the surface is above the coding-inline tier (and this one is, as a Shape E ops assistant with multi-minute tasks), the agent lives on the server, not in the tab.
- **Q5 — Hand-off → blocker (anti-pattern 5, "The cold-transfer hand-off").** "Email your campaign manager" is the cold-transfer anti-pattern in its purest form — the user is dumped into a new channel with no context; the receiver (a human manager) opens a blank email thread; the sender has to re-explain the task. Fix: a `hand_off_to(role)` affordance that packages the session (trace, retrieved data, draft, reason for hand-off) and surfaces it to the receiver in the same UI, not as an external email. The receiver sees the full context in the same pane; the sender knows the receiver received it.
- **Q6 — Kill-switch → blocker (anti-pattern 7, "The kill-switch that requires a deploy").** "Roll back the deploy" is scorched earth, and 15 minutes of CI is 15 minutes of broken writes. Security's "incident response story" ask is the design review politely asking for the fix. Fix: ship a real kill-switch on day one — multiple scopes (global / per-tenant / per-tool / per-user), stored in a config/flag service the runtime consults on each request, honoured within a bounded SLA (10 seconds from the chapter-03 running example), with a legible user-facing message when it fires and an audit log of every flip. Pair it with the §"The kill-switch runbook" four-part runbook before launch (symptoms → switch, blast-radius-per-switch, communication template, re-enable checklist). The runbook is a document; the switches are code; both are versioned.
- **Q7 — Confirmation → blocker (anti-pattern — the legibility failure from §"The confirmation UX for high-blast-radius writes").** The modal "The agent wants to send this promo to the Enterprise segment. Approve?" is rubber-stamping, not confirmation: it hides the artefact the recipient will see (subject, body, CTA, audience preview, total count). It is also silently bypass-able if the auto-schedule flag flips at v1 without a gesture-backed `user_confirmed` sentinel. Fix: the confirmation UI renders the exact email as the recipient will see it, plus the audience list preview (first N recipients + total count, read from the CRM *at confirmation time* so CRM changes between draft and confirm are visible), approval is enforced by an explicit gesture that produces the `user_confirmed: Literal[True]` sentinel the schema validator requires (the mod-104 pattern surfaced in chapter 03 §"The confirmation UX"), and the runtime rejects any approval event that lacks a valid gesture token. The auto-schedule flag does not weaken this gate; it changes *which* senior role is authorised to produce the gesture, not whether a gesture is required.

Overall: 0 pass, 7 blockers / polish-with-blockers. The spec is not ready for v1. A design-review version of this scorecard is a go/no-go memo.

</details>

If your scorecard misses any row on the reference, the gap is the reflex to work on. The common ones:

- **Calling Q2 a pass because the spec uses the word "cancelled."** The word is not the signal; the signal is the runtime propagation. Treat "cancel on tab close" as the exact shape §"Cancel" names as broken, not as an answer.
- **Scoring Q3 a pass because most writes have `undo_X`.** Partial coverage is not coverage. The question is whether every visible write has an undo *or* a confirmation gate; one write with no undo and no confirmation is a blocker for Q3 and Q7 together.
- **Treating Q4 as a polish because "most users don't close the tab."** The chapter-03 rule is that if your agent's state lives in a tab, you do not have resume — this is architecture, not UX. Scoring it a polish is the specific failure the chapter is written to prevent.
- **Reading Q6 as "security's concern, not mine."** Kill-switch is the applied engineer's job; security is a stakeholder, not an owner. If the spec hands kill-switch to a rollback, the applied engineer is the one who shipped the gap.
- **Seeing the "AI assistant" words in the PM spec and forgiving anti-pattern 1 on Q7.** "Approve?" is rubber-stamping whether the tool is one's first agent surface or one's fiftieth. The chapter's rule is "rare, specific, and honest"; a modal that is rare without being specific is still safety theatre.

**Checkpoint:** `scorecard.md` has seven rows covering Q1–Q7. Each row names a verdict (pass / blocker / polish), the anti-pattern number if applicable, and the smallest fix.

## Step 6 — Write the summary

Open `summary.md` and produce a two-part artefact.

**Part 1 — the question × verdict matrix.** One row per scorecard question.

```markdown
| Q | Affordance    | Verdict | Anti-pattern | One-line fix                                                   |
|---|---------------|---------|--------------|----------------------------------------------------------------|
| 1 | Progress      | blocker | 1            | Two-tier progress driven by `StepEvent`s.                      |
| 2 | Cancel        | blocker | 2            | `SteeringHandle.cancel` propagates within a 5s SLA.            |
| 3 | Undo          | blocker | 3 (risk)     | Compensating action per write; no-undo tools gated by Q7.      |
| 4 | Resume        | blocker | —            | Server-side session state; cross-device re-attach.             |
| 5 | Hand-off      | blocker | 5            | `hand_off_to(role)` with full context transfer in-surface.     |
| 6 | Kill-switch   | blocker | 7            | Flag-service switches at 4 scopes + runbook, 10s SLA.          |
| 7 | Confirmation  | blocker | — (§Confirm) | Dry-run render + gesture-backed `user_confirmed` sentinel.     |
```

(Your matrix should match the reference unless you spotted something extra; a tighter call than the reference is fine, a more permissive one is the failure the drill is for.)

**Part 2 — the honest paragraph.** One short paragraph (three to five sentences) answering: *which blocker was easiest to let slide, and what argument did you have to overrule?* Example shape, in your own words:

> "Q3 was the hardest to call a blocker. Five of the six tools have real `undo_X` compensating actions; the spec's language is confident; and the only clean gap is `send_promo`, which the spec already routes through the confirmation modal. What I had to remind myself is that one un-compensable write with a rubber-stamp modal is exactly the shape of the 40,000-apology-email incident the PM named in the context section. The chapter-03 rule is that undo and confirmation are two separate affordances and that an un-compensable write with a weak confirmation is both a Q3 and a Q7 blocker, not a Q3 pass because most writes have compensation."

That paragraph is the reflex the drill cements. The blocker you let slide in the scorecard is the one that ships in v1.

## Checkpoint (lab-level)

You are done when all of the following hold:

1. `scorecard.md` has seven rows covering Q1–Q7. Each row names a verdict, the anti-pattern number if applicable, and the smallest fix.
2. The verdicts you called are a subset-or-superset of the reference's seven blockers — in other words, you did not call any row a pass that the reference calls a blocker.
3. `summary.md` has the question × verdict matrix and the honest paragraph.
4. You did not read the reference section before writing your scorecard.

If all four hold, you have the reflex chapter 03 asks for: *reading a product-agent spec the way a design reviewer will — not as "the surface is close enough," but as "here is the seven-question scorecard; here is the row that fails; here is the one-line fix the author can apply before next review."*

## Common failure modes to watch in your own run

- **Scoring the spec's prose instead of its code story.** A PM brief that *says* "every write has an undo" is not the same as a tool catalogue that actually ships compensating actions. The scorecard is about what is *in code* (or will be by freeze), not what is in the brief.
- **Rewarding the spec's own open questions.** The spec lists three open questions that are each exactly the shape of a scorecard blocker. The right read is "the author knows" — the open question is the design review politely asking you to flag it. It does not count as an answer until a concrete fix is proposed.
- **Treating v0.9 as "it's only a preview."** The scorecard applies before code freeze; v0.9 is the window the chapter's "seven questions in design review" rule is for. A blocker that goes into v1 is a blocker that ships.
- **Confusing cancel-as-close with cancel.** The spec's "if the user clicks X, the task is cancelled" is a UI claim without a runtime claim — if cancel is not a runtime signal with a bounded propagation SLA, closing the panel is dismissing the UI while the backend keeps burning tokens and sending emails.
- **Missing the auto-schedule timebomb on Q7.** v0.9 does not ship auto-schedule; v1 does. A confirmation UX whose sentinel can be synthesised when a flag flips is a shipped incident one release later; the scorecard applies against the known trajectory, not only the current snapshot. Mark it on Q7 even though v0.9 is "safe."
