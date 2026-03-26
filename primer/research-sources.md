# Inspiration and Research Sources

> **Non-normative.** This document traces the intellectual heritage and research that informed the design of the UMAO specification. It is intended to help readers understand *why* UMAO looks the way it does and to credit the prior work that made it possible.

---

## 1. Design Lineage

UMAO sits at the intersection of three independent traditions: **industrial control theory** (composable function blocks with typed ports), **multi-agent AI frameworks** (patterns for agent coordination), and **protocol standardization** (interoperable wire formats for agent communication). Each tradition contributed specific ideas to the final design.

```
Industrial Control          Multi-Agent AI              Protocol Standards
(IEC 61131-3, 61499)        (Swarm, AutoGen, ADK,       (A2A, MCP, CloudEvents)
                             LangGraph, CrewAI)
        │                          │                           │
        │  typed ports,            │  coordination             │  wire format,
        │  composability,          │  patterns,                │  interoperability,
        │  guard conditions        │  LLM-first design         │  event envelopes
        │                          │                           │
        └──────────────┬───────────┘───────────────────────────┘
                       │
                   UMAO 1.0
            (primitives + Graph IR +
             event log + CloudEvents)
```

---

## 2. Industrial Control Heritage

### IEC 61131-3 — Programmable Logic Controller Standard

The IEC 61131-3 standard defines five PLC programming languages, of which the **Function Block Diagram (FBD)** language is UMAO's primary ancestor. Function Blocks provide:

- **Typed input/output ports** with explicit wiring — no implicit shared state
- **Internal state encapsulation** — outputs depend on inputs and accumulated state
- **Guard conditions** (EN/ENO) — conditional execution gating
- **Composability** — complex behavior from a small set of primitive block types

UMAO's five primitives with canonical port names, the `guard` object, and the graph-as-wiring-diagram model are directly adapted from FBD concepts.

**Reference:** IEC 61131-3:2013, *Programmable Controllers — Part 3: Programming Languages*. International Electrotechnical Commission.

### IEC 61499 — Event-Driven Distributed Function Blocks

IEC 61499 extends the Function Block concept to **event-driven, distributed** systems. Unlike IEC 61131-3's scan-cycle model, IEC 61499 Function Blocks execute in response to events and can be distributed across networked controllers. Key concepts adopted by UMAO:

- **Event-driven activation** rather than scan-cycle polling — UMAO nodes activate when upstream dependencies are satisfied, not on a fixed schedule
- **Distributed execution profiles** — IEC 61499's notion of Function Blocks running across multiple controllers maps directly to UMAO's three execution profiles (single-process, leader–follower, partitioned)
- **Application portability** — the same Function Block network can execute on different controller configurations, paralleling UMAO's transport-agnostic Graph IR

**Reference:** IEC 61499-1:2012, *Function Blocks — Part 1: Architecture*. International Electrotechnical Commission.

**Reference:** UniversalAutomation.org — industry consortium applying IEC 61499 to vendor-neutral, asset-centric automation.

---

## 3. Multi-Agent AI Frameworks

The six canonical multi-agent patterns that UMAO's primitives are designed to express were identified through study of the following frameworks and publications. Each framework contributed specific pattern insights.

### OpenAI Swarm

OpenAI's Swarm concept introduces **routines** (instruction sets for agents) and **handoffs** (tool-based transfers of control between agents). Swarm's key insight is that agent coordination can be modeled as stateless context-passing through messages, with handoff decisions made by the agents themselves via function calling.

**Influence on UMAO:** The handoff pattern maps to Select (choose the right agent) → Delegate (dispatch). Swarm's emphasis on minimal coordination overhead influenced UMAO's design philosophy of keeping primitives thin and composable rather than building a monolithic orchestration framework.

**Reference:** OpenAI, *Swarm* (2024). [github.com/openai/swarm](https://github.com/openai/swarm)

### Microsoft AutoGen

AutoGen provides a multi-agent conversation framework with explicit support for **Mixture of Experts** (orchestrator + specialist layers), **Multi-Agent Debate** (sparse pub/sub topology with rounds and majority vote), and **Reflection** (coder/reviewer cycles with session-scoped feedback).

**Influence on UMAO:** AutoGen's patterns directly motivated UMAO's fan-out/fan-in motif (FlowControl + parallel Delegates + Aggregate) and the loop-with-guard motif (Monitor + FlowControl cycle). The `vote` strategy in Aggregate draws from AutoGen's majority-consensus pattern. AutoGen's pub/sub topology for debate influenced the Monitor primitive's role as an event sensor rather than a query interface.

**Reference:** Wu, Q., et al., *AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation* (2023). Microsoft Research. [github.com/microsoft/autogen](https://github.com/microsoft/autogen)

### Google Agent Development Kit (ADK)

ADK provides a sequential agent pipeline with `output_key`-based state injection between steps. Its contribution is the cleanest expression of the "chain" pattern: fixed-order agents with deterministic data flow.

**Influence on UMAO:** The sequential pipeline pattern maps directly to a chain of Delegate nodes connected by `depends_on` edges. ADK's `output_key` concept influenced UMAO's `output_key` field on nodes, which determines where a node's output is stored in the coordination state.

**Reference:** Google, *Agent Development Kit* (2024). [google.github.io/adk-docs](https://google.github.io/adk-docs/)

### LangGraph

LangGraph models multi-agent workflows as directed graphs where nodes are Python functions and edges define conditional control flow. Its `StateGraph` abstraction, with typed state and checkpoint-based persistence, is the most graph-native framework in the landscape.

**Influence on UMAO:** LangGraph validated the graph-based coordination model and demonstrated that conditional edge routing (which UMAO implements via `conditional` edges with guard predicates) is sufficient to express complex branching logic. UMAO's `guard` conditions on edges are a schema-validated, portable analog of LangGraph's Python conditional edges.

**Reference:** LangChain, *LangGraph* (2024). [github.com/langchain-ai/langgraph](https://github.com/langchain-ai/langgraph)

### Anthropic — Building Effective Agents

Anthropic's guide distinguishes between **workflows** (fixed, predetermined sequences) and **agents** (autonomous, dynamic decision-making). It describes the **augmented LLM** pattern (retrieval + tools + memory) and coordination patterns including chaining, routing, parallelization, and orchestrator-workers.

**Influence on UMAO:** This guide reinforced the principle that coordination topology should be explicit and auditable — not emergent from agent conversation. UMAO's two-phase model (planner constructs the graph, executor traverses it) is a direct response to Anthropic's observation that "the most reliable" multi-agent patterns are those with structured, predictable control flow. The distinction between workflows and agents maps to UMAO's distinction between graph topology (deterministic) and agent behavior (stochastic).

**Reference:** Anthropic, *Building Effective Agents* (2024). [anthropic.com/research/building-effective-agents](https://www.anthropic.com/research/building-effective-agents)

### Microsoft Semantic Kernel

Semantic Kernel's unified orchestration API demonstrated that a single coordination abstraction can wrap multiple agent interaction patterns. Its approach of providing a common API surface across sequential, parallel, and hierarchical modes influenced UMAO's goal of expressing all patterns through five composable primitives rather than pattern-specific APIs.

**Reference:** Microsoft, *Semantic Kernel Agent Orchestration* (2024). [learn.microsoft.com/semantic-kernel](https://learn.microsoft.com/en-us/semantic-kernel/)

---

## 4. Research Papers

### Mixture-of-Agents (MoA)

The MoA architecture proposes a layered approach where multiple "proposer" agents generate independent outputs that are then synthesized by an "aggregator" agent. This structure achieves results competitive with frontier models by leveraging diverse agent perspectives.

**Influence on UMAO:** MoA maps directly to UMAO's fan-out/fan-in motif: parallel Delegate nodes (proposers) → Aggregate (`collect_only`) → Delegate (synthesizer). The `collect_only` default strategy in Aggregate is partly motivated by MoA's emphasis on preserving all proposer outputs for the synthesizer.

**Reference:** Wang, J., et al., *Mixture-of-Agents Enhances Large Language Model Capabilities* (2024). arXiv:2406.04692.

### Sparse Debate Topology

Research on sparse multi-agent debate demonstrates that agents need not be fully connected to achieve convergence. Sparse topologies (where each agent debates with a subset of peers) can match or exceed fully-connected debate quality while reducing communication overhead.

**Influence on UMAO:** This work validated UMAO's edge-based topology model. Debate patterns are expressed by wiring only the desired communication edges between Delegate nodes, and Monitor observes convergence via the watch DSL. The graph IR naturally supports sparse topologies — there is no "fully connected" default.

**Reference:** Du, Y., et al., *Improving Factuality and Reasoning in Language Models through Multiagent Debate* (2024). arXiv:2406.11776.

### MetaOrch — Neural Orchestration

MetaOrch proposes using a neural network (trained on orchestration traces) to dynamically select the optimal coordination pattern at runtime, replacing static heuristics with learned policies. The work identifies limitations of hand-crafted orchestration rules and demonstrates that pattern selection can itself be a machine learning task.

**Influence on UMAO:** MetaOrch's vision influenced the design of the planner as a separable component. UMAO's two-phase model allows the planner to be swapped — a MetaOrch-style learned planner could generate Graph IR without changing the executor or primitive contracts. This concept is acknowledged as a future direction (see `primer/future-directions.md`).

**Reference:** Agrawal, S. & Nargund, V., *Neural Orchestration for Multi-Agent Systems* (2025). arXiv:2505.02861.

---

## 5. Protocol Standards

### A2A — Agent-to-Agent Protocol

A2A provides the communication substrate. UMAO's A2A binding maps coordination sessions to A2A Tasks, Delegate operations to A2A `tasks/send`, and agent discovery to AgentCards.

**Reference:** Google, *A2A Protocol Specification* (2025). [github.com/a2aproject/A2A](https://github.com/a2aproject/A2A)

### MCP — Model Context Protocol

MCP defines tool and resource access for LLMs. UMAO does not replace MCP — agents within a UMAO graph may use MCP tools internally. MCP operates at the capability layer; UMAO at the coordination layer.

**Reference:** Anthropic, *Model Context Protocol* (2024). [modelcontextprotocol.io](https://modelcontextprotocol.io)

### CloudEvents

CloudEvents provides the standard envelope format for all UMAO boundary events. The UMAO CloudEvents profile uses the `org.umao.coordination.*` namespace with custom extension attributes for coordination context.

**Reference:** CNCF CloudEvents Specification v1.0.2. [cloudevents.io](https://cloudevents.io)

---

## 6. From Research to Specification

The following table maps research insights to their corresponding UMAO specification constructs:

| Research Insight | Source | UMAO Construct | Spec Reference |
|-----------------|--------|---------------|----------------|
| Typed ports and composable blocks | IEC 61131-3 FBD | Five primitives with canonical I/O ports | `umao-core.md` §3 |
| Event-driven distributed execution | IEC 61499 | Three execution profiles, leader authority | `umao-core.md` §6.4, §7.2 |
| Routines and handoffs | OpenAI Swarm | Select → Delegate chain | `umao-core.md` §3.1, §3.2 |
| MoE / orchestrator-workers | AutoGen | Fan-out/fan-in with Aggregate | `umao-core.md` §3.3 |
| Multi-agent debate and convergence | AutoGen, arXiv:2406.11776 | Monitor watch DSL + loop-with-guard | `umao-core.md` §3.4, §3.5 |
| Sequential pipeline with state | Google ADK | Delegate chains with `output_key` | `umao-core.md` §5.2 |
| Graph-based conditional routing | LangGraph | `conditional` edges with guard predicates | `umao-core.md` §5.3, §5.4 |
| Topology-first coordination | Anthropic guide | Two-phase model (plan then execute) | `umao-core.md` §4.1 |
| Unified orchestration API | Semantic Kernel | Five primitives as universal substrate | `umao-core.md` §3 |
| Layered proposer/synthesizer | arXiv:2406.04692 (MoA) | `collect_only` Aggregate → synthesis Delegate | `umao-core.md` §3.3 |
| Learned pattern selection | arXiv:2505.02861 (MetaOrch) | Swappable planner (future direction) | `primer/future-directions.md` |
| Standard event envelopes | CloudEvents | UMAO CloudEvents profile | `umao-cloudevents-profile.md` |
| Agent communication standard | A2A Protocol | UMAO A2A binding | `umao-a2a-binding.md` |
| Tool access standard | MCP | Complementary layer (not replaced) | `primer/primer.md` §3 |
