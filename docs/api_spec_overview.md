# RaiseChat API 仕様概要

関連ドキュメント：[architecture.md](architecture.md) / [er_diagram.md](er_diagram.md)

このドキュメントはエンドポイントの一覧です。リクエスト・レスポンスの詳しい項目は、実装後に Swagger UI で確認します。

| 項目 | 値 |
|---|---|
| ベース URL | `http://localhost:8080/api/v1` |
| Swagger UI | `http://localhost:8080/swagger-ui.html` |
| OpenAPI JSON | `http://localhost:8080/v3/api-docs` |
| ヘルスチェック | `GET /actuator/health` |
| WebSocket | `ws://localhost:8080/ws`（STOMP） |

---

## 1. 共通仕様

### 1.1 認証

- 🔓 の付いた API 以外は、`Authorization: Bearer <アクセストークン>` が必要。
- リフレッシュトークンは Cookie（`refresh_token`、`HttpOnly`）で送受信する。

### 1.2 リクエスト ID

- リクエストに `X-Request-Id` ヘッダーを付けられる（無ければサーバーが作る）。
- レスポンスには必ず `X-Request-Id` が付く。ログの `requestId` と同じ値。

### 1.3 エラーレスポンス（RFC 9457 Problem Details）

```json
{
  "type": "about:blank",
  "title": "Forbidden",
  "status": 403,
  "detail": "ワークスペースのオーナーだけが実行できます",
  "instance": "/api/v1/workspaces/3/channels",
  "code": "WORKSPACE_OWNER_REQUIRED",
  "requestId": "6f1c2a9e-3d0b-4b8e-9a51-0c7d2f4e8b11",
  "errors": [
    { "field": "name", "message": "1〜80文字で入力してください" }
  ]
}
```

| ステータス | 使う場面 |
|---|---|
| 400 | 入力チェックのエラー（`errors` に項目ごとの内容） |
| 401 | トークンが無い・無効・期限切れ |
| 403 | 権限が無い（オーナー限定の操作など） |
| 404 | 存在しない、または見る権限が無い（参加していないプライベートチャンネルなど） |
| 409 | 重複（ログイン ID、チャンネル名、招待の重複など） |
| 413 | ファイルサイズの上限を超えた |
| 429 | リクエストが多すぎる（ログイン・サインアップ） |

### 1.4 ページング

| 対象 | 方式 | パラメータ |
|---|---|---|
| メッセージ、スレッド返信、通知 | カーソル方式（ID） | `before` / `after`（メッセージ ID）、`limit`（初期値 50、最大 100） |
| メンバー一覧、検索結果、チャンネル一覧（参加用） | ページ番号方式 | `page`（0 始まり）、`size`（初期値 20、最大 100） |

カーソル方式のレスポンスは `{ "items": [...], "hasMore": true }` の形にする。

---

## 2. REST API

凡例：🔓 = 認証不要、👑 = ワークスペースのオーナーだけ

### 2.1 認証 `auth`

| メソッド | パス | 説明 | 主なリクエスト | 主なレスポンス |
|---|---|---|---|---|
| POST | `/auth/signup` 🔓 | ユーザー登録。登録後そのままログイン状態にする | `loginId`, `password`, `displayName` | `201` `accessToken`, `user` ＋ Cookie |
| POST | `/auth/login` 🔓 | ログイン | `loginId`, `password` | `200` `accessToken`, `user` ＋ Cookie |
| POST | `/auth/refresh` 🔓 | アクセストークンの再発行（リフレッシュトークンもローテーション） | Cookie | `200` `accessToken` ＋ 新しい Cookie |
| POST | `/auth/logout` | ログアウト（リフレッシュトークンを無効化） | Cookie | `204` |

- ログインとサインアップには、IP ごとの回数制限（1分あたり 10 回）を付ける。
- ログイン失敗時は、ID とパスワードのどちらが違うかを区別しないメッセージを返す。

### 2.2 ユーザー・プロフィール `users`

| メソッド | パス | 説明 | 主なリクエスト |
|---|---|---|---|
| GET | `/users/me` | 自分のプロフィール | |
| PATCH | `/users/me` | プロフィールの更新 | `displayName`, `statusEmoji`, `statusText` |
| PUT | `/users/me/password` | パスワードの変更（他の端末のリフレッシュトークンはすべて無効化） | `currentPassword`, `newPassword` |
| PUT | `/users/me/avatar` | アバターの設定（先に [2.8](#28-ファイル-files) で `purpose=AVATAR` のファイルをアップロードしておく） | `fileId` |
| DELETE | `/users/me/avatar` | アバターの削除 | |
| GET | `/users/{userId}` | ユーザーのプロフィール（同じワークスペースに所属している人のみ） | |

ユーザー情報のレスポンス例：

```json
{
  "id": 42,
  "loginId": "taro_y",
  "displayName": "山田 太郎",
  "avatarUrl": "https://raisechat-files.s3.ap-northeast-1.amazonaws.com/avatars/42/...?X-Amz-Signature=...",
  "statusEmoji": "🏠",
  "statusText": "リモート勤務"
}
```

### 2.3 ワークスペース `workspaces`

| メソッド | パス | 説明 | 主なリクエスト |
|---|---|---|---|
| GET | `/workspaces` | 自分が所属しているワークスペースの一覧 | |
| POST | `/workspaces` | ワークスペースの作成（作成者がオーナーになり、`#general` が作られる） | `name` |
| GET | `/workspaces/{workspaceId}` | ワークスペースの詳細 | |
| PATCH | `/workspaces/{workspaceId}` 👑 | ワークスペースの更新 | `name` |
| DELETE | `/workspaces/{workspaceId}` 👑 | ワークスペースの削除（チャンネル・メッセージもすべて削除） | |

### 2.4 ワークスペースのメンバー・招待

| メソッド | パス | 説明 | 主なリクエスト |
|---|---|---|---|
| GET | `/workspaces/{workspaceId}/members` | メンバー一覧（メンション候補の検索にも使う） | `q`（ログイン ID・表示名の前方一致）, `page`, `size` |
| DELETE | `/workspaces/{workspaceId}/members/{userId}` 👑 | メンバーのキック（オーナー自身はキック不可） | |
| DELETE | `/workspaces/{workspaceId}/members/me` | ワークスペースからの退出（オーナーは不可） | |
| GET | `/workspaces/{workspaceId}/invitations` 👑 | 送った招待の一覧（`PENDING` のみ） | |
| POST | `/workspaces/{workspaceId}/invitations` 👑 | 招待の送信（ログイン ID を指定） | `loginId` |
| DELETE | `/workspaces/{workspaceId}/invitations/{invitationId}` 👑 | 招待の取り消し | |
| GET | `/invitations` | 自分が受け取った招待の一覧（`PENDING` のみ） | |
| POST | `/invitations/{invitationId}/accept` | 招待の承認（メンバーになり、`#general` に参加） | |
| POST | `/invitations/{invitationId}/decline` | 招待の辞退 | |

### 2.5 チャンネル `channels`

| メソッド | パス | 説明 | 主なリクエスト |
|---|---|---|---|
| GET | `/workspaces/{workspaceId}/channels` | 自分が参加しているチャンネルと DM の一覧（未読数・メンション数付き） | |
| GET | `/workspaces/{workspaceId}/channels/browse` | 参加できるパブリックチャンネルの一覧 | `q`, `page`, `size` |
| POST | `/workspaces/{workspaceId}/channels` 👑 | チャンネルの作成 | `name`, `type`（`PUBLIC` / `PRIVATE`）, `topic`, `memberIds`（PRIVATE の初期メンバー） |
| GET | `/channels/{channelId}` | チャンネルの詳細 | |
| PATCH | `/channels/{channelId}` 👑 | チャンネルの更新（DM は不可） | `name`, `topic` |
| DELETE | `/channels/{channelId}` 👑 | チャンネルの削除（`#general` と DM は不可） | |
| POST | `/channels/{channelId}/join` | パブリックチャンネルに参加 | |
| POST | `/channels/{channelId}/leave` | チャンネルから退出（`#general` と DM は不可） | |
| GET | `/channels/{channelId}/members` | チャンネルのメンバー一覧 | `page`, `size` |
| POST | `/channels/{channelId}/members` | プライベートチャンネルへの招待（オーナー、またはそのチャンネルのメンバー） | `userIds` |
| DELETE | `/channels/{channelId}/members/{userId}` 👑 | プライベートチャンネルからメンバーを外す | |
| PUT | `/channels/{channelId}/read` | 既読位置の更新（値が大きくなる場合だけ更新） | `lastReadMessageId` |

チャンネル一覧のレスポンス例：

```json
[
  {
    "id": 7,
    "type": "PUBLIC",
    "name": "general",
    "isDefault": true,
    "lastMessageAt": "2026-11-29T03:00:00Z",
    "lastReadMessageId": 120,
    "unreadCount": 3,
    "mentionCount": 1
  },
  {
    "id": 15,
    "type": "DM",
    "name": null,
    "dmMembers": [{ "id": 51, "displayName": "佐藤 花子", "avatarUrl": "..." }],
    "lastMessageAt": "2026-11-29T02:41:10Z",
    "lastReadMessageId": 98,
    "unreadCount": 0,
    "mentionCount": 0
  }
]
```

### 2.6 DM

| メソッド | パス | 説明 | 主なリクエスト |
|---|---|---|---|
| POST | `/workspaces/{workspaceId}/dms` | DM を開く（同じ組み合わせがあれば既存の DM を返す。`200` または `201`） | `userIds`（自分以外 0〜7 人） |

DM の作成後は、チャンネルと同じ API（メッセージ、既読など）を `channelId` で使う。

### 2.7 メッセージ `messages`

| メソッド | パス | 説明 | 主なリクエスト |
|---|---|---|---|
| GET | `/channels/{channelId}/messages` | メッセージ一覧（スレッド返信は含まない。新しい順） | `before`, `after`, `limit` |
| GET | `/channels/{channelId}/messages/around/{messageId}` | 指定したメッセージの前後を取得（検索結果や通知から移動するとき） | `limit` |
| POST | `/channels/{channelId}/messages` | メッセージの投稿 | `content`, `fileIds`, `clientMessageId` |
| GET | `/messages/{messageId}` | メッセージ1件 | |
| PATCH | `/messages/{messageId}` | メッセージの編集（本人のみ） | `content` |
| DELETE | `/messages/{messageId}` | メッセージの削除（本人、またはオーナー） | |
| GET | `/messages/{messageId}/replies` | スレッドの返信一覧（古い順） | `after`, `limit` |
| POST | `/messages/{messageId}/replies` | スレッドに返信（親がチャンネル直下のメッセージの場合だけ） | `content`, `fileIds`, `clientMessageId` |
| POST | `/messages/{messageId}/reactions` | リアクションを付ける（すでに付いていれば何もしない） | `emoji` |
| DELETE | `/messages/{messageId}/reactions` | リアクションを外す | `emoji`（クエリパラメータ） |

メッセージのレスポンス例：

```json
{
  "id": 121,
  "channelId": 7,
  "parentId": null,
  "user": { "id": 42, "loginId": "taro_y", "displayName": "山田 太郎", "avatarUrl": "..." },
  "content": "**明日の定例**は 10:00 からです。@hanako_s 資料お願いします 🙏",
  "mentions": [{ "id": 51, "loginId": "hanako_s" }],
  "files": [
    {
      "id": 301,
      "originalName": "agenda.png",
      "contentType": "image/png",
      "sizeBytes": 183422,
      "width": 1280,
      "height": 720,
      "url": "https://...?X-Amz-Signature=...",
      "urlExpiresAt": "2026-11-29T03:15:00Z"
    }
  ],
  "reactions": [{ "emoji": "👍", "count": 3, "reactedByMe": true }],
  "replyCount": 2,
  "lastReplyAt": "2026-11-29T03:05:00Z",
  "clientMessageId": "c3d1e0a2-6b7f-4f3e-9a0d-5e2b8c1f4a77",
  "editedAt": null,
  "deleted": false,
  "createdAt": "2026-11-29T03:00:00Z"
}
```

### 2.8 ファイル `files`

| メソッド | パス | 説明 | 主なリクエスト | 主なレスポンス |
|---|---|---|---|---|
| POST | `/files/upload-url` | S3 へアップロードする署名付き URL の発行 | `purpose`（`MESSAGE_ATTACHMENT` / `AVATAR`）, `workspaceId`, `channelId`, `fileName`, `contentType`, `sizeBytes`, `width`, `height`, `durationSec` | `201` `fileId`, `uploadUrl`, `uploadHeaders`, `expiresAt` |
| POST | `/files/{fileId}/complete` | アップロード完了の通知（サーバーが S3 に実在するか確認する） | | `200` `FileResponse` |
| GET | `/files/{fileId}/download-url` | 表示・ダウンロード用の署名付き URL の再発行 | | `200` `url`, `expiresAt` |

流れは [architecture.md の S3 アップロード設計](architecture.md#5-s3-アップロード設計) を参照。

### 2.9 検索 `search`

| メソッド | パス | 説明 | 主なリクエスト |
|---|---|---|---|
| GET | `/workspaces/{workspaceId}/search/messages` | メッセージの検索（自分が参加しているチャンネルと DM のみ。スレッド返信も含む。新しい順） | `q`（2文字以上）, `channelId`, `fromUserId`, `since`, `until`, `page`, `size` |

検索結果の各項目には、メッセージ本体に加えて `channelName` と、一致した部分の前後を切り出した `snippet` を入れる。

### 2.10 通知 `notifications`

| メソッド | パス | 説明 | 主なリクエスト |
|---|---|---|---|
| GET | `/notifications` | 通知一覧（新しい順） | `workspaceId`, `unreadOnly`, `before`, `limit` |
| GET | `/notifications/unread-count` | 未読の通知数（ワークスペースごと） | |
| POST | `/notifications/{notificationId}/read` | 通知を既読にする | |
| POST | `/notifications/read-all` | すべて既読にする | `workspaceId` |

---

## 3. WebSocket (STOMP)

### 3.1 接続

| 項目 | 値 |
|---|---|
| エンドポイント | `/ws`（SockJS は使わず、ネイティブ WebSocket） |
| 認証 | `CONNECT` フレームのヘッダー `Authorization: Bearer <アクセストークン>` |
| ハートビート | `10000,10000` |
| アプリ宛ての接頭辞 | `/app` |
| ブローカーの接頭辞 | `/topic`, `/queue` |
| 個人宛ての接頭辞 | `/user` |

### 3.2 購読（SUBSCRIBE）

| 宛先 | 購読できる人 | 届くイベント |
|---|---|---|
| `/topic/channels/{channelId}` | そのチャンネルのメンバー | `MESSAGE_CREATED`, `MESSAGE_UPDATED`, `MESSAGE_DELETED`, `THREAD_REPLY_CREATED`, `REACTION_ADDED`, `REACTION_REMOVED`, `CHANNEL_UPDATED`, `CHANNEL_MEMBER_JOINED`, `CHANNEL_MEMBER_LEFT` |
| `/topic/channels/{channelId}/typing` | そのチャンネルのメンバー | `TYPING` |
| `/topic/workspaces/{workspaceId}` | そのワークスペースのメンバー | `PUBLIC_CHANNEL_CREATED`, `CHANNEL_DELETED`, `WORKSPACE_UPDATED`, `WORKSPACE_MEMBER_JOINED`, `WORKSPACE_MEMBER_LEFT`, `USER_PROFILE_UPDATED` |
| `/user/queue/events` | 本人 | `CHANNEL_ACTIVITY`, `MENTIONED`, `THREAD_REPLIED`, `READ_STATE_UPDATED`, `NOTIFICATION_CREATED`, `INVITATION_RECEIVED`, `ADDED_TO_CHANNEL`, `REMOVED_FROM_CHANNEL`, `KICKED_FROM_WORKSPACE`, `WORKSPACE_DELETED` |
| `/user/queue/errors` | 本人 | STOMP の処理エラー（`SEND` の検証エラーなど） |

- `MESSAGE_*` イベントのうちスレッド返信は、`/topic/channels/{channelId}` に `THREAD_REPLY_CREATED`（返信本体と、親の新しい `replyCount`）として届く。スレッド画面はこのイベントで更新する。
- プライベートチャンネルの作成・削除は `/topic/workspaces/{id}` には流さず、メンバーそれぞれの `/user/queue/events` に `ADDED_TO_CHANNEL` / `REMOVED_FROM_CHANNEL` を送る。

### 3.3 送信（SEND）

| 宛先 | 説明 | 本文 |
|---|---|---|
| `/app/channels/{channelId}/typing` | 入力中であることを知らせる（クライアントは 3 秒に1回まで。サーバーは保存せず `/topic/channels/{channelId}/typing` に流す） | `{ "parentId": null }`（スレッドで入力中なら親 ID） |

メッセージの投稿・編集・削除・リアクションは REST API で行う（[architecture.md 4.1](architecture.md#41-基本方針)）。

### 3.4 イベントの形式

すべてのイベントは同じ形の「封筒」に入れて送る。

```json
{
  "type": "MESSAGE_CREATED",
  "eventId": "0b8f6a52-1c3e-4d77-8e2a-9f4b1d6c3e10",
  "occurredAt": "2026-11-29T03:00:00.456Z",
  "workspaceId": 3,
  "channelId": 7,
  "payload": { "...": "MessageResponse と同じ形" }
}
```

| type | payload |
|---|---|
| `MESSAGE_CREATED` / `MESSAGE_UPDATED` | `MessageResponse` |
| `MESSAGE_DELETED` | `{ messageId, parentId }` |
| `THREAD_REPLY_CREATED` | `{ reply: MessageResponse, parentId, replyCount, lastReplyAt }` |
| `REACTION_ADDED` / `REACTION_REMOVED` | `{ messageId, emoji, userId, count }` |
| `TYPING` | `{ userId, displayName, parentId }` |
| `CHANNEL_ACTIVITY` | `{ channelId, messageId, userId, isMention }`（未読バッジ更新用。本文は入れない） |
| `MENTIONED` / `THREAD_REPLIED` / `NOTIFICATION_CREATED` | `NotificationResponse` |
| `READ_STATE_UPDATED` | `{ channelId, lastReadMessageId }` |
| `INVITATION_RECEIVED` | `InvitationResponse` |
| `ADDED_TO_CHANNEL` | `ChannelResponse` |
| `REMOVED_FROM_CHANNEL` / `CHANNEL_DELETED` | `{ channelId }` |
| `KICKED_FROM_WORKSPACE` / `WORKSPACE_DELETED` | `{ workspaceId }`（このイベントの後、サーバーが WebSocket を切断する） |
| `PUBLIC_CHANNEL_CREATED` / `CHANNEL_UPDATED` | `ChannelResponse` |
| `WORKSPACE_MEMBER_JOINED` / `WORKSPACE_MEMBER_LEFT` / `CHANNEL_MEMBER_JOINED` / `CHANNEL_MEMBER_LEFT` | `{ userId }` |
| `USER_PROFILE_UPDATED` | `UserResponse` |
| `WORKSPACE_UPDATED` | `WorkspaceResponse` |

- クライアントは `eventId` で重複を除き、知らない `type` は無視する（後からイベントを追加しても壊れないように）。
