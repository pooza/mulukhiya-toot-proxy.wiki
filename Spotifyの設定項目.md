## 設定例

```yaml
service:
  spotify:
    client:
      id: hoge
      secret: fuga
    language: ja,en-US;q=0.9,en;q=0.8
    oauth:
      user_oauth_enabled: false
      redirect_uri: http://127.0.0.1:8888/spotify/callback
      scopes:
        - user-read-currently-playing
```

> **Note:** 5.0で `spotify:` から `service/spotify` 配下に移動しました。
> **Note:** `oauth` 配下は 5.27.0 で追加されたユーザー単位 OAuth（再生中トラック取得）の設定です。

## 詳細

### /service/spotify/client/id

- SpotifyのClient IDを指定。

### /service/spotify/client/secret

- SpotifyのClient Secretを指定。

### /service/spotify/language

- SpotifyのAPIにリクエストヘッダ `Accept-Language` として送信される値。
- デフォルトは`ja,en-US;q=0.9,en;q=0.8`。日本国内の通常の用途では指定不要。

### /service/spotify/oauth/user_oauth_enabled

- ユーザー単位 OAuth（Authorization Code Flow による再生中トラック取得、5.27.0〜）を有効化するか。
- デフォルトは `false`。`true` かつ `client/id`・`client/secret` が揃うと `features.spotify_enabled` が `true` になり、capsicum 等のクライアントに Spotify 連携導線が出る。
- 有効化には Spotify Developer Dashboard 側で `redirect_uri` の登録（および Development Mode ならテストユーザー登録）が前提。Spotify のクォータ規約の制約により、一般公開用途では当面 `false` のまま運用する。

### /service/spotify/oauth/redirect_uri

- OAuth 認可後のリダイレクト先。Spotify Developer Dashboard に登録した値と一致させる。
- デフォルトは `http://127.0.0.1:8888/spotify/callback`（デスクトップ向け loopback）。

### /service/spotify/oauth/scopes

- 認可時に要求する Spotify のスコープ。
- デフォルトは `user-read-currently-playing`（再生中トラックの取得のみ）。
