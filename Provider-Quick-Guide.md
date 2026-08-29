# Provider quick guide: MCP and OpenAPI

Providers extend the host's tool view. They do not grant the model arbitrary
network access or create a second planner. Start with one reviewed provider,
bounded reads and an explicit tool prefix.

## Choose the integration shape

| Need | Choose | Why |
| --- | --- | --- |
| Existing local/remote MCP server | Outbound MCP provider | The host discovers approved remote tools and applies its own policy. |
| Fixed HTTP API with an OpenAPI contract | OpenAPI provider | The host filters known operations and performs bounded HTTP calls. |
| Expose llama-agent tools to an IDE/client | Inbound MCP | llama-agent is the MCP server; caller policy still applies. |
| Delegate a bounded task to another agent | MCP agent tool | The remote agent remains an independent host/runtime. |

## Outbound MCP: start narrow

For an MCP provider, decide the transport, stable provider ID, prefix,
credential reference, original remote-name allowlist and time/result bounds.
The exposed model name becomes prefix_remoteTool. The prefix therefore also
determines the tool family shown to the model; use a stable simple prefix.

The provider allowlist uses original remote names. A request-level allowlist,
if used, matches the final exposed names. These are separate filters. A remote
tool still passes resolved network/write/confirmation policy when called.

Use stdio for one local subprocess integration. The current host path does not
support several enabled outbound stdio providers simultaneously; choose HTTP
providers when several independent remote integrations are needed. HTTP-MCP
uses host-owned authentication and does not follow redirects.

## OpenAPI: filter before exposing

An OpenAPI provider names a local specification, fixed base URL and prefix. The
model only sees operations that survive provider policy and supplies declared
arguments; it cannot choose endpoint, method, header or credential.

| Control | What it does |
| --- | --- |
| required | Makes an unavailable/invalid provider fail readiness rather than be omitted |
| prefix | Avoids name collisions and creates the first-level dotted tool family |
| policy.access | Upper bound: read_only, read_write or full |
| policy.exposure | Chooses eligible operations: auto, include or exclude |
| per-operation policy | Narrows exposure/access or safely classifies an operation; cannot widen read-only |
| allow_private_network | Must be true for private/local targets |
| auth | Names a bearer/OAuth environment reference, never the secret value |
| limits | Bounds connect time, request time and result bytes |

Method classification is conservative: GET/HEAD are reads, PUT/PATCH writes,
DELETE destructive and POST a write unless the host explicitly classifies it
as read. Keep a first provider read-only, use a small operation allowlist, and
enable writes only with confirmation policy.

An OpenAPI name is normally prefix.operationId, such as sales.listSales. The
model gets flat declared path/query arguments and an optional body. A parameter
can use host autowiring only when the API contract marks it as agent-inferable.

## Provider configuration and secrets

Keep provider definitions in reviewed tools.providers configuration, or as
one-provider fragments under tools.include_dir. A fragment directory is
expanded and validated as a complete candidate configuration; it is not an
unreviewed live directory.

Use environment-variable references for tokens, client IDs and secrets. Do not
place secret values in JSON, prompts, traces or tool arguments. OpenAPI OAuth
client credentials and MCP bearer authentication are separate contracts; do
not copy fields between them.

## Verify before enabling broad authority

1. Validate/reload configuration and inspect readiness diagnostics.
2. Confirm that the resolved tool view contains only intended exposed names.
3. Call one harmless read operation with a bounded result.
4. Inspect sanitized trace and provider timeout/result-limit behaviour.
5. Only then add operations, network scope or write confirmation.

Responses remain bounded tool data first. A host may materialize an eligible
collection as a scoped dataset or file response as a resource, but pagination
and follow-up item reads are explicit plan steps, not hidden provider calls.

## Source anchors

- [MCP](MCP)
- [OpenAPI Providers](OpenAPI-Providers)
- [Credentials and Secrets](Credentials-and-Secrets)
- [Configuration and Capabilities](Configuration-and-Capabilities)
