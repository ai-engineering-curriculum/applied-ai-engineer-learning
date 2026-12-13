# quiz-01: RAG Integration in Product — Boundary, Contract, UX, Instrumentation, Levers

**Estimated effort:** 20 minutes

A multiple-choice knowledge check covering all five chapters of mod-103. Each question tests the *judgment* the chapter teaches — not the wording. Answer first, then read the key at the bottom for the pointer back to the chapter.

---

## Questions

### Q1 — Where the score threshold lives

A reviewer finds this line inside the helpdesk co-pilot's surface code: `if passage.score < 0.72: continue`. The retriever team is planning an embedder swap next month. What is the correct diagnosis, per chapter 01?

- A. Fine — `0.72` is calibrated against the current gold set, and the surface is free to threshold.
- B. Move the threshold into a shared config file so both teams can edit it.
- C. **It's an anti-pattern — a hard-coded numeric threshold in the surface assumes the retriever's current score scale will still be in place after the next embedder / reranker swap. The surface should read a bucket label (or a per-`surface_id` threshold) that the retriever team publishes and versions, not a literal number.**
- D. Replace `0.72` with `p95` of yesterday's score distribution, so it tracks the retriever's drift automatically.

### Q2 — What crosses the applied-AI / retriever boundary

The retriever team is pushing to simplify the API: "we'll return `passages` and `debug`, you log what you want." Per chapter 01, which argument explains why the applied-AI engineer must insist on more than that?

- A. The surface needs `debug` renamed to `trace` for consistency with the rest of the stack.
- B. **Six artefacts cross the boundary in both directions — the surface-side retrieval SLO, an index / embedder / reranker versions readout per response, a versioned filter schema, the corpus manifest, the joint gold set, and a named escalation channel. Dropping the versions readout in particular makes every regression triage start with "did anything change?" — a question the two sides must be able to answer in seconds, not days.**
- C. The retriever response must include raw ANN parameters so the surface can tune `ef` and `nprobe` under load.
- D. Debug fields are protected under the prompt-injection contract and must not be exposed to the surface at all.

### Q3 — The two freshness clocks

The contract for a ticket-ingest source promises `p95 ≤ 120 seconds` from "ticket updated → passage queryable." Operations shows the polling job runs every 90 seconds and the ingest pipeline takes ~45 seconds of its own. The contract is intermittently breached. What is the correct reading, per chapter 02?

- A. The ingest pipeline is the problem; the polling interval is irrelevant to the SLO.
- B. **The contract's clock is the sum of refresh lag (bounded by the polling interval, worst case ~90 s) and ingest lag (~45 s). That worst case ~135 s exceeds the 120 s p95 bound. The contract must either move to a push-based refresh (near-zero refresh lag), shorten the polling interval, speed up ingest, or widen the bound. Either clock on its own is a wrong diagnosis.**
- C. The 120 s bound only governs ingest lag; polling is a separate operational concern.
- D. Breaches of a freshness SLO are a retriever-team paging event; the surface should not have its own mitigation.

### Q4 — Picking the ACL enforcement pattern

Two enterprise tenants are onboarding under DPAs that require ≤ 60 s revocation propagation and a fail-closed behaviour on any permission-check failure. The retriever today supports an optional `tenant_id` metadata filter and no per-user ACL. Per chapter 02, which pattern is the one to commit to in the contract?

- A. Keep the current tenant-filter approach and paper over per-user leakage with a clause in the system prompt ("do not surface documents the user lacks access to").
- B. **Retriever-enforced ACL (pattern A): make `tenant_id` and `user_id` mandatory on the request, carry ACL as document metadata on every indexed passage, filter at query time so unauthorised passages cannot be returned at all, stamp an ACL-version per response, and declare a bounded propagation SLO (e.g. 60 s p95). This is the pattern that survives a Red Team, because the surface cannot accidentally receive a passage it isn't entitled to.**
- C. Physical index isolation per tenant for every tenant, regardless of count — simplest to reason about.
- D. Post-retrieval filter that fails open when the ACL service is unreachable, so the feature keeps drafting during an outage.

### Q5 — The empty-pack branch

The surface's generator receives a retrieved pack of zero passages for a user query. The current code path still constructs a prompt and calls the model, "because sometimes it can hedge the answer." Per chapter 03, what is the correct behaviour?

- A. Keep calling the model, but add a system-prompt line "say you aren't sure if you have no evidence." The prompt will catch it.
- B. **Do not call the model at all. An empty pack must force the "no good evidence" branch, which names the sources that were checked, suggests a next action (rephrase, file a gap ticket), and emits no substantive answer. Sending an empty-pack prompt and hoping is the silent-degradation failure mode the chapter calls out explicitly.**
- C. Fall back to a cached public answer from the help centre.
- D. Repeat the retrieval with `k * 2` and continue as normal if anything comes back; empty packs are almost always a transient retriever hiccup.

### Q6 — Rejecting an unknown citation id

The model emits `GroundedAnswer` JSON whose `sentences[2].supported_by == ["P9"]`, but `P9` was not in the retrieved pack. Per chapter 03, what must the surface do and why?

- A. Trust it — `P9` is probably a doc the retriever indexed yesterday but didn't surface this time; resolve it via the vector store directly.
- B. Render it anyway with a "citation unavailable" placeholder so the user isn't confused.
- C. **Reject the citation at parse time (not at render time), increment a `citation_hallucination_total` counter, and either re-prompt with the specific violation or fall through to the "no good evidence" branch. A citation to an ID not in the pack is a hallucinated citation by construction — the pack is the universe of legal IDs.**
- D. Keep the sentence but strip the `[P9]` superscript; the text itself may still be grounded.

### Q7 — A defensible confidence signal

Product wants a Low / Medium / High confidence label next to each answer. Per chapter 03, which signal is defensible, and which should be rejected outright?

- A. Use the model's own `"confidence": 0.87` emitted alongside the answer — it already self-rates.
- B. **Defensible: the fraction of sentences in the answer with a non-empty `supported_by` list ("3 of 4 sentences backed by a cited passage"), optionally combined with the retriever's published score buckets for the cited passages. Calibrate the buckets against the gold set and keep them only if the High bucket is measurably more accurate than the Low bucket. Reject outright: a raw model-produced confidence number — it is uncalibrated, varies across generations, and means whatever the model felt like emitting.**
- C. The number of retrieved passages — more passages ⇒ higher confidence.
- D. Any of A, B, or C is fine as long as it's bucketed; the label is cosmetic.

### Q8 — Reading the RAG triad

The daily readout for the policy-QA surface shows `context-relevancy = 4.5`, `faithfulness = 2.8`, `answer-relevancy = 4.2`. Per chapter 04, what is the correct diagnosis and which team owns the fix?

- A. The retriever brought back the wrong stuff — file with the retriever team.
- B. **The retriever is bringing back relevant passages (high context-relevancy), but the generator is not staying faithful to them (low faithfulness). This is not a retrieval lever's problem — it's a prompt / model / generator issue. The applied-AI engineer owns the fix (chapter 05's framework agrees): tighten the prompt, swap or re-tune the generator, or check whether the pack is being truncated before the model sees the supporting spans. Adding query rewriting or a reranker will not move this number.**
- C. All three numbers are above 2.5, so the surface is healthy; monitor and move on.
- D. Answer-relevancy is below context-relevancy, so this is a query-rewriting bug.

### Q9 — The gold set vs. synthetic queries

A teammate proposes bootstrapping the gold set with 2,000 synthetic LLM-generated queries "so we can start measuring recall@k tomorrow." Per chapter 04, what is the correct response?

- A. Approve — more labels is always better; recall@k becomes statistically tight.
- B. Reject — only labelled live queries count; the retriever team's offline benchmark can fill in until live labels exist.
- C. **Qualified no. A synthetic set can seed the gold set, but synthetics over-represent what LLMs think users would ask and under-represent typos, product jargon, and ambiguity in real traffic. Promote a synthetic query into the gold set only after a human confirms it resembles live traffic. Size the set deliberately (100–500 labelled real queries per surface is enough to move recall@k off noise); the gold set is also stratified across head / torso / long-tail / ambiguous / impossible / adversarial, which a synthetic bulk-generate will not give you.**
- D. The retriever team's BEIR / MTEB numbers are the correct substitute; no gold set is needed at the product altitude.

### Q10 — p10 vs. mean on faithfulness

A surface reports `faithfulness mean = 4.5`, but the `p10 = 2.0`. Per chapter 04, what is the correct call?

- A. Ship. Mean 4.5 is well above the 4.0 target.
- B. **Do not ship on this reading alone. A p10 of 2.0 means roughly one in ten answers is grossly unfaithful — a demo-passing, production-failing shape. Track p10 (or p05) alongside the mean; a surface whose tail collapses to 1s and 2s is a trust liability regardless of where the mean sits.**
- C. Ship, but add a banner that says "answers may occasionally be unreliable."
- D. Switch to MRR — faithfulness is noisy on single-number summaries.

### Q11 — Pointing the right lever at the failure mode

The eval readout for the helpdesk co-pilot shows poor recall and context-relevancy on the multi-hop stratum (`recall@5 = 0.58`, `context-rel = 3.5`) while head / torso strata are healthy. Per chapter 05's decision framework, which lever is the first candidate and under what condition?

- A. HyDE, applied across the whole surface — the hypothetical-answer style helps with retrieval generally.
- B. Fine-tune the embedder on the surface's own traffic to boost multi-hop recall.
- C. **Step-back prompting, classification-gated so it only fires on queries a classifier flags as multi-hop. State the hypothesis with numbers before building ("step-back lifts multi-hop recall@5 from 0.58 to ≥ 0.70 without moving p95 by more than +Xms"), prove it on the gold set's multi-hop stratum, and ship only if the delta meets the pre-registered target. Whole-surface step-back is rarely justified because it noises up the other strata.**
- D. Add multi-query fusion with `n = 5` variants for every query — more queries always help multi-hop.

### Q12 — Rejecting a losing lever

The pre-registered hypothesis for query rewriting said "recall@5 on long-tail ≥ 0.80 at ≤ +100 ms p95." The eval readout shows `recall@5 = 0.76`, `+90 ms p95`. The team wants to ship anyway because "the trend is positive." Per chapter 05, what is the correct call?

- A. Ship — the delta is directionally right; one eval round is noise, not truth.
- B. Ship, but tighten the hypothesis for the next lever.
- C. **Do not ship. The hypothesis said ≥ 0.80 and the eval came in at 0.76. "Decide against the hypothesis, not the trend" is the explicit rule. Moving the goalpost to rescue a losing lever is how levers accumulate on a surface, each costing latency and failure-mode surface, without the eval readout actually endorsing them. Kill the lever (or re-scope it to a stratum where it did meet the number) and record the decision in the memo.**
- D. Ship under a feature flag and let a 50/50 A/B decide — the offline eval is advisory only.

---

## Answer key

- **Q1 → C.** Chapter 01 §"Anti-patterns at the boundary," anti-pattern 2 ("Hard-coded score thresholds"). The retriever's score scale is opaque and may shift on any embedder or reranker swap; the surface thresholds against a bucket or per-`surface_id` threshold the retriever team publishes.
- **Q2 → B.** Chapter 01 §"What crosses the boundary — and how" names the six artefacts (SLO, versions readout, filter schema, corpus manifest, joint gold set, escalation channel). The versions readout is specifically the thing that lets both teams correlate "quality dropped at 14:07" with "the reranker rolled at 14:05."
- **Q3 → B.** Chapter 02 §"The two clocks" and §"Writing the freshness SLO." Total staleness = refresh lag + ingest lag; the surface is responsible for stating a bound on the sum, and breaches must be read across both clocks rather than only one.
- **Q4 → B.** Chapter 02 §"Pattern A — Retriever-enforced ACL (preferred)" and §"Failure modes the ACL contract must name." Retriever-enforced ACL is the pattern that survives contact with a Red Team; `tenant_id`/`user_id` are mandatory; failure mode is fail-closed; revocation propagation is a real SLO. ACL in the prompt (option A) is the chapter's named anti-pattern.
- **Q5 → B.** Chapter 03 §"The coverage / no-evidence surface" and §"Attribution failure modes," failure mode 6 ("Silent degradation on empty packs"). The surface must take the "no good evidence" branch and *not* call the model with an empty pack.
- **Q6 → C.** Chapter 03 §"Inline citations" ("Refuse citations to IDs that weren't in the pack") and §"Attribution failure modes," failure mode 1 ("Citation hallucination"). Reject at parse time, increment the counter, and either repair or take the no-good-evidence branch — the pack is the universe of legal IDs.
- **Q7 → B.** Chapter 03 §"Confidence, without theatre." Defensible signals are coverage of claims by the pack and bucketed retrieval scores published by the retriever team, calibrated against the gold set. A model-produced numeric confidence is explicitly rejected as theatre.
- **Q8 → B.** Chapter 04 §"Faithfulness and answer-relevancy — the online judges" (the RAG triad decomposition). High context-relevancy with low faithfulness = generator / prompt / model issue, not a retrieval lever (chapter 05 rule 1's last row agrees). Piling on query rewriting or a reranker will not move faithfulness.
- **Q9 → C.** Chapter 04 §"What a gold set is (and isn't)." Synthetic queries can seed but not replace the set; promote only after human confirmation; size 100–500 real labelled queries per surface, stratified across six strata. BEIR / MTEB are retriever benchmarks and not a substitute at the product altitude.
- **Q10 → B.** Chapter 04 §"RAG triad per surface" ("The p10 column is not vanity…"). A mean of 4.5 hides a tail where one answer in ten is grossly unfaithful; p10 is the load-bearing readout alongside the mean.
- **Q11 → C.** Chapter 05 §"Rule 1: Point the lever at the failure mode" (the table maps "low context-relevancy on multi-hop" to "step-back on the multi-hop stratum only"), §"5. Step-back prompting," and the worked example that applies this exact pattern. Classification-gating keeps step-back from degrading the other strata.
- **Q12 → C.** Chapter 05 §"The workflow," step 4 ("Decide against the hypothesis, not the trend"). A lever that missed its pre-registered target does not ship; moving the goalpost is how losing levers accumulate on a surface.
