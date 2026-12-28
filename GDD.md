# Ferry 6:40

The hub. Only decided things live here. Anything undecided goes in [[Ideas]] or the Open list at the bottom.

Related: [[Flags & Facts]] · [[Schedules]] · [[Ideas]] · [[Art & Audio]] · [[Tech notes]] · [[Overview.base|Overview]]

## Overview

A point-and-click time-loop puzzle on a small ferry at dawn. It's purgatory: every passenger but one is dead and doesn't know it, the player included. The staff know. Hades runs the crossing disguised as a knitting grandma.

| Field         | Value                                              |
| ------------- | -------------------------------------------------- |
| Genre         | Real-time narrative puzzle, time loop              |
| Engine        | Godot 4, 3D, orthographic isometric camera         |
| Controls      | Point-and-click movement, interaction and dialogue |
| Loop length   | 400 s (tunable)                                    |
| Target length | 2–3 hours (tunable)                                |
| Scope         | 6 rooms and the quay, 7 souls                      |

## The story

The full version is [Ferry 6:40, the whole story](https://claude.ai/artifact/BVWPKwcX4nLjPZtfyrvQAt). Where a note here disagrees with it on story, neither wins by default: ask Thomas, case by case. All names, dates and the kind of accident are placeholders; only 6:40 has to stay.

- **[[The Player]]** is Jakob. He warned his company three times that the lock on a loading ramp didn't hold. One morning at 6:40 it came down on him.
- **[[The Smoker]]** is Karin, his wife. The company blamed him. She never believed it, but she signed the settlement.
- **[[The Businessman]]** is Torben Krag, who had the three warnings and told the newspaper that Jakob hadn't set the lock. He died of a heart attack while writing to Karin to tell her the truth.
- **[[The Groomsman]]** is Mikkel, Jakob's brother. He was to give the speech at their wedding, drank instead, and died that night.
- **[[The Joyrider]]** is Mikkel at 18, still in the car where his three friends died.
- **[[The Hiker]]** never met Jakob, but he found Mikkel's car and called for help, so Mikkel lived ten more years. He's the one passenger who isn't dead.
- Nobody else aboard ever met the player.

Knowing who he is isn't enough, because everyone forgets. The last act gives them one loop they'll remember, so that Karin knows him and the two of them can leave.

## Pillars

1. **The mundane hides the afterlife.** Purgatory looks like an ordinary early crossing: a vending machine, coffee at the kiosk, a car deck.
2. **Knowledge is the progress.** What the player learns survives the reset. So do a few permanent fixes to the ship, so that a loop doesn't start with the same list of chores every time.
3. **The world has anticipated you.** When the player feels clever, the game was ready for it.
4. **Small and deep.** Depth comes from time, not space: rooms × 400 s × souls × states.

**Tone.** Quiet, specific and restrained. Wounds surface sideways, never dramatically: a small mundane fact (the name of a plant, a mother's windowsill) opens a person more than "are you okay" does. Surreal beats are rare and staged with Kentucky Route Zero restraint: the Elder, the slow dance, the ending. Under the quiet surface, the loop is horror if you think about it.

## Player goal

- Curiosity is the driver. The player's goal is to understand what's going on: what this ship is, why it keeps sinking, who they are.
- **The player may be confused about what is going on, never about what they can try or why something worked.** Strange scenes don't need explaining unless a puzzle depends on them.
- Every puzzle pays out in knowledge. If solving it teaches nothing new, change it or cut it.
- The stated goal shifts with each act: stop a murder, get the ship to shore, find out who everyone is, give them one loop they'll remember. See [[#Narrative arc]].

## The loop

The player wakes in the passenger lounge with no idea where they are, among passengers going about their day. They watch the crossing, learn why things go wrong, and act on it next loop.

There's no tutorial. In the first loop the player stays in their seat until they click ([[The Player#On the ship]]). The song, the seat and the shot teach the rest.

**Rules**

- **Any death aboard ends the loop.** The sinking, the railing jump, the shooting. One death event drives every reset.
- **The ship sinks at T+400.** The storm sinks it. With no storm, it's the empty wheel once [[Captain Henrik]] has run: the ship hits the quay. The final minute is fully playable, like the music before the sun explodes in Outer Wilds. What it looks and sounds like is in [[Art & Audio]].
- **The cut into waking up is a few seconds at most** once it's old news: the player sees it 20–30 times. The first wakings are longer ([[The Player#On the ship]]).
- **The sea gives things back.** Anything that goes into the sea, thrown off a railing or held when the player goes into the water (a jump, the sinking), is in the lost-and-found box in the [[Lounge]] next loop, wet, and waits there until the player takes it out. Taken, it's an ordinary item again. Every item, no exceptions; a death out of the water (the shot) resets what the player holds.
- **The look is the clock.** The weather worsens across the 400 s: rain and wind pick up, the fog thickens and visibility drops. The player reads the time from that instead of a HUD. On a calm loop it doesn't, and the ship doesn't start leaning in the final minute either.

**What persists**

| Layer                    | Examples                                                    | Survives reset |
| ------------------------ | ----------------------------------------------------------- | -------------- |
| Player knowledge (facts) | Characters' names, what they've told the player             | Yes            |
| Permanent world flags    | Throwing the gun overboard, giving the Hiker his glove      | Yes            |
| The lost-and-found box   | Whatever went into the sea, until taken out                 | Yes            |
| World state              | NPC positions, who is in the toilet, who holds the gun      | No             |

Facts and world flags are booleans. Facts appear as dialogue options only with the person they concern. No journal: [[The passenger list]] is the only progress screen. Full list in [[Flags & Facts]].

The game saves what survives a reset, as it changes, and nothing else: quitting mid-loop and starting again begins a fresh loop with the same facts, flags and loop count. There's one save, and no save button ([[Tech notes#Saving and the menus]]).

**Verbs**

- Walk between rooms in a cutaway dollhouse view.
- Examine objects and read what's written on them.
- Talk, with dialogue choices that teach knowledge.
- Use an item or a known fact inside a conversation.
- Pick up and use stateful items (the gun, a screwdriver).
- Operate the ship's objects (the horn, the lifeboat davit, a hidden panel).
- Hide and watch.
- **Late game:** roll the loop back or forward, once the player has the watch in the [[Deckhand's panel]].

**One click, one verb.** Every thing does exactly one thing, so a click is enough: a person talks, a loose item is taken, a fixture is worked, and anything else gets a remark from the player (examining). Hovering names the thing. The railing is the one exception, with a choice of lean or jump. Using an item on something is a drag from the inventory. Nobody can be searched: what the player needs from a soul lies beside them, falls out, or is handed over.

**Diegetic shortcuts**

- Gaze at the railing to fast-forward.
- Jump overboard to reset.

## The ferry's rules

What the player can learn about how the crossing works. Each is shown in a small way before it matters.

| Rule | First shown | Where it matters |
| --- | --- | --- |
| **The coffee makes you forget.** Whoever drinks forgets everything that came before. [[The Kiosk Worker]] has poured everyone a cup before the player wakes | [[The mirror]], the menu board, and the only full cup in the lounge, which is the player's | [[The silent morning]] |
| **The time on your ticket is the time you died** | [[The tickets]]: the motorhome's slip and its stopped clock | The player's own says 06:40. The Hiker's has no time: [[Off at the quay]] |
| **The sea gives things back until somebody claims them.** Give a thing to its owner and it stays with them | The Hiker's glove is in the box from the start | The player jumps and wakes at the table: nobody has claimed him. See [[#Ending]] |
| **The ferry goes nowhere.** There's no engine. The hum and the weather are worked by hand from the [[Deckhand's panel]] | [[The quiet spot]] | [[The fake ending]]: arriving isn't the way off |
| **The watch moves whoever holds it,** and everything they hold | [[Deckhand's panel]]: the first roll back | [[Before the start]], and taking the coffee pot for [[The silent morning]] |

And one that gives hope: **a living person can still get off, but only at [[The quay]], before the crossing starts.**

## Puzzle rules

| Tier | What it does | Required? |
| --- | --- | --- |
| Loop solution | Prevents the event this loop through presence and action | Always enough to finish |
| Permanent solution | Removes the event from all future loops; physically obvious | Never required, always rewarding |

Permanent solutions answer Twelve Minutes' problem: every loop opening with the same list of chores before anything new can happen. They won't cover everything, but they should take the worst of the repeated setup off the player's hands.

- Information from loop N unlocks action in loop N+1.
- Puzzles work in any order, except where [[#Puzzle chains]] says otherwise.
- Puzzles usually tie several souls together, like Lost: strangers connected from before without knowing it.
- Critical actions get two routes, so the player can't hard-lock.
- Include at least one trap of mercy.
- Decide the truth of every connection before writing its clues.

**Souls**

- Resolving a soul is a key, not a reward: a resolved soul shows or says something they couldn't before.
- Resolution changes what a soul says and how they face the sinking.
- Souls don't leave the ship during play. [[The Hiker]] does, because he isn't dead.

## The ship

| Room | Who | Connects to |
| --- | --- | --- |
| [[Lounge]] | Elder, Groomsman, Businessman, Kiosk Worker | Toilet, Lounge roof, Outer deck |
| [[Toilet]] | — | Lounge |
| [[Outer deck]] | Smoker | Lounge, Car deck |
| [[Lounge roof]] | Hiker | Lounge, Bridge |
| [[Bridge]] | Captain Henrik | Lounge roof |
| [[Car deck]] | Deckhand, Joyrider, Motorhome couple | Outer deck |
| [[The quay]] | Everyone, queuing | Car deck, by the ramp. Only in [[The fake ending]] and before T+0 |

## Cast

**Operators** (self-aware, not dead): [[The Elder]] (Hades), [[The Deckhand]] (Charon), [[The Kiosk Worker]].

**Crew, as a punishment:** [[Captain Henrik]]. He still counts as a soul.

**Souls:** [[The Groomsman]], [[The Businessman]], [[The Smoker]], [[Captain Henrik]], [[The Joyrider]], [[The Motorhome Couple]], [[The Hiker]] (alive, in a coma).

**The player:** [[The Player]].

## Baseline timeline

What happens with no player input. The empty-loop test asserts this; every new chain adds a line. Where everyone is in between: [[Schedules]]. Lines marked *(not built)* aren't in the test yet.

- **T+0** Dawn departure. Light warm, fog thin. The player wakes in the lounge. The coffee is already poured *(not built)*.
- **T+60** A gull lands on the outer deck's railing. See [[Outer deck]].
- **T+120** The Deckhand opens his panel and turns the weather up, if nobody can see him *(not built)*.
- **T+240–280** The Businessman takes a toilet break, then goes back to pacing. He puts his briefcase down for it *(briefcase not built)*.
- **T+300** The Smoker enters the lounge and shoots the Businessman, every loop. The loop resets.
- **T+300, once the gun is overboard** She walks in all the same and they dance. The Deckhand comes up and mops around their feet *(not built)*.
- **T+340** The final minute begins: list, sliding cups, hull noise, horn. The people stay calm.
- **T+~380** Henrik flees the ship in the lifeboat.
- **T+400** The ship sinks.

Because the shooting is in the baseline, the player never sees the sinking until they've prevented it. That's intended.

## Puzzle chains

| # | Chain | Souls | Loop solution | Permanent solution |
| --- | --- | --- | --- | --- |
| 1 | [[Groomsman - the toilet]] | Groomsman, Businessman, Smoker | Make sure the toilet is occupied when he wakes | — |
| 2 | [[Smoker - the gun]] | Smoker, Businessman | Take the gun, or get him into the toilet | Throw the gun overboard |
| 3 | [[The newspaper]] | Smoker, Businessman | Show her the paper | — |
| 4 | [[The mirror]] | Kiosk Worker | Fog the mirror, read the menu board | — |
| 5 | [[The tickets]] | Hiker, Motorhome Couple | Match the motorhome's slip and clock, give the Hiker his glove | He keeps the glove |
| 6 | [[The quiet spot]] | Motorhome Couple, Deckhand | Stand where the hum goes silent | — |
| 7 | [[The fake ending]] | Henrik, Deckhand | No shooting, no storm, Henrik at the wheel | — |
| 8 | [[The passenger list]] | Henrik | Fill in the names | — |
| 9 | [[Bleeding Heart]] | Smoker, Groomsman | Mention the plant to the Smoker | — |
| 10 | [[The briefcase]] | Businessman, Smoker | Open it with the date, bring her the warnings | — |
| 11 | [[The two halves]] | Joyrider, Groomsman, Hiker | Match the two halves of the ticket | — |
| 12 | [[The song]] | Joyrider, Groomsman | Give the kid the speech | — |
| 13 | [[Deckhand's panel]] | Deckhand | Get the screwdriver, open the panel | — |
| 14 | [[The scarf lock]] | Elder | Enter the tally, one try a loop | — |
| 15 | [[Before the start]] | Deckhand | Wind the watch and push past T+0; take the coffee pot | — |
| 16 | [[Off at the quay]] | Hiker | His ticket has no time, so he can walk off | He's gone from every later loop, and the song with him |
| 17 | [[The silent morning]] | Everyone | Do right by everyone with no coffee poured | — |

Two more notes feed these: [[Noise]] (what wakes the Groomsman) and [[The chip]] (his sobriety chip).

**What has to come first**

- **The fake ending (7)** needs the shooting stopped.
- **The briefcase (10)** needs the date from the newspaper, and 06:40 only means something once the player knows about the tickets.
- **13 to 16** run in order.
- **The silent morning (17)** needs the Hiker gone, the coffee pot, the warnings, the speech and the finished passenger list.

The dependencies are drawn in [[Puzzle dependencies.canvas|Puzzle dependencies]].

## Narrative arc

| Act | What the player is trying to do | What they find out | Loops, roughly |
| --- | --- | --- | --- |
| 1. The shooting (1–3) | Stop a murder | Why she does it | 8 |
| 2. The sinking (4–7) | Get the ship to shore | Everyone is dead, and there is no shore | 7 |
| 3. The passengers (8–12) | Find out who everyone is | You're one of them | 8 |
| 4. The silent morning (13–17) | Give them one loop they'll remember | What it takes to leave | 6 |

**The slow dance, the mopping, the calm.** What the player sees after T+300 once the gun is gone. Her body has made that walk so many times that it does it without her. The Deckhand mops the clean floor where the body would have been, because it's next on his round whether it happened or not. The ship goes down and people finish their coffee; only Henrik runs.

**Telling her.** The end of act 3. Once the player knows how he died (10) and whose brother he is (12), he can tell the Smoker who he is. She has forgotten her husband's face. Shown the warnings and the photo, she almost believes him; then the ship sinks, and next loop she doesn't know him. It ends the same way every time.

### Ending

It must feel surreal and dreamlike.

1. **The last loop.** After [[The silent morning]] the player wakes and the seat opposite, empty in every other loop, has Karin in it. Everyone remembers. There's nothing left to solve: walk through the ship and see them. Each soul's last moment is in their note.
2. **The railing.** The same two choices as always, lean or jump. They jump together. There's no splash: they fall slowly through the sea as if it were air, and land in the Elder's rowboat on still water. She sits across from them without her knitting, and the Deckhand rows. Far above, the car's music is still playing, fainter, until the song finally ends. Credits roll over the boat, still crossing.

**Why it works this time:** Karin knows who he is. He's been claimed, so the sea doesn't give him back.

**Care:** two people jumping off a ship together can look like suicide. It has to feel like a dream from the first second: slow, weightless and unafraid.

## Vignettes

- Every clue needed to progress lives in the base layer: dialogue, notes, objects, photos.
- Vignettes are a bonus layer, off the boat, decided per soul: full playable scene, still image with sound, or text only.
- Vignettes pause the loop. The player returns at the same second; something has shifted.
- [[The Elder]] appears in every memory, including found photos, so it survives if vignettes are cut.

## Vertical slice

- One full loop on the ship model, with roof cutaways and click-to-move.
- The [[Groomsman - the toilet]] and [[Smoker - the gun]] chains.
- Debug tools: jump to any second, set flags by hand, fast-forward.

See [[Tech notes]].

## The greybox

Built act by act, with strangers playing after each of the first three. The epics and stories are in [[The whole game in greybox]]. [[The quiet spot]] and [[The passenger list]] wait until after it.

## Glossary

- **Soul:** a passenger or crew member who doesn't know where they are. All dead but the Hiker.
- **Operator:** one of the self-aware crew who run the crossing: the Elder, the Deckhand and the Kiosk Worker.
- **Loop:** one 400 s crossing, from waking in the lounge to the reset. The story document says "crossing".
- **Calm loop:** a loop where the Deckhand didn't turn the weather up.
- **Chain:** a puzzle, usually tying several souls together.
- **Loop solution:** prevents an event for this loop only. Always enough to finish.
- **Permanent solution:** removes an event from every future loop. Never required.
- **Trap of mercy:** a fix that looks kind and might not be, such as throwing the Smoker's gun overboard.
- **Fact:** something the player knows. Survives the reset.
- **World flag:** a permanent change to the ship. Survives the reset.
- **Resolution:** a soul coming to terms with their death. It changes what they say and how they face the sinking.
- **Vignette:** a bonus scene off the boat, from a soul's memory. Pauses the loop.
- **The final minute:** T+340–400, the sinking, fully playable.
- **The fake ending:** a docking that looks like the end of the game, and isn't.

## Open

- **[[Smoker - the gun]]:** is the jacket the right way to get the gun for good? Leave it as built until strangers have played act 1.
- **[[The silent morning]]:** does what the player got right stick until the next loop, or must it all be done in one? The greybox lets both be played.
- **[[The passenger list]]:** how the player learns each name (through conversation or the newspaper), and what marks each line.
- **[[The Kiosk Worker]]:** what happens when the player drinks a coffee, beyond making the next loop a first waking?
- **Length.** If every loop ran to the end, the four acts would take a bit over three hours. Only a playtest will tell. If it drags, cut the scarf lock first (put the key in the panel), then the bleeding heart.

Smaller open questions live in each note's own Open section.
