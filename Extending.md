# Adding tools, hosts and transports

## Adding a tool

The intended flow is:

```text
semantic contract
   -> host implementation
   -> capability and policy gate
   -> tool registry/catalog
   -> compact model projection
   -> validated execution
```

Keep model-facing schemas compact. The host validates authority, scope,
references and arguments; model input must never be treated as authority.
Tool execution belongs to the resolved host tool view, not to the transport.

## Adding a host or client

The host owns lifecycle, OS integration, credentials, resources, transport and
capabilities. The common runtime owns turns, planning, memory semantics,
thinking phases, tool semantics and events. Android and web integrations should
adapt these contracts rather than create a second runtime.

## Adding a transport

Current surfaces include stdio JSONL, TCP/JSONL, Unix sockets, MCP and an
HTTP/SSE web adapter. A transport may serialize commands and events, but must
not invent new agent semantics, widen authority or bypass readiness and
authentication checks.
