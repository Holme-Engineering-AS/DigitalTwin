# Open points

Choices for the owner. Each becomes an ADR or a contract change when settled.

| # | Point | Proposal |
|---|---|---|
| 1 | Accept ADR-0001 to ADR-0005 and the three contracts | Accept |
| 2 | Sample vessel for development: HOLME provides a made-up vessel description package (and later the real components) for tests | HOLME provides one with WP2 contract mocks as a stand-in until then |
| 3 | Delivery form of the HOLME components: library, container or local service | Containers with a local API, so the twin needs no HOLME code in its build |
| 4 | Where vessel-specific twin files live | With HOLME's vessel project, outside this repository (ADR-0002) |
| 5 | Format of on-board data exports for offline replay | New contract, written by HOLME |
| 6 | Process model tooling: OSP `libcosim`, FMPy, or Rust-native models first | FMUs; start with FMPy or simple Rust models |
| 7 | Hosting for government customers | Self-hosted and offline-capable |
| 8 | Cyber twin for BULWARK Secure: in this repository or separate | Later |
| 9 | Licence and visibility of this repository | Proprietary; partner access under NDA |
