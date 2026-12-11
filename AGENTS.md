# AGENTS.md

Instructions for AI coding agents working in this repository.

## Project

BULWARK Twin is a digital twin of a vessel's alarm, monitoring and control
system. It is built on BIFROST, HOLME's alarm and monitoring system, which is
HOLME-internal. The twin reaches BIFROST only through the interface contracts
in `contracts/`.

## Rules

- `contracts/` is the only description of BIFROST in this repository. Never
  add BIFROST internals: its source, repository names or paths, internal
  decision records, process or file names, formats, or anything copied from
  them. If the twin needs more from BIFROST, propose a contract change for the
  owner.
- Write product code for a work package (`docs/work-packages.md`) only when the
  ADRs and contracts it depends on are Accepted. If a task needs an interface no
  contract fixes, stop and ask.
- `contracts/`, `spec/` and `schema/` are owner-approved. Do not change them
  unless explicitly instructed to change that specific content.
- Never change the content of an Accepted ADR. To change a decision, write a new
  ADR with the next free number.
- Never re-implement what a BIFROST component provides behind a contract
  (controller logic, alarm handling, operator screens). Test against mocks
  written from the contracts.
- Refer to vessel objects by key and to I/O by module and channel.
- No vessel or customer data in this repository (ADR-0002).
- Nothing in this repository writes to a vessel system (ADR-0004).
- YAML is YAML 1.2 core schema with no anchors or aliases. Generated output is
  never committed.
