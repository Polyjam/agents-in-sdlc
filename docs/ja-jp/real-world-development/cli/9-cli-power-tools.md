---
title: "レッスン 9 - GitHub Copilot CLI のスラッシュコマンド"
description: "コンテキスト管理、モデル選択、セッション共有、オプションのクラウド委任に使用するスラッシュコマンドを確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

優れた CLI ツールと同様に、GitHub Copilot CLI は操作用のスラッシュコマンドを多数備えています。これらのコマンドは高度な機能、内部情報、追加の設定オプションを公開します。すでに `/diff`、`/mcp`、`/skills`、`/agent`、`/pr`などのコマンドを使用しました。ここでは、ほかの便利なコマンドをいくつか確認します。

このレッスンでは、次の作業を行います。

- `/context` と `/compact` を使用して、Copilot の会話コンテキスト管理を確認します。
- `/model` を使用して利用可能なモデルを確認します。
- `/share` によるセッションのエクスポートまたは共有方法を学習します。
- 並列作業、worktree、クラウド エージェントへの委任に使用するオプション コマンドを確認します。

## シナリオ

CLI のコア ワークフローを完了しました。次はコンテキスト管理、モデル切り替え、セッション共有、オプションで [Copilot cloud agent][about-cloud-agent]への作業委任など、追加の機能を確認します。

## Copilot CLI コンテキストを確認する

大規模または複雑なタスクを扱う場合、モデルの最大コンテキスト ウィンドウに達することがあります。Copilot CLI は必要に応じて会話を自動的に圧縮し、スラッシュコマンドで確認または手動で圧縮できます。

1. Codespace に戻り、まだ Copilot CLI を開いていない場合はリポジトリのルートから起動します。
2. 次を入力します。

   ```plaintext
   /context
   ```

3. モデル、現在のトークン使用量、およびコンテキストがシステム指示、ツール、メッセージ、空き領域にどのように分割されているかを確認します。
4. 会話を圧縮します。

   ```plaintext
   /compact
   ```

5. `/context` を再度入力し、結果を比較します。会話がすでに小規模な場合、大きな変化はないことがあります。

> [!NOTE]
> Copilot CLI はコンテキスト ウィンドウがいっぱいになると会話を自動的に圧縮します。圧縮のタイミングを選択する場合は `/compact` を使用します。無関係なタスクに切り替え、新しい会話を開始する場合は `/clear` または `/new` を使用します。

## モデルを選択する

モデルごとに得意分野が異なり、開発者ごとに好みも異なります。Copilot CLIでは、使用するモデルを一覧表示して選択できます。

1. 次を入力します。

   ```plaintext
   /model
   ```

2. 利用可能なモデルと使用情報を確認します。
3. 現在のモデルを維持するか、別のモデルを選択するか、<kbd>Esc</kbd>キーを押して一覧を閉じます。

## セッションを共有する

チームで協力し、学習内容を共有することは、AI ツールの使い方を改善するのに役立ちます。`/share` コマンドは、セッションを Markdown または HTML ファイルへエクスポートし、共有リンクを作成し、GitHub gist として公開できます。

1. `/help` を入力し、インストールされているバージョンの `/share` オプションを確認します。
2. このセッションを共有する場合は、ニーズに合った宛先を選択します。ローカルへの Markdown エクスポートには `/share file` などがあります。
3. エクスポートした内容を他のユーザーへ送信したり公開したりする前に確認します。セッション エクスポートには、プロンプト、応答、プロジェクトの詳細が含まれる場合があります。

リンクや gist の公開はオプションです。チームが共有する予定のないリポジトリや会話の内容は公開しないでください。

## オプション: スケールアウトまたは委任

ワークショップのコア部分は完了しました。Copilot CLI には、より大規模なタスク向けのコマンドもあります。

- `/fleet` は、独立したサブタスクをサブエージェントに分割し、並列実行できます。
- `/worktree` は、別のタスク用に分離された Git worktree を作成できます。
- `/delegate` は、タスクを非同期で動作し Pull Request を作成する場合がある Copilot cloud agent に委任できます。

これらのコマンドは追加の worktree またはリモート作業を発生させる可能性があるためオプションです。試す前に、スコープが明確な新しいタスクを開始し、通常のワークフローで結果を確認してください。非同期エージェント作業を詳しく確認する場合は、[cloud agent ワークショップ][cloud-workshop]へ進んでください。

## 概要と次のステップ

Copilot CLI のスラッシュコマンドを使用すると、設定の変更、セッション共有、内部の動作確認ができます。このレッスンでは、次の作業を行いました。

- `/context` と `/compact` を使用して、Copilot の会話コンテキスト管理を確認しました。
- `/model` を使用して利用可能なモデルを確認しました。
- `/share` によるセッションのエクスポートまたは共有方法を学習しました。
- 並列作業、worktree、クラウド エージェントへの委任に使用するオプション コマンドを確認しました。

ほかにも多くのスラッシュコマンドがあり、確認できる内容もたくさんあります。最後に、[学習内容の振り返り][next-lesson]と、学習を続けるための次のステップを確認しましょう。

## リソース

- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI のコンテキスト管理][context-management]
- [Copilot cloud agent について][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
