# Unity Technical Plan — Laser Escape — The Last Lightkeeper

Owner module: `modules/unity-engineering.md`. General principles live in `references/unity-production-standards.md`; dimension rules in `references/dimension-and-camera-guide.md`; domain rules in `mechanics.md`; data format in `levels.md`; test design in `test-notes.md`; reuse decisions in `reuse-register.csv`.

Conventions: `ASM` on all unvalidated numbers. No vendor/SDK names for analytics, crash reporting, IAP, consent or notifications — those sit behind abstract interfaces (and ads/IAP/notifications do not exist in this game).

## 1. Technical baseline

| Item | Decision | Exact version or rule | Reason | Owner |
|---|---|---|---|---|
| Unity version | LTS version policy | **Unity 6000.3 LTS** — record exact patch at project start; org tooling evidence references editor `6000.3.30f1` (FACT-PROJECT: `WaterWheelSite/unity-publishing-pipeline` README). Verify current LTS at project start | Stability, long-term support | Programmer |
| Render pipeline | URP (Universal Render Pipeline) with **2D Renderer + 2D Lights** and post-processing (bloom, vignette) | URP 17.x bundled with Unity 6000.3 LTS | 2.5D lighting, bloom/glow, mobile performance | Programmer |
| Scripting backend | IL2CPP for Android/iOS; Mono only in Editor | IL2CPP | Performance, stripping, store requirements | Programmer |
| Minimum OS / store requirements | Android 8.0 (API 26)+, target the API level currently required by Google Play (`POL-002`, verify at build); iOS 15+ (verify current App Store minimum, `POL-003`); Windows 10 64-bit, macOS 12+ | Verify current platform policy (`POL`) | Compatibility | Programmer |
| Input | Unity **Input System** package 1.x behind `GAME-INPUT-01` intent layer | Touch, mouse, keyboard, optional gamepad | Touch/mouse/keyboard parity | Programmer |
| UI text | TextMeshPro (UGUI) with `LocalizedText` component | TMP 3.x bundled | Crisp scalable text, string keys | Programmer |
| 2D tools | Sprites, Sorting Groups, 2D Lights, Sprite Atlas, Animation/TweenDriver; no 3D physics/nav | — | Match 2.5D sprite representation (ASM-015) | Programmer |
| Data format | Room definitions: JSON (`room-schema/1`, `data/rooms/*.json`, validated) loaded into `ScriptableObject`/POCO models; config via ScriptableObjects; save via JSON | — | Designer workflow, validation, determinism | Programmer + designer |
| Testing | Unity Test Framework (EditMode + PlayMode) + solver replay bot | UTF 1.4.x bundled | Automated regression | Programmer |
| Localization | Keyed string table (`Strings_en.json` / ScriptableObject) via `GAME-LOCALIZATION-01`; Unity Localization package evaluated at implementation | English launch (`ASM-013`) | String keys, no baked text | Programmer |
| Version control | Git with Git LFS for binary art/audio sources; `.gitignore` at repo root (Unity-generated folders, `.claude/`, secrets) | LFS for `*.png`, `*.psd`, `*.wav`, `*.ogg`, `*.fbx` in `ArtSource/` | Team workflow | Programmer |
| Build automation | Adopt `WaterWheelSite/unity-publishing-pipeline` via `CONFIGURE` (reuse row `ORG-PIPE-01`) for profile-driven builds; fallback manual Unity CLI batch build | Python 3.11+, Unity build modules | Consistent per-target builds | Producer |

## 2. Architecture and key systems

Layers (aligned to `references/unity-production-standards.md` §2, scaled to project size):

- `Game.Domain` — pure C# rules: `BeamSolver`, `OpticsRules`, `RoomState`, `GoalEvaluator`, `HintStep` types, `ActionHistory`. No UnityEngine types except value structs (or none).
- `Game.Application` — `RoomSession` state machine, `ProgressService`, `HintService`, `TutorialService`, `ConsentService`.
- `Game.Infrastructure` — `SaveService`, `AnalyticsRecorder` (abstract adapter), `LocalizationTable`, `PlatformLifecycle`.
- `Game.Presentation` — MonoBehaviours: room view builders, `BeamRenderer`, `VfxDirector`, `CameraRig`, `AudioManager`, UI screens/popups, `TweenDriver`.
- `Game.Content` — ScriptableObjects: `RoomCatalog`, `ChapterConfig`, `GameConfig`, `StringsTable`; room JSON files under `StreamingAssets/data/rooms/` (or Addressable TextAssets) validated at build.
- `Game.Tests` — EditMode (domain, solver, save, analytics recorder) and PlayMode (flows, UI smoke, input).

**Scene loading:** `Boot` (bootstrap services, load save/config/strings) → `Menu` → `JourneyMap` → `Gameplay` (single scene; rooms assembled from data into pooled prefabs; chapter art/audio groups via Addressables load on demand, unloaded on return to map; ≤ 0.8 s room load target). Overlays are prefabs instantiated additively. Object pooling for beam ribbons, particles, toasts, list items.

**Key system table**

| System | Responsibilities | Interface / events | Failure and offline behaviour | Test hooks |
|---|---|---|---|---|
| Input (`GAME-INPUT-01`) | Map touch/mouse/keyboard/controller to intents; focus navigation | `IInputIntents`: WalkLeft/Right, Select, Activate, SlideRail, CycleChannel, Undo, Reset, Hint, Pause, Skip, Back; events | Input ignored when overlay open; device disconnect → keyboard/mouse still works | `FakeInputSource` in PlayMode tests; TC-INP-001..004 |
| Room content loader (`GAME-ROOM-01`) | Load JSON → validate schema → build `RoomDefinition` → hand to view | `LoadRoom(roomId)`, `ValidateRoom(def) → ValidationReport` | Invalid room → `SYS-012` error dialog + log `ERR-ROOM-001`; previous room remains completable | Validator unit tests with corrupt fixtures; TC-DAT-001..004 |
| Beam solver (`GAME-BEAM-01`) | Pure deterministic resolution + settle loop + loop guard | `ResolveRoom(def, edits) → RoomState`; `OnStateChanged` | Non-converging → keeps previous stable state, logs `ERR-ROOM-003`; loop guard terminates branches | EditMode rule tests; 100-run determinism; TC-GP-001..009 |
| Room session (`GAME-SESSION-01`) | State machine (`SYS-001..014`), action history, undo/reset/restart, safe-revert, exit flow | `ApplyAction`, `Undo`, `Reset`, `Restart`, `Pause`, `Resume`, events `GoalMet`, `RoomCompleted`, `Reverted` | No fail state; invalid action ignored/disabled; app background auto-pauses + saves | PlayMode flow tests; TC-GP-010..016 |
| Progress (`GAME-PROGRESS-01`) | Room completion, sequential unlocks, chapters, archive discoveries, final choice, epilogue flag | `CompleteRoom`, `DiscoverMemory`, `IsUnlocked`, `SetFinalChoice`, `GetArchive` | Write-through to save; works offline only | TC-PRG-001..004 |
| Save (`GAME-SAVE-01`) | Versioned atomic JSON save + backup + migration + corruption fallback | `Save(SaveData)`, `Load() → SaveData`, `TryRestoreBackup()` | Storage full/IO error → keep previous save + backup, warn via `SCR-SYS-05`, `ANL-021`; continue in memory | TC-SAV-001..006; fault-injection adapter |
| Hint service (`GAME-SOLVER-01`) | Solver BFS over action states; 3-tier hints from current state | `Solve(def)`, `NextStep(def, state) → HintStep` | If no path from a state → hint offers Reset; solver runs in < 50 ms on room load (ASM) | Solver replay of all 24 rooms; TC-GP-020..022 |
| Tutorial service (`GAME-TUTORIAL-01`) | Prompt state per room, skip all, replay, persistent flags | `ShowFor(roomId, state)`, `SkipAll()`, `ReplayTips()` | Missing string key → key name shown, logged | TC-TUT-001..005 |
| Audio manager (`GAME-AUDIO-01`) | Music base/melody layers, ducking, SFX voice pool, quiet dip, haptics | `PlayMusic(id)`, `PlaySfx(id)`, `Duck(db, ms)`, `Haptic(id)`, mixer get/set | Missing clip → silent + `ERR-AUDIO-001`; focus loss ducks/mutes and restores | Recorder adapter counts calls; TC-AUD-001..009 |
| Analytics wrapper (`GAME-ANALYTICS-01`) | Event schema, consent gate, queue cap 200, dedupe, PII-free | `Track(eventId, params)`, `SetConsent(bool)`, `Flush()` | No consent → no-op; offline → queue capped; provider failure → retry backoff, never blocks game | `RecordingAnalyticsAdapter`; TC-ANL-001..006 |
| Consent (`GAME-CONSENT-01`) | Store/read consent, first-launch flow, withdrawal deletes queue | `GetConsent()`, `SetConsent(bool)`, `OnConsentChanged` | Default off; choice saved offline; rejecting changes nothing in play | TC-ANL-001..004 |
| Localization (`GAME-LOCALIZATION-01`) | Key lookup, text-size scaling, font fallback | `Get(key)`, `SetLanguage(code)`, `SetTextScale(1.0/1.5)` | Missing key → fallback English + visible key in dev builds | Pseudo-localization test; TC-A11Y-007..009 |
| UI manager (`GAME-UI-01`) | Screen stack, popups, back, focus, 300 ms debounce, safe-area root, toasts | `Push(screen)`, `Pop()`, `ShowPopup(id)`, `Back()` | Missing target → ignore + log `ERR-UI-001`; rapid taps debounced | PlayMode UI smoke; TC-UI-001..012 |
| Camera rig (`GAME-CAM-01`) | Side orthographic framing, parallax factors, cinematic transitions, reduced motion cuts | `PlayIntro(room)`, `FocusOn(cell)`, `PlayStoryShot(id)`, `SetReducedMotion(bool)` | Reduced motion → instant cuts | TC-ANI-004 |
| VFX director (`GAME-VFX-01`) | Beam ribbons, glow, colour-combo steps, memory wash, pooling, flash limits | `SetBeamState(RoomState)`, `PlayCombo(step)`, `PlayMemoryReveal(anchorId)`, `PlayRevert()` | Reduced motion → static substitutes; flash limiter caps flashes | Flash analysis TC-A11Y-005; TC-ANI-001..008 |
| Error handling | Catalog `ERR-*`, sanitized logs, user-friendly dialog | `ErrorBus.Report(code, context)` | Never exposes raw errors/PII; retry loop max 2 | TC-ERR-001 |
| Platform lifecycle (`PlatformLifecycle`) | App pause/resume/focus, Android back, low-memory warning, quit | `OnPause`, `OnResume`, `OnBack`, `OnLowMemory` | Pause + save on background; low memory → trim pools, unload unused chapter assets | TC-PLT-001..004 |
| Feature flags / kill switches | Local config flags: `tutorial_enabled`, `hint_tier3_enabled`, `auto_assist_delay_s`, `character_anim_quality`, `analytics_enabled` | `Flags.Get<T>(id)` | Safe defaults when config missing | Unit tests |

**Explicit N/A systems:** Ad system, IAP system, Notification system, Economy — `N/A — no ads, IAP, notifications or currency exist (ASM-003; module activation)`. No interfaces for them are built (avoid unused abstraction).

## 3. Save system

- **What is saved (`SaveData` v1):** `schema_version` (int), `profile_created_at`, `tutorial_complete` (bool), `tutorial_seen[]` (prompt IDs), `rooms_completed[]` with `{room_id, hints_used, undos_used, resets_used, time_in_room_s}` (for Room Complete and truthful summaries only), `current_room_id`, `chapters_completed[]`, `archive_discovered[]` (ordered `STB` memory IDs), `beats_seen[]`, `narrative.final_choice` (`NONE|RELIGHT|RELEASE`), `epilogue_seen`, `settings {sfx_volume, music_volume, haptics, reduced_motion, high_contrast, colour_mode, text_size}`, `consent {analytics: bool, decided: bool}`, `stats` (optional light counters). In-room manipulations are **not** persisted: unfinished rooms restart from their initial state; solved rooms are saved on `SYS-009`.
- **When saved:** immediately after `room_complete`, `chapter_complete`, `final_choice_made`, any setting or consent change (debounced 300 ms), and on app pause/background (`SYS-013`). Rapid saves are debounced.
- **Atomic write:** write `save.tmp` → flush → `File.Replace(save.tmp, save.json, save.bak)`; keep one `save.bak`; max save size **64 KB** (ASM).
- **Corruption recovery:** on load, if `save.json` fails parse/checksum → try `save.bak`; if that fails → show `SCR-SYS-05` ("We couldn't read your saved journey. Start fresh?" Start fresh / Try backup again) and log `ERR-SAVE-002`. Never delete a readable backup until a new save succeeds.
- **Versioning & migration:** `schema_version` integer; migration chain `Migrate_v1_to_v2(SaveData)` etc. runs sequentially on load; unknown newer version → refuse to overwrite (warn). Example: adding `colour_mode` in v2 — `v1` lacks the field; migration sets default `"default"` and bumps version; regression test loads a v1 fixture.
- **Clock manipulation:** `N/A — no timers, streaks, daily rewards or offline earnings exist`. Timestamps are informational only and never gate content.
- **Offline / no-cloud:** everything is local (`Application.persistentDataPath/save.json`); no cloud save; reinstall clears progress (store listing states "Progress is saved on this device"). No account exists.
- **Save tests (`TC-SAV-001..006`):** kill mid-write (temp file ignored); storage full; corrupted main file → backup; corrupt both → safe reset dialog; rapid saves; v1→v2 migration fixture; app background during save; reinstall = fresh profile.

## 4. Determinism and repeatability

- **Physics determinism plan: `N/A — deterministic rules only; no Unity physics (Rigidbody/Collider physics) is used for gameplay outcomes`.** Movement is grid-authorised tweening; `ResolveRoom` is a pure integer function (see `mechanics.md` §3, §5).
- **Settle loop:** ≤ 8 iterations with convergence requirement; `GAME-SOLVER-01` and `GAME-ROOM-01` reject non-converging rooms at authoring/validation time.
- **Repeatability proof:** 100 repeated `ResolveRoom` evaluations of 20 room states (5 sample rooms × 4 states) produce identical serialized `RoomState` on at least two device classes (low-end Android + desktop) — `TC-GP-001`, `TC-PRF-003`.
- **Seeded randomness:** gameplay uses no randomness. Any cosmetic variation (pitch variation ±2–4 %, particle jitter) uses a per-session seeded `IRandomService` (`seed = session timestamp`), logged for QA replay; cosmetic seed never affects logical state.
- **Stuck / out-of-bounds detection:** `N/A — Reset is always available; solver guarantees exit reachability in goal state`; safe-revert handles Lux on vanished tiles.
- **Low FPS / resume:** logic resolves on input synchronously; animations catch up to deterministic end state; on resume the room is rebuilt from saved entry state (solved rooms) or initial state.

## 5. Performance budgets

All values `ASM` starting budgets; profile on real devices and tune. **Target 60 FPS, never below 30 FPS** everywhere.

| Metric | Low-end Android (2 GB RAM class, 720p–1080p) | Mid Android | High Android | Desktop (Windows/macOS) | Notes |
|---|---|---|---|---|---|
| Target FPS | 60 target, floor 30 | 60 | 60 | 60 | Validate on real devices |
| Draw calls (room) | ≤ 90 | ≤ 120 | ≤ 150 | ≤ 150 | Sprite atlas + SRP batcher; pooled beams |
| Working memory | ≤ 450 MB | ≤ 700 MB | ≤ 900 MB | ≤ 1.2 GB | Measure with Memory Profiler |
| Install / build size | ≤ 120 MB AAB | ≤ 120 MB | ≤ 120 MB | ≤ 250 MB | Verify store limits via `POL` |
| Cold start → Main Menu | ≤ 3.5 s | ≤ 2.5 s | ≤ 2.0 s | ≤ 2.0 s | From tap to interactive menu |
| Room load (map → ACTIVE) | ≤ 0.8 s | ≤ 0.6 s | ≤ 0.5 s | ≤ 0.5 s | Addressables preload chapter |
| Restart / Reset to playable | ≤ 0.5 s (meets ≤ 1 s rule) | ≤ 0.4 s | ≤ 0.3 s | ≤ 0.3 s | `REQ-008` |
| GC allocation per frame in gameplay | 0 B steady-state (≤ 1 KB transient budget) | 0 B | 0 B | 0 B | No per-frame allocations in hot paths; pooled VFX/UI |
| Texture memory (in room) | ≤ 160 MB | ≤ 220 MB | ≤ 260 MB | ≤ 320 MB | Per-chapter atlas |
| Audio memory (decoded + compressed) | ≤ 24 MB | ≤ 28 MB | ≤ 32 MB | ≤ 32 MB | Streaming music, mono SFX |
| 30-minute soak | No leaks, stable FPS ≥ 55, no memory growth > 10 % | same | same | same | Required before release |

- **Battery / heat check:** 20-minute continuous play on low-end Android with charge delta and thermal throttling observation recorded (ASM; warn if device throttles below 30 FPS).
- **Memory-warning handling:** `OnLowMemory` → clear pools, unload non-current chapter groups, drop Addressables handles; never crash or lose state.
- **WebGL context loss:** `N/A — no web target at launch (ASM-002)`.
- **Measured in worst-case room:** `LVL-04-06` with 3 simultaneous channels, prism split, past-mirror, memory wash and Heart Core VFX.

## 6. Platform adaptation

| Platform | Build format and size rule | Session expectation | Features trimmed | Input | Ad flow differences | Save/lifecycle notes |
|---|---|---|---|---|---|---|
| Android | AAB (App Bundle) via Google Play; verify current size limits (`POL-002`) | 10–20 min landscape sessions | Low-end tier: `character_anim_quality=low`, fewer background particles, lower bloom resolution | Touch primary; gamepad optional | `N/A — no ads` | `persistentDataPath`; back button → Pause/back; onPause saves; Android auto-backup (verify data safety, `POL-005`); target API level per `POL-002` |
| iOS | IPA via App Store / TestFlight; verify current limits (`POL-003`) | same | same tiering | Touch primary; gamepad optional | `N/A — no ads` | back gesture maps to Pause/back; background save; safe-area notch in landscape; App privacy details per `POL-006` |
| Windows / macOS desktop | Standalone (x64, universal macOS); verify notarisation requirements at build (`POL-003`) | Keyboard + mouse sessions | None | Mouse + keyboard; gamepad optional; keyboard-only path supported | `N/A — no ads` | Window resize re-runs CanvasScaler; Alt-Tab focus loss → Pause + duck; quit confirm on Main Menu |

**Policy register:** `registers/policy-register.md` `POL-001`..`POL-010` (checked 2026-12-18, owners and next review dates recorded). Every platform rule in this plan points there with "verify current platform policy" where a limit may change.

**Lifecycle notes:** all platforms — `OnApplicationPause(true)`/focus loss → `SYS-013` pause + atomic save + audio duck/mute; `OnApplicationFocus(true)` → `ANM-UI-005` resume fade, re-enable input after 150 ms; low-memory kill → safe because state is saved on pause and completed rooms are atomic. Orientation locked landscape (mobile). Touch/mouse hybrid (desktop touchscreens) handled by Input System automatically.

## 7. Build and release

- **Versioning:** semantic version `MAJOR.MINOR.PATCH` + build number (`0.1.0+build.N`); displayed on Splash/Menu/Credits. Package version of this design document: `1.0.0`.
- **Build profiles:** `dev` (debug, cheats, verbose logs), `staging` (release rules, test analytics adapter), `release` (stripped, production).
- **Signing:** Android upload keystore stored in secure vault (not in repo); iOS certificates/provisioning via App Store Connect; CI secrets never committed.
- **Artifact naming:** `laser-escape_<version>_<platform>_<build>.aab|ipa|zip`; artifacts stored in release storage with checksum.
- **Reproducible build steps (CI):**
  1. Checkout + LFS pull; pin Unity `6000.3.x` patch and package lock file.
  2. Compile all assemblies (no errors/warnings-as-errors on domain).
  3. EditMode tests: beam rules, solver replay all 24 rooms, room data validation, save migration, analytics recorder.
  4. PlayMode smoke: Boot→Menu→Map→Room→Complete→Pause→Resume; consent gating; input intents.
  5. Content validation: every room JSON passes schema + solver; every `STB`/`MUS`/`ANM`/`SFX`/`SCR`/`AST`/`ANL` ID referenced exists in registry; asset reference validation.
  6. Asset validation: import settings, atlas sizes, missing sprites/clips; no `TEMP-ASSET` in staging/release.
  7. Unity batch build per target (or `unity-publishing-pipeline` `build` with project profile).
  8. Size check against budgets; archive artifact + test report.
- **Release checklist (Standard):** all P0/P1 TC pass; zero open P0/P1 defects; ethics audit verified on build; accessibility passes; policy rows re-verified (`POL-001`..`010`); store assets/copy ready (`release-legal.md`); privacy policy URL live; playtest Round 2 pass; cheats stripped proof; licence register complete.
- **Rollback:** app-store release rollback plan (halt staged rollout via Play Console / phased release pause on App Store); desktop: previous installer kept; content is client-bundled so a bad build is replaced by hotfix version, not remote config; feature flags default safe.
- **Debug / cheat menu (QA only):** access: tap the version text 7 times in Settings (dev/staging builds only). Cheats: `unlock all rooms`, `jump to room LVL-XX-XX`, `complete current room`, `show solver solution overlay`, `show beam state debug overlay`, `toggle FPS/GC graph`, `force mechanism state`, `trigger memory anchor PS/ES preview`, `reset save`, `dump ResolveRoom JSON`, `set analytics consent (debug)`. **Strip proof:** all cheat code wrapped in `#if UNITY_EDITOR || DEVELOPMENT_BUILD`; release IL2CPP build automated test scans `global-metadata.dat`/strings for cheat symbols and asserts absence (`TC-BLD-001`); cheat entry gesture disabled in release.

## 8. Coding standards and hygiene

- Naming: `PascalCase` types/methods, `_camelCase` private fields, `Async` suffix for async; assemblies per layer; namespaces `LaserEscape.Domain` etc.
- No magic numbers in code: rule constants (loop guard 400, settle iterations 8, 96 px cell) in `RoomRules`/config constants; tuning values data-driven (`GameConfig`).
- Code review: every PR reviewed by one other dev (or self-review checklist while solo); domain rules reviewed by designer.
- Logging levels: `Log.Info` for lifecycle only in staging; no per-frame logs; no PII ever (`GAME-ANALYTICS-01`/error catalog sanitized).
- Error handling: domain returns result types (no exceptions for flow); boundary layers catch and map to `ERR-*`.
- Git: trunk `main`, short-lived feature branches, conventional commit prefixes; large files via LFS; architecture decisions recorded in `registers/decision-log.md`.
- Third-party packages (Unity Registry, Unity Companion licences; recorded in licence register): Input System, Universal RP, TextMeshPro/UGUI, Addressables, Test Framework, Unity Localization (evaluate), optional Cinemachine (evaluate for `GAME-CAM-01`). No ad/IAP/analytics SDKs bundled in the base build.

## 9. Technical acceptance criteria

- [x] Unity version, render pipeline, packages and reproducible build steps are recorded (§1, §7).
- [x] Every system has responsibility, interface, failure/offline behaviour and test hook (§2).
- [x] Ad/IAP/analytics/consent/notifications behind interfaces that work offline; core gameplay never depends on them — analytics/consent behind interfaces; ads/IAP/notifications do not exist (N/A with reason).
- [x] Save is atomic with backup, version number and migration; clock manipulation handled (`N/A — no timers` stated).
- [x] Physics determinism approach is honest and testable (`N/A — deterministic rules only`; 100-run repeatability test defined) (§4).
- [x] Performance budgets include 60 FPS target / 30 FPS floor, memory, load time, build size and a 30-minute soak test (§5).
- [x] Platform adaptation table covers every target platform; policy entries exist in `registers/policy-register.md` (§6).
- [x] Debug/cheat menu is listed and proved stripped from release (§7, `TC-BLD-001`).
- [x] Multiplayer is not requested and no networking is designed (`N/A — not requested`).
- [ ] Budgets, determinism and build steps verified on real devices/builds — **HOLD — awaiting build (TC-PRF-001..006, TC-BLD-001, TC-GP-001)**.

**Compliance note:** no vendor ad/analytics/IAP tool is named. Public policy URLs recorded only after a reachability check on 2026-12-18 (HTTP 200). All reference IDs (`GAME-*`, `ERR-*`, `TC-*`) resolve in `registers/id-registry.md` / `test-notes.md`.
