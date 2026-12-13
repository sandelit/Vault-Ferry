---
type: task
tags: [task]
---

# A quality audit

After the restructure, go through `ferry/` area by area (architecture, consistency, dead code, typing, file and function size, naming) and write up the findings here for Thomas to pick from. Nothing is fixed without his pick. The things noticed during the migration and left alone go on the list too.

**Done when** the findings are written up and Thomas has picked what gets fixed.

## Notes

- **The Businessman isn't a function of the second.** With the clock held at T+200 the look capture found him at one end of his round in one run and the other end in the next (two runs out of eight). Suspect: souls cache their paths as soon as the map has any navmesh, before or after the chairs' footprints are baked in on the first load, or from the previous scene's map after a reload. Would also make the tests and jumps flaky.
- **Lamps carry a `flicker` flag nothing reads** (from the light markers, now on the toilet's `Light` too). Either make lamps flicker or drop it.
