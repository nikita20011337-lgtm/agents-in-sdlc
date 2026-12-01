---
title: "GitHub Copilot CLI のはじめの一歩"
description: "Space Quiz を作成して公開しながら、GitHub Copilot CLI をターミナル中心でガイド付き体験します。"
slug: ja-jp/first-steps/copilot-cli
authors:
  - jamesmontemagno
lastUpdated: 2026-10-05
---

初心者にも取り組みやすい、GitHub Copilot CLI の実践的なツアーです。空のフォルダーからカラフルな Space Quiz を作成し、ターミナル中心のワークフローを学びます。Git に書き込む前に構築と差分の確認を行い、複数のセッションを並行して実行し、編集前に計画を立て、シェルを離れずに pull request を作成してマージします。

所要時間は約 60～90 分です。プロジェクトはランタイム依存関係のない単一の HTML ファイルを使うため、CLI とエージェント型ワークフローの学習に集中できます。

> [!NOTE]
> このワークショップは [James Montemagno][james] が作成し、[First Steps with GitHub Copilot][source-lab] をもとに調整しました。原著コンテンツは [MIT License][source-license] で公開されています。

## レッスン

| レッスン | トピック | 内容 |
| ------ | ----- | ---------------- |
| [0. 前提条件とセットアップ][lesson-0] | セットアップ | 前提条件を確認し、Copilot CLI をインストールしてサインインし、モデルを選びます |
| [1. クイズを作成する][lesson-1] | 構築 | ターミナルからクイズを作成し、焦点を絞った変更を加えます |
| [2. プロジェクト指示を記録する][lesson-2] | 指示 | `/init` でエージェント指示を生成し、調整します |
| [3. プロジェクトを公開する][lesson-3] | 公開 | プロンプトまたは手動操作で初期化、コミット、公開を行います |
| [4. issue を並行して作業する][lesson-4] | 実装 | バックログを作成し、issue をチャットに追加して `/diff` で確認し、worktree で 2 つ目のセッションを開始します |
| [5. 編集前に計画する][lesson-5] | 計画 | `/plan` を使い、2 つ目の issue への取り組み方を決めます |
| [6. エージェントが参照できる情報を把握する][lesson-6] | コンテキスト | `/context` と `/clear` でコンテキストを確認してリセットします |
| [7. 再開してリモートで続ける][lesson-7] | 再開 | `/resume` でセッションを終了・再開し、必要に応じて `/remote` で別のデバイスからローカルセッションを確認します |
| [8. pull request を作成、レビュー、マージする][lesson-8] | レビュー | `/pr create` と `/pr agentmerge` で pull request を作成してマージします |
| [9. 作業を委任する][lesson-9] | 委任 | 新機能を `/delegate` に任せ、クラウドセッションを確認します |
| [10. 振り返りと次のステップ][lesson-10] | 振り返り | ワークフローを振り返り、学習を続けます |

## はじめに

[レッスン 0: 前提条件とセットアップを開始する][lesson-0]。

[james]: https://github.com/jamesmontemagno
[source-lab]: https://github.com/jamesmontemagno/first-steps-with-github-copilot
[source-license]: https://github.com/jamesmontemagno/first-steps-with-github-copilot/blob/main/LICENSE
[lesson-0]: 0-prerequisites/
[lesson-1]: 1-build/
[lesson-2]: 2-project-instructions/
[lesson-3]: 3-publish/
[lesson-4]: 4-issues-and-sessions/
[lesson-5]: 5-plan-mode/
[lesson-6]: 6-context/
[lesson-7]: 7-resume-and-remote/
[lesson-8]: 8-pull-request/
[lesson-9]: 9-delegate/
[lesson-10]: 10-review/
