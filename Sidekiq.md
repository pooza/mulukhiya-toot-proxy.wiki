## 対象のハンドラ
非同期処理を行う、以下のハンドラから使用されている。
- [[AdminNotificationHandler]]
- [[MentionNotificationHandler]]
- [[ResultNotificationHandler]]
- [[GrowiClippingCommandHandler]]
- [[DropboxClippingHandler]]
- [[DropboxClippingCommandHandler]]
## BASIC認証
リモートアドレス等でアクセス制限されているのでなければ、通常はBASIC認証を設定。
- [[/sidekiq/auth/user|設定ファイル#sidekiqauthuser]]
- [[/sidekiq/auth/password|設定ファイル#sidekiqauthpassword]]
## ダッシュボード
`GET /mulukhiya/sidekiq` から参照。