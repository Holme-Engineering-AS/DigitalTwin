# BULWARK Twin: design

_Status: draft for the owner's review. The decisions it proposes are written as
Proposed ADRs in [`spec/adr/`](../../spec/adr/README.md); nothing is Accepted yet._

## 1. Principle: the twin is BIFROST, simulated

BIFROST (`Holme-Engineering-AS/holme-am`) generates a vessel's whole alarm and
monitoring system (controller code, server configuration, HMI pages, documents)
from one YAML object model. BULWARK Twin follows the same philosophy and takes
the same model as its only vessel input:

> **The twin is the vessel's own BIFROST bundle, run against simulated
> controllers and a simulated process.**

Plug and play then means:

- **No twin-specific vessel configuration.** Point the twin at a vessel's
  BIFROST bundle (`holme gen --out`, BIFROST ADR-0096) and it runs. Object keys,
  `ObjIndex`, units, alarm list, pages and tag maps all come from the bundle.
- **The crew trains on the real HMI.** The station UI is BIFROST's
  `packages/hmi`, unmodified, connected over the BIFROST gateway protocol
  (ADR-0034, ADR-0111) to a twin server. What they see is byte-for-byte the
  pages, symbols, alarm texts and faceplates of their own vessel.
- **The real logic runs.** Alarm state, interlocks, pump groups and command
  location run in the vessel's generated PLC code (executed by BIFROST's
  `plc-sim` interpreter) and in BIFROST's server crates (`alarm-engine`,
  `journal`, ...). The twin does not re-implement them.
- **The twin only adds what BIFROST does not have:** a process simulation that
  drives the I/O channels, a fault and scenario engine, an instructor console,
  and later a shadow mode that compares the model with recorded vessel data.

## 2. Uses

| Use | v1 | How |
|---|---|---|
| Crew training on the actual vessel | Yes | Sandbox run of the bundle with scenarios and fault injection; instructor console |
| Change testing | Yes | Run a candidate model revision (a new bundle) against the same scenarios and compare traces |
| Incident replay and remote diagnostics | Offline only | Load historian and journal exports taken from the vessel on removable media (BIFROST ADR-0081 item 4) |
| Live shadow from the vessel | Later | Needs the HOLME gateway component of BIFROST ADR-0081 item 7 |
| Cyber twin (BULWARK Secure) | Later | Networks, gateways, flows and security alarms are already in the vessel model (BIFROST ADR-0065, ADR-0083) |

## 3. Architecture

```
  vessel repository ──holme gen──►  BIFROST bundle (manifest, model, vessel,
  (pinned BIFROST release)          tagmap/*, alarm-list, pages, theme tokens)
                                               │
               ┌───────────────────────────────┼───────────────────────────────┐
               │ BULWARK Twin                  ▼                               │
               │                                                               │
               │  ┌──────────────┐   I/O channels   ┌────────────────────────┐ │
               │  │ Process      │◄────────────────►│ Simulated controllers  │ │
               │  │ simulation   │   (module, ch)   │ generated PLC code in  │ │
               │  │ (FMUs)       │                  │ plc-sim; PlatformImage │ │
               │  └──────▲───────┘                  │ injected (platform/v1) │ │
               │         │                          └───────────▲────────────┘ │
               │         │ faults, setpoints                    │ tag map      │
               │  ┌──────┴──────────────┐          ┌────────────┴────────────┐ │
               │  │ Scenario engine     │─────────►│ BIFROST server crates   │ │
               │  │ + instructor console│  faults  │ drv-sim, tagd, alarmd,  │ │
               │  └─────────────────────┘          │ journal, histd, gatewayd│ │
               │                                   └────────────▲────────────┘ │
               └────────────────────────────────────────────────┼──────────────┘
                                                                │ gateway protocol
                                                     BIFROST packages/hmi (stations)
```

### 3.1 Inputs
- **The bundle** of one vessel, pinned by its `release` (`<productRelease>+r<n>`)
  and checked by its bundle hash. The twin reads only bundle files, never vessel
  repository sources, as BIFROST's own runtime does (ADR-0096 item 3).
- **The generated PLC code** for the same model revision (BIFROST ADR-0103).
- **Process models**: one per system type, bound to the vessel's I/O channels by
  a binding file (see 3.3).
- **Scenarios**: YAML, keyed by BIFROST object keys.
- **Recorded data** (later): historian and signed journal exports.

### 3.2 Simulated controllers
- Each controller of `vessel.json` runs as a `plc-sim` instance executing that
  controller's generated code.
- The twin injects the `PlatformImage` of `platform/v1` (BIFROST ADR-0089), the
  way BIFROST's own library tests do. That gives fault injection at the
  platform level with no vendor stubs: channel quality (NE 107), station down,
  network A/B loss, clock unsynced, switchover.
- A twin driver, `drv-sim@<controller>`, sits behind the same versioned driver
  contract as BIFROST's real drivers (ADR-0025 items 1 and 2), so `tagd`,
  `alarmd` and `gatewayd` cannot tell a twin controller from a real one.
- Rung 3 of BIFROST's test ladder needs a licensed soft-PLC on a bench (ADR-0029
  Open). For training, `plc-sim` is enough; for fidelity checks the twin can
  later run against a bench controller too.

### 3.3 Process simulation
- Process models are FMUs (FMI 2/3), co-simulated with the Open Simulation
  Platform's `libcosim` (or FMPy for a first cut).
- A **binding file** per vessel maps FMU variables to I/O points by BIFROST
  addressing: `module` and `ch` for hardwired points, `table` and `address` for
  package points (ADR-0057 item 5, ADR-0117). Units are keys of BIFROST's
  `schema/units.yaml`.
- Fidelity grows by need: (1) recorded-data replay, (2) logic and first-order
  models (pump runs, pressure follows), (3) physics-based (power system,
  thermal), (4) calibrated against the vessel's historian.

### 3.4 Scenarios and instructor console
- A scenario is a timed or condition-triggered list of actions on object keys:
  process faults (`SW_P1` bearing temperature rising), I/O faults (wire break
  on `PLC1_AI1` channel 1), platform faults (station down, network loss), and
  expectations (operator acknowledges within 60 s, standby pump starts).
- Scoring reads the twin's journal (BIFROST ADR-0021), which already records
  every operator action and alarm transition with time.
- The instructor console is a separate web app; trainees use only the station
  HMI.

## 4. Repository and stack, following BIFROST

| Topic | BIFROST | BULWARK Twin |
|---|---|---|
| Decisions | Numbered ADRs in `spec/adr/`, Accepted ADRs never edited | Same |
| Oracles | `spec/`, `schema/` human-owned | Same |
| Vessel data | Separate vessel repositories (ADR-0002) | Never in this repo; the demo vessel comes from the pinned BIFROST release |
| Runtime | Rust crates, protobuf IPC | Rust crates (`drv-sim`, `simd`, `scenariod`) |
| Tools and UI | TypeScript packages (pnpm) | TypeScript packages (instructor console, scenario tools) |
| Files | YAML 1.2 core, canonical JSON, `format: holme-<name>/<major>` | Same; twin formats are `holme-twin-<name>/<major>` |
| Contracts | Versioned, breaking-change checks | Twin depends on BIFROST contracts by version: `holme-bundle/1`, `holme-tag-map/1`, `platform/v1`, gateway protocol |
| Tests | Test ladder, recorded traces | Scenario runs produce `holme-trace/1`-style traces; golden scenario results |
| Compliance | DNV clause references | Same, where the twin touches a vessel |

How the twin consumes BIFROST code (`plc-sim`, `hmi`, server crates) is an open
decision: a pinned git dependency on a BIFROST release tag (ADR-0093) is the
proposal.

## 5. Security and the vessel boundary

- BIFROST v1 has **no interface to untrusted networks** and no outbound flow
  except time (ADR-0081). The twin does not change that. In v1 the twin runs on
  shore or on a training PC, from a bundle and removable-media exports only.
- A live link from the vessel needs the HOLME gateway component of BIFROST
  ADR-0081 item 7, which carries the full untrusted-network requirement set of
  DNV Pt.6 Ch.5 Sec.21. That ADR belongs in BIFROST. The twin will be its first
  consumer and should help shape it.
- The twin never writes to a vessel.

## 6. First milestone (proposal)

Train on the demo vessel's SW cooling system:

1. Load the demo vessel bundle from a pinned BIFROST release.
2. Run controller `PLC1` in `plc-sim` with an injected `PlatformImage`.
3. A first-order SW cooling process model bound to `PLC1_AI1` and the pump I/O.
4. `drv-sim` feeding BIFROST's `tagd` and `alarmd`, with `gatewayd`, and the
   unmodified `packages/hmi` on the `sw-cooling` page.
5. One scenario: duty pump trips, standby pump starts through `SW_PG`, low
   suction pressure alarm; scored from the journal.
