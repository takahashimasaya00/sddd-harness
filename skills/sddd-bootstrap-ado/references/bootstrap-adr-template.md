# 新規プロジェクト技術選定 ADR テンプレート (`0001-technology-stack.md`)

新規アプリケーション（グリーンフィールド）を `sddd-bootstrap` / `sddd-bootstrap-ado` で立ち上げる際、Grilling で合意した技術スタック・選定理由・トレードオフ・品質ゲート方針を記録する初期 ADR の標準テンプレート。

---

## 採番 & ファイル名
- **ファイル名**: `docs/adr/0001-technology-stack.md`
- **ステータス**: `Accepted`

---

## テンプレート

```markdown
# 0001. 初期技術スタックおよび開発基盤の選定

## Context

本プロジェクトは新規アプリケーション（<プロジェクト名>）として立ち上げられ、<誰のどんな課題を解決するか・ビジネス目的> を実現することを目指している。
開発初期からアーキテクチャの一貫性と保守性を確保し、人間と AI エージェントが共通の前提のもとで段階的に機能開発を進められるよう、採用する技術スタックおよび品質ゲート基盤を初期ベースラインとして決定・記録する。

## Decision

プロダクト要件（MVPスコープ、チーム/開発者の習熟度、運用コスト、将来の拡張性）を踏まえ、以下の技術スタックおよび開発基盤を採用する。

### 1. フロントエンド / クライアント *(該当する場合のみ)*
- **フレームワーク / ライブラリ**: <例: Next.js (App Router) / Vite + React 19 / Angular 等>
- **言語**: <例: TypeScript (strict: true)>
- **スタイリング / UI**: <例: Tailwind CSS v4 / CSS Modules / shadcn/ui 等>
- **状態管理 / データ取得**: <例: TanStack Query + Zustand / React Context 等>

### 2. バックエンド / API *(該当する場合のみ)*
- **ランタイム / フレームワーク**: <例: Node.js (Hono / NestJS) / Python (FastAPI) / Go 等>
- **API 形式**: <例: REST (OpenAPI) / tRPC / GraphQL>
- **認証 / 認可**: <例: Auth.js / Entra ID / Supabase Auth / MVPでは対象外>

### 3. データ永続化 / ストレージ *(該当する場合のみ)*
- **データベース**: <例: PostgreSQL / SQLite / Azure Cosmos DB / なし>
- **ORM / クエリビルダ**: <例: Drizzle ORM / Prisma / SQLAlchemy>
- **ストレージ / キャッシュ**: <例: Azure Blob Storage / Redis / なし>

### 4. 品質ゲート・開発基盤（`sddd-implement-ado` 標準検証コマンド）
- **Linter / Formatter**: <例: Biome / ESLint + Prettier>
- **型チェック**: <例: `tsc --noEmit`>
- **テスト基盤**: <例: Vitest + Testing Library / Playwright / pytest>
- **コミット規約・検証**: <例: Conventional Commits 1.0.0（`sddd-commit-msg` 準拠: 日本語記述・全行100文字以内） / `@commitlint/cli` + `@commitlint/config-conventional`（`subject-case` 無効化）>
- **Git Hooks（コミット時強制）**: <例: Lefthook または Husky + `lint-staged`（`pre-commit`: Lint / Format、`commit-msg`: `commitlint`）>
- **標準検証コマンド**:
  - Lint / Format: `<例: npm run lint>`
  - 型チェック: `<例: npm run typecheck>`
  - テスト: `<例: npm test>`
  - ビルド: `<例: npm run build>`

### 5. インフラ / デプロイ / CI/CD
- **ホスティング環境**: <例: Vercel / Azure Static Web Apps / Azure Container Apps / ローカル実行>
- **CI/CD**: <例: GitHub Actions / Azure Pipelines / MVP後に導入>

## Alternatives Considered（検討した代替案とトレードオフ）

- **<代替案1（例: Next.js ではなく Vite + Hono を選んだ場合）>**:
  - 比較観点と不採用とした理由を自然な文章で記述する。
- **<代替案2（例: Prisma ではなく Drizzle を選んだ場合）>**:
  - 比較観点と不採用とした理由を自然な文章で記述する。

## Consequences

- **メリット**:
  - 初期段階から型安全性・テスト・静的解析の検証コマンドが統一され、機能追加時の品質を機械的に担保できる。
  - 選定背景とトレードオフが明文化されているため、後続の設計（`sddd-spec-ado`）やレビュー（`sddd-code-review-ado`）で判断がぶれない。
- **制約・注意点**:
  - <採用スタック特有の学習コスト、制約事項、MVP以降に見直しが必要なポイント等を記述する>
- **今後の変更方針**:
  - 主要フレームワーク・DB・認証基盤の変更など不可逆な設計変更を行う場合は、次番の ADR（`0002-*.md` 以降）を起票して合意形成を行う。

## Status

Accepted
```
