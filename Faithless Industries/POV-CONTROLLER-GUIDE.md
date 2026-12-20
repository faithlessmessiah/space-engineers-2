# POV Controller

1. Place a **POV Controller** where you want the viewpoint. It faces out from the side with the control box.
2. Drag it into a cockpit or control-seat toolbar slot and choose **Enter POV**. Activate that slot while seated.
3. Add more **Enter POV** slots to the same toolbar page. In POV, press **[** or **]** to cycle through usable POV Controllers and POV Connectors in slot order. The name above the toolbar follows the active block, including any name you’ve given it.
4. Scroll for up to **3×** zoom in the POV Controller. Press **Esc** to return to the cockpit view while staying seated.

### Choose what the controls do

Set **Control** in the controller’s terminal to choose how **Enter POV** behaves. Both settings use the controller’s viewpoint.

- **Custom** uses your assigned mechanical axes and the POV Controller’s own toolbar. Leave the assignments empty for a camera-only setup. Hold **Alt** and move the mouse for free look, double-tap **Alt** to recenter, or press **K** to open the active controller’s Control Panel.
- **Ship** uses the normal cockpit flight controls while you look through the POV Controller. The seat toolbar stays available. Under **Control Orientation**, choose **Ship** to fly relative to the cockpit or **Controller** to fly relative to the camera mount. For example, with a right-facing controller and **Controller** selected, pressing forward moves the ship toward the right-facing mount. Hold **Alt** and move the mouse to look around without steering the ship. Thrust still follows the selected orientation. Release **Alt** to resume mouse steering, or double-tap it to recenter the view.

### Operate a controller from the cockpit with Control Only

1. Configure the POV Controller’s mechanical bindings and its own toolbar, then drag the controller onto a cockpit or control-seat toolbar slot and choose **Control Only**.
2. Press the assigned slot while seated. The cockpit camera stays in place while movement, mouse aim, and the action toolbar operate the selected controller’s custom bindings. The active controller’s name appears with **Control Only** near the toolbar.
3. Hold the stock free-look modifier, **Alt** by default, to look around the cockpit while mouse aim pauses on the controller. Release it to resume controller aim. The other controller bindings remain active.
4. Press the original cockpit slot again or press **Esc** to give controls back to the ship. The number key for the original slot is reserved for exit while Control Only is active. Other slot keys run the controller’s toolbar actions.

### Mechanical axes

With **Control** set to **Custom**, open **Control Options**, choose an axis, select a compatible item in **Available Blocks**, and click **Add Block**.

- **Yaw and Pitch** use mouse movement with their own sensitivity and inversion options.
- **Roll** uses **Q/E**. **Strafe** uses **A/D**.
- **Up/Down** uses **Space/C**. **Forward/Back** uses **W/S**.
- Each target uses its own **Control Velocity**. A value of zero keeps the target still. Hold **Shift** for half speed.
- **Smoothing** sets a ramp time from 0 to 1 second. Zero gives immediate response. Reversals ease through zero and releasing input stops the movement command immediately.
- **Lock on Stop** holds a joint about a quarter second after input stops. Leaving the seat stops the command and allows a pending automatic hold to finish. Taking control and commanding movement releases the automatic hold. Manually locked joints still need a manual unlock.

For a crane, use **Control Only** to retain the cockpit view and give a [POV LCD](POV-LCD-GUIDE.md) a dedicated tool camera. If the tool uses several actuators together, bind them as a [Control Junction](CONTROL-JUNCTION-GUIDE.md).

[Faithless Industries player guide](README.md)
