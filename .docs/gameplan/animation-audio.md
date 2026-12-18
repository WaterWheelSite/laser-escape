# Animation, Audio and Haptics — Laser Escape — The Last Lightkeeper

Owner module: `modules/animation-and-audio.md`. Feedback ladder, pitch escalation, quiet-dip rule and reward timings are owned by `references/game-feel-and-reward.md` / `reward-map.md`; measurable accessibility limits by `accessibility-localization.md`; sprite contract fields by `art-assets.md`; prompts by `asset-engine.md`.

Conventions: `ASM` on unvalidated numbers. **Frame-based** animations (character sheets `ANM-CHAR-*`) are generated sprite sheets with rows in `asset-engine.md`; **procedural** animations (all other `ANM-*`) are delivered by engine tween / shader / particle systems using the `AST-*` sprites and are listed in the procedural table of `asset-engine.md` (no generated file). Easing names: `eo` ease-out, `eio` ease-in-out, `eoB` ease-out-back (overshoot), `ei` ease-in, `lin` linear. Priority: P0 critical, P1 high, P2 normal, P3 low.

## 1. Animation principles applied

- Feedback begins within 100 ms of input (`game-feel-and-reward.md` §1). Press-down starts on pointer-down, not on release.
- Animate what communicates state, character, input or payoff: buttons, elements, beam ribbons, anchors, Lux/Mote/Sera/Vey, camera, ambient layers, colour-combo steps. Nothing decorative is animated on gameplay-critical information.
- Every state-changing animation has an interrupt rule and a deterministic end state (logic state is already final in `GAME-BEAM-01`; animation never drives state).
- Every visual reward hit maps to a colour-combo step in `reward-map.md` §1.
- Ambient loops are cheap (shader UV scroll / low-rate transform / pooled particles) and pause when a popup opens, the game is paused, or the layer is off-screen.

## 2. Animation table

`Layers`: UI / SPR (sprites) / FX (particles/glow) / CAM / BG. `Interrupt`: what happens when interrupted (all end in the deterministic logical state).

### 2.1 App and screen transitions, UI and components (`ANM-UI-*`)

| Anim ID | Target | Trigger | Description | Duration (ms) | Easing | Loop? | Layers | Interrupt behaviour | Reduced-motion alternative | Sound ID | Haptic | Priority |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `ANM-UI-001` | Splash logo | Boot | Fade + rise 12 px of logo lockup | 600 | eo | No | UI | plays to end | static logo | `MUS-001` | — | P1 |
| `ANM-UI-002` | Screen transition | Screen change | Cross-fade + 2 % scale | 300 | eio | No | UI+BG | snaps to end | instant cut | — | — | P1 |
| `ANM-UI-003` | Popup open | Popup shown | Scale 0.92→1 + fade, shadow grows | 220 | eoB | No | UI | plays to end | fade 100 ms only | `SFX-UI-005` | — | P1 |
| `ANM-UI-004` | Popup close | Popup closed | Scale 1→0.96 + fade | 160 | ei | No | UI | snaps closed | instant hide | `SFX-UI-006` | — | P1 |
| `ANM-UI-005` | Resume from background | App foregrounded | Fade from `#0B1020` | 200 | eo | No | Full screen | ends in current state | instant | — | — | P2 |
| `ANM-UI-006` | Toast slide | Toast shown/hidden | Slide from top 24 px + fade / reverse | 200 / 160 | eo / ei | No | UI | new toast replaces | static show for 2.4 s | `SFX-UI-001` | — | P2 |
| `ANM-UI-007` | Tooltip fade | Hover/focus tooltip | Fade in | 120 | lin | No | UI | instant hide | static | — | — | P3 |
| `ANM-UI-010` | Button idle loop | Idle interactive button | Breathing top highlight 0→12 % overlay | 2400 | eio | Yes | UI sprite | pauses when popup opens | none (static) | — | — | P3 |
| `ANM-UI-011` | Focus / hover ring | Keyboard focus / mouse hover | Ring fades in and pulses 0.9→1.05 scale | 1200 | eio | Yes | UI | ring follows focus | static ring | — | — | P1 |
| `ANM-UI-012` | Button press-down | Pointer down / Enter on button | Translate down by bevel height (primary 10 px, others 8 px), shadow shrinks, highlight dims | 60 | eo | No | UI | on release → `ANM-UI-013` | instant state swap | `SFX-UI-001` | `HAP-001` | P1 |
| `ANM-UI-013` | Button release spring-back | Pointer up / activation | Translate back up with 6 % overshoot to rest | 160 | eoB | No | UI | cancels press-down | instant | — | — | P1 |
| `ANM-UI-014` | Disabled settle | Button becomes disabled | Desaturate → `#5B6680` | 120 | eo | No | UI | snaps | static | — | — | P3 |
| `ANM-UI-015` | Locked wiggle | Locked node / gate tapped | Rotate ±2.5° twice | 240 | eio | No | UI | stops on repeat tap | no wiggle; lock icon | `SFX-UI-008` | — | P2 |
| `ANM-UI-016` | Success flash | Save ok / consent saved | Glow ring flash on element | 260 | eo | No | UI | — | static tick | — | — | P3 |
| `ANM-UI-017` | Error soft shake | Error dialog opens | Translate ±4 px twice | 240 | eio | No | UI | — | none | `SFX-UI-009` | — | P3 |
| `ANM-UI-018` | Toggle flip | Toggle tapped | Knob slides, track tints | 140 on / 120 off | eoB | No | UI | reverses mid-way | instant | `SFX-UI-003` / `SFX-UI-004` | `HAP-001` | P1 |
| `ANM-UI-019` | Slider knob drag | Knob dragged | Knob follows pointer, scale 1.08 | follow / 100 settle | lin / eo | No | UI | release settles | instant | `SFX-UI-011` | — | P1 |
| `ANM-UI-020` | Slider fill / segment thumb | Value change | Fill width or thumb slides to value | 120 | eo | No | UI | retargets | instant | — | — | P2 |
| `ANM-UI-021` | Progress bar fill | Rooms restored changes | Fill to new ratio | 400 | eo | No | UI | retargets | instant | — | — | P2 |
| `ANM-UI-022` | Tab underline | Tab selected | Underline slides | 160 | eo | No | UI | retargets | instant | `SFX-UI-012` | — | P3 |
| `ANM-UI-023` | List item press | List row press / hover | Lift 2 px + highlight | 80 | eo | No | UI | — | static highlight | `SFX-UI-001` | — | P3 |
| `ANM-UI-024` | List scroll bounce | Overscroll | Bounce 8 px | 200 | eoB | No | UI | — | none | — | — | P3 |
| `ANM-UI-025` | Archive card stamp | New memory archived | Card drops 12 px + glow ring + stamp | 400 | eoB | No | UI | — | static reveal | `SFX-UI-010` | `HAP-005` | P2 |
| `ANM-UI-026` | Card reveal | Card appears (room card, archive card) | Fade + scale 0.94→1 | 320 | eo | No | UI | snaps | instant | `SFX-UI-005` | — | P2 |
| `ANM-UI-027` | Checklist tick | Goal target met | Chip scale 1→1.15→1, tick draws | 220 | eoB | No | UI | — | static tick | `SFX-OBJ-004` | `HAP-002` | P1 |
| `ANM-UI-028` | Text-size layout tween | Text size changed | Rows relayout to new metrics | 220 | eio | No | UI | snaps to final layout | instant | — | — | P2 |
| `ANM-UI-029` | Room node select zoom | Map node selected | Node scale 1.08, label lifts | 240 | eoB | No | Map | — | instant | — | — | P2 |
| `ANM-UI-030` | Loading spinner | Loading | Rotating arc | 1000 | lin | Yes | UI | stops on load | static "Loading…" text | — | — | P3 |

### 2.2 Journey Map (`ANM-MAP-*`)

| Anim ID | Target | Trigger | Description | Duration (ms) | Easing | Loop? | Layers | Interrupt behaviour | Reduced-motion alternative | Sound ID | Haptic | Priority |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `ANM-MAP-001` | Node unlock burst | Node newly solved | Ring burst + glow on `AST-MAP-002` | 600 | eo | No | Map | — | static lit node | `SFX-MAP-001` | `HAP-002` | P1 |
| `ANM-MAP-002` | Path thread draw | Thread connecting rooms | `AST-MAP-009` threads draw along path with spark | 600 | eo | No | Map | — | instant lit threads | `SFX-MAP-002` | — | P1 |
| `ANM-MAP-003` | Lux marker move | Current node changes | `AST-MAP-008` hops arc to node | 300 | eoB | No | Map | retargets to newest node | instant | `SFX-UI-001` | — | P2 |
| `ANM-MAP-004` | Chapter banner reveal | Chapter unlocked | `AST-MAP-007` slides down + fade | 500 | eo | No | Map | — | static banner | `SFX-MAP-003` | — | P2 |
| `ANM-MAP-005` | Completion flourish | Chapter completed | Threads converge, region wash, emblem | 1000 | eo | No | Map | — | static emblem + relit region | `SFX-VFX-003` | `HAP-005` | P2 |
| `ANM-MAP-006` | Ambient floating markers | Map idle | Markers bob ±3 px | 4000 | eio | Yes | Map | pauses on popup | none | — | — | P3 |
| `ANM-MAP-007` | Ambient drifting fog | Map idle | Fog layers drift horizontally | 12000 | lin | Yes | Map | pauses on popup | none | — | — | P3 |
| `ANM-MAP-008` | Memory marker pulse | Archive marker idle | Glow pulse on `AST-MAP-006` | 2000 | eio | Yes | Map | pauses on popup | static marker | — | — | P3 |

### 2.3 Gameplay objects (`ANM-OBJ-*`)

| Anim ID | Target | Trigger | Description | Duration (ms) | Easing | Loop? | Layers | Interrupt behaviour | Reduced-motion alternative | Sound ID | Haptic | Priority |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `ANM-OBJ-001` | Mirror | Tap / rotate | Flip `/`↔`\` with squash-stretch | 180 | eoB | No | SPR | snaps to final state | instant swap | `SFX-OBJ-001` | `HAP-001` | P0 |
| `ANM-OBJ-002` | Prism split | White beam enters prism | Three-way flare from `AST-VFX-006` | 240 | eo | No | FX | — | static flare | `SFX-OBJ-017` | `HAP-002` | P1 |
| `ANM-OBJ-003` | Light Tower | Tap / rotate | Rotate 90° cw + small dust puff | 260 | eoB | No | SPR+FX | snaps to final facing | instant rotate | `SFX-OBJ-002` | `HAP-001` | P0 |
| `ANM-OBJ-004` | Emitter / tower pulse | Always while emitting | Glow overlay `AST-OBJ-002` breathes | 1500 | eio | Yes | FX | — | static glow | `SFX-VFX-010` (shared loop) | — | P3 |
| `ANM-OBJ-005` | Rail Mirror | Drag / tap to cell | Slide along rail + 6 px settle | 220 | eo | No | SPR | snaps to nearest cell | instant snap | `SFX-OBJ-003` | `HAP-001` | P1 |
| `ANM-OBJ-006` | Receiver activate | Beam reaches matching channel | Cup fills, ring burst `AST-VFX-008` | 300 | eoB | No | SPR+FX | — | instant active sprite | `SFX-OBJ-004` | `HAP-002` | P1 |
| `ANM-OBJ-007` | Receiver deactivate | Beam leaves | Dim to dormant sprite | 220 | ei | No | SPR | — | instant | `SFX-OBJ-005` | — | P1 |
| `ANM-OBJ-008` | Memory Anchor ignite | Matching beam strikes anchor | Ring blazes + motes `AST-VFX-009` | 400 | eo | No | SPR+FX | — | instant lit sprite | `SFX-OBJ-006` | `HAP-007` | P1 |
| `ANM-OBJ-009` | Memory Anchor extinguish | Beam leaves anchor | Fade to dormant | 300 | ei | No | SPR | — | instant | `SFX-OBJ-007` | — | P1 |
| `ANM-OBJ-010` | Past-state materialise | Anchor becomes lit | Motes gather → past object solid + fade-in | 500 | eoB | No | SPR+FX | snaps to present | instant past art | `SFX-OBJ-008` | `HAP-007` | P1 |
| `ANM-OBJ-011` | Past-state dematerialise | Anchor unlit | Ash wisps `AST-VFX-010` + fade out | 400 | ei | No | SPR+FX | snaps absent | instant present art | `SFX-OBJ-009` | — | P1 |
| `ANM-OBJ-012` | Shade Seal open | Cell enters Shadow Ray | Seam opens into arch + smoke | 320 | eoB | No | SPR+FX | snaps open | cutout swap | `SFX-OBJ-010` | `HAP-002` | P1 |
| `ANM-OBJ-013` | Shade Seal close | Shadow leaves cell | Arch closes | 260 | ei | No | SPR | snaps closed | cutout swap | `SFX-OBJ-011` | — | P2 |
| `ANM-OBJ-014` | Spectral Gate shimmer | Always | Glass shimmer UV scroll | 1800 | eio | Yes | SPR shader | — | static glass | `SFX-OBJ-012` | — | P3 |
| `ANM-OBJ-015` | Spectral Gate deflect | Wrong channel or White hits gate | Shape badge flash + blocked spark `AST-VFX-018` | 140 | eo | No | FX | rate-limit 1 / 500 ms | single static badge | `SFX-OBJ-013` | — | P1 |
| `ANM-OBJ-016` | Trigger Mechanism power-on | Trigger receiver becomes active | Gear ring turns, mirror settles to state B | 400 | eoB | No | SPR+FX | snaps to final state | instant swap to state B art | `SFX-OBJ-014` | `HAP-003` | P1 |
| `ANM-OBJ-017` | Trigger Mechanism power-off | Trigger receiver inactive | Reverse turn to state A | 400 | ei | No | SPR | snaps | instant | `SFX-OBJ-015` | — | P2 |
| `ANM-OBJ-018` | Exit Gate unlock | Goal predicate true | Leaves slide open + light threads | 700 | eoB | No | SPR+FX | snaps open | instant open sprite | `SFX-OBJ-016` | `HAP-002` | P0 |
| `ANM-OBJ-019` | Blocker idle dust | Always | Occasional dust drift | 3000 | lin | Yes | FX | — | none | — | — | P3 |
| `ANM-OBJ-020` | Reflective Wall glint | Always | Slow diagonal glint sweep | 2600 | eio | Yes | SPR shader | — | none | — | — | P3 |
| `ANM-OBJ-021` | Receiver idle pulse | While active | Soft glow pulse | 2000 | eio | Yes | FX | — | static glow | — | — | P3 |
| `ANM-OBJ-022` | Anchor idle hum pulse | While lit | Soft halo pulse | 2200 | eio | Yes | FX | — | static halo | — | — | P3 |
| `ANM-OBJ-023` | Prism idle shimmer | Always | Inner rainbow shimmer | 2000 | eio | Yes | SPR shader | — | none | — | — | P3 |
| `ANM-OBJ-024` | Exit Gate idle glow | While open | Doorway light pulses softly | 1600 | eio | Yes | FX | — | static glow | — | — | P3 |
| `ANM-OBJ-025` | Veil Anchor activate | Violet beam strikes | Violet blaze + diamond sparkles | 400 | eo | No | SPR+FX | — | instant lit sprite | `SFX-OBJ-006` | `HAP-007` | P1 |
| `ANM-OBJ-026` | Veil Anchor deactivate | Violet beam leaves | Fade to dormant | 300 | ei | No | SPR | — | instant | `SFX-OBJ-007` | — | P1 |
| `ANM-OBJ-027` | Echo materialise | Veil Anchor lit | Crystal shimmer sweep → echo object solid | 450 | eoB | No | SPR+FX | snaps | instant echo art | `SFX-OBJ-020` | `HAP-007` | P1 |
| `ANM-OBJ-028` | Echo dematerialise | Veil Anchor unlit | Shimmer fades out | 350 | ei | No | SPR+FX | snaps absent | instant | `SFX-OBJ-021` | — | P1 |
| `ANM-OBJ-029` | Heart Core awaken | LVL-04-06 goal met | Rings turn, three-colour ribbons, starfield core | 1200 | eo | No | SPR+FX+CAM | plays to end (skippable in reduced motion) | instant awakened sprite | `SFX-VFX-011` | `HAP-004` | P0 |
| `ANM-OBJ-030` | Blocked spark | Beam stopped by wall/blocker | Small spark `AST-VFX-007` at contact | 140 | eo | No | FX | — | static spark | `SFX-OBJ-018` | — | P2 |
| `ANM-OBJ-031` | Tuned Tower channel tune | Channel badge tapped | Prism crown rotates, colour/shape badge swaps | 300 | eoB | No | SPR+FX | snaps to final channel | instant swap | `SFX-OBJ-019` | `HAP-001` | P1 |

### 2.4 Characters (`ANM-CHAR-*`)

Characters are pre-rendered from the 3D DCC along the fixed side view to sprite sheets (`frame-based` — prompts in `asset-engine.md`). Lux sheet frames are 512 × 512, Mote 256 × 256, Sera and Vey 512 × 512; sheets are one row × N columns, left→right, pivot bottom-centre (Lux/Vey/Sera) or centre (Mote).

| Anim ID | Target | Trigger | Description | Duration (ms) | Easing | Loop? | Layers | Interrupt behaviour | Reduced-motion alternative | Sound ID | Haptic | Priority |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `ANM-CHAR-001` | Lux idle | Idle in room | Gentle breathing, scarf sway, lamp bob — 4 frames @ 600 ms | 2400 | eio | Yes | SPR | any action overrides | static frame f01 | — | — | P2 |
| `ANM-CHAR-002` | Lux walk | Walking left/right | 6-frame walk cycle @ 120 ms/frame, 180 ms per cell | 720 | lin | Yes | SPR | stops on cell arrival | static slide | `SFX-CHAR-001` | — | P0 |
| `ANM-CHAR-003` | Lux operate | Rotating/tuning an element | Reach and turn gesture, lamp lifts — 4 frames | 400 | eo | No | SPR | snaps to idle | static frame f01 | `SFX-CHAR-004` | — | P1 |
| `ANM-CHAR-004` | Lux cheer | Room complete | Hop + raised lamp — 6 frames | 900 | eoB | No | SPR | cut at summary card | static cheer frame | `SFX-CHAR-002` | `HAP-004` | P1 |
| `ANM-CHAR-005` | Lux surprised | Memory ignites / safe revert | Small startle, lamp flares — 3 frames | 400 | eo | No | SPR | → idle | static frame | `SFX-CHAR-003` | — | P2 |
| `ANM-CHAR-006` | Lux listen / hint-point | Hint popup open, Mote glides | Tilts head toward Mote, points — 3 frames | 600 | eio | Yes | SPR | → idle | static frame | — | — | P2 |
| `ANM-CHAR-007` | Lux wonder (look-up) | Memory beat starts | Looks up, lamp rises, eyes wide — 4 frames | 800 | eo | No | SPR | holds last frame until beat ends | static frame | `SFX-CHAR-010` | — | P2 |
| `ANM-CHAR-008` | Lux soft sad | Cliffhanger beat / safe revert | Shoulders drop gently, lamp dims — 3 frames | 700 | eio | No | SPR | → idle | static frame | `SFX-CHAR-011` | — | P2 |
| `ANM-CHAR-009` | Lux rewind (safe-revert) | Lux returned from vanished past/echo cell | 4-frame quick shimmer-step back to safe cell | 250 | eo | No | SPR+FX | snaps to safe cell | instant reposition | `SFX-VFX-009` | `HAP-006` | P1 |
| `ANM-CHAR-011` | Mote idle float | Always | Bob + orbit motes, halo breathe — 6 frames | 2000 | eio | Yes | SPR | — | static frame f01 | `SFX-CHAR-005` | — | P2 |
| `ANM-CHAR-012` | Mote hint-point | Hint requested / auto-assist pulse | Darts toward target element, pulses — 4 frames | 500 | eoB | No | SPR | retargets | instant position + ring | `SFX-CHAR-006` | — | P1 |
| `ANM-CHAR-013` | Mote excited spin | Memory archived / room complete | Quick spin + triple sparkle — 4 frames | 700 | eoB | No | SPR | → idle | static frame | `SFX-CHAR-007` | — | P2 |
| `ANM-CHAR-014` | Mote dim / sad | Story moment (STB-023, STB-009) | Halo dims, motes droop — 3 frames | 600 | eio | No | SPR | → idle | static frame | — | — | P3 |
| `ANM-CHAR-015` | Mote reveal flare | Memory beat brightens | Flare + expanding halo — 5 frames | 800 | eo | No | SPR+FX | → idle | static bright frame | — | — | P2 |
| `ANM-CHAR-021` | Sera appear | Memory beat starts | Fades in from light-thread swirl — 4 frames | 600 | eo | No | SPR | fade cut on skip | static visible frame | — | — | P2 |
| `ANM-CHAR-022` | Sera speak loop | Memory line 1/2 showing | Gentle gesture, pages turn — 4 frames | 1200 | eio | Yes | SPR | → fade on skip | static frame | `SFX-CHAR-008` | — | P2 |
| `ANM-CHAR-023` | Sera smile / fade | Memory beat ends | Warm smile, dissolves to motes — 4 frames | 700 | ei | No | SPR+FX | cut to overlay close | instant hide | — | — | P2 |
| `ANM-CHAR-031` | Vey enter / stand | Vey beat starts | Steps into frame, staff plants — 3 frames | 500 | eo | No | SPR | cut on skip | static frame | `SFX-CHAR-009` | — | P2 |
| `ANM-CHAR-032` | Vey speak loop | Vey line showing | Slow cloak sway, staff glint — 4 frames | 1200 | eio | Yes | SPR | — | static frame | `SFX-CHAR-009` | — | P2 |
| `ANM-CHAR-033` | Vey turn-away / exit | Vey beat ends | Turns, cloak sweeps out — 4 frames | 700 | eo | No | SPR | cut | instant hide | `SFX-CHAR-009` | — | P2 |

### 2.5 Feedback juice, colour combo and VFX (`ANM-VFX-*`)

| Anim ID | Target | Trigger | Description | Duration (ms) | Easing | Loop? | Layers | Interrupt behaviour | Reduced-motion alternative | Sound ID | Haptic | Priority |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `ANM-VFX-001` | Combo step 1 — Spark | DM-001/002/013/014/015/016 ticks | `AST-VFX-011` ring pulse `#FFC857` + 4 sparks `AST-VFX-012` | 120 | eo | No | FX | — | static ring outline 150 ms | `SFX-VFX-001` (G4) | `HAP-001` | P1 |
| `ANM-VFX-002` | Combo step 2 — Glow | DM-003/004/005/006 small successes | Glow ring `#FFB347` + 8 sparks, 1.12 pulse | 260 | eoB | No | FX | — | static filled badge 200 ms | `SFX-VFX-002` (A4) | `HAP-002` | P1 |
| `ANM-VFX-003` | Combo step 3 — Flare | DM-008/009 strong chain | Triple ring `#FFD166` + 16 sparks; gate/anchor 1.20 pulse | 420 | eoB | No | FX | — | static triple outline | `SFX-VFX-003` (C5) | `HAP-002` | P1 |
| `ANM-VFX-004` | Combo step 4 — Payoff | DM-010/019 room solved | Local bloom `#FFE066`→`#FFFFFF` on Lux, light threads, 24 sparks; pairs with `ANM-VFX-010` | 1200 | eo | No | FX+CAM | cut at summary card | static summary card + emblem | `SFX-VFX-004` (D5) → `SFX-VFX-007` | `HAP-004` | P0 |
| `ANM-VFX-005` | Combo step 5 — Milestone | DM-011/017/018 | Prism petals `AST-VFX-017` + threads, 32 particles, emblem reveal 1.0→1.15 | 3000 | eio | No | FX+UI | skippable after 800 ms | static ceremony card | `SFX-VFX-005` (E5) | `HAP-005` | P1 |
| `ANM-VFX-006` | Beam ribbon draw | Solver state changes beams | `AST-VFX-001`–`004` tiles sweep cell→cell, 40 ms/cell | 240 (6 cells) | lin | No | FX | snaps to final beam set | beams appear instantly | — | — | P0 |
| `ANM-VFX-007` | Beam ribbon retract | Beam removed | Fade out along path | 160 | ei | No | FX | snaps gone | instant | — | — | P2 |
| `ANM-VFX-008` | Beam flow loop | Beams present | UV scroll along ribbon + soft pulse | 800 | lin | Yes | FX | — | static ribbon | `SFX-VFX-010` (shared loop) | — | P2 |
| `ANM-VFX-009` | Shadow smoke loop | Shadow Rays present | `AST-VFX-005` UV scroll + wisp fade | 1200 | lin | Yes | FX | — | static smoke ribbon | — | — | P2 |
| `ANM-VFX-010` | Slow-motion payoff | DM-010 | Time scale 0.5× during payoff peak | 400 | eo | No | Global | restores 1.0 at end | none (no slow-motion) | — | — | P1 |
| `ANM-VFX-011` | Camera nudge | Step-3 flare | ±2 px nudge | ≤ 400 | eio | No | CAM | — | none | — | — | P1 |
| `ANM-VFX-012` | Ambient dust motes | Always (menu, rooms) | `AST-VFX-016` slow drift, pooled ≤ 24 | loop | lin | Yes | FX | pauses on pause/popup | none | — | — | P3 |
| `ANM-VFX-013` | Echo shimmer overlay | Echo objects present | `AST-VFX-015` slow shimmer | loop 1600 | eio | Yes | FX | — | static violet-cyan tint | — | — | P2 |
| `ANM-VFX-014` | Memory transformation wash | DM-008 anchor ignite | `AST-ENV-501` + `AST-VFX-014` fade in single ramp, no strobe | 600 | eo | No | Full screen | — | static golden tint card + label | `SFX-VFX-006` | `HAP-007` | P0 |
| `ANM-VFX-015` | Light threads payoff | Room solved | `AST-VFX-013` threads arc from Lux to gate | 1200 | eoB | No | FX | — | static threads off | `SFX-VFX-007` | `HAP-004` | P1 |
| `ANM-VFX-016` | Heart pulse glow loop | Finale, Heart Core awake | `AST-OBJ-037` glow breathe | 1400 | eio | Yes | FX | — | static glow | `SFX-VFX-011` | — | P2 |
| `ANM-VFX-017` | Safe-revert shimmer | DM-015 | 250 ms short shimmer at Lux's old and new cell | 250 | eo | No | FX | — | instant reposition | `SFX-VFX-009` | `HAP-006` | P1 |

### 2.6 Win / story / reward sequences (`ANM-PLAY-*`) — no fail sequence (`N/A — no fail state, ASM-007`)

| Anim ID | Target | Trigger | Description | Duration (ms) | Easing | Loop? | Layers | Interrupt behaviour | Reduced-motion alternative | Sound ID | Haptic | Priority |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `ANM-PLAY-001` | Room complete sequence | `SYS-009` | Timeline: 0 ms Lux cheer + slow-mo 0.5× for 400 ms + bloom → 600 ms threads → 1000 ms summary card slides in → 1400 ms title → 1600 ms summary lines → 1800 ms buttons appear → 2200 ms complete | 2200 | eo / eoB | No | SPR+FX+UI | buttons tappable from 1600 ms; tap before ignored | static summary card shown at 0 ms | `SFX-VFX-007` + `MUS-012` (quiet dip 200 ms before) | `HAP-004` | P0 |
| `ANM-PLAY-002` | Goal-met exit unlock beat | `SYS-006` | Gate unlock + checklist tick + brief camera settle | 800 | eo | No | SPR+FX+CAM | retriggers if goal toggles | static open gate | `SFX-OBJ-016` | `HAP-002` | P0 |
| `ANM-PLAY-003` | Chapter complete ceremony | Chapter closing beat done | Banner, threads converge, region relight, emblem — skippable after 800 ms | 3500 | eio | No | UI+BG+FX | Skip → final card | static ceremony card | `MUS-013` + `SFX-MAP-003` | `HAP-005` | P1 |
| `ANM-PLAY-004` | Memory projection beat | Beat trigger | Vignette fade-in → wash → Sera/Mote/Vey appear → line 1 → line 2 → fade; 3000–6000 ms | 3000–6000 | eio | No | UI+SPR+FX | Skip at ≥ 500 ms closes | static vignette + text | `MUS-011` swell; `SFX-CHAR-008`/`009` | `HAP-007` | P1 |
| `ANM-PLAY-005` | Archive card unlock | New memory archived | Card thumb drops into archive stack with glow | 400 | eoB | No | UI | — | static card | `SFX-UI-010` | `HAP-005` | P2 |
| `ANM-PLAY-006` | Final decision card reveal | `SCR-PLAY-06` enters | Two equal cards rise + fade in | 600 | eoB | No | UI | tap skips to static | static cards | `SFX-UI-005` | — | P1 |
| `ANM-PLAY-007` | Epilogue reveal | Choice confirmed | Fade from Heart to epilogue vista + text lines | 800 | eio | No | UI+BG | — | static epilogue card | `MUS-014` | `HAP-005` | P1 |

### 2.7 Tutorial (`ANM-TUT-*`)

| Anim ID | Target | Trigger | Description | Duration (ms) | Easing | Loop? | Layers | Interrupt behaviour | Reduced-motion alternative | Sound ID | Haptic | Priority |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `ANM-TUT-001` | Hand tap | Prompt shows a tap | Hand taps target twice, soft ring | 1200 | eio | Yes | UI world | hides on action | static hand | `SFX-TUT-001` | — | P2 |
| `ANM-TUT-002` | Drag / rotate path trace | Prompt shows slide or rotate | Arrow traces along rail or arc | 800 | eio | Yes | UI world | hides on action | static arrow | `SFX-TUT-001` | — | P2 |
| `ANM-TUT-003` | Highlight ring pulse | Tier-2 hint / prompt focus | Ring scales 1→1.06 pulse around element | 3000 | eio | Yes | FX | — | static ring 3 s | `SFX-CHAR-006` | — | P1 |
| `ANM-TUT-004` | Arrow bounce | Prompt points at target | Arrow bobs 8 px toward target | 1000 | eio | Yes | UI world | hides on action | static arrow | — | — | P3 |
| `ANM-TUT-005` | Wrong-input nudge | Invalid tap during tutorial | Pointer shakes gently then settles | 300 | eio | No | UI world | — | none | `SFX-TUT-002` | — | P3 |
| `ANM-TUT-006` | Skip / replay chip fade | Prompt dismissed | Chip fades 160 ms | 160 | eo | No | UI | — | instant | — | — | P3 |

### 2.8 Ambient background / foreground layer loops (`ANM-AMB-*`, one per layer and foreground; loops are procedural — shader/UV/transform — no generated frames)

| Anim ID | Target layer | Trigger | Description | Duration (ms) | Easing | Loop? | Layers | Interrupt behaviour | Reduced-motion alternative | Sound ID | Haptic | Priority |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `ANM-AMB-101` | Ch1 far (`AST-ENV-101`) | Room active | Fog drift + faint star twinkle | 12000 | lin | Yes | BG | pauses on Pause/popup | none | — | — | P3 |
| `ANM-AMB-102` | Ch1 mid (`AST-ENV-102`) | Room active | Ember flicker in ruins | 8000 | eio | Yes | BG | pauses | none | — | — | P3 |
| `ANM-AMB-103` | Ch1 near (`AST-ENV-103`) | Room active | Ivy sway, chain sway ±2° | 6000 | eio | Yes | BG | pauses | none | — | — | P3 |
| `ANM-AMB-104` | Ch1 foreground (`AST-ENV-104`) | Room active | Slow dust drift upward | 10000 | lin | Yes | BG | pauses | none | — | — | P3 |
| `ANM-AMB-201` | Ch2 far (`AST-ENV-201`) | Room active | Shelf-glow shimmer | 12000 | eio | Yes | BG | pauses | none | — | — | P3 |
| `ANM-AMB-202` | Ch2 mid (`AST-ENV-202`) | Room active | Light-thread sway | 9000 | eio | Yes | BG | pauses | none | — | — | P3 |
| `ANM-AMB-203` | Ch2 near (`AST-ENV-203`) | Room active | Water ripple reflection scroll | 7000 | lin | Yes | BG | pauses | none | — | — | P3 |
| `ANM-AMB-204` | Ch2 foreground (`AST-ENV-204`) | Room active | Drifting pages / glow spores | 11000 | lin | Yes | BG | pauses | none | — | — | P3 |
| `ANM-AMB-301` | Ch3 far (`AST-ENV-301`) | Room active | Crystal glimmer | 14000 | eio | Yes | BG | pauses | none | — | — | P3 |
| `ANM-AMB-302` | Ch3 mid (`AST-ENV-302`) | Room active | Caustic refraction drift | 10000 | lin | Yes | BG | pauses | none | — | — | P3 |
| `ANM-AMB-303` | Ch3 near (`AST-ENV-303`) | Room active | Veil shard shimmer | 8000 | eio | Yes | BG | pauses | none | — | — | P3 |
| `ANM-AMB-304` | Ch3 foreground (`AST-ENV-304`) | Room active | Floating shard motes | 12000 | lin | Yes | BG | pauses | none | — | — | P3 |
| `ANM-AMB-401` | Ch4 far (`AST-ENV-401`) | Room active | Starfield drift | 16000 | lin | Yes | BG | pauses | none | — | — | P3 |
| `ANM-AMB-402` | Ch4 mid (`AST-ENV-402`) | Room active | Ring-heart slow rotation | 14000 | lin | Yes | BG | pauses | none | — | — | P3 |
| `ANM-AMB-403` | Ch4 near (`AST-ENV-403`) | Room active | Light-ribbon pulse | 10000 | eio | Yes | BG | pauses | none | — | — | P3 |
| `ANM-AMB-404` | Ch4 foreground (`AST-ENV-404`) | Room active | Rising embers | 12000 | lin | Yes | BG | pauses | none | — | — | P3 |

### 2.9 Camera (`ANM-CAM-*`)

| Anim ID | Target | Trigger | Description | Duration (ms) | Easing | Loop? | Layers | Interrupt behaviour | Reduced-motion alternative | Sound ID | Haptic | Priority |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `ANM-CAM-001` | Room enter | Room loads → ACTIVE | Ease-in from 1.06× to 1.0× centred framing | 600 | eoB | No | CAM | snaps to final frame | instant cut to final frame | — | — | P1 |
| `ANM-CAM-002` | Story shot push-in | `SCR-PLAY-03` opens | 2 % push-in on vignette | 1200 | eio | No | CAM | cuts on skip | static frame | — | — | P3 |
| `ANM-CAM-003` | Memory focus pull | Anchor ignites | 1.03× slow focus toward anchor | 800 | eio | No | CAM | cuts back on next input | static framing | — | — | P2 |
| `ANM-CAM-004` | Exit gate reveal | Goal met | Brief 1.02× nudge toward gate | 700 | eoB | No | CAM | — | none | — | — | P2 |

**Total animation IDs: 137** — UI 28, MAP 8, OBJ 31, CHAR 20 (frame-based sheets), VFX 17, PLAY 7, TUT 6, AMB 16, CAM 4.

### 2.10 2.5D animation rules applied

- **Faux lighting & bevels:** press travel equals bevel height (primary 10 px, others 8 px; `ANM-UI-012`); depth scale/parallax factors far 0.15, mid 0.4, near 0.8, foreground 1.2; drop-shadow offset scales with elevation (E1 6 px → E2 12 px → E3 16 px); squash-and-stretch 1.00→1.06–1.15 on object activation sells soft 3D body.
- **Sprite-sheet vs procedural:** character sheets (`ANM-CHAR-*`) are pre-rendered frame sheets (the only frame-based outputs); everything else is procedural tween/shader/UV using `AST-*` sprites.
- **Performance rules:** max active particle systems 12; max particles per burst 32 (step 5), 24 (step 4), 16 (step 3), 8 (step 2), 4 (step 1); pooled rings/sparks (pool 48); ambient loops use one shared material + UV offset per layer (no per-frame allocations); layers off-screen or paused stop their drivers; target ≤ 0.5 ms total animation update per frame on low-end Android (ASM).

### 2.11 Reduced-motion mode (exact list; toggle in `SCR-SYS-02`)

| Removed / simplified | Replacement |
|---|---|
| Slow-motion payoff (`ANM-VFX-010`) | None — normal time |
| Camera enter/zoom/push-in/nudge (`ANM-CAM-001..004`, `ANM-VFX-011`) | Instant cuts |
| Screen shake / error shake (`ANM-UI-017`) | None (colour + icon only) |
| Memory wash & echo shimmer animation (`ANM-VFX-014`, `ANM-VFX-013`) | Static golden tint card with "remembered" label / static violet-cyan tint |
| Particle bursts, petals, threads (`ANM-VFX-001..005`, `ANM-VFX-015`, `ANM-UI-025`) | Static ring/outline/badge/tick/card for 150–400 ms |
| Ambient layer drift & foreground loops (`ANM-AMB-*`), dust (`ANM-VFX-012`), map ambient loops (`ANM-MAP-006..008`) | Static layers |
| Button idle breathing, focus pulse, spring overshoot (`ANM-UI-010/011/013`) | Instant colour + static ring |
| Locked wiggle, tutorial hand tap/bounce/trace loops (`ANM-UI-015`, `ANM-TUT-001/002/004`) | Static icon/arrow |
| Character idle/walk cycles (`ANM-CHAR-001/002/011/022/032`) | Single static frame; Lux slides cell-to-cell without cycle |
| Beam ribbon draw/flow (`ANM-VFX-006/008/009`) | Beams appear instantly as static ribbons |
| Keep | Colour, outline, text labels, sound (unless sound off too) |

### 2.12 Photosensitivity

Follow the limits owned by `accessibility-localization.md`: **no more than 3 flashes per second; no full-screen white flash.** No animation in this file flashes the full screen: step-4 white `#FFFFFF` is a local glow on Lux ≤ 600 ms; the memory wash is a single 600 ms luminance ramp with no repeated on/off; spectral-gate deflect flash is rate-limited to 1 per 500 ms and is local. Verified by frame-by-frame review (TC-A11Y-005).

### 2.13 Naming convention and animation acceptance

`ANM-<AREA>-<NNN>`; areas UI, MAP, OBJ, CHAR, VFX, PLAY, TUT, AMB, CAM. File names: `char_<name>_<anim>.png` (sheets), procedural IDs appear only in code/tables.

- [x] Every animation ID has a trigger, duration, easing, loop flag, interrupt behaviour, reduced-motion alternative, sound ID or `—`, haptic or `—`, priority.
- [x] Every category that exists has real `ANM` IDs: screens/transitions, menu/UI, buttons full state set (`ANM-UI-010`–`017`), map, gameplay objects (idle + action), characters (idle/appear/act/exit), feedback juice, win sequences, tutorial, reward moments, ambient layers (far/mid/near/foreground × 4 chapters), colour-combo steps (1–5), camera.
- [x] Buttons have the full state animation set with exact ms and bevel travel (§2.1, §2.10).
- [x] Every background/foreground layer has an ambient loop ID (`ANM-AMB-101`..`404`).
- [x] Every colour-combo step has an animation and pitch pairing (`ANM-VFX-001`..`005` ↔ `SFX-VFX-001`..`005`).
- [x] Reduced-motion mode list is complete (§2.11) and every row has its alternative.
- [x] Lose sequence `N/A — no fail state`.
- [x] Photosensitivity limits referenced; no full-screen flash animation.

## 3. Audio direction and sound specification

**Mood:** *"quiet cathedral of light"* — warm felt piano, glass chimes, soft strings/cello, wooden-percussion ticks, airy pads. No harsh alarms, no buzzer, no EDM, no slot-machine jingles. Instruments: felt piano, celesta/glass chimes, harp, warm cello, soft synth pad, wooden block/brass clicks, breathy flute. Character sound personality: Lux = footsteps + warm hum; Mote = small glass chime; Sera = bright chime + airy non-verbal "light voice"; Vey = low warm cello-like hum. Intended feeling: menu = calm welcome; gameplay = focused hush with gentle pulse; payoff = warm full chord and release; recovery = soft, never punishing; afterglow = hush + chime.

Pitch scheme: repeated action ticks use G4; small success A4; strong chain C5; payoff D5; milestone E5 (C-major pentatonic, up to two octaves, resets when chain ends — owned by `references/game-feel-and-reward.md` §3). Variants: 3–5 variants with ±2–4 % random pitch for repeated sounds (as listed). Quiet dip: 200 ms music/SFX duck immediately before `SFX-OBJ-006`, `SFX-VFX-007`, `MUS-011`, `MUS-013`, `MUS-014`.

### 3.1 Sound effects (60 base IDs; 75 variant outputs)

| Sound ID | Target / character | Action or state | Description | Variants | Length (ms) | Pitch range | Priority | Mix group | Sound-off visual substitute |
|---|---|---|---|---|---|---|---|---|---|
| `SFX-UI-001` | UI buttons | Button activate | Soft warm tick + tiny glass ping | v1–v3 (±4 % pitch) | 90 | G4 | P1 | UI | Press-down/spring animation + focus ring |
| `SFX-UI-002` | UI | Back / cancel | Soft descending two-note tick | 1 | 110 | G4→E4 | P1 | UI | Back screen transition |
| `SFX-UI-003` | UI toggle | Toggle → on | Rising blip + click | 1 | 100 | A4 | P1 | UI | Knob right, amber track |
| `SFX-UI-004` | UI toggle | Toggle → off | Falling blip + click | 1 | 100 | E4 | P1 | UI | Knob left, slate track |
| `SFX-UI-005` | Popups | Popup / screen open | Soft paper-and-chime rise | 1 | 180 | C5 | P1 | UI | Popup open animation |
| `SFX-UI-006` | Popups | Popup close | Soft falling chime | 1 | 150 | G4 | P1 | UI | Popup close animation |
| `SFX-UI-007` | Pre-room card | Card appears | Warm two-note welcome | 1 | 400 | C5→E5 | P2 | UI | Card reveal animation + text |
| `SFX-UI-008` | Locked targets | Locked node / closed gate tapped | Soft muted clunk | 1 | 120 | — | P2 | UI | Locked wiggle + lock icon |
| `SFX-UI-009` | Dialogs | Error dialog / soft error | Gentle low two-note "hmm" (never a buzzer) | 1 | 250 | A3→F3 | P2 | UI | Shake + text |
| `SFX-UI-010` | Memory Archive | New memory archived | Paper stamp + shimmer | 1 | 350 | E5 | P2 | UI | Card stamp animation + label |
| `SFX-UI-011` | Sliders | Slider value step | Tiny wooden tick | v1–v2 (±3 %) | 40 | — | P3 | UI | Fill moves |
| `SFX-UI-012` | Tabs | Tab change | Soft page-flip tick | 1 | 90 | — | P3 | UI | Underline slide |
| `SFX-MAP-001` | Journey Map | Node newly solved | Lamp-light rising chime | 1 | 600 | A4→D5 | P1 | SFX | Lit node + ring burst `ANM-MAP-001` |
| `SFX-MAP-002` | Journey Map | Thread connects | Shimmering thread run | 1 | 600 | C5 | P2 | SFX | Thread drawn |
| `SFX-MAP-003` | Journey Map | Chapter banner reveal | Warm brass horn + chime | 1 | 900 | C4–E5 | P2 | SFX | Banner animation + text |
| `SFX-OBJ-001` | Mirror | Toggled / rotated | Brass click + soft whoosh | v1–v3 (±2 %) | 160 | G4 | P0 | SFX | Mirror rotates + ring pulse + shape |
| `SFX-OBJ-002` | Light Tower | Rotated | Stone-brass ratchet | v1–v2 (±2 %) | 260 | G4→A4 | P0 | SFX | Tower rotation + arrow ring |
| `SFX-OBJ-003` | Rail Mirror | Moved | Rolling brass slide + snap | v1–v2 (±2 %) | 240 | G4 | P1 | SFX | Slide + settle bounce |
| `SFX-OBJ-004` | Receiver | Activates | Warm lamp chime | v1–v2 | 320 | A4 (→C5 in chain) | P1 | SFX | Lamp fills + checklist tick |
| `SFX-OBJ-005` | Receiver | Deactivates | Soft falling two-note | 1 | 240 | A4→F4 | P1 | SFX | Lamp dims + untick |
| `SFX-OBJ-006` | Memory Anchor | Ignites | Deep warm bell + airy bloom | 1 | 700 | C5 | P0 | SFX | Anchor blaze + memory wash + label |
| `SFX-OBJ-007` | Memory Anchor | Extinguishes | Soft closing bell | 1 | 400 | C5→G4 | P1 | SFX | Anchor dims + past fades |
| `SFX-OBJ-008` | Past-state objects | Materialise | Shimmering harp sweep + soft stone settle | 1 | 600 | C5–E5 | P1 | SFX | Golden materialise + "remembered" label |
| `SFX-OBJ-009` | Past-state objects | Dematerialise | Soft ash whisper descending | 1 | 450 | E5→A4 | P1 | SFX | Ash fade |
| `SFX-OBJ-010` | Shade Seal | Opens | Soft stone slide + breathy reveal | 1 | 380 | A4 | P1 | SFX | Arch opens + smoke ribbon |
| `SFX-OBJ-011` | Shade Seal | Closes | Soft stone settle | 1 | 300 | — | P2 | SFX | Arch closes |
| `SFX-OBJ-012` | Spectral Gate | Idle hum | Airy glass hum loop | 1 (loop) | 1200 loop | — | P3 | SFX | Shape badge shimmer always visible |
| `SFX-OBJ-013` | Spectral Gate | Deflects wrong channel | Dull soft thud + shape "tink" | 1 | 160 | — | P1 | SFX | Badge flash + blocked spark |
| `SFX-OBJ-014` | Trigger Mechanism | Powers on | Gear wind-up rising | 1 | 450 | G3→C4 | P1 | SFX | Gear ring turns + glow |
| `SFX-OBJ-015` | Trigger Mechanism | Powers off | Gear wind-down | 1 | 450 | C4→G3 | P2 | SFX | Gear ring stops |
| `SFX-OBJ-016` | Exit Gate | Unlocks | Ascending stone-and-chime unlock | 1 | 800 | C5→G5 | P0 | SFX | Gate opens + checklist complete |
| `SFX-OBJ-017` | Prism | White enters prism | Crystalline three-note arpeggio | v1–v2 | 420 | A4–C5–E5 | P1 | SFX | Three ribbons + shape badges |
| `SFX-OBJ-018` | Blocker | Beam stopped | Soft stone "tump" | v1–v2 (±2 %) | 150 | — | P2 | SFX | Impact spark + smoke ray |
| `SFX-OBJ-019` | Tuned Tower | Channel changes | Prism click + rising glass tone per channel | v1–v2 | 260 | Amber A4 / Cyan C5 / Violet E5 | P1 | SFX | Badge shape + glow colour changes |
| `SFX-OBJ-020` | Echo objects | Materialise | Glassy violet-cyan shimmer sweep | 1 | 550 | E5 | P1 | SFX | Shimmer materialise |
| `SFX-OBJ-021` | Echo objects | Dematerialise | Soft descending glass shimmer | 1 | 450 | E5→A4 | P1 | SFX | Shimmer fade |
| `SFX-CHAR-001` | Lux | Walking | Soft cloth-and-stone steps | v1–v4 (±4 %) | 110 | — | P2 | Characters | Walk bob animation |
| `SFX-CHAR-002` | Lux | Room complete cheer | Bright short hum + chime (non-verbal) | 1 | 500 | C5–E5 | P1 | Characters | Cheer animation |
| `SFX-CHAR-003` | Lux | Surprised | Quick soft inhale-like chime (non-verbal) | 1 | 300 | A4→C5 | P2 | Characters | Surprised animation |
| `SFX-CHAR-004` | Lux | Operating element | Gentle hum while turning | 1 | 300 | G4 | P2 | Characters | Operate gesture |
| `SFX-CHAR-005` | Mote | Idle float / auto-assist pulse | Soft glass chime | v1–v2 (±2 %) | 300 | E5 | P3 | Characters | Mote float/pulse animation |
| `SFX-CHAR-006` | Mote | Hint point / target named | Bright rising glass chime | 1 | 350 | A4→E5 | P1 | Characters | Glide + highlight ring + text |
| `SFX-CHAR-007` | Mote | Excited (archive/room) | Quick triple chime upward | 1 | 450 | C5–E5 | P1 | Characters | Spin + card stamp |
| `SFX-CHAR-008` | Sera | Memory beats | Airy non-verbal melodic murmur loop (no words) | 1 (loop) | 1500 loop | C5–G5 | P2 | Characters | On-screen text + portrait (captions) |
| `SFX-CHAR-009` | Vey | Vey beats | Low warm non-verbal cello-like hum loop | 1 (loop) | 1500 loop | C3–G3 | P2 | Characters | On-screen text + portrait (captions) |
| `SFX-CHAR-010` | Lux | Wonder | Soft rising "oh" chime (non-verbal) | 1 | 450 | C5→E5 | P3 | Characters | Look-up animation |
| `SFX-CHAR-011` | Lux | Soft sad | Soft low descending hum | 1 | 500 | A4→F4 | P3 | Characters | Soft sad animation |
| `SFX-VFX-001` | Combo step 1 | Manipulation tick | Soft pentatonic spark | 1 | 90 | G4 392 Hz | P1 | SFX | Step-1 ring pulse |
| `SFX-VFX-002` | Combo step 2 | Small success | Brighter pluck | 1 | 140 | A4 440 Hz | P1 | SFX | Step-2 glow ring |
| `SFX-VFX-003` | Combo step 3 | Strong chain | Warm bell pluck | 1 | 200 | C5 523.25 Hz | P1 | SFX | Step-3 triple ring |
| `SFX-VFX-004` | Combo step 4 | Room solved (pitch note) | Rich bell + bloom | 1 | 700 | D5 587.33 Hz | P0 | SFX | Step-4 bloom + threads |
| `SFX-VFX-005` | Combo step 5 | Milestone (pitch note) | Layered chime with octave shimmer | 1 | 1200 | E5 659.25 Hz | P1 | SFX | Step-5 prism petals |
| `SFX-VFX-006` | Memory wash | Transformation wash | Airy rising shimmer swell | 1 | 900 | — | P1 | SFX | Wash + "remembered" label |
| `SFX-VFX-007` | DM-010 payoff | Room solved chord | Full warm major chord with soft bell | 1 | 1400 | C major (C4-E4-G4-C5) | P0 | SFX | Summary card + emblem + threads |
| `SFX-VFX-008` | Milestone sparkle | Prism petal visual | Soft sparkle cascade | 1 | 900 | — | P3 | SFX | Petals drawn |
| `SFX-VFX-009` | Safe revert / unlight | Lux returned safe, beam leaves | Gentle descending two-note (soft, never harsh) | 1 | 350 | A4→F4 | P1 | SFX | Rewind shimmer + "Back to solid ground" |
| `SFX-VFX-010` | Beams | Beams present | Soft low airy hum loop | 1 (loop) | 2000 loop | — | P3 | SFX | Beam ribbons always visible |
| `SFX-VFX-011` | Heart Core | Finale heart | Deep warm slow pulse loop | 1 (loop) | 1600 loop | — | P1 | SFX | Heart glow pulse |
| `SFX-TUT-001` | Tutorial | Prompt appears | Soft two-note question chime | 1 | 250 | C5→A4 | P2 | UI | Bubble + pointer |
| `SFX-TUT-002` | Tutorial | Wrong-input nudge | Very soft wooden "tok" | 1 | 120 | — | P3 | UI | Nudge animation |

### 3.2 Music system

| Music ID | Track / layer | When it plays | Mood | Tempo (BPM) | Key | Length | Loop points | Fade in / out (ms) |
|---|---|---|---|---|---|---|---|---|
| `MUS-001` | Main theme | Splash + Main Menu | Calm warmth, a question left open | 72 | C major (pentatonic-leaning) | 96 s | 0 → 96 s seamless | in 800 / out 1200 |
| `MUS-002` | Journey Map theme | Journey Map + Archive | Wandering wonder, gentle motion | 80 | A minor → C major lift | 80 s | 0 → 80 s | in 800 / out 800 |
| `MUS-003` | Chapter 1 base layer | All Ch1 rooms | Hushed curiosity, sparse | 76 | C major | 72 s | 0 → 72 s | in 800 / out 600 |
| `MUS-004` | Chapter 1 melody layer | Ch1 when ≥ 1 receiver active or an anchor lit | Hopeful felt-piano melody | 76 | C major | 72 s | 0 → 72 s (synced to MUS-003) | in 900 / out 900 |
| `MUS-005` | Chapter 2 base layer | All Ch2 rooms | Warm archive, teal-gold glow | 74 | F major | 72 s | 0 → 72 s | in 800 / out 600 |
| `MUS-006` | Chapter 2 melody layer | Ch2 layer trigger (same rule) | Celesta + harp melody | 74 | F major | 72 s | 0 → 72 s | in 900 / out 900 |
| `MUS-007` | Chapter 3 base layer | All Ch3 rooms | Shimmering, slightly mysterious | 78 | D minor / Dorian | 72 s | 0 → 72 s | in 800 / out 600 |
| `MUS-008` | Chapter 3 melody layer | Ch3 layer trigger | Glassy arpeggio melody | 78 | D Dorian | 72 s | 0 → 72 s | in 900 / out 900 |
| `MUS-009` | Chapter 4 base layer | All Ch4 rooms | Solemn, resolute, rising | 70 | C minor → C major | 72 s | 0 → 72 s | in 800 / out 600 |
| `MUS-010` | Chapter 4 melody layer | Ch4 layer trigger | Cello + choir-like pad melody | 70 | C minor → C major | 72 s | 0 → 72 s | in 900 / out 900 |
| `MUS-011` | Memory reveal swell | Memory Anchor ignite / memory beat start | Awe, airy bloom | 66 | C major | 6 s | one-shot | in 200 (after quiet dip) / out 600 |
| `MUS-012` | Room solved stinger | Room Complete | Warm release | 76 | C major | 2.4 s | one-shot | in 80 / out 300 |
| `MUS-013` | Chapter complete theme | Chapter ceremony | Pride, gratitude, world relit | 78 | C major → G major | 12 s | one-shot | in 120 / out 800 |
| `MUS-014` | Final decision & epilogue theme | Final decision + epilogue | Tender gravity → hope | 68 | C major (RELIGHT) / A major→C (RELEASE) variants share stems | 48 s loop + ending | 0 → 48 s loop | in 1200 / out 1500 |

**Adaptive rule (Ch1–Ch4 rooms):** base layer always playing; melody layer fades in (900 ms) when at least one required receiver is active OR a memory/veil anchor is lit, and fades out when neither is true. **Transitions:** Menu → Map crossfade 800 ms; Map → room card fades in chapter base (800 ms); room room → card cross-fade 600 ms; Pause ducks music 6 dB (80 ms attack) and restores on resume (350 ms release); app background — mute with restore. **Silence rules:** 200 ms quiet dip (music ducked −12 dB + SFX bus held) immediately before `MUS-011`, `MUS-012`/`SFX-VFX-007`, `MUS-013`, `MUS-014` starts. **Pause:** music continues at −6 dB on Pause; web/desktop focus loss mutes until focus returns, then restores to prior state.

### 3.3 Mixing, technical and sound-off

| Item | Value (ASM) |
|---|---|
| Mixer groups | Master 0 dB · Music −4 dB · SFX −2 dB · UI −6 dB · Characters −4 dB |
| Loudness target | −16 LUFS integrated, true peak < −1 dBTP; verify per platform at build (iOS/Android loudness guidance and store policies — verify current platform policy) |
| Ducking | Music −6 dB under `MUS-011`/`012`/`013`/`014`, Pause and story beats; attack 80 ms, release 350 ms; quiet dip −12 dB for 200 ms before payoff stingers |
| Voice limit / priority | 16 simultaneous voices; priorities P0 > P1 > P2 > P3; lowest-priority oldest voice stolen; max 4 instances of the same SFX ID |
| Pitch variation | Repeated actions: 3–5 variants (listed) with ±2–4 % random pitch (seeded per session, logged for QA replay) |
| Formats / import | Music: Ogg Vorbis q0.6 stereo 44.1 kHz, streaming, loop metadata at loop points; SFX: WAV master → ADPCM/PCM 44.1 kHz mono 16-bit in build; character loops mono; UI mono; normalise all SFX to −3 dBFS peak before mixer |
| Memory budget | Compressed audio ≤ 24 MB total; only current chapter base + melody + shared SFX/UI banks/decode cache loaded; menu theme and current chapter during transitions (ASM) |
| Audio focus | Calls/notifications/other apps: duck to −12 dB or mute; restore on focus (350 ms fade); web audio unlock on first gesture (desktop build only; no web target at launch) |
| Sound-off path | Game fully completable with sound off: all dialogue is on-screen text; channel identity via shape+pattern+name; receiver/anchor/seal states via visuals and checklist; hints via text + highlight ring; reward via visuals + haptics (optional); warnings (spectral gate deflect, locked tap) via badge flash / wiggle. No information is carried by sound alone |

**Haptics map (optional; toggle in Settings, default Off; never the only feedback):**

| Haptic ID | Event | Pattern | Strength | Platform support | Off switch |
|---|---|---|---|---|---|
| `HAP-001` | Manipulation tick (`DM-001`, `002`, `013`, `014`, button press) | 8 ms tap | Light | iOS Taptic / Android vibration API | Settings → Haptics |
| `HAP-002` | Small success (`DM-004`, `006`, `009`, `017`) / reception | 10 ms + 10 ms double | Light | same | Settings |
| `HAP-003` | Mechanism power (`DM-002` mechanism, `OBJ-013`) | 20 ms low thump | Medium | same | Settings |
| `HAP-004` | Room solved payoff (`DM-010`, `019`) | 12 ms + 30 ms + 12 ms bloom | Medium | same | Settings |
| `HAP-005` | Milestone (`DM-011`, `017`, `018`) | 3 × 20 ms warm wave | Medium | same | Settings |
| `HAP-006` | Safe revert (`DM-015`) | 15 ms soft single | Light | same | Settings |
| `HAP-007` | Memory reveal (`DM-008`) | 40 ms slow swell | Medium | same | Settings |

**Audio asset list:** 60 base SFX (75 variant files) `SFX-UI-001..012`, `SFX-MAP-001..003`, `SFX-OBJ-001..021`, `SFX-CHAR-001..011`, `SFX-VFX-001..011`, `SFX-TUT-001..002`; 14 music tracks/layers `MUS-001..014`; 7 haptics `HAP-001..007`. Licences: all original (project-owned, composed/generated for this game), recorded in the licence register (`release-legal.md` §5). Prompts for every variant/track in `asset-engine.md`.

### 3.4 Audio acceptance criteria

- [x] Every animation and sound ID has a trigger, duration/timing, priority and sound-off or reduced-motion substitute where relevant.
- [x] Every category that exists has real IDs (screens, buttons, objects, characters, win, tutorial, ambient layers).
- [x] Buttons have the full state animation set with exact ms timings and depth travel.
- [x] Every background/foreground layer has an ambient loop ID (16 `ANM-AMB-*`).
- [x] Every colour-combo step has its animation and pitch pairing (steps 1–5 ↔ `ANM-VFX-001..005` ↔ `SFX-VFX-001..005`).
- [x] Music layers, triggers, transitions, mixer groups, ducking, voice limit and mute are set.
- [x] Loudness target and per-platform verification are stated (−16 LUFS / −1 dBTP, verify at build).
- [x] Reduced-motion alternatives, photosensitivity limits and sound-off path are complete.
- [x] Haptics have a map, toggle and non-haptic fallback.
- [x] Licences are recorded for every sound, track and font (original / OFL fonts).

**Compliance note:** No voice-over; Sera and Vey speak through non-verbal light voices while all dialogue is on-screen text (ASM-012). No harsh alarms or gambling-style sounds are specified. The SFX/MUS/HAP/ANM IDs are registered in `registers/id-registry.md` and traced in `registers/traceability.csv`; `asset-engine.md` lists every SFX variant and MUS track row plus the 20 frame-based character sheets; procedural animations are listed there as implementation rows with no generated output.
