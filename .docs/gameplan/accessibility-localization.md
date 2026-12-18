# Accessibility and Localization — Laser Escape — The Last Lightkeeper

Owner module: `modules/accessibility-and-localization.md` (owns the measurable rules; other files reference them). Targets: WCAG 2.2 AA for UI where applicable + mobile platform accessibility guidance (Android accessibility, iOS accessibility). All numbers `ASM` unless a hard rule.

## 1. Accessibility requirements

| Area | Requirement | Measurement / acceptance criterion | Implementation in this game | Test IDs |
|---|---|---|---|---|
| Colour and contrast | Normal text ≥ **4.5:1**; large text and essential UI ≥ **3:1**; colour never the only signal (hard rule) | Automated contrast check on every token pair in `screens-and-ui.md` §5; pass on all text/background pairs; non-text UI controls (borders, focus ring, channel elements) ≥ 3:1 against adjacent colours | Token table in `screens-and-ui.md` §5 gives computed ratios (text-primary 17.0:1, text-secondary 9.9:1, on-accent 13.3:1, focus ring 11.1:1); remaining pairs verified by automated check | `TC-A11Y-001` |
| Colour-blind modes | Palette variant ("High-distinction colours") plus shape, icon or pattern backup for every colour-coded gameplay element | Protanopia, deuteranopia and tritanopia simulation pass on all gameplay colours; every channel shows shape badge (☀●▲◆) + band pattern + name (in badges/labels) | Channel kit (`art-assets.md` §4): default & colour-blind-safe hexes; beam band patterns; badge shapes; pitch cues; Settings toggle | `TC-A11Y-002`, `TC-A11Y-003` |
| Sound-off play | Whole game completable with sound off; every critical audio cue has a visual, text or haptic substitute | Complete a full room set (LVL-01-01..01-06) with system volume muted; every `SFX`/`MUS` row in `animation-audio.md` §3.1 lists its visual substitute; no information carried by sound alone | Dialogue on-screen text; channel identity by shape/pattern; receiver/anchor/seal states by visuals + checklist; hints by text + ring; warnings by badge flash/wiggle | `TC-A11Y-004`, `TC-AUD-006` |
| Reduced motion | Settings toggle removes screen shake, flash, zoom, rapid motion and parallax; replaces with colour, outline or sound | Compare animations with mode on: no `ANM-CAM-*` motion, no slow-motion, no ambient drift, no particle bursts, no button bounce; every `DM` and `ANM` row lists its alternative | Toggle in `SCR-SYS-02`; exact removal/replacement table in `animation-audio.md` §2.11 | `TC-A11Y-006`, `TC-ANI-005` |
| Text size | Settings option for larger text at least **150 %** of body size without clipping or losing actions | Layout test at 100 % and 150 % on all 17 screens / 7 resolutions; no text clipped; all actions still reachable | Body 28 px → 42 px; flow layouts, scrollable panels, icon-only goal chips at 150 % | `TC-A11Y-008`, `TC-UI-009` |
| Screen reader and semantics | Every interactive element has a label and role; state changes announced | Screen-reader pass on menu, gameplay, settings, consent, archive, final decision; every button/label has a label; role set; dynamic states announced (receiver lit, goal met, room restored) | UGUI + TMP with accessibility labels; world elements expose `Focusable` labels ("Mirror, currently slash, activate to rotate"); announcements for checklist/goal/popups | `TC-A11Y-010` |
| Keyboard and web navigation | Complete play and navigation by keyboard, visible focus, logical tab order, no focus trap (except modal popups where focus is trapped intentionally and released on close) | Full menu + gameplay + settings + consent + archive + final decision by keyboard only; focus visible `#7FD8FF` ring 3 px; Tab order matches reading order | `CTRL-01..13` keyboard equivalents; `GAME-UI-01` focus order per screen; `ANM-UI-011` focus ring | `TC-A11Y-011`, `TC-UI-010` |
| Touch targets and one-hand play | Minimum **48 × 48 dp** targets (96 × 96 px at 1080p); primary actions reachable one-handed on phones | Measure every interactive bound ≥ 96 × 96 px with ≥ 8 px gaps; primary actions in lower third on phones | Layout spec `screens-and-ui.md` §7; component sizes §8 | `TC-A11Y-012`, `TC-UI-008` |
| Haptics toggle | Independent on/off; haptics never the only feedback | Toggle in Settings (default Off); every `HAP` event has a non-haptic visual/sound equivalent | `HAP-001..007` map in `animation-audio.md` §3.3; toggle in `SCR-SYS-02` | `TC-A11Y-013` |
| High contrast | Optional high-contrast mode or outline for gameplay objects and UI | Visual check low-light/bright-light; in-mode outlines ≥ 4 px, backgrounds flattened, text contrast ≥ 7:1 (ASM) | "High contrast" toggle in Settings: stronger outlines, flat panels, reduced gradients | `TC-A11Y-014` |
| Photosensitivity | **No more than 3 flashes per second**; no full-screen white flash; respect WCAG 2.2 / platform guidance (hard rule) | Frame-by-frame review of every animation with luminance change; automated flash-rate analysis on recorded captures of LVL-04-06, memory reveal, room complete, chapter ceremony | Flash-safe design in `animation-audio.md` §2.12: step-4 white is local glow only; memory wash single 600 ms ramp; gate deflect rate-limited 1/500 ms; no full-screen strobe | `TC-A11Y-005` |
| Captions and text alternatives | Captions for meaningful story and audio cues; no meaning carried only by sound | Review every sound ID for a substitute; all dialogue is on-screen text (captions always on, toggle shown disabled with note); non-verbal light voices labelled by speaker name + line text | `SCR-PLAY-03` renders all lines as text; speaker glyph + `stb.<NNN>.speaker`; captions "always on" | `TC-A11Y-015` |
| Accessible tutorial | Tutorial follows tutorial rules and accessibility variants; verified in standard, sound-off and reduced-motion modes | Test `TUT-001`..`TUT-011` in each mode: text bubbles readable at 150 %, pointers static in reduced motion, no timer | `mechanics.md` §6; `ANM-TUT-001..006`; prompts never auto-dismiss by timer | `TC-TUT-001..005`, `TC-A11Y-004` |
| Pause and exit | Pause or leave safely without losing major progress | Navigate every screen with back/home paths; pause from any room state; quit never loses solved rooms | `SYS-003`, `SYS-013`, `SYS-014`; `SCR-SYS-01`; save on pause | `TC-UI-003..006`, `TC-SAV-001..006` |
| Settings completeness | Independent sound, music, haptics, reduced-motion toggles; text size; colour mode; high contrast | Settings screen shows all controls and they persist | `SCR-SYS-02`: Sound effects, Music (sliders), Haptics, Reduced motion, High contrast, High-distinction colours, Text size, Captions (locked on) | `TC-UI-007` |

Accessibility is part of the Ethics Audit (`ETH-024`, `ETH-030`, `ETH-033`; `EQ-19`).

### Accessibility variants for gameplay elements

| Element | Default | High-distinction colours | Shape / pattern / text backup | Reduced motion | Sound-off |
|---|---|---|---|---|---|
| Beam channel | Amber `#FFB347` / Cyan `#3FD8E8` / Violet `#A97BFF` / White `#FFF6DC` | Orange `#E69F00` / Sky `#56B4E9` / Red-purple `#CC79A7` / White `#FFFFFF` | ● dotted · ▲ chevrons · ◆ lozenges · ☀ triple band; badge + name in popup/legend | Ribbons static (no flow, no draw sweep) | Shape + pattern + badge always visible on ribbon ends and gates |
| Receiver required channel | Colour-coded cup | Swapped palette | Shape badge on receiver chip in HUD checklist + on receiver pedestal plate | No idle pulse | Badge + checklist tick |
| Memory / echo / present state | Golden past state, violet-cyan echo, cool present | Same (distinct still-frame: warm gold vs lavender shimmer vs cool slate) | Text label "remembered" / "hidden layer" on first reveal; distinct particle shape | Static tint card + label; no wash | Labels + still frames |
| Shadow Ray / Shade Seal | Dark indigo smoke ribbon | Same + dashed outline option in high contrast | Visible smoke pattern; seal opens with arch + sound + checklist-free visual | Static smoke ribbon | Smoke ribbon + arch opening visible |
| Hint | Mote portrait + text + highlight ring | Same | Text names the element and its position; ring always drawn | Static ring 3 s, no pulse | Text + static ring |

## 2. Localization

- **Launch languages:** **English (en)** only (`ASM-013`; single-language launch allowed at Standard preset; OQ-009). Rationale: small-team launch scope; the brief is in English. All strings are externalised keys so additional languages are a data-only addition (string table + font + layout QA). Language row appears in Settings only when a second language ships.
- **String keys:** every player-facing string uses a unique key: `stb.<NNN>.l1|l2` (+ `.speaker`, `.kind` metadata), `tut.<room>.<n>`, `hint.<room>.<id>`, `room.<id>.title`, `ui.*`, `menu.*`, `settings.*`, `map.*`, `archive.*`, `err.*`. No text baked into images (the only baked glyphs are the logo lockup art `AST-UI-002`/`AST-STORE-004`, which is brand art; a text-key title `ui.title` exists for screen readers and store copy).
- **Fonts:** `AST-FONT-001` Marcellus (display; Latin Extended coverage — verify glyphs for any future language), `AST-FONT-002` Nunito Sans (body; Latin, Latin Extended, Cyrillic, Vietnamese coverage per upstream); fallback: Georgia/serif and system-ui/sans-serif. Licences SIL OFL 1.1 (`LIC-001`, `LIC-002` in the licence register). No missing-glyph boxes in English.
- **Text expansion:** allow **30–40 %** expansion for body and button text; tested with a long-German-like pseudo-string (e.g., "Erinnerungsprojektion aktivieren") in the layout test matrix.
- **Right-to-left:** `N/A — no RTL launch language`. Readiness: UI uses anchored/flow layouts and no baked text; RTL would need mirrored anchors, RTL font and number formatting (planned, not built).
- **Formatting:** plural rules via keys (`one`/`other` for English: "1 hint used" / "{n} hints used", "{n} of 24 rooms restored"); no currency; no dates shown (licence years are static strings); numbers plain Western digits; time display only as seconds in analytics, not shown to players except nothing.
- **Workflow:** string keys authored in section files → extracted to `Strings_en.json` → pseudo-localization test (expand 35 %, bracket glyphs) → translation (when added) → in-context QA on 7-resolution matrix → store metadata localization (when added).
- **Content check:** age-appropriate language and content for 13+ (ASM-004) in English; no profanity; mild peril only.
- **Store listings:** English metadata; localized store assets only when languages ship (`release-legal.md` §3).

## 3. Acceptance checklist

- [x] Every accessibility item has a measurable acceptance criterion and a test case (`TC-A11Y-001..015`).
- [x] A sound-off playthrough and a reduced-motion playthrough are in the test plan (`TC-A11Y-004`, `TC-A11Y-006`).
- [x] Colourblind variants, high-contrast option and photosensitivity review are specified (§1, channel kit).
- [x] Keyboard-only web flow and screen-reader labels are specified (keyboard-only path for desktop; screen-reader labels/roles).
- [x] Launch languages, fonts, RTL plan, expansion rule and string-key workflow are specified (§2).
- [x] No text is baked into images (only brand logo art; all UI/story text via keys).
- [x] Settings contain independent sound, music, haptics and reduced-motion toggles (`SCR-SYS-02`).
- [ ] Touch targets and focus order are measured; one-hand play is validated — **specified; measurement `HOLD — awaiting build` (`TC-A11Y-012`, `TC-UI-008`)**.
- [ ] All accessibility tests executed on a build — **HOLD — awaiting build (`TC-A11Y-*`)**.

**Compliance note:** the flash limit (≤ 3 flashes/s, no full-screen white flash), contrast thresholds (4.5:1 / 3:1), text size (150 %), touch target (48 dp) and reduced-motion rules are referenced from this file by every other section rather than restated. Accessibility is audited in `ethics-audit.md` (`EQ-19`, `EQ-20`).
