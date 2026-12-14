---
type: task
tags: [task]
---

# The ship moves

Split from [[Sound and ambience]]. The ship is mostly still, so it feels dead. Make something move wherever the player stands. All flavour, nothing hangs on it, and all of it worked out from the loop second, so ×10, a held clock and a jump are right for free, and every loop looks the same.

- [ ] **Chimney smoke** from both chimneys (`Chimney_Left_Pipe*`, `Chimney_Right_Pipe*` in the shell). A shader on a mesh, its time the loop second, not particles (particles step from the last frame). It drifts the way the deck fog drifts, thickens with the weather, and leans with the list in the final minute.
- [ ] **The radar** turning. The mast already has two scanners, but they're joined into the `Mast` mesh in `art/work/Ferry/Ferry.blend`: split each into its own object with its pivot on its pedestal (`Mast_Radar1`, `Mast_Radar2`), export, and turn them at different speeds. The screen on the bridge console (`BridgeConsole_Radar`) sweeps in step with one of them.
- [ ] **Lamps swaying.** The lounge's pendants and the deck lanterns hang plumb while the ship rolls under them, a beat behind the roll, so they swing more as the swell builds and hang over in the final minute. Worked out from Afloat's roll at the loop second.
- [ ] **Gulls behind the ship.** Two or three gliding off the back, now and then flapping, on paths worked out from the loop second; fewer as the fog thickens, gone in the final minute. The gull model (from [[A tinkerable ship]]) gets its wings on their own pivots.
- [ ] **The wake:** a foam trail off the back of the ship, on the sea.
- [ ] **The bridge's wipers**, sweeping faster as the rain builds.
- [ ] **The Smoker's cigarette smoke**, a thin wisp from the ember while she smokes.

Rules that apply: Afloat alone moves the ship, so everything here moves inside it. Room visibility alone sets a lamp's energy, so swaying moves the lamp and its light, never its brightness. New models follow the art rules (palette, primitives, `art/work/` master).

**Done when** standing anywhere on the ship, something is moving; each piece is in its room's README; the empty-loop test checks one of them is where the loop second says (the radar's angle); and a look capture before and after differs only where things now move: look at the shots.

## Notes

- Strike anything off the list that isn't wanted before starting.
