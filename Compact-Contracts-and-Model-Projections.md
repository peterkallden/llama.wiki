# Compact Contracts and Model Projections

The model does not receive the complete host state. A canonical contract is
validated and then projected into a smaller model-facing representation:

```text
canonical host contract
  -> authority and schema validation
  -> compact projection
  -> model context
```

Examples include compact tool schemas, family indexes, tool notation, resource
handles, verified tool observations, memory/policy overlays and compact
working-state checkpoints. These projections are lossy by design but never
replace the canonical plan, observation, resource, binding or store data.

The model-facing view is an information boundary, not a permission boundary.
