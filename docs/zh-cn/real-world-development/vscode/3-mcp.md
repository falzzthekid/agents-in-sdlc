---
title: "练习 3：使用 Playwright MCP服务器测试功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：智能体模式][previous-lesson] · [下一课：自定义智能体 →][next-lesson]

你已经通过智能体模式构建了筛选功能。打开拉取请求前，应在浏览器中确认功能确实有效。无需亲自逐项操作，可连接 **Playwright MCP服务器**，让 Copilot使用真实浏览器测试功能，然后发布分支并打开 PR。

在本练习中，你将：

- 了解模型上下文协议（MCP）及 MCP服务器如何为 Copilot扩展工具；
- 将 Playwright MCP服务器添加到工作区；
- 要求 Copilot使用该服务器在浏览器中手动测试筛选功能；
- 发布分支并为筛选工作打开拉取请求。

## 什么是模型上下文协议（MCP）？

当智能体能够访问编辑器之外的资源时，其能力会显著增强。模型上下文协议（MCP）是一种让 Copilot与外部工具和服务通信的标准。

![智能体模式内部工作原理以及其与上下文、大语言模型和工具交互的示意图，包括 MCP服务器和 VS Code扩展提供的工具](../../../_images/ex1-mcp-diagram.png)

[模型上下文协议（MCP）](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/)让 AI智能体能够与外部工具和服务通信。通过 MCP，智能体可实时访问最新信息并代表你执行操作。

MCP服务器作为 AI智能体与外部工具之间的桥梁，负责管理通信。可用的 MCP服务器包括：

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**：访问用于管理 GitHub存储库的 API，创建存储库、更新存储库以及管理议题和拉取请求。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**：使用 Playwright提供浏览器自动化能力，导航网页、填写表单并选择按钮。

GitHub还提供 [MCP注册表](https://github.com/mcp)以帮助发现和贡献生态系统。

> [!CAUTION]
> 对 MCP服务器应像对待项目中的其他依赖项一样审慎。使用前应检查源代码、验证发布者并考虑安全影响。只使用可信服务器，并谨慎授予敏感资源或操作权限。

## 审查 MCP配置

`.vscode/mcp.json`配置了此 VS Code工作区可用的 MCP服务器。

1. 在 codespace中打开 `.vscode/mcp.json`。
2. 应能看到已经配置的 `github`服务器：

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

此 `github`条目随项目模板提供，因此 Copilot能够读取上个练习中的待办事项。它使用[远程 GitHub MCP服务器][remote-github-mcp-server]，无需本地安装；Copilot第一次使用其工具时，VS Code通过 HTTP连接并提示你进行 GitHub身份验证。

## 添加 Playwright MCP服务器

在 `.vscode/mcp.json`中添加第二个服务器：

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    },
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--headless"]
    }
  }
}
```

与远程 `github`服务器不同，`playwright`是**本地**服务器：VS Code通过运行 `npx @playwright/mcp@latest`启动它。`--headless`参数要求 Playwright在无可见窗口模式下运行，因此适用于 codespace。

> [!NOTE]
> Tailspin Toys项目已经使用 Playwright进行端到端测试，所需浏览器通常已安装。如果 Copilot报告缺少浏览器，请让它运行 `npx playwright install chromium`后重试。

## 启动并信任服务器

VS Code按需启动 MCP服务器：第一次需要服务器工具时，VS Code会启动并请求确认信任。

1. 在 `.vscode/mcp.json`中选择 `playwright`条目上方的 **Start**，并确认配置正确。
2. 如果 VS Code询问是否信任服务器，请审查配置并选择信任，以便服务器启动。

## 测试筛选功能

将 Playwright MCP服务器连接到正在运行的应用后，让 Copilot在真实浏览器中运行筛选验收检查：

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot会启动浏览器并逐步执行，然后报告发现的内容。将摘要与议题验收标准对照；发现问题时，可发送后续问题或让智能体修复代码。

## 发布分支并创建拉取请求

确认功能正常后，即可发布 `filtering-vscode`分支并打开 PR：

1. 在 codespace中打开 **Source Control**面板并审查 Copilot所做更改。
2. 选择 **+**暂存更改。
3. 使用 **Sparkle**按钮生成提交消息。
4. 选择 **Publish**将分支推送到存储库。
5. 在 Copilot Chat中选择 **New Chat**并确保选择了 **Agent**。
6. 发送提示词：

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

首次使用 GitHub工具时可能需要身份验证。审查并允许操作后，打开 Copilot生成的 PR链接，但暂时不要合并。

## 总结与后续步骤

恭喜！本练习中你已了解 MCP、添加 Playwright服务器、使用真实浏览器测试筛选功能，并打开了 PR。

接下来，[创建自定义智能体][next-lesson]来简化无障碍访问审查等专业任务。

## 资源

- [Playwright MCP服务器][playwright-mcp-server]
- [GitHub MCP服务器][github-mcp-server]
- [VS Code中的 MCP服务器配置][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp-server]: https://github.com/github/github-mcp-server
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
