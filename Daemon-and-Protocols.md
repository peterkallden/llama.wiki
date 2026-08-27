# Daemon and protocols

The daemon is a host adapter around the same runtime. It provides lifecycle,
configuration discovery, readiness/status, sessions and operations, logging,
authentication and protocol adapters.

The concrete interfaces are documented in [JSONL Protocol and Daemon API](JSONL-Protocol-and-Daemon-API)
and [HTTP/SSE API](HTTP-SSE-API). This page remains the deployment and
architecture overview.

Supported or documented surfaces include:

- foreground stdio JSONL;
- TCP and Unix-socket JSONL;
- inbound and outbound MCP, including stdio and HTTP modes;
- an HTTP command/upload adapter with fetch-based SSE events;
- systemd and container deployment examples.

The web adapter is deliberately not a second agent host. It translates browser
requests and events to the daemon boundary, where semantics and authority stay
centralized.

## What the daemon owns

The daemon is the resident host for the common runtime. It owns startup and
readiness, configuration resolution, session lanes, command admission,
operation lifecycle, status, logging and transport authentication. It passes
each accepted turn into the same runtime contracts used by other hosts.

## How to reason about the surfaces

- **JSONL** is the administration and integration control plane. It works over
  stdio, TCP and Unix sockets.
- **HTTP/SSE** is a browser-oriented adapter. HTTP carries commands and uploads;
  SSE carries unchanged daemon events.
- **MCP** either exposes approved capabilities to a client or accepts a bounded
  delegated task. It does not create a separate agent runtime.

The daemon status surface distinguishes a process that is live from one that is
ready to accept work. Deployments and clients should wait for readiness rather
than treating a listening socket as proof that models, stores and tool profiles
are usable.

Start with [`docs/agent/agent-daemon-usage.md`](https://github.com/peterkallden/llama/blob/master/docs/agent/agent-daemon-usage.md)
and the copyable files in [`docs/examples`](https://github.com/peterkallden/llama/tree/master/docs/examples).

## Source home

- [Portable JSONL and SSE contracts](https://github.com/peterkallden/llama/tree/master/common/agent/protocol)
- [Daemon lifecycle, dispatch and service](https://github.com/peterkallden/llama/tree/master/tools/agent/daemon)
- [Host configuration assembly](https://github.com/peterkallden/llama/tree/master/tools/agent/host)
