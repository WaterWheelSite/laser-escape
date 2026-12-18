# Narrative and World — Laser Escape — The Last Lightkeeper

Owner module: `modules/narrative-and-world.md`. Story is delivered through gameplay consequence (world visibly changes), short skippable memory beats (max 2 short lines), the Memory Archive and one final binary decision. No text is baked into images; all copy lives in localization keys (`stb.<NNN>.l1` / `.l2`).

## 1. Premise, player role, tone, world rules

- **Premise:** sunlight vanished a century ago. An ancient civilization survived by a network of light towers powered by the **Heart of Light**. Lux, a young lightkeeper, discovers the network is shutting down because someone is deliberately cutting its connections — and that light itself carries the memories of the people who lived in this world.
- **Player role:** Lux — the new lightkeeper, the only person who can still bend, split and aim light and wake what the light remembers.
- **Tone:** warm melancholy and wonder, never horror; gentle mystery; a friendly antagonist with a real argument; hopeful endings. Family-safe, age 13+ (ASM-004).
- **World rules (fiction = mechanics):**
  1. Light travels in straight lines between ancient optical devices; mirrors, prisms, spectral gates, towers and mechanisms are surviving keeper technology.
  2. Light stores memory. A Memory Anchor lit by light restores the place or object to its past state for as long as the light holds it ("light remembers everything").
  3. Shadows cast by ancient blockers wake hidden seals — the old keepers built for both light and dark.
  4. Different frequencies (Amber, Cyan, Violet) carry different "letters"; Violet reveals the hidden **veil** — the layer where the city keeps what it remembered.
  5. The Heart of Light is a vessel. It burns memory as fuel — the stored memories of the dead first, and, as it weakens, the days of the living.
  6. The **Unmaker** is Vey, the previous lightkeeper, who discovered the cost and is severing the threads to slow the Heart before it consumes the living.
- **The truth (Chapter 4):** the Heart can be relit without that cost only if the stored memories are released back into the world and the light is kindled anew from the living present. Or the light can be allowed to rest, the memories freed, and the living guided by lantern and dawn. Both choices are hopeful; neither is punished.

## 2. Cast

| Character ID | Name | Role / function | Want / flaw / change | Personality | Visual description | Signature behaviour | Signature sound |
|---|---|---|---|---|---|---|---|
| `CH-01` | **Lux** | Protagonist, young lightkeeper | **Wants** to wake the light network and learn why it is fading. **Flaw:** believes light must be kept exactly as it was — preservation over change. **Change:** learns memory should guide, not rule; makes the final choice with open eyes. | Quiet, curious, determined, tender; talks to the light and to Mote | Small youthful figure; oversized dark-teal hooded cloak, amber knitted scarf, short dark hair, warm brown eyes, round brass shoulder-lamp shaped like a little lantern; no weapon; strong rounded silhouette readable at 96 px | Lifts her shoulder-lamp toward a beam when thinking; presses a palm to newly woken machines; crouches to listen to Mote | Soft footsteps, a warm hum that matches the pentatonic notes, small surprised gasp |
| `CH-02` | **Mote** | Guide / companion spark of the Heart (hint giver) | **Wants** to remember who it was. **Flaw:** hides what it knows and speaks in half-riddles (fear of being returned to the Heart). **Change:** trusts Lux with the whole truth — Mote is the last ember of the First Keeper. | Playful, gentle, a little sly; short warm lines | Teardrop ember spark: gold core `#FFC857`, soft lavender halo `#B388FF`, three tiny orbiting motes, expressive eye-like glow, light trail when drifting | Orbits Lux's shoulder; brightens when someone remembers; dims when hiding something | Soft glass chime; bright rising chime on hint; excited triple chime |
| `CH-03` | **Vey** (the Unmaker) | Antagonist — previous last lightkeeper | **Wants** to sever the network before the Heart consumes the living's remaining memories. **Flaw:** decides alone for everyone and cuts in secret. **Change:** reveals the truth and trusts Lux's choice. Friendly antagonist — never cruel. | Weary, precise, wry, protective; always says "I'm sorry" before cutting | Tall lean figure; long slate-violet coat, grey-streaked hair, tired kind eyes, cracked keeper's badge, lantern-staff with a dark lens | Carves a small keeper's spiral mark at each severed thread; pauses before every cut | Low warm cello-like hum; quiet breath; staff click |
| `CH-04` | **Sera** | Memory figure — the Archivist (Chapters 1–3) | **Wants** the city's story remembered correctly. **Flaw:** clings to the "perfect" version of the past and repeats it unchanged. **Change:** learns memory should guide, not rule; encourages Lux to choose freely. | Warm teacher, witty, elegant, slightly theatrical | Translucent warm-gold figure; long braided hair, robe patterned with archive pages and light-threads, prism glasses, golden light-thread scarf; semi-transparent with soft halo | Turns invisible pages of light; smiles just before fading | Bright chime + gentle non-verbal "light voice" murmur (no VO; ASM-012) |

## 3. Story arc

| Story ID | Beat | Level range / chapter | What changes in the game world | Emotional purpose |
|---|---|---|---|---|
| `STB-001` | Hook — the last tower wakes | Chapter 1 opening (LVL-01-01) | Outer Tower district lights its first lamp | Wonder, curiosity |
| `STB-002` | Guide appears | LVL-01-01 start | Mote joins Lux | Warmth, safety |
| `STB-003` | First lamp | LVL-01-01 complete | Tower node thread on Journey Map glows | Competence, momentum |
| `STB-004` | Echoes in the walls | LVL-01-02 complete | Second tower thread joins | Curiosity about the builders |
| `STB-005` | Two voices | LVL-01-03 complete | Two lamps sing together in-world | Connection, foreshadowing loss |
| `STB-006` | **First memory** — "The Bridge Keeper's Promise" | LVL-01-04 complete (vignette `AST-ENV-531`, `AST-ENV-511`) | Broken bridge restored both in the memory and on the map | Awe; the twist becomes real |
| `STB-007` | Lantern promise | LVL-01-05 complete | Moonlit lanterns appear on the district roofs | Calm, tenderness |
| `STB-008` | Three lamps | LVL-01-06 complete | District beacon tower lights | Pride |
| `STB-009` | Fresh cut | Chapter 1 closing | A severed thread and fresh cut mark visible on the Journey Map | Unease, question planted |
| `STB-010` | The Archive Quarter | Chapter 2 opening (LVL-02-01) | Archive Quarter revealed on map | Discovery |
| `STB-011` | Letters of colour | LVL-02-02 complete | Archive shelves glow in three colours | Wonder, learning |
| `STB-012` | The hidden mirror | LVL-02-03 complete | Memory vignette "The Archivist's Lesson" (`AST-ENV-532`, `AST-ENV-513`) | Insight; memory is a tool |
| `STB-013` | Doors for shadow | LVL-02-04 complete | Hidden gallery passage revealed on map | Surprise |
| `STB-014` | Kindly remembered | LVL-02-05 complete | Relief courtyard fills with warm memory light | Breather, warmth |
| `STB-015` | **Midpoint twist** — the Archivist's Door | LVL-02-06 complete | Archive hall fully restored in vignette (`AST-ENV-532`) | Reframes the city: memories are stored in light, and someone is cutting the threads |
| `STB-016` | Vey's spiral | Chapter 2 closing | Keeper's spiral carved beside a cut; Vey's name appears | Shock, question sharpened |
| `STB-017` | Prism Catacombs | Chapter 3 opening (LVL-03-01) | Catacombs region on map | Mystery, colour |
| `STB-018` | Choosy gates | LVL-03-02 complete | Catacomb gates glow with channel colours | Mastery, playfulness |
| `STB-019` | The veil garden | LVL-03-03 complete | Echo garden appears into the city vignette (`AST-ENV-515`, `AST-ENV-522`) | Awe; hidden layer revealed |
| `STB-020` | Vey's machines | LVL-03-04 complete | Clockwork choir of mechanisms turns in-world | Empathy for Vey begins |
| `STB-021` | Echoes at rest | LVL-03-05 complete | Soft memory vignette of Vey's apology | Compassion, quiet |
| `STB-022` | **Vey revealed** | LVL-03-06 complete (vignette `AST-ENV-533`) | Unmaker's Mark chamber on map; Vey stands in the gate light | Confrontation reframed as plea |
| `STB-023` | Mote's confession | Chapter 3 closing | Mote's halo reveals its keeper origin | Trust, tenderness |
| `STB-024` | The Heartspire | Chapter 4 opening (LVL-04-01) | Final chapter region on map | Resolve |
| `STB-025` | The Heart kept us | LVL-04-02 complete | Heartspire rings rotate; windows glow | Understanding |
| `STB-026` | One memory a day | LVL-04-03 complete | Heartbeat pulse in the spire backdrop | Stakes, urgency without a timer |
| `STB-027` | A fire, not a cage | LVL-04-04 complete | Quiet hall memory light | Reflection, calm |
| `STB-028` | What Vey cut | LVL-04-05 complete | Threads on the heart visible and fraying | Climax tension, fairness to Vey |
| `STB-029` | **The truth at the Heart** | LVL-04-06 complete | Heart Core awakened (`ANM-OBJ-029`); all regions lit on Journey Map | Climax clarity; the decision is earned |
| `STB-030` | **The final decision** | `SCR-PLAY-06` | Heart waits; choice recorded | Autonomy, weight, respect |
| `STB-031` | Epilogue — *Relight* ("The Morning Thread") | `SCR-PLAY-07` if choice = RELIGHT (`AST-ENV-516`) | Heart relit with living light; city windows and roofs glow warm; sky shows dawn | Hope, renewal |
| `STB-032` | Epilogue — *Release* ("The Quiet Dawn") | `SCR-PLAY-07` if choice = RELEASE (`AST-ENV-516` variant) | Heart stilled; memories rise as dawn-stars; Lux lights a lantern; towers rest | Peace, acceptance |

## 4. Story delivery table

Every beat is skippable after 0.5 s (Skip control `CTRL-11`), max two short lines, text in localization keys, speaker attribution stored as metadata (not in the string). Memory beats (`STB-006, 007, 011–015, 019–021, 025–027, 031–032`) use the translucent light-voice presentation (`SCR-PLAY-03` variant "memory"); narration beats use the plain card.

| Story beat ID | Level or screen | Character / line | Exact text (max 2 short lines) | Skippable? | Emotional purpose | Difficulty pairing |
|---|---|---|---|---|---|---|
| `STB-001` | Chapter 1 opening / LVL-01-01 entry | Lux (narration) | L1: "The sun went out a hundred years ago. The towers kept the dark away." / L2: "Tonight, the last tower on the hill is waking — and it's calling me." | Yes | Hook, wonder | Tutorial — no pressure |
| `STB-002` | LVL-01-01 start | Mote | L1: "Careful, keeper. The light still remembers how to shine." / L2: "Touch the mirror. Show it where to look." | Yes | Warm guidance | Tutorial |
| `STB-003` | LVL-01-01 complete | Mote | L1: "See? The lamp remembers you already." / L2: "Every tower that wakes will show you what it kept." | Yes | First reward | Easy win |
| `STB-004` | LVL-01-02 complete | Lux | L1: "The walls remember light too — they turn it without a mirror." / L2: "Someone built this city out of echoes." | Yes | Curiosity | After Easy room |
| `STB-005` | LVL-01-03 complete | Mote | L1: "The towers used to sing to each other across the dark." / L2: "Two voices. Keep going, and you'll hear the rest." | Yes | Foreshadowing | After tower room |
| `STB-006` | LVL-01-04 complete (memory) | Sera (memory) | L1: "I promised the bridge would always bring them home." / L2: "So the light kept my promise for me. Light all of it, little keeper — remember it whole." | Yes | Awe, the twist | After first memory room |
| `STB-007` | LVL-01-05 complete (memory) | Sera (memory) | L1: "We lit lanterns so no one walked home alone." / L2: "Walk carefully, Lux. The dark is only the place where memory waits." | Yes | Tenderness | Relief room |
| `STB-008` | LVL-01-06 complete | Mote | L1: "Three lamps at once! The old network knows your touch now." / L2: "But keepers don't wake towers alone. Someone is making sure they stay asleep." | Yes | Pride + unease | Chapter finale |
| `STB-009` | Chapter 1 closing | Lux / Mote | L1: "A fresh cut through the light-thread. Someone did this tonight." / L2: "Who severs a light this old? — Don't ask me yet. Look up at the Archive." | Yes | Cliffhanger | After finale |
| `STB-010` | Chapter 2 opening / LVL-02-01 entry | Mote | L1: "The Archive Quarter. Here the light learned to divide." / L2: "A prism splits white into three: Amber straight, Cyan right, Violet left." | Yes | Discovery + teaching | Tutorial |
| `STB-011` | LVL-02-02 complete (memory) | Sera (memory) | L1: "Every colour carried a different letter in our libraries." / L2: "Amber for warmth. Cyan for water. Violet for the questions we were afraid to ask." | Yes | Wonder | After coloured receivers |
| `STB-012` | LVL-02-03 complete (memory) | Sera (memory) | L1: "I hid a mirror here so no one would forget what the hall looked like." / L2: "The past is not gone, Lux. It is only waiting for a light that remembers." | Yes | Insight | After Past Mirror |
| `STB-013` | LVL-02-04 complete | Mote | L1: "What light refuses, shadow accepts. The old keepers built doors for both." / L2: "Block the light and the seal will wake." | Yes | Surprise | After shadow room |
| `STB-014` | LVL-02-05 complete (memory) | Sera (memory) | L1: "Tell them we laughed here too. Not only the fire and the fear." / L2: "Remember us kindly, little one." | Yes | Warmth, calm | Relief room |
| `STB-015` | LVL-02-06 complete (memory) | Sera (memory) | L1: "We put our memories into the light so the city would never forget us." / L2: "But the light is dying, Lux. And someone has begun to cut the threads." | Yes | Midpoint twist | Chapter finale |
| `STB-016` | Chapter 2 closing | Lux | L1: "Another cut — deeper than the last. A keeper's spiral is carved beside it." / L2: "Only one person used that mark: Vey. The one who kept the light before you." | Yes | Shock | After finale |
| `STB-017` | Chapter 3 opening / LVL-03-01 entry | Mote | L1: "The Prism Catacombs. Here the light learned the one colour people fear." / L2: "Violet shows what hides between things. And a gate only answers its own colour." | Yes | Mystery, teaching | Tutorial |
| `STB-018` | LVL-03-02 complete | Mote | L1: "The gates are choosy. Each one lets only its own colour pass." / L2: "Let the prism do the arguing." | Yes | Playful mastery | After gate room |
| `STB-019` | LVL-03-03 complete (memory) | Sera (memory) | L1: "The Violet light opens the veil between the city and what the city remembered." / L2: "Step across, Lux. The hidden garden was always here." | Yes | Awe | After Veil Garden |
| `STB-020` | LVL-03-04 complete (memory) | Vey (memory) | L1: "These machines turned the whole district toward the Heart." / L2: "I used to sing to them. Then I heard them scream." | Yes | Empathy for Vey | After mechanism room |
| `STB-021` | LVL-03-05 complete (memory) | Vey (memory) | L1: "I'm sorry. I'm sorry. I'm sorry." / L2: "I will not let them be fuel for a memory that no one can live." | Yes | Compassion | Relief room |
| `STB-022` | LVL-03-06 complete | Vey | L1: "Hello, Lux. You have grown into my old lantern." / L2: "Yes — I am cutting the threads. Come to the Heart, and I will show you why." | Yes | Reveal | Chapter finale |
| `STB-023` | Chapter 3 closing | Mote | L1: "Vey was my keeper too, once. I am made of what the Heart remembers." / L2: "I should have told you sooner. Forgive me." | Yes | Trust, tenderness | After finale |
| `STB-024` | Chapter 4 opening / LVL-04-01 entry | Mote | L1: "The Heartspire. The last room of the last tower." / L2: "Your towers can choose a colour now. So can you." | Yes | Resolve, teaching | Tutorial |
| `STB-025` | LVL-04-02 complete (memory) | Sera (memory) | L1: "The Heart was never ours to keep. It kept us instead." / L2: "We fed it our days so the city could remember. We never asked if it should." | Yes | Understanding | After combo room |
| `STB-026` | LVL-04-03 complete (memory) | Vey (memory) | L1: "The Heart takes one memory from every day we let it shine." / L2: "When the last memory is gone, the light goes out — and the world goes with it." | Yes | Stakes without a timer | After rail room |
| `STB-027` | LVL-04-04 complete (memory) | Sera (memory) | L1: "If I could choose again, I would let the light be a fire, not a cage." / L2: "Whatever you choose, child, choose it knowing." | Yes | Reflection, calm | Relief room |
| `STB-028` | LVL-04-05 complete | Vey | L1: "You've seen the threads I cut. I cut them to slow the Heart — not to hurt it." / L2: "Relight it and it will burn brighter than ever. And take the same from the living." | Yes | Climax tension, fairness | Expert room |
| `STB-029` | LVL-04-06 complete | Lux / Mote | L1: "The Heart is a vessel. It has been burning the memories of the living to keep the light." / L2: "There is a way to relight it without that cost: give the memories back to the world, and let the light be made anew." | Yes | Climax clarity | Chapter finale |
| `STB-030` | `SCR-PLAY-06` Final Decision | Lux | L1: "Relight the Heart — return the memories to the world and kindle a new, living light." / L2: "Or let the light rest — release the memories, and guide the living by lantern and dawn." | No (choice required; can return to menu and decide later — choice is saved only on confirm) | Autonomy | After finale |
| `STB-031` | `SCR-PLAY-07` Epilogue — choice RELIGHT | Lux (narration) | L1: "The threads left the Heart and flew into the city — into the people who remembered their own names." / L2: "The towers shone again with a light that needed no one to burn. Lux kept the morning." | Yes | Hope, renewal | Ending |
| `STB-032` | `SCR-PLAY-07` Epilogue — choice RELEASE | Lux (narration) | L1: "The Heart stilled. The memories drifted upward like warm sparks and became a sky full of dawn." / L2: "The towers slept, and Lux lit the first small lantern. The dark was no longer a thing to fear." | Yes | Peace, acceptance | Ending |

## 5. Mystery boxes per chapter

| World / chapter | Mystery question | Planted at | Recalled at | Answered at |
|---|---|---|---|---|
| Ch1 — The Last Spark | "Why does the light remember the broken bridge?" | LVL-01-02 complete (`STB-004`, ruined bridge in backdrop) | LVL-01-04 (`STB-006` bridge memory) | LVL-02-06 (`STB-015` memories stored in light) |
| Ch2 — Forgotten Memories | "Who is cutting the connections — and why does the network carry memories?" | LVL-02-01 entry (`STB-010`) + cut threads in Archive backdrop | LVL-02-03 (`STB-012`) and LVL-02-06 (`STB-015`, `STB-016`) | LVL-03-06 (`STB-022` Vey revealed); full reason at LVL-04-06 (`STB-029`) |
| Ch3 — The Broken Spectrum | "What is the hidden layer the Violet frequency reveals, and why does Vey cut the threads?" | LVL-03-01 entry (`STB-017`) | LVL-03-03 (`STB-019` veil garden) and LVL-03-04 (`STB-020`) | LVL-03-06 (`STB-022`) / LVL-04-06 (`STB-029`: the veil is where the stored memories rest) |
| Ch4 — The Last Light | "What powers the Heart, and what will relighting it cost?" | LVL-04-01 entry (`STB-024`) | LVL-04-03 (`STB-026`) | LVL-04-06 (`STB-029`, `STB-030` final decision) |

## 6. How the world visibly changes at milestones

| Milestone | Visible change |
|---|---|
| Every room completed | A light thread connects that room's node on the Journey Map; the room's vignette card is added to the Memory Archive |
| Chapter 1 complete | Outer Tower district relit on the Journey Map (windows glow, beacon beam on); region palette warms from cold blue-grey to amber-touched dusk |
| Chapter 2 complete | Archive Quarter shelves glow in three colours and their memory threads connect; Archive gallery opens its second shelf |
| Chapter 3 complete | Prism Catacombs bloom into prism light; the echo layer becomes faintly visible over the map |
| Chapter 4 complete | Heartspire rings rotate; all four regions lit; Heart Core awakened |
| Final decision | Epilogue variant: RELIGHT — warm dawn washes the whole map, windows and roofs lit (`AST-ENV-516` warm variant); RELEASE — deep violet-blue dawn with stars of released memory rising, towers at rest, one small amber lantern at Lux's tower |
| In-room | Exit Gate opening, past-state restoration (`ANM-OBJ-010`), echo materialisation (`ANM-OBJ-027`), memory transformation wash (`ANM-VFX-014`) |

## 7. Dialogue format, narrative state and continuity

- **String keys:** `stb.<NNN>.l1`, `stb.<NNN>.l2`; speaker as metadata `stb.<NNN>.speaker` ∈ `lux | mote | vey | sera | narration`; memory vs narration presentation flag `stb.<NNN>.kind` ∈ `narration | memory | choice | epilogue`. Room titles `room.<id>.title`; tutorial prompts `tut.<room>.<n>`; hint nudges `hint.<room>.<id>`.
- **Narrative state variables (saved in `GAME-SAVE-01`):**
  - `narrative.final_choice` ∈ `NONE | RELIGHT | RELEASE` — set only when confirmed on `SCR-PLAY-06` (no timer, can defer to the menu before confirming). Once confirmed it is locked for this save profile; the Archive lets the player rewatch the chosen epilogue only, with no pressure or "missed ending" messaging.
  - `narrative.archive_discovered[]` — ordered list of first-discovered `STB` memory IDs (used by `SCR-MENU-03`).
  - `narrative.chapters_completed[]` — used for map relighting and chapter beats.
  - `narrative.tutorial_seen[]`, `narrative.beat_seen[]` — ensures first-time beats play once; all beats replayable from the Archive once seen.
- **Continuity / validation:** every `STB` maps to an existing room or screen (table §4); every room carries ≥ 1 `STB` (`levels.md` roster); `GAME-ROOM-01` validates `story.beat_ids` exist; a copy review checks "max two short lines" per beat (measured by character count ≤ 120 chars per line, ASM).
- **Skippable & replayable:** every beat has Skip; seen beats are replayable from `SCR-MENU-03` and chapter beats from `SCR-SYS-06 How to Play`.
- **No guilt, shame, panic or scary content:** Vey never blames the player, Mote never scolds, no sad-character begging, no countdown. The scariest imagery is a dim collapsing-world backdrop and a tired antagonist.

## 8. Genre blueprint used

Restoration blueprint (`modules/narrative-and-world.md` §2): a world that is asleep or broken; story as restoration — every room relights a piece of the world, the Journey Map is the restoration board, and the final choice decides what kind of light the restored world lives by.

## 9. Acceptance checklist

- [x] Every character (`CH-01`..`CH-04`) has a want, flaw and change.
- [x] Every beat (`STB-001`..`STB-032`) maps to a level/screen, is skippable (except the deliberate choice prompt `STB-030`, which has no timer and can be deferred), and is max two short lines (lines ≤ 120 chars each).
- [x] Each chapter's mystery box is planted, recalled and answered (§5).
- [x] Story text is in localization keys, not baked into art.
- [x] Characters appear in animation and sound tables (`ANM-CHAR-*`, `SFX-CHAR-*` in `animation-audio.md`).
- [x] No guilt, shame, panic or scary content beyond the 13+ rating (ASM-004).
- [x] Warm tone; friendly antagonist; both epilogues hopeful.

**Compliance note:** Cast IDs `CH-01`..`CH-04` and beat IDs `STB-001`..`STB-032` are registered in `registers/id-registry.md` and traced in `registers/traceability.csv`. The final choice is the only branching point (ASM-011; OQ-005). Voice-over is none at launch (ASM-012); dialogue is subtitle/text-first.
