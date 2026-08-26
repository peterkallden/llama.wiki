# Network Security

Network exposure belongs to the host and deployment, not to the model. Bind
daemon and web adapters deliberately, authenticate control requests, and keep
MCP provider access explicit and scoped.

HTTP/SSE is a browser-facing adapter over the daemon boundary. It must preserve
daemon readiness, authorization, limits and event semantics. TLS termination,
reverse-proxy policy and network allowlists are deployment responsibilities;
they should be documented alongside the selected host configuration.
