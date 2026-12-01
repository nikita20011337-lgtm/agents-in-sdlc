---
title: "演習 2 - GitHub Copilot クラウドエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩んでいない組織は、ほとんどないでしょう。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がなくバックログに残った機能リクエストなど、さまざまです。GitHub Copilot のクラウドエージェントは、コードの更新や機能の追加などを自律的に実行できます。エージェントが作業を終えると、人間の開発者がレビューできるドラフト PR が作成されます。面倒な作業を任せて開発プロセスを加速し、開発者がより大きな課題に集中できるようになります。

このレッスンでは、Copilot クラウドエージェントを使って次のことを学びます。

- コード生成環境をカスタマイズする
- 操作を安全に行う
- 範囲を明確に定義した issue の重要性
- issue を Copilot に割り当てる方法

## シナリオ

Tailspin Toys には対処したい技術的負債があります。最初のサイトを開発した委託先が、ドキュメントを適切に整備しませんでした。実際、ドキュメントがほとんどありません。まず、アプリケーションのエクスポート関数すべてに TSDoc doc comment を追加します。

また、デザインチームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリに属する他のタイトルを「関連ゲーム」として表示し、利用者が引き続きゲームを見つけられるようにします。まだ完成度の高い実装は必要なく、UX の受け入れテストに使えるものを求めています。これは現在ブロッカーですが、より優先度の高い issue があるため後回しになっています。

どちらも、優先順位が下がりやすいタスクの例です。Copilot クラウドエージェントに割り当てると、非同期で処理できます。開発者は別の作業に集中し、後から戻って作業をレビューし、期待どおりか確認できます。

## GitHub Copilot クラウドエージェントの概要

[GitHub Copilot クラウドエージェント](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)は、人間の開発者と同様にバックグラウンドでタスクを実行できます。人間の開発者に仕事を依頼する場合と同様に、[GitHub issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)など、複数の方法があります。割り当てると、Copilot は進捗を追跡するドラフト pull request を作成し、環境をセットアップしてタスクに取り組み始めます。処理中でも完了後でも、Copilot のセッションを確認できます。提案された解決策のレビュー準備ができると、pull request で通知されます。

## 範囲を適切に定めた指示の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見簡単な操作でも、詳しく見ると複雑なことがあります。[Copilot クラウドエージェントに依頼するタスクの範囲][cloud-agent-best-practices]を慎重に定めてください。AI ペアプログラマーとして扱い、段階的に作業し、学び、試し、必要に応じて調整しましょう。生成 AI を加えても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習では、カスタム指示と Copilot への指示方法を学びました。カスタム指示の演習をすでに完了した場合は `.github/copilot-instructions.md` が機能することを確認しています。まだの場合は、ここで簡単に確認しましょう。Copilot クラウドエージェントに作業を割り当てる前に、このリポジトリに含まれる指示ファイルを読み取り専用で確認して、後から影響を確認できるようにします。

リポジトリの GitHub Web UI、または起動済みの Codespace で次のファイルを開きます。

- `.github/copilot-instructions.md` — **Code standards** セクション、特に TypeScript の規約と TSDoc doc comment に関する要件を確認します。
- `.github/instructions/unit-tests.instructions.md` — `applyTo` frontmatter を確認します。この指示は `**/*.test.ts` ファイルに適用されます。

次のセクションで `Code lacks documentation` issue をクラウドエージェントに割り当てる際、作成された pull request に TSDoc doc comment、TypeScript の規約、コメントヘッダーが反映されているか確認してください。後の演習で PR をレビューするときに、改めて説明します。

## Copilot クラウドエージェントの開発環境をセットアップする

誰が作業する場合でも、コードを作成するには通常、特定の環境とセットアップスクリプトが必要です。Copilot にタスクを割り当てる場合も同じで、Copilot はソフトウェアエンジニアのように作業します。

クラウドエージェントは作業環境として [GitHub Actions][github-actions] を使います。`.github/workflows/copilot-setup-steps.yml` に設定した[セットアップワークフロー][setup-workflow]を作成すると、作業開始前に必要な開発ツールや依存関係を利用できるよう環境をカスタマイズできます。このラボの流れを円滑にし、学習できるよう、事前に設定されています。単一の Astro アプリ用に、Node.js、プロジェクトの依存関係、エンドツーエンドテスト用のブラウザーバイナリ、マイグレーションとシードを済ませた SQLite データベースを利用できるようにします。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # *手順*に必要な範囲で最小限の権限を設定します。Copilot の操作には専用のトークンが付与されます。
    permissions:
      # 依存関係のインストールなど、セットアップ手順の一部としてリポジトリをクローンする場合は `contents: read` 権限が必要です。セットアップ手順でクローンしない場合、手順の完了後に Copilot が自動でクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (アプリ全体は Astro + Drizzle/libSQL です)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ビルドとテストでデータを使えるよう、ローカル SQLite データベースをマイグレーションしてシードします。
      - name: Set up the database
        run: npm run db:setup
```

他の GitHub ワークフローファイルと同様ですが、重要な点がいくつかあります。

- `copilot-setup-steps` という単一のジョブがあります。このジョブは、Copilot が pull request の作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーにより、リポジトリの **Actions** タブからワークフローを手動実行できます。Copilot が実行するのを待たずに、正常に動くかテストするのに便利です。

## ドキュメントを追加する

ドキュメントの重要性は誰もが理解していますが、情報が古かったり、まったくなかったりするプロジェクトも少なくありません。こうした技術的負債は放置されやすく、生産性を低下させ、コードベースの保守や新しい開発者の受け入れを難しくします。Copilot はドキュメントの作成が得意なため、クラウドエージェントに割り当てるのに適した issue です。バックグラウンドで必要なドキュメントを生成します。次の演習で成果をレビューします。

1. 新しいブラウザータブで github.com のリポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue のダイアログを開きます。
4. **Blank issue** を選択して、新しい issue を作成します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択して、割り当てのダイアログを開きます。

  ![issue への Copilot の割り当て](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. 新しく生成された pull request (PR) を開きます。タイトルは `[WIP]: Code lacks documentation` のようなものです。一覧に PR が表示されない場合は、しばらく待ってからブラウザーを更新してください。
12. 数分後に、Copilot が ToDo リストを作成したことを確認できます。

> [!NOTE]
> Copilot が PR に ToDo リストを表示するまで、数分かかることがあります。Copilot は環境を作成し (前述のワークフローを実行)、プロジェクトを分析して、問題に取り組む方法を決めています。

13. リストと、実行予定のタスクを確認します。
14. pull request のタイムラインを下にスクロールし、Copilot が issue に取り組み始めたことを示す更新を確認します。
15. **View session** ボタンを選択します。

  ![Copilot のセッション画面](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示が出るよう、ウィンドウの再読み込みが必要になる場合があります。

16. ライブセッションをスクロールして Copilot の問題解決方法を確認します。コードを調査して状態を把握し、計画を考えて適切な方法を決め、コードを作成する様子を確認できます。

この処理には数分かかることがあります。Copilot クラウドエージェントの主な目的は、タスクを非同期で実行し、開発者が別の作業に集中できるようにすることです。この機能を活用し、別のタスクもクラウドエージェントに割り当ててから、アプリケーションへの機能追加に取り組みましょう。

## ゲーム詳細ページに関連ゲームを追加する

GitHub Copilot クラウドエージェントの利点の 1 つは、作業を分担できることです。デザインチーム向けに関連ゲームを追加する作業は短時間で終わるかもしれませんが、その時間を別の作業に使えます。Copilot クラウドエージェントに割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue のダイアログを開きます。
4. **Blank issue** を選択して空のテンプレートを使います。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択して、割り当てのダイアログを開きます。

  ![issue への Copilot の割り当て](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

まもなく、issue の最初のコメントに 👀 が表示されます。Copilot が作業中であることを示します。

![目の絵文字で Copilot が issue に取り組んでいることを示す](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼にも取り組んでいます。Copilot クラウドエージェントはソフトウェアエンジニアと同じように作業するため、常に監視する必要はありません。完了後にレビューすればよいでしょう。次はカスタムエージェントの作成と使用を見ていきます。

## まとめと次のステップ

このレッスンでは、[GitHub Copilot クラウドエージェント][copilot-agents]について学びました。クラウドエージェントに issue を割り当てると、非同期で処理できます。技術的負債への対処、新機能の作成、あるフレームワークから別のフレームワークへのコード移行などを任せられます。

次の内容を学びました。

- コード生成環境をカスタマイズする
- 操作を安全に行う
- 範囲を明確に定義した issue の重要性
- issue を Copilot に割り当てる方法

クラウドエージェントがバックグラウンドで作業している間に、カスタムエージェントの作成と利用に取り組みましょう。[Copilot クラウドエージェントは MCP サーバー][cloud-agent-mcp]も利用でき、前のモジュールで扱ったカスタム指示も利用できます。

## リソース

- [Copilot クラウドエージェントについて][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot クラウドエージェントのセットアップワークフローに関するベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
