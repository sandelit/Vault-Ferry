---
type: task
tags: [task]
---

# The pocket watch

Story 4.2 in [[The whole game in greybox]] (L). The debug jump, as a thing in the hand with a spring. The rules are in [[Deckhand's panel#The watch]].

**Done when** I can steal the warnings, roll back and still have them, with only one set aboard.

## Notes

### As built (under review)

- It hangs in the Deckhand's panel. Taken out, it opens up close, and again whenever its slot in the inventory is clicked.
- **The face** shows the time: 6:40 at T+0. **The dial** round it shows the spring left, red when it's low, with a mark for every 100 seconds.
- **The crown:** arrows or the mouse wheel, one second a tick, faster if held. Every tick costs a second of spring. Letting go of it is the jump.
- The player keeps their spot and everything they hold. Those things aren't where they started, so there's only one of each. The rest of the ship starts over at the earlier second.
- **An empty spring** ends the loop on the spot: everything stops and goes pale, and the next loop the watch is back in the panel.
- **With the winding key** the player can wind it: eight seconds of the loop for three minutes of spring, for as long as the button is held. It holds ten minutes at most.
- Held as the ship sinks, the watch is in the lost-and-found box next loop, like everything else.

### Claude's calls, to check

- Rolled back, people forget what they did this loop, because the ship starts over: the Groomsman is asleep again, and a gun the Smoker had put down is back in her pocket.
- Rolling forward past T+300 with the gun still in her pocket means she shoots at once.
- A winding takes eight seconds, and the spring holds ten minutes at most.
- Letting go of the crown is what makes the jump. The clock stands still while it's being turned.
