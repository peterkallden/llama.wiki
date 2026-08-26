# Platforms and clients

| Surface | Role |
| --- | --- |
| Linux daemon/CLI | Primary CI-compatible host and packaging path. |
| Windows daemon/CLI | Debug, package and service-oriented development path. |
| Android example | Native arm64 integration with CPU/Vulkan and SQLite profile. |
| Web example | Vue/TypeScript UI plus HTTP/SSE adapter over the daemon. |

Inference backends are selected by the normal llama.cpp build configuration;
agent packaging includes CPU and optional CUDA/Vulkan variants where the
workflow supports them.

The Android example intentionally does not enable Cozo, daemon or external
sandbox backends. The web example owns presentation and browser transport only.
