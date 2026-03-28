# Changelog

All notable changes to the UMAO Specification are documented in this file.

The format follows the structure: Version — Date — Status — Summary.

---

## 1.0.0-preview.1 — 2026-03-28 — Community Preview

Initial Community Preview of the UMAO Specification. Extracted from a reference implementation tested in a production-like environment.

### Specification Documents

- `spec/umao-core.md`: Core specification defining coordination primitives (Select, Delegate, Aggregate, Monitor, FlowControl), two-phase graph model, state model, security invariants, deterministic defaults, and conformance requirements.
- `spec/umao-cloudevents-profile.md`: CloudEvents boundary profile with UMAO extension attributes and lifecycle event types.
- `spec/umao-graph-ir.md`: Graph Intermediate Representation format specification.
- `spec/umao-a2a-binding.md`: A2A protocol binding specification.

### Schemas

- `schemas/graph-ir.schema.json`: JSON Schema for Graph IR documents.
- `schemas/primitive-contracts.schema.json`: JSON Schema for primitive I/O contract shapes.
- `schemas/cloudevents-extension.json`: JSON Schema for UMAO CloudEvents extension attributes.
- `schemas/flow-policy.schema.json`: JSON Schema for FlowPolicySpec (SchedulingPolicy + ReactionPolicy).

### Examples

- `examples/sequential-pipeline.json`: Single-line delegation chain.
- `examples/fan-out-fan-in.json`: Parallel with aggregation.
- `examples/monitored-workflow.json`: With Monitor + FlowControl anchors.
- `examples/graph-patch.json`: Hot-patch operation.
- `examples/reflection-loop.json`: Iterative refinement pattern.
- `examples/handoffs.json`: Agent handoff pattern.
- `examples/mixture-of-agents.json`: MoA parallel generation + synthesis.
- `examples/human-in-the-loop.json`: Human-in-the-loop escalation pattern.
- `examples/cloudevents-envelope.json`: Boundary event examples.

### Conformance

- `conformance/test-cases.md`: Conformance test case descriptions.
- `conformance/fixtures/valid-graphs/`: Valid Graph IR fixture files.
- `conformance/fixtures/invalid-graphs/`: Documents that MUST be rejected.

### Primer (Non-normative)

- `primer/primer.md`: Overview and design rationale.
- `primer/architecture.md`: Architecture overview with diagrams.
- `primer/iec-61131-heritage.md`: IEC 61131-3 function block lineage.
- `primer/comparison.md`: Comparison with other orchestration approaches.
- `primer/design-patterns.md`: 9 multi-agent patterns mapped to UMAO primitives.
- `primer/feature-overview.md`: Consolidated feature/capability matrix.
- `primer/research-sources.md`: Intellectual heritage and bibliography.
- `primer/future-directions.md`: Open research questions and extension points.

### Key design decisions

- On-wire `meta.spec_version` marker: `"umao-1.0"`
- Neutral namespace: `org.umao.coordination.*` for CloudEvents types
- Two conformance levels: UMAO Core and UMAO Full
- Two-phase graph model: raw planner graphs (Delegate-only) + normalized graphs
- Append-only event log as the source of truth for state
- Single-leader authority model for distributed execution
- Five primitives: Select, Delegate, Aggregate, Monitor, FlowControl
- FlowPolicySpec split: SchedulingPolicy (concurrency, retry, join) + ReactionPolicy (anomaly routing)
