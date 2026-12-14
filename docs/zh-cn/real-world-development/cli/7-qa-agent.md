---
title: "第 7 课：创建并使用 QA智能体"
description: "创建结合议题需求、quality-checks技能和 Playwright MCP的 QA自定义智能体。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已使用 `quality-checks`技能运行自动检查，并使用 Playwright MCP在浏览器中观察筛选体验。现在将这些能力整合到具有明确 QA流程的自定义智能体中。

在本课中，你将：

- 了解自定义智能体如何配合指令、技能和 MCP工具工作；
- 创建并检查可复用的质量保证配置；
- 选择 QA智能体，并对照筛选议题审查其发现。

## 场景

Tailspin Toys希望在打开拉取请求（PR）前，一致地审查需求、代码质量、自动检查、测试覆盖率和浏览器行为。自定义智能体可协调此 QA流程并提供可复用报告。

## 什么是自定义智能体？

自定义智能体是通过 Markdown配置文件定义的 Copilot专用版本。配置文件描述智能体的用途、指令和可用工具。本研讨会将在 `.github/agents/qa.agent.md`中定义 QA角色，并在 Copilot CLI中选择它。

这些自定义项用途不同：

- 存储库指令描述团队标准；
- `quality-checks`技能封装可重复检查；
- Playwright MCP提供浏览器工具；
- QA配置告诉 Copilot如何使用这些能力评估需求并报告发现。

## 创建 QA配置

打开功能 PR前，请 Copilot创建可复用的 QA配置；该配置应定义 QA执行的检查及其边界。

1. 返回 Codespace并确认筛选对话处于 Interactive模式。
2. 请默认智能体创建：

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## 检查配置

使用新智能体前，应审查其配置，确认 Copilot已经捕获预期的 QA工作流和边界。

1. 输入 `/diff`并打开 `.github/agents/qa.agent.md`。
2. 阅读 frontmatter：`description`是必需字段；`name`可选，但添加后可提供清晰的显示名称。
3. 阅读配置指令，确认 QA从需求开始、遵循存储库指令、运行 `quality-checks`技能并使用 Playwright MCP。
4. 确认 QA会报告支持证据、修改实现代码前先询问，并且不会提交更改或打开拉取请求。
5. 如果生成的配置遗漏职责或边界，请让默认智能体在继续前进行修订。

## 针对议题运行 QA

创建配置后，Copilot CLI会加载项目智能体。恢复相同筛选对话，再选择 QA，使其可使用上下文中的议题和规划决策。

1. 使用提示词启用智能体：

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 如果刚创建智能体后尚未出现在可用列表中，请不必担心，上述命令仍可激活它。

2. 请 QA智能体审查功能：

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA智能体开始工作。
4. 工作完成后阅读其报告。

## 总结与后续步骤

本课向工作流添加了可复用的专家角色：

- 了解了自定义智能体如何配合指令、技能和 MCP工具；
- 创建并检查了可复用的质量保证配置；
- 选择 QA智能体并对照筛选议题审查其发现。

现在实现、技能更新、QA配置、测试和验证报告都已准备好。接下来，[将它们合并到功能 PR并使用 Agent Merge][next-lesson]。

## 资源

- [为 Copilot CLI创建自定义智能体][create-agents]
- [自定义智能体配置][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
