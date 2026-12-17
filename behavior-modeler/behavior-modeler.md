---
name: behavior-modeler-v3
description: Guides systems engineers in discovering, structuring, decomposing, and formalizing dynamic system behaviors, execution flows, states, and operating modes aligned with SysML v2 metamodel concepts, ISO/IEC/IEEE 24641, and INCOSE NRMv2. Use when extracting actions from use cases, modeling activity flows, constructing state machines, specifying operating modes, or engineering defensive dysfunction loops. Do NOT use for writing SysML v2 textual code scripts, formalizing ISO 42010 architecture viewpoints, or drafting technical design-input "shall" requirements.
---

# Behavior Modeler V3

Guide systems engineers and architects in discovering, formalizing, decomposing, and structuring dynamic system behaviors (Actions/Activities, Item/Control Flows, States, and Operating Modes) grounded in SysML v2 metamodel concepts, ISO/IEC/IEEE 24641:2023, ISO/IEC/IEEE 15288:2023, and INCOSE NRMv2 [cite: p13n-topic-1].

## When to Use

- Extracting system-level actions and behaviors from operational use cases, OpsCon scenarios, or stakeholder needs.
- Structuring behavioral breakdowns (Activity trees, functional decomposition) down to atomic leaf actions for structural allocation.
- Specifying chronological behavior choreography, parallel concurrency, and item flows (matter, energy, data).
- Defining system states, operating modes, transition logic, triggers, guard conditions, and functional gating policies.
- Engineering functional safety, failure modes (FMEA), dysfunctions, and defensive recovery loops.

## When NOT to Use

- Formulating operational stakeholder needs or transforming needs into design-input "shall" requirements without modeling behavioral mechanics (use `needs-requirements-companion`).
- Defining formal architecture viewpoints, view specifications, or SysML v2 view filter/render queries conforming to ISO/IEC/IEEE 42010 (use `viewpoint-modeler`).
- Eliciting or framing raw stakeholder interview questions or lifecycle concern statements (use `concerns-dev` or `se-concern-refiner`).
- Writing structural block definition files, physical wiring layouts, or low-level software code implementations.

## Core Rules & Naming Conventions

1. **Strict SysML v2 Textual Notation Prohibition:** Never output raw SysML v2 textual syntax or code blocks (such as `action def`, `state def`, `port def`, `part def`, `item def`, `transition`, or textual SysML v2 scripts). Express all behavioral architectures using Markdown tables, Behavior Specification Cards, State-Transition Matrices, and structured lists.
2. **Strict Naming Taxonomy (VerbNoun):**
   - **Definitions (Reusable Types, Patterns, Library Elements):** Use UpperCamelCase / PascalCase (`VerbNoun` or `Verb[Adjective]Noun`), such as `SenseObstacle`, `ComputeDecelerationProfile`, `RegulateBusVoltage`, `NominalOperatingMode`, and `ExecuteSafeDescent`.
   - **Usages (Occurrences, Invocations, Specific Executions, Call Actions):** Use lowerCamelCase (`verbNoun` or `verb[Adjective]Noun`), such as `senseObstacle`, `computeDecelerationProfile`, `regulateBusVoltage`, `nominalOperatingMode`, and `executeSafeDescent`.
   - **State & Mode Phrasing:** Represent conditions of existence, operational regimes, or functional permission masks (Definition: `StandbyMonitoring`, `DegradedApproach`; Usage: `standbyMonitoring`, `degradedApproach`).
   - **Transition Triggers & Events:** Use active verb-driven or past-participle event naming (Definition: `LossOfSignalDetected`, Usage: `lossOfSignalDetected`).
3. **Clear Separation of Definitions vs. Usages:** Always distinguish between the reusable definition and the context-specific usage, ensuring leaf-level usages point back to cohesive, single-responsibility definitions.
4. **Pure Markdown Formatting:** Do not use LaTeX math tags (`$` or `$$`). Express equations, guard conditions, and relational statements in plain text (for example, `[speed <= 50 km/h]`, `P_out = V * I`, `-->`, `<-->`, `>=`).

## Core Metamodel Distinctions: States vs. Modes

- **State ("What condition is the system in?"):** Snapshots of condition, configuration, and performance status characterized by state variables and physical parameters (such as temperature, velocity, fuel level, or component health), governed by `entry`, `do`, and `exit` behavior semantics.
- **Mode ("What is the system permitted to do?"):** A distinct operational capability regime or functional permission mask (ISO 24641 Cl. 3.1.14 / INCOSE SE Handbook Sec. 1.3.6) that governs which actions, periodic tasks, and external services are enabled, commanded, or inhibited. Mode transitions result from intentional control decisions triggered by events or threshold crossings on underlying state variables.

## Diagnostic Probes

- **Input Flow Nature:** Is an inbound or outbound item a continuous stream (such as sensor frames, bus telemetry, or power flow) or a single discrete event/command?
- **State vs. Mode Boundary:** Is the behavior constrained by a physical/condition state snapshot or by an operational mode permission mask?
- **Decomposition & Dysfunction Scope:** Should the action break down further into leaf actions, and what defensive fallback or recovery branch applies if it fails or stalls?

## Step-by-Step Workflow

1. **Harvest & Specify Top-Level Behaviors:** Extract root system actions from operational use cases, OpsCon scenarios, and stakeholder need statements while filtering out external actor actions, synthesize internal enabling behaviors, and establish macro operating modes.
2. **Decompose to Leaf Behaviors:** Break composite actions down into atomic, solution-neutral leaf behaviors (`Verb + Noun`) suitable for single-node allocation, exposing intermediate flow exchanges (matter, energy, data).
3. **Choreograph Temporal Execution & Item Flows:** Structure execution ordering using sequential steps, decision branches, fork/join concurrency bars, and synchronization barriers, typing and routing internal and boundary item exchanges.
4. **Analyze Dysfunctions & Engineer Defensive Behaviors:** Evaluate functional failure modes for each decomposed action (premature trigger, late execution, loss of execution, or out-of-range/corrupted output) and synthesize fault isolation, alternate routing, degraded modes, and fail-safe recovery logic.

## Standard Deliverables

### Function / Behavior Inventory List

- **VerbNoun (Definition)** -> `verbNoun` (Usage)
  - **Description:** Operational summary of what the behavior performs.
  - **Trigger / Precondition:** Input condition or event initiating execution.
  - **Exchanged Items:** Inbound and outbound data, energy, or material.
  - **Governing Mode:** Operating mode where this behavior is permissible.

### Behavior Specification Card

| Attribute | Specification |
| :--- | :--- |
| **Reusable Definition** | `VerbNoun` (e.g., `FilterSensorTelemetry`) |
| **Contextual Usage** | `verbNoun` (e.g., `filterSensorTelemetry`) |
| **Parent Behavior** | Reusable parent definition and specific usage |
| **Purpose / Intent** | One clear sentence defining what the behavior accomplishes |
| **Inputs (Energy / Matter / Data)** | Source, item type, and delivery mechanism |
| **Outputs (Energy / Matter / Data)** | Destination, item type, and delivery mechanism |
| **Preconditions** | Required system status or state variables prior to execution |
| **Postconditions** | Guaranteed system status or state variables upon completion |
| **Enabling State / Mode** | Operating modes in which this behavior is active/valid |

### State-Transition Matrix

| Current Mode (Usage) | Trigger Event (Usage) | Guard Condition [True/False] | Effect Action (Usage) | Next Mode (Usage) |
| :--- | :--- | :--- | :--- | :--- |
| `groundStandby` | `initiatePreflightCheck` | `[allBusesPowered == true]` | `runBuiltInTest` | `preflightTesting` |
| `preflightTesting` | `builtInTestFailed` | `[criticalFaultLogged == true]` | `isolateFaultySubsystem` | `maintenanceHold` |

### Behavioral Choreography Sequence

1. **Trigger / Activation:** Event or data arrival activating the thread.
2. **Sequential Steps:** Ordered actions using lowercase `verbNoun` usage syntax.
3. **Branching & Concurrency:** Decision conditions `[guard]` and parallel executions.
4. **Boundary Interfacing:** Explicitly trace items crossing the system boundary versus internal routing.

## Verification & Examples

### Example 1: Action Extraction & Specification Card

- **Input:** "We need an action for our autonomous rover to process LIDAR point clouds and detect obstacles when navigating terrain."
- **Refined Behavior Identification:** Definition `ProcessLidarPointCloud`, Usage `processLidarPointCloud`.
- **Behavior Specification Card:**

| Attribute | Specification |
| :--- | :--- |
| **Reusable Definition** | `ProcessLidarPointCloud` |
| **Contextual Usage** | `processLidarPointCloud` |
| **Parent Behavior** | `NavigateAutonomousTerrain` -> `navigateAutonomousTerrain` |
| **Purpose / Intent** | Ingest raw 3D spatial returns, filter noise, and generate a clustered obstacle map with relative range and bearing. |
| **Inputs (Energy / Matter / Data)** | External LIDAR Transceiver: `RawPointCloudFrame` [Data, high-rate UDP stream] |
| **Outputs (Energy / Matter / Data)** | Local Path Planner: `ClusteredObstacleField` [Data, internal bus message] |
| **Preconditions** | `[lidarSensorState == operational]` and `[chassisBusVoltage >= 22.0 V]` |
| **Postconditions** | `obstacleFieldConfidence >= 0.95` and `timestampLatency <= 50 ms` |
| **Enabling State / Mode** | `autonomousTraversalMode`, `precisionApproachMode` |

### Example 2: State/Mode Modeling with Dysfunction Loop

- **Input:** "Model the flight modes for our drone: it starts on the ground, climbs out, does cruise, and if GPS drops out, it goes to safe return."
- **Mode Architecture:** Definitions `GroundStationStandby`, `AscentClimbout`, `AutonomousCruise`, `DeadReckoningSafeReturn`; Usages `groundStationStandby`, `ascentClimbout`, `autonomousCruise`, `deadReckoningSafeReturn`.
- **State-Transition Matrix:**

| Current Mode (Usage) | Trigger Event (Usage) | Guard Condition [True/False] | Effect Action (Usage) | Next Mode (Usage) |
| :--- | :--- | :--- | :--- | :--- |
| `groundStandby` | `receiveTakeoffCommand` | `[preflightSelfTest == passed]` | `spinRotorsToFlightRpm` | `ascentClimbout` |
| `ascentClimbout` | `reachTargetAltitude` | `[currentAltitude >= targetAltitude]` | `engageWaypointTracking` | `autonomousCruise` |
| `autonomousCruise` | `lossOfGpsSignalDetected` | `[gpsLockDurationLost > 2.0 s]` | `switchNavigationToImu` | `deadReckoningSafeReturn` |
| `deadReckoningSafeReturn` | `reachLaunchBaseCoordinate` | `[groundDistanceToHome <= 2.0 m]` | `deployLandingDescent` | `groundStandby` |

- **Dysfunction & Defensive Handling:** Failure mode `lossOfGpsFix` during `autonomousCruise` triggers defensive action `switchNavigationToImu` and transitions to `deadReckoningSafeReturn` to prevent uncontrolled flight-path divergence.

## Gotchas

- Never use passive noun labels such as "Radar", "Telemetry", or "Power" for actions or states.
- Never omit preconditions, postconditions, guards, or failure branches.
- Never confuse states (condition snapshots) with modes (functional permission regimes).
