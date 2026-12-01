---
title: "GitHub Copilot アプリのツアー"
description: "Space Quiz を作成して公開しながら、GitHub Copilot アプリをガイド付きで体験します。"
slug: ja-jp/first-steps/copilot-app
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

初心者にも取り組みやすい、GitHub Copilot アプリの実践的なツアーです。空のフォルダーからカラフルな Space Quiz を作成し、最初のプロンプトからレビュー済みの pull request、公開された GitHub Pages サイトまで、開発サイクルを一通り体験します。

所要時間は約 60～90 分です。プロジェクトはランタイム依存関係のない単一の HTML ファイルを使うため、アプリとエージェント型ワークフローの学習に集中できます。

> [!NOTE]
> このワークショップは [James Montemagno][james] が作成し、[First Steps with GitHub Copilot][source-lab] をもとに調整しました。原著コンテンツは [MIT License][source-license] で公開されています。

## レッスン

| レッスン | トピック | 内容 |
| ------ | ----- | ---------------- |
| [0. 前提条件とセットアップ][lesson-0] | セットアップ | 前提条件を確認し、アプリをインストールして、モデルを選び、workspace を確認します |
| [1. workspace を作成する][lesson-1] | 作成 | 空のローカルフォルダーで Interactive セッションを開始します |
| [2. 構築して仕上げる][lesson-2] | 構築 | クイズを作成し、統合ブラウザーで改善します |
| [3. 確認してテストする][lesson-3] | コンテキストとテスト | プロジェクトと利用状況を確認し、ブラウザーでスモークテストを実行します |
| [4. プロジェクト指示を記録する][lesson-4] | 指示 | `/init` でエージェント指示を生成し、調整します |
| [5. プロジェクトを公開する][lesson-5] | 公開 | ローカルプロジェクトから公開 GitHub リポジトリを作成します |
| [6. issue とセッションを扱う][lesson-6] | 実装 | バックログを作成し、分離した worktree で issue を実装して差分を確認します |
| [7. 編集前に計画する][lesson-7] | 計画 | Plan モードで 2 つ目の issue への取り組み方を決めます |
| [8. レビューサイクルを完了する][lesson-8] | レビュー | pull request を作成し、Copilot のレビューコメントに対応して Agent Merge を使います |
| [9. issue のトリアージを自動化する][lesson-9] | 自動化 | 週次の issue トリアージ自動化をスケジュールして実行します |
| [10. セッションをリモートで続ける][lesson-10] | リモート (任意) | `/remote` を使い、進行中のローカルセッションを Web またはモバイルから確認します |
| [11. Canvas を試す][lesson-11] | Canvas | Repository Issues Kanban Canvas から作業を始めます |
| [12. GitHub Pages でデプロイする][lesson-12] | デプロイ | Pages ワークフローを確認してマージし、公開サイトを検証します |
| [13. 振り返りと次のステップ][lesson-13] | 振り返り | ワークフローを振り返り、学習を続けます |

## はじめに

[レッスン 0: 前提条件とセットアップを開始する][lesson-0]。

[james]: https://github.com/jamesmontemagno
[source-lab]: https://github.com/jamesmontemagno/first-steps-with-github-copilot
[source-license]: https://github.com/jamesmontemagno/first-steps-with-github-copilot/blob/main/LICENSE
[lesson-0]: 0-prerequisites/
[lesson-1]: 1-create-workspace/
[lesson-2]: 2-build-and-polish/
[lesson-3]: 3-inspect-and-test/
[lesson-4]: 4-project-instructions/
[lesson-5]: 5-publish/
[lesson-6]: 6-issues-and-sessions/
[lesson-7]: 7-plan-mode/
[lesson-8]: 8-review-loop/
[lesson-9]: 9-automations/
[lesson-10]: 10-remote/
[lesson-11]: 11-canvas/
[lesson-12]: 12-deploy-pages/
[lesson-13]: 13-review/
