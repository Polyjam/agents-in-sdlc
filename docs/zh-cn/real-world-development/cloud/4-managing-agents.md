---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前几节练习中，你让 Copilot cloud agent 执行了三项独立任务，以改善用户体验并添加功能。Cloud agent 虽然可以异步自主工作，但监控任务仍然很重要。

你可以使用多种工具管理分配给 cloud agent 的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个任务控制中心，可以查看所有拥有未关闭拉取请求 (PR) 的智能体任务、探索已执行的操作，还可以引导正在进行的会话。

本课将介绍如何：

- 浏览智能体页面，监控 cloud agent 任务。
- 引导正在进行的会话，要求添加其他功能。

## 场景

将高对比度模式任务分配给智能体后，团队意识到也可以添加浅色模式。既然已经在修改网站样式和添加切换功能，加入此功能也很合理。你将引导智能体同时添加浅色和高对比度模式。

## 查看 Copilot cloud agent 任务

查看当前分配给 Copilot cloud agent 的所有任务状态。

1. 打开 [Copilot agents 页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。应能看到已分配给 Copilot 的任务，例如：
   - 更新代码文档。
   - 生成用于修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，例如：
   - 从存储库检出代码。
   - 为 Copilot 创建工作环境。
   - 设置 MCP 服务器。
   - 执行完成任务所需的其他步骤。

> [!NOTE]
> 显示的具体步骤会因 Copilot 当前工作状态和采用的方法而异。

4. 同时查看右侧显示的 PR 面板，以监控 PR 和已更改文件。

## 引导 cloud agent

现在你已了解当前任务，可以要求 Copilot 在实现高对比度模式的同时添加浅色模式。

1. 选择与添加高对比度模式有关的会话。具体标题会因 Copilot 使用的名称和当前工作状态而异。

   ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它完成设置并开始工作。此时会显示类似下方的消息。
3. 在 **Steer active session while Copilot is working** 对话框中添加以下提示词：

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![智能体页面中的 cloud agent 任务截图，其中突出显示了“Steer active session while Copilot is working”对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示词。
5. 注意 Copilot 如何确认收到提示词并将其纳入工作流程。

## 让 Copilot 继续工作

和之前一样，Copilot 会继续处理更新后的任务！它会在完成当前步骤后，将新请求纳入工作流程。

这和之前一样需要几分钟，可以利用这段时间回顾已学内容。

## 总结与后续步骤

本课探索了 Copilot agents 页面，这是监控和引导 GitHub Copilot cloud agent 任务的中心位置。通过此任务控制中心，你可以跟踪正在进行和已完成的任务、审查正在执行的工作，以及调整进行中任务的范围或提供额外指导。

本课探索了以下概念：

- 使用任务控制中心和智能体页面监控 cloud agent 任务。
- 引导正在进行的会话，以请求其他功能。

Copilot 正在完成无障碍功能。接下来，[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot agents 页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
