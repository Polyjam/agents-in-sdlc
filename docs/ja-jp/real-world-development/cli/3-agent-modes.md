---
title: "レッスン 3 - エージェント モード: Plan と Autopilot"
description: "Plan モードでアプローチを合意し、Autopilot モードでフィルター機能を作成し、Interactive モードで結果を確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

小さな機能は追加できましたが、大きな変更にはより堅牢なプロセスが必要です。GitHub Copilot CLI は組織の既存フローと連携するよう設計されているため、適切なものを適切な方法で作成できます。これは、issue を起点に機能を作成し、コードが有効であること、機能が期待どおりに動作することを確認し、最後にマージするという、エージェント主導の一般的な開発プロセスを追う一連のレッスンの第 1 回です。

> [!NOTE]
> 機能ワークフローを進める間は、同じ会話とブランチを引き続き使用します。通常はファイルの種類ごとに別のブランチや PR を使用しますが、ここではワークショップのコア概念に集中できるよう作業を簡略化します。

このレッスンでは、次の作業を行います。

- GitHub issue を起点に新しい Copilot の会話を開始します。
- Plan モードで要件を定義します。
- Autopilot モードで新しい機能を実装します。
- コードをレビューします。
- 転送されたブラウザーで機能を手動検証します。

機能の作成を続けると、リポジトリの指示を更新し、既存の `quality-checks` スキルをカスタマイズし、MCP による検証を追加し、QA エージェントを作成し、機能の PR を作成します。

## シナリオ

Tailspin Toys のカタログは増え続けており、利用者はカテゴリと発行元でゲームを絞り込む必要があります。バックログ issue に機能の概要はありますが、カテゴリの組み合わせ方などの詳細は、コーディング前に合意が必要です。Plan モードで判断を確定し、Autopilot モードで範囲を限定した実装を承認します。

## 背景

AI コーディング エージェントを開発フローに導入しても、基本は変わりません。むしろ重要性が高まります。多くの開発者は次のようなフローに従います。

1. 対処すべき内容を記した issue を起点に作業を開始します。
2. 作成する内容の計画を立てます。
3. コードを作成してレビューします。
4. テストを実行してコードを検証します。
5. 新しい機能を手動で検証します。
6. Pull Request (PR) を作成します。
7. コードのレビューと継続的インテグレーションの成功を確認し、コードをマージします。

> [!NOTE]
> チームや Organization により詳細は異なりますが、多くは上記の流れの一形態です。

この標準的なアプローチに従うことで、AI が生成したコードが要件を満たし、手作業で作成したコードと同じ検査プロセスを通ることを確認できます。

## 会話モード

**会話モード**は、エージェントに与える自律性の度合いを制御します。<kbd>Shift</kbd>+<kbd>Tab</kbd>でモードを切り替えます。

- **Interactive**: ユーザーとエージェントが協力します。エージェントは変更案を提示し、次の操作を進める前に入力を待ちます。
- **Plan**: エージェントが最初に計画を作成し、プロジェクト ファイルの編集は行えません。
- **Autopilot**: エージェントがコード作成、テスト実行、反復を行い、タスクを完了します。

まず Plan モードで計画をレビューし、続いて Autopilot モードで実装します。

## issue を起点にする

フィルター機能の作成を開始する前に、Codespace に戻り、リポジトリとターミナルの準備を確認します。

1. Codespace に戻ります。停止している場合は、続行前に再起動します。
2. 星評価の PR がマージ済みであることを確認します。
3. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux)を押します。
4. `main` を更新し、フィルター作業用のブランチを作成します。

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Copilot CLI を起動します。

   ```bash
   copilot --yolo
   ```

6. <kbd>Tab</kbd>キーを 2 回押して **Issues** タブを開きます。
7. <kbd>A</kbd>キーを押して、すべての issue を表示します。
8. 矢印キーで、**Allow users to filter games by category and publisher**というタイトルの issue を選択します。
9. <kbd>C</kbd>キーを押して issue をプロンプトに追加し、**Session** タブに戻ります。

プロンプトの先頭に `#7`（または類似の番号）が表示されます。`#` を使用すると、GitHub の issue または Pull Request (PR) をコンテキストに追加できます。

## フィルター機能を計画する

計画を立てると、Copilot に作業を引き渡す前に、機能の実装方法やタスクの進め方を定義できます。複雑な作業では計画に時間をかけることをお勧めします。Plan モードに切り替えて、Copilot に計画を作成させましょう。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd>を押して Plan モードに切り替えます。プロンプトの下にあるモード表示が **Plan** になっていることを確認します。
2. 前の手順で追加した issue 参照の後に、次のプロンプトを入力します。

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot が計画の作成を開始します。まずプロジェクトを調査し、最適な方法を決定します。

3. 設定したフィルター機能の動作について Copilot から質問される場合があります。希望する方針に基づいて回答します。正解は一つではありません。
4. 計画が完了したら、<kbd>Control</kbd>+<kbd>E</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux)を押して計画を展開します。
5. 上下にスクロールして計画を確認します。
6. 設定した方針と一致しない部分があれば、Copilot に計画の修正を依頼します。

## Autopilot を承認する

計画を作成して確認できたので、実装に移ります。Copilot に作業を任せましょう。

Autopilot を使用すると、タスク完了と判断できるまで Copilot が問題に取り組みます。

1. **Accept plan and build on autopilot (recommended)** または、インストールされているバージョンで同様のラベルが付いたオプションを選択します。
2. プロンプトの下にあるモード表示が **Autopilot** になっていることを確認します。
3. Copilot が計画に従って反復し、コードを生成し、テストを実行する様子を確認します。

> [!NOTE]
> 承認するとすぐに実装が開始されるため、最初に計画を確認してください。Copilot が依存関係の不足やポート競合を報告した場合は、チェックが完了したものとして扱う前にセットアップの問題を解決してください。

## 実装をレビューして検証する

コードが生成されたら、他のコードと同様にマージ前にレビューします。コードを確認するとともに、サイトを実行して動作を確認しましょう。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd>を押して Interactive モードに切り替えます。モード表示に **Plan** または **Autopilot** が表示されていないことを確認します。
2. `/diff` を入力し、フィルターの実装とテストを確認します。
3. 結果を issue および計画中に決定した内容と比較します。
4. コードのレビューが完了したら、<kbd>Esc</kbd>を押して差分表示を終了します。
5. プロジェクトのチェックの出力を確認し、Copilot に失敗の解決を依頼します。

## 新しい機能を確認する

コードが正常に見えても、実行できますか。前回と同じようにアプリを起動し、Codespaces の転送ポート経由でサイトを開きましょう。

1. Copilot にアプリの起動を依頼します。

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces がポート `4321` を利用可能になったことを報告したら、**Open in Browser** を選択します。
3. カテゴリフィルター、発行元フィルター、および計画で合意した組み合わせを試します。
4. リセット動作と結果がない場合の動作が issue および決定事項と一致することを確認します。
5. Codespace に戻り、Copilot に起動した開発サーバーの停止を依頼します。

## 概要と次のステップ

会話モードを使い分けて機能を作成し、確認しました。このレッスンでは、次の作業を行いました。

- GitHub issue を起点に新しい Copilot の会話を開始しました。
- Plan モードで要件を定義しました。
- Autopilot モードで新しい機能を実装しました。
- コードをレビューしました。
- 転送されたブラウザーで機能を手動検証しました。

次に、コードが文書化された方法に従うようにするため、[カスタム指示を使用][next-lesson]してコード生成を詳しく確認します。

## リソース

- [GitHub Copilot CLI の Autopilot][autopilot]
- [Copilot CLI コマンドリファレンス][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
