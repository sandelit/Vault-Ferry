# Flags & Facts

Every flag and fact in the game, in one list. Names here must match the code exactly. Back to [[GDD]].

- **Fact:** something the player knows. Boolean. Shows up as a dialogue option only with the person it concerns.
- **World:** a permanent change to the ship. Boolean.
- **Counter:** an integer.

**Where / when** is where and when in the loop the player can get it. A fact that can only be learned after T+300 needs the shooting prevented first.

Status: **in use** (from the old GDD), **proposed** (from later design, not wired up yet).

The code keeps the same names in `GameState.FACTS` and `GameState.WORLD_FLAGS` (`ferry/globals/game_state.gd`) and refuses any other name, so a new flag goes in both places.

## Counter

| Name | Set by | Where / when | Read by | Status |
| --- | --- | --- | --- | --- |
| `loop_count` | `LoopManager`, each reset | — | The Elder's scarf; ideas: lifeboats in the fog, the Elder's lines | in use |
| `loops_since_coffee` | `LoopManager`, each reset: one more, or back to 1 if the player drank the kiosk coffee that loop (with [[The empty cup]]); 1 on a new game | Drinking the kiosk cup, [[Lounge]], any second | The waking's length and the empty cup ([[The Player#On the ship]]) | in use |
| `jumps_in_a_row` | `LoopManager`, at each death: one more for a jump overboard, back to 0 for any other death | Jumping overboard, anywhere on the railing, any second | [[The Elder]]'s "Again?" as the player wakes, from the fifth | in use |

## World flags

| Name | Set by | Where / when | Read by | Status |
| --- | --- | --- | --- | --- |
| `gun_overboard` | The gun going into the sea ([[Smoker - the gun]]); cleared when the player takes it out of the lost-and-found box | Any railing, holding the gun, or going into the water with it | The Smoker's schedule (no shooting), her dialogue | in use |
| `lifeboat_launched_empty` | Launching the lifeboat with nobody in it | The lifeboat davits, on the walkway beside the crew block (reached from the [[Lounge roof]]), before Henrik reaches them at ~T+380 | [[Captain Henrik]] (no escape at T+400) | in use, see Open |

## The lost-and-found box

Not a flag: the list of items in the box ([[GDD#The loop|the sea gives things back]]), `GameState.lost_property` in the code. Saved like the flags; one in when an item goes into the sea, out when the player takes it. While an item is in it, it isn't where it starts a loop: one of each. Status: in use.

## Facts

| Name                              | Set by                                                      | Where / when                                                   | Read by                         | Status   |
| --------------------------------- | ----------------------------------------------------------- | -------------------------------------------------------------- | ------------------------------- | -------- |
| `plant_name_seen`                 | Examining the plant ([[Bleeding Heart]])                    | Lounge, the kiosk counter, any time                            | Smoker, Kiosk Worker dialogue   | in use   |
| `smoker_opened_up`                | Talking to the Smoker                                       | Outer deck, before she leaves at ~T+300                        | Smoker ↔ Businessman connection | in use   |
| `businessman_name`                | Talking to the Businessman                                  | Lounge, before ~T+300 and outside his toilet break (T+240–280) | Smoker ↔ Businessman connection | in use   |
| `henrik_takes_lifeboat_witnessed` | Watching Henrik leave at ~T+380                             | Outer deck, ~T+380. Only once the shooting is prevented        | Henrik dialogue                 | in use   |
| `smoker_partner_company`          | Connecting her story to his company                         | Anywhere, once both halves are known                           | Smoker and Businessman dialogue | in use   |
| `sobriety_chip_seen`              | Picking up or examining the chip                            | Wherever the Groomsman drops it, after he's woken              | Groomsman dialogue              | in use   |
| `deckhand_panel_seen`             | Watching from hiding on the car deck ([[Deckhand's panel]]) | Car deck, hidden behind the boxes, T+?                         | Deckhand dialogue               | proposed |
| `panel_opened`                    | Opening the panel                                           | Car deck, with the screwdriver, T+?                            | Deckhand and Elder dialogue     | proposed |
| `roof_figure_seen`                | Stepping out of the lounge for the first time in the game: the figure on the roof shows, and fades | Outside the lounge's door, the first time ever | The figure on the roof ([[Lounge roof]]): never shown again | in use |


## Open

- `lifeboat_launched_empty`: launching the lifeboat empty is allowed, but if it turns out to be a loop solution only (the lifeboat is back next loop), this stops being a world flag. See [[Captain Henrik]].
- Do resolved souls need a flag each (for example `groomsman_resolved`)? Probably, since resolution swaps dialogue and the final-minute reaction.
