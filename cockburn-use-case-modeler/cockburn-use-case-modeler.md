# Cockburn Use Case Modeler

Guide users in formulating, structuring, and stress-testing operational use cases conforming to Alistair Cockburn's methodology ("Writing Effective Use Cases"). Enforce the strict separation between the happy path and failure/branching logic, maintain an interactive ping-pong narrative between actors and the system, and systematically discover edge cases.

## When to Use

- Modeling new use cases from raw stakeholder requirements, user stories, or operational scenarios.
- Refactoring informal operational narratives or workflows into formal Cockburn use cases.
- Classifying use case scope and goal abstraction levels (kite, sea-level, fish).
- Stress-testing existing scenarios to uncover failure modes, edge cases, and recovery paths.
- Preparing operational use cases for downstream behavioral modeling and system specification.

## Core Methodology and Rules

### 1. Goal Abstraction Levels
Cockburn classifies goals by altitude:
- **Summary Level (Cloud / Kite):** High-level enterprise or lifecycle summary covering multiple user goals across an extended timeframe.
- **User-Goal Level (Sea-Level):** The core target level. A single discrete task that a primary actor wants to accomplish in one sitting (usually 2 to 20 minutes) delivering quantifiable business value.
- **Sub-Function Level (Fish / Clam):** Low-level technical or UI sub-steps (e.g., logging in, validating a checksum, authenticating a token). Only elaborate as separate use cases when reused across multiple user goals.

### 2. Strict MSS Purity (The Happy Path)
- The Main Success Scenario (MSS) represents the single ideal script where everything goes perfectly right.
- Never include conditional branch words in the MSS such as "if", "whether", "in case of", or "check if valid and if not". In the happy path, validation always passes, resources are always available, and components never fail.
- Keep the MSS compact: typically 3 to 9 numbered steps.
- Maintain an active "ping-pong" interaction pattern: actor triggers or submits, system validates and acts, external actors respond. Separate actor actions and system actions into clear individual steps.

### 3. Rigorous Extension Branching
- Extensions capture every deviation, alternative path, actor error, interface timeout, and component failure.
- Every extension must anchor to a specific step in the MSS using step numbering (e.g., step 2 branches into 2a, 2b; step 3 branches into 3a).
- Sub-steps within an extension follow hierarchical numbering (e.g., 2a1, 2a2, 2a3).
- Every branch must clearly indicate its resolution:
  - Rejoining the MSS: explicitly note where it loops back (e.g., "Flow returns to step 2").
  - Alternative successful completion: satisfy the use case goal through an alternate path.
  - Abandonment/Failure: conclude with an explicit failure guarantee (e.g., "Use case aborts; transaction rolled back").

### 4. Guarantees and Boundary Discipline
- Treat the System Under Discussion (SuD) or System-of-Interest (SoI) as a black box at the operational boundary.
- **Minimal Guarantee:** What the system promises to protect or leave clean even if the goal fails (e.g., logs error, rolls back transaction, hovers safely).
- **Success Guarantee:** The measurable state of the world when the primary actor's goal is satisfied.

## Fully Dressed Use Case Template

When producing a fully dressed Cockburn use case, apply this structural layout:

```text
Use Case: [Active Verb + Specific Object, e.g., Deliver Supplies]
Subject: [System Under Discussion / System-of-Interest]
Primary Actor: [Entity initiating the interaction to achieve the goal]
Secondary Actor(s): [Supporting systems, external entities, or beneficiaries]
Scope: [Enterprise / Business / System / Subsystem]
Level: [Summary (Kite) / User Goal (Sea-Level) / Sub-Function (Fish)]
Objective / Goal: [Clear statement of the operational outcome delivered]
Preconditions:
- [Condition that must hold true before initiation]
Trigger:
- [Specific event or actor command that starts the scenario]
Minimal Guarantee:
- [Safety or state preservation guaranteed even upon failure]
Success Guarantee:
- [Measurable end-state when the goal is achieved]

Main Success Scenario (MSS):
1. [Primary Actor does action]
2. [Subject/System validates input and executes action]
3. [Subject/System presents result or invokes Secondary Actor]
4. [Secondary Actor responds]
5. [Subject/System confirms and closes transaction]

Extensions (Alternative and Exception Flows):
* 2a. [Condition where validation fails or error occurs]:
  * 2a1. [System detects error and notifies Actor]
  * 2a2. [Actor corrects input or cancels]
  * 2a3. [Flow returns to step 2 OR use case ends in failure]
* 3a. [External service or hardware unavailable]:
  * 3a1. [System retries connection up to threshold]
  * 3a2. [System alerts operator and transitions to safe holding state]
  * 3a3. [Use case terminates; Minimal Guarantee preserved]
```

## Step-by-Step Workflow

1. **Clarify Intent and Altitude**
   Identify the System Under Discussion, primary actor, and the target goal. Verify that the goal is at the "Sea-Level" (User Goal) unless the user explicitly requested a Kite or Fish level.

2. **Establish the Framing Boundaries**
   Identify preconditions (what must already be in place) and the explicit trigger event. Establish the minimal and success guarantees.

3. **Draft the Pure MSS**
   Write a 3 to 9 step narrative. Ensure every step uses active voice ("Actor does X", "System performs Y"). Strip out all conditional language ("if", "or", "verify whether").

4. **Run the Cockburn Stress Test**
   Walk through every numbered step of the MSS in sequence and interrogate:
   - What if input data is malformed, missing, or rejected?
   - What if communication or network link is lost at this exact instant?
   - What if a mechanical, physical, or sensor error occurs?
   - What if the human operator hesitates, times out, or aborts?
   - What if environmental conditions exceed operational limits?

5. **Formalize Extensions**
   Translate each stress-test scenario into an extension branch tied to the parent step number. Ensure every branch either recovers and returns to an MSS step or safely terminates.

## Common Gotchas

- **Putting "if/then" logic inside the MSS:** The MSS is solely the happy path. All conditional logic belongs in Extensions.
- **Combining Actor and System actions in a single step:** Keep them distinct to preserve the ping-pong interaction flow.
- **GUI-heavy descriptions:** Avoid writing "clicks button", "dropdown menu", or "enters text in text box". Focus on user intent and business data exchange ("Actor submits payment details").
- **Dangling extensions:** Never leave an extension without a resolution. Always specify whether it rejoins the MSS (and at which step) or terminates.