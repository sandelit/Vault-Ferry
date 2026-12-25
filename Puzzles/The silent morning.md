---
type: chain
status: drafted
cast:
  - "[[The Player]]"
  - "[[The Kiosk Worker]]"
  - "[[The Smoker]]"
  - "[[The Groomsman]]"
  - "[[The Joyrider]]"
  - "[[The Businessman]]"
  - "[[Captain Henrik]]"
  - "[[The Deckhand]]"
rooms:
  - "[[Lounge]]"
  - "[[Outer deck]]"
  - "[[Car deck]]"
  - "[[Bridge]]"
flags:
  - kiosk_worker_gone
tags: [chain]
---

# The silent morning

Puzzle 17, act 4. The finale.

**Souls:** everyone
**Rooms:** [[Lounge]], [[Outer deck]], [[Car deck]], [[Bridge]]

## The problem

The player wakes and there's no song. Nobody is behind the counter and nobody has poured the coffee, so the others remember the loop before. As long as nobody pours, they'll remember this one too.

There are no new clues. The player just has to do right by everyone.

## Loop solution

In almost any order:

1. **Take the coffee pot.** Hold on to it while the ship sinks, and it's in the lost-and-found box next loop, so nobody can pour. Left on the counter, the Deckhand covers the shift, everyone drinks, and the player can try again next loop.
2. **Give the kid the speech,** so the Groomsman wakes up properly. See [[The song]].
3. **Get the warnings.** See [[The briefcase]].
4. **Get to the Smoker before ~T+300.** Give her the warnings, and put the photo back in the paper in front of her. This time she looks at it, and then at the player.
5. **Give Henrik the finished passenger list.** Without coffee, people are frightened when the ship goes down, and he's the only one who can calm them. He stays, and speaks to them over the tannoy. See [[The passenger list]].

The ship sinks one more time, with everybody in the lounge. Then the last loop: [[GDD#Ending]].

## Routes

- **The warnings:** his own toilet break at T+240–280, or hold them while the ship sinks the loop before, so they're in the lost-and-found box. Handing him a coffee still works, but then he forgets.
- **The coffee, the speech, the Smoker, Henrik:** one route each. They repeat what the player has done before.

## Permanent solution

The ending.

## Knowledge paid out

- What it takes to leave.

## Ideas

- The others remembering the loop before can be as small as the Smoker looking at the player a second too long.

## Open

- **All at once, or does it stick?** Whether what the player got right carries over to the next loop, or all five have to happen in one. The greybox carries it over, with a debug switch for all at once, so both can be played before deciding.
- **Henrik without the list.** [[The passenger list]] isn't in the greybox. There, he stays if the player stands beside him.
- The second the Deckhand pours, if the pot is left: `?`.
- What happens if the gun isn't overboard and the player doesn't reach the Smoker in time. She shoots, and this time they both remember it.
- Does it fit in 400 s? Probably, but only a playtest will tell.
