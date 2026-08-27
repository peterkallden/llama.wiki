# Request Delivery and Retries

The daemon and its adapters use request identities to correlate commands,
events and terminal results. A `request_id` is carried through the JSONL,
daemon and web paths, and cancellation can target a request or turn.

## What does a request ID mean?

`request_id` identifies one submitted request and lets a client associate its
events and final result. It is not currently a durable idempotency key. The
runtime does not expose a persistent result ledger that would allow a request
to be safely submitted again after a connection failure.

## What happens on retry?

Until an explicit idempotency contract is added, a client must assume that
resubmitting a request can create a new execution. This matters for tool calls,
resource writes and other operations with side effects. A client should retain
the original request identity, observe status where possible, and use
operation-specific reconciliation before issuing a second side-effecting
request.

Cancellation is different from retry. A cancel request addresses an existing
request or turn; it does not silently replace it with a new request. The
terminal result and cancellation state remain part of the original execution.

## What can clients rely on?

- Events and the terminal result carry the request and turn identities needed
  for correlation.
- An accepted request has a bounded lifecycle and eventually produces a
  terminal result, cancellation result or failure result when the host remains
  available.
- A transport reconnect does not imply replay. The HTTP/SSE adapter currently
  does not resume missed events from `Last-Event-ID`.
- A request ID should not be used to infer that a side effect was performed
  exactly once.

## Remaining design decision

The project still needs to choose and document a formal delivery guarantee:
at-most-once, at-least-once with deduplication, or an explicit per-operation
policy. That choice must cover duplicate requests, reconnects, tool side
effects, resource uploads and client-visible terminal results.

Related pages: [JSONL Protocol and Daemon API](JSONL-Protocol-and-Daemon-API),
[Protocols and Events](Protocols-and-Events), and [HTTP/SSE API](HTTP-SSE-API).

## Source home

- [Transport-neutral JSONL request and result contract](https://github.com/peterkallden/llama/blob/master/common/agent/protocol/agent-jsonl.h)
- [Daemon command dispatch](https://github.com/peterkallden/llama/blob/master/tools/agent/daemon/agent-daemon-dispatcher.h)
- [Web request adapter](https://github.com/peterkallden/llama/tree/master/tools/agent/web)
