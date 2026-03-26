# Future Directions and Open Research Questions

> **Non-normative.** This document identifies research questions, extension points, and potential future capabilities that are explicitly **out of scope** for UMAO 1.0 but are recognized as valuable directions for the specification's evolution. None of the items described here are part of the normative specification. They are published to guide community discussion, research, and contribution.

---

## 1. Open Research Questions

These are areas where the design space is not yet well-understood enough to standardize. Community research, prototyping, and feedback are invited.

### 1.1 Pattern Nesting and Sub-Graph Composition

**Status:** Not addressed in UMAO 1.0 or the reference implementation.

UMAO 1.0 defines a flat graph model: all nodes exist at a single level within one Graph IR document. A Delegate node binds to an agent — it does not reference another Graph IR. This means that composing patterns (e.g., embedding a Debate loop inside a Mixture-of-Agents pipeline) requires the planner to emit the entire flattened topology in a single graph.

**Open questions:**

- How should a Delegate node reference a sub-graph? Should the IR support an inline `graph` field, a URI reference to an external IR document, or both?
- How do input/output contracts propagate across graph boundaries? If Graph A delegates to Graph B, how does Graph A's guard budget relate to Graph B's guard budget?
- How should termination of a parent graph affect running sub-graphs? Is `execution.terminated` propagated transitively?
- What are the cycle detection and deadlock implications when graphs can reference each other (potentially creating cross-graph cycles)?

**Why it matters:** Sub-graph composition would enable library-like reuse of coordination patterns — a "debate" sub-graph could be authored once and embedded in many parent graphs. This is a natural extension of the composability principle inherited from IEC 61131-3 Function Blocks, which support hierarchical nesting.

### 1.2 Neural and Adaptive Orchestration

**Status:** Not addressed in UMAO 1.0 or the reference implementation. Research exists (MetaOrch, arXiv:2505.02861).

UMAO 1.0 assumes that the planner constructs a complete graph before execution begins. The planner may be an LLM, a rules engine, or a human — but the graph is static once sealed. An alternative model, explored in the MetaOrch paper, is to use a learned policy (trained on historical orchestration traces) to dynamically select coordination patterns at runtime.

**Open questions:**

- Can a MetaOrch-style planner produce valid UMAO Graph IR without violating the sealed-graph invariant? (One approach: the learned planner runs in the planning phase, not the execution phase, preserving two-phase separation.)
- What training signal should a learned planner optimize for? Graph completion time, total cost, output quality, or a composite objective?
- How should the spec accommodate planners that request re-planning mid-execution? Is hot-patch sufficient, or does adaptive orchestration require a new execution model?

**Why it matters:** As multi-agent systems scale, hand-crafted or single-LLM-call planners may become a bottleneck. Learned orchestration policies could improve both efficiency and quality, but they must operate within the structured contracts that UMAO provides.

### 1.3 Multi-Tenant Coordination Sessions

**Status:** Not addressed in UMAO 1.0 or the reference implementation.

UMAO 1.0 does not define a tenant model, session isolation boundaries, or access control scoping for coordination sessions. The event log and graph state are assumed to be owned by a single coordinator with no tenant partitioning.

**Open questions:**

- How should coordination sessions be scoped in multi-tenant environments? Per-organization, per-user, per-project?
- Should the Graph IR carry a `tenant_id` in its metadata, or is tenant isolation purely an infrastructure concern?
- How should agent registries be partitioned so that one tenant's agents are not visible to another tenant's Select queries?
- What authorization model governs cross-tenant agent delegation (if permitted at all)?

**Why it matters:** Any production deployment of UMAO coordination will need tenant isolation. Defining this at the spec level (or explicitly leaving it to implementations with clear guidance) prevents incompatible approaches across the ecosystem.

---

## 2. Extension Points

These are areas where UMAO 1.0 provides a foundation but where deeper specification could add value. The current spec addresses the concept; the extension would formalize it further.

### 2.1 Observability Profile — OpenTelemetry Mapping

**Current state:** UMAO 1.0 defines a CloudEvents boundary profile with 14+ event types covering the full graph lifecycle. CloudEvents is the observability surface — every state transition is emitted as a structured event. The materialized state includes execution metrics (total events, tasks dispatched, elapsed wall time).

**Extension opportunity:** A normative or informative mapping from UMAO CloudEvents to OpenTelemetry spans and metrics would enable implementations to emit traces that are immediately consumable by standard observability stacks (Grafana, Jaeger, Datadog). For example:

- Each coordination session maps to a root span
- Each Delegate execution maps to a child span with `budget_used` as a span attribute
- `execution.terminated` events map to span error status
- Monitor anomaly events map to span events (annotations)
- Aggregate wall time maps to a histogram metric

**Why it matters:** CloudEvents provides the raw data. An OTel mapping would provide the canonical *interpretation* of that data for observability tooling, ensuring that different UMAO implementations produce comparable traces.

### 2.2 Authority Hierarchy — Baseline, Planner, and Execution Tiers

**Current state:** UMAO 1.0 defines leader authority (exclusive right to mutate the event log and dispatch tasks, §7.2), the sealed-graph invariant (no structural modification during execution, §4.1), and agent trust boundaries (agents cannot modify graph state, §10). These collectively establish a two-tier model: the coordinator is trusted, agents are not.

**Extension opportunity:** The original research explored a three-tier authority hierarchy:

1. **Immutable baseline** — constraints that no component can override (e.g., maximum budget, allowed agent pools, prohibited patch operations). Set by the system owner before planning begins.
2. **Planner authority** — what the planner is allowed to include in the graph. Bounded by the baseline. The planner can assign agents, set guard conditions, and define topology within the baseline constraints.
3. **Execution authority** — what the coordinator can do at runtime. Bounded by the sealed graph. The coordinator dispatches tasks and applies hot-patches within the constraints declared in the graph.

Formalizing this hierarchy would make the security model more explicit and governable, particularly for enterprise deployments where the planner and executor may be operated by different teams or organizations.

**Why it matters:** As UMAO graphs are authored by LLM planners, the question "what is the planner allowed to do?" becomes critical. A formal authority model would prevent planners from exceeding their mandate (e.g., allocating excessive budgets, selecting agents outside an approved pool, or enabling cycles without authorization).

### 2.3 Durable Workflow Persistence

**Current state:** UMAO 1.0 defines pause/resume via `input_required` (CORE-011), crash recovery via event log replay (§6.4), and leader–follower replication (Profile 2, FULL-001). The specification requires that coordinators resume from the event log but does not prescribe a specific storage backend.

**Extension opportunity:** For workflows that span hours or days (e.g., multi-stage approval pipelines, long-running research tasks), implementations need guidance on:

- Checkpoint format for serializing paused coordination state
- SLA deadlines on `input_required` gates (maximum time to wait before escalation or timeout)
- Event log compaction strategies for long-running sessions with thousands of events
- Recovery semantics when the Graph IR version has been superseded during a paused execution

**Why it matters:** The foundational mechanisms (event log, pause/resume, leader election) are defined. An implementation guide for durable workflows would lower the barrier for production deployments where coordination spans more than a single process lifetime.

---

## 3. Summary

| Direction | Type | Priority Signal |
|-----------|------|----------------|
| Pattern nesting / sub-graph composition | Open research | High — blocks pattern reuse at scale |
| Neural / adaptive orchestration | Open research | Medium — requires ecosystem maturity |
| Multi-tenant coordination sessions | Open research | High — required for production multi-tenant deployments |
| Observability profile (OTel mapping) | Extension point | Medium — CloudEvents foundation exists |
| Authority hierarchy (three-tier model) | Extension point | Medium — leader authority foundation exists |
| Durable workflow persistence | Extension point | Low–Medium — pause/resume foundation exists |

Community input is welcome on all of these topics. To propose a direction for inclusion in a future spec version, open a GitHub Issue with the label `future-direction` and reference the relevant section of this document.
