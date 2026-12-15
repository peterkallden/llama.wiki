# MCP

llama-agent has two MCP directions:

- expose approved native agent tools to an MCP client;
- connect to approved external MCP providers through host configuration.

MCP is an integration surface over the existing tool, resource, credential and
event contracts. It does not grant authority, create a parallel runtime or
replace the daemon's session and lifecycle model. Provider selection,
authentication, result limits, timeouts and delegation are host policy.

An external `llama-agent` may be reached through this surface for bounded
agent-to-agent delegation, including across hosts. That is a separate agent
runtime returning tool data, not a remotely selected internal planning or
research model. See [Model Roles and Topology](Model-Roles-and-Topology).

## Supported transport families

MCP uses JSON-RPC 2.0. The current implementation supports:

| Transport | Direction | What the code does |
| --- | --- | --- |
| `stdio` | Host to an outbound MCP provider, or standalone MCP server over process pipes. | Starts or serves a subprocess and exchanges `Content-Length` framed JSON-RPC messages. It is not newline-delimited JSONL. |
| Streamable HTTP | Host to a remote provider, or MCP client to the inbound daemon endpoint. | Uses HTTP `POST` for JSON-RPC requests. The inbound server also supports `GET` with `Accept: text/event-stream` for session notifications and `DELETE` to close a session. |

Provider configuration accepts `stdio`, `http`, `https` and
`streamable_http`; the HTTP labels select the same HTTP transport family. The
current implementation has no WebSocket MCP transport and does not provide a
legacy SSE-only provider adapter.

## Inbound daemon endpoint

When enabled, the daemon exposes a host-owned MCP endpoint, normally
`http://127.0.0.1:<port>/mcp`:

```mermaid
sequenceDiagram
    participant C as MCP client
    participant H as llama-agent MCP HTTP server
    participant D as Daemon dispatcher
    participant R as Shared runtime
    C->>H: POST /mcp initialize
    H-->>C: JSON-RPC result + Mcp-Session-Id
    C->>H: POST /mcp tools/list or tools/call
    H->>D: validate session, caller policy and arguments
    D->>R: execute approved tool/resource operation
    R-->>D: result and daemon events
    D-->>H: MCP result
    H-->>C: JSON-RPC response
    C->>H: GET /mcp with session + SSE Accept
    H-->>C: notifications/message with event data
```

`POST /mcp` performs `initialize`, `tools/list`, `tools/call`,
`resources/list` and `resources/read`. `initialize` negotiates a protocol
version and creates a session. Later POST requests must send both
`Mcp-Session-Id` and the negotiated `MCP-Protocol-Version`. `GET /mcp` is the
event subscription for that session, and `DELETE /mcp` terminates it.

The inbound endpoint normally requires a bearer token or the configured JWT
authenticator. The resulting caller policy binds namespace/project/tool
profile and write/admin permissions before a tool reaches the daemon. Enabling
agent tools additionally enables the bounded MCP Tasks path for the
`2025-11-25` protocol version.

## Outbound provider lifecycle

For an external provider, the host starts a stdio server or connects to the
configured HTTP URL, sends `initialize`, sends
`notifications/initialized`, discovers tools/resources, and then forwards
approved calls. The discovered tools are represented in a resolved provider
view; they are not native catalog definitions and do not become a second model
host. Provider failures are mapped back into bounded tool failures and do not
bypass the host's policy.

## External tool names and family routing

The provider call retains the original remote name. Dotted canonical names such as
`data.query` now remain `data.query` in the host view, so their existing family survives.
Unqualified `search` still becomes `<prefix>_search`, using provider ID when no explicit
prefix exists. A prefix ending in `.` or `_` is concatenated directly. Exposed-name
collisions fail explicitly. Prefixing is a host convention, not an MCP requirement.

External MCP tools are discovered independently of native catalog profile
membership. They are still constrained by the configured provider's
`allowed_tools` list, optional request-level exposed-name allowlist, provider
credentials, and the resolved host network/write/confirmation policy. The
provider list matches original remote names; the request allowlist matches the
final exposed names.

The shared implementation recognizes MCP protocol versions `2024-11-05`,
`2025-06-18` and `2025-11-25`. The common default is `2025-06-18`; individual
stdio server options may advertise their configured version.

Stdio and HTTP transports are supported in the current agent tooling. The
remote MCP scheduler remains bounded and its future work includes broader
capability parity and lane-aware inference scheduling.

## Remote resource acquisition

Android now uses the shared host materializer to acquire authorized resource links from
remote results into local session storage. It validates complete resource identity/size
and hashes for paged reads, with 16-link/10-MiB/64-page limits per result. Partial remote
bytes cannot masquerade as a complete local resource, and larger acquisition is not yet
resumable. This is separate from later research chunk processing; see [Android integration](Android-Integration).

## Canonical result envelope

Canonical result schemas now drive MCP `outputSchema` and the actual success payload
returned in `structuredContent` (`ok`, `result` and optional references/summary). A consumer
should inspect that envelope rather than assuming domain fields live at the top level.
This also applies to `prediction.predict`, graph tools and SemiOracle guidance.

## MCP Apps and workspace authority

The web adapter hosts advertised `ui://` resources through the UI handshake and sandbox
proxy. Data Explorer, Workflow Inspector, Investigation Workspace and the optional built
Document Editor reuse the existing native provider/tools. Invocation arguments/results
are forwarded within the owning provider and session. An app receives no daemon token;
remote `readOnlyHint` and visibility annotations do not grant execution authority.

Host `read_only_tools` policy controls remote app reads. Explicit first-party document
and analyst-review writes require their own app/resource/revision bindings. App-only
operations remain hidden from ordinary model execution. Late callbacks are discarded
after app/session changes. See [Documents, reports and visualizations](Documents-Reports-and-Visualizations)
and [Investigation workspace](Investigation-Workspace).

## Current provider boundaries and limitations

Provider configuration is host-owned and reload compares providers by stable
ID. A changed provider can become the configuration for new operations, but
the reload path does not rebuild an already-running provider client or alter an
active turn's resolved tool view. See [Configuration Lifecycle and Reload](Configuration-Lifecycle-and-Reload).

The current host-config path does not yet support multiple enabled outbound
stdio MCP providers at the same time. Use one stdio provider or choose an HTTP
provider where the deployment requires several independent integrations. This
is a current implementation limitation, not an MCP protocol restriction.

## Source home

- [MCP clients, servers and protocol adapters](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/tools/agent/mcp)
- [MCP protocol version negotiation](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/tools/agent/mcp/agent-mcp-protocol.cpp)
- [Inbound MCP HTTP routes and session handling](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/tools/agent/mcp/agent-mcp-http-server.cpp)
- [Outbound MCP HTTP client](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/tools/agent/mcp/agent-mcp-http-client.cpp)
- [MCP stdio framing](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/tools/agent/mcp/agent-mcp-stdio-client.cpp)
- [Host MCP provider configuration](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/tools/agent/host)
- [External MCP tool exposure and names](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/tools/agent/tooling/agent-tool-provider.cpp)
- [Tool authority and runtime adapter](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/tools/agent/tooling)
