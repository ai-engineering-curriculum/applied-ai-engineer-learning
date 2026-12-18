# lab-02: Routing-Decision Log Triage Drill

**Estimated effort:** 45–60 minutes
**Covers:** [chapter 02 — Classifier-Gated Routing, Quality Gates, and Provider-Outage Fallback](../02-classifier-gated-routing-and-fallback.md), §"Axis 1 — Difficulty (classifier-gated) routing," §"Axis 2 — Quality gates," §"Axis 3 — Provider-outage fallback," §"Composing the three axes: the routing state machine," §"The retry-loop-that-ate-the-budget," and §"Anti-patterns."

## Objective

Build the reflex of reading a **routing-decision log** (the per-request log the chapter prescribes — route, attempts, provider, gate result, escalation, final outcome) and deciding, in under five minutes per log, *which of the three routing axes the failure sits on* (axis 1: difficulty / classifier; axis 2: quality gate / escalation; axis 3: provider-outage / fallback) and which chapter-02 anti-pattern it maps to. You will triage a pack of eight routing-decision log entries drawn from incidents of the shape real teams ship, label each against the chapter-02 axis + anti-pattern taxonomy, and write the smallest fix per log.

This is the pre-implementation drill underneath [exercise-02](../exercises/exercise-02-classifier-gated-routing-and-fall-back.md). The exercise asks you to ship a router end-to-end; this lab isolates the reflex you need before you can debug someone else's router incident with confidence — reading a decision log and immediately naming which axis, which gate, which breaker, and which anti-pattern produced it.

## Prerequisites

- You have read [chapter 02](../02-classifier-gated-routing-and-fallback.md) in full, especially §"Three axes hiding under one word," §"The classifier's schema" + §"The route table" + §"Metrics that make a router honest," §"Four common gate shapes" + §"The retry-loop-that-ate-the-budget," §"The circuit-breaker skeleton" + §"The commensurable-fallback discipline," §"Composing the three axes," and §"Anti-patterns."
- You do **not** need a router, a provider account, or any runtime for this lab — the deliverable is a Markdown memo. ~45–60 minutes of reading and writing.

## Expected outputs

- A directory `~/mod-108-lab-02/` with:
  - `triage.md` — one entry per log, naming (a) the axis the failure sits on, (b) the chapter-02 anti-pattern it maps to, (c) the smallest fix.
  - `summary.md` — a short closing table (log × axis × anti-pattern) and a one-paragraph note on *which two logs were hardest to tell apart, and what cue decided it*.

## Step 1 — Create the workspace

```bash
mkdir -p ~/mod-108-lab-02
cd ~/mod-108-lab-02
```

**Checkpoint:** `~/mod-108-lab-02` exists and is your working directory.

## Step 2 — Fix the rubric

Before you read any logs, write the rubric in a scratch file.

**The three axes to classify each log against** (chapter 02 §"Three axes hiding under one word"):

- **Axis 1 — Difficulty (classifier-gated) routing.** The failure is at the *pick-the-tier* stage: the classifier mis-routed, the classifier's own cost ate the savings, the route table pointed at an alias, or the static-heuristic / learned policy picked the wrong bucket. Signals: a `cheap`-routed request escalated with gate-pass (it was fine on `mid`); a `frontier`-routed chit-chat; classifier latency / cost > a few percent of the primary call.
- **Axis 2 — Quality gates.** The failure is at the *was-the-answer-good-enough* stage: a gate fires, triggers an escalation, and either loops without a cap, or escalates when it should not. Signals: `escalated: true`, `max_escalations` either missing or raised, structured-output validation failing on malformed JSON, judge-check threshold changed mid-incident.
- **Axis 3 — Provider-outage fallback.** The failure is at the *the-provider-is-not-serving-us* stage: the provider times out, 429s, 503s, or returns a different shape; the router falls back to another provider. Signals: multiple `attempts` entries on the same route; circuit breaker open / half-open transitions; fallback that returns a different tool-call or finish-reason shape.

**The seven chapter-02 anti-patterns to map each log to** (numbered 1–7 so you can label the triage rows):

1. **The router that is one `try/except`.** All fallback is `try: primary. except: secondary.` No circuit breaker, no timeout, no telemetry, no per-route policy. The log shape: a single attempt, no latency bound, no breaker state. (Chapter 02 §"Anti-patterns" — "The router that is one `try/except`.")
2. **The classifier that is the same model as the frontier.** The classifier span costs ≥ 20% of the primary call it was supposed to save. The log shape: a `classify` step with the same model ID as the `frontier` route's primary; a `classify.cost_usd` that is a non-trivial fraction of the final `cost_usd`. (Chapter 02 §"Axis 1" and §"Anti-patterns" — "The classifier that is the same model as the frontier.")
3. **The escalation loop with no cap.** A misconfigured gate escalates every call; or `max_escalations` is raised to 3 / 5 / unbounded so a cascade runs for hours. The log shape: `escalated: true` with 3+ `tier` transitions on a single request; no `max_escalations` field in the route config; a population escalation rate > 25%. (Chapter 02 §"The retry-loop-that-ate-the-budget" and §"Anti-patterns" — "The escalation loop with no cap.")
4. **The fallback that returns different shape.** The primary returns one tool-call / finish-reason / content envelope; the fallback returns a different shape and downstream code breaks. The log shape: `final_provider` ≠ primary, `tool_calls` field present on one attempt and `content.tool_use` block present on another, or `finish_reason` / `stop_reason` mismatch. (Chapter 02 §"The commensurable-fallback discipline" and §"Anti-patterns" — "The fallback that returns different shape." The chapter-05 contract-test discipline is the specific fix.)
5. **The "temperature=0" reliability fantasy.** The router claims deterministic behaviour by pinning `temperature=0`; an incident shows cross-provider output divergence on identical inputs; the response team invokes "we set temperature=0" as if that pins shape. The log shape: a `router.config.temperature=0` claim in the metadata; a cross-provider diff in `final_content` or `tool_calls.arguments` across two runs of the same fixture. (Chapter 02 §"Anti-patterns" — "The 'temperature=0' reliability fantasy.")
6. **The router with no dashboard.** The log shape: no span attributes for `route.chosen_route` / `route.chosen_provider` / `route.escalated_from` / `route.quality_gate_result`. The symptom is "nobody knows why the bill moved" — not a specific per-request failure but a shape-of-logging failure. (Chapter 02 §"Metrics that make a router honest" and §"Anti-patterns" — "The router with no dashboard.")
7. **Axis-conflation — escalation and fallback mixed in the same field.** The log shape: a single `retried: true` / `attempts > 1` flag that does not distinguish escalation (axis 2 — tier change on quality-gate fail) from fallback (axis 3 — provider change on outage). The symptom is that a provider outage reads as a "the router got busy" event, and a gate-firing-every-call reads as "fallbacks are high today," and nobody can tell them apart. (Chapter 02 §"Composing the three axes: the routing state machine" — "The state machine deliberately keeps escalation (axis 2) separate from fallback (axis 3)." The retry-loop-that-ate-the-budget incident is the canonical example.)

A log is clean only when (a) the request succeeded, (b) the axes are distinguishable from the fields, and (c) none of the anti-patterns applies. Clean is a valid verdict — some logs in the pack are clean, and calling a clean log clean is part of the drill.

## Step 3 — Read the eight routing-decision logs

Paste the following into `logs.md` in your workspace. Each log is drawn from the shape chapter 02's §"The routing-decision log" prescribes — attempts preserved, escalation and fallback distinct fields, quality-gate result named. Some logs are clean (control cases); most carry one or more of the failure modes above.

Treat each log as the summary a router dashboard would show when an on-call engineer clicks the request ID.

```yaml
# L1 — request req_000a
route: text.mid
classify:
  model: openai/gpt-4o-mini-2024-07-18
  category: factual_short
  confidence: 0.92
  latency_ms: 85
  cost_usd: 0.00012
attempts:
  - provider: openai
    model: gpt-4o-2024-08-06
    outcome: success
    latency_ms: 740
    cost_usd: 0.004
quality_gate:
  name: structured_output
  result: pass
escalated: false
final_provider: openai
final_model: gpt-4o-2024-08-06
route_config:
  max_p95_ms: 4000
  max_cost_per_call_usd: 0.02
  max_escalations: 1
```

```yaml
# L2 — request req_000b
route: text.frontier
classify:
  model: anthropic/claude-opus-4-20250514
  category: reasoning_multi_step
  confidence: 0.81
  latency_ms: 1180
  cost_usd: 0.049
attempts:
  - provider: anthropic
    model: claude-opus-4-20250514
    outcome: success
    latency_ms: 4100
    cost_usd: 0.21
quality_gate:
  name: judge_check
  result: pass
escalated: false
final_provider: anthropic
final_model: claude-opus-4-20250514
route_config:
  max_p95_ms: 15000
  max_cost_per_call_usd: 0.20
  max_escalations: 1
```

```yaml
# L3 — request req_000c
route: text.mid
classify:
  model: openai/gpt-4o-mini-2024-07-18
  category: reasoning_multi_step
  confidence: 0.66
  latency_ms: 90
  cost_usd: 0.00009
attempts:
  - provider: openai
    model: gpt-4o-2024-08-06
    outcome: success
    latency_ms: 880
    cost_usd: 0.006
quality_gate:
  name: structured_output
  result: fail
  reason: "json.schema.violation: expected 'items' array; got string"
  on_fail: escalate_to=text.frontier
  escalations_remaining: 0
  (gate was configured with max_escalations: 1)
  - provider: anthropic
    model: claude-opus-4-20250514
    outcome: success
    latency_ms: 3900
    cost_usd: 0.19
    (second gate run — pass)
escalated: true
escalated_from: text.mid
final_provider: anthropic
final_model: claude-opus-4-20250514
final_cost_usd: 0.19603
route_config:
  text.mid.max_cost_per_call_usd: 0.02
  text.frontier.max_cost_per_call_usd: 0.20
  text.mid.max_escalations: 1
notes:
  - "Request's total spend exceeded text.mid.max_cost_per_call_usd by 10x
     but did not exceed text.frontier.max_cost_per_call_usd."
```

```yaml
# L4 — request req_000d
route: text.frontier
# NO classify step emitted
attempts:
  - provider: openai
    model: gpt-4o
    outcome: success
    latency_ms: 2950
    cost_usd: 0.08
quality_gate: null   # no gate configured on this route
escalated: false
final_provider: openai
final_model: gpt-4o
notes:
  - "Routed via direct call — no router middleware on this feature path."
  - "No span attributes; cost estimate from provider usage response only."
```

```yaml
# L5 — request req_000e
route: text.mid
classify:
  model: anthropic/claude-opus-4-20250514
  category: creative_long_form
  confidence: 0.74
  latency_ms: 1420
  cost_usd: 0.038
attempts:
  - provider: anthropic
    model: claude-sonnet-4-20250514
    outcome: success
    latency_ms: 2100
    cost_usd: 0.012
quality_gate:
  name: judge_check
  model: anthropic/claude-opus-4-20250514
  result: pass
  cost_usd: 0.021
escalated: false
final_provider: anthropic
final_model: claude-sonnet-4-20250514
final_cost_usd: 0.071
route_config:
  max_p95_ms: 4000
  max_cost_per_call_usd: 0.02
```

```yaml
# L6 — request req_000f
route: text.mid
classify:
  model: openai/gpt-4o-mini-2024-07-18
  category: tool_heavy
  confidence: 0.88
  latency_ms: 95
  cost_usd: 0.00011
attempts:
  - provider: openai
    model: gpt-4o-2024-08-06
    outcome: timeout
    latency_ms: 8000
    cost_usd: 0.0
    breaker_state_before: closed
  - provider: anthropic
    model: claude-sonnet-4-20250514
    outcome: success
    latency_ms: 1150
    cost_usd: 0.009
    breaker_state_before: closed
quality_gate:
  name: structured_output
  result: pass
escalated: false
final_provider: anthropic
final_model: claude-sonnet-4-20250514
final_cost_usd: 0.00911
route_config:
  max_p95_ms: 4000
  max_cost_per_call_usd: 0.02
  max_escalations: 1
  breaker:
    failure_window_sec: 60
    threshold: 5
    open_duration_sec: 30
attempts_notes:
  - "Response shape normalised: OpenAI tool_calls → Anthropic tool_use → OpenAI shape
    at the gateway seam (contract-tested; see contract/goldens/tool-call/*.golden.yaml
    dated 2026-10-28)."
```

```yaml
# L7 — request req_000g
route: text.mid
classify:
  model: openai/gpt-4o-mini-2024-07-18
  category: reasoning_multi_step
  confidence: 0.71
  latency_ms: 90
  cost_usd: 0.00009
attempts:
  - provider: openai
    model: gpt-4o-2024-08-06
    outcome: success
    latency_ms: 820
    cost_usd: 0.006
quality_gate:
  name: judge_check
  model: anthropic/claude-haiku-4-20250514
  result: fail
  score: 0.71
  threshold: 0.75
  on_fail: escalate_to=text.frontier
  escalations_remaining: 2
  (gate max_escalations: 3, raised from 1 three weeks ago in PR #812
   — "give the agent more room on hard questions")
  - provider: anthropic
    model: claude-opus-4-20250514
    outcome: success
    latency_ms: 4200
    cost_usd: 0.19
    quality_gate:
      name: judge_check
      result: fail
      score: 0.72
      threshold: 0.75
      escalations_remaining: 1
  - provider: openai
    model: gpt-4-turbo-2024-04-09
    outcome: success
    latency_ms: 5500
    cost_usd: 0.24
    quality_gate:
      name: judge_check
      result: pass
      score: 0.78
escalated: true
escalated_from: text.mid
final_provider: openai
final_model: gpt-4-turbo-2024-04-09
final_cost_usd: 0.4361
population_escalation_rate_last_hour: 0.48
```

```yaml
# L8 — request req_000h
route: text.frontier
classify:
  model: openai/gpt-4o-mini-2024-07-18
  category: reasoning_multi_step
  confidence: 0.86
  latency_ms: 85
  cost_usd: 0.00012
attempts:
  - provider: anthropic
    model: claude-opus-4-20250514
    outcome: 500_error
    latency_ms: 2200
    cost_usd: 0.0
  - provider: openai
    model: gpt-4o-2024-08-06
    outcome: success
    latency_ms: 2900
    cost_usd: 0.09
    response:
      tool_calls:
        - id: call_01
          type: function
          function:
            name: issue_refund
            arguments: '{"order_id":"ORD-882","amount_cents":4200}'
quality_gate:
  name: structured_output
  result: pass
escalated: false
final_provider: openai
final_model: gpt-4o-2024-08-06
notes:
  - "Primary (Anthropic) response shape for tool-use: content array with type=tool_use
    blocks. Fallback (OpenAI) shape: tool_calls array with function.arguments as a
    JSON string."
  - "Downstream tool-dispatcher expects the OpenAI shape; the Anthropic shape path
    has not been exercised against the dispatcher since this route was added."
  - "Request succeeded because the primary 500'd before emitting content — the
    shape divergence has never actually hit the dispatcher. No contract test
    exercises the Anthropic path."
router_config_claim:
  temperature: 0
  claim: "cross-provider shape is pinned by temperature=0"
```

**Checkpoint:** `logs.md` contains the eight logs above, each labelled `L1`..`L8`.

## Step 3b — Pick the clean ones first

Before triaging for failures, identify the logs that *do not* violate any anti-pattern and whose fields are all legible. This is deliberate: if you cannot pick the clean ones, your rubric is giving false positives, and that is the most expensive kind of triage.

Jot your guess in `triage.md` as a one-line answer ("Clean: Ln, Ln.") before you write any per-log entries.

## Step 4 — Write the triage

Open `triage.md`. For each of the eight logs, write an entry in this shape:

```markdown
### L1 — req_000a (text.mid, factual_short)

**Axis:** none (success path).

**Anti-pattern:** none.

**Diagnosis:** clean. Classifier is a cheap tier (`gpt-4o-mini`), category matches route,
single attempt on the primary, gate passed, no escalation, no fallback. The route
config has `max_escalations: 1` and a cost cap below the final cost — the request is
within the SLO. Successful-request logs are supposed to be boring; this one is.
```

Three rules for your entries:

- **Name the axis by number** (1 difficulty, 2 quality-gate, 3 outage, or `none`). Some logs sit on more than one axis — label the primary.
- **Name each anti-pattern by number** (1–7 from the rubric above).
- **The smallest fix is a sentence.** If your fix is a redesign memo, you are rebuilding the router, not triaging the log.

For the clean logs, say so explicitly — do not leave the entry blank. Note any *polish* (e.g. a normalisation note that should be contract-tested, a confidence score worth monitoring) rather than inflating the clean log into a failure.

Write entries for L1 through L8 before you compare with the reference.

## Step 5 — Check your triage against the reference

After your triage is written, compare against the reference. Do **not** read this before step 4 — the drill fails if you reverse-engineer the answers.

<details>
<summary>Reference triage</summary>

- **L1 — req_000a.** Clean. Factual-short request routed to `text.mid`, classifier is a cheap `-mini` tier (~0.0001 USD, 85ms — well under the chapter's "classifier cost ≥ 20% of primary" threshold), single attempt, gate pass, no escalation, no fallback. Route config carries `max_escalations: 1` and a cost cap. Nothing to fix.

- **L2 — req_000b.** Anti-pattern **2** (classifier is the frontier). The `classify` step uses `claude-opus-4` — the same model as the `text.frontier` primary — at a cost of 0.049 USD and 1.18 seconds. The downstream primary cost was 0.21 USD; classifier cost is ~23% of primary and classifier latency is a user-visible second. This is the exact chapter-02 anti-pattern "The classifier that is the same model as the frontier" — and it is the kind of anti-pattern that is easy to miss because the request succeeded on the first attempt. **Fix:** replace the classifier with a `-mini` / `-haiku` / `-flash` tier (or a distilled encoder, or Shape 1a static heuristic for the easy buckets). Chapter 02's rule: the classifier is a cheap gate on the expensive call, not an equivalent call made twice.

- **L3 — req_000c.** Clean (as a routing event), though worth noting as a **polish**: the structured-output gate caught a schema violation on the `text.mid` primary and escalated to `text.frontier`; `max_escalations: 1` was honoured (escalations_remaining went to 0); the second gate run passed. The request's total spend exceeded `text.mid.max_cost_per_call_usd` by 10x — the "notes" entry calls this out explicitly, which is the chapter's cost-SLO discipline at the route level (a `cheap`/`mid` call that ended up at frontier prices is a route-level event, not a silent absorption). *Polish:* the cost-SLO breach should fire a first-class alert, not just a log note; chapter 02 is explicit that this is where cost SLOs should fire. Also worth noting: axis 2 (quality gate) was invoked for a *legitimate* reason (actual schema violation), not a loop — distinguishing this from L7 is part of the drill.

- **L4 — req_000d.** Anti-patterns **1** (router that is one `try/except` — no classifier step, no gate configured, no breaker state, no span attributes; the "routed via direct call — no router middleware on this feature path" note is the specific symptom) and **6** (router with no dashboard — "no span attributes; cost estimate from provider usage response only" means `route.chosen_route` / `route.chosen_provider` / `route.escalated_from` / `route.quality_gate_result` are all absent). This is feature code that calls OpenAI directly without going through the router at all — the router has been bypassed. **Fix:** route this feature through the router; the lint rule from chapter 01 (`grep` for provider names in `src/features/` should return zero) is the specific gate. Without it, the feature is both outside the gateway (no fallback, no retries, no telemetry) and outside the route table (model name hard-coded in feature code).

- **L5 — req_000e.** Anti-pattern **2** (classifier is the frontier — `claude-opus-4` classifying at 0.038 USD / 1.42s before a `claude-sonnet-4` primary at 0.012 USD) *and* a close relative to the "gate's own cost is in the accounting" discipline from chapter 02 §"Axis 2" — the judge-check gate itself costs 0.021 USD (also `claude-opus-4`), so the total spend on this request is 0.071 USD, of which roughly 83% is classifier + gate overhead rather than primary call. The route's cost cap is 0.02 USD and the total 0.071 USD breached it by 3.5x. **Fix:** cheap classifier (as L2), *and* audit the judge-check gate's model — chapter 02 is explicit that the gate's own cost is in the accounting and a judge that costs 30% of the primary call had better save more than 30% of primary-cost failures; here the judge costs *175%* of the primary call. Switch the judge to a `-haiku` / `-flash` tier (or to a schema-validation / rules-layer check where the property being judged is structural).

- **L6 — req_000f.** Clean. OpenAI primary timed out at 8s (hard timeout greater than the route's `max_p95_ms: 4000` — the chapter's "timeout at 2x SLO" discipline, so a marginally-slow request does not fire the breaker on every call); the circuit-breaker record is captured with the state before each attempt; fallback to Anthropic succeeded in 1.15s; the response was shape-normalised via a contract-tested normaliser (chapter 05's contract test is pinned with a dated golden). This is the **positive example** of a provider-outage fallback — commensurable shape (contract-tested), typed breaker state, hard timeout, and a successful fallback. Polish: a reviewer should confirm the dated golden file still exists and matches the production shape (chapter 05 §"Golden traces per provider" is the specific discipline). Also: the request is axis-3 (provider-outage fallback), *not* axis-2 (quality-gate escalation) — `escalated: false` is correct, `final_provider` ≠ primary is the fallback shape. L6's distinction from L3 is the specific state-machine separation the chapter prescribes.

- **L7 — req_000g.** Anti-patterns **3** (escalation loop with no cap — `max_escalations` raised from 1 to 3, three tiers hit on a single request, final cost 0.4361 USD on a route whose primary cost cap is 0.02 USD) *and* **7** (axis conflation — the log mixes "the gate failed, so we escalated" (axis 2) with "the gate failed again, so we escalated to a *fourth* provider" (which crosses into axis-3-ish territory even though every attempt was a success on its own provider — the field is one `escalated: true` flag that does not distinguish the two tier-changes). Critically: `population_escalation_rate_last_hour: 0.48` means nearly half of all requests on this route are escalating — the signature of the retry-loop-that-ate-the-budget incident chapter 02 names explicitly. The judge-check threshold at 0.75 is firing on calls that score 0.71 / 0.72 — a calibration problem on the judge, not a quality problem on the primary. **Fix:** drop `max_escalations` back to 1 (hard cap); investigate the judge's threshold calibration against a labelled eval set before any further threshold tune; alert on the population escalation-rate-by-route metric (chapter 02 §"Metrics that make a router honest") so this does not run for hours before someone notices. The PR that raised `max_escalations` three weeks ago is the specific revert target.

- **L8 — req_000h.** Anti-patterns **4** (fallback that returns different shape — Anthropic primary returns `content: [{type: "tool_use", id, name, input}]` blocks; OpenAI fallback returns `tool_calls: [{id, type, function: {name, arguments}}]`; the downstream dispatcher expects the OpenAI shape, and the Anthropic path has never been exercised against it — the note calls this out) *and* **5** (temperature=0 reliability fantasy — `router_config_claim.temperature: 0` with the claim "cross-provider shape is pinned by temperature=0"; chapter 02 is explicit that temperature=0 does not pin shape across providers; the shape divergence here would surface the moment the Anthropic primary succeeds instead of 500-ing). The request *succeeded* only because the Anthropic primary 500'd before emitting any tool-use blocks — the dispatcher never saw the Anthropic shape. This is a time bomb: the next successful Anthropic call with a tool-use emission crashes the dispatcher. **Fix:** write a contract test (chapter 05) that runs the tool-use fixture against both providers and asserts the normalised downstream shape; add the gateway-seam normaliser that transforms Anthropic's `tool_use` blocks into the dispatcher's expected shape (or vice-versa); remove the `router_config_claim.temperature=0` metadata — temperature=0 is a decoding parameter, not a shape contract.

Clean set: **L1, L3 (with polish), L6.** (Three of eight. L4, L5, L7, L8 all have hard anti-patterns; L2 looks clean on the "did the request succeed" axis but fails the classifier-cost discipline; L3 is a legitimate escalation that honoured the cap — the polish is the cost-SLO alert, not a fix to the escalation itself.)

</details>

If your triage misses any item on the reference, the gap is the reflex to work on. The common ones:

- **Reading L2 as clean because the request succeeded.** The classifier-is-the-frontier failure is invisible on the "did the request succeed" axis. The signal is the ratio of `classify.cost_usd` to the final call's `cost_usd` and the classifier model ID — a frontier model used as classifier is the specific anti-pattern, regardless of whether the downstream request worked.
- **Reading L3 as a failure because the cost exceeded the route cap.** The cost-cap breach is a real signal, but the *routing event* was correct — the gate fired on a schema violation (axis 2, legitimate reason), `max_escalations` was honoured (capped at 1), the request succeeded. The polish is the *alert* on the cost-SLO breach; the routing itself was not the failure.
- **Reading L6 as a failure because the fallback fired.** A provider-outage fallback firing is the router doing its job — the failure mode is when the fallback either (a) does not fire when the provider is unavailable (the `try/except` without a breaker) or (b) returns a different shape from the primary (L8). L6 did both correctly.
- **Reading L7 as axis 3 (provider outage) because three providers were called.** The giveaway is that *every* attempt succeeded on its own provider — there was no outage. The escalations were triggered by the judge's threshold failing on each tier. This is axis 2 (quality gate) with an unbounded cap, not axis 3. Chapter 02's state-machine separation is specifically designed so this distinction is legible at the field level.
- **Reading L8 as clean because the request succeeded.** The success is accidental — the primary 500'd before emitting content, so the shape divergence never hit the dispatcher. The next successful Anthropic call with tool-use emissions crashes the dispatcher. The temperature=0 "reliability" claim in the metadata is the on-ramp to misreading this log; chapter 02 is explicit that temperature=0 does not pin shape across providers.

**Checkpoint:** `triage.md` has eight entries covering L1–L8. Each entry names the axis, names the anti-patterns by number, and offers the smallest fix in one sentence.

## Step 6 — Write the summary

Open `summary.md` and produce a two-part artefact.

**Part 1 — the log × axis × anti-pattern matrix.** One row per log, columns for the three axes and the seven anti-patterns. Mark cells with `x`; mark the axis with the primary axis the failure sits on.

```markdown
| Log | Axis | 1 try/except | 2 classifier-frontier | 3 unbounded-cap | 4 shape-divergent | 5 temp=0-fantasy | 6 no-dashboard | 7 axis-conflation |
|-----|:----:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| L1  | none |   |   |   |   |   |   |   |
| L2  |  1   |   | x |   |   |   |   |   |
| L3  | 2 (legit) |   |   |   |   |   |   |   |
| L4  | none |x|   |   |   |   | x |   |
| L5  |  1   |   | x |   |   |   |   |   |
| L6  |  3   |   |   |   |   |   |   |   |
| L7  |  2   |   |   | x |   |   |   | x |
| L8  |  3   |   |   |   | x | x |   |   |
```

(Your matrix should match the reference unless you spotted something extra — it is fine to be stricter; the drill is about not being more permissive.)

**Part 2 — the honest paragraph.** One short paragraph (three to five sentences) answering: *which two logs were hardest to tell apart, and what cue decided it?* Example shape, in your own words:

> "L3 and L7 were hardest to tell apart — both show an escalation that fired, both ended up on a higher tier, both cost more than the primary route's cap. The cue that decided it was `max_escalations` and the population escalation rate: L3's escalation fired on a legitimate schema violation and the cap stopped at 1, so the event is a correctly-handled gate miss; L7's escalation fired three times with the cap raised to 3, the population escalation rate is 48%, and the judge threshold is firing on calls that are just-below the bar — that is the retry-loop-that-ate-the-budget incident in miniature. The shared surface fact (an escalation happened) is not the signal; the shape of the escalation is."

That paragraph is the reflex the drill cements. Two logs that look the same on the outcome field can be a clean event and an unbounded cascade; the chapter-02 fields are specifically designed so the distinction shows.

## Checkpoint (lab-level)

You are done when all of the following hold:

1. `triage.md` has eight entries covering L1–L8. Each entry names the axis, names the anti-patterns by number, and offers the smallest fix.
2. The clean set you picked is a subset of the reference set (L1, L3 with polish, L6).
3. `summary.md` has the log × axis × anti-pattern matrix and the honest paragraph.
4. You did not read the reference section before writing your triage.

If all four hold, you have the reflex chapter 02 asks for: *reading a routing-decision log the way an on-call engineer will — not as "did the request succeed," but as "which axis fired, which gate / breaker caught it, which anti-pattern explains it, and where in the route table is the smallest fix."*

## Common failure modes to watch in your own run

- **Confusing escalation (axis 2) with fallback (axis 3).** The state-machine separation in §"Composing the three axes" is the specific discipline — axis 2 changes the tier because the answer was bad; axis 3 changes the provider within a tier because the provider was unavailable. A log that mixes them in a single `retried: true` flag is anti-pattern 7.
- **Letting a classifier at ~20% of primary cost slide because "it was accurate."** Accuracy is table stakes; the classifier's cost ratio is the gating property. A frontier-class classifier for every request gives up the cost savings the classifier exists to produce.
- **Reading `max_escalations: 3` as "the team was being thoughtful."** Chapter 02 is explicit: `max_escalations: 1` is the default, and raising it should be a specific route's decision with the cost math reviewed. A raised cap without that review is anti-pattern 3.
- **Reading a successful fallback as proof the fallback works.** A fallback that succeeds on an outage because the primary 500'd *before emitting the structure that would break the dispatcher* is a time bomb. The contract test (chapter 05) is where the shape is actually verified.
- **Reading `temperature: 0` metadata as a shape guarantee.** Temperature is a decoding parameter; it does not pin cross-provider envelope, tool-call shape, or stop-reason enum. Treat the claim as anti-pattern 5 on sight.
