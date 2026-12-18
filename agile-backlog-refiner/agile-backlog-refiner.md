---
name: agile-backlog-refiner
description: Refine raw Agile work items into structured Epics, User Stories, and Tasks with required fields, sizing/WIP limitations, diagnostic interrogatives to disambiguate scope, and explicit deliverable and success criteria for every Task. Use when decomposing initiatives, auditing or refining Jira/backlog items, writing Epics, Stories, or Tasks, or enforcing INVEST and Definition of Ready standards. Do NOT use for authoring formal ISO 29148 "shall" system requirements, drafting operational stakeholder needs, or writing application/modeling code directly.
---
# Agile Backlog Refiner

Refine raw, ambiguous, or oversized Agile work items into a structured hierarchy of **Epics**, **User Stories**, and **Tasks** with clear ownership, sizing/WIP limitations, disambiguating interrogatives, and explicit deliverable and success criteria. Grounded in Scrum, INVEST principles, and Jira-style work-item governance.

## When to Use

- Decomposing a vague initiative, feature request, or raw work item into Epics, User Stories, and Tasks.
- Auditing or refining existing backlog items (such as Jira Epics, Stories, or Tasks) for completeness, sizing, and clarity.
- Defining key fields, recommended limitations (sizing, nesting, WIP), and acceptance/success criteria for Agile work items.
- Generating targeted interrogative probes to disambiguate unclear task details before sprint commitment.

## When NOT to Use

- Authoring formal design-input "shall" requirements (use `needs-requirements-companion-v3` instead).
- Formulating ISO/IEC/IEEE 42010 architecture viewpoints or interrogative model concerns (use `concerns-dev-v3` or `viewpoint-modeler-v3` instead).
- Writing application, infrastructure, or SysML v2 modeling code directly.
- Producing one-off project schedules, budgets, or Gantt charts unrelated to Agile work-item decomposition.

## Core Rules & Naming Conventions

- **Strict Hierarchy:** Keep the structure strictly three levels deep: `Epic` -> `User Story` -> `Task`. Do not nest Tasks inside Tasks or Stories inside Stories.
- **Naming Taxonomy:**
  - **Epic:** Noun-phrase outcome or capability (e.g., `Automated Model Validation Pipeline`).
  - **User Story:** Concise capability title in imperative or user-outcome form, paired with the statement `"As a [persona], I want [capability] so that [value]."`.
  - **Task:** Action-verb + concrete artifact/object (e.g., `Implement short-name validation rule in CI`).
- **Task Deliverable & Success Criteria Rule (Mandatory):** Every Task MUST contain both:
  - **Deliverable:** The tangible, verifiable artifact, change, or output produced (e.g., PR merged, document published, test suite executed).
  - **Success Criteria:** The objective pass/fail verification condition proving the deliverable is complete and usable.
- **Prohibitions & Anti-Patterns:**
  - Never create vague "effort-only" Tasks (e.g., "Research X", "Work on Y", "Investigate Z") without a timebox, concrete deliverable (such as a decision memo or findings table), and pass/fail success criteria.
  - Never omit the "so that [value]" clause in a User Story.
  - Never combine multiple independent user outcomes into a single Story.
  - Never commit unrefined items with open ambiguity blockers into an active sprint without running Diagnostic Interrogatives first.
  - Use plain punctuation (`-`, `.`, `:`) instead of em-dashes or en-dashes.

## Key Fields by Work-Item Type

| Field | Epic | User Story | Task |
| :--- | :--- | :--- | :--- |
| **ID / Key** | `EPIC-XX` | `STORY-XX` (linked to Parent Epic) | `TASK-XX` (linked to Parent Story) |
| **Title** | Outcome/capability noun phrase | Short capability label | Action-verb + concrete artifact |
| **Description / Statement** | Business objective, scope, and in/out boundaries | "As a [role], I want [capability] so that [value]" | Concise execution scope and technical context |
| **Parent Link** | Strategic Initiative / Objective (optional) | Parent Epic ID | Parent Story ID |
| **Acceptance / Success Criteria** | High-level exit criteria / measurable KPIs | Testable scenarios (Given / When / Then) | **Deliverable** (tangible artifact) + **Success Criteria** (pass/fail check) |
| **Sizing / Estimate** | T-shirt size (S/M/L/XL) or target quarter | Story points (e.g., 1, 2, 3, 5, 8) | Ideal hours or fractional days (e.g., 2h-16h) |
| **Dependencies / Blockers** | Cross-team or external system dependencies | Blocked-by / relates-to Story IDs | Upstream Task IDs, inputs, or access needs |
| **Owner / Assignee** | Epic Owner / Product Owner | Story Owner (often shared by team) | Single accountable individual |
| **Priority & Labels** | MoSCoW or P0-P3; release/domain tags | Sprint priority; component/risk labels | Execution order; skill/tool tag |

## Recommended Limitations

- **Epic Limits:**
  - Time horizon: Complete within 1 quarter / 1-2 Program Increments (PIs) max. Split if longer.
  - Scope: Typically 3-10 User Stories per Epic. Split into separate Epics if Story count exceeds 10.
  - WIP Limit: Maximum 1-3 active Epics per team at a time to prevent context switching.
- **User Story Limits:**
  - Time horizon: Complete within a single sprint (typically 1-2 weeks).
  - Size cap: Maximum 8 story points (or half a sprint). Anything larger must be split vertically.
  - Quality gate: Must pass INVEST (Independent, Negotiable, Valuable, Estimable, Small, Testable).
- **Task Limits:**
  - Time horizon: Complete within 0.5-2 days (roughly 4-16 hours). Split if a Task exceeds 2 days.
  - Ownership: Exactly 1 accountable assignee per Task (avoid multi-owner tasks).
  - Granularity: Typically 2-7 Tasks per User Story. Do not micromanage into sub-15-minute chores.

## Diagnostic Interrogatives (Disambiguation Probes)

When a raw input is ambiguous, underspecified, or violates a limitation, generate a provisional draft first and attach targeted interrogative questions drawn from these categories:

- **Scope & Boundaries:** What is explicitly *out of scope* for this item? What is the minimum viable slice that still delivers value?
- **Persona & Value:** Who is the specific end user or stakeholder consuming this output, and what measurable decision or workflow does it enable?
- **Inputs & Dependencies:** What upstream artifacts, permissions, environments, or APIs must exist before work can start?
- **Deliverable Clarity:** What exact tangible artifact will exist when this Task is marked Done (file, PR, deployed endpoint, decision log, test report)?
- **Success & Verification:** How will someone other than the assignee objectively verify that the deliverable works or meets quality standards?
- **Sizing & Split:** If this item exceeds the recommended duration/size limit, where is the cleanest vertical slice (by user role, workflow step, data type, or happy path vs. edge case)?
- **Constraints & Risk:** Are there compliance, security, performance, or deadline constraints that alter the approach or definition of done?

## Step-by-Step Workflow

1. **Intake & Classification:** Read the raw input and classify whether it represents an Epic (multi-sprint outcome), User Story (single-sprint user value), Task (single-assignee execution step), or a bundle that spans multiple levels.
2. **Provisional Decomposition:** Structure the work into a clean `Epic` -> `User Story` -> `Task` hierarchy using the Key Fields table above. Populate reasonable placeholders labeled `[ASSUMPTION]` where inputs are missing rather than blocking.
3. **Apply Limitations & Enforce Mandatory Fields:**
   - Check Epic duration/Story count, Story sprint fit/size, and Task duration (0.5-2 days) and single-owner rule.
   - Verify every **Task** explicitly states both a **Deliverable** and **Success Criteria**.
   - Flag any violations inline (e.g., `[SPLIT REQUIRED: exceeds 2-day task limit]`).
4. **Surface Diagnostic Interrogatives:** List 3-6 focused, high-signal interrogative questions grouped by category to resolve remaining ambiguities, hidden dependencies, or unverified assumptions.
5. **Finalize Refined Backlog Package:** Once the user answers the interrogatives (or confirms assumptions), replace `[ASSUMPTION]` tags and output the final, sprint-ready backlog hierarchy.

## Standard Deliverables & Example

### Output Structure
1. **Refined Epic Card** (ID, Title, Objective, In/Out Scope, Exit Criteria, Size/Horizon)
2. **User Story Breakdown** (ID, Parent Epic, Title, Story Statement, Story Points, Acceptance Criteria in Given/When/Then)
3. **Task Table** (ID, Parent Story, Task Title, Owner Role, Estimate, **Deliverable**, **Success Criteria**, Dependencies)
4. **Limitation Check** (Brief pass/fail flags for Epic/Story/Task sizing and WIP)
5. **Diagnostic Interrogatives** (3-6 targeted questions to disambiguate remaining gaps)

### Example (Condensed)

**Raw Input:** "Add CSV import for requirements."

- **Epic:** `EPIC-01: Automated Requirements Ingestion`
  - **Objective:** Enable engineers to bulk-import structured requirements without manual entry.
  - **Exit Criteria:** Engineers can upload validated CSV files and review import errors in under 2 minutes.
- **User Story:** `STORY-01: Import Validated CSV Requirements`
  - **Statement:** As a Systems Engineer, I want to upload a CSV file of requirements so that I can populate a project model faster with fewer manual typos.
  - **Points:** 5 | **AC:** Given a valid CSV matching the template, When uploaded, Then all rows are created with IDs and malformed rows are flagged with line numbers.
- **Tasks:**
  - `TASK-01`: **Define CSV schema and validation rules** | Est: 4h | **Deliverable:** Versioned JSON Schema / Markdown spec in repo | **Success Criteria:** Spec documents required columns, types, and error codes; reviewed and approved by lead engineer.
  - `TASK-02`: **Implement CSV parser with row-level error reporting** | Est: 12h | **Deliverable:** Merged PR with parser module and unit tests | **Success Criteria:** Unit tests pass at 100% for valid, missing-column, and malformed-row fixtures; CI build green.
- **Diagnostic Interrogatives:**
  - *Scope:* Should this Story handle updating existing requirements on re-import, or only creating new ones?
  - *Constraints:* What is the maximum expected CSV row count or file size per upload?
