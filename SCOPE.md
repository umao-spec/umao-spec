# Scope

This document defines the scope of the UMAO Specification as required by the Community Specification License 1.0.

## Specification Scope

The UMAO (Unified Multi-Agent Orchestration) Specification defines:

1. **Coordination Primitives** — A set of five composable coordination function blocks (Select, Delegate, Aggregate, Monitor, FlowControl) with normative input/output contracts for orchestrating multi-agent systems.

2. **Graph Intermediate Representation (IR)** — A JSON-based format for expressing coordination topologies as directed graphs of primitives, including node schemas, edge semantics, metadata requirements, and hot-patch operations.

3. **State Model** — An event-driven state architecture comprising an append-only event log as source of truth, materialized state projections, idempotency requirements, and leader-based control authority for distributed execution.

4. **CloudEvents Boundary Profile** — Extension attributes and type naming conventions for CloudEvents-compatible envelopes at UMAO runtime boundaries.

5. **A2A Protocol Binding** — The mapping between UMAO coordination concepts and the Agent-to-Agent (A2A) communication protocol, including Task lifecycle alignment, AgentCard discovery, and SSE streaming integration.

6. **Conformance Requirements** — Criteria for determining whether an implementation conforms to the UMAO specification at Core or Full conformance levels.

## Out of Scope

The following are explicitly outside the scope of this specification:

- Specific LLM provider APIs or model implementations
- Template engine implementations or template language syntax
- Deployment infrastructure (Kubernetes, WASM runtimes, container orchestration)
- Agent application logic beyond coordination primitive contracts
- Authentication, authorization, or identity management protocols
- Specific programming language bindings or SDK implementations
