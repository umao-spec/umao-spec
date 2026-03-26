# UMAO Conformance Suite

This directory contains conformance test cases, fixtures, and instructions for validating UMAO Graph IR documents and CloudEvents envelopes against the published JSON schemas.

## Prerequisites

- Python 3.12 or later
- [`check-jsonschema`](https://check-jsonschema.readthedocs.io/) CLI tool

```bash
pip install check-jsonschema
```

## Validating Examples Against the Graph IR Schema

Run `check-jsonschema` with the Graph IR schema against any example file:

```bash
# Validate a single example
check-jsonschema --schemafile schemas/graph-ir.schema.json examples/sequential-pipeline.json

# Validate all examples at once
check-jsonschema --schemafile schemas/graph-ir.schema.json \
  examples/sequential-pipeline.json \
  examples/fan-out-fan-in.json \
  examples/monitored-workflow.json \
  conformance/fixtures/valid-graphs/minimal.json \
  conformance/fixtures/valid-graphs/normalized-with-anchors.json
```

A passing run exits with code `0` and prints no errors. Any schema violation exits with a non-zero code and prints a human-readable explanation.

## Confirming That Invalid Graphs Are Rejected

The `conformance/fixtures/invalid-graphs/` directory contains graphs that **must** be rejected by any conformant implementation. Validate that each one fails:

```bash
for f in conformance/fixtures/invalid-graphs/*.json; do
  if check-jsonschema --schemafile schemas/graph-ir.schema.json "$f" 2>/dev/null; then
    echo "FAIL: $f should have been rejected"
    exit 1
  else
    echo "PASS (correctly rejected): $f"
  fi
done
```

All files in `invalid-graphs/` must produce a non-zero exit code. If any file passes validation it is a conformance failure.

## Conformance Levels

### UMAO Core

A minimal implementation conformant with UMAO Core MUST:

- Parse and produce valid Graph IR documents as defined by `schemas/graph-ir.schema.json`.
- Support all five primitive types: `Select`, `Delegate`, `Aggregate`, `Monitor`, `FlowControl`.
- Enforce `meta.spec_version: "umao-1.0"` — documents with any other value or missing `spec_version` MUST be rejected.
- Validate all required node fields (`fb_id`, `cfb_type`, `ports`).
- Validate all required edge fields (`from`, `to`, `kind`).

### UMAO Full

A UMAO Full conformant implementation additionally MUST:

- Support `Monitor` and `FlowControl` anchor primitives.
- Support `Select` primitive with agent-selection semantics.
- Emit coordination events using the CloudEvents profile defined in `spec/umao-cloudevents-profile.md`.
- Validate CloudEvents extension attributes against `schemas/cloudevents-extension.json`.
- Implement hot-patch graph operations (`AddNode`, `AddEdge`, `RemoveNode`, `RemoveEdge`, `ReplaceTraits`, `ReplaceGuard`) as defined in the primitive contracts schema.
- Support the two-phase graph model: raw planner graph normalization into an executable normalized graph.

## Directory Layout

```
conformance/
  README.md                         — this file
  test-cases.md                     — human-readable test case descriptions
  fixtures/
    valid-graphs/                   — graphs that MUST pass schema validation
      minimal.json
      normalized-with-anchors.json
    invalid-graphs/                 — graphs that MUST be rejected
      missing-spec-version.json
      wrong-spec-version.json
      invalid-cfb-type.json
```
