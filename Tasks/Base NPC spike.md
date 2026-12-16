---
type: task
tags: [task]
---

# Base NPC spike

One rigged base NPC, walking in Godot. It decides how the whole cast gets made: if the spike holds, the cast in [[Model list]] are built on it. [[The Groomsman]] is on it already. Decided with Thomas: the spike finishes by putting [[The Player]] on it too, in the Groomsman's trial style (see [[Decide the art style]]).

- [x] **Check the Groomsman** against the done-when: no foot sliding at ×1 and ×10, standing and running, and a jump mid-run (the debug jump) picks up in the right act and pose. Fix what fails.
- [x] **The player's body**, built by a new `art/tools/build_player.py` on `npc_base.py`, master in `art/work/Player/`: a plain passenger, the body parameters at their middle values, a rain jacket and plain trousers, short hair, nothing that fixes an age or a story. Who they were is still open, so nothing in the look should answer it. Within the Groomsman's triangle budget.
- [x] **The player's clips:** Idle; their own Walk, the smoothest in the game (it's on screen all the time): heel-to-toe, arm swing, a lean into turns, and starting and stopping blended rather than snapped; Lean at the railing; climbing over the railing for the jump; Reach, for working or taking a thing; Hands up, for [[Standing in the way]]; a standing idle for talking.
- [x] **In the game:** the capsule in `player/player.tscn` makes way for the model under `Visual`, the collision shape stays. The walk is seeked by the distance walked, as the souls' gaits are, so the feet keep to the floor at any speed. The player is live, not on the loop clock, but the same seeking holds at ×10.
- [x] **What one soul costs**, in days, from building the player: model, clothes, poses, cycles. [[Decide the art style]] asks for it.

**Done when** the player walks, stands, leans and jumps on the base model with no foot sliding, the Groomsman passes the checks above, the cost of one soul is written under Notes and in [[Decide the art style]], and the player, art and cast READMEs say how it's built. A look capture changes only where the player is: look at those shots.

## Notes

- The base is built: `art/tools/npc_base.py`, on MPFB, with body parameters, the `game_engine` rig and its weights, clothes grown from the skin, hair, and poses baked as one-frame animations.
- [[The Groomsman]] is on it in the game (about 5k triangles dressed: the budgets are in `build_groomsman.py`), posed per act.
- The shared Walk, Run and Idle are baked into every soul's GLB, solved to the feet and seeked by the distance walked, and he runs for the toilet on his own DashRun.
- His eyes shut while he sleeps (a shape key every soul gets, half-shut while he's groggy or sick), and he sits up on the bench's edge as he wakes, then runs from there.
- Builders on the base run Blender without `--factory-startup` (MPFB has to load). Check Blender isn't open on a master first.

**Built, December 2026** (Claude, for review):

- **The Groomsman's check found two faults, both fixed.** (1) Every baked cycle's first frame was spoiled: while a clip was keyed, the clips already stashed on the rig still drove it, so frame 0 of his Walk had his body half a metre low, a foot through the floor once a stride. `npc_base.py` now keys with the rig's other clips off, and he's rebuilt. (2) A jump into the final minute found him asleep, though the alarm had woken him at its second; he now wakes at the alarm's second whether or not the horn was heard, and reacts to reaching the toilet door from the second he got there (`Soul.act_since`), so a jump lands him as far along as playing through. The chain test checks it. The new foot-slide test (`ferry/tests/foot_slide.gd`) holds every gait to under 2 cm of drift with no foot through the floor; his and the player's are all under 1.3 cm. At ×10 nothing slides, as the gaits are seeked by distance, but the steps blur at that speed.
- **The player** is `art/tools/build_player.py`, master in `art/work/Player/`: every body parameter at its middle, a hip-length rain jacket zipped up with its hood rolled behind the collar, dark trousers, brown ankle boots, short brown hair, about 4.8k triangles. The jacket keeps the old capsule's rust orange so the player reads as the same figure from the far camera. It's a first pass: the look is Thomas's call.
- **The clips:** Idle, their own Walk (longer and smoother than the cast's, heel to toe, arms swinging; the body leans into turns in the game, and starts and stops blend), Lean (forearms on the rail), Jump (keyed to the game's hop and fall), Reach (on taking or working a thing), HandsUp, HandsUpStep (the side step, which until now was a walk) and TalkIdle.
- **Open, for Thomas:** the freeze rule ([[Tech notes#Interaction]]) stops everything on screen while the clock is held, so the player stands still in conversations too, and TalkIdle never shows: the blend into it can't start while frozen. Either the player is the one thing that keeps breathing in a conversation, or TalkIdle goes. As built, the player freezes.
- **Not done here:** the Smoker reacts to her own acts from `LoopManager.time` too, so a jump into one of her reactions may land late the way the Groomsman's did. Her script was another session's, so it's left alone.

**What one soul costs.** From building the player: about **two days a soul** with Claude building and Thomas reviewing. Body and clothes take half a day (the builder, a few preview rounds), poses and cycles half a day, putting it in the game with tests half a day, and Thomas's review and a round of fixes half a day. Each soul makes the next cheaper, as the shared parts move into the base (shoes moved there this time; trousers could follow). A soul with a story-specific prop or clothes that come off (the Smoker's jacket) costs more.

**Revised, December 2026** (Thomas wasn't happy: the player had a bust and leaned too much walking):

- The cast's clips now come from Quaternius's Universal Animation Library (CC0), copied whole into `art/library/`, retargeted onto the MPFB rig by `npc_base.library_cycle()`; its skeleton is named as ours. Each soul's own motion is a change on top of a library clip later. The library's two walks were turned down (Walk_Loop pumps bent arms with fists, "Popeye"; Walk_Formal_Loop is stiff, the arms barely moving), on the MPFB body and on the library's own mannequin alike, so every soul's Walk and Run are from Mixamo's Male Locomotion Pack, downloaded by Thomas into `art/library/Mixamo/`, and the player's TalkIdle is its Idle_Talking_Loop. Lean, Reach, HandsUp, the side step, the jump and the Groomsman's poses and DashRun are still ours, as the library has none of them.
- The bust came from MPFB's middle sex and from the jacket, grown from the skin, following it. The player is a man now with MPFB's chest flattened (pectorals and bust down), and the jacket's front hangs straight down from the chest, as a zipped jacket does; the zip and trim take the jacket's weights so they move with it.
- The jacket is a plain mid brown, not the capsule's rust orange (Thomas: "more neutral").
- The lean was the code walk's 4° forward tilt plus up to 8° into turns; the library walk is upright and the turn lean is at most 3°.
- The foot-slide test passes for every gait (drift up to 1.6 cm, limit 2).
- The library's Idle_Loop is a game-style ready stance (feet apart, knees soft, fists off the body). Thomas turned it down ("looks like Popeye"), so every soul's Idle is the quiet breath from code again.
- The Groomsman's dash: three Mixamo runs (Running, Slow Run, Drunk Run Forward) are on trial, each with and without his hand over his mouth, picked by `dash_clip` on his node; Thomas likes the hand versions. He runs at 3 m/s now (was 2.2), so the runs play nearer their natural pace; the tests pass with it.
- The Businessman is Joe from Mixamo (`Ch33_nonPBR.fbx`), his own textures kept at Thomas's call, bones renamed to the base's so its clips work on him, on the phone in every clip (a pose from Mixamo's Talking Phone Pacing over the walk and the idle, a phone box added to the hand). The whole 42 s pacing clip is baked as Pace but unused: it walks its own 5 m there and back, which his schedule's navmesh pacing doesn't allow yet.
