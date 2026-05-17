# Ethan y la Mansión Encantada — Design Spec

**Date:** 2026-05-16
**Status:** Approved for planning (bug-review pass applied)
**Working title:** Ethan y la Mansión Encantada (Ethan and the Haunted Mansion)

## 1. Concept

A 2D cozy-halloween puzzle/adventure game played entirely with the player's voice. The player controls **Ethan**, a curious chibi-style kid, through 3 rooms of a haunted mansion, solving puzzles by speaking commands ("enciende vela", "abre puerta", "habla con el fantasma"). The end goal: help a trapped spirit so Ethan can escape and find his way home.

The hook is voice as the primary input — no keyboard, no mouse (beyond clicking "Empezar"). The art direction is Overcooked-inspired: chibi proportions, vivid saturated colors, cel-shaded look, polished and friendly. The protagonist is designed by the user (Ethan character is user-provided).

## 2. Target experience

- **Platform:** Web (HTML5), playable via shareable link
- **Browsers (priority):**
  - **Primary (must work):** Chrome desktop, Edge desktop
  - **Best effort:** Safari 14.5+ desktop (SpeechRecognition support is partial; `continuous: true` historically unreliable — accept degraded experience or disable voice with friendly message)
  - **Not supported:** Firefox (no SpeechRecognition), mobile browsers (out of scope MVP)
- **Hosting:** GitHub Pages (primary — direct page load, no iframe issues with `getUserMedia`). itch.io documented as fallback contingent on iframe `allow="microphone"` validation early in dev.
- **Session length:** 10-15 minutes per playthrough
- **Audience:** Casual players, accessibility-curious users, demos/showcases
- **Languages:** Spanish (es-MX/es-ES) and English (en-US), selectable at start

## 3. Tech stack

| Layer | Choice | Reason |
|---|---|---|
| Game engine | Godot 4.x | User preference; mature 2D, free, open source |
| Web export | Godot HTML5 (with custom shell) | Native target; ~9MB build acceptable for MVP |
| Voice recognition | Web Speech API (browser-native) | Zero install, free, no backend, multi-language |
| JS → Godot bridge | `JavaScriptBridge.create_callback()` (Godot 4) | Only correct mechanism for JS-to-Godot dispatch in HTML5 |
| Art assets | Kenney.nl ("Tiny Dungeon", "Generic Items") + user-provided Ethan/ghost sprites | Free, commercial OK, no attribution required |
| Audio | Free CC0 ambient + SFX (Kenney audio packs or similar) | Same licensing benefit |
| Hosting | GitHub Pages (primary), itch.io (fallback, gated by iframe mic permission test) | Free, shareable link |

**Explicitly rejected:**
- Vosk (better technically, but voice-only-in-browser path requires WebSpeech)
- Phaser (would be lighter for web, but user committed to Godot)
- Native desktop export (user chose web-only for shareability)

## 4. Game design

### 4.1 Narrative arc

Ethan chases a runaway pumpkin into an old abandoned mansion on Halloween night. The front door slams shut behind him. A whispered voice from a portrait in the entry hall explains that a lonely spirit has been bound to this mansion for a hundred years — and only by helping the spirit can Ethan find his way out. Across 3 progressively richer rooms, Ethan gathers what's needed to free the spirit; freeing the spirit unseals the front door so Ethan can go home.

### 4.2 Camera and perspective

**Top-down 3/4 view (isometric-ish tilt).** Each room is a self-contained scene viewed from slightly above. Ethan can move in any direction within the room boundaries (north, south, east, west) using voice commands `arriba`, `abajo`, `izquierda`, `derecha`. Objects are arranged around the room; Ethan walks up to them and triggers a verb. No platforming, no jumping — the genre is puzzle/adventure, not platformer.

### 4.3 Rooms

#### Room 1 — Recibidor (Entry Hall) — Tutorial
**Setup:** Ethan steps inside chasing the pumpkin. The entry door slams shut behind him. Three unlit candles are arranged around the room (west, center, east). A talking portrait of a friendly old wizard greets Ethan and introduces the controls via on-screen text bubble: *"Bienvenido, Ethan. Para salir, enciende las velas en orden — primero la del oeste, después la del centro, después la del este."*

**Puzzle:** Light the 3 candles in the correct order. Wrong order = candles extinguish, must retry.

**Commands player must learn here:**
- `camina` / `walk`, `alto` / `stop`
- Directions: `arriba` / `up`, `abajo` / `down`, `izquierda` / `left`, `derecha` / `right` (each implies `camina <direction>` if spoken alone)
- `enciende vela` / `light candle` (with optional modifier `oeste`/`centro`/`este`)

**Win condition:** All 3 candles lit in correct order → fade-to-black → load Room 2.

**Estimated time:** 3-4 min including onboarding.

---

#### Room 2 — Biblioteca (Library)
**Setup:** Bookshelves lining the walls. A desk with an open journal that reads: *"Empuja el libro rojo."* (Only one red book exists in the room — no shelf-height disambiguation needed.) A small ghost-cat watches Ethan curiously from a corner.

**Puzzle:**
1. Push the red book → reveals a hidden passage in the bookshelf.
2. Walk into the passage → find a golden key on a small table.
3. Talk to the ghost-cat → it hints which door the key opens.
4. Use the key on the correct door.

**New commands introduced:**
- `empuja` / `push`, `agarra` / `grab`, `habla` / `talk`, `usa` / `use`

**Win condition:** Key used on the correct door → fade-to-black → load Room 3.

**Estimated time:** 5-6 min.

---

#### Room 3 — Cuarto del Fantasma (Ghost's Room)
**Setup:** A large bedroom. A sad young ghost (roughly Ethan's age) floats near an old bed. The ghost looks at Ethan with hope: *"¡Hola! Hace 100 años perdí mi medallón en este cuarto… está debajo de algo. ¿Me ayudas a encontrarlo?"*

**Puzzle:**
1. Use `busca` / `search` on different furniture (cama, mesa, alfombra) — only one is correct (cama).
2. `agarra medallón` once revealed.
3. `dale medallón al fantasma` / `give medallion to ghost`. (The "al fantasma" indirect object is optional — if omitted, the system targets the nearby NPC.)
4. Watch the liberation animation.

**New commands introduced:**
- `busca` / `search`, `dale` / `give`

**Win condition:** Ghost receives medallion → ghost smiles and fades peacefully → mansion brightens → front door opens → Ethan walks out to victory screen ("Ethan llegó a casa").

**Estimated time:** 4-5 min.

### 4.4 Room transitions

Between rooms: fade-to-black overlay (500ms), unload current room scene, load next room scene, fade-in (500ms). Ethan respawns at the entrance side of the new room. No mid-transition input accepted.

### 4.5 Difficulty and pacing

- Each room introduces 3-5 new commands while reinforcing previous ones
- No fail state in Rooms 2 and 3 (only Room 1's candle order can "fail" with a soft reset: candles extinguish, no penalty)
- **Hint system:** If no *valid* command has been received for **45 seconds of game time** (paused during fades and dialogue), the room's NPC (portrait/cat/ghost) speaks an additional hint. Timer is decoupled from recognizer restart cycles.

## 5. Voice system

### 5.1 Capture (JavaScript side)

- **Detection:** `webkitSpeechRecognition` (Chrome/Edge) preferred; fallback to `SpeechRecognition` (Safari, with feature-flag for `continuous` support test)
- **Settings:** `continuous: true`, `interimResults: false`, `lang` set per selection at session start
- **Latency trade-off acknowledged:** With `interimResults: false`, results arrive 500-1500ms after end-of-utterance detection. Acceptable for a puzzle game (not action). If field testing shows it feels sluggish, switch to `interimResults: true` and dedupe finals.
- **Session lifecycle:** Auto-restart on `onend` event to bypass the ~60-second session cap. **Restart gap mitigation:** Maintain a 200ms overlap window where a buffered transcript from the previous session is still considered valid (handled in `voice.js`).
- **Microphone permission UX flow:**
  1. Splash screen with title
  2. Language selector (ES / EN)
  3. "Empezar" button (single click action)
  4. Click triggers `getUserMedia({audio: true})` request — native browser permission prompt appears
  5. On grant: start `SpeechRecognition`, transition to Room 1
  6. On deny: show overlay "El juego necesita el micrófono. Da permiso y refresca." (no game fallback in MVP)
- **Mid-game permission revocation:** Listen to `navigator.permissions.query({name: 'microphone'})` `onchange` event. If status flips to `denied`, pause game, show same overlay as denial path.
- **Visual mic indicator** in HUD: green dot when listening, yellow dot during restart gap, red dot on error.

### 5.2 Parsing pipeline

**Canonical form:** Internal vocabulary keys are **infinitive verbs** (`encender`, `abrir`, `dar`). User-facing UI shows conjugated imperatives (`enciende`, `abre`, `dale`) because that's what players speak. Normalization in step 3 below converts to canonical.

```
raw transcript ("por favor enciende la vela del oeste")
    ↓ normalize (lowercase, strip accents, strip stopwords like "por favor", "la", "el", "del", "al")
"enciende vela oeste"
    ↓ synonym + conjugation map (enciende → encender, prende → encender, dale → dar)
"encender vela oeste"
    ↓ fuzzy match (adaptive Levenshtein, see 5.5) against active vocabulary
{verb: "encender", direct_object: "vela", indirect_object: null, modifier: "oeste"}
    ↓ JS callback (registered via JavaScriptBridge.create_callback)
Godot VoiceBridge._on_js_command(command_dict)
```

**Command schema:**
```
{
  verb: string (canonical infinitive),
  direct_object: string | null,
  indirect_object: string | null,
  modifier: string | null,
  raw_transcript: string  // for debug & feedback display
}
```

### 5.3 Vocabulary (closed list, contextual per room)

**Verbs — 10 canonical (infinitives; users speak imperatives):**
- Movement: `caminar`/`walk`, `parar`/`stop`
- Interaction: `encender`/`light`, `abrir`/`open`, `empujar`/`push`, `agarrar`/`grab`, `usar`/`use`, `hablar`/`talk`, `buscar`/`search`, `dar`/`give`

**Direction modifiers — 4 (used with `caminar`, explicit or implicit):**
- `arriba`/`up`, `abajo`/`down`, `izquierda`/`left`, `derecha`/`right`

When a player speaks a direction alone (e.g., "izquierda"), the parser injects an implicit `caminar` verb. So both "camina izquierda" and "izquierda" produce `{verb: caminar, modifier: izquierda}`.

**Conjugation/synonym map (imperative → canonical infinitive):**
- `camina`, `anda`, `muévete`, `ve` → `caminar`
- `alto`, `para`, `detente`, `quieto` → `parar`
- `enciende`, `prende` → `encender`
- `abre` → `abrir`
- `empuja` → `empujar`
- `agarra`, `toma`, `recoge` → `agarrar`
- `usa` → `usar`
- `habla`, `dile` → `hablar`
- `busca`, `mira`, `revisa` → `buscar`
- `dale`, `dáselo`, `entrega` → `dar`

**Direction synonyms:**
- `arriba`, `sube`, `norte` → `arriba`
- `abajo`, `baja`, `sur` → `abajo`
- `izquierda`, `izq`, `oeste` → `izquierda`
- `derecha`, `der`, `este` → `derecha`

**Targets (per room, registered dynamically when room loads):**
- Room 1: `vela` / `candle` (with optional modifier `oeste`/`centro`/`este`)
- Room 2: `libro` / `book` (with optional color modifier — only `rojo`/`red` matters), `llave` / `key`, `gato` / `cat`, `puerta` / `door`
- Room 3: `cama` / `bed`, `mesa` / `table`, `alfombra` / `rug`, `medallón` / `medallion`, `fantasma` / `ghost`

**Indirect-object handling:** When the schema has both `direct_object` and `indirect_object` (e.g., `dar medallón fantasma`), the room dispatcher finds an `Interactable` matching the direct object that Ethan is carrying or near, and validates the indirect object exists in the scene. If only `direct_object` is present (e.g., `dar medallón`), the dispatcher defaults to the nearest NPC `Interactable` that accepts the verb.

**Removed from MVP scope (vs prior spec):**
- `salta` / `jump` — no puzzle requires jumping; top-down view makes jumping meaningless
- `suelta` / `drop` — no cross-room inventory in MVP

### 5.4 Feedback

- **Transcript bubble** (top-left HUD): shows last recognized phrase for 3 seconds
- **Unknown command:** orange "?" icon + raw phrase displayed for 2 seconds + soft "huh?" SFX
- **Valid command, invalid context** (e.g., "enciende vela" with no candle nearby): grey hint text "No hay ninguna vela cerca"
- **Mic status overlay:** Green/yellow/red dot icon in HUD (see 5.1)
- **Suggestion chips** (bottom HUD): contextual list of 3-5 useful commands for the current room (e.g., "Prueba: 'enciende vela', 'camina derecha'")
- **Dialogue rendering:** NPC speech is rendered as on-screen text bubbles only in MVP. No TTS, no voice acting. (Nice-to-have post-MVP.)

### 5.5 Reliability target & matching strategy

- ≥90% successful command recognition on quiet desk in Chrome desktop with native speaker
- ≥80% in moderate background noise
- 100% of failures must produce visible feedback (never silent)

**Adaptive fuzzy matching (Levenshtein distance threshold by word length):**
- 1-4 chars (e.g., `alto`, `usa`): threshold ≤1
- 5-7 chars (e.g., `agarra`, `camina`): threshold ≤2
- 8+ chars (e.g., `izquierda`, `medallón`): threshold ≤3

This prevents false positives on short verbs (e.g., `usa` vs `una`).

## 6. Technical architecture

### 6.1 Project layout

```
project/
├── project.godot
├── scenes/
│   ├── Main.tscn                    # Splash + language selector + start button
│   ├── Game.tscn                    # Room container + persistent HUD
│   ├── Transition.tscn              # Fade-to-black overlay (autoload-controlled)
│   ├── rooms/
│   │   ├── Room1_Recibidor.tscn
│   │   ├── Room2_Biblioteca.tscn
│   │   └── Room3_Fantasma.tscn
│   ├── characters/
│   │   ├── Ethan.tscn               # Player (chibi kid)
│   │   ├── Ghost.tscn               # Trapped young ghost
│   │   └── GhostCat.tscn            # Helpful spectral cat in library
│   ├── interactables/
│   │   ├── Candle.tscn
│   │   ├── Book.tscn
│   │   ├── Key.tscn
│   │   ├── Door.tscn
│   │   └── Furniture.tscn
│   └── ui/
│       ├── HUD.tscn                 # Transcript bubble, mic indicator, suggestion chips
│       ├── LanguageSelector.tscn
│       ├── MicPermissionOverlay.tscn
│       └── VictoryScreen.tscn
├── scripts/
│   ├── autoload/
│   │   ├── VoiceBridge.gd           # Receives JS callbacks, emits signals
│   │   ├── CommandRouter.gd         # Dispatches commands to active room
│   │   ├── GameState.gd             # Current room, language, puzzle flags (NO inventory)
│   │   └── DialogueManager.gd       # Manages NPC speech bubbles
│   └── components/
│       ├── Interactable.gd          # Base class: handle(verb, modifier) -> Result
│       ├── CharacterController.gd   # 4-direction movement, animation, sprite flipping
│       └── DialogueBubble.gd
├── assets/
│   ├── sprites/                     # Kenney + custom
│   ├── audio/                       # Ambient music + SFX
│   ├── fonts/                       # Pixel/handwritten for cozy vibe
│   └── ui/
└── web/
    ├── shell.html                   # Custom Godot HTML shell (microphone permission flow)
    ├── styles.css                   # Overlay UI styling
    └── voice.js                     # SpeechRecognition + parser + bridge to Godot
```

**State scope:** `GameState.gd` tracks: current room, selected language, per-room puzzle progress flags (e.g., `room1_candle_order = [west, center]`), and whether Ethan is currently holding the key/medallion (single-slot "hand" — not a multi-item inventory).

### 6.2 Command dispatch flow (corrected)

The critical correction: **JS→Godot communication uses `JavaScriptBridge.create_callback()`**, not `JavaScriptBridge.eval()` (which only runs JS from Godot).

**Setup (on `VoiceBridge._ready()` in Godot):**
```gdscript
# Create a Callable wrapper that JS can invoke
var js_callback = JavaScriptBridge.create_callback(_on_js_command)
# Expose it as window.godotVoiceCallback so voice.js can call it
JavaScriptBridge.get_interface("window").godotVoiceCallback = js_callback
```

**Runtime flow:**
1. User speaks: *"enciende la vela del oeste"*
2. `voice.js` `onresult` handler → `parseCommand(transcript)` returns command dict
3. `voice.js`: `window.godotVoiceCallback(commandDict)` — invokes the Godot callable
4. Godot `VoiceBridge._on_js_command(args)` receives `args[0]` as the JS object, converts to GDScript Dictionary, emits `signal command_received(command)`
5. `CommandRouter` (autoload) listens; finds the currently active room scene; calls `room.try_handle_command(command)`
6. Room queries its `Interactable` children matching `direct_object` tag and within interaction range of Ethan; closest match calls `handle(verb, modifier)`
7. `Interactable.handle()` returns a `Result` enum (`OK`, `NOT_APPLICABLE`, `OUT_OF_RANGE`, `WRONG_CONTEXT`); room updates puzzle state machine + sends feedback signal to HUD

### 6.3 Sprite rendering & scale

- **Tile rendering:** Kenney tiles are 16×16 source; imported with `Filter: Nearest`, scaled 4× → 64×64 on-screen. Rooms are designed on a 20×11 tile grid → 1280×704 base resolution (16:9-ish).
- **Character rendering:** Ethan sprite source 512×512 PNG. Imported as `AnimatedSprite2D` frames. Set `Sprite2D.scale = Vector2(0.4, 0.4)` → renders at ~205×205, roughly 3× a tile height. This matches chibi proportions in-world.
- **Directional movement & flipping:**
  - Walking up (`subir`): show `walk_up` pose (if provided) or default `walk_1`/`walk_2` with no flip
  - Walking down (`bajar`): show `walk_down` pose (if provided) or default
  - Walking right (`derecha`): show `walk_1`/`walk_2` poses, `flip_h = false`
  - Walking left (`izquierda`): show `walk_1`/`walk_2` poses, `flip_h = true`
  - Asymmetric design elements (e.g., a side bag) are acceptable to flip in MVP
- **Sprite frame names expected** (under `assets/sprites/characters/ethan/`):
  - `idle.png` (required) — front/3-quarter facing
  - `walk_1.png` (required) — left foot forward (used for all walking directions via flip)
  - `walk_2.png` (required) — right foot forward
  - `action.png` (required) — arms raised, generic interaction
  - `surprised.png` (required) — open mouth, dialogue/reaction
  - Optional pose extensions (post-MVP): `walk_up.png`, `walk_down.png`, `walk_side.png`

### 6.4 Persistence

- Per-session only (no save/load). Page reload = restart.
- Language preference stored in `localStorage` for next visit.
- No analytics, no remote state.

### 6.5 Error handling boundaries

- **Mic permission denied (initial):** show overlay "El juego necesita el micrófono. Da permiso y refresca."
- **Mic permission revoked mid-game:** pause game, show same overlay
- **Browser unsupported:** detect on load (no `SpeechRecognition` constructor), show "Por favor usa Chrome o Edge" splash
- **Speech recognition `onerror` event:** auto-restart with exponential backoff (1s, 2s, 5s); after 3 consecutive failures show "Mic con problemas — refresca" banner with manual retry button
- **Recognition restart audio gap:** 200ms buffer overlap in `voice.js` (see 5.1); accept that very fast consecutive commands may collide — surface "no entendí, repite" feedback rather than silent fail

## 7. Art and audio

### 7.1 Visual direction

- **Style:** Chibi (large head, small body), thick outlines, cel-shaded, vibrant saturated palette
- **Perspective:** Top-down 3/4 view (see section 4.2)
- **Palette:** Deep purple (#581c87), pumpkin orange (#f59e0b), candle gold (#fbbf24), ghost white (#f3f4f6), shadow indigo (#3b0764)
- **Lighting:** Soft warm candlelight in dark rooms, gradient backgrounds, occasional firefly particles for atmosphere
- **Tile size:** 16×16 source, rendered at 4× scale (64×64 on screen)

### 7.2 Asset sources

- **Kenney "Tiny Dungeon"** — walls, floors, doors, props
- **Kenney "Generic Items"** — books, keys, candles, furniture
- **Custom — User-provided character art:**
  - **Ethan (protagonist):** Already designed by the user. User generates a 5-pose sprite reference following the workflow below.
  - **Ghost NPC, Ghost-cat NPC, Title art:** Designed by user with same AI-guided process after Ethan is locked in (so style is consistent with Ethan's look).
- **Sprite specification (Option 1 — minimum viable, 5 poses per character):**
  - **Poses required:** `idle.png`, `walk_1.png`, `walk_2.png`, `action.png`, `surprised.png` (see 6.3 for use)
  - **Format:** PNG with alpha channel (transparent background)
  - **Source dimensions:** 512×512 px per pose (higher resolution like 1024×1024 is fine; will be downscaled at import via `Sprite2D.scale`)
  - **Layout:** 5 separate PNG files per character (preferred for MVP — easier to regenerate individually); alternative: single horizontal sheet `2560×512`
  - **Background:** Pure transparency (cropped with rembg or remove.bg)
  - **Naming convention:** `assets/sprites/characters/<name>/idle.png`, `walk_1.png`, `walk_2.png`, `action.png`, `surprised.png` — lowercase, underscores, no accents or spaces
  - **Consistency requirements:** Same character size across all 5 poses; feet aligned at same Y baseline; identical design/colors/proportions
  - **Orientation:** Character ideally faces forward/3-quarter view in `idle`. `walk_1`/`walk_2` poses can be side-facing right (will be flipped horizontally for left). If user prefers different orientation, document and adjust `CharacterController.gd`.
- **Pipeline:**
  1. User generates / provides character reference (single hero pose)
  2. User requests 5-pose sheet keeping exact same design
  3. Background removal (rembg, remove.bg, or Photoshop)
  4. Split into individual PNG poses per spec above
  5. Import into Godot as `SpriteFrames` resource for `AnimatedSprite2D`
  6. Animation timing tuned inside Godot (idle slow loop ~0.5s/frame, walk 0.15s/frame, action one-shot 0.3s, surprised one-shot 0.4s)
  7. Godot uses tweening (position, slight scale/rotation) to add motion polish on top of static frames

### 7.3 Audio

- **Music:** 1 ambient loop per room (cozy halloween: music box, soft strings)
- **SFX:** Candle light, door creak, footstep loop, book push, key jingle, ghost whoosh, victory chime
- **UI:** Soft chime on recognized command, gentle "huh?" sound on unknown
- **Dialogue:** Text bubbles only — no voice acting or TTS in MVP

## 8. Definition of Done (MVP)

The MVP is complete when all of these are true:

- [ ] 3 rooms playable end-to-end on Chrome desktop
- [ ] Both ES and EN command sets work, selectable at start
- [ ] All 10 canonical verbs (`caminar`, `parar`, `encender`, `abrir`, `empujar`, `agarrar`, `usar`, `hablar`, `buscar`, `dar`) plus the 4 direction modifiers (`arriba`, `abajo`, `izquierda`, `derecha`) trigger correctly ≥90% of the time in manual testing
- [ ] Unknown commands always produce visible feedback (no silent failures)
- [ ] HUD shows transcript bubble + mic status dot + contextual suggestion chips
- [ ] Mic permission flow tested: grant path works, deny path shows overlay, mid-game revoke shows overlay
- [ ] Ambient music and at least 6 SFX present
- [ ] Fade transitions between rooms work without input bleed
- [ ] Victory screen on freeing the ghost
- [ ] Build deployed publicly on **GitHub Pages** with shareable link
- [ ] Tested on Chrome desktop (must), Edge desktop (should), Safari desktop (best effort — degraded OK)
- [ ] Browser unsupported splash works on Firefox

## 9. Out of scope (MVP)

- Save/load slots
- Difficulty levels
- Multiplayer
- More than 3 rooms
- Mobile / touch fallback controls
- Achievements, collectibles
- Cinematics or pre-rendered cutscenes
- Localization beyond ES + EN
- Custom shaders or post-processing
- Analytics / telemetry
- TTS or voice acting
- Multi-item inventory (single-slot "hand" only)
- Jumping or platforming mechanics
- itch.io deployment (unless iframe mic-permission test passes early)
- Optional directional walk poses (walk_up / walk_down / walk_side specific frames)

## 10. Risks and mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Web Speech API recognition is poor in Spanish or with accents | Medium | High | Closed vocabulary + adaptive fuzzy matching + synonym/conjugation map; manual testing during dev; ship with prominent "speak clearly" tip |
| Godot HTML5 + JS bridge (`create_callback`) has integration friction | Medium | Medium | Build voice bridge first as a vertical slice (mic → Godot signal logged to console) before any game content |
| Browser autoplay/mic policies block first interaction | Low | High | Explicit "Empezar" button triggers `getUserMedia` AND first `SpeechRecognition.start()` synchronously |
| Player doesn't know what to say | High | Medium | Strong onboarding via talking portrait; persistent suggestion chips; contextual hints after 45s idle |
| Scope creep (wanting 5 rooms, inventory, save…) | High | High | This spec is the contract; explicit out-of-scope section above; only expand after MVP ships and gets validated feedback |
| Custom Ethan/ghost art slows development | Medium | Medium | Ethan design already exists (user-provided); ghost & ghost-cat can use Kenney placeholder sprites recolored and replaced with custom art near end |
| Safari `continuous: true` unreliable | Medium | Low | Demoted to "best effort"; OK to degrade UX or show "use Chrome" message |
| itch.io iframe blocks `getUserMedia` | Medium | Medium | Primary host = GitHub Pages (no iframe). itch.io only attempted as secondary distribution after explicit iframe test passes |
| SpeechRecognition restart loses ~200ms of audio | High | Low | 200ms overlap buffer in `voice.js`; for words missed, "no entendí" feedback + player repeats |
| False positives on short verbs (Levenshtein) | Medium | Medium | Adaptive threshold by word length (see 5.5) |

## 11. Success metrics (post-launch)

The MVP is successful if, after sharing the link with 5-10 testers:

- ≥70% complete the full 3-room playthrough without getting stuck
- ≥80% find the voice mechanic "fun" or "novel" in qualitative feedback
- Average recognition success rate ≥85% in real usage

## 12. Bug-review changelog (2026-05-16)

This revision applied fixes for 20 issues found in spec review:

| # | Issue | Resolution |
|---|---|---|
| 1 | JavaScriptBridge direction was wrong (eval JS-from-Godot vs callback Godot-from-JS) | Replaced with `JavaScriptBridge.create_callback()` pattern in §6.2 |
| 2 | Safari `continuous: true` unreliable | Demoted Safari to "best effort" in §2 and §5.1 |
| 3 | `interimResults: false` adds 500-1500ms latency | Documented trade-off in §5.1; OK for puzzle pacing |
| 4 | Unused verbs `salta`/`suelta` in MVP scope | Removed from vocabulary (§5.3) and DoD (§8); now 10 canonical verbs + 4 direction modifiers |
| 5 | Inventory over-engineered | `GameState` simplified to single-slot "hand" (§6.1 state scope) |
| 6 | Canonical form inconsistent (infinitive vs imperative) | Canonical = infinitive internally; UI shows imperative; explicit conjugation map (§5.2, §5.3) |
| 7 | NPC dialogue rendering ambiguous | Text bubbles only for MVP (§5.4, §7.3) |
| 8 | 45s hint vs 60s restart timing conflict | Hint timer is decoupled, based on game time, paused during fades (§4.5) |
| 9 | Mic permission flow vs language selector unclear | Explicit 6-step UX flow documented (§5.1) |
| 10 | Mid-game mic revocation not handled | Listen to `permissions.onchange`, show overlay (§5.1, §6.5) |
| 11 | Room transitions undefined | Fade-to-black 500ms via Transition autoload (§4.4, §6.1) |
| 12 | Camera ambiguity (side vs top-down) | Top-down 3/4 view chosen (§4.2); movement vocabulary updated |
| 13 | Sprite poses (front) vs lateral movement | Documented horizontal flipping; optional directional poses post-MVP (§6.3) |
| 14 | SpeechRecognition restart audio gap | 200ms overlap buffer + "no entendí" fallback (§5.1, §6.5) |
| 15 | Levenshtein ≤2 too loose for short verbs | Adaptive threshold by word length (§5.5) |
| 16 | Tile size vs character size mismatch | Explicit scale formulas (§6.3): tiles 4×, character 0.4× |
| 17 | itch.io iframe + mic permission risk | Primary host = GitHub Pages; itch.io gated on test (§2, §3, §10) |
| 18 | (already consistent — no change) | — |
| 19 | "Empuja libro rojo del estante alto" used un-spec'd modifier | Simplified to "empuja libro rojo" with only one red book (§4.3 Room 2) |
| 20 | Schema didn't support indirect object | Added `indirect_object` field; default-to-nearest-NPC rule (§5.2, §5.3) |

## 13. Next step

Hand off to the writing-plans skill to produce a phased, testable implementation plan.
