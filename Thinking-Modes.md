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

## Which mode should a caller expect?

Use **chat** for ordinary bounded generation. Use **reflective** when a short
self-review improves reliability without creating a full work plan. Use
**deliberate** when the task needs explicit steps, observations and revision.
Use **research** when the answer must acquire, compare and verify evidence.

The mode changes the runtime's reasoning path and budget, not its authority.
Every mode still uses the same session, resource boundary, tool profile,
cancellation identity and terminal-result contract. A research turn therefore
does not gain network or MCP access unless the host already allowed it.

## Source home

- [Deliberation policy](https://github.com/peterkallden/llama/tree/master/common/agent/thinking)
- [Reflection and research phases](https://github.com/peterkallden/llama/tree/master/common/agent/thinking/phases)
- [Research controller and workspace](https://github.com/peterkallden/llama/tree/master/common/agent/thinking/research)
