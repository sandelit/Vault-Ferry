# Art & Audio

Back to [[GDD]].

## The recipe

- Orthographic camera at about 35–40° pitch; camera-facing walls cut away (dollhouse).
- Volumetric fog, a colour grade (LUT or `Environment` adjustments), grain and vignette.
- Flat colour per prop plus one shared triplanar grunge overlay. No per-prop texturing.
- Grade and fog animate across the 400 s: the look is the clock.
- The ship always rocks gently on the swell, while the camera stays level.
- The current model is cream superstructure, red hull and dark slate decks. It reads as an ordinary Nordic ferry, which is pillar 1.

## Open

- **The look is Faraway, for now:** after *My Beautiful Faraway*, a low warm dawn turning to overcast and rain over the 400 s, an olive-grey grade, halftone dots in the darks, grain, a sea, and grey photo wear under the palette colours ([[Tech notes#The look on the ship]]). The other candidates (the art test's look, a mix of the two, the greybox) are on the `look-test` branch in `ferry/`. Still open: whether the photo wear, which bends the no-texturing rule, stays.

## The final minute

- Visual: a slight list, cups sliding along the kiosk counter, lights flickering, then the tilt. The ship settles lower and rocks harder as it lists, so it has already gone over when the loop ends.
- Audio: hull groans, a horn blast from the bridge, water. Music that starts before the end and lets the player keep acting, like the music before the sun explodes in Outer Wilds.
- General chaos
- The cut to waking up stays short.

## Death reset

No water, no tilt, silence, cut.

## Model list

Every model the notes call for, slice first: [[Model list]].

## Sound list

Every sound the notes call for, by where it plays. Nothing final is in the project yet. Sound carries through isolated rooms ([[Room visibility]]), so the ship-wide sounds are how the player follows the loop from the lounge or the toilet.

**Ship-wide**

- [ ] Rain and wind, building across the 400 s: the look is the clock, and so is the weather.
- [ ] The gunshot, heard all over the ship. (A placeholder plays for now: swap `ferry/cast/smoker/gunshot.wav`.)
- [ ] The horn, from the bridge. (A placeholder chord plays for now: swap `ferry/ship/bridge/horn.wav`.)
- [ ] The final minute: hull groans, water, and the music that starts before the end.
- [ ] The death reset: silence.

**[[Lounge]]**

- [ ] The Elder's knitting, and its stopping.
- [ ] Cups sliding along the kiosk counter in the final minute.

**[[Toilet]]**

- [ ] The Groomsman banging on the locked door.

**[[Car deck]]**

- [ ] The Joyrider's car music.
- [ ] The motorhome's idling engine.

**Ideas, not decided:** the Groomsman's speech over the bridge PA, the gulls on the outer deck railing.

## References

| Reference | Take from it |
| --- | --- |
| Static Hour (Steam 4910010) | Interiors:  rooms, warm amber against cold, the grade doing the work, small plain characters |
| Kentucky Route Zero | Restraint, staging and the surreal beats.  |
| Mosaic | |
| Somerville | |
| Outer Wilds | The end-of-loop music; knowledge as progress |
| Triangle | Loop dread; evidence that the loop has happened before |
