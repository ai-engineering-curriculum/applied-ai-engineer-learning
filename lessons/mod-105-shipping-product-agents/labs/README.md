# Labs for mod-105 — Shipping Product-Embedded Agents

Guided, step-by-step hands-on sessions that cement specific chapter reflexes. Labs complement (do not duplicate) the five open-ended exercises in `../exercises/` — a lab walks you through a focused audit or drill with a pre-built artefact and a reference key; an exercise asks you to build a larger surface end-to-end (a memo, a memory system, a steering runtime, an eval suite, a design audit).

## Labs

- [lab-01 — Shape Placement Audit Drill](lab-01-shape-placement-audit-drill.md) — 45–60 min. Audit a pack of eight short product-agent pitches against the five chapter-01 shapes and five chapter-01 anti-patterns. Place each on the shape map (A–E, or a fused shape stated as two shapes with two contracts), walk the six-question decision procedure, and propose the smallest shape fix per pitch. No API key or tooling required — the deliverable is a markdown audit. Covers [chapter 01](../01-agent-shape-for-a-real-product-surface.md).
- [lab-02 — Memory-Fact Triage Drill](lab-02-memory-fact-triage-drill.md) — 45–60 min. Audit a pack of ten candidate memory facts against the chapter-02 three-layer schema and the sensitivity / source / retention contract. Fill the per-fact triage record (layer, key, source, sensitivity, retention, promote-or-not), name the anti-pattern (1–6) for each rejection or gating, and produce a fact × decision matrix. No API key or tooling required — the deliverable is a markdown audit. Covers [chapter 02](../02-memory-system-with-retention-and-pii-policy.md).
- [lab-03 — Steering Scorecard Dry-Run Drill](lab-03-steering-scorecard-drill.md) — 45–60 min. Walk the chapter-03 seven-question steering scorecard against a pre-written one-page product spec for a campaign-ops agent. Score each of progress / cancel / undo / resume / hand-off / kill-switch / confirmation as pass / blocker / polish; name the anti-pattern (1–7) for each blocker; write the smallest fix per row. No API key or tooling required — the deliverable is a markdown scorecard and triage. Covers [chapter 03](../03-human-in-the-loop-and-steering-ux.md).

## Where labs fit in the module

Order of work for a learner going through mod-105:

1. Read all five chapters.
2. Run **lab-01** to cement the shape-placement reflex before writing your own decision memo.
3. Attempt **exercise-01** (the full shape decision memo + one-slide pitch + counter-memo for a real surface).
4. Run **lab-02** to cement the memory-fact triage reflex before building the memory stores.
5. Attempt **exercise-02** (the three-layer memory system with the four rights operations and the provider-memory design memo).
6. Run **lab-03** to cement the steering-scorecard reflex before wiring the runtime signals.
7. Attempt **exercise-03** (the `SteeringHandle`, `KillSwitch`, surface UI, and operator runbook for the marketing-ops agent).
8. Attempt **exercise-04** (an internal eval suite derived from one of the four public benchmark shapes, wired to a CI gate).
9. Attempt **exercise-05** (a design audit of one of the four public applied-agent patterns, with a reusable rubric and a memo update to exercise-01).
10. Take **quiz-01** as a self-check across all five chapters.
