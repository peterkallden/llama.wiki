# Roadmap

This is a living summary of work explicitly identified by the current design
and assurance documents. It is not a promise of release dates.

- [Current State](Current-State)
- [Near Term](Near-Term)

## Current maturity

- Runtime, thinking modes, tools, sessions, persistence, resources, daemon and
  MCP have substantial contract and smoke coverage.
- Packaging exists for development and selected Linux/Windows backend variants.
- Android and web are integration examples, not equivalent release surfaces.
- The beta assurance decision remains conditional for the recorded scope.

## Next work

- Complete broader Linux and model-backed Qwen/Nomic verification.
- Expand Docker, OCR, cache-reuse and multimodal coverage.
- Continue typed normalization and broader MCP capability parity.
- Evolve lane-aware global inference scheduling after the current bounded slices.
- Advance semantic project indexing and operation-manager integration.
- Add fuller checkpoint/compaction coverage and long-running stability tests.

## Explicit non-goals for the first slices

Do not infer from the roadmap that the project already promises unrestricted
multi-tenant execution, arbitrary continuation, universal processor support or
a separate web runtime. The detailed plan and limitations are recorded in
[`agent-runtime.md`](https://github.com/peterkallden/llama/blob/master/docs/agent/agent-runtime.md) and
[`agent-remote-mcp-scheduler-plan.md`](https://github.com/peterkallden/llama/blob/master/docs/agent/agent-remote-mcp-scheduler-plan.md).

## Updating this page

Move an item only when code and verification evidence support the new status.
Keep historical test results in the assurance log rather than replacing them
with a single current checkbox.
