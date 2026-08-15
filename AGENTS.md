# AI Agent Config 仓库说明

开始工作前，必须读取并遵守 `rules/core.md`。

## 仓库目标

本仓库维护多个 AI Agent 工具的共同规则、通用 Skills 和平台适配模板。共同内容保持平台中立；Claude、Codex、OpenCode 的专用配置分别放入 `adapters/`。

## 约束

- 不提交真实令牌、Cookie、OAuth 状态、浏览器资料或个人认证配置。
- 不直接复制用户主目录中的完整配置文件；只能生成已脱敏模板。
- 新增 Skill 前检查触发范围和已有 Skill，避免职责重叠。
- MCP 默认关闭或按需启用；全局基线只保留高频、边界清楚的服务。
- 修改生成式适配文件时，同时更新来源说明和验证记录。

## 验证

- 检查 `git diff --check`。
- 搜索疑似密钥和本机绝对路径。
- 确认 JSON、TOML、YAML 示例可解析。
- 确认 README、审核文档和实际结构一致。
