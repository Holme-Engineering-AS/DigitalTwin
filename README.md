# BULWARK Twin

Live digital replica of a specific vessel, for crew training on the vessel's own
systems, change testing, and later remote diagnostics and a cyber twin. Part of
HOLME Engineering's **BULWARK** suite.

BULWARK Twin is built on **BIFROST** (`Holme-Engineering-AS/holme-am`) and
follows its philosophy: the vessel's one BIFROST object model is the only
vessel input. The twin runs the vessel's generated BIFROST bundle and PLC code
against simulated controllers and a simulated process, and the crew uses the
unmodified BIFROST HMI.

> Status: design phase. No product code yet. Start with the
> [design](docs/design/digital-twin-design.md) and the
> [architecture decision records](spec/adr/README.md).

## Repository layout

Repository layout and working rules: see [AGENTS.md](AGENTS.md).

- `spec/adr/`: architecture decision records (human-owned)
- `schema/`: JSON Schemas of the twin's own file formats (human-owned)
- `crates/`: Rust runtime: `drv-sim`, simulation and scenario services
- `packages/`: TypeScript tools and the instructor console
- `process-models/`: generic process models (FMUs) per system type
- `scenarios/demo-vessel/`: bindings and scenarios for BIFROST's demo vessel
- `docs/`: research, design and open points
