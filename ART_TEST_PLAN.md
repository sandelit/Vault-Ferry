# Art Test Plan — Ferry Lounge Cutaway (Godot 4.7)

The art test is built and parked in `ferry/art_test/`, beside the greybox ship that is now the main scene. Its root scene is `art_test.tscn` (called `main.tscn` below), and the paths below are inside that folder.

## Goal

Build a small, self-contained look-dev test:

The target look:

- Orthographic camera at ~35–40° pitch looking down into cutaway rooms (no ceilings, dollhouse)
- Greybox/make basic props for the Three connected spaces of a small ro-ro ferry at dawn:
  - **Passenger lounge** (main room): warm wall sconces against a cold blue fill, windows onto a void, rows of bolted seats, booths, the kiosk, the Elder's corner
  - **Toilet**: tiny, claustrophobic, one buzzing fluorescent tube
  - **Outer deck strip**: steel plating, railing, one caged lantern in a huge darkness, fog, the sea barely visible below
- Walls facing the camera are cut low; cut tops render as **solid near-black caps** like a cross-section
- Flat colour per prop plus **one shared triplanar grunge overlay**. No per-prop texturing.
- 4–6 base colours total. Silhouettes that read in one second.
- Heavy grade: desaturated, teal shadows, warm highlights, lifted blacks, film grain, vignette, slight chromatic aberration
- **The grade, fog and fill light animate across a 400 s loop**: the world cools, dims and fogs in as the loop runs. The look itself is the clock.
- Small, plain stand-in characters; rooms the player is not in are dimmed

References: *Static Hour* (Steam 4910010) for the interiors

## Constraints

- A **separate blank project** next to the game (e.g. `art_test/`), so the game's autoloads and loop reset don't interfere.
- Godot 4.7, **Forward+** renderer, **GDScript** only. No addons, no imported assets. The game project `ferry/` is on **4.6** and this look has to port back: avoid 4.7-only APIs where possible and list any that were used.
- All geometry from built-in primitives (`BoxMesh`, `CylinderMesh`, `CapsuleMesh`, `SphereMesh`, `TorusMesh`, `PlaneMesh`, `QuadMesh`, `TextMesh`). Bevels and real props come later (Blender or a recoloured prop pack); that's expected.
- Before using any API you're unsure of, check it against the installed engine version (`godot --version`, `--doctool`, or the class reference). If an API differs from this plan, follow the engine and note the change.
- Keep all tweakable values as `@export` vars or shader uniforms with sensible defaults.
- After each phase, run the project headless (`godot --headless --quit-after 60` or similar) and fix any script/shader errors before moving on.
- Use the godot MCP

## File layout

```
res://
  main.tscn                    # root scene, mostly empty; builder fills it
  scripts/
    level_builder.gd           # @tool, builds rooms, walls, floors, props, lights
    props.gd                   # static funcs: make_seat_row(), make_kiosk(), ...
    stand_ins.gd               # static funcs for NPC silhouettes
    camera_rig.gd
    wall_cutaway.gd            # assigns per-wall cut heights from camera direction
    room.gd                    # Area3D per room, dims lights when player leaves
    player.gd                  # capsule, click-to-move + WASD fallback
    loop_clock.gd              # 400 s clock driving the look (fog, grade, fill)
    flicker.gd                 # fluorescent tube flicker
    debug_keys.gd              # toggles + overlay for look-dev
  shaders/
    grunge.gdshaderinc         # shared triplanar grunge function
    prop_flat.gdshader         # flat colour + grunge, used by every prop
    wall_cutaway.gdshader      # flat colour + grunge + cut + black cap
    sea.gdshader
    deck_fog.gdshader          # fog shader for the deck FogVolume
    post_grade.gdshader
  materials/                   # .tres ShaderMaterials for the palette + grunge_noise.tres
```

## Phase 1 — Project settings

- Rendering method: Forward+
- Window: 1920×1080, stretch mode `canvas_items`, aspect `expand`
- Anti-aliasing: TAA on; MSAA 3D 2x optional
- Shadows: soft shadow filter quality High; positional shadow atlas size 4096
- Set `main.tscn` as the main scene

## Phase 2 — Camera rig (`camera_rig.gd`)

- `Node3D` pivot with a child `Camera3D`.
- Camera: projection **Orthogonal**, pivot rotation `(-37°, 45°, 0)`. Export `pitch` (clamp 35–40 for the real look, allow wider for testing) and `yaw`.
- Place the camera far back along its local +Z (e.g. 40 m), near/far `0.1` / `200`.
- Zoom: mouse wheel changes `size` (min 6, max 24, default 13 — the ship is tight, frame closer than an office), smoothed with lerp.
- The pivot follows the player smoothly (lerp on position).
- **Ship roll:** optional slow sway of the pivot (roll ±0.4°, period ~9 s, sine). Off by default, toggled with **R**. Judge whether it sells "boat" or just makes people seasick.
- **Compare pose:** export `compare_pivot_position`, `compare_pitch`, `compare_yaw`, `compare_size`. Key **C** snaps to it (and stops following the player) so the camera can be matched to the old painted lounge render for side-by-side screenshots.
- Debug key **P** toggles Orthogonal ↔ Perspective with FOV 12° (camera moved farther back so framing roughly matches).

## Phase 3 — Palette and the shared material

### Palette (the 4–6 colour rule)

Six base colours. Every material is one of these, or a **value shift** of one (darker/lighter only, same hue). Emissive light colours don't count. No pure white or pure black albedo.

| Base | Hex | Used for |
|---|---|---|
| Ink | `#111315` | hull, metal frames, trim, seat legs, shadow-side metal. Dominant. |
| Steel | `#56636A` | exterior bulkheads, deck, railing, doors |
| Bone | `#BDB39B` | lounge wall panels, tables, porcelain, shirts |
| Oxblood | `#6E2F2B` | seat upholstery, carpet (darker), the Elder's shawl |
| Sea teal | `#3F5C58` | toilet tile, kiosk front, window glass (much darker) |
| Signal orange | `#C4622D` | life rings, lifejacket locker, extinguisher. Accent only: a handful of objects. |

Emissive colours: sconce amber `#FFB070`, fluorescent `#D2EBDD`, exit green `#33FF77`, cigarette ember `#FF6A2A`.

### Shared grunge (`grunge.gdshaderinc`)

One `NoiseTexture2D` (`materials/grunge_noise.tres`, seamless, cellular or simplex, ~512 px) shared by every material. Sampled triplanar in world space so it never needs UVs and doesn't stretch on scaled boxes.

```glsl
uniform sampler2D grunge_tex : hint_default_white, filter_linear_mipmap, repeat_enable;
uniform float grunge_scale = 0.35;     // world-space tiling
uniform float grunge_strength = 0.35;  // 0 = flat colour, 1 = heavy

float grunge(vec3 wp, vec3 wn) {
    vec3 w = pow(abs(wn), vec3(4.0));
    w /= (w.x + w.y + w.z);
    float gx = texture(grunge_tex, wp.zy * grunge_scale).r;
    float gy = texture(grunge_tex, wp.xz * grunge_scale).r;
    float gz = texture(grunge_tex, wp.xy * grunge_scale).r;
    return gx * w.x + gy * w.y + gz * w.z;
}
```

If the engine supports it cleanly, a **global shader uniform** for `grunge_tex` is an acceptable alternative to assigning the same `.tres` to every material. Note which was used.

### `prop_flat.gdshader`

```glsl
shader_type spatial;
#include "res://shaders/grunge.gdshaderinc"

uniform vec4 albedo_color : source_color = vec4(0.5, 0.5, 0.5, 1.0);
uniform float roughness = 0.85;
uniform float metallic = 0.0;

varying vec3 world_pos;
varying vec3 world_nrm;

void vertex() {
    world_pos = (MODEL_MATRIX * vec4(VERTEX, 1.0)).xyz;
    world_nrm = normalize((MODEL_MATRIX * vec4(NORMAL, 0.0)).xyz);
}

void fragment() {
    float g = grunge(world_pos, world_nrm);
    ALBEDO = albedo_color.rgb * mix(1.0 - grunge_strength, 1.0, g);
    ROUGHNESS = clamp(roughness + (0.5 - g) * 0.15, 0.0, 1.0);
    METALLIC = metallic;
}
```

### Materials (`ShaderMaterial` on `prop_flat`, except walls)

| Material | Base → value | Notes |
|---|---|---|
| wall_lounge | Bone | wall_cutaway shader |
| wall_exterior | Steel | wall_cutaway shader; outside of the superstructure |
| wall_tile | Sea teal | wall_cutaway shader; toilet |
| carpet | Oxblood, ~50% value | grunge_strength ~0.5 |
| upholstery | Oxblood | roughness 1.0 |
| table_top | Bone, ~90% value | |
| frame_metal | Ink | roughness 0.6, metallic 0.2 |
| deck_plate | Steel, ~60% value | grunge_strength ~0.55 (wet, worn) |
| railing | Steel | roughness 0.5, metallic 0.3 |
| tile_floor | Sea teal, ~70% value | |
| kiosk_front | Sea teal, ~80% value | |
| porcelain | Bone, ~105% value | roughness 0.35 |
| glass | Sea teal, ~30% value | roughness 0.12, faint emission driven by the loop clock (Phase 10); `cast_shadow` off |
| safety | Signal orange | |
| hull_dark | Ink | |
| bulb_amber / tube / exit / ember | emissive | StandardMaterial3D with emission is fine here |

## Phase 4 — Props (`props.gd`)

Static functions that return a `Node3D` built from primitives, each with small random rotation/offset params so repeats don't look identical. Everything on a ferry is **bolted down**: seats share frames, tables sit on pedestals, nothing stands loose except bags and cups.

Lounge:
- `make_seat_row(n=4)` — airline-style bench: Ink rail frame on two feet, `n` Oxblood seat cushions and backs with thin gaps, low armrests between seats
- `make_booth()` — fixed table on a single Ink pedestal between two short upholstered benches, set against the window wall
- `make_cafe_table()` — round Bone top on a pedestal, 2–3 simple chairs bolted around it
- `make_kiosk()` — L-shaped counter with Sea-teal front and dark top, a glass display box (glass material), back shelving with rows of small boxes and bottles (value shifts of the palette, not new colours), a coffee machine, a register, a small under-shelf warm strip light (SpotLight3D down, energy ~0.8, range ~1.5)
- `make_potted_plant()` — pot plus a few arched thin boxes as stems, placed on the kiosk counter (the bleeding heart)
- `make_elder_chair()` — low armchair in the corner, a knitting basket (cylinder) with 3 yarn spheres, a side table with a cup
- `make_sconce()` — small Ink wall bracket, half-cylinder Bone shade, emissive bulb, **plus an OmniLight3D**: color `#FFB070`, energy ~1.2, range ~2.6, attenuation ~1.6, shadows on. Mount at 1.7 m between windows, ~2.5 m apart. These are the main lights of the room.
- `make_life_ring()` — Signal-orange `TorusMesh` on a wall bracket
- `make_lifejacket_locker()` — Signal-orange box with a small dark `TextMesh` "LIFEJACKETS"
- `make_extinguisher()` — Signal-orange cylinder on a bracket
- `make_safety_board()` — dark framed board with a pale rectangle (the deck plan); no readable text needed
- `make_exit_sign()` — small emissive green box with `TextMesh` "EXIT" and a weak green OmniLight3D (energy ~0.3, range ~1.5, no shadows)
- `make_bag()`, `make_cup()`, `make_newspaper()` — tiny clutter for seats and tables

Doors and structure:
- `make_bulkhead_door(open=false)` — Steel door slab with rounded-looking corners (inset darker panel), a raised sill/coaming ~0.15 m, two lever dogs. Use for lounge→deck and lounge→toilet.
- `make_occupied_indicator()` — tiny box above the toilet door, red or green emissive (export the state). Puzzle-relevant; it should be readable from the default zoom.

Toilet:
- `make_toilet()` — porcelain box + cylinder bowl, Ink seat
- `make_sink()` — porcelain box on the wall, a dark mirror quad above (glass material)
- `make_fluorescent_tube()` — thin emissive cylinder in a box housing on the wall above the mirror, **plus an OmniLight3D** `#D2EBDD`, energy ~0.8, range ~2.5, shadows on. Attach `flicker.gd`: random short dips (energy × 0.2–0.6 for 0.03–0.12 s, every 2–9 s). The only cold practical indoors.

Deck:
- `make_railing(length)` — Steel posts every ~1.2 m, top rail plus two lower rails (cylinders), a toe plate along the bottom
- `make_deck_lantern()` — caged bulkhead light on the superstructure wall (box housing + a few thin bars), **plus an OmniLight3D** `#FFB070`, energy ~1.6, range ~4.5, shadows on. The one warm light on the deck: the Heartbroken Smoker's spot.
- `make_bollard()`, `make_vent_cowl()` (cylinder + angled cylinder mouth), `make_deck_bench()`, `make_ashtray_bin()`
- `make_exterior_stair()` — a short steel stair stub at the deck's end rising into darkness (the lounge roof is out of scope; the stair just leaves the light)

## Phase 5 — Level (`level_builder.gd`, `@tool`)

- Builds everything under a child `Generated` node on `_ready()` and via `@export_tool_button("Rebuild")`. Generated nodes are not owned by the scene (not saved), so the scene stays tiny and is rebuilt on load. Use a fixed random seed export so layouts are stable.
- With the default yaw, the camera sits on the **+X / +Z** side looking toward −X / −Z. Verify this; if it's flipped, mirror the layout so the deck stays on the camera side.

Layout (lounge floor at y = 0):

```
                  −Z  (far wall: windows onto the void)
  x=0                                                   x=12
  +----------+------------------------------------------+
  |  TOILET  |  booth   booth   booth   booth   | ELDER |
  | 2.2×2.6  |                                  |corner |
  +--door----+    seat row   seat row           +-------+
  |  KIOSK   |    seat row   seat row                   |
  | counter  |                  café   café             |
  +----------+---------door------------------door-------+  z=7  (near wall: cut)
  ============ OUTER DECK  z=7 … 9.6, railing at z=9.6 =============
                (deck runs x = −2 … 14, lantern near x≈9)
                  +Z  (camera side)
```

- **Floors:** lounge carpet plane (12×7), toilet tile, deck plate strip (16×2.6). Add a thin Ink hull edge under the deck's outer lip so the ship has a visible thickness when seen from above.
- **Walls:** real boxes, thickness 0.2, height 2.4. Each wall segment is its own `MeshInstance3D` in group `walls`, with metadata `outward_normal` (Vector3 pointing out of the room it bounds). Openings (doors, windows) are gaps between segments: below-sill, between-window and above-window pieces are separate segments.
  - Window size ~1.1 × 0.8 m, sill at 0.9 m, one between each pair of sconces, on **both** long walls (far wall and near wall). A glass quad sits in each opening.
  - Lounge walls use wall_lounge inside and wall_exterior on the deck-facing outer side (two thin boxes back to back is fine). Toilet walls use wall_tile.
- **Lounge:** 4 booths along the far window wall; 4 seat rows of 4 in two blocks facing the far windows; 2 café tables near the near wall; the kiosk along the −X wall south of the toilet; the Elder's chair in the far +X corner; life ring, lifejacket locker, safety board and an exit sign over each door. Clutter on seats and tables (a bag, a newspaper, cups). Floor mostly empty.
- **Toilet:** toilet, sink, mirror, fluorescent tube, occupied indicator above the door on the lounge side. It should feel almost too small to stand in.
- **Deck:** railing along z = 9.6, lantern on the superstructure wall near x ≈ 9, a bench under it, ashtray bin, two bollards, a vent cowl, a life ring on the railing, the exterior stair stub at x ≈ 13.
- **Sea:** a large plane at y = −3.5 using `sea.gdshader`: Ink-teal base colour, two slow scrolling noise normal maps (one moving with the ship along −X, one diagonal), roughness ~0.2 so the lantern makes a faint broken glint. Fog should swallow it within a few meters.
- Beyond that: nothing. The world outside falls to black.

## Phase 6 — Wall cutaway

### Shader (`wall_cutaway.gdshader`, spatial, `cull_disabled`)

```glsl
shader_type spatial;
render_mode cull_disabled;
#include "res://shaders/grunge.gdshaderinc"

instance uniform float cut_height = 2.4;
instance uniform float dither_fade = 0.0;   // 0 = solid, 1 = fully dithered out
uniform vec4 albedo_color : source_color = vec4(0.74, 0.70, 0.61, 1.0);
uniform float roughness = 0.9;

varying vec3 world_pos;
varying vec3 world_nrm;

void vertex() {
    world_pos = (MODEL_MATRIX * vec4(VERTEX, 1.0)).xyz;
    world_nrm = normalize((MODEL_MATRIX * vec4(NORMAL, 0.0)).xyz);
}

void fragment() {
    if (world_pos.y > cut_height) discard;

    if (dither_fade > 0.0) {
        // 4×4 Bayer ordered dither
        const float bayer[16] = float[](0.0, 8.0, 2.0, 10.0, 12.0, 4.0, 14.0, 6.0,
                                        3.0, 11.0, 1.0, 9.0, 15.0, 7.0, 13.0, 5.0);
        ivec2 p = ivec2(FRAGCOORD.xy) % 4;
        float threshold = (bayer[p.y * 4 + p.x] + 0.5) / 16.0;
        if (dither_fade > threshold) discard;
    }

    if (FRONT_FACING) {
        float g = grunge(world_pos, world_nrm);
        ALBEDO = albedo_color.rgb * mix(1.0 - grunge_strength, 1.0, g);
        ROUGHNESS = roughness;
    } else {
        ALBEDO = vec3(0.015);
        ROUGHNESS = 1.0;
    }
}
```

### Shadow proxies (important)

`discard` also applies in the shadow pass, so a wall cut to 0.4 m stops casting shadows above 0.4 m and the lounge's light floods out across the deck. To keep light coming out **only through the windows and doors**:

- Visible wall mesh: cutaway shader, `cast_shadow = OFF`.
- A sibling **shadow proxy**: same box, plain material, full height, `cast_shadow = SHADOWS_ONLY`.

Result: warm rectangles of window light land on the cold deck plates, which is one of the shots this test is for. Glass quads have `cast_shadow = OFF` so light passes through.

### `wall_cutaway.gd`

- Each frame (or when camera yaw changes), take the camera forward vector flattened to XZ.
- **Mode `cut` (default):** for each wall in group `walls`, if `outward_normal.dot(-cam_forward_flat) > 0.3` (faces the camera), set `cut_height` to **0.4**, otherwise **2.4**. Use `set_instance_shader_parameter`, tween over ~0.25 s.
- **Mode `dither`:** walls stay full height; walls that face the camera **and** sit between the camera and the player (test the wall's AABB against the camera→player segment, or a screen-space distance to the player) tween `dither_fade` to 1.0, others to 0.0. This is the "standard cutaway" the game refactor is considering (refactor item 6); compare it here.
- Add one free-standing structural pillar in the lounge near the camera side, cut at ~1.6 m, to show the black cap clearly.

## Phase 7 — Lighting

- No DirectionalLight (or one at energy ≤ 0.03, cold, shadows off, only to stop full black).
- Practical lights only: lounge sconces, kiosk strip, exit signs, toilet tube, deck lantern, cigarette ember (Phase 11).
- **Cold fill**, shadowless, one per space:
  - Lounge: OmniLight3D `#5F7E96`, energy ~0.2, range ~9, in the far window corner (reads as cold light coming off the windows)
  - Toilet: none beyond the tube
  - Deck: OmniLight3D `#4E6A82`, energy ~0.3, range ~10, out over the water beyond the railing, low
- Fill colour and energy are driven by the loop clock (Phase 10). Practical energies stay roughly constant, so the warm islands get more isolated as the world cools.
- All lights in a space are children of that space's `Lights` node (for dimming in Phase 11).

## Phase 8 — WorldEnvironment and fog

- Background: Clear color, starts `#0B0F14` (driven by the loop clock). Ambient light source Color, `#161E22`, energy ~0.1.
- Tonemap: **AgX** (fall back to Filmic if unavailable), exposure ~1.0 (driven by the loop clock).
- SSAO: on, intensity ~2.5, radius ~0.8, power ~1.5 (seat rows and booth gaps should get dark).
- SSIL: on, moderate intensity.
- Glow: on, a couple of mid levels, intensity ~0.8, bloom low, blend Softlight or Additive. Bulbs, the tube, the ember and the exit signs bloom; walls don't.
- Adjustments: saturation ~0.85, contrast ~1.05.
- **Volumetric fog:** on, low density (~0.01 at T+0, driven by the loop clock), albedo cold grey-blue, `gi_inject` low. Add a `FogVolume` box covering the deck and the space beyond the railing out to ~8 m, using `deck_fog.gdshader` (`shader_type fog`): 3D noise density scrolling along −X with `TIME` (the ship moving through it), denser near the water, thinning toward the deck. The lantern should carve a visible warm halo in it.
  - **Test this with the orthographic camera first.** Godot's volumetric fog has had problems with orthographic projection. If it doesn't work, try the FOV 12° perspective mode (P); if it works there, that perspective camera is a legitimate choice for the game, note it. If neither works, fall back to regular depth/height fog (`fog_enabled`, height falloff so it pools low over the water) and note it.
- Optional toggle: SDFGI. Test it, and if it misbehaves with the orthographic camera, leave it off and note it.

## Phase 9 — Post grade (`post_grade.gdshader`)

`CanvasLayer` (layer 10) → full-rect `ColorRect` with this canvas_item shader. It sits above the 3D view and must not block mouse input (`mouse_filter = IGNORE`, important for click-to-move).

```glsl
shader_type canvas_item;

uniform sampler2D screen_tex : hint_screen_texture, filter_linear_mipmap;
uniform vec3 shadow_tint : source_color = vec3(0.80, 0.97, 1.00);
uniform vec3 highlight_tint : source_color = vec3(1.00, 0.93, 0.83);
uniform float saturation = 0.75;
uniform float black_lift = 0.025;
uniform float grain_amount = 0.05;
uniform float vignette = 0.6;
uniform float aberration = 0.0015;

float hash(vec2 p) { return fract(sin(dot(p, vec2(12.9898, 78.233))) * 43758.5453); }

void fragment() {
    vec2 uv = SCREEN_UV;
    vec2 d = uv - 0.5;

    vec3 col;
    col.r = texture(screen_tex, uv + d * aberration).r;
    col.g = texture(screen_tex, uv).g;
    col.b = texture(screen_tex, uv - d * aberration).b;

    float lum = dot(col, vec3(0.299, 0.587, 0.114));
    col = mix(vec3(lum), col, saturation);
    col *= mix(shadow_tint, highlight_tint, smoothstep(0.0, 0.6, lum));
    col = col * (1.0 - black_lift) + black_lift;

    col *= 1.0 - dot(d, d) * vignette;

    float n = hash(floor(FRAGCOORD.xy) + fract(TIME) * 573.0) - 0.5;
    col += n * grain_amount;

    COLOR = vec4(col, 1.0);
}
```

Shadow tint is pushed slightly more blue than teal (sea, not office). `saturation`, `shadow_tint` and `vignette` are driven by the loop clock.

## Phase 10 — Loop clock (`loop_clock.gd`)

The look is the clock: as the 400 s loop runs, the world light cools and dims and the fog thickens.

- Node with `@export var loop_length := 400.0`, `time`, `speed := 1.0`, `paused := false`. Emits `time_changed(t)`.
- Exported curves/gradients over normalized time `u = time / loop_length`, sampled every frame and applied to the environment, fill lights, glass and post shader:

| Driver | Type | T+0 → T+400 (defaults) |
|---|---|---|
| `fog_density` | Curve | 0.010 → 0.055, easing in after ~T+200 |
| `deck_fog_density` | Curve | 0.4 → 1.2 (FogVolume shader multiplier) |
| `fill_color` | Gradient | `#5F7E96` → `#4A5F78` (colder, bluer) |
| `fill_energy` | Curve | 1.0 → 0.55 (multiplier) |
| `background_color` | Gradient | `#0B0F14` → `#050607` |
| `glass_emission` | Curve | 0.06 → 0.0 (windows lose their last light) |
| `exposure` | Curve | 1.0 → 0.88 |
| `grade_saturation` | Curve | 0.80 → 0.62 |
| `vignette` | Curve | 0.55 → 0.8 |
| `practical_energy` | Curve | 1.0 → 0.95 (warm lights barely change) |

- At `time >= loop_length`, wrap to 0 with a quick fade through black (~0.4 s), the way a reset would feel.
- On-screen label (with the debug overlay): `T+mm:ss`.

## Phase 11 — Player, stand-ins, room dimming

- `player.gd`: `CharacterBody3D`, ~1.75 m, built from a head sphere and a body capsule (muted Steel coat on top, Ink trousers below). **Click-to-move:** left-click raycasts from the camera (`project_ray_origin` / `project_ray_normal`, which work for orthographic) against the floor collision layer and walks in a straight line to the hit at ~1.6 m/s; stop on collision. WASD relative to camera yaw as a fallback. Box collision for walls, seat rows, booths, kiosk and railing; no navmesh needed. Player starts in the lounge aisle.
- `stand_ins.gd`: static NPC silhouettes, no AI, primitives only, palette colours only. Each must be **identifiable in silhouette in one second** at default zoom; that's the test.
  - **The Elder:** seated in the corner chair, short and hunched, Oxblood shawl, knitting (two thin sticks). Slow subtle bob of the hands is enough.
  - **Kiosk Worker:** behind the counter, Bone shirt, Sea-teal apron.
  - **Stressed Businessman:** standing in the aisle mid-pace, tall and narrow, Ink suit, a box briefcase.
  - **Groomsman:** lying across a seat row, Bone shirt, one arm hanging off.
  - **Heartbroken Smoker:** on the deck at the railing under the lantern, leaning, Steel coat. A tiny ember sphere at the hand with an OmniLight3D `#FF6A2A`, energy ~0.3, range ~0.6, no shadows, slow random pulse.
- `room.gd`: each space (lounge, toilet, deck) has an `Area3D` covering its floor. When the player enters, tween that space's lights to their original energy over 0.6 s; spaces the player is not in tween to 15% of original. Store original energies in metadata at startup. Dimming multiplies on top of the loop clock's values; don't let them overwrite each other.

## Phase 12 — Debug keys and overlay (`debug_keys.gd`)

Handle in `_unhandled_input` via keycodes (no input map edits needed):

- **1** post grade on/off
- **2** SSAO on/off
- **3** SSIL on/off
- **4** glow on/off
- **5** cutaway on/off (all walls full height)
- **6** SDFGI on/off
- **7** cutaway mode: cut ↔ dither
- **8** volumetric fog on/off
- **9** grunge on/off (sets `grunge_strength` to 0 everywhere, to judge what it adds)
- **P** ortho / narrow-FOV perspective
- **C** snap to compare pose
- **R** ship roll on/off
- **L** all spaces lit (disable dimming)
- **T** pause/play loop clock
- **[ / ]** scrub loop clock −/+ 20 s; hold **Shift** to run at 20× speed
- **Home** reset loop to T+0
- **F12** screenshot to `user://screenshots/` named with timestamp and loop time (e.g. `lounge_T+0240_2026-10-12_1530.png`)
- **F11** contact sheet: hold the camera still and capture at T+0, T+120, T+240 and T+360 automatically

Corner overlay toggled with **H**: the key list, `T+mm:ss`, FPS, and **prop cost**: number of `MeshInstance3D` nodes, `Performance.RENDER_TOTAL_OBJECTS_IN_FRAME`, `RENDER_TOTAL_DRAW_CALLS_IN_FRAME` and `RENDER_TOTAL_PRIMITIVES_IN_FRAME`. Prop count is the hidden cost of this style, so it should always be visible.

## Phase 13 (optional) — Baked lighting comparison

Only after everything above works, and only if realtime cost is a problem:

- Add a `bake_to_scene` tool button that sets owners so generated nodes save into the scene.
- Add `LightmapGI`, mark static geometry Static with generated UV2, bake **only the sconces and lantern** (they barely change over the loop), keep fill lights and fog dynamic since the loop clock animates them.
- Dimming baked lights won't work; tint/darken per space via a material parameter instead, or skip dimming in the baked version.

## Done when

- The project runs with no errors or warnings in the output.
- From the default camera you see the lounge, the toilet and the deck strip through cut walls, with black caps on cut tops.
- The lounge reads as warm amber pools from the sconces against a cold blue fill, with near-black floor between pools. Windows are the coldest thing in the room.
- The toilet reads sickly and cramped; the tube flicker is noticeable but not annoying.
- The deck reads as one warm lantern in a huge darkness, with fog visible in its halo, warm window rectangles on the deck plates, and the sea only just there.
- All five stand-ins are identifiable by silhouette at default zoom.
- Scrubbing from T+0 to T+400 visibly cools, dims and fogs the scene while the warm practicals hold. The F11 contact sheet shows it at a glance.
- Grain, vignette and the grade are visible; each debug key works; click-to-move works through the post-grade overlay.
- Moving between spaces dims and relights them smoothly.
- A screenshot from the compare pose sits next to the old painted lounge render.

When finished, list:
- deviations from this plan (and any 4.7-only APIs used),
- whether volumetric fog worked in ortho, in narrow perspective, or neither,
- cut vs dither cutaway: which reads better,
- the prop cost numbers for the lounge,
- the values you'd suggest tuning first.
