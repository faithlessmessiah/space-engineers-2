# Quarter-Meter Piston

The **Quarter-Meter Piston** is a compact linear actuator sized to move a quarter-meter block. Its base is centered on a single quarter-meter grid cell. The block definition allows up to **1.75 m** of extension. This is useful for compact latches, sensor mounts, and short-travel tools that need the surrounding grid cells for other hardware.

## Place and operate it

1. Search for **Quarter-Meter Piston** in the build menu. Place the base on one cell with the head facing the intended direction of travel.
2. Attach the moving block to the head. In the piston’s terminal, set a low velocity and travel limits that fit the mechanism.
3. Extend and retract it first with no load. Check that the base holds on the intended cell and that the head and moving block have clearance throughout the stroke before adding the working load.
4. For seated operation, assign the piston to an axis on a [POV Controller](POV-CONTROLLER-GUIDE.md#mechanical-axes) or to a [Control Junction](CONTROL-JUNCTION-GUIDE.md). Use **Shift** for half-speed positioning.

The centered mounting geometry has been built and loaded. Full-stroke in-game verification under load remains open. The 1.75 m value is the definition’s travel limit.

[Faithless Industries player guide](README.md)
