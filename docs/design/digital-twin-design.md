# BULWARK Twin: design

_Status: draft for the owner's review. Decisions are in
[`spec/adr/`](../../spec/adr/README.md) and interfaces in
[`contracts/`](../../contracts/README.md), all Proposed._

## 1. Principle

BIFROST, HOLME's alarm and monitoring system, generates a vessel's whole
automation system (controller logic, operator screens, documents) from one
engineering model per vessel. BULWARK Twin follows the same philosophy:

> **The twin runs the vessel's own BIFROST system against simulated
> controllers and a simulated process.**

Plug and play then means:

- **No twin-specific vessel configuration.** A vessel description package from
  BIFROST is all the twin needs to know about a vessel (ADR-0001).
- **The crew trains on their own system.** Operator stations are the vessel's
  own BIFROST screens, served by the operator system host (contract
  `operator-system-host`).
- **The real logic runs.** Controller logic runs in HOLME's simulated
  controller (contract `simulated-controller`). The twin never re-implements it
  (ADR-0003).
- **The twin adds what BIFROST does not have:** the process simulation, run
  control, fault injection, an instructor console and recorded data import.

## 2. Uses

| Use | v1 | How |
|---|---|---|
| Crew training on the actual vessel | Yes | Runs with fault injection, led from the instructor console |
| Change testing | Yes | Run a new vessel description revision under the same conditions and compare the event records |
| Incident replay and diagnostics | Offline only | Import data exported on board to removable media (ADR-0004) |
| Live shadow from the vessel | Later | Needs HOLME's future gateway component |
| Cyber twin for BULWARK Secure | Later | To be scoped |

## 3. Architecture

```
                       Vessel description package (from HOLME, per vessel)
                                         │
   ┌─────────────────────────────────────┼────────────────────────────────────┐
   │ BULWARK Twin                        ▼                                    │
   │                                                                          │
   │  ┌──────────────────┐   I/O points    ┌──────────────────────────────┐   │
   │  │ Process          │◄───────────────►│ Simulated controllers        │   │
   │  │ simulation (FMU) │ module, channel │ (HOLME component)            │   │
   │  └────────▲─────────┘                 └──────────────▲───────────────┘   │
   │           │                                          │ platform faults   │
   │  ┌────────┴──────────────────────────────────────────┴───────────────┐   │
   │  │ Run control: simulated time, step, pause, speed, snapshot;        │   │
   │  │ fault injection at process, I/O and platform level                │   │
   │  └────────▲──────────────────────────────────────────────────────────┘   │
   │           │                          ┌──────────────────────────────┐    │
   │  ┌────────┴─────────┐   event record │ Operator system host         │    │
   │  │ Instructor       │◄───────────────│ (HOLME component), connected │    │
   │  │ console          │                │ to the simulated controllers │    │
   │  └──────────────────┘                └──────────────▲───────────────┘    │
   └─────────────────────────────────────────────────────┼────────────────────┘
                                                         │
                                           Trainees' operator stations (browser)
```

The simulated controllers and the operator system host are HOLME components
behind contracts. Everything else is built in this repository.

### 3.1 Run control
- One process owns simulated time. Each step advances the process simulation
  and every simulated controller by the same `dt`, exchanging I/O values at the
  step boundary.
- Pause, single step, faster or slower than real time, snapshot and restore of
  the whole run (process, controllers, operator system) together.
- Deterministic: the same package, inputs and faults give the same event record.

### 3.2 Process simulation
- Process models are FMUs (FMI 2/3), co-simulated with the Open Simulation
  Platform's `libcosim` or FMPy.
- A binding file per vessel maps FMU variables to I/O points and package
  registers from the vessel description, with unit conversion to the raw
  signal range.
- Fidelity grows by need: (1) recorded-data replay, (2) logic and first-order
  models, (3) physics-based models (power system, thermal), (4) calibrated
  against the vessel's recorded data.

### 3.3 Fault injection
Three levels, all from the instructor console:
- **Process**: a model variable is forced or drifts (a bearing heats up, a
  filter clogs).
- **I/O**: a channel is frozen, offset or broken, by changing the value the twin
  writes.
- **Platform**: controller hardware and network faults set through the
  simulated controller's platform conditions. The controller logic turns them
  into alarms and bad quality itself.

### 3.4 Instructor console
- Web app for run control, fault injection and following the event record of
  the operator system (alarms, acknowledgements, commands).
- Scenarios and scoring can come later on top of the same record.

## 4. Stack

| Topic | Choice |
|---|---|
| Runtime services | Rust |
| Tools and web apps | TypeScript, pnpm |
| Process models | FMI 2/3 FMUs; OSP `libcosim` or FMPy |
| Files | YAML 1.2 core schema; canonical JSON for generated files |
| Deployment | Self-hosted, offline-capable; no cloud dependency, as government customers need |
| Tests | Against contract mocks and the sample vessel; deterministic runs compared by event record |

## 5. Security and the vessel boundary
- No network connection to a vessel in v1 (ADR-0004). The twin never writes to
  a vessel system.
- Vessel data stays outside this repository (ADR-0002).
- BIFROST stays confidential: only the contracts are shared (ADR-0003).

## 6. Build order
See [work-packages.md](../work-packages.md).
