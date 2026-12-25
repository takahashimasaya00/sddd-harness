---
name: sddd-bootstrap-ado
description: >-
  Bootstrap a brand-new (greenfield) application or project into SDDD (Skill-Doc Driven Development) with Azure DevOps work item creation,
  without writing application code directly. Conducts structured grilling for product vision, MVP scope, and technology stack selection,
  then generates docs/adr/0001-technology-stack.md and baseline docs/spec/ templates (avoiding phantom specs) locally, and creates a ready-to-implement
  project setup PBI with child Tasks plus optional MVP draft Feature/PBIs in Azure DevOps via ADO MCP tools.
  Hands off scaffolding implementation to sddd-implement-ado and guides Web UI projects to run sddd-design-concept.
  Always trigger this skill whenever the user wants to start a new app or project from scratch with SDDD and Azure DevOps,
  bootstrap a greenfield repository with ADO work items, or mentions 'sddd-bootstrap-ado'.
---

# SDDD Greenfield Project Bootstrap for Azure DevOps (`sddd-bootstrap-ado`)

ゼロから新規アプリケーション・新規プロジェクト（グリーンフィールド / 0→1）を立ち上げる際に、**プロダクト企画・MVPスコープ整理・技術スタック選定**を `grilling` で合意形成し、リポジトリ内への**初期基盤ドキュメント（`docs/adr/`, `docs/spec/`）生成**と、**Azure DevOps 上へのセットアップ用 PBI・子Task 群および MVP 機能ドラフトの一括起票**を行うスキル。

既存のコードベースをリバースエンジニアリングする `sddd-init-docs` と対をなす「0→1 起点スキル」の Azure DevOps 連携版であり、本スキル自身はソースコード生成や CLI 実行・Git 操作を行わず、**即座に `sddd-implement-ado` で安全に足場構築（Walking Skeleton）を実行できる状態**までを設計・準備する。

---

## 核心原則

1. **責務分離（設計・準備に集中し、足場実装は `sddd-implement-ado` に委譲）**:
   - 本スキルは `docs/adr/`、`docs/spec/`（初期ベースライン）の生成、および Azure DevOps 上へのセットアップ PBI・子Task・MVP ドラフトの起票に集中する。
   - パッケージ初期化・Linter/Formatter・Git Hooks/commitlint・テスト基盤構築・最小疎通コードの実装は、起票したセットアップ PBI と子Task群を通じて `sddd-implement-ado`（または `sddd-implement-step-ado`）に実行させることで、ビルド・テスト検証・独立2パスコードレビュー・JIT同期・Task単位コミット・ADO State `Done` 更新の品質ゲートを通す。
2. **Phantom Spec（幻の仕様）の防止**:
   - 未実装の API・DBテーブル・画面詳細を確定仕様として `docs/spec/` に書き込まない。
   - `docs/spec/` には「プロダクト概要・合意した基本アーキテクチャ方針・未実装領域のプレースホルダ」のみを初期ベースラインとして配置し、実体仕様は各 Task 実装時の JIT 同期で育てていく。
3. **デザイン定義（`sddd-design-concept`）は後追い連携**:
   - 企画・技術選定の Grilling と UI/UX・デザイントークンの Grilling を混在させるとコンテキスト肥大化と意思決定疲れを招くため、デザイン定義は本スキル内で行わない。
   - Web UI を持つプロジェクトでは、完了報告にて「セットアップ実装前（または最初の UI 機能 PBI 設計前）に `sddd-design-concept` を実行する」導線を必ず案内する。
4. **ユーザー承認駆動の一括反映 (Human-in-the-Loop)**:
   - ローカルファイルの書き出しおよび Azure DevOps への Work Item 起票を行う前に、必ず出力内容と起票内容のプレビューを提示してユーザーから明示的な承諾（LGTM）を得る。

---

## 生成・起票対象

| 出力先 | 主な内容 |
| :--- | :--- |
| **`docs/adr/0001-technology-stack.md`** | 採用する技術スタック、選定理由、検討した代替案とトレードオフ、品質ゲート方針の記録 |
| **`docs/spec/system-architecture.md`** | 初期ベースライン（プロダクト概要、採用アーキテクチャ方針、ディレクトリ構成予定、API/外部連携プレースホルダ） |
| **`docs/spec/data-models.md`** | 初期ベースライン（データ永続化方針、主要ドメイン概念メモ、実装後追記用のプレースホルダ） |
| **`docs/spec/features.md`** | 初期ベースライン（プロダクト価値、MVPロードマップ概要、実装済み機能一覧のプレースホルダ） |
| **ADO 親 Feature（MVP 全体）** | MVP 初回リリース全体を束ねる親 `Feature` 1本（既存 Feature ID を指定された場合はそちらへ紐づけ） |
| **ADO セットアップ PBI ＋ 子Task群** | 親 Feature 配下の即 `sddd-implement-ado` 可能なセットアップ PBI（要件・受入基準・技術設計サマリー付き）＋ 段階的な子 `Task`（`Step 1: ...`〜） |
| **ADO MVP ドラフト PBI 群** *(任意・合意分)* | 同じ親 Feature 配下の主要機能 PBI ドラフト（セットアップ後に `sddd-refinement-ado` へ繋ぐための種） |

---

## ワークフロー手順

> [!NOTE]
> **ポリレポ / マルチルートワークスペース対応**: ワークスペース内に複数リポジトリ（複数ルート、または直下の子ディレクトリに複数の `.git`）が存在する場合は、[polyrepo-guidelines.md](./references/polyrepo-guidelines.md) を読み込み、そのルールを併せて適用すること。

### Step 1: プロジェクト事前チェック & Azure DevOps 接続先確認

1. ワークスペースの現状を確認する（空リポジトリか、既存の設定ファイル・ソースコード・`docs/` が存在するか）。
2. **既存コードベースがすでに十分存在する場合**:
   - 「すでに実装済みのアプリに SDDD を導入する場合は、既存コードから仕様書を自動生成できる `sddd-init-docs` の利用を推奨します」と案内し、それでも新規立ち上げ（または別モジュール新規追加）として `sddd-bootstrap-ado` を続行するかユーザーに確認する。
3. **既に `docs/spec/` や `docs/adr/` が存在する場合**:
   - 状況を報告し、上書きポリシー（A: 全面再構築 / B: 不足ファイルのみ生成 / C: キャンセル）を確認する。
4. **Azure DevOps 起票先プロジェクトの特定（必須）**:
   - 新規リポジトリからは起票先プロジェクトを自動推定できないため、**必ず最初に `core_list_projects` を実行して組織内の Azure DevOps プロジェクト一覧を取得・提示し、ユーザーに起票先プロジェクトを明示選択してもらう**（ユーザーのプロンプトで既にプロジェクト名が明示されている場合も、`core_list_projects` で実在確認を行う）。
   - 該当するプロジェクトが Azure DevOps 上にまだ存在しない場合は、先に Azure DevOps 側でプロジェクトを作成してから再実行するよう案内して中断する。
   - プロジェクト確定後、以下も併せて確認する（未指定の場合は Step 2 の初回ラウンドで確認してよい）：
     - プロセス種別に応じた Work Item Type（Scrum の `Product Backlog Item` か、Agile の `User Story` か）
     - 新規に MVP 全体の親 `Feature`（1本）を起票するか、既存の親 `Feature` ID に紐づけるか
     - 指定したい `AreaPath` / `IterationPath` / タグの有無（任意）

---

### Step 2: プロダクト企画 & 技術選定 Grilling（2段階フロンティア）

`grilling` 手法に基づき、推論ツリー（Design Tree）を展開してフロンティアの質問をラウンド制で投げかける。
各質問には、ベストプラクティスとプロジェクト特性を踏まえた **推奨解（`💡 推奨`）とその理由を必ず併記**すること。

#### 質問フォーマット
```markdown
🔹 **Q1** - **<質問タイトル>**: <背景および選択肢の比較>
💡 **推奨**: <推奨する方針とその理由>

---

🔹 **Q2** - **<質問タイトル>**: <背景および選択肢の比較>
💡 **推奨**: <推奨する方針とその理由>
```

#### フェーズ A: プロダクト企画 & MVP スコープの深掘り
1. **プロダクトの目的 & ターゲット (Why)**:
   - 誰のどんな課題を解決するアプリか？中核となる提供価値は何か？
2. **アプリ形態 & UI 有無**:
   - Webアプリ（SPA / SSR / フルスタック）、APIサーバー、CLIツール、モバイル、デスクトップ、モノレポ等のどれか？
   - Web UI を持つか？（後続の `sddd-design-concept` 導線とフロントエンド構成の判断に使用）
3. **MVP スコープ & 初期機能群 (What)**:
   - 最初のリリース（MVP）で必須となる主要機能は何か（3〜6個程度の PBI 候補に整理）？
   - 今回あえて作らない「スコープ外（Phase 2 以降）」は何か？
   - MVP 全体の親 `Feature` 配下に、セットアップ PBI に加えて MVP 機能群のドラフト PBI も同時に起票するか、まずは親 `Feature` ＋ セットアップ PBI（＋子Task）のみにするか？

#### フェーズ B: 技術スタック & 開発基盤・足場設計の深掘り
1. **主要技術スタック**:
   - 言語・フレームワーク（フロントエンド / バックエンド）、スタイリング手法、状態管理
   - データ永続化（DB / ORM / ストレージ）、認証・認可、デプロイ先・ホスティング
   - 検討した代替案と「なぜこれを選ぶか」のトレードオフ（`0001-technology-stack.md` に記録）
2. **品質ゲート & 検証コマンド体系**:
   - 採用する Linter / Formatter / 型チェック / テストフレームワーク（単体・結合・E2E）
   - **Git コミット時の機械的強制（Git Hooks & `commitlint`）** *(漏れ防止のため必ず確認する)*:
     - `pre-commit` フック（ステージ済みファイルへの Formatter / Linter 実行）および `commit-msg` フック（`commitlint` 等によるコミットメッセージ検証）の導入有無（デフォルト推奨: 導入する）と、技術スタックに応じたツール選定（例: Lefthook / Husky + `lint-staged` / `pre-commit` 等）
     - コミット規約は SDDD 標準（`sddd-commit-msg` 準拠: Conventional Commits 1.0.0・日本語記述・全行100文字以内）を前提とし、`@commitlint/config-conventional` 等を使う場合は英単語・固有名詞始まりの日本語件名が誤爆しないよう `subject-case` ルールを緩和/無効化する方針とする
   - `sddd-implement-ado` が Task 完了ごとに実行する標準検証コマンド（例: `npm run lint`, `npm run typecheck`, `npm test`, `npm run build`）
3. **足場（Walking Skeleton）の完了ライン（セットアップ PBI）**:
   - セットアップ PBI をどの粒度の子 Task（`Step 1: ...`, `Step 2: ...`）に分けるか？
   - 例:
     - `Step 1: プロジェクト初期化・ディレクトリ構成・基本設定`
     - `Step 2: Linter・Formatter・Git Hooks（pre-commit / commit-msg）・commitlint・テスト基盤および検証スクリプト整備`（フック導入に合意した場合は、Lint 違反や規約外コミットがブロックされる疎通確認まで完了条件に含める）
     - `Step 3: 最小骨格（初期画面表示または /health 疎通）とスモークテスト通過`

全フロンティアが解消し、方針が合意されたら Step 3 へ進む。

---

### Step 3: 生成物・ADO 起票プレビュー提示 & ユーザー承認 (LGTM)

Grilling で合意した内容を整理し、**ローカルファイル書き出しおよび Azure DevOps への起票を行う前に、必ずプレビューを提示してユーザーから明示的な承認（LGTM）を求める**。

#### 出力文章の品質原則
- **文章量を無理に削らない**: 単語の羅列や過度な体言止めを避け、初めてプロジェクトに参加する開発者や後続の AI エージェントが「なぜこの技術スタックを選び、どういう構成でアプリを立ち上げるのか」を迷わず理解できるよう、主語・述語のある自然な日本語で記述する。

#### プレビュー提示項目
1. **リポジトリ出力予定ファイル一覧**:
   - `docs/adr/0001-technology-stack.md`
   - `docs/spec/system-architecture.md`, `docs/spec/data-models.md`, `docs/spec/features.md`
2. **技術選定サマリー（`0001-technology-stack.md` の骨子）**:
   - 採用技術一覧、主な選定理由、トレードオフ
3. **Azure DevOps 起票予定一覧**:
   - 確定した対象プロジェクト名・AreaPath / IterationPath（指定時）
   - **親 Feature（MVP 全体）**（タイトル、プロダクト概要・MVPゴール・スコープ外。既存 Feature ID 紐づけ時はその ID）
   - **セットアップ PBI**（親 Feature 配下、タイトル、要件・受入基準、技術設計サマリー）＋ **子 Task 一覧**（`Step 1: ...`〜、対象ファイル、検証コマンド）
   - **MVP 機能ドラフト PBI 一覧**（同じ親 Feature 配下、起票に合意した場合のみ）

#### ユーザー確認の必須ルール
1. ユーザーから明示的な承諾（「OK」「反映して」「LGTM」など）を得るまで、**絶対に Step 4（ファイル書き出しおよび ADO 起票）に進まないこと**。
2. 修正要望や追加指示があった場合は、内容を調整して再度確認を得る。

---

### Step 4: ユーザー承認後の一括生成・Azure DevOps 起票

**Step 3 でユーザーから明示的な承認（LGTM）を得た後のみ**、ローカルドキュメント生成と Azure DevOps 起票を実行する。
ADO MCP の詳細パラメータは [ado-field-mappings.md](./references/ado-field-mappings.md) を参照。

#### 1. 初期技術選定 ADR (`docs/adr/0001-technology-stack.md`)
- [bootstrap-adr-template.md](./references/bootstrap-adr-template.md) に従い、採用技術スタック・選定理由・代替案との比較・品質ゲート方針・Consequences を記述する（Status: `Accepted`）。

#### 2. 初期仕様ベースライン (`docs/spec/`)
- [initial-spec-templates.md](./references/initial-spec-templates.md) に従い、以下の3ファイルを生成する：
  - `docs/spec/system-architecture.md`
  - `docs/spec/data-models.md`
  - `docs/spec/features.md`
- **Phantom Spec 禁止**: まだ実装されていない詳細な API エンドポイント・物理テーブル定義・画面詳細仕様は書かず、「初期ベースライン（未実装・実装完了時に JIT 同期で追記）」と明示する。

#### 3. Azure DevOps への親 Feature・セットアップ PBI・子Task 群の起票 (`wit_work_item_write`)
1. **親 Feature（MVP 全体）の起票**:
   - 既存の親 Feature ID が指定されていない場合、`wit_work_item_write`（`action: "create"`, `workItemType: "Feature"`）で MVP 全体の親 Feature（例: `[MVP] <アプリ名> 初回リリース`）を 1 本起票し、返却された ID を保持する（既存 Feature ID 指定時はその ID を使用）。
2. **セットアップ PBI の起票（親 Feature 配下）**:
   - `wit_work_item_write`（`action: "create"`, `workItemType: "Product Backlog Item"` または `"User Story"`）でセットアップ PBI を起票する。
   - `System.Description`（`format: "Markdown"`）に背景・目的、ユーザーストーリー、および `sddd-spec-ado` 準拠の `## 📐 技術設計サマリー (Technical Design)` を含める。
   - `Microsoft.VSTS.Common.AcceptanceCriteria`（`format: "Markdown"`）に受入基準を記載する。
   - `wit_work_item_link_write`（`action: "link"`, `type: "parent"`, `linkToId: <FeatureId>`）で親 Feature へ紐づける。
3. **セットアップ子 Task 群の一括起票 (`add_child`)**:
   - `wit_work_item_write`（`action: "add_child"`, `parentId: <SetupPbiId>`, `workItemType: "Task"`, `format: "Markdown"`）で一括起票する。
   - タイトルは必ず **`Step <番号>: <概要>`** とし（Work Item ID との混同防止）、本文は `sddd-implement-ado`（特に下級モデル）が迷わず実行できる標準テンプレート構造（`🎯 目的`、`🔗 前提・依存Step`、`📁 変更・新規作成対象ファイル`、`🛠️ 設計・実装方針`、`🚫 このStepの対象外`、`📝 仕様ドキュメント同期対象 (JIT Sync)`、`✅ 検証コマンド・完了条件`）に準拠する。

#### 4. MVP 機能群のドラフト PBI 起票 *(Step 2 で起票に合意した場合のみ)*
- 同じ親 Feature 配下に `wit_work_item_write`（`action: "add_child"`, `parentId: <FeatureId>`, `workItemType: "Product Backlog Item"` または `"User Story"`）で各 MVP 機能のドラフト PBI を一括起票する。
- ドラフト段階では実装詳細（How）に踏み込まず、背景・目的の骨子と受入基準ドラフトに留める（後続の `sddd-refinement-ado` で磨き上げる前提）。

---

### Step 5: 完了報告 & 次のアクション案内

すべてのファイル生成と ADO 起票が完了したら、成果物サマリー・起票済み Work Item 一覧・コミットメッセージ案・次のおすすめアクションを報告する。

#### 報告フォーマット例
```markdown
## 🎉 SDDD 新規プロジェクト基盤の立ち上げ（Bootstrap for ADO）が完了しました！

### 📁 リポジトリに生成されたドキュメント
- 🧭 [0001-technology-stack.md](file:///.../docs/adr/0001-technology-stack.md): 採用技術スタック・選定理由・品質ゲート方針
- 📄 [system-architecture.md](file:///.../docs/spec/system-architecture.md): 初期アーキテクチャベースライン
- 📄 [data-models.md](file:///.../docs/spec/data-models.md): データ永続化方針・初期ベースライン
- 📄 [features.md](file:///.../docs/spec/features.md): プロダクト概要・MVPロードマップベースライン

### 📌 Azure DevOps に起票されたワークアイテム（対象プロジェクト: `<ProjectName>`）
- **親 Feature（MVP 全体）**: `#<FeatureId>` <タイトル>
  - **セットアップ PBI**: `#<SetupPbiId>` <タイトル>
    - `#<TaskID1>` Step 1: <概要>
    - `#<TaskID2>` Step 2: <概要>
    - ...
  - **MVP 機能ドラフト** *(起票した場合のみ ID・タイトル一覧を記載)*

---

### 🚀 次のおすすめアクション（推奨順序）
1. **初回コミット & 作業ブランチの作成**:
   - 今回生成した `docs/` をベースブランチへコミットしたうえで、足場構築用の作業ブランチ（例: `feat/<SetupPbiId>-project-setup`）を作成してください（`sddd-implement-ado` の事前チェックをスムーズに通過できます）。
2. **デザインコンセプト策定（Web UI があるアプリの場合・推奨）**:
   - Web UI があるアプリなら、セットアップ実装前（または最初の UI 機能 PBI の設計前）に `sddd-design-concept` を実行して、`docs/design/concept.md` と `tokens.md` を定義してください！
3. **足場（Walking Skeleton）の自律実装**:
   - セットアップ PBI `#<SetupPbiId>` を指定して `sddd-implement-ado`（慎重に進めたい場合は `sddd-implement-step-ado`）を実行し、動く最小骨格とテスト・Lint基盤を構築します。
4. **MVP 機能開発の日常サイクルへ合流**:
   - 足場が完成したら、ADO に起票した MVP ドラフトの各 PBI に対して `sddd-refinement-ado` → `sddd-spec-ado` → `sddd-implement-ado` の通常サイクルを回してください。
```

- **コミットメッセージ案**: 報告の最後に、Conventional Commit 形式（`sddd-commit-msg` 規約準拠、各行100文字以内）の初回コミット用メッセージ案を提示する。

---

## 重要な注意事項

1. **Git 書き込み操作の禁止**:
   - 本スキル実行中は `git add` / `git commit` / `git checkout -b` 等の Git 書き込み操作を一切行わないこと（初回コミット・ブランチ作成はユーザーへ案内する）。
2. **アプリケーションコードの直接生成禁止**:
   - `package.json` やソースコード、フレームワーク CLI（`create-next-app`, `create-vite` 等）の実行は本スキルでは行わず、必ずセットアップ PBI の子Taskへ落とし込んで `sddd-implement-ado` に委ねる。
3. **ファイルリンクと日本語品質**:
   - 報告内のファイルリンクは Markdown 形式（`[basename](file:///absolute/path)`）で正しく記述し、ドキュメント本文および ADO Work Item 本文は主語・述語のある自然な技術日本語で記述すること。
