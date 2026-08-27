# Logging and Tracing

Operational evidence should include request, session, turn, operation and
event identifiers, counts, timings, bounded summaries and failure codes.

It should not include secrets, raw credentials, unrestricted resource data,
large tool results or entire prompts by default. Trace detail should be
configurable and redaction must happen before logs cross a host or protocol
boundary. Event history is bounded observability, not the source of truth for
session, plan, memory or resource state.

## How to use operational evidence

Correlate a user-visible outcome through request, session, turn and operation
identities. Record the resolved profile, bounded timings, queue state, selected
backend and typed failure code where this is permitted. This is enough to
explain why a turn was delayed, cancelled, denied or failed without retaining a
full prompt, secret or provider payload.

When deeper tracing is enabled, keep the detail host-scoped and bounded. A
trace is diagnostic evidence, not an alternate persistence layer or a way for a
client to read data outside its normal authority.
