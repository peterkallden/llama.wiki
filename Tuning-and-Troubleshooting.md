# Tuning and troubleshooting

Tune one constraint at a time and keep an observed baseline. The useful
questions are: did the model fit with headroom, did turns wait in the queue,
did a budget force compaction/continuation, or did a provider/tool hit its own
deadline?

## Conservative consumer-GPU starting profiles

These are starting profiles for a single interactive user, not a compatibility
promise. Actual fit depends on architecture, GGUF quantization, context length,
KV cache, GPU layers, multimodal components, driver/runtime and other resident
allocations.

| Available VRAM | Recommended first generation model | Start settings | Avoid initially |
| --- | --- | --- | --- |
| Around 8 GiB | Small 3B–4B instruct model in a modest GGUF quantization | 3K–4K context, one generation profile, inference_max_active 1, worker_count 1–2 | Multiple resident generation models, long context, multimodal load and aggressive concurrent turns |
| Around 16 GiB | 7B–8B instruct model in a modest GGUF quantization | 4K–8K context after measurement, one active inference turn, optional lazy second profile | Assuming a 12B–14B model or two large resident profiles leaves safe KV/context headroom |

A 7B quantized model may start on some 8 GiB cards, but commonly leaves too
little room for useful context and runtime overhead. Treat it as an experiment,
not the default recommendation. Likewise, a larger quantized model can fit on
some 16 GiB cards but may leave little operational headroom. Measure actual
VRAM after loading and during the longest intended turn.

Increase GPU layers gradually until model load plus intended context leaves
headroom. The right layer count is model-specific; do not copy a count from
another architecture. If load fails, decoding becomes unstable, or long turns
run out of memory, reduce GPU layers or context before increasing concurrency.

## Capacity settings

| Symptom | First setting to inspect | Direction |
| --- | --- | --- |
| Model will not load / VRAM exhaustion | n_gpu_layers, context_size, resident profile count | Lower one before adding workers |
| Replies truncate too early | n_predict, context budget sections | Raise modestly if output/context headroom exists |
| Important context disappears | context_size and section budgets | Find the largest rendered section before raising context |
| Requests wait but GPU is already busy | inference_max_active | Keep at 1 on one consumer GPU |
| Requests wait while GPU is idle | worker_count, queue state, provider/tool waits | Diagnose the blocked boundary before raising inference concurrency |
| Same session behaves out of order | Session usage | One session lane intentionally serializes turns |
| Long external tool fails | tool/MCP request timeout | Raise that provider/tool boundary, not every limit |
| Whole turn fails predictably | turn timeout and max tool rounds | Set a bounded policy for the user interaction |

Worker count is a dispatcher setting. It can allow another session or
non-inference work to progress, but it does not multiply safe GPU throughput.
Inference admission is the model-capacity setting. On a single 8–16 GiB card,
start with inference_max_active 1 and queue_capacity around 8, then measure
latency and queue pressure before changing either.

## Context and budgets

Context is shared by system/policy text, selected tools, plan, memory,
resources, tool observations and generated output. It is not a user-message
allowance. Large tool schemas, repeated observations or retrieved resources can
consume context before a long user prompt does.

Keep the model context modest and bound rendered sections. When quality
degrades, identify whether pressure comes from resources, tool results, memory
overlays or plans. Compaction and continuation are deliberate bounded outcomes;
do not hide a limit failure by allowing unbounded tool output.

With automatic fitting, inspect effective per-slot capacity rather than assuming the
requested or training context was allocated. Optional prompt targets can share unused
capacity; required tool contracts and current attachments still have to fit in full.
`context-section` trace counts separate instructions, selected contracts, inventory,
memory and repair; standalone counts exclude template/boundary effects. Final rendered
token admission decides. A second tool-choice generation can reduce peak argument prompt
size without implying lower total inference cost.

Repeated workflow handoffs consume `max_continuations`, whose default two can be exhausted
before a long acquisition/analysis chain completes. Keep a pending plan resumable and
increase the configured bound only for an intended chain. Review repair also needs
remaining `max_reflection_rounds` and `max_tool_batches`; an unreviewable rewrite is not a
successful final answer. Clangd has a per-request timeout and a separate outer tool budget.
See [Host verification](Host-Verification-and-Repair) and [Source code analysis](Source-Code-Analysis).

## Timeouts and retries

Use separate limits for the whole turn, inference steps, native tools, MCP
connect/request/shutdown stages and OpenAPI HTTP calls. Timeout cancels host
result handling; it cannot guarantee rollback of an external side effect. Keep
writes confirmation-gated and make retries explicit for operations that may
have reached a remote service.

## Trace-driven troubleshooting

Enable runtime tracing temporarily with runtime.agent_trace or the equivalent
agent-trace command-line option. A terminal result can carry bounded trace
entries and a turn summary. Correlate request, session, turn and operation IDs
with daemon logs and status; look for the first failing stage rather than the
final user-visible error.

1. Check readiness/status: model, stores, providers, queue capacity and worker
   state.
2. Verify the resolved tool profile and exposed provider names.
3. Reproduce a simple model-free or harmless read-only request.
4. Enable trace for one bounded reproduction.
5. Inspect failure class: validation, policy, not_found, timeout, network,
   execution, limit or model-format.
6. Remove or redact trace data after diagnosis; traces are not a long-term
   prompt/resource archive.

Do not put credentials, full prompts, raw provider responses or unrestricted
resource data into a trace. Trace detail must remain bounded and host-scoped.

## Source anchors

- [Inference and Scheduling](Inference-and-Scheduling)
- [Context Budgets and Compaction](Context-Budgets-and-Compaction)
- [Failure Model and Recovery](Failure-Model-and-Recovery)
- [Logging and Tracing](Logging-and-Tracing)
- [Daemon configuration and startup](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-daemon-usage.md)
