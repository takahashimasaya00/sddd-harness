---
name: sddd-refactor-audit
description: >-
  Audit an existing codebase for maintainability and structural technical debt (duplicated logic, bloated responsibilities, dead code, pattern drift, spec/ADR drift, and test coverage gaps) without modifying source code,
  present a prioritized impact-vs-risk diagnostic report, and create human-readable refactoring PBI Markdown files under docs/backlog/ only for user-selected items (Human-in-the-Loop).
  Translates code-level findings into Why/What business and maintainability language so downstream sddd-spec and sddd-implement skills can safely execute the refactoring.
  Always trigger this skill whenever the user asks to audit code quality, find technical debt, identify refactoring candidates, run a codebase health check locally without Azure DevOps, or mentions 'sddd-refactor-audit'.
---

# Local Codebase Refactoring Audit (`sddd-refactor-audit`)

既存コードベースと仕様ドキュメント（`docs/spec/`, `docs/adr/`, `docs/design/`）を横断調査し、**保守性・構造品質の観点**から技術的負債・リファクタリング候補を洗い出す診断スキル。

ソースコード自体は一切変更せず、発見した負債を「**効果 × リスク/規模**」の優先度付きレポートとして提示し、**ユーザーが選択・承認した項目のみ**を、人間が優先度判断しやすい Why/What 形式の **リファクタリング PBI** として `docs/backlog/` に起票する（実際の詳細設計・安全な段階的書き換えは後続の `sddd-spec` → `sddd-implement` に委ねる）。

---

## 核心原則

1. **ソースコード非変更 & Git書き込み禁止（Read-Only Audit + PBI作成のみ）**:
   - 本スキルは対象リポジトリのソースコード・テスト・設定ファイルを一切変更しない。
   - Git 操作は読み取り系（`git log`, `git status` 等）のみとし、`git add`, `git commit`, `git checkout` 等の書き込み操作は一切実行しない。
   - ファイル書き込みは、**Step 4 でユーザーが選択・承認した `docs/backlog/` 配下のリファクタリング PBI 作成のみ**に限定する。
2. **保守性・構造品質の 6 観点に集中**:
   - 機能追加や一般的なセキュリティ/性能チューニングへ広げず、AI・人間双方の継続開発を阻害する **6 つの保守性・構造品質観点**（重複ロジック / 肥大化・責務過多 / デッドコード / パターンの揺れ / 設計ドリフト / テスト安全網の穴）に集中して診断する。詳細は [audit-criteria.md](./references/audit-criteria.md) を参照。
3. **「人間の言葉（Why / What）」への翻訳と How の分離**:
   - リファクタリング PBI 本文に、関数名・行番号・具体的な書き換え手順（How）を羅列しない。
   - 「何が困っていて放置するとどうなるか（Why）」「外部仕様を変えずに構造としてどうなれば嬉しいか（What）」「振る舞い不変を保証する受入基準（Acceptance Criteria）」を、チームメンバーや将来の自分が優先度判断できる自然な日本語文章で記述する。
   - 検出した具体的なファイルパスや箇所は、後続の `sddd-spec` への引き継ぎ用として PBI 末尾の **「参考：検出箇所メモ」** に簡潔にまとめる。
4. **既存未完了 PBI との重複防止**:
   - `docs/backlog/` 内の未完了アイテム（`status` が `done` 以外）を必ず事前確認し、すでに起票済みのリファクタリング・機能改修と重複する提案を避ける。
5. **ユーザー選択・承認駆動の PBI 起票（Human-in-the-Loop）**:
   - 診断レポートを提示し、**ユーザーが明示的に選択・承認（LGTM）した項目のみ**を `docs/backlog/` に書き出す。承認前にファイルを勝手に作成してはならない。
6. **独立コンテキスト活用 & 長文時の Markdown 出力（コンテキスト保護）**:
   - 広範囲スキャン時は、読み取り専用の独立サブエージェント（上位・高性能モデル推奨）を活用してコンテキスト肥大化を防ぐ。
   - 検出件数が多い場合（目安: 5件以上、または100行超）は詳細レポートを Markdown ファイル（Artifact 等、リポジトリを汚さない場所）へ出力し、チャットにはサマリー・リンク・選択用の番号付き一覧のみを提示する。

---

## ワークフロー手順

> [!NOTE]
> **ポリレポ / マルチルートワークスペース対応**: ワークスペース内に複数リポジトリ（複数ルート、または直下の子ディレクトリに複数の `.git`）が存在する場合は、[polyrepo-guidelines.md](./references/polyrepo-guidelines.md) を読み込み、そのルールを併せて適用すること。

### Step 1: 診断スコープの事前確認（Read-Only）

調査に着手する前に、以下を確認する（すでにユーザーのプロンプトで明示されている項目は再質問しない）：

1. **診断対象スコープ**:
   - 未指定の場合は、以下の選択肢を提示して希望を確認する（お任せも可）：
     - **A. プロジェクト全体（ホットスポット優先）**: 変更頻度が高い箇所や規模の大きいモジュールを中心に全体横断スキャン
     - **B. 特定ディレクトリ・機能領域**: 気になっているフォルダや機能（例: `src/features/order/`）に絞って深掘り
     - **C. 直近の変更周辺**: 直近のコミット群（例: 直近 2 週間 / 直近 20 コミット）で変更が集中した周辺領域を点検
2. **特に気になっている領域・背景（任意）**:
   - 「最近触りづらい画面がある」「共通化したい処理がある」など、ユーザー視点の肌感があれば併せてヒアリングする。

---

### Step 2: ドキュメント・既存バックログ・コードベースの横断調査（Read-Only）

1. **ドキュメントの最優先読み込み**:
   - `docs/spec/`, `docs/adr/`, `docs/design/`（および存在すれば `CONTEXT.md`）を最優先で読み込み、プロジェクト本来のアーキテクチャ方針・命名/設計ルール・デザイン基準を把握する。
2. **既存未完了 PBI の確認**:
   - `docs/backlog/` を確認し、既存の採番（最大番号）と未完了アイテム（`status != done`）の一覧を把握して、重複提案を防ぐ。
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
   - 対象スコープ、参照した `docs/`、確認した既存未完了 PBI の有無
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

#### 3. ユーザー選択と PBI プレビュー承認（必須ゲート）
1. レポート提示後、ユーザーに **「どの番号（例: `#1, #2` / なし）をリファクタリング PBI として起票するか」** を確認する（見送り・修正要望も歓迎）。
2. 選択された項目について、書き出し先パス（`docs/backlog/###-refactor-<slug>/pbi.md`）と **Why/What 形式の PBI プレビュー** を提示し、明示的な承認（LGTM）を得る。
   - ※候補が 1〜2 件など少なく、レポート時点で PBI プレビュー相当の情報と出力先パスを明示済みで、ユーザーが「`#1` をそのまま起票して」と明示承認した場合は、そのまま Step 4 へ進んでよい。
3. **重要制約**: ユーザーから明示的な承認を得るまで、**絶対に Step 4（ファイル書き出し）へ進まないこと**。

---

### Step 4: 承認されたリファクタリング PBI の `docs/backlog/` への書き出し

**Step 3 でユーザーが選択・承認した項目のみ**、`docs/backlog/` へ PBI Markdown ファイルを作成する。
採番・YAML フロントマター・フォルダ構成は [backlog-format.md](./references/backlog-format.md) に従うこと。

#### 1. PBI ファイルの作成
- 出力先: `docs/backlog/<###>-refactor-<slug>/pbi.md`（既存の最大番号 + 1 の 3 桁ゼロ埋め連番）
- YAML フロントマターの `type` は `pbi`、`status` は `ready` に設定し、そのまま次工程の `sddd-spec` へ渡せる状態にする。
- 本文は [audit-criteria.md](./references/audit-criteria.md) の **リファクタリング PBI 標準フォーマット** に従い、以下を必ず含める：
  - `## 🎯 背景・課題 (Why)`（自然な文章で痛みと価値を記述）
  - `## 🔧 目指す状態 (What)`（外部振る舞いを変えずに達成したい構造状態）
  - `## ✅ 受入基準 (Acceptance Criteria)`（**振る舞い不変・既存テスト全パス**、負債解消の検証条件、必要に応じた特性テスト／単体テスト整備）
  - `## 🚫 スコープ外 (Out of Scope)`（機能追加・仕様変更を混ぜない明示）
  - `## 📎 参考：検出箇所メモ（sddd-spec 引き継ぎ用）`（具体的な検出ファイル群・関連 `docs/`・テスト安全網の状況）

#### 2. 完了報告 & 次のアクション案内
- 作成した PBI ファイルの一覧（パス・ID・タイトル）を報告する。
- 次工程として「着手したい PBI を指定して `sddd-spec`（設計・Task 化）→ `sddd-implement`（Task ごとの安全な自動実装・独立レビュー・自動コミット）へ進める」流れを簡潔に案内する。
- **コミットメッセージ案**: Conventional Commit 形式に則ったコミットメッセージ案（変更ファイルと起票した PBI ID を含む）を提示する（Git 書き込み操作自体は実行しない）。
