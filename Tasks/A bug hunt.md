---
type: task
tags: [task]
---

# A bug hunt

Everything built in epics 2 to 5, read through again, and then played by a test that does things at random. Back to [[TODO]].

## Found and fixed

- **Turning the storm up when it was up already** made the weather jump back to calm and build again. Now it does nothing, and the button is greyed out.
- **Turning it down** cleared the sky in one frame. Now it takes twenty seconds, like turning it up late.
- **Turning it up in the final minute** threw the ship over at once. Now it starts to lean from that second, and the alarm comes a little after.
- **Rolling the watch back** to before the storm was turned down left it calm. Now the storm is back.
- **The Deckhand opened his panel without his screwdriver** if the player had started the storm before he came. Now he walks past.
- **Winding the watch past T+400 on a calm crossing** cut the docking off, and the ship sank at the quay. Now the watch goes away and she docks.
- **The Businessman, given a coffee just before the docking,** excused himself from the queue. Now he doesn't.

## Looked for and not found

- Nine rounds of random clicking, dragging, talking, winding and jumping overboard, about 1,700 things in all: never stuck, no script errors. The test is `tests/monkey.gd`.
- The warning in the log when a test ends is the car music still playing. It isn't a leak in the game.

## Claude's calls, for Thomas to check

- **Once the ship leans, the storm can't be turned down.** The button is greyed out.
- **There are two screwdrivers in the final minute:** the one on the lounge table while he mops, and the one sliding across the car deck. Take one and the other's gone. It's what [[Deckhand's panel]] says, so it's left alone, but one of them could go.
