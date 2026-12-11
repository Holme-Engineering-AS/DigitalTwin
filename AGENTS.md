# AGENTS.md

Instructions for AI coding agents working in this repository.

## Project

BULWARK Twin is a digital twin of a vessel built on BIFROST
(`Holme-Engineering-AS/holme-am`). It takes the vessel's BIFROST bundle as its
only vessel input and runs it against simulated controllers and a simulated
process. Read BIFROST's `AGENTS.md`; the same philosophy applies here.

## Rules

- Write product code for a work package (`docs/work-packages.md`) only when the
  ADRs it depends on are Accepted. If a task needs a contract no ADR fixes,
  stop and ask.
- `spec/` and `schema/` are human-owned oracles. Do not change them unless
  explicitly instructed to change that specific content.
- Never change the content of an Accepted ADR. To change a decision, write a new
  ADR with the next free number.
- Never re-implement BIFROST behaviour (library types, alarm state, command
  handling, HMI). Use BIFROST code from the pinned release.
- Refer to a vessel only by BIFROST object keys and I/O addressing, never by
  `ObjIndex`.
- No vessel or customer data in this repository (ADR-0002). Tests and examples
  use BIFROST's demo vessel only.
- Nothing in this repository writes to a vessel system (ADR-0004).
- Files follow BIFROST's dialect: YAML 1.2 core schema, no anchors or aliases,
  canonical JSON for generated files. Generated output is never committed.
