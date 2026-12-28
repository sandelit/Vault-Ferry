---
type: task
tags: [task]
---

# Wake at your table

Every loop the player wakes seated at their own table in the [[Lounge]], the one the paperback is on now, and gets up on their own. The camera opens close on them and pulls out to the game's view, slower the newer the loops are to them ([[The Player#On the ship]]).

- The paperback moves to another lounge table: Claude picks one that reads from the camera and is off everyone's path, and shows Thomas a screenshot.
- A new counter, `loops_since_coffee` ([[Flags & Facts]]): 1 on a new game, one more each reset, back to 1 on the loop after the player drinks the kiosk coffee. Saved, like `loop_count`, which it doesn't touch.
- By the counter: 1, the long waking (the pull-out from close on the table, the cup in frame); 2, a "what the hell" waking; 3, shorter; from 4, old news, a short pull-out the same every loop.
- The clock runs through it, so the souls move under the shot and the Elder's lines as the player wakes keep their second.
- The player needs a seated pose and a get-up clip, on the base ([[Base NPC spike]]).

**Done when** every loop starts seated at the table with the pull-out its length by the counter, the paperback has moved, both tests cover the counter, and Thomas has seen the four wakings.

## Notes

- Claude's proposal, to cut if it doesn't help: on loops 2 and 3 the body shows it too (2: a jolt upright, a look round the lounge and down at the table, then up; 3: a glance round, then up). The player says nothing.
- The first loop of a new game waits for the player's first click before getting up. That's [[Teaching the first loop]], not this card.
- The slower first waking bends the GDD's "a few seconds at most" for the cut into waking: it holds from the fourth loop on.

### How it's built (approved approach: one waking node)

- **`Waking`**, one node in `ship.tscn`. On a fresh loop (not a jump) it reads `loops_since_coffee`, seats the player and runs the waking on the loop clock, so the main menu's held clock holds it too. It hands the camera rig its zoom each frame (the rig stays the one writer of the zoom) and says when the camera is out, which is when the Elder speaks: `max(wake_line_at, out)`.
- **Four settings files**, one per waking (1, 2, 3, 4+), edited in the inspector: the length, the opening zoom, the seated clip, the second the get-up starts. Claude's starting values: 8, 5, 3.5 and 2 s; opening zoom 2, 3, 3.3 and 3.5, pulling out to the game view, which is 4 for now (the closest the wheel goes, until [[A framed camera]]). The wheel keeps working, as a debug tool.
- **The seat:** the front bench of the booth, at its aisle end, facing back toward the camera. The player's body stands at the aisle beside the booth (the `Lounge` spawn moves there), and the model is set back onto the bench and slides out with the get-up.
- **Clicks:** none taken on wakings 1 and 2 until the player is up. From 3, a click starts the get-up at once, the walk follows, and the camera eases out quickly. A spawn key or a teleport ends the waking.
- **The clips** (first planned in `art/tools/build_player.py`; see As built): Sit, WakeJolt (2), WakeGlance (3) and GetUp (the slide out, then the stand), from the library's Sitting clips with code-made posing on top. Seeked by the loop second. Renders go to Thomas before they're wired in; until then the code runs with the standing pose as a stand-in.
- **The counter:** `GameState.loops_since_coffee`, saved (save version 3; an older save reads it as `loop_count` + 1). `clear()` sets it to 1, each reset adds one. Back to 1 after the coffee comes with [[The empty cup]].
- **Tests:** the empty loop checks the seat at T+0 and the player up and the camera out by the length; the chains check the counter at a reset, a click cutting waking 3 short, and the Elder waiting; the save test checks the counter and the old save.

### As built (under review)

- **The seated clips are in.** Sit (wakings 1 and 4), WakeJolt (2: slumped, bolt upright, a look round the lounge, a look down at the table), WakeGlance (3: a glance round) and GetUp (along the bench, then up into the aisle). The new player model had none, so they're built in Godot, without Blender: `ferry/player/tools/build_waking_clips.gd` puts the Groomsman's seated clip (the same rig) on the bench and adds the rest.
- **The paperback** is on the middle round table (`RoundTable3`), under the lamp and off everyone's path.
- **The pull-out stops closer in,** at zoom 4, with the Elder just out of the frame and her scarf in it. That's the zoom of the whole game for now, until [[A framed camera]].
- The seated clip starts with no blend, so the main menu shows the player seated.
- **For Thomas:** see the four wakings. The quickest way: play, and press K (a test death) from loop to loop.
- Not here: the cup on the table, which is [[The empty cup]].
