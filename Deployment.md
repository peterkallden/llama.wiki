# Deployment

For task-oriented starting points, use [Operating and Configuring
llama-agent](Operating-and-Configuring-llama-agent), [Provider Quick
Guide](Provider-Quick-Guide), and [Tuning and Troubleshooting](Tuning-and-Troubleshooting).

This page explains how to run `llama-agent` outside a source checkout. It
separates versioned releases from development artifacts because they have
different stability, configuration and support expectations.

## Choose a deployment path

| Use case | Recommended path | What it provides |
| --- | --- | --- |
| Versioned service on Linux | Release tarball, Debian package or release container | A reproducible agent build with recorded backend and build metadata |
| Versioned service on Windows | Release ZIP or MSI | Native Windows binaries for CPU, CUDA or Vulkan |
| Local development and integration testing | Source build or development package | Debugging, CTest, model-free smokes and package validation |
| Embedded Android application | Android example and its development CI artifact | One app-owned runtime with local GGUF or HTTPS generation, persistent SQLite/resource/research state; not a standalone daemon or release APK |
| Isolated tool execution | A configured Docker/Podman, Kubernetes or LXC backend | A tool-operation boundary, separate from where the daemon runs |

The agent can run embedded in another host or as a foreground daemon. For a
long-running service, the daemon is normally supervised by systemd, a
container runtime or another process supervisor. The daemon remains the
authority for configuration, authentication, capabilities and tool execution;
the web adapter and reverse proxy do not replace it.

Android is the current embedded-host example. Its application-owned
`AgentRuntimeService` is the embedded daemon profile and uses JNI rather than
installing or supervising the standalone daemon. See
[Android Integration](Android-Integration) for its build profile, capabilities
and deliberate exclusions.

## Versioned releases

Agent releases are produced by the `llama-agent-v*` release workflow and
published as GitHub Releases. The release workflow verifies the agent package
before publishing it and records the agent version, CI build, upstream
llama.cpp build, commit, backend and Cozo version in release metadata.

Available release forms are:

- **Linux archives** — CPU, CUDA and Vulkan `.tar.gz` packages.
- **Debian packages** — CPU, CUDA and Vulkan `.deb` packages. They install the
  daemon, clients, bootstrap helper, examples and a systemd unit; the unit is
  not enabled or started automatically.
- **Windows packages** — CPU, CUDA and Vulkan `.zip` and `.msi` packages for
  Windows x64. The Windows package includes the native PowerShell bootstrap
  helper and the installed agent, daemon, MCP and web binaries.
- **Release container images** — CPU, CUDA and Vulkan images in GitHub
  Container Registry. The CUDA driver and Vulkan device driver remain host
  responsibilities even when their user-space runtime is included in the
  image.

The CUDA Debian package declares the matching CUDA runtime dependency
(`cuda-cudart-13-4` in the reviewed source release configuration), but it cannot provide an
NVIDIA driver or GPU. Select the CUDA artifact only for hosts with a compatible
driver and device; CI's CUDA stub is a package/test accommodation, not evidence
of usable GPU inference.

Start from [Agent releases](https://github.com/peterkallden/llama/releases).
The authoritative agent distribution overview, artifact naming and backend
labels are maintained in
[`docs/agent/README.md`](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/README.md).
The package-generation details are in the
[agent release workflow](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/.github/workflows/agent-release.yml).

### Linux release installation

Use the Debian package when the target is a Debian/Ubuntu host and a systemd
unit is useful. Use the tarball when the installation root, supervisor or
filesystem layout is managed by the operator. In either case:

1. install one backend variant;
2. create `/etc/llama-agent/config.json` with the bootstrap helper or provide
   an explicit configuration;
3. place model files and persistent stores in operator-owned locations;
4. review the systemd/container identity and network exposure before starting
   the daemon.

The source package layout, package variants and service unit are visible in
[`debian`](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/debian), while
the operational configuration is described in
[Agent daemon usage](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-daemon-usage.md).

## Configuration bootstrap

The bootstrap helper creates a first daemon configuration from explicit model,
store, transport, authentication, tool-profile, sandbox and processor-policy
choices. It writes JSON; it does not start the daemon, create credentials or
make an unsafe backend available automatically. Treat the generated file as a
reviewable starting point and keep tokens, keys and provider secrets outside
the file when the deployment allows it.

The complete instructions and option behavior are in
[Agent daemon usage: Bootstrap a first configuration](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-daemon-usage.md#bootstrap-a-first-configuration).
The source helpers are:

- [Linux/macOS Bash helper](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/scripts/agent-config-bootstrap.sh)
- [Windows PowerShell helper](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/scripts/agent-config-bootstrap.ps1)

For external integrations, keep provider entries in a reviewed `tools.include_dir`
and use the provider bootstrap helper to create a single MCP or OpenAPI fragment
without placing a secret in JSON. The helper can create an OpenAPI fragment
from a local specification or discover one from a small fixed set of common
paths; discovery never follows redirects. Family descriptions belong in the
main configuration because one family can span providers. See [OpenAPI
Providers](OpenAPI-Providers) and the
[configuration-fragment guide](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-config-fragments.md).

Release packages install the helper with the agent binaries. On Debian/Ubuntu
it is installed under `/usr/sbin`; on Windows the package contains the
PowerShell helper under its `bin` directory. The Docker entrypoint uses the
same bootstrap concept to create `/etc/llama-agent/config.json` only when that
file is absent; an existing configuration is left unchanged. See
[Agent daemon usage: container persistence and model mounts](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-daemon-usage.md#container-persistence-and-model-mounts)
for the container-specific behavior.

### Windows release installation

Use the **MSI** when the installation should be registered with Windows. Use
the **ZIP** when the application should remain portable or be installed by an
automation system. The release workflow currently builds CPU, CUDA and Vulkan
Windows x64 variants; the exact CUDA/Vulkan toolkit versions are recorded in
the package manifest.

Windows is currently a native package and development path, not a systemd
deployment path. Start the daemon under the chosen Windows service/process
supervisor and keep its configuration, model paths, logs and persistent stores
outside the package directory. The Windows build and package prerequisites are
documented in [Agent Build](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-build.md),
and the packaging implementation is in the
[Windows release job](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/.github/workflows/agent-release.yml#L500).

## Development deployment

Development artifacts are produced by GitHub Actions for testing and are not
versioned GitHub Release assets. They include a Linux `.tar.gz` package, a
Debian/Ubuntu package and a Windows CPU ZIP/MSI. A CPU development container
image is published separately. These artifacts may be useful for integration
testing, but a release deployment should use a tagged release artifact or a
versioned release image.

The corresponding workflows are [development archive](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/.github/workflows/agent-package-archive.yml),
[Debian package](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/.github/workflows/agent-package-debian.yml),
[Windows package](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/.github/workflows/agent-package-windows.yml)
and [development container image](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/.github/workflows/agent-container-images.yml).

For a reproducible local development setup:

- configure and build with [Agent Build and Development Guide](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-build.md);
- use the Debug or RelWithDebInfo profile for diagnostics and contract tests;
- use `llama-agent-build-pack` to validate the install tree;
- use [Agent daemon: configuration and startup](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-daemon-usage.md)
  for bootstrap, foreground daemon, JSONL, MCP and readiness checks;
- use the [CI and Packaging](CI-and-Packaging) page to understand which
  workflow signal a development artifact represents.

The development container is intentionally different from the release image:
it includes development tools and a web example, uses a development
configuration, and may expose inbound MCP for local integration. Its default
published ports are loopback-only. Do not promote those defaults to a
network-facing deployment without replacing tokens, reviewing TLS and
applying the network policy described in [Network Security](Network-Security).

## Docker and Podman deployment

Use the agent-specific container definition and configuration, not the
generic llama.cpp Docker guide. The agent image is assembled from a verified
agent package and provides the daemon, optional web adapter and persistent
mount points:

- [`docker/agent/Dockerfile`](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docker/agent/Dockerfile)
  — release/development image construction;
- [`agent-config.docker.example.json`](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docker/agent/agent-config.docker.example.json)
  — release-oriented container configuration;
- [`agent-config.docker.dev.json`](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docker/agent/agent-config.docker.dev.json)
  — development configuration;
- [`entrypoint.sh`](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docker/agent/entrypoint.sh)
  — configuration bootstrap and process startup;
- [Agent container image workflow](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/.github/workflows/agent-container-images.yml)
  — how verified development and release packages become published images;
- [Agent daemon usage: container persistence and model mounts](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-daemon-usage.md#container-persistence-and-model-mounts)
  — image tags, run examples, ports, volumes and environment overrides.

The important persistent paths are:

| Container path | Contents | Deployment guidance |
| --- | --- | --- |
| `/models` | Generation and optional embedding models | Mount read-only where possible |
| `/etc/llama-agent` | Configuration and generated local credentials | Persist or bind-mount deliberately |
| `/var/lib/llama-agent/data` | Memory, plan, structured data and resource stores | Back up and protect as application state |
| `/var/log/llama-agent` | Daemon and adapter logs | Integrate with the host log policy |

Running the daemon in a container does not automatically sandbox a child tool
operation. Select and authorize the tool sandbox backend separately. See
[Sandbox and Execution](Sandbox-and-Execution) and
[Sandbox and Deployment](Sandbox-and-Deployment).

## GPU access in agent containers

Choose the matching CPU/CUDA/Vulkan image, expose the intended device and configure
generation offload. Device access and `runtime.n_gpu_layers` are independent requirements.
Examples from the checked-in release setup, with models mounted read-only:

```sh
docker run --rm --gpus all \
  -e LLAMA_AGENT_MODE=daemon -e LLAMA_AGENT_GPU_LAYERS=99 \
  -v "$PWD/models:/models:ro" \
  ghcr.io/peterkallden/llama/llama-agent:cuda13-amd64-latest
```

```sh
podman run --rm --device nvidia.com/gpu=all \
  -e LLAMA_AGENT_MODE=daemon -e LLAMA_AGENT_GPU_LAYERS=99 \
  -v "$PWD/models:/models:ro" \
  ghcr.io/peterkallden/llama/llama-agent:cuda13-amd64-latest
```

CUDA needs a compatible host driver and configured NVIDIA container runtime/toolkit;
Podman's example uses CDI. Add deployment-specific config, data mounts and networking.
These are floating image tags; choose a versioned artifact for a reproducible installation.
For Intel/AMD Vulkan, expose the intended `/dev/dri/renderD*` node and its numeric group
so the container user can open it. Mesa Vulkan drivers in the image do not establish
NVIDIA Vulkan support, which also needs the appropriate NVIDIA ICD/driver libraries.

`LLAMA_AGENT_GPU_LAYERS` applies only when the release entrypoint creates a missing config.
For existing/mounted configs set `runtime.n_gpu_layers` in the file; development images
also have their own copied first-start config. Default is zero, and this project's bootstrap
uses non-negative `99` as the full-offload request convention. Inspect actual startup and
model execution on the intended device before claiming GPU use. See the [complete GPU
container guide](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/README.md#gpu-access-in-release-containers).

## Optional adaptation worker deployment

The offline adaptation worker is packaged with the agent runtime, but it is not
started by the daemon, systemd unit or container entrypoint. Run it as a
separate, trusted service or one-shot job with its own queue mount, GPU/CPU,
disk and environment policy. This keeps inference capacity and conversation
state separate from training work.

The packaged worker can safely exercise the queue with `fake-sft` alone. To
enable the reference QLoRA-SFT path, an operator must provide a compatible
CUDA/PyTorch Python environment and local Hugging Face checkpoint directories.
The package does not install those heavy dependencies or download a model.
See [Training model adapters](Training-Model-Adapters) for the required
artifacts, worker configuration and promotion sequence.

## Before starting any deployment

- Choose the artifact and backend explicitly; do not rely on a builder's
  auto-detected GPU toolchain for a release.
- Provide the model path, optional embedding model, configuration path and
  persistent store locations.
- Decide which of the daemon JSONL, inbound MCP and HTTP/SSE surfaces should
  be reachable. Bind them to the smallest appropriate interface.
- Keep credentials, MCP tokens and TLS keys outside images, packages and
  source control.
- Check that the selected tool profile, network policy, confirmation policy and
  sandbox backend match the intended trust boundary.
- Establish log retention, readiness checks, graceful shutdown, backup and
  rollback procedures before exposing the service to users.

## Runtime boundary

```mermaid
flowchart LR
    A[Release or development artifact] --> B[Supervisor or container runtime]
    B --> C[llama-agent daemon]
    U[Client or reverse proxy] --> C
    C --> M[Model files]
    C --> S[Persistent stores and resources]
    C --> X[Authorized sandbox, MCP provider or OpenAPI endpoint]
    C --> L[Logs and readiness status]
```

The daemon owns the agent semantics and security boundary. A supervisor owns
process lifetime, while a reverse proxy may own TLS and external routing. A
container boundary and a tool-operation sandbox are separate choices and
should be documented separately.

## Startup and upgrade expectations

Start with configuration, model paths, persistent storage and secrets mounted
or supplied through the host's approved mechanism. Wait for daemon readiness
before routing work. On shutdown, stop new work, allow bounded cancellation or
completion, flush intended durable state and retain only the configured data
and logs.

Treat upgrades and rollbacks as storage-compatibility operations as well as
binary replacement. Review [Schema Evolution and Migrations](Schema-Evolution-and-Migrations)
before changing a deployment that contains memory, plan, structured data or
resource metadata.

## Related documentation

- [Agent documentation](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/docs/agent)
- [Agent Build and Development Guide](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-build.md)
- [Agent daemon: configuration and startup](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-daemon-usage.md)
- [CI and Packaging](CI-and-Packaging)
- [Sandbox and Deployment](Sandbox-and-Deployment)
- [Network Security](Network-Security)
- [Security Model](Security-Model)
