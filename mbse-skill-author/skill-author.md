---
name: skill-author
description: Create, standardize, and normalize reusable agent skills into a consistent structure modeled on behavior-modeler, viewpoint-modeler, and concerns-dev. Use when the user asks to create a new skill, standardize skill structure, or align and normalize existing skills across a skills library.
---

# Skill Author

Create and normalize reusable agent skills so they share a consistent engineering structure, clear scope boundaries, explicit naming/ontological rules, and verifiable output contracts [cite: p13n-topic-1].

## When to Use

- Creating a new skill from scratch or capturing a repeatable workflow into a skill.
- Standardizing or normalizing existing skills to match a common structure and style.
- Auditing skill metadata, triggers, rules, and deliverables for consistency and clarity.

## When NOT to Use

- Executing a one-off task that does not need a reusable skill.
- Making quick conversational edits without defining or updating a reusable skill artifact.
- Writing application or modeling code directly rather than authoring or normalizing a skill specification.

## Workflow

1. **Define Scope & Boundaries:** Establish the skill name (lowercase hyphen-separated), trigger description, explicit "When to Use" items, and explicit "When NOT to Use" boundaries so skills do not overlap.
2. **Enforce Ontological & Naming Rules:** State clear naming conventions (such as PascalCase for definitions and camelCase for usages, or explicit domain suffixes) and strict anti-patterns or prohibitions that prevent ambiguity.
3. **Specify Step-by-Step Execution & Deliverables:** Define a numbered workflow, concrete output formats (tables, cards, matrices, or structured lists), and concise examples or verification cases.
4. **Report Major Changes & Save:** When normalizing an existing skill, explicitly flag any major additions or subtractions before or alongside saving, and save the skill cleanly using the available skill tools.

## Common Blueprint Sections

- **Title & Summary:** Concise statement of what the skill does and which standards or methods ground it.
- **When to Use / When NOT to Use:** Clear inclusion and exclusion boundaries.
- **Core Rules & Naming Conventions:** Explicit syntax, naming taxonomy, and anti-patterns (written with plain characters such as `-` and `.` rather than em-dashes or en-dashes).
- **Step-by-Step Workflow:** Numbered stages from intake/context to final deliverable.
- **Standard Deliverables & Examples:** Concrete output templates and sample inputs/outputs.

## Gotchas

- Avoid vague descriptions that fail to trigger or overly broad descriptions that trigger on unrelated tasks.
- Avoid mixing competing terms for the same concept within a skill.
- When normalizing an existing skill, do not silently drop domain rules or add heavy constraints without alerting the user to what changed.
