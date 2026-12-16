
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
- **Gradient:** the car deck. Two points along the ship's long axis, `fade_start` and `fade_end` (the `FadeStart` and `FadeEnd` markers in the car deck's scene). The rest of the ship fades from 1 to 0 as the player moves from one to the other (smoothstep on the player's position projected onto the axis). The stairs down from the outer deck are part of the outer deck's volume all the way to their foot, so the whole ship stays visible on them; the car deck starts as you step off. `fade_start` sits a few metres forward of the stair foot, `fade_end` 1 m to the rear of the enclosed part.

**The lead on the car deck.** From the open rear, the decks above hide the enclosed floor, so the player can't click it. The fade has to be done before the player needs to click into the enclosed part, so `fade_end` sits at or just to the rear of where the enclosure starts. Tune by playing.

## One value per room

A single script on the ship scene (not an autoload, so it resets with the reload) gives every room a visibility value from 0 to 1, every frame:

- The current room: 1.
- Every other room: 0 in an isolated room, 1 in an open room (0 if it's on the hide list), `1 − t` on the car deck gradient.
- The **exterior** (sea, deck fog volume) counts as one more room in the "everything else" set.
- **No timed fades.** Every fade follows the player's position, so walking back plays it in reverse. In a doorway out of an isolated room, each value blends from what one side shows to what the other side shows across the door (about 1 m, tunable): a small car deck gradient. Jumps (spawn keys, the loop reset) snap.

That one value drives everything:

| What     | How                                                                                                                                                                                                                                          |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Geometry | Albedo, specular and emission fade toward black into the void. Each room gets its own copies of its materials, darkened by the value. A room over or in front of the one you're going into fades by transparency instead (below). At 0, the room's root is set invisible, which also cuts draw calls. |
| Lights   | Energy × visibility (× 0 while a light switch has the lamp off; a room switched off also has its colours darkened). Base energies stored at startup.                                                                                                                 |
| NPCs     | Each NPC belongs to the room it's standing in and takes that room's visibility. Walking through a doorway, it fades across the doorway's blend, as the rooms do. |
| Exterior | The sea, the fog and the rain fade with the exterior value, so an isolated room has no fog inside.                                                                                                                                           |
| Clicks   | The click raycast skips hits in rooms below 0.5 visibility. Otherwise, clicking into the enclosed car deck hits the faded outer deck floor above it and sends the player upstairs.                                                           |
| Audio    | Not affected. The gunshot, the horn and the Groomsman banging on the toilet door carry everywhere.                                                                                                                                           |

**Fade style:** a room you can't see into fades to black, since it blends straight into the void. Dither out (the art test's 4×4 Bayer `dither_fade`) is the fallback if the fade to black looks muddy halfway through.

**Over or in front: see-through.** A room over the one you're going into, or in front of it from the camera, would go black across it before it disappeared: the lounge roof over the lounge, the decks above the car deck. Those fade by transparency instead, keeping their colours, so the room you're entering shows through them as they go. Which rooms they are is the room's own list, `see_through`:

- [[Lounge]]: the [[Lounge roof]], and the exterior (the chimneys stand in front of the lounge's front windows).
- [[Car deck]]: every other room and the exterior, since they're all above it.
- Every other room: none. From the outer deck into the lounge, or from the lounge into the toilet, what fades is beside you, so it goes dark.

In a doorway both sides' lists count, so a room never switches style while it's part faded. The cast take the style of the room they stand in. The bridge's hidden roof and mast already faded by transparency, and still do.

## Doors and boundaries

- **Doors leak.** From an isolated room, the floor just past each door shows (about 1.2 m past the wall), fading into the void, so you can see there's a door. Clicking it walks you through. That's every door out of the lounge and the toilet, both ways. A closed door (the toilet's when it's taken) may stop leaking later.
- **A walk never stops in a doorway.** A click that would end in a door's blend ends just clear of it, on the side clicked: the leak takes you through, your own floor by the door keeps you in. So the rooms always settle fully lit or fully dark.
- **The current room changes when the player enters a different room volume**, not when they leave one. Standing in a doorway can't flicker between rooms.
- Every walkable spot, stairs and doorways included, belongs to exactly one room volume.
- **The fade doesn't depend on that switch.** It comes from the player's position across the doorway, so it's smooth even though the current room changes at one line.

## Authoring a room

A room is two halves paired by name (see [[Tech notes#Importing the ship]]): its shell in the ship model, made in Blender, and its scene in Godot, which holds everything else. The details are in `ferry/ship/README.md` and each room's own README.

**The shell**, one collection per room:

- Visual meshes, and simplified collision in two parts: walk (floors and stair slopes, the only thing clicks land on) and block (walls, railings, furniture).
- Walls: one object per wall, facing out of the room, so the camera-facing ones can be cut.
- The bridge roof and radar mast: their own objects, named so the bridge can list them as hidden.

**The room's scene:**

- The room's volume (`Volume`): box shapes, with the room's mode (`isolated`, `open`, `gradient`). A curved wall gets boxes stepping round it, inside it for the room and outside it for the room beyond, so standing outside a wall never counts as being inside.
- The bridge's volume lists what it hides, by name: the roof and mast in the shell, the horn's trumpets in its own scene.
- The volume lists the rooms that fade see-through on the way in (`see_through`): those over it or in front of it.
- The car deck's volume points at its `FadeStart` and `FadeEnd` markers.
- A `Doorway` on the threshold of each door out of an isolated room, and of the wheelhouse door (for the roof's fade; it doesn't leak), with the room on the other side (`to`) and the opening's size. It faces out of its room and draws its outline in the editor. Its `Spill` is the leak.
- The lights, under their lamps, and a `WallMount` per wall saying what hangs on it, so it hides when the wall is cut.


## Open

- **Isolated rooms' windows** look onto the void. The glass glows with the loop clock's fog colour (art pass, see [[The art test's look on the ship]]). Real views out are in [[Ideas#The ship's look|Ideas]].
- Shadows on the car deck as the decks above fade out. Hidden geometry stops casting shadows.
- The hiding-box second camera on the car deck: does it follow the same rules?
