# AI Changelogs

## 2026-03-26 — Example and conformance Graph IR fixture alignment

### Changes
- Added `meta.sealed: true` (after `spec_version`) to nine Graph IR JSON files under `examples/` and `conformance/fixtures/valid-graphs/`.
- Bumped top-level `version` from `0` to `1` where it was `0` (`reflection-loop`, `handoffs`, `human-in-the-loop`, `mixture-of-agents`).
- Filled missing `guard.retry` / `guard.budget_usd` on Monitor, FlowControl, Select, and Aggregate nodes per primitive rules (`retry: 0`, `budget_usd: 0` where absent).
- Normalized Aggregate nodes to canonical ports: inputs use `task_results` (plus `aggregation_strategy` in `fan-out-fan-in` where that port existed); outputs use `aggregate_result`; updated all edges that referenced `task_results_*`, `aggregated_output`, or `aggregation_meta`.

### Files touched
- `examples/sequential-pipeline.json`, `examples/fan-out-fan-in.json`, `examples/monitored-workflow.json`, `examples/reflection-loop.json`, `examples/handoffs.json`, `examples/human-in-the-loop.json`, `examples/mixture-of-agents.json`, `conformance/fixtures/valid-graphs/minimal.json`, `conformance/fixtures/valid-graphs/normalized-with-anchors.json`

### Tests
- `python3 -c "json.load(...)"` on all listed files: OK
- `check-jsonschema --schemafile schemas/graph-ir.schema.json` on all nine graphs: OK (exit 0)

## 2026-03-26 — Initial UMAO Specification Repository

### Changes
- Created the full `umao-spec` repository implementing the plan from `umao_spec_repo_b90027c7.plan.md`
- Community Specification License 1.0 boilerplate: LICENSE.md, SCOPE.md, NOTICES.md, GOVERNANCE.md, CONTRIBUTING.md, CODE_OF_CONDUCT.md, CHANGELOG.md, CONTRIBUTORS.md
- Four normative specification documents in `spec/`
- Four JSON Schema files in `schemas/` (draft 2020-12)
- Five machine-parseable JSON examples in `examples/`
- Conformance fixtures: 2 valid-graphs, 3 invalid-graphs, README, test-cases
- Non-normative primer documents (primer.md, architecture.md, iec-61131-heritage.md, comparison.md)
- Mermaid architecture diagrams in `diagrams/`
- GitHub Actions CI workflow for schema validation
- README.md with protocol stack positioning and entry points

### Files created
- `README.md` — project overview, protocol stack diagram, status, entry points
- `LICENSE.md` — Community Specification License 1.0
- `SCOPE.md` — spec scope definition
- `NOTICES.md` — IP notices and implementer sign-off
- `GOVERNANCE.md` — maintainer roles, consensus process, versioning
- `CONTRIBUTING.md` — contribution process, style guidelines
- `CODE_OF_CONDUCT.md` — Contributor Covenant v2.1
- `CHANGELOG.md` — spec version history
- `CONTRIBUTORS.md` — contributor list
- `spec/umao-core.md` — core specification (primitives, two-phase graph, state model, conformance)
- `spec/umao-cloudevents-profile.md` — CloudEvents boundary profile (org.umao.coordination.* namespace)
- `spec/umao-graph-ir.md` — Graph IR format (node/edge schemas, patch operations)
- `spec/umao-a2a-binding.md` — A2A protocol binding
- `schemas/graph-ir.schema.json` — JSON Schema enforcing umao-1.0 spec_version, node/edge structure
- `schemas/primitive-contracts.schema.json` — I/O contract shapes for all 5 primitives
- `schemas/cloudevents-extension.json` — UMAO CloudEvents extension attributes
- `schemas/flow-policy.schema.json` — FlowPolicySpec schema
- `examples/sequential-pipeline.json` — 2-node delegation chain
- `examples/fan-out-fan-in.json` — parallel workers + Aggregate (normalized)
- `examples/monitored-workflow.json` — Monitor + FlowControl anchors (normalized)
- `examples/graph-patch.json` — FlowControl patch operation output
- `examples/cloudevents-envelope.json` — org.umao.coordination.node.completed envelope
- `conformance/README.md`, `conformance/test-cases.md` — conformance guidance
- `conformance/fixtures/valid-graphs/minimal.json` — single Delegate
- `conformance/fixtures/valid-graphs/normalized-with-anchors.json` — Delegate + Monitor + FlowControl
- `conformance/fixtures/invalid-graphs/missing-spec-version.json` — must be rejected
- `conformance/fixtures/invalid-graphs/wrong-spec-version.json` — umao-v2 marker must be rejected
- `conformance/fixtures/invalid-graphs/invalid-cfb-type.json` — Router cfb_type must be rejected
- `primer/primer.md`, `primer/architecture.md`, `primer/iec-61131-heritage.md`, `primer/comparison.md`
- `diagrams/primitive-flow.mmd`, `diagrams/two-phase-graph.mmd`, `diagrams/layer-separation.mmd`
- `.github/workflows/validate.yml` — CI schema validation

### Tests
- Schema validation with `check-jsonschema` against `schemas/graph-ir.schema.json`:
  - 5 valid examples/fixtures: all passed (exit 0)
  - 3 invalid fixtures: all correctly rejected (exit non-zero)
  - `schemas/primitive-contracts.schema.json` validated `examples/graph-patch.json`: passed
  - All 4 JSON schemas parse cleanly as valid JSON

### Notes
- On-wire spec_version marker is `"umao-1.0"` (not "umao-v2" which was internal)
- CloudEvents namespace is `org.umao.coordination.*` (neutral, not vendor-specific)
- Complex trait values are JSON-encoded as strings per `traits: map<string, string>` contract
- Monitor/FlowControl anchors in normalized graphs use `depends_on` edges per the edge kind enum
