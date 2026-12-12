# quiz-01: Production Prompting and Structured Outputs — Cache, Schema, Streaming, Repair, Versioning

**Estimated effort:** 20 minutes

A multiple-choice knowledge check covering all five chapters of mod-102. Each question tests the *judgment* taught in the chapter — not the wording. Answer first, then read the key at the bottom for the pointer back to the chapter.

---

## Questions

### Q1 — Which caching mechanism, by provider

A single router sends the same large system prompt to OpenAI, Anthropic, Gemini, and a Claude model hosted on AWS Bedrock. The team wants caching to work on all four. Which statement is correct?

- A. All four providers cache the longest prefix automatically; the team only needs to put fixed content first.
- B. All four providers require an explicit `cache_control` breakpoint on a system block; the team must add that marker everywhere.
- C. **OpenAI caches the longest prefix automatically; Anthropic requires an explicit `cache_control` breakpoint; Gemini requires creating a named `CachedContent` resource and referencing it; Bedrock delegates to the underlying model (Anthropic Claude on Bedrock takes `cache_control` / `cachePoint`, other models differ).**
- D. Caching on Bedrock is a single unified API; the team can reuse the OpenAI code path unchanged.

### Q2 — The chatty-timestamp anti-pattern

A production co-pilot system prompt begins with `Today is 2026-12-12, current time 14:32:07 UTC. You are …`. Finance flags that per-request cost has drifted up. What is the diagnosis and the smallest fix?

- A. The timestamp is fine; cost drift is probably retrieval growth. Investigate block 3 first.
- B. **The timestamp is in the cache-key region of the prompt and changes every second, so the cached prefix is invalidated on every request. Move the timestamp into the per-request tail (block 4), or round it to the day if a daily grain is sufficient for the feature.**
- C. Switch provider — only Anthropic caches well enough to tolerate a timestamp.
- D. Shorten the system prompt below the 1,024-token caching threshold so caching is skipped entirely and billing becomes predictable.

### Q3 — Where does a tenant name belong?

A renderer currently produces a system prompt starting with `You are Acme's assistant. Acme's tone is formal.` The product serves ~200 tenants. Which placement is consistent with chapter 01's rules?

- A. Leave it in block 1 — a tenant-specific system prompt is required for personalisation.
- B. Move it into block 2 (tools / few-shot). Tool schemas are the natural home for per-tenant data.
- C. **Keep block 1 tenant-agnostic. Put any per-tenant tone/policy overlay in block 3 (conversation-scoped context), or apply the tone as a separate downstream call. Either option keeps blocks 1–2 cache-stable across tenants.**
- D. Splice the tenant name into every block so that per-tenant caches build separately; the fan-out is a feature.

### Q4 — JSON mode's actual guarantee

A teammate argues: "We can drop Pydantic — `response_format={"type": "json_object"}` guarantees the output matches our schema." What is the correct response?

- A. Correct; JSON mode is a full schema validator on the provider side.
- B. Correct for OpenAI, wrong for Anthropic.
- C. **Wrong. JSON mode only guarantees the body parses as JSON — not that it matches your schema. Extra fields, missing fields, and wrong types are all valid JSON. Pair JSON mode with a Pydantic (or equivalent) validation layer, or use Structured Outputs / strict tool-use for provider-side schema enforcement.**
- D. Wrong, but only because JSON mode may produce truncated output; schema conformance itself is guaranteed.

### Q5 — Picking the mechanism

For a self-hosted vLLM deployment that extracts 100,000 invoices per night against a Pydantic schema, which mechanism does chapter 02 recommend as the primary path?

- A. JSON mode + Instructor's retry loop at `max_retries=5`, because batch tolerates retries.
- B. Function calling with best-effort schema conformance, because tool-use is the modern default.
- C. **Outlines (or equivalent grammar-constrained decoding) wired to the same Pydantic model as the application layer. The sampler-level grammar guarantees the shape by construction, which eliminates shape-retry and makes throughput and cost predictable at scale.**
- D. A critique-and-revise pattern — produce, self-critique, revise — on every row.

### Q6 — Schema valid, still wrong

A `VendorContract` extraction passes Pydantic validation. The `total_contract_value_usd` is `250000` and the `line_items` sum to `125000`. Downstream billing is broken. Where should this check live?

- A. In the prompt, as an instruction that says "make sure `total_contract_value_usd` equals the sum of line items."
- B. **In a Pydantic `@model_validator` (or equivalent semantic validator) on the same class that holds the schema. Schema validation catches the shape; semantic validation catches cross-field meaning. Both live in the validation layer, not in the prompt.**
- C. In the tool schema as an `allOf` constraint — Structured Outputs enforces it.
- D. Nowhere — downstream code should reconcile the two fields on read.

### Q7 — Partial JSON in a stream

A UI subscribes to a streaming structured-output response. The engineer writes `data = json.loads(buffer)` on every delta to progressively render fields. What goes wrong, and what is the chapter-03 fix?

- A. Nothing — `json.loads` tolerates partial JSON.
- B. Only the final `json.loads` matters; intermediate parses are harmless noise.
- C. **Most mid-stream buffers are not valid JSON and `json.loads` will raise. Use a permissive / incremental parser (e.g. `partial-json-parser`, or Instructor's `create_partial` which wraps one) that accepts prefixes and returns the deepest complete subtree. Treat partial field values as tentative and never persist them until the stream ends cleanly.**
- D. Use `ast.literal_eval` instead of `json.loads`; it handles partial JSON.

### Q8 — The load-bearing cancel assertion

A streaming surface ships with a stop button that updates the UI immediately. In integration tests, which assertion catches the most expensive silent-cost bug named in chapter 03?

- A. That the UI enters the "cancelled" state within 100 ms of the click.
- B. **That the backend calls `stream.close()` (or the equivalent) on the provider SDK after the client disconnects — i.e. that the upstream generation actually stops and stops billing. Backends that translate provider events to a client stream frequently forget to close the upstream when the downstream goes away.**
- C. That the SSE connection emits a final `event: done` after cancellation.
- D. That no partial tokens remain visible after cancel.

### Q9 — Classify before you retry

The provider returns a response that parses as JSON and matches the Pydantic schema, but a `@model_validator` rejects it because `end_date < start_date`. What does chapter 04 recommend?

- A. Retry up to `max_retries=3` with an appended error message describing the constraint.
- B. Retry once with the full validation error appended to the next prompt.
- C. **Do not retry. A semantic failure means the model does not know the answer well enough; retrying tends to produce hallucinations ("talked itself out of a correct I-don't-know"). Fall back to the designed "no result" outcome — e.g. return a typed `RefusedExtraction(reason="semantic_check_failed")`.**
- D. Retry with the temperature increased so the model explores alternatives.

### Q10 — Writing the repair message

A repair prompt is being drafted after a schema validation failure. Which version is safe for a surface exposed to adversarial input?

- A. `Your last response failed validation: {str(validation_error)}`
- B. `Your last response failed. The input value {input_value} did not match the regex {regex}. Try again.`
- C. **`Your last response did not match the required schema. Correct these fields and return only valid JSON: - effective_date: must be ISO-8601 date (YYYY-MM-DD) - termination_notice_days: must be a non-negative integer or null`**
- D. Attach the full JSON Schema on every retry so the model has the complete contract.

### Q11 — What a prompt-as-artefact must guarantee

A registry lets content designers edit a published version in place "to fix a typo without bumping the version number." Why is this a problem under chapter 05?

- A. Not a problem — in-place edits are faster than bumping.
- B. Not a problem if the edit is < 10 characters.
- C. **It breaks the immutability guarantee. Every downstream artefact — cache hits, eval results, telemetry aggregations, incident forensics — references the version id. Mutating a published version silently invalidates every historical claim tied to it. Bug fixes, typos, and one-comma tweaks all become new versions.**
- D. It only matters if the surface is under compliance review; for internal tools, in-place edits are fine.

### Q12 — What rollback does *not* undo

A prompt version `v8` regressed in production. Oncall flipped the config binding `prod: v8 → prod: v7` within two minutes. Which statement is correct about what the rollback did and did not undo?

- A. The rollback immediately terminates in-flight v8 requests and rewrites their responses with v7's output.
- B. The rollback instantly restores cache-hit rate to the prior v7 baseline because the provider cache is keyed on the version id.
- C. **New requests route to v7; in-flight requests still finish on v8; the provider's cached prefix for v8 remains until its TTL expires (expect a temporary cost bump while v7's cache reseeds); any downstream side effects v8 already committed are not undone by the config revert. These three gaps are the known limits of rollback — they must be planned for separately, not assumed away.**
- D. The rollback has no observable effect on cost; caches are fully provider-managed and invisible to the application.

---

## Answer key

- **Q1 → C.** Chapter 01 §"How the four major providers cache" and the cross-provider summary table. OpenAI caches automatic prefixes; Anthropic uses `cache_control` breakpoints (up to four); Gemini uses a named `CachedContent` resource; Bedrock delegates to the underlying model (Claude on Bedrock takes the Anthropic-style marker; other model families differ). A router has to code around each surface.
- **Q2 → B.** Chapter 01 §"Explicit anti-patterns," anti-pattern 1 ("The chatty timestamp"). A timestamp in the system prompt changes every second and invalidates the cached prefix every request. Move to the per-request tail or round to the day.
- **Q3 → C.** Chapter 01 §"Explicit anti-patterns" (anti-pattern 2) and §"Structuring the prompt for cacheability." A tenant-specific system prompt fans the cache out per tenant; the tenant-agnostic shape keeps the cache-key blocks (1–2) stable and pushes tenant overlays into block 3 (or a downstream pass).
- **Q4 → C.** Chapter 02 §"Mechanism 1 — JSON mode (loose)." JSON mode promises the body parses as JSON — nothing about your schema. Extra/missing fields and wrong types are all valid JSON. Pair with Pydantic, or use Structured Outputs / strict tool-use for provider-side schema enforcement.
- **Q5 → C.** Chapter 02 §"Mechanism 4 — Outlines and grammar-constrained decoding (self-hosted)" and the four-mechanism decision table. On self-hosted inference servers (vLLM / TGI / SGLang), grammar-constrained decoding guarantees the shape by construction and eliminates shape-retry — "zero validation failures by construction."
- **Q6 → B.** Chapter 02 §"Semantic validation on top of schema validation." Cross-field constraints like `end_date >= start_date` or `total == sum(line_items)` are not schema-expressible in practice; `@model_validator` is the right home. Prompt instructions cannot be trusted to enforce them.
- **Q7 → C.** Chapter 03 §"Partial JSON parsing." Most of a partial stream is not valid JSON; use a permissive parser (e.g. `partial-json-parser`, or Instructor's `create_partial`) and treat partial field values as tentative until the stream ends.
- **Q8 → B.** Chapter 03 §"Cancellation, all the way through." The common bug is backends forgetting to close the upstream SDK stream when the downstream client goes away — the UI stops but the model keeps generating (and billing). The upstream-close assertion is the load-bearing test.
- **Q9 → C.** Chapter 04 §"Class 4 — Semantic validation failure." The explicit rule is "usually do not retry. A semantic failure means the model does not actually know the answer well enough. Retries produce hallucinations. Fall back to the explicit not-sure path." Return a typed refusal, not an exception.
- **Q10 → C.** Chapter 04 §"Repair with a sanitised error message." The safe form describes the constraint, not the observed value; does not echo user-controlled input; enumerates only failing fields; and caps the message length. Options A and B echo caller-controlled input and are known prompt-injection channels.
- **Q11 → C.** Chapter 05 §"Five guarantees," guarantee 2 (immutability). A "you can edit yesterday's version" mode in a registry is a feature you should turn off; published versions are frozen, and bug fixes / typos go into a new version.
- **Q12 → C.** Chapter 05 §"Rollback in production" and §"What rollback does not fix." Rollback switches new requests to the prior version in seconds, but it does not terminate in-flight requests, does not instantly restore the provider's cache (v7's prefix reseeds, expect a temporary cost bump), and does not undo side effects that v8 already committed. Plan for these separately.
