---
name: sddd-implement
description: >-
  Autonomously implement all remaining local Task Markdown files (docs/backlog/*/task-XX-*.md) under a parent backlog item (pbi.md or bug.md) created by sddd-spec.
  Performs a single upfront confirmation (target tasks, execution order, clean git working tree, and feature branch confirmation or creation if on a protected branch), then delegates each Task to an isolated subagent
  with auto-approved planning, runs verification commands, executes independent 2-pass adversarial code review, syncs docs/spec/ (JIT Sync), updates Task frontmatter status to done,
  and auto-commits per Task following sddd-commit-msg conventions (without pushing or modifying history). Stops immediately on circuit-breaker conditions (3-strike failure or Blocker requiring human judgment).
  Always trigger this skill whenever the user asks to implement a local PBI/Bug and its child tasks in batch, auto-implement local tasks, or mentions 'sddd-implement'.
---

# Local PBI/Bug Autonomous Implementation (`sddd-implement`)

`sddd-spec` によって `docs/backlog/` 配下に作成された親アイテム（`pbi.md`, `bug.md`）に紐づく未完了の子 Task 群（`task-XX-*.md`）を、**着手前の1回確認**ののち、**Task単位のサブエージェント委譲・プラン自動承認・検証・独立レビュー・JIT同期・Taskごとの自動コミット**で自律的に完走させるバッチ実装オーケストレータースキル。

※1 Task ずつ実装計画を人間とすり合わせてから進めたい難関タスクや、Git書き込みを伴わない手動運用を行いたい場合は、`sddd-implement-step` を使用すること。

---

## 核心原則

1. **着手前の1回承認 (Single Upfront Gate)**:
   - 実行開始前に「対象親アイテム・未完了Task一覧と実行順・作業ブランチ（保護ブランチ上にいる場合は新規作成するブランチ名案）・作業ツリーがクリーンであること」を提示し、**最初に1回だけ**ユーザーからGOサインを得る。
   - 承認後は、各Task個別の実装計画確認（`sddd-implement-step` の Step 1〜2 相当）を自動承認としてスキップし、全Task完了（またはサーキットブレーカー発動）まで自律的に進める。
2. **安全なGit自動コミット (Safe Auto-Commit Guardrail)**:
   - 着手前に、対象リポジトリの作業ツリーがクリーン（未コミット変更なし）であることを必ず確認する。未コミット変更が残っている場合は開始しない。
   - 保護ブランチ（`main`, `master` 等）上にいる場合は、着手前確認で新規作成する作業ブランチ名の承認を得たうえでローカルブランチを作成・切り替えてから実装を開始する（保護ブランチ上での直接コミットは禁止）。
   - 許可されるGit書き込み操作は **承認後のローカル作業ブランチ新規作成（`git switch -c`）および各Task完了時の `git add`・`git commit` のみ** とする。コミットメッセージは `sddd-commit-msg` の規約（日本語 Conventional Commits・全行100文字以内・`commitlint` 準拠）に従う。
   - **`git push`, `git rebase`, `git reset --hard`, `git checkout --` 等のリモート操作・履歴改変・破壊的Git操作は一切禁止する。**
3. **Task単位のサブエージェント委譲によるコンテキスト分離 (Subagent Delegation per Task)**:
   - 複数Taskを単一コンテキストで連続実装することによるコンテキスト肥大化・品質劣化を防ぐため、親オーケストレーターは全体進行・事前チェック・Task間引き継ぎ・自動コミット・最終確認に専念する。
   - 各Taskの実装・検証・JIT同期は **Taskごとに独立したサブエージェント** へ委譲し、コードレビューも **読み取り専用の独立レビューサブエージェント** で実施する（サブエージェント非対応環境では、Task単位でスコープとロールを明示的に区切ってフォールバック実行する）。
4. **Task単位の完全サイクル＆チェックポイント確定 (Atomic Task Cycle)**:
   - 各Taskで `実装（計画自動承認）→ テスト・静的解析 → 独立2パスレビュー＆修正 → 再検証 → JIT同期 → Taskステータス更新 → 自動コミット` を完結させ、チェックポイントを確定してから次Taskへ進む。
5. **サーキットブレーカー（3ストライクルール＆即停止）**:
   - 検証エラーが **2〜3回の修正試行** でも解消しない場合、またはコードレビューで仕様矛盾や人間判断が必要な `Blocker` が検出された場合は、**絶対にコミットせず即時停止**し、状況をユーザーに報告してエスカレーションする。
6. **親アイテムの受入基準とデザイン原則の貫徹**:
   - 個別Taskの消化だけでなく、親アイテム（`pbi.md` / `bug.md` / 上位 `feature.md`）の受入基準・再現手順・技術設計サマリー、および `docs/design/`（存在する場合）を全Taskを通じて遵守し、最後にPBI全体としての達成を確認する。

---

## ワークフロー手順

> [!NOTE]
> **ポリレポ / マルチルートワークスペース対応**: ワークスペース内に複数リポジトリ（複数ルート、または直下の子ディレクトリに複数の `.git`）が存在する場合は、[polyrepo-guidelines.md](./references/polyrepo-guidelines.md) を読み込み、そのルールを併せて適用すること。

### Phase 1: 対象特定・Gitガードチェック & 着手前確認（Read-Only）

※このフェーズでは、ソースコード・ドキュメント・バックログファイル・Git状態に対して一切の変更を行わない。

1. **対象親アイテムの特定と種別ガードレール**:
   - プロンプトから対象の親アイテム（例: `docs/backlog/002-login-screen/pbi.md` や ID `002`）を特定する。
   - 未指定の場合は勝手に推測せず、`docs/backlog/` 内の未完了（`status: todo` / `in_progress`）の親アイテム一覧を確認し、「どの PBI / Bug を実装しますか？」とユーザーに確認する。
   - **種別ミスマッチ時のガードレール（誤呼び出し防止）**:
     - 指定された対象が個別の **Task ファイル**（`task-XX-*.md` またはフロントマター `type: task`）だった場合は、勝手に自動実装や自動コミットへ進まず**即座に停止**し、以下を確認する：
       - 単一 Task を計画確認しながら慎重に実装したい場合は **`sddd-implement-step`** を使うよう案内する。
       - 親アイテム（`parent` の `pbi.md` / `bug.md`）配下の未完了 Task をまとめて自動実装したい場合は、その親アイテム名・未完了 Task 一覧を提示して進めてよいか確認する。
     - 指定された対象が上位の **Feature**（`feature.md` / `type: feature`）だった場合は、配下の PBI/Bug 一覧を提示し、どの PBI/Bug を対象にするか確認する。
   - 親アイテム（`pbi.md` / `bug.md`）および必要に応じて上位 `feature.md` を読み込み、要件・受入基準・再現手順・技術設計サマリーを把握する。

2. **配下 Task 一覧の取得と実行順の決定**:
   - 親アイテムと同フォルダ内の `task-*.md` をすべて読み込み、フロントマター（`id`, `title`, `status`）と「前提・依存Step」を確認する。
   - `status: done` のTaskはスキップ対象、`status: todo` / `in_progress` のTaskを実行対象とし、依存関係とステップ番号順に実行リストを確定する。
   - 未完了のTaskが0件の場合はその旨を報告して終了する。

3. **Gitガードチェック（必須）**:
   - 対象リポジトリのブランチ名と作業ツリー状態を確認する：
     - `git status --porcelain`（未追跡・未コミットの変更が一切ないこと）
     - `git branch --show-current`（保護ブランチ `main` / `master` 等の上にあるかどうか）
   - **未コミットの変更が残っている場合**は、事故防止のため**実行を開始せず**ユーザーに変更の退避・コミットを依頼して停止する（自動ブランチ作成も行わない）。
   - **作業ツリーがクリーンで、かつ保護ブランチ（`main` / `master` 等）上にいる場合**は、即停止せず新規作成するローカル作業ブランチ名案を用意し、Step 4 の着手前確認に含めてユーザー承認を求める：
     - デフォルト命名案: PBI は `feature/<親ID>-<slug>`、Bug は `bugfix/<親ID>-<slug>`（例: `docs/backlog/002-login-screen/` なら `feature/002-login-screen` / `bugfix/002-login-screen`）。
     - 既存のローカルブランチ名（`git branch --list`）と重複しないことを確認し、承認時にユーザーが別名を指定できる旨を添える。
   - リポジトリの `commitlint` 設定（`commitlint.config.*` 等）と直近のコミット履歴（`git log --oneline -5`）を確認し、コミット規約を把握しておく。

4. **着手前確認の提示（1回のみ）**:
   - ユーザーに以下のサマリーを分かりやすい日本語で提示し、GOサイン（「OK」「進めて」等）を求める：
     - 対象の親アイテム（種別・ID・タイトル）
     - 実行予定の未完了 Task 一覧（実行順・ID・タイトル）およびスキップする完了済み Task
     - 作業ブランチ名と `git status` クリーン確認結果（保護ブランチ上にいる場合は「新規作成・切り替え予定の作業ブランチ名案」を明示し、ブランチ名の変更希望があれば指示できる旨を記載）
     - 実行方針（承認後に必要ならローカル作業ブランチ作成、各Taskの計画確認は自動承認、Taskごとにサブエージェント委譲・独立レビュー・JIT同期・自動コミット、`git push` なし）
   - ユーザーから承認を得るまで Phase 2 へ進まない。

---

### Phase 2: Taskごとの自律実行ループ

承認を得たら、保護ブランチ上にいた場合はループ開始前に **2-0（作業ブランチ作成）** を実行し、その後実行リストの先頭から各未完了 Task について **2-1 〜 2-5** を順番に実行する。

#### 2-0. 作業ブランチの作成・切り替え（保護ブランチ上にいた場合のみ）

- 承認されたブランチ名でローカル作業ブランチを作成・切り替える：`git switch -c <承認されたブランチ名>`
- 切り替え後、`git branch --show-current` で保護ブランチ上でないことを確認してから 2-1 へ進む。
- ブランチ作成に失敗した場合（既存ブランチとの衝突など）は無理に続行せず即時停止してユーザーへ報告する。

#### 2-1. 実装・検証の委譲（実装サブエージェント）

- 親オーケストレーターは、対象 Task の実装に必要な最小限かつ十分なコンテキスト（対象 `task-XX-*.md` のパスと内容、親アイテムの要件・受入基準・技術設計サマリー、参照すべき `docs/spec/`・`docs/adr/`・`docs/design/`、直前までの完了Taskの要約）をまとめ、**書き込み可能な実装サブエージェント**へ委譲する。
- **モデル選定の推奨**: 基本は**親モデルの継承（`inherit`）**とする。モデル指定可能な環境では、`sddd-spec` で十分詳細化された定型Taskであればコスト・速度最適化のため軽量〜中級モデル（例: `flash` 等）を選定してもよく、逆に複雑な状態管理・難関ロジックや修正で行き詰まった再試行時は上位・高性能モデル（例: `pro` 等）の使用を推奨する。
- 実装サブエージェントへの指示要件：
  - ユーザーへの実装計画確認はスキップし、内部で方針を整理して即座に実装に着手すること。
  - `sddd-implement-step` の Step 3（実装・テスト作成・デザイン基準準拠・コードコメント方針）および Step 4（Taskに記載されたテスト・Lint・型チェック・ビルド等の検証コマンド実行と機械的エラー解消）を厳格に実施すること。
  - **Gitへの書き込み操作（`git add`, `git commit` 等）は行わないこと**（コミットは親オーケストレーターが一元管理する）。
  - 検証コマンドのエラーが **3回（3ストライク）** 修正を試みても解消しない場合、またはTaskの前提と既存コードに重大な矛盾がある場合は、無理に続けず原因を整理して親へ失敗報告を返すこと。

#### 2-2. 独立2パスコードレビュー（レビューサブエージェント：`sddd-code-review` 準拠）

- 2-1 の検証コマンドがすべてパスしたら、親オーケストレーターは **読み取り専用の独立レビューサブエージェント** を起動する（モデル指定可能な環境では上位・高性能モデル `pro` 等を推奨）。
- **`sddd-code-review` への委譲（必須読み込み）**:
  - レビューサブエージェントには、**`sddd-code-review` スキル（`SKILL.md`）を必ず読み込み、組み込み呼び出しモード（事前確認・レビュイー向けコメント案なし）としてコアレビュー基準に完全準拠すること**を指示する。
  - **コンテキスト汚染の防止**: 実装サブエージェントの思考経緯や言い訳は一切渡さず、「変更差分（`git diff` / 未追跡ファイル）・対象Taskのゴール・親アイテムの受入基準/再現手順・参照すべき `docs/spec/` / `docs/adr/` / `docs/design/`」のみを渡す。
  - 最小限の契約として、反証視点・2パス構成（Pass 1: 正しさ/仕様/条件付き5観点、Pass 2: マクロ設計 SOLID/DRY）・証拠ベース（ファイルパス/行番号/根拠必須）・重要度分類（`Blocker`［自律修正可 / 人間判断要を明記］ / `Major` / `Minor`）で観点別の構造化レポートを返させる。

#### 2-3. 指摘事項の修正＆再検証（必要な場合のみ）

- レビュー結果を確認し、以下のように分岐する：
  - **人間の設計判断が必要な `Blocker`**（仕様の矛盾、要件解釈の分岐、破壊的変更の可否判断など）がある場合 → **サーキットブレーカー発動（即停止）**。
  - **自律修正可能な `Blocker` / `Major`** がある場合 → 実装サブエージェント（対象Taskの担当サブエージェントへ継続指示、または新規起動）に指摘事項を渡して修正し、検証コマンドを再実行して全グリーンを確認する（`Minor` は過剰修正を防ぐためコード変更せず、最終報告での共有のみに留める。再修正に伴う追加のレビューループは行わない）。
  - 再検証が3ストライクで通らない場合 → **サーキットブレーカー発動（即停止）**。

#### 2-4. JIT同期 & Taskステータス更新

- 実装・検証・レビュー修正が確定した直後、対象Taskの「仕様ドキュメント同期対象 (JIT Sync)」と確定したコード実態に基づき、`docs/spec/` 本体（および必要に応じて `CONTEXT.md` 等）を更新する（対象がない場合はスキップ）。
- 対象 `task-XX-*.md` の YAML フロントマターを更新する（詳細は [backlog-format.md](./references/backlog-format.md) 参照）：
  - `status: done`
  - `updated_at: "<YYYY-MM-DD>"`
- まだ未完了の残Taskがある場合は、親アイテム（`pbi.md` / `bug.md`）の `status` を `in_progress`（`updated_at` 更新）にする。最後のTaskの場合は Phase 3 での最終確認後に `done` へ更新する。

#### 2-5. Task単位の自動コミット（親オーケストレーターが実行）

- 親オーケストレーター自身が `git status --porcelain` と `git diff --stat` を確認し、対象Taskに関係のないファイルや機密情報（`.env` 等）が含まれていないことを検証する。
- `sddd-commit-msg` のルール（Conventional Commits 1.0.0・日本語記述・全行100文字以内・`commitlint` 準拠）に従い、対象Task IDおよび変更の背景・要点が分かるコミットメッセージを作成する。
- 対象Taskの変更ファイル（コード・テスト・更新した `docs/spec/`・更新した `docs/backlog/` ファイル）を `git add` でステージングし、`git commit` を実行する。
- コミットフック（`commitlint` / `lint-staged` 等）でエラーになった場合は原因を修正して再試行する（最大3回、超えたらサーキットブレーカー発動）。
- コミット成功後、進捗（完了したTaskとコミットハッシュ）を簡潔に記録し、次のTaskへ進む。

---

### サーキットブレーカー発動時の停止プロトコル

Phase 2 の途中で以下の停止条件に該当した場合、**未コミットの変更はそのまま残し（コミットも `git reset` も行わない）**、直ちにループを中断して以下をユーザーに報告する：

- **完了済みTaskとコミット一覧**: どこまでが正常にコミット済みか
- **停止したTaskと原因**: 3ストライクを超えたエラー詳細、または人間判断が必要な `Blocker` 指摘の内容（ファイル・行番号・根拠）
- **未コミット変更の状況**: `git status --short` の概要
- **推奨される次のアクション**: 仕様判断の選択肢、あるいは `sddd-implement-step` への切り替え提案など

---

### Phase 3: PBI全体の最終検証 & 親ステータス更新 & 完了報告

1. **全体整合と受入基準の最終確認**:
   - 全Taskの完了後、親アイテム（`pbi.md` / `bug.md`）の受入基準（Acceptance Criteria）または再現手順（Repro Steps）が全体として漏れなく満たされているかを確認する。
   - 必要に応じてプロジェクト全体のテスト・ビルドコマンドを実行し、Task間の結合によるデグレがないことを確認する。

2. **親アイテムのステータス完了更新**:
   - 同フォルダ内の全 `task-*.md` が `status: done` であることを確認し、親アイテムファイル（`pbi.md` / `bug.md`）のフロントマターを `status: done` および `updated_at: "<YYYY-MM-DD>"` に更新する。
   - 親アイテムの更新差分がある場合は、`docs(backlog): <親ID> の完了ステータスを更新` としてコミット（または最終Taskのコミットに同梱）する。

3. **最終完了報告**:
   - 自然な日本語の文章で、以下の内容をまとめてユーザーに報告する：
     - 親アイテムのゴール・受入基準（または再現手順解消）の充足状況
     - 完了した各 Task の一覧と対応するコミットハッシュ・コミット件名
     - 各 Task のレビュー結果サマリー（修正した `Blocker`/`Major`、および参考共有する `Minor` 項目）
     - JIT同期で更新した `docs/spec/` ファイル一覧
     - 全体検証の実行結果
     - 次のアクション案内（`git log` での履歴確認や、ユーザーによる `git push` / PR作成の案内）
