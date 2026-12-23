# ローカルバックログ形式ガイド (`docs/backlog/`)

Azure DevOps を使わずにリポジトリ内で要件・設計・タスクを管理するための標準フォーマット仕様。

---

## 1. ディレクトリ & ファイル構成

確定仕様（`docs/spec/`）と混在するのを防ぐため、作業アイテムは `docs/backlog/` 配下にアイテム単位のフォルダを切って管理する。

```text
docs/backlog/
├── 001-mvp-release/
│   └── feature.md                # MVP 全体親 Feature
├── 002-project-setup/
│   ├── pbi.md                    # セットアップ要件・受入基準 + 技術設計サマリー
│   ├── task-01-init-scaffold.md  # 実装ステップ1
│   ├── task-02-lint-and-test.md  # 実装ステップ2
│   └── task-03-walking-skeleton.md
└── 003-first-mvp-feature/        # MVP 機能 PBI ドラフト（任意）
    └── pbi.md
```

### 採番と命名規則
- **フォルダ名**: `###-<kebab-case-slug>`（3桁ゼロ埋め連番）
- **親ファイル名**: 種別に応じて `feature.md` / `pbi.md` / `bug.md` のいずれかを使用
- **子Taskファイル名**: 同フォルダ内に `task-XX-<kebab-case-slug>.md`（2桁ゼロ埋め連番：`task-01-...`, `task-02-...`）

---

## 2. YAML フロントマター仕様

### 親アイテム (`feature.md` / `pbi.md` / `bug.md`)
```yaml
---
id: "002"
type: pbi # feature | pbi | bug
title: "<タイトル>"
status: ready # draft | ready | in_progress | done
parent: "../001-mvp-release/feature.md" # 親Feature等がある場合のみ記載
created_at: "YYYY-MM-DD"
updated_at: "YYYY-MM-DD"
---
```

### 子Task (`task-XX-<slug>.md`)
```yaml
---
id: "002-01"
type: task
title: "Step 1: <概要>"
status: todo # todo | in_progress | done
parent: "./pbi.md" # 親ファイルへの相対パス（"./pbi.md" または "./bug.md"）
created_at: "YYYY-MM-DD"
updated_at: "YYYY-MM-DD"
---
```

### `sddd-bootstrap` における初期ステータス
- **親 Feature (`001-mvp-release/feature.md`)**: MVP 全体のスコープと子 PBI 一覧を束ねる親として `status: ready` を設定する。
- **セットアップ PBI (`002-project-setup/pbi.md`)**: 即座に `sddd-implement` へ渡せる状態のため `status: ready`、配下の子 Task は `status: todo` を設定する。
- **MVP 機能ドラフト (`003-*` 以降)**: 後続で `sddd-refinement` による要件深掘りを行う前提のため `status: draft` を設定する。
- ファイルは完了後も削除・自動移動せずその場に残し、`updated_at` を更新する。
