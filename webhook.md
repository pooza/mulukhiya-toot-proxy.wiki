拙作[tomato-toot](https://github.com/pooza/tomato-toot)からの移植。  
webhookのURLに短文のPOSTを行うと、その短文をトゥートすることができる。

Slackのwebhookと互換性あり。

以下、利用の手順。

## アクセストークンを作成

以下の条件のアクセストークンを、各ユーザーが事前に用意しておく必要あり。

### トークンの権限
`write:statuses`と`write:media`を含むもの。
又は、単に`write`を含むもの。

### アプリケーション名
- `mulukhiya-toot-proxy`
- `mulukhiya`
- `モロヘイヤ`
- `webhook`

のいずれか。  
これらの名前に該当するトークンを、1ユーザーが複数持っていた場合の動作は保証できない。
必ずひとつだけ登録すること。

## コマンドトゥートにて、webhook化するアクセストークンを登録

以下の様な[[コマンドトゥート]]を実行し、作成したアクセストークンを登録。

```
command: user_config
webhook:
  token: your_token
  visibility: unlisted
```

visibilityは省略可能。

## webhookのURLを取得

アクセストークンが登録されている場合は、
以下の[[コマンドトゥート]]で、そのユーザーが持つwebhookのURLを知ることができる。

```
command: webhook_url
```
`https://mstdn.example.com/mulukhiya/webhook/xxxx` 形式のURLが返されるはず。  
webhookのURLは公開せず、パスワード同様の厳重な管理をすること。

## webhookへPOST

JSONの書式は、Slackのサブセット。  
curlを例にすると、以下の様なPOSTで実際にトゥート出来る。

### テキストのみのトゥート
```
curl -H 'Content-Type: application/json' -X POST -d '{"text":"敵が増えてきた時に仕掛けてくるフラッシュ攻撃には気をつけろ！"}' https://mstdn.example.com/mulukhiya/webhook/xxxx
```
### 添付画像を含むトゥート
attachments要素に注目。
```
curl -H 'Content-Type: application/json' -X POST -d '{"text":"つかみ男につかまれると、体力ゲージが減少していく。","attachments":[{"image_url": "https://image.example.com/image.png"}]}' https://mstdn.example.com/mulukhiya/webhook/xxxx
```