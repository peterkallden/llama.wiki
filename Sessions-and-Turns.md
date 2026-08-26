# Sessions and Turns

```text
project / namespace
        |
     session
     /  |  \
  turn turn turn
```

A session is a live runtime and conversation lane. A turn is one bounded unit
of work:

```text
input                 runtime                 output
text + resources  ->  reasoning + tools  ->  response + artifacts + events
```

The host owns session lifetime and identity. The lane driver owns active-turn
and pending-operation state; one session normally serializes its turns while
different sessions may progress independently when inference capacity exists.

Cancellation, deadlines, reset and close are lifecycle operations, not special
transport behavior. A continuation checkpoint resumes the same turn with
bounded working state, plan/resource provenance and the original cancellation
identity. It is not a second plan or a memory record.

The longer-lived identities are intentionally distinct: namespace is an
authority boundary, project is shared work context, session is a live lane and
turn is a bounded operation.
