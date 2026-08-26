# Resource Security

Resource access is scoped and reference-based. A resource reference carries
identity, authority, lineage and bounded read information; it is not a free
filesystem path.

Hosts must validate scope before reads, enforce source/output limits during
processing, retain provenance on derived representations and reject unsafe,
missing or oversized artifacts. Temporary materialization and turn-local
research workspaces must have explicit cleanup boundaries.
