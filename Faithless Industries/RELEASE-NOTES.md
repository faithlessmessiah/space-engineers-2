# Faithless Industries release notes

[Player guide](README.md)

## 1.1.0

- Added **POV Connectors** in 0.5 m and 1.5 m sizes. Each retains the corresponding stock connector’s behavior and adds one Glass and two Electronic Parts to its recipe.
- Added **Ship** control to the **POV Controller**. Fly with the normal cockpit controls while looking through the controller. Choose **Ship** or **Controller** under **Control Orientation**. **Custom** keeps the controller’s mechanical assignments and dedicated toolbar.
- The POV Connector uses **Enter POV** to look straight out from the docking face. Its **Control Orientation** setting switches between the cockpit’s axes and the connector’s facing.
- The bracket keys cycle through POV Controllers and POV Connectors on the same seat toolbar page. The HUD shows the selected block’s name, and **Esc** returns you to the cockpit. A POV on a detached grid becomes usable again when you reconnect.
- Fixed camera jumping on hinge-mounted subgrids by using the game’s parent-relative motion interpolation during an eligible subgrid POV in a local world.

## 0.1.0

First standalone release under the Faithless Industries name.

- **POV Controller** adds seat-toolbar camera entry and cycling, scroll-wheel zoom, Alt free look and recenter, and a shortcut to the active controller's settings. The HUD identifies the active camera by name.
- **Control Junction** groups hinges, rotors, and pistons. Six-axis assignments and junction movement respect Control Velocity, with optional smoothing, Shift half speed, and Lock on Stop.
- **Weapons Junction** activates from a POV toolbar, cockpit, or control seat. It includes four firing modes, configurable sequence order and delay, Latching Fire, and manual, idle, or empty-magazine reload.
- Controller settings, target bindings, and toolbar layouts save with the world. Supported copy and paste operations preserve slot positions and resolve targets on the destination ship.
- The download bundles the compiled plugin and block content with the **Start Faithless Industries.cmd** launcher. The previous POV Controller project ID and block IDs are retained for existing saves.
