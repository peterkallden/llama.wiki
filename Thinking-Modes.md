# Thinking Modes

Agent thinking has a deliberately small vocabulary. `direct` is a chat
behavior, not an agent thinking mode.

| Mode | Plan | Reflection | Research |
| --- | --- | --- | --- |
| Reflective | Optional/minimal | Yes, bounded | No |
| Deliberate | Required | Yes, with step and answer review | No |
| Research | Required | Yes | Yes, with evidence and verification |

The conceptual flows are:

```text
reflective: understand -> act/reason -> draft -> review -> answer
deliberate: frame -> plan -> execute -> review -> revise -> answer
research:   gap -> query -> source -> evidence -> compare -> synthesize -> verify
```

The host-owned escalation policy may move a turn upward from reflective to
deliberate or research when bounded signals justify it. Escalation is monotonic,
does not create a second turn and cannot widen the resolved tool profile.
