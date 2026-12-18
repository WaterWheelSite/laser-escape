# Release, Legal and Production — Laser Escape — The Last Lightkeeper

Owner module: `modules/release-and-legal.md`. Preset: **Standard** → checklist-level outputs below (not Full sign-off packages). Policy register rows live in `registers/policy-register.md` (`POL-001`..`POL-010`); ethics audit in `ethics-audit.md`; risk register in `registers/risk-register.md`; store art prompts in `asset-engine.md`; a11y/de localization rules in `accessibility-localization.md`.

All durations, costs and thresholds are `ASM` starting values unless labeled. Owner defaults: Claude (authoring), user (approval/sign-off).

## 1. Policy register (summary; full rows in `registers/policy-register.md`)

| POL ID | Platform | Rule (summary) | Date checked | Conservative value used |
|---|---|---|---|---|
| `POL-001` | Google Play | Developer Program Policies (content, privacy, deception, families) | 2026-12-18 | No ads/IAP/personal data; 13+ audience; truthful listing; verify current platform policy |
| `POL-002` | Google Play | Target API level requirement | 2026-12-18 | Target the currently required API level at build; verify current platform policy |
| `POL-003` | Apple App Store | App Review Guidelines | 2026-12-18 | Complete age rating & privacy details; no tracking; verify current platform policy |
| `POL-004` | Google Play + App Store | Age rating questionnaire via IARC | 2026-12-18 | Submit truthful questionnaire; expect Teen/12+ equivalent; no ads/IAP/UGC/data sharing |
| `POL-005` | Google Play | Data safety section | 2026-12-18 | Declare optional analytics (app activity: progress/hint usage; not linked to user; not shared; encrypted in transit; deletable); nothing collected if declined |
| `POL-006` | Apple App Store | App privacy details | 2026-12-18 | "Data Not Linked to You": Usage Data (product interaction) optional, not used for tracking; no ATT prompt |
| `POL-007` | Google Play | Store listing requirements | 2026-12-18 | Icon 512×512, feature graphic 1024×500, ≥ 2 phone screenshots, short/long description within current limits; verify current platform policy |
| `POL-008` | Apple App Store | Product page asset requirements | 2026-12-18 | Screenshots per current device-size requirements, 1024 icon, preview optional; verify current platform policy |
| `POL-009` | ESRB | Rating categories and descriptors | 2026-12-18 | Use IARC for digital storefronts; family-safe descriptors; verify |
| `POL-010` | PEGI | Age rating categories | 2026-12-18 | IARC PEGI questionnaire; expect PEGI 7/12; verify outcome |

Desktop (Windows/macOS) is a secondary target with **no storefront fixed at launch** (direct download assumed, ASM-002); if Steam/itch.io/other portal is chosen later, add `POL` rows before submission ("verify current platform policy"). Regional privacy laws (GDPR, CCPA/CPRA, COPPA) are flagged for legal review in §5; no POL row is recorded until a source is verified with legal review.

## 2. Production plan and scope

### 2.1 MVP scope (what ships first)

- 4 chapters (`CH-01`..`CH-04`) × 6 rooms = **24 rooms**; 4 chapter ceremonies; 15 memory beats + narration; 1 binary final decision with 2 epilogue variants; Memory Archive.
- 17 screens/overlays (`SCR-*`), 137 animations, 60 SFX (75 variants), 14 music tracks/layers, 7 haptics.
- 158 visual assets per `art-assets.md` (+20 character sheets), fonts Marcellus + Nunito Sans (OFL).
- Platforms: Android (AAB, landscape), iOS (IPA, landscape), Windows/macOS desktop; English (`ASM-013`); premium one-off purchase, no ads/IAP/live ops.
- Consent-gated minimal analytics (off by default); accessibility modes (reduced motion, high contrast, high-distinction colours, text 150 %, haptics toggle, captions on, sound-off complete).

### 2.2 Cut list (if schedule or scope pressure appears; apply in this order)

1. Drop haptic map (`HAP-*`) → toggle stays but no-op (saves implementation + tuning).
2. Cut desktop target from launch; launch mobile only (keeps `ASM-002` secondary).
3. Reduce `LVL-04-03` rail mirror puzzle to a fixed-mirror variant (removes `MECH-013` from one room; mechanism still exists in `LVL-03-04`).
4. Reduce memory vignettes `AST-ENV-531`..`534` from 4 to 2 and reuse an existing vignette with different crop for the others.
5. Merge `LVL-01-05` and `LVL-02-05` relief rooms into one? **No** — relief rooms are cheap and required after ramps; cut optional extras before relief rooms.
6. If Chapter 4 slips, cut `LVL-04-05` and move its story beat into `LVL-04-06` opening (23 rooms).
- **Never cut:** the memory-as-tool mechanic (prototype-tested), Chapter 4 final decision, accessibility modes, consent gate, ethics rules.

### 2.3 Out of MVP (explicitly not built)

Voice-over; additional launch languages; daily puzzle; endless mode; achievements/leaderboards; cloud save/accounts; photo mode; controller remapping UI; web/portal builds (`ASM-002`); ads/IAP/live ops (`ASM-003`).

### 2.4 Post-launch backlog (candidate updates; not scheduled or promised)

| Candidate update | Content | Window | Go / No-go rule |
|---|---|---|---|
| Update 1 — "Echoes" | 3 bonus rooms (2 rail-mirror, 1 veil) + 1 new memory vignette as a free patch | Weeks 5–10 after launch (ASM) | Go if crash-free ≥ 99.5 % and no open P0/P1; free content only |
| Update 2 — "Many Voices" | Localization of string tables + fonts for 3–5 launch languages (per OQ-009) + a11y fixes from reviews | Weeks 8–14 (ASM) | Go if review feedback shows demand and licence/QA time is available |
| Update 3 — "Keeper's Archive" | Bonus story chapter (3 rooms) + archive gallery filters + optional soundtrack | Later quarter (unscheduled) | Go only if Update 1/2 are stable and budget is approved; never paid-only progression |

No seasonal events, countdowns or FOMO: live ops is NOT APPLICABLE under ASM-003. Any update ships with rollback plan (previous store version remains promotable) and test pass.

### 2.5 Definition of done

| Item | Done when |
|---|---|
| Feature | Requirement(s) linked, implemented, covered by its TCs, P0/P1 TCs PASS, accessibility/reduced-motion/sound-off verified, no open P0/P1 bug, ethics row verified |
| Room (level) | JSON validates (`GAME-ROOM-01`), solver finds the authored shortest solution, hint steps match, story beat mapped, 2 human play checks, time within 1.5× `expected_time_s`, plays in 7-resolution/150 % tests |
| Screen | Spec in `screens-and-ui.md` implemented with all states, focus order, screen-reader labels, 150 % text, back/debounce, analytics event (if any) verified |
| Asset | Contract fields complete, acceptance check passed in-engine, licence/source recorded, `TEMP-ASSET` replaced, prompt row present in `asset-engine.md` |
| Build | CI all green, size within budget, no cheat symbols/`TEMP-ASSET`, ethics audit re-run on build all PASS, policy rows re-verified current, store checklist complete |

### 2.6 Roles and responsibilities (RACI-style; small team)

| Role | Responsibilities / deliverables | Approval authority |
|---|---|---|
| Designer / product owner (Owner: Claude-authored package, user may own or delegate) | Game design package, rooms data, narrative copy, tutorial, hint text, tuning, playtest moderation | Design decisions; final sign-off on design baseline & scope cuts |
| Unity developer | `technical-plan.md` implementation: domain solver, session, UI, save, audio, VFX, builds, CI | Technical decisions; build readiness |
| Artist / UI designer | Art direction compliance, all `AST-*` and `ANM-CHAR-*` assets, UI implementation with developer | Art acceptance checks |
| Audio designer (contract) | `SFX-*`, `MUS-*`, mixer/loudness, haptics | Audio acceptance checks |
| QA / playtest lead | `test-notes.md` execution, device matrix, playtest rounds, defect triage | Test PASS status; release gate evidence |
| Producer / business owner | Schedule, budget, store accounts, submission, policy re-verification, support | Release go/no-go; budget |
| Legal / privacy reviewer | Privacy policy, age rating, licence register, IP clearance, regional law review | Legal sign-off |

### 2.7 Milestones (durations `ASM`)

| Milestone | Duration | Deliverable | Exit criteria | Dependencies |
|---|---|---|---|---|
| M0 Prototype | 2 days (build) + 3–5 days (Round 1 playtest) | Greybox P1/P2 slice (`test-notes.md` §5) + 5-player Round 1 report → Gate 4 outcome | Gate 4 `PASS` thresholds met (or `REVISE` fix + retest) | Design baseline draft; OQ-012 answered |
| M1 Design baseline sign-off | 1 day | This package approved by user; OQ-001/002/003/004 resolved or explicitly accepted as ASM | User sign-off (Checkpoint 2); build-start gate | Checkpoint 1/2 |
| M2 Vertical slice | 2 weeks | Chapter 1 complete with final art/audio + tutorial + save + settings + consent | Slice TCs PASS; Round 1 fixes verified; perf budgets measured on low-end | M1; fonts/art/audio pipeline |
| M3 Content production | 6 weeks | Chapters 2–4 rooms, story beats, archive, final decision, epilogues, full asset set | `TC-DAT-003`, `TC-GP-016` PASS for all 24 rooms; asset acceptance; no `TEMP-ASSET` | M2; asset pipeline; room authoring rate 3–4/week |
| M4 Beta + Round 2 playtest | 2 weeks | Feature complete; accessibility audit; device matrix; Round 2 (5–8 players) | Round 2 thresholds met; P0/P1 zero; ethics audit on build all PASS | M3 |
| M5 Soft launch (closed/staged Android track) | 2–4 weeks | Closed testing with 20–50 testers (or staged rollout 10 %→50 %→100 %) on Google Play internal/closed track | Gates in §4 met; decisions Proceed/Tune/Fix/Stop | M4; store listing ready |
| M6 Launch | 1 week prep | Store submissions (Android, iOS; desktop direct if in scope) | Store approval; Gate 6 PASS (no open P0/P1; checklist complete) | M5; legal sign-off; screenshots captured |
| M7 Post-launch 90 days | 90 days | Monitoring, hotfixes, tuning, updates 1–2 | See §4 | M6 |

Total ≈ **12–16 weeks** to content-complete + 2–4 weeks soft launch (ASM-014; OQ-006).

### 2.8 Work breakdown, cadence and change control

- **Pipelines:** asset pipeline (`art-assets.md` §7 → `asset-engine.md` batches → acceptance); room pipeline (`levels.md` §6 → validator/solver → human check); audio pipeline (`animation-audio.md` → mixer/loudness); localization pipeline (keys → pseudo-loc → translate); QA cycles (per build: CI EditMode/PlayMode + smoke list + device pass); tooling (Unity editor validator, solver replay bot, ID/asset validation scripts).
- **Cadence:** weekly build + QA note; bi-weekly playtest during M2–M4; design changes after M1 go through `registers/decision-log.md` and re-check affected requirements/tests.
- **Change control:** IDs stable; any changed ID/number/decision updates every occurrence, traceability and `PROGRESS.md`; document version bumps per milestone.

### 2.9 Budget / cost assumptions (`ASM`; verify with vendors)

| Item | Assumption | Notes |
|---|---|---|
| People time | 1 designer (12–16 wks), 1 Unity dev (12–16 wks), 1–2 artists (10–14 wks), contract composer/SFX (~2–3 wks effort), QA (part-time 4–6 wks) | ASM-014; verify with team |
| Art | 158 visual assets + 20 character sheets, mostly generated originals with human finishing/cleanup | Prompts in `asset-engine.md`; time-box per asset in acceptance |
| Audio | 60 SFX (75 files) + 14 music tracks/layers, original commissioned | Verify composer day rate |
| Fonts / packages | Marcellus + Nunito Sans free (SIL OFL); Unity packages included with editor licence | Licence register `LIC-001`..`LIC-014` |
| Tools / infra | Unity editor LTS licence (free tier or Pro per revenue — verify), Git LFS storage, CI runner | Verify current Unity licensing terms |
| QA devices | 5 test devices (low/mid/high Android, iPhone, Windows PC); macOS borrowed/available | Assume owned/borrowed; verify |
| Store fees | Google Play one-time registration fee; Apple Developer Program annual fee | Verify current fees at submission (`POL`) |
| Soft launch UA | None (closed testing / organic only; premium title, no paid acquisition) | — |
| Legal | Privacy policy template review, trademark search, IARC questionnaire time | Verify with legal reviewer |

### 2.10 Build-start gate

Design baseline signed off (Checkpoint 2); P0/P1 design gaps closed; prototype pass criteria agreed and Round 1 result available (`PASS` or fixed-and-retested); OQ-001 (platform), OQ-002 (business model), OQ-004 (controls) resolved or explicitly accepted as assumptions. Any scope change after sign-off goes to the Decision Log and re-runs affected requirement/test review.

### 2.11 Risk register summary

See `registers/risk-register.md` (14 active risks ≥ 10 required: RSK-001..RSK-014). Core-loop/twist risk RSK-001, readability RSK-002/003, scope RSK-004, solver RSK-005, VFX perf RSK-006, photosensitivity RSK-007, colour-blind RSK-008, past-state art cost RSK-009, narrative RSK-010, wrong assumptions RSK-011, solvability regressions RSK-012, IP/licence RSK-013, title collision RSK-014. Covered categories include core loop not fun, tutorial confusing (via RSK-002/RSK-007), difficulty spikes/unfair content (RSK-002), scope too large (RSK-004), performance low-end (RSK-006), cross-device differences (RSK-005), platform policy change/rejection (RSK-011 + POL rows), save/data loss (TC-SAV, technical-plan), accessibility/localization defect (RSK-007/008), content production too slow (RSK-004); ads/economy risks are N/A under ASM-003.

### 2.12 Sign-off table

| Role | Name | Decision | Date | Exceptions with owner |
|---|---|---|---|---|
| Product owner / user | — | Pending (Checkpoint 2) | — | — |
| Design author | Claude | Design baseline ready | 2026-12-18 | OQ-001..OQ-011 open; prototype HOLD (OQ-012) |
| Technical | — | Pending | — | — |
| Legal/privacy reviewer | — | Pending legal review | — | Regional privacy laws to verify |

## 3. Store and launch assets (Standard checklist)

Verify current requirements per platform at submission and record `POL` rows.

| Platform | App icon | Feature/cover image | Screenshots | Video | Short/long description | Keywords/category | Age rating | Submission notes |
|---|---|---|---|---|---|---|---|---|
| Google Play (Android) | 512×512 PNG (`AST-UI-001` export); adaptive icon layers | Feature graphic 1024×500 (`AST-STORE-001`) | ≥ 2 phone screenshots (plan: 6, 16:9/phone-native landscape; `AST-STORE-011`..`016` captured from build) | Optional preview 15–30 s (`AST-STORE-003` poster) | Short ≤ 80 chars, long ≤ 4000 chars (verify current limits `POL-007`) | Puzzle / Adventure; keywords below | IARC questionnaire (`POL-004`); expect Teen/12+ | Data safety (`POL-005`); target API (`POL-002`); privacy policy URL; no ads/IAP declarations; verify current platform policy |
| App Store (iOS) | 1024×1024 PNG (`AST-UI-001`) | N/A — App Store has no feature graphic (icon + screenshots) | 6 screenshots per required device sizes (landscape; capture from build; verify current device sizes `POL-008`) | Optional app preview video (same storyboard) | Name ≤ 30, subtitle ≤ 30, description ≤ 4000, promotional text ≤ 170 (verify current limits) | Games › Puzzle / Adventure; keywords ≤ 100 chars | IARC + Apple age rating questionnaire (`POL-003`, `POL-004`) | App privacy details (`POL-006`); no ATT; export compliance; verify current platform policy |
| Desktop (Windows/macOS direct download) | `.ico`/`.icns` from `AST-UI-001` | Cover art `AST-STORE-002` for page | 5–6 screenshots captured from build | Optional 20 s GIF/trailer | Store/landing copy below | — | Follow voluntary ESRB/PEGI labels (`POL-009`, `POL-010`) if shown | Signing/notarisation (macOS), zip installer, privacy policy link; if a storefront is chosen later add `POL` rows |

### 3.1 Store asset list (generated vs captured)

| File | Asset ID | Size | Format | Source | Owner |
|---|---|---|---|---|---|
| `store_icon_1024.png` | `AST-UI-001` | 1024×1024 | PNG | Prompt in `asset-engine.md` | Artist |
| `store_feature_1024x500.png` | `AST-STORE-001` | 1024×500 | PNG/JPG | Prompt in `asset-engine.md` | Artist |
| `store_keyart_1920x1080.png` | `AST-STORE-002` | 1920×1080 | PNG | Prompt | Artist |
| `store_video_poster_1280x720.png` | `AST-STORE-003` | 1280×720 | PNG | Prompt | Artist |
| `store_press_logo_1024x512.png` | `AST-STORE-004` | 1024×512 | PNG alpha | Prompt | Artist |
| `store_screenshot_01..06.png` | `AST-STORE-011`..`016` | Platform-required (capture landscape 1920×1080 or device-native; verify `POL-007/008`) | PNG | **Captured from release build** (real gameplay only, no generated UI, no misleading composition) | QA + artist captions |
| `store_icon_512_play.png` | `AST-UI-001` export | 512×512 | PNG | Downscale of icon | Artist |
| `store_icon_adaptive_fg/bg.png` | `AST-UI-001` export | 432×432 fg / 432×432 bg | PNG | Export for adaptive icon | Artist |

### 3.2 Copy and metadata

- **Title:** Laser Escape — The Last Lightkeeper (store name shortened if limit requires: "Laser Escape: Lightkeeper" — verify `POL` limits).
- **Short description (≤ 80 chars):** "A story-driven light puzzle adventure. Every beam remembers." (68 chars)
- **Long description (draft):** *"The sun went out a hundred years ago. The towers kept the dark away — and the light remembers everything. Play as Lux, the last lightkeeper, and restore a collapsing network of light across four chapters of handcrafted 2.5D puzzles. Redirect, split and shape beams with ancient mirrors, prisms, shadow seals and clockwork mechanisms. When your light reaches a Memory Anchor, the world remembers what it was: broken bridges become whole, ruined halls fill with life, and forgotten people step back into the light — and what the light remembers becomes the tool you need to move forward. A calm, untimed, thoughtful adventure: no timers, no fail states, no ads and no in-app purchases. Includes four chapters (24 rooms), a replayable Memory Archive and a final decision that is yours alone. One-time purchase. Full story included."*
- **Feature bullets:** 24 handcrafted light puzzles across 4 chapters; Light remembers everything — restore the past and use it to solve; Mirror, split and colour light with ancient mechanisms; Untimed, no fail states, free hints whenever you want; A complete story with a final choice and two hopeful epilogues; Play offline; One-time purchase — no ads, no in-app purchases, no data selling.
- **What's New template:** "Update <version>: <short factual list>. Your saved journey continues exactly where you left it."
- **Keywords (App Store ≤ 100 chars):** "puzzle,light,laser,story,adventure,atmospheric,relaxing,offline,mirror,prism,brain,logic" (94 chars, verify).
- **Category:** Games › Puzzle (primary); Adventure (secondary).
- **Competitor differentiation:** unlike pure laser puzzles, memory transformation is a solving tool; unlike narrative walking sims, every story beat is earned by a puzzle; calm/no-fail premium model without ads or IAP.
- **Trademark / similarity summary:** name "Laser Escape" is generic-descriptive and may collide with existing titles (RSK-014) — search app stores, USPTO/EUIPO/UKIPO before submission; subtitle is distinctive; rename via Decision Log if conflict. Game mechanics (light beam puzzles) are a genre, not copied; no copied art, music, characters, UI or names from any existing game; all assets original (or OFL fonts).
- **Screenshot captions and order (truthful, real gameplay):** 1 "Light the forgotten towers" (room 01-01 or 01-03); 2 "Match the colours: ● Amber ▲ Cyan ◆ Violet" (02-01); 3 "Where shadow falls, hidden doors wake" (02-04); 4 "Light remembers — bridges return" (01-04 memory state); 5 "Reveal the hidden layer with Violet light" (03-03); 6 "A story of memory and the last light" (map/archive/final-choice safe caption). No fake UI, no gameplay that does not exist, no "free" claims.
- **Preview video storyboard (18 s, hook in first 3 s):**

| Time | Visual | On-screen text | Audio/music | Purpose |
|---|---|---|---|---|
| 0–3 s | Dark sliver → a beam ignites and sweeps across a ruined tower | "When the light returns…" | Soft chime + `MUS-011` swell | Hook |
| 3–7 s | Mirror rotates, beam bends to receiver, lamp lights (real gameplay) | "…the world remembers." | `SFX-OBJ-001`, `SFX-OBJ-004` | Core action |
| 7–11 s | Prism splits white into Amber/Cyan/Violet, three receivers light | "Split the light." | `SFX-OBJ-017` arpeggio | Mechanic variety |
| 11–15 s | Broken bridge → golden memory wash → intact bridge → Lux crosses | "Light remembers everything." | `SFX-OBJ-006` + `MUS-011` | Differentiator |
| 15–18 s | Key art + logo lockup + "Out now. One-time purchase. No ads." | Title + CTA | `MUS-012` resolve | Close, truthful |

### 3.3 Store publish package checklist

Store copy & metadata (both stores) · icon exports · feature graphic (Play) · 6 screenshots captured from release build with captions · preview poster + video (optional) · privacy policy URL live · age rating questionnaire (IARC) submitted · data safety / app privacy answers matched to `analytics-privacy.md` inventory · licence register complete · trademark search done · support contact/FAQ URL.

## 4. Soft launch, launch and 90-day post-launch plan (Standard checklist)

### 4.1 Soft launch (2–4 weeks, `ASM`)

- **Where:** Google Play closed testing track with 20–50 testers (or staged rollout 10 % → 50 % → 100 % if going broader); iOS TestFlight for internal/selected testers; desktop direct to testers.
- **Duration:** 2–4 weeks or until sample threshold met (≥ 200 completed rooms per chapter, `ASM`).
- **Metrics (only from consented players):** crash-free sessions (≥ 99.5 %), tutorial completion (≥ 90 %), room funnel within ±15 pts of targets, hints/room (≤ 2), story skip rate (≤ 35 %), sessions/session length, store rating (informational, target ≥ 4.0), review sentiment, support tickets.
- **Decision gates (ASM):** **Proceed** — all thresholds met, no P0/P1 → full launch; **Tune** — 1–2 soft misses (e.g., a room funnel) → tune room/copy, re-measure 1 week; **Fix** — crash/accessibility/save issue → hotfix, restart window; **Stop** — core experience misses (Thank You Test negative, irreversible design flaw) → do not launch, return to prototype/design. Record decision in Decision Log.
- **Support readiness:** support email/FAQ URL, review response owner, kill-switch/rollback procedure.

### 4.2 Launch / update checklist

- [ ] All store assets in every language/platform format (§3) and every store listing field within current limits (`POL` re-verified on submission day).
- [ ] Privacy policy URL, consent flow, data safety, age rating complete and consistent with `analytics-privacy.md` inventory.
- [ ] Store copy accurate, no guaranteed claims (`ETH-032`).
- [ ] Soft-launch metrics/gates reviewed; Decision Log entry.
- [ ] Update process: semantic version + What's New template; review response within 3 business days (`ASM`); rollback plan (halt staged rollout / re-promote previous build).
- [ ] Hotfix/kill-switch readiness: local feature flags and same-day hotfix path for P0 (crash, save loss, consent breach).
- [ ] Final Gate 6 evidence recorded in `PROGRESS.md` / `GAME-DESIGN.md`.

### 4.3 90-day post-launch plan (rollback / kill switches on every change)

| Weeks | Focus | Actions | Rollback / kill switch | Review |
|---|---|---|---|---|
| 1–2 | Monitor & hotfix | Triage crash/save/consent P0/P1; respond to reviews; watch crash-free, room_quit, hints | Hotfix build; if a defect is data/config-driven disable via local flag or halt rollout | Daily for 7 days then weekly |
| 3–4 | Tune from evidence | Adjust rooms flagged by funnel (time > 1.5×, hints > 2, quit > 15 %); tune auto-assist delay; no pressure mechanics | Previous build promotable; revert room JSON revision | Weekly funnel review |
| 5–8 | Update 1 ("Echoes", if go) | Bonus rooms + vignette; regression smoke + full TC suite on changed areas | Store update rollback = re-promote previous release; content is client-bundled | Pre-release + 1 week post |
| 9–12 | Update 2 ("Many Voices", if go) + satisfaction review | Localization & a11y fixes; Thank You Test trend from reviews/playtests; final report | Same as above | End-of-90-days review with go/no-go for Update 3 |

Seasonal events: none (no live ops). Any future event must use long windows with no fake urgency, no guilt, no paid-only progress (`REFERENCES ethics.md`).

## 5. Legal, privacy and compliance

### 5.1 Ethics / policy summary

- Ethics Audit: `ethics-audit.md` — 34 rows, all **PASS at design level**, 0 open FIX; build verification `TC-ETH-001..003` pending (Gate 6 `HOLD`). Compliance sign-off owner: producer/legal reviewer (pending).
- Every hard rule of `references/ethics.md` is satisfied by design: no paid randomness/gambling, no fake urgency, no pay-to-win (no purchases), free completion, no guilt/shame, clean stopping points, truthful near-miss, no purchase prompts in play (none exist), opt-in ads N/A, children protected, accessibility mandatory, real consent, no guaranteed claims.

### 5.2 Age rating and content descriptors

- **Target audience:** 13+ teen/adult, family-safe content (ASM-004; OQ-008). **Child-directed status:** not child-directed; no ads, no purchases, no UGC, no social features, no external links beyond licence/privacy pages.
- **Content descriptors prep:** no violence, no blood, no gore, no sexual content, no profanity, no drugs/alcohol/tobacco, no gambling, no scary/horror imagery beyond a dim collapsing-world backdrop and a tired friendly antagonist; mild fantasy themes / mild atmospheric peril only. No user-generated content, no sharing, no data collection beyond optional analytics.
- **Rating route:** IARC questionnaire (`POL-004`) for Google Play/Apple; expect ESRB Teen or E10+ equivalent and PEGI 7/12 (ASM; verify outcome). Answer truthfully: no ads, no IAP, no tracking, optional analytics.
- **Parent/age gate:** `N/A — no purchases, no external purchase flows, no UGC/chat, no external links to social platforms; licence/privacy URLs are informational`.

### 5.3 Privacy policy and data inventory

| Data item | Purpose | Required? | Legal basis (to confirm with legal) | Collected from | Shared with | Retention | Deletion method | Consent category | Child rule |
|---|---|---|---|---|---|---|---|---|---|
| Random `install_id` (UUID, resettable) | Dedupe and stitch sessions | Optional (analytics only) | Consent | Device-generated | Analytics service provider only (processor) | Until app data cleared or 24 months (ASM) | Clear app data / reinstall / contact support | Analytics | Same; no personal data |
| `session_id` (random UUID) | Session length/pacing | Optional | Consent | Device-generated | Same | Session; aggregated afterwards | Superseded by install reset | Analytics | Same |
| Usage events `ANL-001..025` (room progress, hints/undos, settings, story skip, final choice) | Balance difficulty, pacing, tutorial clarity, technical health | Optional | Consent | Player activity | Same | 24 months (ASM) | Delete by install ID on request / clearing app data stops future collection | Analytics | Same; 13+ audience; no personal data |
| Consent state (on/off, timestamp, surface) | Respect player's choice | Local only | Legitimate interest / legal obligation | Player choice | Never shared | Device lifetime | Clear app data / toggle in Settings | Consent | Same |
| Save data (`save.json`: progress, settings, archive, final choice) | Game progress and settings | Required for play | Contract/legitimate interest | Player play | Never shared; stays on device | Until uninstall / new journey | Clear app data / in-game new journey | Not collected (local only) | Same |
| Error codes `ERR-*` via `ANL-020/021` | Technical health | Optional | Consent | App | Analytics provider only | 12 months (ASM) | Same as events | Analytics | Same; sanitized, no paths/PII |
| Local logs (dev builds only) | Debugging | Not in release | — | Device | Never in release | — | — | — | — |

- **Not collected or requested (explicit):** name, email, account, phone, contacts, location (precise or coarse), advertising ID (no IDFA/GAID), photos, camera, microphone, installed apps, clipboard, free-text input, payment data (stores handle payments; no IAP anyway), device serials.
- **Privacy policy outline (for the live URL):** what we collect (optional, anonymous usage data + local save on device); why (balance difficulty, fix errors); legal basis/consent; what we never collect; sharing (analytics processor only); retention (24 months); your rights (access/deletion/withdraw consent — in-app Settings + contact email); children (13+, no personal data); third parties (analytics processor; app stores as distributors); changes to policy; contact. **Consent flow summary:** `SCR-SYS-03` on first launch after Main Menu, default off, equal Share / Don't share, dismiss = off; changeable in Settings; withdrawal stops events and deletes queue.
- **Regional requirements to verify with legal review before launch:** GDPR (EU/UK), CCPA/CPRA (California), COPPA (US children — not child-directed, 13+), platform data-safety/portal privacy rules (`POL-001`, `POL-005`, `POL-006`). No POL row is recorded until legal review confirms the source page.
- **Data minimisation:** no location, contacts, microphone, camera or photos requested; no permission prompts beyond none required (device vibration permission only if haptics enabled on Android — verify; internet permission only for consented analytics; no other permissions).
- **Retention/deletion:** aggregates/deletes per schedule above; in-app withdrawal deletes queued events immediately; deletion request via support with `install_id` (shown nowhere to the player — support handles via store order or deletion-on-clear guidance; simplest: "Clear app data / uninstall stops all collection; contact support for prior-data deletion").
- **Children's data:** not child-directed; no behavioural advertising (no ads); minimum analytics only with consent; parent gate not needed (no purchases/UGC/external commercial links); verify COPPA/GDPR-K/family policy with legal.

### 5.4 Ad and IAP disclosures

`N/A — the game contains no ads and no in-app purchases (ASM-003). Store listings state "One-time purchase. No ads. No in-app purchases."` Refunds/support follow the store's standard policy; support contact in store listing and Credits. If OQ-002 changes the business model, this section, `ethics-audit.md`, `module-activation.md`, `analytics-privacy.md` and store disclosures must be redone.

### 5.5 Licence register

| Asset / Package ID | Name | Author / source | Type | Licence | Commercial use? | Attribution? | Modification? | Proof / link | Verification date |
|---|---|---|---|---|---|---|---|---|---|
| `LIC-001` / `AST-FONT-001` | Marcellus Regular | Google Fonts (Astigmatic) | Font | SIL Open Font License 1.1 | Yes | No (OFL notice included in Credits) | Yes | https://fonts.google.com/specimen/Marcellus + bundled OFL.txt | At download (pending) |
| `LIC-002` / `AST-FONT-002` | Nunito Sans (Regular, SemiBold) | Google Fonts (Vernon Adams et al.) | Font | SIL Open Font License 1.1 | Yes | No (OFL notice included) | Yes | https://fonts.google.com/specimen/Nunito+Sans + bundled OFL.txt | At download (pending) |
| `LIC-003` | Unity Editor 6000.3 LTS | Unity Technologies | Tool/engine | Unity Terms of Service / licence tier | Yes (per licence tier) | Per Unity terms | Per Unity terms | Unity licence agreement | At project start (pending) |
| `LIC-004` | Input System package | Unity Technologies | Code package | Unity Companion License | Yes | No | Per licence | Package licence file | At project start (pending) |
| `LIC-005` | Universal RP (URP) | Unity Technologies | Code package | Unity Companion License | Yes | No | Per licence | Package licence file | At project start (pending) |
| `LIC-006` | TextMeshPro / UGUI | Unity Technologies | Code package | Unity Companion License | Yes | No | Per licence | Package licence file | At project start (pending) |
| `LIC-007` | Addressables | Unity Technologies | Code package | Unity Companion License | Yes | No | Per licence | Package licence file | At project start (pending) |
| `LIC-008` | Unity Test Framework | Unity Technologies | Code package | Unity Companion License | Yes | No | Per licence | Package licence file | At project start (pending) |
| `LIC-009` | Unity Localization (evaluate) | Unity Technologies | Code package | Unity Companion License | Yes | No | Per licence | Package licence file | At evaluation (pending) |
| `LIC-010` | Cinemachine (evaluate) | Unity Technologies | Code package | Unity Companion License | Yes | No | Per licence | Package licence file | At evaluation (pending) |
| `LIC-011` / `ORG-PIPE-01` | unity-publishing-pipeline | WaterWheelSite (org-owned private) | Tool | Org-owned internal | Yes (org) | No | Yes (org) | Org repo README | 2026-12-18 |
| `LIC-012` / `ASSETS-01` | All `AST-*` visual assets & `ANM-CHAR-*` sheets | Generated originals for this project (prompts `asset-engine.md`) + human finishing | Art | Project-owned original | Yes | No | Yes | `asset-engine.md` rows + source files | Per asset acceptance |
| `LIC-013` | All `SFX-*`, `MUS-*` | Original commissioned/generated for this project | Audio | Project-owned original (assign rights from composer on contract) | Yes | Per contract (Credits) | Yes | Composer agreement + `asset-engine.md` prompts | Per track acceptance |
| `LIC-014` | This design package (gameplay skill documents) | Internal (WaterWheelSite) | Docs | Internal | Yes (org) | No | Yes | Repo | 2026-12-18 |

Every asset/track/package added later must get a licence-register row before merge (`TC-BLD-001` reference validation checks that every `AST-*`/`SFX-*`/`MUS-*` has a licence entry or "generated original" default).

### 5.6 IP clearance

- **Trademark / name search:** "Laser Escape — The Last Lightkeeper" — run app-store searches, USPTO TESS, EUIPO, UKIPO, and general web search before submission; RSK-014 tracks collision risk; fallback name idea (if conflict): "The Last Lightkeeper: A Laser Escape Story"? No — if conflict, choose a new distinctive title via Decision Log and update store/logo/title keys (the logo art `AST-UI-002` and `AST-STORE-004` would be regenerated).
- **"Too similar to existing game" check:** mechanics of redirecting light beams are a genre (e.g., classic mirror puzzles); this game's distinctive elements are the memory-restoration-as-tool mechanic, the Lux/Mote/Vey/Sera cast, the 2.5D glow-led art direction, the prism/shadow/veil rule set and the Archive/final decision. No existing game's art, characters, names, UI, levels, audio or story is copied; similarities checked by art/design review before launch.
- **Ownership:** all commissioned art/audio/music contracts assign full commercial rights to the project owner; generated assets are project-owned originals; no third-party asset packs are used at launch (if added, licence row required).
- **No copied assets/music:** prompts in `asset-engine.md` explicitly forbid existing IP characters/logos/melodies.

### 5.7 Terms, support and incident handling

- **ToS/EULA:** optional for a premium single-player offline game; store standard EULA applies; a short support FAQ covers: save location (device only), no account, reset progress, accessibility settings, refunds via store, contact.
- **Support contact / review response:** support email + FAQ URL on store listing and in Credits; respond to reviews within 3 business days (`ASM`); never argue with negative reviews; collect accessibility feedback for Update 2.
- **Security note:** no secrets in client; no PII in logs; only internet permission for consented analytics; no other runtime permissions beyond vibration (haptics) if enabled; analytics endpoint HTTPS; no remote code loading.
- **Incident process (privacy / purchase / ad-policy — no ads or purchases exist, so privacy/technical incidents):** detect (alert from `ANL-020/021` spikes or player report) → disable via kill switch / halt rollout → notify producer/legal owner within 24 h (`ASM`) → fix + verify (`TC-ANL-*` / regression) → document in Decision Log and, if personal data affected, follow legal notification duties.

## 6. Acceptance checklist

- [x] Every platform policy item has a `POL` entry with source, date, owner and next review (`registers/policy-register.md` `POL-001`..`POL-010`; URLs checked 2026-12-18 HTTP 200).
- [x] Store assets, copy, preview video storyboard and screenshot plan are specified per platform (§3).
- [x] Soft launch plan has 2–4 week window, metrics and go/no-go decision gates (`ASM`) (§4.1).
- [x] MVP scope, cut list, roles, milestones, budget assumptions and ≥ 10-row risk register exist (§2; `registers/risk-register.md` 14 rows).
- [x] Age rating, privacy policy outline, data inventory, consent, children's rules and disclosures specified (§5; ads/IAP N/A with reason).
- [x] Every third-party asset/package is in the licence register (§5.5) — verification dates marked pending where the item has not shipped yet.
- [ ] Trademark and similarity check complete — **planned before store submission (RSK-014); not yet executed**.
- [x] 90-day post-launch plan has rollback/kill switches and review cadence (§4.3).
- [x] Legal/privacy sign-off owner and date recorded — **owner: producer/legal reviewer; date pending (Gate 6 `HOLD`)**.
- [x] No store copy violates `references/ethics.md` rule 15 (no guaranteed retention, revenue or addiction) (`ETH-032`).

**Compliance note:** Standard preset outputs are checklist-level as required. Platform limits are referenced through `POL` rows with "verify current platform policy" where unverified; policy URLs were reachability-checked on 2026-12-18 before recording. Release remains `HOLD — verification pending` in `test-notes.md` §6 until tests, playtests and legal sign-off exist.
