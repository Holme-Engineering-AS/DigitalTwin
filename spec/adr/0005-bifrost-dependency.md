# ADR-0005: Dependency on BIFROST releases

- Status: Proposed
- Date: 2026-12-11
- Related: BIFROST ADR-0049, ADR-0093, ADR-0096

## Decision (proposal)
1. The twin pins one BIFROST product release by its tag `v<release>` (BIFROST
   ADR-0093) and uses BIFROST code (`plc-sim`, `hmi`, server crates, schemas)
   only from that tag: Rust crates as git dependencies, TypeScript packages
   from the same tag.
2. The twin states the BIFROST contract versions it supports
   (`holme-bundle/1`, `holme-tag-map/1`, `platform/v1`, gateway protocol) and
   refuses a bundle whose major versions differ.
3. A bundle whose `productRelease` differs from the pinned release is refused,
   unless a later ADR allows a range.

## Open
- Git dependencies, a published package registry, or a monorepo with BIFROST.
