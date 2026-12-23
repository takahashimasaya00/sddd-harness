---
name: sddd-refactor-audit-ado
description: >-
  Audit an existing codebase for maintainability and structural technical debt (duplicated logic, bloated responsibilities, dead code, pattern drift, spec/ADR drift, and test coverage gaps) without modifying source code,
  check existing open Azure DevOps PBIs to avoid duplicates, present a prioritized impact-vs-risk diagnostic report,
  and create human-readable refactoring Product Backlog Items (tagged refactoring; tech-debt, with optional parent Feature link) in Azure DevOps only for user-selected items (Human-in-the-Loop).
  Always trigger this skill whenever the user asks to audit code quality, find technical debt, identify refactoring candidates, run a codebase health check with Azure DevOps PBI creation, or mentions 'sddd-refactor-audit-ado'.
---

# Azure DevOps Codebase Refactoring Audit (`sddd-refactor-audit-ado`)

既存コードベースと仕様ドキュメント（`docs/spec/`, `docs/adr/`, `docs/design/`）を横断調査し、**保守性・構造品質の観点**から技術的負債・リファクタリング候補を洗い出す診断スキル（Azure DevOps 連携版）。

ソースコード自体は一切変更せず、Azure DevOps 上の既存未完了 PBI との重複も確認したうえで、発見した負債を「**効果 × リスク/規模**」の優先度付きレポートとして提示し、**ユーザーが選択・承認した項目のみ**を人間が優先度判断しやすい Why/What 形式の **リファクタリング PBI**（`Product Backlog Item`、`refactoring; tech-debt` タグ付き、親 Feature 紐づけ任意）として Azure DevOps へ起票する（実際の詳細設計・安全な段階的書き換えは後続の `sddd-spec-ado` → `sddd-implement-ado` に委ねる）。

---

## 核心原則

1. **ローカルコード非変更 & Git書き込み禁止（Read-Only Local + 承認付き ADO 起票のみ）**:
   - 本スキルは対象リポジトリのソースコード・テスト・設定ファイル・ドキュメントを一切変更しない。
   - Git 操作は読み取り系（`git log`, `git status` 等）のみとし、`git add`, `git commit`, `git checkout` 等の書き込み操作は一切実行しない。
2. **保守性・構造品質の 6 観点に集中（`sddd-refactor-audit` と完全統一）**:
   - AI・人間双方の継続開発を阻害する **6 つの保守性・構造品質観点**（重複ロジック / 肥大化・責務過多 / デッドコード / パターンの揺れ / 設計ドリフト / テスト安全網の穴）に集中して診断する。詳細は [audit-criteria.md](./references/audit-criteria.md) を参照。
3. **「人間の言葉（Why / What）」への翻訳と How の分離**:
   - リファクタリング PBI 本文（`System.Description` / `Microsoft.VSTS.Common.AcceptanceCriteria`）に、関数名・行番号・具体的な書き換え手順（How）を羅列しない。
   - 「何が困っていて放置するとどうなるか（Why）」「外部仕様を変えずに構造としてどうなれば嬉しいか（What）」「振る舞い不変を保証する受入基準（Acceptance Criteria）」を、チームメンバーや将来の自分が ADO ボード上で優先度判断できる自然な日本語文章で記述する。
   - 検出した具体的なファイルパスや箇所は、後続の `sddd-spec-ado` への引き継ぎ用として `System.Description` 末尾の **「参考：検出箇所メモ」** に簡潔にまとめる。
4. **既存未完了 ADO Work Item との重複防止**:
   - Azure DevOps MCP の `wit_query`（WIQL）等で既存の未完了 PBI（`State` が `Done` / `Closed` / `Removed` 以外）を事前確認し、すでに起票済みのリファクタリング・機能改修と重複する提案を避ける。
5. **ユーザー選択・承認駆動の ADO 起票（Human-in-the-Loop）**:
   - 診断レポートを提示し、**ユーザーが明示的に選択・承認（LGTM）した項目のみ** `wit_work_item_write`（および親 Feature 指定時は `wit_work_item_link_write`）で Azure DevOps に作成する。承認前に ADO への書き込み操作を一切実行してはならない。
6. **独立コンテキスト活用 & 長文時の Markdown 出力（コンテキスト保護）**:
   - 広範囲スキャン時は、読み取り専用の独立サブエージェント（上位・高性能モデル推奨）を活用してコンテキスト肥大化を防ぐ。
   - 検出件数が多い場合（目安: 5件以上、または100行超）は詳細レポートを Markdown ファイル（Artifact 等、リポジトリを汚さない場所）へ出力し、チャットにはサマリー・リンク・選択用の番号付き一覧のみを提示する。

---

## ワークフロー手順

> [!NOTE]
> **ポリレポ / マルチルートワークスペース対応**: ワークスペース内に複数リポジトリ（複数ルート、または直下の子ディレクトリに複数の `.git`）が存在する場合は、[polyrepo-guidelines.md](./references/polyrepo-guidelines.md) を読み込み、そのルールを併せて適用すること。

### Step 1: 診断スコープ & ADO 起票先情報の事前確認（Read-Only）

調査に着手する前に、以下を確認する（すでにユーザーのプロンプトで明示されている項目は再質問しない）：

1. **診断対象スコープ**:
   - 未指定の場合は、以下の選択肢を提示して希望を確認する（お任せも可）：
     - **A. プロジェクト全体（ホットスポット優先）**: 変更頻度が高い箇所や規模の大きいモジュールを中心に全体横断スキャン
     - **B. 特定ディレクトリ・機能領域**: 気になっているフォルダや機能（例: `src/features/order/`）に絞って深掘り
     - **C. 直近の変更周辺**: 直近のコミット群（例: 直近 2 週間 / 直近 20 コミット）で変更が集中した周辺領域を点検
2. **ADO プロジェクト / 親 Feature 紐づけの希望（任意）**:
   - 対象 ADO プロジェクトが不明な場合は `core_list_projects` 等で確認する。
   - 起票するリファクタリング PBI を特定の親 Feature に紐づけたい場合は、その Feature ID をヒアリングする（未指定なら単独 PBI として起票）。
3. **特に気になっている領域・背景（任意）**:
   - ユーザー視点で気になっている保守上の痛みがあれば併せてヒアリングする。

---

### Step 2: ドキュメント・既存 ADO バックログ・コードベースの横断調査（Read-Only）

1. **ドキュメントの最優先読み込み**:
   - `docs/spec/`, `docs/adr/`, `docs/design/`（および存在すれば `CONTEXT.md`）を最優先で読み込み、プロジェクト本来のアーキテクチャ方針・命名/設計ルール・デザイン基準を把握する。
2. **既存未完了 ADO PBI の確認**:
   - Azure DevOps MCP の `wit_query`（`action: "wiql"`）を用いて、対象プロジェクト内の未完了 `Product Backlog Item` / `User Story`（特に `refactoring` / `tech-debt` タグ付きや関連領域のアイテム）を取得し、重複提案を防ぐ。また、プロジェクトのプロセス種別（Scrum: `Product Backlog Item` / Agile: `User Story`）も併せて確認する。詳細は [ado-field-mappings.md](./references/ado-field-mappings.md) を参照。
3. **コードベースの横断スキャン**:
   - [audit-criteria.md](./references/audit-criteria.md) の **6 つの保守性・構造品質観点** に従い、対象スコープを調査する。
   - 大規模リポジトリでは闇雲に全ファイルを読み込まず、ディレクトリ構成・ファイルサイズ・`git log` の変更頻度（ホットスポット）・類似パターンの検索から優先度の高い候補を効率的に絞り込む（サブエージェント利用可能時は読み取り専用サブエージェントを活用する）。
   - すべての検出項目について、**事実・証拠（ファイルパス、重複箇所、該当する `docs/spec/` や `docs/adr/` の記述、テスト有無など）** を裏付ける。根拠のない推測や主観的な好みだけの指摘は除外する。
   - **1 PBI = 1 テーマ（INVEST 原則）**: 関連する複数の小さな汚れは意味のある単位にまとめ、逆に巨大すぎる負債は段階的に着手できる粒度に分割して候補化する。

---

### Step 3: 優先度付き診断レポートの提示 & PBI 化項目の選択・承認

調査結果を整理し、ユーザーに診断レポートを提示する。

#### 1. 診断レポートの構成
1. **診断サマリー**:
   - 対象スコープ、参照した `docs/`、確認した既存未完了 ADO PBI の有無
   - 検出件数サマリー（観点別・優先度別）と全体所感（良い点・特に早めに手を入れるべき領域）
2. **優先度マトリクス一覧（ユーザー選択用）**:
   - 各候補に通し番号（`#1`, `#2`, ...）を振り、一目で比較できる表を提示する。

```markdown
| # | タイトル（人間の言葉） | 観点 | 保守性効果 | リスク / 規模 | テスト安全網 | 推奨度 |
| :-: | :--- | :--- | :---: | :---: | :---: | :---: |
| #1 | 日付表示ロジックの重複解消による修正漏れ防止 | 重複ロジック | 高 | 低 / 小 | 一部あり | ⭐⭐⭐ |
| #2 | 注文処理の責務分離による改修コスト削減 | 肥大化・責務過多 | 高 | 中 / 中 | あり | ⭐⭐ |
```

3. **各候補の詳細（Why / What / 根拠 / リスク）**:
   - 各 `#番号` について、「現状の痛み（Why）」「目指す状態（What）」「確認された根拠（ファイル群・テスト有無）」「放置した場合のリスク」を簡潔かつ分かりやすい日本語で説明する。

#### 2. 長文時の Markdown ファイル出力（コンテキスト保護）
- 検出候補が **5 件以上** ある場合、または出力が長大になる（目安: 100 行超）場合は、詳細レポート全体を **Markdown ファイル**（Artifact 機能がある環境では Artifact、それ以外はリポジトリを汚さない一時ディレクトリ等）に出力する。
- チャット欄には、ファイルへのリンク、診断サマリー、および選択用の **番号付き優先度マトリクス表** のみを提示する。

#### 3. ユーザー選択と ADO 起票プレビュー承認（必須ゲート）
1. レポート提示後、ユーザーに以下を確認する：
   - **どの番号（例: `#1, #2` / なし）を ADO にリファクタリング PBI として起票するか**
   - 紐づけたい親 Feature ID・AreaPath・IterationPath の指定があるか（なければデフォルトで単独 PBI 作成）
2. 選択された項目について、ADO に登録する **タイトル・Work Item Type（`Product Backlog Item`）・タグ（`refactoring; tech-debt`）・Why/What 本文・受入基準・親 Feature（指定時）のプレビュー** を提示し、明示的な承認（LGTM）を得る。
   - ※候補が 1〜2 件など少なく、レポート時点で PBI プレビュー相当の情報を明示済みで、ユーザーが「`#1` をそのまま ADO に起票して」と明示承認した場合は、そのまま Step 4 へ進んでよい。
3. **重要制約**: ユーザーから明示的な承認を得るまで、**絶対に Step 4（ADO への作成・リンク操作）へ進まないこと**。

---

### Step 4: 承認されたリファクタリング PBI の Azure DevOps への起票

**Step 3 でユーザーが選択・承認した項目のみ**、Azure DevOps MCP を使って起票する。
詳細なパラメータ仕様は [ado-field-mappings.md](./references/ado-field-mappings.md) を参照。

#### 1. リファクタリング PBI の新規作成 (`wit_work_item_write`)
選択された各項目に対して `action: "create"` で PBI を作成する：
- `workItemType`: `Product Backlog Item`（Agile プロセス環境の場合は `User Story`）
- `System.Title`: 人間が価値を理解できるリファクタリング PBI タイトル
- `System.Description`（`format: "Markdown"`）: `## 🎯 背景・課題 (Why)`, `## 🔧 目指す状態 (What)`, `## 🚫 スコープ外 (Out of Scope)`, `## 📎 参考：検出箇所メモ（sddd-spec-ado 引き継ぎ用）`
- `Microsoft.VSTS.Common.AcceptanceCriteria`（`format: "Markdown"`）: 振る舞い不変・構造改善・テスト安全網の受入基準チェックリスト
- `System.Tags`: `"refactoring; tech-debt"`（ユーザー指定タグがあれば併記）
- 必要に応じて `System.AreaPath` / `System.IterationPath` を設定

#### 2. 親 Feature への紐づけ（ユーザーが親 Feature ID を指定した場合のみ）
- `wit_work_item_link_write`（`action: "link"`）を使用して、作成した PBI に `type: "parent"`, `linkToId: <FeatureId>` のリンクを追加する。

#### 3. 完了報告 & 次のアクション案内
- 起票した ADO PBI の一覧（Work Item ID・タイトル・タグ・親 Feature リンク有無・URL）を分かりやすく報告する。
- 次工程として「着手したい PBI の ID を指定して `sddd-spec-ado`（設計・子 Task 起票）→ `sddd-implement-ado`（Task ごとの安全な自動実装・独立レビュー・自動コミット・Done 更新）へ進める」流れを簡潔に案内する。
