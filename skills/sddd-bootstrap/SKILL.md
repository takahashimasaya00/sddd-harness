---
name: sddd-bootstrap
description: >-
  Bootstrap a brand-new (greenfield) application or project into SDDD (Skill-Doc Driven Development) without writing application code directly.
  Conducts structured grilling for product vision, MVP scope, and technology stack selection, then generates docs/adr/0001-technology-stack.md,
  baseline docs/spec/ templates (avoiding phantom specs), an MVP parent Feature (docs/backlog/001-mvp-release/feature.md),
  a ready-to-implement project setup PBI with child Tasks under docs/backlog/002-project-setup/, and optional MVP draft PBIs.
  Hands off scaffolding implementation to sddd-implement and guides Web UI projects to run sddd-design-concept.
  Always trigger this skill whenever the user wants to start a new app or project from scratch with SDDD, bootstrap a greenfield repository,
  or mentions 'sddd-bootstrap'.
---

# SDDD Greenfield Project Bootstrap (`sddd-bootstrap`)

ゼロから新規アプリケーション・新規プロジェクト（グリーンフィールド / 0→1）を立ち上げる際に、**プロダクト企画・MVPスコープ整理・技術スタック選定**を `grilling` で合意形成し、**SDDD（スキル＆ドキュメント駆動開発）の初期基盤ドキュメントおよびセットアップ用バックログ（`docs/backlog/`）**を一括生成するスキル。

既存のコードベースをリバースエンジニアリングする `sddd-init-docs` と対をなす「0→1 起点スキル」であり、本スキル自身はソースコード生成や CLI 実行・Git 操作を行わず、**即座に `sddd-implement` で安全に足場構築（Walking Skeleton）を実行できる状態**までを設計・準備する。

---

## 核心原則

1. **責務分離（設計・準備に集中し、足場実装は `sddd-implement` に委譲）**:
   - 本スキルは `docs/adr/`、`docs/spec/`（初期ベースライン）、`docs/backlog/`（セットアップPBI・子Task・MVPドラフト）の生成に集中する。
   - パッケージ初期化・Linter/Formatter・Git Hooks/commitlint・テスト基盤構築・最小疎通コードの実装は、生成した `002-project-setup` の子Task群を通じて `sddd-implement`（または `sddd-implement-step`）に実行させることで、ビルド・テスト検証・独立2パスコードレビュー・JIT同期・Task単位コミットの品質ゲートを通す。
2. **Phantom Spec（幻の仕様）の防止**:
   - 未実装の API・DBテーブル・画面詳細を確定仕様として `docs/spec/` に書き込まない。
   - `docs/spec/` には「プロダクト概要・合意した基本アーキテクチャ方針・未実装領域のプレースホルダ」のみを初期ベースラインとして配置し、実体仕様は各 Task 実装時の JIT 同期で育てていく。
3. **デザイン定義（`sddd-design-concept`）は後追い連携**:
   - 企画・技術選定の Grilling と UI/UX・デザイントークンの Grilling を混在させるとコンテキスト肥大化と意思決定疲れを招くため、デザイン定義は本スキル内で行わない。
   - Web UI を持つプロジェクトでは、完了報告にて「セットアップ実装前（または最初の UI 機能 PBI 設計前）に `sddd-design-concept` を実行する」導線を必ず案内する。
4. **ユーザー承認駆動のファイル書き出し (Human-in-the-Loop)**:
   - すべてのドキュメント・バックログファイルを書き出す前に、必ず出力予定ファイル一覧と内容のプレビューを提示してユーザーから明示的な承諾（LGTM）を得る。

---

## 生成対象ドキュメント・バックログ

| 出力先 | 主な内容 |
| :--- | :--- |
| **`docs/adr/0001-technology-stack.md`** | 採用する技術スタック、選定理由、検討した代替案とトレードオフ、品質ゲート方針の記録 |
| **`docs/spec/system-architecture.md`** | 初期ベースライン（プロダクト概要、採用アーキテクチャ方針、ディレクトリ構成予定、API/外部連携プレースホルダ） |
| **`docs/spec/data-models.md`** | 初期ベースライン（データ永続化方針、主要ドメイン概念メモ、実装後追記用のプレースホルダ） |
| **`docs/spec/features.md`** | 初期ベースライン（プロダクト価値、MVPロードマップ概要、実装済み機能一覧のプレースホルダ） |
| **`docs/backlog/001-mvp-release/feature.md`** | MVP 全体の親 Feature（`status: ready`、プロダクト価値・MVPゴール・スコープ外・子PBI一覧） |
| **`docs/backlog/002-project-setup/`** | 親 Feature 配下の即 `sddd-implement` 可能なセットアップPBI（`pbi.md`: `status: ready`、技術設計サマリー付き）＋ 段階的な子Task群（`task-01-*.md`〜、`status: todo`） |
| **`docs/backlog/003-*/` 〜** *(任意・合意分)* | 同じ親 Feature 配下の MVP 主要機能 PBI ドラフト（`status: draft`）。セットアップ後に `sddd-refinement` へ繋ぐための種 |

---

## ワークフロー手順

> [!NOTE]
> **ポリレポ / マルチルートワークスペース対応**: ワークスペース内に複数リポジトリ（複数ルート、または直下の子ディレクトリに複数の `.git`）が存在する場合は、[polyrepo-guidelines.md](./references/polyrepo-guidelines.md) を読み込み、そのルールを併せて適用すること。

### Step 1: プロジェクト事前チェック & 状態確認

1. ワークスペースの現状を確認する（`.git` の有無、空ディレクトリか、既存の設定ファイル・ソースコード・`docs/` が存在するか）。
2. **Git リポジトリが未初期化（`.git` が存在しない）場合**:
   - ワークスペースルート（ポリレポ構成の場合は対象の子ディレクトリ）に `.git` が存在しない場合、本スキル自身では `git init` を実行しないため、**「まだ Git リポジトリとして初期化されていない（`.git` が存在しない）こと」** を必ずユーザーに知らせる。
   - あわせて、「後続の `sddd-implement` では Git 管理（クリーンな作業ツリー・ブランチ作成・自動コミット）が前提となるため、あらかじめ `git init` を実行しておくか、本スキル完了後の初回コミット前に `git init` を行ってください」と案内する（他の確認事項がなければ、この案内を添えてそのまま Step 2 の初回 Grilling を開始してよい）。
3. **既存コードベースがすでに十分存在する場合**:
   - 「すでに実装済みのアプリに SDDD を導入する場合は、既存コードから仕様書を自動生成できる `sddd-init-docs` の利用を推奨します」と案内し、それでも新規立ち上げ（または別モジュール新規追加）として `sddd-bootstrap` を続行するかユーザーに確認する。
4. **既に `docs/spec/` や `docs/adr/` が存在する場合**:
   - 状況を報告し、以下の方針を確認する：
     - **A) 全面再構築（バックアップ推奨）**: 既存の `docs/` をバックアップした上で新規生成する。
     - **B) 不足ファイルのみ生成**: 存在しないファイルのみ作成し、既存 `docs/backlog/` の最大番号から連番で採番する。
     - **C) キャンセル**: 生成を中止する。
5. 問題がなければ Step 2 へ進む。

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
   - 親 Feature（MVP 全体）配下に、セットアップ PBI に加えて MVP 機能群のドラフト PBI（`status: draft`）も同時に生成するか、まずは親 Feature ＋ セットアップ PBI のみにするか？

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
   - `sddd-implement` が Task 完了ごとに実行する標準検証コマンド（例: `npm run lint`, `npm run typecheck`, `npm test`, `npm run build`）
3. **足場（Walking Skeleton）の完了ライン (`002-project-setup`)**:
   - セットアップ PBI をどの粒度の子 Task に分けるか？
   - 例:
     - `Step 1`: プロジェクト初期化・ディレクトリ構成・基本設定（TypeScript / パッケージ導入）
     - `Step 2`: Linter / Formatter / Git Hooks（`pre-commit`・`commit-msg`）・`commitlint` / テスト基盤・検証スクリプト整備（フック導入に合意した場合は、Lint 違反や規約外コミットがブロックされる疎通確認まで完了条件に含める）
     - `Step 3`: 最小の動く骨格（初期画面表示または `/health` エンドポイント疎通）とスモークテスト通過

全フロンティアが解消し、方針が合意されたら Step 3 へ進む。

---

### Step 3: 生成物プレビュー提示 & ユーザー承認 (LGTM)

Grilling で合意した内容を整理し、**ファイルを書き出す前に必ず出力予定パスと内容のプレビューを提示してユーザーから明示的な承認（LGTM）を求める**。

#### 出力文章の品質原則
- **文章量を無理に削らない**: 単語の羅列や過度な体言止めを避け、初めてプロジェクトに参加する開発者や後続の AI エージェントが「なぜこの技術スタックを選び、どういう構成でアプリを立ち上げるのか」を迷わず理解できるよう、主語・述語のある自然な日本語で記述する。

#### プレビュー提示項目
1. **出力予定ファイル一覧**:
   - `docs/adr/0001-technology-stack.md`
   - `docs/spec/system-architecture.md`, `docs/spec/data-models.md`, `docs/spec/features.md`
   - `docs/backlog/001-mvp-release/feature.md`（親 Feature）
   - `docs/backlog/002-project-setup/pbi.md` および子Task群（`task-01-*.md`〜）
   - MVP 機能ドラフト群（生成に合意した場合：`docs/backlog/003-*/pbi.md` 等）
2. **技術選定サマリー（`0001-technology-stack.md` の骨子）**:
   - 採用技術一覧、主な選定理由、トレードオフ
3. **親 Feature (`001-mvp-release`) とセットアップ PBI (`002-project-setup`)・子Task一覧のプレビュー**:
   - 親 Feature のゴール・スコープ外、セットアップ PBI の目的・受入基準・技術設計サマリー、各子Taskのタイトル・対象ファイル・検証コマンド
4. **MVP ドラフト一覧（合意した場合のみ）**:
   - 採番・出力パス・タイトル・概要一覧

#### ユーザー確認の必須ルール
1. ユーザーから明示的な承諾（「OK」「反映して」「LGTM」など）を得るまで、**絶対に Step 4（ファイル書き出し）に進まないこと**。
2. 修正要望や追加指示があった場合は、内容を調整して再度確認を得る。

---

### Step 4: ユーザー承認後の一括ファイル生成

**Step 3 でユーザーから明示的な承認（LGTM）を得た後のみ**、以下のファイルを順次生成する。

#### 1. 初期技術選定 ADR (`docs/adr/0001-technology-stack.md`)
- [bootstrap-adr-template.md](./references/bootstrap-adr-template.md) に従い、採用技術スタック・選定理由・代替案との比較・品質ゲート方針・Consequences を記述する（Status: `Accepted`）。

#### 2. 初期仕様ベースライン (`docs/spec/`)
- [initial-spec-templates.md](./references/initial-spec-templates.md) に従い、以下の3ファイルを生成する：
  - `docs/spec/system-architecture.md`
  - `docs/spec/data-models.md`
  - `docs/spec/features.md`
- **Phantom Spec 禁止**: まだ実装されていない詳細な API エンドポイント・物理テーブル定義・画面詳細仕様は書かず、「初期ベースライン（未実装・実装完了時に JIT 同期で追記）」と明示する。

#### 3. 親 Feature（MVP 全体）の作成 (`docs/backlog/001-mvp-release/feature.md`)
- フォーマット・YAMLフロントマターは [backlog-format.md](./references/backlog-format.md) に従う（既存バックログがある場合は連番を繰り上げる）。
- MVP 全体を束ねる親 Feature として `001-mvp-release/feature.md`（`status: ready`）を作成し、プロダクトの目的・ターゲット・MVP ゴール・スコープ外、および配下の子 PBI（セットアップ PBI ＋ MVP 機能ドラフト群）へのリンク一覧を記載する。

#### 4. セットアップ PBI & 子Task群 (`docs/backlog/002-project-setup/`)
- **`pbi.md`（`status: ready`、`parent: "../001-mvp-release/feature.md"`）**:
  - `sddd-refinement` + `sddd-spec` 完了後と同等の構造（背景・目的、ユーザーストーリー、受入基準、スコープ外、`## 📐 技術設計サマリー (Technical Design)`、`### 📋 子Task一覧`）で出力する。
- **`task-01-*.md` 〜 `task-XX-*.md`（`status: todo`）**:
  - `sddd-implement` / `sddd-implement-step`（特に下級モデル）が迷わず実装・検証・JIT同期を実行できるよう、以下の標準テンプレート構造に必ず準拠する：
    - `# Step X: <概要>`
    - `### 🎯 目的 (Goal)`
    - `### 🔗 前提・依存Step` *(該当する場合)*
    - `### 📁 変更・新規作成対象ファイル`（テーブル形式）
    - `### 🛠️ 設計・実装方針`（導入パッケージ/設定、ディレクトリ・処理フロー、注意点）
    - `### 🚫 このStepの対象外 (Out of Scope)` *(該当する場合)*
    - `### 📝 仕様ドキュメント同期対象 (JIT Sync)`（`docs/spec/` へ反映すべき要点）
    - `### ✅ 検証コマンド・完了条件`（実行コマンドとチェックリスト）

#### 5. MVP 機能群の初期ドラフト *(Step 2 で生成に合意した場合のみ)*
- 親 Feature 配下の子 PBI として各機能 PBI ドラフト（`docs/backlog/003-<slug>/pbi.md`〜、`status: draft`、`parent: "../001-mvp-release/feature.md"`）を生成する。
- ドラフト段階では実装詳細（How）に踏み込まず、背景・目的の骨子と受入基準ドラフトに留める（後続の `sddd-refinement` で磨き上げる前提）。

---

### Step 5: 完了報告 & 次のアクション案内

すべてのファイル生成が完了したら、成果物サマリー・コミットメッセージ案・次のおすすめアクションを報告する。

#### 報告フォーマット例
```markdown
## 🎉 SDDD 新規プロジェクト基盤の立ち上げ（Bootstrap）が完了しました！

### 📁 生成された成果物
- 🧭 [0001-technology-stack.md](file:///.../docs/adr/0001-technology-stack.md): 採用技術スタック・選定理由・品質ゲート方針
- 📄 [system-architecture.md](file:///.../docs/spec/system-architecture.md): 初期アーキテクチャベースライン
- 📄 [data-models.md](file:///.../docs/spec/data-models.md): データ永続化方針・初期ベースライン
- 📄 [features.md](file:///.../docs/spec/features.md): プロダクト概要・MVPロードマップベースライン
- 🎯 [001-mvp-release/feature.md](file:///.../docs/backlog/001-mvp-release/feature.md): MVP 全体親 Feature
- 🛠️ [002-project-setup/pbi.md](file:///.../docs/backlog/002-project-setup/pbi.md): 足場構築PBI（子Task 計 X 件）
  - [Step 1: ...](file:///.../docs/backlog/002-project-setup/task-01-xxx.md)
  - ...
- 📝 MVP 機能ドラフト（計 Y 件） *(生成した場合のみ一覧記載)*

---

### 🚀 次のおすすめアクション（推奨順序）
1. **初回コミット & 作業ブランチの作成**:
   - 今回生成した `docs/` をベースブランチへコミットしたうえで、足場構築用の作業ブランチ（例: `feat/002-project-setup`）を作成してください（`sddd-implement` の事前チェックをスムーズに通過できます）。
2. **デザインコンセプト策定（Web UI があるアプリの場合・推奨）**:
   - Web UI があるアプリなら、セットアップ実装前（または最初の UI 機能 PBI の設計前）に `sddd-design-concept` を実行して、`docs/design/concept.md` と `docs/design/tokens.md` を定義してください！
3. **足場（Walking Skeleton）の自律実装**:
   - `docs/backlog/002-project-setup/pbi.md` を指定して `sddd-implement`（慎重に進めたい場合は `sddd-implement-step`）を実行し、動く最小骨格とテスト・Lint基盤を構築します。
4. **MVP 機能開発の日常サイクルへ合流**:
   - 足場が完成したら、MVP ドラフトの各 PBI に対して `sddd-refinement` → `sddd-spec` → `sddd-implement` の通常サイクルを回してください。
```

- **Git 未初期化時の案内調整**: 完了時点でもまだ `.git` が存在しない場合は、「次のおすすめアクション」の 1 番目に `git init` の実行も含めて案内する。
- **コミットメッセージ案**: 報告の最後に、Conventional Commit 形式（`sddd-commit-msg` 規約準拠、各行100文字以内）の初回コミット用メッセージ案を提示する。

---

## 重要な注意事項

1. **Git 書き込み操作の禁止**:
   - 本スキル実行中は `git init` / `git add` / `git commit` / `git checkout -b` 等の Git 書き込み操作を一切行わないこと（Git 初期化・初回コミット・ブランチ作成はユーザーへ案内する）。
2. **アプリケーションコードの直接生成禁止**:
   - `package.json` やソースコード、フレームワーク CLI（`create-next-app`, `create-vite` 等）の実行は本スキルでは行わず、必ず `002-project-setup` の子Taskへ落とし込んで `sddd-implement` に委ねる。
3. **ファイルリンクと日本語品質**:
   - 報告内のファイルリンクは Markdown 形式（`[basename](file:///absolute/path)`）で正しく記述し、ドキュメント本文は主語・述語のある自然な技術日本語で記述すること。
