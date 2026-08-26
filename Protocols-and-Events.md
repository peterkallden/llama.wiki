# Protocols and Events

Protocols serialize the same transport-neutral command, result and event
contracts:

- stdio JSONL;
- TCP and Unix-socket JSONL;
- HTTP commands/uploads with fetch-based SSE events;
- MCP stdio and HTTP surfaces.

For developer-facing wire details, see:

- [JSONL Protocol and Daemon API](JSONL-Protocol-and-Daemon-API)
- [HTTP/SSE API](HTTP-SSE-API)

Events describe transitions; they are not the authoritative state store. Stable
event types are supplemented by categories such as `turn`, `inference`,
`tool`, `plan`, `resource`, `session`, `daemon` and `mcp`. Terminal results are
projected separately from the live event stream.

Important boundaries include readiness before accepting work, queued versus
active inference, turn start versus resume, cancellation/deadline terminal
states and event-stream overflow metadata. A transport must not reinterpret
these states or invent a parallel event channel.
