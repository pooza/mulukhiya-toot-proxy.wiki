### /sidekiq/redis/dsn

- [[Sidekiq]]が使用する[[Redis]]の接続情報。
- 一般的なDSN（URL）の書式で。  
- MastodonのSidekiqが使用するサーバID（通常0）とは別のIDを推奨。

### /sidekiq/auth/user

- [[Sidekiq]]のダッシュボードにBASIC認証をかける場合のユーザー名。  
- デフォルトは `admin` 。

### /sidekiq/auth/password

- [[Sidekiq]]のダッシュボードにBASIC認証をかける場合のパスワード。   
- 平文でもよいが、以下の手順で生成したハッシュを指定すればほんの少しマシなので、こちらを推奨。
```
ruby -e 'puts "your_password".crypt(`hostname`)'
```
- BASIC認証が不要な場合は空欄 `''` にしておく。（この指定がデフォルト）
