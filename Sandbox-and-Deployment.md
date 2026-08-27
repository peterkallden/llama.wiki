# Sandbox and deployment

The project supports local execution plus Docker/Podman, Kubernetes and
optional LXC sandbox backends. Backend selection is host-owned and capability
checked; a missing or incompatible required backend fails closed rather than
silently granting equivalent host access.

Local execution is not an isolation backend. It is an explicit host-process
choice for trusted tools and processors; it has timeout and output bounds but
not the filesystem, network or resource isolation of the container backends.
See [Sandbox and Execution](Sandbox-and-Execution) for the capability matrix
and processor placement policies.

For containers, persist only the intended model, configuration, data and log
mounts. The packaged image uses `/models`, `/etc/llama-agent`,
`/var/lib/llama-agent/data` and `/var/log/llama-agent` as documented mounts.

Read [`Agent Sandbox Workspaces`](https://github.com/peterkallden/llama/blob/master/docs/agent/agent-sandbox-workspaces.md) and
the daemon deployment section before exposing a daemon to a network.

## What a sandbox boundary means

The runtime asks for a semantic operation with declared inputs, workspace and
limits. The host selects a compatible backend and creates an operation-scoped
workspace with separate source, writable and artifact areas. The backend may
return authorized artifacts, but it must not turn a missing sandbox into an
equivalent unrestricted host process.

Container deployment is separate from sandboxing. Running the daemon in a
container can constrain the service itself; a sandbox constrains a particular
tool operation. A deployment may use either, both or neither, but its policy
must state which boundary is expected to protect which workload.

## Backend operations and fit

Docker/Podman is the practical default when one host needs isolated document
processors or workspace tools. Pin worker images, keep the network disabled
unless a future backend explicitly supports a narrower permitted scope, and
mount only operation workspaces. The daemon image and a worker image are not
automatically interchangeable: the worker image should contain only the tools
needed for its execution class.

Kubernetes adds workload scheduling and PVC-backed staging. It is appropriate
when the service already runs in a cluster, but it introduces service-account,
storage-class, cleanup and staging-pod responsibilities. The current Job path
supports CPU and memory limits but not a portable per-pod process-count limit.

LXC/Incus fits installations with existing operator-managed container profiles.
Its network profile must be explicitly configured and declared with the scope
it enforces; an arbitrary profile name is not evidence of isolation. Preserve
the default cleanup behavior unless the retention policy deliberately requires
otherwise.

No generic sandbox backend is the normal default for a new local installation.
That is safe only when sandbox-required tools are absent from the effective
profile and any local processors are deliberately trusted. It is not an
appropriate substitute for a sandboxed profile on a network-facing daemon.

## Source home

- [Sandbox host configuration](https://github.com/peterkallden/llama/blob/master/common/agent/sandbox/sandbox-host-config.h)
- [Bootstrap configuration choices](https://github.com/peterkallden/llama/blob/master/scripts/agent-config-bootstrap.sh)
- [Sandbox workspace design](https://github.com/peterkallden/llama/blob/master/docs/agent/agent-sandbox-workspaces.md)
