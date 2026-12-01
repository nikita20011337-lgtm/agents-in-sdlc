---
title: "Visual Studio Code のはじめの一歩"
description: "Space Quiz を作成、テスト、公開しながら、Visual Studio Code で GitHub Copilot をガイド付きで体験します。"
slug: ja-jp/first-steps/vscode
authors:
  - jamesmontemagno
lastUpdated: 2026-09-28
---

初心者にも取り組みやすい、Visual Studio Code で GitHub Copilot を使う実践的なツアーです。空のフォルダーからカラフルな Space Quiz を作成し、エディター中心のワークフローを学びます。workspace で構築し、コンテキストを確認し、Git に書き込む前にテストし、編集前に計画を立て、VS Code を離れずに GitHub ツールで issue と pull request を扱います。

所要時間は約 60～90 分です。プロジェクトはランタイム依存関係のない単一の HTML ファイルを使うため、エディターで Copilot を学ぶことに集中できます。

> [!NOTE]
> このワークショップは [James Montemagno][james] が作成し、[First Steps with GitHub Copilot][source-lab] をもとに調整しました。原著コンテンツは [MIT License][source-license] で公開されています。

## レッスン

| レッスン | トピック | 内容 |
| ------ | ----- | ---------------- |
| [0. 前提条件とセットアップ][lesson-0] | セットアップ | 前提条件を確認し、GitHub 拡張機能を追加して、フォルダーを開き、モデルを選びます |
| [1. workspace で構築する][lesson-1] | 構築 | クイズを作成し、統合ブラウザーでプレビューして、選んだ要素を仕上げます |
| [2. プロジェクト指示を記録する][lesson-2] | 指示 | `/init` で `.github/copilot-instructions.md` を生成し、調整します |
| [3. コンテキストを確認してテストする][lesson-3] | テスト | チャットのコンテキストを確認し、Git に書き込む前にスモークテストを実行します |
| [4. プロジェクトを公開する][lesson-4] | 公開 | Source Control で初期化、コミット、公開を行います |
| [5. 編集前に計画する][lesson-5] | 計画 | Plan モードで次の機能への取り組み方を決めます |
| [6. Copilot に GitHub 対応ツールを提供する][lesson-6] | ツール | GitHub MCP サーバーを有効にして確認します |
| [7. issue を計画して実装する][lesson-7] | 実装 | GitHub ツールで issue を作成し、新しいセッションで 1 つ実装します |
| [8. レビューしてマージする][lesson-8] | レビュー | Source Control から pull request を作成し、レビューを依頼してマージします |
| [9. クラウドセッションに引き継ぐ][lesson-9] | 委任 | ハーネスを Cloud に切り替えて、新機能を委任します |
| [10. 振り返りと次のステップ][lesson-10] | 振り返り | ワークフローを振り返り、学習を続けます |

## はじめに

[レッスン 0: 前提条件とセットアップを開始する][lesson-0]。

[james]: https://github.com/jamesmontemagno
[source-lab]: https://github.com/jamesmontemagno/first-steps-with-github-copilot
[source-license]: https://github.com/jamesmontemagno/first-steps-with-github-copilot/blob/main/LICENSE
[lesson-0]: 0-prerequisites/
[lesson-1]: 1-build-and-polish/
[lesson-2]: 2-project-instructions/
[lesson-3]: 3-inspect-and-test/
[lesson-4]: 4-publish/
[lesson-5]: 5-plan-mode/
[lesson-6]: 6-github-mcp/
[lesson-7]: 7-issues-and-sessions/
[lesson-8]: 8-review-and-merge/
[lesson-9]: 9-cloud-session/
[lesson-10]: 10-review/
