# JSONL Protocol and Daemon API

This is the developer-facing wire reference for the daemon control plane. The
daemon reads one JSON object per line and writes JSON messages one line at a
time. stdout is reserved for protocol data; diagnostics go to stderr.

The same protocol is used over foreground stdio, TCP and Unix sockets. The
transport changes connection and authentication, not command semantics.

## Connection sequence

```text
start or connect
      ↓
ready response
      ↓
status request
      ↓
wait for operational readiness
      ↓
send commands / receive events
      ↓
drain or shutdown
```

The first daemon response is a `ready` event. It confirms protocol
availability, not necessarily that the model, stores or tools are ready. Use
`status` and inspect `ready`, `accepting_commands` and `readiness` before
sending work.

## Framing and message types

Every non-empty line must be one JSON object. A response is newline-delimited
and flushed after writing. Clients should ignore blank lines and reject
non-object JSON lines.

The two important message types are:

| Message | Meaning |
| --- | --- |
| `message_type: "event"` | Lifecycle/event delivery; may arrive before the terminal result. |
| `message_type: "response"` | Terminal result for a command or turn. |

Some command-result paths also carry a bounded `events` array and
`daemon_event_count`. Clients should process the explicit event channel and
terminal response independently; events are not the source of truth for stored
state.

## Ready handshake

```json
{
  "ok": true,
  "event": "ready",
  "default_mode": "chat",
  "protocol_version": 1,
  "capabilities": ["...", "..."]
}
```

The client should check `protocol_version`, record the advertised capabilities
and then call `status` for operational readiness.

## Common identities

Use stable identifiers when a command participates in a turn or scope:

| Field | Purpose |
| --- | --- |
| `request_id` | Identity of an accepted command/turn request. |
| `namespace_id` | Authority or tenant boundary. |
| `project_id` | Longer-lived shared work context. |
| `session_id` | Live conversation/runtime lane. |
| `turn_id` | One bounded unit of agent work. |
| `operation_id` | Async tool or pending operation identity. |

Authenticated TCP callers receive namespace/project binding from host policy;
sending different values does not widen that authority.

## Core requests

| Command | Purpose |
| --- | --- |
| `status` | Read daemon state, readiness, queue, metrics and sessions. |
| `run_turn` | Execute a chat or agent turn. |
| `cancel_turn` | Cancel a queued or active turn by target request/turn ID. |
| `list_sessions` / `get_session` | Inspect session identity and lane state. |
| `reset_session` / `close_session` | Reset or close a session. |
| `list_resources` / `read_resource` / `put_resource` | Inspect, read or create scoped resources. |
| `list_memories` / `list_plans` | Inspect scoped durable state. |
| `reload_config` | Validate and publish a new host configuration where supported. |
| `drain` | Stop accepting new work and let selected work finish. |
| `shutdown` | Request graceful daemon shutdown. |

### Minimal turn request

```json
{
  "command": "run_turn",
  "prompt": "Reply with OK only.",
  "mode": "chat",
  "session_id": "example-session",
  "namespace_id": "example",
  "project_id": "example-project",
  "turn_id": "example-turn",
  "memory_scope": "session",
  "plan_scope": "turn",
  "n_predict": 256
}
```

The exact turn options are host-configured and may include resource references,
summary inclusion and bounded turn, inference, tool and MCP timeouts.

### Resource requests

Resource commands carry scope identity and bounded limits. Text uploads use
`text`; binary uploads use bounded `bytes_base64`. A resource URI returned by
the daemon must be read through the scoped resource command, not through a
direct filesystem path.

## Turn response

```json
{
  "message_type": "response",
  "request_id": "req-1",
  "ok": true,
  "cancelled": false,
  "response": "OK",
  "failure_class": "",
  "response_generation_status": "complete",
  "response_stop_reason": "stop",
  "event_count": 3
}
```

On failure, inspect `ok`, `error` and `failure_class`. On cancellation or
bounded generation, inspect `cancelled`, `response_generation_status` and
`response_stop_reason`. A response may also contain `turn_summary` and a
`continuation_checkpoint`; a checkpoint means the work is incomplete and can
only resume against the same turn/plan identity and revision.

## Event structure and sequence

An event delivery is shaped like:

```json
{
  "message_type": "event",
  "delivery_kind": "event",
  "cursor": {"after_sequence": 7},
  "event": {
    "type": "turn.completed",
    "event_type": "turn.completed",
    "event_category": "turn",
    "sequence": 8,
    "request_id": "req-1",
    "turn_id": "example-turn",
    "session_id": "example-session"
  }
}
```

Typical events are conditional and bounded, but a client can expect the
following shape of lifecycle:

```text
command.queued
  -> command.started
  -> turn.accepted
  -> turn.started
  -> [turn.waiting_for_inference]
  -> [inference.queued -> inference.capacity_granted]
  -> [tool.queued -> tool.started -> tool.completed | tool.failed]
  -> turn.completed | turn.failed | turn.cancelled
```

Continuation uses `turn.resumed`; queued inference cancellation removes the
waiter before a terminal `turn.cancelled`. Event `sequence` is monotonic within
the daemon event stream. If delivery is too far behind, an `overflow` object
reports `from_sequence`, `to_sequence` and `skipped_sequence_count`; clients
must resynchronize from status/state rather than assuming missing events.

## Status and readiness

`status` separates service state from operational readiness. Relevant fields
include `state`, `live`, `ready`, `accepting_commands`, `readiness`, queue and
worker counts, active turn identity and bounded metrics. Readiness reports
model, inference, memory/plan/resource stores, tool profile, providers and
warnings.

The service lifecycle is:

```text
starting -> ready -> draining -> stopping -> stopped
                         \-> failed
```

Clients should stop submitting work during `draining` and treat `failed` as a
terminal service condition.

## Transport and authentication notes

- stdio is the simplest local administration/test transport.
- TCP uses the same JSONL commands after connection authentication; admin
  commands require the authenticated policy to allow them.
- Unix sockets add an OS file-mode boundary on POSIX hosts.
- The current TCP adapter does not provide TLS; use a TLS sidecar or private
  network for deployments that need it.
- Readiness, scope binding, policy and result limits remain daemon concerns for
  every transport.

The copyable request sequence is
[`agent-daemon-requests.jsonl`](https://github.com/peterkallden/llama/blob/master/docs/examples/agent-daemon-requests.jsonl).
The implementation source is
[`agent-daemon-jsonl-protocol`](https://github.com/peterkallden/llama/tree/master/tools/agent/daemon)
and the detailed operational guide is
[`agent-daemon-usage.md`](https://github.com/peterkallden/llama/blob/master/docs/agent/agent-daemon-usage.md).
