# Tool Catalog and Navigation

The tooling path has several distinct concepts:

```mermaid
flowchart LR
    A[Registry] --> B[Resolved tool view]
    B --> C[Catalog]
    C --> D[Family index]
    C --> E[Compact model projection]
```

Families stage exposure and reduce context. Workflows guide semantic
composition. Neither grants authority or creates a scheduler. The host filters
the already authorized view before generating family indexes or model-facing
schemas. Tool providers and adapters own mechanics; the common runtime owns
tool semantics and validation.

## Family routing

Families are generated from the effective tool names rather than declared as a
second permission system. The first dotted segment is normally the family:
`resource.read` belongs to `resource`, `data.join` to `data`. A small
compatibility rule handles older underscore names and `math.calculate` maps to
`math`. Known families have curated descriptions; an unfamiliar prefix receives
a deterministic fallback description.

When enabled, the first inference call receives a bounded list of family ids
and descriptions, but no individual tool names or schemas. It must answer
`NO_TOOLS` or `TOOLS: id[, id...]`. Only after host validation of that answer
does the runtime filter the already-authorized view and provide the selected
tools' compact contracts. A tool-required family selection therefore cannot
silently fall back to an ungrounded answer.

Adding `observability.trace` creates the `observability` family by convention.
For a deployment-specific or provider family, configure its bounded
single-line description in the main configuration under `tools.families`; a
family can contain tools from several providers, so descriptions do not belong
in a provider fragment. The bootstrap helper accepts repeated
`--family-description ID=TEXT` options. Built-in fallback wording remains in
`family_description_for_id()` in `common/agent/tool-family-index.cpp`.

Family text changes only the compact preflight menu: it does not create tools,
grant capability or replace an operation contract. It is limited to 240
characters and changing it is restart-required so an active instance keeps one
model-facing tooling snapshot. Review the first-level routing menu, prompt
budget and which tools will be exposed together after selection. The tools
still must be separately registered and placed in a permitted profile. See
[Configuration and Capabilities](Configuration-and-Capabilities).

## External MCP names are not native family names

External MCP tools are discovered from enabled providers rather than loaded
from the native catalog. The host exposes each remote tool as
`<prefix>_<remote_tool_name>`, using the configured provider `id` when no
explicit `prefix` is supplied. The family index then derives the family from
that exposed name. Thus a provider `web` with remote tool `search` becomes
`web_search` and is routed as family `web`.

This is a host naming rule, not an MCP protocol requirement. A remote server
may call its tool `search`, `web.search` or something else, but the model sees
the host's exposed name. Since the prefix is placed before the remote name,
remote family naming is not preserved automatically: `analytics` plus
`data.query` becomes `analytics_data.query`, whose first dotted segment is
`analytics_data`. For predictable routing, use a simple prefix representing the
desired family. If one provider needs several families, separate provider
configurations or an explicit future family field are needed.

The provider-level `allowed_tools` list matches remote names before exposure;
the request-level `allowed_exposed_tool_names` list matches names after
exposure. Both are filters, not permissions by themselves. The discovered MCP
definition must also pass host network/write/confirmation policy and provider
configuration before it enters the effective tool view.

## Source home

- [Tool catalog and model projection](https://github.com/peterkallden/llama/tree/master/common/agent/tooling/catalog)
- [Family index and routing contract](https://github.com/peterkallden/llama/blob/master/common/agent/tool-family-index.cpp)
- [Runtime family-selection preflight](https://github.com/peterkallden/llama/blob/master/tools/agent/runtime/agent-runtime-execution.cpp)
- [Tool navigation state](https://github.com/peterkallden/llama/tree/master/common/agent/tooling/routing)
- [MCP exposed-name construction and filtering](https://github.com/peterkallden/llama/blob/master/tools/agent/tooling/agent-tool-provider.cpp)
- [MCP provider prefix configuration](https://github.com/peterkallden/llama/blob/master/tools/agent/host/agent-host-config.cpp)
- [Registry and compact schema](https://github.com/peterkallden/llama/tree/master/common/agent/tooling)
