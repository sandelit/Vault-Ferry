---
type: task
tags: [task]
---

# Henrik runs

Story 2.6 in [[The whole game in greybox]] (M). [[Captain Henrik]] flees in the lifeboat at ~T+380, unless something keeps him.

**Done when** both ways keep him, and the boat is back next loop.

## Notes

### As built (under review)

- **Henrik** is at the wheel all loop. His body is a stand-in: the player's, in a dark uniform and a white cap. Clicked, he has a placeholder line.
- **He runs** to the walkway, gets into the lifeboat and is lowered to the water, and the boat falls astern. Watching from nearby sets `henrik_takes_lifeboat_witnessed`.
- **The player on the bridge** keeps him at the wheel.
- **The lever** by the lifeboat now launches it empty, at any time in the loop. With no boat, he stays.
- The boat is back in its place every loop. `lifeboat_launched_empty` is out of the world flags.

### Claude's calls, to check

- The player has to stay on the bridge. If they leave after ~T+380, he runs then.
- If the empty boat goes while he's on his way to it, he turns round and goes back to the wheel.
