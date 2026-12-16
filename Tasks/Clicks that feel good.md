---
type: task
tags: [task]
---

# Clicks that feel good

Split from [[Sound and ambience]]. Clicking is the whole game, and right now a click gets no answer until the player starts walking. Small touches so every click and hover is answered.

- [x] **A mark where you clicked:** a ring on the floor that shrinks and fades, in the palette. A click that can't be reached gets a different, short answer (a cross that fades fast).
- [x] **A cursor per verb.** One click, one verb, so the cursor can say which before the click: walk, talk (a soul), take (a loose item), work (a fixture), look (everything else), and the railing's lean or jump. Small, plain icons in the palette, drawn as scenes or textures under `interaction/`.
- [x] **The player answers.** They turn to face what they clicked before walking, and on arrival face it while acting (with [[Base NPC spike]]'s Reach when it's in).
- [x] **Hover feels alive:** the highlight and the hover label ease in and out instead of snapping.
- [x] **Sound hooks** for each of these, empty, for the [[Sound list]]'s clicks and menus.

**Done when** every hover and click gets an answer on screen within a frame, the interaction README says how, and both tests still pass.

## Notes

- The icons' look is a design call: show Thomas a sheet of them before they go in.
- **Built:** `ferry/interaction/pointer.tscn` (`Pointer`), under the player in `player.tscn` rather than the Hud, so `ship.tscn` wasn't touched while [[A tinkerable ship]] was editing it. It could move under the Hud later; it finds the hover label by group.
- **The icons** are in for review, not yet approved: seven hand-written SVGs in `ferry/interaction/cursors/` (walk, talk, busy, take, work, look, railing), 32 px, cream with a dark outline, the click landing in their middle so an icon swaps in place. Walk is the floor ring seen from the camera; busy is the talk bubble greyed (it replaces the greyed hand). Each is the custom image of a cursor shape the menus never use, so the menus keep the system arrow. Edit an SVG and it's reimported.
- **The ring** is cream with a dark rim, on the floor where the walk ends, shrinking as it fades over 0.45 s. The colours are the highlight's hover cream; the palette was dropped, so these are placeholders too.
- **"Can't be reached"** has a rule: the walk ends more than `reach_slack` (0.5 m) from where the click asked (off the navmesh, under furniture, an island). A click into the black void around a room mostly gets the cross; the clicks the click rules send on purpose to the nearest walkable spot (rule 4, beside the stairs) get the ring. The cross is drawn at the cursor, not on the floor: a void click's point is clamped into the room, often under the furniture, out of sight. Tried on the floor first, and it hid under the Elder's armchair.
- **The turn:** setting off, the player's speed is the cosine of how far they still have to turn, so a click behind them turns them on the spot for about 0.2 s before they go. `face_point()` now eases instead of snapping, and a turn still going when a conversation or the inspect view opens is finished at once, so the freeze never catches the body mid-turn.
- **Hover:** the label fades in over 0.08 s and out over 0.15 s, rising 4 px as it comes; the highlight now ramps (0.12 s in, 0.2 s out) with an eased curve instead of a near-instant exponential. Both count real time now, so ×10 doesn't hurry them.
- **Sounds:** `Pointer/Sounds/Hover`, `Walk`, `Unreachable`, `Thing`, empty, on Effects; listed in the [[Sound list]].
- **Tests:** both pass unchanged. No new lines yet: [[A tinkerable ship]] has uncommitted edits to both test files. Worth adding once it's in: a floor click marks a ring and one off the navmesh a cross, and the cursor over each verb.
