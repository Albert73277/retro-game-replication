# Codex Edition

本分支将 `skills/retro-game-replication/SKILL.md` 适配为 OpenAI Codex 可用的 skill。

- 安装位置：`<user>/.codex/skills/retro-game-replication/SKILL.md`
- 与 Claude Code 版的差异：本 skill 正文不含 Claude 专属工具名（`Write`/`Read`/`Grep`/`Glob`），内容与 `main` 一致，可直接安装使用；复刻方法、质量门逻辑、触发词与前后端技术约束保持不变。
- 基线：基于 `main`（v1.1.0），不影响原 Claude Code / Antigravity 版分支。
- 许可证：MIT（沿用上游 `LICENSE`）。
