---
slug: ja-jp/real-world-development/cloud
title: "GitHub Copilot クラウドエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot クラウドエージェント](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** を使うと、GitHub Copilot がクラウドで非同期に作業できます。GitHub 上で作業を割り当てると、クラウドエージェントがバックグラウンドでリポジトリを調査し、変更を加えて pull request を作成するため、その間も別の作業を続けられます。

演習では、まずクラウドエージェントが従うカスタム指示を追加し、GitHub issue を割り当てて実装させます。カスタムエージェントを確認して作業の進め方を調整し、エージェントのダッシュボードからセッションの進捗を監視して方向を示します。最後に pull request をレビューし、結果を反復的に改善します。

## 演習

| 演習 | トピック | 内容 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと Codespace を作成します |
| [1. カスタム指示][ex1] | コンテキスト | クラウドエージェントが従うカスタム指示を追加します |
| [2. クラウドエージェント][ex2] | 非同期エージェント | issue を Copilot クラウドエージェントに割り当てます |
| [3. カスタムエージェント][ex3] | 専門エージェント | カスタムエージェントを確認して使用します |
| [4. エージェントを管理する][ex4] | 監視 | エージェントのセッションを監視して方向を示します |
| [5. 反復する][ex5] | レビュー | PR をレビューし、Copilot の作業を反復的に改善し、次の手順を選びます |

## 前提条件

ワークショップに参加する前に、以下を確認してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、Enterprise** プランを利用できる GitHub アカウント
- [ ] アカウントまたは組織で Copilot クラウドエージェントが有効になっていること

> [!TIP]
> 有料プランをお持ちでない場合、認定を受けた学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使うエージェント、MCP、コードレビュー、Copilot CLI の機能が含まれているため、どのハーネスでも最後まで取り組めます。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> クラウドエージェントは Copilot Free を除く **Copilot Student、Pro、Pro+、Business、Enterprise** で利用できます。Copilot Business または Enterprise では、管理者が組織に対して有効にする必要があります。

> [!NOTE]
> このハーネスでは MCP を扱いません。Copilot で MCP サーバーを使う方法については、[CLI ハーネス](../cli/)または [VS Code ハーネス](../vscode/)を参照してください。

## はじめに

**[演習 0: 前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
