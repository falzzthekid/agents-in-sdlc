---
title: "练习 0：先决条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 Copilot云智能体练习前，需要准备好环境。你将创建自己的 Tailspin Toys存储库副本，并启动可用于编辑指令文件和审查云智能体工作成果的 [codespace][codespaces]。

## 设置实验室存储库

根据[模板][template-repository]创建代码所用存储库副本。新实例包含实验所需文件，在练习过程中会使用它。

1. 在新的浏览器窗口中导航到 [Tailspin Toys模板][tailspin-template]。
2. 在存储库页面选择 **Use this template**，然后选择 **Create a new repository**。

   ![Use this template按钮](../../../_images/ex0-use-template.png)

3. 如果研讨会由 GitHub或 Microsoft主办，请按照导师提供的说明操作。否则，可在具有 GitHub Copilot访问权限的组织中创建存储库。

   ![输入存储库模板设置](../../../_images/ex0-repository-settings.png)

4. 记录创建的存储库路径（**organization-or-user-name/repository-name**），后续练习会用到。

## 创建 codespace

接下来使用 codespace完成练习。

[GitHub Codespaces][codespaces] 是一种云端开发环境，可直接在浏览器中编写、运行和调试代码，并提供支持多种编程语言、扩展和工具的完整 IDE。

1. 导航到新创建的存储库。
2. 选择绿色的 **Code**按钮。
3. 选择 **Codespaces**选项卡，然后选择 **+**创建新的 Codespace。

   ![选择 Code按钮](../../../_images/ex0-code-button.png)
   ![创建新的 codespace](../../../_images/ex0-create-codespace.png)

Codespace创建通常需要几分钟。在此期间，可探索 GitHub Copilot的其他功能。

> [!CAUTION]
> 后续练习会继续使用此 codespace。暂时请将其保留在浏览器标签页中。

> [!NOTE]
> 本研讨会设计为在 codespace 或本地 [dev container][dev-containers]中运行。两者都能确保环境具备顺利完成的先决条件。若希望本地运行，请打开克隆的存储库，并在提示时在 VS Code中选择 **Reopen in Container**。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## 总结

恭喜，你已创建实验室存储库副本，并开始创建后续用于与 Copilot云智能体协作的 codespace。

## 下一步

继续学习[练习 1：自定义指令][next-lesson]，了解云智能体将遵循的上下文。

## 资源

- [GitHub Codespaces 概览][codespaces]
- [根据模板创建存储库][template-repository]
- [Codespaces 入门][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
