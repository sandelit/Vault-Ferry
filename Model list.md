# Model list

Every model the notes call for, as a shopping list for Blender sessions. Back to [[Art & Audio]].

Built and in the game: the ship shell, [[The Elder]], the lifeboat, the toilet door, the gun, the cigarette and lighter, the lounge's props (section 4), the sobriety chip, the horn and its lever, the toilet's fittings, the lounge and bridge doors, the outer deck's gear, the bridge's fittings, the lifejacket chest, Henrik's logbook, the Deckhand's panel and its clock, the hiding boxes, the Joyrider's car and the filler vehicles, the motorhome, the car deck's kit and services, the safety kit, the light fixtures, the lounge clutter and the deck fittings, each with its master in `art/work/` (`art/CLAUDE.md` lists them). Built, in the game but not used yet: the lifejacket out of the chest, the open logbook and the Deckhand's screwdriver. Everything else is a primitive stand-in or missing.

## How each one gets made

Any item below can be handed to a session on its own. The pipeline is in `art/CLAUDE.md`:

- Each model's master is a `.blend` edited by hand, `art/work/<Name>/<Name>.blend`, whose collection exporter writes `<Name>.glb` beside it. A first version can be blocked out from code with `art/tools/prop_kit.py`, which writes to `art/wip/`, and then finished by hand. The models built so far were first made by scripts, now retired to `art/tools/archive/`; they're the examples.
- Ship things use the ship's palette, helpers and bevels (through `prop_kit.py`). The cast take their colours from concept art, as the Elder does, and are still built by their scripts.
- Anything that moves is its own object with its pivot in place (a door on its hinge, a lever at its axle, a lid at its back edge), named `<Asset>_<Part>`.
- A model stays in `art/` until a scene uses it; then copy the GLB next to that scene: `ferry/props/`, `ferry/cast/<soul>/`, `ferry/ship/<thing>/`.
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
- [x] **The toilet door**, on its hinge, with a lock and an engaged/vacant indicator (red/teal, the lamp's colours now). The toilet's doorway gives the size, 0.8 m wide. The door stays open-able by script, so the leaf is its own object.

**[[Noise]]**

- [x] **The horn control** on the bridge console: a pull lever or button, pivot at its axle.
- [x] **The horn itself**, on the mast or the bridge roof, for the final minute and route A.

**The cast stand-ins**, replacing the capsules. All rigged, built on one base NPC for a shared style (the [[Base NPC spike]] comes first): one shared walk and idle to start, each soul's own walk later (the Groomsman's hungover dash holding it in, the Businessman's stressed pacing, the Smoker's determined steps), and the player's the smoothest, as they're on screen all the time. Clothes are modelled on the body, except the Smoker's jacket, which comes off.

- [ ] **[[The Smoker]]**: standing, leaning on a rail, aiming.
- [ ] **[[The Businessman]]**: pacing, with his briefcase and phone. There's a `businessman.png` in `~/Pictures` to check.
- [x] **[[The Groomsman]]**: asleep on the lounge's right bench, then up and running. The first soul on the base NPC (`art/tools/build_groomsman.py`, on `npc_base.py`), in the game with a pose per act; his walk and run come with the base's walk cycle.
- [ ] **[[The Player]]**: also the figure on the roof, so the same model twice.

## 2. Doors

Each door: frame, leaf on its hinge pivot, handle, a window where it fits. A door out of an isolated room still leaks a spill of floor ([[Room visibility]]).

- [x] The lounge's door to the [[Outer deck]] (the shell has one, on the left).
- [x] The toilet door (above).
- [x] The door from the [[Lounge roof]] into the [[Bridge]].
- [x] A heavy steel door with dogs (lever clamps) for the stairs down to the [[Car deck]], if it gets one (`art/wip/BulkheadDoor.blend`: built, not placed; the dogs turn one by one).

## 3. The rest of the cast

Not in the slice, but the notes place them.

- [ ] **[[Captain Henrik]]**, at the wheel; he also climbs into the lifeboat at T+380.
- [ ] **[[The Deckhand]]**, on patrol, with his screwdriver and gloves.
- [ ] **[[The Kiosk Worker]]**, behind the counter.
- [x] **[[The Joyrider]]**, seated in his car (only the top half shows).
- [ ] **[[The Hiker]]**, sitting on the lounge roof with a backpack, a map and one glove. In the game seated, with his backpack and a mug; no map or single glove yet.
- The [[The Motorhome Couple|Motorhome Couple]] are never seen: no model.

## 4. Rooms, room by room

All built. Each is placed in its room's scene (`ferry/ship/<room>/`, whose README lists what's there); the shell keeps the bolted-down ones' collision.

**[[Lounge]]**

- [x] **The kiosk**, properly: counter, till, coffee machine, cups, a menu board, a display fridge. The cups need to be separate objects: they slide in the final minute.
- [x] **The bleeding heart plant** in its pot, on the counter. Drooping heart-shaped flowers on arching stems: the one organic hero prop. See [[Bleeding Heart]].
- [x] **A vending machine** (pillar 1 names it): cold drinks, cans behind glass, a coin slot and a drop tray (`art/work/VendingMachine/`). The can that drops and the tray's flap are their own parts, for [[A tinkerable ship]]. The coffee machine it replaced is `art/wip/VendingMachineCoffee.blend`.
- [x] **The lounge chair** (`props/chair.tscn`): chrome frame, padded seat. Loose, so no collision in the GLB.
- [x] **The Elder's armchair** (`props/elder_chair.tscn`), sized for `Elder.glb`.
- [x] **The scarf**, already enormous: a stripe per loop, so it's built from repeated stripe segments the game can add one at a time from `loop_count`, trailing from her needles onto the floor.
- [x] **Wall sconces**, the fixtures for the lounge's sconce lights.
- [x] **Pedestal tables and booths**, if the shell's blocks don't hold up close.
- [x] **Potted plants** besides the bleeding heart, so it doesn't stand out as the only one.
- [x] **A light switch** (`art/work/LightSwitch/`): a steel box with a toggle on its own pivot, one in the lounge and one in the toilet ([[A tinkerable ship]]).
- [x] **The kiosk radio**, a portable transistor radio on the counter (`art/work/Radio/`), for [[A tinkerable ship]].
- [x] **Coin binoculars** on the outer deck's left railing (`art/work/Binoculars/`), for [[A tinkerable ship]].

**[[Toilet]]**

- [x] Sink and mirror, paper dispenser, bin, hand dryer, a grab rail (and the bowl and cistern, replacing the shell's blocks). Small and cramped, a few hundred triangles each. For the flush: the lid up, the water and the flush button their own objects.

**[[Outer deck]]**

- [x] **The liferaft canisters** on their cradles, as a game model.
- [x] **A life ring** on a bracket
- [x] **Bollards and coiled rope** at the rear.

**[[Lounge roof]]**

- [x] **The lifejacket chest**, with a lid on its hinge.
- [x] **A lifejacket**, folded.

**[[Bridge]]**

- [x] **The wheel** (or the small helm a ferry this size has), the captain's chair, the chart table.
- [x] **Henrik's logbook**, open and closed.
- [x] **The horn control** (above).
- [x] **Instruments** for the console: radar screen, radio handset, throttles.
- [x] **Windscreen wipers** on the front panes (`art/work/BridgeWipers/`, one wiper placed four times; [[The ship moves]]).

**[[Car deck]]**

- [x] **The hiding boxes**: a stack of crates and cargo the player can stand behind, with a gap to watch through.
- [x] **The hidden wall panel** (`ship/car_deck/hidden_panel.tscn`): flush plate, its screws, the plate as its own object.
- [x] **The clock inside the panel**: no hands, marked in 400 ticks, wound by the Deckhand. Late game, but the strangest object on the ship. See [[Deckhand's panel]].
- [x] **The screwdriver.**
- [x] **The Joyrider's car**: a boxy old estate car, no brand. Doors as separate objects, headlights as emissive parts, a horn.
- [x] **The motorhome**: an old one, curtained windows, exhaust pipe for the idling engine.
- [x] **Filler vehicles**: two or three more cars and a van, so the deck reads as a car deck. Simple, reused, recoloured.
- [x] **Lashing chains and wheel chocks**, traffic cones.

**For the puzzles, not built yet**

- [ ] **The newspaper up close**: the front page with the hole torn in it, the crossword, and the torn piece with the photo that fits the hole ([[The newspaper]], [[The briefcase]]). The folded one in the lounge clutter is the outside.
- [ ] **The tickets**: the player's, the Hiker's, the motorhome's boarding slip, and one torn in two through the time ([[The tickets]], [[The two halves]]). The Hiker's has no time on it ([[Off at the quay]]).
- [x] **The Hiker's glove**, and his broken watch (not used yet).
- [x] **The briefcase**, with a four-digit lock and a slash in the middle, and what's inside: three stamped warnings, an incident form, a laptop.
- [x] **The Groomsman's phone and his speech.**
- [x] **The passenger list**, beside the logbook. Built, not in the game yet: its puzzle isn't either.
- [x] **The Elder's chest and the winding key**, with the sleeping ram on the lid ([[The scarf lock]]).
- [x] **The pocket watch**, in the panel instead of the clock, and the tally on the inside of the panel's door ([[Deckhand's panel]]).
- [x] **The coffee pot**, and a cup for everyone.
- [x] **The Deckhand's mop.**
- [x] **[[The quay]]**: a ramp, and somewhere to queue.

## 5. If the idea lands

From [[Ideas]] and the notes' Ideas sections. Not decided: build these only for fun or for a pitch, and leave the design as it is. They stay in `art/wip/` until a scene uses one; then each gets its master in `art/work/`.

- [x] The spinning top on a lounge table (`art/wip/SpinningTop.blend`; tried in the game for [[A tinkerable ship]] and cut, too small to see).
- [x] The Deckhand's booth (`art/wip/DeckhandBooth.blend`: with his gloves on a hook. The tin of fares is cut: `FareTin` and its `FareTin_Coin001`-`060` still need taking out of the `.blend`).
- [x] Gulls on the railing, perched and facing one way. The gull is a master now (`art/work/Gull/`), as gulls fly off the back of the ship ([[The ship moves]]): its head turns on its own pivot, so a rail of them can all look at the player, and it has spread wings on their shoulders for flight, folded wings and legs for perching.
- [x] Bridge binoculars and the PA microphone (`art/wip/BridgeExtras.blend`).
- [ ] Empty lifeboats drifting in the fog (the lifeboat, dropped and swamped: a variant, not a new model).
- [x] The Elder's rowboat, for [[GDD#Ending|the ending]], with oars on their pivots (`art/wip/Rowboat.blend`: clinker-built, a lantern at the prow as on the chip).
- [x] A distant shore and harbour lights, as a silhouette strip (`art/wip/Shore.blend`: the lights their own object, to bring up).

## 6. Ship dressing

What any ferry has on its walls, which no note asks for but every room needs to read as a ship.

- [x] **The safety kit** (`art/work/SafetyKit/`): a fire extinguisher in its bracket, a fire hose cabinet (its glass door opens), an evacuation plan, the muster station sign, a wall bin. All wall-mounted the same way, so each goes on a wall the same way.
- [x] **Light fixtures** for the lamps that aren't sconces (`art/work/LightFixtures/`): the deck lanterns on posts, a caged bulkhead lamp over the crew and wheelhouse doors, the car deck's fluorescent battens and rear floodlights, the lounge's pendants over the round tables, the toilet's ceiling light. Each is placed in its room's scene with its light as a child, its glow its own material.
- [x] **Lounge clutter** (`art/work/LoungeClutter/`): a folded newspaper, a holdall, a furled umbrella, a paperback left face down, and two white porcelain cups on saucers (`art/work/Cup/`, also the kiosk's cup of cold coffee). The ferry's cups are porcelain: the clutter's takeaway cup is out of the game. For the seats, tables and floor, so the lounge looks lived in.
- [x] **Car deck services** (`art/work/CarDeckServices/`): 4 m sections of pipe run, cable tray and drencher line to repeat along the ceiling, a wall vent fan (its blades turn) and the car deck's sign, NO SMOKING over PASSENGERS ARE NOT PERMITTED ON THE CAR DECK DURING THE CROSSING.
- [x] **Deck fittings** (`art/work/DeckFittings/`): the slatted deck bench (for the lounge roof's benches and the crew's), the mushroom vents, a deck locker (its lid opens) and the landing's searchlight (its head turns and tilts), models for the shell's stand-in blocks.
