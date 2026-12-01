---
title: "レッスン 6 - Playwright MCP で機能を検証する"
description: "Copilot CLI で Playwright MCP を確認または構成し、ブラウザー上でフィルター機能を試します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

すでに説明したように、コードを書くことだけが開発ではありません。データや外部サービスを使い、Copilot が利用できる自動化機能を追加することも必要です。そこで MCP サーバーが役立ちます。MCP サーバーを使うと、Copilot は CLI に組み込まれた機能だけでなく、より多くのツールやサービスを利用できます。

このレッスンでは、次の操作を行います。

- Model Context Protocol (MCP) と Copilot CLI での利用方法を理解する
- まだ利用できない場合は Playwright MCP サーバーを追加する
- エージェントにブラウザーを操作させ、フィルター機能を確認する

## シナリオ

ユニットテストとエンドツーエンドテストは重要ですが、UI の変更を検証するには実際に UI を操作する必要があります。Copilot が利用者と同じように Web サイトを操作できるようにし、期待どおりの変更かより確実に確認できるようにします。

## Model Context Protocol (MCP) とは

[Model Context Protocol (MCP)][mcp-blog-post] を使うと、AI エージェントが外部のツールやサービスと通信できます。MCP によって、AI エージェントはリアルタイムに外部のツールやサービスとやり取りし、最新情報にアクセスしたり、代わりに操作を実行したりできます。

これらのツールとリソースには、AI エージェントと外部のツールやサービスを仲介する MCP サーバーを通じてアクセスします。MCP サーバーごとに、AI エージェントが利用できるツールとリソースのセットが異なります。

よく使われる MCP サーバーをいくつか紹介します。

- **[GitHub MCP Server][github-mcp]**: GitHub リポジトリ、issue、pull request を管理する API にアクセスできます。
- **[Playwright MCP Server][playwright-mcp-server]**: Playwright によるブラウザー自動化機能を提供します。

他にも、さまざまな MCP サーバーがあります。GitHub は、エコシステム内の MCP サーバーを見つけやすくし、貢献できるようにする [MCP レジストリ][mcp-registry]を提供しています。

> [!CAUTION]
> MCP サーバーは他のプロジェクト依存関係と同様に扱ってください。使用前にソースコードを確認し、発行元を検証し、セキュリティ上の影響を検討してください。

## Playwright MCP サーバーを追加する

Playwright MCP サーバーがまだ利用できない場合は、Copilot が利用者と同じように Web サイトを操作できるよう追加します。

> [!NOTE]
> Copilot CLI に Playwright MCP がすでに設定されている場合は、セットアップ手順を省略して次のセクションに進んでください。

1. Codespace に戻ります。
2. Copilot CLI で次のコマンドを入力して、MCP サーバーの追加ダイアログを開きます。

   ```plaintext
   /mcp add
   ```

3. 名前に `playwright` と入力し、<kbd>Tab</kbd> を押します。
4. <kbd>Enter</kbd> を押してサーバーの種類 **STDIO** を確定し、<kbd>Tab</kbd> を押します。
5. **Command** ダイアログに次の内容を貼り付けます。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. <kbd>Control</kbd>+<kbd>S</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) を押して新しい MCP サーバーを保存します。
7. <kbd>Esc</kbd> を押して MCP ダイアログを終了します。

## Playwright で機能を確認するよう Copilot に依頼する

前の手順では、機能が想定どおり動作することを手動で確認しました。今度は Copilot が利用できる Playwright MCP サーバーを使い、同じ確認を行いましょう。

1. 次のプロンプトで、Playwright MCP サーバーを使って機能を検証するよう Copilot に伝えます。

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> Copilot は通常、自動的に MCP サーバーを見つけて使用するため、明示的に指定しなくてもかまいません。ただし、使用するサーバーが分かっている場合は指示してもよいでしょう。結果の一貫性を高め、トークンの消費も減らせます。

2. Copilot がブラウザー上で機能を確認するため、各手順を実行する様子を確認します。
3. 報告を読み、すべてが想定どおり動作することを確認します。

Copilot がサーバーを起動し、Playwright で Web サイトを操作し、サーバーを停止した後、結果を報告します。

## まとめと次のステップ

Copilot CLI から Playwright MCP サーバーを使い、実際のブラウザーで機能を確認できました。ここまでに行った操作を振り返りましょう。

- Model Context Protocol (MCP) と Copilot CLI での利用方法を学びました。
- まだ利用できない場合は Playwright MCP サーバーを追加しました。
- エージェントにブラウザーを操作させ、フィルター機能を確認しました。

次は、スキルとブラウザーツールを専門的な役割として組み合わせる[QA カスタムエージェントを作成します][next-lesson]。

## リソース

- [MCP とは何か、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [Copilot CLI に MCP サーバーを追加する][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
