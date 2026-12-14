---
title: "练习 2：使用 Copilot 智能体模式添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

应用的一次看似简单的更新通常需要修改多个文件并运行测试。作为开发者，流程可能包括定位所需文件、修改、运行测试、调试、发现遗漏的文件以及再次更新。

Copilot 智能体模式正是为此设计。智能体模式会在 IDE 中更自主地工作：探索现有项目结构，执行必要更新，运行测试，并自动修复发现的问题。

> [!NOTE]
> 虽然名称相近，智能体模式和云智能体面向两种不同体验。智能体模式在 IDE中执行任务，可快速反馈和交互；云智能体更像异步工作的团队成员，通过议题和拉取请求与你协作。

在本练习中，你将了解：

- Copilot 智能体模式如何探索项目、识别相关文件并协调修改；
- GitHub Copilot 智能体模式如何跨 UI和数据层实现新功能；
- 如何在合并到代码库前审查智能体生成的更改和测试。

## 场景

随着游戏数量增加，你希望允许用户按类别和发布者筛选。上一个练习已添加发布者辅助函数，现在可通过 Copilot 智能体模式完成剩余的数据层、UI和测试工作。

## 运行 Tailspin Toys 网站

在修改之前，先探索网站的现有功能。该网站是面向开发者主题的棋盘游戏众筹平台；它列出游戏并显示详情，是一个静态 HTML构建时渲染页面的单体 Astro应用。页面直接在 frontmatter中通过 Drizzle ORM查询本地 SQLite数据库，没有独立后端 API或客户端 UI框架。可复用的数据访问辅助函数位于 `src/lib/`，少量交互通过使用标准 DOM API的作用域限定 Astro `<script>`实现。

1. 返回 codespace，确认已回到上一个练习后的 `main` 分支。
2. 打开终端并创建筛选工作分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

3. 运行：

   ```bash
   npm run dev
   ```

4. 在终端中选择或打开 `http://localhost:4321`。使用 Codespace时，本地链接会重定向到私有的 `https://<codespace名称>-4321.app.github.dev/`。

## 使用 Copilot 棦查待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 在开始下面的练习前，返回 codespace，打开 Copilot Chat面板并选择 **New Chat**开始干净的对话。

初始实现已经可用，但需要增强功能。先通过 Copilot查看待办事项：

1. 在 Chat 智能体下拉列表中选择 **Agent**。智能体可自主规划并跨文件实现修改、运行终端命令和调用工具。

   ![Chat视图中的智能体选择器。](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本研讨会作者并不暗示偏好某个模型。研讨会使用 Claude Sonnet 4.5，因此将其作为示例模型。由于大型语言模型具有非确定性，实际建议可能与研讨会描述有所不同，这属于正常现象。

3. 发送以下提示词，让 Copilot列出并排序仓库待办事项：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue**运行列出议题的命令并审查结果。

## 审查指令文件

完成代码生成前，先审查提供项目上下文的指令文件。本练习会使用关于添加网站功能的 [UI指令][ui-instructions]。

1. 在 codespace中打开 `.github/instructions/ui.instructions.md`。
2. 注意其中的架构概述、组件设计、可测试性和无障碍性原则，以及指向 Astro、Tailwind CSS和 Drizzle 等具体指令文件的链接。

## 实现筛选功能

完整筛选功能至少需要更新：

- 数据层中的筛选逻辑（`src/lib/`）；
- 筛选行为测试；
- 游戏列表页面的筛选 UI。

Copilot 智能体模式可以执行这些任务：

1. 在当前对话中继续，或选择 **New Chat**。
2. 选择 **Add Context**、**Instructions**，并选择 **ui**指令文件。

   ![选择 UI指令文件示例](../../../_images/ex3-select-instructions-file.png)

3. 确认智能体下拉列表仍选择 **Agent**。
4. 确认模型仍为 **Claude Sonnet 4.5**。
5. 使用以下提示词要求 Copilot实现待办事项中的筛选功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 查看 Copilot定位数据层辅助函数、UI和测试并修改文件、运行测试的过程。

   ![Copilot探索项目文件。](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot可能会读取项目、修改文件并运行测试。工作过程中可能出现 **Keep**和 **Undo**按钮；完成后会对全部更改提供操作，无需在工作进行时逐项选择。

7. 当 Copilot提示运行测试时，选择 **Continue**。
8. 工作过程中可能会短暂暂停或看到测试失败，这是正常过程；Copilot会在代码生成和测试之间迭代，直到完成且不再检测到错误。
9. 审查生成的代码是否存在问题。
10. 返回运行中的浏览器，探索新功能。
11. 确认功能正常并审查代码后，在 Copilot Chat中选择 **Keep**。

## 总结与后续步骤

恭喜！本练习中，你已了解如何使用 GitHub Copilot 智能体模式为 Tailspin Toys 网站添加新功能。

现在，[使用 Playwright MCP服务器测试功能][next-lesson]并为其打开拉取请求。

## 资源

- [Copilot ask、edit 和 agent 模式：用途及适用场景][choose-mode]
- [VS Code 中的智能体模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
