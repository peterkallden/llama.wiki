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

See the repository's [Agent Build guide](https://github.com/peterkallden/llama/blob/master/docs/agent/agent-build.md)
and [workflow definitions](https://github.com/peterkallden/llama/tree/master/.github/workflows)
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
