---
type: task
tags: [task]
---

# Base NPC spike

One rigged base NPC, walking in Godot. Not needed for the slice (the chains play with capsules), but it decides how the whole cast gets made. If the spike holds, the cast in [[Model list]] are built on it.

**Done when** a soul walks and stands on the base model with no foot sliding, and a jump mid-walk looks right. Where a soul is and what it's doing stay worked out from the loop second and the flags, but the body's animation doesn't have to be: blending, looking at the player and reacting can run live, and after a jump the clip just starts in the right act.

## Notes

- The base is built: `art/tools/npc_base.py`, on MPFB, with body parameters, the `game_engine` rig and its weights, clothes grown from the skin, hair, and poses baked as one-frame animations.
- [[The Groomsman]] is on it in the game (about 5k triangles dressed: the budgets are in `build_groomsman.py`), posed per act.
- The shared Walk, Run and Idle are baked into every soul's GLB, solved to the feet and seeked by the distance walked, and he runs for the toilet on his own DashRun.
- His eyes shut while he sleeps (a shape key every soul gets, half-shut while he's groggy or sick), and he sits up on the bench's edge as he wakes, then runs from there.
