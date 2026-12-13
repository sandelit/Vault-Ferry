---
type: task
tags: [task]
---

# Typed lookups and records

[[A quality audit]] items 1 and 2. The scripts reach the player, room visibility and Afloat untyped, and keep their records in bare arrays and dictionaries, so a misspelt member breaks only at runtime, in the one case that reaches it. Typed, the editor and the headless check catch it.

- [ ] `class_name` for the player (`Player`), room visibility (`RoomVisibility`) and Afloat (`Afloat`), each with a typed `of(node)` lookup like `Speech.of()`. The horn and the kiosk find Afloat that way instead of asking `"sinking_start" in node` up the tree.
- [ ] The untyped `get_first_node_in_group` lookups (about 30) go through those, or are typed where they stay.
- [ ] Small inner classes instead of positional arrays and dictionaries: room visibility's material, light, cast and hidden-node records, the cutaway's walls, `Soul._pose()`, the dialogue's statements.
- [ ] The tests stay untyped where a class uses an autoload (`Player` does): they're compiled before the autoloads exist.

**Done when** those lookups and records are typed, the headless check is clean, both tests pass, a look capture before and after matches, and the READMEs say what changed.

## Notes
