# Analytics and Privacy — Laser Escape — The Last Lightkeeper

Owner module: `modules/analytics-and-privacy.md`. Legal disclosure, data inventory and privacy policy outline live in `release-legal.md` §5. Consent UI lives in `screens-and-ui.md` (`SCR-SYS-03`, `SCR-SYS-02`). System wrapper `GAME-ANALYTICS-01` / `GAME-CONSENT-01` are described in `technical-plan.md`.

Activation: **ACTIVE** (Standard preset, minimal consent-gated telemetry to validate difficulty curve, pacing and tutorial clarity). Business model premium, no ads, no IAP, no notifications, no retention features → no ad, purchase or notification events exist.

All numbers are `ASM`. No personal data is collected.

## 1. Principles and privacy

- **Consent first:** no analytics event of any kind fires before the player explicitly chooses "Share usage data" on `SCR-SYS-03`. Default state is **off**. Declining keeps the game 100 % playable and changes nothing in gameplay, content, hints, story or endings. Consent can be withdrawn at any time from Settings; withdrawal takes effect immediately and queued unsent events are deleted.
- **No personal data:** no names, emails, account IDs, phone numbers, contacts, precise or coarse location, advertising identifiers (no IDFA/GAID), device serials, photos, microphone/camera, free-text input, clipboard or installed-app lists. The only identifier is a **random per-install ID** (UUID generated on device, resettable by clearing app data/reinstall) used solely for dedupe and session stitching.
- **Data minimisation:** only what answers the stated questions (difficulty, pacing, tutorial clarity, technical health). Non-analytics data (save file, settings, consent, archive) stays on-device and is never transmitted.
- **Consent record:** the local consent choice (`on/off`, timestamp) is saved offline and respected offline. The single `consent_changed` event is the only signal sent when the player has accepted; when the player declines, nothing is sent.
- **Offline queue:** consented events are queued when offline (cap **200 events**, oldest dropped first), stored with timestamp and dedupe key, flushed in batches of ≤ 20 on reconnect with exponential backoff (5 s → 10 s → 20 s → 60 s max). Duplicate keys are discarded server-side/device-side.
- **Abstract wrapper only:** `GAME-ANALYTICS-01` exposes `Track(eventId, params)`, `SetConsent(bool)`, `Flush()`; no vendor SDK is named in this package and none is hard-wired into gameplay. Swapping provider = new adapter behind the interface.
- **No PII in logs:** errors are logged as catalog error codes (`ERR-*`) and sanitized context enums; never stack file paths, tokens, save contents or personal data.
- **Child-directed mode:** audience is 13+ (`ASM-004`); no child-directed specific data collection exists because no personal data or advertising ID is collected at all. If OQ-008 changes the audience to under-13, analytics is reduced to on-device-only (no transmission) unless legal review approves otherwise.
- **Warning signs get design fixes:** if telemetry shows frustration or drop-off, the response is to fix the room, prompt, timing or copy — never to add pressure, timers, streak guilt, ads or purchases.

## 2. Event schema

All events `snake_case`, version 1, prefixed logically by `ANL` ID in the registry; `install_id` (random UUID) and `session_id` (random UUID per launch) are attached by the wrapper to every event, never as gameplay parameters. Consent category is `Analytics` for all events except `consent_changed` (`Consent`). Every event is `Offline allowed = Yes`.

| Event ID | Event name | Version | When fired | Parameters (name: type, required/optional) | Consent category | Offline allowed? | Dedupe key | Purpose / decision |
|---|---|---|---|---|---|---|---|---|
| `ANL-001` | `app_open` | 1 | Cold start reaches Main Menu, only if consent is already granted | `app_version`:string req; `platform`:enum `ios\|android\|windows\|macos` req | Analytics | Yes | `app_open:{install_id}:{launch_ts}` | Sessions, version/platform mix |
| `ANL-002` | `first_open` | 1 | First Main Menu after install, only if consent granted | `app_version`:string req; `platform`:enum req | Analytics | Yes | `first_open:{install_id}` | Onboarding funnel start |
| `ANL-003` | `session_start` | 1 | Main Menu shown (consented sessions) | `session_id`:uuid req | Analytics | Yes | `session_start:{session_id}` | Session count, length |
| `ANL-004` | `session_end` | 1 | App backgrounded, quit, or consent withdrawn (only if session_start was sent) | `session_id`:uuid req; `duration_s`:int req; `reason`:enum `level_complete\|session_goal\|user_quit\|app_backgrounded\|error` req | Analytics | Yes | `session_end:{session_id}` | Session length distribution, quit reasons |
| `ANL-005` | `tutorial_step` | 1 | A tutorial prompt is completed by the taught action | `room_id`:string req; `step_id`:string req (`TUT-001`..`TUT-011`) | Analytics | Yes | `tutorial_step:{install_id}:{room_id}:{step_id}` | Tutorial clarity funnel |
| `ANL-006` | `tutorial_complete` | 1 | First room tutorial steps finished (`TUT-001`/`TUT-002`) | `room_id`:string req | Analytics | Yes | `tutorial_complete:{install_id}` | First-session onboarding success |
| `ANL-007` | `room_start` | 1 | Begin tapped on pre-room card | `room_id`:string req; `chapter`:string req; `type`:enum req; `entry`:enum `map\|next\|replay` req | Analytics | Yes | `room_start:{session_id}:{room_id}:{attempt_seq}` | Room funnel start; replay rate |
| `ANL-008` | `room_complete` | 1 | Lux enters open Exit Gate (`SYS-009`) | `room_id`:string req; `time_in_room_s`:int req; `hints_used`:int req; `undos_used`:int req; `resets_used`:int req; `clean_solve`:bool req | Analytics | Yes | `room_complete:{session_id}:{room_id}:{attempt_seq}` | Difficulty curve, hint/undo rates, pacing |
| `ANL-009` | `room_quit` | 1 | Quit to Map from Pause or Back to Map from Room Complete before goal? (only when leaving an unsolved room) | `room_id`:string req; `time_in_room_s`:int req; `hints_used`:int req | Analytics | Yes | `room_quit:{session_id}:{room_id}:{attempt_seq}` | Frustration/abandon signals |
| `ANL-010` | `hint_used` | 1 | Mote hint popup opened or tier advanced | `room_id`:string req; `tier`:int 1–3 req | Analytics | Yes | `hint_used:{session_id}:{room_id}:{tier_seq}` | Hint reliance per room; tier usefulness |
| `ANL-011` | `undo_used` | 1 | Undo tapped with non-empty history | `room_id`:string req | Analytics | Yes | `undo_used:{session_id}:{room_id}:{undo_seq}` | Clarity signal (high undo = confusing rule) |
| `ANL-012` | `reset_used` | 1 | Reset or Restart tapped | `room_id`:string req | Analytics | Yes | `reset_used:{session_id}:{room_id}:{reset_seq}` | Room difficulty signal |
| `ANL-013` | `memory_discovered` | 1 | A memory beat (`STB` memory ID) is shown for the first time | `beat_id`:string req; `room_id`:string opt; `source`:enum `room\|epilogue` req | Analytics | Yes | `memory_discovered:{install_id}:{beat_id}` | Archive completion, story reach |
| `ANL-014` | `chapter_start` | 1 | First room of a chapter begins | `chapter`:string req | Analytics | Yes | `chapter_start:{install_id}:{chapter}` | Chapter funnel |
| `ANL-015` | `chapter_complete` | 1 | Chapter closing beat finished/skipped | `chapter`:string req; `time_in_chapter_s`:int req; `hints_total`:int req | Analytics | Yes | `chapter_complete:{install_id}:{chapter}` | Chapter completion rate and pacing |
| `ANL-016` | `final_choice_made` | 1 | Confirm on `SCR-PLAY-06` | `choice`:enum `relight\|release` req | Analytics | Yes | `final_choice_made:{install_id}` | Ending split (game choice only, not personal data) |
| `ANL-017` | `epilogue_complete` | 1 | Epilogue card dismissed to menu | `choice`:enum `relight\|release` req; `time_to_finish_s`:int req | Analytics | Yes | `epilogue_complete:{install_id}` | Full-game completion |
| `ANL-018` | `setting_changed` | 1 | Any setting changed in `SCR-SYS-02`/`SCR-SYS-06` | `setting`:enum `sfx_volume\|music_volume\|haptics\|reduced_motion\|high_contrast\|colour_mode\|text_size\|tutorial_prompts` req; `value_bucket`:string req (e.g. `on`, `off`, `100`, `150`, `low\|mid\|high`) | Analytics | Yes | `setting_changed:{install_id}:{setting}:{value_bucket}:{day}` | Accessibility uptake, audio defaults |
| `ANL-019` | `consent_changed` | 1 | Player chooses Share or Don't share, or toggles in Settings | `consent`:enum `on\|off` req; `surface`:enum `first_launch\|settings\|consent_chip` req | Consent | Yes | `consent_changed:{install_id}:{consent_seq}` | Consent audit trail (local; only "on" choices are transmitted) |
| `ANL-020` | `error_logged` | 1 | Recoverable/runtime error caught by handler | `error_code`:string req (`ERR-*` catalog); `context`:enum `boot\|room_load\|save\|audio\|ui` req | Analytics | Yes | `error_logged:{install_id}:{error_code}:{minute_bucket}` | Technical health (sanitized, rate-limited 1/min/code) |
| `ANL-021` | `save_failed` | 1 | Save write fails | `reason`:enum `storage_full\|io_error\|write_failed` req | Analytics | Yes | `save_failed:{install_id}:{reason}:{hour_bucket}` | Save reliability |
| `ANL-022` | `auto_hint_pulse_shown` | 1 | DM-020 auto-assist pulse fires (120 s idle) | `room_id`:string req; `opened_hint`:bool req | Analytics | Yes | `auto_hint_pulse_shown:{session_id}:{room_id}` | Whether idle players want help; hint discoverability |
| `ANL-023` | `archive_viewed` | 1 | Memory Archive opened | `discovered_count`:int req; `total_count`:int req (=15 memory beats: `STB-006, 007, 011–015, 019–021, 025–027, 031–032`) | Analytics | Yes | `archive_viewed:{session_id}:{archive_open_seq}` | Story engagement |
| `ANL-024` | `story_skipped` | 1 | Skip tapped during a beat | `beat_id`:string req; `at_line`:int 1–2 req | Analytics | Yes | `story_skipped:{session_id}:{beat_id}:{sequence}` | Story pacing (high skip → shorten/move beats) |
| `ANL-025` | `story_completed` | 1 | Beat shown to the end naturally or advanced after last line | `beat_id`:string req; `duration_ms`:int req | Analytics | Yes | `story_completed:{session_id}:{beat_id}:{sequence}` | Story completion vs skip |

**Events that do NOT exist (explicit N/A):** `level_fail` (no fail state — ASM-007), `ad_offer_*`, `ad_started/completed/failed`, `interstitial_shown`, `purchase_*`, `daily_reward_claimed`, `streak_status`, `notification_opened`, `rate_us_shown`, `booster_used` — no ads, IAP, boosters, daily loop, notifications or rate prompts exist under ASM-003. They must not be implemented.

**Install/session parameters attached by the wrapper (not listed per row):** `install_id` (random UUID, resettable), `session_id` (random UUID per launch), `app_version` (string), `schema_version` (int). No other automatic parameters; no device model string, no OS user name, no language/region beyond optional coarse `locale` (e.g., `en`) if needed for string QA — recorded as `locale_language` only.

## 3. Funnels and healthy-engagement KPIs

All targets are `ASM` starting values; validate after soft launch if one happens; they are informational for a premium game, not growth targets.

| KPI | Formula | Segment / window | Target / healthy range (ASM) | Warning threshold (ASM) | Likely cause | Design action | Owner | Cadence |
|---|---|---|---|---|---|---|---|---|
| Onboarding completion | `tutorial_complete` / `first_open` | First session | ≥ 90 % | < 80 % | Prompt unclear, too long, bug | Rewrite prompt copy `TUT-001/002`, shorten delay | Designer | Weekly during test |
| First-room completion | `room_complete(LVL-01-01)` / `room_start(LVL-01-01)` | First session | ≥ 92 % | < 85 % | Mirror affordance unclear | Enlarge mirror highlight, strengthen `ANM-OBJ-001`, add tap hint | Designer | Weekly |
| Room funnel win rate | `room_complete` / `room_start` per room | Per room, all sessions | Within ±15 pts of `levels.md` §2 target | > 20 pts below target or > 15 pts above (too easy) | Level too hard/easy | Tune layout, add/remove obstacle, adjust teaching | Designer | Weekly during playtest |
| Room time | median `time_in_room_s` per room | Per room | 0.7×–1.4× `expected_time_s` | > 1.5× expected | Confusing step, hidden rule | Add hint nudge, simplify first step, revisit teaching | Designer | Weekly |
| Hints per room | sum `hint_used` / `room_complete` | Per room | ≤ 1.0 average | > 2.0 | Rule not learned or room unfair | Re-teach rule before room, add teaching room, check solution clarity | Designer | Weekly |
| Undo intensity | `undo_used` / `room_complete` | Per room | ≤ 3 average | > 6 | Misleading visuals or wording | Clarify element states, beam preview on focus | Designer | Weekly |
| Abandon rate per room | `room_quit` / `room_start` | Per room | ≤ 8 % | > 15 % | Frustration or pacing break | Offer gentle auto-assist earlier; review room length; check story placement | Designer | Weekly |
| Tutorial/Story skip rate | `story_skipped` / (`story_completed` + `story_skipped`) | Per beat | ≤ 35 % | > 60 % | Beat too long or poorly placed | Shorten lines, move beat after relief room, trim text | Narrative designer | Weekly |
| Chapter completion | `chapter_complete(ch)` / `chapter_start(ch)` | Per chapter | Ch1 ≥ 85 %, Ch2 ≥ 75 %, Ch3 ≥ 65 %, Ch4 ≥ 60 % | 15 pts below target | Difficulty wall or fatigue | Inspect room funnel for the failing room; add relief | Designer | Weekly during test |
| Full-game completion | `epilogue_complete` / `first_open` | All time | ≥ 50 % (cohort, informational) | < 30 % | Late-game difficulty or pacing | Tune Ch4 rooms, shorten expert rooms | Designer | Monthly |
| Session length | median `duration_s` from `session_end` | Sessions | 10–20 min | < 6 min or > 45 min | Pacing or auto-assist | Check room length & stopping cues | Designer | Weekly |
| Rooms per session | `room_complete` / `session_start` | Sessions | 2–4 | < 1.5 | Room too long / frustrating | Shorten rooms, check abandonment | Designer | Weekly |
| Accessibility uptake | share of `setting_changed` with `reduced_motion=on`, `text_size=150`, etc. | All time | informational | — | — | Ensure modes respected; no design change required | Designer | Monthly |
| Hint discoverability | `auto_hint_pulse_shown` followed by `hint_used` / pulses shown | Per room | ≥ 50 % open hint after pulse | < 25 % opening | Hint button not noticed | Make Mote button pulse together with Mote pulse | Designer | Weekly |
| Crash-free sessions | sessions without fatal `error_logged` fatal / sessions | Rolling 7 days | ≥ 99.5 % | < 99 % | Defect | Hotfix P0 | Programmer | Per build/release |
| Save failure rate | `save_failed` / sessions | Rolling 7 days | ≤ 0.5 % | > 2 % | Storage / IO bug | Fix write path, inspect device storage cases | Programmer | Per build |
| D1 / D7 return (informational only) | returning installs / installs | Cohort | Not a KPI target (premium story game; no retention features) | — | — | Never add streaks/notifications/ads to raise it | — | Post-launch review only |
| Thank You Test | playtest yes/no + optional store sentiment | Playtest rounds | ≥ 4/5 yes in prototype round | < 3/5 yes | Experience mismatch | Revise prototype before content production | Designer | Per playtest round |

**Decision rules (mandatory):** when any warning threshold is crossed, the owner applies a **design fix** in the next build and logs a `DEC` when the fix changes a rule or number. Never respond with pressure mechanics, timers, streak guilt, ads, purchases or grind. If a `room_quit` spike coincides with a story beat, move the beat to after the room's Room Complete card.

## 4. Technical health

- Tracked via `ANL-020 error_logged`, `ANL-021 save_failed`, session start/end and the wrapper's fatal-hook that records a sanitized `ERR-*` code on next launch.
- Error code catalog example: `ERR-ROOM-001` room data failed validation; `ERR-ROOM-002` scene load timeout; `ERR-SAVE-001` atomic replace failed; `ERR-SAVE-002` backup restore used; `ERR-AUDIO-001` clip missing; `ERR-UI-001` navigation target missing. Catalog lives in `technical-plan.md`.
- Log sanitization: logs contain event name, error code, room/screen ID and timestamps only; no file paths, no save blobs, no device/user identifiers.
- No automatic crash-reporting SDK ships without the same consent gate; if a platform crash reporter is used it is mentioned in the privacy policy and governed by `POL` rows (`release-legal.md`).

## 5. Experimentation and safeguards

- **Feature flags / kill switches (`GAME-FLAGS`, local config + optional remote config not required):** `tutorial_enabled`, `hint_tier3_enabled`, `auto_assist_delay_s` (default 120), `character_anim_quality` (low/high for low-end), `analytics_enabled` (default off until consent). Every flag has a safe default when config is unavailable; the game is fully playable with all remote config missing.
- **A/B tests:** limited to presentation and clarity: tutorial prompt wording, hint tier-1 text, pacing of beats (auto-advance delay), colour of highlights within accessibility limits. **Never tested:** manipulative pressure, pay-to-win (no payments), hidden costs, reward reduction for non-payers, darkened patterns, consent wording that nudges acceptance, story outcome framing that shames a choice.
- Each experiment states sample size (≥ 200 completed rooms per arm for room-level metrics, ASM), primary metric, guardrail metrics (room quit rate, skip rate, Thank You Test in playtests) and rollback rule (revert flag if guardrail worsens > 10 %). Results go in `registers/decision-log.md`.

## 6. Acceptance checklist

- [x] Event schema covers required tracking (sessions, tutorial, room start/complete/quit, hints, settings, consent, errors) with version, parameters, consent category, offline rule, dedupe key and purpose; non-existent categories explicitly N/A.
- [x] No event fires before required consent; reject equals accept; withdrawal works and deletes queued events.
- [x] Events are `snake_case`, versioned and routed through an abstract wrapper.
- [x] Funnels and KPIs have formulas, targets marked `ASM` and decision rules with warning thresholds.
- [x] Technical health events and log sanitization are specified.
- [x] Experiments have guardrails and rollback; no manipulative tests.
- [x] Warning-sign rule is explicit: fix the design, not pressure/ads.
- [ ] Implementation verified on a build (pre-consent zero events, recorder adapter) — **HOLD — awaiting build (TC-ANL-001..006)**.

**Compliance note:** analytics is optional and off by default (REQ-021; `ETH-025`, `ETH-031`). No PII, no advertising IDs, no ads, no purchases. `ANL-001`..`ANL-025` are registered in `registers/id-registry.md` and traced in `registers/traceability.csv`. Legal disclosure, data inventory and the privacy policy outline are in `release-legal.md` §5.
