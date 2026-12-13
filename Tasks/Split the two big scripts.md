---
type: task
tags: [task]
---

# Split the two big scripts

[[A quality audit]] items 14 and 15. `player.gd` (414 lines) and `room_visibility.gd` (375 lines) each do several jobs, which makes them hard to read and to change safely. Do it after [[Typed lookups and records]], which touches both.

- [ ] `player.gd`: turning a click into a target (a thing, the floor, the hull, the void, a point in the room) moves into its own script under `player/`, leaving the walking, the menu, lean and jump, and the held items.
- [ ] `room_visibility.gd`: `_ready()` broken into its parts (rooms, hidden nodes, the cast and the things that fade where they stand, the environment). Consider whether the cast's fading should be its own script.
- [ ] `Room.holds()` and `closest_point()` keep their shapes instead of finding them on every call.

**Done when** each script does one job and reads in one sitting, the headless check is clean, both tests pass, a look capture before and after matches, and the READMEs and headers say what changed.

## Notes
