# UMAO Conformance Test Cases

This document describes the normative conformance test cases for the UMAO specification. Each case specifies the input, the expected outcome, and the relevant schema or specification section.

---

## 1. Graph IR Validation

### TC-GIR-01 — Missing `spec_version`

**Input:** A graph with a valid structure but no `meta.spec_version` field.  
**Expected:** REJECTED. `meta.spec_version` is a required field; its absence is a schema violation.  
**Fixture:** `conformance/fixtures/invalid-graphs/missing-spec-version.json`

---

### TC-GIR-02 — Wrong `spec_version`

**Input:** A graph with `"meta": {"spec_version": "umao-v2"}`.  
**Expected:** REJECTED. The only valid value is `"umao-1.0"`. Any other string, including version variants like `"umao-v2"`, MUST be rejected.  
**Fixture:** `conformance/fixtures/invalid-graphs/wrong-spec-version.json`

---

### TC-GIR-03 — Missing Required Node Field

**Input:** A node object that is missing the `fb_id` field.  
**Expected:** REJECTED. `fb_id`, `cfb_type`, and `ports` are all required on every node.  
**Note:** Validators should report which field is missing to assist implementors.

---

### TC-GIR-04 — Invalid `cfb_type`

**Input:** A node with `"cfb_type": "Router"`.  
**Expected:** REJECTED. `cfb_type` must be one of the five defined primitives: `Select`, `Delegate`, `Aggregate`, `Monitor`, `FlowControl`.  
**Fixture:** `conformance/fixtures/invalid-graphs/invalid-cfb-type.json`

---

### TC-GIR-05 — Missing Edge `kind`

**Input:** An edge object with `from` and `to` populated, but no `kind` field.  
**Expected:** REJECTED. `kind` is required on every edge. Valid values: `depends_on`, `parallel`, `fallback`, `conditional`.

---

### TC-GIR-06 — Valid Minimal Graph

**Input:** A graph with a single `Delegate` node, no edges, and correct `meta.spec_version: "umao-1.0"`.  
**Expected:** ACCEPTED.  
**Fixture:** `conformance/fixtures/valid-graphs/minimal.json`

---

### TC-GIR-07 — Valid Normalized Graph with Anchors

**Input:** A graph containing `Delegate`, `Monitor`, and `FlowControl` nodes with correct anchor edges.  
**Expected:** ACCEPTED. All primitive types are valid; the presence of anchor nodes and `depends_on` edges between anchors is conformant.  
**Fixture:** `conformance/fixtures/valid-graphs/normalized-with-anchors.json`

---

### TC-GIR-08 — Fan-out / Fan-in Pattern

**Input:** A graph with one coordinator Delegate, two parallel worker Delegates connected via `"kind": "parallel"` edges, and one Aggregate node connected via `"kind": "depends_on"` edges.  
**Expected:** ACCEPTED. Mixed edge kinds within a single graph are valid.  
**Fixture:** `examples/fan-out-fan-in.json`

---

### TC-GIR-09 — Patch Ops Format

**Input:** A `next_coord_action` object with `"action": "patch"` and an `ops` array containing `AddNode` and `AddEdge` entries.  
**Expected:** ACCEPTED against the primitive contracts schema. Each op entry is a single-key object whose key is the operation name and whose value is the operation payload.  
**Fixture:** `examples/graph-patch.json`

---

### TC-GIR-10 — Empty Nodes Array Rejection

**Input:** A graph with `"nodes": []` (empty array).  
**Expected:** REJECTED. A graph must contain at least one node. An empty execution graph has no defined semantics.

---

## 2. Primitive Contract Validation

### TC-PC-01 — Delegate Output Shape

**Input:** A `DelegateOutput` object with `task_results` as an array of agent result objects.  
**Expected:** ACCEPTED. Each element must have at minimum an `agent` string and a `result` value.

---

### TC-PC-02 — Aggregate Output Shape

**Input:** An `AggregateOutput` object with `aggregate_result` containing `outputs` array and `strategy` field.  
**Expected:** ACCEPTED. `strategy` must be one of `collect_only`, `vote`, `llm_synthesize`.

---

### TC-PC-03 — Monitor Output Shape

**Input:** A `MonitorOutput` containing an `anomaly_event` with `kind`, `severity`, `confidence`, `topic`, `signals`, and `ts` fields.  
**Expected:** ACCEPTED. The anomaly event must conform to the AnomalyEvent schema.

---

### TC-PC-04 — FlowControl Output Shape

**Input:** A `FlowControlOutput` with `next_coord_action.action` set to `"forward"`.  
**Expected:** ACCEPTED. Valid `action` values: `forward`, `loop`, `branch`, `escalate`, `patch`.

---

### TC-PC-05 — Select Output Shape

**Input:** A `SelectOutput` with `selected_agents` as a non-empty array of agent identifier strings.  
**Expected:** ACCEPTED. Each entry must be a non-empty string (agent URI, registry key, or DNS name).

---

## 3. CloudEvents Profile

### TC-CE-01 — Missing Mandatory CloudEvents Fields

**Input:** A CloudEvents envelope missing the `source` field.  
**Expected:** REJECTED. All standard CloudEvents mandatory attributes (`specversion`, `id`, `source`, `type`) must be present.

---

### TC-CE-02 — Wrong Wire Mode

**Input:** A CloudEvents envelope delivered as a batched JSON array `[{...}]` on the UMAO SSE stream.  
**Expected:** REJECTED for the SSE transport. UMAO requires structured content mode (single event per SSE data line). Batched mode is not permitted on the SSE wire.

---

### TC-CE-03 — Extension Attribute Naming

**Input:** A CloudEvents envelope using `coordination_id` (with underscore) instead of `coordinationid` (no underscore).  
**Expected:** REJECTED. CloudEvents extension attributes MUST be lowercase alphanumeric with no separators. `coordinationid` and `runid` are the correct forms.

---

### TC-CE-04 — Terminal Event Semantics

**Input:** A `org.umao.coordination.execution.complete` event received after a `org.umao.coordination.node.completed` event for the last node.  
**Expected:** ACCEPTED and treated as terminal. A conformant consumer MUST close the SSE stream and stop processing further events after receiving a terminal run-level event.

---

### TC-CE-05 — Lifecycle Type Naming

**Input:** A CloudEvents envelope with `"type": "umao.coordination.node.completed"` (missing `org.` prefix).  
**Expected:** REJECTED. All UMAO lifecycle event types MUST use the `org.umao.coordination.*` reverse-DNS namespace prefix.
