# Research and Evidence

Research is a bounded evidence-acquisition loop, not a special MCP tool and
not a second planning or persistence system.

```mermaid
flowchart LR
    A[Knowledge gap] --> B[Research task]
    B --> C[Source]
    C --> D[Evidence]
    D --> E[Comparison]
    E --> F[Synthesis]
    F --> G[Verification]
```

The outer plan owns the objective and eventual interpretation. The ephemeral
research workspace owns gaps, task ordering, sources, evidence, coverage and
bounded synthesis context. The controller selects host-approved acquisition
tools; answer verification may reopen the same workspace once when evidence is
insufficient. Sources preserve resource, memory and provenance references.

## How an answer becomes grounded

Research begins with a declared knowledge gap in the active plan. The
controller chooses an already authorized acquisition tool, records the source
and its scope, extracts bounded evidence, compares evidence where needed, and
asks the verifier whether the answer is adequately supported. If support is
insufficient, the same bounded workspace may reopen one gap; it does not create
an unrelated background research process.

A source, tool result or model summary is not automatically verified evidence.
The runtime keeps provenance and confidence separate so a later answer can say
what it knows, what it inferred and what remains uncertain.

## Source home

- [Research contracts, controller and verifier](https://github.com/peterkallden/llama/tree/master/common/agent/thinking/research)
- [Research thinking phase](https://github.com/peterkallden/llama/tree/master/common/agent/thinking/phases)
- [Resource processing boundary](https://github.com/peterkallden/llama/tree/master/tools/agent/resource)
