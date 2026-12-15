---
title: "第 0 课 - 先决条件"
description: "创建 Tailspin Toys 存储库副本，并为 Copilot CLI 研习会准备 GitHub Codespace。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

开始 Copilot CLI 课程之前，需要准备好所需环境。你将创建一份 Tailspin Toys 存储库副本，并启动一个 [Codespace][codespaces]。下一课中，你会使用其中的集成终端安装并运行 Copilot CLI。

本课将：

- 从模板创建自己的 Tailspin Toys 项目副本。
- 创建 Codespace 并确认项目已准备就绪。

## 设置实验存储库

你将在自己的 Tailspin Toys 项目副本中工作。现在从[模板存储库][tailspin-template]创建副本。新存储库包含实验所需的全部文件。

1. 在新的浏览器窗口中，打开 [Tailspin Toys 模板][tailspin-template]。
2. 选择 **使用此模板**，然后选择 **创建新存储库**，创建自己的存储库副本。
3. 如果你是在 GitHub 或 Microsoft 举办的活动中参加研习会，请遵循导师提供的说明。否则，可以在你有权使用 GitHub Copilot 的组织中创建新存储库。
4. 记下创建的存储库路径（`organization-or-user-name/repository-name`），之后的研习会中会用到。

> [!NOTE]
> 从模板创建存储库时，系统会自动为你创建一组 GitHub issue。整个研习会期间都会从这些 issue 开始工作，无需自行创建。

请使用研习会模板的最新副本。它包含存储库指令、应用代码、测试、`quality-checks` 技能和待办事项。如果使用旧副本，请向导师确认其中包含所需文件。

## 创建 Codespace

接下来，你将使用 Codespace 完成研习会。

[GitHub Codespaces][codespaces] 是基于云的开发环境，可让你直接在浏览器中编写、运行和调试代码。它提供功能完整的编辑器，并支持多种编程语言、扩展和工具。

1. 打开刚创建的存储库。
2. 选择 **Code**。
3. 选择 **Codespaces** 选项卡，然后选择 **在 main 上创建 Codespace**。
4. 等待 Codespace 设置完成。模板会自动安装项目依赖项、Playwright Chromium 和本地数据库。
5. 如果系统提示 **你信任此文件夹中的文件作者吗？**，请选择 **信任文件夹并继续**。
6. 在存储库根目录打开终端并启动应用：

   ```bash
   npm run dev
   ```

7. Codespaces 报告端口 `4321` 可用时，选择 **在浏览器中打开**，并确认 Tailspin Toys 网站已加载。
8. 返回终端，按 <kbd>Ctrl</kbd>+<kbd>C</kbd> 停止开发服务器。

## 总结与后续步骤

环境已准备就绪！本课中，你：

- 从模板创建了自己的 Tailspin Toys 项目副本。
- 创建了 Codespace 并确认项目已准备就绪。

接下来，在 Codespace 中[安装 GitHub Copilot CLI][next-lesson]，并使用 GitHub 帐户完成身份验证。

## 资源

- [GitHub Codespaces 概述][codespaces]
- [从模板创建存储库][template-repository]
- [开始使用 Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-install-copilot-cli/
[codespaces]: https://github.com/features/codespaces
