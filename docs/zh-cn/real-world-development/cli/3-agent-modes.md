---
title: "第 3 课：智能体模式——Plan 和 Autopilot"
description: "使用 Plan 确定方案，用 Autopilot 根据议题实现筛选，并在 Interactive 模式中审查结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

我们先向项目添加了一个小功能，但较大的更改需要更完善的流程。GitHub Copilot CLI遵循组织现有工作流，可以确保按正确方式构建所需内容。本课是若干典型智能体驱动开发流程课程中的第一课：先使用议题生成新功能，再确保代码有效、功能符合预期，最终成功合并到项目。

> [!NOTE]
> 在整个功能工作流中，你将使用同一个对话和分支。通常不同文件类型会使用不同分支或 PR，但本研讨会为了聚焦核心概念采用了一种简化方式。

本课中，你将：

- 从 GitHub议题开始新的 Copilot对话；
- 在 Plan模式中明确需求；
- 使用 Autopilot模式实现新功能；
- 审查代码；
- 在转发浏览器中手动验证功能。

继续此功能时，你会更新存储库指令、自定义现有的 `quality-checks`技能、添加 MCP验证、创建 QA智能体并打开功能 PR。

## 场景

Tailspin Toys的目录正在扩展，访客需要按类别和发布者筛选游戏。待办事项议题描述了该功能，但组合类别筛选等细节在编码前需要达成一致。你将使用 Plan模式确定这些决策，再使用 Autopilot执行范围明确的实现。

## 后台流程

把 AI编码智能体引入开发流程不会改变软件开发的基本方法，反而会使这些方法更加重要。大多数开发者遵循如下流程：

1. 从描述待办事项的议题开始；
2. 制定构建计划；
3. 构建并审查代码；
4. 运行测试验证代码；
5. 手动验证新功能；
6. 创建拉取请求（PR）；
7. 代码审查通过且持续集成流程成功后合并代码。

> [!NOTE]
> 确切流程会因团队和组织而异，但通常都是上述流程的变体。

遵循这一标准流程，可确保 AI生成的代码满足既定需求，并与手写代码经历相同的检查过程。

## 对话模式

**对话模式**控制智能体的自主程度。按 <kbd>Shift</kbd>+<kbd>Tab</kbd>循环切换模式：

- **Interactive**：你与智能体协作，智能体会提出更改，并在继续前等待输入。
- **Plan**：智能体先制定计划，不允许编辑项目文件。
- **Autopilot**：智能体自主工作，包括编写代码、运行测试并迭代直至任务完成。

先进入 Plan模式，审查计划，再使用 Autopilot实现。

## 从议题开始

开始筛选工作前，返回 Codespace并确保存储库和终端已就绪。

1. 返回 Codespace；若已停止，继续前先重启。
2. 确认星级评分 PR已合并。
3. 如果终端未打开，按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
4. 更新 `main`并创建筛选分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按 <kbd>Tab</kbd>两次打开 **Issues**选项卡。
7. 按 <kbd>A</kbd>显示所有议题。
8. 使用方向键选择标题为 **Allow users to filter games by category and publisher**的议题。
9. 按 <kbd>C</kbd>将议题添加到提示词并返回 **Session**选项卡。

提示词现在会以 `#7`（或相近编号）开头。`#`可将 GitHub议题或拉取请求（PR）带入上下文。

## 规划筛选功能

规划让你可以在移交 Copilot前确定功能实现方式或任务方案；对于复杂事项，先用一点时间规划通常是明智的做法。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>切换到 Plan模式，并确认提示词下方的模式指示器显示 **Plan**。
2. 在已添加的议题引用后输入：

   ```plaintext
   Create a plan for implementing this feature.
   ```

3. Copilot会探索项目并确定最佳方案。
4. 过程中，Copilot可能询问筛选能力应如何工作；请根据偏好回答，这里没有唯一正确答案。
5. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
6. 上下滚动并审查计划。
7. 如果某部分不符合决策，请要求 Copilot修改。

## 批准 Autopilot

计划已编写并审查完成，现在可以实现。让 Copilot使用 Autopilot工作。

1. 选择 **Accept plan and build on autopilot (recommended)**或已安装版本中标注相近的选项。
2. 确认提示词下方的模式指示器显示 **Autopilot**。
3. Copilot会按照既定计划迭代、生成代码并运行测试。

> [!NOTE]
> 批准可能立即开始实现，因此应先审查计划。如果 Copilot报告缺少依赖项或端口冲突，请先解决环境问题，再确认检查已完成。

## 审查并验证实现

代码生成后，应像审查其他代码一样审查它，再合并。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>进入 Interactive模式，并确认指示器不再显示 **Plan**或 **Autopilot**。
2. 输入 `/diff`并检查筛选实现和测试。
3. 将结果与议题以及规划时做出的决策对照。
4. 审查完成后按 <kbd>Esc</kbd>退出差异视图。
5. 审查项目检查的输出，并请 Copilot解决任何失败。

## 探索新功能

代码看起来没问题，但能否运行？像之前一样启动应用，并通过 Codespaces转发端口打开网站。

1. 请 Copilot启动应用：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces报告端口 `4321`可用时，选择 **Open in Browser**。
3. 测试类别筛选、发布者筛选以及规划中确定的组合。
4. 确认重置和无结果行为符合议题和决策。
5. 返回 Codespace并请 Copilot停止已启动的开发服务器。

## 总结与后续步骤

本课使用不同对话模式构建并审查了一个功能：

- 从 GitHub议题开始新的 Copilot对话；
- 在 Plan模式中明确需求；
- 使用 Autopilot模式实现新功能；
- 审查代码；
- 在转发浏览器中手动验证功能。

接下来，通过[使用自定义指令][next-lesson]深入了解代码生成如何遵循文档化的实践。

## 资源

- [GitHub Copilot CLI中的 Autopilot][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
