# UMAO — Unified Multi-Agent Orchestration Specification

**UMAO is a coordination layer for multi-agent systems**, defining a set of composable primitives and a graph-based intermediate representation for orchestrating agents that communicate via the A2A protocol or equivalent transports.

---

## Protocol Stack Position

```
┌─────────────────────────────────────────────────────────┐
│               Application Goals & Tasks                 │
├─────────────────────────────────────────────────────────┤
│   UMAO Coordination Layer                               │
│   Select · Delegate · Aggregate · Monitor · FlowControl │
├─────────────────────────────────────────────────────────┤
│   A2A Protocol  │  MCP Tool Access                      │
├─────────────────────────────────────────────────────────┤
│   HTTP / SSE / JSON-RPC Transport                       │
└─────────────────────────────────────────────────────────┘
```

UMAO sits **above** A2A and MCP. It answers "what should agents do together" while A2A and MCP answer "how they communicate." UMAO does not replace either protocol — it coordinates them.

---

## Current Status

**Community Preview — Version 1.0.0-preview.1**

This specification was extracted from a reference implementation tested in a production-like environment. All documents are in Community Preview status — the spec is complete and implementable, open for review, feedback, and contribution.

On-wire version marker: `"umao-1.0"`

---

## How to Read the Specification

Start here:

| Document | Purpose |
|---|---|
| [`primer/primer.md`](primer/primer.md) | Non-normative introduction — start here if new to UMAO |
| [`spec/umao-core.md`](spec/umao-core.md) | Core specification: primitives, graph model, state model, conformance |
| [`spec/umao-graph-ir.md`](spec/umao-graph-ir.md) | Graph IR format: node/edge schemas, patch operations |
| [`spec/umao-cloudevents-profile.md`](spec/umao-cloudevents-profile.md) | CloudEvents boundary profile |
| [`spec/umao-a2a-binding.md`](spec/umao-a2a-binding.md) | A2A protocol binding |
| [`schemas/`](schemas/) | Machine-readable JSON Schema definitions |
| [`examples/`](examples/) | Validated Graph IR examples |
| [`conformance/`](conformance/) | Conformance test cases and fixtures |
| [`primer/feature-overview.md`](primer/feature-overview.md) | Consolidated feature/capability matrix for UMAO 1.0 |
| [`primer/research-sources.md`](primer/research-sources.md) | Inspiration, research bibliography, and intellectual heritage |
| [`primer/future-directions.md`](primer/future-directions.md) | Open research questions and future extension points |

---

## Key Concepts

**Five Coordination Primitives:**

| Primitive | Role | Input → Output |
|---|---|---|
| Select | Agent selection | `task_spec` → `selected_agents` |
| Delegate | Task dispatch to agents | `selected_agents, task_spec` → `task_results` |
| Aggregate | Result collection/synthesis | `task_results` → `aggregate_result` |
| Monitor | Anomaly sensing | `observations, coordination_state` → `anomaly_event` |
| FlowControl | Exceptional routing | `anomaly_event, aggregate_result` → `next_coord_action` |

**Two-Phase Graph Model:**
1. **Raw Planner Graph** — Delegate nodes only, produced by an LLM planner
2. **Normalized Graph** — Verified Delegate bindings + optional Monitor/FlowControl infra anchors injected by the normalization layer

**State Model:** Append-only event log as the source of truth, with optional materialized state projections. Single-leader control authority for distributed execution.

---

## Conformance Levels

| Level | Requirements |
|---|---|
| **UMAO Core** | Graph IR validation, primitive contract shapes, `spec_version: "umao-1.0"` marker, deterministic defaults |
| **UMAO Full** | Core + CloudEvents boundary profile + distributed readiness (idempotency, leader epoch) |

See [`conformance/`](conformance/) for test fixtures.

---

## Reference Implementations

- [**umao-rs**](https://github.com/umao-spec/umao-rs) — Vendor-neutral Rust crate library (`umao_core`, `umao_executor`, `umao_a2a`). Apache 2.0
- [**promptfleet-agents**](https://github.com/promptfleet/promptfleet-agents) — OSS Rust agent framework with `umao_agents` crate bridging UMAO to real A2A agents

Additional implementations are welcome. See [`NOTICES.md`](NOTICES.md) to register your implementation.

---

## Related Specifications

- [**A2A Protocol**](https://github.com/a2aproject/A2A) — Agent-to-Agent communication (Tasks, Messages, AgentCards, SSE streaming)
- [**Model Context Protocol (MCP)**](https://modelcontextprotocol.io) — Tool and resource access for LLMs
- [**CloudEvents**](https://cloudevents.io) — Standard envelope for event data at boundaries

---

## How to Contribute

1. Read [`CONTRIBUTING.md`](CONTRIBUTING.md) for the contribution process
2. Open a GitHub Issue for proposed changes or questions
3. Submit a pull request — your contribution accepts the [Community Specification License 1.0](LICENSE.md)

See [`GOVERNANCE.md`](GOVERNANCE.md) for the decision process and maintainer roles.

---

## License

The UMAO Specification is licensed under the [Community Specification License 1.0](LICENSE.md).

Source code in `examples/` and `schemas/` is additionally available under [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
