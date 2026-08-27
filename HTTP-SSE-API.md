# HTTP/SSE API

`llama-agent-web` is a thin browser adapter over the daemon's JSONL/TCP
boundary. It does not own sessions, planning, tools, MCP, resources or policy.
The routes below belong to the web adapter; the daemon's separate inbound MCP
listener normally uses `/mcp` and is documented on [MCP](MCP).

## Endpoints

| Endpoint | Purpose |
| --- | --- |
| `POST /api/v1/turns` | Forward a JSON turn request. |
| `POST /api/v1/turns/{id}/cancel` | Forward `cancel_turn`. |
| `POST /api/v1/resources` | Upload bounded text or `bytes_base64`. |
| `GET /api/v1/resources/download?uri=...` | Read an authenticated bounded resource. |
| `GET /api/v1/status` | Return daemon status/readiness. |
| `GET /api/v1/events` | Stream daemon events as SSE. |

The web API is intentionally small. There is no browser route for arbitrary
daemon commands, direct model inference, direct filesystem access or direct
store access. A turn request enters through `/api/v1/turns`; the web adapter
forwards it as a daemon `run_turn` command. The daemon, rather than the web
process, resolves the model, session, tools, resources and policy.

`POST /api/v1/resources` accepts the JSON resource command body, including
bounded text or `bytes_base64`. The returned resource URI is later used by a
turn or by `/api/v1/resources/download`; the latter still performs a scoped
daemon `read_resource` and never maps a URI to a filesystem path in the web
process.

`GET /api/v1/events` is a separate long-lived subscription. It forwards only
daemon event messages, emits SSE heartbeats while waiting, and uses the daemon
event sequence as the SSE `id`. It does not turn a terminal event into the
HTTP response for `/api/v1/turns`; clients correlate both channels themselves.

## Mapping

```mermaid
flowchart LR
    A[HTTP request] --> B[JSONL command]
    C[JSONL terminal response] --> D[HTTP response]
    E[JSONL event object] --> F[SSE event.data]
    G[Daemon event sequence] --> H[SSE event.id]
```

SSE adds framing only. The JSON object in `data` remains the daemon event
payload. The adapter accepts `Last-Event-ID` as a CORS request header for
browser compatibility, but the current web implementation does not use it to
resume a subscription; clients must not assume reconnect replay.

## Request and event sequence

```mermaid
sequenceDiagram
    participant UI as Browser client
    participant W as Web adapter
    participant D as Daemon JSONL/TCP
    participant R as Runtime and model
    UI->>W: POST /api/v1/turns
    W->>D: authenticate, then run_turn
    D-->>W: event messages (not returned by turn request)
    D->>R: execute turn
    R-->>D: typed events and terminal result
    D-->>W: terminal JSON response
    W-->>UI: HTTP JSON response
    UI->>W: GET /api/v1/events
    W->>D: authenticated event subscription
    D-->>W: event message or wait heartbeat
    W-->>UI: SSE data and sequence id
```

Because the adapter opens a daemon connection per request/stream, the HTTP
request and SSE stream are correlated by the identifiers inside the JSON
payload, not by an implicit web-server session. Use `request_id`, `turn_id`,
`session_id` and `operation_id` as available.

Keep the web and daemon listeners authenticated and behind TLS termination when
exposed beyond a trusted loopback/private network. Resource downloads must go
through the daemon's scoped `read_resource` path; the web adapter must never
expose the resource-store filesystem.

The Vue/TypeScript example client and deployment configuration are in the code
repository's [`examples/llama-agent.web`](https://github.com/peterkallden/llama/tree/master/examples/llama-agent.web).

## Source home

- [SSE framing contract](https://github.com/peterkallden/llama/blob/master/common/agent/protocol/agent-sse.h)
- [HTTP/SSE web adapter](https://github.com/peterkallden/llama/tree/master/tools/agent/web)
- [Concrete web routes and daemon bridge](https://github.com/peterkallden/llama/blob/master/tools/agent/web/agent-web-server.cpp)
- [Authoritative daemon protocol](https://github.com/peterkallden/llama/tree/master/tools/agent/daemon)
