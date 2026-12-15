---
title: "第 1 课 - 安装 GitHub Copilot CLI"
description: "在 Codespace 中安装并验证 Copilot CLI，熟悉操作环境，并找到预置的筛选 issue。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

[GitHub Copilot CLI][about-copilot-cli] 是一款在终端运行的强大智能体式编码助手，可帮助你探索代码库、生成代码、运行命令并连接外部工具。你可以将任务交给它、要求它修改代码，同时保持专注。第一步当然是安装工具，好在可以使用熟悉的工具完成安装。

本课将：

- 使用 npm 安装 GitHub Copilot CLI。
- 使用 GitHub 帐户完成身份验证。
- 信任研习会存储库并尝试简单对话。
- 通过内置 GitHub MCP 服务器找到筛选 issue。

## 场景

团队正开始使用 AI 智能体处理不断增长的待办事项。Copilot CLI 将此能力带入许多开发人员日常使用的终端。本课将完成安装和身份验证，为后续研习会做好准备。

## 安装 Copilot CLI

可以使用 [npm][install-cli]、WinGet 或 Homebrew 安装 Copilot CLI。GitHub Codespaces 已预装 Node.js，因此本课使用 npm。

1. 返回 Codespace 并打开终端。
2. 确认已安装 Node.js，且版本符合要求：

   ```bash
   node --version
   ```

   版本应为 24 或更高。

3. 全局安装 Copilot CLI：

   ```bash
   npm install -g @github/copilot
   ```

4. 验证安装：

   ```bash
   copilot --version
   ```

   你应能看到版本号。

## 使用 GitHub 帐户完成身份验证

首次启动 Copilot CLI 时，系统会提示你使用 GitHub 帐户进行身份验证。

1. 启动 Copilot CLI：

   ```bash
   copilot
   ```

2. 如果系统提示，请按照设备代码说明完成身份验证并授权 Copilot CLI。
3. Copilot CLI 会显示以下提示：

   ```plaintext
   Copilot can read files in this folder and, with your permission, edit them or run code and shell commands. It will remember your permissions for the rest of this session.

   Do you trust the files in this folder?
   ```

4. 确认路径指向 Tailspin Toys 存储库，然后选择 **是，并记住此文件夹以供未来会话使用**。

> [!NOTE]
> 在 Codespace 中，你可能已经通过 GitHub 会话完成身份验证。如果 Copilot CLI 启动时没有提示身份验证，就可以继续使用。

## 熟悉操作环境

在普通 shell 提示符中输入的命令会直接在 Codespace 中运行。启动 Copilot CLI 后，自然语言会发送给智能体，斜杠命令则用于控制对话。

1. 输入 `/model`，使用方向键选择 **Auto**，按 <kbd>Enter</kbd>，然后再次按 <kbd>Enter</kbd> 确认。
2. 输入 `/help` 查看当前安装版本支持的命令，然后按 <kbd>Esc</kbd> 关闭帮助界面。
3. 向 Copilot 提出一个简单问题，确认一切正常：

   ```plaintext
   这个项目中有哪些重要文件？
   ```

4. 阅读回复，留意 Copilot 会先探索存储库，再回答问题。
5. 输入 `/mcp list`，确认内置 GitHub MCP 服务器可用。
6. 使用以下提示词，让 Copilot 查找筛选 issue：

   ```plaintext
   使用 GitHub MCP 查找此存储库中标题为“Allow users to filter games by category and publisher”的 issue。提供其 URL 和简短摘要。不要进行任何更改。
   ```

7. 打开 URL 并阅读 issue。完成首次小改动后会用到它。

> [!TIP]
> 普通 Copilot CLI 会话在终端当前检出的分支中工作，不会自动创建工作树。每次更改之前都会创建功能分支。

## 使用研习会快捷方式

Copilot CLI 通常会在使用权限范围外的工具之前询问你。本研习会会使用 `--yolo` 重新启动 CLI，在 Codespace 中取消这些审批提示，让你专注于课程练习。

> [!CAUTION]
> `--yolo` 会启用完整的自动权限（`--allow-all-tools`、`--allow-all-paths` 和 `--allow-all-urls`）。只能在 Codespace 或 VM 等隔离环境中使用，绝不要将它设为日常开发的默认别名。详情请参阅[允许和拒绝工具使用][allow-all-warning]。

研习会还会使用 `--enable-all-github-mcp-tools` 启用后续课程所需的 GitHub MCP 读写工具。Codespace 限制了对本地计算机的访问，但经过身份验证的 GitHub 资源仍是真实资源。发布或合并之前，请审查变更。

1. 使用 `/exit` 退出 Copilot CLI。
2. 在存储库根目录重新启动：

   ```bash
   copilot --yolo --enable-all-github-mcp-tools
   ```

3. 再询问一个关于项目的简单问题以确认会话正常，然后使用 `/exit` 退出。

Copilot 会自动保存对话。之后更新指令或添加智能体时，可以使用 `copilot --resume` 恢复同一个功能会话和分支。

## 总结与后续步骤

恭喜！本课中，你：

- 使用 npm 安装了 GitHub Copilot CLI。
- 使用 GitHub 帐户完成了身份验证。
- 信任研习会存储库并尝试了简单对话。
- 通过内置 GitHub MCP 服务器找到了筛选 issue。

接下来，[开始第一个专注的更改][next-lesson]，使用 Copilot CLI 在游戏卡片上显示星级评分。

## 资源

- [安装 GitHub Copilot CLI][install-cli]
- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-add-star-rating/
[install-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[allow-all-warning]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli#allowing-and-denying-tool-use
