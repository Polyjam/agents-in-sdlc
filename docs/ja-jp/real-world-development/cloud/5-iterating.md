---
title: "演習 5: GitHub Copilot の作業を反復的に改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー エクスペリエンスの改善と機能追加を目的に、GitHub Copilot と複数のタスクに取り組みました。コードへのドキュメント追加、デザイン チームが改善を重ねるための関連ゲーム機能、高コントラストとライト モードの切り替えを含むアクセシビリティ機能を Copilot に依頼しました。コードの変更を確認し、必要に応じて Copilot にフィードバックを送り、作業を改善しましょう。

### シナリオ

これまで何度も説明したように、生成 AI を導入してもソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスに沿って作業します。チームによるレビューを有効にする前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能について GitHub Copilot が提案した変更を確認します。

## セキュリティと GitHub Copilot cloud agent

Copilot cloud agent は監督なしで非同期にタスクを実行するため、安全を保つためにいくつかの制約が設けられています。

- Copilot はリポジトリへの読み取りアクセスのみを持ち、コード変更に使うブランチに対して**のみ**書き込みアクセスを持ちます。
- Cloud agent は GitHub Actions 内で実行され、独立した一時的な作業環境を作成します。
- GitHub Actions のワークフローを実行するには、人間による承認が必要です。
- [外部リソースへのアクセスはデフォルトで制限されています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。MCP サーバーも対象です。

## 生成されたドキュメントをレビューする

GitHub Copilot cloud agent が作成した最初のプル リクエスト (PR)、つまりコードへのドキュメント追加を確認します。GitHub.com の標準的な PR インターフェイスを使います。

> [!NOTE]
> PR を確認するとき、GitHub Copilot がファイアウォールによってブロックされたという警告が表示される場合があります。Copilot は外部リソースや外部 MCP サーバーへの呼び出しなどへのアクセスがデフォルトで制限されているため、これは**想定どおり**です。必要に応じて、[Copilot cloud agent のファイアウォールをカスタマイズまたは無効化][agent-firewall]できます。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を選択して、プル リクエストの一覧を開きます。
3. **Add missing documentation** など、ドキュメントの追加を示すタイトルのプル リクエストを開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、プル リクエストには **[WIP]** が表示されます。その場合は Copilot が作業を完了するまで待ちます。数分かかる場合があるため、休憩したり、ここまでに学んだ内容を振り返ったりしてください。

4. プル リクエストの準備ができたら、**Files changed** タブを選択して変更を確認します。

    ![Files changed タブ。](../../../_images/shared-pr-files-changed.png)

5. 新たに追加された TSDoc コメントなど、更新されたコードを確認します。実際の変更内容は状況によって異なります。

    変更を確認しながら、TSDoc コメント、TypeScript の規約、コメント ヘッダーを確認します。これらは演習 2 の冒頭で確認したカスタム指示ファイルに基づいています。

6. 更新内容をレビューし問題がなければ、**Conversation** タブに戻って下にスクロールします。
7. ワークフローの実行承認を待っていることを示すインジケーターが表示されます。
8. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows。](../../../_images/shared-approve-workflows.png)

9. プル リクエストのチェック セクションで、ワークフローがキューに追加されたことを確認します。すべて順調であれば、単一の Astro アプリのプロジェクト チェックが成功します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

プル リクエストで Copilot とやり取りする方法は、一方向だけではありません。チーム メンバーと同じように、プル リクエストのコメントやコードのインライン コメントで Copilot にメンションできます。Copilot はコメントを確認して、新しいセッションを開始し、対応します。結果は確率的に変わるため、決まった依頼文はありません。たとえば、次のような変更を依頼できます。

- 各コード ファイルの先頭に、ファイルの役割を簡潔に説明するコメント ヘッダーを追加する。
- TypeScript ファイルと Astro ファイルに TSDoc コメントを追加する。
- Astro アプリの構成を説明する README を作成する。

1. 上記の例などを使って、コードベースに追加したいドキュメントの変更をコメントで依頼します。ほかのユーザーと同じように **@copilot** をメンションします。
2. **View Session** を選択し、Copilot の作業を確認します。Copilot が変更のために新しいセッションを開始したことを確認します。
3. **Back to pull request** を選択すると、プル リクエストに戻れます。

    ![Back to pull request。](../../../_images/ex7-back-to-pr.png)

4. Copilot が変更を完了すると、プル リクエストに新しいコミットが表示されます。
5. **Files changed** タブを選択して変更を確認します。

満足できるまで反復して改善できます。問題がなければ、PR をドラフトからレビュー可能な状態に変更し、`main` ブランチにマージします。

![PR をレビュー可能な状態に変更する操作。](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する Issue に対して Copilot が作成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** などのタイトルの PR を選択します。
4. **Files changed** タブを選択して、生成されたコードをレビューします。
5. 変更をレビューし問題がなければ、**Conversation** タブに戻って下にスクロールします。
6. ワークフローの実行承認を待っていることを示すインジケーターが表示されます。
7. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows。](../../../_images/shared-approve-workflows.png)

8. プル リクエストのチェック セクションで、ワークフローがキューに追加されたことを確認します。すべて順調であれば、単一の Astro アプリのプロジェクト チェックが成功します。完了まで数分かかる場合があります。
9. **オプション:** Codespace でこのブランチに切り替えて、関連ゲーム機能を手動でテストできます。Codespace に移動し、ターミナルを開き、次のコマンドを実行します (`<branch-name>` は Copilot が作成したブランチ名、たとえば **copilot/fix-8** に置き換えます)。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot が関連ゲーム機能を実装しました。これまでと同様に、変更の依頼を追加して、Copilot cloud agent と反復的に作業できます。たとえば、表示する関連ゲームの数を調整したり、コメント ヘッダーと TSDoc コメントを追加したりできます (この Issue はカスタム指示を更新する**前に**割り当てたことを思い出してください)。前の PR と同じように、**Conversation** タブにコメントを追加すれば Copilot に伝わり、新しいセッションが開始されます。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ カスタム エージェントを使って実装したアクセシビリティ機能を確認します。この PR には、演習 3 で割り当てた高コントラスト モードと、演習 4 で Mission control から依頼したライト モードが含まれているはずです。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** などのタイトルの PR を選択します。

> [!NOTE]
> Copilot がまだ作業中の場合、プル リクエストには **[WIP]** が表示されます。その場合は Copilot が作業を完了するまで待ちます。数分かかる場合があります。

4. **Files changed** タブを選択して、生成されたコードをレビューします。
5. 実装を確認し、特に次の点に注意します。
   - モードを切り替える UI コンポーネント
   - ユーザー設定の保存に使う local storage
   - 高コントラストとライト モード向けの CSS やスタイル変更
   - アクセシビリティ属性 (ARIA ラベル、キーボード操作など)
   - モードの切り替えを管理する JavaScript/TypeScript コード

6. 変更をレビューし問題がなければ、**Conversation** タブに戻って下にスクロールします。
7. ワークフローの実行承認を待っていることを示すインジケーターが表示されます。
8. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows。](../../../_images/shared-approve-workflows.png)

9. プル リクエストのチェック セクションで、ワークフローがキューに追加されたことを確認します。すべて順調であれば、単一の Astro アプリのプロジェクト チェックが成功します。完了まで数分かかる場合があります。
10. **オプション:** Codespace でこのブランチに切り替えて、アクセシビリティ機能を手動でテストできます。Codespace に移動し、ターミナルを開いて、次のコマンドを実行します (`<branch-name>` は Copilot が作成したブランチ名に置き換えます)。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    次にアプリケーションを起動し、ブラウザーで高コントラストとライト モードの切り替えをテストして、ページを再読み込みしても設定が保持されることを確認します。

アクセシビリティ カスタム エージェントが、アクセシビリティのベスト プラクティスに沿った機能の実装を Copilot にガイドしたことを確認します。アクセシビリティに関する懸念や改善点があれば、前の PR と同様に、コメントで **@copilot** に更新を依頼できます。

## オプションの演習 — 委任を続ける

Cloud agent は、実際のバックログ項目を割り当て、その間に別の作業を進める方法として効果的です。習慣として身につけるため、リポジトリにいくつか Issue を追加して Copilot に割り当ててみましょう。たとえば次のような作業があります。

- ゲーム詳細ページに支援者向けの関心フォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データ アクセス ヘルパーに入力検証とエラー処理を追加する。

## まとめ

Cloud agent のハーネスを完了しました。これらのレッスンを通じて、次の内容を学びました。

- **このリポジトリに含まれるカスタム指示ファイルを確認し、後で cloud agent の出力への影響を確認できるようにしました。**
- **Issue を Copilot cloud agent に割り当て、環境の準備、計画、非同期の実行を確認しました。**
- **アクセシビリティ用のカスタム エージェントを作成して使用し、高コントラストとライト モードの切り替えを追加しました。**
- **Copilot agents ページを Mission control として使い、進行中のアクセシビリティ セッションを監視、誘導しました。**
- **Copilot cloud agent のプル リクエストをレビューして改善し、@copilot に変更を依頼し、ワークフローを承認しました。**

## レビューと次のステップ

Cloud agent のハーネスを完了しました。さらに学習を続ける場合は、ほかのハーネスでここまでの内容を発展させられます。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE から Copilot Chat の agent mode と MCP 統合を試します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan と Autopilot モード、agent skill、カスタム QA エージェント、Playwright MCP、Agent Merge、cloud agent に戻るオプションの `/delegate` ブリッジを使って、ターミナルから 2 つの変更をレビュー、デリバリーします。

自分のリポジトリで、次の作業も試してみましょう。

- リファクタリングやテスト カバレッジの Issue を cloud agent に割り当てる。
- ほかの分野向けにカスタム エージェントを作成する。
- 別の技術スタック向けに `copilot-setup-steps.yml` を設定する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot エージェントについて][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローに関するベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent のファイアウォールを設定する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
