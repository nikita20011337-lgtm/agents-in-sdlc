---
title: "演習 1 - カスタム指示 (クラウドエージェント)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot クラウドエージェント →][next-lesson]

生成 AI を使う際は、コンテキストが重要です。作業方法に決まりがある場合や、Copilot に事前に知っておいてほしい情報がある場合は、そのコンテキストを参照できるようにします。[指示ファイル][instruction-files]を使うと、Copilot に作業内容だけでなく、作業方法も伝えられます。

この演習では、次の操作を行います。

- リポジトリのカスタム指示とパスに応じた指示ファイルを使い、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準が Copilot にどのように伝わるかを確認します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加します。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、この演習では変更前後のプロンプトを実行しません。Copilot クラウドエージェントは GitHub issue を非同期で処理するため、リアルタイムで並べて効果を示すのは困難です。後の演習でクラウドエージェントが作成した pull request をレビューするときに、指示ファイルの影響を確認します。

## 指示ファイル

### シナリオ

優れた開発組織である Tailspin Toys には、開発手法に関するガイドラインと要件があります。たとえば、次のようなものです。

- データ層には必ずユニットテストを用意します。
- UI はダークモードにし、現代的な見た目にします。
- コードのドキュメントには TSDoc doc comment を追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメントブロックを追加します。

指示ファイルを使って、Copilot がこれらの開発慣行に沿って作業できるよう、必要な情報を提供します。

### カスタム指示

カスタム指示を使うと、Copilot にコンテキストや設定を伝え、コーディングスタイルや要件を理解しやすくできます。コーディング規約、ライブラリ、コードに含めたいコメントの種類などを指定でき、より適切な提案やコードスニペットを得るのに役立ちます。リポジトリ全体に適用する指示も、特定のファイル形式やタスクに限る指示も作成できます。

指示ファイルは 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリへの **すべての** リクエストで Copilot に送信される単一の指示ファイルです。Copilot に送信するチャットや CLI のほとんどのリクエストに関係する、プロジェクト全体の情報を記載します。使用する技術スタック、構築中のものの概要、ベストプラクティスなどが該当します。
- `.github/instructions/*.instructions.md` ファイルは、特定のタスクやファイル形式に対する指針を指定します。TypeScript や Astro などの言語、UI コンポーネントの作成、ユニットテストの追加といったタスクに利用できます。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使われます。コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot クラウドエージェントは、コードを生成するときにリポジトリレベルのファイルと `applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方を使います。
>
> また、Copilot は AGENTS.md や CLAUDE.md など、[他の標準の指示ファイル][custom-instructions-support]にも対応しています。

### 指示ファイルを管理するためのベストプラクティス

指示ファイルの作成に関する詳細は、このワークショップの範囲外です。ただし、サンプルプロジェクトの例は一般的な方法を示しています。基本として、次の点を意識してください。

- `copilot-instructions.md` には、構築対象の説明、プロジェクトの構造、全体的なコーディング規約など、プロジェクトレベルの指針を記載します。
- `*.instructions.md` ファイルは、ユニットテスト、Astro コンポーネント、データ層などのファイル形式や、特定のタスクに対する指示に使います。
- 自然な言葉で、明確なガイダンスを記載します。コードのよい例と悪い例を示してください。

AI の使い方に唯一の正解がないように、指示ファイルの作り方にも決まった方法はありません。プロジェクトに合う方法は、試行錯誤を通じて見つけましょう。

> [!TIP]
> GitHub Copilot を利用するすべてのプロジェクトに、充実した指示ファイルを用意することをお勧めします。このプロジェクトにあるファイルを確認すると、[UI 更新][ui-instructions]や [Astro][astro-instructions] など、さまざまなタスク向けの指示が用意されています。
>
> Copilot に指示ファイルを生成してもらうこともできます。操作方法は利用する環境によって異なります (例: VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`)。このレッスンでは、関連する箇所で各環境の手順を説明します。
>
> テンプレートや出発点を探している場合は、指示ファイル、カスタムエージェントなどのリソースを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリに含まれる指示ファイルを読んでみましょう。中核となる `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡潔な説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下には、**GitHub Actions Workflows** の指針もあります。これらの指示は Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて内容を確認します。Astro ファイル、Drizzle データ層、テストなどの指示があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドを確認してください。リポジトリルートを基準とする glob で、指示が適用されるファイルを指定します。この例では、`**/*.test.ts` に一致する TypeScript のテストファイルが対象です。
5. このプロジェクトでユニットテストを作成する際の指示を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。`unit-tests.instructions.md` のような他の指示ファイルや、プロジェクト内の既存ファイルへのリンクがあります。大きな指示セットを小さく再利用しやすいファイルに分け、コード生成時に従う例を Copilot に示せます。ここに記載されたパスはリポジトリルートではなく、指示ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションではプロジェクトのコーディング規約を説明していますが、コード内のドキュメントはまだ必須ではありません。次の手順で、TSDoc doc comment とファイルコメントヘッダーのルールを追加します。

## リポジトリ全体に適用する標準を追加する

ここで行う編集は 1 つです。コード内のドキュメントを TSDoc doc comment とファイルレベルのコメントヘッダーで記述する、プロジェクト全体のルールを追加します。後の演習で issue を割り当てると、クラウドエージェントはこのルールに従います。

編集する前に、作業ブランチを作成します。クラウドエージェントは issue の対象ブランチから指示を読み取りますが、ここでは変更をきれいにコミットします。

1. Codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前の説明のとおり、`.github/copilot-instructions.md` はプロジェクトレベルの情報を Copilot に提供します。コード提案の改善に向けて、リポジトリのコーディング規約を更新しましょう。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。プロジェクトのコーディング規約が記載されていますが、コード内ドキュメントのルールはありません。そのため、生成されたヘルパーに doc comment が含まれていませんでした。
3. 既存の規約のすぐ下に次の Markdown 行を追加し、ファイルコメントヘッダーと TSDoc doc comment を Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで学んだように、指示ファイルは、全体的な指針を指定するリポジトリレベル (`.github/copilot-instructions.md`) にも、特定の言語、ファイル形式、タスクを指定する `*.instructions.md` にも作成できます。今追加した doc comment のルールのように、プロジェクト全体の標準にはリポジトリレベルのファイルが適しています。

## 指示の変更をコミット、プッシュ、マージする

クラウドエージェントは issue の対象ブランチから指示ファイルを読み取ります。次の演習で issue を Copilot に割り当てると、Copilot は `main` からブランチを作成します。そのため、クラウドエージェントが指示を使えるよう、変更を `main` に取り込む必要があります。

1. ステージングしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` への pull request を開き、マージします。次の演習で割り当てる issue をクラウドエージェントが処理するときに、指示を読み取れるようになります。

> [!TIP]
> このワークショップでは `main` に直接作業してもかまいません。その場合はブランチを作成せず、`main` に直接コミットできます。ここでブランチを使うのは、実際のプロジェクトでの手順に近づけるためです。

## まとめと次のステップ

このプロジェクトの指示ファイルから Copilot がコンテキストを取得する方法を確認し、リポジトリ全体に適用する標準を `.github/copilot-instructions.md` に追加しました。残りのハーネスでクラウドエージェントが作成する pull request に、この標準が適用される様子を確認できます。

次は、[Copilot クラウドエージェントに最初の issue を割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [カスタム指示を作成するためのベストプラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善する 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
