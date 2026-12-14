---
type: task
tags: [task]
---

# Typed lookups and records

[[A quality audit]] items 1 and 2. The scripts reach the player, room visibility and Afloat untyped, and keep their records in bare arrays and dictionaries, so a misspelt member breaks only at runtime, in the one case that reaches it. Typed, the editor and the headless check catch it.

- [x] `class_name` for the player (`Player`), room visibility (`RoomVisibility`) and Afloat (`Afloat`), each with a typed `of(node)` lookup like `Speech.of()`. The horn and the kiosk find Afloat that way instead of asking `"sinking_start" in node` up the tree.
- [x] The untyped `get_first_node_in_group` lookups (about 30) go through those, or are typed where they stay.
- [x] Small inner classes instead of positional arrays and dictionaries: room visibility's material, light, cast and hidden-node records, the cutaway's walls, `Soul._pose()`, the dialogue's statements.
- [x] The tests stay untyped where a class uses an autoload (`Player` does): they're compiled before the autoloads exist.

**Done when** those lookups and records are typed, the headless check is clean, both tests pass, a look capture before and after matches, and the READMEs say what changed.

## Notes

Done 14 Dec 2026, Claude, while Thomas was away. Headless check clean, both tests pass, the look capture matches (each script also parse-checked on its own).

- **Lookups.** `class_name` and `of(node)` for `Player`, `RoomVisibility` and `Afloat`, and the same for the other one-of-a-kind things found by group: `Horn`, `ToiletDoor`, `SobrietyChip`. Each joins its group in `_enter_tree()`, so `of()` works from any `_ready()`. `Afloat` joined a new group, `afloat`; the horn and the kiosk use `Afloat.of()`. `CameraRig` and `HoverLabel` got class names too, so the exports that hold them are typed. The `places` lookups stay as they were, cast `as Node3D`; the loops over `souls` and `player` name their type.
- **Typed exports and parameters.** Every `player` export and parameter is a `Player` (the Interactable's and the railing's `act()` and `use_item()`, the dialogue's `start()`, the inspect view's `open()`, the signals), every `visibility` a `RoomVisibility`. The look rig no longer reaches room visibility through `get()`/`set()` or the player through `call()`.
- **Records.** Room visibility: `Look` (a material copy and its own values; it holds what was `_set_look()`), `Lamp`, `Fader` (looks and lamps, with `fade()`), `Member` and `Hidden` built on it, `DoorBlend`. The cutaway: `Wall`, its mounted parts a typed dictionary. `Soul.Pose`. `Dialogue.Statement`, with a `Kind` enum. Also `Speech.Line`, not on the list but the same kind of record.
- **Left untyped:** the tests, as planned. `Room` still knows the player by its group, not `is Player`: `Player` uses an autoload, and `Room` doesn't, so the tests can still name it.
- The ferry and project READMEs say how it's done now: a Typing section and the `of()` lookups in the Groups table; the tests README lists the classes the tests mustn't name.
