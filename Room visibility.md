
What the camera shows depends on the room the player is in.

## The rule

| Room            | Mode     | What's visible                                                                                                                                               |
| --------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [[Lounge]]      | Isolated | The lounge, and the bit of the next room through each door. Everything else is black void.                                                                  |
| [[Toilet]]      | Isolated | The toilet, and the bit of lounge through its door. Everything else is black void.                                                                           |
| [[Outer deck]]  | Open     | Everything.                                                                                                                                                  |
| [[Lounge roof]] | Open     | Everything.                                                                                                                                                  |
| [[Bridge]]      | Open     | Everything except the bridge roof and the radar mast and horn on it.                                                                                                  |
| [[Car deck]]    | Gradient | At the open rear: everything. Walking forward into the enclosed part: everything except the car deck fades out, until it's a room in a void like the lounge. |

- **The room you're in opens:** its roof is hidden and its camera-facing walls are cut. Every other visible room renders closed, as the outside of a ship. The lounge's and toilet's ceilings belong to the rooms above them, which are dark while you're inside; the bridge hides its own roof.
- **The opening follows the doorway** like the fades: across a door, the walls of the room you leave rise as the walls of the room you enter drop. Nothing pops.
- **Wall cuts aren't a design decision.** One global cut height for now (0.4 m). Some walls may stay full height where nothing important sits directly behind them.

## The three modes

- **Isolated:** the current room at full visibility, everything else at 0.
- **Open:** everything at full visibility, minus the room's hide list. The bridge's hide list is the bridge roof and the radar mast and horn on it. They fade out across the wheelhouse door as the bridge opens, like the walls, and back in as you leave.
- **Gradient:** the car deck. Two markers along the ship's long axis, `fade_start` and `fade_end`. The rest of the ship fades from 1 to 0 as the player moves from one to the other (smoothstep on the player's position projected onto the axis). The stairs down from the outer deck are part of the outer deck's volume all the way to their foot, so the whole ship stays visible on them; the car deck starts as you step off. `fade_start` sits a few metres forward of the stair foot, `fade_end` 1 m aft of the enclosed part.

**The lead on the car deck.** From the open rear, the decks above hide the enclosed floor, so the player can't click it. The fade has to be done before the player needs to click into the enclosed part, so `fade_end` sits at or slightly aft of where the enclosure starts. Tune by playing.

## One value per room

A single script on the ship scene (not an autoload, so it resets with the reload) gives every room a visibility value from 0 to 1, every frame:

- The current room: 1.
- Every other room: 0 in an isolated room, 1 in an open room (0 if it's on the hide list), `1 − t` on the car deck gradient.
- The **exterior** (sea, deck fog volume) counts as one more room in the "everything else" set.
- **No timed fades.** Every fade follows the player's position, so walking back plays it in reverse. In a doorway out of an isolated room, each value blends from what one side shows to what the other side shows across the door (about 1 m, tunable): a small car deck gradient. Jumps (spawn keys, the loop reset) snap.

That one value drives everything:

| What     | How                                                                                                                                                                                                                                          |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Geometry | Albedo, specular and emission fade toward black into the void. On the greybox each room gets its own copies of its materials, darkened by the value; with the art test's shaders it becomes `instance uniform float room_visibility`. At 0, the room's root is set invisible, which also cuts draw calls. |
| Lights   | Energy × visibility, multiplied on top of the loop clock. Base energies stored at startup. Replaces `room.gd`'s 15% dimming.                                                                                                                 |
| NPCs     | Each NPC belongs to the room it's standing in and takes that room's visibility. Walking through a doorway, it fades across the doorway's blend, as the rooms do. |
| Exterior | Sea plane and deck `FogVolume` fade with the exterior value.                                                                                                                                                                                 |
| Clicks   | The click raycast skips hits in rooms below 0.5 visibility. Otherwise, clicking into the enclosed car deck hits the faded outer deck floor above it and sends the player upstairs.                                                           |
| Audio    | Not affected. The gunshot, the horn and the Groomsman banging on the toilet door carry everywhere.                                                                                                                                           |

**Fade style:** fade to black, since it blends straight into the void. Dither out (the art test's 4×4 Bayer `dither_fade`) is the fallback if the fade to black looks muddy halfway through.

## Doors and boundaries

- **Doors leak.** From an isolated room, the floor just past each door shows (about 1.2 m past the wall), fading into the void, so you can see there's a door. Clicking it walks you through. For now that's every door out of the lounge and the toilet, both ways; once there are real doors, a closed one (the toilet's) may stop leaking.
- **A walk never stops in a doorway.** A click that would end in a door's blend ends just clear of it, on the side clicked: the leak takes you through, your own floor by the door keeps you in. So the rooms always settle fully lit or fully dark.
- **The current room changes when the player enters a different room volume**, not when they leave one. Standing in a doorway can't flicker between rooms.
- Every walkable spot, stairs and doorways included, belongs to exactly one room volume.
- **The fade doesn't depend on that switch.** It comes from the player's position across the doorway, so it's smooth even though the current room changes at one line.

## Authoring in Blender

Per room, in its own collection (the per-room split is already planned in [[Tech notes]]):

- Visual meshes, and simplified collision in two parts: walk (floors and stair slopes, the only thing clicks land on) and block (walls, railings, furniture).
- The room volume as box empties. A curved wall gets boxes stepping round it, inside it for the room and outside it for the room beyond, so standing outside a wall never counts as being inside.
- Walls: one object per wall, facing out of the room, so the camera-facing ones can be cut.
- Custom properties: `mode` (`isolated`, `open`, `gradient`).
- Car deck: `fade_start` and `fade_end` empties.
- Doors out of isolated rooms, and the wheelhouse door (for the roof's fade; it doesn't leak): a `doorway` empty on the threshold, with the room on the other side (`to`) and the door's size. It faces out of its room.
- Bridge roof and radar mast: their own objects in the bridge's collection, named so the bridge can list them as hidden. The horn is its own model, put under the bridge in Godot.


## Open

- **Other rooms render closed when you're outside:** roofs on, walls intact, so from the deck the lounge is a superstructure, not a cutaway. Confirm.
- Doorway fade width: 1 m to start, maybe 0.5 m.
- Whether fade to black holds up or dither is better.
- **Isolated rooms' windows** look onto the void. The glass glows with the loop clock's fog colour (art pass, see [[The art test's look on the ship]]). Real views out are in [[Ideas#The ship's look|Ideas]].
- Global volumetric fog inside isolated rooms: keep it, or thin it there?
- Shadows on the car deck as the decks above fade out. Hidden geometry stops casting shadows.
- The hiding-box second camera on the car deck: does it follow the same rules?
- Cut height: one global value, or per room.