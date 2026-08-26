# Development

## Guides

- [Getting started](getting-started.md)
- [Repository structure](repository-structure.md)
- [Build and test](build-and-test.md)
- [Adding tools, hosts and transports](extending.md)
- [Debugging and diagnostics](debugging.md)

## Development principles

1. Keep agent semantics in the common runtime.
2. Keep OS integration, credentials, lifecycle and authority in the host.
3. Make contracts explicit and bounded at every boundary.
4. Prefer deterministic model-free tests for contracts and protocol behavior.
5. Treat model-backed, sandbox and long-running tests as separate evidence.

The detailed reproducible commands live in [`docs/agent/agent-build.md`](https://github.com/peterkallden/llama/blob/master/docs/agent/agent-build.md).
