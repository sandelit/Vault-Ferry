---
type: task
tags: [task]
---

# The empty cup

A cup sits on the player's table every loop: empty on a first waking, full on every loop after. The player can drink the coffee ([[The Kiosk Worker#The kiosk coffee (Lethe)|Café con Lethe]]). Drinking it makes the next loop a first waking again, empty cup and all. Never commented on: once the player learns that whoever drinks forgets everything before it, the empty cup says why they remembered nothing on loop one, and the full one says why they remember now. After [[Wake at your table]] (its counter decides the cup).

- The cup on the player's table is empty while `loops_since_coffee` is 1, full from 2 on. Hovering names it "Empty cup" or "Coffee".
- Everyone else has a cup too, already empty or half drunk at T+0: the Kiosk Worker has poured before the player wakes.
- The cup on the kiosk counter stays. A cup is a cup: the player can drink their own or the counter's, and either one sends the [[The Businessman|Businessman]] to the toilet. Each cup is drunk or handed to him, not both in a loop.
- Taking it is taking it, as now; drinking is using the held cup on the player.
- Drinking does nothing else this loop. The next loop starts with the counter back at 1.

**Done when** the cup is empty on a first waking and full after, the others have theirs, drinking brings the empty cup back next loop with the long waking, and both tests cover it.

## Notes

- Open, for a later pass: whether drinking does more than bring the cup back (see [[Ideas#Cast seeds|what else the coffee does]]).

### As built (under review)

- The cup is on the player's own table, empty on a first waking and full after. The others: the Groomsman's is empty, the Businessman's and the Elder's are half drunk, the Smoker's is empty on the deck by her feet.
- **Drinking** is dragging a held cup onto the player. The cup is gone for the loop, and the next loop has the long first waking and the empty cup. There's no drinking animation or sound yet.
- The player's cup and the counter's are two items, so losing one to the sea doesn't take the other away.
- Both tests cover it.
