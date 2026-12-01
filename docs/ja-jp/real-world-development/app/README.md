---
slug: ja-jp/real-world-development/app
title: "GitHub Copilot アプリ"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot アプリ](https://docs.github.com/copilot/concepts/agents/github-copilot-app)** は Copilot CLI を基盤とするデスクトップアプリケーションです。エージェントによる開発を、集中して作業できる単一の workspace にまとめます。並行するエージェントセッション、切り替え可能なセッションモード、共有 Canvas、GitHub issue と pull request のネイティブ管理機能を備えています。さらに **Agent Merge** を使うと、rebase、レビューコメント、継続的インテグレーション (CI) の修正、マージを通じて pull request を進められます。

このワークショップでは、Tailspin Toys の一連のワークフローに取り組みます。

1. プロジェクトを準備し、アプリをインストールしてリポジトリに接続し、workspace と用意されたバックログを確認します。
2. 星評価の変更に取り組み、ブラウザーで確認して、最初の pull request (PR) を手動でマージします。
3. フィルターの issue から始め、**Plan** モードで方針を決め、**Autopilot** モードで実装し、**Interactive** モードでレビューします。
4. リポジトリの指示を更新し、フィルター作業に適用します。
5. 既存の `quality-checks` スキルをカスタマイズし、プロジェクトのチェックを実行します。
6. Playwright Model Context Protocol (MCP) サーバーを追加し、ブラウザーでフィルターを確認します。
7. quality assurance (QA) カスタムエージェントを作成し、要件、テスト範囲、検証の証拠を確認します。
8. フィルター変更全体をレビューし、2 つ目の PR に Agent Merge を使用します。
9. Canvas が使えることを確認し、Database Explorer を使ってリポジトリ連携のトリアージ Canvas を作成してテストします。必要な機能が使えない場合は、ブロッカーを記録し、読み取り専用の代替手段を使うか、まとめに進みます。

ワークショップに集中できるよう、PR は 2 件作成します。1 件目は星評価、2 件目は指示の更新、スキルの更新、QA プロファイル、テストを含むフィルター機能です。各作業は更新済みの `main` から開始します。フィルターと品質のワークフローでは、同じセッション、worktree、ブランチを使い、各ツールを試しながら作業を積み重ねます。最後の Canvas 演習は独立したセッションで行い、PR ワークフローを繰り返さずに共有スペースの作成とテストに集中します。

## レッスン

| レッスン | トピック | 内容 |
|--------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | Node.js をインストールし、Tailspin Toys プロジェクトのコピーを作成します |
| [1. Copilot アプリをインストールする][ex1] | セットアップ | アプリをインストールしてプロジェクトに接続し、workspace を確認します |
| [2. 星評価を追加する: 手早い改善][ex2] | 最初の変更 | 既存の評価と null の場合の代替表示を行い、PR 1 をマージします |
| [3. エージェントモード: Plan と Autopilot][ex3] | エージェントモード | issue から機能を計画し、Autopilot で構築して Interactive モードでレビューします |
| [4. カスタム指示で Copilot を導く][ex4] | コンテキスト | 指示を確認・更新し、フィルター作業に適用します |
| [5. quality-checks スキルをカスタマイズして使う][ex5] | 繰り返し可能なチェック | 既存のスキルを確認し、レポート形式を変更して実行します |
| [6. Playwright MCP で機能を検証する][ex6] | ブラウザーでの確認 | Customize から MCP を構成し、フィルターの動作を確認します |
| [7. QA エージェントを作成して使う][ex7] | 要件とテスト範囲 | 専門プロファイルを作成して選択し、最後の検証証拠を集めます |
| [8. 機能の PR を作成してマージする][ex8] | レビューとマージ | フィルター、指示、スキル、QA プロファイル、テストを確認し、2 つ目の PR に Agent Merge を使います |
| [9. Canvas を確認して作成する][ex9] | 共同作業 | Database Explorer を使い、リポジトリ連携のトリアージ Canvas を作成してテストします |
| [10. 振り返りと次のステップ][ex10] | まとめ | ワークフロー、成果物、追加の参考資料を確認します |

## 前提条件

ワークショップに参加する前に、以下を確認してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、Enterprise** プランを利用できる GitHub アカウント
- [ ] **macOS、Linux、Windows** を実行するコンピューター
- [ ] コンピューターに [Git がインストール][install-git]されていること

> [!TIP]
> 有料プランをお持ちでない場合、認定を受けた学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使うエージェント、MCP、コードレビュー、Copilot CLI の機能が含まれているため、どのハーネスでも最後まで取り組めます。

> [!NOTE]
> Copilot アプリは Codespace ではなく自分のコンピューターで動作します。そのため、[前提条件の演習][ex0]ではアプリをインストールする前に Node.js をインストールし、プロジェクトのコピーを作成します。

> [!NOTE]
> Copilot Business または Copilot Enterprise を使用する場合、管理者が **GitHub Copilot app** ポリシーを有効にしておく必要があります。これは Copilot CLI のポリシーとは別です。

## はじめに

**[前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-app/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-canvases/
[ex10]: 10-review/
[install-git]: https://github.com/git-guides/install-git
[callout-student-plan-education]: https://github.com/education/students
