# Changelog

All notable changes to the UMAO Specification are documented in this file.

The format follows the structure: Version — Date — Status — Summary.

---

## 1.0 — 2026-03-26 — Draft

Initial public release of the UMAO Specification.

### Included in this release

- `spec/umao-core.md`: Core specification defining coordination primitives, two-phase graph model, state model, security invariants, deterministic defaults, and conformance requirements.
- `spec/umao-cloudevents-profile.md`: CloudEvents boundary profile with UMAO extension attributes and lifecycle event types.
- `spec/umao-graph-ir.md`: Graph Intermediate Representation format specification.
- `spec/umao-a2a-binding.md`: A2A protocol binding specification.
- `schemas/graph-ir.schema.json`: JSON Schema for Graph IR documents.
- `schemas/primitive-contracts.schema.json`: JSON Schema for primitive I/O contract shapes.
- `schemas/cloudevents-extension.json`: JSON Schema for UMAO CloudEvents extension attributes.
- `schemas/flow-policy.schema.json`: JSON Schema for FlowPolicySpec.
- `examples/`: Machine-parseable example Graph IR documents.
- `conformance/`: Conformance test cases and valid/invalid Graph IR fixture files.
- `primer/`: Non-normative explanatory documents.

### Key design decisions in 1.0

- On-wire `meta.spec_version` marker: `"umao-1.0"`
- Neutral namespace: `org.umao.coordination.*` for CloudEvents types
- Two conformance levels: UMAO Core and UMAO Full
- Two-phase graph model: raw planner graphs (Delegate-only) + normalized graphs
- Append-only event log as the source of truth for state
- Single-leader authority model for distributed execution
