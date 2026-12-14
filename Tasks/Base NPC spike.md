---
type: task
tags: [task]
---

# Base NPC spike

One rigged base NPC, walking in Godot. It decides how the whole cast gets made: if the spike holds, the cast in [[Model list]] are built on it. [[The Groomsman]] is on it already. Decided with Thomas: the spike finishes by putting [[The Player]] on it too, in the Groomsman's trial style (see [[Decide the art style]]).

- [ ] **Check the Groomsman** against the done-when: no foot sliding at ×1 and ×10, standing and running, and a jump mid-run (the debug jump) picks up in the right act and pose. Fix what fails.
- [ ] **The player's body**, built by a new `art/tools/build_player.py` on `npc_base.py`, master in `art/work/Player/`: a plain passenger, the body parameters at their middle values, a rain jacket and plain trousers, short hair, nothing that fixes an age or a story. Who they were is still open, so nothing in the look should answer it. Within the Groomsman's triangle budget.
- [ ] **The player's clips:** Idle; their own Walk, the smoothest in the game (it's on screen all the time): heel-to-toe, arm swing, a lean into turns, and starting and stopping blended rather than snapped; Lean at the railing; climbing over the railing for the jump; Reach, for working or taking a thing; Hands up, for [[Standing in the way]]; a standing idle for talking.
- [ ] **In the game:** the capsule in `player/player.tscn` makes way for the model under `Visual`, the collision shape stays. The walk is seeked by the distance walked, as the souls' gaits are, so the feet keep to the floor at any speed. The player is live, not on the loop clock, but the same seeking holds at ×10.
- [ ] **What one soul costs**, in days, from building the player: model, clothes, poses, cycles. [[Decide the art style]] asks for it.

**Done when** the player walks, stands, leans and jumps on the base model with no foot sliding, the Groomsman passes the checks above, the cost of one soul is written under Notes and in [[Decide the art style]], and the player, art and cast READMEs say how it's built. A look capture changes only where the player is: look at those shots.

## Notes

- The base is built: `art/tools/npc_base.py`, on MPFB, with body parameters, the `game_engine` rig and its weights, clothes grown from the skin, hair, and poses baked as one-frame animations.
- [[The Groomsman]] is on it in the game (about 5k triangles dressed: the budgets are in `build_groomsman.py`), posed per act.
- The shared Walk, Run and Idle are baked into every soul's GLB, solved to the feet and seeked by the distance walked, and he runs for the toilet on his own DashRun.
- His eyes shut while he sleeps (a shape key every soul gets, half-shut while he's groggy or sick), and he sits up on the bench's edge as he wakes, then runs from there.
- Builders on the base run Blender without `--factory-startup` (MPFB has to load). Check Blender isn't open on a master first.
