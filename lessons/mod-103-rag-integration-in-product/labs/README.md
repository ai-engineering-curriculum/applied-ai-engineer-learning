# Labs for mod-103 — RAG Integration at the Product Surface

Guided, step-by-step hands-on sessions that cement specific chapter reflexes. Labs complement (do not duplicate) the four open-ended exercises in `../exercises/` — a lab walks you through a focused drill with commands and expected outputs; an exercise asks you to build a larger artefact end-to-end.

## Labs

- [lab-01 — Freshness Manifest Degradation Drill](lab-01-freshness-manifest-degradation-drill.md) — 45–60 min. Turn an `index_freshness` manifest into the three per-answer UX decisions: which cited sources render a staleness marker, which sources the surface *must* suppress, and whether the whole answer gets a coverage banner. Five pytest fixtures exercise the branches named in chapter 02 (healthy, degraded-but-usable, hard-suppress, per-passage age, fail-closed on missing source). A structural check enforces the "no magic seconds literals in surface code" rule. Covers [chapter 02](../02-freshness-coverage-permission-contract.md).
- [lab-02 — Recall@k and MRR on a Tiny Gold Set](lab-02-recall-at-k-and-mrr-drill.md) — 45–60 min. Score two mock retrievers against a 12-query hand-labelled gold set across four strata (head, torso, long-tail, ambiguous, plus impossible and adversarial). Compute `recall@1`, `recall@3`, and MRR per stratum; watch the overall mean hide a long-tail collapse; see where recall@3 and MRR disagree. Deliberately small so you can trace every row by eye. Covers [chapter 04](../04-retrieval-quality-instrumentation.md).
- [lab-03 — Lever Decision Drill: Costing Three Levers Against the SLO](lab-03-lever-decision-drill.md) — 45–60 min. A pure decision drill. Pre-register a hypothesis for each of three candidate levers (multi-query fusion, contextual compression, HyDE) *before* seeing the arms table; then decide ship / kill against the hypothesis, not the trend; document the reconsideration condition for each killed lever. No code. Covers [chapter 05](../05-feature-side-levers.md).

## Where labs fit in the module

Order of work for a learner going through mod-103:

1. Read all five chapters.
2. Attempt **exercise-01** (retriever contract — YAML + client + three surface gates).
3. Run **lab-01** to cement the freshness-assessment reflex underneath exercise-01's "freshness gate" deliverable.
4. Attempt **exercise-02** (citations + evidence + "no good evidence" UX end-to-end).
5. Attempt **exercise-03** (stand up the full product-altitude retrieval-eval stack: gold set, recall@k in CI, live hit-rate flavours, sampled judge, readout).
6. Run **lab-02** before or alongside exercise-03 to cement the recall@k / MRR reading reflex on a tiny, traceable gold set.
7. Attempt **exercise-04** (query rewriting and classification-gated retrieval, with pre-registered hypotheses).
8. Run **lab-03** either before exercise-04 (to practice the decision discipline on different levers) or after (to apply the same discipline to levers you didn't implement).
9. Take **quiz-01** as a self-check across all five chapters.
