# AI Agent Config 仓库说明

开始工作前，读取并遵守 `rules/core.md`。

本仓库是 Claude Code、Codex、OpenCode 等工具的统一配置源。共同内容保持平台中立，Claude Code 专用适配放在 `adapters/claude/`。

## 工作约束

- 不提交真实令牌、Cookie、OAuth 状态、浏览器资料或个人认证配置。
- 不从 `~/.claude` 复制未经脱敏的完整设置。
- 新增 Skill 前检查是否与现有 Skill、插件或内建能力重复。
- 安装插件、改变权限、连接账号或写入外部服务前，先展示方案并确认。
- 完成后运行仓库说明中的验证检查。
