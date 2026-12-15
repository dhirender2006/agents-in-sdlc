---
title: "第 7 课 - 创建并使用 QA 智能体"
description: "创建 QA 自定义智能体，将 issue 要求、quality-checks 技能和 Playwright MCP 整合起来。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已使用 `quality-checks` 技能运行自动化检查，并通过 Playwright MCP 在浏览器中观察筛选体验。现在将这些能力整合到一个自定义智能体中，并为它定义清晰的 QA 流程。

本课将：

- 了解自定义智能体如何与指令、技能和 MCP 工具协作。
- 创建并检查可复用的质量保证配置。
- 选择 QA 智能体，并根据筛选 issue 审查其发现。

## 场景

在创建拉取请求（PR）之前，Tailspin Toys 希望一致地审查需求、代码质量、自动化检查、测试覆盖率和浏览器行为。自定义智能体可以协调 QA 流程，并生成可复用的报告。

## 什么是自定义智能体？

自定义智能体是通过 Markdown 配置文件定义的 Copilot 专用版本。配置文件说明智能体的用途、指令和可用工具。本研习会将在 `.github/agents/qa.agent.md` 中定义 QA 角色，并在 Copilot CLI 中选择它。

你使用的各种自定义功能各有用途：存储库指令描述团队标准；`quality-checks` 技能封装可重复执行的检查；Playwright MCP 提供浏览器工具；QA 配置文件则告诉 Copilot 如何利用这些能力评估需求并报告发现。它们不能相互替代，也不需要启动另一个对话。

## 创建 QA 配置文件

创建功能 PR 之前，让 Copilot 创建一个可复用的 QA 配置文件。配置文件将定义 QA 执行的检查及其必须遵守的边界。

1. 返回 Codespace，并确认筛选对话处于 Interactive 模式。
2. 要求默认智能体创建新的自定义智能体：

   ```plaintext
   创建一个名为 QA 的自定义智能体，保存在 .github/agents/qa.agent.md。它应根据 issue 和已达成一致的要求检查功能，遵循存储库指令，运行 quality-checks 技能，使用 Playwright MCP 验证行为，并在测试覆盖不足时添加测试。

   它应为每项要求报告通过、失败或受阻，并提供支持证据。修改实现代码之前必须先询问；不得提交变更或创建拉取请求。

   现在只创建配置文件，供我审查。
   ```

## 检查配置文件

使用新智能体之前，先审查其配置文件，确认 Copilot 捕获了预期的 QA 流程和边界。这样可以避免在你只想验证功能时，智能体配置不完整或权限范围过宽，进而修改功能。

1. 输入 `/diff` 并打开 `.github/agents/qa.agent.md`。
2. 阅读 frontmatter。必须包含 `description`；`name` 是可选的，但添加后能为智能体提供清晰的显示名称。
3. 阅读配置文件中的指令，确认 QA 会从需求出发、遵循存储库指令、运行 `quality-checks` 技能并使用 Playwright MCP。
4. 确认 QA 会提供支持证据；修改实现代码之前会先询问；不会提交变更或创建拉取请求。
5. 如果生成的配置文件遗漏了上述职责或边界，请先要求默认智能体修订，再继续。

## 针对 issue 运行 QA

Copilot CLI 会在对话启动时加载项目智能体。创建配置文件后，恢复同一个筛选对话并选择 QA，这样它就能使用已有上下文中的 issue 和计划决策。

1. 使用以下提示词启用智能体：

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 刚创建的智能体可能不会显示在可用智能体列表中。它仍然存在，上面的命令会启用它。

2. 使用以下提示词，让 QA 智能体审查功能：

   ```plaintext
   根据 issue 和计划中的决策审查筛选功能。现在可以创建 PR 了吗？
   ```

3. QA 智能体开始工作。
4. 完成后，仔细阅读它提供的报告。

## 总结与后续步骤

你已在工作流中添加了可复用的专家角色，并审查了它的工作。具体来说，你：

- 了解了自定义智能体如何与指令、技能和 MCP 工具协作。
- 创建并检查了可复用的质量保证配置。
- 选择 QA 智能体，并根据筛选 issue 审查其发现。

现在，实现代码、技能更新、QA 配置文件、测试和验证报告都已准备好供审查。接下来，你将[将这些内容整合到功能 PR 中，并使用 Agent Merge][next-lesson]。

## 资源

- [为 Copilot CLI 创建自定义智能体][create-agents]
- [自定义智能体配置][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
