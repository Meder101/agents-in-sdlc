---
title: "演習 1 - カスタム命令 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使ううえで、コンテキストは重要です。特定の方法でタスクを実行してほしい場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを参照できるようにします。[命令ファイル][instruction-files]を使うと、Copilot に実行内容だけでなく方法も伝えられます。

この演習では、次の内容を学習します。

- リポジトリのカスタム命令とパスを対象とした命令ファイルを通じて、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメントの規約が Copilot にどう伝わるかを確認する。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する新しい規約を追加する。

> [!NOTE]
> VS Code や CLI の実行環境とは異なり、この演習では変更前後を比較するプロンプトを実行しません。Copilot cloud agent は GitHub Issue に対して非同期で作業するため、リアルタイムで並べて効果を示すのが難しいためです。後の演習で cloud agent が作成した pull request をレビューするときに、命令ファイルの影響を確認します。

## 命令ファイル

### シナリオ

優れた開発チームである Tailspin Toys には、開発手法に関するガイドラインと要件があります。たとえば、次のとおりです。

- データレイヤーには、必ず単体テストを用意する。
- UI はダークモードにし、現代的な見た目にする。
- TSDoc のドキュメントコメントをコードに追加する。
- 各ファイルの先頭に、そのファイルの役割を説明するコメントブロックを追加する。

命令ファイルを使い、Copilot がこれらの開発手法に沿ってタスクを実行するための情報を提供します。

### カスタム命令

カスタム命令を使うと、コーディングスタイルや要件を Copilot に伝え、意図に合った提案やコードスニペットを得やすくなります。好みのコーディング規約、ライブラリ、コードコメントの書き方などを指定できます。リポジトリ全体や、特定の種類のファイルに対して命令ファイルを作成できます。

命令ファイルには次の2種類があります。

- `.github/copilot-instructions.md`: リポジトリでのすべてのリクエストに対して Copilot に渡す単一のファイルです。多くのチャットや CLI のリクエストに関係するプロジェクト全体の情報を記載します。技術スタック、開発対象の概要、ベストプラクティス、全般的なガイダンスなどが含まれます。
- `.github/instructions/*.instructions.md`: 特定のタスクやファイル種別に関するガイドラインを記載します。TypeScript や Astro などの言語、UI コンポーネントや単体テストの作成タスクに使えます。

> [!NOTE]
> IDE では、命令ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリレベルの命令と、`applyTo` frontmatter を持つ `*.instructions.md` ファイルをコード生成時に使用します。
>
> Copilot は AGENTS.md や CLAUDE.md など、別の標準に基づく命令ファイルにも対応しています。

### 命令ファイルを管理するためのベストプラクティス

命令ファイルの詳細はこのワークショップの範囲外ですが、サンプルプロジェクトには代表的な方法を示す例が含まれています。基本的な考え方は次のとおりです。

- `copilot-instructions.md` は、開発対象の説明、プロジェクト構成、全体的なコーディング規約など、プロジェクト全体に関係するガイダンスに絞ります。
- `*.instructions.md` は、ファイル種別 (単体テスト、Astro コンポーネント、データレイヤー) や特定のタスク向けに使います。
- 自然な言葉で、明確なガイダンスを書きます。コードの良い例と悪い例を示します。

命令ファイルの作成方法は1つではありません。AI の使い方と同じように、実際に試して自分の環境やシナリオに合った方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、十分な命令ファイルを用意してください。このプロジェクトでは、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク用の命令ファイルを確認できます。
>
> Copilot に命令ファイルの作成を手伝ってもらうこともできます。手順は環境によって異なります (VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init` など)。関連するレッスンで説明します。
>
> テンプレートや出発点を探す場合は、命令ファイル、カスタムエージェント、その他のリソースを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム命令ファイルを確認する

このリポジトリに用意されている命令ファイルを読みます。中心となる `copilot-instructions.md` と、タスク別の `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの説明や **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下には **GitHub Actions Workflows** のガイダンスもあります。これらの命令は、Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開き、Astro、Drizzle データレイヤー、テストなどの命令ファイルを確認します。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、リポジトリのルートからの相対パスで適用対象を指定します。ここでは、`**/*.test.ts` に一致するファイルなど、TypeScript のテストファイルが対象です。
5. このプロジェクトで単体テストを作成するための命令を確認します。
6. `.github/instructions/drizzle.instructions.md` の末尾まで読みます。`unit-tests.instructions.md` などの他の命令ファイルや、プロジェクト内の既存ファイルへのリンクがあります。大きな命令を小さく再利用可能なファイルに分け、参考例へのリンクを記載できます。ここでのパスはリポジトリルートではなく命令ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションではプロジェクトのコーディング規約を説明していますが、コード内のドキュメントはまだ必須ではありません。次の手順で TSDoc とファイルヘッダーの規約を追加します。

## リポジトリの新しい規約を追加する

この演習で編集するのは、ドキュメントを TSDoc コメントとファイルレベルのコメントヘッダーとしてコードに含める規約です。以降の演習で Issue を cloud agent に割り当てたとき、この命令が適用されます。

編集前に、作業用のブランチを作成します。cloud agent は Issue の対象ブランチから命令を読み込みますが、変更をコミットするためにブランチを使います。

1. Codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前の説明のとおり、`.github/copilot-instructions.md` はプロジェクト全体の情報を Copilot に提供します。コードの提案を改善するため、コーディング規約を記載します。

1. `.github/copilot-instructions.md` を開き直します。
2. 27行目あたりにある **Code formatting requirements** セクションを見つけます。プロジェクトのコーディング規約が記載されていますが、コード内ドキュメントの規則がまだないため、生成されたヘルパーにドキュメントコメントがありません。
3. 既存の規約の下に次の Markdown を追加し、ファイルヘッダーと TSDoc コメントを追加するよう Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで説明したように、命令ファイルはリポジトリ全体向けの `.github/copilot-instructions.md` や、言語、ファイル種別、タスク別の `*.instructions.md` として作成できます。ここで追加したドキュメントコメント規約のようなプロジェクト全体の標準には、リポジトリレベルのファイルが適しています。

## 命令の更新をコミット、プッシュ、マージする

cloud agent は Issue の対象ブランチから命令ファイルを読み込みます。次の演習で Issue を割り当てるとき、cloud agent は `main` からブランチを作成します。そのため、命令の変更を `main` に反映しておく必要があります。

1. ステージングしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` への pull request を作成し、マージします。次の演習で Issue を割り当てると、cloud agent はこの命令を読み込みます。

> [!TIP]
> ワークショップでは `main` に直接作業してもかまいません。その場合はブランチを作成せず、`main` に直接コミットできます。ここでブランチを使うのは、実際のプロジェクトでの手順に近づけるためです。

## まとめと次のステップ

Copilot がこのプロジェクトの命令ファイルからコンテキストを得る方法を確認し、`.github/copilot-instructions.md` にリポジトリ全体の規約を追加しました。残りのハーネスで cloud agent が作成する pull request を確認するときに、この規約が反映されていることを確認できます。

次は [Copilot cloud agent に最初の Issue を割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズに使う命令ファイル][instruction-files]
- [効果的なカスタム命令を作成するためのベストプラクティス][instructions-best-practices]
- [Copilot のカスタム命令をより良く書くための5つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 命令ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
