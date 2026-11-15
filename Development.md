# Development

## Guides

- [Getting started](Getting-Started)
- [Repository structure](Repository-Structure)
- [Build and test](Build-and-Test)
- [Development environment](Development-Environment)
- [Development methods](Development-Methods)
- [Source code analysis](Source-Code-Analysis)
- [Adding tools, hosts and transports](Extending)
- [Debugging and diagnostics](Debugging)
- [CI and packaging](CI-and-Packaging)

## Development principles

1. Keep agent semantics in the common runtime.
2. Keep OS integration, credentials, lifecycle and authority in the host.
3. Make contracts explicit and bounded at every boundary.
4. Prefer deterministic model-free tests for contracts and protocol behavior.
5. Treat model-backed, sandbox and long-running tests as separate evidence.

The detailed reproducible commands live in [`docs/agent/agent-build.md`](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-build.md).
