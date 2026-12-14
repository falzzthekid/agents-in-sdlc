---
title: "练习 3：自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

[自定义智能体][custom-agents-concept]是为特定任务或领域量身定制的专用 AI助手。通过在存储库 `.github/agents`中的 Markdown文件定义智能体，可以向 Copilot提供重点指令、最佳实践、编码模式和领域知识。

每个自定义智能体文件都应具有至少包含 `name`和 `description`的 YAML frontmatter，后接定义行为、专业领域和指令的 Markdown提示词。

> [!NOTE]
> 编写自定义智能体没有唯一正确方式。应在实际环境中测试并迭代。

## 场景

Tailspin Toys致力于无障碍访问。近期反馈指出，部分用户因文字与背景对比度不足而难以阅读深色主题。设计团队要求实现可切换的高对比度模式。

由于无障碍访问至关重要，你将使用自定义智能体生成实现。

## 审查无障碍自定义智能体

存储库已提供无障碍自定义智能体：

1. 返回 codespace并打开 `.github/agents/accessibility.md`。
2. 查看前置 YAML中的 `name`和 `description`。

> [!CAUTION]
> 自定义智能体的 frontmatter必须包含 `name`和 `description`。

3. 审查智能体的核心职责、无障碍最佳实践、HTML/CSS/JavaScript示例以及常见陷阱。

## 创建并分配议题

1. 在存储库中选择 **Issues**和 **New issue**。
2. 创建标题为 `Add high contrast mode to website`的空白议题。
3. 描述为：

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

4. 创建议题后，在右侧选择 **Assign to Copilot**。
5. 在自定义智能体列表中选择 **Accessibility agent**。
6. 选择 **Assign**；Copilot会在后台处理任务。

## 总结与后续步骤

本课介绍了可以将团队专业知识和标准编写为可复用指导的[自定义智能体][custom-agents]。下一课将监控并引导智能体会话。

## 资源

- [关于自定义智能体][custom-agents]
- [为组织准备自定义智能体][org-custom-agents]
- [为企业准备自定义智能体][enterprise-custom-agents]

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
