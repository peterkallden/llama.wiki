# Sandbox and Execution

Execution is selected by semantic capability and host policy:

```text
requested isolation
      |
required capabilities
      |
backend capabilities
      |
validated execution plan
```

The runtime has local, Docker/Podman, Kubernetes and optional LXC paths. The
common contract describes workspace operations and artifacts; each backend
owns its mechanics. Missing required backends, unsafe paths and oversized or
missing artifacts fail closed.

See [Sandbox and Deployment](Sandbox-and-Deployment) for deployment concerns
and the code repository's [sandbox design](https://github.com/peterkallden/llama/blob/master/docs/agent/agent-sandbox-workspaces.md)
for backend details.
