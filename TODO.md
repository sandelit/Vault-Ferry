# TODO: vertical slice

The road to the [[GDD#Vertical slice|vertical slice]]: one full loop on the real ship, with the Groomsman and Smoker chains playable. Architecture is in [[Tech notes]]. Work top to bottom; each story ends with something you can play. Stories and tasks are ordered by priority and effort: cheap, high-value work comes first, as far as dependencies allow.

## Done

**1. One game, not two test beds.** The greybox ship (`ship/ship.tscn`) is the main scene. The look-dev art test is parked in `art_test/`, and its findings are in [[Tech notes]].

**2. The loop.** `GameState` keeps facts, world flags and `loop_count` across resets; `LoopManager` owns the 400 s clock and the one death signal, plays the end beat (a freeze for a death, a fade to sea at T+400) and reloads the ship. Debug overlay, ×10 and a flag panel. The ship rocks on the swell all loop and lists, settles and goes over in the final minute.

**3. Walk the real ship.** Rooms, lights, doorways and railings come from Blender markers, built on import, with per-room collision and a baked navmesh. Click anywhere to walk, with the awkward cases handled (walls, the void, the hull, doorways). [[Room visibility]] fades rooms, their lights and the cast to black, doors leak a bit of the next room, and the current room opens. Lean on or jump over the railing; the lifeboat hangs off the crew block walkway.

**4. Souls on a schedule.** Stand-ins for the slice cast, all driven by one Soul script and a schedule resource, so where everyone is is a function of the loop second. The toilet door is free, occupied or locked. The baseline plays out: the Businessman paces, takes his toilet break at T+240–280, and the Smoker shoots him at T+300. The empty-loop test (`ferry/tests/empty_loop.gd`) checks all of it.

## 5. Jump to any second

_As the developer, I can get to any moment of any loop in seconds._

- [x] Jump to any second: a reload with the clock set to the target, with permanent flags applied; the player keeps their spot. Built to ship later as the panel clock. F4 for a slider and a box, `[` `]` for ±10 s; the debug jump skips events already due.

**Done when** "jump to T+290" works.

## 6. The two slice chains

_As the player, what I learned last loop lets me change this one._

**Verbs first**

- [x] Click an object or person to interact: examine, talk, pick up, use. One verb per thing, acted on arrival; hovering names it; lines over the speaker's head. Placeholder lines on the four souls, the chairs, the panel, the lifeboat and its lever, and a cup to take on the kiosk counter.
- [x] Inventory for stateful items (the gun). A strip along the bottom; click an item to hear what it is, drag it onto a thing to use it there; the railing throws anything overboard. The gun itself comes with its chain.
- [x] A minimal dialogue system: lines, choices, options unlocked by facts, and setting facts. Placeholder text is fine. The loop clock stands still while you talk.
- [x] Inspect, Resident Evil style: examining a clue item (an inventory item, or one picked up from the world) brings its model up in the middle of the screen to turn over by dragging, both faces and the edge, with its line under it. The sobriety chip first.

**[[Smoker - the gun]]**

- [x] Take the gun from the jacket. No gun means no shooting this loop: she comes for it, finds the pocket empty and goes back to the railing.
- [x] Prevent the shooting and the loop runs on to the final minute and the sinking at T+400.
- [x] Throw it overboard: `gun_overboard`, and her schedule loses the shooting for good.
- [x] Talks that set `smoker_opened_up`, `businessman_name` and `smoker_partner_company`. Placeholder text; the story's lines are still to write.
- [x] Without the gun, she talks about the night her partner died. Placeholder: the night and its date are still to write.

**[[Groomsman - the toilet]]**

- [ ] How the player sends the Businessman to the toilet. Not designed yet; once he's sent, he stays about a minute, then goes back to pacing.
- [x] Woken with the toilet free: he bolts in and locks it, dropping the sobriety chip (`sobriety_chip_seen`). Any blast of the horn wakes him, the final minute's alarm too.
- [x] Woken with the toilet occupied: he goes to the railing to throw up. He bangs on the door first, whoever is inside.
- [x] The Businessman finds the toilet taken or locked at his break and goes back to pacing.
- [x] The Smoker can't reach the Businessman while he's in the toilet: at T+300 she gives up and goes back to the railing.
- [x] The Smoker drapes her jacket over the Groomsman when he comes to the railing, and comes back to him for the gun in its pocket when her aim is due.

**Done when** a new player can solve both chains across a few loops, and the empty-loop test still passes.



## Unspecified
- [x] Hook up the models. In place, in the ship's axes: the toilet's fittings, the bridge's fittings, the lifejacket chest and the Deckhand's panel (`ship/car_deck/hidden_panel.tscn`, replacing `props/deckhand_panel.tscn`), their shell stand-ins in `DRESSING` with their collision kept. On prop markers: the deck gear and fittings, the safety kit, the lounge clutter, the logbook on the chart table, the vehicles, the hiding boxes, the car deck kit and services. A lamp on every light marker but the fills and the console glow. The doors swing open for anyone by the doorway and never block it, so the lounge door's leak spill stays. Where things stand is a first pass, all in the greybox's constants to move: the vehicles' lanes (`VEHICLES`), the hiding boxes (`HIDING_BOXES`, turned to the panel), the clutter (`LOUNGE_CLUTTER`), the safety kit; the outer deck's lockers moved aft of the railing spots (`LOCKER_Y`), its aft lanterns out past the liferafts, and the car deck's services kept against the casings, as anything further out hangs in the air with the main deck hidden. Not used yet: the lifejacket, the open logbook, the screwdriver, and the moving parts (car doors, lids, the clock's pendulum).
- [ ] Spike: one rigged base NPC, walking in Godot. Not needed for the slice (the chains play with capsules), but it decides how the whole cast gets made. A generated `art/tools/build_npc_base.py`: one base body in the cast's shared style (proportions, head, hands, about 10k triangles dressed), with body parameters (height, build, male or female base), a skeleton, weights done headless, and one shared walk clip and an idle, exported to GLB. In Godot it replaces one stand-in's capsule and walks its schedule. **Done when** a soul walks and stands on the base model with no foot sliding, and a jump mid-walk looks right. Where a soul is and what it's doing stay worked out from the loop second and the flags, but the body's animation doesn't have to be: blending, looking at the player and reacting can run live, and after a jump the clip just starts in the right act. If the spike holds, the cast in [[Model list]] are built on it.
- [ ] Put the ship's dressing in the scene, not at runtime. The models are Blender GLBs, but `ship/dressing.gd` places them on `_ready()`, so the editor shows a bare ship. Do the placement at import (in `ferry_import.gd`, or a tool that writes them into `ship.tscn`) so the editor shows what the game shows.
## Parked

Not needed for the slice:

- The [[Deckhand's panel]] chain, the [[Bleeding Heart]] chain, the ending.
- The art test's look, shelved in `art_test/`: the shaders and grunge, the palette materials, the fog, the grade and the look driven by the loop clock. Bring it to the ship once the rooms stop moving. That includes the window glass glowing with the clock's fog colour, so isolated rooms' windows don't read as flat black.
- The painterly shading test and baked lighting: revisit once the rooms stop moving. The baked variant is removed; its findings are in [[Tech notes#Removed test beds]].
- The toilet's own camera.
