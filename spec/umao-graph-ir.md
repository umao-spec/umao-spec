# UMAO Graph IR Specification — Version 1.0.0-preview.1

## Abstract

This document defines the UMAO Graph Intermediate Representation (IR), the normative schema for representing coordination graphs in the UMAO Coordination Protocol. It specifies the top-level graph structure, node and edge schemas, guard conditions, canonical port sets, edge semantics, raw and normalized graph forms, hot-patch operations, and graph execution semantics.

## Status of This Document

This document is a normative specification of the UMAO Coordination Protocol. It defines conformance requirements using RFC 2119 language. Implementations that claim conformance to the UMAO Graph IR Specification MUST satisfy all MUST-level requirements in this document.

---

## 1. Overview

The UMAO Graph IR is the canonical data structure through which coordination logic is expressed, planned, normalized, executed, and patched at runtime. A coordination graph is a directed acyclic structure of typed functional building blocks (CFBs) connected by typed edges.

The Graph IR exists in two well-defined forms:

- **Raw planner graph**: produced by the planner; contains only executable Delegate nodes.
- **Normalized graph**: produced by the normalization layer; adds infrastructure anchors and Aggregate nodes.

Both forms share the same schema and are distinguished by their node composition rules defined in Section 9.

---

## 2. Notations and Terminology

### 2.1 Notational Conventions

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).

### 2.2 Terminology

- **Graph**: A top-level coordination graph object conforming to Section 3.
- **CFB (Coordination Functional Block)**: A typed node within the graph, as defined in Section 4.
- **CfbNode**: A node instance in the graph, including its type, ports, guard, and traits.
- **CfbEdge**: A directed edge between two node ports, as defined in Section 5.
- **Port**: A named input or output connection point on a CfbNode.
- **Guard**: Resource and retry constraints applied to a node's execution, as defined in Section 6.
- **Trait**: An optional key-value configuration hint attached to a node.
- **Raw Graph**: A planner-produced graph containing only Delegate nodes. See Section 9.1.
- **Normalized Graph**: A graph that has been processed by the normalization layer and may include infra anchors. See Section 9.2.
- **Infra Anchor**: A Monitor or FlowControl node injected by normalization. See Section 9.3.
- **Hot-Patch**: A bounded, validated mutation applied to a graph at runtime. See Section 10.
- **Leader**: The coordination runtime instance currently authorized to apply patches and drive execution for a given coordination.

---

## 3. Top-Level Graph Schema

A conformant UMAO Graph IR document MUST be a JSON object with the following top-level fields:

| Field | Type | Required | Description |
|---|---|---|---|
| `graph_id` | String (UUID) | REQUIRED | Immutable unique identifier for the graph. MUST be assigned at graph creation and MUST NOT change. |
| `version` | Integer | REQUIRED | Graph version counter. MUST start at 1 for a newly created graph and MUST be incremented by exactly 1 on each modification (including hot-patches). |
| `nodes` | Array\<CfbNode\> | REQUIRED | Ordered array of graph nodes. MAY be empty only for graphs in initial creation state. |
| `edges` | Array\<CfbEdge\> | REQUIRED | Ordered array of graph edges. MAY be empty. |
| `meta` | Object | REQUIRED | Metadata object. MUST conform to the requirements in this section. |

### 3.1 Meta Object

The `meta` object MUST include:

| Field | Type | Required | Description |
|---|---|---|---|
| `spec_version` | String | REQUIRED | MUST be present. MUST equal `"umao-1.0"`. Implementations MUST reject graphs where `spec_version` is absent or does not equal `"umao-1.0"`. |
| `sealed` | Boolean | REQUIRED | MUST be `true`. A conforming executor MUST reject any graph where `sealed` is absent or `false`. The planner or normalization layer MUST set this to `true` before handing the graph to the executor. |
| `created_by` | String | OPTIONAL | Informational. Identifies the subsystem or agent that created the graph. |

Additional fields MAY be present in `meta` and MUST be ignored by consumers that do not recognize them.

---

## 4. Node Schema

Each element of the `nodes` array MUST be a CfbNode object conforming to the following schema:

| Field | Type | Required | Description |
|---|---|---|---|
| `fb_id` | String | REQUIRED | Node identifier. MUST be unique within the graph. MUST NOT be empty. |
| `cfb_type` | String (enum) | REQUIRED | Node type. MUST be one of: `Select`, `Delegate`, `Aggregate`, `Monitor`, `FlowControl`. |
| `ports` | Object | REQUIRED | Port declarations for this node. MUST include `inputs` and `outputs`. |
| `ports.inputs` | Array\<String\> | REQUIRED | Ordered list of named input port identifiers. MAY be empty. |
| `ports.outputs` | Array\<String\> | REQUIRED | Ordered list of named output port identifiers. MAY be empty. |
| `guard` | Object | REQUIRED | Guard conditions for this node. MUST conform to Section 6. |
| `traits` | Map\<String, String\> | OPTIONAL | Key-value configuration hints. Keys and values MUST be strings. |

### 4.1 CFB Type Definitions

| cfb_type | Role |
|---|---|
| `Select` | Selects one or more agents appropriate for a given task specification. |
| `Delegate` | Delegates task execution to selected agents. Carries the primary execution workload. |
| `Aggregate` | Aggregates task results from multiple Delegate nodes into a single output. |
| `Monitor` | Observes coordination state and agent outputs; emits anomaly events. Infra anchor in normalized graphs. |
| `FlowControl` | Decides the next coordination action based on monitor output, aggregate results, and coordination state. Infra anchor in normalized graphs. |

---

## 5. Edge Schema

Each element of the `edges` array MUST be a CfbEdge object conforming to the following schema:

| Field | Type | Required | Description |
|---|---|---|---|
| `from` | Object | REQUIRED | Source endpoint of the edge. |
| `from.fb_id` | String | REQUIRED | The `fb_id` of the source node. MUST reference a node present in `nodes`. |
| `from.port` | String | REQUIRED | The output port name on the source node. MUST reference a port declared in `ports.outputs` of the source node. |
| `to` | Object | REQUIRED | Target endpoint of the edge. |
| `to.fb_id` | String | REQUIRED | The `fb_id` of the target node. MUST reference a node present in `nodes`. |
| `to.port` | String | REQUIRED | The input port name on the target node. MUST reference a port declared in `ports.inputs` of the target node. |
| `kind` | String (enum) | REQUIRED | Edge semantic type. MUST be one of: `depends_on`, `parallel`, `fallback`, `conditional`. See Section 8. |
| `latency_budget_ms` | Integer | OPTIONAL | Soft latency budget for data traversal across this edge, in milliseconds. When present, MUST be a positive integer. |

---

## 6. Guard Conditions

Each CfbNode MUST include a `guard` object specifying resource and retry constraints for that node's execution. The `guard` object MUST include the following fields:

| Field | Type | Required | Description |
|---|---|---|---|
| `retry` | Integer | REQUIRED | Maximum number of execution retry attempts for this node on failure. MUST be a non-negative integer. `0` means no retries. |
| `budget_usd` | Number | REQUIRED | Maximum monetary cost budget in USD allocated for this node's execution. MUST be a non-negative number. `0` means no budget enforcement. |
| `timeout_ms` | Integer | REQUIRED | Maximum wall-clock execution time in milliseconds. MUST be a positive integer. |

A node execution MUST be considered failed when any guard condition is exceeded and no further retries remain.

---

## 7. Canonical Port Sets

The following table defines the canonical port sets for each CFB type. Conformant implementations MUST declare at minimum the canonical ports defined here. Additional ports MAY be declared via `traits` or by extension, but MUST NOT conflict with canonical port names.

| CFB Type | Input Ports | Output Ports |
|---|---|---|
| `Select` | `task_spec` | `selected_agents` |
| `Delegate` | `selected_agents`, `task_spec`, `delegation_context` | `task_results` |
| `Aggregate` | `task_results` | `aggregate_result` |
| `Monitor` | `observations`, `coordination_state` | `anomaly_event` |
| `FlowControl` | `anomaly_event`, `aggregate_result`, `coordination_state` | `next_coord_action` |

---

## 8. Edge Semantics

The `kind` field on a CfbEdge defines the execution and data-flow relationship between source and target nodes.

### 8.1 `depends_on`

The target node MUST NOT begin execution until the source node has completed execution. Data flows from the source node's output port to the target node's input port upon source completion. This is the primary sequential data-flow edge type.

### 8.2 `parallel`

The target node MAY begin execution concurrently with the source node. The scheduler MUST NOT block target execution on source completion when this edge type is used. Data flow semantics are defined by the port types and MUST be specified in the `data` field of the corresponding `edge.data_flow` event.

### 8.3 `fallback`

The target node MUST execute only when the source node has failed (all retries exhausted, guard budget exceeded, or execution error with no recovery). If the source node completes successfully, the target node MUST NOT execute via this edge. Fallback edges provide explicit failure recovery paths.

### 8.4 `conditional`

The target node MAY execute only when a guard predicate on the edge evaluates to `true` against materialized state. A `conditional` edge MUST carry a `predicate` field containing an `EdgePredicate` object (see `schemas/graph-ir.schema.json`). If the predicate evaluates to `false`, the edge MUST NOT be traversed. Conditional edges enable data-driven branch routing — choosing one of N downstream paths based on runtime state. Multiple conditional edges from the same node are evaluated in declaration order; the first matching edge is traversed.

---

## 9. Raw and Normalized Graphs

### 9.1 Raw Planner Graph

A raw planner graph is a graph produced directly by the planning subsystem. The following constraints MUST hold for raw planner graphs:

- A raw planner graph MUST contain only `Delegate` nodes and, optionally, `Select` nodes as upstream selectors.
- `Monitor` nodes MUST NOT appear in a raw planner graph.
- `FlowControl` nodes MUST NOT appear in a raw planner graph.
- `Aggregate` nodes MUST NOT appear in a raw planner graph.

The raw planner graph represents the planner's intent and is the input to the normalization layer.

### 9.2 Normalized Graph

A normalized graph is produced by applying the normalization layer to a raw planner graph. The following rules apply:

- A normalized graph MAY include `Monitor` and `FlowControl` nodes as infra anchors.
- A normalized graph MAY include `Aggregate` nodes injected by the normalization layer.
- All constraints of the raw planner graph with respect to `Delegate` node content remain valid.
- The normalization layer MUST increment `version` when producing a normalized graph from a raw graph.

### 9.3 Infra Anchors

`Monitor` and `FlowControl` nodes in a normalized graph are designated infra anchors. Infra anchors have the following normative properties:

- Infra anchors are **marked**: the normalization layer MUST set the trait `"runtime_anchor": true` on every infra anchor node. A node is considered an infra anchor for the purposes of patch protection (Section 10.2) when it has BOTH a `cfb_type` of `Monitor` or `FlowControl` AND carries `traits.runtime_anchor == true`. The complementary trait `"executable": false` SHOULD also be set to exclude infra anchors from the scheduler work queue.
- Infra anchors are **visible**: they MUST appear in the `nodes` array and are observable by all consumers of the graph.
- Infra anchors are **addressable**: they carry a stable `fb_id` that MUST NOT change after normalization.
- Infra anchors are **immutable**: their `cfb_type`, `ports`, and core identity MUST NOT be modified after normalization. `traits` and `guard` MAY be updated only via the `ReplaceTraits` and `ReplaceGuard` patch operations, subject to the patch guard rules in Section 10.2.
- Infra anchors are **non-executable by the scheduler work queue**: the execution scheduler MUST NOT enqueue `Monitor` or `FlowControl` nodes as standard work items. Their activation is governed by the coordination runtime infrastructure.

---

## 10. Hot-Patch Operations

### 10.1 Patch Operation Types

The following patch operations are normatively defined for runtime modification of a coordination graph. Each patch operation MUST increment `version` by exactly 1 when applied.

| Operation | Description |
|---|---|
| `AddNode` | Adds a new CfbNode to the graph. The node MUST be a valid CfbNode conforming to Section 4. The `fb_id` MUST be unique within the graph at the time of application. |
| `RemoveNode` | Removes an existing CfbNode from the graph by `fb_id`. MUST be blocked for `Monitor` and `FlowControl` infra anchors (see Section 10.2). All edges referencing the removed node MUST also be removed as part of the same patch. |
| `AddEdge` | Adds a new CfbEdge to the graph. The edge MUST be a valid CfbEdge conforming to Section 5. Both `from.fb_id` and `to.fb_id` MUST reference nodes present in the graph after the patch is applied. |
| `RemoveEdge` | Removes an existing CfbEdge from the graph. The edge is identified by the tuple (`from.fb_id`, `from.port`, `to.fb_id`, `to.port`). |
| `ReplaceTraits` | Replaces the `traits` map on a specified node. The node is identified by `fb_id`. The replacement MUST be a complete replacement of the traits map, not a merge. |
| `ReplaceGuard` | Replaces the `guard` object on a specified node. The node is identified by `fb_id`. The replacement MUST be a complete replacement of the guard object conforming to Section 6. |

### 10.2 Patch Validation Rules

The following validation rules MUST be enforced by any conformant patch processor:

1. `RemoveNode` MUST be rejected when the target node is an infra anchor — i.e., it has `cfb_type` of `Monitor` or `FlowControl` AND carries `traits.runtime_anchor == true` (see Section 9.3). Infra anchors MUST NOT be removed via hot-patch.
2. Patch operations MUST NOT mutate the `cfb_type`, `fb_id`, or `ports` fields of an infra anchor. `ReplaceTraits` and `ReplaceGuard` are the only permitted mutations on infra anchors.
3. Only the leader-controlled flow path MAY apply patches to a coordination graph. Patch requests from non-leader paths MUST be rejected. Implementations MUST use the `leaderepoch` field (as defined in the UMAO CloudEvents Boundary Profile) to validate patch authority.
4. A patch that would create a cycle in the graph MUST be rejected.
5. A patch that would result in dangling edge references (edges referencing absent nodes or ports) MUST be rejected.
6. Each valid patch application MUST be reflected in a `org.umao.coordination.graph.patched` CloudEvents envelope at the runtime boundary, as specified in the UMAO CloudEvents Boundary Profile.

---

## 11. Graph Execution Semantics

### 11.1 Ready Node Determination

A node is considered **ready** for execution when all of the following conditions are met:

1. The node has not yet been executed in the current run.
2. For every inbound `depends_on` edge to this node, the source node has completed execution.
3. For every inbound `fallback` edge to this node, the source node has either (a) not failed — in which case the fallback node is not activated via that edge — or (b) failed — in which case the fallback condition is satisfied and this node is ready via that edge.
4. No inbound `depends_on` edge points to a node that has failed and has no applicable fallback resolution.

For `parallel` edges, the target node's readiness is not gated on the source node's completion.

The scheduler MUST evaluate readiness based on the current execution state of all nodes in the graph. Infra anchors (`Monitor`, `FlowControl`) are excluded from the scheduler work queue per Section 9.3 and MUST NOT be evaluated as regular ready nodes.

### 11.2 Termination Conditions

A coordination run MUST be considered **terminated** under the following conditions:

- **Completed**: All non-infra-anchor nodes in the graph have reached a `Completed` execution state, and no further ready nodes exist.
- **Failed**: One or more nodes have reached a `Failed` execution state with no retry budget remaining and no applicable fallback edges, and no further progress is possible.
- **Externally terminated**: An external termination signal has been received by the coordination runtime, requiring the run to stop regardless of node execution state.

Upon reaching a terminal condition, the coordination runtime MUST emit the appropriate terminal event as defined in the UMAO CloudEvents Boundary Profile:

- `Completed` or `Failed` runs MUST emit `org.umao.coordination.execution.complete`.
- Externally terminated runs MUST emit `org.umao.coordination.execution.terminated`.
- These two event types are mutually exclusive for any given run. A run MUST NOT emit both.

---

## 12. Conformance

A conformant UMAO Graph IR implementation:

1. MUST produce and consume graph documents where `meta.spec_version` equals `"umao-1.0"`.
2. MUST reject graph documents where `meta.spec_version` is absent or does not equal `"umao-1.0"`.
3. MUST enforce the `graph_id` immutability constraint: `graph_id` MUST NOT change after graph creation.
4. MUST increment `version` by exactly 1 on each modification, including hot-patches.
5. MUST enforce raw planner graph constraints (Section 9.1): `Monitor`, `FlowControl`, and `Aggregate` nodes MUST NOT appear in raw planner graphs.
6. MUST enforce infra anchor protection (Section 10.2): `RemoveNode` on `Monitor` or `FlowControl` nodes MUST be rejected.
7. MUST enforce patch authority: only the leader-controlled flow path MAY apply hot-patches.
8. MUST enforce canonical port declarations (Section 7) for all standard CFB types.
9. MUST implement the edge semantics defined in Section 8 for `depends_on`, `parallel`, `fallback`, and `conditional` edge types.
10. MUST emit `org.umao.coordination.execution.complete` or `org.umao.coordination.execution.terminated` (but not both) upon run termination, per Section 11.2.
