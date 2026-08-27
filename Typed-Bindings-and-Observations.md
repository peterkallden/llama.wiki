# Typed Bindings and Observations

Plan steps communicate through validated observations rather than copied model
text.

```mermaid
flowchart LR
    A[Completed step observation] --> B[Typed output field]
    B --> C[Canonical binding]
    C --> D[Next step argument]
```

The model may use `$previous.field` or a bounded semantic alias such as
`$budget.dataset`. The host canonicalizes that notation to a source step and
JSON pointer, validates the typed result and materializes the authoritative
handle only after the source step completes.

Canonical observations remain available to host bindings, evidence and
persistence. The model receives a separate bounded verified-observation view;
raw tool payloads are not dumped into the ordinary plan context.

## Source home

- [Plan bindings and contracts](https://github.com/peterkallden/llama/tree/master/common/plan)
- [Tool result and runtime contracts](https://github.com/peterkallden/llama/tree/master/common/agent/tooling/contracts)
- [Adapter bindings](https://github.com/peterkallden/llama/blob/master/common/agent/tooling/adapters/adapter-bindings.h)
