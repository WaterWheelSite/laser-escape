# Game Profile

Schema: `schemas/game-profile.schema.json`
Profile version: 1.0 (Gate 1) · Date: 2026-12-18

## Identity
- Working title: **Laser Escape — The Last Lightkeeper**
- One-line concept: A story-driven 2.5D side-scrolling light-puzzle adventure in which Lux, a young lightkeeper in a sunless world, re-routes beams through mirrors, splitters, shadows and ancient towers to restore a collapsing light network and reveal memories of the civilization the light remembers.
- Source material / reference: User brief "Laser Escape — The Last Lightkeeper" (FACT-USER, 2026-12-18). No other source material supplied.
- Repository: `WaterWheelSite/laser-escape` (private, created 2026-12-18; DEC-003). No pre-existing repo for this game was found in the organization (51 repos checked, FACT-PROJECT).
- Profile version: 1.0
- Status: design signed off (Gate 1 profile complete; Gate 3 design complete 2026-12-18; user confirmed defaults — DEC-016; prototype build pending — OQ-012)

## Experience

### Player Needs Profile (owner: `references/player-experience-principles.md`)
- Primary player types: **explorer** (what is the mystery, what does each memory reveal, what is the past version of this ruin?) and **mastery seeker** (the "aha" of reading a beam puzzle and routing light correctly).
- Secondary player types: **relaxer** (calm, atmospheric, untimed focus) and **narrative-immersed player** (relatedness with Lux and the memory characters).
- Top three needs served:
  1. **Curiosity** — the mystery of who is destroying the network and what each memory-anchored object reveals (ASM; Heuristic).
  2. **Competence** — deterministic, fair beam puzzles where insight comes from the player's own plan (Research: self-determination; Heuristic: flow/sawtooth difficulty).
  3. **Relatedness / awe** — bringing people and places back through light; Lux's relationship with the memory figures (Limited/Heuristic: narrative transportation).
- Needs intentionally not targeted: social comparison or leaderboards, competitive urgency, FOMO/streaks, gambling-style variable rewards, spending-driven status.
- Why this player chooses this game: the twist that light *reveals the past and that revealed past is itself the puzzle tool* — every beam does narrative and mechanical work at once. Plus a beautiful, calm 2.5D side-scrolling world and no fail pressure.
- Thank You Test sentence: *"The player will be glad tomorrow that they played because each room gave them a fair 'aha' that changed how they saw the world, the memories felt earned rather than handed out, and they could stop at a clean point any time with no pressure to spend or hurry."* (`ETH`, re-checked in `ethics-audit.md`)

### Core experience
- Player fantasy: You are the last lightkeeper — the one person who can still bend, split and aim light, and the only one who can make a forgotten world remember itself back into existence.
- Player promise: *"Every beam you aim does more than open a door — it shows you what the world remembers."* Light puzzles in which the revealed past is a real, usable part of the solution, wrapped in an emotional mystery across four chapters.
- Core action: In a side-view 2.5D room, read the light sources, receivers, memory anchors and dormant structures, then rotate, drag or aim mirrors, splitters, towers and reflective walls to route beams, and move Lux through what the light opens or reveals.
- Core rule: Light travels in straight lines between deterministic optical elements (reflect, split into channels, block into shadow, activate receivers). A beam that reaches a Memory Anchor temporarily restores that object or place to its past state, and the past state changes what the beam and Lux can do next. (ASM-008; full rule table owned by `mechanics.md`)
- Core loop: **Read** the room (sources, receivers, anchors, obstacles) → **Plan** a beam path and a sequence → **Manipulate** mirrors, splitters, towers, movable structures, Lux's position → **Light travels**: beams reflect/split, receivers activate, anchors reveal past-state geometry → **Consequence**: path opens, bridge appears, machine re-configures, memory plays → **Next decision**: step into the revealed space, re-aim, or move on to the next room.
- Win condition: Room — all required receivers and memory anchors are active simultaneously (or the defined room goal is met), unlocking the exit. Chapter — all rooms solved plus chapter-closing story beat. Game — Chapter 4's final light decision is made and the epilogue resolves.
- Fail condition: **None by design (ASM-007).** Rooms are untimed; an unsolved configuration is not a failure. UNDO, RESET and ROOM RESTART are always free. (Confirm against OQ-010 if the user wants collapsing-world hazards.)
- Session length (target): 10–20 minutes = 2–4 rooms plus one story beat (ASM-006).
- Intended emotional / cognitive experience: calm focus → curiosity → the "aha" of seeing the beam solution → awe when the past floods back → warmth/closure at room and chapter ends; across chapters, rising mystery and unease toward Chapter 4's decision.
- Natural stopping point: the end of every solved room (closure animation, memory saved to the Archive, next room preview) and the end of every chapter (story beat).

## Classification (keep axes separate)

| Axis | Value | Source |
|---|---|---|
| Experience / genre (primary) | puzzle | FACT-USER ("Puzzle Adventure") |
| Secondary genre influences | adventure, narrative | FACT-USER ("Story-driven", "Adventure") |
| Session model | level session, grouped into chapter sittings | ASM-006 |
| Content structure | 4 chapters containing handcrafted rooms (levels) | FACT-USER (4 chapters); ASM-005 |
| Dimension | 2.5D | FACT-USER |
| Camera | side-scrolling side view; perspective/parallax staging with cinematic camera transitions between rooms and story shots | FACT-USER |
| Art style | stylised, atmospheric, glow-led; 3D-looking characters in layered 2.5D environments | FACT-USER |
| Asset representation | hybrid: 3D-rendered stylised characters and props on layered 2D side-view stage planes with dynamic light/glow | ASM-015 |
| Interaction model | rotate, drag, aim, move (Lux walks left/right), tap/context-interact | FACT-USER; ASM-010 |
| Narrative model | character-led linear cinematic with environmental/memory storytelling | FACT-USER; ASM-011 |
| Complexity | layered (reflection → splitting → multi-activation → shadows → memory projection → frequencies) | FACT-USER |
| Platform | mobile first (iOS + Android, landscape, touch); secondary desktop (Windows/macOS) mouse + keyboard | ASM-002 (OQ-001) |
| Input | touch; mouse + keyboard; gamepad optional later | ASM-002 |
| Business model | premium one-off purchase; no ads, no IAP, no live ops | ASM-003 (OQ-002) |
| Production scale | small (small team, ~24 rooms) | ASM-005, ASM-014 |
| Preset (Prototype / Standard / Full) | **Standard** | ASM-001; confirmed by user 2026-12-18 (DEC-016) |

## Audience and constraints
- Intended audience / age band: 13+ teen and adult puzzle-adventure players; content family-safe, reading age 11+ (ASM-004; OQ-008). Not designed for young children in this package.
- Age / safety considerations: atmospheric darkness and collapsing-world tension; no gore, no violence, no chat or user-generated content. Photosensitivity from glow/laser effects is a P0 safety consideration (REQ-017). No purchases in-game under ASM-003; if monetization changes, child-protection and consent rules apply.
- Accessibility needs: colour-blind-safe spectrum coding (colour is never the only signal — shape/pattern/icon names), photosensitivity-safe flash limits, reduced-motion mode for camera moves and bloom pulses, full sound-off play, subtitles and text-size 150%, large touch targets (≥48 dp), high contrast, screen-reader labels on menus. Exact measurable rules owned by `accessibility-localization.md`.
- Team / skills: small team — 1 game designer, 1 Unity programmer, 1–2 artists (2.5D/3D stylised), contract composer/SFX (ASM-014; OQ-006).
- Time / budget constraints: 12–16 weeks to content-complete for Standard scope (ASM-014; OQ-006).
- Technical constraints: Unity (URP 2D renderer/2.5D lighting); deterministic grid/graph-based beam simulation on a fixed side-view plane; mobile memory and GPU budgets; save/resume; all content data-driven and solvability-checked (ASM-008, ASM-002; full budgets owned by `technical-plan.md`).
- Reuse opportunities: FACT-PROJECT — the `WaterWheelSite` organization hosts `game-dev-unity-skills` ("Shared Unity game development skills, patterns and drag-and-drop framework for the WaterWheel games") and `unity-publishing-pipeline` ("Build-once, publish-everywhere pipeline for Unity casual games"). Neither has been inspected in detail yet; both are Gate 2 reuse candidates. No local project assets exist beyond this package.

## Experience Hypothesis
"For curious puzzle-adventure players aged 13+ who enjoy atmospheric worlds and satisfying insight, Laser Escape delivers the feeling of being a lightkeeper who restores a forgotten world by using light to reveal its past, through aiming, splitting and redirecting beams at mirrors, splitters, shadows and memory-anchored objects, and succeeds if, in a prototype playtest with 5 target players, at least 4 of 5 understand the goal of each of the first two rooms unaided, at least 4 of 5 can explain without prompting that the revealed past is a tool they used to solve the puzzle, at least 4 of 5 want to play the next room, median enjoyment is at least 4/5 and median perceived fairness is at least 4/5, with zero crashes or P0 blockers."

## Risks and unknowns
- The one thing that must be fun: the **"aha" of the memory twist as a mechanic** — seeing a beam restore an object's past state *and then using that past state to solve the room*. If the reveal is only a cutscene after a plain laser puzzle, the core differentiation fails.
- Largest design risk: the memory transformation becomes decorative, or the stacked optics (reflection + splitting + shadows + temporary past geometry) become unreadable and turn rooms into trial-and-error. (RSK-001, RSK-003)
- Largest technical risk: a deterministic, edge-case-free beam simulation that handles splitting, moving structures, shadows and temporary past-state geometry in 2.5D on mobile GPU budgets, plus automated solvability checks. (RSK-005, RSK-006)
- Assumptions (`ASM`): ASM-001..ASM-015 (see `registers/assumptions.md`).
- Open questions (`OQ`): OQ-001..OQ-011 (see `registers/open-questions.md`).

Key assumptions summary:
- ASM-001 Preset Standard (default rule) · ASM-002 mobile landscape + desktop · ASM-003 premium one-off · ASM-004 audience 13+ · ASM-005 4 chapters × 6 rooms = 24 rooms · ASM-006 session 10–20 min · ASM-007 no-fail untimed rooms · ASM-008 deterministic grid/graph optics · ASM-009 three colour channels with shape codes · ASM-010 hybrid control (Lux walks + direct apparatus interaction) · ASM-011 binary final choice with two epilogues · ASM-012 no voice-over, subtitle-first · ASM-013 English-only launch, strings externalized · ASM-014 small team, 12–16 weeks · ASM-015 3D-rendered characters on layered 2.5D stage.

## Smallest prototype
- Smallest prototype that tests the fun and the two risks: a Unity 2.5D greybox vertical slice of **2 rooms (~6–8 minutes)** with placeholder art (`TEMP-ASSET`) and one representative moment of the twist:
  - **Room P1 (teach reflection):** one source, one rotatable mirror, one receiver, one exit. Teaches the optical rule and the feel of direct manipulation.
  - **Room P2 (teach the twist, test the fun and the design risk):** a broken bridge blocks the exit; a beam can be routed either to the receiver or to a Memory Anchor. Lighting the anchor restores the bridge's past span, which Lux must walk across *while the anchor is lit* (and/or which reflects/redirects a beam) to reach the second receiver. The past-state is the solution, not a cutscene.
  - Includes the full minimal flow: room load, manipulate, beam travel, win feedback, undo/reset, pause, room-complete moment with one memory beat, and quit/return.
- Success criteria (see `references/quality-gates-and-validation.md` Gate 4; all thresholds `ASM`):
  - ≥ 4 of 5 target players understand the goal of P1 unaided (observation, not prompting).
  - ≥ 4 of 5 target players want to play the next room.
  - Median enjoyment ≥ 4/5; median perceived fairness ≥ 4/5.
  - ≥ 4 of 5 can explain, unprompted, that the past state revealed by light was what let them solve P2 (twist comprehension — added criterion for this game).
  - Zero crashes, zero P0 blockers; input-to-feedback ≤ 100 ms observed/measured on the minimum target device class.
- Test method: moderated think-aloud playtest with 5 target players (13+, puzzle/adventure players), observation notes + 5-point enjoyment/fairness scale + short free-recall questions about the twist; participant consent, guardian consent for minors, no personal data stored (`test-notes.md`).
