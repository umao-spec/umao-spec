# Multi-Agent Design Patterns in UMAO

> **Non-normative.** This document demonstrates how common multi-agent orchestration patterns decompose into UMAO's six coordination primitives. Each pattern is expressed as a minimal UMAO graph using the normative Graph IR format defined in `spec/umao-core.md`.

---

## 1. Introduction

A recurring claim in the UMAO specification is that **all coordination behavior MUST be expressible as a composition of five primitives**: Select, Delegate, Aggregate, Monitor, and FlowControl (§3). Human-in-the-loop behavior emerges from composition of Delegate (`input_required` outcome) and FlowControl (`escalate` action), not from a dedicated primitive. This document provides constructive evidence for that claim by mapping nine well-known multi-agent design patterns — drawn from AutoGen, CrewAI, LangGraph, and the broader literature — to UMAO graphs.

The patterns are not novel; they are widely recognized in multi-agent systems research and framework documentation. What is novel is the claim that a single, fixed set of typed primitives can express all of them as portable, inspectable, schema-validated Graph IR documents rather than framework-specific code.

### Structural Motifs

Every pattern in this document is built from three compositional motifs:

| Motif | Primitives involved | Topology |
|-------|---------------------|----------|
| **Chain** | Delegate → Delegate | Linear sequence; each node depends on its predecessor. |
| **Fan-out / Fan-in** | FlowControl → N × Delegate → Aggregate | Parallel dispatch with result merging. |
| **Loop with guard** | Delegate → Monitor / Select → FlowControl (cycle) | Iterative refinement with a termination condition. |

All nine patterns below are compositions of these three motifs, sometimes nested.

---

## 2. Sequential Workflow

**What it is.** A linear pipeline where each agent receives the output of the previous one. The simplest possible multi-agent pattern.

**Where it appears.** CrewAI sequential process, LangGraph linear chains, AutoGen two-agent chat.

**Primitives used:** Delegate.

```mermaid
graph LR
    D1[Delegate: Research] --> D2[Delegate: Analyze] --> D3[Delegate: Summarize]
```

**Graph IR:**

```json
{
  "metadata": {
    "spec_version": "umao-1.0",
    "graph_id": "pattern-sequential-workflow",
    "sealed": true,
    "description": "Three-agent sequential pipeline: research → analyze → summarize"
  },
  "nodes": [
    {
      "id": "research",
      "type": "delegate",
      "agent": "research-agent",
      "output_key": "research_output",
      "edges": [{ "to": "analyze" }]
    },
    {
      "id": "analyze",
      "type": "delegate",
      "agent": "analysis-agent",
      "input_mapping": { "data": "$.research_output" },
      "output_key": "analysis_output",
      "edges": [{ "to": "summarize" }]
    },
    {
      "id": "summarize",
      "type": "delegate",
      "agent": "summarizer-agent",
      "input_mapping": { "analysis": "$.analysis_output" },
      "output_key": "summary",
      "edges": []
    }
  ]
}
```

**Key insight.** The chain motif is the degenerate case: only Delegate nodes connected by sequential edges. No Select, no Aggregate, no FlowControl. UMAO does not impose overhead for simple topologies.

---

## 3. Concurrent Agents

**What it is.** Multiple agents execute the same task independently and in parallel. Results are collected after all (or some) complete.

**Where it appears.** AutoGen concurrent agents, LangGraph fan-out, parallel tool calls.

**Primitives used:** FlowControl, Delegate, Aggregate.

```mermaid
graph TD
    FC[FlowControl: fan-out] --> D1[Delegate: Agent A]
    FC --> D2[Delegate: Agent B]
    FC --> D3[Delegate: Agent C]
    D1 --> AGG[Aggregate: collect]
    D2 --> AGG
    D3 --> AGG
```

**Graph IR:**

```json
{
  "metadata": {
    "spec_version": "umao-1.0",
    "graph_id": "pattern-concurrent-agents",
    "sealed": true,
    "description": "Three agents work in parallel; results collected via Aggregate"
  },
  "nodes": [
    {
      "id": "fan-out",
      "type": "flow_control",
      "flow_policy": {
        "max_parallel": 3,
        "join_mode": "all",
        "timeout": "PT5M"
      },
      "edges": [
        { "to": "agent-a" },
        { "to": "agent-b" },
        { "to": "agent-c" }
      ]
    },
    {
      "id": "agent-a",
      "type": "delegate",
      "agent": "worker-agent-a",
      "output_key": "result_a",
      "edges": [{ "to": "collect-results" }]
    },
    {
      "id": "agent-b",
      "type": "delegate",
      "agent": "worker-agent-b",
      "output_key": "result_b",
      "edges": [{ "to": "collect-results" }]
    },
    {
      "id": "agent-c",
      "type": "delegate",
      "agent": "worker-agent-c",
      "output_key": "result_c",
      "edges": [{ "to": "collect-results" }]
    },
    {
      "id": "collect-results",
      "type": "aggregate",
      "wait_for": ["agent-a", "agent-b", "agent-c"],
      "strategy": "collect_only",
      "output_key": "all_results",
      "edges": []
    }
  ]
}
```

**Key insight.** FlowControl governs concurrency policy (`max_parallel`, `join_mode`, `timeout`). Aggregate handles result merging. The two primitives cleanly separate _how many run at once_ from _how results combine_.

---

## 4. Sequential Workflow with Handoffs

**What it is.** An agent completes its task and decides which specialized agent should handle the next step, based on its output. The routing decision is data-driven, not hardcoded.

**Where it appears.** AutoGen handoffs, OpenAI Swarm, CrewAI delegation.

**Primitives used:** Delegate, Select.

```mermaid
graph TD
    D1[Delegate: Triage Agent] --> S[Select: route by category]
    S -->|billing| D2[Delegate: Billing Specialist]
    S -->|technical| D3[Delegate: Tech Support]
    S -->|default| D4[Delegate: General Agent]
```

**Graph IR:**

```json
{
  "metadata": {
    "spec_version": "umao-1.0",
    "graph_id": "pattern-handoffs",
    "sealed": true,
    "description": "Triage agent classifies input; Select routes to specialist"
  },
  "nodes": [
    {
      "id": "triage",
      "type": "delegate",
      "agent": "triage-agent",
      "output_key": "triage_result",
      "edges": [{ "to": "route-to-specialist" }]
    },
    {
      "id": "route-to-specialist",
      "type": "select",
      "edges": [
        {
          "to": "billing-specialist",
          "guard": { "path": "$.triage_result.category", "eq": "billing" }
        },
        {
          "to": "tech-support",
          "guard": { "path": "$.triage_result.category", "eq": "technical" }
        },
        {
          "to": "general-agent",
          "guard": "default"
        }
      ]
    },
    {
      "id": "billing-specialist",
      "type": "delegate",
      "agent": "billing-agent",
      "edges": []
    },
    {
      "id": "tech-support",
      "type": "delegate",
      "agent": "tech-support-agent",
      "edges": []
    },
    {
      "id": "general-agent",
      "type": "delegate",
      "agent": "general-support-agent",
      "edges": []
    }
  ]
}
```

**Key insight.** Select is the structural primitive for data-driven branching. The guard conditions are evaluated against materialized state (the triage agent's output), not against conversation content. This makes the routing decision inspectable and deterministic for any given state.

---

## 5. Mixture of Agents (MoA)

**What it is.** Multiple agents independently propose answers to the same question. A synthesizer agent then reads all proposals and produces a final, higher-quality answer. The quality gain comes from diverse perspectives.

**Where it appears.** Together AI Mixture of Agents, ensemble methods, LLM voting.

**Primitives used:** FlowControl, Delegate, Aggregate.

```mermaid
graph TD
    FC[FlowControl: fan-out] --> P1[Delegate: Proposer 1]
    FC --> P2[Delegate: Proposer 2]
    FC --> P3[Delegate: Proposer 3]
    P1 --> AGG[Aggregate: collect_only]
    P2 --> AGG
    P3 --> AGG
    AGG --> SYN[Delegate: Synthesizer]
```

**Graph IR:**

```json
{
  "metadata": {
    "spec_version": "umao-1.0",
    "graph_id": "pattern-mixture-of-agents",
    "sealed": true,
    "description": "Three proposer agents generate answers; a synthesizer merges them"
  },
  "nodes": [
    {
      "id": "fan-out",
      "type": "flow_control",
      "flow_policy": { "max_parallel": 3, "join_mode": "all" },
      "edges": [
        { "to": "proposer-1" },
        { "to": "proposer-2" },
        { "to": "proposer-3" }
      ]
    },
    {
      "id": "proposer-1",
      "type": "delegate",
      "agent": "proposer-agent-alpha",
      "output_key": "proposal_1",
      "edges": [{ "to": "collect-proposals" }]
    },
    {
      "id": "proposer-2",
      "type": "delegate",
      "agent": "proposer-agent-beta",
      "output_key": "proposal_2",
      "edges": [{ "to": "collect-proposals" }]
    },
    {
      "id": "proposer-3",
      "type": "delegate",
      "agent": "proposer-agent-gamma",
      "output_key": "proposal_3",
      "edges": [{ "to": "collect-proposals" }]
    },
    {
      "id": "collect-proposals",
      "type": "aggregate",
      "wait_for": ["proposer-1", "proposer-2", "proposer-3"],
      "strategy": "collect_only",
      "output_key": "all_proposals",
      "edges": [{ "to": "synthesize" }]
    },
    {
      "id": "synthesize",
      "type": "delegate",
      "agent": "synthesizer-agent",
      "input_mapping": { "proposals": "$.all_proposals" },
      "output_key": "final_answer",
      "edges": []
    }
  ]
}
```

**Key insight.** MoA is concurrent agents (pattern §3) with an additional synthesis step. The topology is identical to fan-out/fan-in, but the _semantic role_ of the final Delegate changes from "collect" to "synthesize." UMAO captures this in the graph structure; the difference in agent behavior is the agent's concern, not the coordinator's.

---

## 6. Reflection

**What it is.** An agent generates output, a critic agent reviews it, and the generator refines its output based on the critique. The loop continues until the critic is satisfied or a maximum iteration count is reached.

**Where it appears.** AutoGen reflection, self-refine prompting, LATS, Reflexion.

**Primitives used:** Delegate, Select, FlowControl.

```mermaid
graph TD
    GEN[Delegate: Generator] --> CRITIC[Delegate: Critic]
    CRITIC --> GATE[Select: quality gate]
    GATE -->|approved| OUT[Delegate: Finalize]
    GATE -->|needs_revision| FC[FlowControl: loop]
    FC -->|loop to generator| GEN
```

**Graph IR:**

```json
{
  "metadata": {
    "spec_version": "umao-1.0",
    "graph_id": "pattern-reflection",
    "sealed": true,
    "description": "Generator-critic loop with quality gate and max 3 iterations"
  },
  "nodes": [
    {
      "id": "generate",
      "type": "delegate",
      "agent": "generator-agent",
      "output_key": "draft",
      "edges": [{ "to": "critique" }]
    },
    {
      "id": "critique",
      "type": "delegate",
      "agent": "critic-agent",
      "input_mapping": { "draft": "$.draft" },
      "output_key": "critique_result",
      "edges": [{ "to": "quality-gate" }]
    },
    {
      "id": "quality-gate",
      "type": "select",
      "edges": [
        {
          "to": "finalize",
          "guard": { "path": "$.critique_result.approved", "eq": true }
        },
        {
          "to": "loop-back",
          "guard": "default"
        }
      ]
    },
    {
      "id": "loop-back",
      "type": "flow_control",
      "flow_policy": {
        "allow_cycles": true,
        "max_parallel": 1
      },
      "edges": [{ "to": "generate" }]
    },
    {
      "id": "finalize",
      "type": "delegate",
      "agent": "finalizer-agent",
      "input_mapping": { "draft": "$.draft" },
      "output_key": "final_output",
      "edges": []
    }
  ]
}
```

**Key insight.** The loop motif requires exactly three roles: a _body_ (generate + critique), a _guard_ (Select evaluating the critique), and a _control_ (FlowControl with `allow_cycles: true` routing back to the body). This is the same structure used in IEC 61131-3 function block loops — see `primer/iec-61131-heritage.md`.

---

## 7. Multi-Agent Debate

**What it is.** Multiple agents argue about the same question across multiple rounds. Each round, every agent sees the other agents' previous arguments and refines its own position. A judge or convergence check determines when to stop.

**Where it appears.** AutoGen multi-agent debate, Society of Mind, debate-based reasoning.

**Primitives used:** FlowControl, Delegate, Aggregate, Monitor.

```mermaid
graph TD
    FC_OUT[FlowControl: fan-out round] --> D1[Delegate: Debater A]
    FC_OUT --> D2[Delegate: Debater B]
    FC_OUT --> D3[Delegate: Debater C]
    D1 --> AGG[Aggregate: collect arguments]
    D2 --> AGG
    D3 --> AGG
    AGG --> MON[Monitor: convergence check]
    MON -->|converged| JUDGE[Delegate: Judge]
    MON -->|not converged| FC_LOOP[FlowControl: next round]
    FC_LOOP -->|loop| FC_OUT
```

**Graph IR:**

```json
{
  "metadata": {
    "spec_version": "umao-1.0",
    "graph_id": "pattern-multi-agent-debate",
    "sealed": true,
    "description": "Three debaters argue for up to 5 rounds; judge decides when converged"
  },
  "nodes": [
    {
      "id": "debate-round",
      "type": "flow_control",
      "flow_policy": {
        "max_parallel": 3,
        "join_mode": "all",
        "allow_cycles": true
      },
      "edges": [
        { "to": "debater-a" },
        { "to": "debater-b" },
        { "to": "debater-c" }
      ]
    },
    {
      "id": "debater-a",
      "type": "delegate",
      "agent": "debater-agent-a",
      "output_key": "argument_a",
      "edges": [{ "to": "collect-arguments" }]
    },
    {
      "id": "debater-b",
      "type": "delegate",
      "agent": "debater-agent-b",
      "output_key": "argument_b",
      "edges": [{ "to": "collect-arguments" }]
    },
    {
      "id": "debater-c",
      "type": "delegate",
      "agent": "debater-agent-c",
      "output_key": "argument_c",
      "edges": [{ "to": "collect-arguments" }]
    },
    {
      "id": "collect-arguments",
      "type": "aggregate",
      "wait_for": ["debater-a", "debater-b", "debater-c"],
      "strategy": "collect_only",
      "output_key": "round_arguments",
      "edges": [{ "to": "check-convergence" }]
    },
    {
      "id": "check-convergence",
      "type": "monitor",
      "watch": [
        {
          "condition": { "path": "$.round_arguments.agreement_score", "gte": 0.85 },
          "edge_to": "judge"
        }
      ],
      "timeout": "PT2M",
      "on_timeout": "judge",
      "edges": [
        { "to": "judge", "guard": { "path": "$.round_arguments.agreement_score", "gte": 0.85 } },
        { "to": "next-round", "guard": "default" }
      ]
    },
    {
      "id": "next-round",
      "type": "flow_control",
      "flow_policy": { "allow_cycles": true },
      "edges": [{ "to": "debate-round" }]
    },
    {
      "id": "judge",
      "type": "delegate",
      "agent": "judge-agent",
      "input_mapping": { "arguments": "$.round_arguments" },
      "output_key": "verdict",
      "edges": []
    }
  ]
}
```

**Key insight.** Debate is a _nested motif_: fan-out/fan-in (one round) wrapped in a loop with guard (convergence check). Monitor serves as the convergence sensor, emitting an event when agreement is reached. This pattern demonstrates that UMAO's primitive set handles iterative multi-party interaction without special-purpose "conversation" or "chat" abstractions.

---

## 8. Group Chat

**What it is.** Multiple agents take turns in a shared conversation. A speaker-selection mechanism determines who speaks next. The conversation continues until a termination condition is met (max turns, goal achieved, etc.).

**Where it appears.** AutoGen group chat, CrewAI crew conversations, multi-agent roundtable.

**Primitives used:** Select, Delegate, Monitor, FlowControl.

```mermaid
graph TD
    SEL[Select: pick next speaker] -->|agent-a| DA[Delegate: Agent A speaks]
    SEL -->|agent-b| DB[Delegate: Agent B speaks]
    SEL -->|agent-c| DC[Delegate: Agent C speaks]
    DA --> MON[Monitor: check termination]
    DB --> MON
    DC --> MON
    MON -->|continue| FC[FlowControl: next turn]
    MON -->|done| FIN[Delegate: Summarize conversation]
    FC -->|loop| SEL
```

**Graph IR:**

```json
{
  "metadata": {
    "spec_version": "umao-1.0",
    "graph_id": "pattern-group-chat",
    "sealed": true,
    "description": "Round-robin group chat with three agents; Monitor checks for goal completion"
  },
  "nodes": [
    {
      "id": "select-speaker",
      "type": "select",
      "edges": [
        {
          "to": "agent-a-speaks",
          "guard": { "path": "$.conversation.next_speaker", "eq": "agent-a" }
        },
        {
          "to": "agent-b-speaks",
          "guard": { "path": "$.conversation.next_speaker", "eq": "agent-b" }
        },
        {
          "to": "agent-c-speaks",
          "guard": { "path": "$.conversation.next_speaker", "eq": "agent-c" }
        },
        {
          "to": "agent-a-speaks",
          "guard": "default"
        }
      ]
    },
    {
      "id": "agent-a-speaks",
      "type": "delegate",
      "agent": "chat-agent-a",
      "output_key": "last_message",
      "edges": [{ "to": "check-done" }]
    },
    {
      "id": "agent-b-speaks",
      "type": "delegate",
      "agent": "chat-agent-b",
      "output_key": "last_message",
      "edges": [{ "to": "check-done" }]
    },
    {
      "id": "agent-c-speaks",
      "type": "delegate",
      "agent": "chat-agent-c",
      "output_key": "last_message",
      "edges": [{ "to": "check-done" }]
    },
    {
      "id": "check-done",
      "type": "monitor",
      "watch": [
        {
          "condition": { "path": "$.last_message.terminate", "eq": true },
          "edge_to": "summarize"
        }
      ],
      "edges": [
        { "to": "summarize", "guard": { "path": "$.last_message.terminate", "eq": true } },
        { "to": "next-turn", "guard": "default" }
      ]
    },
    {
      "id": "next-turn",
      "type": "flow_control",
      "flow_policy": { "allow_cycles": true },
      "edges": [{ "to": "select-speaker" }]
    },
    {
      "id": "summarize",
      "type": "delegate",
      "agent": "summarizer-agent",
      "output_key": "conversation_summary",
      "edges": []
    }
  ]
}
```

**Key insight.** Group chat emerges from the loop motif with Select as the speaker selector. Each turn is: Select (who speaks) → Delegate (agent speaks) → Monitor (is the conversation done?) → FlowControl (loop or exit). There is no special "chat" primitive — the conversational turn-taking structure is just a guarded cycle in the graph.

---

## 9. Code Execution

**What it is.** An agent generates code. A sandboxed executor runs the code. If execution fails, the generator revises and tries again. Monitoring ensures safety constraints (runtime limits, resource usage) are enforced.

**Where it appears.** AutoGen code executors, OpenAI Code Interpreter, LangGraph tool nodes.

**Primitives used:** Delegate, Monitor, Select, FlowControl.

```mermaid
graph TD
    GEN[Delegate: Code Generator] --> EXEC[Delegate: Code Executor]
    EXEC --> MON[Monitor: safety + result check]
    MON -->|success| OUT[Delegate: Format Output]
    MON -->|error| SEL[Select: retry or abort]
    SEL -->|retry| FC[FlowControl: loop]
    SEL -->|abort| ERR[Delegate: Error Report]
    FC -->|loop| GEN
```

**Graph IR:**

```json
{
  "metadata": {
    "spec_version": "umao-1.0",
    "graph_id": "pattern-code-execution",
    "sealed": true,
    "description": "Generate code, execute in sandbox, retry on failure up to 3 times"
  },
  "nodes": [
    {
      "id": "generate-code",
      "type": "delegate",
      "agent": "code-generator-agent",
      "output_key": "generated_code",
      "edges": [{ "to": "execute-code" }]
    },
    {
      "id": "execute-code",
      "type": "delegate",
      "agent": "sandbox-executor",
      "input_mapping": { "code": "$.generated_code" },
      "output_key": "execution_result",
      "edges": [
        { "to": "check-result" },
        { "to": "decide-retry", "on_failure": true }
      ]
    },
    {
      "id": "check-result",
      "type": "monitor",
      "watch": [
        {
          "condition": { "path": "$.execution_result.exit_code", "eq": 0 },
          "edge_to": "format-output"
        }
      ],
      "edges": [
        { "to": "format-output", "guard": { "path": "$.execution_result.exit_code", "eq": 0 } },
        { "to": "decide-retry", "guard": "default" }
      ]
    },
    {
      "id": "decide-retry",
      "type": "select",
      "edges": [
        {
          "to": "retry-loop",
          "guard": { "path": "$.execution_result.attempt", "lt": 3 }
        },
        {
          "to": "error-report",
          "guard": "default"
        }
      ]
    },
    {
      "id": "retry-loop",
      "type": "flow_control",
      "flow_policy": { "allow_cycles": true },
      "edges": [{ "to": "generate-code" }]
    },
    {
      "id": "format-output",
      "type": "delegate",
      "agent": "output-formatter",
      "input_mapping": { "result": "$.execution_result" },
      "output_key": "final_output",
      "edges": []
    },
    {
      "id": "error-report",
      "type": "delegate",
      "agent": "error-reporter",
      "output_key": "error_output",
      "edges": []
    }
  ]
}
```

**Key insight.** Code execution combines the reflection loop (generate → execute → check → retry) with Monitor for safety constraints. The executor agent is just another Delegate target — UMAO makes no distinction between "LLM agents" and "tool agents." Both are agents that accept a task and return a result.

---

## 10. Human-in-the-Loop

**What it is.** The workflow pauses at a critical decision point and waits for a human (or external system) to provide input before proceeding. The human's decision routes the workflow to different branches.

**Where it appears.** AutoGen human proxy, approval gates, supervised autonomy, content moderation pipelines.

**Primitives used:** Delegate (with `input_required` outcome), Aggregate, FlowControl (with `escalate` reaction policy).

```mermaid
graph TD
    FC[FlowControl: fan-out] --> D1[Delegate: Analysis A]
    FC --> D2[Delegate: Analysis B]
    D1 --> AGG[Aggregate: merge]
    D2 --> AGG
    AGG --> REV[Delegate: Human Review Agent]
    REV -->|approved| PUB[Delegate: Publish]
    REV -->|rejected| DISC[Delegate: Discard]
    REV -->|input_required| ESC[FlowControl: escalate]
```

**Graph IR:**

```json
{
  "metadata": {
    "spec_version": "umao-1.0",
    "graph_id": "pattern-human-in-the-loop",
    "sealed": true,
    "description": "Parallel analysis with human approval gate before publishing"
  },
  "nodes": [
    {
      "id": "fan-out",
      "type": "flow_control",
      "flow_policy": { "max_parallel": 2, "join_mode": "all" },
      "edges": [
        { "to": "analysis-a" },
        { "to": "analysis-b" }
      ]
    },
    {
      "id": "analysis-a",
      "type": "delegate",
      "agent": "analysis-agent-a",
      "output_key": "result_a",
      "edges": [{ "to": "merge" }]
    },
    {
      "id": "analysis-b",
      "type": "delegate",
      "agent": "analysis-agent-b",
      "output_key": "result_b",
      "edges": [{ "to": "merge" }]
    },
    {
      "id": "merge",
      "type": "aggregate",
      "wait_for": ["analysis-a", "analysis-b"],
      "strategy": "collect_only",
      "output_key": "combined_analysis",
      "edges": [{ "to": "human-review" }]
    },
    {
      "id": "human-review",
      "type": "delegate",
      "agent": "human-review-agent",
      "input_mapping": { "analysis": "$.combined_analysis" },
      "output_key": "review_decision",
      "edges": [
        { "to": "publish", "guard": { "path": "$.review_decision.verdict", "eq": "approved" } },
        { "to": "discard", "guard": "default" }
      ]
    },
    {
      "id": "publish",
      "type": "delegate",
      "agent": "publishing-service",
      "edges": []
    },
    {
      "id": "discard",
      "type": "delegate",
      "agent": "discard-service",
      "edges": []
    },
    {
      "id": "escalate",
      "type": "delegate",
      "agent": "escalation-service",
      "edges": []
    }
  ]
}
```

**Key insight.** Human-in-the-loop is not a separate primitive — it emerges from composition. When the `human-review-agent` requires human input, it returns an `input_required` outcome with an `agent_question` and `continuation_id`. The coordinator suspends execution and surfaces the question externally. When the human responds, the coordinator resumes via `resume_async`, injecting the answer into the waiting node. The FlowControl reaction policy can further route based on the `input_required` state via the `escalate` action. This composition approach is both simpler and more flexible than a dedicated primitive — any Delegate node can become a HiL gate without changing graph topology.

---

## 11. Completeness Argument

The table below summarizes the primitive coverage across all nine patterns:

| Pattern | Select | Delegate | Aggregate | Monitor | FlowControl |
|---------|:------:|:--------:|:---------:|:-------:|:-----------:|
| Sequential Workflow | | ● | | | |
| Concurrent Agents | | ● | ● | | ● |
| Handoffs | ● | ● | | | |
| Mixture of Agents | | ● | ● | | ● |
| Reflection | ● | ● | | | ● |
| Multi-Agent Debate | | ● | ● | ● | ● |
| Group Chat | ● | ● | | ● | ● |
| Code Execution | ● | ● | | ● | ● |
| Human-in-the-Loop | | ● | ● | | ● |

Observations:

1. **Delegate is universal.** Every pattern involves at least one Delegate — it is the workhorse that binds computation to agents.
2. **FlowControl enables iteration.** Every pattern involving loops or parallelism uses FlowControl. Without it, only linear chains are possible.
3. **Select enables branching.** Patterns with data-driven routing use Select for deterministic, inspectable branching.
4. **Aggregate enables convergence.** Patterns with multiple parallel branches use Aggregate to collect and merge results.
5. **Monitor enables observation.** Patterns with runtime quality checks or convergence detection use Monitor as a read-only sensor.
6. **Human-in-the-loop emerges from composition.** The HiL pattern uses Delegate (`input_required` outcome) + FlowControl (`escalate` action) to model the boundary between autonomous and human-supervised execution — no dedicated primitive needed.

No pattern required a primitive not in the set. No pattern required framework-specific constructs (conversation managers, chat history stores, agent registries). The five UMAO primitives, composed through the three structural motifs (chain, fan-out/fan-in, loop with guard), are sufficient to express every well-known multi-agent design pattern in the literature.

---

## 12. Relationship to Existing Examples

The `examples/` directory in this repository contains Graph IR files that correspond to several of these patterns in the CFB wire format used by the PromptFleet implementation:

| Example file | Corresponding pattern |
|---|---|
| `sequential-pipeline.json` | Sequential Workflow (§2) |
| `fan-out-fan-in.json` | Concurrent Agents (§3) / Mixture of Agents (§5) |
| `monitored-workflow.json` | Sequential Workflow with Monitor/FlowControl anchors |

The Graph IR examples in this document use the normative format defined in `spec/umao-core.md` (Section 5 and Appendix B). The `examples/` directory uses the CFB wire format defined in `schemas/graph-ir.schema.json`. Both representations encode the same coordination semantics; they differ in serialization structure. See `primer/architecture.md` for the normalization pipeline that transforms one into the other.
