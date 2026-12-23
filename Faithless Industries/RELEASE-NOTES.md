# Faithless Industries release notes

[Player guide](README.md)

## 1.2.5 · December 22, 2026

### Live POV cameras and LCD displays

- **All Cameras.** A dynamic camera selection follows the connected ship, including newly connected and disconnected grids. Use manual Cycle LCD POV or each display's existing automatic interval.
- **Relative Default Zoom.** Each LCD surface has a saved initial level from 0–20, with new and older unconfigured displays starting at 5. Select Camera for Zoom in Control Only, then scroll to use up to 20× optical magnification across displays viewing that camera. Each screen retains its last level during the session across control-state changes. Titles show the signed adjustment from the saved starting level, with no suffix at the default. A toolbar, timer or Event Controller can set the baseline.
- **Independent inputs.** Zoom-camera selection keeps the active Weapons Junction available. Mouse aim, weapon firing and wheel zoom can operate together. Direct first-person POV zoom extends to 10×.
- **Aiming Sight.** An optional source-camera setting adds a centered aiming sight to every live LCD showing that camera.
- **Picture stability.** Preserves exposure history when changing magnification, and corrects orbital low-light exposure so the selected phosphor palette can appear in space.
- **Details Copy/Paste.** Compatible standalone LCDs and seat displays copy camera selections, current source, per-source rotation, brightness, night vision, titles, refresh, cycling and saved zoom settings by surface. Camera references remain limited to accessible grids.

### Remote operation and mechanical controls

- **Move to Angle.** Rotor presets cover 0–359.9° and hinge presets 0–180° in tenths of a degree. Set several independent presets for the same joint in the terminal or toolbar, and use Stop Angle Move to cancel. Moves use Control Velocity, respect enabled limits, slow near the target, stop before reversal and restore the original lock state.
- **Mechanical stability.** Independent yaw and pitch input and automatic locking, coordinated native constraint transitions, idle-axis stabilization, and obstruction detection reduce stalls and oscillation. A rotor with disabled limits is repaired if its effective native bounds were still finite. Manual locks remain under the operator's control. Idle controls preserve the configured velocities of unrelated actuators, including pistons.
- **Clipboard and terminal usability.** Matching Weapons Junctions and Control Junctions copy their settings. Physical control panels initially select the attached controllable block while retaining the whole grid list. The unassigned controller prompt is now Select Control Axis….
- **Validation.** Prior private copied-world tests exercised simultaneous turret axes, independent angle presets, lock restoration, piston velocity preservation, and obstruction handling. Native renderer shutdown and grid-replication crashes remain under investigation.

### Released content

- **Antenna 2 m** with 20 kW draw and a target mass of 60 kg; **Antenna (Slim Mast) 1.5 m** with 15 kW draw and a single quarter-meter mounting contact. Both use stock antenna functionality.
- **G.H.O.S.T. Plate 2.5 m** now offers underside mounting for stacking.
- The public inventory totals **36 block definitions and three bundled blueprints**. See the [illustrated feature list](README.md) and [complete inventory](BLOCK-AND-BLUEPRINT-INVENTORY-GUIDE.md).

## 1.2.4 · December 22, 2026

- **Quarter-meter Spotlight visual fix.** Removed all nine face louvers from the intact, damaged and fractured models and updated its build-menu icon. Brightness, beam, color, power and mounting behavior are retained. Existing saved blocks use the same definition. See the [illustrated feature guide](README.md#propulsion-power-and-utility).

This maintenance release retains the 1.2.3 public block and blueprint inventory.

## 1.2.3 · December 20, 2026

Expanded GHOST surface handling, cockpit cameras, compact vehicles, building blocks, and the bundled blueprint library.

**Package revision:** The three experimental Multi-Thrusters have been withdrawn while their directional control and crash behavior are investigated. If you installed the original 1.2.3 download and placed a Multi-Thruster, remove those blocks using that original installation before opening the save with the revised package. Keep a backup of the world.

#### GHOST Plates and cargo operations

- **Moving ship surfaces.** GHOST Plates detect independent moving grids as well as static grids and terrain. Clearance braking, lateral dampening, yaw damping and parking use the deck's local motion. Own-grid and physically attached grid surfaces are excluded, including mechanical joints, connected connectors and magnetic locks.
- **Surface Attraction.** Select Off, Zero G or All Conditions, with adjustable Attraction Strength from 0–10. The field pulls the craft carrying the plate toward a sensed surface, within GEL Reach and above the selected target. Pull acts through the craft's center of mass. Pull Dampening is enabled by default and controls the distance taper. Turning it off maintains a stronger final docking pull while approach-speed limiting still applies.
- **Zero GEL Thickness.** A zero-meter target allows a pull-only docking approach without repulsive lift or approach braking. The landing gear or connector completes the final capture.
- **Parking in space.** Lower on Park can draw the craft toward the surface when attraction is enabled in zero gravity. While lowering, it blocks manual thrust until the pilot cancels Park or the craft settles and locks. Park settling uses surface-relative velocity for moving decks.
- **Operational lighting and defaults.** Powered plates retain a faint blue glow while coupled to a surface, even at low lift. New plates use the size-specific clearance and reach values, Face Offset 0, and Plate Inertial Dampening 1. The GHOST search name removes punctuation. The plate's internal toolbar is hidden, while cockpit toolbar actions remain available.
- **Docking uses.** Near-surface inertial dampening helps control the glide along a deck in zero gravity, and the field can provide adjustable bump protection or surface adhesion during precise approaches. See the [GHOST Plate guide](GHOST-PLATE-GUIDE.md).
- **Lift performance and reliability.** Identically aligned plates on the same grid can share a load-distribution calculation within each simulation tick. Corrected lift loss at valid minimum Reach, legacy gyro defaults, and a false thrust-overload warning when operating on plate support.

#### POV camera, cockpit and LCD improvements

- **Set or Cycle Night Vision.** A single Set action offers Off, Green and White. The Cycle action steps through those modes. On standalone displays, Cycle has no redundant screen argument. Cockpits and seats use a named display selection for these actions.
- **Improved terminal and toolbar controls.** POV camera settings use standard terminal sizing and spacing. The night-vision action controls use named dropdowns. The shared toolbar drag-and-drop path was corrected for empty-slot assignments.
- **Extra Large camera title and alternate title.** An additional title size is available. When Show Camera Title is on and a source is unavailable, the screen uses the configurable **Alt Title**, defaulting to **No Video Feed...**. The title retains its selected position and size.
- **Animated characters on live POV displays.** Character bodies are included in the dedicated POV render path. Corner LCD titles fall back to their default font when the saved font cannot be resolved.
- **Alt free look in Ship mode.** Hold Alt while piloting from a POV Controller or POV Connector to look around without steering the ship with the mouse, then release to resume normal steering.
- **Faithless Industries display artwork.** Two high-resolution choices are provided in the native Text and Image library. Faithless Messiah, the wordless bust artwork, supports text overlays, while the full-color Faithless Industries logo includes its original lettering. See the [LCD camera guide](POV-LCD-GUIDE.md).
- **Display and controls reliability.** LCD settings persist even when every camera source is removed, interrupted static frames can retry, idle camera textures are released, and detached machinery and weapons stop accepting commands. Deferred toolbar operations are scoped to their originating game session.

#### New blocks, blueprint and launch experience

- **POV Camera 0.25 m.** A dedicated camera using the stock sensor model, found in the POV Controls stack. Supports live LCD feeds, Enter POV, free look and zoom. Its recipe adds one Glass to the stock sensor recipe. See the [camera guide](POV-CAMERA-GUIDE.md).
- **Magnetic Plate 0.25 m.** Adds a single-cell magnetic plate for compact docking, latches, and cargo capture using the stock magnetic locking and status controls. See the [magnetic plate guide](MAGNETIC-LOCK-GUIDE.md).
- **Quarter-meter mechanical blocks.** Adds native-style **Hinge 0.25 m** and **Rotor 0.25 m** with matching heads and scaled stock geometry. Corrects the piston title and size selector to **Piston 0.25 m**. See the [hinge and rotor guide](QUARTER-METER-JOINTS-GUIDE.md) and [piston guide](QUARTER-METER-PISTON-GUIDE.md).
- **FLC04-HC cargo container blueprint.** The optional blueprint bundles four corner-mounted GHOST Plates and four POV Connectors for yard-truck handling and on-demand visibility around the load. The bundled launcher adds it to the local blueprint library. Manual import instructions are in the package’s `Blueprints` folder.
- **Neural Link Flight Seat.** The Control Chair has a new name and an in-universe explanation for its open design. A neural link connects pilot and ship. Existing builds keep the same seat, with standard piloting controls, flight HUD, and toolbar. See the [seat guide](CONTROL-CHAIR-GUIDE.md).

#### Compact vehicles, propulsion and blueprints

- **Sport Saddle Seat and Sport Saddle Seat Twin Bar (Alpha).** Quarter-meter sport seat body with two handlebar layouts, custom rider posture, and native flight controls. The half-meter-wide **Cruiser Saddle Seat (Alpha)** uses an upright rider posture and swept-back handles. Their final skins and visual finish are still in development. The cockpit toolbar copy includes GHOST Plate configurations.
- **Compact propulsion.** Adds 0.5 m atmospheric and ion thrusters and a 1.5 m atmospheric thruster with centered two-by-three side mounting patches. The compact blocks provide additional options for narrow vehicle designs.
- **Building blocks.** Adds quarter-meter batteries, gyroscopes and spotlights, a half-meter crate, a compact barrel, and six half-meter curved glass variants.
- **Grid speed limit.** The cockpit and saddle terminal expose the game's per-grid speed value when speed limiting is enabled.
- **LCD refinements.** The toolbar action is now named Cycle LCD POV and existing assignments retain their saved action. A transient missing-sky safeguard helps reduce brief black flashes in camera feeds. The existing Faithless Messiah LCD artwork keeps its resource identity and has a shorter name.
- **X-34-GT Landspeeder blueprint.** The creator's desert vehicle adds larger propulsion pods and a G.H.O.S.T. Plate suspension. Its exported blueprint, icon and description ship in the package, alongside FLC04-HC. See the [compact vehicle guide](COMPACT-VEHICLE-GUIDE.md).

- **Yard Truck – FI-YT02-0GCM blueprint.** The saved 132-block cargo-handling craft completes the bundled freight setup. All three blueprints install automatically with the bundled launcher.
- **Package inventory.** The [complete block and blueprint inventory](BLOCK-AND-BLUEPRINT-INVENTORY-GUIDE.md) lists 34 block definitions by original and resized designs, plus all three blueprints.

#### Upgrade and verification

- Extract the new release to a separate directory and launch with the updated bundled launcher. Existing world copies retain their native block identities and saved settings. Newly placed blocks receive the new defaults.
- The saddle seats remain alpha. Use a test grid for unfamiliar blocks and check placement, direction and power demand. A hard or high-speed landing can exceed the available GHOST clearance, power or corrective force. The bundled X-34-GT is exported from in-game driving tests.

## 1.2.2

Faithless Industries 1.2.2 improves night camera feeds, adds a quarter-meter piston, and makes G.H.O.S.T. lift easier to monitor from the seat and from outside. See the [player guide and feature list](README.md#features-and-guides) for setup and examples.

- **POV LCD night picture.** Normal feeds show headlight illumination and retain faint detail around the beam. The camera assigns lights using its own view and draws a continuous beam without projector patterns and louver bands. **Green Phosphor** and cool **White Phosphor** fade in at low light. Buttons for timers, toolbars, and Event Controllers target a specific screen. See the [LCD camera guide](POV-LCD-GUIDE.md).
- **Automatic camera cycling.** Each screen with multiple sources cycles every five seconds by default. Adjust the interval or set it to zero for manual switching. Single-camera screens skip cycling. See the [LCD setup steps](POV-LCD-GUIDE.md#set-up-and-switch-feeds).
- **G.H.O.S.T. lighting and lift HUD.** Plate size scales the light. Blue shows surface detection, and a pulse toward white shows a stronger lift correction. Detailed HUD labels put delivered lift first as a percentage of the individual plate’s rated force. See the [plate lighting and HUD instructions](GHOST-PLATE-GUIDE.md#plate-lighting).
- **G.H.O.S.T. surface events and defaults.** Watch plate contact with the stock **Sensor Active** condition. New plates start with the size-specific clearance and reach in the guide, inertial dampening at one, and Face Offset at zero. Existing saves retain their flight settings. See the [G.H.O.S.T. Plate guide](GHOST-PLATE-GUIDE.md).
- **Quarter-Meter Piston.** Adds a compact piston with a centered single-cell mount and a head for moving a quarter-meter block. Placement assets have been built and loaded. A full stroke under load still needs in-game verification. See the [piston guide](QUARTER-METER-PISTON-GUIDE.md).
- **Mechanical hold after leaving the seat.** With **Lock on Stop** enabled, POV Controllers and Control Junctions stop commanding motion when you leave and complete a pending automatic hold after the normal delay. Retaking control and commanding movement releases an automatic hold. Check the behavior on your own loaded mechanism. See the [POV Controller guide](POV-CONTROLLER-GUIDE.md#mechanical-axes) and [Control Junction guide](CONTROL-JUNCTION-GUIDE.md).

## 1.2.1

Faithless Industries 1.2.1 adds live POV camera feeds to existing LCDs, lets you operate a remote controller from your cockpit view, and gives crane and docking automation access to magnetic plate lock status. The package includes the plugin, compiled block content, Windows launcher, and the [player guide](README.md).

### POV camera feeds on existing LCDs

- **Live feeds on standalone and built-in displays.** Select **POV Camera** under **Content Mode**, then add POV Controllers and POV Connectors from the connected ship. Each surface keeps its own ordered camera list and active source. Camera links survive reloads and block renames.
- **Cockpit toolbar switching.** Assign **Toggle LCD POV** to cycle through the chosen LCD’s feeds. On blocks with multiple built-in displays, the action advances the first configured POV surface.
- **Sharper detail in High.** Powered POV displays can double both dimensions of their stock texture, with a 2048-pixel long-side limit for the upgrade. High uses finer geometry from the camera view. Low and Medium use smaller captures. Standard Text and Image surfaces retain their stock resolution.
- **Per-screen picture controls.** Set a 1–60 fps refresh target, choose Low, Medium, or High resolution, and adjust POV Brightness. New displays default to 60 fps, High, and neutral brightness. Exposure changes are smoothed independently on each display. Multiple feeds share the available render time.
- **Rotation and camera titles.** Set a 90-degree-step rotation on the camera source, or override it for that camera on a particular LCD. Titles are optional, off by default, and support nine positions, three sizes, and a 75% opaque black backing. Video crops to fit the panel.
- **Steadier cockpit video during status updates.** Changing text or background on another screen on the same seat preserves the last POV frame while the camera continues to update.

### Control Only and magnetic automation

- **Control Only toolbar action.** Assign a POV Controller to a cockpit toolbar slot and choose **Control Only** to use its custom movement, mouse aim, and toolbar while keeping the cockpit camera. Hold the stock free-look modifier, Alt by default, to look around the cockpit. Press the originating slot again or Esc to restore ship controls.
- **Magnetic plates in the stock Event Controller.** Select **Block Connected** to watch actual magnetic lock state. Set **Equal To**, **On**, and **Or** for an indicator that turns on when the first plate locks and turns off when the last releases. The controller uses the stock condition, saved block references, and separate **When True** and **When False** action toolbars.

### G.H.O.S.T. Plate reliability

- **Grid removal no longer interrupts lift on other craft through a stale electrical connection.** A plate whose electrical sink has been detached is skipped during teardown. The fix was checked in Concordia by removing a vehicle while another remained in hover.

## 1.2.0

Faithless Industries 1.2 adds practical near-surface flight with the **G.H.O.S.T. Plate** and a new **Control Chair** for open cockpits and compact bridges. The package includes the plugin, compiled block content, Windows launcher, and [G.H.O.S.T. Plate operator and integration guide](GHOST-PLATE-GUIDE.md).

### G.H.O.S.T. Plate

- **Three magnetic plate sizes.** The 0.5 m, 1.5 m, and 2.5 m plates are rated at 150, 2,000, and 8,000 kN. Maximum GEL Thickness is 2.5, 5, and 10 m respectively, with 5, 10, and 20 m maximum Reach. The medium plate uses the existing block identity with a new magnetic exterior, placement preview, and icon. The two closest detail levels have been optimized.
- **Firm lift and braking.** Four corner sensors measure clearance. The plate automatically brakes toward the selected gap, shifts lift toward the corners that need it, and applies a proportional reduction when the combined demand exceeds its force budget. The field repels along the plate axis when it can sense a surface. Downward-facing plates can check ahead for a rise and respond to measured clearance closing even when a forward probe cannot see it.
- **Three leveling references.** Follow Surface tracks terrain, Blended Leveling aims between terrain and gravity, and Level to Gravity aims at the horizon. Aligned plates share load and account for uneven weight in supported modes. Bringing an additional plate into range hands off support gradually as it approaches its own target gap.
- **Independent tuning.** Adjust GEL Thickness, GEL Reach, Face Offset, and Plate Inertial Dampening. Set near-surface pitch and roll authority independently, with both stock gyro axes set to Disabled on new plates while the field is coupled. Tune plate groups or use the native Copy/Paste Block Settings commands. The terminal explains HOVER, GLIDE, and GEL alongside the electricity readouts.
- **Cockpit toolbar presets.** Assign a plate or an all-G.H.O.S.T. group to a toolbar slot. Store a value for Thickness, Reach, Face Offset, or Inertial Dampening. Assign the three leveling references directly, or set near-surface gyro pitch, gyro roll, and Lower on Park. Use separate slots for settings you want to recall in flight.
- **Park uses the stock command.** Press **P** to arm or release. A craft can lock at its hover gap, or settle first with **Lower on Park** enabled. The Ghost Plate prompt appears near a stop, at 1 km/h or slower, after a brief settle with a surface in reach. The cockpit’s parked indicator reflects the engaged brake.
- **Power and cockpit fixes.** Firm lift uses half the earlier experimental lift power rate. Each plate draws 2 kW on standby and has a 4 MW input cap. The stock Thrust Overload check accounts for delivered Ghost lift and an engaged park lock. Leaving a Ghost-equipped craft clears the stale vehicle reference that could make personal dampeners pull the pilot upward.

### Control Chair

- **New 1.5 m pilot chair.** The open passenger-chair form uses the stock Control Seat’s piloting, block settings, permissions, action toolbar, and cockpit cameras. The flight HUD shows the normal cockpit indicators in first and third person. Configure each seat’s toolbar in that seat.

### Upgrading from a preview

- Firm is the single lift model. Per-size field ratings replace the Field Strength slider. Earlier experimental lift, stiffness, damping, and attraction controls have been retired. Applicable saved settings carry forward within the new size limits.
- The POV Controller, POV Connector, Control Junction, and Weapons Junction from 1.1 remain in the package. Use the bundled launcher and a single-player save copy for the first session after updating.

## 1.2.0-GHOST-Braking-Lift

- Tests an upward lift correction when stock inertial dampeners produce downward thrust. Active upward-facing G.H.O.S.T. Plates share the correction, subject to field strength, sensing range, and available electricity. An intentional descent disables the correction.

## 1.2.0-GHOST-Surface-Dampening

- Tested surface-normal dampening. This made the dip worse and introduced dipping under acceleration, so the change was backed out. The local diagnostic build restores the Close-Range dampening calculation and records plate force, grid motion, power, and active load sharing in Debug.

## 1.2.0-GHOST-Close-Range

- Each plate pushes back progressively harder below its own target gap. The exponential curve preserves fine control near the target and adds stronger lift close to the sensed surface, within the selected force and electrical limits.

## 1.2.0-GHOST-Attraction

- Added **Allow Attraction** to individual plates and groups. Turn it off to prevent the field from pulling toward the detected surface while keeping lift and upward braking. The toggle saves with each plate and is included in copied settings.

## 1.2.0-GHOST-Group-Controls

- G.H.O.S.T. Plate group sliders use the same labels as the individual plate controls.

## 1.2.0-GHOST-Group-Tuning

- Select a G.H.O.S.T. Plate group in the terminal to adjust all six settings. Each group edit changes one setting on the selected plates and preserves individual adjustments to the others.
- Copy a plate’s tuning with **Copy Block Settings** and paste all six values onto one plate or a group of plates.

## 1.2.0-GHOST-Tuning

- Local test build with the staged G.H.O.S.T. flight defaults. Added Face Offset, renamed GEL Dampening, and raised the adjustable limits to 10 m of reach and 400 kN per plate. The default reach and force cap are 5 m and 200 kN.
- G.H.O.S.T. Plate now uses a plate-specific 5.0 maximum-integrity multiplier.

## 1.2.0 early development preview

- Added the **G.H.O.S.T. Plate** local preview, replacing Ground Effect Plating while retaining its block identity. The fixed-surface field pushes or pulls over terrain, asteroids, and fixed grids in atmosphere or vacuum. It damps motion and offsets gravity when power and force are available.
- Added per-plate GEL Thickness, Reach, Stiffness, Viscosity, and Field Strength settings. Each plate applies force at its mounting point and shares a starting load estimate with other aligned plates. Default range, power, and force are starting values for in-game tuning.
- G.H.O.S.T. Plate uses the stock light armor damage profile.
- Updated the plate recipe to 5 Steel Plates, 3 Construction Components, 1 Wire, and 2 Electronic Parts.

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
