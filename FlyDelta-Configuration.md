# Configuring FlyDelta

FlyDelta is disabled unless adaptation collection and the FlyDelta lane are
explicitly enabled. Configuration opens bounded collection, queueing and
storage; it does not allow automatic promotion or activation.

Start with the repository example and replace the model identities and paths:

- [Full FlyDelta host configuration](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/examples/agent-host-config-flydelta-full.json)
- [Operating and configuring llama-agent](Operating-and-Configuring-llama-agent)

## Minimal persistent shape

~~~json
{
  "runtime": {
    "adaptation": {
      "capture": true,
      "collection_allowed": true,
      "max_evidence": 32,
      "backend": "cozo",
      "transaction_path": "var/agent/adaptation.cozo",
      "flydelta": {
        "enabled": true,
        "worker_count": 1,
        "queue_path": "var/agent/flydelta/queue",
        "batch_mode": "auto",
        "batch_parallelism": 2,
        "capture_candidates": true,
        "lifecycle_backend": "cozo",
        "lifecycle_path": "var/agent/flydelta/lifecycle.cozo",
        "artifact_root": "var/agent/flydelta/artifacts",
        "model_profile_fingerprint": "profile:agent-default",
        "capture_layout_revision": "layer-input:generation-boundary:v1",
        "max_capture_candidates": 128,
        "canary": {
          "mode": "manual",
          "min_observations": 8,
          "min_unique_allocations": 2,
          "traffic_steps_basis_points": [100, 500, 1000],
          "scope_step_fingerprints": [],
          "allow_scope_expansion": false,
          "allow_promotion": false,
          "auto_close_on_harmed": true
        }
      }
    }
  }
}
~~~

The model profile fingerprint and capture-layout revision are compatibility
identities. Do not reuse an old artifact or resume state when either changed.

## JSONL daemon transport

FlyDelta can run behind the normal daemon transports. JSONL is an inbound
administration/request transport; it does not change FlyDelta evidence,
callbacks, worker budgets or activation authority. Merge one of the following
transport blocks with the FlyDelta `runtime.adaptation` section above rather
than treating either standalone example as a complete FlyDelta configuration.

For a local Linux service, the Unix socket example uses filesystem permissions:

~~~json
{
  "jsonl": {
    "unix_socket": {
      "enabled": true,
      "path": "/run/llama-agent/agent.sock",
      "mode": 432
    }
  }
}
~~~

For TCP administration, use loopback unless a separately protected network
boundary is intended. The supplied example uses token-derived inbound
identities and separates a restricted reader from an administrator:

~~~json
{
  "jsonl": {
    "tcp": {
      "enabled": true,
      "listen": "127.0.0.1",
      "port": 8090,
      "max_line_bytes": 1048576,
      "idle_timeout_seconds": 300
    }
  },
  "mcp": {
    "inbound": {
      "tokens": [
        {
          "id": "container-read",
          "token_env": "LLAMA_AGENT_TCP_READ_TOKEN",
          "tool_profile": "minimal",
          "allowed_tools": ["calculator"],
          "allow_writes": false,
          "allow_admin": false
        }
      ]
    }
  }
}
~~~

The actual examples also bind audience, namespace and project identity; retain
those fields when copying the TCP configuration. Keep the token in its named
environment variable, not in the JSON file. A JSONL client can request a turn,
but cannot grant itself access to FlyDelta capture, synthesis, promotion or
activation.

- [JSONL over Unix socket example](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/examples/agent-host-config-jsonl-unix.json)
- [JSONL over TCP example](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/examples/agent-host-config-jsonl-tcp.json)
- [Daemon usage and transport guidance](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-daemon-usage.md)

| Field | Effect |
| --- | --- |
| `adaptation.capture` | Allows bounded adaptation evidence after a turn. |
| `collection_allowed` | Opens the host collection policy; domains and tool families can still narrow it. |
| `backend` / `transaction_path` | Persist the append-only learning transaction ledger. |
| `flydelta.enabled` | Registers the FlyDelta lane; missing callbacks leave it safely idle/unavailable. |
| `worker_count` | Bounded background worker concurrency; begin with one. |
| `queue_path` | Durable reference-only job queue. |
| `batch_mode` / `batch_parallelism` | Batching for compatible model arms; each arm retains fresh-context isolation. |
| `capture_candidates` | Permits eligible evidence to create bounded capture candidates. |
| `lifecycle_backend` / `lifecycle_path` | Separate experiment/state/review journal. Cozo is the richest configured local option; SQLite and JSONL are explicit alternatives where supported. |
| `artifact_root` | Canonical root for immutable FlyDelta artifacts. |
| `max_capture_candidates` | Bound on capture-candidate retention. |

## Deep/TFO factorized batches

`runtime.adaptation.flydelta.disable_factorized_cvec_batch` defaults to
`false`. Eligible Deep coefficient waves (including TFO-lite in Deep controls)
use a shared basis plus per-sequence coefficients when batch mode is enabled,
`batch_parallelism >= 2` and the server-context profile supports it. Other
phases and unsupported shapes retain sparse/dense binding. Set the opt-out to
`true` to compare against that path.

```json
{
  "runtime": {
    "adaptation": {
      "flydelta": {
        "batch_mode": "auto",
        "batch_parallelism": 2,
        "disable_factorized_cvec_batch": false
      }
    }
  }
}
```

Merge this fragment into the full host configuration. The model profile needs
matching resident parallel capacity. The legacy positive
`factorized_cvec_batch` key is accepted for migration; do not set both keys.
Inspect execution telemetry for the actual binding and fallback reason before
interpreting a timing result.

## Canary settings

The `canary` object governs bounded deployment evaluation, not ordinary
inference. Its mode is `disabled`, `manual` or `policy`. Normal turns remain
active-only; a canary needs explicit request-scoped evaluation authority and a
durable review envelope.

| Field | Purpose |
| --- | --- |
| `min_observations` / `min_unique_allocations` | Minimum completed and independently allocated evaluation evidence. |
| `traffic_steps_basis_points` | Host-approved traffic ladder; policy may advance only to the next step. |
| `scope_step_fingerprints` | Host-approved scope-expansion ladder; an empty list prevents scope expansion. |
| `allow_scope_expansion` | Permits only the configured next scope step. |
| `allow_promotion` | Allows a policy decision to request the separate promotion-backed path; it never activates directly. |
| `auto_close_on_harmed` | Closes the affected canary on a verified regression. |
| `allow_auto_admission`, `initial_traffic_basis_points`, `initial_max_evaluated_observations`, `initial_expiry_ms` | Optional policy-mode controls for the first progress-only canary. |

The full example defaults to `manual` with promotion and scope expansion
disabled. A policy-mode first canary is still progress-only and cannot become
active without the independent promotion-backed lifecycle gate. See
[Reuse and canary](FlyDelta-Reuse-and-Canary).

JSON enables the lane, but the production model host must also register the
chosen phase callbacks and durable resolvers. Concept capture needs
host-owned matched trajectory material; synthesis needs an experimental
direction persister. Capabilities are derived from actual registration, not
from an optimistic boolean setting.

Promotion is not an ordinary inference switch. Manual staging requires
explicit host approval. In policy mode, the daemon can only admit a bounded
progress-only first canary after durable worker evidence and configured policy
checks; it cannot activate that canary. A promotion-backed activation remains
a separate lifecycle operation. No JSONL caller gains this authority merely by
enabling FlyDelta.

For a first deployment, keep one FlyDelta worker, small batches and a single
host-verifiable behaviour. Inspect experimental records before candidate
review, and keep automatic promotion and activation disabled.

See [FlyDelta sideband learning](FlyDelta-Sideband-Learning).
