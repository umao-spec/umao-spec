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
     - 3.5.1 [FlowPolicySpec](#351-flowpolicyspec)
   - 3.6 [External Control Signal](#36-external-control-signal)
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

UMAO is a coordination model for multi-agent systems. It defines six primitive operations — **Select**, **Delegate**, **Aggregate**, **Monitor**, **FlowControl**, and **External Control Signal** — that together allow planners to compose agents into directed acyclic or cyclic coordination graphs.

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
One of the six normative operation types defined in Section 3: Select, Delegate, Aggregate, Monitor, FlowControl, or External Control Signal.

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

This section defines the normative contracts for each UMAO primitive. All coordination behavior in a UMAO graph MUST be expressible as a composition of these six primitives.

Implementations MUST NOT introduce additional primitive types. Custom behavior MUST be encoded as agent logic within an existing primitive, or expressed through composition of primitives within the graph.

### 3.1 Select

**Purpose.** The Select primitive chooses exactly one downstream branch from a set of candidates at runtime, based on a condition evaluated against materialized state.

**Contract:**

- A Select node MUST have at least two outgoing edges.
- At runtime, the coordinator MUST evaluate the guard conditions on all outgoing edges of the Select node in the order in which they are declared in the Graph IR.
- The coordinator MUST activate exactly one outgoing branch: the first edge whose guard condition evaluates to `true`.
- If no guard condition evaluates to `true`, the coordinator MUST either activate a designated `default` edge (if one is declared) or terminate the graph with a `select_no_branch` error.
- The coordinator MUST NOT activate more than one outgoing branch from a single Select node in a single evaluation.
- A Select node MUST NOT have an agent binding. It is a structural primitive only.

**JSON Example:**

```json
{
  "id": "route-by-language",
  "type": "select",
  "edges": [
    { "to": "node-spanish-handler", "guard": { "path": "$.input.language", "eq": "es" } },
    { "to": "node-french-handler",  "guard": { "path": "$.input.language", "eq": "fr" } },
    { "to": "node-default-handler", "guard": "default" }
  ]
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

**Purpose.** The Aggregate primitive waits for multiple upstream branches to complete and merges their results before activating downstream nodes.

**Contract:**

- An Aggregate node MUST declare the set of upstream node IDs it waits for, via the `wait_for` field.
- The coordinator MUST NOT activate an Aggregate node until all nodes listed in `wait_for` have reached a terminal state (`completed` or `failed`).
- If any upstream node in `wait_for` has reached `failed` and the Aggregate node's `fail_fast` policy is `true`, the coordinator MUST immediately mark the Aggregate node as `failed` and propagate the failure.
- If `fail_fast` is `false` (or absent), the coordinator MUST wait for all nodes in `wait_for` to reach a terminal state before evaluating the aggregation strategy.
- The coordinator MUST apply the declared aggregation strategy. Supported strategies are: `merge_all` (combine all result objects), `first_success` (use the first non-failed result), and `custom` (delegate merging to a named function or agent specified in the `strategy_ref` field).
- An Aggregate node MUST NOT have an agent binding unless `custom` strategy is used.

**JSON Example:**

```json
{
  "id": "merge-analysis-results",
  "type": "aggregate",
  "wait_for": ["node-sentiment-analysis", "node-keyword-extraction", "node-entity-detection"],
  "fail_fast": false,
  "strategy": "merge_all",
  "output_key": "combined_analysis",
  "edges": [
    { "to": "node-generate-report" }
  ]
}
```

### 3.4 Monitor

**Purpose.** The Monitor primitive observes the materialized state of a running graph execution and emits events or activates downstream nodes when specified conditions are met.

**Contract:**

- A Monitor node MUST declare at least one watch condition via the `watch` field.
- The coordinator MUST evaluate Monitor watch conditions after each event is appended to the event log.
- When a watch condition evaluates to `true`, the coordinator MUST activate the corresponding outgoing edge.
- A Monitor node MAY be configured to emit events without activating downstream nodes, using the `emit_only` flag.
- A Monitor node MAY specify a `timeout` after which it activates a designated `on_timeout` edge if no watch condition has fired.
- Monitor nodes MUST NOT mutate graph structure or task payloads. They are read-only observers of materialized state.
- Multiple watch conditions on a single Monitor node MUST be evaluated independently. Each condition MAY fire at most once per Monitor activation cycle unless the `repeating` flag is set to `true`.

**JSON Example:**

```json
{
  "id": "watch-cost-threshold",
  "type": "monitor",
  "watch": [
    {
      "condition": { "path": "$.metrics.total_tokens", "gt": 50000 },
      "emit": "cost_threshold_exceeded",
      "edge_to": "node-cost-alert-handler"
    }
  ],
  "timeout": "PT5M",
  "on_timeout": "node-timeout-handler"
}
```

### 3.5 FlowControl

**Purpose.** The FlowControl primitive governs the policy-level behavior of graph traversal: parallel fan-out, join behavior, retry, backoff, and concurrency limits.

**Contract:**

- A FlowControl node MUST carry a `flow_policy` field conforming to the FlowPolicySpec defined in Section 3.5.1.
- A FlowControl node MAY be positioned before a set of parallel Delegate nodes to govern their concurrency.
- The coordinator MUST enforce all constraints declared in the attached FlowPolicySpec.
- A FlowControl node MAY be used as a join point by listing upstream node IDs in its `join_after` field. When used as a join point, it subsumes the Aggregate primitive and MUST also carry aggregation settings.
- A FlowControl node MUST NOT have an agent binding.

#### 3.5.1 FlowPolicySpec

A FlowPolicySpec is a structured object that declares the behavioral constraints for a FlowControl node. The following fields are defined:

| Field | Type | Required | Description |
|---|---|---|---|
| `max_parallel` | integer ≥ 1 | OPTIONAL | Maximum number of downstream Delegate nodes that MAY execute concurrently. Default: unbounded. |
| `retry` | RetrySpec | OPTIONAL | Retry policy for failed downstream tasks. |
| `timeout` | ISO 8601 duration | OPTIONAL | Maximum wall-clock time for all downstream tasks to complete. |
| `on_timeout` | node ID | OPTIONAL | Node to activate if timeout is reached before all tasks complete. |
| `join_mode` | `"all"` \| `"any"` \| `"quorum"` | OPTIONAL | Join condition. `"all"` requires all tasks complete. `"any"` requires at least one. `"quorum"` requires a fraction specified in `quorum_fraction`. Default: `"all"`. |
| `quorum_fraction` | float (0, 1] | OPTIONAL | Required when `join_mode` is `"quorum"`. |
| `fail_fast` | boolean | OPTIONAL | If `true`, fail the FlowControl node immediately when any downstream task fails. Default: `false`. |

**RetrySpec:**

| Field | Type | Required | Description |
|---|---|---|---|
| `max_attempts` | integer ≥ 1 | REQUIRED | Maximum number of total attempts (including the first). |
| `backoff` | `"none"` \| `"linear"` \| `"exponential"` | OPTIONAL | Backoff strategy. Default: `"none"`. |
| `initial_delay` | ISO 8601 duration | OPTIONAL | Initial delay before first retry. Default: `"PT0S"`. |
| `max_delay` | ISO 8601 duration | OPTIONAL | Cap on delay between retries. |
| `retryable_errors` | array of error codes | OPTIONAL | If provided, only errors whose code appears in this list are retried. All other errors propagate immediately. |

**JSON Example:**

```json
{
  "id": "parallel-analysis-fan-out",
  "type": "flow_control",
  "flow_policy": {
    "max_parallel": 3,
    "join_mode": "all",
    "fail_fast": false,
    "retry": {
      "max_attempts": 3,
      "backoff": "exponential",
      "initial_delay": "PT1S",
      "max_delay": "PT30S"
    },
    "timeout": "PT10M",
    "on_timeout": "node-analysis-timeout"
  },
  "edges": [
    { "to": "node-sentiment-analysis" },
    { "to": "node-keyword-extraction" },
    { "to": "node-entity-detection" }
  ]
}
```

### 3.6 External Control Signal

**Purpose.** The External Control Signal primitive allows an external actor (a human, an upstream system, or an orchestrating process) to inject a control decision into a running graph execution.

**Contract:**

- An External Control Signal node MUST declare the set of valid signal types it accepts via the `accepts` field.
- The coordinator MUST suspend graph traversal at an External Control Signal node until a valid signal is received or a timeout elapses.
- When a signal is received, the coordinator MUST validate that the signal type is listed in `accepts`. Signals with unlisted types MUST be rejected with a `signal_type_rejected` error.
- The coordinator MUST route the graph to the outgoing edge whose `signal` field matches the received signal type.
- If no matching edge is found, the coordinator MUST propagate a `signal_no_route` error.
- If a `timeout` is declared and no signal is received within the specified duration, the coordinator MUST activate the `on_timeout` edge if declared, or halt the graph with a `signal_timeout` error.
- External Control Signal nodes MUST NOT be used to mutate graph structure. They MAY carry a `payload` field whose content is appended to materialized state under a declared `output_key`.
- The mechanism by which external signals are delivered to the coordinator is implementation-defined and outside the scope of this specification.

**JSON Example:**

```json
{
  "id": "await-human-approval",
  "type": "external_control_signal",
  "accepts": ["approved", "rejected", "escalated"],
  "output_key": "approval_decision",
  "timeout": "PT24H",
  "on_timeout": "node-escalation-handler",
  "edges": [
    { "to": "node-proceed-with-plan", "signal": "approved" },
    { "to": "node-terminate-workflow",  "signal": "rejected" },
    { "to": "node-escalation-handler",  "signal": "escalated" }
  ]
}
```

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
| `type` | string | REQUIRED | One of: `"select"`, `"delegate"`, `"aggregate"`, `"monitor"`, `"flow_control"`, `"external_control_signal"`. |
| `agent` | string or object | CONDITIONAL | REQUIRED for `"delegate"` nodes. MUST NOT be present on structural primitives (`"select"`, `"aggregate"`, `"flow_control"`, `"external_control_signal"`). |
| `input_mapping` | object | OPTIONAL | JSON path expressions mapping context fields to task input fields. |
| `output_key` | string | OPTIONAL | Key under which this node's output is stored in materialized state. |
| `edges` | array | REQUIRED | Array of edge objects. See Section 5.3. |
| `flow_policy` | FlowPolicySpec | CONDITIONAL | REQUIRED for `"flow_control"` nodes. |
| `wait_for` | array of node IDs | CONDITIONAL | REQUIRED for `"aggregate"` nodes and OPTIONAL for `"flow_control"` nodes acting as join points. |
| `watch` | array | CONDITIONAL | REQUIRED for `"monitor"` nodes. |
| `accepts` | array of strings | CONDITIONAL | REQUIRED for `"external_control_signal"` nodes. |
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
| `signal` | string | CONDITIONAL | REQUIRED for edges on `"external_control_signal"` nodes. The signal type that activates this edge. |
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
| `signal.received` | An external control signal was received at an External Control Signal node. |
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
The graph is partitioned into sub-graphs, and each partition is executed by a separate coordinator. A root coordinator holds authority over the top-level graph and delegates sub-graph execution to child coordinators. Each child coordinator holds authority only over its assigned partition. The root coordinator MUST NOT dispatch tasks into a child coordinator's partition. Cross-partition communication MUST be modeled as an External Control Signal node at partition boundaries.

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
| Select edge evaluation order | Declaration order in the `edges` array. |
| Select with no matching guard | Halt with `select_no_branch` error (no `default` edge assumed). |
| Aggregate `fail_fast` | `false` (wait for all nodes, then evaluate). |
| FlowControl `max_parallel` | Unbounded (all eligible downstream nodes activated immediately). |
| FlowControl `join_mode` | `"all"` (wait for all downstream nodes). |
| RetrySpec `backoff` | `"none"` (no delay between retries). |
| RetrySpec `initial_delay` | `"PT0S"` (zero delay). |
| Delegate retry count | 0 (no retries; fail immediately). |
| Monitor `repeating` | `false` (each watch condition fires at most once). |
| External Control Signal `timeout` | No timeout (wait indefinitely). |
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
| CORE-001 | The implementation MUST support all six primitive types: Select, Delegate, Aggregate, Monitor, FlowControl, External Control Signal. |
| CORE-002 | The implementation MUST reject any Graph IR document where `spec_version` is absent or is not `"umao-1.0"`. |
| CORE-003 | The implementation MUST reject any Graph IR document where `sealed` is absent or `false`. |
| CORE-004 | The implementation MUST NOT modify graph structure during execution. |
| CORE-005 | The implementation MUST maintain an append-only event log with monotonically increasing sequence numbers. |
| CORE-006 | The implementation MUST compute materialized state exclusively from the event log. |
| CORE-007 | The implementation MUST assign idempotency keys to all task dispatches as specified in Section 6.3. |
| CORE-008 | The implementation MUST evaluate Select edges in declaration order and activate exactly one branch. |
| CORE-009 | The implementation MUST NOT activate an Aggregate or FlowControl join node until all `wait_for` nodes have reached a terminal state (subject to `fail_fast` policy). |
| CORE-010 | The implementation MUST enforce FlowPolicySpec constraints, including `max_parallel`, `join_mode`, `timeout`, and `retry`. |
| CORE-011 | The implementation MUST suspend execution at External Control Signal nodes until a valid signal is received or timeout elapses. |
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
| FULL-003 | The implementation MUST support Partitioned Execution (Profile 3) with correct cross-partition boundary modeling via External Control Signal nodes. |
| FULL-004 | The implementation MUST pass all conformance test cases enumerated below. |

**Conformance Test Cases:**

| Test ID | Description | Expected Outcome |
|---|---|---|
| TC-SELECT-01 | Graph with three-branch Select node where only the second guard is true. | Exactly the second branch is activated. No other branches are activated. |
| TC-SELECT-02 | Graph with three-branch Select node where no guard is true and no `default` edge is declared. | Graph halts with `select_no_branch` error. |
| TC-SELECT-03 | Graph with three-branch Select node where no guard is true and a `default` edge is declared. | Default branch is activated. |
| TC-DELEGATE-01 | Delegate node whose agent returns a successful result. | `task.result_received` and `node.completed` events appended. Downstream node activated. |
| TC-DELEGATE-02 | Delegate node whose agent returns failure, with no `on_failure` edge. | `node.failed` event appended. Graph halts. |
| TC-DELEGATE-03 | Delegate node whose agent returns failure, with `on_failure` edge declared. | `on_failure` edge traversed. Downstream error handler activated. |
| TC-DELEGATE-04 | Delegate node with `retry.max_attempts: 3`; agent fails on first two attempts, succeeds on third. | Three `task.dispatched` events. Third attempt produces `node.completed`. Idempotency keys are distinct. |
| TC-AGGREGATE-01 | Aggregate node with `wait_for: [A, B, C]` and `fail_fast: false`; all three complete successfully. | Aggregate activates only after all three `node.completed` events are in the log. |
| TC-AGGREGATE-02 | Aggregate node with `wait_for: [A, B, C]` and `fail_fast: true`; node B fails. | Aggregate immediately marks as failed after `node.failed` event for B. C's completion is ignored. |
| TC-MONITOR-01 | Monitor node with a watch condition on a numeric threshold; threshold is exceeded mid-execution. | Outgoing edge is activated at the event that causes the threshold to be exceeded. |
| TC-FLOWCONTROL-01 | FlowControl node with `max_parallel: 2` and three downstream Delegate nodes. | At most two Delegate tasks are active simultaneously. Third begins only after one completes. |
| TC-FLOWCONTROL-02 | FlowControl node with `join_mode: "any"` and three downstream Delegate nodes; first completes. | Join activates immediately after first completion. Other tasks are cancelled. |
| TC-EXTERNAL-01 | External Control Signal node awaiting `"approved"` or `"rejected"`; `"approved"` signal delivered. | Correct outgoing edge traversed. Signal payload stored under `output_key`. |
| TC-EXTERNAL-02 | External Control Signal node with `timeout: "PT1S"` and no signal delivered within timeout. | `on_timeout` edge activated after timeout elapses. |
| TC-IDEMPOTENCY-01 | Coordinator restarts mid-execution after `task.dispatched` but before `task.result_received`. | After restart, coordinator does not re-dispatch the task. It waits for the result. |
| TC-METADATA-01 | Graph IR with `spec_version: "umao-0.9"` submitted for execution. | Executor rejects the graph before execution begins. |
| TC-METADATA-02 | Graph IR with `sealed: false` submitted for execution. | Executor rejects the graph before execution begins. |
| TC-INTEGRITY-01 | Graph IR digest changes between validation and execution start. | Executor halts with `graph_integrity_violation` error. |

### 9.4 Optional Behaviors

The following behaviors are defined by this specification but are OPTIONAL. Implementations that support them MUST conform to the specified behavior; they MUST NOT implement these behaviors in incompatible ways.

- **Inline Agent Specification.** See Section 4.3. If implemented, the schema for inline specs MUST be documented.
- **Looping Graphs.** Support for `"allow_cycles": true` in FlowPolicySpec. If implemented, the implementation MUST document its cycle detection and termination conditions.
- **Custom Aggregation Strategy.** Support for `"strategy": "custom"` on Aggregate nodes with a `strategy_ref` binding.
- **Extended Event Types.** Custom event types under the `schema_extensions` namespace.
- **Profile 2 and Profile 3 distributed execution.** See Section 6.4.

---

## 10. Privacy and Security Considerations

**Task Payload Confidentiality.** Task payloads dispatched to agents MAY contain sensitive data. Implementations MUST document the transport security guarantees for task dispatch (e.g., TLS in transit). Implementations SHOULD support end-to-end encryption for task payloads when agents are deployed in untrusted environments.

**Event Log Sensitivity.** The event log contains task payloads, agent results, and execution metadata that may include sensitive information. Implementations MUST protect the event log from unauthorized read access. Implementations SHOULD support at-rest encryption for persisted event logs.

**Graph IR Integrity.** The Graph IR MUST be protected from unauthorized modification. Section 7.1 defines the runtime invariants. Implementations SHOULD use cryptographic signing or content-addressed storage for Graph IR artifacts.

**Signal Authorization.** External Control Signal nodes receive signals from external actors. Implementations MUST document the authorization model for signal delivery. Implementations SHOULD require signals to carry verifiable identity credentials (e.g., signed tokens).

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
        "type":          { "type": "string", "enum": ["select", "delegate", "aggregate", "monitor", "flow_control", "external_control_signal"] },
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
      "strategy": "merge_all",
      "output_key": "combined_analysis",
      "edges": [{ "to": "await-approval" }]
    },
    {
      "id": "await-approval",
      "type": "external_control_signal",
      "accepts": ["approved", "rejected"],
      "output_key": "approval_decision",
      "timeout": "P1D",
      "on_timeout": "escalate",
      "edges": [
        { "to": "publish",  "signal": "approved" },
        { "to": "discard",  "signal": "rejected" }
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
      "type": "external_control_signal",
      "accepts": ["confirm_stop", "override_continue"],
      "timeout": "PT30S",
      "on_timeout": "force-stop",
      "edges": [
        { "to": "force-stop",      "signal": "confirm_stop" },
        { "to": "run-job",         "signal": "override_continue" }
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
