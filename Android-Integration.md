# Android integration

Android is a functional **development integration** with an embedded daemon
profile, not a versioned APK/AAB release surface. It is intended for an
application that wants to host one agent runtime directly on an Android device
while preserving the common agent turn, event, planning and tool contracts.

## What an Android host provides

```mermaid
flowchart LR
    UI[Activity / application UI] --> S[AgentRuntimeService]
    S --> J[JNI facade]
    J --> R[Common session host]
    R --> M[Selected local GGUF or HTTPS inference profile]
    R --> P[SQLite memory, plans, resource catalog and research indexes]
    R --> B[App-private filesystem resource blobs]
    R --> E[Ordered event queue]
    E --> UI
    S --> C[Cancellation and model lifecycle]
    S --> H[HTTPS MCP client and bounded resource acquisition]
```

`AgentRuntimeService` is the application-owned lifecycle boundary. It owns one
native runtime handle and its worker queue; the UI binds to that service rather
than creating native runtimes itself. The host can configure and prepare a
GGUF model or HTTPS inference profile, submit a non-blocking turn, poll structured events and the terminal
result, cancel an active turn, then pause or recreate the model while retaining
the app-private storage and session identity.

The JNI boundary carries the same request, event and result shapes used by the
portable runtime. It is deliberately a local call boundary rather than JSONL
over a socket or a child daemon process. In this sense, the Service is the
Android daemon: it keeps the local runtime alive and serializes work for the
app. It lets the Android UI use the common planner, executor, reflection and
cancellation semantics without growing a separate mobile agent implementation.

## Embedded daemon versus standalone daemon

The two forms share the runtime/session-host core, but serve different hosts:

| Concern | Android embedded daemon profile | Standalone daemon |
| --- | --- | --- |
| Lifecycle owner | App `Service` and Android lifecycle | Foreground host process and its supervisor |
| Entry point | Kotlin/Java calls through JNI | JSONL stdio, TCP/Unix and HTTP/SSE adapters |
| Work execution | One native worker and one active turn per runtime | Bounded dispatcher/worker pool and keyed session routing |
| State | App-private SQLite memory/plans, resource catalog and research indexes plus filesystem blobs | Host-configured stores and resource services |
| Main purpose | App-owned agent with local or remote generation | Desktop/server integration, administration and remote clients |

So Android does not omit daemon *semantics*; it embeds the suitable subset in
the application. It omits the standalone daemon's process boundary, transport
listeners and administrative protocol because Android already supplies its own
application lifecycle and IPC choices.

## Included profile

| Area | Android development profile |
| --- | --- |
| Model | One selected local CLI/GGUF model or explicit HTTPS generation profile per runtime |
| Compute | `arm64-v8a` CPU with NEON; Vulkan is packaged as an optional backend and CPU remains the fallback |
| State | SQLite memory/plans, durable conversation resources and research draft/revision indexes |
| Resources | App-private SQLite descriptor catalog plus filesystem blobs; issued handles can survive restart |
| Events | Ordered native queue, polled through JNI |
| Cancellation | Shared runtime cancellation state, owned by the Android host |
| MCP | Remote HTTP MCP through Android HTTPS/TLS transport; response size and timeouts remain bounded |
| Credentials | Optional reference-based Android Keystore-backed credential store |

The app deliberately determines what it can provide. The Android platform TLS
transport requires HTTPS, and a credential reference is resolved by the
host instead of exposing the secret in a model-visible configuration or tool
argument.

## Connections and persistent work

The settings dialog selects an HTTPS inference endpoint/model ID, context/output limits,
schema/tool capabilities and optional key kept in Keystore-backed storage. Mapping tool
names, token-limit parameter and reasoning effort remain independent profile choices;
remote generation does not move tool authority or local session state to the server.
See [HTTP inference](HTTP-Inference).

The separate **Server** button opens the agent web application at a configured HTTPS
address. That web host owns its own projects, sessions, tools and resources; it is not the
embedded runtime becoming a standalone listener. Authenticate in the web application's
connection settings when required. Local session settings select a session and optional
project; saved HTTP profiles can be selected independently.

Imported attachments are copied into app-private storage. **Save reply** creates a new
text attachment; **Edit** saves another copy for a later turn, leaving the source unchanged.
Text/format support depends on media type and available processors, not just file upload.
Session conversation records and resource handles now use persistent catalog/blob storage.
Research reuses the shared host checkpoint/revision seam with SQLite indexes and immutable
payload resources. This is separate from the remote server web view's storage.

Remote MCP resource links are fully acquired into the local session before being exposed
as local inputs. An authorized paged reader must preserve resource identity, size and
SHA-256; otherwise a complete verifiable MCP resource response is required. A result is
bounded to 16 links, 10 MiB and 64 page calls. Partial acquisition fails rather than becoming
a complete resource. Acquisition is not yet resumable and has a separate budget from later
research chunk analysis. Remote resource/data/statistics family names use a `remote_`
prefix on Android to distinguish them from local tools; provider handles are not local IDs.

## Starter library remains a separate integration gap

Android bootstraps the `research` tool catalog, but does not yet load/install the packaged
starter JSON assets. Catalog initialization and asset inclusion do not make procedures,
blueprints or workflows selectable. Completing that path requires the normal package
installer, retrieval/embedding or explicit lexical policy, candidate registration and
capability checks, with restart/upgrade and real device verification. Do not describe the
desktop starter library as already operational in the embedded Android host.

## Deliberate limits

The Android artifact does **not** package or advertise the standalone daemon's:

- process/transport/admin surface (JSONL stdin/stdout, TCP, Unix socket,
  HTTP/SSE, status/drain/shutdown and session/resource administration);
- server-context hosting or a general multi-model residency pool;
- Cozo storage, the richer persistent resource metadata catalog or full
  structured-data parity;
- external resource processors; or
- local, Docker/Podman, Kubernetes or LXC sandbox backends.

This is a capability boundary, not an accidental omission. Mobile applications
need to decide their own permissions, UI lifecycle, file locations and network
policy. A feature should only be surfaced when the Android host can enforce
the corresponding authority and lifetime.

SQLite is a suitable constrained profile for local memory and plans; it is not
currently a transparent replacement for the richer Cozo server/desktop
profile. See [Storage Backends and Capabilities](Storage-Backends-and-Capabilities)
for the backend comparison and [Sandbox and Execution](Sandbox-and-Execution)
for the intentionally absent execution backends.

## Building and verifying

The example lives in
[`examples/llama.android/`](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/examples/llama.android).
It requires Android Studio, the SDK, NDK and an emulator or device; the current
library declares a minimum SDK of 33. The Android verification workflow builds
the app and native arm64 target and runs an emulator smoke for the native
SQLite memory/plan profile.

Successful CI runs may publish the development artifacts
`llama-agent-dev-android` and `llama-agent-dev-android-native`. They are
test/development artifacts, not signed or versioned release packages. See
[CI and Packaging](CI-and-Packaging) for the workflow boundary and
[Development Environment](Development-Environment) for local prerequisites.

## Source homes

- [Android connections, persistence and bootstrap gap](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/examples/llama.android/AGENT-ANDROID.md)
- [Android SQLite resource catalog](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/examples/llama.android/lib/src/main/cpp/agent_android_resource_catalog.cpp)
- [Shared research host persistence](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/tools/agent/runtime/agent-research-workspace-host.cpp)
- [MCP resource materializer](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/tools/agent/mcp/agent-mcp-resource-materializer.cpp)

- `examples/llama.android/lib/src/main/java/com/arm/aichat/agent/AgentRuntimeService.kt` —
  Service-owned runtime lifecycle.
- `examples/llama.android/lib/src/main/java/com/arm/aichat/agent/AgentRuntime.kt` —
  small Kotlin/JNI facade for turns, events, cancellation, MCP and capabilities.
- `examples/llama.android/lib/src/main/cpp/agent_android_runtime.cpp` —
  native session host, SQLite stores, event queue and single turn worker.
- [Agent runtime design](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-runtime.md) —
  shared contract and Android profile rationale.
