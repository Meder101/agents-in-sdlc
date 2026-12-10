---
title: "レッスン 8 - 機能の PR を作成してマージする"
description: "フィルタリング、命令、スキルの更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルタリングの実装、命令の更新、スキルの更新、品質保証 (QA) プロファイル、テストはすべて1つのブランチに保存されています。これらをまとめてレビューし、pull request を作成しましょう。星評価の pull request (PR) は自分でマージしました。今回は **Agent Merge** にプロセスを任せます。

> [!NOTE]
> 通常は、機能、命令の更新、スキルの更新、QA エージェントを複数の PR に分けます。ワークショップを簡潔にするため、フィルタリングと品質ワークフロー全体を1つの会話とブランチにまとめ、この PR に含めています。

このレッスンでは、次の内容を学習します。

- Agent Merge と、マージのライフサイクルを自動化する方法を理解する。
- 機能の変更全体と検証結果を確認する。
- フィルタリングの PR を作成する。
- レビュー後に Agent Merge を有効にし、PR がマージされたことを確認する。

## シナリオ

フィルタリングの作業を通じて、Copilot で機能の計画、実装、検証を行いました。Tailspin Toys では、開発者がマージを許可する管理権限を維持したまま、残りの PR 作業を自動化したいと考えています。

## Agent Merge とは

**Agent Merge** は pull request を取り込むための残りの作業を自動化します。有効にすると、Copilot は CI チェックの失敗の修正、レビューコメントへの対応、必要な場合のリベースなど、PR を妨げている問題に取り組みます。その後、リポジトリで許可されていれば GitHub の自動マージを有効にします。

ここまでは、ユーザー自身が **Merge pull request** を選択してきました。Agent Merge にその作業を任せることもできます。有効にする前に、作業をレビューして問題がないことを確認してください。

## Agent Merge で PR を管理する

すべてのコードを作成したら、レビューして PR を作成し、残りの手順を Agent Merge に任せます。

1. Codespace に戻ります。
2. `/agent` を入力してエージェントダイアログを開きます。
3. 一覧から **Default** を選択して <kbd>Enter</kbd> を押します。
4. `/pr create` コマンドで新しい PR を作成します。
5. `/pr agentmerge` を実行して Agent Merge を有効にします。
6. Copilot は PR の継続的インテグレーションを確認します。すべて成功すると、マージを実行します。
7. Copilot から「PR #14 was squash-merged successfully.」のようなメッセージが届いたことを確認します。

> [!IMPORTANT]
> Agent Merge は、必須の承認、ブランチ保護、マージキュー、リポジトリの設定、権限不足を回避しません。処理がブロックされた場合は報告された理由を確認し、リポジトリで許可されていれば、レビュー済みのマージを手動で完了してください。

## まとめと次のステップ

コードの生成、テスト、検証に加えて、pull request のプロセスも自動化しました。このレッスンでは、次の作業を行いました。

- Agent Merge と、マージのライフサイクルを自動化する方法を学びました。
- 機能の変更全体と検証結果を確認しました。
- フィルタリングの PR を作成しました。
- レビュー後に Agent Merge を有効にし、PR がマージされたことを確認しました。

次は[コンテキスト、モデル、共有、任意のクラウドへの委任に使う][next-lesson] Copilot CLI のスラッシュコマンドを確認します。

## リソース

- [Copilot CLI で pull request を管理する][manage-prs]
- [Copilot CLI コマンドリファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
