# BULWARK Twin

Live digital replica of a specific vessel, for crew training on the vessel's own
systems, change testing, and later remote diagnostics and a cyber twin. Part of
HOLME Engineering's **BULWARK** suite.

BULWARK Twin is built on **BIFROST** (`Holme-Engineering-AS/holme-am`) and
follows its philosophy: the vessel's one BIFROST object model is the only
vessel input. The twin runs the vessel's generated BIFROST bundle and PLC code
against simulated controllers and a simulated process, and the crew uses the
unmodified BIFROST HMI.

> Status: design phase. No product code yet. This repository is the starting
> point for the developers who build the product.

## Start here

1. [Onboarding](docs/onboarding.md): what to read, how to set up, how BIFROST fits in.
2. [Design](docs/design/digital-twin-design.md): architecture and the reasons behind it.
3. [Architecture decision records](spec/adr/README.md): the decisions, and which are still Proposed.
4. [Work packages](docs/work-packages.md): what to build, in which order, and when each is done.
5. [Contributing](CONTRIBUTING.md): conventions for code, files, decisions and pull requests.
6. [Open points](docs/open-points.md): choices still waiting for the owner.

## Repository layout

Repository layout and working rules: see [AGENTS.md](AGENTS.md).

- `spec/adr/`: architecture decision records (human-owned)
- `schema/`: JSON Schemas of the twin's own file formats (human-owned)
- `crates/`: Rust runtime: `drv-sim`, simulation and scenario services
- `packages/`: TypeScript tools and the instructor console
- `process-models/`: generic process models (FMUs) per system type
- `docs/`: research, design and open points
