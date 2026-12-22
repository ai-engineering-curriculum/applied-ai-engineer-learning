# lab-02: Delegation-Contract Audit Drill

**Estimated effort:** 45–60 minutes
**Covers:** [chapter 05 — Delegation Contracts with Peer Specialists](../05-delegation-contracts-with-peer-specialists.md), §"The delegation contract shape," §"The seven contracts," §"The applied engineer's own scope (what does not delegate)," §"The pathological patterns," §"The delegation-contract inventory as a check," and §"Anti-patterns."

## Objective

Build the reflex of reading a one-page `docs/features/<feature>/delegations/<peer-role>.md` file and deciding, in under five minutes per file, whether the delegation will survive an incident retro — or whether it will dissolve at 2 AM when the on-call and the peer-role responder negotiate ownership under stress because the scope statement was vague, the signature line was missing, or the artefact was a Slack DM screenshot. You will audit a pre-written pack of six candidate contract sketches across different peer roles, label each against the chapter-05 failure modes, and write the smallest fix per file. The deliverable is a short memo, not an inventory — the drill is the audit, not the authoring.

This is the pre-implementation drill underneath [exercise-05](../exercises/exercise-05-delegation-contracts-with-peer-specialists.md). The exercise asks you to author the full seven-contract inventory for a feature; this lab isolates the reflex you need before you can approve a peer's delegation PR — reading a contract and spotting the sentence where "I thought you had it" or "that's not my job" will reappear six months later at the postmortem.

## Prerequisites

- You have read [chapter 05](../05-delegation-contracts-with-peer-specialists.md) in full, especially §"The delegation contract shape," §"The applied engineer's own scope (what does not delegate)," §"The pathological patterns," and §"Anti-patterns."
- You do **not** need a peer role, a feature, or any runtime for this lab — the deliverable is a Markdown memo. ~45–60 minutes of reading and writing.

## Expected outputs

- A directory `~/mod-112-lab-02/` with:
  - `audit.md` — one entry per candidate file, labelling the failure mode(s) by number and offering the smallest fix per file.
  - `summary.md` — a short closing table (file × failure modes) and a one-paragraph note on *which failure mode you found yourself most tempted to let slide*.

## Step 1 — Create the workspace

```bash
mkdir -p ~/mod-112-lab-02
cd ~/mod-112-lab-02
```

**Checkpoint:** `~/mod-112-lab-02` exists and is your working directory.

## Step 2 — Fix the rubric

Before you read any files, write the rubric in a scratch file. The disciplines the audit is scoring against:

**Required fields a sound delegation contract includes** (chapter 05 §"The delegation contract shape," six fields verbatim):

1. **Peer role** — the named role and (where possible) the specific person or team on-call for it. Chapter 05: *"the named role and (where possible) the specific person or team on-call for it."*
2. **Scope handed off** — a *bounded* description of what is delegated. Chapter 05 verbatim: *"Not 'safety'; 'adversarial red-team programme for the support-refund-composer surface, quarterly cadence, feedback into the eval fixture set.'"*
3. **Applied-engineer's inputs** — what the applied engineer commits to provide the peer role, **in a specific format, on a specific cadence**. Chapter 05: *"This is where most contracts fail — the applied engineer thinks they can hand over 'the feature' and the peer role asks for a trace-schema dump they were never wired to produce."*
4. **Peer-role's outputs** — what the peer role commits to return, **in a specific format, on a specific cadence**. Findings, dashboards, fixture PRs, sign-offs.
5. **Escalation and revisit** — how the two sides handle disagreement, **and when the contract is due for re-signing**. Chapter 05: *"Contracts unrevised for a year are contracts that describe last year's feature."*
6. **Signed** — **both parties**, with date. Chapter 05: *"A contract without a signature is a wish."*

Additionally the contract **lives in the repo** at `docs/features/<feature>/delegations/<peer-role>.md`, path-stable, versionable. Chapter 05: *"The contract lives at `docs/features/<feature>/delegations/<peer-role>.md`, in the repo, in the same folder as the charter and the feature card."*

**The scope of what the applied engineer does *not* delegate** (chapter 05 §"The applied engineer's own scope"): the feature's charter, one-pager, feature card; the prompt registry and prompt-level rollout discipline; the feature-level eval fixtures and the incident-to-fixture loop; the feature's guardrail configuration, safety policy, and OWASP mapping runbook rows; the feature's cost accounting, CPSO, and cost-budget adherence; the feature's on-call runbook, incident response, and three-artefact close-out; the flag layer, canary plan, and rollback SLA; the delegation contracts themselves. A contract that hands any of these to the peer role is a scope violation of the *role*, not just of the contract.

**The eight delegation-contract failure modes to score each file against** (numbered 1–8 so you can label the audit rows):

1. **Scope statement is a bare category, not bounded.** The scope reads as "safety," "quality," "infra," "framework stuff" — a word, not a scope. Chapter 05's "That's not my job" failure mode verbatim: *"Almost always because the scope statement in the contract is vague ('safety') rather than bounded ('adversarial red-team programme for this surface, quarterly cadence'). Bounded scope statements make the disagreement land on a concrete phrase that can be revised."* And the paired anti-pattern: *"Scope statements that read 'safety' or 'quality.' Both are too broad to delegate."*
2. **Inputs or outputs lack a format or a cadence.** The contract names artefacts but not *the shape they ship in* or *how often*. Chapter 05 verbatim (on inputs): *"what the applied engineer commits to provide the peer role, in a specific format, on a specific cadence."* And on outputs: *"what the peer role commits to return, in a specific format, on a specific cadence."* Phrases like "regularly," "as needed," "we'll coordinate" are the tell.
3. **No signature or single-party signature.** The signature block is missing one side, or the peer-role line reads "pending" indefinitely, or there is no signature block at all. Chapter 05 verbatim: *"Signed — both parties, with date. A contract without a signature is a wish."* Also: *"Peer role has never seen the contract. Written in isolation, never negotiated. The peer role is not bound by a contract they did not sign."*
4. **No escalation path or no revisit cadence.** Section 5 is missing, or reads as "we'll figure it out," or names no calendar / event triggers for re-signing. Chapter 05 verbatim: *"Contracts written but never re-signed. Last year's contract described a different feature. The peer role has moved to a different team. The applied engineer has drifted the surface. Revisit cadence."*
5. **The contract hands off something from the applied engineer's own-scope list.** The scope statement delegates the charter, the feature card, the prompt registry, the feature-level eval fixtures, the incident-to-fixture loop, the guardrail configuration, the cost accounting, the on-call runbook, the flag layer / rollback SLA, or the delegation contracts themselves. Chapter 05 verbatim: *"Handing off the surface. The applied engineer routes user-visible incidents to the platform team. The platform team is not equipped to reason about a support-refund-composer's user; the applied engineer is. The surface stays with the surface owner."* Also triggers on handing off the prompt registry, the feature-level fixtures, or the on-call runbook.
6. **The applied engineer authors the peer role's output, or the peer role authors the applied engineer's.** Scope describes the applied engineer running red-team / statistical analysis / security review themselves, or the peer role composing the feature card / charter. Chapter 05 verbatim: *"The applied engineer authors the peer role's output. The applied engineer red-teams their own feature 'to save time,' or runs their own A/B statistical analysis. The peer role's contribution is depth plus independence; self-review sacrifices both."*
7. **The contract is not a repo artefact.** It is a Slack DM, an email thread, a Google Doc, a Notion page — anything not version-controlled in `docs/features/<feature>/delegations/`. Chapter 05 verbatim: *"The contract is a Slack DM. Cannot be re-read at a governance review or an incident retro. Markdown in the repo."* Also triggers on verbal agreements described as "we talked about it at the kickoff."
8. **Delegation-by-shrug — named without a contract.** The feature card / charter references a peer-role dependency (e.g., "security will own the authz architecture") but no contract file exists for that role, or the file exists with just a paragraph of "we'll coordinate as needed." Chapter 05 verbatim: *"Delegation by shrug. 'Someone in security should look at this before we ship.' No name, no scope, no cadence. Everyone assumes it's happening; no one is doing it. Name the role, write the contract."* Also triggers on an absent file where chapter 05's seven peer roles are all expected to have at least a "not applicable, rationale" statement.

A file is clean only when every required field is present *and* none of the eight failure modes applies. A "not applicable, rationale" file is a *valid* contract, not a gap — chapter 05: *"Absence-with-rationale is a valid answer; silent absence is a gap."*

## Step 3 — Read the six candidate sketches

Paste the following into `candidates.md` in your workspace so you can annotate alongside it. Each sketch is drawn from the shapes real teams ship on their first `docs/features/<feature>/delegations/*.md` PR. Two of the six are soundly-written (control cases); four hide one or more of the failure modes. The six sketches cover a mix of peer roles so the drill exercises the whole inventory shape.

Assume PR-gate context: these sketches land in `docs/features/<feature>/delegations/` for a feature-card governance review the week before GA.

```markdown
# D1 — delegation — agentic-ai-engineer — support-refund-composer — v0.1

**Peer role:** agentic-ai-engineer (owned by platform-agents team,
on-call: @nkitagawa)
**Scope handed off:** LangGraph internals (checkpointing, subgraph
reentrancy, tool-call streaming corner cases), framework-version upgrades,
MCP protocol integration review. The applied engineer wraps LangGraph
in `app/agent.py:run_turn()`; everything behind that seam belongs to the
peer role.

**Applied-engineer inputs**
- Feature commits use LangGraph via `app/agent.py:run_turn()` only — no
  direct `langgraph.*` imports in feature code. Enforced by `ruff`
  rule in `pyproject.toml` (checked in).
- Weekly digest (Mondays, in #platform-agents channel): the list of
  LangGraph primitives the feature relies on with test coverage %, from
  `tests/agent_coverage.py`.
- Per SDK-upgrade PR from the peer: rebase and re-verify against the
  feature's regression fixture set (`eval/fixtures/regressions/*.yaml`)
  within 3 business days.

**Peer-role outputs**
- LangGraph version pin in `requirements.in` owned by the peer role; PRs
  by the peer when a new major / minor lands.
- Breaking-change PRs with a compatibility note landed within 5 business
  days of the release.
- Review of any new LangGraph primitive used in `app/agent.py` within 2
  business days of PR open — tagged `agent-sdk` so the peer gets the
  GitHub notification.

**Escalation and revisit**
- SDK primitive missing / broken → file issue in `platform-agents-ops`,
  tagged `blocked-feature:support-refund-composer`; peer role engages
  upstream.
- Contract revisited on every LangGraph major-version bump and after
  any P2+ incident tagged `framework` in the retro. Hard cadence: annual
  re-sign even without triggers.

**Signed**
- applied-ai-engineer:jferguson — 2026-08-04
- agentic-ai-engineer:nkitagawa — 2026-08-04
- Next revisit: 2027-08-04 or on trigger.
```

```markdown
# D2 — delegation — ai-risk-engineer — support-refund-composer — v0.1

**Peer role:** ai-risk-engineer
**Scope handed off:** Safety. The ai-risk-engineer owns safety for this
feature.

**Applied-engineer inputs**
- We'll share our policy and guardrail config as needed.
- Happy to walk through the feature whenever helpful.

**Peer-role outputs**
- Red-team findings when they find things.
- General risk guidance.

**Escalation and revisit**
- If anything comes up, we'll figure it out.

**Signed**
- applied-ai-engineer:jferguson — 2026-08-04
```

```markdown
# D3 — delegation — model-evaluation-engineer — support-refund-composer — v0.1

**Peer role:** model-evaluation-engineer (owned by the eval-rigor team,
on-call: @kalvarez)
**Scope handed off:** Statistical analysis of A/B experiment results
on the support-refund-composer feature. Specifically: point estimates
with 95% CIs on the primary metric (median reply-composition time) and
the guardrail metric (7-day reopen rate); statistical power computation
for the pre-launch window; multiple-comparisons correction on any
tenant-tier breakdown; variance-reduction techniques (CUPED) where
appropriate. Benchmark selection and leaderboard-derived failure-mode
analysis as a scoped sub-topic.

**Applied-engineer inputs**
- Clean A/B interface per mod-111 chapter 03: assignment key is
  `user.id` (not per-request UUID); exposure fires in the response
  `finally` block after the LLM call completes; `app.experiment.arm`
  attribute on every span. No SRM alarm pending at window close.
- Pre-registered primary and guardrail metric definitions with SQL /
  logs query attached to the experiment ticket.
- Access to the experimentation platform's export: raw assignment /
  exposure / metric events, available via the platform's bulk API.
- Lead time for pre-registered analyses: 1 week before experiment
  launch; peer's window of availability on request.

**Peer-role outputs**
- Written statistical analysis of each major A/B experiment result
  (point estimate, 95% CI, power, guardrail-metric reads, SRM status),
  delivered as a Markdown report in `docs/features/support-refund-composer/experiments/<exp-id>/analysis.md`,
  within 5 business days of window close.
- Ship / hold / iterate recommendation for the PM, with rationale and
  cited precedent experiments where available.
- Quarterly methodology review of the applied engineer's A/B interface
  against SRM, exposure-point correctness, and metric-definition drift.

**Escalation and revisit**
- Contested metric definition or request for a novel statistical shape
  (HTE, delta-method on a ratio metric, sequential testing) → peer
  decides.
- SRM alarm or exposure bug detected mid-window → peer flags; applied
  engineer fixes; experiment window re-starts after fix. No post-hoc
  interpretation of a contaminated window.
- Revisited per major A/B experiment, and quarterly on the methodology
  itself. Next scheduled revisit: 2026-11-04 (quarterly).

**Signed**
- applied-ai-engineer:jferguson — 2026-08-04
- model-evaluation-engineer:kalvarez — 2026-08-04
```

```markdown
# D4 — delegation — ai-infra-security — support-refund-composer — v0.1

**Peer role:** ai-infra-security (shared on-call rotation, primary contact
for this feature: @mtambo)
**Scope handed off:** The ai-infra-security role will own the feature's
authz architecture, the MCP-server security review, the tool-credential
rotation programme, and the sandboxed-tool-execution design. Additionally:
the feature's charter, the OWASP mapping runbook, and the on-call runbook
will be maintained by the ai-infra-security team because security is
cross-cutting and they are closer to the auth boundary than the applied
engineer.

**Applied-engineer inputs**
- Threat model at surface altitude (one-page doc) at feature kickoff,
  refreshed annually or on tool-catalogue expansion.
- Tool catalogue with per-tool auth requirements, in
  `docs/features/support-refund-composer/tools.md`.
- Data classes handled and third-party services touched (gateway, eval
  platform, MCP servers), on request.

**Peer-role outputs**
- Security review sign-off before GA, landed in
  `docs/features/support-refund-composer/security/review-v<n>.md`.
- Hardened tool-execution substrate (shared), with the feature slotting
  in without bespoke changes.
- MCP-server allowlist for the feature's catalogue, versioned.
- Dependency-vulnerability escalation (SCA / SBOM) at org altitude; the
  peer role monitors and pages the applied engineer when the feature's
  dependency graph has a CVE match.

**Escalation and revisit**
- Security-review finding blocks GA → peer owns remediation; applied
  engineer implements the fix.
- New tool added post-GA → applied engineer files a review *after* ship
  so the peer can audit retroactively; routine in-flight reviews slow
  shipping velocity too much.
- Revisit annually, on GA, and on tool-catalogue expansion.

**Signed**
- applied-ai-engineer:jferguson — 2026-08-04
- ai-infra-security:mtambo — 2026-08-04
```

```markdown
# D5 — delegation — ai-infra-performance — support-refund-composer — v0.1

**Peer role:** ai-infra-performance

**Scope handed off:** Not applicable to this feature.

**Rationale:**
The support-refund-composer feature is fully hosted — the primary and
fallback providers are Anthropic (claude-sonnet-4-5-20250929) and OpenAI
(gpt-4o-2024-08-06), both via managed APIs. There is no self-hosted
inference tier for this feature, so the `ai-infra-performance` role has
no serving-tier work to own (no GPU utilisation, batching policy,
quantisation, KV-cache tuning, or vLLM / TGI / SGLang deployment). If the
feature's provider posture changes — e.g., a v2 scope expansion that
adds a self-hosted embedding model or a self-hosted lightweight re-ranker
per mod-108 chapter 03 — this contract re-opens; the kill criterion in the
charter that pauses on provider cost excursion may become a scaling
decision, and this role would then own the capacity plan.

**Signed (N/A):** applied-ai-engineer:jferguson — 2026-08-04
Re-open on: provider-posture change toward self-hosted inference.
```

```markdown
# D6 — delegation — ai-infra-mlops — support-refund-composer

**From:** Slack DM thread, #platform-ops, 2026-08-04 15:32 UTC between
@jferguson (applied) and @chen (platform)

> @chen can you guys handle the deploy side for support-refund-composer?
> Standard EKS pattern, nothing fancy, usual CI/CD stuff
>
> @jferguson sure, we'll cover it the usual way
>
> @jferguson 👍 great, thanks

Captured as the delegation reference per feature card §9 (known
limitations). The platform team maintains the EKS cluster and the CI/CD
pipeline; the applied engineer maintains the feature code and the
manifest. If anything breaks we'll sort it out.
```

**Checkpoint:** `candidates.md` contains the six sketches above, each labelled `D1`..`D6`.

## Step 3b — Pick the clean ones first

Before auditing for failures, identify the files that *do not* violate any failure mode and whose required fields are all present. (Remember that a signed "not applicable, rationale" file is a *valid* contract per chapter 05, not a gap.) Jot your guess in `audit.md` as a one-line answer ("Clean: Dn, Dn.") before you write any per-file entries.

## Step 4 — Write the audit

Open `audit.md`. For each of the six files, write an entry in this shape:

```markdown
### D1 — delegation (agentic-ai-engineer, support-refund-composer)

**Failure modes:** none.

**Required fields:** peer role with specific on-call named ✓; scope bounded to
LangGraph internals / version upgrades / MCP integration behind the `run_turn`
seam ✓; applied-engineer inputs with format (coverage %, rebase window) and
cadence (weekly, per-upgrade) ✓; peer-role outputs with format (version pin,
compatibility note, review turn-around) and cadence (per release, per PR) ✓;
escalation path (file issue; peer engages upstream) and revisit cadence
(every major-version bump + annual) ✓; both signatures with date ✓;
file lives in the repo at `docs/features/support-refund-composer/delegations/
agentic-ai-engineer.md` ✓.

**Diagnosis:** clean. Matches chapter 05's worked example. Scope is bounded
(not "framework stuff"); inputs and outputs each carry format + cadence; the
`ruff`-enforced seam against direct `langgraph.*` imports is the kind of
mechanical guard that keeps the delegation honest between re-signings.
```

Three rules for your entries:

- **Name each failure mode by number** (1–8 from the rubric above). Reviewers scan for mode numbers before they scan for prose.
- **Walk the required-fields checklist in one line.** If your diagnosis is more than six or seven sentences, you are writing a redesign memo, not an audit.
- **The smallest fix is a sentence**, not a rewritten contract. If your fix is longer than the file, you are rebuilding, not auditing.

For the clean files, say so explicitly — do not leave the entry blank. A clean "not applicable, rationale" file is clean, not a gap.

Write entries for D1 through D6 before you compare with the reference.

## Step 5 — Check your audit against the reference

After your audit is written, compare against the reference. Do **not** read this before step 4 — the drill fails if you reverse-engineer the answers.

<details>
<summary>Reference audit</summary>

- **D1 — agentic-ai-engineer (support-refund-composer).** Clean. The scope is bounded to specific primitives (checkpointing, subgraph reentrancy, tool-call streaming, framework upgrades, MCP integration) behind an explicit code seam (`app/agent.py:run_turn()`), not a bare category. Inputs name formats (coverage %, rebase window) and cadences (weekly, per-upgrade). Outputs name formats (version pin, compat note, review turnaround) and cadences (per release, per PR). The `ruff`-enforced import rule is the kind of mechanical guard that makes the delegation durable — the contract survives re-reads at retro time because the boundary is checked in CI, not just in the Markdown. Escalation and revisit paths are specific (annual re-sign plus event triggers). Both signatures.

- **D2 — ai-risk-engineer.** Failure modes **1** (scope reads "Safety. The ai-risk-engineer owns safety for this feature." — the chapter's named anti-pattern verbatim: *"Scope statements that read 'safety' or 'quality.' Both are too broad to delegate."* The "That's not my job" failure mode's exact precondition), **2** (inputs are "we'll share our policy and guardrail config as needed" — no format, no cadence; outputs are "red-team findings when they find things" — no format, no cadence; the chapter's "regularly / as needed" anti-pattern), **3** (only the applied engineer has signed; the peer-role line is absent entirely — chapter 05's "a contract without a signature is a wish" and "the peer role is not bound by a contract they did not sign"), **4** (escalation is "we'll figure it out" — a non-cadence; no next-revisit date at all, no event triggers). Required fields: peer role ✓ (named); scope ✗ (bare category); inputs ✗ (no format / cadence); outputs ✗ (no format / cadence); escalation and revisit ✗; signatures ✗ (one side only). **Fix (smallest):** reject. Author needs to bound the scope ("quarterly red-team programme on the refund-composer surface, feedback into `eval/fixtures/regressions/` with severity-tagged findings," per the chapter's worked example), name specific inputs with cadence (charter v0.3, safety policy v2026.08.1, guardrail config, OWASP mapping runbook rows — quarterly), name specific outputs with cadence (quarterly red-team findings landed in the mapping runbook, sign-off on the safety-scope section of the charter), add an escalation path (P0/P1 findings route through the chapter 02 incident-to-fixture loop with the peer coordinating), set a revisit cadence (quarterly plus event triggers), and get the peer-role counter-party to sign.

- **D3 — model-evaluation-engineer (support-refund-composer).** Clean. Scope is bounded to statistical analysis on a specific feature with named sub-topics (CIs, power, multiple-comparisons, CUPED, benchmarks), not a bare "stats" category. Inputs name formats (clean A/B interface per mod-111 ch03, SQL queries attached to the experiment ticket, platform API export) and cadences (1-week lead time, on request). Outputs name formats (Markdown report at a specific path, ship/hold/iterate recommendation, quarterly methodology review) and cadences (5 business days post-window, per experiment, quarterly). Escalation handles contested metric definitions and SRM-contaminated windows per chapter 03's discipline. Revisit is per-experiment plus quarterly. Both signatures. Properly keeps the A/B *interface* with the applied engineer and the *analysis* with the peer role, matching chapter 05's rule verbatim: *"The applied engineer runs the A/B interface; the peer role runs the analysis."*

- **D4 — ai-infra-security (support-refund-composer).** Failure modes **5** (scope statement reads *"Additionally: the feature's charter, the OWASP mapping runbook, and the on-call runbook will be maintained by the ai-infra-security team because security is cross-cutting and they are closer to the auth boundary than the applied engineer"* — the charter, OWASP mapping runbook rows, and on-call runbook are explicit items on chapter 05's own-scope list for the applied engineer; delegating any of them is a scope violation of the *role*, not just of the contract. The chapter's own-scope bullets verbatim: *"The feature's charter, one-pager, and feature card. No peer role can compose these; they are the applied engineer's synthesis... The feature's guardrail configuration, safety policy, and OWASP mapping runbook rows... The feature's on-call runbook, incident response, and post-incident three-artefact close-out."*), **6** (the escalation section reads *"New tool added post-GA → applied engineer files a review after ship so the peer can audit retroactively; routine in-flight reviews slow shipping velocity too much"* — this inverts chapter 05's discipline: *"When a new tool is added post-GA, the applied engineer files a review with the peer role before the tool ships."* Post-hoc security review on new tool-catalogue expansions is a scope-shuffle that sacrifices the peer role's independence; the peer's security-review sign-off is a pre-ship gate for a reason). The in-scope substance (authz architecture, MCP-server review, credential rotation, sandboxed execution) is correct and is what the contract should keep. **Fix:** remove the charter / OWASP runbook / on-call runbook hand-offs from the scope statement — the applied engineer owns these; the peer role's Guard-4 design is what the applied engineer *implements against*, per the chapter's exact framing (*"the applied engineer's Guard 4 (auth boundary) from mod-107 chapter 04 is downstream of this role's design; the applied engineer implements it, the peer role designs it"*). And rewrite the new-tool-added clause to require the review *before* ship, with an SLA the peer role commits to (e.g., 5 business days) so the velocity concern is resolved by the peer's cadence, not by moving the review after the ship. Re-sign.

- **D5 — ai-infra-performance (not applicable, support-refund-composer).** Clean. This is a valid "not applicable with rationale" contract, which chapter 05 explicitly supports: *"If a peer role does not apply to this feature (e.g., ai-infra-performance for a fully hosted / provider-API-only feature), the file for that role still exists, contains a one-paragraph 'not applicable, rationale' statement, and is signed by the applied engineer. Absence-with-rationale is a valid answer; silent absence is a gap."* The rationale is specific (fully hosted, provider APIs only, no self-hosted inference), names the re-open trigger (provider posture shift toward self-hosted), and is signed. The next reviewer sees why the contract is thin and can quickly re-validate at the next cadence.

- **D6 — ai-infra-mlops (support-refund-composer).** Failure modes **7** (the "contract" is a Slack DM thread — chapter 05's named anti-pattern verbatim: *"The contract is a Slack DM. Cannot be re-read at a governance review or an incident retro. Markdown in the repo."* The attempt to capture the thread in prose underneath does not make it a repo artefact in the shape the chapter requires), **1** (the scope reads "handle the deploy side ... standard EKS pattern, nothing fancy, usual CI/CD stuff" — a bare category, not bounded; neither "the deploy side" nor "the usual way" is scope the peer can sign onto or push back on), **2** (no inputs or outputs named at all — no format, no cadence), **3** (there is no signature block; even the DM participants' handles are not a sign-off ritual), **4** (no escalation / revisit — "we'll sort it out" is the chapter's named anti-pattern), **8** (this is what delegation-by-shrug looks like — the feature card §9 pointer resolves to a thread, not a contract; the governance reviewer cannot audit a Slack message). Required fields: peer role ⚠ (named via handle only); scope ✗; inputs ✗; outputs ✗; escalation / revisit ✗; signatures ✗; repo artefact ✗. **Fix:** convert to a proper contract file at `docs/features/support-refund-composer/delegations/ai-infra-mlops.md` with the six-field shape. Scope should bound to specific infra (EKS cluster capacity and cadence, CI/CD pipeline reliability, secrets rotation SLAs, base-image CVE patches, platform incident response), inputs should name the deployment manifest / traffic model / cadence of change, outputs should name cluster capacity / deploy-pipeline reliability / secrets-rotation SLA, escalation should name platform-level vs feature-level failure ownership, revisit should be semi-annual plus platform-incident triggers. Negotiate with @chen and both sign. The Slack thread is useful raw material for the first draft, not a substitute for the contract.

Clean set: **D1, D3, D5**. (Three of six. D2 is a reject across nearly every failure mode. D4 inverts two chapter-05 disciplines — the own-scope boundary and the pre-ship security review. D6 is a case study in the delegation-by-shrug + contract-as-Slack-DM failure modes.)

</details>

If your audit misses any item on the reference, the gap is the reflex to work on. The common ones:

- **Letting D2's "Safety. The ai-risk-engineer owns safety for this feature." stand as a scope statement.** It is the chapter's named "That's not my job" precondition — a bare category both sides will read differently. Bounded scope reads as "adversarial red-team programme on the refund-composer surface, quarterly cadence, feedback into the eval fixture set with severity-tagged findings."
- **Accepting D4's "security owns the charter / OWASP runbook / on-call runbook" hand-off because security is cross-cutting.** It is a scope violation of the applied engineer's *role*, not just of the contract. Chapter 05's own-scope list is explicit — the charter, the OWASP mapping runbook rows, and the on-call runbook stay with the applied engineer; the `ai-infra-security` peer *designs* the auth-boundary primitive the applied engineer's Guard 4 implements against, which is a different interface.
- **Reading D4's "new tool added post-GA → review after ship" as pragmatism.** It inverts chapter 05's discipline: pre-ship review is the gate; post-hoc review is the apologetic form. The velocity concern is a peer-role cadence problem; solve it with an SLA the peer commits to, not by removing the gate.
- **Treating D6's Slack thread as a contract because "both parties agreed."** They did not sign a contract; they had a conversation. Chapter 05's anti-pattern is explicit: cannot be re-read at a governance review or an incident retro. Markdown in the repo, in the delegations folder, with both signatures.
- **Missing D5's "not applicable" as a *valid* contract.** It is easy to glance at a one-paragraph file and mark it as a gap. Chapter 05 is explicit that absence-with-rationale is the valid shape for a peer role that doesn't apply — the trigger-to-reopen is what makes the N/A durable. A silent absence is the gap; a signed "N/A, rationale, re-open on X" is clean.

**Checkpoint:** `audit.md` has six entries covering D1–D6. Each entry either names at least one failure mode with its rubric number and offers the smallest fix, or says "clean" and walks the required-fields checklist that clears it.

## Step 6 — Write the summary

Open `summary.md` and produce a two-part artefact.

**Part 1 — the file × failure-mode matrix.** One row per file, columns for the eight failure modes (1–8). Mark cells with `x` (violates) or blank (clean). A clean row has no `x`s.

```markdown
| File | 1 bare-scope | 2 no-format/cadence | 3 missing-signature | 4 no-escalation/revisit | 5 hands-off-own-scope | 6 self-review/role-inversion | 7 not-repo-artefact | 8 delegation-by-shrug |
|------|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| D1   |   |   |   |   |   |   |   |   |
| D2   | x | x | x | x |   |   |   |   |
| D3   |   |   |   |   |   |   |   |   |
| D4   |   |   |   |   | x | x |   |   |
| D5   |   |   |   |   |   |   |   |   |
| D6   | x | x | x | x |   |   | x | x |
```

(Your matrix should match the reference unless you spotted something extra — it is fine to be stricter; the drill is about not being more permissive.)

**Part 2 — the honest paragraph.** One short paragraph (three to five sentences) answering: *which of the eight failure modes were you most tempted to let slide, and what argument did you have to overrule?* Example shape, in your own words:

> "D4's 'security owns the charter because security is cross-cutting' was the easiest to misread as a healthy delegation — it *sounds* like the applied engineer handing to the specialist. What I had to remind myself is that chapter 05's own-scope list is explicit: the charter, the OWASP mapping runbook rows, and the on-call runbook stay with the applied engineer; the peer role's job is to *design the auth-boundary primitive* the applied engineer implements against, which is a different interface. The 'new tool reviewed after ship' clause was similarly tempting — 'routine in-flight reviews slow shipping velocity' sounds pragmatic — but it inverts the pre-ship gate for the exact independence the peer role's sign-off is supposed to provide."

That paragraph is the reflex the drill cements. The failure mode you are tempted to forgive is the one that reappears at the next incident retro as "I thought you had it."

## Checkpoint (lab-level)

You are done when all of the following hold:

1. `audit.md` has six entries covering D1–D6. Each entry either names at least one failure mode with its rubric number and offers the smallest fix, or says "clean" and walks the required-fields checklist that clears it.
2. The clean file(s) you picked are a subset of the reference set (D1, D3, D5).
3. `summary.md` has the file × failure-mode matrix and the honest paragraph.
4. You did not read the reference section before writing your audit.

If all four hold, you have the reflex chapter 05 asks for: *reading a delegation contract the way the incident retro will — not as "the two sides seem friendly," but as "here is the bounded scope, here is the format-and-cadence on each side, here is the signature line, and here is the sentence where the next incident will dissolve into 'I thought you had it' because the contract left it undecided."*

## Common failure modes to watch in your own run

- **Treating "we'll coordinate" as an interface.** Chapter 05 is explicit that inputs and outputs have a format *and* a cadence. "Regularly," "as needed," "we'll sync" are not cadences — a calendar cannot schedule them.
- **Reading a bare category ("safety," "infra," "stats") as a scope.** Bounded scope lets the peer role push back on a specific phrase. Bare category lets both sides read the contract differently at retro time.
- **Accepting a single-party signature as a contract.** The peer role is not bound by a contract they did not sign. "Pending" indefinitely is unsigned.
- **Letting the applied engineer hand off a charter / runbook / fixture / OWASP mapping / cost accounting.** These are items on chapter 05's own-scope list. A contract that delegates one of them is a scope violation of the applied engineer's *role*, not just of the contract.
- **Reading a Slack DM, email thread, or Notion page as a contract.** Chapter 05's "Markdown in the repo" is a hard requirement — governance reviewers and incident retros cannot traverse a Slack thread.
- **Mistaking a signed "not applicable, rationale" for a gap.** It is a valid contract in the chapter's shape. The gap is a silent absence, not a clearly-marked N/A with a re-open trigger.
