---
title: "练习 5：迭代 GitHub Copilot的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

在本实验中，你已让 GitHub Copilot处理文档、相关游戏功能以及高对比度和浅色模式等无障碍功能。下面审查代码更改，并在必要时向 Copilot提供反馈以改进结果。

## 审查工作

> [!NOTE]
> 审查 Copilot生成的 PR时，即使使用了生成式 AI，仍应遵循常规软件设计和 DevOps流程，并审查代码和建议。

## 安全性与云智能体

由于云智能体异步且无监督地执行任务，系统会应用若干安全约束：

- Copilot仅对存储库具有读取权限，对代码分支具有写入权限；
- 云智能体运行于 GitHub Actions的独立临时环境中；
- 运行 GitHub Actions工作流前需要人工批准；
- 默认限制对外部资源的访问，包括 MCP服务器。

## 审查生成的文档

1. 返回存储库并打开 **Pull Requests**。
2. 打开标题类似于 **Add missing documentation**的 PR。
3. 在 **Files changed**选项卡审查更改，查找 TSDoc注释、TypeScript约定和文件注释头。
4. 如果工作流等待批准，选择 **Approve and run workflows**。
5. 等待项目检查完成并确认结果。

## 请求 Copilot修改

可以在拉取请求的对话区或代码行内评论中标记 Copilot，就像标记团队成员一样。智能体会启动新会话处理反馈。例如，可以请求：

- 在每个代码文件顶部添加注释头；
- 为 TypeScript和 Astro文件添加 TSDoc文档注释；
- 创建说明 Astro应用结构的 README。

添加评论并标记 **@copilot**，可在 **View Session**中观察智能体更新，完成后审查新提交的差异。满意后可将草稿 PR转为可审查状态并合并到 `main`。

## 审查相关游戏功能

1. 打开为“在游戏详情页显示相关游戏”议题生成的 PR。
2. 在 **Files changed**中审查实现和测试。
3. 必要时批准工作流并等待检查通过。
4. 可选择切换到 Copilot创建的分支，并在 codespace中运行应用进行手动测试：

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

如果需要调整实现，可继续通过 PR评论请求更新。

## 审查无障碍功能

审查无障碍自定义智能体实现的高对比度模式和浅色模式：

1. 打开标题类似于 **Add high contrast mode to website**的 PR。
2. 检查切换 UI、本地存储持久化、CSS或样式更改，以及 ARIA属性和键盘导航等无障碍属性。
3. 必要时批准工作流并等待检查通过。
4. 可切换到该分支并在浏览器中测试高对比度及浅色模式切换，确认其跨页面重新加载仍能保存。

发现无障碍问题时，可在评论中标记 **@copilot**请求更新。

## 可选练习：持续委派

向存储库提交更多议题并分配给 Copilot，例如：

- 在游戏详情页添加支持者兴趣表单；
- 为游戏列表实现分页；
- 在数据访问辅助函数中添加输入验证和错误处理。

## 总结

你已完成云智能体研讨会，练习了：

- 检查自定义指令及其对云智能体输出的影响；
- 分配议题并观察智能体建立环境、规划和异步执行；
- 创建并使用无障碍自定义智能体；
- 在智能体页面中监控并引导会话；
- 审查并迭代云智能体 PR。

## 回顾与后续步骤

若希望继续探索，可尝试其他研讨会：

- 🖥️ **[VS Code研讨会](../../vscode/)**：直接在 IDE中探索 Copilot Chat智能体模式和 MCP集成。
- 💻 **[CLI研讨会](../../cli/)**：从终端交付两个经过审查的更改。

在自己的存储库中，可尝试：

- 分配重构或测试覆盖率议题；
- 创建另一个领域的自定义智能体；
- 为不同技术栈配置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot智能体][copilot-agents]
- [将议题分配给 Copilot][assign-issue]
- [云智能体防火墙配置][agent-firewall]

[previous-lesson]: ../4-managing-agents/
[github-copilot]: https://github.com/features/copilot
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
