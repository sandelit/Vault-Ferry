# Model list

Every model the notes call for, as a shopping list for Blender sessions. Back to [[Art & Audio]].

Built and in the game: the ship shell (`build_ferry_greybox.py`), [[The Elder]] (`build_elder.py`), the lifeboat (`build_lifeboat.py`), the toilet door (`build_toilet_door.py`), the gun (`build_gun.py`), the cigarette and lighter (`build_cigarette.py`), the lounge's props (section 4), the sobriety chip (`build_sobriety_chip.py`), the horn and its lever (`build_horn.py`), the toilet's fittings (`build_toilet_fittings.py`), the lounge and bridge doors (`build_ship_doors.py`), the outer deck's gear (`build_deck_gear.py`), the bridge's fittings (`build_bridge_fittings.py`), the lifejacket chest (`build_lifejacket_chest.py`), Henrik's logbook (`build_logbook.py`), the Deckhand's panel and its clock (`build_hidden_panel.py`), the hiding boxes (`build_hiding_boxes.py`), the Joyrider's car and the filler vehicles (`build_cars.py`), the motorhome (`build_motorhome.py`), the car deck's kit (`build_car_deck_kit.py`) and services (`build_car_deck_services.py`), the safety kit (`build_safety_kit.py`), the light fixtures (`build_light_fixtures.py`), the lounge clutter (`build_lounge_clutter.py`) and the deck fittings (`build_deck_fittings.py`). Built, in the game but not used yet: the lifejacket out of the chest, the open logbook and the Deckhand's screwdriver. Everything else is a primitive stand-in or missing.

## How each one gets made

The same recipe as the Elder and the lifeboat, so any item below can be handed to a session on its own:

- One generated builder per asset, `art/tools/build_<name>.py`, run headless with `--factory-startup`, writing `art/<Name>.blend` and `art/<Name>.glb`, with `-- --preview out.png` for a 2x2 sheet. Change it by editing the script.
- Ship things import `build_ferry_greybox.py` for its palette, helpers and bevels, as the lifeboat does. The cast take their colours from concept art, as the Elder does.
- Anything that moves is its own object with its pivot in place (a door on its hinge, a lever at its axle, a lid at its back edge), named `<Asset>_<Part>`.
- Copy the GLB next to the scene that uses it: `ferry/props/`, `ferry/cast/<soul>/`, `ferry/ship/<thing>/`.
- Reference images give the type and the layout, never the dimensions.
- Budgets: about 10k triangles for a person (the Elder is 9.9k), a few hundred to 2k for a prop. The camera is orthographic and fairly far out, so silhouette beats detail.

## 1. The slice

What [[The two slice chains]] needs. Do these first.

**[[Smoker - the gun]]**

- [x] **The gun.** An old small pistol, in her jacket pocket and in her hand at T+294. Replaces `Visual/Gun` on the stand-in; the muzzle flash needs an empty at the barrel's end.
- [ ] **The Smoker's jacket**, twice: worn, and draped over someone's shoulders at the railing (route B). The pocket is where the gun is taken from, so it wants a clear pocket shape.
- [x] **A cigarette and lighter**, for her lean at the railing; the lighter an old flip-top one. Tiny; the ember light already exists.

**[[Groomsman - the toilet]]**

- [x] **The sobriety chip.** Bronze, the game's own design, nothing of AA's: on the front Charon poling his boat across the water under a crescent moon, a lantern at the prow; a Greek key round both rims; on the back the count (6 months for now) and a blank engraving panel for a future clue; a reeded edge. Made for the turn-it-over inspect view.
- [x] **The toilet door**, on its hinge, with a lock and an engaged/vacant indicator (red/teal, the lamp's colours now). The doorway marker gives the size, 0.8 m wide. The door stays open-able by script, so the leaf is its own object.

**[[Noise]]**

- [x] **The horn control** on the bridge console: a pull lever or button, pivot at its axle.
- [x] **The horn itself**, on the mast or the bridge roof, for the final minute and route A.

**The cast stand-ins**, replacing the capsules. All rigged, built on one base NPC for a shared style (the [[Base NPC spike]] comes first): one shared walk and idle to start, each soul's own walk later (the Groomsman's hungover dash holding it in, the Businessman's stressed pacing, the Smoker's determined steps), and the player's the smoothest, as they're on screen all the time. Clothes are modelled on the body, except the Smoker's jacket, which comes off.

- [ ] **[[The Smoker]]**: standing, leaning on a rail, aiming.
- [ ] **[[The Businessman]]**: pacing, with his briefcase and phone. There's a `businessman.png` in `~/Pictures` to check.
- [x] **[[The Groomsman]]**: asleep on the lounge's right bench, then up and running. The first soul on the base NPC (`art/tools/build_groomsman.py`, on `npc_base.py`), in the game with a pose per act; his walk and run come with the base's walk cycle.
- [ ] **[[The Player]]**: also the figure on the roof, so the same model twice.

## 2. Doors

The shell has openings and no doors, and every one leaks a spill of floor for now ([[Room visibility]]). Each door: frame, leaf on its hinge pivot, handle, a window where it fits.

- [x] The lounge's door to the [[Outer deck]] (the shell has one, on the left).
- [x] The toilet door (above).
- [x] The door from the [[Lounge roof]] into the [[Bridge]].
- [x] A heavy steel door with dogs (lever clamps) for the stairs down to the [[Car deck]], if it gets one (`build_bulkhead_door.py`: built, not placed; the dogs turn one by one).

## 3. The rest of the cast

Not in the slice, but the notes place them.

- [ ] **[[Captain Henrik]]**, at the wheel; he also climbs into the lifeboat at T+380.
- [ ] **[[The Deckhand]]**, on patrol, with his screwdriver and gloves.
- [ ] **[[The Kiosk Worker]]**, behind the counter.
- [ ] **[[The Joyrider]]**, seated in his car (only the top half shows).
- [ ] **[[The Hiker]]**, with a backpack and a trail map. Unplaced, so last.
- The [[The Motorhome Couple|Motorhome Couple]] are never seen: no model.

## 4. Rooms, room by room

What's already in the shell is noted, so a session knows whether it's replacing a block or adding something new.

**[[Lounge]]** (the shell has the kiosk block, seating, tables, pillars; the chairs and armchair are primitive scenes in `ferry/props/`)

- [x] **The kiosk**, properly: counter, till, coffee machine, cups, a menu board, a display fridge. The cups need to be separate objects: they slide in the final minute.
- [x] **The bleeding heart plant** in its pot, on the counter. Drooping heart-shaped flowers on arching stems: the one organic hero prop. See [[Bleeding Heart]].
- [x] **A vending coffee machine** (pillar 1 names it).
- [x] **The lounge chair**, replacing `props/chair.tscn`: chrome frame, padded seat. Loose, so no collision in the GLB.
- [x] **The Elder's armchair**, replacing `props/elder_chair.tscn`, sized for `Elder.glb`.
- [x] **The scarf**, already enormous: a stripe per loop, so it's built from repeated stripe segments the game can add one at a time from `loop_count`, trailing from her needles onto the floor.
- [x] **Wall sconces**, the fixtures for the sconce lights the import places.
- [x] **Pedestal tables and booths**, if the shell's blocks don't hold up close.
- [x] **Potted plants** besides the bleeding heart, so it doesn't stand out as the only one.

**[[Toilet]]** (the shell has the fixtures)

- [x] Sink and mirror, paper dispenser, bin, hand dryer, a grab rail (and the bowl and cistern, replacing the shell's blocks). Small and cramped, a few hundred triangles each.

**[[Outer deck]]** (liferaft canisters and props are in the shell's dressing, not exported)

- [x] **The liferaft canisters** on their cradles, as a game model.
- [x] **A life ring** on a bracket
- [x] **Bollards and coiled rope** at the rear.

**[[Lounge roof]]** (benches and the lifejacket chest are in the shell)

- [x] **The lifejacket chest**, with a lid on its hinge.
- [x] **A lifejacket**, folded.

**[[Bridge]]** (the shell has the console and a radar on the roof)

- [x] **The wheel** (or the small helm a ferry this size has), the captain's chair, the chart table.
- [x] **Henrik's logbook**, open and closed.
- [x] **The horn control** (above).
- [x] **Instruments** for the console: radar screen, radio handset, throttles.

**[[Car deck]]** (the shell has markings, casings and the hidden panel block)

- [x] **The hiding boxes**: a stack of crates and cargo the player can stand behind, with a gap to watch through.
- [x] **The hidden wall panel**, replacing `props/deckhand_panel.tscn`: flush plate, its screws, the plate as its own object.
- [x] **The clock inside the panel**: no hands, marked in 400 ticks, wound by the Deckhand. Late game, but the strangest object on the ship. See [[Deckhand's panel]].
- [x] **The screwdriver.**
- [x] **The Joyrider's car**: a boxy old estate car, no brand. Doors as separate objects, headlights as emissive parts, a horn.
- [x] **The motorhome**: an old one, curtained windows, exhaust pipe for the idling engine.
- [x] **Filler vehicles**: two or three more cars and a van, so the deck reads as a car deck. Simple, reused, recoloured.
- [x] **Lashing chains and wheel chocks**, traffic cones.

## 5. If the idea lands

From [[Ideas]] and the notes' Ideas sections. Not decided: build these only for fun or for a pitch, and leave the design as it is.

- [x] The spinning top on a lounge table (`build_spinning_top.py`).
- [x] The Deckhand's booth (`build_deckhand_booth.py`: with his gloves on a hook and the tin of fares, `FareTin_Coin001`-`060`, one per loop like the scarf's stripes).
- [x] Gulls on the railing, perched and facing one way (`build_gull.py`: one gull, its head turning on its own pivot, so a rail of them can all look at the player).
- [x] Bridge binoculars and the PA microphone (`build_bridge_extras.py`).
- [ ] Empty lifeboats drifting in the fog (the lifeboat, dropped and swamped: a variant, not a new model).
- [x] The Elder's rowboat, for ending A, with oars on their pivots (`build_rowboat.py`: clinker-built, a lantern at the prow as on the chip).
- [x] A distant shore and harbour lights, as a silhouette strip (`build_shore.py`: the lights their own object, to bring up).

## 6. Ship dressing

What any ferry has on its walls, which no note asks for but every room needs to read as a ship.

- [x] **The safety kit** (`build_safety_kit.py`): a fire extinguisher in its bracket, a fire hose cabinet (its glass door opens), an evacuation plan, the muster station sign, a wall bin. All wall-mounted the same way, so each goes on a wall marker.
- [x] **Light fixtures** for the light markers that aren't sconces (`build_light_fixtures.py`): the deck lanterns on posts, a caged bulkhead lamp over the crew and wheelhouse doors, the car deck's fluorescent battens and stern floodlights, the lounge's pendants over the round tables, the toilet's ceiling light. Each sits on its marker at identity, its glow its own material.
- [x] **Lounge clutter** (`build_lounge_clutter.py`): a folded newspaper, a takeaway cup, a holdall, a furled umbrella, a paperback left face down. For the seats, tables and floor, so the lounge looks lived in.
- [x] **Car deck services** (`build_car_deck_services.py`): 4 m sections of pipe run, cable tray and drencher line to repeat along the ceiling, a wall vent fan (its blades turn) and the car deck's sign, NO SMOKING over PASSENGERS ARE NOT PERMITTED ON THE CAR DECK DURING THE CROSSING.
- [x] **Deck fittings** (`build_deck_fittings.py`): the slatted deck bench (for the lounge roof's benches and the crew's), the mushroom vents, a deck locker (its lid opens) and the landing's searchlight (its head turns and tilts), models for the shell's stand-in blocks.

## Open

- Do the lounge chairs and armchair stay loose scenes, or move into the shell once their collision is solved? See [[TODO]].
