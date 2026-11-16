# Tool Catalog and Navigation

For which tools exist and what they do, see [Tool reference](Tool-Reference).
This page explains how an authorized catalog becomes the model's navigation view.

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

External MCP tools are discovered from enabled providers rather than native catalog
membership. Dotted names now remain canonical: provider `analytics` exposing `data.query`
still presents `data.query` in family `data`. Unqualified names retain prefix/ID exposure,
so provider `web` plus `search` becomes `web_search` in family `web`. Collisions fail;
the prefix cannot disambiguate already dotted canonical names.

OpenAPI providers can additionally declare `additional_families` to place authorized
operations in another routing group. Navigation metadata does not widen the tool view.
See [MCP](MCP) and [OpenAPI providers](OpenAPI-Providers) for provider-specific rules.

The provider-level `allowed_tools` list matches remote names before exposure;
the request-level `allowed_exposed_tool_names` list matches names after
exposure. Both are filters, not permissions by themselves. The discovered MCP
definition must also pass host network/write/confirmation policy and provider
configuration before it enters the effective tool view.

## Source home

- [Tool catalog and model projection](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/common/agent/tooling/catalog)
- [Family index and routing contract](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/agent/tool-family-index.cpp)
- [Runtime family-selection preflight](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/tools/agent/runtime/agent-runtime-execution.cpp)
- [Tool navigation state](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/common/agent/tooling/routing)
- [MCP exposed-name construction and filtering](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/tools/agent/tooling/agent-tool-provider.cpp)
- [MCP provider prefix configuration](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/tools/agent/host/agent-host-config.cpp)
- [Registry and compact schema](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/common/agent/tooling)
