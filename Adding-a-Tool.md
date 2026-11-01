# Adding a Tool

This guide describes how to add a semantic tool without coupling the model or
common runtime to host-specific mechanics.

## The three contracts

A native tool has three deliberately different representations. The catalog's
full definition is host-authoritative: `common_tool_definition` holds the
stable name, version, description, full input/result schemas, `executor_id`,
risk class, capability names, confirmation requirement, timeout and result
limit. It is declarative metadata only; a catalog entry cannot execute code.

The host adapter registers a matching name/version/executor-id binding with an
executable handler. Finally, the resolved tool view creates a smaller
model-facing projection. The model gets that compact view, never the host's
credentials, filesystem root, stores, sandbox object or raw implementation
controls.

| Representation | Owner | Purpose |
| --- | --- | --- |
| Full definition | Catalog and host | Authoritative schemas, limits, risk and executor identity. |
| Registered binding | Adapter and registry | Connects the definition to executable code and host-owned dependencies. |
| Model projection | Resolved tool view | Compact description and reduced schemas used for tool selection. |

```mermaid
flowchart LR
    A[Catalog definition\nname, schemas, executor id, limits] --> B[Resolved profile]
    B --> C[Host bindings\nstores, root, sandbox, providers]
    C --> D[Adapter registry\nmatching name/version/executor]
    D --> E[Effective tool view\npolicy filtered]
    E --> F[Compact model contract]
    E --> G[Full-schema execution]
```

## Before you start

If the behavior is platform-independent, start with a common semantic contract.
If it touches the OS, credentials, filesystem, network or sandbox, keep that
implementation in a host adapter.

If the behavior already exists as an approved HTTP API, do not add a parallel
native catalog definition merely to call it. Configure an OpenAPI provider so
the host can derive filtered operation tools into the same resolved view as
native and MCP tools. The API contract, base URL, credential placement and
network policy remain host-owned; the operation becomes model-visible only
after policy filtering. See [OpenAPI Providers](OpenAPI-Providers).

## The tool path

```mermaid
flowchart TD
    A[Semantic contract] --> B[Host adapter or implementation]
    B --> C[Capability and policy]
    C --> D[Registry or provider]
    D --> E[Catalog and model projection]
    E --> F[Validated execution]
    F --> G[Typed result, observation or artifact]
```

## 1. Define the full host contract

Decide what the tool means, not how the host performs it. Define:

- stable tool name and family;
- concise description for model selection;
- bounded input schema and required fields;
- typed success result;
- typed failure classes and safe summary;
- scope, resource and capability requirements;
- size, timeout, cancellation and side-effect limits.

The contract should be useful to CLI, daemon, Android, web and MCP hosts. Do
not expose raw paths, credentials, process handles or host implementation
details as the model-facing API.

The JSON schema is the real argument contract. Set `additionalProperties` to
false where appropriate, bound strings, arrays and numbers, and put stable
semantic types on fields that can safely cross tool steps: for example
`x-agent-type: dataset_ref`, `resource_ref` or `table_ref`.

`data.aggregate` is a representative built-in contract. Its host schema has a
required typed `dataset` and `measures`, but also has host controls such as
`max_scan_rows`, `max_result_rows`, `materialize` and `result_dataset`.
Its `executor_id` is `builtin.data.aggregate`, which the data adapter binds to
the selected data store. The complete schema remains authoritative even when
the model sees less of it.

```json
{
  "required": ["dataset", "measures"],
  "properties": {
    "dataset": {
      "type": "string",
      "x-agent-type": "dataset_ref",
      "x-agent-inferable": true
    },
    "measures": {"type": "array", "minItems": 1},
    "group_by": {"type": "array"},
    "max_scan_rows": {"type": "integer"},
    "max_result_rows": {"type": "integer"},
    "materialize": {"type": "boolean"},
    "result_dataset": {"type": "string", "x-agent-type": "dataset_ref"}
  }
}
```

### Family: the model's first navigation level

A tool is also placed in a *family*, but this is currently a naming convention
rather than a separate catalog field. The family-routing index derives it from
the first dotted name segment: `data.aggregate` belongs to `data`,
`repository.read` to `repository`. The index also has compatibility handling
for older underscore names and a small set of special descriptions such as
`math.calculate`.

When family routing is enabled for an initial turn, the model first receives
only the already-authorized family menu, not every individual tool contract.
It replies `NO_TOOLS` or `TOOLS: family_id[, family_id...]`; the host then
filters the effective view to those families and presents only their compact
tool contracts. Family routing is skipped for an existing plan, and it never
widens the resolved tool view.

```mermaid
flowchart LR
    A[Profile and policy filtered tools] --> B[Generate families from tool names]
    B --> C[Model selects no tools or family ids]
    C --> D[Host filters already-authorized tools]
    D --> E[Model receives selected tool contracts]
```

To introduce a new family, choose a stable dotted prefix such as
`observability.trace`. Add a concise family description to
`family_description_for_id()` in `common/agent/tool-family-index.cpp` so its
first-level menu is understandable; otherwise the host uses the deterministic
fallback, “Operations provided by the observability tool family”. Then assess the
consequence: all eligible tools with that prefix will appear together after
that family is selected, and the new family itself consumes part of the bounded
routing prompt. A family is navigation only. A native tool still needs a
registered adapter and membership in an allowed profile; an external MCP tool
instead needs an enabled MCP provider and must pass that provider's and host's
MCP policy filters.

### External MCP tools and families

An external MCP server does not need to name its tools according to the
family convention. MCP supplies the remote name and description. The host
preserves dotted canonical names. Unqualified names use `<prefix>_<remote_tool_name>`,
with the provider's stable `id` as the default prefix. For example:

| Provider configuration | Remote name | Model-visible name | Derived family |
| --- | --- | --- | --- |
| `id: web`, no prefix | `search` | `web_search` | `web` |
| `id: web`, `prefix: research` | `fetch` | `research_fetch` | `research` |
| `id: analytics`, no prefix | `data.query` | `data.query` | `data` |

The MCP protocol itself does not require the remote name to contain a family
prefix. In this host, however, the exposed name is what the family index sees.
Use canonical dotted names to preserve several semantic families. Prefixes still help
unqualified remote names; a prefix ending in `.` or `_` is used directly. Duplicate
exposed names fail instead of silently replacing a tool. OpenAPI's separate
`additional_families` metadata can add routing memberships to already authorized operations.

The provider's `allowed_tools` filter uses the original remote names. A
request-level `allowed_exposed_tool_names` filter, when present, uses the final
exposed names. Neither filter grants authority: network, memory/plan writes,
confirmation, credentials and host policy are still checked by the MCP tool
view. External MCP tools are discovered independently of native catalog profile
membership, although the active profile's network/write policy still affects
whether the discovered tool is allowed into the effective view.

See [Tool Catalog and Navigation](Tool-Catalog-and-Navigation) for the routing
contract and its source home.

## 2. Implement the host adapter

Put portable contracts and semantics under `common/agent/`. Put OS, network,
credential, subprocess, storage or sandbox mechanics under the appropriate
host-facing area in `tools/agent/` or a provider adapter.

The adapter must:

- validate the resolved authority and scope;
- resolve resource references through the host;
- enforce bounds before doing work;
- honor cancellation and deadlines cooperatively;
- return typed results, artifacts and provenance;
- avoid writing secrets or raw unbounded payloads into traces.

For asynchronous tools, use the existing pending-operation seam rather than
creating a second queue or scheduler.

### Host bindings are injected, not model arguments

The host assembles `common_native_tool_bindings` for the request. It holds
host-owned services: repository root, memory and plan stores, resource runtime,
data store, sandbox callback and optional network or diagnostics providers.
When the native provider resolves a view, it applies the request's namespace,
session, project and turn scope to those bindings.

An adapter family accepts only executor ids it owns. For example, the
repository adapter can register `builtin.repository.read` only when a
repository root is present. Its handler validates that a relative path stays
inside that root, bounds the requested line range and returns typed JSON.
Without the required binding, the definition is not registered and cannot
become model-visible.

```mermaid
sequenceDiagram
    participant H as Host assembly
    participant P as Native provider
    participant A as Adapter family
    participant R as Registry
    participant M as Model view
    H->>P: request context + host bindings
    P->>A: register profile definitions
    A->>R: register exact executor binding
    P->>P: filter by profile, risk and authority
    P->>M: emit compact schemas
    M-->>P: structured arguments only
    P->>R: validate full schema and execute
```

## 3. Register and expose it

Register the tool through the existing provider/registry path, then ensure the
host profile and capability policy decide whether it is effective. The order is
important:

```mermaid
flowchart LR
    A[Registered] --> B[Host allowed]
    B --> C[Configured profile]
    C --> D[Effective tool view]
    D --> E[Family and catalog projection]
    E --> F[Model-visible schema]
```

Registration does not grant authority. Family indexes and compact schemas must
be generated only after policy filtering.

### What the model actually receives

`input_schema_json` and `result_schema_json` are the full host contracts.
`model_input_schema_json` and `model_result_schema_json` are optional reduced
projections. If a tool does not define an explicit projection, the catalog
creates a conservative one: host controls such as `backend`, `timeout_ms`,
`max_scan_rows` and `materialize` can be omitted, while typed dataflow and
useful evidence fields are retained.

The projection is then rendered as a compact description. For the aggregate
example above, the model view is approximately:

```text
data.aggregate
Aggregate a bounded dataset with host-approved functions.
args: dataset:string [may be inferred]; group_by?:string[];
      measures:object[]
returns: rows:object[], dataset:string, materialized:boolean,
         scan_truncated:boolean, result_truncated:boolean
example: args:{dataset:$joined.dataset; measures:[{function:sum; column:amount}]}
```

Use an explicit model projection when a full host schema contains stable
addresses or control fields that are not a good model interface. The document
table tools are an example: the host may accept a node id or index, while the
model view asks for a semantic table name.

### Typed references and conservative autowiring

The `x-agent-inferable: true` marker adds the *may be inferred* hint to the
model projection. It does not permit arbitrary guessing. At plan execution,
the binding resolver only fills an omitted typed input when the current step
depends on one completed step and that step has exactly one present,
non-collection output with a compatible semantic type. More than one candidate
is an error that requires an explicit binding.

An explicit binding names both the earlier step and its result field:

```json
{
  "dataset": {
    "$from_step": "joined",
    "$json_pointer": "/dataset"
  },
  "measures": [{"function": "sum", "column": "amount"}]
}
```

This lets a `document.table` or `data.join` result feed a later aggregate
without accepting an untyped filename or silently choosing between several
datasets. The materialized arguments still go through normal full-schema
validation before the handler runs.

### Bind the tool into profiles

Profiles decide which catalog definitions are candidates for a particular host
instance. They are resolved to an immutable snapshot before a runtime view is
created; a client cannot select a broader profile on an individual request.
Restricted built-in profiles use declared catalog membership. `all-configured` now
dynamically includes every enabled catalogued native tool, so adding a definition does
not require another member-list update for that profile. Host network, proposal-write,
confirmation and caller policy still apply. Custom capability/profile include/exclude
rules continue to narrow the resolved view.

For host configuration, custom profiles are currently assembled through named
capabilities. Define a capability as a list of tool names, then include or
exclude that capability from a profile. A minimal configuration shape is:

```json
{
  "tools": {
    "profile": "observability-read",
    "capabilities": {
      "observability-read": ["observability.trace"]
    },
    "profiles": {
      "observability-read": {
        "include_capabilities": ["observability-read"],
        "allow_network": false,
        "allow_policy_gated_writes": false
      }
    }
  }
}
```

The capability/profile declaration does not replace the catalog definition or
adapter registration. At resolution, the host checks that every named tool and
capability exists, removes tools lacking a required backend, then applies risk
and authority checks again while building the effective view. Configuration
changes that alter the view are restart-required, so a running daemon retains
one inspectable profile snapshot.

See [Configuration and Capabilities](Configuration-and-Capabilities) for the
complete profile model and how host configuration is parsed.

### Choose the execution environment explicitly

The profile says *which* tools may be considered; the risk class and adapter
bindings say *how* a tool may execute. Use the narrowest fitting category:

| Tool class | Effective-view requirement |
| --- | --- |
| `local_read` | A matching registered read-only handler. |
| `network_read` | A matching read-only handler and host/profile network permission. |
| `memory_proposal` or `plan_proposal` | Policy-gated registration, confirmation requirement and host write policy. |
| `sandbox_execution` | Policy-gated registration, confirmation, host write policy and a configured sandbox backend. |

Sandbox execution is not an automatic wrapper around every tool. A normal
native adapter runs through the host bindings it was given; a sandbox tool must
bind to the sandbox execution service and declare the sandbox risk class. When
the effective host has no supported sandbox backend, sandbox-execution tools
are removed from the model-visible snapshot rather than falling back to an
unrestricted local process. Network access is equally host-owned: a network
tool needs both a usable provider/binding and permission from the resolved
context.

## 4. Validate at execution

The host validates the model proposal again when it is executed. Check the tool
name, schema, scope, references, backend capability, timeout and side effects.
Reject unknown tools, invalid references, incompatible backends and client
attempts to widen authority. A model-visible tool description is never a
permission token.

If the tool produces a value for a later plan step, return a typed field that
can be referenced through the existing binding contract. If it creates a
resource or artifact, retain parent identity and provenance.

## 5. Add evidence

At minimum, add:

1. a model-free contract or adapter test;
2. validation tests for unknown, malformed, out-of-scope and oversized input;
3. success, failure, timeout and cancellation coverage where applicable;
4. a smoke for the host/provider path;
5. an integration test for the model-facing projection when the schema matters.

Keep deterministic contract tests separate from model-backed quality tests and
from external sandbox or provider availability.

## Native, MCP and provider tools

Native tools and remote MCP tools may have different mechanics, but they share
the same semantic and authority boundary. An MCP adapter must not bypass the
resolved host tool view, credentials policy, result limits or event contract.

The main implementation areas are `common/agent/tooling/`,
`tools/agent/tooling/`, `tools/agent/mcp/` and the relevant adapter family under
`common/agent/tooling/adapters/`.

## Source home

- [Tool definition contract](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/agent/tooling/catalog/tool-catalog.h)
- [Catalog definitions and model projections](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/agent/tooling/catalog/tool-catalog.cpp)
- [Compact schema renderer](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/agent/tooling/schema/tool-schema-compact.cpp)
- [Host-owned native bindings](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/agent/tooling/adapters/adapter-bindings.h)
- [Adapter registration](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/agent/tooling/adapters/tool-adapters.cpp)
- [Native provider resolution and filtering](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/tools/agent/tooling/agent-tool-provider.cpp)
- [Typed plan bindings](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/plan/plan-bindings.cpp)
- [Family routing index](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/agent/tool-family-index.cpp)
- [Host profile configuration parser](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/tools/agent/host/agent-host-config.cpp)
- [MCP tool exposure](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/tools/agent/mcp)

## Checklist

- [ ] Contract is semantic and platform-neutral.
- [ ] Full definition has a stable name/version/executor-id binding identity.
- [ ] Input, output and failure shapes are bounded and typed.
- [ ] Host dependencies are supplied through bindings, never model arguments.
- [ ] Authority, scope and capabilities are host-validated.
- [ ] Tool name and family routing behavior are reviewed.
- [ ] Intended profiles include the tool; unsuitable profiles do not.
- [ ] Network and sandbox execution requirements have explicit host bindings.
- [ ] Model projection is compact and contains no secrets.
- [ ] Inferable fields and explicit plan bindings are type-safe and unambiguous.
- [ ] Resources and artifacts retain provenance.
- [ ] Cancellation, deadlines and side effects are defined.
- [ ] Native/provider/MCP paths reuse the same semantics.
- [ ] Model-free tests and relevant smoke coverage are added.
