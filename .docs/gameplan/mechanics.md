# Mechanics and Interaction — Laser Escape — The Last Lightkeeper

Owner module: `modules/mechanics-and-interaction.md`. Feedback timings and colour/pitch escalation are owned by `references/game-feel-and-reward.md`; measurable accessibility rules by `accessibility-localization.md`; per-room content by `levels.md`.

Conventions: every number below is `ASM` unless it is a hard rule from an owning file. Evidence labels per `SKILL.md`.

## 1. Core loop and play layers

**Core loop statement:** *Intention* — "I want light to reach that receiver / anchor." → *Action* — rotate a mirror, slide a rail mirror, turn a tower, tune a channel, walk Lux. → *System response* — the deterministic beam solver re-resolves every beam, shadow ray, receiver, anchor, past-state and mechanism. → *Feedback* — beam ribbons animate, receivers chime and light, anchors ignite with a memory wash, goal checklist ticks. → *Consequence* — doors, bridges and past-state paths open or vanish; Lux can walk where the light permits. → *Next decision* — step forward, re-aim for the next receiver, or finish the room.

```
Read room -> Plan path -> Manipulate element -> [Resolve beams] -> Feedback (beam/receiver/anchor)
      ^                                                        |
      |                                                        v
   Next room <- Exit Gate <- Goal met <- Walk revealed path <- Consequence
```

### Play layers

| Layer | Time scale | Goal | Core action | Feedback / reward | Needs served | Psych rationale and evidence strength |
|---|---|---|---|---|---|---|
| Micro | 0.1–3 s | Pleasant tactile manipulation | Tap mirror/tower, slide rail mirror | Rotate click ≤100 ms, glow ring step 1, pitch note G4 | Competence; calm focus | Direct manipulation + immediate feedback clarify cause and effect (`player-experience-principles.md` §4; Heuristic) |
| Level / room | 2–6 min | Solve the room | Read, plan and manipulate until the goal predicate is true, then reach the Exit Gate | Receiver chimes, memory transformation, Room Complete payoff (DM-010) | Competence; curiosity | Flow / sawtooth difficulty; insight ("aha") and peak-end closure (`game-feel-and-reward.md` §4; Heuristic) |
| Session | 10–20 min | 2–4 rooms + one story beat, stop cleanly | Room loop repeated, chapter story beat at boundaries | Room Complete summaries, Archive card, chapter milestone (DM-015) | Curiosity; relatedness | Zeigarnik/closure: each room closes; a gentle chapter tease opens the next (`player-experience-principles.md` §8; Limited) |
| Daily | 1 day | **N/A — no daily loop** (retention module NOT APPLICABLE; premium story adventure) | — | — | — | No habit loop is targeted; missing days has no cost |
| Long-term | Weeks (full story ≈ 2.5–4 h) | Restore the network and uncover the truth; reach the final decision | Master layered mechanics across 4 chapters | Chapter milestones, Memory Archive growth, two epilogues (DM-015, DM-016) | Relatedness; autonomy; completion | Narrative transportation and self-determination: the ending reflects the player's own choice (Heuristic/Limited) |

### Second-by-second loop (first room, 0–30 s)

| Time | Player | System |
|---|---|---|
| 0–2 s | Taps Continue → room card | Pre-room card `SCR-PLAY-01`: title, one-line goal, "Begin" |
| 2–6 s | Reads room: emitter, mirror, receiver, exit | Mote tutorial prompt `TUT-001`: "Tap the mirror to turn the light." |
| 6–10 s | Taps mirror | Mirror flips state, `ANM-OBJ-001` 180 ms, `SFX-OBJ-001` v1, glow step 1 (`DM-001`) |
| 10–14 s | Beam sweeps, hits receiver | Beam ribbon draws 240 ms, receiver activates (`DM-004`), goal checklist ticks |
| 14–18 s | Exit Gate unlocks, Lux walks | `ANM-OBJ-018` 700 ms, Lux walk `ANM-CHAR-002` 180 ms/cell |
| 18–22 s | Lux enters exit | Room Complete (`DM-010`), memory card added to Archive |
| 22–30 s | Reads summary, taps Next | Next room card loads (≤ 0.8 s target) |

### Minute-by-minute loop

Room card (3 s) → read/plan (20–60 s) → manipulations (5–12 actions, 10–60 s) → insight and goal (10–20 s) → walk to Exit Gate (3–10 s) → Room Complete payoff (2.2 s) → next room. Average room ≈ 3.5 min (ASM-005).

### Session loop

Session start → Journey Map shows next room → 2–4 rooms → chapter story beat when a chapter completes → Room Complete summary offers `Next room` or `Back to map` (clean stopping point) → save on every room completion, setting change and app pause.

**Natural stopping point:** the Room Complete overlay (`SCR-PLAY-04`) and chapter-end story card (`SCR-PLAY-07`).

---

## 2. Controls

Input is mapped to intents (`GAME-INPUT-01`); touch is primary, mouse + keyboard are equivalent, and a keyboard-only path exists for desktop. Focus navigation: `Tab`/`Shift+Tab` cycles interactive elements in reading order, `Enter`/`Space` activates, `Esc` backs out.

| Control ID | Action | Touch input | Mouse / keyboard / controller equivalent | Tolerance (drag threshold, snap distance, hit-box px) | Feedback (animation, sound, haptic) | Edge case |
|---|---|---|---|---|---|---|
| `CTRL-01` | Walk Lux left / right | Press-and-hold left or right on-screen half (or swipe-hold direction); or tap a walkable cell to walk there | A/D or ←/→ hold; gamepad left stick | Tap-to-walk target snaps to nearest walkable cell (≤ 48 px); hold threshold 12 px | `ANM-CHAR-002` walk, `SFX-CHAR-001` footsteps; no haptic | Holding into a wall or closed gate stops at edge; holding during story overlay is ignored |
| `CTRL-02` | Select / focus interactive element | Tap element | Click; Tab cycles, Enter operates; gamepad d-pad + A | Hit box ≥ 96×96 px (48 dp) at 1080p; minimum 8 px gap between targets | Focus ring `ANM-UI-011`, `SFX-UI-011` tick | Tapping empty space does nothing; two elements within 96 px are merged into one zoomed focus state on phones (design rule) |
| `CTRL-03` | Rotate a Mirror ("/" ↔ "\") | Tap mirror | Click / Enter on focused mirror | Debounced 150 ms per rotation; tap slop 16 px | `ANM-OBJ-001` 180 ms, `SFX-OBJ-001` v1–v3, `HAP-001` light tap | Rapid double tap before 150 ms counts once; rotation while story overlay open is ignored |
| `CTRL-04` | Rotate a Light Tower or Tuned Tower (4 facings, 90° clockwise per tap) | Tap tower | Click / Enter on focused tower | 150 ms debounce; tap slop 16 px | `ANM-OBJ-003` 260 ms, `SFX-OBJ-002` v1–v2 | Tower blocked from rotating during mechanism animation? No — input is queued and applied to final state; solver always resolves from final state |
| `CTRL-05` | Slide a Rail Mirror along its rail | Drag the mirror handle along the rail, or tap the rail destination cell | Drag with mouse; Left/Right when focused | Drag threshold 24 px to start; snaps to nearest rail cell (≤ 40 px) | `ANM-OBJ-005` 220 ms, `SFX-OBJ-003` v1–v2 | Releasing between cells snaps to nearest; dragging past the rail end clamps to end cell |
| `CTRL-06` | Tune a Tuned Tower's channel | Tap the channel badge on the tower | Click / C key when focused; badge cycles White → Amber → Cyan → Violet | 150 ms debounce | `ANM-OBJ-031` 300 ms, `SFX-OBJ-019` v1–v2, channel badge shape updates | Only exists in Chapter 4 rooms that contain Tuned Towers |
| `CTRL-07` | Undo last manipulation | Tap Undo HUD button | Z or Ctrl+Z | Debounce 200 ms | `ANM-UI-012` press, `SFX-UI-001`, reverse tick `SFX-OBJ-001` | Undo with empty history is disabled (not an error); Undo does not move Lux or close an open story overlay |
| `CTRL-08` | Reset room | Tap Reset HUD button (one-tap; no confirm because nothing is lost) | R | Debounce 300 ms | Soft room relight `ANM-UI-002` 300 ms, `SFX-UI-006` | Reset during goal-met state returns to initial state; nothing is lost (history cleared, undo unavailable after reset) |
| `CTRL-09` | Hint (Mote) | Tap Mote hint button | H | Debounce 300 ms; tier advances on each press | `ANM-CHAR-012` hint-point, `SFX-CHAR-006`, hint popup `SCR-PLAY-05` | Pressing after tier 3 repeats tier 3 (never an error); hint is always available in every room |
| `CTRL-10` | Pause | Tap Pause HUD button; Android back | Esc; gamepad Start | Debounce 300 ms | `SCR-SYS-01` popup in 220 ms, `SFX-UI-005` | Android back in gameplay always opens Pause (never exits); back on Pause closes it |
| `CTRL-11` | Skip / advance a story beat | Tap Skip or the advance chevron | Space / Enter | Debounce 300 ms | Story overlay closes 160 ms, `SFX-UI-006` | Skipping is always available after 0.5 s minimum display; beats stay replayable in the Archive |
| `CTRL-12` | Navigate menus / map / archive | Tap buttons | Click; Tab + Enter; Esc back | Debounce 300 ms on navigation | Button states `ANM-UI-010`–`017`, `SFX-UI-001` | Double-tap on Next/Continue carries only one navigation |
| `CTRL-13` | Adjust settings (sliders, toggles, text size) | Tap/drag | Drag slider with mouse; ←/→ on focused slider | Slider knob hit area 96×96 px; drag threshold 24 px | `ANM-UI-018` toggle, `ANM-UI-019/020` slider; preview feedback applies immediately | Settings apply live and persist; text-size change triggers layout tween `ANM-UI-028` (220 ms) |

Touch reachability: primary actions (Continue, Begin, Next, Undo, Hint, Pause) sit in the lower third on phones in landscape, reachable by thumbs; settings/map navigation sits in the centre/upper half where two-hand use is expected (ASM).

---

## 3. Rules

### 3.1 Board model

- A room is a grid of at most **20 columns × 11 rows** cells (96 × 96 px per cell at 1920 × 1080 reference; ASM). Column `x` runs left→right 0..19; row `y` runs top→bottom 0..10.
- Beams travel along cell centres in four cardinal directions: N (y−1), E (x+1), S (y+1), W (x−1).
- Light channels: **White** (full spectrum; emitted by Emitters, Light Towers and Tuned Towers set to White), **Amber**, **Cyan**, **Violet**. Non-colour codes: White = sunburst ☀ / triple band; Amber = circle ● / dotted band; Cyan = triangle ▲ / chevron band; Violet = diamond ◆ / lozenge band (`accessibility-localization.md`, `screens-and-ui.md`).
- Beam travel speed is a **visual** animation (6 cells / 0.24 s ≈ 40 ms per cell; ASM). The logical state is computed instantly and completely by the solver in the same frame as the player's action (REQ-001, REQ-002).

### 3.2 Optical rule table (authoritative; implemented by `GAME-BEAM-01`)

| Object | Incoming beam | Result |
|---|---|---|
| Empty cell | any | continues straight |
| Mirror `/` | any | E→N, N→E, W→S, S→W (channel unchanged) |
| Mirror `\` | any | E→S, S→E, W→N, N→W (channel unchanged) |
| Reflective Wall | any | same reflection map as its fixed diagonal; cannot be rotated |
| Prism | White | emits **three** beams: **Amber straight ahead**, **Cyan turned 90° clockwise** (right of travel), **Violet turned 90° counter-clockwise** (left of travel) |
| Prism | Amber / Cyan / Violet | passes straight through unchanged (a prism orbits a single channel) |
| Spectral Gate (colour C) | channel = C | passes straight |
| Spectral Gate (colour C) | any other channel, or White | **blocked** (beam stops at the gate cell; no Shadow Ray — only Blockers cast Shadow Rays) |
| Receiver (required channel R or Any) | matches R (Any matches all channels including White) | **Active** while lit; beam stops (absorbed) |
| Receiver (required channel R) | non-matching | blocked (beam stops); receiver stays inactive |
| Trigger Receiver | as Receiver | Active while lit; drives its linked Trigger Mechanism (section 4, OBJ-013); beam stops |
| Memory Anchor (required channel R or Any) | matches | **Lit** while lit; beam **passes through** (anchors do not absorb light) |
| Memory Anchor | non-matching | passes through without lighting the anchor (anchors are transparent and frequency-selective) |
| Veil Anchor (requires Violet) | Violet | **Lit** while lit; beam passes through |
| Veil Anchor | any other channel | passes through without lighting |
| Blocker | any | **blocked**; the Blocker emits a **Shadow Ray** in the beam's travel direction (section 3.4) |
| Shade Seal | any beam | beam passes through (seals do not block light); seal state depends only on Shadow Rays |
| Rail / Rail Mirror | as Mirror | same reflection map as the Rail Mirror's current orientation; the rail cell is not a blocker |
| Exit Gate | any | never blocks beams (it is a doorway); it blocks only Lux's movement while closed |
| Solid wall / floor `#` | any | blocked; absorbed (no Shadow Ray) |
| Room boundary | any | beam leaves the room and is discarded |
| Any beam re-entering a `(cell, direction, channel)` state already visited in its own path | any | that branch is terminated (**loop guard**) |
| Beam step budget | — | max **400** beam-cell steps per emitter per resolution; exceeding it terminates the branch and raises a validator warning (`test-notes.md`) |

**Beams do not interact with each other and do not affect Lux.** Lux can stand in a beam with no effect.

### 3.3 Memory projection, past state and echo state

- Each Memory Anchor (OBJ-008) is linked in room data to exactly one **Past-State Set** (`PS-<NNN>`): a list of cells that hold a Past-State Object (OBJ-009) while the anchor is Lit — walkable bridge/step tiles, a Past Mirror, or a restored machine part with its own beam rule.
- A Past-State Object exists **only while its linked anchor is Lit** and is resolved inside the same settle loop. When the anchor stops being lit, past-state objects disappear within one resolution (visual revert 400 ms, `ANM-OBJ-011`).
- **Safe-revert rule:** if Lux is standing in a cell that is walkable only because of a past-state or echo object when that object disappears, Lux is immediately returned (0.25 s rewind shimmer, `ANM-CHAR-010`) to the last cell she occupied that is walkable in the present state. No fail, no penalty, no progress lost (REQ-008; `DM-014`).
- Echo Objects (OBJ-016) follow the identical rule, linked to a Veil Anchor (OBJ-015) and requiring **Violet** light ("hidden dimension", Chapter 3). Echo objects render with the echo-shimmer overlay `AST-VFX-015`.
- Memory Anchors are frequency-selective but never block light, so a beam can light an anchor and continue to a Past Mirror behind it (used in `LVL-04-06`).

### 3.4 Shadow Rays and Shade Seals

- When a beam is stopped by a **Blocker**, a Shadow Ray starts in the next cell in the beam's travel direction and proceeds straight (never reflected, never split) marking every cell it crosses with `in_shadow = true` until it hits a solid `#` cell or leaves the room (max 20 cells). Shadow Rays pass through every non-solid object, including Shade Seals, mirrors, prisms and receivers.
- A Shade Seal (OBJ-011) is **open** while its own cell has `in_shadow = true` from at least one Shadow Ray, and closed otherwise. A closed Shade Seal is solid to Lux; an open one is walkable (a revealed door, bridge or catwalk). Shade Seals never block beams or Shadow Rays.
- Only Blockers create Shadow Rays. Walls, floors, gates and receivers absorb light without casting shadow (keeps shadows a deliberate, readable tool).

### 3.5 Triggers and mechanisms (settle loop)

- Trigger Mechanisms (OBJ-013) have exactly two states: **A (unpowered)** and **B (powered)** while their linked Trigger Receiver (OBJ-007) is Active. State B applies the mechanism's authored transform (for example a turntable mirror rotates 90°, a sliding mirror extends one cell, a lift raises a platform one cell).
- Resolution is a deterministic fixed-point:
  1. Start every mechanism in state **A** and clear all beams, shadow rays, receiver, anchor and seal states.
  2. Trace all emitter beams (rule table above) and Shadow Rays.
  3. Compute receiver states, anchors, past/echo objects and Shade Seals.
  4. Set every mechanism to B if its Trigger Receiver is Active, else A.
  5. If any mechanism state changed and iteration < **8**, go to step 2 with the new mechanism states.
  6. Otherwise the latest state is final. If iteration reaches 8 without convergence the room is marked **unstable**: the solver rejects the room in validation (authoring defect), and at runtime the previous stable state is kept and an error is logged (`ANL-020`).
- Mechanism transforms never move Lux; if a mechanism would materialise a solid into Lux's cell, Lux is pushed to the nearest free walkable cell on the same side.

### 3.6 Win, partial success and "fail"

- **Room goal predicate (exact):** `goal = ALL(required Receivers are Active) AND ALL(required Memory Anchors are Lit) AND ALL(required Veil Anchors are Lit)` for the required sets listed in the room data. A room with an empty required set has `goal = true` from load: its Exit Gate is always open and the room completes when Lux reaches and enters it.
- **Win:** while `goal = true` the Exit Gate is open (OBJ-018). When Lux enters the Exit Gate cell the room completes (`SYS-008` → `SYS-009` → `SYS-010`). The goal only opens the gate; the player may keep experimenting in the room before walking out.
- **Lose condition:** **none** (ASM-007). There are no timers, hazards, health, moves limit or resource limits. An unsolved configuration is not a failure.
- **Partial success:** the HUD goal checklist shows each required receiver/anchor with a non-colour state icon (dim outline = inactive, filled shape + tick = active). No near-miss percentages or "1 move short" messages are shown (`references/ethics.md` rule 9).
- **Scoring / stars / currency:** `N/A — no score, stars or currency in this game; room completion is binary and recorded with hints-used count only (see levels.md)`.
- **Combo/chain:** no score multiplier. Feedback escalation happens only through the colour-combo ladder in `reward-map.md` (steps 1–5) and resets at the end of each interaction or room.
- **Simultaneous win/lose resolution order:** `N/A — no lose condition exists`.
- **Limits:** no moves limit, no time limit, no lives. Undo history cap 256 actions (ASM; oldest dropped silently).

### 3.7 State model and transitions

Room states: `LOADING`, `BRIEFING` (pre-room card), `ACTIVE`, `STORY` (skippable beat overlay), `GOAL_MET` (substate of ACTIVE where the goal predicate is true), `PAUSED`, `EXITING`, `COMPLETE`, `ERROR`.

| SYS ID | From | Event / condition | To | Side effects |
|---|---|---|---|---|
| `SYS-001` | LOADING | Room data validated and scene ready (≤ 0.8 s target) | BRIEFING | Pre-room card `SCR-PLAY-01` shown; `ANL-007 room_start` fires when Begin is pressed, not here |
| `SYS-002` | BRIEFING | Begin tapped (or card dismissed) | ACTIVE | `ANL-007`; tutorial prompts eligible; save checkpoint "room entered" |
| `SYS-003` | ACTIVE / GOAL_MET | Pause tapped, Esc, Android back, app backgrounded | PAUSED | `SCR-SYS-01`; music duck 6 dB; timers none; state serialized |
| `SYS-003r` | PAUSED | Resume / app foregrounded | previous state (ACTIVE or GOAL_MET) | Music unducks; input re-enabled after 150 ms guard |
| `SYS-004` | ACTIVE / GOAL_MET | Story beat trigger (first entry, anchor reveal, chapter beat) | STORY | `SCR-PLAY-03`; `ANL-025 story_completed` on end/skip |
| `SYS-005` | STORY | Beat text finished or Skip tapped (≥ 0.5 s displayed) | ACTIVE / GOAL_MET | `ANL-024 story_skipped` if skipped; memory recorded to Archive (`ANL-013`) |
| `SYS-006` | ACTIVE | Goal predicate becomes true | GOAL_MET | Exit Gate opens `ANM-OBJ-018` 700 ms; `DM-009`; `ANL` room goal event |
| `SYS-007` | GOAL_MET | Goal predicate becomes false (player changes a manipulation) | ACTIVE | Exit Gate closes 300 ms; Lux inside a closing gate cell is pushed out to the nearest walkable cell |
| `SYS-008` | GOAL_MET | Lux enters the open Exit Gate cell | EXITING | Input locked for 0.6 s; `ANM-PLAY-001` starts |
| `SYS-009` | EXITING | Exit sequence finished (2.2 s total) | COMPLETE | Save written atomically; `ANL-008 room_complete`; `SCR-PLAY-04` |
| `SYS-010` | COMPLETE | `Next room` tapped | BRIEFING (next room) or STORY (chapter beat if last room of chapter) | Progress unlock applied; next card loads |
| `SYS-011` | ACTIVE / GOAL_MET | Reset or Restart tapped | ACTIVE (initial state) | History cleared; Lux and all elements restored to room initial state; no data lost; `ANL-012 reset_used` |
| `SYS-012` | LOADING | Room data invalid or scene fails to load | ERROR | Friendly popup `SCR-SYS-05` with Retry; `ANL-020 error_logged` |
| `SYS-013` | Any except LOADING/ERROR | App backgrounded / focus loss | PAUSED (or stays) | Immediate atomic save; audio ducked/muted; on resume restore previous state (`SYS-003r`) |
| `SYS-014` | COMPLETE | `Back to map` tapped | Journey Map (`SCR-MENU-02`) | None |

### 3.8 Edge cases

| Edge case | Rule |
|---|---|
| Zero manipulations available | Impossible in a valid room (solver rejects); Reset always works |
| Rapid taps on an element | Debounced 150 ms; queued inputs apply to final state; solver resolves final state only |
| Tap on exit gate while closed | Gate "locked" wiggle `ANM-UI-015` + soft `SFX-UI-008`; no error dialog |
| Lux on a past-state cell when anchor unlit | Safe-revert rule (3.3), `DM-014`, no penalty |
| Goal true then false while Lux walks into gate | Gate closes; Lux pushed to nearest walkable cell; no soft-lock (validated by solver: exit always reachable in goal state) |
| Mechanism settle does not converge | Authoring defect; solver rejects; runtime keeps previous stable state and logs error (`SYS-012` path) |
| Input during story overlay or exit sequence | Ignored (input lock); skip/advance only via `CTRL-11` |
| Pause / app background during animation | Logical state already final; animations resume from deterministic end state; no half-played stuck states |
| Offline / no network | Game is fully offline; no network features; analytics queue (if consented) caps and retries |
| Storage full / save fails | Save keeps previous backup; toast `SCR-SYS-05` (non-blocking) informs; game continues; `ANL-021 save_failed` |
| Long text / 150 % text | Layouts accommodate via `accessibility-localization.md`; room HUD text is minimal |

### 3.9 Restart and quit

- Restart/Reset never loses progress and has no confirmation.
- Leaving gameplay via Pause → `Quit to map` saves the current room entry state (manipulations inside an unfinished room are not persisted; the room restarts from its initial state unless completed). Confirmation dialog only if the room is in GOAL_MET and the player has not completed it? No progress is lost, so no confirmation is required; the pause menu shows "Progress is saved at every solved room."
- Android back on Journey Map prompts exit only with a friendly "Exit to device home?" dialog (`SCR-SYS-05` confirm variant); desktop window close exits directly (progress saved).

---

## 4. Objects, obstacles and collectibles

Non-physics game: **Physics values `N/A — not a physics game; uses grid/state rules`**. All behaviour is the deterministic rule table plus the states below.

| Object ID | Name | Category | First level | Behaviour and states | Counter-play | Earning / use / limit | Psych rationale | Animation / sound IDs |
|---|---|---|---|---|---|---|---|---|
| `OBJ-001` | Emitter (fixed light source) | Source | LVL-01-01 | Fixed position and facing; emits a White beam every resolution; states: emitting (always) | Cannot be changed; read its path | Present from room start; none | Clarity of cause: a visible source makes cause-effect obvious (Heuristic) | `ANM-OBJ-004` emit pulse; `SFX-VFX-010` beam hum loop |
| `OBJ-002` | Light Tower (rotatable emitter) | Source | LVL-01-03 | 4 facings; tap rotates 90° clockwise; emits White beam; states: facing N/E/S/W | Player rotates it | Unlimited rotations; undoable | Ownership and agency: the player turns the world's light (Heuristic) | `ANM-OBJ-003`, `SFX-OBJ-002` |
| `OBJ-003` | Mirror | Reflector | LVL-01-01 | 2 states `/` and `\`; reflects per rule table; tap toggles | Player toggles | Unlimited; undoable | Mastery of a simple rule (Research: self-determination) | `ANM-OBJ-001`, `SFX-OBJ-001` |
| `OBJ-004` | Reflective Wall | Fixed reflector | LVL-01-02 | Fixed diagonal `/` or `\`; cannot be rotated | Plan around it | Fixed scenery | Reading a room's constraints (Heuristic) | `ANM-OBJ-020` idle glint |
| `OBJ-005` | Prism | Splitter | LVL-02-01 | Fixed; White in → Amber straight, Cyan 90° clockwise (right), Violet 90° counter-clockwise (left); single channel passes straight | Choose the white beam's incoming direction | Fixed device | Insight: one beam becomes three (Heuristic) | `ANM-OBJ-023` idle shimmer, `ANM-OBJ-002` split flare; `SFX-OBJ-017` |
| `OBJ-006` | Receiver | Target | LVL-01-01 | Required channel: Any / Amber / Cyan / Violet; states dormant / active while lit; absorbs beam | Route the matching channel | Required receivers listed per room | Progress clarity, competence (Heuristic) | `ANM-OBJ-006` activate, `ANM-OBJ-007` deactivate, `ANM-OBJ-021` idle pulse; `SFX-OBJ-004` / `SFX-OBJ-005` |
| `OBJ-007` | Trigger Receiver | Target / control | LVL-03-04 | As Receiver (absorbs matching channel) plus powers its linked Trigger Mechanism while Active; always a required receiver | Route the matching channel and keep it lit | 1–2 per room max (ASM) | Causal chain satisfaction (Heuristic) | `ANM-OBJ-006/007`, `SFX-OBJ-004/005` |
| `OBJ-008` | Memory Anchor | Story / mechanic | LVL-01-04 | Required channel Any/Amber/Cyan/Violet; states dormant / lit while struck; beam passes through; while Lit its linked Past-State Set exists | Aim the matching channel at it | Every room may have 0–2; required flag per room | Curiosity and wonder; memory as tool (Limited: narrative transportation) | `ANM-OBJ-008` ignite, `ANM-OBJ-009` extinguish, `ANM-OBJ-022` idle hum; `SFX-OBJ-006` / `SFX-OBJ-007`; `MUS-011` swell |
| `OBJ-009` | Past-State Object | Environment state | LVL-01-04 | Exists only while linked anchor lit; kinds: walkable bridge/step tiles, Past Mirror (reflective per its diagonal), restored machine part (acts as Reflector or Prism per authored rule) | Keep the anchor lit while using it | Defined in the Past-State Set `PS-<NNN>` | "Light remembers everything" — the world visibly changes (Heuristic) | `ANM-OBJ-010` materialise, `ANM-OBJ-011` dematerialise; `SFX-OBJ-008` / `SFX-OBJ-009` |
| `OBJ-010` | Blocker | Obstacle / shadow source | LVL-02-04 | Solid to Lux; absorbs beams; emits a Shadow Ray in the beam's travel direction when it stops a beam | Aim a beam at it from the right side to place its shadow | Fixed | Insight via indirection (Heuristic) | `ANM-OBJ-019` idle (no sound) |
| `OBJ-011` | Shade Seal | Hidden passage | LVL-02-04 | Closed (solid to Lux) unless its cell is on a Shadow Ray; never blocks beams or shadows; states closed / open | Cast a Shadow Ray across it | Fixed | Discovery, "aha" (Heuristic) | `ANM-OBJ-012` open, `ANM-OBJ-013` close; `SFX-OBJ-010` / `SFX-OBJ-011` |
| `OBJ-012` | Spectral Gate | Filter | LVL-03-01 | Colour-coded Amber/Cyan/Violet; passes only its own colour; blocks all other colours and White | Split first, aim the matching channel | Fixed | Layered rule mastery (Heuristic) | `ANM-OBJ-014` shimmer loop, `ANM-OBJ-015` deflect flash; `SFX-OBJ-012` loop / `SFX-OBJ-013` deflect |
| `OBJ-013` | Trigger Mechanism | Environment mechanism | LVL-03-04 | 2 states (A unpowered / B powered) driven by linked Trigger Receiver inside the settle loop; authored transforms: turntable mirror (rotates 90°), sliding mirror (extends one cell), lift platform (raises 1 row) | Power its trigger receiver and use the transformed state | 0–2 per room (ASM) | Causal chaining and "aha" (Heuristic) | `ANM-OBJ-016` power-on, `ANM-OBJ-017` power-off; `SFX-OBJ-014` / `SFX-OBJ-015`; `HAP-003` |
| `OBJ-014` | Rail Mirror | Movable reflector | LVL-04-03 | Slides along a straight rail of 2–4 cells; always has a `/` or `\` state (tap rotates, drag slides); reflects per rule table | Slide and rotate it | Unlimited; undoable | Tactile ownership; spatial reasoning (Heuristic) | `ANM-OBJ-005` slide, `ANM-OBJ-001` rotate; `SFX-OBJ-003` |
| `OBJ-015` | Veil Anchor | Story / mechanic | LVL-03-03 | Requires Violet; beam passes through; while Lit its linked Echo Set exists ("hidden dimension") | Feed it Violet specifically | 0–2 per room | Awe and discovery (Heuristic) | `ANM-OBJ-025` activate, `ANM-OBJ-026` deactivate, `ANM-OBJ-022` idle hum; `SFX-OBJ-006/007` |
| `OBJ-016` | Echo Object | Hidden-layer state | LVL-03-03 | Exists only while linked Veil Anchor is Lit; kinds: walkable echo tiles, Echo Mirror (reflects any channel) | Keep the Veil Anchor lit in Violet | Defined in Echo Set `ES-<NNN>` | "Different frequencies reveal hidden dimensions" (Heuristic) | `ANM-OBJ-027` materialise, `ANM-OBJ-028` dematerialise; `SFX-OBJ-020/021` |
| `OBJ-017` | Tuned Tower | Source | LVL-04-01 | As Light Tower (4 facings) plus selectable channel White/Amber/Cyan/Violet via its badge | Rotate and tune it | 1–2 per room in Chapter 4 | Mastery and autonomy (Heuristic) | `ANM-OBJ-003`, `ANM-OBJ-031` tune; `SFX-OBJ-002`, `SFX-OBJ-019` |
| `OBJ-018` | Exit Gate | Goal gate | LVL-01-01 | Closed while `goal = false` (solid to Lux, no beam effect); open while true (walkable); entering while open completes the room | Satisfy the goal | 1 per room | Clear stopping point; closure (Limited: Zeigarnik) | `ANM-OBJ-018` unlock; `SFX-OBJ-016`; `DM-009` |
| `OBJ-019` | Lux | Player character | LVL-01-01 | Walks left/right on walkable cells (ground floor or open past/echo/seal cells); no jump, no fall, no damage; 180 ms per cell | Player moves her | Always present | Identification with the keeper (Limited: narrative transportation) | `ANM-CHAR-001`–`010`; `SFX-CHAR-001`–`004`, `010`, `011` |
| `OBJ-020` | Mote | Companion / hint UI | LVL-01-01 | Non-interactive floating spark; accompanies Lux; appears at hint button; never blocks | Player taps Mote button for hints | Always present | Relatedness, gentle guidance without shame (Limited) | `ANM-CHAR-011`–`015`; `SFX-CHAR-005`–`007` |
| `OBJ-021` | Heart Core | Finale spectacle | LVL-04-06 | Room-goal visual centrepiece (acts as Exit Gate target); cosmetic only; states dormant / awakened | Satisfy the goal of LVL-04-06 | Finale room only | Climax and awe (Heuristic) | `ANM-OBJ-029` awaken; `SFX-VFX-011` heart pulse |

**Power-ups / collectibles:** `N/A — none in the game; no currency or inventory`.

**Memory Archive entries** are story collectibles (narrative, not objects in rooms): recorded when a memory beat is first shown (`STB` IDs in `narrative.md`), viewable in `SCR-MENU-03`.

---

## 5. Physics and determinism

**Physics: `N/A — not a physics game`.** There are no Unity rigidbodies, colliders-as-physics, or non-deterministic solvers. Movement is cell-to-cell tweening authorised by the deterministic walkability grid.

Deterministic state rules:

- `ResolveRoom(roomDefinition, elementStates, luxCell)` is a **pure function** with no dependence on frame rate, device or time. The same inputs always produce the same `RoomState` (beam segments, shadow cells, receiver states, anchor states, past/echo object sets, mechanism states, seal states, walkable grid, goal flag, exit state).
- Integer cell coordinates and integer direction enums only; no floating-point comparison anywhere in the domain layer.
- Determinism proof required: 100 repeated evaluations of 20 representative room states (5 sample rooms × 4 states each) produce byte-identical serialized `RoomState` output on at least two device classes (low-end Android phone + desktop) — `TC-GP-001`, `TC-PRF-003`.
- No randomness is used in gameplay. Any future randomized hint or cosmetic variation must use a seeded service logged for QA (per `technical-plan.md`).
- "Stuck" detection: `N/A — Reset is always available and the solver guarantees every room is solvable from its initial state`; the only automated recovery is the safe-revert rule (3.3).
- Low FPS / high speed / app resume: logic resolves synchronously on input regardless of animation playback; on resume the room is rebuilt from saved `RoomSession` state (completed rooms) or initial state (unfinished room) and animations play from deterministic end states.
- Pooling: beam segments rendered via pooled `LineRenderer`/sprite ribbons; max active beams **12** (3 emitters × up to 4 branches incl. prisms, ASM); VFX pools capped per `animation-audio.md`.

---

## 6. Tutorial and onboarding

First launch: `SCR-PLAY-01` room card for LVL-01-01 → contextual coach marks (`SCR-TUT-01`) driven by room ID and state. Rules: teach one idea in a safe room before it is tested; prompts are text + hand/arrow overlays; every prompt has sound-off, reduced-motion and 150 % text variants; the tutorial can be skipped from any prompt ("Skip tips") and replayed from `SCR-SYS-06 How to Play` / Settings; a returning player with `tutorial_complete = true` sees no tutorial prompts unless replaying.

| Room | One idea taught | Prompt copy (max 2 short lines; localization keys `tut.<room>.<n>`) | Trigger | Exit condition |
|---|---|---|---|---|
| LVL-01-01 | Tap a mirror to turn light | `TUT-001`: "Tap the mirror to turn the light." / `TUT-002`: "Light the lamp. Then walk to the gate." | Room active, 1.5 s delay | First receiver activated |
| LVL-01-02 | Mirrors chain; reflective walls are fixed | `TUT-003`: "Some walls already hold the light. Use them." | Room active, 2 s | Goal met |
| LVL-01-03 | Towers rotate the source itself | `TUT-004`: "Tap the tower to turn the beam at its source." | First tap on empty space or 10 s idle | Tower rotated once and goal met |
| LVL-01-04 | Light restores the past | `TUT-005`: "That glow is a Memory Anchor. Light it and the world remembers." | Mirror rotated once | Anchor lit and Lux crosses |
| LVL-01-05 | Relief — combine gently | `TUT-006`: "Take your time. Nothing here can be lost." | Room active | Goal met |
| LVL-01-06 | Light every lamp at once | `TUT-007`: "All three lamps must shine together." | First receiver active | Goal met |
| LVL-02-01 | Prisms split white into three | `TUT-008`: "A prism splits white light: Amber goes straight, Cyan turns right, Violet turns left." | Room active | Goal met |
| LVL-02-02 | Lamps want specific colours | `TUT-009`: "Match each lamp's shape: ● Amber, ▲ Cyan, ◆ Violet." | First receiver active | Goal met |
| LVL-02-03 | The past can carry light | `TUT-010`: "A memory can hold a mirror." | Anchor lit for the first time | Goal met |
| LVL-02-04 | Shadows open what light hides | `TUT-011`: "Where a beam is blocked, shadow falls. Seals wake in shadow." | Room active, 3 s | Goal met |

Wrong input receives a gentle nudge (`ANM-TUT-005`, `SFX-TUT-002` soft) and never punishment. No timer anywhere in the tutorial.

---

## 7. Hints, undo and assist

- **Hint button:** Mote icon in the bottom-right HUD cluster (`SCR-PLAY-02`); always enabled in every room; free, unlimited; no currency or purchase exists (REQ-013, `ETH` EQ-15).
- **Hint source:** `GAME-SOLVER-01` computes the shortest solution from the **current** room state (current element states, not the initial state) to the goal, using the exact same rule code as the game. Hints therefore can never be wrong.
- **Three tiers per press** (tier persists while in the same room; resets to tier 1 on a new room or after the player changes a manipulation):
  - Tier 1 — *Nudge*: `SCR-PLAY-05` text line naming the kind of element to look at (e.g., "Look at the mirror on the left."), Mote glides to the element (`ANM-CHAR-012`).
  - Tier 2 — *Highlight*: the next element in the solver's shortest path pulses with a highlight ring (`ANM-TUT-003` 3 s).
  - Tier 3 — *Reveal step*: the element's target state is shown (ghost arrow/diagonal preview) and can be applied by the player; the solver's full path is not revealed at once.
- **Truthfulness:** a hint never claims something false; if the solver finds no path from a state, the room data is defective — the hint button then offers "Reset room" (which always has a solution).
- **Auto-assist:** if the player makes no state-changing action for **120 s** and has not opened a hint in that room, Mote drifts toward the hint button and pulses once (no popup, no sound if reduced feedback, max once per room). The player's choice (ignored / hint opened) is recorded only as the `hint_used` and `auto_hint_pulse_shown` flags (`ANL`). There is no "3 fails" trigger because there is no fail state.
- **Undo:** unlimited, steps back one player manipulation (mirror toggle, tower rotation, rail slide, channel tune); does not move Lux; does not affect Archive or progress; Undo with empty history is disabled. After Reset, history is cleared.
- **Paid hints / rewarded hints:** `N/A — business model is premium one-off with no purchases or ads (ASM-003); no paid convenience exists`.

---

## 8. Failure and recovery

- There is no fail state (ASM-007). The closest moments are "unrewarded configurations": the HUD checklist simply stays dim and the player can Reset, Undo or ask Mote.
- **Reset / Restart target:** ≤ 1 s from tap to playable (technical-plan budget 0.5 s room reload target; REQ-008). No confirmation because nothing is lost.
- **Safe-revert comfort** (`DM-014`): when Lux is returned from a vanished past/echo cell, the moment is framed warmly — soft rewind shimmer 250 ms, `SFX-VFX-009` gentle descending tone (never harsh), Mote blinks reassuringly; no screen, no blame text, no loss.
- **Honest feedback:** the only progress indicator is the goal checklist; no near-miss percentages, no streak counts, no "almost!" prompts tied to a sale or chance (ethics rule 9).
- Rewarded continue-after-fail: `N/A — no fail state, no ads`.
- **Exit unavailable:** none — the solver guarantees every room's goal state has a walkable path from Lux's position to the Exit Gate; if the player manages to walk away (they cannot leave the grid), Reset restores.

---

## 9. Mechanic list and rationale

| Mechanic ID | Name | Description and rules | Introduced level | Mastery arc (learn → practise → expert) | Psych rationale (need, principle, evidence strength) | UX risk and mitigation |
|---|---|---|---|---|---|---|
| `MECH-001` | Mirror Reflection | Tap mirrors to toggle `/` ↔ `\`; beams reflect per rule table | LVL-01-01 | Toggle one mirror → chain two mirrors → plan multi-mirror routes | Competence: clear rule + visible effect (Research: self-determination; Heuristic: flow) | Depth confusion in 2.5D → single gameplay plane + grid surface tint + beam trace preview (RSK-003) |
| `MECH-002` | Tower Rotation | Tap towers to rotate emitter 90° | LVL-01-03 | Rotate one tower → aim across room around walls → aim into prisms/gates | Autonomy/ownership: the player turns the light source (Heuristic) | Tower facing readability → large arrow ring `AST-OBJ-004`, 260 ms rotation |
| `MECH-003` | Receiver Activation | Receivers light when struck by required channel (Any in Ch1) | LVL-01-01 | Single receiver → required sets → simultaneous multi-target | Competence; clear progress (Heuristic) | Ambiguous failure → checklist icon + blocked-flash feedback `ANM-OBJ-015`-style soft spark, no blame |
| `MECH-004` | Memory Projection | Memory Anchors reveal a Past-State Set while lit; past objects are walkable/reflective | LVL-01-04 | See a bridge return → use a Past Mirror → chain memories as tools | Curiosity + awe + relatedness: the world literally remembers (Limited: narrative transportation) | Twist reduced to cutscene → every anchor has a mechanical role; prototype criterion (RSK-001) |
| `MECH-005` | Simultaneous Multi-Activation | Goal requires all required receivers/anchors lit at the same moment | LVL-01-06 | Two targets → three → mixed channels/targets | Competence; planning (Heuristic: goal gradient) | Overload → max 3 required targets per room (ASM) |
| `MECH-006` | Beam Splitting (Prism) | Prism splits White into Amber straight, Cyan right, Violet left | LVL-02-01 | One prism, one direction → change incoming direction for different splits → prism + mirrors chains | Insight ("aha"), cognitive need for patterns (Heuristic) | Reading three outputs → non-colour band patterns + shape badges; beam preview on hover/focus |
| `MECH-007` | Coloured Receivers | Receivers and gates require specific channels; shape code printed on each | LVL-02-02 | Match colours → route a channel around an obstacle → route three channels at once | Mastery of layered rules (Heuristic) | Colour-blind blockers → shapes/patterns/pitch always paired (`accessibility-localization.md`; RSK-008) |
| `MECH-008` | Memory as Beam Tool | Past-State Objects can reflect or route beams (Past Mirror) | LVL-02-03 | Notice anchor+mirror link → use a past mirror behind an anchor → combine memory with splitting | Insight; the twist deepens mechanically (Heuristic) | Hidden relationship → anchor link line glows faintly in "focus" state |
| `MECH-009` | Shadow Ray & Shade Seal | Blockers cast Shadow Rays; Shade Seals open in shadow | LVL-02-04 | Cast a shadow on a seal → aim shadow around corners with mirrors → shadow + memory | Insight via indirection; discovery (Heuristic) | Shadows misread as "dark" → dark ribbon with visible smoke pattern + seal pulse |
| `MECH-010` | Spectral Gates | Coloured gates pass only their channel; block White and other colours | LVL-03-01 | One gate → choose which channel goes where → gates + prism + mirrors | Layered mastery (Heuristic) | Frustrating "nothing happens" → gate flashes its own shape when it deflects `ANM-OBJ-015` |
| `MECH-011` | Veil Echo (Hidden Dimension) | Veil Anchors lit by Violet reveal Echo Objects (echo tiles, Echo Mirror) | LVL-03-03 | See an echo bridge → use an Echo Mirror → combine echo with memory | Awe/curiosity: hidden dimension revealed by frequency (Heuristic) | Too many overlapping states → echo uses distinct shimmer overlay `AST-VFX-015` and muted sound layer |
| `MECH-012` | Powered Trigger Mechanisms | Trigger Receivers power mechanisms that transform mirrors/platforms inside the settle loop | LVL-03-04 | One trigger → two mechanisms → chain with prism/gates | Causal reasoning satisfaction (Heuristic) | Non-convergence/latching → fixed settle loop ≤8 iterations, validator rejects unstable rooms (RSK-005) |
| `MECH-013` | Rail Mirrors | A mirror slides along a 2–4 cell rail and still toggles `/` ↔ `\` | LVL-04-03 | Slide only → slide + rotate → rail in a prism/shadow puzzle | Tactile ownership; spatial reasoning (Heuristic) | Precision on touch → 24 px drag threshold, generous snap ≤ 40 px |
| `MECH-014` | Tuned Towers | Towers can be tuned to White/Amber/Cyan/Violet | LVL-04-01 | Tune to one colour → tune around gates → tune + echo | Autonomy and mastery (Heuristic) | Mode confusion → channel badge uses shape + colour + name |
| `MECH-015` | Final Decision | After LVL-04-06, `SCR-PLAY-06` presents one binary choice; both epilogues are hopeful and stored | LVL-04-06 | — (single story choice) | Autonomy and relatedness: the player's values decide the ending (Limited: self-determination) | Regret/pressure → no wrong choice, no timer, both described fairly; rewatch from Archive |
| `MECH-016` | Hints (Mote) | 3-tier solver-generated hints, free, unlimited | LVL-01-01 | Tier 1 → tier 2 → tier 3 | Autonomy support: help on demand without shame (Limited) | Hint becomes crutch → tiers give nudge before answer; hints-used count shown honestly |
| `MECH-017` | Undo / Reset / Restart | Unlimited undo, one-tap reset/restart, no penalty | LVL-01-01 | — | Competence; removes fear of irreversible mistakes (Research: autonomy) | State bugs → session state machine tests `TC-GP-010..016` |
| `MECH-018` | Memory Archive | Discovered memory beats are stored and replayable | LVL-01-04 | Auto-collected on reveal; revisit anytime | Relatedness/ownership; closure (Limited: Zeigarnik) | Clutter → archive is a quiet gallery, no badges or grinding |

---

## 10. Prototype acceptance criteria

- [x] Core mechanic can be explained simply and played in the prototype — reflection + memory projection slice (P1, P2 in `profile.md` §Smallest prototype).
- [x] Player goal, rules, feedback and consequence are clear — goal checklist, rule table §3.2–3.5, feedback per `reward-map.md`.
- [x] Win/retry/pause/exit paths work where applicable — state machine §3.7; no fail state (ASM-007) with Reset/Undo as recovery.
- [x] The one thing that must be fun is the thing tested first — prototype room P2 requires the revealed past bridge to solve the room (`profile.md`, `test-notes.md`).
- [x] Every mechanic has a Psych Rationale and edge cases recorded — §9 and §3.8.
- [x] No unsupported feature is included only because it is common in the genre — no score, no stars, no timers, no economy.
- [ ] Prototype gate passes per `references/quality-gates-and-validation.md` — **HOLD — awaiting prototype test results** (OQ-012; Gate 4 outcome in `test-notes.md`).

**Compliance note:** Section 1 play-layer table marks Daily `N/A — no daily loop`; scoring/combos/physics marked N/A with reasons; no conditional module is designed outside its active status. All numbers are labelled `ASM` where unvalidated. All referenced ANM/SFX/HAP/MUS IDs are defined in `animation-audio.md`; DM IDs in `reward-map.md`; rooms in `levels.md`.
