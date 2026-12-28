---
type: task
tags: [task]
---

# Papers I can read

Story 1.2 in [[The whole game in greybox]] (M, shared: the tickets, the warnings, the speech and the incident form use it later). The player can read a page up close, and the clock waits.

- The inspect view shows a page of text or a flat picture.

**Done when** the newspaper reads clearly: the hole, the date, the crossword clue.

## Notes

### As built (under review)

- Works like the coin: it opens when it's taken, and again when its slot is clicked. The page fills the screen, the clock waits, and a click puts it away.
- **A page is one scene** in `ferry/props/pages/`, named in its item's file. How to add one is in `ferry/interaction/README.md`, under Items.
- The newspaper's page has the hole, the date, the article, the crossword and its clue. The second photo is a grey box that says what it will show.
- It uses whatever Times-like font the computer has. The game needs a font of its own before it's given to anyone, or the page can look different on their computer.
