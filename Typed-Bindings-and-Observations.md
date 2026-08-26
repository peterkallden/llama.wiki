# Typed Bindings and Observations

Plan steps communicate through validated observations rather than copied model
text.

```text
completed step observation
  -> typed output field
  -> canonical binding
  -> next step argument
```

The model may use `$previous.field` or a bounded semantic alias such as
`$budget.dataset`. The host canonicalizes that notation to a source step and
JSON pointer, validates the typed result and materializes the authoritative
handle only after the source step completes.

Canonical observations remain available to host bindings, evidence and
persistence. The model receives a separate bounded verified-observation view;
raw tool payloads are not dumped into the ordinary plan context.
