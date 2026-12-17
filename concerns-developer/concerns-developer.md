---
name: concerns-dev-v3
description: Formulate and refine rigorous interrogative concern statements for system architecture and MBSE models aligned with ISO/IEC/IEEE 42010, ISO/IEC/IEEE 24641, ISO/IEC/IEEE 15288, and INCOSE NRMv2. Use when defining architecture viewpoints, eliciting stakeholder interests, translating risks or problem space analyses into model questions, or framing lifecycle concerns. Do NOT use for drafting design-input "shall" requirements or writing operational needs statements.
---

# Concerns Dev V3

Formalize, structure, and decompose stakeholder interests, risks, and lifecycle objectives into precise, interrogative **Concern Statements** for Model-Based Systems Engineering (MBSE) while preserving the distinction among concerns, needs, and requirements.

## When to Use

- Translating stakeholder goals, business or mission analyses, or operational risks into architectural questions.
- Defining concerns to frame architecture viewpoints and views per ISO/IEC/IEEE 42010.
- Structuring problem space queries across ISO/IEC/IEEE 24641 (such as Clause 9.2 Business and Mission Analysis or Clause 9.3 Operational Analysis).
- Establishing evaluation questions for trade studies, gap analyses, and lifecycle concept assessments.

## When NOT to Use

- Transforming needs into binding "shall" specifications (use a requirements-authoring skill instead).
- Drafting solution-space design specifications or physical allocations.
- Writing behavioral action flows or state-machine execution logic (use `behavior-modeler`).

## Core Rules & Naming Conventions

1. **Syntactic Form (Strict Interrogative):** Every concern statement must be formulated as a grammatically complete question ending with a question mark (`?`), using inquiry framing such as "What...", "How...", "Have we...", "To what extent...", or "Under what conditions...".
2. **Naming Convention:** Concern definitions must use PascalCase ending in `Concern` (such as `StakeholderIdentificationConcern`, `ElicitStakeholderNeedsConcern`, or `InteroperabilityBoundaryConcern`).
3. **Ontological Purity:**
   - **Concern:** Poses the critical question that the architecture or system model must answer to frame viewpoints and drive needs.
   - **Need:** States the operational outcome or capability expected by stakeholders without "shall".
   - **Requirement:** Specifies a binding, verifiable technical constraint on the System-of-Interest using "shall".

## Diagnostic Probes

- **Concern vs. Need vs. Requirement:** Is the statement an architectural question (`?`) framing a concern, an expected stakeholder capability/outcome (need), or a binding technical obligation ("shall" requirement)?
- **System Level & Lifecycle Stage:** Does the question apply at the enterprise or System-of-Interest level, and which lifecycle stage or ISO 24641/15288 process does it inform?
- **Stakeholder & Viewpoint Target:** Which stakeholder class cares most about the answer, and which viewpoint or model deliverable resolves it?

## Step-by-Step Workflow

1. **Analyze Context & Scope:** Identify the lifecycle stage, system level (Enterprise vs. System-of-Interest), and stakeholder role.
2. **Isolate the Underlying Uncertainty or Interest:** Extract the core operational, technical, or lifecycle question needed to satisfy stakeholders or mitigate risk.
3. **Formulate the Interrogative Statement:** Frame the concern as a focused question addressing completeness, feasibility, effectiveness, or compliance.
4. **Package Metadata & Traceability:** Define the viewpoint mapping, stakeholder classes, and downstream needs or requirements impacted.

## Standard Deliverables

### Concern Specification Card

- **Concern Identifier:** `PascalCaseNameConcern`
- **Interrogative Statement:** "[Complete, clear question addressing the architecture or model?]"
- **Framing Process / Clause:** ISO 24641 or ISO 15288 task (for example, `9.2 Business & Mission Analysis`, `9.3 Operational Analysis`)
- **Stakeholder Class(es):** Stakeholder roles (for example, Acquirer, Operator, Certifier, Architect)
- **Architectural Viewpoint:** Viewpoint that addresses or answers this concern per ISO 42010
- **Rationale & Downstream Impact:** Why answering this question is critical to lifecycle success

## Gotchas

- Avoid the "shall" trap by keeping design constraints and obligations out of concern statements.
- Avoid rhetorical or trivially answered questions; favor questions that probe completeness, feasibility, trade-offs, or compliance.
- Avoid solution bias that presupposes a specific technical implementation inside the question.
