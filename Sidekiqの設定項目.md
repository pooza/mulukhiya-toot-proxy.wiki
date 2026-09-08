## 設定例

```yaml
sidekiq:
  redis:
    dsn: redis://127.0.0.1:6379/2
  auth:
    user: admin
    password: hogehoge
  dashboard:
    url: http://mulukhiya.example.com:3008/mulukhiya/sidekiq
```

## 詳細

### /sidekiq/redis/dsn

- [[Sidekiq]]が使用する[[Redis]]の接続情報。
- 一般的なDSN（URL）の書式で。
- MastodonのSidekiqが使用するサーバID（通常0）とは別のIDを推奨。

### /sidekiq/auth/user

- [[Sidekiq]]のダッシュボードにBASIC認証をかける場合のユーザー名。
- デフォルトは `admin` 。

### /sidekiq/auth/password

- [[Sidekiq]]のダッシュボードにBASIC認証をかける場合のパスワード。
- 平文、または[[コマンドラインツール]]を使用して、以下の手順で暗号化したパスワードを指定する。

```sh
bin/crypt.rb your_password
```

- BASIC認証が不要な場合は`null`を指定、または項目自体を記述しない。

### /sidekiq/dashboard/url

- [[モロヘイヤHOME]]からリンクされる、ダッシュボードページのURL。
- デフォルトでは`/mulukhiya/sidekiq`になる為、通常は指定の必要はない。ネットワーク構成上、やむを得ない場合に設定する。
