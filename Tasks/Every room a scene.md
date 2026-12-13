---
type: task
tags: [task]
---

# Every room a scene

[[The toilet as a room scene]]'s approved pattern, for the rest of the ship in this order: [[Lounge]], [[Outer deck]], [[Lounge roof]], [[Bridge]], [[Car deck]]. Then:

- The navmesh baked in the editor and saved, the chairs and other `obstacles` included, instead of at import and on the first load.
- `ship/dressing.gd` deleted, and the marker code in `ship/ferry_import.gd` (volumes, lights, doorways, railings, prop markers). What the import still does is collision layers and the click occluder; if that is all, consider whether it can go too.
- The marker empties removed from `art/Ferry.blend` (it is the master by then, see [[Retire the generators]]): the model is geometry and `-colonly` collision only.
- The look preset's lamp values (`look_rig.gd`'s `_set_lamps()`, applied on load) baked into the lights once they are nodes, so the editor shows the lamps as the game does.
- A `README.md` per room folder, as in the toilet.

No visible change per room, as in the pilot: headless check, both tests, a `--look-capture` set before and after. A bug in code being replaced gets fixed in passing and flagged.

**Done when** every room's content shows and edits in its own scene, `dressing.gd` is gone, and the import builds nothing from markers.

## Notes

- **Started 2026-12-13**, on Thomas's go-ahead after the toilet pilot.
- **The lounge** is `ferry/ship/lounge/lounge.tscn`, at `Afloat/Rooms/Lounge`; its `README.md` says what each node is. Nodes: `Volume` (six boxes), `Doorway` (to the outer deck) with its `Spill` and `Door`, `ToiletDoor` and `ToiletSpill` (moved in from `ship.tscn`), `Lamps` (seven sconces, four pendants, each with its `Light`, and the `Fill`), `Furniture`, `Clutter`, `SafetyKit`, `Loose` (the chairs, the Elder's armchair, the cup and the chip, moved in from `ship.tscn`), and `OnWall01`/`12`/`13`/`InWall01`. Built once by a script from the import's and the dressing's values, so nothing was retyped. `ship.tscn` lost every node it had under `Afloat/Ferry/Lounge`, so a reimport can no longer strip the lounge's props.
- **What changed in code to make that work:**
  - `ShipDoor` takes its model as a child (a `ModelPart`) and its width from its `doorway`, and sits under its `Doorway`.
  - `WallMount` has `in_wall` for a door, which the cutaway reads instead of the `stands_in_wall` meta (which went with the bridge).
  - A sconce's `WallMount` part is its `Sconce` mesh, not the lamp, so its light (now the lamp's child) stays on while the lamp hides, as before.
  - The toilet door can't point into the toilet's scene from the lounge's, so it finds the toilet by name: `Room.named()` and `Room.doorways()`. Rooms join their group on entering the tree, so the lookup works whichever scene is ready first.
  - `ModelPart` cuts each part out of its file once in the game and keeps it, so the lounge's 30 parts (and later the car deck's 200) don't each instance their whole GLB, as the dressing's templates avoided.
- **Dead code gone:** with both isolated rooms in scenes, the import builds no spills any more (`_add_spills` removed), nor the sconce light defaults. The dressing lost the lounge's props, the sconce and pendant fixtures and the lounge door.
- **Checks:** the headless check is clean and both tests pass. A snapshot of the whole ship in the running game (every mesh, light, body, doorway and wall attachment, in ship space) is identical before and after. The only differences are that the outer deck spill's mesh is now built at load rather than on import, and that the lounge has two roots (shell and scene). Two capture sets match both baselines: 0 of 15 shots differ.
- **Checked, not a bug:** the toilet floor's `GB_Glass` is the greybox's dark teal tile (`"#1D2B29"`), not glass, so the lounge's view into the toilet in it is right.
- **Left where it is:** the lounge's `Places` markers stay under `Afloat/Places` in `ship.tscn`, with everyone else's, as they belong to the schedules.
- **The outer deck** is `ferry/ship/outer_deck/outer_deck.tscn`, at `Afloat/Rooms/OuterDeck`, with its `README.md`. Nodes: `Volume` (sixteen boxes), `RailingLeft` and `RailingRight` (the `Railing`s, with their click boxes), `Lamps` (six deck lanterns with their lights, four fills), `Gear` (liferafts, life rings), `Fittings` (vents, lockers), `SafetyKit` (two extinguishers, a bin). Built by a script like the lounge's. No wall mounts: the outer deck has no cut walls. Nothing was under it in `ship.tscn`.
  - The chain test found the left railing by its import name; it now finds `RailingLeft`.
  - **Dead code gone:** the outer deck had the only railing markers, so the import's railing code (`_add_railing`, its click-box constants) is gone. The dressing lost the life ring and the bin, which only the outer deck had; the rest of its entries are shared with rooms still to come.
  - **Checked, nothing to do:** the dressing turns off the lamps' glass shadows at load, but `LightFixtures.glb`'s import already does it, so the lanterns as `ModelPart`s lose nothing. That line in the dressing goes with the dressing.
  - **Checks:** the headless check and the editor are clean, and both tests pass. The whole-ship snapshot is identical but for the outer deck's two roots. Of two capture sets, one matches both baselines; the other differs only in `t200_lounge`, by a soul standing elsewhere in the lounge (the Businessman flake).
- **The lounge roof** is `ferry/ship/lounge_roof/lounge_roof.tscn`, at `Afloat/Rooms/LoungeRoof`, with its `README.md`. Nodes: `Volume` (three boxes), `Lamps` (the lantern, the bulkhead lamp over the crew door, a fill), `Benches` (thirteen), `Gear` (two liferafts), `Fittings` (searchlight, vents, locker), `LifejacketChest`, and `Lifeboat` with its `Boat` and `Lever` Interactables, moved in from `ship.tscn`. Built by a script like the others; the lifeboat moved over as it was.
  - Nothing is left under `Afloat/Ferry/...` in `ship.tscn`, so a reimport can't strip anything from it any more.
  - **Bug fixed, a visible change:** the lifejacket chest never showed. The dressing's in-place code set the chest's transform to identity, which threw away its position in its own file, so it stood at the ship's origin inside the hull. As a `ModelPart` it keeps that position and now stands on the lounge roof, against the crew block where its builder and the shell's collision block put it.
  - **Dead code gone:** the lanterns were all on the outer deck and the lounge roof, so the import's lantern light table (`FIXTURES`) is gone, and the dressing lost the bench, liferaft, vent, locker, searchlight, lantern and the chest. The `BulkheadLamp` fixture stays for the bridge.
  - **Checks:** the headless check and the editor are clean, and both tests pass. The whole-ship snapshot is identical but for the lounge roof's two roots and the chest. Both capture sets differ from the baselines only in the three lounge roof shots (the chest, checked by eye), plus the known `t200_lounge` Businessman flake against one baseline.
- **The bridge** is `ferry/ship/bridge/bridge.tscn`, at `Afloat/Rooms/Bridge`, with its `README.md`. Nodes: `Volume` (one box, `open`, and its `hides`), `Doorway` (to the lounge roof) with its `Door`, `Lamps` (the bulkhead lamp over the door, the console glow, a fill), `Logbook`, `BridgeFittings` and `ShipHorn` (both at the origin, built where they stand), and `OnWall02`/`InWall02`. Built by a script like the others.
  - **The hides** are on the scene now: `Room` has a `hides` list (names, found in the shell or the scene, as the roof and mast are in `Ferry.glb`), which room visibility reads instead of the room node's `hides` extra. A name it can't find is now an error; before, it was skipped without a word. The extra is still in `Ferry.glb`, unread, and goes with the markers.
  - **`ModelPart` builds its part as soon as it's set**, not on entering the tree, so a `WallMount` can point into a part (the bulkhead lamp's mesh, so its light stays on while the lamp hides, as the sconces do). Before, a path into a part found nothing, as the scene's node paths are resolved before `_ready()`.
  - **Dead code gone:** the bridge had the last doorway marker, the last door the dressing made and the only walls with things attached by the dressing (the car deck has no cut walls). So the import's and room visibility's doorway-marker code is gone, as are `ShipDoor`'s `width`, the `stands_in_wall` meta, the walls' `attached` lists (`WALL_MOUNTED`, `_attach()`) and the dressing's `DOORS` and `_door()`, and the dressing lost the logbook, the bulkhead lamp, the bridge's in-place models and the `CeilingLight` fixture, which nothing used since the toilet. What's left of the dressing is the car deck's, and the bollards and rope coils outside.
  - **Checks:** the headless check and the editor are clean (the lounge, toilet and lounge roof scenes too, for the `ModelPart` change), and both tests pass. The whole-ship snapshot, which now also lists the hidden nodes and the ship doors, is identical but for the bridge's two roots. Two capture sets match both baselines: 0 of 15 shots differ.
- **Next:** the car deck.
