# Trust Boundaries

A trust boundary is crossed whenever data from one authority domain can cause
work in another. The purpose of the boundary is not to reject all input; it is
to ensure that input is interpreted under the receiving layer's policy.

```mermaid
flowchart LR
    U[User or browser] --> C[Client]
    C --> D[Daemon / host]
    D --> R[Common runtime]
    R --> T[Validated tool boundary]
    T --> S[Store or sandbox]
    T --> P[External MCP provider]
    T --> A[Configured OpenAPI endpoint]
    P --> T
    A --> T
```

## What changes at each boundary?

- **Client to daemon:** authentication identifies the caller. The daemon binds
  namespace, project, profile and request limits; caller-supplied values cannot
  widen that binding.
- **Daemon to runtime:** the host passes a resolved policy and tool view. The
  runtime owns turn semantics but does not discover credentials or invent
  authority.
- **Runtime to tool:** schemas, references, capabilities, scope and limits are
  validated before dispatch.
- **Tool to store or sandbox:** the backend receives only the scoped authority
  and workspace/execution policy it needs.
- **External MCP provider back to runtime:** returned content is treated as
  data; it is not trusted evidence or a new permission.
- **OpenAPI endpoint back to runtime:** the response is bounded and classified
  as an API result. If it becomes a resource or dataset, the host attaches
  scope and provenance; the response cannot choose a new URL, credential or
  follow-up request.

## What must never cross implicitly?

Credentials, unrestricted filesystem paths, a broader tool profile, an
unbound network destination and unredacted host diagnostics must not become
model-visible merely because a request crossed a boundary. The receiving layer
must create a bounded projection instead.

Related pages: [Security Model](Security-Model), [Tool Authority](Tool-Authority), [Resource Security](Resource-Security), [MCP Security](MCP-Security), and [OpenAPI Providers](OpenAPI-Providers).
