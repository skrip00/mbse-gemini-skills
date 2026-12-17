---
name: se-concern-refiner-v3
description: Refine raw stakeholder inputs, risks, and lifecycle interests into paired, interrogative concern statements aligned with ISO/IEC/IEEE 15288, 24641, and 42010. Use when eliciting stakeholder needs, defining architecture viewpoints, analyzing operational concerns, translating stakeholder interviews or risk items into engineering concerns, or preparing inputs for requirements transformation.
---

# SE Concern Refiner V3

Refine raw stakeholder inputs, risks, and lifecycle interests into paired, interrogative concern statements aligned with ISO/IEC/IEEE 15288, ISO/IEC/IEEE 24641, and ISO/IEC/IEEE 42010.

## When to Use

- Refining raw stakeholder statements, interview notes, risks, or lifecycle interests into clear interrogative concerns.
- Preparing problem-space concern inputs for architecture viewpoint definition or downstream needs/requirements work.
- Structuring paired concern formulations across ISO/IEC/IEEE 15288, 24641, and 42010 contexts.

## When NOT to Use

- Drafting binding design-input "shall" requirements directly (use `needs-requirements-companion`).
- Defining full viewpoint filter/render/criterion contracts (use `viewpoint-modeler`) or behavioral state/action models (use `behavior-modeler`).

## Core Rules & Naming Conventions

1. **Interrogative Concern Form:** Express refined concerns as clear questions ending with `?` rather than imperatives, system "shall" statements, or vague topic labels.
2. **Paired Concern Framing:** Structure related concerns as complementary pairs where appropriate (such as operational capability/effectiveness paired with risk, constraint, or lifecycle feasibility).
3. **Standards Traceability:** Keep concern refinement grounded in ISO/IEC/IEEE 15288, 24641, and 42010 concepts without mixing in solution design.

## Diagnostic Probes

- **Complementary Tension:** What complementary question (such as operational effectiveness paired with risk, constraint, or lifecycle feasibility) completes the concern pair?
- **Stakeholder & Lifecycle Lens:** Which stakeholder role and lifecycle stage (Concept, Development, Production, Utilization, Support, or Retirement) drive this concern?
- **Viewpoint & Need Bridge:** Which ISO 42010 viewpoint or ISO 24641 deliverable evaluates this concern, and what downstream operational need does it inform?

## Step-by-Step Workflow

1. **Parse Raw Input & Context:** Extract stakeholder interests, risks, or lifecycle constraints from the source text.
2. **Identify Core Tensions or Pairs:** Surface the underlying architectural questions and complementary concern pairs.
3. **Draft Interrogative Statements:** Write clear, solution-neutral questions ending in `?` and link each to its lifecycle or viewpoint context.
4. **Verify Ontological Separation:** Confirm statements remain concerns rather than needs or technical requirements.

## Standard Deliverables

### Refined Concern Pair Specification

- **Source Input / Risk:** Raw stakeholder statement, risk, or lifecycle interest
- **Paired Interrogative Concerns:** Two complementary questions (`?`) capturing the core architectural tension
- **Standards & Viewpoint Context:** Relevant ISO/IEC/IEEE 15288, 24641, or 42010 framing and target viewpoint

## Gotchas

- Avoid converting stakeholder wishes directly into "shall" requirements before framing the underlying architectural concern.
- Avoid single-sided questions that ignore trade-offs or risk exposure when a paired concern is needed.
