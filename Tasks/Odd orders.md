---
type: task
tags: [task]
---

# Odd orders

Story 6.2 in [[The whole game in greybox]] (M, for us). What a player might do out of turn, played by a test the way a player would, on to where the game goes on from there

**Done when** none of it is a dead end.

## Notes

### As built (under review)

- None of them is a dead end. Nothing in the game had to change.
- **Never getting rid of the gun, and never docking:** on the silent morning the warnings make Karin put the gun down herself, and the last sinking comes.
- **The Hiker sent home first,** his glove never given back: the Kiosk Worker keeps the pot until Karin's been told. Then the player goes back to the quay for it.
- **Everything in the lost-and-found box at once,** all sixteen things: the silent morning still works out of the box, with the storm started by hand.
- **The silent morning backwards:** Henrik, then Karin the loop after, then the brother.
- **Calm loop after calm loop,** because the screwdriver is in the box: taking it out is enough. The ship docks, the Deckhand has it back the next loop, and there's a storm again.
- The tests: `tests/odd_orders.gd`.

### Claude's calls, to check

- **Henrik can't come first while Karin still has the gun.** She shoots at T+300, and his moment is at T+340. It isn't a dead end, only an order.
- If the Hiker goes home without his glove, it stays in the box for good.
