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
| **Gate 0 — Era Feasibility & Reference Spec** | Separates the **8-bit pure-code sweet spot** (FC/NES & 1981–1989 arcade, 90%+ achievable in pure JS) from the **16-bit asset-driven ceiling** (CPS-1/Neo Geo/SNES+). Locks down verified BGM, palettes, HUD composition, and pacing metrics before coding. |
| **Gate 1 — Cartridge-Accurate Audio** | Bans improvised or 4-bar "memory-guessed" melodies. Enforces a **24-tick-per-beat** event sequencer for real triplets, automated Node bar-length assertions, authentic 2A03 pulse duty cycles, and honest disclosure of TTS/Foley limits for 16-bit+ games. |
| **Gate 2 — Pacing, Physics & Hitboxes** | Computes relative closing speeds, proves standing/running jump apex & distance mathematically in Node, shrinks lethal hurtboxes inward, guards shell state transitions, separates climb vs. jump-detach controls, and tests secret-route reachability. |
| **Gate 3 — Pixel Fidelity, Grounding & Z-Order** | Bans procedural ellipse/capsule rigs for detailed characters in favor of indexed pixel matrices (`16×16`–`16×32`). Enforces **bottom-row foot alignment** (zero floating/bobbing), authentic Z-order occlusion (pipes over plants/players), and zero flat placeholder backdrops or clipped landmarks. |
| **Gate 4 — Mandatory 4-Layer Verification** | Layer 1 syntax & audio ticks (Node) → Layer 2 sprite grounding & level integrity (Node) → Layer 3 mechanics simulation (Node) → Layer 4 real browser screenshots + **side-by-side comparison against real reference frames**. |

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
