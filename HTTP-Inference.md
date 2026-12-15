# HTTP inference

An explicit `http` generation profile lets llama-agent keep its agent runtime on one
host and send text generation to a remote chat-completions server. Planning, tools,
memory, graph, resources, authorization and session state remain on the agent host.
The whole turn still uses one host-selected profile; this is not per-phase model routing.

```mermaid
flowchart LR
    C[Client] --> D[Agent daemon and selected profile]
    D --> L[Local tools, memory and resources]
    D -->|Model messages and schemas| H[Remote chat-completions server]
    H -->|Complete response| V[Local parsing and validation]
    V --> D
```

The remote endpoint receives prompts, projected tool schemas and any tool results included
in later messages. Choosing that endpoint is therefore also a data-disclosure decision.
Use a trusted server and HTTPS/private-network protection. Credentials stay in an
environment-backed host reference, outside serialized profile identity and model context.

## Configuration quick guide

Merge this catalog under the host configuration's top-level `models` field:

```json
{
  "models": {
    "schema_version": 1,
    "directory": "",
    "bases": {
      "remote": {
        "kind": "generation",
        "backend": "http",
        "endpoint": "https://model-host.example:8080",
        "model_id": "generation-model",
        "token_env": "LLAMA_SERVER_TOKEN",
        "connect_timeout_ms": 5000,
        "request_timeout_ms": 120000,
        "supports_json_schema": true,
        "supports_native_tool_calls": true,
        "load": "lazy"
      }
    },
    "profiles": {
      "remote-agent": {
        "base": "remote",
        "context_size": 32768,
        "tool_output_format": "native",
        "n_parallel": 1,
        "n_sequences": 1,
        "load": "lazy"
      }
    },
    "routing": {"default_profile": "remote-agent"},
    "limits": {"max_loaded_generation_models": 1, "model_eviction": "lru"}
  }
}
```

Configure the server to support the advertised schema/tool features and at least the
profile's explicit context capacity. Leave `model.profile` unset to use the default or
select `remote-agent` explicitly. Set the token environment variable before daemon start.
Keep FlyDelta disabled for a daemon whose selected generation model is HTTP.

The adapter posts to `/v1/chat/completions`, including a configured URL path prefix.
There is no automatic fallback to a local model, automatic uncertain-request retry or
streaming token response. Remote exact prompt tokenization is unavailable; agent budgeting
uses conservative estimates and retains server-reported context failures.

## Format compatibility and bounds

Set the output dialect explicitly. Native tool calls and JSON schema require their
corresponding base capability flags. Supported compact-DSL selection, planning and review
can use a logged plain-text fallback when GBNF is unavailable; local parsing/validation
still apply. This does not support arbitrary grammar-dependent operations.

Optional `map_tool_names: true` reversibly escapes names for servers with restricted
function-name syntax: `memory.search` and `memory_search` remain distinct. Returned names
must belong to the current declared tool set. Optional `generation` settings select
`max_tokens` or `max_completion_tokens`, server-supported reasoning effort and strict
schema behavior. These are transport settings, not independent token budgets or proof
of compatibility with a particular server/model. Setting `strict_json_schema: false`
relaxes server generation only; the original schema remains enforced locally.

Completed responses rejected by local schema validation may use the caller's existing
bounded regeneration allowance. Transport errors, invalid envelopes, provider rejection
and cancellation propagate directly. Output token exhaustion is truncation before an
action can execute. A synchronous in-flight HTTP call cannot currently be interrupted;
its request timeout bounds waiting.

Images/audio, remote embeddings, local overlays, FlyDelta capture/interventions,
teacher-forced scoring, residual patching and device diagnostics are unsupported. The
batch API uses scalar fallback; it does not establish physical server batching.

## Android integration

The Android embedded host now offers saved HTTPS generation profiles through its platform
transport and Keystore-backed credentials, separately from its Server web view. Its tools,
resource catalog and research checkpoints remain app-owned. This does not imply remote
embeddings or automatic installation of the desktop starter library. See [Android integration](Android-Integration).

## Source anchors

- [Setup, generation options and limitations](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-http-inference.md)
- [HTTP adapter and local validation](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/tools/agent/runtime/agent-http-inference.cpp)
- [Model profiles](Model-Profiles-and-Catalog), [Model roles and topology](Model-Roles-and-Topology), [Synthesis and review](Synthesis-and-Review)
