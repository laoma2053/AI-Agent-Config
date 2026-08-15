# OpenCode adapter

OpenCode 支持 `AGENTS.md`，也能发现 `.agents/skills/` 和 `.claude/skills/`。

未来安装 OpenCode 后，优先让它读取本仓库的 `.agents/skills/`，并避免同时加载同名 Claude Skills。MCP 配置按当时安装版本的官方格式生成。
