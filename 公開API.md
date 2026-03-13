モロヘイヤが提供するJSON APIの一覧。ベースパスは `/mulukhiya/api`。

## 認証不要

| メソッド | パス | 説明 |
| ---- | ---- | ---- |
| GET | `/about` | サーバー情報を返す |
| GET | `/health` | ヘルスチェック。ステータスコードで正常/異常を返す |
| GET | `/feed/list` | タグフィードの一覧を返す（認証時はユーザーのタグも含む） |

## 認証必要（ユーザー）

| メソッド | パス | 説明 |
| ---- | ---- | ---- |
| GET | `/config` | 現在のユーザー設定を返す |
| POST | `/config/update` | [[ユーザー設定]]を更新する |
| GET | `/piefed/communities` | PieFedのコミュニティ一覧を返す |
| GET | `/status/list` | アカウントのタイムラインを返す |
| GET | `/status/:id` | 指定した投稿の詳細を返す |
| POST | `/status/tags` | 投稿のタグを編集して再投稿する |
| DELETE | `/status/nowplaying` | 投稿からNowPlaying情報を除去して再投稿する |
| PUT | `/status/poipiku` | 投稿をPoipiku向けにwebhookで再投稿する |

## 認証必要（ユーザー） — SNS認証

| メソッド | パス | 説明 |
| ---- | ---- | ---- |
| POST | `/mastodon/auth` | MastodonのOAuth認証コールバック |
| POST | `/misskey/auth` | MisskeyのOAuth認証コールバック |
| POST | `/annict/auth` | [[Annict対応]]のOAuth認証コールバック |
| GET | `/annict/oauth_uri` | Annict OAuth認可URIを返す（5.6.0〜） |

## 番組表関連

[[番組表]]機能が有効な場合のみ利用可能。

| メソッド | パス | 説明 |
| ---- | ---- | ---- |
| GET | `/program` | 現在の番組表データを返す |
| POST | `/program/update` | 番組表を更新する |
| GET | `/program/works` | Annictの作品を検索する |
| GET | `/program/works/:id/episodes` | 指定作品のエピソード一覧を返す |

## メディアカタログ関連

[[メディアカタログ]]機能が有効な場合のみ利用可能。

| メソッド | パス | 説明 |
| ---- | ---- | ---- |
| GET | `/media` | メディアカタログの一覧を返す |

## 認証必要（管理者）

| メソッド | パス | 説明 |
| ---- | ---- | ---- |
| POST | `/media/file/clear` | メディアファイルのクリーニングを実行 |
| POST | `/media/metadata/clear` | メディアメタデータのキャッシュをクリア |
| POST | `/announcement/update` | [[お知らせ]]を更新する |
| POST | `/tagging/dic/update` | [[ハッシュタグ辞書]]を更新する |
| GET | `/tagging/dic/annict/episodes` | Annict辞書のエピソードデータを返す |
| POST | `/tagging/usertag/clear` | 全ユーザーの固定タグを初期化する |
| POST | `/feed/update` | [[タグフィード]]を更新する |
| GET | `/admin/handler/list` | ハンドラの一覧と有効/無効状態を返す |
| POST | `/admin/handler/config` | ハンドラの有効/無効を切り替える |
| POST | `/admin/agent/config` | エージェントボットのトークンを設定する |
| POST | `/admin/puma/restart` | Pumaを再起動する |

## タグ検索

| メソッド | パス | 説明 |
| ---- | ---- | ---- |
| GET | `/tagging/favorites` | 人気タグの一覧を返す |
| POST | `/tagging/tag/search` | [[ハッシュタグ辞書]]からタグを検索する |

## カスタムAPI

上記に加えて、[[カスタムAPI]]で独自のエンドポイントを追加できる。

## レスポンス形式

全エンドポイントが `application/json; charset=UTF-8` で応答する。エラー時は適切なHTTPステータスコードと `{error: "メッセージ"}` を返す。
