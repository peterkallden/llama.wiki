# Library architecture

The agent is not one large library. It is assembled from a small set of
libraries with different responsibilities, then exposed through host programs
such as the daemon, CLI, MCP adapter, web adapter and Android integration.

This division lets an embedding application use the parts it needs without
also inheriting a particular user interface, transport or storage backend. It
also makes the boundaries visible when a change is being designed: a feature
belongs in the lowest layer that can own it without learning about a host.

## How the pieces fit together

```mermaid
flowchart BT
    L["llama.cpp and ggml"] --> C["llama-common"]
    C --> P["llama-agent-protocol"]
    C --> D["llama-agent-dataset-contracts"]
    C --> M["llama-agent-memory"]
    M --> N["llama-agent-plan"]
    D --> T["llama-agent-tooling"]
    M --> T
    N --> T
    P --> A["llama-agent-core"]
    D --> A
    M --> A
    N --> A
    T --> A
    A --> FD["llama-agent-flydelta"]
    FD --> H
    S["Optional sandbox backends"] --> T
    DB["Optional SQLite or Cozo storage"] --> M
    DB --> N
    A --> H["Daemon, CLI, MCP, web and Android hosts"]
```

An arrow means that the component above relies on the component below. A host
therefore starts from `llama-agent-core`, but the core does not need to know
whether it is being used by a terminal, browser or mobile application.

## Foundation libraries

| Library | Owns | Does not own |
| --- | --- | --- |
| `llama-common-base` | Shared build information and small common support. | Agent behaviour or model interaction. |
| `llama-common` | Common llama.cpp-facing utilities and shared C++ facilities. | Agent policy, plans, memories or host-specific UI. |
| llama.cpp and ggml | Model loading, inference and low-level compute. | Agent orchestration, tool authority or persistence policy. |

These are the foundation beneath the agent. The agent libraries build on the
existing llama.cpp project rather than replacing its inference stack.

## Agent libraries

| Library | Responsibility | Why it is separate |
| --- | --- | --- |
| `llama-agent-protocol` | JSONL and SSE framing. | Clients can share a wire contract without linking planning, tools or runtime semantics. |
| `llama-agent-dataset-contracts` | Dataset-facing contracts used by agent features. | Contract consumers should not need a full runtime dependency. |
| `llama-agent-memory` (`llama-memory`) | Memory types, retrieval, policies, stores and memory-tool service. | Memory is useful to planning and tooling, but must not depend on either. |
| `llama-agent-plan` (`llama-plan`) | Goals, blueprints, scheduling, selection and plan storage. | Planning builds on memory, while keeping its own domain model and lifecycle. |
| `llama-agent-tooling` | Tool schemas, catalog, registry, navigation, compact projection and native adapters. | Tool families evolve frequently; isolating them avoids relinking the planning and thinking implementation for every tool change. |
| `llama-agent-core` | Bootstrap, packages, runtime orchestration, learning, reflection, research and prepared generation. | This is the composition layer: it coordinates the agent but delegates storage, tools and transport to the lower layers. |

`llama-agent-core` is the normal integration point for a host. It depends on
memory, planning, tooling and protocol libraries; the reverse dependency is
not allowed. That direction is what keeps a tool implementation from taking
control of the runtime, and keeps a transport choice from leaking into the
agent's decisions.

## Production composition and FlyDelta isolation

Production agent targets now live under `common/agent/CMakeLists.txt` and
`tools/agent/CMakeLists.txt`; `pocs/agent` holds smoke/research targets.
`llama-agent-poc` remains a compatibility alias for core, not its ownership path.

The separate `llama-agent-flydelta` library depends on `llama-agent-core` and
owns FlyDelta-specific algorithms and contracts. Ordinary learning/SFT and
SemiOracle candidate support remain available through core without requiring
FlyDelta. Physical inference, storage adapters and daemon composition remain
host responsibilities.

The host build further separates runtime adapters, selection, packages,
engine and session host, plus adaptation storage. This keeps workflow
selection, execution, persistence and lifecycle authority in their respective
seams while exposing the shared runtime-support composition to programs.

Source: [Core/FlyDelta build boundaries](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/agent/CMakeLists.txt)
and [host libraries](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/tools/agent/CMakeLists.txt).

## Optional backend implementations

Some capabilities are deliberately selected by build and host configuration.
Their presence is not a promise that they are enabled for every deployment.

| Component | When present | Role |
| --- | --- | --- |
| `llama-agent-sandbox` | `LLAMA_AGENT_SANDBOX` is enabled. | Local, Docker/Podman, Kubernetes and LXC execution backends. The host still decides which backend, if any, is authorized. |
| `llama-agent-storage-sqlite` | `LLAMA_AGENT_STORAGE_SQLITE` is enabled. | SQLite implementation used by memory and plan storage. Android may build the vendored SQLite amalgamation as `llama-agent-sqlite3`; other platforms use a system SQLite dependency. |
| Cozo support | `LLAMA_MEMORY_COZO` or `LLAMA_PLAN_COZO` is enabled and Cozo is available. | Optional graph-oriented memory and plan implementations. `llama-agent-storage-cozo` also supplies the richer structured-data adapter and the current persistent resource metadata catalog when memory Cozo support is selected. |

The domain libraries keep their memory and plan contracts even when a backend
is not selected. This permits an in-memory setup for development, a SQLite
setup for a local installation, or another supported backend without changing
the runtime's public responsibilities.

Resource persistence pairs a metadata catalog with an independent blob store. The
generic daemon's durable profile remains Cozo metadata plus filesystem blobs. Android
now composes a dedicated SQLite catalog and the shared research-host persistence seam;
this does not add a generic desktop SQLite metadata selector. See
[Storage Backends and Capabilities](Storage-Backends-and-Capabilities) for the
capability matrix and the remaining parity work.

## Libraries versus hosts

`tools/agent/` contains important code, but much of it is not a reusable
library. It contains host programs and adapters that choose configuration,
credentials, transports, filesystems and process lifetime. Examples include:

- the daemon, which owns the long-running service boundary;
- the CLI, which turns command-line input into a host configuration;
- MCP and web adapters, which translate external requests and events;
- resource, data and diagnostics integrations; and
- the Android integration, which connects the native runtime to an app.

This distinction is intentional. A library provides agent capability; a host
decides whether that capability is exposed, configured and authorized in one
specific environment. The security model therefore lives at the host boundary
even when the reusable code lives below it.

## Rules for placing new code

When adding a feature, use these questions to choose its home:

1. Is it a model/inference concern shared with llama.cpp? Put it below the
   agent, in the existing common or inference layers.
2. Is it a stable wire format with no agent policy? Put it in
   `llama-agent-protocol`.
3. Is it a memory or planning concept that should work without a specific
   tool? Put it in `llama-agent-memory` or `llama-agent-plan`.
4. Is it a tool contract, catalog entry, compact schema or adapter? Put it in
   `llama-agent-tooling`.
5. Does it coordinate a turn, phase, package or learning behaviour? It belongs
   in `llama-agent-core`.
6. Does it select credentials, processes, network exposure, UI or a platform
   runtime? It belongs in a host adapter, not in the portable core.

Do not create a new library merely because code lives in a new directory. A
new target is justified when it creates a useful dependency boundary: for
example, a reusable contract, an optional backend, or a subsystem whose change
rate should not force unrelated libraries to rebuild.

## Current implementation and design direction

The host split is now represented by actual targets in `tools/agent/CMakeLists.txt`:
`llama-agent-runtime-adapters`, `-selection`, `-packages`, `-engine`, `-host` and `-support`,
plus daemon/MCP/CLI and resource/data/adaptation-storage targets. `llama-agent-code`
owns clangd integration independently of `llama-agent-diagnostics`. Portable graph and
prediction contracts stay in common libraries; host source/network/storage effects stay
behind adapters. These build boundaries do not create separate runtimes or data stores.

FlyDelta keeps the public daemon facade while host workflows live in `daemon/flydelta/`
(bootstrap, search, evaluation, augmentation, concept capture/synthesis). Typed algorithms
live in `common/agent/adaptation/flydelta/experiment/`; resource/dose adapters in
`tools/agent/adaptation/flydelta/`; actual model arms in the existing resident host.
Pure state codecs, scoped durable callbacks, reporting and lifecycle writers have
separate responsibilities. A callback refactor must preserve authority and commit order.
See [FlyDelta ownership](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-flydelta-architecture.md).

## Source home

- [Top-level build options](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/CMakeLists.txt)
- [Common and SQLite targets](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/CMakeLists.txt)
- [Agent core, protocol, tooling and sandbox targets](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/agent/CMakeLists.txt)
- [Memory target](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/memory/CMakeLists.txt)
- [Plan target](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/plan/CMakeLists.txt)
- [Runtime design direction](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-runtime.md)
