# CLAUDE.md: the Ferry vault

This Obsidian vault is the design source of truth for *Ferry 6:40*. Start at `GDD.md`, the hub.
The Godot project is `../ferry/`, and its engine conventions are in `../CLAUDE.md`. Design is
decided here and engine facts live there. When a code change alters the intended design, update
the note in the same pass.

## Rules

1. **The GDD holds only decided things.** Anything undecided goes in `Ideas.md` (graded Keen,
   Maybe or Parked) or in a note's `## Open`. When something is decided, move it to where it
   belongs and delete it from `Ideas`.
2. **Skeleton, not invention.** Where a note says "not designed yet", leave it that way. Never fill
   in story, timings or clues beyond what the notes already say without a real design pass with
   the user. Unknown values are written `?`.
3. **One thing per note:** a soul, a room, a chain. Split a note when it grows.
4. **Link everything with `[[wikilinks]]`.** A chain links its souls and rooms, a soul links its
   room and chains. Add new notes to the GDD's tables (ship, cast, chains).
5. **Flag and fact names match the code.** `Flags & Facts.md` is the registry. A new flag goes
   there first, with who sets it, who reads it, and where and when it can be learned.
6. **Seconds live in two places only:** the GDD's baseline timeline and, once built, the schedule
   resources in Godot. `Schedules.md` and the cast notes describe routines in bands and words.
7. **Plain words.** Say left, right, front and back, not port, starboard, bow and aft. Keep notes
   short, and keep the current design only: no dated correction history. Git holds the history.
8. **Ferry is its own game.** Nothing from other projects' story, names or examples goes in here.

## Layout

| Where | Holds | Template |
|---|---|---|
| `GDD.md` | The hub: pillars, the loop, puzzle rules, baseline timeline, glossary, open questions | — |
| `Cast/` | One note per soul, operator, and the player | — |
| `Puzzles/` | One note per chain, plus `Puzzle dependencies.canvas` | `_Templates/Chain.md` |
| `Ship/` | One note per room | `_Templates/Room.md` |
| `Flags & Facts.md` | Every flag, fact and counter, named as in code | — |
| `Schedules.md` | Where every soul is across the loop | — |
| `Ideas.md` | The inbox for anything undecided | — |
| `Art & Audio.md`, `Tech notes.md`, `Room visibility.md` | Look, sound, and engine architecture | — |
| `Model list.md` | Every model to build in Blender, as a checklist | — |
| `TODO.md` | The road to the vertical slice, as user stories | — |
| `Overview.base` | Bases views over the frontmatter below | — |

## Frontmatter (keep exactly these keys)

- **Cast:** `type` (`soul` / `operator` / `player`), `status`, `room: "[[…]]"`, `chains: ["[[…]]"]`, `tags: [cast]`
- **Chain:** `type: chain`, `status`, `cast: ["[[…]]"]`, `rooms: ["[[…]]"]`, `flags: [name]`, `tags: [chain]`
- **Room:** `type: room`, `status`, `visibility` (`isolated` / `open` / `gradient`, from `Room visibility.md`), `tags: [room]`

`status` describes the thing, not the work: `idea → drafted → designed → prototyped → in-game`, or
`cut`. Work is tracked in `TODO.md`.

## Version control

The vault is its own git repo. Commit only when the user asks, with a one-line message.
