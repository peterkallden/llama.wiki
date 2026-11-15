# Operating and configuring llama-agent

This is the short operational path from a new installation to a bounded agent
daemon. It is deliberately a starting point; the configuration file remains
the reviewable source of truth.

## First deployment

1. Put generation and optional embedding models in operator-owned storage.
2. Create a configuration with the bootstrap helper.
3. Review model paths, stores, tool profile, listeners and limits before
   starting the daemon.
4. Start with an explicit configuration path and verify readiness/status.
5. Add network providers and broader tool authority only after the local path
   is understood.

From a source checkout, a conservative bootstrap command is:

~~~sh
./scripts/agent-config-bootstrap.sh \
  --model /srv/llama-agent/models/agent.gguf \
  --embedding-model /srv/llama-agent/models/embedding.gguf \
  --cozo-root /var/lib/llama-agent/data \
  --repository-root /srv/workspace \
  --threads 4 \
  --gpu-layers 0 \
  --output /etc/llama-agent/config.json
~~~

The packaged bootstrap helper provides the equivalent capability. Bootstrap
creates a starting configuration; it does not start the daemon, create
credentials, enable a network listener or make a sandbox safe by itself.

Start the daemon explicitly:

~~~sh
llama-agent-daemon --config /etc/llama-agent/config.json
~~~

Use the daemon status/readiness surface before accepting user traffic. It
shows whether the service is accepting commands, resolved providers, queue
pressure, worker count and active session information.

## The configuration decisions that matter

| Area | Choose deliberately | Practical starting point |
| --- | --- | --- |
| Model | Legacy single model path or named model catalog/profiles | One generation model and an optional embedding model |
| Stores | Memory, plan, data and resource backends/paths | Persistent operator-owned data directory; back it up before upgrades |
| Tool authority | Native capability profile, network/write policy and providers | Read-only/minimal profile first |
| Transport | Stdio/JSONL, Unix socket, private TCP, HTTP/SSE or inbound MCP | Local or loopback binding first |
| Runtime | Thinking mode, planning/research/continuation limits | Keep reflection and tool rounds bounded until measured |
| Capacity | Context, output, CPU threads, GPU layers, queue and inference admission | One active generation turn on a single consumer GPU |
| Evidence | Logs, tracing and retention policy | Bounded trace enabled only while diagnosing |

The host configuration is a snapshot. Changes to models, model load settings,
stores, tool profiles, worker sizing and listeners are restart-required.
Timeouts and a limited set of provider settings can apply to future
operations, but never alter an active turn halfway through. See
[Configuration Lifecycle and Reload](Configuration-Lifecycle-and-Reload).

## Minimal runtime limits

| Setting | Controls | Do not confuse it with |
| --- | --- | --- |
| context_size | Token capacity of a model context | A promise that all that space is free for user text |
| n_predict | Maximum generated response tokens | Context size or tool-round count |
| n_threads | CPU work used by the inference backend | Daemon dispatcher workers |
| n_gpu_layers | How much of a compatible GGUF is offloaded | A stable number across models/quantizations |
| worker_count | Daemon command-dispatch workers | Safe concurrent GPU inference |
| inference_max_active | Concurrent generation admission | Number of HTTP/JSONL clients |
| queue_capacity | Bounded waiting commands | Throughput or GPU memory |
| max_tool_rounds | Maximum tool-loop work in one turn | Provider access policy |
| turn/tool/MCP timeouts | Deadline at different boundaries | A rollback of external side effects |

Omit `runtime.context_size` or set it to zero for resident automatic fitting, then inspect
the fitted per-slot capacity in trace. An explicit size remains a deliberate request.
Optional memory, inventory and project graph projections share remaining capacity;
mandatory instructions and current attachments still pass final token admission.
See [Context budgets and compaction](Context-Budgets-and-Compaction).

A conservative starting limit block for an interactive single-GPU host is:

~~~json
{
  "runtime": {
    "context_size": 4096,
    "n_predict": 256,
    "n_threads": 4,
    "n_gpu_layers": 0,
    "thinking_mode": "reflective",
    "agent_trace": false
  },
  "limits": {
    "queue_capacity": 8,
    "worker_count": 2,
    "inference_max_active": 1,
    "turn_timeout_ms": 120000,
    "tool_timeout_ms": 5000,
    "mcp_connect_timeout_ms": 5000,
    "mcp_request_timeout_ms": 30000,
    "max_tool_rounds": 4,
    "max_continuations": 2
  }
}
~~~

Treat these as a baseline to measure, not a universal production profile. If a
tool is normally slow, increase its specific timeout rather than broadly
removing turn deadlines. Increasing dispatcher workers does not increase safe
GPU concurrency; keep inference_max_active at one until the backend, model and
VRAM headroom have been measured.

## Multi-model operation

Use a model catalog when more than one generation profile must be available in
one daemon. A profile selects a base, context and optional active adapter
overlays. The residency manager may keep profiles resident or load them lazily,
but a session owns its own context and KV state.

The current model profile is host-selected and pinned for the whole turn. A
model or client cannot submit a model path, adapter path or arbitrary profile
override. Planning, research and final answer do not yet automatically route
to different profiles; keep a baseline profile as the default and add an
explicit host policy only when the routing decision can be observed and tested.

For the catalog shape, residency/eviction rules and CLI-overlay restriction,
read [Model Profiles and Catalog](Model-Profiles-and-Catalog). For an adapted
profile and its collection policy, read [Training Model Adapters](Training-Model-Adapters).

## Remote generation profiles

For remote text generation, choose an explicit [HTTP model profile](HTTP-Inference),
match its context limit to the server and set the credential environment variable before
daemon start. Local stores, tool policies, embedding needs and app bundles still require
host configuration. Disable FlyDelta for that remote generation profile; no local fallback
is selected automatically.

## Bootstrap and upgrades

Bootstrap packages add starter procedures and blueprints. They are not a
backup of a running agent, do not grant authority, and do not overwrite an
operator's established tool/profile definitions during upgrade. Keep
configuration, model files, persistent stores and secrets outside the package
installation directory.

Before an upgrade, record the package version, active configuration, model
fingerprint/profile, backend selection and store backup. Treat a rollback as a
data-compatibility decision as well as a binary replacement.

## Workspace capabilities and upgrades

For shared reusable methods, configure [bootstrap libraries](Agent-Packages-and-Bootstrap)
at host, namespace or project level and restart. Method scope does not authorize data access.
Starter v49 carries the current development methods; the built-in fallback no longer
supplies them. Import the JSON package and required procedures/embeddings, rather than
assuming a binary upgrade installs new current methods. See [Development methods](Development-Methods).
For code assistance, enable the repository/clangd path in [Source code analysis](Source-Code-Analysis).
For cross-turn project relationships use [Project context graph](Project-Context-Graph).
The [Investigation workspace](Investigation-Workspace) requires its own Cozo-backed data
and source configuration. Embedded editor/apps are advertised only when their bundles exist.

`all-configured` follows enabled native catalog definitions; choose a restricted/custom
profile when tool membership must remain explicit across upgrades. The generated
`--enable-flydelta` preset also grants broader canary-policy permissions than the manual
example; see [FlyDelta configuration](FlyDelta-Configuration) before choosing that preset.

## Source anchors

- [Daemon configuration and bootstrap](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-daemon-usage.md)
- [Example host configuration](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/examples/agent-config.example.json)
- [Model residency design](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-model-residency.md)
