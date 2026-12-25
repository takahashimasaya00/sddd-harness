---
name: sddd-code-review-ado
description: >-
  Review Azure DevOps Pull Requests using ADO MCP tools with the shared 2-pass adversarial code review standard defined in sddd-code-review.
  Fetches PR metadata, changed files, linked work items (PBI/Bug acceptance criteria and repro steps), and existing PR comment threads to avoid duplicate feedback.
  Confirms upfront whether to generate reviewee comment drafts, classifies findings by review criterion and severity (Blocker/Major/Minor), outputs long reports to Markdown,
  and posts inline PR comments to Azure DevOps only after explicit human approval of selected items (Human-in-the-Loop).
  Always trigger this skill whenever the user asks to review an Azure DevOps Pull Request, ADO PR (including Azure DevOps PR shorthand like '!111'), or mentions 'sddd-code-review-ado'.
---

# Azure DevOps Pull Request Code Review (`sddd-code-review-ado`)

Azure DevOps の Pull Request（PR）を対象に、ADO MCP ツール経由で差分・紐づくワークアイテム（PBI/Bug の受入基準・再現手順）・既存コメントスレッドを自動収集し、**`sddd-code-review` のコアレビュー基準（反証視点・2パス構成・条件付き5観点・証拠ベース・重要度分類）** に完全準拠してレビューを実施するスキル。

レビュー結果とレビュイー向けコメント案の提示後、**ユーザーが明示的に承認した指摘のみ**を ADO PR 上の該当ファイル・行へインラインコメントとして投稿できる（Human-in-the-Loop）。

---

## 核心原則

1. **コアレビュー基準の統一（`sddd-code-review` 準拠）**:
   - レビューの視点・Pass 1（正しさ・仕様整合・条件付き5観点）・Pass 2（マクロ設計 SOLID/DRY）・証拠ベース・重要度分類（`Blocker` / `Major` / `Minor`）および観点別出力・長文時の Markdown 出力ルールは、すべて **`sddd-code-review` の `SKILL.md`** に完全準拠する。実行時は `sddd-code-review` の基準を必ず参照すること。
2. **ローカル環境非破壊（No Local Code/Git Writes）**:
   - ローカルのソースコード変更や Git 書き込み操作（`git checkout`, `git add`, `git commit` 等）は一切行わない。ローカルの作業ブランチを切り替えずに ADO MCP 経由で PR の内容を調査する。
3. **既存スレッドの尊重（重複指摘の防止）**:
   - PR 上に既に投稿されているコメントスレッド（`repo_pull_request_thread`）を必ず事前に確認し、他メンバーが指摘済みの内容や議論で合意済みの事項を重複して指摘しない。
4. **承認付き PR コメント投稿（Human-in-the-Loop Guardrail）**:
   - **ユーザーの明示的な承認を得るまで、`repo_pull_request_thread_write` による書き込みを絶対に実行しない。**
   - 投稿対象はユーザーが番号等で承認した指摘のみに限定する。
   - **PR のステータス変更（Approve / Reject / Abandon / Complete）やマージ操作は一切行わない**（コメントスレッドの作成のみを許可範囲とする）。
5. **長文時の Markdown 出力（コンテキスト保護）**:
   - 指摘件数が多い場合やコメント案を含めて出力が長大になる場合は、チャット欄の肥大化による精度低下を防ぐため、詳細レポートを Markdown ファイル（Artifact 等）へ出力し、チャットにはサマリー・リンク・投稿承認用の番号付き一覧のみを提示する。

---

## ワークフロー手順

> [!NOTE]
> **ポリレポ / マルチルートワークスペース対応**: ワークスペース内に複数リポジトリ（複数ルート、または直下の子ディレクトリに複数の `.git`）が存在する場合は、[polyrepo-guidelines.md](./references/polyrepo-guidelines.md) を読み込み、そのルールを併せて適用すること。

### Step 1: 対象 PR の特定と事前確認（Read-Only）

レビューに着手する前に、以下を確認する（すでにユーザーのプロンプトで明示されている項目は再質問しない）：

1. **対象 PR の特定**:
   - プロンプトから対象の PR ID（および必要に応じてプロジェクト名・リポジトリ名）を特定する。
   - **ADO の PR 記法（`!` 接頭辞）**: Azure DevOps では Pull Request を `!111` のように `!` 接頭辞で指定する（ワークアイテムの `#123` と区別する）。プロンプトに `!111` のような表記がある場合は、PR ID `111` として解釈する。
   - 未指定の場合は勝手に推測せず、`repo_pull_request`（`action: "list"`, `status: "Active"`）や `repo_pull_request_org` でアクティブな PR 一覧を取得し、「どの PR をレビューしますか？」とユーザーに確認する。
2. **レビュイー向けコメント案の作成有無（必須確認）**:
   - レビュー結果に加えて、**PR に投稿できる形式のレビュイー向けコメント案も生成するか**を必ず事前に確認する。
   - ※ユーザーが「PRコメント投稿までしたい」と明示している場合は「コメント案あり」として扱う。
3. **重点観点の確認（任意）**:
   - 特に気になっている点や重点的に確認したい観点があれば併せて確認する。

---

### Step 2: PR 情報・差分・ワークアイテム・既存スレッドの収集（Read-Only）

1. **PR メタデータ・変更ファイル・関連ワークアイテムの取得**:
   - ADO MCP の `repo_pull_request`（`action: "get"`, `includeChangedFiles: true`, `includeWorkItemRefs: true`）で PR のタイトル・説明・ソース/ターゲットブランチ・変更ファイル一覧・紐づくワークアイテム ID を取得する。
   - `changedFilesSummary` にページング（`nextSkip`）がある場合は続きも取得し、変更対象を漏れなく把握する。
2. **紐づくワークアイテム（PBI / Bug / Task）の確認**:
   - `includeWorkItemRefs` で取得したワークアイテムが存在する場合、`wit_work_item`（`expand: "All"`）で親アイテムの要件・受入基準（`AcceptanceCriteria`）・再現手順（`ReproSteps`）・技術設計サマリーを確認する。
3. **既存 PR コメントスレッドの取得**:
   - `repo_pull_request_thread`（`action: "list"`）で既存のコメントスレッド一覧を取得し、既に指摘・解決・議論されている論点を把握する。
4. **仕様ドキュメントとコード内容の取得**:
   - `docs/spec/`, `docs/adr/`, `docs/design/` が存在する場合、最優先で読み込む（ローカルワークスペースにある場合はローカルから、ない場合は `repo_file` で取得）。
   - 変更ファイルの内容は、`repo_file`（`action: "get_content"`）でソースブランチ（変更後）とターゲットブランチ（変更前）を取得して差分を正確に把握する（ローカルに同一ブランチが最新状態で存在する場合のみ読み取り専用の `git diff` を併用してよい）。
   - Pass 2（マクロ設計・横断確認）のため、周辺ファイルや共通ユーティリティも `repo_file`（またはローカル検索）で確認する。

---

### Step 3: 独立2パス反証レビューの実施

1. **`sddd-code-review` のコアレビュー基準**（反証視点・Pass 1［要件/仕様整合・ロジック/エッジケース/型安全性・条件付き5観点］・Pass 2［DRY/既存再利用・SRP・OCP/DIP］・証拠ベース・重要度分類）に完全準拠してレビューを実施する。
2. サブエージェント利用可能時は、読み取り専用の独立サブエージェント（上位・高性能モデル推奨）に PR 差分・関連ワークアイテム・仕様ドキュメント・既存スレッド要約・`sddd-code-review` のコアレビュー基準を渡して実施する。
3. **既存スレッドとの重複除外**: Step 2 で確認した既存 PR スレッドで既に指摘済みの内容は重複指摘しない（重要な見落としや補足がある場合のみ「既存スレッドへの補足」として明記する）。

---

### Step 4: 観点別レポートの出力（長文時は Markdown 出力）

`sddd-code-review` の Step 4 と同一フォーマットで出力する：

1. **全体サマリー（総評）**: 対象 PR（`!{PR_ID}` 形式・タイトル・ブランチ）、紐づくワークアイテム（`#{WI_ID}` 形式）、参照した `docs/`、発動した条件付き観点、重要度別件数（`Blocker / Major / Minor`）、全体所感（良い点・主な懸念点）。
2. **Pass 1 / Pass 2 の観点別指摘一覧**:
   - コアレビュー基準の各観点ごとにセクションを分けて整理する。
   - 各指摘には必ず **通し番号（`#1`, `#2`, ...）**、重要度（`[Blocker]` / `[Major]` / `[Minor]`）、対象（`ファイルパス:行番号`）、具体的な根拠、改善方針を記載する。
3. **レビュイー向けコメント案（事前確認「あり」の場合のみ）**:
   - 各指摘（`#1`, `#2`, ...）に対応させ、そのまま ADO PR に投稿できる丁寧で建設的なコメント文を提示する。
4. **長文時の Markdown ファイル出力**:
   - 指摘が **5件以上** ある場合、またはコメント案を含めて長大になる場合（目安: 100行超）は、詳細レポート全体を Markdown ファイル（Artifact 等、リポジトリを汚さない場所）へ出力する。
   - チャット欄には、ファイルへのリンク、全体サマリー、および Step 5 の投稿可否判断に使える **番号付きの簡潔な指摘一覧（`#番号 / 重要度 / 対象ファイル:行 / 要点`）** のみを提示する。

---

### Step 5: ADO PR への承認付きインラインコメント投稿（Human-in-the-Loop）

1. **ユーザーへの投稿確認（必須ゲート）**:
   - レポート提示後、ユーザーに以下を確認する：
     - ADO の PR にコメントを投稿するか（しない場合はここで完了）。
     - 投稿する場合は、**どの指摘番号を投稿するか**（例: `#1, #2 のみ` / `Blocker と Major の全件` / `全件`）および文言の修正希望・AI 支援ヘッダー除外希望の有無。
   - ※事前確認で「コメント案なし」を選んでいた場合でも、後から「#1 だけ PR に投稿したい」と要望があれば、その場でコメント文を作成・確認したうえで投稿してよい。
2. **承認された指摘のみの投稿実行**:
   - ユーザーから明示的な承認を得た指摘のみ、`repo_pull_request_thread_write`（`action: "create"`）を使って投稿する：
     - **AI 支援ヘッダーの付与（デフォルト ON）**: ユーザーから明示的な除外指示がない限り、投稿する `content` の先頭に以下のヘッダーと空行を付与する（本文の冒頭で前提を伝えつつ、区切り線なしでスッキリ見せる）：
       ```markdown
       <sub>🤖 AIレビュー支援をもとに確認・投稿しています</sub>

       （承認されたコメント本文）
       ```
     - **特定ファイル・行への指摘**: `filePath`（先頭 `/` 付きパス、例: `/src/api/auth.ts`）、`rightFileStartLine`, `rightFileStartOffset`（通常 `1`）、`rightFileEndLine`, `rightFileEndOffset`、`status: "Active"`、`content`（上記ヘッダー付きの承認コメント文）を指定してインラインコメントスレッドを作成する。
     - **ファイル横断・設計全体の指摘**: `filePath` を省略し、PR 全体スレッドとして投稿する。
   - 行位置指定で API エラーになった場合は無理にリトライし続けず、原因を報告して全体スレッドへの切り替え可否などをユーザーに確認する。
3. **投稿完了報告**:
   - 投稿した指摘番号・対象ファイル/行・作成されたスレッド ID を一覧で報告して完了とする（PR の承認・差し戻しステータス更新はユーザー自身の操作に委ねる）。
