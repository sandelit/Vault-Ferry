---
type: task
tags: [task]
---

# The audit's small fixes

The small items [[A quality audit]] found, done in one pass. Each is small; together they take out repeated code, leftovers and two traps.

- [x] **4.** One constants script for the collision layers (solid 1, floor 2, player 4, interact 8, click occluder 16), used by `player.gd`, `soul.gd`, `interactable.gd`, `spill.gd`, `ferry_import.gd` and the toilet door's blocker, and the five layers named in `project.godot`. It must use no autoload, so the tests can name it.
- [x] **6.** `room_visibility.gd`: the doorway blend maths in one function, and the darkening in one place (`_darken()` and `_apply_hides()`).
- [x] **7.** Public helpers on `Soul` for what the Businessman and Smoker scripts take from its private members: the entry before a second, a path between places, forgetting a place. The Smoker's three "lean for the rest of the loop" become one function.
- [x] **9.** `LoopManager.held`, `player.engaged` and `LoopManager.fast` track who holds them, so one holder letting go doesn't release another.
- [x] **10.** The stale "the GLB's rooms come before Cast" comments in `businessman.gd` and `smoker.gd`.
- [x] **11.** Drop `ToiletDoor.changed` and `LookPreset.display_name`.
- [x] **12.** `player.gd` asks whether the navmesh is ready the way `Soul._nav_ready()` does: one shared function, not three `map_get_iteration_id` checks.
- [x] **13.** Drop the player's WASD movement.
- [x] **16.** The room and spawn label moves out of `ship.gd`'s `_process()` into the F1 overlay.
- [x] **17.** The Elder's knitting from the loop second, not frame time.
- [x] **20.** `Room.mode` an enum instead of a string, and the dialogue parser reports a missing `]`.

**Done when** each item is ticked, the headless check is clean, both tests pass, a look capture before and after matches (except the Elder's hands), and the READMEs and script headers say what changed.

## Notes

Done 14 Dec 2026, Claude, while Thomas was away. Headless check clean, both tests pass, the look capture matches.

- **4.** `ship/layers.gd`, `class_name Layers` (`Layers.SOLID`, `FLOOR`, `PLAYER`, `INTERACT`, `CLICK_OCCLUDER`), no autoload. The five layers are named in `project.godot` (`solid`, `floor`, `player`, `interact`, `click_occluder`). The `.tscn` files still store numbers, as Godot does.
- **6.** `_doorway_at()` finds the doorway a point is in and `_across()` how far across it, used by all four places that had the loop. `_fade()` is the one place anything darkens; the hidden nodes pass it how far they're `shown`. (There was no `_darken()` left; [[Fade by transparency]] had renamed it.)
- **7.** `Soul.entry_before(t)`, `path_between(a, b)`, `forget_place(name)`; the Smoker's `_lean_from(t)`.
- **9.** `LoopManager.hold(by, on)` and `speed_up(by, on)`, `player.engage(by, on)`; `held`, `fast` and `engaged` are read-only and true while anyone holds them. The F key toggles only its own ×10. A new loop, a jump and a death clear them. The chain test has a new line: putting the inspect view away mid-talk keeps the talk's hold.
- **12.** `Ship.navmesh_ready(map)` (`ship.gd` now has `class_name Ship`), used by the player and the souls.
- **16.** `Ship.describe()` gives the F1 overlay the room, the rooms that show and the spawn keys; the Hud's `Label` is gone. The overlay now also shows what the player holds, as its header already claimed.
- **17.** The bob is a sine of `LoopManager.time`, so it runs ×10 with the clock and stands still with it.
- **20.** `Room.Mode { ISOLATED, OPEN, GRADIENT }`; the four room scenes that weren't isolated store 1 or 2.
- **Also:** the look capture now stops the Hud as well as hiding it. The baseline capture had the lifeboat lit up as hovered, because the mouse happened to be over it in the window, and that was the one shot that differed.
- **For Thomas:** the editor was open with `ship.tscn` and the room scenes when this was done. Restart it without saving, or its open copies can overwrite the new scenes and `project.godot` (the editor doesn't reread `project.godot`).
