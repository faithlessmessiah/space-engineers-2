# G.H.O.S.T. Plate operator and integration guide

*Faithless Industries 1.2.3 · By Faithless Messiah*

## A suspension system for ships that work close to the surface

Give a survey sled room to skim rough ground, a cargo platform a way to carry an uneven load, or a service craft the ability to hold a working gap beside a station. The G.H.O.S.T. Plate turns the surface below the hull into a reference for lift, braking, and parking. Put the plates where the hull needs support and set the clearance in the terminal. The same system works alongside skid rails or wheels, which can take the load when the craft settles.

### How the field works in-universe

**HOVER** stands for **Harmonic Oscillation Vectorized Equilibrium Regulator**. Think of it as the plate’s field generator and feedback controller. It establishes a **GEL**, or **Gravitational Exclusion Layer**, between the plate and the nearby surface. Think of GEL as an adjustable cushion. As the craft closes on the surface, the controller directs more repulsion to the corners that need it. Once the gap stabilizes, each corner supplies its share of support. **GLIDE**, or **Gravitic Laminar Induction-Driven Equilibrium**, is the resulting state of controlled clearance as the hull travels along the surface. The craft’s usual controls still supply propulsion and steering.

In the game, each plate measures four corner gaps and applies repulsive force along its own axis. Firm lift uses the measured gap and how quickly it is closing to brake toward your target. Aligned plates can share steady support across an uneven load, and corners share each plate’s force budget in proportion to demand. On a suitably aligned plate, a forward probe can pick up rising terrain. If the forecast misses, Firm can still react when measured clearance starts closing. The field fades near the edge of GEL Reach and works near sensed surfaces in atmosphere or vacuum. It takes electricity to hover, and a fast approach can use up the available clearance before the plate can slow the craft.

## Choose a plate size

- **0.5 m · 150 kN.** Up to **2.5 m GEL Thickness** and **5 m GEL Reach**. Useful for compact skimmers and for supporting an edge or a corner where space is tight.
- **1.5 m · 2,000 kN.** Up to **5 m GEL Thickness** and **10 m GEL Reach**. A starting point for general-purpose hovercraft and cargo sleds.
- **2.5 m · 8,000 kN.** Up to **10 m GEL Thickness** and **20 m GEL Reach**. Choose it for heavy platforms with room to feed the plate and enough clearance to recover under load.

These are force ratings and setting limits. Each plate has a **4 MW** electrical input cap, and the grid must be able to deliver that power alongside propulsion and other loads. The same load at a larger gap generally costs more to support. As a reference, holding **100 kN at a 2.5 m gap** requests about **58 kW** in steady hover, including the **2 kW** standby draw. At the same gap, a large plate can deliver about **7,100 kN** at its own 4 MW cap in the steady-state model. Actual support depends on the gap, motion, corner contact, orientation, and power allocation.

When using the adjustable grid speed limit from a cockpit or saddle, begin with a low limit and verify battery discharge power under repeated corrections. A vertical rear plate may use only standby power during ordinary driving and engage only when terrain enters its outward sensing direction.

## Install and commission

1. Launch Faithless Industries and open a single-player world or a copy of a save. Search the build menu for **GHOST Plate** and select a size. Fit the working face toward the surface you want to follow. For the first test, mount a plate near the loaded center of mass, facing down toward flat terrain.
2. Power the craft and turn the plate on. Start with the placement defaults below and **Follow Surface**. Approach slowly and allow the craft to settle. Check actual clearance at the lowest part of the hull and look at the terminal electricity readout.
3. For a larger or unevenly loaded hull, spread aligned plates around its working center of mass and keep their initial target gaps equal. Recheck after adding cargo or moving batteries. Mount some downward-facing lift near the nose if the first uphill transition closes the front clearance. If you recess a plate, account for the hull extending beyond its sensing face.
4. Test at low speed on flat terrain, then on a gentle incline. Increase speed gradually while watching clearance and grid output. At a crest the terrain can fall out of reach, and the next landing depends on how quickly the field reacquires it and how much force and power are available. Retain conventional flight controls for maneuvers and recovery.

## Tune the terminal controls

New plates start with the following GEL Thickness and GEL Reach settings.

- **0.5 m plate** · 2 m thickness, 5 m reach.
- **1.5 m plate** · 3 m thickness, 10 m reach.
- **2.5 m plate** · 7 m thickness, 20 m reach.

Every new plate starts with **Plate Inertial Dampening** at **1** and **Face Offset** at **0 m**. Existing plates keep their saved flight settings.

- **GEL Thickness** sets the target gap from the sensing origin. Set it to **0 m** for docking with Surface Attraction and no repulsive lift or approach braking on that plate. Raise it to give a low hull more room, and check the electrical load again. If it dips below target during a hard approach, compare the plate’s electricity readout and the clearance at the actual hull.
- **GEL Reach** sets the maximum sensing distance. Reach must be at least **0.5 m** greater than Thickness. More Reach gives the plate a larger sensing envelope along its face. The separate forward probe has its own speed-dependent range.
- **Face Offset** shifts where the corner sensors measure the gap along the plate’s facing. Use it to account for a recessed mount, then check physical hull clearance. A large offset can move the sensing origin beyond a nearby surface.
- **Plate Inertial Dampening** adds sideways braking and gentler yaw damping as you release the controls. Start at **0** and increase it a little at a time if the craft drifts or keeps turning. This is separate from the ship’s stock inertial dampeners and Firm’s automatic vertical braking.
- **Leveling Reference** lets you choose the craft’s attitude. **Follow Surface** aims for similar corner clearances over a steady slope. **Blended Leveling** aims roughly halfway between the sensed slope and the gravity horizon. **Level to Gravity** holds the gravity horizon while accounting for the corner with the tightest clearance. The downstream end can ride higher in that mode.
- **Near-Surface Gyro - Pitch** and **Near-Surface Gyro - Roll** let stock gyros operate on that axis when set to **Active**. **Disabled** lets the plates handle that axis while a powered plate on the grid is coupled to a suitable surface. The stock gyro regains authority when coupling is lost. Yaw stays available. Fresh plates start with both set to **Disabled**. Existing plates keep their saved choices.

Select multiple plates or save them as a block group to adjust a common setting. Group sliders use the range shared by the selected sizes. Changing one setting preserves the other per-plate values. To carry an entire setup over, use the terminal’s **Copy Block Settings** on a source plate, then **Paste Block Settings** on the destination plate or group. Destination limits still apply.

### Zero-gravity damping and docking

In zero gravity, a powered G.H.O.S.T. Plate with **Plate Inertial Dampening** above zero can slow sideways drift along its face after you release the movement and rotation controls. It needs to detect a suitable surface within **GEL Reach**. With at least two corners detecting the surface, the plate can also damp yaw. Beyond reach, the plate provides no damping. The ship’s stock inertial dampeners operate independently.

For a horizontal approach in zero gravity, fly over a docking deck with the plates facing down and parallel to the deck. Use forward thrust to start the approach, then release the controls. Once the deck is within **GEL Reach**, the plates can slow your forward glide because it runs along the face of the plates. The same damping helps settle cross-deck drift as you line up the connector. In a test rig, you can disable the other thrusters so the plate’s braking is easier to see. Use the connector to secure the ship.

### Moving cargo decks

An independent carrier ship's deck can serve as a surface, even while it travels or turns. With the plates facing the deck, hover clearance and surface attraction work within GEL Reach, and plate inertial dampening responds to drift relative to the deck. Park also measures settling speed relative to that deck. The plates ignore their own grid and other grids physically attached to it, including mechanical joints, connected connectors and locked magnetic plates. Release those attachments before using the field to reposition a load. For a free-floating cargo test, disable the cargo ship's stock thruster dampeners so they do not oppose the carrier's motion.

### Surface Attraction

**Surface Attraction** defaults to **Off**. Select **Zero G** to allow a pull when there is no local gravity, or **All Conditions** to allow it in both zero gravity and gravity. While either mode is selected, **Attraction Strength** sets the pull on a **0–10** scale, starting at **2**. Zero disables the pull.

The pull moves the craft carrying the plate toward a detected surface, such as an asteroid, station deck or independent ship, when the gap is above **GEL Thickness** and inside **GEL Reach**. Mount the plate on the approaching ship and point it at the dock. It ramps up as you drift away from the target gap, fades near the reach limit, and eases off if the gap is already closing quickly. Over a docking deck, this can bring you back toward your target clearance. **Plate Inertial Dampening** handles drift along the deck.

**Pull Dampening** is **On** by default and uses that distance taper. Turn it **Off** for a firmer pull across the whole sensing gap, including the last few centimeters of a **0 m GEL Thickness** docking approach. The pull still eases off if you are closing too fast and stops at the target gap or outside GEL Reach. This setting only changes Surface Attraction.

To switch attraction during flight, add **Toggle Surface Attraction** from a plate or plate group to the pilot-seat toolbar. It switches between **Off** and each plate’s last enabled mode. If a plate has never used attraction, the toggle starts in **Zero G**.

### Plate lighting

All plates use the built-in lighting preset, including plates already placed in a saved world. Each size scales its halo to the plate face. A powered plate keeps a faint blue halo and ground patch while it senses a surface within **GEL Reach**, including at equilibrium or while parked. When a plate adds lift to correct its height, the ground patch fades toward white and its soft edge briefly expands and contracts. Once the correction subsides, the patch settles back toward blue. When the plate loses the surface, the halo switches off and the ground light fades away.

Use the light as a quick visual cue when filming or checking a hovercraft from outside. A plate can glow blue while carrying steady lift. A short, whiter pulse shows a height correction, for example when crossing a rise or a dip. For a numerical reading, use the HUD marker.

### Read the lift percentage on the HUD

Enable **Show On HUD** for a plate and use a marker display mode that shows titles. An individual plate’s title starts with its current delivered lift, such as **(42%) Forward Port Plate**. Putting the value first keeps it readable when a long name is shortened. The percentage is relative to that plate’s own rated maximum force, so a large and small plate showing the same percentage can be delivering different amounts of lift. The distance-only marker keeps the stock distance readout.

Compare the percentages while hovering with cargo, then watch the forward and rear plates as you cross a rise. The markers show which plates carry the steady load and which add force during the correction.

### Stagger plate engagement

Downward-facing plates at different mounting heights can see different ground clearances at the same hull height. **Face Offset** lets you adjust that measured clearance without moving the block. Increasing it moves the sensing origin toward the ground, so the plate reads a smaller gap as long as the surface is still in front of the sensors.

With the same GEL Thickness and Reach, a lower-mounted plate or a plate with a larger Face Offset can start correcting sooner. A higher-mounted or more recessed plate can add support later as the gap closes. This lets a main set carry steady hover while a second set adds lift on a rise or as the craft settles into a dip. Lift builds progressively with clearance and closing speed. Test one change at a time and check clearance at the lowest part of the hull.

## Recall settings from the cockpit toolbar

1. Sit in the pilot seat or Neural Link Flight Seat and press **G** to configure the grid toolbar. Drag a G.H.O.S.T. Plate or a group containing only G.H.O.S.T. Plates to a slot.
2. Choose a **Set** action for GEL Thickness, GEL Reach, Face Offset, Plate Inertial Dampening, near-surface gyro Pitch or Roll, or Lower on Park. Enter the value to store with that slot. For leveling, choose **Follow Surface**, **Blended Leveling**, or **Level to Gravity** directly.
3. Press the slot while seated to apply the stored setting. For example, assign **Set GEL Thickness (m)** twice, once at **1 m** for a dock approach and once at **2 m** for uneven ground. A thickness preset still needs the existing Reach to be at least **0.5 m** greater. For a taller setup, recall the longer Reach before the taller Thickness. Plate size limits apply when a preset runs, including on mixed-size G.H.O.S.T. groups.

## Park and release

1. Approach a surface within reach and slow down. The Ghost Plate **Park** prompt appears when the craft is at **1 km/h or slower**, rotating slowly, and has settled for about a quarter second. You can also press **P** or your remapped Park command early to arm it.
2. With **Lower on Park** off, the plates lock the craft at the current hover gap when it settles. With it on, gravity lowers the craft as before. In zero gravity, select **Zero G** or **All Conditions** under **Surface Attraction** and set **Attraction Strength** above zero. The plates then draw the craft toward the surface before locking. With pull disabled in zero gravity, a plate set to Lower on Park will neither descend nor lock. Wait for the cockpit’s parked indicator before treating the craft as held.
3. During the zero-G descent, Park blocks manual thrust input so you can’t fly away while the plate is settling. Press the same Park command again to cancel the descent or release the lock and resume flying at the configured target gap.

## Trigger actions when plates find or lose a surface

1. Open an **Event Controller** and choose the stock **Sensor Active** parameter before adding the G.H.O.S.T. Plates you want to watch.
2. Use **Equal To**, **On**, and **Or**. The True action runs when at least one watched plate detects a surface. The False action runs when the last watched plate loses detection. Choose **And** if you instead need every watched plate to detect a surface before the True action runs.
3. Put your warning or fallback action under **When False** and the recovery action under **When True**. An enabled plate with standby power reports a surface when any of its corner sensors sees one within GEL Reach. The state must hold for about a quarter second before it changes, so a brief missed reading does not trigger the action.

The 2.5 m plate can mount on its underside. When stacking layers, adjust **Face Offset** to align their sensing heights.

[Installation and other Faithless Industries blocks](README.md) · [Release notes](RELEASE-NOTES.md)
