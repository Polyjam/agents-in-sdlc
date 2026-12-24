---
title: "レッスン 6 - Playwright MCPで機能を検証する"
description: "Copilot CLI の Playwright MCP を確認または設定し、ブラウザーでフィルター機能を確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

すでに説明したように、コードを書くこと以上に多くの作業があります。データや外部サービスを扱う必要があり、Copilot に追加の自動化機能を利用できるようにすることもあります。ここで MCP サーバーが役立ちます。MCP サーバーは Copilot の組み込み機能以外のツールやサービスへアクセスできるようにします。

このレッスンでは、次の作業を行います。

- Model Context Protocol (MCP) と Copilot CLI が MCP を使用する仕組みを理解します。
- Playwright MCP サーバーがまだ利用可能でない場合は追加します。
- エージェントにブラウザーを操作させ、フィルター機能を確認してもらいます。

## シナリオ

単体テストやエンドツーエンド テストも重要ですが、UI の更新を検証するには実際に UI を操作する必要があります。Copilot が作業中の Web サイトをユーザーと同じ方法で操作できるようにし、変更の自動検証を進めて、更新が期待どおりに動作するという確信を高めます。

## Model Context Protocol (MCP)とは

[Model Context Protocol (MCP)][mcp-blog-post]は、AI エージェントが外部ツールやサービスと通信する手段を提供します。MCP を使用すると、AI エージェントは外部ツールやサービスとリアルタイムで通信できます。これにより、最新の情報へアクセスし、ユーザーに代わって操作を実行できます。

これらのツールやリソースには MCP サーバー経由でアクセスします。MCP サーバーは、AI エージェントと外部ツールやサービスの橋渡しをします。各 MCP サーバーは、エージェントが利用できる個別のツールやリソース セットを表します。

一般的な MCP サーバーには次のものがあります。

- **[GitHub MCP Server][github-mcp]**: GitHub リポジトリ、issue、Pull Request を管理する API へアクセスできます。
- **[Playwright MCP Server][playwright-mcp-server]**: Playwright を使用したブラウザー自動化機能を提供します。

ほかにも多くの MCP サーバーがあります。GitHub はエコシステムの発見と貢献を促進する[MCP registry][mcp-registry]を提供しています。

> [!CAUTION]
> MCP サーバーはプロジェクトの他の依存関係と同じように扱ってください。使用前にソースコードを確認し、公開者を検証し、セキュリティ上の影響を検討してください。

## Playwright MCP サーバーを追加する

Playwright MCP サーバーがまだ利用可能でない場合は追加し、Copilot がユーザーと同じ方法で Web サイトを操作できるようにします。

> [!NOTE]
> Playwright MCP が Copilot CLI にすでに設定されている場合は、このセットアップ手順を省略して次のセクションへ進んでください。

1. Codespace に戻ります。
2. Copilot CLI で次のコマンドを入力し、MCP サーバー追加ダイアログを開きます。

   ```plaintext
   /mcp add
   ```

3. name に `playwright` を入力し、<kbd>Tab</kbd>キーを押します。
4. サーバータイプ **STDIO** を確認し、<kbd>Enter</kbd>キーを押してから <kbd>Tab</kbd>キーを押します。
5. 次の内容を **Command** ダイアログに貼り付けます。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. <kbd>Control</kbd>+<kbd>S</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux)を押して、新しい MCP サーバーを保存します。
7. <kbd>Esc</kbd>キーを押して MCP ダイアログを終了します。

## Playwright を使って機能を確認する

これまで機能が期待どおり動作することを手動で確認しました。ここからは、Copilot に含まれている Playwright MCP サーバーを使用して確認しましょう。

1. 次のプロンプトを使用して、Copilot に Playwright MCP サーバーで機能を検証するよう依頼します。

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> Copilot は通常 MCP サーバーの使用方法を判断できるため、明示的に使用を指示する必要はありません。ただし、使用するツールを把握している場合は、その方向を示すことができます。結果をより安定させ、トークンの節約にも役立ちます。

2. Copilot がブラウザーで実行する各手順を確認し、機能が正常に動作することを検証します。
3. レポートを読み、すべてが期待どおりに動作することを確認します。

Copilot はサーバーを起動し、Playwright を使用して Web サイトを操作し、サーバーを停止してレポートを提供します。

## 概要と次のステップ

お疲れさまでした。Copilot CLI から Playwright MCP サーバーを使用して、実際のブラウザーで機能を確認しました。まとめると、次の作業を行いました。

- Model Context Protocol (MCP) の概要と用途を学習しました。
- Playwright MCP サーバーを追加しました（まだ利用可能でない場合）。
- エージェントにブラウザーを操作させ、フィルター機能を確認しました。

次は、スキルとブラウザー ツールを専門的な役割に統合した[QA カスタム エージェントを作成][next-lesson]します。

## リソース

- [MCPとは、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [Copilot CLI に MCP サーバーを追加する][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
