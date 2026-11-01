# Platforms and clients

| Surface | Role |
| --- | --- |
| Linux daemon/CLI | Primary CI-compatible host and packaging path. |
| Windows daemon/CLI | Debug, package and service-oriented development path. |
| Android example | Embedded native `Service` host: one local GGUF model, CPU/optional Vulkan, SQLite state, events, cancellation and HTTPS MCP. |
| [Web example](Web-Client) | Vue/TypeScript workspace plus HTTP/SSE adapter: projects/chats, resources, data/workflow inspection, documents, graphs and MCP Apps. |

Inference backends are selected by the normal llama.cpp build configuration;
agent packaging includes CPU and optional CUDA/Vulkan variants where the
workflow supports them.

The Android example intentionally keeps an embedded, local profile: it does
not enable Cozo, standalone daemon transports, the resident multi-model loader,
external processors or external sandbox backends. Its Activity is a client of
`AgentRuntimeService`, which owns the single native worker queue and JNI bridge
to the common runtime. See [Android Integration](Android-Integration) for the
supported surface, lifecycle and deliberate limits.

The web example owns presentation and browser transport only; the daemon
remains its authority.

See [Web client](Web-Client) for a view-by-view guide, typical usage, setup and the
boundary between browser drafts, daemon state and app permissions.
