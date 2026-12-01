---
title: "レッスン 9 - GitHub Copilot CLI のスラッシュコマンド"
description: "コンテキスト管理、モデル選択、セッション共有、任意のクラウド委任に使うスラッシュコマンドを確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

優れた CLI ツールと同様に、GitHub Copilot CLI には対話に使えるスラッシュコマンドが多数あります。高度な機能、内部情報、追加の構成オプションを利用できます。これまでに `/diff`、`/mcp`、`/skills`、`/agent`、`/pr` などのコマンドを使いました。他にも便利なコマンドを確認しましょう。

このレッスンでは、次の操作を行います。

- `/context` と `/compact` で Copilot が会話のコンテキストを管理する方法を確認する
- `/model` で利用できるモデルを確認する
- `/share` でセッションをエクスポートまたは共有する方法を学ぶ
- 並行作業、worktree、クラウドエージェントへの委任に使える任意のコマンドを確認する

## シナリオ

CLI の主なワークフローが完了しました。続いて、コンテキスト管理、モデルの切り替え、セッション共有、必要に応じた [Copilot クラウドエージェント][about-cloud-agent]への委任など、追加機能を確認しましょう。

## Copilot CLI のコンテキストを確認する

大規模または複雑なタスクに取り組むと、モデルの最大コンテキストウィンドウに達することがあります。Copilot CLI は必要に応じて会話を自動的に圧縮します。スラッシュコマンドで状態の確認や手動での圧縮もできます。

1. Codespace に戻り、まだ起動していなければリポジトリのルートから Copilot CLI を起動します。
2. 次を入力します。

   ```plaintext
   /context
   ```

3. モデル、現在のトークン使用量、システム指示、ツール、メッセージ、空き領域に分割されたコンテキストを確認します。
4. 会話を圧縮します。

   ```plaintext
   /compact
   ```

5. もう一度 `/context` を入力して結果を比べます。会話がすでに短い場合は、大きな違いがないことがあります。

> [!NOTE]
> Copilot CLI はコンテキストウィンドウが埋まると自動的に圧縮します。圧縮するタイミングを選びたい場合は `/compact` を使います。関係のない別のタスクに切り替えて新しい会話を始める場合は `/clear` または `/new` を使います。

## モデルを選ぶ

モデルごとに得意分野が異なり、開発者によって好みも違います。Copilot CLI では、使用できるモデルを一覧表示して選択できます。

1. 次を入力します。

   ```plaintext
   /model
   ```

2. 使用可能なモデルと使用状況の情報を確認します。
3. 現在のモデルを使うか、別のモデルを選択します。一覧を閉じるには <kbd>Esc</kbd> を押します。

## セッションを共有する

チームで協力して学びを共有すると、AI ツールの活用方法を互いに改善できます。`/share` コマンドを使うと、セッションを Markdown または HTML ファイルにエクスポートしたり、共有リンクを作成したり、GitHub gist を公開したりできます。

1. `/help` を入力し、インストール済みのバージョンにある `/share` のオプションを確認します。
2. セッションを共有する場合は、ローカルの Markdown エクスポートを作成する `/share file` など、必要に合った出力先を選びます。
3. エクスポートした内容を誰かに送ったり公開したりする前に確認します。セッションのエクスポートには、プロンプト、応答、プロジェクトの詳細が含まれる場合があります。

リンクや gist の公開は任意です。チームが共有するつもりのないリポジトリや会話の内容を公開しないでください。

## 任意: 作業を拡張または委任する

ワークショップの主要な内容は完了しました。Copilot CLI には、大規模なタスク向けに次のコマンドもあります。

- `/fleet` は独立したサブタスクをサブエージェントに分割し、並行して実行します。
- `/worktree` は別の作業向けに分離された Git worktree を作成します。
- `/delegate` は非同期に動作して pull request を作成できる Copilot クラウドエージェントにタスクを送信します。

これらのコマンドは追加の worktree やリモート作業を作成することがあるため、任意です。試す場合は新しく範囲を明確に定めたタスクから始め、通常のワークフローで結果をレビューしてください。非同期エージェントの作業をさらに詳しく学びたい場合は、[クラウドエージェントのワークショップ][cloud-workshop]に進んでください。

## まとめと次のステップ

Copilot CLI のスラッシュコマンドを使うと、構成を変更し、セッションを共有し、内部の動作を確認できます。このレッスンでは次の操作を行いました。

- `/context` と `/compact` で Copilot が会話のコンテキストを管理する方法を確認しました。
- `/model` で利用できるモデルを確認しました。
- `/share` でセッションをエクスポートまたは共有する方法を学びました。
- 並行作業、worktree、クラウドエージェントへの委任に使える任意のコマンドを確認しました。

Copilot CLI には他にも多くのスラッシュコマンドがあります。最後に、[学んだことを振り返り][next-lesson]、学習を続ける方法を確認しましょう。

## リソース

- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI のコンテキスト管理][context-management]
- [Copilot クラウドエージェントについて][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
