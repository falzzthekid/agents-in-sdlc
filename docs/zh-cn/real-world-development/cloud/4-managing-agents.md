---
title: "练习 4：监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几个练习中，你让 Copilot云智能体处理了多个与改善用户体验和新增功能相关的任务。云智能体虽然能异步自主运行，监控其任务仍然很重要。

GitHub上有[智能体页面][agents-page]等工具，可在任务控制中心查看所有具有开放拉取请求的智能体任务、查看执行过程，并引导进行中的会话。

本课中，你将：

- 在智能体页面监控云智能体任务；
- 引导进行中的会话以请求附加功能。

## 场景

分配智能体创建高对比度模式后，团队希望同时添加浅色模式。由于工作正在更新网站样式并添加切换功能，将浅色模式纳入同一任务更合适。你需要引导智能体同时实现浅色模式。

## 查看 Copilot云智能体任务

1. 导航到 [Copilot智能体页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表，应能看到你分配的任务，例如：
   - 更新代码文档；
   - 为修改游戏生成 API；
   - 为网站添加高对比度模式。
3. 选择一个运行中的任务，审查 Copilot执行的步骤；这些步骤可能包括检出代码、创建环境、设置 MCP服务器或完成任务。

> [!NOTE]
> 精确步骤会因智能体工作状态和采用的方法而有所不同。

4. 查看右侧的拉取请求面板，以监控 PR和已修改文件。

## 引导云智能体

现在请智能体在实现高对比度模式的同时添加浅色模式。

1. 选择与添加高对比度模式有关的会话；具体标题会因 Copilot使用的名称和当前状态而异。

   ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 等待几分钟，直至会话显示已完成设置并开始工作。
3. 在 **Steer active session while Copilot is working**对话框中输入：

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![智能体页面上的任务引导对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd>发送提示词。
5. Copilot会确认并将请求纳入当前工作流程。

## 让 Copilot继续工作

Copilot会在更新后的任务上继续工作，并将新请求合并到其流程中。由于此过程可能需要几分钟，可以利用时间回顾已学习和探索的内容。

## 总结与后续步骤

本课介绍了 Copilot智能体页面——监控和引导 Copilot云智能体任务的中央控制台。你可以跟踪活动和已完成任务、审查工作，并引导进行中的任务调整范围或提供额外指导。

下一课将迭代 Copilot创建的拉取请求。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
