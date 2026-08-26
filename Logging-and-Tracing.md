# Logging and Tracing

Operational evidence should include request, session, turn, operation and
event identifiers, counts, timings, bounded summaries and failure codes.

It should not include secrets, raw credentials, unrestricted resource data,
large tool results or entire prompts by default. Trace detail should be
configurable and redaction must happen before logs cross a host or protocol
boundary. Event history is bounded observability, not the source of truth for
session, plan, memory or resource state.
