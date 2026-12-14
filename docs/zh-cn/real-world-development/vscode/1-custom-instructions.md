---
title: "练习 1：自定义指令（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：智能体模式 →][next-lesson]

上下文对于使用生成式 AI至关重要。如果任务需要按特定方式完成，或者 Copilot应了解背景信息，就应确保相关上下文可被访问。[指令文件][instruction-files]是向 Copilot提供代码生成指导的主要方式。

在本练习中，你将：

- 探索存储库自定义指令和路径限定指令文件如何向 Copilot提供项目上下文、编码准则和文档标准；
- 在现有指令下生成用于筛选的第一个数据切片（发布者辅助函数）；
- 在 `.github/copilot-instructions.md`中添加新的存储库级标准；
- 再次运行相同提示词，并观察生成代码如何采用新标准；
- 将指令更新和筛选切片提交到 `main`，以便 Copilot在下一练习中使用更新后的指导。

> [!CAUTION]
> 生成的代码可能与你设置的某些标准有所差异。Copilot具有非确定性。本练习重点是观察更新指令后行为变化的趋势，而不是逐字匹配输出。

## 指令文件

### 场景

作为优秀的开发团队，Tailspin Toys为开发实践制定了一套准则和要求，包括：

- 数据层始终需要单元测试。
- UI应采用深色模式并具有现代感。
- 应通过 TSDoc文档注释将文档添加到代码中。
- 每个文件顶部应添加说明文件用途的注释块。

通过指令文件，你可以确保 Copilot掌握与这些实践一致的所需信息。

### 自定义指令

自定义指令用于向 Copilot提供上下文和偏好，以便更好地理解编码风格和需求。你可以指定首选编码约定、库以及希望包含的注释类型。指令可以作用于整个存储库，也可以作用于特定文件类型。

指令文件主要有两类：

- `.github/copilot-instructions.md`：为存储库的**每个**请求提供的单个指令文件，包含项目级信息，例如技术栈、项目概述、最佳实践和全局指导。
- `.github/instructions/*.instructions.md`：针对特定任务或文件类型提供指导，可用于 TypeScript 或 Astro 等语言，以及创建 UI组件或新增单元测试等任务。

> [!NOTE]
> 在 IDE中，指令文件仅用于 Copilot Chat中的代码生成，不用于代码补全或下一步编辑建议。
>
> Copilot Chat、Copilot CLI和 Copilot 云智能体都会在生成代码时使用存储库级指令以及带有 `applyTo` frontmatter的 `*.instructions.md`文件。
>
> 此外，Copilot还[支持使用其他标准的指令文件][custom-instructions-support]，包括 `AGENTS.md` 和 `CLAUDE.md`。

## 授构造分支

1. 返回上一个练习的 codespace。
2. 使用以下快捷键打开终端：<kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 在更新指令前使用 Copilot Chat

发送提示词并观察现有指令下 Copilot生成的内容；随后更新指令并重新发送相同提示词，观察差异。

1. 关闭上一个练习打开的编辑器标签页，以免 Copilot读取不必要的上下文。
2. 打开 `src/lib/publishers.ts`，让 Copilot知道辅助函数应放置的位置。
3. 在 Chat视图的智能体下拉列表中选择 **Agent**。

   ![Chat视图中的智能体选择器。](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示词：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot会探索项目并应用代码更新，通常会涉及辅助文件及其测试。
6. 所提议的辅助函数是一个类型化函数：以 `db`客户端作为第一个参数，并返回类型化的发布者数组；这是由 `.github/instructions/drizzle.instructions.md`中的数据层约定提供的（该文件适用于 `src/lib/*.ts`）。
7. 所提议的代码**缺少** TSDoc文档注释和文件级注释头。

## 添加新的存储库标准

在现有标准下方添加以下 Markdown内容，要求 Copilot添加文件注释头和 TSDoc文档注释：

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

保存 `copilot-instructions.md`。

## 再次运行提示词并观察变化

1. 返回 Copilot Chat并选择 **New Chat** 清除缓冲区。
2. 重新打开 `src/lib/publishers.ts`。
3. 发送与前面相同的提示词：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 所提议的文件现在应以注释块开头：

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 所提议的函数现在应包含类似 TSDoc注释：

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

## 提交指令并推送分支

1. 打开新终端窗口：
   <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）。
2. 确认指令更新和辅助函数更改已存在：

   ```bash
   git status
   ```

3. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   git push -u origin custom-instructions
   ```

## 总结与后续步骤

你已了解 Copilot如何读取指令文件，并在 VS Code中使用 Copilot Chat：

- 使用代码生成提示词并观察现有指令下的结果；
- 添加存储库级标准；
- 再次运行提示词并观察新标准如何影响提议代码；
- 提交指令更新和辅助函数基础，供下一练习使用。

接下来，在[智能体模式][next-lesson]中应用这些指令，让 Copilot跨代码库添加新功能。

## 资源

- [GitHub Copilot 自定义指令入门][instructions-best-practices]
- [编写更佳自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [个人自定义指令][personal-instructions]
- [Awesome Copilot 指令集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
