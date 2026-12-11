# ADR-0003: BIFROST components behind contracts; the twin never re-implements them

- Status: Proposed
- Date: 2026-12-11
- Related: `contracts/`

## Context
BIFROST is HOLME-internal and is not shared with twin developers. The twin
still has to run a vessel's real controller logic and its real operator
screens, or the crew would train on something other than their vessel.

## Decision
1. HOLME provides three components: the vessel description, the simulated
   controller and the operator system host, each behind a contract in
   `contracts/`.
2. The twin uses them as black boxes. It never re-implements controller logic,
   alarm handling, command handling or operator screens.
3. The twin builds what lies between and around them: the process simulation
   and its binding to I/O, run control (time, pause, speed, snapshot), fault
   injection, the instructor console, recorded data import and packaging.
4. Twin developers build and test against mocks written from the contracts.
   Integration with the real components is done with HOLME.

## Reason
- The crew trains on the behaviour of their vessel's real system, and a new
  model revision reaches the twin with no twin work.
- BIFROST stays confidential: the contracts describe only what the twin needs.

## Alternatives considered
- Re-implement equipment behaviour in the twin. Rejected: a second
  implementation drifts from the real one and is not what runs on board.
- Give twin developers BIFROST access. Rejected by the owner.
