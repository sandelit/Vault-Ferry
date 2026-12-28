---
type: task
tags: [task]
---

# Storm or calm

Story 2.3 in [[The whole game in greybox]] (M, shared). The Deckhand turns the weather up at T+120, if nobody can see him. The weather and the leaning follow what he did, not only the second.

**Done when** being in sight gives a calm loop, hiding gives a storm, and a jump to any second gets it right.

## Notes

### As built (under review)

- **Unseen:** at T+120 he opens the panel (the plate comes off, the clock shows), and a few seconds later the weather is turned up. From there the loop is exactly as it was before this story.
- **Seen:** he leaves the panel shut, looks at the player for a moment and walks on. Being seen after he's opened it but before he's turned it up works too.
- **In sight** means on the car deck with nothing solid between them. The cargo pile hides the player.
- **Without his screwdriver** he can't open it, so the loop stays calm.
- **A calm loop:** the look stops getting worse at T+120, and in the final minute the ship doesn't lean, no cups slide and there's no alarm. It still sinks at T+400 until [[The fake ending]] is built.
- **Jumps:** a jump to after the visit keeps what happened, a jump to before it undoes it. A debug jump past it counts as nobody having seen him.

### Claude's calls, to check

- If he sees the player he looks at them for three seconds. That was only an idea in [[The Deckhand]]; without it, the player can't tell why he left.
- On a calm loop the look stays where it is at T+120. It doesn't get brighter.
- The Groomsman sleeps through a calm loop's end, as no alarm goes off.
