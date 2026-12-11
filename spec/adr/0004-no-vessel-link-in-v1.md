# ADR-0004: No link to a vessel in v1

- Status: Proposed
- Date: 2026-12-11
- Related: BIFROST ADR-0021 item 14, ADR-0050, ADR-0081, ADR-0083

## Context
BIFROST v1 has no interface to untrusted networks: no inbound access, and no
outbound flow except the servers' time query (BIFROST ADR-0081). Remote
diagnostics and export to shore are deferred to one HOLME gateway component
that carries the full untrusted-network requirement set (BIFROST ADR-0081
item 7).

## Decision
1. In v1 the twin has no network connection to a vessel. It runs on shore or on
   a training PC from a bundle.
2. Recorded vessel data reaches the twin only as files: signed journal exports
   on removable media (BIFROST ADR-0081 item 4) and historian exports (format
   to be agreed with BIFROST).
3. The twin never writes to a vessel system, in any version.
4. A live shadow mode waits for the HOLME gateway ADR in BIFROST. The twin team
   provides its requirements to that ADR.

## Reason
- Keeps the vessel's system under consideration unchanged for class.
- Training and change testing need no live link.
