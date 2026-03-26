# UMAO Architecture Overview

> **Non-normative.** This document describes the architectural structure of UMAO. The normative specification is in `spec/`.

---

## 1. Protocol Stack

UMAO is positioned as a coordination layer above agent communication protocols and below application-level goal management. The diagram below shows where UMAO fits relative to the surrounding protocol landscape.

```mermaid
flowchart TD
    App[Application Layer\nGoals & Tasks]
    UMAO[UMAO Coordination Layer\nPrimitives + Graph IR]
    A2A[A2A Protocol Layer\nTask/Message/AgentCard]
    MCP[MCP Tool Layer\nTool/Resource]
    Transport[Transport Layer\nHTTP / SSE / JSON-RPC 2.0]

    App --> UMAO
    UMAO --> A2A
    A2A --> Transport
    MCP --> Transport
```

**Layer responsibilities:**

| Layer | Answers the question |
|-------|---------------------|
| Application | What goal should be achieved? |
| UMAO | Which agents, in what order, with what policy? |
| A2A | How does one agent invoke another? |
| MCP | How does an agent access a tool or resource? |
| Transport | How are bytes moved between processes? |

UMAO does not replace A2A or MCP — it depends on them. A UMAO Delegate node resolves to an A2A `tasks/send` or `message/send` call at runtime. A UMAO-aware agent may use MCP tools internally. The coordination structure lives at the UMAO layer; the protocol mechanics live at the layers below.

---

## 2. Two-Phase Graph Model

UMAO execution is organized into two distinct phases. The LLM planner produces a raw graph; the normalization layer transforms it into an executable graph. Only the normalized graph is handed to the executor.

```mermaid
flowchart TD
    P[Planner LLM] -->|raw planner graph\nDelegate nodes only| RG[Raw Graph]
    RG --> N[Normalization Layer]
    N -->|injects Monitor/FlowControl anchors\nverifies Delegate bindings| NG[Normalized Graph]
    NG --> E[Executor / Orchestrator]
```

### Raw Planner Graph

The planner outputs a graph that contains `Delegate` nodes (and optionally `Select` and `Aggregate` nodes) representing the work to be done. The planner is not responsible for infrastructure concerns such as monitoring or policy enforcement — it focuses exclusively on the task decomposition.

Key properties of the raw planner graph:
- Contains only task-oriented primitives (`Select`, `Delegate`, `Aggregate`).
- May contain invalid bindings or missing guard conditions that normalization will resolve or reject.
- Is not directly executable — it must pass through normalization first.

### Normalization Layer

The normalization layer is responsible for:

1. **Schema validation** — reject graphs that do not conform to `schemas/graph-ir.schema.json`.
2. **Agent binding verification** — confirm that every `target_agent` in a `Delegate` node resolves to a known agent in the registry.
3. **Anchor injection** — add `Monitor` and `FlowControl` anchor nodes with appropriate observation edges.
4. **Guard defaulting** — apply default guard values (`retry`, `budget_usd`, `timeout_ms`) where the planner omitted them.
5. **Version stamping** — set or verify `meta.spec_version`.

The normalized graph is the *contract* between the coordination layer and the executor. Once normalized, the graph is immutable except through explicit hot-patch operations initiated by `FlowControl`.

### Executor / Orchestrator

The executor walks the normalized graph, fires nodes whose input dependencies are satisfied, collects outputs, and routes them to downstream nodes according to the edge topology. It is responsible for:

- Respecting `guard` conditions (retry limits, budget caps, timeouts).
- Emitting CloudEvents for every state transition.
- Applying `next_coord_action` directives from `FlowControl` (including hot-patch operations).

---

## 3. Primitive Flow

The following diagram illustrates a typical primitive flow combining Select, Delegate, Aggregate, and infrastructure anchors.

```mermaid
flowchart LR
    S[Select] --> D1[Delegate\nWorker A]
    S --> D2[Delegate\nWorker B]
    D1 --> A[Aggregate]
    D2 --> A
    A --> D3[Delegate\nSynthesizer]
    M([Monitor\nanchor]) -.->|observes| D1
    M -.->|observes| D2
    FC([FlowControl\nanchor]) -.->|routes on anomaly| A
```

**Flow description:**

1. **Select** evaluates available agents and outputs a `selected_agents` list with per-agent rationale.
2. Two **Delegate** worker nodes execute in parallel (connected via `"kind": "parallel"` edges from Select).
3. **Aggregate** collects the two worker results using the `collect` strategy.
4. A final **Delegate** synthesizer receives the aggregated output and produces the final result.
5. The **Monitor** anchor observes both worker Delegates throughout execution, emitting anomaly events if budget or latency thresholds are exceeded.
6. The **FlowControl** anchor receives anomaly events and decides whether to continue, halt, or patch the graph.

---

## 4. Event Log Structure

Every state transition in the executor emits a CloudEvents envelope. The sequence of events for a simple two-node sequential pipeline looks like:

```
run.started             (graph_id, run_id, version)
node.started            (DELEGATE_RESEARCH)
node.completed          (DELEGATE_RESEARCH, output, duration_ms, budget_used)
node.started            (DELEGATE_SYNTHESIS)
node.completed          (DELEGATE_SYNTHESIS, output, duration_ms, budget_used)
run.completed           (total_duration_ms, total_budget_used)
```

If the Monitor detects an anomaly during execution, additional events are interspersed:

```
monitor.anomaly_detected  (observed_node, anomaly_type, severity)
flowcontrol.evaluated     (action, reason)
graph.patched             (ops[])
```

The full event type namespace is `org.umao.coordination.*`. See `spec/umao-cloudevents-profile.md` for the complete list of lifecycle event types and their required extension attributes.
