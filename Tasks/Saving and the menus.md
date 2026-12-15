---
type: task
tags: [task]
---

# Saving and the menus

What a released game needs that no design note asks for. There is no saving yet: the facts, world flags and `loop_count` live only in `GameState`. Decided with Thomas: the reset is the save point. How the first loop teaches clicking and the reset is its own card, [[Teaching the first loop]].

- [x] **Saving.** `GameState` writes the facts, world flags and `loop_count` to one slot in `user://` whenever one changes (once per frame at most), with a format version. Nothing from inside a loop is saved: loading starts a fresh loop at T+0. A name on disk that's no longer in the registry is dropped with a warning, not an error, so renaming a fact can't brick a save.
- [x] **The main menu**, over the ship at dawn: the ship scene behind it with the clock held at T+0. Continue (only when there's a save), New game (asks before wiping the save), Settings, Quit. Starting lets go of the clock; there's no second scene load.
- [x] **The pause menu** on Esc: Resume, Settings, Quit to the main menu, Quit. It holds the clock (`LoopManager.hold()`) while open. Check first what Esc does now and move that if needed.
- [x] **Settings**, saved apart from the game in `user://` and applied at startup: master, music and effects volume (three audio buses, so Thomas's sounds have somewhere to go), windowed, fullscreen or borderless, the window size, vsync.
- [x] **Debug keys only in debug builds** (`OS.is_debug_build()`), so an exported game has no F1, F or number keys.
- [x] **A test**, `tests/save.gd`: set facts and flags, save to a temporary path, clear, load, compare; and a save with an unknown name loads the rest. It mustn't touch the real save.

The menus are a new top-level folder, `ferry/menu/`, with its own colour in `project.godot`'s `[file_customization]` and a README. They look plain for now: text in the palette over the ship, no art pass.

**Done when** quitting mid-game and starting again picks up with the same facts, flags and loop count, from the main menu; the settings stick; the headless check, all three tests and a look capture (the menu hidden) pass; and the READMEs, `Tech notes.md` (the save format) and the GDD's What persists say how it works.

## Notes

- The menu is a node in the ship scene (`menu/menu.tscn`, last child), not an autoload: it remembers across the reload whether the main menu has been left with a static var, as `ship.gd` keeps the player's spot across a jump.
- New game over a save reloads the ship once (`LoopManager.restart()`): the ship behind the main menu was built from the save's world flags. Continue, and New game with no save, start with no load.
- The pause menu pauses the tree as well as holding the clock: the player's walk isn't on the clock, so holding alone left them walking under the menu.
- "Is this the game" is `GameState.is_game`: false under a test (`--script`) and the look capture, which then neither read nor write the save nor open the main menu.
- P (the look's screenshot) is debug-only too, with 1–9 and the debug keys.
- `menu/` is pink, like `interaction/`: all nine folder colours were taken.
- Not tried by hand: switching to borderless or fullscreen, and the window size (they'd have moved the desktop's windows). Tried: the main menu with and without a save, New game's question, the pause menu, Quit to the main menu, Quit, a volume kept across a restart, the loop count kept across a quit.
