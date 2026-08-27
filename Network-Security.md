# Network Security

Network exposure belongs to the host and deployment, not to the model. Bind
daemon and web adapters deliberately, authenticate control requests, and keep
MCP provider access explicit and scoped.

HTTP/SSE is a browser-facing adapter over the daemon boundary. It must preserve
daemon readiness, authorization, limits and event semantics. TLS termination,
reverse-proxy policy and network allowlists are deployment responsibilities;
they should be documented alongside the selected host configuration.

## Safe exposure model

Bind a daemon or web adapter only to the interface needed by its users. Keep
administrative JSONL and inbound MCP surfaces on loopback or a private network
unless an authenticated deployment explicitly requires wider exposure. Terminate
TLS at a trusted proxy or service boundary and keep the daemon's own caller
authentication and scope binding enabled behind that proxy.

## What a proxy must not do

A reverse proxy can terminate TLS, enforce an allowlist and route requests. It
must not be treated as the source of tool authority or resource scope. The
daemon remains responsible for readiness, request authentication, result limits,
cancellation and event semantics.
