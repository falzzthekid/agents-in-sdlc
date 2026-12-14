---
title: "第 8 课：创建并合并功能 PR"
description: "一并审查筛选、指令、技能更新、QA配置和测试，然后创建 PR并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

筛选实现、指令更新、技能更新、质量保证（QA）配置和测试都保存在同一个分支上。现在可以一起审查并打开拉取请求。星级评分 PR由你亲自合并；这次你将让 **Agent Merge**管理合并生命周期。

> [!NOTE]
> 通常应将功能、指令更新、技能更新和 QA智能体拆分到多个 PR中。为简化研讨会，本课将完整筛选和质量工作流保留在同一个对话和分支中，并全部放入此 PR。

在本课中，你将：

- 了解 Agent Merge及其如何自动化合并生命周期；
- 棡查完整功能更改和验证证据；
- 创建筛选 PR；
- 审查完成后启用 Agent Merge，并确认 PR已合并。

## 场景

在筛选工作流中，你使用 Copilot规划、实现并验证了功能。Tailspin Toys希望自动化剩余 PR工作，同时把合并授权保留在开发者手中。

## 了解 Agent Merge

**Agent Merge**会自动处理 PR的后续合并工作。启用后，Copilot会处理阻碍合并的问题，例如修复失败的持续集成（CI）检查、响应审查评论以及必要时变基，然后在存储库允许时启用 GitHub自动合并。

此前你亲自选择 **Merge pull request**；Agent Merge可承担此职责。启用前应审查工作并确认它已准备就绪。

## 使用 Agent Merge管理 PR

1. 返回 Codespace。
2. 输入 `/agent`打开智能体对话框。
3. 在选项列表中选择 **Default**，再按 <kbd>Enter</kbd>。
4. 使用 `/pr create`创建新 PR。
5. 使用 `/pr agentmerge`激活 Agent Merge。
6. Copilot会监控 PR上的持续集成过程。所有检查成功后，它会执行合并。
7. 确认看到类似以下内容的 Copilot消息：“PR #14 was squash-merged successfully。”

> [!IMPORTANT]
> Agent Merge不会绕过必需审批、分支保护、合并队列、存储库设置或权限。如果被阻止，请阅读报告原因，并在存储库允许时手动完成已审查的合并。

## 总结与后续步骤

你已自动化开发流程中的若干环节，包括生成代码、测试和验证代码，以及拉取请求流程：

- 了解 Agent Merge及其合并生命周期自动化；
- 检查了完整功能更改和验证证据；
- 创建了筛选 PR；
- 审查后启用 Agent Merge并确认 PR已合并。

接下来，[探索更多实用的 Copilot CLI斜杠命令][next-lesson]，用于上下文、模型、共享和可选云委派。

## 资源

- [使用 Copilot CLI管理拉取请求][manage-prs]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
