# crates

Rust runtime of the twin. Planned:

| Crate | What | ADRs and contracts |
|---|---|---|
| `contracts` | Rust types and traits for the three contracts | `contracts/` |
| `mocks` | Mock HOLME components written from the contracts, for development and tests | ADR-0003 |
| `simd` | Runs the simulated controllers and the process co-simulation in lock step; run control and fault injection | ADR-0003 |
| `importd` | Import of recorded vessel data files | ADR-0004 |
