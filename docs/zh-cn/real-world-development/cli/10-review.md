---
title: "第 10 课：总结与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用自定义项及更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你已在连续的 Tailspin Toys 工作流中使用 GitHub Copilot CLI：

- 准备了 Codespace，安装 Copilot CLI，探索项目，并找到已预置的筛选议题。
- 添加星级评分，在转发浏览器中审查结果，并手动合并第一个拉取请求（PR）。
- 从筛选议题开始，在 Plan 模式中确定方案，在 Autopilot 模式中构建，在 Interactive 模式中审查。
- 使用自定义指令指导智能体，然后自定义现有的 `quality-checks` 技能，运行单元测试、代码检查和类型检查。
- 添加 Playwright 模型上下文协议（MCP）服务器，并在真实浏览器中探索筛选功能。
- 创建并选择质量保证（QA）自定义智能体，用于评估需求、覆盖范围、技能结果和浏览器证据。
- 审查完整的筛选更改，并授权 Agent Merge 合并筛选 PR。
- 探索了用于上下文、模型、共享和可选云委派的斜杠命令。

## 已交付的内容

研讨会包含两个 PR里程碑，每个里程碑都位于从已更新的 `main` 分支创建的独立分支上：

1. **星级评分：** 在游戏卡片上显示现有的 `starRating` 和明确的未评分状态。
2. **筛选与质量工作流：** 实现筛选，更新指令并将其应用于该功能，自定义 `quality-checks` 报告，创建 QA 配置，并包含相关测试。

从规划筛选到打开 PR，你始终使用相同的对话和分支。为简化研讨会，这些工作合并到一个 PR中。

## 不同类型的验证

你通过自动化测试、自行检查浏览器以及 Copilot通过 MCP进行的浏览器探索等多种方式检查代码。`quality-checks`技能运行单元测试、代码检查和类型检查，并按照新格式报告结果。QA将这些结果与需求和测试覆盖率审查结合起来，然后再审查 PR。

新增测试应弥补真正的缺口；无需新增测试且能够通过 QA运行也可能是正确结果。授权合并前，请审查代码和证据，并在更改后刷新受影响的证据。

## 最佳实践

提供给 Copilot的上下文和工具会影响其工作。本研讨会中，你更新了指令、自定义了技能、创建了 QA配置，并配置了 MCP服务器。请在不同对话中复用这些自定义项，并根据团队需求调整它们。指令设定标准，技能描述可重复执行的任务，自定义智能体定义专家角色，MCP服务器连接外部工具。审查实际更改和工具结果，而不只依赖智能体摘要。

让**模式和模型**匹配任务。使用 **Plan** 在构建前思考方案，使用 **Interactive** 对重点更改保持参与，使用 **Autopilot**处理范围明确的任务。常规编辑选择速度更快的模型，复杂工作选择能力更强的模型。

上下文与基础设施同等重要。清楚说明要构建的内容、原因以及实现方式，会显著改变输出。

## 更多探索内容

你已经掌握了核心工作流。以下是值得继续了解的其他 CLI功能：

- `/review`：请代码审查智能体分析更改。
- `/rubber-duck`：讨论问题并获得另一种视角。
- `/fleet`：编排独立子任务并并行运行。
- `/worktree`：隔离独立任务。
- `/delegate`：将任务发送给 Copilot 云智能体。

## 后续步骤

熟练使用任何工具的最佳方式就是持续使用！可将其用于生产代码、业余项目或你多年心心念念但尚未动手的小应用。与团队分享学习成果，也向团队学习；当然，也可以继续探索文档。

如果你希望继续从终端扩展 Tailspin Toys，请学习可选的 [Foundry Backer Concierge 系列][foundry]。若要比较其他环境，请探索 [VS Code研讨会][vscode]、[GitHub Copilot app研讨会][app]或 [Copilot 云智能体研讨会][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
