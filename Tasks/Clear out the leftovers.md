---
type: task
tags: [task]
---

# Clear out the leftovers

The warm-up for [[Tech notes#Content lives in scenes|moving content into scenes]]: take out what nothing uses, so the rest is easier to find.

- Delete `ferry/art_test/` and its shader globals in `project.godot` (`grunge_*`, `paint_*`). Git keeps it; its findings are already in [[Tech notes#Art test findings]]. Reword that section's first line, which says it is parked.
- Fix the Godot version in `../CLAUDE.md`: the project is on 4.8 now, not 4.7.
- A `.gitignore` for `*.blend1`, in place before any `.blend` moves into `ferry/`.
- `art/Ferry.user-1810.blend` and `art/Ferry.user-20261015.blend` are older than `art/Ferry.blend`. Compare their objects with it; if they hold nothing it lacks, delete them, otherwise tell Thomas what's in them.
- Drop `art_test` from `../CLAUDE.md`, and point [[The art test's look on the ship]] and [[Painterly shading and baked lighting]] at the commit before the deletion instead of `art_test/` (the painterly test lives only there).

**Done when** `art_test/` is gone, the headless check and both tests pass, and the two backups are dealt with.

## Notes

- `art_test/`, its folder colour and the whole `[shader_globals]` section are gone; `CLAUDE.md` no longer describes it (its look section still says where values came from). The parked cards and [[Tech notes#Art test findings]] point at `ferry/` commit `8cc0a5c`, the last with it.
- `CLAUDE.md` says 4.8 and drops the 4.6 binary, which is gone.
- `ferry/.gitignore` ignores `*.blend1`.
- Both backups deleted. `Ferry.user-1810.blend` was an early greybox; its hand-made parts are Thomas's original meshes, kept in the master's `Reference_old` and in `Ferry.pre-greybox.blend`. `Ferry.user-20261015.blend` was a mid-October greybox; its only hand-made parts were the four exhaust pipes, now the master's `Handmade` `Chimney_*_Pipe1/2` (480 vertices each in both).
- Added `ferry/tests/compare_shots.gd`, the "no visible change" check for the next cards: it compares two `--look-capture` sets, shrunk so the grain and the rain don't count. Two baselines differ by at most 0.03% of pixels; a shot fails above 0.2%. Swapping one shot for another second fails it at 15.7%.
- Checked: the headless check is clean, both tests pass, and the look capture after the deletion matches the one before (0 of 12 shots differ).
