# Threat Model

The primary threats are prompt/model output causing unauthorized tool use,
unsafe resource or workspace access, credential leakage, malicious remote MCP
content, denial of service through unbounded work, and cross-scope data access.

The main mitigations are host-owned capability profiles, bounded contracts and
budgets, scope-aware stores, authenticated transports, sandbox backends,
credential providers, cancellation/deadlines, redacted observability and
model-free boundary tests. Deployment-specific assumptions belong in the host
configuration and must not be inferred from the model.
