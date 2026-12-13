---
type: task
tags: [task]
---

# The toilet as a room scene

The pilot for [[Tech notes#Content lives in scenes|room scenes]], on the [[Toilet]]: small, but it has every part of the pattern.

- `ship/toilet/toilet.tscn`, at the ship's origin, instanced in `ship.tscn` beside the shell (not under the GLB's nodes, so a reimport can't strip it). It holds everything in the toilet but the shell.
- Layout as nodes, not Blender markers: the room's volume as a visible `Area3D`, its lamp placed and tuned in Godot, its doorway as a `Doorway` node (width and height exported, drawn in the editor). The doorway's floor spill is built by a `@tool` script, so it shows in the editor.
- The toilet's dressing as placed instances: the fittings, the wall-mounted kit (a `WallMount`-style component pointing at its wall by NodePath, for the cutaway), the toilet door. Its models' `.blend` masters go in `art/work/<Model>/`, exporting the `.glb` that's copied beside the scene; their builders stop writing to them (see [[Retire the generators]]).
- Room visibility pairs the `Toilet` shell node and the room scene by name and fades both.
- A short `README.md` in the folder: what's here, what to edit, what not to touch, how it connects.

No visible change: the headless check and both tests pass, and a `--look-capture` set taken before and after matches (add a toilet spawn to the capture if it has none). A bug in code being replaced gets fixed in passing and flagged.

**Stop here.** Thomas opens it in the editor and approves the pattern before [[Every room a scene]] starts.

**Done when** the toilet's whole content shows and edits in `toilet.tscn`, nothing in it is placed by `dressing.gd` or built from markers, and Thomas has approved the pattern.

## Notes

- **The scene:** `ferry/ship/toilet/toilet.tscn`, instanced at `Afloat/Rooms/Toilet` in `ship.tscn`; its `README.md` says what each node is and what to edit. Nodes: `Volume` (the `Room`, now carrying the room's `mode`), `Doorway` (new `ship/doorway.gd`, outlined in orange in the editor, arrow pointing out), `Doorway/Spill` (new `ship/spill.gd`, a `@tool` that builds the carpet patch in the editor too), `CeilingLight` (new `ship/model_part.gd`, one root of `LightFixtures.glb`) with its `Light`, `Fittings`, and `OnWall1`–`3` (new `ship/wall_mount.gd`).
- **The `.blend` is the master, Godot gets the GLB** (Thomas, after first trying Godot's direct `.blend` import: Godot should only ever see GLBs, and the art stays in `art/` as in The Moose). The master is `art/work/ToiletFittings/ToiletFittings.blend`, with a collection exporter that writes `ToiletFittings.glb` beside it; that `.glb` is copied to `ferry/ship/toilet/`. Its export is byte-identical to the game's copy. `build_toilet_fittings.py` is marked retired and writes only to `art/wip/`. The old `art/ToiletFittings.blend/.glb` are stale copies left for Thomas to delete. The door's and the light fixtures' blends stay put for now: the door is lounge-side and the fixtures are shared by every room.
- **What stays outside, on purpose:** the toilet door (now `ship/toilet_door/toilet_door.tscn`, its script moved beside it) and the lounge's view into the toilet (`ToiletSpill`) are under `Afloat/Ferry/Lounge` in `ship.tscn`. Both fade with the lounge, and anything in the toilet's scene goes dark with the toilet. They move into the lounge's scene next.
- **Pairing:** room visibility fades the shell's `Toilet` node and the scene together, takes the mode from the scene's `Volume` and the doorways from its `Doorway` nodes. The cutaway reads the `WallMount`s. The import drops the markers of the rooms in `ROOM_SCENES`. The dressing has no toilet entries left. The look rig now sets the lamps under all of `Afloat`, not only the model.
- **The fixture glass:** `LightFixtures.glb` got an import script (`ship/fixtures/fixtures_import.gd`) that turns off the `*_Glow` shadows, so a fixture placed in a scene needs no code.
- **The walls are named, not linked:** a `WallMount` gives its wall's name (`Toilet_Wall1`), because the walls are in `Ferry.glb` and a path from the room scene can't reach them in the editor. The parts are proper node links.
- **Checks:** the headless check is clean and both tests pass. The capture now includes the toilet spawn (15 shots). Two baselines from the last commit, five after sets: four match both baselines exactly. One had the player walking out of the toilet just before the T+20 toilet shot: about 1.5 m in its one second, which is what a mouse click in the capture window does. It didn't happen again.
- **For [[Every room a scene]]:** the lounge needs `WallMount` to carry `stands_in_wall` for its doors, the bridge needs its `hides` list on the scene, and `_set_lamps()` still applies on load (so the editor shows the lamp at base brightness, as noted there).
- **Not touched:** the `flicker` metadata on lamps is read by nothing; it's carried over and noted on [[A quality audit]].
