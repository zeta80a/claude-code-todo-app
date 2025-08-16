# Todoアプリ - プロジェクトコンテキスト

## プロジェクト概要

React Router V7、SQLite（Cloudflare D1）、Cloudflare Workersを使用したモダンなTodoアプリケーション。

### 技術スタック

- **フレームワーク**: React Router V7 (Viteベース)
- **ランタイム**: Cloudflare Workers
- **データベース**: Cloudflare D1 (SQLite)
- **テスト**: Vitest (ユニットテスト), Playwright (E2E)
- **スタイリング**: CSS Modules
- **言語**: TypeScript

## 開発環境セットアップ

### 必要なツール

- Node.js 20.x以上
- pnpm (推奨) または npm
- Wrangler CLI (`npm install -g wrangler`)

### 初回セットアップ

```bash
pnpm install
npm run db:init  # ローカルD1データベースにマイグレーションを適用
```

## コーディング規約

### TypeScript

- strict modeを有効化
- 型定義は別ファイル（`types.ts`）に集約
- `any`の使用は禁止、`unknown`を使用
- 非同期処理は必ずエラーハンドリング

### React

- 関数コンポーネントのみ使用
- カスタムフックは`use`プレフィックス
- コンポーネントファイル名はPascalCase
- 1ファイル1コンポーネント

## 開発ワークフロー

- タスクが終わったらtypecheckとlintは必ず、そして毎回走らせること。

### ファイル構造

```
app/
├── routes/           # React Router V7のルート
├── components/       # 共通コンポーネント
├── hooks/           # カスタムフック
├── utils/           # ユーティリティ関数
├── types/           # 型定義
└── styles/          # グローバルスタイル
```

## アーキテクチャパターン

### React Router V7

- ファイルベースルーティングを使用
- ローダーでデータフェッチ
- アクションでフォーム処理
- エラーバウンダリーを各ルートに実装

### Cloudflare Workers統合

- `functions/`ディレクトリにAPIエンドポイント
- D1バインディングは`context.env.DB`でアクセス
- KVストレージは`context.env.KV`でアクセス

### データフロー

1. ユーザーアクション → React Router Action
2. Action → Cloudflare Workers Function
3. Function → D1データベース操作
4. レスポンス → ローダーで再取得 → UI更新

## データベース（Cloudflare D1）

### スキーマ

```sql
CREATE TABLE todos (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  title TEXT NOT NULL,
  completed BOOLEAN DEFAULT 0,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### マイグレーション

```bash
wrangler d1 migrations create todo-db <migration-name>
wrangler d1 migrations apply todo-db --local
```

## よく使うコマンド

### 開発

- `pnpm dev` - ローカル開発サーバー起動（Cloudflare Workers環境）
- `pnpm dev:remote` - リモートD1データベースを使用した開発

### ビルド

- `pnpm build` - プロダクションビルド
- `pnpm preview` - ビルドプレビュー

### テスト

- `pnpm test` - Vitestユニットテスト実行
- `pnpm test:watch` - テストウォッチモード
- `pnpm test:coverage` - カバレッジレポート生成
- `pnpm test:e2e` - Playwright E2Eテスト実行
- `pnpm test:e2e:ui` - Playwright UIモード

### リント・フォーマット

- `pnpm lint` - ESLint実行
- `pnpm format` - Prettier実行
- `pnpm typecheck` - TypeScript型チェック

### デプロイ

- `pnpm deploy` - Cloudflare Workersへデプロイ
- `pnpm deploy:preview` - プレビュー環境へデプロイ

## テスト戦略

### ユニットテスト (Vitest)

- `app/utils/`のユーティリティ関数を100%カバー
- カスタムフックは`@testing-library/react-hooks`でテスト
- モックは`vi.mock()`を使用

### E2Eテスト (Playwright)

- 重要なユーザーフローをカバー
  - Todo作成・編集・削除
  - 完了状態の切り替え
  - フィルタリング機能
- `tests/e2e/`ディレクトリに配置

## デプロイ

### 環境変数

```toml
# wrangler.toml
[vars]
ENVIRONMENT = "production"

[[d1_databases]]
binding = "DB"
database_name = "todo-db"
database_id = "your-database-id"
```

### デプロイ手順

1. `pnpm build` でビルド
2. `wrangler d1 migrations apply todo-db` でマイグレーション
3. `pnpm deploy` でデプロイ

### プレビューデプロイ

```bash
pnpm deploy:preview
```

## トラブルシューティング

### よくある問題

#### D1データベース接続エラー（no such table エラー）

- **解決方法**: `npm run db:init`を実行してローカルデータベースにマイグレーションを適用
- マイグレーションファイルは`drizzle/`ディレクトリに自動生成される
- 初回実行時やテーブル構造変更後は必ずマイグレーションを実行

#### D1データベース接続エラー（その他）

- `wrangler.toml`のdatabase_idが正しいか確認
- `wrangler login`で認証済みか確認

#### TypeScriptエラー

- `pnpm typecheck`で詳細確認
- `tsconfig.json`の設定を確認

#### Cloudflare Workersサイズ制限

- ビルドサイズが1MB以下か確認
- 不要な依存関係を削除
- Dynamic importsを活用

#### Playwrightテスト失敗

- `npx playwright install`でブラウザインストール
- `pnpm dev`でローカルサーバーが起動しているか確認

## 重要な注意事項

- **セキュリティ**: SQLインジェクション対策として必ずプリペアドステートメント使用
- **パフォーマンス**: D1クエリは必要最小限に、N+1問題に注意
- **エラーハンドリング**: 全てのAPIコールでtry-catchを実装
- **型安全性**: TypeScript strictモードを維持
- **テスト**: 新機能追加時は必ずテストも追加

## リソース

- [React Router V7 ドキュメント](https://reactrouter.com/)
- [Cloudflare Workers ドキュメント](https://developers.cloudflare.com/workers/)
- [Cloudflare D1 ドキュメント](https://developers.cloudflare.com/d1/)
- [Vitest ドキュメント](https://vitest.dev/)
- [Playwright ドキュメント](https://playwright.dev/)
