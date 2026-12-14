---
slug: ja-jp/real-world-development/cloud
title: "GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** を使うと、GitHub Copilot がクラウド上で非同期に作業できます。GitHub で作業を割り当てると、cloud agent がバックグラウンドでリポジトリを調査し、変更を加えてプルリクエストを作成します。

演習では、cloud agent が従うカスタム命令を追加し、GitHub Issue を割り当てて実装させます。カスタムエージェントを使って agent の方針を調整し、agents dashboard でセッションを監視および操作し、プルリクエストをレビューして結果を反復改善します。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと codespace を作成 |
| [1. カスタム命令][ex1] | コンテキスト | cloud agent が従うカスタム命令を追加 |
| [2. Cloud Agent][ex2] | 非同期エージェント | Copilot cloud agent に Issue を割り当て |
| [3. カスタムエージェント][ex3] | 特殊エージェント | カスタムエージェントを確認して使用 |
| [4. エージェントの管理][ex4] | 監視 | エージェント セッションを監視して操作 |
| [5. 反復改善][ex5] | レビュー | PR をレビューし、Copilot の作業を反復改善して次のステップを選択 |

## 前提条件

ワークショップに参加する前に、次を確認してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、または Enterprise** プランを設定した GitHub アカウント
- [ ] アカウントまたは組織で GitHub Copilot cloud agent が有効になっていること

> [!TIP]
> 有料プランを利用していませんか？ GitHub Education の認定を受けた学生は、[GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用するエージェント、MCP、コード レビュー、Copilot CLI の機能が含まれます。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> cloud agent は **Copilot Student、Pro、Pro+、Business、Enterprise** で利用できます。Copilot Free を除くすべてのプランで利用可能です。Copilot Business または Enterprise の場合は、管理者が組織で有効にする必要があります。

> [!NOTE]
> この構成では MCP を扱いません。Copilot で MCP サーバーを使用する方法は、[CLI 構成](../cli/) または [VS Code 構成](../vscode/) を参照してください。

## はじめに

**[演習 0: 前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
