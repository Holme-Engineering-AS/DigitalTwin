# Work packages

Build order for the first version. Each package names what it delivers, the
ADRs it needs, and when it is done. Take them in order. A package starts only
when its ADRs are Accepted. Where an ADR is missing, writing it is the
package's first task.

All work uses BIFROST's demo vessel (`holme-am/examples/demo-vessel/`).

| WP | Name | Depends on |
|---|---|---|
| 0 | Decisions | none |
| 1 | Repository foundation | 0 |
| 2 | Bundle loader | 1 |
| 3 | Simulated controller | 2 |
| 4 | Twin driver and BIFROST server stack | 3 |
| 5 | Process simulation | 3 |
| 6 | Run control and fault injection | 4, 5 |
| 7 | Instructor console | 6 |
| 8 | Recorded data import | 4 |

## WP0: Decisions
- **Delivers**: twin ADRs 0001 to 0005 Accepted, or replaced, and the points in
  [open-points.md](open-points.md) settled or given an owner.
- **Done when**: every ADR that WP1 to WP4 depend on is Accepted.

## WP1: Repository foundation
- **Delivers**: Cargo workspace and pnpm workspace, toolchain pins matching the
  pinned BIFROST release, the BIFROST dependency set up as ADR-0005 decides,
  CI (format, lint, tests, dependency licence check as in BIFROST ADR-0045),
  and a script that builds the demo vessel bundle from the pinned release.
- **ADRs**: 0005.
- **Done when**: CI is green on an empty crate and package, and CI builds the
  demo bundle from the pinned BIFROST tag.

## WP2: Bundle loader
- **Delivers**: a Rust crate that loads a bundle, checks the manifest and file
  hashes, checks the contract versions the twin supports (`holme-bundle/1`,
  `holme-tag-map/1`, `platform/v1`), and gives typed access to `vessel.json`
  and the tag maps. Reuse BIFROST crates where they exist (`alarm-list`).
- **ADRs**: 0001, 0005; BIFROST 0096, 0097.
- **Done when**: it loads the demo bundle, and refuses a bundle with a changed
  file, a different major format, or a different product release.

## WP3: Simulated controller
- **Delivers**: one controller of the bundle running its generated PLC code
  (BIFROST ADR-0103) in `plc-sim`, cycle by cycle, with the `PlatformImage`
  filled by the twin and I/O channels readable and writable by module and
  channel.
- **ADRs**: 0003; BIFROST 0078, 0089, 0103.
- **First task**: measure whether `plc-sim` runs a whole generated controller
  at its cycle time (ADR-0003 Open). If not, propose an alternative by ADR.
- **Done when**: controller `PLC1` of the demo vessel runs, an input set on a
  channel shows in the object's members, and a platform fault in the image
  shows as bad quality on the bound objects.

## WP4: Twin driver and BIFROST server stack
- **Delivers**: `drv-sim@<controller>`, implementing BIFROST's driver contract
  (ADR-0025 item 2) against the simulated controller, and a way to start
  BIFROST's `tagd`, `alarmd`, `journald`, `histd` and `gatewayd` on it. The
  unmodified BIFROST HMI connects with its `gateway` URL parameter.
- **ADRs**: 0003; BIFROST 0025, 0034, 0111.
- **Blocked by**: BIFROST's IPC transport spike (backlog B2) fixes the driver
  contract. Until then, build against the closest available BIFROST interface
  and record the gap.
- **Done when**: the HMI shows the demo vessel's pages live from the twin, an
  alarm raised in the simulated controller appears in the alarm list, and an
  operator command reaches the controller.

## WP5: Process simulation
- **Delivers**: the co-simulation host (FMI 2/3; OSP `libcosim`, FMPy, or
  Rust-native first, as the open point decides), the binding file format and
  its schema (new ADR), and one simple process model for the demo vessel's SW
  cooling system.
- **ADRs**: new ADR for the binding format; BIFROST 0057, 0117, 0017.
- **Done when**: starting a pump from the HMI makes the process model raise
  the discharge pressure that the controller reads, in the twin's time base.

## WP6: Run control and fault injection
- **Delivers**: start, pause, step, speed and snapshot or restore of a whole
  run (controllers, process, server state), and fault injection at three
  levels: process variables, I/O channels, platform image.
- **ADRs**: new ADRs for run control and the fault interface.
- **Done when**: a snapshot restores to the same state, and each fault level
  produces the alarm BIFROST specifies for it.

## WP7: Instructor console
- **Delivers**: a TypeScript web app for run control and fault injection, and a
  view of the run's journal. Trainees use only the BIFROST HMI.
- **ADRs**: new ADR for the console's interface to the twin.
- **Done when**: an instructor can start a run, inject each fault level, and
  follow operator actions from the journal.

## WP8: Recorded data import
- **Delivers**: import of signed journal exports (BIFROST ADR-0021, ADR-0101)
  and historian exports, for offline replay next to a twin run.
- **ADRs**: 0004; the historian export format, agreed in BIFROST first.
- **Done when**: a journal export from a BIFROST test system replays in the
  twin with its chain verified.

## After v1
Scenarios and scoring, a live shadow mode once BIFROST's HOLME gateway ADR
exists (twin ADR-0004), and the cyber twin for BULWARK Secure.
