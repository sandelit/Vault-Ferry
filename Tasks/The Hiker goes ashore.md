---
type: task
tags: [task]
---

# The Hiker goes ashore

Story 4.5 in [[The whole game in greybox]] (M). Build [[Off at the quay]].

**Done when** the Hiker is gone for good, and every loop after starts in silence.

## Notes

### As built (under review)

- In the queue at the quay the Hiker talks to the player, once they've met their brother (`brother_woke`). Before that he doesn't look up either.
- He tells the story of the car himself. The answer is "He lived."
- He finds there's no time on his ticket and walks to the Deckhand, who turns it over. The boom goes up, he walks off, and it comes down again. The player still can't pass.
- From then on he isn't aboard or in the queue (`hiker_gone`, now in use).

### Claude's calls, to check

- He's told in the queue, not on the roof, and he tells the car story again there, so a player who never asked him can still help him.
- The player has to have met their brother awake first. Nothing else is needed.
- There's no wake-up song in the game yet, so the silence can't be heard as a change. When the song comes, it should only play while `hiker_gone` isn't set.
- A new line for the Deckhand: "There's no time on it. Off you go, then."
