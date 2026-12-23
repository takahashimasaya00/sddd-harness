# ローカルバックログ形式ガイド (`docs/backlog/`)

`sddd-refactor-audit` でリファクタリング PBI を `docs/backlog/` に起票する際の標準フォーマット仕様。既存の `sddd-refinement` / `sddd-spec` / `sddd-implement` と完全互換の形式を使用する。

---

## 1. ディレクトリ & ファイル構成

```text
docs/backlog/
├── 001-user-auth-feature/
│   └── feature.md
├── 002-login-screen/
│   ├── pbi.md
│   └── task-01-api.md
└── 003-refactor-date-formatting/
    └── pbi.md              # sddd-refactor-audit で起票されたリファクタリング PBI
```

### 採番と命名規則
- **フォルダ名**: `###-refactor-<kebab-case-slug>`（3桁ゼロ埋め連番。既存の `docs/backlog/` 内の最大番号 + 1、初回は `001`）
- **ファイル名**: `pbi.md`

---

## 2. YAML フロントマター仕様

```yaml
---
id: "003"
type: pbi
title: "<人間が価値を理解できるリファクタリングPBIタイトル>"
status: ready # draft | ready | in_progress | done
tags:
  - refactoring
  - tech-debt
parent: "../001-xxx/feature.md" # 親Feature等がある場合のみ記載
created_at: "YYYY-MM-DD"
updated_at: "YYYY-MM-DD"
---
```

### ステータスのライフサイクル
- `sddd-refactor-audit` 完了時: 起票された PBI を `status: ready` に設定（そのまま `sddd-spec` に着手可能）
- `sddd-spec` 完了時: 技術設計サマリーが追記され、子 Task (`task-XX-*.md`) が `status: todo` で作成される
- `sddd-implement` 完了時: 各 Task と親 PBI が `status: done` に更新される
