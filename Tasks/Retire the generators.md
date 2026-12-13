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
