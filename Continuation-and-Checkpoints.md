# Continuation and Checkpoints

A continuation remains inside the same accepted turn and session lane:

```text
bounded inference slice
  -> limit or context-pressure boundary
  -> compact working-state projection
  -> same plan and turn resume
  -> terminal result or bounded checkpoint
```

The checkpoint carries turn and plan identity, plan revision, active step or
next action, sequence, reason and bounded resource/chunk references. A changed
plan revision cannot silently resume stale work. `max_continuations` limits
automatic slices; exhaustion returns an incomplete result rather than claiming
success.

Cancellation and deadlines are checked before the next slice. Continuation is
not a new queue item, second plan, memory record or parallel cancellation
mechanism.
