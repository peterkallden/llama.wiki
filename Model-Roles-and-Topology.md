# Model Roles and Topology

`llama-agent` currently uses one primary generative model for a resident agent
runtime, plus an optional embedding model for semantic retrieval. This is a
deliberate simple topology: planning, reflection, research synthesis and final
answer generation share one authoritative generation/inference session rather
than being routed to separate specialist models.

```mermaid
flowchart LR
    C["Client or host"] --> H["llama-agent host"]
    H --> R["Runtime: planning, reflection, research and tool flow"]
    R --> G["Primary generative model"]
    H --> E["Optional embedding model"]
    E --> S["Semantic memory and resource retrieval"]
    M["Optional multimodal encoder/projector"] --> G
    R --> X["External agent via MCP: bounded delegated task"]
    X --> AH["Other agent host with its own policy and model configuration"]
```

The diagram distinguishes components by responsibility, not necessarily by
machine. In the current implementation the primary and embedding models are
local model paths owned by one daemon host. An MCP-connected agent may run on a
different host, but it is an independent agent runtime rather than another
internal phase of the caller's runtime.

## Current model roles

| Role | Current configuration and implementation | Used for | Not used for |
| --- | --- | --- | --- |
| **Primary generative model** | `model.path`; a primary resident inference session/context selected by host configuration. | Chat, planning, reflection, research synthesis, structured regeneration and final responses. | Per-phase model selection or distributed generation routing. |
| **Embedding model** | Optional `model.embedding_model`; when absent, the primary model is reused for embeddings. | Semantic memory and resource retrieval/indexing. | Producing plans, tool calls or user-facing answers. |
| **Multimodal encoder/projector** | Optional model-side media component used by the server-context path. | Converting supported image/audio input into a form the primary model can consume. | A separate planner, second agent or general model router. |
| **External agent** | Explicit inbound/outbound MCP configuration and bounded agent-to-agent tools. | Delegated `delegate_task`, `summarize` or `review_plan` work under the remote agent's own host policy. | Sharing a caller's credentials, stores, session lane, KV cache or unrestricted authority. |

The distinction between the first two roles is functional. Generation produces
language and structured choices; embeddings provide vectors for retrieval. The
embedding provider is therefore a deliberately narrow seam, not the beginning
of a general model-role registry.

## Why planning and research use the primary model

The runtime assembly receives one `common_agent_inference` instance and uses
it to build the planner, action executor, reflection engine and, when enabled,
the memory candidate extractor. Research composes plans, resources and tools
under that same turn contract, then asks the same primary inference path for
its bounded synthesis.

This gives the current runtime one model-facing context policy, one inference
admission gate, one cancellation/deadline model, one event/trace flow and one
authoritative plan/tool vocabulary. It also avoids having to transfer partial
reasoning, tool authority or conversational state between model hosts.

The loaded-model, inference-context, session and turn lifetimes that make this
possible are described separately in [Runtime State and Model Lifetimes](Runtime-State-and-Model-Lifetimes).

The trade-off is intentional: the host cannot currently choose a smaller
planner model, a separate research model or a different final-answer model.
Such a choice is not hidden configuration; it would require an explicit new
architecture.

## Profiles and catalog: identity contract, not serving routing

The host can now parse a catalog of named generation and embedding bases and
resolve named generation profiles. A profile specifies the base, context and
ordered adapter overlays; the matching cache contract makes those values part
of the loaded-instance identity and protects active turns from eviction.

This establishes the rules that a future multi-model topology must obey. It
does **not** yet cause the serving loader to load a selected profile, apply an
adapter or route planning/research phases to different models. Current serving
behaviour remains one configured primary generation model plus an optional
embedding model. See [Model profiles and catalog](Model-Profiles-and-Catalog).

## What agent-to-agent MCP is — and is not

An MCP-connected `llama-agent` can be a useful specialist on another host. A
caller sends a bounded delegated task; the remote daemon authenticates the
caller, binds its own scope/profile, executes its own turn and returns a
bounded result. The result is treated as tool data by the calling agent.

That is task delegation, not distributed internal inference. The calling
runtime does not send its loaded model, active session lane, store credentials
or unrestricted caller authority to the other host. Likewise, the remote host
does not become a selectable “research phase model” in the local runtime.

This separation keeps the security and ownership model clear, but it means a
multi-agent deployment must explicitly decide task schemas, evidence hand-off,
timeouts, retries, cost/latency budgets and failure behavior. See [MCP](MCP),
[MCP Security](MCP-Security) and [Sessions and Turns](Sessions-and-Turns).

## What is not implemented today

The following future serving behaviour should not be implied by the catalog
and profile contracts:

- a mapping from runtime phase (`planning`, `research`, `reflection`, final
  response) to distinct model IDs;
- applying a resolved profile or adapter overlay in the live loader;
- remote inference endpoints or model hosts as direct phase backends;
- a router that selects a model by task, capability, cost, latency or privacy;
- shared distributed session state, KV cache or inference scheduling across
  hosts;
- automatic propagation of caller tokens, credentials or broader authority to
  a delegated agent;
- a claim that multiple agent hosts form one transactional plan/memory system.

The remote-MCP/scheduler design explicitly treats distributed scheduling across
processes or machines as out of scope for the current slice. The standard
daemon also begins with a bounded single active inference capacity, even when
it can dispatch multiple sessions or external operations.

## Requirements for a future multi-model design

A future model router should be host-owned and policy-resolved in the same way
as tools. It would need, at minimum:

| Concern | Required design decision |
| --- | --- |
| Role contract | Which phases may be routed, what input/output schema each role uses, and which model result is authoritative. |
| Authority | Which model/host may receive which resources, prompts, credentials and tool summaries. |
| State transfer | How session, turn, plan, provenance and continuation identities remain coherent across hosts. |
| Scheduling | Per-model capacity, batching/fairness, deadlines, cancellation, retries and cost/latency budgets. |
| Evidence | How delegated/retrieved results are labeled, validated and incorporated without becoming automatic authority. |
| Failure | Whether a role can fall back to the primary model, fail the turn, or return a bounded partial result. |

Until those decisions exist, MCP delegation is the correct explicit extension
point for asking another agent to perform bounded specialist work. It should
not be described as transparent multi-model inference.

## Related pages

- [Architecture](Architecture)
- [Inference and Scheduling](Inference-and-Scheduling)
- [MCP](MCP)
- [Multimodal](Multimodal)
- [Configuration and Capabilities](Configuration-and-Capabilities)
- [Security Model](Security-Model)

## Source home

- [Primary inference assembly: planner, executor and reflector share one inference instance](https://github.com/peterkallden/llama/blob/master/tools/agent/runtime/agent-runtime-assembly.cpp)
- [Resident model/session ownership](https://github.com/peterkallden/llama/blob/master/tools/agent/runtime/agent-runtime-session.cpp)
- [Daemon embedding-model provider](https://github.com/peterkallden/llama/blob/master/tools/agent/daemon/agent-daemon-runtime.cpp)
- [Daemon model and embedding configuration](https://github.com/peterkallden/llama/blob/master/docs/agent/agent-daemon-usage.md#container-persistence-and-model-mounts)
- [Remote MCP and global inference scheduler plan](https://github.com/peterkallden/llama/blob/master/docs/agent/agent-remote-mcp-scheduler-plan.md)
