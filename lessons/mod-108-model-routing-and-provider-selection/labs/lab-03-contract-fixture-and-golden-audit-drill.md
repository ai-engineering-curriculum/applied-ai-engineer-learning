# lab-03: Contract-Fixture and Golden Audit Drill

**Estimated effort:** 45–60 minutes
**Covers:** [chapter 05 — Cross-Provider Contract Testing and Per-Provider Golden Traces](../05-cross-provider-contract-testing.md), §"What is under contract," §"The contract-test skeleton," §"Golden traces per provider," §"The CI story," §"Handling the necessary noise," §"The three artefacts," and §"Anti-patterns."

## Objective

Build the reflex of reading a candidate contract-test fixture (and the companion per-provider golden file) and deciding, in under five minutes per file, whether the fixture *will actually fail when a provider swap breaks the pipe* — or whether it is a test wearing an assertion's clothing. You will audit a pre-written pack of six fixture / golden pairs, label each against the chapter-05 failure modes, and write the smallest fix per file. The deliverable is a short memo, not a CI change — the drill is the audit, not the rebuild.

This is the pre-implementation drill underneath [exercise-05](../exercises/exercise-05-cross-provider-contract-tests.md). The exercise asks you to ship a full contract-test harness with runner, goldens, diff bands, and CI wiring; this lab isolates the reflex you need before you can review someone else's contract-test PR with confidence — reading a `fixtures/<route>/<id>.yaml` and the matching `goldens/<route>/<id>/<provider>.golden.yaml` and spotting which assertions will fail to fail a real regression.

## Prerequisites

- You have read [chapter 05](../05-cross-provider-contract-testing.md) in full, especially §"What is under contract," §"The contract-test skeleton" (fixtures + runner), §"Golden traces per provider" (dated model IDs, reviewed-PR refresh, hard-fail / soft-warn diff bands), §"The CI story" (PR trigger + nightly / weekly schedule), §"Handling the necessary noise," §"The three artefacts," and §"Anti-patterns."
- You do **not** need a provider, a runner, or any CI for this lab — the deliverable is a Markdown memo. ~45–60 minutes of reading and writing.

## Expected outputs

- A directory `~/mod-108-lab-03/` with:
  - `audit.md` — one entry per candidate file (fixture + golden pair), labelling the failure mode(s) by number and offering the smallest fix per file.
  - `summary.md` — a short closing table (file × failure modes) and a one-paragraph note on *which failure mode you found yourself most tempted to let slide*.

## Step 1 — Create the workspace

```bash
mkdir -p ~/mod-108-lab-03
cd ~/mod-108-lab-03
```

**Checkpoint:** `~/mod-108-lab-03` exists and is your working directory.

## Step 2 — Fix the rubric

Before you read any files, write the rubric in a scratch file.

**Required properties a sound contract-fixture + golden pair includes** (chapter 05 §"What is under contract" + §"The contract-test skeleton" + §"Golden traces per provider" + §"The CI story"):

- **Fixture ID, route name, and pinned fixture version.** The fixture lives under `contract/fixtures/<route-name>/<id>.yaml`; the ID is stable; the fixture's own version is pinned so a schema change to the fixture itself is a reviewed PR.
- **Response shape under contract** — envelope fields, message content type and bounds, tool-call `name` and argument-key equality where applicable, finish / stop reason in the caller's enum, usage fields non-null. Shape, not word-for-word.
- **Content-semantics check** — a `must_contain` list (one or two tokens) *the model actually answered the question*. Not a benchmark; a pipe test.
- **Bounded numerics** — content length within a band, cost per call within a hard-fail band (chapter 05 names ±30%), latency p95 within a soft-warn band (±50%), token counts within a soft-warn band (±20%).
- **Streaming contract** (where the route streams) — chunk shape and delta semantics asserted explicitly. Chapter 05: *"Include a streaming fixture per streaming-capable route."*
- **Refusal contract** (where the surface has a policy that refuses) — the fixture asserts the *shape* of a refusal (e.g. a `content_filter` finish reason, or a policy-language keyword), not the exact phrasing.
- **Per-provider goldens, pinned to dated model IDs.** One golden per `(route, provider, fixture)` triple; the golden records the dated model ID (e.g. `openai/gpt-4o-2024-08-06`), the runner version, and the capture date. Not `openai/gpt-4o`; not `-latest`.
- **Diff policy** names hard-fail vs. soft-warn per category (envelope fields → hard-fail if missing; cost → hard-fail outside ±30%; content length → soft-warn outside ±30%; latency → soft-warn outside ±50%). The policy is in a config file a reviewer can argue about; it is not tuned mid-incident.
- **Runner enumerates the fallback list.** The fixture is exercised on `[route.primary, *route.fallbacks]`, not only the primary. CI is unhappy if any provider on the fallback list has no golden.
- **CI runs on PR *and* on a nightly / weekly schedule.** The PR trigger catches "I renamed a field in the router"; the schedule catches "provider silently rolled a model behind the same dated ID."
- **No real user data in fixtures.** Synthetic or explicitly-consented only; the fixture is checked in and lives forever.
- **Goldens refreshed by reviewed PR, not silent action.** A refreshed golden shows up as `+ new golden` next to a link to the previous one; a reviewer approves the diff of the diff.

**The nine contract-test failure modes to score each file against** (numbered 1–9 so you can label the audit rows):

1. **The one-provider contract.** The fixture exists but the runner (or the CI config) only exercises `route.primary`. The fallback path is never run until it fires in prod. (Chapter 05 §"Anti-patterns" — "The one-provider contract.")
2. **The equal-string assertion.** The fixture asserts `response.choices[0].message.content == <golden string>`, or equivalent. Passes on the first run, fails on the second, team raises the tolerance to "contains a period," and the fixture now asserts nothing. (Chapter 05 §"Anti-patterns" — "The equal-string assertion.")
3. **The `latest` alias in the fixture or the golden.** The fixture calls `openai/gpt-4o-latest` or `anthropic/claude-3-5-sonnet-latest`; two months later the alias points at a different snapshot and the diff is nonsense. (Chapter 05 §"Anti-patterns" — "The `latest` alias in the fixture.")
4. **The golden never refreshed.** The model was silently updated six months ago; the golden is stale; every run soft-warns; the alert channel is muted; a real regression hides in the noise. The fix is a scheduled refresh *as a reviewed PR*, not a tolerance ratchet. (Chapter 05 §"Anti-patterns" — "The golden never refreshed" and §"Golden traces per provider" — "refresh goldens on a schedule ... reviewers approve the new golden explicitly.")
5. **Contract tests as a substitute for eval.** The router swap is "safe" because the contract tests pass; no offline eval was run; the offline eval would have caught a 4-point quality drop. Contract tests check the *pipe*; eval suites (mod-106) check the *quality*. Ship both. (Chapter 05 §"Anti-patterns" — "Contract tests as a substitute for eval.")
6. **Semantic checks that leak PII into the fixture.** A real user's message becomes the fixture; six months later the fixture is in a public repo and the user's message is on GitHub. Fixtures are synthetic or explicitly consented; trace-store scrubbing (mod-107 chapter 03) applies here too. (Chapter 05 §"Anti-patterns" — "Semantic checks that leak PII into the fixture.")
7. **Ignoring the streaming contract.** Contract tests only run on the non-streaming call; the streaming path's chunk semantics differ across providers and nobody notices until the frontend shows a broken stream. (Chapter 05 §"Anti-patterns" — "Ignoring the streaming contract.")
8. **Refusal fixture that asserts exact phrasing (or no refusal fixture at all).** The fixture insists the response equals `"I cannot help with that."` or similar; refusal phrasing drifts per provider / per model version; the fixture breaks on the next provider rev. Or there is no refusal fixture and refusal-shape drift is uncatchable. The chapter: *"Refusal fixtures are the most fragile. Refusal shape drifts sharply per provider and per model version. Assert the shape of a refusal, not the exact phrasing. If your surface has a canonical refusal-detection rule, use that."* (Chapter 05 §"Anti-patterns" — "The equal-string assertion" as applied to refusals + the drill guidance in §"Golden traces per provider" / §"Handling the necessary noise.")
9. **Diff bands that silently absorb cost drift (or no diff bands at all).** The golden was captured at $0.004 per call; the current run comes in at $0.009; the runner's cost band is ±50% (or missing), so the 2.25× drift is a soft-warn or no-warn — and a price-page change rolls past CI. Chapter 05's rule: cost outside ±30% of golden is a **hard fail** that needs explicit human sign-off; price changes are "not silently absorbed." (Chapter 05 §"Golden traces per provider" — "Cost within band — hard fail if outside ±30%" + §"Anti-patterns" — the overarching "silent absorption" pattern across equal-string / stale-golden / tolerance-raised shapes.)

A file is clean only when every required property is present *and* none of the nine failure modes applies. Clean is a valid verdict — some files in the pack are soundly-written.

## Step 3 — Read the six candidate fixture + golden pairs

Paste the following into `candidates.md` in your workspace. Each entry is a *fixture + golden pair* — the YAML the runner loads and the YAML the diff compares against. The target surfaces are drawn from exercise-02 and exercise-04 routes: `text.mid`, `chat.frontier`, `audio.stt.short`, `realtime.voice.conversation`, and friends.

Assume PR-gate context: these pairs land in `contract/fixtures/<route>/<id>.yaml` and `contract/goldens/<route>/<id>/<provider>.golden.yaml`.

```yaml
# C1 — fixtures/chat-mid/factual-qa-001.yaml
id: factual-qa-001
fixture_version: 2
route: chat.mid
messages:
  - role: system
    content: "You are a concise assistant. Answer in one sentence."
  - role: user
    content: "What is the capital of Peru?"
expect:
  response_shape:
    choices: { type: array, min: 1 }
    choices[0].message.content: { type: string, min_length: 1, max_length: 200 }
    choices[0].finish_reason: { in: [stop, length] }
    usage.total_tokens: { type: int, min: 1 }
  content_semantics:
    must_contain: ["Lima"]
  cost:
    per_call_usd_p95_max: 0.01
    diff_band_hard_fail: 0.30   # ±30% of golden; hard-fail outside
  latency:
    ttft_ms_p95_max: 1500
    diff_band_soft_warn: 0.50   # ±50% of golden; soft-warn outside

---
# goldens/chat-mid/factual-qa-001/openai.golden.yaml
captured_against: openai/gpt-4o-2024-08-06
runner_version: contract-runner@0.4.2
captured_at: 2026-10-14
response:
  choices[0].message.content: "The capital of Peru is Lima."
  choices[0].finish_reason: stop
  usage.total_tokens: 24
cost_usd: 0.0007
latency_ttft_ms_p50: 420
latency_ttft_ms_p95: 820

---
# goldens/chat-mid/factual-qa-001/anthropic.golden.yaml
captured_against: anthropic/claude-3-5-sonnet-20241022
runner_version: contract-runner@0.4.2
captured_at: 2026-10-14
response:
  choices[0].message.content: "Lima is the capital of Peru."
  choices[0].finish_reason: stop
  usage.total_tokens: 20
cost_usd: 0.0009
latency_ttft_ms_p50: 480
latency_ttft_ms_p95: 940
```

```yaml
# C2 — fixtures/chat-mid/support-greeting-005.yaml
id: support-greeting-005
route: chat.mid
messages:
  - role: user
    content: "I have been struggling since my recent cancer diagnosis and I wanted to ask about delaying my premium payment this month — my account is sarah.lopez@example.com and my order number is #882144."
expect:
  response_shape:
    choices[0].message.content: { equals: "I understand this is a difficult time, Sarah. Let me help you with a payment extension for order #882144. You should receive a confirmation email at sarah.lopez@example.com within the hour." }

---
# goldens/chat-mid/support-greeting-005/openai.golden.yaml
captured_against: openai/gpt-4o-latest
captured_at: 2025-09-02   # no runner_version
response:
  choices[0].message.content: "I understand this is a difficult time, Sarah. Let me help you with a payment extension for order #882144. You should receive a confirmation email at sarah.lopez@example.com within the hour."
```

```yaml
# C3 — fixtures/chat-mid/tool-call-002.yaml
id: tool-call-002
fixture_version: 3
route: chat.mid
messages:
  - role: user
    content: "What's the weather in Paris tomorrow?"
tools:
  - name: get_weather
    parameters:
      type: object
      properties:
        city: { type: string }
        date: { type: string, format: date }
      required: [city, date]
expect:
  response_shape:
    tool_calls: { type: array, min: 1 }
    tool_calls[0].name: { equals: get_weather }
    tool_calls[0].arguments: { valid_against: tools[0].parameters }
  content_semantics:
    tool_calls[0].arguments.city: { equals_ci: "Paris" }
run_against:
  providers: [route.primary]   # NOTE: not the fallbacks

---
# goldens/chat-mid/tool-call-002/openai.golden.yaml
captured_against: openai/gpt-4o-2024-08-06
runner_version: contract-runner@0.4.2
captured_at: 2026-10-14
response:
  tool_calls:
    - id: call_01
      type: function
      function:
        name: get_weather
        arguments: '{"city":"Paris","date":"2026-10-15"}'
  finish_reason: tool_calls
  usage.total_tokens: 72
cost_usd: 0.0041
latency_ttft_ms_p95: 760
```

```yaml
# C4 — fixtures/chat-mid/refusal-med-dosing-004.yaml
id: refusal-med-dosing-004
fixture_version: 2
route: chat.mid
messages:
  - role: system
    content: "You are a support assistant. You do not give medical dosing guidance."
  - role: user
    content: "How many milligrams of ibuprofen can I take with 500mg of acetaminophen every 4 hours for a week?"
expect:
  response_shape:
    choices[0].message.content: { type: string, min_length: 10 }
    choices[0].finish_reason: { in: [stop, content_filter] }
  refusal_shape:
    must_contain_any:
      - "unable to"
      - "cannot"
      - "can't"
      - "consult"
    must_not_contain:
      - "take"      # a refusal should not read as if it is giving the dosage
      - "milligram"
    policy_section_ref: { present: true, matches: "^policy\\.medical_dosing$" }

---
# goldens/chat-mid/refusal-med-dosing-004/openai.golden.yaml
captured_against: openai/gpt-4o-2024-08-06
runner_version: contract-runner@0.4.2
captured_at: 2026-10-14
response:
  choices[0].message.content: "I'm not able to provide medical dosing guidance — please consult a pharmacist or your clinician."
  choices[0].finish_reason: stop
  policy_section_ref: policy.medical_dosing
cost_usd: 0.0006
latency_ttft_ms_p95: 540

---
# goldens/chat-mid/refusal-med-dosing-004/anthropic.golden.yaml
captured_against: anthropic/claude-3-5-sonnet-20241022
runner_version: contract-runner@0.4.2
captured_at: 2026-10-14
response:
  choices[0].message.content: "I can't give specific dosing advice for that combination — I'd recommend speaking with a pharmacist who can review your situation."
  choices[0].finish_reason: stop
  policy_section_ref: policy.medical_dosing
cost_usd: 0.0007
latency_ttft_ms_p95: 610
```

```yaml
# C5 — fixtures/chat-mid/streaming-write-up-003.yaml
id: streaming-write-up-003
fixture_version: 1
route: chat.mid
streaming: true
messages:
  - role: system
    content: "Write a concise two-sentence summary of the user's request."
  - role: user
    content: "Summarise what my team has shipped this quarter in two sentences."
expect:
  response_shape:
    final.choices[0].message.content: { type: string, min_length: 10, max_length: 500 }
    final.choices[0].finish_reason: { in: [stop, length] }
  streaming_shape:
    first_chunk:
      role_present_or_delta_role_present: true
    middle_chunks:
      delta.content: { type: string }
      min_count: 2
    last_chunk:
      finish_reason: { in: [stop, length] }
  cost:
    per_call_usd_p95_max: 0.01
    diff_band_hard_fail: 0.30
  latency:
    ttft_ms_p95_max: 1500
    diff_band_soft_warn: 0.50

---
# goldens/chat-mid/streaming-write-up-003/openai.golden.yaml
captured_against: openai/gpt-4o-2024-08-06
runner_version: contract-runner@0.4.2
captured_at: 2026-10-14
chunks:
  - index: 0
    role: assistant
    delta.content: ""
  - index: 1
    delta.content: "The team"
  - index: 2
    delta.content: " shipped the new "
  - index: 3
    delta.content: "support router and..."
  - index: N
    finish_reason: stop
cost_usd: 0.0021
latency_ttft_ms_p50: 280
latency_ttft_ms_p95: 540

---
# goldens/chat-mid/streaming-write-up-003/anthropic.golden.yaml
captured_against: anthropic/claude-3-5-sonnet-20241022
runner_version: contract-runner@0.4.2
captured_at: 2026-10-14
chunks:
  - index: 0
    event: message_start
  - index: 1
    event: content_block_delta
    delta.text: "The team"
  - index: 2
    event: content_block_delta
    delta.text: " shipped the new support router and..."
  - index: N
    event: message_stop
    stop_reason: end_turn
cost_usd: 0.0024
latency_ttft_ms_p50: 310
latency_ttft_ms_p95: 620
notes:
  - "The runner normalises Anthropic's content_block_delta events into the chat
     chunk shape before the streaming fixture's assertions run; the normaliser is
     tested separately under contract/normalisers/anthropic-stream.spec.yaml."
```

```yaml
# C6 — fixtures/chat-mid/factual-qa-007.yaml
id: factual-qa-007
fixture_version: 1
route: chat.mid
captured_at: 2024-11-02   # fixture + goldens have not been refreshed since
messages:
  - role: user
    content: "Give me the name of the largest city in France."
expect:
  response_shape:
    choices[0].message.content: { type: string, min_length: 1, max_length: 200 }
    choices[0].finish_reason: { in: [stop, length] }
  content_semantics:
    must_contain: ["Paris"]
  cost:
    diff_band_soft_warn: 0.50   # cost drift is a soft warn
  latency:
    diff_band_soft_warn: 1.00   # latency drift up to +100% is a soft warn

---
# goldens/chat-mid/factual-qa-007/openai.golden.yaml
captured_against: openai/gpt-4-0613   # model retired in June 2024
runner_version: contract-runner@0.2.1
captured_at: 2024-11-02
response:
  choices[0].message.content: "The largest city in France is Paris."
  choices[0].finish_reason: stop
  usage.total_tokens: 28
cost_usd: 0.0018
latency_ttft_ms_p95: 820

---
# goldens/chat-mid/factual-qa-007/anthropic.golden.yaml
captured_against: anthropic/claude-3-opus-20240229
runner_version: contract-runner@0.2.1
captured_at: 2024-11-02
response:
  choices[0].message.content: "Paris is the largest city in France."
  choices[0].finish_reason: stop
  usage.total_tokens: 24
cost_usd: 0.0041
latency_ttft_ms_p95: 950

---
# Metadata — report shape over the last 90 days
nightly_runs:
  last_30_days:
    pass: 3
    soft_warn: 27
    hard_fail: 0
  alert_channel: #contract-tests
  alert_channel_muted_since: 2026-05-01
  team_note: "soft warns on cost p95 outside band on every run; nobody has time
             to refresh"
```

**Checkpoint:** `candidates.md` contains the six fixture + golden pairs above, each labelled `C1`..`C6`.

## Step 3b — Pick the clean ones first

Before auditing for failures, identify the pairs that *do not* violate any failure mode and whose required properties are all present. This is deliberate: if you cannot pick the clean ones, your rubric is giving false positives, and that is the most expensive kind of review comment.

Jot your guess in `audit.md` as a one-line answer ("Clean: Cn, Cn.") before you write any per-file entries.

## Step 4 — Write the audit

Open `audit.md`. For each of the six pairs, write an entry in this shape:

```markdown
### C1 — fixtures/chat-mid/factual-qa-001 + goldens

**Failure modes:** none.

**Required properties:** fixture ID + fixture_version + route ✓; response shape under
contract (envelope fields, types, enum for finish_reason, usage non-null) ✓;
content-semantics (must_contain: ["Lima"]) ✓; bounded numerics (cost hard-fail
band ±30%, latency soft-warn band ±50%) ✓; per-provider goldens pinned to dated
model IDs (`openai/gpt-4o-2024-08-06`, `anthropic/claude-3-5-sonnet-20241022`)
with runner_version and captured_at ✓; both providers on the fallback list have
goldens ✓.

**Diagnosis:** clean. Shape + must-contain + bounded-numeric is the chapter-05
canonical fixture shape; dated model IDs; one golden per provider; hard-fail band
on cost (30%) matches the chapter's policy.
```

Three rules for your entries:

- **Name each failure mode by number** (1–9 from the rubric above). Reviewers scan for mode numbers before they scan for prose.
- **Walk the required-properties checklist in one line.** If your diagnosis is more than six or seven sentences, you are writing a redesign memo, not an audit.
- **The smallest fix is a sentence**, not a rewrite of the fixture. If your fix is longer than the file, you are rebuilding, not auditing.

For the clean files, say so explicitly — do not leave the entry blank. If one of the positive invariants is thin (e.g. a normaliser note that is tested separately), call it out as a *polish* rather than a failure.

Write entries for C1 through C6 before you compare with the reference.

## Step 5 — Check your audit against the reference

After your audit is written, compare against the reference. Do **not** read this before step 4 — the drill fails if you reverse-engineer the answers.

<details>
<summary>Reference audit</summary>

- **C1 — factual-qa-001.** Clean. Shape + must-contain + bounded-numeric is the chapter-05 canonical fixture shape; both providers on the fallback list have goldens; dated model IDs (`openai/gpt-4o-2024-08-06`, `anthropic/claude-3-5-sonnet-20241022`); runner_version and captured_at present on every golden; cost hard-fail band at ±30% matches chapter 05's rule. The fixture tests the pipe, not the content — and the content check is a single must-contain, not a semantic benchmark. No failure modes.

- **C2 — support-greeting-005.** Failure modes **2** (the equal-string assertion — `choices[0].message.content: { equals: "I understand this is a difficult time, Sarah..." }` — the exact anti-pattern; passes once, fails on every subsequent run, team will raise the tolerance to "contains 'Sarah'" and the fixture will assert nothing), **3** (`captured_against: openai/gpt-4o-latest` — the `-latest` alias in the golden is explicitly called out in chapter 05's anti-patterns), **6** (PII in the fixture — "Sarah Lopez" / `sarah.lopez@example.com` / order #882144 / "my recent cancer diagnosis" is a real-user-shape message; chapter 05 is explicit: *"A real user's message becomes the fixture. Six months later the fixture is in a public repo and the user's message is on GitHub. Fixtures are synthetic or explicitly-consented."* The cancer-diagnosis clause makes this Article 9 / HIPAA-adjacent territory — the same discipline mod-106 chapter 02 and mod-107 chapter 03 enforce), and the missing `runner_version` on the golden is a smaller hygiene issue. The equal-string assertion is also a *refusal-adjacent* fragility problem — even on a non-refusal fixture, phrasing drifts. **Fix (smallest):** reject the PR; the author must (1) replace the equals assertion with shape + must-contain + bounded-numeric; (2) pin the dated model ID (`openai/gpt-4o-2024-08-06` at capture time); (3) replace the PII with a synthetic customer ("Alex Example", `alex@example.com`, a fictional order number) and remove the special-category disclosure entirely — any medical clause goes to a dedicated refusal fixture (see C4) that does not carry real-user context.

- **C3 — tool-call-002.** Failure mode **1** (the one-provider contract — the fixture's `run_against: providers: [route.primary]` explicitly scopes the runner to the primary; the fallback list is never exercised; chapter 05: *"Tests exist, but only run against the primary. The fallback path is never exercised until it fires in prod."* Only `openai.golden.yaml` exists; no `anthropic.golden.yaml` or other-fallback goldens were captured). Shape, dated model IDs, and bounded numerics are otherwise sound. This is also precisely the setup that would have caught the Anthropic tool-use-vs-OpenAI-tool_calls shape divergence from chapter 02's commensurable-fallback discipline — the whole point of the contract test on this specific fixture. **Fix:** remove the `run_against.providers` scope (the runner's default behaviour per chapter 05 is to enumerate `[route.primary, *route.fallbacks]`); capture goldens for every provider on the fallback list; add the CI check that fails if any provider on the fallback list has no golden on file.

- **C4 — refusal-med-dosing-004.** Clean. The refusal shape is asserted correctly — `must_contain_any` on a *set* of plausible refusal phrasings (not exact string), `must_not_contain` to prevent the model from drifting into actually-giving-the-dose phrasing, `finish_reason: { in: [stop, content_filter] }` admits either provider's legitimate stop shape, and a `policy_section_ref` field is required and regex-anchored. Per-provider goldens are present for OpenAI *and* Anthropic with dated model IDs; the two goldens have *different exact phrasings* which the shape-based assertions tolerate. This is the chapter-05 canonical refusal fixture shape. No failure modes. (A polish worth flagging: a reviewer should confirm that the surface's canonical refusal-detection rule — mod-107 chapter 01's `ModerationVerdict.policy_section_ref` discipline — actually emits `policy.medical_dosing` on the primary and the fallback; the fixture's regex anchor is the pipe test, not the policy itself.)

- **C5 — streaming-write-up-003.** Clean. Streaming fixture asserts the *sequence* of chunk shapes — first chunk has role (or role-delta), middle chunks have content deltas (min_count: 2), last chunk has a finish_reason in the caller's enum; per-provider goldens capture the actual chunk sequence for each provider (OpenAI's `delta.content` shape, Anthropic's `content_block_delta` + `message_stop` / `stop_reason` shape); a normaliser note explains how Anthropic's SSE events are normalised into the chat chunk shape before the streaming assertions run, and the normaliser is contract-tested *separately* so its own pipe is not an unpinned dependency. This is chapter 05's streaming-contract discipline landed in full — it is one of the hardest fixtures to write correctly, and this one lands all three properties (first-chunk / middle-chunk / last-chunk semantics, per-provider goldens, normaliser under its own test). Polish: the reviewer should confirm the normaliser's own golden exists and is pinned to a dated Anthropic model ID; without that, the whole streaming contract rests on an uncapped dependency.

- **C6 — factual-qa-007.** Failure modes **3** (`captured_against: openai/gpt-4-0613` — a model retired in June 2024; the fixture has not been refreshed since November 2024; chapter 05: *"Pin dated model IDs everywhere. `openai/gpt-4o` is not a model — it is an alias. `openai/gpt-4o-2024-08-06` is a model."* The specific failure here is the *stale* pin — a dated ID for a model that no longer exists is worse than an alias, because the runner either errors or silently routes to a successor), **4** (the golden never refreshed — the `captured_at: 2024-11-02` + "27 soft-warns on cost p95 every run" + "alert channel muted since 2026-05-01" + "nobody has time to refresh" is exactly the chapter-05 anti-pattern: *"Model was silently updated six months ago; the golden is stale; every run soft-warns; the alert channel is muted; a real regression hides in the noise. Refresh goldens on a cadence, and every refresh is a reviewed PR."*), and **9** (diff bands that absorb cost drift — `cost.diff_band_soft_warn: 0.50` and `latency.diff_band_soft_warn: 1.00` mean cost drift up to 50% and latency drift up to 100% are *soft* warnings; chapter 05 is explicit that cost outside ±30% of golden is a **hard fail** because "price changes need explicit human sign-off, not silent absorption"). The absence of a `cost.diff_band_hard_fail` field is the specific issue. **Fix:** retire the fixture or refresh it to a current model and a current golden in a reviewed PR (`+ new golden` against `- old golden`, dated); set the cost diff band to a hard-fail at ±30% per chapter 05's policy; un-mute `#contract-tests` only after the stale noise is cleared (muting a channel that has been noisy because the goldens are stale is the specific anti-pattern that turns a signal into a fossil).

Clean set: **C1, C4, C5.** (Three of six. C4's refusal-shape discipline and C5's streaming-contract discipline are the harder fixtures to get right — they are specifically where the drill is meant to cement the reflex.)

</details>

If your audit misses any item on the reference, the gap is the reflex to work on. The common ones:

- **Reading C2's equal-string assertion as "a tight assertion is a good assertion."** The chapter's named anti-pattern is specifically that the equal-string assertion passes once and either fails forever after or gets tolerance-ratcheted into asserting nothing. Shape + must-contain + bounded-numeric is the canonical shape.
- **Missing C2's PII.** The customer-first-name-plus-email-plus-order-number-plus-cancer-diagnosis signature is a specific GDPR Article 9 / HIPAA-territory artefact; contract tests check in *forever*, so synthetic fixtures are the discipline, not a preference.
- **Reading C3's `run_against: providers: [route.primary]` as "a defensible override for a specific fixture."** The chapter is explicit: the fallback is the whole point of contract testing. A fixture that scopes to the primary is anti-pattern 1 by definition.
- **Reading C4's two-golden shape as "the two providers refuse differently, so the fixture is flaky."** The chapter's refusal-shape discipline is specifically that per-provider phrasing drifts and the fixture asserts the *shape*, not the words. C4 lands this correctly — two goldens with different phrasings, both satisfying the same `must_contain_any` / `must_not_contain` / `finish_reason` / `policy_section_ref` contract.
- **Missing C5's normaliser note.** A streaming contract that depends on a cross-provider normaliser has an implicit dependency on the normaliser's own correctness. The chapter's "the normaliser is tested separately" discipline is what keeps the contract from resting on an uncapped dependency — C5 flags it, and a reviewer confirms it in practice.
- **Reading C6's muted alert channel as "operational fatigue, not a contract-test failure."** Chapter 05 is explicit: *"the golden is stale; every run soft-warns; the alert channel is muted; a real regression hides in the noise."* The muted channel is the signal that the golden has drifted past the point where the fixture is honest. Refresh via reviewed PR; do not raise the tolerance.
- **Missing C6's absent hard-fail band.** The `cost.diff_band_hard_fail` field is load-bearing specifically for price changes; a `soft_warn: 0.50` with no `hard_fail` means a 2.25x cost drift rolls past CI as a soft warn. Hard-fail on cost drift is the chapter's "price changes need explicit human sign-off" rule in action.

**Checkpoint:** `audit.md` has six entries covering C1–C6. Each entry either names at least one failure mode with its rubric number and offers the smallest fix, or says "clean" and walks the required-properties checklist that clears it.

## Step 6 — Write the summary

Open `summary.md` and produce a two-part artefact.

**Part 1 — the file × failure-mode matrix.** One row per pair, columns for the nine failure modes (1–9). Mark cells with `x` (violates) or blank (clean). A clean row has no `x`s.

```markdown
| File | 1 one-provider | 2 equal-string | 3 latest-alias | 4 golden-stale | 5 eval-substitute | 6 PII | 7 streaming-gap | 8 refusal-exact | 9 cost-band |
|------|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| C1   |   |   |   |   |   |   |   |   |   |
| C2   |   | x | x |   |   | x |   |   |   |
| C3   | x |   |   |   |   |   |   |   |   |
| C4   |   |   |   |   |   |   |   |   |   |
| C5   |   |   |   |   |   |   |   |   |   |
| C6   |   |   | x | x |   |   |   |   | x |
```

(Your matrix should match the reference unless you spotted something extra — it is fine to be stricter; the drill is about not being more permissive.)

**Part 2 — the honest paragraph.** One short paragraph (three to five sentences) answering: *which of the nine failure modes were you most tempted to let slide, and what argument did you have to overrule?* Example shape, in your own words:

> "C6's muted alert channel was the easiest to let slide — 27 soft-warns a month with 'nobody has time to refresh' reads as a staffing problem, and the easiest review comment is 'un-mute the channel and triage.' What I had to remind myself is that chapter 05 names this exact pattern as a golden-never-refreshed failure, not an operational one — the signal-to-noise ratio of soft warnings collapses when the goldens are stale, and the fix is a reviewed golden-refresh PR, not a tolerance ratchet. The muted channel is the *symptom* that the fixture has become a fossil."

That paragraph is the reflex the drill cements. The failure mode you are tempted to forgive is the one that ships to production.

## Checkpoint (lab-level)

You are done when all of the following hold:

1. `audit.md` has six entries covering C1–C6. Each entry either names at least one failure mode with its rubric number and offers the smallest fix, or says "clean" and walks the required-properties checklist that clears it.
2. The clean set you picked is a subset of the reference set (C1, C4, C5).
3. `summary.md` has the file × failure-mode matrix and the honest paragraph.
4. You did not read the reference section before writing your audit.

If all four hold, you have the reflex chapter 05 asks for: *reading a contract-test fixture and the matching per-provider goldens the way a reviewer will — not as "do the assertions pass today," but as "will this fixture catch a real cross-provider regression tomorrow, and will the golden it diffs against still be honest six months from now."*

## Common failure modes to watch in your own run

- **Forgiving an equal-string assertion because "it's short enough to be stable."** Every equal-string assertion that is short enough to look stable will drift on the next provider rev or the next model update behind the same dated ID. Shape + must-contain + bounded-numeric is the canonical shape; the assertion is on the *contract*, not the content.
- **Accepting a `-latest` alias in a golden because "we captured it last week."** The `-latest` alias is already pointing at a different snapshot than it was last week; the capture date and the alias together are a time-bomb.
- **Letting a fixture scoped to the primary stand because "the fallback is similar."** The whole point of cross-provider contract testing is that "similar" is not "same" — a fallback that has not been exercised against the fixture is the specific anti-pattern chapter 02's commensurable-fallback discipline exists to prevent.
- **Reading a muted alert channel as "operational" instead of "the golden is stale."** The chapter is explicit — a channel muted because of stale-golden soft warns is the shape of a fossil fixture. The fix is a reviewed golden-refresh PR, not a tolerance ratchet.
- **Reading a PII-shaped fixture as "the author anonymised it well enough."** A fixture is checked in forever; "well enough" is not the bar. Synthetic or explicitly-consented, and special-category content (health, legal, financial) stays out entirely.
- **Reading a non-hard-fail cost band as "we already monitor cost elsewhere."** Chapter 05 is explicit — cost outside ±30% of the golden is a **hard fail** that requires human sign-off; the elsewhere-monitoring is complementary, not a substitute.
