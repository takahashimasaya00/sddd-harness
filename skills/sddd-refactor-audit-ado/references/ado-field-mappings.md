# Azure DevOps Work Item フィールド仕様 & MCP 呼び出しリファレンス (`sddd-refactor-audit-ado`)

Azure DevOps MCP (`azure-devops`) を利用して既存未完了 PBI を確認し、承認されたリファクタリング PBI を新規起票・親 Feature 紐づけする際のリファレンス。

---

## 1. 既存未完了 PBI の重複チェック (`wit_query`)

`wit_query` ツールの `wiql` アクションで、対象プロジェクトの未完了 PBI / User Story を取得する。

```json
{
  "action": "wiql",
  "project": "<ProjectName>",
  "wiql": "SELECT [System.Id], [System.Title], [System.State], [System.Tags] FROM WorkItems WHERE [System.TeamProject] = @project AND [System.WorkItemType] IN ('Product Backlog Item', 'User Story') AND [System.State] NOT IN ('Done', 'Closed', 'Removed') ORDER BY [System.ChangedDate] DESC",
  "top": 50
}
```

- 必要に応じて `wit_work_item`（`action: "get"`）で関連しそうな既存アイテムの詳細を確認し、すでに起票済みのリファクタリング候補を重複提案しないようにする。
- 取得したアイテムの `System.WorkItemType` から、対象プロジェクトが Scrum プロセス（`Product Backlog Item`）か Agile プロセス（`User Story`）かを判定する（デフォルトは `Product Backlog Item`）。

---

## 2. リファクタリング PBI の新規作成 (`wit_work_item_write`)

ユーザー承認後、`action: "create"` で PBI を新規作成する。

```json
{
  "action": "create",
  "project": "<ProjectName>",
  "workItemType": "Product Backlog Item",
  "fields": [
    {
      "name": "System.Title",
      "value": "<人間が価値を理解できるタイトル>"
    },
    {
      "name": "System.Description",
      "value": "## 🎯 背景・課題 (Why)\n...\n\n## 🔧 目指す状態 (What)\n...\n\n## 🚫 スコープ外 (Out of Scope)\n...\n\n## 📎 参考：検出箇所メモ（sddd-spec-ado 引き継ぎ用）\n...",
      "format": "Markdown"
    },
    {
      "name": "Microsoft.VSTS.Common.AcceptanceCriteria",
      "value": "- [ ] **振る舞い不変（リグレッションなし）**: ...\n- [ ] **構造改善の達成**: ...\n- [ ] **テスト安全網の確保**: ...",
      "format": "Markdown"
    },
    {
      "name": "System.Tags",
      "value": "refactoring; tech-debt"
    }
  ]
}
```

> [!TIP]
> - ユーザーから `System.AreaPath` や `System.IterationPath` の指定がある場合は、`fields` 配列に該当フィールドを追加する。
> - `System.Tags` はセミコロン区切り（`"refactoring; tech-debt"`）で複数タグを設定する。

---

## 3. 親 Feature への紐づけ（任意・`wit_work_item_link_write`）

ユーザーから親 Feature ID の指定があった場合、作成した PBI の ID に対して親リンクを追加する。

```json
{
  "action": "link",
  "project": "<ProjectName>",
  "updates": [
    {
      "id": <CreatedPbiId>,
      "linkToId": <ParentFeatureId>,
      "type": "parent",
      "comment": "Linked by sddd-refactor-audit-ado"
    }
  ]
}
```
