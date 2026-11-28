# CLAUDE.md — RaiseChat 開発規約

このファイルは、RaiseChat リポジトリで作業する開発者と AI エージェント（Claude Code）が必ず守るルールです。
**「厳守事項」は例外なく守ってください。** 迷ったときは、作業を止めて開発者に確認してください。

---

## 1. プロジェクト概要

RaiseChat は Slack 風のチャットアプリケーションです（特級編課題）。

| 区分 | 技術 |
|---|---|
| フロントエンド | React + TypeScript + Vite + Tailwind CSS + shadcn/ui |
| バックエンド | Java 21 + Spring Boot 3 + Gradle (Kotlin DSL) + Spring Data JPA + Spring WebSocket (STOMP) |
| データベース | PostgreSQL 16（マイグレーションは Flyway） |
| 認証 | JWT（ユーザーID + パスワード。メール認証はしない） |
| ストレージ | AWS S3（画像・動画の添付、アバター）。ローカルでは LocalStack を使う |
| API 仕様書 | Swagger（springdoc-openapi） |
| ログ | Logback + logstash-logback-encoder による JSON 構造化ログ + MDC |

### 機能スコープ

- 認証・プロフィール（アバター、表示名、ステータス）
- ワークスペースの作成・管理（オーナー権限：招待、キック、チャンネルの追加・削除）
- チャンネル（パブリック / 招待制のプライベート）と DM
- リアルタイムチャット、編集・削除、スレッド返信、Markdown、絵文字リアクション、メンション（`@ユーザーID`）、メッセージ検索
- 画像・動画ファイルの添付
- 未読メッセージ通知・メンション通知
- **対象外**：ボイスチャンネル、メール認証、メール通知、カスタム絵文字

### 設計ドキュメント

実装の前に、必ず関係するドキュメントを読んでください。設計を変えたときは、同じ PR でドキュメントも更新します。

- [docs/architecture.md](docs/architecture.md) — システム構成、WebSocket 通信フロー、S3 アップロード設計、ログ設計
- [docs/er_diagram.md](docs/er_diagram.md) — ER 図とテーブル定義（チャンネルと DM の統合、未読管理）
- [docs/api_spec_overview.md](docs/api_spec_overview.md) — REST API と WebSocket エンドポイントの一覧

---

## 2. 厳守事項

### 2.1 Git 運用

1. **作業は必ずトピックブランチで行う。** `main` に直接コミットしない。
   | 種別 | ブランチ名 | 例 |
   |---|---|---|
   | ドキュメント | `docs/<内容>` | `docs/initial-design` |
   | 機能追加 | `feature/<内容>` | `feature/auth-jwt` |
   | 不具合修正 | `fix/<内容>` | `fix/unread-count` |
   | 雑務・設定 | `chore/<内容>` | `chore/ci-cache` |
2. **AI エージェントの作業は「コミット → プッシュ → PR 作成」まで。**
3. **`main` へのマージは開発者が手動で行う。** AI エージェントは次の操作を絶対に行わない。
   - `gh pr merge`、GitHub 上でのマージ、auto-merge の有効化
   - `main` への直接 push、`main` への force push
   - ブランチ保護設定の変更
4. コミットメッセージは Conventional Commits に従う（例：`feat(message): スレッド返信APIを追加`）。
   型は `feat` / `fix` / `docs` / `test` / `refactor` / `chore` / `ci` / `perf` を使う。
5. 1つの PR は1つの機能（または1つのまとまった変更）にする。PR 本文には「概要 / 変更内容 / テスト結果 / 関連ドキュメント」を書く。
6. 秘密情報（`.env`、AWS キー、JWT 秘密鍵など）はコミットしない。`.env.example` だけをコミットする。

### 2.2 テスト駆動

1. **機能を実装するたびに、単体テストと結合テストを書いて実行する。** すべて成功するまで PR を作らない。
2. テストが失敗したときは、テストを消したり `@Disabled` / `skip` にしたりして通さない。原因を直す。
3. CI（GitHub Actions）では、PR ごとに次を自動実行する。
   - バックエンド：単体テスト・結合テスト（`./gradlew check`）
   - フロントエンド：lint・型チェック・単体テスト（`npm run lint && npm run typecheck && npm run test`）
   - E2E テスト（Playwright。docker compose でアプリ全体を起動して実行）

| 層 | 種類 | ツール | 置き場所 |
|---|---|---|---|
| バックエンド | 単体 | JUnit 5 + Mockito + AssertJ | `backend/src/test/java/**/*Test.java` |
| バックエンド | 結合 | Spring Boot Test + Testcontainers（PostgreSQL / LocalStack）+ MockMvc + STOMP クライアント | `backend/src/test/java/**/*IT.java` |
| フロントエンド | 単体・コンポーネント | Vitest + React Testing Library + MSW | `frontend/src/**/*.test.ts(x)` |
| 全体 | E2E | Playwright | `e2e/tests/**/*.spec.ts` |

- 結合テストでは H2 などの代替 DB を使わず、Testcontainers で本物の PostgreSQL を使う。
- 権限チェック（オーナー限定 API、プライベートチャンネル、他人のメッセージ編集など）は、**許可されるケースと拒否されるケースの両方**をテストする。

### 2.3 パフォーマンステスト（負荷テスト）の制限

1. 負荷テストは、トークン消費とマシン負荷が大きいため、**全機能が完成したときに1回だけ手動で実行する。**
2. **CI に負荷テストを入れてはいけない。** `workflow_dispatch` や `schedule` での実行も含めて禁止。
3. AI エージェントは、開発者から明示的に指示されない限り負荷テストを実行しない。
4. シナリオは `perf/`（k6）に置く。結果は `docs/performance_report.md` に記録する。

### 2.4 ログ設計

1. Datadog などの有償ツールは使わない。
2. Logback + logstash-logback-encoder で **JSON 形式の構造化ログ**を出す。
3. MDC に次の値を必ず入れる。
   - `requestId`：リクエストの `X-Request-Id` ヘッダーの値。無ければ UUID を生成する。レスポンスヘッダーにも返す。
   - `userId`：認証済みならユーザーの内部 ID。未認証なら入れない。
4. WebSocket（STOMP）のメッセージ処理でも、`ChannelInterceptor` で MDC を設定し、処理後に必ずクリアする。
5. パスワード、JWT、リフレッシュトークン、署名付き URL はログに出さない。
6. レベルの目安：`ERROR` = 対応が必要な障害 / `WARN` = 想定内の異常（認証失敗、権限エラー） / `INFO` = 業務イベント（ログイン、ワークスペース作成など） / `DEBUG` = 開発用。

---

## 3. リポジトリ構成

```
RaiseChat/
├── CLAUDE.md
├── docs/                    # 設計ドキュメント
├── backend/                 # Spring Boot（Gradle）
├── frontend/                # React + Vite
├── e2e/                     # Playwright の E2E テスト
├── perf/                    # k6 の負荷テスト（手動実行のみ）
├── docker-compose.yml       # PostgreSQL, LocalStack(S3), backend, frontend
└── .github/workflows/ci.yml # 単体・結合・E2E のみ（負荷テストは入れない）
```

### バックエンドのパッケージ構成（機能単位）

```
com.raisechat
├── auth           # サインアップ、ログイン、JWT、リフレッシュトークン
├── user           # プロフィール
├── workspace      # ワークスペース、メンバー、招待
├── channel        # チャンネル、DM、チャンネルメンバー、既読
├── message        # メッセージ、スレッド、リアクション、メンション、検索
├── file           # S3 署名付き URL、添付ファイル
├── notification   # 通知、WebSocket 配信
├── realtime       # STOMP 設定、認証・購読認可のインターセプター
└── common         # 例外、エラーレスポンス、ログ(MDC)、設定
```

各機能パッケージの中は `controller` / `service` / `repository` / `domain` / `dto` に分けます。

### フロントエンドの構成

```
frontend/src
├── app/          # ルーティング、Provider
├── features/     # auth, workspace, channel, message, file, notification ごとの UI とフック
├── components/   # 共通 UI（shadcn/ui は components/ui）
├── lib/          # API クライアント、STOMP クライアント、ユーティリティ
└── types/        # API の型
```

---

## 4. コーディング規約

### 共通

- 識別子は英語、コメントとドキュメントは日本語でよい。
- 日時は DB では `timestamptz`、API では ISO 8601（UTC、例 `2026-11-29T03:00:00Z`）で扱う。

### バックエンド

- コントローラーは薄くし、業務ロジックと権限チェックはサービス層に書く。
- エンティティを API レスポンスに直接使わない。DTO（`record`）に変換する。
- DB スキーマは Flyway（`backend/src/main/resources/db/migration/V{番号}__{内容}.sql`）だけで変更する。`spring.jpa.hibernate.ddl-auto` は `validate`。
- 一度マージされたマイグレーションファイルは編集しない。新しいファイルを追加する。
- エラーは RFC 9457（`ProblemDetail`）形式で返し、`code` プロパティに機械判定用のコード（例 `CHANNEL_NOT_FOUND`）を入れる。
- N+1 クエリを避ける（`@EntityGraph` / fetch join / 一括取得）。
- WebSocket へのイベント配信は、DB のトランザクションがコミットされた後に行う（`@TransactionalEventListener(phase = AFTER_COMMIT)`）。
- コントローラーには springdoc のアノテーション（`@Operation`、`@ApiResponse`）を付け、Swagger UI で確認できるようにする。

### フロントエンド

- TypeScript は `strict: true`。`any` は使わない。
- サーバーの状態は TanStack Query、画面だけの状態は Zustand で管理する。
- WebSocket は `@stomp/stompjs` を使い、接続は `lib/realtime` の1か所で管理する。
- Markdown は `react-markdown` + `remark-gfm` + `rehype-sanitize` で表示し、生の HTML は表示しない。
- フォームは `react-hook-form` + `zod` で検証する。

---

## 5. よく使うコマンド

```bash
# 依存サービス（PostgreSQL, LocalStack）の起動
docker compose up -d postgres localstack

# バックエンド
cd backend
./gradlew bootRun          # 起動（http://localhost:8080, Swagger: /swagger-ui.html）
./gradlew test             # 単体テスト
./gradlew integrationTest  # 結合テスト（Testcontainers。Docker が必要）
./gradlew check            # 全テスト + 静的解析

# フロントエンド
cd frontend
npm run dev                # 起動（http://localhost:5173）
npm run lint
npm run typecheck
npm run test

# E2E
docker compose up -d --build
cd e2e && npx playwright test

# 負荷テスト（全機能完成時に1回だけ、開発者の指示で手動実行）
k6 run perf/scenarios/chat.js
```

---

## 6. 完了の定義（Definition of Done）

1 つの機能は、次をすべて満たしたときに完了とします。

- [ ] トピックブランチで作業している
- [ ] 単体テストと結合テストを追加し、ローカルで全テストが成功した
- [ ] 画面に関わる変更なら、E2E テストを追加・更新した
- [ ] 新しい API は Swagger に表示され、`docs/api_spec_overview.md` を更新した
- [ ] DB の変更は Flyway マイグレーションで行い、`docs/er_diagram.md` を更新した
- [ ] ログに秘密情報が出ていない
- [ ] コミット・プッシュし、PR を作成した（**マージはしない**）
