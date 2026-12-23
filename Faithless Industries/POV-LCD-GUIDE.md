# POV LCD Camera Guide

Use existing cockpit, control-seat, and standalone LCDs to watch docking points, crane tools, and blind spots. Each screen remembers its own cameras and picture settings. The display receives a separate camera render, so its lighting and framing can differ from the pilot’s exterior view.

## Set up and switch feeds

1. Power an existing LCD, cockpit, or control seat. Put a **POV Controller**, **POV Connector** or **POV Camera 0.25 m** on the same connected ship.
2. Open the LCD block, cockpit, or control seat in the Control Panel. For a block with several screens, first use **Selected Surface** to choose the one you want. Set **Content Mode** to **POV Camera**.
3. Set **Camera Selection** to **All Cameras** to automatically include every eligible POV source across the ship and connector-linked grids. Newly connected cameras join the list and disconnected cameras leave it. To make a specific list, choose a camera or connector under **POV Cameras** and select **Add to Selection**. Use **Remove from Selection** to remove a manually selected source.
4. To switch feeds while seated, drag the LCD block or seat into the cockpit toolbar and choose **Cycle LCD POV**. A standalone LCD cycles its own list and wraps at the end. On a block with multiple screens, the action cycles the first configured POV surface. Each surface still stores its own list.
5. To change night vision from a cockpit toolbar, timer, or Event Controller, drag the LCD block or seat into an action slot. Choose **Set Night Vision** and select **Off**, **Green**, or **White** under **Mode**, or choose **Cycle Night Vision** to step through all three with one button. A standalone LCD uses its own screen automatically. For a cockpit or seat with multiple displays, choose the assigned name under **Display**. If display names are unavailable, use the screen’s number in **Selected Surface**, starting at **1**. The slot keeps targeting the same screen after a rename. These actions apply to surfaces in **POV Camera** mode.

Each display with at least two selected cameras cycles its own list in order every **5 seconds** by default. Change **Camera Change Interval** below the selected-camera list to any value from **1–60 seconds**, or set it to **0** for manual switching. The interval has no effect with a single selected camera. Manually cycling that display restarts its interval.

## Relative Default Zoom and live camera control

- On the desired LCD or seat surface, set **Relative Default Zoom** from 0 to 20. New and older unconfigured surfaces start at 5; zero is the normal unzoomed view.
- Put **Select Camera for Zoom** for your source camera on the POV Controller's toolbar. Enter **Control Only**, activate that slot, and use the mouse wheel to move one level at a time. Displays showing that camera follow its zoom; the active Weapons Junction remains selected, so you can aim and fire independently.
- The LCD remembers its last zoom level while switching controls or camera feeds during the game session. Its enabled title appends the signed change from the saved default, such as (+3) or (-2), omitting the suffix at the default. A new session starts from the saved baseline.
- From a seat toolbar, timer or Event Controller, choose **Set Relative Default Zoom** and select the display and desired level.
- Enable **Aiming Sight** in the source camera's terminal to show a centered reticle on all LCDs viewing that source.
- Use Details **Copy/Paste** between compatible standalone LCDs or seats to transfer saved display settings, including the baseline, camera links and per-source rotation. Transient wheel adjustments are session state.

## Picture controls and camera titles

**Orientation.** Set **LCD Feed Rotation** on the source to correct its mounting in 90-degree steps. To override it on one screen, highlight that source in **Selected POV Cameras**, then set **Selected Camera Rotation**. Choose **Use Camera Setting** to follow the source again. The feed crops to the screen’s proportions.

**Picture and performance.** **Refresh Rate** targets 1 to 60 frames per second per screen. New feeds default to 60 and existing feeds keep their saved rate. Active screens share one camera render per game frame, so delivered refresh can be lower when several feeds are active. **Render Resolution** offers **Low** at 128, **Medium** at 256, and **High**, the default, sized to the screen’s longer texture dimension up to 2048 pixels. High renders finer scene geometry. Powered POV screens can double their stock texture dimensions. **Text and Image** uses the stock texture size. Use a lower refresh target or capture resolution if several feeds make the game less smooth.

**Brightness and labels.** **POV Brightness** adjusts the feed from −2 to +5, with 0 neutral. Each screen smooths changes in automatic exposure independently. **Show Camera Title** is off by default. Turn it on to display the source’s name on a black background at 75% opacity. **Title Position** offers nine positions with matching text alignment. **Title Size** offers Small, Medium, Large, and Extra Large. The title stays upright when the picture rotates.

**Alt Title** appears directly under **Show Camera Title** when titles are on. It defaults to **No Video Feed...** and uses the same position and size as the camera name. While a selected source is available, the display shows that camera and its name. When none are available, the display goes black and shows the alternate title. Each display saves its own alternate title. Turn **Show Camera Title** off to hide both titles.

Camera lists, active sources, and display options save per screen. Renaming the blocks keeps their camera links. The current feed holds its last frame between updates, including while another screen on the same cockpit or seat changes text or color.

## Branded static images

In **Text and Image** mode, use the standard **Available Images** list to choose **Faithless Messiah** (2048 × 2048, wordless gray bust) or **Faithless Industries** (3072 × 2048, full-color logo with lettering). Use the faded bust as a background for native LCD text. Preserve Aspect Ratio can help keep either image's proportions on differently shaped screens. Text and image settings remain saved while a live POV feed is selected.

## Night Vision and headlights

- **Off** shows a normal color feed that darkens in low light. Headlights still illuminate terrain and nearby objects.
- **Green Phosphor** adds a green monochrome view in low light. Use it to see terrain contours and objects beyond the strongest part of the beam.
- **White Phosphor** adds a cool blue-white monochrome view in low light. Choose it when that palette makes features easier for you to distinguish.

Both phosphor modes fade in and out automatically. Orbital cameras use their own exposure range, and zoom changes preserve the previous exposure history to reduce color flicker. A short hold and separate light thresholds keep the display from flipping repeatedly when lighting changes near dusk or when the camera passes a light. Choosing a phosphor mode enables the automatic effect for that screen. Use the actions under [Set up and switch feeds](#set-up-and-switch-feeds) to select a mode from a timer, toolbar, or Event Controller.

The camera renders lamp coverage from its own viewpoint. The normal nighttime picture preserves faintly lit detail, and the feed uses a continuous spotlight beam without projected surface patterns or harsh louver bands. Point lights still follow the game’s shadow settings. This applies automatically to existing POV screens.

## Combine the displays with other features

- **Crane:** Give one screen a fixed tool camera and another a list of approach views. Leave cycling at zero on the tool screen. Use [Control Only](POV-CONTROLLER-GUIDE.md#operate-a-controller-from-the-cockpit-with-control-only) to work the arm from the seat, and drive a separate Text and Image display with [magnetic lock status](MAGNETIC-LOCK-GUIDE.md).
- **Docking:** Add a [POV Connector](POV-CONNECTOR-GUIDE.md) as a rear-view source. Assign a Night Vision action to its display and keep the forward driving screen in normal color.
- **Several simultaneous feeds:** Keep **High** on the main screen and start with **Medium** or a lower refresh target on secondary screens. Check frames per second in the seat while the other displays are already active.

[Faithless Industries player guide](README.md)
