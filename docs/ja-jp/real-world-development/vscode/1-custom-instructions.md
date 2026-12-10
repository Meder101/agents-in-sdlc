---
title: "演習 1 - カスタム命令 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェントモード →][next-lesson]

生成 AI を使ううえで、コンテキストは重要です。特定の方法でタスクを実行してほしい場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを参照できるようにします。Copilot と特定のコンテキストを共有する方法はいくつかあります。特に重要なのは[命令ファイル][instruction-files]です。コード生成の指針を伝えるために使います。

この演習では、次の内容を学習します。

- リポジトリのカスタム命令とパスを対象とした命令ファイルを通じて、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメントの規約が Copilot にどう伝わるかを確認する。
- 現在の命令を使って、フィルタリング機能のデータ部分となるパブリッシャーヘルパーを生成する。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する新しい規約を追加する。
- 同じプロンプトを再実行し、生成コードに新しい規約が反映されることを確認する。
- 命令の変更とフィルタリング機能の一部を `main` にコミットし、次の演習で更新されたガイダンスを Copilot が利用できるようにする。

> [!CAUTION]
> 生成コードが設定した規約の一部に従わない場合があります。Copilot の動作は確率的です。この演習では、出力を一字一句同じにするのではなく、命令を更新した後の傾向の変化を確認します。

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

## 変更用ブランチを作成する

ここではベストプラクティスに従い、作業用のブランチを作成します。

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 命令を更新する前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に Codespace に戻り、Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。モードとモデルの選択は演習によって異なります。それぞれの手順で説明します。

カスタム命令の影響を確認するため、まず現在の命令ファイルを使ってプロンプトを送信します。後で命令ファイルを更新した後、同じプロンプトを再送信して違いを確認します。

1. 前の演習で開いたエディタータブをすべて閉じ、Copilot が必要なコンテキストだけを取得するようにします。
2. `src/lib/publishers.ts` を開き、ヘルパーを配置する場所を Copilot に知らせます。
3. Chat ビューのエージェントドロップダウンから **Agent** を選択し、ファイル変更を適用できるようにします。

   ![Chat ビューのエージェント選択メニュー](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを調査してコードを更新します。ヘルパーファイルとテストが変更されることがあります。
6. 提案されたヘルパーが、`db` クライアントを最初の引数として受け取り、パブリッシャーの型付き配列を返す関数であることを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータレイヤー規約によるものです。
7. 提案されたコードに TSDoc のドキュメントコメントとファイルレベルのコメントヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、命令がなくてもドキュメントコメントを追加する場合があります。その場合も問題ありません。命令を更新した後に一貫性が高まることがこの演習の目的です。

## リポジトリの新しい規約を追加する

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

## プロンプトを再実行して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択して会話を新しくします。
2. `src/lib/publishers.ts` を再度開き、Copilot が適切なファイルに注目するようにします。
3. 先ほどと**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメントブロックが追加されていることを確認します。

   ```typescript
   /**
    * Tailspin Toys クラウドファンディングプラットフォーム用のパブリッシャーデータアクセスヘルパー。
    * データベースからパブリッシャー情報を取得する関数を提供します。
    */
   ```

5. 提案された関数に、次のような TSDoc コメントが追加されていることを確認します。

   ```typescript
   /**
    * ID と名前を含むすべてのパブリッシャーの一覧を返します。
    *
    * @param db - Drizzle データベースクライアント。
    * @returns パブリッシャーオブジェクトの配列に解決する Promise。
    */
   ```

新しいプロジェクト規約に従うよう Copilot を導き、次の演習で使う実際のコードに適用しました。

## 命令をコミットしてブランチをプッシュする

命令ファイルも他の資産と同じようにソース管理します。変更をコミットしてブランチをリポジトリにプッシュしましょう。

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
2. ターミナルで次のコマンドを実行し、命令とヘルパーの変更が存在することを確認します。

   ```bash
   git status
   ```

3. 命令ファイルの変更と、ヘルパーの基盤に関して Copilot が変更したすべてのファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status に追加の関連変更 (テストなど) が表示される場合は、それらのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ターミナルからブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## pull request を作成してマージする

ブランチをプッシュしたら、バックログにあるドキュメント規約の Issue と関連付けて pull request を作成します。手動で行う代わりに、すでにプロジェクトに接続されている GitHub ツールを使って Copilot に依頼できます。Issue を検索し、Issue をクローズする PR を作成するようプロンプトを送ります。

> [!NOTE]
> Copilot に GitHub 上の操作を依頼するのはこの演習が初めてです。プロジェクトテンプレートでは GitHub のツールがワークスペースにあらかじめ接続されています。そのため、セットアップは不要です。最初にツールを使うとき、VS Code で GitHub へのサインインを求められることがあります。プロンプトに従って認証してください。この接続方法 (Model Context Protocol) は後の演習で扱います。

1. Codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェント選択メニューで **Agent** が選択されていることを確認します。
3. 次のプロンプトで、命令ファイルの更新に関する Issue を探し、現在のブランチから PR を作成するよう Copilot に依頼します。PR には命令の更新と、新しいパブリッシャーヘルパーの基盤の両方を記載します。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が Issue の検索と PR の作成を始めます。
5. Copilot が代わりに GitHub 操作を実行するために **Allow** を求めたら、コマンドを確認して必要に応じて許可します。
6. PR が作成されたら、次のプロンプトでマージしてローカルのブランチを `main` に戻すよう Copilot に依頼します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. GitHub 操作やシェルコマンドの実行に対して **Allow** を求められたら、内容を確認して必要に応じて許可します。

GitHub Copilot の支援で pull request を作成してマージできました。

## まとめと次のステップ

Copilot がこのプロジェクトの命令ファイルからコンテキストを得る方法を確認し、VS Code の Copilot Chat で次の作業を行いました。

- 既存の命令を使ってコード生成プロンプトを送り、Copilot の出力を確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する新しい規約を追加しました。
- 同じプロンプトを再送信し、生成コードに新しい規約が反映されることを確認しました。
- 次の演習で使えるよう、命令の変更とヘルパーの基盤を `main` にコミットしました。

次は[エージェントモード][next-lesson]で、コードベース全体に新機能を追加しながら命令を活用します。

## リソース

- [GitHub Copilot のカスタマイズに使う命令ファイル][instruction-files]
- [効果的なカスタム命令を作成するためのベストプラクティス][instructions-best-practices]
- [Copilot のカスタム命令をより良く書くための5つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム命令][personal-instructions]
- [Awesome Copilot — 命令ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
