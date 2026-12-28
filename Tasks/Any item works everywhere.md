---
type: task
tags: [task]
---

# Any item works everywhere

Story 1.1 in [[The whole game in greybox]] (M, shared: later puzzles use it too). Whatever the player picks up, they can look at, show to someone, give away or lose to the sea.

- Each item in its own file, not in `Inventory.ITEMS`.
- The lost-and-found box holds anything, not three slots.
- Dragging an item onto a person means show or give.

**Done when** a new item needs no new code to be picked up, looked at, shown, given away, thrown overboard and found in the box.

## Notes

### As built (under review)

- **An item is one file** in `ferry/props/items/` (`cup.tres`, `gun.tres`, `sobriety_chip.tres`): its name, line, model, whether it comes up close like the coin, and how it lies in the lost-and-found box. How to add one is in `ferry/interaction/README.md`, under Items.
- **The lost-and-found box holds anything.** It lays out whatever is in it: one row for up to three things, two for more. Something too big is made smaller to fit.
- **Show or give:** dragging an item onto a soul starts a conversation if their `dialogue.txt` answers it. `== show newspaper` leaves it with the player, `== give cup` hands it over, and a plain `== show` answers anything else. No such lines are written yet: with none, the player says it won't do anything, as before.
- The Businessman still takes his coffee without stopping to talk.
- Tests: `tests/items.gd` takes a made-up item, one file and no code, through all of it, and fills the box with every item at once.
