# ADR-0002: Twin repository excludes vessel data

- Status: Proposed
- Date: 2026-12-11

## Decision
1. This repository holds the twin product: schemas, runtime, tools, generic
   process models, and mocks of the BIFROST components.
2. Vessel description packages, process model bindings, scenarios and recorded
   data for a delivered vessel are kept per vessel, outside this repository,
   where HOLME keeps that vessel's project. Where and how is fixed in a later
   ADR.
3. Customer data and recorded vessel data never enter this repository's history.
4. Tests use the sample vessel HOLME provides for development (open point).

## Reason
Project baselines are frozen independently of product development, and vessel
data must not enter product history. Government customers may classify their
vessel data.
