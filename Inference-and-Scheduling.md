# Inference and Scheduling

Logical agent concurrency and model inference capacity are separate concerns.

```text
transport adapters
       |
bounded command queue
       |
session dispatcher / lanes
       |
inference admission gate
       |
model/context execution
```

The same session normally serializes turns. Different sessions can progress in
parallel when capacity exists. The inference gate independently bounds active
model work, queues named waiters and preserves priority-aware FIFO ordering
with bounded aging. Cancellation and deadlines apply to queued and active
operations through request, turn and session identity.

The current design keeps backend slot and batch scheduling behind the inference
adapter. A future lane-aware worker pool must preserve the same ownership and
event contracts rather than move agent semantics into transports.
