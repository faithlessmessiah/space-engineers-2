# Quarter-Meter Hinges and Rotors

The **Hinge 0.25 m** and **Rotor 0.25 m** bring Keen's native mechanical blocks to tight, quarter-meter assemblies. They use scaled versions of the stock models and have matching moving heads. They appear in the standard hinge and rotor build-menu stacks.

- **Hinge 0.25 m** pivots through the stock 180-degree range. Use it for folding sensor mounts, compact articulated arms, and deployable tools.
- **Rotor 0.25 m** provides continuous rotation, adjustable angle limits, and up to 0.05 m of vertical offset. Use it for rotating sensor platforms, miniature turntables, and tool positioning.

## Place and operate

1. Select the 0.25 m variant in the hinge or rotor stack and place the base against the supporting grid.
2. Attach quarter-meter blocks to the matching head. Confirm the moving assembly has enough clearance for its full travel.
3. Use the native mechanical terminal to set velocity, angle limits, and locking. Test unloaded first, then increase the load and speed gradually.
4. To operate the joints from a seat, assign them to a [POV Controller](POV-CONTROLLER-GUIDE.md#mechanical-axes) or [Control Junction](CONTROL-JUNCTION-GUIDE.md).

These blocks are intended for compact mechanisms. Their smaller motor-force limits reflect the reduced dimensions. Pair each with its matching quarter-meter head.

## Move to Angle

Available on supported stock and quarter-meter rotors and hinges.

1. Set the joint's **Control Velocity** to the desired movement speed.
2. In the Inspector or toolbar, choose **Move to Angle (°)**. Rotors accept 0–359.9°, hinges 0–180°, in tenth-degree steps. You can assign multiple presets for the same joint.
3. The move respects enabled limits, slows as it approaches the target, and restores its original lock state after settling. A new target requested during motion first brakes and settles the joint before reversing.
4. Use **Stop Angle Move** or deliberate manual axis input to cancel. If a physical obstruction stops the move, clear the obstruction before retrying.

[Faithless Industries player guide](README.md)
