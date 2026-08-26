# Runtime Phases and Drivers

The runtime separates orchestration from mode-specific work. The turn driver
owns the bounded operation and its lifecycle; host assembly supplies inference,
stores, tools, policy and execution control; thinking phases implement the
mode-specific reflection or research behavior.

```text
accepted turn
  -> mode resolution
  -> plan/context preparation
  -> inference and tool execution
  -> reflection/research phase
  -> answer review
  -> terminal result or continuation checkpoint
```

Phases share one turn, session lane, cancellation identity and event model.
They must not create parallel runtimes, queues or persistence models.
