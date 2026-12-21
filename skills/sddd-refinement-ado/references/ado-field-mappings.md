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

### Step A: 画像のアップロード（原則: Azure CLI + `curl` によるバイナリ直接アップロード）

> [!WARNING]
> MCP の `wit_work_item_attachment_upload` は画像データを Base64 文字列としてツール引数に展開する仕様のため、数十 KB を超える画像では LLM の出力途中で**データ欠損（画像破損）**やコンテキスト圧迫が発生しやすい。
> 原則として MCP のアップロードツールは使わず、以下の **Azure CLI (`az`) + `curl` によるバイナリ直接アップロード** で無劣化アップロードを行うこと。

#### 推奨方法: `az account get-access-token` + `curl.exe --data-binary`

1. Step 1 で取得した Work Item の URL 等から `{organization}` と `{project}` を特定する。
2. Azure DevOps サービス全体を指す Microsoft 公式の公開固定リソース ID（全環境・全テナント共通: `499b84ac-1321-427f-aa17-267ca6975798`）を指定してアクセストークンを取得し、Attachments REST API へバイナリ送信する。

**Windows (PowerShell) の例**（※ PowerShell の `curl` は `Invoke-WebRequest` のエイリアスのため、必ず **`curl.exe`** を明示する）:

```powershell
# 1. Azure DevOps 用アクセストークンを取得（トークン値はチャットに出力しないこと）
# ※ 499b84ac-1321-427f-aa17-267ca6975798 は Azure DevOps サービスの Microsoft 公式公開固定 ID（全環境共通）
$token = az account get-access-token --resource 499b84ac-1321-427f-aa17-267ca6975798 --query accessToken -o tsv

# ※ 個人アカウント（MSA）やマルチテナント環境で 401 や HTML（サインイン画面）が返る場合は、
#    対象組織に紐づくテナント ID を指定して再取得する:
# $token = az account get-access-token --resource 499b84ac-1321-427f-aa17-267ca6975798 --tenant <TenantId> --query accessToken -o tsv

# 2. バイナリのまま無劣化アップロード
$org = "<Organization>"
$project = "<ProjectName>"
$fileName = "ui-mockup.png" # 英数字・ハイフン推奨（スペースや日本語がある場合はURLエンコード）
$filePath = "<ローカル画像ファイルパス>"

$response = curl.exe -sS -X POST `
  -H "Authorization: Bearer $token" `
  -H "Content-Type: application/octet-stream" `
  --data-binary "@$filePath" `
  "https://dev.azure.com/$org/$project/_apis/wit/attachments?fileName=$fileName&api-version=7.1"

# 3. レスポンス JSON から attachmentUrl を抽出
($response | ConvertFrom-Json).url
```

> [!TIP]
> - **macOS / Linux**: `curl.exe` を `curl` に読み替えて実行する。
> - **MSA / マルチテナント環境での認証エラー時**: `az account tenant list` 等で対象 ADO 組織に紐づくテナント ID を確認し、`--tenant <TenantId>` を付与する。
> - **レスポンス確認**: 成功すると `{"id": "...", "url": "https://dev.azure.com/.../_apis/wit/attachments/..."}` が返る。この `url` を Step B・Step C の `attachmentUrl` として使用する。
> - **セキュリティ**: 取得した `$token` の中身を標準出力やチャットに表示しないこと。

#### フォールバック: `wit_work_item_attachment_upload`（`az` CLI が使えない環境かつ軽量画像のみ）
`az` CLI が利用できない・認証できない環境で、かつ極めて軽量な画像を送る場合のみ使用する。大きい画像を無理に Base64 送信すると破損しやすいため、その場合は生成したローカル画像をユーザーに提示して手動添付を依頼すること。

```json
{
  "project": "<ProjectName>",
  "fileName": "ui-mockup.png",
  "content": "<事前圧縮したBase64エンコード画像データ>"
}
```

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