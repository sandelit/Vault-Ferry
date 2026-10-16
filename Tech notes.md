# Tech notes

Back to [[GDD]].

## Loop architecture

- **Two autoloads: `GameState` and `LoopManager`.**
  - `GameState` holds facts, world flags and `loop_count`. Keep facts and world flags as separate sets: the Elder's reactions need to tell "the player knows X" apart from "the world changed X".
  - `LoopManager` runs the clock, listens for the death event, plays the end-of-loop beat, increments `loop_count` and reloads the ship scene.
- **Reset by reloading the scene.** Autoloads survive `reload_current_scene()`, so the world resets for free while knowledge and flags carry over.
- **One death signal.** The sinking, the jump and the shooting all emit the same event. `LoopManager` picks the reset style (sinking or death freeze) from what caused it.
- **Loop length is a single exported value.** 400 s now; can grow.
- **Vignettes pause the clock** and return the player to the same second.

## NPC schedules

- A schedule is a `Resource`: a list of entries like "at T+240, go to the toilet, do X".
- Every soul uses the same system. Reactions to flags and events are layered on top.
- Resolution swaps dialogue and the final-minute reaction. It never edits the schedule.
- The exact seconds live here in Godot. The cast notes describe routines in words only, so the two don't drift apart.

## Debug tools (build early)

- Overlay showing the current second and `loop_count`.
- Toggle any flag or fact by hand.
- A key that sets `Engine.time_scale` to 10. Same mechanism as the railing gaze.
- Jump to a given second. This later ships as a player mechanic (the clock in the [[Deckhand's panel]] rolls time back and forward), so build it properly, not as a hack. Schedules are deterministic, so jumping can be a reload plus a fast simulation up to the target second, with permanent flags applied.
- **Empty-loop test:** run a loop with no input and assert the [[GDD#Baseline timeline|baseline timeline]]. Add a line for every new chain.

## Importing the ship

- **Split the model per room** in Blender before export (lounge interior, lounge roof, bridge roof, and so on), so each room can hide or fade its own roof when the player is inside. The lounge is the tricky one: its roof is also a walkable room.
- **Simplified collision** for the decks, not the visual mesh. Bake navigation from that.
- **Railings are walls for navigation.** Mark the spots where jumping is allowed separately.
- **One ship root node**, so the list in the final minute is just rotating it a few degrees while the camera stays level.
- The lifeboat isn't on the model yet and needs to be clearly visible from the camera angle.
- Check the [[Lounge roof]] sightline with the real camera before relying on the roof-figure idea.

## Removed test beds

The ship test (`ferry_test.tscn`) and the baked lightmap variant (`main_baked.tscn`) were removed in commit `51cd2d1` in `ferry/`. Both can be brought back from the commit before it, `ae1c31e`. What they taught:

**Ship test** (`scripts/ferry_test.gd`, `shaders/ship_cutaway.gdshader`): `models/Ferry.glb` walked in the art test's look.

- Blender (x, y, z) becomes Godot (x, z, −y), so the front of the ship points −Z.
- Click-to-move worked on every deck once the GLB's `-col` bodies were put on the solid and floor layers. Stair steps had their collision removed; the `-colonly` ramps under them carried the player.
- Cutaway: meshes starting more than 2.3 m above the player's deck were hidden, and everything on the camera side of the player was cut 0.6 m above that deck (the art test cuts at 0.4). As in the art test, `discard` drops shadows too, so every mesh needed an uncut shadow-only twin. [[Room visibility]] replaces this.
- Room areas were split so that walking between any two spaces crossed into a box of the other one. That's the same idea as "every walkable spot belongs to exactly one room volume".
- Tuned light values: fill `5F7E96`, deck fill `4E6A82`, fill energy 1.5 with attenuation 0.35, practicals 1.4, lantern fog energy 6.0, sconces 1.6 with range 3.0.
- Room boxes, lights and spawn points were hard-coded in Blender coordinates. The plan now is to put them in the Blender model as named empties (see [[TODO]], story 3). The old numbers are a starting point.

**Baked variant:** a saved snapshot of the generated lounge plus a `LightmapGI`.

- Saving generated nodes as a scene needs owners set on them, and wall metadata turned from node references into NodePaths.
- Only the sconces were fully baked. Fully baked lights don't scatter in volumetric fog, so the deck lanterns were realtime direct light plus baked bounce. The fills, the tube, the exit signs, the ember and the kiosk strip are animated or flicker, so they stayed realtime.
- Glass and the sea had to be left out of the bake so light passes through windows. Shadow-only twins and text were left out too.
- Fully baked lights skip `light()`, so the painterly test only banded the realtime lights.
- Lightmap texel size for primitive meshes was 0.05.
- Dimming fully baked lights doesn't work, so per-room dimming would need a material parameter instead.
