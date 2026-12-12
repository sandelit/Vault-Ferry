---
type: task
tags: [task]
---

# The toilet as a room scene

The pilot for [[Tech notes#Content lives in scenes|room scenes]], on the [[Toilet]]: small, but it has every part of the pattern.

- `ship/toilet/toilet.tscn`, at the ship's origin, instanced in `ship.tscn` beside the shell (not under the GLB's nodes, so a reimport can't strip it). It holds everything in the toilet but the shell.
- Layout as nodes, not Blender markers: the room's volume as a visible `Area3D`, its lamp placed and tuned in Godot, its doorway as a `Doorway` node (width and height exported, drawn in the editor). The doorway's floor spill is built by a `@tool` script, so it shows in the editor.
- The toilet's dressing as placed instances: the fittings, the wall-mounted kit (a `WallMount`-style component pointing at its wall by NodePath, for the cutaway), the toilet door. Its `.blend` files move into `ferry/` beside the scene and import directly; their builders stop writing to them (see [[Retire the generators]]).
- Room visibility pairs the `Toilet` shell node and the room scene by name and fades both.
- A short `README.md` in the folder: what's here, what to edit, what not to touch, how it connects.

No visible change: the headless check and both tests pass, and a `--look-capture` set taken before and after matches (add a toilet spawn to the capture if it has none). A bug in code being replaced gets fixed in passing and flagged.

**Stop here.** Thomas opens it in the editor and approves the pattern before [[Every room a scene]] starts.

**Done when** the toilet's whole content shows and edits in `toilet.tscn`, nothing in it is placed by `dressing.gd` or built from markers, and Thomas has approved the pattern.
