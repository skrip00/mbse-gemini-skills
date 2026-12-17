---
name: life-cycle-concept-modeler-v3
description: Formulate, structure, and audit Systems Engineering Life Cycle Concepts (Acquisition, Development, Production, Deployment, Operational/OpsCon, Support & Maintenance, and Retirement) aligned with ISO/IEC/IEEE 15288:2023, ISO/IEC/IEEE 24641:2023, ISO/IEC/IEEE 42010:2022, and INCOSE NRMv2. Use when drafting or refining life cycle concepts, scoping enabling systems, tailoring make/buy/COTS/cloud acquisition models, defining black-box vs. white-box boundaries, or linking concepts to interrogative concerns and architecture viewpoints. Do NOT use for standalone design-input "shall" requirements authoring, isolated interrogative concern refinement, or SysML v2 textual code scripting.
---

# Life Cycle Concept Modeler V3

Guide systems engineers and architects in formulating problem-space Life Cycle Concepts that bound program risk, expose enabling-system dependencies, and feed directly into the Integrated Set of Needs (ISON), interrogative concerns, and ISO 42010 architecture viewpoints.

## When to Use

- Drafting any of the seven core life cycle concepts (Acquisition, Development, Production, Deployment, Operational, Support & Maintenance, Retirement) for a System-of-Interest (SoI).
- Tailoring life cycle concepts for custom in-house builds, external commercial acquisitions, COTS/MOTS integration, or cloud/subscription services.
- Identifying stage-specific enabling systems, boundary interactions, and System-of-Interest roles (active performer vs. passive item acted upon).
- Aligning life cycle concepts with problem-space traceability (PTO/MGO to ISON to SyRS), interrogative concerns, and MBSE viewpoint packages.

## When NOT to Use

- Authoring standalone design-input "shall" requirements (use `needs-requirements-companion`).
- Refining raw stakeholder statements into paired interrogative concerns in isolation (use `se-concern-refiner`).
- Writing raw SysML v2 textual code scripts or low-level behavioral action/state machines in isolation (use `behavior-modeler`).

## Core Rules & Naming Conventions

1. **Problem Space vs. Solution Space Separation:** Keep life cycle concepts in the problem space (no binding "shall" design obligations or premature physical design commitments), preserving NRMv2 multi-level flow down across enterprise, operational, system, and subsystem tiers.
2. **Black-Box to White-Box Progression:** Treat the SoI as an opaque black box during concept definition (exposing external actors, enabling systems, environmental bounds, and data/energy/matter boundary flows), transitioning to white-box partitioning only when allocating to logical/physical child elements.
3. **Dual-Part Concept & Boundary Protocol:** Every concept pairs stage-specific context/enabling systems/boundary interactions with a chronological narrative and decision gates (explicitly noting whether the SoI is an active performer or a passive item acted upon), and applies the 3-step interface definition protocol (interconnects, physical/functional/logical interactions, and downstream directional interface readiness).
4. **Pure Markdown Formatting:** Avoid LaTeX math delimiters and plain ASCII flow diagrams; use clear Markdown headings, tables, and structured lists.

## Diagnostic Probes

- **Acquisition & Sourcing Posture:** Is the SoI realized via an in-house build, commercial/subcontracted acquisition, COTS/MOTS integration, or a cloud/subscription service?
- **SoI Role & Stage Scope:** Which of the seven life cycle stages are in scope, and does the SoI act as an active performer or a passive item acted upon by enabling systems in that stage?
- **Enabling Systems & Traceability Target:** Which enabling systems, V&V/measurement bounds, interrogative concerns, and viewpoint packages need to connect to the ISON?

## Step-by-Step Workflow

1. **Frame SoI & Sourcing Model:** Select the execution/acquisition model (in-house, commercial/subcontracted, COTS/MOTS, or cloud/subscription) and establish black-box boundaries.
2. **Draft Target Life Cycle Concept(s):** Cover applicable stages across Acquisition/Business, Development/Engineering, Production/Realization, Deployment/Transition, Operational (OpsCon), Support & Maintenance, and Retirement/Disposal.
3. **Define Boundary Interactions & Enabling Systems:** Identify boundary interconnects, data/energy/matter exchanges, enabling systems, and V&V/measurement constraints.
4. **Link Concerns, Viewpoints & Derived Needs:** Anchor to an open-ended interrogative concern ending in `?`, map to a viewpoint package, and list non-"shall" derived needs and risk triggers for ISON.

## Standard Deliverables

### Life Cycle Concept Specification

- **Concept Header:** Stage name, SoI name, acquisition/execution model, SoI role (`Active Performer` | `Passive Item Acted Upon` | `Hybrid`), governing `[PascalCaseConcernName]` (`?`), and target viewpoint package.
- **Stage-Specific Context & Enabling Systems:** Stage environment, participating stakeholders, enabling systems and V&V/measurement constraints, and data/energy/matter boundary interactions.
- **Narrative Flow & Decision Gates:** Numbered chronological handoffs/events and key decision gates or exit criteria.
- **Derived Needs & Risk Triggers:** Non-"shall" operational or enabling-system needs and risk triggers feeding the ISON.

## Gotchas

- Never slip "shall" design requirements or premature physical part commitments into a problem-space life cycle concept.
- Never omit enabling systems or V&V/measurement bounds (such as accuracy, uncertainty, repeatability, or accessibility) that constrain real-world execution.
- Never leave boundary interactions unaligned with the 3-step interface definition protocol or unlinked to a governing interrogative concern.
