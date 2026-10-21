# TODO: vertical slice

The road to the [[GDD#Vertical slice|vertical slice]]: one full loop on the real ship, with the Groomsman and Smoker chains playable. Architecture is in [[Tech notes]]. Work top to bottom; each story ends with something you can play. Stories and tasks are ordered by priority and effort: cheap, high-value work comes first, as far as dependencies allow.

## Done

**1. One game, not two test beds.** The greybox ship (`ship/ship.tscn`) is the main scene. The look-dev art test is parked in `art_test/`, and its findings are in [[Tech notes]].

**2. The loop.** `GameState` keeps facts, world flags and `loop_count` across resets; `LoopManager` owns the 400 s clock and the one death signal, plays the end beat (a freeze for a death, a fade to sea at T+400) and reloads the ship. Debug overlay, ×10 and a flag panel. The ship rocks on the swell all loop and lists, settles and goes over in the final minute.

**3. Walk the real ship.** Rooms, lights, doorways and railings come from Blender markers, built on import, with per-room collision and a baked navmesh. Click anywhere to walk, with the awkward cases handled (walls, the void, the hull, doorways). [[Room visibility]] fades rooms, their lights and the cast to black, doors leak a bit of the next room, and the current room opens. Lean on or jump over the railing; the lifeboat hangs off the crew block walkway.

**4. Souls on a schedule.** Stand-ins for the slice cast, all driven by one Soul script and a schedule resource, so where everyone is is a function of the loop second. The toilet door is free, occupied or locked. The baseline plays out: the Businessman paces, takes his toilet break at T+240–280, and the Smoker shoots him at T+300. The empty-loop test (`ferry/tests/empty_loop.gd`) checks all of it.

**5. Jump to any second** Done.

## 6. The two slice chains


**[[Smoker - the gun]]**

- [x] Done

**[[Groomsman - the toilet]]**

- [x] Hand the Businessman a coffee (the kiosk's cup) and about 10 s later he goes to the toilet, stays about a minute, then goes back to pacing. Given after T+230, it keeps him in there over the shot.
- [x] Woken with the toilet free: he bolts in and locks it, dropping the sobriety chip (`sobriety_chip_seen`). Any blast of the horn wakes him, the final minute's alarm too.
- [x] Woken with the toilet occupied: he goes to the railing to throw up. He bangs on the door first, whoever is inside.
- [x] The Businessman finds the toilet taken or locked at his break and goes back to pacing.
- [x] The Smoker can't reach the Businessman while he's in the toilet: at T+300 she gives up and goes back to the railing.
- [x] The Smoker drapes her jacket over the Groomsman when he comes to the railing, and comes back to him for the gun in its pocket when her aim is due.

**Done when** a new player can solve both chains across a few loops, and the empty-loop test still passes.



## Unspecified
- [ ] Spike: one rigged base NPC, walking in Godot. Not needed for the slice (the chains play with capsules), but it decides how the whole cast gets made. The base is built: `art/tools/npc_base.py`, on MPFB, with body parameters, the `game_engine` rig and its weights, clothes grown from the skin, hair, and poses baked as one-frame animations. The Groomsman is on it in the game (about 22k triangles dressed), posed per act. The shared Walk, Run and Idle are baked into every soul's GLB, solved to the feet and seeked by the distance walked, and he runs for the toilet on his own DashRun. His eyes shut while he sleeps (a shape key every soul gets, half-shut while he's groggy or sick), and he sits up on the bench's edge as he wakes, then runs from there. **Done when** a soul walks and stands on the base model with no foot sliding, and a jump mid-walk looks right. Where a soul is and what it's doing stay worked out from the loop second and the flags, but the body's animation doesn't have to be: blending, looking at the player and reacting can run live, and after a jump the clip just starts in the right act. If the spike holds, the cast in [[Model list]] are built on it.
- [ ] Put the ship's dressing in the scene, not at runtime. The models are Blender GLBs, but `ship/dressing.gd` places them on `_ready()`, so the editor shows a bare ship. Do the placement at import (in `ferry_import.gd`, or a tool that writes them into `ship.tscn`) so the editor shows what the game shows.
## Parked

Not needed for the slice:

- The [[Deckhand's panel]] chain, the [[Bleeding Heart]] chain, the ending.
- The art test's look, shelved in `art_test/`: the shaders and grunge, the palette materials, the fog, the grade and the look driven by the loop clock. Bring it to the ship once the rooms stop moving. That includes the window glass glowing with the clock's fog colour, so isolated rooms' windows don't read as flat black.
- The painterly shading test and baked lighting: revisit once the rooms stop moving. The baked variant is removed; its findings are in [[Tech notes#Removed test beds]].
- The toilet's own camera.
