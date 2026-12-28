---
type: task
tags: [task]
---

# The newspaper chain

Story 1.3 in [[The whole game in greybox]] (M). Build [[The newspaper]]: the player can work out that the dead man was the Smoker's husband. After [[Any item works everywhere]] and [[Papers I can read]].

- The paper on a lounge table.
- The Businessman's call, which stops at the same word every time, and asking him his name.
- Showing the paper to the Smoker.

**Done when** both ways of tying the Businessman to the article work, and she says who it was.

## Notes

### As built (under review)

- The paper is on the round table where the folded one already lay. Taking it opens it and sets `newspaper_read`.
- **The call:** the Businessman says the quote up to "they were not..." at T+12 and every 20 seconds after, while he's pacing. The times are on his root node.
- **His name:** asked, he says "Torben Krag. Regional director, Haugmark." If the player has read the paper, they notice it's the same name.
- **The Smoker:** shown the paper, she says "That was my husband." It's now the only thing that sets `smoker_opened_up`. Talking to her no longer does.
- Her lines and his are placeholders, with what isn't written yet in [brackets].
- The torn piece isn't in the game. It belongs to [[The briefcase]].
