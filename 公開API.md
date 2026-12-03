モロヘイヤが提供するJSON APIの一覧。ベースパスは `/mulukhiya/api`。

パラメータ・レスポンス例等の詳細は [API リファレンス](https://github.com/pooza/mulukhiya-toot-proxy/blob/main/docs/api.md) を参照。

## 認証不要

| メソッド | パス | 説明 |
| ---- | ---- | ---- |
| GET | `/about` | サーバー情報を返す（5.14.0〜 `/status_url`、5.28.0〜 設立日 `founded_at` / プレ公開日 `preopened_at`、5.35.0〜 `config.features.media_update`、5.49.0〜 利用者向けのハンドラの切り替え（`/handler/list`・`/handler/config`）が使えるかの `config.features.user_handler_config` を含む） |
| GET | `/health` | ヘルスチェック。ステータスコードで正常/異常を返す（5.30.0〜 Ruby と YJIT の状態、5.34.0〜 `postgres.pool`、5.36.0〜 pgbouncer 越しなら `postgres.pgbouncer` を含む。5.42.0〜 pgbouncer のクライアント数が上限に近いと `postgres` が WARN。`status` は OK / WARN / NG） |
| GET | `/feed/list` | タグフィードの一覧を返す（認証時はユーザーのタグも含む） |
| GET | `/annict/oauth_uri` | Annict OAuth認可URIを返す（5.6.0〜） |
| GET | `/announcement/list` | サーバーの[[お知らせ]]一覧を返す（Redisキャッシュ参照、5.24.0〜） |
| GET | `/word/suggest` | 読み付き単語サジェスト候補を返す（[[公開されている辞書]]の読み辞書を参照、`word_suggest` 有効時、5.26.0〜） |

## 認証必要（ユーザー）

⚠ **5.43.0〜 書き込みの要求（GET / HEAD / OPTIONS 以外）では、`write` か `write:*` のスコープを 1 つも持たないトークンは 403 になる**（#4845）。読み取りの意味しかない `POST /account/is_cat`・`POST /nowplaying/resolve`・`POST /nowplaying/resolve-url` は対象外。Misskey の本人のトークン（ログインで得たもの）は通る。読み取り専用のトークンで `GET /config` を読んでも、保存済みのトークン（Webhook などが使うもの）は置き換わらない。

| メソッド | パス | 説明 |
| ---- | ---- | ---- |
| GET | `/emoji/palettes` | 絵文字パレットを返す（Misskeyのみ、5.14.0〜）。⚠ **認証必須**（アカウントが引けないと 401） |
| GET | `/config` | 現在のユーザー設定を返す |
| POST | `/config/update` | [[ユーザー設定]]を更新する |
| GET | `/handler/list` | 利用者が切り替えられるハンドラの一覧と、自分の設定での有効/無効を返す（5.47.0〜）。サーバー全体で無効なもの・このサーバーでは動かないもの・通知（alert）のハンドラは含めない。自分で止めたものは含める |
| POST | `/handler/config` | ハンドラを 1 つ切り替える（5.47.0〜・本文は `{"handler": "<名前>", "disable": true}`）。`toggleable: false` のものは 422（5.50.0〜 仕組みの前提になっているハンドラは止められない。[[基本的な設定項目#handlertoggleable]]） |
| GET | `/compose/templates` | 投稿テンプレート（定形投稿）の一覧を返す（端末をまたいで共有、5.29.0〜） |
| POST | `/compose/templates` | 投稿テンプレートを作成する（`name` 必須・`body`・`cw`、上限50件、5.29.0〜） |
| PUT | `/compose/templates/:id` | 投稿テンプレートを更新する（5.29.0〜） |
| DELETE | `/compose/templates/:id` | 投稿テンプレートを削除する（5.29.0〜） |
| GET | `/piefed/communities` | PieFedのコミュニティ一覧を返す |
| GET | `/status/list` | アカウントのタイムラインを返す |
| GET | `/status/:id` | 指定した投稿の詳細を返す |
| POST | `/status/tags` | 投稿のタグを編集して再投稿する（5.50.0〜 Pleroma 系にも対応。アンケート付きの投稿は 422、Pleroma 系で投稿のもとの本文が読めないときは 502） |
| DELETE | `/status/nowplaying` | 投稿からNowPlaying情報を除去して再投稿する（5.50.0〜 末尾のタグを残す・Pleroma 系にも対応。アンケート付きの投稿は 422） |
| PUT | `/scheduled_status/:id/tags` | 予約投稿のタグを編集する（Mastodonのみ、5.12.0〜） |
| POST | `/decoration/restore` | デコレーションを保存された状態に復元する（Misskeyのみ、5.12.0〜） |
| POST | `/account/is_cat` | リモートアカウントのisCat判定を返す（5.15.0〜） |
| POST | `/sw/register` | Web Push 登録プロキシ（Misskeyのみ、`write:account` 要、5.19.0〜） |
| POST | `/sw/unregister` | Web Push 購読解除プロキシ（Misskeyのみ、`write:account` 要、5.19.0〜） |
| POST | `/annict/record` | Annict 視聴記録（感想付き）を投稿する（5.22.0〜、要再認可: scope `[read, write]`） |
| POST | `/nowplaying/resolve` | NowPlayingメタデータ（曲名・アーティスト・アルバム）からSpotify/iTunesの共有可能URLを解決する（5.26.0〜）。5.39.0 からジャケット画像の URL（`artwork_url`）も返す（キーは常にあり、取れなければ `null`）。5.49.0 から、検索の先頭の曲の曲名が `title` と合わなければヒットなしとして扱う（無関係な曲の URL を返さないため。表記ゆれは落として比べるが、ローマ字とカナのように別の文字で書かれた曲名は返らない） |
| POST | `/nowplaying/resolve-url` | 共有URL（Spotify/Apple Music）からメタデータ・正規化URLを解決する（`/nowplaying/resolve` の逆方向、5.27.0〜） |
| GET | `/spotify/currently_playing` | 現在再生中トラックの共有URLを返す（`spotify_enabled` 有効時、5.27.0〜） |
| GET | `/spotify/oauth_uri` | Spotify OAuth認可URIを返す（`spotify_enabled` 有効時、5.27.0〜）。⚠ **5.37.0〜 認証必須**（無いと 403）。URI に載る `state` を保持し、`POST /spotify/auth` へ戻すこと |

## SNS認証

⚠ **`/mastodon/auth` / `/misskey/auth` は認証不要**（これから認証してトークンを得るための入口なので、当然ながら認証済みである必要がない）。`/annict/auth` と `/spotify/auth` は**モロヘイヤのユーザー認証が要る**。

| メソッド | パス | 認証 | 説明 |
| ---- | ---- | ---- | ---- |
| POST | `/mastodon/auth` | ⚠ **不要** | MastodonのOAuth認証コールバック |
| POST | `/misskey/auth` | ⚠ **不要** | MisskeyのOAuth認証コールバック |
| POST | `/annict/auth` | 必要 | [[Annict対応]]のOAuth認証コールバック |
| POST | `/spotify/auth` | 必要 | SpotifyのOAuth認証コールバック（認可コードをトークンに交換し保管、`spotify_enabled` 有効時、5.27.0〜）。⚠ **5.37.0〜 `state` 必須**（無いと 422。`GET /spotify/oauth_uri` を呼んだ本人のアカウントでしか通らず、一度しか使えない） |
| DELETE | `/spotify/auth` | Spotify連携を解除する（保管トークンを破棄、5.27.0〜） |

## 番組表関連

[[番組表]]機能が有効な場合のみ利用可能。

| メソッド | パス | 説明 |
| ---- | ---- | ---- |
| GET | `/program` | 現在の番組表データを返す |
| POST | `/program/update` | 番組表を更新する |
| GET | `/program/works` | Annictの作品を検索する。5.44.0〜 **SNS のトークンが必要**（無ければ 403） |
| GET | `/program/works/:id/episodes` | 指定作品のエピソード一覧を返す。5.44.0〜 **SNS のトークンが必要**（無ければ 403） |

> **5.33.0〜** 番組表エディタの書き込みルート（`/admin/program/entry` 系）は、編集の重なりを防ぐためサーバー側で直列化されている。競合すると **409 Conflict** が返るので、クライアントは再試行できるようにしておくこと。詳細と、再試行しても通らない側の 409 との見分け方は [[番組表#書き込みの排他制御-5330]] と下の「競合 (409) の `code`」を参照（5.38.0 から `code` で区別できる）。

## メディアカタログ関連

[[メディアカタログ]]機能が有効な場合のみ利用可能。

| メソッド | パス | 説明 |
| ---- | ---- | ---- |
| GET | `/media` | メディアカタログの一覧を返す（5.16.0〜 `cursor`パラメータ対応。`next_cursor` は中身を解釈せずそのまま渡す。5.42.0〜 Misskey は `<ノート ID>.<添付の位置>`、5.47.0〜 Pleroma 系は `<投稿の FlakeId>.<添付の位置>` の形）。⚠ **無効時は 404 ではなく 503 ＋ `{"available": false, ...}`** |

## 認証必要（管理者）

| メソッド | パス | 説明 |
| ---- | ---- | ---- |
| POST | `/media/file/clear` | メディアファイルのクリーニングを実行 |
| POST | `/media/metadata/clear` | メディアメタデータのキャッシュをクリア |
| POST | `/announcement/update` | [[お知らせ]]を更新する |
| POST | `/tagging/dic/update` | [[ハッシュタグ辞書]]を更新する |
| GET | `/tagging/dic/annict/episodes` | Annict辞書のエピソードデータを返す。5.40.0〜 直近の成功結果を返し、Annict が失敗していても 200 になる（[[Annictの設定項目]]の `dictionary/cache`）。⚠ **5.44.0〜 `?key=` が必要**（[[Annictの設定項目]]の `dictionary/keys`。無い・違う鍵は 403）。管理者チェックは無い |
| POST | `/tagging/usertag/clear` | 全ユーザーの固定タグを初期化する |
| POST | `/feed/update` | [[タグフィード]]を更新する |
| GET | `/admin/handler/list` | ハンドラの一覧と有効/無効状態を返す（5.13.0〜 label/description メタデータを含む） |
| POST | `/admin/handler/config` | ハンドラの有効/無効を切り替える |
| POST | `/admin/agent/config` | エージェントボットのトークンを設定する |
| POST | `/admin/puma/restart` | Pumaを再起動する |
| GET | `/admin/config/audit` | 設定監査。バリデーションエラーと不明キーを検出する（5.14.0〜） |

## タグ検索

| メソッド | パス | 説明 |
| ---- | ---- | ---- |
| GET | `/tagging/favorites` | 人気タグの一覧を返す |
| POST | `/tagging/tag/search` | [[ハッシュタグ辞書]]からタグを検索する |

## 診断

| メソッド | パス | 説明 |
| ---- | ---- | ---- |
| GET | `/api/v1/mulukhiya/diag` (Mastodon) | トークン診断。プロキシ経由のトークン伝達を確認する |
| GET | `/api/mulukhiya/diag` (Misskey) | 同上 |

> **Note:** デフォルト無効。`/diag/enable` を `true` に設定すると有効になる。

## カスタムAPI

上記に加えて、[[カスタムAPI]]で独自のエンドポイントを追加できる。

## レスポンス形式

全エンドポイントが `application/json; charset=UTF-8` で応答する。エラー時は適切なHTTPステータスコードと `{error: "メッセージ"}` を返す。

### 競合 (409) の `code` (5.38.0〜)

モロヘイヤ自身が返す 409 の本文には、機械可読な `code` が付く（[#4579](https://github.com/pooza/mulukhiya-toot-proxy/issues/4579)）。**再試行してよいかは `code` で判定すること。**`error` の文言は予告なく推敲するので、判定に使わない。

```json
{"error": "別の更新が進行中です。少し待って再試行してください。", "code": "locked"}
```

| `code` | 意味 | 再試行 | `Retry-After` |
| --- | --- | --- | --- |
| `locked` | 書き込みロックの競合（番組表の編集 / 投稿テンプレートの作成・更新・削除） | してよい（番組表は再取得してから） | 付く（ロックの残り秒数・切り上げ・最低 1） |
| `auto_update` | 番組表の自動更新が有効 | 無駄（設定を変えるまで通らない） | 付かない |
| `duplicate_key` | 番組表のキーが既にある | 無駄（入力を変える） | 付かない |
| `template_limit` | 投稿テンプレートが上限（50 件） | 無駄（どれかを消すまで通らない） | 付かない |
| `duplicate_request` | Annict の同じ記録・レビューが直前に送られている | ⚠ そのまま送り直さない | 付かない |
| `annict_not_found` | 番組表の「話数 ＋」で、Annict にその話数がまだ無い（5.39.0〜） | 時間を置いてから（Annict に登録されるまで通らない） | 付かない |

⚠ **`duplicate_request` は一過性ではない。**先の要求が成功していると、待って送り直すと二重に記録される。先の要求の結果を確かめてから判断すること。
⚠ **`annict_not_found` は話数を進めていない。**ほかの `annict` の値（`applied` / `untitled` / `failed` など）は 200 で返り、話数は進んでいる。
`code` の無い 409（5.37.x 以前、または上流の SNS が返した 409 の透過）は、「再試行は無駄」と扱うのが安全。詳細は [API リファレンス](https://github.com/pooza/mulukhiya-toot-proxy/blob/main/docs/api.md) の「競合 (409)」。

### 404 の本文 (5.37.0〜)

5.36.0 までは、ルートが組み立てた 404 の本文が毎回上書きされ、**すべての 404 が `{"package", "class", "message"}` の形**になっていた（`error` キーを持たないので、キーの有無で分岐できなかった）。5.37.0 からは次の 2 つが区別できる。

| 404 の種類 | 本文 |
| --- | --- |
| ルートが返した 404（投稿が無い・機能が無効） | `{"error": "Not Found"}` など、`error` キーを持つ |
| ルート自体が存在しない | `{"package": "ginseng-core", "class": "Ginseng::NotFoundError", "message": "Resource /path not found."}` |

⚠ 他人の投稿は 404 ではなく 403。詳細は [API リファレンス](https://github.com/pooza/mulukhiya-toot-proxy/blob/main/docs/api.md) の「Not Found (404)」。

### 上流エラーの透過 (5.31.0〜)

**⚠ 破壊的変更。** 5.30.0 までは、上流（Mastodon / Misskey）が返したエラーをモロヘイヤが `"Bad response NNN"` という文字列へ潰していた。5.31.0 からは**上流のエラーボディをそのまま透過する**ため、`error` の中身が SNS 種別で変わる。

| コントローラー | `error` の型 | 例 |
| --- | --- | --- |
| Mastodon | 文字列 | `{"error": "Record not found"}` |
| Misskey | オブジェクト | `{"error": {"code": "NO_SUCH_NOTE", "message": "...", "id": "..."}}` |

クライアントは `error` が文字列とオブジェクトのどちらでも壊れないように扱うこと。あわせて `favorites/create` の冪等な丸め（エラーを 200 + `{}` にする挙動）が **`ALREADY_FAVORITED` の場合だけ**に絞られた。それ以外の上流エラーは、以前は成功として偽られていたが、5.31.0 からは正しくエラーとして返る。

## `config.features.media_update`（5.35.0〜）

ALT（代替テキスト）編集の PUT を**このサーバーで実際に通してよいか**を表します。
クライアント（capsicum 等）は導線を出すかどうかの判定にこの値を使ってください。

⚠ **モロヘイヤの版番号では判定できません。**同じ `5.35.0` でも、刺している
`ginseng-fediverse` のピンと nginx の経路次第で動いたり動かなかったりし、
クライアントからは観測できないためです。

`true` になる条件は 2 つで、**両方**が要ります。

1. `ginseng-fediverse` が **1.8.30 以降**
2. サーバーの `config/local.yaml` に opt-in があること

```yaml
mastodon:
  capabilities:
    media_update: true
```

⚠ **既定は `false`** です（分からないときは通らない側へ倒します）。
⚠ **Misskey では常に `false`** です（ALT 編集の経路が Mastodon 側にしかないため）。

**5.50.0〜 Pleroma 系（Akkoma）も同じ opt-in** で使えます（`pleroma:` の下に `capabilities: media_update: true`）。
Akkoma は投稿の編集で添付の説明を読まないので、モロヘイヤが先に添付の説明を書き換えてから投稿を編集します。
nginx が `X-Mulukhiya-Purpose` 付きの `PUT /api/vN/statuses/:id` をモロヘイヤへ回していることが前提です（Mastodon と同じ）。

⚠ **`config.capabilities.media_update` は opt-in の生値**で gem の版を見ていません。
クライアントは必ず `config.features.media_update` を見てください。

### 上流のレート制限 (429) の待ち時間 (5.39.0〜)

上流の SNS が 429 を返したとき、モロヘイヤはそのまま 429 を返し、`Retry-After` / `X-RateLimit-Limit` / `X-RateLimit-Remaining` / `X-RateLimit-Reset` を中継する。クライアントはこれを読んで待つこと（5.38.x まではヘッダが落ちていた）。

- 上流が示した待ち時間が `/http/retry/max_seconds`（既定 5 秒）以内なら、モロヘイヤが待ってから叩き直す。それを超える待ちは叩き直さず、429 を返す
- モロヘイヤ自身が作った 502 などには付かない

### 不正な UTF-8 (400) (5.40.0〜)

リクエストに UTF-8 として読めないバイト列が含まれていると、**どのルートでも** 400 を返す（[#4600](https://github.com/pooza/mulukhiya-toot-proxy/issues/4600)）。
`/mulukhiya/api/*` だけでなく、モロヘイヤが中継している Mastodon / Misskey の API パスと webhook も対象。

```json
{"error": "リクエストに不正な UTF-8 バイト列が含まれています。"}
```

- JSON の本文は全体を、フォーム・multipart は値とキーを検査する。**アップロードするファイルの中身とファイル名は検査しない**
- 同じ内容を送り直しても直らない（クライアント側で文字列の切り方を直すこと）
- 5.39.x までは 500 になるか、JSON の本文が丸ごと捨てられて「内容が空の投稿」として扱われていた
