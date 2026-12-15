# Faithless Industries for Space Engineers 2

**Latest release: 1.2.2** · December 14, 2026

Welcome to Faithless Industries. I'm **Faithless Messiah**. I built this mod to help you see and control more of your ship from a single seat. Use it to look down a salvage arm, operate connected machinery, or coordinate your ship's weapons through the same cockpit toolbar.

## Features and guides

- **[G.H.O.S.T. Plates](GHOST-PLATE-GUIDE.md)** · Since 1.2.0. Hover, brake toward a working gap, and park along terrain or fixed surfaces. Three sizes, four-corner sensing, leveling modes, and toolbar presets help tune anything from a scout sled to a cargo platform. In 1.2.2, the built-in lighting shows surface contact and lift corrections, detailed HUD titles show delivered lift, and **Sensor Active** can signal loss of surface.
- **[Control Chair](CONTROL-CHAIR-GUIDE.md)** · Since 1.2.0. Pilot a compact open cockpit using the stock flight controls, cockpit HUD, and seat toolbar. Use it for an open bridge or small rover cab.
- **[Live POV feeds on existing LCDs](POV-LCD-GUIDE.md)** · Since 1.2.1. Put cameras on a tool, docking face, or blind spot and route each to its own screen. Adjust frame rate, resolution, rotation, brightness, and titles. The display retains its last camera frame during updates to neighboring cockpit screens.
- **[LCD cycling, night vision, and headlights](POV-LCD-GUIDE.md#night-vision-and-headlights)** · New in 1.2.2. Set a separate camera change interval for each screen. At night, choose a normal color view, Green Phosphor, or cool White Phosphor. A timer, Event Controller, or toolbar can set the mode for a specific screen. Headlights illuminate the camera view with a smoother beam.
- **[POV Controller](POV-CONTROLLER-GUIDE.md)** · Set up a remote camera and map mouse or keyboard inputs to mechanical axes. **Control Only**, added in 1.2.1, gives you those controls without leaving the cockpit view. Hold **Alt** for free look. In 1.2.2, **Lock on Stop** can hold a joint after you leave the seat.
- **[Control Junction](CONTROL-JUNCTION-GUIDE.md)** · Coordinate several hinges, rotors, or pistons with one action. Use the mouse buttons to move the group in either direction, or **Shift** for slower positioning. In 1.2.2, the automatic hold can continue after you leave the seat.
- **[POV Connector](POV-CONNECTOR-GUIDE.md)** · Use the 0.5 m or 1.5 m connector’s docking-face camera for a straight-on approach. Choose ship-relative or connector-relative controls, or feed the view to an LCD.
- **[Magnetic plate lock status](MAGNETIC-LOCK-GUIDE.md)** · Since 1.2.1. Trigger an action when a magnet actually grips or releases. Use the stock Event Controller to update an LCD when the first crane magnet locks and the last one releases.
- **[Quarter-Meter Piston](QUARTER-METER-PISTON-GUIDE.md)** · New in 1.2.2. Fit a compact actuator into a single quarter-meter cell to move a matching block in a latch, sensor mount, or small tool head.
- **[Weapons Junction](WEAPONS-JUNCTION-GUIDE.md)** · Operate a group from the seat or a POV Controller. Save an order for sequential fire, or use the reload options to manage the group.

### Use the features together

- **Crane and salvage rig.** Use **Control Only** to work the arm, keep a tool view fixed on one LCD, and show confirmed magnetic lock status on a second display.
- **Rover or hovercraft.** Use the Control Chair to pilot, assign separate forward and docking feeds, and read the G.H.O.S.T. HUD percentages and ground glow as weight shifts over a rise.
- **Low-light docking.** Use the connector view on a dedicated screen and assign a toolbar action to switch its phosphor mode. Keep the forward screen in normal color.

See the [release notes](RELEASE-NOTES.md) for the full changes by version.

## Usage: Download, Install, and Run

**Before you start:** You’ll need **Space Engineers 2** installed through Steam on Windows. If you already play through Steam, you’re ready to go. If you’ve never launched the game on this PC, open it once through Steam, then close it.

The launcher runs a native plugin with your Windows account’s permissions. Use a download you trust. These instructions cover single-player worlds. Make a backup or copy of an existing world before opening it with a new release.

1. [Download Faithless Industries 1.2.2](https://github.com/faithlessmessiah/space-engineers-2/releases/download/v1.2.2/Faithless-Industries-1.2.2.zip), or use the ZIP you already received. See the [release notes](RELEASE-NOTES.md) for what changed in each version.
2. Extract the entire ZIP into a new folder. Keep the DLLs, launcher scripts, and **Mod** folder together. The included `version.txt` identifies the package you extracted.

Choose how you want to launch.

- [Launch with the bundled launcher](#launch-with-the-bundled-launcher)
- [Launch through Keen’s Prototype Hub](#launch-through-keens-prototype-hub)

**built-for.txt** lists the Steam game build used to compile the plugin. The bundled launcher rejects older builds, and a later game update may require a new mod release.

### Launch with the bundled launcher

1. Leave Steam running and double-click **Start Faithless Industries.cmd** from the extracted folder. The launcher locates the Steam installation and loads the plugin and bundled block content for that session. Use it each time you want to play with the mod.
2. Start with a new single-player world or a copy of an existing save. Open the build menu and search for the blocks by name. The POV and junction blocks are under **Automation → Controllers**.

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
- Copying POV Controller settings also copies its toolbar pages. On supported cockpit and control-seat toolbar pastes, **Enter POV** and **Control Only** actions keep their original slots and pages when the destination has the matching controllers. Pasted actions only keep valid targets on the destination's connected ship.
- If a save contains Faithless Industries blocks, use **Start Faithless Industries.cmd** or the [Prototype Hub launch steps](#launch-through-keens-prototype-hub). The standard Steam launch can run other worlds without this plugin.
- If the blocks are missing, close the game and check that you extracted the full ZIP. When using the Hub, also check that **Extra args** points to both the DLL and the `.vrgproj` in that extracted folder.
- If the launcher cannot find Steam, run the bundled **find-game.ps1** with the **-SteamDir** option and point it at the folder containing **steam.exe**.
- For troubleshooting, Faithless Industries writes logs under **%APPDATA%\SpaceEngineers2\Faithless Industries**. The main game logs are under **%APPDATA%\SpaceEngineers2\Temp\Logs**. Include the game build and relevant log when reporting an issue.

## Updating

Close Space Engineers 2, download the newer ZIP, and extract it into a fresh folder. Use the new folder's launcher or update **Extra args** to point to the new DLL and content project. Existing worlds that used the earlier POV Controller package still reference the same project and block IDs.

**Today’s innovations for an uncertain tomorrow.**
