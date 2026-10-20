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
- [ ] Hook up the toilet's fittings (`art/ToiletFittings.glb`: in the ship's axes, under the toilet at identity; the bowl replaces the shell's `Toilet_Fixtures`, so that moves to `DRESSING`; the bowl, rail and dispenser are on the cut-away left wall) and the doors (`art/ShipDoors.glb`: `LoungeDoor` on the lounge's doorway marker at identity, `BridgeDoor` in the wheelhouse's aft wall; both swing into their room on `<Door>_Leaf`, and the lounge door's leak spill can go once it's shut), the outer deck's gear (`art/DeckGear.glb`: `Liferaft`, `LifeRing`, `Bollard`, `RopeCoil`, each a root at the origin, so they want `prop` markers; the liferafts go where the shell's `OuterDeck_Liferafts` and the landing's canisters stand, the life ring on a railing, the bollards where `Mooring`'s posts are) and the bridge's fittings (`art/BridgeFittings.glb`: in the ship's axes, under the bridge at identity like the horn; they replace the shell's `Bridge_Console`, which moves to `DRESSING`, its collision staying) and the lifejacket chest (`art/LifejacketChest.glb`: `LifejacketChest` in the ship's axes, under the lounge roof at identity, replacing the shell's `LoungeRoof_LifejacketChest`; its lid opens on `LifejacketChest_Lid`; `Lifejacket` is one jacket at the origin, to take) and Henrik's logbook (`art/Logbook.glb`: `Logbook` closed and `Logbook_Open`, each at the origin; on the chart table) and the Deckhand's panel (`art/HiddenPanel.glb`: `HiddenPanel` in the ship's axes, under the car deck at identity, replacing `props/deckhand_panel.tscn` and the shell's `CarDeck_HiddenPanel`; the plate and its six screws come off, the clock behind, its dial and pendulum their own objects; `Screwdriver` at the origin, for the Deckhand to carry) and the hiding boxes (`art/HidingBoxes.glb`: `HidingBoxes` at the origin, its -Y side to the panel, a slit at eye height at x = 0 for whoever hides on its +Y side; it needs a solid footprint, as the chairs have) and the vehicles (`art/Cars.glb`: `EstateCar`, the Joyrider's, with doors that open, see-through glass and an interior for him to sit in, and the fillers `Hatchback`, `Saloon`, `Van`, each at the origin facing forward, `<Name>_Paint` to recolour; each wants a solid box on the car deck) and the motorhome (`art/Motorhome.glb`: `Motorhome` at the origin facing forward, every curtain drawn; `Motorhome_Door` opens, `Motorhome_Window` is the left side's big window for the condensation idea, `Motorhome_Exhaust` an empty for the idling fumes) and the car deck kit (`art/CarDeckKit.glb`: `DeckSocket`, `LashingChain` from a socket up to a vehicle's lashing eye, `ChainHeap`, `WheelChock`, `TrafficCone`, each at the origin) and the safety kit (`art/SafetyKit.glb`: each fitting at the origin on its wall's face, facing out; wants wall markers in the lounge, on the outer deck and the car deck) and the light fixtures (`art/LightFixtures.glb`: one per light marker, as the sconces get theirs: `DeckLantern` on the lanterns, `BulkheadLamp`, `TubeLight`, `Pendant`, `CeilingLight` and `Floodlight` on the practicals by where they are; the light moves to `<Name>_Light`) and the lounge clutter (`art/LoungeClutter.glb`: each at the origin, to scatter on the lounge's seats and tables) and the car deck services (`art/CarDeckServices.glb`: `PipeRun`, `CableTray`, `DrencherLine` as 4 m sections from the ceiling, `VentFan` and `DeckSign` on the walls) and the deck fittings (`art/DeckFittings.glb`: `DeckBench`, `MushroomVent`, `DeckLocker`, `Searchlight`, each at the origin, on prop markers where the shell's `LoungeRoof_Benches`, `OuterDeck_Props` and `Bridge_LandingProps` blocks stand, those blocks moving to `DRESSING` with their collision kept).
- [ ] Spike: one rigged base NPC, walking in Godot. Not needed for the slice (the chains play with capsules), but it decides how the whole cast gets made. A generated `art/tools/build_npc_base.py`: one base body in the cast's shared style (proportions, head, hands, about 10k triangles dressed), with body parameters (height, build, male or female base), a skeleton, weights done headless, and one shared walk clip and an idle, exported to GLB. In Godot it replaces one stand-in's capsule and walks its schedule. **Done when** a soul walks and stands on the base model with no foot sliding, and a jump mid-walk looks right. Where a soul is and what it's doing stay worked out from the loop second and the flags, but the body's animation doesn't have to be: blending, looking at the player and reacting can run live, and after a jump the clip just starts in the right act. If the spike holds, the cast in [[Model list]] are built on it.
- [ ] Put the lounge's dressing in the scene, not at runtime. The models are Blender GLBs, but `ship/dressing.gd` places them on `_ready()`, so the editor shows a bare lounge. Do the placement at import (in `ferry_import.gd`, or a tool that writes them into `ship.tscn`) so the editor shows what the game shows.
## Parked

Not needed for the slice:

- The [[Deckhand's panel]] chain, the [[Bleeding Heart]] chain, the ending.
- The art test's look, shelved in `art_test/`: the shaders and grunge, the palette materials, the fog, the grade and the look driven by the loop clock. Bring it to the ship once the rooms stop moving. That includes the window glass glowing with the clock's fog colour, so isolated rooms' windows don't read as flat black.
- The painterly shading test and baked lighting: revisit once the rooms stop moving. The baked variant is removed; its findings are in [[Tech notes#Removed test beds]].
- The toilet's own camera.
