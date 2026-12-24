---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI ワークフロー、2 件の Pull Request、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

継続的な Tailspin Toys ワークフロー全体で GitHub Copilot CLI を使用しました。具体的には、次の作業を行いました。

- Codespace を準備し、Copilot CLI をインストールし、プロジェクトを確認し、用意されたフィルター issue を見つけました。
- 星評価を追加し、転送されたブラウザーで結果を確認し、最初の Pull Request (PR) を手動でマージしました。
- フィルター issue を起点に、Plan モードでアプローチを定義し、Autopilot モードで作成し、Interactive モードで確認しました。
- カスタム指示でエージェントをガイドし、既存の `quality-checks` スキルをカスタマイズして、単体テスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルター機能を確認しました。
- QA カスタム エージェントを作成して選択し、要件、カバレッジ、スキルの結果、ブラウザーによる証拠を評価しました。
- フィルター機能の全変更を確認し、フィルター PR で Agent Merge を承認しました。
- コンテキスト、モデル、共有、オプションのクラウド委任に使用するスラッシュコマンドを確認しました。

## 作成した成果

ワークショップには、更新済みの `main` から作成した 2 つの PR マイルストーンがあります。

1. **星評価:** 既存の `starRating` と、ゲームカードに明示的な未評価状態を表示します。
2. **フィルター機能と品質ワークフロー:** フィルター機能を実装し、指示を更新して機能に適用し、`quality-checks` レポートをカスタマイズし、QA プロファイルを作成し、関連テストを追加します。

フィルター機能の計画から PR 作成まで、同じ会話とブランチを使用しました。ワークショップを効率化するため、この作業を 1 つの PR に統合しました。

## 検証方法の種類

コードは複数の方法で確認しました。自動テスト、自分によるブラウザー確認、MCP を使用した Copilot のブラウザー確認です。`quality-checks` スキルは単体テスト、lint、型チェックを実行し、新しい形式でレポートしました。QA は要件とテスト カバレッジの確認に加え、これらの結果をまとめました。

追加したテストは実際の不足を埋める必要があります。新しいテストが不要な QA 実行でも正しい場合があります。マージを承認する前にコードと証拠を確認し、変更による影響がある証拠は更新してください。

## ベスト プラクティス

Copilot に提供するコンテキストとツールが作業の質を左右します。このワークショップでは、指示、スキル、QA プロファイル、MCP サーバーを更新しました。これらのカスタマイズは会話間で再利用し、チームのニーズに合わせて調整してください。指示は規約を設定し、スキルは反復可能なタスクを記述し、カスタム エージェントは専門的な役割を定義し、MCP サーバーは外部ツールを接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに応じて**モードとモデル**を合わせてください。アプローチを検討する場合は **Plan**、集中した変更に進行状況を確認しながら取り組む場合は **Interactive**、スコープが明確なタスクには **Autopilot** を使用します。定型的な編集には高速なモデル、複雑な作業には高性能なモデルを選択します。

インフラストラクチャと同じくらいコンテキストも重要です。*何を*作りたいのか、*なぜ*必要なのか、*どのように*作るのかを明確に伝えることで、出力に大きな影響があります。

## その他の確認項目

コア ワークフローを確認しました。ほかにも確認しておく価値がある CLI 機能があります。

- `/review`でコード レビュー エージェントに変更の分析を依頼します。
- `/rubber-duck`で問題を一緒に検討し、別の視点を得ます。
- `/fleet`で独立したサブタスクを並列に調整します。
- `/worktree`で別のタスクを分離します。
- `/delegate`でタスクを Copilot cloud agent に委任します。

## 次のステップ

ツールの使い方を上達させる最善の方法は、継続して使用することです。本番コード、趣味のコード、長年作りたいと思っていた小さなアプリなどに使用してください。チームに学習内容を共有し、チームの学習内容からも学びましょう。また、ドキュメントも確認してください。

ターミナルから Tailspin Toys を拡張する場合は、オプションの [Foundry Backer Conciergeシリーズ][foundry]へ進んでください。ほかの環境との違いを確認する場合は、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または[Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLIについて][about-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Pull Request を管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
