# Event-based vehicle state machine

All UI handlers enqueue events. A 33 ms UI timer drains the queue in order, applies the reducer, then sends one elapsed-time Tick. It never sleeps during a transition. Only the reducer owns vehicle state, and the renderer reads the same state for every instrument.

```mermaid
stateDiagram-v2
    [*] --> Off
    Off --> IgnitionOn: Ignition / begin 2.8 s lamp check
    IgnitionOn --> Cranking: StartStop [brake and P/N]
    Cranking --> Running: Tick [0.9 s elapsed]
    Running --> IgnitionOn: StartStop [speed <= 1]
    IgnitionOn --> Off: Ignition [speed <= 1]
    Running --> Off: Ignition [speed <= 1]
    Cranking --> Off: Ignition [speed <= 1]
```

Lamp test is an orthogonal timed condition. It illuminates the warning icons while ignition is active and before its deadline. At the deadline healthy icons are omitted entirely from the renderer, so no gray/yellow ghost is left behind. Active faults continue to illuminate their icons. Oil pressure and alternator lamps remain on with ignition on and engine stopped.

| Condition | Indication | Recovery |
|---|---|---|
| Engine fault | Amber engine icon | Clear injected fault |
| Misfire | Flashing amber engine icon | Clear injected fault |
| Coolant ≥115 / ≥125°C | Amber / red temperature icon | At or below 110°C |
| Oil ≥130 / ≥145°C | Amber / red oil-temperature icon | At or below 125°C |
| Running oil pressure <1 bar | Red oil icon | Pressure ≥1 bar |
| Fuel ≤12% | Amber fuel icon | Fuel ≥15% |
| Running voltage <12.2V | Red battery icon | Voltage ≥12.6V |
| Any tire <2.1 bar | Amber tire icon | All tires ≥2.25 bar |
| Belt not fastened | Red belt icon | Fasten belt |
| Parking brake applied | Red parking icon | Release parking brake |
| Door open | Amber at rest / red moving | Close door |
| ABS / DSC / airbag injected fault | Amber / amber / red | Clear fault |
| Turn signal / hazard | Blinking green arrow(s) | Toggle off |
| Low / high beam | Green / blue lamp icon | Toggle off |

These are simulator defaults, not official BMW diagnostic specifications. Sound is optional. Reset produces a consistent Off state with normal sensors, P selected, belt and brake pedal active, and parking brake applied.

## Integration surface

The control exposes `Trigger(action)`, `SetVehicleValue(name,value)`, and `GetSnapshot()` for future .NET invoke/property nodes in LabVIEW. External events enter the same locked FIFO queue as UI inputs. A future CAN/DAQ adapter should enqueue telemetry through this interface rather than manipulating rendered instruments separately.

The native host currently retains an Event Structure from the prepared display VI. Vehicle event handling and warning logic are implemented in the included .NET source, rather than inside that graphical structure. Native embedding and shutdown verification are pending.
