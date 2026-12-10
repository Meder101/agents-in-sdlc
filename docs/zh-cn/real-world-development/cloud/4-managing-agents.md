---
title: "练习 4 - 监视和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前两节练习中，你要求 Copilot cloud agent 执行了三项改进用户体验和添加功能的任务。Cloud agent 虽然会异步自主工作，但监视这些任务仍然很重要。

你可以使用多种工具管理分配给 cloud agent 的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个任务控制中心，可以查看所有拥有未关闭拉取请求 (PR) 的智能体任务，了解已执行的操作，并为进行中的会话补充指导。

本课将介绍如何：

- 使用智能体页面监视 cloud agent 任务。
- 引导进行中的会话，请求添加其他功能。

## 场景

将任务分配给智能体以实现高对比度模式后，团队意识到也可以同时添加浅色模式。由于智能体已经在更新网站样式并实现切换功能，顺便添加浅色模式十分合理。现在需要引导智能体，让它同时实现高对比度和浅色模式。

## 查看 Copilot cloud agent 任务

查看分配给 Copilot cloud agent 的所有任务的当前状态：

1. 打开 [Copilot agents 页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。应能看到你分配的任务，包括：
   - 为代码库补充文档。
   - 生成用于修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，例如：
   - 从存储库检出代码。
   - 创建 Copilot 的工作环境。
   - 设置 MCP 服务器。
   - 执行完成任务所需的各项操作。

> [!NOTE]
> 显示的具体步骤会根据 Copilot 的工作进度和实现方式而变化。

4. 还可以查看右侧的 PR 面板，监视 PR 及其更改文件。

## 引导 cloud agent

现在你已看到当前任务，接下来要求 Copilot 在实现高对比度模式时也加入浅色模式切换。

1. 选择与添加高对比度模式相关的会话。确切标题会因 Copilot 使用的名称和当前进度而异。

   ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 等待几分钟，直到会话显示已完成设置并开始工作。之后会看到类似的消息。
3. 在 **Steer active session while Copilot is working** 对话框中输入以下提示词：

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![智能体页面中突出显示 steer active session while copilot is working 对话框的任务截图](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示词。
5. 注意 Copilot 会确认收到提示词，并将其纳入工作流程。

## 等待 Copilot 完成工作

Copilot 会继续处理更新后的任务，并在完成当前步骤后将新要求加入工作流程。

与之前一样，这需要几分钟。等待时可以回顾迄今为止学到的内容。

## 总结与后续步骤

本课介绍了 Copilot agents 页面，这是监视和引导 GitHub Copilot cloud agent 任务的中心位置。你可以在任务控制中心跟踪所有进行中和已完成的任务、审查执行情况，并重定向正在运行的任务以调整范围或补充指导。

你了解了以下内容：

- 使用任务控制中心和智能体页面监视 cloud agent 任务。
- 重定向进行中的会话以请求添加功能。

Copilot 正在完成人工智能无障碍功能。接下来[迭代 Copilot 创建的拉取请求][next-lesson]。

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
