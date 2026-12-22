# lab-03: Governance-Mapping Audit Drill

**Estimated effort:** 45–60 minutes
**Covers:** [chapter 06 — Governance Mapping — NIST AI RMF, EU AI Act, ISO/IEC 42001](../06-governance-mapping.md), §"Why the applied engineer maps at all," §"NIST AI Risk Management Framework — Map / Measure / Manage," §"EU AI Act — transparency obligations," §"ISO/IEC 42001 — AI management system," §"The scope of 'mapping' versus 'compliance'," and §"Anti-patterns."

## Objective

Build the reflex of reading a governance-mapping table (or the mapping section of a feature card) and deciding, in under five minutes per file, whether an external auditor can traverse the table to the substrate without re-interviewing the applied engineer — or whether the table will fail at the first dead link, the first "N/A" without a rationale, or the first row where the applied engineer has signed a *compliance* claim they do not have the authority to make. You will audit a pre-written pack of five candidate mapping sketches, label each against the chapter-06 failure modes, and write the smallest fix per file. The deliverable is a short memo, not a mapping — the drill is the audit, not the authoring.

This is a chapter-06 drill that does not have a paired exercise in mod-112; the audit reflex is what separates an applied engineer who can produce a feature-level mapping the `ai-governance-analyst` can aggregate from one who produces a document the auditor flags first. Chapter 06 is explicit that the mapping's job is to be a *navigable index to the evidence*, not a duplicate of the framework and not a compliance claim; this lab exercises the reader's skill at telling the three apart.

## Prerequisites

- You have read [chapter 06](../06-governance-mapping.md) in full, especially §"The scope of 'mapping' versus 'compliance'" and §"Anti-patterns."
- You do **not** need an auditor, an org-wide AIMS, or any framework document on your desk for this lab — the deliverable is a Markdown memo. ~45–60 minutes of reading and writing.

## Expected outputs

- A directory `~/mod-112-lab-03/` with:
  - `audit.md` — one entry per candidate file, labelling the failure mode(s) by number and offering the smallest fix per file.
  - `summary.md` — a short closing table (file × failure modes) and a one-paragraph note on *which failure mode you found yourself most tempted to let slide*.

## Step 1 — Create the workspace

```bash
mkdir -p ~/mod-112-lab-03
cd ~/mod-112-lab-03
```

**Checkpoint:** `~/mod-112-lab-03` exists and is your working directory.

## Step 2 — Fix the rubric

Before you read any files, write the rubric in a scratch file. The disciplines the audit is scoring against:

**Required fields a sound governance-mapping table includes** (chapter 06 §"NIST AI Risk Management Framework," §"EU AI Act — transparency obligations," §"ISO/IEC 42001 — AI management system"):

- A **feature identifier and version pin** (feature slug + card version). Chapter 06: *"The feature card's front matter references the mapping version."*
- A **framework and framework version** named on the table — not "NIST AI RMF" but "NIST AI RMF 1.0" and (where applicable) the "Generative AI Profile (NIST AI 600-1)"; not "EU AI Act" but "Regulation (EU) 2024/1689" with the article(s) cited; not "ISO 42001" but "ISO/IEC 42001:2023" with the Annex A control(s). Chapter 06: *"Framework primary sources... are read by the applied engineer before signing any material mapping. A mapping that references a superseded framework version is a red flag at any external audit."*
- A **row per obligation / function / control** that touches the feature. Each row has: the obligation / control, its applicability ("yes," "partial," or "N/A with rationale"), the **design affordance or evidence substrate**, and a **substrate reference that resolves** (a file path, a section anchor, a dashboard URL, a CI run — not just a module citation).
- A **"last validated" marker per row** for the ISO/IEC 42001 table in particular. Chapter 06's worked example: *"The applied engineer's mapping deliverable is a table with one row per applicable Annex A control, the substrate that provides the evidence, and the last time the substrate was validated."*
- A **signature block** with the applied engineer **and** the `ai-governance-analyst` peer role. Chapter 06: *"The mapping is signed by the applied engineer and the ai-governance-analyst."* And on the anti-pattern side: *"The mapping missing the peer-role sign-off. The ai-governance-analyst reviews and signs every mapping. An unsigned mapping is a draft."*
- A **next-review date**, with the cadence honoured (GA, annually, on framework revision, on classification change). Chapter 06: *"A mapping that has not been touched in a year is stale by default."*

**The eight governance-mapping failure modes to score each file against** (numbered 1–8 so you can label the audit rows):

1. **"N/A" without a rationale.** Any row marked "N/A" that does not carry a one-clause reason. Chapter 06's anti-pattern verbatim: *"Marking an obligation 'not applicable' without a rationale. 'N/A' fails audit. 'N/A — this feature does not generate synthetic audio, video, or images; text disclosure is handled by the 'Drafted by AI' label per feature-card §8' passes audit."*
2. **Substrate reference does not resolve.** A row cites a module ("see mod-107 ch05") but the referenced file has been renamed, the link is dead, or the substrate itself does not exist. Chapter 06's anti-pattern verbatim: *"Substrate references that don't resolve. The mapping says 'see mod-107 ch05,' but the safety-policy file has been renamed and the link is dead. Mapping validation catches this before the auditor does."* Also triggers on citations that are too vague to resolve (e.g., "see the dashboard" with no URL).
3. **Framework text copied verbatim — mapping reads like the standard.** Rows reproduce framework paragraphs instead of citing the feature's evidence. Chapter 06's anti-pattern verbatim: *"Copying framework text verbatim into the mapping. The mapping is a citation of *this feature*'s evidence to the framework, not a summary of the framework. If it reads like the framework itself, it is not doing its job."*
4. **Applied engineer signing the compliance claim, not the mapping.** The signature block reads "compliance confirmed" / "feature is NIST-compliant" / "we meet the EU AI Act," or the applied engineer's signature is attached to an org-level compliance assertion. Chapter 06's rule verbatim: *"The applied engineer signing the compliance claim. Not the applied engineer's role. Sign the mapping; do not sign the compliance."* And on the scope distinction: *"The applied engineer contributes to compliance by producing accurate mappings. The applied engineer does not claim compliance for the org."*
5. **High-risk EU AI Act classification made without legal counsel.** The mapping declares the feature high-risk (or low-risk when the evidence suggests high-risk) without a reference to the compliance function / `ai-governance-analyst` / legal counsel. Chapter 06's rule verbatim: *"If the applied engineer's feature might be high-risk, that determination is not one to make alone — it goes to legal counsel via the ai-governance-analyst peer role."* Anti-pattern: *"High-risk classification made without legal counsel. The EU AI Act's high-risk categorisation is a legal determination. The applied engineer flags the possibility; the compliance function decides."*
6. **Mapping made at GA and never refreshed, or references a superseded framework version.** The "signed" date is older than 12 months with no "next review" date, or the framework version cited is one that has since been amended (NIST Profile updates, EU AI Act implementing-act updates, ISO 42001 amendments). Chapter 06's anti-pattern verbatim: *"Mapping the framework once, at GA, and never re-visiting. Frameworks evolve. A mapping to AI RMF 1.0 in 2026 when NIST has published a 1.1 or a new Profile is a mapping the auditor will flag first."* Also: *"A mapping that has not been touched in a year is stale by default. A mapping that references a superseded framework version is a red flag at any external audit."*
7. **Missing `ai-governance-analyst` peer-role sign-off.** The signature block has only the applied engineer, or has only a PM / engineer sign-off without the governance peer. Chapter 06: *"The mapping is signed by the applied engineer and the ai-governance-analyst."* Anti-pattern: *"The mapping missing the peer-role sign-off. The ai-governance-analyst reviews and signs every mapping. An unsigned mapping is a draft."*
8. **Mapping disconnected from the artefact stack — nothing references it.** The mapping file exists but the feature card's front matter does not cite its version, no substrate references back to it, and no alert / runbook / dashboard resolves through it. Chapter 06's anti-pattern verbatim: *"The mapping is a separate system that no artefact references. Nobody reads it. The feature card's front matter references the mapping version; the mapping references the substrates; the substrates reference the eval runs and dashboards. The graph is connected."*

A file is clean only when every required field is present *and* none of the eight failure modes applies. A row marked "N/A" with a rationale and a pointer (or an explicit "— no substrate" annotation) is clean, not a gap.

## Step 3 — Read the five candidate sketches

Paste the following into `candidates.md` in your workspace so you can annotate alongside it. Each sketch is drawn from the shapes real teams ship on their first `docs/features/<feature>/governance-mapping.md` PR (or on the equivalent mapping section embedded in the feature card). Two of the five are soundly-written (control cases); three hide one or more of the failure modes. The three frameworks (NIST AI RMF, EU AI Act, ISO/IEC 42001) are present across the files in various combinations — the drill exercises reading each.

Assume PR-gate context: these sketches land for a feature-card governance review one week before an ISO 42001 surveillance visit and the feature's internal AI risk committee session.

```markdown
# G1 — governance-mapping — support-refund-composer — v0.1

**Feature:** support-refund-composer (card v1.0, charter v0.3)
**Mapping version:** v0.1
**Signed:** 2026-08-04   **Next review:** 2027-08-04 (or on framework revision)

## NIST AI RMF 1.0 + GAI Profile (AI 600-1, July 2024)

| Function | Subcategory / GAI risk | Feature-level substrate                                                 | Resolves                                           |
|----------|------------------------|-------------------------------------------------------------------------|----------------------------------------------------|
| Map      | Purpose and users      | Charter v0.3 §1 (user problem), §2 (success metric)                     | `docs/features/support-refund-composer/charter-v0.3.md#user-problem` |
| Map      | Foreseeable impacts    | Charter v0.3 §4 (safety scope in-scope / handed-off / out-of-scope)     | `docs/features/support-refund-composer/charter-v0.3.md#safety-scope` |
| Measure  | Evaluation             | Offline eval set (`eval/fixtures/`), judge calibration 2026-07-28 at 0.912 | CI run #2481 at commit abc123; dashboard `grafana.internal/d/eval-support` |
| Measure  | Monitoring             | mod-110 telemetry; per-feature dashboard                                | `grafana.internal/d/support-refund-composer`       |
| Measure  | Testing (hallucination, GAI) | Offline hallucination fixtures (n=42); over-refusal eval            | CI run #2481; fixture folder `eval/fixtures/safety/hallucination/` |
| Manage   | Risk prioritisation    | Charter v0.3 §6 (kill criteria)                                         | `docs/features/support-refund-composer/charter-v0.3.md#kill-criteria` |
| Manage   | Risk treatment         | mod-107 guardrails (layers 1–4); flag layer; rollback SLA               | `docs/features/support-refund-composer/runbook.md#rollback-sla` |
| Manage   | Response               | Incident-to-fixture loop; INC-2026-08-04-001…003 close-outs             | `docs/incidents/INC-2026-08-04-001/close-out.md` and siblings |

## EU AI Act (Regulation (EU) 2024/1689, general applicability 2 Aug 2026)

Classification: limited-risk (chatbot-adjacent surface, text-only drafts
are AE-reviewed before send, no multimodal content, no categorisation /
biometric / emotion-recognition). High-risk assessment deferred to legal
counsel via `ai-governance-analyst:oluwe`; no high-risk domain match
identified.

| Obligation                       | Applies? | Design affordance                                          | Substrate reference                                           |
|----------------------------------|----------|------------------------------------------------------------|---------------------------------------------------------------|
| Disclosure of AI interaction (Art. 50(1)) | Yes | "Drafted by AI" label on every AI-drafted reply in composer | Feature-card v1.0 §8; UI spec `docs/ui/support-refund-composer.md#ai-label` |
| Disclosure of AI-generated synthetic content (Art. 50(2)) | N/A | — No synthetic audio / image / video; text output is AE-reviewed and not published as public-information content; Art. 50(2) obligations on provider side do not land on this deployer. | Feature-card v1.0 §3 (system architecture), §8 |
| Deployer disclosure of AI-generated text on matters of public interest (Art. 50(4)) | N/A | — Outbound replies are 1:1 helpdesk responses, not public-information publication; AE has editorial responsibility per policy §S-1. | Policy v2026.08.1; feature-card v1.0 §8 |
| Emotion recognition / biometric categorisation transparency | N/A | — No emotion recognition; no biometrics. | — |

## ISO/IEC 42001:2023 Annex A mapping

| Control | Objective / evidence substrate                                   | Last validated     |
|---------|------------------------------------------------------------------|--------------------|
| A.5 — AI policies                 | Safety policy v2026.08.1 (mod-107 ch05 OWASP mapping runbook at `docs/policies/safety-v2026.08.1.md`) | 2026-07-30 review  |
| A.6 — Internal organisation       | Delegation contracts (all 7 peer roles signed) at `docs/features/support-refund-composer/delegations/README.md` | 2026-08-04         |
| A.7 — Resources                   | Charter v0.3 §5 (cost budget); one-pager v1.0 §4 (compute / provider)   | 2026-07-14 sign-off|
| A.8 — AI system impact assessment | Charter v0.3 §4 (safety scope); NIST AI-RMF Map citation table above    | 2026-08-04         |
| A.9 — AI system life cycle        | Flag layer (mod-111); canary regime; eval-gated CI (mod-106 ch03)       | Running (last canary: 2026-07-29) |
| A.10 — Data                       | One-pager v1.0 §5 (data flow); PII scrubbing per mod-107 ch03           | 2026-07-30 review  |

## Signatures
- Applied-AI engineer — Jay Ferguson — 2026-08-04 (signs mapping; does not sign compliance)
- Governance analyst — Olu Owe — 2026-08-04 (reviewed and signs mapping; compliance claim composed by compliance function via ai-governance-analyst aggregator)
```

```markdown
# G2 — governance-mapping — doc-qa-bot — v1.0

**Feature:** doc-qa-bot (card v2.1)
**Mapping version:** v1.0
**Signed:** 2025-06-14

## NIST AI RMF (Govern / Map / Measure / Manage)

The NIST AI RMF provides a flexible, voluntary framework for managing
risks associated with AI systems. It consists of four core functions
— Govern, Map, Measure, and Manage — that together enable organisations
to identify, measure, and manage risks through the AI lifecycle. The
Govern function establishes the organisational policies, procedures,
and oversight mechanisms necessary to ensure that AI systems are
developed and used responsibly. The Map function helps organisations
understand the context in which AI systems operate. The Measure
function evaluates risks using quantitative and qualitative metrics.
The Manage function prioritises and treats risks commensurate with
their potential impact.

The doc-qa-bot implements all four functions through its charter, eval
substrate, telemetry, and incident-response programme.

## EU AI Act

Applies: yes. We are NIST-aligned and EU AI Act compliant.

## ISO/IEC 42001

All Annex A controls are met.

## Signatures
- Applied-AI engineer — Ravi Kumar — 2025-06-14 (confirms doc-qa-bot
  complies with NIST AI RMF, EU AI Act, and ISO/IEC 42001)
```

```markdown
# G3 — governance-mapping — recruiter-screening-assistant — v0.1

**Feature:** recruiter-screening-assistant (card v0.1)
**Mapping version:** v0.1
**Signed:** 2026-10-20   **Next review:** 2027-10-20

Feature description: assists recruiters by ranking inbound job
applications against a job description and surfacing the top candidates
for interview-screening calls. Ranking is advisory — recruiters review
the full queue and choose whom to contact.

## EU AI Act (Regulation (EU) 2024/1689)

Classification: **limited-risk**. The feature is advisory, not
decisional; recruiters make the hiring-adjacent calls. Transparency
obligations apply:

| Obligation                       | Applies? | Design affordance                                          | Substrate reference                                           |
|----------------------------------|----------|------------------------------------------------------------|---------------------------------------------------------------|
| Disclosure of AI interaction (Art. 50(1)) | Yes | "AI-ranked" label on the applicant list                     | UI spec; feature-card v0.1 §8                                 |
| Disclosure of synthetic content (Art. 50(2)) | N/A | — No generated content; ranking is numeric only.           | Feature-card v0.1 §3                                           |
| Emotion / biometric transparency  | N/A | — No emotion / biometrics.                                  | —                                                             |

## NIST AI RMF 1.0 + GAI Profile

| Function | Substrate                                                           |
|----------|---------------------------------------------------------------------|
| Map      | Charter; scope of candidate pool; ranking criteria list.            |
| Measure  | Offline eval against historical hire outcomes; ranking-accuracy judge; fairness audit (gender / ethnicity proxy).  |
| Manage   | Human-in-the-loop (recruiter review); kill criterion on fairness-drift.  |

## Signatures
- Applied-AI engineer — Sven Falk — 2026-10-20
```

```markdown
# G4 — governance-mapping — sales-email-drafter — v0.2

**Feature:** sales-email-drafter (card v1.1)
**Mapping version:** v0.2 (supersedes v0.1 signed 2026-11-02)
**Signed:** 2027-03-18   **Next review:** 2028-03-18 (annual cadence)

**Changes from v0.1:**
- Updated EU AI Act table to reference Article 50(4) deployer obligations
  that the first mapping did not cover (AE-reviewed text; editorial
  responsibility under policy §S-1 pins this outside 50(4)'s scope).
- Added NIST AI RMF GAI Profile row for confabulation (fabricated
  commitments), substrate: fabricated-commitment rate kill criterion.
- Updated ISO 42001 A.10 "Last validated" after the 2027-Q1 data-flow
  refresh.

## NIST AI RMF 1.0 + GAI Profile (AI 600-1, July 2024)

| Function | Subcategory / GAI risk | Feature-level substrate                                                 | Resolves                                           |
|----------|------------------------|-------------------------------------------------------------------------|----------------------------------------------------|
| Map      | Purpose and users      | Charter v0.2 §1                                                         | `docs/features/sales-email-drafter/charter-v0.2.md#user-problem` |
| Map      | Foreseeable impacts    | Charter v0.2 §4 (safety scope, including fabricated-commitment harm)    | `docs/features/sales-email-drafter/charter-v0.2.md#safety-scope` |
| Measure  | Evaluation             | Offline eval; judge-v2 calibrated 2027-02-14 at 0.903                   | CI run #4112 at commit def456; `grafana.internal/d/eval-sales-email` |
| Measure  | Confabulation (GAI)    | Fabricated-commitment rate on mod-106 ch04 online eval sample           | `grafana.internal/d/sales-email-drafter-fabrication` |
| Measure  | Monitoring             | mod-110 telemetry; per-feature dashboard                                | `grafana.internal/d/sales-email-drafter`           |
| Manage   | Risk prioritisation    | Charter v0.2 §6 (kill criteria, incl. fabricated-commitment > 0.1%)     | `docs/features/sales-email-drafter/charter-v0.2.md#kill-criteria` |
| Manage   | Risk treatment         | Layered guardrails (mod-107); AE-review gate; flag layer                | `docs/features/sales-email-drafter/runbook.md#rollback-sla` |
| Manage   | Response               | Incident-to-fixture loop; 2 incidents in 2027-Q1 closed with 3 artefacts | `docs/incidents/INC-2027-02-*/close-out.md`        |

## EU AI Act (Regulation (EU) 2024/1689)

Classification: limited-risk. High-risk assessment reviewed with
`ai-governance-analyst:oluwe` and legal counsel 2027-02-18; outbound
sales emails to private counter-parties are not public-information
publication, no high-risk domain match.

| Obligation                       | Applies? | Design affordance                                          | Substrate reference                                           |
|----------------------------------|----------|------------------------------------------------------------|---------------------------------------------------------------|
| Disclosure of AI interaction (Art. 50(1)) | Partial | AE is the recipient's counter-party; user-side disclosure is handled by AE's existing counter-party communication norms. Not an AI-user interaction in the Art. 50(1) sense. | Policy §S-1; feature-card v1.1 §8; governance-review memo 2027-02-18 |
| Disclosure of synthetic content (Art. 50(2)) | N/A | — Text only; no synthetic audio / image / video; deployer context (not provider). | Feature-card v1.1 §3 |
| Deployer disclosure of AI-generated text on matters of public interest (Art. 50(4)) | N/A | — Outbound emails are to private counter-parties, not public-information publication; AE holds editorial responsibility per policy §S-1. | Policy v2027.02.1; feature-card v1.1 §8; 2027-02-18 memo |
| Emotion / biometric transparency | N/A | — No emotion recognition; no biometrics. | — |

## ISO/IEC 42001:2023 Annex A

| Control | Objective / evidence substrate                                   | Last validated     |
|---------|------------------------------------------------------------------|--------------------|
| A.5 — AI policies                 | Safety policy v2027.02.1 at `docs/policies/safety-v2027.02.1.md`     | 2027-02-14 review  |
| A.6 — Internal organisation       | Delegation contracts (7/7 signed) at `docs/features/sales-email-drafter/delegations/README.md` | 2027-02-14 |
| A.7 — Resources                   | Charter v0.2 §5; one-pager v1.1 §4                                   | 2027-02-14 sign-off|
| A.8 — AI system impact assessment | Charter v0.2 §4; NIST AI-RMF Map citation table above                 | 2027-02-14         |
| A.9 — AI system life cycle        | Flag layer (mod-111); canary regime; eval-gated CI (mod-106 ch03)     | Running (last canary 2027-03-08) |
| A.10 — Data                       | One-pager v1.1 §5; PII scrubbing per mod-107 ch03                     | 2027-02-14 review  |

## Signatures
- Applied-AI engineer — Ari Kim — 2027-03-18 (signs mapping)
- Governance analyst — Olu Owe — 2027-03-18 (reviews and signs mapping)
```

```markdown
# G5 — governance-mapping — inlay-completion — v0.1

**Feature:** inlay-completion (card v1.0)
**Mapping version:** v0.1
**Signed:** 2026-08-20   **Next review:** 2027-08-20

## NIST AI RMF 1.0 + GAI Profile (AI 600-1)

| Function | Subcategory          | Substrate                                                 |
|----------|----------------------|-----------------------------------------------------------|
| Map      | Purpose and users    | See mod-101 ch04 one-pager for the full description.      |
| Measure  | Evaluation           | Covered by the eval pipeline.                             |
| Measure  | Testing              | See mod-107 ch05 for safety eval details.                 |
| Manage   | Risk treatment       | Guardrails; see mod-107.                                  |
| Manage   | Response             | Standard incident runbook.                                |

## EU AI Act

| Obligation                       | Applies?  |
|----------------------------------|-----------|
| Disclosure of AI interaction (Art. 50(1)) | Yes — inlay has a "Powered by AI" label on hover. |
| Disclosure of synthetic content (Art. 50(2)) | N/A |
| High-risk classification         | No        |

## ISO/IEC 42001 Annex A

All relevant Annex A controls (A.5, A.6, A.7, A.8, A.9, A.10) are
satisfied by the feature's substrate. Specific validation dates can be
retrieved from the respective substrate owners on request.

## Signatures
- Applied-AI engineer — Lin Chen — 2026-08-20
```

**Checkpoint:** `candidates.md` contains the five sketches above, each labelled `G1`..`G5`.

## Step 3b — Pick the clean ones first

Before auditing for failures, identify the files that *do not* violate any failure mode and whose required fields are all present. (Remember that a signed "N/A" row with a rationale and a pointer is clean, not a gap.) Jot your guess in `audit.md` as a one-line answer ("Clean: Gn, Gn.") before you write any per-file entries.

## Step 4 — Write the audit

Open `audit.md`. For each of the five files, write an entry in this shape:

```markdown
### G1 — governance-mapping (support-refund-composer)

**Failure modes:** none.

**Required fields:** feature + card version pins ✓; framework versions
specific (NIST AI RMF 1.0 + GAI Profile AI 600-1 July 2024, Regulation
(EU) 2024/1689, ISO/IEC 42001:2023) ✓; one row per obligation / function /
control that touches the feature ✓; every "N/A" carries a rationale and a
substrate pointer (or explicit "—") ✓; substrate references resolve
(file paths, Grafana URLs, CI run IDs, delegation contract paths) ✓;
"last validated" markers on the ISO 42001 table ✓; signature block with
applied engineer + ai-governance-analyst, both mapping-signing (not
compliance-signing) ✓; next-review date 12 months out + framework-
revision trigger ✓.

**Diagnosis:** clean. Matches chapter 06's worked tables end-to-end. The
EU AI Act table explicitly addresses Art. 50(1), (2), and (4) separately
with substrate pointers; the high-risk question is explicitly deferred
to the ai-governance-analyst + legal counsel rather than declared by the
applied engineer. The signature block distinguishes "signs mapping" from
"signs compliance" per chapter 06's rule.
```

Three rules for your entries:

- **Name each failure mode by number** (1–8 from the rubric above). Reviewers scan for mode numbers before they scan for prose.
- **Walk the required-fields checklist in one line.** If your diagnosis is more than six or seven sentences, you are writing a redesign memo, not an audit.
- **The smallest fix is a sentence**, not a rewritten mapping. If your fix is longer than the file, you are rebuilding, not auditing.

For the clean files, say so explicitly — do not leave the entry blank. A clean "N/A, rationale, pointer" row is clean, not a gap.

Write entries for G1 through G5 before you compare with the reference.

## Step 5 — Check your audit against the reference

After your audit is written, compare against the reference. Do **not** read this before step 4 — the drill fails if you reverse-engineer the answers.

<details>
<summary>Reference audit</summary>

- **G1 — support-refund-composer.** Clean. Framework versions are pinned at the specific-version altitude (NIST AI RMF 1.0 + GAI Profile AI 600-1 July 2024; Regulation (EU) 2024/1689; ISO/IEC 42001:2023). Every row cites a feature-level substrate (charter §, dashboard URL, CI run ID, delegation contracts path, incident close-out files). Every "N/A" carries a one-clause rationale — Art. 50(2) is distinguished from Art. 50(4) deliberately, and the reasoning is on the row. Classification is "limited-risk" with high-risk assessment explicitly deferred to the `ai-governance-analyst` + legal counsel rather than self-declared. ISO 42001 table has a "last validated" marker per row. The signature block distinguishes "signs mapping" from "signs compliance" per chapter 06's rule: *"Sign the mapping; do not sign the compliance."* Next-review is 12 months out plus a framework-revision trigger.

- **G2 — doc-qa-bot.** Failure modes **3** (the NIST section reads as a paraphrased framework summary — "The NIST AI RMF provides a flexible, voluntary framework..." — not a citation of *this feature*'s evidence; the chapter's anti-pattern verbatim: *"Copying framework text verbatim into the mapping. The mapping is a citation of this feature's evidence to the framework, not a summary of the framework. If it reads like the framework itself, it is not doing its job"*), **2** (every substrate reference is a prose claim without a resolvable pointer — "implements all four functions through its charter, eval substrate, telemetry, and incident-response programme" names categories but no paths, URLs, or CI run IDs), **1** (the EU AI Act section reads "Applies: yes" and the ISO 42001 section reads "All Annex A controls are met" — both are claims-with-no-citation, which is a worse form of "N/A without rationale" because they are not even N/A; they are blanket assertions without evidence rows; by extension these are N/A-like assertions that lack the required rationale-and-pointer), **4** (the signature block reads *"confirms doc-qa-bot complies with NIST AI RMF, EU AI Act, and ISO/IEC 42001"* — the applied engineer has signed a compliance claim, not a mapping; the chapter's rule verbatim: *"Sign the mapping; do not sign the compliance"*), **6** (signed 2025-06-14 with no next-review date; by the review date — "one week before an ISO 42001 surveillance visit" — this mapping is more than a year old and references NIST AI RMF without specifying the version, so the chapter's "superseded framework version" risk also applies; even if the referenced version is still current, the lack of a version pin is itself the failure), **7** (no `ai-governance-analyst` sign-off; only the applied engineer has signed). Required fields: feature + version pins ⚠ (partial, card v2.1 mentioned but mapping version missing), framework versions ✗ (unpinned), rows per obligation ✗, "N/A" with rationale ✗ (no N/A rows at all, just blanket assertions), substrate references ✗, last-validated markers ✗, signature block ✗ (signs compliance, not mapping; no peer signature), next-review ✗. **Fix:** reject. This is a one-paragraph compliance statement in mapping clothing, not a mapping. The applied engineer needs to re-author per chapter 06's worked tables: specific framework versions, row-per-obligation with resolving substrate references, specific "N/A" rationales, "last validated" markers on the ISO 42001 table, and a signature block that signs the *mapping* (not the compliance) with both the applied engineer and the `ai-governance-analyst`. The compliance claim itself belongs to the compliance function, not the applied engineer.

- **G3 — recruiter-screening-assistant.** Failure modes **5** (the feature is classified "limited-risk" by the applied engineer alone — but ranking inbound job applications falls under EU AI Act Annex III's employment-and-worker-management category, which is a named high-risk domain under Article 6(2). The classification is a legal determination the applied engineer is not authorised to make alone; chapter 06's rule verbatim: *"If the applied engineer's feature might be high-risk, that determination is not one to make alone — it goes to legal counsel via the ai-governance-analyst peer role."* And the anti-pattern verbatim: *"High-risk classification made without legal counsel. The EU AI Act's high-risk categorisation is a legal determination. The applied engineer flags the possibility; the compliance function decides."* The "advisory, not decisional" argument is substantive but has been contested in EU AI Act guidance for employment-adjacent features; the decision belongs to legal counsel, not the applied engineer), **7** (no `ai-governance-analyst` sign-off; only the applied engineer has signed), **2** (NIST AI RMF table has no `Resolves` column at all — rows cite "Charter; ... ; ranking criteria list" without file paths or dashboard URLs; the ISO 42001 table is entirely absent). Required fields: feature + version pins ✓; framework versions ⚠ (NIST version pinned; EU AI Act version pinned but classification is contested; ISO 42001 table missing entirely); rows ⚠; "N/A" with rationale ✓ (where rows exist); substrate references ✗; signature block ✗ (missing peer). **Fix:** flag the possible high-risk classification to `ai-governance-analyst` + legal counsel and *pause the mapping* until they return a classification. The applied engineer's deliverable here is the mapping of the *flag*, not of the resolution — a line that reads "High-risk classification pending legal counsel review per 2026-10-20 referral; mapping completes after classification confirms" is the chapter's correct posture. Add the missing ISO 42001 table, add resolving substrate pointers to each NIST row, and get the peer signature once the classification is resolved. Do not ship the mapping with a self-declared low-risk classification on an employment-adjacent feature.

- **G4 — sales-email-drafter v0.2.** Clean. A proper v0.2 refresh with a change-log block at the top explaining what moved since v0.1 (added Art. 50(4) row, added GAI Profile confabulation row, refreshed A.10 last-validated date). Every framework is version-pinned. Every obligation is a separate row (Art. 50(1) / 50(2) / 50(4) distinguished). "N/A" rows carry rationale and substrate pointers (or explicit "—"). The partial-applicability on Art. 50(1) is honest — the AE is the recipient's counter-party, which is a real EU AI Act interpretive nuance, and the row cites a specific governance-review memo rather than asserting it. High-risk classification is explicitly reviewed with `ai-governance-analyst` + legal counsel, not self-declared. Signature block distinguishes mapping-signing from compliance-signing. Next-review is on schedule.

- **G5 — inlay-completion.** Failure modes **2** (every substrate reference is a bare module citation — "See mod-101 ch04 one-pager," "See mod-107 ch05 for safety eval details," "Covered by the eval pipeline" — no file paths, no CI run IDs, no dashboard URLs; the chapter's anti-pattern verbatim: *"Substrate references that don't resolve. The mapping says 'see mod-107 ch05,' but the safety-policy file has been renamed and the link is dead. Mapping validation catches this before the auditor does"* — bare module citations do not resolve either, because they do not point at the feature's instance of the substrate), **1** (the EU AI Act Art. 50(2) row reads "N/A" with no rationale clause; chapter 06's rule verbatim: *"'N/A' fails audit. 'N/A — this feature does not generate synthetic audio, video, or images; text disclosure is handled by the 'Drafted by AI' label per feature-card §8' passes audit"*), **3** (the ISO 42001 section reads "All relevant Annex A controls (A.5, A.6, A.7, A.8, A.9, A.10) are satisfied by the feature's substrate. Specific validation dates can be retrieved from the respective substrate owners on request." — this is a blanket claim-without-citation, functionally identical to G2's "All Annex A controls are met," and inverts the chapter's "navigable index to evidence" principle: the auditor should not have to request validation dates from substrate owners — the mapping is where they already live), **7** (no `ai-governance-analyst` sign-off; only the applied engineer has signed). The EU AI Act Art. 50(2) is substantively correct as N/A for inlay code completion — no synthetic audio / image / video and code output is deployer-reviewed — but the row needs the rationale. Required fields: feature + version pins ✓; framework versions pinned ✓; rows per obligation ⚠ (thin on NIST — only 5 rows, no clear coverage of Map "Foreseeable impacts" or Measure "Monitoring"); substrate references ✗; "N/A" with rationale ✗ (Art. 50(2)); last-validated markers ✗ (not present on the ISO 42001 row at all because there are no rows); signature block ✗ (missing peer). **Fix:** replace every bare module citation with a resolving pointer — the feature's one-pager at `docs/features/inlay-completion/architecture-v1.0.md`, the feature's eval CI run at a specific ID, the feature's safety-policy file at a specific path. Expand the ISO 42001 section into the per-control table with last-validated markers. Add the rationale to the Art. 50(2) N/A row. Get the `ai-governance-analyst` sign-off.

Clean set: **G1, G4**. (Two of five. G2 is a compliance-claim-in-mapping-clothing. G3 is a classification question the applied engineer is not authorised to resolve alone. G5 is a forest of bare module citations and missing rationales — closer to a clean mapping than G2 or G3 but still failing on resolution and signature.)

</details>

If your audit misses any item on the reference, the gap is the reflex to work on. The common ones:

- **Reading G2's "confirms doc-qa-bot complies with..." as a reasonable sign-off from a senior engineer.** It is the chapter's named "applied engineer signs compliance" anti-pattern. The applied engineer signs the *mapping* (a citation table); the compliance function signs the *compliance claim* (an org-level assertion, backed by legal). Overstating the applied engineer's scope here is a governance failure of its own.
- **Letting G3's "limited-risk" classification stand on the applied engineer's own argument.** The "advisory, not decisional" reasoning is substantive but has been contested in EU AI Act guidance for employment-adjacent systems. The chapter's rule is unambiguous: this classification is a legal determination, routed to legal counsel via `ai-governance-analyst`. The applied engineer flags; the compliance function decides.
- **Accepting G5's "See mod-107 ch05" as a resolving substrate reference.** It isn't — the mod-107 chapter is a source of the *pattern*, not the *feature's instance* of the substrate. The resolving pointer is to *this feature's* safety policy file (at a specific path), not to the module that defines what a safety policy looks like.
- **Mistaking G5's "All Annex A controls are satisfied" for completeness.** It is a blanket claim-without-evidence, identical in structure to G2's. The mapping is a *navigable index to the evidence* — if the auditor has to retrieve validation dates from substrate owners on request, the mapping has failed.
- **Missing the peer-role sign-off in G2, G3, and G5.** The applied engineer's signature alone is a draft. The `ai-governance-analyst` reviews and signs every mapping — their absence is one of the chapter's named anti-patterns and is the single most common governance-mapping defect in practice.

**Checkpoint:** `audit.md` has five entries covering G1–G5. Each entry either names at least one failure mode with its rubric number and offers the smallest fix, or says "clean" and walks the required-fields checklist that clears it.

## Step 6 — Write the summary

Open `summary.md` and produce a two-part artefact.

**Part 1 — the file × failure-mode matrix.** One row per file, columns for the eight failure modes (1–8). Mark cells with `x` (violates) or blank (clean). A clean row has no `x`s.

```markdown
| File | 1 N/A-no-rationale | 2 dead-substrate-ref | 3 framework-copied | 4 signs-compliance | 5 high-risk-alone | 6 stale/superseded | 7 missing-peer-sign | 8 disconnected |
|------|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| G1   |   |   |   |   |   |   |   |   |
| G2   | x | x | x | x |   | x | x |   |
| G3   |   | x |   |   | x |   | x |   |
| G4   |   |   |   |   |   |   |   |   |
| G5   | x | x | x |   |   |   | x |   |
```

(Your matrix should match the reference unless you spotted something extra — it is fine to be stricter; the drill is about not being more permissive.)

**Part 2 — the honest paragraph.** One short paragraph (three to five sentences) answering: *which of the eight failure modes were you most tempted to let slide, and what argument did you have to overrule?* Example shape, in your own words:

> "G3's 'limited-risk because the feature is advisory' was the one I almost waved through — the applied engineer's reasoning is substantive and the ranking is text-numeric, not hiring-decisional. What I had to remind myself is that chapter 06 is categorical: EU AI Act high-risk classification is a *legal determination* for an employment-adjacent system, not an applied-engineer determination. The correct posture is the engineer flags, the compliance function decides; shipping a mapping that self-declares the outcome is itself the failure mode. The related temptation was G2's 'applied engineer confirms compliance' — it reads as confident ownership, but it is the chapter's named scope violation."

That paragraph is the reflex the drill cements. The failure mode you are tempted to forgive is the one that reappears at the next external audit as a missing-evidence flag.

## Checkpoint (lab-level)

You are done when all of the following hold:

1. `audit.md` has five entries covering G1–G5. Each entry either names at least one failure mode with its rubric number and offers the smallest fix, or says "clean" and walks the required-fields checklist that clears it.
2. The clean file(s) you picked are a subset of the reference set (G1, G4).
3. `summary.md` has the file × failure-mode matrix and the honest paragraph.
4. You did not read the reference section before writing your audit.

If all four hold, you have the reflex chapter 06 asks for: *reading a governance mapping the way the external auditor will — not as "here is what the applied engineer meant," but as "here is the framework version, here is the obligation, here is the row, here is the pointer, and here is the moment where the pointer either resolves to evidence or does not."*

## Common failure modes to watch in your own run

- **Reading "compliant" as a scope-of-authority-appropriate verb for an applied engineer.** It is not. The applied engineer signs mappings; the compliance function signs compliance claims. "Confirms the feature complies with NIST AI RMF" on an applied-engineer signature line is the chapter's named anti-pattern.
- **Self-classifying EU AI Act risk on anything employment-adjacent, education-adjacent, or in another Annex III domain.** The classification is a legal determination; the applied engineer's job is to flag the possibility and route to legal counsel via `ai-governance-analyst`.
- **Accepting bare module citations ("see mod-107 ch05") as resolving substrate references.** The module describes the pattern; the mapping needs the pointer to *this feature's* instance of the pattern (specific file path, specific CI run, specific dashboard URL, specific policy version).
- **Reading "All Annex A controls are met" as completeness.** It is a claim-without-evidence. The chapter's test is whether the auditor can traverse the mapping to the evidence *without re-interviewing the applied engineer*. A blanket assertion fails that test; a per-control row with a resolving pointer and a last-validated date passes it.
- **Missing the `ai-governance-analyst` peer-role signature.** This is the single most common defect in the field. The applied engineer's signature alone is a draft; the governance-analyst sign-off is what makes the mapping a reviewable artefact.
- **Treating "N/A" without a rationale as acceptable shorthand.** It never is. Every "N/A" carries a one-clause reason and (where applicable) a pointer to the substrate that confirms the non-applicability.
