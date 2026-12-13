---
type: task
tags: [task]
---

# A quality audit

After the restructure, go through `ferry/` area by area (architecture, consistency, dead code, typing, file and function size, naming) and write up the findings here for Thomas to pick from. Nothing is fixed without his pick. The things noticed during the migration and left alone go on the list too.

**Done when** the findings are written up and Thomas has picked what gets fixed.

## Notes

- **The Businessman isn't a function of the second.** With the clock held at T+200 the look capture found him at one end of his round in one run and the other end in the next (two runs out of eight). Suspect: souls cache their paths as soon as the map has any navmesh, before or after the chairs' footprints are baked in on the first load, or from the previous scene's map after a reload. Would also make the tests and jumps flaky.
  - **Fixed** in [[Every room a scene]]: a soul now waits until the map has a navmesh in it (`Soul._nav_ready()`), and the navmesh is baked in the editor, so there's no first-load bake any more.
- **`player.gd` asks whether the navmesh is ready the old, weak way** (`map_get_iteration_id`, in three places, for clicks in the first frames after a reload): the same mistake the souls had. Probably harmless, as nobody clicks that fast, but it should ask what `Soul._nav_ready()` asks.
- **Lamps carry a `flicker` flag nothing reads** (from the light markers, now on the toilet's `Light` too). Either make lamps flicker or drop it.
  - **Dropped** in [[Every room a scene]], with the lights' `kind`, when the lamp values went into the lights. The flickering ones were the toilet's light and the car deck's third tube light (`TubeLight03`), if lamps ever flicker.
