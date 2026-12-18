# Art and Asset Pipeline — Laser Escape — The Last Lightkeeper

Owner module: `modules/art-and-asset-pipeline.md`. Dimension/camera semantics: `references/dimension-and-camera-guide.md` (2.5D side-view: 2D gameplay plane with 3D-looking rendered assets and faux depth). Animation/audio IDs: `animation-audio.md`. Generation prompts for every asset: `asset-engine.md`. UI layout/tokens: `screens-and-ui.md`.

Dimension and representation (ASM-015): **2.5D / hybrid** — stylised 3D-looking characters and props authored in a 3D DCC and rendered to sprite sheets; layered 2D side-view stage planes with dynamic light and glow. Runtime is 2D sprites on one fixed gameplay plane (no runtime 3D meshes). **3D asset fields** (mesh, rig, LOD, collision) are `N/A at runtime — sprites are pre-rendered; source 3D files are kept for re-render, but no mesh/rig/LOD/collision ships`.

## 1. Art direction

- **Visual pillars:** (1) *The dark is calm, the light is alive* — deep navy slate world with glow as the only saturated colour. (2) *Every ruin remembers* — present ruins are cool, still and weathered; past states are warm, inhabited and moving. (3) *Soft-worn wonder* — tactile, hand-made-feeling surfaces (brass, stone, glass, thread) in a storybook scale.
- **Five reference adjectives (repeated in every prompt):** **atmospheric, luminous, ancient, wistful, tactile**.
- **Six reference images (described in words — mood board):**
  1. A drowned cathedral nave seen from the side, one amber shaft falling through a broken rose window onto still water.
  2. A half-buried brass orrery in ivy, its rings catching a thin ribbon of cyan light.
  3. A side-view cutaway cliff city at night: stacked stone terraces, tiny warm windows, cool fog banks drifting between arches.
  4. A child's-palm-sized glass prism on dark velvet, splitting a beam into three glowing ribbons.
  5. A rain-slick cobblestone plaza at dusk with a small hooded lamplighter and a long soft shadow.
  6. A great loom weaving golden threads of light into a half-finished tapestry of a city that is fading.
- **Mood board palette mood:** midnight navy `#0B1020` → slate `#1E2740` base; accents amber `#FFC857`, cyan `#5CE1E6`, violet `#B388FF`; past states add gold `#FFD166` and warm cream `#FFF3C4`; echo states add lavender mist `#B388FF` and cyan rim.
- **Shape language:** soft-worn geometry — circles and arcs for light and machinery; diamonds for crystal/prism; worn straight edges and broken silhouettes for ruins; characters have rounded, readable silhouettes with one strong iconic shape each (Lux = lantern-hood teardrop, Mote = spark teardrop, Vey = tall angular cloak, Sera = page-and-thread robe).
- **Material language:** matte ancient stone (low contrast, painted grain), brushed brass (warm specular, amber rim), cut glass/crystal (cyan/violet caustics), woven cloth and thread (soft edges, amber light-thread motifs), paper/parchment (archive), weathered iron (blockers/turrets).
- **Lighting:** in-world glow from beams, receivers, anchors and windows is the primary light. Ambient scene light is cool moonless blue from upper-left; every asset follows the **fixed top-left 45° light** rule of the 2.5D look system (§3). Glow has a soft bloom halo using additive sprites, never a full-screen flash.
- **Scale and silhouette:** gameplay grid 96 px cells at 1080p; characters ~1.6–2.2 cells tall; every gameplay object must read as a silhouette at 96 px and be distinguishable by shape alone (mirror = bright diagonal bar, prism = triangle chunk, receiver = cup/lamp, anchor = ring-window, blocker = jagged mound, shade seal = seam-arch, spectral gate = coloured arch frame with shape badge, mechanism = gear ring, rail mirror = mirror on track, exit gate = tall double-leaf arch).
- **Camera relationship:** orthographic side view of one full room (20 × 11 cells max); background layers are painted from the same side eye-line with deeper atmospheric perspective; foreground layer is intentionally darker, blurred-ish, low-contrast to frame without hiding gameplay.
- **How each chapter looks new (world progression):**

| Chapter | Region | Palette | Motifs | Present-state look |
|---|---|---|---|---|
| CH-01 The Last Spark | Outer Tower District | cool blue-grey `#2A3654`/`#141B2E` + amber spark | watchtowers, broken bridge, ivy arches, hanging chains | Wind-worn ruins, a few surviving lamps |
| CH-02 Forgotten Memories | Archive Quarter | teal `#123F4A` + gold `#FFC857` | half-drowned library terraces, hanging light-threads, shelves of glass "books" | Flooded calm halls, paper-light drifting |
| CH-03 The Broken Spectrum | Prism Catacombs | violet `#3A2A5E` + cyan `#5CE1E6` | crystal veins, refracted caustics, layered veil shards, clockwork rings | Dark crystal caves with a faint violet shimmer |
| CH-04 The Last Light | The Heartspire | deep indigo `#151033` + molten gold `#FFB347`/`#FFE066` | colossal ring-heart, starfield canopy, light ribbons | A dim sleeping ring-heart, embers in the air |

- **Restoration visible:** every completed room connects a light thread on the Journey Map; completed chapters relight the region (windows glow, palette warms, fog thins); past-state effects restore architecture in-room; the epilogue changes the whole map and Heartspire vista (RELIGHT = warm dawn, windows and roofs lit; RELEASE = violet-blue dawn with rising star-memories, towers at rest, one amber lantern).
- **Content to avoid / age appropriateness (13+, family-safe):** no gore, no weapons, no frightening monsters, no horror faces, no erotic content, no real-world religious symbols, no existing IP characters or logos, no gambling/slot/casino imagery, no text baked into art (except the logo lockup), no photorealism, no harsh strobing. Vey is tired and kind, not menacing.
- **Accessibility of the art:** channels are never distinguished by colour alone (shape badge + band pattern + pitch, §4); memory, echo and present states differ by still-frame treatment (golden wash vs violet shimmer vs cool present) not only motion; high-contrast mode adds outlines.

## 2. 2.5D production rules for in-world art (in addition to the UI 2.5D look in `screens-and-ui.md` §4)

- **Gameplay plane:** all gameplay objects, Lux, Mote, beams, shadow rays and VFX are sprites on sorting layers around order 0; background layers at -30/-20/-10, foreground at +20.
- **Depth ordering / occlusion:** far < mid < near < gameplay < foreground < world VFX < UI. Foreground never covers the bottom HUD row or the central 70 % of the gameplay plane at > 35 % opacity.
- **Lighting consistency:** 3D pre-render key light comes from the same top-left 45° as the 2.5D look; baked amber rim on the beam-facing side of brass; real-time beam ribbons, glow overlays and receiver lights are additive 2D sprites so they sit consistently on top of baked art.
- **Shadows:** baked contact shadows 12–24 px soft ellipses (`#050814` 35 %) ground every object; dynamic blob shadows under Lux/Mote (1 sprite, pooled); no real-time shadow maps.
- **Silhouette readability:** 3–4 px `#0B1020` outline on all gameplay sprites; value separation: gameplay sprites 15–20 % lighter than mid-layer backgrounds; backgrounds kept low-contrast (≤ 35 % saturation).
- **Rotation / viewpoints:** only the side view; mirrors and reflective walls ship in both diagonal states; towers rotate by tween in-engine (turntable base stays level); no other viewpoint is ever shown for gameplay objects.
- **Mixed 2D/3D:** none at runtime — everything is a sprite; parallax factors far 0.15 / mid 0.4 / near 0.8 / foreground 1.2 (ASM).

## 3. 2.5D look system (applied)

The game uses 2D art that must read as soft 3D, so every rule in `modules/art-and-asset-pipeline.md` §3 is specified in `screens-and-ui.md` §4 (faux lighting top-left 45°, bevels 6–10 px, 3-layer depth, soft drop shadows, gradients/gloss, 4 px `#0B1020` ink outline, perspective cues, material textures, ≥ 3 background layers + 1 foreground per world, pressed/raised button travel, E0–E3 UI depth stack, consistency guard, accessibility guard). All generated visual prompts repeat those values (see `asset-engine.md` prompt header tokens).

## 4. Channel identity kit (repeated in every beam/gate/badge prompt)

| Channel | Default hex | Colour-blind-safe hex | Shape badge | Band pattern | Beam glow |
|---|---|---|---|---|---|
| White | `#FFF6DC` | `#FFFFFF` | ☀ sunburst | 3 parallel bands | `#FFF3C4` → `#FFFFFF` |
| Amber | `#FFB347` | `#E69F00` | ● circle | dotted `• • •` | `#FFC857` → `#FFE29A` |
| Cyan | `#3FD8E8` | `#56B4E9` | ▲ triangle | chevrons `>>>` | `#5CE1E6` → `#B6F7FA` |
| Violet | `#A97BFF` | `#CC79A7` | ◆ diamond | lozenges `◆◆◆` | `#B388FF` → `#E3D4FF` |

## 5. Asset contract (fields recorded for every asset)

Every production asset records: **Asset ID** (`AST-<AREA>-<NNN>`), **Name**, **Purpose** (screen/room/mechanic), **Dimension** (2.5D for all visual assets; N/A for audio/fonts), **Representation/format** (sprite / rendered sprite / UI / VFX / texture / illustration), **Size/resolution**, **Pivot/origin**, **Import settings** (PPU, filter, compression, atlas, mip maps, 9-slice), **Variants/states**, **Licence/source**, **Acceptance check**, **Generation prompt** (see `asset-engine.md`). 2D fields: transparency, slicing/atlas, 9-slice border, sorting/depth, sheet layout. 3D runtime fields: N/A (see header).

**Global import defaults (ASM):** sRGB; PPU 100 (1 cell = 96 px); filter Bilinear; mobile ASTC 6×6, desktop BC7; UI sprites no mipmaps; backgrounds mipmaps on; atlases: `UI` ≤ 2048² pad 4 px, `Icons` 1024², `Map` 4096², per-chapter `ENV` atlas ≤ 4096²; sprite meshes tight; 9-slice borders as listed. **Naming:** `ui_<group>_<name>_<state>.png`, `map_<name>.png`, `env_c<C>_<layer>.png`, `env_ps_<name>.png`, `env_vig_<slug>.png`, `obj_<name>_<state>.png`, `vfx_<name>.png`, `char_<name>_<anim>.png` (animation sheets `ANM-CHAR-*`), `store_<name>.png`. **Source/licence:** every asset is a generated original owned by the project unless stated; fonts are SIL OFL 1.1 (source-only, `AST-FONT-001/002`); licences recorded in `release-legal.md` licence register. **Placeholder policy:** prototype grey-box sprites are `TEMP-ASSET-*` IDs in-engine and never ship; every `TEMP-ASSET` listed in `test-notes.md` has a replacement mapping to its final `AST-*` ID.

## 6. Asset register

Legend: Rep — `UI` (interface sprite), `SPR` (rendered game sprite), `BG` (background layer illustration), `VFX` (effect sprite/sheet), `IL` (illustration/vignette), `STORE`. All visual assets are **2.5D**; source = generated original (prompt in `asset-engine.md`) unless noted. Import follows §5 defaults; listed pivots override the default bottom-centre (world sprites) / centre (UI).

### 6.1 UI assets (`AST-UI-*`, 55 assets — details in `screens-and-ui.md` §9)

| Asset ID | Name | Purpose | Rep/format | Size px | Pivot / 9-slice | States/variants | Acceptance check |
|---|---|---|---|---|---|---|---|
| `AST-UI-001` | App icon | Launcher/store icon | UI PNG (opaque) | 1024×1024 | centre | 1 | Reads at 48 px: lantern hood + amber beam + prism; no text |
| `AST-UI-002` | Logo lockup | Splash/menu title | UI PNG alpha | 1920×1080 canvas (art 1400×420) | centre | 1 | Marcellus title lockup, readable at 480 px wide; 4 px outline |
| `AST-UI-010` | Primary button — default | Button 9-slice | UI PNG alpha | 512×256 | border 48 | default | Bevel 10 px, amber gradient, 45° light, #0B1020 outline |
| `AST-UI-011` | Primary button — pressed | Button 9-slice | UI PNG alpha | 512×256 | border 48 | pressed | Fill #C99B3E, highlight dimmed, lip reduced |
| `AST-UI-012` | Primary button — disabled | Button 9-slice | UI PNG alpha | 512×256 | border 48 | disabled | #5B6680 flat gradient, no glow, lock-compatible |
| `AST-UI-013` | Primary button — focused | Button 9-slice | UI PNG alpha | 512×256 | border 48 | focused | #7FD8FF 3 px ring + 1 px outer #0B1020 |
| `AST-UI-014` | Secondary button — default | Button 9-slice | UI PNG alpha | 512×256 | border 48 | default | Bevel 8 px slate gradient, border #3D4C74 |
| `AST-UI-015` | Secondary button — pressed | Button 9-slice | UI PNG alpha | 512×256 | border 48 | pressed | #1A2238 fill, dimmed highlight |
| `AST-UI-016` | Secondary button — disabled | Button 9-slice | UI PNG alpha | 512×256 | border 48 | disabled | #5B6680 flat |
| `AST-UI-017` | Secondary button — focused | Button 9-slice | UI PNG alpha | 512×256 | border 48 | focused | #7FD8FF ring |
| `AST-UI-018` | Icon button — default | Round button | UI PNG alpha | 256×256 | centre | default | Bevel 8 px brass-rimmed circle |
| `AST-UI-019` | Icon button — pressed | Round button | UI PNG alpha | 256×256 | centre | pressed | Darkened fill, lip reduced |
| `AST-UI-020` | Icon button — disabled | Round button | UI PNG alpha | 256×256 | centre | disabled | Slate flat, no rim |
| `AST-UI-021` | Icon button — focused | Round button | UI PNG alpha | 256×256 | centre | focused | #7FD8FF ring |
| `AST-UI-022` | Toggle — on | Toggle track | UI PNG alpha | 256×160 | centre | on | Amber track, knob right, bevel 4 |
| `AST-UI-023` | Toggle — off | Toggle track | UI PNG alpha | 256×160 | centre | off | Slate track, knob left |
| `AST-UI-024` | Slider track | Slider 9-slice | UI PNG alpha | 512×64 | border 24 | 1 | Recessed groove, slate |
| `AST-UI-025` | Slider fill | Slider 9-slice | UI PNG alpha | 512×64 | border 24 | 1 | Amber gradient fill |
| `AST-UI-026` | Slider knob | Sprite | UI PNG alpha | 128×128 | centre | 1 | Brass knob, bevel 6, lit top-left |
| `AST-UI-030` | Panel E1 | 9-slice panel | UI PNG alpha | 512×512 | border 56 | 1 | Bevel 6, border #2A3654, soft shadow 0/6/12 35 % |
| `AST-UI-031` | Popup E2 | 9-slice popup | UI PNG alpha | 512×512 | border 64 | 1 | Bevel 8, border #3D4C74, shadow 0/12/24 45 % |
| `AST-UI-032` | Toast E3 | 9-slice tooltip | UI PNG alpha | 512×256 | border 48 | 1 | Bevel 8, border #5A6B9A, shadow 0/16/32 50 % |
| `AST-UI-033` | Memory card frame | Card sprite | UI PNG alpha | 640×800 | centre | unlocked | Gold rim #FFC857, E1, empty interior for live text |
| `AST-UI-034` | Locked card silhouette | Card sprite | UI PNG alpha | 640×800 | centre | locked | Slate silhouette, no text, faint page-star outline |
| `AST-UI-035` | Divider glow line | 9-slice | UI PNG alpha | 512×32 | border 16 | 1 | Thin amber glow line |
| `AST-UI-040`..`059` | Icons: pause, undo, reset, hint(Mote), back, settings, archive, home, close, sound on, sound off, reduced motion, text size, contrast, haptics, lock, check, next arrow, skip, replay | HUD/settings icons | UI PNG alpha | 128×128 each | centre | 1 each | Single weight 8 px rounded strokes, ivory #F4EFE2 with 3 px #0B1020 outline, recognizable at 64 px |
| `AST-UI-060` | Channel badge — White | Badge | UI PNG alpha | 128×128 | centre | 1 | ☀ sunburst on ivory disc, #FFF6DC |
| `AST-UI-061` | Channel badge — Amber | Badge | UI PNG alpha | 128×128 | centre | 1 | ● circle on amber disc #FFB347 |
| `AST-UI-062` | Channel badge — Cyan | Badge | UI PNG alpha | 128×128 | centre | 1 | ▲ triangle on cyan disc #3FD8E8 |
| `AST-UI-063` | Channel badge — Violet | Badge | UI PNG alpha | 128×128 | centre | 1 | ◆ diamond on violet disc #A97BFF |
| `AST-UI-070` | Progress bar frame | 9-slice | UI PNG alpha | 512×64 | border 24 | 1 | Recessed frame |
| `AST-UI-071` | Progress bar fill | 9-slice | UI PNG alpha | 512×64 | border 24 | 1 | Amber→gold gradient with glow |
| `AST-UI-080` | Tutorial hand | Pointer sprite | UI PNG alpha | 256×256 | tip top-centre | 1 | Soft ivory hand with amber cuff, glowing fingertip |
| `AST-UI-081` | Tutorial arrow | Pointer sprite | UI PNG alpha | 256×256 | tail centre | 1 | Amber bounce arrow, 4 px outline |
| `AST-UI-082` | Tutorial highlight ring | Ring sprite | UI PNG alpha | 384×384 | centre | 1 | Tintable white ring, soft glow, hollow centre |
| `AST-UI-083` | Tutorial rotate gesture | Gesture sprite | UI PNG alpha | 384×384 | centre | 1 | Circular two-arrow rotate motif |

### 6.2 Journey Map assets (`AST-MAP-*`, 9 assets)

| Asset ID | Name | Purpose | Rep/format | Size px | Pivot / 9-slice | States/variants | Acceptance check |
|---|---|---|---|---|---|---|---|
| `AST-MAP-001` | Journey Map background | SCR-MENU-02 map | IL PNG | 3840×2160 | centre | 4 region overlays applied in-engine | Side-view cutaway world, 4 distinct regions (tower district → archive → catacombs → heartspire), low contrast, room for 24 nodes |
| `AST-MAP-002` | Node solved | Room node | SPR PNG alpha | 256×256 | centre, squash 0.24 | solved | Lit lantern node, amber glow, distinct shape |
| `AST-MAP-003` | Node current | Room node | SPR PNG alpha | 256×256 | centre, squash 0.24 | current | Brighter amber ring, "next" notch |
| `AST-MAP-004` | Node locked | Room node | SPR PNG alpha | 256×256 | centre, squash 0.24 | locked | Slate unlit lantern, lock notch |
| `AST-MAP-005` | Node finale | Room node | SPR PNG alpha | 256×256 | centre | finale | Prism-heart emblem node |
| `AST-MAP-006` | Memory marker | Archive marker | SPR PNG alpha | 128×128 | bottom-centre | 1 | Golden page-star |
| `AST-MAP-007` | Chapter banner plate | Chapter header | UI PNG alpha | 768×192 | border 48 | 1 per chapter colour tint | Empty plate (text via TMP key), bevel 6 |
| `AST-MAP-008` | Lux map marker | Player marker | SPR PNG alpha | 192×256 | bottom-centre | 1 | Hooded lantern silhouette, amber scarf |
| `AST-MAP-009` | Light-thread connector | Path segment | UI PNG alpha | 256×64 | border 32 | dim / lit (tint) | Glowing thread, tileable 9-slice |

### 6.3 Character static art (`AST-CHAR-*`, 4 portraits; animation sheets are `ANM-CHAR-*` in `animation-audio.md`)

| Asset ID | Name | Purpose | Rep/format | Size px | Pivot | States/variants | Acceptance check |
|---|---|---|---|---|---|---|---|
| `AST-CHAR-001` | Lux portrait | Dialogue/memory card bust | SPR PNG alpha | 512×512 | centre | 1 | Matches Lux identity token; warm eyes, hood, amber scarf, shoulder lamp |
| `AST-CHAR-002` | Mote portrait | Hint popup icon | SPR PNG alpha | 256×256 | centre | 1 | Gold ember core, lavender halo, three orbiting motes |
| `AST-CHAR-003` | Sera portrait | Memory card bust | SPR PNG alpha | 512×512 | centre | 1 | Translucent warm-gold, braided hair, prism glasses, page-robe |
| `AST-CHAR-004` | Vey portrait | Story card bust | SPR PNG alpha | 512×512 | centre | 1 | Tall, slate-violet coat, grey-streaked hair, tired kind eyes, cracked badge, dark-lens staff |

### 6.4 Environment assets (`AST-ENV-*`, 32 assets)

| Asset ID | Name | Purpose | Rep/format | Size px | Pivot | States/variants | Acceptance check |
|---|---|---|---|---|---|---|---|
| `AST-ENV-101` | Ch1 far layer | Outer Tower District backdrop | BG PNG opaque | 3840×2160 | centre, parallax 0.15 | 1 | Distant tower silhouettes in mist, low contrast ≤ 35 % sat; palette navy-slate + faint amber dots |
| `AST-ENV-102` | Ch1 mid layer | Watchtower ruins | BG PNG alpha | 3840×2160 | centre, parallax 0.4 | 1 | Ruined watchtowers, broken bridge silhouette, ivy arches |
| `AST-ENV-103` | Ch1 near layer | Stone arches & parapets | BG PNG alpha | 3840×2160 | centre, parallax 0.8 | 1 | Closer ruins, hanging chains; bottom 30 % clear for gameplay |
| `AST-ENV-104` | Ch1 foreground | Hanging chains, drifting dust | BG PNG alpha | 3840×2160 | centre, parallax 1.2 | 1 | Dark low-contrast framing ≤ 35 % opacity in centre |
| `AST-ENV-105` | Ch1 tileset | Ground/platform/wall tiles | SPR sheet PNG | 768×768 (8×8 tiles of 96) | top-left, PPU 100 | ~20 tiles: ground top/fill, platform, wall, edge trims | Tiles align to 96 px grid; seams invisible; 45° top-left bevel |
| `AST-ENV-201` | Ch2 far layer | Archive Quarter | BG PNG opaque | 3840×2160 | parallax 0.15 | 1 | Half-drowned terraces, distant shelves, teal-gold haze |
| `AST-ENV-202` | Ch2 mid layer | Hanging light-thread library | BG PNG alpha | 3840×2160 | parallax 0.4 | 1 | Library terraces, glass book shelves, hanging golden threads |
| `AST-ENV-203` | Ch2 near layer | Water channels & balustrades | BG PNG alpha | 3840×2160 | parallax 0.8 | 1 | Stone balustrades, calm water reflections; bottom 30 % clear |
| `AST-ENV-204` | Ch2 foreground | Drifting pages & glow spores | BG PNG alpha | 3840×2160 | parallax 1.2 | 1 | Soft framing, ≤ 35 % opacity centre |
| `AST-ENV-205` | Ch2 tileset | Archive tiles | SPR sheet PNG | 768×768 | top-left | ~20 tiles | 96 px grid, wet-stone & inlaid brass trims |
| `AST-ENV-301` | Ch3 far layer | Prism Catacombs | BG PNG opaque | 3840×2160 | parallax 0.15 | 1 | Crystal cavern depth, violet-cyan glow |
| `AST-ENV-302` | Ch3 mid layer | Crystal veins & refracted caustics | BG PNG alpha | 3840×2160 | parallax 0.4 | 1 | Giant crystal clusters, caustic arcs on cave walls |
| `AST-ENV-303` | Ch3 near layer | Veil shards & clockwork rings | BG PNG alpha | 3840×2160 | parallax 0.8 | 1 | Floating shards, half-buried gear rings; bottom 30 % clear |
| `AST-ENV-304` | Ch3 foreground | Floating shard motes | BG PNG alpha | 3840×2160 | parallax 1.2 | 1 | Dark framing ≤ 35 % opacity centre |
| `AST-ENV-305` | Ch3 tileset | Crystal catacomb tiles | SPR sheet PNG | 768×768 | top-left | ~20 tiles | Crystal-edged stone, 96 px grid |
| `AST-ENV-401` | Ch4 far layer | Heartspire canopy | BG PNG opaque | 3840×2160 | parallax 0.15 | 1 | Starfield canopy, indigo depths, molten gold horizon |
| `AST-ENV-402` | Ch4 mid layer | Colossal ring-heart | BG PNG alpha | 3840×2160 | parallax 0.4 | dormant / glowing tint | Great rotating-ring heart silhouette with light ribbons |
| `AST-ENV-403` | Ch4 near layer | Spire terraces & pillars | BG PNG alpha | 3840×2160 | parallax 0.8 | 1 | Tall glowing-vein pillars, terrace floor trims; bottom 30 % clear |
| `AST-ENV-404` | Ch4 foreground | Rising embers | BG PNG alpha | 3840×2160 | parallax 1.2 | 1 | Dark framing ≤ 35 % opacity centre |
| `AST-ENV-405` | Ch4 tileset | Heartspire tiles | SPR sheet PNG | 768×768 | top-left | ~20 tiles | Dark stone with gold veins, 96 px grid |
| `AST-ENV-501` | Memory wash overlay | Full-screen past-state wash | VFX PNG alpha | 1920×1080 | centre | 1 | Warm golden edge vignette + dust specks, centre mostly transparent so gameplay stays readable |
| `AST-ENV-511` | Past bridge span | Past-state object art (PS bridge) | SPR PNG alpha | 1920×1080 overlay canvas (bridge art 4 cells wide at row 9) | bottom-left aligned to grid | intact | Intact warm-gold stone bridge span with lanterns, matches present broken abutments |
| `AST-ENV-512` | Past tower facade | Past-state tower (Ch1 story overlay) | SPR PNG alpha | 1920×1080 | centre | intact | Watchtower with lit windows and banners |
| `AST-ENV-513` | Past archive hall | Past-state archive (Ch2) | SPR PNG alpha | 1920×1080 | centre | alive | Archive hall full of readers and glowing shelves |
| `AST-ENV-514` | Past workshop machine | Past-state machine part (PS machine) | SPR PNG alpha | 512×512 | bottom-centre | restored | Brass machine in working glow |
| `AST-ENV-515` | Past city gate | Past-state city gate (Ch3) | SPR PNG alpha | 1920×1080 | centre | alive | Living city gate with crowds of light-figures, festival lanterns |
| `AST-ENV-516` | Heart ring restored / epilogue vista | Ch4 restorations and ending vista | IL PNG opaque | 3840×2160 | centre | `relight` (warm dawn, windows lit) · `release` (violet-blue dawn, star-memories rising, one lantern) — 2 files | Both variants hopeful and distinct by still-frame treatment |
| `AST-ENV-521` | Echo tile set | Echo platform/bridge tiles | SPR sheet PNG | 384×192 (4 tiles 96) | top-left | 1 sheet | Translucent violet-cyan crystal tiles with lozenge pattern ◆ |
| `AST-ENV-531` | Vignette — The Bridge Keeper's Promise | Memory vignette STB-006 | IL PNG | 1280×720 opaque | centre | 1 | Bridge keeper lighting lanterns on intact bridge |
| `AST-ENV-532` | Vignette — The Archivist's Lesson | Memory vignette STB-012/015 | IL PNG | 1280×720 | centre | 1 | Sera in warm archive hall, turning a page of light |
| `AST-ENV-533` | Vignette — Vey's Last Day | Memory vignette STB-022 | IL PNG | 1280×720 | centre | 1 | Vey younger, hand on the Heart's ring, sorrowful |
| `AST-ENV-534` | Vignette — The First Light | Epilogue vignette STB-031/032 | IL PNG | 1280×720 | centre | relight / release variants | Dawn over relit city or rising memory-stars |

### 6.5 Gameplay object sprites (`AST-OBJ-*`, 36 assets)

| Asset ID | Name | Purpose (OBJ type) | Rep/format | Size px | Pivot | States/variants | Acceptance check |
|---|---|---|---|---|---|---|---|
| `AST-OBJ-001` | Emitter body | Fixed light source (OBJ-001) | SPR PNG alpha | 192×256 | bottom-centre | 1 | Wall-mounted brass lantern-emitter, amber core |
| `AST-OBJ-002` | Emitter glow overlay | Emitter emitting (OBJ-001) | VFX PNG alpha | 192×256 | bottom-centre | 1 | Additive halo, no hard edges |
| `AST-OBJ-003` | Light Tower body | Rotatable emitter (OBJ-002) | SPR PNG alpha | 256×320 | bottom-centre | 1 | Turret-like ancient lantern tower, amber prism lens |
| `AST-OBJ-004` | Facing arrow ring | Tower facing indicator | SPR PNG alpha | 256×256 | centre | 1 | Ring with 4-way arrow marks, ivory on slate, readable at 64 px |
| `AST-OBJ-005` | Mirror — slash state | Rotatable mirror "/" (OBJ-003) | SPR PNG alpha | 192×192 | centre | `/` | Bright diagonal bar bottom-left→top-right, brass frame, glowing face |
| `AST-OBJ-006` | Mirror — backslash state | Rotatable mirror "\" (OBJ-003) | SPR PNG alpha | 192×192 | centre | `\` | Top-left→bottom-right, same lighting rule (pre-lit for both states) |
| `AST-OBJ-007` | Reflective Wall "/" | Fixed reflector (OBJ-004) | SPR PNG alpha | 192×192 | centre | `/` | Ancient polished stone slab with gold inlay diagonal |
| `AST-OBJ-008` | Reflective Wall "\" | Fixed reflector (OBJ-004) | SPR PNG alpha | 192×192 | centre | `\` | As above, mirrored diagonal |
| `AST-OBJ-009` | Prism body | Splitter (OBJ-005) | SPR PNG alpha | 192×192 | centre | 1 | Faceted triangular crystal on brass cradle, inner rainbow hint |
| `AST-OBJ-010` | Prism split glow | Splitter active overlay | VFX PNG alpha | 256×256 | centre | 1 | Three-way additive flare (amber up-straight, cyan right, violet left cues) |
| `AST-OBJ-011` | Receiver — dormant | Channel receiver (OBJ-006/007) | SPR PNG alpha | 192×256 | bottom-centre | dormant | Empty crystal cup on pedestal, slate |
| `AST-OBJ-012` | Receiver — active | Channel receiver (OBJ-006/007) | SPR PNG alpha | 192×256 | bottom-centre | active | Lit crystal cup, amber glow, subtle halo |
| `AST-OBJ-013` | Memory Anchor — dormant | Story anchor (OBJ-008) | SPR PNG alpha | 192×256 | bottom-centre | dormant | Ring-window arch with dim mosaic, slate-blue |
| `AST-OBJ-014` | Memory Anchor — lit | Story anchor (OBJ-008) | SPR PNG alpha | 192×256 | bottom-centre | lit | Ring-window blazing warm gold with drifting memory motes |
| `AST-OBJ-015` | Past bridge tile | Past-state tile (OBJ-009) | SPR PNG alpha | 96×96 | top-left | 1 | Warm-gold intact bridge stone tile, tileable horizontally |
| `AST-OBJ-016` | Past mirror frame | Past-state mirror (OBJ-009) | SPR PNG alpha | 192×192 | centre | `/`, `\` (pre-rendered both) | Ornate golden-era frame with glowing face |
| `AST-OBJ-017` | Blocker | Opaque rubble statue (OBJ-010) | SPR PNG alpha | 192×256 | bottom-centre | 1 | Jagged collapsed statue/rubble mound, matte stone, clearly opaque |
| `AST-OBJ-019` | Shade Seal — closed | Hidden door (OBJ-011) | SPR PNG alpha | 192×256 | bottom-centre | closed | Faint seam-arch in stone, barely visible, dark |
| `AST-OBJ-020` | Shade Seal — open | Hidden door (OBJ-011) | SPR PNG alpha | 192×256 | bottom-centre | open | Revealed archway filled with soft violet shadow-smoke, walkable look |
| `AST-OBJ-021` | Spectral Gate — Amber | Channel filter (OBJ-012) | SPR PNG alpha | 192×256 | bottom-centre | Amber | Arch frame with ● badge, amber glass |
| `AST-OBJ-022` | Spectral Gate — Cyan | Channel filter (OBJ-012) | SPR PNG alpha | 192×256 | bottom-centre | Cyan | Arch frame with ▲ badge, cyan glass |
| `AST-OBJ-023` | Spectral Gate — Violet | Channel filter (OBJ-012) | SPR PNG alpha | 192×256 | bottom-centre | Violet | Arch frame with ◆ badge, violet glass |
| `AST-OBJ-024` | Trigger Mechanism — turntable unpowered | Powered turntable state A (OBJ-013) | SPR PNG alpha | 256×192 | bottom-centre | A (mirror `/`) | Gear-ring turntable, dim brass, mirror at `/` |
| `AST-OBJ-025` | Trigger Mechanism — turntable powered | Powered turntable state B (OBJ-013) | SPR PNG alpha | 256×192 | bottom-centre | B (mirror `\`) | Same with amber glowing gear ring and mirror at `\` |
| `AST-OBJ-026` | Sliding mirror — retracted | Powered slide state A (OBJ-013) | SPR PNG alpha | 192×192 | bottom-centre | A | Mirror parked in wall niche, dim |
| `AST-OBJ-027` | Sliding mirror — extended | Powered slide state B (OBJ-013) | SPR PNG alpha | 256×192 | bottom-centre | B | Brass arm extended into beam line with mirror, powered glow |
| `AST-OBJ-028` | Exit Gate — sealed | Room exit closed (OBJ-018) | SPR PNG alpha | 256×320 | bottom-centre | sealed | Double-leaf stone-and-brass archway with dim seam |
| `AST-OBJ-029` | Exit Gate — open | Room exit open (OBJ-018) | SPR PNG alpha | 256×320 | bottom-centre | open | Same archway with doorway full of warm light and light-threads |
| `AST-OBJ-030` | Rail track | Mirror rail (OBJ-014) | UI PNG alpha (9-slice) | 192×64 | border 32 | 1 | Brass track with notch marks, horizontal |
| `AST-OBJ-031` | Rail Mirror body | Slidable mirror (OBJ-014) | SPR PNG alpha | 192×192 | centre | `/`, `\` (flip in engine via alternate sprite) | Mirror on brass carriage with small wheels |
| `AST-OBJ-032` | Veil Anchor — dormant | Violet anchor (OBJ-015) | SPR PNG alpha | 192×256 | bottom-centre | dormant | Teardrop ring frame, lavender-grey, faint ◆ motif |
| `AST-OBJ-033` | Veil Anchor — lit | Violet anchor (OBJ-015) | SPR PNG alpha | 192×256 | bottom-centre | lit | Blazing violet ring with diamond sparkles and cyan rim |
| `AST-OBJ-034` | Echo Mirror frame | Echo-state mirror (OBJ-016) | SPR PNG alpha | 192×192 | centre | `/`, `\` | Translucent crystal mirror with lozenge ◆ pattern and violet-cyan glow |
| `AST-OBJ-035` | Tuned Tower crown | Channel-selectable tower top (OBJ-017) | SPR PNG alpha | 128×128 | bottom-centre | 1 (tinted by channel in engine) | Prism-cut crystal crown on tower, white/amber/cyan/violet tintable |
| `AST-OBJ-036` | Heart Core — dormant | Finale centrepiece (OBJ-021) | SPR PNG alpha | 512×512 | centre | dormant | Sleeping ring-heart, dim bronze with faint gold ember |
| `AST-OBJ-037` | Heart Core — awakened | Finale centrepiece (OBJ-021) | SPR PNG alpha | 512×512 | centre | awakened | Radiant ring-heart with three-colour light ribbons and starfield core |

*(Sub-numbers 036/037 in the register map to OBJ-021; OBJ-018 Exit Gate art is `AST-OBJ-028/029`; object index gap at 018 is intentional — no asset with that ID.)*

### 6.6 VFX assets (`AST-VFX-*`, 18 assets)

| Asset ID | Name | Purpose | Rep/format | Size px | Pivot | States/variants | Acceptance check |
|---|---|---|---|---|---|---|---|
| `AST-VFX-001` | Beam tile — White | White beam ribbon | VFX PNG alpha (tileable) | 256×64 | centre line | 1 | 10 px core with glow, triple band pattern ☀, seamless horizontally |
| `AST-VFX-002` | Beam tile — Amber | Amber beam ribbon | VFX PNG alpha | 256×64 | centre line | 1 | `#FFB347` core, dotted band pattern, seamless |
| `AST-VFX-003` | Beam tile — Cyan | Cyan beam ribbon | VFX PNG alpha | 256×64 | centre line | 1 | `#3FD8E8` core, chevron band pattern, seamless |
| `AST-VFX-004` | Beam tile — Violet | Violet beam ribbon | VFX PNG alpha | 256×64 | centre line | 1 | `#A97BFF` core, lozenge band pattern, seamless |
| `AST-VFX-005` | Shadow Ray smoke tile | Shadow ray ribbon | VFX PNG alpha (tileable) | 256×64 | centre line | 1 | Dark indigo smoke `#141B2E` with soft wispy edge, low contrast vs bg, seamless |
| `AST-VFX-006` | Prism split flare sheet | Split flare at prism | VFX sheet PNG | 768×128 (6 × 128×128) | centre | 6 frames | 3-way flare, amber/cyan/violet tintable, loop off |
| `AST-VFX-007` | Impact spark sheet | Beam arrival spark | VFX sheet PNG | 768×128 (6f) | centre | 6 frames | Tintable white sparks |
| `AST-VFX-008` | Receiver activation burst sheet | Receiver on | VFX sheet PNG | 1024×128 (8f) | centre | 8 frames | Amber-gold ring burst, no full-screen flash |
| `AST-VFX-009` | Memory reveal motes sheet | Past-state materialise | VFX sheet PNG | 1536×128 (12f) | centre | 12 frames | Rising golden motes + dust |
| `AST-VFX-010` | Memory revert ash sheet | Past-state dematerialise | VFX sheet PNG | 1280×128 (10f) | centre | 10 frames | Soft cool ash wisps, gentle not harsh |
| `AST-VFX-011` | Glow ring | Tintable glow ring (steps 1–5) | VFX PNG alpha | 256×256 | centre | 1 (tintable white) | Soft radial ring, hollow centre, additive |
| `AST-VFX-012` | Spark burst | Tintable particle sprite | VFX PNG alpha | 256×256 | centre | 1 (tintable white) | 4-point soft spark |
| `AST-VFX-013` | Light-thread trail | Payoff ribbons | VFX PNG alpha (tileable) | 256×64 | left-centre | 1 (tintable) | Flowing thin thread with sparkles |
| `AST-VFX-014` | Memory frame overlay | Wash vignette on memory beats | VFX PNG alpha | 1920×1080 | centre | 1 | Golden edge frames, transparent centre |
| `AST-VFX-015` | Echo shimmer overlay | Echo-state tint | VFX PNG alpha | 1920×1080 | centre | 1 | Violet-cyan shimmer edges, transparent centre, still-frame readable |
| `AST-VFX-016` | Ambient dust motes sheet | Foreground/ambient particles | VFX sheet PNG | 512×64 (8 × 64×64) | centre | 8 frames | Soft ivory-gold motes |
| `AST-VFX-017` | Prism petals sheet | Milestone step-5 particles | VFX sheet PNG | 1024×128 (8f) | centre | 8 frames | Small luminous petal/diamond shapes in amber/cyan/violet/ivory |
| `AST-VFX-018` | Blocked spark sheet | Wrong-channel deflect feedback | VFX sheet PNG | 512×128 (4f) | centre | 4 frames | Small dull spark + shape echo, gentle |

### 6.7 Store and launch art (`AST-STORE-*`, 4 prompt-backed generated assets + captured screenshots)

| Asset ID | Name | Purpose | Rep/format | Size px | Pivot | States/variants | Acceptance check |
|---|---|---|---|---|---|---|---|
| `AST-STORE-001` | Feature graphic (Google Play) | Store listing banner | STORE PNG/JPG | 1024×500 | centre | 1 | Title lockup + Lux + beam + prism, recognisable at 320 px wide, no misleading UI |
| `AST-STORE-002` | Key art / cover | Store cover + main menu backdrop | STORE PNG | 1920×1080 | centre | 1 | Lux on ridge facing relit tower, amber beam breaking into three colours |
| `AST-STORE-003` | Preview video poster | Store video thumbnail | STORE PNG | 1280×720 | centre | 1 | Same family as key art; no fake gameplay |
| `AST-STORE-004` | Press kit logo | Transparent logo for press | STORE PNG alpha | 1024×512 | centre | 1 | Clean lockup, no background |
| `AST-STORE-011`..`016` | Store screenshots ×6 | Store listing screenshots | Captured from release build (real gameplay) | Platform-required (e.g., 1920×1080 or device-native portrait/landscape; verify current policy `POL-009/010`) | N/A | 6 compositions | **Non-generated** — captured in-game; no prompt (listed in source-only table of `asset-engine.md`); captions truthful per `release-legal.md` §3 |

### 6.8 Fonts (source-only; no prompt)

| Asset ID | Name | Licence | Source | Where used |
|---|---|---|---|---|
| `AST-FONT-001` | Marcellus Regular | SIL Open Font License 1.1 (`LIC-001`) | Google Fonts | Display/headings/titles/chapter names |
| `AST-FONT-002` | Nunito Sans (Regular, SemiBold) | SIL Open Font License 1.1 (`LIC-002`) | Google Fonts | Body, UI, numbers |

## 7. Asset production workflow

1. **Search existing project/library assets first** — Gate 2 audit found no reusable art/audio library (reuse register rows `ASSETS-01`); all assets are new.
2. **Licence/source check** — generated originals; fonts OFL; record every sourced item in the licence register (`release-legal.md`).
3. **Generate a coherent family** from shared style constraints — every prompt embeds the style adjectives, palette hexes and 2.5D look values (consistency tokens in `asset-engine.md`).
4. **Validate silhouette, scale, perspective, palette, lighting, naming** against the acceptance check of each row.
5. **Import and inspect in the real target camera/scene** (orthographic room framing at 1080p and 21:9) — never approve from generator output alone.
6. **Animations** follow `animation-audio.md` sheet layouts and loop flags; character sheets are rendered from the 3D DCC along the fixed side view.
7. **Review against acceptance check**; log rejected work and fixes in the QA notes.
8. **Replace every `TEMP-ASSET` placeholder** before beta; none ship in release.

## 8. Budgets, compression and import standard

- **Texture budgets (ASM):** UI atlas ≤ 8 MB, Map atlas ≤ 16 MB, per-chapter ENV layers ≤ 24 MB compressed, OBJ+VFX shared atlas ≤ 12 MB, CHAR sheets ≤ 10 MB; total texture memory budget owned by `technical-plan.md` (≤ 160 MB on low-end Android).
- **Compression:** mobile ASTC 6×6 (UI/VFX), ASTC 8×8 acceptable for large backgrounds; desktop BC7; no alpha-less PNG over 2048 px shipped raw (use atlas/compression).
- **Resolution targets:** backgrounds authored at 4K and downscaled for 1080p; sprites authored at 2× (192 px cells for 96 px grid) for crisp 150 % and high-DPI devices.
- **Source files:** layered sources (PSD/Krita or DCC scenes + sprite sheets) kept in `ArtSource/` outside `Assets/`; export presets recorded with the asset.
- **Web build budget:** `N/A — no web/portal target at launch (ASM-002); verify portal build-size policy via POL if a web target is later added`.
- **Placeholder policy:** prototype uses `TEMP-ASSET-001..020` grey-box sprites (see `test-notes.md`); mapping: `TEMP-ASSET-001→AST-OBJ-005/006`, `002→AST-ENV-101..105`, `003→AST-CHAR-001`, `004→AST-OBJ-014`, `005→AST-ENV-511`, etc. Final mapping table in `test-notes.md` §Placeholders.

## 9. Acceptance checklist

- [x] Art direction (pillars, 5 adjectives, 6 reference images in words, shape/lighting rules, per-chapter look) is defined (§1).
- [x] Every asset has the full contract fields and an acceptance check (§5–§6; prompts in `asset-engine.md`).
- [x] 3D fields (mesh/rig/LOD/collision) explicitly `N/A at runtime` with reason (2.5D pre-rendered sprites); 2D fields (pivots, slicing/atlas, import) present (§5 header, §6).
- [x] 2.5D look chosen → every rule in §3 is specified and applied to all visual assets; ≥ 3 background layers + 1 foreground layer exist per chapter (far/mid/near/foreground = 16 ambient layer assets).
- [x] Naming, atlas, compression and import standards are specified (§5, §8).
- [x] Every asset is reused/configured before generating new — Gate 2 reuse register records no reusable asset library; all new.
- [x] Every `TEMP-ASSET` has a replacement plan and none ship in release (§8; mapping in `test-notes.md`).
- [x] Visual reward colours reference `references/game-feel-and-reward.md` (channel kit §4; reward colours in `reward-map.md` §1; `AST-VFX-011/012/017` prompts repeat them in `asset-engine.md`).

**Compliance note:** All prompts in `asset-engine.md` repeat the 2.5D look rules and avoid existing IP, gambling imagery, text baked into art, and misleading store visuals. Asset IDs are registered in `registers/id-registry.md` and traced in `registers/traceability.csv`. 3D runtime fields are N/A by documented design (hybrid 2.5D sprites), not omitted.
