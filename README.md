# AI Agent Config

Claude Code、Codex、OpenCode 及后续 Agent 工具的统一配置源。

仓库只保存可公开同步的规则、Skills、适配模板和说明文档。认证令牌、Cookie、真实 MCP 密钥、OAuth 状态、浏览器资料及本机备份不得提交。

## 设计原则

1. 共同规则只有一个事实源：`rules/core.md`。
2. 通用 Skills 放在 `.agents/skills/`，平台专用能力放在对应适配目录。
3. 统一的是能力和使用边界，不强求不同工具使用同一种配置格式。
4. MCP 默认少量启用；项目专用服务不进入全局基线。
5. 任何全局安装、权限扩大、账号连接和外部写入都应先展示方案并获得确认。

## 目录

```text
.
├── .agents/skills/       # 通用 Agent Skills
├── adapters/             # Claude、Codex、OpenCode 平台适配
├── docs/                 # 审核与决策记录
├── mcp/                  # 不含密钥的 MCP 能力清单
├── rules/core.md         # 共同工作原则
├── scripts/              # 后续的验证与同步脚本
├── AGENTS.md             # Codex/OpenCode 仓库说明
└── CLAUDE.md             # Claude Code 仓库说明
```

## 当前基线

- 核心规则：Karpathy 风格的思考、简洁、精准修改和目标验证原则。
- 浏览器：开放式登录操作用 Browser Harness；确定性测试用 Playwright；浏览器调试用 Chrome DevTools。
- 文档：Context7 全局保留；DeepWiki 按需；Tavily 仅研究型项目启用。
- Skills：先保持精简，再按真实重复工作流增加领域 Skill。

## 远程仓库

`https://github.com/laoma2053/AI-Agent-Config.git`
