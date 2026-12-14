---
type: task
tags: [task]
---

# The Elder notices

Two of the Elder's "they thought of that" lines ([[The Elder]]): she speaks as the player wakes, about how the last loop ended.

- [ ] **Jumping in the first ten seconds:** as the player wakes, she says "Well, that was quick." (placeholder until Thomas writes it).
- [ ] **Jumping again and again:** after five loops in a row ended by jumping overboard, she says "Again?" as the player wakes. A new counter, the loops in a row ended by a jump, in [[Flags & Facts]] first and in `GameState` beside `loop_count`, saved with them; any other death sets it to 0.
- [ ] **Speaking unprompted:** a way for a soul to say a line at the start of a loop, through `Speech` over her head, without the player clicking her. How the last loop ended (the death's reason and second) has to reach the new loop: `LoopManager` knows it at the death, `GameState` carries it across the reload.
- [ ] **Tests:** the chain test jumps in the first ten seconds and checks her line, and jumps five loops running and checks "Again?", and that a shot loop in between starts the count over.
- The Steam achievement waits for a Steam build: note it, don't build it.

**Done when** both lines play as the player wakes, the counter is registered and saved, and the Elder's and globals' READMEs say how.

## Notes

- After [[Saving and the menus]], so the counter is saved with the rest.
