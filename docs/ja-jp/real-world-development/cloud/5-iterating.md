---
title: "演習 5: GitHub Copilot の作業を反復的に改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザーエクスペリエンスの改善や機能追加を目的とする複数のタスクで GitHub Copilot を利用してきました。コードにドキュメントを追加し、デザインチームが反復できる関連ゲーム機能を構築し、ハイコントラストモードとライトモードを切り替えるアクセシビリティ機能を実装するよう依頼しました。コードの変更を確認し、必要なら Copilot にフィードバックを伝えて改善しましょう。

### シナリオ

これまでに何度も説明したように、生成 AI を利用してもソフトウェア設計と DevOps の基本は変わりません。生成されたコードを必ずレビューし、通常の DevOps プロセスに沿って作業します。チーム全体にレビューを依頼する前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能について GitHub Copilot が提案した変更を確認しましょう。

## セキュリティと GitHub Copilot クラウドエージェント

Copilot クラウドエージェントは非同期で監督なしにタスクを実行するため、安全性を保つためのセキュリティ制約が設けられています。次のような制約があります。

- Copilot はリポジトリへの読み取りアクセスのみを持ち、書き込みアクセスはコード用ブランチに **限定** されます。
- クラウドエージェントは GitHub Actions 内で実行され、作業用の独立した一時環境を作成します。
- GitHub Actions ワークフローを実行するには、人間による承認が必要です。
- MCP サーバーを含む[外部リソースへのアクセスは、既定で制限されています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。

## 生成されたドキュメントをレビューする

まず、Copilot クラウドエージェントが作成した最初の pull request (PR)、つまりコードへのドキュメント追加を確認します。GitHub.com の標準的な PR インターフェイスを使います。

> [!NOTE]
> PR を確認すると、GitHub Copilot がファイアウォールでブロックされたという警告が表示されることがあります。Copilot は MCP サーバーへの外部呼び出しを含む外部リソースへのアクセスが既定で制限されているため、これは **想定どおり** です。必要であれば、[Copilot クラウドエージェントのファイアウォールをカスタマイズまたは無効化][agent-firewall]できます。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を選択して pull request の一覧を開きます。
3. **Add missing documentation** など、同様のタイトルが付いた pull request を開きます。

> [!NOTE]
> Copilot が作業中の場合、pull request のタイトルに **[WIP]** が付いています。その場合は Copilot が完了するまで待ちます。数分かかることがあります。休憩したり、これまでに学んだ内容を振り返ったりしてください。

4. pull request の準備ができたら **Files changed** タブを選び、変更を確認します。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. TSDoc doc comment やその他のドキュメントが追加されたコードを確認します。実際の変更内容は状況によって異なります。

    変更を確認するときは、TSDoc doc comment、TypeScript の規約、コメントヘッダーに注目してください。これらは演習 2 の開始時に確認したカスタム指示ファイルに基づいています。

6. 更新内容を確認して問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. ワークフローの承認待ちを示す表示を探します。
8. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)
9. pull request のチェックセクションでワークフローがキューに入ったことを確認します。順調であれば、単一の Astro アプリのプロジェクトチェックが成功します。完了まで数分かかることがあります。

## GitHub Copilot に変更を依頼する

pull request で Copilot と作業することは一方通行ではありません。チームメンバーと同様に、pull request のコメントやコードへのインラインコメントで Copilot にメンションできます。Copilot はコメントを読み、対応するための新しいセッションを開始します。結果は非決定的なため、必ずこう依頼すべきだという文章はありません。次のような変更を依頼できます。

- 各コードファイルの先頭に、ファイルの役割を簡潔に説明するコメントヘッダーを追加する。
- TypeScript と Astro ファイルに TSDoc doc comment を追加する。
- Astro アプリの構造を説明する README を作成する。

1. 上の案や、コードベースのドキュメントについて Copilot に依頼したい内容を使い、**@copilot** をメンションして生成されたドキュメントの変更をコメントで依頼します。
2. **View Session** を選択して Copilot の作業を確認します。Copilot が変更のために新しいセッションを開始します。
3. pull request に戻るには **Back to pull request** を選択します。

    ![pull request に戻る](../../../_images/ex7-back-to-pr.png)

4. Copilot の変更が完了すると、pull request に新しいコミットが表示されます。
5. **Files changed** タブを選んで変更をレビューします。

納得できるまで反復を続けてください。完了したら、PR をドラフトからレビュー可能な状態に変更して、main ブランチにマージできます。

![PR をレビュー可能な状態に変更する](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する issue に対して Copilot が作成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** など、同様のタイトルが付いた PR を選択します。
4. **Files changed** タブを選択して、生成されたコードを確認します。
5. 更新内容を確認して問題がなければ **Conversation** タブに戻り、下にスクロールします。
6. ワークフローの承認待ちを示す表示を探します。
7. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)
8. pull request のチェックセクションでワークフローがキューに入ったことを確認します。順調であれば、単一の Astro アプリのプロジェクトチェックが成功します。完了まで数分かかることがあります。
9. **任意:** Codespace でこのブランチに切り替え、関連ゲーム機能を手動でテストできます。Codespace に移動し、ターミナルを開いて次のコマンドを実行します。`<branch-name>` は Copilot が作成したブランチ名 (例: **copilot/fix-8**) に置き換えてください。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot が関連ゲーム機能を構築しました。これまでと同様に、Copilot クラウドエージェントに変更を依頼して反復できます。たとえば、表示する関連ゲームの数を調整するよう依頼したり、コメントヘッダーと TSDoc doc comment を追加するよう依頼したりできます (この issue はカスタム指示を更新する **前** に割り当てたことを思い出してください)。**Conversation** タブに新しいコメントを追加すると、Copilot が読み取って新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティカスタムエージェントで実装した機能をレビューします。この PR には演習 3 で依頼したハイコントラストモードと、演習 4 のミッションコントロールで追加を依頼したライトモードの両方が含まれているはずです。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** など、同様のタイトルが付いた PR を選択します。

> [!NOTE]
> Copilot が作業中の場合、pull request のタイトルに **[WIP]** が付いています。その場合は Copilot が完了するまで待ちます。数分かかることがあります。

4. **Files changed** タブを選択して、生成されたコードを確認します。
5. 実装をレビューします。特に次の点を確認してください。
   - モードを切り替える UI コンポーネント
   - 利用者の設定を保持する local storage の使用
   - ハイコントラストモードとライトモードの CSS またはスタイルの変更
   - アクセシビリティ属性 (ARIA ラベル、キーボード操作など)
   - モードの切り替えを管理する JavaScript/TypeScript コード

6. 更新内容を確認して問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. ワークフローの承認待ちを示す表示を探します。
8. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)
9. pull request のチェックセクションでワークフローがキューに入ったことを確認します。順調であれば、単一の Astro アプリのプロジェクトチェックが成功します。完了まで数分かかることがあります。
10. **任意:** Codespace でこのブランチに切り替え、アクセシビリティ機能を手動でテストできます。Codespace に移動し、ターミナルを開いて次のコマンドを実行します。`<branch-name>` は Copilot が作成したブランチ名に置き換えてください。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    アプリケーションを起動して、ブラウザーでハイコントラストとライトモードの切り替えをテストします。ページを再読み込みした後も設定が保持されることを確認してください。

アクセシビリティカスタムエージェントが、アクセシビリティのベストプラクティスに沿って Copilot の機能実装を導いたことを確認できます。アクセシビリティ上の問題や改善点があれば、前の PR と同様にコメントで **@copilot** をメンションして変更を依頼できます。

## 任意の演習 — 作業の委任を続ける

クラウドエージェントは、実際のバックログ項目を渡して別の作業に集中できるときに力を発揮します。習慣として身につけるために、リポジトリに issue をいくつか追加して Copilot に割り当ててみましょう。次のような案があります。

- ゲーム詳細ページに支援者向けの関心フォームを作成する
- ゲーム一覧ページにページネーションを実装する
- データアクセスヘルパーに入力検証とエラー処理を追加する

## まとめ

クラウドエージェントのハーネスを完了しました。これらのレッスンを通じて、次の操作を行いました。

- **このリポジトリに含まれるカスタム指示ファイルを確認**し、後でクラウドエージェントの出力に反映されることを確認しました。
- **issue を Copilot クラウドエージェントに割り当て**、環境のセットアップ、計画、非同期の実行を確認しました。
- **カスタムエージェントを作成して使用**し、ハイコントラストとライトモードの切り替えを追加しました。
- **Copilot エージェントページをミッションコントロールとして使い**、アクセシビリティのセッションを監視して作業中に指示を追加しました。
- **クラウドエージェントの pull request をレビューして反復的に改善**し、`@copilot` に変更を依頼してワークフローを承認しました。

## レビューと次のステップ

クラウドエージェントのハーネスを完了しました。さらに学びたい場合は、他のハーネスで今回の内容を発展させられます。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE から直接 Copilot Chat の agent mode と MCP 統合を試します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan と Autopilot モード、エージェントスキル、QA カスタムエージェント、Playwright MCP、Agent Merge、クラウドエージェントに戻る任意の `/delegate` を使い、ターミナルからレビュー済みの変更を 2 件届けます。

自分のリポジトリでは、次のアイデアを試してください。

- リファクタリングやテストカバレッジの issue をクラウドエージェントに割り当てる
- 他の分野向けのカスタムエージェントを作成する
- 別の技術スタック向けに `copilot-setup-steps.yml` を設定する

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot エージェントについて][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot クラウドエージェントのセットアップワークフローに関するベストプラクティス][cloud-agent-best-practices]
- [Copilot クラウドエージェントのファイアウォールを構成する][agent-firewall]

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
