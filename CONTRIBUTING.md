# Contributing

Conventions for everyone working on BULWARK Twin. They follow BIFROST
(`holme-am`), so a developer moving between the two repositories finds the same
rules.

## Decisions first
- A contract (file format, interface, protocol, behaviour other code relies
  on) is fixed in an ADR before code depends on it.
- Propose a decision as `spec/adr/NNNN-short-title.md` with the next free
  number and status Proposed, in its own pull request. The owner accepts it.
- Never edit an Accepted ADR. Supersede or amend it with a new one, and add a
  `Superseded by` or `Amended by` line to the old one.
- Each ADR has Context, Decision (numbered items), Reason, Alternatives
  considered and Open. Refer to items as `ADR-0003 item 2`, and to BIFROST's as
  `BIFROST ADR-0089 item 4`.
- Unresolved questions go in `docs/open-points.md`.

## Using BIFROST
- Use BIFROST code from the pinned release (ADR-0005). Never copy BIFROST
  source into this repository and never re-implement its behaviour.
- If the twin needs something from BIFROST, propose it in `holme-am` through
  its ADR process.
- Refer to vessel objects by key and to I/O by module and channel. `ObjIndex`
  and controller index are per bundle and never stored.

## Code
- Rust for runtime services (`crates/`), TypeScript for tools and web apps
  (`packages/`), as in BIFROST.
- Toolchain versions are pinned to those of the pinned BIFROST release.
- Rust: `cargo fmt`, `cargo clippy` with warnings denied, `cargo test`.
- TypeScript: strict mode, pnpm, tests with the package.
- Every crate and package has a README with what it is, the ADRs it
  implements, and how to run it.
- Generated output is never committed.

## Files
- YAML 1.2 core schema: only `true` and `false` are booleans, dates are
  strings, no anchors, aliases, merge keys or custom tags, no duplicate keys
  (BIFROST ADR-0083).
- Generated JSON is RFC 8785 canonical JSON with a top-level
  `format: holme-twin-<name>/<major>` and a schema in `schema/`.
- Texts shown to users are language maps (`{ en: ..., no: ... }`).

## Tests
- Every change comes with tests. Tests use BIFROST's demo vessel.
- A failing test is never fixed by changing `spec/` or `schema/`. Report the
  discrepancy.
- Where the twin compares behaviour, use BIFROST's trace format
  (`holme-trace/1`, BIFROST ADR-0092).

## Pull requests
- One topic per pull request. ADR pull requests carry no code.
- Branch from `main`; the title says what changes, in plain words.
- The description names the work package and the ADRs it implements.
- CI must be green before review. The owner reviews changes to `spec/`,
  `schema/`, `AGENTS.md` and `CLAUDE.md`.

## Security
- Nothing in this repository writes to a vessel system (ADR-0004).
- No vessel, customer or recorded data in this repository (ADR-0002).
- No credentials in the repository.
