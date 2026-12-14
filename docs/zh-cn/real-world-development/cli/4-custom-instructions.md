---
title: "第 4 课：使用自定义指令指导 Copilot"
description: "探索存储库指令，添加文档标准，并将其应用于筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI时，上下文至关重要。如果任务必须按特定方式完成，就应让 Copilot能够获取相应指导。[指令文件][instruction-files]不仅说明希望生成什么代码，还说明代码应如何组织。现在筛选功能已经构建，你将探索 Copilot使用的指令、添加文档标准，并将标准应用于代码。

在本课中，你将：

- 了解存储库指令和路径限定指令文件如何传递给智能体；
- 更新指令文件以确保遵循编码标准；
- 查看指令文件对代码的影响。

## 场景

作为优秀的开发团队，Tailspin Toys制定了开发实践指南和要求，包括：

- 注释应解释意图和非显而易见的决策，而不是复述代码；
- `db/`和 `src/lib/`中的导出函数应使用 TSDoc/JSDoc说明用途、参数和返回值，并在适用时包含可注入的 `db`参数；
- 可复用 Astro组件应记录 `Props`契约，并在相关代码更改时更新注释；
- 应保留现有格式和代码检查指导。

通过指令文件，你可以确保 Copilot掌握与上述实践一致的所需信息。

## 指令文件

自定义指令用于向 Copilot提供上下文和偏好，以便其更好地理解编码风格和需求。你可以指定首选编码约定、库以及希望包含的注释类型。指令可以作用于整个存储库，也可以作用于特定文件类型以提供任务级上下文。

指令文件主要有两类：

- `.github/copilot-instructions.md`：为存储库的**每个**请求提供的单个指令文件，应包含适用于大多数请求的项目级信息；
- `.github/instructions/*.instructions.md`：针对特定语言、文件类型或任务提供指导。

> [!NOTE]
> 其他指令格式及其支持情况因环境而异。依赖特定格式前，请查阅[自定义指令支持参考][custom-instructions-support]。

## 探索项目中的自定义指令

starter 项目已包含一组指令文件。先探索现有内容，再进行修改并观察影响。

1. 返回 Codespace。
2. 在 Codespaces编辑器中打开 `.github/copilot-instructions.md`（不要在终端中打开）。
3. 查看项目简介及编码指导。此存储库中的所有 Copilot交互都会应用这些指令。
4. 打开 `.github/instructions`文件夹并浏览其中的文件；其中包括 Astro、Drizzle数据层、测试等指令。
5. 打开 `.github/instructions/unit-tests.instructions.md`，注意顶部的 `applyTo`字段；它是一个 glob模式，用于确定指令适用于哪些文件。
6. 打开 `.github/instructions/drizzle.instructions.md`并查看指向其他指令和现有项目文件的链接。通过这种方式，可将大型指令拆分为较小且可复用的文件，并指向 Copilot应遵循的示例。

## 更新指令以符合团队要求

现有文件只是良好的起点，但仍存在缺口。修改核心 `copilot-instructions.md`文件，确保新生成的 TypeScript包含 TSDoc注释。

1. 在 `.github/copilot-instructions.md`中找到标题为 **Code formatting guidance**的章节，位置大约在第 35行。
2. 将以下内容添加为最后一个项目：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存。

## 使用更新后的指导

Copilot CLI会在对话开始时加载存储库指令。保存更新后的指令后，退出并恢复筛选对话，让 Copilot在保留功能上下文的同时使用新指导。

1. 如果筛选对话仍在运行，输入 `/exit`关闭它。Copilot CLI会自动保存对话。
2. 在位于 `game-filters-cli`分支上的存储库根目录恢复保存的对话：

   ```bash
   copilot --resume
   ```

   如果出现提示，请选择筛选对话，并确认已检出 `game-filters-cli`分支。
3. 请 Copilot应用更新后的指导：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff`并逐个读取已修改的 TypeScript文件。注意新生成的 TSDoc注释，并确认这些注释准确解释了代码。

## 总结与后续步骤

你已了解 Copilot CLI如何从指令文件获取上下文，并把新标准应用于功能：

- 探索了存储库指令和路径限定指令文件如何传递给智能体；
- 更新了指令文件以确保遵循编码标准；
- 查看了指令文件对代码的影响。

接下来， [自定义并运行可复用的 quality-checks技能][next-lesson]，使代码检查和测试始终以一致方式运行。

## 资源

- [为 Copilot CLI添加自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [Awesome Copilot 指令集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
