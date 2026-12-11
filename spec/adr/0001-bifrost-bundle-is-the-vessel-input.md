# ADR-0001: The BIFROST vessel bundle is the twin's only vessel input

- Status: Proposed
- Date: 2026-12-11
- Related: BIFROST ADR-0040, ADR-0057, ADR-0096, ADR-0097, ADR-0098, ADR-0095

## Context
BULWARK Twin must be plug and play with BIFROST and follow its philosophy: one
YAML object model per vessel, everything else generated. BIFROST's generator
already writes a vessel bundle (`manifest.json`, `model.json`, `vessel.json`,
`tagmap/<CONTROLLER>.json`, `alarm-list.json`, `pages/`, `hmi/theme-tokens.json`)
with a bundle hash over the manifest (BIFROST ADR-0096).

## Decision
1. The twin reads a vessel only from its BIFROST bundle and the generated PLC
   code of the same model revision. It has no vessel file format of its own.
2. The twin reads the bundle files that BIFROST's runtime reads (`vessel.json`,
   tag maps, alarm list, pages, theme tokens), never `model.json` and never the
   vessel repository's sources (BIFROST ADR-0096, Reason).
3. Every twin run records the bundle `release` and bundle hash. Scenario results
   are only compared between runs with the same bundle hash, or reported as a
   change test between two hashes.
4. Twin-specific inputs (process model bindings, scenarios) refer to the vessel
   only by BIFROST object keys and I/O addressing (`module`, `ch`, package
   `table` and `address`). They never use `ObjIndex`, which is per bundle.

## Reason
- No second copy of the vessel to keep in step; a new model revision is a new
  bundle and the twin follows it.
- Training on the twin then uses exactly the pages, texts and alarm list of the
  vessel's delivered system.

## Alternatives considered
- A twin asset model (for example ISO 19848 / DNV VIS naming) built per vessel.
  Rejected: duplicates the BIFROST model and drifts from it. VIS codes can be
  added to the BIFROST model if a customer needs them.
