# Tech notes

Back to [[GDD]].

## Loop architecture

- **Two autoloads: `GameState` and `LoopManager`.**
  - `GameState` holds facts, world flags and `loop_count`. Keep facts and world flags as separate sets: the Elder's reactions need to tell "the player knows X" apart from "the world changed X".
  - `LoopManager` runs the clock, listens for the death event, plays the end-of-loop beat, increments `loop_count` and reloads the ship scene.
- **Reset by reloading the scene.** Autoloads survive `reload_current_scene()`, so the world resets for free while knowledge and flags carry over.
- **One death signal.** The sinking, the jump and the shooting all emit the same event. `LoopManager` picks the reset style (sinking or death freeze) from what caused it.
- **Loop length is a single exported value.** 400 s now; can grow.
- **The ship scene starts the clock** (`LoopManager.start()` in its `_ready()`), so other scenes never reset.
- **End beats:** a death freezes everything, holds for a beat and cuts to black. The sinking is the final minute itself, so at T+400 there's only a short fade to sea. Either way the reset takes about 2–3 s, and ×10 drops back to normal speed for it.
- **The ship afloat.** Ferry, the spawns and the player sit under one root, `Afloat` (`ship/afloat.gd`), which is the only thing that moves it: a gentle swell all loop, and over the final minute the list, the settling and a rougher swell. Its motion is a function of the loop time, so it's the same every loop. The camera and the sun stay outside, level.
- **Vignettes pause the clock** and return the player to the same second.

## NPC schedules

- A schedule is a `Resource`: a list of entries like "at T+240, go to the toilet, do X".
- Every soul uses the same system. Reactions to flags and events are layered on top.
- Resolution swaps dialogue and the final-minute reaction. It never edits the schedule.
- The exact seconds live here in Godot. The cast notes describe routines in words only, so the two don't drift apart.
- An entry names one place (walk there and stay) or several (a round, walked again and again with a pause at each: pacing). Places are markers in the ship scene, placed in Godot like the spawns.
- **One-off events are acts.** The shooting is the Smoker's act turning to "shoot" at T+300. A jump past an event's second fires it on arrival, as the event has already happened; the debug jump skips them instead (`LoopManager.skips()`), so you can look past them.
- **The toilet door's state follows who is inside**: free, occupied, or locked once someone bolts it. A schedule that puts the Businessman in the toilet is all it takes to occupy it. Until there are door meshes, a lamp beside the door shows it and an invisible blocker keeps the player out while it's taken.
- **Where a soul is, is a function of the loop second.** Each frame it works out which entry applies, where that entry started and how far along its path it is. No physics walking, so ×10 can't make anyone overshoot, and every loop is identical. Souls don't push against the player or each other.

## Interaction

- **One thing, one verb.** Every clickable thing is an `Interactable` area with a single verb (talk, take, use, remark), so a click walks the player over and it acts on arrival, with no menu. The railing is the exception: lean or jump, from a small menu.
- **Hovering names the thing** by the cursor and lights it up: a faint glow and a thin outline, pale on hover, orange once clicked (flashing as it's clicked, held while the player walks over). The cursor turns to a pointing hand. The railing lights a bar along its handrail.
- **Lines float over the speaker's head**, the player's remarks, a soul's one line and dialogue alike, and fade with the speaker's room.
- **Dialogue is a text file per soul**, nodes of lines, choices, facts to set and jumps, any of them behind conditions (facts, world flags, or the soul's own state this loop, like the Smoker's missing gun). The loop clock stands still while you talk: everything aboard is a function of it, so the ship waits, and a conversation can't make you miss a beat.
- **Clues come up close.** A clue item (one with a model, the sobriety chip first) opens in an inspect view when it's taken and when it's clicked in the inventory: its model in the middle of the screen, turned over by dragging, its line under it. The clock stands still there too.
- **Walls don't block clicks on things.** The camera-facing walls are cut down but their collision isn't, so the click ray for things tests floors and the hull only. The railing stands in front of whoever is at it, so it gives way to a thing just behind it.
- **A walking soul is followed** if it has moved off by the time the player gets there.
- **Taking is world state.** A taken item hides and goes into the player's `held` list, and a reset (or a jump) brings it back.
- **The inventory is a strip** along the bottom of the screen, shown while the player holds anything. Click an item and the player says what it is; drag it onto a thing to use it there. A thing that doesn't take it gets a refusal on the spot, without the walk. The railing takes anything: overboard.

## Debug tools (build early)

- Overlay showing the current second, `loop_count` and the set flags (F1 hides it).
- Toggle any flag or fact by hand (F2 opens a checkbox panel).
- F sets `Engine.time_scale` to 10 (`LoopManager.fast`). Same mechanism as the railing gaze.
- K emits a test death.
- **Jump to any second** (`LoopManager.jump_to()`; F4 for a slider and a box, `[` `]` for ±10 s). This later ships as a player mechanic (the clock in the [[Deckhand's panel]] rolls time back and forward). A jump is a reload with the clock set to the target, so permanent flags carry over and everything else starts fresh; it isn't a death, so `loop_count` stays, and the player keeps their spot on the ship. Nothing is simulated: everything aboard is a function of the loop second, so **a reaction must be too** (worked out from the second and the flags), or a jump can't place it. The debug jump skips events already due; the game's plays them.
- **Empty-loop test** (`ferry/tests/empty_loop.gd`, headless): jumps through a loop with no input and checks the [[GDD#Baseline timeline|baseline timeline]]. Add a line for every new chain.

## Importing the ship

- **The model is a shell split per room.** `ship/Ferry.glb` holds only what's bolted down, grouped under one node per room (car deck, outer deck, lounge, toilet, lounge roof, bridge), so each room can hide or fade on its own. The lounge is the tricky one: its roof is also a walkable room. Loose things are Godot scenes placed in their room.
- **Rooms and lights come from markers in Blender.** The import script (`ship/ferry_import.gd`) turns them into room areas and lights, so moving a room in Blender never means editing Godot. Spawn points are placed in Godot. Details are in `../CLAUDE.md`.
- **Simplified collision** for the decks, not the visual mesh. Navigation is baked from it on import, in the ship's own space, so paths don't move while the ship rocks.
- **Fixed models go on markers.** The ship's bolted-down models (the lounge's furniture and clutter, the decks' gear and fittings, the vehicles, the safety kit) are their own models, placed at load on `prop` markers from the Blender script, which keeps their collision in the shell. Each light marker names its lamp, which goes on it at load, the light moving into it. Wall-mounted ones hide with their wall while it's cut down, and the doors hide while their wall is cut at all. A model built where it goes on the ship, like the horn, the bridge's and the toilet's fittings, needs no marker.
- **Loose props are baked in at load.** The chairs and the armchair are Godot scenes, not part of the model, so the navmesh is baked again on the first load with their footprints added, and paths go round them. The result is kept for the rest of the session.
- **Railings are walls for navigation.** Mark the spots where jumping is allowed separately.
- The lifeboat is its own model (`ship/lifeboat/Lifeboat.glb`), placed in the lounge roof room, since it gets launched and comes back each loop. It's an enclosed lifeboat under a davit gantry. Its moving parts (the boat, the falls, the winch drum, the release lever) are separate nodes with their pivots in place.
- Check the [[Lounge roof]] sightline with the real camera before relying on the roof-figure idea.

## Art test findings

The lounge art test is parked in `ferry/art_test/` (plan: `ART_TEST_PLAN.md`). This is what it settled, so the values survive if it is ever deleted.

**Volumetric fog works in ortho.**

- The lantern carves a warm halo and the water gets a cold haze. It looks the same as in the FOV 12° perspective mode, so the ortho camera stays.
- Keep the global `volumetric_fog_density` at 0. With the camera 40 m back, global fog fills that whole 40 m and greys the frame. The ship-wide fog is a box `FogVolume` around the ship instead (`AmbientFog`, density 0.010 → 0.055 over the loop), plus the deck `FogVolume` with its noise shader.
- `volumetric_fog_length` is 80, so the fog reaches past the ship from 40 m back.
- Thin fog barely shows light, so lights that should glow in it get a high `light_volumetric_fog_energy` (the lantern has 6.0 at a light energy of 1.6).
- Cost: about 0.1 ms GPU and 0.2 ms CPU.

**Prop cost.** Measured at 1920×1080 on an RX 6900 XT with everything on, from the default camera:

| | Art test (lounge, toilet, deck strip) | Greybox ship (all of it) |
|---|---|---|
| Mesh instances | 732: lounge 500, toilet 62, deck 109, 52 shadow proxies, the sea | 72 |
| Lights (with shadows) | 18 (10) | 41 (33) |
| Objects in frame | 2,313 | 174 |
| Draw calls | 2,005 | 77 |
| Primitives | 119k | 60k |
| Render time GPU / CPU | 2.1 / 1.7 ms | 1.1 / 0.1 ms |

- The cost of this style is draw calls, not triangles. Each prop is a stack of primitive meshes, so three small rooms cost 26 times the draw calls of the whole greybox ship. When the art comes to the ship, a prop should be one merged mesh (from Blender, or a `MultiMesh` for repeats), not one node per primitive.
- SSAO and SSIL cost nothing measurable. SDFGI adds 0.4 ms GPU on the art test and 1.1 ms on the ship. Perspective costs the same as ortho.

**Tuned values.** Where the test ended up. The plan has the starting values.

- **Environment:** AgX, exposure 1.3. Ambient colour `161E22` at energy 3.0 (the plan had 0.1). SSAO radius 0.8, intensity 2.5. SSIL radius 3.0, intensity 0.8. Glow levels 2/3/4 at 0.4/1.0/0.6, intensity 0.8, bloom 0.02, soft light. Saturation 0.85, contrast 1.05. A cold directional key `8FA6BF` at 0.03 stops full black.
- **Lights:** fills 1.5 with range 12 and attenuation 0.35 (Godot's default attenuation of 1.0 is roughly inverse square, so the plan's 0.2–0.3 at that falloff didn't reach). Lounge fill `5F7E96`, deck fill `4E6A82`, the deck one low over the water. Sconces 1.6, range 3.0, attenuation 1.6. Lantern 1.6, range 4.5, attenuation 1.4. Tube 0.8, range 2.5. Exit signs 0.3, range 1.5. Ember 0.3, range 0.6.
- **Fog:** albedo `8C9EB3`, GI inject 0.2, detail spread 1.0. Deck fog: base density 0.3 times 0.4 → 1.2 over the loop, noise scale 0.07, drift (−0.7, 0, 0.05) m/s, 35% as dense at deck height as at the water.
- **Loop clock** (from → to over the 400 s): the fog density eases in, reaching only 12% of its rise by mid-loop. Glass emission 0.06 → 0 holds until late, with 90% of the drop done by three quarters. Fill energy ×1.0 → 0.55, fill colour `5F7E96` → `4A5F78`, exposure ×1.0 → 0.88, background `0B0F14` → `050607`, practicals ×1.0 → 0.95.
- **Grade:** saturation 0.80 → 0.62 and vignette 0.55 → 0.8 over the loop, shadow tint `CCF7FF` → `B8E0FF`, highlight tint `FFEDD4`, black lift 0.025, grain 0.05, aberration 0.0015.
- **Cutaway and rooms:** camera-facing walls cut to 0.4 m over 0.25 s (facing threshold 0.3). Rooms the player isn't in dim to 15% over 0.6 s.
- **Grunge:** the texture and a master strength are global shader uniforms (`grunge_tex`, `grunge_master`), not a texture on every material. Noise frequency 0.008 with 6 octaves; per material, strength and scale 0.35.
- **Rendering:** TAA plus 2× MSAA, soft shadow quality High.

## The look on the ship

The ship's look is one preset, Faraway, in `ferry/look/` (engine detail in `../CLAUDE.md`); the switchable test with the other candidates is on the `look-test` branch. See [[Art & Audio#Open]].

- **A preset is a resource**, its start values and its `late` values (T+400), blended along one curve by the loop second. The look is the clock without a separate clock script.
- **Room visibility stays the only writer** of the material copies, the light energy and the background colour. The look treats the materials before room visibility copies them, and hands it the background colour to darken.
- **Surfaces are treated once per load**, before room visibility copies the materials. On the test branch, changing them reloads the ship at the same second.
- **Textures in object space:** world-space triplanar slides over the ship as it rocks.
- **Grey detail under the palette:** greyscale photo textures with a fixed mean, and the palette colour divided by that mean, keep the six colours as the colours.
- **The sea needs its ripples in its colour:** the orthographic camera sees one even reflection, so the normal map alone leaves it flat.
- **Fog boxes, not global fog**, as in the art test; densities above about 0.025 at the end of the loop wall the frame off.
- **Not ported yet:** the fill lights cooling and dimming with the clock (room visibility owns light energy), and the window glass glowing with the fog colour.
- The batch capture (`-- --look-capture`) saves the look at T+20, T+200 and T+370 from the lounge, the outer deck, the lounge roof and the car deck.

## Removed test beds

The ship test (`ferry_test.tscn`) and the baked lightmap variant (`main_baked.tscn`) were removed in commit `51cd2d1` in `ferry/`. Both can be brought back from the commit before it, `ae1c31e`. What they taught:

**Ship test** (`scripts/ferry_test.gd`, `shaders/ship_cutaway.gdshader`): `models/Ferry.glb` walked in the art test's look.

- Blender (x, y, z) becomes Godot (x, z, −y), so the front of the ship points −Z.
- Click-to-move worked on every deck once the GLB's `-col` bodies were put on the solid and floor layers. Stair steps had their collision removed; the `-colonly` ramps under them carried the player.
- Cutaway: meshes starting more than 2.3 m above the player's deck were hidden, and everything on the camera side of the player was cut 0.6 m above that deck (the art test cuts at 0.4). As in the art test, `discard` drops shadows too, so every mesh needed an uncut shadow-only twin. [[Room visibility]] replaces this.
- Room areas were split so that walking between any two spaces crossed into a box of the other one. That's the same idea as "every walkable spot belongs to exactly one room volume".
- Tuned light values: fill `5F7E96`, deck fill `4E6A82`, fill energy 1.5 with attenuation 0.35, practicals 1.4, lantern fog energy 6.0, sconces 1.6 with range 3.0.
- Room boxes, lights and spawn points were hard-coded in Blender coordinates. The plan now is to put them in the Blender model as named empties (see [[Walk the real ship]]). The old numbers are a starting point.

**Baked variant:** a saved snapshot of the generated lounge plus a `LightmapGI`.

- Saving generated nodes as a scene needs owners set on them, and wall metadata turned from node references into NodePaths.
- Only the sconces were fully baked. Fully baked lights don't scatter in volumetric fog, so the deck lanterns were realtime direct light plus baked bounce. The fills, the tube, the exit signs, the ember and the kiosk strip are animated or flicker, so they stayed realtime.
- Glass and the sea had to be left out of the bake so light passes through windows. Shadow-only twins and text were left out too.
- Fully baked lights skip `light()`, so the painterly test only banded the realtime lights.
- Lightmap texel size for primitive meshes was 0.05.
- Dimming fully baked lights doesn't work, so per-room dimming would need a material parameter instead.
