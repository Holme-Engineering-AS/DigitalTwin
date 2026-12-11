# ADR-0002: Twin repository excludes vessel data

- Status: Proposed
- Date: 2026-12-11
- Related: BIFROST ADR-0002, ADR-0058, ADR-0086

## Decision
1. This repository holds the twin product: schemas, runtime, tools, generic
   process models and scenarios for BIFROST's demo vessel.
2. Process model bindings, scenarios and recorded data for a delivered vessel
   live in that vessel's repository (BIFROST ADR-0002), under `twin/`, next to
   the model they refer to. The layout of `twin/` is fixed in a later ADR.
3. Customer data, historian or journal exports never enter this repository's
   history.

## Reason
Same as BIFROST ADR-0002: project baselines are frozen independently of product
development, and vessel data must not enter product history. Government
customers may also classify their vessel data.
