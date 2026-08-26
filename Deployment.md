# Deployment

This page describes how to run `llama-agent` as a service or container after
building or downloading a release.

## Deployment paths

- **Docker/Podman** — use the agent image, mounted configuration and persistent
  storage. The code repository contains the image definition and entrypoint in
  [`docker/agent`](https://github.com/peterkallden/llama/tree/master/docker/agent).
- **Linux package and systemd** — install the packaged daemon and run it as a
  managed service using the files in
  [`debian`](https://github.com/peterkallden/llama/tree/master/debian).
- **Web adapter** — place Nginx or another reverse proxy in front of the HTTP/SSE
  surface when exposing it beyond a trusted local host. See
  [HTTP/SSE API](HTTP-SSE-API).

## Before running

- Choose the host, service or container boundary.
- Provide model paths, data directories and capability configuration.
- Keep credentials and secrets outside images and source control.
- Decide which API surfaces are reachable and apply the corresponding network
  and authentication controls.

## Operations

Deployment should include persistent storage, log collection, health/readiness
checks, graceful shutdown and an upgrade/rollback procedure. The security
implications are covered in [Security](Security), [Network Security](Network-Security)
and [Sandbox and Deployment](Sandbox-and-Deployment).

For installation, Docker configuration and release-specific commands, see
[`docs/install.md`](https://github.com/peterkallden/llama/blob/master/docs/install.md),
[`docs/docker.md`](https://github.com/peterkallden/llama/blob/master/docs/docker.md)
and [`docs/release.md`](https://github.com/peterkallden/llama/blob/master/docs/release.md)
in the code repository.
