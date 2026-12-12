# lab-01: Cache-Key Prefix Hash Drill

**Estimated effort:** 45–60 minutes
**Covers:** [chapter 01 — Cache-Aware Prompt Design](../01-cache-aware-prompt-design.md)

## Objective

Build the reflex of knowing — before hitting a provider — which edits to a prompt will silently invalidate the cached prefix. You will render a small four-block prompt, compute a SHA-256 of the cache-key region (blocks 1–3), then introduce each of the six named anti-patterns from chapter 01 one at a time and observe exactly which rendering changes flip the hash. No API key is needed; the whole lab runs locally with Python's standard library.

This is a mechanical drill. It complements but does not duplicate [exercise-01](../exercises/exercise-01-prompt-cache-aware-system-prompt.md), which asks you to refactor a messy real-shaped prompt end-to-end and measure actual cached-token counts against a provider.

## Prerequisites

- You have read [chapter 01](../01-cache-aware-prompt-design.md), especially §"Structuring the prompt for cacheability" and §"Explicit anti-patterns."
- You have Python 3.10+ available on `PATH`.
- You have ~45 minutes of uninterrupted time.

## Expected outputs

- A directory `~/mod-102-lab-01/` with:
  - `render.py` — the prompt renderer (you will write it).
  - `probe.py` — the harness that mutates one input at a time and prints the hash diff.
  - `log.md` — a table recording, for each of the six anti-pattern mutations, whether the block-1–3 hash changed.

## Step 1 — Create the workspace

```bash
mkdir -p ~/mod-102-lab-01
cd ~/mod-102-lab-01
```

Expected: `~/mod-102-lab-01` exists and is your working directory.

## Step 2 — Write the baseline renderer

Create `render.py` with a minimal four-block renderer. The renderer takes a dict of inputs and returns `(cache_key_region, tail)` as two separate strings, so we can hash the cache-key region independently.

```python
# render.py
import json
from hashlib import sha256
from typing import Any


STABLE_SYSTEM_PROMPT = """\
You are a helpdesk reply-drafting assistant. Draft replies that are concise
(2-5 sentences), do not promise refunds or credits without checking policy,
and cite the policy passage id in square brackets after any policy claim.
If you are unsure, say so. Do not invent policy.
"""

TOOLS = [
    {
        "name": "lookup_policy",
        "description": "Look up a policy passage by topic.",
        "input_schema": {
            "type": "object",
            "properties": {"topic": {"type": "string"}},
            "required": ["topic"],
            "additionalProperties": False,
        },
    },
    {
        "name": "lookup_ticket_history",
        "description": "Fetch prior replies on a ticket.",
        "input_schema": {
            "type": "object",
            "properties": {"ticket_id": {"type": "string"}},
            "required": ["ticket_id"],
            "additionalProperties": False,
        },
    },
]

FEW_SHOT = [
    {"email": "My subscription renewed and I was not warned.",
     "draft": "Thanks for flagging this. Our renewal policy requires notice 30 days in advance [P-137]; let me check whether that was sent on your account and get back to you."},
    {"email": "Where is my refund?",
     "draft": "I see your refund request from last Tuesday. Refunds process in 5-10 business days on the card of origin [P-204]. I will confirm status with billing and reply once I have an update."},
]


def canonical_json(obj: Any) -> str:
    """Deterministic JSON: sorted keys, stable separators, no trailing newline."""
    return json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=False)


def render(inputs: dict) -> tuple[str, str]:
    """Return (cache_key_region, tail). The cache_key_region is blocks 1-3."""
    # Block 1 - stable role / policy.
    block1 = STABLE_SYSTEM_PROMPT

    # Block 2 - stable structural artefacts (tools + few-shot).
    tools_str = canonical_json(inputs["tools"])
    few_shot_str = "\n".join(
        f"Q: {ex['email']}\nA: {ex['draft']}" for ex in inputs["few_shot"]
    )
    block2 = f"TOOLS:\n{tools_str}\n\nEXAMPLES:\n{few_shot_str}\n"

    # Block 3 - conversation-scoped (retrieved passages).
    passages_str = "\n".join(
        f"[{p['id']}] {p['text']}" for p in inputs["retrieved_passages"]
    )
    block3 = f"POLICY PASSAGES FOR THIS CONVERSATION:\n{passages_str}\n"

    # Block 4 - per-request tail.
    tail = f"CUSTOMER EMAIL:\n{inputs['customer_email']}\n"

    cache_key_region = f"{block1}\n{block2}\n{block3}"
    return cache_key_region, tail


def hash_prefix(cache_key_region: str) -> str:
    return sha256(cache_key_region.encode("utf-8")).hexdigest()[:12]


if __name__ == "__main__":
    baseline_inputs = {
        "tools": TOOLS,
        "few_shot": FEW_SHOT,
        "retrieved_passages": [
            {"id": "P-137", "text": "Renewals require 30 days notice."},
            {"id": "P-204", "text": "Refunds process in 5-10 business days."},
        ],
        "customer_email": "Please cancel my renewal and refund the charge.",
    }
    prefix, tail = render(baseline_inputs)
    print(f"baseline prefix hash: {hash_prefix(prefix)}")
    print(f"prefix length: {len(prefix)} bytes")
    print(f"tail length: {len(tail)} bytes")
```

Run it:

```bash
python render.py
```

Expected output (your hash will be the same across runs):

```
baseline prefix hash: <12 hex chars, stable>
prefix length: <~700-900 bytes>
tail length: <~60-80 bytes>
```

**Checkpoint:** run `python render.py` **twice** and confirm the hash is identical on both runs. If it isn't, the renderer is non-deterministic — most often because a dict is being serialised without `sort_keys=True`, or the few-shot list is being shuffled. Fix before moving on.

## Step 3 — Write the probe harness

Create `probe.py`. It applies a labelled *mutation* to the baseline inputs and reports whether the cache-key hash changes.

```python
# probe.py
import copy
from datetime import datetime, timezone
from render import TOOLS, FEW_SHOT, render, hash_prefix


BASELINE = {
    "tools": TOOLS,
    "few_shot": FEW_SHOT,
    "retrieved_passages": [
        {"id": "P-137", "text": "Renewals require 30 days notice."},
        {"id": "P-204", "text": "Refunds process in 5-10 business days."},
    ],
    "customer_email": "Please cancel my renewal and refund the charge.",
    # The following three inputs are NOT read by the baseline renderer.
    # Some mutations below will splice them into the cache-key region on purpose.
    "tenant_name": "Acme",
    "trace_id": "8a3f2b1c",
    "current_time_utc": "2026-12-12T14:32:07Z",
}


def mutation_identity(inputs: dict) -> dict:
    """Control: no change. Hash must be identical to baseline."""
    return inputs


def mutation_change_tail_only(inputs: dict) -> dict:
    """Change block 4 (customer email). Hash must NOT change — tail is out of the key."""
    inputs = copy.deepcopy(inputs)
    inputs["customer_email"] = "Different customer question."
    return inputs


# -- The six named anti-patterns from chapter 01 --

def mutation_inject_timestamp(inputs: dict) -> dict:
    """Anti-pattern 1: chatty timestamp in the system prompt region.
    We simulate it by prepending a timestamp to the tools block."""
    inputs = copy.deepcopy(inputs)
    inputs["tools"] = [{"_debug_time": inputs["current_time_utc"]}] + inputs["tools"]
    return inputs


def mutation_inject_tenant(inputs: dict) -> dict:
    """Anti-pattern 2: per-tenant policy inlined. We splice tenant name into block 3."""
    inputs = copy.deepcopy(inputs)
    inputs["retrieved_passages"] = [
        {"id": "TENANT", "text": f"You are {inputs['tenant_name']}'s assistant."}
    ] + inputs["retrieved_passages"]
    return inputs


def mutation_shuffle_few_shot(inputs: dict) -> dict:
    """Anti-pattern 3: randomised few-shot ordering."""
    inputs = copy.deepcopy(inputs)
    inputs["few_shot"] = list(reversed(inputs["few_shot"]))
    return inputs


def mutation_json_field_reorder(inputs: dict) -> dict:
    """Anti-pattern 4: JSON field-order drift.
    Simulated by RENAMING a tool argument — simulates a schema rename that
    'is semantically equivalent' but is a different byte sequence."""
    inputs = copy.deepcopy(inputs)
    # rename 'topic' -> 'topic_name' in the first tool
    tool = inputs["tools"][0]
    props = tool["input_schema"]["properties"]
    props["topic_name"] = props.pop("topic")
    tool["input_schema"]["required"] = ["topic_name"]
    return inputs


def mutation_inject_user_identity(inputs: dict) -> dict:
    """Anti-pattern 5: per-user identifier in the system prompt region.
    Simulate by injecting into the few-shot block."""
    inputs = copy.deepcopy(inputs)
    inputs["few_shot"] = [
        {"email": f"[user: {inputs['tenant_name']}/gold-tier] " + inputs["few_shot"][0]["email"],
         "draft": inputs["few_shot"][0]["draft"]},
    ] + inputs["few_shot"][1:]
    return inputs


def mutation_inject_trace_id(inputs: dict) -> dict:
    """Anti-pattern 6: content-hash / trace id injected for debugging."""
    inputs = copy.deepcopy(inputs)
    inputs["tools"] = [{"_trace": inputs["trace_id"]}] + inputs["tools"]
    return inputs


MUTATIONS = [
    ("control: identity",                   mutation_identity,           "NO"),
    ("control: change tail only",           mutation_change_tail_only,   "NO"),
    ("anti-pattern 1: timestamp injected",  mutation_inject_timestamp,   "YES"),
    ("anti-pattern 2: tenant inlined",      mutation_inject_tenant,      "YES"),
    ("anti-pattern 3: shuffled few-shot",   mutation_shuffle_few_shot,   "YES"),
    ("anti-pattern 4: JSON field renamed",  mutation_json_field_reorder, "YES"),
    ("anti-pattern 5: per-user identity",   mutation_inject_user_identity,"YES"),
    ("anti-pattern 6: trace id injected",   mutation_inject_trace_id,    "YES"),
]


def main():
    baseline_prefix, _ = render(BASELINE)
    baseline_hash = hash_prefix(baseline_prefix)
    print(f"baseline hash: {baseline_hash}")
    print()
    print(f"{'mutation':40s}  {'hash':12s}  changed  expected")
    print("-" * 80)
    for label, mutate, expected in MUTATIONS:
        prefix, _ = render(mutate(BASELINE))
        h = hash_prefix(prefix)
        changed = "YES" if h != baseline_hash else "NO"
        mark = "OK" if changed == expected else "**MISMATCH**"
        print(f"{label:40s}  {h:12s}  {changed:7s}  {expected}  {mark}")


if __name__ == "__main__":
    main()
```

Run it:

```bash
python probe.py
```

Expected output shape:

```
baseline hash: <hex>

mutation                                  hash          changed  expected
--------------------------------------------------------------------------------
control: identity                         <same hex>    NO       NO    OK
control: change tail only                 <same hex>    NO       NO    OK
anti-pattern 1: timestamp injected        <different>   YES      YES   OK
anti-pattern 2: tenant inlined            <different>   YES      YES   OK
anti-pattern 3: shuffled few-shot         <different>   YES      YES   OK
anti-pattern 4: JSON field renamed        <different>   YES      YES   OK
anti-pattern 5: per-user identity         <different>   YES      YES   OK
anti-pattern 6: trace id injected         <different>   YES      YES   OK
```

**Checkpoint:** every row prints `OK`. If any row prints `**MISMATCH**`, diagnose:

- A control row flipping the hash → the renderer is non-deterministic, or the "no change" mutation is accidentally touching the cache-key region.
- An anti-pattern row *not* flipping the hash → the mutation is landing in block 4 (tail), where the chapter's point is that it would be *safe*; re-aim the mutation at a cache-key block.

## Step 4 — Log your findings

Create `log.md` and fill in the following table from your `probe.py` output. For each anti-pattern, name **one concrete symptom** a production deployment would see if the mutation were introduced accidentally (e.g. "cost per request doubles overnight," "cache-hit ratio drops to 0 % on this surface," "cache fans out per tenant with no shared hits").

```markdown
# mod-102 lab-01 — anti-pattern hash log

| # | Anti-pattern          | Hash changed? | Production symptom                   |
|---|-----------------------|---------------|--------------------------------------|
| 1 | Chatty timestamp      | YES           | ...                                  |
| 2 | Per-tenant policy     | YES           | ...                                  |
| 3 | Shuffled few-shot     | YES           | ...                                  |
| 4 | JSON field reorder    | YES           | ...                                  |
| 5 | Per-user identity     | YES           | ...                                  |
| 6 | Trace id injected     | YES           | ...                                  |

## Reflection

- Which mutation would I have shipped by accident most easily? <one line>
- Which anti-pattern is the *hardest to catch in code review*? <one line and why>
```

## Step 5 — A small CI-style check

A real deploy pipeline needs the same reflex: diff the serialised prompt on every PR and flag any change to blocks 1–3 that wasn't intended. Add this script as `ci_hash.py`:

```python
# ci_hash.py
import sys
from render import render
from probe import BASELINE


def main():
    prefix, _ = render(BASELINE)
    # In real CI this would be read from a committed file and compared.
    expected = "<replace-with-your-baseline-hash>"
    from hashlib import sha256
    actual = sha256(prefix.encode("utf-8")).hexdigest()[:12]
    if actual != expected:
        print(f"CACHE-KEY REGION CHANGED: expected {expected}, got {actual}", file=sys.stderr)
        print("If this change is intentional, update the expected hash and note the reason", file=sys.stderr)
        print("in the PR description. If not, revert the prompt edit.", file=sys.stderr)
        sys.exit(1)
    print(f"cache-key region unchanged ({actual})")


if __name__ == "__main__":
    main()
```

Replace `<replace-with-your-baseline-hash>` with the hash `probe.py` printed. Run `python ci_hash.py` — it should print the "unchanged" line. Now edit `STABLE_SYSTEM_PROMPT` in `render.py` (change any character), re-run, and confirm the script exits non-zero with the "CACHE-KEY REGION CHANGED" message. Revert the edit when you are done.

**Checkpoint:** `ci_hash.py` exits 0 on the baseline and exits 1 on any edit to blocks 1–3. This is the shape of a deploy-time guard, as described in chapter 01 §"Observability: catching silent invalidations."

## Checkpoint (lab-level)

You are done when all of the following hold:

1. `render.py` produces a deterministic hash — identical across two consecutive runs with the same inputs.
2. `probe.py` prints `OK` on every row — all six anti-patterns flip the hash, both controls leave it stable.
3. `log.md` records a concrete production symptom for each anti-pattern in your own words.
4. `ci_hash.py` succeeds on the committed baseline and fails loudly on any edit that touches blocks 1–3.

If all four hold, you have the mechanical reflex the chapter asks for: edits that look harmless (a trace id "for debugging," a tenant name "for personalisation," a date header "so the model knows") are *mechanically* different cache keys, and the deploy-time hash diff is the only cheap defence.

## Common failure modes to watch in your own run

- **Treating `json.dumps(dict)` as deterministic.** It is only deterministic if `sort_keys=True` is set *and* every nested object follows the same rule. The lab uses `canonical_json`; do not switch to `json.dumps` with defaults "to simplify."
- **Rendering block 4 before block 3 by mistake.** The renderer order *is* the cache boundary. Flipping block order is anti-pattern-adjacent and will surprise you later.
- **Editing the `MUTATIONS` table to "fix" the control row.** If a control flips the hash, the renderer is broken, not the table. Trace the determinism bug first.
- **Taking the 12-char hash prefix as proof of anything.** 12 hex chars is enough for a lab drill; a production check uses the full digest. Do not deploy `ci_hash.py` as-is without widening the comparison to the full SHA-256.
