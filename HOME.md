# llama-agent

`llama-agent` is a resident, host-controlled agent runtime built on
llama.cpp. It combines local inference with bounded planning, reflection and
research, persistent memory and plans, resource processing, developer tools,
sandbox workspaces, daemon transports and MCP integration.

This wiki is the project map. It is intentionally shorter and more navigable
than the detailed engineering notes in the [code repository's `docs/agent`](https://github.com/peterkallden/llama/tree/master/docs/agent).

## What it provides

- Local model inference through the llama.cpp runtime.
- Reflective, deliberate and research-oriented turns.
- Host-owned tools, capabilities and policy snapshots.
- Persistent memory, plans, datasets and resources.
- JSONL daemon control, TCP/Unix transports, HTTP/SSE web adaptation and MCP.
- Optional SQLite storage; Cozo-backed memory and planning on supported hosts.
- Docker/Podman, Kubernetes and optional LXC sandbox workspaces.
- Native Linux and Windows hosts, an Android example and a web example client.

## Architecture in one picture

```text
client / host
     |
     v
daemon or embedded host
     |
     v
llama-agent runtime
  |       |        |
  v       v        v
thinking tools   state/resources
  |       |        |
  +-------+--------+
          |
          v
   llama.cpp inference
```

The host owns lifecycle, credentials, resource authority, transport and
capabilities. The common runtime owns turn semantics, planning, thinking
phases, tool semantics, events and bounded continuation.

## Start here

- [Development](Development) — build, test and extend the project.
- [System overview](System-Overview) — understand the runtime and
  its boundaries.
- [Concepts & glossary](Concepts) — learn the vocabulary used by the design.
- [Security](Security) — authority, credentials, network and
  sandbox considerations.
- [Roadmap](Roadmap) — current maturity, limitations and next work.

## Current platform view

| Platform or surface | Status | Notes |
| --- | --- | --- |
| Linux | Supported development host | CI and package workflows exist. |
| Windows | Supported development host | Debug and package workflows exist. |
| Android | Development example | arm64 native build, SQLite profile and emulator smoke. |
| Web | Example client/adapter | Vue/TypeScript client over daemon HTTP/SSE; daemon remains authoritative. |
| CUDA/Vulkan | Optional backends | Selected by build/package configuration. |

## Source documentation

The detailed source documents remain authoritative for implementation history,
commands and assurance evidence:

- [`docs/agent/README.md`](https://github.com/peterkallden/llama/blob/master/docs/agent/README.md)
- [`Agent Runtime`](https://github.com/peterkallden/llama/blob/master/docs/agent/agent-runtime.md)
- [`Agent Build`](https://github.com/peterkallden/llama/blob/master/docs/agent/agent-build.md)
- [`Agent Daemon Usage`](https://github.com/peterkallden/llama/blob/master/docs/agent/agent-daemon-usage.md)
- [`Agent Assurance`](https://github.com/peterkallden/llama/blob/master/docs/agent/agent-assurance.md)
- [`Agent Sandbox Workspaces`](https://github.com/peterkallden/llama/blob/master/docs/agent/agent-sandbox-workspaces.md)

Wiki status: initial map generated from the checked-out repository. Update the
short wiki pages when a public boundary or developer workflow changes; keep
long-running verification records in the code repository's `docs/agent/agent-assurance.md`.
