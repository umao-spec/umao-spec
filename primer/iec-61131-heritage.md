# IEC 61131-3 Function Block Heritage

> **Non-normative.** This document explains the conceptual lineage connecting UMAO primitives to IEC 61131-3 Function Blocks. Understanding this heritage clarifies several design choices in the UMAO primitive model.

---

## 1. What Are Function Blocks in IEC 61131-3?

IEC 61131-3 is the international standard for programmable logic controller (PLC) programming languages. Among the five language forms it defines, the **Function Block Diagram (FBD)** language is the most relevant to UMAO. In FBD, a *Function Block* (FB) is a reusable, stateful computational unit with three key characteristics:

1. **Typed input and output ports.** A Function Block declares a fixed interface: a set of named input variables and a set of named output variables, each with a defined type. Data flows between Function Blocks only through these declared ports — there is no implicit shared state between blocks.

2. **Internal state encapsulation.** A Function Block maintains internal state across invocations. Its outputs are a function of both its inputs *and* its current internal state. This makes Function Blocks predictable over time in ways that pure functions (which have no state) cannot be.

3. **Guard conditions and execution control.** Function Blocks support enable (`EN`) and execute-complete (`ENO`) control pins, allowing execution to be conditionally gated and for downstream blocks to wait on upstream completion before starting.

Function Blocks are composed into diagrams by connecting output ports of one block to input ports of another. The result is a directed graph — a data-flow network — where execution order follows the dependency topology of the connections.

---

## 2. Key Properties Borrowed by UMAO

UMAO adapts the Function Block model to the AI coordination domain. The following properties are directly inherited:

### Typed Input/Output Ports

Every UMAO primitive declares explicit `inputs` and `outputs` port lists. A `Delegate` node consumes `selected_agents`, `task_spec`, and `delegation_context`; it produces `task_results`. An `Aggregate` node consumes `task_results_*` from multiple upstream nodes; it produces `aggregated_output` and `aggregation_meta`.

This port discipline means that the coordination graph is a typed data-flow network. An edge from `DELEGATE_A.task_results` to `DELEGATE_B.task_spec` is a declaration that the research result feeds the synthesis input — not a vague dependency. This makes graphs inspectable and diffable without executing them.

### State Encapsulation

In IEC 61131-3, a Function Block's outputs are not recomputed from scratch on every execution cycle — the block preserves state between activations. In UMAO, each primitive node is the authoritative owner of its output: once a `Delegate` node produces `task_results`, those results are stable and referenced by downstream nodes. The coordination runtime does not re-execute nodes speculatively or discard intermediate outputs. State is accumulated in the append-only event log.

### Composability

Function Blocks are designed to be composed. A small set of primitive block types (timers, counters, arithmetic blocks, comparators) can be wired together to express arbitrarily complex control logic. UMAO follows the same principle: five primitive types, combined through a directed graph, can express sequential pipelines, parallel fan-out/fan-in, monitored workflows, and dynamically patched topologies — all from the same small vocabulary.

### Guard Conditions

IEC 61131-3 Function Blocks support execution gating via EN/ENO. UMAO generalizes this into a structured `guard` object on every node:

```json
"guard": {
  "retry": 2,
  "budget_usd": 0.10,
  "timeout_ms": 30000
}
```

Guards are first-class coordination policy, not afterthoughts inside agent prompts. A runtime enforces guard conditions mechanically before and after node execution, independent of what the agent itself does or says.

---

## 3. Key Adaptations for UMAO

The UMAO primitive model is not a direct port of IEC 61131-3. Several significant adaptations were necessary for the AI agent domain:

### Prompt-as-Protocol Replaces Deterministic Logic

In industrial automation, a Function Block's internal logic is deterministic: given the same inputs and the same internal state, it always produces the same outputs. Agent-based nodes do not have this property. The internal logic of a `Delegate` node is an LLM prompt, and LLM outputs are stochastic.

UMAO accommodates this by separating the *structural contract* (what a node consumes and produces, what guards apply) from the *behavioral contract* (what the agent actually does with the task). The structural contract is normative and enforced by the runtime. The behavioral contract is owned by the agent and expressed through the `target_agent` and `role` traits. The runtime does not attempt to make agent behavior deterministic — it makes the coordination topology deterministic.

### LLM Decision-Making Within Structured Envelopes

In UMAO, some primitives (`FlowControl`, `Select`) explicitly wrap LLM decision-making inside a structured output envelope. A `FlowControl` anchor does not emit free text — it emits a `next_coord_action` object with a typed `action` field. A `Select` node does not emit a description of which agents to use — it emits a `selected_agents` list with typed descriptors.

This adaptation ensures that LLM judgment (which agents to pick, what to do about an anomaly) can be incorporated into the coordination system without sacrificing the parseability and policy-gateability that structured envelopes provide.

### Infrastructure Anchors

IEC 61131-3 Function Blocks are all peers in a diagram — there is no distinguished class of "infrastructure" block. UMAO introduces the concept of *anchor* nodes: `Monitor` and `FlowControl` are not task nodes, they are coordination infrastructure. They are injected by the normalization layer, not planned by the LLM. This separation is deliberate: infrastructure concerns (observability, policy enforcement) should not appear in the planner's task decomposition, where they would pollute the semantic structure of the work graph.

---

## 4. Why This Matters

Applying the Function Block model to AI coordination yields concrete practical benefits:

**Structural rigor for AI systems.** The five-primitive vocabulary constrains what a planner can express. It is not possible to represent "agent A should sometimes call agent B depending on the output of agent C" as a UMAO graph without making that conditional explicit through a `FlowControl` policy rule. This constraint forces coordination logic into a form that can be reasoned about, audited, and governed — rather than hiding it inside opaque agent prompts.

**Auditability.** The combination of typed ports, explicit guard conditions, and an append-only event log means that any coordination run can be fully reconstructed from the event log. Every decision — which agents were selected, what each agent produced, what budget was consumed, what the FlowControl decided — is recorded in a structured and queryable form.

**Composability at scale.** Just as complex PLC programs are built from hundreds of simple, well-understood Function Blocks, complex multi-agent workflows are built from sequences and fan-outs of a small number of UMAO primitives. The vocabulary does not grow with the complexity of the workflow — complexity is expressed through topology, not through a proliferation of primitive types.

**Familiar mental model for systems engineers.** Engineers familiar with data-flow programming (FBD, Simulink, LabVIEW, Apache Beam) will find the UMAO graph model immediately recognizable. This lowers the learning curve for teams that need to inspect, modify, or govern coordination graphs without deep expertise in AI agent architectures.
