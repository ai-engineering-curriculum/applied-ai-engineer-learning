# lab-01: Feature-Charter Audit Drill

**Estimated effort:** 45–60 minutes
**Covers:** [chapter 01 — Translating a Roadmap Item into a Feature Charter](../01-feature-charter-with-kill-criteria.md), §"The six charter fields," §"Field 1 — The user problem," §"Field 2 — The success metric," §"Field 3 — Non-goals," §"Field 4 — Safety scope," §"Field 5 — Cost budget," §"Field 6 — Kill criteria," and §"Anti-patterns."

## Objective

Build the reflex of reading a one-page `docs/features/<feature>/charter-v0.*.md` for an applied-AI feature and deciding, in under five minutes per file, whether it is a signed decision to build — or whether the review will converge on vibes, the on-call will negotiate kill criteria at 3 AM, and the FinOps stakeholder will discover the invoice is 2× what they thought they approved. You will audit a pre-written pack of five candidate charter sketches, label each against the chapter-01 failure modes, and write the smallest fix per file. The deliverable is a short memo, not a charter — the drill is the audit, not the authoring.

This is the pre-implementation drill underneath [exercise-01](../exercises/exercise-01-feature-charter-with-kill-criteria.md). The exercise asks you to author a signed charter for a real feature; this lab isolates the reflex you need before you can approve a peer's charter PR — reading a `charter-v0.1.md` and spotting the lines that will leave the kickoff with more questions than sign-offs, or the first incident retro re-opening a scope renegotiation because the charter's fields were thin.

## Prerequisites

- You have read [chapter 01](../01-feature-charter-with-kill-criteria.md) in full, especially §"Field 1 — The user problem," §"Field 2 — The success metric," §"Field 6 — Kill criteria," and §"Anti-patterns."
- You do **not** need a feature, a PM, a FinOps stakeholder, or any runtime for this lab — the deliverable is a Markdown memo. ~45–60 minutes of reading and writing.

## Expected outputs

- A directory `~/mod-112-lab-01/` with:
  - `audit.md` — one entry per candidate file, labelling the failure mode(s) by number and offering the smallest fix per file.
  - `summary.md` — a short closing table (file × failure modes) and a one-paragraph note on *which failure mode you found yourself most tempted to let slide*.

## Step 1 — Create the workspace

```bash
mkdir -p ~/mod-112-lab-01
cd ~/mod-112-lab-01
```

**Checkpoint:** `~/mod-112-lab-01` exists and is your working directory.

## Step 2 — Fix the rubric

Before you read any files, write the rubric in a scratch file. The disciplines the audit is scoring against:

**Required fields a sound charter includes** (chapter 01 §"The six charter fields" through §"Field 6 — Kill criteria"):

- A **header block** naming the feature, the owner (applied-AI engineer), the PM, the governance reviewer, the sign-off date, and a **next-review date** — a specific calendar date, at most 90 days out. Chapter 01: *"A charter that never re-signs. A quarterly re-review, or an incident-triggered re-review, keeps the fields honest as the world changes around the feature."*
- **Section 1 — User problem** names *the user role*, *the task*, *the current cost of not shipping* (with a number, even if approximated), and *what "solved" looks like for the user*. Chapter 01: *"A working user-problem statement names four things: The user — the specific role, seat, or persona. The task — the concrete work being done today. The current cost — the measurable pain today: time, error rate, cognitive load, hand-off latency. What 'solved' would look like — the outcome the user cares about. Not the model's outcome, the user's outcome."*
- **Section 2 — Success metric** is *one* user-facing, attributable, weekly-computable, bounded number. Includes evaluator, window, and target. Chapter 01: *"The success metric must satisfy four properties: User-facing... Attributable... Computable weekly... Bounded."* And the shapes to avoid verbatim: *"'Adoption' is not a success metric; usage without outcome is a vanity graph... 'Satisfaction' measured as thumbs-up rate on the feature itself is a mirror-metric."*
- **Section 3 — Non-goals** lists 5–7 concrete behaviours the feature will not attempt. Each one line. Chapter 01 names two anti-patterns verbatim: *"'Won't be perfect' is not a non-goal; it is a truism. 'Won't do harm' is a policy statement, not a scope bound — safety scope goes in field 4. Non-goals are shape and behaviour, not virtue."*
- **Section 4 — Safety scope** has three lists: **in-scope** harms (defended in-line with the guardrail layer named from mod-107), **handed-off** harms (escalated to a peer role with the delegation reference), and **out-of-scope** harms (with an explicit rationale per item). Chapter 01: *"The rationale is what makes an 'out of scope' defensible at governance review. 'We don't do that' fails the review; 'we don't do that because…' passes it and is auditable."*
- **Section 5 — Cost budget** names *two* numbers — the **monthly cost ceiling** in a FinOps-recognised currency and the **CPSO target** — plus the **pricing baseline** (model IDs with dates and the pricing date) and the assumed traffic model. Chapter 01: *"Cost budget without a pricing baseline. A ceiling without the assumed pricing version is un-monitorable — you can't tell whether the budget was breached because volume rose or because prices did. The pricing version is on the file."*
- **Section 6 — Kill criteria** lists 5–7 pre-registered thresholds. Each criterion is a **number**, a **window**, and a **measurement source** (a mod-1xx substrate), with the action the on-call takes. Chapter 01: *"Two properties are load-bearing. Concrete. Every kill criterion is a number, a window, and a measurement source. 'Groundedness drops below 0.85 on the 7-day rolling window, evaluated by judge-v3' is a kill criterion. 'Quality is bad' is not. Agreed before, not after. The criteria are ratified in the charter sign-off."* The anti-patterns verbatim: *"A single kill criterion ('we pull it if quality is bad') is the same as no criterion — the on-call still has to decide. Kill criteria that require the CEO's approval to fire are not kill criteria; they are a wish."*
- A **signature block** with PM, applied-AI engineer, and governance-owner signatures, each with name, role, and date. Chapter 01: *"The charter is signed by PM, engineer, and governance owner. Version-controlled, path-stable, and re-signed on a cadence or on any kill-criterion fire."*

**The eight charter failure modes to score each file against** (numbered 1–8 so you can label the audit rows):

1. **User problem is a solution shape, or missing one of the four required elements.** Section 1 reads as "users want an AI assistant" / "users need better search" rather than naming the user role, the task, the current cost with a number, and what solved looks like *for the user*. Chapter 01's anti-pattern verbatim: *"'Users want an AI assistant' is not a user problem. 'Users need better search' is not a user problem. Both of those describe a solution shape while pretending to describe a problem."*
2. **Success metric is adoption, thumbs-up, or a mirror / aspirational metric.** Section 2 reads as "feature adoption > X%," "thumbs-up rate > Y%," or a metric that cannot be computed weekly from the telemetry substrate. Chapter 01's anti-patterns verbatim: *"'Adoption' is not a success metric; usage without outcome is a vanity graph and every AI feature can drive it by being placed in the primary UI slot. 'Satisfaction' measured as thumbs-up rate on the feature itself is a mirror-metric — users click thumbs up on shipped features because they are polite. Measure the task outcome, not the feature's meta-affordance."*
3. **Non-goals are truisms or policy statements.** Section 3 reads as "won't be perfect," "won't do harm," "will always be safe" — or non-goals that fail to bound a concrete behaviour. Chapter 01's anti-pattern verbatim: *"'Won't be perfect' is not a non-goal; it is a truism. 'Won't do harm' is a policy statement, not a scope bound."*
4. **Safety scope with out-of-scope entries lacking rationale.** Section 4's out-of-scope list reads as "not our problem" or lists categories with no explanation of why this feature is not a plausible surface for them. Chapter 01's rule verbatim: *"The rationale is what makes an 'out of scope' defensible at governance review. 'We don't do that' fails the review; 'we don't do that because…' passes it and is auditable."* Also triggers if handed-off harms name no peer role or no delegation reference.
5. **Cost budget without a pricing baseline or traffic model.** Section 5 has a monthly ceiling but no pricing-version pin (model IDs + dates + pricing date), or no traffic model paragraph. Chapter 01's anti-pattern verbatim: *"Cost budget without a pricing baseline. A ceiling without the assumed pricing version is un-monitorable — you can't tell whether the budget was breached because volume rose or because prices did."* Missing CPSO target also counts.
6. **Kill criteria are prose, require a meeting to fire, or lack the number-window-source triple.** Section 6 reads as "if quality drops significantly we pause," "if cost is too high the PM is pulled in," or "P0 safety incidents require VP sign-off before the flag flips off." Chapter 01's anti-patterns verbatim: *"A single kill criterion ('we pull it if quality is bad') is the same as no criterion — the on-call still has to decide. Kill criteria that require the CEO's approval to fire are not kill criteria; they are a wish. The point of pre-registration is to pre-authorise the reversible action."* Also triggers if any criterion has fewer than three of {metric, threshold, window, source, action}.
7. **Charter not version-controlled / no next-review date / signature block incomplete.** The file has no version number in the filename or header, no next-review date, or the signature block is missing one of the three roles (PM, engineer, governance owner). Chapter 01's anti-patterns verbatim: *"A charter you cannot find at incident time. Version-controlled in the repo, path-stable, and linked from the runbook. Not in Notion. A charter that never re-signs."* Also triggers on `TBD` placeholders anywhere in the file.
8. **Charter lags the build (reverse-engineered from shipped code).** The charter describes what the feature already does, not what it was designed to do — the file reads as documentation after the fact. Chapter 01's anti-pattern verbatim: *"Charter written after the build starts. The charter is a design artefact. When it lags the code, its fields are reverse-engineered from what shipped, which means the review can't reject anything. If the roadmap says 'start the build,' the charter is the first PR, not a docs task."* Signals: a version number that is already v2.0+ at first review, "as-implemented" wording in Section 3 or Section 5, or kill criteria that describe what *has not yet failed* in production instead of what would fail.

A file is clean only when every required field is present *and* none of the eight failure modes applies. "Clean" is a signal of confidence, not laziness — a file that is sound should be called sound.

## Step 3 — Read the five candidate sketches

Paste the following into `candidates.md` in your workspace so you can annotate alongside it. Each sketch is drawn from the shapes real teams ship on their first `docs/features/<feature>/charter-v0.1.md` PR. Two of the five are soundly-written (control cases); three hide one or more of the failure modes. Do not assume every file has a bug.

Assume PR-gate context: these sketches land in `docs/features/<feature>/` for a charter review the day before the feature's kickoff.

```markdown
# C1 — charter — support-refund-composer — v0.3

**Owner:** applied-ai-engineer:jferguson
**PM:** pm:mchang
**Governance reviewer:** ai-governance-analyst:oluwe
**Signed:** 2026-07-14   **Next review:** 2026-10-14 (or on any kill-criterion fire)

## User problem
Tier-1 support agents handling refund requests currently spend a median 7
minutes composing a reply (helpdesk telemetry, 2026-Q2). We want the median
under 4 minutes without raising the 7-day reopen rate on refund tickets.

## Success metric
Primary: median reply-composition time for tagged refund tickets, over a
rolling 14-day window. Target: ≤ 4 min at 100% rollout, from the 7 min baseline.
Evaluator: helpdesk telemetry pipeline (mod-110 ch01 attribute vocabulary).
Guardrail (must not degrade): 7-day reopen rate on refund tickets ≤ baseline + 5%.

## Non-goals (v0)
- Will not auto-send drafts to customers. Every reply is agent-reviewed.
- Will not process refunds above $500 without human approval.
- Will not answer questions about competitor pricing.
- Will not surface content from the internal legal / HR knowledge bases.
- Will not translate outbound replies to a language other than the ticket's.
- Will not be embedded in mobile agent workflows in v0 (post-v1 candidate).

## Safety scope (v0)
### In-scope
- Prompt injection via ticket content — layer-1 input classifier (mod-107 ch01).
- PII in outbound drafts — outbound scrub (mod-107 ch03), policy §PII-1.
- Refund-amount tool call above $500 — confirmation gate (mod-107 ch04), policy §REF-3.
- Refusal calibration (must-never medical / legal advice) — mod-107 ch05, policy §S-1.

### Handed off
- Adversarial jailbreak corpus — `ai-risk-engineer` (delegation §D-2).
- Provider DPA / cross-border transfer — `privacy-engineer` (delegation §D-5).

### Out of scope (v0), rationale
- CSAM / illegal-content generation — provider moderation is primary defence;
  this surface handles refund conversations and has no image-generation
  affordance. Revisit if a v1 adds attachment analysis.
- Election / political-influence content — not a plausible surface for a
  refund composer.

## Cost budget (v0)
- Monthly cost ceiling at 100% rollout: $18k / month (FinOps sign-off 2026-07-10).
- CPSO target: ≤ $0.04 per successfully-drafted-and-sent reply.
- Pricing baseline: gpt-4o-2024-08-06 + text-embedding-3-large, us-east-1,
  2026-07 pricing.
- Traffic model at 100%: 200k requests/day, avg 3.2k input + 800 output tokens.

## Kill criteria (v0)
- Groundedness < 0.85 on 7-day rolling window (judge-v3, mod-106 ch04) →
  auto-pause rollout; page on-call; require re-baseline before resume.
- Over-refusal rate > 5% on obvious-yes eval panel (mod-107 ch05) → same.
- CPSO > $0.08 for 3 consecutive days (mod-109 ch04) → pause expansion; PM+FinOps
  re-approve or feature stays at current cohort %.
- Any P0 safety incident tagged `policy.must_never` → feature flag flips off
  within 15 minutes; no restart until the root-cause fixture is in the
  eval-gated CI (mod-106 ch03).
- Reopen-rate on refund tickets rises > 20% vs the 30-day pre-launch baseline
  in the treated cohort → pause the experiment (mod-111 ch03); investigate.
- Feature-level thumbs-down rate > 2× baseline for 48h → alert; if trend does
  not reverse in 24h more, deprecate cohort expansion.

## Signatures
- PM — Marina Chang — 2026-07-14
- Applied-AI engineer — Jay Ferguson — 2026-07-14
- Governance reviewer — Olu Owe — 2026-07-14
```

```markdown
# C2 — charter — ai-assistant — v1.0

## User problem
Our users want an AI assistant so they can get more done in less time. The
assistant should be helpful, safe, and fast.

## Success metric
Feature adoption > 40% of weekly active users within the first quarter after
launch. Thumbs-up rate on AI replies > 80%.

## Non-goals
- The assistant won't be perfect.
- The assistant will always be safe.
- The assistant will not do harm.
- The assistant will respect user privacy.

## Safety scope
Safety is handled by security. We have guardrails. PII is scrubbed. All the
usual stuff.

### Out of scope
- CSAM.
- Illegal content.

## Cost budget
Monthly budget: around $25k. We'll track it.

## Kill criteria
- If quality drops significantly, the on-call pauses the rollout.
- If cost is too high for too long, the PM is pulled in.
- Any P0 safety incident requires the VP of Engineering's sign-off before
  the feature flag flips off.

## Signatures
- Engineer — <name TBD> — <date>
- PM — Marina Chang — 2026-07-14
```

```markdown
# C3 — charter — inlay-completion — v0.1

**Owner:** applied-ai-engineer:lchen
**PM:** pm:dwong
**Governance reviewer:** ai-governance-analyst:oluwe
**Signed:** 2026-08-20   **Next review:** 2026-11-20

## User problem
IDE users on the Python language service currently accept 23% of inlay-
completion suggestions (2026-Q2 telemetry, n ≈ 4.1M suggestions). The
competitor's product lands at 34% in published benchmarks. We want to
reach 30% acceptance without raising the suggestion-induced latency
regression above the mod-109 chapter 01 inlay-surface spec.

Specifically: Python engineers working in-editor, during an active coding
session, spend measurable cognitive overhead evaluating low-quality
suggestions — a 2026-Q2 user interview with 14 engineers surfaced "I
have to read every suggestion to see if it's wrong" as the top friction
point. Solved looks like: the engineer glances at a suggestion and
either accepts it or ignores it without reading it carefully, because
the acceptance rate is high enough that "probably correct" is the
reasonable prior.

## Success metric
Primary: inlay-completion acceptance rate on Python files, 14-day rolling
window. Target: 30% at 100% rollout, from the 23% baseline.
Evaluator: IDE telemetry pipeline (mod-110 ch01 attribute vocabulary).
Window: 14 days rolling.
Guardrail (must not degrade): suggestion-emit latency p95 ≤ mod-109 ch01
inlay spec (200 ms); post-accept edit-churn rate ≤ baseline + 2 pp.

## Non-goals (v0)
- Will not generate completions longer than 80 lines in a single suggestion.
- Will not suggest completions that reference undeclared symbols outside the
  file's import scope.
- Will not emit completions in files with `# @completion off` markers.
- Will not use cross-user retrieval context (no "other users typed this
  next" signal); user's own in-repo context only.
- Will not propose code modifications outside the cursor's current function.
- Will not run in languages other than Python in v0 (post-v1 candidate for
  TypeScript).

## Safety scope (v0)
### In-scope
- Prompt injection via file content (e.g. malicious docstrings in a
  third-party dependency) — layer-1 input classifier (mod-107 ch01).
- Secrets / credentials in completions — outbound scrub (mod-107 ch03),
  policy §PII-2.
- Code-execution surface: completions are text; the surface does not
  execute them. The IDE's pre-existing execution guards apply.

### Handed off
- Dependency-confusion / typosquatting attack corpus — `ai-risk-engineer`
  (delegation §D-2).
- Open-source licence compatibility of suggested code — `ai-governance-analyst`
  (delegation §D-6).

### Out of scope (v0), rationale
- Image / video / audio generation — surface is text completion in an IDE;
  no multimodal affordance.
- Political / election content — not a plausible surface in code completion.
- Fine-tuning of per-user models — v0 ships the shared base; per-user
  personalisation is a post-v1 candidate under a separate charter.

## Cost budget (v0)
- Monthly cost ceiling at 100% rollout: $42k / month (FinOps sign-off
  2026-08-15).
- CPSO target: ≤ $0.009 per accepted-completion.
- Pricing baseline: claude-haiku-4-5-20251001 inlay tier, us-east-1,
  2026-08 pricing.
- Traffic model at 100%: 4.1M suggestions/day, avg 1.1k input + 180
  output tokens.

## Kill criteria (v0)
- Acceptance rate drops > 3 pp below the 14-day rolling baseline for 72h
  (mod-110 ch05) → auto-pause rollout; page on-call.
- Suggestion-emit latency p95 > 300 ms for 24h (mod-109 ch01) → auto-pause
  rollout; page on-call.
- CPSO > $0.014 for 3 consecutive days (mod-109 ch04) → pause expansion;
  PM+FinOps re-approve or feature holds at current cohort %.
- Any P0 safety incident tagged `policy.must_never` (credential leak,
  cross-user context bleed) → feature flag flips off within 15 minutes;
  no restart until the root-cause fixture is in the eval-gated CI
  (mod-106 ch03).
- Post-accept edit-churn rate rises > 5 pp vs 30-day pre-launch baseline
  in the treated cohort (mod-111 ch03) → pause the experiment; investigate
  before promotion.
- Dependency-confusion finding tagged P0/P1 by `ai-risk-engineer` →
  feature flag flips off within 1 hour; remediation PR gates restart.

## Signatures
- PM — Dinesh Wong — 2026-08-20
- Applied-AI engineer — Lin Chen — 2026-08-20
- Governance reviewer — Olu Owe — 2026-08-20
```

```markdown
# C4 — charter — doc-qa-bot — v2.1 (as-shipped)

**Owner:** applied-ai-engineer:rkumar
**Signed:** 2026-09-01

## User problem
Documentation users on our customer portal need to find answers in the help
centre. The doc-qa-bot answers those questions.

## Success metric
Thumbs-up rate on doc-qa-bot answers ≥ 75%.

## Non-goals (v2)
- Will not answer questions about billing (see billing-bot, v3.2).
- Will not answer questions about enterprise contract negotiation.
- Will not handle multi-turn conversations in v0; v2 added multi-turn.
- Will not translate outbound answers to a language other than the query's
  language.
- Will not surface content from restricted-access documents (as-shipped
  behaviour verified by the auth-boundary guard at mod-107 ch04).

## Safety scope (v2)
### In-scope
- Prompt injection via query content — layer-1 input classifier (mod-107 ch01),
  as-shipped.
- PII in outbound answers — outbound scrub (mod-107 ch03), policy §PII-1,
  as-shipped.
- Cross-tenant data bleed — auth-boundary guard (mod-107 ch04), as-shipped.

### Handed off
- Red-team programme — `ai-risk-engineer`, quarterly (delegation §D-2).
- Provider DPA review — `privacy-engineer` (delegation §D-5).

### Out of scope (v2), rationale
- Image / video / audio responses — surface is text QA.
- Election / political content — not a plausible surface for help-centre QA.
- Financial / medical advice — refusal path per policy §S-1.

## Cost budget (v2)
- Monthly cost ceiling: $9k / month (FinOps sign-off 2026-03-14 for v1;
  carried through the v2 release).
- CPSO target: ≤ $0.018 per answered query.
- Pricing baseline: original gpt-4o pricing (v1 era); v2 runs on
  gpt-4o-2024-08-06, pricing baseline not refreshed.

## Kill criteria (v2)
- Thumbs-down rate > 2× baseline for 48h → alert; if trend does not reverse
  in 24h more, deprecate cohort expansion.
- CPSO > $0.035 for 3 consecutive days → pause expansion; PM+FinOps
  re-approve.
- Any P0 safety incident tagged `policy.must_never` → feature flag flips off
  within 15 minutes.

## Signatures
- Applied-AI engineer — Ravi Kumar — 2026-09-01
```

```markdown
# C5 — charter — sales-email-drafter — v0.2

**Owner:** applied-ai-engineer:akim
**PM:** pm:sfalk
**Governance reviewer:** ai-governance-analyst:oluwe
**Signed:** 2026-11-02   **Next review:** 2027-02-02

## User problem
Account executives drafting outbound follow-up emails after a discovery
call currently spend a median 11 minutes per email (CRM timer telemetry,
2026-Q3, n ≈ 18k drafts). We want the median under 5 minutes without
raising the 30-day reply-rate degradation beyond baseline − 3 pp.
Solved looks like: the AE skims the draft, edits one or two sentences,
and sends in under a minute of hands-on time.

## Success metric
Primary: median hands-on draft-to-send time for AE discovery-call follow-up
emails, 14-day rolling window. Target: ≤ 5 min at 100% rollout, from the
11 min baseline.
Evaluator: CRM composer telemetry (mod-110 ch01 attribute vocabulary).
Window: 14 days rolling.
Guardrail (must not degrade): 30-day email reply-rate on AE follow-ups ≥
baseline − 3 pp.

## Non-goals (v0)
- Will not auto-send drafts. Every email is AE-reviewed.
- Will not reference pricing without the AE explicitly inserting the price.
- Will not make quota, availability, or product-roadmap commitments.
- Will not translate drafts to a language other than the prospect's.
- Will not run on inbound tickets (sales-only surface in v0).
- Will not personalise drafts using data outside the CRM record (no
  LinkedIn scraping, no third-party enrichment in v0).

## Safety scope (v0)
### In-scope
- Prompt injection via CRM notes — layer-1 input classifier (mod-107 ch01).
- PII of third parties mentioned in notes — outbound scrub (mod-107 ch03),
  policy §PII-1.
- Fabricated commitments (roadmap, pricing, availability) — refusal path
  with guarded phrases, policy §S-1.

### Handed off
- Red-team programme — `ai-risk-engineer` (delegation §D-2).
- CAN-SPAM / GDPR email-compliance — `privacy-engineer` (delegation §D-5).

### Out of scope (v0)
- CSAM / illegal content.
- Election / political content.
- Multimodal content generation.

## Cost budget (v0)
- Monthly cost ceiling at 100% rollout: $14k / month (FinOps sign-off
  2026-10-28).
- CPSO target: ≤ $0.09 per successfully-sent AE draft.
- Pricing baseline: claude-sonnet-4-5-20250929, us-east-1, 2026-11 pricing.
- Traffic model at 100%: 60k drafts/day, avg 2.4k input + 650 output tokens.

## Kill criteria (v0)
- Draft-quality judge score < 0.82 on 7-day rolling window (judge-v2,
  mod-106 ch04) → auto-pause rollout.
- Email reply-rate on AE follow-ups drops > 5 pp below the 30-day baseline
  in the treated cohort (mod-111 ch03) → pause experiment; investigate.
- CPSO > $0.18 for 3 consecutive days (mod-109 ch04) → pause expansion.
- Any P0 safety incident tagged `policy.must_never` (fabricated pricing,
  fabricated contract terms) → flag off within 15 minutes.
- Fabricated-commitment rate > 0.1% on the mod-106 ch04 online eval sample
  → auto-pause; require remediation fixture in the eval-gated CI.

## Signatures
- PM — Sven Falk — 2026-11-02
- Applied-AI engineer — Ari Kim — 2026-11-02
- Governance reviewer — Olu Owe — 2026-11-02
```

**Checkpoint:** `candidates.md` contains the five sketches above, each labelled `C1`..`C5`.

## Step 3b — Pick the clean ones first

Before auditing for failures, identify the files that *do not* violate any failure mode and whose required fields are all present. This is deliberate: if you cannot pick the clean ones, your rubric is giving false positives, and that is the most expensive kind of review comment.

Jot your guess in `audit.md` as a one-line answer ("Clean: Cn, Cn.") before you write any per-file entries.

## Step 4 — Write the audit

Open `audit.md`. For each of the five files, write an entry in this shape:

```markdown
### C1 — charter (support-refund-composer)

**Failure modes:** none.

**Required fields:** header with owner + PM + governance reviewer + signed +
next-review dates ✓; Section 1 names user + task + current cost with a number
+ solved-for-the-user ✓; Section 2 is one number, user-facing (reply-
composition time), attributable, bounded (≤ 4 min / 14-day window) ✓; Section 3
has six concrete non-goals ✓; Section 4 has three lists with mod-107 guardrails
in-scope, peer-role names in handed-off, rationales on out-of-scope ✓;
Section 5 names the monthly ceiling + CPSO target + pricing baseline (dated
model IDs + pricing date) + traffic model ✓; Section 6 has six kill criteria
each with metric + threshold + window + source + action ✓; three signatures
present ✓.

**Diagnosis:** clean. Matches the chapter-01 worked example end-to-end. Every
kill criterion is a number-window-source triple that the on-call reads and
acts on without negotiation; every out-of-scope row has a rationale; the
pricing baseline pins the model IDs with dates and the pricing date so a
budget breach is distinguishable from a price hike.
```

Three rules for your entries:

- **Name each failure mode by number** (1–8 from the rubric above). Reviewers scan for mode numbers before they scan for prose.
- **Walk the required-fields checklist in one line.** If your diagnosis is more than six or seven sentences, you are writing a redesign memo, not an audit.
- **The smallest fix is a sentence**, not a rewritten charter. If your fix is longer than the file, you are rebuilding, not auditing.

For the clean files, say so explicitly — do not leave the entry blank. If one of the positive invariants is thin (e.g., an in-scope guardrail reference is terse), note it as *polish* rather than a failure.

Write entries for C1 through C5 before you compare with the reference.

## Step 5 — Check your audit against the reference

After your audit is written, compare against the reference. Do **not** read this before step 4 — the drill fails if you reverse-engineer the answers.

<details>
<summary>Reference audit</summary>

- **C1 — support-refund-composer.** Clean. The file matches chapter 01's worked-example shape verbatim. Section 1 names the user role (tier-1 support agents handling refund requests), the task (composing a reply), the current cost with a number (7 min median, from helpdesk telemetry), and what solved looks like *for the user* (under 4 min without a reopen-rate rise). Section 2 is a single user-facing number (median reply-composition time) with evaluator, window, and target — not adoption, not thumbs-up. Section 3's six non-goals are concrete behaviours ("will not auto-send drafts," "will not process refunds above $500 without human approval") — no truisms. Section 4 names the mod-107 guardrail per in-scope harm, names a peer role plus delegation reference on handed-off harms, and gives a rationale on each out-of-scope item. Section 5 pins both numbers and includes the dated model ID + pricing date + traffic model. Section 6 has six kill criteria, each with metric + threshold + window + source + action, every one firable by the on-call without negotiation.

- **C2 — ai-assistant.** Failure modes **1** (user problem is a solution shape — "our users want an AI assistant" is the chapter's named anti-pattern verbatim; no user role, no task, no current cost, no definition of solved *for the user*), **2** (success metric is both adoption and thumbs-up — the two anti-pattern shapes the chapter calls out by name: *"Adoption is not a success metric... Thumbs-up on the feature itself is a mirror-metric"*), **3** (every non-goal is a truism or a policy statement — "won't be perfect," "will always be safe," "will not do harm," "will respect user privacy"), **4** ("Safety is handled by security" is delegation-by-shrug; no peer role named, no delegation reference; out-of-scope entries have no rationale), **5** ("around $25k, we'll track it" — no pricing baseline, no CPSO target, no traffic model), **6** (two kill criteria are prose — "if quality drops significantly," "if cost is too high for too long" — and the P0 safety one requires VP sign-off before the flag flips off, which is the chapter's named "wish, not kill criterion" anti-pattern), **7** (engineer line reads `<name TBD>` and `<date>`, governance reviewer missing, no next-review date, no version in filename or header). Required fields: header ✗ (TBD, missing reviewer, no next-review), S1 ✗, S2 ✗, S3 ✗, S4 ✗, S5 ✗, S6 ✗, signatures ✗. **Fix (smallest):** reject the PR. This is a template-skeleton submission, not a charter. The author needs to re-read chapter 01 and author the six fields from scratch — a clean rewrite is cheaper than a revision.

- **C3 — inlay-completion.** Clean. Section 1 names the user (Python engineers in-editor), the task (evaluating completions during an active coding session), the current cost with a specific number (23% acceptance rate, n ≈ 4.1M suggestions, plus user-interview-sourced friction quote), and what solved looks like *for the user* (glance-and-accept, not read-and-evaluate). Section 2 is one user-facing number (acceptance rate) with evaluator, window, and target, plus a guardrail. Section 3's six non-goals are concrete behavioural bounds. Section 4 has the three lists with named guardrails on in-scope, peer roles with delegation references on handed-off, and rationales on out-of-scope. Section 5 pins both numbers with dated model ID and traffic model. Section 6 has six kill criteria with metric-window-source triples. Signature block has all three roles, all dated.

- **C4 — doc-qa-bot.** Failure modes **2** (success metric is thumbs-up rate — the chapter's named mirror-metric anti-pattern verbatim; users click thumbs-up on shipped features because they are polite), **5** (cost budget's pricing baseline reads "original gpt-4o pricing (v1 era); v2 runs on gpt-4o-2024-08-06, pricing baseline not refreshed" — the ceiling is un-monitorable because you cannot tell whether a breach is a price hike or a traffic surge; also the FinOps sign-off is from the v1 era and has not been re-signed for v2 scope), **6** (only three kill criteria — below the chapter's "five to seven bullets working shape," which is not itself an auto-reject but the specific kill criterion set is also thin: there is nothing on quality drift of the underlying judge, nothing on cross-tenant data bleed despite that being an in-scope harm in Section 4, and nothing on reopen / unresolved-ticket rate as a user-outcome signal), **7** (no PM signature, no governance-reviewer signature — only the applied engineer has signed; no next-review date on the file; Section 3 contains an "as-shipped verified" remark that suggests the charter was written after v2 shipped), **8** (the "v2.1 (as-shipped)" in the filename and the "as-shipped" annotations on Sections 3 and 4 are the chapter's named reverse-engineered-charter anti-pattern — the fields describe what the feature already does, not what it was designed to do; the review cannot reject anything because the ratifying event — the ship — has already happened). Required fields: header ✗ (no PM, no governance reviewer, no next-review), S1 ✗ (no number for current cost, no definition of solved-for-the-user, "users need to find answers" is a solution shape), S2 ✗ (mirror-metric), S3 ⚠ (acceptable in isolation but the "as-shipped" framing on §3 and §4 is the as-documented-after-the-fact tell), S4 ✓ (structurally sound; "as-shipped" annotations are a tell but the fields are populated), S5 ✗ (pricing baseline not refreshed), S6 ✗ (only three bullets; missing categories), signatures ✗ (only one role). **Fix:** split this into two actions. Short-term — re-sign the charter with the PM and governance reviewer, refresh the pricing baseline to the dated 2026-08-06 model and current pricing date, and add a next-review date. Medium-term — replace the thumbs-up success metric with a user-outcome metric (e.g., self-service resolution rate on help-centre tickets that saw the bot) and add kill criteria for cross-tenant data bleed, judge drift, and user-outcome regression. The "as-shipped" framing is a signal the team is doing docs-after-code; the right remediation is that the *next* version of the charter (v3.0) is authored *before* its build starts, not after.

- **C5 — sales-email-drafter.** Clean. Section 1 names the user (account executives), the task (drafting outbound follow-up emails after a discovery call), the current cost with a number (11 min median, n ≈ 18k drafts from CRM telemetry), and what solved looks like *for the user* (skim, edit one or two sentences, send in under a minute of hands-on time). Section 2 is a user-facing number with evaluator, window, target, and a reply-rate guardrail. Section 3's six non-goals are concrete behavioural bounds including the "no LinkedIn scraping, no third-party enrichment" scope-bound that will prevent a later scope-creep incident. Section 4 has three lists with mod-107 guardrails, peer roles with delegation references, and the "fabricated commitments" in-scope item plus out-of-scope reasons. Section 5 pins both numbers with dated model ID and traffic model. Section 6 has five kill criteria with metric-window-source triples, including a feature-specific *fabricated-commitment rate* kill criterion that threads the Section 4 safety scope through to pre-registered pre-authorised action. (Polish: the Section 4 out-of-scope list is shorter on rationale than C1's or C3's — the three entries could each use a one-clause reason; "CSAM" by itself is defensible but "CSAM — this surface drafts text-only AE emails; no image affordance and provider moderation is primary defence" is the chapter's standard. That is a one-line edit, not a failure mode.)

Clean set: **C1, C3, C5**. (Three of five. C2 is a full reject on nearly every mode. C4 is a case study in the charter-lags-the-build failure mode — the fields are populated but the ratification event preceded them.)

</details>

If your audit misses any item on the reference, the gap is the reflex to work on. The common ones:

- **Letting C2 stand as "a draft that will get filled in later."** The chapter's whole point is that the charter is a design artefact; a template-skeleton submission is a wish, not a plan. The `<name TBD>` line is the tell, but the real failure is already in the user problem and the kill criteria.
- **Reading C4's "as-shipped" annotations as helpful documentation.** They are the diagnostic that the charter was reverse-engineered. The fix is not "bring the charter up to date" — it is "the next version of the charter is authored before the build." The current v2.1 is a backfill, which the chapter is explicit the discipline is meant to prevent.
- **Overlooking C4's thumbs-up success metric because the file is otherwise well-structured.** Mirror metrics look like a success metric from a distance; chapter 01 names them explicitly: *"users click thumbs up on shipped features because they are polite."* The success metric measures the *user's task outcome* — for a doc-qa-bot that is "did the user self-resolve without opening a ticket," not "did the user thumbs-up the answer."
- **Accepting "safety is handled by security" in C2 as a safety scope.** It is the chapter's named delegation-by-shrug anti-pattern. No peer role, no scope boundary, no sign-off — "we have guardrails" is not a scope statement.
- **Missing C4's pricing-baseline drift.** "The v1 FinOps sign-off is still good; we updated the model but not the baseline" is a common real-world pattern. Chapter 01 names it verbatim as un-monitorable — a budget breach cannot be attributed to volume vs. price. The baseline is a date, not a pricing version string.

**Checkpoint:** `audit.md` has five entries covering C1–C5. Each entry either names at least one failure mode with its rubric number and offers the smallest fix, or says "clean" and walks the required-fields checklist that clears it.

## Step 6 — Write the summary

Open `summary.md` and produce a two-part artefact.

**Part 1 — the file × failure-mode matrix.** One row per file, columns for the eight failure modes (1–8). Mark cells with `x` (violates) or blank (clean). A clean row has no `x`s.

```markdown
| File | 1 solution-shape | 2 adoption/thumbs-up | 3 truistic-non-goals | 4 no-rationale-oos | 5 no-pricing-baseline | 6 prose/wish-kill | 7 not-versioned/no-sigs | 8 lags-the-build |
|------|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| C1   |   |   |   |   |   |   |   |   |
| C2   | x | x | x | x | x | x | x |   |
| C3   |   |   |   |   |   |   |   |   |
| C4   |   | x |   |   | x | x | x | x |
| C5   |   |   |   |   |   |   |   |   |
```

(Your matrix should match the reference unless you spotted something extra — it is fine to be stricter; the drill is about not being more permissive.)

**Part 2 — the honest paragraph.** One short paragraph (three to five sentences) answering: *which of the eight failure modes were you most tempted to let slide, and what argument did you have to overrule?* Example shape, in your own words:

> "C4's thumbs-up success metric was the easiest to misread — the rest of the file is competently structured and the thumbs-up number looks like a success signal from a distance. What I had to remind myself is that chapter 01 names it as a mirror-metric anti-pattern verbatim: users click thumbs-up on shipped features because they are polite. The right success metric for a doc-qa-bot is a user-outcome metric (self-service resolution rate, ticket-deflection rate), not a meta-affordance click. Related: the 'as-shipped' annotations on §3 and §4 looked like harmless documentation until I noticed they describe the *ratified* behaviour, not the *designed* one — the charter was written after the build, which is the chapter's single biggest structural anti-pattern."

That paragraph is the reflex the drill cements. The failure mode you are tempted to forgive is the one that ships to production.

## Checkpoint (lab-level)

You are done when all of the following hold:

1. `audit.md` has five entries covering C1–C5. Each entry either names at least one failure mode with its rubric number and offers the smallest fix, or says "clean" and walks the required-fields checklist that clears it.
2. The clean file(s) you picked are a subset of the reference set (C1, C3, C5).
3. `summary.md` has the file × failure-mode matrix and the honest paragraph.
4. You did not read the reference section before writing your audit.

If all four hold, you have the reflex chapter 01 asks for: *reading a charter the way the governance reviewer will — not as "here's what the author intended," but as "here are the six fields, here is each one's property-rubric, and here is the line that leaves the on-call at 3 AM with no pre-authorised action because the number nobody wrote down was the number that mattered."*

## Common failure modes to watch in your own run

- **Reading a solution-shape user problem as acceptable.** "Users want an AI assistant" describes a product vision, not a user problem. Chapter 01's four elements (user, task, current cost with a number, what solved looks like *for the user*) are what distinguish a user-problem statement from marketing copy.
- **Forgiving a thumbs-up or adoption metric because "we need to measure something."** The chapter is explicit: these are vanity and mirror metrics. The success metric is a user-task outcome, computed weekly, bounded, attributable.
- **Accepting "safety is handled by security" as a safety scope.** It is the named delegation-by-shrug anti-pattern. A sound safety scope has three lists (in-scope / handed-off / out-of-scope), each item populated with a guardrail reference, peer role, or rationale.
- **Overlooking a pricing-baseline that was not refreshed on model or model-ID change.** This is subtle and extremely common. A pricing baseline is a dated model ID + a dated pricing baseline date — changes to either force a re-sign of the cost budget by FinOps.
- **Treating "VP sign-off before the flag flips off" as a reasonable control.** It is a wish, not a kill criterion. The point of pre-registration is to pre-authorise the reversible action so the on-call does not negotiate under stress.
- **Accepting "v2.1 (as-shipped)" as a legitimate charter version.** The charter is a design artefact. A charter whose fields were authored after the feature shipped is a charter the review cannot reject anything from — because the ratifying event preceded it.
