---
title: "第 2 课：添加星级评分——快速成果"
description: "使用 Copilot CLI 修改游戏卡片，在转发浏览器中审查，并通过第一个拉取请求合并。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

既然已安装 Copilot CLI并尝试过一次对话，就可以开始对项目做第一个更改了。先保持范围较小：游戏数据已有星级评分，但首页的游戏卡片尚未显示。你将请智能体展示评分、审查更改，并通过第一个拉取请求合并。

在本课中，你将：

- 在功能分支上开始一次专注的 Copilot对话。
- 请智能体对项目进行小幅更改。
- 使用 `/diff`审查更改。
- 运行应用并在转发浏览器中确认更改。
- 创建并合并第一个拉取请求。

## 场景

Tailspin Toys中的每款游戏都可以有星级评分，该评分已显示在游戏详情页上。但首页的游戏卡片只显示标题、类别、发布者和描述。作为热身练习，你将让智能体在每张卡片上显示现有评分；这是一个小而独立的更改，非常适合首次会话。

## 对话的组成

**对话**是你与 Copilot CLI协作处理任务的地方。与 Copilot app不同，普通 CLI对话使用终端当前检出的存储库和 Git分支，不会创建专用 worktree。保存的对话可让你稍后继续同一讨论，而文件和分支仍是磁盘上的普通 Git状态。

一次对话中主要会看到：

- 你的提示词和智能体的响应；
- 智能体探索和编辑文件时的工具活动；
- 可通过 `/diff`检查的更改。

## 开始对话并请求更改

1. 返回 Codespace。
2. 如果终端尚未打开，按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
3. 如果 Copilot尚未运行，执行：

   ```bash
   copilot --yolo
   ```

4. 使用 `/new`命令并按 <kbd>Enter</kbd>开始新会话。
5. 使用以下提示词请求更改：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot会探索项目、定位用于显示游戏详情的文件，并创建所需代码。你已使用 Copilot CLI添加了一个新功能！

## 审查差异

合并前应审查所有 AI生成的更改，即使更改很小。

1. 输入 `/diff`并检查每个已修改的文件。
2. 确认卡片在评分存在时显示数字，在 `starRating`为 `null`时显示 `No rating yet`。
3. 确认测试覆盖两种状态。
4. 查看 Copilot运行的检查结果，并请它修复失败项。
5. 审查完成后，按 <kbd>Esc</kbd>退出差异界面。

> [!NOTE]
> 与其他生成式 AI工具一样，Copilot具有概率性而非确定性，因此实际代码可能有所不同。应审查行为，而不是期望精确到某一种实现。

## 检查更改

只读取代码并假设它正常工作是不够的。让 Copilot启动网站，就可以在 Codespaces转发的浏览器中检查更新后的用户界面（UI）。

1. 请 Copilot启动应用：

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces报告端口 `4321`可用时，选择 **Open in Browser**。
3. 确认游戏卡片显示满分为五分的评分。
4. 返回 Copilot并请它停止已启动的服务器：

   ```plaintext
   Stop the development server you started.
   ```

## 创建并合并第一个拉取请求

功能已创建，现在可以创建拉取请求（PR）并将新代码合并到项目。

1. 请默认智能体提交更改：

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. 输入 `/pr create`。Copilot CLI会在创建 PR时推送现有提交，并显示 PR URL。
3. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），选择 Copilot CLI显示的 URL打开 PR。
4. 审查已修改文件和检查。
5. 准备就绪后，选择 **Merge pull request**，然后确认合并。
6. 返回 Codespace并使用 `/exit`退出 Copilot CLI。
7. 更新本地 `main`：

   ```bash
   git checkout main
   git pull
   ```

## 总结与后续步骤

恭喜！你已使用 GitHub Copilot CLI交付第一个更改：

- 在功能分支上开始专注的 Copilot对话；
- 指导智能体对游戏卡片进行小幅修改；
- 使用 `/diff`审查更改；
- 在转发浏览器中运行应用并确认星级评分；
- 创建并合并第一个拉取请求。

接下来，将[从筛选议题开始并使用 Plan 和 Autopilot 模式][next-lesson]构建更大型的功能。

## 资源

- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
