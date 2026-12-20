# Azure DevOps Work Item フィールド仕様 & MCP 呼び出しリファレンス

Azure DevOps MCP (`azure-devops`) を利用して Work Item の取得・更新・子アイテム作成を行う際のリファレンスです。

---

## 1. アイテム情報の取得

`wit_work_item` ツールを使用してアイテムの詳細を取得します。

```json
{
  "action": "get",
  "id": <WorkItemId>,
  "expand": "All"
}
```

### 取得データの主要フィールド
- `fields["System.WorkItemType"]`: アイテム種別 (`Feature`, `Product Backlog Item`, `User Story`, `Bug` など)
- `fields["System.Title"]`: タイトル
- `fields["System.Description"]`: 説明（HTML または Markdown）
- `fields["Microsoft.VSTS.Common.AcceptanceCriteria"]`: 受入基準（Feature, PBI）
- `fields["Microsoft.VSTS.TCM.ReproSteps"]`: 再現手順（Bug）
- `fields["System.AreaPath"]`: エリアパス
- `fields["System.IterationPath"]`: イテレーションパス
- `fields["System.State"]`: ステータス (`New`, `Approved`, `Committed`, etc.)
- `relations`: 関連リンク（親アイテム、子アイテム、関連PRなど）

---

## 2. アイテム情報の更新

`wit_work_item_write` ツールを使用して精緻化した内容を反映します。

### 基本パラメータ
```json
{
  "action": "update",
  "id": <WorkItemId>,
  "updates": [
    {
      "op": "replace",
      "path": "/fields/System.Description",
      "value": "<精緻化したDescription (Markdown/HTML)>"
    },
    {
      "op": "replace",
      "path": "/fields/Microsoft.VSTS.Common.AcceptanceCriteria",
      "value": "<精緻化した受入基準 (Markdown/HTML)>"
    },
    {
      "op": "add",
      "path": "/fields/System.History",
      "value": "🤖 **AI Refinement Complete**<br/>要件および受入基準を精緻化・合意内容を反映しました。"
    }
  ]
}
```

> [!NOTE]
> - 該当フィールドが元々存在しない（空の）場合は `op: "add"` または `op: "replace"` を使用します。
> - `System.History` は常に `op: "add"` でディスカッションにコメントを追記できます。

### アイテム種別ごとの反映対象フィールド

| 種別 | 主な反映フィールド | パス |
| :--- | :--- | :--- |
| **Feature** | 概要・価値・スコープ<br/>受入基準・KPI<br/>履歴コメント | `/fields/System.Description`<br/>`/fields/Microsoft.VSTS.Common.AcceptanceCriteria`<br/>`/fields/System.History` |
| **PBI / Story** | ユーザーストーリー・背景<br/>受入基準 (Given-When-Then等)<br/>履歴コメント | `/fields/System.Description`<br/>`/fields/Microsoft.VSTS.Common.AcceptanceCriteria`<br/>`/fields/System.History` |
| **Bug** | 背景・影響度と4点セット（Environment / Steps to Reproduce / Expected / Actual）<br/>修正検証の受入基準（Given / When / Then・リグレッション）<br/>履歴コメント | `/fields/Microsoft.VSTS.TCM.ReproSteps` (または `System.Description`)<br/>`/fields/Microsoft.VSTS.Common.AcceptanceCriteria`<br/>`/fields/System.History` |

---

## 3. 子PBIの一括作成 (Feature分割時)

FeatureのGrillingによって複数のPBIに分解された場合、`action: "add_child"` でFeature配下に子PBIを一括作成します。

```json
{
  "action": "add_child",
  "parentId": <FeatureId>,
  "workItemType": "Product Backlog Item",
  "items": [
    {
      "title": "PBI 1 タイトル",
      "description": "### 🎯 背景・目的 (Why)\n...\n### 👤 ユーザーストーリー\n...\n### 📖 機能要件・利用シナリオ (What)\n...\n### ✅ 受入基準 (Acceptance Criteria)\n...",
      "format": "Markdown"
    },
    {
      "title": "PBI 2 タイトル",
      "description": "### 🎯 背景・目的 (Why)\n...\n### 👤 ユーザーストーリー\n...\n### 📖 機能要件・利用シナリオ (What)\n...\n### ✅ 受入基準 (Acceptance Criteria)\n...",
      "format": "Markdown"
    }
  ]
}
```

> [!TIP]
> プロジェクトのプロセスが `Agile` の場合は `workItemType: "User Story"`、`Scrum` の場合は `workItemType: "Product Backlog Item"` を指定します（事前にFeatureのコンテキストや既存アイテムの種別から判定）。

---

## 4. 画像のアップロードと Work Item への埋め込み（任意）

複雑な PBI 等で画面イメージや図解画像（PNG 等）を添える場合は、添付ファイルとしてアップロードした上で `System.Description` にインライン埋め込みします。

> [!NOTE]
> Azure DevOps の Work Item 本文は Wiki と異なり **Mermaid 記法を自動描画しない**ため、シーケンス図等を視覚的に表示したい場合は PNG 等の画像に変換してから以下の手順で埋め込みます。

### Step A: 画像のアップロード (`wit_work_item_attachment_upload`)
画像ファイルを Base64 エンコードしてアップロードし、返却される `attachmentUrl` を取得します。

```json
{
  "project": "<ProjectName>",
  "fileName": "ui-mockup.png",
  "content": "<Base64エンコードした画像データ>"
}
```

> [!TIP]
> Base64 文字列が大きすぎるとコンテキスト圧迫やサイズ上限の原因になるため、必要に応じて事前にリサイズ・圧縮して軽量化してからエンコードすること。

### Step B: Work Item への添付リンク紐づけ (`wit_work_item_attachment_link`)
取得した `attachmentUrl` を対象 Work Item の Attachments タブにも紐づけます。

```json
{
  "project": "<ProjectName>",
  "workItemId": <WorkItemId>,
  "attachmentUrl": "<Step Aで取得したURL>",
  "comment": "AI Refinement イメージ画像"
}
```

### Step C: `System.Description` へのインライン埋め込み
Step A で取得した `attachmentUrl` を本文に埋め込んで `wit_work_item_write` で更新します。

- **Markdown 形式のフィールドの場合**:
  ```markdown
  ### 🖼️ イメージ・図解
  ![画面イメージ](<attachmentUrl>)
  ```
- **HTML 形式のフィールドの場合**:
  ```html
  <h3>🖼️ イメージ・図解</h3>
  <img src="<attachmentUrl>" alt="画面イメージ" />
  ```

> [!NOTE]
> 既存 Work Item の `System.Description` が HTML 形式で管理されている場合、Markdown 記法 `![...](...)` をそのまま送ると文字列として表示されることがあるため、対象フィールドの既存フォーマットに合わせて記述すること。また、作業用に生成した一時画像ファイルがワークスペース内に残る場合は、アップロード完了後に不要な一時ファイルを削除して作業ツリーをクリーンに保つこと。