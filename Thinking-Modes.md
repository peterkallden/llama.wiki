# Thinking Modes

Agent thinking has a deliberately small vocabulary. `direct` is a chat
behavior, not an agent thinking mode.

| Mode | Plan | Reflection | Research |
| --- | --- | --- | --- |
| Reflective | Optional/minimal | Yes, bounded | No |
| Deliberate | Required | Yes, with step and answer review | No |
| Research | Required | Yes | Yes, with evidence and verification |

The conceptual flows are:

```mermaid
flowchart TD
    A[Reflective] --> A1[Understand] --> A2[Act or reason] --> A3[Draft] --> A4[Review] --> A5[Answer]
    B[Deliberate] --> B1[Frame] --> B2[Plan] --> B3[Execute] --> B4[Review] --> B5[Revise] --> B6[Answer]
    C[Research] --> C1[Gap] --> C2[Query] --> C3[Source] --> C4[Evidence] --> C5[Compare] --> C6[Synthesize] --> C7[Verify]
```

The host-owned escalation policy may move a turn upward from reflective to
deliberate or research when bounded signals justify it. Escalation is monotonic,
does not create a second turn and cannot widen the resolved tool profile.

## Cognitive activity inside a turn

The runtime now distinguishes three axes: `chat|agent` is the runtime mode;
`reflective|deliberate|research` is the assurance/thinking policy; and
`frame|execute|reflect|explore` describes the current cognitive activity.
The last axis supplies short instructions to model calls and emits transition
traces. It is turn-local, separate from workflow execution authority, and is
not persisted as a plan or workflow property.

```mermaid
stateDiagram-v2
    frame --> execute
    frame --> explore
    execute --> reflect
    reflect --> execute
    reflect --> frame
    reflect --> explore
    explore --> frame
```

Reflection uses existing repair, replan and research-escalation signals.
After bounded evidence acquisition, research returns to framing. A cognitive
transition retains the turn identity and cannot widen the route's tools.
See [Workflow orchestration](Workflow-Orchestration) for the separate
capability envelope and continuation rules, and [Model-facing DSL](Model-Facing-DSL)
for planning and reflection output contracts.

## Choosing a thinking policy

Workflows may declare `preferred_thinking_mode: deliberate|research`. Automatic
selection considers that preference after route resolution, on resume and at a declared
handoff. Explicit requested mode, host escalation limits and an already higher mode take
precedence. Preference grants no extra tool, plan-revision or research budget. Traces
record the preference, effective mode and any denial. See [Workflow orchestration](Workflow-Orchestration).

Use **chat** for ordinary bounded generation. Use **reflective** when a short
self-review improves reliability without creating a full work plan. Use
**deliberate** when the task needs explicit steps, observations and revision.
Use **research** when the answer must acquire, compare and verify evidence.

The mode changes the runtime's reasoning path and budget, not its authority.
Every mode still uses the same session, resource boundary, tool profile,
cancellation identity and terminal-result contract. A research turn therefore
does not gain network or MCP access unless the host already allowed it.

## Source home

- [Cognitive transition validation](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/agent/thinking/cognitive-mode.cpp)
- [Current runtime design](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-runtime.md)

- [Deliberation policy](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/common/agent/thinking)
- [Reflection and research phases](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/common/agent/thinking/phases)
- [Research controller and workspace](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/common/agent/thinking/research)
