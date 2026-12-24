---
title: "演習 4 - カスタム エージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタム エージェントとは

GitHub Copilot の[カスタム エージェント][custom-agents-concept]を使用すると、開発ワークフロー内の特定のタスクや領域に合わせた専門 AI アシスタントを作成できます。リポジトリの `.github/agents`フォルダー内の Markdown ファイルでエージェントを定義すると、Copilot に集中した指示、ベスト プラクティス、コーディング パターン、ドメイン固有の知識を提供できます。チームは専門知識を再利用可能なエージェントとして定義できます。たとえば、[WCAG][wcag]への準拠を強制するアクセシビリティ エージェント、安全なコーディング手順に従うセキュリティ エージェント、一貫したテスト パターンを維持するテスト エージェントがあります。

カスタム エージェントは、プロジェクトの `.github/agents`フォルダー内またはグローバルの `~/.copilot/agents`にある Markdown ファイルで定義します。各ファイルには、少なくとも `name`と `description`を含む YAML frontmatter と、エージェントの動作、専門知識、指示を定義する Markdown プロンプトがあります。

### カスタム エージェントとエージェント スキルの比較

カスタム エージェントと[エージェント スキル][agent-skills-concept]には一部の重複があります。どちらも主に Markdown ファイルで定義し、AI の操作方法を指示します。分け方として、**カスタム エージェント**は作業者、**スキル**はツールです。

カスタム エージェントには独自のコンテキスト ウィンドウがあり、作業の一環としてスキルやほかのエージェントを調整するように作られています。このラボでは、アクセシビリティ カスタム エージェントがアクセシビリティガイドラインに照らしてサイトを確認および更新します。その作業で、Pull Request ワークフロー スキルやテストを実行・管理するスキルなどを呼び出す場合があります。

> [!NOTE]
> カスタム エージェントを作成する正解は一つではありません。AI のほかの用途と同様に、テストと反復を通じて環境やシナリオに適した方法を見つけてください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚的な能力や好みにかかわらず、すべての利用者がクラウドファンディング プラットフォームを利用できるようにすることを目指しています。最近の利用者フィードバックでは、テキストと背景のコントラスト不足により、現在のダーク テーマが読みにくいという声がありました。このアクセシビリティ問題に対応するため、デザインチームは利用者がオンオフできる高コントラスト モードの実装を依頼しました。

アクセシビリティは重要なため、可能な限り迅速に実装できるようカスタム エージェントを利用します。

この演習では、次の作業を行います。

- 既存のアクセシビリティ カスタム エージェントを確認します。
- Copilot Chat のアクセシビリティ エージェントを使用して高コントラスト モードを実装します。

## アクセシビリティ カスタム エージェントを確認する

アクセシビリティ用のカスタム エージェントがすでに用意されています。内容を確認し、Copilot のガイド方法を理解しましょう。

codespace に戻り、ターミナルを開いて、アクセシビリティ作業用に `main` から新しいブランチへ切り替えます（演習 3 のフィルター PR とは分離します）。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md`を開きます。
2. `name`と `description`フィールドを含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタム エージェントには `name`と `description`を含む frontmatter が必要です。

3. 続いて、次のセクションを確認します。
   - アクセシブルな Web サイトのコード生成時の主要な責務
   - アクセシビリティのベスト プラクティス
   - HTML、CSS、JavaScript のコード例
   - よくある落とし穴と間違い

## Copilot Chat でカスタム エージェントを使用する

VS Code は `.github/agents`で定義されたすべてのカスタム エージェントを、Copilot Chat ビュー下部のエージェント ドロップダウンに表示します。カスタム エージェントを選択すると、チャット セッションをそのエージェントの指示とツールへスコープできます。

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を開始する前に、codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習ごとに異なります。重要な箇所は各手順で示します。

1. まだ選択していない場合は、チャットビューのエージェント ドロップダウンから **Agent** を選択します。

   ![チャットビューのエージェント ピッカーを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. チャットビュー下部のエージェント ドロップダウンを選択します（デフォルトでは **default** が表示されています）。
3. 利用可能なエージェント一覧から **Accessibility agent** を選択します。
4. アクセシビリティ エージェントに次のプロンプトを送信します。

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat が作業を開始し、コードベースを調査して変更案を提示し、プロジェクト ファイルへ編集を適用します。各編集はチャット内にファイル パスと確認可能な差分とともに表示されます。
6. 編集が適用されると、**Files changed** インジケーターが更新され、エージェントが変更した作業対象を確認できます。

> [!NOTE]
> このプロセスには数分かかる場合があります。Copilot はリポジトリへ実際に変更を加え、Astro コンポーネント、CSS、関連テストなどの既存ファイルを編集します。

次の演習で、この進行中の作業を確認して調整します。

## 概要と次のステップ

このレッスンでは、特定のタスクや領域に合わせた専門 AI アシスタントである GitHub Copilot の[カスタム エージェント][custom-agents]を確認しました。カスタム エージェントを使用すると、チームの専門知識と規約を再利用可能なエージェントとして定義し、特定の作業を Copilot に効率的に実行させられます。

次の内容を確認しました。

- カスタム エージェントの定義方法
- Copilot Chat エージェント モードでカスタム エージェントを使用する方法

次は、[エージェントの作業を監視してガイド][next-lesson]します。変更を進行しながら確認し、ライト モード切り替えを同じセッションに追加します。

## リソース

- [カスタム エージェントについて][custom-agents]
- [IDE でカスタム エージェントを作成する][creating-custom-agents-ide]
- [VS Code のカスタム エージェント][custom-agents-vscode]
- [カスタム エージェントの設定][custom-agents-config]
- [awesome-copilot のカスタム エージェント][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP サーバーで機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
