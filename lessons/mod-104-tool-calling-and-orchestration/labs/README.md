# Labs for mod-104 — Tool Calling and Orchestration at Product Altitude

Guided, step-by-step hands-on sessions that cement specific chapter reflexes. Labs complement (do not duplicate) the five open-ended exercises in `../exercises/` — a lab walks you through a focused drill with commands and expected outputs; an exercise asks you to build a larger artefact end-to-end.

## Labs

- [lab-01 — Tool Declaration Audit Drill](lab-01-tool-declaration-audit-drill.md) — 45–60 min. Audit a pack of eight pre-written tool declarations against the six anti-patterns from chapter 01. Label each with the anti-pattern number, propose the smallest schema or description fix, and produce a tool × anti-pattern matrix. No API key or tooling required — the deliverable is a Markdown audit. Covers [chapter 01](../01-tool-schema-and-side-effect-boundaries.md).
- [lab-02 — Failure-Class Classification Drill](lab-02-failure-class-classification-drill.md) — 45–60 min. Write a pure `classify(failure)` function that labels a tool-call failure as one of `{model_side_schema, model_side_reference, backend_transient, backend_permanent, ambiguous}` and selects the correct runtime posture (`repair_once`, `retry_bounded`, `no_retry`, `fail_closed_careful`). Prove it against ten fixtures that mirror the failure shapes named in chapter 02 — including the duplicate-invite incident's 504-on-write-without-idempotency shape. Covers [chapter 02](../02-tool-call-error-taxonomy.md).
- [lab-03 — MCP Host Policy Gate Drill](lab-03-mcp-host-policy-gate-drill.md) — 45–60 min. Write `apply_host_policy(raw_catalog, policy)` — the single function that turns a raw MCP server catalog into the catalog the model sees by composing allowlist, rename / re-namespace, description override, schema tightening, and per-tool caps. Prove it against six fixtures that mirror chapter 03's triage-co-pilot worked example, plus a catalog-drift signature. Covers [chapter 03](../03-mcp-in-a-product-agent.md).

## Where labs fit in the module

Order of work for a learner going through mod-104:

1. Read all five chapters.
2. Run **lab-01** to cement the tool-declaration-audit reflex before reviewing anyone else's PR.
3. Attempt **exercise-01** (ship three tools end-to-end with Pydantic sources, handlers, and an adversarial suite).
4. Run **lab-02** to cement the failure-classification reflex before building the runtime.
5. Attempt **exercise-02** (the full `invoke_tool` runtime with retries, repair, fallback map, and instrumentation).
6. Run **lab-03** to cement the host-policy-gate reflex before wiring a real MCP server.
7. Attempt **exercise-03** (ship a Postgres MCP server, wire three servers into a product host, publish SLOs).
8. Attempt **exercise-04** (LangGraph vs. the Agents SDK — the same surface, twice, with a recommendation).
9. Attempt **exercise-05** (per-request budget enforcement with graceful degradation).
10. Take **quiz-01** as a self-check across all five chapters.
