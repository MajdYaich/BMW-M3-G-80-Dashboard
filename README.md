# BMW M3 G80 interactive cockpit

This is a live G80 M View-inspired simulator, with a central gear/speed display, mirrored tachometer bands, shift lights, engine instruments, M setup display, warning icons, and direct vehicle controls. The instruments are drawn in code, with no static cockpit photo.

## Current status

The Windows simulator and .NET control are built and tested. The native LabVIEW host VI has been prepared, and an empty .NET container has been placed in the current LabVIEW editing session. **Embedding the control is awaiting selection in LabVIEW's open “Select .NET Control” dialog. The saved host VI is not yet the completed cockpit.**

The automation helper could not activate that modal dialog, so native LabVIEW integration and a clean reload test remain unverified. Do not use the old AMG project as the new cockpit.

## Try the working simulator

Open `M3Cockpit.exe`. It uses the exact same control and vehicle-state implementation as `M3Cockpit.dll`.

1. Click **IGNITION OFF** to turn ignition on. The lamp check lasts 2.8 seconds.
2. Leave **BRAKE** engaged and the gearbox in P, then click **START ENGINE**.
3. Click **PARK** to release the parking brake, then choose **D**.
4. Change speed, RPM, temperatures, fuel, voltage, oil pressure, and outside temperature using sliders or numeric inputs. **DEMO** animates a simulated drive.
5. Open **FAULT INJECTION** to toggle engine, misfire, ABS, airbag and DSC faults and adjust each tire pressure.
6. **CLEAR FAULTS** clears injected faults. **NORMAL SENSORS** restores normal sensor values. Actual sensor warnings remain until their conditions recover.
7. **EVENT LOG** shows transitions and commands. **LAMP TEST** repeats the timed self-test. **RESET** returns to the safe off state.

Speed is intentionally held at zero before engine start, in P/N, or with the parking brake applied. Stop the car before selecting P/R or switching the engine/ignition off. Sound is off by default and can be enabled.

## Finish the LabVIEW control selection

In the currently open **Select .NET Control** dialog:

1. Click **Browse…** and select `M3Cockpit.dll` in this folder.
2. Expand **M3LabView** and choose **CockpitControl**, then click **OK**.
3. The control's preferred size is 1420 × 880; leave container autosizing enabled. Position it at the top-left of the front panel.
4. Save `BMW M3 Cockpit.vi`. The prepared host contains a native Event Structure to hold the VI in run mode. The legacy Stop control can stop that host loop.

The remaining integration work is to tidy the host panel and diagram, configure window sizing and shutdown, then verify reopening and interaction in LabVIEW. The standalone preview is fully usable without these steps.

## Implementation

This is a hybrid LabVIEW/.NET design, **not a pure graphical-G implementation**. `VehicleState.cs` contains the explicit state machine. `CockpitControl.cs` contains the event queue, input controls, timing and rendering. LabVIEW hosts the WinForms control; it does not own the vehicle reducer. The old separate template controller is not used.

`M3Cockpit.dll` targets Windows .NET Framework 4 and x86 to match LabVIEW 2015 32-bit. Keep the DLL beside the VI. All application source is included. Rebuild using `source/build.ps1`.

## Validation

`tests/StateMachineTests.cs` verifies 44 behaviors, including startup timing, transparent healthy lamps, oil/alternator behavior, start and gearbox interlocks, fault injection and recovery, hysteresis, blink timing, reverse speed, demo updates and reset. `tests/RenderPreview.cs` renders running and warning examples from the same control.

The warning timings and thresholds are documented simulation choices, not BMW calibration data. This package simulates values; it does not communicate with a real car or CAN interface.

## Design references

- BMW's 2021 M3/M4 release describes M View, the tachometer/shift lights, central digital speed and gear, and selectable engine/vehicle readings: https://www.press.bmwgroup.com/usa/article/detail/T0317577EN_US/the-new-2021-bmw-m3-sedan-and-m4-coupe
- The rendered design is inspired by the G80 layout and is not a pixel-for-pixel reproduction of BMW firmware.
