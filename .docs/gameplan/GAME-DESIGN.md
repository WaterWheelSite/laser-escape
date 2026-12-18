# GAME-DESIGN — Laser Escape — The Last Lightkeeper

## 0. Document control

| Item | Value |
|---|---|
| Game title | **Laser Escape — The Last Lightkeeper** |
| Slug | `laser-escape` |
| Repository | `https://github.com/WaterWheelSite/laser-escape` (private, branch `main`) |
| Output root | `C:\Work\Game-dev\.docs\gameplan\` |
| Preset | **Standard** (ASM-001; default rule, unconfirmed — OQ-003) |
| Package version | 0.1.0 (Gate 1 — Profile) |
| Date | 2026-12-18 |
| Mode | Checkpointed — stopped at Checkpoint 1 awaiting user `"continue"` |
| Source material | User brief "Laser Escape — The Last Lightkeeper" (FACT-USER) |
| Evidence labels | `FACT-USER`, `FACT-PROJECT`, `MEASURED`, `ASM`, `PROPOSAL`, `DEC`, `OQ`, `RSK` (+ psychology strength Research / Limited / Heuristic) |
| Owning files | This file is rebuilt from the section files after every gate/batch; section files own their rules, this file is the single master snapshot. |

**Build state:** Gate 1 (Understand) complete. Gates 2–6 not started. Only Gates 1 deliverables exist; planned deliverables are listed in `deliverable-manifest.md` and `PROGRESS.md` and are not created as empty files.

---

## 1. Game Profile (owner: `profile.md`)

### 1.1 Identity
- **Working title:** Laser Escape — The Last Lightkeeper
- **One-line concept:** A story-driven 2.5D side-scrolling light-puzzle adventure in which Lux, a young lightkeeper in a sunless world, re-routes beams through mirrors, splitters, shadows and ancient towers to restore a collapsing light network and reveal memories of the civilization the light remembers.
- **Source material:** User brief (FACT-USER, 2026-12-18).
- **Repository:** No existing repo found in `WaterWheelSite` (51 repos checked, FACT-PROJECT) → created `WaterWheelSite/laser-escape` (private, DEC-003).
- **Status:** profile (Gate 1)

### 1.2 Player Needs Profile
- **Primary player types:** explorer (mystery, what each memory reveals, the past version of each ruin) and mastery seeker (the "aha" of reading a beam puzzle).
- **Secondary player types:** relaxer (calm, atmospheric, untimed), narrative-immersed player (relatedness with Lux and memory characters).
- **Top three needs served:**
  1. **Curiosity** — who is destroying the network; what each memory-anchored object reveals (ASM; Heuristic).
  2. **Competence** — deterministic, fair beam puzzles solved by the player's own insight (Research: self-determination; Heuristic: flow).
  3. **Relatedness / awe** — bringing people and places back through light (Limited/Heuristic: narrative transportation).
- **Needs intentionally not targeted:** social comparison/leaderboards, competitive urgency, FOMO/streaks, gambling-style variable rewards, spending-driven status.
- **Why this player chooses this game:** the twist that light reveals the past *and the revealed past is the puzzle tool itself*; a calm, beautiful 2.5D side-scrolling world; no fail pressure.
- **Thank You Test sentence:** *"The player will be glad tomorrow that they played because each room gave them a fair 'aha' that changed how they saw the world, the memories felt earned rather than handed out, and they could stop at a clean point any time with no pressure to spend or hurry."*

### 1.3 Experience
| Field | Value |
|---|---|
| Player fantasy | You are the last lightkeeper — the one person who can still bend, split and aim light, and the only one who can make a forgotten world remember itself back into existence. |
| Player promise | *"Every beam you aim does more than open a door — it shows you what the world remembers."* Light puzzles in which the revealed past is a real, usable part of the solution, wrapped in an emotional mystery across four chapters. |
| Core action | Read the room's sources, receivers, memory anchors and dormant structures; rotate, drag or aim mirrors, splitters, towers and reflective walls to route beams; move Lux through what the light opens or reveals. |
| Core rule | Light travels in straight lines between deterministic optical elements (reflect, split into channels, block into shadow, activate receivers). A beam reaching a Memory Anchor temporarily restores that object/place to its past state, and the past state changes what the beam and Lux can do next (ASM-008; full rule table owned by `mechanics.md`). |
| Core loop | **Read** (sources, receivers, anchors, obstacles) → **Plan** beam path and sequence → **Manipulate** mirrors, splitters, towers, movable structures, Lux → **Light travels** (reflect/split, receivers activate, anchors reveal past state) → **Consequence** (path opens, bridge appears, machine re-configures, memory plays) → **Next decision** (step forward, re-aim, or next room). |
| Win condition | Room: all required receivers and memory anchors active simultaneously (or defined room goal) → exit unlocks. Chapter: all rooms solved + closing story beat. Game: Chapter 4 final light decision made and epilogue resolves. |
| Fail condition | **None by design (ASM-007).** Untimed rooms; an unsolved configuration is not a failure; UNDO, RESET and ROOM RESTART are free (confirm OQ-010). |
| Session length (target) | 10–20 min = 2–4 rooms + one story beat (ASM-006) |
| Intended emotional / cognitive experience | Calm focus → curiosity → "aha" → awe when the past floods back → warmth/closure at room and chapter ends; rising mystery across chapters toward Chapter 4's decision. |
| Natural stopping point | End of every solved room (closure animation, memory saved to Archive, next-room preview) and end of every chapter (story beat). |

### 1.4 Classification (axes separate)

| Axis | Value | Source |
|---|---|---|
| Experience / genre (primary) | puzzle | FACT-USER |
| Secondary genre influences | adventure, narrative | FACT-USER |
| Session model | level session, grouped into chapter sittings | ASM-006 |
| Content structure | 4 chapters containing handcrafted rooms (levels) | FACT-USER; ASM-005 |
| Dimension | 2.5D | FACT-USER |
| Camera | side-scrolling side view; perspective/parallax staging with cinematic camera transitions between rooms and story shots | FACT-USER |
| Art style | stylised, atmospheric, glow-led; 3D-looking characters in layered 2.5D environments | FACT-USER |
| Asset representation | hybrid: 3D-rendered stylised characters/props on layered 2D side-view stage planes with dynamic light/glow | ASM-015 |
| Interaction model | rotate, drag, aim, move (Lux walks left/right), tap/context-interact | FACT-USER; ASM-010 |
| Narrative model | character-led linear cinematic with environmental/memory storytelling | FACT-USER; ASM-011 |
| Complexity | layered (reflection → splitting → multi-activation → shadows → memory projection → frequencies) | FACT-USER |
| Platform | mobile first (iOS/Android, landscape, touch); secondary desktop (Windows/macOS) mouse + keyboard | ASM-002 (OQ-001) |
| Input | touch; mouse + keyboard; gamepad optional later | ASM-002 |
| Business model | premium one-off purchase; no ads, no IAP, no live ops | ASM-003 (OQ-002) |
| Production scale | small (small team, ~24 rooms) | ASM-005, ASM-014 |
| Preset | **Standard** | ASM-001 (OQ-003) |

### 1.5 Audience and constraints
- **Audience / age band:** 13+ teen and adult puzzle-adventure players; family-safe content; reading age 11+ (ASM-004; OQ-008).
- **Age / safety:** atmospheric darkness and collapsing-world tension; no gore, violence, chat or UGC. Photosensitivity from glow/laser effects is a P0 safety consideration (REQ-017).
- **Accessibility needs:** colour-blind-safe spectrum coding (colour never the only signal), photosensitivity flash limits, reduced-motion mode, sound-off play, subtitles, 150% text, ≥48 dp touch targets, high contrast, screen-reader labels on menus. Measurable rules owned by `accessibility-localization.md`.
- **Team / skills:** small team — 1 designer, 1 Unity programmer, 1–2 artists, contract composer/SFX (ASM-014; OQ-006).
- **Time / budget:** 12–16 weeks to content-complete at Standard scope (ASM-014; OQ-006).
- **Technical constraints:** Unity (URP 2D renderer/2.5D lighting); deterministic grid/graph beam simulation on one gameplay plane; mobile memory/GPU budgets; save/resume; data-driven, solvability-checked rooms (ASM-008, ASM-002).
- **Reuse opportunities:** FACT-PROJECT — org repos `WaterWheelSite/game-dev-unity-skills` and `WaterWheelSite/unity-publishing-pipeline` are Gate 2 reuse candidates (not yet inspected in detail). No local project assets exist yet.

### 1.6 Experience Hypothesis
> "For curious puzzle-adventure players aged 13+ who enjoy atmospheric worlds and satisfying insight, Laser Escape delivers the feeling of being a lightkeeper who restores a forgotten world by using light to reveal its past, through aiming, splitting and redirecting beams at mirrors, splitters, shadows and memory-anchored objects, and succeeds if, in a prototype playtest with 5 target players, at least 4 of 5 understand the goal of each of the first two rooms unaided, at least 4 of 5 can explain without prompting that the revealed past is a tool they used to solve the puzzle, at least 4 of 5 want to play the next room, median enjoyment is at least 4/5 and median perceived fairness is at least 4/5, with zero crashes or P0 blockers."

### 1.7 Risks and unknowns
- **The one thing that must be fun:** the "aha" of the memory twist as a mechanic — seeing a beam restore an object's past state and then using that past state to solve the room.
- **Largest design risk:** the memory transformation becomes decorative, or stacked optics become unreadable and rooms become trial-and-error (RSK-001, RSK-002, RSK-003).
- **Largest technical risk:** deterministic, edge-case-free beam simulation with splitting, moving structures, shadows and temporary past-state geometry on mobile budgets, plus automated solvability checks (RSK-005, RSK-006).
- **Assumptions:** ASM-001..ASM-015. **Open questions:** OQ-001..OQ-011.

### 1.8 Smallest prototype
- **Slice:** Unity 2.5D greybox, 2 rooms (~6–8 min), placeholder art (`TEMP-ASSET`):
  - **P1 (teach reflection):** one source, one rotatable mirror, one receiver, one exit.
  - **P2 (teach the twist; tests fun + design risk):** broken bridge blocks the exit; beam can go to a receiver or a Memory Anchor; lighting the anchor restores the bridge's past span, which Lux must cross while the anchor is lit (and/or which redirects a beam) to reach the second receiver. The past state is the solution, not a cutscene.
  - Full minimal flow: room load, manipulate, beam travel, win feedback, undo/reset, pause, room-complete moment with one memory beat, quit/return.
- **Success criteria (ASM thresholds, Gate 4):** ≥ 4/5 understand P1 goal unaided; ≥ 4/5 want to play the next room; median enjoyment ≥ 4/5; median fairness ≥ 4/5; **≥ 4/5 explain unprompted that the revealed past state solved P2**; zero crashes/P0; input-to-feedback ≤ 100 ms on minimum device class.
- **Test method:** moderated think-aloud playtest with 5 target players (13+), observation notes + 5-point scales + free-recall twist questions; consent, no personal data stored.

---

## 2. Module Activation Report (owner: `module-activation.md`)

Preset: **Standard** · ACTIVE: **18** · NOT APPLICABLE: **5** · BLOCKED: **0**

| Module | Status | Reason |
|---|---|---|
| Game understanding and profile | ACTIVE | Core; Gate 1 profile, hypothesis, classification |
| Mechanics and interaction | ACTIVE | Core; reflection, splitting, activation, shadows, memory projection, environmental manipulation, controls, undo/reset, hints, tutorial, frequencies |
| UI and screens | ACTIVE | Title, chapter/room map, HUD, pause, settings, Memory Archive, hint UI, room-complete summary |
| Player experience | ACTIVE | Always loaded; needs and Psych Rationale |
| Prototype and validation | ACTIVE | Always loaded; Gate 4 5-player pass test |
| Reuse audit | ACTIVE | Always loaded; org repos `game-dev-unity-skills`, `unity-publishing-pipeline` are Gate 2 candidates |
| Technical architecture | ACTIVE | Unity 2.5D, deterministic beam graph/solver, data-driven rooms, save, budgets |
| Art and asset pipeline | ACTIVE | 2.5D side-view style, stylised characters, layered backgrounds, glow VFX, present/past variants |
| QA and playtesting | ACTIVE | Solvability, beam edge cases, memory timing, a11y passes, playtest records |
| Accessibility and localization | ACTIVE | Colour-blind spectrum codes, photosensitivity, reduced motion, sound-off, subtitles, 150% text |
| Ethics | ACTIVE | Always loaded; Standard full `EQ-01`..`EQ-21` audit + Thank You Test |
| Game feel and reward | ACTIVE | Always loaded; feedback ladder, colour combo, reward map, emotional arc |
| Level and content design | ACTIVE | 4 chapters of handcrafted rooms, curve, mechanic matrix, 5–10 sample rooms (Standard) |
| Narrative and world | ACTIVE | Story-driven: Lux, network sabotage, memories, 4 chapters, final decision |
| Progression and economy | NOT APPLICABLE | No currency, upgrades, shops or resource decisions; linear chapter/room unlock owned by `levels.md`; Memory Archive is narrative only |
| Simulation and systems | NOT APPLICABLE | Beam optics are deterministic puzzle rules owned by `mechanics.md`; no agents, schedules, resource flows or physics simulation |
| AI and procedural systems | NOT APPLICABLE | Rooms handcrafted; no procedural generation or adaptive opponent |
| Animation and audio | ACTIVE | Character animation, beam motion, memory transitions, cinematic camera transitions, ambient/adaptive music, SFX |
| Monetization and live ops | NOT APPLICABLE | Assumed premium one-off (ASM-003, OQ-002); no ads, IAP, events or live ops. Activate if OQ-002 changes |
| Retention | NOT APPLICABLE | Story-driven premium adventure; no daily loop, streaks or notifications requested. Activate if user asks |
| Analytics and privacy | ACTIVE | Standard: minimal consent-gated funnel to validate difficulty curve/pacing; no PII |
| Release and legal | ACTIVE | Standard checklist: store copy, age rating, privacy, licences, production plan |
| Asset prompts | ACTIVE | Mandatory `asset-engine.md`, every asset, in batches, zero missing prompts |

Multiplayer / networking / social: not requested; no module exists in this skill; none designed.

---

## 3. Requirements snapshot (owner: `registers/requirements.md`)

Gate 1 skeleton: 22 requirements (`REQ-001`..`REQ-022`), all P0 except REQ-011 and REQ-013/014 (P1), all status **Draft**; confirmed/expanded in Gate 3.

| REQ | Statement (short) | Priority |
|---|---|---|
| REQ-001 | Deterministic beam simulation (same state → same result) | P0 |
| REQ-002 | Rotate/aim mirrors and reflective walls to redirect beams | P0 |
| REQ-003 | Beam splitting into ≤3 colour channels with non-colour codes | P0 |
| REQ-004 | Receivers activate on required channel; simultaneous multi-activation | P0 |
| REQ-005 | Shadows reveal hidden doors/platforms/passages | P0 |
| REQ-006 | Memory Anchor restores past state, usable in solving, reverts when unlit | P0 |
| REQ-007 | Rotate light towers, move mirrors/mechanical structures | P0 |
| REQ-008 | Untimed no-fail rooms; free UNDO/RESET/RESTART | P0 |
| REQ-009 | 4 chapters in order; sequential room/chapter unlock | P0 |
| REQ-010 | Every room contributes to story/exploration/mystery/environment/progression | P0 |
| REQ-011 | Chapter 3 light frequencies reveal hidden dimensions/states | P1 |
| REQ-012 | Teach each new mechanic before testing/combining it | P0 |
| REQ-013 | Free progressive truthful hint system in every room | P1 |
| REQ-014 | Memory Archive stores and replays discovered memories | P1 |
| REQ-015 | Story beats across 4 chapters incl. final decision | P0 |
| REQ-016 | Colour never sole signal; shape/pattern/name backup | P0 |
| REQ-017 | Photosensitivity flash limits + reduced-motion alternatives | P0 |
| REQ-018 | Sound-off play complete; subtitles; visual audio equivalents | P0 |
| REQ-019 | Save/resume persistence; corrupt-save fallback | P0 |
| REQ-020 | No ads/IAP/purchase prompts/paid randomness (ASM-003) | P0 |
| REQ-021 | Consent-gated, PII-free analytics | P0 |
| REQ-022 | Performance budgets met on minimum device | P0 |

---

## 4. Assumptions snapshot (owner: `registers/assumptions.md`)

15 open assumptions: ASM-001 Standard preset · ASM-002 mobile landscape first + desktop secondary · ASM-003 premium one-off · ASM-004 audience 13+ · ASM-005 4×6 = 24 rooms · ASM-006 session 10–20 min · ASM-007 untimed no-fail rooms · ASM-008 deterministic grid/graph optics on one plane · ASM-009 three colour channels + shape codes · ASM-010 hybrid control · ASM-011 binary final choice, two epilogues · ASM-012 no VO, subtitle-first · ASM-013 English-only launch · ASM-014 small team 12–16 weeks · ASM-015 hybrid 3D-on-2D stage.

---

## 5. Decision log snapshot (owner: `registers/decision-log.md`)

| DEC | Date | Decision | Owner |
|---|---|---|---|
| DEC-001 | 2026-12-18 | Use Standard preset (default rule; user did not name one) | Claude (user to confirm OQ-003) |
| DEC-002 | 2026-12-18 | Output root `C:\Work\Game-dev\.docs\gameplan\` (skill default) | Claude |
| DEC-003 | 2026-12-18 | No existing repo → created `WaterWheelSite/laser-escape` (private); local repo at `C:\Work\Game-dev` | User (authorised) |
| DEC-004 | 2026-12-18 | Title "Laser Escape — The Last Lightkeeper", slug `laser-escape` | User (authorised) |
| DEC-005 | 2026-12-18 | Separate classification axes recorded | Claude |

---

## 6. Open questions snapshot (owner: `registers/open-questions.md`)

| OQ | Question | Owner | Needed by |
|---|---|---|---|
| OQ-003 | Confirm preset: Standard (assumed) / Prototype / Full | User | Checkpoint 1 |
| OQ-001 | Platform targets, orientation, minimum device class | User | Before Checkpoint 2 |
| OQ-002 | Business model: premium (assumed) / ad-supported / IAP | User | Before Checkpoint 2 |
| OQ-004 | Control model: hybrid Lux movement + apparatus (assumed) / pointer-only / character-only | User | Gate 3 Batch A |
| OQ-005 | Chapter 4 final decision: binary choice (assumed) / single resolution / three-way | User | Gate 3 Batch A |
| OQ-006 | Content size (24 rooms?) and production constraints | User | Checkpoint 2 |
| OQ-007 | Art approach: hybrid 3D-on-2D (assumed) / full 3D orthographic / 2D sprites | User | Gate 3 Batch B |
| OQ-008 | Target age band 13+ (assumed) or younger | User | Gate 3 Batch D |
| OQ-009 | Launch languages and voice-over (English text-only assumed) | User | Gate 3 Batch B/D |
| OQ-010 | Collapsing-world hazard/timer vs no-fail (assumed) | User | Gate 3 Batch A |
| OQ-011 | Existing cast/story canon or create fresh from brief | User | Gate 3 Batch A |

---

## 7. Risk register snapshot (owner: `registers/risk-register.md`)

14 open risks: RSK-001 memory twist becomes cutscene-only (Med/High) · RSK-002 stacked optics unreadable (Med/High) · RSK-003 2.5D depth ambiguity (Med/High) · RSK-004 24 rooms + variants exceed capacity (High/Med) · RSK-005 beam simulation edge cases (Med/High) · RSK-006 glow VFX performance budgets (Med/Med) · RSK-007 photosensitivity flash risk (Med/High) · RSK-008 colour-blind channel confusion (High/High) · RSK-009 past-state art cost (Med/High) · RSK-010 story without VO (Med/Med) · RSK-011 assumed platform/business model wrong (Low/Med) · RSK-012 solvability regressions (Med/Med) · RSK-013 third-party licence/IP (Low/High) · RSK-014 title collision (Low/Low).

---

## 8. Policy register snapshot (owner: `registers/policy-register.md`)

0 rows checked. Rows (store rules, age rating, privacy/consent, asset requirements, portal constraints) are added by `release-legal.md` in Gate 3 Batch D with real source URLs and date checked.

---

## 9. Deliverable manifest summary (owner: `deliverable-manifest.md`)

| Status | Deliverables |
|---|---|
| Written (Gate 1) | DEL-001 `GAME-DESIGN.md`, DEL-002 `PROGRESS.md`, DEL-003 `profile.md`, DEL-004 `module-activation.md`, DEL-025 `registers/*` (except `traceability.csv`), DEL-026 `deliverable-manifest.md` |
| Planned | DEL-005 `reuse-register.csv` (Gate 2); DEL-006..DEL-012, DEL-016, DEL-017, DEL-020..DEL-024 (Gate 3); `traceability.csv` (Gate 5) |
| N/A — reason | DEL-013 `economy.md` (no currency/economy); DEL-014 `simulation.md` (beam optics are puzzle rules in mechanics); DEL-015 `ai-procedural.md` (handcrafted rooms); DEL-018 `monetization.md` (premium one-off, ASM-003); DEL-019 `retention.md` (no daily loop) |

---

## 10. Traceability

Not present yet — `registers/traceability.csv` is created in Gate 5 (Standard preset: core requirements) after all active modules are designed.

---

## 11. Gate record and self-check (Gate 1)

| Gate 1 pass criterion (`references/quality-gates-and-validation.md`) | Status | Evidence |
|---|---|---|
| Game Profile complete enough to make decisions | PASS | Section 1 / `profile.md` |
| Experience Hypothesis falsifiable | PASS | Section 1.6 — target player, promise, mechanic, observable outcomes with thresholds |
| One thing that must be fun, largest design risk, largest technical risk, smallest prototype stated | PASS | Sections 1.7–1.8 |
| Primary action, core rule, core loop clear; win/fail and stopping structure known | PASS | Section 1.3 |
| Classification axes separate | PASS | Section 1.4, DEC-005 |
| Preset chosen or defaulted as ASM; routing status + reason for every module; unknowns visible | PASS | ASM-001, OQ-003, Section 2 (23/23 modules), Sections 4 & 6 |
| Output root recorded in `PROGRESS.md`; no save-location question asked | PASS | DEC-002, `PROGRESS.md` |
| No fabricated evidence; no claimed repo that does not exist | PASS | Repo existence verified via GitHub API before creation (FACT-PROJECT) |
| Registers initialised; IDs consistent across files | PASS | Sections 3–7; `registers/id-registry.md` |

**Checkpoint 1 — awaiting user `"continue"` to start Gate 2 (reuse audit) and continue into Gate 3.**
