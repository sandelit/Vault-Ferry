---
type: task
tags: [task]
---

# Split the two big scripts

[[A quality audit]] items 14 and 15. `player.gd` (414 lines) and `room_visibility.gd` (375 lines) each do several jobs, which makes them hard to read and to change safely. Do it after [[Typed lookups and records]], which touches both.

- [x] `player.gd`: turning a click into a target (a thing, the floor, the hull, the void, a point in the room) moves into its own script under `player/`, leaving the walking, the menu, lean and jump, and the held items.
- [x] `room_visibility.gd`: `_ready()` broken into its parts (rooms, hidden nodes, the cast and the things that fade where they stand, the environment). Consider whether the cast's fading should be its own script.
- [x] `Room.holds()` and `closest_point()` keep their shapes instead of finding them on every call.

**Done when** each script does one job and reads in one sitting, the headless check is clean, both tests pass, a look capture before and after matches, and the READMEs and headers say what changed.

## Notes

Done 14 Dec 2026, Claude, while Thomas was away. Headless check clean, both tests pass, the look capture matches.

- **`player.gd`** (410 → about 300 lines): turning a click into a target is `player/click.gd` (`Click`), a `Click` node under the Player in `player.tscn`. `Click.at(screen_pos)` gives a `Click.Target` (a point, or a thing and the point on it) or null; `thing_under()` is there too. The rules are numbered in its header. `hull_drop` and `railing_yield` moved to the `Click` node; the Player keeps the walking, arriving and chasing, the menu, lean and jump, `engage()` and what it holds. The chain test now clicks through the camera: on the Elder (her Hitbox) and on the floor beside the player (the point clicked).
- **`room_visibility.gd`**: `_ready()` is five calls: `_find_rooms()`, `_add_hidden()`, `_add_room_faders()`, `_add_cast()`, `_take_environment()`. The fading itself (the material copies, the lights, `Look`, `Lamp`, `fade()`) is `ship/fader.gd` (`Fader`), its own job; `Member` and `Hidden` extend it inside room visibility. It's still about 440 lines, a third of them comments.
- **The cast's fading stays in room visibility.** It needs the same doorway blend, `values` and see-through list each frame, and `value_of()` answers for both rooms and souls, so a separate script would have to run after this one every frame and reach into most of it. With `Fader` out, what's left is one job: what each room, soul and thing shows.
- **`Room`** finds its box shapes once, the first time they're asked for (`_box_shapes()`), not on every `holds()` and `closest_point()`. A box added while it runs isn't counted, which nothing does.
