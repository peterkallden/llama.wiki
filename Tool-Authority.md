# Tool Authority

Being present in the binary is not the same as being usable in a turn.

```mermaid
flowchart LR
    A[Registered tool] --> B[Host-supported capability]
    B --> C[Configured profile and caller policy]
    C --> D[Effective immutable tool view]
    D --> E[Compact model projection]
    E --> F[Validated dispatch]
```

The progression is therefore:

```text
registered != available != enabled != authorized
```

## Who makes the decision?

The host resolves a profile, configured capabilities, caller policy and backend
availability into one effective tool view. A tool that needs a missing sandbox
backend, a disallowed credential, write permission or network scope is omitted
or rejected. The model and client can request work, but cannot select a wider
profile for a running daemon.

## What does the model see?

The model sees a bounded schema and selected tool families, not host internals
such as credentials, arbitrary executable paths or every registered tool.
Family routing and compact projections help the model choose among already
authorized tools; they never grant a capability.

## What happens at dispatch?

Arguments, resource references, scopes and output limits are validated again at
the execution boundary. A valid-looking model call is rejected when it is out
of scope, violates a policy or asks for a tool absent from the effective view.
Tool results return as typed observations; they do not bypass the same boundary
on their way back into planning or the user response.

Related pages: [Configuration and Capabilities](Configuration-and-Capabilities), [Tools and Capabilities](Tools-and-Capabilities), and [Adding a Tool](Adding-a-Tool).
