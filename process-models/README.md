# process-models

Generic process models per system type (SW cooling, fuel oil, power
generation, ...), packaged as FMI 2/3 FMUs and co-simulated (Open Simulation
Platform `libcosim`, or FMPy for a first cut). A vessel binds them to its I/O
channels with a binding file (`scenarios/demo-vessel/binding.yaml` shows the
draft shape). Units are keys of BIFROST's `schema/units.yaml`.
