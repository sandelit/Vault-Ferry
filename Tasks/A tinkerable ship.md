---
type: task
tags: [task]
---

# A tinkerable ship

More things to poke at, so the ship rewards clicking around. Picked with Thomas: nine toys, all **flavour** (nothing hangs on them, no gameplay rule), except that two of them take [[The chip]] as their coin. Each one is in its room's note, under Toys, which has the detail agreed in the grilling.

- [x] **Vending machine** ([[Lounge]]): reworked into a cold-drinks machine; use the chip on it and a can drops and rolls with the ship.
- [x] ~~**The top that never falls**~~ ([[Lounge]]): built, then cut: too small to see from the game camera.
- [x] **Kiosk radio** ([[Lounge]]): off at the start; each click tunes the next of three stations, then off. Three kinds of static for now.
- [x] **Lounge light switch** ([[Lounge]]).
- [x] **Toilet light switch, flush and tap** ([[Toilet]]).
- [x] **Coin binoculars at the railing** ([[Outer deck]]): the chip opens the shutter for 60 s; look out to sea.
- [x] **A gull on the rail** ([[Outer deck]]): lands at the same second every loop, anywhere on the ship's railings, a spot that's new each loop, somewhere else if you're standing on it; get close and it flies off. Not clickable.

**How each is built**

- **Loop-local, from the second it happened.** A toy's state is a reaction: the second it was clicked, worked out from there every frame, like the Groomsman waking. Nothing steps from the last frame, so ×10 and a held clock are right for free. A new loop or a jump puts every toy back as it starts.
- **One click, one verb.** Each toy is an Interactable (`interaction/interactable.gd`) with one act; hovering names it. The two coin machines also take the chip as an item (`item_lines`); without it, clicking them gets "Needs a coin." The gull is no Interactable: it answers to the player coming close, not to a click.
- **Lines.** Hover names and "Needs a coin." only, all placeholder; the toys act silently.
- **One writer per value.** The light switches hand room visibility a value (each room's lamps on or off) instead of setting lamp energy; the binoculars hand the camera rig a view instead of moving the camera.
- **Models.** Where `art/wip/` already has one (the gull), it moves to `art/work/<Model>/` with its master. New ones (the radio, the coin binoculars, the switches, the flush button and the tap's water) are built from primitives with `art/tools/prop_kit.py`, materials pointed at `ferry/look/materials/`. A solid new prop gets a `Footprint` and the navmesh is baked again.
- **Sound is Thomas's.** Each toy gets an empty `AudioStreamPlayer3D` called `Sound` (or one per sound, named for it) that its script plays at the right moment. The room READMEs list them, so filling them in is dropping in a stream. The radio is the exception: three generated statics as placeholders.
- **Tests.** The empty-loop test checks the gull lands at its second and no other toy moves on its own. The chain test clicks each toy and checks it reacted (walks the player up to the gull, and stands on its spot as it comes in; gives the player the chip for the two coin machines), ×10 included, and that the next loop starts with it back.

**Done when** all nine are in the game and clickable, each is in its room's note and its room's README, both tests cover them, and a look capture before and after differs only where a toy was added.

## Notes

- The light switches are built first and Thomas looks at them before the rest.
- **The switches, built:** `ferry/ship/light_switch/` (scene, script, README), its master `art/work/LightSwitch/`. Room visibility reads each switch's `lit()` and holds its lamps' lights at 0 on top of the fade, so it stays the one writer of light energy. The lounge's puts out the seven sconces and four pendants and dims the fill to 30%. No lamp shade is emissive, so there's no glow to put out. Lights alone hardly showed (the sun and ambient light reach every room), so Thomas asked for it quite a bit darker: while a switch is off, room visibility also darkens the room's colours to 45% (`dark_to`), and the souls standing in it. The player isn't faded by anything, so they stay lit.
- **Where they hang:** a switch by the lounge's outer-deck door would be on the left wall, which the cutaway drops to 0.4 m whenever you're inside, so the switch would hide just when you'd click it. It's on the front wall at the left end instead, by the Elder. The toilet's is on its right wall beside the door: the wall with the door faces away from the camera.
- **The tap:** a thin column of water from the spout while it runs (`ferry/ship/toilet/tap.gd`). It's small from the game's zoom; its sound will carry it.
- **The flush:** Thomas OK'd a one-off scripted edit of the `ToiletFittings` master: the lid up against the cistern, the seat a ring, the water and the flush button their own objects. A click presses the button and swirls the water (a shader, from the flush's second). From the game camera the cistern hides the bowl, so the swirl waits for [[The toilet's own camera]]; Thomas chose to keep it rather than turn the toilet round.
- **The top:** built (on the middle round table, knocked over by a click) and cut on review: at 7 cm it's too small to read from the game camera, and from there it looked like a cup. Its model is back in `art/wip/SpinningTop.blend`.
- **The drinks machine:** a new builder (`art/tools/archive/build_drinks_machine.py`) made the cold-drinks machine in the old one's footprint, so the shell's collision block still fits; it's the master now, and the hand-finished coffee machine is kept as `art/wip/VendingMachineCoffee.blend`. The can's roll is the ship's roll a beat late, held softly to a 2 m line in front of the machine, worked out from the second rather than simulated, so it's the same every loop. With the swell it wanders about half a metre; in the final minute it ends at the left end. It's small from the game's zoom.
- **The radio:** a new model, a teal portable transistor radio (`art/tools/archive/build_radio.py`, master `art/work/Radio/`), on the kiosk counter. The three statics are generated by `art/tools/archive/make_radio_static.py` (hiss, crackle, a whine between stations), seeded so they come out the same. Replace them by dropping streams into the radio's `stations`.
- **The gull:** the gulls' model. Thomas wanted its spot random and anywhere on the ship (not the radar or the chimneys): it perches on any railing's top rail (65 stretches, 175 m, found from the shell by `ferry/ship/exterior/find_perches.gd`), so it lives in the exterior's scene. The spot is drawn from the loop number, so it's new each loop but the same after a jump within the loop (a jump is a reload), and the tests can know it. It keeps clear of the binoculars, the Smoker's place and the deck lanterns, and draws again if the player is standing near the spot as it starts gliding in, five seconds before it lands. A jump past that second has it on the loop's first draw. Its head turns in jerks to watch the player.
- **The binoculars:** a new model (`art/tools/archive/build_binoculars.py`, master `art/work/Binoculars/`), clamped to the left railing's top bar behind the Smoker's spot instead of standing on a post on the deck, so they need no footprint and the navmesh needn't be baked again. Paying looks straight away; after that a click looks while the minute lasts. The view is a perspective camera 10° down: the look's fog was tuned for the game camera, and through a long lens from the deck it's a wall of fog with the sea just showing low down, thicker later in the loop. Whether the fog wants its own tuning for this view is open.
- **Look capture:** against a run on HEAD, only the lounge at T+370 differs, by the new switch and a sub-pixel shimmer of every edge: TAA's jitter follows the frame count, which drifts by a few frames between runs (the player lands at the same point to 1e-6). A first run in a fresh checkout differs more (shader compiling), so compare a second run.
- Suggested order: the light switches first (they touch room visibility, the riskiest code), then the toilet toys, the top, the vending machine, the radio, the gull, the binoculars.
- `ship.tscn` and the room scenes are edited in this task: don't run it in parallel with another session that edits them.
