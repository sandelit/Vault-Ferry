---
type: task
tags: [task]
---

# The figure on the roof

The first time the player leaves the lounge, in the whole game, a small black silhouette of themselves stands on the [[Lounge roof]], and is gone by the time they climb up. The design is in [[Lounge roof]]; it's the first of the player's echoes of themselves ([[The Player]]).

- [x] **Where it stands,** checked with the real camera: a spot on the roof that is in frame as the player steps out of each of the lounge's outside doors (one spot, or one per door if no single spot works). Show Thomas a screenshot from each door before going on.
- [x] **The silhouette:** the player's own body as dark smoke: unlit, see-through, its outline soft and fraying, so it reads as *you* without a face. It leans on the roof's railing in the player's own `Lean` pose, held still, where the player stands to lean. A stand-in shape until [[Base NPC spike]] has the player's body.
- [x] **When it shows:** from the moment the player first leaves the lounge for outside, for half a second, then it fades out over a second, and never again. A new fact, `roof_figure_seen`, in [[Flags & Facts]] first, set as it shows, so it's saved with the rest and survives the reset.
- [x] **Tests:** the chain test walks out of the lounge on a fresh game state and checks the figure shows, then goes once the player is out of sight, and isn't there next loop. The empty-loop test checks it isn't there with the fact set.

**Done when** a fresh game shows the figure on the first step outside and never after, `roof_figure_seen` is registered and saved, and the lounge roof README says how it works.

## Notes

- After [[Saving and the menus]] (so the fact is saved) and ideally after [[Base NPC spike]] (the body); it can be built on a stand-in first.
- **As built:** one spot does it (the lounge has one outside door): spot A, the roof's left railing straight above the door, leaning out to sea. Picked by Claude from the screenshots; Thomas hasn't chosen between it and B (the same railing, nearer the front stair). It's `RoofFigure` in `ship/lounge_roof/lounge_roof.tscn`, so moving it is moving the node.
- It shows the first frame the roof is fully in view, which from the lounge is only once out of the door; the hold and fade are in loop seconds (`hold`, `fade`).
- It uses the player's real body already (`player/Player.glb`), so it follows when the body changes.
