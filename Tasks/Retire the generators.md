---
type: task
tags: [task]
---

# Retire the generators

Each model's `.blend` is the master now, edited by hand ([[Tech notes#Content lives in scenes]]). The build scripts are kept, but can never overwrite a master.

- Every ship and prop builder (`build_ferry_greybox.py` and the prop builders) moves to `art/tools/archive/`, with a header saying it is retired and where its master is, and writes only to `art/wip/<Name>.blend` / `.glb`. The `Handmade` collection idea goes with it: all of `Ferry.blend` is hand-edited now.
- Stay live: the cast builders (`npc_base.py`, `build_groomsman.py`, `build_elder.py`), `prop_kit.py` (for blocking out a new prop, finished by hand) and `render_ferry_previews.py`.
- Every hooked-up model's `.blend` lives in `ferry/` beside its scene and imports directly (a room's move happens in its room task; this does the rest, such as the cast's props). The GLB copies go.
- `art/` becomes `reference/` (concept art, photos), `wip/` (models not hooked up yet, the Ideas' ones, the archive's output) and `tools/`.
- The horn chord and the gunshot (`_make_tone()`, `_make_gunshot()`) are written once to `.wav` files beside their scenes and loaded as audio, so a real sound is a file swap.

**Done when** no script writes to a master, every model in the game is a `.blend` in `ferry/`, and `art/` holds only references, work in progress and tools.
