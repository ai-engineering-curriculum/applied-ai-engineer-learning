# lab-02: Prompt-Cache Posture Audit Drill

**Estimated effort:** 45–60 minutes
**Covers:** [chapter 02 — Prompt Caching as a Design Constraint on System Prompt Shape](../02-prompt-caching-as-a-design-constraint.md), §"How the three main caches actually work," §"The stable-prefix / volatile-suffix rule," §"Versioning cadence is a cache-hit-rate decision," §"Cache-preserving edits," §"The cache posture on request," and §"Anti-patterns."

## Objective

Build the reflex of reading a one-page `docs/cache-posture.md` and deciding, in under five minutes per file, whether the posture doc describes a cache that will actually land — or whether the cache is a hope, a hostile shape, a thrash, or a zero-hit cadence mismatch. You will audit a pre-written pack of six candidate cache-posture docs, label each against the chapter-02 failure modes, and write the smallest fix per file. The deliverable is a short memo, not a prompt rewrite — the drill is the audit, not the rebuild.

This is the pre-implementation drill underneath [exercise-02](../exercises/exercise-02-prompt-cache-driven-system-prompt-design.md). The exercise asks you to redesign a system prompt and measure the cache landing; this lab isolates the reflex you need before you can review a peer's cache-posture PR with confidence — reading a `docs/cache-posture.md` and spotting the lines that will still leave the cache cold or thrashing when the surface ships.

## Prerequisites

- You have read [chapter 02](../02-prompt-caching-as-a-design-constraint.md) in full, especially §"How the three main caches actually work," §"The stable-prefix / volatile-suffix rule," §"Versioning cadence is a cache-hit-rate decision," §"Cache-preserving edits," §"The cache posture on request," and §"Anti-patterns."
- You do **not** need a provider account, a running feature, or any runtime for this lab — the deliverable is a Markdown memo. ~45–60 minutes of reading and writing.

## Expected outputs

- A directory `~/mod-109-lab-02/` with:
  - `audit.md` — one entry per candidate file, labelling the failure mode(s) by number and offering the smallest fix per file.
  - `summary.md` — a short closing table (file × failure modes) and a one-paragraph note on *which failure mode you found yourself most tempted to let slide*.

## Step 1 — Create the workspace

```bash
mkdir -p ~/mod-109-lab-02
cd ~/mod-109-lab-02
```

**Checkpoint:** `~/mod-109-lab-02` exists and is your working directory.

## Step 2 — Fix the rubric

Before you read any files, write the rubric in a scratch file. The disciplines the audit is scoring against:

**Required fields a sound cache-posture doc includes** (chapter 02 §"The cache posture on request"):

- A **Content** pointer naming the actual prompt source (versioned file, not an inline paste that rots). The doc is a *posture* — the prompt lives next to the doc.
- A **Cache shape** table listing the sections of the payload in order with byte offsets, breakpoint positions, and a volatile? column. Chapter 02's canonical order (stable → volatile) is: system prompt, tool schemas, static instructions / few-shot, long-lived retrieved context, conversation history, per-turn retrieved context, current user turn. A table that lists sections out of this order is advertising a cache that will not land.
- A **Providers wired** section naming the specific provider mechanic (OpenAI automatic, Anthropic `cache_control`, Bedrock `cachePoint`, Gemini `context_cache`) and the TTL in use. Multi-provider deploys need a line per provider; the four caches share a substrate but the breakpoint-marker shape differs.
- A **Metrics** section with: cache-hit ratio target (chapter 02: *"target ≥ 0.6 (p50 over 24h)"* is the guidance), cache-write ratio ceiling (chapter 02: *"target ≤ 0.05 (i.e. writes cost < 5% of read-savings)"*), and the TTFT delta between cache-hit and cache-miss requests (feeds the chapter 01 latency spec).
- A **Release cadence** line with a named interval and the rule for cache-preserving edits (append after the last breakpoint, batch cosmetic edits, no mid-release byte changes above a breakpoint). Chapter 02's heuristic: *"your prompt-release cadence should be slower than your average intra-release cache warm-up time by at least a factor of ten."*
- An **Alert** line with a threshold and a window. Chapter 02 names the shape: *"ratio below 0.4 for 30 minutes on any tenant."*
- A **Change log** of past versions with the expected cache-hit dip and recovery notes per entry.

**The seven cache-posture failure modes to score each file against** (numbered 1–7 so you can label the audit rows):

1. **Volatile content above a stable breakpoint.** A timestamp, a user ID, a request ID, or any per-request-varying token sits in the system prompt, the tool schemas, or anywhere above the last stable breakpoint. Chapter 02's named anti-pattern: *"Timestamp in the system prompt. 'Current date: 2026-08-05.' Kills every downstream cache. Move it to the user turn or into a tool the model can call."* And the mechanic: *"One inserted character, one reordered dict key, one different whitespace breaks the cache."*
2. **Stable-prefix / volatile-suffix order violated.** Sections are listed in an order other than stable-to-volatile — e.g. retrieved per-turn context above conversation history, or a few-shot block after the current user turn. Breakpoints in this layout buy nothing because the section they end is downstream of a volatile section. Chapter 02 §"Anti-patterns" — *"Cache breakpoints in the wrong order. Placing a breakpoint after a volatile block wastes the breakpoint; the block above it may still cache, but the breakpoint buys you nothing extra."*
3. **Release cadence and TTL mismatched on a low-QPS surface.** The surface is low-QPS (sub-1-QPS, say), the provider TTL is the default 5 minutes, and the release cadence is faster than roughly 10× the TTL (i.e. anything shorter than hourly on default-TTL low-QPS). Chapter 02: *"a prompt versioned hourly on a low-traffic feature never hits its own cache"* and *"your prompt-release cadence should be slower than your average intra-release cache warm-up time by at least a factor of ten."* The fix is either to extend the TTL (Anthropic 1h, Gemini user-managed) or to slow the cadence — the doc must pick one or the other.
4. **Cache-write cost ignored.** No cache-write ratio target in the metrics section, or a stated target well above 0.05, or (for Anthropic) no awareness that `cache_creation_input_tokens` costs a premium over base input. The surface's bursty / low-TTL traffic pattern will write-but-never-read within TTL and the cache will *raise* the bill. Chapter 02 §"Anti-patterns" — *"Cache-write cost ignored. Cache creation is more expensive than normal input tokens. If the surface's traffic pattern never re-reads within TTL, caching raises your bill; either extend TTL, raise the request base, or stop caching that surface."*
5. **No cache-hit ratio target or no alert.** The doc names the cache mechanic but has no measured target for hit-ratio and no alert on a floor. Chapter 02: *"the hit-ratio target is a real number, watched on a real dashboard, alerted on a real threshold. Without that, the cache is a hope."* And: *"No cache-hit ratio on the dashboard. You cannot fix what you cannot see. Add it as a first-class chart before you optimise anything."*
6. **Non-deterministic payload structure.** Tool schemas or few-shot blocks are serialised from unordered sets, environment-variable dumps, dicts without stable key ordering, or any shape whose byte representation varies request-to-request despite the "same" content. Chapter 02 §"Anti-patterns" — *"JSON dict ordering that is not stable. Python `dict` ordering is deterministic in modern versions, but tool schemas built from unordered sets, environment-variable dumps, or database iteration are not. Sort keys explicitly."*
7. **Edit discipline unnamed; "hotfixes that reset the cache" allowed.** The release cadence line names an interval but no rule for intra-release edits. Any one-word tweak above a breakpoint invalidates the cache; the doc must name the cache-preserving-edit discipline (append-only after the last stable breakpoint; cosmetic edits declined; semantic edits = version bump with a dip forecast). Chapter 02 §"Anti-patterns" — *"Hotfixes that reset the cache. A one-word tweak 'just to be safe' invalidates the prefix. If the fix is not urgent enough to justify the cache-warm-up cost, batch it with the next scheduled release."*

A file is clean only when every required field is present *and* none of the seven failure modes applies. "Clean" is a signal of confidence, not laziness — a file that is sound should be called sound.

## Step 3 — Read the six candidate sketches

Paste the following into `candidates.md` in your workspace so you can annotate alongside it. Each sketch is drawn from the shapes real teams ship on their first cache-posture PR. Two of the six are soundly-written (control cases); four hide one or more of the failure modes. Do not assume every file has a bug.

The target surface varies file to file; read each doc's top-line context to anchor the audit. Assume PR-gate context: these sketches land in `docs/cache-posture.md` for a feature review.

```markdown
# C1 — cache-posture — support-chat agent — v3 — 2026-11-05
Surface: streaming SSE chat; peak ~50 QPS, average ~20 QPS; weekday-office-hours
pattern with a quiet overnight. Provider: Anthropic direct.

## Content
`prompts/support-chat/v3.py` (versioned source; byte-identical rendering tested
in `tests/test_prompt_bytes.py`).

## Cache shape
| Section              | Byte offset | Breakpoint? | Volatile? |
| -------------------- | ----------- | ----------- | --------- |
| System prompt        | 0–1823      | #1          | no        |
| Tool schemas (sorted keys; `json.dumps(..., sort_keys=True)`) | 1823–3041 | #2 | no |
| Static few-shot      | 3041–6102   | #3          | no        |
| Conversation history | 6102–N      | #4 rolling  | append-only |
| Current user turn    | N–end       | —           | yes       |

## Providers wired
- Anthropic: `cache_control: {"type": "ephemeral"}` at #1, #2, #3; rolling #4
  placed just before the current user turn each request. Default TTL 5 min.

## Metrics (target)
- Cache-hit ratio (24h p50): ≥ 0.6.
- Cache-write ratio: ≤ 0.05.
- TTFT p95 delta between cache-hit and cache-miss: tracked, feeds the chat
  latency spec (chapter 01).

## Release cadence
Weekly releases on Mondays. Intra-week: cache-preserving edits only — appends
after breakpoint #3 (new few-shot examples), or additions to the rolling
conversation-history tail. Any byte change above breakpoint #3 requires a
version bump and a dip-forecast note in the release.

## Alert
Cache-hit ratio below 0.4 for 30 minutes on any tenant → ticket.

## Change log
- v3 (2026-11-05): new few-shot example appended after breakpoint #3.
  Expected hit-ratio dip: 5 min to re-warm the tail.
- v2 (2026-10-15): tool-schema ordering stabilised with `sort_keys=True`.
  Fixed a silent cache-miss (ratio 0.42 → 0.71).
- v1 (2026-10-01): initial.
```

```markdown
# C2 — cache-posture — writing-assistant — v1 — 2026-11-05
Surface: internal writing assistant; average ~0.2 QPS, bursty around the end
of the business day. Provider: OpenAI direct.

## Content
`prompts/writing/v1.py` (versioned source).

## Cache shape
| Section              | Byte offset | Breakpoint? | Volatile? |
| -------------------- | ----------- | ----------- | --------- |
| System prompt (contains `Current date: {{today}}`) | 0–1402 | —   | per-request |
| Tool schemas         | 1402–2718   | —           | no        |
| Static few-shot      | 2718–4891   | —           | no        |
| Current user turn    | 4891–end    | —           | yes       |

## Providers wired
- OpenAI: automatic prefix cache. TTL best-effort (minutes).

## Metrics
- Cache-hit ratio: target TBD.

## Release cadence
Daily releases from a CI job at 07:00 UTC.

## Alert
None.
```

```markdown
# C3 — cache-posture — code-review assistant — v2 — 2026-11-05
Surface: streaming SSE code review on the PR-review bot; average ~5 QPS during
US business hours. Provider: Anthropic via Bedrock (us-east-1).

## Content
`prompts/code-review/v2.py`.

## Cache shape
| Section              | Byte offset | Breakpoint? | Volatile? |
| -------------------- | ----------- | ----------- | --------- |
| Current user turn (the diff under review) | 0–varies | — | yes      |
| System prompt        | varies–N1   | #1          | no        |
| Static few-shot      | N1–N2       | #2          | no        |
| Tool schemas         | N2–N3       | #3          | no        |
| Conversation history | N3–end      | —           | append-only |

## Providers wired
- Bedrock: `cachePoint` at #1, #2, #3. Default TTL.

## Metrics (target)
- Cache-hit ratio (24h p50): ≥ 0.6.
- Cache-write ratio: ≤ 0.05.

## Release cadence
Monthly releases. Intra-release: additive-at-the-tail only.

## Alert
Hit ratio below 0.4 for 30 min → ticket.

## Change log
- v2 (2026-11-05): first version of this doc; prompt itself unchanged from v1.
- v1 (2026-09-01): initial.
```

```markdown
# C4 — cache-posture — long-context agent — v4 — 2026-11-05
Surface: long-context code agent (whole-repo context); average ~0.3 QPS,
diurnal (waking hours only). Provider: Google Gemini.

## Content
`prompts/long-context-agent/v4.py`.

## Cache shape
| Section                         | Byte offset  | Breakpoint? | Volatile? |
| ------------------------------- | ------------ | ----------- | --------- |
| System prompt                   | 0–1800       | —           | no        |
| Tool schemas                    | 1800–3200    | —           | no        |
| Long-lived retrieved context    | 3200–240_000 | —           | per-session, low churn |
| Static few-shot                 | 240_000–245_000 | —        | no        |
| Conversation history            | 245_000–N    | —           | append-only |
| Current user turn               | N–end        | —           | yes       |

## Providers wired
- Gemini: explicit `context_cache` object; cache handle created at session
  start, TTL set to 24 h, re-created on prompt version bump.

## Metrics (target)
- Cache-hit ratio (24h p50): ≥ 0.7 (long-context agent should cache near
  everything).
- Cache-write ratio: ≤ 0.05 (storage is amortised across session's turns).
- TTFT p95 delta cache-hit vs miss: tracked (feeds chapter 01 spec).

## Release cadence
Monthly prompt-version bumps on the first Monday. Intra-month: new few-shot
examples append after the static-few-shot block; new tool schemas append at
the end of the tool-schemas block (bytes change downstream but caller tests
the cache-handle lifetime and re-creates if needed). Cosmetic edits (whitespace,
reorder) are declined.

## Alert
Hit ratio below 0.5 for 60 min → ticket.

## Change log
- v4 (2026-11-05): added two few-shot examples.
- v3 (2026-10-01): corrected a tool-schema key order (was non-deterministic
  pre-3; now `sort_keys=True`).
- v2 (2026-09-01): raised TTL from 1h to 24h to match the agent's session-length
  pattern — hit-ratio p50 moved from 0.31 to 0.74 as a result.
- v1 (2026-08-01): initial.
```

```markdown
# C5 — cache-posture — internal Q&A bot — v1 — 2026-11-05
Surface: internal knowledge-base chatbot; average ~0.3 QPS. Provider:
Anthropic direct.

## Content
`prompts/internal-qa/v1.py`.

## Cache shape
| Section              | Byte offset | Breakpoint? | Volatile? |
| -------------------- | ----------- | ----------- | --------- |
| System prompt        | 0–1100      | #1          | no        |
| Tool schemas (built from `os.environ` items; order varies) | 1100–2400 | #2 | no |
| Static few-shot      | 2400–3800   | #3          | no        |
| Current user turn    | 3800–end    | —           | yes       |

## Providers wired
- Anthropic: `cache_control` at #1, #2, #3. Default TTL 5 min.

## Metrics (target)
- Cache-hit ratio (24h p50): ≥ 0.6.

## Release cadence
Every weekday morning at 09:00 UTC via a CI job that re-renders the prompt
from the latest config (which may or may not have changed).

## Alert
None yet; dashboard chart planned.

## Change log
- v1 (2026-11-05): initial.
```

```markdown
# C6 — cache-posture — multi-tenant summariser — v2 — 2026-11-05
Surface: tenant-facing document summariser; average ~15 QPS across tenants,
bursty on each tenant's upload cadence. Provider: Anthropic via Bedrock,
with Anthropic direct as a configured fallback.

## Content
`prompts/summariser/v2.py`.

## Cache shape
| Section                            | Byte offset  | Breakpoint? | Volatile? |
| ---------------------------------- | ------------ | ----------- | --------- |
| System prompt                      | 0–1600       | #1          | no        |
| Tool schemas (`sort_keys=True`)    | 1600–2900    | #2          | no        |
| Static few-shot                    | 2900–5100    | #3          | no        |
| Per-tenant style guide (stable per tenant, served from a signed blob) | 5100–N1 | #4 rolling per-tenant | low churn per tenant |
| Current document + user turn       | N1–end       | —           | yes       |

## Providers wired
- Anthropic / Bedrock: `cache_control` at #1, #2, #3; #4 is a rolling
  per-tenant breakpoint (TTL 1h via extended-TTL). Anthropic-direct fallback
  uses the same breakpoints.

## Metrics (target)
- Cache-hit ratio (24h p50): ≥ 0.65 overall, ≥ 0.80 for the top-10 tenants.
- Cache-write ratio: ≤ 0.05 for the top-10 tenants; ≤ 0.15 for the long tail
  (documented trade-off — some small tenants will not re-read within TTL).
- TTFT p95 delta cache-hit vs miss: tracked.

## Release cadence
Weekly releases on Thursdays (not Mondays — avoids the Monday-morning tenant
upload burst that would warm the cache against a half-rolled-out version).
Intra-week: appends after breakpoint #3 only; per-tenant style-guide edits
invalidate only the tenant's #4 (expected behaviour).

## Alert
- Cache-hit ratio below 0.4 for 30 min on any top-10 tenant → ticket.
- Cache-write ratio above 0.10 for 30 min on any top-10 tenant → ticket
  (write-cost thrash detector).

## Change log
- v2 (2026-11-05): added per-tenant style-guide block (#4). Write ratio
  briefly spiked to 0.12 overall during rollout; back to 0.04 after 48h as
  tenants re-warmed.
- v1 (2026-10-01): initial.
```

**Checkpoint:** `candidates.md` contains the six sketches above, each labelled `C1`..`C6`.

## Step 3b — Pick the clean ones first

Before auditing for failures, identify the files that *do not* violate any failure mode and whose required fields are all present. This is deliberate: if you cannot pick the clean ones, your rubric is giving false positives, and that is the most expensive kind of review comment.

Jot your guess in `audit.md` as a one-line answer ("Clean: Cn, Cn.") before you write any per-file entries.

## Step 4 — Write the audit

Open `audit.md`. For each of the six files, write an entry in this shape:

```markdown
### C1 — cache-posture (support-chat agent)

**Failure modes:** none.

**Required fields:** Content pointer (versioned source + byte test) ✓; Cache
shape table in stable-to-volatile order with explicit breakpoints and the
`sort_keys=True` discipline inline ✓; Providers wired (Anthropic direct,
default TTL) ✓; Metrics with both hit-ratio target and write-ratio ceiling
and TTFT-delta tracking ✓; Release cadence (weekly) with explicit
cache-preserving-edit discipline for intra-week changes ✓; Alert with
threshold + window + scope ✓; Change log with per-version dip forecasts ✓.

**Diagnosis:** clean. Cadence (weekly) is well above 10× the 5-min TTL at
~20 QPS average — the cache will warm within minutes of each release and
hold for the rest of the week. Tool-schema ordering is pinned. The change
log's v2 entry specifically remembers fixing a non-deterministic tool-schema
bug — the surface has already paid for the discipline.
```

Three rules for your entries:

- **Name each failure mode by number** (1–7 from the rubric above). Reviewers scan for mode numbers before they scan for prose.
- **Walk the required-fields checklist in one line.** If your diagnosis is more than six or seven sentences, you are writing a redesign memo, not an audit.
- **The smallest fix is a sentence**, not a rewritten doc. If your fix is longer than the doc, you are rebuilding, not auditing.

For the clean files, say so explicitly — do not leave the entry blank. If one of the positive invariants is thin (e.g. the alert is a ticket rather than a page because the surface is low-criticality), note it as a *polish* rather than a failure.

Write entries for C1 through C6 before you compare with the reference.

## Step 5 — Check your audit against the reference

After your audit is written, compare against the reference. Do **not** read this before step 4 — the drill fails if you reverse-engineer the answers.

Click through the collapsible when ready:

<details>
<summary>Reference audit</summary>

- **C1 — support-chat agent (Anthropic direct).** Clean. The cache shape is in canonical stable-to-volatile order; breakpoints are explicitly placed at the end of each stable block plus a rolling #4 before the current user turn (the chapter's "canonical pattern" verbatim); the tool schemas are serialised with `sort_keys=True` and the change log remembers the specific bug that forced this discipline; weekly cadence on a 20-QPS surface is well above 10× the 5-minute TTL; the alert threshold + window match the chapter's named shape. Change log carries per-version dip forecasts.

- **C2 — writing-assistant (OpenAI direct).** Failure modes **1** (system prompt contains `Current date: {{today}}` — the chapter's named anti-pattern verbatim; `{{today}}` is per-request-varying and sits above everything, so no byte identity exists and nothing caches), **3** (0.2 QPS surface with OpenAI's best-effort minutes-level TTL and a *daily* 07:00 UTC release — cadence is faster than 10× the TTL on a surface this low-QPS; the chapter: *"a prompt versioned hourly on a low-traffic feature never hits its own cache"* — this is the same shape at a slower cadence, which still fails the 10× rule on a sub-QPS surface), **5** (metrics section says "target TBD"; no alert), **7** (release cadence names the time of day but no edit discipline for intra-release changes). **Fix (smallest):** move `{{today}}` out of the system prompt (either into the user turn or into a tool call); write down an actual hit-ratio target and wire the alert; either slow the release cadence (weekly / biweekly) or extend the effective TTL by eliminating the daily re-render-even-if-config-unchanged; add the cache-preserving-edit rule.

- **C3 — code-review assistant (Anthropic / Bedrock).** Failure mode **2** (stable-prefix / volatile-suffix order is violated — the Current user turn, which is the diff under review, is placed *at the top* of the payload, and the system prompt, few-shot, and tool schemas follow; breakpoints #1, #2, #3 are then placed *after* the volatile user turn, which means no cached prefix can include anything — the first volatile byte is byte 0; chapter 02 §"Anti-patterns" — *"Cache breakpoints in the wrong order. Placing a breakpoint after a volatile block wastes the breakpoint"*). The metrics and alert sections are otherwise well-shaped; the problem is purely structural. **Fix:** invert the payload order — stable content (system prompt, tool schemas, static few-shot) at the top, breakpoints at the end of each stable block, conversation history rolling, current diff last. The current layout cannot hit cache regardless of TTL or cadence.

- **C4 — long-context agent (Gemini).** Clean. The chapter specifically names Gemini's `context_cache` as *"more like a 'materialised prompt' — worth the setup for genuinely long-lived context (long documents, code repositories, static tool schemas)"* — and this doc uses it exactly that way, with a 24-hour user-managed TTL matched to the agent's session-length pattern. The byte-offset table is in stable-to-volatile order, the long-lived retrieved context sits above conversation history and the user turn (which is correct), and the change log remembers the specific low-TTL mistake in v1→v2 (hit ratio 0.31 → 0.74 after extending TTL to match session length). Polish: the "new tool schemas append at the end of the tool-schemas block" line is slightly ambiguous because downstream bytes do shift — the Change log handles it in practice, but a stricter version would add tool schemas only at version bumps.

- **C5 — internal Q&A bot (Anthropic direct).** Failure modes **3** (0.3 QPS surface with Anthropic's default 5-min TTL and a daily release cadence — daily is slower than hourly, but 10× the TTL on a sub-QPS surface is more like weekly; the cache will not warm between daily releases; chapter 02 is specific: *"On a 0.5-QPS feature with the same 5-minute TTL, the cache almost never has time to warm; either extend the TTL (Anthropic's 1-hour beta, Gemini's explicit lifetimes) or slow the cadence"*), **4** (no cache-write ratio target in metrics; on a surface whose traffic pattern will almost certainly write-then-TTL-expire-before-read within the Anthropic TTL, the write-cost thrash is the likely failure mode and the doc has not planned for it), **5** (no alert, dashboard "planned"), **6** (tool schemas are *"built from `os.environ` items; order varies"* — non-deterministic payload; chapter 02's named anti-pattern), **7** (release cadence runs daily without an explicit edit discipline; the daily CI re-renders *"from the latest config (which may or may not have changed)"* — any config churn will invalidate the cache even when no human edit shipped). **Fix:** reject; this doc has four stacked failures. The minimum reshape: (a) stabilise tool-schema ordering with `sort_keys=True` or an explicit sorted iteration; (b) extend TTL to 1h (Anthropic extended TTL) *or* slow the release cadence to weekly; (c) add a cache-write ratio target and a monitoring alert; (d) remove the "re-render daily regardless of whether the config changed" from the CI job (release only when the content changed, and cache-preserving edits only intra-release).

- **C6 — multi-tenant summariser (Anthropic / Bedrock with Anthropic-direct fallback).** Clean. Chapter 02's rolling-breakpoint pattern applied per tenant (#4 is tenant-specific and TTL-extended to 1h); the tool-schema ordering is pinned; the release cadence is weekly on Thursdays with an explicit choice *not* to deploy on Monday because of the tenant upload burst (an above-average piece of craft — cadence is a traffic-aware decision, not a calendar one); metrics split overall vs top-10 tenants, so the long-tail tenants that will not re-read within TTL are called out as an accepted trade-off rather than hidden; the alert catches both the hit-ratio floor and the write-ratio ceiling; the fallback-to-Anthropic-direct path uses the same breakpoint placements (so the fallback does not thrash the cache). Polish: the fallback's cache lifetime is a fresh warm-up from the primary's perspective (different provider endpoint); a reviewer could ask the author to add a note on expected hit-ratio behaviour during fallback, but the omission is a polish, not a failure.

Clean set: **C1, C4, C6**. (Three of six. C2 and C5 are rejected on stacked anti-patterns including the chapter's most emblematic one — timestamp in the system prompt / non-deterministic tool-schema ordering. C3 is a single but load-bearing miss — the entire cache shape is upside-down.)

</details>

If your audit misses any item on the reference, the gap is the reflex to work on. The common ones:

- **Reading C2's `{{today}}` as "obviously templated, the model sees the rendered value."** Yes, it is rendered — which is exactly why it is volatile per request. The rendered byte string varies each day and (once the per-request granularity is factored in) each request. The cache sees the rendered bytes, not the template. Chapter 02 is explicit.
- **Missing C3's payload-order inversion.** The breakpoints look fine *in isolation*, but a breakpoint is only useful if the *prefix up to that breakpoint* is cacheable; a breakpoint after a volatile section caches nothing. The question to ask is "what is above this breakpoint?" — not "is a breakpoint present?"
- **Accepting C5's `os.environ`-sourced tool schemas as "probably fine in practice."** The chapter is explicit: `set` iteration, `os.environ` dumps, and database iteration are all cache killers because their byte representation varies. The fix (`sort_keys=True` or an explicit sorted list) is one line; the alternative is a silently non-caching surface.
- **Letting C5's "no alert — dashboard planned" stand as a draft.** Chapter 02: *"Without that, the cache is a hope."* An unmonitored cache is not an optimisation — it is a bet the team cannot measure.
- **Reading C6's per-tenant long-tail write-ratio exemption as a leak.** The chapter's guidance (write ratio ≤ 0.05) is a *steady-state target*; a named carve-out ("the long-tail tenants will not re-read within TTL and we have priced that") is a deliberate trade-off recorded in the doc rather than an unnoticed thrash — a sign of maturity, not a failure.

**Checkpoint:** `audit.md` has six entries covering C1–C6. Each entry either names at least one failure mode with its rubric number and offers the smallest fix, or says "clean" and walks the required-fields checklist that clears it.

## Step 6 — Write the summary

Open `summary.md` and produce a two-part artefact.

**Part 1 — the file × failure-mode matrix.** One row per file, columns for the seven failure modes (1–7). Mark cells with `x` (violates) or blank (clean). A clean row has no `x`s.

```markdown
| File | 1 volatile-above | 2 order-wrong | 3 cadence/TTL | 4 write-cost | 5 no-target/alert | 6 non-det | 7 no-edit-discipline |
|------|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| C1   |   |   |   |   |   |   |   |
| C2   | x |   | x |   | x |   | x |
| C3   |   | x |   |   |   |   |   |
| C4   |   |   |   |   |   |   |   |
| C5   |   |   | x | x | x | x | x |
| C6   |   |   |   |   |   |   |   |
```

(Your matrix should match the reference unless you spotted something extra — it is fine to be stricter; the drill is about not being more permissive.)

**Part 2 — the honest paragraph.** One short paragraph (three to five sentences) answering: *which of the seven failure modes were you most tempted to let slide, and what argument did you have to overrule?* Example shape, in your own words:

> "C5's `os.environ`-sourced tool schemas were the easiest to let slide — in modern Python, `os.environ` iteration order is in practice stable for a given process, and the team may well have been getting away with it. What I had to remind myself is that cache-identity is byte-identity, and any process that re-starts, re-deploys, or loads a slightly different environment will produce a different byte order and a silent cache-miss for that run — the kind of regression that never pages because nothing errored. The chapter calls this out as a named anti-pattern for a reason: the fix (`sort_keys=True`) is one line and the alternative is a surface that caches sporadically for reasons nobody can debug."

That paragraph is the reflex the drill cements. The failure mode you are tempted to forgive is the one that ships to production.

## Checkpoint (lab-level)

You are done when all of the following hold:

1. `audit.md` has six entries covering C1–C6. Each entry either names at least one failure mode with its rubric number and offers the smallest fix, or says "clean" and walks the required-fields checklist that clears it.
2. The clean file(s) you picked are a subset of the reference set (C1, C4, C6).
3. `summary.md` has the file × failure-mode matrix and the honest paragraph.
4. You did not read the reference section before writing your audit.

If all four hold, you have the reflex chapter 02 asks for: *reading a cache-posture doc the way a reviewer will — not as "here's what the author designed," but as "here is the doc, here is the cache it claims to land, and here is the cache that will actually land when the surface ships."*

## Common failure modes to watch in your own run

- **Reading a templated timestamp as "will be fine, the value is small."** Byte identity is the mechanic; a small change above a breakpoint invalidates every downstream cache every request. The chapter's named anti-pattern — *"Timestamp in the system prompt"* — is specifically this.
- **Accepting breakpoints without checking what is above them.** A breakpoint after a volatile block caches nothing. Always trace from the top of the payload to the breakpoint — if a volatile byte sits above it, the breakpoint buys you zero.
- **Forgiving a mismatched cadence / TTL on a low-QPS surface because "the cache is technically turned on."** Chapter 02's 10× rule is the specific instrument — low-QPS surfaces need either extended TTL or slowed cadence; the posture doc has to name the choice.
- **Missing the cache-write-cost side of the ledger.** The hit-ratio target alone is not enough — on a bursty / low-TTL surface, a 0.7 hit-ratio with a 0.3 write-ratio can be a net loss. The chapter's write-ratio ceiling (≤ 0.05) is as load-bearing as the hit-ratio target.
- **Letting "no alert — dashboard planned" stand as a draft.** Without the alert on the ratio, the cache is a hope; the posture doc's purpose is to make it a measured property.
