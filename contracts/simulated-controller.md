# Contract: simulated controller (major version 1)

_Status: Proposed._

## Purpose
Runs one controller of the vessel with its real controller logic, in simulated
time, so that the twin can drive its inputs from the process simulation, read
its outputs, and inject platform faults. HOLME provides the component; the twin
creates one instance per controller of the vessel description.

## Lifecycle

| Operation | Effect |
|---|---|
| `create(vesselDescription, controllerKey)` | Loads the controller's logic for that vessel package. Fails if the package's contract version or hash is not supported. |
| `step(dt)` | Advances simulated time by `dt` and runs every controller cycle that falls in it. Deterministic: the same inputs and steps give the same outputs. |
| `snapshot()` → bytes | Full controller state, opaque. |
| `restore(bytes)` | Returns to a snapshot taken from the same package. |
| `cycleTime()` | The controller's cycle time. |

## I/O

| Operation | Effect |
|---|---|
| `setInput(module, channel, value)` | Digital `bool`, or analog raw value in the point's `range` and `unit`. Held until changed. |
| `getOutput(module, channel)` → value | Current output value. |
| `setPackageRegister(link, register, value)` / `getPackageRegister(link, register)` | Same for field bus devices simulated by the twin. |

## Platform conditions
Faults of the controller's own hardware and network, which the controller logic
detects and turns into alarms and bad quality. The twin sets them; it never
computes their effects.

| Condition | Values |
|---|---|
| `channelQuality(module, channel)` | NE 107 category, for example `Failure` for a wire break |
| `moduleOk(module)` | `true` or `false` |
| `ioNetworkOk` | `true` or `false` |
| `controlNetworkOk(network)` | per control network, `true` or `false` |
| `clockSynced` | `true` or `false` |
| `powerSupplyOk` | `true` or `false` |
| `redundancy` | `single`, or for a redundant pair: `switchover` (trigger), `partnerLost` (`true`/`false`) |

`setCondition(name, args, value)` takes effect at the next cycle.

## Rules
1. The component never touches anything outside its instance: no network, no
   file writes other than those the twin asks for.
2. All values the controller publishes to the operator system go through the
   operator system host contract; the twin reads only I/O.
