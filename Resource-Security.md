# Resource Security

Resource access is scoped and reference-based. A resource reference carries
identity, authority, lineage and bounded read information; it is not a free
filesystem path.

Hosts must validate scope before reads, enforce source/output limits during
processing, retain provenance on derived representations and reject unsafe,
missing or oversized artifacts. Temporary materialization and turn-local
research workspaces must have explicit cleanup boundaries.

## How a resource becomes available

The host registers or uploads source bytes under a scoped resource identity.
The runtime receives a reference, not the original path. A tool or processor
asks the store for a bounded authorized read; the host resolves media type and
selects an allowed processor. Any derived text, page image or dataset retains
lineage to the source resource rather than becoming anonymous free-form input.

## What is rejected?

Unsafe paths, missing scope, unsupported media types, oversized reads and
artifacts outside the configured operation workspace fail before publication.
A sandbox-created file becomes downloadable only when the selected backend
imports it through the resource boundary; merely writing a host file does not
publish it to a client.
