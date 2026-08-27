# Sandbox and execution

Execution is selected by host policy, not by a model or client. The important
distinction is between a local process and a sandboxed operation: both can run
a command, but only a sandbox backend is expected to enforce an isolation
boundary.

```mermaid
flowchart TD
    A["Semantic operation or resource processor"] --> B["Host policy and execution class"]
    B --> C{"Local or sandbox required?"}
    C -->|"Local"| D["Host process with timeout and output bounds"]
    C -->|"Sandbox"| E{"Configured backend"}
    E --> F["Docker or Podman"]
    E --> G["Kubernetes Job"]
    E --> H["LXC or Incus"]
    E --> I["No backend: typed unavailable result"]
    D --> J["Bounded result or artifact"]
    F --> J
    G --> J
    H --> J
```

The common contract carries an operation class, command, workspace, resource
references, timeouts, output limits, filesystem scope, network scope and
artifact policy. A backend advertises which of those constraints it can
actually enforce. A request requiring an unsupported constraint must fail
closed.

## Local execution is not a sandbox

Local execution is useful for trusted development tools and well-understood
processors installed by the operator. It runs a declared executable as the
host user, with inherited environment and normal host process lookup. The
current local runtime enforces a timeout and bounds captured output, but does
not provide process isolation, CPU or memory limits, filesystem isolation or
network isolation.

This is deliberately different from `sandbox.backend: none`. That setting
does not grant an unrestricted fallback for general sandbox tool calls; it
returns a typed `backend_unavailable` result. Resource processors can still be
configured for local execution through their own explicit policy. The absence
of a sandbox therefore means “unavailable where a sandbox is required,” not
“quietly execute the same request on the host.”

Use local execution only when the host, executable, input class and workspace
are trusted enough for that authority. An uploaded PDF, OCR job or arbitrary
workspace command is normally a poor candidate for an implicit host process.

## Backend capability and trade-off matrix

| Placement | Enforced boundary today | Strengths | Main trade-offs |
| --- | --- | --- | --- |
| Local process | Timeout and output-size bound. | Fastest path; no container or cluster setup; useful for trusted local tooling. | No isolation from the daemon host. A processor can use the host user's network, environment and accessible files. |
| Docker/Podman | Process isolation; read-only root; controlled source/writable/artifact mounts; network `none`; CPU, memory and process limits; artifact collection. | Best general local production/development sandbox profile. Clear image and mount boundary. | Requires a maintained image and a working container daemon; current implementation supports only network `none`. |
| Kubernetes | Job isolation; operation-scoped workspace paths in PVCs; read-only/workspace/artifact mounts; network `none`; CPU and memory limits; artifact collection. | Suitable when workloads, storage and lifecycle belong in a cluster. | Highest setup and staging overhead. The current portable Job path has no per-pod process-count limit. |
| LXC/Incus | Container isolation; controlled mounts; CPU, memory and process limits; operator-declared network profile; artifact collection. | Good fit for an environment already managed through LXC/Incus profiles. | Requires explicit operator-managed profile and image lifecycle. The profile declaration, not its name, is the security claim. |
| No configured sandbox | No execution; typed backend-unavailable failure. | Safe default for installations that do not need sandboxed tools. | Sandbox-required tools are unavailable until an operator configures a backend. |

The Docker and Kubernetes implementations currently support only network
`none`. LXC makes network scope depend on an explicit operator-declared
profile. The contract names more permissive network scopes, but they should
not be configured as though they work until a backend explicitly advertises and
enforces them.

## Processor placement policies

Document and media processors use an additional host policy because they can
be either safe local conveniences or high-risk parsers. Each processor may be
configured as:

| Policy | Selection rule |
| --- | --- |
| `local_required` | Run locally or remain unavailable. Never substitute a sandbox. |
| `local_preferred` | Run locally when available; otherwise use the configured sandbox. |
| `sandbox_preferred` | Use the configured sandbox when available; otherwise use local execution. |
| `sandbox_required` | Run in the configured sandbox or remain unavailable. Never fall back to local execution. |

Preferred modes are convenience policies, not security guarantees. Use a
required mode when the placement itself matters. In particular,
`sandbox_required` is the appropriate policy for a processor whose input or
execution surface must not receive host authority.

## Recommended profiles

The project defaults to no generic sandbox backend. This keeps a new local
installation predictable and prevents an accidental host-process fallback.
The build may contain sandbox implementations without enabling any of them at
runtime.

For a trusted single-user development machine, use `sandbox.backend: none` and
enable only explicitly needed `local_preferred` or `local_required` processors.
Keep commands, workspace roots and processor binaries under operator control.

For a daemon that accepts untrusted files, broader workspace operations or
network clients, prefer Docker/Podman with `network: none`, read-only source
mounts and an explicit artifact or workspace write scope. Mark PDF rendering,
OCR and comparable parser/execution paths `sandbox_required` where their local
fallback would be unacceptable.

Use Kubernetes when workload placement, PVC retention and cluster policy are
part of the deployment model. Use LXC/Incus when its operator-managed profiles
are already the platform boundary. Neither is automatically safer merely
because it is more complex: image provenance, mount policy, cleanup, secrets
and network policy remain host responsibilities.

## Workspaces, resources and artifacts

Before sandbox execution, the host creates an operation-scoped workspace with
separate source, writable and artifact directories. Authorized resource inputs
are materialized there through the resource store. The backend receives only
the prepared directories and produces bounded artifacts; it does not receive a
general resource-store credential or arbitrary host path.

Running the daemon itself in a container is a separate boundary from sandboxing
one tool operation. A deployment can use either, both or neither. The service
container protects the daemon process; the operation sandbox protects a
particular subprocess or processor.

See [Sandbox and Deployment](Sandbox-and-Deployment) for backend operations,
[Resources and Artifacts](Resources-and-Artifacts) for resource authority, and
[Configuration and Capabilities](Configuration-and-Capabilities) for the
effective host view.

## Source home

- [Portable sandbox contract and capability checks](https://github.com/peterkallden/llama/blob/master/common/agent/sandbox/sandbox-contract.h)
- [Host policy and unavailable-backend behavior](https://github.com/peterkallden/llama/tree/master/common/agent/sandbox)
- [Docker runtime](https://github.com/peterkallden/llama/blob/master/common/agent/sandbox/sandbox-docker-runtime.cpp)
- [Kubernetes runtime](https://github.com/peterkallden/llama/blob/master/common/agent/sandbox/sandbox-kubernetes-runtime.cpp)
- [LXC runtime](https://github.com/peterkallden/llama/blob/master/common/agent/sandbox/sandbox-lxc-runtime.cpp)
- [Processor placement resolver](https://github.com/peterkallden/llama/blob/master/tools/agent/resource/dispatch/agent-resource-processor-dispatch.h)
- [Host sandbox assembly](https://github.com/peterkallden/llama/blob/master/tools/agent/host/agent-sandbox-assembly.cpp)
- [Example host configuration](https://github.com/peterkallden/llama/blob/master/docs/examples/agent-config.example.json)
