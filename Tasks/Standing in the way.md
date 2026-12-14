---
type: task
tags: [task]
---

# Standing in the way

Build [[Smoker - the gun#Standing in the way]]: a player in the firing line when she's due to shoot hears "Move!", puts their hands up and steps aside, and she fires.

- [ ] **The corridor check** at the second she'd fire, from her stand point to her target, a set width (an export on the Smoker). A reaction on her act (`react()`), from the second she was due: her schedule doesn't change, and a jump lands in the right part of it.
- [ ] **"Move!"** over her head (`Speech`), the first thing she ever says to the player.
- [ ] **The player loses control for about two seconds:** hands up, then steps aside on their own to the nearest walkable point out of the corridor. Clicks do nothing meanwhile. A stand-in pose until [[Base NPC spike]] gives the player a Hands up clip.
- [ ] **Then she fires,** as now: the shot, the death, the reset. Once: nothing to dance around, no second firing spot.
- [ ] **Tests:** the chain test stands the player in the line before the shot and checks "Move!", that the player ends up out of the corridor, and that the shot and the reset follow. The empty-loop test is unchanged (no player in the way).

**Done when** standing in the line always ends with "Move!", the player stepping aside and the shot, the chain test covers it, and the Smoker's README says how.

## Notes
