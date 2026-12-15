---
type: task
tags: [task]
---

# The ship moves

Split from [[Sound and ambience]]. The ship is mostly still, so it feels dead. Make something move wherever the player stands. All flavour, nothing hangs on it, and all of it worked out from the loop second, so ×10, a held clock and a jump are right for free, and every loop looks the same.

- [x] **Chimney smoke** from both chimneys (`Chimney_Left_Pipe*`, `Chimney_Right_Pipe*` in the shell). A shader on a mesh, its time the loop second, not particles (particles step from the last frame). It drifts the way the deck fog drifts, thickens with the weather, and leans with the list in the final minute.
- [x] **The radar** turning. The mast already has two scanners, but they're joined into the `Mast` mesh in `art/work/Ferry/Ferry.blend`: split each into its own object with its pivot on its pedestal (`Mast_Radar1`, `Mast_Radar2`), export, and turn them at different speeds. The screen on the bridge console (`BridgeConsole_Radar`) sweeps in step with one of them.
- [x] **Lamps swaying.** The lounge's pendants and the deck lanterns hang plumb while the ship rolls under them, a beat behind the roll, so they swing more as the swell builds and hang over in the final minute. Worked out from Afloat's roll at the loop second.
- [x] **Gulls behind the ship.** Two or three gliding off the back, now and then flapping, on paths worked out from the loop second; fewer as the fog thickens, gone in the final minute. The gull model (from [[A tinkerable ship]]) gets its wings on their own pivots.
- [x] **The wake:** a foam trail off the back of the ship, on the sea.
- [x] **The bridge's wipers**, sweeping faster as the rain builds.
- [x] **The Smoker's cigarette smoke**, a thin wisp from the ember while she smokes.

Rules that apply: Afloat alone moves the ship, so everything here moves inside it. Room visibility alone sets a lamp's energy, so swaying moves the lamp and its light, never its brightness. New models follow the art rules (primitives, `art/work/` master).

**Done when** standing anywhere on the ship, something is moving; each piece is in its room's README; the empty-loop test checks one of them is where the loop second says (the radar's angle); and a look capture before and after differs only where things now move: look at the shots.

## Notes

- Thomas kept the whole list.
- **The fading:** room visibility now fades a shader material too, if its shader declares `fade_dark` and `fade_alpha` (`ship/fader.gd`). The smoke, the wake and the radar screen use it, so they go dark and see-through with their room like everything else.
- **Smoke:** one shader for the chimneys and the cigarette (`ship/exterior/smoke.gdshader`), rebuilt in world space each frame: it rises straight up however the ship tilts, and is blown back along the ship by the deck fog's drift. Pale grey: a dark plume vanished against the sea. From the outer deck the camera-side chimney's smoke drifts over the deck; `chimney_smoke.tres` has its density, height and bend to tune.
- **Lamps:** only the lounge's four pendants hang. The deck lanterns stand on posts, so there's nothing to swing. The pendants swing a degree or two with the swell, which hardly shows from the camera. In the final minute they hang plumb while the ship lists, so each light pool slides off its table onto the floor on the low side. That shows.
- **Wipers:** four on the middle front panes, parked until T+60, then faster as the rain builds. The camera only sees the front windows from inside, so the bridge's front panes got their own see-through glass (`Bridge_FrontGlass`); the side windows stay opaque. On trial: Thomas to look at it.
- **Gulls:** three, gliding off the stern, flapping only while they climb. They leave at T+170, T+250 and T+320, climbing away astern, so none is left for the final minute.
- **The wake:** on its own plane flat on the sea, under the stern; the sea's shader is untouched.
- **Where nothing moves yet:** the toilet (an isolated room, with no outside showing), and the car deck away from the stern.
- **Look capture**, before (HEAD) and after: the shots that differ are the outer deck and the lounge roof (smoke), the car deck at T+20 (the wake), and the lounge at T+370 (the pendants hanging plumb). Everything else matches.
