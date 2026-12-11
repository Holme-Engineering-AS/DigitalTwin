# BULWARK Twin

Live digital replica of a specific vessel's alarm, monitoring and control
system, for crew training on their own vessel and for testing changes before
they go aboard. Part of HOLME Engineering's **BULWARK** suite.

BULWARK Twin is built on **BIFROST**, HOLME's alarm and monitoring system. The
twin runs a vessel's own BIFROST configuration against simulated controllers
and a simulated process, and the crew uses the vessel's own BIFROST operator
screens. BIFROST itself is HOLME-internal: this repository reaches it only
through the interface contracts in [`contracts/`](contracts/README.md).

> Status: design phase. No product code yet.

## Start here

1. [Onboarding](docs/onboarding.md): what the twin is, how it relates to BIFROST, where to start.
2. [Design](docs/design/digital-twin-design.md): architecture and the reasons behind it.
3. [Interface contracts](contracts/README.md): everything the twin may rely on from BIFROST.
4. [Architecture decision records](spec/adr/README.md): the decisions, and which are still Proposed.
5. [Work packages](docs/work-packages.md): what to build, in which order, and when each is done.
6. [Contributing](CONTRIBUTING.md): conventions for code, files, decisions and pull requests.
7. [Open points](docs/open-points.md): choices still waiting for the owner.

## Repository layout

- `contracts/`: the interfaces between the twin and BIFROST components (owner-approved)
- `spec/adr/`: architecture decision records (owner-approved)
- `schema/`: JSON Schemas of the twin's own file formats (owner-approved)
- `crates/`: Rust runtime services
- `packages/`: TypeScript tools and the instructor console
- `process-models/`: generic process models (FMUs) per system type
- `docs/`: onboarding, design, work packages, open points, research
