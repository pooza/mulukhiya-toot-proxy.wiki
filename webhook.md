拙作[tomato-toot](https://github.com/pooza/tomato-toot)からの移植。  
webhookのURLに短文のPOSTを行うと、その短文をトゥートすることができる。

Slackのwebhookと互換性あり。（サブセット）

以下、利用の手順。

## アプリケーションの認証

`/mulukhiya/app/auth` （例えば`https://mstdn.example.com/mulukhiya/app/auth`）を開き、アプリケーションの認証を行う。
認証後、アクセストークンの登録手順が表示されるので、指示に従う。

以下のような[[コマンドトゥート]]で、手動でアクセストークンを登録することも可能。

```
command: user_config
webhook:
  token: your_token
  visibility: unlisted
```

visibilityは省略可能。

## webhookのURLを取得

webhookのURLは、以下の[[コマンドトゥート]]で確認可能。
```
command: user_config
```
正しく設定していれば、 `https://mstdn.example.com/mulukhiya/webhook/xxxx` 形式のURLが出力に含まれているはず。  
`/mulukhiya/app/config` （例えば`https://mstdn.example.com/mulukhiya/app/config`）で確認することも可能。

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

いずれも、実在しないフックダイジェスト（ID）には`404`を、JSONに適切なトゥート本文が含まれていない場合等は`422`を返す。
