---
slug: zh-cn/real-world-development/cloud
title: "GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot 云智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)**让 GitHub Copilot在云端异步工作。你在 GitHub上分配工作，云智能体会在后台领取任务、探索存储库、修改代码并打开拉取请求，使你可以继续处理其他事务。

在这些练习中，你会添加云智能体遵循的自定义指令，然后分配 GitHub议题并让智能体实现工作。你将审查并使用自定义智能体塑造其方法，在智能体仪表板中监控和引导会话，并通过审查拉取请求和迭代结果来结束研讨会。

## 练习

| 练习 | 主题 | 描述 |
|----------|-------|-------------|
| [0. 先决条件][ex0] | 设置 | 创建存储库和 codespace |
| [1. 自定义指令][ex1] | 上下文 | 添加云智能体遵循的自定义指令 |
| [2. 云智能体][ex2] | 异步智能体 | 将议题分配给 Copilot 云智能体 |
| [3. 自定义智能体][ex3] | 专用智能体 | 审查并使用自定义智能体 |
| [4. 管理智能体][ex4] | 监控 | 监控并引导智能体会话 |
| [5. 迭代][ex5] | 审查 | 审查 PR、迭代 Copilot的工作并确定后续步骤 |

## 先决条件

参加研讨会前，请确保具备：

- [ ] 已启用 GitHub Copilot的 GitHub账户，以及有效的 **Copilot Student、Pro、Pro+、Business 或 Enterprise**计划
- [ ] 已为账户或组织启用 Copilot 云智能体

> [!TIP]
> 没有付费计划？已验证的学生可通过 [GitHub Education][callout-student-plan-education]免费获取 GitHub Copilot。**Copilot Student**计划包含本研讨会使用的智能体、MCP、代码审查和 Copilot CLI功能，因此可以完成全部练习。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> 云智能体适用于 **Copilot Student、Pro、Pro+、Business 和 Enterprise**，仅 Copilot Free不支持。对于 Copilot Business 或 Enterprise，组织管理员必须启用该功能。

> [!NOTE]
> 本研讨会不涵盖 MCP。若要了解如何在 Copilot中使用 MCP服务器，请参阅 [CLI研讨会](../cli/)或 [VS Code研讨会](../vscode/)。

## 开始

**[从练习 0：先决条件开始 →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
