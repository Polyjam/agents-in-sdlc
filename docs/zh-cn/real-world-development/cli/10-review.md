---
title: "第 10 课 - 总结与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用自定义功能和更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你使用 GitHub Copilot CLI 完成了 Tailspin Toys 的完整工作流。你：

- 准备了 Codespace、安装了 Copilot CLI、探索了项目并找到了预置的筛选议题。
- 添加了星级评分，在转发的浏览器中审查结果，并手动合并了第一个拉取请求 (PR)。
- 从筛选议题开始，在 Plan 模式下确定方法，在 Autopilot 模式下实现，并在 Interactive 模式下审查。
- 使用自定义指令引导智能体，自定义现有的 `quality-checks` 技能，并通过该技能运行单元测试、lint 和类型检查。
- 添加了 Playwright Model Context Protocol (MCP) 服务器，并在真实浏览器中体验了筛选功能。
- 创建并选择了质量保障 (QA) 自定义智能体，以评估需求、覆盖率、技能结果和浏览器证据。
- 审查了完整的筛选功能更改，并授权 Agent Merge 合并筛选 PR。
- 探索了用于上下文、模型、共享和可选云端委派的斜杠命令。

## 你交付的内容

本工作坊包含两个 PR 里程碑，每个里程碑都从更新后的 `main` 创建独立分支：

1. **星级评分**：在游戏卡片上显示现有 `starRating`，并明确展示未评分状态。
2. **筛选和质量工作流**：实现筛选、更新指令并应用于功能、自定义 `quality-checks` 报告、创建 QA 配置文件，并包含相应测试。

从规划筛选功能到创建其 PR，你始终使用同一对话和分支。为了简化工作坊，我们将相关工作合并到一个 PR 中。

## 不同类型的验证

你通过多种方式检查代码：自动化测试、亲自检查浏览器，以及通过 MCP 让 Copilot 探索浏览器。`quality-checks` 技能运行了单元测试、lint 和类型检查，并以新格式报告结果。QA 则将这些结果与需求和测试覆盖率审查汇总到一起，供 PR 审查使用。

新增测试应弥补真实缺口；如果 QA 检查后确认无需添加测试，也可能是正确结果。授权合并前应审查代码和证据；代码更改后应重新生成受影响的证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作。在本工作坊中，你更新了指令、自定义技能、创建 QA 配置文件并配置 MCP 服务器。可在其他对话中复用这些自定义内容，并根据团队需求进行调整。指令用于设定标准，技能描述可重复执行的任务，自定义智能体定义专用角色，而 MCP 服务器连接外部工具。请审查实际更改和工具结果，而不只看智能体的摘要。

根据任务选择合适的**模式和模型**。使用 **Plan** 在实现前思考方法，使用 **Interactive** 处理需要持续参与的范围明确的更改，使用 **Autopilot** 处理界定清楚的任务。日常编辑可选择更快的模型，复杂工作则选择能力更强的模型。

上下文与基础设施同样重要。清楚说明要构建什么、为什么构建以及如何构建，会显著影响输出。

## 进一步探索

你已完成核心工作流。还可以了解一些 CLI 功能：

- `/review`：让代码审查智能体分析更改。
- `/rubber-duck`：讨论问题并获得另一种观点。
- `/fleet`：编排独立子任务并行处理。
- `/worktree`：隔离单独任务。
- `/delegate`：将任务发送给 Copilot cloud agent。

## 后续步骤

提升工具使用能力的最佳方式就是持续使用它！可以用它编写生产代码、爱好项目，或多年来一直想做却未着手的小应用。与团队分享经验，也向他们学习。还可以继续探索文档。

如果想从终端扩展 Tailspin Toys，请继续学习可选的 [Foundry Backer Concierge 系列][foundry]。如需比较其他环境，可探索 [VS Code 工作坊][vscode]、[GitHub Copilot app 工作坊][app]或 [Copilot cloud agent 工作坊][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
