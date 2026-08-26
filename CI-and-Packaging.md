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
