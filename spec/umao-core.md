# UMAO Core Specification — Version 1.0

---

## Abstract

UMAO (Unified Multi-Agent Orchestration) defines a coordination model for composing autonomous agents into structured, deterministic workflows. This specification normatively defines the primitive contracts, graph intermediate representation (IR), state model, security invariants, and conformance requirements for UMAO version 1.0.

UMAO separates concerns into three distinct layers: a **Primitive Kernel** (this specification), a **Behavior Layer** (planner and executor implementations), and a **Transport Layer** (message routing). This document covers only the Primitive Kernel and the contracts that conforming implementations MUST satisfy.

---

## Status of This Document

This document is the normative specification for UMAO Core, version 1.0. It is intended for implementors building UMAO-conformant coordination runtimes, planners, executors, and tooling.

The key words defined in Section 2.1 apply throughout this document.

---

## Table of Contents

1. [Overview](#1-overview)
2. [Notations and Terminology](#2-notations-and-terminology)
   - 2.1 [Notational Conventions](#21-notational-conventions)
   - 2.2 [Terminology](#22-terminology)
3. [Coordination Primitives (Normative)](#3-coordination-primitives-normative)
   - 3.1 [Select](#31-select)
   - 3.2 [Delegate](#32-delegate)
   - 3.3 [Aggregate](#33-aggregate)
   - 3.4 [Monitor](#34-monitor)
   - 3.5 [FlowControl](#35-flowcontrol)
     - 3.5.1 [SchedulingPolicy](#351-schedulingpolicy)
     - 3.5.2 [ReactionPolicy](#352-reactionpolicy)
   - 3.6 [Human-in-the-Loop and External Control (Composition Pattern)](#36-human-in-the-loop-and-external-control-composition-pattern)
4. [Primitive Authoring Boundaries](#4-primitive-authoring-boundaries)
   - 4.1 [Two-Phase Graph Model](#41-two-phase-graph-model)
   - 4.2 [Planner Input Modes](#42-planner-input-modes)
   - 4.3 [Delegate Executable Forms](#43-delegate-executable-forms)
5. [Graph IR Format](#5-graph-ir-format)
   - 5.1 [Required Metadata](#51-required-metadata)
   - 5.2 [Node Structure](#52-node-structure)
   - 5.3 [Edge Structure](#53-edge-structure)
   - 5.4 [Guard Conditions](#54-guard-conditions)
6. [State Model](#6-state-model)
   - 6.1 [Event Log (Source of Truth)](#61-event-log-source-of-truth)
   - 6.2 [Materialized State](#62-materialized-state)
   - 6.3 [Idempotency and Ordering](#63-idempotency-and-ordering)
   - 6.4 [Distributed Execution Profiles](#64-distributed-execution-profiles)
7. [Security Invariants](#7-security-invariants)
   - 7.1 [Patch Guard](#71-patch-guard)
   - 7.2 [Leader Authority](#72-leader-authority)
   - 7.3 [External Termination](#73-external-termination)
8. [Deterministic Defaults](#8-deterministic-defaults)
9. [Conformance](#9-conformance)
   - 9.1 [Conformance Levels](#91-conformance-levels)
   - 9.2 [UMAO Core Requirements](#92-umao-core-requirements)
   - 9.3 [UMAO Full Requirements](#93-umao-full-requirements)
   - 9.4 [Optional Behaviors](#94-optional-behaviors)
10. [Privacy and Security Considerations](#10-privacy-and-security-considerations)
11. [Compatibility Policy](#11-compatibility-policy)
- [Appendix A: JSON Schema References](#appendix-a-json-schema-references)
- [Appendix B: Example Graphs](#appendix-b-example-graphs)
- [Appendix C: Acknowledgments](#appendix-c-acknowledgments)

---

## 1. Overview

UMAO is a coordination model for multi-agent systems. It defines five primitive operations — **Select**, **Delegate**, **Aggregate**, **Monitor**, and **FlowControl** — that together allow planners to compose agents into directed acyclic or cyclic coordination graphs. Human-in-the-loop and external control patterns are achieved through composition of these primitives (see Section 3.6).

The design philosophy of UMAO is grounded in three locked principles:

1. **Primitives over frameworks.** UMAO defines a minimal set of composable primitives rather than a monolithic orchestration framework. Complex behaviors emerge from composition of these primitives.

2. **Determinism by default.** In the absence of explicit policy, UMAO imposes deterministic, reproducible behavior: fixed selection order, no spontaneous parallelism, no ambient state mutations.

3. **Graph IR as the contract boundary.** The Graph IR is the sole artifact exchanged between the planner layer and the execution layer. The planner MUST produce a valid, complete graph before execution begins. The executor MUST NOT modify graph structure during execution.

UMAO distinguishes between two execution contexts:

- **Planning Phase**: The planner constructs the Graph IR, assigns agents to nodes, sets guard conditions and flow policies, and seals the graph.
- **Execution Phase**: The executor traverses the sealed graph, dispatching work to agents according to the primitive contracts defined in this specification.

These two phases MUST be strictly separated. No primitive contract may be fulfilled by modifying graph structure at runtime.

---

## 2. Notations and Terminology

### 2.1 Notational Conventions

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) and [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174).

When these words appear in lowercase in this document, they carry their natural-language meaning and are not normative.

JSON examples throughout this document are illustrative. Unless explicitly stated, JSON keys are case-sensitive. JSON field ordering is not significant.

### 2.2 Terminology

**Agent**
An autonomous computational unit that accepts a task, performs some work (which may include calling tools, querying models, or invoking other agents), and produces a result. An agent is identified by a stable URI or name within a coordination graph.

**Coordinator**
The runtime process responsible for driving execution of a UMAO graph. The coordinator holds leader authority, maintains the event log, and dispatches work to agents.

**Graph IR**
The intermediate representation of a UMAO coordination graph. The Graph IR is a JSON document conforming to the structure defined in Section 5.

**Node**
A unit of work within the Graph IR. Each node is assigned a primitive type and, when applicable, an agent binding. Nodes have stable identifiers within the scope of a single graph execution.

**Edge**
A directed dependency between two nodes in the Graph IR. Edges MAY carry guard conditions.

**Primitive**
One of the five normative operation types defined in Section 3: Select, Delegate, Aggregate, Monitor, or FlowControl.

**Task**
A discrete unit of work assigned to a single agent at a single node during execution. A task has a lifecycle: `pending → dispatched → running → (completed | failed | cancelled)`.

**Event Log**
The append-only, ordered sequence of state transitions that constitutes the authoritative source of truth for a graph execution. See Section 6.1.

**Materialized State**
A read-only projection of the event log that represents the current observable state of the graph execution. See Section 6.2.

**Planner**
The component responsible for constructing the Graph IR. The planner operates in the Planning Phase and produces a sealed graph. The planner MAY be an LLM-backed system, a rules engine, a human-authored workflow, or any combination thereof.

**Executor**
The component responsible for traversing the Graph IR and dispatching work during the Execution Phase.

**Guard Condition**
A predicate evaluated on materialized state that gates traversal of an edge or activation of a node. See Section 5.4.

**FlowPolicy**
A structured policy object attached to a FlowControl node that governs branching and joining behavior.

**Control Authority**
The exclusive right to mutate the event log and dispatch tasks. Exactly one coordinator holds control authority at any given time. See Section 7.2.

**Idempotency Key**
A stable, deterministic identifier derived from a node ID and a logical attempt sequence number, used to deduplicate task dispatch. See Section 6.3.

**spec_version**
The required metadata field identifying the UMAO specification version this graph was authored against. The value for graphs conforming to this specification MUST be `"umao-1.0"`.

---

## 3. Coordination Primitives (Normative)

This section defines the normative contracts for each UMAO primitive. All coordination behavior in a UMAO graph MUST be expressible as a composition of these five primitives.

Implementations MUST NOT introduce additional primitive types. Custom behavior MUST be encoded as agent logic within an existing primitive, or expressed through composition of primitives within the graph.

### 3.1 Select

**Purpose.** The Select primitive queries an agent registry or candidate pool and returns a set of agents matching specified capabilities or criteria. The selected agents are made available to downstream Delegate nodes.

**Contract:**

- A Select node MUST declare the selection criteria in its configuration (e.g., via `traits` in the CFB wire format or `input_mapping` in the normative format).
- The coordinator MUST resolve the selection criteria against the available agent registry and produce a `selected_agents` output containing at least one agent identifier.
- If no agents match the criteria, the coordinator MUST terminate the graph with a `select_no_match` error.
- A Select node MUST NOT have an agent binding. It is a structural primitive that queries the registry, not an agent invocation.
- The output of a Select node (`selected_agents`) MUST be an ordered array of agent identifiers that downstream Delegate nodes can reference.

**Note on branch routing.** Data-driven branch routing (choosing one of N downstream paths based on a condition) is an **edge-level** concern in UMAO, not a Select concern. Branch routing is achieved via **guard conditions** on edges (Section 5.4) combined with **conditional edge evaluation** by the coordinator. Any node type may have guarded outgoing edges. See Section 5.3 for the `conditional` edge kind and Section 5.4 for the guard condition language.

**JSON Example (CFB wire format):**

```json
{
  "fb_id": "SELECT_AGENTS",
  "cfb_type": "Select",
  "ports": {
    "inputs": ["task_spec"],
    "outputs": ["selected_agents"]
  },
  "guard": { "timeout_ms": 5000 },
  "traits": { "required_capabilities": "summarization,analysis" }
}
```

### 3.2 Delegate

**Purpose.** The Delegate primitive dispatches a task to a single agent and awaits its result before activating downstream nodes.

**Contract:**

- A Delegate node MUST have exactly one agent binding, expressed as either a resolvable agent name or a concrete endpoint URI. See Section 4.3 for executable forms.
- The coordinator MUST dispatch the task to the bound agent using the task schema described in Section 5.2.
- The coordinator MUST wait for the agent to produce a terminal result (`completed` or `failed`) before evaluating outgoing edges.
- If the agent returns `failed` and no `on_failure` edge is declared, the coordinator MUST propagate the failure and halt graph execution.
- If an `on_failure` edge is declared, the coordinator MUST activate that edge instead of halting.
- A Delegate node MAY declare retry behavior within the FlowPolicy attached to the node. Retry semantics are defined in Section 3.5.1.
- The agent MUST receive the task payload defined in the node's `input_mapping`. If no `input_mapping` is provided, the coordinator MUST pass the full current context object.

**JSON Example:**

```json
{
  "id": "summarize-document",
  "type": "delegate",
  "agent": "summarizer-agent",
  "input_mapping": { "document": "$.context.document_text" },
  "output_key": "summary",
  "edges": [
    { "to": "node-quality-check" },
    { "to": "node-error-handler", "on_failure": true }
  ]
}
```

### 3.3 Aggregate

**Purpose.** The Aggregate primitive collects results from multiple upstream branches and combines them according to a declared strategy before activating downstream nodes.

**Contract:**

- An Aggregate node is activated when all upstream nodes connected to it via `depends_on` edges have reached a terminal state (`completed` or `failed`). The topology of incoming edges is the primary readiness mechanism.
- An Aggregate node MAY additionally declare a `wait_for` field listing upstream node IDs. If present, `wait_for` MUST be consistent with the incoming edge topology. Implementations SHOULD validate this consistency at graph validation time.
- If any upstream node has reached `failed` and the Aggregate node's `fail_fast` policy is `true`, the coordinator MUST immediately mark the Aggregate node as `failed` and propagate the failure.
- If `fail_fast` is `false` (or absent), the coordinator MUST wait for all upstream nodes to reach a terminal state before evaluating the aggregation strategy.
- The coordinator MUST apply the declared aggregation strategy. Recognized strategies are:
  - `collect_only` — gather all upstream results into an array without transformation. This is the default strategy. The output preserves the raw inputs for downstream traceability.
  - `vote` — apply a voting or majority-consensus algorithm over the upstream results. The voting mechanism is implementation-defined.
  - `llm_synthesize` — delegate the merging to an LLM or agent that receives all upstream results and produces a synthesized output. When this strategy is used, the Aggregate node MAY have an agent binding.
  - Implementations MAY support additional strategies. Unknown strategy names MUST be rejected at validation time.
- An Aggregate node MUST NOT have an agent binding unless `llm_synthesize` (or another agent-backed strategy) is used.

**JSON Example (CFB wire format):**

```json
{
  "fb_id": "AGGREGATE_RESULTS",
  "cfb_type": "Aggregate",
  "ports": {
    "inputs": ["task_results_a", "task_results_b"],
    "outputs": ["aggregated_output", "aggregation_meta"]
  },
  "guard": { "timeout_ms": 60000 },
  "traits": { "strategy": "collect_only", "min_responses": "2" }
}
```

### 3.4 Monitor

**Purpose.** The Monitor primitive observes coordination state and emits structured anomaly events when conditions of interest are detected. Monitor is a read-only observer — it MUST NOT mutate graph structure or task payloads.

UMAO defines two monitoring modes. A conforming implementation MUST support at least one; implementations SHOULD support both.

**Mode 1: Structural Detectors (Runtime Anchors).**

Structural detectors are built-in heuristics that observe the coordination runtime itself — execution failures, input-required states, loop pressure (approaching max iterations), budget pressure (approaching cost limits), and content quality signals. These detectors are always-on and do not require user configuration. A Monitor node operating in structural detector mode:

- MUST evaluate its detector set after each node completion or failure in the graph.
- MUST emit a structured `AnomalyEvent` (see `schemas/primitive-contracts.schema.json`) when a detector fires, or `null` when no anomaly is detected.
- MAY be configured as a **runtime anchor** (`traits.anchor = "true"`) that is automatically injected by the normalization layer and runs after every non-anchor node completes.

**Mode 2: Watch Conditions (User-Defined).**

Watch conditions are user-declared predicates evaluated against materialized state. A Monitor node operating in watch condition mode:

- MUST declare at least one watch condition via the `watch` field (or equivalent `traits` configuration).
- MUST evaluate watch conditions after each event is appended to the event log.
- When a watch condition evaluates to `true`, the coordinator MUST activate the corresponding outgoing edge or emit the declared event.
- A Monitor node MAY specify a `timeout` after which it activates a designated `on_timeout` edge if no watch condition has fired.
- Each watch condition MAY fire at most once per Monitor activation cycle unless the `repeating` flag is set to `true`.

**Common rules (both modes):**

- Monitor nodes MUST NOT mutate graph structure or task payloads. They are read-only observers.
- A Monitor node MAY be configured to emit events without activating downstream nodes, using the `emit_only` flag.
- The output envelope of a Monitor node MUST conform to the `MonitorOutput` schema: `{ "anomaly_event": null | AnomalyEvent }`.

**JSON Example (CFB wire format, structural detector mode):**

```json
{
  "fb_id": "ANCHOR_MONITOR",
  "cfb_type": "Monitor",
  "ports": {
    "inputs": ["observations", "coordination_state"],
    "outputs": ["anomaly_event"]
  },
  "guard": { "timeout_ms": 120000 },
  "traits": {
    "anchor": "true",
    "observe_nodes": "[\"DELEGATE_RESEARCH\",\"DELEGATE_SYNTHESIS\"]",
    "anomaly_threshold_budget_usd": "0.20",
    "anomaly_threshold_latency_ms": "25000"
  }
}
```

### 3.5 FlowControl

**Purpose.** The FlowControl primitive governs graph traversal policy. It has two complementary roles: **scheduling policy** (concurrency, retry, join behavior) and **reaction policy** (anomaly-driven routing). A FlowControl node MAY carry either or both policy surfaces.

**Contract:**

- A FlowControl node MUST carry at least one policy surface: a `scheduling_policy` (Section 3.5.1), a `reaction_policy` (Section 3.5.2), or both.
- A FlowControl node MAY be positioned before a set of parallel Delegate nodes to govern their concurrency via `scheduling_policy`.
- A FlowControl node MAY be configured as a **runtime anchor** (`traits.anchor = "true"`) that receives anomaly events from an upstream Monitor node and routes execution via `reaction_policy`.
- The coordinator MUST enforce all constraints declared in the attached policies.
- A FlowControl node MUST NOT have an agent binding.
- A FlowControl node MUST produce a `FlowControlOutput` envelope containing a `next_coord_action` with one of: `forward`, `loop`, `branch`, `escalate`, or `patch`.

#### 3.5.1 SchedulingPolicy

A SchedulingPolicy governs how downstream work is dispatched — concurrency limits, retry behavior, join conditions, and timeouts.

| Field | Type | Required | Description |
|---|---|---|---|
| `max_parallel` | integer ≥ 1 | OPTIONAL | Maximum number of downstream Delegate nodes that MAY execute concurrently. Default: unbounded. |
| `retry` | RetrySpec | OPTIONAL | Retry policy for failed downstream tasks. |
| `timeout` | ISO 8601 duration | OPTIONAL | Maximum wall-clock time for all downstream tasks to complete. |
| `on_timeout` | node ID | OPTIONAL | Node to activate if timeout is reached before all tasks complete. |
| `join_mode` | `"all"` \| `"any"` \| `"quorum"` | OPTIONAL | Join condition. `"all"` requires all tasks complete. `"any"` requires at least one. `"quorum"` requires a fraction specified in `quorum_fraction`. Default: `"all"`. |
| `quorum_fraction` | float (0, 1] | OPTIONAL | Required when `join_mode` is `"quorum"`. |
| `fail_fast` | boolean | OPTIONAL | If `true`, fail the FlowControl node immediately when any downstream task fails. Default: `false`. |
| `allow_cycles` | boolean | OPTIONAL | If `true`, permits cyclic edges through this FlowControl node. Default: `false`. |

**RetrySpec:**

| Field | Type | Required | Description |
|---|---|---|---|
| `max_attempts` | integer ≥ 1 | REQUIRED | Maximum number of total attempts (including the first). |
| `backoff` | `"none"` \| `"linear"` \| `"exponential"` | OPTIONAL | Backoff strategy. Default: `"none"`. |
| `initial_delay` | ISO 8601 duration | OPTIONAL | Initial delay before first retry. Default: `"PT0S"`. |
| `max_delay` | ISO 8601 duration | OPTIONAL | Cap on delay between retries. |
| `retryable_errors` | array of error codes | OPTIONAL | If provided, only errors whose code appears in this list are retried. All other errors propagate immediately. |

#### 3.5.2 ReactionPolicy

A ReactionPolicy governs how the FlowControl node routes execution in response to anomaly events from upstream Monitor nodes and coordination state changes (e.g., input-required pauses). This policy surface corresponds to the `flow-policy.schema.json` schema.

| Field | Type | Required | Description |
|---|---|---|---|
| `input_required` | action string | OPTIONAL | Action to take when the coordination session enters an input-required (paused) state. One of: `"escalate"`, `"forward"`, `"loop"`, `"branch"`. Default: `"escalate"`. |
| `anomaly_policies` | array of AnomalyPolicy | OPTIONAL | Ordered list of anomaly routing rules. Rules are evaluated in array order; the first matching rule wins. |
| `default_anomaly_action` | action string | OPTIONAL | Fallback action when an anomaly is detected but no rule matches. Default: `"escalate"`. |
| `no_anomaly_action` | action string | OPTIONAL | Action when no anomaly is detected. Default: `"forward"`. |

**AnomalyPolicy** rules match against `AnomalyEvent` fields:

| Field | Type | Description |
|---|---|---|
| `match` | AnomalyMatch | Match criteria (kind, kind_prefix, severity_gte, confidence_gte, topic). All specified fields must match. Empty match = match all. |
| `action` | action string | The coordination action to emit. |
| `target` | node ID | Target node for `loop` or `branch` actions. |
| `max_loops` | integer ≥ 1 | Maximum loop iterations for `loop` actions. |
| `reason_template` | string | Template for the `CoordAction.reason` field. |

**JSON Example (CFB wire format, scheduling policy):**

```json
{
  "fb_id": "FAN_OUT_ANALYSIS",
  "cfb_type": "FlowControl",
  "ports": {
    "inputs": ["coordination_state"],
    "outputs": ["next_coord_action"]
  },
  "guard": { "timeout_ms": 600000 },
  "traits": {
    "max_parallel": "3",
    "join_mode": "all",
    "allow_cycles": "false"
  }
}
```

**JSON Example (CFB wire format, reaction policy as runtime anchor):**

```json
{
  "fb_id": "ANCHOR_FLOW_CONTROL",
  "cfb_type": "FlowControl",
  "ports": {
    "inputs": ["anomaly_event", "aggregate_result", "coordination_state"],
    "outputs": ["next_coord_action"]
  },
  "guard": { "timeout_ms": 5000 },
  "traits": {
    "anchor": "true",
    "rules": "{\"input_required\":\"escalate\",\"anomaly_policies\":[{\"match\":{\"severity_gte\":\"high\"},\"action\":\"loop\",\"target\":\"DELEGATE_RESEARCH\",\"max_loops\":2}],\"default_anomaly_action\":\"escalate\",\"no_anomaly_action\":\"forward\"}"
  }
}
```

### 3.6 Human-in-the-Loop and External Control (Composition Pattern)

UMAO does not define a dedicated primitive for external control signals or human-in-the-loop (HiL) interactions. Instead, HiL is achieved through composition of existing primitives, consistent with UMAO's design principle that "complex behaviors emerge from composition of primitives" (Section 1).

**Composition mechanism.** The HiL pattern composes two existing capabilities:

1. **Delegate with `input_required` outcome.** When an agent bound to a Delegate node requires additional input from a human or external system, it returns an `input_required` result containing an `agent_question`, a `continuation_id`, and optional `partial_data`. The coordinator suspends execution at that node and surfaces the question to the external actor.

2. **FlowControl with `escalate` action.** When a FlowControl node's reaction policy detects an `input_required` state (via the `input_required` field in `ReactionPolicy`), it emits an `escalate` action. The coordinator suspends execution and waits for external input before resuming.

**Resume.** When the external actor provides a response, the coordinator resumes execution from the paused state, injecting the response into the waiting node and continuing graph traversal.

**External termination.** Any authorized external actor MAY terminate a graph execution at any time by delivering a termination signal to the coordinator. This is handled via the `ExecutionHooks` interface (implementation-defined) rather than a graph primitive. See Section 7.3 for termination invariants.

**Why not a dedicated primitive?** A dedicated "External Control Signal" primitive would duplicate capabilities already available through Delegate (agent returning `input_required`) and FlowControl (reaction policy with `escalate`). Adding a sixth primitive increases the surface area without adding expressive power, and violates UMAO's minimality principle. The composition approach is both simpler and more flexible — any Delegate node can become a HiL gate without changing the graph topology.

**Example composition.** See `primer/design-patterns.md` Section 10 (Human-in-the-Loop) for a complete worked example showing the Delegate + FlowControl composition pattern.

---

## 4. Primitive Authoring Boundaries

This section defines the boundaries between the planner and executor roles, the graph lifecycle model, and the forms in which agent bindings may be expressed.

### 4.1 Two-Phase Graph Model

UMAO strictly separates graph authoring (Planning Phase) from graph execution (Execution Phase).

**Planning Phase:**

- The planner MUST construct the complete Graph IR before handing it to the executor.
- The planner MUST assign primitive types to all nodes.
- The planner MUST bind agents to all Delegate nodes using one of the executable forms defined in Section 4.3.
- The planner MUST declare all edges, guard conditions, and flow policies.
- The planner MUST seal the graph by setting `"sealed": true` in the graph metadata. A graph that is not sealed MUST NOT be accepted for execution by a conforming executor.
- The planner MAY produce the graph interactively (e.g., through multiple rounds of user interaction) but MUST finalize it as a single coherent artifact before execution begins.

**Execution Phase:**

- The executor MUST NOT modify node types, agent bindings, edges, or guard conditions during execution.
- The executor MUST NOT add or remove nodes during execution.
- The executor MUST NOT re-plan mid-execution. If replanning is required, the executor MUST halt the current graph, produce a new Graph IR, seal it, and begin a new execution.
- The executor MUST treat the sealed Graph IR as immutable for the lifetime of the execution.

The strict separation of these two phases is a security and determinism invariant. Implementations that allow mid-execution graph mutation are not conformant with this specification.

### 4.2 Planner Input Modes

A UMAO planner MAY operate in one of the following input modes. These modes describe how the planner receives its inputs and are not mutually exclusive in practice; a planner MAY support multiple modes.

**Direct Specification Mode.**
The graph is authored directly by a human or upstream system, expressed as a complete JSON document conforming to the Graph IR schema. The planner's role is minimal: it MAY validate the graph and perform agent resolution.

**Instruction-Driven Mode.**
The planner receives a high-level natural-language or structured instruction and synthesizes the Graph IR. The instruction MAY be a task description, a goal statement, or a workflow template. The planner MUST produce a complete, sealed Graph IR regardless of how the instruction is expressed.

**Template Expansion Mode.**
The planner receives a parameterized graph template and a set of input parameters. The planner MUST expand the template into a concrete Graph IR, resolving all parameters, before sealing the graph.

**Roster-Constrained Mode.**
The planner receives a roster of available agents as a constraint. The planner MUST only bind agents from the provided roster to Delegate nodes. Binding an agent not present in the roster is a planning error and MUST be rejected before execution.

In all modes, the output of the planner MUST be a valid, sealed Graph IR. Input mode affects only how the graph is produced, not what the graph must contain.

### 4.3 Delegate Executable Forms

A Delegate node's `agent` field MUST be expressed in one of the following forms:

**Named Agent Form.**
The `agent` field is a string identifier that the coordinator resolves against a service directory or registry at dispatch time.

```json
{ "agent": "summarizer-agent" }
```

The coordinator MUST resolve this name to a concrete endpoint before dispatching the task. If resolution fails, the coordinator MUST fail the node with a `agent_not_found` error.

**Endpoint URI Form.**
The `agent` field is a fully-qualified URI pointing directly to the agent's task endpoint.

```json
{ "agent": "https://agents.example.org/summarizer/tasks" }
```

The coordinator MUST dispatch the task directly to this URI without performing name resolution.

**Qualified Name Form.**
The `agent` field is a qualified name of the form `<namespace>/<name>`, where the namespace scopes resolution to a specific registry partition or deployment environment.

```json
{ "agent": "production/summarizer-agent" }
```

The coordinator MUST scope name resolution to the specified namespace.

**Inline Specification Form (OPTIONAL).**
The `agent` field MAY be an object containing an inline agent specification, for use in testing and lightweight deployments. The exact schema of the inline specification is implementation-defined and outside the scope of this specification.

In all forms, the coordinator MUST NOT assume a specific transport protocol beyond what is declared by the URI scheme or the resolved endpoint metadata.

---

## 5. Graph IR Format

The Graph IR is the normative data contract between the planner and the executor. This section defines its required structure.

### 5.1 Required Metadata

Every Graph IR document MUST contain a top-level `metadata` object with the following fields:

| Field | Type | Required | Description |
|---|---|---|---|
| `spec_version` | string | REQUIRED | MUST be `"umao-1.0"` for documents conforming to this specification. |
| `graph_id` | string | REQUIRED | A stable, globally unique identifier for this graph definition. MUST be a UUID v4 or a URI. |
| `execution_id` | string | OPTIONAL | A unique identifier for this specific execution of the graph. If absent, the coordinator MUST assign one before beginning execution. |
| `sealed` | boolean | REQUIRED | MUST be `true`. A conforming executor MUST reject any graph where this field is absent or `false`. |
| `created_at` | string | RECOMMENDED | ISO 8601 timestamp of when the graph was authored. |
| `description` | string | OPTIONAL | Human-readable description of the graph's purpose. |
| `schema_extensions` | object | OPTIONAL | Vendor-specific extension fields. Extension fields MUST be namespaced to avoid collision (e.g., `"org.example.myfield"`). |

**JSON Example:**

```json
{
  "metadata": {
    "spec_version": "umao-1.0",
    "graph_id": "550e8400-e29b-41d4-a716-446655440000",
    "execution_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    "sealed": true,
    "created_at": "2025-09-01T12:00:00Z",
    "description": "Document analysis and summarization workflow"
  }
}
```

### 5.2 Node Structure

Each entry in the `nodes` array MUST conform to the following structure:

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | string | REQUIRED | Unique identifier within this graph. MUST be stable and not change after sealing. |
| `type` | string | REQUIRED | One of: `"select"`, `"delegate"`, `"aggregate"`, `"monitor"`, `"flow_control"`. |
| `agent` | string or object | CONDITIONAL | REQUIRED for `"delegate"` nodes. MAY be present on `"aggregate"` nodes using `llm_synthesize` strategy. MUST NOT be present on `"select"` or `"flow_control"` nodes. |
| `input_mapping` | object | OPTIONAL | JSON path expressions mapping context fields to task input fields. |
| `output_key` | string | OPTIONAL | Key under which this node's output is stored in materialized state. |
| `edges` | array | REQUIRED | Array of edge objects. See Section 5.3. |
| `flow_policy` | FlowPolicySpec | CONDITIONAL | REQUIRED for `"flow_control"` nodes. |
| `wait_for` | array of node IDs | OPTIONAL | OPTIONAL for `"aggregate"` nodes (readiness is primarily determined by incoming `depends_on` edges; if present, `wait_for` MUST be consistent with edge topology). OPTIONAL for `"flow_control"` nodes acting as join points. |
| `watch` | array | CONDITIONAL | REQUIRED for `"monitor"` nodes operating in watch condition mode. OPTIONAL for structural detector mode. |
| `timeout` | ISO 8601 duration | OPTIONAL | Node-level timeout. |
| `on_timeout` | node ID | OPTIONAL | Node to activate on timeout. |
| `metadata` | object | OPTIONAL | Arbitrary node-level annotations. Not interpreted by the executor. |

### 5.3 Edge Structure

Each entry in a node's `edges` array MUST conform to the following structure:

| Field | Type | Required | Description |
|---|---|---|---|
| `to` | string | REQUIRED | ID of the target node. MUST refer to a node defined in the same Graph IR document. |
| `guard` | GuardCondition or `"default"` | OPTIONAL | Guard condition controlling edge traversal. See Section 5.4. |
| `on_failure` | boolean | OPTIONAL | If `true`, this edge is activated only when the source node produces a failure result. At most one `on_failure` edge MAY be declared per node. |
| `kind` | string | OPTIONAL | Edge semantic type for the CFB wire format: `"depends_on"`, `"parallel"`, `"fallback"`, or `"conditional"`. See Section 5.3.1. |
| `label` | string | OPTIONAL | Human-readable label for documentation or visualization. Not interpreted by the executor. |

The coordinator MUST NOT traverse an edge whose guard condition evaluates to `false`.

Edges MUST NOT form cycles unless the `flow_policy` on an enclosing `"flow_control"` node explicitly enables looping via `"allow_cycles": true`. A graph with cycles and no explicit loop policy MUST be rejected by a conforming executor at validation time.

### 5.4 Guard Conditions

A guard condition is a predicate evaluated against materialized state. Guard conditions MUST be expressed as a structured object. String literals (such as `"default"`) are treated as special keywords, not evaluated predicates.

**Comparison Operators:**

| Operator | Description |
|---|---|
| `"eq"` | Equal (strict equality) |
| `"neq"` | Not equal |
| `"gt"` | Greater than (numeric) |
| `"gte"` | Greater than or equal (numeric) |
| `"lt"` | Less than (numeric) |
| `"lte"` | Less than or equal (numeric) |
| `"in"` | Value is in the provided array |
| `"not_in"` | Value is not in the provided array |
| `"exists"` | Field exists in materialized state |
| `"not_exists"` | Field does not exist in materialized state |
| `"matches"` | Value matches the provided regular expression string |

**Boolean Combinators:**

Guard conditions MAY be combined using `"all"` (logical AND) or `"any"` (logical OR):

```json
{
  "all": [
    { "path": "$.result.confidence", "gte": 0.8 },
    { "path": "$.result.language", "eq": "en" }
  ]
}
```

**Path Expressions:**

The `path` field in a guard condition MUST be a JSONPath expression evaluated against the current materialized state object. The root of the materialized state is `$`.

A conforming coordinator MUST support the following JSONPath features:
- Root operator `$`
- Child operator `.`
- Recursive descent `..`
- Subscript operator `[]` with string and integer indices
- Wildcard `*`

**JSON Example:**

```json
{
  "path": "$.nodes.summarize-document.output.summary",
  "exists": true
}
```

```json
{
  "any": [
    { "path": "$.context.priority", "eq": "high" },
    { "path": "$.context.escalated", "eq": true }
  ]
}
```

---

## 6. State Model

### 6.1 Event Log (Source of Truth)

The event log is the authoritative record of all state transitions in a graph execution. It is the only source of truth.

The following normative rules apply:

- The event log MUST be append-only. Once an event is appended, it MUST NOT be modified or deleted.
- Each event MUST carry a monotonically increasing sequence number, assigned by the coordinator at the time of append.
- Each event MUST carry a stable `event_id` (a UUID v4 or equivalent unique identifier).
- Each event MUST carry an `event_type` field. The following event types are defined by this specification:

| Event Type | Description |
|---|---|
| `graph.started` | The graph execution has begun. Carries the full Graph IR as payload. |
| `node.activated` | A node has been activated and is ready for dispatch. |
| `task.dispatched` | A task has been dispatched to an agent. Carries the idempotency key and task payload. |
| `task.result_received` | The agent has returned a result. Carries the result payload. |
| `node.completed` | A node has reached a terminal completed state. |
| `node.failed` | A node has reached a terminal failed state. Carries the error payload. |
| `node.skipped` | A node was not activated because no incoming guard condition evaluated to `true`. |
| `edge.traversed` | An edge was traversed. Carries source and target node IDs. |
| `input.received` | A Delegate node received external input after an `input_required` suspension, enabling execution to resume. |
| `graph.completed` | All terminal nodes have completed. The graph execution is finished. |
| `graph.failed` | The graph has halted due to an unrecoverable error. |

- Events of types not defined above MUST be namespaced using the `schema_extensions` convention (e.g., `"org.example.custom_event_type"`).
- The coordinator MUST make the event log queryable by sequence number and by event type.

### 6.2 Materialized State

Materialized state is a read-only, deterministic projection of the event log. It represents the current observable state of the graph execution and is used to evaluate guard conditions and flow policies.

The following rules apply:

- Materialized state MUST be derivable from the event log alone, without reference to external state.
- A conforming implementation MAY cache materialized state for performance, but MUST guarantee that cached state is consistent with the event log up to the most recently processed event.
- Materialized state MUST expose, at minimum:
  - The current lifecycle state of each node (`pending`, `activated`, `running`, `completed`, `failed`, `skipped`).
  - The output of each completed node, stored under the node's declared `output_key`.
  - All context values set during the execution, accessible via JSONPath from `$`.
  - Execution metrics: total events, total tasks dispatched, elapsed wall time.
- Materialized state MUST NOT be directly mutated by external actors. Only the coordinator MAY produce events that alter the projection.

### 6.3 Idempotency and Ordering

**Idempotency:**

- Every task dispatch MUST be associated with a unique idempotency key derived from the combination of the `execution_id`, the `node_id`, and a monotonically increasing attempt counter.
- The idempotency key MUST have the form: `<execution_id>/<node_id>/<attempt>` where `<attempt>` starts at `1` and increments by one for each retry.
- The coordinator MUST record the idempotency key in the `task.dispatched` event.
- If a coordinator crashes and restarts mid-execution, it MUST resume from the event log. It MUST NOT re-dispatch a task whose `task.dispatched` event is already present in the log, unless the corresponding `task.result_received` event is absent and a retry is warranted by the node's flow policy.
- Agent implementations that receive a task SHOULD use the idempotency key to detect and safely handle duplicate dispatches.

**Event Ordering:**

- The event log sequence number is the total order of events. Coordinators MUST process events in sequence number order.
- In a distributed coordinator configuration (see Section 6.4), only the current leader MUST append events. Followers MUST NOT append events.
- If two coordinators simultaneously believe they hold leader authority (split-brain), the resolution mechanism is implementation-defined, but the result MUST be a consistent, non-duplicated event log. The implementation MUST guarantee that at most one event log survives as authoritative.

**Causal Ordering:**

- The coordinator MUST NOT activate a node until all events corresponding to its declared `wait_for` nodes' completion have been appended to the event log.
- The coordinator MUST NOT traverse an edge until all guard conditions on that edge have been evaluated against materialized state that includes the source node's `node.completed` or `node.failed` event.

### 6.4 Distributed Execution Profiles

UMAO defines three distributed execution profiles. Implementations MAY declare support for one or more profiles.

**Profile 1: Single-Process.**
A single coordinator process manages the full event log and all task dispatch. No distribution mechanisms are required. This profile MUST be supported by all conforming implementations (it is the baseline).

**Profile 2: Leader–Follower.**
A primary coordinator holds exclusive leader authority and appends events. One or more followers replicate the event log for fault tolerance. In the event of leader failure, a new leader MUST be elected before execution resumes. The election mechanism is implementation-defined. The elected leader MUST NOT re-dispatch tasks already recorded in the event log unless retry conditions are met.

**Profile 3: Partitioned Execution.**
The graph is partitioned into sub-graphs, and each partition is executed by a separate coordinator. A root coordinator holds authority over the top-level graph and delegates sub-graph execution to child coordinators. Each child coordinator holds authority only over its assigned partition. The root coordinator MUST NOT dispatch tasks into a child coordinator's partition. Cross-partition communication MUST be modeled as Delegate nodes at partition boundaries, using the `input_required` outcome to synchronize across partitions.

Implementations supporting Profile 3 MUST also satisfy all requirements of Profile 2 within each partition.

---

## 7. Security Invariants

### 7.1 Patch Guard

- The sealed Graph IR MUST NOT be modified after execution begins.
- A conforming coordinator MUST reject any attempt to patch, overwrite, or replace the Graph IR during an active execution.
- If the Graph IR is stored externally (e.g., in a database or object store), the coordinator MUST verify integrity (e.g., via a cryptographic digest) before beginning execution and SHOULD re-verify at regular intervals during long-running executions.
- A coordinator that detects Graph IR tampering MUST halt the execution with a `graph_integrity_violation` error and MUST NOT continue dispatching tasks.

### 7.2 Leader Authority

- Exactly one coordinator MUST hold leader authority over a given graph execution at any point in time.
- Leader authority grants the exclusive right to append events to the event log and to dispatch tasks to agents.
- A coordinator that has lost leader authority (e.g., due to a re-election) MUST cease appending events and dispatching tasks immediately upon detecting the loss.
- Implementations using distributed consensus (e.g., Raft, Paxos, or equivalent) MUST ensure that leader transitions do not result in duplicate event log entries.
- Agents MUST NOT assume that the coordinator that dispatched a task is the same coordinator that will receive their result. Agents MUST route results to the coordinator that currently holds leader authority for the execution.
- The mechanism for determining which coordinator holds current leader authority is implementation-defined but MUST be discoverable by agents through a stable, well-known endpoint or service directory entry.

### 7.3 External Termination

- Any authorized external actor MAY terminate a graph execution at any time by delivering a termination signal to the coordinator.
- Upon receiving a termination signal, the coordinator MUST:
  1. Append a `graph.failed` event to the event log with `reason: "external_termination"`.
  2. Cancel all outstanding tasks by delivering cancellation messages to the relevant agents.
  3. Cease activating new nodes.
  4. Release all held resources.
- The coordinator MUST NOT resume a terminated execution. To re-run the workflow, a new execution MUST be started from the original sealed Graph IR.
- The authorization mechanism for termination signals is implementation-defined and outside the scope of this specification. Implementations SHOULD document their authorization model.

---

## 8. Deterministic Defaults

In the absence of explicit policy declarations, a conforming coordinator MUST apply the following deterministic defaults:

| Behavior | Default |
|---|---|
| Select with no matching agents | Halt with `select_no_match` error. |
| Aggregate strategy | `collect_only` (gather all results without transformation). |
| Aggregate `fail_fast` | `false` (wait for all upstream nodes, then evaluate). |
| FlowControl `max_parallel` | Unbounded (all eligible downstream nodes activated immediately). |
| FlowControl `join_mode` | `"all"` (wait for all downstream nodes). |
| RetrySpec `backoff` | `"none"` (no delay between retries). |
| RetrySpec `initial_delay` | `"PT0S"` (zero delay). |
| Delegate retry count | 0 (no retries; fail immediately). |
| Monitor `repeating` | `false` (each watch condition fires at most once). |
| FlowControl `input_required` action | `"escalate"` (surface to human/supervisor). |
| FlowControl `no_anomaly_action` | `"forward"` (continue execution). |
| Graph cycles | Not permitted (validator MUST reject cyclic graphs without explicit `allow_cycles` policy). |
| Task input when `input_mapping` absent | Full current context object passed as task payload. |
| Node `output_key` when absent | Output stored under the node's `id`. |

Implementations MUST NOT silently substitute alternative defaults. If an implementation wishes to use different defaults for a specific deployment, it MUST expose this as explicit configuration at the graph or execution level and MUST document the deviation.

---

## 9. Conformance

### 9.1 Conformance Levels

This specification defines two conformance levels:

**UMAO Core** is the minimum conformance level. An implementation claiming UMAO Core conformance MUST satisfy all normative requirements in Sections 3, 4, 5, 6, 7, and 8 of this specification.

**UMAO Full** extends Core conformance with additional requirements covering distributed execution, all three distributed profiles from Section 6.4, and the full conformance test suite defined in Section 9.3.

An implementation MUST clearly declare its conformance level in its documentation and MUST NOT claim a higher level than it satisfies.

### 9.2 UMAO Core Requirements

The following table enumerates the normative requirements for UMAO Core conformance. Each requirement is identified by a stable requirement ID.

| ID | Requirement |
|---|---|
| CORE-001 | The implementation MUST support all five primitive types: Select, Delegate, Aggregate, Monitor, FlowControl. |
| CORE-002 | The implementation MUST reject any Graph IR document where `spec_version` is absent or is not `"umao-1.0"`. |
| CORE-003 | The implementation MUST reject any Graph IR document where `sealed` is absent or `false`. |
| CORE-004 | The implementation MUST NOT modify graph structure during execution. |
| CORE-005 | The implementation MUST maintain an append-only event log with monotonically increasing sequence numbers. |
| CORE-006 | The implementation MUST compute materialized state exclusively from the event log. |
| CORE-007 | The implementation MUST assign idempotency keys to all task dispatches as specified in Section 6.3. |
| CORE-008 | The implementation MUST resolve Select agent queries against the available agent registry and return at least one matching agent, or fail with `select_no_match`. |
| CORE-009 | The implementation MUST NOT activate an Aggregate node until all upstream nodes connected via `depends_on` edges have reached a terminal state (subject to `fail_fast` policy). |
| CORE-010 | The implementation MUST enforce FlowPolicySpec constraints, including `max_parallel`, `join_mode`, `timeout`, and `retry`. |
| CORE-011 | The implementation MUST suspend execution when a Delegate node returns `input_required` and resume when external input is provided. |
| CORE-012 | The implementation MUST halt execution and append a `graph_integrity_violation` event upon detecting Graph IR tampering. |
| CORE-013 | The implementation MUST apply all deterministic defaults specified in Section 8 in the absence of explicit policy. |
| CORE-014 | The implementation MUST support all guard condition operators specified in Section 5.4. |
| CORE-015 | The implementation MUST reject cyclic graphs that do not declare `"allow_cycles": true` in a FlowControl node's policy. |

### 9.3 UMAO Full Requirements

In addition to all CORE requirements, UMAO Full conformance requires:

| ID | Requirement |
|---|---|
| FULL-001 | The implementation MUST support distributed Leader–Follower execution (Profile 2 from Section 6.4). |
| FULL-002 | The implementation MUST guarantee that leader transitions do not result in duplicate event log entries. |
| FULL-003 | The implementation MUST support Partitioned Execution (Profile 3) with correct cross-partition boundary modeling via Delegate nodes with `input_required` outcomes. |
| FULL-004 | The implementation MUST pass all conformance test cases enumerated below. |

**Conformance Test Cases:**

| Test ID | Description | Expected Outcome |
|---|---|---|
| TC-SELECT-01 | Select node with required capability "summarization"; registry contains one matching agent. | `selected_agents` output contains exactly that agent. |
| TC-SELECT-02 | Select node with required capability "nonexistent"; registry has no match. | Graph halts with `select_no_match` error. |
| TC-SELECT-03 | Select node with no required capabilities; registry contains three agents. | `selected_agents` output contains all three agents. |
| TC-DELEGATE-01 | Delegate node whose agent returns a successful result. | `task.result_received` and `node.completed` events appended. Downstream node activated. |
| TC-DELEGATE-02 | Delegate node whose agent returns failure, with no `on_failure` edge. | `node.failed` event appended. Graph halts. |
| TC-DELEGATE-03 | Delegate node whose agent returns failure, with `on_failure` edge declared. | `on_failure` edge traversed. Downstream error handler activated. |
| TC-DELEGATE-04 | Delegate node with `retry.max_attempts: 3`; agent fails on first two attempts, succeeds on third. | Three `task.dispatched` events. Third attempt produces `node.completed`. Idempotency keys are distinct. |
| TC-AGGREGATE-01 | Aggregate node with `wait_for: [A, B, C]` and `fail_fast: false`; all three complete successfully. | Aggregate activates only after all three `node.completed` events are in the log. |
| TC-AGGREGATE-02 | Aggregate node with `wait_for: [A, B, C]` and `fail_fast: true`; node B fails. | Aggregate immediately marks as failed after `node.failed` event for B. C's completion is ignored. |
| TC-MONITOR-01 | Monitor node with a watch condition on a numeric threshold; threshold is exceeded mid-execution. | Outgoing edge is activated at the event that causes the threshold to be exceeded. |
| TC-FLOWCONTROL-01 | FlowControl node with `max_parallel: 2` and three downstream Delegate nodes. | At most two Delegate tasks are active simultaneously. Third begins only after one completes. |
| TC-FLOWCONTROL-02 | FlowControl node with `join_mode: "any"` and three downstream Delegate nodes; first completes. | Join activates immediately after first completion. Other tasks are cancelled. |
| TC-HIL-01 | Delegate node whose agent returns `input_required` with agent_question and continuation_id. | Execution suspends. Status is `WaitingForInput`. |
| TC-HIL-02 | Resume from `WaitingForInput` with user answer. | Waiting node completes with user answer injected. Downstream nodes activate. |
| TC-IDEMPOTENCY-01 | Coordinator restarts mid-execution after `task.dispatched` but before `task.result_received`. | After restart, coordinator does not re-dispatch the task. It waits for the result. |
| TC-METADATA-01 | Graph IR with `spec_version: "umao-0.9"` submitted for execution. | Executor rejects the graph before execution begins. |
| TC-METADATA-02 | Graph IR with `sealed: false` submitted for execution. | Executor rejects the graph before execution begins. |
| TC-INTEGRITY-01 | Graph IR digest changes between validation and execution start. | Executor halts with `graph_integrity_violation` error. |

### 9.4 Optional Behaviors

The following behaviors are defined by this specification but are OPTIONAL. Implementations that support them MUST conform to the specified behavior; they MUST NOT implement these behaviors in incompatible ways.

- **Inline Agent Specification.** See Section 4.3. If implemented, the schema for inline specs MUST be documented.
- **Looping Graphs.** Support for `"allow_cycles": true` in FlowPolicySpec. If implemented, the implementation MUST document its cycle detection and termination conditions.
- **LLM Synthesize Aggregation.** Support for `"strategy": "llm_synthesize"` on Aggregate nodes with an agent binding.
- **Extended Event Types.** Custom event types under the `schema_extensions` namespace.
- **Profile 2 and Profile 3 distributed execution.** See Section 6.4.

---

## 10. Privacy and Security Considerations

**Task Payload Confidentiality.** Task payloads dispatched to agents MAY contain sensitive data. Implementations MUST document the transport security guarantees for task dispatch (e.g., TLS in transit). Implementations SHOULD support end-to-end encryption for task payloads when agents are deployed in untrusted environments.

**Event Log Sensitivity.** The event log contains task payloads, agent results, and execution metadata that may include sensitive information. Implementations MUST protect the event log from unauthorized read access. Implementations SHOULD support at-rest encryption for persisted event logs.

**Graph IR Integrity.** The Graph IR MUST be protected from unauthorized modification. Section 7.1 defines the runtime invariants. Implementations SHOULD use cryptographic signing or content-addressed storage for Graph IR artifacts.

**Resume Authorization.** When execution is suspended for human input (via `input_required` outcomes), implementations MUST document the authorization model for providing the resume input. Implementations SHOULD require resume requests to carry verifiable identity credentials (e.g., signed tokens).

**Agent Trust.** Agents are external processes. Implementations MUST NOT grant agents the ability to modify graph structure, access the event log directly, or impersonate the coordinator. The coordinator is the sole authority for graph state mutations.

**Input Validation.** Guard conditions evaluated against materialized state MUST be evaluated in a sandboxed context. Implementations MUST prevent guard condition expressions from executing arbitrary code or accessing resources outside the materialized state object.

**Least-Privilege Dispatch.** Coordinators SHOULD dispatch to agents with the minimum set of credentials and context required for the specific task. Global credentials SHOULD NOT be passed in task payloads.

**Audit Logging.** Implementations SHOULD maintain an audit log of all coordinator actions (task dispatch, signal receipt, leader elections) with timestamps and actor identities, separate from the event log.

---

## 11. Compatibility Policy

**Within Version 1.0.** Any update to this specification that does not change the value of `spec_version` MUST be backward compatible. It MAY add new OPTIONAL fields, new OPTIONAL behaviors, or clarify ambiguous normative language. It MUST NOT remove required fields, change the semantics of existing primitives, or alter the conformance requirements in a way that would cause currently-conformant implementations to become non-conformant.

**Breaking Changes.** Any change that would require existing valid Graph IR documents to be modified, or that would require conformant implementations to change their behavior for existing primitives, constitutes a breaking change. Breaking changes require a new `spec_version` value (e.g., `"umao-1.1"` or `"umao-2.0"`).

**Versioned Documents.** A graph document with `spec_version: "umao-1.0"` MUST be executed against a UMAO 1.0-conformant coordinator. Coordinators MAY support multiple spec versions simultaneously. If a coordinator does not support the `spec_version` declared in a graph document, it MUST reject the document with a clear version incompatibility error.

**Schema Extensions.** Extension fields under the `schema_extensions` namespace (see Section 5.1) are explicitly non-normative. Their presence or absence MUST NOT affect conformance. Future versions of this specification MAY promote extension fields to normative status; such promotion constitutes a new minor version at minimum.

**Deprecation.** Fields or behaviors deprecated in a future version of this specification will be clearly marked as DEPRECATED. Deprecated items remain normative until they are explicitly removed in a version with a new `spec_version`. Implementations MUST continue to support deprecated items until the version that removes them.

---

## Appendix A: JSON Schema References

The following JSON Schemas are informative complements to the normative text in this specification. In case of conflict, the normative text takes precedence.

### Graph IR Top-Level Schema

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "org.umao.coordination.graph-ir.v1.0",
  "title": "UMAO Graph IR",
  "type": "object",
  "required": ["metadata", "nodes"],
  "properties": {
    "metadata": {
      "type": "object",
      "required": ["spec_version", "graph_id", "sealed"],
      "properties": {
        "spec_version": { "type": "string", "const": "umao-1.0" },
        "graph_id":     { "type": "string" },
        "execution_id": { "type": "string" },
        "sealed":       { "type": "boolean", "const": true },
        "created_at":   { "type": "string", "format": "date-time" },
        "description":  { "type": "string" },
        "schema_extensions": { "type": "object" }
      },
      "additionalProperties": false
    },
    "nodes": {
      "type": "array",
      "items": { "$ref": "#/$defs/Node" },
      "minItems": 1
    }
  },
  "$defs": {
    "Node": {
      "type": "object",
      "required": ["id", "type", "edges"],
      "properties": {
        "id":            { "type": "string" },
        "type":          { "type": "string", "enum": ["select", "delegate", "aggregate", "monitor", "flow_control"] },
        "agent":         { "oneOf": [{ "type": "string" }, { "type": "object" }] },
        "input_mapping": { "type": "object" },
        "output_key":    { "type": "string" },
        "edges":         { "type": "array", "items": { "$ref": "#/$defs/Edge" } },
        "flow_policy":   { "$ref": "#/$defs/FlowPolicySpec" },
        "wait_for":      { "type": "array", "items": { "type": "string" } },
        "watch":         { "type": "array" },
        "accepts":       { "type": "array", "items": { "type": "string" } },
        "timeout":       { "type": "string" },
        "on_timeout":    { "type": "string" },
        "metadata":      { "type": "object" }
      }
    },
    "Edge": {
      "type": "object",
      "required": ["to"],
      "properties": {
        "to":         { "type": "string" },
        "guard":      { "oneOf": [{ "$ref": "#/$defs/GuardCondition" }, { "type": "string", "const": "default" }] },
        "on_failure": { "type": "boolean" },
        "signal":     { "type": "string" },
        "label":      { "type": "string" }
      }
    },
    "GuardCondition": {
      "type": "object",
      "oneOf": [
        { "required": ["path"],
          "properties": {
            "path": { "type": "string" },
            "eq":   {},
            "neq":  {},
            "gt":   { "type": "number" },
            "gte":  { "type": "number" },
            "lt":   { "type": "number" },
            "lte":  { "type": "number" },
            "in":   { "type": "array" },
            "not_in": { "type": "array" },
            "exists": { "type": "boolean" },
            "not_exists": { "type": "boolean" },
            "matches": { "type": "string" }
          }
        },
        { "required": ["all"], "properties": { "all": { "type": "array", "items": { "$ref": "#/$defs/GuardCondition" } } } },
        { "required": ["any"], "properties": { "any": { "type": "array", "items": { "$ref": "#/$defs/GuardCondition" } } } }
      ]
    },
    "FlowPolicySpec": {
      "type": "object",
      "properties": {
        "max_parallel":     { "type": "integer", "minimum": 1 },
        "retry":            { "$ref": "#/$defs/RetrySpec" },
        "timeout":          { "type": "string" },
        "on_timeout":       { "type": "string" },
        "join_mode":        { "type": "string", "enum": ["all", "any", "quorum"] },
        "quorum_fraction":  { "type": "number", "exclusiveMinimum": 0, "maximum": 1 },
        "fail_fast":        { "type": "boolean" },
        "allow_cycles":     { "type": "boolean" }
      }
    },
    "RetrySpec": {
      "type": "object",
      "required": ["max_attempts"],
      "properties": {
        "max_attempts":     { "type": "integer", "minimum": 1 },
        "backoff":          { "type": "string", "enum": ["none", "linear", "exponential"] },
        "initial_delay":    { "type": "string" },
        "max_delay":        { "type": "string" },
        "retryable_errors": { "type": "array", "items": { "type": "string" } }
      }
    }
  }
}
```

---

## Appendix B: Example Graphs

### Example 1: Linear Document Processing Pipeline

A simple three-step pipeline: extract text, summarize, then route to either an archive or a review queue depending on summary confidence.

```json
{
  "metadata": {
    "spec_version": "umao-1.0",
    "graph_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "sealed": true,
    "description": "Document processing: extract → summarize → route"
  },
  "nodes": [
    {
      "id": "extract-text",
      "type": "delegate",
      "agent": "text-extractor",
      "output_key": "extracted_text",
      "edges": [{ "to": "summarize" }]
    },
    {
      "id": "summarize",
      "type": "delegate",
      "agent": "summarizer-agent",
      "input_mapping": { "text": "$.extracted_text" },
      "output_key": "summary",
      "edges": [{ "to": "route-by-confidence" }]
    },
    {
      "id": "route-by-confidence",
      "type": "select",
      "edges": [
        {
          "to": "archive",
          "guard": { "path": "$.summary.confidence", "gte": 0.85 }
        },
        {
          "to": "manual-review",
          "guard": "default"
        }
      ]
    },
    {
      "id": "archive",
      "type": "delegate",
      "agent": "archive-service",
      "input_mapping": { "summary": "$.summary" },
      "edges": []
    },
    {
      "id": "manual-review",
      "type": "delegate",
      "agent": "review-queue-service",
      "input_mapping": { "summary": "$.summary" },
      "edges": []
    }
  ]
}
```

### Example 2: Parallel Analysis with Human Approval Gate

Run three analysis agents in parallel, merge results, await human approval, then either publish or discard.

```json
{
  "metadata": {
    "spec_version": "umao-1.0",
    "graph_id": "b2c3d4e5-f6a7-8901-bcde-f12345678901",
    "sealed": true,
    "description": "Parallel analysis with human approval gate"
  },
  "nodes": [
    {
      "id": "fan-out",
      "type": "flow_control",
      "flow_policy": {
        "max_parallel": 3,
        "join_mode": "all",
        "timeout": "PT5M",
        "on_timeout": "analysis-timeout"
      },
      "edges": [
        { "to": "sentiment" },
        { "to": "keywords" },
        { "to": "entities" }
      ]
    },
    {
      "id": "sentiment",
      "type": "delegate",
      "agent": "sentiment-agent",
      "output_key": "sentiment_result",
      "edges": [{ "to": "merge-results" }]
    },
    {
      "id": "keywords",
      "type": "delegate",
      "agent": "keyword-agent",
      "output_key": "keyword_result",
      "edges": [{ "to": "merge-results" }]
    },
    {
      "id": "entities",
      "type": "delegate",
      "agent": "entity-agent",
      "output_key": "entity_result",
      "edges": [{ "to": "merge-results" }]
    },
    {
      "id": "merge-results",
      "type": "aggregate",
      "wait_for": ["sentiment", "keywords", "entities"],
      "strategy": "collect_only",
      "output_key": "combined_analysis",
      "edges": [{ "to": "await-approval" }]
    },
    {
      "id": "await-approval",
      "type": "delegate",
      "agent": "human-review-agent",
      "input_mapping": { "analysis": "$.combined_analysis" },
      "output_key": "approval_decision",
      "edges": [
        { "to": "publish", "guard": { "path": "$.approval_decision.verdict", "eq": "approved" } },
        { "to": "discard", "guard": "default" }
      ]
    },
    {
      "id": "publish",
      "type": "delegate",
      "agent": "publishing-service",
      "edges": []
    },
    {
      "id": "discard",
      "type": "delegate",
      "agent": "discard-service",
      "edges": []
    },
    {
      "id": "escalate",
      "type": "delegate",
      "agent": "escalation-service",
      "edges": []
    },
    {
      "id": "analysis-timeout",
      "type": "delegate",
      "agent": "timeout-handler-service",
      "edges": []
    }
  ]
}
```

### Example 3: Monitored Long-Running Job with Cost Guard

A long-running agent task monitored for cost threshold exceedance, with retry policy and an emergency stop signal.

```json
{
  "metadata": {
    "spec_version": "umao-1.0",
    "graph_id": "c3d4e5f6-a7b8-9012-cdef-123456789012",
    "sealed": true,
    "description": "Long-running job with cost monitoring and emergency stop"
  },
  "nodes": [
    {
      "id": "run-job",
      "type": "delegate",
      "agent": "compute-job-agent",
      "output_key": "job_result",
      "flow_policy": {
        "retry": {
          "max_attempts": 3,
          "backoff": "exponential",
          "initial_delay": "PT5S",
          "max_delay": "PT60S",
          "retryable_errors": ["transient_failure", "timeout"]
        }
      },
      "edges": [
        { "to": "finalize" },
        { "to": "handle-job-error", "on_failure": true }
      ]
    },
    {
      "id": "cost-monitor",
      "type": "monitor",
      "watch": [
        {
          "condition": { "path": "$.metrics.total_tokens", "gt": 100000 },
          "emit": "cost_threshold_exceeded",
          "edge_to": "emergency-stop"
        }
      ]
    },
    {
      "id": "emergency-stop",
      "type": "delegate",
      "agent": "emergency-review-agent",
      "output_key": "stop_decision",
      "edges": [
        { "to": "force-stop", "guard": { "path": "$.stop_decision.action", "eq": "stop" } },
        { "to": "run-job",    "guard": "default" }
      ]
    },
    {
      "id": "finalize",
      "type": "delegate",
      "agent": "finalization-service",
      "edges": []
    },
    {
      "id": "handle-job-error",
      "type": "delegate",
      "agent": "error-handler-service",
      "edges": []
    },
    {
      "id": "force-stop",
      "type": "delegate",
      "agent": "job-termination-service",
      "edges": []
    }
  ]
}
```

---

## Appendix C: Acknowledgments

The UMAO Core Specification was developed by the UMAO working group. The design draws on established work in distributed systems, workflow orchestration, and multi-agent coordination, including prior art in business process execution languages, saga patterns, and event-sourced state machines.

The specification borrows notational conventions from IETF RFC standards, and its normative keyword usage follows RFC 2119 and RFC 8174.

---

*End of UMAO Core Specification — Version 1.0*
