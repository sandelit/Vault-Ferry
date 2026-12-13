---
type: task
tags: [task]
---

# Retire the generators

Each model's `.blend` is the master now, edited by hand ([[Tech notes#Content lives in scenes]]). The build scripts are kept, but can never overwrite a master.

- Every ship and prop builder (`build_ferry_greybox.py` and the prop builders) moves to `art/tools/archive/`, with a header saying it is retired and where its master is, and writes only to `art/wip/<Name>.blend` / `.glb`. The `Handmade` collection idea goes with it: all of `Ferry.blend` is hand-edited now.
- Stay live: the cast builders (`npc_base.py`, `build_groomsman.py`, `build_elder.py`), `prop_kit.py` (for blocking out a new prop, finished by hand) and `render_ferry_previews.py`.
- `art/` is laid out like The Moose's `Art/`: every model's master in `art/work/<Model>/<Model>.blend`, with a collection exporter that writes `<Model>.glb` beside it, and that `.glb` copied into `ferry/` beside the scene that uses it. Godot never sees a `.blend`. A model stays in `art/` until a scene uses it. (A room's models move in its room task, as `ToiletFittings` did; this does the rest, such as the cast's props.) The stale `art/<Model>.blend/.glb` copies go.
- The rest of `art/`: `reference/` (concept art, photos), `wip/` (the archive's output, unfinished models) and `tools/`, plus an `art/CLAUDE.md` for the art pipeline, as The Moose has (commands, export rules, a Learned list), which the top-level `CLAUDE.md` points to.
- The horn chord and the gunshot (`_make_tone()`, `_make_gunshot()`) are written once to `.wav` files beside their scenes and loaded as audio, so a real sound is a file swap.

**Done when** no script writes to a master, every model in the game has its master `.blend` and exporter in `art/work/`, and `art/` holds only those, references, work in progress and tools.

## Notes

- **Masters:** all 34 models in the game have `art/work/<Model>/<Model>.blend` with a glTF collection exporter (`Ferry.blend`'s on `Ferry_Greybox`, extras on; the Groomsman's extras on too). Their exports were copied into `ferry/`: identical to the old copies but for the glTF scene's name and 6e-8 on two chimney pipes' UVs. Tests pass, the headless check is clean, and a `--look-capture` before and after showed 0 of 15 shots differing. Each master's `README` text block says where its `.glb` goes.
- `Handmade` is renamed `Chimneys` in the master; it's just a collection now.
- **Builders:** all 39 ship and prop builders (and the stray `build_elder_stern.py`, 40 in all) are in `art/tools/archive/` with a RETIRED header; each was run and wrote only to `art/wip/`, `work/` untouched. `prop_kit.run()` now writes to `art/wip/` and saves the exporter in the file. The cast builders write their masters in `art/work/Elder/` and `art/work/Groomsman/`. Found: the cast builds aren't byte-reproducible (the Groomsman rebuilt with 4 more vertices on one mesh), so their masters were kept as they were.
- **art/** holds only `work/`, `wip/` (the Ideas' seven models, `Ferry.pre-greybox.blend`), `reference/` and `tools/`, plus `art/CLAUDE.md`. The stale `art/<Model>.blend/.blend1/.glb` copies went to the desktop trash, not deleted.
- **Audio:** `ferry/ship/bridge/horn.wav` and `ferry/cast/smoker/gunshot.wav`, imported as PCM (the horn looping to its end), sample for sample the same as the code made; `_make_tone()` and `_make_gunshot()` are gone.
