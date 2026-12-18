# ID Registry

Every entity ID in the package resolves here. Status values: `Planned` / `Specified` / `Tested` / `Blocked`.
ID formats are owned by the module that defines the entity; no placeholder IDs (such as TBD) are used. Build verification of every `Specified` item is `HOLD` until tests run on a build (`test-notes.md` §6); `Tested` is never claimed without evidence.

## 1. ID families (final, Gate 3 complete)

| Family | Format | Owning file | Status | Count |
|---|---|---|---|---|
| Requirements | `REQ-<NNN>` | `registers/requirements.md` | Specified | 26 (`REQ-001`..`REQ-026`; 022 initial + 023–026 added in Gate 3) |
| Assumptions | `ASM-<NNN>` | `registers/assumptions.md` | Specified (all Confirmed by user 2026-12-18, DEC-016) | 15 (`ASM-001`..`ASM-015`) |
| Decisions | `DEC-<NNN>` | `registers/decision-log.md` | Specified | 16 (`DEC-001`..`DEC-016`) |
| Open questions | `OQ-<NNN>` | `registers/open-questions.md` | Specified | 12 (`OQ-001`..`OQ-011` resolved by DEC-016; `OQ-012` open) |
| Risks | `RSK-<NNN>` | `registers/risk-register.md` | Specified | 14 (`RSK-001`..`RSK-014`; 13 open, `RSK-011` closed by DEC-016) |
| Policy rows | `POL-<NNN>` | `registers/policy-register.md` | Specified | 10 (`POL-001`..`POL-010`) |
| Deliverables | `DEL-<NNN>` | `deliverable-manifest.md` | Specified | 26 (`DEL-001`..`DEL-026`) |
| Licences | `LIC-<NNN>` | `release-legal.md` §5.5 | Specified (verification dates pending where noted) | 14 (`LIC-001`..`LIC-014`) |
| Traceability rows | CSV rows | `registers/traceability.csv` | Specified | 156 |
| Controls | `CTRL-<NN>` | `mechanics.md` §2 | Specified | 13 (`CTRL-01`..`CTRL-13`) |
| Mechanics (mechanics list) | `MECH-<NNN>` | `mechanics.md` §9 | Specified | 18 (`MECH-001`..`MECH-018`) |
| Objects (gameplay) | `OBJ-<NNN>` | `mechanics.md` §4 | Specified | 21 (`OBJ-001`..`OBJ-021`) |
| State transitions | `SYS-<NNN>` (+ `SYS-003r`) | `mechanics.md` §3.7 | Specified | 14 (+1 resume alias) |
| Rooms / levels | `LVL-<CC>-<NN>` | `levels.md` | Specified (8 samples full; machine validation `HOLD`) | 24 (`LVL-01-01`..`LVL-04-06`) |
| Chapters | `CH-0N` | `narrative.md` | Specified | 4 (`CH-01`..`CH-04`) |
| Characters | `CH-0N` (cast; same CH prefix as chapters, distinguished by table context; character IDs `CH-01`..`CH-04` are listed separately in narrative.md §2) | `narrative.md` §2 | Specified | 4 |
| Story beats | `STB-<NNN>` | `narrative.md` §3–§4 | Specified | 32 (`STB-001`..`STB-032`) |
| Past / echo sets | `PS-<NN>`, `ES-<NN>` | `levels.md` / `data/rooms/*.json` | Specified | 2 (`PS-01`, `ES-01`) + `PS-04` in LVL-04-06 data (3 total) |
| Tutorial prompts | `TUT-001`..`TUT-011` | `mechanics.md` §6 | Specified | 11 |
| Screens | `SCR-<AREA>-<NN>` | `screens-and-ui.md` §1–§2 | Specified | 18 (`SCR-BOOT-01`, `SCR-MENU-01..03`, `SCR-SYS-01..06`, `SCR-PLAY-01..07`, `SCR-TUT-01`) |
| Reward map rows | `DM-<NNN>` | `reward-map.md` | Specified | 20 (`DM-001`..`DM-020`) |
| Ethics audit rows | `ETH-<NNN>` (+ `EQ-01`..`EQ-21`) | `ethics-audit.md` | Specified (design PASS; build verification `HOLD`) | 34 (`ETH-001`..`ETH-034`) |
| Visual asset IDs | `AST-<AREA>-<NNN>` | `art-assets.md` §6, prompts `asset-engine.md` | Specified | 158 IDs / 160 output files (`AST-ENV-516`, `AST-ENV-534` have `-R` second files) |
| Animations | `ANM-<AREA>-<NNN>` | `animation-audio.md` §2, prompts/impl `asset-engine.md` | Specified | 137 (28 UI + 8 MAP + 31 OBJ + 20 CHAR + 17 VFX + 7 PLAY + 6 TUT + 16 AMB + 4 CAM) |
| SFX | `SFX-<AREA>-<NNN>` (+ `-vN`) | `animation-audio.md` §3.1, prompts `asset-engine.md` | Specified | 60 base IDs / 75 variant outputs |
| Music | `MUS-<NNN>` | `animation-audio.md` §3.2, prompts `asset-engine.md` | Specified | 14 (`MUS-001`..`MUS-014`) |
| Haptics | `HAP-<NNN>` | `animation-audio.md` §3.3 | Specified | 7 (`HAP-001`..`HAP-007`) |
| Analytics events | `ANL-<NNN>` | `analytics-privacy.md` §2 | Specified | 25 (`ANL-001`..`ANL-025`) |
| Systems (technical) | `GAME-*` / `ORG-*` / `ASSETS-01` | `technical-plan.md` §2, `reuse-register.csv` | Specified | 19 (16 `GAME-*` + `ORG-PIPE-01`, `ORG-SKILLS-01`, `ASSETS-01`) |
| Error codes | `ERR-<AREA>-<NNN>` | `technical-plan.md` §2/§6, `analytics-privacy.md` §4 | Specified | 7 (`ERR-ROOM-001..003`, `ERR-SAVE-001..002`, `ERR-AUDIO-001`, `ERR-UI-001`) |
| Test cases | `TC-<AREA>-<NNN>` | `test-notes.md` §1 | Specified (not executed) | 114 (`TC-UI-001..014`, `TC-INP-001..004`, `TC-GP-001..023`, `TC-DAT-001..003`, `TC-TUT-001..004`, `TC-SAV-001..006`, `TC-PRG-001..004`, `TC-PLT-001..004`, `TC-ERR-001`, `TC-ANI-001..008`, `TC-AUD-001..012`, `TC-A11Y-001..015`, `TC-ANL-001..006`, `TC-ETH-001..003`, `TC-PRF-001..006`, `TC-BLD-001`) |
| Placeholders (prototype only) | `TEMP-ASSET-<NNN>` | `test-notes.md` §5 | Planned (must be 0 in release) | 20 (`TEMP-ASSET-001`..`020`) |

Note on `CH-`: the narrative module uses `CH-01..CH-04` for characters and this package also uses `CH-01..CH-04` for chapter codes in `LVL-<CC>-<NN>`. To avoid ambiguity: **cast IDs are written `CH-01` Lux, `CH-02` Mote, `CH-03` Vey, `CH-04` Sera** (narrative §2); **chapter codes are written `CH-01`..`CH-04` only inside room IDs and chapter tables** (`LVL-01-01` belongs to chapter 01). Their numeric values coincide only by accident (CH-01 Lux is not chapter 01); anywhere both could appear, chapters are spelled "Chapter 1..4" or `CH-01 (chapter)`.

## 2. Concrete ID allocations by family

### 2.1 Requirements / assumptions / decisions / questions / risks / policy / licences / deliverables
- `REQ-001`..`REQ-026` — see `registers/requirements.md` (all Specified; status Confirmed at design).
- `ASM-001`..`ASM-015`, `DEC-001`..`DEC-015`, `OQ-001`..`OQ-012`, `RSK-001`..`RSK-014`, `POL-001`..`POL-010`, `LIC-001`..`LIC-014`, `DEL-001`..`DEL-026` — see owning files.

### 2.2 Screens (`SCR-*`, 18)
`SCR-BOOT-01` Splash & Loading · `SCR-MENU-01` Main Menu · `SCR-MENU-02` Journey Map · `SCR-MENU-03` Memory Archive · `SCR-SYS-01` Pause · `SCR-SYS-02` Settings · `SCR-SYS-03` Privacy & Consent · `SCR-SYS-04` Credits & Licences · `SCR-SYS-05` Dialog · `SCR-SYS-06` How to Play · `SCR-PLAY-01` Pre-Room Card · `SCR-PLAY-02` Gameplay Room + HUD · `SCR-PLAY-03` Story Beat Overlay · `SCR-PLAY-04` Room Complete · `SCR-PLAY-05` Hint Popup · `SCR-PLAY-06` Final Decision · `SCR-PLAY-07` Chapter / Epilogue Card · `SCR-TUT-01` Tutorial Coach Overlay.

### 2.3 Rooms (`LVL-*`, 24)
`LVL-01-01` The Sleeping Tower · `LVL-01-02` Two Faces of the Light · `LVL-01-03` The Hanging Lamps · `LVL-01-04` The Bridge That Remembers · `LVL-01-05` Lantern Walk · `LVL-01-06` Three Lamps, One Spark · `LVL-02-01` The Prism Awakens · `LVL-02-02` Colours of the Archive · `LVL-02-03` The Memory Mirror · `LVL-02-04` What the Light Cannot Touch · `LVL-02-05` The Quiet Gallery · `LVL-02-06` The Archivist's Door · `LVL-03-01` Gates of Amber · `LVL-03-02` Resonant Hall · `LVL-03-03` The Veil Garden · `LVL-03-04` The Clockwork Choir · `LVL-03-05` Echoes at Rest · `LVL-03-06` The Unmaker's Mark · `LVL-04-01` Tuned Hearts · `LVL-04-02` The Mirror Garden · `LVL-04-03` The Broken Crown · `LVL-04-04` The Last Quiet Hall · `LVL-04-05` The Weight of the Heart · `LVL-04-06` The Heart of Light.

### 2.4 Cast & story beats
Cast: `CH-01` Lux · `CH-02` Mote · `CH-03` Vey · `CH-04` Sera.
Story beats `STB-001`..`STB-032` as listed in `narrative.md` §3–§4 (001–009 Chapter 1 incl. opening/closing; 010–016 Chapter 2; 017–023 Chapter 3; 024–030 Chapter 4 + final decision; 031–032 epilogues).

### 2.5 Reward map (`DM-*`, 20)
`DM-001` manipulation tick · `DM-002` rail mirror snap · `DM-003` prism split · `DM-004` receiver activates · `DM-005` receiver releases · `DM-006` shade seal opens · `DM-007` spectral gate deflect nudge · `DM-008` memory anchor ignites · `DM-009` goal met exit unlocks · `DM-010` room solved payoff · `DM-011` new memory archived · `DM-012` archive replay · `DM-013` undo · `DM-014` reset · `DM-015` safe-revert comfort · `DM-016` hint tier advance · `DM-017` chapter complete milestone · `DM-018` final decision confirmed/epilogue · `DM-019` finale resonance · `DM-020` Mote auto-assist pulse.

### 2.6 Ethics audit (`ETH-*`, 34)
`ETH-001`..`ETH-034` listed in `ethics-audit.md` §1–§2; every `EQ-01`..`EQ-21` covered; all PASS (design).

### 2.7 Analytics (`ANL-*`, 25)
`ANL-001` app_open · `ANL-002` first_open · `ANL-003` session_start · `ANL-004` session_end · `ANL-005` tutorial_step · `ANL-006` tutorial_complete · `ANL-007` room_start · `ANL-008` room_complete · `ANL-009` room_quit · `ANL-010` hint_used · `ANL-011` undo_used · `ANL-012` reset_used · `ANL-013` memory_discovered · `ANL-014` chapter_start · `ANL-015` chapter_complete · `ANL-016` final_choice_made · `ANL-017` epilogue_complete · `ANL-018` setting_changed · `ANL-019` consent_changed · `ANL-020` error_logged · `ANL-021` save_failed · `ANL-022` auto_hint_pulse_shown · `ANL-023` archive_viewed · `ANL-024` story_skipped · `ANL-025` story_completed.

### 2.8 Systems / components (`GAME-*`, `ORG-*`, `ASSETS-01`)
`GAME-BEAM-01` beam solver · `GAME-ROOM-01` room loader/validator · `GAME-SOLVER-01` solver + hint generator · `GAME-SESSION-01` room session state machine · `GAME-INPUT-01` input intents · `GAME-SAVE-01` save service · `GAME-PROGRESS-01` progress/archive service · `GAME-UI-01` UI screen stack · `GAME-CAM-01` camera rig · `GAME-AUDIO-01` audio manager · `GAME-VFX-01` VFX/beam renderer · `GAME-ANALYTICS-01` analytics wrapper · `GAME-CONSENT-01` consent service · `GAME-TUTORIAL-01` tutorial + hint service · `GAME-LOCALIZATION-01` string table · `GAME-TESTS-01` test harness · `ORG-PIPE-01` unity-publishing-pipeline · `ORG-SKILLS-01` game-dev-unity-skills · `ASSETS-01` asset library.

### 2.9 Error codes (`ERR-*`, 7)
`ERR-ROOM-001` room data failed validation · `ERR-ROOM-002` room scene load timeout · `ERR-ROOM-003` mechanism settle non-convergence · `ERR-SAVE-001` atomic replace failed · `ERR-SAVE-002` backup restore used · `ERR-AUDIO-001` clip missing · `ERR-UI-001` navigation target missing.

### 2.10 Assets, animations, sounds (large families)
Every individual ID resolves in its owning file and appears with its prompt/implementation row in `asset-engine.md` (coverage audit PASS, zero missing):
- **Assets (`AST-*`, 158 IDs / 160 files):** UI `AST-UI-001, 002, 010–013, 014–017, 018–021, 022, 023, 024–026, 030–035, 040–059, 060–063, 070–071, 080–083` (53); MAP `AST-MAP-001..009` (9); CHAR `AST-CHAR-001..004` (4); ENV `AST-ENV-101–105, 201–205, 301–305, 401–405, 501, 511–516, 521, 531–534` (32 IDs / 34 files incl. `AST-ENV-516-R`, `AST-ENV-534-R`); OBJ `AST-OBJ-001–017, 019–037` (36; no 018); VFX `AST-VFX-001..018` (18); STORE generated `AST-STORE-001..004` (4) + captured sources `AST-STORE-011..016`; FONT `AST-FONT-001/002` (source-only). Owning register: `art-assets.md` §6.
- **Animations (`ANM-*`, 137):** UI `ANM-UI-001–007, 010–030` (28); MAP `ANM-MAP-001..008` (8); OBJ `ANM-OBJ-001..031` (31); CHAR `ANM-CHAR-001–009, 011–015, 021–023, 031–033` (20, frame-based); VFX `ANM-VFX-001..017` (17); PLAY `ANM-PLAY-001..007` (7); TUT `ANM-TUT-001..006` (6); AMB `ANM-AMB-101–104, 201–204, 301–304, 401–404` (16); CAM `ANM-CAM-001..004` (4). Owning tables: `animation-audio.md` §2.
- **SFX (60 base IDs / 75 outputs):** UI `SFX-UI-001–012` (variants: 001 v1–v3, 011 v1–v2 → 15 outputs); MAP `SFX-MAP-001..003`; OBJ `SFX-OBJ-001–021` (variants: 001 v1–v3, 002/003/004/017/018/019 v1–v2 → 29 outputs); CHAR `SFX-CHAR-001–011` (variants: 001 v1–v4, 005 v1–v2 → 15 outputs); VFX `SFX-VFX-001–011`; TUT `SFX-TUT-001–002`. Owning table: `animation-audio.md` §3.1.
- **Music (`MUS-*`, 14):** `MUS-001..014` (`animation-audio.md` §3.2).
- **Haptics (`HAP-*`, 7):** `HAP-001..007` (`animation-audio.md` §3.3).
- **Tutorial prompts (`TUT-*`, 11):** `TUT-001`..`TUT-011` (`mechanics.md` §6).
- **Test cases (`TC-*`, 114):** enumerated with explicit IDs in `test-notes.md` §1 (all Specified, none executed yet).
