# Android integration

Android is a functional **development integration** with an embedded daemon
profile, not a versioned APK/AAB release surface. It is intended for an
application that wants to host one local agent directly on an Android device
while preserving the common agent turn, event, planning and tool contracts.

## What an Android host provides

```mermaid
flowchart LR
    UI[Activity / application UI] --> S[AgentRuntimeService]
    S --> J[JNI facade]
    J --> R[Common session host]
    R --> M[One local GGUF model]
    R --> P[SQLite memory and plans]
    R --> E[Ordered event queue]
    E --> UI
    S --> C[Cancellation and model lifecycle]
    S --> H[HTTPS MCP client]
```

`AgentRuntimeService` is the application-owned lifecycle boundary. It owns one
native runtime handle and its worker queue; the UI binds to that service rather
than creating native runtimes itself. The host can configure and prepare a
GGUF model, submit a non-blocking turn, poll structured events and the terminal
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
| State | App-private SQLite memory and plans | Host-configured stores and resource services |
| Main purpose | Local, on-device application agent | Desktop/server integration, administration and remote clients |

So Android does not omit daemon *semantics*; it embeds the suitable subset in
the application. It omits the standalone daemon's process boundary, transport
listeners and administrative protocol because Android already supplies its own
application lifecycle and IPC choices.

## Included profile

| Area | Android development profile |
| --- | --- |
| Model | One CLI-backed local GGUF generation model per service/runtime |
| Compute | `arm64-v8a` CPU with NEON; Vulkan is packaged as an optional backend and CPU remains the fallback |
| State | Native SQLite memory and plan stores in app-private storage |
| Resources | App-owned import/copy and resource references passed into a turn |
| Events | Ordered native queue, polled through JNI |
| Cancellation | Shared runtime cancellation state, owned by the Android host |
| MCP | Remote HTTP MCP through Android HTTPS/TLS transport; response size and timeouts remain bounded |
| Credentials | Optional reference-based Android Keystore-backed credential store |

The app deliberately determines what it can provide. For example, the Android
MCP transport requires HTTPS, and a credential reference is resolved by the
host instead of exposing the secret in a model-visible configuration or tool
argument.

## Deliberate limits

The Android artifact does **not** package or advertise the standalone daemon's:

- process/transport/admin surface (JSONL stdin/stdout, TCP, Unix socket,
  HTTP/SSE, status/drain/shutdown and session/resource administration);
- server-context hosting or the resident multi-model/profile loader;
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
[`examples/llama.android/`](https://github.com/peterkallden/llama/tree/master/examples/llama.android).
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

- `examples/llama.android/lib/src/main/java/com/arm/aichat/agent/AgentRuntimeService.kt` —
  Service-owned runtime lifecycle.
- `examples/llama.android/lib/src/main/java/com/arm/aichat/agent/AgentRuntime.kt` —
  small Kotlin/JNI facade for turns, events, cancellation, MCP and capabilities.
- `examples/llama.android/lib/src/main/cpp/agent_android_runtime.cpp` —
  native session host, SQLite stores, event queue and single turn worker.
- [Agent runtime design](https://github.com/peterkallden/llama/blob/master/docs/agent/agent-runtime.md) —
  shared contract and Android profile rationale.
