---
type: task
tags: [task]
---

# Docs a person can read

`../CLAUDE.md` is about 50 KB of architecture prose written for an agent. Split it:

- A short `README.md` in each `ferry/` folder (the room folders have theirs already): what's here, what to edit, what not to touch, how it connects to the rest, and why it's coded that way.
- `../CLAUDE.md` shrinks to the commands, the hard rules (among them [[Tech notes#Content lives in scenes]]) and pointers to the READMEs.
- The vault follows: [[Model list]] points at the `.blend` masters in `ferry/` instead of the builders, [[Tech notes]]' "Importing the ship" is rewritten for room scenes and layout as nodes, and [[Room visibility]] describes the shell-plus-scene rooms. Design is left as it is.

**Done when** each folder's README says what it holds, `../CLAUDE.md` is commands, rules and pointers, and no vault note describes the old pipeline.

## Notes

- **READMEs.** New: `ferry/README.md` (the map: the folders, the ship scene's tree, the three ideas that run through the code, collision layers, groups), `ship/` (the ship scene, the room machinery, the navmesh, changing the shell), `ship/deck/`, `ship/doors/`, `ship/fixtures/`, `ship/lifeboat/`, `ship/toilet_door/`, `cast/` (schedules, reactions, adding a soul) and one per soul, `player/`, `camera/`, `props/`, `interaction/`, `globals/` (with the debug keys), `look/` (covering its `materials/`, `presets/`, `textures/` and `tools/`), `tests/`. The room READMEs said "move it in its builder" in three places; they point at the masters now.
- **`../CLAUDE.md`** is 7.7 KB, down from 43 KB: what this is, a table of which README to read for what, the commands, how to verify a change, the hard rules (the loop second, one writer per value, content in scenes, room scenes beside the model, rebake the navmesh, folders by thing, flag names, new models' import settings, docs move with the code) and the art rules. The detail it held is in the READMEs and the scripts' header comments.
- **The vault.** [[Tech notes]] points at the READMEs; "Importing the ship" now says the layout is nodes in the room scenes and the model carries only the `collision` and `wall` properties; the test-bed section no longer plans Blender empties. [[Room visibility]]'s "Authoring in Blender" is "Authoring a room", the shell and the scene; the art test's shader and `room.gd`'s 15% dimming are gone from its table. [[Model list]] names the masters in `art/work/` (and `art/wip/` for the idea models) instead of the builders, and drops the "what's in the shell" notes and the old prop paths. The vault's `CLAUDE.md` points at the READMEs too. The Done cards' working notes are left as they were, as records.
- **Stale comments** fixed in eight scripts (comments only): `navmesh.res` → `.tres`, the "no door meshes yet" in `spill.gd`, the Blender script in `railing.gd`, the parked art test in `loop_manager.gd`, two old paths, "by the Groomsman later", and the look rig's preset.
- Checked: the headless check is clean and both tests pass; every file path the READMEs and `CLAUDE.md` name exists.
