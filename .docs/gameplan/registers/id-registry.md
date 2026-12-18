# ID Registry

Every entity ID in the package resolves here. Status values: `Planned` / `Specified` / `Tested` / `Blocked`.
ID formats are owned by the module that defines the entity; never use placeholder IDs such as TBD.

## Gate 1 ID families (allocated)

| Family | Format | Owning file | Status | Count |
|---|---|---|---|---|
| Requirements | `REQ-<NNN>` | `registers/requirements.md` | Specified (Gate 1 skeleton; confirmed in Gate 3) | 22 |
| Assumptions | `ASM-<NNN>` | `registers/assumptions.md` | Specified | 15 |
| Decisions | `DEC-<NNN>` | `registers/decision-log.md` | Specified | 5 |
| Open questions | `OQ-<NNN>` | `registers/open-questions.md` | Specified | 11 |
| Risks | `RSK-<NNN>` | `registers/risk-register.md` | Specified | 14 |
| Policy rows | `POL-<NNN>` | `registers/policy-register.md` | Planned (Gate 3 Batch D) | 0 |
| Deliverables | `DEL-<NNN>` | `deliverable-manifest.md` | Specified | 26 |

## Module-owned ID families (allocated when the owning module is designed in Gate 3)

| Entity | Owner module | Format owner | Status |
|---|---|---|---|
| Reward-map rows (`DM-`) | `reward-map.md` | `templates/reward-map-template.md` / `schemas/reward-map.schema.json` | Planned (Batch A) |
| Ethics audit rows (`ETH-`) | `ethics-audit.md` | `references/ethics.md` + `EQ-01`..`EQ-21` | Planned (Batch A) |
| Rooms/levels (`LVL-`) | `levels.md` | `modules/level-content-design.md` | Planned (Batch A) |
| Narrative beats / memories | `narrative.md` | `modules/narrative-and-world.md` | Planned (Batch A) |
| Screens (`SCR-`) | `screens-and-ui.md` | `modules/ui-and-screens.md` | Planned (Batch B) |
| Assets | `art-assets.md` | `modules/art-and-asset-pipeline.md` | Planned (Batch B) |
| Animations / sounds / music | `animation-audio.md` | `modules/animation-and-audio.md` | Planned (Batch B) |
| Analytics events | `analytics-privacy.md` | `modules/analytics-and-privacy.md` | Planned (Batch C) |
| Test cases (`TC-`) | `test-notes.md` | `templates/test-case-template.md` / `schemas/test-case.schema.json` | Planned (Gate 3 Batch D) |
| Traceability rows | `registers/traceability.csv` | `templates/traceability-template.csv` | Planned (Gate 5) |

## Concrete IDs allocated at Gate 1

| ID | Description | Owning file | Status |
|---|---|---|---|
| REQ-001 | Deterministic beam simulation | `registers/requirements.md` | Specified |
| REQ-002 | Rotate/aim mirrors and reflective walls | `registers/requirements.md` | Specified |
| REQ-003 | Beam splitting into colour channels with non-colour codes | `registers/requirements.md` | Specified |
| REQ-004 | Receiver activation and simultaneous multi-activation | `registers/requirements.md` | Specified |
| REQ-005 | Shadow reveals hidden doors/platforms/passages | `registers/requirements.md` | Specified |
| REQ-006 | Memory Anchor restores past state usable in solving | `registers/requirements.md` | Specified |
| REQ-007 | Rotate towers, move mirrors/mechanical structures | `registers/requirements.md` | Specified |
| REQ-008 | Untimed no-fail rooms; free UNDO/RESET/RESTART | `registers/requirements.md` | Specified |
| REQ-009 | 4 chapters in order; sequential room/chapter unlock | `registers/requirements.md` | Specified |
| REQ-010 | Every room contributes to story/exploration/mystery/environment/progression | `registers/requirements.md` | Specified |
| REQ-011 | Chapter 3 light frequencies | `registers/requirements.md` | Specified |
| REQ-012 | Teach before test; mechanic-introduction matrix | `registers/requirements.md` | Specified |
| REQ-013 | Free truthful hint system | `registers/requirements.md` | Specified |
| REQ-014 | Memory Archive with replay | `registers/requirements.md` | Specified |
| REQ-015 | Story beats cover all four chapters + final decision | `registers/requirements.md` | Specified |
| REQ-016 | Colour never sole signal; shape/pattern/name backup | `registers/requirements.md` | Specified |
| REQ-017 | Photosensitivity limits + reduced-motion alternatives | `registers/requirements.md` | Specified |
| REQ-018 | Sound-off play, subtitles, visual audio equivalents | `registers/requirements.md` | Specified |
| REQ-019 | Save/resume persistence and corrupt-save fallback | `registers/requirements.md` | Specified |
| REQ-020 | No ads/IAP/purchase prompts/paid randomness under ASM-003 | `registers/requirements.md` | Specified |
| REQ-021 | Consent-gated privacy-safe analytics | `registers/requirements.md` | Specified |
| REQ-022 | Performance budgets met on minimum device | `registers/requirements.md` | Specified |
| ASM-001 | Preset = Standard | `registers/assumptions.md` | Specified |
| ASM-002 | Mobile landscape first + desktop secondary | `registers/assumptions.md` | Specified |
| ASM-003 | Premium one-off business model | `registers/assumptions.md` | Specified |
| ASM-004 | Audience 13+, family-safe, reading age 11+ | `registers/assumptions.md` | Specified |
| ASM-005 | 4 chapters × 6 rooms = 24 rooms, 2–6 min each | `registers/assumptions.md` | Specified |
| ASM-006 | Session length 10–20 min | `registers/assumptions.md` | Specified |
| ASM-007 | Untimed no-fail rooms; free undo/reset/restart | `registers/assumptions.md` | Specified |
| ASM-008 | Deterministic grid/graph optics on one plane | `registers/assumptions.md` | Specified |
| ASM-009 | Three spectrum colour channels with shape codes | `registers/assumptions.md` | Specified |
| ASM-010 | Hybrid control (Lux walks + direct apparatus interaction) | `registers/assumptions.md` | Specified |
| ASM-011 | Binary final choice with two epilogues, no game-over | `registers/assumptions.md` | Specified |
| ASM-012 | No voice-over; subtitle-first "light voice" | `registers/assumptions.md` | Specified |
| ASM-013 | English-only launch, externalised strings | `registers/assumptions.md` | Specified |
| ASM-014 | Small team, 12–16 weeks to content-complete | `registers/assumptions.md` | Specified |
| ASM-015 | Hybrid 3D-rendered characters on layered 2.5D stage | `registers/assumptions.md` | Specified |
| DEC-001 | Use Standard preset (default rule) | `registers/decision-log.md` | Specified |
| DEC-002 | Output root `C:\Work\Game-dev\.docs\gameplan\` | `registers/decision-log.md` | Specified |
| DEC-003 | Create `WaterWheelSite/laser-escape` (private) and local repo at `C:\Work\Game-dev` | `registers/decision-log.md` | Specified |
| DEC-004 | Title and slug `laser-escape` | `registers/decision-log.md` | Specified |
| DEC-005 | Separate classification axes recorded | `registers/decision-log.md` | Specified |
| OQ-001 | Platform targets, orientation, minimum device | `registers/open-questions.md` | Specified |
| OQ-002 | Business model | `registers/open-questions.md` | Specified |
| OQ-003 | Preset confirmation | `registers/open-questions.md` | Specified |
| OQ-004 | Control model | `registers/open-questions.md` | Specified |
| OQ-005 | Chapter 4 final decision structure | `registers/open-questions.md` | Specified |
| OQ-006 | Content size and production constraints | `registers/open-questions.md` | Specified |
| OQ-007 | Art production approach | `registers/open-questions.md` | Specified |
| OQ-008 | Target age band | `registers/open-questions.md` | Specified |
| OQ-009 | Launch languages and voice-over | `registers/open-questions.md` | Specified |
| OQ-010 | Collapsing-world hazard vs strictly no-fail | `registers/open-questions.md` | Specified |
| OQ-011 | Existing cast/story canon or fresh creation | `registers/open-questions.md` | Specified |
| RSK-001 | Memory twist becomes cutscene-only (differentiator fails) | `registers/risk-register.md` | Specified |
| RSK-002 | Stacked optics unreadable / trial-and-error | `registers/risk-register.md` | Specified |
| RSK-003 | 2.5D depth ambiguity in beam reading | `registers/risk-register.md` | Specified |
| RSK-004 | 24 handcrafted rooms + variants exceed small-team capacity | `registers/risk-register.md` | Specified |
| RSK-005 | Beam simulation edge cases | `registers/risk-register.md` | Specified |
| RSK-006 | Glow/bloom VFX blow mobile GPU/memory budgets | `registers/risk-register.md` | Specified |
| RSK-007 | Photosensitivity flash risk | `registers/risk-register.md` | Specified |
| RSK-008 | Colour-blind channel confusion | `registers/risk-register.md` | Specified |
| RSK-009 | Past-state art variants double art cost | `registers/risk-register.md` | Specified |
| RSK-010 | Story/mystery fails without voice-over | `registers/risk-register.md` | Specified |
| RSK-011 | Assumed platform/business model wrong | `registers/risk-register.md` | Specified |
| RSK-012 | Solvability regressions on tuning | `registers/risk-register.md` | Specified |
| RSK-013 | Third-party asset licence/IP problem | `registers/risk-register.md` | Specified |
| RSK-014 | Title collision / searchability | `registers/risk-register.md` | Specified |
| DEL-001 | `GAME-DESIGN.md` | `deliverable-manifest.md` | Specified |
| DEL-002 | `PROGRESS.md` | `deliverable-manifest.md` | Specified |
| DEL-003 | `profile.md` | `deliverable-manifest.md` | Specified |
| DEL-004 | `module-activation.md` | `deliverable-manifest.md` | Specified |
| DEL-005 | `reuse-register.csv` | `deliverable-manifest.md` | Specified |
| DEL-006 | `mechanics.md` | `deliverable-manifest.md` | Specified |
| DEL-007 | `reward-map.md` | `deliverable-manifest.md` | Specified |
| DEL-008 | `ethics-audit.md` | `deliverable-manifest.md` | Specified |
| DEL-009 | `test-notes.md` | `deliverable-manifest.md` | Specified |
| DEL-010 | `screens-and-ui.md` | `deliverable-manifest.md` | Specified |
| DEL-011 | `levels.md` | `deliverable-manifest.md` | Specified |
| DEL-012 | `narrative.md` | `deliverable-manifest.md` | Specified |
| DEL-013 | `economy.md` (N/A) | `deliverable-manifest.md` | Specified |
| DEL-014 | `simulation.md` (N/A) | `deliverable-manifest.md` | Specified |
| DEL-015 | `ai-procedural.md` (N/A) | `deliverable-manifest.md` | Specified |
| DEL-016 | `art-assets.md` | `deliverable-manifest.md` | Specified |
| DEL-017 | `animation-audio.md` | `deliverable-manifest.md` | Specified |
| DEL-018 | `monetization.md` (N/A) | `deliverable-manifest.md` | Specified |
| DEL-019 | `retention.md` (N/A) | `deliverable-manifest.md` | Specified |
| DEL-020 | `technical-plan.md` | `deliverable-manifest.md` | Specified |
| DEL-021 | `accessibility-localization.md` | `deliverable-manifest.md` | Specified |
| DEL-022 | `analytics-privacy.md` | `deliverable-manifest.md` | Specified |
| DEL-023 | `release-legal.md` | `deliverable-manifest.md` | Specified |
| DEL-024 | `asset-engine.md` | `deliverable-manifest.md` | Specified |
| DEL-025 | `registers/*` | `deliverable-manifest.md` | Specified |
| DEL-026 | `deliverable-manifest.md` | `deliverable-manifest.md` | Specified |
