---
title: "演習 2 - Copilot エージェント モードで新しい機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションへの最小限の更新でも、複数のファイルの更新やテスト実行などの操作が必要になることが一般的です。開発者は通常、必要なファイルをすべて特定し、変更し、テストを実行し、デバッグし、漏れていたファイルを見つけて再度更新するなど、一連の作業を繰り返します。

ここで Copilot エージェント モードが役立ちます。

Copilot エージェント モードは、IDE 内でより自律的に動作します。開発者と同じように、既存のプロジェクト構造の調査から始め、必要な更新を行い、テストなどのタスクを実行し、検出した問題を自動修正します。エージェント モードを使用してサイトに新しい機能を追加する方法を確認します。

> [!NOTE]
> エージェント モードと cloud agent は似た名前ですが、異なるタイプの体験向けに作成されています。エージェント モードは IDE 内でタスクを実行し、高速なフィードバックと対話を可能にします。cloud agent はチーム メンバーのように非同期で動作し、issue や Pull Request を通じて対話する共同開発者として設計されています。

この演習では、次の方法を学習します。

- Copilot エージェント モードがプロジェクトを調査し、関連ファイルを特定し、連携した変更を行う方法
- GitHub Copilot エージェント モードが UI とデータ レイヤー全体にわたって新機能を実装する方法
- マージ前に Copilot エージェント モードが生成した変更とテストを確認する方法

## シナリオ

ゲームの一覧が増えるにつれて、利用者がカテゴリと発行元で絞り込めるようにします。前の演習ですでに発行元ヘルパーを追加したので、残るデータ レイヤー、UI、テストの作業を Copilot エージェント モードで完了します。

## Tailspin Toys Web サイトを実行する

変更を加える前に、Tailspin Toys サイトを確認して現在の機能を理解しましょう。

このサイトは、開発者向けテーマのボードゲーム向けクラウドファンディング プラットフォームです。ゲームの一覧表示と詳細情報の表示ができます。サイトは単一の Astro アプリで、ビルド時にページを静的 HTML としてレンダリングします。ページは frontmatter 内から Drizzle ORM 経由でローカル SQLite データベースを直接照会します。別のバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータ アクセス ヘルパーは `src/lib/` に配置し、対話機能は標準 DOM API を使用した小さくスコープを限定した Astro `<script>` で追加します。

### Web サイトを起動する

Web サイトの実行を簡略化するため、単一の Astro 開発サーバーを起動する `npm run dev` タスクが用意されています。GitHub Codespace で次の手順に従って実行します。

1. codespace に戻ります。前の演習の後は `main` に戻っているはずです。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux)を押して Codespace 内で新しいターミナル ウィンドウを開きます。
3. フィルター作業用の新しいブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行して Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーの準備が完了すると、次のような URL を示すバナーが表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321`を開くダイアログが表示された場合は、**x** を選択して閉じてください。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux)を押しながら、ターミナルの Astro サーバー アドレス `http://localhost:4321` を選択してサイトを開きます。

> [!NOTE]
> Codespace を使用する場合、Codespace ターミナルから localhost URL のリンクを選択すると、`https://<your-codespace-name>-4321.app.github.dev/`へ自動的にリダイレクトされます。これは codespace へのプライベート トンネルで、Web サーバーがホストされています。

### Web サイトを確認する

Web サイトが起動したら、機能を確認できます。主な機能は次のとおりです。

- **Home Page**: タイトル、画像、説明付きのボードゲーム一覧を表示します。
- **Game Details Page**: ゲームを選択すると、タイトル、説明、発行元、カテゴリなどの詳細を表示するページへ移動します。

## Copilot を使用してバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を開始する前に、codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習ごとに異なります。重要な箇所は各手順で示します。

Web サイトの初期実装は機能していますが、新しい機能を追加して強化します。まずバックログを確認しましょう。テンプレートからプロジェクトをセットアップすると issue のバックログが自動作成されるため、GitHub Copilot に一覧表示を依頼します。

1. チャットビューのエージェント ドロップダウンから **Agent** を選択します。**Agent** エージェントはファイル間の変更を計画し、ターミナル コマンドを実行し、ツールを呼び出して自律的に作業します。

   ![チャットビューのエージェント ピッカーを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデルの一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> ワークショップの作成者は特定のモデルを推奨しているわけではありません。このワークショップの作成時に Claude Sonnet 4.5 を使用したため、手順に含めています。提案が比較的一貫していることが望ましいですが、LLM は確率的なため、ワークショップ記載の内容と提案が異なる場合があります。これは通常で想定される動作です。

> [!NOTE]
> LLM は確率的なため、Copilot が異なる MCP コマンドを使用する場合がありますが、タスクは完了できるはずです。

3. 次のプロンプトを Copilot に送信し、issue のバックログを確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、すべての issue を一覧表示するコマンドを実行します。
5. 生成された issue 一覧を確認します。

Copilot は利用者に最も役立つものを基準に、項目を優先順位付けします。

## 指示ファイルを確認する

エージェントにコード生成を開始させる前に、作業のコンテキストを Copilot に提供する指示ファイルを確認します。[ユーザー インターフェイス (UI)][ui-instructions]ファイルを使用し、サイトへの機能追加方法に関するコンテキストを取得します。

1. codespace の `.github/instructions/ui.instructions.md`に移動します。
2. 機能追加の全体的なガイダンスを確認します。次の内容が含まれます。
   - アーキテクチャの概要
   - コンポーネント設計、テスト可能性、アクセシビリティの原則
   - Astro、Tailwind CSS、Drizzle などのファイルタイプ向け指示ファイルへのリンク

> [!TIP]
> 指示ファイルでは、ほかの指示ファイルやプロジェクト内ファイルを参照できます。パスは指示ファイルの位置からの相対パスです。これにより指示を再利用可能な小さな単位に分割し、コード生成時に参照する例やテンプレートを提供できます。

## フィルター機能を実装する

フィルター機能を完成させるには、アプリケーションに少なくとも次の 3 種類の更新が必要です。

- データ レイヤー（`src/lib/`）の残りのフィルター ロジックを追加または改良する
- フィルター動作のテストを追加または更新する
- ゲーム一覧ページを更新してフィルター UI を追加する

また、マージ前にすべてのテストを実行し、成功させる必要があります。Copilot エージェント モードがこれらのタスクを実行できます。機能を追加しましょう。

1. 現在の Copilot 会話を続けるか、**New Chat** を選択して新しい会話を開始します。
2. **Add Context**、**Instructions**、**ui** の順に選択して指示ファイルを指定します。

   ![UI 指示ファイル選択の例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. チャットビューのエージェント ドロップダウンで **Agent** が選択されていることを確認します。

   ![チャットビューのエージェント ピッカーを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. モデルとして **Claude Sonnet 4.5** が選択されていることを確認します。
5. バックログの関連 issue の要件に基づいて機能を実装するよう、次のプロンプトを使用します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調査し、必要な機能に関連するファイルを特定する様子を確認します。データ レイヤー ヘルパー、UI、テストを特定し、ファイルの変更とテスト実行を開始します。

   ![Copilot がプロジェクト ファイルを調査する様子を示すスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクト調査、ファイル変更、テスト実行など複数のタスクを実行します。タスクとコードベースの複雑さによっては数分かかる場合があります。作業中はコード エディターに **Keep** と **Undo** ボタンが表示されることがあります。完了時にはすべての変更について **Keep** または **Undo** を選択できます。作業中に個別の選択は不要です。

7. Copilot の指示に従い、**Continue** を選択してテストを実行します。

   ![テスト実行の確認を求める Copilot Chat ペインのダイアログ](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に一時停止やテスト失敗が発生する場合があります。問題ありません。Copilot はコード生成とテストを繰り返し、エラーがなくなるまで作業を完了させます。

   ![Copilot エージェント モードの完了したチャット セッション](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに潜在的な問題がないか確認します。

> [!CAUTION]
> Copilot または他の AI ツールが生成したコードは、必ずレビューすることが重要です。

10. 実行中の Web サイトをブラウザーで開き、新しい機能を確認します。
11. 動作とコードを確認したら、Copilot Chat ウィンドウの **Keep** を選択します。

## 概要と次のステップ

お疲れさまでした。この演習では、GitHub Copilot エージェント モードを使用して Tailspin Toys サイトに新しい機能を追加する方法を確認しました。学習した内容は次のとおりです。

- GitHub Copilot エージェント モードが UI とデータ レイヤー全体にわたって新機能を実装する方法
- Copilot エージェント モードがプロジェクトを調査し、関連ファイルを特定し、連携した変更を行う方法
- マージ前に Copilot エージェント モードが生成した変更とテストを確認する方法

次に、[Playwright MCP サーバーで機能をテスト][next-lesson]し、Pull Request を作成します。

### ボーナス演習 - ページングを実装する

ゲーム一覧が増えると、ページングが必要になります。この演習で学んだスキルを使い、Copilot にページングを実装するよう依頼してください。考慮事項は次のとおりです。

- 既存の指示ファイルなど、既存のベスト プラクティスに従います。
- ページ サイズをユーザーが選択できるようにするか固定するか、ページング方法を決定します。
- プロンプトに必要なガイダンスを含め、希望する実装を Copilot に伝えます。
- GitHub Copilot に変更やコンテキストを追加で依頼し、反復的に作業する必要があります。これは Copilot と作業する一般的な流れです。

## リソース

- [Copilot ask、edit、agent モード: 概要と使用場面][choose-mode]
- [VS Code のエージェント モード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
