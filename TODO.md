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
- [x] Interactable objects should highlight the objects when hovered and clicked (eg. player hovers railing, it highlights, then player clicks and it highlights in different way ) (this may or may not be combined with a cursor change, depending on if it feels good or not) (a faint glow and thin outline, pale on hover, orange once clicked; pointing-hand cursor)
- [x] One option interactables should not show the menu, instead just do the thing immediately (everything but the railing has one)
- [x] Loose props (the lounge chairs, the Elder's armchair) have no collision, since the navmesh is baked from the GLB alone and a solid chair stops paths through it. Make paths go round them. (They're solid now, and baked into the navmesh on the first load.)
- [x] The interactable objects hovered should show tooltip with the verb/action (if theres only 1 I think, listing multiple would probably not be graet idk) (it shows the thing's name)
- [x] Hide captains bridge roof antenna radar thing when roof is hidden.
- [x] Captains bridge<-> Lounge roof volume are wrong. captains brdige should be when you go through door, not when you go up the stairs
- [x] Hiding of captains bridge roof needs to be gradual as well
- [x] Hook up the toilet door model (`ship/toilet_door/ToiletDoor.glb`, from `art/tools/build_toilet_door.py`): `toilet_door.gd` instances it on the doorway marker in place of its box lamp, recolours `ToiletDoor_Lamp` (teal free, red taken) and swings `ToiletDoor_Leaf` open into the toilet when someone goes in or out, turning `ToiletDoor_Lock` when it's locked.
- [x] Hook up the gun model (`art/Gun.glb`, from `art/tools/build_gun.py`; copy it to `cast/smoker/`) in place of the Smoker's `Visual/Gun` box: the muzzle flash goes on `Gun_Muzzle`, and when she fires `Gun_Slide` kicks back and returns and `Gun_Hammer` drops. Life size, it's smaller than the box; scale it up if it doesn't read. The same for her cigarette and lighter (`art/Cigarette.glb`): the cigarette's `Cigarette_Ember` in place of the `Visual/Ember` sphere, the lighter's `Lighter_Lid` flipping open and `Lighter_Flame` shown while she lights up. (Gun ×1.8, cigarette and lighter ×2 to read at game scale; she lights up as her lean starts and every 120 s after.)
- [x] Hook up the lounge's props (`art/`: `Kiosk`, `BleedingHeart`, `VendingMachine`, `LoungeChair`, `ElderArmchair`, `Scarf`, `Sconce`, `LoungeTables`, `PottedPlants`; each builder's docstring says where it goes). The kiosk and the tables replace shell blocks, so those move to the greybox's `DRESSING`; the sconces go on the sconce light markers; the scarf shows `loop_count` of its `Scarf_Stripe` pieces; the kiosk cups slide in the final minute. (Placed by `prop` markers from the greybox; the vending machine on the front wall right of the kiosk, the fig in the front right corner, the bush against the right wall where the curve begins, the snake plant by the left door.)
## Parked

Not needed for the slice:

- The [[Deckhand's panel]] chain, the [[Bleeding Heart]] chain, the ending.
- The art test's look, shelved in `art_test/`: the shaders and grunge, the palette materials, the fog, the grade and the look driven by the loop clock. Bring it to the ship once the rooms stop moving. That includes the window glass glowing with the clock's fog colour, so isolated rooms' windows don't read as flat black.
- The painterly shading test and baked lighting: revisit once the rooms stop moving. The baked variant is removed; its findings are in [[Tech notes#Removed test beds]].
- The toilet's own camera.
