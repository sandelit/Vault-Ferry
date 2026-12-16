# Tech notes

Back to [[GDD]]. The decisions behind the engine, and why. How the code does it is in the READMEs in `ferry/`, starting at `ferry/README.md`.

## Loop architecture

- **Reset by reloading the scene.** Autoloads survive the reload, so the world resets for free while knowledge and flags carry over.
- **Facts and world flags are separate sets.** The Elder's reactions need to tell "the player knows X" apart from "the world changed X".
- **One death signal.** The sinking, the jump and the shooting all emit the same event, and the reset style (sinking or death freeze) comes from what caused it.
- **Everything aboard is a function of the loop second:** the souls, the ship's swell and list, the look. So every loop is identical, ×10 is safe, and jumping to a second only means setting the clock. A reaction has to be worked out from the second and the flags as well, or a jump can't place it.
- **End beats:** a death freezes everything, holds for a beat and cuts to black. The sinking is the final minute itself, so at T+400 there's only a short fade to sea. Either way the reset takes about 2–3 s, and ×10 drops back to normal speed for it.
- **Vignettes pause the clock** and return the player to the same second.
- **Loop length is one value.** 400 s now; it can grow.

## NPC schedules

- **One schedule system for every soul**, as data. Reactions sit on top and never edit a schedule; resolution swaps dialogue and the final-minute reaction.
- **The exact seconds live in the schedule resources.** The cast notes describe routines in words, so the two don't drift apart.
- **One-off events are acts** that start at a set second (the shooting is the Smoker's act turning to "shoot" at T+300). A jump past an event fires it on arrival, as it has already happened; the debug jump skips them, so you can look past them.
- **No physics walking.** ×10 can't make anyone overshoot, and souls don't push against the player or each other.
- **The toilet door's state follows who is inside,** so a schedule that puts the Businessman in the toilet is all it takes to occupy it.

## Interaction

- **One thing, one verb.** A click walks the player over and the thing acts on arrival, with no menu. The railing is the exception: lean or jump.
- **Hovering names the thing and lights it up,** and the cursor says what a click would do (walk, talk, take, work, look, the railing), so what's clickable is never a hunt and a click is never a surprise.
- **Every click is answered within a frame.** A walk puts a ring on the floor where it will end; a click the walk can't get to gets a cross at the cursor instead, and the player still goes as near as they can. A click on a thing flashes its highlight. The player turns to where they're going before they set off, and eases round to face what they act on.
- **The clock stops while you talk or look at a clue.** Everything aboard is a function of the second, so the souls and the ship wait: nothing can happen mid-conversation, and nothing is skipped. The screen doesn't freeze: the sea, the fog, the rain and the smoke carry on. A conversation started at T+299 ends, and the shot comes a second later. Reading speed is never a skill.
- **Reactions never edit a schedule, conversations included.** Talking can't hold a soul in place or make them late. "Keep them talking" is never a general solution; if a chain wants it, it's an authored reaction for that one case.
- **Talkable is a property of the schedule entry.** Sitting, pacing and smoking are talkable; walking somewhere with purpose, or acting (drawing the gun, bolting for the toilet), isn't. A soul that isn't talkable refuses on the spot, without the walk: "Not now." They don't stop what they're doing.
- **Hover shows it.** Over a soul who won't talk, the cursor is the greyed talk bubble. It's a quiet clue too: the Smoker turning busy around T+295 says something's coming.
- **Clues come up close,** in an inspect view you can turn over, when taken and when clicked in the inventory.
- **Taking is world state:** a reset or a jump brings the item back.
- **A thing that won't take an item refuses on the spot,** without the walk. The railing takes anything: overboard.

## Debug tools (build early)

- An overlay with the second, `loop_count` and the flags; a flag panel; ×10 (the same mechanism as the railing gaze); a test death; and a jump to any second.
- **The jump later ships as a player mechanic:** the watch in the [[Deckhand's panel]] rolls time back and forward. A jump is a reload with the clock set to the target, so permanent flags carry over and everything else starts fresh. It isn't a death, so `loop_count` stays and the player keeps their spot.
- **Two headless tests** check the [[GDD#Baseline timeline|baseline timeline]]: the empty loop, and each chain played with its inputs. Every new chain adds lines to both.

## Saving and the menus

- **The reset is the save point.** One save slot holds what survives a reset (the facts, the world flags and the counters, `loop_count` and `jumps_in_a_row`) and nothing from inside a loop, so loading always starts a fresh loop at T+0. It's written as they change, so there's no save button and quitting loses only the loop in progress, as a death would.
- **The save format** is versioned JSON in `user://save.json`: `{"version": 2, "loop_count": 3, "jumps_in_a_row": 0, "facts": [...], "world_flags": [...]}`, names as in [[Flags & Facts]]. A name no longer in the registry is dropped with a warning, so renaming a fact can't brick a save; a newer build's save is refused, and an older one is read with what it lacks at its default. Written beside itself and moved over, so a crash mid-write keeps the old one.
- **The main menu is over the ship**, at dawn with the clock held at T+0: no menu scene and no second load. New game over a save asks first, then starts the loop over, since the ship behind was built from the save's world flags.
- **The pause menu** is on Escape, once the inspect view or a conversation has had it. It stops the clock and the player.
- **Settings are kept apart from the save** (`user://settings.cfg`), so a new game keeps them: three volumes (master, music, effects, each a bus), the window, its size, vsync.
- **Tests and the look capture never touch the save** and skip the main menu. A release build has no debug keys.

## Content lives in scenes

Decided December 2026, to make the project something a person can find their way around and edit by hand; the move is on the [[TODO|board]].

- **Content is files you can open, not code that builds it.** Anything placed, looked at, tuned or clicked lives in a scene or a `.blend`. Code builds only what is dynamic (room visibility's fades, the cutaway, the loop). If code must build something visible, it is a `@tool` script, so the editor shows it.
- **The `.blend` is the master** of every model, edited by hand, and lives in `art/work/<Model>/`, as in The Moose. Godot never sees a `.blend`: the master's collection exporter writes the `.glb` beside it, and that `.glb` is copied into `ferry/` beside the scene that uses it. A model stays in `art/` until a scene uses it. The build scripts are kept in an archive and write only to `art/wip/`, never to a master. The cast is the exception for now: its bodies, rig and poses stay script-built.
- **One scene per room** at the ship's origin, beside the one shell model: its volume, lights, doorways, props, fixtures and interactables. Nothing sits under the model's own nodes, so a reimport can't strip it. The model is geometry and collision only. Every room has one, in `ferry/ship/<room>/` with a README; a thing on a room's boundary that must fade with the other room belongs to that room's scene.
- **The editor shows the game's look:** the surfaces are real materials, not treated on load.
- **Code is documented beside it:** a short README per folder, with the why; this vault keeps design and the engine decisions.

## Importing the ship

See also [[#Content lives in scenes]].

- **The model is a shell split per room,** so each room can hide or fade on its own. The lounge is the tricky one: its roof is also a walkable room.
- **The model is geometry and collision only.** Each room's node in it is paired by name with the room's scene; a node is a room's when a scene of that name has a volume, and the rest is the exterior. The only data the model carries are two custom properties: `collision` on the colliders and `wall` on the walls that can be cut.
- **The layout is nodes in Godot, not markers in Blender:** a room's volume, mode and hide list (a `Room`), its doorways (a `Doorway` each, outlined in the editor), the floor seen through a door (a `Spill`, built by a `@tool` script), its lights under their lamps, which things hang on which wall (a `WallMount` per wall, naming the wall), and the railings you can lean on. Spawn points and the souls' places are markers in the ship scene. Moving one means opening the scene, not re-exporting the model.
- **Collision is set up on import** (`ferry/ship/ferry_import.gd`): walk colliders on the solid and floor layers, so clicks land only on floors, block colliders on solid only, and a copy of the hull as a click occluder. Moving a wall in Blender never means editing Godot.
- **Simplified collision** for the decks, not the visual mesh. The navmesh is baked in the editor from it and saved with the ship; it's in the ship's own space, so paths don't move while it rocks.
- **Bolted-down models are placed in their room's scene,** and the shell keeps their collision. A file holding several models is placed one model at a time (a `ModelPart`). **Loose things are Godot scenes** (the chairs, the armchair), as they move or change; paths go round them, as each has a footprint the navmesh is baked round.
- **Railings are walls for navigation.** The stretches where you can lean or jump are `Railing` nodes in the outer deck's scene.
- **The lifeboat is its own model,** since it gets launched and comes back each loop.
- Check the [[Lounge roof]] sightline with the real camera before relying on the roof-figure idea.

## Art test findings

The lounge art test is deleted; `ferry/art_test/` is in `ferry/`'s history up to commit `8cc0a5c`. This is what it settled.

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

**Tuned values.** Where the test ended up.

- **Environment:** AgX, exposure 1.3. Ambient colour `161E22` at energy 3.0. SSAO radius 0.8, intensity 2.5. SSIL radius 3.0, intensity 0.8. Glow levels 2/3/4 at 0.4/1.0/0.6, intensity 0.8, bloom 0.02, soft light. Saturation 0.85, contrast 1.05. A cold directional key `8FA6BF` at 0.03 stops full black.
- **Lights:** fills 1.5 with range 12 and attenuation 0.35 (Godot's default attenuation of 1.0 is roughly inverse square, so 0.2–0.3 at that falloff didn't reach). Lounge fill `5F7E96`, deck fill `4E6A82`, the deck one low over the water. Sconces 1.6, range 3.0, attenuation 1.6. Lantern 1.6, range 4.5, attenuation 1.4. Tube 0.8, range 2.5. Exit signs 0.3, range 1.5. Ember 0.3, range 0.6.
- **Fog:** albedo `8C9EB3`, GI inject 0.2, detail spread 1.0. Deck fog: base density 0.3 times 0.4 → 1.2 over the loop, noise scale 0.07, drift (−0.7, 0, 0.05) m/s, 35% as dense at deck height as at the water.
- **Loop clock** (from → to over the 400 s): the fog density eases in, reaching only 12% of its rise by mid-loop. Glass emission 0.06 → 0 holds until late, with 90% of the drop done by three quarters. Fill energy ×1.0 → 0.55, fill colour `5F7E96` → `4A5F78`, exposure ×1.0 → 0.88, background `0B0F14` → `050607`, practicals ×1.0 → 0.95.
- **Grade:** saturation 0.80 → 0.62 and vignette 0.55 → 0.8 over the loop, shadow tint `CCF7FF` → `B8E0FF`, highlight tint `FFEDD4`, black lift 0.025, grain 0.05, aberration 0.0015.
- **Cutaway and rooms:** camera-facing walls cut to 0.4 m over 0.25 s (facing threshold 0.3). Rooms the player isn't in dim to 15% over 0.6 s.
- **Grunge:** the texture and a master strength are global shader uniforms (`grunge_tex`, `grunge_master`), not a texture on every material. Noise frequency 0.008 with 6 octaves; per material, strength and scale 0.35.
- **Rendering:** TAA plus 2× MSAA, soft shadow quality High.

## The look on the ship

The ship's look is one preset, Faraway, in `ferry/look/` (engine detail in its README); the switchable test with the other candidates is on the `look-test` branch. See [[Art & Audio#Open]].

- **A preset is a resource**, its start values and its `late` values (T+400), blended along one curve by the loop second. The look is the clock without a separate clock script.
- **Room visibility stays the only writer** of the material copies, the light energy and the background colour. The look hands it the background colour to darken.
- **Surfaces are shared materials,** one file per palette material, which the ship's models use through their import settings, so the editor shows what the game does. The cast keeps its own. (The test branch still treats them on load, with a flat and a grunge-only switch.)
- **Textures in object space:** world-space triplanar slides over the ship as it rocks.
- **Grey detail under the palette:** greyscale photo textures with a fixed mean, and the palette colour divided by that mean, keep each material's flat colour as its colour.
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
- Room boxes, lights and spawn points were hard-coded in Blender coordinates. They're nodes in the room scenes and the ship scene now.

**Baked variant:** a saved snapshot of the generated lounge plus a `LightmapGI`.

- Saving generated nodes as a scene needs owners set on them, and wall metadata turned from node references into NodePaths.
- Only the sconces were fully baked. Fully baked lights don't scatter in volumetric fog, so the deck lanterns were realtime direct light plus baked bounce. The fills, the tube, the exit signs, the ember and the kiosk strip are animated or flicker, so they stayed realtime.
- Glass and the sea had to be left out of the bake so light passes through windows. Shadow-only twins and text were left out too.
- Fully baked lights skip `light()`, so the painterly test only banded the realtime lights.
- Lightmap texel size for primitive meshes was 0.05.
- Dimming fully baked lights doesn't work, so per-room dimming would need a material parameter instead.
