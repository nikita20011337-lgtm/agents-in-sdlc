---
title: "レッスン 8 - 機能の PR を作成してマージする"
description: "フィルター機能、指示、スキルの更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルター機能の実装、指示の更新、スキルの更新、品質保証 (QA) プロファイル、テストが、1 つのブランチに保存されています。すべてまとめてレビューして pull request を作成しましょう。最初の pull request (PR) は手動でマージしました。今回は **Agent Merge** にマージプロセスを管理させます。

> [!NOTE]
> 通常は機能、指示の更新、スキルの更新、QA エージェントを複数の PR に分けます。ワークショップを簡略化するため、フィルターと品質に関する一連の作業を同じ会話とブランチにまとめ、この PR に含めています。

このレッスンでは、次の操作を行います。

- Agent Merge と、マージのライフサイクルを自動化する仕組みを学ぶ
- 機能の変更全体と検証の証拠を確認する
- フィルターの PR を作成する
- レビュー後にのみ Agent Merge を有効にし、PR がマージされたことを確認する

## シナリオ

フィルター機能の作業を通じて、Copilot で機能の計画、実装、検証を行いました。Tailspin Toys は、マージの承認を開発者が管理したまま、残りの PR 作業を自動化したいと考えています。

## Agent Merge の概要

**Agent Merge** は pull request をマージするために必要な残りの作業を自動化します。有効にすると、Copilot は PR を妨げているもの (失敗した継続的インテグレーション (CI) チェックの修正、レビューコメントへの対応、必要な rebase など) を処理し、リポジトリで許可されていれば GitHub の自動マージを有効にします。

これまでは自分で **Merge pull request** を選択していました。Agent Merge にその役割を任せることができます。有効にする前に、変更をレビューして準備ができていることを確認してください。

## Agent Merge で PR を管理する

コードの作成がすべて終わったら、一緒にレビューして PR を作成し、残りのプロセスを Agent Merge に任せましょう。

1. Codespace に戻ります。
2. `/agent` を入力してエージェントのダイアログを開きます。
3. 一覧から **Default** を選択し、<kbd>Enter</kbd> を押します。
4. `/pr create` コマンドで新しい PR を作成します。
5. `/pr agentmerge` を使って agent merge を有効にします。
6. Copilot が PR の継続的インテグレーションを確認します。すべて成功すると、マージが実行されます。
7. Copilot から `PR #14 was squash-merged successfully.` のようなメッセージが表示されたことを確認します。

> [!IMPORTANT]
> Agent Merge は、必須の承認、ブランチ保護、マージキュー、リポジトリ設定、権限の不足を回避しません。ブロックされた場合は報告された理由を確認し、リポジトリで許可されていればレビュー後に手動でマージしてください。

## まとめと次のステップ

コードの生成やテスト・検証に加えて、pull request のプロセスも自動化しました。このレッスンでは次の操作を行いました。

- Agent Merge と、マージのライフサイクルを自動化する仕組みを学びました。
- 機能の変更全体と検証の証拠を確認しました。
- フィルターの PR を作成しました。
- レビュー後にのみ Agent Merge を有効にし、PR がマージされたことを確認しました。

次は、コンテキスト、モデル、共有、任意のクラウド委任に役立つ[その他の Copilot CLI スラッシュコマンド][next-lesson]を確認します。

## リソース

- [Copilot CLI で pull request を管理する][manage-prs]
- [Copilot CLI コマンドリファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
