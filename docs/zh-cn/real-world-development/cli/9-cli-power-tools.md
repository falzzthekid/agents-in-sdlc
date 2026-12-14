---
title: "第 9 课：GitHub Copilot CLI 中的斜杠命令"
description: "探索用于管理上下文、选择模型、共享会话以及可选云委派的斜杠命令。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

和许多优秀的 CLI 工具一样，GitHub Copilot CLI 提供了多种斜杠命令来实现交互。这些命令可用于高级功能、后台信息和附加配置。你此前已经使用过 `/diff`、`/mcp`、`/skills`、`/agent` 和 `/pr` 等命令，下面继续了解其他实用命令。

在本课中，你将：

- 使用 `/context` 和 `/compact` 了解 Copilot 如何管理对话上下文。
- 使用 `/model` 浏览可用模型。
- 了解 `/share` 如何导出或共享会话。
- 探索用于并行工作、worktree 和委派给云智能体的可选命令。

## 场景

你已经完成了核心 CLI 工作流。现在了解其他能力：上下文管理、切换模型、共享会话，以及可选的[委派给 Copilot 云智能体][about-cloud-agent]。

## 探索 Copilot CLI 上下文

处理较大或较复杂的任务时，可能会达到模型的最大上下文窗口。Copilot CLI 会在需要时自动压缩对话，你也可以使用斜杠命令自行检查或压缩上下文。

1. 返回 Codespace；若尚未打开 Copilot CLI，请在存储库根目录启动它。
2. 输入：

   ```plaintext
   /context
   ```

3. 注意模型、当前令牌使用情况，以及上下文在系统指令、工具、消息和剩余空间中的划分。
4. 压缩对话：

   ```plaintext
   /compact
   ```

5. 再次输入 `/context` 并比较结果。如果对话本来就很小，变化可能不明显。

> [!NOTE]
> 上下文窗口填满时，Copilot CLI 会自动压缩上下文。希望自行决定压缩时机时可使用 `/compact`。切换到无关任务并希望重新开始时，可使用 `/clear` 或 `/new`。

## 选择模型

不同模型具有不同优势，不同开发者也可能有自己的偏好。Copilot CLI 可列出并选择你要使用的模型。

1. 输入：

   ```plaintext
   /model
   ```

2. 浏览可用模型和使用信息。
3. 保留当前模型、选择另一个模型，或按 <kbd>Esc</kbd> 关闭列表。

## 共享会话

团队协作和共享学习成果可以帮助每个人更好地使用 AI 工具。`/share` 可以将会话导出为 Markdown 或 HTML 文件、创建可共享链接，或发布 GitHub gist。

1. 输入 `/help`，查看当前已安装版本提供的 `/share`选项。
2. 如果希望共享此会话，请选择合适的目标，例如使用 `/share file` 导出为本地 Markdown 文件。
3. 将导出的内容发送给他人或发布之前，请先审查其中的提示词、响应和项目细节。

发布链接或 gist 是可选操作；不要共享团队无意公开的存储库或对话内容。

## 可选：扩展并行或委派

核心研讨会已经完成。Copilot CLI还提供适用于大型任务的命令：

- `/fleet` 可在子智能体间划分独立子任务并并行运行。
- `/worktree` 可为独立任务创建隔离的 Git worktree。
- `/delegate` 可将任务发送给异步工作的 Copilot 云智能体，后者可能会打开拉取请求。

这些命令是可选的，因为它们可能创建额外的 worktree 或远程工作。尝试之前，请先开启一个全新且范围明确的任务，并通过常规工作流审查结果。如果希望深入了解异步智能体工作，请继续学习[云智能体研讨会][cloud-workshop]。

## 总结与后续步骤

通过斜杠命令，你可以配置 Copilot CLI、共享会话并查看后台状态。本课中你：

- 使用了 `/context` 和 `/compact` 来了解 Copilot 如何管理对话上下文。
- 使用了 `/model` 来浏览可用模型。
- 了解了 `/share` 如何导出或共享会话。
- 探索了用于并行工作、worktree 和委派给云智能体的可选命令。

Copilot CLI还有更多斜杠命令可供探索！现在继续[回顾所学内容][next-lesson]并了解后续学习方向。

## 资源

- [Copilot CLI 命令参考][cli-reference]
- [Copilot CLI 上下文管理][context-management]
- [关于 Copilot 云智能体][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
