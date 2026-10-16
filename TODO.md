# TODO: vertical slice

The road to the [[GDD#Vertical slice|vertical slice]]: one full loop on the real ship, with the Groomsman and Smoker chains playable. Architecture is in [[Tech notes]]. Work top to bottom; each story ends with something you can play. Stories and tasks are ordered by priority and effort: cheap, high-value work comes first, as far as dependencies allow.

## 1. One game, not two test beds

_As the developer, I want one ship scene that everything builds on, so I'm not keeping two worlds in sync._

The ship test (`ferry_test.tscn`) and the baked lightmap variant are gone. The main scene is the greybox ship (`ship/ship.tscn`, plain materials, no shaders). The lounge art test is parked in `art_test/` and still runs on its own.

- [x] Retire the ship test, `main_baked`, the lightmap files and the code that only served them. Their findings are in [[Tech notes#Removed test beds]].
- [ ] Decide what else survives from the art test. Proposal: keep the shaders, the palette and materials (`props.gd`), the stand-ins (`stand_ins.gd`), the loop clock, flicker, the camera rig and the player. `room.gd` is rewritten for [[Room visibility]]. Retire the generated lounge, the wall cutaway script and the art-test debug keys.
- [ ] Before deleting the rest, write the art test's findings into [[Tech notes]]: volumetric fog in ortho, prop-cost numbers, tuned values.
- [x] Build a greybox ship scene from `models/Ferry.glb` and make it the main scene: rooms and lights from the markers, loose props as scenes, spawn points, click-to-move.
- [ ] Give the ship scene the art test's look.
- [ ] Move the look (environment, clock curves, grade) out of `main.tscn` into its own scene or resource, so the ship scene uses it instead of a copy.
- [ ] Remove the rest of the dead code and files, and keep `CLAUDE.md` in step.

**Done when** the project has one main scene, the headless check is clean, and the ship looks the way the ship test did (`ae1c31e`).

## 2. The loop

_As the player, the crossing restarts when someone dies, and what I learned stays with me._

- [ ] `GameState` autoload: facts, world flags and `loop_count`, as names from [[Flags & Facts]].
- [ ] `LoopManager` autoload: owns the clock and the loop length (400 s, exported), listens for the single death signal, plays the end beat, increments `loop_count` and reloads the ship scene.
- [ ] The player wakes in the lounge each loop.
- [ ] Debug overlay with the current second, `loop_count` and the active flags.
- [ ] A ×10 speed key (the same mechanism as gazing at the railing later).
- [ ] Debug: toggle any flag or fact by hand.
- [ ] The loop clock reads time from `LoopManager` instead of owning it.
- [ ] End-of-loop beats: a freeze for a death, a placeholder sinking at T+400. The cut to waking is a few seconds at most.

**Done when** waiting 400 s (40 s at ×10) or triggering a test death resets the ship, and a flag toggled before the reset is still set afterwards.

## 3. Walk the real ship

_As the player, I click anywhere I can see and walk there, and the ship shows me what my room lets me see._

Design: [[Room visibility]].

**Ship**

- [ ] One ship root node, so the final-minute tilt is a single rotation.
- [ ] Check the roof figure from the outer deck with the real camera.

**Walking**

- [ ] Simple collision for the decks, separate from the visual mesh.
- [ ] Bake navigation from that collision. The player walks around obstacles and up stairs instead of in a straight line.
- [ ] Railings block walking, except at marked spots where you can jump.

**Rooms**

- [x] Check that glTF extras come through as node metadata on 4.7, before building anything on them. They do, under the `extras` meta key.
- [x] The Blender script groups the ship per room (lounge, lounge roof, bridge, outer deck, car deck, toilet). Each room has a volume and a `mode` (isolated, open, gradient). The car deck gets `fade_start` and `fade_end` markers; the bridge roof is its own object.
- [x] Room volumes and lights go in the Blender model as named empties, so moving a room in Blender never means editing Godot code. Spawn points are placed in Godot instead.
- [x] Build the rooms from those markers on import (`ship/ferry_import.gd`).
- [x] `Ferry.glb` is a "dumb" shell: everything bolted down, tables and fixed seating included. Loose things (chairs, the Elder's armchair, the Deckhand's panel) are Godot scenes; the Blender versions stay in the .blend (`Ferry_Dressing`) but aren't exported.
- [x] Lounge layout from the user's concept: kiosk with a back room behind the front wall, long fixed bench under the right windows, booths round the back and by the left door, round tables with loose chairs in the middle, one door (left) to the outer deck.
- [ ] Room visibility script: a 0–1 value per room from the current room and its mode, with the car deck gradient driven by the player's position.
- [ ] Debug key: show every room.
- [ ] `room_visibility` instance uniform in the prop, wall and emissive shaders, fading to black. Rooms at 0 are switched off.
- [ ] Lights, NPCs, the sea and the deck fog follow their room's visibility. This replaces the old 15% dimming.
- [ ] The click raycast ignores rooms below 0.5 visibility.
- [ ] Doors out of isolated rooms are click-to-exit interactions.
- [ ] The current room opens (roof hidden, camera-facing walls cut); other visible rooms render closed.
- [ ] Tune the car deck markers so the enclosed floor is visible before you need to click it.

**Later in the story**

- [ ] Put the lifeboat on the model, clearly visible from the camera.

**Done when** you can walk from the lounge to the bridge and down to the car deck by clicking, without getting stuck; the lounge and toilet show only themselves; and walking forward on the car deck fades the ship out while the floor ahead stays clickable.

## 4. Souls on a schedule

_As the player, the passengers go about their morning whether or not I'm there, and the same way every time._

- [ ] Stand-ins for the slice cast: Businessman, Smoker, Groomsman (asleep in the lounge), the Elder (seated, knitting).
- [ ] The toilet door has a state: free, occupied, locked.
- [ ] A schedule `Resource` (a list of "at T+n, go to X, do Y") and one NPC script that every soul uses. Reactions to flags sit on top; resolution never edits the schedule.
- [ ] Baseline: the Businessman paces, takes a toilet break at T+240–280, then paces again.
- [ ] Baseline: at T+300 the Smoker walks into the lounge and shoots the Businessman. Everyone freezes, the Elder stops knitting, and the loop resets. The shot is heard all over the ship.
- [ ] Empty-loop test: a headless run with no input that checks the [[GDD#Baseline timeline|baseline timeline]], with lines for all of the above. This becomes the project's test suite, and every new chain adds a line to it.

**Done when** an untouched loop plays out the baseline and resets at T+300, every time, and the empty-loop test runs from the command line.

## 5. Jump to any second

_As the developer, I can get to any moment of any loop in seconds._

- [ ] Jump to any second: reload, then simulate fast up to the target, with permanent flags applied. Build it properly, since it ships later as the panel clock.

**Done when** "jump to T+290" works.

## 6. The two slice chains

_As the player, what I learned last loop lets me change this one._

**Verbs first**

- [ ] Click an object or person to interact: examine, talk, pick up, use.
- [ ] Inventory for stateful items (the gun).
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

## Parked

Not needed for the slice:

- The [[Deckhand's panel]] chain, the [[Bleeding Heart]] chain, the ending.
- The painterly shading test and baked lighting: revisit once the rooms stop moving. The baked variant is removed; its findings are in [[Tech notes#Removed test beds]].
- The toilet's own camera.
