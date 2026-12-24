---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: エージェント モード][previous-lesson] · [次のレッスン: カスタム エージェント →][next-lesson]

エージェント モードでフィルター機能を作成しました。Pull Request を作成する前に、ブラウザーで実際に動作することを確認します。アプリを手動で操作する代わりに、**Playwright MCP サーバー**を接続し、Copilot に実ブラウザーを操作させて機能をテストしてもらいます。その後、ブランチを公開して PR を作成します。

この演習では、次の作業を行います。

- Model Context Protocol (MCP) と MCP サーバーが Copilot に新しいツールを提供する仕組みを学習します。
- Playwright MCP サーバーをワークスペースに追加します。
- Copilot にブラウザーでフィルター機能を手動テストさせます。
- ブランチを公開し、フィルター機能の Pull Request を作成します。

## Model Context Protocol (MCP)とは

エージェント モードはエディターの範囲外へアクセスできることで、さらに強力になります。Model Context Protocol (MCP) は、そのための Copilot の仕組みです。エージェントが外部ツールやサービスと対話する標準的な方法です。

![エージェント モードの内部動作と、MCP サーバーや VS Code 拡張機能のツールを含むコンテキスト、LLM、ツールとの対話を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/)は、AI エージェントが外部ツールやサービスと通信する手段を提供します。MCP を使用すると、AI エージェントは外部ツールやサービスとリアルタイムで通信できます。これにより、リソースを使用して最新の情報へアクセスし、ツールを使用してユーザーに代わって操作を実行できます。

これらのツールやリソースには MCP サーバー経由でアクセスします。MCP サーバーは、AI エージェントと外部ツールやサービスの橋渡しをします。MCP サーバーは、AI エージェントと既存 API や NPM パッケージなどのローカルツールなどの外部ツール間の通信を管理します。各 MCP サーバーは、AI エージェントが利用できる個別のツールやリソース セットを表します。

一般的な MCP サーバーには次のものがあります。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリ管理用 API へアクセスできます。リポジトリの作成、更新、issue や Pull Request の管理などを AI エージェントに実行させられます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright を使用したブラウザー自動化機能を提供します。Web ページへの移動、フォーム入力、ボタン選択などを AI エージェントに実行させられます。

ほかにも、さまざまなツールやリソースへアクセスできる MCP サーバーがあります。GitHub はエコシステムの発見と貢献を促進する [MCP registry](https://github.com/mcp)を提供しています。

> [!CAUTION]
> セキュリティの観点では、MCP サーバーをプロジェクトの他の依存関係と同じように扱ってください。使用前にソースコードを慎重に確認し、公開者を検証し、セキュリティ上の影響を検討してください。信頼できる MCP サーバーのみを使用し、機密リソースや操作へのアクセスを慎重に許可してください。

## MCP 設定を確認する

`.vscode/mcp.json`ファイルは、この VS Code ワークスペースで利用可能な MCP サーバーを設定します。

1. codespace の `.vscode/mcp.json`を開きます。
2. `github` サーバーがすでに設定されています。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

この `github` エントリはプロジェクト テンプレートに含まれるため、前の演習で Copilot が issue のバックログを読み取れました。[リモート GitHub MCP サーバー][remote-github-mcp-server]を使用するため、ローカルへのインストールは不要です。VS Code が HTTP 経由で接続し、Copilot がツールを初めて使用する際に GitHub で認証します。

## Playwright MCP サーバーを追加する

次に 2 番目のサーバーを追加します。[Playwright MCP サーバー][playwright-mcp-server]は Copilot が制御できるブラウザーを提供します。これは機能テストに必要です。

1. `.vscode/mcp.json`に `github` と並べて `playwright` エントリを追加し、ファイルを次のようにします。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. ファイルを保存します。

リモートの `github` サーバーとは異なり、`playwright` は**ローカル**サーバーです。VS Code は `npx @playwright/mcp@latest`を実行してローカルでサーバーを起動します。`--headless` フラグは、ブラウザーを表示ウィンドウなしで実行します。デスクトップ画面を表示できない codespace 内では必須です。

> [!NOTE]
> Tailspin Toys プロジェクトではエンドツーエンド テストにすでに Playwright を使用しているため、Playwright が必要とするブラウザーは通常インストール済みです。後でブラウザーがないと Copilot が報告した場合は、`npx playwright install chromium`を実行して再試行してください。

## サーバーを起動して信頼する

VS Code は MCP サーバーを**オンデマンド**で起動します。Copilot がサーバーのツールを初めて必要とした際、VS Code がサーバーを起動し、信頼確認を求めます。

1. `.vscode/mcp.json`で、`playwright` エントリの上に表示される **Start** アクションを選択し、サーバーを起動して設定が正しいことを確認します。
2. サーバーを信頼してよいか VS Code に確認されたら、設定を確認し、サーバーの起動を許可します。

手動起動は省略可能です。次の手順で Copilot がツールを初めて必要としたときに、VS Code がサーバーを起動して信頼確認を求めます。

## フィルター機能をテストする

[Playwright MCP サーバー][playwright-mcp-server]は Copilot が操作できる実ブラウザーを提供します。アプリを手動で操作して確認する代わりに、エージェントがページを開き、移動し、フィルターを適用し、結果を報告できます。会話から離れることなく機能の動作を確認できる最も簡単な方法です。

内部では、Playwright MCP サーバーはスクリーンショットではなくページの[アクセシビリティツリー][playwright-mcp-server]を使用します。ボタン、リンク、リスト項目など、支援技術と同じラベル付きの構造化要素をエージェントが解析します。簡単な機能チェックが軽いアクセシビリティ確認にもなります。

サーバーを接続し、アプリを起動した状態で、作成したばかりのフィルター機能を Copilot に確認させます。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP サーバー経由でブラウザーを起動し、各手順を実行して、調査結果を報告します。issue の受入基準に照らして概要を確認し、問題があればフォローアップの質問をしたり、Pull Request を作成する前に修正を依頼したりしてください。

> [!NOTE]
> このテストでは、アプリが `http://localhost:4321`で実行されている必要があります。開発サーバーを停止した場合は、プロンプトを送る前に再起動してください。Copilot が Playwright MCP サーバーを初めて使用するときはブラウザーをダウンロードする必要があります。ブラウザーがないと報告された場合は、`npx playwright install chromium`を実行して再試行してください。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開して Pull Request を作成する

機能が動作することを確認できたので、チームがレビューできるよう Pull Request (PR) を作成します。最初に `filtering-vscode` ブランチを公開します。

1. codespace の **Source Control** パネルで Copilot が行った変更を確認します。
2. **+** アイコンを選択して変更をステージします。
3. **Sparkle** ボタンを使用してコミット メッセージを生成します。

   ![変更を示す Source Control パネルのスクリーンショット](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してブランチをリポジトリへプッシュします。

## Pull Request を作成する

github.com や GitHub コマンド ライン インターフェイス (CLI) など、Pull Request を作成する方法は複数あります。すでに GitHub Copilot を使用しているため、Copilot に PR の作成を任せます。関連 issue を特定し、issue と紐づけた PR を作成できます。

1. Copilot Chat パネルに移動し、**New Chat** を選択して新しいセッションを開始します。
2. エージェント ドロップダウンで **Agent** を選択し、Copilot が GitHubツールを使用できるようにします。
3. Copilot に PR の作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 必要に応じて **Continue** を選択し、情報収集と操作に必要なタスクを Copilot に許可します。GitHubツールを初めて使用するときは GitHub の認証を求められる場合があります。表示される手順に従って許可してください。
5. Copilot が issue を検索し、正しい issue を見つけて PR を作成する様子を確認します。
6. Copilot が生成したリンクを選択して Pull Request を確認します。ただし、まだマージしないでください。

## 概要と次のステップ

お疲れさまでした。この演習では、次の作業を行いました。

- Model Context Protocol (MCP) の概要と、MCP サーバーが Copilot のツールを拡張する仕組みを学習しました。
- Playwright MCP サーバーをワークスペースに追加しました。
- 使用前にブラウザーでフィルター機能を手動テストしました。
- ブランチを公開し、フィルター機能の Pull Request を作成しました。

MCP サーバーを使用して機能を*テスト*しました。MCP は Copilot を拡張する 1 つの方法にすぎません。次は、[カスタム エージェントを作成][next-lesson]して、アクセシビリティレビューなどの集中したタスクを効率化しましょう。

## リソース

- [MCPとは、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
