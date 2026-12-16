---
type: task
tags: [task]
---

# Freeze the screen, busy souls

Build the Interaction rules in [[Tech notes#Interaction]]: talking or looking at a clue freezes the whole screen, and a soul who's busy won't talk. (The frozen screen was undone on 16 Dec 2026; the busy souls stay.)

- [ ] ~~**The whole screen freezes**~~ (undone, see Notes) while the clock is held, not just what's worked out from the clock. The sea, the sea fog and the grade (`look/sea.gdshader`, `sea_fog.gdshader`, `post.gdshader`) run on the shader's own `TIME`, and the rain (`look/look_rig.tscn`, a `GPUParticles3D`) steps on its own. Give the shaders a global uniform for time that stands still with the clock (and so also runs ×10 with it), and pause the rain while held. Then look for anything else still moving mid-conversation and stop it too. The gunshot and the gun's tween play on through a death's freeze as they do now.
- [x] **Talkable on the schedule entry:** a `talkable` export on `ScheduleEntry` (`cast/schedule_entry.gd`), on by default, off for walking somewhere with purpose or acting: the Smoker's aim and shot, the Businessman's walk to the toilet, the Groomsman's dash and bang. Reactions made in code (`ScheduleEntry.of()`) say it too.
- [x] **"Not now."** Clicking a soul who isn't talkable refuses on the spot, without the walk, as a thing that won't take an item does now: the soul says "Not now." over their head (`Speech`) and carries on. Their schedule isn't touched.
- [x] **Hover shows it:** over a soul who won't talk, the pointing hand is greyed. ([[Clicks that feel good]] makes a cursor per verb; this is the talk cursor's greyed version.)
- [x] **Tests:** the chain test clicks the Smoker while she aims and checks she refuses and the player doesn't walk; and starts a conversation just before the shot, checks nothing moves until it ends, and that the shot comes after. The empty-loop test is unchanged.

**Done when** ~~nothing on screen moves during a conversation or the inspect view,~~ busy souls refuse with "Not now." and a greyed hover, both tests cover it, the interaction, cast and look READMEs say how, and a look capture before and after matches.

## Notes

- **The frozen screen undone (16 Dec 2026), at Thomas's request:** he liked the busy souls, not the frozen screen. The sea, the sea fog, the grain, the smoke's drift, the wake and the roof figure's wisps are back on the shader's own `TIME`, the rain runs, and the souls' turning, the Groomsman's eyelids, the doors, the camera's follow, the player's turn and the click marks are back on frame time (`LoopManager.frame_delta()` is gone). The clock still stops, and with it what's worked out from it: the souls, the ship's motion, the radar, the gulls. Kept: the player's clips held (as before this task), the horn's sound paused, and `loop_time` for what a shader shows of the loop second (the smoke thickening, the toilet's flush). The chain test now checks only that the clock and the souls hold.
- **Built.** A global shader parameter `loop_time` (the loop second, set each frame by the look rig) replaces `TIME` in the sea, the sea fog and the grain; the rain's `speed_scale` is 0 while held. Also stopped: the souls' turning, the Groomsman's eyelids, both kinds of door mid-swing, the camera's follow (not the zoom) and the horn's sound, through `LoopManager.frame_delta()`. The player's clips were already held; the player's own physics still runs, so a turn to face whoever they talk to finishes.
- Talkable is also off in the reactions that act: the Smoker's tending and taking the gun, her warning; the Groomsman's dash, locked in and banging. `entry.from(t)` copies an entry for a reaction that carries on with it, keeping the flag. The Groomsman's busy line is the act's own when it has one ("Let me out!"), else "Not now."
- The greyed hand is a placeholder drawn by script (`interaction/cursor_busy.png`), used as the forbidden shape's cursor, until [[Clicks that feel good]] makes the real ones.
- Look capture before and after: 13 of 15 shots match. The two lounge shots at T+20 and T+200 differ by 0.3–0.7%, all of it sharper edges: with the clock held the camera no longer follows the player's jitter, so TAA no longer smears. The capture now snaps the camera onto the player before each shot, and lets the rain run.
- **For Thomas:** the main menu holds the clock at T+0, so the sea and the grain now stand still behind it too. If the menu should show a living sea, the menu wants a hold that doesn't freeze the look, or its own time.
