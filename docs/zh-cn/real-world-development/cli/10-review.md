---
title: "第 10 课 - 总结与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义项和更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你已使用 GitHub Copilot CLI 完成 Tailspin Toys 的连续工作流。你：

- 准备了 Codespace、安装 Copilot CLI、探索项目并找到预置的筛选 issue。
- 添加了星级评分，在转发的浏览器中审查结果，并手动合并了第一个拉取请求（PR）。
- 从筛选 issue 开始，在 Plan 模式中定义方案、在 Autopilot 模式中实现，并在 Interactive 模式中审查。
- 使用自定义指令引导智能体，随后自定义现有的 `quality-checks` 技能，并使用它运行单元测试、lint 和类型检查。
- 添加了 Playwright Model Context Protocol (MCP) 服务器，并在真实浏览器中探索筛选功能。
- 创建并选择 QA 自定义智能体，评估需求、覆盖率、技能结果和浏览器证据。
- 审查完整的筛选变更，并授权 Agent Merge 合并筛选 PR。
- 探索了用于上下文、模型、共享和可选云端委派的斜杠命令。

## 你交付的内容

本研习会包含两个 PR 里程碑，每个里程碑都从已更新的 `main` 创建独立分支：

1. **星级评分**：在游戏卡片上显示现有的 `starRating`，并明确标识尚未评分的游戏。
2. **筛选功能和质量工作流**：实现筛选、更新指令并应用于功能、定制 `quality-checks` 报告、创建 QA 配置，并添加相关测试。

从规划筛选功能到创建 PR，你始终使用同一个对话和分支。为了简化研习会，我们将这些工作合并为一个 PR。

## 不同类型的验证

你通过多种方式检查代码：自动化测试、亲自在浏览器中检查，以及通过 MCP 使用 Copilot 的浏览器探索功能。`quality-checks` 技能运行单元测试、lint 和类型检查，并按新格式报告结果。QA 智能体在 PR 之前汇总这些结果，并审查需求和测试覆盖率。

添加的测试应弥补真实缺口；如果 QA 检查后确认无需添加测试，也可能是合理结果。授权合并之前，应审查代码和证据；如果代码发生更改，还应更新受影响的验证证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作。在本研习会中，你更新了指令、自定义了技能、创建了 QA 配置并配置 MCP 服务器。可以在多个对话中复用这些自定义项，并根据团队需求调整。指令定义标准，技能描述可重复执行的任务，自定义智能体定义专家角色，MCP 服务器则连接外部工具。应审查实际变更和工具结果，而不只是智能体的摘要。

根据任务选择**模式和模型**。使用 **Plan** 预先制定方案，使用 **Interactive** 持续参与范围明确的更改，使用 **Autopilot** 处理范围清晰的任务。常规编辑可选择响应更快的模型，复杂工作则选择能力更强的模型。

上下文与基础设施同样重要。明确描述要构建的**内容**、**原因**和**方式**，会显著影响输出。

## 继续探索

你已完成核心工作流。还可以探索以下 CLI 功能：

- `/review`：让代码审查智能体分析变更。
- `/rubber-duck`：讨论问题并获得另一种观点。
- `/fleet`：并行协调独立子任务。
- `/worktree`：为单独任务创建隔离工作树。
- `/delegate`：将任务发送给 Copilot 云智能体。

## 后续步骤

持续使用工具是提升技能的最佳方式！可以用它处理生产代码、个人项目，或者多年来一直想构建却尚未开始的小应用。与团队分享经验，也向团队成员学习。别忘了继续探索文档。

如果想通过终端扩展 Tailspin Toys，可以继续学习可选的 [Foundry Backer Concierge 系列][foundry]。若想比较其他环境，可以探索 [VS Code 研习会][vscode]、[GitHub Copilot 应用研习会][app]或 [Copilot 云智能体研习会][cloud]。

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
