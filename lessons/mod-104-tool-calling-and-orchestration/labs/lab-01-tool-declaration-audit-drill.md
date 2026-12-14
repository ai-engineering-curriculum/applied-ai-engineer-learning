# lab-01: Tool Declaration Audit Drill

**Estimated effort:** 45–60 minutes
**Covers:** [chapter 01 — Tool Schema and the Side-Effect Boundary](../01-tool-schema-and-side-effect-boundaries.md), §"The four things a tool schema must state," §"Naming as a first-class concern," §"Side-effect boundaries," and §"Anti-patterns"

## Objective

Build the reflex of reading a tool declaration the way a reviewer reads one: as a public API against a non-deterministic caller. You will audit a pre-written pack of eight tool declarations, label each against the six anti-patterns from chapter 01, and write the smallest fix per declaration. The output is a short memo, not a full rewrite — the drill is the audit, not the rebuild.

This is the pre-review drill underneath [exercise-01](../exercises/exercise-01-tool-schema-design-and-argument-validation.md). The exercise asks you to ship three tools end-to-end with Pydantic sources, handlers, and an adversarial test suite; this lab isolates the first reflex you need before you can review someone else's PR with confidence — spotting an anti-pattern at a glance from the declaration alone.

## Prerequisites

- You have read [chapter 01](../01-tool-schema-and-side-effect-boundaries.md), especially §"Anti-patterns" and §"Naming as a first-class concern."
- You do **not** need a model provider or any tooling for this lab — the deliverable is a Markdown memo. ~45 minutes of reading and writing.

## Expected outputs

- A directory `~/mod-104-lab-01/` with:
  - `audit.md` — one entry per tool declaration, labelling which chapter-01 anti-patterns (if any) it violates and naming the smallest schema or description fix.
  - `summary.md` — a short closing table (tool × anti-pattern) and a one-paragraph note on *which anti-pattern you found yourself most tempted to let slide*.

## Step 1 — Create the workspace

```bash
mkdir -p ~/mod-104-lab-01
cd ~/mod-104-lab-01
```

**Checkpoint:** `~/mod-104-lab-01` exists and is your working directory.

## Step 2 — Fix the rubric

Before you look at the declarations, write the rubric on a sheet of paper or in a scratch file. The six anti-patterns from chapter 01 §"Anti-patterns":

1. **Free-text where the domain is finite.** A `str` field where the real domain is an enum.
2. **`additionalProperties: true` (or unset)** — model-invented extras pass through.
3. **Optional idempotency** on a side-effecting tool, or no idempotency field at all.
4. **Auth checked in the tool description, not in code.** "Only call when user has role X" as a sentence.
5. **The mega-write-tool.** One tool bundling multiple distinct side effects (`manage_X(action, ...)`).
6. **Names that hide side effects.** `finalize_*`, `sync_*`, verbless nouns that don't name the write.

Plus the three positive invariants the chapter demands every declaration state:

- A plain-English description of **what the tool is for** (one or two sentences), used for tool selection.
- The **side-effect posture** in the description — named in the first sentence, in caps if it charges money / sends email / deletes.
- The **return shape** (typed or spelled out in prose where the provider doesn't take a return schema).

A declaration is sound only when it clears all six anti-patterns *and* states the three positives.

## Step 3 — Read the eight declarations

Paste the following into `declarations.md` in your workspace so you can annotate alongside it. Each entry is deliberately short — closer to the length of a real tool declaration than to a design doc — and each one hides one or more of the chapter-01 failures. Three of the eight are clean (no anti-pattern) and are the control; do not assume every tool has a bug.

```python
# T1 — refunds
ISSUE_REFUND_TOOL = {
    "name": "process_order",
    "description": "Process a customer's order. Handles refunds, cancellations, and partial fulfilment.",
    "input_schema": {
        "type": "object",
        "properties": {
            "order_id":     {"type": "string"},
            "action":       {"type": "string"},
            "amount_cents": {"type": "integer"},
            "reason":       {"type": "string"},
        },
        "required": ["order_id", "action"],
    },
}


# T2 — ticket search
SEARCH_TICKETS_TOOL = {
    "name": "search_tickets",
    "description": (
        "Search Zendesk tickets by query, status, and time window. "
        "Returns { tickets: Ticket[], next_cursor: string | null }. "
        "Read-only."
    ),
    "input_schema": {
        "type": "object",
        "properties": {
            "query":       {"type": "string"},
            "status":      {"type": "string",
                             "enum": ["open", "pending", "solved", "closed"]},
            "created_after":  {"type": "string", "format": "date-time"},
            "created_before": {"type": "string", "format": "date-time"},
            "limit":       {"type": "integer", "minimum": 1, "maximum": 50,
                             "default": 10},
        },
        "additionalProperties": False,
    },
}


# T3 — bulk email
SEND_BULK_EMAIL_TOOL = {
    "name": "send_bulk_email",
    "description": (
        "Send an email to a list of recipients. Only call this tool when the "
        "user is an admin."
    ),
    "input_schema": {
        "type": "object",
        "properties": {
            "recipients": {"type": "array", "items": {"type": "string"}},
            "subject":    {"type": "string"},
            "body":       {"type": "string"},
        },
        "required": ["recipients", "subject", "body"],
    },
}


# T4 — calendar invite send
SEND_MEETING_INVITE_TOOL = {
    "name": "send_meeting_invite",
    "description": (
        "THIS SENDS EMAIL / CALENDAR INVITES. No undo. "
        "Sends the invite for a previously-proposed meeting to all invitees. "
        "Returns { status: 'sent' | 'duplicate_key', invite_id: string }. "
        "The same idempotency_key will never send a second invite."
    ),
    "input_schema": {
        "type": "object",
        "properties": {
            "proposal_id": {"type": "string",
                             "pattern": "^prop_[A-Za-z0-9]{16}$"},
            "idempotency_key": {"type": "string", "minLength": 8, "maxLength": 64},
            "user_confirmed":  {"type": "boolean", "const": True},
        },
        "required": ["proposal_id", "idempotency_key", "user_confirmed"],
        "additionalProperties": False,
    },
}


# T5 — docs finalisation
FINALIZE_DOCUMENT_TOOL = {
    "name": "finalize_document",
    "description": "Finalize a draft document.",
    "input_schema": {
        "type": "object",
        "properties": {
            "document_id": {"type": "string"},
        },
        "required": ["document_id"],
        "additionalProperties": False,
    },
}


# T6 — customer lookup (read)
LOOKUP_CUSTOMER_TOOL = {
    "name": "lookup_customer",
    "description": (
        "Look up a customer by customer_id. "
        "Returns { tier: 'free' | 'pro' | 'enterprise', region: string, "
        "current_outage: boolean }. Read-only."
    ),
    "input_schema": {
        "type": "object",
        "properties": {
            "customer_id": {"type": "string",
                             "pattern": "^cus_[a-f0-9]{24}$"},
        },
        "required": ["customer_id"],
        "additionalProperties": False,
    },
}


# T7 — slack post
POST_SLACK_MESSAGE_TOOL = {
    "name": "post_slack_message",
    "description": (
        "Post a message to a Slack channel on behalf of the calling user."
    ),
    "input_schema": {
        "type": "object",
        "properties": {
            "channel": {"type": "string",
                         "pattern": "^[CG][A-Z0-9]{8,}$"},
            "text":    {"type": "string", "maxLength": 4000},
            "metadata": {"type": "object"},
        },
        "required": ["channel", "text"],
    },
}


# T8 — bulk customer update
UPDATE_CUSTOMERS_TOOL = {
    "name": "update_customers",
    "description": (
        "Update one or more customer records. Takes a list of patches. "
        "Each patch names a customer_id and the fields to set."
    ),
    "input_schema": {
        "type": "object",
        "properties": {
            "patches": {
                "type": "array",
                "items": {"type": "object"},
                "maxItems": 500,
            },
        },
        "required": ["patches"],
    },
}
```

**Checkpoint:** `declarations.md` contains the eight blocks above, each annotated with its `T1`..`T8` label.

## Step 3b — Pick the clean ones first

Before auditing for flaws, identify the three declarations that *do not* violate any chapter-01 anti-pattern. This is deliberate: if you cannot pick the clean ones, your rubric is giving false positives, and that is the most expensive kind of review comment.

Jot your guess in `audit.md` as a one-line answer ("Clean: Tn, Tn, Tn.") before you write any per-tool entries.

## Step 4 — Write the audit

Open `audit.md`. For each of the eight tools, write an entry in this shape:

```markdown
### T1 — process_order

**Anti-patterns:** 5 (mega-write-tool), 6 (names hide side effects), 2 (additionalProperties unset), 1 (free-text where domain is finite), 3 (optional idempotency).

**Diagnosis:** the `action` field is a free-text string on a tool whose action values in practice are {"refund", "cancel", "partial_fulfil"} — the mega-write-tool pattern, bundling distinct side effects (one of which charges money) under one name. The description reads like a product-marketing bullet; it does not disclose that this tool can charge money, and `additionalProperties` is unset, so model-invented extras pass through. There is no `idempotency_key`.

**Smallest fix:** split into three separate tools — `refund_order`, `cancel_order`, `partial_fulfil_order`. Each carries its own `idempotency_key`, its own strict schema with `additionalProperties: false`, and a description whose first sentence names the side effect in caps ("THIS CHARGES MONEY" for `refund_order`, "Cancels an unfulfilled order; no email is sent" for `cancel_order`, etc.). Reject the merged tool at registration if a teammate tries to ship it; the registry refuses any declaration with more than one unambiguous side effect in its description.
```

Three rules for your entries:

- **Name the anti-pattern number** (1–6 from the rubric). Reviewers scan for numbers before they scan for prose.
- **Diagnose in one short paragraph.** If the entry is more than five sentences, you are rewriting the tool, not auditing it.
- **The smallest fix is schema- or description-level**, never "add a test." Tests catch regressions; the schema is the API.

For the three declarations with no anti-pattern, say so explicitly — do not leave the entry blank. A reviewer writing "clean" is signalling confidence, not laziness. The three positive invariants (description names what it's for, side effect posture, return shape) must still be verifiable; if one of the three is thin, note it as a *polish* (not an anti-pattern).

Write entries for T1 through T8 before you compare with the hints below.

## Step 5 — Check your audit against the reference

After your audit is written, compare against the reference. Do **not** read this before step 4 — the drill fails if you reverse-engineer the answers.

Click through the collapsible when ready:

<details>
<summary>Reference audit</summary>

- **T1 — `process_order`**: mega-write-tool (5), names that hide side effects (6), free-text where domain is finite (1 — `action`), `additionalProperties` unset (2), optional idempotency (3 — missing entirely). Fix: split into three narrow tools (`refund_order`, `cancel_order`, `partial_fulfil_order`), each with strict `additionalProperties: false`, a required `idempotency_key` on the two that are side-effecting, and a description whose first sentence names the side effect.
- **T2 — `search_tickets`**: **clean**. Read-only (no idempotency required), strict schema, enum where the domain is finite, description names what it's for and states the return shape. One polish: the chapter prefers `search_*` as a verb for read-only tools; this is already correct.
- **T3 — `send_bulk_email`**: auth in the description (4) — "Only call this tool when the user is an admin" is instruction to a model, not a guard in code. Also: `additionalProperties` unset (2), no idempotency (3), free-text `recipients` string list (1 — should carry an email pattern), and a description that understates a very high-blast-radius write. Fix: add `additionalProperties: false`, require an `idempotency_key`, pattern-check each recipient string, rewrite the description to open with the side-effect posture in caps, and move the admin check into `principal_can_call` inside the handler, not into prose for the model to honour most of the time.
- **T4 — `send_meeting_invite`**: **clean**. Description opens with "THIS SENDS EMAIL / CALENDAR INVITES. No undo." Idempotency key is required at the schema layer. `user_confirmed: {"const": true}` forces the model to explicitly set a sentinel the schema rejects if missing — the chapter's recommended shape for a tool with no undo.
- **T5 — `finalize_document`**: names that hide side effects (6 — `finalize_*` is one of the chapter's named anti-pattern verbs; if the tool deletes drafts, sends a notification, or changes doc visibility, the model needs to know). The description does not state what finalize *does*, so even a careful reviewer cannot tell whether this is a mega-write-tool (5) in disguise. Fix: either rename and narrow (`publish_document`, `freeze_document_revisions`, `notify_reviewers`) or expand the description to name every side effect in the first sentence and add an `idempotency_key`.
- **T6 — `lookup_customer`**: **clean**. Pattern-checked ID, strict schema, enum on `tier`, read-only (no idempotency needed), description states what it's for and the return shape.
- **T7 — `post_slack_message`**: `additionalProperties` unset (2) — the `metadata: object` field is already a hole (no schema under it), and without `additionalProperties: false` on the outer object the model can also smuggle in extras. The description does not open with the side-effect posture in caps (polish, bordering on anti-pattern 6). No idempotency key on a side-effecting tool (3). Fix: strict schema on the outer object, remove the free-form `metadata` field or replace it with a typed subset the surface actually uses, add a required `idempotency_key`, and open the description with the write posture ("Posts a message visible to everyone in the channel. No undo at the channel level.").
- **T8 — `update_customers`**: mega-write-tool (5 — "list of patches, each with a customer_id and fields to set" is an unbounded multi-action write under one name), free-text nested patches (1 — each patch's `fields to set` is an unenforced blob), `additionalProperties` unset (2), optional idempotency (3). Fix: either expose specific narrow tools (`update_customer_tier`, `update_customer_region`, …) with distinct schemas, or if a bulk shape is genuinely needed, require per-patch idempotency keys, type the patch shape with `additionalProperties: false`, and add a `dry_run` companion (chapter 01 §"Dry-run mode as a schema variant") that lets the model see the proposed change set before committing. 500 customers mutated unilaterally is not a tool the agent should call unaided.

Clean set: T2, T4, T6.

</details>

If your audit misses any item on the reference, the gap is the reflex to work on. The common ones:

- **Missing an anti-pattern because a tool is otherwise mostly correct.** T4 and T7 are a diagnostic pair — one is clean (T4), the other has a quiet `additionalProperties`-unset hole (T7). If you labelled both clean, you are reading for intent, not for surface. Chapter 01's point is that the schema is a public API; "I know what the author meant" is the exact assumption the adversarial caller doesn't make.
- **Calling T5 clean because `finalize_document` "sounds fine."** This is the chapter's named anti-pattern verb. If you read right past it, future-you will write `finalize_project`, `finalize_subscription`, `finalize_invite` and each one will hide a different side effect.
- **Missing anti-pattern 4 on T3.** "Only call this tool when the user is an admin" is a model-direction sentence, not a guard. If the model complies 99 % of the time, you have a 1 % incident surface — exactly the shape chapter 01 flags.

**Checkpoint:** `audit.md` has eight entries, three of which say "clean" and name the three positive invariants.

## Step 6 — Write the summary

Open `summary.md` and produce a two-part artefact.

**Part 1 — the anti-pattern × tool matrix.** One row per tool, columns labelled 1..6 for the anti-patterns. Mark each cell with `x` (violates) or blank (clean). The clean rows should be visibly empty; the dirty rows should have one or two `x`s each. A row with four `x`s is a tool that has to be deleted, not fixed.

```markdown
| Tool                | 1 (free-text) | 2 (addProps) | 3 (idempot.) | 4 (auth-in-desc) | 5 (mega-write) | 6 (name hides) |
|---------------------|:-:|:-:|:-:|:-:|:-:|:-:|
| T1 process_order    | x | x | x |   | x | x |
| T2 search_tickets   |   |   |   |   |   |   |
| T3 send_bulk_email  | x | x | x | x |   |   |
| T4 send_meeting_invite |   |   |   |   |   |   |
| T5 finalize_document |   |   | x |   |   | x |
| T6 lookup_customer  |   |   |   |   |   |   |
| T7 post_slack_message |   | x | x |   |   |   |
| T8 update_customers | x | x | x |   | x |   |
```

(Your matrix should match the reference unless you spotted something extra — it is fine to be stricter than the reference; the drill is about not being more permissive.)

**Part 2 — the honest paragraph.** One short paragraph (three to five sentences) answering: *which of the six anti-patterns did you feel most tempted to let slide, and what argument did you have to overrule?* Example shape, in your own words:

> "T7's `metadata: object` felt like a convenience: every slack-posting surface has a `metadata` parameter in practice, and tightening it would mean another round-trip with the Slack team. What I had to remind myself is that the metadata field is *exactly* where a model (or an injection payload) hides extra instructions the handler never reads but the audit logs happily echo. Convenience is the shape anti-pattern 2 hides inside."

That paragraph is the reflex the drill cements. The anti-pattern you are tempted to forgive is the one that ships to production.

## Checkpoint (lab-level)

You are done when all of the following hold:

1. `audit.md` has eight entries covering T1–T8. Each entry either names at least one anti-pattern with its rubric number and offers the smallest schema- or description-level fix, or says "clean" and names the three positive invariants it clears.
2. The three clean tools you picked match the reference set (T2, T4, T6).
3. `summary.md` has the anti-pattern × tool matrix and the honest paragraph.
4. You did not read the reference section before writing your audit.

If all four hold, you have the reflex chapter 01 asks for: *reading a tool declaration the way an adversarial caller will — not as "here's what the author meant," but as "here's the public API, and here's where it drifts from the rubric."*

## Common failure modes to watch in your own run

- **Scanning the description instead of the schema.** A declaration can describe its side effect accurately in prose and still leave `additionalProperties` unset. The schema is the enforceable contract; the description is the prompt. Treat them as separate audits on the same tool.
- **Inventing a seventh anti-pattern.** Stick to the six on the chapter's list. If you find a legitimately new failure, flag it as a *polish* and raise it to the chapter maintainer — do not inflate it into a rubric entry mid-audit.
- **Fixing more than the smallest fix.** The audit is a review comment, not a redesign. If your fix suggestion is longer than the original declaration, you are rebuilding the tool — note the larger refactor as a follow-up and leave the audit tight.
- **Missing the auth-in-description pattern because the sentence is polite.** "Only call this tool when the user is an admin" is the anti-pattern whether it reads as a casual bullet or a formal instruction. The failure mode is identical: the model complies most of the time, and the one time it doesn't is the incident. The guard lives in `principal_can_call`, not in prose.
- **Picking T7 as clean because the ID pattern looks tight.** Patterns on required fields do not rescue a free-form `metadata: object` and an unset `additionalProperties`. Chapter 01's rule is that strict schema is a property of the *whole object*, not the fields you remembered.
