---
title: "练习 0：先决条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 VS Code练习前，需要准备好环境：创建 Tailspin Toys 存储库副本、启动可工作的 [codespace][codespaces]，并确认 GitHub Copilot Chat 在编辑器中可用。

## 设置实验室存储库

要创建用于编写代码的存储库副本，请根据[模板][template-repository]创建实例。新实例包含实验所需的全部文件，在完成练习时会用到它。

1. 在新的浏览器窗口中，导航到 [Tailspin Toys 模板][tailspin-template]。
2. 在实验室存储库页面选择 **Use this template** 按钮，然后选择 **Create a new repository**，创建自己的副本。

   ![Use this template 按钮](../../../_images/ex0-use-template.png)

3. 如果你正在参加由 GitHub 或 Microsoft 主办的研讨会，请按照导师提供的说明操作。否则，可在能够使用 GitHub Copilot 的组织中创建新存储库。

   ![输入存储库模板设置](../../../_images/ex0-repository-settings.png)

4. 记录所创建的存储库路径（**组织名或用户名/存储库名**），后续练习会用到它。

> [!NOTE]
> **待办事项已准备好**
>
> 根据模板创建存储库时，GitHub会自动创建议题待办事项。整个研讨会都将围绕这些议题开展，无需自行创建。

## 创建 codespace

接下来使用 codespace完成实验练习。

[GitHub Codespaces][codespaces] 是一种云端开发环境，可直接在浏览器中编写、运行和调试代码，并提供支持多种编程语言、扩展和工具的完整 IDE。

1. 导航到新创建的存储库。
2. 选择绿色的 **Code** 按钮。

   ![选择 Code 按钮](../../../_images/ex0-code-button.png)

3. 选择 **Codespaces**选项卡，再选择 **+** 按钮创建新的 Codespace。

   ![创建新的 codespace](../../../_images/ex0-create-codespace.png)

Codespace的创建可能需要几分钟；虽然比手动安装全部服务快得多，但你可以利用这段时间探索 GitHub Copilot的其他功能。

> [!CAUTION]
> 后续练习会继续使用此 codespace。暂时请将其保留在浏览器标签页中。

> [!NOTE]
> 本研讨会设计为在 codespace 或本地 [dev container][dev-containers]中运行。两者都能确保环境具备顺利完成练习所需的先决条件。如果希望在本地运行，请打开克隆的存储库，在提示时在 VS Code 中选择 **Reopen in Container**；VS Code会构建与 codespace相同的开发容器。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## 使用 GitHub Copilot Chat 和智能体模式

要使用 GitHub Copilot Chat 智能体模式，需要在 IDE 中安装 GitHub Copilot Chat扩展；使用 GitHub Codespace时通常已预装该扩展。

> [!TIP]
> 如果尚未安装 GitHub Copilot Chat扩展，可从 [Visual Studio Code Marketplace][copilot-chat-extension]安装。也可打开 VS Code中的扩展视图，搜索 **GitHub Copilot Chat**，然后选择 **Install**。

安装扩展后，可能需要使用 GitHub账户进行身份验证才能启用它。

1. 返回 codespace。
2. 如果编辑器右侧没有 Copilot Chat，选择 codespace顶部的 **Copilot Chat**图标。
3. 在 Copilot Chat窗口中输入类似“Hello world”的消息，然后按 Enter。此操作应会激活 Copilot Chat。
4. 如果尚未通过身份验证，系统会提示登录 GitHub账户，请按照说明完成身份验证。

   ![Copilot Chat 身份验证提示示例](../../../_images/ex1-copilot-authentication.png)

5. 身份验证后，应会看到 Copilot Chat窗口。

## 总结

恭喜，你已创建实验室存储库副本！你也已开始创建 codespace，后续编写代码时会使用它。

## 下一步

让 Copilot 开始工作。继续学习[练习 1：自定义指令][next-lesson]，在其中向 Copilot介绍项目的约定。

## 资源

- [GitHub Codespaces 概览][codespaces]
- [根据模板创建存储库][template-repository]
- [Codespaces 入门][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
