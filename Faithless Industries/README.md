# Faithless Industries for Space Engineers 2

Welcome to Faithless Industries. I'm **Faithless Messiah**. I built this mod to help you see and control more of your ship from a single seat. Use it to look down a salvage arm, operate connected machinery, or coordinate your ship's weapons through the same cockpit toolbar.

The package includes three blocks: **POV Controller**, **Control Junction**, and **Weapons Junction**.

## Usage: Download, Install, and Run

**Before you start:** You’ll need **Space Engineers 2** installed through Steam on Windows. If you already play through Steam, you’re ready to go. If you’ve never launched the game on this PC, open it once through Steam, then close it.

1. [Download the current Faithless Industries ZIP](https://raw.githubusercontent.com/faithlessmessiah/space-engineers-2/main/Faithless%20Industries/Faithless-Industries.zip). See the [release notes](RELEASE-NOTES.md) for what changed.
2. Extract the entire ZIP into a new folder. Keep the DLLs, launcher scripts, and **Mod** folder together.

Choose how you want to launch.

- [Launch with the bundled launcher](#launch-with-the-bundled-launcher)
- [Launch through Keen’s Prototype Hub](#launch-through-keens-prototype-hub)

**built-for.txt** lists the Steam game build used to compile the plugin. The bundled launcher rejects older builds, and a later game update may require a new mod release.

### Launch with the bundled launcher

1. Leave Steam running and double-click **Start Faithless Industries.cmd** from the extracted folder. The launcher locates the Steam installation and loads the plugin and bundled block content for that session. Use it each time you want to play with the mod.
2. Start with a new single-player world or a copy of an existing save. Open the build menu and look for the blocks under **Automation → Controllers** or search for them by name.

### Launch through Keen’s Prototype Hub

The Hub can launch the extracted Faithless Industries package through its **Extra args** field. This uses the same ZIP as the bundled launcher.

1. Extract the entire ZIP and keep `FaithlessIndustries.dll`, `0Harmony.dll`, and the `Mod` folder together. Close Space Engineers 2 and leave Steam running.
2. Open the [SE2 Prototype Hub](https://2.spaceengineersgame.com/prototypes/) and leave the catalog prototypes unchecked.
3. Paste the line below into **Extra args** at the bottom of the Hub. Replace `C:\SE2\Faithless Industries` in both places with your extraction folder. If the game is installed in a different Steam library, update both game data paths as well. Keep the quotes and paste everything as one line.

   ```text
   "-plugins:C:\SE2\Faithless Industries\FaithlessIndustries.dll" -startupTag:HUB -projectPaths:"C:\SE2\Faithless Industries\Mod\Faithless Industries.vrgproj" -globalProjectDirs:"C:\Program Files (x86)\Steam\steamapps\common\SpaceEngineers2\GameData";"C:\Program Files (x86)\Steam\steamapps\common\SpaceEngineers2\VRage\GameData"
   ```

4. Click **Launch Space Engineers 2**. In a new single-player world or a copy of an existing save, open the build menu and search for **POV Controller**, **Control Junction**, and **Weapons Junction** under **Automation → Controllers**.

`-plugins` loads the gameplay DLL, `-projectPaths` loads the content project for the three blocks, and `-globalProjectDirs` points the game at its base and engine data. To launch through the Hub without Faithless Industries, close the game and clear **Extra args**.

## POV Controller

1. Place a **POV Controller** where you want the viewpoint. It faces out from the side with the control box.
2. Drag it into a cockpit or control-seat toolbar slot and choose **Enter POV**. Activate that slot while seated.
3. Add more **Enter POV** slots to the same toolbar page. In POV, press **[** or **]** to cycle through the cameras in slot order. The HUD heading shows the active camera's name.
4. Scroll for up to **3×** zoom. Hold **Alt** and move the mouse for free look, then double-tap **Alt** to recenter. Press **K** to open the Control Panel at the active controller, or **Esc** to return to the previous view.

Set up the POV Controller's own toolbar in its Control Panel. That toolbar appears when you enter POV and the previous toolbar returns when you leave.

### Mechanical axes

In the controller's **Control Options**, choose an axis, select a compatible item in **Available Blocks**, and click **Add Block**. Leave the assignments empty for a camera-only setup.

- **Yaw and Pitch** use mouse movement with their own sensitivity and inversion options.
- **Roll** uses **Q/E**. **Strafe** uses **A/D**.
- **Up/Down** uses **Space/C**. **Forward/Back** uses **W/S**.
- Each target uses its own **Control Velocity**. A value of zero keeps the target still. Hold **Shift** for half speed.
- **Smoothing** sets a ramp time from 0 to 1 second. Zero gives immediate response. Reversals ease through zero and releasing input stops the movement command immediately.
- **Lock on Stop** holds a joint about a quarter second after input stops. A manually locked joint is skipped until you unlock it.

## Control Junction

1. Place a **Control Junction** on the same connected ship and add hinges, rotors, or pistons in its Control Panel.
2. Drag the junction into a **POV Controller** toolbar slot and choose **Activate Control Junction**.
3. Enter POV and select the junction. Hold left or right mouse to move the group in opposite directions. Holding both stops the group. **Shift** halves the movement speed.
4. Set **Smoothing** and **Lock on Stop** on the junction. Each target uses its own **Control Velocity**. A block already assigned to an axis on the active POV Controller is skipped to avoid competing inputs.

Switch junctions from the toolbar. Switching or leaving POV stops the previous group.

## Weapons Junction

1. Place a **Weapons Junction** and add compatible projectile weapons using **Available Blocks** and **Selected Blocks**.
2. Drag the junction into a **POV Controller**, cockpit, or control-seat toolbar slot and choose **Activate Weapons Junction**.
3. Activate the slot. Use left mouse to fire and **R** to reload. In the normal seat view, press the same slot again to deactivate the junction.

| Firing type | Behavior |
| --- | --- |
| **Full Single** | Fires the selected group briefly on each click. |
| **Full Continuous** | Fires the selected group while the button is held. |
| **Single Sequence** | Runs the full sequence once per click, even after release. |
| **Sequential Continuous** | Repeats the sequence while the button is held. |

Both sequential modes follow **Selected Blocks** order. Select a row and use the up/down arrows to change its position. **Delay** sets the time between bursts from 0 to 5 seconds. **Latching Fire** lets one click start and the next click stop either continuous mode. Manual reload, switching or deactivating the junction, and leaving its control view clear the latch.

**Idle Reload** can request one reload after 5, 10, or 15 seconds without firing while the junction is selected in POV. **Auto Reload on Empty** requests a reload for each weapon as it runs out while the others can continue. Manual reload cancels the current sequence so the next press begins with the first weapon.

## Saves, copy and paste, and troubleshooting

- POV and junction settings and target references save with the world. Use Ctrl-click or Shift-click to select multiple rows in the block lists.
- Copying POV Controller settings also copies its toolbar pages. On supported cockpit and control-seat toolbar pastes, **Enter POV** actions keep their original slots and pages when the destination has the matching cameras. Pasted actions only keep valid targets on the destination's connected ship.
- If a save contains Faithless Industries blocks, use **Start Faithless Industries.cmd** or the [Prototype Hub launch steps](#launch-through-keens-prototype-hub). The standard Steam launch can run other worlds without this plugin.
- If the three blocks are missing, close the game and check that you extracted the full ZIP. When using the Hub, also check that **Extra args** points to both the DLL and the `.vrgproj` in that extracted folder.
- If the launcher cannot find Steam, run the bundled **find-game.ps1** with the **-SteamDir** option and point it at the folder containing **steam.exe**.
- For troubleshooting, Faithless Industries writes logs under **%APPDATA%\SpaceEngineers2\Faithless Industries**. The main game logs are under **%APPDATA%\SpaceEngineers2\Temp\Logs**. Include the game build and relevant log when reporting an issue.

## Updating

Close Space Engineers 2, download the newer ZIP, and extract it into a fresh folder. Use the new folder's launcher or update **Extra args** to point to the new DLL and content project. Existing worlds that used the earlier POV Controller package still reference the same project and block IDs.

**Today’s innovations for an uncertain tomorrow.**
