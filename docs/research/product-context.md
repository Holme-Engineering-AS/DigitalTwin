# Product context: BULWARK and the HOLME product family

_Research notes, December 2026. Sources are public web pages; nothing here is confidential._

## HOLME Engineering AS

Norwegian engineering consultancy and R&D company (est. 2018, Holmestrand). Core
consultancy areas: power management (PMS), energy storage (ESS), integrated
automation (IAS) and autonomous maritime systems. Vessel experience includes
cruise ships, superyachts, icebreakers and expedition vessels.

Product family:

| Product | Tagline | Relevance to this repo |
|---|---|---|
| **KEEL** | Vessel Intelligence Platform | Onboard IAS integration (OPC-AE, OPC-UA, Modbus, NMEA), predictive maintenance, AI crew copilot grounded in the vessel's own manuals and history. Advisory only, no class certification needed. |
| **PILOT** | Fleet Intelligence & Optimisation | Shore-side fleet dashboard, CII / EU ETS / FuelEU compliance, voyage optimisation. Reads IAS, VDR and bridge data via APIs, OPC bridge or satellite feeds. |
| **BULWARK** | Maritime Cyber Security & Digital Twin Suite | **This repo.** |
| **REFIT** | Modular Retrofit & Hybrid Power | Retrofit and hybrid power solutions. |

## BULWARK

BULWARK is sold as two linked products:

- **BULWARK Secure**: managed cyber security for vessel-to-shore communications.
  OT network monitoring, intrusion detection, firewall management and incident
  response, delivered fully remotely.
- **BULWARK Twin**: a live digital replica of a specific vessel, rebuilt from
  its own telemetry. Stated uses:
  1. Remote diagnostics.
  2. Testing changes before they reach the ship.
  3. Training crew on their actual vessel's equipment, layout and failure modes.
- The **KEEL AI copilot** can be overlaid on the twin to make it an interactive
  training environment.

Target market:

- Government fleets (coast guards, navies, maritime authorities) operating
  icebreakers, patrol vessels and research ships.
- Commercial operators that must meet **IACS UR E26/E27** cyber resilience
  requirements.

The public page gives no specs, protocols, certifications or customers.

## BIFROST (holme-am)

`Holme-Engineering-AS/holme-am`: Bridge Interface For Real-time Onboard
Supervision & Telemetry, the operator layer of HOLME's marine alarm and
monitoring system. Architecture gate G0 passed 2026-11-12; 130+ ADRs.

- **Philosophy**: one YAML object model per vessel; controller code, HMI,
  documents and tests are all generated from it. Contracts are fixed in ADRs
  before code. `spec/`, `schema/`, `alarm-ref/` and goldens are human-owned
  oracles. Vessel data lives in separate vessel repositories that pin a product
  release.
- **Stack**: Rust server crates (`tagd`, `alarmd`, `journald`, `histd`,
  `gatewayd`, `redund`), TypeScript generator, HMI (Canvas 2D + Solid) and
  engineering workspace, protobuf IPC and gateway protocol, Beckhoff CX5240 with
  TwinCAT/BSD controllers and a portable IEC 61131-3 PLC library, `plc-sim`
  offline ST interpreter.
- **Integration points for the twin**: the vessel bundle (ADR-0096), tag maps
  (ADR-0097), driver contract (ADR-0025), `platform/v1` platform image
  (ADR-0089), gateway protocol (ADR-0034, ADR-0111), journal (ADR-0021),
  historian (ADR-0050), demo vessel in `examples/demo-vessel/`.
- **Security boundary**: no interface to untrusted networks in v1, no remote
  diagnostics, journal export on removable media only (ADR-0081). A later HOLME
  gateway component will carry remote access.
- **Compliance**: DNV Pt.4 Ch.9, Pt.4 Ch.8, Pt.6 Ch.5 Sec.21 (SP1), E0 and
  UR E27 allocation are recorded clause by clause in ADRs.

## Regulatory and standards landscape

- **IACS UR E26** (cyber resilience of ships) and **UR E27** (cyber resilience of
  onboard systems and equipment). Mandatory for new ships contracted from
  1 July 2024. E26 expects an inventory of computer-based systems (CBS), security
  zones and conduits, network segregation, detection, response and recovery.
  A twin that connects to OT networks is itself a CBS crossing a zone boundary,
  so its onboard footprint has to be designed with E26 in mind.
- **DNV class rules**: DNV implements E26/E27 in its rules (Pt.4 Ch.9 for control
  and monitoring systems). Use the project's DNV rule-check skill to verify
  design decisions against specific clauses.
- **ISO 19847 / ISO 19848** (not adopted; BIFROST object keys are the naming): shipboard data servers and standard data for
  shipboard machinery and equipment. DNV's Vessel Information Structure (VIS)
  and naming rules give a standard way to name data channels and assets.
  See <https://docs.vista.dnv.com/docs/standards/iso-19848>.
- **IEC 61162 (NMEA 0183/2000, 61162-450)**: navigation and bridge data.
- **IEC 62443**: industrial cyber security, the basis of UR E27.

## Relevant open source

- **Open Simulation Platform (OSP)**: FMI-based co-simulation for maritime
  systems, from a Norwegian JIP (DNV, Kongsberg, SINTEF, NTNU). `libcosim` is
  the core engine. <https://open-simulation-platform.github.io>
- **FMI / FMU**: tool-neutral standard for packaging simulation models.

## Sources

- <https://www.holme-engineering.com/products/bulwark>
- <https://www.holme-engineering.com/products/keel>
- <https://www.holme-engineering.com/products/pilot>
- <https://www.holme-engineering.com/>
- <https://www.pentestpartners.com/security-blog/iacs-ur-e26-and-e27-guidance/>
- <https://ww2.eagle.org/en/rules-and-resources/regulatory-updates/regulatory-news-articles/IACS-Unified-Requirements-on-Cyber-Resilience.html>
- <https://www.dnv.com/expert-story/maritime-impact/Open-Simulation-Platform-the-next-generation-of-digital-twins.html>
- <https://docs.vista.dnv.com/docs/standards/vis>
