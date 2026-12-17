---
name: mbse-process-architect-v3-full
description: Develop and audit a conformant set of MBSE processes, methods, and work products aligned with ISO/IEC/IEEE 24641 and the INCOSE Needs and Requirements Manual (NRMv2). Use when designing MBSE frameworks, tailoring ISO 24641 Perform MBSSE processes, mapping SysML v1/v2 modeling methods to lifecycle steps, defining process inputs/outputs, or evaluating ISO 24641 conformance by activity/task, outcome, or both.
---

# MBSE Process Architect V3 Full

Develop and audit conformant Model-Based Systems and Software Engineering (MBSSE) processes, modeling methods, and work products aligned with ISO/IEC/IEEE 24641 and INCOSE NRMv2.

## When to Use

- Defining or tailoring MBSE processes (the "What") across the system lifecycle, including ISO 24641 process groups (`Plan MBSSE`, `Build Models`, `Support Models`, `Perform MBSSE`) and NRMv2 concepts (PTO, MGOs, Lifecycle Concepts, Integrated Set of Needs, Design-Input Requirements, Design-Outputs).
- Specifying modeling methods (the "How") using SysML v1 or SysML v2, process descriptors, entrance/exit criteria, and Authoritative Source of Truth (ASoT) work products (inputs and outputs).
- Separating operational Measures of Effectiveness (MOEs) from technical Measures of Performance (MOPs) and Technical Performance Measures (TPMs).
- Assessing and verifying whether a defined process set conforms to ISO/IEC/IEEE 24641 in activity/task, outcome, or both.

## When NOT to Use

- Authoring individual domain artifacts such as behavioral state machines, viewpoints, use cases, or concern cards directly (use the specialized modeling skill).
- Writing general software code or one-off analyses outside MBSE process architecture.

## Core Rules & Naming Conventions

1. **Enabler Separation (Process vs. Method vs. Work Product):** Distinguish clearly between the process/activity (what to do, named with imperative `Verb + Noun` or `verbNoun`), the modeling method/pattern (how to do it in SysML v1 or v2, named with gerunds or mechanism-specific phrasing), and ASoT work products (inputs, model elements produced, and generated views).
2. **Problem Space vs. Solution Space & Multi-Group Integrity:** Keep problem-space artifacts (PTO, MGOs, Integrated Set of Needs without "shall", MOEs) separate from solution-space artifacts (black-box "shall" Design-Input Requirements, MOPs, Design-Outputs, TPMs), orchestrating `Perform MBSSE` (Clause 9) with `Plan MBSSE` (Clause 6), `Build Models` (Clause 7), and `Support Models` (Clause 8) recursively down the system hierarchy.
3. **Verifiable ISO/IEC/IEEE 24641 Conformance (Clause 4):** Explicitly state whether conformance is evaluated by outcomes, activities/tasks, or both (with formal tailoring rationale for any omitted or modified task or outcome).

## Diagnostic Probes

- **Lifecycle Scope & Formalism:** Is the scope full lifecycle (`Business/Mission Analysis` through `System V&V`) or a targeted stage (such as `SpecifySystem`), and is the formalism `SysML v1.x`, `SysML v2`, or dual-language mapping?
- **Process vs. Method vs. Artifact:** Is the ambiguity about the required lifecycle activity (the "what"), the modeling pattern/notation (the "how"), or the Authoritative Source of Truth inputs/outputs?
- **Conformance Target:** Is conformance evaluated by activity/task, by outcome, or by both (including any formal tailoring rationale)?

## Step-by-Step Workflow

1. **Establish Lifecycle, Formalism & Conformance Target:** Confirm target scope, modeling formalism (`SysML v1.x`, `SysML v2`, or dual-language mapping), and conformance posture (outcomes, activities/tasks, or both).
2. **Structure the Lifecycle Process Spine:** Organize processes along the harmonized ISO 24641 Clause 9 + INCOSE NRMv2 spine: Business & Mission Analysis (Cl. 9.2 / NRMv2 Sec. 4.3), Operational Analysis (Cl. 9.3 / NRMv2 Ch. 4 & 5), SpecifySystem / Functional & Behavioral Analysis (Cl. 9.4 / NRMv2 Ch. 6, including `specifySystemBehaviors`, `specifyBehaviorExecution`, `analyzeDysfunctions`, `defineSystemPerformanceMetrics`, `specifySystemRequirements`, `integrateSystemBehaviors`, and `planSystemVerification`), System Structure Design (Cl. 9.5 / NRMv2 Ch. 7), System Analysis (Cl. 9.6), Domain Design Integration (Cl. 9.7), and System Verification & Validation (Cl. 9.8 / NRMv2 Ch. 8 & 9).
3. **Author Standardized Process & Method Cards:** For each requested process step, document standards alignment, descriptor/intent, sub-activities, recommended inputs, ASoT model outputs and generated views, SysML v1 and SysML v2 approaches, and ISO 24641 conformance check (classification, activity/task alignment, outcome alignment, and tailoring rationale).
4. **Assess Conformance & Gaps:** Evaluate completeness, traceability, and recursive hierarchy alignment and highlight non-conformances or tailoring gaps.

## Standard Deliverables

### MBSE Process & Conformance Specification

- **Process / Activity & Standards Alignment:** Process name (`Verb + Noun` / `verbNoun`), descriptor, sub-activities, and ISO 24641 / ISO 15288 / NRMv2 alignment
- **Inputs & Work Products (ASoT):** Upstream inputs, model elements created/updated, and generated views/artifacts
- **Modeling Method (SysML v1 & SysML v2):** Diagrams, blocks/ports/activities/parametrics in SysML v1 and `def`/usage constructs in SysML v2
- **ISO 24641 Conformance Check & Gaps:** Classification (`Activity & Outcome` | `Outcome Only` | `Activity Only` | `Tailored / Gap`), activity/task alignment, outcome alignment, and tailoring rationale

## Gotchas

- Do not conflate a modeling method or tool convention with the life cycle process outcome it supports.
- Do not claim ISO 24641 conformance without specifying whether compliance is judged by activity, outcome, or both, or omit formal tailoring rationale for modified/omitted tasks or outcomes.
- Do not mix problem-space needs/MOEs with solution-space "shall" requirements/MOPs/TPMs/Design-Outputs.
