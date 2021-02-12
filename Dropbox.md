## 対象ハンドラ
- [[DropboxBookmarkHandler]]
- [[DropboxClippingCommandHandler]]

## アプリケーションの登録
Dropboxを利用する為には、事前に[デベロッパサイト](https://www.dropbox.com/developers/apps)にて、以下の手順を実行する必要あり。
  - アプリの登録
  - アプリのアクセストークンを生成

ググれば多くの解説があるけど、例えばここ。
https://gahaha.xyz/category1/dropboxdevelopergetaccesstoken.html

## 利用上の注意
- 各ユーザーは事前に、[[モロヘイヤHOME]]内のページ`/mulukhiya/app/config`から利用設定を行う必要がある。
- 以下の様な[[コマンドトゥート]]を実行するのでも可。
```yaml
command: user_config
dropbox:
  token: aaaaaaa
```
