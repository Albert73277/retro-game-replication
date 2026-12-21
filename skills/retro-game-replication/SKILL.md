---
name: retro-game-replication
description: >-
  Anti-pitfall playbook and quality-gate workflow for replicating classic retro,
  FC/NES, arcade, and pixel-art browser games (zero-dependency HTML5 Canvas +
  Web Audio API 2A03 synthesis). Always use this skill before designing, coding,
  refining, or auditing ANY game replica, remake, clone, or TAS-style browser
  port — including when the user says 复刻游戏, 红白机, FC游戏, NES游戏, 街机复刻,
  马戏团, 超级马里奥, 荒野大镖客, 枪烟, 坦克大战, 魂斗罗, 像素游戏重制, 参照视频/TAS复刻,
  核对复刻质量, or shares a Bilibili/YouTube gameplay video to recreate, even if
  they do not mention "skill" or "retro-game-replication".
---

# Retro Game Replication — Anti-Pitfall Playbook

Lessons distilled from real FC/NES browser replicas (*Circus Charlie 1986*, *Super Mario Bros. 1985*, *Gun.Smoke 1988*) and our 16-bit CPS-1 arcade attempt (*Street Fighter II': Champion Edition 1992*). Follow every gate in order before claiming a replica is done — guessing from memory produces a lookalike, not a faithful replica.

---

## Gate 0 — Reference-First & Era Feasibility Before Coding

### 0.1 Hardware Era Feasibility Boundary (Read First!)

Before writing a single line of game code, classify the target game's hardware era and be **completely honest** with the user about what zero-dependency pure code can faithfully match:

- **8-bit Pure-Code Sweet Spot (FC/NES & 1981–1989 Arcade)**: `16×16` to `16×32` indexed sprites (3–4 colors), tile-based backgrounds, 4-channel PSG/2A03 audio (e.g., *Circus Charlie*, *Super Mario Bros.*, *Adventure Island II*, *Contra FC*, *Battle City*). Pure JS Canvas + Web Audio can reach **90%+ authentic look & feel**.
- **16-bit Asset-Driven Ceiling (CPS-1 / Neo Geo / SNES+, 1991+)**: `64×80`+ anatomical sprites with 4–6 tone shading ramps and 40+ frames per fighter, richly textured hand-painted parallax stages, 8-channel FM + real voice-actor/Foley ADPCM samples (e.g., *Street Fighter II*, *KOF '97*, *Metal Slug*).
- **Hard Rule**: Never rush into a pure-code geometric remake of a 16-bit realistic-art game without warning the user upfront about the visual/audio ceiling. Offer explicit choices first:
  1. **Asset-driven pipeline** (generated or properly authored spritesheets & backgrounds + verified full-score music);
  2. **Engine-only + user-supplied local assets** (plug-in sprite sheets, stage art, and audio files);
  3. **Pivot to an 8-bit classic** where pure-code fidelity genuinely shines.

### 0.2 Reference Spec Checklist

Never start writing sprites, music, or physics from vague memory. Before touching game code, lock down a concise reference spec from verified gameplay video, screenshots, sheets, MIDI, or disassemblies:

1. **Exact BGM inventory**: Track name, key signature, time signature, BPM, whether triplets exist, and whether the title screen is **silent** (many 1985–86 FC titles are silent on title).
2. **Vertical screen composition & HUD**: Exact native resolution (`256×224` or `256×240`), HUD border/position, where background scenery vs. black void sits (e.g., high-altitude stages push the crowd to the bottom 25–30%), and exact biome palettes.
3. **Key character/prop silhouettes & colors**: Verify primary vs. accent colors so costumes never get inverted (e.g., pink clown suit + cyan cap, NOT blue suit + red cap; orange lion with white belly/legs, NOT solid yellow).
4. **Real pacing metrics**: Measure approximate `px/frame` scroll/obstacle speeds, jump airtime (`s`), and gap/obstacle heights in tiles.
5. **Delivery strategy**: For multi-stage games with high visual/audio expectations, perfect **Title Screen + Stage 1** to reference quality first, or verify each distinct biome explicitly before calling the whole game done.
6. **Multi-phase enemy/weapon state machines**: Check exact projectile trajectories and special-item phases from reference video/guides before coding — never collapse nuanced mechanics from vague memory (e.g., diverging vs. parallel twin shots; airborne harmless toss → ground defusable/collectible window → flashing warning → delayed explosion). Write out each phase's state, visual cue, pickup reward, and damage trigger upfront.

---

## Gate 1 — Cartridge-Accurate Audio (Zero Improvised Melodies & Honest Voice Limits)

The #1 user complaint in retro remakes is *"the music sounds nothing like the original"*.

- **Verify real notes — never invent or "approximate" melodies**: Transcribe or cross-check actual notes (full **Intro + A/B sections**, not just a 4-bar loop guessed from memory!) against sheets, MIDI, or cartridge disassembly data. Players spot wrong notes in under 1 second. If a track is unverified, tell the user clearly instead of improvising filler "vibe" melodies.
- **Voice acting & realistic Foley trap (16-bit+ games)**: Desktop OS TTS (Windows SAPI/WinRT), even after bandpass EQ and saturation, reads syllables flatly and **never** matches shouting arcade voice actors (*"Hadouken!"*, *"Shoryuken!"*); basic white-noise bursts never match real OKI ADPCM punch/Foley samples. Never oversell TTS as authentic arcade voice acting — either disclose the limit upfront or use user-supplied real audio assets.
- **Use a 24-tick-per-beat event sequencer for triplets**: Fixed 8th/16th-note string arrays break authentic swing and quarter-note/8th-note triplets (e.g., SMB1 Overworld `G4–E5–G5` and Underground chromatic turnaround). Represent notes as `[midiOrFreq, startTick, durationTicks]` with `24 ticks = 1 quarter note` (`96 ticks = 1 bar` in 4/4, `72 ticks = 1 bar` in 3/4).
- **Assert exact bar lengths & lead octave in Node**: Never rely on eyeballing spaces in a token string — one dropped rest turns a 16-step 4/4 bar into a 14-step 7/8 bar (a classic real bug). Validate automatically that every looping section sums to an exact integer multiple of `ticksPerBar` (or `stepsPerBar`) and contains zero `NaN` / undefined pitches. When importing archive MIDIs, also assert the **lead-channel median MIDI pitch** — many community MIDIs transcribe the NES lead 1 octave too low and need a `+12` semitone transpose to match cartridge brightness.
- **Production Web Audio lookahead & unlock architecture**:
  - **Chunked lookahead sequencer + per-track `trackGain`**: Never schedule an entire 32-bar track synchronously (stalls the audio thread and prevents instant cuts) and never carry `_nextStartTime` across track switches (skipping a 48s intro or 60s loop future-locks the next track into dead silence!). Route each active BGM through a dedicated child `trackGain` node, advance in **~200ms lookahead chunks** (~45ms poll), and immediately zero & disconnect the old `trackGain` + reset timing anchors on `stopBgm()` / `playBgm()` for 0ms cuts.
  - **Background-tab throttle recovery**: Compare the **last scheduled note timestamp** (`_sectionStartTime + _lastScheduledTick * secPerTick`) against `ctx.currentTime - 1.0` — NEVER compare `_sectionStartTime` alone, or a long looping track resets back to tick 0 every second!
  - **Bulletproof gesture unlock**: Call `ctx.resume()` immediately after `new AudioContext()` whenever `state === 'suspended'`, auto-start pending BGM once `.resume()` resolves, and bind unlock to `keydown`, `pointerdown`, `click`, and audio toggle buttons (not just a single canvas click handler).
- **Full event SFX coverage & layering**: Don't limit SFX to player shooting and death — synthesize distinct cues for **enemy fire, throws, pickups/defuses, armor/mount hits, and pause/menu ticks**. Layer filtered noise sweeps (`filter.frequency` ramp), pitch drops, subtle vibrato, and octave harmonics for punchy 2A03 character; enforce strictly monotonic envelope timestamps (`tAtk < tDec < tRel < tEnd`) inside `try/catch` so a single short-note edge case never breaks playback.
- **Authentic NES 2A03 timbre & articulation**:
  - Use `PeriodicWave` for real `12.5%`, `25%`, and `50%` pulse duty cycles, `triangle` for bass, and filtered noise bursts for percussion.
  - Keep attack crisp (~2–4 ms) and use dry staccato gating (`~0.65–0.80` of note duration on pulse leads) — avoid muddy legato envelopes or heavy modern electronic kick drums.
  - Match the real tempo ramp (e.g., `1.32×` hurry-up mode) and disconnect/clear pending scheduler timers on stop/stage switch.

---

## Gate 2 — Pacing, Physics, Hitboxes & Collision Separation

The #2 user complaint is *"the game is too fast, I can't react, and I die unfairly"*.

- **Anti-"first-draft too fast" baseline**: Add player speed + oncoming hazard speed (`px/frame`) and verify generous reaction time across a `256px` screen width. AI first drafts routinely overtune action/shooter pacing — start enemy speed, enemy bullet speed, and auto-scroll **~25–30% calmer** with `entryGrace` (no-shoot spawn buffer) frames so players can break containers, collect drops, and read patterns comfortably; speeding up later is easy, frustrating players on v1 is fatal.
- **Decoupled collision layers & anti-trap scrolling**: Explicitly separate `isBlockedForActor(…, isPlayer)` from `isBlockedForBullet(…, fromPlayer)` from day one — sealing dead-end side alleys to protect players must never accidentally block bullets from hitting window snipers or enemies behind low cover. On auto-scrolling games, guard scroll-carry against pushing the player into walls and slide horizontally out of bottom-edge traps.
- **Classic control soul + modern comfort**: Preserve the original's iconic control feel (e.g., 2-button firing chords with a 2-frame grace window so simultaneous presses fire reliably), while defaulting repetitive high-frequency actions (like shooting) to **hold-to-autofire** differentiated by weapon fire-rate tiers.
- **Prove jump reach mathematically & in Node tests**:
  - Measure real standing apex, running apex, and horizontal jump distance at 60Hz fixed timestep.
  - Assert standing apex clears the tallest mandatory vertical obstacle (e.g., 4-tile pipe = `64px` -> require `≥ 68px` apex) and running jump clears the widest pit with margin.
- **Forgiving, authentic hitboxes**:
  - Shrink player/hazard hurtboxes inward from visual sprite edges (never kill on glowing flame halo pixels).
  - Keep stomp detection generous on falling descent (`vy > 0`).
  - Guard state transitions: never shrink or shift a shell's hitbox (`h = 14; y += 8`) when re-stomping an already-shelled/moving shell — that buries it into the floor.
  - Add brief `kickGrace` frames after kicking a shell so the player never takes self-damage on the kick frame.
- **Separate overloaded controls**: Never bind the same key (e.g., `ArrowUp` / `KeyW`) to both **grab/climb** (vine/ladder) and **jump-detach** on the same frame — add a dedicated jump-key check (`Space` / `Z` / `K`) while climbing.
- **Test real reachability of secret routes**: Verify Warp Zones, ceiling runs, vine chimneys, and loop-back maze boundaries actually have unobstructed air paths and working destination triggers.

---

## Gate 3 — Visual Clarity, Smooth Rendering, Grounding & Z-Order

The #3 user complaint is *"it looks stiff, blurry/pixel-cramped, stuttery, or different from the original"*.

- **No procedural capsule/ellipse rigs for detailed characters**: Drawing detailed human/arcade fighters with `fillEllipse` / `drawLimb` geometric primitives reads like a stick-figure mini-game next to real pixel art and easily hides faces behind misplaced limbs. For 8-bit FC/NES titles, author crisp **indexed pixel matrices** or high-detail offscreen-baked sprites with authentic palettes; for 16-bit+ games, use real raster/sprite-sheet assets rather than geometric rigs.
- **Two valid visual resolution modes (ask or match user taste)**:
  - **Native `1×` Pixel-Exact** (`256×240`, `imageSmoothingEnabled = false`, CSS `image-rendering: pixelated`): best when chunky CRT pixels are explicitly wanted and `16×16` silhouettes read clearly at integer scale.
  - **Logical World + `3×` HD Soft Remaster** (`256×240` logical physics/scroll coordinates + `768×720` offscreen-baked detailed sprites, softened palette/shadows, `imageSmoothingEnabled = true`): ideal when small props/pickups are unreadable on modern high-DPI screens or harsh stairs distract players. Differentiate pickups purely via high-contrast art/silhouettes (no text labels cluttering gameplay), and shatter destructible props into brief flying particles rather than leaving ground debris that obscures drops.
- **Zero micro-stutter rendering (60Hz & high-refresh)**:
  - **Never `Math.round()` logical coordinates before multiplying by `RENDER_SCALE`**: on slow scrolling (`< 1` logical px/frame) at `3×` scale, logical rounding freezes entities for 3–4 frames then jumps **3 physical pixels at once**. Render sprites/backgrounds at floating-point scaled positions.
  - **Snap 60Hz VSync jitter & interpolate `prev → curr`**: snap near-60Hz `rAF` deltas (`15.2–18.2ms`) to `FIXED_DT` and absorb tiny residual drift (`< 2ms`) to prevent `0/2`-step beats; snapshot `prevCamY` / `prevX` / `prevY` each physics tick (and sync them on teleports/stage jumps) and interpolate with `alpha = accum / FIXED_DT` for silky high-refresh motion.
  - **Pre-bake static art to offscreen canvases**: use a cached `CanvasPattern` for scrolling ground tiles and lazily bake static gradient overlays, buildings, and fences once into offscreen canvases — eliminates per-frame `createLinearGradient` allocations and GC hitches.
- **No flat placeholder backdrops, clipped landmarks, or cramped modals**: Never leave plain flat rectangles as stand-ins for iconic art (e.g., world maps or ornate buildings). Check that iconic stage signs/landmarks are fully visible inside the opening camera view (not clipped at the left/right screen edge), and ensure UI modals (e.g., Command Lists, Stage Select) fit cleanly inside the cabinet viewport without awkward scrollbar clipping or orphan line wraps.
- **Bottom-Foot Alignment Rule (Anti-Floating)**:
  - Every grounded animation frame of a sprite (`stand`, `walk1..3`, `skid`, `crouch`, `fire`, `goomba1..2`, `koopa1..2`, `buzzy1..2`, `bowser1..2`, NPCs) **MUST** place its bottom-most opaque pixel on the **exact bottom row** (`row === height - 1`). Zero blank bottom padding!
  - Draw grounded sprites bottom-aligned: `dy = Math.round(entity.y + entity.h - sprite.height)` so feet stay glued to the ground with zero bobbing or floating across frames.
  - Write a Node assertion to enforce this automatically on every grounded matrix!
- **Correct Z-Order Layering**:
  1. Sky/biome backdrop + atmospheric details (night stars, underwater water surface).
  2. Distant scenery (hills, bushes, clouds, exit castles — never place a castle on a stage/title screen that doesn't have one!).
  3. Non-pipe solid tiles, platforms, warp text labels.
  4. **Pipe-occluded entities**: Piranha Plants (clipped at pipe mouth) and player **during pipe entry/exit transitions**.
  5. **Foreground pipe tiles** (`PIPE_*`, `HPIPE_*`) drawn on top of pipe-occluded entities so things visibly slide into/out of pipes.
  6. Active foreground entities, items, fireballs, particles, popups.
  7. **HUD** with 1px black drop shadow everywhere, plus a clean solid black header band on ceiling-covered rooms (e.g., Castle) so text never fights stone bricks.
- **Lively Multi-Frame Animation**: Use 2–3 distinct frames for every recurring actor (walk cycles, swimming poses, Bowser roaring mouth & stepping feet, lava/water ripples, question block pulse, spinning coins). Avoid stiff 1-frame cutouts.
- **Zero-Dependency Offline Architecture**:
  - Use IIFE global namespace + `<script defer>` (works on both `file://` and HTTP without CORS/bundler errors).
  - Pre-bake sprite matrices/HD art, repeating ground patterns, and static props into offscreen `<canvas>` caches (using `imageSmoothingEnabled = false` + `image-rendering: pixelated` in Native `1×` mode, or `imageSmoothingEnabled = true` with `'high'` quality in `3×` HD Soft Remaster mode).
  - Provide keyboard shortcuts, Mute (`M`), BGM (`B`), CRT scanlines toggle, and a direct stage-select dropdown for effortless QA and replay.

---

## Gate 4 — Mandatory 4-Layer Verification

Never declare a retro replica complete until all 4 layers pass with evidence:

1. **Layer 1 — Syntax, Audio Scheduler & SFX Integrity (Node)**:
   - Run `node --check` on every JS file.
   - Verify every BGM track has zero invalid/NaN notes, exact bar/beat tick alignment (`totalTicks % ticksPerBar === 0`), and a healthy lead-channel median pitch (octave check for imported MIDIs).
   - Run a **mocked `AudioContext` unit test** proving: `unlock()` calls `resume()` on a newly created suspended context and auto-starts pending BGM; skipping a long intro switches tracks at `currentTime + ~0.03s` (no future-lock) and disconnects the previous `trackGain`; pumping 6+ seconds continuously advances `intro → loop` without resetting; tab-throttle jumps recover cleanly; and every SFX name in the game generates audio nodes with zero thrown errors.
2. **Layer 2 — Sprite Grounding & Level Integrity (Node)**:
   - Assert every grounded sprite matrix has opaque pixels on `row === height - 1`.
   - Build every stage and sub-room; assert valid grid sizes, valid pipe/warp targets, unobstructed Warp Zone drop paths, and working boss/flagpole goals.
   - Simulate `300+` ticks per stage with rendering mocked to catch uncaught errors.
3. **Layer 3 — Core Mechanics & State-Machine Simulation (Node)**:
   - Programmatically verify movement, standing/running jump apex, power-up progression, enemy stomp/shell/kick edge cases (including moving-shell re-stomp and fireball-immune shells), secret vine climbing without instant detach, pipe/warp transitions, stage clear tally, and boss/victory endings.
   - Verify **multi-phase entity state machines** step-by-step (e.g., airborne harmless → ground collectible/defusable → flashing warning → blast radius check inside/outside), **decoupled actor vs. bullet collisions**, hold-to-autofire/chord-grace input rules, and `prev → curr` interpolation sync on stage jumps.
4. **Layer 4 — Real Browser Visual Inspection**:
   - Note: webview browsers often block `file://`; serve over a temporary `http://127.0.0.1:<port>` server when inspecting.
   - Capture screenshots of **Title Screen**, **Stage 1 active gameplay** (grounded character + enemies + blocks), and **distinct biomes/special rooms** (e.g., Underground/Warp Zone, Underwater, Castle).
   - **Actually open and visually inspect the saved PNG files** (never trust text summaries alone) to verify zero floating sprites, zero HUD overlap, zero misplaced props, and zero console errors.
   - **Side-by-Side Reference Reality Check**: Do not stop at "zero console errors and grounded feet". Place a real frame from the user's reference video alongside your screenshot and honestly check: (1) silhouette/anatomy & color fidelity, (2) facial readability (zero limbs or subtitles covering faces), (3) background texture/prop density (no flat-box placeholders or clipped signs), and (4) HUD bevel/font/layout resemblance.
   - Stop the temporary local HTTP server when done.
