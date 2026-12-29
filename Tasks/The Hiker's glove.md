---
type: task
tags: [task]
---

# The Hiker's glove

Story 2.5 in [[The whole game in greybox]] (M). Build [[The tickets]]: the motorhome's slip and clock, the player's own ticket, and the glove that stays with the Hiker.

**Done when** the Hiker still has his glove next loop.

## Notes

### As built (under review)

- **The motorhome.** A boarding slip and a clock in the cab window on its left side. Both open up close and say 04:10.
- **The player's ticket** is always first in the inventory strip. It opens up close and says 06:40. It can be shown to people but not given away or thrown into the sea.
- **The Hiker** sits on a bench on the lounge roof with one yellow glove on. Without the other one he only says he's too cold to talk.
- **The glove** is in the lost-and-found box at the start of every loop until he gets it back. Given it, he tells about his watch (14:20) and shows his ticket, which has no time on it.
- `glove_returned` keeps the glove on him in every loop after. His model is the same as before, with a red shape on each hand for the gloves.
- Conversations can now set a world flag, not only a fact.

### Claude's calls, to check

- He sits on the roof, as his notes say, not in the lounge booth where he was. He still has a mug and no map.
- If the player takes the glove and doesn't give it to him, it's back in the box next loop.
- He says there's no time on his ticket without the player reading it up close.
