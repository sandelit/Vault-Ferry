---
type: task
tags: [task]
---

# A tinkerable ship

More things to poke at, so the ship rewards clicking around. Picked with Thomas: eight toys, all **flavour** (nothing hangs on them, no gameplay rule). Each one is in its room's note, under Toys.

- [ ] **Vending machine** ([[Lounge]]): buy a can; it rolls with the ship.
- [ ] **The top that never falls** ([[Lounge]]): spins on a round table; knock it over and it's spinning again next loop.
- [ ] **Kiosk radio** ([[Lounge]]): tune it; each station is a programme running on the loop clock.
- [ ] **Lounge light switch** ([[Lounge]]).
- [ ] **Toilet light switch, flush and tap** ([[Toilet]]).
- [ ] **Coin binoculars at the railing** ([[Outer deck]]): look out to sea.
- [ ] **A gull on the rail** ([[Outer deck]]): lands at the same second every loop, somewhere else if you're standing on its spot; get close and it flies off.

**How each is built**

- **Loop-local, from the second it happened.** A toy's state is a reaction: the second it was clicked, worked out from there every frame, like the Groomsman waking. Nothing steps from the last frame, so ×10 and a held clock are right for free. A new loop or a jump puts every toy back as it starts.
- **One click, one verb.** Each toy is an Interactable (`interaction/interactable.gd`) with one act; hovering names it. The gull is the exception: clicking it is a look, and it answers to the player coming close, not to a click.
- **One writer per value.** The light switches hand room visibility a value (each room's lamps on or off) instead of setting lamp energy; the binoculars hand the camera rig a view instead of moving the camera.
- **Models.** Where `art/wip/` already has one (the top, the gull), it moves to `art/work/<Model>/` with its master. New ones (the radio, the coin binoculars, the switches, the flush button and the tap's water) are built from primitives with `art/tools/prop_kit.py`, in the six-colour palette, materials pointed at `ferry/look/materials/`. A solid new prop gets a `Footprint` and the navmesh is baked again.
- **Sound is Thomas's.** Each toy gets an empty `AudioStreamPlayer3D` called `Sound` (or one per sound, named for it) that its script plays at the right moment. The room READMEs list them, so filling them in is dropping in a stream.
- **Tests.** The empty-loop test checks the gull lands at its second and no other toy moves on its own. The chain test clicks each toy and checks it reacted (walks the player up to the gull, and stands on its spot as it comes in), ×10 included, and that the next loop starts with it back.

**Done when** all eight are in the game and clickable, each is in its room's note and its room's README, both tests cover them, and a look capture before and after differs only where a toy was added.

## Notes

- Suggested order: the light switches first (they touch room visibility, the riskiest code), then the toilet toys, the top, the vending machine, the radio, the gull, the binoculars.
- `ship.tscn` and the room scenes are edited in this task: don't run it in parallel with another session that edits them.
