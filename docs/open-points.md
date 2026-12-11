# Open points

Choices for the owner. Each becomes an ADR when settled.

| # | Point | Proposal |
|---|---|---|
| 1 | Accept ADR-0001 to ADR-0005 (twin built on the BIFROST bundle, simulated controllers, no vessel link in v1) | Accept |
| 2 | First use case to build towards | Training and change testing (the simulator core serves both) |
| 3 | How the twin depends on BIFROST code: git dependency on a release tag, package registry, or code inside `holme-am` | Git dependency on a release tag (ADR-0005) |
| 4 | Where vessel-specific twin files live | `twin/` in each vessel repository (ADR-0002) |
| 5 | Live shadow mode and remote diagnostics | Wait for the HOLME gateway ADR in BIFROST (BIFROST ADR-0081 item 7); the twin team writes its requirements |
| 6 | Process model tooling: FMUs with OSP `libcosim`, FMPy, or Rust-native models | FMUs; start with FMPy or simple Rust models for the first milestone |
| 7 | Hosting for government customers | Self-hosted, offline-capable, same OS baseline as BIFROST servers |
| 8 | Cyber twin for BULWARK Secure: in this repo or separate | Later; it reads the same networks and flows from the bundle |
| 9 | Licence and visibility | Proprietary, as BIFROST (BIFROST ADR-0038) |
