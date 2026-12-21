# retro-game-replication (Antigravity Edition)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Release](https://img.shields.io/github/v/release/Albert73277/retro-game-replication?color=blue)](https://github.com/Albert73277/retro-game-replication/releases)

English | [简体中文](README.md)

> **Branches (pick the one matching your client):**
> | Branch | Platform | Author | Quick Download |
> |---|---|---|---|
> | **[`main`](https://github.com/Albert73277/retro-game-replication/tree/main)** | **Claude Code** (with `.claude-plugin/`) | Albert73277 | [Download Claude Code ZIP](https://github.com/Albert73277/retro-game-replication/archive/refs/heads/main.zip) |
> | **[`antigravity`](https://github.com/Albert73277/retro-game-replication/tree/antigravity)** *(current)* | **Google Antigravity** (with `plugin.json`) | Albert73277 | [Download Antigravity ZIP](https://github.com/Albert73277/retro-game-replication/archive/refs/heads/antigravity.zip) |

A battle-tested **Google Antigravity** plugin and anti-pitfall playbook for replicating classic **8-bit FC/NES and early arcade games** in zero-dependency HTML5 Canvas + Web Audio API (2A03 synthesis).

## The 5 Quality Gates

| Gate | What It Prevents |
|---|---|
| **Gate 0 — Era Feasibility & Reference Spec** | Separates the **8-bit pure-code sweet spot** (FC/NES & 1981–1989 arcade, 90%+ achievable in pure JS) from the **16-bit asset-driven ceiling** (CPS-1/Neo Geo/SNES+). Locks down verified BGM, palettes, HUD composition, pacing metrics, and **multi-phase enemy/weapon state machines** before coding. |
| **Gate 1 — Cartridge-Accurate Audio & Production Scheduler** | Bans improvised melodies; uses a **24-tick-per-beat** event sequencer with bar-length & MIDI lead-octave assertions; adopts a **~200ms chunked lookahead scheduler + per-track `trackGain`** to prevent future-lock silence & tab-throttle resets; layers full event SFX (enemy shots, throws, defuses, armor hits, pause) and discloses TTS/Foley limits honestly. |
| **Gate 2 — Pacing, Collision Separation & Controls** | Starts enemy/bullet speeds 25–30% calmer with `entryGrace` buffers; **decouples actor vs. bullet collisions** with anti-trap scrolling; pairs authentic control schemes with hold-to-autofire comfort; proves jump reach and forgiving hurtboxes mathematically in Node. |
| **Gate 3 — Visual Modes, Zero-Stutter Rendering & Grounding** | Supports both **Native 1× Pixel-Exact** and **Logical World + 3× HD Soft Remaster** modes; avoids logical-coord `Math.round()` staircase jumps via floating-point coords, 60Hz VSync snapping, `prev→curr` interpolation, and offscreen caching; enforces **bottom-row foot alignment** and Z-order occlusion. |
| **Gate 4 — Mandatory 4-Layer Verification** | Layer 1 syntax, MIDI octave & **mocked `AudioContext` scheduler/SFX tests** (Node) → Layer 2 sprite grounding & level integrity (Node) → Layer 3 physics, **multi-phase state machines & collision separation** (Node) → Layer 4 real browser screenshots + **side-by-side reference comparison**. |

> Distilled from real retro-game replication retrospectives. Contains no copyrighted ROMs, sprite sheets, audio recordings, secrets, or personal machine paths.

## Installation (Antigravity)

### Option 1: Global Antigravity Plugin (Recommended)

Toggle on/off as a single plugin and keep in sync with `git pull` / `git push`:

**macOS / Linux:**

```bash
git clone -b antigravity https://github.com/Albert73277/retro-game-replication.git ~/.gemini/config/plugins/retro-game-replication
```

**Windows PowerShell:**

```powershell
git clone -b antigravity https://github.com/Albert73277/retro-game-replication.git "$env:USERPROFILE\.gemini\config\plugins\retro-game-replication"
```

After cloning, manage `retro-game-replication` in Antigravity's Customizations view.

### Option 2: Standalone Skill

- **Global skill**: copy `skills/retro-game-replication` into `~/.gemini/config/skills/`
- **Project skill**: copy `skills/retro-game-replication` into `<project>/.agents/skills/`

## Example Prompts

The skill triggers automatically when matching retro game replication tasks, or invoke explicitly:

- "Replicate FC Adventure Island II in zero-dependency HTML5 Canvas + Web Audio 2A03, starting with a Gate 0 reference spec."
- "Audit this retro NES HTML5 Canvas replica across all 4 verification layers (audio bar alignment, sprite grounding, physics, and browser side-by-side screenshots)."
- "Evaluate whether this classic arcade game fits pure-code replication or needs an asset-driven pipeline."

## Structure

```text
retro-game-replication/
├── plugin.json
├── skills/
│   └── retro-game-replication/
│       └── SKILL.md
├── LICENSE
├── README.md
└── README.en.md
```

## License

[MIT](LICENSE) © Albert73277
