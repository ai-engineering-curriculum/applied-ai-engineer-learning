# lab-01: Gateway Trade-Off Note Audit Drill

**Estimated effort:** 45–60 minutes
**Covers:** [chapter 01 — Gateway Architecture and the Trade-Off Note](../01-gateway-architecture-and-the-trade-off-note.md), §"Four canonical shapes," §"The trade-off dimensions," §"Compositions you will see in the wild," §"The trade-off note as an artefact," and §"Anti-patterns."

## Objective

Build the reflex of reading a one-page `docs/gateway-decision.md` and deciding, in under five minutes per file, whether the note is a *defensible, revisitable, surface-specific* trade-off — or whether it is decoration that will not survive the next reorg. You will audit a pre-written pack of six candidate gateway-decision notes, label each against the chapter-01 failure modes, and write the smallest fix per file. The deliverable is a short memo, not a gateway change — the drill is the audit, not the rebuild.

This is the pre-implementation drill underneath [exercise-01](../exercises/exercise-01-gateway-architecture-trade-off-note.md). The exercise asks you to ship your own trade-off note for a real surface; this lab isolates the reflex you need before you can review someone else's gateway PR with confidence — reading a `docs/gateway-decision.md` and spotting which lines will be fossils in two years.

## Prerequisites

- You have read [chapter 01](../01-gateway-architecture-and-the-trade-off-note.md) in full, especially §"Four canonical shapes," §"The trade-off dimensions," §"Compositions you will see in the wild," §"The trade-off note as an artefact," and §"Anti-patterns."
- You do **not** need a gateway, a cloud account, or any runtime for this lab — the deliverable is a Markdown memo. ~45–60 minutes of reading and writing.

## Expected outputs

- A directory `~/mod-108-lab-01/` with:
  - `audit.md` — one entry per candidate file, labelling the failure mode(s) by number and offering the smallest fix per file.
  - `summary.md` — a short closing table (file × failure modes) and a one-paragraph note on *which failure mode you found yourself most tempted to let slide*.

## Step 1 — Create the workspace

```bash
mkdir -p ~/mod-108-lab-01
cd ~/mod-108-lab-01
```

**Checkpoint:** `~/mod-108-lab-01` exists and is your working directory.

## Step 2 — Fix the rubric

Before you read any files, write the rubric in a scratch file. The disciplines the audit is scoring against:

**Required fields a sound gateway-decision note includes** (chapter 01 §"The trade-off note as an artefact"):

- A **Decision** line — one sentence naming the shape (LiteLLM, OpenRouter, Portkey — managed or self-hosted — or hyperscaler-native — Bedrock / Vertex / Foundry) *or* a named composition (e.g. "Bedrock for production, OpenRouter for the experimentation surface"). Not "we are evaluating options."
- **Constraints** — the surface's actual constraints: data residency (region or must-not-leave-our-account), model-breadth requirement (which providers / tiers the next two quarters need), team size / on-call posture, existing infra, cost floor (current spend and disqualifying markup).
- **Trade-off matrix** — the full table filled in **for this surface**, with cells ranked on the six axes (control, blast radius / residency, model breadth, feature velocity, unit economics at this traffic profile, operational load) against the four shapes (LiteLLM, OpenRouter, Portkey, hyperscaler-native). A `High` in the residency row for hyperscaler is only `High` if the surface actually needs residency.
- **Why not the alternatives** — one sentence per rejected shape naming *the specific axis* that ruled it out for this surface. "Doesn't fit us" is not a reason.
- **Revisit trigger** — at least two observable conditions that would re-open the decision. "If things change" is not a trigger; "QPS breaches `N` for a rolling 4 weeks" is.
- **Peer-team dependencies** — who signs off on the residency line (`privacy-engineer` / `data-security-engineer`), who owns on-call for any self-hosted component (`sre` / `platform`), who owns cost sign-off (finance or engineering director). Empty rows are legitimate — write `n/a` and why.
- A `date:` field and a `next-review:` field so the note's shelf life is explicit.

**The seven gateway-decision failure modes to score each file against** (numbered 1–7 so you can label the audit rows):

1. **The trade-off note that does not exist (or exists but has no revisit trigger).** The decision was made in a DM; the note in front of you is a one-line "we picked X" with no constraints, no matrix, and no revisit condition. Every six-month "should we move" debate re-litigates from scratch. (Chapter 01 §"Anti-patterns" — "The trade-off note that does not exist.")
2. **Matrix filled from vendor marketing pages, not from this surface.** The cells all read `High` or `Med-High` — every gateway is strong on every axis. The note is not scoring the surface, it is restating four marketing sites. The "High" for residency on hyperscaler is only "High" if the surface *actually* has a residency constraint — otherwise it is irrelevant for this ranking. (Chapter 01 §"The trade-off note as an artefact" — "the matrix is filled in *for your surface*.")
3. **The two-gateway accident / accidental composition.** Two providers / gateways are in production (e.g. feature A on LiteLLM, feature B direct-to-OpenAI; or Portkey in front of OpenRouter in front of a hyperscaler mirror). The note does not acknowledge the second (or third) path and the composition is implicit. (Chapter 01 §"Compositions you will see in the wild" — compositions are legitimate but **only if named** — and §"Anti-patterns" — "The two-gateway accident.")
4. **The gateway that never actually abstracts.** The note names a proxy, but a quick grep of the feature code shows per-provider branches at every call site (`if model.startswith("claude-"):`, Gemini `parts` unpacking, Anthropic tool-use content-block handling). The gateway is decoration. (Chapter 01 §"Anti-patterns" — "The gateway that never actually abstracts" and "The gateway locked to one provider's shape.")
5. **The gateway that hides cost.** All traffic goes through the gateway, but the note does not name per-tenant or per-feature cost attribution. Finance sees one lump; "which feature is driving spend?" is unanswerable. (Chapter 01 §"Anti-patterns" — "The gateway that hides cost"; chapter 04 of mod-109 develops the accounting layer; the gateway is where it lives.)
6. **Residency claimed without a named owner.** The note says "hyperscaler for residency" or "self-hosted for residency" but no `privacy-engineer` / `data-security-engineer` is named as the sign-off owner on the specific constraint (which region, which retention, which key-management, which audit-log path). The residency row is the one most often restated as a slogan rather than a sign-off. (Chapter 01 §"The trade-off note as an artefact" — "the matrix is filled in for *your* surface" — paired with chapter 03's named anti-pattern "The residency claim without an auditor.")
7. **Duplex / streaming ignored when the roadmap needs it.** The roadmap in the note (or an adjacent PRD) names realtime voice, streaming chat, or SSE delivery as a required surface — and the picked gateway does not proxy WebSocket / WebRTC / duplex HTTP/2. The trade-off note should have flagged the duplex requirement at pick time. (Chapter 04 §"Realtime voice" — "The gateway (chapter 01) has to *proxy* these transports, not merely rewrite JSON. LiteLLM / OpenRouter / Portkey all vary in how well they support duplex modalities" — and §"Anti-patterns" — "The gateway that cannot proxy duplex.")

A file is clean only when every required field is present *and* none of the seven failure modes applies. "Clean" is a signal of confidence, not laziness — a file that is sound should be called sound.

## Step 3 — Read the six candidate sketches

Paste the following into `candidates.md` in your workspace so you can annotate alongside it. Each sketch is drawn from the shapes real teams ship on their first gateway-decision PR. Two of the six are soundly-written (control cases); four hide one or more of the failure modes. Do not assume every file has a bug.

The target surface across the pack varies file to file; read each note's `## Surface` line to anchor the audit. Assume PR-gate context: these sketches land in `docs/gateway-decision.md` for a feature review.

```markdown
# G1 — gateway-decision.md
date: 2026-11-05
next-review: 2027-02-05

## Surface
Internal engineering writing-assistant (docs, PR descriptions, retro summaries).
Peak 3 QPS, average ~1 QPS. English-only. 50 engineers + ~10 managers.
No customer data on the surface; prompts may reference internal code snippets
(IP-sensitive but not regulated). On-call: one applied engineer, part-time.
Current spend $420/mo on frontier-tier managed API. Cost floor: an added
gateway markup above 3% of provider cost is disqualifying.

## Decision
We are shipping OpenRouter as the single gateway for this surface.

## Trade-off matrix (this surface)
| Dimension           | LiteLLM | OpenRouter | Portkey (managed) | Hyperscaler (Bedrock) |
|---------------------|---------|------------|-------------------|-----------------------|
| Control             | High    | Low        | Med               | Med                   |
| Residency           | High    | Low        | Med               | High                  |
| Model breadth       | Med     | High       | Med               | Med-Low               |
| Feature velocity    | Med     | Med        | High              | Low                   |
| Unit economics      | High    | Med        | Med               | High                  |
| Operational load    | Med     | Low        | Low-Med           | Low                   |

## Why not the alternatives
- LiteLLM — would require the team's part-time applied engineer to run another
  service; operational-load cost not justified at ~1 QPS.
- Portkey (managed) — policy density we do not need for an internal surface with
  no tenants and no compliance envelope.
- Bedrock — model breadth too narrow for the "try the new model this week" pattern
  this surface exists to support; residency "High" here is irrelevant because we
  have no residency constraint for internal IP-sensitive content (confirmed with
  security below).

## Revisit trigger
- Average QPS breaches 20 for a rolling 4 weeks (unit-economics case for a
  self-hosted or hyperscaler shape becomes stronger).
- A customer-facing surface shares this gateway (residency envelope changes;
  OpenRouter marketplace control plane becomes disqualifying).
- OpenRouter per-request markup moves above 3% for frontier calls (cost-floor
  trigger).

## Peer-team dependencies
- Residency sign-off: data-security-engineer @mika confirmed internal
  IP-sensitive content is in-scope for OpenRouter (ticket SEC-412).
- On-call: n/a — nothing to be on-call for; OpenRouter is managed.
- Cost sign-off: engineering director @sam; current spend under the discretionary
  cap, no additional approval needed.
- Observability: mod-110 track owns the OTEL wiring; OpenRouter emits per-request
  usage spans.
```

```markdown
# G2 — gateway-decision.md
date: 2026-11-05

## Surface
The product.

## Decision
We are going with LiteLLM.

## Trade-off matrix
| Dimension           | LiteLLM | OpenRouter | Portkey | Hyperscaler |
|---------------------|---------|------------|---------|-------------|
| Control             | High    | High       | High    | High        |
| Residency           | High    | High       | High    | High        |
| Model breadth       | High    | High       | High    | High        |
| Feature velocity    | High    | High       | High    | High        |
| Unit economics      | High    | High       | High    | High        |
| Operational load    | Low     | Low        | Low     | Low         |

## Why not the alternatives
The team prefers OSS.
```

```markdown
# G3 — gateway-decision.md
date: 2026-11-05
next-review: 2027-02-05

## Surface
HIPAA-covered inpatient-chart summarisation tool for a hospital network
(three US regions, all in us-east-1 / us-east-2 / us-west-2 for latency).
Peak 25 QPS, average ~8 QPS, bursty around shift-change windows. Prompts
carry PHI (patient histories, lab results, discharge summaries). Signed
BAA with AWS; no BAA with OpenAI direct; Anthropic BAA under negotiation
(not yet signed). Current spend $14,800/mo on Bedrock-fronted Anthropic
Claude. On-call: platform team runs AWS infra; applied engineer owns
feature code. Cost floor: a gateway markup above $1,500/mo (~10%) is
disqualifying.

## Decision
We are shipping Bedrock (hyperscaler-native, us-east-1 primary with us-east-2
as the regional fallback) for this surface. No composition — prompts do not
leave the AWS account at any point.

## Trade-off matrix (this surface)
| Dimension           | LiteLLM (self-hosted in-VPC) | OpenRouter | Portkey (managed) | Bedrock |
|---------------------|------------------------------|------------|-------------------|---------|
| Control             | High                         | Low        | Med               | Med     |
| Residency           | Med (depends on VPC)         | Disqualifying | Disqualifying | High |
| Model breadth       | Med                          | Disqualifying | Disqualifying | Med (Anthropic + Nova + Llama cover the needs) |
| Feature velocity    | Med                          | n/a        | n/a               | Low-Med (Bedrock lags upstream Anthropic by ~weeks) |
| Unit economics      | Med                          | n/a        | n/a               | High (committed-use discount available) |
| Operational load    | Med (VPC operator)           | n/a        | n/a               | Low     |

## Why not the alternatives
- LiteLLM self-hosted in-VPC — control is "High" but every policy (retry, cache,
  cost cap) is ours to write; Bedrock gives us the same residency envelope
  without the service to run.
- OpenRouter — marketplace control plane outside our VPC; disqualifying under
  HIPAA / BAA posture.
- Portkey (managed) — same marketplace / third-party-in-request-path problem;
  disqualifying.
- Portkey self-hosted — considered but duplicates LiteLLM's position; no added
  policy density we cannot get from Bedrock + in-process middleware.

## Revisit trigger
- Direct Anthropic BAA is signed *and* a specific Anthropic feature (e.g. the
  current frontier model on their native API, latency, or a specific
  modality) is at least two weeks ahead of Bedrock for > 4 weeks (feature
  velocity trigger — revisit LiteLLM-in-VPC fronting Anthropic direct).
- Workload grows to a second cloud provider (multi-cloud requirement lands —
  Bedrock-only is no longer sufficient; LiteLLM becomes the unifying seam).
- Bedrock markup breaches 12% vs. direct Anthropic pricing for a rolling
  quarter (cost-floor trigger).

## Peer-team dependencies
- Residency sign-off: privacy-engineer @rosa confirmed Bedrock us-east-1 /
  us-east-2 is in-scope under the BAA for this surface; data-security-engineer
  @aki signed off on the key-management / audit-log path (ticket COMPL-308).
- On-call: platform team (@platform-oncall) owns the AWS infra; applied
  engineer carries the feature-code pager.
- Cost sign-off: finance @jun, approved annual commitment.

## Duplex / streaming note
Roadmap includes streaming chat (SSE) in Q1; Bedrock supports converse-stream
natively. No realtime-voice surface planned; if added later, re-open this note
(duplex-proxy requirement would be new).
```

```markdown
# G4 — gateway-decision.md
date: 2026-11-05
next-review: 2027-05-05

## Surface
Consumer-facing creative-writing app (freemium, English + Spanish + Portuguese).
Peak 90 QPS, average 25 QPS, seasonal (double in December). Streaming chat
surface. No regulated data. Mobile-first. Current spend $38,000/mo on a mix
of OpenAI direct (frontier) and Together AI (open-weights for the free tier).
On-call: product team of 8 engineers with a two-person rotation.

## Decision
We are shipping LiteLLM as the primary gateway for all production traffic,
*and* OpenRouter for the experimentation surface (offline evals, prompt-tuning
scripts, model-of-the-week A/Bs). This is a named composition.

## Trade-off matrix (this surface)
| Dimension           | LiteLLM | OpenRouter | Portkey (managed) | Hyperscaler (Vertex) |
|---------------------|---------|------------|-------------------|----------------------|
| Control             | High    | Low        | Med               | Med                  |
| Residency           | Med     | Low        | Med               | High (not needed)    |
| Model breadth       | High    | High       | High              | Med                  |
| Feature velocity    | Med     | High (experimentation) | High | Low-Med              |
| Unit economics      | High    | Med        | Med               | Med                  |
| Operational load    | Med     | Low        | Low-Med           | Low                  |

## Why not the alternatives
- OpenRouter as the only gateway — marketplace markup at $38k/mo is non-trivial;
  LiteLLM at scale wins unit economics.
- Portkey managed — policy density we can build at the gateway seam (we have
  the engineering headcount); third-party in-request-path is an added
  availability dependency we do not want for the consumer surface.
- Vertex — model breadth too narrow; we actively want Anthropic + OpenAI +
  open-weights without the hyperscaler's catalogue lag.

## Composition rationale
LiteLLM owns the production seam (retries, fallbacks, cost accounting, OTEL
spans — mod-110). OpenRouter is used *only* from the experimentation surface
(offline eval harness, prompt-tuning scripts, A/B configuration CLI). No
production feature code calls OpenRouter directly; a lint rule blocks
`openrouter.ai` imports under `src/features/`. The two paths meet at the
offline eval boundary — fixtures from OpenRouter experiments are promoted
to LiteLLM-backed production routes via a reviewed PR against the route
table.

## Revisit trigger
- LiteLLM operational burden on the two-person on-call rotation breaches
  2 pages / month averaged over a quarter (operational-load trigger).
- A regulated vertical (B2B health / finance tenants) is on the roadmap
  (residency envelope changes; hyperscaler-native becomes attractive).
- Together AI and OpenAI direct stabilise on consistent frontier access
  and OpenRouter's experimentation breadth becomes redundant (collapse
  to a single gateway).

## Peer-team dependencies
- Residency sign-off: n/a — no regulated data on this surface; recorded by
  data-security-engineer @mika.
- On-call: product team rotation (@product-oncall).
- Cost sign-off: finance @jun; monthly review at the current spend tier.

## Duplex / streaming note
Streaming chat (SSE) is a required surface; LiteLLM proxies SSE in the
current version and the streaming contract test (chapter 05 / mod-108
exercise-05) is pinned to this. No realtime-voice surface planned.
```

```markdown
# G5 — gateway-decision.md
date: 2026-11-05
next-review: 2027-02-05

## Surface
Customer support agent (B2B SaaS). ~40 QPS average. English + Spanish + French.
Streaming chat. Prompts may contain customer PII (names, emails, support
history). SOC 2 Type II; no HIPAA. Current spend $9,200/mo on OpenAI direct.
On-call: a 3-person platform team.

## Decision
We are shipping Portkey (managed) for policy density — guardrails, semantic
caching, cross-provider fallback — and routing to Bedrock for the Anthropic
tier, OpenAI direct for the GPT tier.

## Trade-off matrix
| Dimension           | LiteLLM | OpenRouter | Portkey (managed) | Bedrock |
|---------------------|---------|------------|-------------------|---------|
| Control             | High    | High       | High              | High    |
| Residency           | High    | High       | High              | High    |
| Model breadth       | High    | High       | High              | High    |
| Feature velocity    | High    | High       | High              | High    |
| Unit economics      | High    | High       | High              | High    |
| Operational load    | Low     | Low        | Low               | Low     |

## Why not the alternatives
- LiteLLM — we don't want to run another service.
- OpenRouter — marketplace markup.
- Bedrock only — not enough model breadth.

## Revisit trigger
If things change we will re-open.

## Peer-team dependencies
- Residency: self-hosted for residency.
- On-call: the platform team.
- Cost sign-off: engineering leadership.
```

```markdown
# G6 — gateway-decision.md
date: 2026-11-05
next-review: 2027-02-05

## Surface
Consumer voice-companion app (iOS + Android). Peak 60 QPS text + 30 concurrent
realtime-voice sessions. Average ~15 QPS text, ~8 concurrent voice. English
first; Spanish and Japanese planned Q1. No regulated data (no PHI, no PCI).
Current spend $22,000/mo — mix of OpenAI Realtime API (voice) + Anthropic
direct (text). On-call: 4-person mobile platform team with a 24/7 rotation.

## Decision
We are shipping LiteLLM (self-hosted in our Kubernetes cluster) as the
single gateway for all text traffic, with *direct-to-provider* for the
realtime-voice WebSocket path (LiteLLM's current duplex support is partial;
the direct path bypasses the gateway on the voice surface).

## Trade-off matrix (this surface)
| Dimension           | LiteLLM | OpenRouter | Portkey (managed) | Hyperscaler (Bedrock / Vertex) |
|---------------------|---------|------------|-------------------|--------------------------------|
| Control             | High    | Low        | Med               | Med                            |
| Residency           | High    | Low        | Med               | High (not needed)              |
| Model breadth       | High    | High       | High              | Med                            |
| Feature velocity    | Med     | High       | High              | Low                            |
| Unit economics      | High    | Med        | Med               | Med                            |
| Operational load    | Med     | Low        | Low-Med           | Low                            |

## Why not the alternatives
- OpenRouter — $22k/mo marketplace markup; also realtime-voice duplex
  proxying is not supported.
- Portkey managed — policy density we can build in middleware; third-party
  in-request-path adds an availability hop we don't want for the voice
  surface.
- Hyperscaler — model breadth too narrow (we need OpenAI Realtime plus
  Anthropic native; neither hyperscaler fronts both duplex surfaces in
  parity today).

## Composition rationale
LiteLLM is the production gateway for *text* — retries, cost caps, cross-provider
fallback, per-feature cost attribution. The realtime-voice path is *not* behind
the gateway because LiteLLM's WebSocket proxying is still partial (see upstream
issue tracker — our eval showed 12% session drops at peak on the LiteLLM path
vs. 2% direct). The composed-fallback path for realtime voice — STT → text-LLM
→ TTS — *does* go through LiteLLM (the text-LLM hop), so when the primary
realtime path fails over to the composed path, the text hop is cost-attributed
and OTEL-traced as usual. This is a known gap; see §Duplex note.

## Revisit trigger
- LiteLLM upstream closes the WebSocket proxy issue tracker's current P1s
  *and* our eval re-run shows < 3% session-drop parity with direct
  (collapse the direct-to-provider realtime path onto LiteLLM).
- A new concurrent-voice session count breaches 200 / peak (unit-economics
  case for a self-hosted STT + TTS tier becomes stronger — mod-108
  chapter 03's self-host decision is re-opened for those routes).
- A new regulated vertical (e.g. a telehealth integration) lands and
  residency becomes a constraint (hyperscaler / self-hosted STT+TTS
  revisit).

## Peer-team dependencies
- Residency sign-off: n/a — no regulated data; recorded by
  data-security-engineer @mika.
- On-call: mobile platform team (@mobile-oncall) owns LiteLLM in-cluster;
  SRE (@platform-oncall) owns the K8s substrate.
- Cost sign-off: finance @jun; monthly review.
- Observability: mod-110 track owns OTEL; the direct-to-provider realtime
  path emits spans via the mobile SDK's wrapper so per-session cost is still
  attributed.

## Per-tenant / per-feature cost attribution
Every LiteLLM request carries a `tenant_id`, `feature_id`, and `route_id`
header; the gateway middleware writes those as span attributes and as cost
rows in the per-feature accounting ledger (mod-109 chapter 04). Finance can
answer "which feature is driving spend" from the ledger directly. The
direct-to-provider realtime path emits equivalent spans from the mobile SDK
wrapper; the ledger reconciliation job joins both paths on `tenant_id`.

## Duplex / streaming note
Realtime voice is the central surface and required from day one. The
trade-off note deliberately flags the duplex gap in the gateway choice —
LiteLLM proxies SSE streaming fine but WebSocket parity is pending upstream.
The direct-to-provider path is explicit and reviewed, not accidental. When
the upstream gap closes (named as a revisit trigger), the composition
collapses back to a single-gateway shape.
```

**Checkpoint:** `candidates.md` contains the six sketches above, each labelled `G1`..`G6`.

## Step 3b — Pick the clean ones first

Before auditing for failures, identify the files that *do not* violate any failure mode and whose required fields are all present. This is deliberate: if you cannot pick the clean ones, your rubric is giving false positives, and that is the most expensive kind of review comment.

Jot your guess in `audit.md` as a one-line answer ("Clean: Gn, Gn.") before you write any per-file entries.

## Step 4 — Write the audit

Open `audit.md`. For each of the six files, write an entry in this shape:

```markdown
### G1 — gateway-decision (writing-assistant)

**Failure modes:** none.

**Required fields:** Decision ✓; Constraints (QPS, model set, residency,
on-call, cost floor) ✓; Trade-off matrix filled in for this surface with
cell-level nuance (Low residency on OpenRouter is called out as fine for this
surface; Low feature velocity on Bedrock is explicit) ✓; Why not the
alternatives — surface-specific reasons per rejected shape ✓; Revisit trigger
— three observable conditions ✓; Peer-team dependencies named with tickets and
owners ✓; date + next-review fields ✓.

**Diagnosis:** clean. Internal surface with no residency constraint — OpenRouter
is a defensible pick at ~1 QPS; the revisit triggers are observable and name
the conditions that would flip the pick (scale, surface expansion, markup
drift); residency is signed off by the right owner.
```

Three rules for your entries:

- **Name each failure mode by number** (1–7 from the rubric above). Reviewers scan for mode numbers before they scan for prose.
- **Walk the required-fields checklist in one line.** If your diagnosis is more than six or seven sentences, you are writing a redesign memo, not an audit.
- **The smallest fix is a sentence**, not a rewritten note. If your fix is longer than the note, you are rebuilding, not auditing.

For the clean files, say so explicitly — do not leave the entry blank. If one of the positive invariants is thin (e.g. the duplex / streaming note is a single line because the surface has no voice component), note it as a *polish* rather than a failure.

Write entries for G1 through G6 before you compare with the reference.

## Step 5 — Check your audit against the reference

After your audit is written, compare against the reference. Do **not** read this before step 4 — the drill fails if you reverse-engineer the answers.

Click through the collapsible when ready:

<details>
<summary>Reference audit</summary>

- **G1 — writing-assistant.** Clean. Internal English-only surface with explicit no-residency confirmation signed off by data-security-engineer; the trade-off matrix is ranked *for this surface* (Low residency on OpenRouter is called out as fine, not restated as a weakness; Low feature velocity on Bedrock is an explicit reason to reject); three observable revisit triggers (QPS, customer-facing surface sharing, markup drift); date + next-review fields present. The matrix cells include calibrated nuance ("Low (not needed)" would be a polish, but the current form is defensible). No failure modes.

- **G2 — "the product."** Failure modes **1** (no revisit trigger; no constraints; the note is effectively "we picked LiteLLM" with a matrix that is all-`High` — which is Failure 2 at the same time), **2** (matrix filled from marketing — every gateway is `High` on every axis; this ranks nothing), **5** (gateway-hides-cost — no per-tenant / per-feature cost attribution mentioned), **6** (no residency sign-off; no named owner), and the Surface section is a single word ("The product"), which collapses the whole note's premise — the trade-off has to be *for this surface*, and this surface has not been described. **Fix (smallest):** reject the PR; the author must fill in Surface (QPS, residency posture, on-call, cost floor), rank the matrix against those constraints with actual Low / Med / High distinctions, add a revisit trigger with at least two observable conditions, and name peer-team sign-offs. This is a template-skeleton PR, not a decision note.

- **G3 — HIPAA inpatient-chart tool.** Clean. Residency is the binding constraint and is explicitly disqualifying for OpenRouter and Portkey managed; Bedrock is picked for the right reason; the matrix calls out specific regions, and the revisit triggers name the conditions that would flip the decision (direct Anthropic BAA signed + feature-velocity gap, multi-cloud expansion, Bedrock markup breach). Peer-team sign-offs name tickets. The duplex / streaming note is present (SSE only; realtime voice would re-open). No failure modes.

- **G4 — consumer creative-writing app.** Clean. The composition (LiteLLM for production + OpenRouter for experimentation) is **named explicitly** — which is the specific chapter-01 discipline that distinguishes a legitimate composition from the two-gateway accident (failure 3). The matrix is surface-specific (Med residency on LiteLLM because it is self-hosted and on-prem; High residency on Vertex explicitly flagged as "not needed" for this surface); the revisit triggers are observable and name the operational-load threshold that would unwind the composition; peer-team sign-offs are present; duplex / streaming is called out (SSE streaming is required and the contract test is pinned). Polish: the composition's lint rule (blocking `openrouter.ai` imports under `src/features/`) is the specific safeguard that prevents the composition from drifting into an accident — worth highlighting in review as a positive pattern.

- **G5 — B2B SaaS support agent.** Failure modes **1** (revisit trigger is literally "If things change we will re-open" — chapter 01 §"Anti-patterns" / "The trade-off note that does not exist" and §"The trade-off note as an artefact" — "the revisit trigger is not decoration"; "if things change" is explicitly called out as not a trigger), **2** (matrix all-`High` / all-`Low` — every shape "High" across control / residency / breadth / velocity / unit economics, "Low" on operational load — this ranks nothing and is the "fill the matrix from vendor marketing pages" shape), **6** (the residency line reads "self-hosted for residency" with no owner named — chapter 01 and chapter 03 both call this out as "the residency claim without an auditor"; in this case Portkey managed is the actual pick, so the line is also internally incoherent), and the Why-not-the-alternatives entries are generic ("we don't want to run another service"; "marketplace markup"; "not enough breadth") rather than surface-specific. Also note: the decision is Portkey managed + Bedrock + OpenAI direct, which is itself a three-path composition — and the note does not name it as a composition; this is failure mode **3** (the two-gateway accident / implicit composition). **Fix:** reject; the author must rank the matrix with actual Low / Med / High distinctions across the six axes for this surface, name the composition explicitly (which traffic goes where, why both exist), rewrite the Why-not entries to name the specific axis per rejected shape, replace the revisit trigger with at least two observable conditions, and name a specific privacy-engineer owner on the residency line (with an actual sign-off reference).

- **G6 — consumer voice-companion app.** Clean. The composition (LiteLLM for text + direct-to-provider for realtime voice) is **named explicitly** and the duplex gap is called out *as* the reason for the composition, with a pinned revisit trigger (upstream WebSocket parity + session-drop re-eval); the per-tenant / per-feature cost attribution is named with its header shape and reconciliation path, so failure mode 5 (gateway-hides-cost) does not apply even to the direct-to-provider path; the residency sign-off is "n/a" with a named recorder (acceptable — chapter 01 explicitly says empty rows are legitimate when labelled); the composed STT → text-LLM → TTS fallback's text hop is routed through LiteLLM, which means mod-108 chapter 04's composed fallback gets the cost / telemetry benefits even under outage. Polish: the "direct-to-provider realtime path emits equivalent spans from the mobile SDK wrapper" is a load-bearing claim — a reviewer should confirm the SDK wrapper is actually wired and the ledger reconciliation job is running; without that, the cost-attribution claim would collapse into failure mode 5.

Clean set: **G1, G3, G4, G6**. (Four of six. G2 and G5 are rejected on the trade-off note's non-negotiables — the "if things change" revisit trigger and the all-`High` matrix are specific enough to the chapter-01 anti-pattern list that both should be hard-rejects, not "revise and resubmit.")

</details>

If your audit misses any item on the reference, the gap is the reflex to work on. The common ones:

- **Reading G2's all-`High` matrix as "they'll calibrate it later."** The matrix is the artefact — if it does not rank, it does not do its job, and the PR has not produced the decision note it claims to. This is a template-skeleton, not a draft.
- **Reading G5's "if things change" as a revisit trigger.** Chapter 01 is explicit: a revisit trigger names an *observable condition*. "Things change" is a wish, not an instrument. The author will not re-open the note until an incident forces them to, which is exactly the failure the trigger exists to prevent.
- **Reading G5's three-provider mix (Portkey + Bedrock + OpenAI direct) as "obviously a composition."** The implicit-composition failure is specifically that the note does not *name* it. A composition that lives only in the heads of the three engineers who built it will be mis-remembered and mis-explained within a quarter.
- **Reading G4's composition as the two-gateway accident.** The difference is explicit naming — G4 names the composition, names the lint rule that prevents drift, and names the revisit trigger that would collapse it. This is the chapter's positive example, not the anti-pattern.
- **Reading G6's direct-to-provider realtime path as the "gateway that cannot proxy duplex" failure (failure 7).** The chapter-04 anti-pattern is specifically that the trade-off note *failed to flag the requirement*. G6 flags it, names the gap as the reason for the composition, and pins a revisit trigger — which is exactly the chapter-01 discipline. The failure would be shipping the same voice surface on G5's note, where realtime voice is nowhere to be found.

**Checkpoint:** `audit.md` has six entries covering G1–G6. Each entry either names at least one failure mode with its rubric number and offers the smallest fix, or says "clean" and walks the required-fields checklist that clears it.

## Step 6 — Write the summary

Open `summary.md` and produce a two-part artefact.

**Part 1 — the file × failure-mode matrix.** One row per file, columns for the seven failure modes (1–7). Mark cells with `x` (violates) or blank (clean). A clean row has no `x`s.

```markdown
| File | 1 no-note | 2 marketing-matrix | 3 two-gateway | 4 no-abstract | 5 hidden-cost | 6 residency-no-owner | 7 duplex-gap |
|------|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| G1   |   |   |   |   |   |   |   |
| G2   | x | x |   |   | x | x |   |
| G3   |   |   |   |   |   |   |   |
| G4   |   |   |   |   |   |   |   |
| G5   | x | x | x |   |   | x |   |
| G6   |   |   |   |   |   |   |   |
```

(Your matrix should match the reference unless you spotted something extra — it is fine to be stricter; the drill is about not being more permissive.)

**Part 2 — the honest paragraph.** One short paragraph (three to five sentences) answering: *which of the seven failure modes were you most tempted to let slide, and what argument did you have to overrule?* Example shape, in your own words:

> "G5's all-`High` matrix was the easiest to let slide — the author clearly spent time on the Portkey + Bedrock + OpenAI direct composition, the surface is plausibly described, and the gap read as 'they'll calibrate the cells next week.' What I had to remind myself is that the matrix *is* the artefact — if every cell is `High`, the note has not ranked the shapes against this surface, which is the chapter-01 discipline. The composition itself is also unnamed — a three-path setup is a composition whether the note labels it or not, and the implicit-composition failure is specifically that the author believed they only picked one gateway."

That paragraph is the reflex the drill cements. The failure mode you are tempted to forgive is the one that ships to production.

## Checkpoint (lab-level)

You are done when all of the following hold:

1. `audit.md` has six entries covering G1–G6. Each entry either names at least one failure mode with its rubric number and offers the smallest fix, or says "clean" and walks the required-fields checklist that clears it.
2. The clean file(s) you picked are a subset of the reference set (G1, G3, G4, G6).
3. `summary.md` has the file × failure-mode matrix and the honest paragraph.
4. You did not read the reference section before writing your audit.

If all four hold, you have the reflex chapter 01 asks for: *reading a gateway-decision note the way a reviewer will — not as "here's what the author meant," but as "here is the note, here is the pick it claims to defend, and here is the pick it would actually fail to defend if a peer asked why we didn't go with X six months from now."*

## Common failure modes to watch in your own run

- **Forgiving an all-`High` matrix because "the author is new."** The matrix is the artefact; a note that does not rank the shapes against the surface has not produced a decision note. This is the chapter's single-biggest "note that exists in name only" shape.
- **Reading "if things change" as a revisit trigger.** The revisit trigger is a load-bearing field, and "things change" is the chapter-01 anti-pattern verbatim. A trigger has to be observable — a specific QPS threshold, a specific residency change, a specific model-availability change, a specific cost breach.
- **Letting an implicit composition stand because "the author must know about it."** A multi-gateway setup that is not named in the note is the two-gateway accident — regardless of whether the author knows it is there, the next person reviewing the surface will not.
- **Accepting "self-hosted for residency" as a residency line.** The residency line is a sign-off, not a slogan — a named privacy-engineer or data-security-engineer owner (ideally with a ticket) is what makes the line audit-grade.
- **Missing the duplex gap when the surface needs realtime voice.** If the roadmap carries realtime voice or any WebSocket / WebRTC / duplex HTTP/2 surface, the trade-off note has to flag it at pick time; LiteLLM / OpenRouter / Portkey vary in duplex support and a gateway chosen without checking will have to be re-chosen under fire.
