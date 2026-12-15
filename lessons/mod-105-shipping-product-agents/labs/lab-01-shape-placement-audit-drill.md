# lab-01: Shape Placement Audit Drill

**Estimated effort:** 45–60 minutes
**Covers:** [chapter 01 — Agent Shape for a Real Product Surface](../01-agent-shape-for-a-real-product-surface.md), §"Five shapes that show up in real product-agent work," §"A one-hour decision procedure," and §"Anti-patterns"

## Objective

Build the reflex of reading a one-paragraph product-agent pitch and placing it on the five-shape map in under five minutes. You will audit a pre-written pack of eight short pitches, label each with its shape (A–E), a fused shape (two shapes with two contracts), or the anti-pattern it violates, and write the smallest shape fix per pitch. The deliverable is a short memo, not a design doc — the drill is the audit, not the rebuild.

This is the pre-review drill underneath [exercise-01](../exercises/exercise-01-agent-shape-decision-for-real-surface.md). The exercise asks you to write a full decision memo defending the shape for a real surface; this lab isolates the first reflex you need before you can review someone else's PM brief with confidence — placing a surface and spotting a shape anti-pattern at a glance from a paragraph alone.

## Prerequisites

- You have read [chapter 01](../01-agent-shape-for-a-real-product-surface.md), especially §"Five shapes," §"A one-hour decision procedure," and §"Anti-patterns."
- You do **not** need a model provider or any tooling for this lab — the deliverable is a markdown memo. ~45–60 minutes of reading and writing.

## Expected outputs

- A directory `~/mod-105-lab-01/` with:
  - `audit.md` — one entry per pitch, labelling the shape (or fused composition) and the anti-pattern (if any), with the smallest shape fix per pitch.
  - `summary.md` — a short closing table (pitch × shape × anti-pattern) and a one-paragraph note on *which anti-pattern you found yourself most tempted to let slide*.

## Step 1 — Create the workspace

```bash
mkdir -p ~/mod-105-lab-01
cd ~/mod-105-lab-01
```

**Checkpoint:** `~/mod-105-lab-01` exists and is your working directory.

## Step 2 — Fix the rubric

Before you look at the pitches, write the rubric on a sheet of paper or in a scratch file. The five shapes from chapter 01 §"Five shapes," short form:

- **Shape A — Coding co-pilot.** Developer at surface; artefact is a diff; four tiers (inline / chat / composer / workspace). Blast radius bounded by version control.
- **Shape B — CX agent.** Customer-facing; artefact is a resolved case; policy-bounded catalogue of writes; hand-off to human on out-of-scope.
- **Shape C — Retrieval-with-actions.** User inside a data-rich workspace (Notion / CRM / EHR); artefact is an answer with actions applied; bounded, undoable write catalogue.
- **Shape D — Browsing agent.** User delegates a public-web task; artefact is a summary + evidence of a completed task; highest per-turn blast radius in the list.
- **Shape E — Sales / support / ops assistant.** Internal, qualified user (SDR / ops analyst / underwriter); artefact is a next-best-action the user takes. Lighter HITL than B; heavier auditability.

The five anti-patterns from §"Anti-patterns":

1. **"It's an agent, so it's the same product as our other agents."** Shapes share almost nothing at the product level; each needs its own case.
2. **Shape drift under pressure.** A composer that writes without review is a workspace agent; honour the tier contract.
3. **The undifferentiated "AI assistant."** Many shapes glued together; does none well.
4. **Fusing two shapes for engineering convenience.** B+E, A+C look similar in code but have opposite trust contracts; ship as two shapes with two contracts.
5. **Picking the shape from the model's capabilities, not the user's job.** Benchmark-first design is a demo, not a shape.

The six-question decision procedure from §"A one-hour decision procedure" is the tool you'll apply to each pitch: whose day, what artefact, how many writes unaided, who owns policy, which fixture would fail, what failure is forgiven.

A pitch is sound only when it cleanly lands on one shape (or a fused shape stated as two shapes with two contracts) *and* clears the five anti-patterns.

## Step 3 — Read the eight pitches

Paste the following into `pitches.md` in your workspace so you can annotate alongside it. Each pitch is deliberately short — closer to the length of a real PM brief than a design doc. Three of the eight are soundly-shaped (control cases); five hide one or more of the chapter-01 failures. Do not assume every pitch has a bug.

```markdown
# P1 — Developer tool at a payments company

"Our SRE team on the payments platform spends hours per week triaging alerts.
We want an agent inside PagerDuty that reads each page, correlates it against
the last 24 hours of deploys and Datadog dashboards, and either closes the
page as a known-cause duplicate or hands it to the on-call engineer with a
summary and the top three candidate root causes. Writes allowed: close a
PagerDuty incident, post a Slack message in the #payments-oncall channel.
Everything else is read-only."

# P2 — Consumer shopping assistant

"We're building an AI shopping assistant for our fashion retail site. The
agent chats with the customer about what they're looking for, recommends
items, remembers their preferences across visits, drafts and sends emails to
them with promo codes, runs their checkout, books shipping, posts about their
purchase to their social feeds, and schedules returns if needed. One
assistant, one chat window, end-to-end."

# P3 — Support agent for a subscription product

"Our customers open chats to pause, resume, or cancel their subscription;
request a refund (within the 30-day window); update billing details; or ask
how a feature works. Today a human agent handles all of these. We'd like an
agent to resolve the routine cases (pause / resume / policy-eligible refund /
billing update), hand off to a human for everything else with the full chat
history and account context on the rep's side, and always let the customer
reach a human from a visible button."

# P4 — Composer that "ships small diffs"

"We launched a Composer-tier coding agent in our IDE six weeks ago. Diff
review is where most user drop-off happens — people get tired of clicking
Accept on obvious one-line fixes. V2 ships an auto-apply mode that commits
any diff under 10 lines to the working tree without a review gate; the user
can still revert from git. The feature flag defaults to on for our pro-tier
users."

# P5 — "AI assistant" for a Notion-style doc tool

"Add an AI assistant to our docs product. It should answer questions about
the current workspace's content, edit documents on request, send emails to
collaborators, browse the web for context, and schedule meetings in the
user's calendar. One command box in the sidebar, one agent, one surface."

# P6 — Legal-review co-pilot

"Our in-house legal team spends most of their time reviewing vendor
contracts. We want an agent inside our contract-management tool that reads
the uploaded contract, surfaces non-standard clauses against our firm's
precedent library, drafts redline suggestions the lawyer edits, and (on the
lawyer's one-click approval) appends the redlines as tracked-changes to the
document. No client-facing emails, no filing with counterparties — every
output is a draft the lawyer opens and either accepts, edits, or discards."

# P7 — "Book my flights"

"The agent lives on our travel-booking site. A traveller types 'book me a
flight to Lisbon next Thursday under $600, aisle seat if possible' and the
agent searches options, picks the best match, fills the passenger details
from their profile, enters payment, and completes the purchase while they
make coffee. The traveller gets a confirmation email when it's done."

# P8 — SDR assist

"Our sales reps spend a lot of time writing follow-up emails to leads after a
call. We want an agent embedded in Salesforce that pulls the call notes,
drafts a follow-up email in the rep's voice, suggests the next-best-action
(demo, proposal, nurture), and surfaces any relevant past touches with this
account. The rep edits or accepts. No email is sent without an explicit send
click from the rep."
```

**Checkpoint:** `pitches.md` contains the eight blocks above, each annotated with its `P1`..`P8` label.

## Step 3b — Pick the clean ones first

Before auditing for failures, identify the three pitches that *do not* violate any chapter-01 anti-pattern and whose shape placement is unambiguous. This is deliberate: if you cannot pick the clean ones, your rubric is giving false positives, and that is the most expensive kind of review comment.

Jot your guess in `audit.md` as a one-line answer ("Clean: Pn, Pn, Pn.") before you write any per-pitch entries.

## Step 4 — Write the audit

Open `audit.md`. For each of the eight pitches, write an entry in this shape:

```markdown
### P1 — Payments SRE triage

**Shape:** E (sales / support / ops assistant) — an internal qualified user (the SRE on-call) is the customer of the agent; the artefact is a next-best-action (close as duplicate, or hand off with top-three candidate causes).

**Anti-patterns:** none.

**Six-question walkthrough (short):** Q1 the on-call SRE; Q2 a classified page with evidence or a hand-off packet; Q3 two bounded writes (close incident, Slack post) each with a tested blast radius; Q4 the SRE team owns policy; Q5 a historical page with a subtle non-duplicate cause; Q6 a wrong close that the SRE quickly re-opens.

**Diagnosis:** clean. The surface names a specific user (SRE on payments), a concrete artefact (triage decision + evidence), a bounded write catalogue (two tools), and a hand-off path on out-of-scope. No shape drift, no fusion, no "AI assistant" blur.

**Polish (not anti-pattern):** the "close as duplicate" write has no undo once the on-call sees a normal load — name the compensating action (`reopen_incident`) and keep it on the trace so the SRE can revert within a bounded window.
```

Three rules for your entries:

- **Name the shape and the anti-pattern number** (1–5 from the rubric above). Reviewers scan for shape letters and anti-pattern numbers before they scan for prose.
- **Walk the six-question procedure in one line per question.** If your diagnosis is more than six or seven sentences, you are writing a decision memo (that is exercise-01), not an audit.
- **The smallest shape fix is a sentence**, not a redesign. If your fix is longer than the pitch, you are rebuilding, not auditing.

For the three pitches with no anti-pattern, say so explicitly — do not leave the entry blank. "Clean" is a signal of confidence, not laziness. If one of the positive invariants is thin (the artefact is under-specified, the policy owner is implicit, the hand-off path is unstated), note it as a *polish* rather than an anti-pattern.

Write entries for P1 through P8 before you compare with the reference.

## Step 5 — Check your audit against the reference

After your audit is written, compare against the reference. Do **not** read this before step 4 — the drill fails if you reverse-engineer the answers.

Click through the collapsible when ready:

<details>
<summary>Reference audit</summary>

- **P1 — Payments SRE triage.** Shape E. Clean. Named internal user, concrete artefact, bounded writes with a hand-off path. Polish: the "close as duplicate" write's compensating action (`reopen_incident`) should be surfaced in the trace.
- **P2 — Consumer shopping assistant.** Anti-pattern 3 ("The undifferentiated 'AI assistant'"). The pitch collapses *at least* four shapes into one "assistant": CX chat (B), retrieval-with-actions over the catalogue (C), a browsing / checkout agent (D), and an outbound-communications agent (write to email and to the customer's social feeds — high blast-radius Shape B writes that need confirmation UX, not an unattended run). Shape fix: pick one specific user job for v1 — most likely a Shape B chat concierge with a bounded write catalogue (promo application, order status, return initiation) and a hand-off to a human. The checkout agent, the social-post agent, and the open-ended browsing agent are separate shapes that need separate contracts; defer them.
- **P3 — Subscription support agent.** Shape B. Clean. Policy-bounded catalogue of writes (pause, resume, refund-in-window, billing update), explicit hand-off path with warm context transfer, user-visible "reach a human" escape. The six questions land cleanly. Polish: the refund-in-window check belongs in a policy layer the retrieval layer can find, not in the agent prompt.
- **P4 — "Ships small diffs" composer.** Anti-pattern 2 ("Shape drift under pressure"). A composer-tier surface (Shape A, tier 3) has a diff-review gate by definition; a surface that writes without the user reviewing the diff is a workspace-tier agent (tier 4) with a different UX contract, a different trust model, and different eval and HITL requirements. The "under 10 lines" threshold is the smell — the tier ladder has four contracts; pick one and honour it. Shape fix: either (a) keep the review gate and accept the UX friction, (b) ship an explicit tier-4 workspace mode with its own review artefact (e.g. a per-task summary the user accepts before merge) and its own eval, or (c) split the surface so small edits go through an inline-tier UX (acceptance keystroke) and multi-line changes go through composer review. Do not quietly cross tiers under a feature flag.
- **P5 — "AI assistant" for a Notion-style doc tool.** Anti-pattern 3 ("The undifferentiated 'AI assistant'") stacked with anti-pattern 1 ("It's an agent, so it's the same product as our other agents"). The pitch fuses Shape C (retrieval-with-actions over the workspace), Shape B (outbound email), and Shape D (browsing) into "one agent." Shape fix: pick Shape C (retrieval-with-actions) as the surface, with a bounded write catalogue scoped to the workspace (edit a document block, add a comment, create a task). Email-to-collaborators, outbound browsing, and calendar scheduling are each separate shape decisions with their own blast radii and confirmation UX; defer them until the Shape C surface is working and measured.
- **P6 — Legal-review co-pilot.** Shape C (retrieval-with-actions) with Shape E overlap (the user is a professional in-house lawyer; the policy is the firm's precedent library). Clean. Bounded write (append redlines as tracked changes), professional reviewer gate on every output (the lawyer accepts / edits / discards), no outbound-client actions. Polish: the "one-click approval" for appending redlines should render the exact tracked-changes diff before the append fires — that is the confirmation-UX dry-run shape from mod-104 / chapter 03, not just a button.
- **P7 — "Book my flights."** Anti-pattern 5 ("Picking the shape from the model's capabilities, not the user's job") stacked with a shape-D blast-radius failure. The pitch has the agent complete a purchase *while the user makes coffee* — the whole point of the browsing-agent shape is that writes with no undo (a charged credit card, a booked flight) sit behind an explicit user confirmation before the agent executes them, not after the fact. Shape fix: narrow the shape to Shape D with a hard confirmation step — the agent searches, fills, and pauses at the final purchase screen (with the fare, the route, the baggage policy, and the total rendered); the user clicks Purchase. "The agent did the thing" summary alone is not a confirmation. The chapter's explicit rule ("basket at checkout, not 'we bought it for you'") applies.
- **P8 — SDR assist.** Shape E. Clean. Qualified internal user (sales rep), structured next-best-action, no send-without-click. Polish: the pitch does not state what the SDR-assist agent *does not* do (cold outbound to new leads without a prior touch; list-level send-all); name those exclusions in the write-up so the surface does not quietly drift into Shape B (CX) when a PM asks for "one more feature."

Clean set: P1, P3, P6, P8. (Four clean, not three — the "pick three" instruction in step 3b is a prompt to commit before counting; being conservative and picking three forces a tie-break that exposes which clean pitch you least believe in. If your three are a subset of {P1, P3, P6, P8}, your rubric is calibrated.)

</details>

If your audit misses any item on the reference, the gap is the reflex to work on. The common ones:

- **Calling P4 clean because "revert from git is cheap."** The chapter's shape-drift anti-pattern is exactly about this argument. Version control makes a tier-4 shape *survivable*; it does not make a tier-3 shape and a tier-4 shape the same product.
- **Calling P2 or P5 "Shape B" or "Shape C" and moving on.** Both pitches are the undifferentiated "AI assistant" anti-pattern; placing them on a single shape without flagging the fusion is the exact failure the anti-pattern names.
- **Missing the blast-radius flip in P7.** "The agent did the thing while you made coffee" sounds friendly in a PM brief and reads as a shipped incident in a design review. The browsing-agent shape's rule is that writes with no undo are gated by confirmation *before*, not acknowledged *after*.

**Checkpoint:** `audit.md` has eight entries covering P1–P8. Each entry names a shape (or fused shape stated as two shapes with two contracts), names any anti-pattern by number, walks the six-question procedure in one line per question, and offers the smallest shape fix.

## Step 6 — Write the summary

Open `summary.md` and produce a two-part artefact.

**Part 1 — the shape × anti-pattern matrix.** One row per pitch, columns for the shape(s) and the five anti-patterns (1–5). Mark the shape(s) with the shape letter; mark anti-pattern cells with `x` (violates) or blank (clean). The clean rows should have a single shape letter and no `x`s; the dirty rows should have an `x` in exactly the anti-pattern(s) the pitch violates.

```markdown
| Pitch              | Shape | 1 (same-product) | 2 (tier drift) | 3 (undiff. assistant) | 4 (fused-for-eng) | 5 (shape from capability) |
|--------------------|-------|:-:|:-:|:-:|:-:|:-:|
| P1 payments SRE    | E     |   |   |   |   |   |
| P2 shopping asst.  | (B+C+D blended) |   |   | x |   |   |
| P3 subs support    | B     |   |   |   |   |   |
| P4 "small diffs"   | A (tier-drift to 4) |   | x |   |   |   |
| P5 Notion AI       | (C+B+D blended) | x |   | x |   |   |
| P6 legal co-pilot  | C+E   |   |   |   |   |   |
| P7 book my flights | D (shape-from-capability) |   |   |   |   | x |
| P8 SDR assist      | E     |   |   |   |   |   |
```

(Your matrix should match the reference unless you spotted something extra — it is fine to be stricter; the drill is about not being more permissive. If you want a seventh column for a polish note that is below the anti-pattern bar, add one.)

**Part 2 — the honest paragraph.** One short paragraph (three to five sentences) answering: *which of the five anti-patterns did you feel most tempted to let slide, and what argument did you have to overrule?* Example shape, in your own words:

> "P4's 'under 10 lines' threshold felt like a reasonable UX escalation — most of the composer's output really is small, and the diff-review clicks really are tedious. What I had to remind myself is that the chapter-01 four-tier ladder is the shape, not the clip length; by auto-applying anything, the surface is a tier-4 workspace agent in the clothes of a tier-3 composer, and the first tier-4 incident will land against a tier-3 UX. The right argument against the threshold is not 'the threshold is too generous' but 'the threshold is the wrong primitive' — the primitive is the tier contract, not the diff size."

That paragraph is the reflex the drill cements. The anti-pattern you are tempted to forgive is the one that ships to production.

## Checkpoint (lab-level)

You are done when all of the following hold:

1. `audit.md` has eight entries covering P1–P8. Each entry either names at least one anti-pattern with its rubric number and offers the smallest shape fix, or says "clean" and names the six-question answers that clear it.
2. The clean pitches you picked are a subset of the reference set (P1, P3, P6, P8).
3. `summary.md` has the shape × anti-pattern matrix and the honest paragraph.
4. You did not read the reference section before writing your audit.

If all four hold, you have the reflex chapter 01 asks for: *reading a product-agent pitch the way a design reviewer will — not as "here's what the PM meant," but as "here's the surface, here is the shape it is, and here is the shape it should be."*

## Common failure modes to watch in your own run

- **Scanning for "what does it do" instead of "what shape is it."** A pitch can describe the agent's capabilities in detail and still fuse two shapes with two contracts. The shape question is about the user's job and the write posture, not the feature list.
- **Letting the words "assistant" or "co-pilot" set the shape.** Neither word is a shape. P2 and P5 both call themselves "assistants"; they are five-shape stews. P6 calls itself a "co-pilot"; it is a clean Shape C+E composition.
- **Over-fusing.** Not every pitch that mentions two user types is a fused shape. P1 mentions the SRE team *and* the on-call engineer — same user role, one shape. The fusion anti-pattern is about two user populations with inverted trust contracts (B+E, customer vs. employee), not about one user population with multiple hats.
- **Under-fusing.** Not every pitch with one user role is a clean single shape. P7's traveller is one user; the pitch still crosses blast-radius lines by removing the final confirmation step. Fusion-check and blast-radius-check are separate audits.
- **Missing the shape-drift pattern (P4) because version control exists.** "Revert from git is cheap" is the argument P4 makes for itself; the chapter's rule is that revert does not reconcile the UX contract, the eval discipline, or the user's trust model. Tier drift is a shape failure whether the blast radius is small or not.
- **Picking three clean pitches by averaging.** Step 3b asks for three to force a tie-break; four of the pitches are clean, and your three should be your three *most-confident* clean picks, not your three *least-dirty* dirty picks.
