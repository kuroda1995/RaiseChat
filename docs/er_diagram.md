# RaiseChat ER 図・テーブル定義

関連ドキュメント：[architecture.md](architecture.md) / [api_spec_overview.md](api_spec_overview.md)

- DB は PostgreSQL 16。スキーマの変更は Flyway のマイグレーションで行う。
- 主キーは `BIGINT GENERATED ALWAYS AS IDENTITY`。特にメッセージは ID の大小を投稿順として、ページングと未読管理に使う。
- 日時はすべて `timestamptz`（UTC）。
- 使う拡張：`pg_trgm`（メッセージ検索）。

---

## 1. ER 図

```mermaid
erDiagram
    users ||--o{ refresh_tokens : "持つ"
    users ||--o{ workspaces : "オーナー"
    users ||--o{ workspace_members : "所属"
    workspaces ||--o{ workspace_members : "メンバー"
    workspaces ||--o{ workspace_invitations : "招待"
    users ||--o{ workspace_invitations : "招待される"
    workspaces ||--o{ channels : "持つ"
    channels ||--o{ channel_members : "メンバー"
    users ||--o{ channel_members : "参加"
    channels ||--o{ messages : "投稿先"
    users ||--o{ messages : "投稿者"
    messages ||--o{ messages : "スレッド返信"
    messages ||--o{ message_reactions : "リアクション"
    users ||--o{ message_reactions : "付ける"
    messages ||--o{ message_mentions : "メンション"
    users ||--o{ message_mentions : "される"
    messages ||--o{ files : "添付"
    users ||--o{ files : "アップロード"
    users |o--o| files : "アバター"
    users ||--o{ notifications : "受け取る"

    users {
        bigint id PK
        varchar login_id UK "ログイン・メンションに使う"
        varchar password_hash
        varchar display_name
        bigint avatar_file_id FK "nullable"
        varchar status_emoji "nullable"
        varchar status_text "nullable"
        timestamptz created_at
        timestamptz updated_at
    }

    refresh_tokens {
        bigint id PK
        bigint user_id FK
        char token_hash UK "SHA-256"
        timestamptz expires_at
        timestamptz revoked_at "nullable"
        timestamptz created_at
    }

    workspaces {
        bigint id PK
        varchar name
        bigint owner_id FK
        timestamptz created_at
        timestamptz updated_at
    }

    workspace_members {
        bigint workspace_id PK, FK
        bigint user_id PK, FK
        varchar role "OWNER / MEMBER"
        timestamptz joined_at
    }

    workspace_invitations {
        bigint id PK
        bigint workspace_id FK
        bigint invitee_id FK
        bigint inviter_id FK
        varchar status "PENDING / ACCEPTED / DECLINED / CANCELED"
        timestamptz created_at
        timestamptz responded_at "nullable"
    }

    channels {
        bigint id PK
        bigint workspace_id FK
        varchar type "PUBLIC / PRIVATE / DM"
        varchar name "DM は NULL"
        varchar topic "nullable"
        boolean is_default "general"
        varchar dm_key "DM のみ"
        bigint created_by FK
        bigint last_message_id "nullable"
        timestamptz last_message_at "nullable"
        timestamptz created_at
        timestamptz updated_at
    }

    channel_members {
        bigint channel_id PK, FK
        bigint user_id PK, FK
        bigint last_read_message_id "既読位置 (初期値 0)"
        timestamptz joined_at
    }

    messages {
        bigint id PK
        bigint channel_id FK
        bigint user_id FK
        bigint parent_id FK "スレッド返信なら親 ID"
        text content
        uuid client_message_id "二重投稿防止"
        int reply_count
        timestamptz last_reply_at "nullable"
        timestamptz edited_at "nullable"
        timestamptz deleted_at "nullable (論理削除)"
        timestamptz created_at
    }

    message_reactions {
        bigint id PK
        bigint message_id FK
        bigint user_id FK
        varchar emoji
        timestamptz created_at
    }

    message_mentions {
        bigint message_id PK, FK
        bigint user_id PK, FK
    }

    files {
        bigint id PK
        bigint uploader_id FK
        bigint workspace_id FK "アバターは NULL"
        bigint channel_id FK "アバターは NULL"
        bigint message_id FK "紐づけ前は NULL"
        varchar purpose "MESSAGE_ATTACHMENT / AVATAR"
        varchar status "PENDING / UPLOADED"
        varchar s3_key UK
        varchar original_name
        varchar content_type
        bigint size_bytes
        int width "nullable"
        int height "nullable"
        int duration_sec "nullable"
        timestamptz created_at
        timestamptz uploaded_at "nullable"
    }

    notifications {
        bigint id PK
        bigint user_id FK "受け取る人"
        varchar type "MENTION / THREAD_REPLY / WORKSPACE_INVITATION"
        bigint workspace_id FK
        bigint channel_id FK "nullable"
        bigint message_id FK "nullable"
        bigint invitation_id FK "nullable"
        bigint actor_id FK "通知のきっかけを作った人"
        timestamptz read_at "nullable"
        timestamptz created_at
    }
```

---

## 2. チャンネルと DM の統合設計

### 2.1 方針

**DM も `channels` テーブルの1行として扱います（`type = 'DM'`）。**

| 理由 | 内容 |
|---|---|
| メッセージを1つのテーブルにまとめられる | `messages.channel_id` は、チャンネルでも DM でも同じ。投稿・編集・スレッド・リアクション・添付・検索の処理を共通にできる。 |
| 未読管理を共通にできる | `channel_members.last_read_message_id` だけで、チャンネルと DM の両方の未読を扱える。 |
| WebSocket の宛先を共通にできる | どちらも `/topic/channels/{id}` で配信でき、購読の認可も「`channel_members` にいるか」だけで判定できる。 |

### 2.2 種類ごとの違い

| 項目 | PUBLIC | PRIVATE | DM |
|---|---|---|---|
| `name` | 必須（ワークスペース内で一意） | 必須（ワークスペース内で一意） | `NULL`（画面では相手の表示名を使う） |
| 一覧に表示 | ワークスペースの全メンバー | メンバーだけ | メンバーだけ |
| 参加方法 | 自分で参加 | 招待のみ | 作成時に決まる。後から増減しない |
| 作成できる人 | オーナー | オーナー | ワークスペースの全メンバー |
| 削除 | オーナー（`#general` は不可） | オーナー | 削除しない |
| 人数 | 制限なし | 制限なし | 1〜8 人（自分だけの DM ＝メモ用も可） |

### 2.3 DM の一意性（`dm_key`）

同じメンバーの組み合わせで DM が2つできないように、`dm_key` を使います。

- `dm_key` = 参加者のユーザー ID を小さい順に並べ、`:` でつないだ文字列（例：ユーザー 3, 12, 7 → `3:7:12`）。
- `UNIQUE (workspace_id, dm_key) WHERE type = 'DM'` の部分インデックスで一意にする。
- `POST /api/v1/workspaces/{id}/dms` は、同じ `dm_key` があればそれを返し、無ければ作る（get-or-create）。同時に作られた場合は、一意制約違反を受けて既存の行を返す。

### 2.4 制約（CHECK）

```sql
CHECK (
  (type IN ('PUBLIC', 'PRIVATE') AND name IS NOT NULL AND dm_key IS NULL)
  OR
  (type = 'DM' AND name IS NULL AND dm_key IS NOT NULL AND is_default = FALSE)
)
```

### 2.5 キックされたユーザーの DM

ワークスペースからキックされたユーザーは、そのワークスペースのすべての `channel_members`（DM を含む）から削除します。
DM の相手側には過去のメッセージが残り、キックされたユーザーの名前は「（退出したユーザー）」と表示します。
`dm_key` はそのまま残すため、再びワークスペースに参加した後で同じ組み合わせの DM を開くと、既存の DM にメンバーとして戻ります（get-or-create の中で足りないメンバーを追加します）。

---

## 3. テーブル定義

### 3.1 `users` — ユーザー

| カラム | 型 | NULL | デフォルト | 説明 |
|---|---|---|---|---|
| id | BIGINT | NO | IDENTITY | 主キー |
| login_id | VARCHAR(30) | NO | | ログイン ID。`^[a-z0-9_]{3,30}$`。メンション（`@login_id`）にも使う。変更不可 |
| password_hash | VARCHAR(100) | NO | | BCrypt ハッシュ |
| display_name | VARCHAR(50) | NO | | 表示名 |
| avatar_file_id | BIGINT | YES | | `files.id`（ON DELETE SET NULL） |
| status_emoji | VARCHAR(16) | YES | | ステータスの絵文字 |
| status_text | VARCHAR(100) | YES | | ステータスの文言 |
| created_at | TIMESTAMPTZ | NO | now() | |
| updated_at | TIMESTAMPTZ | NO | now() | |

- インデックス：`UNIQUE (login_id)`

### 3.2 `refresh_tokens` — リフレッシュトークン

| カラム | 型 | NULL | デフォルト | 説明 |
|---|---|---|---|---|
| id | BIGINT | NO | IDENTITY | 主キー |
| user_id | BIGINT | NO | | `users.id`（ON DELETE CASCADE） |
| token_hash | CHAR(64) | NO | | トークンの SHA-256（16進数） |
| expires_at | TIMESTAMPTZ | NO | | 有効期限 |
| revoked_at | TIMESTAMPTZ | YES | | 無効化した日時 |
| created_at | TIMESTAMPTZ | NO | now() | |

- インデックス：`UNIQUE (token_hash)`、`(user_id)`

### 3.3 `workspaces` — ワークスペース

| カラム | 型 | NULL | デフォルト | 説明 |
|---|---|---|---|---|
| id | BIGINT | NO | IDENTITY | 主キー |
| name | VARCHAR(50) | NO | | ワークスペース名 |
| owner_id | BIGINT | NO | | `users.id`（ON DELETE RESTRICT） |
| created_at | TIMESTAMPTZ | NO | now() | |
| updated_at | TIMESTAMPTZ | NO | now() | |

### 3.4 `workspace_members` — ワークスペースのメンバー

| カラム | 型 | NULL | デフォルト | 説明 |
|---|---|---|---|---|
| workspace_id | BIGINT | NO | | `workspaces.id`（ON DELETE CASCADE） |
| user_id | BIGINT | NO | | `users.id`（ON DELETE CASCADE） |
| role | VARCHAR(10) | NO | 'MEMBER' | `OWNER` / `MEMBER` |
| joined_at | TIMESTAMPTZ | NO | now() | |

- 主キー：`(workspace_id, user_id)`
- インデックス：`(user_id)`（自分の所属ワークスペース一覧用）
- `UNIQUE (workspace_id) WHERE role = 'OWNER'`（オーナーは1人）

### 3.5 `workspace_invitations` — ワークスペースへの招待

メール認証が無いため、招待は**ユーザー ID を指定**して行い、招待されたユーザーがアプリ内で承認します。

| カラム | 型 | NULL | デフォルト | 説明 |
|---|---|---|---|---|
| id | BIGINT | NO | IDENTITY | 主キー |
| workspace_id | BIGINT | NO | | `workspaces.id`（ON DELETE CASCADE） |
| invitee_id | BIGINT | NO | | 招待されたユーザー（ON DELETE CASCADE） |
| inviter_id | BIGINT | NO | | 招待したユーザー（ON DELETE CASCADE） |
| status | VARCHAR(10) | NO | 'PENDING' | `PENDING` / `ACCEPTED` / `DECLINED` / `CANCELED` |
| created_at | TIMESTAMPTZ | NO | now() | |
| responded_at | TIMESTAMPTZ | YES | | 承認・辞退・取り消しした日時 |

- インデックス：`UNIQUE (workspace_id, invitee_id) WHERE status = 'PENDING'`（同じ人への未回答の招待は1件だけ）、`(invitee_id, status)`

### 3.6 `channels` — チャンネル・DM

| カラム | 型 | NULL | デフォルト | 説明 |
|---|---|---|---|---|
| id | BIGINT | NO | IDENTITY | 主キー |
| workspace_id | BIGINT | NO | | `workspaces.id`（ON DELETE CASCADE） |
| type | VARCHAR(10) | NO | | `PUBLIC` / `PRIVATE` / `DM` |
| name | VARCHAR(80) | YES | | チャンネル名。`^[a-z0-9_-]{1,80}$`。DM は NULL |
| topic | VARCHAR(250) | YES | | 説明 |
| is_default | BOOLEAN | NO | FALSE | `#general` なら TRUE（削除・退出不可） |
| dm_key | VARCHAR(100) | YES | | DM の参加者キー（[2.3](#23-dm-の一意性dm_key)） |
| created_by | BIGINT | YES | | `users.id`（ON DELETE SET NULL） |
| last_message_id | BIGINT | YES | | 最新のメッセージ ID（スレッド返信は除く）。一覧の並べ替えと未読の有無の判定に使う |
| last_message_at | TIMESTAMPTZ | YES | | 最新のメッセージの日時 |
| created_at | TIMESTAMPTZ | NO | now() | |
| updated_at | TIMESTAMPTZ | NO | now() | |

- インデックス：
  - `UNIQUE (workspace_id, name) WHERE type <> 'DM'`
  - `UNIQUE (workspace_id, dm_key) WHERE type = 'DM'`
  - `UNIQUE (workspace_id) WHERE is_default`
  - `(workspace_id, type)`
- CHECK 制約：[2.4](#24-制約check) を参照

### 3.7 `channel_members` — チャンネル・DM のメンバーと既読位置

| カラム | 型 | NULL | デフォルト | 説明 |
|---|---|---|---|---|
| channel_id | BIGINT | NO | | `channels.id`（ON DELETE CASCADE） |
| user_id | BIGINT | NO | | `users.id`（ON DELETE CASCADE） |
| last_read_message_id | BIGINT | NO | 0 | 最後に読んだメッセージの ID。これより大きい ID が未読 |
| joined_at | TIMESTAMPTZ | NO | now() | |

- 主キー：`(channel_id, user_id)`
- インデックス：`(user_id)`
- 参加したとき、`last_read_message_id` はそのチャンネルの `last_message_id` にする（参加前のメッセージを未読にしない）。

### 3.8 `messages` — メッセージ

| カラム | 型 | NULL | デフォルト | 説明 |
|---|---|---|---|---|
| id | BIGINT | NO | IDENTITY | 主キー。大きいほど新しい |
| channel_id | BIGINT | NO | | `channels.id`（ON DELETE CASCADE） |
| user_id | BIGINT | YES | | 投稿者 `users.id`（ON DELETE SET NULL） |
| parent_id | BIGINT | YES | | スレッドの親 `messages.id`（ON DELETE CASCADE）。NULL ならチャンネル直下 |
| content | TEXT | NO | | Markdown の本文（最大 4,000 文字。削除時は空文字） |
| client_message_id | UUID | YES | | クライアントが作る ID。二重投稿の防止用 |
| reply_count | INT | NO | 0 | スレッド返信の数（親のみ） |
| last_reply_at | TIMESTAMPTZ | YES | | 最後の返信の日時（親のみ） |
| edited_at | TIMESTAMPTZ | YES | | 最後に編集した日時 |
| deleted_at | TIMESTAMPTZ | YES | | 論理削除した日時 |
| created_at | TIMESTAMPTZ | NO | now() | |

- インデックス：
  - `(channel_id, id) WHERE parent_id IS NULL` — チャンネルのメッセージ一覧・未読数
  - `(parent_id, id) WHERE parent_id IS NOT NULL` — スレッドの返信一覧
  - `UNIQUE (user_id, client_message_id)` — 二重投稿の防止
  - `GIN (content gin_trgm_ops)` — 検索
- CHECK 制約：`char_length(content) <= 4000`

### 3.9 `message_reactions` — 絵文字リアクション

| カラム | 型 | NULL | デフォルト | 説明 |
|---|---|---|---|---|
| id | BIGINT | NO | IDENTITY | 主キー |
| message_id | BIGINT | NO | | `messages.id`（ON DELETE CASCADE） |
| user_id | BIGINT | NO | | `users.id`（ON DELETE CASCADE） |
| emoji | VARCHAR(32) | NO | | Unicode 絵文字（肌の色などの組み合わせを含む） |
| created_at | TIMESTAMPTZ | NO | now() | |

- インデックス：`UNIQUE (message_id, user_id, emoji)`

### 3.10 `message_mentions` — メンション

| カラム | 型 | NULL | デフォルト | 説明 |
|---|---|---|---|---|
| message_id | BIGINT | NO | | `messages.id`（ON DELETE CASCADE） |
| user_id | BIGINT | NO | | メンションされたユーザー（ON DELETE CASCADE） |

- 主キー：`(message_id, user_id)`
- インデックス：`(user_id, message_id)` — 未読メンション数の計算用

### 3.11 `files` — ファイル（添付・アバター）

| カラム | 型 | NULL | デフォルト | 説明 |
|---|---|---|---|---|
| id | BIGINT | NO | IDENTITY | 主キー |
| uploader_id | BIGINT | YES | | `users.id`（ON DELETE SET NULL） |
| workspace_id | BIGINT | YES | | `workspaces.id`（ON DELETE SET NULL）。アバターは NULL |
| channel_id | BIGINT | YES | | `channels.id`（ON DELETE SET NULL）。アバターは NULL |
| message_id | BIGINT | YES | | `messages.id`（ON DELETE SET NULL）。メッセージに紐づける前は NULL |
| purpose | VARCHAR(20) | NO | | `MESSAGE_ATTACHMENT` / `AVATAR` |
| status | VARCHAR(10) | NO | 'PENDING' | `PENDING`（URL 発行済み）/ `UPLOADED`（S3 で確認済み） |
| s3_key | VARCHAR(255) | NO | | S3 のオブジェクトキー |
| original_name | VARCHAR(255) | NO | | 元のファイル名 |
| content_type | VARCHAR(100) | NO | | MIME タイプ |
| size_bytes | BIGINT | NO | | サイズ |
| width | INT | YES | | 画像・動画の幅 |
| height | INT | YES | | 画像・動画の高さ |
| duration_sec | INT | YES | | 動画の長さ |
| created_at | TIMESTAMPTZ | NO | now() | |
| uploaded_at | TIMESTAMPTZ | YES | | アップロードを確認した日時 |

- インデックス：`UNIQUE (s3_key)`、`(message_id)`、`(status, created_at) WHERE message_id IS NULL`（不要ファイル削除ジョブ用）
- 紐づきが外れたファイル（`message_id IS NULL` かつ作成から 24 時間以上）は、定期ジョブで S3 と DB から削除する（アバターとして使われているものは除く）。

### 3.12 `notifications` — 通知

| カラム | 型 | NULL | デフォルト | 説明 |
|---|---|---|---|---|
| id | BIGINT | NO | IDENTITY | 主キー |
| user_id | BIGINT | NO | | 受け取る人（ON DELETE CASCADE） |
| type | VARCHAR(30) | NO | | `MENTION` / `THREAD_REPLY` / `WORKSPACE_INVITATION` |
| workspace_id | BIGINT | NO | | `workspaces.id`（ON DELETE CASCADE） |
| channel_id | BIGINT | YES | | `channels.id`（ON DELETE CASCADE） |
| message_id | BIGINT | YES | | `messages.id`（ON DELETE CASCADE） |
| invitation_id | BIGINT | YES | | `workspace_invitations.id`（ON DELETE CASCADE） |
| actor_id | BIGINT | YES | | 通知のきっかけを作った人（ON DELETE SET NULL） |
| read_at | TIMESTAMPTZ | YES | | 既読にした日時 |
| created_at | TIMESTAMPTZ | NO | now() | |

- インデックス：`(user_id, id DESC)`、`(user_id) WHERE read_at IS NULL`
- `THREAD_REPLY` は、スレッドの親を投稿した人と、そのスレッドに返信したことがある人に作る（自分の返信は除く）。

---

## 4. 未読管理の設計

### 4.1 基本の考え方

既読は**「どこまで読んだか」を1つの値で持つ方式**にします。メッセージ1件ごとに既読フラグを持つと、メンバー数 × メッセージ数の行が必要になるためです。

```
channel_members.last_read_message_id = 120

messages (channel_id = 7, parent_id IS NULL)
  id: 118  119  120 | 121  122  123
      ─── 既読 ───  | ─── 未読 ───   → unreadCount = 3
```

### 4.2 未読数の計算

チャンネル一覧 API で、参加中のチャンネルごとに計算します。

```sql
SELECT
  cm.channel_id,
  -- 未読メッセージ数（スレッド返信・削除済み・自分の投稿は除く。100件で打ち切り「99+」表示）
  (SELECT count(*) FROM (
      SELECT 1 FROM messages m
      WHERE m.channel_id = cm.channel_id
        AND m.id > cm.last_read_message_id
        AND m.parent_id IS NULL
        AND m.deleted_at IS NULL
        AND m.user_id IS DISTINCT FROM cm.user_id
      LIMIT 100
  ) t) AS unread_count,
  -- 未読のメンション数（スレッド内のメンションも含む）
  (SELECT count(*) FROM message_mentions mm
      JOIN messages m ON m.id = mm.message_id
      WHERE mm.user_id = cm.user_id
        AND m.channel_id = cm.channel_id
        AND m.id > cm.last_read_message_id
        AND m.deleted_at IS NULL) AS mention_count
FROM channel_members cm
JOIN channels c ON c.id = cm.channel_id
WHERE cm.user_id = :userId
  AND c.workspace_id = :workspaceId;
```

- `(channel_id, id) WHERE parent_id IS NULL` のインデックスにより、未読部分だけを読む。
- `channels.last_message_id > channel_members.last_read_message_id` なら未読あり、と一覧で素早く判定できる（太字表示用）。

### 4.3 既読の更新

```sql
UPDATE channel_members
SET last_read_message_id = :messageId
WHERE channel_id = :channelId
  AND user_id = :userId
  AND last_read_message_id < :messageId;   -- 戻さない
```

- 自分が投稿したときは、その投稿の ID まで既読にする。
- 指定された `messageId` がそのチャンネルのメッセージであることを確認する。
- 更新したら、同じユーザーの他のタブへ `READ_STATE_UPDATED` を送る。

### 4.4 メンション通知と未読の関係

| 表示 | データ元 | 既読になるタイミング |
|---|---|---|
| チャンネル名の太字 | `channels.last_message_id` と `last_read_message_id` の比較 | そのチャンネルを開く |
| チャンネル横の数字バッジ（メンション数） | `message_mentions` ＋ `last_read_message_id` | そのチャンネルを開く |
| 通知一覧（ベルアイコン） | `notifications.read_at` | 通知を開く、または「すべて既読」。メンションされたチャンネルを開いたときも、そのチャンネルの `MENTION` 通知を既読にする |

---

## 5. Flyway マイグレーション計画

| ファイル | 内容 |
|---|---|
| `V1__create_users.sql` | `users`、`refresh_tokens` |
| `V2__create_workspaces.sql` | `workspaces`、`workspace_members`、`workspace_invitations` |
| `V3__create_channels.sql` | `channels`、`channel_members` |
| `V4__create_messages.sql` | `CREATE EXTENSION pg_trgm`、`messages`、`message_reactions`、`message_mentions` |
| `V5__create_files.sql` | `files`、`users.avatar_file_id` の外部キー |
| `V6__create_notifications.sql` | `notifications` |
