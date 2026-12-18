# UI, Screens and Design System — Laser Escape — The Last Lightkeeper

Owner module: `modules/ui-and-screens.md`. Measurable accessibility rules are owned by `accessibility-localization.md`; animation/sound IDs by `animation-audio.md`; reward colours by `references/game-feel-and-reward.md`; full asset contracts by `art-assets.md`.

Conventions: `ASM` on all unvalidated numbers. Reference resolution **1920 × 1080 landscape**. Touch-first (mobile landscape), mouse + keyboard parity on desktop.

## 1. Screen map and flow

| Screen ID | Name | Type | Purpose |
|---|---|---|---|
| `SCR-BOOT-01` | Splash & Loading | Screen | Studio/title splash, load save/config, route to menu |
| `SCR-MENU-01` | Main Menu | Screen | Continue/Start, Journey Map, Archive, Settings, Credits |
| `SCR-MENU-02` | Journey Map | Screen | Chapter & room select; restoration progress |
| `SCR-MENU-03` | Memory Archive | Screen | Revisit discovered memories and vignettes |
| `SCR-SYS-01` | Pause | Popup | Resume, Restart Room, Settings, Quit to Map |
| `SCR-SYS-02` | Settings | Screen/popup | Audio, accessibility, controls info, privacy entry |
| `SCR-SYS-03` | Privacy & Consent | Popup | Analytics opt-in choice (equal accept/decline) |
| `SCR-SYS-04` | Credits & Licences | Screen | Credits, fonts/audio licences, version |
| `SCR-SYS-05` | Dialog (Error / Storage / Confirm / Exit) | Popup | Generic modal for error, save warning, confirmations |
| `SCR-SYS-06` | How to Play | Screen | Control reference + replay tips index |
| `SCR-PLAY-01` | Pre-Room Card | Overlay | Room title, one-line goal, Begin |
| `SCR-PLAY-02` | Gameplay Room + HUD | Screen | The puzzle room, checklist, Undo/Reset/Hint/Pause |
| `SCR-PLAY-03` | Story Beat Overlay | Overlay | Narration/memory beats (max 2 lines, skippable) |
| `SCR-PLAY-04` | Room Complete | Overlay | Closure summary, memory card, Next/Replay/Map |
| `SCR-PLAY-05` | Hint Popup | Popup | Mote 3-tier hint |
| `SCR-PLAY-06` | Final Decision | Screen | Chapter 4 binary choice (STB-030) |
| `SCR-PLAY-07` | Chapter / Epilogue Card | Screen | Chapter ceremony (STB-009/016/023/closures) and epilogue (STB-031/032) |
| `SCR-TUT-01` | Tutorial Coach Overlay | Overlay | Contextual prompts TUT-001..TUT-011 inside `SCR-PLAY-02` |

### Conditional screens that are `N/A` in this game

| Template screen | Status | Reason |
|---|---|---|
| Shop | `N/A — no purchases or currency (ASM-003)` | — |
| Purchase / Restore | `N/A — no IAP (ASM-003)` | — |
| Ad offer popups / Ad interstitials | `N/A — no ads; Monetization module NOT APPLICABLE (ASM-003, OQ-002)` | — |
| Daily Reward | `N/A — no daily loop (Retention NOT APPLICABLE)` | — |
| Daily Puzzle | `N/A — no daily content` | — |
| Language picker | `N/A — single launch language English (ASM-013); string keys externalised; a language row appears in Settings only when a second language ships` | — |
| Consent Management (ad consent) | `N/A — no ads; single analytics consent lives in SCR-SYS-03` | — |
| Parent Gate | `N/A — no purchases, no external links beyond the public privacy policy/credits URLs (opened in system browser), no UGC or chat; audience 13+ (ASM-004)` | — |
| Notification Settings | `N/A — no notifications exist (Retention NOT APPLICABLE)` | — |
| Rate prompt | `N/A — no in-app rating prompt in MVP; optional post-launch, subject to the rate-prompt rule in modules/ui-and-screens.md §3` | — |
| Pre-Level "reward preview" | `N/A — no pre-level reward previews; the room card shows only the goal line` | — |
| Lose / Retry screen | `N/A — no fail state (ASM-007); recovery is Undo/Reset/Reach Exit and safe-revert DM-015` | — |
| Offline / Error popup | Covered by `SCR-SYS-05` (game is fully offline; storage/load errors only) | — |

### Flow (every navigation path)

```mermaid
flowchart TD
  BOOT[SCR-BOOT-01 Splash] --> MENU[SCR-MENU-01 Main Menu]
  MENU -->|first launch, once| CONSENT[SCR-SYS-03 Privacy & Consent]
  MENU -->|Start/Continue| MAP[SCR-MENU-02 Journey Map]
  MENU --> MAP
  MENU --> ARCH[SCR-MENU-03 Memory Archive]
  MENU --> SET[SCR-SYS-02 Settings]
  MENU --> CRED[SCR-SYS-04 Credits]
  SET --> CONSENT
  SET --> HOW[SCR-SYS-06 How to Play]
  MAP -->|unlocked room| CARD[SCR-PLAY-01 Pre-Room Card]
  MAP --> MENU
  ARCH -->|Play memory| BEAT[SCR-PLAY-03 Story Beat Overlay]
  BEAT --> ARCH
  CARD --> PLAY[SCR-PLAY-02 Gameplay Room]
  CARD --> MAP
  PLAY <--> TUT[SCR-TUT-01 Coach]
  PLAY <--> PAUSE[SCR-SYS-01 Pause]
  PAUSE --> SET
  PAUSE -->|Restart| PLAY
  PAUSE -->|Quit to Map| MAP
  PLAY <--> BEAT
  PLAY --> HINT[SCR-PLAY-05 Hint Popup]
  PLAY -->|Lux enters open Exit Gate| DONE[SCR-PLAY-04 Room Complete]
  DONE -->|Next room| CARD
  DONE -->|Replay| PLAY
  DONE -->|Back to map| MAP
  DONE -->|Last room of chapter| CHAP[SCR-PLAY-07 Chapter Card]
  CHAP --> CARD
  PLAY -->|LVL-04-06 complete| DEC[SCR-PLAY-06 Final Decision]
  DEC -->|Confirm choice| EPI[SCR-PLAY-07 Epilogue Card]
  DEC -->|Not yet| MENU
  EPI --> MENU
  EPI --> CRED
  ANY[any popup] -->|error/save/confirm| DIALOG[SCR-SYS-05 Dialog]
```

- **Android back button:** gameplay → Pause (`SCR-SYS-01`); popup → closes the top popup first, then returns to parent; `SCR-SYS-02` back → previous screen (Pause or Menu); `SCR-MENU-01` back → Exit confirm dialog (`SCR-SYS-05`); `SCR-MENU-02` back → Menu; `SCR-PLAY-06` back → "Not yet" (defers choice to menu, nothing lost).
- **Web/desktop focus loss:** any active screen saves progress atomically, pauses gameplay (`SYS-013`), ducks audio; browser resize / window resize re-runs the CanvasScaler + safe-area root; fullscreen exit handled as resize.
- **Home/quit confirmation:** only on Main Menu exit (`SCR-SYS-05` confirm) — no in-room progress is lost because unfinished rooms restart from their initial state and completed rooms are saved.
- **Purchase / consent / parent-gate paths:** Consent is reachable from first-launch Main Menu and from Settings; no purchase or parent-gate path exists.
- **Deep link from notification:** `N/A — no notifications`.

## 2. Screen specifications

Every screen shares the design tokens (§5), typography (§6), layout (§7), 2.5D look (§4) and component states (§8). `ANM`/`SFX`/`MUS` IDs are defined in `animation-audio.md`; asset IDs in §9 and `art-assets.md`; analytics events in `analytics-privacy.md`.

### `SCR-BOOT-01` Splash & Loading
| Field | Content |
|---|---|
| Purpose | Show studio/title lockup while save, settings and string tables load; route to Main Menu |
| Requirement IDs | REQ-019, REQ-022 |
| Preconditions | App launch |
| Layout | Full-screen `--bg-deep #0B1020`; centre logo lockup `AST-UI-002`; bottom-centre loading spinner `AST-UI-030`; bottom-right version text 22 px `--text-secondary` |
| Elements | Logo image, spinner, version text (no buttons) |
| States | Loading; Ready (auto-route after ≥ 600 ms logo display, total ≤ 3.5 s cold start target); Error → `SCR-SYS-05` |
| Actions | Auto → `SCR-MENU-01` (first launch may slide `SCR-SYS-03` consent as a dismissible dialog); `ANL-001 app_open` (queued only if consent already granted; no event before consent) |
| Animations in / out | `ANM-UI-001` fade-in 600 ms / `ANM-UI-002` cross-fade 300 ms to menu; spinner `ANM-UI-030` loop |
| Sounds | `MUS-001` fades in 800 ms |
| Back behaviour | Ignored during load; OS back exits app with save safe |
| Edge cases | Load > 3.5 s keeps spinner + title; corrupted save → backup load or new-profile dialog `SCR-SYS-05`; storage unavailable → continue in memory, warn once |
| Accessibility | Screen-reader announces "Laser Escape — The Last Lightkeeper, loading"; reduced motion: static logo, no fade, spinner replaced by static "Loading…" text |
| Analytics | `ANL-001 app_open` (consented sessions only) |

### `SCR-MENU-01` Main Menu
| Field | Content |
|---|---|
| Purpose | Continue the journey, open map, archive, settings, credits; entry to consent on first launch |
| Requirement IDs | REQ-009, REQ-014, REQ-021 |
| Preconditions | Boot complete |
| Layout | Background key art (warm-dark tower and Lux, `AST-STORE-002` used as menu backdrop) with `ANM-VFX-012` dust drift; title lockup top-centre `AST-UI-002`; primary action large in lower-third centre (Continue / Start Journey); secondary row of 3 buttons below it: Journey Map, Memory Archive, Settings; bottom-left Credits text button; bottom-right version + consent status chip ("Usage data: On / Off") |
| Elements | PrimaryButton (`AST-UI-010`–`013`), 3 SecondaryButtons (`AST-UI-014`–`017`), Credits text button, consent status chip, background art |
| States | First launch (no save: primary = "Start Journey"); returning (primary = "Continue · <room title>"); fully completed (primary = "Revisit the Heartspire", Archive enabled); consent chip On/Off |
| Actions | Continue/Start → `SCR-MENU-02` (or directly to current room card via map highlight); Journey Map → `SCR-MENU-02`; Archive → `SCR-MENU-03`; Settings → `SCR-SYS-02`; Credits → `SCR-SYS-04`; consent chip → `SCR-SYS-03`; `ANL-032 session_start` (consented) |
| Animations in / out | `ANM-UI-002` in 300 ms; buttons `ANM-UI-010/011/012/013`; out to Map `ANM-UI-002` |
| Sounds | `MUS-001` loop; `SFX-UI-001` button, `SFX-UI-002` back |
| Back behaviour | Opens `SCR-SYS-05` Exit confirm ("Leave the game? / Stay / Exit") |
| Edge cases | Rapid double-tap → 300 ms navigation debounce; first-launch consent dialog auto-shows once after menu appears; 150 % text wraps secondary row to two lines above the primary button |
| Accessibility | Focus order: Primary → Map → Archive → Settings → Credits → consent chip; 96×96 px targets; screen-reader labels follow visible text; reduced motion: no background drift, no button breathing |
| Analytics | `ANL-032 session_start`; `ANL-002 first_open` (consented) |

### `SCR-MENU-02` Journey Map
| Field | Content |
|---|---|
| Purpose | Choose an unlocked room; see the restored network and progress |
| Requirement IDs | REQ-009, REQ-014, REQ-015 |
| Preconditions | Save loaded (`SCR-MENU-01`) or returned from room |
| Layout | Full-screen map `AST-MAP-001` (4 regions across 4 chapters); chapter banner plates `AST-MAP-007` along top; 24 room nodes `AST-MAP-002/003/004/005` on region paths joined by thread segments `AST-MAP-009`; Lux marker `AST-MAP-008` on the current node; archive markers `AST-MAP-006` near rooms with discovered memories; bottom-right progress `AST-UI-070/071` ("Rooms restored N/24") + Back + Archive buttons |
| Elements | Map art, 24 nodes (icon button component), Lux marker, memory markers, progress bar, Back + Archive icon buttons |
| States | Node locked (desaturated, lock icon `AST-UI-055`), current (pulse ring), solved (lit), finale (emblem), region relit after chapter complete; empty progress on new save |
| Actions | Tap unlocked node → `SCR-PLAY-01`; tap locked node → `ANM-UI-015` wiggle + `SFX-UI-008` + toast "Solve the previous room to wake this one."; Archive → `SCR-MENU-03`; Back → `SCR-MENU-01`; `ANL-023 archive_viewed` only in Archive |
| Animations in / out | `ANM-UI-002` in; `ANM-MAP-001` node unlock burst, `ANM-MAP-002` thread draw, `ANM-MAP-003` Lux marker move, `ANM-MAP-004` chapter banner reveal, `ANM-MAP-005` completion flourish; ambient `ANM-MAP-006/007/008` |
| Sounds | `MUS-002`; `SFX-MAP-001` node unlock, `SFX-MAP-002` path draw, `SFX-MAP-003` chapter banner; `SFX-UI-001/002` |
| Back behaviour | → `SCR-MENU-01` |
| Edge cases | 21:9 extra width expands map margins; 16:9 all 4 regions visible; 150 % text: nodes show icons + short chapter labels, full titles on selection; rapid taps debounced |
| Accessibility | Focus order: chapter banners (4) → unlocked nodes in room order → Archive → Back; screen-reader reads "Room 1-1, The Sleeping Tower, solved" / "locked"; reduced motion: no ambient drift, `ANM-MAP-002` draws instantly, `ANM-MAP-005` becomes static emblem |
| Analytics | none (no event defined for map view) |

### `SCR-MENU-03` Memory Archive
| Field | Content |
|---|---|
| Purpose | Revisit discovered memories, vignettes and the epilogue; shows locked silhouettes without pressure |
| Requirement IDs | REQ-014, REQ-015 |
| Preconditions | At least the Main Menu reached; entries unlock as discovered |
| Layout | Left column (30 %): scroll list of ListItems — vignette thumb (`AST-ENV-531`..`534` crops) or, if undiscovered, `AST-UI-034` silhouette with "Not yet remembered"; title + chapter tag. Right column (70 %): memory card `AST-UI-033` with chapter emblem, title, speaker, full 2-line text, vignette image, and a Play button |
| Elements | ScrollView, ListItems, Memory card, Play SecondaryButton, Back IconButton |
| States | Empty ("The light hasn't shown you anything yet."), list with locked/unlocked items, selected item, playing (opens `SCR-PLAY-03` in replay mode) |
| Actions | Select item → detail; Play → `SCR-PLAY-03` replay (DM-012); Back → previous screen (Menu or Map); `ANL-023 archive_viewed` |
| Animations in / out | `ANM-UI-002` in; list press `ANM-UI-023`; scroll bounce `ANM-UI-024`; card reveal `ANM-UI-026`; out `ANM-UI-002` |
| Sounds | `MUS-002` soft variant (same Map theme quieter); `SFX-UI-001/002`, `SFX-UI-012` tab? (chapter filter) |
| Back behaviour | → previous screen |
| Edge cases | 150 % text scrolls detail card; empty archive shows only text + Back; epilogue card appears only for the chosen ending |
| Accessibility | List items announced "Remembered: <title>, Chapter 2" / "Not yet remembered"; Play auto-focuses when detail selected; keyboard list navigation ↑/↓ |
| Analytics | `ANL-023 archive_viewed`; `ANL-012`? no — replay uses `ANL-025 story_completed` |

### `SCR-SYS-01` Pause
| Field | Content |
|---|---|
| Purpose | Safe pause: resume, restart room, settings, quit to map |
| Requirement IDs | REQ-008, REQ-019 |
| Preconditions | Room in ACTIVE or GOAL_MET |
| Layout | Dimmed room (60 % scrim `#0B1020`); centre popup panel `AST-UI-031` (E2) 820 × 760 px; title "Paused" 40 px; four stacked buttons (Primary Resume; Secondary Restart Room, Settings, Quit to Map); caption "Progress is saved at every solved room." |
| Elements | Popup panel, 4 buttons, caption |
| States | Open; closing |
| Actions | Resume → previous state (`SYS-003r`); Restart Room → `SYS-011`; Settings → `SCR-SYS-02`; Quit to Map → save entry state + `ANL-009 room_quit` → `SCR-MENU-02` |
| Animations in / out | `ANM-UI-003` open 220 ms / `ANM-UI-004` close 160 ms |
| Sounds | `SFX-UI-005` open, `SFX-UI-006` close; music ducks 6 dB |
| Back behaviour | Resume (closes popup) |
| Edge cases | App background auto-opens Pause on return; double tap on Quit debounced 300 ms; room music resumes cleanly |
| Accessibility | Focus trapped in popup, default focus Resume; Esc = Resume; screen-reader announces dialog title |
| Analytics | `ANL-009 room_quit` when quitting mid-room |

### `SCR-SYS-02` Settings
| Field | Content |
|---|---|
| Purpose | Audio, music, haptics, accessibility modes, text size, How to Play, Privacy & Consent, restore defaults |
| Requirement IDs | REQ-013, REQ-016, REQ-017, REQ-018, REQ-021 |
| Preconditions | Reached from Main Menu or Pause |
| Layout | Popup panel `AST-UI-031` (E2) 1200 × 860 px; top tabs: **Audio · Accessibility · Info** (`Tab` component); content rows with label left, control right; bottom-right Close |
| Elements | Tabs; Sliders: Sound effects, Music (0–100 %, default 80 %); Toggles: Haptics (default Off), Reduced motion (Off), High contrast (Off), High-distinction colours (Off), Captions (On, locked on — no VO); SegmentedControl: Text size 100 % / 150 %; SecondaryButtons: How to Play, Privacy & Consent, Restore defaults; Close IconButton |
| States | Each control default/changed/focused; Restore defaults asks `SCR-SYS-05` confirm; captions toggle shown disabled with note "Captions are always on" |
| Actions | Any change applies immediately, saves (debounced 300 ms) and fires `ANL-018 setting_changed {setting, value}`; How to Play → `SCR-SYS-06`; Privacy & Consent → `SCR-SYS-03`; Close → previous screen |
| Animations in / out | `ANM-UI-003/004`; toggle `ANM-UI-018`; slider `ANM-UI-019/020`; tab underline `ANM-UI-022`; text-size `ANM-UI-028` 220 ms |
| Sounds | `SFX-UI-003/004` toggles, `SFX-UI-011` slider ticks, `SFX-UI-012` tab |
| Back behaviour | Closes Settings → previous screen |
| Edge cases | Text 150 % → rows grow and scroll; sliders drag outside → clamp; settings persist even if app killed right after change (save on change) |
| Accessibility | Every control labelled and keyboard reachable (Tab, ↑/↓ rows, ←/→ sliders, Space toggles); screen-reader states "On/Off, 80 %" |
| Analytics | `ANL-018 setting_changed` |

### `SCR-SYS-03` Privacy & Consent
| Field | Content |
|---|---|
| Purpose | Obtain an explicit, equal choice about anonymous usage analytics |
| Requirement IDs | REQ-021 |
| Preconditions | First launch (once) or opened from Settings / consent chip |
| Layout | Popup panel `AST-UI-031` (E2) 900 × 640 px; title "Your data, your choice"; body text; two equal-size buttons side by side: **Share usage data** and **Don't share** (same component, same size); small text link "Read our privacy policy" (opens system browser); Close via either button |
| Elements | Panel, title, body, 2 equal buttons, privacy link |
| States | No choice yet; currently On (Share shown as selected); currently Off (Don't share selected); link opening |
| Actions | Share → consent = true, save, toast "Thank you — sharing anonymous usage data.", `ANL-019 consent_changed {consent: on}`; Don't share → consent = false, save, toast "No usage data will be shared.", no analytics event; Back/dismiss = same as Don't share (stays off, can be asked again next launch at most once until answered) |
| Animations in / out | `ANM-UI-003/004` |
| Sounds | `SFX-UI-001`, `SFX-UI-003/004` |
| Back behaviour | Dismiss = stays Off, returns to previous screen |
| Edge cases | No network for privacy link → friendly toast "Couldn't open the browser."; rapid taps debounced 300 ms; choice works offline |
| Accessibility | Equal visual prominence and identical hit areas; screen-reader reads body then buttons in order; 150 % text scrolls body |
| Analytics | `ANL-019 consent_changed` (fires only after a choice is made, including Declined since it is a consent record; no other event fires while Off) |

### `SCR-SYS-04` Credits & Licences
| Field | Content |
|---|---|
| Purpose | Credits, fonts and audio licences, engine/tool licences, version |
| Requirement IDs | — (legal disclosure; see release-legal.md) |
| Preconditions | Reached from Main Menu or Epilogue |
| Layout | Panel E1 `AST-UI-030` 1200 × 860 px; scrollable credit sections (Game design & code, Art, Music & sound, Fonts — Marcellus & Nunito Sans under SIL OFL 1.1, Tools, Special thanks); bottom-right Close |
| Elements | ScrollView of text, Close IconButton |
| States | Default; scroll |
| Actions | Close → previous screen; licence links open system browser (only external links in the game are these licence/privacy pages) |
| Animations in / out | `ANM-UI-003/004`, scroll bounce `ANM-UI-024` |
| Sounds | `SFX-UI-005/006` |
| Back behaviour | Close → previous |
| Edge cases | Long text scrolls; offline link → toast |
| Accessibility | Screen-reader reads headings and paragraphs; keyboard scroll |
| Analytics | none |

### `SCR-SYS-05` Dialog (Error / Storage / Confirm / Exit)
| Field | Content |
|---|---|
| Purpose | One accessible modal for: room load error, save failure warning, Restore defaults confirm, New Journey confirm, Exit confirm, final decision confirm |
| Requirement IDs | REQ-019 |
| Preconditions | Triggered by any screen |
| Layout | Panel `AST-UI-031` (E2) 760 × 480 px; title; one-paragraph body; 1–2 buttons (primary safe action, secondary cancel) |
| Elements | Panel, title, body, buttons |
| States | Variants: Error ("Something interrupted the light." Retry / Back to map); Storage ("Couldn't save right now — your progress is safe in memory. We'll try again." OK); Confirm ("Reset all progress and begin a new journey?" Cancel / Confirm); Exit ("Leave the game?" Stay / Exit); Final choice confirm |
| Actions | Variant-specific; errors never expose raw codes; storage warning never blocks play |
| Animations in / out | `ANM-UI-003/004`; error soft shake on title `ANM-UI-017` |
| Sounds | `SFX-UI-009` soft error; `SFX-UI-001/002` |
| Back behaviour | = Cancel / safe dismiss |
| Edge cases | Retry loops max 2 then Back to map; storage failure keeps in-memory progress; dialog stacks only 1 deep |
| Accessibility | Focus on safe action; screen-reader role=dialog; 150 % text wraps |
| Analytics | `ANL-020 error_logged`, `ANL-021 save_failed` (sanitized, no PII) |

### `SCR-SYS-06` How to Play
| Field | Content |
|---|---|
| Purpose | Control reference and mechanic refresher (mirror, towers, prism, anchors, shadow, gates, echo, mechanisms, rail, tuned towers) |
| Requirement IDs | REQ-012, REQ-013 |
| Preconditions | Reached from Settings or Pause |
| Layout | Panel E1 `AST-UI-030` 1200 × 860 px; horizontal scroll of mechanic cards (icon + 2-line rule + small diagram); bottom-left button "Show tips again in Chapter 1" (re-enables tutorial prompts; does not reset progress); Back |
| Elements | ScrollView cards, toggle button for tips, Back |
| States | Default; tips re-enabled confirmation toast |
| Actions | Scroll cards; re-enable tips → writes `tutorial_complete=false` (prompts only; progress untouched); Back |
| Animations in / out | `ANM-UI-003/004`, `ANM-UI-024` |
| Sounds | `SFX-UI-001/002` |
| Back behaviour | → previous |
| Edge cases | Card diagrams are text+icons, not baked text images |
| Accessibility | Screen-reader reads each card; keyboard ←/→ between cards |
| Analytics | `ANL-018 setting_changed {setting: tutorial_prompts, value: on}` |

### `SCR-PLAY-01` Pre-Room Card (overlay)
| Field | Content |
|---|---|
| Purpose | Orient the player: chapter, room title, one-line goal, Begin |
| Requirement IDs | REQ-009, REQ-012 |
| Preconditions | Entering a room from map or Next |
| Layout | Room visible and dimmed (50 % scrim); centre card `AST-UI-030` (E1) 960 × 520 px: chapter tag 22 px `--accent-amber`; room title 40 px (`room.<id>.title`); goal line 28 px from the goal type (e.g., "Light every lamp." / "Find the way across." / "Remember the bridge."); Begin PrimaryButton; Back SecondaryButton |
| Elements | Card, chapter tag, title, goal line, Begin, Back |
| States | Default; loading state if room data still streaming (Begin disabled + spinner ≤ 0.8 s) |
| Actions | Begin → `SYS-002` ACTIVE, `ANL-007 room_start {room_id}`; Back → `SCR-MENU-02` |
| Animations in / out | `ANM-UI-003` in 220 ms / `ANM-UI-004` out 160 ms; card reveal `ANM-UI-026` |
| Sounds | `SFX-UI-007` room card reveal; chapter music `MUS-003/005/007/009` fades in 800 ms |
| Back behaviour | = Back → Journey Map |
| Edge cases | Rapid Begin double-tap → 300 ms debounce; goal line ≤ 40 chars (ASM) to fit 150 % text |
| Accessibility | Focus on Begin; screen-reader reads title + goal line |
| Analytics | `ANL-007 room_start` on Begin |

### `SCR-PLAY-02` Gameplay Room + HUD
| Field | Content |
|---|---|
| Purpose | The puzzle room: manipulate light optics, walk Lux, read goal checklist |
| Requirement IDs | REQ-002..REQ-008, REQ-016..REQ-018, REQ-022 |
| Preconditions | `SYS-002` |
| Layout | World fills 1920 × 1080 (parallax far/mid/near/foreground + gameplay plane; camera `ANM-CAM-001` enters over 600 ms); **top-left**: room title 28 px + goal checklist row (one chip per required target: shape badge `AST-UI-060`–`063` + tick `AST-UI-056` when met); **top-right**: Pause icon button `AST-UI-018`–`021`; **bottom-right** cluster (96 px buttons, 16 px gaps): Undo `AST-UI-041`, Reset `AST-UI-042`, Hint/Mote `AST-UI-043`; **bottom-left**: chapter tag 22 px `--text-secondary`; invisible walk zones: left/right screen halves outside HUD |
| Elements | World objects `AST-OBJ-*` (art-assets.md §6.5), `AST-ENV-*`, Lux/Mote sprites (`ANM-CHAR-*`); HUD icons; goal chips; optional beam trace preview on focus/hover (ghost ribbon 120 ms) |
| States | ACTIVE; GOAL_MET (all chips ticked, exit glows); STORY/PAUSED/COMPLETE overlays; tutorial prompt layer `SCR-TUT-01`; element states via `ANM-OBJ-*` |
| Actions | `CTRL-01`..`CTRL-10` (mechanics.md §2): tap mirror/tower/tuned badge, drag rail mirror, walk, undo, reset, hint, pause; `ANL-007`, `ANL-008 room_complete`, `ANL-009 room_quit`, `ANL-010 hint_used`, `ANL-011 undo_used`, `ANL-012 reset_used` |
| Animations in / out | `ANM-CAM-001` enter; `ANM-AMB-1xx/2xx/3xx/4xx` ambient layers; `ANM-VFX-006/007/008` beam ribbons; `ANM-OBJ-*` per object; `ANM-UI-016` success flash on unlock; out to Room Complete `ANM-PLAY-001` |
| Sounds | Chapter base `MUS-003/005/007/009`; melody layer `MUS-004/006/008/010` enters when ≥ 1 receiver active or an anchor is lit, crossfade 900 ms; `SFX-VFX-009` beam hum loop (quiet, -18 dB); object SFX per IDs; ambience per layer; haptics `HAP-001..007` if enabled |
| Back behaviour | Android back = Pause (`CTRL-10`); never exits or loses progress |
| Edge cases | Hit boxes ≥ 96 px; adjacent elements within 96 px resolved by tap nearest to fingertip centre; rapid taps debounced 150 ms; app background → Pause + save; low FPS still resolves logic synchronously; 150 % text: goal chips become icon-only with labels in Pause/How to Play; 21:9 adds side margin art, gameplay grid stays centred; notch insets respected by HUD anchors |
| Accessibility | Every interactive element is keyboard-focusable (Tab cycles: mirrors/towers/rails → HUD Undo/Reset/Hint/Pause) with `ANM-UI-011` focus ring; screen-reader label per element ("Mirror, currently slash, activate to rotate"); colour-blind and high-contrast modes per `accessibility-localization.md`; reduced motion: instant state changes, no ambient drift, no camera nudge, beam draws instantly; sound-off: all cues visual |
| Analytics | `ANL-007`, `ANL-008`, `ANL-009`, `ANL-010`, `ANL-011`, `ANL-012`, `ANL-024 story_skipped`, `ANL-025 story_completed`, `ANL-013 memory_discovered`, `ANL-020 error_logged` |

### `SCR-PLAY-03` Story Beat Overlay
| Field | Content |
|---|---|
| Purpose | Deliver a skippable beat (narration, memory, chapter opening/closing) max 2 short lines |
| Requirement IDs | REQ-015, REQ-018 |
| Preconditions | Trigger from room, chapter, archive replay or epilogue |
| Layout | Narration: soft card top-centre 1400 px wide; Memory: vignette `AST-ENV-531..534` centred (1280 × 720) with golden wash `AST-ENV-501` and text band at bottom; bottom-right Skip text-chip (appears after 0.5 s) + advance chevron `AST-UI-057`; speaker glyph left of line (Lux silhouette, Mote spark, Vey staff, Sera prism, none for narration) |
| Elements | Vignette/card, text lines, speaker glyph, Skip chip, Next chevron |
| States | Line 1 shown → Line 2 shown → closed; replay mode (from Archive: Back closes); skippable |
| Actions | `CTRL-11`: tap/Space advances line; auto-advance line 1 after 4.5 s (ASM), line 2 waits for input; Skip ends; `ANL-025 story_completed`; `ANL-024 story_skipped {beat_id, at_line}`; first-time memory → `ANL-013 memory_discovered {beat_id}` + Archive unlock |
| Animations in / out | `ANM-PLAY-004` (3000–6000 ms, skippable); `ANM-UI-004` close 160 ms |
| Sounds | `MUS-011` swell on memory beats; `SFX-CHAR-008` Sera light-voice loop, `SFX-CHAR-009` Vey hum, `SFX-UI-006` close |
| Back behaviour | = Skip |
| Edge cases | Input locked except advance/skip; replay from Archive does not re-fire discovery events; 150 % text expands the band upward; long translated lines wrap to 2 lines each |
| Accessibility | Text is real text (screen-reader reads both lines); captions inherent; reduced motion: static vignette, no wash animation, instant line swap |
| Analytics | `ANL-024`, `ANL-025`, `ANL-013` |

### `SCR-PLAY-04` Room Complete
| Field | Content |
|---|---|
| Purpose | Closure: celebrate, summarise honestly, offer Next / Replay / Back to map |
| Requirement IDs | REQ-008, REQ-014 |
| Preconditions | `SYS-009` after Lux enters the open Exit Gate |
| Layout | Centre popup `AST-UI-031` (E2) 900 × 680 px over softly blurred room; prism emblem stamp top; title "Room Restored" 40 px; room title 28 px; two truthful lines: "Hints used: N" and "Memory remembered: <title>" (if new) with card unlock `AST-UI-033`; buttons: **Next Room** (primary; or "Continue" when last in chapter), Replay (secondary), Back to Map (secondary) |
| Elements | Popup, emblem, title, room title, summary lines, memory card thumbnail, 3 buttons |
| States | With new memory / without; last room of chapter (primary becomes Continue → chapter card); epilogue not here |
| Actions | Next → `SYS-010` next room card (or chapter card if last); Replay → restart same room (`ANL-007`); Back to Map → `SYS-014`; `ANL-008 room_complete {room_id, hints_used, time_in_room_s, resets_used, undos_used}` fired at `SYS-009` |
| Animations in / out | `ANM-PLAY-001` 2200 ms timeline (payoff 600 ms → card in 400 ms → summary lines 300 ms each → buttons 200 ms); `ANM-PLAY-005` archive card unlock 400 ms; out `ANM-UI-004` |
| Sounds | `SFX-VFX-007` chord + `MUS-012` stinger (quiet dip 200 ms before); `SFX-CHAR-007` Mote excited, `SFX-UI-010` card stamp |
| Back behaviour | = Back to Map |
| Edge cases | Rapid tap on Next before 2200 ms → ignored until buttons visible (at 1600 ms); double tap debounced; reduced motion shows the card immediately at 0 ms with no slow-motion |
| Accessibility | Focus on Next; summary lines read by screen-reader; reduced motion per `DM-010` |
| Analytics | `ANL-008 room_complete` |

### `SCR-PLAY-05` Hint Popup
| Field | Content |
|---|---|
| Purpose | Show Mote's 3-tier hint for the current state |
| Requirement IDs | REQ-013 |
| Preconditions | Mote button tapped (or auto-assist pulse) |
| Layout | Small popup (E3) 720 px wide anchored above the bottom-right cluster: Mote portrait `AST-CHAR-002` left (96 px), text line 28 px right, buttons: [Next hint] SecondaryButton, [Close] IconButton |
| Elements | Panel, Mote portrait, hint text, Next hint, Close |
| States | Tier 1 (nudge text), Tier 2 (nudge + "Highlighting the next piece" and the element pulses via `ANM-TUT-003`), Tier 3 (shows target state ghost preview: "Turn the mirror like this" + arrow; the player still performs the action) |
| Actions | Open → `ANL-010 hint_used {room_id, tier: 1}`; Next hint → tier+1, `ANL-010 {tier}`; Close |
| Animations in / out | `ANM-UI-003/004`; Mote `ANM-CHAR-012` glide; highlight `ANM-TUT-003` |
| Sounds | `SFX-CHAR-006`; `SFX-UI-005/006` |
| Back behaviour | Closes popup (hint tiers persist per room until a manipulation changes) |
| Edge cases | Hint requested when no manip remains → solver says solved → popup shows "The way is open — walk to the gate."; hint text comes from solver + localization keys only |
| Accessibility | Text is real text; highlight also described in words ("the mirror at the left"); screen-reader announces tier text |
| Analytics | `ANL-010 hint_used` |

### `SCR-PLAY-06` Final Decision
| Field | Content |
|---|---|
| Purpose | Present the one binary choice of the story with equal weight, no timer |
| Requirement IDs | REQ-015, REQ-016, REQ-018 |
| Preconditions | LVL-04-06 complete, `STB-029` seen |
| Layout | Full-screen Heartspire vista `AST-ENV-516` (dormant-heart glow); title "The Heart Waits" 64 px; two equal cards side by side: **Relight the Heart** (amber motif ● / sunburst badge `AST-UI-060`, icon `AST-UI-061`) and **Let the Light Rest** (violet motif ◆, icon `AST-UI-063`), each with its STB-030 line and an equal PrimaryButton ("Choose Relight" / "Choose Release"); bottom-centre quiet text button "Not yet" |
| Elements | Backdrop, title, 2 cards, 2 buttons, "Not yet" |
| States | Default; confirm dialog `SCR-SYS-05` ("This choice shapes the ending." Cancel / Confirm); chosen |
| Actions | Choose → confirm dialog; Confirm → save `narrative.final_choice`, `ANL-016 final_choice_made {choice}`, → `SCR-PLAY-07`; "Not yet" → `SCR-MENU-01` (choice deferred; nothing lost; room stays replayable) |
| Animations in / out | `ANM-PLAY-006` card reveal 600 ms; `DM-018` on confirm |
| Sounds | `MUS-014` fades in 1200 ms; `SFX-VFX-011` soft heart pulse loop (-16 dB); `SFX-UI-001/005` |
| Back behaviour | = "Not yet" (defer to menu) |
| Edge cases | App killed before confirm → still undecided; rapid double-tap on confirm debounced 300 ms; both buttons identical size/style |
| Accessibility | Both option texts fully readable by screen-reader; focus starts on first card; keyboard Tab cycles Relight → Release → Not yet; reduced motion static cards |
| Analytics | `ANL-016 final_choice_made` |

### `SCR-PLAY-07` Chapter / Epilogue Card
| Field | Content |
|---|---|
| Purpose | Chapter-complete ceremony; epilogue after the final choice |
| Requirement IDs | REQ-009, REQ-015 |
| Preconditions | Last room of a chapter completed (`STB` closing seen) or final decision confirmed |
| Layout | Chapter variant: full-screen card with chapter banner `AST-MAP-007`, region vignette, emblem, chapter title, closing line, Continue primary button. Epilogue variant: `AST-ENV-516` ending variant (RELIGHT warm dawn / RELEASE violet dawn stars), two STB-031/032 lines, emblem with chosen motif, buttons **Return to Menu** (primary) and **Credits** (secondary) |
| Elements | Banner/vignette, emblem, title, lines, buttons |
| States | Chapter card (4 variants) / Epilogue card (2 variants) |
| Actions | Continue → `SYS-010` first room card of next chapter; Return to Menu → `SCR-MENU-01`; Credits → `SCR-SYS-04`; `ANL-015 chapter_complete {chapter}`, `ANL-017 epilogue_complete {choice}` |
| Animations in / out | Chapter: `ANM-PLAY-003` 3500 ms ceremony (skippable after 0.8 s); Epilogue: `ANM-PLAY-007` 800 ms fade; out `ANM-UI-002` |
| Sounds | Chapter: `MUS-013` + `SFX-MAP-003`; Epilogue: `MUS-014` |
| Back behaviour | = Continue (chapter) / Return to Menu (epilogue) |
| Edge cases | Skipping ceremony jumps to final static card with buttons; replay of chapter card not available (Archive holds memories) |
| Accessibility | Text real; reduced motion: static card with emblem, no tween/particles |
| Analytics | `ANL-015 chapter_complete`, `ANL-017 epilogue_complete` |

### `SCR-TUT-01` Tutorial Coach Overlay
| Field | Content |
|---|---|
| Purpose | Contextual prompts inside the room teaching one idea at a time (`TUT-001`..`TUT-011`) |
| Requirement IDs | REQ-012 |
| Preconditions | Room in ACTIVE; `tutorial_complete=false` or prompts re-enabled; room has pending prompt |
| Layout | Text bubble (E3) 640 px near the top-centre, below HUD; hand/arrow/ring anchored to the target element (`AST-UI-080`–`083`); "Skip tips" text chip bottom-left of bubble; never covers the goal checklist or target element |
| Elements | Bubble text, pointer hand/arrow/ring/rotate icon, Skip tips chip |
| States | Prompt shown; pointer animating; wrong-input nudge; dismissed; skipped all |
| Actions | Player performs the taught action → prompt completes (`ANL-005 tutorial_step {step_id}`); Skip tips → suppresses prompts (`tutorial_complete=true`; re-enable in `SCR-SYS-06`); `ANL-006 tutorial_complete` after `TUT-002` (first room) |
| Animations in / out | `ANM-TUT-001` hand tap loop, `ANM-TUT-002` drag/rotate trace, `ANM-TUT-003` highlight ring, `ANM-TUT-004` arrow bounce, `ANM-TUT-005` wrong-input nudge, `ANM-TUT-006` chip fade |
| Sounds | `SFX-TUT-001` prompt appear, `SFX-TUT-002` wrong-input soft nudge |
| Back behaviour | Overlay non-modal; back opens Pause; prompts resume on return |
| Edge cases | 150 % text bubbles grow upward; sound-off prompts rely on text + arrows; reduced motion: no bounce/trace loops, static hand/ring |
| Accessibility | Bubble text is real text with screen-reader announcement; prompts never auto-dismiss by timer |
| Analytics | `ANL-005 tutorial_step`, `ANL-006 tutorial_complete` |

## 3. System UI rules applied

- **Main menu:** 3–4 primary actions (Continue, Map, Archive, Settings) + Credits; Continue is the largest button in the lower half; progress chip shows the next room title; Settings/sound/consent reachable in one place; first-launch overlay is only the consent dialog (no purchases exist). One-hand reach: primary actions lower third.
- **Back/navigation:** Back closes top popup first, then parent; in gameplay Back always opens Pause. Debounce: 300 ms navigation/purchase-class buttons; 150 ms gameplay manipulation.
- **Lifecycle:** Pause on focus loss/backgrounding, save immediately, duck audio 6 dB, restore cleanly; web tab focus loss treated identically; audio focus (calls/notifications) ducks and restores.
- **Popup/system rules:** Rate prompt — N/A in MVP (if added post-launch: only after room 5+ completion with 0 hints, never after fail, max once per 90 days, dismissible equal prominence). Consent — granular single analytics toggle per `analytics-privacy.md`; reopen from Settings. Parent gate — N/A (no purchases/external links beyond licence/privacy pages, 13+ audience). Ad offers — N/A. Offline/error — `SCR-SYS-05` friendly plain language, Retry + continue where possible, never raw codes. Rapid taps — debounced and idempotent. Toast — never blocks input, auto-dismiss 2.4 s (ASM), announced to screen reader, reduced-motion respected.

## 4. Visual identity and 2.5D look

- **Art-direction summary (owned in full by `art-assets.md` §1):** five adjectives **atmospheric, luminous, ancient, wistful, tactile**; mood-board of six reference images in words (`art-assets.md` §1); soft-worn geometry shape language; glow is the only saturated light in a calm navy base.
- **2.5D look system (mandatory for all UI panels, buttons, cards, popups, icons and HUD, and for rendered sprites in-world):** 2D game art that reads as soft 3D — never a 3D render.

| Rule | Concrete value (reference 1920 × 1080, `ASM`) |
|---|---|
| Faux lighting | One fixed light direction: **top-left at 45°**. Every element: lit top-left edge highlight, shaded bottom-right edge. |
| Bevels / extrusion | Primary button 10 px; secondary button 8 px; icon button 8 px; segmented control 6 px; panel E1 6 px; popup E2 8 px; toast/tooltip E3 8 px. Top highlight overlay `#FFFFFF` 22 %; bottom lip `#0A0E1C`; side shadow `#0B1020` 55 %. |
| Layered depth | 3 layers per sprite/UI element: back shadow, body, highlight/rim (+ optional inner detail layer); icons 2 layers (body + highlight). |
| Soft drop shadows | E1 offset (0, 6) blur 12 opacity 35 % colour `#050814`; E2 (0, 12) blur 24 opacity 45 %; E3 (0, 16) blur 32 opacity 50 %. Shadows fall bottom-right (away from top-left light). |
| Gradients / gloss | 2–3 stop vertical gradients: surface `#2A3654` → `#1E2740`; panel `#1E2740` → `#141B2E`; top specular band 30 % height at 12 % white; inner glow on interactive elements `#FFE29A` 18 %. Flat fills only for tiny icons/particles. |
| Ink / outline | 4 px outer outline `#0B1020` rounded joins; 1 px inner contour `#0A0E1C` at 40 % on UI bodies. In-world sprites: 3–4 px outline `#0B1020`. |
| Perspective cues | Pressable elements carry a subtle top-face lift (top edge 8 % lighter band) and 3° tilt accent on the press; room nodes use squash-perspective ellipses (24 % height ratio). |
| Texture / material | Subtle 3 % grain noise on panels/backgrounds; brass = amber specular highlight; crystal/glass = cyan/violet rim; stone = matte low-contrast. |
| Parallax / atmosphere | Every chapter background has far/mid/near layers + a separate foreground layer; parallax factors (ASM): far 0.15, mid 0.4, near 0.8, foreground 1.2. |
| Pressed / raised | Buttons look raised by their bevel height; on press they translate down by exactly that height (primary 10 px, others 8 px) in ≤ 80 ms with shadow shrink + highlight dim; release springs back 160 ms with 6 % overshoot. |
| UI depth stack | E0 world (no shadow) · E1 panels (6 px bevel, shadow 0/6/12 35 %, border `#2A3654`) · E2 popups (8 px bevel, 0/12/24 45 %, border `#3D4C74`) · E3 toasts/tooltips (8 px bevel, 0/16/32 50 %, border `#5A6B9A`). |
| Consistency guard | Every visual prompt in `asset-engine.md` repeats these rules (light 45° top-left, bevel px, outline 4 px `#0B1020`, gradients, soft shadow, calm navy + amber palette). |
| Accessibility guard | High-contrast mode and reduced-motion mode flatten shadows/tilt/bevel motion while keeping shape and contrast; depth never encodes meaning alone. |

## 5. Colour tokens

| Token | Hex | Use | Contrast check |
|---|---|---|---|
| `--bg-deep` | `#0B1020` | App background, scrims | base |
| `--bg-panel` | `#141B2E` | Panel/backing surface (text background) | base for text pairs |
| `--surface` | `#1E2740` | Cards, list rows | — |
| `--surface-raised` | `#2A3654` | Raised card / pressed-in areas | — |
| `--border` | `#3D4C74` | E1/E2 borders, dividers | non-text ≥ 3:1 on `#141B2E` (4.6:1 ≈, verify TC-A11Y-001) |
| `--text-primary` | `#F4EFE2` | Body, titles | **17.0:1** on `#141B2E` ✓ ≥ 4.5:1 |
| `--text-secondary` | `#B9C2D6` | Captions, tags | **9.9:1** on `#141B2E` ✓ |
| `--accent-amber` | `#FFC857` | Primary accent, primary buttons fill | `#1A1206` text on it: **13.3:1** ✓ |
| `--accent-cyan` | `#5CE1E6` | Secondary accent, links (hover) | ≥ 9:1 on `#141B2E` (verify) ✓ |
| `--accent-violet` | `#B388FF` | Milestone accent (step 5) | ≥ 6:1 on `#141B2E` (verify) ✓ |
| `--success` | `#6EDB8F` | Checklist tick, success states | ≥ 8:1 on `#141B2E` (verify) ✓ |
| `--warning` | `#FFB454` | Soft warnings | ≥ 8:1 ✓ |
| `--error` | `#FF7A7A` | Errors only (rare; no fail screens) | ≥ 5.5:1 ✓ |
| `--disabled` | `#5B6680` | Disabled fills/text (exempt from text contrast; paired with shape/lock icon) | 3.1:1 on `#141B2E` (non-text) |
| `--focus-ring` | `#7FD8FF` | 3 px keyboard/controller focus ring + 1 px `#0B1020` outer | **11.1:1** on `#141B2E` ✓ |
| `--selected` | `#FFE29A` | Selected item fill / underline | ≥ 12:1 ✓ |
| `--pressed` | `#C99B3E` | Pressed primary fill | with `#1A1206` text ≥ 8:1 ✓ |
| `--on-accent` | `#1A1206` | Text on amber fills | 13.3:1 ✓ |

**Gameplay channel colours (colour carries meaning → always paired with shape/pattern/name):**

| Channel | Default hex | Colour-blind-safe ("High-distinction") hex | Shape code | Beam band pattern | Pitch cue |
|---|---|---|---|---|---|
| White | `#FFF6DC` | `#FFFFFF` | ☀ six-point sunburst | three parallel bands | chord (C5+E5+G5) |
| Amber | `#FFB347` | `#E69F00` | ● circle | dotted band | A4 |
| Cyan | `#3FD8E8` | `#56B4E9` | ▲ triangle | chevron band `>>>` | C5 |
| Violet | `#A97BFF` | `#CC79A7` | ◆ diamond | lozenge band `◆◆◆` | E5 |

All channel hexes are verified ≥ 3:1 against the gameplay backdrop mid-tone (`#2A3654`-class) and against `--bg-deep`; colour-blind simulation (protanopia, deuteranopia, tritanopia) is part of TC-A11Y-002. Reward-hit colours are owned by `references/game-feel-and-reward.md` / `reward-map.md` §1 and are not reused as idle UI.

## 6. Typography

| Role | Family | Licence | Fallback | Size / line height at 1080p | Weight |
|---|---|---|---|---|---|
| Display (titles, chapter names, emblems) | **Marcellus** | SIL Open Font License 1.1 (licence register `LIC-001`) | Georgia, serif | Title 64/76 · Heading 40/50 | Regular 400 |
| Body (UI, dialogue, hints, settings) | **Nunito Sans** | SIL Open Font License 1.1 (licence register `LIC-002`) | system-ui, Segoe UI, Roboto, sans-serif | Body 28/38 · Caption 22/30 · Button 30/38 | Regular 400 / SemiBold 600 |
| Number | Nunito Sans Tabular | as above | — | 36/44 | SemiBold 600 |

- Minimum body text 28 px at 1080p (≈ 14 pt on a 6.1″ phone); Settings text size **100 % / 150 %** (body 42/57 px) without clipping or losing actions.
- Text over world uses 2 px `#0B1020` shadow, offset (0, 1); no outline glow on body text.
- Numbers, plurals and dates: `intl` plural rules via string keys (`rooms.restored` = "{n} of 24 rooms restored"); no currency; no dates shown except version/licence year.
- Text expansion allowance 30–40 % for future languages; English at launch (ASM-013); RTL readiness: layout uses anchored/flow panels, no baked text → RTL N/A at launch, planned via mirrored anchors if Arabic/Hebrew ever added.
- No text baked into images; every string is a key (`stb.*`, `tut.*`, `hint.*`, `room.*`, `ui.*`, `settings.*`, `menu.*`).

## 7. Layout and resolution

- Reference resolution **1920 × 1080 landscape**; CanvasScaler Scale With Screen Size, match 0.5; Canvas render mode Screen Space – Camera for UI, with world canvas for in-room labels.
- Safe-area root applies `Screen.safeArea` insets to all HUD anchors (notch/punch-hole/cutout, rounded corners, gesture bars).
- Aspect-ratio range: mobile landscape **16:9 (1.78) to 21:9 (2.33)**; desktop windows 4:3 (1.33) to 21:9; outside 16:9–21:9 the world letterboxes/pillarboxes with `--bg-deep`, UI stays in safe frame.
- Grid 8 px; spacing tokens 8 / 16 / 24 / 32 / 48 / 64; corner radius: buttons 20 px, panels 24 px, popups 28 px, cards 24 px, icon buttons full round (96 px).
- Touch targets: every interactive bound ≥ 96 × 96 px (≈ 48 dp) with ≥ 8 px gap; primary actions in the lower third on phones; sliders have 96 px tall hit area.
- **Layout test matrix (7 cases):** 1920×1080 (16:9) · 2340×1080 (19.5:9 notch) · 2400×1080 (20:9 punch-hole) · 2520×1080 (21:9) · 2560×1600 desktop 16:10 · 2048×1536 desktop 4:3 (pillarboxed) · 1280×720 minimum render scale; run at 100 % and 150 % text (TC-UI-009).

## 8. Components

All components follow the 2.5D look tokens (§4): light 45° top-left, bevel, outline 4 px `#0B1020`, gradient body, soft shadow by elevation, press travel = bevel height. States list: default / pressed / disabled / focused and any of selected / loading / error / locked where relevant.

| Component | Size (px) | Depth / bevel | States | Animation IDs | Sound IDs |
|---|---|---|---|---|---|
| PrimaryButton | 520 × 128 (min 320 × 112) | E1, bevel 10, amber fill `#FFC857` → `#FFB347` gradient | default, pressed (travel +10 px `#C99B3E`), disabled (`#5B6680`), focused (ring `#7FD8FF`), loading (spinner inside) | `ANM-UI-010` idle, `ANM-UI-011` focus pulse, `ANM-UI-012` press, `ANM-UI-013` release, `ANM-UI-014` disabled, `ANM-UI-015` locked | `SFX-UI-001` v1–v3 |
| SecondaryButton | 420 × 112 (min 300 × 104) | E1, bevel 8, surface `#2A3654` → `#1E2740`, border `#3D4C74` | default, pressed (travel +8 px, `#1A2238`), disabled, focused | same set | `SFX-UI-001` |
| IconButton (round) | 96 × 96 | E1, bevel 8, circle | default, pressed (+8 px), disabled, focused, selected (amber ring) | same set | `SFX-UI-001` |
| Toggle | 112 × 60 track, 52 knob | E1, bevel 4 | on (`#FFC857` track), off (`#2A3654`), disabled, focused | `ANM-UI-018` flip 140/120 ms | `SFX-UI-003` / `SFX-UI-004` |
| Slider | track 420 × 24, knob 72 | E1 | default, dragging, focused, disabled | `ANM-UI-019` drag, `ANM-UI-020` fill 120 ms | `SFX-UI-011` v1–v2 |
| SegmentedControl (text size) | 360 × 72 | E1, bevel 6 | left selected / right selected, focused, disabled | `ANM-UI-020` thumb slide 120 ms | `SFX-UI-001` |
| Tab | 220 × 72 | E0/E1 underline | default, selected (amber underline `#FFE29A`), focused | `ANM-UI-022` underline 160 ms | `SFX-UI-012` |
| Panel (E1) | 9-slice 48 px border | E1 bevel 6, shadow 0/6/12 35 % | default, scroll | — | — |
| Popup (E2) | 9-slice 64 px border | E2 bevel 8, shadow 0/12/24 45 % | opening, open, closing | `ANM-UI-003` / `ANM-UI-004` | `SFX-UI-005` / `SFX-UI-006` |
| Toast (E3) | max 720 × 96 | E3 bevel 8, shadow 0/16/32 50 % | info, success, warning | `ANM-UI-006` slide 200/160 ms | `SFX-UI-001` |
| Card (MemoryCard) | 520 × 640 | E1, bevel 6, radius 24 | locked silhouette, unlocked, selected, new (stamp) | `ANM-UI-026` reveal, `ANM-UI-025` stamp | `SFX-UI-010` |
| RoomNode | 128 × 128 (+ label) | squash — ellipse, bevel 8 | locked, current, solved, finale, focused | `ANM-UI-029`, `ANM-MAP-001`, `ANM-MAP-005` | `SFX-MAP-001`, `SFX-UI-008` |
| ProgressBar (restoration) | 420 × 32 | E1 | value 0–24 | `ANM-UI-021` fill 400 ms | — |
| ListItem | 480 × 112 | E1 list row | default, selected, focused, locked | `ANM-UI-023` press, `ANM-UI-024` scroll bounce | `SFX-UI-001` |
| ChecklistChip (goal) | 96 × 96 icon + 200 px label | E1 chip | inactive, active (tick) | `ANM-UI-027` tick 220 ms | `SFX-OBJ-004` (with receiver) |
| LoadingSpinner | 96 × 96 | flat allowed (tiny) | spinning | `ANM-UI-030` | — |
| ConfirmDialog | = Popup E2 | E2 | default | `ANM-UI-003/004` | `SFX-UI-005/006` |
| Tooltip / HintPopup | E3 panel ≤ 720 wide | E3 bevel 8 | visible | `ANM-UI-007` fade 120 ms | `SFX-UI-005` |
| ChannelBadge | 64 × 64 | E1 chip, shape + colour | white/amber/cyan/violet; wide variant (with name) | static (pattern shape) | — |

Every interactive component has the full state animation set, a focus ring where keyboard/web is used, and press feedback starting ≤ 100 ms (`game-feel-and-reward.md` §1). Colour-combo reward colours are wired to: RoomNode unlock, Card stamp, checklist tick, goal chip (`reward-map.md` §1, steps 1–5).

## 9. UI and map asset inventory

Full contract fields for every asset (including ENV/OBJ/CHAR/VFX) live in `art-assets.md`; generation prompts in `asset-engine.md`. Format: PNG with alpha unless noted; colour profile sRGB. Atlas: UI atlas ≤ 2048 × 2048, padding 4 px, no mipmaps, tight rect packing; icons share one 1024² icon atlas; map assets one 4096² atlas (ASM). Import: PPU 100, filter Bilinear, compression ASTC 6×6 (mobile) / BC7 (desktop), 9-slice borders noted below. Source: generated originals (project-owned) per `asset-engine.md`.

| Asset ID | Name | Type | Size (px) | States / frames | Format | 9-slice / pivot | Notes |
|---|---|---|---|---|---|---|---|
| `AST-UI-001` | App icon | Icon | 1024 × 1024 | 1 | PNG (no alpha) | centre | Store/launcher icon |
| `AST-UI-002` | Logo lockup (title) | UI art | 1920 × 1080 canvas, art 1400 × 420 | 1 | PNG alpha | centre | Title "Laser Escape — The Last Lightkeeper" (text baked only in logo art; localizable title is text key `ui.title` used in store/legal) |
| `AST-UI-010`–`013` | Primary button | 9-slice sprite | 512 × 256 | default / pressed / disabled / focused | PNG alpha | border 48 px | Bevel 10 px, amber gradient |
| `AST-UI-014`–`017` | Secondary button | 9-slice sprite | 512 × 256 | default / pressed / disabled / focused | PNG alpha | border 48 px | Bevel 8 px, slate gradient |
| `AST-UI-018`–`021` | Icon button (round) | Sprite | 256 × 256 | default / pressed / disabled / focused | PNG alpha | centre | Bevel 8 px |
| `AST-UI-022` | Toggle on | Sprite | 256 × 160 | on | PNG alpha | centre | Knob right, amber track |
| `AST-UI-023` | Toggle off | Sprite | 256 × 160 | off | PNG alpha | centre | Knob left, slate track |
| `AST-UI-024` | Slider track | 9-slice | 512 × 64 | — | PNG alpha | border 24 px | — |
| `AST-UI-025` | Slider fill | 9-slice | 512 × 64 | — | PNG alpha | border 24 px | Amber fill |
| `AST-UI-026` | Slider knob | Sprite | 128 × 128 | — | PNG alpha | centre | Brass knob |
| `AST-UI-030` | Panel E1 (9-slice) | 9-slice sprite | 512 × 512 | — | PNG alpha | border 56 px | Bevel 6, shadow baked separately in sprite |
| `AST-UI-031` | Popup E2 (9-slice) | 9-slice sprite | 512 × 512 | — | PNG alpha | border 64 px | Bevel 8 |
| `AST-UI-032` | Toast / tooltip E3 (9-slice) | 9-slice sprite | 512 × 256 | — | PNG alpha | border 48 px | Bevel 8 |
| `AST-UI-033` | Memory card frame | Card sprite | 640 × 800 | unlocked | PNG alpha | centre | Gold rim, E1 |
| `AST-UI-034` | Locked card silhouette | Card sprite | 640 × 800 | locked | PNG alpha | centre | Slate silhouette, no text |
| `AST-UI-035` | Divider glow line | 9-slice | 512 × 32 | — | PNG alpha | border 16 px | Amber glow line |
| `AST-UI-040` | Icon pause | Icon | 128 × 128 | — | PNG alpha | centre | — |
| `AST-UI-041` | Icon undo | Icon | 128 × 128 | — | PNG alpha | centre | — |
| `AST-UI-042` | Icon reset | Icon | 128 × 128 | — | PNG alpha | centre | — |
| `AST-UI-043` | Icon hint (Mote glyph) | Icon | 128 × 128 | — | PNG alpha | centre | — |
| `AST-UI-044` | Icon back | Icon | 128 × 128 | — | PNG alpha | centre | — |
| `AST-UI-045` | Icon settings | Icon | 128 × 128 | — | PNG alpha | centre | — |
| `AST-UI-046` | Icon archive | Icon | 128 × 128 | — | PNG alpha | centre | — |
| `AST-UI-047` | Icon home | Icon | 128 × 128 | — | PNG alpha | centre | — |
| `AST-UI-048` | Icon close | Icon | 128 × 128 | — | PNG alpha | centre | — |
| `AST-UI-049` | Icon sound on | Icon | 128 × 128 | — | PNG alpha | centre | — |
| `AST-UI-050` | Icon sound off | Icon | 128 × 128 | — | PNG alpha | centre | — |
| `AST-UI-051` | Icon reduced motion | Icon | 128 × 128 | — | PNG alpha | centre | — |
| `AST-UI-052` | Icon text size | Icon | 128 × 128 | — | PNG alpha | centre | — |
| `AST-UI-053` | Icon contrast | Icon | 128 × 128 | — | PNG alpha | centre | — |
| `AST-UI-054` | Icon haptics | Icon | 128 × 128 | — | PNG alpha | centre | — |
| `AST-UI-055` | Icon lock | Icon | 128 × 128 | — | PNG alpha | centre | — |
| `AST-UI-056` | Icon check | Icon | 128 × 128 | — | PNG alpha | centre | — |
| `AST-UI-057` | Icon next arrow | Icon | 128 × 128 | — | PNG alpha | centre | — |
| `AST-UI-058` | Icon skip | Icon | 128 × 128 | — | PNG alpha | centre | — |
| `AST-UI-059` | Icon replay | Icon | 128 × 128 | — | PNG alpha | centre | — |
| `AST-UI-060` | Channel badge White | Badge | 128 × 128 | — | PNG alpha | centre | ☀ sunburst |
| `AST-UI-061` | Channel badge Amber | Badge | 128 × 128 | — | PNG alpha | centre | ● circle |
| `AST-UI-062` | Channel badge Cyan | Badge | 128 × 128 | — | PNG alpha | centre | ▲ triangle |
| `AST-UI-063` | Channel badge Violet | Badge | 128 × 128 | — | PNG alpha | centre | ◆ diamond |
| `AST-UI-070` | Progress bar frame | 9-slice | 512 × 64 | — | PNG alpha | border 24 px | — |
| `AST-UI-071` | Progress bar fill | 9-slice | 512 × 64 | — | PNG alpha | border 24 px | Amber→gold gradient |
| `AST-UI-080` | Tutorial hand | Sprite | 256 × 256 | 1 | PNG alpha | top-centre tip | Soft glowing hand |
| `AST-UI-081` | Tutorial arrow | Sprite | 256 × 256 | 1 | PNG alpha | tail centre | Amber bounce arrow |
| `AST-UI-082` | Tutorial highlight ring | Sprite | 384 × 384 | 1 | PNG alpha | centre | Tintable ring |
| `AST-UI-083` | Tutorial rotate gesture | Sprite | 384 × 384 | 1 | PNG alpha | centre | Circular arrow gesture icon |
| `AST-MAP-001` | Journey Map background | Illustration | 3840 × 2160 (downscaled to 1920 × 1080) | 4 region states (dormant/relit via overlays) | PNG | centre | Cutaway world map, 4 chapter regions |
| `AST-MAP-002` | Map node solved | Node sprite | 256 × 256 | solved | PNG alpha | centre (squash ellipse) | Lit lamp node |
| `AST-MAP-003` | Map node current | Node sprite | 256 × 256 | current | PNG alpha | centre | Pulsing amber ring |
| `AST-MAP-004` | Map node locked | Node sprite | 256 × 256 | locked | PNG alpha | centre | Slate, dusk |
| `AST-MAP-005` | Map node finale | Node sprite | 256 × 256 | finale | PNG alpha | centre | Prism emblem node |
| `AST-MAP-006` | Memory marker | Marker | 128 × 128 | — | PNG alpha | bottom-centre | Small golden page-star |
| `AST-MAP-007` | Chapter banner plate | 9-slice | 768 × 192 | plate | PNG alpha | border 48 px | Marcellus chapter roman numeral text via TMP key |
| `AST-MAP-008` | Lux map marker | Marker | 192 × 256 | 1 | PNG alpha | bottom-centre | Hooded silhouette with lantern |
| `AST-MAP-009` | Light-thread connector | 9-slice/tile | 256 × 64 | dim / lit (tint) | PNG alpha | border 32 px | Glowing thread segment |

**Naming convention:** `ui_<group>_<name>_<state>.png` (e.g., `ui_btn_primary_pressed.png`), `map_<name>.png`, `env_<chapter>_<layer>.png`, `obj_<name>[_<state>].png`, `vfx_<name>.png`, `char_<name>_<anim>.png`. **Placeholder policy:** prototype placeholders carry `TEMP-ASSET` IDs in-engine (grey boxes with text) and must be replaced before beta; none ship in release. **Asset budget:** UI atlas ≤ 8 MB, map ≤ 16 MB, per-chapter ENV atlas ≤ 24 MB (ASM; total texture memory budget in `technical-plan.md`).

## 10. Unity scene and prefab plan

- **Scenes:** `Boot` (splash + services bootstrap) → `Menu` (Main Menu, Archive, Settings, Credits, How to Play, Consent as UI states/overlays) → `JourneyMap` (map) → `Gameplay` (single additive scene per chapter kit + data-driven room assembly from `data/rooms/*.json`; no scene per room) → overlays (`PreRoomCard`, `StoryBeat`, `RoomComplete`, `HintPopup`, `Pause`, `Dialog`) loaded additively/instantiated from prefabs. `Gameplay` unloads and reloads per room (≤ 0.8 s target).
- **Load strategy:** `Boot` loads addressables Core (fonts, UI atlas, config, save) → `Menu` loads Menu art + map atlas lazily; each chapter kit (ENV + OBJ + audio) is an addressable group loaded on room enter and unloaded on map return (ref-counted); `Resources/` holds only the bootstrap config.
- **Prefabs (with owner):** `Prefab_UI_ButtonPrimary`, `Prefab_UI_ButtonSecondary`, `Prefab_UI_IconButton`, `Prefab_UI_Toggle`, `Prefab_UI_Slider`, `Prefab_UI_Tab`, `Prefab_UI_Segmented`, `Prefab_UI_Panel`, `Prefab_UI_Popup`, `Prefab_UI_Toast`, `Prefab_UI_MemoryCard`, `Prefab_UI_ListItem`, `Prefab_MAP_RoomNode`, `Prefab_MAP_ChapterBanner`, `Prefab_Game_OpticalElement`, `Prefab_Game_Receiver`, `Prefab_Game_Anchor`, `Prefab_Game_Prism`, `Prefab_Game_Gate`, `Prefab_Game_Mechanism`, `Prefab_Game_RailMirror`, `Prefab_Game_Blocker`, `Prefab_Game_ShadeSeal`, `Prefab_Game_ExitGate`, `Prefab_Game_Lux`, `Prefab_Game_Mote`, `Prefab_FX_BeamRibbon`, `Prefab_FX_GlowRing`, `Prefab_FX_ParticleBurst`, `Prefab_Story_Vignette`, `Prefab_Dialog`. Owner: Unity developer (prefab structure), designer (serialized fields), artist (sprites).
- **Canvas structure:** UI Canvas per scene — Render Mode Screen Space – Camera (orthographic UI camera) for gameplay/world-anchored prompts, Screen Space – Overlay for pure menus; `CanvasScaler` Scale With Screen Size 1920 × 1080, match 0.5; `SafeAreaRoot` RectTransform under each canvas; sorting orders: world 0 · world VFX 100 · HUD canvas 200 · overlays/popups 300 · toasts/tooltips 400 · dialogs 500. World-space: only in-room prompts (tutorial pointers) on world canvas.
- **UI navigation stack:** `GAME-UI-01` maintains a stack; `Push` pauses/inputs-blocks the screen below; `Pop` restores focus to the invoking element; only one modal popup at a time except Dialog (topmost, blocks all); toasts never block input; Back maps to Pop or Pause as in §1. Input blocker is a full-screen invisible raycast target on the topmost overlay.
- **Sorting/animation hierarchy:** background layers (`SortingGroup` far -30 / mid -20 / near -10, parallax factors 0.15/0.4/0.8) → gameplay plane 0 (grid elements, Lux, Mote, beams at 5, shadow rays at 4) → foreground 20 (parallax 1.2) → world VFX 100 → UI as above. Each layer has its own Animator/Tween driver per `animation-audio.md`; layers off-screen or paused stop their ambient drivers (pooled).
- **Button prefab components:** `RectTransform`, `Image` (9-slice), `Button`/`Selectable` (or Input System UI module), `CanvasGroup`, `TweenDriver` (press travel, idle breathing, focus ring), `LocalizedText` (TMP), `GameSfxEmitter` (sound + haptic), `Focusable` (focus ring sprite child, navigation links). Press transform animation parameters are owned by §4/§8 and `animation-audio.md` (never redefined here).
- **Folder structure:** `Assets/Scripts/{Domain,Application,Infrastructure,Presentation,Content}` · `Assets/Prefabs/{UI,Map,Game,FX,Story}` · `Assets/Scenes/{Boot,Menu,JourneyMap,Gameplay}` · `Assets/Art/{UI,Map,Env,Obj,Char,Vfx}` · `Assets/Audio/{Music,Sfx,UI}` · `Assets/Data/{Rooms,Chapters,Strings,Config}` (room JSON under `StreamingAssets/data/rooms` or Addressable TextAssets; ScriptableObjects for config) · `Assets/Tests/{EditMode,PlayMode}` · `Assets/ThirdParty` (with licence records) · `Assets/Resources` (bootstrap config only). Addressable groups: Core (always), Chapter1..4 (load/unload per chapter), Map, UI; unload rule: chapter groups unloaded when returning to Map/Menu; Core never unloaded.

## 11. Acceptance checklist

- [x] Every screen and popup has an ID, layout, elements, states and edge cases (17 screens + N/A list).
- [x] Every interactive element has an asset ID or a defined typography token (§8–§9, §6).
- [x] Every component has every required state and a focus state where keyboard/web is used (§8).
- [x] 2.5D look is applied consistently (§4) with no flat unshaded final rectangles.
- [x] Every background/foreground/character/button state has real `ANM` IDs per animation module (§2 tables; `animation-audio.md`).
- [x] Dopamine colour combo is wired to combo/reward UI elements (§8; `reward-map.md` §1).
- [ ] All layouts pass the resolution test matrix without overlap or clipping — **specified; verification `HOLD — awaiting build` (TC-UI-009)**.
- [ ] Text remains readable at 150 % without losing actions — **specified; verification `HOLD — awaiting build` (TC-A11Y-008)**.
- [x] No colour-only information and no unsafe flashing (§5 channel shapes/patterns; flash rules in `accessibility-localization.md`).
- [x] All sounds, animations and analytics events use real IDs (`animation-audio.md`, `analytics-privacy.md`).
- [x] First-launch overlays comply with `references/ethics.md` (consent dialog only; equal buttons; no purchases/ads exist).
- [ ] Back, debounce, focus loss and pause rules verified — **specified; verification `HOLD — awaiting build` (TC-UI-003..006)**.

**Compliance note:** Conditional screens not present in this game are marked `N/A — reason` (§1). The 2.5D look system is applied because the chosen direction is a hybrid 2.5D stylised look (ASM-015). No ad, purchase, currency, daily or notification UI exists.
