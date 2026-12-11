# Labs for mod-101 — Applied AI Foundations: From Product Spec to LLM Feature Architecture

Guided, step-by-step hands-on sessions that reinforce specific chapter reflexes. Labs complement (do not duplicate) the four open-ended exercises in `../exercises/` — a lab walks you through a drill with commands and expected outputs; an exercise asks you to produce a design artefact from scratch.

## Labs

- [lab-01 — Seven-Shape Rapid Drill](lab-01-seven-shape-rapid-drill.md) — 45–60 min. Build the under-time-pressure reflex of walking the seven-shape catalogue by drilling it against five fresh spec fragments in 7-minute timed cells. Covers [chapter 01](../01-choosing-the-feature-shape.md).
- [lab-02 — Cost per Successful Outcome from a Trace Dump](lab-02-cost-per-successful-outcome-from-a-trace-dump.md) — 60–75 min. Compute the cost-per-successful-outcome SLO from a 20-row synthetic trace with `jq` + `awk` + `bc`, then run the mid-tier what-if swap and check against the SLO target and the cost-based kill criterion. Covers [chapter 02](../02-slos-from-spec-to-metrics.md) §"Cost per successful outcome."
- [lab-03 — Reviewing a Flawed One-Pager](lab-03-reviewing-a-flawed-one-pager.md) — 45–60 min. Take a provided intentionally-flawed one-pager and produce the review notes a governance owner would use to refuse signature — including the four-failure-mode checklist filled with specific quoted evidence. Covers [chapter 04](../04-one-page-feature-architecture-doc.md) and [chapter 05](../05-leaderboard-driven-failure-modes.md).

## Where labs fit in the module

Order of work for a learner going through mod-101:

1. Read all five chapters.
2. Run **lab-01** to cement the shape catalogue.
3. Attempt **exercise-01** (three real-shaped specs, open-ended).
4. Run **lab-02** to cement the cost-per-successful-outcome arithmetic.
5. Attempt **exercise-02** (produce an SLO table for one spec).
6. Attempt **exercise-03** (trade-off note for one spec).
7. Attempt **exercise-04** (one-pager + ISO/IEC 25059 audit).
8. Run **lab-03** on the flawed sample as the final review-side reflex.
9. Take **quiz-01** as a self-check across all five chapters.
