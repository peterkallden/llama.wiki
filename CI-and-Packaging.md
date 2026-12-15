# CI and Packaging

The workflows separate confidence signals by dependency and cost:

- Linux agent verification;
- Android example/native verification;
- sanitizer analysis;
- development archive and Debian/Ubuntu packages;
- Windows packages;
- tagged release packages and container images.

The `agent` CTest label covers deterministic contracts and model-free runtime,
protocol, resource and data smokes. Sandbox labels require external runtimes;
model-backed and multimodal scripts are separate evidence. Packaging should
consume a verified build and record backend, platform, commit and toolchain
metadata.

See the repository's [Agent Build guide](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-build.md)
and [workflow definitions](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/.github/workflows)
for exact commands.

## Verified-source handoff

The development archive now waits for Linux and sanitizer verification of the
same feature commit and publishes an `agent-development-source` metadata
artifact with branch, commit and verification run IDs. Debian, Windows and
development container jobs validate those records and check out that exact
commit. The archive workflow's default-branch `head_sha` is not the identity
of the packaged feature source.

Manual Debian/Windows builds therefore take a successful archive's
`package_run_id`. Older archives without source metadata must be recreated.
The chain also needs its workflow definitions and helper on the default branch.
This ties verification to package input; it does not establish model quality.

The agent package also includes the adaptation worker/admin and reference
SFT/DPO helper scripts. Python/CUDA training dependencies are operator-supplied.
See the [current build guide](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-build.md).

## Runtime packaging and verification scope

Current source release packaging uses CUDA 13.4 and `cuda-cudart-13-4` for its Debian
CUDA variant; short artifact labels remain `cuda13`. Exact backend versions belong in
each package's manifest. Debian and Windows manifests now have backend-qualified names
so collecting CPU/CUDA/Vulkan artifacts cannot overwrite one variant's provenance.
Build prerequisites include XML and cmark-gfm extensions; Windows provisioning and
portable test/link corrections in this span are source changes, not a new CI pass record.

The development archive now retains the exact Cozo runtime library name recorded by the
linker as well as the stable alias; the library may lack a SONAME. The dev image includes
the XML runtime dependency and a compatible installed documentation path for examples.
The installed cmark CLI is built with the agent pack. Android native libraries are packaged
without compression, with explicit runtime/model-selection and link dependencies.

Linux and sanitizer jobs now allow 120 minutes and their agent CTests up to 1800 seconds;
the cold-build Android emulator job allows 90 minutes. These are verification budgets,
not changed inference/tool deadlines or evidence that the current CI run passed. Sanitizer
and failure-contract corrections in this span require their actual run records for pass claims.
