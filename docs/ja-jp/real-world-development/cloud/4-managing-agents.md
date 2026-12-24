---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

ここまでの演習で、ユーザー エクスペリエンスの改善と機能追加を目的とした 3 つのタスクを Copilot cloud agent に依頼しました。Cloud agent は非同期かつ自律的に動作しますが、タスクの進捗を監視することも重要です。

Cloud agent に割り当てたタスクを管理するツールは複数あります。GitHub.com の[エージェント ページ][agents-page]もその 1 つです。この Mission control では、オープンなプル リクエスト (PR) があるすべてのエージェント タスクを確認できます。実行された操作を調べたり、進行中のセッションを誘導したりできます。

このレッスンでは、次の内容を学習します。

- エージェント ページで cloud agent のタスクを監視する。
- 進行中のセッションを誘導し、機能の追加を依頼する。

## シナリオ

エージェントに高コントラスト モードの作成を依頼した後、チームはこの機会にライト モードも追加するとよいと考えました。サイトのスタイルを更新し、切り替え機能を追加する作業はすでに進行中のため、ライト モードも含めることにしました。高コントラストに加えてライト モードも追加するよう、エージェントの作業を誘導します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状態を確認しましょう。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メイン ペインと左側のペインにあるタスクの一覧を確認します。Copilot に割り当てた次のタスクなどが表示されます。
    - コードベースのドキュメントを更新する。
    - ゲームを変更するための API を生成する。
    - Web サイトに高コントラスト モードを追加する。
3. 実行中のタスクを 1 つ選択し、Copilot が実行した操作を確認します。次のような内容が表示されます。
    - リポジトリからコードをチェックアウトする。
    - Copilot が作業する環境を作成する。
    - MCP サーバーを設定する。
    - 割り当てられたタスクを完了するためにさまざまな手順を実行する。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や進め方によって異なります。

4. 右側に表示されるプル リクエスト (PR) ペインも確認します。PR と変更されたファイルが表示されるため、作業をさらに監視できます。

## Cloud agent を誘導する

実行中のタスクを確認できたので、高コントラスト モードの作業中にライト モードも追加するよう Copilot に依頼します。

1. 高コントラスト モードの追加に関するセッションを選択します。タイトルは Copilot が付けた名前と作業状況によって異なります。

    ![Mission control に表示されたアクセシビリティ セッション。](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業が始まるまで数分間セッションを確認します。次のようなメッセージが表示されたら、作業が始まっています。
3. **Steer active session while Copilot is working** ダイアログに、次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Agents ページで、Copilot が作業中のアクティブ セッションを誘導するダイアログが強調表示された画面。](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業計画に含めたことを確認します。

## Copilot に作業を続けてもらう

これまでと同様に、Copilot は更新されたタスクに取りかかります。メッセージを送信した時点で実行していた手順が完了すると、新しい依頼を作業に取り入れます。

今回も完了まで数分かかります。その間に、ここまでに学んだ内容を振り返りましょう。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent のタスクを監視、誘導する中心的な場所である Copilot agents ページを確認しました。この Mission control で、進行中と完了済みのすべてのタスクを追跡し、作業内容をレビューし、進行中のタスクの範囲を変更したり、追加の指示を与えたりできます。

次の内容を学習しました。

- Mission control とエージェント ページで cloud agent のタスクを監視する。
- 進行中のセッションに依頼を追加し、機能を拡張する。

Copilot がアクセシビリティ機能を実装している間に、Copilot が作成したプル リクエストの[反復的な改善][next-lesson]に進みます。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復的に改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
