# UMAO 1.0 Feature Overview

> **Non-normative.** This document provides a consolidated view of the capabilities defined by the UMAO 1.0 specification across all normative documents. For authoritative definitions, refer to the normative spec documents listed in the reference column.

---

## 1. Coordination Primitives

| Feature | Description | Reference |
|---------|-------------|-----------|
| **Select** | Queries an agent registry and returns agents matching specified capabilities. Output: `selected_agents`. | `umao-core.md` §3.1 |
| **Delegate** | Dispatches a task to a single agent and collects the result. Supports `on_failure` edges and retry via guard policy. | `umao-core.md` §3.2 |
| **Aggregate** | Collects results from multiple upstream branches. Strategies: `collect_only` (default), `vote`, `llm_synthesize`. Readiness via `depends_on` edges, optional `wait_for` and `fail_fast`. | `umao-core.md` §3.3 |
| **Monitor** | Infrastructure anchor that observes coordination state. Two modes: **structural detectors** (always-on heuristics for failures, budget pressure, loop pressure) and **watch DSL** (user-defined conditions on materialized state). Emits `anomaly_event`. | `umao-core.md` §3.4 |
| **FlowControl** | Infrastructure anchor carrying two policy surfaces: **SchedulingPolicy** (concurrency, retry, join, timeouts, cycle permission) and **ReactionPolicy** (anomaly routing, input-required routing). Emits `next_coord_action` with typed actions: `forward`, `loop`, `branch`, `escalate`, `patch`. | `umao-core.md` §3.5 |
| **Human-in-the-Loop** | Not a primitive — emerges from composition of Delegate (`input_required` outcome) and FlowControl (`escalate` action). Any Delegate node can become an HiL gate without changing graph topology. | `umao-core.md` §3.6 |
| **Closed primitive set** | Exactly five primitives. Implementations MUST NOT introduce additional primitive types. Custom behavior is encoded as agent logic or expressed through composition. | `umao-core.md` §3 |

---

## 2. Graph IR

| Feature | Description | Reference |
|---------|-------------|-----------|
| **Portable JSON format** | Graph IR is a JSON document with `metadata`, `nodes`, and `edges`. Machine-readable, inspectable, diffable, transport-agnostic. | `umao-core.md` §5, `umao-graph-ir.md` |
| **Spec version marker** | `spec_version: "umao-1.0"` — REQUIRED. Implementations MUST reject documents with missing or unrecognized versions. | `umao-core.md` §5.1, CORE-002 |
| **Sealed graph invariant** | `sealed: true` REQUIRED. Graph structure MUST NOT be modified during execution. | `umao-core.md` §5.1, CORE-003, CORE-004 |
| **Node structure** | `id`, `type` (primitive enum), optional `agent` binding, `input_mapping`, `output_key`, `edges`, `flow_policy`, `wait_for`, `watch`, `metadata`. | `umao-core.md` §5.2 |
| **Edge kinds** | `depends_on` (sequential dependency), `parallel` (concurrent execution), `fallback` (failure recovery), `conditional` (guard-gated branching). | `umao-graph-ir.md` §3 |
| **Guard conditions** | JSONPath-based predicates on materialized state: operators `eq`, `neq`, `gt`, `gte`, `lt`, `lte`, `in`, `exists`. Per-node guards: `retry`, `budget_usd`, `timeout_ms`, `max_iterations`. Per-edge: optional `predicate` and `latency_budget_ms`. | `umao-core.md` §5.4, `umao-graph-ir.md` §3.3 |
| **Raw vs normalized graphs** | Raw planner graph: Delegate-only (optionally Select, Aggregate). Normalized graph: validated bindings + Monitor/FlowControl infra anchors injected by normalization layer. Only normalized graphs are executed. | `umao-core.md` §4.1, `umao-graph-ir.md` §2 |
| **Infra anchors** | Monitor and FlowControl nodes are infrastructure — injected by normalization, not authored by the planner. Visible in the `nodes` array. Special scheduling and patch rules apply. | `umao-graph-ir.md` §2.2 |
| **Hot-patch operations** | AddNode, RemoveNode, AddEdge, RemoveEdge, ReplaceTraits, ReplaceGuard. Leader-only, `leaderepoch`-tagged, emits `graph.patched` event. Remove restricted for infra anchors. | `umao-graph-ir.md` §4 |
| **Delegate agent forms** | Three binding forms: named URI (`"agent": "summarizer"`), qualified name (`"agent": "prod/summarizer"`), optional inline spec (implementation-defined). | `umao-core.md` §4.3 |
| **Graph output declarations** | Named outputs with `source_node`, `source_port`, and optional `display_hint`. | `umao-graph-ir.md` §1 |
| **Schema validation** | JSON Schema (draft 2020-12) for graph IR, primitive contracts, flow policy, and CloudEvents extensions. CI-validated. | `schemas/` |

---

## 3. State Model

| Feature | Description | Reference |
|---------|-------------|-----------|
| **Append-only event log** | Source of truth for all coordination state. Monotonically increasing sequence numbers. Events MUST NOT be mutated or deleted after append. | `umao-core.md` §6.1, CORE-005 |
| **Materialized state** | Read-only, deterministic projection of the event log. Includes: per-node lifecycle state, node outputs, execution metrics (total events, tasks dispatched, elapsed wall time). Used for guard evaluation and flow policy. | `umao-core.md` §6.2, CORE-006 |
| **Event types** | `graph.created`, `node.state_changed`, `node.completed`, `node.failed`, `node.input_required`, `input.received`, `edge.data_flow`, `flow.decision`, `graph.patched`, `monitor.quality`, `planner.feedback`, `output.produced`, `execution.complete`, `execution.terminated`. | `umao-core.md` §6.1, `umao-cloudevents-profile.md` |
| **Idempotency keys** | Deterministic key: `{graph_id}:{execution_id}:{node_id}:{attempt}`. Prevents duplicate task dispatch on coordinator restart. | `umao-core.md` §6.3, CORE-007 |
| **Node lifecycle** | `pending → ready → running → (completed | failed | input_required | looped | skipped)`. | `umao-core.md` §6.1 |
| **Graph terminal states** | `Completed` (all terminals resolved), `Failed` (unrecoverable failure, no fallback), `Terminated` (external signal, budget exhaustion, operator cancellation). Mutually exclusive. | `umao-core.md` §6.1, `umao-graph-ir.md` §5 |

---

## 4. Distributed Execution

| Feature | Description | Reference |
|---------|-------------|-----------|
| **Profile 1: Single-process** | One coordinator process. Event log is in-memory or local. | `umao-core.md` §6.4 |
| **Profile 2: Leader–follower** | Primary coordinator with exclusive leader authority. Followers replicate event log. Leader election on failure. MUST NOT produce duplicate events on transition. | `umao-core.md` §6.4, FULL-001, FULL-002 |
| **Profile 3: Partitioned** | Independent coordinators per partition. Cross-partition boundaries modeled as Delegate nodes with `input_required` outcomes. | `umao-core.md` §6.4, FULL-003 |
| **Leader authority** | Exactly one coordinator holds control authority (exclusive right to mutate event log and dispatch tasks). Split-brain resolution is implementation-defined but MUST produce a consistent log. | `umao-core.md` §7.2 |
| **Crash recovery** | Coordinator MUST resume from event log after crash. MUST NOT re-dispatch tasks already recorded unless retry warranted by flow policy. | `umao-core.md` §6.4 |

---

## 5. Security & Integrity

| Feature | Description | Reference |
|---------|-------------|-----------|
| **Graph integrity** | Implementation MUST halt execution and emit `graph_integrity_violation` on IR tampering. Cryptographic digest verification RECOMMENDED. | `umao-core.md` §7.1, CORE-012 |
| **Immutable execution** | Graph structure MUST NOT be modified during execution (hot-patch is leader-only topology mutation, not structural modification of the sealed graph). | `umao-core.md` §4.1, CORE-004 |
| **Agent trust boundary** | Agents MUST NOT modify graph structure, access the event log, or impersonate the coordinator. Coordinator is sole authority for state mutations. | `umao-core.md` §10 |
| **Sandboxed guard evaluation** | Guard conditions MUST be evaluated in a sandboxed context — no arbitrary code execution, no access outside materialized state. | `umao-core.md` §10 |
| **Least-privilege dispatch** | Coordinators SHOULD dispatch with minimum credentials. Global credentials SHOULD NOT be passed in task payloads. | `umao-core.md` §10 |
| **Resume authorization** | Implementations MUST document the authorization model for providing resume input (e.g., signed tokens). | `umao-core.md` §10 |
| **Task payload confidentiality** | Transport security MUST be documented. End-to-end encryption SHOULD be supported for untrusted environments. | `umao-core.md` §10 |
| **Event log protection** | Unauthorized read access MUST be prevented. At-rest encryption SHOULD be supported. | `umao-core.md` §10 |
| **External termination** | Operator/system can terminate execution. Coordinator MUST NOT resume a terminated execution. | `umao-core.md` §7.3 |

---

## 6. Budget & Cost Enforcement

| Feature | Description | Reference |
|---------|-------------|-----------|
| **Per-node budget** | `guard.budget_usd` (REQUIRED on nodes, `0` = no enforcement). Maximum monetary cost for a node's execution. | `umao-graph-ir.md` §3.2 |
| **Per-edge latency budget** | `latency_budget_ms` (OPTIONAL). Soft latency target for data traversal. | `umao-graph-ir.md` §3 |
| **Budget pressure detection** | Monitor structural detector fires when cost approaches limits. | `umao-core.md` §3.4 |
| **Budget exhaustion termination** | `execution.terminated` emitted when session budget is exhausted. | `umao-cloudevents-profile.md`, `umao-a2a-binding.md` §8.2 |

---

## 7. Graph Validation

| Feature | Description | Reference |
|---------|-------------|-----------|
| **Cycle detection** | Graphs with cycles MUST be rejected unless `allow_cycles: true` is declared in a FlowControl node's policy. | `umao-core.md` §5.3, CORE-015 |
| **Spec version validation** | MUST reject graphs with missing or unrecognized `spec_version`. | CORE-002 |
| **Sealed graph validation** | MUST reject graphs where `sealed` is absent or `false`. | CORE-003 |
| **Edge port validation** | Edge source/target port references validated against node canonical ports. | `umao-graph-ir.md` §3 |
| **Budget consistency** | Sum of node budgets vs total graph budget checked at validation time. | `umao-graph-ir.md` §3.2 |
| **Aggregate `wait_for` consistency** | `wait_for` list validated against incoming edge topology. | `umao-core.md` §3.3 |
| **Schema validation** | JSON Schema (draft 2020-12) validation for all IR shapes. CI-enforced via `check-jsonschema`. | `conformance/`, `.github/workflows/validate.yml` |

---

## 8. CloudEvents Boundary Profile

| Feature | Description | Reference |
|---------|-------------|-----------|
| **Standard envelope** | All boundary events use CloudEvents 1.0 JSON format (`application/cloudevents+json`). | `umao-cloudevents-profile.md` |
| **UMAO extension attributes** | `coordinationid`, `runid`, `leaderepoch`, `sequenceno`, `causationid`, `correlationid`, `sourcepod`, `graphversion`. | `umao-cloudevents-profile.md` §2 |
| **Event type namespace** | `org.umao.coordination.*` — 14+ defined event types covering full graph lifecycle. | `umao-cloudevents-profile.md` §3 |
| **Terminal event semantics** | `execution.complete` and `execution.terminated` are mutually exclusive. Exactly one MUST be emitted per coordination run. | `umao-cloudevents-profile.md` §4 |

---

## 9. A2A Protocol Binding

| Feature | Description | Reference |
|---------|-------------|-----------|
| **Session ↔ Task mapping** | One UMAO coordination session = one A2A Task. | `umao-a2a-binding.md` §4.1 |
| **State mapping** | UMAO execution states mapped to A2A TaskStatus: Pending→submitted, Running→working, Completed→completed, Failed→failed, Terminated→failed, Paused→input-required. | `umao-a2a-binding.md` §4.2 |
| **Delegate ↔ Task** | One Delegate CFB = one A2A outbound `tasks/send`. Guard timeout enforced as A2A request timeout. | `umao-a2a-binding.md` §5.1 |
| **Transport adapter separation** | A2A wire-format logic MUST be separate from primitive contract implementations. Same primitives can operate over A2A, MCP, or gRPC. | `umao-a2a-binding.md` §5.2 |
| **AgentCard discovery** | AgentCard serves as UMAO capability registry for Select and Delegate target resolution. | `umao-a2a-binding.md` §6 |
| **SSE streaming** | UMAO CloudEvents streamed as A2A SSE data frames. Stream closes after terminal event. | `umao-a2a-binding.md` §7 |
| **Termination requirements** | `execution.terminated` MUST be emitted for external termination. `Terminated` maps to `failed` (not `canceled`) unless same-client. | `umao-a2a-binding.md` §4.3, §8.2 |

---

## 10. Pause / Resume (Human-in-the-Loop)

| Feature | Description | Reference |
|---------|-------------|-----------|
| **Suspend on `input_required`** | When a Delegate returns `input_required`, execution suspends. State: `Paused` / A2A `input-required`. | `umao-core.md` §3.6, CORE-011 |
| **Resume with external input** | Coordinator resumes from paused state, injecting the response into the waiting node. Downstream nodes activate. | `umao-core.md` §3.6, `umao-a2a-binding.md` §4.2 |
| **FlowControl escalation** | ReactionPolicy `input_required` action routes to `escalate`, `forward`, `loop`, or `branch`. Default: `escalate`. | `umao-core.md` §3.5.2 |
| **No re-submission** | Resume does not require re-submission of the full graph. | `umao-a2a-binding.md` §4.2 |

---

## 11. Deterministic Defaults

| Feature | Default Value | Reference |
|---------|---------------|-----------|
| Aggregate strategy | `collect_only` | `umao-core.md` §8 |
| Aggregate `fail_fast` | `false` (wait for all) | `umao-core.md` §8 |
| FlowControl `max_parallel` | Unbounded | `umao-core.md` §8 |
| FlowControl `join_mode` | `all` | `umao-core.md` §8 |
| RetrySpec `backoff` | `none` | `umao-core.md` §8 |
| Delegate retry count | 0 (no retries) | `umao-core.md` §8 |
| Monitor `repeating` | `false` | `umao-core.md` §8 |
| FlowControl `input_required` action | `escalate` | `umao-core.md` §8 |
| FlowControl `no_anomaly_action` | `forward` | `umao-core.md` §8 |
| Graph cycles | Not permitted (validator MUST reject) | `umao-core.md` §8 |

Implementations MUST NOT silently substitute alternative defaults. Deviations MUST be exposed as explicit configuration and documented.

---

## 12. Compatibility & Versioning

| Feature | Description | Reference |
|---------|-------------|-----------|
| **Backward compatibility** | Updates within `umao-1.0` MUST be backward compatible. MAY add OPTIONAL fields/behaviors. MUST NOT remove required fields or change primitive semantics. | `umao-core.md` §11 |
| **Breaking change policy** | Breaking changes require a new `spec_version` value. | `umao-core.md` §11 |
| **Multi-version support** | Coordinators MAY support multiple spec versions. MUST reject unsupported versions with a clear error. | `umao-core.md` §11 |
| **Schema extensions** | `schema_extensions` namespace is non-normative. Presence/absence MUST NOT affect conformance. Future spec versions MAY promote extensions. | `umao-core.md` §11 |
| **Deprecation policy** | Deprecated items remain normative until explicitly removed in a new `spec_version`. | `umao-core.md` §11 |

---

## 13. Conformance

| Level | Scope | Key Requirements |
|-------|-------|------------------|
| **UMAO Core** | Minimum conformance | All 5 primitives, Graph IR validation, event log, idempotency, guard conditions, deterministic defaults, security invariants. 15 CORE requirements. | 
| **UMAO Full** | Extended conformance | Core + distributed leader–follower (Profile 2), partitioned execution (Profile 3), full conformance test suite. 4 FULL requirements + 17 test cases. |
| **Optional behaviors** | Defined but not required | Inline agent specs, looping graphs, `llm_synthesize` aggregation, extended event types, Profile 2/3 distributed execution. |

---

## 14. Tooling & Validation

| Feature | Description | Reference |
|---------|-------------|-----------|
| **JSON Schemas** | `graph-ir.schema.json`, `primitive-contracts.schema.json`, `flow-policy.schema.json`, `cloudevents-extension.json`. | `schemas/` |
| **Conformance test fixtures** | Valid and invalid graph fixtures for schema validation. | `conformance/fixtures/` |
| **Conformance test cases** | TC-GIR (graph IR), TC-PC (primitive contracts), TC-CE (CloudEvents) test case IDs. | `conformance/test-cases.md` |
| **CI validation** | GitHub Actions workflow validates all examples and fixtures against schemas. | `.github/workflows/validate.yml` |
| **Example graphs** | 9 validated examples: sequential pipeline, fan-out/fan-in, monitored workflow, graph patch, CloudEvents envelope, reflection loop, handoffs, mixture-of-agents, human-in-the-loop. | `examples/` |
