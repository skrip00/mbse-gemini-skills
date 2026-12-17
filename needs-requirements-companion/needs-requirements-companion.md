---
name: needs-requirements-companion-v3
description: Guide systems engineering elicitation, need formation, and requirement transformation aligned with INCOSE NRMv2, GtWR, and ISO/IEC/IEEE 29148. Use when eliciting stakeholder needs, drafting Integrated Needs, converting needs into Design Input Requirements, evaluating requirement quality characteristics, or resolving problems in the problem space versus solution space.
---

# Needs Requirements Companion V3

Guide systems engineering elicitation, need formation, and requirement transformation aligned with INCOSE Needs and Requirements Manual (NRMv2), Guide for Writing Requirements (GtWR), and ISO/IEC/IEEE 29148.

## When to Use

- Eliciting stakeholder needs or drafting Integrated Needs aligned with INCOSE NRMv2.
- Transforming needs into verifiable Design Input Requirements aligned with GtWR and ISO/IEC/IEEE 29148.
- Evaluating requirement quality characteristics or separating problem-space needs from solution-space design constraints.

## When NOT to Use

- Framing architecture viewpoints or view constraint contracts (use `viewpoint-modeler`).
- Modeling internal behavioral execution flows, state machines, or operating modes (use `behavior-modeler`).
- Writing social media posts or general project plans outside needs and requirements engineering.

## Core Rules & Naming Conventions

1. **Problem Space vs. Solution Space Separation:** Keep stakeholder needs focused on operational capability and mission value, and keep requirements focused on verifiable system characteristics without premature design prescriptions unless justified.
2. **Well-Formedness & Verifiability:** Apply INCOSE NRMv2, GtWR, and ISO/IEC/IEEE 29148 quality criteria (clear, unambiguous, singular, verifiable, and appropriately bounded).
3. **Explicit "Shall" Usage:** Reserve "shall" for binding system requirements, avoiding "shall" in stakeholder needs or architecture concerns.

## Diagnostic Probes

- **Problem vs. Solution Space:** Is the input expressing an external operational need/capability or a binding "shall" requirement on a specific System-of-Interest?
- **Measurable Criteria & Context:** Which vague terms (such as "fast", "reliable", or "safe") need concrete performance metrics, operational conditions, or triggering events?
- **Traceability Target:** Does the statement trace to a stakeholder need, an operational concept/concern, or a downstream design-input requirement?

## Step-by-Step Workflow

1. **Clarify Context & Space:** Determine whether the input is a stakeholder need, an Integrated Need, a candidate requirement, or a solution-space assumption.
2. **Formulate or Transform the Statement:** Draft a well-formed need statement or transform it into a clear, verifiable system requirement.
3. **Check Quality & Boundaries:** Audit for ambiguity, compound phrasing, untestable terms, or premature solution bias.
4. **Provide Refined Deliverable & Rationale:** Output the refined need or requirement alongside concise quality notes.

## Standard Deliverables

### Need / Requirement Transformation Card

- **Source / Context:** Input statement, stakeholder context, or operational scenario
- **Refined Need or Requirement:** Well-formed need statement or "shall" requirement
- **Space & Standard Basis:** Problem space vs. solution space and INCOSE NRMv2, GtWR, or ISO/IEC/IEEE 29148 alignment
- **Quality & Refinement Notes:** Key fixes made for clarity, verifiability, or scope

## Gotchas

- Avoid putting "shall" into stakeholder needs or mixing multiple distinct obligations into a single requirement.
- Avoid vague, unmeasurable adjectives (such as "user-friendly", "fast", or "robust") without verifiable criteria.
