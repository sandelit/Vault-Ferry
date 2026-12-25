---
type: chain
status: prototyped
cast:
  - "[[The Smoker]]"
  - "[[The Businessman]]"
rooms:
  - "[[Outer deck]]"
  - "[[Lounge]]"
flags:
  - smoker_opened_up
  - businessman_name
  - smoker_partner_company
  - gun_overboard
tags: [chain]
---

# Smoker - the gun

Puzzle 2, act 1.

**Souls:** [[The Smoker]], [[The Businessman]]
**Rooms:** [[Outer deck]], [[Lounge]]

## The problem

Every loop at ~T+300, the Smoker walks into the lounge and shoots the Businessman. The ship freezes, the Elder stops knitting, and the loop resets. Shocking and motiveless at first. Because it happens every loop, the player never sees the sinking until this is solved.

The shot is heard all over the ship. A player who isn't in the lounge still hears it, sees everyone freeze and wakes up: a mystery, not a random reset. Who fired, and why?

## The connection

His company killed her husband and blamed him for it. How the player finds out is [[The newspaper]]. Saving him was never obviously good.

## Loop solutions

- **Take the gun.** It's in her jacket. When the Groomsman comes to the railing, she drapes the jacket over him (see [[Groomsman - the toilet]]). When her aim is due she comes back to him for the gun, so it has to be taken before then. Finding the pocket empty, she gives up and goes back to the railing: no shot this loop.
- **Send him to the toilet** before T+300. She can't reach him there, gives up and goes back to the railing. Saves him this loop only.

## Standing in the way

The first thing most players will try. It has to be answered, not ignored.

If the player is in the firing line when she's due to shoot: **"Move!"** The player character puts their hands up and steps aside on their own, and she fires. A two-second loss of control, once.

- **Detection is a corridor check** between her stand point and him, at the second she'd fire. A reaction on her act; her schedule doesn't change.
- **It can't be gamed.** No second firing spot, nothing to dance around.
- **It's the first time she speaks to the player,** and it's with a gun.
- **The player is a passenger, not a hero.** A frightened stranger who gets out of the way. It rereads once you know who they are: she points a gun at her own husband and tells him to move.

Considered, not chosen: she won't shoot through you (too cheap a third route); she finds a clear angle (line-of-sight edge cases); a standoff until the sinking.

## Routes

- **Stop the shooting:** two routes, taking the gun or sending him to the toilet. Later a third: bring her the warnings from [[The briefcase]], and she puts the gun down herself.
- **Take the gun:** one route so far, through the jacket on the Groomsman.
- **Learn the connection:** see [[The newspaper]].

## Permanent solution

- **Throw the gun overboard.** `gun_overboard`. It waits in the lost-and-found box, and holds only while the player leaves it there ([[GDD#The loop|the sea gives things back]]). Holding it while the ship sinks does the same. Mercy, or taking the one thing she crossed over to do?
- **She still walks in at ~T+300,** with nothing in her hand. She puts it on his shoulder and they dance to the radio. Not built: today she stays at the railing.

## Knowledge paid out

- There are 100 more seconds after the shot, and they're worse.
- Without the gun, she gives the date her husband died. See [[The briefcase]].

## Open

- **The jacket may not be final.** Getting the gun takes a chain of steps nobody has a reason to try, so it can feel like you just have to know. Leave it as built until strangers have played act 1. Whatever replaces it still has to give the player a way to get rid of the gun for good.
- She should visibly draw the gun from the jacket in the normal shooting, so that a player who sees the jacket on someone else thinks of it.
- The gunshot as the noise that wakes the Groomsman only works if the shot doesn't kill (a miss, a warning shot), because his death resets the loop.
- "Let it happen and watch what it does to her" only works if his death is an exception to the reset rule.
