# Onboarding

For developers starting on BULWARK Twin. Read this first. Expect about a day
before you write any code.

## 1. What you are building

BULWARK Twin is a digital twin of a vessel's alarm, monitoring and control
system. It runs the vessel's own BIFROST system (generated controller code,
server processes and HMI) against simulated controllers and a simulated
process, so that crews can train on their own vessel and engineers can test
changes before they go aboard.

The twin is built **on** BIFROST, not next to it. Most of what the crew sees and
most of the logic come from BIFROST unchanged. The twin adds:

- the simulated controllers and their driver,
- the process simulation that drives the I/O,
- fault injection, run control and later scenarios,
- an instructor console.

See the [design](design/digital-twin-design.md) for the architecture.

## 2. BIFROST in ten minutes

BIFROST is HOLME's alarm and monitoring system, in the private repository
`Holme-Engineering-AS/holme-am`. Ask the owner for read access.

- **One model, everything generated.** A vessel is one YAML object model
  (`vessel.yaml`, `groups.yaml`, `objects/*.yaml`, `pages/`) in its own vessel
  repository. `holme gen` turns it into PLC code, the server's runtime
  configuration, HMI pages and class documents.
- **The bundle** (`holme gen --out <dir>`) is what the runtime reads:
  `manifest.json`, `vessel.json`, `tagmap/<CONTROLLER>.json`,
  `alarm-list.json`, `pages/`, `hmi/theme-tokens.json`. It is the twin's only
  vessel input (twin ADR-0001).
- **Runtime**: Rust processes per server node (`tagd`, `alarmd`, `journald`,
  `histd`, `gatewayd`, `redund`, and one driver per controller), protobuf IPC.
- **HMI**: `packages/hmi`, TypeScript, Canvas 2D and Solid. It talks to
  `gatewayd` over WebSocket with protobuf.
- **Controllers**: Beckhoff CX5240 running a portable IEC 61131-3 library
  (`plc/`). `packages/plc-sim` interprets that library offline, which is what
  the twin's simulated controllers build on.
- **Decisions**: 130+ ADRs in `spec/adr/`. They are the contracts. Code follows
  Accepted ADRs.

## 3. Reading list

In this order:

**This repository**
1. [README](../README.md) and [AGENTS.md](../AGENTS.md).
2. [Design](design/digital-twin-design.md).
3. Twin ADRs 0001 to 0005 in [`spec/adr/`](../spec/adr/README.md).
4. [Work packages](work-packages.md) and [CONTRIBUTING](../CONTRIBUTING.md).

**BIFROST (`holme-am`)**
1. `README.md`, `AGENTS.md`, `packages/README.md`, `crates/README.md`.
2. `examples/demo-vessel/`: the reference vessel. All twin development and
   tests use it.
3. The ADRs the twin depends on:

| BIFROST ADR | Why it matters to the twin |
|---|---|
| 0002 | Product repository vs vessel repositories; the twin follows the same split |
| 0014, 0017 | Identifiers and units; never use `ObjIndex` across bundles |
| 0025 | Server process model and the driver contract `drv-sim` implements |
| 0029, 0092 | Test ladder and trace format; the twin's tests reuse them |
| 0034, 0111, 0126, 0129 | Gateway protocol the HMI uses to reach the twin |
| 0050, 0021 | Historian and journal; replay and scoring read them |
| 0057, 0117 | Vessel model files and I/O addressing; process bindings use it |
| 0078, 0089, 0103 | Portable PLC library, `platform/v1` PlatformImage, generated PLC code |
| 0081, 0083 | No interface to untrusted networks in v1; why the twin has no vessel link |
| 0093, 0096, 0097 | Release tags, bundle layout, tag map |

## 4. Set up

Toolchain versions follow the pinned BIFROST release: the Rust version in
`holme-am/rust-toolchain.toml`, Node and pnpm as in the `holme-am` CI
workflows (Node 22.23.4, pnpm 10.28.0 at the time of writing).

Clone both repositories side by side:

```sh
git clone https://github.com/Holme-Engineering-AS/DigitalTwin
git clone https://github.com/Holme-Engineering-AS/holme-am
```

Build the demo vessel bundle and run the BIFROST HMI on its built-in simulated
plant (`DemoLink`), to see what the twin will drive:

```sh
cd holme-am/packages/gen && pnpm install && pnpm build
node dist/src/cli.js gen ../../examples/demo-vessel --locked --out /tmp/bundle
cd ../hmi && pnpm install
HOLME_BUNDLE=/tmp/bundle pnpm dev   # http://localhost:5173/?station=OS_ECR1&page=sw-cooling
```

Run the PLC library tests on `plc-sim`, the interpreter the simulated
controllers start from:

```sh
cd holme-am/packages/plc-sim && pnpm install && pnpm test
```

These commands come from the BIFROST package READMEs. If they have changed,
those READMEs are right and this page is out of date.

## 5. Where to start

Start with work package 0 in [work-packages.md](work-packages.md): review the
Proposed ADRs with the owner and get them Accepted. Then take the packages in
order. Each one names the ADRs it needs and when it is done.

## 6. Who decides what

- The owner (HOLME) decides architecture and accepts ADRs. Propose a decision
  as a new ADR with status Proposed in a pull request.
- `spec/` and `schema/` are owner-approved content. Code never changes them to
  make a test pass.
- Changes BIFROST needs (a new driver hook, an export format, the HOLME gateway)
  are proposed in `holme-am` through its own ADR process, never patched into a
  copy here.
