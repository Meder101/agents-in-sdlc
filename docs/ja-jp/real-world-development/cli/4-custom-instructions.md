---
title: "レッスン 4 - カスタム命令で Copilot を導く"
description: "リポジトリの命令を確認し、ドキュメントの規約を追加して、フィルタリングのコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使ううえで、コンテキストは重要です。特定の方法でタスクを実行してほしい場合、その指針を Copilot が参照できるようにします。[命令ファイル][instruction-files]では、必要なコードだけでなく、コードの構成方法も伝えられます。フィルタリング機能を作成したので、Copilot が使用した命令を確認し、ドキュメントの規約を追加して、コードに適用します。

このレッスンでは、次の内容を学習します。

- リポジトリの命令やパスを対象とした命令ファイルがエージェントにどのように適用されるかを確認する。
- コーディング規約に従うよう、命令ファイルを更新する。
- 命令ファイルがコードに与える影響を確認する。

## シナリオ

Tailspin Toys の開発チームには、開発手法に関するガイドラインと要件があります。たとえば、次のとおりです。

- コメントには、コードの内容を繰り返すのではなく、意図や自明でない判断を説明する。
- `db/` と `src/lib/` のエクスポート関数には、目的、パラメーター、戻り値を説明する TSDoc/JSDoc を付ける。`db` 引数を注入できる場合は、その引数も記載する。
- 再利用可能な Astro コンポーネントには `Props` コントラクトを記述し、関連コードが変わったらコメントも更新する。
- 既存の書式設定と lint のガイダンスを維持する。

命令ファイルを使い、Copilot がこれらの開発手法に沿って作業できるよう情報を提供します。

## 命令ファイル

カスタム命令を使うと、コーディングスタイルや要件を Copilot に伝え、意図に合った提案やコードスニペットを得やすくなります。好みのコーディング規約、ライブラリ、コードコメントの書き方などを指定できます。リポジトリ全体や、特定の種類のファイルに対して命令ファイルを作成できます。

命令ファイルには次の2種類があります。

- `.github/copilot-instructions.md`: リポジトリ内のすべてのリクエストで Copilot に渡される単一の命令ファイルです。多くのリクエストに関係するプロジェクト全体の情報を記載します。
- `.github/instructions/*.instructions.md`: 特定の言語、ファイル種別、タスク向けのガイドラインを記載する命令ファイルです。

> [!NOTE]
> その他の命令形式やサポート状況は、環境によって異なります。特定の形式を使用する前に、[カスタム命令のサポート状況][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム命令を確認する

スタータープロジェクトには、すでに命令ファイルが含まれています。変更前に内容を確認して、影響を理解しましょう。

1. Codespace に戻ります。
2. Codespaces エディターで (ターミナルではなく) `.github/copilot-instructions.md` を開きます。
3. プロジェクトの簡単な説明やコーディングガイダンスを確認します。この命令は、リポジトリでの Copilot とのすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開き、ファイルを確認します。Astro、Drizzle データレイヤー、テストなどの命令があります。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、適用対象のファイルを決める glob を指定します。
6. `.github/instructions/drizzle.instructions.md` を開き、他の命令ファイルや既存プロジェクトファイルへのリンクを確認します。複雑な命令を小さく再利用可能なファイルに分け、参考例へのリンクを記載できます。

## チームのガイダンスに合わせて命令ファイルを更新する

既存のファイルは出発点として十分ですが、TypeScript にドキュメントコメントを追加するという要件がありません。`copilot-instructions.md` にこの規約を追加します。

1. `.github/copilot-instructions.md` で **Code formatting guidance** という見出しのセクションを探します。およそ35行目にあります。
2. 最後の箇条書きに、次の内容を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

変更は自動的に保存されます。

## 更新したガイダンスを使う

Copilot CLI は会話の開始時にリポジトリの命令を読み込みます。フィルタリング機能のコンテキストを保ったまま、新しいガイダンスを読み込むため会話を終了して再開します。

1. フィルタリングの会話が開いている場合は `/exit` を入力して閉じます。Copilot CLI は会話を自動的に保存します。
2. リポジトリのルートで、`game-filters-cli` ブランチから保存済みの会話を再開します。

   ```bash
   copilot --resume
   ```

   プロンプトが表示された場合はフィルタリングの会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. 次のプロンプトで、更新したガイダンスを適用するよう Copilot に依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。新しい TSDoc コメントが追加され、内容を正確に説明していることを確認してください。

## まとめと次のステップ

Copilot CLI が命令ファイルからコンテキストを読み込む方法を確認し、新しい規約を機能に適用しました。具体的には次の作業を行いました。

- リポジトリの命令とパスを対象とした命令ファイルがエージェントにどう適用されるかを確認しました。
- コーディング規約に従うよう命令ファイルを更新しました。
- 命令ファイルがコードに与える影響を確認しました。

次は、再利用可能な `quality-checks` スキルを[カスタマイズして実行し][next-lesson]、lint とテストを一貫して実行できるようにします。

## リソース

- [Copilot CLI のカスタム命令を追加する][instruction-files]
- [効果的なカスタム命令を作成するためのベストプラクティス][instructions-best-practices]
- [Copilot のカスタム命令をより良く書くための5つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 命令ファイルなどのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
