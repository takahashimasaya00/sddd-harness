# 🛠️ Skill-Doc Driven Development Harness

<p align="center">
  <img src="./docs/images/sddd_icon.jpg" alt="SDDD Icon" width="120" />
</p>

**Skill-Doc Driven Development Harness（SDDD Harness）** は、ドキュメント（仕様書・設計判断・デザイン方針）と Skills（実行可能な開発手順書）を共通言語として、人間とAIエージェントが認識を揃えながら開発を進めるためのフレームワークである。

AIにいきなりコードを書かせると、「背景や全体設計を知らないまま動くコードだけ作ってしまい、仕様とコードが乖離する」「後から人間が読んでも意図が分からない」といった問題が起きがちだ。SDDDでは、要件定義・設計・実装・ドキュメント同期の各工程をスキルとして定義することで、**人間が判断・承認しやすい分かりやすい文章とドキュメントを保ちながら、高品質な開発サイクルを回すこと**を目指している。

![SDDD Concept](./docs/images/sddd_concept.jpg)

### 🏛️ SDDDを支える2つの柱

- **Documents（ドキュメント）**: プロジェクトにおける「Single Source of Truth（単一の真実の情報源）」。システムの構成、データモデル、機能仕様、アーキテクチャの決定理由、デザイン思想などを体系的に記録する。AIと人間が常に同じコンテキストを共有できるため、前提のズレや手戻りを防げる。
- **Skills（スキル）**: 開発プロセスの「Executable Runbook（実行可能な手順書）」。要件の深掘りから設計、実装、ドキュメントの逆同期、コミットメッセージ作成まで、各工程でAIが守るべき調査手順や出力品質を規定し、誰が使っても安定したアウトプットを引き出す。

## 📖 Skills概要

開発のライフサイクルに合わせて、以下のスキル群を用意している。要件やタスクをリポジトリ内の Markdown で管理する**ローカル完結版**と、**Azure DevOps（ADO）連携版**の2系統があり、チームの運用に合わせて選択できる。

```mermaid
flowchart LR
    subgraph Setup ["初期構築・基盤"]
        direction TB
        Bootstrap["sddd-bootstrap / -ado<br/>新規アプリ立ち上げ（0→1）"]
        Init["sddd-init-docs<br/>既存コードから仕様・ADR生成"]
        Design["sddd-design-concept<br/>デザイン定義（任意・後追い可）"]
    end

    subgraph Main ["日常の開発サイクル（ローカル / ADO）"]
        Refine["sddd-refinement / -ado<br/>要件定義"] --> Spec["sddd-spec / -ado<br/>設計・Task化"] --> Impl["sddd-implement / -ado<br/>PBI一括自律実装・自動コミット"]
        Spec -.->|"難関Taskの慎重実装"| ImplStep["sddd-implement-step / -ado<br/>1 Taskずつ計画承認・手動コミット"]
    end

    Setup --> Main
    Audit["sddd-refactor-audit / -ado<br/>定期コード診断・負債PBI起票"] -.->|"大規模負債のPBI"| Spec
    Refactor["sddd-refactor<br/>小〜中規模の即時リファクタ"] -.->|"その場で安全に掃除"| Main
    Sync["sddd-sync<br/>先行コードの逆同期"] -.->|"仕様書を更新"| Main
    Main -.->|"変更差分"| Commit["sddd-commit-msg<br/>コミット案作成"]
    Main -.->|"共通レビュー基準 / 第三者PR"| Review["sddd-code-review / -ado<br/>独立2パスコードレビュー"]
```

### 🌱 sddd-bootstrap / sddd-bootstrap-ado

ゼロから新規アプリケーション・新規プロジェクト（グリーンフィールド / 0→1）を立ち上げるときに、**最初の一歩として実行する新規基盤構築スキル**（既存コード向けの `sddd-init-docs` と対をなす起点スキル）。
プロダクト企画・MVPスコープ整理・技術スタック選定を対話（Grilling）で合意形成したうえで、初期の `docs/adr/0001-technology-stack.md` と Phantom Spec を防ぐ最小ベースラインの `docs/spec/` を生成し、**即座に `sddd-implement` / `sddd-implement-ado` で足場構築（Walking Skeleton）を実行できるセットアップ PBI ＋ 子Task 群**および MVP 機能の初期ドラフトを作成する（本スキル自体はコード生成や Git 操作を行わず、Web UI を持つアプリでは後続アクションとして `sddd-design-concept` の実行を案内する）。
- **`sddd-bootstrap`**: セットアップ PBI・子Task・MVP ドラフトをリポジトリ内の `docs/backlog/` に書き出す（ローカル完結版）。
- **`sddd-bootstrap-ado`**: セットアップ PBI・子Task・MVP ドラフトを Azure DevOps 上に一括起票する（ADO連携版）。

### 🏗️ sddd-init-docs

既存のプロジェクトに対してSDDDを新しく導入するときに、**最初の一歩として実行する初期ドキュメント生成スキル**。
コードベースを段階的に解析したうえで、ユーザーへの1ラウンドの確認（Grilling）を通じてビジネス目的やターゲット像をすり合わせ、`docs/spec/`（システム構成・データモデル・機能仕様）と初期の `docs/adr/0001-technology-stack.md` を一括構築する。

### 🎨 sddd-design-concept

Webアプリケーションの**デザイン哲学、UI/UXの体験ゴール、トーン＆マナー、カラーやタイポグラフィなどのデザイントークン**を定義・整備するスキル。
既存のデザイン資料や技術スタックを調べたうえで、対話（Grilling）を通じて世界観や設計意図を言語化し、`docs/design/concept.md` および `docs/design/tokens.md` として出力する。実装担当（人間・AI）が「なぜこの見た目・余白・色なのか」を理解した上でUIを作れるようにするための土台となる。

### 🎯 sddd-refinement / sddd-refinement-ado

アイデア段階の要望や起票されたばかりのアイテム（Feature, PBI / User Story, Bug）について、**開発に着手できる状態（Definition of Ready）まで要件と受入基準を磨き上げるスキル**。
実装詳細（クラス名やDBカラムなど）には踏み込まず、「誰のどんな課題を解決するのか（Why）」「正常系・異常系でどう振る舞うべきか（What）」を対話で深掘りする。合意した内容は、背景や利用シナリオが第三者にも分かる文章として出力する。
- **`sddd-refinement`**: リポジトリ内の `docs/backlog/` に構造化 Markdown として書き出す（ローカル完結版）。
- **`sddd-refinement-ado`**: Azure DevOps のワークアイテム（`Description` / `AcceptanceCriteria` や分割した子PBI）へ反映する（ADO連携版）。

### 📐 sddd-spec / sddd-spec-ado

Refinement が完了した PBI や Bug をもとに、**アーキテクチャ・データモデル・API・UIステートの設計を固め、段階的な実装ステップ（Task）に分解するスキル**。
既存の `docs/spec/` や `docs/design/`、`docs/adr/` を踏まえたうえで技術的な判断事項を対話で詰め、全体の設計見取り図（技術設計サマリー）を親アイテムに追記し、実装可能な粒度の子 Task を作成する。トレードオフを伴う重要な技術選定があった場合は `docs/adr/` に ADR を起票する（確定仕様である `docs/spec/` 自体は実装完了まで書き換えない）。
- **`sddd-spec`**: 親ファイル（`pbi.md` / `bug.md`）への設計サマリー追記と、同フォルダへの `task-XX-*.md` 書き出しを行う（ローカル完結版）。
- **`sddd-spec-ado`**: Azure DevOps の親ワークアイテム更新と、子 Task ワークアイテムの一括起票を行う（ADO連携版）。

### 🚀 sddd-implement / sddd-implement-ado

親アイテム（PBI / Bug）に紐づく未完了の子 Task 群を、**「着手前の1回確認（対象Task一覧・作業ブランチ確認／保護ブランチ時はローカルブランチ新規作成案・クリーン状態チェック）→ 必要に応じた作業ブランチ作成 → Task単位のサブエージェント委譲による自律実装（計画自動承認）→ テスト・静的解析 → 独立2パスコードレビュー・自己修正 → 仕様書のJIT同期・Task完了更新 → Taskごとの自動コミット」**のサイクルで一括完走させるオーケストレータースキル。
Task ごとにサブエージェントへ委譲することでコンテキスト肥大化を防ぎ、3ストライクルール（テスト・ビルド修正の連続失敗）や人間判断が必要な `Blocker` 検出時はコミットせず即停止するサーキットブレーカーを備える（`git push` や履歴改変は全面禁止）。
- **`sddd-implement`**: `docs/backlog/` の親アイテム（`pbi.md` / `bug.md`）配下の未完了 Task を一括実行し、完了時に各 Task および親の `status` を `done` へ更新する（ローカル完結版）。
- **`sddd-implement-ado`**: Azure DevOps の親ワークアイテム配下の未完了子 Task を一括実行し、各 Task の自動コミット成功後に ADO の State を `Done` へ更新する（ADO連携版）。

### 💻 sddd-implement-step / sddd-implement-step-ado

個別の単一 Task と親アイテム（要件・受入基準・技術設計サマリー）をもとに、**「実装計画の立案 → ユーザーの承認（LGTM） → 実装 → テスト・静的解析 → 独立2パスコードレビュー・自己修正 → 仕様書のJIT同期・完了更新」**という慎重なサイクルで 1 Task ずつ実装を進めるスキル（Git書き込み操作は一切行わない）。
複雑な仕様や難関ステップで人間と実装計画をすり合わせてから進めたい場合や、手動コミット運用を行いたい場合に選択する。
- **`sddd-implement-step`**: `docs/backlog/` の単一 Task ファイルに基づき実装し、完了時にフロントマターの `status` を `done` へ更新する（ローカル完結版）。
- **`sddd-implement-step-ado`**: Azure DevOps の単一 Task に基づき実装・検証・JIT同期とコミットメッセージ案の提示まで行う（未コミットのため ADO の State は更新せず、コミット後に `Done` へ更新する ADO連携版）。

### 🔍 sddd-code-review / sddd-code-review-ado

第三者が実装したソースコードやPR・ブランチ差分に対して、**反証視点・2パス構成（Pass 1: 正しさ・仕様整合・条件付き5観点 / Pass 2: マクロ設計 SOLID・DRY）・証拠ベース・重要度分類（`Blocker` / `Major` / `Minor`）**でレビューを行う読み取り専用スキル。`sddd-implement*` 4スキルの内部レビューでも共通のコアレビュー基準（SSOT）として委譲される。
単独起動時はレビュー実施前に「レビュイー向けコメント案の作成有無」を確認し、コアレビュー基準（観点）ごとに分類したレポートを出力する（長文時はコンテキスト保護のため Markdown ファイルへ出力）。
- **`sddd-code-review`**: ローカルのブランチ差分・コミット範囲・未コミット差分・指定ファイルを対象とした汎用レビュー＆共通コア基準（ローカル完結版）。
- **`sddd-code-review-ado`**: Azure DevOps の Pull Request を対象に、PR 差分・紐づくワークアイテム・既存スレッドを自動収集してレビューし、**ユーザーが明示承認した指摘のみ** ADO PR へインラインコメント投稿できる（ADO連携版）。

### 🩺 sddd-refactor-audit / sddd-refactor-audit-ado

既存コードベースと仕様ドキュメント（`docs/spec/`, `docs/adr/`, `docs/design/`）を横断調査し、**保守性・構造品質の6観点（重複ロジック・肥大化/責務過多・デッドコード・パターンの揺れ・設計ドリフト・テスト安全網の穴）**から技術的負債を洗い出す定期診断スキル（ソースコード自体は変更しない）。
発見した負債を「効果 × リスク/規模」の優先度付きレポートとして提示し、**ユーザーが選択・承認した項目のみ**を、コード詳細（How）を省いた「人間が優先度判断できる Why/What 形式」のリファクタリング PBI として起票する（詳細設計・段階的リファクタ実行は後続の `sddd-spec` → `sddd-implement` に委ねる）。
- **`sddd-refactor-audit`**: `docs/backlog/` の未完了アイテムとの重複を確認したうえで、承認項目を `docs/backlog/###-refactor-<slug>/pbi.md`（`status: ready`）として書き出す（ローカル完結版）。
- **`sddd-refactor-audit-ado`**: Azure DevOps 上の未完了 PBI との重複を確認したうえで、承認項目を `Product Backlog Item`（`refactoring; tech-debt` タグ付与、親 Feature 紐づけ任意）として起票する（ADO連携版）。

### 🧹 sddd-refactor

PBI や Task を切るほどではない**小〜中規模のコード掃除・局所的な構造整理（目安: 1〜数ファイル / 1テーマ）**を、その場で安全かつ手軽に完走させる直接リファクタリングスキル（Git 書き込み操作は行わない）。
`sddd-refactor-audit` と同じ保守性・構造品質の6観点で対象スコープ（直近の変更周辺・指定ディレクトリ・Quick Win 抽出）を診断し、**ユーザーが選択・承認した項目のみ**をベースライン確認（必要時は特性テスト先行追加）→ 振る舞い不変リファクタリング → テスト・静的解析 → `sddd-code-review` による独立2パスレビュー＆再検証 → 必要時のみ `docs/spec/` 最小 JIT 同期 → コミット案提示まで一貫実行する。大規模な構造変更が必要な候補は無理に触らず `sddd-refactor-audit` / `-ado` での PBI 化を案内する。

### 🔄 sddd-sync

プロトタイピングやホットフィックス、ワンショットの実装などによって**コード側を先行して変更したあとに、仕様書（`docs/spec/`）や ADR（`docs/adr/`）へ実態を逆同期（リバース反映）するスキル**。
Git の差分や変更されたコードを読み取り、新しく増えたデータモデル・API・画面仕様を既存のドキュメント構成に馴染む自然な文章で追記・マージする。重大な技術選定が含まれる場合は ADR の起票も提案するため、ドキュメントが古くなる（ドリフトする）のを防げる。

### 📝 sddd-commit-msg

`git-commit` スキルをベースに、**現在の変更差分とリポジトリの `commitlint` ルールから日本語の Conventional Commit メッセージ案を生成する提案専用スキル**。
`sddd-*` 運用の安全ガードレールに従い、`git add` や `git commit` などの書き込み操作は一切行わない。`commitlint` の「1行あたり100文字以内」の制約を守りつつ、変更の背景（Why）・主な内容（What）・影響範囲（Impact）が履歴から読み取れるように、`body` をしっかり記述したメッセージ案を提示する。

## 📁 フォルダ構成

Skills によってプロジェクト内に生成・管理されるドキュメントの標準的なディレクトリ構成例。各ディレクトリが担う役割は以下の通り。

```text
docs/
├── spec/                      # システムの現在の確定仕様（Single Source of Truth）
│   ├── features.md            # 全体機能マップ、画面仕様、ユースケース、エラー処理
│   ├── data-models.md         # エンティティ定義、型構造、DBスキーマ、制約
│   └── system-architecture.md # システム構成、API一覧、外部連携、インフラ情報
├── adr/                       # 重要な技術選定・設計判断の記録（イミュータブルな履歴）
│   ├── 0001-technology-stack.md
│   └── 0002-state-management-policy.md
├── design/                    # アプリ全体で共有するUI/UXの思想とデザイン基準
│   ├── concept.md             # デザイン哲学、ペルソナ、トーン＆マナー、レイアウト原則
│   └── tokens.md              # カラー、タイポグラフィ、余白、角丸などのトークン定義
└── backlog/                   # ローカル完結版（sddd-refinement / spec / implement）使用時の作業領域
    └── 001-login-screen/
        ├── pbi.md             # 要件・受入基準 ＋ 技術設計サマリー
        ├── task-01-api.md     # 実装ステップ1（API・データ層など）
        └── task-02-ui.md      # 実装ステップ2（画面・UI層など）
```

### 🧩 モノレポ / ポリレポ両対応

各スキルは、ワークスペース内の `.git` 配置およびマルチルート構成から**単一リポジトリ（モノレポ含む）かポリレポかを自動判定**する。

- **単一リポジトリ / モノレポ**: 追加設定は不要で、ルート直下の `docs/` をそのまま利用する。
- **ポリレポ（ワークスペースまとめ運用）**: フロントエンドとバックエンドなどでリポジトリが分かれている場合は、ドキュメント集約用のメタリポジトリ（例: `project-docs/`）に `docs/` を配置し、`.code-workspace` や親フォルダ配下で各アプリリポジトリと束ねる構成を推奨する。複数リポジトリが検出されると、各スキルの `references/polyrepo-guidelines.md` が自動的に適用され、リポジトリ名付きのパス表記、実行ディレクトリの明示、`git -C` による差分取得、リポジトリ別のコミットメッセージ案生成が有効になる。

```text
my-project.code-workspace
├── project-docs/       ← docs/spec, docs/adr, docs/design を集約（SSOT）
├── frontend-repo/
└── backend-repo/
```

## 🔌 依存Skills・MCP・CLIツール
- [grill-with-docs](https://github.com/mattpocock/skills/blob/main/docs/engineering/grill-with-docs.md)
- [grilling](https://github.com/mattpocock/skills/blob/main/docs/productivity/grilling.md)
- [git-commit](https://github.com/github/awesome-copilot/blob/main/skills/git-commit/SKILL.md)
- [Azure DevOps MCP](https://github.com/microsoft/azure-devops-mcp)（ADO連携版スキル使用時）
- [Azure CLI (`az`)](https://learn.microsoft.com/ja-jp/cli/azure/)（任意・推奨：`sddd-refinement-ado` で図解や画面イメージをワークアイテムへ無劣化アップロードする際に `az account get-access-token` + `curl` で使用。事前 `az login` が必要）
- [@mermaid-js/mermaid-cli (`mmdc`)](https://github.com/mermaid-js/mermaid-cli)（任意：`sddd-refinement-ado` で業務シーケンス図などの Mermaid 図解をローカルで PNG 画像化したい場合に使用。グローバルインストール `npm install -g @mermaid-js/mermaid-cli` 推奨）

## 🚀 モデル最適配分戦略

スキル＆ドキュメント駆動開発（SDDD）において **「思考・設計（Plan）は上級モデル、実行（Run）は下級モデル」** の原則を適用し、トークン消費を劇的に抑えつつ開発精度を最大化するためのモデル使い分け戦略をまとめる。

### 🗺️ 1. モデル配分ワークフロー

上級モデル（High-tier: 推論・抽象化・対話）と下級モデル（Low-tier: 定型実行・コード生成・検証）の境界線を示したワークフロー。

```mermaid
flowchart TD
    subgraph UpperTier ["👑 上級モデル（High-tier）領域：思考・設計・意思決定"]
        Bootstrap["sddd-bootstrap / -ado<br/>（新規立ち上げの1回のみ・企画＆技術選定）"]
        Init["sddd-init-docs<br/>（既存導入初期の1回のみ・全体俯瞰）"]
        Concept["sddd-design-concept<br/>（UI/UX・デザイントークン策定）"]
        Refine["sddd-refinement-ado<br/>（要件深掘り・Grilling・受入基準）"]
        Spec["sddd-spec-ado<br/>（アーキテクチャ・詳細仕様・ADO Task作成）"]
    end

    subgraph LowerTier ["⚡ 下級モデル（Low-tier）領域：定型実装・差分同期"]
        Implement["sddd-implement-ado<br/>（ADO Taskに沿った段階的実装・検証）"]
        Sync["sddd-sync<br/>（コード変更から仕様書への逆同期）"]
    end

    Bootstrap --> Concept
    Bootstrap -->|セットアップ Task 起票| Implement
    Init --> Concept
    Concept --> Spec
    Refine --> Spec
    Spec -->|精密な Task を起票する| Implement
    Implement -->|実装完了 / 乖離発生時| Sync
    Sync -.->|重大な意思決定 ADR起票の相談| Spec
```

### 📊 2. 各スキルの推奨モデル配分一覧

| スキル名 | 推奨モデル | 頻度 | トークン節約の視点と理由 |
| :--- | :---: | :---: | :--- |
| **`sddd-bootstrap`** / **`sddd-bootstrap-ado`** | **上級** 👑 | 極低（新規立ち上げ1回） | 0→1 のプロダクト企画・MVP分割・技術選定トレードオフ判断と、下級モデルが迷わず足場構築できるセットアップ Task 設計に高い推論力が必要。 |
| **`sddd-init-docs`** | **上級** 👑 | 極低（初回1回） | コード全体を俯瞰して「適切な抽象度の仕様書」へ落とし込む高い要約力が必要。**1度きりの実行**なのでケチらず上級で高品質な土台を作るのが吉。 |
| **`sddd-design-concept`** | **上級** 👑 | 低（初期/改修時） | 抽象的な世界観・UX思想を対話（Grilling）で引き出し、破綻のないトークン体系に落とし込む高度な推論力が必要。 |
| **`sddd-refinement`** / **`sddd-refinement-ado`** | **上級** 👑 | 中（PBIごと） | ユーザーの暗黙の前提を崩す「鋭い推論ツリー（Grilling）」と「筋の良い推奨解」の提示が命。ここで妥協すると手戻りコストが激増する。 |
| **`sddd-spec`** / **`sddd-spec-ado`** | **上級** 👑 | 中（PBIごと） | **Planの中核！** 既存仕様・ADR・デザインを横断統合し、「下級モデルが迷わず実装できる精密なロードマップ」を作る。ここを上級にするからこそ下流で節約できる。 |
| **`sddd-implement`** / **`sddd-implement-ado`** | **下級〜中級** ⚡ | **極高（日常）** | **最大のトークン＆手間削減ポイント！** PBI配下の未完了Taskをサブエージェント委譲で自動実装・自動コミット。独立レビューのみ上位モデル（`pro` 等）を使うと高品質と低コストを両立できる。 |
| **`sddd-implement-step`** / **`sddd-implement-step-ado`** | **下級** ⚡ | 中（難関Task） | 複雑な設計確認が必要な単一Taskを、計画承認（LGTM）を挟んで慎重に進める場合に使用。Taskに目的・ファイル・参照仕様・テストコマンドが明記されているため下級モデルでも十分回る。 |
| **`sddd-code-review`** / **`sddd-code-review-ado`** | **上級** 👑 | 高（PR/実装ごと） | マクロ設計の破綻・境界値・セキュリティ欠陥を反証視点で見抜く高度な推論力が必要。`sddd-implement*` からの独立レビュー委譲時も上級モデルを推奨。 |
| **`sddd-refactor-audit`** / **`sddd-refactor-audit-ado`** | **上級** 👑 | 低〜中（定期） | コードベース全体と `docs/` を横断俯瞰して本質的な構造負債を見極め、人間が優先度判断できる Why/What の言葉へ翻訳する高い抽象化力が必要。 |
| **`sddd-refactor`** | **中級〜上級** 👑 | 中（日常の小掃除） | 小〜中規模の診断・振る舞い不変の整理・必要時の特性テスト追加を1フローで安全に完結させる。独立レビュー委譲時は上級モデルを推奨。 |
| **`sddd-sync`** | **下級〜中級** ⚡ | 高（日常） | Git diffから変更箇所（型・API・画面）を抽出し、既存ドキュメントのフォーマットにマッピングして追記する定型作業が主。下級モデルで十分こなせる。 |
| **`sddd-commit-msg`** | **下級** ⚡ | **極高（日常）** | Git diffと `commitlint` 規約から日本語Conventional Commit案を生成する軽量タスク。下級モデルで高速・低コストに回る。 |

### 💡 3. コスト削減を最大化する運用のコツ

> [!TIP]
> **「下級モデルが迷わない Task」を上級モデルに書かせる**
> `sddd-spec-ado` で起票される Task に以下の4点が揃っているほど、`sddd-implement-ado` で下級モデルを使っても失敗しません：
> 1. 変更対象ファイルの一覧
> 2. 参照すべき仕様（型名、API名）
> 3. 具体的な実装方針
> 4. 検証コマンド（`npm test`, `lint` 等）

> [!IMPORTANT]
> **下級モデルの「3ストライクルール」（エスカレーション）**
> `sddd-implement-ado` で下級モデルがテストエラーやコンパイルエラーを解決できず、**2〜3往復ループしたら即座に上級モデルに切り替える**こと。
> 下級モデルの泥沼デバッグは最もトークンを無駄遣いするため、「詰まったら即上級」が鉄則です。

### 🔍 4. `sddd-implement-step-ado` 内部での Plan/Implement モデル分割戦略

`sddd-implement-step-ado` はスキル内部が **Plan（計画・承認）** と **Implement（実装・検証）** に分かれている。難関タスクで慎重に進める際にここをモデル分割すべきかの判断基準。

```mermaid
flowchart TD
    subgraph PlanPhase ["📋 Plan フェーズ（Step 1〜2）"]
        S1["Step 1: Task 確認 & 既存コード調査 & 計画立案"]
        S2["Step 2: ユーザーへの計画提示 & 承認（LGTM）"]
    end

    subgraph ImpPhase ["🛠️ Implement フェーズ（Step 3〜6）"]
        S3["Step 3: コード実装"]
        S4["Step 4: テスト・静的解析の実行"]
        S5["Step 5: コードレビュー & 自己修正（再検証含む）"]
        S6["Step 6: 仕様ドキュメントの JIT 同期 & Task 状態更新"]
    end

    S1 --> S2
    S2 -->|承認完了| S3
    S3 --> S4
    S4 --> S5
    S5 --> S6

    classDef high fill:#ffe6e6,stroke:#ff6666,stroke-width:2px;
    classDef low fill:#e6f7ff,stroke:#66b2ff,stroke-width:2px;
```

#### 🎯 パターン別おすすめ運用

| ステップの性質 | Plan（Step 1〜2） | Implement（Step 3〜6） | 運用の理由とメリット |
| :--- | :---: | :---: | :--- |
| **A. 通常のステップ**<br/>（定型CRUD、単一画面UI、既存パターンの拡張） | **下級** ⚡ | **下級** ⚡ | **【推奨】通しで下級！**<br/>`sddd-spec-ado`（上級）のTaskが詳細なため、下級モデルでも十分高精度なPlanが出せる。途中でモデルを切り替える操作コスト（手間）も削減。 |
| **B. 難関ステップ**<br/>（複雑な状態管理、複数モジュール連携、非自明なアルゴリズム） | **上級** 👑 | **下級** ⚡ | **【超効果的！】**<br/>既存コードの読み込みと精密な変更行計画は上級モデルに解かせ、承認された「完璧なPlan」をプロンプトに残した状態で下級モデルへスイッチして実装させる。 |
| **C. デバッグ・復旧時**<br/>（下級モデルがテストをパスできず詰まった時） | - | **上級に緊急切替** 👑 | 下級モデルが2〜3回ループしたら、手動で上級モデルに切り替えてエラーを即座に解決させる（3ストライクルール）。 |

### ⚖️ 5. `sddd-spec-ado`（設計フェーズ）のスキップ判断基準

`sddd-refinement-ado` の後、**`sddd-spec-ado` を挟むフルルート** と **直接実装計画を立てるショートカットルート** のどちらを選ぶべきかの分岐フロー。

```mermaid
flowchart TD
    Start["sddd-refinement-ado 完了"] --> Q1{"アーキテクチャ・データモデル・<br/>新規APIの追加/変更があるか？"}
    
    Q1 -- YES（新規機能・大規模改修） --> FullRoute["👑 sddd-spec-ado を実行（フルルート）<br/>docs/spec, adr を永続化し Task 起票"]
    Q1 -- NO（軽微な修正・局所的変更） --> Q2{"影響範囲は複数ファイルに及ぶか？"}
    
    Q2 -- YES --> FullRoute
    Q2 -- NO（単一ファイル/小バグ修正） --> Shortcut["⚡ sddd-spec-ado をスキップ（ショートカット）<br/>直接実装計画立案 → 下級モデルで実装"]

    FullRoute --> ImpLow["⚡ sddd-implement-ado（下級モデル）"]
    Shortcut --> ImpLow
    Shortcut -.->|実装後に仕様とのズレがあれば| Sync["⚡ sddd-sync で差分吸収"]
```

#### 🧭 フルルート vs ショートカットルートの比較

| 観点 | `sddd-spec-ado` を挟む（フルルート） 👑 | `sddd-spec-ado` をスキップ（ショートカット） ⚡ |
| :--- | :--- | :--- |
| **単発タスクのトークン** | やや多い（設計・ドキュメント更新分） | **少ない**（直接実装に進むため） |
| **中長期プロジェクト全体のトークン** | **圧倒的に少ない**（仕様書によるコンテキスト圧縮が効く） | 次第に増加（仕様書が陳腐化し、毎回全コード探索になる） |
| **下級モデルの実装成功率** | **極めて高い**（型・API・検証コマンドが確定しているため） | 中〜低（抽象的な受入基準からコードを書くため迷走しやすい） |
| **ドキュメントの鮮度** | 常に最新（Single Source of Truth） | コードとドキュメントが乖離（ドリフト）しやすい |
| **適したタスク** | **Feature新規開発、DB/型変更、API新設** | **軽微なバグ修正（Hotfix）、文言・スタイル微修正** |

## 🔁 実装後に要件漏れが見つかった場合のリカバリ運用

`sddd-implement` / `sddd-implement-ado` まで完了して動作確認をしたあとに要件漏れや追加仕様が見つかった場合は、PRマージ前か後か・漏れの規模に応じて以下を使い分ける。

### 1. PRマージ前（同じ作業ブランチ上）の漏れ → 既存PBIへの差分ループ【推奨】

元のPBIやTaskに漏れていた要件・設計・実装の履歴をきれいに残したい場合の王道ルート。SDDDの各スキルは既存アイテムへの差分追記と未完了Taskのみの再実行に対応している。

1. **`sddd-refinement` / `sddd-refinement-ado` で既存PBIに要件・受入基準を追記する**
   - 既存PBIを指定し、漏れていた要件と受入基準を追記する。すでに `sddd-spec` で書かれた「技術設計サマリー」や「子Task一覧」は保護されたまま要件部分のみが更新される。
2. **`sddd-spec` / `sddd-spec-ado` を再実行し、追加分のTaskだけを新規起票する**
   - 完了済みの既存Task（`done`）は重複作成せず「維持」とし、漏れに対応する新規Task（例: `task-04-xxx.md` / 新規子Task）の追加と「技術設計サマリー」の差分更新のみを行う。
   - **実行時のコツ**: 全面再設計と誤認されて不要なGrillingが走らないよう、「〇〇の要件漏れを追記したので、完了済みの既存Taskは維持したまま追加分の差分設計と新規Task起票だけお願い」と一言添えるとスムーズ。
3. **（ローカル版で `sddd-implement` を使う場合）更新した `docs/backlog/` を一度コミットする**
   - `sddd-implement` は着手前に作業ツリーがクリーンであることを必須チェックするため、追加したTaskや更新したPBIを先にコミットしておく（`sddd-spec` 完了時に提示されるコミットメッセージ案をそのまま利用できる）。
4. **`sddd-implement` / `sddd-implement-ado`（または `sddd-implement-step` / `-ado`）を再実行する**
   - 完了済みTaskは自動スキップされ、新しく増えた未完了Taskのみが実装・検証・独立2パスレビュー・`docs/spec/` へのJIT同期・自動コミットまで実行される。
   - **実行時のコツ**: 要件漏れの経緯を改めて説明する必要はなく、対象の親PBI（ファイルパスまたはID）を指定するだけでそのまま実行できる（ローカル版で `pbi.md` を手動追記して `status: done` のまま残っている場合でも、パスやIDを明示指定すれば問題なく対象として読み込まれる）。

### 2. PRマージ済み / スプリント完了後、または漏れが大きい場合

すでにPRをマージして履歴を閉じている場合や、要件漏れが大きくて別PRに切り出したい場合は、元のPBIを再オープンせず **新規PBI（不具合扱いなら新規Bug）** を起票して `sddd-refinement` → `sddd-spec` → `sddd-implement` の通常サイクルを回す。

### 3. Taskを切るほどでもない極小の微修正（文言修正・軽微な調整など）

PBIやTaskに記録を残す必要がないごく小さな修正であれば、コードを直接修正してコミットし、仕様書への反映が必要な場合のみ `sddd-sync` で `docs/spec/` へ逆同期する。

