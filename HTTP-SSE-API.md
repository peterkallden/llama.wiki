# HTTP/SSE API

`llama-agent-web` is a thin browser adapter over the daemon's JSONL/TCP
boundary. It does not own sessions, planning, tools, MCP, resources or policy.

## Endpoints

| Endpoint | Purpose |
| --- | --- |
| `POST /api/v1/turns` | Forward a JSON turn request. |
| `POST /api/v1/turns/{id}/cancel` | Forward `cancel_turn`. |
| `POST /api/v1/resources` | Upload bounded text or `bytes_base64`. |
| `GET /api/v1/resources/download?uri=...` | Read an authenticated bounded resource. |
| `GET /api/v1/status` | Return daemon status/readiness. |
| `GET /api/v1/events` | Stream daemon events as SSE. |

## Mapping

```text
HTTP request              -> JSONL command
HTTP response             -> JSONL terminal response
SSE event.data            -> JSONL event object
SSE event.id              -> daemon event sequence
```

SSE adds framing only. The JSON object in `data` remains the daemon event
payload. The initial adapter does not provide replay/resume from
`Last-Event-ID`; clients must not assume reconnect replay.

Keep the web and daemon listeners authenticated and behind TLS termination when
exposed beyond a trusted loopback/private network. Resource downloads must go
through the daemon's scoped `read_resource` path; the web adapter must never
expose the resource-store filesystem.

The Vue/TypeScript example client and deployment configuration are in the code
repository's [`examples/llama-agent.web`](https://github.com/peterkallden/llama/tree/master/examples/llama-agent.web).
