# Contributing

Conventions for everyone working on BULWARK Twin.

## Decisions first
- An interface (file format, API, protocol, behaviour other code relies on) is
  fixed in an ADR or a contract before code depends on it.
- Propose a decision as `spec/adr/NNNN-short-title.md` with the next free number
  and status Proposed, in its own pull request. The owner accepts it.
- Never edit an Accepted ADR. Supersede or amend it with a new one, and add a
  `Superseded by` or `Amended by` line to the old one.
- Each ADR has Context, Decision (numbered items), Reason, Alternatives
  considered and Open. Refer to items as `ADR-0003 item 2`.
- Unresolved questions go in `docs/open-points.md`.

## Working with BIFROST
- BIFROST is HOLME-internal. Everything the twin may rely on is in
  `contracts/`. Do not guess at BIFROST behaviour beyond the contracts.
- Build and test against mocks of the BIFROST components written from the
  contracts (`crates/` and `packages/` hold them, clearly named as mocks).
- If the twin needs something a contract does not give, open an issue that
  proposes the contract change. HOLME decides and implements the BIFROST side.

## Code
- Rust for runtime services (`crates/`), TypeScript for tools and web apps
  (`packages/`).
- Toolchain versions are pinned in the repository (`rust-toolchain.toml`,
  `packageManager` and `engines` in `package.json`) and changed deliberately.
- Rust: `cargo fmt`, `cargo clippy` with warnings denied, `cargo test`.
- TypeScript: strict mode, pnpm, tests with the package.
- Every crate and package has a README with what it is, the ADRs and contracts
  it implements, and how to run it.
- Generated output is never committed.

## Files
- YAML 1.2 core schema: only `true` and `false` are booleans, dates are
  strings, no anchors, aliases, merge keys or custom tags, no duplicate keys.
- Generated JSON is RFC 8785 canonical JSON with a top-level
  `format: bulwark-twin-<name>/<major>` and a schema in `schema/`.
- Texts shown to users are language maps (`{ en: ..., no: ... }`).
- Units are UN/ECE Recommendation 20 codes.

## Tests
- Every change comes with tests, run against contract mocks and the sample
  vessel HOLME provides (see `docs/open-points.md`).
- A failing test is never fixed by changing `contracts/`, `spec/` or `schema/`.
  Report the discrepancy.

## Pull requests
- One topic per pull request. ADR and contract pull requests carry no code.
- The description names the work package and the ADRs and contracts it
  implements.
- CI must be green before review. The owner reviews changes to `contracts/`,
  `spec/`, `schema/`, `AGENTS.md` and `CLAUDE.md`.

## Security and confidentiality
- Nothing in this repository writes to a vessel system (ADR-0004).
- No vessel, customer or recorded data in this repository (ADR-0002).
- No BIFROST internals in this repository (see AGENTS.md).
- No credentials in the repository.
