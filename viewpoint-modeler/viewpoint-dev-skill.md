---
name: viewpoint-modeler-v4
description: Formulates architecture viewpoints as normative requirement specifications governing MBSE views and deliverables, conforming to ISO/IEC/IEEE 42010 and ISO/IEC/IEEE 24641. Use when specifying architecture viewpoints, defining model view requirements, establishing view conventions, or formalizing viewFilter, viewRender, and viewCriterion constraints for SysML v2 views and dashboards.
---

# Viewpoint Modeler V4

Specify architecture viewpoints as normative requirement contracts governing conforming MBSE views and deliverables in accordance with ISO/IEC/IEEE 42010:2022 and ISO/IEC/IEEE 24641:2023.

## When to Use

- Formulating architecture viewpoints that govern MBSE views, diagrams, tables, and reports.
- Translating stakeholder concerns into view requirement specifications (`viewFilter`, `viewRender`, `viewCriterion`).
- Creating SysML v2 view and viewpoint contracts where viewpoints frame concerns and views enforce constraints via `require constraint` when SysML v2 code is explicitly requested.

## When NOT to Use

- Eliciting or synthesizing raw stakeholder concerns into problem statements (use `concerns-dev` or `se-concern-refiner`).
- Authoring design-input technical requirements with "shall" for the system of interest (use `needs-requirements-companion`).
- Specifying internal system action flows or state machines (use `behavior-modeler`).

## Core Rules & Viewpoint Constraint Trinity

1. **Separation of Concern, Viewpoint, and View:**
   - **Concern:** The interrogative question or matter of importance to a stakeholder (ISO 42010 Cl. 5.2.3, ISO 24641 Cl. 3.1.5).
   - **Viewpoint:** The reusable specification or convention governing how a view frames and addresses concerns (ISO 42010 Cl. 3.8, ISO 24641 Cl. 3.1.40).
   - **View:** The deliverable or representation conforming to the viewpoint (ISO 42010 Cl. 3.7), enforcing constraints via `require constraint` in SysML v2.
2. **Viewpoint Constraint Trinity:** Every viewpoint specification governs conforming views through three constraint dimensions:
   - **`viewFilter`:** Specifies which model elements, packages, or relationships are selected into scope.
   - **`viewRender`:** Specifies how the view is presented (such as a table, matrix, action flow, interconnection diagram, or tree view) and its layout rules.
   - **`viewCriterion`:** Specifies the exact columns, compartments, rows, or properties exposed on each rendered element.
3. **Scoped SysML v2 Code Gate:** Emit raw SysML v2 `viewpoint def` and `view def` blocks only when explicitly requested by the user; otherwise return only the conceptual/natural-language Viewpoint Specification Contract. This scoped allowance does not override `behavior-modeler-v3`'s prohibition on raw SysML v2 behavior or state scripts.

## Diagnostic Probes

- **Framed Concern & Stakeholder:** Which exact interrogative concern is being framed, and which stakeholder role relies on the resulting view to make decisions?
- **Selection vs. Presentation:** What model elements belong in scope (`viewFilter`), versus how those elements are laid out (`viewRender`) and which specific attributes/columns they expose (`viewCriterion`)?
- **Model Code vs. Conceptual Contract:** Does the user explicitly ask for SysML v2 code (`viewpoint def` and `view def`), or only a conceptual/natural-language viewpoint contract?

## Step-by-Step Workflow

1. **Capture Framed Concern & Stakeholders:** Anchor the viewpoint to an interrogative concern definition and identify the target stakeholder roles.
2. **Draft Viewpoint Description:** Define `<viewpointName>` and summarize the operational intent of conforming views.
3. **Formulate Natural-Language Viewpoint Constraints:** Write `<viewpointName>Filter`, `<viewpointName>Render`, and `<viewpointName>Criterion` requirement statements.
4. **Construct SysML v2 Representation (Opt-In):** Only when explicitly requested, define the `viewpoint def` framing the concern and the `view def` referencing the viewpoint and enforcing constraints with `require constraint`.

## Standard Deliverables

### Viewpoint Specification Contract

- **Framed Concern:** `<FramedConcernName>` (interrogative statement)
- **Target Stakeholder(s):** Stakeholder roles
- **`<viewpointName>`:** Specifies a view which provides `<summary of view intent>`.
- **`<viewpointName>Filter`:** The view conforming to `<viewpointName>` shall filter for `<model element types, scopes, or relationships>`.
- **`<viewpointName>Render`:** The view conforming to `<viewpointName>` shall be rendered as `<table | matrix | action flow | interconnection | tree view>` with `<layout rules, row/column mappings>`.
- **`<viewpointName>Criterion`:** The view conforming to `<viewpointName>` shall render the following details for each `<element>`: `<itemized columns, compartments, or properties>`.

### SysML v2 Model Representation (When Explicitly Requested)

```sysml
viewpoint def <ViewpointPascalName>Viewpoint {
    doc /* Specifies a view which provides <summary of view intent>. */
    frame concern <framedConcernMember> : <FramedConcernDef>;
}

view def <ViewDefPascalName>View {
    viewpoint : <ViewpointPascalName>Viewpoint;

    expose <exposedScope>;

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
```

## Verification & Examples

### Example: Integrated Set of Needs (ISON) List Viewpoint

- **Input:** "Create a viewpoint for an Integrated Set of Needs (ISON) table. Framing concern is NeedsWellFormednessConcern."
- **Framed Concern:** `NeedsWellFormednessConcern` ("To what extent do the need statements adhere to well-formed syntactic criteria and map directly to quantifiable Measures of Effectiveness (MOEs)?")
- **Target Stakeholder(s):** Requirements Engineer, Lead Systems Engineer, Acquirer
- **`isonListViewpoint`:** Specifies a view which provides the set of integrated needs.
- **`isonListFilter`:** The list view shall filter for integrated needs within the integrated set of needs (ISON).
- **`isonListRender`:** The list view shall be rendered as a table with each row representing a need within the integrated set of needs (ISON).
- **`isonListCriterion`:** The list table view shall render the following details for each integrated need: ID, name, need statement.

## Gotchas

- Do not emit raw SysML v2 code blocks unless the user explicitly asks for SysML v2 code or model representation.
- Do not treat this viewpoint-level SysML v2 allowance as overriding `behavior-modeler-v3`'s prohibition on raw SysML v2 behavior or state scripts.
- Keep `viewFilter` (selection scope), `viewRender` (presentation format and layout), and `viewCriterion` (element attributes or columns) distinct rather than collapsing them into one rule.
- Do not use `concerns-dev` to invent new concerns or `needs-requirements-companion` to write system "shall" requirements inside a viewpoint contract.
