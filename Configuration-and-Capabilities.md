# Configuration and Capabilities

The effective tool view is resolved by the host:

```mermaid
flowchart TD
    A[Registered tools] --> B[Host-allowed capabilities]
    B --> C[Configured profile and policy]
    C --> D[Effective tool view]
    D --> E[Compact model projection]
```

`registered` does not mean `available`, `available` does not mean `enabled`,
and `enabled` does not mean `authorized`. Client requests cannot select or
widen the authority of a running daemon. Profile and capability changes that
affect the exposed view are restart-required so one instance keeps an
immutable, inspectable snapshot.

## What is resolved at startup?

The host combines its configuration with the available backend implementations
and caller-facing policy. The result includes the active profile, effective
capabilities, visible tools, network/write policy, provider configuration,
resource/store bindings and relevant limits. The daemon's readiness/status
surface is the operator-facing view of this resolved state.

## Tool profiles

A profile is a named, host-owned selection policy for tools. Its resolved
snapshot supplies the candidate definitions for a runtime view and can set
`allow_network` plus `allow_policy_gated_writes`. The provider still verifies
each definition's risk class, executor binding and backend availability before
the tool is visible or callable.

This catalog/profile path describes native tools. External MCP tools are
discovered from enabled `tools.providers` entries rather than added as profile
members; their exposure is controlled by provider `allowed_tools`, the final
exposed-name allowlist and the same resolved host network/write policy. Their
family is derived from the MCP exposed name. See [MCP](MCP) for the naming
convention.

OpenAPI providers use the same host-owned `tools.providers` path, but are
filtered OpenAPI operations rather than discovered MCP definitions. Their
`policy.access` is an upper bound, `policy.exposure` selects eligible
operations, and their credentials remain provider-scoped environment
references. An OpenAPI prefix produces dotted model names such as
`sales.listSales`, so it also becomes a family id. See [OpenAPI
Providers](OpenAPI-Providers).

Restricted built-in profiles live in the catalog and use explicit tool membership. Typical
examples are `minimal`, `analysis`, `research`, `developer-read` and
`all-configured`. The latter now dynamically includes enabled native definitions, so
catalog additions can enter that profile after an upgrade. Confirmation, capabilities, backend presence and host policy
continue to apply.

Custom host-configured profiles currently compose named capabilities. A
capability is a named list of catalog tool names; a profile includes or excludes
capabilities and can set its network/write policy:

```json
{
  "tools": {
    "profile": "review-read",
    "capabilities": {
      "review-read": ["repository.search", "repository.read"]
    },
    "profiles": {
      "review-read": {
        "include_capabilities": ["review-read"],
        "exclude_capabilities": [],
        "allow_network": false,
        "allow_policy_gated_writes": false
      }
    }
  }
}
```

To create a profile, first add or reuse catalog tools, then group their names
under a capability, include that capability in a profile and select the profile
as `tools.profile`. Configuration validation rejects unknown, duplicate or
simultaneously included/excluded capabilities. The profile does not install an
adapter: every tool still needs its executor binding and the host services it
requires. See [Adding a Tool](Adding-a-Tool) for that binding path.

## Families are not profiles

Profiles determine authority. Tool families determine model navigation after
authority has already been resolved. With family routing enabled, the model
first sees only family descriptions and selects one or more families; the host
then presents the individual contracts from those selected, already-authorized
families. A family never grants access and a profile never force-selects a
family. See [Tool Catalog and Navigation](Tool-Catalog-and-Navigation).

Family descriptions can be configured in the main file under `tools.families`.
They are bounded explanatory labels for this first routing step, not provider
metadata or a permission system. Provider definitions can be split into
one-file JSON fragments via `tools.include_dir`; fragments are expanded then
validated with the complete candidate configuration. The directory is not
watched: publish a coherent snapshot and use the administrative reload path.
Changing family descriptions changes the model-facing snapshot and therefore
requires a restart. See [Configuration Lifecycle and Reload](Configuration-Lifecycle-and-Reload).

## What happens when something is unavailable?

A tool that needs an absent backend or a disallowed capability is not made
usable merely because it was compiled into the binary. The host either omits it
from the effective view or returns a typed failure when a direct request reaches
an unavailable backend. It must not silently substitute an unrestricted local
operation for an intended sandboxed one.

Sandbox selection has the same rule: `sandbox.backend: none` makes generic
sandbox execution unavailable; it does not turn a sandbox request into a host
process. Resource processors may have their own explicit local or sandbox
placement policy. See [Sandbox and Execution](Sandbox-and-Execution).

## Why is the view immutable?

An immutable view makes a running service inspectable: a turn cannot observe a
different policy halfway through because another client requested a profile
change. To change authority, update host configuration and create a new
resolved runtime instance through the documented lifecycle.

The complete reload contract — including why model, store, listener and profile
changes are restart-required while a smaller set of changes can apply to new
operations — is documented in [Configuration Lifecycle and Reload](Configuration-Lifecycle-and-Reload).

Related pages: [Tool Authority](Tool-Authority), [Tools and Capabilities](Tools-and-Capabilities), [Security Model](Security-Model), and [Daemon and Protocols](Daemon-and-Protocols).
