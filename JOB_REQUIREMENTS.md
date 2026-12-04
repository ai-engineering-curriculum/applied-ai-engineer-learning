# Job Requirements — Applied AI Engineer

**Role level:** 30 (deep specialist, AI Engineering family — peer to `agentic-ai-engineer` and `ai-eval-engineer` at the same level; one level above the build-altitude peer `llm-application-developer` at level 25)
**Track:** `applied-ai-engineer-learning`
**Research window:** 2026-09-05 → 2026-12-04 (last 90 days)
**Today:** 2026-12-04

This file documents the requirements catalog used to seed and now maintain the Applied AI Engineer curriculum. Raw normalized data lives in [`.aicg/job-requirements.json`](.aicg/job-requirements.json); the planned curriculum lives in [`.aicg/curriculum-plan.json`](.aicg/curriculum-plan.json); this cycle's proposed additions (empty) live in [`.aicg/curriculum-plan-delta.json`](.aicg/curriculum-plan-delta.json).

## Status — 2026-12 cycle: fifth live pass, no curriculum additions

The 2026-08 cycle's 30 postings (`post-slice-a-01` … `post-slice-c-10`) remain out-of-window and are preserved in the raw JSON as historical reference only. The 2026-09 cycle's 6 postings (`post-slice-d-01` … `post-slice-d-06`, observed 2026-09-05, **exactly 90 days old** on the 2026-12-04 cycle date) sit at the window boundary and are **retained in-window this cycle** under the same '>90 days = out' convention the 2026-11 cycle used (91 days was out); on the next cycle date they will be 120 days old and will age out. The 2026-10 cycle's 8 postings (`post-slice-e-01` … `post-slice-e-08`, 60 days old) and the 2026-11 cycle's 15 postings (`post-slice-f-01` … `post-slice-f-15`, 30 days old) are also retained as the carry-forward base — total carry-forward is 29 postings. **6 additional postings were freshly observed this cycle**, bringing the total in-window sample to **35 postings** (comfortably clearing the ≥25-minimum):

| Post ID | Employer | Title | Location | Date observed |
|---|---|---|---|---|
| `post-slice-g-01` | CHAOS Industries | Applied AI Engineer | San Francisco, CA | 2026-12-04 |
| `post-slice-g-02` | CAIS | Applied AI Engineer | New York, NY | 2026-12-04 |
| `post-slice-g-03` | Sporty Group | Applied AI Engineer (LLM) | EMEA (remote-first) | 2026-12-04 |
| `post-slice-g-04` | Talkdesk | Applied AI Engineer | Remote (US) | 2026-12-04 |
| `post-slice-g-05` | Material Bank | Applied AI Engineer | Remote | 2026-12-04 |
| `post-slice-g-06` | Anthropic | Applied AI Engineer, Beneficial Deployments, Life Sciences (Molecular Design) | SF / NYC | 2026-12-04 |

Titles accepted this cycle (unchanged): `Applied AI Engineer`, `Applied LLM Engineer`, `Applied Generative AI Engineer`, `Product AI Engineer` / `AI Product Engineer`, `AI Software Engineer`, `AI Engineer` (when the JD emphasised shipping LLM features in a product), `Applied AI Software Engineer`, `Software Engineer, Agents / AI Agent`, and `Forward Deployed Engineer, Applied AI`. Postings carrying `Senior / Staff / Principal / Lead / Manager / Director / Head` modifiers were filtered out — this cycle that rule excluded Appian Principal/Lead Applied AI Engineer (still open), LTS Senior Applied AI Engineer, Venice.ai Principal Applied AI Engineer, Nscale Principal AI Product Engineer, and Addepar Sr. Software Engineer Customer-Facing Full-Stack. Candidate URLs that 404'd or redirected to shells this cycle: Augment Code (`augmentcomputing/jobs/4680036008` — role closed between search surfacing and fetch; page now reads 'no current openings'), Atomicwork and xAI (404 on fetch), and Gradial/Splitero/Snorkel AI/Babel Street all redirected to employer-root listing indexes (the known-unreliable Greenhouse pattern — employer-root URLs continue to return listing indexes rather than individual postings). Ashby, Lever, Workday, openai.com/careers, and tealhq.com continued to block the fetcher (403 / JS-only index) for the fifth consecutive cycle — this is now firmly a tooling gap that is losing coverage of ~30% of the market and should be resolved before next pass. **Anthropic concentration this cycle dropped to 37% (13 of 35 postings, down from 41% last cycle) via deliberate non-Anthropic diversification (5 of 6 fresh postings are non-Anthropic)**; still above last cycle's ≤30% target — continue to diversify next cycle.

Every requirement in the catalog carries at least one in-window posting citation in [`.aicg/job-requirements.json`](.aicg/job-requirements.json), with per-requirement `evidence_post_ids` and `evidence_frequency` recomputed against the 35-posting sample. **No net-new modules, exercises, or projects are proposed this cycle** — the continuity-bias gate (≥3 postings AND ≥30% frequency AND not incrementally coverable by an existing module) was cleared by zero candidate additions for the fifth cycle in a row. The empty [`.aicg/curriculum-plan-delta.json`](.aicg/curriculum-plan-delta.json) is the expected output when the market shape matches the existing curriculum, as it does this cycle.

Three forward-looking signals this cycle, all still **below** the gate:
- `candidate-ai-coding-tools` crossed the **3-citation threshold** flagged last cycle (now 3/35 = 9%, with Talkdesk g-04 joining Dscout e-02 and Addepar f-10). This is a working-style meta-skill, not a technical topic — next cycle, note in `PREREQUISITES.md` as a working-style expectation pointing at `ai-infra-junior-engineer-learning` for AI-tool craft. Do NOT add curriculum content here.
- `candidate-life-sciences-domain` held at 17% (now 6 distinct life-sciences variants in-window with Anthropic Molecular Design g-06 added). Not a technical topic; the right home remains a short domain-specialisation on-ramp in `PREREQUISITES.md` — NOT a new module.
- `req-multimodal-and-voice-features` doubled from 7% → 14% (Material Bank image-based AI g-05 + Talkdesk CCaaS g-04 + CHAOS realtime video g-01 are fresh). Merged coverage (mod-108 + mod-105) is still correct scope. If the trajectory continues above 15% next cycle, revisit whether multi-modal deserves its own module — but the modality mix (video / voice / embeddings) is not yet one coherent scope.

The operational-themes drop partially reversed this cycle: `req-model-routing-and-provider-selection` rose from 0% → 3% (Sporty Group g-03's vLLM/SGLang citation is the first fresh in-sample citation in multiple cycles) and `req-cost-latency-slos-for-llm-features` rose from 0% → 6% (Sporty g-03 + Material Bank g-05). An explicit targeted sweep for `LiteLLM | OpenRouter | Portkey | Bedrock gateway | Vertex router` returned zero additional citations, confirming the 'gateway vocabulary rarely enumerated' pattern holds. The joint-signal demotion criterion with req-cost-latency has NOT been met — both requirements now carry fresh citations. `req-shipping-experimenting-and-rollbacks` held at 3% for a fifth consecutive cycle — see the under-represented table for the joint-demotion rationale.

`candidate-context-engineering` fell back from 24% → 20% as the Anthropic-Startups-fixed-phrase postings were not repeated by the fresh Anthropic variants (Molecular Design g-06 uses different language). The rapid-climb trajectory flagged last cycle has paused; do NOT rename mod-102 chapter 01 yet.

## Authoritative references (grounding)

The requirements catalog is anchored to the following public references, which are what postings hire against and which the modules consume as their primary source material. Full list, IDs, and per-module use notes live in [`.aicg/job-requirements.json → authoritative_references`](.aicg/job-requirements.json).

- **Provider APIs & SDKs** — [OpenAI Platform](https://platform.openai.com/docs), [Anthropic API](https://docs.anthropic.com/), [Google Gemini API](https://ai.google.dev/gemini-api/docs), [Google Vertex AI](https://cloud.google.com/vertex-ai/generative-ai/docs), [AWS Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/), [Azure AI Foundry](https://learn.microsoft.com/en-us/azure/ai-foundry/).
- **Agent SDKs & orchestration** — [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/), [Anthropic Claude Agent SDK](https://docs.anthropic.com/en/api/agent-sdk/overview), [LangChain](https://python.langchain.com/docs/introduction/) / [LangGraph](https://langchain-ai.github.io/langgraph/), [LlamaIndex](https://docs.llamaindex.ai/), [Model Context Protocol (MCP)](https://modelcontextprotocol.io/introduction).
- **Structured-output libraries** — [Instructor](https://python.useinstructor.com/), [Outlines](https://dottxt-ai.github.io/outlines/), [Vercel AI SDK](https://ai-sdk.dev/docs/introduction).
- **LLM gateways / routing** — [LiteLLM](https://docs.litellm.ai/), [OpenRouter](https://openrouter.ai/docs/quickstart), [Portkey](https://portkey.ai/docs/introduction).
- **Observability + eval** — [Arize Phoenix](https://docs.arize.com/phoenix), [Langfuse](https://langfuse.com/docs), [W&B Weave](https://weave-docs.wandb.ai/), [Braintrust](https://www.braintrust.dev/docs/start), [LangSmith](https://docs.smith.langchain.com/), [Promptfoo](https://www.promptfoo.dev/docs/intro/), [DeepEval](https://docs.confident-ai.com/), [RAGAS](https://docs.ragas.io/), [TruLens](https://www.trulens.org/). [OpenTelemetry Gen-AI conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/) and [OpenInference](https://github.com/Arize-ai/openinference) provide the wire format.
- **Guardrails** — [NVIDIA NeMo Guardrails](https://docs.nvidia.com/nemo/guardrails/), [Guardrails AI](https://www.guardrailsai.com/docs), [Meta Llama Guard / Purple Llama](https://ai.meta.com/research/publications/llama-guard-llm-based-input-output-safeguard-for-human-ai-conversations/), [OpenAI Moderation](https://platform.openai.com/docs/guides/moderation).
- **Inference serving (consumed at gateway boundary)** — [vLLM](https://docs.vllm.ai/), [HF TGI](https://huggingface.co/docs/text-generation-inference/index), [SGLang](https://docs.sglang.ai/). Deep serving depth is owned by `ai-infra-performance`.
- **Applied AI product references (worked examples)** — [Cursor](https://docs.cursor.com/), [GitHub Copilot](https://docs.github.com/en/copilot), [Sierra research](https://sierra.ai/research), [Harvey research](https://www.harvey.ai/research), [Perplexity Sonar API](https://docs.perplexity.ai/), [OpenAI Realtime API](https://platform.openai.com/docs/guides/realtime), [Hume EVI](https://dev.hume.ai/docs/empathic-voice-interface-evi/overview), [ElevenLabs](https://elevenlabs.io/docs).
- **Cost / caching / batching** — [OpenAI Prompt Caching](https://platform.openai.com/docs/guides/prompt-caching), [Anthropic Prompt Caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching), [OpenAI Batch API](https://platform.openai.com/docs/guides/batch), [MLPerf Inference Benchmark](https://mlcommons.org/benchmarks/inference-datacenter/).
- **Feature-flag / rollout** — [LaunchDarkly](https://docs.launchdarkly.com/), [OpenFeature (CNCF)](https://openfeature.dev/docs/reference/intro).
- **App-side safety, prompt-injection, and agent risk** — [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/), [OWASP Agentic AI threats & mitigations](https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/), [MITRE ATLAS](https://atlas.mitre.org/), [Google SAIF](https://safety.google/cybersecurity-advancements/saif/), [OpenAI Usage Policies](https://openai.com/policies/usage-policies/), [Anthropic Usage Policy](https://www.anthropic.com/legal/aup). Foundational papers: [AgentDojo](https://arxiv.org/abs/2406.13352), [InjecAgent](https://arxiv.org/abs/2403.02691).
- **Foundational eval / judge research (feature-side depth)** — [MT-Bench / Chatbot Arena](https://arxiv.org/abs/2306.05685), [G-Eval](https://arxiv.org/abs/2303.16634), [τ-bench](https://arxiv.org/abs/2406.12045), [SWE-bench Verified](https://openai.com/index/introducing-swe-bench-verified/), [RAGAS paper](https://docs.ragas.io/), [Model Cards](https://arxiv.org/abs/1810.03993).
- **Governance / standards (link-out interface only)** — [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework), [NIST GenAI Profile (AI 600-1)](https://airc.nist.gov/AI_RMF_Knowledge_Base/AI_RMF/Uses/GenAI-Profile), [EU AI Act (Regulation 2024/1689)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj), [ISO/IEC 42001](https://www.iso.org/standard/81230.html), [ISO/IEC 25059](https://www.iso.org/standard/80655.html).
- **Recipe libraries** — [OpenAI Cookbook](https://cookbook.openai.com/), [Anthropic Cookbook](https://github.com/anthropics/anthropic-cookbook).

## Methodology

1. **2026-08 baseline** — Sourced ~60 candidate postings via `WebSearch` across ATS aggregators (`boards.greenhouse.io`, `jobs.lever.co`, `jobs.ashbyhq.com`, `*.myworkdayjobs.com`) plus direct careers pages. 30 postings passed the filter — all now out of window.
2. **2026-09 fresh pass** — Accepted **6 fresh in-window postings** (`post-slice-d-01` … `post-slice-d-06`). At window boundary this cycle (90 days old).
3. **2026-10 fresh pass** — Accepted **8 fresh in-window postings** (`post-slice-e-01` … `post-slice-e-08`).
4. **2026-11 fresh pass** — Accepted **15 fresh in-window postings** (`post-slice-f-01` … `post-slice-f-15`).
5. **2026-12 fresh pass** — Re-swept the same aggregator set with a deliberate non-Anthropic diversification push per last cycle's `next_cycle_note`. Sourced ~20 candidate URLs across 4 WebSearch queries; hit 6 with usable JD bodies on individual-job Greenhouse URLs. Employer-root Greenhouse URLs (Gradial, Splitero, Snorkel AI, Babel Street) and Ashby/Lever/Workday/openai.com-careers continued to block the fetcher for the fifth consecutive cycle. An explicit targeted sweep for gateway vocabulary (`LiteLLM | OpenRouter | Portkey | Bedrock gateway | Vertex router`) in JD bodies returned zero additional citations. Accepted **6 fresh in-window postings** (`post-slice-g-01` … `post-slice-g-06`) — 5 non-Anthropic, 1 Anthropic. Sample now 35 postings.
6. `WebFetch` extracted verbatim requirement bullets, preferred qualifications, salary range, and a representative one-sentence scope quote from each accepted posting.
7. Each accepted posting was tagged with the requirement keys it evidences, drawn from the same fixed vocabulary aligned to the 12 planned modules. Emerging themes outside that vocabulary were tagged with a `candidate-` prefix. No new candidate themes were declared this cycle (existing ones continue to track); frequencies for all requirements and candidates were recomputed against the 35-posting sample.
8. Mapped every non-prerequisite requirement to (a) the role on our level ladder that should own it primarily and (b) the curriculum module that covers it.
9. Applied the **ownership rule** — assign coverage to the lowest-level role that genuinely requires the skill; higher-level tracks link back rather than duplicate. See the sibling packets and `ownership_rule` block in [`.aicg/job-requirements.json`](.aicg/job-requirements.json) for the full delegation matrix.
10. Ran the continuity-bias gate: no theme cleared ≥3 postings AND ≥30% frequency AND lacked incremental coverage in an existing module. `candidate-customer-facing-advisory` held at 51% (18/35) for the fourth consecutive cycle above gate but remains classified as role-shape / soft-skill (FDE variants), not a technical curriculum topic. `candidate-context-engineering` fell back from 24% → 20%. `candidate-life-sciences-domain` held at 17%. `candidate-enterprise-deployment-patterns` climbed from 24% → 26% (still below gate). `candidate-ai-coding-tools` crossed the 3-citation threshold at 9%. [`.aicg/curriculum-plan-delta.json`](.aicg/curriculum-plan-delta.json) is intentionally empty for the fifth consecutive pass.

## Requirement themes → curriculum ownership

The table lists each requirement theme, its posting frequency this cycle (`n/35`), its cycle-over-cycle trajectory (2026-08 → 2026-09 → 2026-10 → 2026-11 → 2026-12), its planned owner per the level hierarchy, and the curriculum coverage path.

| # | Theme | Freq (n/35) | Trajectory | Owner role | Coverage |
|---|---|---|---|---|---|
| 1 | Applied AI foundations & feature design: spec → LLM-feature architecture, provider / tier / shape choice, SLO mapping | 35/35 (100%) | 97% → 97% → 98% → 100% → 100% | `applied-ai-engineer` (this) | [`mod-101-applied-ai-foundations-and-feature-design`](lessons/mod-101-applied-ai-foundations-and-feature-design) |
| 2 | Production prompting & structured outputs: prompt caching, JSON mode / function calling, constrained decoding, streaming, prompt versioning | 26/35 (74%) | 70% → 69% → 73% → 76% → 74% | `applied-ai-engineer` | [`mod-102-production-prompting-and-structured-outputs`](lessons/mod-102-production-prompting-and-structured-outputs) |
| 3 | RAG integration in product: consuming a retriever design, citations / freshness / evidence UX, retrieval quality instrumentation | 14/35 (40%) | 40% → 36% → 41% → 34% → 40% | `applied-ai-engineer` | [`mod-103-rag-integration-in-product`](lessons/mod-103-rag-integration-in-product) |
| 4 | Tool calling & orchestration at product altitude: JSON schemas, MCP servers (host + custom-server), LangGraph / Agents SDK graphs, token / step / cost budgets | 30/35 (86%) | 77% → 69% → 75% → 86% → 86% | `applied-ai-engineer` | [`mod-104-tool-calling-and-orchestration`](lessons/mod-104-tool-calling-and-orchestration) |
| 5 | Shipping product agents: coding co-pilot / customer-experience / retrieval-with-actions / browsing / support shapes, memory, hand-offs, kill-switches | 35/35 (100%) | 87% → 89% → 91% → 100% → 100% | `applied-ai-engineer` | [`mod-105-shipping-product-agents`](lessons/mod-105-shipping-product-agents) |
| 6 | Feature-side evaluation: offline suites, judge with bias controls, snapshot-replay, eval-gated CI, sampled online eval, per-feature dashboards | 24/35 (69%) | 60% → 56% → 59% → 69% → 69% | `applied-ai-engineer` | [`mod-106-feature-side-evaluation`](lessons/mod-106-feature-side-evaluation) |
| 7 | Guardrails & safety on the surface: content moderation, prompt-injection defence, PII scrubbing, tool-abuse, OWASP LLM & Agentic Top 10 mapping | 3/35 (9%) | 13% → 11% → 14% → 10% → 9% | `applied-ai-engineer` | [`mod-107-guardrails-and-safety-on-the-surface`](lessons/mod-107-guardrails-and-safety-on-the-surface) |
| 8 | Model routing & provider selection: gateway (LiteLLM / OpenRouter / Portkey), classifier-gated routing, fallbacks, self-host vs managed, multi-modal | 1/35 (3%) | 23% → 19% → 16% → 0% → 3% | `applied-ai-engineer` | [`mod-108-model-routing-and-provider-selection`](lessons/mod-108-model-routing-and-provider-selection) |
| 9 | Cost & latency SLOs for LLM features: TTFT / TPOT / p50 / p95, prompt caching, batching, streaming UX budget, per-tenant cost | 2/35 (6%) | 13% → 11% → 9% → 0% → 6% | `applied-ai-engineer` | [`mod-109-cost-latency-slos-for-llm-features`](lessons/mod-109-cost-latency-slos-for-llm-features) |
| 10 | Observability, feedback & incident response: OpenTelemetry GenAI / OpenInference, span-attribute schema, sampling, incident playbooks, user-feedback triage | 8/35 (23%) | 33% → 31% → 32% → 21% → 23% | `applied-ai-engineer` | [`mod-110-observability-feedback-and-incidents`](lessons/mod-110-observability-feedback-and-incidents) |
| 11 | Shipping, experimenting & rollbacks: feature flags (LaunchDarkly / OpenFeature), canary / shadow, A/B, hot-rollback of a bad prompt, applied fine-tuning as a lever | 1/35 (3%) | 27% → 22% → 20% → 3% → 3% | `applied-ai-engineer` | [`mod-111-shipping-experimenting-and-rollbacks`](lessons/mod-111-shipping-experimenting-and-rollbacks) |
| 12 | Multi-modal & voice features: vision, image / video, real-time voice, TTS / STT — as a product-integration pattern rolled into routing & agent shape | 5/35 (14%) | 10% → 8% → 9% → 7% → 14% | `applied-ai-engineer` | Merged into [`mod-108-model-routing-and-provider-selection`](lessons/mod-108-model-routing-and-provider-selection) and [`mod-105-shipping-product-agents`](lessons/mod-105-shipping-product-agents) |
| 13 | Owning an applied-AI feature end-to-end: build-vs-buy across gateway / eval / agent SDK, incident-to-fixture loop, feature-card slice for governance | 35/35 (100%) | 93% → 94% → 95% → 100% → 100% | `applied-ai-engineer` | [`mod-112-owning-an-applied-ai-feature-end-to-end`](lessons/mod-112-owning-an-applied-ai-feature-end-to-end) |
| 14 | Engineering craft (Python, packaging, HTTP, testing, git, Docker) | n/a — prerequisite | `ai-infra-junior-engineer` (level 10) | Listed in [`PREREQUISITES.md`](PREREQUISITES.md); not re-taught |
| 15 | Classical ML / PyTorch / sklearn / FastAPI packaging / MLflow | n/a — prerequisite | `ml-engineer` (level 20) | Listed in [`PREREQUISITES.md`](PREREQUISITES.md); not re-taught |
| 16 | First-time LLM app construction (basic prompting, first chain, first tool call) | n/a — prerequisite | `llm-application-developer` (level 25) | Listed in [`PREREQUISITES.md`](PREREQUISITES.md); not re-taught — this curriculum picks up at production-integration altitude |
| 17 | RAG engineering depth (chunking, embeddings, vector DB internals, rerankers) | n/a — peer track | `rag-engineer` (level 25) | mod-103 owns RAG *integration*; RAG engineering linked out |
| 18 | Agent-framework depth (LangGraph / CrewAI / AutoGen internals, multi-agent) | n/a — peer track | `agentic-ai-engineer` (level 30) | mod-104 & mod-105 own *product-integrated* agents; framework depth linked out |
| 19 | AI eval program methodology depth | n/a — peer specialist | `ai-eval-engineer` (level 30) | mod-106 wires feature-side evals; program shape linked out |
| 20 | Model-eval methodology depth: validity theory, benchmark construction, statistical estimation, MLPerf | n/a — peer specialist | `model-evaluation-engineer` (level 30) | Consumed in mod-106 and mod-109; depth linked out |
| 21 | Post-training (SFT / PEFT / RLHF / DPO) depth | n/a — peer specialist | `fine-tuning-engineer` (level 30) | mod-111 uses hosted fine-tuning as an *applied* lever (see candidate frequency below); depth linked out |
| 22 | Alignment-risk methodology / harm modelling / red-team data generation | n/a — peer specialist | `ai-risk-engineer` (level 30) | mod-107 measures at the surface; harm-model design linked out |
| 23 | Release-assurance / regulator-facing shape | n/a — peer track | `ai-evaluation-engineer` (level 25, Governance family) | mod-112 documents the interface; assurance shape linked out |
| 24 | Governance / policy / model-card review depth | n/a — peer track | `ai-governance-analyst` (level 25) | Surfaced in mod-112; policy depth linked out |
| 25 | MLOps / model registry / self-service ML platform | n/a — peer track | `ai-infra-mlops` / `ai-infra-ml-platform` | mod-111 documents the interface; platform depth linked out |
| 26 | Inference serving performance (KV cache, batching, PagedAttention, quantisation) | n/a — peer track | `ai-infra-performance` (level 30) | mod-108 & mod-109 consume the interface; serving-perf depth linked out |
| 27 | Deep ML/AI security (model extraction, eval-set exfiltration, prompt-injection at platform depth) | n/a — higher level | `ai-infra-security-learning` (level 35) | Awareness in mod-107; deep treatment owned upstream |

### Emerging candidate themes (below continuity-bias gate, monitoring)

Themes surfaced during requirement tagging that do NOT meet the ≥30% frequency gate but are worth tracking next cycle. All are already covered incrementally in the existing curriculum — no new content is proposed.

| Candidate theme | Freq (n/35) | Trajectory | Where existing curriculum already covers it |
|---|---|---|---|
| Hosted fine-tuning as an applied lever (SFT for style / format / small distillation) | 2/35 (6%) | 20% → 17% → 14% → 3% → 6% | mod-111 already lists hosted fine-tuning as an applied lever; deeper SFT / PEFT / RLHF / DPO methodology deferred to `fine-tuning-engineer`. Sporty Group (g-03) adds fresh 'fine-tuning models with domain-specific data' citation. Still well below gate — do not promote |
| MCP server authoring (not just consuming vendor servers) | 1/35 (3%) | 10% → 11% → 9% → 3% → 3% | mod-104 chapter 03 covers hosts, servers, transports, and writing a custom host directly against the specification. Fresh citations (Talkdesk g-04) continue to frame MCP in a consume-side rather than authoring posture |
| Voice / conversational AI (TTS, STT, contact-center integration) | 2/35 (6%) | 10% → 8% → 9% → 3% → 6% | mod-108 covers voice as a routing decision; mod-105 covers voice agents as an agent shape. Talkdesk (g-04, 'contact center, CCaaS or conversational AI platforms') is the fresh in-sample citation for CCaaS-vertical vocabulary explicitly — first since 2026-08 |
| Full-stack shipping across frontend + backend + LLM layer | 8/35 (23%) | 20% → 22% → 25% → 24% → 23% | mod-112 owns feature-lifecycle ownership; the full-stack skill itself is upstream engineering craft (`ai-infra-junior-engineer`). Material Bank (g-05, TypeScript+Python ecosystems) carries fresh evidence. Stable at ~24%, still below the 30% gate |
| Named `context engineering` as a distinct skill | 7/35 (20%) | 8% → 11% → 24% → 20% | mod-102 already covers context-window assembly, prompt caching, and per-request budgets. **Fell back from the rapid-climb trajectory** — no fresh posting this cycle uses the explicit phrase 'context engineering' (the new Anthropic Molecular Design g-06 uses different language). Do NOT rename mod-102 chapter 01 yet; wait for the next cycle |
| Named agent observability / eval-in-production | 5/35 (14%) | 6% → 9% → 14% → 14% | mod-106 covers sampled online eval + judge-drift monitor; mod-110 covers span-attribute schema for tool calls and trajectories. Talkdesk (g-04, 'evaluation and observability tooling') adds fresh evidence alongside Future (f-12, Langfuse+OpenTelemetry+Datadog). Held at 14% |
| Life-sciences / biomedical vertical (genomics, clinical data, drug discovery) | 6/35 (17%) | 3% → 5% → 17% → 17% | Not directly covered — vertical-domain expertise sits outside the technical curriculum. Anthropic Molecular Design (g-06, protein/small-molecule design) adds the sixth distinct life-sciences variant. **Continues to pass the threshold for a `PREREQUISITES.md` domain-specialisation on-ramp — add this in the next PREREQUISITES.md refresh pointing at vertical-expertise resources, NOT a new module** |
| Enterprise deployment patterns (IT integration, tenancy, professional-services delivery) | 9/35 (26%) | 8% → 11% → 24% → 26% | mod-112 owns build-vs-buy and interface-to-platform decisions; deep enterprise-integration architecture belongs to platform / architect tracks. CHAOS Industries (g-01, defense/aerospace mission-critical) + CAIS (g-02, regulated enterprise) add fresh evidence. Climbing toward the 30% gate — if next cycle clears 30%, propose an exercise in mod-112 |
| Comfort using AI coding tools as part of the engineer's own workflow | 3/35 (9%) | 2% → 7% → 9% | Not covered as a technical topic — this is an engineering-craft meta-skill. Talkdesk (g-04, 'Daily use of AI coding tools, and good judgment about their output') is the third in-sample citation. **CROSSED the 3-citation threshold flagged last cycle** — note in `PREREQUISITES.md` next cycle as a working-style expectation; do NOT add curriculum content |
| Conversational agents (CCaaS, multi-turn CX flows) | 1/35 (3%) | 0% → 3% | mod-105 covers customer-experience agents. Talkdesk (g-04) is the first fresh citation since the 2026-08 postings aged out |

Candidate `candidate-customer-facing-advisory` (FDE / Solutions-Engineer / workshop-facilitator shape) held at **51%** (18/35) for the fourth consecutive cycle above the gate. Fresh evidence: CAIS (g-02, 'embed with business teams'), Talkdesk (g-04, 'unblocking partner engineers... workshops'), Anthropic Molecular Design (g-06, 'from advising, to prototyping'). Verdict unchanged — this is a role-shape / soft-skill theme (FDE / solutions-engineering variants of the role), not a technical curriculum topic. If a future cycle wants to teach it, the right home is a role-shape addendum in `PREREQUISITES.md` pointing at the `forward-deployed-engineer-learning` level-35 peer track as a career on-ramp (NOT a new module in this track).

If any technical candidate clears the gate next cycle, the delta should either extend the referenced module with an exercise or split out a dedicated module — do NOT duplicate what already exists.

## Posting evidence

35 in-window postings — the 6 sampled 2026-09-05 (at the 90-day window boundary this cycle), the 8 sampled 2026-10-05, the 15 sampled 2026-11-04, and 6 freshly sampled on 2026-12-04 (all date-observed within the 90-day window ending 2026-12-04). The 2026-08-05 postings (30 originally sampled) remain out-of-window and are retained in [`.aicg/job-requirements.json → postings`](.aicg/job-requirements.json) as historical reference only. Full verbatim requirement bullets, preferred qualifications, salary ranges, and requirement-key tags for every posting are in that JSON.

| # | Employer | Title | Location | Date observed | Post ID |
|---|---|---|---|---|---|
| 1 | Cognition | Product Engineer | San Francisco, CA / New York City, NY | 2026-09-05 | `post-slice-d-01` |
| 2 | Clera | Applied AI Engineer – AI & Automation | Berlin, DE (on-site) | 2026-09-05 | `post-slice-d-02` |
| 3 | Monte Carlo | Applied AI Engineer | Remote (Americas) | 2026-09-05 | `post-slice-d-03` |
| 4 | Anthropic | Applied AI Engineer | Tokyo, JP | 2026-09-05 | `post-slice-d-04` |
| 5 | Anthropic | Applied AI Engineer, Beneficial Deployments (Life Sciences) | SF / NYC | 2026-09-05 | `post-slice-d-05` |
| 6 | Anthropic | Applied AI Engineer, Enterprise | Munich, DE | 2026-09-05 | `post-slice-d-06` |
| 7 | Pagaya | Applied AI Engineer, Office of the CEO | New York, NY | 2026-10-05 | `post-slice-e-01` |
| 8 | Dscout | Applied AI Engineer – India | Remote – India | 2026-10-05 | `post-slice-e-02` |
| 9 | Anthropic | Applied AI Engineer, Enterprise | Paris, FR | 2026-10-05 | `post-slice-e-03` |
| 10 | Anthropic | Forward Deployed Engineer | Paris, FR | 2026-10-05 | `post-slice-e-04` |
| 11 | Savant Bio | AI Engineer — Applied AI | New York, NY | 2026-10-05 | `post-slice-e-05` |
| 12 | Anthropic | Applied AI Engineer | Sydney, AU | 2026-10-05 | `post-slice-e-06` |
| 13 | Sharebite | AI Engineer | Remote | 2026-10-05 | `post-slice-e-07` |
| 14 | Sony Interactive Entertainment | AI Software Engineer – D2C – SPOC | San Diego, CA | 2026-10-05 | `post-slice-e-08` |
| 15 | Anthropic | Applied AI Engineer, Public Sector | Washington, DC | 2026-11-04 | `post-slice-f-01` |
| 16 | Anthropic | Applied AI Engineer, Startups (Physical AI) | San Francisco, CA | 2026-11-04 | `post-slice-f-02` |
| 17 | Anthropic | Applied AI Engineer, Startups (Life Sciences) | SF / NYC | 2026-11-04 | `post-slice-f-03` |
| 18 | Anthropic | Applied AI Engineer, Startups | London, UK | 2026-11-04 | `post-slice-f-04` |
| 19 | Anthropic | Applied AI Engineer, Beneficial Deployments (Lab Automation) | London, UK | 2026-11-04 | `post-slice-f-05` |
| 20 | Anthropic | Applied AI Engineer, Enterprise | SF / NYC | 2026-11-04 | `post-slice-f-06` |
| 21 | Fanatics Inc. | Applied AI Engineer | New York, NY | 2026-11-04 | `post-slice-f-07` |
| 22 | Rackner | AI/ML Engineer — Generative AI Mission Systems | Remote (US) | 2026-11-04 | `post-slice-f-08` |
| 23 | HeyGen | Applied AI Engineer, Video Agent | SF / Palo Alto / LA / Toronto | 2026-11-04 | `post-slice-f-09` |
| 24 | Addepar | Software Engineer - Customer Facing Applied AI | Remote, USA | 2026-11-04 | `post-slice-f-10` |
| 25 | Engelhart | Applied AI Engineer | Berlin, DE | 2026-11-04 | `post-slice-f-11` |
| 26 | Future | Applied AI Engineer | Remote (continental US) | 2026-11-04 | `post-slice-f-12` |
| 27 | Seso | Software Engineer, AI/Agents | Remote (US) | 2026-11-04 | `post-slice-f-13` |
| 28 | Pallet | Software Engineer, Agent Delivery | San Francisco, CA (5d/wk in-office) | 2026-11-04 | `post-slice-f-14` |
| 29 | Iterative Health | Applied AI Engineer | Cambridge, MA / NYC | 2026-11-04 | `post-slice-f-15` |
| 30 | CHAOS Industries | Applied AI Engineer | San Francisco, CA | 2026-12-04 | `post-slice-g-01` |
| 31 | CAIS | Applied AI Engineer | New York, NY | 2026-12-04 | `post-slice-g-02` |
| 32 | Sporty Group | Applied AI Engineer (LLM) | EMEA (remote-first) | 2026-12-04 | `post-slice-g-03` |
| 33 | Talkdesk | Applied AI Engineer | Remote (US) | 2026-12-04 | `post-slice-g-04` |
| 34 | Material Bank | Applied AI Engineer | Remote | 2026-12-04 | `post-slice-g-05` |
| 35 | Anthropic | Applied AI Engineer, Beneficial Deployments, Life Sciences (Molecular Design) | SF / NYC | 2026-12-04 | `post-slice-g-06` |

### Top skills by frequency (this cycle)

The top-10 skills across the 35 in-window postings, in descending order (with cycle trajectory):

1. **Applied AI foundations & feature design** — 100% (97% → 97% → 98% → 100% → 100%)
2. **Shipping product-embedded agents** — 100% (87% → 89% → 91% → 100% → 100%)
3. **Owning an applied-AI feature end-to-end** — 100% (93% → 94% → 95% → 100% → 100%)
4. **Tool calling & orchestration (JSON schemas, MCP, LangGraph / Agents SDK)** — 86% (77% → 69% → 75% → 86% → 86%)
5. **Production prompting & structured outputs** — 74% (70% → 69% → 73% → 76% → 74%)
6. **Feature-side evaluation (offline / online, eval-gated CI, judge design)** — 69% (60% → 56% → 59% → 69% → 69%)
7. **Customer-facing advisory / FDE role shape** — 51% (30% → 33% → 34% → 52% → 51%) *(role-shape theme, not a technical topic — retained out of curriculum scope; see emerging candidates table)*
8. **RAG integration at the product surface** — 40% (40% → 36% → 41% → 34% → 40%)
9. **Enterprise deployment patterns** — 26% (8% → 11% → 24% → 26%) *(candidate theme, climbing toward gate)*
10. **Full-stack shipping across frontend + backend + LLM layer** — 23% (20% → 22% → 25% → 24% → 23%) *(candidate theme, stable; see emerging candidates table)*

### Skills expected but under-represented this cycle

Some themes that the module plan invested in showed up less frequently than the module hours suggest. This is a monitoring signal, not a demotion signal — the operational-themes pattern (routing, cost-latency, shipping-rollouts, observability, guardrails) consistently sits in the 0-25% band because these are table-stakes operational concerns that JDs almost never enumerate.

- **Model routing & provider selection** — **3%**, up from 0% (mod-108 is 12 hours). Five cycles below the 30% gate, but the first fresh in-sample citation in multiple cycles arrived this cycle: Sporty Group (g-03, 'operating open-weight models with frameworks such as vLLM or SGLang, including load testing and GPU memory optimisation'). An explicit targeted sweep for `LiteLLM | OpenRouter | Portkey | Bedrock gateway | Vertex router` returned zero additional citations, confirming the 'gateway vocabulary rarely enumerated' interpretation holds. The joint-signal demotion criterion with req-cost-latency has NOT been met — do not demote. If a sixth cycle drops back to 0 AND the targeted gateway sweep still returns 0, revisit.
- **Cost & latency SLOs for LLM features** — **6%**, up from 0% (mod-109 is 12 hours). Five cycles below the gate, but first fresh citations in multiple cycles: Sporty Group (g-03, 'trade-offs between quality, response time and cost') and Material Bank (g-05, 'balance trade-offs across latency, cost, scalability, accuracy, reliability, and user experience'). Neither names TTFT / TPOT / prompt caching / batch API explicitly, but both clearly cite the cost / latency trade-off engineering mod-109 covers. Supports 'table-stakes-not-enumerated' interpretation — do not demote.
- **Guardrails & safety on the surface** — 9%, down from 10% (mod-107 is 14 hours). Five cycles below the gate, now stabilising in the 9-14% band. No fresh citations this cycle; CHAOS Industries 'robustness testing' and CAIS 'data sensitivity, security' are safety-adjacent but not product-surface guardrails. The stable-floor pattern (9-14% for five cycles) looks like noise around a real but rarely-enumerated level, not a decline. Retain mod-107 at current shape.
- **Observability, feedback & incident response** — 23%, up from 21% (mod-110 is 13 hours). Below the 30% gate but recovered mildly. Fresh evidence: CHAOS (g-01, 'ML observability' in required bullets), Talkdesk (g-04, 'evaluation and observability tooling' preferred). Retain at current scope.
- **Shipping, experimenting & rollbacks** — 3%, held (mod-111 is 13 hours). Fifth consecutive cycle at ≤5%. Previous cycle's demotion criterion was 'if a fifth cycle also stays at ≤5%, revisit whether mod-111 should shrink.' Criterion technically met this cycle — flagged for explicit next-cycle review, but do NOT demote in isolation because all five operational themes (routing, cost-latency, shipping-rollouts, observability, guardrails) show the same 'rarely enumerated but table-stakes' pattern; demoting any one of them misses the systemic signal. Next cycle: either run a targeted search for feature-flag / canary / hot-rollback vocabulary OR propose a joint demotion plan across operational themes.
- **Multi-modal & voice features** — 14%, doubled from 7% (merged into mod-108 + mod-105). Fresh evidence: CHAOS (g-01, realtime video), Talkdesk (g-04, CCaaS conversational AI), Material Bank (g-05, multimodal / image-based AI). Still below gate but strongest growth signal this cycle. Merged coverage holds; if trajectory stays above 15% next cycle, revisit whether multi-modal deserves its own module — but the modality mix (video / voice / image) is not yet one coherent scope.
- **Applied fine-tuning as a lever** — 6% as a candidate theme, up from 3% (mod-111 covers it inline). Sporty Group (g-03) adds fresh 'fine-tuning models with domain-specific data' citation. Still below gate; not worth splitting into a dedicated module.

## Ownership map — quick reference

When routing a posting to a curriculum, use this ownership decision to keep the curriculum from drifting into peer territory:

- **Applied AI Engineer** (this track, level 30, AI Engineering family) — owns *end-to-end production integration* of LLM/agent/RAG features into a product surface: spec → feature architecture → provider selection → prompting → structured outputs → RAG integration → tool calling → agent shape → guardrails → routing → cost / latency SLOs → observability → feature flags & rollouts → incident response → feature-card slice for governance. **Product-integration altitude is the differentiator against peers.** Applied AI features earn revenue.
- **LLM Application Developer** (peer, level 25, AI Engineering family) — owns *first-time* LLM app construction: what does a prompt do, what does a chain look like, how do I call a tool, how do I stand up a vector store. This curriculum picks up at level 30 and adds production-integration depth. Cross-training: point learners here first if they have never built an LLM app.
- **Agentic AI Engineer** (peer, level 30, AI Engineering family) — owns agent-framework methodology depth (LangGraph / CrewAI / AutoGen / OpenAI Agents SDK / Anthropic Agent SDK internals; multi-agent orchestration; memory-system engineering). Cross-training: point learners here for framework depth; this curriculum owns product-embedded agent features.
- **AI Evaluation Engineer** (peer, level 30, AI Engineering family) — owns AI-application evaluation program methodology depth (trace warehouse architecture, eval-data-platform slice, judge-vs-human calibration methodology at product scale, RAG-eval methodology, safety-eval methodology). Cross-training: point learners here for eval program depth; this curriculum wires evals into features and consumes the program.
- **Model Evaluation Engineer** (peer, level 30, ML Engineering family) — owns benchmark / statistical / cross-modality model-eval methodology and MLPerf serving benchmarks. Consumed in mod-106 and mod-109.
- **RAG Engineer** (peer, level 25, ML Engineering family) — owns RAG *engineering* depth (chunking, embeddings, vector DB internals, rerankers, hybrid search). This curriculum owns RAG *integration* at the product surface.
- **AI Risk Engineer** (peer, level 30) — owns alignment-risk methodology / harm modelling / red-team data generation. mod-107 measures at the surface; harm-model authoring is owned there.
- **Fine-tuning Engineer** (peer, level 30) — owns post-training depth (SFT / PEFT / RLHF / DPO). mod-111 uses hosted fine-tuning as an *applied* lever only.
- **Senior ML Engineer** (peer, level 30, ML Engineering family generalist) — consumes this curriculum's applied-AI integration playbook in cross-track release reviews.
- **AI Infra ML Platform / MLOps / Performance** (peer level-25 to 30) — hosts model routing, eval-as-a-service, inference serving; this curriculum consumes the interface.
- **Staff / Principal / Senior Agentic AI / Agentic Systems Architect** (level 40+) — inherit this packet for architectural and cross-team scope.
- **Head of AI Governance** (level 40, Governance family) — consumes applied-AI evidence in board-level reporting.
- **AI Infra Security** (level 35) — owns deep AI/ML security; surfaced as awareness in mod-107.

## Differentiation versus the closest AI Engineering peers

The AI Engineering family carries several tracks that share vocabulary. Posting research must disambiguate carefully:

| Track | Family | Level | Owns |
|---|---|---|---|
| `applied-ai-engineer` (this) | AI Engineering | 30 | Product-embedded LLM/agent/RAG feature ownership end-to-end — the engineer who ships and operates a revenue-earning AI feature |
| `llm-application-developer` | AI Engineering | 25 | First-time LLM app construction (prompts, chains, first tool, first RAG) — the on-ramp to this track |
| `agentic-ai-engineer` | AI Engineering | 30 | Agent-framework methodology depth (LangGraph / Agents SDK internals, multi-agent orchestration, memory system engineering) |
| `ai-eval-engineer` | AI Engineering | 30 | AI-application evaluation program methodology depth (trace warehouse, eval-data-platform, program ownership) |
| `rag-engineer` | ML Engineering | 25 | RAG *engineering* depth (chunking, embeddings, vector DB internals, rerankers) |

If a posting emphasises **shipping and operating an LLM feature in a real product** — routing / prompt caching / guardrails / feature-flag rollout / on-call for a live AI feature / cost per user — route it here.
If it emphasises **first-time LLM app building** without production integration depth, route it to `llm-application-developer` (level 25).
If it emphasises **agent framework internals or multi-agent research**, route it to `agentic-ai-engineer`.
If it emphasises **AI-application evaluation program ownership** across many features and teams, route it to `ai-eval-engineer`.
If it emphasises **retriever / embedding / vector DB internals**, route it to `rag-engineer`.
