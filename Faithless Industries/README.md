# Faithless Industries for Space Engineers 2

**Latest release: 1.2.5** · December 22, 2026

[Latest release on GitHub](https://github.com/faithlessmessiah/space-engineers-2/releases/latest)

Welcome to Faithless Industries. I'm **Faithless Messiah**. I built this mod to help you see and control more of your ship from a single seat. Use it to look down a salvage arm, operate connected machinery, or coordinate your ship's weapons through the same cockpit toolbar.

## Features and guides

36 released add-on block definitions, including 13 original blocks and 23 resized stock blocks, plus three bundled blueprints. This gallery follows the latest public release. [See the complete inventory](BLOCK-AND-BLUEPRINT-INVENTORY-GUIDE.md).

### G.H.O.S.T. Plates and surface operations

![The three released G.H.O.S.T. Plates: 0.5 m, 1.5 m and 2.5 m](images/features/ghost-plates.jpg)

- **[GHOST Plates](GHOST-PLATE-GUIDE.md)** · Since 1.2.0. Hover, brake toward a working gap, and park along terrain or fixed surfaces. Three sizes, four-corner sensing, leveling modes, and toolbar presets help tune anything from a scout sled to a cargo platform. In 1.2.2, the built-in lighting shows surface contact and lift corrections, detailed HUD titles show delivered lift, and **Sensor Active** can signal loss of surface.
- **Stackable 2.5 m G.H.O.S.T. Plates (1.2.5).** The underside has a mounting face for stacking. Use Face Offset to align sensing heights.
- **[Surface Attraction and moving cargo decks](GHOST-PLATE-GUIDE.md#surface-attraction)** · New in 1.2.3. Tune an optional pull toward an independent stationary or moving surface, use zero clearance for final capture, and damp drift relative to the carrier deck. Keep the crate's own grid and attached components outside the sensing path.

### Cockpit cameras, live LCDs and flight seat

![Neural Link Flight Seat, POV Camera and POV Connector product views](images/features/pov-hardware.jpg)

![In-game cockpit with multiple live camera displays](images/features/live-pov-lcds.jpg)

- **[Neural Link Flight Seat](CONTROL-CHAIR-GUIDE.md)** · Originally released as the Control Chair in 1.2.0. Pilot a compact open cockpit using the stock flight controls, cockpit HUD, and seat toolbar. In-universe, the neural link explains the absence of hand controls.
- **[Live POV feeds on existing LCDs](POV-LCD-GUIDE.md)** · Since 1.2.1. Put cameras on a tool, docking face, or blind spot and route each to its own screen. Adjust frame rate, resolution, rotation, brightness, and titles. The display retains its last camera frame during updates to neighboring cockpit screens.
- **[LCD cycling, night vision, and headlights](POV-LCD-GUIDE.md#night-vision-and-headlights)** · New in 1.2.2. Set a separate camera change interval for each screen. At night, choose a normal color view, Green Phosphor, or cool White Phosphor. A timer, Event Controller, or toolbar can set the mode for a specific screen. Headlights illuminate the camera view with a smoother beam.
- **[LCD controls and display artwork](POV-LCD-GUIDE.md#picture-controls-and-camera-titles)** · New in 1.2.3. Set or cycle night vision from named cockpit displays or standalone LCDs, choose Extra Large camera titles, give unavailable feeds custom alternate titles, and select two Faithless Industries images in the native image library.
- **[All Cameras, LCD zoom and aiming sights](POV-LCD-GUIDE.md#relative-default-zoom-and-live-camera-control)** · New in 1.2.5. Discover cameras across connected grids, cycle manually or automatically, select a camera to zoom up to 20× on its LCD feeds while continuing to aim and fire, and set a saved starting zoom for each display. Optional source aiming sights and improved night vision support precision work.
- **[POV Camera 0.25 m](POV-CAMERA-GUIDE.md)** · New in 1.2.3. Add a compact, dedicated camera for live LCD feeds and direct remote viewing, with free look and zoom.
- **[POV Connector](POV-CONNECTOR-GUIDE.md)** · Use the 0.5 m or 1.5 m connector’s docking-face camera for a straight-on approach. Choose ship-relative or connector-relative controls, or feed the view to an LCD.

### Remote operation and automation

![Crane operation from a cockpit with live POV displays](images/features/remote-operation.jpg)

- **[POV Controller](POV-CONTROLLER-GUIDE.md)** · Set up a remote camera and map mouse or keyboard inputs to mechanical axes. **Control Only**, added in 1.2.1, gives you those controls without leaving the cockpit view. Hold **Alt** for free look. In 1.2.2, **Lock on Stop** can hold a joint after you leave the seat.
- **[Control Junction](CONTROL-JUNCTION-GUIDE.md)** · Coordinate several hinges, rotors, or pistons with one action. Use the mouse buttons to move the group in either direction, or **Shift** for slower positioning. In 1.2.2, the automatic hold can continue after you leave the seat.
- **[Rotor and hinge positioning and reliable control](QUARTER-METER-JOINTS-GUIDE.md#move-to-angle)** · New in 1.2.5. Set precise angle presets in the terminal or toolbar, with independent axis control, smoother reversal and automatic lock restoration. Details Copy/Paste includes compatible controller, junction and LCD settings.
- **[Magnetic plate lock status](MAGNETIC-LOCK-GUIDE.md)** · Since 1.2.1. Trigger an action when a magnet actually grips or releases. Use the stock Event Controller to update an LCD when the first crane magnet locks and the last one releases.
- **[Weapons Junction](WEAPONS-JUNCTION-GUIDE.md)** · Operate a group from the seat or a POV Controller. Save an order for sequential fire, or use the reload options to manage the group.

### Saddle Seats - Alpha Build

![Sport, Sport Twin Bar and Cruiser saddle seats, all Alpha](images/features/alpha-saddles.jpg)

- Sport Saddle Seat, Sport Saddle Seat Twin Bar and Cruiser Saddle Seat. All three are **Alpha** functional prototypes with native piloting controls and unfinished final skins.
- [Compact vehicle and saddle guide](COMPACT-VEHICLE-GUIDE.md).

### Rescaled blocks

The following illustrations use stock-style build-menu artwork and the revised spotlight model. The labels show the released sizes.

#### Propulsion, power and utility

![Rescaled atmospheric and ion thrusters, battery, gyroscope, spotlight and magnetic plate](images/features/propulsion-power-utility.jpg)

- Atmospheric Thruster (0.5 m and 1.5 m), Ion Thruster (0.5 m), Battery, Gyroscope and Spotlight (0.25 m each).
- **Antennas (1.2.5).** Adds Antenna 2 m (20 kW) and the single-cell-mount Antenna (Slim Mast) 1.5 m (15 kW), with native antenna behavior.
- **Quarter-meter Spotlight visual update (1.2.4).** The nine louvers have been removed from the lamp face and the build-menu icon has been updated. The existing light controls, beam and mounting surfaces are retained.

![Original and revised quarter-meter spotlight rendered from the actual block models](images/features/spotlight-comparison.jpg)
- **[Magnetic Plate 0.25 m](MAGNETIC-LOCK-GUIDE.md)** · New in 1.2.3. Fit native magnetic locking into a single quarter-meter mounting cell for small latches, cargo handling, and docking.

#### Mechanical and storage

![Quarter-meter piston, hinge and rotor, half-meter crate and compact barrel](images/features/mechanical-storage.jpg)

- **[Quarter-Meter Piston](QUARTER-METER-PISTON-GUIDE.md)** · New in 1.2.2. Fit a compact actuator into a single quarter-meter cell to move a matching block in a latch, sensor mount, or small tool head.
- **[Quarter-Meter Hinges and Rotors](QUARTER-METER-JOINTS-GUIDE.md)** · New in 1.2.3. Build compact articulated arms, sensor mounts, and rotating tools with matching quarter-meter heads and native mechanical controls.
- Crate (0.5 m) and compact Barrel (0.25 m diameter, 0.75 m height).

#### Windows

![Six half-meter window designs](images/features/windows.jpg)

- Six 0.5 m window designs: Curved, Curved Inward Triangle, Quarter Sphere, Curved with Left Side, Curved with Right Side and Round Face.
- **[Compact vehicles and propulsion](COMPACT-VEHICLE-GUIDE.md)** · New in 1.2.3. Sport and Cruiser saddles, resized atmospheric and ion thrusters, smaller vehicle blocks and curved windows. Includes the X-34-GT Landspeeder blueprint.

### Included blueprints

![Actual screenshots of X-34-GT Landspeeder, Yard Truck and FLC04-HC cargo container](images/features/blueprints.jpg)

- **X-34-GT Landspeeder** · A desert explorer with G.H.O.S.T. Plate suspension and larger propulsion pods.
- **Yard Truck – FI-YT02-0GCM** · Included blueprint for cargo handling alongside FLC04-HC.
- **FLC04-HC cargo container** · New in 1.2.3. Four compact GHOST Plates and four POV Connectors equip the freight container for yard handling and visibility. The bundled launcher installs the included blueprint on first use. The package includes manual import instructions.

The bundled launcher installs all three blueprints into the local blueprint library.

- **[Full block and blueprint inventory](BLOCK-AND-BLUEPRINT-INVENTORY-GUIDE.md)** · All 36 custom/resized block definitions and three blueprints. The three saddle designs are alpha.

### Use the features together

- **Crane and salvage rig.** Use **Control Only** to work the arm, keep a tool view fixed on one LCD, and show confirmed magnetic lock status on a second display.
- **Rover or hovercraft.** Use the Neural Link Flight Seat to pilot, assign separate forward and docking feeds, and read the G.H.O.S.T. HUD percentages and ground glow as weight shifts over a rise.
- **Low-light docking.** Use the connector view on a dedicated screen and assign a toolbar action to switch its phosphor mode. Keep the forward screen in normal color.

See the [release notes](RELEASE-NOTES.md) for the full changes by version.

## Usage: Download, Install, and Run

**Before you start:** You’ll need **Space Engineers 2** installed through Steam on Windows. If you already play through Steam, you’re ready to go. If you’ve never launched the game on this PC, open it once through Steam, then close it.

The launcher runs a native plugin with your Windows account’s permissions. Use a download you trust. These instructions cover single-player worlds. Make a backup or copy of an existing world before opening it with a new release.

1. [Download Faithless Industries 1.2.5](https://github.com/faithlessmessiah/space-engineers-2/releases/download/v1.2.5/Faithless-Industries-1.2.5.zip), or use the ZIP you already received. See the [release notes](RELEASE-NOTES.md) for what changed in each version.
2. Extract the entire ZIP into a new folder. Keep the DLLs, launcher scripts, and **Mod** folder together. The included `version.txt` identifies the package you extracted.

Choose how you want to launch.

- [Launch with the bundled launcher](#launch-with-the-bundled-launcher)
- [Launch through Keen’s Prototype Hub](#launch-through-keens-prototype-hub)

**built-for.txt** lists the Steam game build used to compile the plugin. The bundled launcher rejects older builds, and a later game update may require a new mod release.

### Launch with the bundled launcher

1. Leave Steam running and double-click **Start Faithless Industries.cmd** from the extracted folder. The launcher locates the Steam installation and loads the plugin and bundled block content for that session. Use it each time you want to play with the mod.
2. Start with a new single-player world or a copy of an existing save. Open the build menu and search for the blocks by name. The POV and junction blocks are under **Automation → Controllers**.

The bundled launcher adds the FLC04-HC cargo container, Yard Truck and X-34-GT Landspeeder blueprints to your local blueprint library on first launch. For manual import when starting through the Prototype Hub, see `Blueprints/README.md` in the extracted package.

### Launch through Keen’s Prototype Hub

The Hub can launch the extracted Faithless Industries package through its **Extra args** field. This uses the same ZIP as the bundled launcher.

1. Extract the entire ZIP and keep `FaithlessIndustries.dll`, `0Harmony.dll`, and the `Mod` folder together. Close Space Engineers 2 and leave Steam running.
2. Open the [SE2 Prototype Hub](https://2.spaceengineersgame.com/prototypes/) and leave the catalog prototypes unchecked.
3. Paste the line below into **Extra args** at the bottom of the Hub. Replace `C:\SE2\Faithless Industries` in both places with your extraction folder. If the game is installed in a different Steam library, update both game data paths as well. Keep the quotes and paste everything as one line.

   ```text
   "-plugins:C:\SE2\Faithless Industries\FaithlessIndustries.dll" -startupTag:HUB -projectPaths:"C:\SE2\Faithless Industries\Mod\Faithless Industries.vrgproj" -globalProjectDirs:"C:\Program Files (x86)\Steam\steamapps\common\SpaceEngineers2\GameData";"C:\Program Files (x86)\Steam\steamapps\common\SpaceEngineers2\VRage\GameData"
   ```

4. Click **Launch Space Engineers 2**. In a new single-player world or a copy of an existing save, open the build menu and search for the Faithless Industries blocks by name.

`-plugins` loads the gameplay DLL, `-projectPaths` loads the block content project, and `-globalProjectDirs` points the game at its base and engine data. To launch through the Hub without Faithless Industries, close the game and clear **Extra args**.

## Saves, copy and paste, and troubleshooting

- POV and junction settings and target references save with the world. Use Ctrl-click or Shift-click to select multiple rows in the block lists.
- A POV on another connected grid is available while that grid is connected. Disconnecting ends an active remote POV. Reconnecting makes its assigned toolbar action usable again.
- Opening a physical control panel on a controllable block selects that block in the full Control Panel. You can still select any other block.
- Details Copy/Paste includes the POV Controller bindings and toolbar, compatible Control Junction and Weapons Junction settings, and the saved LCD camera selection and display settings on supported seats and standalone LCDs. Copying POV Controller settings also copies its toolbar pages. On supported cockpit and control-seat toolbar pastes, **Enter POV** and **Control Only** actions keep their original slots and pages when the destination has the matching controllers. Pasted actions only keep valid targets on the destination's connected ship.
- If a save contains Faithless Industries blocks, use **Start Faithless Industries.cmd** or the [Prototype Hub launch steps](#launch-through-keens-prototype-hub). The standard Steam launch can run other worlds without this plugin.
- If the blocks are missing, close the game and check that you extracted the full ZIP. When using the Hub, also check that **Extra args** points to both the DLL and the `.vrgproj` in that extracted folder.
- If the launcher cannot find Steam, run the bundled **find-game.ps1** with the **-SteamDir** option and point it at the folder containing **steam.exe**.
- For troubleshooting, Faithless Industries writes logs under **%APPDATA%\SpaceEngineers2\Faithless Industries**. The main game logs are under **%APPDATA%\SpaceEngineers2\Temp\Logs**. Include the game build and relevant log when reporting an issue.

## Updating

Close Space Engineers 2, download the newer ZIP, and extract it into a fresh folder. Use the new folder's launcher or update **Extra args** to point to the new DLL and content project. Existing worlds that used the earlier POV Controller package still reference the same project and block IDs.

**Today’s innovations for an uncertain tomorrow.**
