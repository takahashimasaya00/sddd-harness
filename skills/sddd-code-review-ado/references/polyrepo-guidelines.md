# Polyrepo / Multi-Root Workspace Guidelines (`sddd-code-review-ado`)

ワークスペース内に複数のリポジトリが存在する **ポリレポ構成** で `sddd-code-review-ado` を実行する際の追加ルール。
単一リポジトリ（モノレポ含む）の場合は本ガイドを適用せず、通常の `SKILL.md` の手順どおり進めること。

---

## 1. ポリレポ構成の自動判定と `<docs-repo>` の特定

以下のいずれかに該当する場合、**ポリレポモード**として動作する：

1. **マルチルートワークスペース**: 複数のワークスペースルートが開かれており、それぞれに `.git`（ディレクトリまたはファイル）が存在する。
2. **親フォルダまとめ型**: ワークスペースルート直下に `.git` がなく、直下の子ディレクトリに複数の `.git` が存在する。

**`<docs-repo>`（SSOT）の特定手順**:
1. ワークスペース内で `docs/spec/`（または `docs/adr/`, `docs/design/`）を持つリポジトリを `<docs-repo>` として特定する（複数候補がある場合はユーザーに確認）。

---

## 2. PR 対象リポジトリと `<docs-repo>` の対応付け

- 仕様ドキュメント（`docs/spec/`, `docs/adr/`, `docs/design/`）は `<docs-repo>` 配下から読み込む。
- `repo_pull_request` / `repo_pull_request_thread` / `repo_pull_request_thread_write` / `repo_file` を呼び出す際は、PR が属する **ADO リポジトリ名（`repositoryId`）とプロジェクト名（`project`）** を明示的に指定する。
- 関連する複数リポジトリにまたがる PR 群（例: フロントエンド PR とバックエンド PR）を連続レビューする場合は、リポジトリ間の API・型・エラー契約の整合性も Pass 1（後方互換性 & 影響範囲）で確認する。

---

## 3. レポート出力時の表記

- 指摘事項には対象リポジトリ名が分かるよう **`<repo-name>/path/to/file:行番号`** の形式で明記する（ただし `repo_pull_request_thread_write` の `filePath` パラメータには対象リポジトリ内のルート相対パス `/path/to/file` を渡すこと）。
