---
type: task
tags: [task]
---

# Standing in the way

Build [[Smoker - the gun#Standing in the way]]: a player in the firing line when she's due to shoot hears "Move!", puts their hands up and steps aside, and she fires.

- [x] **The corridor check** at the second she'd fire, from her stand point to her target, a set width (an export on the Smoker). A reaction on her act (`react()`), from the second she was due: her schedule doesn't change, and a jump lands in the right part of it.
- [x] **"Move!"** over her head (`Speech`), the first thing she ever says to the player.
- [x] **The player loses control for about two seconds:** hands up, then steps aside on their own to the nearest walkable point out of the corridor. Clicks do nothing meanwhile. A stand-in pose until [[Base NPC spike]] gives the player a Hands up clip.
- [x] **Then she fires,** as now: the shot, the death, the reset. Once: nothing to dance around, no second firing spot.
- [x] **Tests:** the chain test stands the player in the line before the shot and checks "Move!", that the player ends up out of the corridor, and that the shot and the reset follow. The empty-loop test is unchanged (no player in the way).

**Done when** standing in the line always ends with "Move!", the player stepping aside and the shot, the chain test covers it, and the Smoker's README says how.

## Notes

- Built (2026-12-15). The check is in `cast/smoker/smoker.gd` (`_in_line()`, `_warn()`, `_aside()`), the player's side is `Player.stand_aside()`; `line_width` 0.9 m, `warn_for` 2 s, `hands_up_for` 0.9 s. So the shot comes at T+302 when she has to warn. The baseline still has it at T+300.
- The player keeps facing her while stepping aside (a sidestep). Walking turned them sideways to the camera, so one arm hid behind the body and the other in front of it, and the pose stopped reading.
- The stand-in pose is two arms, `Visual/HandsUp` in `player.tscn`, hidden until told to move.
- A jump into the warning lands in it (the chain test jumps to T+300.5 in the line); a jump landing after the warning would be over is shot at once, as any jump past T+300 is.
- No look capture: the hands are hidden until the shot is due, and the parallel saving-and-menus work was changing the ship scene and the look rig at the same time, so a before/after pair wouldn't have isolated this change.
