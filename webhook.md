拙作[tomato-shrieker](https://github.com/pooza/tomato-shrieker)からの移植。  
webhookのURLに短文のPOSTを行うと、その短文を投稿することができる。Slack Incoming Webhooksと下位互換。

また、[[GROWI]]や[[GitHub]]に宛先として設定することも可能。

## 利用を始める

[[モロヘイヤHOME]]から「トークンの登録」を行い、利用開始する。  
以下のような[[コマンドトゥート]]で、手動でアクセストークンを登録することも可能。
```yaml
command: user_config
webhook:
  token: your_token
```

## URLを調べる

webhookのURLは、[[モロヘイヤHOME]]内のページ`/mulukhiya/app/webhook`で確認する。  
webhookのURLは公開せず、パスワード同様の厳重な管理をすること。

## 投稿を行う

JSONのペイロードは、Slack Incoming Webhooksのサブセット。curlを例にすると、以下の様なPOSTで実際に投稿出来る。  
いずれも、実在しないフックダイジェスト（ID）には`404`を、JSONに適切な投稿本文が含まれていない場合等は`422`を返す。

### テキストのみの投稿
```sh
curl -H 'Content-Type: application/json' -X POST -d '{"text":"敵が増えてきた時に仕掛けてくるフラッシュ攻撃には気をつけろ！"}' https://mstdn.example.com/mulukhiya/webhook/xxxx
```
### 添付画像を含む投稿
attachments要素に注目。
```sh
curl -H 'Content-Type: application/json' -X POST -d '{"text":"つかみ男につかまれると、体力ゲージが減少していく。","attachments":[{"image_url": "https://image.example.com/image.png"}]}' https://mstdn.example.com/mulukhiya/webhook/xxxx
```

## ペイロード詳細

### 通常形式
```json
{
  "spoiler_text": "ネタバレ注意",
  "text": "つかみ男につかまれると、体力ゲージが減少していく。",
  "attachments": [
    {
      "image_url": "https://image.example.com/image.png"
    }
  ]
}
```
- 通常用途には通常形式を推奨。
- `attachments` や `spoiler_text` は省略可能。

### Slack Incoming Webhooksのblocks形式
Slack Incoming Webhooksとの互換性の為に、通常形式とは別に利用可能な形式。  
元々の仕様 https://api.slack.com/reference/messaging/payload

以下の様に、モロヘイヤではSlack Incoming Webhooksの一部の必須項目を省略してよい。
```json
{
  "blocks": [
    {
      "type": "header",
      "text": {
        "text": "ネタバレ注意"
      }
    },
    {
      "type": "section",
      "text": {
        "text": "つかみ男につかまれると、体力ゲージが減少していく。"
      }
    },
    {
      "type": "image",
      "image_url": "https://image.example.com/image.png"
    }
  ]
}
```
