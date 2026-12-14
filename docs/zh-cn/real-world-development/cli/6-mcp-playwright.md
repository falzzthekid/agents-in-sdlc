---
title: "第 6 课：使用 Playwright MCP验证功能"
description: "在 Copilot CLI中检查或配置 Playwright MCP，并使用它在浏览器中探索筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

编写代码只是工作的一部分，还需要处理数据、外部服务，并为 Copilot提供额外自动化能力。这正是 MCP服务器发挥作用的地方。MCP服务器让 Copilot能够使用 CLI内置功能之外的工具和服务。

在本课中，你将：

- 了解模型上下文协议（MCP）以及 Copilot CLI如何使用它；
- 如尚未配置，则添加 Playwright MCP服务器；
- 请智能体驱动浏览器并探索筛选功能。

## 场景

单元测试和端到端测试很重要，但验证 UI更新必须实际与 UI交互。你希望 Copilot像用户一样使用正在开发的网站，以进一步自动化更改验证并提高对更新行为的信心。

## 什么是模型上下文协议（MCP）？

[模型上下文协议（MCP）][mcp-blog-post]让 AI智能体能够与外部工具和服务通信。通过 MCP，智能体可以实时通信、获取最新信息并代表你执行操作。

这些工具和资源通过 MCP服务器访问；MCP服务器充当 AI智能体与外部工具和服务之间的桥梁。每个 MCP服务器代表智能体可访问的一组工具和资源。

常用 MCP服务器包括：

- **[GitHub MCP Server][github-mcp]**：提供管理 GitHub存储库、议题和拉取请求的 API。
- **[Playwright MCP Server][playwright-mcp-server]**：使用 Playwright提供浏览器自动化能力。

GitHub提供 [MCP注册表][mcp-registry]，以改善生态系统中的可发现性和贡献。

> [!CAUTION]
> 应像对待项目中的其他依赖项一样审慎使用 MCP服务器。使用前应审查源代码、验证发布者并考虑安全影响。

## 添加 Playwright MCP服务器

如果 Playwright MCP服务器尚未可用，请添加它，以便 Copilot像用户一样与网站交互。

> [!NOTE]
> 如果 Copilot CLI已配置 Playwright MCP，可跳过以下设置步骤并继续下一节。

1. 返回 Codespace。
2. 在 Copilot CLI中输入以下命令打开添加 MCP服务器对话框：

   ```plaintext
   /mcp add
   ```

3. 名称输入 `playwright`，然后按 <kbd>Tab</kbd>。
4. 按 <kbd>Enter</kbd>确认服务器类型为 **STDIO**，再按 <kbd>Tab</kbd>。
5. 在 **Command**对话框中粘贴：

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. 按 <kbd>Control</kbd>+<kbd>S</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>S</kbd>（Windows/Linux）保存。
7. 按 <kbd>Esc</kbd>退出 MCP对话框。

## 请 Copilot通过 Playwright探索功能

此前你已手动确认功能行为符合预期。现在使用 Copilot中的 Playwright MCP服务器执行相同验证：

1. 发送以下提示词：

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> 通常无需明确要求 Copilot使用 MCP服务器，但直接说明使用的工具仍有助于指引方向、获得更一致的结果并节省令牌。

2.观看 Copilot列出它在浏览器中执行的步骤。
3.阅读报告并确认功能行为符合预期。

Copilot会启动服务器、使用 Playwright与网站交互、停止服务器并提供报告。

## 总结与后续步骤

恭喜，你已通过 Copilot CLI使用 Playwright MCP在真实浏览器中探索功能！

接下来，[创建 QA自定义智能体][next-lesson]，将技能和浏览器工具整合为专门角色。

## 资源

- [Playwright MCP服务器][playwright-mcp-server]
- [向 Copilot CLI添加 MCP服务器][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
