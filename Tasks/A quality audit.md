---
type: task
tags: [task]
---

# A quality audit

After the restructure, go through `ferry/` area by area (architecture, consistency, dead code, typing, file and function size, naming) and write up the findings here for Thomas to pick from. Nothing is fixed without his pick. The things noticed during the migration and left alone go on the list too.

**Done when** the findings are written up and Thomas has picked what gets fixed.

Picked (13 Dec 2026): [[The audit's small fixes]], [[Typed lookups and records]], [[Split the two big scripts]]. Items 3, 5, 18 and 19 are under Open, to discuss before they become tasks.

## Findings

The baseline was clean when audited: the headless check printed nothing, and both tests passed. The rules (one writer per value, everything a function of the loop second) hold. Sizes: **S** a small change, **M** a session's work.

**Typing**
1. The player, room visibility and Afloat have no `class_name`, so they're reached untyped, and a typo shows up only at runtime. The horn and the kiosk find Afloat by walking up the tree asking `"sinking_start" in node`. There are about 30 `get_first_node_in_group` lookups, three of them for room visibility in `player.gd` alone. **M** → [[Typed lookups and records]]
2. Records are bare arrays and dictionaries: room visibility's `[copy, albedo, specular, emission, transparency]` (its comment lists four of the five), its cast records, the cutaway's walls, `Soul._pose()`'s dictionary, the dialogue's statements. **M** → [[Typed lookups and records]]
3. `Interactable` and `Railing` share an unwritten interface (`label_text`, `actions`, `act`, `spot`, `accepts`, `use_item`, `highlight_meshes`), checked with `has_method`. **S–M**, open.

**Repeated code**
4. The collision layer numbers are written in six files, and none of the layers is named in `project.godot`. **S** → [[The audit's small fixes]]
5. `ShipDoor` and `ToiletDoor` each have their own leaf swing, fade point and `PLAYER_RADIUS`. **M**, open.
6. Room visibility repeats the doorway blend maths and the darkening. **S** → [[The audit's small fixes]]
7. The Businessman and Smoker scripts reach into `Soul`'s private members (`_plan`, `_spots`, `_path`, `_spot`); both copy the "entry before this one" lookup, and the Smoker writes "give up and lean for the rest of the loop" three times. **S** → [[The audit's small fixes]]
8. The labels' style is built in code in three places (no project Theme), and `DRAG` is in two scripts. **S**, left until there's UI art.

**One value, two writers**
9. `LoopManager.held` and `player.engaged` are bools set by both the dialogue and the inspect view, so closing one would release the other's hold. `LoopManager.fast` is shared by the F key and the railing lean. **S** → [[The audit's small fixes]]

**Stale or dead**
10. Comments pointing at what's gone. [[Docs a person can read]] fixed most of them; the Businessman and Smoker scripts still say "the GLB's rooms come before Cast". **S** → [[The audit's small fixes]]
11. `ToiletDoor.changed` is never connected, and `LookPreset.display_name` is only read on the look-test branch. **S** → [[The audit's small fixes]]
12. The weak navmesh check in `player.gd` (in Notes below). **S** → [[The audit's small fixes]]
13. The player's WASD movement: Thomas drops it. **S** → [[The audit's small fixes]]

**Size and shape**
14. `player.gd` (414 lines) does five jobs: turning a click into a target (five ways), following the path, the menu, lean and jump, and the held items. **M** → [[Split the two big scripts]]
15. `room_visibility.gd` (375 lines) has a `_ready()` of about 60 lines. `Room.holds()` scans its shapes again on every call, and it's called for every soul every frame. **M** → [[Split the two big scripts]]
16. `ship.gd` builds the room and spawn label every frame in the game scene; it belongs in the F1 overlay. **S** → [[The audit's small fixes]]

**The rules**
17. The Elder's knitting runs on frame time, not the loop second, so it moves while the look capture holds the clock. **S** → [[The audit's small fixes]]
18. Setup depends on node order: the toilet door before the cast, the look rig before Visibility, things that fade where they stand joining their group before Visibility's `_ready()`. **M**, open.

**Content in code**
19. `Inventory.ITEMS` holds the items' names, lines and model paths in a script, and some strings are hard-coded ("Overboard.", the Groomsman's labels), against content living in scenes. **M**, open; it can wait until there are more items.
20. `Room.mode` is compared as a string, and the dialogue parser says nothing about a missing `]`. **S** → [[The audit's small fixes]]

## Open

- **3.** Should `Railing` extend `Interactable`, or should both share a small base?
- **5.** Should the toilet door be a `ShipDoor` with its lock, state and blocker added?
- **18.** Should room visibility take registrations, or set itself up a frame late, instead of relying on node order?
- **19.** Should items be `.tres` resources beside their props, and when?

## Notes

- **The Businessman isn't a function of the second.** With the clock held at T+200 the look capture found him at one end of his round in one run and the other end in the next (two runs out of eight). Suspect: souls cache their paths as soon as the map has any navmesh, before or after the chairs' footprints are baked in on the first load, or from the previous scene's map after a reload. Would also make the tests and jumps flaky.
  - **Fixed** in [[Every room a scene]]: a soul now waits until the map has a navmesh in it (`Soul._nav_ready()`), and the navmesh is baked in the editor, so there's no first-load bake any more.
- **`player.gd` asks whether the navmesh is ready the old, weak way** (`map_get_iteration_id`, in three places, for clicks in the first frames after a reload): the same mistake the souls had. Probably harmless, as nobody clicks that fast, but it should ask what `Soul._nav_ready()` asks.
- **Lamps carry a `flicker` flag nothing reads** (from the light markers, now on the toilet's `Light` too). Either make lamps flicker or drop it.
  - **Dropped** in [[Every room a scene]], with the lights' `kind`, when the lamp values went into the lights. The flickering ones were the toilet's light and the car deck's third tube light (`TubeLight03`), if lamps ever flicker.
