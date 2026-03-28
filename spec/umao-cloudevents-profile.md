# UMAO CloudEvents Boundary Profile — Version 1.0.0-preview.1

## Abstract

This document defines the UMAO CloudEvents Boundary Profile, a normative specification for CloudEvents-compatible envelopes at UMAO runtime boundaries. It specifies mandatory fields, recommended optional fields, UMAO-specific extension attributes, event type naming conventions, lifecycle event types, wire encoding requirements, and terminal event semantics.

## Status of This Document

This document is a normative specification of the UMAO Coordination Protocol. It defines conformance requirements using RFC 2119 language. Implementations that claim conformance to the UMAO CloudEvents Boundary Profile MUST satisfy all MUST-level requirements in this document.

---

## 1. Scope

CloudEvents-compatible envelopes are REQUIRED at UMAO runtime boundaries. The following boundary contexts MUST use CloudEvents envelopes:

- **Event log records** emitted to an external event store or audit log
- **Cross-pod messaging** when events cross process or pod boundaries
- **External hooks** delivering events to subscribers outside the coordination runtime
- **Boundary adapters** when emitting events outward to external systems

Internal core events within a single coordination runtime MAY remain typed and envelope-free. The boundary profile does not govern intra-runtime event representation.

---

## 2. Notations and Terminology

### 2.1 Notational Conventions

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).

### 2.2 Terminology

- **CloudEvents**: A specification for describing event data in a common way, as defined by the CloudEvents specification (https://cloudevents.io).
- **Envelope**: A CloudEvents-compliant JSON object wrapping an UMAO event payload.
- **Boundary**: Any interface between the UMAO coordination runtime and an external system, pod, log store, or subscriber.
- **Extension Attribute**: A CloudEvents extension attribute as defined in the CloudEvents specification — a lowercase alphanumeric string (no underscores, no hyphens) carrying additional context.
- **Coordination Graph**: The directed acyclic graph representing a coordination run's structure and execution state.
- **Run**: A single execution instance of a coordination graph, identified by a `runid`.
- **Leader**: The coordination runtime instance holding the current leader epoch for a given coordination.

---

## 3. Mandatory Fields

Every CloudEvents envelope emitted at an UMAO boundary MUST include the following fields:

| Field | Type | Description |
|---|---|---|
| `specversion` | String | MUST be `"1.0"` (CloudEvents spec version). |
| `id` | String | MUST be a UUID (v4 or v7). MUST be unique per event per source. |
| `source` | URI-reference | MUST identify the emitting coordination runtime instance. SHOULD be a stable, resolvable URI. |
| `type` | String | MUST follow the naming convention defined in Section 6. |
| `time` | Timestamp | MUST be an RFC 3339 timestamp with timezone offset. MUST reflect the time the event occurred at the source. |

An envelope missing any mandatory field is non-conformant and MUST be rejected by conformant consumers.

---

## 4. Recommended Optional Fields

The following fields are RECOMMENDED when applicable:

| Field | Type | Description |
|---|---|---|
| `subject` | String | SHOULD be set to the node identifier (`fb_id`) or graph identifier that is the primary subject of the event. |
| `datacontenttype` | String | SHOULD be `"application/json"` when `data` is present. |
| `dataschema` | URI | MAY reference the JSON Schema or schema registry URI for the event payload. |
| `data` | Object | SHOULD be present when the event carries a payload. MAY be omitted for signaling-only events. |

---

## 5. UMAO Extension Attributes

UMAO defines the following CloudEvents extension attributes. Extension attribute names MUST be lowercase alphanumeric with no underscores or hyphens, per the CloudEvents extension attribute naming rules.

All UMAO extension attributes are OPTIONAL unless otherwise noted in the lifecycle event definitions (Section 7).

| Attribute | Type | Description |
|---|---|---|
| `coordinationid` | String (UUID) | Identifies the coordination session. Stable across the lifetime of a coordination graph. SHOULD be present on all UMAO boundary events. |
| `runid` | String (UUID) | Identifies the specific execution run of a coordination graph. Stable for the duration of a single run. SHOULD be present on all execution-scoped events. |
| `leaderepoch` | Integer | The leader epoch at the time of event emission. Enables consumers to discard events from stale leaders. SHOULD be present when a leader-elected runtime emits the event. |
| `sequenceno` | Integer | Monotonically increasing sequence number within the scope of a single `runid`. MAY be used for ordering and gap detection in event logs. |
| `causationid` | String (UUID) | The `id` of the event that directly caused this event. SHOULD be set when a causal chain is traceable. |
| `correlationid` | String (UUID) | A correlation identifier grouping related events across causally independent paths. MAY be propagated from an external caller. |
| `sourcepod` | String | The pod or process identifier emitting the event. Informational. |
| `graphversion` | Integer | The version of the coordination graph at the time of event emission, as defined in the Graph IR specification. |

---

## 6. Event Type Naming Convention

UMAO event types MUST follow the reverse-DNS namespace convention defined by CloudEvents:

```
org.umao.coordination.<domain>.<event>
```

- `<domain>` MUST be a lowercase alphanumeric string identifying the subsystem (e.g., `graph`, `node`, `edge`, `flow`, `monitor`, `planner`, `output`, `execution`).
- `<event>` MUST be a lowercase string using underscores to separate words within the event name portion only (the attribute values — not the attribute names — may use underscores per CloudEvents convention for type strings).
- Custom extensions SHOULD use a sub-namespace: `org.umao.coordination.<domain>.<subdomain>.<event>`.

Implementations MUST NOT use any other namespace root for UMAO lifecycle events.

---

## 7. Lifecycle Event Types

The following event types are defined by this specification. All use the `org.umao.coordination.` prefix.

| Event Type | Description |
|---|---|
| `org.umao.coordination.graph.created` | A coordination graph has been created and is ready for execution. |
| `org.umao.coordination.node.state_changed` | A node within the graph has transitioned to a new execution state. |
| `org.umao.coordination.node.completed` | A node has completed execution successfully. |
| `org.umao.coordination.node.failed` | A node has failed execution. Guard retry budget may or may not be exhausted. |
| `org.umao.coordination.node.input_required` | A node is paused and requires external input to continue. This is a non-terminal state. |
| `org.umao.coordination.edge.data_flow` | Data has flowed across an edge from a source port to a target port. |
| `org.umao.coordination.flow.decision` | A flow control decision has been made at a FlowControl node. |
| `org.umao.coordination.graph.patched` | A hot-patch operation has been applied to the coordination graph. |
| `org.umao.coordination.monitor.quality_assessed` | The Monitor node has completed a quality assessment on observations. |
| `org.umao.coordination.planner.feedback` | The planner has emitted feedback based on execution results or monitor output. |
| `org.umao.coordination.output.produced` | A final output artifact has been produced by the coordination run. |
| `org.umao.coordination.execution.complete` | The coordination run has reached a terminal state: either Completed or Failed. See Section 9. |
| `org.umao.coordination.execution.terminated` | The coordination run was stopped due to an external termination signal. See Section 9. |

---

## 8. Wire Mode

Conformant UMAO boundary adapters MUST use **structured JSON mode** as defined by the CloudEvents JSON Event Format specification. In structured mode, the entire CloudEvents envelope — including all attributes and the `data` field — is serialized as a single JSON object.

Binary mode is not specified in this version of the UMAO CloudEvents Boundary Profile. Implementations MUST NOT assume binary mode support from conformant consumers.

The `Content-Type` HTTP header for boundary-transported envelopes MUST be `application/cloudevents+json`.

---

## 9. Terminal Event Semantics

UMAO coordination runs have the following terminal event rules:

### 9.1 Execution Complete

`org.umao.coordination.execution.complete` is emitted when a coordination run has reached a finalized terminal state. Finalized terminal states are:

- **Completed**: All nodes executed successfully and the graph reached its natural end state.
- **Failed**: One or more nodes failed and no recovery path remains (guard budgets exhausted, no fallback edges applicable).

An `execution.complete` event MUST carry a `data` field indicating the terminal state (`"Completed"` or `"Failed"`).

### 9.2 Execution Terminated

`org.umao.coordination.execution.terminated` is emitted when a coordination run is stopped due to an external termination signal (e.g., operator cancellation, budget enforcement, or external stop command).

- A terminated run MUST emit `execution.terminated`.
- A terminated run MUST NOT emit `execution.complete`.
- `execution.terminated` and `execution.complete` are mutually exclusive for any given `runid`.

### 9.3 Paused (Input Required) Runs

`org.umao.coordination.node.input_required` indicates a node is paused awaiting external input. This is a **non-terminal** state. A paused run MUST NOT emit `execution.complete` or `execution.terminated` until the run resumes and reaches a terminal condition.

---

## 10. Example Envelope

The following is a conformant example of an UMAO CloudEvents boundary envelope in structured JSON mode:

```json
{
  "specversion": "1.0",
  "id": "01926e4b-7d3f-7a2c-b8a9-d4e2f3c1a0b5",
  "source": "urn:umao:coordination:runtime:pod-42",
  "type": "org.umao.coordination.node.completed",
  "time": "2025-03-26T14:30:00.000Z",
  "subject": "delegate-node-7",
  "datacontenttype": "application/json",
  "dataschema": "https://spec.umao.org/schemas/1.0/node-completed.json",
  "coordinationid": "01926e4b-0001-7a2c-b8a9-d4e2f3c1a0b5",
  "runid": "01926e4b-0002-7a2c-b8a9-d4e2f3c1a0b5",
  "leaderepoch": 3,
  "sequenceno": 42,
  "causationid": "01926e4b-7d3e-7a2c-b8a9-d4e2f3c1a0b4",
  "correlationid": "01926e4b-0000-7a2c-b8a9-d4e2f3c1a0b5",
  "sourcepod": "coord-runtime-pod-42",
  "graphversion": 5,
  "data": {
    "fb_id": "delegate-node-7",
    "cfb_type": "Delegate",
    "output_port": "task_results",
    "result_summary": "Task delegation completed successfully."
  }
}
```

---

## 11. Conformance

A conformant UMAO CloudEvents boundary emitter:

1. MUST include all mandatory fields defined in Section 3 on every emitted envelope.
2. MUST use the structured JSON wire mode as defined in Section 8.
3. MUST use event types that follow the naming convention defined in Section 6.
4. MUST use only the lifecycle event types defined in Section 7 for standard UMAO coordination events.
5. MUST adhere to the terminal event semantics defined in Section 9, including the mutual exclusivity of `execution.complete` and `execution.terminated`.
6. MUST use only lowercase alphanumeric strings (no underscores or hyphens) for UMAO extension attribute names.
7. MUST set `specversion` to `"1.0"`.

A conformant UMAO CloudEvents boundary consumer:

1. MUST reject envelopes missing any mandatory field defined in Section 3.
2. MUST treat `execution.complete` and `execution.terminated` as mutually exclusive for a given `runid`.
3. MUST NOT treat a `node.input_required` event as a terminal event.
4. SHOULD use `leaderepoch` to discard or flag events from stale leaders when leader election is in use.
