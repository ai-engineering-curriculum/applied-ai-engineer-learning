# lab-01: Freshness Manifest Degradation Drill

**Estimated effort:** 45–60 minutes
**Covers:** [chapter 02 — The Freshness / Coverage / Permission Contract](../02-freshness-coverage-permission-contract.md), §"Writing the freshness SLO," §"The index-freshness manifest," §"Per-document freshness — the harder version," and §"What the surface does on breach"

## Objective

Build the reflex of turning an `index_freshness` manifest into the three concrete UX decisions the surface has to make for each generated answer: which cited sources render a staleness marker, which sources the surface must *suppress* (refuse to cite), and whether the whole answer gets a coverage warning banner. You will write a single pure function, exercise it against five fixtures that mirror the breach states named in chapter 02, and confirm each fixture lands in the right branch.

This is the narrow decision drill underneath [exercise-01](../exercises/exercise-01-retriever-contract-with-rag-engineer.md). The exercise asks you to write the full `retriever-contract.yaml`, the client, and three gates end-to-end; this lab isolates the per-source / per-passage freshness policy logic inside one of those gates, where the specific bug — "a degraded source silently drafted an answer" — actually lives.

## Prerequisites

- You have read [chapter 02](../02-freshness-coverage-permission-contract.md), especially §"The index-freshness manifest" and §"What the surface does on breach."
- Python 3.10+ and `pytest` installed (`pip install pytest` in a fresh venv is enough).
- ~45 minutes.

## Expected outputs

- A directory `~/mod-103-lab-01/` with:
  - `freshness.py` — your `assess_freshness(manifest, answer, policies)` implementation.
  - `test_freshness.py` — five pytest cases, one per fixture named below.
  - `log.md` — a short reflection matching each fixture to the chapter-02 behaviour it exercises.

## Step 1 — Create the workspace

```bash
mkdir -p ~/mod-103-lab-01
cd ~/mod-103-lab-01
python3 -m venv .venv
source .venv/bin/activate
pip install --quiet pytest
```

**Checkpoint:** `which python` points inside `.venv/`.

## Step 2 — Fix the input shapes

The function's inputs mirror the shapes already established in chapters 01 and 02. Create `freshness.py` and paste the dataclasses and type aliases first:

```python
# freshness.py
from dataclasses import dataclass, field
from typing import Literal

FreshnessState = Literal["healthy", "degraded", "stale"]

# Per the §"The index-freshness manifest" shape in chapter 02.
# Keyed by source id; this is what the retriever returns on every response.
IndexFreshness = dict[str, "SourceFreshness"]


@dataclass(frozen=True)
class SourceFreshness:
    last_refresh_completed_at: str   # ISO-8601 timestamp (opaque for this lab)
    current_lag_p95_seconds: int
    state: FreshnessState            # retriever-published state


# A citation on a sentence of the generated answer.
# `source_id` matches a key in the IndexFreshness manifest.
@dataclass(frozen=True)
class Citation:
    passage_id: str
    doc_id: str
    source_id: str
    passage_updated_at_seconds_ago: int | None = None  # per-passage freshness, optional


# Per-source policy table — what the contract says the surface does on breach.
# Mirrors the `on_degraded` row of the per-source SLO.
@dataclass(frozen=True)
class SourcePolicy:
    source_id: str
    # Soft bound: degraded state above this still renders a marker but is usable.
    marker_lag_seconds: int
    # Hard bound: a source over this lag is suppressed; the surface refuses to cite it.
    suppress_lag_seconds: int
    # Some surfaces have a per-passage age rule on top of the per-source state.
    max_passage_age_seconds: int | None = None


@dataclass(frozen=True)
class FreshnessAssessment:
    citations_needing_marker: list[Citation] = field(default_factory=list)
    suppressed_citations: list[Citation] = field(default_factory=list)
    # True if ANY cited source is currently degraded or suppressed — drives the banner.
    banner: bool = False
```

Notice three things about this shape, all load-bearing per chapter 02:

- `SourceFreshness.state` comes from the retriever, not a numeric threshold the surface invents.
- `SourcePolicy` carries the `on_degraded` numbers the contract pinned (chapter 02 §"Writing the freshness SLO").
- `Citation.passage_updated_at_seconds_ago` is optional — not every retriever supports per-passage freshness; the function must work in both modes (chapter 02 §"Per-document freshness — the harder version").

**Checkpoint:** `python -c "from freshness import SourcePolicy; print(SourcePolicy('x', 0, 0))"` prints without error.

## Step 3 — Write `assess_freshness`

Append to `freshness.py`:

```python
def assess_freshness(
    manifest: IndexFreshness,
    citations: list[Citation],
    policies: dict[str, SourcePolicy],
) -> FreshnessAssessment:
    """Return the per-citation markers, per-citation suppressions, and the
    answer-level banner flag given the retriever's freshness manifest and
    the contract's per-source policy table.

    Semantics (all four come from chapter 02):
      - Per-source state == 'stale' OR current_lag_p95_seconds >= suppress_lag_seconds
        -> the citation is suppressed. The surface refuses to render it. The
          banner fires.
      - Per-source state == 'degraded' OR current_lag_p95_seconds >= marker_lag_seconds
        -> the citation renders with a staleness marker. The banner fires.
      - Per-passage age > policy.max_passage_age_seconds (when both sides provide it)
        -> the passage is suppressed regardless of the source state. Banner fires.
      - A citation whose source is missing from the manifest is suppressed,
        fail-closed (chapter 02 §"What the surface does on breach").
    """
    needs_marker: list[Citation] = []
    suppressed: list[Citation] = []
    banner = False

    for c in citations:
        policy = policies.get(c.source_id)
        source = manifest.get(c.source_id)

        # Source entirely missing from the manifest — fail closed.
        if source is None or policy is None:
            suppressed.append(c)
            banner = True
            continue

        # Per-passage age rule, when both sides have an opinion.
        if (
            policy.max_passage_age_seconds is not None
            and c.passage_updated_at_seconds_ago is not None
            and c.passage_updated_at_seconds_ago > policy.max_passage_age_seconds
        ):
            suppressed.append(c)
            banner = True
            continue

        # Hard-suppress branch.
        if (
            source.state == "stale"
            or source.current_lag_p95_seconds >= policy.suppress_lag_seconds
        ):
            suppressed.append(c)
            banner = True
            continue

        # Marker branch.
        if (
            source.state == "degraded"
            or source.current_lag_p95_seconds >= policy.marker_lag_seconds
        ):
            needs_marker.append(c)
            banner = True
            continue

    return FreshnessAssessment(
        citations_needing_marker=needs_marker,
        suppressed_citations=suppressed,
        banner=banner,
    )
```

Three things *not* in the function, all deliberate per chapter 02:

- No raw ANN scores — freshness is a state + a bounded lag, not a score bucket.
- No hard-coded numeric threshold on `current_lag_p95_seconds` that the surface invented. All numbers come from the per-source `SourcePolicy` object — i.e. from the contract document.
- No "fail open" branch. A missing manifest entry suppresses the citation; the surface refuses to render a citation it cannot vouch for.

## Step 4 — Write the five fixture tests

Create `test_freshness.py`. Each fixture exercises exactly one chapter-02 behaviour; keep them small and literal.

```python
# test_freshness.py
from freshness import (
    Citation,
    FreshnessAssessment,
    SourceFreshness,
    SourcePolicy,
    assess_freshness,
)


POLICIES = {
    # Help centre: tolerate 15 min lag with a marker, suppress above 60 min.
    "helpcenter.acme.com": SourcePolicy(
        source_id="helpcenter.acme.com",
        marker_lag_seconds=900,
        suppress_lag_seconds=3600,
    ),
    # Tickets: tight lag budget — 2 min marker, 10 min suppress, 30-day passage age cap.
    "zendesk.tickets": SourcePolicy(
        source_id="zendesk.tickets",
        marker_lag_seconds=120,
        suppress_lag_seconds=600,
        max_passage_age_seconds=30 * 24 * 3600,
    ),
}


def _cite(source_id: str, passage_id: str = "p1", age: int | None = None) -> Citation:
    return Citation(
        passage_id=passage_id,
        doc_id=f"d-{passage_id}",
        source_id=source_id,
        passage_updated_at_seconds_ago=age,
    )


# -- Fixture 1: Healthy manifest, no markers, no banner. --
def test_fixture_1_all_healthy():
    manifest = {
        "helpcenter.acme.com": SourceFreshness("2026-12-13T14:00:00Z", 640, "healthy"),
        "zendesk.tickets":     SourceFreshness("2026-12-13T14:03:00Z",  90, "healthy"),
    }
    out = assess_freshness(manifest, [_cite("helpcenter.acme.com"), _cite("zendesk.tickets")], POLICIES)
    assert out == FreshnessAssessment()  # all defaults: no markers, no suppressions, no banner


# -- Fixture 2: One source 'degraded' -> marker + banner, not suppressed. --
def test_fixture_2_degraded_renders_marker():
    manifest = {
        "helpcenter.acme.com": SourceFreshness("2026-12-13T13:00:00Z", 1800, "degraded"),
        "zendesk.tickets":     SourceFreshness("2026-12-13T14:03:00Z",   90, "healthy"),
    }
    cit = _cite("helpcenter.acme.com")
    out = assess_freshness(manifest, [cit, _cite("zendesk.tickets")], POLICIES)
    assert out.citations_needing_marker == [cit]
    assert out.suppressed_citations == []
    assert out.banner is True


# -- Fixture 3: Lag above suppress bound -> hard-suppress regardless of state. --
def test_fixture_3_lag_above_suppress_bound_is_suppressed():
    manifest = {
        # State still says 'degraded' but the lag has crossed the suppress bound.
        "helpcenter.acme.com": SourceFreshness("2026-12-12T22:00:00Z", 60000, "degraded"),
    }
    cit = _cite("helpcenter.acme.com")
    out = assess_freshness(manifest, [cit], POLICIES)
    assert out.suppressed_citations == [cit]
    assert out.citations_needing_marker == []
    assert out.banner is True


# -- Fixture 4: Per-passage age rule overrides a healthy source state. --
def test_fixture_4_per_passage_age_overrides_source_state():
    manifest = {
        "zendesk.tickets": SourceFreshness("2026-12-13T14:03:00Z", 90, "healthy"),
    }
    # Passage is 60 days old; policy caps at 30 days.
    cit = _cite("zendesk.tickets", age=60 * 24 * 3600)
    out = assess_freshness(manifest, [cit], POLICIES)
    assert out.suppressed_citations == [cit]
    assert out.citations_needing_marker == []
    assert out.banner is True


# -- Fixture 5: Source missing from manifest -> fail closed. --
def test_fixture_5_missing_source_fails_closed():
    manifest = {
        # helpcenter is cited below but is NOT in the manifest at all.
        "zendesk.tickets": SourceFreshness("2026-12-13T14:03:00Z", 90, "healthy"),
    }
    cit = _cite("helpcenter.acme.com")
    out = assess_freshness(manifest, [cit], POLICIES)
    assert out.suppressed_citations == [cit]
    assert out.banner is True
```

Run the tests:

```bash
pytest -q test_freshness.py
```

Expected: **5 passed**.

**Checkpoint 1:** `pytest -q` prints `5 passed`. If a test fails:

- Fixture 1 failing → the healthy path is firing a marker or a banner anyway. Trace which branch the loop entered.
- Fixture 3 failing → you implemented `suppress_lag_seconds` as "state must be stale AND lag high" rather than "either suppresses." Chapter 02's rule is that a sufficiently high lag is a suppression regardless of state label.
- Fixture 4 failing → you checked per-passage age *after* the source-state branches. The per-passage rule has to win when the policy has set it, even on a healthy source (chapter 02 §"Per-document freshness — the harder version").
- Fixture 5 failing → the function is treating a missing manifest entry as "no information, so allow." That is the fail-open mistake chapter 02 warns about. Suppress.

## Step 5 — Prove the function won't hard-code a threshold

Chapter 01 §"Anti-patterns at the boundary" names "hard-coded score thresholds" as a specific failure. The same discipline applies to freshness numbers: no literal seconds in the function body — they all come from the `SourcePolicy` passed in.

Add a small structural check as `test_no_literals.py`:

```python
# test_no_literals.py
import re
from pathlib import Path


def test_assess_freshness_body_has_no_magic_seconds():
    src = Path("freshness.py").read_text()
    # Anything that looks like a 'seconds literal' in the function body is sus.
    body = src.split("def assess_freshness(")[1]
    # Allow 0 (default sentinel) and 1 (used nowhere here but a reasonable constant).
    # Reject any integer literal >= 60 inside the function body.
    bad = [m for m in re.findall(r"\b([0-9]{2,})\b", body) if int(m) >= 60]
    assert not bad, (
        "assess_freshness contains magic seconds literals: "
        f"{bad!r}. Every freshness bound belongs on the SourcePolicy passed in."
    )
```

Run:

```bash
pytest -q
```

Expected: **6 passed**. If `test_assess_freshness_body_has_no_magic_seconds` fails, you have a literal like `900` or `3600` inside `assess_freshness` — move it out onto the `SourcePolicy` and re-run. The surface never owns the number; the contract does.

**Checkpoint 2:** `pytest -q` prints `6 passed`.

## Step 6 — Reflect

Create `log.md` and write in plain prose (one or two sentences each):

```markdown
# mod-103 lab-01 — freshness assessment reflection

## Which chapter-02 behaviour does each fixture exercise?

- Fixture 1 (all healthy): ...
- Fixture 2 (degraded → marker): ...
- Fixture 3 (lag above suppress bound): ...
- Fixture 4 (per-passage age rule): ...
- Fixture 5 (missing source): ...

## What would I grep for in a code review?

If a teammate opens a PR that adds a new source to the contract, what is the
smallest check I would make on the diff to confirm the freshness assessment
still behaves correctly? (Hint: a new source must land in BOTH the `POLICIES`
map AND be declared in the retriever's manifest; a source in the manifest with
no matching policy currently lands in the fail-closed branch, which is safe but
means the source never renders at all.)
```

## Checkpoint (lab-level)

You are done when all of the following hold:

1. `pytest -q` prints `6 passed`.
2. `assess_freshness` contains no numeric freshness literal — every threshold is read from `SourcePolicy`.
3. A missing-source citation is suppressed, not rendered; the banner fires.
4. A per-passage age overage is suppressed even when the source's state is `healthy`.
5. `log.md` names which chapter-02 behaviour each fixture exercises, in your own words.

If all five hold, you have the reflex chapter 02 asks for: *the surface reads the contract's numbers, not its own. A freshness breach degrades the UX gracefully; a missing manifest entry fails closed.*

## Common failure modes to watch in your own run

- **Treating `current_lag_p95_seconds` as advisory and using only `state`.** If the retriever's state-labelling logic lags behind the lag counter, your surface will render answers that chapter 02 would have suppressed. Honour both signals.
- **Reading the bound out of a module-level constant inside `freshness.py`.** It passes the test today and breaks when the second surface arrives with different bounds. The policy is per-`SourcePolicy`, not per-module.
- **Returning `banner=True` only when there is a suppression.** A single degraded-but-usable source should still raise the banner, because the user needs to see it on the answer (chapter 02 §"What the surface does on breach").
- **Merging `citations_needing_marker` and `suppressed_citations` into one list "because the UI can tell them apart."** It cannot — suppressed citations must never reach the render layer. Keep the two lists disjoint.
- **Assuming the five fixtures are exhaustive.** They cover the chapter's core behaviours; a real deployment adds fixtures for the ACL-suppressed branch, the multi-source answer, the mixed-stratum case, etc. The lab is the reflex; production is the coverage.
