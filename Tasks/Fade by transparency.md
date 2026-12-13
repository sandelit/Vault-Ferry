---
type: task
tags: [task]
---

# Fade by transparency

Going from the [[Lounge]] out to the [[Outer deck]], the lounge's roof doesn't fade: it goes black, then disappears. The same from the back of the [[Car deck]] to the front. Whatever is over or in front of you should fade out by transparency, as the bridge's roof and mast already do (material copies with a depth pre-pass); a room you can't see into still goes dark. A change to [[Room visibility]]: update the note with it. After [[Every room a scene]], when each room is one shell node and one scene.

**Done when** the lounge's roof and the car deck fade see-through, and closed rooms still fade dark.

## Notes

- **The rule.** Each room's `Volume` (`Room`) has a `see_through` list: the rooms that fade by transparency on the way into it, instead of going dark. The lounge lists `LoungeRoof` and `Exterior` (the chimneys stand in front of its front windows); the car deck lists every other room and `Exterior`. Every other room lists none, so from the outer deck into the lounge, or into the toilet, what's beside you still goes dark. In a doorway both sides' lists count, so a room never switches style while it's part faded. The cast take the style of the room they stand in.
- **How it fades.** A see-through room keeps its colours and fades its alpha, with its lights dimming as before. While part faded, its material copies are alpha-blended, cull their back faces and write depth. The look's materials are all double-sided, so without the culling the lounge roof showed the lounge's lit ceiling (its own underside) as a pale sheet, and the benches drawn before the deck vanished under it. The "depth pre-pass" the bridge's roof used did nothing mid-fade: it only keeps pixels above 0.99 alpha. The bridge's roof and mast now fade the same way, and lose their underside too.
- **A bug on the way.** The chimneys never darkened: they're meshes at the top of the model, and the setup only collected meshes *under* each root. Going into the lounge they stayed lit, then vanished. They're collected now.
- **Checked** with shots stepping across the lounge's door, the wheelhouse door, the toilet door and the car deck's gradient: the roof, the decks over the car deck and the chimneys fade see-through, and the lounge still fades dark from the toilet. A look capture before and after matches (0 of 15 differ), the headless check is clean, both tests pass.
- **For [[A quality audit]].** Item 6's repeated darkening is now one function (`_set_look()`), and item 2's material record comment lists all its fields (seven now: cull and depth draw were added).
- **Still open** ([[Room visibility#Open]]): the decks above the car deck still cast their full shadow while see-through, until they switch off at 0.
