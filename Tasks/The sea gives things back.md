---
type: task
tags: [task]
---

# The sea gives things back

Build the lost-and-found box and the rule behind it ([[GDD#The loop]]): whatever goes into the sea turns up in the box next loop, wet, and waits there until the player takes it out. The first afterlife rule the player learns by seeing it, and a little time-bending before the watch: an item that's only reachable late in a loop can be sent to the start of the next.

- The box, a placeholder on a lounge table for now ([[Lounge]]), open-topped so what's in it shows from the game camera, with "Lost property" on it. Hovering names it and what's in it. Nobody comments on it.
- Every item, no exceptions: thrown off any railing, or held when the player goes into the water (a jump, or the sinking). A death out of the water (the shot) resets what they hold as now.
- It waits there loop after loop until taken; taken, it's an ordinary item again, back where it starts after the next reset unless it goes in again. Only the player takes from the box.
- `gun_overboard` comes to mean the gun is in the box: taking it out clears it, and the shooting is back ([[Smoker - the gun]]).
- What's in the box is saved, like the flags ([[Flags & Facts]]).

**Done when** an item thrown over or carried into the water is in the box next loop and stays there until taken, the gun's flag follows it, both tests cover it, and the save keeps the box.

## Notes

- Held items going in too was Thomas's call, for consistency, over "only what's thrown". Its cost: most loops end in the water, so the box fills up most loops on its own. Watch for it in play.
- Open: how "wet" reads from the camera (a drip, a darker tint, a puddle under the box), and the box's real place.
- Thomas's call (2026-12-16): while an item is in the box it isn't where it starts a loop, so there's one of each, as the gun already was. The cost: holding the kiosk cup in a jump takes the Businessman's coffee away in every loop until the cup is taken out of the box. And for now, nothing shows "wet".

### As built (under review)

- `ferry/props/lost_property.tscn` and `.gd`: the box, an open carton placeholder with "LOST PROPERTY" on its camera side, on `WallTable1` in the lounge (the right wall, nearest the back). It has a slot per item (cup, gun, chip), each a take that shows only while its item is in the box. Hovering it reads "Lost property: Cup, Coin".
- Into the sea: thrown off a railing, or held in a jump or the sinking. The shot resets what's held. What goes in shows from the next loop, and after a debug jump too, since a jump is a reload.
- One of each: an item in the box is `away` at its source (`Interactable`), so the counter's cup, the Groomsman's chip and the Smoker's pocket are empty while it's there.
- `gun_overboard` is on while the gun is in the box: `LostProperty.put_in()` / `take_out()` keep it. A save from before the box with `gun_overboard` set reads the gun into the box. Ticking the flag in the debug panel (F2) doesn't put the gun in the box.
- Saved as `lost_property` in save version 3, shared with [[Wake at your table]]'s counter.
- Tests: the chain test plays it through (16 checks), the empty-loop test checks an empty box at T+5, and the save test checks the round trip and the old save.
