---
name: cockburn-use-case-modeler-v3
description: Model, structure, draft, and refine operational use cases using Alistair Cockburn's use case methodology and fully dressed template. Use when users ask to write or refine use cases, define primary and secondary actors, craft Main Success Scenarios (MSS), specify extensions and failure branches, classify goal levels, or perform Cockburn stress tests on system workflows.
---

# Cockburn Use Case Modeler V3

Model, draft, and refine operational use cases using Alistair Cockburn's methodology, goal levels, and fully dressed template.

## When to Use

- Writing, structuring, or refining operational use cases using Cockburn's fully dressed template.
- Identifying primary and secondary actors, preconditions, triggers, minimal guarantees, and success guarantees.
- Crafting Main Success Scenarios (MSS), numbered extensions and failure branches, goal levels, or Cockburn stress tests.

## When NOT to Use

- Modeling internal system action flows, state machines, or operating modes (use `behavior-modeler`).
- Drafting formal design-input "shall" requirements or stakeholder need statements (use `needs-requirements-companion`).
- Defining architecture viewpoints or raw stakeholder concern statements.

## Core Rules & Naming Conventions

1. **Goal-Oriented Use Case Naming:** Name use cases as active user/actor goals (verb + object, such as `Dispatch Train Consist` or `Validate Dispatch Order`) rather than passive system nouns.
2. **Actor & Goal Level Clarity:** Distinguish primary actors (initiating goal), secondary/supporting actors, and goal levels (such as summary/kite, user-goal/sea-level, and subfunction/fish).
3. **Complete Scenario & Branch Coverage:** Pair the Main Success Scenario with explicit extensions, error conditions, and guarantees so failure paths are not left implicit.

## Diagnostic Probes

- **Goal Level & Boundary:** Is the goal at the user-goal (sea-level) altitude, a high-level summary (kite), or a reusable subfunction (fish), and where is the system boundary?
- **Happy Path vs. Branching:** Does any step in the Main Success Scenario sneak in conditional ("if/else") logic that belongs in an extension branch?
- **Failure & Recovery Paths:** Which interface timeouts, actor mistakes, or hardware/environmental faults should get explicit extension branches and guarantees?

## Step-by-Step Workflow

1. **Establish Scope, Actors & Goal Level:** Identify the system boundary, primary/supporting actors, stake/interest, and use case goal level.
2. **Define Triggers, Preconditions & Guarantees:** Specify the initiating trigger, preconditions, minimal guarantee, and success guarantee.
3. **Draft Main Success Scenario & Extensions:** Write numbered MSS steps and corresponding numbered extensions or failure recovery paths.
4. **Stress-Test & Refine:** Challenge ambiguous steps, missing actor roles, or unhandled exceptions.

## Standard Deliverables

### Fully Dressed Use Case Specification

- **Use Case Name & Goal Level:** Active goal title and level (summary, user-goal, or subfunction)
- **Primary & Supporting Actors:** Initiating actor and supporting actors/systems
- **Trigger, Preconditions & Guarantees:** Activation event, preconditions, minimal guarantee, and success guarantee
- **Main Success Scenario (MSS):** Numbered happy-path interaction steps
- **Extensions & Failure Branches:** Numbered alternative or exception steps branching from MSS steps

## Gotchas

- Avoid turning use cases into internal UI click-by-click scripts or low-level state-machine diagrams.
- Avoid leaving failure branches vague (such as "handle error") without specifying recovery or guarantee impact.
