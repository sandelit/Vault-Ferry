---
type: task
tags: [task]
---

# Teaching the first loop

Split from [[Saving and the menus]]. How a new player learns to click, walk, talk and that dying resets the loop, without a tutorial screen.

- **The first click.** On the very first waking of a new game, the player stays in the seat until they click. The click stands them up and walks them there. Nothing else tells them what to do; hovering already names things and shows what a click does.
- **The clock runs while they sit.** A player who never clicks sees the shooting from the table.
- **The reset teaches itself.** The shot ends the loop at ~T+300 whatever they do, and they wake to the same song at the same table ([[The wake-up song]]).
- From the second loop on they get up by themselves, as in [[Wake at your table]].

**Done when** a new player's first click stands them up and walks them there, a player who never clicks still sees the shot, and both tests cover the seat holding through the first loop.

## Notes

- This changes one thing in [[Wake at your table]]: there, waking 1 takes no clicks until the player is up. Now the first loop of a new game waits for one. A later first waking (after drinking the coffee) still gets up by itself.

### As built (under review)

- The first loop of a new game (`loop_count` 0): the player stays seated until the first click, at any second, which gets them up at once and walks them there. Hovering names things and shows the cursors meanwhile.
- The camera still pulls out over the first 8 s. A click before that lets it out quicker.
- Quitting in the first loop and pressing Continue is still the first loop, so it waits again.
- Tests: the empty-loop test sits through to the shot at T+300 without a click; the chain test makes the first click.
- There's no song yet ([[The wake-up song]] is parked).
