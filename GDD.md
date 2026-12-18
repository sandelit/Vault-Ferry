# Ferry 6:40

The hub. Only decided things live here. Anything undecided goes in [[Ideas]] or the Open list at the bottom.

Related: [[Flags & Facts]] · [[Schedules]] · [[Ideas]] · [[Art & Audio]] · [[Tech notes]] · [[Overview.base|Overview]]

## Overview

A point-and-click time-loop puzzle on a small ferry at dawn. It's purgatory: everyone aboard is dead and doesn't know it, the player included. Hades runs the crossing disguised as a knitting grandma.

| Field         | Value                                              |
| ------------- | -------------------------------------------------- |
| Genre         | Real-time narrative puzzle, time loop              |
| Engine        | Godot 4, 3D, orthographic isometric camera         |
| Controls      | Point-and-click movement, interaction and dialogue |
| Loop length   | 400 s (tunable)                                    |
| Target length | 2–3 hours (tunable)                                |
| Scope         | 6 rooms, about 6 souls                             |

## Pillars

1. **The mundane hides the afterlife.** Purgatory looks like an ordinary early crossing: a vending machine, coffee at the kiosk, a car deck.
2. **Knowledge is the progress.** What the player learns survives the reset. So do a few permanent fixes to the ship, so that a loop doesn't start with the same list of chores every time.
3. **The world has anticipated you.** When the player feels clever, the game was ready for it.
4. **Small and deep.** Depth comes from time, not space: rooms × 400 s × souls × states.

**Tone.** Quiet, specific and restrained. Wounds surface sideways, never dramatically: a small mundane fact (the name of a plant, a mother's windowsill) opens a person more than "are you okay" does. Surreal beats are rare and staged with Kentucky Route Zero restraint: the Elder, Anubis' Abacus, the ending. Under the quiet surface, the loop is horror if you think about it.

## Player goal

- Curiosity is the driver. The player's goal is to understand what's going on: what this ship is, why it keeps sinking, who they are.
- Every puzzle pays out in knowledge. If solving it teaches nothing new, change it or cut it.
- The stated goal shifts across the game: early, "get off the ship" (see [[The fake ending]]); middle, "what's really going on"; late, the player's own truth.

## The loop

The player wakes in the passenger lounge with no idea where they are, among passengers going about their day. They watch the crossing, learn why things go wrong, and act on it next loop.

**Rules**

- **Any death aboard ends the loop.** The sinking, the railing jump, the shooting. One death event drives every reset.
- **The ship sinks at T+400.** The final minute is fully playable, like the music before the sun explodes in Outer Wilds. What it looks and sounds like is in [[Art & Audio]].
- **The cut into waking up is a few seconds at most** once it's old news: the player sees it 20–30 times. The first wakings are longer ([[The Player#On the ship]]).
- **The sea gives things back.** Anything that goes into the sea, thrown off a railing or held when the player goes into the water (a jump, the sinking), is in the lost-and-found box in the [[Lounge]] next loop, wet, and waits there until the player takes it out. Taken, it's an ordinary item again. Every item, no exceptions; a death out of the water (the shot) resets what the player holds.
- **The look is the clock.** The weather worsens across the 400 s: rain and wind pick up, the fog thickens and visibility drops. The player reads the time from that instead of a HUD.

**What persists**

| Layer                    | Examples                                               | Survives reset |
| ------------------------ | ------------------------------------------------------ | -------------- |
| Player knowledge (facts) | Characters' names, what they've told the player        | Yes            |
| Permanent world flags    | Throwing the gun overboard                             | Yes            |
| The lost-and-found box   | Whatever went into the sea, until taken out            | Yes            |
| World state              | NPC positions, who is in the toilet, who holds the gun | No             |

Facts and world flags are booleans. Facts appear as dialogue options only with the person they concern. No journal unless it proves necessary. Full list in [[Flags & Facts]].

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

**One click, one verb.** Every thing does exactly one thing, so a click is enough: a person talks, a loose item is taken, a fixture is worked, and anything else gets a remark from the player (examining). Hovering names the thing. The railing is the one exception, with a choice of lean or jump. Using an item on something is a drag from the inventory.

**Diegetic shortcuts**

- Gaze at the railing to fast-forward.
- Jump overboard to reset.

## Puzzle rules

| Tier | What it does | Required? |
| --- | --- | --- |
| Loop solution | Prevents the event this loop through presence and action | Always enough to finish |
| Permanent solution | Removes the event from all future loops; physically obvious | Never required, always rewarding |

Permanent solutions answer Twelve Minutes' problem: every loop opening with the same list of chores before anything new can happen. They won't cover everything, but they should take the worst of the repeated setup off the player's hands.

- Information from loop N unlocks action in loop N+1.
- Puzzles work in any order.
- Puzzles usually tie several souls together, like Lost: strangers connected from before without knowing it.
- Critical actions get two routes, so the player can't hard-lock.
- Include at least one trap of mercy.
- Decide the truth of every connection before writing its clues.

**Souls**

- Resolving a soul is a key, not a reward: a resolved soul shows or says something they couldn't before.
- Resolution changes what a soul says and how they face the sinking.
- Souls don't leave the ship during play.

## The ship

| Room | Who | Connects to |
| --- | --- | --- |
| [[Lounge]] | Elder, Groomsman, Businessman, Kiosk Worker | Toilet, Lounge roof, Outer deck |
| [[Toilet]] | — | Lounge |
| [[Outer deck]] | Smoker | Lounge, Car deck |
| [[Lounge roof]] | — | Lounge, Bridge |
| [[Bridge]] | Captain Henrik | Lounge roof |
| [[Car deck]] | Deckhand, Joyrider, Motorhome couple | Outer deck |

Not placed yet: [[The Hiker]].

## Cast

**Operators** (self-aware, not dead): [[The Elder]] (Hades), [[The Deckhand]] (Charon).

**Souls:** [[The Groomsman]], [[The Businessman]], [[The Smoker]], [[Captain Henrik]], [[The Kiosk Worker]], [[The Joyrider]], [[The Motorhome Couple]], [[The Hiker]].

**The player:** [[The Player]].

## Baseline timeline

What happens with no player input. The empty-loop test asserts this; every new chain adds a line. Where everyone is in between: [[Schedules]].

- **T+0** Dawn departure. Light warm, fog thin. The player wakes in the lounge.
- **T+60** A gull lands on the outer deck's railing. See [[Outer deck]].
- **T+240–280** The Businessman takes a toilet break, then goes back to pacing.
- **T+300** The Smoker enters the lounge and shoots the Businessman, every loop. The loop resets.
- **T+340** The final minute begins: list, sliding cups, hull noise, horn.
- **T+~380** Henrik flees the ship in the lifeboat.
- **T+400** The ship sinks.

Because the shooting is in the baseline, the player never sees the sinking until they've prevented it. That's intended.

## Puzzle chains

| Chain                      | Souls                          | Loop solution                                  | Permanent solution      |
| -------------------------- | ------------------------------ | ---------------------------------------------- | ----------------------- |
| [[Groomsman - the toilet]] | Groomsman, Businessman, Smoker | Make sure the toilet is occupied when he wakes | —                       |
| [[Noise]]                  | Groomsman, Henrik              | Sound the horn in the window                   | —                       |
| [[Smoker - the gun]]       | Smoker, Businessman            | Take the gun, or get him into the toilet       | Throw the gun overboard |
| [[Bleeding Heart]]         | Smoker, Kiosk Worker           | Not designed yet                               | —                       |
| [[Deckhand's panel]]       | Deckhand, Elder                | Hide, get the screwdriver, open the panel      | —                       |
| [[The scarf lock]]         | Elder                          | Read the scarf's stripe count, one try a loop  | —                       |
| [[The chip]]               | Groomsman                      | Not designed yet                               | —                       |

The dependencies are drawn in [[Puzzle dependencies.canvas|Puzzle dependencies]].

## Narrative arc

1. **A mundane crossing goes wrong.** A murder, a crash, a captain who flees. More to come.
2. **The souls have wounds.** Each is reliving the way they failed someone, or themselves.
3. **The ferry is managed.** The Elder knows; the Deckhand acts as an agent. The watch in his panel keeps the loop running.
4. **The player is one of them.** They were always what they've been watching.

[[The fake ending]] sits somewhere between a third and halfway through.

### Ending

Undecided. The one locked requirement: **it must feel surreal and dreamlike.**

Potential ideas:

- **A: The rowboat.** Once the player has assembled what they are, the jump stops resetting. They fall and keep falling, through a reconstruction of their own drowning: the cold, the stranger, the going-under. Down turns out to be the way across. They land in the Elder's rowboat, Charon rowing, for a still two-hander with the Elder in the spirit of Twelve Minutes. Credits roll over the boat, still crossing.
- **B: Left behind.** The player was a passenger on Henrik's real ship, the one he abandoned. That isn't this ferry. The ending resolves things between them: his lifeboat finally turns around and comes back, or the two of them go down together at the helm. See [[Captain Henrik]] and [[The Player]].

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

## Glossary

- **Soul:** a dead passenger who doesn't know it.
- **Operator:** one of the two self-aware crew who run the crossing, the Elder and the Deckhand.
- **Loop:** one 400 s crossing, from waking in the lounge to the reset.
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

- The ending (see above).
- Who was the player, and how did they die?
- The kiosk coffee: what does drinking it do, beyond making the next loop a first waking? See [[The Kiosk Worker]].
- Does [[The fake ending]] reach a shore at all? Arriving somewhere is one version, not a given.
- **The time puzzle.** A new chain, not designed yet, that the player can't solve until they have the panel's watch: the only way to make it in time is to roll time back. See [[Deckhand's panel]].
- The lifeboat: launching it empty is allowed, but is it a loop solution (the lifeboat is back next loop, which keeps the reset image and ending B intact) or the permanent way to keep Henrik aboard? See [[Captain Henrik]].
- **Which souls are in scope** for a 2–3 hour game. Leaning: all of them. The Joyrider is the first to cut; the Motorhome Couple are barely in the game, but by far the cheapest to do.
- **Anubis' Abacus** is named in the Tone paragraph as a surreal beat, but nothing else describes it. What is it?

Smaller open questions live in each note's own Open section: [[The Elder#Open|The Elder]] · [[The Groomsman#Open|The Groomsman]] · [[The Hiker#Open|The Hiker]] · [[The Player#Open|The Player]] · [[The Smoker#Open|The Smoker]] · [[Captain Henrik#Open|Captain Henrik]] · [[Groomsman - the toilet#Open|Groomsman - the toilet]] · [[Smoker - the gun#Open|Smoker - the gun]] · [[Deckhand's panel#Open|Deckhand's panel]] · [[The chip#Open|The chip]] · [[The scarf lock#Open|The scarf lock]] · [[The fake ending#Open|The fake ending]] · [[Flags & Facts#Open|Flags & Facts]] · [[Room visibility#Open|Room visibility]] · [[Art & Audio#Open|Art & Audio]]
