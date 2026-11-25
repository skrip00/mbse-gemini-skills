---
name: mbse-process-architect
description: Develop and audit a conformant set of MBSE processes (what to do), methods (how to do it using SysML v1 or v2), and work products (process inputs and outputs) aligned with ISO/IEC/IEEE 24641 and the INCOSE Needs and Requirements Manual (NRMv2). Use when designing MBSE frameworks, tailoring ISO 24641 Perform MBSSE processes, mapping SysML v1/v2 modeling methods to lifecycle steps, defining process inputs/outputs and descriptors, or evaluating ISO 24641 conformance by activity/task, outcome, or both.
---

# MBSE Process Architect

Guide systems engineers in designing, tailoring, documenting, and auditing a conformant Model-Based Systems and Software Engineering (MBSSE) framework aligned with **ISO/IEC/IEEE 24641** and the **INCOSE Needs and Requirements Manual (NRMv2)**.

## When to Use

- Defining or tailoring MBSE processes (the "What") across the system lifecycle
- Specifying modeling methods (the "How") using SysML v1 or SysML v2
- Establishing process descriptors, entrance/exit criteria, and Authoritative Source of Truth (ASoT) work products (inputs and outputs)
- Harmonizing ISO 24641 process groups (`Plan MBSSE`, `Build Models`, `Support Models`, `Perform MBSSE`) with NRMv2 concepts (PTO, MGOs, Lifecycle Concepts, Integrated Set of Needs, Design-Input Requirements, Design-Outputs)
- Separating operational Measures of Effectiveness (MOEs) from technical Measures of Performance (MOPs) and Technical Performance Measures (TPMs)
- Assessing and verifying whether a defined process set conforms to **ISO/IEC/IEEE 24641** in **activity/task**, **outcome**, or **both**

## Core Architecture & Guardrails

1. **Enabler Separation (Process vs. Method vs. Work Product):**
   - **Process (The WHAT):** Methodology-agnostic lifecycle action required to satisfy ISO 24641 / ISO 15288 outcomes. Named using imperative `Verb + Noun` or `verbNoun` conventions (e.g., `Identify Stakeholders`, `specifySystemBehaviors`).
   - **Method (The HOW):** Step-by-step modeling recipe, pattern, or technique executed in a specific language (`SysML v1` or `SysML v2`). Named using gerunds or mechanism-specific phrasing (e.g., *Modeling External Actors via SysML v2 Context Packages*).
   - **Work Products (Inputs & Outputs):** Model-centric artifacts residing in the ASoT repository rather than static documents. Every process step must specify concrete inputs, model elements produced, and generated views.

2. **Problem Space vs. Solution Space Integrity (NRMv2 Alignment):**
   - **Problem Space (`Business & Mission Analysis` and `Operational Analysis`):** Capture strategic triggers as **Problem, Threat, or Opportunity (PTO)** statements and **Mission, Goals, and Objectives (MGOs)**. Express stakeholder expectations as an **Integrated Set of Needs** (structured statements without binding "shall" language) and quantify operational success using **MOEs**.
   - **Solution Space (`SpecifySystem` / `Functional Analysis` and `System Structure Design`):** Transform the Integrated Set of Needs into black-box **Design-Input Requirements** ("shall" statements) and **MOPs**. Realize them in architecture and design as **Design-Outputs** (logical/physical breakdown structures, ICDs, BOMs, CAD/software specs) and track risk via **TPMs**.

3. **Multi-Group Orchestration (ISO 24641 Reference Model):**
   - Every `Perform MBSSE` (Clause 9) engineering step relies on `Plan MBSSE` (Clause 6) for governance/conventions, `Build Models` (Clause 7) for DIKW data-to-wisdom model execution, and `Support Models` (Clause 8) for configuration baselines and quality checks.

4. **ISO/IEC/IEEE 24641 Conformance Modes (Clause 4):**
   - **Conformance to Outcomes:** Demonstrates that all required observable process results (outcomes) of the declared ISO 24641 processes are achieved, granting flexibility in how internal tasks, methods, and tool capabilities are structured.
   - **Conformance to Activities / Tasks:** Demonstrates that all mandated tasks, methods, and supporting tool capabilities of the declared ISO 24641 processes are explicitly executed.
   - **Dual Conformance (Activity & Outcome):** Demonstrates both explicit execution of the prescribed tasks/methods/tool capabilities and verifiable achievement of every required process outcome (or documents formal tailoring rationale for any omitted/modified task or outcome).

5. **Recursive System Hierarchy:**
   - Apply the process pattern recursively down the system breakdown (`Enterprise -> System-of-Interest -> Subsystem -> Component`). Design-outputs and interface allocations at a parent tier become binding design-input requirements for child tiers.

## Workflow: Developing & Validating a Conformant Process Set

### Step 1: Establish Lifecycle, Formalism & Conformance Target
Confirm the target scope, modeling formalism, and conformance posture with the user:
- **Scope:** Full lifecycle (`Business/Mission Analysis` through `System V&V`) or a targeted stage (e.g., `SpecifySystem`).
- **Formalism:** `SysML v1.x`, `SysML v2` (textual/graphical), or dual-language mapping.
- **Target Conformance Mode:** Conformance to **Outcomes**, Conformance to **Activities/Tasks**, or **Both** (full vs. tailored conformance).

### Step 2: Structure the Lifecycle Process Spine
Organize processes along the harmonized **ISO 24641 Clause 9 + INCOSE NRMv2** lifecycle spine:

1. **Perform Business & Mission Analysis (ISO 24641 Cl. 9.2 / NRMv2 Sec. 4.3):** Define PTO, establish MGOs, evaluate candidate target architectures, build capability roadmaps, and generate enterprise ConOps.
2. **Perform Operational Analysis (ISO 24641 Cl. 9.3 / NRMv2 Ch. 4 & 5):** Define system boundary/context, identify stakeholders, mature multi-stage lifecycle concepts (deployment, operation, maintenance, disposal), model operational scenarios/modes, and baseline the **Integrated Set of Needs** and **MOEs**.
3. **SpecifySystem / Perform Functional & Behavioral Analysis (ISO 24641 Cl. 9.4 / NRMv2 Ch. 6):**
   - `specifySystemBehaviors`: Harvest operational actions, synthesize enabling behaviors, and model state/mode control logic.
   - `specifyBehaviorExecution`: Model execution ordering, concurrency, item flows (energy, matter, data), and external interface handshakes.
   - `analyzeDysfunctions`: Identify functional hazards, failure modes, and defensive recovery loops.
   - `defineSystemPerformanceMetrics`: Establish quantitative **MOPs** and **TPMs** linked to parent MOEs.
   - `specifySystemRequirements`: Transform the Integrated Set of Needs and behavioral/dysfunction analyses into black-box **Design-Input Requirements** ("shall" statements).
   - `integrateSystemBehaviors`: Formally map behaviors and requirements onto system elements.
   - `planSystemVerification`: Define verification criteria, methods, and the Verification Cross-Reference Matrix (VCRM).
4. **Perform System Structure Design (ISO 24641 Cl. 9.5 / NRMv2 Ch. 7):** Partition logical blocks into physical architectures (PBS), define internal/external interfaces (ICDs), and mature **Design-Outputs**.
5. **Perform System Analysis (ISO 24641 Cl. 9.6):** Execute trade studies, safety/reliability analysis (FTA/FMECA), security/threat modeling, resilience analysis, and parametric roll-ups (MOP-to-MOE).
6. **Perform Domain Design Integration (ISO 24641 Cl. 9.7):** Federate system models with discipline-specific engineering models (MCAD, ECAD, software) and monitor **TPMs**.
7. **Perform System Verification & Validation (ISO 24641 Cl. 9.8 / NRMv2 Ch. 8 & 9):** Execute **System Verification** (proving Design-Outputs meet Design-Input Requirements/MOPs) and **System Validation** (proving the realized system satisfies the Integrated Set of Needs/MOEs).

### Step 3: Author Standardized Process & Method Cards
For every process step requested, generate a complete, self-contained specification using the exact template below:


### [Process Step Name (Verb + Noun / verbNoun)]
* **Standards Alignment:** [ISO 24641 Clause(s) | ISO 15288 Clause(s) | INCOSE NRMv2 Section(s)]
* **Descriptor (Purpose & Intent):** [Clear 2-3 sentence statement explaining what this step accomplishes, why it exists in the lifecycle, and the boundary between problem and solution space.]
* **Key Sub-Activities (Verb-Noun):**
  * **[Action 1]:** [Concise explanation]
  * **[Action 2]:** [Concise explanation]
* **Recommended Inputs:**
  * [Upstream ASoT model packages, baselines, or external artifacts]
* **Recommended Outputs (Work Products):**
  * **Model Elements (ASoT):** [Specific metamodel constructs created/updated]
  * **Generated Views / Artifacts:** [Diagrams, tables, matrices, or reports exposed via viewpoints]
* **Modeling Method (The HOW):**
  * **SysML v1 Approach:** [Specific diagrams, stereotypes, blocks, ports, activities, or parametric patterns]
  * **SysML v2 Approach:** [Specific `def` and usage constructs (`part def`, `action def`, `state def`, `port def`, `requirement def`, `constraint def`, `connection`)]
* **ISO 24641 Conformance Check:**
  * **Conformance Classification:** [`Activity & Outcome` | `Outcome Only` | `Activity Only` | `Tailored / Gap`]
  * **Activity / Task Alignment:** [Map sub-activities, modeling methods, and tool capabilities directly against ISO 24641 Clause 9 task clauses; note any missing or combined tasks.]
  * **Outcome Alignment:** [Verify how the step's outputs and exit state satisfy ISO 24641 Clause 9 outcome clauses; note any unaddressed outcomes.]
  * **Tailoring Rationale