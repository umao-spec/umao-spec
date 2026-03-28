# UMAO A2A Protocol Binding — Version 1.0.0-preview.1

## Abstract

This document specifies the normative binding between the Unified Multi-Agent Orchestration (UMAO) coordination layer and the Agent-to-Agent (A2A) communication protocol. It defines how UMAO coordination sessions, primitives, state transitions, and runtime events map to A2A Tasks, Messages, AgentCards, and SSE streaming, enabling interoperable multi-agent coordination over A2A transport.

## Status of This Document

This document is a **Community Preview** specification published under the Community Specification License 1.0.

Feedback and contributions are welcome through the issue tracker and pull request process described in `CONTRIBUTING.md`.

## Table of Contents

1. [Overview](#1-overview)
2. [Notations and Terminology](#2-notations-and-terminology)
   - 2.1 [Notational Conventions](#21-notational-conventions)
   - 2.2 [Terminology](#22-terminology)
3. [Natural Alignment](#3-natural-alignment)
4. [Task Lifecycle Mapping](#4-task-lifecycle-mapping)
   - 4.1 [Coordination Session to A2A Task](#41-coordination-session-to-a2a-task)
   - 4.2 [UMAO Execution State to A2A TaskStatus](#42-umao-execution-state-to-a2a-taskstatus)
   - 4.3 [External Termination](#43-external-termination)
5. [Delegate Primitive and A2A Communication](#5-delegate-primitive-and-a2a-communication)
   - 5.1 [Delegate-to-Task Correspondence](#51-delegate-to-task-correspondence)
   - 5.2 [Transport Adapter Separation](#52-transport-adapter-separation)
   - 5.3 [Target Agent Resolution](#53-target-agent-resolution)
6. [Agent Discovery via AgentCard](#6-agent-discovery-via-agentcard)
   - 6.1 [AgentCard as UMAO Capability Registry](#61-agentcard-as-umao-capability-registry)
   - 6.2 [Capability Advertisement](#62-capability-advertisement)
   - 6.3 [Planner Use of AgentCard](#63-planner-use-of-agentcard)
7. [SSE Streaming Integration](#7-sse-streaming-integration)
   - 7.1 [UMAO Events as A2A SSE Frames](#71-umao-events-as-a2a-sse-frames)
   - 7.2 [Terminal Events](#72-terminal-events)
8. [CloudEvents at Boundaries](#8-cloudevents-at-boundaries)
   - 8.1 [Event Type Mapping](#81-event-type-mapping)
   - 8.2 [Termination Event Requirements](#82-termination-event-requirements)
9. [Conformance](#9-conformance)
   - 9.1 [Required Behaviors](#91-required-behaviors)
   - 9.2 [Prohibited Behaviors](#92-prohibited-behaviors)
   - 9.3 [Recommended Behaviors](#93-recommended-behaviors)

---

## 1. Overview

A2A is the communication standard — it specifies **how** agents talk: request/response, streaming, task lifecycle, and capability advertisement. UMAO is the coordination layer — it specifies **what** agents do together: selection, delegation, aggregation, monitoring, and flow control across a directed graph of coordination function blocks.

UMAO operates **above** A2A transport. UMAO does not replace A2A; it uses A2A as the carrier for coordination instructions and results. An implementation that does not use A2A transport may still conform to the UMAO Core specification. This document defines the OPTIONAL but RECOMMENDED A2A binding for implementations that do use A2A as their inter-agent transport.

The boundary between UMAO and A2A is strictly enforced: UMAO primitive contracts define the coordination semantics and I/O shapes; A2A defines the wire format and transport semantics. These concerns MUST NOT be entangled within a single implementation layer.

---

## 2. Notations and Terminology

### 2.1 Notational Conventions

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in [RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119).

### 2.2 Terminology

**A2A** — The Agent-to-Agent protocol. An HTTP/JSON-RPC 2.0/SSE-based protocol for agent communication, defining AgentCard, Task, Message, and streaming semantics.

**A2A Task** — A unit of work tracked by the A2A protocol with a defined lifecycle (`submitted`, `working`, `input-required`, `completed`, `failed`, `canceled`).

**A2A TaskStatus** — The current state of an A2A Task, represented as a string enumeration in the A2A protocol.

**AgentCard** — A structured JSON document exposed by an A2A-conformant agent that declares its capabilities, supported methods, and metadata.

**Coordination Session** — A UMAO execution instance corresponding to a single traversal of a Graph IR. A coordination session has a unique session identifier and tracks the execution state of all primitive nodes.

**UMAO Execution State** — One of: `Pending`, `Running`, `Completed`, `Failed`, `Terminated`, `Paused`.

**Coordination Function Block (CFB)** — One of the five UMAO primitives: Select, Delegate, Aggregate, Monitor, FlowControl.

**Delegate Node** — A CFB of type `Delegate`. Each Delegate node corresponds to a delegation operation directed at a target agent.

**External Termination** — A signal delivered to the UMAO runtime from outside the coordination session (e.g., a human operator command) that can terminate execution. Handled via the coordinator's `ExecutionHooks` interface (implementation-defined). See `spec/umao-core.md` §7.3.

**Graph IR** — The UMAO Graph Intermediate Representation. A JSON document encoding a coordination topology as a directed graph of CFB nodes and typed edges. Defined normatively in `spec/umao-graph-ir.md`.

**Planner** — The component responsible for constructing a raw planner graph (Delegate-only) or a normalized graph from a user intent or programmatic specification.

**SSE** — Server-Sent Events. An HTTP-based unidirectional streaming protocol used by A2A for streaming task progress and events.

**Transport Adapter** — An implementation-layer component that translates UMAO primitive I/O contracts to and from A2A wire-format calls.

**UMAO spec version marker** — The string `"umao-1.0"` stored in `meta.spec_version` of a Graph IR document. This is the canonical on-wire version identifier for this specification.

---

## 3. Natural Alignment

UMAO coordination concepts align naturally with A2A protocol constructs. This alignment is the foundation of the binding defined in this document:

| UMAO Concept | A2A Construct | Alignment |
|---|---|---|
| Coordination Session | A2A Task | A single coordination session maps to a single top-level A2A Task |
| Primitive I/O | A2A Message | UMAO primitive inputs and outputs are carried as A2A Message content |
| Agent Capability Discovery | A2A AgentCard | UMAO agent pool population and Delegate target resolution use AgentCard |
| Runtime Coordination Events | A2A SSE Streaming | `org.umao.coordination.*` CloudEvents map to A2A SSE data frames |
| External Termination | A2A Task cancellation or metadata | Termination signals map to A2A `failed` or `canceled` status with UMAO metadata |

This alignment means that an A2A-conformant agent runtime can host UMAO coordination sessions without introducing a separate transport layer. The UMAO coordination semantics extend A2A rather than conflicting with it.

---

## 4. Task Lifecycle Mapping

### 4.1 Coordination Session to A2A Task

A UMAO coordination session MUST be represented as an A2A Task when the A2A binding is in use. The A2A Task identifier SHOULD be used as the coordination session identifier or MUST be stored in the coordination session metadata to enable correlation.

A coordination session spans the full execution of a Graph IR: from graph submission through the terminal event (`execution.complete` or `execution.terminated`).

### 4.2 UMAO Execution State to A2A TaskStatus

The following mapping MUST be applied by an implementation conforming to this binding:

| UMAO Execution State | A2A TaskStatus | Notes |
|---|---|---|
| `Pending` | `submitted` | Graph received, not yet executing |
| `Pending` (enqueued) | `working` | Accepted and queued for execution |
| `Running` | `working` | Active graph traversal in progress |
| `Completed` | `completed` | All terminal nodes resolved without error |
| `Failed` | `failed` | Unrecoverable error; see A2A Task `message` for detail |
| `Terminated` | `failed` | External termination; see Section 4.3 |
| `Paused` | `input-required` | Execution suspended awaiting human or system input |

Implementations MUST NOT map `Terminated` to `canceled` unless the originating termination signal was issued by the same client that owns the A2A Task. Termination by an external operator MUST be mapped to `failed` with the reason encoded in the task metadata.

### 4.3 External Termination

When execution transitions to `Terminated` due to an external termination signal:

1. The A2A TaskStatus MUST be set to `failed`.
2. The A2A Task `message` field SHOULD contain a human-readable description of the termination reason.
3. The A2A Task metadata MUST include a `umao_termination_reason` field containing the termination reason string from the control signal.
4. The implementation MUST emit an `org.umao.coordination.execution.terminated` CloudEvent as defined in Section 8.2.

The `Paused` state (`input-required`) is reversible. A coordination session in `Paused` state MUST resume as `Running` when the required input is supplied via the A2A `tasks/send` or equivalent method, without requiring re-submission of the full graph.

---

## 5. Delegate Primitive and A2A Communication

### 5.1 Delegate-to-Task Correspondence

Each Delegate CFB node in an executing Graph IR corresponds to one A2A outbound task operation. When the execution runtime processes a Delegate node:

1. The runtime MUST issue an A2A `tasks/send` (or equivalent streaming subscribe) call to the target agent identified by the Delegate node's `target_agent` trait.
2. The Delegate node's input envelope (per `DelegateInput` contract) MUST be transmitted as the A2A Message content.
3. The A2A Task response or streamed result MUST be mapped back to the `DelegateOutput` contract before passing to downstream nodes.
4. The Delegate node's `guard.timeout_ms` MUST be enforced as the A2A request timeout. If the A2A call does not complete within `timeout_ms`, the Delegate node MUST transition to `Failed`.

The one-to-one correspondence between Delegate nodes and A2A task operations is normative. A single Delegate node MUST NOT fan out into multiple A2A tasks unless the node's traits explicitly specify a multi-delegation mode (which is out of scope for this version).

### 5.2 Transport Adapter Separation

The UMAO primitive contract for Delegate defines only:

- The I/O envelope shapes (`DelegateInput`, `DelegateOutput`)
- The `target_agent` binding in node traits
- The guard conditions (`retry`, `budget_usd`, `timeout_ms`)

The A2A wire-format operations (`tasks/send`, JSON-RPC framing, SSE subscription management, authentication) MUST be implemented in a **Transport Adapter** layer that is separate from the primitive contract implementation.

An implementation MUST NOT embed A2A method names, JSON-RPC identifiers, HTTP headers, or SSE parsing logic within the Delegate primitive contract implementation. Violations of this separation invalidate A2A binding conformance for this primitive.

This separation enables the same Delegate primitive contract to operate over different transports (A2A, MCP, gRPC) without modifying the coordination primitive logic.

### 5.3 Target Agent Resolution

The Delegate node trait `target_agent` contains an agent identifier. Before execution, the runtime MUST resolve this identifier to a callable endpoint using the agent discovery mechanism described in Section 6.

If `target_agent` cannot be resolved to a registered agent at execution time, the Delegate node MUST transition to `Failed` and MUST NOT silently skip the delegation.

---

## 6. Agent Discovery via AgentCard

### 6.1 AgentCard as UMAO Capability Registry

UMAO agent discovery uses the A2A AgentCard as the canonical capability advertisement format. An AgentCard is a structured JSON document exposed at the agent's well-known endpoint (e.g., `/.well-known/agent.json`) and declares the agent's capabilities, supported methods, and metadata.

The UMAO runtime MAY maintain a local cache of discovered AgentCards. Cached entries MUST be refreshed at intervals appropriate to the deployment environment and SHOULD be invalidated when the agent signals an update.

### 6.2 Capability Advertisement

An agent that implements UMAO coordination primitives SHOULD declare a UMAO capability entry in its AgentCard `capabilities` field. The RECOMMENDED form is:

```json
{
  "id": "umao-coordination",
  "description": "Supports UMAO coordination primitive inputs as defined in umao-spec 1.0",
  "version": "1.0"
}
```

This declaration is advisory. Its presence SHOULD be used by the UMAO planner as a signal that the agent can accept UMAO-structured `DelegateInput` envelopes. Its absence does not preclude the agent from being used as a Delegate target; the planner MAY delegate to any A2A-conformant agent and wrap the input using a compatible envelope transformation.

### 6.3 Planner Use of AgentCard

The UMAO planner uses AgentCard discovery for two purposes:

1. **Agent Pool Population for Select Reasoning** — The planner populates the candidate pool for Select CFB nodes by querying discovered AgentCards and filtering by capability, role, or topic affinity as specified in the Select node traits.

2. **Delegate Target Binding** — When the planner produces a raw planner graph with unresolved `target_agent` placeholders, it resolves those placeholders against the discovered AgentCard registry during the graph normalization phase. The resolved value MUST be a stable agent identifier (e.g., a URI, DNS name, or registry key) that the Transport Adapter can route to.

The planner MUST NOT hard-code agent identifiers in Graph IR documents intended for cross-environment deployment. Dynamic resolution via AgentCard discovery is the normative approach.

---

## 7. SSE Streaming Integration

### 7.1 UMAO Events as A2A SSE Frames

When a UMAO coordination session is initiated via an A2A streaming subscription (`tasks/sendSubscribe` or equivalent), the runtime MAY stream coordination events to the client as A2A SSE data frames.

Each SSE frame carries a single `org.umao.coordination.*` CloudEvent encoded as a JSON object in the `data` field. The CloudEvent encoding MUST follow the JSON event format defined in the CloudEvents specification.

The A2A SSE stream for a UMAO coordination session SHOULD include, at minimum:

- An `org.umao.coordination.graph.created` event when graph execution begins
- One `org.umao.coordination.node.completed` or `org.umao.coordination.node.failed` event for each CFB node as it resolves
- A terminal event (`org.umao.coordination.execution.complete` or `org.umao.coordination.execution.terminated`) when the session ends

Additional intermediate events (e.g., `org.umao.coordination.anomaly.detected`) MAY be streamed between primitive events.

### 7.2 Terminal Events

A UMAO SSE stream is considered closed when the client receives either:

- `org.umao.coordination.execution.complete` — Normal termination. The stream MUST close after this event is emitted.
- `org.umao.coordination.execution.terminated` — Abnormal termination due to an external termination signal, unrecoverable error, or budget exhaustion. The stream MUST close after this event is emitted.

After a terminal event, the runtime MUST NOT emit further SSE frames on the same stream. The A2A TaskStatus MUST be updated to `completed` or `failed` (respectively) before the stream connection is closed.

Clients MUST treat receipt of a terminal CloudEvent as authoritative regardless of the A2A Task status at the time of receipt, in case of transient status propagation delays.

---

## 8. CloudEvents at Boundaries

### 8.1 Event Type Mapping

The following `org.umao.coordination.*` CloudEvents types are defined for use as A2A SSE data frames. Full attribute definitions are in `spec/umao-cloudevents-profile.md`.

| CloudEvent Type | Trigger | A2A SSE Role |
|---|---|---|
| `org.umao.coordination.graph.created` | Graph execution begins | Session open |
| `org.umao.coordination.node.completed` | A CFB node resolves successfully | Progress |
| `org.umao.coordination.node.failed` | A CFB node fails | Error progress |
| `org.umao.coordination.node.input_required` | A node requires human/system input | Pause |
| `org.umao.coordination.graph.failed` | Graph terminates with failed nodes | Error terminal |
| `org.umao.coordination.monitor.quality_assessed` | Monitor primitive detects anomaly | Diagnostic |
| `org.umao.coordination.output.produced` | A declared graph output is captured | Progress |
| `org.umao.coordination.execution.complete` | All terminal nodes resolved | Terminal |
| `org.umao.coordination.execution.terminated` | External termination signal received | Terminal |

The `specversion` attribute of all UMAO CloudEvents at runtime boundaries MUST be `"1.0"` (CloudEvents specification version). The `umao_spec_version` extension attribute MUST be `"umao-1.0"`.

### 8.2 Termination Event Requirements

An implementation MUST emit `org.umao.coordination.execution.terminated` when execution ends due to an external termination signal. This event is normatively REQUIRED (not optional) in the A2A binding when any of the following occur:

- A human operator issues a stop/cancel command to the coordination runtime
- The `budget_usd` guard on any node or the session-level budget is exhausted
- An unrecoverable system error prevents execution from continuing and the session cannot be retried

The `org.umao.coordination.execution.terminated` CloudEvent MUST include:

- `umao_termination_reason` (UMAO CloudEvents extension attribute): a machine-readable reason string
- `umao_session_id` (UMAO CloudEvents extension attribute): the coordination session identifier
- `data.reason`: a human-readable description of the termination cause
- `data.node_id`: the `fb_id` of the node at which termination occurred, if applicable

---

## 9. Conformance

### 9.1 Required Behaviors

An implementation that claims conformance to the UMAO A2A Protocol Binding MUST:

1. Implement the Task Lifecycle Mapping defined in Section 4, including the state table in Section 4.2 and the external termination requirements in Section 4.3.
2. Issue one A2A outbound task operation per Delegate CFB node during graph execution, as specified in Section 5.1.
3. Enforce `guard.timeout_ms` as the A2A request timeout for each Delegate node, as specified in Section 5.1.
4. Implement a Transport Adapter layer that is architecturally separate from primitive contract implementations, as required by Section 5.2.
5. Emit `org.umao.coordination.execution.terminated` when execution ends due to an external termination signal, as required by Section 8.2.
6. Close the SSE stream after a terminal CloudEvent, as specified in Section 7.2.
7. Set `A2A TaskStatus` to `failed` (not `canceled`) when execution is `Terminated` by an external operator, as specified in Section 4.3.

### 9.2 Prohibited Behaviors

An implementation conforming to this binding MUST NOT:

1. Embed A2A method names, JSON-RPC identifiers, or HTTP transport logic within primitive contract implementations.
2. Silently skip a Delegate node when `target_agent` cannot be resolved; it MUST fail the node.
3. Emit additional SSE frames after a terminal CloudEvent has been sent on a stream.
4. Map `Terminated` (by external operator) to A2A `canceled` status unless the terminating party is the same client that owns the A2A Task.
5. Omit `umao_termination_reason` from `org.umao.coordination.execution.terminated` events.

### 9.3 Recommended Behaviors

An implementation SHOULD:

1. Expose a UMAO capability entry in its AgentCard as described in Section 6.2.
2. Populate the agent pool for Select reasoning using AgentCard discovery rather than static configuration.
3. Refresh AgentCard cache entries at deployment-appropriate intervals.
4. Include at minimum the events listed in Section 7.1 in a UMAO SSE stream.
5. Use the coordination session identifier as or derive it from the A2A Task identifier to enable end-to-end correlation.
