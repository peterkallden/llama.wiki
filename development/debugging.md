# Debugging and diagnostics

Start with the smallest deterministic surface:

1. Reproduce with a focused `pocs/agent/smoke` executable or CTest label.
2. Check daemon readiness and the resolved tool profile before debugging a turn.
3. Retain daemon logs and traces when running beta or model-backed scripts.
4. Only then add a model, sandbox backend or remote MCP provider.

Useful areas are `tools/agent/diagnostics/`, runtime tracing options described
in [`agent-runtime.md`](https://github.com/peterkallden/llama/blob/master/docs/agent/agent-runtime.md), and the troubleshooting
section of [`agent-build.md`](https://github.com/peterkallden/llama/blob/master/docs/agent/agent-build.md).

Common causes of misleading failures include missing Cozo libraries, a Docker
daemon that is unavailable, missing clang/clangd, an absent model path, and a
daemon that is listening before it has reached readiness.
