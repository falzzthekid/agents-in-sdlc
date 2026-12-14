---
title: "练习 2：GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

许多组织都面临技术债务，包括未解决的安全问题、需要更新的遗留代码，以及因时间不足而长期搁置在待办事项中的功能请求。GitHub Copilot云智能体可在自主模式下更新代码和添加功能，完成后生成供开发者审查的草稿 PR。

本课将了解：

- 自定义代码生成环境；
- 安全执行操作；
- 明确界定议题范围的重要性；
- 将议题分配给 Copilot。

## 场景

Tailspin Toys希望处理技术债务：最初承包商留下的代码缺少文档。团队希望为应用中所有导出的函数添加 TSDoc注释。

设计团队还希望在游戏详情页显示相关游戏，以帮助用户继续浏览。该功能可先用于 UX验收测试，不要求立即完成精致实现。

这两项任务都适合分配给云智能体异步执行。

## 使用云智能体

[GitHub Copilot 云智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)可以在后台工作，也可以像人类开发者一样被分配任务。分配后，智能体会创建草稿 PR、建立环境并开始工作。可以在任务进行中或完成后查看会话；准备审查时，它会在 PR中通知你。

范围必须清晰。即使看似简单的操作，在深入后也可能包含复杂性，[分配任务时应注意范围][cloud-agent-best-practices]。

在分配任务前，先只读查看存储库已有的指令文件：

- `.github/copilot-instructions.md`
- `.github/instructions/unit-tests.instructions.md`

## 配置开发环境

云智能体使用 [GitHub Actions][github-actions]作为工作环境。可创建 `.github/workflows/copilot-setup-steps.yml`工作流，在智能体开始工作前安装所需工具和依赖项。

示例工作流可执行：

- 检出代码；
- 配置 Node.js并启用 npm缓存；
- 使用 `npm ci`安装依赖；
- 安装 Chromium版 Playwright浏览器；
- 使用 `npm run db:setup`迁移并填充 SQLite数据库。

工作流应保持最低权限，并将工作流调度触发器设置为 `workflow_dispatch`，以便从仓库的 **Actions**选项卡手动测试。

## 分配文档议题

1. 在新标签页打开存储库。
2. 选择 **Issues**和 **New issue**。
3. 选择 **Blank issue**。
4. 标题设为 `Code lacks documentation`。
5. 描述设为：

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

6. 创建议题，并在右侧选择 **Assign to Copilot**。
7. 在工作进行时，可通过议题或 PR查看智能体会话。

## 添加相关游戏功能

为设计团队创建另一个议题：

**Title**

```text
Show related games on the game details page
```

**Description**

```markdown
We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

- Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
- Show a "Related games" section on the game details page that uses the helper
- Handle the case where a game has no related games
- There should be unit tests created for the new helper
- Before creating the PR, ensure all tests pass
```

创建议题并分配给 Copilot。云智能体可在后台工作，完成后再审查其草稿 PR。

## 总结与后续步骤

本课介绍了云智能体的异步工作方式，以及如何通过明确的议题范围和自定义指令处理技术债务和新功能。下一课将创建并使用自定义智能体。

## 资源

- [GitHub Copilot 云智能体文档][copilot-agents]
- [将议题分配给 Copilot][assign-issue]
- [云智能体环境最佳实践][cloud-agent-best-practices]
- [GitHub Actions][github-actions]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
