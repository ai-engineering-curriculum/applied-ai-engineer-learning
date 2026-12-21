# lab-02: Rollback-Runbook Audit Drill

**Estimated effort:** 45–60 minutes
**Covers:** [chapter 04 — Hot Rollback of a Bad Prompt](../04-hot-rollback-of-a-bad-prompt.md), §"Prompt registry semantics — append-only, versioned, cheap to read," §"The rollback SLA — a specific number, on the wall," §"Blast-radius containment — the flag hierarchy," §"The rollback drill — rehearse the path monthly," §"The rollback runbook — one page, one command," and §"Anti-patterns."

## Objective

Build the reflex of reading a one-page `docs/runbook-rollback.md` + `docs/rollback-sla.md` pair for an LLM feature and deciding, in under five minutes per file, whether the on-call will reach mitigation in the pre-registered SLA window — or whether the runbook will send them to a stale dashboard URL, make them reason through three paragraphs of prose at 3 AM, or route every incident through the kill switch because the flag hierarchy was never built. You will audit a pre-written pack of six candidate runbook sketches, label each against the chapter-04 failure modes, and write the smallest fix per file.

This is the pre-implementation drill underneath [exercise-04](../exercises/exercise-04-hot-rollback-of-a-bad-prompt.md). The exercise asks you to build and rehearse a real rollback substrate; this lab isolates the reflex you need before you can approve a peer's runbook PR — reading the runbook the way the receiving on-call at 3 AM will.

## Prerequisites

- You have read [chapter 04](../04-hot-rollback-of-a-bad-prompt.md) in full, especially §"Prompt registry semantics," §"The rollback SLA — a specific number, on the wall," §"Blast-radius containment — the flag hierarchy," §"The rollback drill — rehearse the path monthly," §"The rollback runbook — one page, one command," and §"Anti-patterns."
- You do **not** need a flag provider, a prompt registry, a pager, or any runtime for this lab — the deliverable is a Markdown memo. ~45–60 minutes of reading and writing.

## Expected outputs

- A directory `~/mod-111-lab-02/` with:
  - `audit.md` — one entry per candidate file, labelling the failure mode(s) by number and offering the smallest fix per file.
  - `summary.md` — a short closing table (file × failure modes) and a one-paragraph note on *which failure mode you found yourself most tempted to let slide*.

## Step 1 — Create the workspace

```bash
mkdir -p ~/mod-111-lab-02
cd ~/mod-111-lab-02
```

**Checkpoint:** `~/mod-111-lab-02` exists and is your working directory.

## Step 2 — Fix the rubric

Before you read any files, write the rubric in a scratch file. The disciplines the audit is scoring against:

**Required fields a sound runbook / SLA pair includes** (chapter 04 §"The rollback SLA — a specific number, on the wall," §"The rollback runbook — one page, one command," §"Blast-radius containment — the flag hierarchy," §"The rollback drill — rehearse the path monthly"):

- A **header** naming the feature, the owner (specific person or team), the published SLA numbers (TTD / TTDe / TTE targets), and the **last-drilled date**. Chapter 04: *"Publish the SLA. Track TTD / TTDe / TTE per incident."* And on the drill: *"A rollback path that has never been exercised in a rehearsal is a rollback path that will fail on its first real firing."* A last-drilled date more than a month old is a drill cadence failure; a missing date is a rollback path that has never been exercised.
- A **TTD / TTDe / TTE decomposition** with specific numbers. Chapter 04's working targets: *"TTD: 5–15 minutes for critical surfaces. TTDe: 2–5 minutes. TTE: 30–90 seconds."* The overall SLA is `TTD + TTDe + TTE`; *"a working number for a mature applied-AI feature is **10–20 minutes end-to-end for slow-burn regressions**, **≤ 5 minutes for hard-gate breaches** (auto-rollback path from [chapter 02] fires on the alert, not on a human decision)."* Missing TTE specifically is the most common SLA failure: *"the number that hurts the most is almost always TTE — teams cut TTD (better alerts) and TTDe (better runbook) and then discover they built a rollback path that takes 15 minutes to propagate because the flag SDK cache never checked in."*
- A **flag hierarchy** section naming the levers from smallest to largest containment: prompt / model / cohort / kill switch. Chapter 04's hierarchy verbatim: *"`support_agent.enabled` (kill switch — feature on/off entirely); `support_agent.cohort` (percentage rollout — 0..100); `support_agent.prompt_id` (multivariate — which prompt version); `support_agent.model_id` (multivariate — which model); `support_agent.max_tokens` (config — inference parameter)."* The rollback-shape-to-lever mapping must be explicit: bad prompt → `prompt_id`, bad model → `model_id`, bad rollout state → `cohort = 0`, feature-shape regression → `enabled = false`. The smallest lever fires first.
- A **fail-closed defaults** line restating that the `default_value` for `prompt_id` and `model_id` is the current LKG, never the new variant. Chapter 04: *"**'Fail closed' defaults everywhere.** If the flag SDK cannot reach the control plane and its cache expires, the `default_value` for the prompt/model flag is the **last-known-good** version — never the new variant, never `None`."* This is the chapter 01 invariant restated at the rollback altitude because it's what makes the rollback path survive a control-plane outage.
- A **Step-1 "identify the bad variant"** section with a **specific** link — a trace-UI query URL or a saved-query identifier — not a prose "investigate the SLO dashboard." Chapter 04's rule: *"**Every alert in the table links to a playbook, and every playbook has a first step that is one command.** Not 'investigate the SLO dashboard' — a specific link to a specific saved query. Not 'consider rolling back the prompt' — the exact command that rolls the prompt back, with the argument names filled in. At 3 a.m. the on-call reads for keywords and clicks; the runbook that requires them to reason is a runbook that produces longer incidents."*
- A **Step-2 "roll back"** section with the exact flag key, the exact target value (the LKG), **and** a copy-pastable CLI command as an alternative to the UI. Chapter 04's worked example: *"In LaunchDarkly / OpenFeature UI: Flag: `support_agent.prompt_id`, Set value: `support_answer_v14` (last-known-good; check the pinned commit in `docs/lkg.md`), Save and confirm. CLI alternative (if the UI is down or you are in the middle of the night): `$ ld-cli flag update --project support --env prod --flag support_agent.prompt_id --value support_answer_v14`"* The LKG value must be sourced from a documented place (`docs/lkg.md` or equivalent) — not inlined in the runbook where it goes stale.
- A **Step-3 "verify"** section naming which metric to watch, what threshold means the rollback landed, and what to do if it didn't (escalate to `enabled = false` or the next-higher lever).
- A **Step-4 "notify"** section naming the specific channel(s) and the template message.
- A **prompt-registry semantics** reference — either inline or a link to the registry's README — confirming that the registry is **append-only** (the LKG version is still there because it was never deleted), **content-addressed or monotonic-integer** versioned, with every LLM span carrying `app.prompt.id` and `app.prompt.template_hash`. Chapter 04: *"the rollback path is a **runtime pointer flip**, not a deploy. The pointer is a **flag**, the target is an entry in an **append-only prompt registry**, and the flip propagates via the flag SDK's cache in seconds."*
- A **length constraint**: one printed page. Chapter 04: *"**The runbook the on-call reads at 3 AM is one page.**"* A multi-page runbook with "read these three paragraphs and infer which scenario applies" is the 42-minute-to-mitigation shape mod-110 chapter 05 names.
- A **storage location** line: the runbook lives next to the code, is version-controlled, and is linked from every alert. Chapter 04: *"**The runbook lives next to the code, is version-controlled, and is linked from every alert.** It is not in a wiki that only the two most senior engineers can find. It is not in a Slack pinned message that scrolled off six months ago. The paging system's alert text includes a direct link to it."*

**The eight runbook / SLA failure modes to score each file against** (numbered 1–8 so you can label the audit rows):

1. **No published TTD / TTDe / TTE numbers, or SLA missing a component.** The SLA doc either has no specific targets, or publishes TTD and TTDe but is silent on TTE. Chapter 04's anti-pattern verbatim: *"The rollback SLA is not published. No one can hold themselves accountable to a number no one knows. Publish TTD / TTDe / TTE targets and track per-incident."* Missing TTE is specifically called out: *"The number that hurts the most is almost always TTE — teams cut TTD (better alerts) and TTDe (better runbook) and then discover they built a rollback path that takes 15 minutes to propagate because the flag SDK cache never checked in."*
2. **Kill switch as the only rollback lever (or hierarchy collapsed to one layer).** The runbook's rollback step is always `support_agent.enabled = false`, or the flag hierarchy is not laid out, or the rollback-shape-to-lever mapping is missing so every incident gets the kill switch. Chapter 04's anti-pattern verbatim: *"The kill switch is the only rollback lever. Every rollback becomes a full feature outage. The flag hierarchy exists so the smallest lever gets pulled first."*
3. **Registry is mutable / deletable / "latest"-aliased / not content-addressed.** The runbook or registry notes say "we delete deprecated entries," or the feature code resolves against `latest`, or the registry supports overwrite. Chapter 04's anti-pattern verbatim: *"The registry is not append-only. Someone 'cleaned up' the bad version and now the retro has to work from git history alone. Retros need the exact template that was live; a registry that supports delete is a registry that will lose the evidence."* The paired invariant: *"`latest` is an alias, not a version; feature code never resolves against `latest`. This is the same reason mod-108 tells you to pin dated model IDs."*
4. **`default_value` wrong / fail-open / silent on defaults.** The runbook does not state the fail-closed default, or the flag's `default_value` is set to the new variant, or the SDK falls back to `None` on a control-plane outage. Chapter 04: *"Fail-closed defaults everywhere."* Anti-pattern verbatim: *"`default_value` is the new variant. A control-plane outage flips 100% of traffic to the un-vetted variant. The rollback is the fresh deploy of a fix — twenty minutes minimum, and by definition happens when the flag layer is unavailable."*
5. **Step-1 is "investigate the dashboard" — no specific query or link.** The runbook says "open the trace dashboard and look for the failing arm" with no URL or saved-query link. Chapter 04's anti-pattern verbatim (via the chapter's runbook-shape rule): *"At 3 a.m. the on-call reads for keywords and clicks; the runbook that requires them to reason is a runbook that produces longer incidents."* Mapped specifically: *"Not 'investigate the SLO dashboard' — a specific link to a specific saved query. Not 'consider rolling back the prompt' — the exact command that rolls the prompt back, with the argument names filled in."*
6. **No copy-pastable CLI command / UI-only.** The runbook says "open the LaunchDarkly console, find the flag, click the right value" but has no CLI command. Chapter 04's rule: *"CLI alternative (if the UI is down or you are in the middle of the night)."* A UI-only path fails when the UI is slow, when the on-call does not have console access configured, or when the console is down. The runbook needs both.
7. **No `app.prompt.id` / `app.prompt.template_hash` on spans / rollback-not-provable-in-trace.** The runbook or SLA doc does not reference the trace-level invariant that every LLM span carries `app.prompt.id` and `app.prompt.template_hash`, or step-3 verification is "wait until the alert clears" rather than "confirm the trace carries the LKG `app.prompt.id`." Chapter 04's anti-pattern verbatim: *"No `app.prompt.id` on the span. Rollback lands, but there is no proof in the trace. The retro devolves into 'we think it landed at 14:10 based on when the alert cleared.' Emit the attribute on every LLM span."*
8. **Stale / absent drill cadence — "last drilled" more than 30 days old or missing / drill only exercises the flag flip.** The header has no `Last drilled` line, or the date is more than ~30 days stale, or the drill description says "flipped the flag and watched the metric" without naming the paging path, credentials, or dashboard URL as parts of the exercise. Chapter 04's anti-patterns verbatim: *"The rollback runbook is stale. The flag was renamed, the dashboard URL moved, the LKG version in the runbook is two versions old. Discovered at 3 AM. The monthly drill exists specifically to catch this."* And: *"Rollback drills that only exercise the flag flip. The drill doesn't test the paging path, the credential access, the escalation channel. All of those fail in the real incident. Rehearse the whole loop."*

A file is clean only when every required field is present *and* none of the eight failure modes applies. "Clean" is a signal of confidence, not laziness — a file that is sound should be called sound.

## Step 3 — Read the six candidate sketches

Paste the following into `candidates.md` in your workspace so you can annotate alongside it. Each sketch is drawn from the shapes real teams ship on their first `docs/runbook-rollback.md` + `docs/rollback-sla.md` PR. Two of the six are soundly-written (control cases); four hide one or more of the failure modes.

Assume PR-gate context: these sketches land in `docs/` for a feature's first rollback-substrate review. The SLA and the runbook are conventionally kept as separate files; some of the candidates combine them, some separate them — read as-is.

```markdown
# R1 — rollback runbook — support_agent — 2026-11-05
Owner: @ai-apps on-call rotation. Last drilled: 2026-10-30
(`docs/rollback-drill-2026-10.md`). SLA: TTD ≤ 10 min, TTDe ≤ 3 min,
TTE ≤ 60 s. End-to-end target: 15 min (slow burn), 5 min (hard-gate
auto-rollback). Fail-closed defaults: `support_agent.prompt_id` default
= `support_answer_v14` (current LKG per `docs/lkg.md`);
`support_agent.model_id` default = `gpt-4o-2024-08-06`.

## Flag hierarchy (smallest → largest)
- `support_agent.prompt_id`  — rollback shape: bad prompt
- `support_agent.model_id`   — rollback shape: bad model
- `support_agent.cohort`     — rollback shape: bad cohort rollout
- `support_agent.enabled`    — rollback shape: feature-wide damage only
Pull the smallest lever that will fix the incident.

## Step 1 — Identify the bad variant
Open the saved trace query:
<https://traces.internal/query/saved/support-agent-active-variants-15m>
Filter: `app.feature = "support_agent" AND app.experiment.arm != "control"`
in the last 15 minutes. The failing arm's `app.prompt.id` names your
target.

## Step 2 — Roll back
In the LaunchDarkly UI:
  Flag: `support_agent.prompt_id`
  Set value: *the LKG from `docs/lkg.md`* (currently `support_answer_v14`)
  Save; confirm.

CLI alternative:
  $ ld-cli flag update --project support --env prod \
      --flag support_agent.prompt_id --value "$(yq .support_agent.prompt_id docs/lkg.md)"

If the incident is a bad model, same shape with
`support_agent.model_id`. If the cohort is wrong, drop
`support_agent.cohort` to 0. Only escalate to
`support_agent.enabled = false` if the four smaller levers do not stop
the damage.

## Step 3 — Verify
Open the same saved query. Within 60 s, every new span should carry
`app.prompt.id == "<LKG>"` and `app.prompt.template_hash` matching the
LKG entry in the registry. If not, escalate to
`support_agent.enabled = false` and page @ai-apps-managers.

The refusal-rate panel on the status page should return to its
pre-incident baseline within 3 min.

## Step 4 — Notify
Post in `#inc-support-agent`:
  "Rolled back `support_agent.prompt_id` to <LKG> at <UTC>.
   Pre-incident baseline on refusal rate recovered at <UTC>.
   Investigating root cause; retro TBD."

## Prompt registry
Append-only; content-addressed (`sha256(template)[:12]`) and tagged
with monotonic integer suffix (`v14`, `v15`). `latest` is NOT a version;
feature code resolves by `prompt_id` only. Deprecated entries are
annotated with `deprecated_reason`, not deleted. Every LLM span carries
`app.prompt.id` and `app.prompt.template_hash` per mod-110 chapter 01.

## Storage
This runbook lives at `docs/runbook-rollback.md` in the feature's repo;
version-controlled; linked from every burn-rate alert
(`docs/alerts/canary-burn.yaml` carries the URL in the alert body).
```

```markdown
# R2 — runbook — support_agent — 2026-11-05
Owner: TBD. SLA: we aim to be fast.

If you are paged:

1. Look at the dashboards and figure out what's happening.
2. If something is clearly broken, flip `support_agent.enabled` to false
   in LaunchDarkly. That takes everyone off the feature. The static
   fallback is already there.
3. Post in #support-eng that you did it.
4. File a ticket to figure out the root cause.

The prompts are in the repo under `prompts/`. If you want to try rolling
back the prompt instead of killing the feature, you can edit
`prompts/support_answer.py` and ship a hot-fix PR — CI is usually
15 minutes.
```

```markdown
# R3 — runbook — inlay — 2026-11-05
Owner: @ide-platform on-call. Last drilled: 2026-10-24
(`docs/rollback-drill-2026-10-inlay.md`). SLA: TTD ≤ 8 min,
TTDe ≤ 3 min, TTE ≤ 45 s. End-to-end target: 12 min (slow burn),
4 min (hard-gate auto-rollback). Fail-closed defaults:
`inlay.prompt_id` default = `inlay_v3` (LKG per `docs/lkg.md`);
`inlay.model_id` default = `gpt-4o-mini-2024-07-18`.

## Flag hierarchy (smallest → largest)
- `inlay.prompt_id`  — bad prompt
- `inlay.model_id`   — bad model
- `inlay.cohort`     — bad cohort rollout
- `inlay.enabled`    — feature-wide damage only

## Step 1 — Identify the bad variant
Saved trace query:
<https://traces.internal/query/saved/inlay-active-variants-15m>
Filter: `app.feature = "inlay" AND app.experiment.arm != "control"`
last 15 min.

## Step 2 — Roll back
UI: LaunchDarkly, flag `inlay.prompt_id`, set to LKG from `docs/lkg.md`.

CLI:
  $ ld-cli flag update --project ide --env prod \
      --flag inlay.prompt_id --value "$(yq .inlay.prompt_id docs/lkg.md)"

Bad model: same shape with `inlay.model_id`. Bad cohort:
`inlay.cohort = 0`. Full-feature outage only: `inlay.enabled = false`.

## Step 3 — Verify
Same saved trace query: within 45 s, every new span carries
`app.prompt.id == "<LKG>"`. Status-page completion-acceptance panel
returns to baseline within 2 min.

## Step 4 — Notify
Post in `#inc-ide-inlay`:
  "Rolled back `inlay.prompt_id` to <LKG> at <UTC>. Baseline
   recovered at <UTC>. Root cause investigation open."

## Prompt registry
Append-only; `sha256(template)[:12]` + monotonic integer suffix.
`latest` is NOT a version. Deprecated entries annotated. Spans carry
`app.prompt.id` + `app.prompt.template_hash`.

## Storage
`docs/runbook-rollback-inlay.md`; linked from
`docs/alerts/inlay-burn.yaml`.
```

```markdown
# R4 — rollback runbook — summariser — 2026-11-05
Owner: @data-platform. Last drilled: 2025-12-10 (yes, nearly a year ago;
on the quarterly list for next cycle).

SLA: we target a 30-minute rollback end to end. Internally we break
that into "detect" and "recover."

## Rollback steps
1. On the trace dashboard, filter by `app.feature = "nightly_summariser"`
   and look at the recent traces to see what's going on. If you can
   determine the failing variant, go to step 2.
2. Hot-fix PR: edit `prompts/nightly_summariser_prompt.py` and revert
   the offending change. Push, wait for CI (~15 min), deploy.
   Alternative: toggle `summariser.enabled` to false on the flag
   provider's UI; this routes traffic to the fallback summariser.
3. Watch the dashboard until metrics look normal.
4. Post in Slack #data-eng so the team knows what happened.

The prompt is stored in the prompts/ directory in the repo; we edit the
file in place and ship — "versioning" for prompts is handled by git.
Our flag provider returns `latest` for the prompt ID when queried, which
resolves to whatever is deployed.

## Storage
This runbook lives in Confluence at
<https://confluence.internal/pages/viewpage.action?pageId=49213>
```

```markdown
# R5 — rollback-SLA — chat_panel — 2026-11-05
Owner: @app on-call. Last drilled: 2026-10-20 (`docs/drill-oct-2026.md`).

SLA: TTD ≤ 10 min, TTDe ≤ 3 min. End-to-end: under 15 min. TTE: not
published — the flag provider's cache-refresh latency is a platform-
team concern and we treat it as a black box.

Flag hierarchy (small → large):
- `chat_panel.prompt_id`  — bad prompt
- `chat_panel.model_id`   — bad model
- `chat_panel.cohort`     — bad cohort
- `chat_panel.enabled`    — feature-wide damage

Fail-closed defaults: `chat_panel.prompt_id` default = current LKG from
`docs/lkg.md`. `chat_panel.model_id` default = LKG dated model.

## Runbook — Step 1 (Identify)
Saved trace query:
<https://traces.internal/query/saved/chat-panel-active-15m>
Filter: `app.feature = "chat_panel"`, `app.experiment.arm != "control"`,
last 15 min. The failing arm's `app.prompt.id` names your target.

## Step 2 (Roll back)
UI: LaunchDarkly, flag `chat_panel.prompt_id`, set to LKG.
CLI:
  $ ld-cli flag update --project app --env prod \
      --flag chat_panel.prompt_id --value "$(yq .chat_panel.prompt_id docs/lkg.md)"

Bad model: same shape, `chat_panel.model_id`. Bad cohort rollout:
`chat_panel.cohort = 0`. Full-feature damage only:
`chat_panel.enabled = false`.

## Step 3 (Verify)
Same saved query: within <TTE — not published>, every new span should
carry `app.prompt.id == "<LKG>"` and matching
`app.prompt.template_hash`. Watch the refusal-rate panel return to
baseline.

## Step 4 (Notify)
Post in `#inc-chat-panel`: "Rolled back `chat_panel.prompt_id` to <LKG>
at <UTC>. Baseline recovered at <UTC>. Root cause TBD."

## Prompt registry
Append-only; `sha256(template)[:12]`. `latest` is an alias, not a
version. Deprecated entries are annotated. Spans carry `app.prompt.id`
and `app.prompt.template_hash`.

## Storage
`docs/runbook-rollback.md` + `docs/rollback-sla.md`; linked from every
alert.
```

```markdown
# R6 — rollback runbook — kb_qa — 2026-11-05
Owner: @docs-ai. Last drilled: 2026-10-28
(`docs/rollback-drill-2026-10-kbqa.md`). SLA: TTD ≤ 10 min,
TTDe ≤ 3 min, TTE ≤ 60 s. End-to-end target: 15 min.

Fail-closed defaults: `kb_qa.prompt_id` default = LKG from
`docs/lkg.md`. `kb_qa.model_id` default = LKG dated model.

## Flag hierarchy
- `kb_qa.prompt_id`  — bad prompt
- `kb_qa.model_id`   — bad model
- `kb_qa.cohort`     — bad cohort rollout
- `kb_qa.enabled`    — feature-wide damage only

## Step 1 — Identify
At incident time, open the trace UI and look at recent spans for the
`kb_qa` feature. Find the variant that's producing the bad behaviour.
You should see the failing `app.prompt.id` on the span.

## Step 2 — Roll back
UI: LaunchDarkly, flag `kb_qa.prompt_id`, set to LKG from `docs/lkg.md`.

(No CLI path documented — if the UI is down, page the platform team.)

## Step 3 — Verify
Watch the metric panels on the status page. They should return to
baseline within a few minutes.

## Step 4 — Notify
Post in `#inc-kb-qa` with a note on what happened.

## Prompt registry
Append-only; `sha256(template)[:12]`. `latest` is NOT a version. Spans
carry `app.prompt.id` and `app.prompt.template_hash`. Deprecated
entries annotated, not deleted.

## Storage
`docs/runbook-rollback-kbqa.md`; linked from
`docs/alerts/kbqa-burn.yaml`.
```

**Checkpoint:** `candidates.md` contains the six sketches above, each labelled `R1`..`R6`.

## Step 3b — Pick the clean ones first

Before auditing for failures, identify the files that *do not* violate any failure mode and whose required fields are all present. If you cannot pick the clean ones, your rubric is giving false positives.

Jot your guess in `audit.md` as a one-line answer ("Clean: Rn, Rn.") before you write any per-file entries.

## Step 4 — Write the audit

Open `audit.md`. For each of the six files, write an entry in this shape:

```markdown
### R1 — rollback runbook (support_agent)

**Failure modes:** none.

**Required fields:** Owner named and specific ✓; last-drilled date within
30 days with linked artefact ✓; published TTD / TTDe / TTE numbers with
end-to-end targets for both slow-burn and hard-gate shapes ✓; fail-closed
defaults for prompt_id and model_id ✓; flag hierarchy with rollback-shape
mapping ✓; Step-1 specific saved-query URL (not "investigate the
dashboard") ✓; Step-2 exact flag key + target + copy-pastable CLI with
LKG sourced from `docs/lkg.md` ✓; Step-3 verification via `app.prompt.id`
on new spans + escalation to `enabled = false` if rollback doesn't land ✓;
Step-4 specific channel + template message ✓; append-only +
content-addressed + no-`latest` registry + span attributes named ✓;
storage: next to code, version-controlled, linked from alert ✓.

**Diagnosis:** clean. Every structural invariant is in place; TTE is
specifically published (60 s), the flag hierarchy is laid out
smallest-first, the CLI command sources the LKG from `docs/lkg.md` via
`yq` (so a stale inlined value cannot drift), and the registry invariants
are stated inline so a fresh on-call reading cold has the whole picture.
```

Three rules for your entries:

- **Name each failure mode by number** (1–8 from the rubric above).
- **Walk the required-fields checklist in one line.** If your diagnosis is more than six or seven sentences, you are writing a redesign memo.
- **The smallest fix is a sentence**, not a rewritten runbook.

For the clean files, say so explicitly. If a positive invariant is thin, note it as a *polish* rather than a failure.

Write entries for R1 through R6 before you compare with the reference.

## Step 5 — Check your audit against the reference

Compare after your audit is written. Do **not** read this before step 4.

<details>
<summary>Reference audit</summary>

- **R1 — support_agent runbook.** Clean. Every structural invariant is in place. Owner is a named rotation, last-drilled date is within 30 days with the artefact linked; TTD / TTDe / TTE are all three published with specific numbers and end-to-end targets for both slow-burn (15 min) and hard-gate (5 min) shapes. Fail-closed defaults for `prompt_id` and `model_id` are named explicitly. Flag hierarchy is laid out smallest-first with the rollback-shape mapping. Step-1 is a specific saved-query URL (not "investigate the dashboard"). Step-2 has the exact flag key, the target value sourced from `docs/lkg.md`, and a copy-pastable CLI command that reads the LKG via `yq` (so a stale inlined LKG cannot drift). Step-3 verification is via `app.prompt.id` on new spans, with escalation to the kill switch if rollback does not land. Step-4 names the specific channel and the template message. Prompt-registry invariants are all stated: append-only, content-addressed + monotonic integer, `latest` explicitly not a version, deprecated entries annotated not deleted, spans carrying `app.prompt.id` + `app.prompt.template_hash`. Storage is next to code, version-controlled, linked from the alert. (Polish: Step 2's "only escalate to `enabled = false` if the four smaller levers do not stop the damage" is strong; a one-line note on *when* the cohort-drop is the right lever vs the prompt-flip would make the hierarchy mapping even more mechanical.)

- **R2 — support_agent runbook (draft).** Failure modes **1** (SLA is "we aim to be fast" — no TTD / TTDe / TTE at all), **2** (the only rollback lever in step 2 is `support_agent.enabled = false` — the kill-switch-as-only-lever anti-pattern verbatim; the flag hierarchy is not laid out and the rollback-shape mapping is missing), **3** (the registry is implicitly a file in `prompts/` edited in place — "git handles versioning"; this is the chapter's "prompt lives in the deploy artefact" anti-pattern verbatim, and the alternative described — "hot-fix PR, CI is usually 15 minutes" — is precisely the deploy-cycle-length rollback this chapter exists against), **4** (no fail-closed defaults documented), **5** (Step 1 is "Look at the dashboards and figure out what's happening" — the chapter's "investigate the dashboard" anti-pattern verbatim; no specific query, no URL), **6** (UI-only; no CLI command), **7** (no mention of `app.prompt.id` or `app.prompt.template_hash` on spans; verification is "watch the dashboard"), **8** (no last-drilled date at all; drill cadence missing — the runbook has never been exercised). Owner is "TBD" which is the SLA-no-owner shape. **Fix:** reject; this is a template-skeleton runbook. The author needs to publish TTD / TTDe / TTE with specific numbers, build the flag hierarchy (`prompt_id` / `model_id` / `cohort` / `enabled`) and name the rollback-shape mapping, move the prompt from `prompts/support_answer.py` into an append-only content-addressed registry so rollback becomes a flag flip rather than a hot-fix PR, document fail-closed defaults, give Step-1 a specific saved-query URL and Step-2 a copy-pastable CLI, add `app.prompt.id` to every span so verification is a trace check, and schedule a rollback drill before this runbook is ever relied on.

- **R3 — inlay runbook.** Clean. Mirrors R1's shape for a different surface with appropriately tightened numbers (TTD ≤ 8 min, TTE ≤ 45 s — inlay is a non-streaming low-latency surface, so a tighter TTE target is honest). Last-drilled date within 30 days with the artefact linked; all three SLA components published; fail-closed defaults restated for both flags; flag hierarchy laid out; Step-1 specific saved-query URL; Step-2 exact flag key, LKG from `docs/lkg.md`, copy-pastable CLI with `yq` sourcing; Step-3 verification via `app.prompt.id` with concrete thresholds (within 45 s, 2 min to baseline); Step-4 channel and template message; registry invariants named; storage next to code, linked from the alert. (Polish: Step-3's "baseline within 2 min" could cite the specific metric panel's URL on the status page; one-line addition.)

- **R4 — summariser runbook.** Failure modes **1** (SLA is a single "30-minute" number with no decomposition — no TTD, no TTDe, no TTE; the chapter is explicit that each component has its own mechanism and must be tracked separately; 30-min end-to-end is also well outside the chapter's 10–20 min working target), **2** (step 2 presents two options — hot-fix PR *or* `summariser.enabled = false` — and names no `prompt_id` lever; the flag hierarchy is collapsed to "either deploy a new version or kill the feature"), **3** (the registry is "we edit the file in place and ship," which is the mutable-registry anti-pattern, and the provider "returns `latest` for the prompt ID when queried, which resolves to whatever is deployed" is the `latest`-aliased anti-pattern verbatim — chapter 04's rule: *"`latest` is an alias, not a version; feature code never resolves against `latest`."*), **4** (no fail-closed defaults documented), **5** (Step 1 is "look at the recent traces to see what's going on" — the dashboard-investigate anti-pattern verbatim; no saved query, no URL), **6** (step 2 names a UI toggle but the "alternative" is a hot-fix PR — not a CLI rollback; there is no copy-pastable command on the real rollback path), **7** (no `app.prompt.id` or `app.prompt.template_hash` reference; verification is "watch the dashboard until metrics look normal"), **8** (last-drilled 2025-12-10 is nearly a year old — the "kill switches that have not been exercised in six months" anti-pattern applies to the whole drill, not just kill switches; storage in Confluence is also the "Runbook that lives in a Google Doc" anti-pattern that chapter 05 names and chapter 04 echoes). **Fix:** reject; redesign the substrate. Move the prompt from `prompts/nightly_summariser_prompt.py` into an append-only content-addressed registry so rollback is a flag flip not a hot-fix PR; stop returning `latest` from the flag provider — have the flag return a version identifier that the feature code resolves against the registry; build the full flag hierarchy (`prompt_id` / `model_id` / `cohort` / `enabled`) and name the rollback-shape mapping; publish TTD / TTDe / TTE with specific numbers; give Step-1 a saved-query URL and Step-2 a copy-pastable CLI; add `app.prompt.id` to every span so verification is a trace check; move the runbook from Confluence into the feature's repo next to the code; schedule a drill in the next two weeks.

- **R5 — chat_panel runbook + SLA.** Failure mode **1** (the SLA publishes TTD and TTDe but *explicitly declines to publish TTE* with the stated reason that "the flag provider's cache-refresh latency is a platform-team concern and we treat it as a black box" — this is the chapter's named TTE failure mode verbatim: *"The number that hurts the most is almost always TTE — teams cut TTD (better alerts) and TTDe (better runbook) and then discover they built a rollback path that takes 15 minutes to propagate because the flag SDK cache never checked in."* Chapter 04 is explicit that TTE is an applied-engineer concern — the fix is in the SDK config, not a black-box deferred to platform, and the SLA must publish a specific number so that when TTE misses target it becomes the next quarter's investment). Everything else checks out: owner named and specific, last-drilled date within 30 days with artefact linked, fail-closed defaults for both flags, flag hierarchy laid out, Step-1 specific saved-query URL, Step-2 exact flag key + LKG from `docs/lkg.md` + copy-pastable CLI with `yq` sourcing, Step-3 verification via `app.prompt.id` on new spans, Step-4 channel and template message, registry invariants named inline, storage next to code and linked from every alert. **Fix:** publish a specific TTE number (the chapter's working target is 30–90 s) and cite the SDK's cache-refresh mechanism that supports it (LaunchDarkly SSE stream for sub-second TTE; a polling provider on 30-second intervals cannot hit the 60-s target by construction, so the SDK config is the first place to invest). Single-section fix; load-bearing effect.

- **R6 — kb_qa runbook.** Failure modes **5** (Step 1 is "At incident time, open the trace UI and look at recent spans for the `kb_qa` feature. Find the variant that's producing the bad behaviour." — no saved-query URL, no specific filter on `app.experiment.arm`, no time window; the chapter's "investigate the dashboard" anti-pattern verbatim), **6** (step 2's UI path is documented but the CLI alternative is explicitly "No CLI path documented — if the UI is down, page the platform team." — a UI-only path is the chapter's named failure for 3 AM incidents; paging a platform team adds a dependency the chapter is explicit you own around: *"The applied engineer's job in this chapter is to bring the 'how long' down to five minutes at the outside, thirty seconds if the drill has been rehearsed, without shipping code and without paging a platform team."*), **7** (step 3's verification is "Watch the metric panels on the status page. They should return to baseline within a few minutes." — the chapter's rule is that verification should be the `app.prompt.id` on new spans, which R6 does name in the registry section but does not use at verification time). Owner + last-drilled + SLA with all three components + fail-closed defaults + flag hierarchy + Step-4 channel + registry invariants + storage are all present. **Fix:** rewrite Step-1 with a specific saved-query URL (R1's shape); add a copy-pastable CLI command to Step-2 that reads the LKG from `docs/lkg.md` (the pattern R1 uses with `yq`); rewrite Step-3 to assert on `app.prompt.id` at the trace level before (or instead of) the status-page watch. Three one-line fixes; the file is otherwise structurally sound.

Clean set: **R1, R3**. (Two of six. R2 is rejected on the full anti-pattern list — no SLA, kill-switch-only, mutable registry, no fail-closed defaults, investigate-the-dashboard Step 1, UI-only, no trace-level verification, no drill cadence. R4 is rejected on the mutable-registry-with-`latest`-aliasing, kill-switch-or-hot-fix-PR hierarchy, Confluence storage, 11-month-stale drill, and dashboard-investigate Step 1. R5 is a single-section fix on the explicitly-declined TTE; everything else is solid. R6 is three single-line fixes on Step 1 / Step 2 CLI / Step 3 trace-verification — structurally sound but mechanically weak at the on-call seat.)

</details>

If your audit misses any item on the reference, the gap is the reflex to work on. The common ones:

- **Reading R5's "we treat TTE as a black box" as a reasonable platform-team split.** The chapter is explicit that TTE is an applied-engineer concern and that teams who cut TTD and TTDe without owning TTE discover they built a rollback path that takes 15 minutes to propagate. Deferring TTE to the platform team is the shape of the failure, not a reasonable split.
- **Letting R2 stand as "an early-stage draft."** The chapter's whole point is that the rollback substrate is a shipping discipline — it lives in the code and docs the feature ships with, not in a runbook written during the incident. A draft without TTE / hierarchy / registry / drill is a feature that is one bad prompt from a 38-minute outage.
- **Forgiving R4's `latest` aliasing because "git handles versioning."** The chapter names this verbatim as an anti-pattern: `latest` is an alias, not a version; feature code never resolves against `latest`. And git history is not a substitute for an append-only registry because the trace's `app.prompt.template_hash` cannot be matched to anything if the prompt was edited in place.
- **Reading R6's missing CLI as "the UI is probably fine most of the time."** The chapter is explicit that the CLI alternative exists for *when the UI is down or you are in the middle of the night*. A UI-only rollback is a rollback that fails exactly when you most need it to succeed.
- **Reading R4's 11-month-stale drill as "we'll catch up next cycle."** The chapter's rule: *"A kill switch that has not been exercised in six months is broken."* The same applies to the rollback path as a whole; an 11-month-stale drill is a rollback path that has effectively never been exercised.

**Checkpoint:** `audit.md` has six entries covering R1–R6. Each entry either names at least one failure mode with its rubric number and offers the smallest fix, or says "clean" and walks the required-fields checklist that clears it.

## Step 6 — Write the summary

Open `summary.md` and produce a two-part artefact.

**Part 1 — the file × failure-mode matrix.** One row per file, columns for the eight failure modes (1–8).

```markdown
| File | 1 no-SLA/TTE | 2 kill-only | 3 mutable-reg | 4 bad-default | 5 vague-step1 | 6 no-CLI | 7 no-trace-attr | 8 stale-drill |
|------|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| R1   |   |   |   |   |   |   |   |   |
| R2   | x | x | x | x | x | x | x | x |
| R3   |   |   |   |   |   |   |   |   |
| R4   | x | x | x | x | x | x | x | x |
| R5   | x |   |   |   |   |   |   |   |
| R6   |   |   |   |   | x | x | x |   |
```

(Your matrix should match the reference unless you spotted something extra — stricter is fine; the drill is about not being more permissive.)

**Part 2 — the honest paragraph.** One short paragraph (three to five sentences) answering: *which of the eight failure modes were you most tempted to let slide, and what argument did you have to overrule?*

Example shape, in your own words:

> "R5's explicitly-declined TTE was the easiest to let slide — the SLA doc is otherwise tight, every other field is present, and 'the flag provider's cache-refresh is a black box' sounds like a reasonable platform-team split. What I had to remind myself is that chapter 04 names TTE specifically as the number that hurts the most, because teams reliably invest in TTD and TTDe and then discover in the first real incident that the rollback path takes 15 minutes to propagate. Deferring TTE to the platform team is not a split; it's the shape of the chapter's named failure. The fix is a single-section add — publish a TTE number and name the SDK config that supports it — but the lesson is that 'explicitly out of scope' is often a disguised 'we never measured this.'"

That paragraph is the reflex the drill cements.

## Checkpoint (lab-level)

You are done when all of the following hold:

1. `audit.md` has six entries covering R1–R6. Each entry either names at least one failure mode with its rubric number and offers the smallest fix, or says "clean" and walks the required-fields checklist that clears it.
2. The clean file(s) you picked are a subset of the reference set (R1, R3).
3. `summary.md` has the file × failure-mode matrix and the honest paragraph.
4. You did not read the reference section before writing your audit.

If all four hold, you have the reflex chapter 04 asks for: *reading a rollback runbook the way the on-call at 3 AM will — not as "here's what the author meant," but as "here is the runbook, here is the command I need to run in the next sixty seconds, and here is the step that will send me down a stale link or into a UI that is also down."*

## Common failure modes to watch in your own run

- **Treating "SLA under 15 minutes" as a published SLA.** The chapter wants TTD / TTDe / TTE decomposed and each tracked per-incident. An aggregate single number hides which component is actually blocking the recovery.
- **Reading a registry that supports edit-in-place as "versioning by git history."** Chapter 04 is explicit: the registry entry is the evidentiary chain for the trace's `app.prompt.template_hash`, and a mutable registry breaks that chain. `latest` is an alias, not a version, and feature code never resolves against it.
- **Forgiving a UI-only rollback path.** The CLI exists for 3-AM incidents and UI outages. A runbook that says "if the UI is down, page the platform team" is a runbook that adds a dependency precisely when the on-call cannot afford one.
- **Letting Step-1 "look at the dashboard" stand.** The chapter's rule: the first step is a specific link to a specific saved query. "Investigate the SLO dashboard" is prose that produces longer incidents.
- **Accepting a last-drilled date more than 30 days old.** A drill cadence that slips is a rollback path that is silently decaying: renamed flags, stale LKG values, broken dashboard URLs. The drill is when you find them, not the incident.
- **Treating "verify by watching the dashboard" as acceptable Step-3 verification.** The chapter's proof-of-rollback is the `app.prompt.id` on new spans. Dashboards lag by seconds to minutes depending on aggregation; the trace is the real-time source.
