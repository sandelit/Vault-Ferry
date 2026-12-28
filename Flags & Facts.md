# Flags & Facts

Every flag and fact in the game, in one list. Names here must match the code exactly. Back to [[GDD]].

- **Fact:** something the player knows. Boolean. Shows up as a dialogue option only with the person it concerns.
- **World:** a permanent change to the ship. Boolean.
- **Counter:** an integer.

**Where / when** is where and when in the loop the player can get it. A fact that can only be learned after T+300 needs the shooting prevented first.

Status: **in use** (in the code), **proposed** (from the design, not wired up yet; the name can still change).

The code keeps the same names in `GameState.FACTS` and `GameState.WORLD_FLAGS` (`ferry/globals/game_state.gd`) and refuses any other name, so a new flag goes in both places.

## Counter

| Name | Set by | Where / when | Read by | Status |
| --- | --- | --- | --- | --- |
| `loop_count` | `LoopManager`, each reset | — | The tally in the [[Deckhand's panel]] and the Elder's scarf ([[The scarf lock]]); ideas: lifeboats in the fog, the Elder's lines | in use |
| `loops_since_coffee` | `LoopManager`, each reset: one more, or back to 1 if the player drank the coffee that loop (with [[The empty cup]]); 1 on a new game | Drinking a cup, [[Lounge]], any second | The waking's length, and whether the cup on the player's table is empty (1) or full (2 and up) ([[The Player#On the ship]]) | in use |
| `jumps_in_a_row` | `LoopManager`, at each death: one more for a jump overboard, back to 0 for any other death | Jumping overboard, anywhere on the railing, any second | [[The Elder]]'s "Again?" as the player wakes, from the fifth | in use |

## World flags

| Name | Set by | Where / when | Read by | Status |
| --- | --- | --- | --- | --- |
| `gun_overboard` | The gun going into the sea ([[Smoker - the gun]]); cleared when the player takes it out of the lost-and-found box | Any railing, holding the gun, or going into the water with it | The Smoker's schedule (no shooting, she dances), her dialogue | in use |
| `glove_returned` | Giving [[The Hiker]] his glove ([[The tickets]]) | [[Lounge roof]], any time | The Hiker (both gloves on, talks), the lost-and-found box (no glove) | in use |
| `hiker_gone` | [[The Hiker]] walking off at the quay ([[Off at the quay]]) | [[The quay]], before T+0 | The wake-up song (none from then on), the Hiker (not aboard), [[The silent morning]] | in use |
| `groomsman_remembers` | The player's brother waking on a silent morning ([[The silent morning]]) | Outer deck, once the kid has the speech | The Groomsman (awake from T+0 on the next silent morning), the last sinking | in use |
| `smoker_remembers` | Telling the Smoker on a silent morning, with the photo back in the paper ([[The silent morning]]) | Outer deck, before ~T+300 | The Smoker (knows him on the next silent morning, no shot), the last sinking | in use |
| `henrik_remembers` | Standing beside Henrik on a silent morning as the ship starts to go down ([[The silent morning]]) | [[Bridge]], from ~T+340 | Henrik (stays at the wheel on the next silent morning), the last sinking | in use |
| `everyone_remembers` | The ship going down with everyone gathered in the lounge ([[The silent morning]]) | T+400 | Every loop from then on is the last loop ([[GDD#Ending]]) | in use |

## The lost-and-found box

Not a flag: the list of items in the box ([[GDD#The loop|the sea gives things back]]), `GameState.lost_property` in the code. Saved like the flags; one in when an item goes into the sea, out when the player takes it. While an item is in it, it isn't where it starts a loop: one of each. Status: in use.

It starts with one thing in it, the Hiker's glove ([[The tickets]]), and has it at the start of every loop until he gets it back.

## Facts

| Name | Set by | Where / when | Read by | Status |
| --- | --- | --- | --- | --- |
| `plant_name_seen` | Examining the plant ([[Bleeding Heart]]) | Lounge, the kiosk counter, any time | Smoker dialogue | in use |
| `smoker_opened_up` | Showing the Smoker the newspaper: it was her husband ([[The newspaper]]). | Outer deck, before she leaves at ~T+300 | Smoker ↔ Businessman connection | in use |
| `businessman_name` | Talking to the Businessman | Lounge, before ~T+300 and outside his toilet break (T+240–280) | Smoker ↔ Businessman connection | in use |
| `henrik_takes_lifeboat_witnessed` | Watching Henrik leave at ~T+380 | Outer deck, ~T+380. Only once the shooting is prevented | Henrik dialogue | in use |
| `smoker_partner_company` | Connecting her story to his company | Anywhere, once both halves are known | Smoker and Businessman dialogue | in use |
| `sobriety_chip_seen` | Picking up or examining the chip | Wherever the Groomsman drops it, after he's woken | Groomsman dialogue | in use |
| `roof_figure_seen` | Stepping out of the lounge for the first time in the game: the figure on the roof shows, and fades | Outside the lounge's door, the first time ever | The figure on the roof ([[Lounge roof]]): never shown again | in use |
| `newspaper_read` | Reading the newspaper ([[The newspaper]]) | Lounge, any time | Businessman dialogue (ask his name) | in use |
| `mirror_note_seen` | Reading the note on the fogged mirror ([[The mirror]]) | Toilet, any time | Kiosk Worker dialogue | in use |
| `photo_placed` | Fitting the torn photo into the newspaper ([[The briefcase]]) | Beside the Smoker, once she has the warnings | "Telling her" ([[GDD#Narrative arc]]), with `brother_woke` | in use |
| `brother_woke` | Meeting the Groomsman after he wakes by himself ([[The song]]) | Outer deck, after the kid has the speech | "Telling her", with `photo_placed` | in use |
| `told_smoker` | Telling the Smoker who the player is, at least once | Outer deck, or the lounge while she dances | [[The Kiosk Worker]]: she won't let go of the coffee pot before this ([[Before the start]]) | in use |
| `deckhand_panel_seen` | Watching from hiding on the car deck ([[Deckhand's panel]]) | Car deck, hidden behind the boxes, T+120 | Deckhand dialogue | in use |
| `panel_opened` | Opening the panel | Car deck, with the screwdriver | Deckhand and Elder dialogue | in use |

## Open

- [[The passenger list]] (not in the greybox) has to survive the reset. Simplest is one fact per name, once it's decided how each is learned.
- Do resolved souls need a flag each (for example `groomsman_resolved`)? Probably, since resolution swaps dialogue and the final-minute reaction.
