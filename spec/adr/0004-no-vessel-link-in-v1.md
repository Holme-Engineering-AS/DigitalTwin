# ADR-0004: No link to a vessel in v1

- Status: Proposed
- Date: 2026-12-11

## Context
BIFROST v1 offers no network connection from the vessel to shore. A connection
to an untrusted network brings the full set of cyber requirements of the class
rules (IACS UR E27, DNV Pt.6 Ch.5 Sec.21), which HOLME will deliver later in one
dedicated gateway component.

## Decision
1. In v1 the twin has no network connection to a vessel. It runs on shore or on
   a training PC from a vessel description package.
2. Recorded vessel data reaches the twin only as files exported on board to
   removable media. Their format is agreed with HOLME (contract to be written).
3. The twin never writes to a vessel system, in any version.
4. A live shadow mode waits for HOLME's gateway component. The twin team
   provides its requirements to it.

## Reason
- Keeps the vessel's class-approved system unchanged.
- Training and change testing need no live link.
