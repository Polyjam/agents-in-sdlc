---
title: "レッスン 8 - 機能 PR を作成してマージする"
description: "フィルター機能、指示、スキル更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルター機能の実装、指示の更新、スキル更新、品質保証 (QA) プロファイル、テストが 1 つのブランチに保存されました。これらをまとめて確認し、Pull Request を作成します。星評価の Pull Request (PR) は自分でマージしましたが、今回は **Agent Merge** に処理を任せます。

> [!NOTE]
> 通常は、フィルター機能、指示の更新、スキル更新、QA エージェントを複数の PR に分割します。ワークショップを効率化するため、フィルター機能と品質ワークフローを 1 つの会話とブランチにまとめ、この PR に含めます。

このレッスンでは、次の作業を行います。

- Agent Merge の概要と、マージ ライフサイクルを自動化する仕組みを学習します。
- 機能の全変更と検証証拠を確認します。
- フィルター機能の PR を作成します。
- レビュー後に Agent Merge を有効化し、PR がマージされたことを確認します。

## シナリオ

フィルター ワークフロー全体を通して、Copilot を使用して機能の計画、実装、検証を行いました。残りの PR 作業を自動化しつつ、マージの承認権限は開発者が保持できるようにしたいと考えています。

## Agent Merge の概要

**Agent Merge** は、Pull Request のマージに必要な残りの作業を自動化します。有効にすると、Copilot は失敗中の継続的インテグレーション (CI) チェックの修復、レビュー コメントへの対応、必要に応じたリベースを行い、リポジトリで許可されている場合は GitHub の自動マージを有効化します。

これまで、**Merge pull request** は自分で選択していました。Agent Merge にこの責任を委任できます。作業内容を確認し、準備が完了していることを判断してから Agent Merge を有効化してください。

## Agent Merge で PR を管理する

コードがすべて作成できたので、まとめて確認し、PR を作成して、Agent Merge に残りの処理を任せましょう。

1. Codespace に戻ります。
2. `/agent` を入力してエージェント ダイアログを開きます。
3. オプション一覧から **Default** を選択し、<kbd>Enter</kbd>キーを押します。
4. `/pr create` コマンドを使用して新しい PR を作成します。
5. `/pr agentmerge` を使用して Agent Merge を有効化します。
6. Copilot が PR の継続的インテグレーション処理を監視します。すべて成功すると、マージを実行します。
7. `"PR #14 was squash-merged successfully."` に似た Copilot のメッセージが表示されることを確認します。

> [!IMPORTANT]
> Agent Merge では、必須の承認、ブランチ保護、マージ キュー、リポジトリ設定、権限の不足はバイパスされません。ブロックされた場合は、報告された理由を確認し、リポジトリで許可されている場合は、レビュー済みのマージを手動で完了してください。

## 概要と次のステップ

コード生成、テスト、コード検証、Pull Request 処理など、開発プロセスの一部を自動化しました。具体的には、次の作業を行いました。

- Agent Merge の概要とマージ ライフサイクルの自動化方法を学習しました。
- 機能の全変更と検証証拠を確認しました。
- フィルター機能の PR を作成しました。
- レビュー後に Agent Merge を有効化し、PR がマージされたことを確認しました。

次は、コンテキスト、モデル、セッション共有、オプションのクラウド委任に使用できる[Copilot CLI の便利なスラッシュ コマンド][next-lesson]を確認します。

## リソース

- [Copilot CLI で Pull Request を管理する][manage-prs]
- [Copilot CLI コマンドリファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
