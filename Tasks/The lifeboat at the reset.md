---
type: task
tags: [task]
---

# The lifeboat at the reset

As the loop ends, a lifeboat that left the ship shows at the edge of the screen. Thomas's version: if the boat was launched, you see it in the corner before the loop resets. A design pass first: what sets it off and when it shows aren't settled.

Henrik takes the lifeboat at ~T+380 ([[Captain Henrik]]); the player can't launch it yet ([[Lounge roof]]).

**Done when** when and why the boat shows is decided with Thomas and in the notes, and it's built and in both tests.

## Notes

- Open: whose launch it shows (Henrik's at ~T+380, the player's, or either), and whether it's in the last seconds of the loop or the first of the next.
- Launching it empty keeps Henrik at the wheel for that loop only; the boat is back next loop ([[The fake ending]]). So `lifeboat_launched_empty` stops being a world flag.
- The other half of the old idea, taking the boat back to the ship at T+0 to see someone jump, is left out of the game.
