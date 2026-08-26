# Structured Generation and Repair

Structured model output crosses a validation boundary before it can affect a
plan, reflection decision, memory candidate or tool dispatch.

```text
generate -> validate -> accept
                 |
              reject
                 v
        one bounded regeneration
```

Planner, reflection and memory-learning paths share bounded retry mechanics,
but keep their own schemas and policy. The first invalid or truncated payload
is never concatenated with the retry and cannot partially execute. Cancellation
and backend failures do not consume a repair attempt.

Tool-enabled and structured chat output require structural repair/checkpoint
semantics; plain text may use the bounded continuation path.
