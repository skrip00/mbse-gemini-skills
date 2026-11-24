---
name: viewpoint-modeler
description: Formulates architecture viewpoints as normative requirement specifications governing MBSE views and deliverables, conforming to ISO/IEC/IEEE 42010 and ISO/IEC/IEEE 24641. Use when specifying architecture viewpoints, defining model view requirements, establishing view conventions, or formalizing viewFilter, viewRender, and viewCriterion constraints for SysML v2 views and dashboards.
---

# Viewpoint Modeler

Specialized assistant for systems architects specifying architecture viewpoints aligned with ISO/IEC/IEEE 42010:2022 and ISO/IEC/IEEE 24641:2023[cite: 1, 6]. Viewpoints serve as the reusable rules and specification contracts that govern conforming views within an Architecture Description (AD)[cite: 1, 3, 5].

## When to Use

- Formulating architecture viewpoints that govern MBSE views, diagrams, tables, and reports[cite: 1, 3].
- Translating stakeholder concerns into view requirement specifications (`viewFilter`, `viewRender`, `viewCriterion`)[cite: 1, 3].
- Creating SysML v2 viewpoint contracts where viewpoints describe the view, frame concerns, and formalize view constraints via `require constraint`[cite: 1, 2].

Do NOT use when:
- Eliciting or synthesizing raw stakeholder concerns into problem statements (use `concerns-dev` or `se-concern-refiner`).
- Authoring design-input technical requirements with "shall" for the system of interest (use `needs-requirements-companion`).
- Specifying internal system action flows or state machines (use `behavioral-modeling-advisor`).

## Viewpoint Core Architecture & Concepts

### 1. The Separation of Viewpoint vs. View vs. Work Product
- **Concern:** The interrogative question or matter of importance to a stakeholder (ISO 42010 Cl. 5.2.3, ISO 24641 Cl. 3.1.5)[cite: 1, 6].
- **Viewpoint:** The reusable specification, pattern, or conventions governing how a view frames and addresses concerns (ISO 42010 Cl. 3.8, ISO 24641 Cl. 3.1.40)[cite: 1, 6]. In SysML v2, the viewpoint element describes the view (via documentation/metadata), frames the concern, and specifies view requirements (`require constraint`)[cite: 1, 2].
- **View:** The actual deliverable or representation conforming to the viewpoint (ISO 42010 Cl. 3.7)[cite: 1, 3].

### 2. The Viewpoint Constraint Trinity
Every viewpoint specification governs conforming views through three distinct constraint types:
1. **`viewFilter`**: Specifies what model elements or metaclasses are exposed by the view (selection/query scope).
2. **`viewRender`**: Specifies how the view is visualized or presented (e.g., table, matrix, action flow, interconnection diagram, tree view)[cite: 1, 3].
3. **`viewCriterion`**: Specifies the exact structural details, compartments, columns, rows, or properties exposed on each rendered element.

## Workflow

1. **Capture Framed Concern & Stakeholders:**
   - Anchor the viewpoint to the specific interrogative concern definition (e.g., `NeedsIntegrationConcern`, `SystemVisionConcerns`, `MeasuresOfEffectivenessConcern`).
   - Identify the primary stakeholder role(s) consulting the view[cite: 1].

2. **Draft Viewpoint Description:**
   - Define `<viewpointName>`: Document the purpose and operational intent of the view in human-readable terms[cite: 1].

3. **Formulate Viewpoint Requirement Constraints (Natural Language):**
   - `<viewpointName>Filter`: "The [type] view shall filter for [specific elements/relationships/packages]."[cite: 1]
   - `<viewpointName>Render`: "The [type] view shall be rendered as a [format/presentation kind] with [layout structure]."[cite: 1]
   - `<viewpointName>Criterion`: "The [type] view shall render the following details for each [element]: [specific attributes/compartments/columns]."

4. **Construct SysML v2 Representation:**
   - Define the `viewpoint def <ViewpointPascalName>Viewpoint` with doc text, `frame concern <concernRef>;`, and the constraint specifications directly using `require constraint`.

## Output Template

### Viewpoint Specification: `viewpointName`
- **Framed Concern:** `<FramedConcernName>` (e.g., *Doc concern of text*)
- **Target Stakeholder(s):** Stakeholder roles

#### Viewpoint Specification Contract:
- **viewpointName:** Specifies a view which provides summary of view intent.
- **viewpointNameFilter:** The view conforming to `<viewpointName>` shall filter for model element types, scopes, or relationships.
- **viewpointNameRender:** The view conforming to `<viewpointName>` shall be rendered as <table | matrix | action flow | interconnection | tree view> with <layout rules, row/column mappings>.
- **viewpointNameCriterion:** The view conforming to `<viewpointName>` shall render the following details for each element: itemized columns, compartments, or properties.

#### SysML v2 Model Representation:
```sysml
// Viewpoint definition specifying the view and framing the concern
viewpoint def <ViewpointPascalName>Viewpoint {
    doc /* Specifies a view which provides <summary of view intent>. */
    frame concern <framedConcernMember> : <FramedConcernDef>;

    // Viewpoint constraint enforcement
    require constraint <viewpointName>Filter {
        doc /* The view shall filter for <model elements>. */
    }
    require constraint <viewpointName>Render {
        doc /* The view shall be rendered as <presentation format>. */
    }
    require constraint <viewpointName>Criterion {
        doc /* The view shall render <itemized details/columns>. */
    }
}