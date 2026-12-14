# lab-03: MCP Host Policy Gate Drill

**Estimated effort:** 45–60 minutes
**Covers:** [chapter 03 — MCP in a Product Agent](../03-mcp-in-a-product-agent.md), §"What crosses the boundary, and what the host controls," §"The security perimeter around an MCP integration" (parts 1 and 5), and the worked example "the triage co-pilot"

## Objective

Build the reflex of turning a raw MCP server catalog into the *catalog the model sees* by composing the four host-level policies chapter 03 names: **allowlist**, **rename / re-namespace**, **description override**, and **schema tightening** — plus the per-tool cap enforcement that lives at the same layer. You will write a single pure function `apply_host_policy(raw_catalog, policy)`, exercise it against six fixtures that mirror the breach shapes named in chapter 03, and confirm each fixture lands in the right branch.

This is the narrow decision drill underneath [exercise-03](../exercises/exercise-03-mcp-server-and-client-integration.md). The exercise asks you to write a Postgres MCP server, wire three servers into a real host, and ship SLOs and injection defences end-to-end; this lab isolates the one function inside that host where the "the host is the gate" invariant actually lives — the function that, if written wrong, re-exposes every anti-pattern chapter 03 is there to prevent.

## Prerequisites

- You have read [chapter 03](../03-mcp-in-a-product-agent.md), especially §"What crosses the boundary, and what the host controls" and the worked example "the triage co-pilot."
- Python 3.10+ and `pytest` installed (`pip install pytest` in a fresh venv is enough).
- ~45 minutes.

## Expected outputs

- A directory `~/mod-104-lab-03/` with:
  - `host_policy.py` — your `apply_host_policy(raw_catalog, policy)` implementation.
  - `test_host_policy.py` — six pytest cases, one per fixture named below.
  - `log.md` — a short reflection matching each fixture to the chapter-03 behaviour it exercises.

## Step 1 — Create the workspace

```bash
mkdir -p ~/mod-104-lab-03
cd ~/mod-104-lab-03
python3 -m venv .venv
source .venv/bin/activate
pip install --quiet pytest
```

**Checkpoint:** `which python` points inside `.venv/`.

## Step 2 — Fix the input shapes

The function's inputs mirror what a real MCP client hands the host after `tools/list`: a server-tagged catalog of `MCPTool` records, and a `HostPolicy` object describing the four decisions the host is responsible for. Create `host_policy.py` and paste the dataclasses first:

```python
# host_policy.py
from copy import deepcopy
from dataclasses import dataclass, field


# A tool as it comes off the wire from an MCP server's tools/list response.
# The server owns the name, description, and input_schema; the host owns
# everything that happens next.
@dataclass(frozen=True)
class MCPTool:
    server: str                     # e.g. "linear", "helpcenter", "postgres"
    name: str                       # e.g. "list_issues"
    description: str                # vendor-authored, possibly adversarial
    input_schema: dict              # JSON Schema dict, may be loose


# The host's per-surface policy for a single MCP boundary.
@dataclass(frozen=True)
class HostPolicy:
    # Per-server allowlist. A tool appears to the model only if its
    # (server, name) is listed here. Chapter 03 §"Allowlist."
    # Shape: {server: [tool_name, ...]}
    allowlist: dict

    # Per-tool description override, keyed by the FULLY-QUALIFIED name
    # ("mcp__<server>__<tool>"). Chapter 03 §"Description overrides."
    description_overrides: dict = field(default_factory=dict)

    # Per-tool schema tightening, keyed by the fully-qualified name.
    # Each value is a dict of fields the host REQUIRES in addition to the
    # server's required list (e.g. {"required_fields": ["idempotency_key"]})
    # plus a flag to force additionalProperties: false if the server
    # didn't set it. Chapter 03 §"Schema tightening."
    schema_tightenings: dict = field(default_factory=dict)

    # Per-tool per-turn call cap. Enforcement runs at the host, not the
    # server — chapter 03 §"Rate limits and cost blowups" and the
    # worked-example triage co-pilot's budgets.
    # Shape: {fully_qualified_name: int}
    per_tool_caps: dict = field(default_factory=dict)


# What the host hands to the model, after the policy runs.
@dataclass(frozen=True)
class ExposedTool:
    fully_qualified_name: str       # "mcp__linear__list_issues"
    description: str                # possibly overridden
    input_schema: dict              # possibly tightened
    per_turn_cap: int | None        # None = no cap
```

Notice three things about this shape, all load-bearing per chapter 03:

- The `ExposedTool.fully_qualified_name` always carries the `mcp__<server>__<tool>` convention. Chapter 03's worked example is explicit that logs, allowlists, and metrics key off this string — never the server-local `name`.
- The `allowlist` is keyed by `(server, name)` tuples, not by fully-qualified names alone. This is deliberate: a server that renames one of its tools next quarter does not accidentally "re-allowlist" into the surface because the pre-rename `mcp__<server>__<old_name>` no longer exists but the post-rename does.
- The `per_tool_caps` live in the same policy object as the allowlist and the overrides. The chapter's point is that these are all *host* decisions, reviewed together — a surface that ships a new allowlisted tool without also setting its per-turn cap is exactly the pathology chapter 03 names in the triage co-pilot example.

**Checkpoint:** `python -c "from host_policy import HostPolicy; print(HostPolicy({}))"` prints without error.

## Step 3 — Write `apply_host_policy`

Append to `host_policy.py`:

```python
def apply_host_policy(raw_catalog: list, policy: HostPolicy) -> list:
    """Apply the host's four policies — allowlist, rename, description
    override, schema tightening — plus per-tool caps, to a raw MCP catalog.

    Returns the list of ExposedTool records the model will see on this
    surface. Tools outside the allowlist are DROPPED, not warned about;
    the chapter's rule is that the catalog is the public API against the
    model, and anything that would reach the model must go through policy.

    Order of operations (deliberate):
      1) Filter by allowlist. Keep only (server, name) pairs the surface
         explicitly published. Tools outside the allowlist are gone.
      2) Rename / re-namespace to mcp__<server>__<name>. This is the
         identifier of record — logs, caps, overrides all key off it.
      3) Apply description override if present.
      4) Tighten the schema: force additionalProperties: false and add
         any required fields the host demanded (e.g. idempotency_key).
      5) Attach the per-turn cap from the policy (None if not set).

    Schema tightening is NARROWING — never loosening. Adding a required
    field is allowed; removing one would cause the server to reject the
    call and is not a host-layer decision.
    """
    exposed = []
    for tool in raw_catalog:
        # Step 1 — allowlist filter by (server, name) tuple.
        allowed_names = policy.allowlist.get(tool.server, [])
        if tool.name not in allowed_names:
            continue

        # Step 2 — re-namespace.
        fqn = f"mcp__{tool.server}__{tool.name}"

        # Step 3 — description override.
        description = policy.description_overrides.get(fqn, tool.description)

        # Step 4 — schema tightening.
        #  - deepcopy so we never mutate the server's catalog in place.
        schema = deepcopy(tool.input_schema)
        tightening = policy.schema_tightenings.get(fqn, {})
        # 4a: force additionalProperties: false on the outer object.
        if tightening.get("force_additional_properties_false", False):
            schema["additionalProperties"] = False
        # 4b: add required fields (never remove existing required entries).
        extra_required = tightening.get("required_fields", [])
        if extra_required:
            existing = schema.setdefault("required", [])
            # Preserve order, do not duplicate.
            for field_name in extra_required:
                if field_name not in existing:
                    existing.append(field_name)

        # Step 5 — per-turn cap.
        cap = policy.per_tool_caps.get(fqn)

        exposed.append(ExposedTool(
            fully_qualified_name=fqn,
            description=description,
            input_schema=schema,
            per_turn_cap=cap,
        ))

    return exposed
```

Three things *not* in this function, all deliberate per chapter 03:

- No "silent pass-through" branch. A tool outside the allowlist is dropped entirely; no warning message, no "pending review" flag. The chapter is explicit: the first injection attempt exploits the tool the surface didn't need but exposed anyway.
- No *loosening* of schemas. The host can only tighten (`additionalProperties: false`, more required fields). The one-way nature is what makes this safe to run at boot — a loosening would cause the server to reject every call that passed the host.
- No cross-tool policy (no "the model may call at most 10 MCP tools total"). That is a budget-layer concern (chapter 05), not a host-policy-gate concern. Keep the function narrow; the budget runs alongside.

## Step 4 — Write the six fixture tests

Create `test_host_policy.py`. Each fixture exercises exactly one chapter-03 behaviour; keep them small and literal.

```python
# test_host_policy.py
from host_policy import HostPolicy, MCPTool, apply_host_policy


# A small raw catalog standing in for what three servers would publish.
# Use the same LINEAR / HELPCENTER / POSTGRES shape as the chapter's worked
# example so the tests are directly comparable to the triage co-pilot.
RAW_CATALOG = [
    # Linear — a dozen tools in real life; three here, including one write
    # the allowlist will deliberately NOT include.
    MCPTool(
        server="linear",
        name="list_issues",
        description="List Linear issues.",
        input_schema={"type": "object", "properties": {"team_id": {"type": "string"}},
                      "required": ["team_id"]},
    ),
    MCPTool(
        server="linear",
        name="get_issue",
        description="Get a Linear issue by id.",
        input_schema={"type": "object", "properties": {"issue_id": {"type": "string"}},
                      "required": ["issue_id"]},
    ),
    MCPTool(
        server="linear",
        name="create_comment",
        description="Post a comment on an issue.",
        input_schema={"type": "object",
                      "properties": {"issue_id": {"type": "string"},
                                     "body": {"type": "string"}},
                      "required": ["issue_id", "body"]},
    ),
    MCPTool(
        server="linear",
        name="delete_issue",   # NOT allowlisted on this surface
        description="Delete an issue.",
        input_schema={"type": "object",
                      "properties": {"issue_id": {"type": "string"}},
                      "required": ["issue_id"]},
    ),
    # Helpcenter — vendor description is marketing copy.
    MCPTool(
        server="helpcenter",
        name="search_articles",
        description="The fastest search in tech! Blazing-fast docs lookup.",
        input_schema={"type": "object",
                      "properties": {"query": {"type": "string"}},
                      "required": ["query"]},
    ),
    # Postgres (our own server) — already tight.
    MCPTool(
        server="postgres",
        name="lookup_customer",
        description="Look up a customer by customer_id.",
        input_schema={
            "type": "object",
            "properties": {"customer_id": {"type": "string",
                                            "pattern": "^cus_[a-f0-9]{24}$"}},
            "required": ["customer_id"],
            "additionalProperties": False,
        },
    ),
]


# The triage co-pilot's host policy, straight from chapter 03's worked
# example (slimmed to this lab's catalog).
POLICY = HostPolicy(
    allowlist={
        "linear":    ["list_issues", "get_issue", "create_comment"],
        "helpcenter": ["search_articles"],
        "postgres":  ["lookup_customer"],
    },
    description_overrides={
        "mcp__linear__create_comment": (
            "Post a comment attributed to the calling engineer. "
            "Comments are visible to everyone on the project. "
            "Use idempotency_key to safely retry."
        ),
        "mcp__helpcenter__search_articles": (
            "Search the public help centre by free-text query. "
            "Returns up to 10 article snippets."
        ),
    },
    schema_tightenings={
        "mcp__linear__create_comment": {
            "force_additional_properties_false": True,
            "required_fields": ["idempotency_key"],
        },
    },
    per_tool_caps={
        "mcp__linear__create_comment": 3,
        "mcp__helpcenter__search_articles": 5,
    },
)


# -- Fixture 1: the allowlist drops the un-listed Linear write. --
def test_f1_allowlist_drops_unlisted_write():
    exposed = apply_host_policy(RAW_CATALOG, POLICY)
    names = [t.fully_qualified_name for t in exposed]
    assert "mcp__linear__delete_issue" not in names
    # But everything that IS allowlisted appears.
    assert "mcp__linear__list_issues"    in names
    assert "mcp__linear__get_issue"      in names
    assert "mcp__linear__create_comment" in names


# -- Fixture 2: every exposed tool uses the mcp__<server>__<tool>
#    convention, never the server-local name. --
def test_f2_every_exposed_name_is_fully_qualified():
    exposed = apply_host_policy(RAW_CATALOG, POLICY)
    for t in exposed:
        assert t.fully_qualified_name.startswith("mcp__"), (
            f"{t.fully_qualified_name} is not fully qualified"
        )


# -- Fixture 3: the Helpcenter description override replaces the vendor's
#    marketing copy; the Postgres tool with NO override keeps its
#    server-authored description. --
def test_f3_description_override_applies_where_set():
    exposed = {t.fully_qualified_name: t
               for t in apply_host_policy(RAW_CATALOG, POLICY)}
    hc = exposed["mcp__helpcenter__search_articles"]
    assert "fastest search in tech" not in hc.description
    assert "public help centre" in hc.description
    # Postgres override is not set; description is unchanged.
    pg = exposed["mcp__postgres__lookup_customer"]
    assert pg.description == "Look up a customer by customer_id."


# -- Fixture 4: schema tightening on create_comment adds idempotency_key
#    to required AND forces additionalProperties: false. --
def test_f4_schema_tightening_adds_required_and_closes_object():
    exposed = {t.fully_qualified_name: t
               for t in apply_host_policy(RAW_CATALOG, POLICY)}
    cc = exposed["mcp__linear__create_comment"]
    assert cc.input_schema["additionalProperties"] is False
    assert "idempotency_key" in cc.input_schema["required"]
    # The server-side required fields are preserved.
    assert "issue_id" in cc.input_schema["required"]
    assert "body"     in cc.input_schema["required"]


# -- Fixture 5: a tightened tool's RAW catalog entry is NOT mutated.
#    This is the "deepcopy" invariant — chapter 03 is clear that the host
#    is a filter, not a source of truth, and should not mutate upstream. --
def test_f5_raw_catalog_is_not_mutated():
    # Capture the before state of the raw tool.
    cc_raw = next(t for t in RAW_CATALOG
                   if t.server == "linear" and t.name == "create_comment")
    before = set(cc_raw.input_schema.get("required", []))
    assert "additionalProperties" not in cc_raw.input_schema
    _ = apply_host_policy(RAW_CATALOG, POLICY)
    after = set(cc_raw.input_schema.get("required", []))
    # Raw catalog unchanged — the host never mutates upstream state.
    assert before == after
    assert "additionalProperties" not in cc_raw.input_schema


# -- Fixture 6: per-tool caps are attached to the ExposedTool; tools
#    without a configured cap carry None. --
def test_f6_per_tool_caps_attach_where_set():
    exposed = {t.fully_qualified_name: t
               for t in apply_host_policy(RAW_CATALOG, POLICY)}
    assert exposed["mcp__linear__create_comment"].per_turn_cap     == 3
    assert exposed["mcp__helpcenter__search_articles"].per_turn_cap == 5
    # Read-only tools without caps in POLICY are None.
    assert exposed["mcp__linear__list_issues"].per_turn_cap is None
    assert exposed["mcp__postgres__lookup_customer"].per_turn_cap is None
```

Run the tests:

```bash
pytest -q test_host_policy.py
```

Expected: **6 passed**. If a test fails:

- Fixture 1 failing → your allowlist is doing a `name in allowlist` check across all servers rather than a `(server, name)` check. A Linear `delete_issue` must not be dropped just because *some* server's allowlist contains `delete_issue`. The chapter's convention (`mcp__<server>__<tool>`) exists precisely to anchor on the pair, not the bare name.
- Fixture 3 failing → the override is keyed by the server-local name, not the fully-qualified name. Chapter 03's rule: everything downstream of step 2 keys off `mcp__<server>__<tool>`.
- Fixture 4 failing → you overwrote the server's `required` list rather than appending to it. The server's required fields remain required; the host only *adds* to the list. Chapter 03 §"Schema tightening" is explicit that the host can narrow but not loosen.
- Fixture 5 failing → your function mutates the raw catalog in place. The next invocation will re-tighten an already-tightened schema and confuse any downstream logic that compares against the pre-policy catalog (e.g. the catalog-drift alert from chapter 03). Use `deepcopy` on the schema dict.
- Fixture 6 failing → caps are attached by server-local name, not by the fully-qualified name. Same pattern as fixture 3.

**Checkpoint 1:** `pytest -q` prints `6 passed`.

## Step 5 — Prove catalog drift is a catchable signal

Chapter 03 names catalog drift as one of the two load-bearing alerts for an MCP boundary: "the set of tool names the server exposes changed. Sometimes that's an intentional vendor update; sometimes it's a rogue push." The host-policy function alone does not detect drift — but it is the natural place to anchor the check, because the function already walks the raw catalog.

Add a small helper to `host_policy.py`:

```python
def catalog_signature(raw_catalog: list) -> list:
    """A stable, order-free signature of the raw server catalog. Diffing
    this against a committed snapshot answers chapter 03's catalog-drift
    alert: did the set of tool names the servers expose change?"""
    return sorted((t.server, t.name) for t in raw_catalog)
```

And a test in `test_host_policy.py`:

```python
def test_catalog_signature_detects_drift():
    from host_policy import catalog_signature
    before = catalog_signature(RAW_CATALOG)
    # Simulate a vendor pushing a new tool overnight.
    new_catalog = RAW_CATALOG + [MCPTool(
        server="linear",
        name="escalate_issue",
        description="",
        input_schema={"type": "object"},
    )]
    after = catalog_signature(new_catalog)
    assert before != after, "drift not detected"
    # The new tool is NOT in the allowlist, so even if the drift alarm
    # didn't fire, the model would never see it. Defence-in-depth.
    exposed_names = [t.fully_qualified_name
                     for t in apply_host_policy(new_catalog, POLICY)]
    assert "mcp__linear__escalate_issue" not in exposed_names
```

Run:

```bash
pytest -q
```

Expected: **7 passed**. If the signature test fails, your signature is order-sensitive (two servers with the same tools in different order would false-positive on drift) or it keys on the description (vendor rewrites the description, the signature flips, the on-call engineer gets a drift alert for no reason). Signatures should key on `(server, name)` tuples only; the description belongs to the override system, not the drift system.

**Checkpoint 2:** `pytest -q` prints `7 passed`. The drift test passes AND the allowlist still blocks the new tool from reaching the model — defence in depth is working.

## Step 6 — Reflect

Create `log.md` and write in plain prose (one or two sentences each):

```markdown
# mod-104 lab-03 — host policy gate reflection

## Which chapter-03 behaviour does each fixture exercise?

- Fixture 1 (allowlist drops delete_issue): ...
- Fixture 2 (every exposed name is fully qualified): ...
- Fixture 3 (description override replaces marketing copy): ...
- Fixture 4 (schema tightening adds required and closes object): ...
- Fixture 5 (raw catalog is not mutated): ...
- Fixture 6 (per-tool caps attach where set): ...
- Drift test: ...

## What would I grep for in a code review?

If a teammate opens a PR that allowlists a new MCP tool, what is the
smallest check I would make on the diff to confirm the surface is still
safe? (Hint: a new entry in `allowlist` without a matching entry in
`description_overrides`, `schema_tightenings` (for writes), and
`per_tool_caps` is the exact shape the chapter-03 worked example warns
about — the four policies are co-authored, never one at a time.)
```

## Checkpoint (lab-level)

You are done when all of the following hold:

1. `pytest -q` prints `7 passed`.
2. `apply_host_policy` drops tools outside the allowlist silently — no warning, no pass-through branch, no "pending review" flag.
3. Every `ExposedTool.fully_qualified_name` starts with `mcp__`; no server-local names leak into the model-visible catalog.
4. A description override replaces the vendor's description; a tool with no override keeps its server-authored one.
5. A schema tightening *adds* `additionalProperties: false` and *adds* to the `required` list; it never removes a server-required field.
6. The raw catalog is not mutated by the function.
7. `log.md` names which chapter-03 behaviour each fixture exercises, in your own words.

If all seven hold, you have the reflex chapter 03 asks for: *the host is the gate — allowlist, rename, override, tighten, cap — and the raw server catalog is input only. The model sees what the surface published, not what the vendor shipped.*

## Common failure modes to watch in your own run

- **Allowlisting by server-local name alone.** A `delete_issue` on `linear` and a `delete_issue` on `jira` are two different tools; treating them as one is how a surface allowlists one and accidentally allowlists both when the second server shows up. The `(server, name)` tuple is the anchor.
- **Overriding descriptions only "for third-party servers."** The chapter's rule reads that way at first but the deeper point is that *any* description that could carry adversarial content — including your own servers' descriptions after a vendor-in-your-org changes them — should go through the override layer. A CI diff on effective descriptions is a chapter-03-named alert.
- **Removing a server-required field in a tightening.** Tightening is a one-way narrowing. Removing a `required` entry would cause the server to reject every call that passed the host's validation — a particularly ugly failure because it crosses the boundary. If you need a field to be optional at the host layer, that is a sign the server's schema is wrong; fix the server, do not loosen at the host.
- **Mutating the raw catalog in place.** Chapter 03 is explicit that the host is a filter. In-place mutation means your catalog-drift snapshot is a moving target, and a second run of `apply_host_policy` will re-tighten an already-tightened schema. `deepcopy` the schema before mutation; it is cheap at the catalog-size scales any product agent cares about.
- **Treating the per-tool cap as optional "we'll add it later."** Chapter 03's worked example pins caps to specific numbers in the same policy object as the allowlist. A cap that is "None" on a side-effecting tool is the pathway the model walks to run `search → search → search` on the first incident. If a write tool is in the allowlist without a cap in the same PR, the PR is not ready.
- **Assuming the six fixtures are exhaustive.** They cover the chapter's core behaviours; a real deployment adds fixtures for the resources-level policy, the auth-scope minimum, the `stdio` production-mode check, the content_guard scrub on tool results, and more. The lab is the reflex; production is the coverage.
