---
title: "レッスン 4 - カスタム指示で Copilot をガイドする"
description: "リポジトリの指示を確認し、ドキュメント規約を追加してフィルター コードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使う場合、コンテキストが重要です。タスクを特定の方法で実行する必要がある場合は、そのガイダンスを Copilot が利用できる形で用意します。[指示ファイル][instruction-files]には、Copilot に *何を*作成してほしいかだけでなく、*どのように*構成するかも記述できます。フィルター機能を作成したので、Copilot が使用した指示を確認し、ドキュメント規約を追加してコードに適用します。

このレッスンでは、次の作業を行います。

- リポジトリの指示ファイルとパススコープの指示ファイルがエージェントに届く仕組みを確認します。
- コーディング規約が守られるよう指示ファイルを更新します。
- 指示ファイルがコードに与える影響を確認します。

## シナリオ

優れた開発チームには、開発プラクティスに関するガイドラインと要件があります。Tailspin Toys でも、次のような方針があります。

- コメントはコードを繰り返すのではなく、意図や分かりにくい判断を説明します。
- `db/` と `src/lib/` のエクスポートされた関数には、目的、パラメーター、戻り値を TSDoc/JSDoc で記述し、該当する場合は注入可能な `db` 引数を含めます。
- 再利用可能な Astro コンポーネントには `Props` コントラクトを記述し、関連コードを変更した際にはコメントも最新に保ちます。
- 既存の書式設定と lint ガイダンスを保持します。

指示ファイルを使用して、Copilot が実装時にチームのプラクティスを参照できるようにします。

## 指示ファイル

カスタム指示を使用すると、コーディング スタイルや要件に関するコンテキストと設定を Copilot に提供できるため、より適切な提案やコード スニペットを得られます。推奨するコーディング規約、ライブラリ、コメントのスタイルなどを指定できます。リポジトリ全体の指示や、特定のファイル タスク向けの指示を作成できます。

指示ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md`: リポジトリに対する**すべての**リクエストで Copilot に送信される単一の指示ファイル。ほとんどのリクエストに関係するプロジェクトレベルの情報を記述します。
- `.github/instructions/*.instructions.md`: 特定の言語、ファイルタイプ、タスク向けのガイドラインを提供します。

> [!NOTE]
> 指示形式やサポート状況は環境によって異なります。特定の形式に依存する前に、[カスタム指示のサポート リファレンス][custom-instructions-support]を確認してください。

## プロジェクトのカスタム指示ファイルを確認する

スターター プロジェクトには指示ファイルのセットが含まれています。変更による影響を確認する前に、既存の内容を確認しましょう。

1. Codespace に戻ります。
2. Codespaces エディター（ターミナルではなく）で `.github/copilot-instructions.md` を開きます。
3. プロジェクトの概要とコーディング ガイダンスを確認します。これらの指示は、このリポジトリでの Copilot のすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開き、ファイルを確認します。Astro ファイル、Drizzle データ レイヤー、テストなどの指示があることを確認します。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドを確認します。指示を適用するファイルを決める glob を設定しています。
6. `.github/instructions/drizzle.instructions.md` を開き、他の指示ファイルや既存プロジェクト ファイルへのリンクを確認します。これにより、大きな指示セットを再利用可能な小さなファイルに分割し、Copilot が参照する例を指定できます。

## チームのガイドラインに合わせて指示ファイルを更新する

既存のファイルは有用ですが、不足している点があります。新しく生成する TypeScript に TSDoc コメントを追加するよう、`copilot-instructions.md` を更新しましょう。

1. `.github/copilot-instructions.md` で、約 35 行目付近にある **Code formatting guidance** セクションを探します。
2. 次の内容を最後の箇条書きとして追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新したガイドラインを使用する

Copilot CLI は会話の開始時にリポジトリの指示を読み込みます。指示を保存したら、フィルター機能の会話を終了して再開し、新しいガイダンスで機能のコンテキストを維持します。

1. フィルター機能の会話が開いている場合は、`/exit` を入力して終了します。Copilot CLI は会話を自動保存します。
2. リポジトリのルートから `game-filters-cli` ブランチで保存済みの会話を再開します。

   ```bash
   copilot --resume
   ```

   プロンプトが表示されたらフィルター機能の会話を選択し、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. Copilot に更新後のガイダンスの適用を依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。新しく生成された TSDoc コメントがコードを正確に説明していることを確認します。

## 概要と次のステップ

Copilot CLI が指示ファイルからコンテキストを取得する仕組みを確認し、フィルター機能に新しい規約を適用しました。具体的には、次の作業を行いました。

- リポジトリの指示とパススコープの指示ファイルがエージェントに届く仕組みを確認しました。
- コーディング規約を確保するため指示ファイルを更新しました。
- 指示ファイルがコードに与える影響を確認しました。

次は、[再利用可能な quality-checks スキルをカスタマイズして実行][next-lesson]し、lint とテストを一貫して実行します。

## リソース

- [Copilot CLI にカスタム指示を追加する][instruction-files]
- [カスタム指示のサポート][custom-instructions-support]
- [カスタム指示作成のベスト プラクティス][instructions-best-practices]
- [Awesome Copilot - instruction files のコレクション][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
