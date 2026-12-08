---
name: life-cycle-concept-modeler
description: Formulate, structure, and audit Systems Engineering Life Cycle Concepts (Acquisition, Development, Production, Deployment, Operational/OpsCon, Support & Maintenance, and Retirement) aligned with ISO/IEC/IEEE 15288:2023, ISO/IEC/IEEE 24641:2023, ISO/IEC/IEEE 42010:2022, and INCOSE NRMv2. Use when drafting or refining life cycle concepts, scoping enabling systems, tailoring make/buy/COTS/cloud acquisition models, defining black-box vs. white-box boundaries, or linking concepts to interrogative concerns and architecture viewpoints. Do NOT use for standalone design-input "shall" requirements authoring, isolated interrogative concern refinement, or SysML v2 textual code scripting.
---

# life-cycle-concept-modeler

Guide systems engineers and architects in formulating problem-space Life Cycle Concepts that bound program risk, expose enabling-system dependencies, and feed directly into the Integrated Set of Needs (ISON), interrogative concerns, and ISO 42010 architecture viewpoints.

## When to Use

- Drafting any of the seven core life cycle concepts (Acquisition, Development, Production, Deployment, Operational, Support & Maintenance, Retirement) for a System-of-Interest (SoI).
- Tailoring life cycle concepts for custom in-house builds, external commercial acquisitions, COTS/MOTS integration, or cloud/subscription services.
- Identifying stage-specific enabling systems, boundary interactions, and System-of-Interest roles (active performer vs. passive item acted upon).
- Aligning life cycle concepts with problem-space traceability (PTO/MGO to ISON to SyRS), interrogative concerns, and MBSE viewpoint packages.

## Core Ontological Rules

1. **Enforce Problem Space vs. Solution Space Separation:**
   - Keep life cycle concepts strictly in the Problem Space. Express operational expectations, scenarios, and Measures of Effectiveness (MOEs) without binding contractual design language ("shall") or premature physical design commitments.
   - Preserve NRMv2 multi-level flow down: Level 0 (Enterprise/Business) -> Level 1 (Business Operational) -> Level 2 (System MGOs, MOEs, Life Cycle Concepts, ISON -> SyRS) -> Level 3 (Recursive Subsystem Needs and Concepts).

2. **Preserve Black-Box to White-Box Progression:**
   - Model the SoI as an opaque **Black Box** during concept definition (ISO 24641 Cl. 9.3). Expose only external actors, enabling systems, environmental bounds, and boundary item flows (data, energy, matter).
   - Transition to a **White Box** only when partitioning logical functions and physical subsystems (ISO 24641 Cl. 9.5), where each child subsystem becomes a new child Black Box.
   - Maintain end-to-end digital thread traceability:
     `PTO/MGO -> Integrated Set of Needs (Operational Black Box) -> System Requirements (Technical Black Box) -> Logical Components (White Box) -> Physical Subsystems (Child Black Boxes)`

3. **Apply the Dual-Part Concept Pattern:**
   - Every life cycle concept requires two structural elements:
     - **Stage-Specific Context:** The active environment, external actors, interfacing systems, and enabling systems required for that stage.
     - **Narrative / Behavioral Flow:** The chronological sequence of events, handoffs, and decision gates. Explicitly state whether the SoI acts as an **active performer** (e.g., Operational Concept) or a **passive item acted upon** by enabling systems (e.g., Production, Deployment, Support, Retirement).

4. **Account for Enabling Systems & V&V Constraints:**
   - Identify every enabling system (testbeds, simulators, tooling, transport rigs, depots, supply databases) needed to realize, verify, deploy, support, or retire the SoI (ISO 15288 Cl. 6.4.11).
   - Explicitly record enabling-system V&V needs and practical measurement/interconnection constraints (accuracy, uncertainty, repeatability, accessibility) so they flow into the ISON and risk baseline.

## Step-by-Step Workflow

### Step 1: Frame the SoI and Acquisition/Execution Model

Determine the organizational sourcing and execution posture before drafting concepts:

- **In-House / Custom Build:** Direct internal transformation of ISON to SyRS, internal ICD ownership, direct V&V execution, internal CCB governance.
- **Commercial Acquisition / Subcontracted Supply (ISO 15288 Cl. 6.1.1-6.1.2):** Acquirer levies design-input requirements via RFP/SOW, manages one-sided or multi-sided ICDs, audits supplier compliance matrices (SVR/SVaR), and governs formal waivers/deviations.
- **COTS / MOTS:** Trade design flexibility for speed; wrap fixed COTS interfaces with integration middleware.
- **Cloud / Subscription Service:** Replace physical site construction with API/IAM provisioning and SLA verification in Deployment, and replace physical disposal with subscription termination, data purge/migration, and staff reallocation in Retirement (ISO 15288 Cl. 6.4.14 Note 6).

### Step 2: Select and Draft the Target Life Cycle Concept(s)

Cover the seven core concepts as applicable to the user's scope:

| Concept Stage | Primary Scope | Key ASoT Work Products |
| :--- | :--- | :--- |
| **1. Acquisition / Business** | Enterprise triggers, sourcing strategy (make/buy/reuse), RFP/SOW, supplier oversight, acceptance transfer. | Business Needs Baseline, Acquisition Strategy, SOW, Procurement Agreements. |
| **2. Development / Engineering** | Trade studies, feasibility modeling, architecture decomposition, test article fidelity progression (Breadboard -> Brassboard -> Engineering -> Prototype -> Qualification / Protoflight -> Flight/Production). | SyRS, Logical/Physical Models, Trade Rationale, V&V Strategy. |
| **3. Production / Realization** | Fabrication, assembly, integration, quality control, configuration baselines, production verification. | PBS, CI Baseline, Production Verification Reports. |
| **4. Deployment / Transition** | Site prep, shipping, installation, commissioning, ORR, operator training, back-out/contingency plans, site acceptance. | Transition Strategy, Site Acceptance Plans, ORR Sign-Offs, Back-Out Plans. |
| **5. Operational (OpsCon)** | Day-to-day missions, human-system interactions, nominal/alternate/degraded/emergency scenarios, macro modes/states, MOE monitoring. | OpsCon Model, Operational Use Cases, State Machine Models, SVaR. |
| **6. Support & Maintenance** | RAM management, O/I/D-level maintenance, spares provisioning, supply chain, upgrades, training sustainment. | Logistics Support Plan, RAM Models, Maintenance Procedures, Spares Models. |
| **7. Retirement & Disposal** | Decommissioning, site remediation, material disposition (reuse/recycle/overhaul/destroy), license/cloud termination, staff reallocation. | Disposal Strategy, Environmental Compliance Records, Decommissioning Logs. |

### Step 3: Enforce the 3-Step Interface Definition Protocol

Whenever a concept exposes boundary interactions (INCOSE NRMv2 Sec. 6.2.3.5):

1. Identify external and internal boundary interconnects early.
2. Define physical, functional, and logical boundary interactions (data, energy, matter).
3. Prepare for downstream directional interface requirements (active direction verb + item name + ICD pointer).

### Step 4: Anchor to Interrogative Concerns and Viewpoint Packages

Link each drafted concept to its governing ISO 42010 Interrogative Concern and Viewpoint Package:

- **Concerns:** Express as open-ended, non-binary questions ending in `?` (e.g., `LifeCycleConceptsDefinitionConcern`, `TransitionCommissioningConcern`, `RetirementEnvironmentalDisposalConcern`). Never use "shall" or passive topic labels.
- **Viewpoint Packages:** Map outputs to the five standard MBSE packages:
  1. `SystemVisionContextViewpoint` (Black-box context, stakeholder hierarchy, PTO-to-MGO matrix)
  2. `IntegratedNeedsMOEViewpoint` (MOE list and MOE evaluation scenarios)
  3. `OperationalBehaviorModeViewpoint` (Use cases and macro state machines using VerbNoun taxonomy: UpperCamelCase definitions, lowerCamelCase usages/triggers)
  4. `LogicalPhysicalStructureViewpoint` (Logical architecture, PBS/ICD, trust boundaries)
  5. `VandVGovernanceViewpoint` (Validation cases, VCRM, digital thread compliance dashboard)

## Output Schema

Structure every drafted life cycle concept using this contract:


## [Stage Name] Concept: [System-of-Interest Name]

- **Acquisition / Execution Model:** [In-House | Commercial Acquisition | COTS/MOTS | Cloud/Service]
- **SoI Role in Stage:** [Active Performer | Passive Item Acted Upon | Hybrid]
- **Governing Concern:** `[PascalCaseConcernName]` - "[Interrogative question?]"
- **Target Viewpoint Package:** `[ViewpointPackageName]`

### 1. Stage-Specific Context & Enabling Systems
- **Operational / Stage Environment:** [Physical, regulatory, or digital environment]
- **Participating Stakeholders:** [Roles and organizations]
- **Enabling Systems & Constraints:** [Tools, facilities, simulators, transport, plus V&V/accuracy bounds]
- **Boundary Interactions:** [Data, energy, matter crossing the SoI boundary]

### 2. Narrative Flow & Decision Gates
1. **[Phase/Event 1]:** [Chronological handoff, performer, and outcome]
2. **[Phase/Event 2]:** [Chronological handoff, performer, and outcome]
- **Key Decision Gates / Exit Criteria:** [e.g., SRR, PDR, CDR, FAI, ORR, Transfer of Custody]

### 3. Derived Needs & Risk Triggers (Inputs to ISON)
- [Non-"shall" operational or enabling-system need exposed by this concept]