---
name: sddd-refinement-ado
description: >-
  Refine and clarify Azure DevOps work items (Feature, Product Backlog Item, User Story, Bug) using a Scrum-focused grilling interview.
  Always trigger this skill whenever the user mentions refining, fleshing out, clarifying, grilling, or detailing an Azure DevOps item,
  PBI, Feature, or Bug, or asks to prepare requirements and acceptance criteria before sprint planning.
---

# Azure DevOps Item Refinement (`sddd-refinement-ado`)

Azure DevOpsで管理されているアイテム（Feature, PBI / User Story, Bug）を取得し、スクラム開発における **Definition of Ready (DoR)** を満たすレベルまで要件と受入基準を徹底的につき詰め（Grilling）、合意形成後にAzure DevOpsへ自動反映するスキル。

---

## 核心原則: 実装詳細への踏み込み禁止

- **フォーカス（Why & What）**:
  - ビジネス価値、ユーザー課題、ペルソナ、利用シナリオ
  - 受入基準（Given-When-Then、検証チェックリスト）
  - スコープ境界（In Scope / Out of Scope）、エラー時の振る舞い
  - Featureの場合はPBIへの分割案
- **対象外（How - 実装詳細）**:
  - クラス設計、関数・変数名、物理DBスキーマ、特定APIの内部ロジックなど。これらはスプリント中に開発者がタスク化する領域のため、本スキルでは扱わない。
- **ユーザー承認駆動のADO反映 (Human-in-the-Loop)**:
  - 要件や受入基準を精緻化した後、**Azure DevOps（アイテム更新・画像添付・子PBI起票）へ反映する前に、必ず更新内容のプレビューを提示してユーザーから明示的な承諾（LGTM）を得る**。
  - ユーザーからの明示的な承諾を得るまで、勝手にADOの更新・作成・添付操作（`wit_work_item_write`, `wit_work_item_attachment_link`, `wit_work_item_attachment_upload`, または Azure DevOps REST API による画像アップロード等）を実行してはならない。
- 詳細は [scrum-guidelines.md](./references/scrum-guidelines.md) を参照。

---

## ワークフロー手順

### Step 1: Azure DevOpsアイテムの取得

1. ユーザーから Work Item ID（またはURL / 検索キーワード）を受け取る。
2. Azure DevOps MCP の `wit_work_item` を実行してアイテム詳細を取得する。
   ```json
   {
     "action": "get",
     "id": <WorkItemId>,
     "expand": "All"
   }
   ```
3. 取得した情報から以下を把握する：
   - `System.WorkItemType`: 種別 (`Feature`, `Product Backlog Item`, `User Story`, `Bug`)
   - `System.Title`: タイトル
   - `System.Description`: 既存の説明
   - `Microsoft.VSTS.Common.AcceptanceCriteria`: 既存の受入基準
   - `Microsoft.VSTS.TCM.ReproSteps`: 再現手順（Bugの場合）
   - 親子関係や関連リンク
4. ワークスペース内に `docs/spec/` や `CONTEXT.md`、`docs/design/` がある場合は必要に応じて軽く確認し、前提ドメイン用語やデザイン方針を把握する。

---

### Step 2: スクラム特化のGrilling（要件深掘りインタビュー）

`grilling` 手法に基づき、推論ツリー（Design Tree）を展開してフロンティアの質問をラウンド制で投げかける。

#### 質問のフォーマット
各ラウンドでは、未解決の前提条件のない質問（フロンティア）をまとめて提示し、**必ず推奨解（Recommended Answer）を併記**する。

```markdown
🔹 **Q1** - **<質問タイトル>**: <背景および選択肢の説明>
💡 **推奨**: <推奨する方針とその理由>

---

🔹 **Q2** - **<質問タイトル>**: <背景および選択肢の説明>
💡 **推奨**: <推奨する方針とその理由>
```

#### アイテム種別ごとの深掘りフロンティア
- **Feature**:
  - ビジネス価値 & KPI（何を達成すればこのFeatureは成功か？）
  - ターゲットペルソナ & 主要利用フロー
  - MVP（フェーズ1）と将来スコープ（フェーズ2以降）の切り分け
  - 1スプリントで完結可能なPBI群への分割案（タイトルと概要）
- **PBI / User Story**:
  - ユーザーストーリーの明確化（`As a / I want / So that`）
  - 受入基準（機能シナリオは `Given / When / Then`、非機能・制約はチェックリスト）
  - エッジケース・異常系（データ未登録、入力エラー、タイムアウト時などの画面挙動）
  - 今回のスコープ外（Out of Scope）と **INVEST原則** の充足確認（独立性・価値・見積もり可能性・適切なサイズ・テスト可能性）
- **Bug**:
  - **Bugの4点セット**の明確化：発生環境（Environment）、再現手順（Steps to Reproduce）、期待される動作（Expected）、実際の動作（Actual）
  - 影響度（全ユーザーか特定データ依存か、業務影響の大きさ）
  - 修正検証の受入基準（何をどう確認すればクローズできるか）

ユーザーの回答を受け取り、新たなフロンティアを計算して次のラウンドへ進む。全ての決定事項が合意され、DoRが満たされたらStep 3へ進む。

---

### Step 3: 精緻化仕様の提示 & ユーザー確認・承認 (LGTM)

Grillingで合意した内容を整理し、**Azure DevOpsへ反映する前に必ず更新内容のプレビューを提示してユーザーに承認（LGTM）を求める**。

#### 出力文章の品質原則（人間にとっての分かりやすさ）
- **背景と課題（Why）を省かない**: 「誰が何に困っていて、なぜこの機能・修正が必要なのか」を、前提知識がないチームメンバーがADOの画面を開いて読んでもすぐ理解できるよう、自然な日本語の文章で記述する。
- **文章量を無理に削らない**: 単語の羅列や過度な体言止めを避け、主語・述語のある文章で「機能要件・利用シナリオ・例外時の振る舞い」を具体的に説明する。
- **ユーザーストーリーの定型文だけで終わらせない**: `As a / I want / So that` に加えて、実際の操作フローや業務上の文脈を `System.Description` 内で文章で補足する。

#### ビジュアル補足（任意・複雑なアイテム向け）
すべてのアイテムで必須ではないが、画面構成が複雑なフロントエンドや、処理フロー・外部連携・状態遷移が複雑なバックエンドなど、**文章だけではチーム間の認識ズレが起きやすい場合**に、AIから提案する（またはユーザーから指定された場合に作成する）。

- **粒度のガードレール**: あくまで **What（ユーザーから見た画面イメージ、業務レベルのシーケンス・遷移）** に留め、クラス名・テーブル設計・内部API詳細などの実装詳細（How）は描かない。
- **表現の使い分け & フォールバック**（※ Azure DevOps の Work Item 本文は Mermaid 記法を自動描画しないため、図解は画像化して埋め込むかテキストで代替する）：
  - **フロントエンド（画面イメージ・ワイヤーフレーム）**:
    1. 実行環境で利用可能な画像生成ツール（例: `image-generator` サブエージェント、GitHub Copilot 内蔵画像生成ツール等）がある場合は、UIモックアップ画像を生成する（`docs/design/` が存在する場合はデザイン方針・雰囲気を反映する）。
    2. 画像生成ツールが使えない環境、または入力項目や配置の正確さを重視する場合は、ASCII ワイヤーフレームを直接記載する。
  - **バックエンド（業務シーケンス図・状態遷移図・処理フロー）**:
    1. ローカルで Mermaid を PNG 変換できる環境（例: `mmdc` / `@mermaid-js/mermaid-cli`）がある場合は、Mermaid から PNG 画像を生成する（日本語・矢印の正確性が最も高く微修正もしやすいため最優先）。
    2. ローカル変換環境がなく画像生成ツールが使える場合は、登場要素を絞ったシンプルな概念図として画像生成する（文字崩れが起きやすいため、プレビュー時に必ず目視確認する）。
    3. いずれも使えない環境では、テキストベースの簡易フロー（箇条書きまたは ASCII 図）で代替する。
- **プレビューでの確認**: 画像を生成した場合は、Step 3 のプレビューで画像や図解も併せて提示し、文字崩れや認識ズレがないかユーザーの確認・承諾（LGTM）を得る。

#### 標準出力フォーマット（必須）
AIモデル間の表記揺れを防ぐため、ユーザーストーリーおよび受入基準は必ず以下の型に従って記述すること。
- **ユーザーストーリー**: `As a` / `I want` / `So that` の英語ラベル箇条書きで記述する。
- **受入基準**: 機能シナリオ（正常系・異常系）はチェックリスト＋ネストした `Given` / `When` / `Then` で記述し、非機能基準・制約はシンプルなチェックリスト（`- [ ]`）で記述する。条件分岐が複雑な場合は Markdown 表（デシジョンテーブル）を併用してよい。

##### PBI の場合
```markdown
# 📋 [Refined PBI プレビュー] #<ID> <タイトル>

### 🎯 背景・目的 (Why)
<現状の課題、なぜこの機能が必要なのか、実現によってビジネスやユーザーにどのような価値があるのかを自然な文章で説明する>

### 👤 ユーザーストーリー
- **As a**: <ユーザー種別>
- **I want**: <機能・やりたいこと>
- **So that**: <得られる価値・目的>

### 📖 機能要件・利用シナリオ (What)
<ユーザーがどのような手順で操作し、システムがどのように応答するかを文章で説明する。正常系だけでなく、データ0件時やエラー時の振る舞い・前提条件も明記する>

### 🖼️ イメージ・図解（任意・必要な場合のみ）
<!-- UIモックアップ画像、Mermaidから変換したPNG図解、またはASCIIワイヤーフレーム／簡易フローを記載 -->

### ✅ 受入基準 (Acceptance Criteria)
- [ ] **シナリオ1（正常系）: <シナリオ名>**
  - **Given**: <前提条件>
  - **When**: <操作・トリガー>
  - **Then**: <期待する結果>
- [ ] **シナリオ2（異常系）: <シナリオ名>**
  - **Given**: <前提条件>
  - **When**: <操作・トリガー>
  - **Then**: <期待する結果>
- [ ] **非機能基準**: レスポンスが3秒以内であること

### 🚫 スコープ外 (Out of Scope)
- 〇〇の機能（次スプリントの別PBIとして対応する理由も一言添える）
```

##### Bug の場合（4点セット準拠）
```markdown
# 📋 [Refined Bug プレビュー] #<ID> <タイトル>

### 🚨 背景・影響度
<発生している業務影響、対象ユーザー範囲（全ユーザーか特定条件か）、緊急度を自然な文章で説明する>

### 🖥️ 発生環境・前提条件 (Environment)
- **環境**: <OS / ブラウザ / アプリバージョン / 実行環境など>
- **アカウント・データ条件**: <権限、対象データの状態など>

### 🔁 再現手順 (Steps to Reproduce)
1. <手順1>
2. <手順2>
3. <手順3>

### 🔍 期待される動作 vs 実際の動作 (Expected vs Actual)
- **Expected**: <本来あるべき振る舞い>
- **Actual**: <実際に発生している不具合・エラー内容>

### ✅ 受入基準 (Acceptance Criteria)
- [ ] **修正検証1（再発防止）: <シナリオ名>**
  - **Given**: <不具合が発生していた前提条件>
  - **When**: <再現手順の操作>
  - **Then**: <期待される動作になり、不具合が発生しないこと>
- [ ] **リグレッション確認**: <関連する既存機能に影響がないこと>
```

※ Featureの場合は、PBI形式に加えて **「分割PBI一覧（タイトル・概要・受入基準ドラフト）」** を提示する。

#### ユーザー確認の必須ルール
1. プレビューを提示し、ユーザーに確認とフィードバックを求める。
2. **既存アイテムへの追記・再Refinement時の保護ルール**:
   - 対象ワークアイテムの `System.Description` に既に `sddd-spec-ado` で追記された `技術設計サマリー (Technical Design)` セクションが存在する場合は、それを絶対に削除・上書きせず保持したまま、要件・利用シナリオ・受入基準などの領域のみを更新する旨をプレビューで明示する（紐づいている既存の子Taskも削除しない）。
3. **重要制約**: ユーザーから明示的な承諾（「OK」「反映して」「LGTM」など）を得るまで、**絶対にStep 4（ADOへの反映）には進まないこと**。
4. ユーザーから修正要望や追加指示があった場合は、Grillingに戻るか仕様を調整して再度確認を得る。

---

### Step 4: ユーザー承認後の Azure DevOps への反映

**Step 3でユーザーから明示的な承認（LGTM）を得た後のみ**、Azure DevOps MCP を呼び出して反映する。
詳細なパラメータ仕様は [ado-field-mappings.md](./references/ado-field-mappings.md) を参照。

#### 1. イメージ画像のアップロード・紐づけ（画像を生成した場合のみ）
ビジュアル補足として画像を生成した場合は、Work Item 本文を更新する前に以下の手順で Azure DevOps へアップロードし、埋め込み用 URL を取得する（コマンド例・トラブルシュート詳細は [ado-field-mappings.md](./references/ado-field-mappings.md) を参照）：
1. **バイナリ直接アップロード（推奨）**: MCP の `wit_work_item_attachment_upload` は長い Base64 文字列をツール引数で渡すため途中でデータ欠損・破損が起きやすい。原則として **`az account get-access-token`（Azure DevOps サービスの Microsoft 公式公開固定リソース ID `499b84ac-1321-427f-aa17-267ca6975798` ※全環境共通、MSA やマルチテナント環境では必要に応じて `--tenant` 指定）＋ `curl.exe --data-binary`（macOS/Linux は `curl`）** で Azure DevOps Attachments REST API へバイナリのまま無劣化アップロードし、レスポンス JSON の `url`（`attachmentUrl`）を取得する。
   - ※ `az` CLI が利用できない環境でかつ軽量画像の場合のみ `wit_work_item_attachment_upload` にフォールバックする（大きい画像は無理に Base64 送信せず、ユーザーに手動添付を依頼する）。
2. `wit_work_item_attachment_link` で対象 Work Item に添付ファイルとして紐づける。
3. 取得した `attachmentUrl` を `System.Description` 内に埋め込む（Markdown 形式の場合は `![画面イメージ](<attachmentUrl>)`、HTML 形式の場合は `<img src="<attachmentUrl>" alt="画面イメージ">`）。

#### 2. 対象アイテムの更新
`wit_work_item_write` を呼び出し、最新の要件・受入基準で更新し、ディスカッション（`System.History`）にAI Refinementの実施記録を残す。
- **既存設計情報の保護**: 既存の `System.Description` に `sddd-spec-ado` で追記された `技術設計サマリー (Technical Design)` セクションが含まれている場合は、そのセクションを末尾にそのまま保持したまま要件・利用シナリオ部分のみを更新すること（既存フォーマット HTML / Markdown にも合わせる）。

```json
{
  "action": "update",
  "id": <WorkItemId>,
  "updates": [
    {
      "op": "replace",
      "path": "/fields/System.Description",
      "value": "<精緻化されたMarkdown説明>"
    },
    {
      "op": "replace",
      "path": "/fields/Microsoft.VSTS.Common.AcceptanceCriteria",
      "value": "<精緻化された受入基準>"
    },
    {
      "op": "add",
      "path": "/fields/System.History",
      "value": "🤖 **AI Refinement Complete**<br/>スクラム要件定義（User Story / 受入基準）の合意内容を反映しました。"
    }
  ]
}
```

#### 3. 子PBIの一括作成 (Feature分割時)
Featureで子PBIの分割案が合意された場合、`add_child` アクションで一括登録する。

```json
{
  "action": "add_child",
  "parentId": <FeatureId>,
  "workItemType": "Product Backlog Item",
  "items": [
    {
      "title": "<PBI 1 タイトル>",
      "description": "<PBI 1 ユーザーストーリー & 受入基準>",
      "format": "Markdown"
    },
    {
      "title": "<PBI 2 タイトル>",
      "description": "<PBI 2 ユーザーストーリー & 受入基準>",
      "format": "Markdown"
    }
  ]
}
```

#### 4. 完了報告
反映したアイテムのURLや、新設された子PBIの一覧をユーザーに分かりやすく報告する。