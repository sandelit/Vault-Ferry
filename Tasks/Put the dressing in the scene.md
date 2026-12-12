---
type: task
tags: [task]
---

# Put the dressing in the scene

The ship's dressing models are Blender GLBs, but `ship/dressing.gd` places them on `_ready()`, so the editor shows a bare ship. Do the placement at import (in `ferry_import.gd`, or a tool that writes them into `ship.tscn`) so the editor shows what the game shows.

**Done when** the editor shows the same dressed ship the game does.
