# ADR-0001: The vessel description is the twin's only vessel input

- Status: Proposed
- Date: 2026-12-11
- Related: contract `vessel-description`

## Context
BIFROST generates a vessel's whole alarm and monitoring system from one
engineering model per vessel. The twin must be plug and play with BIFROST and
follow the same philosophy: one model per vessel, everything else derived.

## Decision
1. The twin learns about a vessel only from the vessel description package
   (contract `vessel-description`). It has no vessel file format of its own.
2. Every twin run records the package `hash`. Results are compared only between
   runs with the same hash, or reported as a change test between two hashes.
3. Twin-specific vessel files (process model bindings, later scenarios) refer to
   the vessel only by object keys and I/O addresses.

## Reason
- No second copy of the vessel to keep in step; a new model revision is a new
  package and the twin follows it.
- Training on the twin then uses exactly the configuration of the vessel's
  delivered system.

## Alternatives considered
- A twin asset model per vessel (for example ISO 19848 / DNV VIS naming).
  Rejected: duplicates the BIFROST model and drifts from it.
