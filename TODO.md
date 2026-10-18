# TODO: vertical slice

The road to the [[GDD#Vertical slice|vertical slice]]: one full loop on the real ship, with the Groomsman and Smoker chains playable. Architecture is in [[Tech notes]]. Work top to bottom; each story ends with something you can play. Stories and tasks are ordered by priority and effort: cheap, high-value work comes first, as far as dependencies allow.

## 2. The loop

_As the player, the crossing restarts when someone dies, and what I learned stays with me._

- [x] `GameState` autoload: facts, world flags and `loop_count`, as names from [[Flags & Facts]].
- [x] `LoopManager` autoload: owns the clock and the loop length (400 s, exported), listens for the single death signal, plays the end beat, increments `loop_count` and reloads the ship scene.
- [x] The player wakes in the lounge each loop.
- [x] Debug overlay with the current second, `loop_count` and the active flags.
- [x] A ×10 speed key (the same mechanism as gazing at the railing later).
- [x] Debug: toggle any flag or fact by hand.
- [x] End-of-loop beats: a freeze for a death, a placeholder sinking at T+400. The cut to waking is a few seconds at most.
- [x] One ship root node (`Afloat`), so the final-minute tilt is a single rotation.
- [x] The ship always rocks gently on the swell. Over the final minute (T+340–400) it lists (slight, then the tilt), settles lower and rocks harder; T+400 is only the fade.

**Done when** waiting 400 s (40 s at ×10) or triggering a test death resets the ship, and a flag toggled before the reset is still set afterwards.

## 3. Walk the real ship

_As the player, I click anywhere I can see and walk there, and the ship shows me what my room lets me see._

Design: [[Room visibility]].

**Ship**

- [x] Check the roof figure from the outer deck with the real camera.

**Walking**

- [x] Simple collision for the decks, separate from the visual mesh: per room a walk body (floors, stair slopes; the only thing clicks land on) and a block body (walls, railings, furniture).
- [x] Bake navigation from that collision. The player walks around obstacles and up stairs instead of in a straight line.
- [x] Railings block walking. `railing` markers mark where you can lean or jump: the railing beside the lounge, on both sides of the outer deck.
- [x] Click the railing beside the lounge to lean (time ×10 until you move) or jump overboard (a death, which resets the loop). You walk to the rail, then a plain menu offers the two; story 6's verbs replace it.

**Rooms**

- [x] Check that glTF extras come through as node metadata on 4.7, before building anything on them. They do, under the `extras` meta key.
- [x] The Blender script groups the ship per room (lounge, lounge roof, bridge, outer deck, car deck, toilet). Each room has a volume and a `mode` (isolated, open, gradient). The car deck gets `fade_start` and `fade_end` markers; the bridge roof is its own object.
- [x] Room volumes and lights go in the Blender model as named empties, so moving a room in Blender never means editing Godot code. Spawn points are placed in Godot instead.
- [x] Build the rooms from those markers on import (`ship/ferry_import.gd`).
- [x] `Ferry.glb` is a "dumb" shell: everything bolted down, tables and fixed seating included. Loose things (chairs, the Elder's armchair, the Deckhand's panel) are Godot scenes; the Blender versions stay in the .blend (`Ferry_Dressing`) but aren't exported.
- [x] Lounge layout from the user's concept: kiosk with a back room behind the front wall, long fixed bench under the right windows, booths round the back and by the left door, round tables with loose chairs in the middle, one door (left) to the outer deck.
- [x] `doorway` markers in the Blender script, on every door out of an isolated room.
- [x] Room walls split one object per wall, each facing out of its room, ready for the camera-facing cut. The lounge's round end steps its volume round the curve, so the deck outside never counts as the lounge.
- [x] Room visibility script: a 0–1 value per room from the current room and its mode, with the car deck gradient and the doorway fades driven by the player's position. No timed fades.
- [x] Debug key: show every room (F3).
- [x] Rooms fade to black by their visibility. Rooms at 0 are switched off.
- [x] Lights follow their room's visibility.
- [x] The click raycast ignores rooms below 0.5 visibility.
- [x] Doors out of isolated rooms leak: a bit of the next room shows through them, fading into the void, and clicking it walks you through. Stands in for the doors until there are door meshes.
- [x] Entering the toilet from the lounge: the click worked, but the walk ended inside the door, half in both rooms. A walk now never ends in a doorway's blend: through the door, or just short of it.
- [x] Walking into a wall should stop before if click isnt "reachable", within an acceptable margin
- [x] Clicking the void outside rooms should path to the point closest in the current room
- [x] Clicks on the hull from the decks above no longer walk down to the car deck behind it; from the car deck, clicks on or beside the hull by the stairs climb them.
- [x] The current room opens (roof hidden, camera-facing walls cut); other visible rooms render closed.
- [x] Tune the car deck markers so the enclosed floor is visible before you need to click it. The stairs down are outer deck to their foot, and the fade runs over 3 m, ending 1 m before the enclosed part.

**Later in the story**

- [x] Put the lifeboat on the model, clearly visible from the camera. It hangs over the left side from the walkway beside the crew block, reached from the lounge roof through a gap in the railing; it's its own model, with the davits and the winch.

**Done when** you can walk from the lounge to the bridge and down to the car deck by clicking, without getting stuck; the lounge and toilet show only themselves; stepping in and out of the lounge door fades smoothly both ways; and walking forward on the car deck fades the ship out while the floor ahead stays clickable.

## 4. Souls on a schedule

_As the player, the passengers go about their morning whether or not I'm there, and the same way every time._

- [x] Stand-ins for the slice cast: Businessman, Smoker, Groomsman (asleep in the lounge), the Elder (seated, knitting).
- [x] NPCs follow their room's visibility (as the room's lights do).
- [x] The toilet door has a state: free, occupied, locked.
- [x] A schedule `Resource` (a list of "at T+n, go to X, do Y") and one NPC script that every soul uses. Reactions to flags sit on top; resolution never edits the schedule.
- [x] Baseline: the Businessman paces, takes a toilet break at T+240–280, then paces again.
- [x] Baseline: at T+300 the Smoker walks into the lounge and shoots the Businessman. Everyone freezes, the Elder stops knitting, and the loop resets. The shot is heard all over the ship.
- [x] Empty-loop test: a headless run with no input that checks the [[GDD#Baseline timeline|baseline timeline]], with lines for all of the above. This becomes the project's test suite, and every new chain adds a line to it.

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



## Unspecified
- [ ] Interactable objects should highlight the objects when hovered and clicked (eg. player hovers railing, it highlights, then player clicks and it highlights in different way ) (this may or may not be combined with a cursor change, depending on if it feels good or not)
- [ ] One option interactables should not show the menu, instead just do the thing immediately 
- [ ] Loose props (the lounge chairs, the Elder's armchair) have no collision, since the navmesh is baked from the GLB alone and a solid chair stops paths through it. Make paths go round them.
- [ ] The interactable objects hovered should show tooltip with the verb/action (if theres only 1 I think, listing multiple would probably not be graet idk)
## Parked

Not needed for the slice:

- The [[Deckhand's panel]] chain, the [[Bleeding Heart]] chain, the ending.
- The art test's look, shelved in `art_test/`: the shaders and grunge, the palette materials, the fog, the grade and the look driven by the loop clock. Bring it to the ship once the rooms stop moving. That includes the window glass glowing with the clock's fog colour, so isolated rooms' windows don't read as flat black.
- The painterly shading test and baked lighting: revisit once the rooms stop moving. The baked variant is removed; its findings are in [[Tech notes#Removed test beds]].
- The toilet's own camera.
