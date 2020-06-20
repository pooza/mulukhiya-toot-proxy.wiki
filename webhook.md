拙作[tomato-toot](https://github.com/pooza/tomato-toot)からの移植。  
webhookのURLに短文のPOSTを行うと、その短文をトゥートすることができる.Slackのwebhookと互換性あり。（サブセット）

## webhookの利用を始める

[[モロヘイヤHOME]]から「トークンの登録」を行い、利用開始する。  
以下のような[[コマンドトゥート]]で、手動でアクセストークンを登録することも可能。
```
command: user_config
webhook:
  token: your_token
```

## webhookのURLを調べる

[[モロヘイヤHOME]]で確認する。
webhookのURLは公開せず、パスワード同様の厳重な管理をすること。

## webhookから投稿を行う

JSONの書式は、Slackのサブセット。curlを例にすると、以下の様なPOSTで実際にトゥート出来る。  
いずれも、実在しないフックダイジェスト（ID）には`404`を、JSONに適切なトゥート本文が含まれていない場合等は`422`を返す。

### テキストのみのトゥート
```
curl -H 'Content-Type: application/json' -X POST -d '{"text":"敵が増えてきた時に仕掛けてくるフラッシュ攻撃には気をつけろ！"}' https://mstdn.example.com/mulukhiya/webhook/xxxx
```
### 添付画像を含むトゥート
attachments要素に注目。
```
curl -H 'Content-Type: application/json' -X POST -d '{"text":"つかみ男につかまれると、体力ゲージが減少していく。","attachments":[{"image_url": "https://image.example.com/image.png"}]}' https://mstdn.example.com/mulukhiya/webhook/xxxx
```