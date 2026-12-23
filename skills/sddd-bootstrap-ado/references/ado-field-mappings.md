# Azure DevOps ワークアイテム起票マッピング (`sddd-bootstrap-ado`)

`sddd-bootstrap-ado` で Azure DevOps MCP ツールを使用して、新規プロジェクト立ち上げ用の Feature / セットアップ PBI / 子 Task / MVP ドラフト PBI を起票する際の標準パラメータガイド。

---

## 0. 起票先プロジェクトの事前確認（必須）

`core_list_projects` を呼び出して組織内のプロジェクト一覧を取得し、ユーザーに起票先 `<ProjectName>` を明示選択してもらう（プロンプトで指定済みの場合も実在確認を行う）。

---

## 1. 親 Feature（MVP 全体）の新規起票

既存の親 Feature ID が指定されていない場合、MVP 全体を束ねる親 Feature を 1 本起票する。

```json
{
  "action": "create",
  "project": "<ProjectName>",
  "workItemType": "Feature",
  "fields": [
    { "name": "System.Title", "value": "[MVP] <アプリ名> 初回リリース" },
    { "name": "System.Description", "value": "<プロダクト概要・MVPゴール・スコープ外（Markdown）>", "format": "Markdown" },
    { "name": "System.Tags", "value": "mvp; bootstrap" }
  ]
}
```

---

## 2. セットアップ PBI の新規起票

Scrum プロセス環境では `workItemType: "Product Backlog Item"`、Agile プロセス環境では `workItemType: "User Story"` を使用する。

```json
{
  "action": "create",
  "project": "<ProjectName>",
  "workItemType": "Product Backlog Item",
  "fields": [
    { "name": "System.Title", "value": "プロジェクト初期足場構築（Walking Skeleton）" },
    { "name": "System.Description", "value": "<背景・目的・ユーザーストーリー・技術設計サマリー（Markdown）>", "format": "Markdown" },
    { "name": "Microsoft.VSTS.Common.AcceptanceCriteria", "value": "<受入基準チェックリスト（Markdown）>", "format": "Markdown" },
    { "name": "System.Tags", "value": "bootstrap; setup" }
  ]
}
```

※ `AreaPath` / `IterationPath` がユーザーから指定されている場合は、`System.AreaPath` / `System.IterationPath` フィールドを併せて設定する。

### 親 Feature へのリンク（必須）
`wit_work_item_link_write` を使用して、セットアップ PBI を親 Feature 配下へ紐づける：
```json
{
  "action": "link",
  "project": "<ProjectName>",
  "updates": [
    {
      "id": <SetupPbiId>,
      "linkToId": <FeatureId>,
      "type": "parent"
    }
  ]
}
```

---

## 3. セットアップ子 Task 群の一括起票 (`add_child`)

`wit_work_item_write` の `add_child` アクションで、セットアップ PBI 配下に子 Task を一括起票する。
タイトルは Work Item ID との混同を避けるため、必ず **`Step <番号>: <概要>`** 形式とする。

```json
{
  "action": "add_child",
  "project": "<ProjectName>",
  "parentId": <SetupPbiId>,
  "workItemType": "Task",
  "items": [
    {
      "title": "Step 1: プロジェクト初期化とディレクトリ構成整備",
      "description": "<sddd-spec-ado 準拠の標準 Task テンプレート（Markdown）>",
      "format": "Markdown"
    },
    {
      "title": "Step 2: Linter・Formatter・テスト基盤および検証スクリプト整備",
      "description": "<sddd-spec-ado 準拠の標準 Task テンプレート（Markdown）>",
      "format": "Markdown"
    }
  ]
}
```

---

## 4. MVP 機能ドラフト PBI の一括起票（任意・合意分）

- 同じ親 Feature 配下に `action: "add_child"`, `parentId: <FeatureId>`, `workItemType: "Product Backlog Item"`（Agile 環境は `"User Story"`）で一括起票する。
- ドラフト段階であることが分かるよう、必要に応じて `System.Tags` に `mvp; draft` を付与する。
