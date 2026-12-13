# Faithless Industries for Space Engineers 2

**Latest release: 1.2.1** · December 13, 2026

Welcome to Faithless Industries. I'm **Faithless Messiah**. I built this mod to help you see and control more of your ship from a single seat. Use it to look down a salvage arm, operate connected machinery, or coordinate your ship's weapons through the same cockpit toolbar.

Version 1.2.1 brings live camera feeds to existing LCDs, adds **Control Only** to the **POV Controller**, and lets the stock **Event Controller** react to a magnetic plate’s actual lock state. It includes the **G.H.O.S.T. Plate**, **Control Chair**, **POV Connector**, **Control Junction**, and **Weapons Junction**.

## Usage: Download, Install, and Run

**Before you start:** You’ll need **Space Engineers 2** installed through Steam on Windows. If you already play through Steam, you’re ready to go. If you’ve never launched the game on this PC, open it once through Steam, then close it.

1. [Download Faithless Industries 1.2.1](https://github.com/faithlessmessiah/space-engineers-2/releases/download/v1.2.1/Faithless-Industries-1.2.1.zip), or use the ZIP you already received. See the [release notes](RELEASE-NOTES.md) for what changed in each version.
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

## G.H.O.S.T. Plate

Use the 0.5 m, 1.5 m, and 2.5 m plates to hold a working gap, follow terrain, and park at hover height. Search the build menu for **G.H.O.S.T. Plate**. The [G.H.O.S.T. Plate operator and integration guide](GHOST-PLATE-GUIDE.md) explains sizing, the field, terminal settings, commissioning, and parking.

## Control Chair

1. Search the build menu for **Control Chair** under **Control → Cockpits**. Place the 1.5 m chair facing forward on a powered grid with your usual flight or driving controls.
2. Sit in the chair to steer with the standard controls. The normal cockpit HUD is available in first and third person.
3. Open the seated toolbar configuration with **G** and add block actions as you would in a cockpit. Toolbar slots are configured on each seat.


## POV Controller

1. Place a **POV Controller** where you want the viewpoint. It faces out from the side with the control box.
2. Drag it into a cockpit or control-seat toolbar slot and choose **Enter POV**. Activate that slot while seated.
3. Add more **Enter POV** slots to the same toolbar page. In POV, press **[** or **]** to cycle through usable POV Controllers and POV Connectors in slot order. The name above the toolbar follows the active block, including any name you’ve given it.
4. Scroll for up to **3×** zoom in the POV Controller. Press **Esc** to return to the cockpit view while staying seated.

### Choose what the controls do

Set **Control** in the controller’s terminal to choose how **Enter POV** behaves. Both settings use the controller’s viewpoint.

- **Custom** uses your assigned mechanical axes and the POV Controller’s own toolbar. Leave the assignments empty for a camera-only setup. Hold **Alt** and move the mouse for free look, double-tap **Alt** to recenter, or press **K** to open the active controller’s Control Panel.
- **Ship** uses the normal cockpit flight controls while you look through the POV Controller. The seat toolbar stays available. Under **Control Orientation**, choose **Ship** to fly relative to the cockpit or **Controller** to fly relative to the camera. For example, with a right-facing controller and **Controller** selected, pressing forward moves the ship toward the right-facing view.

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
- **Lock on Stop** holds a joint about a quarter second after input stops. A manually locked joint is skipped until you unlock it.

## Control Junction

1. Place a **Control Junction** on the same connected ship and add hinges, rotors, or pistons in its Control Panel.
2. Drag the junction into a **POV Controller** toolbar slot and choose **Activate Control Junction**.
3. Enter POV and select the junction. Hold left or right mouse to move the group in opposite directions. Holding both stops the group. **Shift** halves the movement speed.
4. Set **Smoothing** and **Lock on Stop** on the junction. Each target uses its own **Control Velocity**. A block already assigned to an axis on the active POV Controller is skipped to avoid competing inputs.

Switch junctions from the toolbar. Switching or leaving POV stops the previous group.

## POV Connector

Choose the **0.5 m** or **1.5 m** POV Connector in the build menu. Both sizes retain the matching stock connector’s docking functions and recipe, plus one Glass and two Electronic Parts.

1. Add the connector’s **Enter POV** action to a cockpit or control-seat toolbar. Activate it while seated to look straight out from the connector’s mating face. You can fly and dock while using this view.
2. In the connector’s terminal, set **Control Orientation** to **Ship** to keep the cockpit’s axes, or **Connector** to make movement and rotation follow the connector’s facing. **Ship** is the default. The setting saves per connector.
3. Use **[** and **]** to cycle through controllers and connectors on the same toolbar page. Press **Esc** to return to the cockpit view.

## Live POV camera feeds on LCDs

1. Power an existing LCD, cockpit, or control seat. Put a **POV Controller** or **POV Connector** on the same connected ship.
2. Open the LCD block, cockpit, or control seat in the Control Panel. For a block with several screens, first use **Selected Surface** to choose the one you want. Set **Content Mode** to **POV Camera**.
3. Choose a camera or connector under **POV Cameras** and click **Add to Selection**. The first source starts the feed. Add others in the order you want to cycle. To remove a source, highlight it under **Selected POV Cameras** and click **Remove from Selection**.
4. To switch feeds while seated, drag the LCD block or seat into the cockpit toolbar and choose **Toggle LCD POV**. A standalone LCD cycles its own list and wraps at the end. On a block with multiple screens, the action cycles the first configured POV surface. Each surface still stores its own list.

**Orientation.** Set **LCD Feed Rotation** on the source to correct its mounting in 90-degree steps. To override it on one screen, highlight that source in **Selected POV Cameras**, then set **Selected Camera Rotation**. Choose **Use Camera Setting** to follow the source again. The feed crops to the screen’s proportions.

**Picture and performance.** **Refresh Rate** targets 1 to 60 frames per second per screen. New feeds default to 60 and existing feeds keep their saved rate. Active screens share one camera render per game frame, so delivered refresh can be lower when several feeds are active. **Render Resolution** offers **Low** at 128, **Medium** at 256, and **High**, the default, sized to the screen’s longer texture dimension up to 2048 pixels. High renders finer scene geometry. Powered POV screens can double their stock texture dimensions. **Text and Image** uses the stock texture size. Use a lower refresh target or capture resolution if several feeds make the game less smooth.

**Brightness and labels.** **POV Brightness** adjusts the feed from −2 to +5, with 0 neutral. Each screen smooths changes in automatic exposure independently. **Show Camera Title** is off by default. Turn it on to display the source’s name on a black background at 75% opacity. **Title Position** offers nine positions with matching text alignment. **Title Size** offers Small, Medium, and Large. The title stays upright when the picture rotates.

Camera lists, active sources, and display options save per screen. Renaming the blocks keeps their camera links. The current feed holds its last frame between updates, including while another screen on the same cockpit or seat changes text or color.

## Magnetic plate lock status

1. Open an **Event Controller** and set **Parameter** to **Block Connected**. This includes magnetic plates with Faithless Industries loaded. Changing the parameter clears the watched-block list, so choose it before adding blocks.
2. Add the magnetic plates you want to watch. Set **Comparison Mode** to **Equal To**, **Compared value** to **On**, and **Condition Mode** to **Or**. The first plate that locks triggers **When True**. **When False** triggers after the last locked plate releases. Choose **And** when the job requires every selected plate to lock.
3. Use the dropdown over the action slots to edit **When True** and **When False**. For a status LCD, configure **Set Text** with a message on each toolbar, such as **MAGNET LOCKED** and **MAGNET RELEASED**. Set the status screen’s content mode to **Text and Image**.
4. For a built-in cockpit or control-seat display, put **Set Selected Surface** for the same block in the slot before **Set Text** on both toolbars. The action counts from zero, so **CustomDisplay04** uses **3**. A standalone LCD has only one surface and can go straight to **Set Text**.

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
- A POV on another connected grid is available while that grid is connected. Disconnecting ends an active remote POV. Reconnecting makes its assigned toolbar action usable again.
- Copying POV Controller settings also copies its toolbar pages. On supported cockpit and control-seat toolbar pastes, **Enter POV** and **Control Only** actions keep their original slots and pages when the destination has the matching controllers. Pasted actions only keep valid targets on the destination's connected ship.
- If a save contains Faithless Industries blocks, use **Start Faithless Industries.cmd** or the [Prototype Hub launch steps](#launch-through-keens-prototype-hub). The standard Steam launch can run other worlds without this plugin.
- If the blocks are missing, close the game and check that you extracted the full ZIP. When using the Hub, also check that **Extra args** points to both the DLL and the `.vrgproj` in that extracted folder.
- If the launcher cannot find Steam, run the bundled **find-game.ps1** with the **-SteamDir** option and point it at the folder containing **steam.exe**.
- For troubleshooting, Faithless Industries writes logs under **%APPDATA%\SpaceEngineers2\Faithless Industries**. The main game logs are under **%APPDATA%\SpaceEngineers2\Temp\Logs**. Include the game build and relevant log when reporting an issue.

## Updating

Close Space Engineers 2, download the newer ZIP, and extract it into a fresh folder. Use the new folder's launcher or update **Extra args** to point to the new DLL and content project. Existing worlds that used the earlier POV Controller package still reference the same project and block IDs.

**Today’s innovations for an uncertain tomorrow.**
