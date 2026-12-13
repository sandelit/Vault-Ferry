---
type: task
tags: [task]
---

# The audit's small fixes

The small items [[A quality audit]] found, done in one pass. Each is small; together they take out repeated code, leftovers and two traps.

- [ ] **4.** One constants script for the collision layers (solid 1, floor 2, player 4, interact 8, click occluder 16), used by `player.gd`, `soul.gd`, `interactable.gd`, `spill.gd`, `ferry_import.gd` and the toilet door's blocker, and the five layers named in `project.godot`. It must use no autoload, so the tests can name it.
- [ ] **6.** `room_visibility.gd`: the doorway blend maths in one function, and the darkening in one place (`_darken()` and `_apply_hides()`).
- [ ] **7.** Public helpers on `Soul` for what the Businessman and Smoker scripts take from its private members: the entry before a second, a path between places, forgetting a place. The Smoker's three "lean for the rest of the loop" become one function.
- [ ] **9.** `LoopManager.held`, `player.engaged` and `LoopManager.fast` track who holds them, so one holder letting go doesn't release another.
- [ ] **10.** The stale "the GLB's rooms come before Cast" comments in `businessman.gd` and `smoker.gd`.
- [ ] **11.** Drop `ToiletDoor.changed` and `LookPreset.display_name`.
- [ ] **12.** `player.gd` asks whether the navmesh is ready the way `Soul._nav_ready()` does: one shared function, not three `map_get_iteration_id` checks.
- [ ] **13.** Drop the player's WASD movement.
- [ ] **16.** The room and spawn label moves out of `ship.gd`'s `_process()` into the F1 overlay.
- [ ] **17.** The Elder's knitting from the loop second, not frame time.
- [ ] **20.** `Room.mode` an enum instead of a string, and the dialogue parser reports a missing `]`.

**Done when** each item is ticked, the headless check is clean, both tests pass, a look capture before and after matches (except the Elder's hands), and the READMEs and script headers say what changed.

## Notes
