# RaiseChat アーキテクチャ設計

関連ドキュメント：[er_diagram.md](er_diagram.md) / [api_spec_overview.md](api_spec_overview.md)

---

## 1. システム構成

```mermaid
flowchart LR
    subgraph Client["ブラウザ"]
        SPA["React SPA<br/>(Vite + TanStack Query + stompjs)"]
    end

    subgraph Backend["Spring Boot アプリケーション"]
        REST["REST Controller<br/>/api/v1/**"]
        WS["STOMP Endpoint<br/>/ws"]
        SEC["Spring Security<br/>JWT Filter / STOMP Interceptor"]
        SVC["Service 層<br/>(権限チェック・業務ロジック)"]
        BROKER["Simple Broker<br/>/topic, /user/queue"]
        JOB["Scheduled Job<br/>(未完了アップロード・孤立ファイル削除)"]
    end

    DB[("PostgreSQL")]
    S3[("AWS S3<br/>(非公開バケット)")]
    LOG["標準出力<br/>JSON ログ"]

    SPA -- "HTTPS (REST, JWT)" --> SEC --> REST --> SVC
    SPA -- "WebSocket (STOMP, JWT)" --> SEC --> WS --> SVC
    SVC --> DB
    SVC -- "署名付き URL 発行 / HeadObject" --> S3
    SVC -- "イベント配信 (コミット後)" --> BROKER -- "push" --> SPA
    SPA -- "PUT / GET (署名付き URL)" --> S3
    JOB --> DB
    JOB --> S3
    Backend -. "Logback JSON + MDC" .-> LOG
```

### 構成要素

| 要素 | 役割 |
|---|---|
| React SPA | 画面。API 呼び出しは TanStack Query、リアルタイム受信は STOMP クライアント。 |
| Spring Boot | REST API、STOMP、認証・認可、S3 の署名付き URL 発行。1つのアプリケーションにまとめる。 |
| PostgreSQL | すべての業務データ。検索には `pg_trgm` 拡張を使う。 |
| AWS S3 | 添付ファイルとアバターの実体。バケットは非公開にし、読み書きは署名付き URL だけで行う。 |
| Simple Broker | Spring 内蔵のメモリ上の STOMP ブローカー。1台構成を前提にする。 |

### 環境

| 環境 | 構成 |
|---|---|
| ローカル開発 | `docker compose`（PostgreSQL 16、LocalStack の S3）＋ backend / frontend をそれぞれ起動 |
| CI | GitHub Actions。Testcontainers で PostgreSQL と LocalStack を起動。E2E は docker compose で全体を起動 |
| 本番（想定） | フロントは S3 + CloudFront などで静的配信、バックエンドはコンテナ1台、DB は RDS for PostgreSQL |

### スケールアウトについて

Simple Broker はアプリのメモリ上で動くため、バックエンドを2台以上にすると、別の台に接続しているユーザーにイベントが届きません。
課題の範囲では1台構成とし、台数を増やす場合は `enableStompBrokerRelay()` で RabbitMQ（STOMP プラグイン）に切り替えます。イベント配信は `SimpMessagingTemplate` を通すため、サービス層のコードは変わりません。

---

## 2. 認証設計（JWT）

| 項目 | 内容 |
|---|---|
| ログイン情報 | ユーザーID（`login_id`、英小文字・数字・`_`、3〜30文字）とパスワード。メール認証はしない。 |
| パスワード | BCrypt（strength 10）でハッシュ化。8文字以上。 |
| アクセストークン | JWT（HS256）、有効期限 15 分。`sub` = ユーザー内部 ID。フロントではメモリにだけ保持し、`Authorization: Bearer` で送る。 |
| リフレッシュトークン | ランダムな 256bit 値、有効期限 14 日。`HttpOnly; Secure; SameSite=Strict` の Cookie（パス `/api/v1/auth`）に入れる。DB には SHA-256 ハッシュだけ保存する。 |
| ローテーション | リフレッシュのたびに新しいトークンを発行し、古いものは無効化する。無効化済みのトークンが使われたら、そのユーザーの全リフレッシュトークンを無効化する（盗用対策）。 |
| ログアウト | リフレッシュトークンを無効化し、Cookie を削除する。 |

### 起動時・再読み込み時の流れ

1. SPA の起動時に `POST /api/v1/auth/refresh` を呼ぶ（Cookie が自動で送られる）。
2. 成功すればアクセストークンを受け取り、ログイン状態にする。失敗すればログイン画面へ。
3. API が `401` を返したら、1回だけリフレッシュして元のリクエストをやり直す。

---

## 3. 権限モデル

| 操作 | ワークスペースのオーナー | メンバー |
|---|---|---|
| ワークスペースの編集・削除 | ○ | × |
| メンバーの招待・キック | ○ | × |
| チャンネルの作成・編集・削除 | ○ | × |
| パブリックチャンネルへの参加・退出 | ○ | ○ |
| プライベートチャンネルへの招待 | ○ | そのチャンネルのメンバーなら ○ |
| プライベートチャンネルからのメンバー削除 | ○ | × |
| DM の作成 | ○ | ○（同じワークスペースのメンバー同士） |
| メッセージの投稿 | 所属チャンネルのみ | 所属チャンネルのみ |
| メッセージの編集 | 自分のメッセージのみ | 自分のメッセージのみ |
| メッセージの削除 | 自分のもの＋ワークスペース内の全メッセージ | 自分のメッセージのみ |

- ワークスペースを作るとオーナーになり、`#general` チャンネルが自動で作られる。`#general` は削除できず、全メンバーが自動で参加する。
- オーナーは各ワークスペースに1人。オーナーはワークスペースから退出できない（ワークスペースを削除する）。
- 権限チェックはすべてサービス層で行う。存在を知られたくないリソース（参加していないプライベートチャンネルなど）には `403` ではなく `404` を返す。

---

## 4. WebSocket 通信設計

### 4.1 基本方針

- **書き込みは REST、受信は WebSocket。** メッセージの投稿・編集・削除・リアクションは REST API で行い、結果を WebSocket で全員に配信する。
  - 理由：入力チェック、エラー応答、テストが REST の方がシンプルで、投稿者は HTTP レスポンスで成功・失敗をすぐ知ることができるため。
  - 例外：入力中表示（typing）は保存しないため、STOMP の `SEND` で送る。
- 配信は DB のコミット後に行う（`@TransactionalEventListener(phase = AFTER_COMMIT)`）。ロールバックしたデータが配信されることはない。
- STOMP の宛先一覧は [api_spec_overview.md](api_spec_overview.md#3-websocket-stomp) を参照。

### 4.2 接続と認証

```mermaid
sequenceDiagram
    autonumber
    participant C as SPA (stompjs)
    participant I as StompAuthInterceptor
    participant S as Spring STOMP
    participant B as Simple Broker

    C->>S: WebSocket ハンドシェイク (/ws)
    C->>I: CONNECT (header: Authorization: Bearer <JWT>)
    I->>I: JWT を検証し Principal(userId) を設定
    alt JWT が無効
        I-->>C: ERROR フレーム → 切断
    else JWT が有効
        I-->>C: CONNECTED
    end
    C->>I: SUBSCRIBE /topic/channels/{channelId}
    I->>I: channel_members にいるか確認
    alt メンバーでない
        I-->>C: ERROR フレーム（購読拒否）
    else メンバー
        I->>B: 購読を登録
    end
    C->>B: SUBSCRIBE /user/queue/events（本人宛て。認可は不要）
```

- ブラウザの WebSocket API はヘッダーを付けられないため、JWT は HTTP ヘッダーではなく STOMP の `CONNECT` フレームのヘッダーで送る。
- `SUBSCRIBE` のたびに `StompAuthInterceptor` が購読してよいかを確認する。
  - `/topic/channels/{id}`、`/topic/channels/{id}/typing`：そのチャンネルのメンバーであること
  - `/topic/workspaces/{id}`：そのワークスペースのメンバーであること
- ハートビートは送受信とも 10 秒。
- アクセストークンの期限が切れても、接続済みの WebSocket はそのまま使える。再接続のときは新しいトークンで `CONNECT` する。

### 4.3 メッセージ投稿の流れ

```mermaid
sequenceDiagram
    autonumber
    participant A as 投稿者 SPA
    participant API as MessageController
    participant SVC as MessageService
    participant DB as PostgreSQL
    participant L as EventListener (AFTER_COMMIT)
    participant B as Simple Broker
    participant O as 他のメンバー SPA

    A->>API: POST /api/v1/channels/{id}/messages<br/>{content, fileIds, clientMessageId}
    API->>SVC: 投稿処理
    SVC->>DB: メンバーか確認
    SVC->>DB: messages INSERT
    SVC->>DB: files を message に紐づけ
    SVC->>DB: メンションを解析し message_mentions / notifications INSERT
    SVC->>DB: 投稿者の last_read_message_id を更新
    SVC-->>API: MessageResponse
    API-->>A: 201 Created
    Note over DB,L: コミット
    L->>B: /topic/channels/{id} へ MESSAGE_CREATED
    L->>B: 各メンバーの /user/queue/events へ CHANNEL_ACTIVITY
    L->>B: メンションされた人の /user/queue/events へ MENTIONED
    B-->>O: MESSAGE_CREATED（チャンネルを開いている人）
    B-->>O: CHANNEL_ACTIVITY（未読バッジ更新用）
    B-->>A: MESSAGE_CREATED（clientMessageId で重複表示を防ぐ）
```

- `clientMessageId`（クライアントで作る UUID）を使い、次の2つを防ぐ。
  - 同じ投稿の二重登録：同じ `(user_id, client_message_id)` の投稿は既存のメッセージを返す。
  - 投稿者の画面での二重表示：先に楽観的に表示し、受信したイベントの `clientMessageId` が一致したら置き換える。
- 編集・削除・リアクション・スレッド返信も同じ流れで、イベントの種類だけが変わる。

### 4.4 購読の使い分け

| 購読先 | いつ購読するか | 何が届くか |
|---|---|---|
| `/user/queue/events` | ログイン中は常に | 自分宛てのイベント：未読の更新、メンション、招待、キック、チャンネルへの追加・削除、既読の同期（複数タブ） |
| `/topic/workspaces/{id}` | ワークスペースを開いている間 | パブリックチャンネルの作成・削除・更新、メンバーの参加・退出、プロフィール変更 |
| `/topic/channels/{id}` | そのチャンネルを開いている間 | メッセージ本文のイベント（作成・編集・削除・リアクション・スレッド返信） |
| `/topic/channels/{id}/typing` | そのチャンネルを開いている間 | 入力中表示 |

- 開いていないチャンネルは購読しない。未読バッジは `/user/queue/events` の `CHANNEL_ACTIVITY`（チャンネル ID とメッセージ ID だけの軽いイベント）で更新する。
- チャンネルを切り替えるときは、前のチャンネルの購読を解除してから新しいチャンネルを購読する。

### 4.5 未読・既読の流れ

1. ワークスペースを開いたとき、`GET /api/v1/workspaces/{id}/channels` で、参加中チャンネルごとの `unreadCount` と `mentionCount` を取得する。
2. `CHANNEL_ACTIVITY` を受け取ったら、開いていないチャンネルの `unreadCount` を +1 する（自分の投稿は除く）。
3. チャンネルを開いて最新のメッセージが表示されたら、`PUT /api/v1/channels/{id}/read` に `lastReadMessageId` を送る（連続呼び出しを避けるため 1 秒デバウンス）。
4. サーバーは `channel_members.last_read_message_id` を更新し（値が大きくなる場合だけ）、同じユーザーの他のタブへ `READ_STATE_UPDATED` を送る。

未読数の計算方法は [er_diagram.md の未読管理](er_diagram.md#4-未読管理の設計) を参照。

### 4.6 再接続と取りこぼし対策

- stompjs の自動再接続（5 秒間隔）を使う。
- 再接続したら、次の2つを行う。
  1. 開いているチャンネルについて、手元の最新メッセージ ID より後のメッセージを `GET /api/v1/channels/{id}/messages?after={id}` で取り直す。
  2. チャンネル一覧（未読数）を取り直す。
- WebSocket のイベントは「届かないことがある」前提にし、正しいデータは常に REST で取り直せるようにする。

### 4.7 キック・チャンネルからの削除

- ユーザーがワークスペースからキックされた、またはプライベートチャンネルから外されたときは、そのユーザーに `KICKED_FROM_WORKSPACE` / `REMOVED_FROM_CHANNEL` を送り、続けてサーバー側でそのユーザーの WebSocket セッションを閉じる。
- 購読の認可は `SUBSCRIBE` のときにしか確認されないため、セッションを閉じて再接続させることで、権限の無くなった購読を確実に消す。
- セッションの管理には、`WebSocketHandlerDecorator` でユーザー ID ごとのセッション一覧を持つ。

---

## 5. S3 アップロード設計

### 5.1 方針

- **ファイルはバックエンドを通さず、ブラウザから S3 へ直接アップロードする**（署名付き URL）。動画のような大きなファイルでも、アプリのメモリと帯域を使わないため。
- バケットは非公開（Block Public Access 有効）。表示・ダウンロードも署名付き URL で行う。
- 本番では IAM ロールで S3 にアクセスし、アクセスキーをアプリに持たせない。ローカル・CI では LocalStack を使う。

### 5.2 制限

| 種類 | 許可する Content-Type | 最大サイズ |
|---|---|---|
| 画像 | `image/png`, `image/jpeg`, `image/gif`, `image/webp` | 10 MB |
| 動画 | `video/mp4`, `video/webm`, `video/quicktime` | 100 MB |
| アバター | `image/png`, `image/jpeg`, `image/webp` | 5 MB |

- 1メッセージあたりの添付は最大 10 件。
- SVG は XSS の危険があるため許可しない。

### 5.3 アップロードの流れ

```mermaid
sequenceDiagram
    autonumber
    participant C as SPA
    participant API as FileController
    participant DB as PostgreSQL
    participant S3 as AWS S3

    C->>API: POST /api/v1/files/upload-url<br/>{purpose, workspaceId, channelId, fileName, contentType, size}
    API->>API: 種類・サイズ・チャンネルのメンバーかを確認
    API->>DB: files INSERT (status = PENDING)
    API->>S3: PUT 用の署名付き URL を作成（有効 5 分、Content-Type と Content-Length を固定）
    API-->>C: {fileId, uploadUrl, expiresAt}
    C->>S3: PUT uploadUrl（ファイル本体）
    S3-->>C: 200 OK
    C->>API: POST /api/v1/files/{fileId}/complete
    API->>S3: HeadObject（実在・サイズ・Content-Type を確認）
    API->>DB: files UPDATE (status = UPLOADED)
    API-->>C: FileResponse
    C->>API: POST /api/v1/channels/{id}/messages {content, fileIds: [fileId]}
    API->>DB: files.message_id を設定（本人の UPLOADED のファイルだけ許可）
```

- S3 のオブジェクトキー：`{purpose}/{workspaceId}/{yyyy}/{MM}/{UUID}`（アバターは `avatars/{userId}/{UUID}`）。
  元のファイル名はキーに入れず、`files.original_name` に保存し、ダウンロード時に `Content-Disposition` で返す。
- 画像の幅・高さは、アップロード前にブラウザで読み取って送る（レイアウトのずれを防ぐため）。

### 5.4 表示・ダウンロード

- メッセージ取得 API のレスポンスに、添付ファイルごとの GET 用署名付き URL（有効 15 分）を入れる。
- 期限が切れたら `GET /api/v1/files/{fileId}/download-url` で取り直す。
- アバターも同じ方法で、ユーザー情報のレスポンスに `avatarUrl` を入れる。

### 5.5 不要ファイルの削除

| 対象 | 削除方法 |
|---|---|
| `PENDING` のまま 24 時間経ったファイル | 定期ジョブ（1時間ごと）で S3 と DB から削除 |
| `UPLOADED` だがメッセージに紐づかないまま 24 時間経った添付ファイル | 同上 |
| メッセージ・チャンネル・ワークスペースの削除で紐づきが外れたファイル | `files.message_id` は `ON DELETE SET NULL` なので、上のジョブで削除される |
| 変更前のアバター | アバター変更時に古いファイルを削除 |

### 5.6 バケット設定

- CORS：フロントのオリジンからの `PUT` と `GET` を許可。`Content-Type` ヘッダーを許可。
- サーバー側暗号化：SSE-S3。
- ライフサイクルルール：未完了のマルチパートアップロードを 1 日で削除。

---

## 6. メッセージ機能の設計メモ

| 機能 | 設計 |
|---|---|
| Markdown | 本文は Markdown のまま保存し、フロントで表示する（`react-markdown` + `remark-gfm` + `rehype-sanitize`）。生の HTML は表示しない。本文は最大 4,000 文字。 |
| メンション | 本文中の `@login_id` をサーバーで解析し、そのワークスペースのメンバーなら `message_mentions` と `notifications` に登録する。チャンネルのメンバーでなくても通知は作るが、本文は見えない。 |
| スレッド | `messages.parent_id` で親メッセージを指す。返信の返信は作らない（1階層のみ）。返信はチャンネルの未読数に数えない。親の `reply_count` と `last_reply_at` を更新する。 |
| 編集 | 本文だけ編集できる。`edited_at` を記録し、画面に「(編集済み)」と表示する。メンションは再解析し、新しく増えた人にだけ通知する。 |
| 削除 | 論理削除（`deleted_at` を設定し本文を空にする）。スレッドの返信がある親は「このメッセージは削除されました」と表示する。添付ファイルは紐づきを外し、定期ジョブで削除する。 |
| リアクション | Unicode 絵文字（フロントの絵文字ピッカーで選ぶ）。同じ人が同じ絵文字を付けられるのは1回。 |
| 検索 | `pg_trgm` の GIN インデックスを使った部分一致検索。日本語でも単語の区切りに関係なく検索できる。検索対象は自分が参加しているチャンネルと DM だけ。 |
| ページング | メッセージ ID を使ったカーソル方式（`before` / `after`）。1回 50 件。 |

---

## 7. ログ設計

### 7.1 出力形式

Logback + `logstash-logback-encoder` で、1行1件の JSON を標準出力に出します。

```json
{
  "@timestamp": "2026-11-29T03:00:00.123Z",
  "level": "INFO",
  "logger_name": "com.raisechat.message.service.MessageService",
  "thread_name": "http-nio-8080-exec-3",
  "message": "message created",
  "requestId": "6f1c2a9e-3d0b-4b8e-9a51-0c7d2f4e8b11",
  "userId": "42",
  "channelId": 7,
  "messageId": 1024,
  "app": "raisechat-backend",
  "env": "local"
}
```

- 業務の値（`channelId` など）は `StructuredArguments.kv()` で JSON のフィールドとして出す。文字列に埋め込まない。
- `local` プロファイルでも JSON で出す。読みやすさが必要なときだけ、`LOG_FORMAT=plain` で通常のテキスト形式に切り替えられるようにする。

### 7.2 MDC

| キー | 設定する場所 | 値 |
|---|---|---|
| `requestId` | `RequestIdFilter`（Spring Security より前に動くサーブレットフィルター） | `X-Request-Id` ヘッダー。無ければ UUID を生成。レスポンスヘッダー `X-Request-Id` にも返す。 |
| `userId` | `MdcUserIdFilter`（JWT 認証フィルターの後） | 認証済みユーザーの内部 ID |
| `requestId`, `userId`, `stompCommand`, `destination` | `StompMdcInterceptor`（STOMP の `preSend` で設定、`afterSendCompletion` でクリア） | 受信フレームごとに新しい `requestId` を生成 |
| `jobName` | 定期ジョブの開始時 | ジョブ名 |

- フィルターの `finally` で必ず `MDC.clear()` する（スレッドの使い回しで値が残らないように）。
- `@Async` やイベントリスナーで別スレッドに移るときは、`TaskDecorator` で MDC を引き継ぐ。
- フロントは API 呼び出しごとに `X-Request-Id` を付ける。エラー画面にこの ID を表示し、問い合わせ時にログを探せるようにする。

### 7.3 出さないもの

パスワード、JWT、リフレッシュトークン、署名付き URL、メッセージ本文（個人情報を含むため。障害調査にはメッセージ ID を使う）。

### 7.4 アクセスログ

`RequestIdFilter` で、リクエストごとに1行の INFO ログ（`method`、`path`、`status`、`durationMs`）を出す。`/actuator/health` は出さない。

---

## 8. テスト・CI 構成

```mermaid
flowchart LR
    PR["Pull Request"] --> BE["backend<br/>./gradlew check<br/>(単体 + 結合 / Testcontainers)"]
    PR --> FE["frontend<br/>lint + typecheck + vitest"]
    BE --> E2E["e2e<br/>docker compose up + Playwright"]
    FE --> E2E
```

- CI では負荷テストを**実行しない**（`perf/` は CI の対象外）。負荷テストは全機能完成時に1回だけ手動で行う。
- 結合テストでは、REST API（MockMvc）、DB（Testcontainers の PostgreSQL）、S3（Testcontainers の LocalStack）、STOMP（`WebSocketStompClient` で実際に接続）を確認する。
- E2E の主なシナリオ：サインアップ → ワークスペース作成 → 招待 → 2つのブラウザでリアルタイムにやり取り → スレッド返信 → リアクション → 画像添付 → 未読バッジ → 検索。
