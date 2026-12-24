---
title: "レッスン 0 - 前提条件"
description: "Tailspin Toys のコピーを作成し、Copilot CLI ワークショップ用の GitHub Codespace を準備します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot CLI のレッスンを開始する前に、必要な準備を行います。Tailspin Toys リポジトリのコピーを作成し、次のレッスンで Copilot CLI のインストールと実行に使用する統合ターミナルを備えた [codespace][codespaces] を起動します。

このレッスンでは、次の作業を行います。

- テンプレートから Tailspin Toys プロジェクトのコピーを作成します。
- Codespace を作成し、プロジェクトの準備が完了したことを確認します。

## ラボ用リポジトリをセットアップする

Tailspin Toys プロジェクトの自分用コピーを作業対象として使用します。[テンプレートリポジトリ][tailspin-template]から、今すぐ作成してください。新しいリポジトリには、ラボに必要なファイルがすべて含まれています。

1. 新しいブラウザ ウィンドウで [Tailspin Toys テンプレート][tailspin-template]を開きます。
2. **Use this template**、続いて **Create a new repository** を選択して、リポジトリのコピーを作成します。
3. GitHub または Microsoft が主催するイベントの一環としてワークショップを受講している場合は、メンターから提供された手順に従ってください。それ以外の場合は、GitHub Copilot にアクセスできる Organization に新しいリポジトリを作成します。
4. 作成したリポジトリのパス（`organization-or-user-name/repository-name`）をメモします。ワークショップの後半で参照します。

> [!NOTE]
> テンプレートからリポジトリを作成すると、GitHub issues のバックログが自動的に作成されます。ワークショップ全体を通してこれらの issue を使用するため、自分で issue を作成する必要はありません。

ワークショップ テンプレートの新しいコピーを使用してください。リポジトリの指示、アプリケーション コード、テスト、`quality-checks` スキル、および使用するバックログが含まれています。古いコピーを使用する場合は、ファシリテーターに必要なファイルが揃っているか確認してください。

## Codespace を作成する

次に Codespace を使用してワークショップを完了します。

[GitHub Codespaces][codespaces] はクラウドベースの開発環境で、ブラウザーからコードの作成、実行、デバッグを直接行えます。複数のプログラミング言語、拡張機能、ツールをサポートする高機能エディターを利用できます。

1. 新しく作成したリポジトリに移動します。
2. **Code** を選択します。
3. **Codespaces** タブを選択し、**Create codespace on main** を選択します。
4. Codespace のセットアップが完了するまで待ちます。テンプレートによって、プロジェクトの依存関係、Playwright Chromium、およびローカル データベースがインストールされます。
5. **Do you trust the authors of the files in this folder?** と表示された場合は、**Trust Folder & Continue** を選択します。
6. リポジトリのルートでターミナルを開き、アプリケーションを起動します。

   ```bash
   npm run dev
   ```

7. Codespaces がポート `4321` が利用可能になったことを報告したら、**Open in Browser** を選択し、Tailspin Toys サイトが読み込まれることを確認します。
8. ターミナルに戻り、<kbd>Ctrl</kbd>+<kbd>C</kbd>で開発サーバーを停止します。

## 概要と次のステップ

準備が完了しました。このレッスンでは、次の作業を行いました。

- テンプレートから Tailspin Toys プロジェクトのコピーを作成しました。
- Codespace を作成し、プロジェクトの準備が完了したことを確認しました。

次に、Codespace で [GitHub Copilot CLI をインストール][next-lesson]し、GitHub アカウントで認証します。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespaces を使ってみる][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-install-copilot-cli/
[codespaces]: https://github.com/features/codespaces
