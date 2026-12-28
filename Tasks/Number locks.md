---
type: task
tags: [task]
---

# Number locks

Story 3.1 in [[The whole game in greybox]] (S, shared). One lock with settings, for the Businessman's briefcase ([[The briefcase]]) and the Elder's chest ([[The scarf lock]]).

**Done when** the same lock can be four digits with a slash and unlimited tries, or one try a loop.

## Notes

### As built (under review)

- Clicking a locked thing brings its dials up close, with the clock held. Each dial has an arrow over and under it, and "Open" tries the number.
- Settings: how many digits, where the slash goes, the numbers that open it, and how many tries a loop. With a limit, the last wrong number jams it for the rest of the loop.
- The dials start each loop on noughts, and stay where the player left them within it.

### Claude's calls, to check

- The number is tried with a button, not by itself when the dials are right. Otherwise the one try on the Elder's chest couldn't work.
