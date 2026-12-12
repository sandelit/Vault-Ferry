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
