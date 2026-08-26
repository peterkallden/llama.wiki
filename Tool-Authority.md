# Tool Authority

```text
registered != available != enabled != authorized
```

The host resolves a profile and policy into an immutable effective tool view.
The model sees only a compact projection of that view. Argument schemas,
resource references, scopes and results are validated before dispatch, and
client requests cannot widen authority or replace the profile of a running
daemon.
