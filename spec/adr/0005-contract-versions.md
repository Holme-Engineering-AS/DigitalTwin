# ADR-0005: Contract versions

- Status: Proposed
- Date: 2026-12-11
- Related: `contracts/README.md`

## Decision
1. The twin declares, per contract, the major versions it supports, and refuses
   a HOLME component or vessel description package of another major version.
2. HOLME components are delivered as versioned artifacts (binding and delivery
   form fixed by a later ADR). The twin pins the versions it is tested with.
3. A twin release lists the contract versions and HOLME component versions it
   was tested with.

## Open
- Delivery form of the HOLME components: libraries, containers or a service.
