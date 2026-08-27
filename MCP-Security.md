# MCP Security

External MCP is untrusted integration. Providers must be explicitly configured,
authenticated and capability-checked. Their tools are filtered through the
same host-resolved authority as native tools; provider output is data, not
permission.

Use bounded timeouts and result sizes, explicit server allowlists where
appropriate, and separate inbound versus outbound credential policy. Agent-to-
agent delegation is opt-in and must preserve the originating scope and
authority boundaries.

## Inbound and outbound are different

For **outbound** MCP, llama-agent is the client: the host chooses the provider,
its credentials, allowed tools, connection limits and result bounds. For
**inbound** MCP, another client calls llama-agent: the daemon authenticates the
caller and resolves its namespace, profile and write authority before exposing
anything. Neither direction inherits trust merely because it uses the MCP
protocol.

## Delegated work

A delegated task reuses the daemon's bounded turn, session and operation
lifecycle. The delegated caller cannot choose a broader namespace, project,
tool allowlist or credential policy. Provider results remain untrusted data and
need the same evidence and output handling as native tool results.
