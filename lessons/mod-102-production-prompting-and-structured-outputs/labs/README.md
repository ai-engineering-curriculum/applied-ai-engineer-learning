# Labs for mod-102 — Production Prompting and Structured Outputs

Guided, step-by-step hands-on sessions that cement specific chapter reflexes. Labs complement (do not duplicate) the five open-ended exercises in `../exercises/` — a lab walks you through a focused drill with commands and expected outputs; an exercise asks you to build a larger artefact end-to-end.

## Labs

- [lab-01 — Cache-Key Prefix Hash Drill](lab-01-cache-key-prefix-hash-drill.md) — 45–60 min. Render a small four-block prompt, SHA-256 the cache-key region (blocks 1–3), then introduce each of the six named anti-patterns from chapter 01 one at a time and watch exactly which edits flip the hash. No API key required. Covers [chapter 01](../01-cache-aware-prompt-design.md).
- [lab-02 — Walking a Streaming Event Trace](lab-02-walking-a-streaming-event-trace.md) — 45–60 min. Drive a walker against a pre-recorded Anthropic-style event stream with two concurrent tool calls; accumulate arguments per content-block index; identify the exact line numbers at which `json.loads` is safe and where an upstream cancel must fire. Covers [chapter 03](../03-streaming-and-cancellation.md).
- [lab-03 — Sanitising a Repair Message](lab-03-sanitising-a-repair-message.md) — 45–60 min. Write `describe_errors(ve)` from a hand-written constraint-description map and prove it with a load-bearing security test: a prompt-injection payload placed in `ValidationError.input` must not appear anywhere in the produced repair string. Covers [chapter 04](../04-retry-repair-and-fallback.md).

## Where labs fit in the module

Order of work for a learner going through mod-102:

1. Read all five chapters.
2. Run **lab-01** to cement the cache-key reflex before refactoring a real prompt.
3. Attempt **exercise-01** (refactor a real-shaped prompt and verify against a provider).
4. Attempt **exercise-02** (schema-safe extraction with Instructor + Outlines).
5. Run **lab-02** to cement the stream-parsing reflex before wiring a live stream.
6. Attempt **exercise-03** (end-to-end streaming with cancellation).
7. Run **lab-03** to cement the sanitiser reflex before building the full repair loop.
8. Attempt **exercise-04** (bounded retry + repair pipeline).
9. Attempt **exercise-05** (prompt versioning, promotion gate, rollback drill).
10. Take **quiz-01** as a self-check across all five chapters.
