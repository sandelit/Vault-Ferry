
What the camera shows depends on the room the player is in. Replaces the art test's wall cutaway, which cut every camera-facing wall on the ship by height. Back to [[Tech notes]]. Tasks are in [[TODO]], story 3.

## The rule

| Room            | Mode     | What's visible                                                                                                                                               |
| --------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [[Lounge]]      | Isolated | The lounge only. Everything else is black void.                                                                                                              |
| [[Toilet]]      | Isolated | The toilet only. Everything else is black void.                                                                                                             |
| [[Outer deck]]  | Open     | Everything.                                                                                                                                                  |
| [[Lounge roof]] | Open     | Everything.                                                                                                                                                  |
| [[Bridge]]      | Open     | Everything except the bridge roof.                                                                                                                           |
| [[Car deck]]    | Gradient | At the open rear: everything. Walking forward into the enclosed part: everything except the car deck fades out, until it's a room in a void like the lounge. |

- **The room you're in opens:** its roof is hidden and its camera-facing walls are cut. Every other visible room renders closed, as the outside of a ship. (Proposed; see Open.)
- **Wall cuts aren't a design decision.** Cut height can be tuned globally or per room. Some walls may stay full height where nothing important sits directly behind them.

## The three modes

- **Isolated:** the current room at full visibility, everything else at 0.
- **Open:** everything at full visibility, minus the room's hide list. The bridge's hide list is the bridge roof.
- **Gradient:** the car deck. Two markers along the ship's long axis, `fade_start` and `fade_end`. The rest of the ship fades from 1 to 0 as the player moves from one to the other (smoothstep on the player's position projected onto the axis).

**The lead on the car deck.** From the open rear, the decks above hide the enclosed floor, so the player can't click it. The fade has to be done before the player needs to click into the enclosed part, so `fade_end` sits at or slightly aft of where the enclosure starts. Tune by playing.

## One value per room

A single script on the ship scene (not an autoload, so it resets with the reload) gives every room a visibility value from 0 to 1, every frame:

- The current room: 1.
- Every other room: 0 in an isolated room, 1 in an open room (0 if it's on the hide list), `1 − t` on the car deck gradient.
- The **exterior** (sea, deck fog volume) counts as one more room in the "everything else" set.
- Room changes tween over ~0.5 s. The car deck gradient follows the player's position directly, with no tween.

That one value drives everything:

|What|How|
|---|---|
|Geometry|`instance uniform float room_visibility` in `prop_flat`, `wall_cutaway` and an emissive shader for bulbs and tubes. Albedo and emission fade toward black into the void. At 0, the room's root is set invisible, which also cuts draw calls.|
|Lights|Energy × visibility, multiplied on top of the loop clock. Base energies stored at startup. Replaces `room.gd`'s 15% dimming.|
|NPCs|Each NPC belongs to the room it's standing in and takes that room's visibility.|
|Exterior|Sea plane and deck `FogVolume` fade with the exterior value.|
|Clicks|The click raycast skips hits in rooms below 0.5 visibility. Otherwise, clicking into the enclosed car deck hits the faded outer deck floor above it and sends the player upstairs.|
|Audio|Not affected. The gunshot, the horn and the Groomsman banging on the toilet door carry everywhere.|

**Fade style:** fade to black, since it blends straight into the void. Dither out (the art test's 4×4 Bayer `dither_fade`) is the fallback if the fade to black looks muddy halfway through.

## Doors and boundaries

- **Exits from isolated rooms are doors you click.** From the lounge, the deck isn't rendered, so there's nothing to click on. Clicking a door means "walk through it."
- **The current room changes when the player enters a different room volume**, not when they leave one. Standing in a doorway can't flicker between rooms.
- Every walkable spot, stairs and doorways included, belongs to exactly one room volume.

## Authoring in Blender

Per room, in its own collection (the per-room split is already planned in [[Tech notes]]):

- Visual meshes, simplified collision, and a box empty for the room volume.
- Custom properties: `mode` (`isolated`, `open`, `gradient`).
- Car deck: `fade_start` and `fade_end` empties.
- Bridge roof: its own object, named so the bridge can list it as hidden.

glTF extras should arrive in Godot as node metadata, so the importer can build the rooms from them. Check this on 4.7. Moving a room in Blender then never means editing Godot code.

## What it gives the design

- **The figure on the roof works for free.** Step out onto the deck and the whole ship is visible, figure included. The way up to the [[Lounge roof]] is back through the lounge, which is a void, so line of sight breaks without any special case.
- **Isolated rooms make sound the window to the rest of the ship.** Hiding in the toilet all loop means seeing nothing and hearing everything (see [[Toilet]]). The Smoker arrives at T+300 through the lounge door rather than being seen crossing the deck.

## Open

- **Other rooms render closed when you're outside:** roofs on, walls intact, so from the deck the lounge is a superstructure, not a cutaway. Confirm.
- Fade duration, and whether fade to black holds up or dither is better.
- Car deck marker placement.
- Global volumetric fog inside isolated rooms: keep it, or thin it there?
- Shadows on the car deck as the decks above fade out. Hidden geometry stops casting shadows.
- The hiding-box second camera on the car deck: does it follow the same rules?
- Cut height: one global value, or per room.