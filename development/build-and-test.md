# Build and test

The agent verification model has four useful layers:

| Layer | Needs a model? | Typical command or location |
| --- | --- | --- |
| Core contracts | No | `ctest -L agent` and `tests/` |
| Runtime and protocol smokes | No | `pocs/agent/smoke/` |
| Sandbox backends | External runtime | `ctest -L sandbox-docker` or `sandbox-kubernetes` |
| End-to-end and multimodal flows | Yes or capability-gated | `scripts/test-qwen-*.sh`, multimodal smoke scripts |

Use the root CTest invocation to avoid accidentally omitting categories:

```bash
ctest --test-dir build-agent-linux \
  -L 'agent|sandbox-docker|sandbox-kubernetes' \
  --output-on-failure
```

Important options from `CMakeLists.txt` include:

- `LLAMA_AGENT_RUNTIME` — enables the bounded agent runtime.
- `LLAMA_MEMORY_COZO` and `LLAMA_PLAN_COZO` — optional Cozo stores.
- `LLAMA_AGENT_STORAGE_SQLITE` — optional SQLite storage profile.
- `LLAMA_AGENT_SANDBOX` — host sandbox backends.
- `LLAMA_AGENT_TOOLS_CLANG` — clang/clangd semantic tooling.
- `LLAMA_AGENT_BUILD_POCS` — agent smoke targets.

Build success is not test success. Record platform, commit, configuration,
test labels, skips and model availability in the assurance log.
