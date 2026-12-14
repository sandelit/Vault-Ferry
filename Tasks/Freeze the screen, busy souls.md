---
type: task
tags: [task]
---

# Freeze the screen, busy souls

Build the Interaction rules in [[Tech notes#Interaction]]: talking or looking at a clue freezes the whole screen, and a soul who's busy won't talk.

- [ ] **The whole screen freezes** while the clock is held, not just what's worked out from the clock. The sea, the sea fog and the grade (`look/sea.gdshader`, `sea_fog.gdshader`, `post.gdshader`) run on the shader's own `TIME`, and the rain (`look/look_rig.tscn`, a `GPUParticles3D`) steps on its own. Give the shaders a global uniform for time that stands still with the clock (and so also runs ×10 with it), and pause the rain while held. Then look for anything else still moving mid-conversation and stop it too. The gunshot and the gun's tween play on through a death's freeze as they do now.
- [ ] **Talkable on the schedule entry:** a `talkable` export on `ScheduleEntry` (`cast/schedule_entry.gd`), on by default, off for walking somewhere with purpose or acting: the Smoker's aim and shot, the Businessman's walk to the toilet, the Groomsman's dash and bang. Reactions made in code (`ScheduleEntry.of()`) say it too.
- [ ] **"Not now."** Clicking a soul who isn't talkable refuses on the spot, without the walk, as a thing that won't take an item does now: the soul says "Not now." over their head (`Speech`) and carries on. Their schedule isn't touched.
- [ ] **Hover shows it:** over a soul who won't talk, the pointing hand is greyed. ([[Clicks that feel good]] makes a cursor per verb; this is the talk cursor's greyed version.)
- [ ] **Tests:** the chain test clicks the Smoker while she aims and checks she refuses and the player doesn't walk; and starts a conversation just before the shot, checks nothing moves until it ends, and that the shot comes after. The empty-loop test is unchanged.

**Done when** nothing on screen moves during a conversation or the inspect view, busy souls refuse with "Not now." and a greyed hover, both tests cover it, the interaction, cast and look READMEs say how, and a look capture before and after matches.

## Notes
