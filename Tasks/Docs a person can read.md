---
type: task
tags: [task]
---

# Docs a person can read

`../CLAUDE.md` is about 50 KB of architecture prose written for an agent. Split it:

- A short `README.md` in each `ferry/` folder (the room folders have theirs already): what's here, what to edit, what not to touch, how it connects to the rest, and why it's coded that way.
- `../CLAUDE.md` shrinks to the commands, the hard rules (among them [[Tech notes#Content lives in scenes]]) and pointers to the READMEs.
- The vault follows: [[Model list]] points at the `.blend` masters in `ferry/` instead of the builders, [[Tech notes]]' "Importing the ship" is rewritten for room scenes and layout as nodes, and [[Room visibility]] describes the shell-plus-scene rooms. Design is left as it is.

**Done when** each folder's README says what it holds, `../CLAUDE.md` is commands, rules and pointers, and no vault note describes the old pipeline.
