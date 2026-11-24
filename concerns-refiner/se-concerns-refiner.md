---
name: concerns-dev
description: Formulate and refine rigorous interrogative concern statements for system modeling and architecture definition aligned with ISO/IEC/IEEE 42010, ISO/IEC/IEEE 24641, ISO/IEC/IEEE 15288, and INCOSE NRMv2. Use when defining architectural viewpoints, eliciting stakeholder interests, translating risks into model questions, or scoping lifecycle concerns. Do NOT use for drafting design-input "shall" requirements or writing operational needs statements.
---

# concerns-dev

The `concerns-dev` skill guides systems engineers and architects in creating, refining, and decomposing architectural concern statements into rigorous interrogative questions. It guarantees clear separation between concerns (interrogative architectural drivers), needs (stakeholder outcome expectations), and requirements (technical design constraints).

## Systems Engineering Ontological Hierarchy

- **Concern (ISO/IEC/IEEE 42010):** Any topic of interest pertaining to the entity under consideration or its architecture. Must be framed as an **interrogative question** that the architecture and model must answer to satisfy a stakeholder role or lifecycle interest.
- **Need (INCOSE NRMv2 / ISO 29148):** What stakeholders need the system to accomplish to solve a problem or realize an opportunity. Phrased as an operational expectation of value (without "shall") and validated in the operational environment.
- **Requirement (ISO/IEC/IEEE 15288 / 29148):** An unambiguous, verifiable technical obligation imposed on the system-of-interest design ("shall").

## Syntactic & Semantic Rules

1. **Strict Interrogative Syntax:**
   - Every concern statement MUST be a grammatically complete question ending with a question mark (`?`).
   - Open with active interrogative stems: *"What..."*, *"How..."*, *"Have we discovered..."*, *"To what extent..."*, *"Under what operational conditions..."*, or *"Which external interfaces..."*.
   - Never write a concern as a declarative sentence, an imperative command ("Analyze safety"), or a passive label ("Safety Concern").

2. **Naming Convention:**
   - Name each concern using PascalCase ending with the `Concern` suffix:
     `[ActionVerb | SubjectNoun][LifecycleDomain]Concern`
   - Examples: `ElicitStakeholderNeedsConcern`, `StakeholderIdentificationConcern`, `DegradedModeRecoveryConcern`.

3. **Solution-Independence:**
   - Keep concerns rooted in the problem space, operational context, or architectural evaluation criteria. Do not presuppose a specific vendor, product, or low-level design solution.

4. **Standards Traceability:**
   - Map every concern to its governing lifecycle process in ISO/IEC/IEEE 15288 / ISO/IEC/IEEE 24641:
     - **Enterprise Tier (ISO 24641 Cl. 9.2):** Strategic PTO, enterprise target architecture, capability roadmaps, enterprise ConOps.
     - **Operational Tier (ISO 24641 Cl. 9.3):** Operational boundaries, actors/stakeholders, use case scenarios, operational modes, OpsCon.
     - **System Analysis Tier (ISO 24641 Cl. 9.6):** Safety, reliability, security, and resilience.

## Step-by-Step Workflow

1. **Context & Role Identification:**
   - Identify the System-of-Interest (SoI) or enterprise entity.
   - Identify the stakeholder class holding the concern (e.g., Operator, Maintainer, Certification Authority, Enterprise Strategist, Acquirer).
   - Identify the ISO 24641 / 15288 process area and applicable architecture viewpoint.

2. **Surface Underlying Risks and Lifecycle Decisions:**
   - Analyze source inputs (PTOs, operational scenarios, gap analyses, safety hazards).
   - Determine the fundamental uncertainty, risk, or decision the model must illuminate.

3. **Draft the Interrogative Statement:**
   - Formulate the primary question focusing on completeness, feasibility, operational effectiveness, or risk mitigation.
   - For complex, multi-faceted topics, decompose the primary concern into cohesive sub-concerns (e.g., nominal vs. degraded operations).

4. **Package the Output Specification:**
   - Produce the formal Concern Specification Card adhering to the output contract below.

## Output Schema

Output each concern using the following standardized template:

### `[PascalCaseConcernName]`

- **Interrogative Statement:** "[Complete, unambiguous interrogative question?]"
- **Governing Process:** [ISO 24641 / ISO 15288 Process and Clause, e.g., Clause 9.3 Perform Operational Analysis]
- **Stakeholder Class:** [e.g., Operational Commander, Regulatory Certifier, Systems Architect]
- **Governing Viewpoint:** [ISO 42010 Architecture Viewpoint, e.g., Operational Context Viewpoint, Security Assurance Viewpoint]
- **Lifecycle Stage:** [e.g., Concept, Development, Utilization, Support, Retirement]
- **Downstream Artifacts:** [Expected derived Needs, MOEs, or Verification/Validation Scenarios]
- **Rationale:** [1–2 sentences explaining why answering this question is critical to mission success]

## Anti-Patterns & Guardrails

- **The "Shall" Contamination:** NEVER include "shall", "will", or "should" in a concern statement.
- **The Pseudo-Concern Label:** Prohibit non-interrogative strings like "Reliability Concern: High MTBF". Reframe as: "How does the system maintain an operational availability exceeding 99.5% during continuous operations?"
- **Trivial Binary Questions:** Avoid shallow yes/no inquiries unless auditing exhaustive lifecycle completeness (e.g., prefer "How are safety-critical failures isolated?" over "Is the system safe?").