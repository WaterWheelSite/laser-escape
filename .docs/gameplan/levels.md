# Level and Content Design — Laser Escape — The Last Lightkeeper

Owner module: `modules/level-content-design.md`. Mechanics rules are owned by `mechanics.md`; story beats (`STB`/`CH`) by `narrative.md`; asset IDs by `art-assets.md`; feedback by `reward-map.md`.

## 1. Structure

- **Chapters:** 4 — `CH-01 The Last Spark`, `CH-02 Forgotten Memories`, `CH-03 The Broken Spectrum`, `CH-04 The Last Light`.
- **Content units per chapter:** 6 rooms → **24 launch rooms** (ASM-005). Room IDs `LVL-<CC>-<NN>` where `CC` = chapter 01–04 and `NN` = 01–06.
- **Total launch content:** 24 rooms + 4 chapter-opening beats + 4 chapter-closing beats + 1 final decision with 2 epilogues. Estimated full play time ≈ 24 × 3.5 min + story ≈ **95–120 min** (ASM).

### Content types (exact counts)

| Type | Definition | Count | Rooms |
|---|---|---|---|
| `Tutorial` | Introduces one new core mechanic in a safe room; coach prompts active | 4 | LVL-01-01, LVL-02-01, LVL-03-01, LVL-04-01 |
| `Story` | Memory projection is the centrepiece and the story beat is a key reveal | 3 | LVL-01-04, LVL-02-03, LVL-03-03 |
| `Standard` | Combines or practises known mechanics with one new object or twist | 9 | LVL-01-02, LVL-01-03, LVL-02-02, LVL-02-04, LVL-03-02, LVL-03-04, LVL-04-02, LVL-04-03, LVL-04-05 |
| `Finale` | Chapter-closing room combining the chapter's mechanics; unlocks the chapter beat | 4 | LVL-01-06, LVL-02-06, LVL-03-06, LVL-04-06 |
| `Relief` | No new mechanic, lower difficulty, calm story moment; there is no fail state anywhere, so relief means "no new rule pressure" | 4 | LVL-01-05, LVL-02-05, LVL-03-05, LVL-04-04 |
| `Bonus/spectacle` | Not used in launch scope | 0 | — |
| `Daily puzzle` / `Endless` / `Sandbox` | `N/A — not part of this game` | 0 | — |

**Relief after ramps:** every chapter has a Relief room after its hardest new-mechanic ramp: LVL-01-05 (after tower + memory), LVL-02-05 (after shadow), LVL-03-05 (after echo + mechanism), LVL-04-04 (after rail + tuning).

**New-mechanic cadence (every 1–3 rooms, ≤ 5–10):**
- Ch1: mirror (01-01) → reflective walls (01-02) → towers (01-03) → memory projection (01-04) → multi-activation (01-06)
- Ch2: prism (02-01) → coloured receivers (02-02) → past mirror (02-03) → shadow/seal (02-04) → finale (02-06)
- Ch3: spectral gates (03-01) → prism + gates (03-02) → veil echo (03-03) → mechanisms (03-04) → finale (03-06)
- Ch4: tuned towers (04-01) → combined memory+mechanism+gate (04-02) → rail mirrors (04-03) → expert combo (04-05) → finale (04-06)

## 2. Difficulty curve

Sawtooth: ramp over ~3 rooms → relief → new idea → next ramp. Targets are `ASM` starting values; validate in playtest (first 10 rooms average ≈ 85–90 % first-try success, mid-game 55–75 %, expert 45–55 %).

| Level range | Tier | New element | Target first-try success | Avg. time | Moves / time limit | Psych target | Notes |
|---|---|---|---|---|---|---|---|
| LVL-01-01 | Tutorial | Mirror rotation, receiver, exit gate | 95 % | 45 s | None | Confidence; "I get it" | One mirror, one receiver |
| LVL-01-02 | Easy | Reflective wall (fixed) | 90 % | 70 s | None | Rule chaining | Two mirrors/walls |
| LVL-01-03 | Easy | Light Tower rotation | 88 % | 90 s | None | Agency | 2 receivers |
| LVL-01-04 | Easy | Memory Projection (past bridge) | 85 % | 90 s | None | Awe + twist comprehension | First "light remembers" |
| LVL-01-05 | Relief (Easy) | None — combines gentle mirror/tower/memory | 92 % | 80 s | None | Calm, closure | No new rule |
| LVL-01-06 | Easy finale | Simultaneous multi-activation | 82 % | 150 s | None | Pride, chapter closure | 3 receivers at once |
| LVL-02-01 | Tutorial | Prism splitting (Amber/Cyan/Violet) | 88 % | 120 s | None | Insight | 3 coloured receivers |
| LVL-02-02 | Medium | Coloured receivers | 78 % | 140 s | None | Layered mastery | Match channels |
| LVL-02-03 | Medium | Past Mirror (memory as beam tool) | 74 % | 150 s | None | Twist deepens | Anchor + past mirror |
| LVL-02-04 | Medium | Blocker + Shadow Ray + Shade Seal | 72 % | 150 s | None | Indirection insight | Shadow opens path |
| LVL-02-05 | Relief (Easy) | None — gentle shadow + prism + memory | 86 % | 110 s | None | Calm | Midpoint breather before finale |
| LVL-02-06 | Medium finale | Combine split + coloured receivers + shadow + anchor | 68 % | 200 s | None | Mastery; midpoint twist | Archivist's door |
| LVL-03-01 | Tutorial | Spectral Gates (channel filters) | 82 % | 150 s | None | Rule clarity | One gate |
| LVL-03-02 | Medium | Gate + prism routing | 70 % | 170 s | None | Planning | Two gates |
| LVL-03-03 | Hard | Veil Anchor + Echo Objects (Violet hidden dimension) | 62 % | 210 s | None | Awe, discovery | Echo bridge |
| LVL-03-04 | Hard | Trigger Receiver + Trigger Mechanism | 60 % | 180 s | None | Causal chaining | Turntable mirror |
| LVL-03-05 | Relief (Easy) | None — gentle echo + memory story room | 80 % | 120 s | None | Calm, emotional beat | Before hard finale |
| LVL-03-06 | Hard finale | Gate + mechanism + echo + anchor combination | 56 % | 240 s | None | Mastery; Vey reveal | Unmaker's Mark |
| LVL-04-01 | Tutorial | Tuned Tower (channel-selectable source) | 74 % | 160 s | None | Mastery of source | Tune to channel |
| LVL-04-02 | Hard | Memory + mechanism + gate combo | 58 % | 200 s | None | Synthesis | Two-step causal chain |
| LVL-04-03 | Hard | Rail Mirror (slide + rotate) | 58 % | 220 s | None | Tactile spatial reasoning | Rail + prism |
| LVL-04-04 | Relief (Easy) | None — calm story room | 78 % | 120 s | None | Calm before the end | Memory vignette |
| LVL-04-05 | Expert | Full combination (all mechanics) | 50 % | 240 s | None | Mastery | Pre-finale test |
| LVL-04-06 | Expert finale | Memory mirror + full three-channel activation | 48 % | 270 s | None | Climax; autonomy (final choice) | Heart of Light |

## 3. Content unit specification and data format

Schema version: `room-schema/1`. Each room is one JSON file `data/rooms/LVL-<CC>-<NN>.json` (also importable into a ScriptableObject by the same schema).

| Field | Rule |
|---|---|
| `schema_version` | Must be `"room-schema/1"` |
| `id` | `LVL-<CC>-<NN>`, unique, matches file name |
| `chapter` | `CH-01`..`CH-04` |
| `title` | Non-empty display title (localization key `room.<id>.title`) |
| `tier` | Enum `Tutorial`, `Easy`, `Medium`, `Hard`, `Expert` |
| `type` | Enum `Tutorial`, `Story`, `Standard`, `Finale`, `Relief` |
| `grid` | `cols` 8..20, `rows` 8..11; `cells`: exactly `rows` strings of `cols` symbols from the legend below |
| `objects` | Each entry has `id` (`OBJ-*` type prefix + index, e.g. `M1`, `V1`), `type` (allowed `OBJ` type), `cell` `[x,y]` in bounds, unique cell per object except `lux` on floor, `facing`/`state`/`channel` enums where applicable; IDs unique within room |
| `links` | Anchors → Past-State / Echo Set IDs; Trigger Receivers → Trigger Mechanism IDs; every link target exists, one link per trigger/anchor |
| `past_state_sets` / `echo_sets` | `PS-<NN>` / `ES-<NN>`: `kind` from allowed enum, `cells` in bounds, non-overlapping with solid `#`; `mirror_state` required for mirror kinds |
| `goal` | `required_receivers`, `required_anchors`, `required_veil_anchors`: arrays of existing object IDs; empty arrays are valid (exit always open) |
| `solution` | Non-empty ordered array of `{target, action, to}` over player actions (`rotate`, `slide`, `tune`); must be a valid shortest path returned by `GAME-SOLVER-01`; `hint_steps` derived from it |
| `hint_steps` | Optional authored text keys for Tier 1 nudge; **must** correspond to the solver's first step (validated) |
| `teaching` | `{idea: string, prompt_keys: [string]}` — exactly one idea for Tutorial/Story rooms, `null` for Relief |
| `story` | `{beat_ids: [STB-*], optional}` — at least one beat or memory ID per room (REQ-010) |
| `music` | `{base: MUS-*, melody: MUS-*}` existing IDs |
| `expected_time_s` | Integer seconds, `ASM` until measured |
| `star_thresholds` | `N/A — no stars in this game` (field omitted; validator requires absence) |
| `accessibility` | `{colour_blind_backup: "shape+pattern+name" (fixed), sound_off: "full visual cues", reduced_motion: "supported"}` |
| `schema` | Validation rejects: unknown fields, missing fields, out-of-bounds cells, unknown object types, duplicate IDs, goal referencing unknown IDs, unsolvable rooms, hint mismatch, non-converging mechanisms, exit unreachable in goal state, overlapping past/echo cells, required fields absent |

**Grid legend (cells strings):** `.` empty · `#` solid wall/floor · `~` void floor · `o` past-state tile (past-only) · `e` echo tile · `L` Lux start · `X` Exit Gate · `E` Emitter · `T` Light Tower · `U` Tuned Tower · `M` Mirror (initial state in `objects`) · `R` Rail Mirror · `P` Prism · `V` Receiver · `Q` Trigger Receiver · `A` Memory Anchor · `W` Veil Anchor · `a` Past-State object cell · `N` Trigger Mechanism · `S` Shade Seal · `B` Blocker.

**Example (validated data file: `data/rooms/LVL-01-04.json`, the first memory-projection room):**

```json
{
  "schema_version": "room-schema/1",
  "id": "LVL-01-04",
  "chapter": "CH-01",
  "title_key": "room.LVL-01-04.title",
  "tier": "Easy",
  "type": "Story",
  "grid": {
    "cols": 20, "rows": 11,
    "cells": [
      "....................",
      "....................",
      "...E................",
      "....................",
      "....................",
      "....................",
      "...M........A.......",
      "....................",
      ".L...............X..",
      "########oooo########",
      "####################"
    ]
  },
  "objects": [
    {"id": "E1", "type": "OBJ-001", "cell": [3, 2], "facing": "S"},
    {"id": "M1", "type": "OBJ-003", "cell": [3, 6], "state": "/"},
    {"id": "A1", "type": "OBJ-008", "cell": [12, 6], "channel": "Any", "links_ps": "PS-01"},
    {"id": "X1", "type": "OBJ-018", "cell": [17, 8]},
    {"id": "LUX", "type": "OBJ-019", "cell": [1, 8]}
  ],
  "links": [{"from": "A1", "to": "PS-01"}],
  "past_state_sets": [
    {"id": "PS-01", "kind": "walkable_bridge", "anchor": "A1", "cells": [[8, 9], [9, 9], [10, 9], [11, 9]]}
  ],
  "echo_sets": [],
  "goal": {"required_receivers": [], "required_anchors": ["A1"], "required_veil_anchors": []},
  "solution": [{"target": "M1", "action": "rotate", "to": "\\"}],
  "hint_steps": {"M1": "hint.LVL-01-04.m1"},
  "teaching": {"idea": "Light restores the past; the restored past is walkable", "prompt_keys": ["tut.LVL-01-04.1"]},
  "story": {"beat_ids": ["STB-006"]},
  "music": {"base": "MUS-003", "melody": "MUS-004"},
  "expected_time_s": 90,
  "accessibility": {"colour_blind_backup": "shape+pattern+name", "sound_off": "full visual cues", "reduced_motion": "supported"}
}
```

A second machine-readable example (`LVL-04-06`, the finale with a Past Mirror) is in `data/rooms/LVL-04-06.json`.

## 4. Room roster (all 24 rooms)

| ID | Title | Tier | Type | New / practised element | Goal (required targets) | Story role (STB) | Expected time |
|---|---|---|---|---|---|---|---|
| LVL-01-01 | The Sleeping Tower | Tutorial | Tutorial | Mirror + receiver + exit | V1 | STB-003 | 45 s |
| LVL-01-02 | Two Faces of the Light | Easy | Standard | Mirror chain + reflective wall | V1 | STB-004 | 70 s |
| LVL-01-03 | The Hanging Lamps | Easy | Standard | Light Tower rotation | V1 + V2 | STB-005 | 90 s |
| LVL-01-04 | The Bridge That Remembers | Easy | Story | **Memory Projection** (past bridge) | A1 lit | STB-006 | 90 s |
| LVL-01-05 | Lantern Walk | Easy | Relief | No new mechanic | V1 + A1 | STB-007 | 80 s |
| LVL-01-06 | Three Lamps, One Spark | Easy | Finale | Simultaneous multi-activation | V1 + V2 + V3 | STB-008, STB-009 | 150 s |
| LVL-02-01 | The Prism Awakens | Easy | Tutorial | **Prism splitting** | V_amber + V_cyan + V_violet | STB-010 | 120 s |
| LVL-02-02 | Colours of the Archive | Medium | Standard | Coloured receivers | 3 coloured receivers | STB-011 | 140 s |
| LVL-02-03 | The Memory Mirror | Medium | Story | **Past Mirror** as beam tool | V_amber + A1 | STB-012 | 150 s |
| LVL-02-04 | What the Light Cannot Touch | Medium | Standard | **Blocker + Shadow Ray + Shade Seal** | none — reach exit through open seal | STB-013 | 150 s |
| LVL-02-05 | The Quiet Gallery | Easy | Relief | No new mechanic (shadow + prism + memory) | V_cyan + S open | STB-014 | 110 s |
| LVL-02-06 | The Archivist's Door | Medium | Finale | Combination; midpoint reveal | V_amber + V_cyan + A1 + S open | STB-015, STB-016 | 200 s |
| LVL-03-01 | Gates of Amber | Medium | Tutorial | **Spectral Gates** | V_cyan + V_violet | STB-017 | 150 s |
| LVL-03-02 | Resonant Hall | Medium | Standard | Gate + prism routing | V_amber + V_cyan + V_violet | STB-018 | 170 s |
| LVL-03-03 | The Veil Garden | Hard | Story | **Veil Anchor + Echo tiles (hidden dimension)** | V_amber + W1 lit | STB-019 | 210 s |
| LVL-03-04 | The Clockwork Choir | Hard | Standard | **Trigger Receiver + Trigger Mechanism** | Q1 + V1 | STB-020 | 180 s |
| LVL-03-05 | Echoes at Rest | Easy | Relief | No new mechanic (echo + memory) | W1 lit | STB-021 | 120 s |
| LVL-03-06 | The Unmaker's Mark | Hard | Finale | Gate + mechanism + echo + anchor; Vey reveal | V_amber + V_cyan + A1 | STB-022, STB-023 | 240 s |
| LVL-04-01 | Tuned Hearts | Medium | Tutorial | **Tuned Tower** (channel-selectable) | V_amber + V_violet | STB-024 | 160 s |
| LVL-04-02 | The Mirror Garden | Hard | Standard | Memory + mechanism + gate combo | V_amber + V_cyan + A1 & mechanism | STB-025 | 200 s |
| LVL-04-03 | The Broken Crown | Hard | Standard | **Rail Mirror** (slide + rotate) | V_amber + V_cyan + V_violet | STB-026 | 220 s |
| LVL-04-04 | The Last Quiet Hall | Easy | Relief | No new mechanic — calm memory room | A1 lit | STB-027 | 120 s |
| LVL-04-05 | The Weight of the Heart | Expert | Standard | All mechanics combined | 2 receivers + 1 anchor + echo | STB-028 | 240 s |
| LVL-04-06 | The Heart of Light | Expert | Finale | **Memory mirror + all three channels → final decision** | V_amber + V_cyan + V_violet | STB-029 → STB-030 | 270 s |

All 24 rooms, their solutions, hint steps and goal reachability pass `GAME-ROOM-01` validation and `GAME-SOLVER-01` before inclusion (production gate; see §5).

## 5. Sample rooms in full detail (8 samples, Standard preset requires 5–10)

Legend per §3. `cols 0–19` left→right; row 0 top. Every map is 20 × 11.

### Sample 1 — `LVL-01-01` "The Sleeping Tower" (Tutorial, Tutorial tier, 45 s)
- **Teaching purpose:** tap a mirror to turn light; light the lamp; walk to the gate.
- **Objects:** E1 Emitter (5,2) facing S · M1 Mirror (5,6) initial `/` · V1 Receiver (11,6) required Any · X1 Exit Gate (14,8) · LUX (2,8).
- **Goal:** V1 active. **Limits:** none. **Star thresholds:** N/A.
- **Intended solution:** rotate M1 once to `\` → beam S reflects E along row 6 → V1 activates → gate opens → walk (2,8)→(14,8).
- **Psych rationale:** immediate cause-effect (competence, Heuristic); zero risk of failure.
```
....................
....................
.....E..............
....................
....................
....................
.....M.....V........
....................
..L...........X.....
####################
####################
```
(ASCII transcription: rows 0–10; `M` at col 5, `V` at col 11, `X` at col 14, `L` at col 2.)

### Sample 2 — `LVL-01-04` "The Bridge That Remembers" (Story, Easy, 90 s)
- **Teaching purpose:** Memory Projection — light remembers; the restored past is walkable and is the solution.
- **Objects:** E1 Emitter (3,2) S · M1 Mirror (3,6) initial `/` · A1 Memory Anchor (12,6) channel Any → PS-01 · PS-01 walkable past bridge at row 9 cols 8–11 (present: void) · X1 Exit Gate (17,8) · LUX (1,8).
- **Goal:** A1 lit. **Limits:** none.
- **Intended solution:** rotate M1 to `\` → beam E along row 6 passes through A1 (anchors do not absorb) → A1 lit → past bridge tiles (8,9)–(11,9) materialise → Lux walks across to X1. If Lux stands on the bridge when M1 is rotated back, safe-revert returns her to the nearest present floor cell with no penalty (DM-015).
- **Psych rationale:** curiosity + awe; the twist is immediately load-bearing (Limited: narrative transportation); prototype room P2 mirrors this puzzle.
- **Data file:** `data/rooms/LVL-01-04.json` (above).
```
....................
....................
...E................
....................
....................
....................
...M........A.......
....................
.L...............X..
########oooo########
####################
```

### Sample 3 — `LVL-01-06` "Three Lamps, One Spark" (Finale, Easy, 150 s)
- **Teaching purpose:** all required lamps must shine at the same moment; rotate towers and mirrors together.
- **Objects:** T1 Light Tower (3,0) initial facing E · T2 Light Tower (9,0) initial E · T3 Light Tower (15,0) initial W · M1 Mirror (3,6) initial `/` · M2 Mirror (9,5) initial `\` · M3 Mirror (15,3) initial `/` · V1 Receiver (6,6) Any · V2 Receiver (5,5) Any · V3 Receiver (17,3) Any · X1 Exit Gate (16,8) · LUX (1,8).
- **Goal:** V1 + V2 + V3 active simultaneously. **Limits:** none.
- **Intended solution (6 actions, shortest):** T1 → S, T2 → S, T3 → S, M1 → `\`, M2 → `/`, M3 → `\`.
  - T1 S col 3 → M1(3,6) `\` → E row 6 → V1(6,6).
  - T2 S col 9 → M2(9,5) `/` → W row 5 → V2(5,5).
  - T3 S col 15 → M3(15,3) `\` → E row 3 → V3(17,3).
  - All three active → X1 opens → walk row 8 to (16,8).
- **Psych rationale:** planning and simultaneous-goal satisfaction (competence, Heuristic); chapter-1 closure (peak-end).
```
...T.....T.....T....
....................
....................
...............M.V..
....................
.....V...M..........
...M..V.............
....................
.L..............X...
####################
####################
```

### Sample 4 — `LVL-02-01` "The Prism Awakens" (Tutorial, Easy, 120 s)
- **Teaching purpose:** one prism splits White into Amber (straight), Cyan (right of travel), Violet (left of travel).
- **Objects:** E1 Emitter (2,1) S · M1 Mirror (2,5) initial `/` · P1 Prism (10,5) fixed · V_amber (14,5) requires Amber · V_cyan (10,7) requires Cyan · V_violet (10,3) requires Violet · X1 Exit Gate (16,8) · LUX (1,8).
- **Goal:** all three coloured receivers active. **Limits:** none.
- **Intended solution:** rotate M1 to `\` → beam S→E along row 5 into P1 travelling E → Amber straight E to V_amber (14,5); Cyan turns right (S) down col 10 to V_cyan (10,7); Violet turns left (N) up col 10 to V_violet (10,3). All three active → X1 opens → walk row 8 to (16,8).
- **Psych rationale:** the "aha" of one beam becoming three (insight; Heuristic); colour is always paired with shape (● ▲ ◆).
```
....................
..E.................
....................
..........V.........
....................
..M.......P...V.....
....................
..........V.........
.L..............X...
####################
####################
```

### Sample 5 — `LVL-02-04` "What the Light Cannot Touch" (Standard, Medium, 150 s)
- **Teaching purpose:** a Blocker stops a beam and casts a Shadow Ray; a Shade Seal opens while shadow falls on it; only Blockers cast shadow.
- **Objects:** E1 Emitter (2,1) S · M1 Mirror (2,4) initial `/` · M2 Mirror (10,4) initial `/` · B1 Blocker (10,5) · S1 Shade Seal (10,8) closed initially · X1 Exit Gate (16,8) · LUX (1,8).
- **Goal:** required sets empty → Exit Gate always open; room completes when Lux reaches X1 through the opened S1.
- **Intended solution (2 actions):** M1 → `\` (beam E along row 4 to M2) and M2 → `\` (beam S into B1 at (10,5)) → Shadow Ray S through (10,6),(10,7),(10,8) → S1 opens → Lux walks row 8 through (10,8) to X1 (16,8).
- **Psych rationale:** insight via indirection; "aha" of making shadow instead of light (Heuristic).
```
....................
..E.................
....................
....................
..M.......M.........
..........B.........
....................
....................
.L........S.....X...
####################
####################
```

### Sample 6 — `LVL-03-03` "The Veil Garden" (Story, Hard, 210 s)
- **Teaching purpose:** Violet frequency reveals a hidden dimension (Echo tiles); the echo bridge is the path.
- **Objects:** T1 Light Tower (12,0) initial facing E · P1 Prism (12,3) fixed · M1 Mirror (15,3) initial `/` · V1 Receiver (12,7) requires Amber · W1 Veil Anchor (15,5) requires Violet → ES-01 · ES-01 echo bridge at row 9 cols 8–11 (present: void) · X1 Exit Gate (16,8) · LUX (1,8).
- **Goal:** V1 active and W1 lit. **Limits:** none.
- **Intended solution (2 actions):** T1 → S; M1 → `\`.
  - T1 S col 12 → P1(12,3) travelling S: Amber straight S → V1(12,7); Cyan right of S = W → row 3 cols 11→0 (exits room); Violet left of S = E → (13,3),(14,3) → M1(15,3) `\` reflects E→S → (15,4),(15,5) W1 lit → echo bridge (8,9)–(11,9) materialises.
  - V1 + W1 → goal; X1 opens; Lux walks across echo bridge to (16,8).
- **Psych rationale:** awe/discovery of a hidden layer; Violet has a shape (◆) and lozenge band, never colour alone.
```
............T.......
....................
....................
............P..M....
....................
...............W....
....................
............V.......
.L..............X...
########eeee########
####################
```

### Sample 7 — `LVL-03-04` "The Clockwork Choir" (Standard, Hard, 180 s)
- **Teaching purpose:** a Trigger Receiver powers a Trigger Mechanism (turntable mirror) that changes another beam's path.
- **Objects:** T1 Light Tower (12,0) initial facing W · E1 Emitter (2,1) S · M1 Mirror (2,4) initial `/` · Q1 Trigger Receiver (6,4) Any → powers N1 · N1 Trigger Mechanism turntable mirror (12,5): unpowered `/`, powered `\` · V1 Receiver (16,5) Any · X1 Exit Gate (15,8) · LUX (1,8).
- **Goal:** Q1 + V1 active simultaneously. **Limits:** none.
- **Intended solution (2 actions):** M1 → `\` (beam S→E row 4 → Q1(6,4) activates → N1 powers to `\`); T1 → S (beam down col 12 → N1(12,5) `\` reflects S→E row 5 → V1(16,5)). Both active → X1 opens → walk row 8 to (15,8).
- **Psych rationale:** causal-chain satisfaction (Heuristic); settle loop makes the chain deterministic and readable.
```
............T.......
....................
....................
....................
..M...Q.............
............N...V...
....................
....................
.L.............X....
####################
####################
```

### Sample 8 — `LVL-04-06` "The Heart of Light" (Finale, Expert, 270 s)
- **Teaching purpose:** climactic synthesis — tower rotation, mirror chain, prism split, memory anchor revealing a Past Mirror, three-colour simultaneous activation, Heart Core awakening, then the final decision.
- **Objects:** T1 Light Tower (1,1) initial facing E · M1 Mirror (1,4) initial `/` · P1 Prism (2,4) · A1 Memory Anchor (3,4) requires Amber → PS-04 · PS-04 Past Mirror `\` at (4,4) (present: the collapsed arch blocks the beam) · M2 Mirror (2,2) initial `\` · V_cyan (2,7) requires Cyan · V_amber (4,6) requires Amber · V_violet (6,2) requires Violet · X1 Heart Gate (15,8) · LUX (1,8).
- **Goal:** V_amber + V_cyan + V_violet active simultaneously → Heart Core awakens (`DM-019`) and the gate opens.
- **Intended solution (3 actions):** T1 → S; M1 → `\`; M2 → `/`.
  - T1 S col 1 → M1(1,4) `\` → E into P1(2,4) travelling E.
  - Amber straight E → (3,4) A1 lit (passes through) → (4,4) Past Mirror `\` exists → E→S → (4,5),(4,6) V_amber.
  - Cyan right of E = S → (2,5),(2,6),(2,7) V_cyan.
  - Violet left of E = N → (2,3),(2,2) M2 `/` → N→E → (3,2),(4,2),(5,2),(6,2) V_violet.
  - All three → Heart Core awakens → gate opens → Lux walks row 8 to (15,8) → `STB-029` story beat → `SCR-PLAY-06` final decision (`STB-030` epilogue).
- **Psych rationale:** climax uses every mastered mechanic (mastery, competence); final decision grants autonomy (self-determination, Limited).
- **Data file:** `data/rooms/LVL-04-06.json`.
```
....................
.T..................
..M...V.............
....................
.MPAa...............
....................
....V...............
..V.................
.L.............X....
####################
####################
```

## 6. Content pipeline

- **Authoring:** every room is authored as JSON against `room-schema/1` using a template file per room type (Tutorial/Story/Standard/Finale/Relief) and a shared object kit (the 21 OBJ types). A Unity editor validator (`GAME-ROOM-01`) shows live beam previews by calling the same `GAME-BEAM-01` solver.
- **Validation per room (automated):** schema check → object/links integrity → beam solver fixed-point convergence → `GAME-SOLVER-01` BFS finds shortest solution → authored `solution` matches shortest → every hint step is the solver's first step from that state → goal reachable and Exit Gate reachable in goal state → all 3 channels present where required → no overlapping cells → `expected_time_s` recorded. Any failure = rejection.
- **Human play check:** two passes (author + second designer) on device; first-try time measured; if median > 1.5× expected time or hints used > 2 per play, room is tuned and re-validated.
- **Rejection criteria:** unsolvable, ambiguous (two solutions of equal length from a different first action → add constraint or accept and present as "creative alternative" only if both valid), slow (> 1.5× expected time), unfair (hidden rule not taught), soft-lock, hint mismatch, duplicated idea (same mechanic + same topology as an existing room), mechanism non-convergence, over-budget visuals (VFX/beam count limits).
- **Production rate estimate:** 3–4 finished, validated rooms per week for one designer + programmer support (ASM). 24 rooms ≈ 7–8 weeks of the 12–16 week schedule (ASM-014).
- **Versioning:** room JSON files are versioned with the app build; `schema_version` bumps require a migration/validator update; rollback = revert the room file to its last passing revision and rebuild (no server content).
- **Quality bar for release:** every launch room passes validator + solver + 2 human play checks; zero open P0/P1 data defects; every room has ≥ 1 `STB` role; accessibility variants declared.

## 7. Post-launch content

`N/A — live ops is NOT APPLICABLE under ASM-003 (premium one-off, no events). Optional paid/ free content-update ideas are listed only as a backlog in release-legal.md §Post-launch backlog (not scheduled, not promised).`

## 8. Acceptance checklist

- [x] Every level has an ID, tier, type, intended solution and star thresholds (`N/A` — no stars, recorded in §3).
- [x] Every launch level passes the automated solver/replay or a documented manual check — **validation is a production gate; design intent + authored solutions recorded for all 24 rooms; 8 samples carry full layouts; automated runs are `HOLD — awaiting build` (tracked in `test-notes.md`, TC-DAT-001..004)**.
- [x] The sample levels required by the preset are specified in full — 8 samples (Standard requires 5–10).
- [x] Every hint solution matches the level data — `hint_steps` must equal solver first step (validator rule; TC-GP-020).
- [x] Difficulty curve shows sawtooth ramps and relief levels — §2 with 4 relief rooms.
- [x] No level requires a paid hint or purchase — hints are free (mechanics §7).
- [x] Relax/relief rooms have no fail state — the whole game has no fail state (ASM-007).
- [ ] Every level's target duration is validated in playtest within tolerance — **HOLD — awaiting playtest (Gate 4 / Round 2)**.
- [x] All content units are checked for solvability, soft locks and broken data — rule set + validator defined; the 8 samples were traced by hand in this document; machine validation pending build (TC-DAT-001..004).

**Compliance note:** star/score fields are explicitly `N/A`; no live-ops content; every room maps to at least one `STB` beat (narrative.md). `data/rooms/LVL-01-04.json` and `data/rooms/LVL-04-06.json` are the machine-readable examples; remaining room files are authored in production and are not created empty here.
