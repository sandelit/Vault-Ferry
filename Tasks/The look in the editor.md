---
type: task
tags: [task]
---

# The look in the editor

The look's surfaces (`look_rig.gd`'s `_treat()`: grunge, and the photo wear in `TEXTURES`) are put on the materials when the game loads, so the editor shows flat palette colours. Bake them into real material resources instead (one per source material, with its texture, the object-space triplanar and the palette colour over 0.78), used by the models, so the editor looks like the game. Room visibility's copies, the cutaway and the fades stay at runtime: they are game effects, not content. See [[Tech notes#Content lives in scenes]].

No visible change: the headless check and both tests pass, and a `--look-capture` set taken before and after matches.

**Done when** the ship in the editor shows the same surfaces as the game, and `_treat()` no longer builds them.
