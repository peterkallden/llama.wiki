# Repository structure

The project is a llama.cpp repository with the agent runtime layered beside
the existing inference library and applications.

| Area | Responsibility |
| --- | --- |
| `common/agent/` | Portable contracts and runtime implementation. |
| `common/agent/runtime/` | Turn execution, planning, inference and tool runtime seams. |
| `common/agent/thinking/` | Reflection, deliberation and research phases. |
| `common/agent/tooling/` | Tool schemas, catalog, registry, routing and host adapters. |
| `common/agent/sandbox/` | Local, Docker/Podman, Kubernetes and LXC backends. |
| `common/agent/storage/` | Optional storage implementations, including SQLite. |
| `tools/agent/` | CLI, daemon, MCP, resource, host and web adapters. |
| `pocs/agent/` | Model-free smoke programs and focused executable checks. |
| `tests/` | Core deterministic contracts and component tests. |
| `docs/agent/` | Detailed design, build, usage and assurance records. |
| `docs/examples/` | Copyable configurations, JSONL requests and service files. |
| `examples/llama.android/` | Android app and native integration example. |
| `examples/llama-agent.web/` | Vue/TypeScript browser client and HTTP/SSE adapter example. |
| `.github/workflows/` | Linux, Android, sanitizer, packaging and release workflows. |

Avoid treating generated `build-*`, Android build output or web
`node_modules` as source architecture.

For the actual CMake libraries, their dependency direction and the decisions
behind their boundaries, see [Library Architecture](Library-Architecture).
