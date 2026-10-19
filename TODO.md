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
- [ ] A minimal dialogue system: lines, choices, options unlocked by facts, and setting facts. Placeholder text is fine.
- [ ] Inspect, Resident Evil style: examining a clue item (an inventory item, or one picked up from the world) brings its model up in the middle of the screen to turn over by dragging, both faces and the edge, with its line under it. The sobriety chip first.

**[[Smoker - the gun]]**

- [ ] Take the gun from the jacket. No gun means no shooting this loop.
- [ ] Prevent the shooting and the loop runs on to the final minute and the sinking at T+400.
- [ ] Throw it overboard: `gun_overboard`, and her schedule loses the shooting for good.
- [ ] Talks that set `smoker_opened_up`, `businessman_name` and `smoker_partner_company`.
- [ ] Without the gun, she talks about the night her partner died.

**[[Groomsman - the toilet]]**

- [ ] Settle the open design first: how he's woken (one [[Noise]] route is enough for the slice: the horn on the bridge?), how the player sends the Businessman to the toilet, and the T+280/T+300 timing.
- [ ] Woken with the toilet free: he bolts in and locks it, dropping the sobriety chip (`sobriety_chip_seen`).
- [ ] Woken with the toilet occupied: he goes to the railing to throw up.
- [ ] Route A: the Businessman is in the toilet at T+300, so the Smoker can't reach him.
- [ ] Route B: the player hides in the toilet; the Groomsman bangs on the door and gives up; at the railing the Smoker drapes her jacket over him.

**Done when** a new player can solve both chains across a few loops, and the empty-loop test still passes.



## Unspecified
- [ ] Hook up the toilet's fittings (`art/ToiletFittings.glb`: in the ship's axes, under the toilet at identity; the bowl replaces the shell's `Toilet_Fixtures`, so that moves to `DRESSING`; the bowl, rail and dispenser are on the cut-away left wall) and the doors (`art/ShipDoors.glb`: `LoungeDoor` on the lounge's doorway marker at identity, `BridgeDoor` in the wheelhouse's aft wall; both swing into their room on `<Door>_Leaf`, and the lounge door's leak spill can go once it's shut).
## Parked

Not needed for the slice:

- The [[Deckhand's panel]] chain, the [[Bleeding Heart]] chain, the ending.
- The art test's look, shelved in `art_test/`: the shaders and grunge, the palette materials, the fog, the grade and the look driven by the loop clock. Bring it to the ship once the rooms stop moving. That includes the window glass glowing with the clock's fog colour, so isolated rooms' windows don't read as flat black.
- The painterly shading test and baked lighting: revisit once the rooms stop moving. The baked variant is removed; its findings are in [[Tech notes#Removed test beds]].
- The toilet's own camera.
