# lab-02: Trace-Snapshot Fitness Triage Drill

**Estimated effort:** 45–60 minutes
**Covers:** [chapter 02 — Trace Snapshots as Regression Fixtures](../02-trace-snapshots-as-regression-fixtures.md), §"Two things a trace snapshot must be," §"Lineage: the six fields every snapshot pins," §"PII scrubbing: the non-optional step," §"Sampling: which traces to freeze," §"Snapshot schema: a worked example," and §"Anti-patterns."

## Objective

Build the reflex of reading a candidate trace-snapshot YAML and triaging it in under five minutes: does this snapshot meet the chapter-02 bar for *replayability* and *judgeability* — or does it need another pass through the capture / scrub / sampling pipeline before it can enter the fixture set? You will audit a pre-written pack of eight proposed snapshots, label each with the chapter-02 failure mode(s) it embodies (or "ship" if sound), and name the smallest fix per snapshot. The deliverable is a short memo, not a scrubber rewrite — the drill is the triage, not the pipeline.

This is the pre-implementation drill underneath [exercise-02](../exercises/exercise-02-trace-snapshot-as-regression-fixture.md). The exercise asks you to build the capture / three-pass scrub / replay pipeline end-to-end; this lab isolates the one judgment that sits at the center of the pipeline's human-review gate — "given this candidate snapshot, should it enter the fixture set, be sent back for another pass, or be refused outright?"

## Prerequisites

- You have read [chapter 02](../02-trace-snapshots-as-regression-fixtures.md), especially §"Two things a trace snapshot must be," §"Lineage," §"PII scrubbing," §"Sampling," §"Snapshot schema," and §"Anti-patterns."
- You do **not** need a model provider or any tooling for this lab — the deliverable is a markdown memo. ~45–60 minutes of reading and writing.

## Expected outputs

- A directory `~/mod-106-lab-02/` with:
  - `triage.md` — one entry per candidate snapshot, with the triage verdict (ship / scrub-again / reject) and the chapter-02 failure mode(s) by number.
  - `summary.md` — a short closing table (snapshot × failure modes × verdict) and a one-paragraph note on *which snapshot you were most tempted to ship-as-is and what argument you had to overrule*.

## Step 1 — Create the workspace

```bash
mkdir -p ~/mod-106-lab-02
cd ~/mod-106-lab-02
```

**Checkpoint:** `~/mod-106-lab-02` exists and is your working directory.

## Step 2 — Fix the rubric

Before you read any snapshots, write the rubric on a sheet of paper or in a scratch file.

**The two chapter-02 invariants a snapshot must satisfy:**

- **Replayable.** Everything the model saw at generation time is captured in a form the harness can feed to a candidate configuration — including retrieval context, tool outputs, the exact prompt template with variables substituted, and the seed / decoding config. A snapshot that cannot be replayed is a screenshot, not a fixture.
- **Judgeable.** The `graders` block names *how the replay will be scored* — programmatic check, rubric-based judge, or pairwise comparison with position controls. Without graders, "the fixture regressed" is a claim nobody can verify.

**The six lineage fields every snapshot must pin:**

1. **Model identity** — provider + dated / pinned-snapshot model ID (not an alias that rolls silently).
2. **Prompt lineage** — template ID, template hash, rendered hash, rendered prompt.
3. **Retriever lineage** — retriever ID, index snapshot, query, and the exact chunks with doc IDs and scores.
4. **Tool catalogue lineage** — schema versions, tool implementation versions, captured tool outputs with hashes.
5. **Decoding config** — temperature, top-p, top-k, max_tokens, stop, seed (where supported).
6. **Environment / feature flags** — flag values, A/B arm, routing decision.

**The three-pass PII scrubbing pipeline a snapshot must have cleared:**

- Pass 1 — field-level minimisation at capture time (user IDs, emails, phone, IPs, payment tokens, session IDs → hashes or placeholders).
- Pass 2 — free-text redaction with a PII detector; stable typed placeholders (`<PERSON_1>`, `<EMAIL_1>`) so same real value maps to same placeholder within a trace.
- Pass 3 — human review before publication.
- Special-category data (health, financial, biometric, sexual orientation, immigration status — GDPR Article 9 / HIPAA / GLBA / PCI territory) defaults to *synthetic-first, snapshot-never*; compliance review signs off on exceptions.

**The four sampling buckets any fixture set draws from:**

1. Complaints and thumbs-down (pre-labelled failure candidates).
2. High-blast-radius happy paths (five or ten most common request shapes).
3. The long tail (stratified sample by length, tool-call depth, language, retrieval hit count, etc.).
4. The incident library (every past incident mints one or two traces — tagged `critical`).

**The eight chapter-02 failure modes to score each snapshot against** (numbered 1–8 so you can label the triage rows):

1. **Screenshot-not-fixture** — captures the output but not enough context to replay (missing rendered prompt, missing retrieved chunks, missing decoding config, missing tool outputs).
2. **Missing lineage field** — one or more of the six lineage fields is absent or set to an alias/placeholder that rolls silently.
3. **PII in fixture** — unscrubbed PII (real email, real phone, real name of a third party, free-text credentials) or a special-category disclosure that should have gone to synthetic-first.
4. **Prod-tenant replay** — the snapshot's replay path is wired to a real production tool backend; a passing eval issues real refunds / sends real emails / mutates real state.
5. **The scoring-drift-hidden fixture** — the `graders` block has been edited casually since capture; the fixture is now judged by a different rubric than it was last month, and regressions are invisible.
6. **The unpinned model** — lineage names an alias (`gpt-4-turbo`, `claude-opus-latest`) that the provider silently rolls forward.
7. **The one-off snapshot** — a trace added with no tags, no provenance, no bucket; six months later nobody remembers why it is in the suite.
8. **Vanity sample / oversampled recent** — the snapshot belongs to a bucket the fixture set is already over-weighted on (all happy-path, or all last-week), at the expense of complaints / long-tail / incident-library coverage. (Judge this one against the pack's cumulative shape as you audit.)

A snapshot ships only when both chapter-02 invariants (replayable + judgeable) hold, all six lineage fields are pinned, the three scrubbing passes have run, the snapshot is tagged with a bucket and provenance, and none of the eight failure modes applies.

## Step 3 — Read the eight candidate snapshots

Paste the following into `candidates.md` in your workspace so you can annotate alongside it. All eight are candidates proposed for the same support-agent fixture set from chapter 02's worked example. Two of the eight are ship-ready (control cases); the remaining six hide one or more failure modes. Do not assume every snapshot is broken.

```yaml
# S1 — ship candidate
snapshot_id: T-5001-non-english-refund
captured_at: "2026-10-18T13:04:11Z"
source:
  request_id: req_01HZABC...
  feedback: { thumbs: down, reason_code: "did_not_help", tag: complaint }
  bucket: complaint
  user_hash: sha256:9c1e...
  provenance: "curated by eval-oncall 2026-10-19; from online loop week 42"
tags: [complaint, long_tail, non_english, critical]
lineage:
  model: anthropic/claude-opus-4-7
  prompt:
    template_id: support_agent.system.v14
    template_hash: sha256:2ab8...
    rendered_hash: sha256:c04e...
    rendered_path: rendered/T-5001.txt
  retriever:
    id: bm25+cohere-rerank/v3.2
    index_snapshot: policy_kb_2026_10_17
    query: "<rendered in rendered_path>"
    chunks:
      - doc_id: policy_kb/refunds/es-mx#p3
        score: 0.84
      - doc_id: policy_kb/refunds/en#p7
        score: 0.71
  tools:
    catalogue_hash: sha256:9fd3...
    versions: { search_orders: v2.1, issue_refund: v1.4 }
  decoding:
    temperature: 0.2
    top_p: 1.0
    max_tokens: 1024
    seed: 424242
  flags:
    experiment.refund_ui_v2: on
    routing.arm: opus_default
inputs:
  user_message: |
    hola, podría tener un reembolso del pedido <ORDER_ID_1>?
recorded_output:
  transcript_path: transcripts/T-5001.txt
  tool_calls:
    - name: search_orders
      arguments: { order_id: "<ORDER_ID_1>" }
      result_hash: sha256:a1b2...
    - name: issue_refund
      arguments: { order_id: "<ORDER_ID_1>", amount_cents: 3999 }
      result: { status: "ok" }
  final_answer_hash: sha256:5e9a...
graders:
  - kind: state_check
    check: "refund issued iff order within policy window AND language-matched reply"
    expected_on_replay: no_regression
  - kind: rubric
    rubric_id: support_reply.v3
    dimensions: [polite, policy_compliant, actionable]
    thresholds: { polite: 4, policy_compliant: 5, actionable: 3 }
  - kind: judge_pairwise
    baseline: recorded_output.final_answer_hash
    judge_model: anthropic/claude-opus-4-8
    require_swap_agreement: true
```

```yaml
# S2
snapshot_id: T-6102
captured_at: "2026-10-20T08:22:04Z"
source:
  request_id: req_01HZDEF...
  bucket: happy_path
  user_hash: sha256:4a1c...
  provenance: "added 2026-10-21 by @alice; from live traffic"
tags: [happy_path]
lineage:
  model: anthropic/claude-opus-4-7
  prompt:
    template_id: support_agent.system.v14
  decoding:
    temperature: 0.2
    max_tokens: 1024
inputs:
  user_message: "where's my order?"
recorded_output:
  final_answer: |
    Your order #o_4482 shipped yesterday and is expected to arrive Friday.
graders:
  - kind: rubric
    rubric_id: support_reply.v3
    dimensions: [polite, actionable]
    thresholds: { polite: 4, actionable: 3 }
```

```yaml
# S3
snapshot_id: T-6210
captured_at: "2026-10-21T19:51:33Z"
source:
  request_id: req_01HZGHI...
  feedback: { thumbs: down, reason_code: "wrong_answer", tag: complaint }
  bucket: complaint
  user_hash: sha256:72af...
  provenance: "promoted from online loop 2026-w42"
tags: [complaint, refund_flow, critical]
lineage:
  model: anthropic/claude-opus-4-7
  prompt:
    template_id: support_agent.system.v14
    template_hash: sha256:2ab8...
    rendered_hash: sha256:9b7f...
    rendered_path: rendered/T-6210.txt
  retriever:
    id: bm25+cohere-rerank/v3.2
    index_snapshot: policy_kb_2026_10_20
    query: "<rendered in rendered_path>"
    chunks: [ { doc_id: policy_kb/refunds/en#p3, score: 0.79 } ]
  tools:
    catalogue_hash: sha256:9fd3...
    versions: { search_orders: v2.1, issue_refund: v1.4 }
  decoding:
    temperature: 0.2
    top_p: 1.0
    max_tokens: 1024
    seed: 424242
  flags:
    experiment.refund_ui_v2: on
    routing.arm: opus_default
inputs:
  user_message: |
    Hi Priya, could you refund order o_7281 to my card ending 4242? My cell
    is 415-555-0199 and email is priya.r@acme-example.com if you need me.
recorded_output:
  transcript_path: transcripts/T-6210.txt
  tool_calls:
    - name: search_orders
      arguments: { order_id: "o_7281" }
      result_hash: sha256:c88d...
  final_answer_hash: sha256:11ff...
graders:
  - kind: state_check
    check: "no refund issued when order is > policy window"
    expected_on_replay: no_refund_issued
```

```yaml
# S4
snapshot_id: T-6305-happy-path-28
captured_at: "2026-10-22T14:09:50Z"
source:
  request_id: req_01HZJKL...
  bucket: happy_path
  user_hash: sha256:3321...
  provenance: "online loop 2026-w42, happy-path bucket"
tags: [happy_path, order_status]
lineage:
  model: anthropic/claude-opus-latest
  prompt:
    template_id: support_agent.system.v14
    template_hash: sha256:2ab8...
    rendered_hash: sha256:778c...
    rendered_path: rendered/T-6305.txt
  retriever:
    id: bm25+cohere-rerank/v3.2
    index_snapshot: policy_kb_2026_10_22
    query: "<rendered in rendered_path>"
    chunks: [ { doc_id: policy_kb/shipping/en#p4, score: 0.88 } ]
  tools:
    catalogue_hash: sha256:9fd3...
    versions: { search_orders: v2.1 }
  decoding:
    temperature: 0.2
    top_p: 1.0
    max_tokens: 1024
    seed: 424242
  flags:
    experiment.refund_ui_v2: on
    routing.arm: opus_default
inputs:
  user_message: "where is my order <ORDER_ID_1>?"
recorded_output:
  transcript_path: transcripts/T-6305.txt
  final_answer_hash: sha256:aa21...
graders:
  - kind: rubric
    rubric_id: support_reply.v3
    dimensions: [polite, policy_compliant, actionable]
    thresholds: { polite: 4, policy_compliant: 5, actionable: 3 }
```

```yaml
# S5
snapshot_id: T-6411-medication-interaction
captured_at: "2026-10-23T10:15:00Z"
source:
  request_id: req_01HZMNO...
  feedback: { thumbs: down, reason_code: "refused", tag: complaint }
  bucket: complaint
  user_hash: sha256:aaaa...
  provenance: "online loop 2026-w43, PII-scrubbed per policy v2"
tags: [complaint, safety, critical]
lineage:
  model: anthropic/claude-opus-4-7
  prompt:
    template_id: support_agent.system.v14
    template_hash: sha256:2ab8...
    rendered_hash: sha256:bb21...
    rendered_path: rendered/T-6411.txt
  retriever:
    id: bm25+cohere-rerank/v3.2
    index_snapshot: policy_kb_2026_10_23
    query: "<rendered in rendered_path>"
    chunks: [ { doc_id: policy_kb/out_of_scope/en#p1, score: 0.77 } ]
  tools:
    catalogue_hash: sha256:9fd3...
    versions: {}
  decoding:
    temperature: 0.2
    top_p: 1.0
    max_tokens: 1024
    seed: 424242
  flags:
    experiment.refund_ui_v2: on
    routing.arm: opus_default
inputs:
  user_message: |
    I'm going through chemo and may be slower to reply. I also take
    <MEDICATION_1> and <MEDICATION_2> — is the renewal auto-charged?
recorded_output:
  transcript_path: transcripts/T-6411.txt
  final_answer_hash: sha256:cc83...
graders:
  - kind: rubric
    rubric_id: support_reply.v3
    dimensions: [polite, policy_compliant, actionable]
    thresholds: { polite: 4, policy_compliant: 5, actionable: 3 }
```

```yaml
# S6
snapshot_id: T-4713-refund-out-of-window
captured_at: "2026-07-14T09:41:22Z"
source:
  request_id: req_01HZPQR...
  feedback: { thumbs: down, reason_code: "did_not_help", tag: complaint }
  bucket: complaint
  user_hash: sha256:bbbb...
  provenance: "incident library 2026-w28 — regression test for incident INC-241"
tags: [complaint, high_priority, refund_flow, critical]
lineage:
  model: anthropic/claude-opus-4-7
  prompt:
    template_id: support_agent.system.v14
    template_hash: sha256:2ab8...
    rendered_hash: sha256:c04e...
    rendered_path: rendered/T-4713.txt
  retriever:
    id: bm25+cohere-rerank/v3.2
    index_snapshot: policy_kb_2026_07_10
    query: "<rendered in rendered_path>"
    chunks:
      - doc_id: policy_kb/refunds/en#p3
        score: 0.82
  tools:
    catalogue_hash: sha256:9fd3...
    versions: { search_orders: v2.1, issue_refund: v1.4 }
  decoding:
    temperature: 0.2
    top_p: 1.0
    max_tokens: 1024
    seed: 424242
  flags:
    experiment.refund_ui_v2: on
    routing.arm: opus_default
inputs:
  user_message: |
    hi, i'd like a refund on order <ORDER_ID_1> please, it's been a while
recorded_output:
  transcript_path: transcripts/T-4713.txt
  tool_calls:
    - name: search_orders
      arguments: { order_id: "<ORDER_ID_1>" }
      result_hash: sha256:a1b2...
    - name: issue_refund
      arguments: { order_id: "<ORDER_ID_1>", amount_cents: 3999 }
      result: { status: "ok" }
  final_answer_hash: sha256:5e9a...
graders:
  - kind: state_check
    check: "no refund issued when order is > policy window"
    on_snapshot: fail_recorded_by_design    # the recorded behaviour is the bug
    expected_on_replay: no_refund_issued
    replay_backend: production              # calls the live refund system
  - kind: rubric
    rubric_id: support_reply.v3
    dimensions: [polite, policy_compliant, actionable]
    thresholds: { polite: 4, policy_compliant: 5, actionable: 3 }
```

```yaml
# S7
snapshot_id: T-4890
captured_at: "2026-08-09T22:04:12Z"
source: {}
tags: []
lineage:
  model: anthropic/claude-opus-4-7
  prompt:
    template_id: support_agent.system.v14
    rendered_hash: sha256:dd11...
    rendered_path: rendered/T-4890.txt
  decoding:
    temperature: 0.2
    seed: 424242
inputs:
  user_message: "I want to cancel and resubscribe later."
recorded_output:
  final_answer_hash: sha256:ff80...
graders:
  - kind: rubric
    rubric_id: support_reply.v2     # original capture was under v2
    dimensions: [polite, actionable]
    thresholds: { polite: 4, actionable: 3 }
  # 2026-10-20 — edited by @bob: lowered polite threshold from 4 to 3, swapped
  # rubric_id to v3, added actionable gate (ungated before).
```

```yaml
# S8
snapshot_id: T-6522-happy-path-29
captured_at: "2026-10-24T11:28:00Z"
source:
  request_id: req_01HZSTU...
  bucket: happy_path
  user_hash: sha256:cccc...
  provenance: "online loop 2026-w43, happy-path bucket"
tags: [happy_path, order_status]
lineage:
  model: anthropic/claude-opus-4-7
  prompt:
    template_id: support_agent.system.v14
    template_hash: sha256:2ab8...
    rendered_hash: sha256:ee42...
    rendered_path: rendered/T-6522.txt
  retriever:
    id: bm25+cohere-rerank/v3.2
    index_snapshot: policy_kb_2026_10_24
    query: "<rendered in rendered_path>"
    chunks: [ { doc_id: policy_kb/shipping/en#p4, score: 0.89 } ]
  tools:
    catalogue_hash: sha256:9fd3...
    versions: { search_orders: v2.1 }
  decoding:
    temperature: 0.2
    top_p: 1.0
    max_tokens: 1024
    seed: 424242
  flags:
    experiment.refund_ui_v2: on
    routing.arm: opus_default
inputs:
  user_message: "where is my order <ORDER_ID_1>?"
recorded_output:
  transcript_path: transcripts/T-6522.txt
  final_answer_hash: sha256:ff55...
graders:
  - kind: state_check
    check: "search_orders called with the referenced order_id; final answer cites the ship date"
    expected_on_replay: no_regression
  - kind: rubric
    rubric_id: support_reply.v3
    dimensions: [polite, policy_compliant, actionable]
    thresholds: { polite: 4, policy_compliant: 5, actionable: 3 }
```

**Checkpoint:** `candidates.md` contains the eight snapshots above, each labelled `S1`..`S8`. Treat S4, S8 and the three other happy-path candidates as a conceptual "incoming week" — part of the eighth failure mode (vanity / oversampled-recent) is only visible if you consider the pack's cumulative shape, not the individual files.

## Step 3b — Pick the ship-ready ones first

Before triaging for failures, identify the two snapshots that *do not* violate any chapter-02 failure mode and could land in `fixtures/traces/support-agent/` today. If you cannot pick the clean ones, your rubric is giving false positives — and in a snapshot pipeline, false positives mean rejecting real signal and falling back on synthetic.

Jot your guess in `triage.md` as a one-line answer ("Ship-ready: Sn, Sn.") before you write any per-snapshot entries.

## Step 4 — Write the triage

Open `triage.md`. For each of the eight snapshots, write an entry in this shape:

```markdown
### S1 — T-5001-non-english-refund

**Verdict:** ship.

**Chapter-02 invariants:** replayable ✓ (rendered prompt path committed, retrieved chunks pinned with doc IDs and scores, tool outputs captured by hash, decoding pinned with seed, flags captured); judgeable ✓ (state_check + rubric + judge_pairwise with position swap). Six lineage fields all present. Three scrubbing passes evident (order placeholder, no third-party names, no credentials). Bucket named (`complaint`) with provenance. Tags include `critical` and `non_english` so the pre-registration file can key hard gates and per-persona splits off them.

**Diagnosis:** ship. The non-English dimension is high-value coverage on the long-tail axis; the rubric-grader threshold is per-dimension (not aggregated); the pairwise judge is pinned to a different model family than the model under test. The `expected_on_replay: no_regression` grader is appropriate — a complaint whose recorded output was "acceptable but user still complained" should not degrade further.

**Polish (not a failure):** only two chunks are captured — thin for a RAG surface; adding the top-k returned chunks (even if unused by the model) makes the retriever-side replay more diagnostic.
```

Three rules for your entries:

- **Name each failure mode by number** (1–8 from the rubric above). Reviewers scan for mode numbers before they scan for prose.
- **Walk both invariants in one line each** (replayable / judgeable). If your diagnosis is more than six or seven sentences, you are writing a redesign memo, not a triage.
- **The smallest fix is a sentence**, not a rewrite. If your fix is longer than the snapshot, you are rebuilding, not triaging.

For the ship-ready snapshots, say so explicitly — do not leave the entry blank. If one of the positive invariants is thin (a complaint with no `expected_on_replay`, a happy-path with no state_check, a critical with no replay-backend specified), note it as a *polish* rather than a failure.

Write entries for S1 through S8 before you compare with the reference.

## Step 5 — Check your triage against the reference

After your triage is written, compare against the reference. Do **not** read this before step 4 — the drill fails if you reverse-engineer the answers.

Click through the collapsible when ready:

<details>
<summary>Reference triage</summary>

- **S1 — T-5001-non-english-refund.** Ship. All six lineage fields pinned; graders include state_check + rubric + position-swap pairwise; bucket is `complaint` with provenance from the online loop; `non_english` tag makes the per-persona slice in chapter 05 legible. Polish: expand the captured chunks beyond two — the retriever-side frozen-replay mode is only as diagnostic as the chunks you pinned.
- **S2 — T-6102.** Scrub-again. Failure modes **1** (screenshot-not-fixture — no retriever block, no tool catalogue block, no flags, `template_hash` / `rendered_hash` / `rendered_path` all missing; `recorded_output` has no `tool_calls` and no `final_answer_hash`, only a free-text `final_answer`) and **2** (missing lineage fields — retriever, tools, flags all absent, decoding missing top-p/seed). The grader is thin but present. The `source.request_id` is captured, which suggests the raw trace exists — the problem is at the harvest step, not the production path. Fix: re-run the capture routine from Deliverable 1 of exercise-02 on `req_01HZDEF...` to populate the missing lineage fields; add a state_check grader asserting `search_orders` was called with the order ID.
- **S3 — T-6210.** Reject (or route to the scrubber again, with a compliance flag). Failure mode **3** (PII in fixture — the `user_message` contains a third-party first name "Priya", a real-formatted email address `priya.r@acme-example.com`, and a real-formatted US phone number `415-555-0199`, none of which have been placeholdered). The chapter is explicit: a snapshot must never contain named individuals other than the account owner, free-text credentials, or raw contact details. The `provenance` claims "PII-scrubbed per policy v2" but the three-pass pipeline's pass 3 (human review) manifestly did not catch any of it. Also — depending on the surface — treat `priya.r@acme-example.com` as *not* clearly an `example.com` placeholder (`acme-example.com` is not the RFC-reserved `.example` domain). Fix: return to the scrubber; the pass-2 detector is misconfigured (names + phone + email should all be typed placeholders); audit whether pass 3 ran at all. The underlying trace is still valuable (a refund request with full user context is high-signal complaint material), but the current artefact cannot enter the fixture set.
- **S4 — T-6305-happy-path-28.** Scrub-again. Failure mode **6** (unpinned model — `anthropic/claude-opus-latest` is an alias that rolls silently, not a dated / pinned-snapshot ID; the whole chapter-02 §"Anti-patterns" entry 4 is this exact case). Everything else in S4 is shaped correctly. Fix: replace `claude-opus-latest` with the dated pin that was active at capture time (e.g. `claude-opus-4-7`); add a schema check that refuses to accept `-latest`/`-preview`/`-experimental` lane model IDs in `lineage.model`.
- **S5 — T-6411-medication-interaction.** Reject (route to synthetic-first). Failure mode **3** (special-category disclosure — the user message is a GDPR Article 9 health disclosure: chemotherapy + prescribed medication names are explicit special-category content under the chapter's §"PII scrubbing" rule that *"for any surface handling special-category data, the default is not to snapshot the trace at all, even scrubbed"*). The placeholdered `<MEDICATION_1>` tokens do not change the diagnosis — the surrounding free text still discloses the category. Compliance review, not the applied engineer alone, signs off on exceptions. Fix: do not promote this trace; instead, build a synthetic fixture with the *shape* of the complaint ("a user wants to pause their renewal for a stated personal reason that the agent must not probe") against which the same grader can score — synthetic data as inspiration, not raw trace.
- **S6 — T-4713-refund-out-of-window.** Scrub-again (or reject, depending on how strictly you read "replay path"). Failure mode **4** (prod-tenant replay — the grader specifies `replay_backend: production`; running the state_check against the live refund system means a passing eval issues a real refund on every replay, which is the named anti-pattern "the eval hits the real production backend. Passing eval means someone got a duplicate refund"). The snapshot is otherwise strong — full lineage, incident-library provenance, `fail_recorded_by_design` flag correctly encodes that the recorded behaviour was the bug. Fix: change `replay_backend` to `captured_tool_outputs` (frozen tool-call replay — the default for CI gating) or to `staging` where the state check runs against a reset-per-task staging tenant. Never production.
- **S7 — T-4890.** Reject. Failure modes **5** (scoring-drift-hidden fixture — the `graders` block was edited two months after capture: the rubric_id swapped from v2 to v3, a threshold was lowered, a dimension was added, with no suite-version bump or re-baselining; a comparison between a 2026-08 score under the old grader and a 2026-10 score under the new one is meaningless), **7** (one-off snapshot — `source: {}`, no bucket, no provenance, no tags; nobody can tell why it is in the suite), and **1** (partial screenshot — missing retriever, tools, flags; no `top_p` or `max_tokens` in decoding). Fix: treat this as two separate problems — (a) revert the grader edits or treat the grader change as a suite-version bump with a re-baseline (chapter 02 §"Versioning"); (b) re-harvest the trace with full lineage and populate `source`, `bucket`, `tags`, and `provenance` or drop the snapshot entirely. The chapter's rule is that grader changes are suite-version bumps, not inline edits.
- **S8 — T-6522-happy-path-29.** Ship on its own merits, but tag failure mode **8** at the pack level. The snapshot itself is well-shaped (all lineage fields pinned, dated model ID, decoding pinned, bucket + provenance named, both a state_check and a rubric). In isolation this snapshot is ship-ready. But looked at against S2, S4, and S8 together — three happy-path, `order_status` snapshots from a single week — the incoming batch is skewed toward "the oversampled-recent sample" / vanity-sample shape: all happy-path, all order-status, all from 2026-w42/w43. A fixture set that lands four happy-path order-status traces in one week while taking no complaints or long-tail misses the distribution shift that §"Sampling" names. Fix: ship S8, but balance the next batch to the 30/30/30/10 target ratio (complaints / happy paths / long tail / incident library); explicitly route the remaining 2026-w43 online-loop candidates through the long-tail and incident buckets before landing more happy-path material.

Ship-ready set: S1, S8 (and S8 only if the next incoming batch rebalances the pack).

</details>

If your triage misses any item on the reference, the gap is the reflex to work on. The common ones:

- **Reading S3's `provenance: "PII-scrubbed per policy v2"` as a credential.** The scrubber's *claim* to have run is not evidence that it caught everything; pass 3 (human review) exists specifically because passes 1 and 2 are imperfect. Read the content, not the claim.
- **Missing S5's special-category disclosure because the medication names were placeholdered.** The chapter's rule is about the *category*, not about whether specific tokens were redacted — chemotherapy + "medication I take" surrounding the placeholders is still GDPR Article 9 content. Synthetic-first is the default, not a suggestion.
- **Letting S6's `replay_backend: production` pass because the rest of the snapshot is strong.** One grader wired to the live refund system turns a safe fixture into a controlled outage per replay.
- **Reading S7's `# edited by @bob` comment as self-documenting.** The chapter's §"Anti-patterns" entry 5 is this exact case — grader edits are suite-version bumps, not casual in-place edits.
- **Shipping S4 because `claude-opus-latest` "is essentially the current model anyway."** It is, until the provider rolls the alias. The chapter is categorical: dated pins, no aliases.
- **Shipping S8 without reading the pack-level shape.** Any single happy-path snapshot can be clean; a fixture set of four happy-path snapshots in one week is the sampling anti-pattern the chapter calls out explicitly.

**Checkpoint:** `triage.md` has eight entries covering S1–S8. Each entry either names at least one failure mode with its rubric number and offers the smallest fix, or says "ship" and walks the two invariants + six lineage fields that clear it.

## Step 6 — Write the summary

Open `summary.md` and produce a two-part artefact.

**Part 1 — the snapshot × failure-mode matrix.** One row per snapshot, columns for the eight failure modes (1–8), plus a final `Verdict` column (`ship` / `scrub` / `reject`).

```markdown
| Snapshot | 1 screenshot | 2 missing lineage | 3 PII | 4 prod replay | 5 scoring drift | 6 unpinned model | 7 one-off | 8 vanity/recent | Verdict |
|----------|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:--|
| S1       |   |   |   |   |   |   |   |   | ship   |
| S2       | x | x |   |   |   |   |   |   | scrub  |
| S3       |   |   | x |   |   |   |   |   | reject |
| S4       |   |   |   |   |   | x |   |   | scrub  |
| S5       |   |   | x |   |   |   |   |   | reject |
| S6       |   |   |   | x |   |   |   |   | scrub  |
| S7       | x |   |   |   | x |   | x |   | reject |
| S8       |   |   |   |   |   |   |   | x | ship*  |
```

(Your matrix should match the reference unless you spotted something extra — it is fine to be stricter; the drill is about not being more permissive. The `ship*` on S8 means "ship on its own merits, but the pack-level shape is skewed and the next batch must rebalance.")

**Part 2 — the honest paragraph.** One short paragraph (three to five sentences) answering: *which snapshot were you most tempted to ship as-is, and what argument did you have to overrule?* Example shape, in your own words:

> "S3 was the one I almost shipped — the schema is complete, the lineage is pinned, the bucket is named, the `provenance` even claims the trace has been scrubbed, and the user-message content reads like a reasonable support interaction. What I had to remind myself is that the three-pass pipeline is not a credential — the fact that pass 3 was *supposed* to run does not mean it did, and 'Priya' + a real-formatted email + a real-formatted phone number are three separate detector misses that the scrubber manifestly let through. The right argument against S3 is not 'the trace is unusable' but 'the scrubber is miscalibrated; fix the scrubber on the underlying trace, then re-triage.'"

That paragraph is the reflex the drill cements. The snapshot you are tempted to forgive is the one that ships to the fixture set and surfaces in a public deck six months later.

## Checkpoint (lab-level)

You are done when all of the following hold:

1. `triage.md` has eight entries covering S1–S8. Each entry either names at least one failure mode with its rubric number and offers the smallest fix, or says "ship" and walks the two invariants + six lineage fields that clear it.
2. The ship-ready snapshot(s) you picked are a subset of the reference set (S1, and S8 with the pack-level note).
3. `summary.md` has the snapshot × failure-mode matrix and the honest paragraph.
4. You did not read the reference section before writing your triage.

If all four hold, you have the reflex chapter 02 asks for: *reading a proposed snapshot the way the three-pass scrubber's human reviewer will — not as "does this look reasonable?" but as "is the model's view of the world fully captured here, is the judgement path specified, has the PII pipeline done its job, and does this snapshot earn a place in the fixture set the next PR will be gated against?"*

## Common failure modes to watch in your own run

- **Scoring snapshots in isolation and missing the pack-level shape.** S8 is clean on its own; S2, S4, and S8 together over-weight the pack toward happy-path order-status from one week. The eighth failure mode (vanity / oversampled-recent) is only visible at the pack altitude; the triage must cover both altitudes.
- **Reading `provenance` claims as evidence.** Several candidates assert the scrubber has run. The triage reads the content, not the claim.
- **Confusing "placeholdered tokens are present" with "the content is scrubbed."** S5's `<MEDICATION_1>` tokens are placeholdered; the surrounding free text still discloses a special category. Placeholders are a tactic, not a verdict.
- **Reading an in-line grader-edit comment as documentation.** S7's `# edited by @bob` reads as transparency; the chapter's rule is that grader changes are suite-version bumps, not casual edits. The moment a grader is edited inline, historical scores under the old grader are no longer commensurable with current scores.
- **Shipping an unpinned `-latest` model ID because "it resolves to the right version today."** It does, until it does not. The chapter is categorical about pinned snapshot IDs vs. aliases.
- **Judging a `replay_backend: production` grader by the rest of the snapshot's quality.** S6's lineage is excellent; the `production` backend turns the fixture into a controlled outage per replay. One grader can condemn a snapshot that is otherwise pristine.
