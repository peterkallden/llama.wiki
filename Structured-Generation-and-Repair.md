# Structured Generation and Repair

Structured model output crosses a validation boundary before it can affect a
plan, reflection decision, memory candidate or tool dispatch.

```mermaid
flowchart LR
    A[Generate] --> B[Validate]
    B -->|valid| C[Accept]
    B -->|invalid| D[One bounded regeneration]
    D --> B
```

Planner, reflection and memory-learning paths share bounded retry mechanics,
but keep their own schemas and policy. The first invalid or truncated payload
is never concatenated with the retry and cannot partially execute. Cancellation
and backend failures do not consume a repair attempt.

Tool-enabled and structured chat output require structural repair/checkpoint
semantics; plain text may use the bounded continuation path.

## Source home

- [Structured regeneration contract](https://github.com/peterkallden/llama/blob/master/common/agent/structured-regeneration.h)
- [Reflection and structured phase output](https://github.com/peterkallden/llama/tree/master/common/agent/thinking)
- [Runtime execution and repair integration](https://github.com/peterkallden/llama/tree/master/tools/agent/runtime)
