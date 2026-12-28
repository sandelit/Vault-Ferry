---
type: task
tags: [task]
---

# Start at any act

Story 2.1 in [[The whole game in greybox]] (S, for us). Buttons in the debug panel that start the game at any act, with the facts, flags, loop count and lost-and-found box a player has by then.

**Done when** any act can be started with one click.

## Notes

### As built (under review)

- F2, "Start at act 1 2 3 4 5" at the top. The loop starts over at T+0.
- It replaces your save, as ticking a flag there already does.
- What each act starts with is one list, `globals/acts.gd`. Every story that adds a flag or fact adds it there too.
- The loop counts (0, 8, 15, 23, 29) are the rough ones from [[GDD#Narrative arc]].
