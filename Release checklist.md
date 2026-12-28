# Release checklist

Everything between now and launch, in order. What to show and what never to show is in [[Marketing]]. What to build is in [[The whole game in greybox]] and [[TODO]]. This note only says what has to be true by when.

**A draft by Claude for Thomas to change.** The dates marked **Valve** are fixed. Every other date is counted back from them, and assumes the June 2027 Next Fest.

*(phone)* means it needs no computer.

The building stages end in a gate: an honest yes or no. A no means doing what's written under **If it slips**, not making the stage longer.

## The dates that don't move

| Date | What | Set by |
| --- | --- | --- |
| 15 March | Store page in for review, with room for one rejection | Counted back from 25 April |
| 25 April | Last day to register for Next Fest. The store page has to be public by then | Valve |
| 3 May | Valve picks up trailers for the official Next Fest trailer | Valve |
| 17 May | Demo and store page in for review, to be in the Press Preview | Valve |
| 31 May | Last day to submit everything else for review | Valve |
| 3 June | Press Preview starts | Valve |
| 14–21 June | Next Fest | Valve |

A game gets **one** Next Fest, ever. If the full game won't be close behind the demo, wait for October instead and move everything in the table.

## The hours there are

Counted from 28 December, with no weeks off taken out.

| By | Date | Weeks | At 20 hours | At 30 hours |
| --- | --- | --- | --- | --- |
| Store page in for review | 15 March | 11 | 220 | 330 |
| Demo in for review | 17 May | 20 | 400 | 600 |
| Next Fest starts | 14 June | 24 | 480 | 720 |

## 1. Decide

- [ ] The name *(phone)*
- [ ] Search the name on Steam, itch.io, the web and the trademark registers *(phone)*
- [ ] Claim the name on X, Bluesky, Reddit, YouTube and a domain *(phone)*
- [ ] June or October Next Fest *(phone)*
- [ ] Publish as a person or a company. The name on the bank account has to match the one Steam gets *(phone)*
- [ ] The hook, in one sentence *(phone)*
- [ ] What counts as a success: the least you'd be happy with, and the dream, in money and in copies *(phone)*
- [ ] Which days. The budget is 20–30 hours a week: plan on 20, and put anything above that into polish, never into new ideas *(phone)*
- [ ] A cut list, written now while it's painless: what goes first if time runs out. [[GDD#Open]] has a start *(phone)*
- [ ] Price range *(phone)*
- [ ] Platforms and languages at launch *(phone)*
- [ ] The look: [[Decide the art style]], through [[A painted lounge]]
- [ ] Optional: look into a grant or a publisher. A publisher will want a short pitch, 60 seconds of footage and wishlist numbers *(phone)*

**Done when** the name and the look won't change again.

**If it slips:** go ahead with everything but the art. A late name holds up the logo, and a late look holds up the whole page.

## 2. Act 1, good enough for strangers

- [ ] Epic 1 in [[The whole game in greybox]]
- [ ] Real lines for the Smoker, the Groomsman, the Businessman and the Elder *(phone)*
- [ ] First sound pass from the [[Sound list]]: the sea, the rain, footsteps, the horn, the shot
- [ ] The [[Lounge]] in its final look, with the five people in the trailer
- [ ] The shot: she visibly draws the gun, everyone freezes, silence
- [ ] [[The slice, played by strangers]]

**Done when** three strangers have played act 1 without help, and what stopped them is fixed.

**If it slips:** up to three weeks on the part that failed, then simplify it.

## 3. The store page

**Steam account.** Start early: these take calendar time, not work.

- [ ] Sign up on Steamworks, sign the two agreements
- [ ] Pay the app fee, $100. The game can't be released until 30 days after
- [ ] Bank details, tax form, identity check. The tax check alone takes 2–7 business days
- [ ] Create the app. The name can still change here

**Art**

- [ ] Logo, readable at 120 × 45
- [ ] Main art. Hire someone, or paint it
- [ ] Header capsule, 920 × 430
- [ ] Small capsule, 462 × 174, almost all logo
- [ ] Main capsule, 1232 × 706
- [ ] Vertical capsule, 748 × 896
- [ ] Library capsule, 600 × 900
- [ ] Library header, 920 × 430
- [ ] Library hero, 3840 × 1240, no words
- [ ] Library logo, on its own
- [ ] Icon, also the favicon and the profile picture
- [ ] At least five screenshots, 1920 × 1080 or larger, from the real game
- [ ] Some screenshots with no violence, marked as suitable for all ages

**Text and video**

- [ ] Short description, with the hook *(phone)*
- [ ] Long description *(phone)*
- [ ] Tags, chosen by looking at similar games *(phone)*
- [ ] System requirements
- [ ] The trailer, about 60 seconds, opening on the game ([[Marketing]])

**Submit**

- [ ] The content survey: violence, themes, and generative AI. The AI part covers what players see in the game **and** on the store page, so go through the models Claude's scripts built, and any text or art it made
- [ ] Check that the name is the same everywhere. It locks when the page passes review
- [ ] Mark as ready for review, by 15 March
- [ ] Once it passes, press Post as Coming Soon

**Done when** a stranger can wishlist the game.

**If it slips:** go live with a short teaser instead of the full trailer. Never with greybox screenshots.

## 4. Being seen

- [ ] Social accounts set up with the icon and a banner *(phone)*
- [ ] Two weeks of posts ready before the first goes out *(phone)*
- [ ] One clip or post a week from the day the page is live
- [ ] A list of 60–100 creators who play short, eerie story games. Mid-sized channels answer emails; the big ones find you through them *(phone)*
- [ ] Write to them three times: when the demo is out, at Next Fest, and with keys before launch
- [ ] A press kit: description, screenshots, trailer, logo, contact, and a line asking people not to give away the story in titles or thumbnails
- [ ] A one-page website, or a link straight to Steam
- [ ] Only music you own or have paid for, so every video can earn money
- [ ] Look through Steam's themed fests for one that fits, and the autumn horror event *(phone)*

## 5. The demo

- [ ] Act 1, from the first waking to the first time someone gets past 06:45
- [ ] It ends on the lean and the title, with a wishlist button
- [ ] A player who stops the shooting early still gets the reason why ([[Marketing#Open]])
- [ ] Settings: volume, window size, text size
- [ ] Debug keys and the wheel zoom are off
- [ ] Saving works, and quitting never loses more than the loop
- [ ] It runs on a computer that has never had Godot on it
- [ ] Five new strangers play it start to finish
- [ ] It counts, without names, how far people get, how many loops they take and where they quit
- [ ] Play it through Steam itself for at least five minutes in the week before submitting: Valve checks
- [ ] Decide when it goes public: at Next Fest, or some weeks before so there's time to fix it. Steam tells people who wishlisted the game once, when the demo comes out, so not with a broken build
- [ ] Submit the demo build and its store art, by 17 May
- [ ] First email to the creator list, the day it's public

**Done when** the demo is approved. Only fixes go in after that.

**If it slips:** cut what's in it before you cut the testing. If it can't make 17 May, take October.

## 6. Next Fest

- [ ] Register, by 25 April
- [ ] Best trailer on the store page, by 3 May
- [ ] A burst one or two days before it starts: a clip, a Reddit post, any creator video you can line up
- [ ] Second email to the creator list
- [ ] Demo live before 14 June, 10:00 Pacific
- [ ] During the week: fix bugs fast, answer everyone, stream it once
- [ ] Write down wishlists before and after, how long people played, and where they stopped

## 7. The whole game

- [ ] Epics 2 to 6 in [[The whole game in greybox]], with strangers after acts 1, 2 and 3
- [ ] Someone who isn't Thomas plays from the start to the credits
- [ ] Cut what drags, in the order in [[GDD#Open]]
- [ ] The rest of the cast: the [[Model list]]
- [ ] The rest of the rooms in the final look
- [ ] All the lines, in Thomas's words
- [ ] The rest of the [[Sound list]], and [[The wake-up song]]

**Done when** the whole game can be played from start to credits, and nothing new goes in. New ideas go in [[Ideas]], for after launch.

**If it slips:** cut from the cut list. Never add something to make up for what's missing.

## 8. Finish it

- [ ] Five to eight new people play the whole game, some of them at home through an invite-only Steam Playtest
- [ ] Bugs fixed, worst first
- [ ] Final sound mix
- [ ] Runs well on an old laptop, and on a Steam Deck if you want the badge
- [ ] Everything can be followed with the sound off
- [ ] Text can be made bigger, and nothing depends on colour alone
- [ ] A content note: gun violence, drowning, death, alcohol
- [ ] Someone you trust checks that the jump at the end feels like a dream and not like dying ([[GDD#Ending]])
- [ ] Achievements and cloud saves
- [ ] Translations, if any. The store page and menus are cheap to do even if the game itself stays in English

**Done when** you can play it twice in a row without meeting a bug you'd be embarrassed by.

## 9. Launch

- [ ] Pick a date that avoids the big Steam sales and any huge release
- [ ] Final build in for review at least five weeks before. Reviews take up to 12 business days, and it may take two
- [ ] Price set, with a launch discount if you want one
- [ ] The store page has been public for at least two weeks
- [ ] Announce the date, about two months ahead
- [ ] Launch trailer
- [ ] Keys to creators and press, two weeks before. That's the third email
- [ ] Press the button yourself, early in the day and early in the week
- [ ] Be online all day

## 10. After

- [ ] A patch in the first week
- [ ] Answer reviews, good and bad
- [ ] Thank-you posts with clips players made
- [ ] One page on hours against the plan, wishlists against sales, and what you'd cut sooner

## Testing, all the way through

The game is about working things out, so someone who has never heard of it is worth more than anything else here. Nobody can see the first shot for the first time twice.

- [ ] Line up about 25 strangers for the whole project: 3 to 5 for act 1, 5 for the demo, 5 to 8 for the full game, and the rest spread over the acts
- [ ] Use friends for feel (clicking, walking, reading the text), strangers for the story

**How to run one**

- Say nothing except "play until you want to stop". No thinking out loud.
- Record the screen, and their face if they agree.
- Afterwards, ask them to retell the story as if to a friend. Then ask open questions: "What do you think the cups were for?", never "Did you notice the coffee?"
- Fix what they miss by moving things, framing, light and sound before adding words.

**What they should work out.** A mystery everyone solves is too loud, and one nobody solves is broken. How many should get each one is a guess to argue with.

| What | When | Who should get it |
| --- | --- | --- |
| The morning repeats, and the shot can be stopped | Act 1 | Everyone |
| She does it because of her husband | Act 1 | Most |
| The coffee makes them forget | Act 2 | Most |
| Everyone aboard is dead | Act 2 | Nearly everyone |
| The player is her husband | Act 3 | Nearly everyone, and hardly anyone before |
| The grandma isn't a passenger | Any time | A few, early on |

## Every week

- A build that runs from start to end, and a 30-second capture. The capture is that week's post.
- One hour of marketing from the day the store page is live. Never saved up for the last month.
- One day off.

**Once a month:** compare hours spent with hours planned. Anything far over loses something from the cut list that same day.

## Open

- June or October? Claude's proposal: aim for June with act 1 as the demo, and launch the full game in the autumn. Check on 15 March: if the look isn't decided and the store page isn't in for review, move to October without arguing about it.
- Who makes the main art, and what does it cost?

## Sources

Steam's rules change, so check these before relying on a date.

- [Next Fest, June 2027](https://partner.steamgames.com/doc/marketing/upcoming_events/nextfest/june_2027)
- [Getting started on Steam](https://partner.steamgames.com/doc/gettingstarted/onboarding)
- [Store and library art sizes](https://partner.steamgames.com/doc/store/assets)
- [Changing the name](https://partner.steamgames.com/doc/store/editing/name)
- [Content survey](https://partner.steamgames.com/doc/gettingstarted/contentsurvey)
- [Review times, November 2026](https://gamerheadlines.com/valve-steam-review-delays-12-business-days-pre-release-checklist/)
