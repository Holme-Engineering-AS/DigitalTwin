# ADR-0003: Simulated controllers run the generated PLC code behind a BIFROST driver

- Status: Proposed
- Date: 2026-12-11
- Related: BIFROST ADR-0025, ADR-0029, ADR-0078, ADR-0089, ADR-0103, `packages/plc-sim`

## Decision
1. Each controller of the bundle runs as one simulated controller that executes
   the generated PLC code for that controller in BIFROST's `plc-sim`
   interpreter. The twin does not re-implement library types or alarm logic.
2. The twin fills the controller's `PlatformImage` (`platform/v1`, BIFROST
   ADR-0089) every cycle. Platform faults (channel quality, station down,
   network A or B lost, clock unsynced, switchover) are injected there.
3. The process simulation drives the controller's I/O channels, addressed by
   module and channel as in the vessel model.
4. A twin driver `drv-sim@<controller>` implements the versioned driver contract
   of BIFROST ADR-0025 item 2 and reads the simulated controller through the
   tag map (BIFROST ADR-0097). BIFROST's `tagd`, `alarmd`, `journald`, `histd`
   and `gatewayd` run unchanged on top.
5. Stations are BIFROST's `packages/hmi`, unchanged, on the gateway protocol
   (BIFROST ADR-0034, ADR-0111).

## Reason
- The crew trains on the alarm, interlock and command behaviour of their
  vessel's real code, and a model revision reaches the twin with no twin work.
- Injecting the platform image is how BIFROST's own library tests run, so no
  vendor stubs are needed.

## Alternatives considered
- Re-implement object behaviour in the twin. Rejected: a second implementation
  drifts from the PLC library and is not what runs on board.
- Licensed soft-PLC runtime (CODESYS, TwinCAT) per simulated controller.
  Rejected for v1: licensing and container limits (BIFROST ADR-0029 Open).
  Kept as an option for high-fidelity checks.

## Open
- `plc-sim` executes the library's portable subset. Whether it can run a whole
  generated controller program at real-time cycle rates is to be measured.
- The driver contract of BIFROST ADR-0025 item 2 waits for the IPC transport
  spike (BIFROST backlog B2).
