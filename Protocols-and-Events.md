# Protocols and Events

The project has several protocol surfaces. They meet at the host/runtime
boundary, but they do not all use the same wire format:

```mermaid
flowchart LR
    C[Client or provider] --> J["Daemon JSONL control plane"]
    W[Browser or web app] --> H["Web HTTP/SSE adapter"]
    M["MCP client"] --> I["Inbound MCP Streamable HTTP"]
    P["External MCP provider"] --> O["Outbound MCP stdio or HTTP"]
    J --> D[Host daemon]
    H -->|JSONL/TCP| D
    I --> D
    O --> D
    D --> R[Shared runtime, policy, model and stores]
    R --> E["One daemon event collector"]
    E --> J
    E --> H
    E --> I
```

The host remains the authority in every path. A client or MCP provider can
request work or call an exposed capability, but it cannot choose a model,
session scope, tool authority or backend outside the resolved host policy.

## Entry surfaces

| Surface | Wire protocol and direction | What it is for | Important boundary |
| --- | --- | --- | --- |
| Foreground daemon | JSONL over process stdio, bidirectional | Local administration, tests and a parent supervisor. | One JSON object per line; the daemon sends `ready`, events and command responses. |
| TCP daemon adapter | JSONL over TCP, client to daemon and events back | Remote or separately hosted daemon clients. | Opt-in; the first client message authenticates; current adapter has no TLS. |
| Unix-socket daemon adapter | JSONL over a POSIX Unix socket | Local IPC with an OS file-mode boundary. | Opt-in and mutually exclusive with the TCP adapter for one JSONL host; the client still authenticates. |
| `llama-agent-web` | HTTP requests plus SSE event stream | Browser-facing API for turns, resources and status. | Thin adapter to the daemon's TCP JSONL endpoint; it does not own runtime state. |
| Inbound MCP | JSON-RPC 2.0 over Streamable HTTP, normally `/mcp` | Let an MCP client use approved llama-agent tools/resources. | Separate MCP session, bearer/JWT policy and tool profile; optional and host-owned. |
| Outbound MCP provider | JSON-RPC 2.0 over framed stdio or HTTP POST | Let llama-agent use tools/resources from an external MCP server. | Provider credentials, allowlists, limits and timeouts are host configuration. |

The daemon JSONL adapters expose daemon commands such as `run_turn`,
`cancel_turn`, `status` and resource/session operations. MCP exposes MCP
methods such as `tools/list`, `tools/call`, `resources/list` and
`resources/read`; it is not a second daemon command protocol. The web adapter
exposes the small HTTP route set documented in [HTTP/SSE API](HTTP-SSE-API).

These are entry points into the host, not direct model APIs. A `run_turn`
request reaches the configured model only after the host has resolved the
caller scope, session, resources, tool profile and runtime policy. There is no
parallel public socket where a client can bypass that resolution and call the
model directly.

OpenAPI is intentionally absent from the entry-surface table: it is an
outbound tool provider behind the shared runtime, not a client protocol into
the daemon. Its HTTP request is created only after an OpenAPI operation has
passed the same tool-view, scope, network and authority checks as a native or
MCP-backed tool. The API response returns through the ordinary tool result,
observation and event projections.

### Which MCP transports are supported?

MCP is JSON-RPC 2.0 carried over a transport. The current implementation
supports these two transport families:

| MCP transport | Current use | Framing or HTTP behavior |
| --- | --- | --- |
| `stdio` | Outbound provider and standalone inbound MCP server. | A subprocess is started and JSON-RPC messages use `Content-Length` headers followed by a JSON body. This is not JSONL. |
| Streamable HTTP | Inbound daemon MCP endpoint and outbound remote provider. | JSON-RPC requests use HTTP `POST`; the inbound endpoint also offers a session event stream with `GET` and `text/event-stream`, and closes a session with `DELETE`. |

Host configuration accepts `stdio` and the HTTP labels `http`, `https` and
`streamable_http`; the latter three select the same HTTP client family. There is
no WebSocket MCP adapter in the current code, and the remote client currently
uses the request/response path rather than acting as a general event-stream
consumer. MCP protocol versions currently recognized by the shared negotiator
are `2024-11-05`, `2025-06-18` and `2025-11-25`; `2025-06-18` is the common
default, while the inbound Tasks capability is enabled only with the newer
`2025-11-25` path when agent tools are enabled.

See [MCP](MCP) for method and session details and [MCP Security](MCP-Security)
for authentication and delegation policy.

## Events are one stream with several related views

Events describe transitions; they are not the authoritative state store. The
daemon event collector assigns one monotonically increasing `sequence` to each
event, retains a bounded history and fans matching events out to subscriptions.
Subscriptions can filter by namespace, project, session, request, turn or
operation identity. If a subscriber falls behind, it receives an `overflow`
delivery and must resynchronize through status or an authoritative state query.

The same delivery is then projected into each surface:

```mermaid
sequenceDiagram
    participant S as Shared runtime
    participant C as Event collector
    participant J as JSONL client
    participant B as Browser SSE client
    participant M as MCP client
    S->>C: emit typed event with request/turn/operation context
    C->>C: assign sequence, retain bounded history, filter subscriptions
    C-->>J: message_type=event JSON object
    C-->>B: SSE event with JSON in data and sequence as id
    C-->>M: MCP notifications/message when subscribed
    S-->>J: terminal command response
    S-->>B: terminal HTTP response for request endpoint
```

The event stream and terminal response answer different questions. Events show
progress and transitions; the response says how the command ended. A client
must not treat an event as proof that durable state was written, and must not
discard a terminal response merely because it saw a plausible terminal event.

## Event relationships

For a normal turn, command events establish admission, turn events establish
the turn lifecycle, inference events describe model work, and tool/resource/
plan events describe nested work. The identifiers connect those layers:

```mermaid
stateDiagram-v2
    [*] --> command_queued
    command_queued --> command_started
    command_started --> turn_accepted
    command_started --> command_failed
    turn_accepted --> turn_started
    turn_started --> turn_waiting_for_inference
    turn_waiting_for_inference --> inference_queued
    inference_queued --> inference_capacity_granted
    inference_capacity_granted --> inference_started
    inference_started --> inference_completed
    inference_completed --> turn_waiting_for_tool
    turn_waiting_for_tool --> tool_queued
    tool_queued --> tool_started
    tool_started --> tool_output
    tool_started --> tool_artifact_created
    tool_output --> tool_completed
    tool_artifact_created --> tool_completed
    tool_completed --> turn_waiting_for_inference
    turn_started --> turn_completed
    turn_started --> turn_failed
    turn_started --> turn_cancelled
    turn_completed --> [*]
    turn_failed --> [*]
    turn_cancelled --> [*]
```

This is a relationship model, not a promise that every turn emits every event
or emits them in the diagram's exact order. Repeated inference/tool cycles,
plans, resource processing and memory events may be interleaved. Cancellation
has its own requested/rejected/terminal events, and a resumed turn is marked by
`turn.resumed` rather than being mistaken for a new turn.

Before sending work, clients should check readiness. During work, correlate
events and the terminal result by `request_id`, `turn_id` and, where relevant,
`operation_id`. After a disconnect, use status or an authoritative state query;
HTTP/SSE does not currently promise replay from `Last-Event-ID`.

Related pages: [Request Delivery and Retries](Request-Delivery-and-Retries),
[Event Delivery and Backpressure](Event-Delivery-and-Backpressure),
[JSONL Protocol and Daemon API](JSONL-Protocol-and-Daemon-API),
[HTTP/SSE API](HTTP-SSE-API), and [MCP](MCP).

## Source home

- [Daemon event types, categories and filters](https://github.com/peterkallden/llama/blob/master/tools/agent/daemon/agent-daemon-events.h)
- [Portable JSONL contract](https://github.com/peterkallden/llama/blob/master/common/agent/protocol/agent-jsonl.h)
- [SSE framing contract](https://github.com/peterkallden/llama/blob/master/common/agent/protocol/agent-sse.h)
- [Daemon event collection and projection](https://github.com/peterkallden/llama/tree/master/tools/agent/daemon)
- [Web routes and daemon bridge](https://github.com/peterkallden/llama/blob/master/tools/agent/web/agent-web-server.cpp)
- [MCP protocol and transport adapters](https://github.com/peterkallden/llama/tree/master/tools/agent/mcp)
