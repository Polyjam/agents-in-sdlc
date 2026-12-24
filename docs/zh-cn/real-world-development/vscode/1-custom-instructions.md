---
title: "练习 1 - 自定义指令（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：智能体模式 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，或 Copilot 应了解某些背景信息，就应确保它能获取这些上下文。可以通过多种方式向 Copilot 提供具体上下文，其中重要的一种是[指令文件][instruction-files]，用于指导代码生成。

本练习将介绍如何：

- 了解项目上下文、编码指南和文档标准如何通过存储库自定义指令和路径范围指令文件传递给 Copilot。
- 在当前指令下生成筛选功能的第一个数据切片（发行商辅助函数）。
- 在 `.github/copilot-instructions.md` 中添加新的全局存储库规范。
- 再次运行相同提示词，观察生成的代码如何采用新标准。
- 将指令更新和筛选功能数据切片提交到 `main`，以便 Copilot 在下一练习中使用更新后的指导。

> [!CAUTION]
> 生成的代码可能不完全符合某些标准。Copilot 的结果具有非确定性。本练习旨在观察更新指令前后行为的*趋势*，而不是逐字匹配输出。

## 指令文件

### 场景

Tailspin Toys 有一套开发实践指南和要求，包括：

- 数据层始终需要单元测试。
- UI 应使用深色模式，并具有现代感。
- 代码应使用 TSDoc 文档注释。
- 每个文件开头都应有说明文件用途的注释块。

通过指令文件，可以确保 Copilot 遵循这些实践。

### 自定义指令

自定义指令为 Copilot 提供上下文和偏好，帮助它理解你的代码风格和需求。你可以指定编码惯例、库，以及希望添加的注释类型。既可以为整个存储库创建指令，也可以针对特定文件类型创建指令。

指令文件有两种：

- `.github/copilot-instructions.md`：每次请求都会发送给 Copilot 的单个指令文件。它应包含适用于大多数聊天或 CLI 请求的项目级信息，例如技术栈、项目概述、最佳实践和全局指导。
- `.github/instructions/*.instructions.md`：可针对特定任务或文件类型创建。例如，为 TypeScript 或 Astro，或创建 UI 组件和单元测试提供指导。

> [!NOTE]
> 在 IDE 中，指令文件只用于 Copilot Chat 代码生成，不用于代码补全或下一处编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot cloud agent 在生成代码时都会使用存储库级指令，以及带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> Copilot 还[支持其他标准的指令文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md。

### 管理指令文件的最佳实践

完整介绍如何创建指令文件超出了本工作坊范围。示例项目展示了一种常见方法。总体而言：

- 将 `copilot-instructions.md` 用于项目级指导，例如项目简介、结构和全局编码标准。
- 使用 `*.instructions.md` 为特定文件类型（单元测试、Astro 组件、数据层）或任务提供指导。
- 使用自然语言并保持清晰。提供代码应有和不应有的示例。

创建指令文件没有唯一正确的方法，使用 AI 也是如此。通过实践找出最适合项目的方式。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应有完善的指令文件。浏览项目中的文件时，可能会看到适用于[界面更新][ui-instructions]和 [Astro][astro-instructions] 等任务的指令。
>
> Copilot 也可以帮助生成指令文件。不同界面的操作有所不同，例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`。相关课程会在适当位置介绍这些操作。
>
> 需要模板或起点？可以浏览 [awesome-copilot][awesome-copilot]，其中包含指令文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 浏览此项目中的自定义指令文件

先阅读存储库附带的指令文件：一个核心 `copilot-instructions.md` 和一组用于不同任务的 `*.instructions.md` 文件。在编辑器或 GitHub 网页界面中打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览项目简介，以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。注意 **Code standards** 下嵌套的 **GitHub Actions Workflows** 指南。这些内容适用于与 Copilot 的所有交互。
3. 打开 `.github/instructions` 文件夹并浏览其中内容。这里包含 Astro、Drizzle 数据层、测试等方面的指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段，它指定一个相对于存储库根目录的 glob，用于确定适用文件。此处，任何 TypeScript 测试文件（例如匹配 `**/*.test.ts` 的文件）都会符合条件。
5. 查看专门用于创建单元测试的指令。
6. 最后打开 `.github/instructions/drizzle.instructions.md` 并滚动到末尾。注意指向其他指令文件（例如 `unit-tests.instructions.md`）和项目现有文件的链接。这有助于将大型指令集拆分为小型可复用文件，并在生成代码时提供示例。（其中的路径相对于指令文件，而不是存储库根目录。）

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分记录了项目编码标准，但尚未要求添加代码文档。接下来，你会添加 TSDoc 文档注释和文件注释标题的规则。

## 为更改创建分支

遵循最佳实践，为更改创建分支。

1. 从上一练习返回 Codespace。
2. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 更新指令前先使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 Codespace，打开 Copilot Chat 面板并选择 **New Chat**，开始一个干净的对话。不同练习使用的模式和模型可能不同，具体步骤会说明。

要了解自定义指令的影响，先在现有指令下发送提示词。之后更新指令文件，再发送相同提示词比较结果。

1. 关闭之前练习中打开的编辑器选项卡，让 Copilot 只获取所需上下文。
2. 打开 `src/lib/publishers.ts`，让 Copilot 知道辅助函数应放在哪里。
3. 在 Chat 视图的智能体下拉列表中选择 **Agent**，以便 Copilot 修改文件。

   ![显示 Chat 视图中智能体选择器的截图。](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示词：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot 会探索项目并应用代码更新，通常会同时修改辅助函数文件和测试。
6. 注意生成的辅助函数是类型化函数，首个参数为 `db` 客户端，并返回类型化发行商数组。这遵循 `.github/instructions/drizzle.instructions.md`（适用于 `src/lib/*.ts`）中的数据层惯例。
7. 注意生成的代码**没有** TSDoc 文档注释和文件级注释标题。

> [!CAUTION]
> Copilot 的结果具有概率性，因此即使没有指令，也可能生成文档注释。若发生这种情况也没有问题，本练习重点仍是观察更新指令后的*一致性*变化。

## 添加新的存储库规范

如前所述，`.github/copilot-instructions.md` 用于为 Copilot 提供项目级信息。添加编码规范有助于改进代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，通常位于第 27 行附近。查看其中记录的编码标准；注意目前没有代码文档规则，因此生成的辅助函数没有文档注释。
3. 在现有标准下方添加以下 Markdown 行，要求 Copilot 添加文件注释标题和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如上一课所见，指令文件可以创建在存储库级别（`.github/copilot-instructions.md`）以提供全局指导，也可以针对特定语言、文件类型或任务创建 `*.instructions.md` 文件。存储库级文件适合放置刚添加的文档注释等项目级标准。

## 再次运行提示词并观察变化

1. 返回 Copilot Chat 并选择 **New Chat** 清除缓冲区。
2. 再次打开 `src/lib/publishers.ts`，让 Copilot 聚焦于正确文件。
3. 发送与之前相同的提示词：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 注意现在生成的文件开头应包含类似以下的注释块：

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 注意生成的函数现在应包含类似以下的 TSDoc 注释：

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

你刚刚引导 Copilot 遵循新的项目标准，并将其应用到真实代码中，供下一练习继续使用。

## 提交指令并推送分支

指令文件与存储库中的其他文件一样，都由源代码管理。现在提交并推送分支。

1. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开新终端。
2. 在终端中运行以下命令，确认指令更新和辅助函数更改已存在：

   ```bash
   git status
   ```

3. 暂存并提交指令更新，以及 Copilot 为辅助函数基础所做的所有更改：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # 如果 git status 显示其他辅助文件也有更新（例如测试），也请将这些文件加入暂存区。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 推送分支：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支已推送，现在应创建拉取请求，并将其关联到待办事项中的文档规范议题。也可以让 Copilot 使用已连接项目的 GitHub 工具查找议题、创建用于关闭该议题的 PR，然后合并。

> [!NOTE]
> 这是第一次让 Copilot 代表你在 GitHub 上执行操作。项目模板已配置 GitHub 工具，无需其他设置。Copilot 首次使用工具时，VS Code 可能会提示登录 GitHub。按照提示完成授权。后续练习会介绍此连接方式（Model Context Protocol）。

1. 在 Codespace 中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Copilot Chat 视图，并确认智能体选择器中选中了 **Agent**。
3. 让 Copilot 查找与更新指令文件有关的议题，并根据当前分支创建 PR，说明指令更新和新的发行商辅助函数基础：

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot 会开始查找议题并创建 PR。
5. 如果 Copilot 请求 **Allow**，允许它代表你执行 GitHub 操作前，请先审查命令并酌情批准。
6. PR 创建后，使用以下提示词让 Copilot 合并 PR 并将分支切回 `main`：

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. 如果 Copilot 请求 **Allow**，允许它执行 GitHub 操作和 shell 命令前，请先审查命令并酌情批准。

现在，你已借助 GitHub Copilot 创建并合并了拉取请求。

## 总结与后续步骤

你探索了 Copilot 如何读取项目指令，并在 VS Code 中使用 Copilot Chat：

- 发送代码生成提示词，观察 Copilot 在*现有*指令下生成的内容。
- 在 `.github/copilot-instructions.md` 中添加新的全局存储库规范。
- 再次运行相同提示词，观察生成的代码如何采用新标准。
- 将指令更新和辅助函数基础提交到 `main`，以便下一练习继续使用。

接下来，在[智能体模式][next-lesson]中让 Copilot 在代码库中添加新功能。

## 资源

- [GitHub Copilot 自定义指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot 个人自定义指令][personal-instructions]
- [Awesome Copilot：指令文件和其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
