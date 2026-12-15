---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の 2 つの演習では、ユーザー体験の改善と機能追加を目的とする 3 つのタスクを Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクは、GitHub.com の[エージェント ページ][agents-page]など、さまざまなツールで管理できます。この Mission control では、オープンなプルリクエスト (PR) があるすべてのエージェント タスクを確認できます。実行内容を調べたり、進行中のセッションに追加のガイダンスを与えたりできます。

このレッスンでは、次のことを行います。

- エージェント ページで cloud agent のタスクを監視する。
- 進行中のセッションに追加機能を依頼する。

## シナリオ

高コントラストモードを作成するようエージェントに依頼した後、チームはライトモードも同時に追加するのがよいと考えました。サイトのスタイルと切り替え機能を更新しているため、同じ作業に含めるのが合理的です。高コントラストとライトモードの両方を追加するよう、エージェントに指示します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状態を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メインと左側のペインにあるタスク一覧を確認します。次のようなタスクが表示されます。
   - コードベースのドキュメントの更新。
   - ゲームを変更する API の生成。
   - Web サイトへの高コントラストモードの追加。
3. 実行中のタスクを選択し、Copilot が実行した操作を確認します。
   - リポジトリからコードを checkout する。
   - Copilot 用の環境を作成する。
   - MCP サーバーを設定する。
   - 割り当てられたタスクを完了するための各種操作を実行する。

> [!NOTE]
> 表示される手順は Copilot の作業状況やアプローチによって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認します。PR と変更されたファイルを確認し、追加で監視できます。

## cloud agent に指示を追加する

実行中のタスクを確認できたので、高コントラストモードに取り組んでいる Copilot にライトモードの切り替えも追加するよう依頼します。

1. 高コントラストモードを追加するセッションを選択します。正確なタイトルは Copilot が付けた名前や作業状況によって異なります。

   ![Mission control のアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業を開始したことが表示されるまで数分待ちます。次のようなメッセージが表示されたら作業開始の合図です。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![エージェント ページで、作業中の Copilot セッションに追加指示を送るダイアログが強調表示されたスクリーンショット](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送ります。
5. Copilot がプロンプトを確認し、作業に含めることを確認します。

## Copilot に作業を続けさせる

前と同じように、Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で実行していた手順が終わった後、追加の依頼を作業に取り込みます。

処理には数分かかります。ここまでに学習した内容を振り返りましょう。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent の監視とガイダンスの中心となる Copilot agents ページを確認しました。進行中および完了したタスクを追跡し、実行内容をレビューして、進行中のタスクに追加の指示を送れます。

次の内容を学びました。

- Mission control とエージェント ページで cloud agent のタスクを監視する。
- 進行中のセッションに追加機能を依頼する。

Copilot がアクセシビリティ機能を完成させたら、次は[作成されたプルリクエストを反復して改善][next-lesson]します。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
