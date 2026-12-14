---
type: task
tags: [task]
---

# Saving and the menus

What a released game needs that no design note asks for. There is no saving yet: the facts, world flags and `loop_count` live only in `GameState`. Decided with Thomas: the reset is the save point. How the first loop teaches clicking and the reset is its own card, [[Teaching the first loop]].

- [ ] **Saving.** `GameState` writes the facts, world flags and `loop_count` to one slot in `user://` whenever one changes (once per frame at most), with a format version. Nothing from inside a loop is saved: loading starts a fresh loop at T+0. A name on disk that's no longer in the registry is dropped with a warning, not an error, so renaming a fact can't brick a save.
- [ ] **The main menu**, over the ship at dawn: the ship scene behind it with the clock held at T+0. Continue (only when there's a save), New game (asks before wiping the save), Settings, Quit. Starting lets go of the clock; there's no second scene load.
- [ ] **The pause menu** on Esc: Resume, Settings, Quit to the main menu, Quit. It holds the clock (`LoopManager.hold()`) while open. Check first what Esc does now and move that if needed.
- [ ] **Settings**, saved apart from the game in `user://` and applied at startup: master, music and effects volume (three audio buses, so Thomas's sounds have somewhere to go), windowed, fullscreen or borderless, the window size, vsync.
- [ ] **Debug keys only in debug builds** (`OS.is_debug_build()`), so an exported game has no F1, F or number keys.
- [ ] **A test**, `tests/save.gd`: set facts and flags, save to a temporary path, clear, load, compare; and a save with an unknown name loads the rest. It mustn't touch the real save.

The menus are a new top-level folder, `ferry/menu/`, with its own colour in `project.godot`'s `[file_customization]` and a README. They look plain for now: text in the palette over the ship, no art pass.

**Done when** quitting mid-game and starting again picks up with the same facts, flags and loop count, from the main menu; the settings stick; the headless check, all three tests and a look capture (the menu hidden) pass; and the READMEs, `Tech notes.md` (the save format) and the GDD's What persists say how it works.

## Notes
