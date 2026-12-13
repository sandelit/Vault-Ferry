---
type: task
tags: [task]
---

# Saving and the menus

What a released game needs that no design note asks for. As far as the code shows there is no saving yet: the facts, world flags and `loop_count` live only in `GameState`.

- Save and load what persists between loops, so quitting and coming back keeps the player's progress.
- A main menu (continue, new game, quit) and settings (volume, resolution, fullscreen).
- How the first loop teaches clicking and the reset.

**Done when** quitting mid-game and starting again picks up with the same facts and flags, from a menu.

## Notes
