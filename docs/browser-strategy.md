# Browser automation strategy

更新时间：2026-08-15

## 结论

Browser Harness 和 Playwright 解决不同问题，不做一刀切替换。

| 任务 | 默认能力 |
| --- | --- |
| 公共网页、文档、API | 内建联网、HTTP 获取或 Context7 |
| 登录状态、开放式后台操作、页面变化后的自适应流程 | Browser Harness |
| E2E、回归、CI、可重复脚本 | Playwright CLI / Playwright Test |
| 控制台、网络、性能、DOM 调试 | Chrome DevTools |

## 部署策略

1. Claude Code 先试运行 Browser Harness，同时保留 Playwright。
2. Codex Desktop 优先使用已有 Browser、Chrome 和 Computer Use，不立即重复安装。
3. 试运行通过后，可停用全局 Playwright MCP，但保留 Playwright CLI/Test。
4. OpenCode、OpenClaw 安装后再根据其内建浏览器能力适配。

## Browser Harness 试运行验收

- 能连接本机 Chrome，且录制保持关闭。
- 能在用户确认后使用现有登录会话完成导航、表单和上传任务。
- 页面元素或流程轻微变化后仍能恢复。
- 不对密码、MFA、支付、生产删除等敏感步骤自动确认。
- 与 Playwright 相比，没有明显增加失败率或不可控操作。

## 安全边界

- 本机 Chrome 的 Cookie 和登录状态属于敏感能力。
- 默认关闭截图与动作录制。
- 需要隔离、并发或高风险站点时使用独立浏览器资料或云浏览器。
- Agent 生成的 helper 和站点 Skill 必须作为代码审查，不能自动并入共同 Skills。

## 参考

- Browser Harness：https://github.com/browser-use/browser-harness
- Playwright MCP：https://github.com/microsoft/playwright-mcp
