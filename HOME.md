# llama-agent

**Development verification** — these badges follow the current development
workflows; they are build and test signals, not release artifacts.

[![Agent verification (Linux)](https://github.com/peterkallden/llama/actions/workflows/agent-ci.yml/badge.svg?branch=feature%2Fllama-agent)](https://github.com/peterkallden/llama/actions/workflows/agent-ci.yml)
[![Agent verification (Android)](https://github.com/peterkallden/llama/actions/workflows/agent-ci-android.yml/badge.svg?branch=feature%2Fllama-agent)](https://github.com/peterkallden/llama/actions/workflows/agent-ci-android.yml)
[![Agent verification (sanitizers)](https://github.com/peterkallden/llama/actions/workflows/agent-analysis.yml/badge.svg?branch=feature%2Fllama-agent)](https://github.com/peterkallden/llama/actions/workflows/agent-analysis.yml)

**Latest versioned release** — this tag identifies the newest
`llama-agent-v*` release; its packages are available from
[Agent releases](https://github.com/peterkallden/llama/releases).

[![Latest agent tag](https://img.shields.io/github/v/tag/peterkallden/llama?filter=llama-agent-v*&sort=semver)](https://github.com/peterkallden/llama/tags)

`llama-agent` is a foundation for building AI assistants that can work with you
over time. It can run models locally, remember conversations and tasks, make
plans, perform research, and use tools and resources you choose to allow.

You remain in control of what the assistant can access and where your data is
stored. `llama-agent` is the engine behind an assistant, rather than a finished
chat application.

`llama-agent` is a resident, host-controlled agent runtime built on
llama.cpp. It combines local inference with bounded planning, reflection and
research, persistent memory and plans, resource processing, developer tools,
sandbox workspaces, daemon transports and MCP integration.

## Experimental research

[ASTC-backed Vulkan weights](ASTC-Vulkan) is a separate research track for
standard-ASTC neural-weight storage and Vulkan execution. It is not part of
the supported llama-agent runtime surface or ordinary llama.cpp quantization
formats.

[FlyDelta sideband learning](FlyDelta-Sideband-Learning) is the corresponding
agent research track: a host-supervised way to search and evaluate small,
reversible representation-level interventions in a frozen model. It combines
established contrastive, low-rank and bounded-search ideas with a distinct
host-verified lifecycle for evidence, reuse, canary evaluation and activation;
it remains experimental and is never an implicit model change.

[Tokenwise recirculation](Tokenwise-Recirculation) is a separate, opt-in CPU experiment:
it replays a token with deep-to-shallow representation feedback and retains the replayed
KV history for later tokens. Small-model correctness/proxy measurements are recorded;
general quality benefit and production integration are not established.

## Current status

**Conditional beta.** Core runtime, tools, daemon, MCP and storage contracts
have substantial verification. Broader Linux, model-backed, multimodal and
long-running coverage remains environment-dependent.

See [Verification and Limitations](Verification-and-Limitations) for the
current evidence and qualifications.

## What it provides

- Local inference through llama.cpp, with optional explicitly configured [HTTP inference](HTTP-Inference).
- Reflective, deliberate and research-oriented turns.
- Host-controlled tools, capabilities and policy.
- Persistent memory, plans, resources and generated artifacts.
- Project relationship context, source-code navigation and revisioned investigation/document workspaces.
- Daemon protocols, MCP integration and web/Android clients.
- Optional storage, multimodal processing and sandbox execution.

## Architecture in one picture

```mermaid
flowchart TD
    A[Client or host] --> B[Daemon or embedded host]
    B --> C[llama-agent runtime]
    C --> D[Thinking and planning]
    C --> E[Approved tools]
    C --> F[Scoped state and resources]
    D --> G[llama.cpp inference]
    E --> G
    F --> C
```

The host owns lifecycle, credentials, resource authority, transport and
capabilities. The common runtime owns turn semantics, planning, thinking
phases, tool semantics, events and bounded continuation.

## Start here

- [Development](Development) — build, test and extend the project.
- [System overview](System-Overview) — understand the runtime and
  its boundaries.
- [Deployment](Deployment) — install, configure and operate the daemon.
- [Security](Security) — authority, credentials, network and
  sandbox considerations.
- [Roadmap](Roadmap) — current maturity, limitations and next work.

## Current platform view

| Platform or surface | Status | Notes |
| --- | --- | --- |
| Linux | Supported development host | CI and package workflows exist. |
| Windows | Supported development host | Debug and package workflows exist. |
| Android | Development example | Embedded Service with local GGUF or HTTPS generation, persistent SQLite resources/research, MCP and a separate server web view; not a standalone daemon or release package. |
| [Web](Web-Client) | Example client/adapter | Projects/chats, resource/data views, documents, reports and MCP Apps over daemon HTTP/SSE. |

## Releases

[Agent releases](https://github.com/peterkallden/llama/releases) contain
versioned packages when the corresponding release workflow has completed.

For running a release, see [Deployment](Deployment).

Detailed implementation notes, build commands and assurance history remain in
the code repository's [`docs/agent`](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/docs/agent).

This page is intentionally an orientation page; use the sidebar for the
architecture and development details.
