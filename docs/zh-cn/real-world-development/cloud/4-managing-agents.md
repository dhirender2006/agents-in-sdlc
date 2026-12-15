---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前两项练习中，你让 Copilot 云智能体执行了三个独立任务，用来改善用户体验并添加功能。云智能体虽然可以异步、自主地工作，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个任务控制中心，你可以查看所有有未关闭拉取请求（PR）的智能体任务，检查其执行的操作，甚至引导正在进行的会话。

本课将：

- 使用智能体页面监控云智能体任务。
- 在会话运行期间引导智能体添加新功能。

## 场景

将高对比度模式任务分配给智能体后，团队意识到也可以顺便添加浅色模式。由于智能体已经在更新网站样式并添加切换功能，将这项功能一起实现很合理。现在你要引导智能体同时添加浅色模式和高对比度模式。

## 查看 Copilot 云智能体任务

查看分配给 Copilot 云智能体的所有任务的当前状态。

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。应能看到你分配给 Copilot 的任务，包括：
   - 更新代码文档。
   - 生成用于修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，包括：
   - 从存储库检出代码。
   - 为 Copilot 创建工作环境。
   - 设置 MCP 服务器。
   - 完成已分配任务所需的其他步骤。

> [!NOTE]
> 具体显示的步骤会因 Copilot 当前的工作状态和执行方式而异。

4. 同时留意右侧的 PR 面板。你可以在这里查看 PR 和变更文件，以便进一步监控。

## 引导云智能体

现在你已查看正在进行的任务，可以要求 Copilot 在实现高对比度模式时也添加浅色模式。

1. 选择标题中提到添加高对比度模式的会话。确切标题会因 Copilot 使用的名称和当前工作状态而异。

    ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到 Copilot 完成设置并开始工作。此时你会看到类似下面的消息。
3. 在 **Copilot 工作期间引导活动会话** 对话框中，添加以下提示词：

    ```plaintext
    添加高对比度模式的同时，也添加浅色模式。还应提供一个开关，让用户选择所需的显示模式。
    ```

    ![智能体页面中的云智能体任务截图，其中突出显示了“Copilot 工作期间引导活动会话”对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示词。
5. 留意 Copilot 如何确认收到提示词，并将它加入工作流程。

## 等待 Copilot 完成工作

和之前一样，Copilot 会继续处理更新后的任务！它会先完成发送消息时正在执行的步骤，再将新请求加入工作流程。

这同样需要几分钟，期间可以暂停一下，回顾目前学到和探索的内容。

## 总结与后续步骤

本课介绍了 Copilot 智能体页面，这是监控和引导 GitHub Copilot 云智能体任务的中心位置。你可以通过这个任务控制中心跟踪所有正在进行和已完成的任务、审查智能体正在执行的工作，甚至重定向正在运行的任务，以调整范围或补充指导。

本课介绍了以下概念：

- 使用任务控制中心和智能体页面监控云智能体任务。
- 重定向正在运行的会话，以请求添加额外功能。

Copilot 正在完成无障碍功能。接下来，你将[迭代改进 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
