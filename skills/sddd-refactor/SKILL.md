---
name: sddd-refactor
description: >-
  Diagnose maintainability and structural code smells in a targeted scope (or recent changes) and safely execute behavior-preserving refactoring on the spot without creating PBIs or Tasks.
  Follows a fast yet safe cycle without Git write operations: inspect docs/ and code (read-only), present prioritized candidates with size guardrails (deferring large architectural debt to PBI planning via sddd-refinement / sddd-spec),
  obtain user selection and approval, verify baseline tests (adding characterization tests when safety nets are missing), apply small behavior-preserving refactors, run verification commands,
  perform an independent 2-pass review via sddd-code-review (re-verifying after fixes), optionally sync docs/spec/ if module structure changed, and propose a commit message.
  Always trigger this skill whenever the user wants to refactor code directly on the spot, clean up local code smells without PBI overhead, or mentions 'sddd-refactor'.
---

# Direct Behavior-Preserving Refactoring (`sddd-refactor`)

PBI や Task を起票するほどではない **小〜中規模のコード掃除・構造整理** を、**「診断（読み取り専用）→ ユーザー選択＆承認 → ベースライン確認 → 振る舞い不変リファクタリング → テスト・静的解析 → 独立2パスレビュー（`sddd-code-review`）→ 必要時のみ `docs/spec/` 同期」** のサイクルで、その場で安全かつ手軽に完走させるリファクタリング実行スキル（Git 書き込み操作は一切行わない）。

> [!TIP]
> **大規模な構造負債との使い分け**:
> - **小〜中規模・局所的な掃除（目安: 1〜数ファイル / 1テーマ）** → 本スキル **`sddd-refactor`** でその場で安全に片付ける。
> - **広範囲・大規模なアーキテクチャ整理（複数モジュール横断・計画的な返済が必要）** → **`sddd-refinement` / `sddd-refinement-ado`** でリファクタリング PBI を起票し、`sddd-spec` → `sddd-implement` の分割実行フローへ流す。

---

## 核心原則

1. **診断段階の完全読み取り専用 & ユーザー承認駆動（Human-in-the-Loop）**:
   - ユーザーからリファクタ対象の選択と実行承認（LGTM）を得るまで、ソースコードやテストファイルを一切変更しない。
2. **振る舞い不変（Behavior-Preserving）の鉄則**:
   - 外部から見た仕様・API 契約・画面挙動・ビジネスロジックの結果を一切変えない。機能追加や仕様変更をリファクタリングに混ぜない。
   - **過剰抽象化（Premature Abstraction）の禁止**: 明確な保守性メリットのない過度な汎用化やラッパー乱立を行わない。
3. **テスト安全網の確保（Safety Net First）**:
   - 変更着手前に既存のテスト・型チェック・Lint が通ること（ベースライン）を確認する。
   - 対象コードにテストがない・極端に薄い場合は、いきなり書き換えずに **「先に現状の挙動を押さえる特性テスト（Characterization Test）を追加する」** か **「今回の対象から外す」** ことをユーザーに提案する。
4. **規模ガードレール（無理に大きく触らない）**:
   - 1回の実行で扱うのは **小〜中規模（目安: 1〜数ファイル・1テーマ）** に限定する。広範囲な構造変更や共通基盤の大改造が必要な候補は、本スキルで強行せず通常の PBI 化（`sddd-refinement` → `sddd-spec` → `sddd-implement`）を推奨する。
5. **SDDD ドキュメント準拠（`docs/spec/`, `docs/adr/`, `docs/design/`）**:
   - AI の主観的な「好み」ではなく、`docs/spec/`, `docs/adr/`, `docs/design/` に定められたアーキテクチャ・命名・デザイン方針を北極星としてリファクタリングする。
6. **独立レビュー＆再検証・Git 書き込み禁止**:
   - 変更後はテスト・静的解析を通したうえで、`sddd-code-review`（組み込み呼び出しモード・可能なら読み取り専用の独立サブエージェント）で振る舞い変化や設計品質を検証する。
   - Git 書き込み操作（`git add`, `git commit`, `git push` 等）は一切行わず、完了時に `sddd-commit-msg` 準拠のコミットメッセージ案を提示して終了する。
   - 詳細は [refactor-guidelines.md](./references/refactor-guidelines.md) を参照。

---

## ワークフロー手順

> [!NOTE]
> **ポリレポ / マルチルートワークスペース対応**: ワークスペース内に複数リポジトリ（複数ルート、または直下の子ディレクトリに複数の `.git`）が存在する場合は、[polyrepo-guidelines.md](./references/polyrepo-guidelines.md) を読み込み、そのルールを併せて適用すること。

### Step 1: 対象スコープの確認（Read-Only）

ユーザーのプロンプトで対象（ファイル・ディレクトリ・具体的なリファクタ内容）が明示されている場合は、そのまま Step 2 へ進む。
未指定の場合は、以下から希望を確認する（お任せと言われた場合は **A. 直近の変更周辺** または **C. 小〜中規模の Quick Win 自動抽出** を選択する）：

- **A. 直近の変更周辺（おすすめ）**: 直近のコミット群（例: 直近 1〜2 週間 / 直近 15 コミット）で触ったファイル周辺をサクッと掃除
- **B. 特定ファイル・ディレクトリ**: 気になっているフォルダやファイル（例: `src/features/order/`）に絞って整理
- **C. プロジェクト全体から Quick Win をピックアップ**: 影響範囲が小さく効果が高い掃除候補を上位 3〜5 件に絞って提案

---

### Step 2: ドキュメント参照 & 保守性診断（Read-Only）

1. **ドキュメントの最優先読み込み**:
   - `docs/spec/`, `docs/adr/`, `docs/design/`（および存在すれば `CONTEXT.md`）が存在する場合、最優先で読み込み、本来の設計方針・規約・デザイントークンを把握する。
2. **対象コードのスキャン**:
   - [refactor-guidelines.md](./references/refactor-guidelines.md) の **保守性・構造品質の 6 観点**（重複ロジック / 肥大化・責務過多 / デッドコード / パターンの揺れ / 設計ドリフト / テスト安全網の穴）で対象スコープを調査する。
   - 関連テストの有無、利用されているテストランナー・Linter・型チェック・ビルドコマンド（`package.json` 等）も併せて確認する。
3. **規模の仕分け**:
   - 検出した候補を **「その場で安全に直せる小〜中規模」** と **「大規模（PBI 化・分割実行推奨）」** に仕分ける。

---

### Step 3: 候補提示 → ユーザー選択 & 実行承認（Human-in-the-Loop）

1. **候補一覧の提示**（具体的なリファクタ指示が最初から確定している場合はスキップしてミニ計画提示へ）：
   - 各候補に通し番号（`#1`, `#2`, ...）を振り、**観点・効果・リスク/規模・テスト安全網・対象ファイル・変更の要点** を分かりやすく提示する。
   - 大規模候補がある場合は「広範囲のため PBI 化して `sddd-spec` → `sddd-implement` で段階的に進めるのが安全」と明記して別枠に示す。
2. **実行ミニ計画の確認 & 承認（LGTM）**:
   - ユーザーが選んだ項目について、以下を簡潔に提示して実行承認を得る：
     - **リファクタリングの目的と方針**（何をどう整理するか、外部振る舞いを変えない保証）
     - **変更・作成対象ファイル**
     - **テスト安全網の扱い**（既存テストで十分か、先に特性テストを追加するか）
     - **実行する検証コマンド**（テスト・Lint・型チェック・ビルド等）
   - ※ユーザーが候補一覧を見て「`#1` をそのまま直して」等と明示的に実行まで承認しており、変更方針・対象ファイル・テスト方針がすでに十分共有できている場合は、冗長な確認往復を省いてそのまま Step 4 へ進んでよい。
   - **重要制約**: ユーザーの選択・承認を得るまで、ソースコードやテストを一切編集しないこと。

---

### Step 4: ベースライン確認 → リファクタリング実行 → 検証（Test & Verify）

1. **ベースライン確認**:
   - リファクタリング着手前に既存の検証コマンド（対象テスト・型チェック・Lint 等）を実行し、変更前からグリーンであることを確認する。
   - もし着手前から失敗しているテストやエラーがある場合は、勝手に無視せずユーザーに状況を報告して方針を確認する。
2. **特性テストの先行追加（必要な場合のみ）**:
   - 対象にテスト安全網がなく、Step 3 で特性テスト追加が合意されている場合は、**リファクタリング前に**現状の挙動を押さえるテストを追加してグリーンを確認する。
3. **振る舞い不変リファクタリングの実施**:
   - 承認されたスコープに限定して小さく段階的にコードを整理する。
   - UI・スタイリングに触れる場合は `docs/design/` のトークン・原則を遵守する。
   - **コードコメント方針**: What / How のなぞり書きや変更履歴コメントは書かず、コードから読み取れない Why（制約・業務ルール・回避策）のみを簡潔に記述する。
4. **検証コマンドの全実行**:
   - 変更後、テスト・Lint・型チェック・ビルド等の検証コマンドをすべて実行し、グリーンを確認する。
   - **3 ストライク・サーキットブレーカー**: テスト失敗や型エラーの修正を 3 回試行しても解決しない場合は、変更をこれ以上広げず即座に停止して原因と現状をユーザーに報告・相談する。

---

### Step 5: 独立 2 パスコードレビュー & 修正・再検証（`sddd-code-review` 委譲）

1. **`sddd-code-review` 基準による独立レビュー**:
   - Step 4 の検証がすべてグリーンになった状態で、変更差分に対して **`sddd-code-review` スキル（`SKILL.md`）を必ず読み込み、組み込み呼び出しモード** としてレビューを実施する。
   - サブエージェント利用可能時は、**読み取り専用の独立したサブエージェント（上位・高性能モデル推奨）** を起動し、変更差分・関連 `docs/`・「振る舞い不変リファクタリングであること」を渡して検証する（実装時の言い訳は渡さない）。
   - 特に **「意図しない振る舞い変化・エッジケースのデグレ」「過剰抽象化」「SOLID / DRY のバランス」** を重点確認する。
2. **指摘修正と再検証（ループなし）**:
   - **`Blocker` および `Major` のみ修正する**（`Minor` は過剰修正を防ぐためコード変更せず、完了報告での参考共有に留める）。人間判断が必要な `Blocker` は勝手に判断せずユーザーに相談する。
   - 修正を行った場合は、**Step 4 の検証コマンドをすべて再実行してグリーンを確認**する（追加のレビューループは行わない）。

---

### Step 6: 必要時の `docs/spec/` 最小 JIT 同期 & 完了報告

1. **仕様ドキュメントの最小 JIT 同期（該当がある場合のみ）**:
   - 純粋な内部整理（ファイル内部の関数分割・重複統合・デッドコード削除等）で `docs/spec/` に記載された内容とズレが生じていない場合はスキップする。
   - ファイル構成・モジュール境界・共通ユーティリティの配置や公開インターフェースが `docs/spec/` の記述と乖離した場合のみ、該当箇所を最小限更新する。
2. **完了報告**:
   - 以下の内容を分かりやすい日本語で報告する：
     - 実施したリファクタリングの概要と効果
     - 変更・追加したファイル一覧（特性テストや `docs/spec/` 同期を含む）
     - 実行した検証コマンドとその結果（ベースライン確認およびレビュー修正後の再検証結果）
     - `sddd-code-review` で確認した要点（`Blocker` / `Major` の修正内容、`Minor` の参考共有）
     - 今回見送った候補や、大規模のため別 PBI として計画的に対応するのがおすすめな候補があれば一言メモ
     - **コミットメッセージ案**: `sddd-commit-msg` の規約（日本語 Conventional Commit・全行 100 文字以内）に則ったコミットメッセージ案を提示する（Git 書き込み操作は一切実行しない）。
