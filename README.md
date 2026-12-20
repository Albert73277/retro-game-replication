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
| **Gate 0 — 时代可行性红线与参考规格** | 先判断 **8-bit 纯代码甜点区**（FC/NES、1981–1989 街机，纯 JS 可达 90%+ 还原）vs **16-bit 资产驱动天花板**（CPS-1/Neo Geo/SFC+），绝不盲目用几何体硬上写实街机；动工前先锁定参考视频、BGM、分辨率、色板与节奏规格。 |
| **Gate 1 — 真实乐谱与 24-tick 2A03 音源** | 严禁靠记忆编造或“4 小节近似”经典旋律；使用 **24-tick/拍** 事件音序器完整支持三连音与摇摆节奏，并在 Node 中自动断言小节拍数对齐；坦诚标注桌面 TTS 语音与真实街机声优/ADPCM 采样的差距。 |
| **Gate 2 — 节奏物理与宽容判定框** | 计算相对逼近速度保证反应窗口；用数学与 Node 脚本证明跳跃高度/距离能越过最高障碍与最宽沟壑；向内收缩致命判定框、守护龟壳状态切换与反弹保护帧，分离爬藤与起跳按键冲突。 |
| **Gate 3 — 像素矩阵底脚贴地与渲染层级** | 8-bit 角色必须使用索引像素矩阵（禁用胶囊/椭圆几何体拼写实人物）；强制**底脚对齐最后一行像素**杜绝浮空抖动；严格 Z-Order（如水管遮挡食人花与进管角色）；禁用纯色占位背景，检查地标裁切与弹窗溢出。 |
| **Gate 4 — 四层强制核验** | Layer 1 语法与音轨对齐（Node）→ Layer 2 底脚像素与关卡完整性（Node）→ Layer 3 核心物理与边界模拟（Node）→ Layer 4 浏览器真实截图 + **与原版参考帧并排对比**。 |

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
