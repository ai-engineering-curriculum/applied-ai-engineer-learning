# quiz-01: Applied AI Foundations — Feature Shape, SLOs, Provider Choice, One-Pager, Failure Modes

**Estimated effort:** 20 minutes

A multiple-choice knowledge check covering all five chapters of mod-101. Each question tests the *judgment* taught in the chapter — not the wording. Answer first, then read the key at the bottom for the pointer back to the chapter.

---

## Questions

### Q1 — Picking the shape

A product spec says: "A support agent receives a customer email. We want the helpdesk UI to show a *draft reply* in the reply textarea, grounded in our KB and past tickets. The agent edits or sends. We will not auto-send." Which shape best fits — and names the artefact correctly?

- A. Chat — a conversation thread next to the ticket, so the agent can ask follow-ups.
- B. Assistant — a helpdesk sidebar that the agent can query for KB snippets.
- C. **Co-pilot on the reply textarea, powered by retrieval-with-citations behind it.**
- D. Autonomous agent — it drafts and sends once confidence is high enough.

### Q2 — The rejection step

Why is naming the *rejected* shapes a required part of a defensible feature-shape decision?

- A. Governance owners audit against the ISO/IEC 25010 shape list.
- B. **Without it the review reads as "we chose chat because chat is what LLMs do," which is a default, not a decision.**
- C. The router bake-off in mod-108 reads the rejection list as input.
- D. It is required by the one-page template's Section 1 header.

### Q3 — Six mandatory SLO elements

A colleague writes: `groundedness_faithfulness_rate ≥ 0.95, trailing 7 days, on production traffic, judged by a rubric LLM-as-judge.` The row is missing two mandatory elements before it is a well-formed SLO. Which two?

- A. **Population tier filter is implicit; owner is missing. (Also: the calibration cadence for the judge is implicit; without it the SLO decays into judge-drift.)**
- B. Window and population — those are the ones already stated.
- C. Metric name and target — those must be restated per row.
- D. Target basis and ISO/IEC 25059 dimension mapping.

(For the purposes of the answer: *metric, target, window, population, evaluator, owner* is the required six; this row has written four and left "population" and "owner" implicit.)

### Q4 — Groundedness vs task success

A retrieval-with-citations answer is rated *correct* by the task-success rubric but the one cited span does not actually support the claim. Which SLO fails?

- A. Task success fails; groundedness is subsumed by it.
- B. **Groundedness fails even though task success passes — they are separate promises and must be measured as separate SLOs.**
- C. Freshness fails — the cited span is stale.
- D. Over-refusal fails — the surface should have refused.

### Q5 — Cost per successful outcome

Which statement correctly describes *cost per successful outcome*?

- A. Total provider spend ÷ total number of API calls, reported monthly.
- B. Total provider spend ÷ total tokens consumed, reported weekly.
- C. **Total provider spend on the feature (including retries, guardrail calls, and judge calls) ÷ the count of user-facing successes, using the same success signal as the task-success SLO.**
- D. Marginal cost of the primary model call only, excluding sub-processor costs.

### Q6 — Why percentiles and client-side

An engineer proposes measuring latency as `server_side_mean_e2e_latency`. Pick the two reasons this is a bad SLO shape for a user-facing streaming surface.

- A. The mean is fine, but server-side measurement is correct.
- B. **Mean hides the tail — users complain about p95 and p99, not the average.**
- C. **Server-side hides the network hop — the user feels client-side TTFT and end-to-end wall-clock, not server timing.**
- D. Streaming surfaces have no TTFT distinction; both are wrong on that ground.

(Select B and C.)

### Q7 — Tier taxonomy

Chapter 03 names three *capability* tiers and two *hosting* tiers. Which pairing is correct?

- A. Capability: {large, medium, small}; Hosting: {cloud, on-prem}.
- B. **Capability: {frontier, mid-tier, open-source / open-weights}; Hosting: {managed, self-hosted}.**
- C. Capability: {closed, open}; Hosting: {serverless, provisioned, dedicated}.
- D. Capability: {SOTA, near-SOTA, legacy}; Hosting: {provider, in-house}.

### Q8 — Region and residency

Your spec serves an EU-only enterprise pilot plus US SMB tenants. The frontier candidate you prefer is only in `us-east-1` in the release window. The mid-tier candidate ships both `us-east-1` and `eu-west-1`. What does chapter 03 say to do?

- A. Pick the frontier candidate; residency is a Section 6 governance detail you can negotiate later.
- B. Pick the frontier candidate for US tenants and hold the EU pilot until the frontier model lands in the EU.
- C. **Treat residency as a hard constraint that fires before model choice — list tenant categories and sub-processors first; the EU pilot's residency requirement eliminates the US-only frontier candidate for that tenant on day one.**
- D. Pick the mid-tier candidate for both regions and ignore the frontier candidate entirely; residency always wins over capability.

### Q9 — One-pager sign-off split

Who signs which sections of the one-pager?

- A. The PM signs everything; the ML engineer and governance owner comment only.
- B. **PM signs Section 2, Section 3 targets, and Section 8 kill criteria. ML engineer signs Section 4, Section 7 (technical dimensions), and Section 8 rollout. Governance owner signs Section 5, Section 6, and Section 7 (AI dimensions).**
- C. Any one of the three may sign on behalf of the other two if they have read the doc.
- D. Sign-off is sequential by seniority: PM → ML engineer → governance owner, and the last signature overrides earlier ones.

### Q10 — ISO/IEC 25059 cells

A reviewer looks at Section 7 of your one-pager and finds the `User controllability` cell blank. Which response is defensible?

- A. Blank is fine when the dimension is obvious.
- B. Blank is fine because Section 6 (safety envelope) already references guardrails.
- C. **Blank is not defensible — the cell must either carry a one- to three-sentence note or an explicit "N/A — <reason>" (e.g., "N/A — surface has no autonomous actions; user controllability collapses to accept/edit/reject on the co-pilot suggestion").**
- D. Blank is fine if you have ticked the cell in a separate ISO/IEC 25010 audit outside the one-pager.

### Q11 — SOTA-worship review question

Which single question most cleanly rejects SOTA-worship in a feature review?

- A. "Which lab released the model, and when?"
- B. "What is the model's MMLU-Pro score?"
- C. **"What is the model's score on *our* internal eval slice, on *our* production-shaped inputs, using *our* task-success rubric?"**
- D. "Which quantisation was used when it benchmarked?"

### Q12 — One-model lock-in

Section 4 of a one-pager says: "Structured output via Provider A's native tool-call format; prompt caching via Provider A's explicit cache breakpoints; guardrails via Provider A's moderation endpoint." Section 4 lists no fallback. Which failure mode does this most strongly signal, and what is the smallest fix that closes it?

- A. SOTA-worship; fix by picking a cheaper model.
- B. Benchmark-vs-surface mismatch; fix by swapping MMLU for GPQA on the comparison table.
- C. Unmeasured cost; fix by adding a cost-per-successful-outcome row to Section 3.
- D. **One-model lock-in; fix by naming a contract-tested fallback and completing the portability accounting (prompt shape, structured-output mechanism, caching, tool-schema dialect) for each row.**

### Q13 — Unmeasured cost red flag

A proposal arrives with a strong task-success SLO, a credible groundedness SLO, and a well-formed kill-criteria section whose triggers are *all* quality-based (`groundedness < 0.85`, `task-success < 0.80`, `safety-refusal incident`). Why does chapter 05 call this out as a specific red flag, and what row is missing?

- A. The quality triggers are too loose; tighten each.
- B. **Kill criteria must include at least one cost-based trigger (e.g., `cost / success > $0.08`). Without one, an injected-instruction tool-loop or a judge-inflation regression can burn the feature budget in a week while every quality trigger stays green.**
- C. Kill criteria should also include a latency-based trigger; add `e2e p95 > 10 s`.
- D. Kill criteria are optional in the one-pager; Section 8 only requires rollout stages.

---

## Answer key

- **Q1 → C.** Chapter 01 §"A worked example". The primary artefact is the draft reply in the reply textarea; co-pilot fits (accept/edit/reject at the send button), with retrieval-with-citations as the grounding component. Assistant is the right neighbourhood but the wrong primary action; autonomous agent requires an auto-reply *policy*, which the spec explicitly forbids.
- **Q2 → B.** Chapter 01 §"The decision, made explicit". Without the rejection step, a review reads as a default rather than a decision.
- **Q3 → A.** Chapter 02 §"Writing a target". The six mandatory elements are *metric, target, window, population, evaluator, owner*. The example row carries metric/target/window/evaluator; population is implicit ("production traffic" is not a tier filter) and owner is missing. The calibration cadence is additionally required for any rubric-graded SLO.
- **Q4 → B.** Chapter 02 §"Groundedness". Task success and groundedness are separate SLOs; a model can be "correct-looking" and still ungrounded, which is the classic hallucination-that-happens-to-be-right failure.
- **Q5 → C.** Chapter 02 §"Cost per successful outcome". The numerator includes retries, guardrail calls, and judge calls; the denominator uses the same success signal as task success. "Cost per token" and "cost per call" are engineering metrics, not product metrics.
- **Q6 → B and C.** Chapter 02 §"Latency — TTFT, TPOT, p95, retry latency". Report percentiles not averages; measure client-side because the network hop is what users feel.
- **Q7 → B.** Chapter 03 §"The tier taxonomy". Three capability tiers (frontier / mid-tier / open-source) and two hosting tiers (managed / self-hosted).
- **Q8 → C.** Chapter 03 §"Region and data residency" and the heuristic "list the tenant categories ... before you pick the model." Residency is a hard constraint that fires before model choice.
- **Q9 → B.** Chapter 04 §"The sign-off flow". Each role signs the sections that are theirs to defend; sign-off is "I sign that my part is correct," not "I read it."
- **Q10 → C.** Chapter 04 §"Section 7 — ISO/IEC 25059 quality checklist". The value is that the reviewer can see the dimension was considered; a defensible "N/A — <reason>" is acceptable, a blank cell is not.
- **Q11 → C.** Chapter 05 §"Failure mode 1 — SOTA-worship". The review question collapses the "which SOTA model" argument into "what number did we measure on our slice."
- **Q12 → D.** Chapter 05 §"Failure mode 3 — One-model lock-in". The fix is the portability accounting from chapter 03 plus a contract-tested fallback; both appear in Section 4 of the one-pager (chapter 04) and are exactly the "anti-patterns' antidotes in-line" list in chapter 05.
- **Q13 → B.** Chapter 05 §"Rejecting them in your own review", item 5: *Section 8 (kill criteria) includes a cost-based trigger, not only a quality-based one.* Without a cost-based trigger, the unmeasured-cost failure mode has no circuit breaker.
