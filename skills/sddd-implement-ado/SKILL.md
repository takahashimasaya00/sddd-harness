---
name: sddd-implement-ado
description: >-
  Autonomously implement all remaining Azure DevOps child Task items under a parent work item (PBI or Bug) created by sddd-spec-ado.
  Performs a single upfront confirmation (target tasks, execution order, clean git working tree, and feature branch confirmation or creation if on a protected branch), then delegates each Task to an isolated subagent
  with auto-approved planning, runs verification commands, executes independent 2-pass adversarial code review, syncs docs/spec/ (JIT Sync), auto-commits per Task following sddd-commit-msg conventions (without pushing or modifying history),
  and updates ADO Task State to Done after commit succeeds. Stops immediately on circuit-breaker conditions (3-strike failure or Blocker requiring human judgment).
  Always trigger this skill whenever the user asks to implement an ADO PBI/Bug and its child tasks in batch, auto-implement ADO tasks, or mentions 'sddd-implement-ado'.
---

# Azure DevOps PBI/Bug Autonomous Implementation (`sddd-implement-ado`)

`sddd-spec-ado` によって起票された Azure DevOps の親ワークアイテム（`Product Backlog Item`, `Bug` 等）に紐づく未完了の子 `Task` 群を、**着手前の1回確認**ののち、**Task単位のサブエージェント委譲・プラン自動承認・検証・独立レビュー・JIT同期・Taskごとの自動コミット・ADO状態更新**で自律的に完走させるバッチ実装オーケストレータースキル。

※1 Task ずつ実装計画を人間とすり合わせてから進めたい難関タスクや、Git書き込みを伴わない手動運用を行いたい場合は、`sddd-implement-step-ado` を使用すること。

---

## 核心原則

1. **着手前の1回承認 (Single Upfront Gate)**:
   - 実行開始前に「対象親ワークアイテム・未完了Task一覧と実行順・作業ブランチ（保護ブランチ上にいる場合は新規作成するブランチ名案）・作業ツリーがクリーンであること」を提示し、**最初に1回だけ**ユーザーからGOサインを得る。
   - 承認後は、各Task個別の実装計画確認（`sddd-implement-step-ado` の Step 1〜2 相当）を自動承認としてスキップし、全Task完了（またはサーキットブレーカー発動）まで自律的に進める。
2. **安全なGit自動コミット (Safe Auto-Commit Guardrail)**:
   - 着手前に、対象リポジトリの作業ツリーがクリーン（未コミット変更なし）であることを必ず確認する。未コミット変更が残っている場合は開始しない。
   - 保護ブランチ（`main`, `master` 等）上にいる場合は、着手前確認で新規作成する作業ブランチ名の承認を得たうえでローカルブランチを作成・切り替えてから実装を開始する（保護ブランチ上での直接コミットは禁止）。
   - 許可されるGit書き込み操作は **承認後のローカル作業ブランチ新規作成（`git switch -c`）および各Task完了時の `git add`・`git commit` のみ** とする。コミットメッセージは `sddd-commit-msg` の規約（日本語 Conventional Commits・全行100文字以内・`commitlint` 準拠）に従う。
   - **`git push`, `git rebase`, `git reset --hard`, `git checkout --` 等のリモート操作・履歴改変・破壊的Git操作は一切禁止する。**
3. **Task単位のサブエージェント委譲によるコンテキスト分離 (Subagent Delegation per Task)**:
   - 複数Taskを単一コンテキストで連続実装することによるコンテキスト肥大化・品質劣化を防ぐため、親オーケストレーターは全体進行・事前チェック・Task間引き継ぎ・自動コミット・最終確認に専念する。
   - 各Taskの実装・検証・JIT同期は **Taskごとに独立したサブエージェント** へ委譲し、コードレビューも **読み取り専用の独立レビューサブエージェント** で実施する（サブエージェント非対応環境では、Task単位でスコープとロールを明示的に区切ってフォールバック実行する）。
4. **Task単位の完全サイクル＆チェックポイント確定 (Atomic Task Cycle)**:
   - 各Taskで `実装（計画自動承認）→ テスト・静的解析 → 独立2パスレビュー＆修正 → 再検証 → JIT同期 → 自動コミット → ADO Task Done更新` を完結させ、チェックポイントを確定してから次Taskへ進む（未コミット状態で ADO Task が `Done` になるのを防ぐため、必ずコミット成功後に状態更新する）。
5. **サーキットブレーカー（3ストライクルール＆即停止）**:
   - 検証エラーが **2〜3回の修正試行** でも解消しない場合、またはコードレビューで仕様矛盾や人間判断が必要な `Blocker` が検出された場合は、**絶対にコミットせず（ADO Task も `Done` にせず）即時停止**し、状況をユーザーに報告してエスカレーションする。
6. **親ワークアイテムの受入基準とデザイン原則の貫徹**:
   - 個別Taskの消化だけでなく、親ワークアイテム（PBI / Bug / 上位 Feature）の受入基準・再現手順・技術設計サマリー、および `docs/design/`（存在する場合）を全Taskを通じて遵守し、最後にPBI全体としての達成を確認する。

---

## ワークフロー手順

> [!NOTE]
> **ポリレポ / マルチルートワークスペース対応**: ワークスペース内に複数リポジトリ（複数ルート、または直下の子ディレクトリに複数の `.git`）が存在する場合は、[polyrepo-guidelines.md](./references/polyrepo-guidelines.md) を読み込み、そのルールを併せて適用すること。

### Phase 1: 対象ワークアイテム特定・Gitガードチェック & 着手前確認（Read-Only）

※このフェーズでは、ソースコード・ドキュメント・ADOワークアイテム・Git状態に対して一切の変更を行わない。

1. **対象親ワークアイテムの特定と種別ガードレール**:
   - プロンプトから対象の親ワークアイテム ID（PBI / Bug の ID、例: `#123`）を特定する。
   - 未指定の場合は勝手に推測せず、ユーザーに「どの PBI / Bug（ワークアイテム ID）を実装しますか？」と確認する。
   - ADO MCP の `wit_work_item` ツール（`expand: "All"`）で対象ワークアイテムの詳細を取得し、`System.WorkItemType` を確認する。
   - **種別ミスマッチ時のガードレール（誤呼び出し防止）**:
     - `System.WorkItemType` が **`Task`** だった場合は、勝手に自動実装や自動コミットへ進まず**即座に停止**し、以下を確認する：
       - 単一 Task を計画確認しながら慎重に実装したい場合は **`sddd-implement-step-ado`** を使うよう案内する。
       - 親ワークアイテム（`System.Parent` / `Hierarchy-Reverse` リンクの PBI/Bug）配下の未完了 Task をまとめて自動実装したい場合は、親アイテムの ID・タイトルを提示してそちらを対象に進めてよいか確認する。
     - `System.WorkItemType` が **`Feature`**（または `Epic`）だった場合は、配下の子 PBI/Bug 一覧を提示し、どの PBI/Bug を対象にするか確認する。
   - 親ワークアイテム（`Product Backlog Item` / `Bug` 等）の `System.Title`, `System.Description`（要件・技術設計サマリー）, `Microsoft.VSTS.Common.AcceptanceCriteria`, `Microsoft.VSTS.TCM.ReproSteps` を把握する。

2. **配下子 Task 一覧の取得と実行順の決定**:
   - 親ワークアイテムの `Relations` 内の子リンク（`rel: "System.LinkTypes.Hierarchy-Forward"`）から子 `Task` の ID 一覧を取得し、各子 Task の詳細（`System.Title`, `System.State`, `System.Description`）を取得する。
   - すでに完了状態（`Done` / `Closed` / `Resolved` 等）の Task はスキップ対象、未完了の Task を実行対象とし、タイトルのステップ番号および「前提・依存Step」の記述に従って実行リストを確定する。
   - 未完了の子 Task が0件の場合はその旨を報告して終了する。

3. **Gitガードチェック（必須）**:
   - 対象リポジトリのブランチ名と作業ツリー状態を確認する：
     - `git status --porcelain`（未追跡・未コミットの変更が一切ないこと）
     - `git branch --show-current`（保護ブランチ `main` / `master` 等の上にあるかどうか）
   - **未コミットの変更が残っている場合**は、事故防止のため**実行を開始せず**ユーザーに変更の退避・コミットを依頼して停止する（自動ブランチ作成も行わない）。
   - **作業ツリーがクリーンで、かつ保護ブランチ（`main` / `master` 等）上にいる場合**は、即停止せず新規作成するローカル作業ブランチ名案を用意し、Step 4 の着手前確認に含めてユーザー承認を求める：
     - デフォルト命名案: PBI は `feature/<親ID>-<slug>`、Bug は `bugfix/<親ID>-<slug>`（例: PBI `#123` のタイトルから簡潔な英字 kebab-case スラグを生成して `feature/123-login-screen` / Bug なら `bugfix/123-fix-login`）。
     - 既存のローカルブランチ名（`git branch --list`）と重複しないことを確認し、承認時にユーザーが別名を指定できる旨を添える。
     - ※リモートブランチ作成や ADO ワークアイテムへのブランチ紐づけは行わず（リモート操作禁止ガードレール維持）、ローカルブランチ作成のみとする。
   - リポジトリの `commitlint` 設定（`commitlint.config.*` 等）と直近のコミット履歴（`git log --oneline -5`）を確認し、コミット規約を把握しておく。

4. **着手前確認の提示（1回のみ）**:
   - ユーザーに以下のサマリーを分かりやすい日本語で提示し、GOサイン（「OK」「進めて」等）を求める：
     - 対象の親ワークアイテム（種別・ID・タイトル）
     - 実行予定の未完了子 Task 一覧（実行順・Task ID・タイトル）およびスキップする完了済み Task
     - 作業ブランチ名と `git status` クリーン確認結果（保護ブランチ上にいる場合は「新規作成・切り替え予定のローカル作業ブランチ名案」を明示し、ブランチ名の変更希望があれば指示できる旨を記載）
     - 実行方針（承認後に必要ならローカル作業ブランチ作成、各Taskの計画確認は自動承認、Taskごとにサブエージェント委譲・独立レビュー・JIT同期・自動コミット・ADO `Done` 更新、`git push` なし）
   - ユーザーから承認を得るまで Phase 2 へ進まない。

---

### Phase 2: Taskごとの自律実行ループ

承認を得たら、保護ブランチ上にいた場合はループ開始前に **2-0（作業ブランチ作成）** を実行し、その後実行リストの先頭から各未完了 Task について **2-1 〜 2-5** を順番に実行する。

#### 2-0. 作業ブランチの作成・切り替え（保護ブランチ上にいた場合のみ）

- 承認されたブランチ名でローカル作業ブランチを作成・切り替える：`git switch -c <承認されたブランチ名>`
- 切り替え後、`git branch --show-current` で保護ブランチ上でないことを確認してから 2-1 へ進む。
- ブランチ作成に失敗した場合（既存ブランチとの衝突など）は無理に続行せず即時停止してユーザーへ報告する。

#### 2-1. 実装・検証の委譲（実装サブエージェント）

- 親オーケストレーターは、対象 Task の実装に必要な最小限かつ十分なコンテキスト（対象 Task の ID・タイトル・Description、親ワークアイテムの要件・受入基準・再現手順・技術設計サマリー、参照すべき `docs/spec/`・`docs/adr/`・`docs/design/`、直前までの完了Taskの要約）をまとめ、**書き込み可能な実装サブエージェント**へ委譲する。
- **モデル選定の推奨**: 基本は**親モデルの継承（`inherit`）**とする。モデル指定可能な環境では、`sddd-spec-ado` で十分詳細化された定型Taskであればコスト・速度最適化のため軽量〜中級モデル（例: `flash` 等）を選定してもよく、逆に複雑な状態管理・難関ロジックや修正で行き詰まった再試行時は上位・高性能モデル（例: `pro` 等）の使用を推奨する。
- 実装サブエージェントへの指示要件：
  - ユーザーへの実装計画確認はスキップし、内部で方針を整理して即座に実装に着手すること。
  - `sddd-implement-step-ado` の Step 3（実装・テスト作成・デザイン基準準拠・コードコメント方針）および Step 4（Task Description に記載されたテスト・Lint・型チェック・ビルド等の検証コマンド実行と機械的エラー解消）を厳格に実施すること。
  - **Gitへの書き込み操作（`git add`, `git commit` 等）および ADO ステータス更新は行わないこと**（これらは親オーケストレーターが一元管理する）。
  - 検証コマンドのエラーが **3回（3ストライク）** 修正を試みても解消しない場合、またはTaskの前提と既存コードに重大な矛盾がある場合は、無理に続けず原因を整理して親へ失敗報告を返すこと。

#### 2-2. 独立2パスコードレビュー（レビューサブエージェント：`sddd-code-review` 準拠）

- 2-1 の検証コマンドがすべてパスしたら、親オーケストレーターは **読み取り専用の独立レビューサブエージェント** を起動する（モデル指定可能な環境では上位・高性能モデル `pro` 等を推奨）。
- **`sddd-code-review` への委譲（必須読み込み）**:
  - レビューサブエージェントには、**`sddd-code-review` スキル（`SKILL.md`）を必ず読み込み、組み込み呼び出しモード（事前確認・レビュイー向けコメント案なし）としてコアレビュー基準に完全準拠すること**を指示する。
  - **コンテキスト汚染の防止**: 実装サブエージェントの思考経緯や言い訳は一切渡さず、「変更差分（`git diff` / 未追跡ファイル）・対象Taskのゴール・親ワークアイテムの受入基準/再現手順・参照すべき `docs/spec/` / `docs/adr/` / `docs/design/`」のみを渡す。
  - 最小限の契約として、反証視点・2パス構成（Pass 1: 正しさ/仕様/条件付き5観点、Pass 2: マクロ設計 SOLID/DRY）・証拠ベース（ファイルパス/行番号/根拠必須）・重要度分類（`Blocker`［自律修正可 / 人間判断要を明記］ / `Major` / `Minor`）で観点別の構造化レポートを返させる。

#### 2-3. 指摘事項の修正＆再検証（必要な場合のみ）

- レビュー結果を確認し、以下のように分岐する：
  - **人間の設計判断が必要な `Blocker`**（仕様の矛盾、要件解釈の分岐、破壊的変更の可否判断など）がある場合 → **サーキットブレーカー発動（即停止）**。
  - **自律修正可能な `Blocker` / `Major`** がある場合 → 実装サブエージェント（対象Taskの担当サブエージェントへ継続指示、または新規起動）に指摘事項を渡して修正し、検証コマンドを再実行して全グリーンを確認する（`Minor` は過剰修正を防ぐためコード変更せず、最終報告での共有のみに留める。再修正に伴う追加のレビューループは行わない）。
  - 再検証が3ストライクで通らない場合 → **サーキットブレーカー発動（即停止）**。

#### 2-4. JIT同期 & Task単位の自動コミット（親オーケストレーターが実行）

- 実装・検証・レビュー修正が確定した直後、対象Taskの「仕様ドキュメント同期対象 (JIT Sync)」と確定したコード実態に基づき、`docs/spec/` 本体（および必要に応じて `CONTEXT.md` 等）を更新する（対象がない場合はスキップ）。
- 親オーケストレーター自身が `git status --porcelain` と `git diff --stat` を確認し、対象Taskに関係のないファイルや機密情報（`.env` 等）が含まれていないことを検証する。
- `sddd-commit-msg` のルール（Conventional Commits 1.0.0・日本語記述・全行100文字以内・`commitlint` 準拠）に従い、対象ADO Task ID（および親ID）と変更の背景・要点が分かるコミットメッセージを作成する。
- 対象Taskの変更ファイル（コード・テスト・更新した `docs/spec/` 等）を `git add` でステージングし、`git commit` を実行する。
- コミットフック（`commitlint` / `lint-staged` 等）でエラーになった場合は原因を修正して再試行する（最大3回、超えたらサーキットブレーカー発動）。

#### 2-5. ADO Task 状態更新

- 2-4 の自動コミットが成功したら、ADO MCP の `wit_work_item_write` ツールを使用して、対象 Task の `System.State` を `Done`（またはプロジェクトの完了状態）に更新する。
- 万一 ADO API の更新に失敗した場合は、**コミットは既に確定しているためロールバック（`git reset` 等）は行わず**、コミット済みであることと ADO Task の `Done` 更新失敗をユーザーに報告して停止（またはリトライ案内）する。
- 状態更新成功後、進捗（完了したTaskとコミットハッシュ）を簡潔に記録し、次のTaskへ進む。

---

### サーキットブレーカー発動時の停止プロトコル

Phase 2 の途中で以下の停止条件に該当した場合、**未コミットの変更はそのまま残し（コミットも `git reset` も行わず、対象ADO Task も `Done` にしない）**、直ちにループを中断して以下をユーザーに報告する：

- **完了済みTaskとコミット一覧**: どこまでが正常に `Done`・コミット済みか
- **停止したTaskと原因**: 3ストライクを超えたエラー詳細、または人間判断が必要な `Blocker` 指摘の内容（ファイル・行番号・根拠）
- **未コミット変更の状況**: `git status --short` の概要
- **推奨される次のアクション**: 仕様判断の選択肢、あるいは `sddd-implement-step-ado` への切り替え提案など

---

### Phase 3: PBI全体の最終検証 & 完了報告

1. **全体整合と受入基準の最終確認**:
   - 全子Taskの完了後、親ワークアイテム（PBI / Bug）の受入基準（Acceptance Criteria）または再現手順（Repro Steps）が全体として漏れなく満たされているかを確認する。
   - 必要に応じてプロジェクト全体のテスト・ビルドコマンドを実行し、Task間の結合によるデグレがないことを確認する。
   - ※親ワークアイテム自体の `Done` への遷移は、PRマージや受入確認のタイミングがチーム運用に依存するため自動更新せず、最終報告で全子Task完了の旨とあわせて案内する。

2. **最終完了報告**:
   - 自然な日本語の文章で、以下の内容をまとめてユーザーに報告する：
     - 親ワークアイテムのゴール・受入基準（または再現手順解消）の充足状況
     - 完了した各 ADO Task の一覧（ID・タイトル・`Done` 更新済み）と対応するコミットハッシュ・コミット件名
     - 各 Task のレビュー結果サマリー（修正した `Blocker`/`Major`、および参考共有する `Minor` 項目）
     - JIT同期で更新した `docs/spec/` ファイル一覧
     - 全体検証の実行結果
     - 次のアクション案内（`git log` での履歴確認、ユーザーによる `git push` / PR作成、親ワークアイテムの状態更新案内）
