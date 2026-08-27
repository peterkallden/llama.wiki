# Event Delivery and Backpressure

Events are the live description of runtime progress. They are delivered through
a host-owned transport boundary rather than by calling UI or language-runtime
callbacks directly from inference and tool worker threads.

## How are events delivered?

The common event queue is thread-safe and FIFO. A producer can enqueue a typed
event, while a client or host adapter can poll it or wait for one with a
timeout. Closing the queue wakes waiting consumers and rejects later events.
The terminal result remains separate from the live event stream.

This separation lets JNI, JSONL and SSE consumers use the same event semantics
without making worker threads depend on the lifetime of a particular UI or
network connection.

## What happens when a consumer is slow?

The common queue currently has no internal maximum size or drop policy: events
remain queued until consumed or the queue is closed. This preserves event order,
but it also means that a slow or disconnected consumer must be handled by the
owning host or transport. A client must not assume that an unbounded live
connection is safe for arbitrary workloads.

The HTTP/SSE adapter does not currently provide replay after reconnect. A
reconnected client therefore needs a fresh status or operation view rather than
assuming that missed progress events will be retransmitted.

## Which events are important?

Progress and diagnostic events may be compacted or summarized by a future
transport policy, but terminal events, failure information and state-changing
events must remain observable through the terminal result or an authoritative
state query. Transports must not invent different meanings for the same event
type.

## Remaining design decisions

The project still needs an explicit backpressure contract for long-running or
remote consumers. It should define queue limits, whether producers block,
whether progress events may be coalesced, which events are lossless, and how a
slow consumer is disconnected. The policy should also define overflow
visibility so clients can tell the difference between no event and a dropped
event.

Related pages: [Protocols and Events](Protocols-and-Events), [Continuation and Checkpoints](Continuation-and-Checkpoints), and [HTTP/SSE API](HTTP-SSE-API).

## Source home

- [Portable event contract](https://github.com/peterkallden/llama/blob/master/common/agent/contracts/agent-events.h)
- [Thread-safe event queue](https://github.com/peterkallden/llama/blob/master/common/agent/runtime/agent-event-queue.h)
- [Daemon event lifecycle](https://github.com/peterkallden/llama/blob/master/tools/agent/daemon/agent-daemon-events.h)
