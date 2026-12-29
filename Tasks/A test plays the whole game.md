---
type: task
tags: [task]
---

# A test plays the whole game

Story 6.1 in [[The whole game in greybox]] (M, for us). From New game to the credits, with nothing set by hand: the test clicks, drags, picks what to say and walks everywhere, as a player would. It takes six loops, and about three minutes

**Done when** one run gets to the credits.

## Notes

### As built (under review)

- It runs with the other tests: `tests/whole_game.gd`.
- **Loop 1:** the plant, the paper, who the Businessman is, the Hiker's glove, the shot.
- **Loop 2:** the horn, the gun out of her jacket, into the sea.
- **Loop 3:** the mirror and the menu board, the motorhome, a calm crossing and the docking.
- **Loop 4:** the speech and the brother, the briefcase, the photo, telling her, and the panel with the watch in it.
- **Loop 5:** the chest, the key, the quay, the Hiker and the pot, then the whole silent morning and the last sinking.
- **Loop 6:** the last loop, the jump and the credits.
- It found one thing, now fixed: at ×10 the player could stop dead on the stairs to the roof. A snag there no longer ends the walk.

### Claude's calls, to check

- Six loops is what somebody needs who knows it all. It says nothing about how long a real player takes.
- **The screwdriver:** held as the ship goes down, it's in the box the next loop, so the Deckhand can't start the storm. The player then has to start it at the panel, or the last sinking can't happen. It follows from the rules, but a player may not see why.
