# lab-03: On-Call Runbook Audit Drill

**Estimated effort:** 45–60 minutes
**Covers:** [chapter 05 — Per-Feature Status Page and On-Call Runbook](../05-per-feature-status-page-and-on-call-runbook.md), §"The per-feature status page," §"The green / yellow / red rule," §"The on-call runbook," §"Two properties that separate real runbooks from decorative ones," §"The runbook and the playbooks," §"Interfaces to the platform / SRE team," and §"Anti-patterns"; plus the five-part playbook template from [chapter 04 — Incident Playbooks for the Six Recurring LLM Failure Modes](../04-incident-playbooks-for-six-llm-failure-modes.md), §"The recurring shape," and §"Two things every playbook shares in practice."

## Objective

Build the reflex of reading a one-page `runbooks/oncall.md` + status-page template pair and deciding, in under five minutes per file, whether a 3 a.m. page will route to mitigation inside the chapter-05 target windows — or whether the receiving engineer will spend fifteen minutes finding the right section, discover the kill switch has not been exercised in a year, and reinvent the response under pressure. You will audit a pre-written pack of six candidate runbook / status-page pairs, label each against the chapter-05 failure modes, and write the smallest fix per file. The deliverable is a short memo, not a rewritten runbook — the drill is the audit, not the rebuild.

This is the pre-implementation drill underneath [exercise-05](../exercises/exercise-05-on-call-runbook-for-an-llm-feature.md). The exercise asks you to ship the runbook and status page and prove them with a cold-read drill; this lab isolates the reflex you need before you can review a peer's runbook PR with confidence — reading a `runbooks/oncall.md` and spotting the lines that will leave the 3 a.m. on-call lost, the status page stuck on green during an outage, or the platform team's substrate re-invented from scratch.

## Prerequisites

- You have read [chapter 05](../05-per-feature-status-page-and-on-call-runbook.md) in full, especially §"The per-feature status page," §"The green / yellow / red rule," §"The on-call runbook," §"Two properties that separate real runbooks from decorative ones," §"Interfaces to the platform / SRE team," and §"Anti-patterns."
- Familiarity with [chapter 04](../04-incident-playbooks-for-six-llm-failure-modes.md)'s six-playbook template (detection → triage → mitigation → root cause → prevention) and the four properties every playbook shares: alerts fire from the chapter-01 span vocabulary, mitigations roll back a versioned artefact, preventions extend the eval-gated CI, and single wrong answers are not incidents.
- You do **not** need a live alerting substrate, a staging environment, or a teammate for this lab — the deliverable is a Markdown memo. ~45–60 minutes of reading and writing.

## Expected outputs

- A directory `~/mod-110-lab-03/` with:
  - `audit.md` — one entry per candidate file, labelling the failure mode(s) by number and offering the smallest fix per file.
  - `summary.md` — a short closing table (file × failure modes) and a one-paragraph note on *which failure mode you found yourself most tempted to let slide*.

## Step 1 — Create the workspace

```bash
mkdir -p ~/mod-110-lab-03
cd ~/mod-110-lab-03
```

**Checkpoint:** `~/mod-110-lab-03` exists and is your working directory.

## Step 2 — Fix the rubric

Before you read any files, write the rubric in a scratch file. The disciplines the audit is scoring against:

**Required fields a sound runbook + status-page pair includes** (chapter 05):

- A **60-second summary** at the top of the runbook — one paragraph naming what the feature does, what the user sees, what upstreams it depends on. Written for someone who has never touched the code. Chapter 05: *"the runbook is written for the least-familiar engineer who could ever be on-call for this feature."*
- A **contacts block** — owner team, rotation link, escalation ladder (team lead → VP eng), repo URL, status-page URL, dashboards URL.
- An **alerts-to-playbooks table** — every alert row names a threshold / window and a specific playbook by name; every row is linked (alert config + playbook section). Chapter 05: *"Every alert in the table links to a playbook, and every playbook has a first step that is one command."*
- The **six specialised playbook sections** — each the chapter-04 playbook template (detection → triage → mitigation → root cause → prevention) specialised to this feature's provider, fallback, prompt-versioning tool, guardrail names — not copy-paste of the generic chapter. Chapter 05: *"playbooks change slowly; runbooks change with the feature."*
- A **kill-switches section** with the one-command firing path, the user-visible effect, and the **date each switch was last exercised in staging**. Chapter 05: *"A kill switch that has not been exercised in six months is broken. The date-of-last-exercise field forces the discipline."*
- A **frequently-useful-queries section** — saved trace-UI queries, cost dashboard link, feedback triage queue link, judge-agreement dashboard link. Each is a *link*, not a query string.
- A **common false alarms section** — known-good behaviours the alerts sometimes fire on incorrectly.
- A **status-page template** (companion artefact) whose colour derives from observable metrics (SLO burn-rate + incident-tool state + known-degraded posture), with a banner region for human narration on yellow / red and a recent-incidents table. Chapter 05: *"The three-state model has to be *observable* — a metric flips it, not a human."*
- A **platform-interfaces** paragraph (or linked doc) naming the six interfaces to `ai-infra-mlops`: alerting engine, paging tool, status-page hosting, incident-management tool, metrics/traces backend, and what the applied engineer does NOT own.

**The eight runbook / status-page failure modes to score each file against** (numbered 1–8 so you can label the audit rows):

1. **Runbook assumes the reader wrote the feature.** No 60-second summary, or a summary that uses local jargon without definition ("the KB retrieval subsystem powers the primary"); triage steps referencing internal terminology with no link. Chapter 05's anti-pattern verbatim: *"Runbook that assumes the reader wrote the feature. The on-call did not. Write for the least-familiar engineer."*
2. **Alerts-to-playbooks table orphaned or vague.** Rows that say "investigate the dashboard" or "page the on-call for the agent-team" without linking a specific playbook; alerts listed with no playbook mapping at all. Chapter 05: *"No orphan alerts. If an alert has no playbook, either write one or delete the alert."* And: *"Not 'investigate the SLO dashboard' — a specific link to a specific saved query."*
3. **Playbook mitigations are paragraphs, not one-command rollbacks.** Each playbook reads "consider rolling back the prompt" or "the on-call should think about whether to fail over to the fallback provider"; no one-command / one-link first step. Chapter 05's anti-pattern verbatim: *"the runbook that requires them to reason is a runbook that produces longer incidents."* Chapter 04's shape: every one of the six playbooks has a "roll back the versioned artefact" mitigation; absence of a one-command mitigation is also often a sign that the versioning substrate is missing (and the runbook should name that as a finding, not hide it).
4. **Kill switches with no last-exercised date, or dates older than 90 days.** The kill-switches section lists commands but no dates, or the dates are stale. Chapter 05: *"A kill switch that has not been exercised in six months is broken."* Anti-pattern verbatim: *"Kill switches that have never been triggered. They do not work. The date-of-last-exercise is the discipline."*
5. **Runbook lists all six chapter-04 playbooks verbatim** (generic, not specialised). The six playbook sections are copy-paste from the generic chapter 04 with no specialisation to this feature's provider, fallback, prompt-versioning tool, guardrail name, retrieval index, or pricing table. Chapter 05's anti-pattern verbatim: *"Runbook that lists all six generic chapter-04 playbooks verbatim. They belong in the shared knowledge base. The runbook links to them and adds the feature-specific specialisation."*
6. **Status page requires a human to flip the colour.** The companion status-page template is populated by hand or by a Slack bot the on-call has to run; green is "always unless someone flips it"; or the colour rules are not named at all. Chapter 05's anti-pattern verbatim: *"Status page that requires a human to flip the colour. Decays to permanently green. Colour must be derived from an observable metric."* Also fails if the page tries to be a dashboard (embeds metric charts, SLO panels, debugging surfaces) — chapter 05: *"A status page that tries to be all of those things is a status page nobody reads."*
7. **Runbook / status page lives outside the repo.** Google Doc, Notion, Confluence, team wiki, shared drive. Not versioned alongside the code; not linkable from an alert; drifts silently as the feature evolves. Chapter 05's anti-patterns: *"Runbook that lives in a Google Doc. Not searchable, not versioned, not linkable from the alert. Put it in the repo next to the code."* And: *"Status page and runbook in the same document. Different audiences, different content, different update cadence. Split them."*
8. **Platform interfaces missing or re-invented.** No reference to the six interfaces (alerting engine, paging tool, status-page hosting, incident-management tool, metrics/traces backend, "what I do NOT own"); or the runbook describes custom LLM-only alerting / paging / status-page infrastructure that duplicates what the platform team already runs. Chapter 05's anti-pattern verbatim: *"Reinventing the alerting substrate for LLM alerts. LLM alerts should ring the same pager as every other alert, through the same tool. The platform team's substrate is the substrate."* Also flagged: incidents declared "in Slack only, not in the incident tool" (chapter 05 anti-pattern).

A file is clean only when every required field is present *and* none of the eight failure modes applies. "Clean" is a signal of confidence, not laziness — a file that is sound should be called sound.

## Step 3 — Read the six candidate sketches

Paste the following into `candidates.md` in your workspace so you can annotate alongside it. Each sketch is drawn from the shapes real teams ship on their first runbook PR. Two of the six are soundly-written (control cases); four hide one or more of the failure modes. Do not assume every file has a bug.

Assume PR-gate context: these sketches land in `runbooks/oncall.md` (+ companion status-page template) for a feature review.

```markdown
# R1 — runbooks/oncall.md — support_agent_v3 — 2026-11-05
Lives at: `repo:support-agent/runbooks/oncall.md`. Linked from every alert.
Status page template: `repo:support-agent/status/support-agent-status.md.tmpl`.

Owner team: Applied AI (`@ai-apps`). Rotation: pagerduty://ai-apps-primary.
Escalation: @sarah-lead → @vp-eng-ai. Repo: github.com/org/support-agent.
Status page: status.internal/support-agent. Dashboards: grafana.internal/d/support-agent.

## 60-second summary
support_agent_v3 is the customer-facing support chat agent on the help portal.
Users ask product questions; it retrieves from the support-articles-v3 corpus,
answers via Anthropic Claude 3.5 Sonnet (dated pin `claude-3-5-sonnet-2024-10-22`),
and calls a `search_kb` tool for deeper queries. Fallback: OpenAI
`gpt-4o-2024-08-06` via the mod-108 router.

## Alerts you might have been paged for

| Alert | Threshold | Playbook |
|-------|-----------|----------|
| [support_agent_v3.slo.burn_rate.fast](alerting://...) | 14.4× / 1h | [A — Slow SLO](#playbook-a) |
| [support_agent_v3.slo.burn_rate.slow](alerting://...) | 6× / 6h | [A — Slow SLO](#playbook-a) |
| [support_agent_v3.thumbs_down.rate.spike](alerting://...) | > 3× baseline for 15 min | [B — Bad prompt push / silent regression](#playbook-b) |
| [support_agent_v3.provider.error_rate.high](alerting://...) | > 2% for 5 min | [C — Provider outage](#playbook-c) |
| [support_agent_v3.judge.calibration.drift](alerting://...) | agreement < 0.80 for 24h | [D — Judge drift](#playbook-d) |
| [support_agent_v3.guardrail.block_rate.spike](alerting://...) | > 3× baseline for 15 min | [E — Guardrail FP spike](#playbook-e) |
| [support_agent_v3.trace_budget.burn_rate.fast](alerting://...) | > 30% of monthly in 24h | [F — Trace budget](#playbook-f) |

## Playbook B — Bad prompt push / silent regression
### Detection
Thumbs-down rate segmented by `app.prompt.template_hash` jumped from 3%
to 12% under the same traffic on hash `sha256:7f3a…`.

### Triage
1. [Open the thumbs-down segmented chart (grafana link)](...)
2. Confirm correlation with the last prompt deploy: `./tools/prompts diff`
3. Sample five thumbs-down traces (saved-query link)

### Mitigation
`./tools/prompts rollback --pin=sha256:<last-known-good>`
Time-to-mitigate: under 5 minutes if the hash is known.
If the correlation is with a model deploy instead, see Playbook A's
"model pin rollback" step.

### Root cause
Diff the two prompt hashes; reproduce on the eval set via
`./ci/eval --prompt-hash=<new>`.

### Prevention
Eval-gated CI on every prompt change (we have it for code; the prompt-only
CI gate landed 2026-10-15). Canary rollout per mod-111.

## Playbook C — Provider outage
### Detection
Error rate on `gen_ai.system=anthropic` elevated across all features on
Anthropic. Slack alerts from Anthropic status page cross-posted here.
### Triage
1. Confirm scope (all-features Anthropic vs us-only).
2. Check router health: `./tools/router status`.
3. Confirm fallback (`gpt-4o-2024-08-06`) is healthy.
### Mitigation
`./tools/router failover --primary=openai --duration=30m`
(automatic failover usually fires; this is the manual override.)
### Root cause
Anthropic postmortem when it lands.
### Prevention
Router failover exercised in last game day (2026-10-20); kill switch
exercised 2026-10-30.

## (Playbooks A, D, E, F — similar five-part shape, specialised to feature.
Each has the one-command first step; omitted here for brevity.)

## Kill switches
| Switch | Command | User-visible effect | Last exercised |
|--------|---------|---------------------|----------------|
| Full feature-off | `./tools/feature off support_agent_v3` | Users see "support chat is currently unavailable, please file a ticket." | 2026-10-30 |
| Fallback-only | `./tools/router pin --provider=openai` | Primary Anthropic bypassed; latency +15%. | 2026-10-20 |
| Retrieval-off | `./tools/feature set retrieval=off` | No retrieval context; quality drop on product-specific questions. | 2026-09-28 |

## Frequently useful queries
- [Recent errors on this feature](trace://...)
- [Traces with app.feedback.signal=thumbs_down in the last 4 hours](trace://...)
- [Per-prompt-hash thumbs-down rate](grafana://...)
- [Cost dashboard](...), [Feedback triage queue](...),
  [Judge-agreement dashboard](...)

## Common false alarms
- `provider.error_rate.high` can fire on a benign Anthropic maintenance
  window if the maintenance window overlaps our 5-minute measurement
  window. Check the maintenance calendar before declaring an incident.

## Platform interfaces (see runbooks/platform-interfaces.md)
- Alerting engine: Prometheus + Alertmanager (owned by `@ai-infra-mlops`).
- Paging tool: PagerDuty.
- Status-page hosting: Instatus (internal instance).
- Incident-management: Rootly. Declare incidents via Rootly at Sev-2 or higher.
- Metrics/traces backend: Grafana Tempo.
- We do NOT own: vendor selection, backend storage tier, org-wide
  incident process authoring, PagerDuty subscription.

## Status page (companion)
Template: `support-agent-status.md.tmpl`. Colour derives from:
- Green: `slo:support_agent_v3:burn_rate_1h < 1`, no active Rootly
  incident, no kill switch tripped.
- Yellow: burn rate 1×–14.4×, or kill switch tripped on a sub-surface,
  or running on fallback provider.
- Red: Rootly incident at Sev-2+ declared, or `burn_rate_1h > 14.4`.

A scheduled GitHub Action refreshes the colour every 60 seconds.
Banner text: on-call narrates on yellow / red (separate from the colour).
```

```markdown
# R2 — runbooks/oncall.md — chat_feature — 2026-11-05

Owner: our team. Rotation: Slack channel #chat-feature-oncall.

## When something goes wrong
If a user reports a problem, check the dashboard. If the dashboard looks
bad, consider rolling back the last deploy. If that doesn't help,
escalate to the team lead.

## Playbooks
See the chapter-04 playbooks in the course reader. The six playbooks
there apply to this feature.

## Kill switches
- Feature-off (ask the platform team to toggle).
- Fallback provider (we're not sure the router is wired, check with
  @alice).

## Status page
Toggle at status.internal/chat-feature — flip to yellow or red when
something is up. Flip back to green when resolved.
```

```markdown
# R3 — runbooks/oncall.md — inlay_v2 — 2026-11-05
Lives at: `repo:inlay/runbooks/oncall.md`.
Status page template: `repo:inlay/status/inlay-status.md.tmpl`.

Owner team: IDE Platform (`@ide-platform`). Rotation:
pagerduty://ide-platform-primary. Escalation: @morgan-lead → @vp-eng-ide.
Repo: github.com/org/inlay. Status page: status.internal/inlay.
Dashboards: honeycomb.internal/boards/inlay.

## 60-second summary
inlay_v2 is the inline code-completion feature in the IDE. Non-streaming
single-shot call to OpenAI `gpt-4o-mini-2024-07-18`. No retrieval, no
tools, no classifier guardrail (policy enforcement is upstream). Users
see a completion appear at the caret within ~500 ms; abandonment is high
beyond that. Fallback: Anthropic `claude-3-5-haiku-2024-10-22`.

## Alerts you might have been paged for

| Alert | Threshold | Playbook |
|-------|-----------|----------|
| [inlay_v2.slo.burn_rate.fast](alerting://...) | 14.4× / 1h | [A — Slow SLO](#playbook-a) |
| [inlay_v2.slo.burn_rate.slow](alerting://...) | 6× / 6h | [A — Slow SLO](#playbook-a) |
| [inlay_v2.dismissed_quickly.rate.spike](alerting://...) | > 3× baseline for 15 min | [B — Bad prompt push / silent regression](#playbook-b) |
| [inlay_v2.provider.error_rate.high](alerting://...) | > 2% for 5 min | [C — Provider outage](#playbook-c) |
| [inlay_v2.trace_budget.burn_rate.fast](alerting://...) | > 30% of monthly in 24h | [F — Trace budget](#playbook-f) |

(Playbooks D and E are intentionally omitted — no LLM-as-judge is in the
loop on this surface, and no classifier guardrail is run locally. The
upstream completion-moderation layer has its own runbook linked here.)

## Playbook A — Slow SLO (burn rate)
### Detection
`inlay_v2.slo.burn_rate.fast` fires when `burn_rate_1h > 14.4`
(99% latency SLO; see latency spec).
### Triage
1. [Open latency board — TTFT / TPOT / total, segmented by
   `gen_ai.response.model` and `app.prompt.template_hash`](honeycomb://...)
2. Check `app.retry.attempt_number` distribution for retry storms.
3. Confirm single-provider scope (is the fallback healthy?).
### Mitigation
If the cause is prompt-driven: `./tools/prompts rollback --pin=<last-known-good>`
(one command). If the cause is provider-side: `./tools/router pin
--provider=anthropic --duration=30m`. If the cause is unclear:
`./tools/feature off inlay_v2` (kill switch; users see completions
disabled — IDE degrades gracefully).
### Root cause / prevention
See chapter-04 Playbook 1 and 5 for the generic shape; this feature's
specialisation is that non-streaming total latency is the only budgeted
number — a doubling of TTFT with flat total latency does not fire.

## Playbooks B, C, F — specialised to this feature.
(…similar five-part shape, each with one-command first step and
feature-specific provider / prompt-versioning / fallback references…)

## Kill switches
| Switch | Command | User-visible effect | Last exercised |
|--------|---------|---------------------|----------------|
| Full feature-off | `./tools/feature off inlay_v2` | IDE completions disabled; keybindings fall back to standard autocomplete. | 2026-10-18 |
| Fallback-only | `./tools/router pin --provider=anthropic` | Primary OpenAI bypassed; latency delta ~ +10%. | 2026-09-30 |

## Frequently useful queries
- [Recent errors on this feature](trace://...)
- [Traces with `app.feedback.signal=dismissed_quickly` in the last 4 hours](trace://...)
- [Per-provider latency distribution](honeycomb://...)
- [Cost dashboard](...), [Trace-budget burn](...)

## Common false alarms
- `provider.error_rate.high` can fire on brief OpenAI 429 bursts
  during US-west peak hours; cross-check `gen_ai.response.model` and
  retry-attempt distribution before declaring an incident.
- `dismissed_quickly.rate.spike` sometimes fires when a specific IDE
  release ships a competing feature (e.g. pattern-matched autocomplete
  that short-circuits the LLM call); check the IDE release channel
  before concluding the model is bad.

## Platform interfaces
Alerting engine: Prometheus (`@ai-infra-mlops`).
Paging tool: PagerDuty.
Status-page hosting: Statuspage.io (external — IDE has customers).
Incident-management: incident.io. Declare at Sev-2+.
Metrics/traces backend: Honeycomb.
We do NOT own: vendor selection, backend storage tier, org-wide incident
process, PagerDuty subscription.

## Status page (companion)
Template: `inlay-status.md.tmpl`. Colour derives from:
- Green: `slo:inlay_v2:burn_rate_1h < 1`, no active incident.io
  incident, no kill switch tripped.
- Yellow: burn rate 1×–14.4×, or kill switch tripped, or running on
  fallback.
- Red: incident.io incident Sev-2+, or `burn_rate_1h > 14.4`.

Scheduled job (GitHub Action on a 60-second cron) refreshes colour
and recent-incidents table.
```

```markdown
# R4 — runbooks/oncall.md — summariser — 2026-11-05
Lives at: `repo:summariser/runbooks/oncall.md`.

Owner: Data Platform. Rotation: pagerduty://data-primary.

## 60-second summary
The summariser produces digests from the KB. See README.md for details
on the architecture, dependencies, and data model.

## Alerts you might have been paged for

| Alert | Threshold | Playbook |
|-------|-----------|----------|
| summariser.slo.burn_rate.fast | 14.4× / 1h | Check the dashboard. |
| summariser.error_rate.high | > 5% | Page the data platform lead. |
| summariser.cost.spike | monthly > budget | Investigate. |

## Playbooks (see chapter 04 of the module)
Playbook 1 — Bad prompt push: *A prompt-template change reached production
and made responses worse. Could be a helpful-sounding edit that lost a
critical instruction, a token cap tightened too aggressively, or a "just
clarify the tone" change that broke a structured-output constraint. The
model is nominally fine; the harness around it changed.*

(Playbook 2 verbatim from the module reader.)
(Playbook 3 verbatim from the module reader.)
(Playbook 4 verbatim from the module reader.)
(Playbook 5 verbatim from the module reader.)
(Playbook 6 verbatim from the module reader.)

## Kill switches
- Full feature-off: ask platform.
- Fallback provider: TBD.

## Status page
status.internal/summariser — the on-call flips to yellow or red by
clicking the colour pill.

## Platform interfaces
We use the platform's alerting and paging.
```

```markdown
# R5 — runbooks/oncall.md — voice_rt — 2026-11-05
Lives at: Confluence / Spaces / voice-team / On-call runbooks / voice_rt.

Owner: Voice (`@voice`). Rotation: Opsgenie (link in Confluence page).
Escalation: see Confluence page.

## Summary
voice_rt is the realtime duplex voice conversation feature. Primary
provider: OpenAI realtime. Fallback: a composed STT→LLM→TTS pipeline
(documented in Confluence).

## Alerts

The following alerts page the rotation. See each alert's page in
Confluence for the playbook.

| Alert | Threshold | Confluence link |
|-------|-----------|------------------|
| voice_rt.slo.burn_rate.fast | 14.4× / 1h | [page](confluence://...) |
| voice_rt.audio_frame_rate.drop | < 18 fps p95 for 5 min | [page](confluence://...) |
| voice_rt.provider.error_rate.high | > 2% for 5 min | [page](confluence://...) |
| voice_rt.guardrail.block_rate.spike | > 3× baseline for 15 min | [page](confluence://...) |

## Kill switches
- Feature-off: `./tools/feature off voice_rt`. Last exercised 2026-10-25.
- Fallback-only: `./tools/router pin --provider=composed-pipeline`. Last
  exercised 2026-04-15. *Flagged — overdue for a staging exercise.*

## Status page
status.internal/voice-rt — GitHub Action refreshes the colour from
the SLO burn-rate every 60 seconds; on-call narrates the banner.
Colour rules mirror the chapter-05 template.

## Platform interfaces
Alerting engine: Datadog Monitors (`@ai-infra-mlops`).
Paging tool: Opsgenie.
Status-page hosting: Instatus (internal).
Incident-management: Rootly. Declare at Sev-2+.
Metrics/traces backend: Datadog APM.
We do NOT own: vendor selection, backend storage tier, org-wide incident
process, Opsgenie subscription.
```

```markdown
# R6 — runbooks/oncall.md — code_agent_v1 — 2026-11-05
Lives at: `repo:code-agent/runbooks/oncall.md`.
Status page: a Grafana dashboard with every metric, SLO panel, trace
UI embed, and debugging panel we have.

Owner: Code Agent (`@code-agent`). Rotation: pagerduty://code-agent.
Escalation: @kai-lead → @vp-eng-ai.

## 60-second summary
code_agent_v1 is the multi-turn agentic coding assistant. Up to three
tool calls per turn (file-read, grep, write). Primary provider: Anthropic.
Fallback: OpenAI via the mod-108 router.

## Alerts

| Alert | Threshold | Playbook |
|-------|-----------|----------|
| code_agent_v1.slo.burn_rate.fast | 14.4× / 1h | [A — Slow SLO](#playbook-a) |
| code_agent_v1.thumbs_down.rate.spike | > 3× baseline for 15 min | [B — Bad prompt / regression](#playbook-b) |
| code_agent_v1.provider.error_rate.high | > 2% for 5 min | [C — Provider outage](#playbook-c) |
| code_agent_v1.guardrail.block_rate.spike | > 3× baseline for 15 min | [E — Guardrail FP](#playbook-e) |

## Playbook A — Slow SLO (burn rate)
### Detection
`code_agent_v1.slo.burn_rate.fast` fires when `burn_rate_1h > 14.4`.
### Triage
1. [Latency board, segmented by `gen_ai.response.model`,
   `app.prompt.template_hash`, and `app.tool.name`](...)
2. Check `app.retry.attempt_number` distribution.
3. Check tool-call round-trip distribution (saved query).
### Mitigation
If prompt-driven: `./tools/prompts rollback --pin=<last-known-good>`.
If provider-driven: `./tools/router pin --provider=openai`.
If tool-driven: `./tools/tools disable <tool-name>` (kill switch for
individual tools).
### Root cause / prevention
See chapter-04 playbooks; code_agent_v1 specialisation is that
`app.tool.round_trip_ms` is often the dominant latency driver — three
tool calls at 400 ms each is 1200 ms the user is waiting on.

## Playbooks B, C, E — specialised similarly.

## Kill switches
| Switch | Command | User-visible effect | Last exercised |
|--------|---------|---------------------|----------------|
| Full feature-off | `./tools/feature off code_agent_v1` | IDE falls back to standard coding; LLM agent disabled. | 2026-02-15 |
| Fallback-only | `./tools/router pin --provider=openai` | Primary Anthropic bypassed. | 2026-04-01 |
| Individual tool disable | `./tools/tools disable <name>` | The named tool returns a stub; agent degrades gracefully. | 2026-03-10 |

## Frequently useful queries
- [Recent errors](trace://...), [Tool-call round-trip distribution](trace://...)
- [Cost dashboard](...), [Trace-budget burn](...)
- [Feedback triage queue](...)

## Common false alarms
- Tool-call round-trip spikes can correlate with a cold-filesystem
  state on the agent's workspace; usually self-resolves within 90 s.

## Platform interfaces
Alerting engine: Prometheus.
Paging tool: PagerDuty.
Status-page hosting: a Grafana dashboard (see above) — we re-use the
Grafana substrate the platform team provides but the dashboard is custom
for this feature.
Incident-management: Rootly. Declare at Sev-2+.
Metrics/traces backend: Grafana Tempo.
We do NOT own: vendor selection, storage tier, org-wide incident
process, PagerDuty subscription.
```

**Checkpoint:** `candidates.md` contains the six sketches above, each labelled `R1`..`R6`.

## Step 3b — Pick the clean ones first

Before auditing for failures, identify the files that *do not* violate any failure mode and whose required fields are all present. This is deliberate: if you cannot pick the clean ones, your rubric is giving false positives, and that is the most expensive kind of review comment.

Jot your guess in `audit.md` as a one-line answer ("Clean: Rn, Rn.") before you write any per-file entries.

## Step 4 — Write the audit

Open `audit.md`. For each of the six files, write an entry in this shape:

```markdown
### R1 — runbook (support_agent_v3)

**Failure modes:** none.

**Required fields:** Lives in repo + linked from alerts ✓; 60-second
summary names what the feature does + upstream deps ✓; contacts block
with rotation + escalation ✓; alerts-to-playbooks table with every row
linked ✓; six specialised playbooks with one-command mitigations (B / C
shown; A, D, E, F noted as same shape) ✓; kill-switches with
last-exercised dates all within 90 days ✓; frequently-useful-queries
as links ✓; common false alarms section ✓; status-page template with
derived colour on a 60-second cron ✓; platform-interfaces paragraph
names all six interfaces + "do NOT own" line ✓.

**Diagnosis:** clean. The one-command mitigation discipline is enforced
in every playbook (rollback, router-pin, kill-switch); kill-switch dates
are fresh (October 2026); the status-page colour rules are derived from
observable metrics (SLO burn-rate + Rootly state + kill-switch state)
and refreshed by a scheduled job rather than a human toggle.
```

Three rules for your entries:

- **Name each failure mode by number** (1–8 from the rubric above). Reviewers scan for mode numbers before they scan for prose.
- **Walk the required-fields checklist in one line.** If your diagnosis is more than six or seven sentences, you are writing a redesign memo, not an audit.
- **The smallest fix is a sentence**, not a rewritten runbook. If your fix is longer than the file, you are rebuilding, not auditing.

For the clean files, say so explicitly — do not leave the entry blank. If one of the positive invariants is thin (e.g. Playbooks D and E are intentionally omitted because the surface has no judge and no local classifier), note it as a surface-specific *polish* rather than a failure.

Write entries for R1 through R6 before you compare with the reference.

## Step 5 — Check your audit against the reference

After your audit is written, compare against the reference. Do **not** read this before step 4 — the drill fails if you reverse-engineer the answers.

Click through the collapsible when ready:

<details>
<summary>Reference audit</summary>

- **R1 — support_agent_v3.** Clean. Lives in the feature repo, linked from alerts; 60-second summary names provider + dated model pin + retrieval corpus + tool + fallback (every piece the chapter-04 playbooks need to specialise against); alerts-to-playbooks table has a specific playbook linked per row with threshold and window; Playbooks B and C shown in full with the five-part shape and a one-command mitigation each (`./tools/prompts rollback`, `./tools/router failover`); kill-switch table has every last-exercised date within 90 days; frequently-useful-queries are links, not query strings; common false alarms section exists; status-page template colour is derived from `slo:...:burn_rate_1h` + Rootly state + kill-switch state and refreshed by a 60-second GitHub Action; platform-interfaces block names all six (alerting, paging, status, incident-management, metrics backend, and "do NOT own") with the specific tool per row.

- **R2 — chat_feature.** Failure modes **1** (no 60-second summary; "our team" / Slack-channel rotation is not an escalation ladder — "the on-call did not write the feature" is explicitly violated), **2** (no alerts-to-playbooks table — the "When something goes wrong" paragraph tells the on-call to "check the dashboard" and "consider rolling back the last deploy" which is both the orphan-alerts and "investigate the dashboard" anti-patterns verbatim), **3** (no one-command mitigations anywhere; "consider" and "if that doesn't help" are the prose shape the chapter rejects), **4** (kill-switches have no last-exercised dates; "ask the platform team to toggle" and "not sure the router is wired" are the shape that produces a broken kill switch in production), **5** (playbooks delegated verbatim to "the chapter-04 playbooks in the course reader" with zero specialisation — the chapter's anti-pattern verbatim), **6** (status page "toggle ... flip to yellow or red when something is up" is the human-toggle shape that decays to permanently green), plus **7** adjacent concerns (Slack channel as rotation, not a paging tool) and no platform-interfaces section at all. **Fix:** reject the PR as a template-skeleton submission. The author needs to: write a 60-second summary for a least-familiar-engineer audience; populate the alerts-to-playbooks table with specific linked alerts + playbook names; write the six specialised playbook sections for this feature's provider / fallback / prompt-versioning tool / guardrail name; land last-exercised dates on each kill switch (and schedule the next exercise); wire the status-page colour to a derived metric with a cron job; and either name the actual rotation tool or get on the platform team's paging substrate.

- **R3 — inlay_v2.** Clean. Non-streaming surface with no retrieval, no tools, no classifier — the runbook is *honest* about that and intentionally omits Playbooks D (judge drift — no judge on the surface) and E (guardrail FP — no local classifier), pointing at the upstream moderation runbook. That is a surface-correct choice, not a gap: chapter 05's rule is that the runbook specialises to the feature, and the specialisation here is "fewer playbooks because fewer failure surfaces." Everything else is in place: alerts table, one-command mitigations in Playbook A (`./tools/prompts rollback`, `./tools/router pin`, `./tools/feature off`), kill-switch dates within 90 days, common false alarms section includes feature-specific colour (IDE-release-shipping-competing-features is the kind of context that only lives in the feature's repo), platform-interfaces lists all six with the IDE-specific choices (Statuspage.io for external customers vs internal Instatus elsewhere), status-page colour derives from SLO burn-rate + incident.io state + kill-switch state with a scheduled refresher.

- **R4 — summariser.** Failure modes **1** ("see README.md for details on the architecture, dependencies, and data model" is the opposite of a 60-second summary — the on-call needs the summary *right here* and the chapter is explicit that the runbook is written for the least-familiar engineer who cannot afford a README excursion), **2** (alert rows with mitigation text of "check the dashboard" / "page the data platform lead" / "investigate" — chapter 05's anti-pattern verbatim: *"Not 'investigate the SLO dashboard' — a specific link to a specific saved query"*), **3** (no one-command mitigations anywhere; every playbook is "see chapter 04"), **4** (kill switches have no dates; "Fallback provider: TBD" is literally the finding the audit is supposed to surface), **5** (all six playbooks are copy-pasted verbatim from the generic chapter 04 — the chapter's anti-pattern verbatim), **6** (status page is on-call-clicks-the-colour-pill — the human-toggle shape that always decays to permanently green). **Fix:** reject; write a real 60-second summary; replace "check the dashboard" with specific saved-query links in every alert row; specialise each playbook to the summariser's actual provider / fallback / prompt-versioning tool / retrieval index; backfill last-exercised dates on the kill switches (and schedule the exercise for any that are TBD); wire the status-page colour to derived metrics.

- **R5 — voice_rt.** Failure modes **7** (runbook lives in Confluence, not in the repo — chapter 05's named anti-pattern verbatim: *"Runbook that lives in a Google Doc. Not searchable, not versioned, not linkable from the alert. Put it in the repo next to the code"*; Confluence is Google Docs' corporate cousin, not an exception — the runbook cannot be linked from an alert by a stable URL that survives page-tree refactors), **4** (one kill switch — `fallback-only` — was last exercised 2026-04-15, which is **~7 months old** and well past the 90-day threshold; the runbook itself flags this as "overdue for a staging exercise" which is *noticing* the finding without *acting* on it — the correct state for a rotation runbook is "scheduled for the next game day on <date>", not "flagged in the margin"). The rest is in place: alerts-to-playbooks table with specific thresholds, the status-page colour derivation + GitHub Action refresher, platform-interfaces section with all six. **Fix:** move the runbook into the feature repo at `repo:voice-rt/runbooks/oncall.md` and link from every alert; schedule the overdue `fallback-only` kill-switch exercise within the next sprint (the chapter is explicit: a stale kill switch is a broken kill switch, which means the chapter-04 Playbook 2 mitigation is currently unverified). Two one-line fixes, each load-bearing.

- **R6 — code_agent_v1.** Failure modes **4** (two of the three kill switches were last exercised 2026-02-15 and 2026-04-01 — **~9 and ~7 months ago** respectively — both well past the chapter's 90-day threshold; the runbook does not flag them as overdue, which is worse than R5's "we noticed but didn't act" because it shows no awareness of the discipline at all), **6** (status page is "a Grafana dashboard with every metric, SLO panel, trace UI embed, and debugging panel we have" — chapter 05 is explicit: *"the status page is not a dashboard. Do not embed metrics. It answers three questions: available? recent history? current known degradation? Nothing else. A status page that tries to be a metrics viewer is one that stakeholders stop reading"*; and it has no derived colour at all, so it is both a dashboard *and* a human-toggle page). Everything else is well-shaped: alerts-to-playbooks table with specific thresholds; Playbook A shown in full with one-command mitigations including the feature-specific insight about tool-call round-trip being the dominant latency driver; frequently-useful-queries as links; common false alarms with a feature-specific colour (cold-filesystem state on tool round-trip); platform-interfaces lists all six; owner and rotation named. **Fix:** schedule staging exercises for the two overdue kill switches within the next sprint and update the dates; replace the Grafana-dashboard status page with a chapter-05-shaped status-page template (one line of colour, banner, recent-incidents table, dependencies, link to the Grafana dashboard behind the internal-only link) with a scheduled refresher that derives colour from `slo:...:burn_rate_1h` + Rootly state + kill-switch state. Two edits, two load-bearing effects.

Clean set: **R1, R3**. (Two of six. R2 is rejected on the full anti-pattern list — no 60-second summary, no linked alerts, no one-command mitigations, no last-exercised dates, generic playbooks delegated to the reader, human-toggle status page. R4 is rejected on the same anti-patterns for different reasons — README-excursion summary, "check the dashboard" alert rows, verbatim generic playbooks, TBD kill switch, human-flipped status page. R5 is rejected on the Confluence location and a 7-month-old kill-switch date. R6 is rejected on two stale kill switches and a status-page-as-dashboard anti-pattern.)

</details>

If your audit misses any item on the reference, the gap is the reflex to work on. The common ones:

- **Letting R2's "check the dashboard" stand as a draft that will get specialised later.** The chapter's whole point is that at 3 a.m. the on-call reads for keywords and clicks; "investigate" prose is the anti-pattern the chapter is explicitly built to reject. Reject at the "no linked playbook" stage.
- **Forgiving R4's verbatim-chapter-04-playbooks because "it's the right content."** The right content for the *generic* reader is not the right content for *this feature's* on-call — the chapter's runbook/playbook split exists so that the specialised sections capture the provider / fallback / prompt-versioning details the generic text cannot. Verbatim playbooks are cargo-culted documentation.
- **Reading R5's Confluence location as "same thing, different storage."** Chapter 05 is explicit: *"Put it in the repo next to the code."* The reasons compound — searchability, versioning, linkability from alerts, drift-when-the-feature-swaps-a-provider. Confluence runbooks decay invisibly.
- **Forgiving R5's single stale kill switch because "it's noted."** Noticing without acting is how the kill switch stays broken. The correct state is a scheduled exercise on the team's board, not a comment in the margin.
- **Missing R6's status-page-as-Grafana-dashboard.** The temptation is to call this "convenient" or "re-use of substrate" — the chapter is explicit that this is *the* shape stakeholders stop reading. The audiences are different (stakeholder vs on-call) and the content is different (three questions vs every chart); conflating them is the specific anti-pattern the chapter names.
- **Reading R3's missing Playbooks D and E as a gap.** The surface has no judge and no local classifier — the chapter's rule is that the runbook specialises to the feature, and the specialisation here is "fewer playbooks because fewer failure surfaces." Rejecting R3 for "missing playbooks" would be a false positive.

**Checkpoint:** `audit.md` has six entries covering R1–R6. Each entry either names at least one failure mode with its rubric number and offers the smallest fix, or says "clean" and walks the required-fields checklist that clears it.

## Step 6 — Write the summary

Open `summary.md` and produce a two-part artefact.

**Part 1 — the file × failure-mode matrix.** One row per file, columns for the eight failure modes (1–8). Mark cells with `x` (violates) or blank (clean). A clean row has no `x`s.

```markdown
| File | 1 no-summary | 2 orphan-alerts | 3 prose-mitigation | 4 stale-killswitch | 5 generic-playbooks | 6 human-flip-status | 7 outside-repo | 8 interfaces-missing |
|------|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| R1   |   |   |   |   |   |   |   |   |
| R2   | x | x | x | x | x | x |   | x |
| R3   |   |   |   |   |   |   |   |   |
| R4   | x | x | x | x | x | x |   |   |
| R5   |   |   |   | x |   |   | x |   |
| R6   |   |   |   | x |   | x |   |   |
```

(Your matrix should match the reference unless you spotted something extra — it is fine to be stricter; the drill is about not being more permissive.)

**Part 2 — the honest paragraph.** One short paragraph (three to five sentences) answering: *which of the eight failure modes were you most tempted to let slide, and what argument did you have to overrule?* Example shape, in your own words:

> "R6's status-page-as-Grafana-dashboard was the easiest to let slide — it felt efficient, the team is clearly re-using platform substrate rather than re-inventing it, and the Grafana dashboard is otherwise useful. What I had to remind myself is that chapter 05's whole point is that the status page and the runbook serve *different audiences*: stakeholders (PM, sales, support, executives) need three answers and a banner; engineers need the trace UI and the metric panels. A single 'everything' page is readable by neither — stakeholders scroll past the charts they don't understand, and the on-call opens the trace UI anyway because the status page doesn't link to the specific saved query. Conflating them is the specific anti-pattern the chapter names, not a resource-saving optimisation."

That paragraph is the reflex the drill cements. The failure mode you are tempted to forgive is the one that ships to production.

## Checkpoint (lab-level)

You are done when all of the following hold:

1. `audit.md` has six entries covering R1–R6. Each entry either names at least one failure mode with its rubric number and offers the smallest fix, or says "clean" and walks the required-fields checklist that clears it.
2. The clean file(s) you picked are a subset of the reference set (R1, R3).
3. `summary.md` has the file × failure-mode matrix and the honest paragraph.
4. You did not read the reference section before writing your audit.

If all four hold, you have the reflex chapter 05 asks for: *reading a runbook the way a 3 a.m. on-call will — not as "here is the context I'd like to have," but as "here is the alert, here is the playbook, here is the one command that mitigates, and here is the last-exercised date that tells me whether the command will actually work."*

## Common failure modes to watch in your own run

- **Accepting "see chapter-04 playbooks" as runbook content.** The chapter 05 / chapter 04 split exists specifically so the generic playbooks live in the shared knowledge base and the runbook holds the feature-specific specialisation. Verbatim imports are a documentation smell.
- **Forgiving "check the dashboard" / "investigate" / "consider" in a mitigation step.** The chapter's two-property rule is one command or one link per playbook, period. "Consider" is the vocabulary of a runbook that produces longer incidents.
- **Reading a Confluence / Google Doc / Notion runbook as "stored somewhere accessible."** Accessibility is not the same as linkability-from-an-alert, versioning-with-the-code, or survival-under-page-tree-refactors. The chapter's rule is in the repo, next to the code.
- **Letting last-exercised dates slide past 90 days with a margin comment.** The discipline is scheduled exercise, not comment. A stale kill switch is a broken kill switch, which means a chapter-04 playbook's mitigation is currently unverified.
- **Accepting a human-flip status page because "the on-call will remember."** The chapter is explicit that a human-driven page decays to permanently green. The colour has to derive from a metric, always.
- **Treating "the status page is a dashboard" as efficient.** Different audiences, different content, different update cadence. The three-question page stays readable; the dashboard-page stops being read.
