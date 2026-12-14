---
title: "练习 4：自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

[自定义智能体][custom-agents-concept]是一种为开发工作流中的特定任务或领域量身定制的专用 AI助手。通过在存储库的 `.github/agents`文件夹中定义 Markdown文件，可以向 Copilot提供重点指令、最佳实践、编码模式和领域知识。团队可将专业经验编写为可复用智能体，例如遵守 [WCAG][wcag]的无障碍智能体、遵循安全编码实践的安全智能体或维护一致测试模式的测试智能体。

自定义智能体由项目 `.github/agents`中的 Markdown文件或 `~/.copilot/agents`中的全局文件定义。每个文件都有至少包含 `name`和 `description`的 YAML frontmatter，后接定义智能体行为、专业领域和指令的 Markdown提示词。

### 自定义智能体与智能体技能

自定义智能体与[智能体技能][agent-skills-concept]存在逻辑重叠：两者主要通过 Markdown文件定义，并告诉 AI如何执行操作。最清晰的区分是：**自定义智能体是执行者**，**技能是工具**。

在本实验中，无障碍自定义智能体会根据无障碍准则审查并更新网站，并可调用拉取请求工作流技能或运行测试的技能。

> [!NOTE]
> 编写自定义智能体没有唯一“正确”方式。与其他 AI实践一样，应通过测试和迭代找到适合环境与场景的方法。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## 场景

Tailspin Toys致力于让所有用户都能使用其众筹平台，不论视觉能力或偏好如何。近期反馈表明，部分用户因文字与背景颜色对比不足而难以阅读当前深色主题。为解决此问题，设计团队要求实现可开关的高对比度模式。

本练习中，你将：

- 审查现有的无障碍自定义智能体；
- 在 Copilot Chat中使用无障碍智能体实现高对比度模式。

## 审查无障碍自定义智能体

存储库已为你创建无障碍自定义智能体。先审查其内容，以了解它如何指导 Copilot。

1. 在 codespace中切换到基于 `main`的全新分支：

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. 打开 `.github/agents/accessibility.md`。
3. 注意包含 `name`和 `description`字段的 YAML frontmatter。

> [!CAUTION]
> 自定义智能体的 frontmatter必须包含 `name`和 `description`。

4. 审查后续章节，包括无障碍网站生成代码时的核心职责、最佳实践、HTML/CSS/JavaScript示例，以及常见陷阱和错误。

## 在 Copilot Chat中使用自定义智能体

VS Code会在 Copilot Chat底部的智能体下拉列表中显示 `.github/agents`中定义的所有自定义智能体。选择智能体后，可让当前聊天会话遵循该智能体的指令和工具。

1. 确认 Chat中选择了 **Agent**。
2. 在聊天视图底部选择智能体下拉列表（默认显示 **default**）。
3. 从可用智能体中选择 **Accessibility agent**。
4. 向无障碍智能体发送提示词：

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot Chat会开始探索代码库、提出更改并编辑项目文件。
6. 编辑发生时，**Files changed**指示器会更新，以便查看智能体修改的工作集。

> [!NOTE]
> 此过程可能需要几分钟。Copilot会真实修改存储库，包括编辑 Astro组件、CSS及相关测试。

下一课会审查并引导此进行中的工作。

## 总结与后续步骤

本课介绍了 GitHub Copilot中的[自定义智能体][custom-agents]：针对特定任务和领域量身定制的专用 AI助手。通过自定义智能体，可以将团队经验和标准编写为可复用指导。

接下来，[监控并引导智能体工作][next-lesson]，审查实时更改，并在同一会话中添加浅色模式切换。

## 资源

- [关于自定义智能体][custom-agents]
- [在 IDE中创建自定义智能体][creating-custom-agents-ide]
- [Awesome Copilot中的自定义智能体][awesome-copilot-agents]

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
