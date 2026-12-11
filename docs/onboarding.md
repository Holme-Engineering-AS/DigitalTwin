# Onboarding

For developers starting on BULWARK Twin. Read this first.

## 1. What you are building

BULWARK Twin is a digital twin of a vessel's alarm, monitoring and control
system. It runs the vessel's own automation system against simulated
controllers and a simulated process, so that crews can train on their own
vessel and engineers can test changes before they go aboard.

## 2. How BIFROST fits in

BIFROST is HOLME's alarm and monitoring system. HOLME uses it to generate each
vessel's controller logic and operator screens from one engineering model per
vessel. BIFROST is HOLME-internal: you will not see its source or documents,
and you do not need them.

HOLME provides three components, each behind a contract in
[`contracts/`](../contracts/README.md):

- **Vessel description**: what is on the vessel: controllers, objects, I/O
  points, alarms, operator stations.
- **Simulated controller**: runs one controller's real logic in simulated time.
  You set its inputs and platform conditions and read its outputs.
- **Operator system host**: runs the vessel's operator screens against the
  simulated controllers and gives you a record of alarms and operator actions.

You build everything else: process simulation, run control, fault injection,
the instructor console, recorded data import and packaging.

Until the real components are delivered, you build and test against mocks you
write from the contracts. The contracts are the whole truth about BIFROST for
this project. If you need something they do not give, propose a contract change
(see [CONTRIBUTING](../CONTRIBUTING.md)).

## 3. Reading list

1. [README](../README.md) and [AGENTS.md](../AGENTS.md).
2. [Design](design/digital-twin-design.md).
3. [Contracts](../contracts/README.md), all four files.
4. [ADRs 0001 to 0005](../spec/adr/README.md).
5. [Work packages](work-packages.md) and [CONTRIBUTING](../CONTRIBUTING.md).
6. [Product context](research/product-context.md): BULWARK, HOLME's other
   products, and the regulations that apply.

Outside reading that helps:
- FMI standard (fmi-standard.org) and the Open Simulation Platform
  (open-simulation-platform.github.io).
- NAMUR NE 107 status categories.
- IACS UR E26 and E27 on cyber resilience of ships.

## 4. Set up

Work package 1 sets up the workspace, toolchains and CI. Until then there is
nothing to build.

## 5. Where to start

Start with work package 0 in [work-packages.md](work-packages.md): review the
Proposed ADRs and contracts with HOLME and get them Accepted. Then take the
packages in order. Each one names the ADRs and contracts it needs and when it
is done.

## 6. Who decides what

- HOLME decides architecture and accepts ADRs and contracts. Propose a decision
  as a new ADR with status Proposed in a pull request.
- `contracts/`, `spec/` and `schema/` are owner-approved content. Code never
  changes them to make a test pass.
