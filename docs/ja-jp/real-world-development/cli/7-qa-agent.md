---
title: "レッスン 7 - QA エージェントを作成して使用する"
description: "issue 要件、quality-checks スキル、Playwright MCP を組み合わせた QA カスタム エージェントを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` スキルを使用して自動チェックを実行し、Playwright MCP を使用してブラウザーでフィルター機能を確認しました。ここでは、明確に定義された QA プロセスを持つカスタム エージェントにこれらの機能を統合します。

このレッスンでは、次の作業を行います。

- カスタム エージェントが指示、スキル、MCP ツールと連携する仕組みを確認します。
- 再利用可能な品質保証プロファイルを作成して確認します。
- QA エージェントを選択し、フィルター issue に照らして調査結果を確認します。

## シナリオ

Pull Request (PR) を作成する前に、Tailspin Toys は要件、コード品質、自動チェック、テスト カバレッジ、ブラウザー動作を一貫して確認する必要があります。カスタム エージェントは QA プロセスを調整し、再利用可能なレポートを提供できます。

## カスタム エージェントとは

カスタム エージェントは、Markdown プロファイルで定義する Copilot の専門的なバージョンです。プロファイルにはエージェントの目的、指示、利用可能なツールを記述します。このワークショップでは、`.github/agents/qa.agent.md` に QA 役割を定義し、Copilot CLI で選択します。

これまで使用したカスタマイズには、それぞれ異なる役割があります。リポジトリの指示はチームの規約を記述します。`quality-checks` スキルは反復可能なチェックをパッケージ化します。Playwright MCP はブラウザー ツールを提供します。QA プロファイルは、これらの機能を使用して要件を評価し、調査結果を報告する方法を Copilot に指示します。これらを置き換えたり、別の会話を必要としたりしません。

## QA プロファイルを作成する

機能の PR を作成する前に、再利用可能な QA プロファイルの作成を Copilot に依頼します。プロファイルには、QA が実行するチェックと遵守すべき境界を定義します。

1. Codespace に戻り、フィルター機能の会話が Interactive モードであることを確認します。
2. デフォルト エージェントに新しいカスタム エージェントの作成を依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## プロファイルを確認する

新しいエージェントを使用する前に、プロファイルを確認して、意図した QA ワークフローと境界を Copilot が確保したことを確認します。これにより、機能を検証するだけのときに、不完全または過度に広い権限のエージェントが変更を加えることを防げます。

1. `/diff` を入力し、`.github/agents/qa.agent.md` を開きます。
2. frontmatter を読みます。`description` は必須です。`name` は省略可能ですが、指定するとエージェントに明確な表示名が与えられます。
3. プロファイルの指示を読み、QA が要件から始め、リポジトリの指示に従い、`quality-checks` スキルを実行し、Playwright MCP を使用することを確認します。
4. QA が裏付けとなる証拠を報告し、実装コードを変更する前に確認し、コミットや Pull Request の作成を行わないことを確認します。
5. プロファイルに責任や境界が不足している場合は、続行前にデフォルト エージェントに修正を依頼します。

## issue に対して QA を実行する

プロファイル作成後、Copilot CLI は会話の開始時にプロジェクト エージェントを読み込みます。フィルター機能の同じ会話を再開し、QA を選択して、issue と計画の判断をコンテキストとして利用できるようにします。

1. 次のプロンプトを使用してエージェントを有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> エージェントを作成したばかりなので、利用可能なエージェントの一覧に表示されない場合があります。ただし、エージェントは存在するため、上記のコマンドで有効化できます。

2. 次のプロンプトを使用して、QA エージェントに機能のレビューを依頼します。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA エージェントが作業を開始します。
4. 作業が完了したら、レポートを確認します。

## 概要と次のステップ

ワークフローに再利用可能な専門エージェントを追加し、その作業を確認しました。このレッスンでは、次の作業を行いました。

- カスタム エージェントが指示、スキル、MCP ツールと連携する仕組みを確認しました。
- 再利用可能な品質保証プロファイルを作成して確認しました。
- QA エージェントを選択し、フィルター issue に照らして調査結果を確認しました。

実装、スキル更新、QA プロファイル、テスト、検証レポートがレビュー可能な状態になりました。次は、[これらを機能 PR に統合し、Agent Merge を使用][next-lesson]します。

## リソース

- [Copilot CLI 用カスタム エージェントを作成する][create-agents]
- [カスタム エージェントの設定][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
