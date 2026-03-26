# UMAO Primer

> **Non-normative.** This document provides introductory context and design rationale. The normative specification is in `spec/`.

---

## 1. What Is UMAO?

UMAO (Unified Multi-Agent Orchestration) is a coordination layer that sits above agent communication protocols such as A2A and tool-access protocols such as MCP. It defines five composable primitives — **Select**, **Delegate**, **Aggregate**, **Monitor**, and **FlowControl** — and a portable **Graph IR** that encodes how those primitives connect into an executable workflow. Human-in-the-loop and external control patterns are achieved through composition of these primitives (Delegate with `input_required` + FlowControl `escalate`), not via a dedicated primitive. Rather than hard-coding orchestration logic inside individual agents or inside a specific runtime framework, UMAO separates *what work to do* (the planner's responsibility) from *how to coordinate that work* (the runtime's responsibility). The result is a structured, auditable, and transport-agnostic coordination contract that any conformant runtime can execute.

---

## 2. Why UMAO?

### The Problem

Multi-agent orchestration is hard to get right in practice. Common failure modes include:

- **Implicit coupling** between agents: task routing logic embedded in agent code, making it impossible to change the topology without redeploying agents.
- **Unauditable decision paths**: no structured record of which agent did what and why, making post-hoc analysis or debugging almost impossible.
- **Framework lock-in**: orchestration logic written against a specific library (LangGraph, AutoGen, CrewAI) that cannot easily be ported, introspected, or governed.
- **No structured policy layer**: budget overruns, quality plateaus, and anomalies are handled ad-hoc inside agent prompts rather than via a first-class policy primitive.

### The Solution

UMAO addresses these problems through three mechanisms:

1. **Structured primitives with typed ports.** Each primitive defines its inputs, outputs, and guard conditions explicitly. There is no ambiguity about what a node consumes or produces.
2. **Graph topology as a first-class artifact.** The coordination plan is serialized as a Graph IR document, making it inspectable, diffable, hot-patchable, and auditable independently of any specific runtime.
3. **Event-first observability.** Every state transition is emitted as a CloudEvents envelope, providing a complete and structured event log from which any coordination history can be reconstructed.

---

## 3. Protocol Stack Position

UMAO occupies the coordination layer between application-level goals and transport-level protocols:

```
Application Layer       — goals, tasks, user intent
UMAO Coordination       — primitives, graph IR, coordination policy
A2A Protocol Layer      — Task/Message/AgentCard over HTTP/SSE
MCP Tool Layer          — Tool/Resource over stdio or HTTP
Transport Layer         — HTTP, SSE, JSON-RPC 2.0
```

A2A provides the mechanism for one agent to invoke another. MCP provides the mechanism for agents to access tools and resources. UMAO provides the mechanism for deciding *which* agents to invoke, *in what order*, *with what budget*, and *what to do when things go wrong* — without embedding that logic inside any individual agent.

---

## 4. Core Concepts

### Primitives

| Primitive | Role |
|-----------|------|
| **Select** | Queries the agent registry and returns agents matching specified capabilities. Branch routing is an edge-level concern via guard conditions. |
| **Delegate** | Sends a task to a specific agent and collects its result. The workhorse of most graphs. |
| **Aggregate** | Collects outputs from multiple upstream nodes and combines them according to a strategy (`collect_only`, `vote`, `llm_synthesize`). Readiness is determined by incoming `depends_on` edges. |
| **Monitor** | An infrastructure anchor that observes coordination state via structural detectors (execution failures, budget pressure, loop pressure) and/or user-defined watch conditions, and emits structured anomaly events. |
| **FlowControl** | An infrastructure anchor that receives anomaly events and graph state. Carries two policy surfaces: SchedulingPolicy (concurrency, retry, join) and ReactionPolicy (anomaly routing rules). Emits a `next_coord_action` directive (forward, loop, branch, escalate, or patch). |

### Two-Phase Graph Model

UMAO execution is split into two phases:

1. **Raw Planner Graph.** The LLM planner emits a graph containing only `Delegate` (and optionally `Aggregate` and `Select`) nodes. This graph describes *what work* should be done.
2. **Normalized Executable Graph.** A normalization layer validates the planner graph, injects `Monitor` and `FlowControl` anchor nodes, verifies agent bindings, and produces a graph that is safe to execute. Only normalized graphs are executed by the runtime.

### Event Log

Every state transition — node started, node completed, anomaly detected, patch applied, run completed — is emitted as a CloudEvents envelope with UMAO extension attributes (`coordinationid`, `runid`, `sequenceno`, etc.). These events form an append-only log that fully captures coordination history.

---

## 5. Design Rationale

### Handler/Adapter Separation for Delegate

The `Delegate` primitive does not contain protocol-specific logic. It specifies a `target_agent` and a `role`, and it is the runtime's responsibility to resolve those to an actual A2A endpoint and issue the appropriate transport call. This separation means the coordination graph remains valid across different transport implementations, and agents can be swapped out without changing the graph topology.

### Collect-Only Default for Aggregate

The default strategy for `Aggregate` is `collect_only` — gather all upstream results into a list without merging or voting. More advanced strategies (`vote`, `merge`) are opt-in. This default choice prioritizes determinism and auditability: a collected list is a complete and lossless record of what every upstream agent produced, whereas a merge or vote operation discards information. Downstream nodes (typically a synthesis Delegate) can then decide how to interpret the collected results, keeping that decision inside the LLM where it belongs.

### Event-First Monitoring

`Monitor` does not expose a query interface. It emits anomaly events. This design keeps the monitoring primitive stateless from the perspective of the graph topology and ensures that all observation data flows through the same event log as coordination state. A `Monitor` node that has not emitted any events has, by definition, observed nothing anomalous — consumers do not need to poll or query it.

### Canonical `next_coord_action` Envelope

`FlowControl` outputs a single, strongly-typed `next_coord_action` object whose `action` field is an enum (`forward`, `loop`, `branch`, `escalate`, `patch`). This canonical shape ensures that the runtime can parse and dispatch coordination decisions deterministically, without relying on free-text LLM output. Policy gating (e.g., `allowed_patch_ops`) is declared in the `FlowControl` traits, not inside an LLM prompt, providing a hard boundary between AI judgment and operational policy.

### CloudEvents at Boundaries

UMAO uses CloudEvents for all coordination state that crosses a runtime boundary (e.g., SSE streams to clients or to external monitoring systems). CloudEvents provides a standard envelope that is interoperable with existing observability infrastructure (OpenTelemetry collectors, event buses, audit log systems) without requiring changes to the internal coordination contracts.

---

## 6. Design Patterns

UMAO's five primitives can express every well-known multi-agent orchestration pattern through three structural motifs: **chains** (sequential Delegate nodes), **fan-out/fan-in** (FlowControl + parallel Delegates + Aggregate), and **loops with guards** (Select/Monitor + FlowControl cycles). Human-in-the-loop emerges from composition of Delegate (`input_required`) and FlowControl (`escalate`), not from a dedicated primitive.

For a complete walkthrough of nine patterns — Sequential Workflow, Concurrent Agents, Handoffs, Mixture of Agents, Reflection, Multi-Agent Debate, Group Chat, Code Execution, and Human-in-the-Loop — with Graph IR examples and Mermaid diagrams, see **[Design Patterns](design-patterns.md)**.

---

## 7. Getting Started

- **Specification:** `spec/` — normative documents defining each primitive and the Graph IR
- **Schemas:** `schemas/` — JSON Schema files for Graph IR and primitive contracts validation
- **Examples:** `examples/` — complete, validated Graph IR examples for common patterns
- **Conformance:** `conformance/` — test cases and fixtures for validating implementations
- **Primer:** `primer/` — non-normative guides, architecture overview, comparisons, and design patterns

### Additional Primer Documents

- **[Feature Overview](feature-overview.md)** — consolidated feature/capability matrix for UMAO 1.0
- **[Research Sources](research-sources.md)** — intellectual heritage, bibliography, and research-to-spec mapping
- **[Future Directions](future-directions.md)** — open research questions and extension points beyond 1.0
