---
title: "练习 1：自定义指令（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot 云智能体 →][next-lesson]

使用生成式 AI时，上下文至关重要。如果任务必须按特定方式完成，或 Copilot需要了解背景信息，就应确保上下文可被访问。[指令文件][instruction-files]正是提供这些指导的方式。

在本练习中，你将：

- 了解存储库自定义指令和路径限定指令文件如何向 Copilot提供项目上下文、编码准则和文档标准；
- 在 `.github/copilot-instructions.md`中添加新的存储库级标准。

> [!NOTE]
> 与 VS Code和 CLI不同，本练习不会运行“修改前/修改后”提示词。云智能体通过 GitHub议题异步工作，实时并排展示影响更加困难；稍后审查云智能体打开的拉取请求时，会看到指令文件的影响。

## 指令文件

Tailspin Toys的开发实践包括：

- 数据层始终需要单元测试。
- UI应采用深色模式并具有现代感。
- 应通过 TSDoc文档注释将文档添加到代码中。
- 每个文件顶部应添加说明用途的注释块。

指令文件可以确保 Copilot了解这些实践。

自定义指令分为：

- `.github/copilot-instructions.md`：每次存储库请求都会向 Copilot提供的文件，可包含项目概述、技术栈、最佳实践和全局编码标准。
- `.github/instructions/*.instructions.md`：用于特定任务或文件类型，可设置 `applyTo` frontmatter来限定适用范围，例如 UI组件、单元测试或数据层。

> [!NOTE]
> Copilot Chat、Copilot CLI和 Copilot云智能体会在生成代码时使用存储库级指令和带有 `applyTo` frontmatter的指令文件。

## 探索项目中的自定义指令

1. 打开 `.github/copilot-instructions.md`。
2. 查看项目简介以及 **Agent notes**、**Code standards**、**Scripts**和 **Repository Structure**等章节。
3. 打开 `.github/instructions`并浏览 Astro、Drizzle、测试等指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`，注意顶端的 `applyTo`字段；例如 `**/*.test.ts`表示适用于所有符合该模式的 TypeScript测试文件。
5. 打开 `.github/instructions/drizzle.instructions.md`并查看底部指向其他指令和项目文件的链接，以了解大型指令如何拆分为可复用文件。

> [!NOTE]
> `copilot-instructions.md`中的 **Code formatting requirements**记录了项目编码标准，但尚未要求在代码中使用文档注释。下一步会补充此规则。

## 添加新的存储库标准

在 `.github/copilot-instructions.md`中创建分支并更新：

```bash
git checkout -b custom-instructions-cloud
```

在现有标准下方添加：

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

保存文件，然后提交并推送：

```bash
git add .github/copilot-instructions.md
git commit -m "Add doc comment and file-header standards to copilot instructions"
git push -u origin custom-instructions-cloud
```

在 GitHub上打开从 `custom-instructions-cloud`到 `main`的拉取请求并合并。分配议题时，云智能体将读取 `main`上的这些指令。

> [!TIP]
> 如果研讨会允许直接操作 `main`，可跳过分支并直接提交。

## 总结与后续步骤

你已了解指令文件如何向 Copilot提供上下文，并添加了要求 TSDoc注释和文件注释头的存储库级标准。后续云智能体生成的拉取请求中可看到该标准的效果。

下一课会将第一个议题分配给 Copilot云智能体。

## 资源

- [GitHub Copilot自定义指令][instruction-files]
- [创建自定义指令最佳实践][instructions-best-practices]
- [编写更佳自定义指令的 5 个技巧][copilot-instructions-five-tips]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
