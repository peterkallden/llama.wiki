# MCP Security

External MCP is untrusted integration. Providers must be explicitly configured,
authenticated and capability-checked. Their tools are filtered through the
same host-resolved authority as native tools; provider output is data, not
permission.

Use bounded timeouts and result sizes, explicit server allowlists where
appropriate, and separate inbound versus outbound credential policy. Agent-to-
agent delegation is opt-in and must preserve the originating scope and
authority boundaries.
