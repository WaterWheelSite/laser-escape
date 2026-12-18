# GAME-DESIGN — Laser Escape — The Last Lightkeeper

## 0. Document control

| Item | Value |
|---|---|
| Game title | **Laser Escape — The Last Lightkeeper** |
| Slug | `laser-escape` |
| Repository | `https://github.com/WaterWheelSite/laser-escape` (private, branch `main`) |
| Output root | `C:\Work\Game-dev\.docs\gameplan\` |
| Preset | **Standard** (ASM-001; confirmed by user 2026-12-18 — DEC-016) |
| Package version | 1.0.1 (Gate 1 + Gate 2 + Gate 3 + Gate 5 complete; design baseline signed off 2026-12-18 — user confirmed defaults, DEC-016; Gate 4/6 `HOLD` with honest evidence status) |
| Date | 2026-12-18 |
| Mode | Checkpointed — Checkpoint 1 (earlier turn), Checkpoint 2 reached this turn; Checkpoint 3 assessment included (`HOLD`) |
| Source material | User brief "Laser Escape — The Last Lightkeeper" (FACT-USER) |
| Evidence labels | `FACT-USER`, `FACT-PROJECT`, `MEASURED`, `ASM`, `PROPOSAL`, `DEC`, `OQ`, `RSK` (+ psychology strength Research / Limited / Heuristic) |
| Owning files | Each section file owns its rules; this file is the complete master snapshot rebuilt after every gate/batch. |
| Status line | **Design complete. Release readiness: `HOLD — verification pending`. Prototype result: `HOLD — awaiting prototype test results`.** |

**Build state:** Gate 1 (Understand), Gate 2 (Reuse audit), Gate 3 (Design, Batches A–D), Gate 5 (Production plan/traceability) and the mandatory `asset-engine.md` are complete. Gate 4 and Gate 6 are assessed with evidence that does not yet exist → honestly `HOLD`. No build, test execution, playtest or legal sign-off is claimed.

---

## 1. Executive summary

**Laser Escape — The Last Lightkeeper** is a story-driven **2.5D side-scrolling light-puzzle adventure** (puzzle primary + adventure/narrative). In a world where sunlight vanished a century ago, **Lux**, a young lightkeeper, discovers the ancient light-tower network is shutting down because someone — **Vey**, the previous keeper — is deliberately severing its connections. Light carries memories: shining a beam on a **Memory Anchor** restores that object or place to its past state, and the restored past is the **tool** the player uses to solve the room (a broken bridge becomes crossable, a shattered arch remembers being a mirror). Across **4 chapters × 6 handcrafted rooms = 24 rooms**, the player aims, splits (Amber ● straight, Cyan ▲ right, Violet ◆ left), shadows, tunes channels and wakes clockwork mechanisms, uncovering the truth that the **Heart of Light** burns memories as fuel — and makes a final binary decision: **Relight** the Heart with a new, living light, or **Let the Light Rest** and release the memories into a hopeful dawn.

- **One thing that must be fun:** the "aha" of the memory twist as a mechanic — the revealed past state is the solution, not a cutscene.
- **Largest design risk:** twist becomes decorative, or stacked optics become unreadable (RSK-001/002/003).
- **Largest technical risk:** deterministic, edge-case-free beam simulation with splitting, shadows, mechanisms and temporary past geometry on mobile budgets (RSK-005/006).
- **Smallest prototype:** Unity 2.5D greybox, 2 rooms (~6–8 min): P1 reflection tutorial (LVL-01-01 layout), P2 memory-bridge twist (LVL-01-04 layout) → 5-player pass test (`test-notes.md` §5).
- **Business model (ASM):** premium one-off; no ads, no IAP, no live ops, no daily loop. **Platforms (ASM):** mobile landscape touch-first (Android/iOS) + desktop secondary.

---

## 2. Game Profile (owner: `profile.md`)

### 2.1 Needs and promise

| Field | Value |
|---|---|
| Player fantasy | You are the last lightkeeper — the one person who can still bend, split and aim light, and the only one who can make a forgotten world remember itself back into existence. |
| Player promise | *"Every beam you aim does more than open a door — it shows you what the world remembers."* |
| Core action | Read the room; rotate, slide, tune and aim mirrors, prisms, towers and mechanisms; move Lux through what the light opens or reveals. |
| Core rule | Deterministic straight-line optics on one side-view grid plane; a beam on a Memory/Veil Anchor restores past/echo objects while lit, and those objects change what the beam and Lux can do next. |
| Core loop | Read → Plan → Manipulate → Resolve beams → Feedback (receiver/anchor/memory) → Consequence (path opens) → Next decision. |
| Win | Room: all required receivers/anchors active simultaneously → Exit Gate opens → Lux enters. Chapter: all rooms + closing beat. Game: Chapter 4 final decision + epilogue. |
| Fail | None (ASM-007): untimed, no-fail; Undo/Reset/Restart always free; safe-revert when past tiles vanish under Lux. |
| Session | 10–20 min = 2–4 rooms + one story beat (ASM-006). |
| Natural stopping point | Room Complete overlay `SCR-PLAY-04`; chapter/epilogue card `SCR-PLAY-07`. |
| Needs (top 3) | Curiosity (mystery, memories), Competence (fair beam "aha"s), Relatedness/awe (bringing people and places back through light). Not targeted: competition, urgency/FOMO, gambling-style rewards, spending status. |
| Thank You Test | *"The player will be glad tomorrow that they played because each room gave them a fair 'aha' that changed how they saw the world, the memories felt earned rather than handed out, and they could stop at a clean point any time with no pressure to spend or hurry."* |

### 2.2 Classification (axes separate)

| Axis | Value |
|---|---|
| Genre (primary / secondary) | puzzle / adventure, narrative |
| Session model | level session grouped into chapter sittings |
| Content structure | 4 chapters of 6 handcrafted rooms each (24) |
| Dimension | **2.5D** (hybrid: pre-rendered 3D-DCC stylised characters/props as sprites on layered 2D side-view stage planes; no runtime 3D meshes; ASM-015) |
| Camera | side-scrolling side view, perspective/parallax staging, cinematic transitions |
| Art style | stylised, atmospheric, glow-led; 2.5D soft-3D look applied to UI and in-world art |
| Interaction | rotate, slide, tune, drag, tap, move (hybrid: Lux walks + direct apparatus interaction; ASM-010) |
| Narrative model | character-led linear cinematic with memory/environmental storytelling; one final binary choice |
| Complexity | layered (reflection → splitting → multi-activation → shadows → memory → gates/echo → mechanisms → rail/tuning) |
| Platform / input | mobile landscape touch-first (Android/iOS) + desktop Windows/macOS mouse/keyboard (ASM-002; OQ-001) |
| Business model | premium one-off; no ads/IAP/live ops (ASM-003; OQ-002) |
| Production scale / preset | small team, small scale; **Standard** preset (ASM-001; OQ-003) |
| Audience | 13+ teen/adult puzzle-adventure players; family-safe; reading age 11+ (ASM-004; OQ-008) |

### 2.3 Experience Hypothesis (falsifiable)

> "For curious puzzle-adventure players aged 13+ who enjoy atmospheric worlds and satisfying insight, Laser Escape delivers the feeling of being a lightkeeper who restores a forgotten world by using light to reveal its past, through aiming, splitting and redirecting beams at mirrors, splitters, shadows and memory-anchored objects, and succeeds if, in a prototype playtest with 5 target players, at least 4 of 5 understand the goal of each of the first two rooms unaided, at least 4 of 5 can explain without prompting that the revealed past is a tool they used to solve the puzzle, at least 4 of 5 want to play the next room, median enjoyment is at least 4/5 and median perceived fairness is at least 4/5, with zero crashes or P0 blockers."

---

## 3. Module Activation Report (owner: `module-activation.md`)

Preset Standard · **ACTIVE 18 · NOT APPLICABLE 5 · BLOCKED 0**

| Module | Status | Reason (short) |
|---|---|---|
| Game understanding and profile | ACTIVE | Core Gate 1 profile, hypothesis, classification |
| Mechanics and interaction | ACTIVE | Core optics, controls, states, tutorial, hints, undo |
| UI and screens | ACTIVE | 18 screens, tokens, design system, Unity UI plan |
| Player experience | ACTIVE | Always loaded; needs and rationale |
| Prototype and validation | ACTIVE | Always loaded; Gate 4 test protocol |
| Reuse audit | ACTIVE | Always loaded; Gate 2 done |
| Technical architecture | ACTIVE | Unity plan, deterministic solver, save, budgets |
| Art and asset pipeline | ACTIVE | 2.5D direction, asset contract, register |
| QA and playtesting | ACTIVE | 114 test cases, playtest protocol |
| Accessibility and localization | ACTIVE | Measurable a11y rules; English launch |
| Ethics | ACTIVE | Full audit `EQ-01`..`EQ-21` |
| Game feel and reward | ACTIVE | Colour combo, reward map `DM-001..020` |
| Level and content design | ACTIVE | 24 rooms, 8 full samples, `room-schema/1` |
| Narrative and world | ACTIVE | Premise, cast, `STB-001..032`, final decision |
| Progression and economy | NOT APPLICABLE | No currency/upgrades/shops/resources; linear unlock in `levels.md`; Archive is narrative only |
| Simulation and systems | NOT APPLICABLE | Beam optics are deterministic rules in `mechanics.md`; no agents/schedules/resource flows/physics |
| AI and procedural systems | NOT APPLICABLE | All rooms handcrafted; no procedural generation or adaptive opponent |
| Animation and audio | ACTIVE | 137 `ANM`, 60 SFX (75 files), 14 `MUS`, 7 `HAP` |
| Monetization and live ops | NOT APPLICABLE | Premium one-off (ASM-003/OQ-002): no ads, IAP, events, live ops |
| Retention | NOT APPLICABLE | Story-driven premium adventure; no daily loop/streaks/notifications |
| Analytics and privacy | ACTIVE | Minimal consent-gated `ANL-001..025` |
| Release and legal | ACTIVE | Standard checklist: policy, store, legal, production |
| Asset prompts | ACTIVE | Mandatory `asset-engine.md` — coverage PASS, zero missing |

Multiplayer/network/social: not requested; no module exists; not designed.

---

## 4. Narrative and world (owner: `narrative.md`)

**Premise:** sunlight vanished a century ago; ancient light towers powered by the **Heart of Light** keep the dark away. Lux, a new young lightkeeper, finds the network failing because threads are being cut deliberately — and that light carries the memories of those who lived. **Vey**, the previous last lightkeeper, is the "Unmaker": he discovered the Heart burns stored memories — and, as it weakens, the days of the living — and cuts the threads to slow it. In the Heartspire, Lux learns the truth: the Heart can be relit without that cost only if the stored memories are returned to the world and the light is kindled anew (**Relight**), or the light can be allowed to rest and the living guided by lantern and dawn (**Release**). Both endings are hopeful.

**Cast (`CH-01..CH-04`):**

| ID | Name | Role | Want / flaw / change | Visual token | Signature sound |
|---|---|---|---|---|---|
| `CH-01` | Lux | Protagonist, young lightkeeper | Wants to wake the network and learn why it fades; flaw: must keep light exactly as it was; change: lets memory guide, chooses with open eyes | Dark-teal hooded cloak `#123F4A`, amber scarf `#FFC857`, round brass shoulder-lantern, lantern-teardrop silhouette, no weapon | Footsteps + warm hum |
| `CH-02` | Mote | Guide / companion spark (hint giver) | Wants to remember who it was; flaw: hides truth in riddles; change: trusts Lux — the last ember of the First Keeper | Gold ember teardrop `#FFC857`, lavender halo `#B388FF`, three orbiting motes | Soft glass chime |
| `CH-03` | Vey | Friendly antagonist, previous keeper | Wants to spare the living; flaw: decides alone in secret; change: trusts Lux's choice | Tall, slate-violet coat `#4A3A78`, grey-streaked hair, tired kind eyes, cracked badge, lantern-staff dark lens | Low warm cello hum |
| `CH-04` | Sera | Memory figure, the Archivist | Wants the story remembered right; flaw: clings to a perfect past; change: lets memory guide, not rule | Translucent warm-gold `#FFD166`, braid, page-robe, prism glasses, thread scarf | Bright chime + airy light voice |

**Chapters:** Chapter 1 The Last Spark (LVL-01-01..06) · Chapter 2 Forgotten Memories (02-01..06; **midpoint twist** at 02-06: memories are stored in light and someone cuts the threads) · Chapter 3 The Broken Spectrum (03-01..06; Vey revealed at 03-06) · Chapter 4 The Last Light (04-01..06; truth + final decision + two epilogues). **Story beats:** 32 (`STB-001`..`STB-032`) — chapter openers/closers, one beat mapped to every room, final decision `STB-030`, epilogues `STB-031` Relight ("The Morning Thread") and `STB-032` Release ("The Quiet Dawn"). Every beat is max 2 short lines (≤ 120 chars each), skippable after 0.5 s (except the choice prompt, which has no timer and can be deferred), replayable in the Memory Archive (`SCR-MENU-03`); 15 memory beats. Four mystery boxes (one per chapter) planted → recalled → answered. World visibly changes: room threads on Journey Map; chapter regions relit; epilogue changes the whole map/vista.

**Narrative state:** `narrative.final_choice ∈ NONE | RELIGHT | RELEASE` (locked on confirm; "Not yet" defers), `archive_discovered[]`, `chapters_completed[]`, `tutorial_seen[]`, `beat_seen[]`. String keys `stb.<NNN>.l1|l2` + speaker/kind metadata. No VO (ASM-012): Sera/Vey use non-verbal light voices, all dialogue on-screen text.

---

## 5. Core mechanics (owner: `mechanics.md`)

### 5.1 Board and channels

- Room grid ≤ **20 × 11 cells**, 96 px cells at 1920×1080 (`ASM`); beams travel between cell centres in N/E/S/W.
- Channels: **White** ☀ triple band `#FFF6DC` · **Amber** ● dotted band `#FFB347` · **Cyan** ▲ chevron band `#3FD8E8` · **Violet** ◆ lozenge band `#A97BFF`; colour-blind-safe variants `#FFFFFF / #E69F00 / #56B4E9 / #CC79A7`. Colour is never the only signal (shape + pattern + badge + pitch).
- Visual beam sweep 40 ms/cell (visual only; logic resolves instantly). Beams don't interact with each other or Lux.

### 5.2 Optical rule table (authoritative, DEC-006)

| Object | Incoming | Result |
|---|---|---|
| Mirror `/` | any | E→N, N→E, W→S, S→W |
| Mirror `\` | any | E→S, S→E, W→N, N→W |
| Reflective Wall | any | fixed diagonal reflection; cannot be rotated |
| **Prism** | White | **Amber straight ahead; Cyan 90° clockwise (right of travel); Violet 90° counter-clockwise (left)** |
| Prism | single channel | passes straight |
| Spectral Gate (colour C) | channel = C → passes; any other colour or White → blocked (no Shadow Ray) |
| Receiver / Trigger Receiver | matching channel (or Any) → Active while lit, beam stops; non-matching → blocked |
| **Memory Anchor** | matching → Lit while lit, **beam passes through**; non-matching → passes without lighting |
| Veil Anchor | Violet → Lit, passes through; others pass without lighting |
| Blocker | any → blocked; **casts a Shadow Ray** straight ahead in travel direction (only Blockers cast shadows; passes through non-solid objects, stops at `#`/boundary, max 20 cells) |
| Shade Seal | beams pass through; **open** while its cell is on a Shadow Ray, closed otherwise (closed = solid to Lux) |
| Trigger Mechanism | state B iff linked Trigger Receiver Active; state A otherwise; resolved inside settle loop (≤ 8 iterations; non-convergence = authoring defect rejected by validator) |
| Exit Gate | never blocks beams; solid to Lux while closed; walkable when goal true; entering completes room |
| Loop guard | beam re-entering same (cell, direction, channel) terminates branch; max 400 steps per emitter per resolution |

### 5.3 Memory, past, echo

- **Memory Anchor (OBJ-008)** links to one **Past-State Set** `PS-<NN>`: walkable bridge/steps, a **Past Mirror** (reflects on its authored diagonal), or a restored machine part — exists only while the anchor is Lit, resolved in the same settle loop.
- **Veil Anchor (OBJ-015)** requires **Violet** and reveals an **Echo Set** `ES-<NN>`: echo tiles (walkable), Echo Mirror (reflects any channel) — the Chapter 3 "hidden dimension".
- **Safe-revert (DEC-007):** if Lux stands on a vanished past/echo cell she is returned to the last safe present-state walkable cell in 0.25 s with a gentle shimmer — no fail, no penalty (`DM-015`).

### 5.4 Goal, fail, timers (DEC-008)

- `goal = ALL(required Receivers Active) AND ALL(required Memory Anchors Lit) AND ALL(required Veil Anchors Lit)`; if the required sets are empty, `goal = true` and the room completes when Lux reaches the Exit Gate.
- **No fail state, no timers, no moves limit, no score/stars/currency.** Recovery = Undo (unlimited, 256-cap history), Reset/Restart (≤ 1 s target, budget 0.5 s), Mote hints (free, unlimited, 3 tiers from the validated solver), auto-assist Mote pulse after 120 s idle (max once per room).

### 5.5 Controls

`CTRL-01` walk Lux (hold side / A-D / ←→) · `CTRL-02` select (tap / Tab+Enter) · `CTRL-03` rotate mirror (tap, 150 ms debounce) · `CTRL-04` rotate tower · `CTRL-05` slide rail mirror (24 px drag threshold, ≤ 40 px snap) · `CTRL-06` tune tuned tower (White→Amber→Cyan→Violet) · `CTRL-07` undo (Z) · `CTRL-08` reset (R) · `CTRL-09` hint (H) · `CTRL-10` pause (Esc / Android back) · `CTRL-11` skip story (Space/Enter) · `CTRL-12` menus/map · `CTRL-13` settings. Touch targets ≥ 96×96 px (48 dp); feedback ≤ 100 ms; primary actions in lower third one-hand reach.

### 5.6 State machine (`SYS-001`..`SYS-014` + `SYS-003r`)

`LOADING → BRIEFING → ACTIVE ⇄ GOAL_MET`; `ACTIVE/GOAL_MET → STORY → back` (skippable); `PAUSED` from active/goal/background (`SYS-013` auto-save + duck, resume `SYS-003r`); `GOAL_MET → EXITING → COMPLETE` (2200 ms sequence; save on `SYS-009`); `Reset/Restart` (`SYS-011`) back to ACTIVE initial state; `ERROR` → `SCR-SYS-05`; `SYS-014` back to map.

### 5.7 Objects and mechanics

**Objects `OBJ-001`..`OBJ-021`:** Emitter, Light Tower, Mirror, Reflective Wall, Prism, Receiver, Trigger Receiver, Memory Anchor, Past-State Object, Blocker, Shade Seal, Spectral Gate, Trigger Mechanism (turntable/sliding mirror/lift), Rail Mirror, Veil Anchor, Echo Object, Tuned Tower, Exit Gate, Lux, Mote, Heart Core. Physics: `N/A — grid/state rules only`; determinism = pure integer function `ResolveRoom` with settle loop, loop guard, 100-run two-device proof test (`TC-GP-001`, `TC-PRF-003`).

**Mechanics `MECH-001`..`MECH-018`:** 001 Mirror Reflection (LVL-01-01) · 002 Tower Rotation (01-03) · 003 Receiver Activation (01-01) · 004 Memory Projection (01-04) · 005 Simultaneous Multi-Activation (01-06) · 006 Beam Splitting by Prism (02-01) · 007 Coloured Receivers (02-02) · 008 Memory as Beam Tool / Past Mirror (02-03) · 009 Shadow Ray & Shade Seal (02-04) · 010 Spectral Gates (03-01) · 011 Veil Echo / hidden dimension (03-03) · 012 Powered Trigger Mechanisms (03-04) · 013 Rail Mirrors (04-03) · 014 Tuned Towers (04-01) · 015 Final Decision (04-06 → `SCR-PLAY-06`) · 016 Hints (Mote) · 017 Undo/Reset/Restart · 018 Memory Archive. Each has a Psych Rationale and mastery arc in `mechanics.md` §9.

**Tutorial prompts `TUT-001`..`TUT-011`** teach one idea per room for the first 10 rooms (LVL-01-01..LVL-02-04); skippable, replayable via `SCR-SYS-06`; sound-off / reduced-motion / 150 % variants.

---

## 6. Levels and content (owner: `levels.md`)

- **4 chapters × 6 rooms = 24 rooms** (`LVL-01-01`..`LVL-04-06`), binary completion (no stars), expected times 45–270 s.
- **Types:** Tutorial 4 (01-01, 02-01, 03-01, 04-01) · Story 3 (01-04, 02-03, 03-03) · Standard 9 (01-02, 01-03, 02-02, 02-04, 03-02, 03-04, 04-02, 04-03, 04-05) · Finale 4 (01-06, 02-06, 03-06, 04-06) · Relief 4 (01-05, 02-05, 03-05, 04-04).
- **Sawtooth curve:** ramp ≈ 3 rooms → relief → new idea; first-try targets 95 % (tutorial) → 85–90 % (early) → 68–78 % (mid) → 56–62 % (hard) → 48–50 % (expert).

| Room roster | Title | Tier/Type | New / practised | Story |
|---|---|---|---|---|
| LVL-01-01 | The Sleeping Tower | Tutorial/Tutorial | Mirror, receiver, exit | STB-003 |
| LVL-01-02 | Two Faces of the Light | Easy/Standard | Mirror chain + Reflective Wall | STB-004 |
| LVL-01-03 | The Hanging Lamps | Easy/Standard | Light Tower rotation | STB-005 |
| LVL-01-04 ★ | The Bridge That Remembers | Easy/Story | **Memory Projection (past bridge)** | STB-006 |
| LVL-01-05 | Lantern Walk | Easy/Relief | — | STB-007 |
| LVL-01-06 ★ | Three Lamps, One Spark | Easy/Finale | Simultaneous multi-activation | STB-008/009 |
| LVL-02-01 ★ | The Prism Awakens | Easy/Tutorial | **Prism splitting** | STB-010 |
| LVL-02-02 | Colours of the Archive | Medium/Standard | Coloured receivers | STB-011 |
| LVL-02-03 | The Memory Mirror | Medium/Story | **Past Mirror** as beam tool | STB-012 |
| LVL-02-04 ★ | What the Light Cannot Touch | Medium/Standard | **Blocker + Shadow Ray + Shade Seal** | STB-013 |
| LVL-02-05 | The Quiet Gallery | Easy/Relief | — | STB-014 |
| LVL-02-06 | The Archivist's Door | Medium/Finale | Combo; **midpoint twist** | STB-015/016 |
| LVL-03-01 | Gates of Amber | Medium/Tutorial | **Spectral Gates** | STB-017 |
| LVL-03-02 | Resonant Hall | Medium/Standard | Gate + prism routing | STB-018 |
| LVL-03-03 ★ | The Veil Garden | Hard/Story | **Veil Anchor + Echo tiles** | STB-019 |
| LVL-03-04 ★ | The Clockwork Choir | Hard/Standard | **Trigger Receiver + Mechanism** | STB-020 |
| LVL-03-05 | Echoes at Rest | Easy/Relief | — | STB-021 |
| LVL-03-06 | The Unmaker's Mark | Hard/Finale | Gate+mechanism+echo+anchor; **Vey revealed** | STB-022/023 |
| LVL-04-01 | Tuned Hearts | Medium/Tutorial | **Tuned Tower** | STB-024 |
| LVL-04-02 | The Mirror Garden | Hard/Standard | Memory+mechanism+gate | STB-025 |
| LVL-04-03 | The Broken Crown | Hard/Standard | **Rail Mirror** | STB-026 |
| LVL-04-04 | The Last Quiet Hall | Easy/Relief | — | STB-027 |
| LVL-04-05 | The Weight of the Heart | Expert/Standard | Everything combined | STB-028 |
| LVL-04-06 ★ | The Heart of Light | Expert/Finale | **Memory mirror + 3-channel heart → final decision** | STB-029/030 |

★ = one of the **8 sample rooms specified in full** in `levels.md` §5 (Standard requires 5–10) with ASCII 20×11 layouts, objects, goals, intended solutions, Psych Rationale. `data/rooms/LVL-01-04.json` and `data/rooms/LVL-04-06.json` are machine-readable `room-schema/1` examples. Content pipeline: JSON authoring → validator + solver BFS (shortest match, hint steps = solver first step, converged settle loop, exit reachable in goal state) → 2 human play checks → rejection criteria; ~3–4 rooms/week (`ASM`). No live-ops post-launch content (N/A under ASM-003).

---

## 7. Reward map and game feel (owner: `reward-map.md`, `references/game-feel-and-reward.md`)

**Colour-combo ladder (5 steps):** 1 **Spark** `#FFC857`→`#FFE29A` G4 · 2 **Glow** `#FFB347`→`#FFE9B0` A4 · 3 **Flare** `#FFD166`→`#FFF3C4` C5 · 4 **Payoff** `#FFE066`→`#FFFFFF` D5 · 5 **Milestone** `#B388FF`→`#E3D4FF` + cyan E5. Escalate then reset; brightest never resting; no 4–5 back to back; quiet dip 200 ms before `DM-008`, `DM-010`, `DM-017`, `DM-018`; every step has shape/icon/pitch backup and a reduced-motion static replacement.

**Reward rows `DM-001`..`DM-020`:** manipulation tick · rail snap · prism split · receiver activates · receiver releases · shade seal opens · gate deflect nudge · memory anchor ignites (wash) · goal met exit unlocks · room solved payoff (first-light variant for 0 hints and ≤1 reset) · new memory archived · archive replay · undo · reset · safe-revert comfort · hint tier advance · chapter complete milestone · final decision/epilogue · finale resonance · Mote auto-assist pulse.

---

## 8. Screens and UI (owner: `screens-and-ui.md`)

**18 screens:** `SCR-BOOT-01` Splash/Loading · `SCR-MENU-01` Main Menu · `SCR-MENU-02` Journey Map · `SCR-MENU-03` Memory Archive · `SCR-SYS-01` Pause · `SCR-SYS-02` Settings · `SCR-SYS-03` Privacy & Consent · `SCR-SYS-04` Credits & Licences · `SCR-SYS-05` Dialog (error/storage/confirm/exit) · `SCR-SYS-06` How to Play · `SCR-PLAY-01` Pre-Room Card · `SCR-PLAY-02` Gameplay Room + HUD · `SCR-PLAY-03` Story Beat Overlay · `SCR-PLAY-04` Room Complete · `SCR-PLAY-05` Hint Popup · `SCR-PLAY-06` Final Decision · `SCR-PLAY-07` Chapter/Epilogue Card · `SCR-TUT-01` Tutorial Coach. **N/A:** Shop, Purchase/Restore, Ad offers, Daily Reward, Daily Puzzle, language picker, ad-consent management, Parent Gate, Notification Settings, Rate prompt, pre-level reward previews, Lose/Retry screen (reasons in `screens-and-ui.md` §1).

**Tokens:** bg-deep `#0B1020`, bg-panel `#141B2E`, surface `#1E2740`, raised `#2A3654`, border `#3D4C74`, text-primary `#F4EFE2` (17.0:1), text-secondary `#B9C2D6` (9.9:1), accent-amber `#FFC857` (on-accent `#1A1206` 13.3:1), accent-cyan `#5CE1E6`, accent-violet `#B388FF`, success `#6EDB8F`, warning `#FFB454`, error `#FF7A7A`, disabled `#5B6680`, focus-ring `#7FD8FF` (11.1:1), selected `#FFE29A`, pressed `#C99B3E`; channel kit as §5.1.

**Typography:** Marcellus (display, OFL 1.1, `AST-FONT-001`) + Nunito Sans (body, OFL 1.1, `AST-FONT-002`); at 1080p: Title 64/76, Heading 40/50, Body 28/38, Caption 22/30, Button 30/38, Number 36/44; text size 100 %/150 %.

**Layout:** 1920×1080 landscape reference; CanvasScaler match 0.5; safe-area root; 16:9–21:9 mobile landscape, 4:3–21:9 desktop with letterbox; 8 px grid; spacing 8/16/24/32/48/64; touch ≥ 96×96 px; 7-case layout matrix × 100/150 % text.

**2.5D look (applied):** top-left 45° light; bevels primary 10 px / others 8 px / panels 6 px / popups 8 px; 3-layer depth; shadows E1 0/6/12 35 % · E2 0/12/24 45 % · E3 0/16/32 50 % `#050814`; 2–3 stop gradients; 4 px `#0B1020` outline; 3° tilt/8 % top-face cues; grain 3 %; parallax far 0.15 / mid 0.4 / near 0.8 / foreground 1.2; pressed travel = bevel px in ≤ 80 ms, spring-back 160 ms 6 % overshoot; elevation E0–E3.

**Components:** PrimaryButton, SecondaryButton, IconButton, Toggle, Slider, SegmentedControl, Tab, Panel, Popup, Toast, MemoryCard, RoomNode, ProgressBar, ListItem, ChecklistChip, LoadingSpinner, ConfirmDialog, Tooltip/HintPopup, ChannelBadge — each with full state set, dimensions, depth tokens, `ANM`/`SFX` IDs. Unity plan: scenes Boot/Menu/JourneyMap/Gameplay; Addressables Core/Chapter1–4/Map/UI; list of prefabs, canvas sorting orders, nav stack, folder structure.

---

## 9. Art direction and assets (owner: `art-assets.md`)

- **Five adjectives:** atmospheric, luminous, ancient, wistful, tactile. Six reference images in words; soft-worn geometry; brass/glass/stone/thread materials; glow is the only saturated light. 13+ family-safe: no gore/violence/horror/gambling/existing IP.
- **Per-chapter worlds (20 layer assets):** Ch1 Outer Tower District (navy/slate + amber spark) · Ch2 Archive Quarter (teal + gold) · Ch3 Prism Catacombs (violet + cyan) · Ch4 Heartspire (indigo + molten gold). 3 parallax layers + foreground + tileset each; past-state golden wash vs echo violet shimmer vs cool present.
- **Asset register (158 IDs / 160 output files):** UI 55 · MAP 9 · CHAR static 4 · ENV 32 (34 files; `AST-ENV-516`, `AST-ENV-534` variant files) · OBJ 36 (`AST-OBJ-001..017, 019..037`) · VFX 18 · STORE generated 4 (+6 captured screenshots source-only) · FONT 2 (source-only). **Budgets:** UI atlas ≤ 8 MB, Map ≤ 16 MB, ENV per chapter ≤ 24 MB, OBJ+VFX ≤ 12 MB, CHAR ≤ 10 MB; ASTC 6×6 / BC7; naming `ui_/map_/env_/obj_/vfx_/char_/store_`; `TEMP-ASSET-001..020` placeholders mapped in `test-notes.md` §5, none ship.

---

## 10. Animation, audio and haptics (owner: `animation-audio.md`)

- **137 animation IDs:** UI 28 · MAP 8 · OBJ 31 · CHAR 20 (frame-based sheets rendered from the 3D DCC: Lux `ANM-CHAR-001..009`, Mote `011..015`, Sera `021..023`, Vey `031..033`) · VFX 17 · PLAY 7 · TUT 6 · AMB 16 (4 layers × 4 chapters) · CAM 4. Every row: trigger, duration, easing, loop flag, interrupt, reduced-motion alternative, sound, haptic, priority. Button full state set `ANM-UI-010..017`; colour-combo `ANM-VFX-001..005` paired with `SFX-VFX-001..005`.
- **60 SFX base IDs / 75 variant outputs:** UI `SFX-UI-001..012`, MAP `SFX-MAP-001..003`, OBJ `SFX-OBJ-001..021`, CHAR `SFX-CHAR-001..011`, VFX `SFX-VFX-001..011`, TUT `SFX-TUT-001..002`. Pitch ladder G4/A4/C5/D5/E5; variants v1–v3/4 with ±2–4 % pitch; quiet dip 200 ms; no harsh alarms/gambling jingles.
- **14 music tracks/layers `MUS-001..014`:** main theme, map theme, per-chapter base + melody layers (melody fades in 900 ms when ≥ 1 required receiver active or an anchor lit), memory swell, room-solved stinger, chapter-complete theme, final decision/epilogue theme with shared stems.
- **Mix:** Master 0 / Music −4 / SFX −2 / UI −6 / Characters −4 dB; −16 LUFS integrated, −1 dBTP; 16 voices priority steal; audio focus duck/mute/restore; sound-off fully supported; memory ≤ 24 MB.
- **Haptics `HAP-001..007`:** light tap, soft double, gentle thump, bloom, warm milestone, soft revert, long glow — optional, default off, never sole feedback.
- **Reduced motion (§2.11)** removes slow-mo, camera moves, shake, wash/shimmer animation, particle bursts, ambient loops, breathing/bounce, sprite cycles; replaces with static rings/outlines/badges/ticks/cards/tints. **Photosensitivity:** ≤ 3 flashes/s, no full-screen white flash.

---

## 11. Technical plan (owner: `technical-plan.md`)

- **Baseline:** Unity **6000.3 LTS** (record exact patch at project start; org tooling evidence references `6000.3.30f1`), URP 2D Renderer + 2D Lights + post-processing, IL2CPP, Android 8.0+ (target API per `POL-002`), iOS 15+, Windows 10 x64 / macOS 12+, Input System 1.x behind `GAME-INPUT-01`, TextMeshPro, UTF EditMode/PlayMode, JSON `room-schema/1` + ScriptableObject config, Git + LFS. Build via `unity-publishing-pipeline` (`CONFIGURE`) or Unity CLI.
- **Layers:** `Game.Domain` (beam solver, optics rules, goal, hint types) · `Game.Application` (room session, progress, hint, tutorial, consent) · `Game.Infrastructure` (save, analytics adapter, localization, lifecycle) · `Game.Presentation` (views, beam renderer, VFX, camera, audio, UI) · `Game.Content` (SOs + room JSON) · `Game.Tests`.
- **19 systems** with responsibilities/interfaces/failure/test hooks (`GAME-BEAM-01`, `ROOM-01`, `SOLVER-01`, `SESSION-01`, `INPUT-01`, `SAVE-01`, `PROGRESS-01`, `UI-01`, `CAM-01`, `AUDIO-01`, `VFX-01`, `ANALYTICS-01`, `CONSENT-01`, `TUTORIAL-01`, `LOCALIZATION-01`, `TESTS-01`, `ORG-PIPE-01`, `ORG-SKILLS-01`, `ASSETS-01`). No ad/IAP/notification/economy systems exist.
- **Save (`GAME-SAVE-01`):** JSON `save.json` (schema v1, ≤ 64 KB) — progress, rooms_completed summary, current room, chapters, archive, beats seen, final choice, epilogue flag, settings, consent; atomic tmp→replace + `save.bak`; migration chain; corruption fallback; saves on room/chapter complete, setting/consent changes (debounced 300 ms), pause/background. In-room manipulations not persisted. Clock rules `N/A — no timers`. Tests `TC-SAV-001..006`.
- **Determinism:** no Unity physics; pure integer `ResolveRoom`; settle loop ≤ 8 iterations; 100-run two-device proof (`TC-GP-001`, `TC-PRF-003`).
- **Budgets (`ASM`):** 60 FPS target / 30 floor; low-end Android ≤ 90 draw calls, ≤ 450 MB RAM, ≤ 120 MB AAB, cold start ≤ 3.5 s, room load ≤ 0.8 s, restart ≤ 0.5 s, 0 B GC/frame steady state, texture ≤ 160 MB, audio ≤ 24 MB, 30-min soak no leak ≥ 55 FPS; mid/high/desktop rows in `technical-plan.md` §5.
- **Build/CI:** EditMode tests → PlayMode smoke → room/ID/asset validation → batch build → size check → artifact; cheats (dev/staging only: unlock all, jump room, complete room, solver overlay, beam debug, FPS graph, force mechanism, PS/ES preview, reset save, dump ResolveRoom, debug consent) stripped via `#if UNITY_EDITOR || DEVELOPMENT_BUILD` and proven by `TC-BLD-001`.

---

## 12. Accessibility and localization (owner: `accessibility-localization.md`)

Contrast 4.5:1 / 3:1 verified per token; colour-blind simulation + "High-distinction colours" palette + shape/pattern/name backup; sound-off playthrough complete; reduced-motion mode; text 150 % without clipping; screen-reader labels/roles; keyboard-only path on desktop; touch targets ≥ 48 dp and one-hand reach; haptics toggle; high-contrast mode; **photosensitivity ≤ 3 flashes/s and no full-screen white flash**; captions always on (all dialogue text); accessible tutorial variants; pause/exit safe. **Launch language:** English only (`ASM-013`), string keys (`stb.*`, `tut.*`, `hint.*`, `room.*`, `ui.*`…); 30–40 % expansion allowance; RTL `N/A` at launch; pseudo-localization test. 15 test cases `TC-A11Y-001..015`.

---

## 13. Analytics and privacy (owner: `analytics-privacy.md`)

- **Consent-gated, default off, PII-free;** random per-install UUID only; no ad IDs, no location, no accounts. Offline queue cap 200, drop oldest, dedupe keys, batch ≤ 20, backoff 5→60 s; withdrawal deletes queue.
- **25 events `ANL-001`..`ANL-025`:** app_open, first_open, session_start, session_end, tutorial_step, tutorial_complete, room_start, room_complete, room_quit, hint_used, undo_used, reset_used, memory_discovered, chapter_start, chapter_complete, final_choice_made, epilogue_complete, setting_changed, consent_changed, error_logged, save_failed, auto_hint_pulse_shown, archive_viewed, story_skipped, story_completed. No fail/ad/purchase/notification events exist.
- **KPIs & decision rules:** onboarding ≥ 90 %, first-room ≥ 92 %, room funnel within ±15 pts of targets, room time 0.7–1.4× expected, hints/room ≤ 1.0, undo/room ≤ 3, abandon ≤ 8 %, story skip ≤ 35 %, crash-free ≥ 99.5 %, save failure ≤ 0.5 %; warning thresholds + design fixes; **never add pressure/ads**; D1/D7 informational only.
- **Experiments:** only clarity/presentation with guardrails and rollback; never manipulative.

---

## 14. QA, validation and gate outcomes (owner: `test-notes.md`)

- **114 test cases:** UI 14, INP 4, GP 23, DAT 3, TUT 4, SAV 6, PRG 4, PLT 4, ERR 1, ANI 8, AUD 12, A11Y 15, ANL 6, ETH 3, PRF 6, BLD 1; plus 12-case P0 smoke list. Playtest protocol: Round 1 prototype (5 players, P1/P2 greybox; ≥ 4/5 goal comprehension, ≥ 4/5 twist comprehension, ≥ 4/5 want more, median enjoyment ≥ 4, fairness ≥ 4, no crashes/P0) and Round 2 vertical slice (5–8 players, Chapter 1 + Ch2 first rooms, 2 accessibility/low-skill testers). Device matrix: low/mid/high Android, iPhone, Windows desktop.
- **Gate 4 outcome: `HOLD — awaiting prototype test results`** (OQ-012; no build/participant data exists; DEC-014).
- **Gate 6 outcome: `HOLD — verification pending`** — design-stage ethics PASS, traceability PASS, manifest PASS, asset-engine PASS; build tests, playtests, policy re-verify, trademark check and legal sign-off pending (DEC-015).

---

## 15. Release, legal and production (owner: `release-legal.md`)

- **Policy register `POL-001`..`POL-010`** (checked 2026-12-18, URLs HTTP 200): Google Play policies & target API & data safety & listing assets `POL-001/002/005/007`; Apple review guidelines & privacy details & product page `POL-003/006/008`; IARC `POL-004`; ESRB `POL-009`; PEGI `POL-010`. Conservative values recorded; next review 2027-03-18 / submission day.
- **MVP scope:** 24 rooms, 18 screens, 137 ANMs, 60 SFX/75 files, 14 MUS, 7 HAP, 158 asset IDs, English, premium, Android/iOS + desktop. **Cut list order:** drop haptics → drop desktop → simplify LVL-04-03 rail → reduce vignettes → (never cut memory mechanic, final decision, accessibility, consent). **Out of MVP:** VO, extra languages, daily puzzle, endless, achievements, cloud save, photo mode, web builds, ads/IAP/live ops.
- **Post-launch backlog (unscheduled):** Update 1 "Echoes" (3 bonus rooms + 1 vignette, free), Update 2 "Many Voices" (localisation + a11y fixes), Update 3 "Keeper's Archive" (bonus chapter). Go/no-go rules in `release-legal.md` §2.4.
- **Roles:** designer/product owner, Unity developer, artist/UI, audio designer (contract), QA/playtest lead, producer/business owner, legal/privacy reviewer. **Milestones (`ASM`):** M0 prototype 2 days + playtest 3–5 days · M1 sign-off 1 day · M2 vertical slice 2 weeks · M3 content production 6 weeks · M4 beta + Round 2 2 weeks · M5 soft launch (closed test 20–50 testers) 2–4 weeks · M6 launch 1 week prep · M7 post-launch 90 days → **12–16 weeks** + soft launch. **Budget assumptions** in `release-legal.md` §2.9.
- **Store assets/copy:** icon `AST-UI-001`, feature graphic `AST-STORE-001`, key art `AST-STORE-002`, poster `AST-STORE-003`, press logo `AST-STORE-004`, screenshots `AST-STORE-011..016` captured from release build; short/long description, bullets, keywords, category, differentiation, trademark note (RSK-014), 6 truthful screenshot captions, 18 s preview video storyboard.
- **Soft launch:** closed testing / staged rollout 2–4 weeks; gates Proceed / Tune / Fix / Stop; 90-day plan with rollback/kill switches.
- **Privacy & legal:** data inventory (install_id, session_id, usage events, consent state, local save, error codes; nothing else); privacy policy outline; consent flow; regional laws flagged for legal review (GDPR/CCPA/COPPA); children's data (13+, no PII, no ads, no purchases, no UGC); ad/IAP disclosures N/A; **licence register `LIC-001`..`LIC-014`** (fonts OFL 1.1; Unity packages; org pipeline; original art/audio); IP clearance steps (trademark search pending, similarity review, ownership assignments); incident process.

---

## 16. Reuse and asset engine (owners: `reuse-register.csv`, `asset-engine.md`)

- **Gate 2 reuse (19 rows):** `ORG-PIPE-01` unity-publishing-pipeline → `CONFIGURE` (build/release tooling later); `ORG-SKILLS-01` → `REUSE` (reference knowledge only); `GAME-*` systems (16) and `ASSETS-01` → `NEW` with reuse-failure rationale; no reusable library component exists; no component claimed without evidence.
- **`asset-engine.md`:** 269 generated outputs — 160 visual output files, 20 framed character sheets, 75 SFX variant rows, 14 music rows — plus source-only tables (2 fonts, 6 captured screenshots, 117 procedural animation implementation rows). Every prompt standalone with style adjectives, 2.5D look rules, palette hexes, composition, dimensions/format, negative prompt and acceptance check. **Coverage audit: PASS — zero missing prompts; 0 `TEMP-ASSET` remaining.**

---

## 17. Registers snapshot

### 17.1 Requirements (`registers/requirements.md`, 26)
`REQ-001` deterministic beams · `REQ-002` redirect via mirrors/walls/towers/rail · `REQ-003` prism split 3 channels + codes · `REQ-004` receivers & simultaneous activation · `REQ-005` shadow reveals seals · `REQ-006` memory anchor past state usable · `REQ-007` towers/rail/tune/mechanisms · `REQ-008` untimed no-fail, free undo/reset/restart · `REQ-009` 4 chapters sequential unlock · `REQ-010` every room story role · `REQ-011` Ch3 frequencies (Violet echo, gates) · `REQ-012` teach before test · `REQ-013` free truthful hints · `REQ-014` Memory Archive · `REQ-015` story beats + final decision · `REQ-016` colour never sole signal · `REQ-017` photosensitivity + reduced motion · `REQ-018` sound-off complete + captions · `REQ-019` save/resume/corruption fallback · `REQ-020` no ads/IAP/purchase prompts/paid randomness · `REQ-021` consent-gated PII-free analytics · `REQ-022` performance budgets · `REQ-023` anchors pass-through · `REQ-024` safe-revert · `REQ-025` final decision fairness · `REQ-026` room validation/solver/8 samples. All P0 except REQ-011/013/014 (P1). All **Confirmed** at design.

### 17.2 Assumptions (`registers/assumptions.md`, 15, all Confirmed by user 2026-12-18 — DEC-016)
ASM-001 Standard preset · ASM-002 mobile landscape + desktop · ASM-003 premium one-off · ASM-004 audience 13+ · ASM-005 4×6 = 24 rooms · ASM-006 session 10–20 min · ASM-007 untimed no-fail · ASM-008 deterministic grid optics · ASM-009 three colour channels + shape codes · ASM-010 hybrid control · ASM-011 binary final choice, two epilogues · ASM-012 no VO, subtitle-first · ASM-013 English-only launch · ASM-014 small team 12–16 weeks · ASM-015 hybrid 3D-on-2D stage.

### 17.3 Decisions (`registers/decision-log.md`, 16)
DEC-001 Standard preset · DEC-002 output root · DEC-003 repo created `WaterWheelSite/laser-escape` · DEC-004 title/slug · DEC-005 classification axes · DEC-006 optics model (grid, mirror maps, prism rule, pass-through anchors, Blocker-only shadows, settle loop ≤ 8, loop guard 400) · DEC-007 safe-revert · DEC-008 no score/stars/currency, free 3-tier hints, auto-assist 120 s · DEC-009 consent-gated 25-event analytics · DEC-010 art budgets (158 IDs/160 files, 137 ANM, 60 SFX/75 files, 14 MUS, 7 HAP) · DEC-011 fonts Marcellus + Nunito Sans OFL · DEC-012 English only, no VO · DEC-013 Gate 2 reuse outcome · DEC-014 Gate 4 `HOLD` · DEC-015 Gate 6 `HOLD` · DEC-016 user confirmed all assumed defaults ("Keep defaults"; resolves OQ-001..011, closes RSK-011).

### 17.4 Open questions (`registers/open-questions.md`, 12: `OQ-001`..`OQ-011` resolved by DEC-016; `OQ-012` open)
OQ-001 platform targets/orientation/min device · OQ-002 business model · OQ-003 preset confirmation · OQ-004 control model · OQ-005 Chapter 4 decision structure · OQ-006 content size/production constraints · OQ-007 art approach · OQ-008 target age band · OQ-009 launch languages/VO · OQ-010 collapsing-world hazard vs no-fail · OQ-011 existing cast/story canon · **OQ-012 prototype test results (Gate 4 HOLD)**.

### 17.5 Risks (`registers/risk-register.md`, 14: 13 open with mitigations active, `RSK-011` closed by DEC-016)
RSK-001 memory twist cutscene-only (Med/High) · RSK-002 stacked optics unreadable (Med/High) · RSK-003 2.5D depth ambiguity (Med/High) · RSK-004 24 rooms + variants exceed capacity (High/Med) · RSK-005 solver edge cases (Med/High) · RSK-006 glow VFX perf budgets (Med/Med) · RSK-007 photosensitivity (Med/High) · RSK-008 colour-blind confusion (High/High) · RSK-009 past-state art cost (Med/High) · RSK-010 story without VO (Med/Med) · RSK-011 wrong platform/business assumption (Low/Med) · RSK-012 solvability regressions (Med/Med) · RSK-013 third-party licence/IP (Low/High) · RSK-014 title collision (Low/Low).

### 17.6 Policy (`registers/policy-register.md`, 10)
POL-001 GP policies · POL-002 GP target API · POL-003 Apple review guidelines · POL-004 IARC age rating · POL-005 GP data safety · POL-006 Apple app privacy details · POL-007 GP store listing · POL-008 Apple product page assets · POL-009 ESRB · POL-010 PEGI — all checked 2026-12-18, next review 2027-03-18 / submission day.

### 17.7 Other registers
Ethics audit: 34 rows `ETH-001`..`ETH-034`, all PASS (design), 0 open FIX. Analytics: 25 events `ANL-001`..`ANL-025`. Rewards: 20 `DM-001`..`DM-020`. IDs: `registers/id-registry.md` (all families and counts). Traceability: `registers/traceability.csv` (156 rows).

---

## 18. Traceability

`registers/traceability.csv` — 156 rows linking requirement → design section → system → component → asset/data → test (`Standard`: core requirements + entity families): 26 requirement rows; 18 screens; 24 rooms; 20 reward rows; 25 analytics events; 10 policy rows; 4 story-chapter groups; 9 animation groups; 6 SFX groups + MUS + HAP; 8 asset groups; 3 ethics groups; 1 tutorial-prompt group. All `Specified`; **status `Tested` is never claimed** — verification is `HOLD` until tests run on a build.

---

## 19. Deliverable manifest summary (owner: `deliverable-manifest.md`)

| Status | Deliverables |
|---|---|
| Written | DEL-001 `GAME-DESIGN.md` · DEL-002 `PROGRESS.md` · DEL-003 `profile.md` · DEL-004 `module-activation.md` · DEL-005 `reuse-register.csv` · DEL-006 `mechanics.md` · DEL-007 `reward-map.md` · DEL-008 `ethics-audit.md` · DEL-009 `test-notes.md` · DEL-010 `screens-and-ui.md` · DEL-011 `levels.md` · DEL-012 `narrative.md` · DEL-016 `art-assets.md` · DEL-017 `animation-audio.md` · DEL-020 `technical-plan.md` · DEL-021 `accessibility-localization.md` · DEL-022 `analytics-privacy.md` · DEL-023 `release-legal.md` · DEL-024 `asset-engine.md` · DEL-025 `registers/*` incl. `traceability.csv` · DEL-026 `deliverable-manifest.md` · DEL-027 `data/rooms/LVL-01-04.json`, `LVL-04-06.json` |
| N/A — reason | DEL-013 `economy.md` (no currency/economy) · DEL-014 `simulation.md` (optics are puzzle rules in mechanics) · DEL-015 `ai-procedural.md` (handcrafted rooms) · DEL-018 `monetization.md` (premium one-off, ASM-003) · DEL-019 `retention.md` (no daily loop) |
| Planned (verification, not files) | Prototype build + Round 1/2 playtests; release build; trademark search; legal sign-off; store submissions |

---

## 20. Final self-check

### 20.1 Gate status

| Gate | Status | Evidence |
|---|---|---|
| 1 Understand | PASS | §2; `profile.md`; 23/23 modules routed |
| 2 Reuse audit | PASS | `reuse-register.csv` 19 rows; every decision one of REUSE/CONFIGURE/NEW with evidence; every NEW has reuse-failure rationale |
| 3 Design | PASS (design) | All 18 active modules specified; acceptance checklists in each section; ethics 0 open FIX; no decision violates ethics |
| 4 Prototype | **HOLD — awaiting prototype test results** | No build/test; OQ-012; protocol and thresholds ready in `test-notes.md` §5 |
| 5 Production plan & traceability | PASS (design) | Vertical-slice/production plan in `release-legal.md` §2 / `technical-plan.md` §7 / `test-notes.md`; `traceability.csv` 156 rows; all IDs resolve (id-registry) |
| 6 Release | **HOLD — verification pending** | `test-notes.md` §6: tests, playtests, policy re-verify, trademark, legal sign-off pending |

### 20.2 "Done when" checklist (SKILL)

- [x] Output root defaulted to `.docs/gameplan/` and recorded in `PROGRESS.md`; no save-location question asked.
- [x] Gates processed in at most three checkpoints (Profile → Design → result/handoff) with honest `HOLD` outcomes and verification lists.
- [x] Checkpoint 1 and Checkpoint 2 reached; final handoff summary included in Checkpoint 3 report; nothing fabricated as PASS.
- [x] Every Deliverable Manifest item is `Written` or `N/A — reason`.
- [x] Every linked skill file exists; every active module has its file; rules/numbers stated once and referenced elsewhere.
- [x] All registers are current; traceability meets Standard level; Ethics Audit has no open FIX (design-stage PASS; build re-audit pending).
- [x] `GAME-DESIGN.md` is the complete current master document; `asset-engine.md` exists with coverage audit `PASS — zero missing prompts`.
- [x] Final handoff lists open `ASM`, `POL`, `OQ`, `DEC`, `RSK` counts with owners and next actions.

### 20.3 Open items summary

- **ASM 15 confirmed by user 2026-12-18** (DEC-016; measured starting values still validated in Gate 4 playtest). **OQ: 11 resolved (OQ-001..011, DEC-016), 1 open (OQ-012 prototype test results; owner user/team)**. **POL 10 checked** (re-verify on submission day; owner producer/legal reviewer). **DEC 16 recorded** (owners as logged). **RSK: 13 open with mitigations active, 1 closed (RSK-011)**.
- **Next actions:** (1) design baseline signed off (done — DEC-016); (2) build the 2-day greybox prototype and run Round 1 (5 players) → Gate 4 outcome (OQ-012); (3) implement M2 vertical slice; (4) content production with room validation; (5) build QA suite, Round 2, ethics re-audit on build, policy re-verify, trademark search, legal sign-off; (6) store assets/screenshots and submission.

**Checkpoint 2 (Design complete) and Checkpoint 3 assessment (result/handoff) delivered. No further "continue" is required unless the user asks for changes.**
