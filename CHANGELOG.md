# Changelog

All notable changes to the UMAO Specification are documented in this file.

The format follows the structure: Version — Date — Status — Summary.

---

## 1.0.2 — 2026-03-26 — Draft

Primer additions: feature overview, research sources, and future directions. No normative changes.

### Added

- **Feature Overview** (`primer/feature-overview.md`): Consolidated feature/capability matrix covering all UMAO 1.0 capabilities across primitives, Graph IR, state model, distributed execution, security, budget enforcement, validation, CloudEvents, A2A binding, pause/resume, defaults, compatibility, conformance, and tooling.
- **Research Sources** (`primer/research-sources.md`): Intellectual heritage and bibliography tracing UMAO's design to IEC 61131-3/61499 function blocks, multi-agent AI frameworks (OpenAI Swarm, AutoGen, Google ADK, LangGraph, Anthropic, Semantic Kernel), and research papers (Mixture-of-Agents, sparse debate, MetaOrch). Includes research-to-spec mapping table.
- **Future Directions** (`primer/future-directions.md`): Open research questions (sub-graph composition, neural orchestration, multi-tenant sessions) and extension points (OTel observability mapping, three-tier authority hierarchy, durable workflow persistence).
- Updated `README.md` to link new primer documents.

---

## 1.0.1 — 2026-03-26 — Draft

Implementation alignment update. All changes are backward-compatible within `umao-1.0`.

### Changes

- **Select** (§3.1): Redefined as agent discovery/selection from registry. Branch routing moved to edge-level guard conditions (§5.3/§5.4). Aligns with reference implementation's `execute_select` + `EdgeKind::Conditional`.
- **Aggregate** (§3.3): Strategies renamed to `collect_only` (default), `vote`, `llm_synthesize`. `wait_for` made OPTIONAL — readiness determined primarily by incoming `depends_on` edges.
- **Monitor** (§3.4): Two monitoring modes defined — structural detectors (runtime anchors, always-on) and watch conditions (user-defined predicates). Aligns with reference implementation's `detect_signals` + planned watch DSL.
- **FlowControl** (§3.5): FlowPolicySpec split into SchedulingPolicy (§3.5.1: concurrency, retry, join) and ReactionPolicy (§3.5.2: anomaly routing rules). Aligns with reference implementation's dual policy surfaces.
- **External Control Signal** (§3.6): Demoted from dedicated primitive to composition pattern (Delegate `input_required` + FlowControl `escalate`). Primitive count: 6 → 5.
- **Design Patterns** (`primer/design-patterns.md`): New document mapping 9 multi-agent patterns to UMAO primitives with Graph IR examples.
- **Examples**: Added `reflection-loop.json`, `handoffs.json`, `mixture-of-agents.json`, `human-in-the-loop.json`.
- **Conformance**: Updated requirement IDs for Select (CORE-008), Aggregate (CORE-009), HiL (CORE-011), and test cases.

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
