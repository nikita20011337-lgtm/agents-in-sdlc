---
slug: ja-jp/real-world-development/vscode
title: "Visual Studio Code"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code の **[GitHub Copilot Chat](https://code.visualstudio.com/docs/copilot/chat/copilot-chat)** を使うと、普段使っているコードエディターで GitHub Copilot を利用できます。Visual Studio Code と GitHub Codespaces で Copilot Chat の agent mode を操作し、MCP で外部ツールに接続し、カスタムエージェントを活用します。IDE を離れずに作業でき、Copilot はファイル、ターミナル、問題をすべて確認できます。

まずカスタム指示を追加して Copilot がそれに従うことを確認し、次に agent mode で UI、データ層、テストを横断するフィルター機能を構築します。続いて Playwright MCP サーバーを接続し、pull request を作成する前に Copilot にブラウザーを操作させて機能をテストします。最後にアクセシビリティ作業向けのカスタムエージェントを確認して使用し、エディターを離れずに Copilot の変更を監視し、方向を示して反復的に改善します。

## 演習

| 演習 | トピック | 内容 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと Codespace を作成します |
| [1. カスタム指示][ex1] | コンテキスト | VS Code でカスタム指示を追加して確認します |
| [2. Agent Mode][ex2] | コード生成 | agent mode でフィルター機能を構築します |
| [3. Playwright を使った MCP][ex3] | 外部ツール | Playwright MCP サーバーでブラウザー上の機能をテストします |
| [4. カスタムエージェント][ex4] | 専門エージェント | カスタムエージェントを確認して使用します |
| [5. エージェントを管理する][ex5] | 監視 | エージェントのセッションを監視して方向を示します |
| [6. 反復する][ex6] | レビュー | ローカルで Copilot の作業をレビューし、次の手順を選びます |
| [任意: Foundry を取り入れる][foundry-toolkit] | AI エージェント | VS Code と Foundry Toolkit でモデルを準備し、エージェントをデプロイしてサイトに接続します |

## 前提条件

ワークショップに参加する前に、以下を確認してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、Enterprise** プランを利用できる GitHub アカウント
- [ ] GitHub Codespaces へのアクセス

> [!TIP]
> 有料プランをお持ちでない場合、認定を受けた学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使うエージェント、MCP、コードレビュー、Copilot CLI の機能が含まれているため、どのハーネスでも最後まで取り組めます。

[callout-student-plan-education]: https://github.com/education/students

## はじめに

**[演習 0: 前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-agent-mode/
[ex3]: 3-mcp/
[ex4]: 4-custom-agents/
[ex5]: 5-managing-agents/
[ex6]: 6-iterating/
[foundry-toolkit]: 7-foundry-toolkit/
