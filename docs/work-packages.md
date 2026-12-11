# Work packages

Build order for the first version. Each package names what it delivers, the
ADRs and contracts it needs, and when it is done. A package starts only when
those are Accepted. Where an ADR is missing, writing it is the package's first
task.

| WP | Name | Depends on |
|---|---|---|
| 0 | Decisions | none |
| 1 | Repository foundation | 0 |
| 2 | Contract types and mocks | 1 |
| 3 | Run control | 2 |
| 4 | Process simulation | 3 |
| 5 | Fault injection | 3, 4 |
| 6 | Instructor console | 5 |
| 7 | Integration with HOLME components | 3, HOLME delivery |
| 8 | Recorded data import | 3, contract for exports |

## WP0: Decisions
- **Delivers**: ADRs 0001 to 0005 and the contracts Accepted, or replaced; the
  points in [open-points.md](open-points.md) settled or given an owner.
- **Done when**: every ADR and contract that WP1 to WP3 depend on is Accepted.

## WP1: Repository foundation
- **Delivers**: Cargo workspace and pnpm workspace, pinned toolchains, CI
  (format, lint, tests, dependency licence check, SBOM).
- **Done when**: CI is green on an empty crate and package.

## WP2: Contract types and mocks
- **Delivers**: Rust types and traits for the three contracts, and mock
  implementations: a mock vessel description with a small made-up vessel, a
  mock simulated controller with trivial logic (for example an output that
  follows an input), and a mock operator system host that records events.
- **Contracts**: all three.
- **Done when**: the mocks pass contract conformance tests that the real HOLME
  components can later run too.

## WP3: Run control
- **Delivers**: the simulation host: simulated time, lock-step stepping of
  process and controllers with I/O exchange at step boundaries, pause, step,
  speed, snapshot and restore.
- **ADRs**: 0003; new ADR for run control.
- **Done when**: a run on the mocks is deterministic (same inputs, same event
  record), and a restored snapshot continues exactly as the original run.

## WP4: Process simulation
- **Delivers**: the co-simulation host (FMI 2/3), the binding file format with
  its schema (new ADR), and one simple process model, for example a pump with
  pressure and temperature.
- **ADRs**: new ADR for the binding format. **Contracts**: vessel description,
  simulated controller.
- **Done when**: a controller output starts the pump model and the model's
  pressure reaches the controller input in the right raw range and unit.

## WP5: Fault injection
- **Delivers**: process, I/O and platform faults (design 3.3), set and cleared
  at run time, recorded with the run.
- **ADRs**: new ADR for the fault interface. **Contracts**: simulated
  controller (platform conditions).
- **Done when**: each fault level can be set and cleared on the mocks, and the
  faults appear in the run record.

## WP6: Instructor console
- **Delivers**: a TypeScript web app for run control, fault injection and
  following the event record.
- **ADRs**: new ADR for the console's interface to the simulation host.
- **Done when**: an instructor can start a run, inject each fault level, and
  follow alarms and operator actions.

## WP7: Integration with HOLME components
- **Delivers**: the twin running with the real vessel description, simulated
  controller and operator system host on the sample vessel, done together with
  HOLME.
- **Done when**: the contract conformance tests of WP2 pass on the real
  components, and a trainee's operator station works against a twin run.

## WP8: Recorded data import
- **Delivers**: import of data exported on board, for offline replay next to a
  twin run.
- **ADRs**: 0004; the export contract, written with HOLME first.
- **Done when**: a sample export provided by HOLME imports and replays.

## After v1
Scenarios and scoring, a live shadow mode once HOLME's gateway component
exists (ADR-0004), and the cyber twin for BULWARK Secure.
