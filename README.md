# retro-game-replication (Antigravity Edition)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Release](https://img.shields.io/github/v/release/Albert73277/retro-game-replication?color=blue)](https://github.com/Albert73277/retro-game-replication/releases)

[English](README.en.md) | 简体中文

> **版本与分支导航（请按你的客户端选择对应分支）：**
> | 分支 | 适用平台 | 署名 | 快速下载 / 安装 |
> |---|---|---|---|
> | **[`main`](https://github.com/Albert73277/retro-game-replication/tree/main)** | **Claude Code**（含 `.claude-plugin/`） | Albert73277 | [下载 Claude Code 版 ZIP](https://github.com/Albert73277/retro-game-replication/archive/refs/heads/main.zip) |
> | **[`antigravity`](https://github.com/Albert73277/retro-game-replication/tree/antigravity)** *(当前分支)* | **Google Antigravity**（含 `plugin.json`） | Albert73277 | [下载 Antigravity 版 ZIP](https://github.com/Albert73277/retro-game-replication/archive/refs/heads/antigravity.zip) |

一个面向 **Google Antigravity** 的复古游戏复刻防踩坑实战插件，总结自多款零依赖 HTML5 Canvas + Web Audio API 复刻项目的真实复盘，覆盖 **FC/NES 与早期街机** 复刻过程中最高频的翻车点。

## 核心五大质量门禁

| 门禁 | 解决的核心痛点 |
|---|---|
| **Gate 0 — 时代可行性红线与参考规格** | 先判断 **8-bit 纯代码甜点区**（FC/NES、1981–1989 街机，纯 JS 可达 90%+ 还原）vs **16-bit 资产驱动天花板**（CPS-1/Neo Geo/SFC+），绝不盲目用几何体硬上写实街机；动工前先锁定参考视频、BGM、分辨率、色板、节奏与**多阶段敌人/武器状态机**规格。 |
| **Gate 1 — 真实乐谱与生产级 2A03 音频调度** | 严禁靠记忆编造旋律；使用 **24-tick/拍** 事件音序器并断言小节对齐与 MIDI 主旋律八度；采用 **~200ms 前瞻分块调度器 + 独立 `trackGain`** 根治切歌未来锁死与后台节流误重置；完整覆盖敌方开火、投弹、拆弹、受击与暂停等分层 SFX，并坦诚标注 TTS 语音上限。 |
| **Gate 2 — 节奏标定、碰撞分层与宽容手感** | 首版敌速/敌弹速保守降速 25–30% 并加出场缓冲期；显式**解耦角色碰撞与子弹碰撞**（防卡边同时子弹可穿墙打狙击手），加卷轴防挤压滑出；保留原版键位灵魂并默认按住连发；数学与 Node 证明跳跃可达性及判定宽容。 |
| **Gate 3 — 清晰度双模式、零卡顿渲染与底脚贴地** | 支持 **Native 1× 硬像素** 与 **逻辑低分 + 3× 高清柔和重制** 双模式；禁对逻辑坐标提前 `Math.round()` 避免 3px 阶梯跳变，启用 `prev→curr` 渲染插值、近 60Hz VSync 对齐及静态离屏预烘焙（CanvasPattern/建筑/围栏）；强制底脚对齐最后一行像素与正确 Z-Order。 |
| **Gate 4 — 四层强制核验** | Layer 1 语法 + MIDI 八度 + **模拟 `AudioContext` 调度/切歌/全 SFX 测试**（Node）→ Layer 2 底脚像素与关卡完整性（Node）→ Layer 3 核心物理、**多阶段状态机与碰撞分层**模拟（Node）→ Layer 4 浏览器真实截图 + **与原版参考帧并排对比**。 |

> 内容全部沉淀自复古游戏复刻工程的实战复盘与迭代，不包含任何受版权保护的 ROM、精灵图集、原声音频、密钥或个人本机路径。

## 安装（Antigravity）

### 方式一：作为 Antigravity 插件全局安装（推荐）

可直接作为单个 Plugin 一键启用或停用，也方便后续 `git pull` / `git push` 同步更新：

**macOS / Linux：**

```bash
git clone -b antigravity https://github.com/Albert73277/retro-game-replication.git ~/.gemini/config/plugins/retro-game-replication
```

**Windows PowerShell：**

```powershell
git clone -b antigravity https://github.com/Albert73277/retro-game-replication.git "$env:USERPROFILE\.gemini\config\plugins\retro-game-replication"
```

安装后可在 Antigravity 的 Customizations 页面中查看并开关 `retro-game-replication`。

### 方式二：仅安装为独立 Skill

- **全局 Skill**：将 `skills/retro-game-replication` 复制到 `~/.gemini/config/skills/`
- **单项目 Skill**：将 `skills/retro-game-replication` 复制到 `<project>/.agents/skills/`

## 使用示例

安装后无需手动调用，Agent 会根据任务关键词自动匹配。也可以显式要求：

- 「帮我用零依赖 HTML5 Canvas + Web Audio 2A03 复刻 FC《冒险岛2》，先做 Gate 0 参考规格评估。」
- 「核对这个像素游戏的复刻质量，跑完 4 层验证（音轨小节对齐、底脚贴地、物理可达性和浏览器并排截图）。」
- 「我想复刻某款街机游戏，先帮我评估它属于 8-bit 纯代码甜点区还是 16-bit 资产驱动区。」

## 目录结构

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
