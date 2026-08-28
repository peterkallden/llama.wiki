# Threat Model

The primary threats are prompt/model output causing unauthorized tool use,
unsafe resource or workspace access, credential leakage, malicious remote MCP
or OpenAPI content, SSRF through provider configuration, denial of service
through unbounded work, and cross-scope data access.

The main mitigations are host-owned capability profiles, bounded contracts and
budgets, scope-aware stores, authenticated transports, sandbox backends,
credential providers, cancellation/deadlines, redacted observability and
model-free boundary tests. Deployment-specific assumptions belong in the host
configuration and must not be inferred from the model. OpenAPI adds an
outbound API boundary: the model may select an admitted operation and its
arguments, but never the destination, method, credential or hidden pagination.

## How to use this threat model

For each deployment, identify the caller, the exposed transport, the allowed
tools/providers (including outbound API endpoints), the stores containing durable data, the sandbox boundary and
the operator who controls configuration. Then verify that each threat has a
concrete host control: authentication for callers, a profile for tools, scoped
resource access for data, a sandbox/network policy for execution, and limits
for work and output.

This is a framework threat model, not proof that every deployment is safe. A
host that exposes unauthenticated HTTP, mounts a broad writable directory or
enables an unrestricted provider changes the threat surface and must document
the additional controls it relies on.
