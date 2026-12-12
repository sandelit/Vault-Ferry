---
type: task
tags: [task]
---

# The look in the editor

The look's surfaces (`look_rig.gd`'s `_treat()`: grunge, and the photo wear in `TEXTURES`) are put on the materials when the game loads, so the editor shows flat palette colours. Bake them into real material resources instead (one per source material, with its texture, the object-space triplanar and the palette colour over 0.78), used by the models, so the editor looks like the game. Room visibility's copies, the cutaway and the fades stay at runtime: they are game effects, not content. See [[Tech notes#Content lives in scenes]].

No visible change: the headless check and both tests pass, and a `--look-capture` set taken before and after matches.

**Done when** the ship in the editor shows the same surfaces as the game, and `_treat()` no longer builds them.

## Notes

- `look/materials/` holds 51 shared materials, one per material name, baked once from `_treat()` (Textured, Linear). All 29 ship and prop models point their materials at them in their import settings; 1,099 surfaces on the ship use them. The cast's models don't (they share five GB_ names and stay untreated). The cup's grunge is in `props/cup.tscn`.
- `_treat()`, its tables, the rig's `nearest` and the presets' `surfaces` are gone. The `look-test` branch still has the runtime treatment and its switch.
- Changed on purpose: the door spills copy their floor's shared material, so they now wear its photo too, as `CLAUDE.md` always said they matched the floor. It barely shows. The sobriety chip in the inspect view now has the same surfaces as on the floor.
- The capture holds the clock at each second now, and `tests/compare_shots.gd` writes a `.diff.png` for a failed shot. Checked against a worktree of the last commit with only that fix: two sets of baselines match each other and the after set (0 of 12). One after run moved the Businessman to the other end of his round at T+200, so that's noise from him, not the materials; it's on [[A quality audit]].
- Checked: the headless check is clean and both tests pass.
- Still applied on load: the presets' lamp values (`_set_lamps()`), so the editor shows the lamps at their base energy. That goes with the lights becoming nodes in [[Every room a scene]].
