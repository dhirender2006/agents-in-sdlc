---
title: "レッスン 8 - 機能 PR の作成とマージ"
description: "フィルター機能、指示、スキルの更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使用します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

フィルター機能の実装、指示の更新、スキルの更新、品質保証 (QA) プロファイル、テストを 1 つのブランチに保存しました。これらをまとめてレビューし、プルリクエストを作成します。星評価のプルリクエスト (PR) は自分でマージしましたが、今回は **Agent Merge** にプロセスを管理させます。

> [!NOTE]
> 通常は、機能、指示の更新、スキルの更新、QA エージェントを複数の PR に分けます。ワークショップを簡略化するため、フィルター機能と品質に関するワークフロー全体を 1 つのセッションとブランチで進め、そのすべての作業をこの PR にまとめました。

このレッスンでは、次のことを行います。

- Agent Merge と、マージのライフサイクルを自動化する方法を学ぶ。
- 機能 PR 全体と検証の証拠を確認する。
- レビュー後にのみ Agent Merge を許可し、PR のマージを確認する。

## シナリオ

フィルター機能のワークフローを通じて、Copilot を使って機能を計画、実装、検証しました。Tailspin Toys では、開発者がマージを許可する権限を保ったまま、残りの PR 作業を自動化したいと考えています。

## Agent Merge とは

**Agent Merge** を使うと、GitHub Copilot app で pull request をマージするまでの残りの作業を自動化できます。有効にすると、アプリのセッションが pull request を読み取り、失敗した継続的インテグレーション (CI) チェックの修正、レビューコメントへの対応、必要に応じたリベースなど、マージを妨げている項目を解決します。その後、GitHub で許可され次第マージします。Agent Merge はバックグラウンドで動作し、アプリを再起動しても継続します。pull request がマージされると自動的に停止します。

ここまでは、自分で **Merge pull request** を選択してきました。Agent Merge にその作業を任せることもできます。ただし、コードの編集とマージには、引き続き明示的な許可が必要です。マージ権限を付与する前に、許可される操作と作業内容をレビューしてください。

## Agent Merge で PR を管理する

コードの作成とレビューが完了したので、Agent Merge に PR の処理を任せます。

1. エージェントピッカーで **Default agent** を選択します。
2. **Create PR** の横にあるドロップダウンを選択します。
3. **Agent Merge** を選択します。ボタンが **Agent Merge** に変わります。
4. **Agent Merge** ボタンを選択してプロセスを開始します。ドロップダウンの項目を選択しただけでは開始されません。

Agent Merge のプロセスが始まります。次の処理を行います。

- タイトルと説明を付けてプルリクエストを作成します。
- Issue からセッションを開始した場合は、説明本文で関連する Issue を参照します。
- ターゲット ブランチにリベースするか、マージ競合に対処します。
- CI プロセスを監視し、すべてのチェックが通過することを確認します。
- 他の開発者や Copilot code review からのフィードバックがないか PR を監視し、コメントを解決するために変更を加えます。
- 必要に応じて、すべてが成功した後に PR を自動的にマージします。

すべてのチェックが通過した後に、Agent Merge が PR もマージするようにします。

5. マージを許可する前に、PR の差分と検証の証拠をレビューします。
6. **Agent Merge** の横にあるドロップダウンを選択します。
7. **Merge pull request** にチェックが付いていることを確認します。
8. エージェントに明示的にマージを依頼します。

   ```plaintext
   Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
   ```

9. 進行状況を確認し、報告されたブロッカーに対応します。続行する前に、PR の状態が **Merged** であることを確認します。マージ権限が有効になっていることやエージェントが実行中であることだけでは、マージ完了の確認になりません。

> [!IMPORTANT]
> Agent Merge は、リポジトリの保護や権限不足を回避しません。続行する前に、ブロッカーを解決してください。

## まとめと次のステップ

コード生成、テストと検証、プルリクエストの処理など、開発プロセスの複数の部分を自動化しました。具体的には、次のことを行いました。

- Agent Merge と、マージのライフサイクルを自動化する方法を学びました。
- 機能 PR 全体と検証の証拠を確認しました。
- レビュー後にのみ Agent Merge を許可し、PR のマージを確認しました。

次は、[既存のキャンバスを使い、トリアージキャンバスを作成し][next-lesson]、エージェントと一緒に作業を確認、計画、視覚化する方法を学びます。

## リソース

- [GitHub Copilot app で Issue とプルリクエストを管理する][managing-issues-prs]
- [GitHub Copilot app について][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
