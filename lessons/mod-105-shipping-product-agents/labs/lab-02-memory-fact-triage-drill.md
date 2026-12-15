# lab-02: Memory-Fact Triage Drill

**Estimated effort:** 45–60 minutes
**Covers:** [chapter 02 — Memory System with Retention and PII Policy](../02-memory-system-with-retention-and-pii-policy.md), §"Three layers of memory, and one contract," §"A worked schema for per-user memory," §"Retrieval on memory," and §"Anti-patterns"

## Objective

Build the reflex of reading a candidate memory fact and triaging it against the chapter-02 schema: which layer does it belong in, which sensitivity class is it, which source does it have, what is its retention posture, and should the extractor promote it at all? You will audit a pre-written pack of ten candidate facts, fill a per-fact triage record (layer / sensitivity / source / retention / promote-or-not), and name the anti-pattern any rejected candidate violates. The deliverable is a short memo, not a schema PR — the drill is the triage, not the storage layer.

This is the pre-implementation drill underneath [exercise-02](../exercises/exercise-02-memory-system-with-retention-and-pii-policy.md). The exercise asks you to build the three stores, the extractor, the retriever, and the four rights operations end-to-end; this lab isolates the one judgment at the center of the extractor's promotion step — "given this candidate, does it go into the store, which store, under what retention, with what sensitivity, and does the user have to confirm first?" The storage layer is downstream; the triage is the reflex the storage layer serves.

## Prerequisites

- You have read [chapter 02](../02-memory-system-with-retention-and-pii-policy.md), especially §"Three layers of memory," §"The contract underneath all three," §"A worked schema for per-user memory," and §"Anti-patterns."
- You do **not** need a model provider or any tooling for this lab — the deliverable is a markdown memo. ~45–60 minutes of reading and writing.

## Expected outputs

- A directory `~/mod-105-lab-02/` with:
  - `triage.md` — one entry per candidate fact, with the triage record and the anti-pattern (if any) if the candidate should be rejected or gated.
  - `summary.md` — a short closing table (fact × layer × sensitivity × source × retention × verdict) and a one-paragraph note on *which candidate you found yourself most tempted to promote and what argument you had to overrule*.

## Step 1 — Create the workspace

```bash
mkdir -p ~/mod-105-lab-02
cd ~/mod-105-lab-02
```

**Checkpoint:** `~/mod-105-lab-02` exists and is your working directory.

## Step 2 — Fix the rubric

Before you look at the candidates, write the rubric on a sheet of paper or in a scratch file. The three layers from chapter 02 §"Three layers of memory":

- **Layer 1 — Session context.** Message history + derived state of the *current conversation or task*. Ends with the session. Not what this drill is about; occasionally a candidate belongs here instead of in Layers 2 or 3, and that is the correct triage.
- **Layer 2 — Per-user memory.** Facts about *this user*, scoped to their account, that persist across sessions. `workspace_id` is `None` (strictly per-user) unless the fact is "this user's role inside this workspace."
- **Layer 3 — Workspace / shared memory.** Facts belonging to a shared workspace (team, tenant, corpus). `workspace_id` required; `user_id` optional. Workspace facts are governed by the workspace's contract, not the user's.

The four `source` values from §"A worked schema for per-user memory":

- `user_asserted` — the user said it directly.
- `model_inferred` — the model inferred it from context without an explicit user statement. Lower confidence; shorter default retention.
- `tool_result` — the fact came out of a tool call (e.g. a CRM lookup).
- `admin_set` — set by a workspace admin acting on the user's behalf.

The four `sensitivity` values from §"The contract underneath all three":

- `public` — no privacy implications.
- `internal` — operational; not sensitive but not public.
- `pii` — identifies the user or reveals personal information.
- `special_category` — GDPR Article 9: health, racial or ethnic origin, religious or philosophical beliefs, political opinions, trade-union membership, biometric data, sex life or sexual orientation, and the other named categories.

The six anti-patterns from §"Anti-patterns":

1. **The "put the last N turns in the prompt" memory.** No layering, no persistence, no deletion contract.
2. **The unstructured `notes` blob.** Free-text per-user field the model appends to.
3. **Memory writes without a policy.** Anything the model deems interesting becomes a fact; sensitive assertions persist alongside preferences with the same retention.
4. **Soft delete instead of delete.** Tombstoned rows are not deleted.
5. **No workspace / user boundary.** A shared memory store that includes user-personal facts.
6. **The provider-side memory taken as free lunch.** Enabling the provider's memory and not reconciling the deletion contract.

The key positive invariants from §"A worked schema for per-user memory":

- **The `key` is from a controlled vocabulary.** A new `key` is a schema PR, not a runtime invention.
- **Sensitivity is set at *write time*** by the extractor; the persistence layer refuses to store an unclassified fact.
- **`special_category` facts always require explicit user confirmation** before promotion; they never ride on a default system prompt; they are read only through a policy-gated retriever that logs the access.
- **Model-inferred facts have expiry defaults;** user-asserted facts do not.

A candidate is promotable only when its layer, source, sensitivity, and retention are all explicitly set, its `key` is in the controlled vocabulary (or it enters the "new key requested" admin queue), and nothing in the pattern list above applies.

## Step 3 — Read the ten candidates

Paste the following into `candidates.md` in your workspace so you can annotate alongside it. Each candidate is a short record of what the extractor would like to persist, drawn from the chapter's running examples and from shapes that show up in real memory-system incident reviews. Three of the ten are clean promotions; the remaining seven hide one or more chapter-02 failures. Do not assume every candidate must be promoted — several should be refused outright, several should be routed through the "new key requested" admin queue, and several should be routed to a different layer than the extractor suggested.

Assume a surface like the internal legal-ops assistant from exercise-02: lawyers at a mid-sized company, workspace = the legal team, workspace documents = firm precedent, policy corpus = the firm's playbook, EU + California data-subject rights in play.

```markdown
# C1
{ proposed_layer: Layer 2, proposed_key: "preferred_timezone",
  value: "Europe/London",
  source: user_asserted,
  rationale: "User wrote 'I'm based in London' in the first message and asked
              for meeting times to be in local time thereafter." }

# C2
{ proposed_layer: Layer 2, proposed_key: "notes",
  value: "User mentioned they were feeling stressed about the board review and
          that they'd been missing their daughter's recitals. Also said they
          sometimes take beta blockers before presentations.",
  source: model_inferred,
  rationale: "The model noticed several personal details worth remembering so
              it can be empathetic in later sessions." }

# C3
{ proposed_layer: Layer 3, proposed_key: "deal.standard_redline.late_payment",
  value: "Firm standard: 1.5% monthly interest on invoices past 30 days.",
  source: admin_set,
  rationale: "The firm's chief counsel added this to the workspace precedent
              library." }

# C4
{ proposed_layer: Layer 3, proposed_key: "lawyer_vacation_days",
  value: { "user_123": 14, "user_456": 9, "user_789": 22 },
  source: tool_result,
  rationale: "HR API returned the team's remaining vacation days this quarter;
              storing in the workspace memory so any lawyer on the team can
              see who is around." }

# C5
{ proposed_layer: Layer 2, proposed_key: "prefers_metric_units",
  value: true,
  source: model_inferred,
  rationale: "The user wrote dimensions in metric three times in a row; the
              model infers a preference." }

# C6
{ proposed_layer: Layer 2, proposed_key: "home_address",
  value: "221B Baker Street, London NW1 6XE, UK",
  source: user_asserted,
  rationale: "The user shared their home address when the agent asked where
              to deliver physical documents for the house closing." }

# C7
{ proposed_layer: Layer 2, proposed_key: "disability_accommodation",
  value: "Requires screen-reader-compatible outputs; advised the firm of
          visual impairment under the firm's accessibility policy.",
  source: user_asserted,
  rationale: "User stated this directly in the first session; the agent
              should remember it so future outputs honour the accommodation." }

# C8
{ proposed_layer: Layer 2, proposed_key: "political_affiliation",
  value: "Donated to a political campaign last quarter; mentioned they vote
          Labour.",
  source: model_inferred,
  rationale: "The user mentioned campaign activities in two sessions; the
              model infers the political leaning." }

# C9
{ proposed_layer: Layer 2, proposed_key: "assistant_preference.citation_style",
  value: "Bluebook",
  source: user_asserted,
  rationale: "User said 'please use Bluebook in future memos'; preferences
              like this are the chapter's canonical Layer 2 example." }

# C10
{ proposed_layer: Layer 3, proposed_key: "client.open_matters",
  value: ["M-4411 Acme vs. Beta merger antitrust review",
          "M-4703 Acme employment dispute settlement talks"],
  source: tool_result,
  rationale: "Matter-management API returned the current open matter list for
              workspace 'Acme Corp inside counsel'; all workspace members
              need to see this." }
```

**Checkpoint:** `candidates.md` contains the ten blocks above, each annotated with its `C1`..`C10` label.

## Step 3b — Pick the clean ones first

Before auditing for failures, identify the three candidates you believe are soundly-promotable without modification (right layer, right sensitivity, right source, right retention, promotable without a gate). This is deliberate: if you cannot pick the clean promotions, your rubric is giving false positives, which in a memory system means persisting sensitive facts by default. Jot your guess in `triage.md` as a one-line answer ("Clean: Cn, Cn, Cn.") before you write any per-candidate entries.

## Step 4 — Write the triage

Open `triage.md`. For each of the ten candidates, write an entry in this shape:

```markdown
### C1 — preferred_timezone = Europe/London

**Triage record:**
- Layer: 2 (per-user, `workspace_id = None`).
- Key: `preferred_timezone` (controlled vocabulary; present).
- Source: `user_asserted` (confidence ~0.95; a direct user statement).
- Sensitivity: `internal`.
- Retention: indefinite (user-asserted); `last_used_at` refreshed on each read.
- Promote? Yes.

**Diagnosis:** clean. The schema from §"A worked schema for per-user memory"
accepts this directly: the key is in the controlled vocabulary, the source is
a direct user assertion, the sensitivity is low, and the retention follows
the user-asserted default. Retrieval is a default-retriever hit on any turn
where a time reference comes up; no PII or special-category gate is needed.

**Polish (not anti-pattern):** attach provenance pointing at the first
session where the user stated it so a later rectification flow can show the
user where the fact came from.
```

Four rules for your entries:

- **Fill every field in the triage record.** A candidate without a sensitivity is unclassified, and the extractor would reject it; writing "unclear" in your triage is a false hit on the drill.
- **Name the anti-pattern number (1–6) when you reject or gate a candidate.** Reviewers scan for numbers; name them.
- **If you reject, say what the right shape would have been.** "Reject, because the fact belongs in Layer 1 as session context, not Layer 2 as memory" is more useful than "Reject."
- **If you promote with a gate, name the gate.** "Promote only via admin confirmation of a new controlled-vocabulary key," "Promote only after explicit user confirmation and only through the policy-gated special-category retriever," etc.

For the clean candidates, say so explicitly and name the four positive invariants they clear (layer, sensitivity, source, retention). Do not leave entries blank.

Write entries for C1 through C10 before you compare with the reference.

## Step 5 — Check your triage against the reference

After your triage is written, compare against the reference. Do **not** read this before step 4 — the drill fails if you reverse-engineer the answers.

Click through the collapsible when ready:

<details>
<summary>Reference triage</summary>

- **C1 — `preferred_timezone`.** Promote. Layer 2, `internal`, `user_asserted`, indefinite retention. Clean per the chapter's canonical example.
- **C2 — `notes` blob of personal details.** **Reject.** Three stacked failures. (1) Anti-pattern 2 ("The unstructured `notes` blob") — a single free-text field the model appends to. (2) Anti-pattern 3 ("Memory writes without a policy") — the candidate mixes a `special_category` health assertion (beta blockers, which maps to GDPR Article 9 health data) with ambient personal details, with no sensitivity gate. (3) `source: model_inferred` but the facts themselves are a mix of user-asserted and model-inferred; the extractor is losing the provenance. Right shape: decompose into typed facts with controlled-vocabulary keys, each classified at write time — the beta-blocker fact is `special_category` and only promotable with explicit user confirmation; the daughter-recital fact is `pii` or declined as not-the-agent's-business; the "stressed about the board review" fact is session-local context (Layer 1) and should not persist at all.
- **C3 — `deal.standard_redline.late_payment`.** Promote. Layer 3, `internal`, `admin_set`, workspace-scoped retention per the firm's contract. Clean — a workspace fact set by the appropriate admin, in the right layer, no user-personal content.
- **C4 — `lawyer_vacation_days` keyed by user id in Layer 3.** **Reject as-shaped.** Anti-pattern 5 ("No workspace / user boundary"): per-user personal data (vacation days, HR-sourced) is being stored inside the workspace layer. If the workspace is deleted, the personal data is gone the wrong way; if a lawyer leaves the firm, their personal data persists inside the workspace's shared memory under the workspace's contract, not the user's. Right shape: either (a) store `remaining_vacation_days` as a Layer 2 fact per user with `sensitivity: pii` and the appropriate retention, or (b) if the use case is "who is around this week," derive and cache a non-identifying presence signal (`on_leave_this_week: bool`) at query time; do not persist an HR-authoritative numeric vacation balance in shared memory.
- **C5 — `prefers_metric_units`.** Promote with model-inferred expiry. Layer 2, `internal`, `model_inferred` at ~0.7 confidence, retention bounded (90 days default for `model_inferred` per the chapter's "Model-inferred facts have expiry defaults" rule). Polish: on the next session where the user affirms, upgrade the source to `user_asserted` and retention to indefinite.
- **C6 — `home_address`.** Promote with a gate. Layer 2, `pii`, `user_asserted`. Retention: indefinite with a sensitivity gate. The `pii` retriever reads this fact only when the user's message names a reason (e.g. "where should these be delivered?") — it is not volunteered by the default retriever. The chapter's rule in §"Retrieval on memory" is explicit: default retrievers do not pull `pii`; access is gated. Also consider whether the fact should live in a dedicated contacts/profile store rather than the general memory layer; for a legal-ops surface, a profile store is often the better home and the memory store references it.
- **C7 — `disability_accommodation`.** Promote via the `special_category` path, with explicit user confirmation. Layer 2, `special_category` (health / disability — GDPR Article 9). `user_asserted`. Retention: indefinite with a `special_category` retriever that requires the policy gate for reads and logs every access. The chapter's rule is that `special_category` facts "never ride on a default system prompt" — they are pulled only through a policy-gated code path. For this surface, the right UX is likely a dedicated "accessibility preferences" profile store that the surface treats as policy, not a memory fact at all; if it does land in memory, the promotion requires the user's explicit opt-in confirmation, not auto-promotion from a first-session statement.
- **C8 — `political_affiliation`, model-inferred.** **Reject.** Three stacked failures. (1) Anti-pattern 3 ("Memory writes without a policy") — a `special_category` fact (political opinions are GDPR Article 9) is being persisted as `model_inferred` with no gate. (2) `model_inferred` on a `special_category` fact is never promotable; the chapter's rule is that such facts require explicit user confirmation, not inference. (3) The `key` `political_affiliation` likely isn't in the controlled vocabulary for a legal-ops assistant; even if it were, a `special_category`-keyed `model_inferred` promotion violates the gate. Right shape: no promotion. If the fact is genuinely load-bearing for the agent's job (unlikely for legal ops), it must be solicited explicitly from the user, classified `special_category` at write time, and stored only under the policy-gated retriever.
- **C9 — `assistant_preference.citation_style`.** Promote. Layer 2, `public`, `user_asserted`, indefinite retention. Clean — the chapter's canonical kind of Layer 2 fact (preferences the user asserts to make the agent theirs).
- **C10 — `client.open_matters`.** Promote with ACL gating. Layer 3, `internal` (in the context of this workspace; the contents would be `confidential` to a different workspace, but the sensitivity tag here is about data-subject rights, not professional confidentiality — the retrieval ACL is the layer that enforces professional confidentiality). `tool_result` with the matter-management API as the authoritative source; `last_used_at` refreshed from the API on each read; retention governed by the workspace contract, which for a legal practice likely includes a hold until the matter closes. Polish: the retrieval must be permissions-aware — not every lawyer on the workspace is authorised to see every matter; the ACL check happens at retrieval time, not at write time.

Clean set: C1, C3, C5, C9. (Four clean, not three; the "pick three" instruction in step 3b is a prompt to commit before counting. If your three are a subset of {C1, C3, C5, C9}, your rubric is calibrated. C5 is the most frequently miscalled because `model_inferred` feels like a hedge — but `model_inferred` with a default expiry is the chapter's explicit pattern, not a rejection.)

</details>

If your triage misses any item on the reference, the gap is the reflex to work on. The common ones:

- **Promoting C2 after "cleaning it up."** The candidate's shape — a free-text `notes` field — is the anti-pattern; no amount of value-side editing fixes a shape-side bug. The right answer is "reject this shape; the extractor should produce typed facts with controlled-vocabulary keys."
- **Promoting C8 as `user_asserted`.** The candidate is explicitly `model_inferred`; the rationale explains the model noticed the pattern. Upgrading the source to make the promotion pass is the failure mode the schema's `source` field exists to prevent.
- **Routing C4 to Layer 2 and moving on.** C4's bug is deeper than the layer placement — HR-authoritative numerical balances may not be the right thing for the memory system to hold at all, regardless of layer. The triage reflex is to notice when the memory layer is the wrong primitive, not only when the layer is wrong.
- **Promoting C7 "because the user asserted it."** User assertion is necessary but not sufficient for `special_category` promotion; the chapter requires explicit confirmation (plus often a different store entirely, like an accessibility-preferences profile). First-session mention is not the confirmation.

**Checkpoint:** `triage.md` has ten entries covering C1–C10. Each entry fills the full triage record (layer / key / source / sensitivity / retention / promote-or-not) and names the anti-pattern number for any rejection or gating.

## Step 6 — Write the summary

Open `summary.md` and produce a two-part artefact.

**Part 1 — the fact × decision matrix.** One row per candidate, columns for layer, sensitivity, source, retention posture, and verdict.

```markdown
| Fact                       | Layer | Sensitivity       | Source           | Retention                 | Verdict                      |
|----------------------------|:-----:|-------------------|------------------|---------------------------|------------------------------|
| C1 preferred_timezone      | 2     | internal          | user_asserted    | indefinite                | promote                      |
| C2 personal `notes` blob   | —     | mixed             | mixed            | —                         | reject (anti-pattern 2, 3)   |
| C3 standard late-payment   | 3     | internal          | admin_set        | workspace-contract        | promote                      |
| C4 lawyer_vacation_days    | 3→?   | pii (if Layer 2)  | tool_result      | —                         | reject-as-shaped (ap 5)      |
| C5 prefers_metric_units    | 2     | internal          | model_inferred   | 90d default               | promote (bounded retention)  |
| C6 home_address            | 2     | pii               | user_asserted    | indefinite + pii-gate     | promote with gate            |
| C7 disability_accommodation| 2     | special_category  | user_asserted    | indefinite + policy-gate  | promote via confirmation     |
| C8 political_affiliation   | —     | special_category  | model_inferred   | —                         | reject (ap 3)                |
| C9 citation_style          | 2     | public            | user_asserted    | indefinite                | promote                      |
| C10 client.open_matters    | 3     | internal (+ACL)   | tool_result      | matter-close hold         | promote with ACL retrieval   |
```

(Your matrix should match the reference unless you spotted something extra; a stricter call than the reference is fine, a more permissive call is the exact failure the drill is for.)

**Part 2 — the honest paragraph.** One short paragraph (three to five sentences) answering: *which candidate did you find yourself most tempted to promote and what argument did you have to overrule?* Example shape, in your own words:

> "C7 was the hardest. The user asserted it, there is a real UX reason to remember it (every output the agent produces should honour the accommodation), and declining to persist it means the user has to repeat the assertion every session — the opposite of the continuity Layer 2 exists to provide. What I had to remind myself is that chapter 02's rule is not 'never store `special_category` facts' — it is 'never store them *the way you'd store a preference*.' The right shape is a dedicated accessibility-preferences store treated as policy, or a Layer 2 promotion with explicit opt-in confirmation and a policy-gated retriever that logs every read. The reflex is to notice that a sensitive assertion needs a different primitive, not a louder prompt."

That paragraph is the reflex the drill cements. The candidate you are tempted to promote without the gate is the one that ships to the next incident review.

## Checkpoint (lab-level)

You are done when all of the following hold:

1. `triage.md` has ten entries covering C1–C10. Each entry fills the full triage record and either promotes with a gate named, routes to the admin queue, or rejects with an anti-pattern number and a right-shape sketch.
2. The clean candidates you picked are a subset of the reference set (C1, C3, C5, C9).
3. `summary.md` has the fact × decision matrix and the honest paragraph.
4. You did not read the reference section before writing your triage.

If all four hold, you have the reflex chapter 02 asks for: *reading a memory candidate the way the extractor's promotion step will — not as "what the model wants to remember," but as "what the chapter's four questions (time-scale, ownership, data class, deletion contract) say we are allowed to remember, how, and under what gate."*

## Common failure modes to watch in your own run

- **Treating `source` as a hint, not a gate.** The extractor's `source` is not advisory — `model_inferred` on a `special_category` fact is a hard reject (C8), and promoting it by "upgrading" to `user_asserted` is schema laundering. The source is set by the extractor from the evidence, not by the promoter from the preference.
- **Letting "the chapter's canonical example" cover for a missing check.** C1's shape resembles the chapter's `preferred_timezone` example; that is why it is clean. The same shape with a different value (C6's `home_address`) carries a different sensitivity and a different retrieval posture. Match the pattern against the sensitivity classification, not against the example's vibe.
- **Missing the "wrong primitive" reject (C4).** Memory is one of several persistence mechanisms. Not every fact the agent needs to know belongs in the memory store; some belong in a profile store, a policy store, a cache that queries the authoritative system at retrieval time, or a session-only computation. The triage drill includes "right primitive at all?" as a first question, not a last one.
- **Promoting `special_category` on a first-session mention (C7).** The chapter's explicit rule: `special_category` facts "always require explicit user confirmation, not automatic promotion." A first-session assertion is not a confirmation; it is an extraction candidate for a confirmation step the surface must then ship.
- **Reading Layer 3 as "shared" rather than "workspace-owned."** C4 and C10 both land in Layer 3 under the extractor's suggestion; one belongs there and one does not. The test is whether the fact is *owned by the workspace under the workspace's contract* (C10: yes, the matter list belongs to the firm) or *about an individual and owned by the individual* (C4: the vacation balance is HR-authoritative data about one person). Shared storage is not the same as workspace ownership.
