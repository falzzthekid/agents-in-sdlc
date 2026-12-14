---
title: "练习 5：监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义智能体][previous-lesson] |
|:--|

当你在智能体模式中使用 GitHub Copilot时，它会自主探索代码库、提出修改、编辑文件并运行命令。由于工作直接发生在本机，Copilot Chat可以实时显示每次工具调用和文件编辑。你可以逐项审查差异、接受或拒绝修改，并通过后续提示词调整工作。

本练习中，你将：

- 实时监控无障碍智能体的工作；
- 审查并接受提议的文件编辑；
- 在会话进行中引导智能体添加与高对比度并列的浅色模式切换。

## 场景

你在[练习 4][previous-lesson]中使用的无障碍自定义智能体正在实现高对比度模式。工作进行时，设计团队又提出了额外需求：希望为默认主题过暗的用户提供浅色模式切换。无需从头开始新对话，可继续引导现有会话扩展工作。

## 监控 Copilot进度

Copilot Chat会显示智能体的每一步：读取哪些文件、运行哪些命令以及提议哪些编辑。

1. 返回练习 4使用的 Copilot Chat视图。
2. 智能体工作时，滚动聊天内容查看工具调用和文件编辑。
3. 智能体提议文件编辑时，差异会内联显示：
   - 选择 **Keep**接受更改。
   - 选择 **Undo**撤销更改，让智能体重新尝试。
4. 可打开顶部的 **Files changed**指示器查看本次会话修改的完整工作集。

> [!NOTE]
> 如果工具调用要求权限（例如运行终端命令），智能体会暂停并显示 **Allow**提示。请只批准你认为安全的命令。

5. 等待智能体完成高对比度模式实现，并查看总结所做更改的最终消息。

## 引导智能体添加浅色模式

高对比度模式已实现后，你可继续同一对话添加浅色模式切换。由于仍在同一聊天会话中，智能体会保留先前上下文，包括访问过的组件、使用的样式方式和已设置的本地存储模式。

1. 在 Copilot Chat输入框中发送：

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. 智能体将继续工作，探索已做更改并提议浅色模式的新增内容。
3. 按审查高对比度模式的方式逐项审查每个新编辑，并使用 **Keep**或 **Undo**。
4. 如果智能体朝不希望的方向发展，例如重构切换 UI，可使用输入框旁的 **Stop**按钮停止，并发送澄清性后续提示。

## 审查工作集

提交前快速检查智能体修改的全部内容：

1. 在 VS Code中打开 **Source Control**视图。
2. 审查更改文件的完整列表，应看到 Astro组件、样式和相关测试的更新。
3. 打开若干更改文件并检查差异，确认其中体现了自定义智能体的无障碍模式：ARIA属性、键盘导航、语义化 HTML以及本地存储持久化。
4. 满意后，从 Source Control面板暂存并提交更改，将在[下一课][next-lesson]发布。

## 总结与后续步骤

你已使用 Copilot Chat智能体模式监控并引导进行中的会话，逐项审查文件编辑、接受或拒绝更改，并发送后续提示扩展工作且不丢失上下文。

本课你练习了：

- 实时监控智能体工作；
- 单独接受或拒绝文件编辑；
- 在会话进行中发送后续提示进行引导。

在[下一课][next-lesson]中，你将把无障碍工作发布为拉取请求，并审查本地自定义智能体在研讨会中产生的更改。

## 资源

- [VS Code中的 Copilot Chat][copilot-chat-vscode]
- [使用智能体模式][agent-mode]

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
