# crates

Rust runtime of the twin, alongside BIFROST's server crates (pinned release,
ADR-0005). Planned:

| Crate | What | ADRs |
|---|---|---|
| `drv-sim` | BIFROST driver for a simulated controller: reads it through the tag map, writes commands from `gatewayd` | 0003 |
| `simd` | Runs the simulated controllers (`plc-sim`) and the process co-simulation in lock step; fills each `PlatformImage` | 0003 |
| `scenariod` | Runs scenarios: injects faults, checks expectations, scores from the journal | open |

Toolchain: same Rust version as the pinned BIFROST release.
