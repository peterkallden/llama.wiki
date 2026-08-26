# Extending the Agent

Choose the guide that matches the boundary you are changing:

- [Adding a Tool](Adding-a-Tool) — semantic contract, host adapter, authority,
  model projection and tests.
- [Adding a Host or Client](#adding-a-host-or-client)
- [Adding a Transport](#adding-a-transport)

The central rule is: share semantics, separate mechanics. Platform-specific
behavior belongs in a host adapter; the common runtime should expose the
portable contract.

## Adding a tool

For the complete workflow, see [Adding a Tool](Adding-a-Tool).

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
