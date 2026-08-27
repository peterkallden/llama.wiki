# Compact Contracts and Model Projections

The model does not receive the complete host state. A canonical contract is
validated and then projected into a smaller model-facing representation:

```mermaid
flowchart LR
    A[Canonical host contract] --> B[Authority and schema validation]
    B --> C[Compact projection]
    C --> D[Model context]
```

Examples include compact tool schemas, family indexes, tool notation, resource
handles, verified tool observations, memory/policy overlays and compact
working-state checkpoints. These projections are lossy by design but never
replace the canonical plan, observation, resource, binding or store data.

The model-facing view is an information boundary, not a permission boundary.

## Source home

- [Tool catalog and model projection](https://github.com/peterkallden/llama/tree/master/common/agent/tooling/catalog)
- [Compact tool schemas](https://github.com/peterkallden/llama/tree/master/common/agent/tooling/schema)
- [Runtime context and working-state contracts](https://github.com/peterkallden/llama/tree/master/common/agent)
