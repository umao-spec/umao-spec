# Comparison with Other Orchestration Approaches

> **Non-normative.** This document provides context by comparing UMAO to related protocols and frameworks. It is intended to help readers understand where UMAO fits in the existing landscape, not to make competitive claims.

---

## Comparison Table

| Aspect | A2A | MCP | LangGraph | UMAO |
|--------|-----|-----|-----------|------|
| **Layer** | Communication | Tool access | Graph execution | Coordination |
| **Primitives** | Task / Message | Tool / Resource | Node / Edge | Select / Delegate / Aggregate / Monitor / FlowControl (5 primitives) |
| **State model** | Stateless per task | Stateless | Checkpoint-based | Append-only event log |
| **Transport** | HTTP / SSE | stdio / HTTP | In-process | Transport-agnostic |
| **Graph topology** | None | None | Explicit (Python) | Explicit (JSON IR) |
| **Policy layer** | None | None | Custom code | FlowControl primitive |
| **Normative conformance** | Yes | Yes | No | Yes |
| **LLM planner integration** | No | No | Partial | First-class (two-phase model) |
| **Observable event log** | Task history | None | None | CloudEvents per state transition |

---

## A2A (Agent-to-Agent Protocol)

A2A, published by Google, defines a standard wire protocol for one agent to invoke another via HTTP and SSE. It introduces three core abstractions: `AgentCard` (capability advertisement), `Task` (a unit of work with a lifecycle), and `Message` (a conversational turn). A2A is a *communication* protocol: it specifies how agents talk to each other, not how a coordinator decides which agents to involve or in what order.

UMAO depends on A2A at its transport boundary. When a UMAO Delegate node executes, the runtime issues an A2A `tasks/send` or `message/send` call to the target agent. UMAO is not a replacement for A2A — it is a coordination layer that sits above it, using A2A as the mechanism for cross-agent invocation.

---

## MCP (Model Context Protocol)

MCP, published by Anthropic, defines a standard interface for language models to access external tools and resources. It separates the *tool consumer* (the LLM) from the *tool provider* (the server), using a `Tool` and `Resource` abstraction over a stdio or HTTP transport. MCP operates at the level of individual tool calls within a single agent's context — it does not address multi-agent coordination.

UMAO does not replace MCP. An agent participating in a UMAO coordination graph may use MCP tools internally to fulfill its delegated task. MCP is a capability layer; UMAO is a coordination layer. They are complementary and non-overlapping.

---

## LangGraph

LangGraph, part of the LangChain ecosystem, provides a Python library for building stateful multi-agent workflows as directed graphs. Nodes are Python functions or agent invocations; edges define control flow; state is checkpointed using a persistence layer. LangGraph is expressive and widely used, but it is fundamentally a *framework* rather than a *protocol*: it has no normative specification, no schema-validated graph format, and no portability across runtimes. Graphs are Python code, not serializable artifacts.

UMAO complements LangGraph-style approaches by providing a normative, serializable, transport-agnostic coordination contract. A LangGraph implementation could, in principle, generate UMAO Graph IR as its output format, separating the planner's reasoning process (which may use LangGraph internally) from the coordination contract that is handed to the executor (which follows UMAO).

---

## AutoGen

AutoGen, from Microsoft Research, is a framework for building multi-agent conversations where agents communicate through structured message-passing. It emphasizes conversational patterns (two-agent, group chat, nested chat) and provides built-in support for human-in-the-loop interactions. AutoGen's coordination model is conversation-centric: the topology emerges from agent replies rather than being declared upfront.

UMAO takes a complementary but different stance: coordination topology is declared upfront in the Graph IR and is independent of the conversation content. This makes UMAO graphs inspectable and auditable before and after execution, whereas AutoGen's emergent conversation topology is only visible during or after a run. The two approaches are not mutually exclusive — an AutoGen agent could be one of the `target_agent` values in a UMAO Delegate node.

---

## CrewAI

CrewAI is a Python framework focused on role-based multi-agent collaboration. It introduces `Crew`, `Agent`, `Task`, and `Process` as its core abstractions, with sequential and hierarchical process modes. CrewAI is opinionated about agent roles and task assignment and provides a high-level API for defining crews of specialized agents.

Like LangGraph and AutoGen, CrewAI is a framework rather than a protocol. Its coordination logic is embedded in Python classes and is not independently serializable or verifiable. UMAO provides the normative layer that CrewAI-style role assignments could be expressed within: a `Crew` maps to a UMAO graph, a `CrewAI Agent` maps to a UMAO Delegate target, and the sequential or hierarchical process mode maps to a UMAO graph topology. A CrewAI implementation could emit UMAO Graph IR at the point of plan creation, gaining portability and auditability without changing its user-facing API.
