# lab-02: Failure-Class Classification Drill

**Estimated effort:** 45–60 minutes
**Covers:** [chapter 02 — The Tool-Call Error Taxonomy](../02-tool-call-error-taxonomy.md), §"Model-side: hallucinated arguments and phantom entities," §"Backend-side transient failures," §"Backend-side permanent failures," and §"Ambiguous outcomes: the 'did it happen?' case"

## Objective

Build the reflex of turning a raw tool-call failure into a *classified posture* in seconds, not minutes. You will write a single pure function `classify(failure)` that labels a tool-call failure as one of four buckets (model-side-schema, model-side-reference, backend-transient, backend-permanent) — plus the ambiguous case — and selects the correct runtime posture for each (`repair_once`, `retry_bounded`, `no_retry`, or `fail_closed_careful`). You will prove it against ten fixtures that mirror the failure shapes named in chapter 02.

This is the narrow classification drill underneath [exercise-02](../exercises/exercise-02-tool-error-handling-taxonomy.md). The exercise asks you to build the full `invoke_tool` runtime (retry policy, repair loop, fallback map, instrumentation) end-to-end; this lab isolates the one decision at the center — "which bucket is this failure, and what should the runtime do next?" — because the whole runtime is wrong if the classifier is wrong.

## Prerequisites

- You have read [chapter 02](../02-tool-call-error-taxonomy.md), especially §"The three failure sources," §"What counts as transient," and §"Ambiguous outcomes."
- Python 3.10+ and `pytest` installed (`pip install pytest` in a fresh venv is enough).
- ~45 minutes.

## Expected outputs

- A directory `~/mod-104-lab-02/` with:
  - `classify.py` — your `classify(failure) -> Classification` implementation.
  - `test_classify.py` — ten pytest cases, one per fixture named below.
  - `log.md` — a short reflection mapping each fixture to the chapter-02 section it exercises.

## Step 1 — Create the workspace

```bash
mkdir -p ~/mod-104-lab-02
cd ~/mod-104-lab-02
python3 -m venv .venv
source .venv/bin/activate
pip install --quiet pytest
```

**Checkpoint:** `which python` points inside `.venv/`.

## Step 2 — Fix the input shape

The classifier's input is a `Failure` record — the smallest shape that carries the signals chapter 02 says you need to decide: which tool, whether the handler ran, what the backend said, whether the operation was a write, and whether the tool shipped with an idempotency key. Create `classify.py` and paste:

```python
# classify.py
from dataclasses import dataclass
from typing import Literal

# The four buckets + the ambiguous case. The chapter distinguishes
# model-side-schema from model-side-reference because they share a posture
# (bounded repair) but have different repair messages.
Bucket = Literal[
    "model_side_schema",
    "model_side_reference",
    "backend_transient",
    "backend_permanent",
    "ambiguous",
]

# The four postures the runtime applies, one per bucket (ambiguous gets its
# own 'fail_closed_careful' posture per the chapter's §"Ambiguous outcomes").
Posture = Literal[
    "repair_once",          # one bounded sampled-model repair attempt
    "retry_bounded",        # exponential backoff, cap, honour Retry-After
    "no_retry",             # surface the structured error to the model as-is
    "fail_closed_careful",  # the "I couldn't confirm it went through" branch
]


@dataclass(frozen=True)
class Failure:
    tool_name: str

    # True if the tool is a write (side-effecting). Reads vs. writes matter
    # specifically for the 504/timeout case (chapter 02 §"What counts as
    # transient"): a timeout on a read is transient, on a write it depends
    # on idempotency.
    is_write: bool

    # True if the tool's schema requires an idempotency_key and the current
    # call carries one. Required to disambiguate transient vs. ambiguous on
    # a write-tool timeout (chapter 02 §"Ambiguous outcomes").
    has_idempotency_key: bool

    # Did the tool's handler even get to execute? For schema or reference
    # failures the handler never ran; for backend failures it did.
    handler_ran: bool

    # Short tag of what went wrong. One of a small enum the classifier reads;
    # the real runtime builds this from exception type + upstream status code.
    signal: Literal[
        "schema_violation",         # args failed the Pydantic / JSON-Schema check
        "reference_miss",           # arg named an ID that doesn't exist
        "business_rule",            # args parsed; backend rejected on a rule
        "forbidden",                # caller principal not permitted
        "not_found",                # entity does not exist (backend-reported)
        "conflict",                 # entity in state that disallows the op
        "http_502_503_504",         # upstream outage-shaped error
        "http_429_with_retry_after",  # upstream rate-limited
        "network_timeout_no_response",  # connection dropped mid-flight
        "http_500_with_mutation",   # 500 after the backend mutated state
    ]


@dataclass(frozen=True)
class Classification:
    bucket: Bucket
    posture: Posture
```

Notice three things about this shape, all load-bearing per chapter 02:

- `is_write` and `has_idempotency_key` are separate fields. A read-tool timeout is always transient; a write-tool timeout is transient *only if* the idempotency key is present. Chapter 02 §"What counts as transient."
- `signal` is a small closed enum, not a free-text error string. The real runtime derives `signal` from the exception type and the upstream status code; the classifier reads the labelled signal, not the raw exception. Classifying on free text is how two different incidents look like one incident in the dashboards.
- `handler_ran` is distinct from `signal`. A `schema_violation` and a `reference_miss` both mean the side effect did not happen; the classifier uses this field as the guard that nothing mutated.

**Checkpoint:** `python -c "from classify import Failure; print(Failure('x', False, False, False, 'schema_violation'))"` prints without error.

## Step 3 — Write `classify`

Append to `classify.py`:

```python
def classify(failure: Failure) -> Classification:
    """Return the (bucket, posture) for a tool-call failure.

    The decision table comes from chapter 02 directly:

      - Schema / reference misses are model-side, posture 'repair_once'.
      - 502 / 503 / 504 / 429 / connection-reset-on-a-read are transient.
      - 502 / 503 / 504 / connection-reset-on-a-WRITE *with* an idempotency
        key are transient; *without* one they are ambiguous.
      - 500 after the backend mutated state is NOT transient under any
        condition — chapter 02 §"What counts as transient," 'Not transient'.
      - not_found / forbidden / conflict / business_rule are permanent.
    """
    s = failure.signal

    # Model-side (handler never ran).
    if s == "schema_violation":
        return Classification("model_side_schema", "repair_once")
    if s == "reference_miss":
        return Classification("model_side_reference", "repair_once")

    # Backend permanent — the handler ran and the backend refused.
    if s in ("forbidden", "not_found", "conflict", "business_rule"):
        return Classification("backend_permanent", "no_retry")

    # 500 after a mutation: never retry. Chapter 02 is explicit about this.
    if s == "http_500_with_mutation":
        if failure.has_idempotency_key:
            # Even with a key, the backend has mutated state; the runtime
            # should treat this as ambiguous and let on-call reconcile.
            return Classification("ambiguous", "fail_closed_careful")
        return Classification("ambiguous", "fail_closed_careful")

    # Rate-limited: transient, honour Retry-After at the retry-policy layer.
    if s == "http_429_with_retry_after":
        return Classification("backend_transient", "retry_bounded")

    # Outage-shaped upstream errors and connection drops.
    if s in ("http_502_503_504", "network_timeout_no_response"):
        if not failure.is_write:
            # Timeouts on a read are transient (chapter 02).
            return Classification("backend_transient", "retry_bounded")
        # Writes: depends on idempotency.
        if failure.has_idempotency_key:
            return Classification("backend_transient", "retry_bounded")
        return Classification("ambiguous", "fail_closed_careful")

    raise ValueError(f"Unknown signal: {s}")
```

Four things *not* in this function, all deliberate per chapter 02:

- No retry decisions. The classifier labels; the retry policy (exercise-02's deliverable) decides how many attempts fit in the remaining budget.
- No repair-message construction. The classifier labels; `describe_errors` (chapter 01) builds the sanitised constraint message for `repair_once`.
- No special-casing by `tool_name`. If `search_articles` needs a different posture than `list_recent_outages` on the *same* signal, that is a per-surface policy on top of the classifier — not a conditional baked into classification.
- No "unknown" bucket. An unrecognised `signal` raises, because an unclassified failure in production is itself a bug — it tells you the signal enum needs a new entry.

## Step 4 — Write the ten fixture tests

Create `test_classify.py`. Each fixture exercises exactly one chapter-02 behaviour; keep them small and literal.

```python
# test_classify.py
from classify import Classification, Failure, classify


def _f(signal: str, *, is_write: bool = False, idem: bool = False,
       handler_ran: bool = True, tool: str = "t") -> Failure:
    return Failure(
        tool_name=tool,
        is_write=is_write,
        has_idempotency_key=idem,
        handler_ran=handler_ran,
        signal=signal,
    )


# -- Fixture 1: schema violation -> model-side-schema, repair_once --
def test_f1_schema_violation_repairs():
    out = classify(_f("schema_violation", handler_ran=False))
    assert out == Classification("model_side_schema", "repair_once")


# -- Fixture 2: reference miss -> model-side-reference, repair_once --
def test_f2_reference_miss_repairs():
    out = classify(_f("reference_miss", handler_ran=False))
    assert out == Classification("model_side_reference", "repair_once")


# -- Fixture 3: 504 on a READ -> backend-transient, retry_bounded --
def test_f3_504_on_read_is_transient():
    out = classify(_f("http_502_503_504", is_write=False))
    assert out == Classification("backend_transient", "retry_bounded")


# -- Fixture 4: 504 on a WRITE with idempotency key -> transient --
# This is the exercise-02 incident shape: the duplicate-invite incident
# would not have fired if the idempotency key had been present.
def test_f4_504_on_write_with_idempotency_is_transient():
    out = classify(_f("http_502_503_504", is_write=True, idem=True))
    assert out == Classification("backend_transient", "retry_bounded")


# -- Fixture 5: 504 on a WRITE without idempotency key -> AMBIGUOUS --
# This is the duplicate-invite incident. Retrying blind doubles the effect;
# failing closed is correct but the user needs the careful "couldn't confirm"
# message, not a generic error.
def test_f5_504_on_write_without_idempotency_is_ambiguous():
    out = classify(_f("http_502_503_504", is_write=True, idem=False))
    assert out == Classification("ambiguous", "fail_closed_careful")


# -- Fixture 6: 429 with Retry-After -> transient --
def test_f6_429_is_transient():
    out = classify(_f("http_429_with_retry_after"))
    assert out == Classification("backend_transient", "retry_bounded")


# -- Fixture 7: forbidden -> permanent, no_retry --
def test_f7_forbidden_is_permanent():
    out = classify(_f("forbidden"))
    assert out == Classification("backend_permanent", "no_retry")


# -- Fixture 8: not_found -> permanent, no_retry --
def test_f8_not_found_is_permanent():
    out = classify(_f("not_found"))
    assert out == Classification("backend_permanent", "no_retry")


# -- Fixture 9: conflict ("already refunded") -> permanent, no_retry --
def test_f9_conflict_is_permanent():
    out = classify(_f("conflict"))
    assert out == Classification("backend_permanent", "no_retry")


# -- Fixture 10: 500 after mutation -> AMBIGUOUS, no retry even w/ key --
# Chapter 02 §"What counts as transient," 'Not transient' bullet: a 500 from
# an upstream that mutated state before failing is not safe to retry.
def test_f10_500_with_mutation_is_ambiguous():
    out = classify(_f("http_500_with_mutation", is_write=True, idem=True))
    assert out == Classification("ambiguous", "fail_closed_careful")
```

Run the tests:

```bash
pytest -q test_classify.py
```

Expected: **10 passed**. If a test fails:

- Fixture 3 failing → you classified a read-tool timeout as ambiguous. Ambiguous applies only to *writes* without an idempotency key. A read can be retried freely because it has no side effect to double.
- Fixture 4 failing → you ignored `has_idempotency_key` on a write-tool timeout. The idempotency key is exactly the signal that converts the ambiguous case into a clean transient — chapter 02 §"Ambiguous outcomes."
- Fixture 5 failing → you classified a write-tool timeout without idempotency as transient. Retrying blind is one of the chapter's named anti-patterns ("Blanket retry") and the mechanism behind the duplicate-invite incident the exercise narrative references.
- Fixture 10 failing → you treated `http_500_with_mutation` as transient because "it's a 500." Chapter 02 is explicit: a 500 after a mutation is not safe to retry under any condition; the idempotency key does not rescue it.

**Checkpoint 1:** `pytest -q` prints `10 passed`.

## Step 5 — Prove the classifier is exhaustive

A classifier that returns a bucket for *every* signal is one that will never surprise you at 2 a.m. with an unlabelled failure. The reverse — a classifier with a silent fallthrough — is how "weird production failures that don't fit our dashboard" accumulate. Add a lint-style check as `test_exhaustiveness.py`:

```python
# test_exhaustiveness.py
import pytest

from classify import Failure, classify

# Enumerate every signal value the Failure type's enum admits.
# When chapter 02 flags a new failure shape, this list grows AND classify()
# must grow at the same time.
ALL_SIGNALS = [
    "schema_violation",
    "reference_miss",
    "business_rule",
    "forbidden",
    "not_found",
    "conflict",
    "http_502_503_504",
    "http_429_with_retry_after",
    "network_timeout_no_response",
    "http_500_with_mutation",
]


@pytest.mark.parametrize("signal", ALL_SIGNALS)
def test_every_signal_classifies_somehow(signal):
    # Write-tool, no idempotency key is the hardest shape; every signal must
    # still return a Classification (never raise, never fall through).
    f = Failure(
        tool_name="t",
        is_write=True,
        has_idempotency_key=False,
        handler_ran=signal not in ("schema_violation", "reference_miss"),
        signal=signal,
    )
    out = classify(f)
    assert out.bucket in {
        "model_side_schema",
        "model_side_reference",
        "backend_transient",
        "backend_permanent",
        "ambiguous",
    }
    assert out.posture in {
        "repair_once", "retry_bounded", "no_retry", "fail_closed_careful",
    }
```

Run:

```bash
pytest -q
```

Expected: **20 passed** (10 fixtures + 10 parametrised exhaustiveness checks). If `test_every_signal_classifies_somehow` fails on a specific signal, the classifier has a hole — add the branch for that signal before you touch anything else.

**Checkpoint 2:** `pytest -q` prints `20 passed`.

## Step 6 — Reflect

Create `log.md` and write in plain prose (one or two sentences each):

```markdown
# mod-104 lab-02 — failure-class classification reflection

## Which chapter-02 behaviour does each fixture exercise?

- Fixture 1 (schema violation): ...
- Fixture 2 (reference miss): ...
- Fixture 3 (504 on read): ...
- Fixture 4 (504 on write with idempotency): ...
- Fixture 5 (504 on write without idempotency): ...
- Fixture 6 (429 with Retry-After): ...
- Fixture 7 (forbidden): ...
- Fixture 8 (not_found): ...
- Fixture 9 (conflict): ...
- Fixture 10 (500 with mutation): ...

## What would I grep for in a code review?

If a teammate opens a PR that adds a new tool to the registry, what is the
smallest check I would make on the diff to confirm failures from the new
tool classify correctly? (Hint: every side-effecting tool in the registry
must have `requires_idempotency_key=True` — otherwise fixture 5's classifier
branch fires in production and the user sees "I couldn't confirm it went
through" on every transient network hiccup.)
```

## Checkpoint (lab-level)

You are done when all of the following hold:

1. `pytest -q` prints `20 passed`.
2. `classify()` has no silent fallthrough — the unknown-signal branch raises.
3. A 504 on a write with `has_idempotency_key=True` is `backend_transient` (not `ambiguous`), and the same signal with `has_idempotency_key=False` is `ambiguous` (not `backend_transient`).
4. `http_500_with_mutation` is `ambiguous` regardless of the idempotency-key field.
5. `log.md` names which chapter-02 behaviour each fixture exercises, in your own words.

If all five hold, you have the reflex chapter 02 asks for: *every failure lands in one of five buckets, every bucket maps to one of four postures, and the idempotency key is the signal that turns a scary ambiguous case into a cleanly retryable one.*

## Common failure modes to watch in your own run

- **Retrying on `http_500_with_mutation` because "500 is a server error."** Chapter 02 names this specifically as "not transient, even when the error code suggests otherwise." The mutation has happened; retrying either duplicates it (without a key) or confuses the backend (with a key already consumed). The careful user-facing message is the right surface.
- **Collapsing `model_side_schema` and `model_side_reference` into one bucket.** They share a posture (`repair_once`) but the *repair message* differs: a schema violation gets a constraint description from `describe_errors`; a reference miss gets "must be an existing order_id for this tenant" and — critically — **not** a list of nearby IDs the model could guess against. Keep the buckets separate in the classifier so the repair layer can key off them.
- **Returning `no_retry` for everything you aren't sure about.** "When in doubt, don't retry" is a reasonable default for the *retry policy*, but at the classifier layer you need the right bucket. A `conflict` is permanent (the entity's state will not change on retry); a `503` is transient (the upstream may be healthy in 500 ms). Mislabelling costs you either duplicate writes or an unused recovery path.
- **Parameterising the classifier on `tool_name`.** The fix for "this tool needs a different posture" is a per-surface policy wrapper around the classifier, not a conditional inside it. A classifier that branches on tool names will grow one branch per incident and will be impossible to reason about by week six.
- **Assuming the ten fixtures are exhaustive.** They cover the chapter's named shapes; a real deployment adds fixtures for the `schema_violation` → repair-also-fails path, the circuit-breaker-tripped path, the per-tool-cap-tripped path, and more. The lab is the reflex; production is the coverage.
