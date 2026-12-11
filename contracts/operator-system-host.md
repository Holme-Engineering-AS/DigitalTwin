# Contract: operator system host (major version 1)

_Status: Proposed._

## Purpose
Runs the vessel's operator system (servers and operator screens) unchanged,
connected to the twin's simulated controllers, so that trainees use exactly the
screens, alarms and commands of their own vessel. HOLME provides the
component; the twin starts and stops it and reads a record of what happened.

## Lifecycle

| Operation | Effect |
|---|---|
| `start(vesselDescription, controllers)` | Starts the operator system for the package, connected to the given simulated controller instances. |
| `stationUrl(stationKey)` → URL | Where a trainee's browser opens that operator station. |
| `stop()` | Stops it. |
| `snapshot()` / `restore(bytes)` | Operator system state (alarm states, acknowledgements, operator sessions), taken and restored together with the controllers' snapshots. |

The operator system follows the twin's simulated time: it runs only as far as
the controllers have been stepped.

## Event record
`events(since)` → `[{ time, kind, objectKey?, alarmId?, station?, user?, detail }]`, read-only.

| `kind` | Meaning |
|---|---|
| `alarmRaised`, `alarmCleared` | Alarm condition on or off |
| `alarmAcknowledged` | With station and user |
| `command` | Operator command with station, user, object and result |
| `login`, `logout` | Operator session |
| `controlTransfer` | Command location moved between stations |

The instructor console and later scoring read this record. Its fields are only
added to within the major version.

## Rules
1. The twin never sends commands on behalf of a trainee. Commands come from the
   operator screens only.
2. Nothing in this component connects to a vessel or to any network other than
   the twin's own host.
