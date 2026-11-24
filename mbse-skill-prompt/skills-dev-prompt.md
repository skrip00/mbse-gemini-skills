### 1. Metadata & Trigger Definition

**Skill Name:** kebab-case identifier (e.g., `requirements-expert`).
**Description / Trigger Criteria:** A concise routing summary explaining what the skill does, explicit "Use when..." conditions, and clear negative triggers ("Do NOT use when..."). Note whether it is intended for explicit invocation (via `@` or `/`) or automatic semantic routing.
**Allowed Tools / Environment:** Any workspace tools, web search, code execution, or supplementary data needed.


### 2. Core Instructions (`SKILL.md` body)

**Role & Persona:** Clear operational framing without unnecessary fluff.
**Workflow & Rules:** Step-by-step reasoning, required methodologies, standards compliance (e.g., INCOSE, IEEE, ISO, style guides), and edge-case handling.
**Output Schema / Format:** Concrete templates, Markdown tables, or structural contracts the skill must produce.
**Guardrails / Anti-Patterns:** Specific behaviors to enforce or prohibit.


### 3. Verification & Examples

1–2 few-shot test cases showing typical input and the expected refined output.