# Magnetic plate lock status

The **Magnetic Plate 0.25 m** is a compact version of the stock magnetic plate, with a single-cell mounting face and the usual native locking controls and status indicator. It can be used with the Event Controller instructions below.

1. Open an **Event Controller** and set **Parameter** to **Block Connected**. This includes magnetic plates with Faithless Industries loaded. Changing the parameter clears the watched-block list, so choose it before adding blocks.
2. Add the magnetic plates you want to watch. Set **Comparison Mode** to **Equal To**, **Compared value** to **On**, and **Condition Mode** to **Or**. The first plate that locks triggers **When True**. **When False** triggers after the last locked plate releases. Choose **And** when the job requires every selected plate to lock.
3. Use the dropdown over the action slots to edit **When True** and **When False**. For a status LCD, configure **Set Text** with a message on each toolbar, such as **MAGNET LOCKED** and **MAGNET RELEASED**. Set the status screen’s content mode to **Text and Image**.
4. For a built-in cockpit or control-seat display, put **Set Selected Surface** for the same block in the slot before **Set Text** on both toolbars. The action counts from zero, so **CustomDisplay04** uses **3**. A standalone LCD has only one surface and can go straight to **Set Text**.

[Faithless Industries player guide](README.md)
