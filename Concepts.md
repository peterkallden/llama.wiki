# Concepts

This page defines the vocabulary used throughout the llama-agent wiki.

| Concept | Meaning |
| --- | --- |
| Host | The platform-owned integration layer responsible for lifecycle, credentials, resources, transport and authority. |
| Runtime | The portable agent engine that owns turns, thinking phases, planning, tool semantics and events. |
| Turn | One bounded unit of agent work, including inference, optional actions and a terminal result or continuation checkpoint. |
| Session | A host-managed conversation and execution context. Turns are serialized within a session lane. |
| Tool view | The resolved, immutable set of tools and capabilities exposed to a runtime instance. |
| Resource | A host-authorized input, derived artifact or reference with bounded reads and provenance. |
| Plan | Structured, scope-aware work state used by deliberate and research flows. |
| Thinking mode | The selected execution style, such as chat, reflective, deliberate or research. |
| Continuation | A bounded hand-off of working state when context pressure or a deadline prevents completion in one slice. |
| Transport | A protocol adapter for commands and events. It does not define agent semantics. |

The important distinction is authority: the model can propose a tool call, but
only the host-resolved tool view can authorize and execute it.
